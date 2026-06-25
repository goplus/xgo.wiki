This proposal introduces **function decorators** to XGo — a syntactic mechanism for wrapping functions using higher-order helper functions. XGo decorators are resolved and expanded by the compiler, producing idiomatic Go code with no additional overhead from the decoration mechanism itself.

---

## Motivation

Many common cross-cutting concerns — retry logic, logging, timing, access control, transaction management — are currently expressed in XGo (and Go) through manual wrapping or code duplication. For example:

```go
func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    Retry(3, func() {
        ret1, ret2, ... = _actualFoo(arg1, arg2, ...)
    })
}
```

This boilerplate is error-prone and obscures intent. A decorator syntax lets programmers express the wrapping declaratively, while the compiler performs the expansion transparently.

Compile-time decorators are especially valuable in **classfile-based frameworks**, where a framework author can provide decorator functions that end users apply to their domain methods — without requiring reflection, code generation tools, or runtime overhead.

---

## Proposed Syntax

A decorator is written as `@name` or `@name(args...)` immediately before a function declaration:

```
@decoratorName(arg1, arg2, ...)
func Foo(...) (...) { ... }
```

Multiple decorators may be stacked. They are applied **innermost-first** (bottom-up), consistent with Python's convention:

```
@decoratorA
@decoratorB(x)
func Foo(...) (...) { ... }
```

This is equivalent to applying `@decoratorB(x)` first, then `@decoratorA` around the result.

In XGo, function calls encourage lowercase-initial names as an alternative to uppercase. For example, `Foo(arg1, arg2)` and `foo(arg1, arg2)` are equivalent at the call site. This convention applies to decorators as well — `@Retry(3)` and `@retry(3)` are interchangeable. The examples in this proposal use lowercase decorator references.

---

## Decorator Function Signature

A decorator function **must** accept a `func()` as its **last** parameter. All preceding parameters are the decorator's own arguments. The decorator function has no return value.

```go
// Zero-argument decorator
func Log(fn func()) { ... }

// Parameterized decorator
func Retry(times int, fn func() error) { ... }
```

> **Note:** The `func()` closure passed by the compiler captures the original function's return values via the named return variables, so the decorator does not need to know or handle return types.

---

## Compiler Transformation

### Basic Example

Given:

```go
func Retry(times int, fn func()) { ... }

@retry(3)
func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}
```

The compiler produces:

```go
// Original function is renamed with an internal prefix
func _xgo_Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}

// Public-facing Foo is the decorated wrapper
func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    Retry(3, func() {
        ret1, ret2, ... = _xgo_Foo(arg1, arg2, ...)
    })
}
```

Key points:

- The original function body moves to `_xgo_<FuncName>` (internal, unexported by convention).
- The public `Foo` becomes a thin wrapper that invokes the decorator with a closure.
- Named return variables in the public wrapper capture the result, so the closure can assign them.
- If the original function has no return values, the closure body is simply `_xgo_Foo(arg1, arg2)`.

### Stacked Decorators

```go
@log
@retry(3)
func Foo(arg1 ArgT1) (ret1 RetT1) { ... }
```

Expands to (innermost first, closures nested inline):

```go
func _xgo_Foo(arg1 ArgT1) (ret1 RetT1) { ... }

func Foo(arg1 ArgT1) (ret1 RetT1) {
    Log(func() {
        Retry(3, func() {
            ret1 = _xgo_Foo(arg1)
        })
    })
}
```

Only two functions are generated: the renamed original `_xgo_Foo` and the public wrapper `Foo`. Decorators are applied bottom-up by nesting closures, with no intermediate functions.

---

## Decorator Resolution

The compiler resolves decorator names using the following lookup order:

### 1. Current Package

The compiler first looks for the decorator function in the **same package** as the decorated function. This covers the common case where decorators are defined alongside the code that uses them.

### 2. Class Framework Package (Classfile Context)

If the decorated function resides inside a **classfile**, the compiler additionally searches the **class framework package** that the classfile belongs to. This allows framework authors to provide a library of standard decorators that classfile users can apply without an explicit import.

This resolution order mirrors how classfile method lookup already works for other framework-provided identifiers.

If no matching decorator is found in either scope, a **compile-time error** is reported.

---

## Decorator Matching Rules

For a decorator `@name(a, b, ...)` applied to a function with signature `func(P1, P2, ...) (R1, R2, ...)`, the compiler looks for a function named `name` (case-sensitive) satisfying:

1. **Extra parameters match:** The leading parameters of `name` (before the trailing `func()`) match the types of the arguments supplied in `@name(a, b, ...)`.
2. **Trailing `func()` parameter:** The last parameter of `name` must be a function type. The compiler generates a closure of the appropriate type based on the decorated function's signature. Specifically:
   - If the decorated function returns values, the closure body assigns them via named returns.
   - If no return values, the closure body is a plain call.
3. **No return value:** The decorator function itself must return nothing (`func(..., fn func())`), since return values from the decorator are not plumbed through.

---

## Examples

### Retry on Error

