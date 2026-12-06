---
type: book
timed: true
invested: true
id: R-043
short: On Revolution
aliases:
  - "On Revolution"
author: "Hannah Arendt"
year: 1963
category: "philosophy"
status: in-progress
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[arendt-on-revolution.jpg]]"
description: "The American and French revolutions compared — why one founded freedom and the other drowned in the social question."
created: 2026-11-17
translation: machine
dateModified: 2026-12-05T19:41:39.233+04:00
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
