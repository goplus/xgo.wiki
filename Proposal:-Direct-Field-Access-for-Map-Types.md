## Abstract

This proposal suggests allowing direct field access syntax (e.g., `v.field`) for map types in XGo, which would be equivalent to `v["field"]`. This syntax sugar would improve code readability and reduce verbosity when working with maps.

## Background

Currently in XGo (and Go), accessing map elements requires bracket notation:

```go
m := map[string]int{"count": 42, "total": 100}
value := m["count"]
```

While this syntax is clear and unambiguous, it can become verbose and less readable, especially when:
- Chaining multiple map accesses
- Working with nested map structures
- Using maps as configuration or data objects with known keys

Many modern languages (JavaScript, Python, Lua) support both bracket and dot notation for accessing map/dictionary elements, improving developer ergonomics.

## Proposal

Allow dot notation for map element access where the key is a valid identifier:

```go
m := map[string]int{"count": 42, "total": 100}
value := m.count  // equivalent to m["count"]
```

### Scope

This feature would apply to:
- Maps with `string` keys
- Keys that are valid Go identifiers (no spaces, special characters, etc.)
- Both read and write operations
- **Implicit map access on `any` type**: Variables of type `any` can also use dot notation, which performs an implicit type assertion to `map[string]any`

### Examples

**Basic access:**
```go
config := map[string]string{
    "host": "localhost",
    "port": "8080",
}
url := config.host + ":" + config.port
```

**Assignment:**
```go
data := make(map[string]int)
data.count = 42  // equivalent to data["count"] = 42
```

**Nested maps:**
```go
nested := map[string]map[string]int{
    "metrics": {"count": 10, "total": 100},
}
count := nested.metrics.count  // equivalent to nested["metrics"]["count"]
```

**Implicit map access on `any` type:**
```go
var v any = map[string]any{
    "name": "Alice",
    "age":  30,
}
name := v.name  // equivalent to v.(map[string]any)["name"]
```

**Safe access with comma-ok idiom:**
```go
var v any = "not a map"
value, ok := v.field  // Tests both type assertion and key existence, no panic
// ok will be false, value will be zero value
```

## Rationale

### Benefits

1. **Improved Readability**: Dot notation is more familiar and easier to read, especially for developers coming from JavaScript, Python, or TypeScript
2. **Reduced Verbosity**: Less typing, fewer quotes and brackets
3. **Consistency with Structs**: Maps used as data containers would have syntax similar to structs
4. **Better for DSLs**: Improves ergonomics when using maps for configuration or data description
5. **Dynamic Data Handling**: Seamless work with `any` type values (e.g., unmarshaled JSON) without explicit type assertions
6. **Safe Access Patterns**: Comma-ok form provides panic-free access for uncertain types

### Use Cases

- **Configuration objects**: `config.database.host` instead of `config["database"]["host"]`
- **JSON-like data structures**: Working with unmarshaled JSON data
- **Dynamic objects**: When struct tags aren't flexible enough
- **Scripting scenarios**: Where map-based data is common
- **Generic data processing**: Handling `any` type values without verbose type assertions
  ```go
  var data any = unmarshalJSON(input)
  // Instead of: name := data.(map[string]any)["user"].(map[string]any)["name"]
  name := data.user.name
  ```

## Detailed Design

### Syntax Rules

1. **Valid identifiers only**: `m.fieldName` where `fieldName` matches `[a-zA-Z_][a-zA-Z0-9_]*`
2. **String keys only**: Only maps with `string` keys support dot notation
3. **Compile-time transformation**: `m.field` → `m["field"]` at compile time
4. **No shadowing**: If a map type has actual methods/fields, those take precedence
5. **Implicit type assertion for `any`**: `v.field` where `v` is of type `any` → `v.(map[string]any)["field"]`
6. **Safe comma-ok form**: `value, ok := v.field` tests both type assertion and key existence without panicking

### Type Constraints

The feature applies only when:
- The map key type is `string`
- The field name is a valid Go identifier
- There's no ambiguity with actual type methods

### Compilation

The compiler would transform dot notation to bracket notation during parsing:

