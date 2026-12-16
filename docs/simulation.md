[Developer guide](README.md) / Simulation

# Trace a signal through the simulator

The [simulator](../prs/simulator.h) borrows a circuit through a const pointer. Keep the circuit alive and its structure unchanged for the lifetime of the simulator. Each instance owns its signal values, drive strengths and pending events.

## Run the inverter

Append this example to the [inverter definition](circuit.md#build-an-inverter-without-a-parser).

```cpp
#include <prs/simulator.h>
#include <cassert>

int main() {
    auto circuit = inverter();
    const int in = circuit.netIndex("in");
    const int out = circuit.netIndex("out");
    prs::simulator sim(&circuit);
    sim.reset();

    for (int value : {1, 0}) {
        sim.set(in, value, 1);
        int budget = 100;
        while (!sim.enabled.empty() && budget-- > 0) {
            sim.fire();
        }
        assert(sim.enabled.empty());
        assert(sim.encoding.get(out) == 1 - value);
    }
}
```

The event limit protects the example from hanging if a change introduces oscillation. For a circuit intended to oscillate, stop after a chosen number of transitions or a simulation time limit.

For circuits with reset inputs, `run()` deasserts `Reset` and `_Reset`. The caller still drives the event loop. Similarly, `wait()` schedules transitions to reconcile differing values in `encoding` and `global`. It returns before those events fire.

## Follow a transition

1. `set()` applies the input. `propagate()` uses the circuit's connection lists to find affected nets.
2. `evaluate()` considers the drivers on each affected net. `model()` examines a device's gate, source, strength and timing.
3. `schedule()` records a delayed change. It samples a delay, so avoid assuming a fixed firing time in tests.
4. `fire()` pops the next event, clears its per-net pointer and applies the transition. That change can trigger another round of evaluation.

The [calendar queue](../prs/calendar_queue.h) groups events into time buckets. The simulator also keeps one pointer per net in `sim.nets`. A second request for the same net can replace or combine with the pending change. Conflicting values can produce an unstable transition. Use `sim.fire()` to advance the circuit so the queue and those pointers stay in sync.

## Debug an unexpected output

Enable tracing with `prs::simulator sim(&circuit, true);`. Compare `encoding.get(out)` (current value) with `global.get(out)` (target). Values 0 and 1 are logic levels, 2 denotes an undriven or unknown value, and -1 represents instability or interference. Check `strength` separately when a weak keeper competes with another driver.

For a missing transition, inspect the input's `gateOf` and output's `drainOf` lists before stepping through [evaluate and schedule](../prs/simulator.cpp). For ordering or resize failures, isolate the queue with the [calendar queue tests](../tests/calendar_queue_test.cpp).

```sh
./test --gtest_filter='SimulatorTest.*:CalendarQueue.*'
```

## Related concepts

[Transition semantics](concepts/transition-semantics.md) and [drive strength](concepts/state-and-strength.md)
