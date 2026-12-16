[Developer guide](../README.md) / Concepts

# Regions and remote nets

An isochronic fork carries a timing assumption about related branches of a signal. PRS can keep observations of one electrical signal distinct across regions. That distinction matters when a downstream gate sees a change before another branch has settled.

```text
ack       region 0 ── local consumer
  ├─ ack'1 region 1 ── consumer A
  └─ ack'2 region 2 ── consumer B
```

The apostrophe suffix identifies a region. It gives no delay magnitude or ordering between branches.

## Choose the right identity

- Use `connect()` to join nets when you want a single connection.
- Use `connect_remote()` when consumers must retain separate local net IDs. The `remote` list includes the net itself.
- For a device found through an adjacency list, compare the relevant terminal with the net being inspected. The list can include devices connected through another regional instance.

[Mutable name lookup](../circuit.md#traverse-and-edit-connections) can create a regional instance. Use a const circuit reference when inspecting a network that must stay unchanged.

## Trace a change on ack

[simulator::set](../../prs/simulator.cpp) writes the local value to `encoding` and `global`. For each other member it updates `global`, calls `encoding.remote_set()` with the stability flag and copies the strength. It then propagates from each member of the group.

This is one reason the simulator stores both current and target assignments. Inspect both for each regional ID when debugging. A difference can persist even after the ordinary event queue drains. [wait()](transition-semantics.md) can schedule reconciliation.

The [polarity pass](polarity.md) uses `remote[0]` as a representative when constructing dependency arcs. A simulator trace needs the local ID even when that graph groups the branches together.
