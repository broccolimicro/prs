[Developer guide](../README.md) / Concepts

# Enabled, pending and fired transitions

Consider `a & b -> x+` with `x` initially low. Both inputs rise, enabling a delayed pull-up. Before it fires, `a` falls. The guard no longer holds. The simulator must evaluate what happened to the drive during the delay.

## Three places to look

| Question | Inspect |
| --- | --- |
| What can a local device observe now? | `sim.encoding.get(x)` |
| What value should regional observations converge toward? | `sim.global.get(x)` |
| Is a change waiting to fire? | `sim.nets[x]` for an existing slot, or the `enabled` queue |

Scheduling alone does not write a future value to `global`. A queued transition can exist while both assignments agree. Conversely, [remote updates](regions.md) can leave the assignments different without a pending event. `wait()` schedules changes for mismatches. The caller still needs to fire them.

## How pending changes interact

An [enabled_transition](../../prs/simulator.h) carries the destination, value, strength, stability, firing time, guard and assumptions. The guard records the enabling condition. Assumptions capture additional conditions used to evaluate the device.

[simulator::schedule](../../prs/simulator.cpp) keeps at most one pending event per net.

1. With no pending event, it samples a delay and inserts a new event.
2. If the old event has zero strength, already requests the current value, or has assumptions incompatible with the global state, the scheduler can replace its contents in place.
3. Otherwise it combines guards and assumptions. A conflicting requested value can mark the event unstable and change its value to X.

The in-place updates keep the original firing time. When debugging the example above, inspect the event before and after the input falls. A second evaluation need not produce a second queue entry.

## Advancing time

The [calendar queue](../../prs/calendar_queue.h) orders events by firing time. `fire()` selects the next event, clears the net's pointer and applies the transition. `fire(net)` explicitly selects a particular pending event. Use the ordinary loop for chronological execution.

`run()` releases reset. For a working event loop and tracing options see [Simulation](../simulation.md). For timing, instability and interference cases see [the simulator tests](../../tests/simulator_test.cpp).
