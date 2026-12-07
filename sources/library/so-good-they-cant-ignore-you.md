---
type: book
timed: true
invested: true
id: R-036
short: So Good
aliases:
  - "So Good They Can't Ignore You"
author: "Cal Newport"
year: 2012
category: "work and attention"
status: later
plan: "leisure"
queue:
want: 3
demand: false
chunks: true
cover: "[[newport-so-good-they-cant-ignore-you.jpg]]"
description: "An argument against “follow your passion”: work you love grows out of rare skill rather than preceding it."
created: 2026-11-17
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Brief takeaways

## Learning notes

```meta-bind-button
label: New note
style: default
actions:
  - type: templaterCreateNote
    templateFile: 80-kernel/templates/learn-note-tmpl.md
    folderPath: 20-library/resources/9-notes
    openNote: true
```

```dataview
TABLE rows.file.cday AS "Date"
FROM [[]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Note"
SORT rows.file.ctime ASC
```

## Writings from this source

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
