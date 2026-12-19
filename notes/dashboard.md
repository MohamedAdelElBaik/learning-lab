---
tags:
  - home
aliases:
  - Home
---

# Dashboard

**Now:** Round 0 (Express basics), Day 1. Next note: [01-http-and-first-server](backend/round-0-express/01-http-and-first-server.md)

Quick links: [Roadmap](roadmap.md) · [Learning system](learning-system.md) ·
[Frontend work roadmap](frontend/00-roadmap.md) · [Phone sync](help/mobile-sync.md)

Change a note's `status` (todo / learning / done) at the top of the note, and these tables update
by themselves. Tables are Obsidian **Bases** (built in, no plugin).

## 🔄 In progress

```base
filters:
  and:
    - file.hasTag("topic")
    - status == "learning"
views:
  - type: table
    name: In progress
    order:
      - file.name
      - track
      - round
      - point
    sort:
      - property: track
        direction: ASC
```

## Backend

```base
filters:
  and:
    - file.hasTag("topic")
    - file.inFolder("backend")
views:
  - type: table
    name: Backend
    order:
      - file.name
      - round
      - status
      - next
    sort:
      - property: status
        direction: DESC
      - property: round
        direction: ASC
      - property: file.name
        direction: ASC

```

## Frontend

```base
filters:
  and:
    - file.hasTag("topic")
    - file.inFolder("frontend")
views:
  - type: table
    name: Frontend
    order:
      - file.name
      - round
      - point
      - status
    sort:
      - property: round
        direction: ASC
      - property: point
        direction: ASC
```

## To review

Notes with at least one question tagged `#review` (questions I missed).

```base
filters:
  and:
    - file.hasTag("review")
views:
  - type: table
    name: To review
    order:
      - file.name
      - track
      - status
```

## Interview questions

Notes with questions tagged `#interview`. Before an interview, go through every note here.

```base
filters:
  and:
    - file.hasTag("interview")
views:
  - type: table
    name: Interview
    order:
      - file.name
      - track
      - round
      - point
    sort:
      - property: track
        direction: ASC
```
