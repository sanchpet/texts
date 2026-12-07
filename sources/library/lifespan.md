---
type: book
timed: true
invested: true
id: R-049
short: "Lifespan"
aliases:
  - "Lifespan"
author: "David Sinclair, Matthew LaPlante"
year: 2019
category: "body and health"
status: later
plan: "curriculum"
queue:
want: 2
demand: false
chunks: false
cover: "[[sinclair-lifespan.jpg]]"
description: "Ageing as a disease with a common cause — the information theory of ageing and what follows from it for extending life."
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
