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
---

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

*Broadcast*[^1] is a form of **group communication**, where one group member sends a message and all other non-faulty group nodes deliver it.

Therefore, *broadcast protocol* is an algorithm for delivering one message to multiple recipients. Broadcast protocols are built upon *point-to-point* messaging[^2]. These algorithms are building blocks for higher-level distributed algorithms. 

When an application wants to send a message to all other nodes in group:
- It uses an algorithm to broadcast it.
- The algorithm *sends* message to other nodes.
- Another nodes *receive* these messages.
- The algorithm then may *deliver* a message to the application.

The main thing to notice here is that a message **can be received by other node, but not yet delivered**. A node can have a buffer of messages that it received, but did not hand to the application to guarantee delivery order. This is described in more detail in notes dedicated to algorithms.

The broadcast protocol *reliablity* is defined by guarantees it can give on messages delivery and its order. They are built upon system models:
- Can be **best-effort** (may drop messages) or **reliable** (non-faulty nodes deliver every message).
- Timing model is asynchronous/partially synchronous $\Rightarrow$ **no upper bound** on message latency
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: Sometimes can be reffered as *multicast*.

[^2]: LAN can provide broadcast at the hardware level (IP multicast), but communication over the Internet typically allows unicast.
