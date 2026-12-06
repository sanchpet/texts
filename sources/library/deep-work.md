---
type: book
timed: true
invested: true
id: R-035
short: Deep Work
aliases:
  - Deep Work
author: Cal Newport
year: 2016
category: work and attention
status: in-progress
plan: practice
queue:
want: 3
demand: true
chunks: true
cover: "[[newport-deep-work.jpg]]"
description: The ability to work long without distraction as a rare and valuable skill — and the rules for building it.
created: 2026-11-17
translation: machine
timeEntries:
  - startTime: 2026-12-06T06:23:30.688Z
    description: Work session
    endTime: 2026-12-06T06:41:40.378Z
  - startTime: 2026-12-06T07:12:33.663Z
    description: Work session
    endTime: 2026-12-06T11:39:23.922+04:00
  - startTime: 2026-12-06T15:05:00.643Z
    description: Work session
    endTime: 2026-12-06T19:50:00.601+04:00
dateModified: 2026-12-06T19:50:00.855+04:00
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
