---
type: book
timed: true
invested: true
id: R-054
short: Безлимитный поединок
aliases:
  - Unlimited Challenge
author: Garry Kasparov
year: 1989
category: biographies
status: done
plan: leisure
queue:
want:
demand: false
chunks: false
cover: "[[kasparov-unlimited-challenge.jpg]]"
description: The autobiography of the thirteenth world chess champion — the road to the title and the matches with Karpov, in his own words.
created: 2026-11-17
started: 2026-11-19
finished: 2026-11-29
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Brief takeaways

I have finished Garry Kasparov's "Unlimited Challenge".

It read easily, quickly and with interest. I will not dwell on the facts of Garry Kimovich's autobiography. The account of the champion's youth and school years was interesting to read. Chess prodigies have no ordinary childhood: from an early age they are absorbed in constant trips to major tournaments and are, in effect, cut off from ordinary children of their age, giving their life to mastery of the game.

Kasparov describes the drawn-out unlimited match with Karpov of 1984-1985 vividly and with emotion. Some of the games read literally like a thriller.

But what caught my attention most: the book came out in 1989, when Kasparov was 26. He began working on it even earlier, most likely at about my age. He was first published at fifteen (an analysis of his game against Lutikov in the magazine "Shakhmaty"). In the text he writes that his mother *taught him to keep notes during trips to competitions abroad. In her view, a major chess player must be a broadly educated person, able not only to analyse games but also to tell readers about the events of chess life*.

One more example of the important role of writing in a life, from a pupil of the Botvinnik school: a person who not only knows his profession but also publishes. For so young an author, the text is written in the good language of an adult. Clearly, a world champion's book does not go without quality editing, but my collection of examples and arguments for not slowing the pace of writing practice has grown.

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
