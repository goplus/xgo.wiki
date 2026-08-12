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

Certain Auto Lambda commands need `break`, `continue`, and `return` inside their block to behave as if the block were inlined native XGo control flow — not as if it were an ordinary closure body. This proposal defines that behavior, precisely which commands qualify, and the compilation strategy that implements it.

## Non-Goals

- This proposal does not change the parsing rules defined by Auto Lambda.
- This proposal does not give explicit-lambda call sites (`=> { ... }`) any new control-flow behavior, regardless of which command they call. Explicit lambdas always keep ordinary Go closure semantics, exactly as today.
- This does not introduce a general "inline block" or macro-expansion mechanism to XGo. The block is still compiled as a real closure; only the interpretation of `break`/`continue`/`return` inside it changes, for a specific class of signatures, via the mechanism described below.

## Motivating Example

Before defining the rule precisely, consider a single `onStart` block that mixes several different Auto-Lambda-enabled commands:

```go
onStart {
	x := 1
	repeatUntil x > 10 {
		echo "Hi"
		x++
	}
	when x == 11 {
		echo "x = 11"
	}
	forEver {
		step 1
	}
}
```

Four different commands appear here: `onStart`, `repeatUntil`, `when`, and `forEver`. Intuitively, `onStart`'s block should be treated as an ordinary function body — an event handler that XGo hands off to run later. `repeatUntil`, `when`, and `forEver`, by contrast, should be treated as if their blocks were inlined `BlockStmt`s directly into the surrounding code, with `break`/`continue`/`return` behaving accordingly. This proposal defines exactly how the compiler tells these two groups apart.

## The Core Distinction

| | Explicit Lambda (`=> { ... }`) | Auto Lambda (`{ ... }`) whose command expects a `func() int` block |
|---|---|---|
| Compiles to | Ordinary closure | Closure with a `status int` return value, wrapped by generated dispatch code |
| `break` inside the block | Illegal unless there is a real enclosing `for`/`switch`/`select` inside the closure itself | Exits the logical loop constructed by the command (e.g. stops `repeatUntil`), or, with a label, exits a real enclosing labeled statement outside the command entirely |
| `continue` inside the block | Same restriction as `break` | Skips to the next logical iteration of the command's loop, or, with a label, resumes a real enclosing labeled loop outside the command entirely |
| `return v1, v2, ...` inside the block | Returns from the closure itself, with the closure's own declared result types | Returns from the **enclosing XGo function** (e.g. `foo`), with `foo`'s declared result types |
| Values captured from the enclosing scope | Standard closure capture | Standard closure capture (unchanged) |

In short: **explicit lambdas are lambdas; Auto Lambda blocks whose command expects a `func() int` body are statements that happen to be implemented with a lambda.** Whether an Auto Lambda block gets statement-like control flow is not a spelling choice — it falls directly out of the Go signature the command author already wrote.

## What Actually Determines `func()` vs `func() int`

It is tempting to read the two shapes as "loop" vs "not a loop." **That reading is wrong.** The real criterion is about *when and how many times the block runs relative to the enclosing call*, not whether the command happens to repeat:

- **Synchronous, call-scoped commands** — the block runs zero or more times, but strictly *during* the call to the command function, and the command function does not return to its caller until the block is done running for this invocation. `repeatUntil`, `times`, `forEver`, and `when` are all in this category: `when`'s block runs at most once, `forEver`'s runs indefinitely, but in both cases every execution of the block happens while `foo`'s stack frame for that statement is still live. These commands take `func() int` and are control-flow-enabled — it is meaningful and safe for `return` inside the block to unwind all the way out of `foo`, because `foo` is still on the stack the whole time the block could possibly run. The compiler treats such a block as if it were a `BlockStmt` inlined at the call site.

