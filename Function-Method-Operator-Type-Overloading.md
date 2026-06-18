### Overload Funcs

Define `overload func` in `inline func literal` style (see [overloadfunc1/add.xgo](../demo/fullspec/overloadfunc1/add.xgo)):

```go
func add = (
	func(a, b int) int {
		return a + b
	}
	func(a, b string) string {
		return a + b
	}
)

echo add(100, 7)
echo add("Hello", "World")
```

Define `overload func` in `ident` style (see [overloadfunc2/mul.xgo](../demo/fullspec/overloadfunc2/mul.xgo)):

```go
func mulInt(a, b int) int {
	return a * b
}

func mulFloat(a, b float64) float64 {
	return a * b
}

func mul = (
	mulInt
	mulFloat
)

echo mul(100, 7)
echo mul(1.2, 3.14)
```

### Overload Methods

Define `overload method` (see [overloadmethod/method.xgo](../demo/fullspec/overloadmethod/method.xgo)):

```go
type foo struct {
}

func (a *foo) mulInt(b int) *foo {
	echo "mulInt"
	return a
}

func (a *foo) mulFoo(b *foo) *foo {
	echo "mulFoo"
	return a
}

func (foo).mul = (
	(foo).mulInt
	(foo).mulFoo
)

var a, b *foo
var c = a.mul(100)
var d = a.mul(c)
```

### Overload Unary Operators

Define `overload unary operator` (see [overloadop1/overloadop.xgo](../demo/fullspec/overloadop1/overloadop.xgo)):

```go
type foo struct {
}

func -(a foo) (ret foo) {
	echo "-a"
	return
}

func ++(a foo) {
	echo "a++"
}

var a foo
var b = -a
a++
```

### Overload Binary Operators

Define `overload binary operator` (see [overloadop1/overloadop.xgo](../demo/fullspec/overloadop1/overloadop.xgo)):

```go
type foo struct {
}

func (a foo) * (b foo) (ret foo) {
	echo "a * b"
	return
}

func (a foo) != (b foo) bool {
	echo "a != b"
	return true
}

var a, b foo
var c = a * b
var d = a != b
```

However, `binary operator` usually need to support interoperability between multiple types. In this case it becomes more complex (see [overloadop2/overloadop.xgo](../demo/fullspec/overloadop2/overloadop.xgo)):

```go
type foo struct {
}

func (a foo) mulInt(b int) (ret foo) {
	echo "a * int"
	return
}

func (a foo) mulFoo(b foo) (ret foo) {
	echo "a * b"
	return
}

func intMulFoo(a int, b foo) (ret foo) {
	echo "int * b"
	return
}

func (foo).* = (
	(foo).mulInt
	(foo).mulFoo
	intMulFoo
)

var a, b foo
var c = a * 10
var d = a * b
var e = 10 * a
```

### Overload Types

TODO

### Overload Typecast

TODO

---

## Under the Hood: How XGo Encodes Overloading in Go

XGo treats Go as its compilation target — the same relationship TypeScript has with JavaScript. Every XGo construct must be representable as valid, standard Go code. Overloading is one of the clearest windows into how this works.

### Overload funcs: the two encoding strategies

XGo uses two different Go encodings depending on how an overloaded function is defined.

**Inline literal style → `__N` numeric suffixes**

When variants are written as anonymous function literals inside the overload declaration, the compiler assigns each variant an index and emits a separate top-level Go function with a `__0`, `__1`, `__2`, … suffix:

```go
// XGo source
func add = (
    func(a, b int) int    { return a + b }
    func(a, b string) string { return a + b }
)
```

```go
// Generated Go
func add__0(a, b int) int {
    return a + b
}

func add__1(a, b string) string {
    return a + b
}
```

Each emitted function is an ordinary Go function. `go vet`, `go test`, and every static analysis tool can process them without any knowledge of XGo.

**Ident style → `XGoo_` constant**

When variants are written as references to already-named functions, the functions themselves are emitted unchanged and a string constant records the overload group membership:

```go
// XGo source
func mul = (
    mulInt
    mulFloat
)
```

```go
// Generated Go
func mulInt(a, b int) int       { return a * b }
func mulFloat(a, b float64) float64 { return a * b }

const XGoo_mul = "mulInt,mulFloat"
```

The `XGoo_` prefix is a protocol: any XGo-aware tool reading this package knows that `mul` is an overloaded symbol and that its variants are `mulInt` and `mulFloat`. A plain Go tool ignores the constant without errors.

### Overload methods: same two strategies, receiver-qualified names

Method overloading follows the same two encoding strategies. The difference is that both the constant name and the variant list use a receiver-qualified notation to avoid collisions across types.

```go
// XGo source
func (foo).mul = (
    (foo).mulInt
    (foo).mulFoo
)
```

```go
// Generated Go
func (a *foo) mulInt(b int) *foo  { ... }
func (a *foo) mulFoo(b *foo) *foo { ... }

const XGoo_foo_mul = "mulInt,mulFoo"
```

The constant name becomes `XGoo_<TypeName>_<MethodName>`, scoping the overload declaration to its receiver type.

### Overload operators: operator names as method names

Go does not have operator overloading, so XGo maps each operator to a canonical method name. Unary and binary operators become ordinary methods on the receiver type, with names derived from the operator symbol.

**Unary operators**

```go
// XGo source
func -(a foo) (ret foo) { ... }
func ++(a foo)          { ... }
```

```go
// Generated Go
func (a foo) Gop_Neg() (ret foo) { ... }
func (a foo) Gop_Inc()           { ... }
```

The `Gop_` prefix (Go+ convention) marks these as operator implementations. The XGo compiler rewrites every `-a` or `a++` expression into the appropriate method call.

**Binary operators**

```go
// XGo source
func (a foo) * (b foo) (ret foo) { ... }
func (a foo) != (b foo) bool     { ... }
```

```go
// Generated Go
func (a foo) Gop_Mul(b foo) (ret foo) { ... }
func (a foo) Gop_NE(b foo) bool       { ... }
```

**Multi-type binary operators**

When an operator must work across multiple type combinations (e.g. `foo * int`, `foo * foo`, `int * foo`), the ident-style overload encoding applies at the operator level:

```go
// XGo source
func (foo).* = (
    (foo).mulInt
    (foo).mulFoo
    intMulFoo
)
```

```go
// Generated Go
func (a foo) Gop_Mul(b foo) (ret foo)     { ... }  // foo * foo
func (a foo) Gop_Mul__1(b int) (ret foo)  { ... }  // foo * int
func intMulFoo(a int, b foo) (ret foo)    { ... }  // int * foo

const XGoo_foo_Mul = "Gop_Mul,Gop_Mul__1,intMulFoo"
```

Free functions handle commuted cases where the left operand is not of type `foo`. The XGo compiler selects the right variant at the call site based on the static types of both operands.

### Summary: the two encoding primitives

All of XGo's overloading — functions, methods, and operators — is built from exactly two primitives in the generated Go code:

| Primitive | When used | Example |
|---|---|---|
| `__N` numeric suffix | Inline literal variants, or additional operator variants | `add__0`, `Gop_Mul__1` |
| `XGoo_` string constant | Named-function or named-method variant groups | `XGoo_mul`, `XGoo_foo_Mul` |

Neither primitive requires changes to the Go compiler or runtime. XGo-aware tools (the compiler, `xgofmt`, language server) read the constants to reconstruct overload groups. Plain Go tools see ordinary functions and an ordinary constant, and work without modification.