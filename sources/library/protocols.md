---
type: book
timed: true
invested: true
id: R-039
short: Protocols
aliases:
  - "Protocols"
author: "Andrew Huberman"
year: 2025
category: "body and health"
status: later
plan: "practice"
queue:
want: 3
demand: true
chunks: true
cover: "[[huberman-protocols.jpg]]"
description: "A neuroscientist's guide to the body — protocols for sleep, focus, movement and recovery drawn from lab data."
created: 2026-11-17
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Краткие итоги чтения

## Учебные заметки

```meta-bind-button
label: Создать заметку
style: default
actions:
  - type: templaterCreateNote
    templateFile: 80-kernel/templates/learn-note-tmpl.md
    folderPath: 20-library/resources/9-notes
    openNote: true
```

```dataview
TABLE rows.file.cday AS "Дата"
FROM [[]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Заметка"
SORT rows.file.ctime ASC
```

## Тексты по источнику

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
