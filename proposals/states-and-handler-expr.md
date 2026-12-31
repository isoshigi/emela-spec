---
title: Dynamic states and value-level handler expressions
authors: [isoshigi]
status: draft
issue:
touches: [intro.experimental, grammar.expr, effect.decl, effect.handler, effect.handler-expr (new), effect.state, type.rules, dyn.memory, api.std.state, fmt.block, diag.list]
requires: []
related: [dyn-handler, state-handler, capability-identity, capability-type, task]
---

# Dynamic states and value-level handler expressions

## Summary

This proposal explores an approach to allocating a run-time number of mutable states and constructing release-less handler values within a single `with` scope, without introducing a new capability type form or new keywords. It combines two orthogonal mechanisms under the experimental feature `states-and-handler-expr`: a built-in effect and handler `Std.State.States` (mirroring `Std.Task.Tasks`) for opening states bounded by a `with`, and a value-level `handler: E { ... }` expression for constructing capability values in place, together with a stratified memory model that severs cyclic states when `with States()` ends.

## Motivation

### Run-time numbers of states inside a single `with`

Today, each `State` is opened by its own `with` item (`[effect.state]`), and its capability cannot leave that `with` (`[effect.escape]`). As noted in the discussion around `emela-lang/spec#194` and `emela-lang/spec#99`, this makes several common patterns hard to express directly:

- **Returning a closure or structure that owns a state**: a function cannot open `State` inside itself and return a closure or record holding that capability, because the `with` ends before the return.
- **Dynamic collections of states**: adding new stateful rows, nodes, or array slots to a data structure at run time requires a number of states not known statically.
- **Sharing dynamically opened states with tasks**: `Tasks` decides its effect set outside its `with` (`[task.group]`), so states opened inside the group body cannot be shared with tasks of the group.
- **User-defined stateful abstractions**: patterns such as mutable indexed containers (`ArrayState`), memoization helpers, and dependency-tracking states (`ReactiveState`) need to allocate fresh states and return capability values implementing an effect.

In the current language, a program can already approximate dynamic states by starting a long-lived task per state (`Tasks` + `Queue`), or by keeping an integer-indexed `Map` in one outer `State`. Both carry significant overhead or lose automatic lifetime tracking and `Immediate` execution.

### Exploring an alternative design axis to `emela-lang/spec#194`

`emela-lang/spec#194` addresses the same set of problems by introducing `newable H` and `new x(...)` for opening release-less `dyn handler`s many times in one `with`. This draft explores a different decomposition of the same problem space:

1. Separating **allocation of mutable states** into a built-in effect `States` that uses the existing `with`, `<-`, and `use E` mechanisms.
2. Separating **constructing release-less handler values** into a value-level `handler: E { ... }` expression that uses lexical capture, in parallel with anonymous functions (`|x| ...`) and `provide { ... }`.
3. Addressing **reference cycles among states** directly through the stratified nesting of `with` scopes, so that reference-counting targets can reclaim cycles at scope exit without keeping unreferenced non-cyclic states alive until the end of the `with`.

Both approaches have distinct trade-offs (compared in "Alternatives"). This draft is intended to make the design, specification impact, and open questions concrete for comparison and prototyping.

## Proposal

All rules in this proposal apply only when the experimental feature `states-and-handler-expr` is enabled (`[intro.experimental]`).

### Syntax

No new keywords (reserved or contextual) and no new type forms are added.

```ebnf
primary           = ...
                  | handler_expr

handler_expr      = "handler" ":" effect_ref { "+" effect_ref } "{" { handler_expr_item NL } "}"
handler_expr_item = "fn" lower_name "(" [ pat_param { "," pat_param } ] ")" block
                  | "fn" lower_name "by" expr
```

- In expression position, `handler` immediately followed by `:` starts a `handler_expr`. Top-level `handler` declarations always have a type name after `handler`, so there is no ambiguity with existing syntax.
- Each `effect_ref` after `:` MUST write its type arguments when the effect has type parameters (E4008). Type parameters of the enclosing function MAY appear in those type arguments (`handler: State[S] { ... }`).
- Inside a `handler_expr`, `release`, `init`, fields, and handler member implementations are syntax errors (E1101).

### Meaning

#### 1. Built-in effect and handler `Std.State.States`

`Std.State` adds:

```emel
@intrinsic
pub effect States {
  fn make[S](initial: S) -> use State[S]
}

@intrinsic
pub dyn handler States() -> States
```

