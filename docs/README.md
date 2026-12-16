# PRS developer guide

A production rule describes when a signal should rise or fall. PRS stores those rules as a network of switching devices and electrical nets. The simulator reads that network, circuit transformations edit it, and synthesis converts it to a schematic.

## How PRS models a circuit

The same device network represents Boolean conditions, stores transistor connectivity and supplies the simulator with paths to evaluate. This lets you inspect how a logic transformation affects internal nodes before exporting a schematic.

| Design question | Concept |
| --- | --- |
| How can two rules describe memory without a register? | [Production rules and the Muller C-element](concepts/production-rules.md) |
| Why separate the gate threshold from the intended drive value? | [The device model](concepts/device-model.md) |
| When can one signal have several net IDs? | [Regions and remote nets](concepts/regions.md) |
| What distinguishes a floating node from competing drivers? | [State retention, strength and validation](concepts/state-and-strength.md) |
| What if a guard changes before an event fires? | [Transition semantics](concepts/transition-semantics.md) |
| When can an inversion move across a circuit? | [Signal polarity and CMOS implementation](concepts/polarity.md) |

## Find your starting point

| I want to… | Start here | Example |
| --- | --- | --- |
| Build a circuit or recover its logic | [Circuit model](circuit.md) | [Guard extraction](../tests/production_rule_test.cpp) |
| Trace a signal or debug event ordering | [Simulation](simulation.md) | [Inverter and timing tests](../tests/simulator_test.cpp) |
| Change signal polarity or add keepers | [Circuit transformations](synthesis.md) | [Bubble tests](../tests/bubble_test.cpp) |
| Convert a circuit to a schematic and back | [Netlist conversion](synthesis.md#netlist-conversion) | [Round-trip test](../tests/synthesize_test.cpp) |

## Build and run a first test

Run these commands from the repository root. The [Makefile](../Makefile) selects C++20 and expects sibling checkouts of `sch`, `phy`, `boolean` and `common`.

```sh
make
make tests
./test --gtest_filter=SimulatorTest.SimpleInverterSimulation
./test
```

The first command builds `libprs.a`. Building the test executable also requires the libraries in `TEST_DEPEND`, GoogleTest and the development headers referenced by `TEST_INCLUDE_PATHS`. The Makefile expects GoogleTest under `../../googletest` with compiled libraries in `build/lib`. Override the root with `make tests GTEST=/path/to/googletest`.

### Link and clean

Include headers such as `<prs/production_rule.h>` using the repository root as an include directory. Add the same directory to the library search path and link `-lprs` before the libraries your program uses. For a full example including the parser and interpreter, see `TEST_LIBRARY_PATHS` and `TEST_LIBRARIES` in the [Makefile](../Makefile).

Use `make clean-test` to remove test objects and the executable. `make clean` also removes the library, build tree and coverage outputs.

## Follow an inverter through the library

```text
in  -> out-
~in -> out+
```

1. [The test helper](../tests/helpers.cpp) tokenizes the text with the external PRS parser and imports the syntax into a `prs::production_rule_set`. The helper belongs to the test suite.
2. The [circuit model](circuit.md) represents the first rule as a path to ground enabled by a high input. The second supplies a path to VDD enabled by a low input.
3. The [simulator](simulation.md) follows the devices controlled by `in`. After the pending transitions fire, `out` holds the opposite value.
4. To generate a schematic, pass the circuit and technology data to [build_netlist](synthesis.md#netlist-conversion). Simulation and schematic generation can both consume the same circuit independently.

The library leaves the choice and order of transformations to the caller. Finish structural edits before creating a simulator so its per-net state matches the circuit.

## License

Licensed by Broccoli, LLC under GNU GPL v3.

Written by Ned Bingham.
Copyright © 2020 Broccoli, LLC.

Haystack is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Haystack is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

A copy of the GNU General Public License may be found in [COPYRIGHT](../COPYRIGHT).
Otherwise, see <https://www.gnu.org/licenses/>.
