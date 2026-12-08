# Ascent

**Every skill is a mountain. Climb it one camp at a time.**

## What Ascent is

Ascent is a private, invite-only app for tracking what you're learning. Each goal is a route (a book, language, skill, course, paper or habit), and you climb it from Base Camp through Camp 1, 2 and 3 to the Summit. Progress comes from what you actually do: milestones ticked, study time logged, pages read, habit check-ins and flashcard reviews. Notes and spaced-repetition cards live with each route, and Insights shows how the climb is going over time.

## Screenshots

<p>
  <img src="docs/screenshots/route.jpg" width="250" alt="Ascent: a route at Camp 3 with time and milestones" />
  <img src="docs/screenshots/review.jpg" width="250" alt="Ascent: flashcard review with Again, Hard, Good and Easy" />
  <img src="docs/screenshots/summit.jpg" width="250" alt="Ascent: route reaching the summit, asking to mark it summited" />
</p>

## How I built this

I designed Ascent end to end: the product, the screens, the data model and the privacy rules. I built it with Lovable's AI agent, which wrote most of the code, so most commits show `gpt-engineer-app[bot]` as the author. My job was the part an AI builder can't do alone:

- **Spec and product decisions:** what the app does, for whom, and what it must never do.
- **Engineering rules:** the architecture rules in `AGENTS.md` and `src/components/app/AGENTS.md`, which every change has to follow.
- **Quality:** 231 automated tests across 39 test files (Vitest), and row-level security so each account only ever sees its own data.

Live app (invite-only): https://ascenthigher.lovable.app

## Access

Ascent is invite-only. Public sign-up is disabled. The owner manages invites from **Settings > Access** (owner account only), and only invited emails can create an account. The owner role comes from a server secret, never from being the first account.

## Stack

- TanStack Start + React, Tailwind CSS
- Lovable Cloud (Supabase: auth, Postgres with row-level security)
- Installable PWA with offline support, an offline write queue and web push habit reminders

## Data

Each account's data is isolated with row-level security, including from the owner. Routes can be archived (hidden, data kept) or deleted with an undo window before they're permanently removed. Backup export and import are available in **Settings**.

## Development

    bun install      # or npm install
    bun run dev      # or npm run dev - start the dev server
    bun run test     # or npm run test - run the full test suite (vitest)
    bun run lint     # or npm run lint

## Architecture rules

Before making any change, read the architecture rules in AGENTS.md, plus src/components/app/AGENTS.md before touching components. In particular: accounts are created only through the registerAccount server function, nothing writes to the database from render or effects, summits need explicit user confirmation, and every query excludes soft-deleted routes.
