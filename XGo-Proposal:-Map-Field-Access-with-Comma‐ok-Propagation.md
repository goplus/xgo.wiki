## Abstract

This proposal suggests allowing direct field access syntax (e.g., `v.field`) for map types in XGo, which would be equivalent to `v["field"]`. This syntax sugar would improve code readability and reduce verbosity when working with maps. Additionally, this proposal defines comma-ok propagation semantics for chained field access operations, enabling safe and ergonomic handling of uncertain data structures.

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
- Processing dynamic data like JSON without verbose type assertions

Many modern languages (JavaScript, Python, Lua) support both bracket and dot notation for accessing map/dictionary elements, improving developer ergonomics.

## Part 1: Map Field Access Syntax Sugar

### Proposal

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

### Basic Examples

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

### Syntax Rules

1. **Valid identifiers only**: `m.fieldName` where `fieldName` matches `[a-zA-Z_][a-zA-Z0-9_]*`
2. **String keys only**: Only maps with `string` keys support dot notation
3. **Compile-time transformation**: `m.field` → `m["field"]` at compile time
4. **No shadowing**: If a map type has actual methods/fields, those take precedence
5. **Implicit type assertion for `any`**: `v.field` where `v` is of type `any` → `v.(map[string]any)["field"]`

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

## Part 2: Comma-ok Propagation Semantics

### Problem Statement

When working with uncertain data structures (especially `any` types from JSON or dynamic sources), developers need a safe way to traverse potentially invalid paths. The comma-ok idiom is Go's standard pattern for safe operations, but its behavior in chained expressions needs clear definition.

Consider these scenarios:

```go
var data any = unmarshalJSON(input)

// Scenario 1: Single-level access
user, ok := data.user  // What if data is not a map?

// Scenario 2: Multi-level access  
name, ok := data.user.name  // What if data.user fails?

// Scenario 3: Access with type assertion
age, ok := data.user.age.(int)  // What if any step fails?
```

Without clear propagation semantics, users cannot safely chain operations.

### Overview

When using comma-ok form with chained field access, the `ok` value reflects whether the **entire chain** succeeded. Any failure in the chain short-circuits evaluation and returns `(zero-value, false)`.

This design provides:
- **Safety**: No panics when traversing uncertain structures
- **Ergonomics**: Simple syntax for complex data validation
- **Clarity**: Single `ok` value indicates overall success/failure

### Propagation Rules

#### Rule 1: Pure Field Access Chain

All intermediate field access steps must succeed for `ok` to be `true`.

```go
var data any = map[string]any{
    "user": map[string]any{
        "profile": map[string]any{
            "name": "Alice",
        },
    },
}

// Success case
name, ok := data.user.profile.name
// ok == true, name == "Alice"

// Failure case: intermediate key missing
city, ok := data.user.address.city
// ok == false (data.user succeeds, but address key doesn't exist)
// Evaluation short-circuits, city == nil
```

#### Rule 2: Field Access with Type Assertion

When a type assertion appears at the end of a chain, both the field access chain AND the type assertion must succeed.

```go
var data any = map[string]any{
    "user": map[string]any{
        "age": 30,
    },
}

// Success case
age, ok := data.user.age.(int)
// ok == true, age == 30

// Failure case: field exists but wrong type
age, ok := data.user.age.(string)
// ok == false (field access succeeds, type assertion fails)

// Failure case: field access fails
age, ok := data.user.height.(int)
// ok == false (height key doesn't exist, type assertion never attempted)
```

#### Rule 3: Short-circuit Evaluation

The first failure in a chain stops all subsequent evaluation. This prevents:
- Unnecessary type assertions on nil values
- Cascading errors
- Confusing panic locations

```go
var data any = map[string]any{
    "user": "not a map",  // Wrong type
}

// Short-circuit example
name, ok := data.user.profile.name.(string)

// Evaluation:
// Step 1: data.(map[string]any) ✓ succeeds
// Step 2: data["user"] ✓ returns "not a map"
// Step 3: "not a map".(map[string]any) ✗ FAILS - short circuit
// Step 4: [not evaluated]
// Step 5: [not evaluated]
// Result: ok == false, name == ""
```

