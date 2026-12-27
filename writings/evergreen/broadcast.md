---
type: evergreen
timed: true
practice: P-003
aliases:
  - Broadcast
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
created: 2026-12-18
tags:
  - distributed-systems
published: 2026-12-18
revised: 2026-12-18
revision: 1
timeEntries:
  - startTime: 2026-12-27T12:12:38.156Z
    description: Work session
    endTime: 2026-12-27T12:13:27.053Z
dateModified: 2026-12-27T14:13:27.053+02:00
---

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

*Broadcast*[^1] is a form of **group communication**, where one group member sends a message and all nodes in the group deliver it[^3]. Accordingly, a *broadcast protocol* is an algorithm that achieves this. Broadcast protocols are built upon *point-to-point* messaging[^2]. These algorithms are building blocks for higher-level distributed algorithms. 

## Receiving vs delivering
Generally, broadcast can be described as this sequence. When an application wants to send a message to all nodes in the group:
1. It uses an algorithm to *broadcast* it.
2. The sender's copy of the algorithm *sends* a message to other nodes via point-to-point links.
3. Another node *receives* such a message when it arrives over the link.
4. The receiver's copy of the algorithm then may *deliver* a message to the application.

The main thing to notice here is that a message **can be received by another node, but not yet delivered**. A node can have a buffer of messages that it received, but did not hand to the application to guarantee delivery order. This is described in more detail in notes dedicated to algorithms.

## Reliability & system models
The broadcast protocol *reliability* is defined by guarantees it can give on message delivery which depend on a [[modelling-distributed-systems|system model]] we use. The protocol can be *best-effort* (may drop messages) or *reliable* (non-faulty nodes deliver every message). The timing model is *asynchronous*/*partially synchronous*, which gives **no upper bound** on message latency. A reliable broadcast protocol can only promise that a message is delivered **eventually**, never by a deadline.

## Delivery order
Besides delivery guarantees, *delivery order* also matters and becomes a second layer of building broadcast protocols. A reliable broadcast can be implemented by different algorithms, and the difference is in delivery order constraints:
- FIFO broadcast – the messages broadcasted by the same node must be delivered with the same order on other nodes;
- Causal broadcast – if two broadcast messages (also on different nodes) have causal happens-before relation, then they must be delivered with the same order on other nodes;
- [[total-order-broadcast|Total order broadcast]][^4] – all nodes must deliver messages with the same order;
- FIFO-total order broadcast – combines FIFO and total order broadcast constraints.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: Sometimes can be referred to as *multicast*.

[^2]: A LAN can provide broadcast at the hardware level (IP multicast), but communication over the Internet typically only allows unicast.

[^3]: Even the sender. Whenever a node broadcasts a message, it also delivers that message to itself. This may sound strange, but is important for algorithms that will put specific constraints on delivery order.

[^4]: Also can be mentioned as *atomic broadcast*.
