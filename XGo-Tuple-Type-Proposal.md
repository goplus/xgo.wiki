## Abstract

This proposal suggests introducing tuple types in XGo as syntactic sugar to simplify multi-value returns, channel transmissions, and map value handling. Tuples are essentially a syntactic simplification of anonymous structs, providing clearer multi-value semantics.

## Motivation

Although Go supports multi-value returns, it lacks unified multi-value type representations in the following scenarios:

1. **Transmitting multiple values through channels**: Currently requires defining structs or using multiple channels
2. **Storing multiple values in maps**: Requires explicit struct type definitions
3. **Functional programming**: Lacks lightweight value composition mechanisms

Introducing tuples can provide more flexible multi-value handling while maintaining Go's simplicity.

## Design Specification

### Basic Equivalence Relations

Tuple types are syntactic sugar for the following structs:

```go
()                                     ≡ struct{}
(T)                                    ≡ T
(name T)                               ≡ T
(T0, T1, ..., TN)                      ≡ struct{ _0 T0; _1 T1; ...; _N TN }
(name0 T0, name1 T1, ..., nameN TN)    ≡ struct{ _0 T0; _1 T1; ...; _N TN }
```

**Core Principles**:
- Empty tuple `()` is equivalent to an empty struct
- Single-element tuples degenerate to the type itself (avoiding nesting)
  - `(100)` is completely equivalent to `100`
  - `(T)` and `(name T)` both degenerate to `T`
- Multi-element tuples map to struct fields named by ordinal numbers
- **Names in named tuples are only valid during compilation**; the runtime structure still uses ordinal fields
- **Type shorthand**: Consecutive fields of the same type can be abbreviated, following Go function parameter syntax
  - `(x int, y int)` can be written as `(x, y int)`
  - `(a, b, c string, d int)` is equivalent to `(a string, b string, c string, d int)`

### Compile-Time Semantics of Named Fields

**Critical Specification**: Named fields in tuples (such as `name0 T0`) are compile-time aliases that are uniformly converted to ordinal fields after compilation.

#### Naming Rules

```go
// Declaration
type Point (x int, y int)
// Can be abbreviated as
type Point (x, y int)

// Equivalent runtime structure
type Point struct {
    _0 int  // corresponds to x
    _1 int  // corresponds to y
}

// Compile-time equivalence
v.x    ≡ v._0
v.y    ≡ v._1
```

#### Type Shorthand Syntax

Following Go's function parameter syntax, consecutive fields of the same type can share a type declaration:

```go
// Full form
type Point3D (x int, y int, z int)

// Abbreviated form (recommended)
type Point3D (x, y, z int)

// Both are equivalent to
type Point3D struct {
    _0 int  // x
    _1 int  // y
    _2 int  // z
}

// Mixed types
type Person (firstName, lastName string, age int, active bool)
// Equivalent to
type Person (firstName string, lastName string, age int, active bool)

// Complex example
type Record (id int, name, description string, count, total int, valid bool)
// Expands to
type Record (id int, name string, description string, count int, total int, valid bool)
```

#### Compile-Time Transformation Examples

```go
// Source code
type Result (value int, err error)

func process() Result {
    return Result{42, nil}  // Positional construction
    // or
    return Result{value: 42, err: nil}  // Named field construction
}

result := process()
println(result.value)  // Compile-time conversion to result._0
println(result.err)    // Compile-time conversion to result._1

// Equivalent compiled code
type Result struct {
    _0 int    // value
    _1 error  // err
}

func process() Result {
    return Result{_0: 42, _1: nil}
    // Both construction styles compile to the same thing
}

result := process()
println(result._0)
println(result._1)
```

#### Access Semantics

1. **Ordinal access (always valid)**:
   ```go
   v := (10, "hello", true)
   a := v._0  // 10
   b := v._1  // "hello"
   c := v._2  // true
   ```

2. **Named access (compile-time conversion)**:
   ```go
   type Person (name string, age int)
   p := Person{"Alice", 30}  // Positional construction
   
   // Both access methods are equivalent at compile time
   println(p.name)  // Compiler converts to p._0
   println(p._0)    // Direct access
   
   println(p.age)   // Compiler converts to p._1
   println(p._1)    // Direct access
   ```

