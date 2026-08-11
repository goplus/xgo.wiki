# XGo Auto Lambda: Control Flow Semantics

## Status

Proposal — extends the [Auto Lambda](./auto-lambda.md) parser-level sugar with a runtime/codegen-level companion feature. Auto Lambda itself is purely syntactic; this proposal is about what happens *inside* an Auto Lambda block once `break`, `continue`, and `return` are used.

## Background

Auto Lambda lets classfile authors opt in to writing:

```go
times 5 {
    turn 90
}
```

instead of:

```go
times 5, => {
    turn 90
}
```

Both forms parse to the same `LambdaExpr` node, differing only in the `AutoLambda` boolean that records which spelling was used. As far as the parser, the type checker, and code generation are concerned, the two forms are supposed to be interchangeable — Auto Lambda is documented as "strictly a parser-level sugar" that "introduces no new runtime semantics."

That statement is true for straight-line code, but it does not hold once `break`, `continue`, or `return` appear inside the block. This is because the block passed to a command like `times`, `forEver`, or `repeatUntil` is not actually inlined — it is compiled as an ordinary Go closure and passed as a function value to the command's implementation. Go's `break`, `continue`, and `return` are lexically scoped to the nearest enclosing closure, so *as a closure*, none of these keywords can do what a user visually expects when they read:

```go
repeatUntil x > 10 {
    x = modify(x)
    if cond1(x) {
        break        // "break out of the repeatUntil"?
    }
    if cond2(x) {
        continue     // "skip to the next repeatUntil iteration"?
    }
    if cond3(x) {
        return v1, v2   // "return from foo, not from the closure"?
    }
}
```

If this block is compiled as a naive closure, `break`/`continue` are simply illegal (there is no enclosing `for`/`switch`/`select` *inside* the closure), and `return v1, v2` would return from the anonymous closure — which discards the values, since the command function (e.g. `RepeatUntil`) does not know what to do with an arbitrary `(T1, T2, ...)` tuple, and control would still fall back to the caller of `RepeatUntil`, not to `foo`'s caller.

Auto Lambda commands that are conceptually **loops or control constructs** (`repeatUntil`, `times`, `forEver`, and similarly-shaped future commands) need `break`, `continue`, and `return` inside their block to behave as if the block were inlined native XGo control flow — not as if it were an ordinary closure body. This proposal defines that behavior and the compilation strategy that implements it.

## Non-Goals

- This proposal does not change the parsing rules defined by Auto Lambda. The `AutoLambda` boolean and the parsing algorithm (bare `{` accepted after the declared argument count) are unchanged.
- This proposal does not give explicit-lambda call sites (`=> { ... }`) any new control-flow behavior. Explicit lambdas keep ordinary Go closure semantics, exactly as today.
- This proposal does not attempt to make *every* Auto Lambda command control-flow-aware. Event-style commands such as `onKey` or `onStart` are not loops; their bodies remain ordinary closures with ordinary closure semantics. Only commands that explicitly opt in (see below) get the new behavior.
- This does not introduce a general "inline block" or macro-expansion mechanism to XGo. The block is still compiled as a real closure; only the interpretation of `break`/`continue`/`return` inside it changes, via the mechanism described below.

## The Core Distinction

| | Explicit Lambda (`=> { ... }`) | Auto Lambda, control-flow-enabled (`{ ... }`) |
|---|---|---|
| Compiles to | Ordinary closure | Closure with a `status int` return value, wrapped by generated dispatch code |
| `break` inside the block | Illegal unless there is a real enclosing `for`/`switch`/`select` inside the closure itself | Exits the logical loop constructed by the command (e.g. stops `repeatUntil`) |
| `continue` inside the block | Same restriction as `break` | Skips to the next logical iteration of the command's loop |
| `return v1, v2, ...` inside the block | Returns from the closure itself, with the closure's own declared result types | Returns from the **enclosing XGo function** (e.g. `foo`), with `foo`'s declared result types |
| Values captured from the enclosing scope | Standard closure capture | Standard closure capture (unchanged) |
| Node produced | `LambdaExpr{AutoLambda: false}` | `LambdaExpr{AutoLambda: true, ControlFlow: true}` |

In short: **explicit lambdas are lambdas; control-flow-enabled Auto Lambdas are loops that happen to be implemented with a lambda.** The syntax sugar in the original Auto Lambda proposal only removed the `=>` token — this proposal is what makes the *semantics* match the visual "this looks like a native loop" expectation that motivated Auto Lambda in the first place.

## Opting In: `gox.mod` Directive Extension

