XGo provides a concise syntax for working with maps. Maps are key-value data structures that allow you to store and retrieve values using keys.

## Map Literal Syntax

### Creating Maps

In XGo, you can create maps using curly braces `{}`:

```go
a := {"Hello": 1, "xsw": 3}     // map[string]int
b := {"Hello": 1, "xsw": 3.4}   // map[string]float64
c := {"Hello": 1, "xsw": "XGo"} // map[string]any
d := {}                         // map[string]any
```

### Automatic Type Inference

XGo automatically infers the complete map type `map[KeyType]ValueType` based on the literal syntax and values provided.

#### Type Inference Rules

Both `KeyType` and `ValueType` follow the same inference rules:

1. **All elements have the same type**: The type is that common type. Note that untyped literals (such as untyped integers and untyped floats) follow Go's conversion rules - untyped values can be implicitly converted to a common type when compatible (e.g., untyped integer literals like `1` can be converted to `float64` when mixed with untyped float literals like `3.4`)
2. **Not all elements have the same type**: The type is `any` (which can hold any value)

#### Empty Map Special Case

The empty map literal `{}` is a special case:
- `KeyType` is inferred as `string`
- `ValueType` is inferred as `any`

This provides the most flexible type for an empty map, allowing you to add any string-keyed values dynamically.

## Map Operations

### Getting Map Length

You can get the number of elements in a map using the `len` function:

```go
a := {"a": 1, "b": 2, "c": 3}
echo len(a)  // Output: 3
```

### Accessing Elements

XGo provides two ways to access map elements: bracket notation and field access notation.

#### Bracket Notation

The traditional way to access map elements is using the `[]` operator with a key:

```go
a := {"name": "Alice", "age": 25}
echo a["name"]  // Output: Alice
```

#### Field Access Notation

For string-keyed maps, XGo allows you to use dot notation when the key is a valid identifier:

```go
config := {"host": "localhost", "port": 8080}
echo config.host  // Output: localhost
echo config.port  // Output: 8080

// Equivalent to:
echo config["host"]
echo config["port"]
```

**Field access is pure syntax sugar** - `m.field` and `m["field"]` behave identically in all contexts.

##### When to Use Each Style

**Use field notation** (`m.field`) when:
- Keys are known at development time
- Keys are valid identifiers (letters, digits, underscores only)
- You want more readable code

**Use bracket notation** (`m["key"]`) when:
- Keys are computed at runtime
- Keys contain special characters, spaces, or start with digits
- You need explicit compatibility with standard Go

```go
// Field notation - clean and readable
user := {"name": "Alice", "age": 30}
echo user.name
echo user.age

// Bracket notation - necessary for dynamic or special keys
keyName := "name"
echo user[keyName]           // Dynamic key
echo user["first-name"]      // Key with hyphen
echo user["2024-score"]      // Key starting with digit
```

##### Nested Access

Field notation works seamlessly with nested maps:

```go
data := {
    "user": {
        "profile": {
            "name": "Alice",
            "age": 30,
        },
    },
}

// Clean nested access
echo data.user.profile.name  // Output: Alice

// Equivalent to:
echo data["user"]["profile"]["name"]
```

##### Working with `any` Type

Field notation also works with variables of type `any`, automatically treating them as `map[string]any`:

```go
var response any = {"status": "ok", "code": 200}
echo response.status  // Output: ok
echo response.code    // Output: 200
```

#### Safe Access with Comma-ok

When accessing uncertain data (such as from JSON or external APIs), use the comma-ok form to safely check if a path exists. The comma-ok form returns two values:
- The value itself (or zero value if path doesn't exist)
- A boolean indicating whether the access succeeded

```go
a := {"a": 1, "b": 0}

// Check if key exists
v, ok := a["c"]
echo v, ok  // Output: 0 false (key doesn't exist)

v, ok = a["b"]
echo v, ok  // Output: 0 true (key exists with value 0)

// Works with field notation too
v, ok = a.c
echo v, ok  // Output: 0 false

// Direct conditional check
if v, ok := a["c"]; ok {
    echo "Found:", v
} else {
    echo "Not found"  // Output: Not found
}
```

**With comma-ok, accessing non-existent paths never panics** - it simply returns `false`:

```go
data := {"user": {"name": "Alice"}}

// Safe single-level access
name, ok := data.user
if ok {
    echo "User found:", name
}

// Safe nested access
profile, ok := data.user.profile
if !ok {
    echo "Profile not found"  // This will print
}

// Safe access with type assertion
var response any = {"status": "ok", "code": 200}
code, ok := response.code.(int)
if ok {
    echo "Status code:", code
}
```

This is especially useful when working with dynamic data:

```go
var data any = {"user": "Alice"}

// Without comma-ok - may panic if structure is wrong
// name := data.user.profile.name  // Would panic!

// With comma-ok - safe, never panics
name, ok := data.user.profile.name
if !ok {
    echo "Path does not exist"  // Output: Path does not exist
    name = "Unknown"
}

// Processing API response
var apiResponse any = fetchFromAPI()

// Safely extract nested values
if userID, ok := apiResponse.data.user.id.(string); ok {
    processUser(userID)
} else {
    echo "Invalid response structure"
}

// With fallback values
city := "Unknown"
if c, ok := apiResponse.user.address.city.(string); ok {
    city = c
}
echo "City:", city
```

### Adding and Updating Elements

You can add new elements or update existing ones using either notation:

```go
a := {"a": 1, "b": 0}

// Using bracket notation
a["c"] = 100

// Using field notation
a.d = 200

echo a  // Output: map[a:1 b:0 c:100 d:200]
```

### Deleting Elements

Use the `delete` function to remove elements from a map:

```go
a := {"a": 1, "b": 0, "c": 100}
delete(a, "b")
echo a  // Output: map[a:1 c:100]
```

### Iterating Over Maps

XGo provides two forms of `for in` loop for iterating over maps:

#### Iterate Over Keys and Values

```go
m := {"x": 10, "y": 20, "z": 30}
for key, value in m {
    echo key, value
}
```

#### Iterate Over Values Only

```go
m := {"x": 10, "y": 20, "z": 30}
for value in m {
    echo value
}
```

## Common Patterns

### Configuration Maps

```go
config := {
    "host": "localhost",
    "port": 8080,
    "debug": true,
}

// Access with field notation
echo "Connecting to", config.host, "on port", config.port
```

### Processing JSON Responses

```go
var response any = parseJSON(apiData)

// Safe extraction with defaults
userID, ok := response.user.id.(string)
if !ok {
    userID = "guest"
}

userName, ok := response.user.name.(string)
if !ok {
    userName = "Anonymous"
}

echo "User:", userName, "(", userID, ")"
```

### Counting Occurrences

```go
counts := {}
for item in items {
    counts[item] = counts[item] + 1
}
```

### Lookup Tables

```go
statusCodes := {
    "ok": 200,
    "not_found": 404,
    "error": 500,
}

code := statusCodes.ok
echo code  // Output: 200
```

## Best Practices

1. **Use field notation for readability** when keys are known and are valid identifiers
2. **Use bracket notation** when keys are dynamic or contain special characters
3. **Use comma-ok form** when working with uncertain data structures (APIs, JSON, dynamic data)
4. Check for key existence before accessing values when the key might not exist
5. Initialize empty maps with `{}` when you plan to add elements dynamically
6. Use consistent value types when possible for type safety