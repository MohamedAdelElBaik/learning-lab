---
track: backend
round: 0
stage:
point:
status: todo
issue: ticket-booking#1
next:
tags:
  - topic
aliases:
  - Round 0 review
---

# 04 · Round 0 review (no AI)

> Round 0, Day 4. About 1.5 hours. **No AI, no copy-paste, no looking at your old code.**
> Docs (expressjs.com, MDN) are allowed only for exact names you forgot.

## 1. Quick overview

This checks what stayed in your head and your hands. It's practice for interviews (questions
out loud) and live-coding tasks (writing a small API without help).

**Done when:** you answered every question out loud, finished the coding task in about 30
minutes, and tagged every question you missed with `#review`. Then close issue
`ticket-booking#1` (the round's review issue on the board).

## 2. Study path

### - [ ] 2.1 Questions out loud ⏱ 30m
**Do:** open the Self-check of notes
[01](01-http-and-first-server.md), [02](02-routes-request-data-status-codes.md) and
[03](03-middleware-errors-event-loop.md). For each question, answer **out loud** first, then
open the answer.
- Got it wrong or weak? Add `#review` after the question title (next to `#interview`).
- Also answer these (theory from the roadmap):
  - What happens from `fetch()` in the browser to the response?
  - What's the difference between blocking and non-blocking code? Give an example of each.

### - [ ] 2.2 Write an API from scratch ⏱ 30–40m
**Do:** create `playgrounds/express-review/` (a new folder) and write, from an empty file:
- [ ] `GET /health` → `{ "status": "ok" }`
- [ ] `POST /notes` with `{ "text": string }`. Validate it: `400` if missing or empty, `201`
      with `{ id, text, createdAt }` if valid.
- [ ] `GET /notes/:id` → `404` if missing.
- [ ] A logger middleware (method, path, status, time).
- [ ] A JSON 404 for unknown routes and an error handler.

Time it. Note what you had to look up.

### - [ ] 2.3 Compare and close ⏱ 15m
**Do:** compare with `express-basics`. Write in "My notes" what you forgot, and what you'd now
do differently. Update `status: done` in notes 01–04, commit
(`round-0: review`), and close the review issue on GitHub.

## 3. In our project

Next round, the same books API is rebuilt in NestJS. Keep `express-basics` so you can compare.

## 4. Common bugs

| Symptom | Where to look |
| --- | --- |
| Stuck for more than 10 minutes on one thing | Write down what's blocking you, skip it, and finish the rest. That note is the most useful output of the review. |

## 5. Self-check

The questions are in notes 01–03.

## 6. My notes

What I forgot, how long the coding task took, what to repeat.
