---
aliases:
  - Library
description: Books I am reading, have read and mean to read.
created: 2026-11-13
---

```base
filters:
  and:
    - type == "book"
    - file.inFolder("library")
properties:
  author:
    displayName: Author
  year:
    displayName: Year
  status:
    displayName: Status
  category:
    displayName: Section
  plan:
    displayName: Why
  queue:
    displayName: Queue
views:
  - type: bookcase
    name: Bookcase
    groupBy:
      property: category
      direction: ASC
    sort:
      - property: author
        direction: ASC
  - type: shelves
    name: Shelves
    groupBy:
      property: category
      direction: ASC
    sort:
      - property: author
        direction: ASC
  - type: table
    name: List
    order:
      - file.name
      - author
      - year
      - category
      - status
      - plan
      - queue
    sort:
      - property: status
        direction: ASC
      - property: queue
        direction: ASC
```
