[Developer guide](../README.md) / Concepts

# Production rules and state

A rule has a guard on the left and a signal transition on the right. In `a & b -> x+`, the guard enables a rise on `x` when both inputs are high. A separate rule controls the fall. An enabled rise when `x` is already high leaves the value unchanged.

## A two-input Muller C-element

```text
a & b   -> x+
~a & ~b -> x-
```

| a | b | Enabled action | Expected x |
| --- | --- | --- | --- |
| 0 | 0 | Fall | 0 |
| 0 | 1 | Neither | Previous x |
| 1 | 0 | Neither | Previous x |
| 1 | 1 | Rise | 1 |

Start at `00` and let the output settle low. Walk through `01 → 11 → 01`, allowing each transition to settle. The two visits to `01` must produce different outputs. A combinational truth table indexed only by the inputs cannot capture this history.

The rules specify when to drive `x`. The two middle rows rely on [state retention](state-and-strength.md). An undriven implementation can lose the value in simulation. Test both histories before trusting a C-element implementation.

## Review both guards together

For rise guard `U` and fall guard `D`, inspect two expressions.

- `~U & ~D` identifies states with no active rule. Decide whether these states need retention or are unreachable.
- `U & D` identifies simultaneous requests for opposite values. Check reachability and drive strengths before interpreting an overlap as interference.

These checks describe a single assignment. A guard can also become false while its transition is pending. That is a [timing and stability question](transition-semantics.md).

## How the logic is stored

A `boolean::cube` represents a conjunction of literals. A `boolean::cover` is a disjunction of cubes. The two terms in `(a & b) | (a & c)` each form one cube. [Circuit construction](../circuit.md#translate-between-guards-and-devices) can factor out `a` and share its device between paths.

The simulator reuses cubes for assignments. A variable omitted from a guard imposes no constraint. The same stored code, 2, in a signal assignment denotes an unknown or undriven value. Interpret each cube according to its role.

Next read [the device model](device-model.md).
