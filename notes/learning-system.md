---
tags:
  - system
aliases:
  - Learning system
  - How this works
---

# Learning System: Full-Stack Growth Plan

> This file explains how my learning system works. It's written for the AI agent that helps me
> set up and run it. Read the whole file before doing anything.
> The detailed list of topics (what to learn in each round) lives in a separate file:
> `roadmap.md`.

---

## 1. Who I am and why I'm doing this

- I'm a **frontend developer with 3 years of experience**, working with **Next.js and React**.
- At work, our frontend uses: Next.js 16 (App Router), TypeScript, **GraphQL** (graphql-request,
  codegen, graphql-ws subscriptions), TanStack Query, zustand, nuqs, react-hook-form + zod,
  Tailwind 4, shadcn/Radix, next-intl (Arabic RTL), a **Turborepo** monorepo, cookie-based auth
  (access + refresh tokens), and deploys on **Railway**.
- **The problem:** frontend-only jobs are getting fewer because of AI tools. Most jobs now ask for
  **full-stack**, usually a Node stack: Next.js + NestJS + a database.
- **My goals:**
  1. **Learn backend** well enough to guide an AI agent, understand the code it writes, and fix
     bugs. I don't need to memorize every API. I need to understand the main ideas and designs.
  2. **Pass full-stack mid-level interviews.** I need the technical terms, the "why", and the
     trade-offs (for example: why Postgres and not MongoDB here?).
  3. **Get better at frontend**, focused on the tools I use at work.

---

## 2. Main decisions we made (and why)

| Decision | Why |
| --- | --- |
| **Backend is the main track, frontend is a side track** | Backend is what the job market needs from me now. Frontend I already use daily. |
| **Learn one tool at a time** | When I learn 3 new tools at once (e.g. Nest + Postgres + Docker), I mix up the ideas. |
| **Spiral learning: Learn → Combine → Compare** | Learn each tool alone with small tasks, then use the tools together, then look at alternatives. Later rounds go deeper into tools from earlier rounds. |
| **Express first (a few days), then NestJS** | Nest is built on Express. Seeing the basics by hand first makes Nest's "magic" understandable. Don't go deep in Express. |
| **Postgres first, MongoDB later** | Booking data is relational and needs safe transactions. Compare with MongoDB only after Postgres is understood. |
| **REST for the basics, GraphQL for the project** | REST shows HTTP clearly (methods, status codes), and interviews ask about it. GraphQL matches what I use at work, so I see the same tools from the backend side. |
| **About 80% practice, 20% theory** | Theory is spread through every step, not in one block. Theory covers things I won't hit while building but will be asked in interviews (e.g. the event loop). |
| **One reference per point** | Pick the single best source for each point. Never add a second source that explains the same thing. |
| **Learning is tracked in Obsidian, the project on GitHub** | Avoid updating the same thing in two places. |
| **Two separate repos, no Turborepo at the start** | A monorepo for unrelated experiments is over-engineering. The project turns into a Turborepo later (Round 5), when it actually needs shared code. |
| **DevOps: only the basics a full-stack dev needs** | Enough to understand and talk to a DevOps person (CI/CD, environments, health checks, etc.). Not Kubernetes or Terraform. |
| **Use only personal accounts** | Never create anything on my **work** Jira or work accounts. |
| **Obsidian Bases for the dashboard, not Dataview** | Bases is built into Obsidian: no plugin, and it works on the phone. |
| **Phone sync with Remotely Save + Dropbox, git only on the PC** | Already set up and free. The Obsidian Git plugin is unreliable on Android. |
| **GitHub issues only for ticket-booking work** | Learning tasks are the checkboxes in each note's Study path. One place per thing. |
| **Both repos are public** | Good for the portfolio. Secrets stay out of git (`.env`, plugin data). |

---

## 3. The two parts of the system

### Part A: Learning path (tracked in Obsidian)

Where I study a topic: read, see examples, practice in small playgrounds, answer questions.

- Lives in the **`learning-lab`** repo, folder `notes/` (this folder is my Obsidian vault).
- Small practice projects live in `learning-lab/playgrounds/`.
- Progress is tracked by each note's **frontmatter** and a dashboard built with Obsidian
  **Bases** (`dashboard.md`).
- Learning tasks are the **checkboxes in each note's Study path**. They don't get GitHub issues.

### Part B: Implementation (tracked on GitHub)

Where I use what I learned to build the main project, **ticket-booking**.

