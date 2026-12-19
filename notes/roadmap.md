---
tags:
  - roadmap
aliases:
  - Full-stack roadmap
---

# Full-Stack Roadmap: Backend + Frontend

> The list of topics, round by round. How the system works (method, template, tracking) is in
> `learning-system.md`. Progress is tracked in `dashboard.md`, not here.
> Frontend point numbers refer to my work roadmap (`frontend/00-roadmap.md`).

---

## How to read this file

- **Backend** is the main track: about 4 days a week (8–9 hours).
- **Frontend** is the side track: 1 day a week (2–3 hours), with points picked to match the
  backend round.
- Every backend round follows: **Learn** (one tool at a time) → **Combine** (in ticket-booking)
  → **Compare** (alternatives).
- 📖 marks theory (about 20% of the time).
- **End of every round:** one review session without AI. Answer the 📖 questions out loud and
  write one small piece of code by hand.

| Round | Backend focus | Frontend points | Time |
| --- | --- | --- | --- |
| 0 | Express basics | Quick check of 1–6 | 1 week |
| 1 | NestJS, Postgres, Prisma, REST → GraphQL | 8, 9, 10 | ~5 weeks |
| 2 | Docker, login, relations, indexes | 7, 7a, 20 | ~4 weeks |
| 3 | Redis, transactions, safe booking, caching | 11, 12 | ~4 weeks |
| 4 | Queues, MongoDB, payments, webhooks, live updates | 13, 21 | ~4 weeks |
| 5 | Turborepo, Next.js frontend, tests, deploy, system design | 14, 15, 18, 19, 26–28 | ~4–5 weeks |

**Total:** about 5.5 months.

---

## Round 0: Express Basics (1 week)

### Backend

- **Build:** A tiny Express API in `playgrounds/express-basics`: routes, reading request data
  (body, params, query), validation, a logger middleware, one error handler.
- 📖 **Theory:**
  - What happens from `fetch()` to the response.
  - HTTP methods and status codes.
  - How Node handles many requests on one thread (the event loop).
  - Blocking vs non-blocking code.
- **Break it:** a route with a 5-second loop blocks every other request. Compare it with
  `setTimeout`.

### Frontend: quick check of points 1–6

- Modern JS, TypeScript, React basics, hooks, App Router, server vs client components.
- Don't study them. Only answer their self-check questions, and mark gaps with `#review`.

---

## Round 1: The Basics + GraphQL (about 5 weeks)

### Backend

**Learn NestJS alone (1 week)**
- **Build:** A "books" API with data kept in memory, with input checks.
- 📖 Dependency Injection, decorators, the order a request passes through in Nest
  (middleware → guard → pipe → controller).

**Learn Postgres alone (1 week)**
- **Build:** Plain SQL in a tool like TablePlus: create tables, insert, select, update, delete,
  join.
- 📖 Primary and foreign keys, why data is split into tables.

**Combine (1 week)**
- **Build:** Connect Nest to Postgres with Prisma. Start ticket-booking: events
  create/read/update/delete with REST.
- 📖 What an ORM is, the N+1 problem.

**GraphQL in Nest (1 week)**
- **Build:** Move the events API to GraphQL (`@nestjs/graphql`).
- 📖 Schemas and resolvers, N+1 in GraphQL and how DataLoader fixes it.

**Compare (3 days)**
- Nest vs Express, Prisma vs plain SQL, SQL vs NoSQL (basic level), REST vs GraphQL.

### Frontend: points 8, 9, 10

- GraphQL basics, codegen, the repo's API client.
- Do these in the first weeks of the round, before building GraphQL on the backend.

---

## Round 2: Users and Setup (about 4 weeks)

### Backend

**Learn Docker alone (5 days)**
- **Build:** Run Postgres in Docker, then a small app in Docker.
- 📖 Containers vs virtual machines, images vs containers, environment variables and keeping
  secrets out of the code.

**Learn login (1 week)**
- **Build:** A separate small app: register, login, protected route. Access and refresh tokens
  in cookies, the same way the work project does it.
- 📖 Hashing vs encryption, what's inside a JWT, tokens vs sessions, where to store a token,
  XSS and CSRF, what CORS really does, the idea behind "Login with Google".

**Go deeper in Postgres (5 days)**
- **Build:** Relations (one-to-many, many-to-many) and indexes.
- 📖 How an index speeds up a search, and when it slows things down.