- `States` is a built-in effect without type parameters, provided only by the built-in handler `States()` (writing a user handler for `States` is E4003).
- Because `States` has no type parameters, it can be opened either without a name (`with States() { ... }`, accessed via `st <- States` and `uses { States }`) or with a name (`with s = States() { ... }`, passed as `s: use States`). It can also appear in a `layer`.
- `States` has no `suspend` operation and its release does not wait, so `States` is `Immediate` (`[type.effect-bound]`).
- Each call to `make(initial)` allocates a fresh `State[S]` initialized to `initial` whose lifetime is bounded by the `with` that opened `States`.
- States allocated from the same `with States()` share that scope's lifetime and MAY reference one another, including in cycles. Because a state from an inner `with` still cannot enter a state from an outer `with` (E4405), all cycles remain confined to a single `with States()` scope.
- When `with States()` ends (normally, by error, by defect, or by interruption), its release severs any remaining states that can participate in cycles so that cyclic references do not outlive the `with`.

#### 2. Value-level `handler: E { ... }` expressions

- `handler: E1 + ... + En { ... }` evaluates to a capability value of type `use E1 + ... + En` without running any of its operation bodies.
- Each operation of `E1, ..., En` MUST be implemented exactly once (E4001, E4002, E2102), following the parameter-pattern, return-type, `fails`, delegation (`by`), and non-suspending (`E4303`) rules of `[effect.handler]`.
- Only effects that a user handler can implement MAY be listed: host effects, host kinds, `External`, built-in effects, and labels are E4003, and duplicate effects or clashing operation names are E4012.
- An effect that declares a handler member cannot be implemented by a value-level handler expression (E4001), because value-level handler expressions do not implement handler members. Handlers with `release` blocks or handler members continue to be written as `dyn handler` declarations (`[effect.dyn-handler]`).
- Operation bodies lexically capture bindings and capabilities from the enclosing scope. Inside the operation bodies, `self` refers to the constructed handler value (`use E1 + ... + En`).
- A value-level handler expression does not remove the module's `External` (`[effect.external]`).

### Typing rules

#### `States` and `States.make`

- As a built-in exception to E4406 (`[effect.handler]`), `make[S](initial: S) -> use State[S]` of `States` returns a capability type.
- The capability set of the returned `use State[S]` is the capability set of the receiver `States`:
  - For a capability `s: use States`, `s.make(initial)` returns `use State[S]` with the capability set of `s`.
  - For an effect alias `st <- States`, `st.make(initial)` returns `use State[S]` with the named provider `States` (anchored to the enclosing unnamed `with States()`, if any).
- Leaving the `with` that opened `States` through the returned capability, a structure holding it, or a closure capturing it is E4405 under the existing rules of `[effect.escape]`.
- **Result-type capability sets (`[type.rules]`)**: When determining the capability set of a `use State[...]` (or a type whose fields contain `State`) in the result type of a function:
  1. Capabilities of `Std.State.States` in the function's parameter types are included in the union alongside capabilities of `Std.State.State`. This allows `fn new_row(s: use States, name: String) -> Row` to write an explicit return type.
  2. When no parameter has a capability of `State` or `States`, and the function's `uses` clause contains `States`, the capability set is `States` rather than `State` (and is not E4306). This allows `fn new_row(name: String) -> Row uses { States }` to write an explicit return type.

#### Value-level `handler: E { ... }` expressions

- The type of `handler: E1 + ... + En { ... }` is `use E1 + ... + En`, with a capability set `C` defined as the union of:
  - the effects and capabilities used in the operation bodies (excluding effects provided by a `with` inside an operation body, the capability parameters of each operation, and `self`), and
  - the capabilities in the types of local values captured by the operation bodies (following the same capture rule as anonymous functions in `[type.rules]`).
- Evaluating the expression itself has empty `E` and empty `R` (the same as an anonymous function).
- Calling an operation on the resulting capability adds `C` to the caller's `R`, as for any capability value (`[type.rules]`).
- If an operation body captures a capability from an enclosing `with` (either a named item or an effect provided by name), that capability is in `C`, so returning the handler value out of that `with` is E4405 (`[effect.escape]`).

### Examples of use

#### Basic usage with named `States`

```emel
import Std.State.{States}

fn main() {
  with state = States() {
    counter = state.make(0)
    label = state.make("title")
    counter.update(|n| n + 1)
    label.set("#{label.get()}!")
    _ = dbg((counter.get(), label.get()))
  }
}
```

#### Adding stateful rows to a list (unnamed `States`)

