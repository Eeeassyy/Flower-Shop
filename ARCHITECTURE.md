# ARCHITECTURE — Generative 3D ASCII Art Studio (v1.0)

Owner: ART 1 (Compiler). Workers: read-only.

## 1. What we are building

A browser app that generates 3D flowers from math (not images) and shows them as thousands of points, ASCII
characters or words. Users type a prompt or tweak sliders, rotate the result and export it.

## 2. Data flow

```
 UI (Art 4)                Geometry (Art 2)             Renderer (Art 3)
 ─────────────                ───────────────────             ───────────────────
 prompt / sliders
   │ GenerationRequest
   ├──────────────────────►  geometryEngine.generate()
   │                              │ PointCloud
   │                              ├────────────────────────►  renderer.setPointCloud()
   │ RenderStyle patch                                              │
   └──────────────────────────────────────────────────────►  renderer.setStyle()
                                                                    ▼
                                                             canvas (points / ascii / words)
```

Only two kinds of data cross module boundaries: `GenerationRequest` (small, plain JSON) and `PointCloud`
(typed arrays). Both are defined in `src/contracts/types.ts`, which is the source of truth.

## 3. Stack (pinned)

| Tool | Version | Notes |
|---|---|---|
| TypeScript | ^5.6 | `strict` on, no `any` across module boundaries |
| Three.js | **0.170.0** exact | matches the prototype; `three/addons/...` (OrbitControls) is allowed |
| React | ^18.3 | UI only (Art 4). Geometry and rendering must not import React |
| Vite | ^5.4 | dev server + build |
| Vitest | ^2.1 | unit tests, `environment: node` |

**No new npm dependencies without the compiler's approval.** Ask in your HANDOFF REPORT under "Contract requests".

## 4. Folder structure and ownership

```
generative-art-studio/
├─ src/
│  ├─ contracts/   types.ts                       ART 1  (read-only for everyone else)
│  ├─ utils/       rng.ts, pointcloud.ts          ART 1
│  ├─ geometry/    index.ts + modules             ART 2
│  ├─ rendering/   index.ts + modules             ART 3
│  ├─ components/  React components               ART 4
│  ├─ controls/    sliders, pickers, panels       ART 4
│  ├─ ai/          prompt interpreter, upload     ART 4
│  ├─ App.tsx, main.tsx                           ART 1  (wires real modules into the UI)
├─ dev/            one standalone test page each: geometry.html (C2), rendering.html (C3), interface.html (C4)
├─ tests/          utils.test.ts (C1) · geometry/ (C2) · rendering/ (C3) · ui/ (C4)
├─ prototype/      original index.html — reference only, never edit
├─ briefs/         delegation briefs
└─ *.md            ART 1
```

**Rule:** you may create and edit files only inside the folders you own. If you need a change elsewhere, ask the
compiler. This is what prevents merge conflicts and incompatible code.

Each worker may have extra helper files inside their own folder (e.g. `src/geometry/rose.ts`) as long as the entry
point named in the brief exists and matches the contract.

## 5. Conventions

- **Coordinates:** right-handed, **Z up**. Flower base at the origin, stem grows to +Z. (The prototype already does
  this: `camera.up.set(0, 0, 1)`.)
- **Units:** studio units. A default rose is about 2.5 tall, head diameter about 1.
- **Colour:** sRGB. Strings `#rrggbb`; arrays are floats 0..1. Geometry outputs *albedo*; the renderer does lighting.
- **Determinism:** no `Math.random()` in geometry. Use `createRng(seed)` and `rng.fork(label)` from `src/utils/rng.ts`.
  Same request => identical output.
- **Purity:** `generate()` is synchronous, has no side effects and does not read the DOM, so it can move into a Web
  Worker later (typed arrays are transferable).
- **Naming:** files `camelCase.ts` (components `PascalCase.tsx`), types `PascalCase`, constants `UPPER_SNAKE`.
- **Imports:** modules import each other only through `src/contracts/types.ts` and `src/utils/*`. Geometry never
  imports rendering, rendering never imports geometry, neither imports UI. The UI receives the other two through
  `StudioDeps` (dependency injection), which is why Art 4 can build with mocks.
- **Errors:** throw `StudioError(code, message)`. Never throw strings, never swallow errors silently. The UI turns
  `StudioError`s into messages for the user.

## 6. Performance budgets

| Item | Budget |
|---|---|
| Default rose (density 7) | 30k–80k points, generated in < 500 ms |
| Bouquet of 7 roses | < 2 s, never above `LIMITS.maxPoints` (400k) |
| Rendering, 100k points | 50+ fps on a mid laptop with integrated GPU (report your own measurement) |
| Pixel ratio | capped at 2 |
| Draw calls | points mode: 1–2 total. The prototype uses one `THREE.Points` per petal, which we are replacing |

## 7. Integration model

1. Each worker delivers a complete, runnable module plus a HANDOFF REPORT (template in `API_CONTRACTS.md`).
2. The compiler copies the files into the main tree, runs `npm run typecheck`, `npm test`, `npm run build`, opens the
   dev pages and the real app, and sends specific fixes back if anything fails. Plausible-looking code is not accepted
   until it has been run.
3. Only the compiler edits `main`.

**Git (recommended):** one branch per worker (`geometry`, `rendering`, `interface`), compiler merges into `main`.
**No Git:** each worker sends a folder/zip named `geometry-v1.0`, `rendering-v1.0`, ... containing only the files they
own; the compiler replaces those folders.

## 8. Testing

- `tests/` runs in Node (Vitest). Keep logic that does not need WebGL (geometry maths, ASCII glyph mapping, word
  layout, prompt parsing) in pure functions so it can be tested there.
- WebGL behaviour is checked by hand on each worker's `dev/*.html` page and recorded honestly in the HANDOFF REPORT.
- **Never invent test results.** If you could not run something, say so.

## 9. Decisions log

| # | Decision | Why |
|---|---|---|
| D1 | `PointCloud` carries normals, tangents, uv, partIds and groupIds, not just positions | ASCII shading needs normals; typography needs surface orientation; per-part effects need ids. The prototype only had positions and colours |
| D2 | Geometry outputs albedo, renderer does lighting | `PointsMaterial` in the prototype is unlit, so lights did nothing. Lighting belongs in one place |
| D3 | Geometry and rendering are coupled only through `PointCloud` | Lets three people work in parallel with fake data |
| D4 | UI gets dependencies by injection (`StudioDeps`) | UI can be built and tested with mocks before the real modules exist |
| D5 | `generate()` is synchronous and seeded | Reproducible results, easy tests, can move to a Worker later |
| D6 | No AI/LLM in v1. Prompt parsing is rule-based | Free accounts have tight limits and the maths has to work first. The `PromptInterpreter` interface lets an LLM be added later |
| D7 | Camera belongs to the renderer | Regenerating a flower must not reset the user's view |
| D8 | Geometry lowers density instead of failing when over the point limit | The UI should never crash because a slider went too high |

## 10. Non-goals for v1

Image-to-3D reconstruction (research only), animation export (milestone M5), multi-user features, saving projects.