#### Rule 4: Zero-value on Failure

When any step fails, the result is the zero value of the target type and `ok == false`.

```go
// Target type is string
name, ok := data.missing.field.(string)
// Result: name == "", ok == false

// Target type is int
count, ok := data.missing.field.(int)  
// Result: count == 0, ok == false

// Target type is any (no type assertion)
value, ok := data.missing.field
// Result: value == nil, ok == false
```

### Detailed Transformation Examples

#### Example 1: Two-level Field Access

```go
// Source code
name, ok := data.user.name

// Transformed to (conceptual):
func() (any, bool) {
    // Step 1: Type assert data to map
    m1, ok := data.(map[string]any)
    if !ok {
        return nil, false  // Short-circuit
    }
    
    // Step 2: Access "user" key
    v2, ok := m1["user"]
    if !ok {
        return nil, false  // Short-circuit
    }
    
    // Step 3: Type assert user to map
    m2, ok := v2.(map[string]any)
    if !ok {
        return nil, false  // Short-circuit
    }
    
    // Step 4: Access "name" key
    name, ok := m2["name"]
    return name, ok
}()
```

#### Example 2: Field Access with Type Assertion

```go
// Source code
age, ok := data.user.age.(int)

// Transformed to (conceptual):
func() (int, bool) {
    // Steps 1-3: Same as Example 1 to get to user map
    m1, ok := data.(map[string]any)
    if !ok {
        return 0, false
    }
    
    v2, ok := m1["user"]
    if !ok {
        return 0, false
    }
    
    m2, ok := v2.(map[string]any)
    if !ok {
        return 0, false  // Type mismatch short-circuits
    }
    
    // Step 4: Access "age" key
    v3, ok := m2["age"]
    if !ok {
        return 0, false
    }
    
    // Step 5: Type assert to int
    result, ok := v3.(int)
    return result, ok
}()
```

#### Example 3: Complex Nested Access

```go
// Source code
count, ok := data.metrics.current.count.(int)

// This expands to checking:
// 1. Is data a map[string]any? 
// 2. Does data["metrics"] exist?
// 3. Is data["metrics"] a map[string]any?
// 4. Does data["metrics"]["current"] exist?
// 5. Is data["metrics"]["current"] a map[string]any?
// 6. Does data["metrics"]["current"]["count"] exist?
// 7. Is data["metrics"]["current"]["count"] an int?
//
// If ALL checks pass: count gets the value, ok == true
// If ANY check fails: count == 0, ok == false
```

### Comparison with Non-Comma-ok Form

**Without comma-ok** (panic on failure):

```go
// This will panic if any step fails
name := data.user.name

// Equivalent to:
name := data.(map[string]any)["user"].(map[string]any)["name"]
```

**With comma-ok** (safe, no panic):

```go
// This never panics, returns false on failure
name, ok := data.user.name
if !ok {
    // Handle missing/invalid data
}
```

### Interaction with Type Assertions

#### Type Assertion at the End

This is the primary use case - assert the final value's type:

```go
// Supported and recommended
value, ok := data.user.age.(int)
```

#### Type Assertion in the Middle

Type assertions in the middle of a chain are **not supported** in this proposal:

```go
// NOT SUPPORTED in this proposal
value := data.user.(UserMap).profile.name

// Instead, use explicit steps:
user, ok := data.user.(UserMap)
if ok {
    name := user.profile.name
}
```

**Rationale**: Middle type assertions add significant complexity:
- Unclear semantics for comma-ok propagation
- Ambiguous error handling
- Rare use case in practice
- Can be easily expressed with explicit steps

This can be considered in a future proposal if demand emerges.

### Rationale

#### Why Short-circuit?

**Safety**: Prevents operations on invalid intermediate values
```go
// Without short-circuit, this could try to type assert a non-existent value
name, ok := data.missing.field.(string)
```

