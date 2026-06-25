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

XGo supports two forms of decorator function signature, distinguished by how the wrapped function is passed.

### Form 1: Closure (`fn func()`)

The last parameter is a `func()` closure. The compiler generates a closure that captures all named return variables of the decorated function, so the decorator does not need to know the return types.

```go
// Zero-argument decorator
func Log(fn func()) { ... }

// Parameterized decorator (cannot inspect return values)
func Timeout(d time.Duration, fn func()) { ... }
```

This form is simple and sufficient when the decorator only needs to control *when* or *whether* the function runs, without inspecting its return values.

### Form 2: Function value + arguments (`fn any, args ...any`)

The last two parameters are `fn any` followed by `args ...any`. The compiler passes the original (renamed) function value as `fn`, followed by all input arguments and then pointers to all return variables as `args`.

```go
// Decorator that can inspect/modify return values
func Retry(times int, fn any, args ...any) { ... }
```

This form allows the decorator to call `fn` via reflection, read the output pointers in `args` after each call, and decide whether to retry or abort based on the actual return values (e.g., checking whether the last `error` is nil).

The convention for `args` is:

```
args = [arg1, arg2, ..., &ret1, &ret2, ...]
```

All input arguments come first (passed by value), followed by pointers to each return variable (in declaration order).

---

## Compiler Transformation

### Form 1: Closure expansion

Given a decorator with a trailing `func()` parameter:

```go
func Log(fn func()) { ... }

@log
func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}
```

The compiler produces:

```go
func _xgo_Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}

func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    Log(func() {
        ret1, ret2, ... = _xgo_Foo(arg1, arg2, ...)
    })
    return
}
```

Key points:

- The original function body moves to `_xgo_<FuncName>`.
- The public wrapper uses named returns so the closure can assign them.
- If the original function has no return values, the closure body is simply `_xgo_Foo(arg1, arg2, ...)`.

### Form 2: Function value + arguments expansion

Given a decorator with trailing `fn any, args ...any` parameters:

```go
func Retry(times int, fn any, args ...any) { ... }

@retry(3)
func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}
```

The compiler produces:

```go
func _xgo_Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    // original body
}

func Foo(arg1 ArgT1, arg2 ArgT2, ...) (ret1 RetT1, ret2 RetT2, ...) {
    Retry(3, _xgo_Foo, arg1, arg2, ..., &ret1, &ret2, ...)
    return
}
```

The decorator receives the original function as a plain value and all arguments plus output pointers in `args`. It is responsible for calling `fn` via reflection and reading/writing through the pointers.

### Stacked Decorators

Stacked decorators always produce exactly two functions: `_xgo_Foo` and `Foo`. The compiler selects the expansion form for each decorator independently based on its signature, and nests them bottom-up.

```go
@log
@retry(3)
func Foo(arg1 ArgT1) (ret1 RetT1) { ... }
```

Here `@retry` uses Form 2 and `@log` uses Form 1. Expands to:

```go
func _xgo_Foo(arg1 ArgT1) (ret1 RetT1) { ... }

func Foo(arg1 ArgT1) (ret1 RetT1) {
    Log(func() {
        Retry(3, _xgo_Foo, arg1, &ret1)
    })
    return
}
```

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

For a decorator `@name(a, b, ...)` applied to a function, the compiler looks for a function named `name` (case-insensitive first letter, per XGo convention) and determines which form applies based on the trailing parameter(s):

**Form 1** is matched when the last parameter of `name` is a bare `func()` (no parameters, no return values):

- The leading parameters of `name` must match the types of the arguments in `@name(a, b, ...)`.
- The compiler generates a closure capturing all named return variables.

**Form 2** is matched when the last two parameters of `name` are `fn any` followed by `args ...any`:

- The leading parameters of `name` must match the types of the arguments in `@name(a, b, ...)`.
- The compiler passes `_xgo_<FuncName>` as `fn`, followed by all input arguments, followed by pointers to all return variables, as the `args` slice.

If neither form matches, or no function named `name` is found in the resolution scope, a compiler error is reported.

---

## Examples

### Retry on Error

`Retry` needs to inspect the `error` return value to decide whether to retry. It uses Form 2:

```go
// Framework or package definition
func Retry(times int, fn any, args ...any) {
    for i := 0; i < times; i++ {
        reflect.ValueOf(fn).Call(reflectArgs(args))
        if err, ok := outErr(args); ok && err == nil {
            return
        }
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
    Retry(3, _xgo_FetchData, url, &data, &err)
    return
}
```

The decorator receives `_xgo_FetchData` as `fn`, `url` as the first element of `args`, and `&data`, `&err` as the remaining elements. After each call it can read `*err` to decide whether to retry.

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

2. **Interaction with `defer`.** If the original function uses `defer`, the renamed `_xgo_<Name>` function retains the `defer` behavior. This is correct but should be documented clearly.

3. **Export visibility.** Should `_xgo_<Name>` be made accessible for testing purposes (e.g., via a build tag), or remain strictly internal?

4. **Method decorators.** The follow-up proposal should address decorating classfile methods, where the decorator may be framework-provided and the method signature is constrained by the classfile contract.

---

## Summary

| Aspect | Design |
|---|---|
| Syntax | `@name` or `@name(args...)` before `func` |
| Application order | Bottom-up (innermost decorator applied first) |
| Expansion | Compiler renames original to `_xgo_<Name>`, generates wrapper |
| Decorator form 1 | Trailing `fn func()` — closure, no access to return values |
| Decorator form 2 | Trailing `fn any, args ...any` — function value + inputs + output pointers |
| Resolution scope | Current package, then classfile framework package |
| Generics | Not supported (this version) |
| Methods | Not supported (this version; follow-up proposal) |
| Runtime overhead | None from decoration mechanism itself |

Function decorators give XGo a clean, expressive way to apply cross-cutting concerns while remaining fully transparent to the Go type system and toolchain. The generated code is idiomatic Go, inspectable, and debuggable without any special tooling.