3. **Mixed access**:
   ```go
   type Data (x, y, z int)  // Using type shorthand
   d := Data{1, 2, 3}
   
   // Can mix named and ordinal access
   sum := d.x + d._1 + d.z  // Equivalent to d._0 + d._1 + d._2
   ```

#### Reflection Behavior

Since names are only valid at compile time, reflection can only see ordinal fields:

```go
type Point (x int, y int)
p := Point(3, 4)

t := reflect.TypeOf(p)
for i := 0; i < t.NumField(); i++ {
    field := t.Field(i)
    println(field.Name)  // Output: "_0", "_1"
}

// Reflection cannot access compile-time names like "x", "y"
```

#### Handling Name Conflicts

Ordinal field names `_0`, `_1`, ... are reserved and cannot be used as user-defined field names:

```go
// Invalid: cannot use reserved ordinal names
type Bad (_0 int, _1 string)  // Compile error

// Invalid: name conflicts with ordinal
type Invalid (x int, _1 string)  // Compile error

// Valid: all user-defined names
type Good (x int, y string)  // OK

// Valid: all ordinals (anonymous tuple)
type Good (int, string)  // OK
```

#### Type Compatibility

Two tuple types can be assigned to each other when structurally equivalent, regardless of naming differences:

```go
type Point (x, y int)      // Using type shorthand
type Coordinate (lng, lat int)

var p Point = Point{3, 4}
var c Coordinate = Coordinate(p)  // OK: same structure (int, int)

// At runtime, both are struct{ _0 int; _1 int }
```

However, tuples with different structures are incompatible:

```go
type Point2D (x, y int)
type Point3D (x, y, z int)

var p2 Point2D = Point2D{1, 2}
var p3 Point3D = Point3D(p2)  // Compile error: different structure
```

#### Single-Element Tuple Equivalence

Single-element tuples completely degenerate to their base type:

```go
type Wrapper (value int)

var w Wrapper = 100       // OK: (value int) ≡ int
var x int = Wrapper{42}   // OK: can assign back to int

// Parenthesized expressions are just regular expressions
y := (100)                // y is int, not a tuple
z := (100 + 200)          // z is int, value 300

// All of these are completely equivalent
var a int = 42
var b Wrapper = 42
var c (int) = 42
var d (value int) = 42
// a, b, c, d are all just int at runtime
```

### Type Declarations

```go
// Channel type
var c chan (int, string, bool)
// Equivalent to: var c chan struct{ _0 int; _1 string; _2 bool }

// Map type
var m map[string](int, error)
// Equivalent to: var m map[string]struct{ _0 int; _1 error }

// Named tuple (compile-time names)
type Result (value int, err error)
// Equivalent to: type Result struct{ _0 int; _1 error }
// Access: result.value compiles to result._0

// Slice type
var pairs [](string, int)
```

### Value Construction

```go
// Anonymous construction (by position)
t := (42, "hello", true)
// Equivalent to: t := struct{...}{_0: 42, _1: "hello", _2: true}

// Named tuple construction using standard struct literal syntax
type Point (x, y int)
p1 := Point{3, 4}      // Positional
p2 := Point{x: 3, y: 4} // Named fields (compiles to Point{_0: 3, _1: 4})
p3 := Point{y: 4, x: 3} // Order doesn't matter with named fields

// Anonymous tuple literal
pairs := [](string, int){
    ("a", 1),  // Parentheses are optional for clarity
    ("b", 2),
}

// Standard Go struct literal syntax works because tuples ARE structs
type Person (name string, age int)
alice := Person{name: "Alice", age: 30}  // Compiles to Person{_0: "Alice", _1: 30}
bob := Person{"Bob", 25}                 // Positional also works
```

### Unpacking Syntax

This is the core feature of tuples—support for automatic unpacking:

#### Channel Receive

