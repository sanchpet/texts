---
type: book
timed: true
invested: true
id: R-053
short: "The Book"
aliases:
  - "The Book"
author: "Hungry Minds"
year: 2022
category: "science and technology"
status: later
plan: "leisure"
queue:
want: 1
demand: false
chunks: true
cover: "[[hungry-minds-the-book.jpg]]"
description: "An illustrated compendium of the knowledge needed to rebuild civilisation from scratch — from fire and agriculture to electricity."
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
