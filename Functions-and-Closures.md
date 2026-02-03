# Functions and Closures

## Basic Function Definition

Functions in XGo are defined with clear type specifications for parameters and return values:

```go
func add(x int, y int) int {
    return x + y
}

echo add(2, 3) // 5
```

### Multiple Return Values

Functions can return multiple values simultaneously:

```go
func foo() (int, int) {
    return 2, 3
}

a, b := foo()
echo a // 2
echo b // 3
c, _ := foo() // ignore values using `_`
```

### Named Return Values

Return values can be named to simplify return statements:

```go
func sum(a ...int) (total int) {
    for x in a {
        total += x
    }
    return // no need to explicitly return named values that are already assigned
}

echo sum(2, 3, 5) // 10
```

## Optional Parameters

XGo supports optional parameters using the `T?` syntax. Optional parameters default to their type's zero value:

```go
func greet(name string, count int?) {
    if count == 0 {
        count = 1
    }
    for i := 0; i < count; i++ {
        echo "Hello,", name
    }
}

greet "Alice", 3  // prints "Hello, Alice" three times
greet "Bob"       // prints "Hello, Bob" once (uses default value)
```

Optional parameters are denoted by adding `?` after the parameter type. The default value is always the zero value of that type (e.g., `0` for integers, `""` for strings, `false` for booleans).

```go
func connect(host string, port int?, secure bool?) {
    if port == 0 {
        port = 80
    }
    echo "Connecting to", host, "on port", port, "secure:", secure
}

connect "example.com", 443, true  // Connecting to example.com on port 443 secure: true
connect "example.com"             // Connecting to example.com on port 80 secure: false
```

## Variadic Parameters

Use the `...` syntax to define variadic functions that accept variable numbers of arguments:

```go
func sum(a ...int) int {
    total := 0
    for x in a {
        total += x
    }
    return total
}

echo sum(2, 3, 5) // 10
```

## Keyword Arguments

XGo supports keyword arguments syntax for improved code readability and expressiveness. When calling functions with many parameters, you can use `key=value` syntax.

### Using Maps for Keyword Arguments

```go
func process(opts map[string]any?, args ...any) {
    if name, ok := opts["name"]; ok {
        echo "Name:", name
    }
    if age, ok := opts["age"]; ok {
        echo "Age:", age
    }
    echo "Args:", args
}

process name = "Ken", age = 17              // keyword parameters only
process "extra", 1, name = "Ken", age = 17  // variadic parameters first, then keyword parameters
process                                     // all parameters optional
```

### Using Structs for Keyword Arguments

Structs provide type safety for keyword parameters:

```go
type Config struct {
    Timeout    int
    MaxRetries int
    Debug      bool
}

func run(cfg *Config?) {
    timeout := 30
    maxRetries := 3
    debug := false
    if cfg != nil {
        if cfg.Timeout > 0 {
            timeout = cfg.Timeout
        }
        if cfg.MaxRetries > 0 {
            maxRetries = cfg.MaxRetries
        }
        debug = cfg.Debug
    }
    echo "Timeout:", timeout, "MaxRetries:", maxRetries, "Debug:", debug
}

run timeout = 60, maxRetries = 5           // lowercase field names work
run Timeout = 10, Debug = true             // uppercase field names work too
run                                        // uses default values
```

**Key Rules:**
- The keyword parameter must be an optional parameter
- The keyword parameter must be the last parameter (without variadic) or second-to-last (with variadic)
- When calling a function, keyword arguments must be placed after all normal parameters (including variadic parameters)

## Higher-Order Functions

Functions can be passed as parameters to other functions:

```go
func square(x float64) float64 {
    return x*x
}

func abs(x float64) float64 {
    if x < 0 {
        return -x
    }
    return x
}

func transform(a []float64, f func(float64) float64) []float64 {
    return [f(x) for x in a]
}

y := transform([1, 2, 3], square)
echo y // [1 4 9]

z := transform([-3, 1, -5], abs)
echo z // [3 1 5]
```

## Lambda Expressions

XGo provides lambda expression syntax for defining anonymous functions, offering a concise and modern approach to closures.

### Single-Line Lambda

Use the `=>` syntax for simple, single-expression anonymous functions:

```go
func transform(a []float64, f func(float64) float64) []float64 {
    return [f(x) for x in a]
}

y := transform([1, 2, 3], x => x*x)
echo y // [1 4 9]
```

### Multi-Line Lambda

Use `=> { ... }` syntax for anonymous functions with multiple statements:

```go
z := transform([-3, 1, -5], x => {
    if x < 0 {
        return -x
    }
    return x
})
echo z // [3 1 5]
```

Lambda expressions provide elegant, readable syntax for creating inline functions, making your code more concise and expressive.

## Summary

XGo's function system combines powerful features:
- Standard function definitions with multiple return values
- Optional and variadic parameters for flexibility
- Keyword arguments for improved readability
- Higher-order functions for functional programming patterns
- Clean lambda expression syntax for closures

These features work together to create a versatile and expressive function system suitable for modern programming needs.