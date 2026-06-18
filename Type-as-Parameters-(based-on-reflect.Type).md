This proposal introduces **Type as Parameters** syntax to XGo, allowing Go `reflect.Type` parameters to be passed using bare type expressions at call sites. This eliminates the boilerplate of `reflect.TypeFor[T]()` wrappers and makes reflection-heavy APIs feel as natural as generics.

---

## Motivation

Go's reflection API frequently requires passing `reflect.Type` values. Since Go 1.22, the idiomatic way to obtain a `reflect.Type` is:

```go
reflect.TypeFor[int]()
reflect.TypeFor[MyStruct]()
```

While this is more ergonomic than the older `reflect.TypeOf((*T)(nil)).Elem()` pattern, it still produces significant noise at call sites, especially when multiple types are passed:

```go
// Go — verbose call sites
foo(reflect.TypeFor[int]())
accept(reflect.TypeFor[A](), reflect.TypeFor[B](), reflect.TypeFor[C]())
register(reflect.TypeFor[Foo](), reflect.TypeFor[Bar](), reflect.TypeFor[Baz]())
```

This verbosity:

- **Obscures intent.** The type names are the semantic content; the `reflect.TypeFor` wrappers are pure ceremony.
- **Discourages reflection-based APIs.** Library authors avoid `reflect.Type` parameters knowing callers will find them painful to use.
- **Creates an inconsistency.** XGo already lets developers write more expressive code than Go in many areas; reflection should be no exception.

---

## Proposal

### Core Idea

When a function parameter is declared as `reflect.Type` (or `...reflect.Type`), XGo allows callers to pass a bare type expression at that position. The compiler automatically rewrites it to `reflect.TypeFor[T]()`.

### Syntax

```xgo
// Calling a single reflect.Type parameter
foo int
foo MyStruct
foo *http.Request

// Calling a variadic ...reflect.Type parameter
accept A, B, C
register Foo, Bar, Baz
```

### Target Function Signatures

The feature activates when the callee's parameter type is exactly `reflect.Type` (from the standard library `reflect` package):

```go
// Single reflect.Type parameter
func foo(t reflect.Type)

// Variadic reflect.Type parameters
func accept(typs ...reflect.Type)

// Mixed parameters — type expressions apply only to reflect.Type positions
func register(name string, t reflect.Type)
```

---

## Detailed Design

### Applicability Rules

1. **Direct `reflect.Type` parameter only.** The feature applies when the declared parameter type is `reflect.Type`. It does not apply to `interface{}`, `any`, or user-defined type aliases wrapping `reflect.Type`.

2. **Bare type expressions.** At a `reflect.Type` argument position, any valid Go type expression (named types, pointer types, slice types, map types, function types, etc.) may be written without wrapping.

3. **Variadic expansion.** For `...reflect.Type` parameters, a comma-separated list of type expressions is accepted; each is independently rewritten.

4. **Mixed argument lists.** Non-`reflect.Type` parameters continue to accept ordinary value expressions. Type expressions are only valid at positions whose declared type is `reflect.Type`.

### Compiler Rewrite

XGo lowers each bare type expression `T` at a `reflect.Type` parameter position to:

```go
reflect.TypeFor[T]()
```

The resulting Go code is standard and requires no runtime changes.

### Examples

| XGo | Generated Go |
|-----|--------------|
| `foo int` | `foo(reflect.TypeFor[int]())` |
| `foo *http.Request` | `foo(reflect.TypeFor[*http.Request]())` |
| `accept A, B, C` | `accept(reflect.TypeFor[A](), reflect.TypeFor[B](), reflect.TypeFor[C]())` |
| `register "events", MyEvent` | `register("events", reflect.TypeFor[MyEvent]())` |
| `schema.Add Table, Index, View` | `schema.Add(reflect.TypeFor[Table](), reflect.TypeFor[Index](), reflect.TypeFor[View]())` |

### Disambiguation

A bare identifier in Go expression context is already a valid expression (a variable or function reference). XGo must decide whether to treat it as a type expression or a value expression at a `reflect.Type` position.

