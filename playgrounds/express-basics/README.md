# express-basics (Round 0)

A tiny Express API: routes, request data, validation, a logger, an error handler.
All code here is written by hand. The tasks and theory are in the notes:
`notes/backend/round-0-express/01` → `03`.

## Setup (Day 1, you run these)

```bash
cd playgrounds/express-basics
npm init -y
npm pkg set type=module        # use import/export
npm install express            # Express 5
mkdir src
```

Run while coding (restarts on save):

```bash
node --watch src/server.js
```

Plain JavaScript on purpose: no TypeScript setup this week, only one new tool (Express).
TypeScript comes back with NestJS in Round 1.

## Calling the API

- **Git Bash:** `curl -i http://localhost:3000/books`
- **POST with JSON (Git Bash):**
  `curl -i -X POST http://localhost:3000/books -H "Content-Type: application/json" -d '{"title":"Dune","author":"Herbert","year":1965}'`
- **PowerShell:** use `curl.exe`, not `curl` (that's an alias for `Invoke-WebRequest`). Quoting
  JSON is painful, so use Git Bash or Postman.
- **Postman:** fine too. Same requests, with a UI.

`-i` prints the status line and the headers. Always read them, not only the body.

## Files (by the end of Day 3)

```
src/
├── raw-http.js   ← Day 1: the same idea without Express
└── server.js     ← Day 1–3: the Express app
```