**Performance**: Avoids unnecessary operations after first failure

**Clarity**: `ok == false` clearly means "something failed"

#### Why Single Boolean?

**Simplicity**: Users don't need to track which step failed
```go
// Simple two-value return
value, ok := data.a.b.c
if !ok {
    // Handle error - don't care which specific step failed
}
```

**Consistency**: Matches existing Go patterns (map access, type assertion, channel receive)

**Alternative Considered**: Three-value return `(value, ok, error)` was rejected as too complex for most use cases.

#### When Users Need Detailed Errors

For cases requiring precise error information, use explicit steps:

```go
// Precise error handling
user, ok := data.user
if !ok {
    return fmt.Errorf("data.user failed: not a map or missing")
}

userMap, ok := user.(map[string]any)
if !ok {
    return fmt.Errorf("data.user is not a map[string]any")
}

name, ok := userMap["name"]
if !ok {
    return fmt.Errorf("data.user.name missing")
}
```

### Design Consistency

This design aligns with existing Go patterns:

**Map access**:
```go
value, ok := m["key"]  // ok indicates if key exists
```

**Type assertion**:
```go
value, ok := x.(T)  // ok indicates if assertion succeeded
```

**Channel receive**:
```go
value, ok := <-ch  // ok indicates if channel is open
```

**This proposal**:
```go
value, ok := data.user.name  // ok indicates if entire path succeeded
```

## Part 3: Combined Examples

### Use Case 1: JSON Processing

```go
// Parse JSON from external API
var response any = json.Unmarshal(apiResponse)

// Safe traversal without verbose type assertions
if name, ok := response.data.user.name.(string); ok {
    fmt.Println("User name:", name)
}

// Chain multiple checks
if age, ok := response.data.user.age.(int); ok {
    if age >= 18 {
        fmt.Println("Adult user")
    }
}

// Handle missing optional fields
city, ok := response.data.user.address.city.(string)
if !ok {
    city = "Unknown"
}
```

### Use Case 2: Configuration Objects

```go
config := map[string]any{
    "database": map[string]any{
        "host": "localhost",
        "port": 5432,
        "credentials": map[string]any{
            "user": "admin",
            "pass": "secret",
        },
    },
}

// Clean, readable configuration access
host := config.database.host.(string)
port := config.database.port.(int)
user := config.database.credentials.user.(string)

// With safety
if host, ok := config.database.host.(string); !ok {
    log.Fatal("database.host is required")
}
```

### Use Case 3: Dynamic Data Validation

```go
func validateUser(data any) error {
    // Check required fields with clear error messages
    if _, ok := data.user.id.(string); !ok {
        return errors.New("user.id is required and must be string")
    }
    
    if _, ok := data.user.email.(string); !ok {
        return errors.New("user.email is required and must be string")
    }
    
    // Check optional fields
    if age, ok := data.user.age.(int); ok {
        if age < 0 {
            return errors.New("user.age must be positive")
        }
    }
    
    return nil
}
```

### Use Case 4: Safe Nested Access with Fallbacks

```go
// Get user's city with multiple fallback levels
var data any = loadUserData()

city := "Unknown"
if c, ok := data.user.profile.address.city.(string); ok {
    city = c
} else if c, ok := data.user.location.city.(string); ok {
    city = c
} else if c, ok := data.defaults.city.(string); ok {
    city = c
}

fmt.Println("City:", city)
```

### Use Case 5: Chaining with Standard Map Access

```go
// Mix field access and bracket notation
var data any = map[string]any{
    "users": map[string]any{
        "user-123": map[string]any{
            "name": "Alice",
        },
    },
}

// Field access for known structure
users, ok := data.users.(map[string]any)
if !ok {
    log.Fatal("invalid data structure")
}

// Bracket notation for dynamic keys
userID := getUserID()
if user, ok := users[userID].(map[string]any); ok {
    if name, ok := user["name"].(string); ok {
        fmt.Println("User:", name)
    }
}
```

