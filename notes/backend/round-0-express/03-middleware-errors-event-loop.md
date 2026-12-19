---
track: backend
round: 0
stage:
point:
status: todo
issue:
next:
tags:
  - topic
aliases:
  - Middleware and event loop
---

# 03 · Middleware, error handling and the event loop

> Round 0, Day 3. About 2.5 hours. You write all the code by hand.

## 1. Quick overview

**Middleware** are functions that run, in order, before your route handler. They're the way
to add the same behavior to many routes (logging, body parsing, auth later). An **error
handler** is a special middleware at the end that turns any error into one clean JSON answer.

Then the most-asked Node interview topic: the **event loop**. Node runs your JavaScript on
**one thread**, yet it serves many users at once. You'll see why, and you'll break it on
purpose to see what "blocking the event loop" really means.

**Done when:** every request is logged, every error returns clean JSON, and you can explain
(without notes) why a 5-second loop freezes all users but a 5-second `setTimeout` doesn't.

**Keep in mind while reading:**
1. What decides the order middleware runs in?
2. How does Express know that a function is an error handler?
3. While your JavaScript runs, can Node do anything else?

## 2. Study path

### - [ ] 2.1 Middleware ⏱ 45m
**Read:** [Using middleware (Express docs)](https://expressjs.com/en/guide/using-middleware.html).
Application-level and router-level only.
**Recap:** A middleware is `(req, res, next) => {}`. It must either **send a response** or
**call `next()`** to pass control on, or the request hangs. Middleware run in the order you
register them with `app.use()`. `express.json()` from Day 2 is a middleware too: it reads the
body, puts it on `req.body`, and calls `next()`. A middleware can also be put on one route
only: `app.post("/books", checkSomething, handler)`.
**Example:**
```js
app.use((req, res, next) => {
  const start = Date.now();
  res.on("finish", () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${Date.now() - start}ms`);
  });
  next();
});
```
**Do:** add this logger at the top of `server.js` (type it, don't paste), and see a line
for every request. Then move it **below** the routes. What changes, and why?

### - [ ] 2.2 Error handling ⏱ 45m
**Read:** [Error handling (Express docs)](https://expressjs.com/en/guide/error-handling.html)
**Recap:**
- An error handler has **4 arguments**: `(err, req, res, next)`. Express only treats it as an
  error handler because there are 4 of them. Register it **last**, after all routes.
- `throw` inside a handler, or `next(err)`, jumps straight to the error handler and skips the
  normal middleware.
- Express 5 also catches errors from `async` handlers (rejected promises) for you. Express 4
  didn't, which is why old tutorials wrap everything in try/catch.
- Add a "not found" middleware **after the routes and before the error handler**, to answer
  JSON 404s instead of `Cannot GET /x`.
- Never send the stack trace to the client in production. Log it on the server.

**Example:**
```js
class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

// ...routes, e.g. throw new HttpError(404, "Book not found");

app.use((req, res) => res.status(404).json({ error: "Route not found" }));

app.use((err, req, res, next) => {
  const status = err.status ?? 500;
  if (status === 500) console.error(err);
  res.status(status).json({ error: status === 500 ? "Something went wrong" : err.message });
});
```
**Do:** add `HttpError`, the 404 middleware and the error handler. Change your Day 2 routes to
`throw new HttpError(...)` instead of building error responses by hand. Test it: send broken
JSON (`{"title": }`) to `POST /books`. What status do you get now, and why?

### - [ ] 2.3 📖 The event loop ⏱ 40m
**Read:** [Don't Block the Event Loop (Node.js docs)](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop).
Read until "Blocking the Event Loop: REDOS" and skip the rest.
**Recap:**
- Your JavaScript runs on **one main thread**. Only one piece of your code runs at a time.
- Slow **I/O** (network, database, files, timers) is **not done by your code**. Node hands it
  to the operating system or to **libuv**'s small thread pool (4 threads by default, used for
  files, DNS lookups, some crypto and zlib). When the I/O finishes, its callback goes into a
  queue.
- The **event loop** is the loop that keeps taking the next ready callback from the queues and
  running it. Because handlers mostly *wait* for I/O, one thread can serve thousands of users.
  Each handler runs for a few milliseconds, then gives the thread back.
- **Blocking** = code that keeps the thread busy (a big loop, `JSON.parse` of a huge string,
  sync file reads like `fs.readFileSync`, heavy crypto). While it runs, **no other request,
  timer or callback can run at all**.
- **Non-blocking** = start the work, return right away, and continue in a callback or
  `await` later. `await` doesn't block the thread. It only pauses *this* function.
- Order detail (rarely needed): `process.nextTick` and promise callbacks (microtasks) run before
  the loop moves on to timers and I/O callbacks.

### - [ ] 2.4 Break it on purpose ⏱ 30m
**Do:** add two routes:
```js
app.get("/block", (req, res) => {
  const end = Date.now() + 5000;
  while (Date.now() < end) {} // busy for 5 seconds
  res.json({ done: "block" });
});

