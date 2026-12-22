# Coriander BD — ধনিয়া

Offline bilingual (English / বাংলা) guide to coriander (*dhania/dhonia*, *Coriandrum sativum*) in Bangladesh.

**Live site:** https://fahad3235.github.io/coriander-bd/
**Repository:** https://github.com/fahad3235/coriander-bd
**Factory run:** #709 (MUSE Project Factory Ω, 2026-12-22, 10:00 Asia/Dhaka slot)

## Problem

Dhania is two harvests from one plant — fresh pata for garnish and dried seed for curries — yet buyers confuse it with parsley, growers rarely see the Bangladesh numbers in one place, and trial yields get quoted as farm promises. Coriander BD collects source-labelled, dated facts (Faridpur's lead, the 825 kg/ha average vs 1.5 t/ha research yield, BARI Dhania-1/-2), types and look-alikes, planning calculators, quality checks and a personal log in a single offline page.

## Features

- **Guide** — 8 source-labelled fact cards (botany, linalool 60–80% of seed oil, Faridpur 2,573 ha / 2,433 t in 2013–14, the yield gap, BARI varieties, rabi season with leaf at 30–40 days vs seed at 90–110, USDA nutrition seed-vs-leaf, BBS 2022 fresh-leaf figures). Dated figures are labelled as history.
- **Types & look-alikes** — 7 entries (BARI Dhania-1, BARI Dhania-2 leaf type, Faridpur local, whole seed, powder, fresh pata, parsley/culantro warning) with English/Bangla search, group filter and favourites.
- **Planner** — kitchen helper (dish × servings → teaspoons and a gram band, labelled an estimate) and field planner (decimal → seed kg at 10–15 kg/ha, yield band from the BD average 825 kg/ha to research 1.5 t/ha, value at your price), both with input validation.
- **Quality** — 6 cards: crush-and-smell test, colour/evenness, whole vs powder, choosing fresh pata, storage, and growing honesty (trial yields are a ceiling, not a promise).
- **Pantry log** — buy/harvest/sell entries for seed, powder or leaf with validation (future dates rejected), totals, delete; stored in `localStorage`.
- **Quiz** — 8 bilingual questions with explanations and a persisted best score.
- **Data** — JSON export, strict-validated import, and full local erase (typed DELETE).
- English/বাংলা toggle persisted across visits, Bengali digits in Bangla mode, zero network requests, responsive down to 390 px.

## Stack

Vanilla HTML/CSS/JavaScript. No build step, no dependencies, no backend.
`js/core.js` holds all data and pure logic (UMD, so Node tests can require it); `js/app.js` is the UI.

## Prerequisites

Any modern browser. Node.js only for running the tests.

## Install / run

```bash
git clone https://github.com/fahad3235/coriander-bd.git
cd coriander-bd
# open index.html directly, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Testing

```bash
node tests/run-tests.js   # unit tests (data integrity, calculators, validation, import)
node tests/smoke.mjs      # headless-Chromium smoke tests at 1280px and 390px
```

Latest results (2026-12-22): **33/33 unit** and **42/42 smoke** passing, 0 page errors, 0 network requests. See `TEST_RESULTS.md`.

## Deployment

Static site; deployed via GitHub Pages (main branch, root). Any static host works — there is no server code and no environment configuration.

## Environment

No environment variables, no API keys, no secrets. All user data stays in the browser's `localStorage`.

## Limitations

- Bangladesh production figures are dated (2013–14 area/production; BBS 2022 leaf) and labelled as such — there is no live price or current-season data.
- Planner outputs are estimates from published ranges, not agronomic advice for a specific plot; check your local DAE office before sowing at scale.
- Nutrition values are per 100 g reference figures; kitchen amounts are far smaller. No medical claims are made.

## Status

PUBLISHED_AND_VERIFIED — factory run #709. Facts web-verified 2026-12-22 against BARI Faridpur research (Bangladesh J. Agril. Res. 2016), SAU Dhaka spacing trial (2015), BBS 2022 via Khulna University (2025), TNAU guidance and USDA FoodData Central.
