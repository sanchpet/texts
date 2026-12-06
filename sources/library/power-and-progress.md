---
type: book
timed: true
invested: true
id: R-047
short: Power and Progress
aliases:
  - "Power and Progress"
author: "Daron Acemoglu, Simon Johnson"
year: 2023
category: "economics"
status: later
plan: "leisure"
queue:
want: 2
demand: false
chunks: false
cover: "[[acemoglu-power-and-progress.jpg]]"
description: "A thousand years of technology and prosperity — who gets the fruits of progress, and what that depends on."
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
