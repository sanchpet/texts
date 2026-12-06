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
