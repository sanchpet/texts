---
type: evergreen
timed: true
practice: P-003
aliases:
  - Deliberate practice
domain: thinking
channels:
  - sanchpetblog
announce:
drafts: []
sources:
  - "[[library/deep-work|Deep Work]]"
  - K. Anders Ericsson, Ralf Th. Krampe, and Clemens Tesch-Römer. The role of deliberate practice in the acquisition of expert performance. Psychological Review, 100(3):363–406, 1993. https://doi.org/10.1037/0033-295X.100.3.363
  - "Erin M. Gibson, David Purger, Christopher W. Mount, Andrea K. Goldstein, Grant L. Lin, Lauren S. Wood, Ingrid Inema, Sarah E. Miller, Gregor Bieri, J. Bradley Zuchero, Ben A. Barres, Pamelyn J. Woo, Hannes Vogel, and Michelle Monje. Neuronal activity promotes oligodendrogenesis and adaptive myelination in the mammalian brain. Science, 344(6183):1252304, 2014. https://doi.org/10.1126/science.1252304"
created: 2026-12-25
timeEntries:
  - startTime: 2026-12-27T14:28:42.048Z
    description: Work session
    endTime: 2026-12-27T17:13:42.039+02:00
dateModified: 2026-12-27T17:13:42.175+02:00
published: 2026-12-27
revised: 2026-12-27
revision: 1
---

```dataviewjs
await dv.view("20-library/pipeline/views/text-actions");
```

The thought that *learning requires intense concentration* was expressed long ago, but the task of formalization of this process was started by academia in the 1970s, when a branch of performance psychology began to systematically explore what separates experts from everyone else.

The concept of *deliberate practice* was introduced by K. Anders Ericsson, a professor at Florida State University, in the early 1990s. In his seminal paper he states (emphasis mine) that "the differences between expert performers and normal adults reflect a **life-long period of deliberate effort to improve performance in a specific domain**" [Ericsson et al., 1993] [^1]. Understanding deliberate practice may be the key to enabling quick learning.

Deliberate practice is usually described as requiring two core components:
- *Attention*, focused tightly on a specific skill or idea[^2];
- *Feedback*, so one can correct their approach.

This note for now mostly concentrates on the first component. Ericsson says, "diffused attention is almost antithetical to the focused attention required by deliberate practice". The interesting part is a physiological explanation of why diffused attention fails one on the path to mastering a hard skill.

### Myelin
The performance of our brain can also be described in terms of neuroscience. These days the scientific community increasingly believes that one of the key answers to the brain performance problem is *[[myelin]]*.

To better understand the role of myelin in improvement, we have to keep in mind that any skill can be basically reduced down to a brain circuit. In other words, one is getting better at something as they grow more myelin around relevant neurons, allowing the corresponding circuit to fire more effortlessly.

### Promotion of myelin growth
How to promote myelin growth? One of the strongest ways is to use the circuits we want myelinated. Myelination depends on activity: axons that fire a lot get more myelin [Gibson et al., 2014]. **This gives a neurological foundation for why deliberate practice works.** By focusing intensely on a specific skill, we are forcing the specific relevant circuit to fire repeatedly in isolation. This repetitive use of a specific circuit triggers cells called *oligodendrocytes* to begin wrapping layers of myelin around neurons of these circuits, effectively **cementing the skill**.

In a state of low concentration we are firing multiple circuits at once (by distracting ourselves and engaging in different types of low-effort activities) and it becomes impossible to isolate a group of specific neurons. This activity does not create strong signals to begin myelinating the circuits responsible for the skills that one actually wants to improve. 

This leads to a conclusion which supports *[[50-garden/writings/evergreen/deep-work|Deep work]]*: **to learn hard things quickly, one has to focus intensely without distraction**.

Imagine learning juggling or solving a Rubik's Cube: how can one become better at these things while always giving their attention to something else? For me, this is impossible: one can learn juggling only by intensively concentrating on the process; otherwise one drops all the balls and learns nothing. Likewise, any hard mental work requires the same state of attention: both reduce to a brain circuit.
```dataviewjs
await dv.view("20-library/pipeline/views/text-sources");
```

[^1]: This idea was far from mainstream in those years. It was later popularized by Malcolm Gladwell in his book "*Outliers: The Story of Success*".

[^2]: This brings me back to the ideas of development in MIM: focusing the attention, especially on concepts, is a way for improvement.