- Lives in the **`ticket-booking`** repo.
- Tasks are **GitHub Issues**, grouped by **Milestones** (one per round), shown on a **GitHub
  Project board**.

### How the two connect

1. I learn a topic in Part A.
2. When the note is `done`, its frontmatter points to the issue where I'll use it
   (`next: ticket-booking#14`).
3. I build it in Part B and close the issue with a commit (`closes #14`).

---

## 4. Repo structure

### `learning-lab` (simple repo, no Turborepo)

```
learning-lab/
├── notes/                      ← Obsidian vault (frontend + backend)
│   ├── dashboard.md            ← progress overview (Obsidian Bases)
│   ├── roadmap.md              ← list of all topics, by round
│   ├── learning-system.md      ← this file
│   ├── templates/
│   │   └── topic.md            ← template for every topic note
│   ├── help/
│   │   └── mobile-sync.md      ← phone sync setup
│   ├── backend/
│   │   ├── round-0-express/
│   │   ├── round-1-basics/
│   │   └── ...
│   └── frontend/
│       ├── 00-roadmap.md       ← my work frontend roadmap (points 1–29)
│       ├── round-0-foundations/
│       ├── round-2-auth-session/
│       └── ...             ← same round folders as backend, named by the round's frontend topic
└── playgrounds/                ← one folder per small practice project
    ├── express-basics/
    ├── nest-basics/
    ├── postgres-sql/
    └── ...                     ← any new experiment = new folder
```

- On my PC the repo is at `C:\Users\ma759\personal\learning-lab`.
- Notes sync to my phone with the **Remotely Save** plugin + Dropbox (see `help/mobile-sync.md`).
  Git is used only from the PC.
- Keep note file names simple: letters, numbers and dashes.

### `ticket-booking` (the main project)

- Starts as a normal NestJS project.
- In Round 5 it becomes a Turborepo:

```
ticket-booking/
├── apps/api/          ← NestJS (GraphQL + a few REST endpoints like webhooks)
├── apps/web/          ← Next.js (codegen + graphql-request + TanStack Query, like at work)
└── packages/shared/   ← shared types and zod schemas
```

---

## 5. The project: ticket-booking

An event ticket booking platform, like a small Tazkarti.

- **Roles:** Organizer (creates events), Attendee (books tickets), Admin.
- **The core hard problem:** many people try to book the last few tickets at the same time.
  The system must never sell the same seat twice.
- **Main features (built round by round, not all at once):**
  - Events CRUD
  - Auth with roles
  - Booking with a 10-minute ticket hold
  - Payments (Stripe test mode) + signed webhook
  - Background jobs (emails, cancelling expired holds)
  - Caching and rate limiting
  - Notifications feed (MongoDB)
  - Live ticket count (GraphQL subscriptions)
  - Image uploads
  - Tests, logging, deploy on Railway
- **Goal:** cover the main backend concepts A to Z through the main features. It doesn't need to
  be a 100% finished product.
- **Stack:** NestJS, PostgreSQL, Prisma, GraphQL, Redis, BullMQ, MongoDB, Docker, Next.js.

---

## 6. The weekly rhythm

About **10–12 hours per week**:

- **4 days of backend** (about 8–9 hours): the main track.
- **1 day of frontend** (about 2–3 hours): a point from my work roadmap, picked to match the
  current backend round (e.g. GraphQL on the frontend just before building GraphQL on the
  backend).
- **Split by days, not inside one day.** One topic per day, so things don't get mixed up.
- If a **work task** needs a frontend topic (e.g. maps, tables), study that topic that week
  instead of the planned frontend point.
- **End of every round:** one review session without AI (see section 8, step 7).

---

## 7. Round structure

Every round has the same 3 steps:

1. **Learn:** one new tool at a time, with small practice tasks in `playgrounds/`.
2. **Combine:** use the new tools together in the ticket-booking project.
3. **Compare:** short look at alternatives for the same job (e.g. Nest vs Express, REST vs
   GraphQL, Postgres vs MongoDB).

Theory parts are marked with 📖. Rounds overview (details in `roadmap.md`):

