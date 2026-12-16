[Developer guide](../README.md) / Concepts

# One network for logic and implementation

A gate-level netlist might store a cell and its pins. PRS retains the paths inside the gate. For `a & (b | c) -> x-`, one possible pull-down network is

```text
         x
         |
        [a]
         |
         n
        / \
      [b] [c]
        \ /
        GND
```

The shared device controlled by `a` makes the internal net `n` visible to simulation and gives the sizing pass two series stacks to analyze. Duplicating `a` into separate branches could preserve the Boolean guard while changing the devices and internal nodes. When testing a factoring change, check both the recovered guard and the intended topology.

## Two independent device properties

In [device](../../prs/production_rule.h), `threshold` is the enabling logic level at the gate. `driver` describes the intended drive direction. Both are binary. Neither field specifies a voltage.

| Threshold | Driver | Intended path | Direct CMOS polarity |
| --- | --- | --- | --- |
| 0 | 0 | Active-low pull-down | Needs inversion |
| 0 | 1 | Active-low pull-up | PMOS |
| 1 | 0 | Active-high pull-down | NMOS |
| 1 | 1 | Active-high pull-up | Needs inversion |

This lets the library build a logical network before choosing [signal polarities](polarity.md). During simulation the source supplies the actual value. A value opposite to the intended direction can propagate weakly under the [strength model](state-and-strength.md).

## What an edit must preserve

The network stores each connection twice. Devices point to terminal nets and nets index attached devices by terminal role and polarity. Changing a threshold moves a device between gate lists even if the gate net stays the same. Use the [circuit editing methods](../circuit.md#traverse-and-edit-connections) to maintain both directions.

When an input falls, the simulator visits both gate lists. Active-low paths may turn on and active-high paths may turn off. Traversing only the newly enabled list would miss the loss of drive. See [simulator::propagate](../../prs/simulator.cpp) and [regional connections](regions.md).
