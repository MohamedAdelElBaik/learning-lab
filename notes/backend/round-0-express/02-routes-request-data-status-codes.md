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
  - Routes and status codes
---

# 02 · Routes, request data, validation and status codes

> Round 0, Day 2. About 2.5 hours. You write all the code by hand.

## 1. Quick overview

Today you build a small **REST API** for `books`, with data kept in memory (an array, so no
database yet). REST means using URLs for **resources** (`/books`, `/books/42`) and HTTP
**methods** for actions (GET reads, POST creates, PATCH updates, DELETE removes). Each answer
uses the right **status code**.

You also check (**validate**) every input. The server can never trust the client: anyone can
send any request with curl, so the frontend's zod checks are not enough. The server must check
again.

Round 1 rebuilds this same books API in NestJS, so you'll be able to compare Express and Nest
side by side.

**Done when:** your books API passes the checks in section 2.4, and you can say for any request
which status code it should return, and why.

**Keep in mind while reading:**
1. When does data come from `req.params`, `req.query`, or `req.body`?
2. Why is it 201 for a create, 204 for a delete, and 404 for a missing book?
3. What should the server answer when the input is wrong, and how should the error look?

## 2. Study path

### - [ ] 2.1 Methods and status codes, from the server side ⏱ 30m
**Read:** your note [07a · Network basics](../../frontend/round-2-auth-session/07a-network-http-basics.md),
sections 4.4 and 4.5 (methods, status codes). This time read them as the one who **chooses**
the code.
**Recap:** The codes you'll use most:

| Situation | Status |
| --- | --- |
| Read OK, update OK | `200 OK` |
| Created something | `201 Created` (+ the new item in the body) |
| Done, nothing to return (delete) | `204 No Content` |
| Bad input (missing field, wrong type) | `400 Bad Request` |
| Not logged in / logged in but not allowed | `401` / `403` (Round 2) |
| The item doesn't exist | `404 Not Found` |
| Conflict with the current state (duplicate) | `409 Conflict` |
| Bug on the server | `500 Internal Server Error` |

**Idempotent** means that sending the same request twice gives the same result as sending it
once. GET, PUT and DELETE are idempotent. POST is not, because two POSTs create two books.
PATCH usually isn't either. Interviewers like this word.

### - [ ] 2.2 Params, query and body ⏱ 45m
**Read:** [Routing (Express docs)](https://expressjs.com/en/guide/routing.html). Stop at
"app.route()".
**Recap:**
- `req.params`: parts of the **path**. Route `/books/:id`, URL `/books/7` → `req.params.id === "7"`.
  Always a **string**, so convert it with `Number()`.
- `req.query`: the part after `?`. `/books?author=Herbert&limit=5` → `{ author: "Herbert", limit: "5" }`.
  Also strings. It's used for filtering, sorting and paging.
- `req.body`: the request body. It's **`undefined` until you add `app.use(express.json())`**,
  which reads the JSON body and parses it. Only for POST/PUT/PATCH.

Rule of thumb: the path says **which** resource, the query says **how to list** it, and the
body says **what to save**.
**Example:**
```js
app.use(express.json());

app.get("/books/:id", (req, res) => {
  const id = Number(req.params.id);
  const book = books.find((b) => b.id === id);
  if (!book) return res.status(404).json({ error: "Book not found" });
  res.json(book);
});
```

### - [ ] 2.3 Validation by hand ⏱ 30m
**Read:** nothing new. This chunk is practice.
**Recap:** Check inputs **before** using them: required fields, types (`typeof title ===
"string"`), limits (non-empty, `year` between 0 and the current year). If anything is wrong,
return `400` with an error body the frontend can show, and don't touch the data. Keep one
error shape for the whole API, for example:

```json
{ "error": "Validation failed", "details": { "title": "Title is required" } }
```

We write this by hand today, so you see what libraries automate later. At work zod does it on
the frontend. In Nest, **pipes** + `class-validator` do it (Round 1). It's the same idea.

### - [ ] 2.4 Build the books API ⏱ 1h
**Do:** in `playgrounds/express-basics/src/server.js`, keep `books` in an array (start with 2–3
books: `{ id, title, author, year }`) and add:

- [ ] `GET /books`: optional `?author=` filter and `?limit=`.
- [ ] `GET /books/:id`: `404` if missing, `400` if the id is not a number.
- [ ] `POST /books`: validate, then answer `201` with the new book.
- [ ] `PATCH /books/:id`: update only the fields sent, and validate them.
- [ ] `DELETE /books/:id`: answer `204`, or `404` if missing.

Test each one with curl or Postman, both good and bad input. Then commit:
`round-0: day 2 books api`.

## 3. In our project

- Code: `playgrounds/express-basics/src/server.js`.
- **Link to work:** at work you call one endpoint (`POST /graphql`), and errors come back
  inside the body with status 200. REST is different: many URLs, and the status code carries
  the meaning. Knowing both is what lets you answer "REST vs GraphQL" in Round 1.
- `PATCH` vs `PUT`: PUT replaces the whole book, PATCH changes only the fields sent.
  Most real APIs use PATCH for edits.

## 4. Common bugs

| Symptom | Where to look |
| --- | --- |
| `req.body` is `undefined` | Missing `app.use(express.json())`, or the client didn't send `Content-Type: application/json`. |
| `books.find(b => b.id === req.params.id)` never finds anything | `params` are strings and ids are numbers. Use `Number(req.params.id)`. |
| `Cannot set headers after they are sent to the client` | Two responses for one request. Add `return` before `res.status(...).json(...)` in early exits. |
| Malformed JSON gives an HTML error page | `express.json()` throws a 400 error. Day 3's error handler turns it into JSON. |
| PowerShell curl fails with JSON bodies | The quoting rules are different. Use Git Bash or Postman. |

## 5. Self-check

> [!question]- What's the difference between `req.params`, `req.query` and `req.body`? #interview
> Params are named parts of the path (`/books/:id`) and identify the resource. Query is the part
> after `?`, used to filter, sort and page lists. Body is the data sent with POST/PUT/PATCH,
> parsed by `express.json()`. Params and query are always strings.

> [!question]- What does idempotent mean? Which methods are idempotent? #interview
> Sending the request many times leaves the server in the same state as sending it once. GET,
> HEAD, PUT and DELETE are idempotent. POST is not (each call creates a new item). This matters
> for retries: a client can safely retry an idempotent request after a timeout.

> [!question]- PUT vs PATCH? #interview
> PUT replaces the whole resource with the body sent (missing fields are lost). PATCH changes
> only the fields sent.

> [!question]- Why validate on the server if the frontend already validates? #interview
> The frontend check is for user experience only. Anyone can skip it and call the API directly
> (curl, Postman, a script). The server is the only place you control, so it must reject bad
> data itself.

> [!question]- Which status for: a create, a delete, a missing item, a missing required field?
> 201 Created, 204 No Content, 404 Not Found, 400 Bad Request.

## 6. My notes

What confused me, and how I understood it.
