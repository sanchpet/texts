---
type: evergreen
timed: true
practice: P-003
aliases:
  - Attention residue
domain: thinking
channels:
announce:
drafts: []
sources:
  - "[[library/deep-work|Deep Work]]"
  - Sophie Leroy. Why is it so hard to do my work? The challenge of attention residue when switching between work tasks. Organizational Behavior and Human Decision Processes, 109(2):168–181, 2009. https://doi.org/10.1016/j.obhdp.2009.04.002
created: 2026-12-25
timeEntries:
  - startTime: 2026-12-27T15:18:52.325Z
    description: Work session
    endTime: 2026-12-27T18:03:52.311+02:00
dateModified: 2026-12-27T18:03:52.368+02:00
published: 2026-12-27
revised: 2026-12-27
revision: 1
---

```dataviewjs
await dv.view("20-library/pipeline/views/text-actions");
```
*Attention residue* is a concept describing some residue of attention that remains stuck thinking about the original task when a person switches between tasks. 

Attention does not immediately move to the new task and stays divided for a while, especially if the previous task was unbounded and of low intensity: a task worked on loosely and with no defined end leaves the mind still weighing options after the switch[^1] [Leroy, 2009]. This means that getting to the next task, one will perform worse for the time needed to reassemble their attention[^2]. And if one constantly multitasks, they always stay in a state of decreased performance. That's why the productivity formula from the [[50-garden/writings/evergreen/deep-work|Deep work]] note:

$$
\text{High-Quality Work Produced} = (\text{Time Spent}) \times (\text{Intensity of Focus})
$$

might be helpful in explaining the intensity lever that one has on increasing their productivity. Fewer interruptions mean more high-quality *work products*.

This concept explains why execution efficiency of cognitively demanding tasks drops when one is in a state of switching. The cost of unfinished tasks onto what's coming next is also explained by the *[[zeigarnik-effect|Zeigarnik effect]]*.

As Newport [[50-garden/sources/library/deep-work|writes]]:

> It might seem harmless to take a quick glance at your inbox every ten minutes or so. [...] That quick check is introducing a new target for your attention. Even worse, by seeing messages that you cannot deal with at the moment (which is almost always the case), you'll be forced to turn back to the primary task with a secondary task left unfinished. The attention residue left by such unresolved switches dampens your performance.

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: In Leroy's experiments, people who finished the first task under time pressure carried the least residue into the next one. The pressure narrows attention to the task and lets a person disengage and perform better on the next.

[^2]: This is not even multitasking. We are talking about a single move of switching from one project to another.