**Resolution rule:** At a `reflect.Type` parameter position, XGo first attempts to resolve the argument as a **type**. If the identifier (or expression) resolves to a type in the current scope, it is treated as a type expression and rewritten to `reflect.TypeFor[T]()`. If it does not resolve to a type, it is treated as a value expression of type `reflect.Type` (e.g., a variable holding a `reflect.Type`).

This means:

```xgo
// t is a variable of type reflect.Type — treated as a value expression
foo t

// int is a built-in type — treated as a type expression, rewritten to foo(reflect.TypeFor[int]())
foo int

// MyStruct resolves to a type in scope — rewritten to foo(reflect.TypeFor[MyStruct]())
foo MyStruct
```

No ambiguity arises in practice because a variable shadowing a type name at a `reflect.Type` call site is an extremely unusual pattern.

---

## Impact on Existing Code

This is a **purely additive** change. Existing XGo and Go code calling `reflect.TypeFor[T]()` explicitly remains valid and continues to compile unchanged. The new syntax is only legal in XGo source files (`.xgo` / `.gox`); generated Go files always use the explicit form.

---

## Interaction with Other XGo Features

### Type as Params + `type XXX const (...)` Enums

If XGo introduces enum types with `type XXX const (...)`, those types are ordinary named types and work naturally with Type as Params:

```xgo
type Color const (Red; Green; Blue)

palette.Register Color  // register(reflect.TypeFor[Color]())
```

### Type as Params + Lambda Expressions

Lambda expressions that return `reflect.Type` values remain valid at these positions:

```xgo
accept => reflect.TypeOf(someValue)  // value expression, not a type expression
```

---

## Alternatives Considered

### A. Do nothing — require explicit `reflect.TypeFor[T]()`

Rejected. The verbosity is a real usability barrier, and XGo's stated goal is to make Go more expressive without sacrificing Go compatibility.

### B. Implicit conversion from type identifiers everywhere

Overly broad. Limiting the feature to `reflect.Type` parameter positions keeps the scope narrow and avoids surprising behavior in other contexts.

### C. A dedicated built-in function, e.g., `typeOf(T)`

This was considered as a lighter-weight alternative. However, it still requires explicit syntax at every call site and does not eliminate the noise for variadic cases. The parameter-position approach is more seamless.

### D. Allow `reflect.Type` aliases to also participate

Deferred. Supporting user-defined type aliases (e.g., `type MyType = reflect.Type`) would require deeper analysis and is not necessary for the common case. This can be revisited in a follow-up proposal.

---

## Open Questions

1. **Error messages.** When a user writes `foo MyVar` where `MyVar` is a value (not a type), the compiler should emit a clear error rather than confusing type-vs-value diagnostics.

2. **IDE / tooling support.** Type expressions at `reflect.Type` positions should be highlighted as types, not identifiers, in editors. The XGo language server protocol implementation should account for this.

3. **Qualified types.** Expressions like `foo pkg.Type` — where `pkg` could be a package or a value — follow standard Go resolution rules (package qualifier takes priority).

4. **Instantiated generic types.** Should `accept List[int]` be valid? This expands to `accept(reflect.TypeFor[List[int]]())`, which is valid Go. This should be supported.

---

## Reference Implementation Plan

1. Update the XGo parser to accept type expressions at `reflect.Type` argument positions.
2. Add a disambiguation pass in the type checker that distinguishes type-expression arguments from value-expression arguments at these positions.
3. Emit `reflect.TypeFor[T]()` in the Go code generator for each matched position.
4. Add diagnostic messages for common misuse patterns.
5. Update the XGo language specification and add test cases to the test suite.

---

## Conclusion

**Type as Parameters** removes a persistent friction point in reflection-heavy Go code. By recognizing `reflect.Type` positions and accepting bare type expressions there, XGo makes APIs that were previously awkward to call feel as clean and natural as generic function calls. The transformation is mechanical, the generated Go is standard, and existing code is entirely unaffected.