---
type: book
timed: true
invested: true
id: R-054
short: Безлимитный поединок
aliases:
  - "Unlimited Challenge"
author: "Garry Kasparov"
year: 1989
category: "biographies"
status: done
plan: "leisure"
queue:
want:
demand: false
chunks: false
cover: "[[kasparov-unlimited-challenge.jpg]]"
description: "The autobiography of the thirteenth world chess champion — the road to the title and the matches with Karpov, in his own words."
created: 2026-11-17
started: 2026-11-19
finished: 2026-11-29
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Краткие итоги чтения

Дочитал книгу Гарри Каспарова «Безлимитный поединок».

Читалась она легко, быстро и увлекательно. Не буду сильно заострять внимание на фактах из автобиографии Гарри Кимовича. С интересом читался рассказ о юности чемпиона и его школьных годах. У шахматных вундеркиндов совсем не обычное детство, с ранних лет они увлечены постоянными поездками на крупные турниры и, фактически, оторваны от обычных сверстников, посвящая жизнь мастерству в игре.

Каспаров живо и эмоционально описывает затяжной безлимитный матч с Карповым в 1984-1985 годах. Сюжеты некоторых партий читаются буквально как триллер.

Но на что я больше всего обратил внимание: книга вышла в 1989 году, когда Каспарову было 26 лет. Работать над ней он начал ещё раньше, скорее всего, примерно в моём возрасте. Впервые он напечатался в пятнадцать лет (анализ шахматной партии с Лутиковым в журнале «Шахматы»). В тексте он пишет, что мама его *приучила вести записи во время поездок на зарубежные соревнования. По её мнению, крупный шахматист обязан быть широко образованным человеком, уметь не только анализировать партии, но и рассказывать читателям о событиях шахматной жизни*. Ещё один пример важной роли письма в жизни от ученика школы Ботвинника — деятель, который не только знает свою профессию, но при этом публикуется. При раннем возрасте автора текст написан хорошим языком взрослого человека. Ясно, что книга чемпиона мира не обходится без качественной редактуры, но у меня в копилке прибавилось число примеров-обоснований, чтобы не сбавлять темп писательских тренировок.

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
