# Last Work Report — 2026-12-29

## Objective and boundary

Continue the existing source-first plan. This round deepened the foot/toe capture, geometry and contact chain, then traced the shared BVH into fitted clothing interaction, fitted garment ownership, knit damage cache lifetime and dynamics contact patch generation.

This was source research and documentation only. It did not begin Numanoit implementation.

## Verified repository baselines

- Numanoit `main` at round start: `5d41d5e1ebb99c93054655fb21461284bf3e75ac`.
- Humanoit live `main` still equals pinned 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`; no source-pin drift.
- Humanoit recursive tree: 3,097 entries, 159 directories, 2,938 blobs; tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`; not truncated.
- Required Numanoit startup order followed: `WORKING_RULES.txt` → `docs/WORK_PROMPT.txt` → `docs/DOCUMENT_MAP.md` → `docs/WORK_STATUS.md`.
- Current Numanoit live HEAD after this round's documentation writes must be re-queried at the next startup; do not use the round-start SHA as a current ref.
- Inventory: 179/2,938 blobs CONTENT_VERIFIED; 2,759 remain NOT_READ_IN_CENSUS; all 159 directories TREE_TYPE_VERIFIED.

## Newly fully read source and test blobs

Thirteen source files were newly read in full with exact SHA verification against the pinned Humanoit inventory:

- Extremities: `src/extremities/capture.js`, `foot-shape-controls.js`, `index.js`, `nails.js`, `smoothing.js`, `toe-contact.js`, `toe-refinement.js`.
- Clothing/contact: `src/clothing/cloth-contact.js`, `fitted-grip.js`, `fitted.js`, `fitted-patch.js`, `knit-surface.js`, `contact.js`.

Eight test files were newly read in full and SHA-checked:

- `tests/extremities/foot-rig.test.mjs`
- `tests/extremities/nail-seat.test.mjs`
- `tests/extremities/smoothing.test.mjs`
- `tests/extremities/tip-contact.test.mjs`
- `tests/extremities/toe-contact.test.mjs`
- `tests/extremities/toe-gather.test.mjs`
- `tests/extremities/toe-refinement.test.mjs`
- `tests/clothing/fitted-grip.test.mjs`

Previously verified files including `foot-rig.js`, `folds.js`, `pads.js`, `footsie-solver.js`, `relax.js`, `foot-contact.js` and the related lower-leg/plantar sources were reread for dependency/caller context and were not double-counted.

## Findings: Foot/toe subsystem

### Keep three toe constraints separate

1. `pads.js::createToeContact` corrects little-toe/ring-toe skin sample gaps along the posed ball transverse axis, with bounded travel.
2. `foot-rig.js::separate` solves adjacent toe-chain gather/separation offsets under a shared travel budget using alternating pair sweeps.
3. `toe-contact.js::createToeSurfaceContact` performs adjacent toe-patch triangle contact, barycentric/inverse-mobility correction, support-area-weighted bulge return and bounded reprojection.

These have different inputs, scales, output arrays and call timing; they are not one interchangeable solver.

### Capture and motion

- `capture.js::createFootCapture` composes poser, digit-angle, folds and foot-contact adapters and retains a last frame. Pinned code search found only the foot-rig test as direct consumer; no production consumer was established. Do not conflate this helper with seated or Footsie capture dispatch.
- `footsie-solver.js` is a separate motion support route: reconstruct captured toe channels, apply locks/spring, derive ankle/ball/CoP/pole goals, solve support with shared pelvis, evaluate the folded/skinned surface, seat heel/ankle, solve again and apply pad contact.
- `foot-rig.js` prebinds joint/sample/ray/edge/shaft data and per-frame combines spring, toe turn/gather, web fill, fold relaxation, grounding and contact.

### Nail, smoothing and viewport patch

- `nails.js` maps millimetre nail-bed records and last-phalanx frame data into a per-vertex Float32 mask.
- `smoothing.js` accounts for edge-diagonal moment changes, digit displacement smoothing, flexor spring links and material-normal reconstruction.
- `toe-refinement.js` is viewport-only. It creates a separate patch and does not modify authoritative simulation/export/pressure/welded-ID buffers. It uses local toe-region colliders, shared BVH queries and posed plate bounds. Identified consumers: `studio/figure.js` and `app/digit-thumbnail.js`.

## Findings: Shared triangle BVH and fitted clothing

### BVH primitive

`cloth-contact.js` is a cross-subsystem geometry primitive, not a clothing-private adapter.

- Typed-array tree storage includes triangle order, AABBs, centroids, child links and bounds. Build splits along the longest axis, uses up to six triangles per leaf, and falls back to median split for weak progress/deep trees.
- `closest` is branch-and-bound nearest triangle, using AABB ordering and triangle Voronoi/barycentric calculation. Query result fields are mutable on the tree object, so a query context is not reentrant.
- `encloses` performs projected z-axis surface crossing checks; `sweep` traverses segment/triangle candidates and returns travel fraction plus slide support.
- Tree refit/cache ownership is separate from geometry math. Traversal scratch uses a fixed 64-entry stack. These capacities, cache invalidation and caller-owned query result requirements need explicit native contracts.

