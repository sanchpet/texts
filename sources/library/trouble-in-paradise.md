---
type: book
timed: true
invested: true
id: R-042
short: Trouble in Paradise
aliases:
  - "Trouble in Paradise"
author: "Slavoj Žižek"
year: 2014
category: "philosophy"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[zizek-trouble-in-paradise.jpg]]"
description: "Global capitalism after the 2008 crisis — from the “end of history” to the question of what its own end might be."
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
