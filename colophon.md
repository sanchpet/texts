---
title: Colophon
aliases:
  - Colophon
description: In book publishing, a colophon holds the imprint details and the publisher's emblem. It's also a fancy, compact word for "the design of the current site".
translation:
---
In its current form the site is meant as an engineer's workbook with printed text (a compromise for readability) and handwritten notes in the margins. On the whole I try to lay everything out here like in a big garage, giving each section some physicality: a [[50-garden/sources/library/index|bookcase with books]], a [[50-garden/engineering/radar/index|tech radar]], a [[50-garden/sport/races|race calendar]].

# Technical details

The site is built on a fork of [Quartz](https://quartz.jzhao.xyz) v5 with a pile of plugins[^2]. Formulas: [KaTeX](https://github.com/KaTeX/KaTeX), diagrams: [Mermaid](https://github.com/mermaid-js/mermaid), other drawings I make in [Excalidraw](https://github.com/excalidraw/excalidraw) and embed as SVG, or draw with a stylus on an iPad in [Goodnotes](https://www.goodnotes.com/). For a typesetting demo, go [[specimen|here]].

The site has a feed (RSS) in [Atom](https://sanch.pet/feed.xml). I run analytics on a self-hosted [GoatCounter](https://github.com/arp242/goatcounter) without cookies.

I write texts in [Obsidian](https://obsidian.md/) and generally try to work only through it, loading it with tons of plugins. A local plugin was put together for publishing this site too.

I've used a **few optimisation tricks**[^3] to make this site lighter. Files are compressed ahead of time with [brotli](https://github.com/google/brotli), and [Caddy](https://github.com/caddyserver/caddy) serves these precompressed files out of the box.

# Licence

The [texts](https://github.com/sanchpet/texts) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)[^1] (except other people's pictures and quotations; code samples are [0BSD](https://spdx.org/licenses/0BSD.html)). The engine's code is under [MIT](https://github.com/sanchpet/sanch.pet/blob/main/LICENSE.txt) (since that's Quartz's original licence).

# Typography
- Text and headings: [Literata](https://github.com/googlefonts/literata)
- Block labels and lettering on drawings: [Caveat](https://github.com/googlefonts/caveat)
- Quotations and margin notes: [Neucha](https://fonts.google.com/specimen/Neucha)
- Code: [IBM Plex Mono](https://github.com/IBM/plex)

The fonts are built into the site, see [Fontsource](https://github.com/fontsource/fontsource).

# Design
The dark theme imitates graphite, the light one paper. Instead of straight lines there are pencil strokes.

Some of deisgn decisions were inspiured by the brilliant website of [Aaron Pham](https://aarnphm.xyz).

The tech radar is inspired by the [Technology Radar](https://www.thoughtworks.com/radar) by Thoughtworks.

Read books in the [[50-garden/sources/library/index|library]] wear the spines of their real editions, redrawn from photographs of the books: an idea from Aaron's [antilibrary](https://aarnphm.xyz/antilibrary). Their lettering is set in open typefaces close to the originals: [Montserrat](https://github.com/JulietaUla/Montserrat), [Oswald](https://github.com/googlefonts/OswaldFont), [Barlow](https://github.com/jpt/barlow), [Libre Baskerville](https://github.com/impallari/Libre-Baskerville) and [Comfortaa](https://github.com/googlefonts/comfortaa).

Links to texts that are not written yet, and the [[50-garden/drafts|list]] that ranks them by what points at them, follow the [red links](https://en.wikipedia.org/wiki/Wikipedia:Red_link) and wanted pages of wikis.

# Inspiration

I started taking notes a very long time ago. I want to thank [Tseren Tserenov](https://github.com/TserenTserenov) and [Anatoly Levenchuk](https://github.com/ailev) from [MIM](https://system-school.ru/) for helping me put new meaning into the method of thinking by writing.

Thanks to [Aaron](https://github.com/aarnphm) and [Andy](https://notes.andymatuschak.org/About_these_notes) whose sites inspired this one. By the way, I [borrowed](https://aarnphm.xyz/colophon) the idea of a colophon from Aaron too.

[^1]: I picked this licence hoping that someone will someday care about my publications at all. In this form it puts practically no obstacles in the way.

[^2]: Yes, I write the [code](https://github.com/sanchpet/sanch.pet) with AI, since web programming and frontend have never been my strong suit.

[^3]: Including trimming the hell out of the fonts to make them load faster, and making the graph load asynchronously (because it takes up half of the page's weight).
