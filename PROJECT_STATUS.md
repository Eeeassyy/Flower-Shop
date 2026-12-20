# PROJECT STATUS (v2.7)

Owner: ART 1 (Compiler). Updated at the end of each integration step.

## Current state

- **Milestone:** M3/M4 in progress. Merged and running: rose with veins, thickness, thorns (G1 + realism), bouquet (G3), points renderer with
  translucency/sheen/AO/soft dots (R1 + realism), ASCII mode (R2), interface parts 1-3 (shell, controls panel, prompt bar + rule-based
  interpreter). `npm run dev` runs it all at `/`.
- **Merged in v2.4:** Art 2 `geometry-v1.3` (dome layout by head radius, leaves off the tie, slim stems, flowerIds, softer veins), Art 3 `rendering-v1.3` (coverage floor, resolution drop, per-flower detail, quality levels), Art 4 `interface-v1.3` (renderStyle from prompts, collapse/hide, reset, colour presets, randomize, examples, Save PNG).
- **Not done:** lily (G2, due in geometry-v1.4), words mode, mouse physics, pluck, assembly animation (rendering-v1.4 to v1.6), share link, quality/physics controls, pluck popup, upload card (interface-v1.4).
- **Contract version:** 1.2 (flowerIds, quality, physics, assembly, pluck; see `API_CONTRACTS.md` section 9)
- **Deploy:** GitHub Pages workflow and `DEPLOY_GITHUB.md` added in v2.3 (relative `base`, tests run before every publish)

## Verified (real results, run on the scaffold)

| Check | Command / method | Result |
|---|---|---|
| Typecheck | `npx tsc --noEmit` | exit 0 |
| Unit tests | `npx vitest run` | 14 files, **182 tests passed** |
| Production build | `npx vite build` | built successfully |
| New shader compiles | real headless Chrome (software WebGL), console + Art 3's item 12b | no shader errors, `failedPrograms=0` |
| Renderer self-check | Art 3's page, same browser | **all PASS**, items 1-12 incl. AO 125 ms for 100k points, 1 draw call, no leaks |
| Look before/after | same rose, camera, settings, v2.1 vs v2.2 | clear improvement (veins, base-to-rim colour, wavy edges, translucency); screenshots in `handoff/integration/` |
| Prompt bar | real app, example prompt | switches to bouquet, 7 roses, 119,305 points, no warnings |
| Earlier checks | bouquet, ASCII, words refusal, mobile layout | still pass (self-check 11a-11f) |

**Not verified:** real GPU performance (CPU software renderer; fps numbers mean nothing), keyboard-only use and focus rings, Firefox/Safari,
ASCII `fillText` cost at 400k points, the prompt bar's look at 390 px.

## Assumptions to confirm

- **The reference screenshots were not available to the compiler.** The briefs refer to them. Give the screenshots
  (the Python `build_rose()` code, the React word flower, the fireworks sim) to ART 2 and ART 3, and send them
  to the compiler too if the contract needs to change because of them.
- Stack choice (React + TypeScript + Vite + Three.js 0.170.0) follows the original plan.

## Review of the original prototype (`prototype/index.html`)

It runs as a starting point but has these limits, which the architecture addresses:

| # | Finding | Handled by |
|---|---|---|
| P1 | One `THREE.Points` object (own geometry + material) per petal, so about 15–30 draw calls for petals alone | One merged `PointCloud`, one draw call (R1) |
| P2 | Uses `Math.random()`, so "Regenerate" gives a different flower every time and results can't be reproduced or tested | Seeded RNG (`src/utils/rng.ts`) |
| P3 | The size slider scales only the petals (`petal.scale`), not the centre, stem or leaves | `size` is applied to the whole plant in geometry |
| P4 | `PointsMaterial` is unlit, so the ambient and directional lights have no effect; all shading is baked into vertex colours | Normals in `PointCloud`, lighting in the renderer (D1, D2) |
| P5 | No normals, tangents or surface coordinates, so ASCII shading and word orientation are impossible | `PointCloud` format |
| P6 | Petals are flat fans at fixed radii/heights. It reads as a daisy/dahlia rather than a rose; there is no tight bud, spiral wrap or reflexed outer petals | Brief for ART 2 |
| P7 | Stem and leaves are sparse random clouds with no vein or edge structure | Brief for ART 2 |
| P8 | Everything is in one HTML file with global state and DOM reads inside the generator (`document.getElementById` in `buildRose`) | Module split, pure `generate()` |

