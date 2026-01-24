# XGo Specification Refinement Proposal: MiniSpec and FullSpec Separation

**Version:** 1.0  
**Date:** January 2026  
**Status:** Draft Proposal

---

## Table of Contents

1. [[Abstract](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#abstract)](#abstract)
2. [[Motivation](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#motivation)](#motivation)
3. [[Proposed Changes](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#proposed-changes)](#proposed-changes)
   - [[Changes to MiniSpec](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#changes-to-minispec)](#changes-to-minispec)
   - [[Changes to FullSpec](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#changes-to-fullspec)](#changes-to-fullspec)
4. [[Complete Grammar Changes](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#complete-grammar-changes)](#complete-grammar-changes)
5. [[Semantic Equivalence and Interoperability](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#semantic-equivalence-and-interoperability)](#semantic-equivalence-and-interoperability)
6. [[Migration and Compatibility](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#migration-and-compatibility)](#migration-and-compatibility)
7. [[Implementation Considerations](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#implementation-considerations)](#implementation-considerations)
8. [[Advantages of This Approach](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#advantages-of-this-approach)](#advantages-of-this-approach)
9. [[Summary of Changes](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#summary-of-changes)](#summary-of-changes)
10. [[Conclusion](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#conclusion)](#conclusion)
11. [[References](https://claude.ai/chat/e93303f0-7c60-4df0-95c5-7fe8a1bac1d0#references)](#references)

---

## Abstract

This proposal refines the XGo language specification by clearly separating MiniSpec (recommended minimal syntax set) from FullSpec (full Go-compatible syntax). The key changes involve moving `StructType` and `CompositeLit` to FullSpec, while introducing simplified tuple-based alternatives in MiniSpec.

---

## Motivation

XGo's design philosophy emphasizes a minimal, Turing-complete core (MiniSpec) while maintaining full Go compatibility (FullSpec). Currently, both struct types and composite literals exist in MiniSpec, but they can be replaced with simpler tuple-based constructs that:

1. **Reduce syntactic complexity** in the minimal syntax set
2. **Maintain consistency** with function call syntax
3. **Provide clearer semantics** for value construction
4. **Keep FullSpec as a superset** that includes all Go-compatible syntax

The goal is to make MiniSpec truly minimal while preserving all necessary expressive power through tuples.

---

## Proposed Changes

### Changes to MiniSpec

#### 1. Remove `StructType` from MiniSpec

**Current MiniSpec includes:**
```go
StructType = "struct" "{" { FieldDecl ";" } "}" .
```

**Change:** Move `StructType` entirely to FullSpec.

**Replacement:** Use `TupleType` as the primary composite type mechanism:

```go
TupleType = "(" [ TupleFieldList ] ")" .
TupleFieldList = TupleField { "," TupleField } .
TupleField = [ IdentifierList ] Type .
```

**Rationale:**
- Tuples provide equivalent functionality with simpler syntax
- Named tuples can express all struct use cases needed in MiniSpec
- Reduces cognitive overhead for newcomers learning the minimal syntax
- Eliminates the need to understand embedded fields, struct tags, and other advanced features

**Examples:**
```go
// Named tuple type (replaces struct)
type Point (x, y int)

// Anonymous tuple type
type Coords (float64, float64)

// Tuple with multiple field types
type Person (name string, age int, active bool)

// Type shorthand (consecutive same-type fields)
type Point3D (x, y, z float64)
```

---

#### 2. Remove `CompositeLit` from MiniSpec

**Current MiniSpec includes:**
```go
CompositeLit = LiteralType LiteralValue .
LiteralValue = "{" [ ElementList [ "," ] ] "}" .
```

**Change:** Move `CompositeLit` entirely to FullSpec.

**Replacement:** Use two simplified construction mechanisms:

##### a) Function-Style Construction

```go
FunctionStyleConstruction = TypeName "(" [ ArgumentList ] ")" .
ArgumentList = PositionalArgs | KeywordArgs .
PositionalArgs = Expression { "," Expression } .
KeywordArgs = KeywordArg { "," KeywordArg } .
KeywordArg = identifier "=" Expression .
```

**Features:**
- **Positional arguments**: All fields specified in order
- **Keyword arguments (kwargs)**: Fields specified by name with `=`, order-independent
- **No mixing**: Must use either all positional OR all kwargs

**Examples:**
```go
type Point (x, y int)

// Positional construction
p1 := Point(3, 4)

// Kwargs construction (order doesn't matter)
p2 := Point(y = 4, x = 3)
p3 := Point(x = 3, y = 4)

// Kwargs with partial initialization (unspecified fields get zero values)
p4 := Point(x = 5)  // y defaults to 0

// Invalid: cannot mix positional and kwargs
// p5 := Point(3, y = 4)  // Compile error
```

##### b) Anonymous Tuple Construction

```go
AnonymousTupleConstruction = "(" [ ExpressionList ] ")" .
```

**Features:**
- Lightweight value grouping
- Type inferred from context
- Natural syntax for multi-value expressions

**Examples:**
```go
// Anonymous tuple
coords := (10.5, 20.3)

// In channel operations
var c chan (int, string)
c <- (42, "hello")

// In map operations
var m map[string](int, error)
m["key"] = (100, nil)

// As function arguments
func process(data (int, string, bool)) {
    // ...
}
process((1, "test", true))
```

**Rationale:**
- Function-style construction aligns with function call syntax (consistency)
- Anonymous tuple construction is minimal and intuitive
- Keyword arguments (`=` syntax) provide clarity without struct literal complexity
- Eliminates the need for curly brace composite literal syntax in MiniSpec

---

#### 3. Add Tuple-Specific Syntax to MiniSpec

**New MiniSpec additions:**

##### Type Declarations
```go
TupleType = "(" [ TupleFieldList ] ")" .
TupleFieldList = TupleField { "," TupleField } .
TupleField = [ IdentifierList ] Type .
```

##### Value Construction
```go
// Function-style construction
FunctionStyleConstruction = TypeName "(" [ ArgumentList ] ")" .
ArgumentList = PositionalArgs | KeywordArgs .
PositionalArgs = Expression { "," Expression } .
KeywordArgs = KeywordArg { "," KeywordArg } .
KeywordArg = identifier "=" Expression .

// Anonymous tuple construction
AnonymousTupleConstruction = "(" [ ExpressionList ] ")" .
```

##### Field Access
```go
TupleFieldAccess = PrimaryExpr "." ( identifier | int_lit ) .
```

**Field Access Semantics:**

1. **Named field access** (for named tuples):
   ```go
   type Point (x, y int)
   p := Point(3, 4)
   println(p.x, p.y)  // Compiles to p.X_0, p.X_1
   ```

2. **Numeric index access** (for all tuples):
   ```go
   coords := (10, 20)
   x := coords.0  // Compiles to coords.X_0
   y := coords.1  // Compiles to coords.X_1
   ```

3. **Mixed access** (both styles work):
   ```go
   type Point (x, y int)
   p := Point(3, 4)
   
   // Named access
   sum1 := p.x + p.y
   
   // Numeric index access
   sum2 := p.0 + p.1
   
   // Mixed
   sum3 := p.x + p.1  // Valid
   ```

**Complete Examples in MiniSpec:**

```go
// 1. Basic named tuple
type Point (x, y int)

// Construction - positional
p1 := Point(3, 4)

// Construction - kwargs
p2 := Point(y = 4, x = 3)

// Field access - named
println(p1.x, p1.y)

// Field access - numeric index
println(p1.0, p1.1)

// 2. Anonymous tuple
coords := (10.5, 20.3)
x := coords.0
y := coords.1

// 3. In channels
var messages chan (int, string)
messages <- (42, "hello")

msg := <-messages
println(msg.0, msg.1)

// 4. In maps
var cache map[string](int, error)
cache["key"] = (100, nil)

entry := cache["key"]
value := entry.0
err := entry.1

// 5. Type shorthand
type Point3D (x, y, z float64)
p3d := Point3D(1.0, 2.0, 3.0)

// 6. Complex example
type Message (id int, content string, priority int)

var queue chan Message
queue <- Message(id = 101, content = "urgent", priority = 1)

msg := <-queue
if msg.priority > 0 {
    println(msg.content)
}
```

---

### Changes to FullSpec

#### 1. Retain `StructType` in FullSpec

FullSpec maintains full Go compatibility, including:

```go
StructType = "struct" "{" { FieldDecl ";" } "}" .
FieldDecl = (IdentifierList Type | EmbeddedField) [ Tag ] .
EmbeddedField = [ "*" ] TypeName [ TypeArgs ] .
Tag = string_lit .
```

**Rationale:**
- Go compatibility requires struct syntax
- Existing Go code uses structs extensively
- Advanced features like embedded fields and tags remain available
- FullSpec users can choose between structs and tuples based on their needs

**Examples:**
```go
// Traditional struct with embedded field
type Reader struct {
    io.Reader
    data []byte
}

// Struct with tags
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

// Struct with mixed field types
type Config struct {
    Host    string
    Port    int
    Options map[string]interface{}
}
```

---

#### 2. Retain `CompositeLit` in FullSpec

FullSpec maintains struct literal syntax:

```go
CompositeLit = LiteralType LiteralValue .
LiteralValue = "{" [ ElementList [ "," ] ] "}" .
ElementList = KeyedElement { "," KeyedElement } .
KeyedElement = [ Key ":" ] Element .
```

**Rationale:**
- Required for Go compatibility
- Familiar to Go developers
- Supports all Go composite literal features (embedded fields, tags, partial initialization, etc.)

**Examples:**
```go
// Struct literal with named fields
p := Point{x: 3, y: 4}

// Positional struct literal
p := Point{3, 4}

// Partial initialization
p := Point{x: 3}  // y defaults to 0

// Nested composite literals
line := Line{
    start: Point{0, 0},
    end:   Point{10, 10},
}

// Array composite literal
arr := [3]int{1, 2, 3}

// Slice composite literal
slice := []string{"a", "b", "c"}

// Map composite literal
m := map[string]int{
    "one": 1,
    "two": 2,
}
```

---

#### 3. Add Extended Tuple Syntax to FullSpec

FullSpec includes additional tuple construction styles:

##### a) Struct-Style Tuple Literal (with `:` syntax)

```go
TupleStructLiteral = TupleType "{" [ TupleElementList ] "}" .
TupleElementList = TupleElement { "," TupleElement } .
TupleElement = [ identifier ":" ] Expression .
```

**Examples:**
```go
type Point (x, y int)

// Struct-style with colon syntax
p1 := Point{x: 3, y: 4}

// Positional
p2 := Point{3, 4}

// Mixed (not recommended but valid)
p3 := Point{x: 3, 4}  // x=3, y=4

// Partial initialization
p4 := Point{x: 3}  // y defaults to 0
```

##### b) Slice Literals with Tuple Elements

```go
// Slice of anonymous tuples
pairs := [](string, int){
    ("a", 1),
    ("b", 2),
}

// Slice of named tuples with struct-style
type Pair (key string, value int)
pairs := []Pair{
    {key: "a", value: 1},
    {key: "b", value: 2},
}

// Slice of named tuples with function-style
pairs := []Pair{
    Pair("a", 1),
    Pair("b", 2),
}

// With kwargs
pairs := []Pair{
    Pair(value = 1, key = "a"),
    Pair(value = 2, key = "b"),
}
```

##### c) Map Literals with Tuple Values

```go
// Map with anonymous tuple values
var m map[string](int, error)
m = map[string](int, error){
    "success": (42, nil),
    "failure": (0, errors.New("error")),
}

// Map with named tuple values - struct style
type Result (value int, err error)
m := map[string]Result{
    "success": {value: 42, err: nil},
    "failure": {value: 0, err: errors.New("error")},
}

// Map with named tuple values - function style
m := map[string]Result{
    "success": Result(42, nil),
    "failure": Result(0, errors.New("error")),
}
```

**Complete FullSpec Examples:**

```go
// All MiniSpec syntax works in FullSpec
type Point (x, y int)
p1 := Point(3, 4)                // Function-style positional
p2 := Point(x = 3, y = 4)        // Function-style kwargs

// Plus struct-style tuple literal (FullSpec only)
p3 := Point{x: 3, y: 4}          // Struct literal with colon
p4 := Point{3, 4}                // Struct literal positional

// Plus traditional struct syntax (FullSpec only)
type Rectangle struct {
    width  float64
    height float64
}
r := Rectangle{width: 10.0, height: 5.0}

// Composite literals for collections
points := []Point{
    {1, 2},                      // Struct literal
    {x: 3, y: 4},                // Named struct literal
    Point(5, 6),                 // Function-style
    Point(x = 7, y = 8),         // Function-style kwargs
}

// Traditional struct with methods
type Circle struct {
    center Point
    radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.radius * c.radius
}

c := Circle{
    center: Point{0, 0},
    radius: 5.0,
}
```

---

## Complete Grammar Changes

### MiniSpec Grammar

#### Removals

```go
// Remove from MiniSpec
StructType    = "struct" "{" { FieldDecl ";" } "}" .
CompositeLit  = LiteralType LiteralValue .
```

#### Additions

```go
// Add to MiniSpec

// Tuple types
TupleType = "(" [ TupleFieldList ] ")" .
TupleFieldList = TupleField { "," TupleField } .
TupleField = [ IdentifierList ] Type .

// Tuple construction
FunctionStyleConstruction = TypeName "(" [ ArgumentList ] ")" .
ArgumentList = PositionalArgs | KeywordArgs .
PositionalArgs = Expression { "," Expression } .
KeywordArgs = KeywordArg { "," KeywordArg } .
KeywordArg = identifier "=" Expression .

AnonymousTupleConstruction = "(" [ ExpressionList ] ")" .

// Tuple field access
TupleFieldAccess = PrimaryExpr "." ( identifier | int_lit ) .
```

#### Updated Productions

```go
// Update TypeLit (remove StructType, add TupleType)
TypeLit = ArrayType | TupleType | PointerType | FunctionType | 
          InterfaceType | SliceType | MapType .

// Update Literal (remove CompositeLit, add AnonymousTupleConstruction)
Literal = BasicLit | FunctionLit | AnonymousTupleConstruction .

// Update PrimaryExpr (add tuple access and construction)
PrimaryExpr = Operand |
              PrimaryExpr Selector |
              PrimaryExpr Index |
              PrimaryExpr Slice |
              PrimaryExpr TupleFieldAccess |
              PrimaryExpr TypeAssertion |
              PrimaryExpr Arguments |
              FunctionStyleConstruction .
```

---

### FullSpec Grammar

FullSpec retains **all MiniSpec syntax**, plus:

#### Traditional Structs
```go
StructType = "struct" "{" { FieldDecl ";" } "}" .
FieldDecl = (IdentifierList Type | EmbeddedField) [ Tag ] .
EmbeddedField = [ "*" ] TypeName [ TypeArgs ] .
Tag = string_lit .
```

#### Composite Literals
```go
CompositeLit = LiteralType LiteralValue .
LiteralValue = "{" [ ElementList [ "," ] ] "}" .
ElementList = KeyedElement { "," KeyedElement } .
KeyedElement = [ Key ":" ] Element .
Key = FieldName | Expression | LiteralValue .
FieldName = identifier .
Element = Expression | LiteralValue .
```

#### Struct-Style Tuple Literal
```go
TupleStructLiteral = TupleType "{" [ TupleElementList ] "}" .
TupleElementList = TupleElement { "," TupleElement } .
TupleElement = [ identifier ":" ] Expression .
```

#### Updated Productions for FullSpec
```go
// TypeLit includes both StructType and TupleType
TypeLit = ArrayType | StructType | TupleType | PointerType | 
          FunctionType | InterfaceType | SliceType | MapType .

// Literal includes both CompositeLit and tuple construction
Literal = BasicLit | CompositeLit | FunctionLit | AnonymousTupleConstruction .

// PrimaryExpr includes all construction forms
PrimaryExpr = Operand |
              PrimaryExpr Selector |
              PrimaryExpr Index |
              PrimaryExpr Slice |
              PrimaryExpr TupleFieldAccess |
              PrimaryExpr TypeAssertion |
              PrimaryExpr Arguments |
              FunctionStyleConstruction .
```

---

## Semantic Equivalence and Interoperability

### MiniSpec and FullSpec Relationship

1. **MiniSpec is a strict subset of FullSpec**
   - All valid MiniSpec code is valid FullSpec code
   - FullSpec adds features without removing MiniSpec capabilities
   - Migration from MiniSpec to FullSpec is seamless

2. **Tuple-Struct equivalence in FullSpec**

At runtime, tuples compile to structs with ordinal field names:

```go
// Named tuple (MiniSpec & FullSpec)
type Point (x, y int)

// Compiles to (internal representation)
type Point struct {
    X_0 int  // corresponds to x
    X_1 int  // corresponds to y
}

// In FullSpec, explicit struct (compatible structure)
type PointStruct struct {
    X_0 int
    X_1 int
}

// Conversion between compatible structures (FullSpec only)
p := Point(3, 4)
s := PointStruct(p)  // Valid: same underlying structure
```

3. **Construction style equivalence in FullSpec**

Multiple construction syntaxes are semantically equivalent:

```go
type Point (x, y int)

// All equivalent in FullSpec:
p1 := Point(3, 4)             // Function-style positional (MiniSpec)
p2 := Point{3, 4}             // Struct literal positional (FullSpec)
p3 := Point{x: 3, y: 4}       // Struct literal named (FullSpec)
p4 := Point(y = 4, x = 3)     // Function-style kwargs (MiniSpec)

// All produce identical compiled code
// All have same runtime representation
```

4. **Field access equivalence**

```go
type Point (x, y int)
p := Point(3, 4)

// All equivalent at runtime:
x1 := p.x     // Named field (compiles to p.X_0)
x2 := p.0     // Numeric index (compiles to p.X_0)
x3 := p.X_0   // Direct ordinal (not recommended but valid)

// All produce identical compiled code
```

### Type Compatibility Rules

**In MiniSpec:**
- Two tuple types are compatible if they have the same structure (element types)
- Named tuples with different names but same structure are compatible

```go
type Point (x, y int)
type Coord (lng, lat int)

var p Point = Point(3, 4)
var c Coord = Coord(p)  // OK: same structure (int, int)
```

**In FullSpec:**
- Same rules as MiniSpec for tuples
- Traditional struct compatibility follows Go rules
- Tuples and structs with matching ordinal fields can convert

```go
type Point (x, y int)

type PointStruct struct {
    X_0 int
    X_1 int
}

var p Point = Point(3, 4)
var s PointStruct = PointStruct(p)  // OK in FullSpec
```

---

## Migration and Compatibility

### For MiniSpec Users

**Migration from hypothetical old MiniSpec with structs:**

**Before:**
```go
type Point struct {
    X int
    Y int
}

p := Point{X: 3, Y: 4}
println(p.X, p.Y)
```

**After (new MiniSpec with tuples):**
```go
type Point (x, y int)

// Option 1: Function-style positional
p := Point(3, 4)

// Option 2: Function-style kwargs
p := Point(x = 3, y = 4)

// Field access - named
println(p.x, p.y)

// Field access - numeric index
println(p.0, p.1)
```

**Benefits:**
- Simpler syntax (no `struct` keyword)
- More concise construction (no field names required)
- Clearer semantics (function-style aligns with call syntax)

---

### For FullSpec Users

**No breaking changes:**
- All existing Go struct syntax continues to work
- Composite literals remain fully supported
- Tuples are an optional additional feature
- Can mix structs and tuples in the same codebase

**Example of gradual adoption:**

```go
// Can continue using traditional structs
type OldStyle struct {
    Width  float64
    Height float64
}

// Or adopt new tuples
type NewStyle (width, height float64)

// Both work perfectly in FullSpec
r1 := OldStyle{Width: 10.0, Height: 5.0}
r2 := NewStyle(10.0, 5.0)

// Can even convert between them (if structure matches)
type CompatStruct struct {
    X_0 float64
    X_1 float64
}

r3 := CompatStruct(r2)  // Valid conversion
```

**Recommended practices for FullSpec:**

1. **Use tuples for**:
   - Simple value grouping
   - Multi-value returns
   - Channel/map element types
   - Lightweight data structures

2. **Use structs for**:
   - Complex types with many fields
   - Types requiring embedded fields
   - Types needing struct tags (JSON, database, etc.)
   - Types with methods requiring receiver naming

3. **Mixed usage example**:
   ```go
   // Tuple for simple coordinate
   type Point (x, y float64)
   
   // Struct for complex entity
   type Shape struct {
       ID       int       `json:"id"`
       Center   Point     `json:"center"`
       Metadata map[string]interface{} `json:"metadata"`
   }
   
   s := Shape{
       ID:     1,
       Center: Point(10.0, 20.0),  // Tuple construction
       Metadata: map[string]interface{}{
           "color": "red",
       },
   }
   ```

---

## Implementation Considerations

### Compiler Implementation

#### 1. MiniSpec Compiler

**Simplified type system:**
- Only needs to handle tuple types
- No embedded fields, struct tags, or complex struct features
- Simpler type checking and code generation

**Key components:**
```
┌─────────────────────────┐
│   MiniSpec Compiler     │
├─────────────────────────┤
│ • Tuple type parsing    │
│ • Function-style ctor   │
│ • Kwargs handling       │
│ • Numeric index access  │
│ • Name-to-ordinal map   │
└─────────────────────────┘
         ↓
┌─────────────────────────┐
│  Compiled Output        │
│  (struct with X_0, X_1) │
└─────────────────────────┘
```

**Implementation steps:**
1. Parse tuple type declarations
2. Create name-to-ordinal mapping table
3. Transform field access (named/numeric → ordinal)
4. Transform function-style construction to struct literals
5. Generate struct definitions with ordinal fields

**Advantages:**
- Faster compilation for minimal programs
- Smaller compiler codebase
- Easier to maintain and optimize

---

#### 2. FullSpec Compiler

**Must handle both paradigms:**
- Implements all MiniSpec tuple features
- Plus traditional struct types and composite literals
- Provides tuple-to-struct lowering
- Maintains full Go compatibility

**Key components:**
```
┌──────────────────────────────┐
│     FullSpec Compiler        │
├──────────────────────────────┤
│ • All MiniSpec features      │
│ • Struct types               │
│ • Composite literals         │
│ • Embedded fields            │
│ • Struct tags                │
│ • Tuple-struct conversion    │
└──────────────────────────────┘
         ↓
┌──────────────────────────────┐
│  Compiled Output             │
│  (Go-compatible)             │
└──────────────────────────────┘
```

**Implementation steps:**
1. All MiniSpec compiler steps
2. Parse traditional struct declarations
3. Handle composite literal syntax
4. Support embedded field resolution
5. Preserve struct tag information
6. Implement tuple-struct compatibility rules

**Advantages:**
- Full Go compatibility
- Maximum flexibility
- Can leverage existing Go toolchain

---

### Standard Library

#### MiniSpec Standard Library

**Core types as tuples:**

```go
// Error type (simplified)
type Error (message string)

func (e Error) Error() string {
    return e.message  // or e.0
}

// Result pattern
type Result (value int, err Error)

func divide(a, b int) Result {
    if b == 0 {
        return Result(0, Error("division by zero"))
    }
    return Result(a / b, Error(""))
}

// File operations
type FileInfo (name string, size int64, mode int)

func stat(path string) (FileInfo, Error) {
    // ...
}
```

**Channel patterns:**
```go
// Message type
type Message (id int, payload []byte, timestamp int64)

var queue chan Message

// Send
queue <- Message(101, data, now())

// Receive
msg := <-queue
processID(msg.id)
processPayload(msg.payload)
```

---

#### FullSpec Standard Library

**Retains all Go standard library:**
- All existing Go structs remain unchanged
- Provides tuple variants where beneficial
- Both interfaces coexist seamlessly

**Example - io package:**
```go
// Traditional struct (from Go)
type File struct {
    *file
}

// Tuple variant for simple operations
type ReadResult (n int, err error)

func ReadBytes(r io.Reader, p []byte) ReadResult {
    n, err := r.Read(p)
    return ReadResult(n, err)
}

// Usage
result := ReadBytes(file, buffer)
if result.err != nil {
    // handle error
}
processBytes(buffer[:result.n])
```

**Example - HTTP package:**
```go
// Traditional struct (complex type)
type Request struct {
    Method string
    URL    *url.URL
    Header Header
    Body   io.ReadCloser
    // ... many more fields
}

// Tuple for simple response
type SimpleResponse (status int, body string, err error)

func Get(url string) SimpleResponse {
    resp, err := http.Get(url)
    if err != nil {
        return SimpleResponse(0, "", err)
    }
    defer resp.Body.Close()
    
    body, err := io.ReadAll(resp.Body)
    return SimpleResponse(resp.StatusCode, string(body), err)
}
```

---

### Runtime Representation

**Both MiniSpec and FullSpec compile to the same underlying representation:**

```go
// Source (MiniSpec or FullSpec)
type Point (x, y int)

// Compiled representation
type Point struct {
    X_0 int
    X_1 int
}

// Memory layout (identical for both)
┌─────────────┐
│ X_0 (int)   │ 8 bytes
├─────────────┤
│ X_1 (int)   │ 8 bytes
└─────────────┘
Total: 16 bytes
```

**No runtime overhead:**
- Tuple operations compile to struct operations
- Field access is direct memory access
- No indirection or dynamic dispatch
- Zero-cost abstraction

---

## Advantages of This Approach

### 1. Clearer Learning Path

**For beginners:**
- Start with MiniSpec (simpler concepts)
- Focus on tuples (easier than structs)
- Function-style construction matches call syntax
- Gradual progression to FullSpec when needed

**Learning curve:**
```
MiniSpec (Week 1-4):
  └─ Tuples
       ├─ Named tuples
       ├─ Anonymous tuples
       ├─ Function-style construction
       └─ Field access (named & numeric)

FullSpec (Week 5+):
  └─ Traditional Structs
       ├─ Composite literals
       ├─ Embedded fields
       ├─ Struct tags
       └─ Advanced patterns
```

---

### 2. Syntactic Consistency

**Function-style construction aligns with function calls:**

```go
// Function call
result := calculate(10, 20)

// Tuple construction (same syntax pattern)
point := Point(10, 20)

// Both use parentheses, both take arguments
// Cognitive consistency!
```

**Compare to struct literals:**
```go
// Struct literal (different syntax)
point := Point{10, 20}

// Less consistent with function calls
// Requires learning curly brace syntax
```

---

### 3. Progressive Enhancement

**MiniSpec → FullSpec migration is seamless:**

```go
// Start with MiniSpec
type Point (x, y int)
p := Point(3, 4)

// Later add FullSpec features (no changes needed)
type Shape struct {
    Center Point  // Uses MiniSpec tuple
    Radius float64
}

s := Shape{
    Center: Point(0, 0),  // MiniSpec syntax works
    Radius: 5.0,
}
```

**Both paradigms coexist:**
- No forced migration
- Choose best tool for each task
- Incremental adoption

---

### 4. Go Compatibility (FullSpec)

**FullSpec maintains 100% Go compatibility:**

```go
// Existing Go code works unchanged
type User struct {
    ID   int    `json:"id"`
    Name string `json:"name"`
}

// Can import Go packages
import (
    "encoding
```
