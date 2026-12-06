---
type: book
timed: true
invested: true
id: R-005
short: Цифровой минимализм
aliases:
  - "Digital Minimalism"
author: "Cal Newport"
year: 2019
category: "work and attention"
status: done
plan: "leisure"
queue:
want:
demand: false
chunks: true
cover: "[[newport-digital-minimalism.jpg]]"
description: "A philosophy of technology use: keep the few things that serve your values and calmly do without the rest."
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
FROM [[]] OR [[R-005-digital-minimalism]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Заметка"
SORT rows.file.ctime ASC
```

## Тексты по источнику

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
