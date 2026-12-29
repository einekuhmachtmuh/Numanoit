# Last Work Report — 2026-12-29

## Round objective and boundary

Continue source-first decomposition by tracing the garment-to-body contact path below the object/factory layer: contact descriptor production, pressure/local-load kernels, mesh refinement, editor workspace ownership, preview/sitting worker lifetime, and preview input/cache identity.

This was source research and documentation only. No Numanoit implementation was started.

## Verified baselines

- Numanoit main at round start: 6ca75e24c4ca5182d8d1f6985e13be44f2ee93fa.
- Humanoit live main remained at pinned 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4; no source-pin drift.
- Humanoit recursive tree: 3,097 entries, 159 directories, 2,938 blobs; tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71; response not truncated.
- Required startup order was followed: WORKING_RULES.txt, docs/WORK_PROMPT.txt, docs/DOCUMENT_MAP.md, docs/WORK_STATUS.md, latest handoff.
- Inventory after this round: 210/2,938 blobs CONTENT_VERIFIED; 2,728 remain NOT_READ_IN_CENSUS; all 159 directories remain TREE_TYPE_VERIFIED.

## Newly full-read source blobs: 26

App/workspace/review:
- src/app/committed-body.js
- src/app/dynamics.js
- src/app/preview-bake.js
- src/automation/review-outfit.js
- src/clothing/garment-tests.js
- src/clothing/layers.js
- src/clothing/library-prepare.js
- src/clothing/workspace.js

Pressure/geometry:
- src/dynamics/bake.js
- src/dynamics/contact.js
- src/dynamics/loads.js
- src/dynamics/local-loads.js
- src/dynamics/pressure.js
- src/dynamics/probe-volume.js
- src/dynamics/refine.js
- src/dynamics/traction.js

Preview/sitting/cache:
- src/motion/preview-decode.js
- src/motion/preview-jobs.js
- src/motion/preview-outfit.js
- src/motion/preview-section.js
- src/motion/preview-store.js
- src/motion/preview-worker.js
- src/motion/section-worker.js
- src/motion/sitting-section.js
- src/motion/sitting-stream.js

Rig/export:
- src/rig/garments.js

Already verified, re-read for context but not counted again:
- src/motion/preview-input.js (was already CONTENT_VERIFIED)
- src/dynamics/engine.js (was already CONTENT_VERIFIED)

## Newly full-read test blobs: 5

- tests/app/committed-body.test.mjs
- tests/clothing/contact.test.mjs
- tests/clothing/stocking-session.test.mjs
- tests/extremities/foot-fields.test.mjs
- tests/platform/foot-contact.test.mjs

All test files were read but not executed. No passing test result is claimed.

## Lower-layer findings

### Contact descriptor and solver split

- contact.js::prepareContacts returns process-local descriptors, not a reusable Contact object: band/waist descriptors, tear-opening patches, grip displacement patches, activeSources, contactAt, contactTime and elastic-edge callbacks.
- The live editor may supply a workspace layer through layerFor; when no layer is available, authored committed damageBake marks provide a fallback. Grip pins/handles and test-session state remain runtime-local and are not persisted in project data.
- createDynamics().garments is a clothing-only solve. It applies pressure/local fields to source skin positions without stance, IK, skinning or leg tissue stages. createDynamics.step runs the pressure stage after the relevant body/leg/sole deformation. reset clears motion and pressure history; clearGarments resets only garment/load recovery.

### Pressure fields and local scalar kernels

- createPressure first builds garment fields, then appends cuff, ring, probe and support-plane fields. It forms a mask and weights, optionally builds a local conforming patch, reconstructs midpoint positions/normals, applies fields to original and parent-generated points, and finishes the patch back into the frame.
- loads.js::createLoadFields maintains per-garment/per-side response arrays, edge bindings and contactTime-driven recovery. Time reversal resets this response history. Band indentation uses a capped exponential response, subject to side, material coordinate, elastic edge, contact and stacking constraints.
- local-loads.js::createLocalLoads maintains a separate grip-state Map, footprint WeakMap, anchor reference and rise/drag scratch. Tear patches move skin along the normal using Float32-rounded rise; grip patches apply displacement vectors through a damped spring with up to 240 Hz substeps and an 8 mm cap. Multiple grips share one travel budget per sample; released state persists until recovery settles.
- The local-load spring moves body skin samples. fitted-grip.js moves garment stitches. These are separate physical paths with different source coordinates, state owners and collision constraints.
- refine.js is a specialized contact-patch geometry kernel: shared-edge midpoint reuse, stable base-vertex prefix, parent-pair topology, one/two-level conforming split, tangent-plane midpoint reconstruction, local normal refresh and coarse/refined normal blending. It is not an opaque Three.js subdivision call.
- traction.js computes pressure-map values using triangle cross-product area weighting and Float64 accumulators.
- The native data contract must distinguish immutable body topology, per-frame masks, temporary patch parent tables, per-garment recovery arrays and per-grip spring state.

