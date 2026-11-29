# fxtrend

Inflation-adjusted foreign currency conversion rates over time.

Pick a base currency from 160+ world currencies, add up to eight to compare, and flip **Adjust for inflation** to restate
every historical rate in today's purchasing power. Each currency is adjusted by its own home economy's
consumer price inflation.

- **Time travel**: drag across the chart (or use the arrow keys) to pick a date in the past.
  - **Detail view** (tap a card): a two-part ticket answers *"$100 then bought what ¥X buys today; today it gets ¥Y"*.
    The headline says how much further your money goes now. The space between the nominal and inflation-adjusted lines
    is shaded as the *inflation gap*.
  - **Compare view**: % change against every selected currency on one axis, and a leaderboard that re-ranks
    the currencies as you scrub through time.
- **Notes on the chart**: unusual stretches are found automatically, without AI (`src/lib/anomalies.ts`), and shown as numbered
  badges with plain-language notes. Four kinds are detected: sharp one-day moves that stick (e.g. ARS, Dec 2023); jumps of 5× or
  more, which usually mean a redenomination or a change in which rate the source reports; erratic source data; and rates held
  almost fixed while inflation ran ≥10 points a year above the US (official rates, e.g. IRR 2018–2026). Figures with a data
  caveat are tagged and never used as the "where your money goes furthest" headline.
- **Banknote look**: each currency pair gets its own generated guilloche rosette (the engraved line pattern on
  banknotes), plus serif display figures (Fraunces, self-hosted) and currency-symbol watermarks.
- Mobile-first layout with bottom-sheet pickers; two-column layout on desktop. Light and dark themes.
- The URL holds the current view, so a link shares exactly what you see. A data-table view is included for accessibility.

## How the adjustment works

For a nominal rate `S(t)` (units of quote currency per 1 base) and consumer price indices `P`:

```
real(t) = S(t) × [P_base(t) / P_base(today)] ÷ [P_quote(t) / P_quote(today)]
```

Today's real and nominal rates are equal. Earlier points show what the rate was worth in today's money.
When a currency weakens by exactly its extra inflation (purchasing-power parity), its real line stays flat.

## Data

| What | Source | Stored in repo | Live |
|---|---|---|---|
| Exchange rates | [Frankfurter v2](https://frankfurter.dev): central-bank reference rates for 160+ currencies, daily since 1999 where available | `public/data/fx/<CODE>.json` (units per 1 USD, one file per currency) | Days newer than the snapshot are fetched in the browser |
| Inflation | [IMF World Economic Outlook](https://www.imf.org/external/datamapper/PCPIPCH), annual average CPI change | `src/data/inflation.json` | – (the IMF API blocks browser requests) |
| Currency names, regions, flags | Frankfurter + ISO 3166 | `src/data/currencies.json` | – |

The app loads only the files for the currencies on screen, so it works even when the live API is down. The footer
says whether the newest days came from the live feed or the snapshot. Any pair is a cross rate through USD
(`quote/USD ÷ base/USD`). Sources publish on different calendars, so each leg carries its last quote forward for up
to a week.

Inflation comes from each currency's home economy. Currency unions use the euro-area aggregate (EUR) or their
largest member (Cameroon for XAF, Côte d'Ivoire for XOF, Saint Lucia for XCD). Sterling-pegged territories use UK CPI.
Currencies with no usable CPI (e.g. SDR, KPW) are tagged "no CPI" and shown as nominal rates.

Annual inflation averages are placed mid-year and interpolated geometrically, giving a smooth daily price index.
WEO numbers for the current and next year are IMF estimates or projections.

## Updating the data

Nothing refreshes on a schedule. The data is updated by hand, usually by asking Claude Code in this repository to
"update the site". [`CLAUDE.md`](CLAUDE.md) has the step-by-step procedure, which goes roughly:

```sh
npm run data                                  # exchange rates (new days only) + IMF inflation (needs curl)
npm run explain -- --prepare=/tmp/work.json   # flagged events still without a "Why" note, with Wikipedia excerpts
# ...the session writes each answer from the excerpt only...
npm run explain -- --apply=/tmp/work.json     # keeps an answer only if its quote is really in the article
npm test && npm run build
```

Then commit, push, and merge to `main`. `npm run data:fx:full` rebuilds every currency's full history
(~15 min; add `--resume` after an interruption). With an Anthropic API key, `npm run explain` can instead ask
Claude Haiku 5.5 directly.

## Deploying to GitHub Pages

`.github/workflows/deploy.yml` runs the tests, builds, and publishes exactly what is committed, on every push to
`main` (or on demand from the Actions tab).

One-time setup: in the repository go to **Settings → Pages → Build and deployment** and set **Source** to
**GitHub Actions**. The site will be at `https://<owner>.github.io/<repo>/`. The build uses relative asset paths,
so it also works from any other static host.

## Development

```sh
npm install
npm run dev      # http://localhost:5173
npm test         # unit tests (inflation math, rate loading, anomaly detection, explanation checks)
npm run build    # static site in dist/ (relative paths, can be hosted anywhere)
```

Stack: Vite, React 19, TypeScript. The chart is plain SVG with no chart library.
