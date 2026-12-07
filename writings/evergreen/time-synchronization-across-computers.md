---
type: evergreen
timed: true
practice: P-003
aliases:
  - Time synchronization across computers
domain: engineering
channels:
announce:
drafts: []
sources:
  - "[[kleppmann-distributed-systems|Distributed Systems]]"
created: 2026-12-07
draft: true
timeEntries:
  - startTime: 2026-12-07T07:24:26.057Z
    description: Work session
    endTime: 2026-12-07T11:31:31.453+04:00
  - startTime: 2026-12-07T08:00:54.943Z
    description: Work session
    endTime: 2026-12-07T12:45:54.908+04:00
dateModified: 2026-12-07T12:45:55.081+04:00
description: What time synchronization protocols do and what they can not guarantee?
---

# Time synchronization across computers

```meta-bind-button
label: Publish
tooltip: "Runs the publish-note command: dates, draft off, push to the site; the button does not show on the site"
style: primary
actions:
  - type: command
    command: obsidian-shellcommands:shell-command-gardennote01
```

The measurement of time on our precious planet is subject to a number of subtle rules, which makes the engineering problem of timekeeping in applied systems far from trivial. The article [[time-as-an-engineering-system|Time as an engineering system]] explains that precise timekeeping rests on the stable quantum-mechanical properties of certain atoms, which serve as an _oscillating system_. The readings of hundreds of such atomic clocks in laboratories all around the world are averaged, and that is how humanity gets International Atomic Time (TAI).

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```
