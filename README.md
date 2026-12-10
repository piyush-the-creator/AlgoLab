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

## Dashboard

Top nav: Home | Learn | Dashboard | Challenges, with a notification bell.

- Progress at a glance, quiz scores, prediction accuracy
- History log of every experiment (inputs, counters, result, time)
- Continue where you left off, streak, Daily Challenge
- In-app notifications and reminders — no account needed, all data stays in the browser (localStorage)

## Design

Warm Study Paper `#F7F3EB` with a faint graph-paper grid, Deep Forest ink `#1C2B28`, Deep Teal `#0F766E` for sorted / correct, Warm Amber `#B45309` for active. Clean, minimal, hand-built — no AI-template look.
Logo: hand-drawn SVG stopwatch with three bars inside.

## Run it

This is a frontend-only static site. No backend, no build step, no login.

- Open `index.html` in a browser, or
- Deploy to Vercel: import this repo, framework preset “Other”, no build command, output directory `.`

## Tech

Single-file HTML + CSS + JavaScript. Real algorithms implemented with step recording — Bubble, Insertion, Selection, BST, BFS, DFS, Dijkstra — not hard-coded demo values.

## Roadmap (not in today's build)

Teacher dashboard and classroom assignments, real accounts and push notifications, hash tables, AVL balancing, A*.

## License

Hackathon prototype — for learning and demo.
