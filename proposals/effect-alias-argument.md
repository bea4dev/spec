---
title: An effect alias as an argument
authors: [bea4dev]
status: draft
issue: emela-lang/spec#19
touches: [effect.use, effect.escape, type.rules, diag.list]
requires: []
related: [effect-alias, capability-identity, named-item-not-by-name]
---

# An effect alias as an argument

## Summary

- An effect alias can be written as an argument of a call: `drain(q)` after `q <- Queue[Int]`. For that call, it is a capability of the handler that provides the effect by name.
- The capability has an identity of its own, which ends when the call returns. What the call returns cannot hold it (E4405), so it does not outlive the handler.
- It is an alternative to `bind-by-name-provider` (spec#37), which solves the same problem with an item of a with, `with q = Queue[Int] { drain(q) }`. One of the two is enough; "Alternatives" compares them.

```emel
fn drain(q: use Queue[Int]) -> Int {
  q.try_take() match {
    Some(n) -> n + drain(q)
    None    -> 0
  }
}

fn rest() -> Int uses { Queue[Int] } {
  q <- Queue[Int]
  _ = q.try_offer(1)
  drain(q)
}
```

## Motivation

A function that receives an effect by name cannot pass the handler to a capability parameter once `use E` written as an expression is a compile error (0.30, `[effect.use]`). `drain(q)` above is E4404, and a named item of a handler (`with q = Queue(capacity: 8)`), which the help of E4404 names, opens a new one. spec#37 describes the problem and its cases in full.

What this proposal adds to that motivation is where the problem is met. The alias is already there, because the function also calls operations through it, and the name that the program writes first is the alias: `drain(q)`. The only reason that it does not work is that q is not a value.

## Proposal

### Syntax

None. An argument that is the name of an effect alias, by position (`f(x)`), with a label (`f(log: x)`) or with the label alone (`f(log:)`), is accepted.

### Meaning

- In a call `f(..., x, ...)` where x is an effect alias of E, the argument x is the capability of the handler that provides E by name where the call is evaluated: the handler that `x.op(...)` written there reaches (`[effect.use]`).
- The capability has an identity that belongs to this call. It is not the name E, nor the identity that a named item gave the same handler. Aliases of the same effect in one call have one identity, so `copy(q, q)` passes one capability twice.
- The call makes no handler, and runs no init and no release.
- The capability keeps referring to that handler while the call runs, also if f provides E again by name.
- Inside an anonymous function or a local fn, the withs outside the function do not provide E to the argument, as they do not provide it to `x.op(...)`. E is in the R of the function, and what calls the function provides it.
- An alias is still not a value. Everywhere but the receiver of an operation and an argument of a call, it stays E4404: the right side of a binding (`y = x`), an element of a list or a tuple, a result, the left side of `|>`, an argument of an item of a with or of a layer, and an argument of a handler member that is opened. An item outlives the evaluation of its arguments, so there is no call for the identity to end with.

### Typing rules

- The type of the argument is `use E`, and its set is the identity of the call. The call adds E to R, not the identity.
- If the type of the result of the call, or its error type, contains the identity, it is a compile error (E4405). So is a type fixed outside the call that would contain it, as for a capability made by a with (`[effect.escape]`).
- So a constructor never takes one: `Box(log: x)` holds its argument in its result.

```emel
fn hold(log: use Logger) { || log.info("late") }

fn make() uses { Logger } {
  log <- Logger
  hold(log) # E4405: the result holds the capability of this call
}
```

- The type of the parameter decides nothing. When the parameter is a type parameter (`f[A](x: A)`), the argument has the type `use E` as well.

## Diagnostics

- [ ] E4404: not given for an argument of a call of a function. The message becomes `` `log` is an effect alias, not a value: only `log.op(...)`, `log.op` and an argument `f(log)` can be written``.
- [ ] E4405: also when the result or the error type of a call contains the capability of an effect alias that is an argument of it. The message is ``capability `log` leaves the call that it was passed to``, with the argument as the label and the note ``= note: an effect alias passed as an argument is a capability for that call only``.
- [ ] W4401: for `f(use E)`, the help is ``= help: write `x <- Logger` before the call, and pass `x` ``.

## Compatibility

Adds a form. A program that compiles now keeps its meaning, since the argument was E4404.

`f(use E)` whose result holds the capability compiles today with W4401, and its rewrite `f(x)` is E4405. Such a program can reach a handler after its release, which is why `use E` written as an expression is removed (`capability-identity`).

## Implementation

- `emela-resolve`: accept the name of an alias as an argument, and record the call.
- `emela-types`: make an identity for the call, give it to the argument, add E to R, and check the result and the error type of the call. The check is that of a with.
- Lowering: the argument is the evidence of the handler that provides E by name, as for `use E`.

A prototype (`calyx-reloaded` of bea4dev/emela) has the first and the last. It does not have the identity: it gives the argument the type that `use E` written as an expression has. `make` above then compiles without a diagnostic, and the closure calls the handler after its release where another handler provides Logger. The identity is needed, and is not implemented yet.

## Alternatives

### `with x = E` (spec#37)

Both give the handler an identity that ends at a known place. They differ in where it ends, and in what is written.

| | An alias as an argument | `with x = E { ... }` (spec#37) |
|---|---|---|
| What is written | `drain(q)` | `with q = Queue[Int] { drain(q) }` |
| The capability ends | when the call returns | at the end of the with |
| Passing it to several calls | Each call takes the handler that provides E at that moment | All of them get the same one |
| Storing it in a value, or giving it to an item of a with | No | Yes, inside the with |
| New rules | An alias is a capability in one more place | One more kind of item, which opens nothing |
| What a name is | `x` in `x.op()` is resolved at each call, and `x` in `f(x)` is fixed for the call | An alias is never a capability |

spec#37 rejects this form: "An effect alias is not a value and puts E in R; passing it would give it the meaning of a fixed capability where it is passed and of an alias elsewhere." With an identity that ends with the call, E is in R here too, and the handler is chosen when the call is evaluated, as for `x.op(...)`. What remains of the objection is that f holds one handler while it runs, and `x.op(...)` chooses again each time. That is what a parameter of type `use E` says.

spec#37 covers more: storing the capability in a value, and passing it to an item. This proposal is shorter where a program only passes it. If only one is adopted and those cases matter, it is spec#37.

### Both

`f(x)` can be defined as `with h = E { f(h) }` with a fresh name h, once `with h = E` exists. Then this proposal adds only the short form to spec#37, and no rule of its own.

## Prior art

## Open questions

- Which of this proposal and spec#37 is adopted, or both, in which case this one is rewritten as the short form of the other.

## Decision
