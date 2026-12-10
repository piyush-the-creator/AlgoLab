# AlgoLab — Security Report

Date: 2026-12-10 (hackathon submission day)
Scope: `index.html` (544,295 bytes, single-file frontend-only build) + `README.md`
Live site: https://algolab-green.vercel.app/
Repo: https://github.com/piyush-the-creator/AlgoLab

## Verdict
No critical or high-severity issues found. The app is frontend-only with no
backend, no accounts, no payments, and no third-party scripts. The main
residual risks are the usual ones for a single-file demo: 22 `innerHTML`
uses and a `wa.me` share link that leaves the site.

## What was checked (2026-12-10, on the shipped file)
- Secrets scan: no API keys, passwords, tokens, or secrets in the file.
  No credentials of any kind are embedded or requested.
- `eval(`: 0 uses.
- `console.log`: 0 uses in the shipped file.
- External scripts: none. No CDN scripts, no trackers, no analytics.
  Google Fonts may be fetched by the browser; no account data is sent.
- Network: the app makes no fetch/XHR calls to any backend. All state
  lives in the browser.
- Storage: only `localStorage` (progress, quiz results, predictions,
  settings, history). No cookies set by the app. Clearing browser data
  wipes all progress — by design, no account to recover it from.
- Copy Assignment Link: copies a full URL built as
  `origin + pathname + hash` (e.g.
  `https://algolab-green.vercel.app/#/sim/sorting?pattern=reversed&size=16`).
  It copies only the assignment the teacher chose — no user data, no
  tokens, no personal information. Falls back to the hash fragment only
  when the page origin is unavailable (sandboxed preview).
- Share on WhatsApp: opens `wa.me` with the same assignment URL.
  The link leaves AlgoLab for WhatsApp; no data is posted by the app.
- Teacher View class table: clearly labelled sample data (4 fictional
  students). No real student data is collected, stored, or sent anywhere.

## Findings
| # | Issue | Severity | Status |
|---|-------|----------|--------|
| 1 | 22 `innerHTML` uses. All render app-generated templates and counters, not raw user input. No user-supplied HTML is inserted. | Low | Accepted for the demo; post-submission, move dynamic text to `textContent` where it carries user-influenced values. |
| 2 | Assignment links carry experiment parameters in the URL hash (pattern, size, algorithm). Harmless — no personal data — but anyone with the link can open that experiment. | Informational | By design (teachers share links). |
| 3 | No Content-Security-Policy headers (single static file on Vercel). | Low | Post-submission: add CSP headers via `vercel.json` (`default-src 'self'`, fonts from Google Fonts). |
| 4 | 17 lines mention TODO/FIXME (mostly UI copy / notes). | Low | Clean up post-submission; none blocks the demo. |
| 5 | No authentication or authorisation — anyone can open any page. | Informational | By design: no accounts, no login, no private data. Teacher accounts are a Phase 2 roadmap item, not claimed as live. |

## What is NOT claimed
- No E2EE, no accounts, no real class tracking, no push notifications.
  The Teacher View is sample data and is labelled as such in the app.
- No personal data is collected. There is nothing to breach, export, or delete.

## Recommendations (post-submission, in order)
1. Add CSP + security headers in `vercel.json`.
2. Replace `innerHTML` with `textContent` / DOM APIs for dynamic text.
3. Clean up TODO/FIXME notes.
4. If teacher accounts are ever added: real auth, server-side class
   storage, and a privacy note — do not store student data in localStorage.
