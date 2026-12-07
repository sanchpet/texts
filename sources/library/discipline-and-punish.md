---
type: book
timed: true
invested: true
id: R-040
short: Надзирать и наказывать
aliases:
  - "Discipline and Punish"
author: "Michel Foucault"
year: 1975
category: "philosophy"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[foucault-discipline-and-punish.jpg]]"
description: "The passage from public execution to the prison, read as a history of power — the discipline of the body, surveillance, the panopticon."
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
