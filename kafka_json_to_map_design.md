# Kafka JSON → Map<String, Object> Transformer — Design

Target: JDK 21+, Spring Boot 3.5.x, Jackson. Multi-threaded Kafka consumers.

## 1. Context (from the uploaded samples)

- Kafka value is a JSON text (log line `message={...}`), keys are all lowercase (`counterpartyid`, `netamount`, `tradedate`), with one nested object (`misc`).
- `NormalizedRepoTradeMsg` is the generated Protobuf class we must NOT instantiate (it is huge: bitfields per field).
- `trade-mapper.json` is keyed by message type (`NormalizedRepoTrade`, `SettlementMovementActivity`, ...). Each entry has:
  - `sourceClass`: informational only; never loaded or instantiated.
  - `copyAttributes`: comma-separated string, copied under the same name (`"cusip,id,isin,version"`).
  - `mapAttributes`: list of `{source, destination, function?: {name}}`.
- Payload observations that affect design:
  - `sysmsg` is a very large string (repeated lookup failures). It is not mapped, so it must not be copied or logged.
  - Dates such as `tradedate` are numbers (`20261224`); timestamps are ISO strings; `quantity`/`netamount` are doubles.
  - Mapper uses `"requiredCollateralMargin"` as source while payload has `requiredcollateralmargin`. JSON field lookup is case-sensitive, so this mapping would silently resolve to nothing. Startup/runtime must warn (see §7).
  - Duplicate entries exist in the sample config (`producttypeext` → `productTypeExt` twice). Duplicate destinations must be detected.

## 2. Flow

```
Kafka record (String/byte[])
   → ObjectMapper.readTree → JsonNode (root, one per message)
   → CompiledMapping[type] (built once at startup)
        ├─ copy fields: name → value
        └─ map fields : sourcePath → destination [+ MapperFunction]
   → MapperFunctionRegistry (name → function)
   → Map<String,Object> (only configured destinations)
```

No sourceClass instantiation, no Protobuf object, no DTO. The only output is the Map.

## 3. Components

| Component | Responsibility | Lifecycle |
|---|---|---|
| `MapperConfigLoader` | Reads `trade-mapper.json`, validates, compiles into immutable `CompiledMapping` per message type | Startup, once |
| `JsonPath` (compiled) | Pre-split source path (`a.b.c` → `String[]`), resolves against `JsonNode` | Built at load |
| `MapperFunctionRegistry` | Name → `MapperFunction`; Spring collects all `MapperFunction` beans | Startup |
| `MapperFunction` | `Object apply(JsonNode value)` (one per transformation) | Singleton beans |
| `JsonToMapTransformer` | `Map<String,Object> transform(String type, byte[]/String payload)` | Singleton, stateless |
| `MappingException` / `MappingErrorPolicy` | Typed failures, per-record handling | — |

### Key types

```java
@FunctionalInterface
public interface MapperFunction {
    Object apply(JsonNode value);          // value is never null/missing here
}

public interface NamedMapperFunction extends MapperFunction {
    String name();                         // "toRealQuantity"
}

// immutable, built once
public record FieldRule(String destination, JsonPath source, String functionName,
                        MapperFunction function) {}

public record CompiledMapping(String messageType, List<FieldRule> rules) {}
```

Adding a function = adding one `@Component` implementing `NamedMapperFunction`. The engine is untouched (open/closed).

```java
@Component
class ToRealQuantity implements NamedMapperFunction {
    public String name() { return "toRealQuantity"; }
    public Object apply(JsonNode v) { return v.decimalValue(); }  // or business rule
}

@Component
class MapperFunctionRegistry {
    private final Map<String, MapperFunction> byName;
    MapperFunctionRegistry(List<NamedMapperFunction> fns) {
        this.byName = fns.stream().collect(Collectors.toUnmodifiableMap(
            NamedMapperFunction::name, f -> f));   // duplicate name → startup failure
    }
    Optional<MapperFunction> find(String name) { return Optional.ofNullable(byName.get(name)); }
}
```

### Transformer core

```java
@Component
public class JsonToMapTransformer {
    private final ObjectMapper mapper;                 // shared, thread-safe once configured
    private final Map<String, CompiledMapping> mappings; // immutable

    public Map<String, Object> transform(String messageType, byte[] payload) {
        CompiledMapping cm = mappings.get(messageType);
        if (cm == null) throw new MappingException(UNKNOWN_MESSAGE_TYPE, messageType);

        JsonNode root;
        try { root = mapper.readTree(payload); }
        catch (IOException e) { throw new MappingException(MALFORMED_JSON, messageType, e); }

        Map<String, Object> out = HashMap.newHashMap(cm.rules().size());
        for (FieldRule r : cm.rules()) {
            JsonNode v = r.source().resolve(root);
            if (v == null || v.isMissingNode() || v.isNull()) { handleMissing(r, out); continue; }
            try {
                out.put(r.destination(),
                        r.function() == null ? toJava(v) : r.function().apply(v));
            } catch (RuntimeException e) {
                throw new MappingException(TRANSFORM_FAILED, r, e);
            }
        }
        return out;
    }
}
```

