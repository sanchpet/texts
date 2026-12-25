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
  - startTime: 2026-12-25T11:52:09.078Z
    description: Work session
    endTime: 2026-12-25T14:37:09.045+02:00
  - startTime: 2026-12-25T12:41:35.450Z
    description: Work session
    endTime: 2026-12-25T13:07:01.390Z
  - startTime: 2026-12-25T13:11:26.031Z
    description: Work session
    endTime: 2026-12-25T15:31:00.068+02:00
  - startTime: 2026-12-25T14:00:19.467Z
    description: Work session
    endTime: 2026-12-25T14:00:25.718Z
  - startTime: 2026-12-25T14:00:32.126Z
    description: Work session
    endTime: 2026-12-25T16:45:25.863+02:00
dateModified: 2026-12-25T16:45:26.171+02:00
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

## Related writings

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
