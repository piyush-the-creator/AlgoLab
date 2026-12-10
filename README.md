# AlgoLab — Why So Slow?

An interactive learning platform that turns sorting, trees and graphs into small, guided simulations. Students predict, experiment, and understand *why* — no lab needed.

Built solo for a hackathon, 10 Dec 2026. Deadline 5:00 PM IST.

## The problem

Many students learn through textbooks, lectures and videos but get few opportunities to experiment. Practical labs may be expensive, unavailable, difficult to access remotely, or limited by equipment and time. As a result, students can memorise a concept without understanding how it works.

## The idea

Don't just watch an animation. **Predict first, then run it, then learn why.**

1. **Predict** — guess the winner / the next step before running
2. **Experiment** — change inputs, patterns, values, walls
3. **Why** — a one-line causal explanation, computed from the actual result
4. **Quiz** — 3 questions per simulation, instant feedback
5. **Track** — Dashboard with progress, history, streak and reminders

## Pages

One section per page, with real navigation. Header is a single clean row: logo left, plain text links Home, Learn, Dashboard, Challenges, Settings + bell on the right. Teacher and Help live in the footer / Learn page.

- Home `#/` — hero + Concept Library
- Learn `#/learn` — library, Why Library, teacher info
- Sorting Race `#/sim/sorting`
- Binary Tree `#/sim/tree`
- Graph Explorer `#/sim/graph`
- Performance Lab `#/lab`
- Dashboard `#/dashboard`
- Challenges `#/challenges`
- Teacher `#/teacher`
- Help `#/help`

## Simulations

### 1. Sorting Race (Beginner)
Bubble Sort vs Insertion Sort vs Selection Sort on the *same* array, side by side.
Input patterns: Random, Nearly Sorted, Reversed, Duplicates. Live comparisons / swaps / steps counters.
Mission: run Reversed, then Nearly Sorted — watch Bubble go from slowest to fastest.

### 2. Binary Tree Visualizer (Intermediate)
BST insert / search with the live tree growing and the path highlighted.
Inorder / Preorder / Postorder traversal, animated node by node.
Mission: insert 50, 30, 70, 20, 40, 60, 80, predict Inorder — it comes out sorted: 20, 30, 40, 50, 60, 70, 80.

### 3. Graph Explorer (Advanced)
10×16 grid, add walls, set Start / End. BFS vs DFS vs Dijkstra.
BFS and Dijkstra find the 21-step shortest path. DFS finds a 43-step wandering path.
Mission: predict which algorithm guarantees the shortest path.

## What makes it different

### Tier 1
- **Code Sync** — pseudocode beside each sim, current line highlighted in sync with the animation
- **Performance Lab** — run at n=10, 20, 40, 80, 100, see real measured comparisons plotted. Reversed: 45 / 190 / 780 / 3160 / 4950
- **Shareable Assignment Links** — Copy Assignment Link on every sim, e.g. `https://algolab-green.vercel.app/#/sim/sorting?pattern=reversed&size=16`, opens straight into that experiment

### Tier 2
- **Daily Challenge + Intuition Score** — a different challenge each day, prediction accuracy on the Dashboard
- **Break-It / Debug Mode** — a buggy Bubble Sort to find and fix, with a 3-step hint ladder
- **Hinglish Why Lines** — English / Hinglish toggle for Why explanations, in Settings

### Tier 3
- **Teacher View** — sample class of 5 students, Assignments list, Create Assignment form. Real class accounts are Phase 2.
- **Accessibility** — High Contrast and Reduce Motion toggles in Settings, keyboard support, ARIA labels, live text descriptions under animations
- **Help / Glossary + offline-friendly** — definitions for Big-O, BST, BFS, DFS, Dijkstra, and a 5-step guide

## Dashboard — visual, not text-heavy

- Donut for Overall Progress (click it to open the next incomplete sim), gauge for Intuition Score, Streak card
- Mastery as clickable bars: Sorting Basics, Trees, Graphs
- 7-day line graph (experiments vs prediction accuracy, hover tooltips) and a GitHub-style 4-week activity calendar
- 3-step learning journey timeline, achievement badges, and history as a visual timeline with All / Sorting / Tree / Graph filters
- All numbers computed live from localStorage history, quiz scores and predictions — nothing hard-coded
- In-app notifications and reminders — no account needed, all data stays in the browser (localStorage)

## Design

Warm Study Paper `#F7F3EB` with a faint graph-paper grid, Deep Forest ink `#1C2B28`, Deep Teal `#0F766E` for sorted / correct, Warm Amber `#B45309` for active. Clean, minimal, hand-built — no AI-template look.
Logo: hand-drawn SVG stopwatch with three bars inside.

## Run it

This is a frontend-only static site. No backend, no build step, no login.

- Open `index.html` in a browser, or
- Deploy to Vercel: import this repo, framework preset “Other”, no build command, output directory `.`

Note: pages use hash routing (`#/...`) in this single-file build. Clean `/sim/sorting` paths need a multi-page build or Vercel rewrites — see Roadmap.

## Tech

Single-file HTML + CSS + JavaScript. Real algorithms implemented with step recording — Bubble, Insertion, Selection, BST, BFS, DFS, Dijkstra — not hard-coded demo values. Tested live: no console errors, no mobile overflow at 390px.

## Roadmap (not in today's build)

Real accounts and push notifications, live teacher class tracking, hash tables, AVL balancing, A*, multi-page clean URLs.

## License

Hackathon prototype — for learning and demo.
