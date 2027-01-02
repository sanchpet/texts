---
type: evergreen
timed: true
practice: P-003
aliases:
  - Eventual consistency
domain: engineering
channels:
announce:
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
  - Werner Vogels. Eventually consistent. Communications of the ACM, 52(1):40–44, 2009. https://doi.org/10.1145/1435417.1435432
  - Seth Gilbert and Nancy Lynch. Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services. ACM SIGACT News, 33(2):51–59, 2002. https://doi.org/10.1145/564585.564601
  - Martin Kleppmann. A critique of the CAP theorem. arXiv:1509.05393, 2015. https://arxiv.org/abs/1509.05393
  - "Martin Kleppmann, Adam Wiggins, Peter van Hardenberg, and Mark McGranaghan. Local-first software: you own your data, in spite of the cloud. Onward! at SPLASH, 2019. https://doi.org/10.1145/3359591.3359737"
created: 2027-01-02
timeEntries:
  - startTime: 2027-01-02T06:55:14.498Z
    description: Work session
    endTime: 2027-01-02T07:20:52.945Z
  - startTime: 2027-01-02T08:21:32.933Z
    description: Work session
    endTime: 2027-01-02T08:35:04.795Z
  - startTime: 2027-01-02T08:44:01.829Z
    description: Work session
    endTime: 2027-01-02T10:49:51.440+02:00
  - startTime: 2027-01-02T08:54:37.072Z
    description: Work session
    endTime: 2027-01-02T11:39:37.055+02:00
  - startTime: 2027-01-02T09:52:16.435Z
    description: Work session
    endTime: 2027-01-02T10:20:20.622Z
dateModified: 2027-01-02T12:20:20.622+02:00
published: 2027-01-02
revised: 2027-01-02
revision: 1
description: When linearizability becomes an obstacle.
---

```dataviewjs
await dv.view("20-library/pipeline/views/text-actions");
```

*Eventual consistency* is a *consistency model* applied in *optimistically replicated* systems, defined as: "if no new updates are made to an object, eventually all reads will return the last updated value" [Vogels, 2009]. This consistency model has a weakness in its original definition: it does not mention what happens if updates for an object never stop, making the premise of the statement never true.

*Strong eventual consistency* has a stricter definition, based on the idea that as two replicas communicate, they *converge* towards the same state. It comes with two requirements:
- *Eventual delivery*: every update made to a non-faulty replica is eventually processed by every non-faulty replica;
- *Convergence*: any two replicas that processed the same set of updates end up in the same state (even if updates were processed in a different order).

Eventual consistency is a guarantee provided by the *optimistic replication* mechanism: an approach that allows each replica to process reads and writes only to local state, without waiting for communication. 

## Linearizability trade-off
Eventual consistency is a consistency model that avoids the intolerance of *[[linearizability]]* to network partitions. Linearizable `get`/`set` operations can be provided with *ABD quorums* with *read repair*: every `get`/`set` operation requires responses from a [[quorum]]. For any system that has more than one replica, this means that forming a quorum requires at least two responses, one of which has to come from another node[^1]. In that case, in a linearizable system, if any device goes offline, it can no longer serve reads and writes. Making every operation require communication with a quorum of replicas may be the biggest problem with linearizability.

Some practical systems want to tolerate their instances going offline. As an example from Martin Kleppmann's [[kleppmann-distributed-systems|Distributed Systems]] course, we can consider a calendar app on a phone that is offline. When the phone has no network, the ability to modify calendar events at the moment is more valuable to a user than linearizability. Such a system wants to tolerate this temporary inconsistency, giving the user a guarantee that eventually all replicas of their calendar (the app on a laptop, for example) will become consistent with the new event update. *Optimistic replication*, mentioned earlier, allows an offline device to operate on its local state, and chooses to provide consistency for updated objects at some time in the future.

### The CAP theorem
The *[[the-cap-theorem|CAP theorem]]* (named after Consistency, Availability and Partition Tolerance) is a formalization of this trade-off. It states that if there is a network partition in the system, we need to choose one of these options [Gilbert and Lynch, 2002]: 
- We can have linearizable consistency, but in this state, if a replica cannot communicate with a quorum, it stops processing operations and becomes effectively unavailable.
- We can allow replicas to respond to requests while being offline, but in this case we cannot guarantee linearizability.

Sometimes this theorem is formulated as a choice, that in any given system, one can pick only two of the three named properties. Kleppmann emphasizes that this framing is misleading. A system can be both consistent and available as long as there is no network partition, but when a partition comes, we have to choose between consistency and availability [Kleppmann, 2015]. In optimistically replicated systems, this choice is made in favor of availability, and linearizability is replaced by eventual consistency[^3].

## System model requirements
Eventual consistency does not require waiting for the network. Causal broadcast (or weaker) can disseminate updates[^2]. This consistency model allows making weaker assumptions about the system model:

| Problem                                                                           | Communication required  | Timing model required |
| --------------------------------------------------------------------------------- | ----------------------- | --------------------- |
| atomic commit                                                                     | all participating nodes | partially synchronous |
| [[consensus]], [[total-order-broadcast\|total order broadcast]], linearizable CAS | quorum                  | partially synchronous |
| linearizable get/set                                                              | quorum                  | asynchronous          |
| eventual consistency, causal [[broadcast]], FIFO broadcast                        | local replica only      | asynchronous          |

## Software that uses eventual consistency
A particular type of software that benefits from eventual consistency is called *local-first software* [Kleppmann et al., 2019]. It runs on user devices, first stores data locally, then makes it accessible to other devices once the network is available. The end user's device acts as a full replica; servers are for backup.

Another category is *collaboration software*, which facilitates multiple users working together on the same task, often including shared files/documents. Each user has their own replica, and the local replica updates optimistically and syncs with the others asynchronously. Linearizability could be an option for collaborative replication, but such software would be slow to use and depend on the network.

## Concurrency
The main challenge in eventual consistency is concurrent writes, which may create conflicts that must be resolved by some of the available algorithms, for example, *LWW* (last writer wins). Among the other best-known approaches to such *conflict resolution* are *[[crdt|CRDTs]]* and *operational transformation*.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: As a reminder from the quorum note, it is $\lceil\frac{n+1}{2}\rceil=\frac{n+2}{2}$ in a system with an even number of nodes. If we have two replicas, the minimal quorum is two. A response from the local node still counts, which means that we need at least one other node to respond to form a quorum.

[^2]: In causal broadcast and FIFO broadcast, a node broadcasting a message can immediately deliver it to itself, which corresponds to a replica immediately processing its own operations on its local state.

[^3]: That is not the only choice. A variety of consistency models have been proposed; eventual consistency is currently the best known.
