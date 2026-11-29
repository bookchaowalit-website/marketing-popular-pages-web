# Popular Pages

A route board over authored sample traffic: four portfolio routes with visits, movement and a status, for three read
windows (24H, 7D, 30D). Switching the window switches the sample; total, top route, its share and the bar widths are
computed from it. No analytics source is connected.

Live: https://popular-pages.bookchaowalit.com (Vercel Git deploy: a push to `main` starts a deploy; see `PRODUCT.md`).

## What it does not do

- No page-view collection or aggregation, no trending widget, no category breakdown, no cross-project tracking.
- Every number is sample data written in `lib/popular-pages.ts`.

## Run

```bash
npm ci
npm run dev
```

## Checks

```bash
npm test           # Vitest: board arithmetic, MCP route, mounted board (happy-dom), site/robots/sitemap, redirect, Sentry
npm run lint
npm run typecheck
npm run build
```

CI (`.github/workflows/ci.yml`) runs the shared Node workflow (with a line-coverage gate) and the shared security
scan on every push and PR to `main`.

## Code map

- `lib/popular-pages.ts`: sample per window plus `rankRoutes`, `totalVisits`, `shareOfTotal`, `relativeShare`,
  `formatMovement` and `boardSummary` (used by the page and the MCP route).
- `app/api/mcp/route.ts`: stateless JSON-RPC endpoint with `get_board` and `get_route` over that sample.
- `lib/sentry.ts` + `instrumentation*.ts`: error reporting to Sentry, errors only, personal data stripped; off when
  `NEXT_PUBLIC_SENTRY_DSN` is unset.
- `/more-projects` is a permanent (308) redirect to https://bookchaowalit.com/ (`next.config.ts`); the footer links there too.
- `lib/site.ts` + `app/robots.ts` + `app/sitemap.ts`: canonical origin https://popular-pages.bookchaowalit.com (override with `NEXT_PUBLIC_SITE_URL`, an origin only: there is no basePath, so a path is refused).
- `app/dashboard-shell.css`, `components/dashboard-shell.tsx`, `components/dashboard-chart.tsx`: the shared Dashboard shell, copied in (see `DASHBOARD.md`); `components/popular-board.tsx` is the page.
