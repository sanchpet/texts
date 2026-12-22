---
type: evergreen
timed: true
practice: P-003
aliases:
  - Linearizability
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
created: 2026-12-22
draft: true
---

# Linearizability

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

Linearizability is a *consistency model* applied to *replicated systems*. 
that implies that any client performing an operation on the system sees it's "up-to-date" state. 

This model widens *read-after-write* consistency. While read-after-write refers to reads and writes made by same client, linearizability expands this to all clients that communicate with a replicated system.

Linearizability is defined in terms or *real time*[^1]. Linearizability does not rely on *happens-before* relation and on *concurrency*. In fact, this helps resolving the problem of applying consistency for concrurrent (in terms of happens-before relation) operations, breaking them into sequential order by using real time of start and finish of operations[^2]. 

Linearizability says, that if any client finished a write operation, then any other client that starts a read operation later should read back latest value. It also states that if any client finished and operation and read a value, no other client that starts reading later should read an older value (basically, linearizability does not allow operations go backwards in time). For operations that overlap in real time[^3] there is no expected outcome: it is allowed to read both old and new value if a read operation overlaps with write operation.

## Linearizability in replication algorithms

### Plain quorums
Plain quorum does not provide linearizability, which is demonstrated on this example given my Martin Kleppmann in his course on Distributed Systems:
/// diagram 

### ABD quorums
ABD quorums make use of active *read repair* performed by the client. Read operation is required to make get of the value from quorum and write back an latest value-timestamp pair to replicas that reported old values. Only after that get operation is considered finished. 

This fixes plain quorum problem for get operations, because after an actual value was read by any client, the same client ensures that now every quorum member keep this actual value.

To make this work for multiple nodes pefrorming set operations, their timestamps must reflect the real-time ordering of operations. This is ensured by having each $\text{set}$ operation first get latest timestamp from a quorum, and quorum is guaranteed to contain at least one replica that observed completed set opreation. The logical timestamp for the set opreation is an increment of maximum timestamp received from quorum, providing required ordering of timestamps.

To resolve overlapping set operations that can have same timestamps, unique client's id also attached to the request. Then, similarly to the Lamport timestamps, later get opreation can put records with same timestamps in total order by their node IDs. This makes get and set linearizable for any number of nodes.

This algorithm assumes that *blind-write*[^4] is acceptable.

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: It is assumed for this model that there is a hypotetical observer who has universal knowledge of real time for all operations in system. Such an observer does not exist in reality.

[^2]: Read-after-write consistency did not have to deal with concurrency, because in distributed systems events on the same node are already tied by happens-before relation.

[^3]: Operations can take some time to the client, that's why they have start time and finish time, and can overlap.

[^4]: *Blind-write* is a write that does not check if the value was overwritten by other ovelaping process, opposed to *compare-and-swap*.