### Runtime and caller ownership

- Live editor app/dynamics.js obtains layerFor through clothingWorkspace.contactLayer(id). The workspace gates this interface during publication/moving preview, checks contactCurrent and switches the appropriate committed/draft damage session. contactTime is motion time in milliseconds or performance.now().
- Ordinary preview bake creates a separate Dynamics instance and garment-instance Map per section. Sample ordering is prepareContacts → sim.step → update garment layer; therefore the body pressure solve sees the preceding layer state for that sample. Ordinary section workers terminate after the section finishes.
- Sitting/take streaming reuses persistent section-worker lanes. Each lane keeps a sittingSection closure with its Dynamics instance and garment records across interval jobs. This lifetime differs from regular preview sections. Full-take publication terminates lanes.
- Committed publication/review uses layerFor=undefined. committedBody, reviewOutfit, motion committedTools and library-prepare use committed damageBake/fit data rather than live draft pin/grip buffers. committedBody performs a detached createDynamics().garments pass without mutating authored model arrays.
- clothingWorkspace owns garment runtime records in a closure-private Map. Hide/clear/dispose stops interactions and releases instances. committed(fn) detaches runtime layers, recomputes the committed body/layers, then restores original live records.
- previewJobs separates a worker job from the client connection. An unready cancelled job aborts and terminates its worker; a ready job may be parked in a bounded idle pool. previewBake.detach invalidates generation and releases the client.

### Preview worker input and cache identity

- previewInput constructs explicit body/model/state/item records; it does not serialize the full editor ctx, workspace Map or live garment runtime. Sitting/Footsie add sliced skin influence arrays, dynamic soles and plantar/foot inputs; ordinary routines add only relevant motion toe/pad/leg controls.
- previewOutfit/motionOutfit filter presentation-only garment fields but retain cut, pins/elastic pressure, physical region settings and committed damageBake needed for physical layout/contact. Transient viewport grip/pin handles are not worker input.
- previewBodyKey signs template/routine/engine/physics/filtered outfit/cuff/body version plus SHA-256 digests of relevant body geometry and pose arrays. Hair tracks use a separate key and are stored separately from base body samples. IndexedDB cache revision/layout/generation checks guard stale tracks and atomic generation replacement.

## Documentation and inventory updates

- Inventory update: 29 rows promoted overall this round (26 source blobs and five tests across the main and follow-up reads; the preview outfit/store pair was added after the first count), ending at 210/2,938 CONTENT_VERIFIED; 2,728 remain NOT_READ_IN_CENSUS.
- BODY_RIG_POSE_DYNAMICS.md §§17.8.9–17.8.10 now contains pressure/local-load kernels, caller/workflow modes and preview input/cache boundary.
- APP_WORKSPACE_PERSISTENCE.md §§18.3 and 18.8 now records live garment runtime ownership, contactLayer gating, committed detach/restore and related test-source evidence.
- HAIR_CLOTHING_AUDIT.md §16.2 now records prepareContacts descriptors, direct consumers, live versus committed sources and the Body specialist cross-reference.
- SOURCE_DECOMPOSITION_PLAN.md and WORK_STATUS.md were updated to 210/2,938. Application/Workspace remains PARTIAL; Body/Rig/Dynamics remains PARTIAL; Hair/Clothing remains INITIAL SAMPLE; global implementation gate remains CLOSED.

## Not completed / evidence limits

- app/motion.js was only read in selected ranges around committedTools, solveContacts, bakeMotion and routine lifecycle. It is not a full-file verified source and was not promoted in the inventory.
- Direct consumers were mapped, but all indirect/dynamic imports, UI command/session paths, async cancellation/late-result/error paths, preview/export branches and worker races are not yet exhaustive.
- 2,728 blobs remain NOT_READ_IN_CENSUS. Semantic role verification, generated/vendor/obsolete classification, all asset provenance and rights, and independent numeric/visual oracles remain open.
- No tests were executed. No compiler, build, runtime, benchmark or implementation was performed. No Humanoit assets/binaries were copied or downloaded.

## Required next step

Continue source audit only. Fully read app/motion.js, then close its command/session callers into committedTools, solveContacts and bakeMotion. Follow remaining motion preview input/cache/export callers and worker error/cancel paths. Then continue bounded SD-0 batches and promote only full-read, SHA-matched blobs.

The global implementation-readiness gate in SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED. Do not start Numanoit production C11, HLSL, Win32, D3D, runtime, build or executable test implementation until every §8 requirement passes.