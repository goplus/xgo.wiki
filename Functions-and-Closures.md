## Basic Function Definition

Functions in XGo are defined with clear type specifications for parameters and return values:

```go
func add(x int, y int) int {
    return x + y
}

echo add(2, 3) // 5
```

### Parameter List Rules

When multiple consecutive parameters share the same type, you can combine them for more concise syntax:

```go
// Verbose form: each parameter has its own type
func add(x int, y int) int {
    return x + y
}

// Concise form: parameters of the same type can be grouped
func add(x, y int) int {
    return x + y
}

// Mixed types require separate declarations
func greet(firstName, lastName string, age int) {
    echo firstName, lastName, "is", age, "years old"
}
```

The same grouping rule applies to return values:

```go
// Multiple return values of the same type can be grouped
func minMax(a, b int) (min, max int) {
    if a < b {
        return a, b
    }
    return b, a
}

// Mixed return types require separate declarations
func divide(a, b float64) (result float64, err error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

**Key points:**
- Parameters or return values of the same type can be grouped: `x, y int` instead of `x int, y int`
- Different types must be declared separately
- This rule applies to both parameter lists and return value lists
- Grouping improves readability without changing functionality

### Functions Without Return Values

Functions don't always need to return values. When a function performs an action without producing a result, you can omit the return type:

```go
func greet(name string) {
    echo "Hello,", name
}

greet("Alice") // Hello, Alice
```

You can also explicitly return early from such functions using a bare `return` statement:

```go
func printPositive(x int) {
    if x <= 0 {
        return // exit early if condition not met
    }
    echo "Positive number:", x
}

printPositive(5)  // Positive number: 5
printPositive(-3) // (prints nothing)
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

### Using Tuples for Keyword Arguments

Tuples provide a lightweight, type-safe alternative for keyword parameters. Since tuple fields are compile-time aliases and tuples use function-like initialization syntax, they integrate naturally with XGo's keyword argument system:

```go
type Config (timeout int, maxRetries int, debug bool)

func run(cfg Config?) {
    timeout := 30
    maxRetries := 3
    debug := false
    if cfg != (0, 0, false) {  // check if non-zero tuple was provided
        if cfg.timeout > 0 {
            timeout = cfg.timeout
        }
        if cfg.maxRetries > 0 {
            maxRetries = cfg.maxRetries
        }
        debug = cfg.debug
    }
    echo "Timeout:", timeout, "MaxRetries:", maxRetries, "Debug:", debug
}

run timeout = 60, maxRetries = 5           // lowercase field names work
run Timeout = 10, Debug = true             // uppercase field names work too
run                                        // uses default values
```

**Advantages of using tuples:**
- Lightweight syntax aligned with function calls
- Compile-time field name checking
- No runtime reflection overhead
- Consistent with XGo's unified initialization philosophy

**Note:** While tuples work well for simple keyword argument scenarios, remember that tuple field names are erased at runtime (becoming `X_0`, `X_1`, etc. in reflection). For complex configurations requiring runtime reflection or serialization, consider using structs instead.

### Using Structs for Keyword Arguments

Structs provide type safety and full runtime reflection support for keyword parameters:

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
- Functions without return values for action-oriented operations
- Optional and variadic parameters for flexibility
- Keyword arguments with maps, tuples, or structs for improved readability
- Higher-order functions for functional programming patterns
- Clean lambda expression syntax for closures

These features work together to create a versatile and expressive function system suitable for modern programming needs.