- **Deferred / event-driven commands** — the block is *stored* by the command (e.g. as an event handler) and invoked later, possibly zero or many times, on its own schedule, generally after the call to the command function itself has already returned. `onStart` and `onKey` are in this category. By the time such a block actually runs, `foo` may have already returned — there is no meaningful "return from `foo`" to unwind to, and no meaningful "break out of foo's enclosing loop" either. These commands must take plain `func()`, and their blocks keep ordinary Go closure semantics, exactly as under the base Auto Lambda proposal. The compiler treats such a block as an ordinary function literal.

So the question a framework author should ask when choosing their lambda parameter's signature is not "does my command loop?" but: **is the block's entire lifetime nested inside my own function call, or do I hand it off to run independently?** The former is `func() int`; the latter is `func()`. Whether the command happens to be loop-shaped, conditional-shaped, or run-once is a separate question — `when` is control-flow-enabled despite not being a loop at all (see below).

Applying this to the motivating example: `onStart`'s block is handed off to run later as an event callback, so it is a plain `func()` and is treated as a function body. `repeatUntil`, `when`, and `forEver`'s blocks all execute synchronously within the current call, so they are `func() int` and are each treated as an inlined `BlockStmt`, with `break`/`continue`/`return` rewritten per the protocol below.

## Determining Control-Flow Eligibility From the Lambda's Signature

An Auto Lambda block never takes parameters of its own — a trailing `{ ... }` block is a block, not a parameterized function literal — so the block's Go signature can only ever be one of exactly two shapes:

- **`func()`** — no result value.
- **`func() int`** — a single `int` result.

No other shape is meaningful for an Auto Lambda block, so eligibility is decided by which of these two shapes the command's implementation declares for its lambda parameter:

- **Lambda parameter is `func()`** → the block is a genuine function literal handed to the command (typically to be invoked later, as for `onStart`/`onKey`). The Auto Lambda block behaves exactly like an ordinary closure. `break`, `continue`, and bare `return` at the top level of the block are **rejected at compile time** (unless they are inside a real nested `for`/`switch`/`select`/function literal within the block, where they retain their normal Go meaning). This is identical, in effect, to what the explicit `=> { ... }` form already does — Auto Lambda syntax here is sugar over spelling only, exactly as the base proposal originally intended.
- **Lambda parameter is `func() int`** → the block is treated as an inlined `BlockStmt`, run synchronously within the command's own call. `break`, `continue`, and `return` at the top level of the block are rewritten using the status-code protocol described below.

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
	ContinueLabel = -4 // continue with label (ContinueLabel - N)
	Continue      = -3 // continue without label
	ReturnVals    = -2 // return with value
	Return        = -1 // return without value
	Break         = 1  // break without label
	BreakLabel    = 2  // break with label (BreakLabel + N)
)
```

A status of `0` means "block finished normally, keep going" (i.e. none of `break`, `continue`, or `return` fired).

**`return` has two forms, rewritten differently**, because they need different code generation:

- **Bare `return`** (no expression list) rewrites to `return xgo.Return`. This form only makes sense once the block has already arranged for `foo`'s result values to be correct — typically by assigning directly into `foo`'s named result variables, which the closure captures by reference exactly like any other variable from the enclosing scope. At the call site, `xgo.Return` simply triggers a bare `return` back in `foo`, which returns whatever those named results currently hold.
- **`return v1, v2, ...`** (an explicit expression list) rewrites to `xgo.SetRetVal(...); return xgo.ReturnVals`. Since `foo`'s results may be an arbitrary tuple, they're boxed into an anonymous struct and stashed via `xgo.SetRetVal`, to be unboxed and returned positionally at the call site.

**`break` has two forms, rewritten differently, depending on whether it carries a label:**

- **Bare `break`** rewrites to `return xgo.Break`, and means "stop the current command's own loop" (or, for a non-looping command like `when`, "skip the rest of this block" — see the `when` example below).
- **`break label`** rewrites to `return xgo.BreakLabel + N`, where `label` must name a real enclosing `for`/`switch`/`select` statement that lexically contains the *entire Auto Lambda call* in the original source — not merely the block, since the block itself is compiled into a separate closure with no visibility into labels declared outside it. Because a single control-flow-enabled block may reference more than one distinct outer label, each distinct label is assigned a compiler-generated index `N`, starting at `0`, in order of first appearance within that block; the call site then gets one `case xgo.BreakLabel + N:` per distinct label, each containing the actual `break label` Go statement. These indices are local to a single generated call site — a different control-flow-enabled block starts renumbering from `0` again, since the case values only need to be unique within that block's own `switch`. A `break label` referencing a label that does not genuinely enclose the call site is a compile-time error, exactly as Go itself rejects an undefined or out-of-scope label.

**`continue` has two forms, rewritten differently, depending on whether it carries a label:**

- **Bare `continue`** rewrites to `return xgo.Continue`, and means "next iteration of the current command's own loop." See the Open Question below on what this means for non-looping commands such as `when`.
- **`continue label`** rewrites to `return xgo.ContinueLabel - N`, where `label` must name a real enclosing `for`/`switch`/`select` statement that lexically contains the *entire Auto Lambda call*, exactly as for `break label`. The call site gets a matching `case xgo.ContinueLabel - N:` containing the actual `continue label` Go statement. `N` is assigned per distinct label, starting at `0`, counted separately for `break label` and `continue label` — so a label referenced by both a `break label` and a `continue label` within the same block gets index `0` in each of the two `BreakLabel`/`ContinueLabel` numbering sequences, as in the worked example below, where `outer` is the only label used either way and so is index `0` for both `break outer` and `continue outer`.

| User writes | Compiles to |
|---|---|
| `break` | `return xgo.Break` |
| `break label` | `return xgo.BreakLabel + N` (`N` = the label's compiler-assigned index among `break label` uses in this block, starting at 0) |
| `continue` | `return xgo.Continue` |
| `continue label` | `return xgo.ContinueLabel - N` (`N` = the label's compiler-assigned index among `continue label` uses in this block, starting at 0) |
| `return` (no expressions) | `return xgo.Return` |
| `return v1, v2, ...` | `xgo.SetRetVal(struct{...}{v1, v2, ...}); return xgo.ReturnVals` |
| (falls off the end of the block) | `return 0` |

### Call-Site Dispatch

The call to the command function is wrapped in a `switch` on its returned status code, with a `goto`-based continue label and one `case` per distinct label targeted by `break label` or `continue label`. Applying this to a version of `foo` that uses a real enclosing labeled loop, a bare `break`, a labeled `break outer`, a bare `continue`, a labeled `continue outer`, a value-returning `return`, and a named-result bare `return`:

```go
func foo(...) (ret1 T1, ret2 T2, ...) {
	x := 0
outer:
	for {
		repeatUntil x > 10 {
			x = modify(x)
			if cond1(x) {
				break
			}
			if cond2(x) {
				break outer
			}
			if cond3(x) {
				continue
			}
			if cond4(x) {
				continue outer
			}
			if cond5(x) {
				return v1, v2, ...
			}
			if cond6(x) {
				ret1, ret2, ... = v1, v2, ...
				return
			}
		}
	}
	return ...
}
```

compiles to:

```go
import "github.com/qiniu/x/xgo"