### Use Case 6: Building Response Objects

```go
func getUserProfile(userID string) (map[string]any, error) {
    var data any = fetchFromDatabase(userID)
    
    // Extract and validate fields
    name, ok1 := data.user.name.(string)
    email, ok2 := data.user.email.(string)
    
    if !ok1 || !ok2 {
        return nil, errors.New("invalid user data")
    }
    
    // Optional fields with defaults
    age := 0
    if a, ok := data.user.age.(int); ok {
        age = a
    }
    
    bio := ""
    if b, ok := data.user.profile.bio.(string); ok {
        bio = b
    }
    
    return map[string]any{
        "name":  name,
        "email": email,
        "age":   age,
        "bio":   bio,
    }, nil
}
```

## Benefits

### For Basic Field Access

1. **Improved Readability**: Dot notation is more familiar and easier to read, especially for developers coming from JavaScript, Python, or TypeScript
2. **Reduced Verbosity**: Less typing, fewer quotes and brackets
3. **Consistency with Structs**: Maps used as data containers have syntax similar to structs
4. **Better for DSLs**: Improves ergonomics when using maps for configuration or data description

### For Comma-ok Propagation

1. **Safety**: Eliminates panics when traversing uncertain data structures
2. **Ergonomics**: Single line replaces multiple explicit type checks
3. **Clarity**: `ok` boolean clearly indicates overall success/failure
4. **Consistency**: Aligns with Go's existing comma-ok patterns
5. **Real-world Ready**: Perfect for JSON, APIs, and dynamic data processing

### Combined Benefits

The combination of field access syntax and comma-ok propagation creates a powerful pattern:

**Before** (verbose and error-prone):
```go
m1, ok := data.(map[string]any)
if !ok {
    return nil, false
}
v1, ok := m1["user"]
if !ok {
    return nil, false
}
m2, ok := v1.(map[string]any)
if !ok {
    return nil, false
}
v2, ok := m2["name"]
if !ok {
    return nil, false
}
name, ok := v2.(string)
return name, ok
```

**After** (clean and safe):
```go
name, ok := data.user.name.(string)
return name, ok
```

## Compatibility

### Backward Compatibility

This proposal is **fully backward compatible**:
- Existing code continues to work unchanged
- Bracket notation remains valid and preferred in many cases
- No existing valid code would break
- Comma-ok behavior is opt-in (requires explicit `, ok` syntax)

### Migration

No migration needed. Developers can:
- Continue using bracket notation
- Adopt dot notation gradually
- Use comma-ok form only where safety is needed
- Mix both styles as appropriate

### When to Use Each Style

**Use dot notation when**:
- Keys are known at development time
- Keys are valid identifiers
- Readability is prioritized

**Use bracket notation when**:
- Keys are computed at runtime
- Keys contain special characters or spaces
- Compatibility with existing code is needed
- Explicit type assertions are preferred

## Implementation Considerations

### Parser Changes

- Extend the parser to recognize dot notation on map types and `any` types
- Transform to bracket notation in the AST
- Validate that field names are valid identifiers
- Recognize comma-ok form and generate appropriate short-circuit logic

### Type Checker

- Verify the map has `string` keys
- Ensure no conflicts with actual methods
- For `any` type: generate implicit type assertion to `map[string]any`
- For comma-ok form: validate complete expression chain
- Track intermediate types through chain for proper type assertions
- Provide clear error messages for invalid usage

### Code Generation

#### Simple Field Access
```go
// Source
value := m.field

// AST transformation
value := m["field"]
```

#### Comma-ok Field Access
```go
// Source
value, ok := data.user.name

// Generated code structure (conceptual)
value, ok := func() (any, bool) {
    if m1, ok := data.(map[string]any); ok {
        if v1, ok := m1["user"]; ok {
            if m2, ok := v1.(map[string]any); ok {
                if v2, ok := m2["name"]; ok {
                    return v2, true
                }
            }
        }
    }
    return nil, false
}()
```

