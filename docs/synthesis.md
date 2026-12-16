[Developer guide](README.md) / Circuit transformations and synthesis

# Prepare and convert a circuit

Each pass operates on a [production rule set](circuit.md). Copy the circuit before a structural change if you need the original for simulation or comparison.

## Adjust signal polarity

A bubble marks an inversion on a signal dependency. On an isochronic fork, branches have a timing relationship that constrains where an inverter can go. [Bubble reshuffling](../prs/bubble.cpp) changes signal polarities to move inversions away from these dependencies.

```cpp
#include <prs/bubble.h>

prs::production_rule_set reshape(const prs::production_rule_set &original) {
    prs::bubble graph;
    graph.load_prs(original);
    graph.reshuffle();
    graph.complete();

    auto result = original;
    graph.save_prs(&result);
    return result;
}
```

- `load_prs()` builds a graph whose arcs refer to devices in the original circuit. Preserve that indexing until `save_prs()`.
- `reshuffle()` walks the graph and records cycles. Inspect `graph.cycles` for negative cycles where the second member of the pair is false.
- `complete()` tries additional inversions on signals without isochronic connections. Its return value tells you whether this pass inverted any signals. A false result says nothing about whether all constraints were satisfied.
- `save_prs()` applies global polarity changes and inserts local inverters. Check `result.cmos_implementable()` when the next stage requires CMOS-compatible devices.

The [end-to-end test](../tests/bubble_test.cpp) shows a case with remaining bubbles. When comparing behavior, account for signals whose polarity changed.

## Retain state and size devices

A state-holding node may have intervals when neither pull-up nor pull-down conducts. Inspect the net's `keep` flag and the guards for both directions when deciding where retention is needed. `add_keepers()` adds feedback circuitry. `identify_weak_drivers()` helps locate weak drive paths.

If sizing the resulting network, insert keepers and inverters first so the new devices participate. See `size_with_stack_length()` and `size_devices()` in [production_rule.cpp](../prs/production_rule.cpp).

## Netlist conversion

```cpp
#include <prs/synthesize.h>

prs::production_rule_set round_trip(const phy::Tech &tech,
                                    const prs::production_rule_set &circuit) {
    sch::Subckt schematic = prs::build_netlist(tech, circuit);
    return prs::extract_rules(tech, schematic);
}
```

`build_netlist()` maps nets and devices to an in-memory schematic, using technology data for transistor dimensions. File serialization is a separate step.

`extract_rules()` reconstructs devices and normalizes source/drain orientation. It looks for rail names containing `vdd`, `gnd` or `vss` case-insensitively, skips names containing `weak`, and creates missing rails. Check the resulting power connections when importing a schematic with custom rail names.

The [round-trip test](../tests/synthesize_test.cpp) compares exported rules and explicitly omits the original `require driven, stable, noninterfering` directive from the expected result. Preserve validation settings separately if downstream checks rely on them.

```sh
./test --gtest_filter='BubbleTest.*:SynthesizeTest.*'
```

## Related concepts

[Signal polarity](concepts/polarity.md) and [state retention](concepts/state-and-strength.md)
