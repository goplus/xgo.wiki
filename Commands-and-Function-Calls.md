In XGo, there's a fundamental unity beneath seemingly different syntactic forms: **commands, function calls, and operators are all essentially function invocations**. This unified model makes the language both intuitive for beginners and consistent for experienced programmers.

## The Unified Function Model

Consider these three ways to write the same thing:

```go
echo "Hello"           // Command style
echo("Hello")          // Function call style
3 + 4                  // Operator (conceptually +(3, 4))
```

All three are function invocations at their core. The different syntaxes simply provide flexibility in how you express intent.

### Command Style: Natural and Intuitive

Commands look like natural language instructions:

```go
echo "Hello world"
println "Temperature:", 25.5
time.sleep 2*time.Second
```

**Key characteristic:** Parentheses are optional. Arguments follow the command naturally, making code read like sentences.

### Function Call Style: Explicit and Familiar

Function calls use traditional syntax with mandatory parentheses:

```go
echo("Hello world")
println("Temperature:", 25.5)
time.sleep(2*time.Second)
```

**Key characteristic:** Explicit parentheses make nesting and composition clearer in complex expressions.

### Operators: Syntactic Sugar

Operators are just a convenient shorthand for function calls:

```go
3 + 4        // Really means +(3, 4)
x * y        // Really means *(x, y)
a == b       // Really means ==(a, b)
```

This uniform treatment means you're always calling functions—the syntax just varies for convenience.

## Categories of Functions

Functions in XGo come from three sources, each accessed slightly differently:

### 1. Built-in Functions

Built-in functions are always available without any imports. They're part of the language core.

#### Input/Output Functions

```go
echo "Hello", "World"     // Output with spaces and newline
print "Hello", "World"    // Output without spaces, no newline
```

Both forms work identically:
```go
echo "Result:", 42         // Command style
echo("Result:", 42)        // Function call style
```

**Difference between `echo` and `print`:**
- `echo` adds spaces between arguments and ends with a newline
- `print` concatenates arguments directly without spaces or newline

```go
echo "A", "B", "C"    // Output: A B C\n
print "A", "B", "C"   // Output: ABC
```

#### Error Handling

```go
panic "Something went wrong!"
panic("Fatal error: division by zero")
```

The `panic` function stops program execution immediately—use it for unrecoverable errors.

### 2. Package Functions

Functions from packages are accessed through import and qualified names.

#### Importing Packages

Place all imports at the beginning of your file:

```go
import "math"
import "time"
```

Or use the grouped form:

```go
import (
    "math"
    "time"
)
```

#### Using Package Functions

Access package functions with dot notation: `packageName.functionName`

```go
import "math"

echo math.sqrt(16)        // Square root: 4
echo math.pow(2, 3)       // Power: 8
echo math.abs(-5)         // Absolute value: 5
```

**Case flexibility:** XGo allows both uppercase and lowercase when calling package functions:

```go
math.sqrt(16)    // Recommended
math.Sqrt(16)    // Also works—same function
```

**Omitting parentheses:** For zero-parameter functions, parentheses are optional:

```go
import "time"

echo time.now        // Current time (no parentheses needed)
echo time.now()      // Same thing with explicit call
```

#### Common Package Examples

**Math operations:**
```go
import "math"

math.sqrt(16)              // 4
math.pow(2, 8)             // 256
math.max(10, 20)           // 20
math.min(10, 20)           // 10
math.Pi                    // 3.141592653589793 (constant, not a function)
```

**Time operations:**
```go
import "time"

time.now                   // Current timestamp
time.sleep 2*time.Second   // Pause for 2 seconds
```

**Note on constants:** Packages also provide constants like `math.Pi` and `time.Second`. These are accessed the same way as functions but represent fixed values rather than executable code.

### 3. Methods: Functions Belonging to Objects

Methods are functions that operate on specific objects. They're called using dot notation: `object.method()`

Think of methods as actions an object can perform. A string can be converted to uppercase, a time can tell you what day of the week it is.

#### String Methods

Strings have built-in methods for common operations:

```go
"Hello".len              // 5 (length of string)
"Hello".toUpper          // "HELLO"
"Hello".toLower          // "hello"
"Go".repeat(3)           // "GoGoGo"
"Hello".replaceAll("l", "L")  // "HeLLo"
```

**Zero-parameter methods:** Like package functions, methods without parameters can omit parentheses:

```go
"Hello".len        // Parentheses optional
"Hello".len()      // Explicit call—same result
```

**Methods with parameters:** Require parentheses:

```go
"Go".repeat(3)                    // Must use parentheses
"Hello".replaceAll("l", "L")      // Must use parentheses
```

#### Time Methods

Time objects returned from `time.now` have methods to extract components:

```go
import "time"

now := time.now

echo now.weekday      // e.g., "Wednesday"
echo now.year         // e.g., 2025
echo now.month        // e.g., "February"
echo now.day          // e.g., 15
echo now.hour         // e.g., 14 (24-hour format, UTC)
echo now.minute       // e.g., 30
echo now.second       // e.g., 45
```

All these methods work without parentheses since they take no parameters.

**Chaining method calls:**

```go
import "time"

echo time.now.weekday         // Current day of week
echo time.now.year            // Current year
```

## Understanding the Dot Notation

The dot (`.`) connects an object to its method or a package to its function:

```go
// Package.function
math.sqrt(16)
time.now

// Object.method
"Hello".toUpper
time.now.weekday
```

Both follow the same pattern, making the language consistent and predictable.

## Practical Examples

### Combining Different Function Types

```go
import "math"
import "time"

// Built-in + Package function
echo "Square root of 25 is", math.sqrt(25)

// Package function + Method
echo "Today is", time.now.weekday

// Operator + Built-in + String method
result := 3 + 4
echo "Result: " + result.toString
```

### Command vs. Function Call Style

Use command style for simple, top-level statements:

```go
echo "Starting calculation..."
result := math.sqrt(144)
echo "Result:", result
```

Use function call style for nested expressions:

```go
// Clear nesting with explicit parentheses
echo math.sqrt(math.pow(3, 2) + math.pow(4, 2))  // Pythagorean theorem

// String method in expression
name := "alice"
echo "Hello, " + name.toUpper()
```

### Real-World Example

```go
import "time"
import "math"

// Get current time details
now := time.now
echo "Current time:", now
echo "Day:", now.weekday
echo "Date:", now.year, "-", now.month, "-", now.day

// Wait a bit
time.sleep 2*time.Second

// Do some calculations
value := math.pow(2, 10)
echo "2^10 =", value
echo "Square root:", math.sqrt(value)

// String manipulation
message := "processing complete"
echo message.toUpper()
```

## Key Takeaways

1. **Everything is a function call** at the semantic level—commands and operators are just convenient syntax
2. **Built-in functions** like `echo` and `print` are always available
3. **Package functions** require imports and use `package.function` syntax
4. **Methods** are functions that belong to objects, using `object.method` syntax
5. **Parentheses are optional** for zero-parameter functions and commands
6. **Case doesn't matter** when calling package functions (both `math.sqrt` and `math.Sqrt` work)

This unified model means once you understand one form, you understand them all. Whether you write `echo "Hello"` or `echo("Hello")` or call `time.now` or `time.now()`, you're invoking functions—just with different syntactic styles suited to different situations.