**Combine (1.5 weeks)**
- **Build:** Move ticket-booking into Docker. Add users with roles (organizer, attendee) and
  simple bookings.
- 📖 How a GraphQL resolver knows who the user is, how GraphQL returns errors.

**Compare (2–3 days)**
- Different login methods, running locally vs in Docker.

### Frontend: points 7, 7a, 20

- Next.js server extras (cookies, env), network basics, providers and session (login flow,
  permissions).
- Same login system, seen from both sides in the same weeks.

---

## Round 3: Safe and Fast Booking (about 4 weeks)

### Backend

**Learn Redis alone (5 days)**
- **Build:** Save and read values, make them expire.
- 📖 Why Redis is fast, what happens when its memory fills up.

**Go deeper in Postgres (1 week)**
- **Build:** Transactions.
- 📖 ACID, race conditions, locking, deadlocks.

**Combine (2 weeks)**
- **Build:** Never sell the same seat twice. Hold a ticket for 10 minutes. Cache popular events.
  Limit how many requests one user can send.
- 📖 Caching strategies, and when to delete cached data.
- **Break it:** remove the lock, send 100 bookings at once, watch a seat get sold twice.

**Compare (2–3 days)**
- The different ways to prevent double booking.

### Frontend: points 11, 12

- TanStack Query, zustand, nuqs.
- Same theme on both sides: caching and stale data.

---

## Round 4: Background Work, Live Updates, More Databases (about 4 weeks)

### Backend

**Learn job queues alone (5 days)**
- **Build:** Send an email in the background with BullMQ.
- 📖 Why slow work shouldn't run inside the request, retries, what happens if a job runs twice.

**Learn MongoDB alone (5 days)**
- **Build:** Basic create, read, update, delete.
- 📖 How data is shaped in MongoDB, putting data inside other data vs linking to it, how
  databases grow (replication, sharding).

**Combine (2 weeks)**
- **Build:**
  - Confirmation emails.
  - Auto-cancel expired holds.
  - Notifications feed in MongoDB.
  - Stripe payments (test mode) + signed webhook.
  - Event image uploads.
  - Live ticket count with GraphQL subscriptions (graphql-ws).
- 📖 How webhooks are secured (HMAC, timestamps), polling vs WebSockets.

**Compare (2–3 days)**
- When to use Postgres vs MongoDB, now that both are in the same project.

### Frontend: points 13, 21

- Forms with react-hook-form + zod (including server errors on fields), dates and time zones.
- Both come up in this round's work: event times and GraphQL errors on forms.

---

## Round 5: Full-Stack and Going Live (about 4–5 weeks)

### Backend

**Turborepo (1 week)**
- **Build:** Turn ticket-booking into `apps/api`, `apps/web`, `packages/shared`.

**Frontend for the project (1.5 weeks)**
- **Build:** Next.js with codegen, graphql-request and TanStack Query, the same setup as work.

**Tests and logging (1 week)**
- **Build:** A few unit tests and tests against a real database. Clear errors, useful logs.
- 📖 Types of tests and which matter most, what to log and what never to log.

**Deploy (4 days)**
- **Build:** Deploy on Railway.
- 📖 **DevOps basics for a full-stack dev:** what CI/CD does, environments (dev, staging,
  production), health checks, load balancers and reverse proxies, common cloud services
  (file storage, servers, managed databases).

**System design (4 days, theory)**
- 📖 Vertical vs horizontal scaling, one app vs many services, CDNs.
- Final question: "500,000 users open the site in one minute. What do you do?"

### Frontend: points 14, 15, 18, 19, 26, 27, 28

- Tailwind, shadcn/Radix, Turborepo, the module pattern, debugging, tooling, Git workflow.
- All used in the project's frontend this round.

---

## Always on (no fixed time)

- **Frontend Stage 6** (maps, charts, calendars, others) and **points 16–17** (TanStack Table,
  i18n/RTL): learn when a work task needs them. That week, they replace the planned frontend
  point.
- **Point 29** (practice loop): happens at work naturally.

---

## Interview gaps to keep in mind

Things not fully covered by building, to add as 📖 or practice where they fit:

- Writing code **without AI**: a simple API and SQL queries by hand.
- Basic data structures and algorithms (some companies ask, some don't).
- Deeper system design than Round 5 covers.
