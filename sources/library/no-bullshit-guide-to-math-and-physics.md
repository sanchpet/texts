---
type: book
timed: true
invested: true
id: R-051
short: "No Bullshit Guide"
aliases:
  - "No Bullshit Guide to Math and Physics"
author: "Ivan Savov"
year: 2014
category: "mathematics and physics"
status: later
plan: "curriculum"
queue:
want: 1
demand: false
chunks: true
cover: "[[savov-no-bullshit-math-physics.jpg]]"
description: "High-school maths, mechanics and calculus in one compact course — from equations to integrals, with exercises."
created: 2026-11-17
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Brief takeaways

## Learning notes

```meta-bind-button
label: New note
style: default
actions:
  - type: templaterCreateNote
    templateFile: 80-kernel/templates/learn-note-tmpl.md
    folderPath: 20-library/resources/9-notes
    openNote: true
```

```dataview
TABLE rows.file.cday AS "Date"
FROM [[]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Note"
SORT rows.file.ctime ASC
```

## Writings from this source

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