```go
var c chan (int, string, bool)

// Method 1: Receive entire tuple
v := <-c              // v's type is (int, string, bool)
v, ok := <-c          // v is tuple, ok is bool

// Method 2: Automatic unpacking
v0, v1, v2 := <-c     // Directly unpack into three separate variables
v0, v1, v2, ok := <-c // Unpacking + receive status check

// Field access (ordinal)
println(v._0, v._1, v._2)

// If it's a named tuple
type Message (id int, content string, priority bool)
var mc chan Message

msg := <-mc
println(msg.id)       // Compiles to msg._0
println(msg.content)  // Compiles to msg._1
```

#### Map Access

```go
var m map[string](int, error)

// Method 1: Receive entire tuple
result := m["key"]           // result's type is (int, error)
result, ok := m["key"]       // result is tuple, ok is bool

// Method 2: Automatic unpacking
value, err := m["key"]       // Direct unpacking
value, err, ok := m["key"]   // Unpacking + existence check

// Assignment
m["key"] = (42, nil)

// Named tuple example
type CacheEntry (data interface{}, expiry time.Time)
var cache map[string]CacheEntry

entry := cache["key"]
println(entry.data)    // Compiles to entry._0
println(entry.expiry)  // Compiles to entry._1
```

#### Function Return Values

```go
// Function declaration (existing multi-return syntax remains unchanged)
func divide(a, b int) (int, error) { ... }

// Optional: use tuple type declaration (compile-time names)
func divide(a, b int) (result int, err error) { ... }

// Call unpacking (existing behavior)
quotient, err := divide(10, 2)
```

### Unpacking Rules

1. **Complete receive**: When the assignment target is a single variable, receive the complete tuple
   ```go
   v := <-c  // v is a tuple type
   ```

2. **Automatic unpacking**: When the number of assignment targets matches the number of tuple elements, automatically unpack
   ```go
   v0, v1, v2 := <-c  // Must exactly match the number of elements
   ```

3. **Additional status**: Can append an `ok` variable after unpacking
   ```go
   v0, v1, v2, ok := <-c     // Channel
   v0, v1, ok := m["key"]    // Map
   ```

4. **Underscore ignore**: Use `_` to ignore unwanted elements
   ```go
   v0, _, v2 := <-c
   ```

## Usage Examples

### Example 1: Producer-Consumer Pattern

```go
// Define task channel with metadata (compile-time naming)
type Task (id int, payload string, priority int)
var tasks chan Task

// Producer - both construction styles work
go func() {
    tasks <- Task{101, "process data", 1}  // Positional
    tasks <- Task{id: 102, payload: "send email", priority: 2}  // Named
}()

// Consumer - Method 1: Complete receive
for task := range tasks {
    // Use named access (compiles to ordinal access)
    log.Printf("Task %d: %s (priority=%d)", 
        task.id, task.payload, task.priority)
    // Equivalent to: task._0, task._1, task._2
}

// Consumer - Method 2: Unpacking receive
for id, payload, priority := range tasks {
    log.Printf("Task %d: %s (priority=%d)", 
        id, payload, priority)
}
```

### Example 2: Cache Pattern

```go
// Use named tuple to improve readability
type CacheValue (data interface{}, expiry time.Time)
type Cache map[string]CacheValue

func (c Cache) Get(key string) (interface{}, bool) {
    // Automatic unpacking + existence check
    data, expiry, ok := c[key]
    if !ok {
        return nil, false
    }
    if time.Now().After(expiry) {
        delete(c, key)
        return nil, false
    }
    return data, true
}

func (c Cache) Set(key string, data interface{}, ttl time.Duration) {
    // Both construction styles work
    c[key] = CacheValue{data, time.Now().Add(ttl)}
    // or
    c[key] = CacheValue{
        data: data,
        expiry: time.Now().Add(ttl),
    }
}

// Usage example
cache := make(Cache)
cache.Set("user:123", userData, 5*time.Minute)

if data, ok := cache.Get("user:123"); ok {
    // Use data
}
```

### Example 3: Concurrent Coordination

