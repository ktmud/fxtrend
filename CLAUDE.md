# fxtrend

Static site (Vite + React + TypeScript) showing exchange rates adjusted for each country's inflation.
Published to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`. Nothing runs on a schedule:
the data is refreshed by hand, normally from a Claude Code session, using the procedure below.

## Updating the site

When asked to "update the site" or "refresh the data":

1. **Start from the latest `main`** on a new branch.
2. **Refresh the data:** `npm run data`.
   - Exchange rates (`public/data/fx/<CODE>.json`) gain only the days since each file's last date, from
     Frankfurter v2. The script prints `No rates for: ...` for any currency that failed. Rerun it once; if a
     currency keeps failing, leave it and mention it in the report.
   - Inflation (`src/data/inflation.json`) comes from the IMF through `curl` (the IMF rejects Node's HTTP client).
     The file is only rewritten when the numbers changed. The IMF publishes in April and October, with updates in
     January and July.
3. **Write explanations for new chart notes:**
   - Run `npm run explain -- --prepare=<scratchpad>/work.json`. The work file lists every flagged event that has no
     note yet, with an excerpt from the currency's English Wikipedia article.
   - Fill in each event's `answer` **following the file's `instructions` exactly**:
     - Use only the excerpt, never your own knowledge.
     - Copy the `quote` word for word.
     - Set `found: false` when the excerpt doesn't clearly explain the event.
     - Leave `answer: null` to skip an event; it will come up again next time.
   - Run `npm run explain -- --apply=<scratchpad>/work.json`. It discards any answer whose quote isn't in the
     excerpt and writes `public/data/events/`. Report how many it discarded.
   - Wikipedia rate-limits shared IP addresses. If it answers 429, wait a few minutes before retrying; never loop.
4. **Check:** `npm test && npm run build`, then open the app (`npm run dev`) on a currency with new data or notes.
   Make sure the charts still draw and new notes read sensibly.
5. **Commit** with a message like `Update data through YYYY-MM-DD`, listing:
   - the date the rates now run through;
   - whether the inflation data changed;
   - the notes added: currency, event, and the one-line explanation, so the user can review them.

   Push and open a PR unless told otherwise. Merging to `main` publishes the site.

Never invent or hand-edit numbers in `public/data/fx/` or `src/data/`: they come only from the scripts.

## Code map

- `scripts/fetch-fx.mjs`: exchange-rate snapshot (`--update` incremental, `--meta-only`, `--resume`).
- `scripts/fetch-inflation.mjs`: IMF inflation data.
- `scripts/explain-events.ts`: "Why" notes (`--prepare` / `--apply` in a session, or the API with `ANTHROPIC_API_KEY`).
- `src/lib/anomalies.ts`: detection of jumps, erratic data and frozen official rates, shared by the app and the
  explain script.
- `src/lib/fx.ts`: loads the snapshot, tops it up from the live API, and computes cross rates.
- `src/lib/inflation.ts`, `src/lib/price-index.ts`: inflation adjustment.

Run `npm test` after changing any of these.
