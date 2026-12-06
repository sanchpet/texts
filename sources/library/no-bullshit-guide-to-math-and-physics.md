---
type: book
timed: true
invested: true
id: R-051
short: "No Bullshit Guide"
aliases:
  - "No Bullshit Guide to Math and Physics"
author: "Ivan Savov"
year: 2014
category: "mathematics and physics"
status: later
plan: "curriculum"
queue:
want: 1
demand: false
chunks: true
cover: "[[savov-no-bullshit-math-physics.jpg]]"
description: "High-school maths, mechanics and calculus in one compact course — from equations to integrals, with exercises."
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
