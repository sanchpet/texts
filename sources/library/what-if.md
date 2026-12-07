---
type: book
timed: true
invested: true
id: R-052
short: "What If?"
aliases:
  - "What If?"
author: "Randall Munroe"
year: 2014
category: "science and technology"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: true
cover: "[[munroe-what-if.jpg]]"
description: "Serious scientific answers to absurd hypothetical questions — from the author of xkcd."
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
