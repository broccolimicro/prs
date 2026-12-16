# PRS — Production Rule Set Library

PRS is a C++20 library for designing and simulating asynchronous digital circuits. In these circuits, signals can change in response to other signals without waiting for a shared clock.

You can use PRS to describe when signals should change, simulate how those changes propagate, and turn the circuit into a transistor-level schematic.

## What does a production rule look like?

Two rules describe an inverter, a circuit whose output is the opposite of its input.

```text
in  -> out-
~in -> out+
```

- `in -> out-` means a high input drives the output low.
- `~in -> out+` means a low input drives the output high.

The expression on the left is the *guard*. It tells you when the rule applies. On the right, `+` means drive high and `-` means drive low.

Writing the two directions separately lets you describe circuits that remember a value. For example, a [Muller C-element](docs/concepts/production-rules.md) changes its output when its inputs agree and holds the previous value when they disagree.

## What can you do with PRS?

PRS represents a circuit as a network of wires (called *nets*) and switching devices. The same network supports logic analysis, simulation, and schematic generation. In the inverter above, you can trace the first rule to a device that connects the output to ground and the second to one that connects it to the supply.

- **Analyze the logic.** Start with an output and [recover the conditions](docs/circuit.md#translate-between-guards-and-devices) that drive it high or low. This lets you check how a change to the wiring affects the rules.
- **Investigate timing.** The [event-driven simulator](docs/concepts/transition-semantics.md) tracks pending signal changes. You can explore what happens when an input changes again before the output responds.
- **Check state retention.** Inspect [drive strengths](docs/concepts/state-and-strength.md) to distinguish a floating wire from two devices driving opposite values. Add weak feedback, called a *keeper*, to hold a value until a stronger driver takes over.
- **Prepare a transistor schematic.** [Adjust signal polarities](docs/concepts/polarity.md) for CMOS, size devices, and generate a schematic using technology data. You can also extract rules from an existing schematic to examine its behavior.

## Get started

[Build PRS and run the inverter test](docs/README.md#build-and-run-a-first-test). The build expects several related libraries in sibling directories. The guide lists the dependencies and explains how to configure GoogleTest.

Then follow the same inverter through the library.

1. [Build the circuit in C++](docs/circuit.md#build-an-inverter-without-a-parser) using nets and switching devices.
2. [Simulate both input values](docs/simulation.md#run-the-inverter) and check the output after each change.
3. [Convert the circuit to a schematic](docs/synthesis.md#netlist-conversion) using technology data.

The [developer guide](docs/README.md) explains the circuit model, timing, and design decisions. The [test suite](tests/) contains more examples, including signal interference and circuit transformations.

## License

Licensed by Broccoli, LLC under GNU GPL v3.

Written by Ned Bingham.
Copyright © 2020 Broccoli, LLC.

Bok is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Bok is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

A copy of the GNU General Public License may be found in COPYRIGHT.
Otherwise, see <https://www.gnu.org/licenses/>.
