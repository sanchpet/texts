---
type: book
timed: true
invested: true
id: R-044
short: Why Nations Fail
aliases:
  - "Why Nations Fail"
author: "Daron Acemoglu, James Robinson"
year: 2012
category: "economics"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[acemoglu-why-nations-fail.jpg]]"
description: "Why some countries are rich and others poor — explained by political and economic institutions, not geography or culture."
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
