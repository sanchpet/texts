---
type: evergreen
timed: true
practice: P-003
aliases:
  - Quorum
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
created: 2026-12-19
published: 2026-12-19
revised: 2026-12-19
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

*Quorum* is a minimum set of nodes in a *replication* group that have to acknowledge the request to count it as successful[^2]. It is one of the approaches and building blocks to achieve *fault-tolerant* replication — the state in which the system can continue operating despite some faulty replicas. 

## Read-after-write consistency
On a replicated system write request sent with *best-effort [[broadcast]]* may succeed only on some of the replicas, and the later read request may succeed on other replicas that did not receive a new value yet. This leads to the client reading an old value, despite just updating it with a successful write, which is confusing. A *read-after-write consistency* is a type of behaviour of the system that guarantees that the same client writing a value to the system will later read back the value written or other latest value written by concurrent process.

A simple solution is to require a read or write to be successful only if it happened on all replicas, but this will make these operations no longer fault-tolerant. Using three or more replicas with a quorum helps solve this conundrum.

## Quorum
There are two types of quorum:
- *Read quorum* that answers to read requests
- *Write quorum* that acknowledges successful writes (updates)

In a system with three replicas $A$, $B$, and $C$, setting read and write quorums to two can help solve the problem. The successful write and read need $\geq2$ responses, which guarantees that at least one of the read responses saw the latest value. If write succeeded on $\{A,B\}$, then at least one of these nodes will be in a resulting read quorum: $\{A,C\}$, $\{B,C\}$ or $\{A,B\}$. All the records have logical timestamps, so a client is able to pick the latest record[^1].

In order to ensure read-after-write consistency read and write quorums must have a **non-empty intersection**.

### Majority quorum
*Majority quorum* is any subset of the nodes that comprises strictly more than half of the nodes:
- $\frac{n+1}{2}$ in a system with an odd number of nodes;
- $\lceil\frac{n+1}{2}\rceil=\frac{n+2}{2}$ in a system with even number of nodes.

If read quorum has size $r$ and write quorum has size $w$, then in a system with $n$ nodes read-after-write consistency is achieved when $r+w>n$. We can see that the overlap is guaranteed: if they share no node, together they must be $r+w$ different nodes, which is more than system has[^4]. 

A majority quorum is picked often for both: $r=w=\frac{n+1}{2}$ for $n=3, 5, 7...$ [^3] System can proceed writing as long as no more than $n-w$ replicas are unavailable, and proceed serving read request as long as no more than $n-r$ replicas are unavailable. If the common approach is chosen, then system with three replicas can tolerate one replica being unavailable, five replicas tolerate two unavailable replicas, and so on.

It is not required to always follow majority quorum. In a system with $n=5$ nodes, picking $r=2$ and $w=4$ still meets $r+w>n$ requirement. This choice will make reads faster, but writes slower (as client needs to wait for fewer acknowledgments on reads and wait for more on writes). This still works, if engineers want to achieve faster reads. But the system will now tolerate only one unavailable replica ($n-w=1$) to continue writing, and losing two replicas will switch it to *read-only* mode.

At any given moment some updates can be missing on some replicas. **Eventually** they will be in sync using an *anti-entropy* process.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: There is also a *read repair* algorithm, when client will update the old record it saw on other replicas, preserving the latest logical timestamp it received. Databases with this replication model are often called *Dynamo-style*, after Amazon's Dynamo database.

[^2]: This term comes from political domain, where a quorum refers to the minimum number of votes required to make a valid decision.

[^3]: It may be noticed that in such approach adding one more replica to a system with odd number of nodes does not increase fault-tolerance.

[^4]: Two quorums will share at least $r+w-n$ nodes.
