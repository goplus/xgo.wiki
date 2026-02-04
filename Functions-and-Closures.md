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

Variadic parameters allow functions to accept a variable number of arguments of the same type using the `...` syntax:

```go
func sum(a ...int) int {
    total := 0
    for x in a {
        total += x
    }
    return total
}

echo sum(2, 3, 5)       // 10
echo sum(1, 2, 3, 4, 5) // 15
echo sum()              // 0
```

Inside the function, the variadic parameter behaves as a slice of the specified type.

### Parameter Positioning Rules

**Important:** The variadic parameter must be the last parameter in the function signature, appearing after all regular parameters and optional parameters:

```go
// ✓ Correct: variadic parameter is last
func log(level string, verbose bool?, messages ...string) {
    // ...
}

// ✗ Wrong: variadic parameter must be last
func log(messages ...string, level string) {  // Error!
    // ...
}

// ✗ Wrong: variadic parameter must be after optional parameters
func log(messages ...string, verbose bool?) {  // Error!
    // ...
}
```

### Combining Regular and Variadic Parameters

```go
func log(level string, messages ...string) {
    echo "[" + level + "]", strings.Join(messages, " ")
}

log("INFO", "Server", "started", "successfully")
// Output: [INFO] Server started successfully
```

### Passing Slices to Variadic Parameters

Use the `...` suffix to pass an existing slice to a variadic parameter:

```go
func max(nums ...int) int {
    if len(nums) == 0 {
        return 0
    }
    maxVal := nums[0]
    for _, n in nums[1:] {
        if n > maxVal {
            maxVal = n
        }
    }
    return maxVal
}

numbers := []int{3, 7, 2, 9, 1}
echo max(numbers...)  // 9
echo max(5, 8, 3)     // 8
```

### Practical Examples

```go
// String formatting
func format(template string, args ...any) string {
    result := template
    for i, arg in args {
        placeholder := "{" + string(i) + "}"
        result = strings.Replace(result, placeholder, fmt.Sprint(arg), 1)
    }
    return result
}

echo format("Hello {0}, you have {1} messages", "Alice", 5)
// Output: Hello Alice, you have 5 messages

// Building queries
func buildQuery(table string, columns ...string) string {
    if len(columns) == 0 {
        return "SELECT * FROM " + table
    }
    return "SELECT " + strings.Join(columns, ", ") + " FROM " + table
}

echo buildQuery("users", "name", "email")  // SELECT name, email FROM users
```

## Keyword Arguments

XGo supports keyword arguments syntax for improved code readability and expressiveness. When calling functions with many parameters, you can use `key = value` syntax.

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

**Best for:** Dynamic or extensible parameter sets, diverse parameter types, runtime parameter checking.

### Using Tuples for Keyword Arguments

```go
type Config (timeout, maxRetries int, debug bool)

func run(task int, cfg Config?) {
    if cfg.timeout == 0 {
        cfg.timeout = 30
    }
    if cfg.maxRetries == 0 {
        cfg.maxRetries = 3
    }
    echo "timeout:", cfg.timeout, "maxRetries:", cfg.maxRetries, "debug:", cfg.debug
    echo "task:", task
}

run 100, timeout = 60, maxRetries = 5
run 200
```

**Best for:** Fixed parameter sets with known types, compile-time validation, optimal performance. **Recommended for most use cases.**

**Note:** Tuple field names must match exactly as defined - no automatic case conversion is performed.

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

**Best for:** Go codebase compatibility, struct features (methods, embedding, tags), runtime reflection needs.

### Rules and Best Practices

**Syntax Rules:**

1. **Parameter Position Requirements**
   - The keyword parameter must be an optional parameter (marked with `?`)
   - The keyword parameter must be the last parameter, or second-to-last when variadic parameters are present
   
2. **Call Order Requirements**
   - When calling a function, keyword arguments must be placed after all normal parameters (including variadic parameters)

```go
// ✓ Correct call order
process "value", key1 = "a", key2 = "b"
process "v1", "v2", key = "x"

// ✗ Wrong call order
process key = "x", "value"  // keyword arguments must come last
```

**Type Selection:**

- **Use Map** when you need dynamic parameters or runtime flexibility
- **Use Tuple** for most cases - lightweight, compile-time validated, optimal performance (recommended)
- **Use Struct** when you need Go compatibility or struct-specific features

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

Lambda expressions provide a concise and elegant way to define anonymous functions inline. XGo supports both single-line and multi-line lambda syntax, making your code more expressive and readable.

### Single-Line Lambda Syntax

The basic syntax for single-line lambdas uses the `=>` operator:

```go
parameter => expression
```

This is perfect for simple transformations and one-line operations:

```go
func transform(a []float64, f func(float64) float64) []float64 {
    return [f(x) for x in a]
}

// Square each element
y := transform([1, 2, 3], x => x*x)
echo y // [1 4 9]

// Double each element
z := transform([1, 2, 3], x => x*2)
echo z // [2 4 6]

// Convert to percentage
percentages := transform([0.25, 0.5, 0.75], x => x*100)
echo percentages // [25 50 75]
```

### Multiple Parameters

Lambdas can accept multiple parameters by wrapping them in parentheses:

```go
func combine(a, b []int, f func(int, int) int) []int {
    result := []int{}
    for i := 0; i < len(a) && i < len(b); i++ {
        result = append(result, f(a[i], b[i]))
    }
    return result
}

// Add corresponding elements
sums := combine([1, 2, 3], [4, 5, 6], (x, y) => x + y)
echo sums // [5 7 9]

// Multiply corresponding elements
products := combine([2, 3, 4], [5, 6, 7], (x, y) => x * y)
echo products // [10 18 28]

// Find maximum of pairs
maxValues := combine([3, 7, 2], [5, 4, 8], (x, y) => {
    if x > y {
        return x
    }
    return y
})
echo maxValues // [5 7 8]
```

