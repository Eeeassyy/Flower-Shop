# TASKS (v1.0)

Owner: ART 1. Status: `todo` · `doing` · `review` · `done` · `blocked`.

## M0 — Foundation (Compiler)

| ID | Task | Owner | Status |
|---|---|---|---|
| M0.1 | Vite + React + TS scaffold, pinned deps | Art 1 | done |
| M0.2 | `types.ts` contract, seeded RNG, point cloud utils + tests | Art 1 | done |
| M0.3 | ARCHITECTURE / API_CONTRACTS / TASKS / PROJECT_STATUS / README | Art 1 | done |
| M0.4 | Three delegation briefs | Art 1 | done |

## M1 — First working slice (workers in parallel)

Goal: a **single rose** you can orbit, with a UI that changes it.

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| G1 | Rose geometry: bud-to-open petals, sepals, stem with bend, leaves, centre. Passes `validatePointCloud`. Dev page | Art 2 | done | M0 |
| R1 | Points renderer (one draw call), normal-based lighting, orbit camera, stats, export PNG. Dev page with fake cloud | Art 3 | done (fps on real GPU still to report) | M0 |
| U1 | `StudioApp` with sliders from `PARAM_RANGES`, mock deps, rule-based prompt parser, upload validation | Art 4 | doing (parts 1-3 of 4 merged; 4 = upload + Save PNG) | M0 |

## M2 — Integration (Compiler)

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| I1 | Merge G1 + R1 + U1, wire `App.tsx`, fix mismatches, run everything | Art 1 | done for G1 + R1 + U1 part 1; repeat as U1 parts 2-4 arrive | G1, R1, U1 |
| I2 | Cross-module test: default rose renders in the real app, sliders regenerate it | Art 1 | done (rose, bouquet, ASCII driven through the real UI) | I1 |

## M3 — Variety and ASCII

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| G2 | Lily + leaf/stem polish | Art 1 (took over from Art 2) | done in v2.5 | I2 |
| G3 | Bouquet composition (up to 25 flowers) | Art 2 | done (default density still too high, see B6) | I2 |
| R2 | ASCII mode | Art 3 | done (perf at 400k points unmeasured) | I2 |
| U2 | Render-mode switch (done), export buttons, stats HUD (done), responsive layout (done) | Art 4 | export buttons left (= U1 part 4) | I2 |

## M4 — Words and better prompts

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| R3 | Words/typography mode on real surfaces | Art 3 | todo | R2 |
| U3 | Improved prompt parser (colours, counts, adjectives) | Art 4 | basic version done; apply `renderStyle` next | I2 |

## Quality pass (from review of the look)

| ID | Task | Owner | Status |
|---|---|---|---|
| Q1 | Rose realism: colour, veins, ruffles, double layer, leaf veins, thorns | Art 2 | done |
| Q2 | Shader realism: translucency, sheen, AO, soft dots | Art 3 | done |
| Q3 | Coverage floor so points never leave gaps (B10) | Art 3 | todo |
| Q4 | Soften and vary the veins (B11) | Art 2 | done in geometry-v1.3 |

## M5 — Export and performance

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| X1 | Animation export (WebM via `MediaRecorder`), contract v1.1 | Art 3 + Art 4 | todo | R2 |
| X2 | Move `generate()` into a Web Worker if generation blocks the UI | Art 1 | todo | G3 |

## M6 — Image input (research only)

| ID | Task | Owner | Status | Depends on |
|---|---|---|---|---|
| A1 | One-page comparison of depth-estimation / image-to-3D options, marked with what is verified and what is not | Art 4 | todo | — |
| A2 | Decision: build or defer | Art 1 | todo | A1 |

## Known bugs

None yet in the new code. Issues in the original prototype are listed in `PROJECT_STATUS.md`.