```go
// Framework or package definition
func Retry(times int, fn func()) {
    for i := 0; i < times; i++ {
        fn()
    }
}

// User code
@retry(3)
func FetchData(url string) (data []byte, err error) {
    data, err = http.Get(url)
    return
}
```

Compiled output:

```go
func _xgo_FetchData(url string) (data []byte, err error) {
    data, err = http.Get(url)
    return
}

func FetchData(url string) (data []byte, err error) {
    Retry(3, func() {
        data, err = _xgo_FetchData(url)
    })
}
```

### Logging

```go
func Log(fn func()) {
    log.Println("entering")
    fn()
    log.Println("exiting")
}

@log
func Process(input string) string {
    return strings.ToUpper(input)
}
```

Compiled output:

```go
func _xgo_Process(input string) string {
    return strings.ToUpper(input)
}

func Process(input string) (result string) {
    Log(func() {
        result = _xgo_Process(input)
    })
}
```

> The compiler ensures the public wrapper uses **named returns** so the closure can capture and assign them.

### Classfile Context

In a classfile-based game engine, the framework package might provide:

```go
// In the framework package (e.g., spx)
func OnMainThread(fn func()) {
    mainThreadQueue <- fn
}
```

Users can then write in their classfile:

```go
@onMainThread
func UpdateScore(delta int) {
    score += delta
}
```

Without needing to import or qualify `OnMainThread` explicitly.

---

## AST Representation

A decorator is represented in the XGo AST as a list of `DecoratorSpec` nodes attached to `FuncDecl`:

```go
type DecoratorSpec struct {
    Name    *Ident      // decorator function name
    Args    []Expr      // arguments (may be empty)
    At      token.Pos   // position of '@'
}

type FuncDecl struct {
    // ... existing fields ...
    Decorators []*DecoratorSpec  // nil if no decorators; ordered top-to-bottom
}
```

Decorators are stored in **source order** (top to bottom). The compiler applies them bottom-up during transformation.

---

## Restrictions

The following restrictions apply in this initial proposal:

1. **Functions only.** Decorators may not be applied to methods (including classfile methods) in this version. Method decorator support is deferred to a follow-up proposal.
2. **No variadic closure.** Decorated functions with variadic parameters (`...T`) require the compiler to expand the variadic slice explicitly in the generated closure. This is supported but the compiler must pass the slice directly rather than re-spreading it:
   ```go
   // For: func Foo(args ...int) { ... }
   func Foo(args ...int) {
       Decorator(func() { _xgo_Foo(args...) })
   }
   ```
3. **No generic functions.** Decorating generic (type-parameterized) functions is not supported in this version and results in a compiler error. Generic decorator support requires further design.
4. **Decorator arguments must be constants or package-level expressions.** Decorator arguments are evaluated at the call site in the generated wrapper. They may not reference local variables of the decorated function.
5. **No method decorators across packages.** Decorator lookup is limited to the current package and the classfile's framework package. Arbitrary imported decorator functions must be referenced by a qualified name if support is added in the future.

---

## Non-Goals

- **Dynamic decoration.** XGo decorators are a compiler rewrite, not a runtime protocol. There is no reflection-based or dynamic decorator mechanism.
- **Class/struct decorators.** Decorating type declarations is not in scope.
- **Decorator factories returning decorators.** Chained decorator factories (a function that returns a decorator function) are not supported in this proposal.

---

## Open Questions

1. **Naming scheme for internal functions.** Should the renamed original use `_xgo_<Name>` (current proposal) or another convention? The name must not conflict with user-defined identifiers.

2. **Error propagation.** Should the proposal define a convention for decorators that need to intercept or suppress errors returned by the wrapped function? One option is to allow the closure type to be `func() error` when the wrapped function returns an `error` as its last return value — enabling decorators like:

   ```go
   func RetryOnError(times int, fn func() error) {
       for i := 0; i < times && fn() != nil; i++ {}
   }
   ```

   This requires the compiler to match the trailing `error` return specially.

3. **Interaction with `defer`.** If the original function uses `defer`, the renamed `_xgo_<Name>` function retains the `defer` behavior. This is correct but should be documented clearly.

4. **Export visibility.** Should `_xgo_<Name>` be made accessible for testing purposes (e.g., via a build tag), or remain strictly internal?

5. **Method decorators.** The follow-up proposal should address decorating classfile methods, where the decorator may be framework-provided and the method signature is constrained by the classfile contract.

---

## Summary

| Aspect | Design |
|---|---|
| Syntax | `@name` or `@name(args...)` before `func` |
| Application order | Bottom-up (innermost decorator applied first) |
| Expansion | Compiler renames original to `_xgo_<Name>`, generates wrapper |
| Decorator signature | `func(extraArgs..., fn func())` |
| Resolution scope | Current package, then classfile framework package |
| Generics | Not supported (this version) |
| Methods | Not supported (this version; follow-up proposal) |
| Runtime overhead | None from decoration mechanism itself |

Function decorators give XGo a clean, expressive way to apply cross-cutting concerns while remaining fully transparent to the Go type system and toolchain. The generated code is idiomatic Go, inspectable, and debuggable without any special tooling.
