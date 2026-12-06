---
type: book
timed: true
invested: true
id: R-046
short: Bad Pharma
aliases:
  - "Bad Pharma"
author: "Ben Goldacre"
year: 2012
category: "body and health"
status: later
plan: "leisure"
queue:
want: 1
demand: false
chunks: false
cover: "[[goldacre-bad-pharma.jpg]]"
description: "How drug companies distort trial data, and what that costs doctors and patients."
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
