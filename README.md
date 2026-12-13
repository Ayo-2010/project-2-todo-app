# Todo App

A small task manager built with **Vue 3**, **Pinia** and **Tailwind CSS**, with
tasks saved to `localStorage` so they survive a refresh.

[![Todo App homepage](docs/preview.jpg)](https://project-2-todo-app-one.vercel.app)

**Live:** https://project-2-todo-app-one.vercel.app

> Front-end only. Tasks are stored per browser in `localStorage`; there is no
> account, sync or server, so tasks do not follow you to another device.

## Screenshots

### Homepage
![Homepage](./assets/screenshots/homepage.png)

### Mobile view
![Mobile view](./assets/screenshots/mobile.png)

## The problem

Most to-do apps open with an account, a sync engine and a pricing page before you
can type one task. For a quick personal list that is more product than the job
needs.

This is the small version: type a task, mark it done, filter by active or
completed, and clear what is finished. State lives in a Pinia store and is
mirrored to `localStorage` through a `useLocalStorage` composable, so the page
resets cleanly on reload without a backend.

## Stack

Vue 3 (`<script setup>`), Vite, Pinia for state, Tailwind CSS 4 for styling, and
a `useLocalStorage` composable for persistence. Components are split into
`TodoInput`, `TodoList`, `TodoItem`, `TodoFilters` and `TodoStats`.

## What I'd do next

1. **Add editing and reordering.** A task can be added and completed but not
   renamed or moved; drag-to-reorder would make the list usable at scale.
2. **Support due dates and priorities.** Sorting by due date is the feature that
   turns a list into a planner.
3. **Add optional sync.** Keep `localStorage` as the offline default, but allow an
   account to sync across devices.
4. **Write a few component tests.** The store logic is simple enough that a small
   Vitest suite would protect it cheaply.
5. **Improve empty and error states.** Empty filters and a full storage quota are
   both currently silent.

---

## Development

```bash
npm install
npm run dev      # development server
npm run build    # production build
npm run preview  # preview the build
```
