---
type: evergreen
timed: true
practice: P-003
aliases:
  - Consensus
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
  - "Tushar Deepak Chandra and Sam Toueg. Unreliable failure detectors for reliable distributed systems. Journal of the ACM, 43(2):225–267, 1996. https://doi.org/10.1145/226643.226647"
  - "Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson. Impossibility of distributed consensus with one faulty process. Journal of the ACM, 32(2):374–382, 1985. https://doi.org/10.1145/3149.214121"
  - "Leslie Lamport. The part-time parliament. ACM Transactions on Computer Systems, 16(2):133–169, 1998. https://doi.org/10.1145/279227.279229"
  - "Diego Ongaro and John Ousterhout. In search of an understandable consensus algorithm. USENIX Annual Technical Conference, 2014. https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro"
created: 2026-12-27
timeEntries:
  - startTime: 2026-12-27T06:26:52.304Z
    description: Work session
    endTime: 2026-12-27T09:08:23.957+02:00
  - startTime: 2026-12-27T07:25:33.048Z
    description: Work session
    endTime: 2026-12-27T10:10:33.034+02:00
  - startTime: 2026-12-27T08:21:03.353Z
    description: Work session
    endTime: 2026-12-27T11:06:03.340+02:00
dateModified: 2026-12-27T11:06:03.481+02:00
published: 2026-12-27
revised: 2026-12-27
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

One of the ways to implement FIFO-total order [[broadcast]] for message delivery is through having a single leader, who sequences messages and broadcasts them via FIFO order. This leader becomes a *SPOF* (single point of failure). For a system to stay *highly available*, it needs an algorithm for automatic *failover* via leader change without data loss and without the need for manual intervention.

*Consensus* is traditionally formulated as an *agreement* among several nodes on a single value. One or more nodes may *propose* a value, and the consensus algorithm will *decide* on one of these values. The algorithm guarantees:
- The decided value is **one of the proposed**;
- All non-faulty nodes will decide on **the same value**;
- Once a decision is made, **it is final**.

The two best-known consensus algorithms are *Paxos* [Lamport, 1998] and *Raft* [Ongaro and Ousterhout, 2014]. In [[distributed-systems|distributed systems]], consensus algorithms can be used to implement [[total-order-broadcast|FIFO-total order broadcast]] and automatic leader change.

The [[leader-election|leader election]] process uses [[quorum|quorums]] for voting. How this process is carried out by a consensus algorithm will be examined later in a separate note.

## Consensus & atomic commit
Both of these problems are superficially about agreement on the same value for all nodes in a system. However, they have significant differences that deserve a distinction between the agreement property of consensus and *atomic commitment*:

| Atomic commit                                                                         | Consensus                                           |
| ------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Every node votes whether to commit or abort.                                          | One or more nodes propose a value.                  |
| Must commit if all nodes voted to commit & must abort if $\geq1$ node voted to abort. | One of the proposed values is always decided.       |
| Must abort if at least one replica is unavailable.                                    | Tolerates faults as long as a [[quorum]] is working. |

## Consensus & total order broadcast
It has been formally shown that consensus and total order broadcast are equivalent to each other. Consensus can be converted to total order broadcast, and vice versa [Chandra and Toueg, 1996].

To convert total order broadcast to consensus:
- A node that wants to propose a value broadcasts it;
- Messages are delivered in the same order via total order broadcast;
- The agreement is that the first message delivered is the decided value;
- If all nodes deliver messages in the same order, then they will all decide on the same value, and solve consensus.

To convert consensus to total order broadcast:
- A separate instance of the consensus protocol decides on the first, second, third, … message to be delivered;
- A node that wants to broadcast a message proposes it for the next round of consensus;
- The consensus algorithm decides on a value and ensures that all nodes will agree on the next message to be delivered;
- If a node's value was not chosen, it just proposes it for the next round;
- Eventually, all broadcast messages are delivered, and all nodes agree on the same sequence of messages to be delivered, providing total order broadcast.

This equivalence means that in terms of total order broadcast, an **agreement about a single value** in consensus is the decision on the **next message to deliver**. Consensus algorithms, such as *Raft*, can be examined as total order broadcast, since it is a more useful abstraction than single-value consensus. The requirements for total order broadcast, which these algorithms implement, will be examined in another note.

## System model
The design of a consensus algorithm depends crucially on the [[modelling-distributed-systems|system model]].

Algorithms such as Raft and Paxos assume:
- *Crash-recovery* node behaviour;
- *Fair-loss* links;
- *Partially synchronous* timing.

The assumptions about the nodes and network can be weakened to *Byzantine*. Such algorithms are used in blockchains[^8], but they are significantly more complicated and less efficient. In practical settings, machines are placed inside datacenters and run trusted code, where the fair-loss and crash-recovery assumptions can be applied.

The timing assumption cannot be weakened to *asynchronous*. Consensus requires a *failure detector*, which requires local clocks to trigger timeouts[^1] [Chandra and Toueg, 1996]. The *FLP result* (named after its three authors Fischer, Lynch, and Paterson) [Fischer et al., 1985] has proven that no deterministic consensus algorithm is guaranteed to **terminate** in an asynchronous crash-stop model[^2].

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: In an asynchronous model, timeouts stop being informative, since there are no timing guarantees at all and no delay is ever too long.

[^2]: It is possible to get around FLP using nondeterministic (randomised) algorithms, but in most practical systems nondeterminism is avoided.

[^8]: In a blockchain, nodes are not trusted by default, since it allows third-party nodes to join, where we do not know who runs the code, in contrast with machines in a datacenter.
