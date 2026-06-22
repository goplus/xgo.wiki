Extend the [Simplified Enum Type Declaration](https://github.com/goplus/xgo/issues/2751) feature to permit multiple enum types to share identical underlying constant values, provided the values are unambiguous within each type.

## Background

XGo's enum type declaration uses the following syntax:

```go
type Identifier const (
    Name1 [= Expr1]
    Name2 [= Expr2]
    ...
)
```

- `Identifier` becomes a new named type.
- Each `Name` becomes a constant of type `Identifier`.
- `Expr` follows the same rules as ordinary `const` declarations, including `iota` support and the "repeat previous expression" shorthand.

For example:

```go
type Weekday const (
    Sunday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)
```

This expands to underlying type `int` and is equivalent to:

```go
type Weekday int
const (
    Sunday    Weekday = iota
    Monday
    Tuesday
    Wednesday
    Thursday
    Friday
    Saturday
)
```

## Motivation

In real-world applications, it is common for different enum types to share a sentinel value with the same semantic meaning — most typically an empty or "no value" state. For example:

```go
type RepeatMode const (
    None    = ""
    Once    = "Once"
    Daily   = "Daily"
    Weekly  = "Weekly"
    Monthly = "Monthly"
    Yearly  = "Yearly"
)

type MonthlyRepeatOnDay const (
    None       = ""
    Sunday     = "Sunday"
    Monday     = "Monday"
    Tuesday    = "Tuesday"
    Wednesday  = "Wednesday"
    Thursday   = "Thursday"
    Friday     = "Friday"
    Saturday   = "Saturday"
    Day        = "day"
    Weekday    = "weekday"
    WeekendDay = "weekend day"
)
```

Here, `RepeatMode.None` and `MonthlyRepeatOnDay.None` both have the underlying value `""`. This is intentional and meaningful: each type independently models the concept of "not set". Forbidding this would force awkward workarounds such as distinct sentinel strings (e.g. `"none-repeat"` vs `"none-monthly"`) that compromise readability and correctness.

Under the current design (inherited from Go's package-level `const` blocks), two enum types in the same package cannot both declare a constant named `None` with the same value because both expand to package-level constants, causing a redeclaration conflict.

## Proposal

### Rule

Two or more enum type declarations in the same package may define constants with the **same name and same underlying value**. This is legal as long as:

1. The shared name resolves to the **same value** across all enum types that use it.
2. Within a single enum type, all constant names remain unique (no duplicates within one type).

When the above conditions hold, the XGo compiler emits a single package-level constant for the shared value and maps it to all relevant types without conflict.

### Legality examples

**Legal** — `None = ""` appears in both types with identical values:

```go
type RepeatMode const (
    None    = ""
    Once    = "Once"
    Daily   = "Daily"
    Weekly  = "Weekly"
    Monthly = "Monthly"
    Yearly  = "Yearly"
)

type MonthlyRepeatOnDay const (
    None       = ""
    Sunday     = "Sunday"
    Monday     = "Monday"
    Tuesday    = "Tuesday"
    Wednesday  = "Wednesday"
    Thursday   = "Thursday"
    Friday     = "Friday"
    Saturday   = "Saturday"
    Day        = "day"
    Weekday    = "weekday"
    WeekendDay = "weekend day"
)
```

**Illegal** — `None` appears in both types but with *different* underlying values:

```go
type RepeatMode const (
    None = "none"       // value: "none"
)

type MonthlyRepeatOnDay const (
    None = "no repeat"  // value: "no repeat" — conflicts with RepeatMode.None
)
```

This is a compile-time error because the two definitions of `None` carry different values. Allowing this would make the name `None` ambiguous and defeat the value-identity guarantee that makes cross-type sharing safe.

## Semantics

### Type safety

Even when the underlying value is shared, the two enum constants remain distinct types. `RepeatMode.None` and `MonthlyRepeatOnDay.None` are **not** assignable to each other without an explicit conversion:

```go
var r RepeatMode = RepeatMode.None           // OK
var m MonthlyRepeatOnDay = MonthlyRepeatOnDay.None  // OK
r = MonthlyRepeatOnDay.None                  // compile error: type mismatch
```

### Unqualified name resolution

When `None` is used without a type qualifier inside the package, the compiler resolves it by the usual XGo name-lookup rules. If the context type is unambiguous (e.g. a variable declared as `RepeatMode`), the correct typed constant is selected automatically. If the context is ambiguous, the programmer must qualify the name.

### `iota`-based enums

Sharing is equally applicable to integer-based enums:

```go
type Direction const (
    None = iota
    North
    South
    East
    West
)

type Priority const (
    None = 0   // same underlying value as Direction.None
    Low  = 1
    High = 2
)
```

This is legal because both `None` constants carry the value `0`.

## Error messages

When two enum types declare the same name with **different** underlying values, the compiler should emit a clear diagnostic:

```
./example.xgo:8:5: enum constant "None" already declared with value "none" (RepeatMode);
    cannot redeclare with value "no repeat" (MonthlyRepeatOnDay)
```

## Implementation notes

- During enum expansion, the compiler should maintain a package-level registry mapping `(name, value)` pairs to their originating enum types.
- A new `(name, value)` pair that matches an existing entry is accepted and linked to the new type.
- A new `(name, different_value)` pair for an already-registered name is rejected with the diagnostic above.
- The generated Go output can represent the shared constant as a single untyped constant (or typed to the first declaring enum type) and use explicit typed aliases or conversions for the remaining types, depending on the code-generation strategy chosen.

## Open questions

1. **Cross-package sharing.** This proposal covers same-package declarations only. Cross-package sharing of enum constant names is already handled naturally by Go's qualified identifiers (`pkg.None`) and is out of scope here.

2. **Reflection / string conversion.** If XGo generates `String()` or value-to-name converters for enum types, each type's converter should return its own type-local name regardless of value sharing.

## Conclusion

Allowing multiple enum types to share the same underlying value for identically named constants removes an artificial restriction that frequently arises in domain modeling. The rule is simple — same name, same value is allowed; same name, different value is an error — and preserves full type safety because the enum types themselves remain distinct.
