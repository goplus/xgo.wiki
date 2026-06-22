XGo extends Go with *static members* — constants, variables, and methods that belong to a type `T` rather than to an instance of `T`. This document describes how these constructs are represented in the XGo AST.

---

## 1. Static Constants

### Syntax

```go
// Outside a classfile
const T.name = ...

// Inside a classfile (all constants are implicitly static)
const name = ...
```

### AST Representation

Static constants use the standard `GenDecl` node with `Tok == token.CONST`. The `ValueSpec.HasStatic` flag is set to `true` whenever any name in the spec is in `.name` or `T.name` form.

| Field | Value |
|---|---|
| `GenDecl.Tok` | `token.CONST` |
| `ValueSpec.HasStatic` | `true` |
| `ValueSpec.Names[i]` | `*Ident` with name `"T.name"` or `".name"` |
| `ValueSpec.Values[i]` | the constant expression |

> **Note:** Inside a classfile, `const name = ...` is always static. In that case `HasStatic` is `false` because the name carries no `.` or `T.` prefix — the classfile context alone implies static semantics. The compiler resolves the owning type `T` from the enclosing classfile declaration.

---

## 2. Static Variables

### Syntax

```go
// Outside a classfile
var T.name V = ...

// Inside a classfile (two equivalent forms)
var T.name V = ...   // explicit type qualifier
var .name V = ...    // implicit: type is inferred from the enclosing classfile
```

### AST Representation

Static variables use `GenDecl` with `Tok == token.VAR`. `ValueSpec.HasStatic` is set to `true` for both forms below, because both carry a `.` or `T.` prefix in the name.

#### `T.name` form (explicit type qualifier)

| Field | Value |
|---|---|
| `GenDecl.Tok` | `token.VAR` |
| `ValueSpec.HasStatic` | `true` |
| `ValueSpec.Names[i]` | `*Ident` representing `T.name` |
| `ValueSpec.Type` | the variable type `V` (or `nil` if inferred) |
| `ValueSpec.Values[i]` | the initializer expression (or `nil`) |

#### `.name` form (classfile shorthand)

The leading dot signals that the owning type is the enclosing classfile class. The `*Ident` name begins with `.`:

| Field | Value |
|---|---|
| `GenDecl.Tok` | `token.VAR` |
| `ValueSpec.HasStatic` | `true` |
| `ValueSpec.Names[i]` | `*Ident` with name `".name"` |
| `ValueSpec.Type` | the variable type `V` |
| `ValueSpec.Values[i]` | the initializer expression (or `nil`) |

The compiler resolves the owning type from the enclosing classfile context when it encounters a name starting with `.`.

---

## 3. Static Functions and Methods

### Syntax

```go
// Outside a classfile
func T.Method(arg1 T1, ..., argN TN) (ret1 R1, ..., retM RM)

// Inside a classfile (two equivalent forms)
func T.Method(arg1 T1, ..., argN TN) (ret1 R1, ..., retM RM)  // explicit type qualifier
func .Method(arg1 T1, ..., argN TN) (ret1 R1, ..., retM RM)   // implicit classfile type
```

### AST Node: `FuncDecl`

```go
type FuncDecl struct {
    Doc      *CommentGroup // associated documentation; or nil
    Recv     *FieldList    // receiver (methods); or nil (functions)
    Name     *Ident        // function/method name
    Type     *FuncType     // function signature: parameters, results, and position of "func" keyword
    Body     *BlockStmt    // function body; or nil for external (non-Go) function
    Operator bool          // is operator or not
    Shadow   bool          // is a shadow entry
    IsClass  bool          // recv set by class
    Static   bool          // recv is static (class method)
}
```

For all static functions/methods, **`FuncDecl.Static = true`**.

### 3.1 `T.Method` Form — Explicit Type Qualifier

The receiver type is explicit. `Recv` is a `*FieldList` with exactly one field whose type is `T`.

| Field | Value |
|---|---|
| `Static` | `true` |
| `Recv` | `*FieldList` with `len(Recv.List) == 1`; `Recv.List[0].Type` is the type `T` |
| `Name` | `*Ident` with the method name (e.g., `"Method"`) |
| `IsClass` | `true` (receiver was set by classfile machinery) |

This mirrors how a regular Go method receiver is represented, except that `Static = true` marks the receiver as non-instance.