Not every Auto Lambda command should get this treatment — only ones the framework author designs as loop/control constructs. We extend the `autolambda` directive with an optional `flow` marker:

```
autolambda times(1, flow), forEver(0, flow), onKey(1)
autolambda repeatUntil(1, flow)
```

- `times(1, flow)` — Auto Lambda is enabled, taking 1 leading argument, **and** the block gets control-flow rewriting.
- `onKey(1)` — Auto Lambda is enabled, taking 1 leading argument, and the block remains an ordinary closure (no `flow`), since `onKey` is an event handler, not a loop.

The `flow` marker is opt-in and per-command, mirroring how Auto Lambda itself is opt-in and per-command. A command may have Auto Lambda enabled without `flow` (sugar only, as today), or with `flow` (sugar plus control-flow rewriting). `flow` without Auto Lambda syntax sugar is not meaningful and is rejected at `gox.mod` parse time, since the control-flow rewriting described here is defined only for command bodies that are recognized as Auto Lambda blocks.

## Compilation Strategy

### The Status-Code Protocol

A control-flow-enabled command's lambda parameter must have a Go signature ending in `int` as its result type — this `int` is a **status code**, not user-visible data. The XGo compiler recognizes three well-known values, exposed via a runtime support package (`github.com/qiniu/x/xgo`):

```go
package xgo

const (
	Break    = 1
	Continue = 2
	Return   = 3
)
```

A status of `0` means "block finished normally, keep going" (i.e. neither `break`, `continue`, nor `return` fired).

When the compiler lowers a control-flow-enabled Auto Lambda block, every `break`, `continue`, and `return` statement written by the user inside that block (not inside a *nested* real `for`/`switch`/`select`, which keep their normal Go meaning) is rewritten:

| User writes | Compiles to |
|---|---|
| `break` | `return xgo.Break` |
| `continue` | `return xgo.Continue` |
| `return v1, v2, ...` | `xgo.SetRetVal(struct{...}{v1, v2, ...}); return xgo.Return` |
| (falls off the end of the block) | `return 0` |

Because `foo`'s return values may be an arbitrary tuple `(T1, T2, ...)`, they cannot be threaded back through the closure's own `int` result. Instead they are boxed into an anonymous struct and stashed via `xgo.SetRetVal`, to be unpacked immediately after the call returns control to `foo`.

### Call-Site Dispatch

The call to the command function is wrapped in a `switch` on its returned status code, with a `goto`-based continue label:

```go
lzContinue:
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
				xgo.SetRetVal(struct{ v1 T1; v2 T2 }{v1, v2})
				return xgo.Return
			}
			return 0
		},
	) {
	case xgo.Break:
		// no-op — falls through to the code after the loop
	case xgo.Continue:
		goto lzContinue
	case xgo.Return:
		_xgo_ret := xgo.RetVal().(struct{ v1 T1; v2 T2 })
		return _xgo_ret.v1, _xgo_ret.v2
	}
```

`RepeatUntil` itself only needs to know about `xgo.Break`, `xgo.Continue`, and `xgo.Return` as opaque `int` sentinels — it never needs to know the tuple shape being threaded through `SetRetVal`/`RetVal`:

```go
func RepeatUntil(cond func() bool, body func() int) int {
	for !cond() {
		if ret := body(); ret != 0 {
			return ret
		}
	}
	return 0
}
```

Note the asymmetry between `Break`/`Continue` and `Return`:

