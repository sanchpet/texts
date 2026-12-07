---
type: book
timed: true
invested: true
id: R-047
short: Power and Progress
aliases:
  - "Power and Progress"
author: "Daron Acemoglu, Simon Johnson"
year: 2023
category: "economics"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[acemoglu-power-and-progress.jpg]]"
description: "A thousand years of technology and prosperity — who gets the fruits of progress, and what that depends on."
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