```emel
import Std.State.{State, States}

type Row(name: String, count: use State[Int])

fn new_row(name: String) -> Row uses { States } {
  st <- States
  Row(name:, count: st.make(0))
}

fn total(names: List[String]) -> Int uses {} {
  with States() {
    st <- States
    rows = st.make([])
    List.each(names, |name| {
      row = new_row(name)
      rows.set([row, ..rows.get()])
    })
    List.each(rows.get(), |row| row.count.update(|n| n + 1))
    List.fold(rows.get(), 0, |acc, row| acc + row.count.get())
  }
}
```

#### Stateful closures and `Tasks`

```emel
import Std.State.{States}
import Std.Task.{Tasks}

fn counter() uses { States } {
  st <- States
  n = st.make(0)
  || {
    n.update(|x| x + 1)
    n.get()
  }
}

fn main() {
  with States(), tasks = Tasks() {
    st <- States
    next = counter()
    _ = next()
    hits = st.make(0)
    a = tasks.start(|| hits.update(|n| n + 1))
    a.join()
    _ = dbg((next(), hits.get()))
  }
}
```

#### Mutable indexed container via value-level `handler`

```emel
import Std.Array
import Std.Array.{Array}
import Std.State.{States}

effect ArrayState[A] {
  fn size() -> Int
  fn at(index: Int) -> Option[A]
  fn put(index: Int, value: A) -> ()
  fn snapshot() -> Array[A]
}

fn slots[A](items: Array[A]) uses { States } {
  st <- States
  cells = Array.map(items, |x| st.make(x))
  handler: ArrayState[A] {
    fn size() { Array.size(cells) }
    fn at(index) { Array.get(cells, index) |> Option.map(|c| c.get()) }
    fn put(index, value) {
      Array.get(cells, index) match {
        Some(c) -> c.set(value)
        None -> panic("index out of range")
      }
    }
    fn snapshot() { Array.map(cells, |c| c.get()) }
  }
}

fn squares(n: Int) -> Array[Int] uses {} {
  with States() {
    a = slots(Array.repeat(0, n))
    List.each(List.range(0, n), |i| a.put(i, i * i))
    a.snapshot()
  }
}
```

#### Memoization

```emel
import Std.Map
import Std.State.{States}

fn memoize[K: Ord, V](f: fn(K) -> V fails {}) uses { States } {
  st <- States
  table = st.make(Map.empty())
  |key: K| Map.get(table.get(), key) match {
    Some(value) -> value
    None -> {
      value = f(key)
      table.set(Map.insert(table.get(), key, value))
      value
    }
  }
}
```

#### Dependency-tracking state (`ReactiveState`)

```emel
fn reactive_state[S](graph: use Graph, initial: S) uses { States } {
  st <- States
  id = graph.id()
  value = st.make(initial)
  handler: State[S] {
    fn get() {
      graph.read(id)
      value.get()
    }
    fn set(next) {
      value.set(next)
      graph.wrote(id)
    }
    fn update(f) {
      value.update(f)
      graph.wrote(id)
    }
  }
}

fn main() {
  with graph = Tracking(), States() {
    rows = List.map(["a", "b", "c"], |name| Row(name:, count: reactive_state(graph, 1)))
    total = memo(graph, || List.fold(rows, 0, |acc, row| acc + row.count.get()))
    label = memo(graph, || "total: #{total()}")
    _ = dbg((label(), label()))
    List.each(rows, |row| if row.name == "b" { bump(row.count) })
    _ = dbg(label())
  }
}
```

### Cycles and stratified memory reclamation

When states are opened one by one with `with x = State(...)`, the type of `x` is fixed outside its `with`, so a state can only hold capabilities from strictly enclosing `with` scopes ($j < i$ in nesting depth) and no cycle can form.

With `States`, multiple states share one `with States()` scope at depth $i$, so a state at depth $i$ can reach capabilities at depth $j \le i$. Escape checking (`[effect.escape]`, E4405) still forbids storing a capability from an inner scope into a state of an outer scope ($j > i$ remains impossible). As a consequence:

- Every reference cycle among states is **monochromatic with respect to `with` nesting**: all cells in a cycle belong to the same `with States()` scope.
- When `with States()` exits, no live value outside that `with` can hold a reference to any state allocated by it.

```emel
type Node(id: Int, next: use State[Option[Node]])

fn main() {
  with state = States() {
    a = state.make(None)
    a.set(Some(Node(id: 1, next: a)))
  }
}
```

For reference-counting targets (native and WASM), this enables scoped reclamation without delaying reclamation of non-cyclic data:

