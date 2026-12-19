---
track: backend
round: 0
point:
status: todo
issue:
next:
tags:
  - topic
aliases:
  - First server
---

# 01 · HTTP from the server side + first Express server

> Round 0, Day 1. About 2 hours. You write all the code by hand. The AI only reviews it.

## 1. Quick overview

Until now you have been the one **sending** requests (`fetch`, graphql-request). Today you
write the program that **receives** them. A server is just a program that listens on a
**port**, reads each request (method, path, headers, body), and sends back a response (status,
headers, body).

Node can do this alone with its `http` module, but you'd have to parse URLs, pick handlers,
and read bodies by hand. **Express** is a small library on top of `http` that does that
plumbing. NestJS (Round 1) is built on top of Express, so what you learn here is what Nest does
under the hood.

**Done when:** you can start a server, call it with curl or Postman, and explain each line of
your code. You can also say what Express adds on top of `node:http`.

**Keep in mind while reading:**
1. What exactly arrives at the server when the browser calls `fetch()`?
2. What does Express add on top of Node's `http` module?
3. Why can one Node process answer many users at the same time? (Answered on Day 3.)

## 2. Study path

### - [ ] 2.1 The request journey, now from the server side ⏱ 20m
**Read:** your own note [07a · Network basics](../../frontend/round-2-auth-session/07a-network-http-basics.md),
sections 4.2 and 4.3 only (you studied them already, so just re-read them).
**Recap:** The request is plain text over a TCP connection:

```
POST /books?draft=true HTTP/1.1      ← method, path + query, version
Host: localhost:3000                 ← headers
Content-Type: application/json

{"title":"Dune"}                     ← body
```

The server reads it, picks code to run based on **method + path** (this is called
**routing**), and writes back `HTTP/1.1 201 Created`, headers, and a body. The connection can
stay open for the next request (keep-alive). Everything else (frameworks, GraphQL) is built on
this.

### - [ ] 2.2 A server with only `node:http` ⏱ 30m
**Read:** [Anatomy of an HTTP Transaction (Node.js docs)](https://nodejs.org/en/learn/modules/anatomy-of-an-http-transaction)
**Recap:** `http.createServer(handler)` calls your handler once per request with `req` (a
readable stream) and `res` (a writable stream). You check `req.method` and `req.url` yourself,
collect the body chunk by chunk yourself, and must call `res.end()`, or the client waits
forever. This is the "manual" way. Express hides all of it.
**Example:**
```js
import http from "node:http";

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/hello") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ message: "hi" }));
    return;
  }
  res.writeHead(404, { "Content-Type": "text/plain" });
  res.end("Not found");
});

server.listen(3000, () => console.log("http://localhost:3000"));
```
**Do:** in `playgrounds/express-basics/src/raw-http.js`, write a server with `GET /ping` that
returns `{ "ok": true }` and a 404 for everything else. Call it with
`curl -i http://localhost:3000/ping` and read every line of the output.

### - [ ] 2.3 First Express server ⏱ 45m
**Read:** [Basic routing (Express docs)](https://expressjs.com/en/starter/basic-routing.html)
**Recap:** `const app = express()` creates the app. `app.get(path, handler)` registers a
**route**: a method plus a path. The handler gets `req` and `res`, which are Node's objects with
helpers added: `res.json(obj)` sets `Content-Type: application/json` and sends the body,
`res.status(201)` sets the status, `res.send()` sends text. If no route matches, Express answers
`404 Cannot GET /x` by itself. `app.listen(port)` starts the `http` server for you.
We use **Express 5** (the current version). It is what `npm install express` gives you.
**Example:**
```js
import express from "express";

const app = express();

app.get("/hello", (req, res) => {
  res.json({ message: "hi" });
});

app.listen(3000, () => console.log("http://localhost:3000"));
```
**Do:** in `playgrounds/express-basics/src/server.js`, rebuild `/ping` with Express, and add
`GET /time` that returns the current time as JSON. Run it with `node --watch src/server.js`, so
it restarts on save. Compare the two files: which lines did Express remove?

### - [ ] 2.4 Explain and commit ⏱ 15m
**Do:** explain in your own words (in "My notes" below) what happens from `curl` to the JSON
you see. Then commit: `round-0: day 1 first express server`.

## 3. In our project

- Code: `playgrounds/express-basics/` (see its README for setup).
- **Link to work:** the Next.js route handlers you know (`app/api/graphql/route.ts`) are tiny
  servers like this one: receive a request, return a `Response`. The real backend that your
  `/api/graphql` route forwards to is a bigger version of what you start building today.

## 4. Common bugs

| Symptom | Where to look |
| --- | --- |
| `Error: listen EADDRINUSE :::3000` | Another server (an old run, or a Next dev server) uses the port. Stop it, or use another port. |
| curl waits forever, no response | The handler never calls `res.end()` / `res.json()` / `res.send()`. |
| `Cannot GET /x` | No route matches that method + path. Check the method (GET vs POST) and spelling. |
| `SyntaxError: Cannot use import statement outside a module` | `package.json` is missing `"type": "module"`. |
| Code changes don't apply | Run with `node --watch`, or restart the server. |
| In PowerShell, `curl` prints strange objects | PowerShell 5.1 maps `curl` to `Invoke-WebRequest`. Use `curl.exe`, Git Bash, or Postman. |

## 5. Self-check

> [!question]- What is a port, and why does the server need one? #interview
> A port is a number that tells the operating system which program on the machine should get
> incoming network traffic. One machine has one IP address but many programs, so the server
> "listens" on a port (e.g. 3000) and the OS hands it every connection made to that port.
> HTTP uses 80 by default and HTTPS uses 443.

> [!question]- What does Express add on top of Node's `http` module? #interview
> Routing (method + path → handler), path params like `/books/:id`, a parsed query object,
> body parsers (`express.json()`), the middleware chain, error handling, and response helpers
> (`res.json`, `res.status`). The server underneath is still Node's `http` server.

> [!question]- Which parts of a request decide which route handler runs?
> The **method** and the **path**. Query strings, headers and the body don't take part in
> routing. You read them inside the handler.

> [!question]- What happens if a handler never sends a response?
> Nothing is sent, so the client keeps waiting until its own timeout. The server doesn't throw
> an error. This is one of the most common beginner bugs.

## 6. My notes

What confused me, and how I understood it.
