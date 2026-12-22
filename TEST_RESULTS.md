# Test results — Coriander BD (factory run #709)

Date: 2026-12-22 (Asia/Dhaka)

## Unit tests — `node tests/run-tests.js`

**33/33 passed.** Covers data integrity (8 facts / 7 types / 6 quality / 8 quiz, bilingual + sourced), kitchen and field calculators with validation rejections, log validation (future dates, bad dates/kinds/forms), totals, strict import validation, and Bengali digit conversion.

One failure on first run (field value rounding mismatch) was fixed in `js/core.js` so value = rounded yield × price, then re-run green.

## Smoke tests — `node tests/smoke.mjs`

**42/42 passed** in headless Chromium at 1280px and 390px: title, 7 tabs, 8 fact cards, ধনিয়া visible, no horizontal overflow, 7 types, search narrowing to 1, empty state, kitchen + field calculations, kitchen validation, 6 quality cards, empty log, log add + localStorage persistence, quiz options + feedback, Bangla toggle, data view, 0 page errors, 0 network requests.

One failure on first run was a test-side search term ("bari" matches 3 entries, correctly); changed to "parsley" (1 match) and re-run green.