## Integration fixes made by the compiler

| # | Change | Why |
|---|---|---|
| F1 | `src/components/useStudioState.ts`: `RefObject<HTMLDivElement \| null>` / `useRef<HTMLDivElement \| null>(null)` changed to `RefObject<HTMLDivElement>` / `useRef<HTMLDivElement>(null)` | Art 4 typechecked against React 19 types; the project pins React 18. No logic change. Art 4: keep this form |
| F2 | Added `@types/node` (dev only) and `"node"` to tsconfig `types` | Art 2 and Art 3 tests use `node:fs` and `Buffer` |
| F4 | `tests/geometry/geometry.test.ts`: the NOT_IMPLEMENTED test now covers lily only | bouquet is implemented |
| F5 | `index.html`: empty favicon link | removes a harmless 404 in the console |
| F3 | `src/App.tsx` wires `geometryEngine` + `createRenderer` + `createRuleBasedInterpreter` seeded with the real engine defaults | stub interpreter removed |
| F6 | `src/contracts/types.ts`: added optional `ParseResult.renderStyle?: Partial<RenderStyle>`, `CONTRACT_VERSION` 1.1 | Art 4's request, so prompts like "in ascii" can set the render mode |

## Decisions on questions from workers

| From | Question | Decision |
|---|---|---|
| Art 2 | `validate()` returns a *warning* for lily/bouquet | Accepted for now. Remove when G2/G3 land |
| Art 2 | `estimatePointCount` throws `NOT_IMPLEMENTED` for lily/bouquet | Accepted for now. Art 4 catches it (already does). Real estimates come with G2/G3 |
| Art 3 | `setStyle({mode:'ascii'|'words'})` should throw `NOT_IMPLEMENTED` instead of silently drawing points? | **Yes.** Throw and leave the stored mode unchanged, until R2/R3. Art 4's UI already shows the error and keeps its state |
| Art 3 | `RenderStats.mode`: requested or drawn? | The mode actually drawn (with the rule above they are always equal) |

## Open items / bugs found in review

| # | Owner | Item | Status |
|---|---|---|---|
| B3 | friend with a real GPU | report fps from Art 3's self-check page | open |
| B14 | user | 25 flowers: 144 fps (1 rose) drops to 40-60 fps on his PC. Plan: resolution drop while moving, per-flower detail levels, density-aware dots, auto quality (rendering-v1.3). Target 90+ fps at 25 flowers | open |
| B15 | Art 2 + Art 3 | Bouquet layout/leaves/stems and ASCII separation (see `briefs/ROUND_v2.3.md`) | open |
| B4 | Art 4 | part 4 (upload, Save PNG), apply `renderStyle` from prompts; `dev/interface.*` dropped (real app is the test bed) | open |
| B7 | Art 3 | ASCII at 400k points: stride cap added (150k); look changes slightly (4-7% of cells). Accepted | closed |
| B16 | Art 1 | generate() for 25 flowers | done: 1.2 s |
| B17 | Art 3 | Default framing leaves the bouquet small (about 35% of the width); frame tighter. ASCII 25-flower view is a flat lens, to be fixed by the ASCII round | open |
| B6 | Art 2 | default bouquet 363k points | fixed (density 4, 119,253 points) |
| B10 | Art 3 | (v2.4: coverage floor merged, some stippling still visible inside petals at 25 flowers with detail reduction, see `v2.4_bouquet25_points.png`; re-check in rendering-v1.4) **Grain / gaps** from the new dithered soft dots at the default `pointSize` 0.025. Bouquets (17k points per rose) look stippled. At 0.035 the petals fill in. Fix: coverage floor so the sprite size never leaves gaps | open (next prompt) |
| B11 | Art 2 | Veins too strong and regular | done in geometry-v1.3, judge visually |
| B12 | Art 3 | AO blocks `setPointCloud` for 57 ms (100k) up to about 280 ms (400k). Acceptable now; cache or move to a worker if it hurts | open, low |
| B13 | Art 4 | interpreter cannot apply "ascii/words/particles" | done in interface-v1.3 |

## Known bugs

B10, B11 above (grain at default point size, strong veins). P1–P8 are limitations of the prototype and are now addressed except P7 (leaves are better but still plain).

## Dependencies and versions

