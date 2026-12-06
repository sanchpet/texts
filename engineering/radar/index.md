---
aliases:
  - Radar
description: The tools I work with, and how far my own experience with each of them goes.
created: 2026-11-13
---

```base
filters:
  and:
    - type == "tool"
    - file.inFolder("engineering/radar")
views:
  - type: radar
    name: Radar
    sectors:
      techniques: Techniques
      platforms: Platforms
      languages: Languages & Frameworks
      tools: Tools
    fallbackNote: This entry exists only in Russian so far.
```
