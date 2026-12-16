[Developer guide](../README.md) / Concepts

# State retention and drive strength

The [C-element](production-rules.md) must remember its output while the inputs disagree. Three different parts of PRS deal with that requirement.

| Mechanism | Effect |
| --- | --- |
| Neither guard conducts | The main network supplies no drive. |
| `assume_static` | The simulator can reuse the previous value at zero drive strength. |
| `net::keep` and `add_keepers()` | Mark a retention need and build feedback devices in the network. |

A simulation with `assume_static` can hide a missing keeper. To test the implemented feedback, turn the assumption off, initialize the output in each direction and enter the hold condition. Check both the retained value and whether the next strong transition overrides it.

## Resolve competing paths

[simulator::model](../../prs/simulator.cpp) compares discrete strengths. A normal pull-down can override a weak pull-up. Two equally strong opposing paths can produce `-1` (X). The simulator uses logic levels and strength comparisons, so it cannot tell you the analog voltage or current during contention.

| Drive | Strength passed to `set()` | Stored `sim.strength.get(n)` |
| --- | --- | --- |
| Power | 3 | -1 |
| Normal | 2 | 0 |
| Weak | 1 | 1 |
| Undriven | 0 | 2 |

The storage conversion is `2 - strength`. Read the strength alongside `encoding.get(n)`. With `assume_static` off, evaluation can produce X for a floating node as well as for conflicting drivers. A zero strength distinguishes the floating case.

When a device receives the opposite of its intended drive value, the model limits that contribution to weak strength. `assume_nobackflow` suppresses it entirely. The current propagation and evaluation loops leave reverse traversal through `rsourceOf` disabled. Account for this when modeling bidirectional paths.

## Assumptions and checks

The two `assume_*` flags change the simulated behavior. The `require_*` flags enable diagnostics in [simulator::set](../../prs/simulator.cpp). All six default to false.

| Requirement | What triggers the check |
| --- | --- |
| `require_driven` | Zero strength on a net for which `isNode()` is false |
| `require_stable` | An unstable update with positive strength |
| `require_noninterfering` | A stable update carrying X with positive strength |
| `require_adiabatic` | A gate transition enables a device whose source and drain differ, subject to the backflow setting |

These checks cover updates reached in a simulation run. Exercise different [transition orderings](transition-semantics.md) when checking timing-sensitive behavior.
