# DC-Circuit-simulator
First Semester EC Project - DC Circuit Simulator
A browser-based DC circuit simulator built in plain **HTML, CSS, and JavaScript** using Nodal Analysis ($G \cdot V = I$).

## Current Status
- **Stage 0 (Setup):** Initial project folder structure created.

## Folder Structure
- `index.html` — Single-page web app layout
- `styles.css` — Styling for toolbar, schematic grid, and results panel
- `js/circuitModel.js` — Circuit data model (components, wires, state)
- `js/validation.js` — Error checking (missing ground, floating nodes, shorted sources)
- `js/solver.js` — Nodal analysis ($G \cdot V = I$) DC solver
- `js/editor.js` — Interactive schematic grid editor
- `js/animation.js` — Moving current dots and live labels
- `js/main.js` — Entry point connecting UI and simulation modules
- `tests/solverTests.js` — Solver verification tests against hand calculations
- `PROMPTS.md` — Log of AI prompts used and outcomes

# Prompt Log (`PROMPTS.md`)

This file records every AI prompt used while building the DC Circuit Simulator, along with whether it worked and what was verified.

---

## Entry 1 — Project Analysis
- **Date:** 2026-12-06
- **Prompt Summary:** Asked the AI assistant to read `Semester Project - DC Circuit Simulator.pdf` and provide a development roadmap, suggested folder structure, solver explanation, feature list, and testing strategy without writing code yet.
- **Outcome:** Worked — received a staged plan aligned with the course milestones and grading rules.

## Entry 2 — Initial Project Structure
- **Date:** 2026-12-06
- **Prompt Summary:** Asked the AI assistant to create the initial plain HTML/CSS/JS folder structure (`index.html`, `styles.css`, `js/*`, `tests/solverTests.js`, `README.md`, `PROMPTS.md`) without implementing full functionality yet.
- **Outcome:** Worked — created the clean starter files and verified each file's responsibility.

## Entry 3 — Stage 1 Nodal Analysis Solver & Tests
- **Date:** 2026-12-06
- **Prompt Summary:** Implemented the 12 V + two 1 kΩ resistors series circuit, Modified Nodal Analysis (MNA) solver, validation/singular checks, line-by-line solver walkthrough, and automated tests.
- **Outcome:** Worked — verified `2 kΩ`, `6 mA`, `6 V` midpoint, and 9/9 automated tests passing.

## Entry 4 — Interactive Schematic Editor
- **Date:** 2026-12-06
- **Prompt Summary:** Built the full schematic editor toolbar (DC source, resistor, ground, wire, switch), grid placement, rotation, deletion, value inspector, undo, save/load JSON, and T-junction wire-to-model matching.
- **Outcome:** Worked — caught and fixed closed-switch current sign convention via Test 10; 11/11 tests pass.

## Entry 5 — Current Animation & Live Switch Control
- **Date:** 2026-12-06
- **Prompt Summary:** Implemented synchronized current animation with KCL per-wire flows, conventional current direction, proportional speed, live component voltage/current labels, and live switch toggling with instant recalculation.
- **Outcome:** Worked — verified 14/14 automated tests passing (including wire flow KCL, proportional speed, and open-switch zeroing).

## Entry 6 — Two Additional Features (Power Table & Check My Answer)
- **Date:** 2026-12-06
- **Prompt Summary:** Implemented the Power Calculation Table (V, I, R, P per element, total supplied/dissipated power, conservation check) and "Check My Answer" mode (node voltage & branch current verification with step-by-step KCL/Ohm's Law explanations) without modifying solver mathematics.
- **Outcome:** Worked — verified 17/17 automated tests passing.

## Entry 7 — Browser Testing & UI/UX Fixes
- **Date:** 2026-12-06
- **Prompt Summary:** Started local HTTP server, tested the full app in the integrated browser, fixed `N1` node badge overlapping `R1` label and live numeric input editing auto-recovery, and retested both in browser and Node tests.
- **Outcome:** Worked — 0 console/JS errors, clean non-overlapping canvas labels, live input auto-recovery verified, and 17/17 automated tests passing.

## Entry 8 — Git & GitHub Repository Setup + Prompt Log Maintenance
- **Date:** 2026-12-06
- **Prompt Used:** Asked to check whether Git is installed and whether the folder is a Git repository, help connect to GitHub without deleting/overwriting/resetting existing work, explain every Git command before running it, and maintain `PROMPTS.md` without overwriting prior entries.
- **Intended Feature:** Version control setup (Git/GitHub connection) and comprehensive prompt tracking (`PROMPTS.md`).
- **Whether It Worked:** Partially — checked repository status and `git` availability, appended this entry without overwriting previous entries, and prepared step-by-step Git commands; awaiting Git installation (or PATH setup) and your GitHub repository URL before running write commands.
- **Problems Occurred:** `git` is not recognized in PowerShell (`CommandNotFoundException`), and neither the workspace root nor `DC-Circuit-Simulator/` contains a `.git` folder yet.
- **How Resolved:** Reported the missing `git` command and `.git` status, provided instructions to install Git for Windows, and documented every Git command cleanly before executing anything.
