## Overview

XGo inherits Go's `for..range` statement unchanged and adds a second iteration
form, `for..in`, as syntactic sugar for value-oriented iteration. Both forms
operate over the same set of iterable expressions: integers, arrays, slices,
strings, maps, channels, range expressions (`start:end:step`), iterator
functions (range-over-func), and any object type that exposes an `XGo_Enum`
method returning an iterator function.

`for..in` differs from `for..range` in one key respect: when a single
variable is bound, `for..range` binds the **key** (Go's existing rule), while
`for..in` binds the **value**. This makes `for v in expr` read naturally as
"for each value in expr," matching the common case of iterating for values
rather than indices.

## Motivation

Go's range-clause overloads a single variable's meaning depending on the
iterated type and variable count: `for i := range slice` binds the index,
not the element. This is correct and necessary for Go's minimal syntax, but
it means the most common intent — "give me each value" — requires two
variables (`for _, v := range slice`) or a mental note that a lone bound
variable is an index, not a value.

`for..in` removes this friction for the common case while leaving
`for..range` fully available for index/key-oriented iteration, mutation via
`=`, and any code that already relies on Go's range semantics. The two forms
coexist; neither replaces the other.

Additionally, XGo's class and object model benefits from a way for
user-defined types to participate in range/`in` iteration without
implementing `sort.Interface`-style multi-method protocols. The `XGo_Enum()`
convention gives any type a single, minimal hook into both `for..range` and
`for..in`.

## 1. Syntax

### 1.1 `for..range`

Unchanged from Go:

```ebnf
RangeStmt   = "for" [ ExpressionList "=" | IdentifierList ":=" ] "range" Expression Block .
```

All of Go's forms remain valid: `for range expr`, `for k := range expr`,
`for k, v := range expr`, and the assignment form `for k, v = range expr`
with pre-declared variables.

### 1.2 `for..in`

```ebnf
ForInStmt    = "for" InClause Block .
InClause     = IdentifierList "in" Expression .
IdentifierList = identifier | identifier "," identifier .
```

Two forms are supported:

```xgo
for v in expr { ... }     // binds the value
for k, v in expr { ... }  // binds the key/index and the value
```

`for..in` always declares new variables in the scope of the loop body; there
is no assignment form (`for v = in expr` is not valid syntax). A variable
that should not be used may be written as `_`, per normal XGo/Go rules.

`for..in` with zero identifiers (`for in expr`) is not valid; use
`for range expr` for iteration performed purely for side effects.

## 2. Iterable Expressions

`expr` in both `range` and `in` clauses may be one of:

1. `int` — same as Go's range-over-int.
2. `array`, `slice`, `string`, `map`, `chan` — same as Go.
3. `RangeExpr`, written `start:end` or `start:end:step` — an XGo-native
   numeric range, independent of any variable's type.
4. `func` matching one of Go's range-over-func iterator signatures:
   - `func(yield func() bool)`
   - `func(yield func(V) bool)`
   - `func(yield func(K, V) bool)`
5. Any type `T` (or `*T`) with a method `XGo_Enum() F`, where `F` is one of
   the three iterator function types listed above. `XGo_Enum` takes no
   parameters and returns exactly one value.

For case 5, the compiler rewrites the range/in clause to iterate over
`expr.XGo_Enum()` instead of `expr` directly, then applies the rules for
case 4. This rewrite applies uniformly to both `for..range` and `for..in`.

Resolution order: the compiler first checks whether `expr`'s type is a
built-in rangeable kind (int, array, slice, string, map, chan, func) or a
`RangeExpr`. If not, it looks for an `XGo_Enum() F` method on the type or
its pointer type. If neither applies, the expression is not rangeable and
compilation fails.

### 2.1 `RangeExpr`

```ebnf
RangeExpr = Expression ":" Expression [ ":" Expression ] .
```

`start:end` produces the half-open sequence `start, start+1, ..., end-1`.
`start:end:step` produces `start, start+step, start+2*step, ...` while the
value remains less than `end` (for positive `step`) or greater than `end`
(for negative `step`). `step` defaults to `1` and must not be `0`. `start`
and `end` may be any expression of a common integer type; `RangeExpr` itself
is not a value and may only appear directly as the `expr` in a `range` or
`in` clause.

## 3. Semantics by Category

The table below defines what `for v in expr` and `for k, v in expr` bind, in
terms of the values Go's own range clause would produce for the same `expr`.

| Category                          | Go range produces | `for v in expr` binds | `for k, v in expr` binds |
|------------------------------------|--------------------|------------------------|----------------------------|
| `int`                              | index only         | the index              | invalid (only one value)   |
| `array` / `slice`                  | index, element      | the element            | index, element              |
| `string`                           | byte index, rune     | the rune                | byte index, rune             |
| `map`                              | key, value           | the value               | key, value                   |
| `chan`                             | value only           | the value               | invalid (only one value)   |
| `RangeExpr` (`start:end:step`)     | n/a (XGo-only)      | successive stepped value | invalid (only one value) |
| `func(yield func() bool)`          | (none)              | invalid (no value)     | invalid (no value)          |
| `func(yield func(V) bool)`         | value only           | the value               | invalid (only one value)   |
| `func(yield func(K, V) bool)`      | key, value           | the value (key discarded) | key, value                |
| `T` with `XGo_Enum() F`            | per `F` above       | per `F` above          | per `F` above               |

The rule is uniform: for any category that yields two components, `for v in
expr` binds the **second** (value) component and discards the first; `for k,
v in expr` binds both, in the same order Go's range would.

For categories that yield a single component (`int`, `chan`, `RangeExpr`,
`func(yield func(V) bool)`), that single component is treated as the value
and bound directly by `for v in expr`; `for k, v in expr` is a compile error
since there is no second component to bind.

## 4. Desugaring

`for..in` compiles to a standard Go `RangeStmt` wherever Go has a native
range-over-X form; `RangeExpr` has no Go equivalent and always compiles to a
C-style `for` loop. The general transformation is:

- `for v in expr { body }` → `for <key> := range expr { body }`, where
  `<key>` is `_` if the category yields two components, or `v` itself if the
  category yields only one component (in which case there is no discard).
- `for k, v in expr { body }` → `for k, v := range expr { body }`.
- If `expr`'s type has `XGo_Enum() F` and is not itself a built-in rangeable
  kind, `expr` is first replaced with `expr.XGo_Enum()`.

### 4.1 Array, slice, string, map, chan (Go's classic range types)

These five categories share Go's native `RangeStmt`; only the binding of a
lone variable changes. XGo's `[1, 2, 3]` slice literal is a valid `expr` for
both forms.

```xgo
for i, v := range [1, 2, 3] {
	echo i, v
}
```

```go
for i, v := range []int{1, 2, 3} {
	println(i, v)
}
```

```xgo
for v in [1, 2, 3] {
	echo v
}

for i, v in [1, 2, 3] {
	echo i, v
}
```

```go
for _, v := range []int{1, 2, 3} {
	println(v)
}

for i, v := range []int{1, 2, 3} {
	println(i, v)
}
```

```xgo
for v in m {
	echo v
}

for k, v in m {
	echo k, v
}
```

```go
for _, v := range m {
	println(v)
}

for k, v := range m {
	println(k, v)
}
```

```xgo
for c in "héllo" {
	echo c
}
```

```go
for _, c := range "héllo" {
	println(c)
}
```

```xgo
for v in ch {
	echo v
}
```

```go
for v := range ch {
	println(v)
}
```

`for k, v in ch` is a compile error: range-over-chan produces only one
value.

### 4.2 int

```xgo
for i in 5 {
	echo i
}
```

```go
for i := range 5 {
	println(i)
}
```

`for k, v in 5` is a compile error: range-over-int produces only one value.

### 4.3 RangeExpr

`RangeExpr` has no Go range equivalent; both `for..range` and `for..in`
desugar it to a C-style `for` loop.

```xgo
for v in 1:10 {
	echo v
}
```

```go
for v := 1; v < 10; v++ {
	println(v)
}
```

```xgo
for v in 0:10:2 {
	echo v
}
```

```go
for v := 0; v < 10; v += 2 {
	println(v)
}
```

```xgo
for v := range 10:0:-1 {
	echo v
}
```

```go
for v := 10; v > 0; v += -1 {
	println(v)
}
```

`for k, v in 1:10:2` is a compile error: `RangeExpr` produces only one
value.

### 4.4 func (range-over-func)

Single-value iterator:

```xgo
func Seq(yield func(int) bool) {
	for i := 0; i < 3; i++ {
		if !yield(i) {
			return
		}
	}
}

for v in Seq {
	echo v
}
```

```go
for v := range Seq {
	println(v)
}
```

Two-value iterator:

```xgo
func Seq2(yield func(string, int) bool) {
	yield("a", 1)
	yield("b", 2)
}

for k, v in Seq2 {
	echo k, v
}
```

```go
for k, v := range Seq2 {
	println(k, v)
}
```

Single-variable `in` over a two-value iterator discards the first component:

```xgo
for v in Seq2 {
	echo v
}
```

```go
for _, v := range Seq2 {
	println(v)
}
```

Zero-value iterator (`func(yield func() bool)`) supports only `for..range`;
`for v in ...` and `for k, v in ...` are compile errors since there is no
value to bind.

### 4.5 Object with `XGo_Enum()`

```xgo
type Tree struct {
	// ...
}

func (t *Tree) XGo_Enum() func(func(int) bool) {
	return func(yield func(int) bool) {
		// in-order traversal, calling yield(v) for each element
	}
}

var tree Tree
for v in tree {
	echo v
}
```

```go
for v := range tree.XGo_Enum() {
	println(v)
}
```

The same rewrite applies to `for..range`:

```xgo
for v := range tree {
	echo v
}
```

```go
for v := range tree.XGo_Enum() {
	println(v)
}
```

A two-value `XGo_Enum`:

```xgo
type OrderedMap struct {
	// ...
}

func (m *OrderedMap) XGo_Enum() func(func(string, int) bool) {
	return func(yield func(string, int) bool) {
		// iterate in insertion order
	}
}

var om OrderedMap
for k, v in om {
	echo k, v
}
```

```go
for k, v := range om.XGo_Enum() {
	println(k, v)
}
```

## 5. Restrictions

- `for..in` never takes an assignment form; only new variables may be
  declared. Code that needs to write into existing variables must use
  `for..range`.
- `for k, v in expr` requires `expr`'s iteration protocol to produce two
  components (array, slice, string, map, `func(yield func(K, V) bool)`, or
  an `XGo_Enum()` returning one of these). Applying it to `int`, `chan`,
  `RangeExpr`, or `func(yield func(V) bool)` is a compile error.
- `for v in expr` requires at least one produced component. Applying it to
  `func(yield func() bool)` (or an `XGo_Enum()` returning that type) is a
  compile error; use `for range expr` instead.
- `RangeExpr`'s `step`, if present, must not be `0`; a literal `0` step is a
  compile error, and a non-constant `0` step is a runtime error.
  `RangeExpr` may only appear directly as the `expr` of a `range` or `in`
  clause — it is not a first-class value and cannot be assigned, passed, or
  stored.
- `XGo_Enum` must take no parameters and return exactly one value, whose
  type is one of the three range-over-func signatures. A method named
  `XGo_Enum` with any other signature does not satisfy the protocol, and
  `expr` is treated as not rangeable.
- Method-set rules are standard: an `XGo_Enum` defined on `*T` is visible
  through a value of type `T` only if that value is addressable, exactly as
  for any other pointer-receiver method.

## 6. Grammar Summary

```ebnf
ForStmt        = "for" ( Condition | ForClause | RangeStmt | ForInStmt ) Block .

RangeStmt      = [ ExpressionList "=" | IdentifierList ":=" ] "range" Expression .
ForInStmt      = IdentifierList "in" Expression .

RangeExpr      = Expression ":" Expression [ ":" Expression ] .
IdentifierList = identifier | identifier "," identifier .
```