func foo(...) (ret1 T1, ret2 T2, ...) {
	x := 0
outer:
	for {
	_xgo_continue_1:
		switch RepeatUntil(
			func() bool {
				return x > 10
			},
			func() int {
				x = modify(x)
				if cond1(x) {
					return xgo.Break
				}
				if cond2(x) {
					return xgo.BreakLabel + 0 // break outer
				}
				if cond3(x) {
					return xgo.Continue
				}
				if cond4(x) {
					return xgo.ContinueLabel - 0 // continue outer
				}
				if cond5(x) {
					xgo.SetRetVal(struct{v1 T1; v2 T2; ...}{v1, v2, ...})
					return xgo.ReturnVals
				}
				if cond6(x) {
					ret1, ret2, ... = v1, v2, ...
					return xgo.Return
				}
				return 0
			},
		) {
		case xgo.Break:
			// no-op — falls through to the code after the loop
		case xgo.BreakLabel + 0:
			break outer
		case xgo.Continue:
			goto _xgo_continue_1
		case xgo.ContinueLabel - 0:
			continue outer
		case xgo.Return:
			return
		case xgo.ReturnVals:
			_xgo_ret := xgo.RetVal().(struct{v1 T1; v2 T2; ...})
			return _xgo_ret.v1, _xgo_ret.v2, ...
		}
	}
	return ...
}
```

Every `break`/`continue`/`return` in `foo`'s `repeatUntil` block has been rewritten per the table above, and the call to `RepeatUntil` is wrapped in the `switch`/`goto _xgo_continue_1` dispatch shown here. Note in particular:

- `cond2`'s `break outer` becomes `return xgo.BreakLabel + 0` inside the closure — since `outer` is the first (and only) label this block breaks to, it is assigned index `0` — and the matching `case xgo.BreakLabel + 0:` executes the real `break outer` statement back in `foo`'s own scope, which is the only place that label is actually visible.
- `cond4`'s `continue outer` becomes `return xgo.ContinueLabel - 0` — `outer` is likewise the first (and only) label this block continues to, so it gets index `0` in the separate `ContinueLabel` numbering — and `case xgo.ContinueLabel - 0:` executes the real `continue outer` statement in `foo`'s scope.
- `cond6` assigns `v1, v2, ...` directly into `foo`'s named results `ret1, ret2, ...` from inside the closure (an ordinary captured-variable assignment, not part of the rewriting), and only the trailing bare `return` is rewritten, to `return xgo.Return`. The call site's `case xgo.Return:` then does a bare `return`, which returns whatever `ret1, ret2, ...` were just set to.
- `cond5`'s `return v1, v2, ...` still goes through the `SetRetVal`/`RetVal` boxing round trip, since it supplies an explicit expression list rather than reusing `foo`'s named results.

Everything outside the `repeatUntil` block — the `x := 0` initialization, the enclosing `outer:` loop, and the trailing `return ...` — is untouched by this rewriting and compiles exactly as written. The label `_xgo_continue_1` (rather than a fixed name) ensures that multiple control-flow-enabled Auto Lambda blocks within the same function, including nested ones, each get a distinct, compiler-generated continue label (`_xgo_continue_2`, `_xgo_continue_3`, ...) with no risk of collision; the same numbering-from-a-fresh-block principle applies to `BreakLabel + N` indices, as noted above.

`RepeatUntil` itself only needs to know about `xgo.Break`, `xgo.BreakLabel`-based codes, `xgo.Continue`, `xgo.ContinueLabel`-based codes, `xgo.Return`, and `xgo.ReturnVals` as opaque nonzero `int` sentinels — it never needs to know the tuple shape being threaded through `SetRetVal`/`RetVal`, and it never needs to distinguish one nonzero status from another:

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

Note the asymmetry between `Break`/`BreakLabel`/`Continue`/`ContinueLabel` and `Return`/`ReturnVals`:

- `Break`, every `BreakLabel + N`, `Continue`, and every `ContinueLabel - N` are, from `RepeatUntil`'s point of view, indistinguishable — it only ever checks `ret != 0` and immediately returns that value up, without inspecting which status it is. All of the differentiated behavior (no-op, break or continue a specific outer label, or `goto` back to retry) lives entirely in the generated call-site `switch`.
- `Return` and `ReturnVals` are likewise not interpreted by `RepeatUntil` — from its point of view they are just more non-zero statuses that stop the loop and get passed straight back up. All the "actually return from `foo`" behavior — whether by bare `return` (for `Return`) or by unboxing via `xgo.RetVal()` (for `ReturnVals`) — lives entirely in the generated call-site `switch`.

This means command implementers do not need any special-case code to support `break`, `continue`, or `return`: any command whose body function returns a nonzero status to stop iterating automatically gets correct control-flow propagation for free, as long as its signature follows the `func() int` / `int` pairing and the call site is generated using this pattern.

### For Commands Without the `int` Prototype

For a deferred/event-driven command like `onStart` or `onKey`, whose lambda parameter is plain `func()`, the call site is generated exactly as under the base Auto Lambda proposal — a direct call passing an ordinary closure, with no `switch`/`goto` wrapper, and no rewriting of `break`/`continue`/`return` inside the block:

```go
onStart(func() {
	x := 1
	step 1
})
```

A `break`, `continue`, or bare `return` written at the top level of this block is a compile-time error, with a diagnostic pointing out that the command's lambda parameter is `func()`, not `func() int`, and therefore its block is not guaranteed to run while the enclosing function is still on the stack — the same error a user would get writing the equivalent explicit `onStart => { break }`.

### AST-Level Representation

`LambdaExpr` keeps the `AutoLambda` boolean introduced by the base proposal (recording spelling only). No new field is required at parse time, since control-flow eligibility is not a syntactic property — it is derived once during type checking, when the compiler resolves the command's function signature and sees whether the lambda parameter is `func()` or `func() int`. Implementations may still choose to cache the result as an internal flag for the statement-rewriting and call-site-generation passes; this is an implementation detail, not part of the AST's syntactic contract, and is not observable by tools that only care about spelling (formatters, etc. can continue to key off `AutoLambda` alone).

## Worked Example

Given the implementation:

```go
func RepeatUntil(__xgo_autoclosure_cond func() bool, body func() int) int { ... }
```

`foo` from the Call-Site Dispatch section compiles to the Go shown there, **because** `RepeatUntil`'s `body` parameter is `func() int` and `RepeatUntil` itself returns `int`. The compiler determined this purely by looking at `RepeatUntil`'s signature.

Contrast this with a deferred command whose lambda has no result, e.g. `onStart(cmd func())`:

```go
onStart {
	step 1
	break     // compile error: onStart's block does not support break/continue/return,
	          // because onStart's lambda parameter is "func()", not "func() int" —
	          // its block may run after foo has already returned.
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

### A Non-Loop Control-Flow-Enabled Command: `when`

`when` demonstrates that control-flow-enabled does not mean loop-shaped. Its implementation runs `body` at most once per call:

```go
func When(__xgo_autoclosure_cond func() bool, body func() int) int {
	if !__xgo_autoclosure_cond() {
		return 0
	}
	return body()
}
```

Given:

```go
when x == 11 {
	echo "x = 11"
	if verbose {
		break          // bail out of the rest of this when-block early
	}
	echo "done"
}
```

this compiles the same way any other `func() int` block does:

```go
switch When(
	func() bool { return x == 11 },
	func() int {
		echo("x = 11")
		if verbose {
			return xgo.Break
		}
		echo("done")
		return 0
	},
) {
case xgo.Break:
	// no-op — falls through to the code after the when statement
}
```

Because `When`'s block runs at most once, `break` simply means "skip the rest of this block," which is the only sensible reading available — there is no next iteration to skip to, so `continue` and `break` end up observably identical for `when`. The compiler does not special-case this: it still emits distinct `xgo.Break` / `xgo.Continue` statuses and a generic dispatch, exactly as for a genuine loop. See the Open Question below on `continue`'s retry semantics for non-looping commands.

## Compatibility

- Commands whose lambda parameter is plain `func()` are entirely unaffected by this proposal; their Auto Lambda blocks remain ordinary closures, exactly as under the base Auto Lambda proposal.
- Explicit `=> { ... }` call sites are entirely unaffected, for every command, regardless of its signature.
- Any Auto-Lambda-eligible command automatically becomes control-flow-enabled the moment its Go implementation's lambda parameter is (or is changed to) `func() int` with a matching `int` command return type — this falls directly out of the existing signature, with nothing else to declare.
- Changing a command's lambda parameter from `func()` to `func() int` (or vice versa) in a framework's Go implementation is a **behavior-changing**, not purely additive, change for any existing call sites that used a bare `break`/`continue`/`return` and previously failed to compile — those call sites would newly compile with loop-style semantics. Framework authors should treat such a signature change as a semantic version bump, not a patch-level change.
- The specific numeric values of `xgo.Break`, `xgo.BreakLabel`, `xgo.Continue`, `xgo.ContinueLabel`, `xgo.Return`, and `xgo.ReturnVals` are compiler-generated implementation details of the `github.com/qiniu/x/xgo` runtime-support package; they are never written by users and are not part of any source-level compatibility surface.

## Open Questions

- **Nested control-flow-enabled blocks and label numbering.** If a control-flow-enabled command is called inside another control-flow-enabled command's block (e.g. `times` nested inside `repeatUntil`, both with `func() int` prototypes), a bare `break`/`continue` should presumably bind to the *innermost* enclosing block, matching ordinary Go loop-nesting intuition; this proposal assumes that behavior. `BreakLabel + N` and `ContinueLabel - N` indices are scoped per generated call site (each block renumbers from `0` independently for each of the two sequences), so nesting does not by itself cause collisions, but the interaction between an inner block's `break outer`/`continue outer` (targeting a label that encloses the *outer* command's block, not just the inner one) and the outer block's own dispatch `switch` has not been worked through in detail.
- **Panics and `recover` inside a control-flow-enabled block.** The status-code protocol only intercepts `break`/`continue`/`return`; a `panic` inside the block still propagates as an ordinary Go panic through the closure and the command function. Whether command implementations like `RepeatUntil` are expected to `recover` and re-panic in a way that preserves the illusion of "this is inlined code" (e.g. for stack traces) is left for the runtime-support-package design, not the language proposal.
- **Should `return v1, v2, ...` also avoid boxing when `foo` has named results?** The bare-`return` case avoids `SetRetVal`/`RetVal` entirely by assigning directly into `foo`'s named results and using `xgo.Return`. It's an open question whether `return v1, v2, ...` (the expression-list form) should similarly be rewritten as an assignment into named results followed by `xgo.Return`, when `foo`'s results happen to be named — this would avoid the boxing round trip for `ReturnVals` in that case, at the cost of a more complex rewriting rule that depends on whether `foo`'s results are named.
- **Should the `int`-returning convention be widened to a named type?** Requiring the literal type `int` (rather than, say, a defined type like `xgo.Status`) keeps the rule simple to state ("lambda parameter is `func()` or `func() int`, nothing else") but offers no type-level protection against a command author accidentally using `int` for an unrelated purpose. Left open pending experience with real framework code.
- **`continue`'s retry semantics for non-looping control-flow-enabled commands.** The call-site dispatch always places the `_xgo_continue_N:` label immediately before the `switch` that calls the command function, and `case xgo.Continue: goto _xgo_continue_N` re-executes that call from scratch — re-evaluating the command's own condition argument, if any, and invoking the body again. This is exactly the desired behavior for loop-shaped commands (`repeatUntil`, `times`, `forEver`), but for a one-shot command like `when`, it means a user-written `continue` does not merely "skip to the end of the block" the way `break` does — it causes `When`'s condition to be re-checked and, if still true, the block to run *again*, effectively turning `when` into an ad-hoc loop. This may be surprising and is not obviously desirable. Possible resolutions, none yet chosen: (a) leave it as-is and document that `continue` is discouraged inside non-looping commands' blocks; (b) make `continue` a compile-time error for such commands, which would require the compiler or framework author to declare "this command doesn't loop" through some means beyond the `func()`/`func() int` signature alone; (c) give `continue` the same no-op call-site behavior as `break` whenever the compiler can prove the command has no loop (undecidable in general, so likely only viable via an explicit opt-in from the framework author).
