# AlgoLab — Testing Report

Date: 2026-12-10 (hackathon submission day)
Scope: `index.html` (544,295 bytes, single-file frontend-only build)
Live site: https://algolab-green.vercel.app/
Repo: https://github.com/piyush-the-creator/AlgoLab
Deadline: 2026-12-10, 17:00 IST

## Verdict
All 10 pages click-tested at desktop and 390px mobile. One defect was
found and fixed during the final test (Sorting Race had no Step button).
Zero console errors in the final probe. Two checks could not be verified
from the sandbox and must be done live on Vercel (see §4).

## 1. Pages tested (10)
Home, Learn, Sorting Race, Binary Tree Visualizer, Graph Explorer,
Performance Lab, Dashboard, Challenges, Teacher, Help.

## 2. Verified results
- Sorting Race, Reversed n=16: Bubble 120 comparisons, Insertion 16–17,
  Selection 120, Merge ~31. Winner is computed from the counters, never
  hard-coded. On Nearly Sorted, Insertion wins — the old "Bubble wins"
  wording is gone from every page.
- Sorting Race, Reversed n=100: Bubble ~4,950 comparisons; Merge ~300–550.
- Performance Lab: n=10/20/40/80/100 Reversed measured 45 / 190 / 780 /
  3,160 / 4,950. "Measured just now" is hidden until a run finishes.
- BST: preset 50, 30, 70, 20, 40, 60, 80; Inorder 20, 30, 40, 50, 60, 70, 80.
  Search for 40 takes 3 comparisons (50 → 30 → 40). Insert Sorted preset
  (10–70) builds a right-leaning tree; search for 70 takes 7 comparisons.
- Graph Explorer: BFS/Dijkstra shortest path 21 steps, DFS 43 steps.
  Mud preset (cost 5): BFS goes straight through mud — 11 cells, cost 19;
  Dijkstra goes around — 15 cells, cost 15. Path cost is shown next to
  Path length.
- Dashboard: donut, Intuition gauge, Mastery bars, 7-day graph, activity
  calendar, badges, and history all read real localStorage data.
  Completing the Sorting quiz moves Overall Progress 0% → 33%.
- Learn: All/Beginner/Intermediate/Advanced filters work; status badges
  (Completed / In progress / Not started) come from real progress.
- Challenges: Daily Challenge opens Sorting Race with Reversed size 16
  applied; Break the Tree opens the BST with the sorted-insert preset;
  Prediction Pro shows the real "X of 3" streak.
- Teacher: all 5 ready-made Copy Link buttons show "Copied ✓"; Create
  Assignment generates a full URL; class table is labelled Sample data.
- Help: Search help filters the glossary live; 5-step guide and Big-O /
  BST / BFS / Dijkstra definitions present.
- Settings: High Contrast, Reduce Motion, and Why language (English /
  Hinglish) are proper ON/OFF switches with a toast on every change and
  persist across reload. Reduce Motion finishes a running race instantly;
  tree instant-finish was code-verified (synchronous steps), race
  instant-finish was click-verified.
- Assignment links: Copy builds a full URL (`origin + pathname + hash`),
  e.g. `https://algolab-green.vercel.app/#/sim/sorting?pattern=reversed&size=16`,
  and opens straight into that experiment with the assignment banner.
- Header: single row on desktop, hamburger on mobile; no sideways scroll
  at 390px; no console errors in the final probe.

## 3. Defects found and fixed
| # | Defect | Fix |
|---|--------|-----|
| 1 | Sorting Race had no Step button | Added "Step →" (pauses, advances one tick, "Step N of M") |
| 2 | "Bubble wins on Nearly Sorted" claim was wrong | Why text now names the true fewest-comparisons algorithm; all copy updated to Insertion |
| 3 | Completed badges showed on cards while progress read 0/3 | Badges render only when that sim's progress is true |
| 4 | "Measured just now" showed before any run | Hidden until a run finishes |
| 5 | Copy Assignment Link copied only the hash fragment | Now copies the full URL, with fragment fallback in sandboxed previews |
| 6 | Button text dark on teal (low contrast) | All primary buttons forced to white #FFFFFF on teal, including High Contrast mode |
| 7 | Settings toggles showed no visible effect | Rebuilt as ON/OFF switches with toast feedback and a Hinglish preview line |
| 8 | BST Search/traversal silently ignored while the preset animation was busy | Now shows a "Still busy" status |

## 4. Not verified from the sandbox — check live on Vercel
1. Paste a copied assignment link into a notepad: it must start with
   `https://algolab-green.vercel.app/#/`.
2. Share on WhatsApp: the `wa.me` handoff opens outside the sandbox.
3. Tree instant-finish under Reduce Motion: code-verified, not click-verified.

## 5. Known limitations (honest, by design)
- Hash-routed pages (`#/...`), not clean `/sim/sorting` paths. Clean
  paths need a multi-page build or Vercel rewrites.
- Frontend-only: no accounts, no real teacher backend, no push.
  Teacher data is sample data, labelled as such.
- Progress lives in the browser (localStorage); clearing browser data
  resets it.