```go
// Define result type (compile-time naming)
type WorkResult (result int, duration time.Duration, err error)
var results chan WorkResult

// Worker goroutine - both construction styles work
go func() {
    start := time.Now()
    res, err := doWork()
    
    // Positional construction
    results <- WorkResult{res, time.Since(start), err}
    
    // Or named field construction for clarity
    results <- WorkResult{
        result: res,
        duration: time.Since(start),
        err: err,
    }
}()

// Collect results - unpacking receive
result, duration, err := <-results
if err != nil {
    log.Printf("Failed after %v: %v", duration, err)
} else {
    log.Printf("Success in %v: %d", duration, result)
}

// Or complete receive
wr := <-results
if wr.err != nil {  // Compiles to wr._2
    log.Printf("Failed after %v: %v", wr.duration, wr.err)
}
```

### Example 4: Mixing Compile-Time Names with Ordinals

```go
type Point3D (x, y, z int)  // Using type shorthand

func distance(p Point3D) float64 {
    // Can mix named and ordinal access
    return math.Sqrt(
        float64(p.x*p.x + p._1*p._1 + p.z*p.z),
        //    p._0         p._1         p._2
    )
}

// All access methods become ordinal access after compilation
```

## Implementation Considerations

### Type Inference

```go
// Compiler needs to infer tuple element types from context
m := map[string](int, string){
    "a": (1, "one"),    // Automatically infer types
    "b": (2, "two"),
}
```

### Type Conversion

```go
// Tuples and corresponding structs can be converted to each other
type Point (x, y int)
p := Point{3, 4}

s := struct{ _0, _1 int }{_0: 3, _1: 4}
p2 := Point(s)  // Struct to tuple conversion (structure matching)

// Different names with same structure can convert
type Coord (lng, lat int)
c := Coord(p)  // OK: both are (int, int)

// Single-element tuple conversion
type ID (value int)
var id ID = 42        // OK: (value int) ≡ int
var num int = ID{100} // OK: completely equivalent types
```

### Zero Values

```go
var t (int, string, bool)
// Zero value: (0, "", false)
// Equivalent to the corresponding struct's zero value

type Point (x, y int)
var p Point
// Zero value: Point{_0: 0, _1: 0}
println(p.x, p.y)  // Output: 0 0 (compiles to p._0, p._1)

// Single-element tuple
type Wrapper (value int)
var w Wrapper
// Zero value: 0 (since Wrapper ≡ int)
```

### Compiler Implementation Key Points

1. **Name Resolution Phase**:
   - Record mapping from named tuple field names to ordinals
   - Verify names don't conflict with reserved ordinals

2. **Type Checking Phase**:
   - Convert all named field accesses to ordinal accesses
   - Verify structural compatibility (for type conversions)

3. **Code Generation Phase**:
   - Generate standard struct definitions (only containing `_0`, `_1`, ... fields)
   - All field accesses have been converted to ordinal form

4. **Debug Information**:
   - Optional: Preserve original naming information in debug symbols
   - Help developers use meaningful names during debugging

## Compatibility with Existing Features

### No Changes to Existing Syntax

- Function multi-return syntax remains unchanged
- Existing code requires no modifications
- Tuples exist as optional syntactic sugar

### Range Loop Enhancement

```go
type Student (id int, name string, score float64)
var students []Student

// Optional: support tuple element unpacking in range
for id, name, score := range students {
    println(id, name, score)
}

// Or complete receive
for _, student := range students {
    println(student.id, student.name, student.score)
    // Compiles to: student._0, student._1, student._2
}
```

### Interface Implementation

```go
// Tuples can implement interfaces (through their equivalent struct)
type Pair (first int, second int)

func (p Pair) String() string {
    // Can use named access (compile-time conversion)
    return fmt.Sprintf("(%d, %d)", p.first, p.second)
    // Compiles to: p._0, p._1
}

var _ fmt.Stringer = Pair{}  // Implements interface
```

## Advantages

1. **Type Safety**: Compile-time type checking avoids runtime errors
2. **Zero-Cost Abstraction**: Compiles to structs with no runtime overhead
3. **Code Clarity**: Names provide readability while ordinals ensure simplicity
4. **Progressive Enhancement**: Optional feature that doesn't break existing code
5. **Clear Semantics**: Explicitly expresses "value composition" intent
6. **Compile-Time Optimization**: Names exist only at compile time, runtime structure is simple

