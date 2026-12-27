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
timeEntries:
  - startTime: 2026-12-23T07:19:20.364Z
    description: Work session
    endTime: 2026-12-23T10:04:20.351+02:00
  - startTime: 2026-12-23T08:09:22.808Z
    description: Work session
    endTime: 2026-12-23T10:54:22.794+02:00
dateModified: 2026-12-23T10:54:22.902+02:00
published: 2026-12-23
revised: 2026-12-23
revision: 1
---

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

Linearizability is a *consistency model* applied to *replicated systems*[^5]. It states the following:
- Every operation takes some time: it has a *start* time and a *finish* time (in terms of real time), and takes effect **atomically** sometime in between;
- All operations behave as if executed on a **single copy** of the data, even if the system has multiple replicas;
- As a consequence, any operation in the system returns "up-to-date" values.

The main purpose of linearizability is to guarantee that clients do not read *stale* values. This model widens *read-after-write* consistency, which is defined for reads and writes made by the same client. Linearizability expands this to all clients that communicate with a replicated system.

As comes from the definition, linearizability is defined in terms of *real time*[^1]. There is a clear distinction from logical time: linearizability does not rely on the *happens-before* relation and on *concurrency*. This helps resolving the problem of defining consistency for concurrent (in terms of the happens-before relation) operations[^2], breaking them into a sequential order by using the real time of start and finish of operations (except operations overlapping in time). 

In linearizability, an operation:
- **Starts** at the moment when it is requested by the client;
- **Finishes**, when its result is returned to the client;
- Takes effect **after** another operation, if its start time is greater than the other operation's finish time;
- **Overlaps** (mutually) with another operation, if it started after the other operation that did not finish yet[^3].

Consistency for operations in terms of linearizability:
- If any client finished a $\text{set}(x,v_1)$ operation, all $\text{get}(x)$ operations coming after it must receive $v_1$ **or a later value** as a result;
- If any client finished a $\text{get}(x) \rightarrow v_1$ operation, all $\text{get}(x)$ operations coming after it must receive $v_1$ **or a later value** as a result;
- If operations overlap, both results $v_0$,$v_1$ are acceptable.

Basically, linearizability does not allow operations to "go backwards" in time: if any read in the system got a new value, all reads coming next can not receive older values. Overlapping operations can have both outcomes, because by definition an operation takes effect atomically sometime between start and finish, but it is not known when exactly.

## Linearizability in replication algorithms
### Plain quorums
A [[quorum|quorum]] can provide read-after-write consistency. But a plain quorum does not provide linearizability. This is demonstrated on this example given by Martin Kleppmann in his [[kleppmann-distributed-systems|course on Distributed Systems]]:

![[quorum-not-linearizable.svg|Quorum reads and writes that are not linearizable]]

Client 1 sets $x$ to $v_1$, but because of network conditions the write on $A$ happens successfully, and $B$ and $C$ did not write anything yet. While this $\text{set}$ operation is in progress, two other clients start reading. Client 2 gets a value from the quorum $\{A,B\}$, receives $\{(t_1,v_1),(t_0,v_0)\}$, and determines $v_1$ to be the latest value based on the attached timestamps. After client 2's read has finished, client 3 gets a value from the quorum $\{B,C\}$ and receives $v_0$ from both replicas.

In this scenario client 3 observed an older value than client 2, even though in the real-time order his operation took effect after client 2's. For a linearizable system, that's a violation[^6].

### ABD quorums
ABD quorums make use of active *read repair* performed by the client. A read operation is required to $\text{get}$ the value from a quorum and write back the latest value-timestamp pair to replicas that reported old values. Only after that the $\text{get}$ operation is considered finished. 

This fixes the plain quorum problem for $\text{get}$ operations, because after the latest value was read by any client, the same client ensures that now every quorum member keeps this value. This means that any other quorum asked by another client will have at least one member with the latest value.

To make this work for multiple nodes performing $\text{set}$ operations, their timestamps must reflect the real-time ordering of operations. This is ensured by having each $\text{set}$ operation first $\text{get}$ the latest timestamp from a quorum, which is guaranteed to contain at least one replica that observed a completed $\text{set}$ operation. The logical timestamp for the $\text{set}$ operation is an increment of the maximum timestamp received from the quorum, providing the required ordering of timestamps.

To resolve overlapping $\text{set}$ operations that still can legitimately have the same timestamps, the client's unique ID is also attached to the request. Then, similarly to Lamport timestamps, a later $\text{get}$ operation can put records with the same timestamps in a total order by their node IDs. 

This makes $\text{get}$ and $\text{set}$ linearizable for any number of nodes. But this algorithm assumes that a *blind-write*[^4] is acceptable. This can be resolved with [[total-order-broadcast|total-order broadcast]] and linearizable compare-and-swap.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: It is assumed for this model that there is a hypothetical observer who has universal knowledge of real time for all operations in the system. Such an observer does not exist in reality.

[^2]: Read-after-write consistency did not have to deal with concurrency, because in distributed systems events on the same node are already tied by the happens-before relation.

[^3]: Operations can take some time to the client, that's why they have a start time and a finish time, and can overlap.

[^4]: *Blind-write* is a write that does not check if the value was overwritten by another overlapping process, opposed to *compare-and-swap*.

[^5]: Also applies to shared memory on one machine, because multi-core memory is not linearizable by default. Even a single computer with multiple cores behaves a bit like a replicated system.

[^6]: We can note that relations between the $\text{set}$ and both $\text{get}$ operations violated nothing, since they overlapped.