1. **Static cycle-capability filter**: After monomorphization, only types that transitively contain a capability (`Handler`), a function (`Fn`), or a `Cell` can participate in a reference cycle. Pure data states such as `State[Int]`, `State[String]`, or `State[List[Int]]` require no region tracking at all.
2. **Non-owning intrusive tracking for cycle-capable cells**: Each tracked cell is linked into its `States` region without incrementing the cell's reference count. When a non-cyclic tracked cell becomes unreferenced before `with States()` ends, its reference count reaches zero immediately, its finalizer unlinks it from the region list in O(1), and its memory is freed at once.
3. **Region-end severing**: When `with States()` ends (by normal completion, error, defect, or interruption), any cells still in the region list are unlinked and their stored reference slot is cleared and dropped, breaking all cycles within that scope deterministically.

## Diagnostics

No new diagnostic codes are required. Existing codes apply as follows:

- **E1101**:
  - `handler: E { ... }` when `states-and-handler-expr` is not enabled (with the experimental feature note and help).
  - `release`, `init`, fields, or handler member implementations inside a value-level handler expression.
- **E4003**: Writing a user handler for the built-in effect `States`, or listing a host effect, host kind, `External`, built-in effect, or label in a value-level handler expression.
- **E4001, E4002, E4008, E4012, E4017, E2102, E3001, E3101, E3201, E4303**: Apply to value-level handler expressions as they do to handlers (`[effect.handler]`).
- **E4405**: Leaving the `with` of `States` with a capability returned by `make`, or leaving an enclosing `with` with a value-level handler expression that captured one of its capabilities.
- **E4406**: `make` of the built-in effect `States` is excluded as a built-in exception.

## Compatibility

- The feature is gated behind the experimental feature `states-and-handler-expr` (`[intro.experimental]`), so existing Pomes are unaffected until enabled.
- When enabled, no valid existing program changes meaning: `handler:` in expression position is currently a syntax error, and `Std.State.States` is a new declaration in `Std.State`.
- Existing `with x = State(initial)` and `dyn handler` declarations retain their current syntax and semantics.
- As noted in `emela-lang/spec#194`, two pre-existing compiler defects (`emela-lang/emela#1783` and `emela-lang/emela#1784`) affect programs that store capabilities inside parameterized types or pass `use State[List[Row]]` / `Node` types, and should be fixed before stabilizing either design.

## Implementation

An implementation touches the following crates:

- `emela-core/lib/std/state.emel`: declare `@intrinsic effect States` and `@intrinsic dyn handler States() -> States`.
- `emela-syntax` and `emela-fmt`: parse, validate, and format `handler: E1 + ... + En { ... }` (`HANDLER_EXPR`), reusing the existing `provide` body rules.
- `emela-resolve`: add `HandlerKind::Expr` and `ExprKind::Handler { handler: DefId }` to HIR, reusing lexical scope capture from `HandlerKind::Provide`.
- `emela-types`:
  - exclude `States.make` from E4406 and bind its return `use State[S]` to `C(self)` of the receiver `States`,
  - extend `Scope::caps_row` so `State` in a function result type draws from `States` parameters or `uses { States }`,
  - type-check `ExprKind::Handler` by resolving its effect tags in the enclosing function scope and collecting operation body effects plus captured value capabilities into the expression's capability set.
- `emela-core`:
  - represent `States` as a single non-generic internal operation returning a region handle, and inline-expand `States.make[S]` calls to `RegionCellNew[S]` + `State` handler construction (avoiding generic-operation monomorphization changes),
  - attach `RegionEnd` via the existing managed `with` release mechanism,
  - lower `ExprKind::Handler` via the existing `provide` capture-lifting path.
- `emela-lir`, `emela-codegen-js`, `emela-codegen-c`, `emela-codegen-wasm`:
  - in `emela-lir`, compute `may_cycle(S)` after monomorphization and lower `!may_cycle(S)` `RegionCellNew` directly to `Builtin::CellNew` (zero overhead for pure data),
  - in `emela-codegen-js`, lower region builtins to no-ops and `$cellNew`,
  - in `emela-codegen-c` and `emela-codegen-wasm`, implement intrusive doubly-linked tracked cells (using `EM_KIND_RUNTIME` and its finalizer in C) and `em_region_begin` / `em_region_end`.
- `emela-lsp`: handle `HANDLER_EXPR` and `ExprKind::Handler` in navigation, hover, and completion.

Prototype implementation is planned against `emela-lang/emela` `main` (v0.30.0) to measure pure-data overhead, verify zero leaks on cyclic graphs on native and WASM, and test the use cases above.

## Alternatives