## Potential Issues and Solutions

### Issue 1: Conflict with Parenthesized Expressions

```go
x := (42)  // Is this a tuple or parenthesized expression?
```

**Solution**: Single-element tuples degenerate to the type itself, so `(42)` is just `42`. This is a parenthesized expression, not a tuple.

```go
// These are all equivalent
var a int = 42
var b int = (42)
var c (int) = 42
var d (value int) = 42

// All represent the same int value
```

There is no ambiguity because single-element tuples are completely equivalent to their base type.

### Issue 2: Nested Tuple Readability

```go
var nested chan ((int, string), (bool, error))
```

**Solution**: Encourage use of type aliases
```go
type Request (id int, data string)
type Response (success bool, err error)
var ch chan (Request, Response)
```

### Issue 3: Reflection Cannot Access Original Names

Since names are only valid at compile time, reflection can only see `_0`, `_1`, etc. fields.

**Solution**:
- Clearly document this limitation
- Use regular structs if reflection-friendly named fields are needed
- Optional: Compiler preserves name mapping in debug symbols

### Issue 4: Choosing Between Tuples and Existing Structs

**Solution**: Provide clear usage guidelines:
- Temporary value composition without reflection needs → use tuples
- Need methods or reflection access to field names → use structs
- Public APIs → use named structs to improve readability

Note: Tuples support standard Go struct literal syntax (both positional and named field construction), so the choice is primarily about semantic intent and reflection requirements.

## Alternative Design Comparisons

### Alternative A: Preserve Names at Runtime

Let tuple named fields exist at runtime as well.

**Drawbacks**:
- Increases type system complexity
- Different names with same structure become incompatible types
- Violates design goal of tuples as lightweight syntactic sugar

### Alternative B: Fully Anonymous Tuples

Don't support named fields, only ordinal access.

**Drawbacks**:
- Poor readability, especially with many elements
- Cannot provide documented field meanings in type definitions

### Alternative C: This Proposal (Compile-Time Naming)

**Advantages**:
- Balances readability and simplicity
- Zero runtime cost
- Structurally equivalent types are interchangeable
- Consistent with Go's philosophy of simplicity

## Specification Summary

### Key Design Decisions

1. **Naming Scope**: Tuple field names are only valid at compile time; runtime uniformly uses ordinal fields `_0`, `_1`, ...

2. **Access Equivalence**: For named tuple `(name0 T0, name1 T1, ..., nameN TN)`:
   - `v.name0` converts to `v._0` at compile time
   - `v.name1` converts to `v._1` at compile time
   - `v.nameN` converts to `v._N` at compile time

3. **Type Shorthand**: Following Go function parameter syntax, consecutive fields of the same type can be abbreviated:
   - `(x, y, z int)` is equivalent to `(x int, y int, z int)`
   - `(a, b string, c, d int)` is equivalent to `(a string, b string, c int, d int)`
   
4. **Single-Element Equivalence**: `(T)` and `(name T)` both completely degenerate to `T`
   - `(100)` is just `100`, not a distinct tuple type
   - No ambiguity with parenthesized expressions
   
5. **Construction**: Standard Go struct literal syntax is supported
   - Both positional: `Point{3, 4}` 
   - And named fields: `Point{x: 3, y: 4}`
   - Named field construction compiles to ordinal fields: `Point{_0: 3, _1: 4}`

6. **Structural Equivalence**: Two tuple types with the same structure can be converted to each other, regardless of naming differences

7. **Reflection Behavior**: Reflection can only see ordinal fields, cannot access compile-time names

8. **Reserved Fields**: `_0`, `_1`, `_2`, ... are reserved ordinal field names and cannot be used as user-defined names

### Implementation Roadmap

Phased implementation:
1. **Phase 1**: Basic tuple types, anonymous literals, ordinal access
2. **Phase 2**: Named tuples, compile-time name resolution
3. **Phase 3**: Unpacking syntax for channels and maps
4. **Phase 4**: Range loops and advanced features

Through this compile-time name conversion design, XGo's tuples can provide a good developer experience while maintaining runtime simplicity and efficiency.
