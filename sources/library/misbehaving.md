---
type: book
timed: true
invested: true
id: R-031
short: Новая поведенческая экономика
aliases:
  - "Misbehaving"
author: "Richard Thaler"
year: 2015
category: "economics"
status: done
finished: 2026-11-22
plan: "leisure"
queue:
want:
demand: false
chunks: false
cover: "[[thaler-misbehaving.jpg]]"
description: "How behavioural economics came to be — the story of its quarrel with the rational-agent model, told by one of its founders."
created: 2026-11-13
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

## Brief takeaways
A few short and interesting thoughts that hooked me, I'll leave right here.

*Hindsight bias* - a common cognitive bias in management and finance - is the tendency to perceive events that have already happened as obvious and predictable. This perception distorts memory by reproducing past experience incorrectly, and leads to false theoretical conclusions. In financial analysis this error can lead to overconfidence in how accurately an expert can predict a future swing in a stock's price.

It's important to understand that people's time to think and their brainpower are always limited. That's why they often use heuristics to make judgements simpler. In similar situations and circumstances people can follow a common heuristic and make predictable errors. Classical models of economic decision-making assume from the start that the errors people make can swing either way, positive or negative (be random), so they will balance each other out and can be ignored. But human errors are not random, they can be predicted by the influence of so-called *supposedly irrelevant factors*, and in many cases people's use of heuristics can push the result in a predictable direction, unlike in the classical rational model.

Life is felt as change. As the relative change in life gets smaller, the same gains and losses are felt less vividly. Finding 10 bucks on the street as a schoolkid with no pocket money brings far more happiness than finding the same money as an engineer with a salary of 5000. And losing 10 dollars feels about twice as painful as gaining them.

%%
Русский оригинал итогов, с которого сделан перевод выше:

## Краткие итоги чтения
Несколько коротких и интересных мыслей, которые зацепили меня, я оставлю прямо здесь.

*Знание задним числом* - распространённое когнитивное искажение в менеджменте и финансах - это склонность воспринимать события, которые уже произошли, за очевидные и предсказуемые. Такое восприятие искажает процессы памяти за счёт некорректного воспроизведения прошлого опыта, приводя к ложным теоретическим заключениям. В финансовом анализе эта ошибка может привести к чрезмерной уверенности в том, насколько точно эксперт может предсказать будущее колебание цен на акцию.

Важно понимать, что у людей всегда ограничены время на размышления и мощности их мозга. Поэтому часто они используют эвристику, чтобы упростить вынесение суждений. В схожих ситуациях и обстоятельствах люди могут руководствоваться общей эвристикой и делать предсказуемые ошибки. В классических моделях описания экономических решениях изначально предполагается, что ошибки, совершаемые людьми, могут колебаться в положительную и отрицательную сторону (быть случайными), поэтому они себя уравновесят и их можно проигнорировать. Но человеческие ошибки не случайны, они могут быть предсказаны влиянием так называемых *незначительных факторов*, и во многих слуаях применение людьми эвристики может увести результат в предсказуемую сторону, в отличие от классической рациональной модели.

Жизнь ощущается, как изменения. По мере снижения относительной перемены в жизни одни и те же приобретения и потери ощущаются не так ярко. Найти 10 баксов на улице, будучи школьником без карманных денег, принесёт гораздо больше счастья, чем если эти деньги ты находишь, будучи инженером с зарплатой в 5000. И при этом потеря 10 долларов ощущается примерно в два раза болезненнее, чем их приобретение.
%%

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
FROM [[]] OR [[R-031-misbehaving]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Заметка"
SORT rows.file.ctime ASC
```

## Тексты по источнику

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```
