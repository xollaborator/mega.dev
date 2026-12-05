# mega.dev

Support-knowledge-base project for the MEGA.dev course (SvelteKit static site + kb export).

## Layout
- `src/routes/` — SvelteKit source (mdsvex pages, e.g. `src/routes/kb/`)
- `site/` — built static output (`vite build`), do not edit by hand
- `kb/`, `kb-export.zip` — knowledge-base export artifacts
- `lesson.md`-style lesson files live in their own challenge dirs (`s01e02/` etc.)

## Commands
- Dev: `npm run dev` — Build: `npm run build` — Preview: `npm run preview`

## Context (where answers already live)
- `src/lib/kb/` — the desk's logic: `causes.ts`, `dedupe-cases.ts`, `staleness.ts`. Pages render their numbers from it.
- `src/routes/kb/decisions/` — one page per decision; `src/routes/kb/incidents/<id>/` — one per incident.
- `~/projects/kb/projects/mega/week-*/sNNENN/lesson.md` — course lesson text, with figures.

## Discovery
- Before any Challenge page, ticket or kb page: read `skill://mega-dev-challenge-deliverables`.
- Any count or split of reports: run it with the `src/lib/kb/` modules. Never count by reading.

## Conventions
- Node/ESM (`"type": "module"`), Svelte 5, strict typing where used.
- Commits: short imperative subject, lowercase, no scope prefix (see `git log`).
- Never edit files under `site/` directly; rebuild instead.
- Do not commit secrets, tokens, or challenge tickets.
- `vite build` writes `build/` (ignored). The published copy is `site/`: after an edit under `src/`, rebuild and replace `site/` with `build/`, and commit it with that edit.

## Agent notes
- Shared checkout: parallel subagents must own disjoint files.
- Stage files by name, never `git add -A`: untracked local folders (`screens/`, challenge dirs) stay out of the repo.
- Knowledge-base page structure and ticket conventions live in prior challenge work under `src/routes/kb/`.