three 0.170.0 · react ^18.3.1 · typescript ^5.6.3 · vite ^5.4.11 (installed 5.4.21) · vitest ^2.1.8 (installed 2.1.9)

## Contract change log

| Version | Change |
|---|---|
| 1.0 | Initial contract |
| 1.0 (clarified) | ASCII cells are `asciiCellPx` tall and 0.6x that wide (terminal proportions) |
| 1.1 | `ParseResult.renderStyle?` added (optional, backwards compatible) |
| 1.2 | `PointCloud.flowerIds?`; `RenderStyle` quality/physics/assembly/assemblyMs; stats extras; `playAssembly`, `pluckPart`, `restorePlucked`, `onPetalHover`, `PetalHover`, `PLUCK_DWELL_MS` |
| 1.0 (clarified) | Renderer throws `NOT_IMPLEMENTED` for unsupported modes; `RenderStats.mode` is the mode drawn. No type changes |

Bundle v1.1: roles renamed to ART 1-4 (was CLAUDE 1-4). No contract change.

## v2.4 verification (real, headless Chrome with software WebGL; fps meaningless)

| Check | Result |
|---|---|
| `tsc`, `vitest`, `vite build` after merge | clean, 182 tests, build ok |
| Bouquet meter, all 8 cases (`tools/measure_bouquet.ts`) | worst head ratio 1.09-1.11 (target 0.8), pairs under 0.9: 0, leaf near tie 0% (target 2%), stem share 4% (target 4.5%), fan/height 0.43-0.69 (target 0.4), 7 default 118,588 points, 25 flowers 377,097 points |
| Generate time, 25 flowers | 1.0-1.6 s in node (target 1.5 s: borderline, B16) |
| Art 3 self-check items 1-13c | all PASS (shader compiles, `failedPrograms=0`; 25 flowers draw 144,117 of 376,625 points in 1 draw call; resolution 0.80 while moving, 1.00 after 450 ms) |
| Real app, 7 and 25 flowers, points and ASCII | no console errors; screenshots in `handoff/integration/v2.4_*.png` |

**Not verified:** real GPU fps (owner to check 25 flowers, target 90+), keyboard use, Firefox/Safari, words/physics/pluck/assembly (not built yet).

## v2.5 (compiler work after Art 2 left)

| Item | Result |
|---|---|
| G2 lily (`src/geometry/lily.ts`) | Done by Art 1. 6 tepals (3 outer, 3 inner, recurved, spots from the secondary colour), pistil, 6 stamens with anthers, lance leaves. Default 52,053 points, estimate equals real count, every tepal its own group, `flowerIds`. Works as a bouquet template |
| Lily bouquets (meter) | 7 lilies 119,477 points, 25 lilies 378,797; worst head ratio 1.09-1.11, 0 overlapping pairs, leaf near tie 0%, stem share 4% (same targets as roses) |
| B16 generate speed | 25 flowers now 1.2 s in node (target 1.5 s): met, no extra work needed |
| Web Worker for generate | `src/workers/*`, optional `GeometryEngine.generateAsync`; superseded jobs are terminated; falls back to the page if the worker fails. Verified in the production build in headless Chrome: worker loads, no console errors, longest main-thread gap 547 ms during a 25-flower generate (generation itself is 1.2 s) |
| Tests | 16 files, **191 passed**; `tsc` clean; `vite build` ok (worker is its own 34 kB chunk) |

