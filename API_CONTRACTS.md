# API CONTRACTS (v1.2)

Owner: ART 1 (Compiler). **The code in `src/contracts/types.ts` is the source of truth.** This file explains the
rules that types alone cannot express. Paste both files into your chat.

## 1. The three entry points

| Module | File | Must export | Type |
|---|---|---|---|
| Geometry (C2) | `src/geometry/index.ts` | `export const geometryEngine` | `GeometryEngine` |
| Rendering (C3) | `src/rendering/index.ts` | `export const createRenderer` | `CreateRenderer` |
| AI / prompts (C4) | `src/ai/index.ts` | `export const ruleBasedInterpreter` | `PromptInterpreter` |
| UI (C4) | `src/components/StudioApp.tsx` | `export function StudioApp(props: { deps: StudioDeps })` | React component |

The compiler's `src/App.tsx` builds `StudioDeps` from the first three and renders `<StudioApp deps={...} />`.

## 2. PointCloud invariants

`validatePointCloud(cloud)` in `src/utils/pointcloud.ts` returns `[]` for a valid cloud. **Geometry must pass it with
zero problems, and renderer test data must too.**

- Arrays: `positions/normals/tangents/colors` = 3·count, `uv` = 2·count, `partIds/groupIds` = count.
- `normals` and `tangents`: unit length (±1e-3). Tangent is perpendicular to its normal (|dot| ≤ 0.02).
- `colors`: sRGB 0..1, **albedo only**. Mild gradients (base darker, tips lighter) are fine; no directional lighting.
- `uv`: both 0..1. `u` runs across the part's width (or around a stem), `v` from base to tip/top.
- `partIds`: `PartId.Petal | Stem | Leaf | Centre | Sepal | Other`.
- `groupIds`: one id per individual petal, leaf, stem or centre. Unique across the whole cloud, including all flowers in a
  bouquet. Use `mergePointClouds` and it handles this for you.
- `count ≤ LIMITS.maxPoints`.
- Point order is unspecified. Do not rely on it.

### Normal direction

A normal points to the *outer/upper* face of the surface (the side a viewer sees on an open flower). Petals are
single-sided in this model. If the renderer wants to shade the back, it flips the normal when facing away.

### Tangent direction

Across the part's width (left to right when you look at the front face with `v` pointing up). For a stem: around the
stem. The tangent is what typography mode uses as the text baseline direction, so it must be smooth across a surface.

## 3. GeometryEngine rules

- Synchronous, pure, deterministic. No `Math.random()`, no DOM, no globals that persist between calls.
- Must not mutate the request.
- Out-of-range numbers are **clamped** to `PARAM_RANGES`. Non-numbers/NaN throw `StudioError('INVALID_PARAM')`.
- `validate()` returns issues for clamped values (as `warning`) and for impossible values (as `error`).
- Until G2/G3: `kind: 'lily'` and `type: 'bouquet'` throw `NOT_IMPLEMENTED` from `generate()` and `estimatePointCount()`, and `validate()` reports a warning.
- If the requested density would exceed `LIMITS.maxPoints`, reduce density to fit. Never throw for size alone.
- `estimatePointCount()` is within ±25% of `generate().count`, and does not do the real sampling.
- Same request => byte-identical `positions`.
- Flower base is at the origin and the stem grows toward +Z. A straight-stem flower's head is within 0.1 of the Z axis.

## 4. StudioRenderer rules

- `createRenderer(container, options)` appends one `<canvas>` to `container` and sizes itself to the container. It
  observes the container size itself (`ResizeObserver`); `resize()` exists for manual calls.
