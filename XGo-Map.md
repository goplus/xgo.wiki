## Overview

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

#### Key Type Inference

When using the `{}` syntax, the key type is always inferred as `string`.

#### Value Type Inference

The value type is determined by analyzing all values in the map literal:

1. **Empty map**: Inferred as `any` (the most flexible type)
2. **All values have the same type**: The value type is that common type
3. **Values have compatible untyped literals**: The value type is determined by the untyped literal conversion rules (e.g., untyped integers like `1` can be converted to `float64` when appearing with untyped floats like `3.4`)
4. **Values have incompatible types**: The value type is `any` (which can hold any value)

The inference algorithm finds the most specific type that can accommodate all values in the literal, preferring concrete types over `any` when possible.

### Key Type

All map literals using the `{}` syntax have `string` keys.

## Map Operations

### Accessing Elements

```go
m := {"name": "Alice", "age": 30}
name := m["name"]  // "Alice"
```

### Adding Elements

```go
m := {"count": 1}
m["new"] = 3        // Add new key-value pair
```

### Updating Elements

```go
m := {"count": 1}
m["count"] = 2      // Update existing value
```

### Deleting Elements

```go
m := {"a": 1, "b": 2}
delete(m, "a")      // Remove key "a"
```

### Checking Key Existence

```go
m := {"active": true}
value, exists := m["active"]
if exists {
    // key exists
}
```

### Iterating Over Maps

```go
m := {"x": 10, "y": 20, "z": 30}
for key, value := range m {
    println(key, value)
}
```

### Getting Map Length

```go
m := {"a": 1, "b": 2, "c": 3}
length := len(m)  // 3
```

## Examples

### Homogeneous Integer Values

```go
scores := {"math": 95, "english": 88, "science": 92}
// Type: map[string]int
```

### Homogeneous Float Values

```go
prices := {"apple": 1.5, "banana": 0.8, "orange": 2.0}
// Type: map[string]float64
```

### Mixed Untyped Numeric Literals

```go
measurements := {"count": 10, "average": 7.5}
// Type: map[string]float64 (untyped int literal converted to float64)
```

### Homogeneous String Values

```go
labels := {"title": "Hello", "subtitle": "World"}
// Type: map[string]string
```

### Homogeneous Boolean Values

```go
flags := {"debug": true, "verbose": false}
// Type: map[string]bool
```

### Mixed Typed Values

```go
var x int = 10
mixed := {"a": x, "b": 3.4}
// Type: map[string]any (typed int and untyped float are incompatible)
```

### Heterogeneous Types

```go
person := {
    "name": "Bob",
    "age": 25,
    "active": true,
}
// Type: map[string]any
```

### Empty Maps

```go
config := {}
config["debug"] = true
config["timeout"] = 30
config["server"] = "localhost"
// Type: map[string]any
```

### Nested Maps

```go
data := {
    "user": {"name": "Alice", "id": 123},
    "settings": {"theme": "dark", "notifications": true},
}
// Type: map[string]any
```

## Common Patterns

### Configuration Maps

```go
config := {
    "host": "localhost",
    "port": 8080,
    "debug": true,
}
```

### Counting Occurrences

```go
counts := {}
for _, item := range items {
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
```

## Best Practices

1. Use descriptive key names for better code readability
2. Check for key existence before accessing values when the key might not exist
3. Initialize empty maps with `{}` when you plan to add elements dynamically
4. Use consistent value types when possible for type safety