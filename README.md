# Generative 3D ASCII Art Studio (v2.5)

Procedural 3D flowers (from math, not images) shown as particles, ASCII characters or words.

## Quick start

```bash
npm install
npm run dev        # dev server, open the printed URL
npm test           # unit tests
npm run typecheck
npm run build
```

Worker test pages (once the modules exist): `/dev/geometry.html`, `/dev/rendering.html`, `/dev/interface.html`.
The original single-file prototype is in `prototype/` (serve it with `python -m http.server 8000`).

## Share it online (no install for visitors)

See `DEPLOY_GITHUB.md`. Visitors only open a link; Node is needed only to edit the code.
Measure a bouquet layout: `npx vite-node tools/measure_bouquet.ts`.

## The team

| Role | Owns | Start from |
|---|---|---|
| ART 1 — Compiler | architecture, contracts, integration, testing, `main` | this repo |
| ART 2 — Geometry | (friend unavailable since v2.4; ART 1 owns `src/geometry/`, `tests/geometry/`, `dev/geometry.*` now) | `briefs/BRIEF_ART2_GEOMETRY.md` |
| ART 3 — Rendering | `src/rendering/`, `tests/rendering/`, `dev/rendering.*` | `briefs/BRIEF_ART3_RENDERING.md` |
| ART 4 — Interface & AI | `src/components/`, `src/controls/`, `src/ai/`, `tests/ui/`, `dev/interface.*` | `briefs/BRIEF_ART4_INTERFACE.md` |

Read in this order: `ARCHITECTURE.md` → `API_CONTRACTS.md` → `src/contracts/types.ts` → your brief.
Progress: `TASKS.md` and `PROJECT_STATUS.md`.

## Starting a worker (free Claude account)

1. New chat. Paste your brief.
2. Paste `src/contracts/types.ts` and `API_CONTRACTS.md`.
3. Geometry and rendering workers also paste `prototype/index.html` and attach the reference screenshots.
4. Work in parts, save each file as you go, run the code, and finish with the HANDOFF REPORT from `API_CONTRACTS.md`.
5. Send the report and your files to the compiler.

Only the compiler merges into `main`. Edit only the folders you own.
