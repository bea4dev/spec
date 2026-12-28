---
title: Inferred sets of a result stay open
authors: [bea4dev]
status: draft
issue:
touches: [type.inference, lsp.code-action]
requires: []
related: []
---

# Inferred sets of a result stay open

## Summary

When the type of a fn is inferred, a set in it that nothing limits from above gets a set type parameter for the rest. `ticking` below gets the type `∀ R. fn() -> Box[{ Tick, R }]`, and not `fn() -> Box[Tick]`. So a value with effects of its own can be put next to one with others, without a written type.

```emel
type Box[R](run: fn() -> () fails {} uses { R })

fn wrap[R](f: fn() -> () fails {} uses { R }) -> Box[R] {
  Box(run: f)
}

fn ticking() {
  wrap(|| {
    t <- Tick
    t.tick()
  })
}

fn both[R](b: Box[{ Tock, R }]) -> () uses { Tock, R } {
  (b.run)()
}

fn twice() {
  both(ticking()) # today E4301: expected `uses { Tick }`, found `uses { Tick, Tock }`
}
```

## Motivation

- A function that uses fewer effects can be passed where one that uses more is expected, since the R of a function type is compared by inclusion. A set type argument of a named type is not: `Box[Tick]` and `Box[{ Tick, Tock }]` are different types. A fn that returns a `Box` therefore decides, when it is defined, with what it can be combined.
- `[type.inference]` fixes such a set to the smallest one that satisfies the constraints. That is the least useful of the types that the body allows: every larger set satisfies them too.
- The way around it is to write the type, `fn ticking[R]() -> Box[{ Tick, R }]`. In a library whose values carry their effects, the parts of a screen for example, that is every fn, and the written set has to follow each change of the body.
- The rule for a set without any bound is already to quantify it (`fn caller() { |g| g() }`).

## Proposal

### Syntax

None.

### Typing rules

In `[type.inference]`, the rule for what is quantified becomes:

- When generalizing, a set variable in the inferred type of a definition is quantified as a set type parameter if it has no upper bound. If it has lower bounds, the set is those together with the parameter (`Box[{ Tick, R }]`).
- A set variable has an upper bound when it is contained in a set without set variables, directly or through other set variables. Such a variable is fixed to the smallest set that satisfies the constraints, as today.
- Sets of capabilities (`[type.rules]`) are not quantified by this rule. They record which capabilities a value holds, and a larger one would only keep a value from leaving a with.

It holds for sets of errors and of effects.

```emel
fn failing() {
  Failing(run: || fail NotFound) # ∀ E. fn() -> Failing[NotFound | E]
}

fn exact() {
  b = ticking()
  only_tick(b) # b is passed as a `Box[Tick]`, so its set has an upper bound
  b            # fn() -> Box[Tick]
}
```

Every type that is an instance of the new type satisfies the constraints of the body: they are inclusions, and the variable is only on the larger side of them. The type of today is the instance in which the parameter is empty.

- What is written does not change. A return type, `fails` or `uses` that is written is what the fn has.
- A local fn, an anonymous function and a binding are not generalized (`[fn.block]`). A set in their types stays a variable of the enclosing fn, as today.
- The R of a fn itself is a set of what the body uses, and not affected: `twice` has `uses { Tick, Tock }`.

### What is shown

Hover, `emela doc` and the messages show the type as it is, by the rules of `[type.inference]`: `∀ R. fn() -> Box[{ Tick, R }]`. A name that a written type parameter of the fn has is skipped, so the parameter is `R1` where the fn has an `R` of its own.

### Writing the annotation

`refactor.rewrite` and the quick fix of W3003 (`[lsp.code-action]`) write the inferred return type. When it, or the fails that is added with it, has generalized set type parameters, these are declared too, after the type parameters that are written, under the names that are shown:

```emel
pub fn ticking() { ... }
pub fn ticking[R]() -> Box[{ Tick, R }] { ... }

pub fn beside[R](b: Box[R]) { ... }
pub fn beside[R, R1](b: Box[R]) -> (Box[R], Box[{ Tick, R1 }]) { ... }
```

### Meaning

None. Sets are not there at run time.

## Diagnostics

None.

## Compatibility

A program that compiles keeps compiling, since the type of today is an instance. What changes is what is shown: hover, `emela doc` and the messages show the additional parameter (`fn ticking[R]() -> Box[{ Tick, R }]`) for a pub fn without a written return type.

What the quick fix of W3003 and `refactor.rewrite` write for such a fn has a type parameter list as well. The type stays the same: the written type is the one that was inferred.

The inferred type of a pub fn is part of its API. Narrowing it later by writing the return type breaks callers that use the open set.

## Implementation

- `emela-types` (`body/errors.rs`): find the variables that have an upper bound by following inclusions, and put the variable itself into the solution of the others. About 50 lines.
- `emela-driver` (`ide/actions.rs`, `insert_annotations`): declare the set type parameters that the inserted clauses have.
- The inference is implemented in `calyx-reloaded` of bea4dev/emela. The declaration of the parameters by the code actions is not.

## Alternatives

- **Compare set type arguments by inclusion.** It would need the variance of each parameter of a declaration: a set that a type takes in a parameter of a function may only shrink. It covers more, also bindings inside a fn, and is a larger change of the type system.
- **Write the types.** Above.
- **Leave the parameter out of what is shown**, since it says only that the fn can be combined with others. The type that is shown would then not be the type of the fn, and writing it down would change it.
- **Quantify only when a type is written with `_` for the rest.** The fn that needs it is usually found when it is used, elsewhere.

## Prior art

Row-polymorphic effect systems (Koka) infer an open effect for a function, and close it when it is shown.

## Open questions

## Decision
