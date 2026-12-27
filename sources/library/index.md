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
formulas:
  read: if(finished, finished, "")
properties:
  writings:
    displayName: Writings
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
      - writings
      - author
      - year
      - category
      - status
      - plan
      - queue
    sort:
      - property: writings
        direction: DESC
      - property: formula.read
        direction: DESC
      - property: author
        direction: ASC
```
