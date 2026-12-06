---
type: book
timed: true
invested: true
id: R-050
short: "Как изобрести всё"
aliases:
  - "How to Invent Everything"
author: "Ryan North"
year: 2018
category: "science and technology"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: true
cover: "[[north-how-to-invent-everything.jpg]]"
description: "A guide for a time traveller stranded in the past — how to get agriculture, metal, writing and everything else back."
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