| Round | Backend focus | Frontend points (work roadmap) | Time |
| --- | --- | --- | --- |
| 0 | Express basics, event loop | Quick self-check of points 1–6 | 1 week |
| 1 | NestJS, Postgres, Prisma, REST → GraphQL | 8, 9, 10 (GraphQL, codegen, API client) | ~5 weeks |
| 2 | Docker, auth (cookies + tokens), relations, indexes | 7, 7a, 20 (cookies, auth, session) | ~4 weeks |
| 3 | Redis, transactions, double-booking, caching | 11, 12 (TanStack Query, zustand, nuqs) | ~4 weeks |
| 4 | Queues, MongoDB, payments, webhooks, subscriptions, uploads | 13, 21 (forms, dates) | ~4 weeks |
| 5 | Turborepo, Next.js frontend, tests, deploy, DevOps basics, system design | 14, 15, 18, 19, 26–28 | ~4–5 weeks |

Total: about **5.5 months**. Stage 6 and points 16–17 of the frontend roadmap are learned only
when a work task needs them.

---

## 8. How each step works (the daily method)

This is the most important part. Follow it for every step.

1. **Start with a small map.** Before any code, say what we'll learn, list the tasks, and say
   when the step counts as done ("move on when..."). About 10 minutes.
2. **Explain the idea before the code.** A short explanation (15 minutes max), using the real
   technical terms with simple examples, and why we need it **in this project**. Then ask me
   2 questions to check I understood.
3. **Who writes the code:**
   - **Rounds 0 and 1:** I write the code by hand. The AI reviews and corrects. These are the
     basics, and my hands need to learn them.
   - **Round 2 and later:** the AI writes, I review.
4. **I explain what changed.** After every task, I explain in my own words what was done and why.
   If I can't explain a line, we don't move on.
5. **Break it on purpose.** Remove something important or send bad data, and watch what happens.
   (Example: remove the lock and send 100 bookings at once to see a seat sold twice. Or make a
   route block for 5 seconds to see the event loop get stuck.)
6. **Write it down.** Update the topic note (my own words in "My notes"), and add interview
   questions with my answers.
7. **End-of-round review, without AI:** answer the round's 📖 questions out loud, and write one
   small piece of code from scratch (e.g. a simple endpoint or an SQL query in 30 minutes).

Extra rules:

- **Commit after every task**, so I can go back to any point.
- **When a chat gets long, start a new one** with a short summary of where I am (or point the
  AI to `dashboard.md` and the current note).

---

## 9. The topic note template

Every topic (frontend or backend) uses the same template: `notes/templates/topic.md`.

Order of sections, and why:

1. **Frontmatter:** for tracking (see section 10).
2. **Quick overview:** what it is, why we need it, plus **3 big questions** to keep in mind while
   reading (no answers here).
3. **Study path:** the topic split into small chunks. Each chunk has:
   - a checkbox and a time estimate,
   - **Read:** one reference only (the best one),
   - **Recap:** a short summary, right under its reference,
   - **Example:** a small code example.

   Reference and recap stay together per chunk. We don't put all the references first and all
   the recaps later, because a big topic can take two weeks and the recap would come too late.
4. **In our project:** where this lives in the real code (ticket-booking, or the work repo for
   frontend topics) and how the parts connect.
5. **Common bugs:** symptom → where to look.
6. **Self-check:** questions at the **end**, after studying, so they work as a real test. Answers
   are hidden in collapsed Obsidian callouts. Questions likely to come up in interviews get
   `#interview`. Questions I miss get `#review`, so I can find them later.
7. **My notes:** in my own words: what confused me and how I understood it.

Rules:

- **Keep notes short.** If a topic is very big (like the frontend point 7 with 4 sub-topics),
  split it into several notes and link them.
- **Don't repeat content** between the recap and the self-check answers.
- Notes are written in **simple English**, with simple words.

Template:

````markdown
---
track: backend          # backend / frontend
round: 1                # the round I study it in (backend and frontend)
point:                  # frontend only: work roadmap number, e.g. 8 (7.1 for 7a)
status: todo            # todo / learning / done
issue:                  # GitHub issue in ticket-booking, if any
next:                   # e.g. ticket-booking#14, filled when done
tags: [topic]
---

# NestJS basics

## 1. Quick overview
What it is and why we need it.

**Done when:** what I must be able to do or explain to move on.

**Keep in mind while reading:**
1. ...
2. ...
3. ...

## 2. Study path

### - [ ] 2.1 Modules and controllers ⏱ 2h
**Read:** [one link]
**Recap:** short summary.
**Example:**
```ts
// small example
```
**Do:** a small practice task in `playgrounds/` (optional for theory-only chunks).