**Compiler edits inside Art 4's files (re-apply after every interface merge if their zip overwrites them):**
F9 camera reframe and F12 `generateAsync` in `src/components/useStudioState.ts`; F11 bouquet density and F13 `onKind` (switching Rose/Lily loads that kind's defaults, keeping seed and density) in `src/components/ControlsPanel.tsx`, and the `onKind` prop in `src/controls/FlowerPanel.tsx`.

**Not verified:** real GPU fps, Firefox/Safari, worker on Safari, keyboard use.

## Team change (Dec 2026)

Art 2 (geometry friend) is no longer available. ART 1 (compiler) now owns `src/geometry/`, `tests/geometry/` and `dev/geometry.*` and builds the lily (G2) and the 25-flower speed-up (B16). Art 3's rounds are unchanged. Art 4 gets an extra round (interface-v1.5: words controls, mobile + keyboard pass, help card, lily examples). Compiler also takes the Web Worker for `generate()`.

## Compiler fixes in v2.3

| # | Fix |
|---|---|
| F7 | Contract 1.2 added. Compile stubs: `src/rendering/style.ts` (new style fields pass through), `src/rendering/index.ts` (4 stub methods), `src/components/dev/mocks.ts` (4 stub methods). Workers replace them. `src/utils/pointcloud.ts` carries and validates `flowerIds` |
| F8 | `vite.config.ts` `base: './'`, `.github/workflows/deploy.yml`, `DEPLOY_GITHUB.md`, `package-lock.json` no longer ignored (CI uses `npm ci`), `tools/measure_bouquet.ts` added |

| F9 | `useStudioState.ts`: re-frame the camera when a new cloud's height differs by more than 20% from the framed one (bouquets are about 1.7x taller than a rose, the camera only framed the first cloud) |
| F10 | `dev/rendering.ts` 13b: test no longer calls `controls.update()` itself (it swallowed the move the renderer loop must see) |
| F11 | `ControlsPanel.tsx`: switching to Bouquet uses the bouquet default point density (about 119k points) instead of copying the single rose's density 7 (363k points) |

## Bouquet baseline (v2.2, `npx vite-node tools/measure_bouquet.ts`)

| Case | Points | Worst head ratio | Pairs under 0.9 | Leaf near tie (lower 45%) | Stem share |
|---|---|---|---|---|---|
| 7 default | 119,253 | 0.55 | 10/21 | 7.6% | 7% |
| 7 spread 1 | 119,253 | 0.47 | 6/21 | 7.2% | 7% |
| 25 default | 374,632 | 0.04 | 105/300 | 6.1% | 7% |
| 25 spread 1 | 374,632 | 0.04 | 100/300 | 6.1% | 7% |

## Integration log

| Module | Result |
|---|---|
| Art 2 `geometry-v1.0` (rose) / `v1.1` (bouquet) | merged, accepted |
| Art 3 `rendering-v1.0` / `v1.1` (ASCII) | merged, accepted |
| Art 4 interface parts 1-2 | merged, accepted |
| Art 2 `geometry-v1.2` (default bouquet density, rose realism: colour, veins, ruffles, double layer, leaf veins, thorns) | merged, accepted. Veins too strong (B11) |
| Art 3 `rendering-v1.2` (ASCII stride cap, translucency, sheen, AO, soft dots, uv detail) | merged, accepted. Shader compiles in Chrome. Grain at default size (B10) |
| Art 2 `geometry-v1.3` / Art 3 `rendering-v1.3` / Art 4 `interface-v1.3` | merged in v2.4 with fixes F9-F11 (see above), all accepted |
| Art 4 `interface-v1.2` (part 3: prompt bar + rule-based interpreter, 33 tests) | merged, accepted; compiler wired it in `App.tsx` and added contract 1.1 |

## v2.6 (merged rendering-v1.4 + interface-v1.4)
- Merged: renderer (framing, physics, ASCII stem/leaf fix, sprite-size pinhole fix), UI (share link, upload card, petal popup, quality control).
- Compiler patches re-applied in Art 4 files: F9 (camera reframe), F11 (bouquet density), F12 (generateAsync), F13 (onKind).
- Checks: tsc clean, 257 tests pass, build OK. Headless Chrome self-check: PASS 1-12c, 13a, 13c, 14b, 15; FAIL 13b (resolution drop under slow frames) and 14a (physics sleeps after 2.5 s) sent to Art 3 (software GL at ~20 fps).
- Open: B3 real-GPU fps, pluck/assembly (Art 3 v1.5), words (v1.6), word layout + lily polish (Art 2 v1.5), words controls/help (Art 4 v1.5).

## v2.7 (merged geometry-v1.5, rendering-v1.5, interface-v1.5)
- Lily polish (bud, recurve, stamens, spots, leaf variety), `layoutWords` moved to `src/utils/wordLayout.ts` (tests in `tests/utils/`), pluck + assembly + physics fixes, words controls, help card, keyboard/mobile pass, lily examples.
- Checks: tsc clean, 336 tests pass, build OK, meter all pass (lily 7: 119,401 pts, 25: 378,244). Headless Chrome self-check: all pass except 13b (resolution never drops under software GL, 1.00 while moving).
- Real app screenshots checked: lily bouquet, help card. Not verified: real hover/pluck feel, assembly look, GPU fps.
