# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault: online platform to play games and compete for the highest score. Currently still the `create-next-app` scaffold (`app/layout.tsx`, `app/page.tsx`); no game, score or backend code exists yet.

## Commands

```bash
npm run dev        # dev server, http://localhost:3000
npm run build      # production build, includes type checking
npm run lint       # ESLint (flat config)
npx tsc --noEmit   # type check only
```

No test runner is configured.

## Spec-driven workflow

Features are built from specs, using the `/spec` and `/spec-impl` skills (install: `npx skills@latest add Klerith/fernando-skills`). Both are user-invoked only.

1. `/spec <description>` writes `specs/NN-slug.md` in `Draft` state, without touching code. The first run also creates `specs/.spec-config.yml` (branch and per-step commit flags).
2. The user, never the agent, changes the state to `Approved`.
3. `/spec-impl NN-slug` refuses any spec that is not approved, works on branch `spec-NN-slug`, and pauses after each step for review.

Implement what the spec says; changes of mind go into the spec first.

## Architecture

Next.js 16 App Router, React 19, strict TypeScript, Tailwind CSS 4. There is no `src/` directory; `@/*` maps to the repo root.

`next.config.ts` enables settings that change how code must be written:

- **`cacheComponents`**: data fetching is dynamic by default; cache explicitly with `use cache`, `cacheLife` and `cacheTag`. Do not export `runtime` from route segments.
- **Client navigation keeps state**: with `cacheComponents`, recently visited routes are hidden with `<Activity>` rather than unmounted. State survives, while effects are cleaned up on hide and re-run on show. Game loops, timers, audio and input listeners need proper effect cleanup and must handle resuming with old state.
- **`partialPrefetching`**: links prefetch only a shared App Shell per route; content depending on `params`/`searchParams` resolves after navigation unless the link sets `prefetch={true}`.
- **Tailwind runs as a Turbopack loader** (`@tailwindcss/turbopack` in `turbopack.rules`), so there is no PostCSS config. There is no `tailwind.config` either: theme tokens live in `@theme inline` in `app/globals.css`, backed by CSS variables that switch on `prefers-color-scheme`.

Relevant docs, under `node_modules/next/dist/docs/app/`: `getting-started/caching.md`, `guides/preserving-ui-state.md`, `api-reference/config/next-config-js/`.