### - [ ] 2.2 Dependency Injection ⏱ 3h
**Read:** [one link]
**Recap:** ...
**Example:** ...

## 3. In our project
Where this lives in the code and how the parts connect.

## 4. Common bugs
| Symptom | Where to look |
| --- | --- |
| ... | ... |

## 5. Self-check
> [!question]- What is Dependency Injection? #interview
> Answer...

## 6. My notes
What confused me, and how I understood it.
````

---

## 10. Tracking

### Learning progress: Obsidian

Each note's frontmatter (`track`, `round`, `point` for frontend, `status`) feeds `dashboard.md`,
built with Obsidian **Bases** (`base` code blocks, no plugin needed). Inside a note, the checkboxes
in the Study path show progress inside that topic, and they are the learning tasks.

`round` is the same field for both tracks: the round I study the note in. A frontend point gets
the round `roadmap.md` lists it under. "Always on" points (16, 17, 22–25) get the round I'm in
when a work task makes me study them.

The dashboard has 5 tables: **In progress** (`status = learning`), **Backend** (sorted by round),
**Frontend** (sorted by point), **To review** (notes tagged `#review`), and **Interview questions**
(notes tagged `#interview`). The top line of the dashboard says where I am now ("Round 0, Day 1").
Update it when a day ends.

Before an interview, open the "Interview questions" table and go through every note in it.

### Project progress: GitHub

- **Issues only for ticket-booking work.** Learning tasks stay as checkboxes in the notes.
  The one exception: each round gets a "Round N review (no AI)" issue, so the end-of-round review
  shows on the board.
- **Milestones:** one per round (`Round 0` … `Round 5`). They show % done.
- **Labels:** `practice`, `theory`, `review`, plus tool labels (`express`, `nest`, `postgres`,
  `graphql`, `redis`, `docker`, `mongodb`, …).
- **Issue format:**

```markdown
**Goal:** one line.

- [ ] Step 1
- [ ] Step 2
- [ ] Step 3

**Done when:** what I must be able to do or explain.
**Notes:** link to the learning note (learning-lab/notes/...).
```

- Close issues from commits: `closes #12`.
- **Project board** columns: Todo / In Progress / Done. Turn on **Auto-add** so new issues from
  the repo appear on the board automatically. GitHub Projects belong to my account, so one board
  can hold issues from more than one repo.
- Task size: about one day or half a day. Not tiny tasks like "add one route".

---

## 11. How the AI should teach me

- **Language:** use **simple English** for both chat and files, until I ask for Arabic.
- **Use real technical terms**, and explain them with examples. Not just a definition: say why
  it's used, and what the alternative would be.
- **Don't jump ahead.** Example: when we start with Postgres, don't explain all database types.
  Use Postgres for a while first, and compare with others only later in the Compare step.
- **One new tool at a time.** Never introduce 2–3 new tools in the same step.
- **Keep theory short** (about 20%) and spread through the steps.
- **Always connect to my work stack** when it helps (e.g. "this is the backend side of the
  `/api/graphql` route you use at work").
- **Ask me interview-style questions** after each step.
- **Be honest** if something I suggest is over-engineering or a bad idea.

---

## 12. Current status and next steps

- [x] Plan agreed (this file).
- [x] Write `roadmap.md` with the full topic list per round (short, not detailed).
- [x] Create `learning-lab` with the folder structure from section 4
      (`C:\Users\ma759\personal\learning-lab`). The old vault was moved here.
- [x] Add `notes/templates/topic.md` and `notes/dashboard.md` (Bases).
- [x] Move my existing frontend notes into `notes/frontend/` and add `track: frontend`.
- [ ] Convert each frontend note to the new template **when I reach that point**, one at a time:
      questions moved to the end with answers in collapsed callouts, reference + recap merged per
      chunk, one reference per point, big topics split into smaller notes, a "My notes" section.
- [ ] Open `notes/` as the vault in Obsidian, and redo phone sync (`help/mobile-sync.md`).
- [ ] Log in to my **personal** GitHub with `gh` (not the work account).
- [x] Push `learning-lab` to GitHub (public), using the `github-personal` SSH host.
- [x] Create and push `ticket-booking` repo (public).
- [ ] Add milestones `Round 0`–`Round 5`, labels, and a
      Project board with Auto-add on.
- [x] Create Round 0 tasks: 4 backend notes (first server, routes and status codes, middleware
      and the event loop, review) + 1 frontend self-check note. Then start Day 1.

**Decided:** both repos are public.
