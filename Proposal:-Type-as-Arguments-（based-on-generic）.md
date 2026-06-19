XGo extends Go's generic function call syntax by allowing type parameters that cannot be inferred to be passed as leading positional arguments, rather than requiring the explicit bracket syntax `foo[T1, T2, ...]`. This is opt-in per function, controlled by the `XGox_` naming prefix convention.

## Motivation

Go's generic function call syntax requires users to supply non-inferrable type parameters inside square brackets:

```go
foo[T1, T2](arg1, arg2)
```

While precise, this syntax is unfamiliar to beginners, especially those coming from dynamically typed or scripting backgrounds. XGo aims to lower the barrier for new programmers and make generic APIs feel more natural and expressive.

## Specification

### Go-side Declaration

A Go function author opts into this feature by prefixing the function name with `XGox_`:

```go
func XGox_foo[T1 I1, T2 I2, ..., Tm Im, Tm+1 Im+1, ..., Tn In](arg1 ArgT1, arg2 ArgT2, ...)
```

Here:

- `T1, T2, ..., Tm` are type parameters that **cannot** be inferred from the call-site arguments and must be supplied explicitly.
- `Tm+1, ..., Tn` are type parameters that **can** be inferred and need not be supplied by the caller.

### XGo-side Call Syntax

XGo exposes `XGox_foo` to callers as simply `foo`. The non-inferrable type parameters `T1, ..., Tm` are passed as leading positional arguments:

**Expression form:**

```go
foo(T1, T2, ..., Tm, arg1, arg2, ...)
```

**Command form (statement context):**

```go
foo T1, T2, ..., Tm, arg1, arg2, ...
```

The compiler recognises that the first `m` arguments are types (not values) and rewrites the call to:

```go
XGox_foo[T1, T2, ..., Tm](arg1, arg2, ...)
```

## Example

### Go library

```go
// Package conv provides type-safe conversion utilities.

// XGox_As converts src to type T.
// T cannot be inferred because it only appears in the return position.
func XGox_As[T any](src any) (T, error) {
    v, ok := src.(T)
    if !ok {
        return *new(T), fmt.Errorf("cannot convert %T to %T", src, *new(T))
    }
    return v, nil
}
```

### XGo consumer

```go
import "conv"

// Expression form
v, err := conv.As(int, rawValue)

// Command form (in a statement context)
conv.As int, rawValue
```

Both are equivalent to the Go call `conv.XGox_As[int](rawValue)`.

## Design Decisions

### Opt-in via `XGox_` prefix

Applying this transformation to every generic function would be too broad and could introduce ambiguities (e.g. a `reflect.Type` value passed as a regular argument). Requiring the `XGox_` prefix ensures that only explicitly authored functions participate, keeping the feature's footprint small and the compiler's job unambiguous.

### Type arguments are leading, not trailing

Leading placement mirrors natural language reading order — "give me an `int` version of this value" — and avoids confusion with optional trailing variadic arguments.

### Inferrable parameters are still inferred

Only the `m` non-inferrable type parameters must be provided; the remaining `Tm+1, ..., Tn` are still inferred as usual. The caller never needs to think about inferrable parameters.

### Name stripping

`XGox_foo` is exposed in XGo as `foo`. The prefix is a compiler-level convention, invisible to XGo callers. IDEs and documentation tools should strip it when presenting the API to XGo users.

## Disambiguating Types from Values

The XGo compiler distinguishes type arguments from value arguments at the call site using the same type-vs-expression analysis it already performs for other constructs. A leading argument that resolves to a type identifier (or a composite type expression such as `[]int`, `map[string]int`) is treated as a type argument; anything else is treated as a value argument.

This means the following are all valid:

```go
foo([]byte, data)          // T = []byte
foo(map[string]int, data)  // T = map[string]int
foo(*MyStruct, data)       // T = *MyStruct
```

## Interaction with Existing Go Code

This feature lives entirely in XGo's compiler front-end. The generated Go code uses standard generic instantiation syntax (`XGox_foo[T](...)`), so:

- No changes to the Go compiler or runtime are required.
- Go consumers of an `XGox_`-prefixed function continue to use the normal bracket syntax.
- Interoperability and binary compatibility are unaffected.

## Summary of Naming Convention

| Layer | Name seen | Meaning |
|---|---|---|
| Go source | `XGox_foo` | Opt-in marker; type params are leading when called from XGo |
| XGo source | `foo` | Clean name; prefix is stripped by the compiler |
| Generated Go | `XGox_foo[T1, …, Tm](…)` | Standard generic instantiation |

## Constraints

### No mixing with "Type as Arguments (based on reflect.Type)"

XGo also supports a separate feature where a function accepts a `reflect.Type` value as its first argument, allowing callers to pass a bare type expression in its place. These two features must not be combined in a single call.

Specifically, if an `XGox_`-prefixed function has `reflect.Type` as its first value parameter `arg1`, the caller **must not** pass a bare type expression for that argument. Instead, the caller must use `reflect.TypeFor[T]()` explicitly:

```go
// Declaration
func XGox_foo[T any](t reflect.Type, arg1 ArgT1, ...) { ... }

// WRONG — bare type expression is not allowed for a reflect.Type parameter
foo(int, someValue)

// CORRECT — use reflect.TypeFor explicitly
foo(reflect.TypeFor[int](), someValue)
```

This rule prevents ambiguity: within an `XGox_`-prefixed call, leading bare type expressions are always consumed as generic type arguments `T1, ..., Tm`, never silently coerced into a `reflect.Type` value.

### Name conflict is a compile error

If a package exports both `foo` and `XGox_foo`, the XGo compiler raises a **compile-time error** rather than silently picking one:

```
ambiguous name "foo": package exports both "foo" and "XGox_foo"
```

Package authors are responsible for ensuring no such conflict exists. This makes the naming contract explicit and avoids surprising shadowing behaviour.

## Open Questions

1. **Method support** — `XGox_` will also apply to methods, but the details are more involved and will be addressed in a dedicated follow-up proposal.
2. **Tooling** — `gopls`, `xgo doc`, and other tools should be updated to strip the prefix and present the clean signature to XGo users.
