# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault — an online platform for playing games and competing for high scores. Uses spec-driven design via `/spec` and `/spec-impl` skills.

## Commands

```bash
npm run dev        # start dev server at http://localhost:3000 (Turbopack by default)
npm run build      # production build (Turbopack by default)
npm run start      # start production server
npm run lint       # run ESLint
```

To use Webpack instead of Turbopack: append `--webpack` to `dev` or `build`.

## Skills

Always use /frontend-design to design IU.

## Architecture

- **Next.js 16** with the **App Router** (`app/` directory). No `pages/` router.
- **React 19** — Server Components by default; add `'use client'` only when state, event handlers, lifecycle hooks, or browser APIs are needed.
- **Tailwind CSS v4** — configured via `@import "tailwindcss"` in `globals.css` using the new `@theme inline` block (not `tailwind.config.js`).
- **TypeScript** with path alias `@/*` mapping to the repo root.
- Import alias: `@/` resolves to the project root (configured in `tsconfig.json`).

## Next.js 16 Breaking Changes to Know

- **Async Request APIs** — `cookies()`, `headers()`, `draftMode()`, `params`, and `searchParams` are **async only**. Always `await` them.

  ```tsx
  export default async function Page(props: PageProps<'/blog/[slug]'>) {
    const { slug } = await props.params   // must await
  }
  ```

  Run `npx next typegen` to generate `PageProps`, `LayoutProps`, and `RouteContext` helpers.

- **`next build` no longer runs the linter** — run `npm run lint` separately.
- **Turbopack is the default bundler** — `experimental.turbopack` moved to top-level `turbopack` in `next.config.ts`.
- Sass `~` tilde imports are not supported by Turbopack; use bare `node_modules` paths instead.
- `middleware` convention is deprecated — use `proxy` instead.

## ESLint

Config is in `eslint.config.mjs` (flat config format). Extends `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`.

## Relevant Docs

Before writing code that touches routing, data fetching, caching, or server/client boundaries, check `node_modules/next/dist/docs/` for the authoritative API reference for this exact version.