#### Field Access with Type Assertion
```go
// Source
age, ok := data.user.age.(int)

// Generated code structure (conceptual)
age, ok := func() (int, bool) {
    if m1, ok := data.(map[string]any); ok {
        if v1, ok := m1["user"]; ok {
            if m2, ok := v1.(map[string]any); ok {
                if v2, ok := m2["age"]; ok {
                    if result, ok := v2.(int); ok {
                        return result, true
                    }
                }
            }
        }
    }
    return 0, false
}()
```

### Error Messages

```go
m := map[int]string{1: "one"}
_ = m.field  
// Error: dot notation requires string keys, got int

m2 := map[string]int{"key": 1}
_ = m2.invalid-name  
// Error: "invalid-name" is not a valid identifier

var v any = "not a map"
_ = v.field  
// Runtime panic: interface conversion: any is string, not map[string]any

// Safe alternative using comma-ok:
value, ok := v.field  
// No panic, ok == false

// Chain error
type Data struct {
    users map[string]any
}
d := Data{users: make(map[string]any)}
_ = d.users.field
// No error - d.users is a map, field access is valid
```

### Performance Considerations

#### Zero Overhead for Typed Maps

Field access on typed maps (`map[string]T`) is pure syntax sugar with no runtime cost:

```go
m := map[string]int{"count": 42}
value := m.count  // Exactly same as m["count"]
```

#### Minimal Overhead for `any` Type

Field access on `any` type requires one type assertion per level:

```go
var v any = map[string]any{"key": "value"}
value := v.key  // One type assertion: v.(map[string]any)["key"]
```

#### Comma-ok Short-circuit Optimization

Short-circuit evaluation prevents unnecessary operations:

```go
// If data.user fails, no further checks are performed
name, ok := data.user.profile.name.(string)
```

Compiler can optimize by:
- Inlining the generated functions
- Eliminating redundant type checks
- Using fast-path for success cases

## Open Questions

### 1. Should `any` type access support other map types?

**Question**: Currently `v.field` on `any` assumes `map[string]any`. Should it support `map[string]int`, `map[string]string`, etc?

```go
var v any = map[string]int{"count": 42}
value := v.count  // Should this work? What type is returned?
```

**Options**:
- **A**: Only support `map[string]any` (current proposal)
- **B**: Support any `map[string]T`, return type `any`
- **C**: Require explicit type parameter somehow

**Recommendation**: Option A - Only `map[string]any` for consistency and type safety. Other map types require explicit type assertion.

**Rationale**: 
- Prevents type confusion
- Aligns with common JSON use cases
- Keeps implementation simple
- Users needing specific types can be explicit

### 2. Type assertion in the middle of chains?

**Question**: Should this be supported?

```go
value := data.user.(UserMap).profile.name
```

**Options**:
- **A**: Not supported (current proposal) - Use explicit steps
- **B**: Supported - Add complex propagation rules

**Recommendation**: Option A - Defer to future proposal.

**Rationale**:
- Rare use case
- Adds significant complexity
- Can be expressed with explicit steps
- Can be added later without breaking changes

### 3. Tooling preferences?

**Question**: Should gofmt, linters have opinions on when to use dot vs bracket?

**Recommendation**: Leave as style preference with configurable linter rules.

Possible linter rules:
- Prefer dot notation for literal keys that are identifiers
- Prefer bracket notation for computed keys
- Flag mixed styles in same scope

### 4. Distinguishing failure types in comma-ok?

**Question**: Should users be able to distinguish between "key doesn't exist" and "type assertion failed"?

```go
value, ok := data.missing.field
// ok == false, but why?
// - data is not a map?
// - data.missing key doesn't exist?
// - data.missing is not a map?
// - data.missing.field key doesn't exist?
```

**Options**:
- **A**: Single `ok` boolean (current proposal)
- **B**: Three-value return: `(value, ok, error)`
- **C**: Different functions for different checks