### Fitted grip and garment lifecycle

- `fitted-grip.js` computes barycentric picks, connected stitch influence, timed pull/release spring, tear shake and swept clearance. Its spring uses up to 240 Hz substeps; clearance uses BVH sweep, up to three slide corrections and a final closest-point query.
- `fitted.js::createFitted` is the runtime owner for shell/mesh/frame, pointer handles/pins, knit session, renderer resources and lifecycle. Public pull/release/pin/slide/tear/repair/reset/dispose methods control the interaction. Rebuild may remap persistent handles/pins and re-run grip preparation. `stopInteraction` cancels held state, clears handles/pins and releases the grip collider; session changes, reset, disposal and hidden-layer routes use this stop path.
- `fitted-patch.js` welds render-face IDs through `baseVertex` and delegates adjacency to `math/mesh.js::topology`. Its connected-patch distance solver is FIFO queue-based edge relaxation with `Math.fround`, not priority-queue Dijkstra.
- `knit-surface.js` owns damage test/session marks, preview/committed state, tears, repair proxy and cache release. `releaseTools` releases both damage chart and stitch adjacency graph; graph lifetime is tied to shell/damage session.
- `fitted-grip.test.mjs` (322 lines) contains 14 source-level regression cases covering seam barycentric pick, tear/opening behavior, timed hold/hysteresis, update-rate invariance, 240 Hz spring at 60/120/240 Hz presentation, gather plane, shake/release, material-point follow, sweep/slide clearance, collider caching/invalidation and sparse BVH refit. Fixtures are synthetic. The test was not executed.

### Cross-subsystem dynamics bridge

- `contact.js::prepareContacts` reads each fitted layer's `gripContacts()` and turns active held/pinned grips into dynamic patch records: center, side, radius, vector, support region and attached-contact callback.
- Pinned code search found `prepareContacts` consumers in `app/committed-body.js`, `motion/preview-section.js`, `motion/sitting-section.js`, `clothing/library-prepare.js` and `app/dynamics.js`; they feed `createDynamics().garments(...)`.
- The currently evidenced chain is pointer/edit owner → grip spring/weights → garment vertex displacement → shared BVH sweep/closest → gripContacts → prepareContacts patches → dynamics garment stage. This proves fitted grip influences body/cloth contact inputs, not only rendered garment vertices.
- This chain's complete producer/consumer/stage ordering across all preview, sitting, export and worker branches remains unclosed.

## Documentation and commits

- Inventory promotion: `6463d3a1446615c5810dc6203e53404715dd412d` (five additional rows, cumulative 179).
- Hair/Clothing specialist fitted lifecycle/contact update: `269b159e44dda31f8dbd4c7ff65cdd70e8a5b8e8`.
- Global plan coverage update: `f1e50fb9f2f12ab265c28fb69bd0306d915740de`.
- Work status refresh: `fade9a4817267e5a3fc690b0f81ab61eb0de59ec`.
- Append-only work log: `135d366a26a6a67d256b6444f3d425a17b640314`.
- First part of this round and earlier foot/toe docs are also recorded in the preceding WORK_LOG entries and specialist audit files.

Updated specialist locations:
- `docs/source-audit/BODY_RIG_POSE_DYNAMICS.md` §§17.8.4, 17.8.9–17.8.10.
- `docs/source-audit/HAIR_CLOTHING_AUDIT.md` §16.2.
- Coverage/gate: `docs/SOURCE_DECOMPOSITION_PLAN.md`.
- Current handoff: `docs/WORK_STATUS.md`.

## Not completed / evidence limits

- No Humanoit tests were executed. Full source reads and test assertions are not a test pass.
- `tests/platform/foot-contact.test.mjs`, `tests/extremities/foot-fields.test.mjs` and broader test fixtures remain to be read.
- `workspace.js`, `rig/garments.js`, and several source callers were fetched or searched only by excerpts; they were not promoted to CONTENT_VERIFIED.
- Dynamic/indirect caller closure, worker cancellation/late-result ownership, preview/sitting/export stage ordering, model-data provenance, asset/third-party rights and independent numeric/visual oracle remain incomplete.
- The `createFootCapture` production consumer remains unproven.
- Whole Humanoit audit is still far from complete: 2,759 blobs remain NOT_READ_IN_CENSUS. Body/Rig/Dynamics remain PARTIAL; Hair/Clothing remain INITIAL SAMPLE.
- No Humanoit assets/binaries were downloaded or copied.

## Required next step

Continue bounded source audit only. Next close the dynamic-contact caller and stage chain: fully read `app/committed-body.js`, `motion/preview-section.js`, `motion/sitting-section.js`, `app/dynamics.js`, the relevant Dynamics Engine garment stage, then inspect worker/session/cancel ownership and the complete `workspace.js` lifecycle. Read and inventory the outstanding foot-contact / foot-fields test sources. Continue remaining SD-0 tree batches and update only full-read, SHA-matched inventory rows.

The global implementation-readiness gate in `SOURCE_DECOMPOSITION_PLAN.md` §8 remains **CLOSED**. No Numanoit C11, HLSL, Win32, D3D, runtime, build or executable test implementation was created.
