---
title: Std.Reactive, states that computations follow
authors: [bea4dev]
status: draft
issue:
touches: [intro.experimental, lib.layers, api.std.reactive (new)]
requires: []
related: [state-handler, rootstock, experimental-features]
---

# Std.Reactive, states that computations follow

## Summary

A module of std, `Std.Reactive`, as the experimental feature `reactive`. A computation that reads a state is run again when the state is written. What a computation reads is not declared; it is noted while the computation runs.

It is what a library that shows something is built on, and knows nothing of a screen. A program that uses such a library sees two effects, `ReadState` and `WriteState`, and a ticket that it needs to write. A computation gets no ticket, so one that writes a state that it follows does not compile.

```emel
import Std.Reactive
import Std.Reactive.{ReadState, Writable}

fn total(count: use ReadState[Int]) -> Int {
  count.get() * 500
}

fn main() {
  Reactive.run(|scope| {
    with count = Writable(scope, 1) {
      (first, reads) = Reactive.compute(scope, || total(count))
      _ = dbg(first) # 500
      Reactive.follow(scope, reads, || total(count), (), |_, now| {
        _ = dbg(now) # 1000
        ()
      })
      Reactive.turn(scope, |ticket| count.update(ticket, |n| n + 1))
      Reactive.settle(scope)
    }
  })
}
```

## Motivation

- A program that keeps something in step with a state, as a screen, has to know what to do again when the state changes. Written by hand, some of it is forgotten, and what a program does because of a change can change the state again, without an end.
- With `State` alone, a library can only run everything again after each write, also when one row of 1,000 changed.
- A library outside of std cannot write this. It needs a value that changes and is kept in a data structure, and a function that is kept with the handlers of the place where it was made. The first is what `Rootstock` keeps from programs. The second is E4405 for a capability and has no form at all for an effect by name.
- With a handler that observes `State`, a computation that writes what it reads is found only when it runs, if at all.

### What it is not

- `observable-state` (spec#96) keeps the latest value of a state for tasks that wait for it. A reader is a task, which decides when it looks. Here a reader is a computation without a task, which is run again, in an order that is defined, and only when something that it read changed. spec#96 says that it does not handle computations that are run again. Neither can be written with the other.
- It has no components, no tree and no elements. Those differ from screen to screen, and are up to the libraries.

## Proposal

### What a program sees

```emel
pub effect ReadState[S] {
  fn get() -> S
}

pub effect WriteState[S] {
  fn set(ticket: EventTicket, value: S) -> ()
  fn update(ticket: EventTicket, f: fn(S) -> S) -> ()
}

pub opaque type EventTicket uses Reactive
```

- `get` returns the value. When a computation calls it, the computation follows the state from then on.
- `set` and `update` need an EventTicket. It is bound to the capability of `Reactive` of the `run` that it came from, and `turn` gives it to a function for as long as that function runs. It cannot be kept (E4405, `[effect.escape]`).
- A computation is a function that receives no ticket and whose R is Immediate. It cannot open a `run` of its own to get one, since `run` needs Async (E4302).

### What a library sees

The library opens `run`, which gives it a `Scope`. A scope holds what is to be done when something changes, and ends with it. The declarations are in `[api.std.reactive]`. In short:

| | |
|---|---|
| `run`, `within`, `inner`, `apart`, `end_with`, `end`, `on_end` | Scopes, and what ends with them |
| `Writable`, `Readable` | The handlers of a state |
| `held`, `get`, `peek`, `put`, `forget` | A value that computations follow and that the library writes without a ticket |
| `compute`, `is_empty`, `follow`, `memo` | Computations |
| `turn`, `settle` | Something happened, and what follows from it |
| `spawn`, `rest`, `fetched` | Tasks that end with a scope |
| `listen`, `happened` | What the host tells by a number |

### Meaning

The rules that a library can rely on:

- Computations are run again in the order in which `follow` was called. When a computation reads only states that were made before it, it runs at most once in a `settle`, however many of its states changed, and it never sees an old value next to a new one.
- A write does not run anything. `settle` does, until nothing is left.
- What a computation follows is what it read the last time that it ran.
- A function that is kept (`follow`, `on_end`, `listen`, `spawn`) runs with the handlers of the place where it was kept, wherever it is run from.
- When a scope ends, what was kept in it is not run any more, and its tasks are interrupted.

### Why in std

It uses `Rootstock`, which only the bundled sources can import. As a separate Pome, it would need a way to import a part of `Rootstock`, with which any Pome could use a handler after its release. The module gives programs only what the types can check, except for one rule, which is checked at run time (Open questions).

### Syntax

None.

### Typing rules

None. The feature is the module: its rules are those of effects, of capability-bound types (`[type.rules]`) and of Immediate.

## Diagnostics

- [ ] E2004: an import of `Std.Reactive` where the feature is not enabled carries the note and the help of an experimental feature (`[intro.experimental]`).

## Compatibility

Adds a module. A program that does not enable the feature does not see it.

## Implementation

- `std/reactive.emel`, about 600 lines of Emela on `Rootstock`. It runs on JS and native. On WASM it compiles and traps at run time (`indirect call type mismatch`), which has to be fixed before it can be merged.
- `Rootstock.Kernel` gets `bound` and `bound_task`, which give a function the handlers of the place where they are called.
- It is implemented in `calyx-reloaded` of bea4dev/emela, and used by `antiwebui-emelx`, a library for native windows. In a table of 1,000 rows, most operations take less than 10 % longer than in the same program written in Rust.

## Alternatives

- **A separate Pome.** Above.
- **Find a state by its type alone** (`m <- State[Model]`). Where a part and the part around it have states of the same type, the inner one is found. An earlier experiment (`experiment-emelx`) did this, and needed a warning for it.
- **Declare what a computation reads.** A program can forget one, and a computation that reads another state each time has no fixed list.
- **Run the computations in the write.** A handler of an event that writes two states would run what follows both of them twice, once with an old value.
- **Let a computation write.** A computation that writes what it follows does not end. With the ticket, the types reject it, and what is written because of a change is computed instead (`memo`).
- **Only the two effects and `run` in std.** The parts for libraries are most of the module, and they are what cannot be written outside.

## Prior art

Signals in SolidJS, Preact and Angular, and Compose's snapshot state, note what a computation reads while it runs. In these, a write in a computation is allowed, or found at run time.

## Open questions

- `turn` cannot keep anything in a scope from outside of it, since what is kept could hold the ticket. This is a defect, and not a compile error. It could be a type error if `Scope` had the R of what it keeps as a parameter (`Scope[R]`).
- The names: `Writable`, `Readable`, `held`, `turn`, `settle`.
- Whether `listen` and `happened`, which are for hosts that name what happened by a number, belong in std.
- Whether an effect named `Reactive` in the module `Std.Reactive` should be visible to programs, which need it only in types.

## Decision