`toJava(JsonNode)` avoids `convertValue` (which serializes then deserializes): switch on node type and return `asText()`, `numberValue()`, `booleanValue()`; only containers fall back to `mapper.treeToValue(v, Object.class)`.

## 4. Configuration rules

- `copyAttributes` is split on commas, trimmed, and expanded into rules with `source == destination`.
- `mapAttributes[i]`: `destination` is the Map key, `source` is a dot path (`a.b.c`; no dots = top-level), optional `function.name`.
- Message type key (`NormalizedRepoTrade`) selects the rule set. The Kafka record key prefix (`NormalizedRepoTrade:sfcm-trades`) or a header supplies it.
- `sourceClass` is parsed as a plain string and ignored (documented, never `Class.forName`).
- Config is bound once (`@ConfigurationProperties` or a loader bean) and compiled into immutable structures, so no locking is needed.

## 5. Startup validation (fail fast, application does not start)

1. Every `function.name` exists in the registry.
2. No duplicate destinations within a message type (copy vs map vs map). The sample has one: `productTypeExt`.
3. No blank source or destination.
4. Duplicate function bean names.
5. Optional (WARN): source containing uppercase letters when the data convention is lowercase, e.g. `requiredCollateralMargin`.

## 6. Runtime error handling

| Case | Behaviour |
|---|---|
| Malformed JSON | `MappingException(MALFORMED_JSON)` → DLT / error handler |
| Unknown message type | `MappingException` → DLT |
| Source missing | WARN (rate-limited), omit destination key |
| Source null | Same as missing (configurable: put explicit null) |
| Unknown function name | Prevented at startup; runtime throws defensively |
| Function throws | `MappingException(TRANSFORM_FAILED)` with source, destination, function; policy `FAIL_RECORD` (default) or `SKIP_FIELD` |
| Duplicate destination | Startup failure |

Log: message id (`id`), message type, source path, destination, function name, error category. Never log the payload or `sysmsg`.

## 7. Thread-safety and performance

- `ObjectMapper` is configured once, shared, and thread-safe. Use `readTree(byte[])` to skip the String copy.
- `CompiledMapping`, `JsonPath`, `FieldRule` and the registry are immutable. The transformer holds no per-message state, so it is safe across concurrent consumers (Spring Kafka `concurrency=N`, or virtual threads on JDK 21).
- Per message: one `JsonNode` tree, one output Map presized to the rule count. No reflection, no regex, no path splitting.
- Functions must be stateless. `DateTimeFormatter` is safe; `SimpleDateFormat` is not.
- Optimization path if profiling demands it: replace `readTree` with a streaming `JsonParser` that extracts only configured paths. The `FieldRule`/registry contract stays the same. This matters here since payloads carry a large unused `sysmsg`. Benchmark with JMH before adopting.

## 8. Trade-offs

| Decision | Chosen | Alternative | Why |
|---|---|---|---|
| Parse | `JsonNode` tree | Streaming parser | Readable, fast enough; streaming is a drop-in later |
| Config | Compile to immutable rules at startup | Interpret JSON per message | Zero per-message config parsing |
| Functions | Spring beans by name | Reflection by class name | Type-safe, testable, no engine change |
| Missing fields | Omit key + WARN | Put null | Downstream distinguishes absent vs null; configurable |
| Output | `Map<String,Object>` | Typed DTO | Required: no intermediate objects |
| Numbers | `BigDecimal`/`double` by function | Always double | Money fields should not lose precision; chosen per function |

## 9. Package layout

```
mapper/
  config/    MapperConfigLoader, MapperProperties, CompiledMapping, FieldRule
  path/      JsonPath
  function/  MapperFunction, NamedMapperFunction, MapperFunctionRegistry, ToRealQuantity, ...
  engine/    JsonToMapTransformer
  error/     MappingException, ErrorCategory
```

## 10. Test plan

- Unit: path resolver (top-level, nested, missing, null), copy, map with rename, function applied, function throws.
- Startup: unknown function, duplicate destination, blank fields.
- Contract: sample payload from Kafka → expected Map containing only configured keys; extra keys (`sysmsg`, `misc`) absent.
- Concurrency: parallel `transform()` calls on the shared instance return correct, independent maps.
- JMH: tree vs streaming on a ~5 KB payload.

## 11. Open questions

1. How is the message type supplied (Kafka key prefix, header, topic)?
2. Should missing mapped fields be omitted or set to null?
3. Case-insensitive source matching for `requiredCollateralMargin`, or fix the config?
4. Failure policy: fail the record to a DLT, or skip the field?
5. Exact semantics and output type of `toRealQuantity` (BigDecimal vs double).
