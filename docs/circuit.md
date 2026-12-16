[Developer guide](README.md) / Circuit model

# Working with the circuit model

[production_rule_set](../prs/production_rule.h) owns two vectors. A device in `devs` refers to its source, gate and drain by index into `nets`. Each net stores device indices so callers can traverse the same connections in reverse.

## Build an inverter without a parser

```cpp
#include <prs/production_rule.h>

prs::production_rule_set inverter() {
    prs::production_rule_set circuit;
    int vdd = circuit.create(prs::net(std::string("Vdd")));
    int gnd = circuit.create(prs::net(std::string("GND")));
    circuit.set_power(vdd, gnd);

    int in = circuit.create(prs::net(std::string("in")));
    int out = circuit.create(prs::net(std::string("out")));
    circuit.nets[in].isIO = circuit.nets[out].isIO = true;

    // Arguments are source, gate, drain, threshold, driver, attributes.
    circuit.add_mos(gnd, in, out, 1, 0, prs::attributes());
    circuit.add_mos(vdd, in, out, 0, 1, prs::attributes());
    return circuit;
}
```

Use an explicit `std::string` for net names. With a single string literal, C++ selects `net(bool keep)` and creates an unnamed net. Check for a negative lookup result before passing an index to the simulator.

The threshold is the gate value that enables the device. The driver is the intended output value. The first device conducts when `in = 1` and pulls `out` low. The second conducts when `in = 0` and pulls it high. Keeping these fields separate lets PRS describe polarities that still need [bubble reshuffling](synthesis.md).

Watch the argument order. `set_power(vdd, gnd)` stores the pair as `{gnd, vdd}` so the intended drive value indexes the correct rail.

## Traverse and edit connections

| To find… | Read |
| --- | --- |
| Devices enabled when net `n` is high | `nets[n].gateOf[1]` |
| Pull-down devices driving `n` | `nets[n].drainOf[0]` |
| Devices sourcing a high value from `n` | `nets[n].sourceOf[1]` |
| Reverse paths through pass devices | `nets[n].rsourceOf` |
| Connected nets in other regions | `nets[n].remote` |

Use `add_mos()`, `move_gate()` and `move_source_drain()` for structural changes. Assigning a device terminal directly leaves the net's reverse lists stale. Avoid retaining references into either vector across operations that grow it.

`connect()` joins nets. `connect_remote()` preserves distinct net identities across regions. A device in a net's adjacency list may therefore have a terminal in another region. Compare the terminal index with the local net index when tracing a delayed connection.

The mutable `netIndex()` can create a regional alias. For example, if `ack` already exists, looking up `ack'1` can create and connect region 1 even with `define=false`. Use the const overload for read-only lookup.

## Translate between guards and devices

A Boolean cube represents a conjunction of literals. A cover represents a disjunction of cubes. For the guard `a & (b | c)`, the paths through `a & b` and `a & c` can share the device controlled by `a`.

- `add(cube, drain, driver, ...)` builds a series chain starting at the drain and returns its open end.
- `add_hfactor()` factors common literals across a cover.
- `add(source, guard, var, val, ...)` connects the resulting network to its source.
- `guard_of(out, 0)` recovers the pull-down condition. Use driver `1` for the pull-up condition.

See [the implementation](../prs/production_rule.cpp) and [guard extraction tests](../tests/production_rule_test.cpp) when changing how paths are constructed or recovered.

## Related concepts

[Production rules](concepts/production-rules.md), [device model](concepts/device-model.md) and [regional nets](concepts/regions.md)
