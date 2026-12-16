[Developer guide](../README.md) / Concepts

# Signal polarity and CMOS implementation

Consider a logical buffer.

```text
a  -> b+
~a -> b-
```

The pull-up is active high and the pull-down is active low. Both have equal `threshold` and `driver` values. [cmos_implementable()](../../prs/production_rule.cpp) rejects a network containing even one such device.

If an internal signal can represent the complement of `b`, its rules become

```text
a  -> _b-
~a -> _b+
```

Both devices now have conventional CMOS polarity. Every consumer must also account for the complement. For example, `b & c` becomes `~_b & c`. Preserve the original polarity at interfaces where callers expect it.

## Why a graph is useful

A global inversion changes all dependencies incident on a signal. A local inverter changes a particular path and adds a stage of delay. On an isochronic fork that extra stage can affect a timing assumption.

[Bubble reshuffling](../../prs/bubble.cpp) represents a dependency with an arc. A bubble initially marks a match between the enabling input value and the output drive value. Flipping a signal toggles the incident bubbles. Around a closed cycle each flipped signal changes two edges, preserving the parity of the bubble count. An odd cycle cannot lose all its bubbles through signal flips alone.

## Interpret the result

- `load_prs()` can report dividing or gating signals when overlapping dependencies demand contradictory polarities.
- `reshuffle()` records cycles encountered while moving bubbles. Look for negative cycles and inspect any remaining isochronic bubbles.
- `complete()` applies a heuristic to reduce remaining inversions. Its Boolean result reports whether that pass changed a signal.
- After `save_prs()`, check device polarity with `cmos_implementable()`. That predicate checks only the threshold and driver pairs. Verify behavior and timing separately.

See the [transformation example](../synthesis.md#adjust-signal-polarity) and [end-to-end test](../../tests/bubble_test.cpp).
