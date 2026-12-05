# Money Mind

A personal expense tracker: log what you spend, see where it goes, and read clear
budgeting insights. Everything lives in the browser — no account, no backend.

## What's inside

- **Overview** — spend this month, money left, daily average, a category donut,
  daily spending bars, budget health and recent expenses.
- **Expenses** — full list with search, category filter, edit and delete, plus an
  add-expense modal.
- **Budgets** — monthly income, a total budget and per-category limits that save
  as you type.
- **Insights** — pace vs budget, month-end forecast, biggest category, largest
  single expense, your priciest weekday, small-spend leakage, savings rate,
  cumulative spend vs budget and a six-month trend.

Data is stored in `localStorage` under `moneymind.v3`. The first launch shows a
five-question setup survey that sets sensible starting budgets; after that the
ledger is empty until you add your own expenses.

## Run locally

```sh
bun install
bun run dev
```

Open the URL printed by Vite (bound to `0.0.0.0` for Cloud previews).

## Build and publish

```sh
bun run build
bun run preview
```

The build produces `dist/`; `deploy.json` serves it through the tiny
`worker/index.js` worker on Freebuff Sites.

## Files

- `index.html` — app shell, sidebar, first-run survey, add-expense modal.
- `src/app.js` — views, interactions and insight copy.
- `src/data.js` — categories, survey budgets, storage and month aggregation.
- `src/charts.js` — hand-rolled SVG donut, bar and line charts.
- `src/style.css` — design tokens, layout and responsive rules.