- Throws `StudioError('WEBGL_UNAVAILABLE')` if there is no WebGL.
- `setPointCloud` may be called many times; it must not leak GPU memory (check `renderer.info.memory`).
- The first cloud frames the camera. Later clouds keep the user's camera. `resetCamera()` re-frames.
- Z is up. Orbit controls with damping. Zoom limits that stop the camera going inside the flower.
- `dispose()` is idempotent and leaves no canvas, listeners, animation frames or GPU resources behind.
- Modes that are not built yet (`ascii`, `words`) make `setStyle` throw `StudioError('NOT_IMPLEMENTED')` and leave the stored mode unchanged.
  `RenderStats.mode` is the mode actually drawn.
- Rendering style defaults come from `DEFAULT_RENDER_STYLE`. Unknown/invalid style values are clamped, not thrown.
- The renderer must be able to run with a zero-size container (hidden tab, collapsed panel) without throwing.

## 5. Prompt interpreter rules

- Never throws for ordinary text. Unknown words go into `warnings`. Empty text returns the default rose with
  confidence 0 and a warning.
- Must always return a request that `geometry.validate()` accepts without errors.
- No network calls in v1.

## 6. Contract change process

1. Need a change? Add it to **Contract requests** in your HANDOFF REPORT with the reason.
2. The compiler decides, edits `types.ts`, bumps `CONTRACT_VERSION` (minor for additions, major for breaking
   changes) and records it in `PROJECT_STATUS.md`.
3. Workers never edit `types.ts`, even if they think it has a bug.

## 7. HANDOFF REPORT template

Every worker ends a work session with this, filled in with real information. Paste it back to the compiler together
with the files.

```
HANDOFF REPORT — <role> — <version, e.g. geometry-v1.0> — contract v<CONTRACT_VERSION>
1. Implemented:
2. Files created/modified (full paths):
3. Dependencies introduced (should be none):
4. How to run (exact commands / which dev page):
5. Tests performed (exact commands and the REAL output; say "not run" if not run):
6. Known limitations:
7. Remaining work:
8. Contract requests:
```

## 8. Working with a free Claude account (for workers)

- Start a **new chat per task**. Long chats burn your limit faster.
- Paste in order: your brief → `src/contracts/types.ts` → this file → anything else the brief lists.
- Ask for the work in parts (e.g. maths module, then tests, then dev page). Save each part to disk immediately.
- If a reply is cut off, say: *"Continue from the last complete file. Do not repeat earlier files."*
- Run the code yourself (`npm run typecheck`, `npm test`, the dev page) and paste real errors back instead of
  describing them.
- If you hit your limit, stop and finish after the reset rather than starting over in a new chat with half the context.


## 9. Contract 1.2 additions (all in `src/contracts/types.ts`)

| Addition | Who implements | Notes |
|---|---|---|
| `PointCloud.flowerIds?` (Uint16, per point) | Art 2 fills it (0 for a single flower, index in a bouquet) | `mergePointClouds` carries and offsets it; `validatePointCloud` checks its length |
| `RenderStyle.quality` (`auto/low/medium/high/max`), `physics`, `assembly`, `assemblyMs` | Art 3 reads, Art 4 shows controls | defaults in `DEFAULT_RENDER_STYLE` |
| `RenderStats.quality?`, `resolutionScale?`, `pointsDrawn?`, `plucked?` | Art 3 | optional |
| `StudioRenderer.playAssembly()` | Art 3 | works in points, ascii and words |
| `StudioRenderer.pluckPart(groupId)` / `restorePlucked()` | Art 3 | petal falls and rests at the height of the cut stem ends; no ground object |
| `StudioRenderer.onPetalHover(cb)`, `PetalHover`, `PLUCK_DWELL_MS` (800) | Art 3 emits, Art 4 shows the Pluck button | `null` when the hover ends |

Until Art 3 delivers, the real renderer has stubs: `playAssembly` and `pluckPart` throw `NOT_IMPLEMENTED`, `restorePlucked` and `onPetalHover` do nothing.

`GeometryEngine.generateAsync?(request)` (optional, added with v2.5): same result as `generate` computed in a Web Worker; provided by `App.tsx`. The UI uses it when present.
