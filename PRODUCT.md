# Popular Pages — Product truth

> Inferred from the code and copy (no user interview). Checked against the portfolio card claims review
> (`portfolio-site-web/docs/audits/CARD-CLAIMS-REVIEW-2026-10.md`, row `popular-pages`, evidence Prototype) on
> 2026-10-23.

## What it is

A client-only demo of a "popular pages" board over hard-coded sample traffic for four routes.

## Who it is for

A portfolio visitor who wants to see how a small route-performance board reads.

## What works today

1. Pick a read window (24H, 7D, 30D); each has its own authored sample.
2. The board ranks routes busiest first and computes the total, the top route and its share of the window; bars are
   scaled to the busiest route. Movement and status are authored per window.
3. `/api/mcp` answers JSON-RPC with `get_board` and `get_route` over the same sample (marked `sample: true`).
4. Front-end and server errors go to Sentry (errors only, personal data stripped) when `NEXT_PUBLIC_SENTRY_DSN` is set.

## What does not work (and must not be claimed)

- No page-view aggregation, trending widget, category breakdown or use across 100+ projects (claims removed from the
  portfolio card in the 2026-10 review). The UI says "SAMPLE TRAFFIC" and "NO LIVE CONNECTION".
- No storage, account or analytics of any kind (Vercel Analytics and Speed Insights were removed 2026-11-19).

## Live URL and deploy state

- Live: https://popular-pages.bookchaowalit.com (HTTP 200 on 2026-10-23).
- The Vercel project `bookchaowalit-popular-pages-frontend` is Git-linked to this repository (production branch `main`), so a push to `main` starts a production deploy (production updates once the build succeeds) (verified 2026-11-28 via the Vercel API). Production was at commit 1302577 (main HEAD, deployed via Vercel Git) on that date.
  `NEXT_PUBLIC_SENTRY_DSN` is already set on the Vercel project (Sentry project
  `marketing-popular-pages-web`, org `personal-yu0`).

## Boundaries

- Browser-only apart from the stateless `/api/mcp` route.