app.get("/wait", async (req, res) => {
  await new Promise((resolve) => setTimeout(resolve, 5000));
  res.json({ done: "wait" });
});
```
1. In terminal 1, call `/block`. Right away, in terminal 2, call `GET /books`. How long does
   `/books` take? Look at the logger times.
2. Do the same with `/wait`. How long does `/books` take now?
3. Write the answer to "why?" in "My notes", in your own words.
4. Commit: `round-0: day 3 middleware, errors, event loop`.

Real fixes for CPU-heavy work (just know the names for now): move it to a **worker thread**,
split it into small pieces, or send it to a **job queue** (BullMQ in Round 4).

## 3. In our project

- Code: `playgrounds/express-basics/src/server.js`.
- **Link to Nest (Round 1):** Nest's guards, pipes and interceptors are all built on this
  middleware chain, and Nest's "exception filters" are this error handler with more structure.
- **Link to work:** when the dashboard feels slow and the GraphQL request is "pending" for
  seconds, one possible cause on the backend is a blocked event loop: one heavy request slows
  everyone.

## 4. Common bugs

| Symptom | Where to look |
| --- | --- |
| Every request hangs after adding a middleware | It doesn't call `next()` and doesn't send a response. |
| The error handler never runs | It has 3 args instead of 4, or it's registered before the routes. |
| JSON 404 handler catches everything | It's registered **before** the routes. Order matters. |
| Logger shows nothing for some requests | Registered after a route that already answered. |
| Whole server slow when one user does something heavy | Blocking code: a sync loop, `*Sync` fs calls, a huge `JSON.parse`. |

## 5. Self-check

> [!question]- What is middleware in Express? #interview
> A function `(req, res, next)` that runs in the request pipeline before the route handler. It
> can read or change `req`/`res`, end the request with a response, or call `next()` to pass to
> the next one. They run in registration order. Used for logging, parsing, auth and CORS.

> [!question]- How does Express recognize an error-handling middleware? Where must it go?
> It has exactly 4 parameters `(err, req, res, next)`. It goes after all routes and other
> middleware, so errors from any of them reach it.

> [!question]- Is Node.js single-threaded? #interview
> Your JavaScript runs on one main thread, but Node itself isn't single-threaded: libuv has a
> thread pool for some I/O (files, DNS, crypto, zlib), and you can create worker threads.
> Network I/O uses the OS's async features. The single JS thread is why blocking it is
> dangerous.

> [!question]- What is the event loop? #interview
> The loop inside Node that waits for finished events (I/O done, timers due, etc.) and runs
> their callbacks one by one on the main thread. It lets one thread serve many requests,
> because requests spend most of their time waiting on I/O, not running JS.

> [!question]- Why does a 5-second `while` loop freeze all users, but a 5-second `setTimeout` doesn't? #interview
> The loop keeps the only JS thread busy, so the event loop can't run any other callback for 5
> seconds. `setTimeout` just registers a timer and returns. The thread is free to serve other
> requests, and the callback runs when the timer is due.

> [!question]- Name 3 things that block the event loop, and one fix for heavy CPU work.
> Long sync loops or calculations, sync APIs like `fs.readFileSync` in a request, `JSON.parse`
> or `JSON.stringify` of huge data, heavy regex, and sync crypto. Fixes: worker threads, a job
> queue with separate workers, or splitting the work into chunks.

## 6. My notes

What confused me, and how I understood it.
