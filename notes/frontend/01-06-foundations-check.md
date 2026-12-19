---
track: frontend
round:
stage: 1-2 - Foundations + Framework
point: 1
status: todo
issue:
next:
tags:
  - topic
aliases:
  - Points 1-6 self-check
---

# 01–06 · Foundations quick check

> Round 0, frontend day. About 2 hours. Points 1–6 of the [work roadmap](00-roadmap.md).

## 1. Quick overview

You use these every day, so **don't study them**. Answer each question out loud **before**
opening the answer. If you miss one or feel unsure, add `#review` to its title. Those become your
short study list (it shows in the dashboard's "To review" table).

**Done when:** every question is answered, and the gaps are tagged `#review`. If a point has 3 or
more `#review` tags, tell the AI. It may get a short note of its own later.

## 2. Study path

### - [ ] 2.1 Point 1 · Modern JavaScript ⏱ 15m
### - [ ] 2.2 Point 2 · TypeScript ⏱ 20m
### - [ ] 2.3 Point 3 · React basics ⏱ 15m
### - [ ] 2.4 Point 4 · Hooks in depth ⏱ 20m
### - [ ] 2.5 Point 5 · App Router ⏱ 20m
### - [ ] 2.6 Point 6 · Server vs client components ⏱ 20m
### - [ ] 2.7 Commit: `round-0: frontend points 1-6 check` ⏱ 5m

## 3. In our project

Every answer is visible somewhere in the work repo (`new-dashboard`). If an answer feels
abstract, find one place in that repo where it happens.

## 4. Common bugs

| Symptom | Where to look |
| --- | --- |
| Effect runs twice in dev | React Strict Mode does this on purpose (see Point 4). |
| "Text content does not match server-rendered HTML" | A hydration mismatch (see Point 6). |
| `params.id` is undefined in a page | In Next 15+, `params` is a Promise. Use `await params`. |

## 5. Self-check

### Point 1 · Modern JavaScript

> [!question]- `Promise.all` vs `Promise.allSettled` vs `Promise.race` vs `Promise.any`? #interview
> `all`: waits for all, and fails as soon as one fails. `allSettled`: waits for all, never fails,
> and gives the status of each. `race`: settles with the first to settle (success or fail).
> `any`: the first **success**, and fails only if all fail.

> [!question]- What does an `async` function return? What happens if you forget `await`?
> It always returns a Promise. Without `await` you get the Promise, not the value. Errors
> inside it are not caught by your `try/catch` and become an "unhandled rejection".

> [!question]- Does `{ ...obj }` copy nested objects? #interview
> No. It's a **shallow** copy. Nested objects are still shared, so changing `copy.address.city`
> also changes the original. Use `structuredClone(obj)` for a deep copy.

> [!question]- `map` vs `forEach`?
> `map` returns a new array of the results. `forEach` returns `undefined` and is only for side
> effects. In JSX you need `map`, because you need the returned array.

> [!question]- Named vs default export?
> A file can have many named exports (`export const x`, imported as `{ x }` with the same name)
> and one default export (imported with any name). Named exports are easier to refactor and
> search.

### Point 2 · TypeScript

> [!question]- `type` vs `interface`? #interview
> Both describe object shapes. `interface` can be extended and **merged** (declaring it twice
> adds fields). `type` can also describe unions, tuples and mapped types. Most teams use either,
> but stay consistent.

> [!question]- `unknown` vs `any`? #interview
> `any` turns type checking off. `unknown` means "could be anything, but you must check it before
> use" (narrowing). Use `unknown` for untrusted data, like `JSON.parse` results or a `catch` error.

> [!question]- What is narrowing? Give 3 ways.
> Making a wide type more specific inside a branch: `typeof x === "string"`, `"field" in obj`,
> `x instanceof Date`, or checking a shared literal field (a **discriminated union**,
> `if (result.type === "error")`).

> [!question]- What does a generic do? Example?
> It lets a function or type work with many types while keeping the link between them.
> `function first<T>(items: T[]): T | undefined` returns a `string` for a `string[]` and a
> `Book` for a `Book[]`.

> [!question]- `Pick`, `Omit`, `Partial`?
> `Pick<User, "id" | "name">` keeps only those keys. `Omit<User, "password">` removes keys.
> `Partial<User>` makes every key optional (useful for PATCH-like updates).

### Point 3 · React basics

> [!question]- Why do list items need a `key`? Why is the index a bad key? #interview
> React uses keys to match items between renders. With the index as key, removing or
> reordering items makes React reuse the wrong component, so state (input text, checkboxes)
> moves to the wrong row. Use a stable id.

> [!question]- Controlled vs uncontrolled input?
> Controlled: React state holds the value (`value` + `onChange`). Uncontrolled: the DOM holds it,
> and you read it with a ref when needed. react-hook-form is mostly uncontrolled, which is why
> it re-renders less.

> [!question]- What causes a component to re-render? #interview
> Its state changes, its parent re-renders, or a context it uses changes. Props changing is
> part of "the parent re-rendered", because by default children re-render even when their
> props are the same (unless they're memoized).

> [!question]- Why use `setCount(c => c + 1)` instead of `setCount(count + 1)`?
> State updates are batched, and `count` is the value from this render. Calling
> `setCount(count + 1)` twice adds only 1. The function form always uses the latest value.

### Point 4 · Hooks in depth

> [!question]- What is the `useEffect` cleanup for? When does it run? #interview
> To undo what the effect set up (unsubscribe, clear a timer, abort a fetch). It runs before the
> effect runs again (when a dependency changed) and when the component unmounts.

> [!question]- Why does my effect run twice in development?
> React Strict Mode mounts, unmounts and mounts again in dev, to show effects that are missing
> a cleanup. This doesn't happen in production.

> [!question]- `useMemo` vs `useCallback`? When are they not worth it? #interview
> `useMemo` caches a computed **value**. `useCallback` caches a **function**. Both only help when
> the calculation is expensive, or when the result goes to a memoized child or into another hook's
> deps. Otherwise they just add noise and their own cost.

> [!question]- `useRef` vs `useState`?
> Both keep a value between renders. Changing `ref.current` does **not** re-render, and changing
> state does. Refs are for DOM elements and values the UI doesn't show (timer ids, the previous
> value).

> [!question]- What are the rules of hooks, and why do they exist?
> Call hooks only at the top level (not inside if/loops) and only from components or custom
> hooks. React finds each hook's state by **call order**, so the order must be the same on
> every render.

### Point 5 · Next.js App Router

> [!question]- `layout.tsx` vs `page.tsx`? What happens to the layout on navigation? #interview
> `page` is the unique content of a route. `layout` wraps all pages under it, and **stays mounted**
> when you move between them (its state is kept, and it doesn't re-render).

> [!question]- What is a route group like `(app)`?
> A folder in parentheses is not part of the URL. It's used to group routes and give them their
> own layout (e.g. `(auth)` without the sidebar, `(app)` with it).

> [!question]- How do you read `[id]` in a page in Next 15/16?
> `params` is a **Promise**: `const { id } = await params` in a server component (or `use(params)`
> in a client component).

> [!question]- What are `loading.tsx` and `error.tsx`?
> `loading.tsx` is shown right away while the segment loads (it wraps the page in Suspense, which
> streams the page). `error.tsx` catches errors in that segment. It must be a client component,
> and it gets a `reset` function.

### Point 6 · Server vs client components

> [!question]- What does `"use client"` actually mean? #interview
> It marks a **boundary**: this file and everything it imports are sent to the browser and can
> use state, effects and browser APIs. Files without it are server components by default. It
> does **not** mean "only runs on the client": client components are still rendered to HTML on
> the server first.

> [!question]- What can a server component do that a client component can't, and the other way around? #interview
> Server: be `async`, read the database or secrets directly, and keep its code out of the browser
> bundle. Client: use state, effects, event handlers, context and `window`.

> [!question]- What is hydration? What causes a hydration mismatch? #interview
> The browser gets server HTML, then React attaches event handlers and state to it. A mismatch
> happens when the first client render differs from the server HTML: `Date.now()`, `Math.random()`,
> `window` checks, or locale or time zone formatting that differs between server and browser.

> [!question]- Can a client component render a server component?
> It can't import one, but it can receive one as `children` (or another prop) from a server
> parent. Props passed from server to client must be serializable (no functions, except Server
> Actions).

## 6. My notes

Gaps I found, and what surprised me.
