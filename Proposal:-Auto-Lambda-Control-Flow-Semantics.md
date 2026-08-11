This proposal extends the [Auto Lambda](https://github.com/goplus/xgo/issues/2828) parser-level sugar with a codegen-level companion feature. Auto Lambda itself is purely syntactic; this proposal is about what happens inside an Auto Lambda block once break, continue, and return are used.

## Background

Consider a function `foo` that uses `repeatUntil`, an Auto-Lambda-enabled command, to loop until some condition holds:

```go
func foo(...) (T1, T2, ...) {
	x := 0
	repeatUntil x > 10 {
		x = modify(x)
		if cond1(x) {
			break        // "break out of the repeatUntil"?
		}
		if cond2(x) {
			continue     // "skip to the next repeatUntil iteration"?
		}
		if cond3(x) {
			return v1, v2, ...   // "return from foo, not from the block"?
		}
	}
	return ...
}
```

Auto Lambda lets `repeatUntil x > 10 { ... }` be written without `=>`, but the block passed to `repeatUntil` is not actually inlined into `foo` — it is compiled as an ordinary Go closure and passed as a function value to `repeatUntil`'s implementation. Go's `break`, `continue`, and `return` are lexically scoped to the nearest enclosing closure, so *as a closure*, none of these keywords can do what a user visually expects when reading the code above.

If the block were compiled as a naive closure, `break`/`continue` would simply be illegal (there is no enclosing `for`/`switch`/`select` *inside* the closure), and `return v1, v2, ...` would return from the anonymous closure itself — which discards the values, since `repeatUntil`'s implementation does not know what to do with an arbitrary `(T1, T2, ...)` tuple. Control would fall back to wherever `repeatUntil` itself returns to (i.e. back into `foo`, at the call site), not out of `foo` entirely as the user's `return` statement visually suggests.

Auto Lambda commands that are conceptually **loops or control constructs** (`repeatUntil`, `times`, `forEver`, and similarly-shaped future commands) need `break`, `continue`, and `return` inside their block to behave as if the block were inlined native XGo control flow — not as if it were an ordinary closure body. This proposal defines that behavior and the compilation strategy that implements it.

## Non-Goals

- This proposal does not change the parsing rules defined by Auto Lambda.
- This proposal does not give explicit-lambda call sites (`=> { ... }`) any new control-flow behavior, regardless of which command they call. Explicit lambdas always keep ordinary Go closure semantics, exactly as today.
- This does not introduce a general "inline block" or macro-expansion mechanism to XGo. The block is still compiled as a real closure; only the interpretation of `break`/`continue`/`return` inside it changes, for a specific class of signatures, via the mechanism described below.

## The Core Distinction

| | Explicit Lambda (`=> { ... }`) | Auto Lambda (`{ ... }`) whose command expects a `func() int` block |
|---|---|---|
| Compiles to | Ordinary closure | Closure with a `status int` return value, wrapped by generated dispatch code |
| `break` inside the block | Illegal unless there is a real enclosing `for`/`switch`/`select` inside the closure itself | Exits the logical loop constructed by the command (e.g. stops `repeatUntil`) |
| `continue` inside the block | Same restriction as `break` | Skips to the next logical iteration of the command's loop |
| `return v1, v2, ...` inside the block | Returns from the closure itself, with the closure's own declared result types | Returns from the **enclosing XGo function** (e.g. `foo`), with `foo`'s declared result types |
| Values captured from the enclosing scope | Standard closure capture | Standard closure capture (unchanged) |

In short: **explicit lambdas are lambdas; Auto Lambda blocks whose command expects a `func() int` body are loops that happen to be implemented with a lambda.** Whether an Auto Lambda block gets loop-like control flow is not a spelling choice — it falls directly out of the Go signature the command author already wrote.

## Determining Control-Flow Eligibility From the Lambda's Signature

An Auto Lambda block never takes parameters of its own — a trailing `{ ... }` block is a block, not a parameterized function literal — so the block's Go signature can only ever be one of exactly two shapes:

- **`func()`** — no result value.
- **`func() int`** — a single `int` result.

No other shape is meaningful for an Auto Lambda block, so eligibility is decided by which of these two shapes the command's implementation declares for its lambda parameter:

- **Lambda parameter is `func()`** → the Auto Lambda block behaves exactly like an ordinary closure. `break`, `continue`, and bare `return` at the top level of the block are **rejected at compile time** (unless they are inside a real nested `for`/`switch`/`select`/function literal within the block, where they retain their normal Go meaning). This is identical, in effect, to what the explicit `=> { ... }` form already does — Auto Lambda syntax here is sugar over spelling only, exactly as the base proposal originally intended.
- **Lambda parameter is `func() int`** → the Auto Lambda block is control-flow-enabled. `break`, `continue`, and `return` at the top level of the block are rewritten using the status-code protocol described below.

### Consistency Requirement: the Command's Own Return Type

Because the call-site dispatch (described below) works by `switch`-ing on the *command function's own return value* — not the lambda's — the command function's declared return type must agree with its lambda parameter's return type:

| Lambda parameter | Command function's own return type | Valid? |
|---|---|---|
| `func()` | anything; the command's return value, if any, is treated as ordinary data, not a status code | ✅ (plain Auto Lambda sugar only) |
| `func() int` | `int` | ✅ (control-flow-enabled) |
| `func() int` | no return value, or any non-`int` type | ❌ compile-time error |

Concretely, `repeatUntil`'s implementation must look like:

```go
func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) int {
	...
}
```

— both the `body` parameter and `RepeatUntil` itself return `int`. If a framework author writes `func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) { ... }` (no return value) or `func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) error { ... }`, the compiler rejects the mismatch with an error explaining that the command's return type must match its lambda parameter's return type — either both absent or both `int`.

This requirement exists because the generated call-site code (below) needs the *outer* call's result to already be the same status code the *inner* closure produced, so it can `switch` on it directly without any extra translation step.

## Compilation Strategy

### The Status-Code Protocol

For a control-flow-enabled command (lambda parameter `func() int`, command itself returning `int`), the well-known status values are exposed via a runtime support package (`github.com/qiniu/x/xgo`):

```go
package xgo

const (
	Break    = 1
	Continue = 2
	Return   = -1
)
```

A status of `0` means "block finished normally, keep going" (i.e. neither `break`, `continue`, nor `return` fired).

When the compiler lowers a control-flow-enabled Auto Lambda block, every top-level `break`, `continue`, and `return` statement in that block is rewritten:

| User writes | Compiles to |
|---|---|
| `break` | `return xgo.Break` |
| `continue` | `return xgo.Continue` |
| `return v1, v2, ...` | `xgo.SetRetVal(struct{...}{v1, v2, ...}); return xgo.Return` |
| (falls off the end of the block) | `return 0` |

Because `foo`'s return values may be an arbitrary tuple `(T1, T2, ...)`, they cannot be threaded back through the closure's own `int` result. Instead they are boxed into an anonymous struct and stashed via `xgo.SetRetVal`, to be unpacked immediately after the call returns control to `foo`.

### Call-Site Dispatch

The call to the command function is wrapped in a `switch` on its returned status code, with a `goto`-based continue label. Applying this to `foo`, from the Background section, in full — including the code before and after the `repeatUntil` block — produces:

```go
import "github.com/qiniu/x/xgo"

func foo(...) (T1, T2, ...) {
	x := 0
_xgo_continue_1:
	switch RepeatUntil(
		func() bool { return x > 10 },
		func() int {
			x = modify(x)
			if cond1(x) {
				return xgo.Break
			}
			if cond2(x) {
				return xgo.Continue
			}
			if cond3(x) {
				xgo.SetRetVal(struct{v1 T1; v2 T2; ...}{v1, v2, ...})
				return xgo.Return
			}
			return 0
		},
	) {
	case xgo.Break:
		// no-op — falls through to the code after the loop
	case xgo.Continue:
		goto _xgo_continue_1
	case xgo.Return:
		_xgo_ret := xgo.RetVal().(struct{v1 T1; v2 T2; ...})
		return _xgo_ret.v1, _xgo_ret.v2, ...
	}
	return ...
}
```

Every `break`/`continue`/`return` in `foo`'s `repeatUntil` block has been rewritten per the table above, and the call to `RepeatUntil` is wrapped in the `switch`/`goto _xgo_continue_1` dispatch shown here, so that `return v1, v2, ...` genuinely returns out of `foo`, not merely out of the inner closure. Everything outside the `repeatUntil` block — the `x := 0` initialization and the trailing `return ...` — is untouched by this rewriting and compiles exactly as written. The label is named `_xgo_continue_1` (rather than a fixed name like `lzContinue`) so that multiple control-flow-enabled Auto Lambda blocks within the same function, including nested ones, each get a distinct, compiler-generated label (`_xgo_continue_2`, `_xgo_continue_3`, ...) with no risk of collision.

`RepeatUntil` itself only needs to know about `xgo.Break`, `xgo.Continue`, and `xgo.Return` as opaque `int` sentinels — it never needs to know the tuple shape being threaded through `SetRetVal`/`RetVal`:

```go
func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) int {
	for !__xgo_autoclosure_cond() {
		if ret := body(); ret != 0 {
			return ret
		}
	}
	return 0
}
```

Note the asymmetry between `Break`/`Continue` and `Return`:

- `Break`/`Continue` are handled by `RepeatUntil` itself (it stops or keeps looping), and by the generated `switch` at the call site (which does or doesn't `goto _xgo_continue_1`).
- `Return` is *not* interpreted by `RepeatUntil` at all — from `RepeatUntil`'s point of view it is just another non-zero status that stops the loop and is passed straight back up. All the "actually return from `foo`" behavior lives entirely in the generated call-site `switch`, via `xgo.RetVal()`.

This means command implementers do not need any special-case code to support `return`; any command whose body function returns a non-zero, non-`Break`/`Continue` status to stop iterating automatically gets correct `return` propagation for free, as long as its signature follows the `func() int` / `int` pairing and the call site is generated using this pattern.

### For Commands Without the `int` Prototype

For a command like `forEver` or `onKey` whose lambda parameter is plain `func()` (no result), the call site is generated exactly as under the base Auto Lambda proposal — a direct call passing an ordinary closure, with no `switch`/`goto` wrapper, and no rewriting of `break`/`continue`/`return` inside the block:

```go
forEver(func() {
	step 1
})
```

A `break`, `continue`, or bare `return` written at the top level of this block is a compile-time error, with a diagnostic pointing out that the command's lambda parameter is `func()`, not `func() int`, and therefore does not support loop-style control flow — the same error a user would get writing the equivalent explicit `forEver => { break }`.

### AST-Level Representation

`LambdaExpr` keeps the `AutoLambda` boolean introduced by the base proposal (recording spelling only). No new field is required at parse time, since control-flow eligibility is not a syntactic property — it is derived once during type checking, when the compiler resolves the command's function signature and sees whether the lambda parameter is `func()` or `func() int`. Implementations may still choose to cache the result as an internal flag for the statement-rewriting and call-site-generation passes; this is an implementation detail, not part of the AST's syntactic contract, and is not observable by tools that only care about spelling (formatters, etc. can continue to key off `AutoLambda` alone).

## Worked Example

Given the implementation:

```go
func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) int { ... }
```

`foo` from the Background section compiles to the Go shown under Call-Site Dispatch above, **because** `RepeatUntil`'s `body` parameter is `func() int` and `RepeatUntil` itself returns `int`. The compiler determined this purely by looking at `RepeatUntil`'s signature.

Contrast this with a command whose lambda has no result, e.g. `forEver(cmd func())`:

```go
forEver {
	step 1
	break     // compile error: forEver's block does not support break/continue/return,
	          // because forEver's lambda parameter is "func()", not "func() int"
}
```

And contrast both with the explicit form, which never supports loop-style control flow regardless of the command's signature:

```go
repeatUntil x > 10, => {
	x = modify(x)
	if cond1(x) {
		break     // compile error: break is not in a loop
	}
	...
}
```

Here `break` is illegal because the block is an ordinary closure with no enclosing loop of its own — exactly as it would be for any other Go/XGo closure. This is the intended, unchanged behavior for explicit lambdas no matter what the command's Go signature looks like, and is why the two spellings are *not* interchangeable once control-flow statements are involved.

## Compatibility

- Commands whose lambda parameter is plain `func()` are entirely unaffected by this proposal; their Auto Lambda blocks remain ordinary closures, exactly as under the base Auto Lambda proposal.
- Explicit `=> { ... }` call sites are entirely unaffected, for every command, regardless of its signature.
- Any Auto-Lambda-eligible command automatically becomes control-flow-enabled the moment its Go implementation's lambda parameter is (or is changed to) `func() int` with a matching `int` command return type — this falls directly out of the existing signature, with nothing else to declare.
- Changing a command's lambda parameter from `func()` to `func() int` (or vice versa) in a framework's Go implementation is a **behavior-changing**, not purely additive, change for any existing call sites that used a bare `break`/`continue`/`return` and previously failed to compile — those call sites would newly compile with loop-style semantics. Framework authors should treat such a signature change as a semantic version bump, not a patch-level change.

## Open Questions

- **Nested control-flow-enabled blocks.** If a control-flow-enabled command is called inside another control-flow-enabled command's block (e.g. `times` nested inside `repeatUntil`, both with `func() int` prototypes), a bare `break`/`continue` should presumably bind to the *innermost* enclosing block, matching ordinary Go loop-nesting intuition. This proposal assumes that behavior but does not yet specify labeled `break`/`continue` (`break Outer`) to target an outer block explicitly.
- **Panics and `recover` inside a control-flow-enabled block.** The status-code protocol only intercepts `break`/`continue`/`return`; a `panic` inside the block still propagates as an ordinary Go panic through the closure and the command function. Whether command implementations like `RepeatUntil` are expected to `recover` and re-panic in a way that preserves the illusion of "this is inlined code" (e.g. for stack traces) is left for the runtime-support-package design, not the language proposal.
- **Interaction with named results.** The `SetRetVal`/`RetVal` boxing shown here assumes `foo`'s results are unpacked positionally at the call site. If `foo` uses named result parameters, it's an open question whether the generated code should assign into the named results directly (`v1 = _xgo_ret.v1; v2 = _xgo_ret.v2; return`) rather than a bare `return _xgo_ret.v1, _xgo_ret.v2`, to preserve any `defer`-observable named-result semantics.
- **Should the `int`-returning convention be widened to a named type?** Requiring the literal type `int` (rather than, say, a defined type like `xgo.Status`) keeps the rule simple to state ("lambda parameter is `func()` or `func() int`, nothing else") but offers no type-level protection against a command author accidentally using `int` for an unrelated purpose. Left open pending experience with real framework code.
