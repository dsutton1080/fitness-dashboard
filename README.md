# fitness-dashboard

A personal training dashboard that combines running and cycling data from
**Strava** with sleep and recovery data from an **Oura ring**, so training load
and recovery can be read side by side on one page.

## Features

- **Daily stats**: Oura readiness score, steps and sleep score.
- **30-day trends**: readiness, sleep score and HRV over the last month.
- **Training load vs. recovery**: Strava suffer score (bars) plotted against
  Oura readiness and HRV (lines) on a dual-axis chart.
- **Readiness contributors**: the factors Oura uses to build the readiness score.
- **Run totals**: year-to-date and all-time distance and run count.
- **Weekly mileage**: the last 12 weeks of running volume.
- **Recent activities**: distance, time, pace, average heart rate and effort,
  with a detail drawer showing heart-rate and elevation over the course of the
  activity.
- **Miles / kilometers** toggle.

## Stack

| | |
|---|---|
| Framework | React 19 + Vite |
| Language | TypeScript |
| Styling | Tailwind CSS v4, Catalyst UI components (Headless UI) |
| Data fetching | TanStack Query |
| Charts | Recharts |
| Dates | date-fns |
| Hosting | Coolify (self-hosted) |

## Project structure

```
src/
  api/          Strava and Oura fetchers (mock data in dev, /api proxy otherwise)
  hooks/        useStrava, useOura, useCombinedLoad (merges the two sources)
  components/
    cards/      Dashboard cards (trends, load vs recovery, mileage, activities)
    layout/     App shell, header, footer
  lib/          Date, formatting, polyline and HR-zone helpers
  mocks/        Sample Strava and Oura API responses
  pages/        Dashboard
  types/        Strava and Oura response types
```

## Running locally

Requires Node 22.13+ and pnpm.

```bash
pnpm install
pnpm dev
```

In development the app loads the sample responses in `src/mocks/`, so it runs
without any API credentials. Set `VITE_USE_PROXY=true` to call the real APIs
instead: the app expects a server-side proxy at `/api/strava/*` and
`/api/oura/*` that adds the OAuth tokens, so tokens never reach the browser.

Other scripts: `pnpm build`, `pnpm lint`, `pnpm preview`.

## Status

The UI is complete against mock data. Next up is the token-holding proxy for
live Strava and Oura data.

AI tools used on this project are listed in [AI-NOTES.md](AI-NOTES.md).