### 3.2 `.Method` Form — Implicit Classfile Type

The receiver type is omitted; only the leading dot indicates that this is a static member of the enclosing classfile class.

| Field | Value |
|---|---|
| `Static` | `true` |
| `Recv` | `*FieldList` that is **non-nil** but has `len(Recv.List) == 0` |
| `Name` | `*Ident` with the method name (e.g., `"Method"`) |
| `IsClass` | `true` |

The non-nil but empty `Recv` is the sentinel that distinguishes:
- a plain function (`Recv == nil`)
- a `.Method` static shorthand (`Recv != nil && len(Recv.List) == 0 && Static == true`)
- a `T.Method` static method (`Recv != nil && len(Recv.List) == 1 && Static == true`)
- a regular instance method (`Recv != nil && len(Recv.List) == 1 && Static == false`)

---

## 4. Decision Table

| Declaration form | Node | `Static` | `Recv` | `len(Recv.List)` |
|---|---|---|---|---|
| `func Foo(...)` | `FuncDecl` | `false` | `nil` | — |
| `func (t T) Method(...)` | `FuncDecl` | `false` | non-nil | 1 |
| `func T.Method(...)` | `FuncDecl` | `true` | non-nil | 1 |
| `func .Method(...)` | `FuncDecl` | `true` | non-nil | 0 |
| `var T.name V` | `GenDecl/VAR` | — | — | — |
| `var .name V` | `GenDecl/VAR` | — | — | — |
| `const T.name = ...` | `GenDecl/CONST` | — | — | — |
| `const name = ...` (classfile) | `GenDecl/CONST` | — | — | — |

---

## 5. `ValueSpec` Node

```go
type ValueSpec struct {
    Doc       *CommentGroup // associated documentation; or nil
    Names     []*Ident      // value names (len >= 1)
    Type      Expr          // value type; or nil
    Values    []Expr        // initial values; or nil
    Comment   *CommentGroup // line comments; or nil
    HasStatic bool          // true if any name is in ".name" or "T.name" form
}
```

`HasStatic` is set to `true` by the parser whenever at least one identifier in `Names` carries a static qualifier — either a leading dot (`.name`) or an explicit type prefix (`T.name`). It is `false` for ordinary `var`/`const` declarations, including plain `const name = ...` inside a classfile where static semantics are implied by context rather than by the name's syntax.

---

## 6. Reference Resolution Rules

### Outside a classfile

- `T.Method(...)` → look up static method `Method` on type `T`.
- `T.name` → look up static variable or constant `name` on type `T`.

### Inside a classfile (or from a work class accessing its project class)

The type qualifier may be omitted entirely:

```go
Method(arg1, arg2)  // equivalent to T.Method(arg1, arg2)
name                // equivalent to T.name
```

The compiler injects the enclosing classfile type during name resolution. This simplification is only valid in:
1. The classfile that declares the static member.
2. A *work class* accessing its corresponding *project class*.

---

## 7. Design Rationale

### Why a non-nil empty `Recv` for `.Method`?

A `nil` `Recv` is the established signal for a free function. Reusing it for `.Method` would require an additional flag. A non-nil but empty `FieldList` is unambiguous in existing Go AST traversal code and requires no changes to visitor interfaces — any visitor that already checks `Recv != nil` before inspecting `Recv.List` will handle this form safely.

### Why `Static` on `FuncDecl` rather than a wrapper node?

Static methods are syntactically close to instance methods; they share the same signature grammar, body representation, and documentation conventions. A single boolean flag on `FuncDecl` keeps the AST shallow and avoids duplicating all of `FuncDecl`'s fields in a separate node type.

### Constants are always static

In XGo classfiles, constants have no per-instance identity by definition. Marking them with a separate `Static` field would be redundant. The compiler treats all `const` declarations inside a classfile as static without additional AST annotation.

### Why `HasStatic` on `ValueSpec` rather than inspecting each `Ident`?

A caller would otherwise have to scan every name in `Names` looking for a leading `.` or a `T.` prefix to determine whether the spec declares any static member. `HasStatic` makes this O(1) and keeps the check at the spec level, consistent with how `FuncDecl.Static` works at the function level. It also provides a clear extension point: if a future spec mixes static and non-static names (currently not allowed, but conceivable), the per-`Ident` dot prefix still carries the ground truth while `HasStatic` serves as a fast summary flag.