### Multi-Line Lambda Syntax

For more complex logic, use the multi-line syntax with curly braces:

```go
(parameters) => {
    // multiple statements
    return result
}
```

Example with conditional logic:

```go
// Absolute value transformation
z := transform([-3, 1, -5], x => {
    if x < 0 {
        return -x
    }
    return x
})
echo z // [3 1 5]

// Categorize numbers
categories := transform([15, 45, 75], score => {
    if score >= 70 {
        return 100.0  // A grade
    }
    if score >= 50 {
        return 75.0   // B grade
    }
    return 50.0       // C grade
})
echo categories // [50 75 100]
```

### Lambda Expressions in Collections

Lambdas work seamlessly with collection operations:

```go
// Filtering with lambdas
numbers := [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens := filter(numbers, x => x % 2 == 0)
echo evens // [2 4 6 8 10]

// Mapping with complex logic
type Person struct {
    Name string
    Age  int
}

people := []Person{
    {"Alice", 25},
    {"Bob", 17},
    {"Charlie", 30},
}

adults := filter(people, p => p.Age >= 18)
names := map(adults, p => p.Name)
echo names // ["Alice" "Charlie"]
```

### Capturing Variables (Closures)

Lambda expressions can capture variables from their surrounding scope, creating closures:

```go
func multiplier(factor int) func(int) int {
    return x => x * factor  // captures 'factor' from outer scope
}

double := multiplier(2)
triple := multiplier(3)

echo double(5)  // 10
echo triple(5)  // 15
```

More complex closure example:

```go
func counter(start int) func() int {
    count := start
    return () => {
        count++
        return count
    }
}

c1 := counter(0)
c2 := counter(10)

echo c1()  // 1
echo c1()  // 2
echo c2()  // 11
echo c1()  // 3
echo c2()  // 12
```

### Practical Applications

**Sorting with Custom Comparators:**

```go
type Product struct {
    Name  string
    Price float64
}

products := []Product{
    {"Laptop", 1200},
    {"Mouse", 25},
    {"Keyboard", 80},
}

// Sort by price
sort.Slice(products, (i, j) => products[i].Price < products[j].Price)

// Sort by name length
sort.Slice(products, (i, j) => len(products[i].Name) < len(products[j].Name))
```

**Event Handlers:**

```go
func onClick(handler func(x, y int)) {
    // Simulate click at position
    handler(100, 200)
}

onClick((x, y) => {
    echo "Clicked at position:", x, y
    if x > 50 && y > 50 {
        echo "Click in bottom-right quadrant"
    }
})
```

**Data Pipeline Processing:**

```go
// Build a processing pipeline
func pipeline(data []int, operations ...func(int) int) []int {
    result := data
    for _, op in operations {
        result = [op(x) for x in result]
    }
    return result
}

data := [1, 2, 3, 4, 5]
processed := pipeline(
    data,
    x => x * 2,        // double
    x => x + 10,       // add 10
    x => x * x,        // square
)
echo processed // [144 196 256 324 400]
```

**Error Handling with Lambdas:**

```go
func tryCatch(operation func() error, onError func(error)) {
    if err := operation(); err != nil {
        onError(err)
    }
}

tryCatch(
    () => {
        // risky operation
        return someRiskyFunction()
    },
    err => {
        echo "Error occurred:", err
        // log or handle error
    },
)
```

### Lambda Type Inference

XGo can infer lambda parameter types from context:

```go
// Explicit type
transform([1, 2, 3], (x int) => x * 2)

// Type inference (preferred)
transform([1, 2, 3], x => x * 2)

// Return type is always inferred
compute := (x, y) => {
    result := x * y + 10
    return result  // type inferred from expression
}
```

### Best Practices

1. **Use single-line lambdas for simple transformations** - They're more readable and concise
2. **Use multi-line lambdas when logic requires multiple statements** - Don't force complex logic into one line
3. **Name lambda parameters meaningfully** - Even though they're short-lived, clear names improve readability
4. **Avoid deeply nested lambdas** - Extract complex lambdas into named functions when needed
5. **Be mindful of closure captures** - Captured variables can lead to unexpected behavior if mutated

### Comparison with Traditional Functions

```go
// Traditional function
func square(x float64) float64 {
    return x * x
}
result1 := transform([1, 2, 3], square)

// Lambda expression (more concise for simple cases)
result2 := transform([1, 2, 3], x => x*x)

// Both produce the same result: [1 4 9]
```

Lambda expressions shine when:
- The function is used only once
- The logic is simple and self-explanatory
- You want to keep related code together
- Creating a named function would add unnecessary verbosity

Traditional functions are better when:
- The function is reused multiple times
- The logic is complex and benefits from a descriptive name
- You want to document the function's purpose with comments
- The function is part of a public API

## Summary

XGo's function system combines powerful features:
- Standard function definitions with multiple return values
- Functions without return values for action-oriented operations
- Optional parameters for flexible function calls
- Comprehensive variadic parameters for variable-length argument lists
- Keyword arguments with maps, tuples, or structs for improved readability
- Higher-order functions for functional programming patterns
- Elegant and expressive lambda expressions for inline function definitions
- Closures for capturing and maintaining state

These features work together to create a versatile and expressive function system that supports both traditional imperative programming and modern functional programming paradigms.