```go
// Source code
value := myMap.fieldName

// Transformed to
value := myMap["fieldName"]
```

For `any` type variables:

```go
// Source code
var v any = map[string]any{"key": "value"}
result := v.key

// Transformed to
result := v.(map[string]any)["key"]
```

For comma-ok form with `any` type:

```go
// Source code
var v any = someValue
value, ok := v.field

// Transformed to (conceptually)
func() (interface{}, bool) {
    m, ok := v.(map[string]any)
    if !ok {
        return nil, false
    }
    val, ok := m["field"]
    return val, ok
}()
```

This ensures:
- No runtime overhead for typed maps
- Minimal overhead for `any` type (single type assertion)
- Full backward compatibility
- Clear semantics (purely syntactic sugar)
- Safe access patterns that prevent panics

## Compatibility

### Backward Compatibility

This proposal is **fully backward compatible**:
- Existing code continues to work unchanged
- Bracket notation remains valid
- No existing valid code would break

### Migration

No migration needed. Developers can:
- Continue using bracket notation
- Adopt dot notation gradually
- Mix both styles as appropriate

## Implementation Considerations

### Parser Changes

- Extend the parser to recognize dot notation on map types
- Transform to bracket notation in the AST
- Validate that field names are valid identifiers

### Type Checker

- Verify the map has `string` keys
- Ensure no conflicts with actual methods
- Provide clear error messages for invalid usage
- For `any` type: generate implicit type assertion to `map[string]any`
- For comma-ok form with `any`: generate safe two-step check (type assertion + key existence)

### Error Messages

```go
m := map[int]string{1: "one"}
_ = m.field  // Error: dot notation requires string keys, got int

m2 := map[string]int{"key": 1}
_ = m2.invalid-name  // Error: "invalid-name" is not a valid identifier

var v any = "not a map"
_ = v.field  // Runtime panic: interface conversion: interface {} is string, not map[string]interface {}

// Safe alternative using comma-ok:
value, ok := v.field  // No panic, ok == false
```

## Alternatives Considered

### 1. Do Nothing
Keep the current bracket-only syntax. This maintains simplicity but misses ergonomic improvements.

### 2. Allow All String Keys
Support any string key with dot notation, using quotes when needed (e.g., `m."field-name"`). This adds complexity and is less intuitive.

### 3. New Map-like Type
Introduce a new `Object` or `Dict` type with dot notation. This fragments the type system unnecessarily.

### 4. No `any` Type Support
Only allow dot notation for explicit `map[string]T` types, requiring manual type assertions for `any`. This maintains stricter typing but reduces ergonomics for dynamic data scenarios common in scripting and JSON processing.

## Open Questions

1. **Should `any` type access always assume `map[string]any`, or support other map types?**
   ```go
   var v any = map[string]int{"count": 42}
   value := v.count  // Should this work? What type is returned?
   ```
   **Recommendation**: Only support `map[string]any` for `any` type to maintain type safety and consistency. Other map types require explicit type assertion.

2. **How to handle keys that conflict with map methods (if any future methods are added)?**
   Suggestion: Actual type methods always take precedence.

3. **Should tooling (gofmt, linters) have opinions on when to use dot vs bracket?**
   Suggestion: Leave as style preference, perhaps with configurable linter rules.

4. **Should there be a way to distinguish between "key doesn't exist" and "type assertion failed" in comma-ok form?**
   Current design: Both result in `ok == false`. Alternative: return error or use three-value return.
   **Recommendation**: Keep simple two-value return for consistency with standard map access.

## Conclusion

Adding dot notation for map access is a low-risk, high-value enhancement that would:
- Make XGo more ergonomic for common use cases
- Maintain full backward compatibility
- Require minimal implementation complexity
- Align XGo with developer expectations from other modern languages
- Dramatically simplify working with dynamic data and JSON-like structures through `any` type support
- Provide safe access patterns that prevent runtime panics

The feature is purely syntactic sugar with minimal runtime implications, making it a safe and practical addition to the language. The `any` type support particularly shines in scripting scenarios and when processing dynamic data structures, eliminating verbose type assertions while maintaining type safety through the comma-ok idiom.