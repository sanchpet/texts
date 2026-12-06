---
title: Layout specimen
aliases:
  - Layout specimen
created: 2026-11-27
description: Everything text can do on this site — each technique with its source and its result
translation: machine
---

This page is a specimen. It gathers every formatting technique the site understands: it shows at a glance whether the layout has broken, and it is a handy place to look things up while writing. Each technique comes first as source, the way you type it in Obsidian, then as the result.

## Text

~~~markdown
*Italic*, **bold**, ~~strikethrough~~, ==highlight==, `inline code`.
The price is 100 $: a non-breaking space (⌥Space) sits between the number and the sign, so the line does not break there.
~~~

*Italic*, **bold**, ~~strikethrough~~, ==highlight==, `inline code`.
The price is 100 $: a non-breaking space (⌥Space) sits between the number and the sign, so the line does not break there.

### Third-level heading

#### Fourth-level heading

Second- and third-level headings go into the table of contents on the right. A page has only one first-level heading — the title, and the site sets it.

## Links

~~~markdown
To a note: [[raspredelennye-sistemy|distributed systems]].
To a section of a note: [[modelirovanie-raspredelennyh-sistem#Поведение сети|network behaviour]].
Outwards: [Lamport's paper](https://lamport.azurewebsites.net/pubs/time-clocks.pdf).
~~~

To a note: [[raspredelennye-sistemy|distributed systems]].
To a section of a note: [[modelirovanie-raspredelennyh-sistem#Поведение сети|network behaviour]].
Outwards: [Lamport's paper](https://lamport.azurewebsites.net/pubs/time-clocks.pdf).

A link to a note that is not on the site (a draft, a private file) becomes plain text on the page.

## Footnotes

~~~markdown
Lamport clocks order events[^lamport], vector clocks
catch concurrency as well[^vector]. Lamport once more[^lamport].

[^lamport]: Leslie Lamport. [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), 1978.
[^vector]: A footnote can also be a comment, with no link.
~~~

Lamport clocks order events[^lamport], vector clocks catch concurrency as well[^vector]. Lamport once more[^lamport].

The site numbers footnotes itself, in order of first mention, so the name in the brackets can be anything. A second reference to the same footnote gets the same number. All footnotes are collected at the bottom of the page under the heading "Notes". Hovering over a number shows the footnote; on a phone, a tap does. In Obsidian a footnote is added with the "Insert footnote" command or by typing `[^`.

## Lists

~~~markdown
- item
  - nested item

1. first
2. second

- [x] done
- [ ] not done
~~~

- item
  - nested item

1. first
2. second

- [x] done
- [ ] not done

## Quote and callouts

~~~markdown
> A plain quote.

> [!note] Note
> A callout with a title.

> [!warning] Careful
> A warning.

> [!tip]- Collapsed callout
> Opens when you click the title.
~~~

> A plain quote.

> [!note] Note
> A callout with a title.

> [!warning] Careful
> A warning.

> [!tip]- Collapsed callout
> Opens when you click the title.

The callout type is the word after `!`: `note`, `tip`, `warning`, `danger`, `example`, `quote`, `question` and the others from Obsidian. A minus after the brackets collapses the callout.

## Table

~~~markdown
| Node model | Loses memory | Comes back |
|:--|:-:|--:|
| crash-stop | yes | no |
| crash-recovery | yes | yes |
| byzantine | anything | anything |
~~~

| Node model | Loses memory | Comes back |
|:--|:-:|--:|
| crash-stop | yes | no |
| crash-recovery | yes | yes |
| byzantine | anything | anything |

The colons in the second row align the column: left, centre, right.

## Code

~~~markdown
```go
func (c *Clock) Receive(t uint64) uint64 {
	c.t = max(c.t, t) + 1
	return c.t
}
```
~~~

```go
func (c *Clock) Receive(t uint64) uint64 {
	c.t = max(c.t, t) + 1
	return c.t
}
```

## Formulae

~~~markdown
Inline: on receipt $t := \max(t, t') + 1$.

On its own:

$$
V(a) \le V(b) \iff \forall i:\; V(a)[i] \le V(b)[i]
$$

Several lines, aligned:

$$
\begin{aligned}
a \parallel b &\iff V(a) \nleq V(b) \land V(b) \nleq V(a) \\
n &\ge 3f + 1
\end{aligned}
$$
~~~

Inline: on receipt $t := \max(t, t') + 1$.

On its own:

$$
V(a) \le V(b) \iff \forall i:\; V(a)[i] \le V(b)[i]
$$

Several lines, aligned:

$$
\begin{aligned}
a \parallel b &\iff V(a) \nleq V(b) \land V(b) \nleq V(a) \\
n &\ge 3f + 1
\end{aligned}
$$

A `$` sign opens a formula only if it is followed directly by a non-space, and closes one only if it is preceded by a non-space. So `$x$` is a formula, while 100 $ is text. Obsidian renders formulae with MathJax, the site with KaTeX: the everyday notation is common to both, but a rare macro may differ. On a phone a wide formula scrolls inside its own frame.

## Sequence diagram

~~~markdown
```mermaid
sequenceDiagram
  participant A as Node A
  participant B as Node B
  A->>B: m1
  B-xA: ack (lost)
  Note over A: timeout, retry
  A->>B: m1
  B-->>A: ack
```
~~~

```mermaid
sequenceDiagram
  participant A as Node A
  participant B as Node B
  A->>B: m1
  B-xA: ack (lost)
  Note over A: timeout, retry
  A->>B: m1
  B-->>A: ack
```

`->>` is a message, `-->>` a dashed reply, `-x` a lost message, `Note over` a note above the line. Mermaid arrows are always horizontal and come one after another: it cannot draw a delay in transit or messages crossing. For that there is the drawing below.

## Flowchart

~~~markdown
```mermaid
flowchart LR
  arbitrary[arbitrary link] -->|TLS| fair[secure link]
  fair -->|retry and deduplication| reliable[reliable link]
```
~~~

```mermaid
flowchart LR
  arbitrary[arbitrary link] -->|TLS| fair[secure link]
  fair -->|retry and deduplication| reliable[reliable link]
```

## Excalidraw drawing

~~~markdown
![[specimen-spacetime.svg|Lamport clocks: three processes]]
~~~

![[specimen-spacetime.svg|Lamport clocks: three processes]]

A space-time diagram: each process has its own timeline, and the slope of a message is its delay in transit. Messages m2 and m3 cross: their sends are concurrent, even though one carries a smaller Lamport timestamp than the other.

The drawing is created by the "Garden: Create Excalidraw diagram" command: it puts the drawing next to the note and inserts a `![[…svg|caption]]` line at the cursor. The caption after `|` is read by those who cannot see the picture. The site carries over the rectangle, diamond, ellipse, line, arrow, text and freehand drawing; text becomes real page text.

## Drawing from a tablet

~~~markdown
![[specimen-ipad.svg|A sketch on the iPad: two nodes and a lambda]]
~~~

![[specimen-ipad.svg|A sketch on the iPad: two nodes and a lambda]]

Drawn in GoodNotes and exported to PDF over AirDrop. The notebook grid, the paper and the GoodNotes badge are discarded, and the sheet is cropped to the drawing. The black pen has become pencil: it lightens in the dark theme together with the text. The orange pen has become the ochre of the site's palette and is the same in both themes.

It is inserted by the "Garden: Insert drawing from tablet" command: it takes the latest PDF from Downloads, moves it into the private sources and puts a `![[…svg|caption]]` line at the cursor. To redraw, export the sheet again and put the PDF in place of the old one. A pen in a colour the script does not know is named and not drawn: such a colour is given its role in the script.

## Image

~~~markdown
![[munroe-what-if.jpg|220]]
~~~

![[munroe-what-if.jpg|220]]

The number after `|` is the width in pixels. An image can simply be pasted into a note from the clipboard: on publication it moves to `media/`, a heavy PNG becomes a JPEG, and the photo's hidden data (coordinates, camera) is wiped.

## What does not reach the site

~~~markdown
%% A comment: visible only in Obsidian. %%

```dataview
LIST FROM "50-garden"
```
~~~

%% A comment: visible only in Obsidian. %%

Comments `%%…%%`, `dataview`, `dataviewjs` and `base` blocks and `meta-bind-button` buttons are working tools, and the site cuts them out. Here a comment sits between this paragraph and the previous one, and on the site it is invisible.

## Divider

~~~markdown
---
~~~

---

A line of three hyphens with blank lines around it is a horizontal rule.

[^lamport]: Leslie Lamport. [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.azurewebsites.net/pubs/time-clocks.pdf), 1978.
[^vector]: A footnote can also be a comment, with no link.