**Recommendation**: Option A - Keep simple two-value return.

**Rationale**:
- Matches Go idioms
- Simple to use
- Users needing details can use explicit steps
- Adding error would break pattern consistency

### 5. Future generalization to other operations?

**Question**: Should comma-ok propagation extend beyond field access?

```go
// Chained map access with bracket notation?
value, ok := m["a"]["b"]["c"]

// Mixed with channel operations?
value, ok := (<-ch).field.(string)
```

**Recommendation**: Current proposal focuses on field access. Design allows future extension but doesn't require it.

**Rationale**:
- Start with clear, focused feature
- Can evaluate other operations based on user feedback
- Field access is highest-value use case
- Architecture supports future extensions

## Alternatives Considered

### 1. Do Nothing

Keep the current bracket-only syntax. 

**Pros**: 
- No changes needed
- Simple and unambiguous

**Cons**: 
- Verbose for common cases
- Less ergonomic than competitors
- Missed opportunity for improvement

**Decision**: Rejected - Benefits outweigh minimal implementation cost

### 2. Allow All String Keys

Support any string key with dot notation, using quotes when needed (e.g., `m."field-name"`).

**Pros**: 
- Maximum flexibility

**Cons**: 
- Syntax is awkward
- Less intuitive
- Adds parsing complexity

**Decision**: Rejected - Limited to valid identifiers is clearer

### 3. New Map-like Type

Introduce a new `Object` or `Dict` type with dot notation.

**Pros**: 
- Clear separation
- No ambiguity

**Cons**: 
- Fragments type system
- Interoperability issues
- Migration burden

**Decision**: Rejected - Enhance existing maps instead

### 4. No `any` Type Support

Only allow dot notation for explicit `map[string]T` types.

**Pros**: 
- Stricter typing
- No implicit conversions

**Cons**: 
- Reduces ergonomics for JSON/dynamic data
- Main use case is precisely `any` from unmarshal
- Users would need verbose manual type assertions

**Decision**: Rejected - `any` support is crucial for proposal value

### 5. Three-value Return for Comma-ok

Use `(value, ok, error)` to provide detailed failure information.

**Pros**: 
- More information available
- Can distinguish error types

**Cons**: 
- Breaks Go idiom patterns
- More complex API
- Most users don't need details
- Can use explicit steps when needed

**Decision**: Rejected - Two-value return maintains simplicity and consistency

### 6. Separate Proposal for Comma-ok Propagation

Split this into two proposals:
1. Basic field access syntax sugar
2. General comma-ok chain propagation

**Pros**: 
- Clearer separation of concerns
- Can implement incrementally
- Focused discussions

**Cons**: 
- Features are tightly coupled semantically
- Users would be confused by incomplete behavior
- Implementation overlap is significant
- Would create version fragmentation

**Decision**: Rejected - Keep unified but well-structured

## Conclusion

Adding dot notation for map access with comma-ok propagation is a high-value enhancement that:

✅ **Improves Ergonomics**: Makes common patterns dramatically simpler
✅ **Enhances Safety**: Eliminates panics in uncertain data traversal
✅ **Maintains Compatibility**: Fully backward compatible, opt-in features
✅ **Minimal Complexity**: Purely syntactic sugar with clear semantics
✅ **Aligns with Modern Languages**: Matches developer expectations
✅ **Solves Real Problems**: Perfect for JSON, APIs, and dynamic data

The features work together synergistically:
- Field access syntax provides clean notation
- Comma-ok propagation provides safe traversal
- Combined, they eliminate boilerplate for common use cases

The proposal is carefully designed to:
- Maintain Go's type safety and clarity
- Avoid surprising behavior
- Enable gradual adoption
- Support future extensions

**Implementation impact**: Low risk, high reward
- Compile-time transformations (no runtime overhead for typed maps)
- Clear error messages
- Standard Go patterns
- Minimal compiler changes

This proposal positions XGo as a more productive language for modern development workflows while maintaining its core values of simplicity and safety.