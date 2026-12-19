---
type: course
timed: true
practice: P-002
invested: true
id: R-033
short: Distributed Systems
aliases:
  - Distributed Systems
author: Martin Kleppmann
provider: Cambridge
year: 2025
category: distributed systems
status: in-progress
url: https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/materials.html
sections:
  - Introduction
  - Models of distributed systems
  - Time, clocks, and ordering of events
  - Broadcast
  - Replication
  - Replica consistency
  - Consensus and total order broadcast
  - Eventual consistency
description: Martin Kleppmann's lectures on distributed systems — from the two generals and logical time to consensus and CRDTs.
created: 2026-11-18
timeEntries:
  - startTime: 2026-11-24T06:43:07.442Z
    description: Work session
    endTime: 2026-11-24T11:28:07.399+04:00
  - startTime: 2026-11-25T05:00:33.976Z
    description: Work session
    endTime: 2026-11-25T09:45:33.880+04:00
  - startTime: 2026-11-25T06:00:40.906Z
    description: Work session
    endTime: 2026-11-25T06:40:59.328Z
  - startTime: 2026-11-26T06:28:51.240Z
    description: Work session
    endTime: 2026-11-26T11:13:51.208+04:00
  - startTime: 2026-11-26T07:19:00.908Z
    description: Work session
    endTime: 2026-11-26T08:02:39.192Z
  - startTime: 2026-11-26T08:28:12.272Z
    description: Work session
    endTime: 2026-11-26T08:28:15.033Z
  - startTime: 2026-11-27T05:20:01.940Z
    description: Work session
    endTime: 2026-11-27T10:05:01.887+04:00
  - startTime: 2026-12-07T07:17:02.616Z
    description: Work session
    endTime: 2026-12-07T07:24:26.024Z
  - startTime: 2026-12-12T08:41:01.473Z
    description: Work session
    endTime: 2026-12-12T11:26:01.408+02:00
  - startTime: 2026-12-12T10:20:50.531Z
    description: Work session
    endTime: 2026-12-12T10:56:44.831Z
  - startTime: 2026-12-13T05:43:05.954Z
    description: Work session
    endTime: 2026-12-13T08:28:05.927+02:00
  - startTime: 2026-12-13T06:41:33.990Z
    description: Work session
    endTime: 2026-12-13T09:26:33.967+02:00
  - startTime: 2026-12-14T05:37:45.400Z
    description: Work session
    endTime: 2026-12-14T08:22:45.378+02:00
  - startTime: 2026-12-14T06:38:35.582Z
    description: Work session
    endTime: 2026-12-14T07:21:03.557Z
  - startTime: 2026-12-15T08:28:13.024Z
    description: Work session
    endTime: 2026-12-15T11:13:13.011+02:00
  - startTime: 2026-12-15T09:18:25.382Z
    description: Work session
    endTime: 2026-12-15T12:03:25.367+02:00
  - startTime: 2026-12-16T07:27:11.951Z
    description: Work session
    endTime: 2026-12-16T10:12:11.939+02:00
  - startTime: 2026-12-16T08:15:35.461Z
    description: Work session
    endTime: 2026-12-16T08:59:03.748Z
  - startTime: 2026-12-17T07:53:49.444Z
    description: Work session
    endTime: 2026-12-17T10:38:49.428+02:00
  - startTime: 2026-12-17T08:53:39.964Z
    description: Work session
    endTime: 2026-12-17T09:29:16.280Z
  - startTime: 2026-12-18T08:03:51.579Z
    description: Work session
    endTime: 2026-12-18T10:48:51.555+02:00
  - startTime: 2026-12-18T08:52:04.716Z
    description: Work session
    endTime: 2026-12-18T11:37:04.702+02:00
  - startTime: 2026-12-19T05:24:47.164Z
    description: Work session
    endTime: 2026-12-19T08:09:47.145+02:00
  - startTime: 2026-12-19T06:19:30.027Z
    description: Work session
dateModified: 2026-12-19T08:19:30.027+02:00
tags:
  - фокус
translation: machine
---

```dataviewjs
await dv.view("20-library/pipeline/views/card-status");
```

```dataviewjs
await dv.view("20-library/pipeline/views/course-sections");
```

## About the course

Martin Kleppmann, *Distributed Systems*: lectures 9–16 of Concurrent and Distributed Systems, Cambridge Computer Science Tripos Part IB, the 2025/26 edition. The notes run to 93 pages: a slide with the text beneath it.

