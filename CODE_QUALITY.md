# AlgoLab — Code Quality Notes

Date: 2026-12-10 (hackathon submission day)
Scope: `index.html` — single-file, frontend-only, no build step, no backend.

## What the code is
One self-contained HTML file (544,295 bytes): inline CSS + JS, no external
scripts, no framework, no bundler. Hash-routed pages (`#/...`), all state
in `localStorage`. That is a deliberate trade-off for a one-day hackathon:
zero deploy risk on Vercel (framework "Other", no build command, output `.`).

## Quality improvements made on submission day
1. **Single source of truth for winners:** the Sorting Race Why text used
   to hard-code a winner. It now computes the fewest-comparisons algorithm
   from the live counters (with tie handling), so copy can never disagree
   with the numbers again.
2. **Single URL builder:** every Copy/Share path goes through one
   `fullUrlForHash` helper (`origin + pathname + hash`), with a fragment
   fallback when the origin is unavailable. No more five copies of URL logic.
3. **Single progress source:** Learn badges, Challenges statuses, Dashboard
   stats, and Prediction Pro all read the same `getProgress()` /
   `getHistory()` stores instead of each page keeping its own copy.
4. **Merge Sort as a step generator:** yields the same compare/write event
   types as the other racers, so the race engine, Code Sync, and
   Performance Lab needed no special cases. Its counter is labelled
   "Writes", not "Swaps", because merge sort does not swap.
5. **Docs match code:** README's Shareable Assignment Links example now
   shows the full URL (`https://algolab-green.vercel.app/#/sim/sorting?...`)
   instead of the old fragment-only example.
6. **Dead-code / dead-button rule:** every button on all 10 pages was
   click-tested; no button renders without a working handler.

## Measured facts (2026-12-10, on the shipped file)
- `eval(`: 0 uses. `console.log`: 0 uses. External scripts: none.
- `innerHTML`: 22 uses — all app-generated templates, no raw user input
  (see SECURITY.md §1 for the follow-up).
- TODO/FIXME mentions: 17 lines — clean up post-submission.
- No duplicate element ids (verified in the final probe).
- Full JS parses clean (`node --check` equivalent in the build probe).

## Known quality debt (post-submission, in order)
1. Split the single file into modules (sim engines, UI, storage) with a
   small build step — the file is past the size where one file stays readable.
2. Replace the 22 `innerHTML` uses with `textContent` / DOM APIs.
3. Add automated tests: unit tests for the sort/tree/graph step generators
   (counters are already verified by hand — see TESTING.md §2) plus a
   Playwright smoke test for all 10 pages.
4. Clean up the 17 TODO/FIXME lines.
5. Move the design tokens into CSS variables (they are currently repeated
   as literal hex values: teal `#0F5F58`, ink `#1F1C17`, border `#E4DDD0`).