- `Break`/`Continue` are handled by `RepeatUntil` itself (it stops or keeps looping), and by the generated `switch` at the call site (which does or doesn't `goto lzContinue`).
- `Return` is *not* interpreted by `RepeatUntil` at all — from `RepeatUntil`'s point of view it is just another non-zero status that stops the loop and is passed straight back up. All the "actually return from `foo`" behavior lives entirely in the generated call-site `switch`, via `xgo.RetVal()`.

This means command implementers do not need any special-case code to support `return`; any command whose body function returns a non-zero, non-`Break`/`Continue` status to stop iterating automatically gets correct `return` propagation for free, as long as the call site is generated using this pattern.

### AST-Level Representation

`LambdaExpr` gains a second boolean alongside the one introduced by the base Auto Lambda proposal:

```go
type LambdaExpr struct {
	...
	AutoLambda  bool // true if the source omitted "=>"
	ControlFlow bool // true if this command was declared with "flow" in gox.mod
}
```

`ControlFlow` is only ever `true` when `AutoLambda` is also `true` — explicit `=> { ... }` lambdas never receive control-flow rewriting, regardless of whether the underlying command is declared with `flow`. This is intentional: `flow` changes how `break`/`continue`/`return` are compiled, and that rewriting is tied to the terser, "looks like a native loop" spelling that Auto Lambda enables. Writing `=>` is a visual signal that the user is passing an actual callback, and closures passed explicitly keep ordinary Go semantics — see [Open Questions](#open-questions) for discussion of whether this coupling should be relaxed.

Unlike the base Auto Lambda proposal — where `AutoLambda` was documented as purely cosmetic and no later compiler stage needed to branch on it — `ControlFlow` **is** consumed by a later stage: the statement-rewriting pass that turns user `break`/`continue`/`return` into status-code returns, and the call-site generator that emits the `switch`/`goto` dispatch shown above. This is the one respect in which this proposal is not "purely a parser sugar" like its parent: it has real, distinct code generation for the two spellings when `flow` is involved.

## Worked Example

Given `gox.mod`:

```
autolambda repeatUntil(1, flow)
```

and XGo source:

```go
func foo(...) (T1, T2, ...) {
	x := 0
	repeatUntil x > 10 {
		x = modify(x)
		if cond1(x) {
			break
		}
		if cond2(x) {
			continue
		}
		if cond3(x) {
			return v1, v2, ...
		}
	}
	return ...
}
```

compiles to the Go shown in [Compilation Strategy](#call-site-dispatch) above: a closure whose `break`/`continue`/`return` become status-code returns, dispatched by a generated `switch`/`goto lzContinue`/`return` block wrapped around the call to `RepeatUntil`.

Contrast this with the same body written using the explicit form:

```go
repeatUntil x > 10, => {
	x = modify(x)
	if cond1(x) {
		break     // compile error: break is not in a loop
	}
	...
}
```

Here `break` is simply illegal, because the block is an ordinary closure with no enclosing loop of its own — exactly as it would be for any other Go/XGo closure. This is the intended, unchanged behavior for explicit lambdas, and is why the two forms are *not* interchangeable once control-flow statements are involved, despite both compiling to a `LambdaExpr`.

## Compatibility

- Auto Lambda commands declared *without* `flow` are entirely unaffected by this proposal; their blocks remain ordinary closures, exactly as under the base Auto Lambda proposal.
- Explicit `=> { ... }` call sites are entirely unaffected, for every command, whether or not `flow` is declared.
- Declaring `flow` for a command is a decision made by the classfile/framework author in `gox.mod`, not by individual call sites — so within one classfile, all Auto Lambda call sites to a `flow`-enabled command get the new semantics uniformly.
- Adding `flow` to a command that a framework has already shipped without it is a **behavior-changing**, not purely additive, change: any existing Auto Lambda call site for that command containing a bare `break`, `continue`, or `return` that previously failed to compile (as an illegal closure-level statement) would newly compile and behave as a loop-level control-flow statement. Framework authors should treat adding `flow` to an already-published command as a semantic version bump, not a patch-level change.

## Open Questions

- **Should `flow` be available to explicit `=> { ... }` call sites too?** The current proposal ties control-flow rewriting exclusively to the terser Auto Lambda spelling, on the theory that `=>` is a visual cue for "this is a real callback." An alternative design would make `flow` apply to *both* spellings for a given command, so `repeatUntil x > 10, => { break }` also works. This would break the "different spelling, same meaning" symmetry that explicit vs. Auto Lambda otherwise has for non-`flow` commands, and is left open pending real-world usage feedback.
- **Nested control-flow-enabled blocks.** If a `flow`-enabled command is called inside another `flow`-enabled command's block (e.g. `times` nested inside `repeatUntil`), a bare `break`/`continue` should presumably bind to the *innermost* enclosing block, matching ordinary Go loop-nesting intuition. This proposal assumes that behavior but does not yet specify the exact scoping/shadowing rules or whether labeled `break`/`continue` (`break Outer`) should be supported to target an outer block explicitly.
- **Panics and `recover` inside a `flow` block.** The status-code protocol only intercepts `break`/`continue`/`return`; a `panic` inside the block still propagates as an ordinary Go panic through the closure and the command function. Whether command implementations like `RepeatUntil` are expected to `recover` and re-panic in a way that preserves the illusion of "this is inlined code" (e.g. for stack traces) is left for the runtime-support-package design, not the language proposal.
- **Interaction with named results.** The `SetRetVal`/`RetVal` boxing shown here assumes `foo`'s results are unpacked positionally at the call site. If `foo` uses named result parameters, it's an open question whether the generated code should assign into the named results directly (`v1 = _xgo_ret.v1; v2 = _xgo_ret.v2; return`) rather than a bare `return _xgo_ret.v1, _xgo_ret.v2`, to preserve any `defer`-observable named-result semantics.