[Notes, PDF](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/dist-sys-notes.pdf) · [slides](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/dist-sys-slides.pdf) · [course materials](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/materials.html) · [demo code](https://github.com/ept/ConcDistSys-demos)

Free and theoretical; it assumes engineering experience and operating systems, and needs almost no mathematics. The 2025/26 lecture recordings sit in the university's Moodle; only the [2021/22 playlist](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB) is public, and the chapters have been rearranged since, so match a video to the text by section title, not by number.

%%
Martin Kleppmann, *Distributed Systems* — лекции 9–16 курса Concurrent and Distributed Systems, Cambridge Computer Science Tripos Part IB, редакция 2025/26. Заметки на 93 страницы: слайд и текст под ним.

[Заметки, PDF](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/dist-sys-notes.pdf) · [слайды](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/dist-sys-slides.pdf) · [материалы курса](https://www.cl.cam.ac.uk/teaching/2526/ConcDisSys/materials.html) · [демо-код](https://github.com/ept/ConcDistSys-demos)

Бесплатный, теоретический; вход — инженерный опыт и операционные системы, математики почти нет. Записи лекций 2025/26 лежат в Moodle университета; публичен только [плейлист 2021/22](https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB), а с тех пор главы перекроены — сверять видео с текстом по названию раздела, не по номеру.
%%

## Related writings

```dataviewjs
await dv.view("20-library/pipeline/views/text-sources", { mode: "texts" });
```

## Syllabus

| Ch. | Topic | Pp. | Question before reading |
|---|---|---|---|
| 1 | Introduction: why distribute, the network, availability and fault tolerance, RPC | 2–14 | — |
| 2 | Models of distributed systems: the two generals, the Byzantine generals, node and network models, failure detectors | 15–26 | can two parties be sure to agree over an unreliable channel? |
| 3 | Time, clocks: physical clocks, synchronisation and monotonic clocks, happens-before | 27–37 | what does "earlier" mean when there is no shared clock? |
| 3–4 | Logical time and broadcast: Lamport and vector clocks, delivery orders, broadcast algorithms | 38–49 | how do all nodes get to see events in the same order? |
| 5 | Replication: remote state, quorums, replication through broadcast | 50–59 | — |
| 6 | Replica consistency: 2PC, linearizability | 60–68 | — |
| 7 | Consensus and total order broadcast: the problem statement, Raft | 69–79 | — |
| 8 | Eventual consistency: CRDTs, collaborative editing, summary | 80–93 | — |

## Companions

- Fischer, Lynch, Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 32(2), 1985 — [PDF](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf). The chapter on consensus only states the result; the proof is here.
- Lamport, *Time, Clocks, and the Ordering of Events in a Distributed System*, CACM, 1978 — [PDF from the author](https://lamport.azurewebsites.net/pubs/time-clocks.pdf). The primary source for the chapters on time and ordering.
- MIT 6.5840: the course's papers (Raft, ZooKeeper, Spanner) as the next step.

%%
## Программа

| Гл. | Тема | С. | Вопрос до чтения |
|---|---|---|---|
| 1 | Introduction: зачем распределять, сеть, доступность и отказоустойчивость, RPC | 2–14 | — |
| 2 | Models of distributed systems: два генерала, византийские генералы, модели узлов и сети, детекторы отказов | 15–26 | можно ли гарантированно договориться по ненадёжному каналу? |
| 3 | Time, clocks: физические часы, синхронизация и монотонные часы, happens-before | 27–37 | что значит «раньше», если общих часов нет? |
| 3–4 | Logical time и broadcast: часы Лэмпорта и векторные, порядки доставки, алгоритмы broadcast | 38–49 | как всем узлам увидеть события в одном порядке? |
| 5 | Replication: удалённое состояние, кворумы, репликация через broadcast | 50–59 | — |
| 6 | Replica consistency: 2PC, линеаризуемость | 60–68 | — |
| 7 | Consensus and total order broadcast: постановка, Raft | 69–79 | — |
| 8 | Eventual consistency: CRDT, совместное редактирование, итоги | 80–93 | — |

## Спутники

- Fischer, Lynch, Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 32(2), 1985 — [PDF](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf). В главе о консенсусе результат только сформулирован; доказательство — здесь.
- Lamport, *Time, Clocks, and the Ordering of Events in a Distributed System*, CACM, 1978 — [PDF у автора](https://lamport.azurewebsites.net/pubs/time-clocks.pdf). Первоисточник к главам о времени и порядке.
- MIT 6.5840 — статьи курса (Raft, ZooKeeper, Spanner) как следующий шаг.
%%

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
FROM [[]] OR [[R-033-kleppmann-distributed-systems]]
WHERE type = "learn-note"
GROUP BY link(file.link, regexreplace(file.aliases[0], " \([^()]*\)$", "")) AS "Note"
SORT rows.file.ctime ASC
```

```dataviewjs
await dv.view("20-library/pipeline/views/drafts-panel", { mode: "source" });
```
