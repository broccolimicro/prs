# PRS repository guide

## Read first

1. [Project README](README.md) for the library’s purpose and an introductory example.
2. [Developer guide](docs/README.md) for the documentation index, dependencies, build instructions and first test.
3. [BUGS](BUGS) for known failures and reproduction steps, then [TODO](TODO) for planned work and open design questions.

## Find the relevant files

Start with the guide for your task. Read the header and matching tests before the source file.

| Topic | Read first | Header and source | Tests |
| --- | --- | --- | --- |
| Circuit model | [Circuit guide](docs/circuit.md) | [production_rule.h](prs/production_rule.h) · [production_rule.cpp](prs/production_rule.cpp) | [production_rule_test.cpp](tests/production_rule_test.cpp) |
| Simulation | [Simulation guide](docs/simulation.md) | [simulator.h](prs/simulator.h) · [simulator.cpp](prs/simulator.cpp) | [simulator_test.cpp](tests/simulator_test.cpp) |
| Event scheduling | [Transition semantics](docs/concepts/transition-semantics.md) | [calendar_queue.h](prs/calendar_queue.h) | [calendar_queue_test.cpp](tests/calendar_queue_test.cpp) |
| Bubble reshuffling | [Polarity](docs/concepts/polarity.md) | [bubble.h](prs/bubble.h) · [bubble.cpp](prs/bubble.cpp) | [bubble_test.cpp](tests/bubble_test.cpp) |
| Netlist conversion | [Synthesis guide](docs/synthesis.md) | [synthesize.h](prs/synthesize.h) · [synthesize.cpp](prs/synthesize.cpp) | [synthesize_test.cpp](tests/synthesize_test.cpp) |

## Other references

- For background, start with [production rules](docs/concepts/production-rules.md) and [the device model](docs/concepts/device-model.md). See [regions](docs/concepts/regions.md) and [state and strength](docs/concepts/state-and-strength.md) as needed.
- For build targets and dependency paths, see the [Makefile](Makefile).
- For shared test setup, see [helpers.h](tests/helpers.h) and [helpers.cpp](tests/helpers.cpp).
- For the original license statement, see [README.md](README.md#license). The license text is in [COPYRIGHT](COPYRIGHT).