- **`newable H` and `new x(...)` (`emela-lang/spec#194`)**:
  - *Differences in model*: `#194` makes release-less `dyn handler`s themselves instantiable through a dedicated capability form `newable H` and expression `new x(...)`. This allows existing `dyn handler` declarations — including handlers that wrap host objects using non-`pure` `@external` functions and remove `M.External` — to be instantiated dynamically without adding a new handler-expression form.
  - *Trade-offs*: `#194` introduces two contextual keywords, a second capability type form (`newable H`, which does not satisfy `Capability`), and recursive body/layer inspection to decide whether a handler is release-less (E4412), and leaves reference cycles to manual clearing on reference-counting targets. This proposal avoids new keywords, new capability type forms, and body-based eligibility checks, and provides scoped cycle reclamation at the exit of `with States()`; in exchange, it adds a value-level handler expression form and does not directly cover non-`pure` `@external` host wrappers without additional rules (see "Open questions").
- **`States` alone without value-level `handler: E { ... }`**:
  - Dynamically allocating `State` would work, but user-defined stateful handlers such as `ReactiveState` or `ArrayState` could not be constructed and returned from ordinary functions without either `newable` or another handler-value mechanism.
- **Allowing `release` in value-level `handler` expressions or dynamically opening resources with `release`**:
  - Deferred to `emela-lang/spec#11`. Observable cleanup effects raise separate questions about teardown ordering, accumulation in long-lived scopes, and early disposal.
- **Unscoped cycle collection or weak references**:
  - Adding weak references puts cycle management into user-facing types and code. Relying solely on a global cycle collector adds runtime complexity for all allocations. Stratified region-end severing with a static `may_cycle` filter keeps pure data unaffected and guarantees reclamation at `with States()` exit, while leaving room to add scoped cycle collection over the tracked-cell list later if long-lived cyclic scopes require it.

## Prior art

- **Region-indexed mutable state**: Lexically scoped state regions whose mutation effects are discharged when no reference escapes the region appear in Koka (`st<h>`) and Haskell (`ST`). Emela uses `with`-scoped capability identities and escape checking (`[effect.escape]`) rather than explicit region type parameters.
- **Object expressions / anonymous implementations**: Constructing a multi-method implementation value in expression position with lexical capture appears in Kotlin (object expressions), OCaml (first-class modules / immediate objects), and Effekt (block/object capabilities).
- **Stratified region reclamation with reference counting**: Confining reference cycles to lexically nested regions and severing remaining cyclic cells on region exit, combined with static filtering of cycle-free types, avoids tracing pure immutable data while reclaiming scoped cycles deterministically.

## Open questions

- **Non-`pure` `@external` host objects**: Under `[effect.external]`, only top-level `handler` and `dyn handler` declarations remove a module's `External`. A function wrapping a host object (such as a JS `Map`) with non-`pure` `@external` calls and returning a value-level `handler: E { ... }` cannot currently remove `External`. Should such wrappers use `pure fn` declarations, remain top-level `dyn handler`s, or should a future rule allow `External` removal in a controlled way for value-level handler expressions?
- **Handler members inside value-level `handler: E { ... }`**: This draft disallows handler member implementations inside `handler: E { ... }` to keep the initial form minimal. Since `dyn handler` members opened through `with h.M(...)` are released by the caller's `with`, should static or dynamic handler member implementations be permitted in `handler: E { ... }`?
- **Abandoned cycles in a single never-ending `with States()`**: Non-cyclic states (including cycle-capable types) are reclaimed as soon as their reference count reaches zero, and cyclic states are reclaimed when `with States()` ends. For a long-running service that keeps one `with States()` open for its entire lifetime and repeatedly creates and abandons cyclic structures inside it, should the runtime eventually run periodic cycle collection over the tracked-cell list?
- **Result-type capability sets (`emela-lang/spec#185`, `emela-lang/spec#195`)**: As in `emela-lang/spec#194`, writing `fn add(rows: use State[List[Row]], name: String)` that mutates `rows` in place with a newly allocated `Row`, or returning a value-level handler that captures an unrelated capability argument (`graph: use Graph`) with an explicit `-> use State[S]` annotation, interacts with the general rules for capability sets in signatures (`#185`, `#195`). Should the `State`/`States` result-type rule in this draft stay minimal until `#195` is decided?
- **Formal model (`emela-lang/spec#146`)**: `model/` currently checks a store invariant where cells at nesting depth $i$ only reference capabilities from strictly outer scopes ($j < i$). Relaxing this to $j \le i$ for `States` scopes and proving that popping layer $k$ on `with States()` exit leaves no dangling references needs to be verified in Lean.

## Decision
