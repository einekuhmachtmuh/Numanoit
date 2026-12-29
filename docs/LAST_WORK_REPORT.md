# Last Work Report — 2026-12-29

## Round objective

Continue the existing source-first plan by tracing the foot/toe capture, deformation and contact paths below their object/factory boundaries, and follow the shared triangle-contact primitive across the clothing subsystem. No implementation was started.

## Verified baselines

- Numanoit `main` at the start of this round: `5d41d5e1ebb99c93054655fb21461284bf3e75ac`.
- Humanoit live `main` still equals the pinned 1.4.0 source commit: `b802c2a8429c640fa871c23e3491e76a5778f9f4`. No source-pin drift was found.
- Humanoit recursive tree: 3,097 entries, 159 directories, 2,938 blobs; tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`; response was not truncated.
- Required startup order was followed: `WORKING_RULES.txt` → `docs/WORK_PROMPT.txt` → `docs/DOCUMENT_MAP.md` → `docs/WORK_STATUS.md`.
- The live Numanoit HEAD differed from the older WORK_STATUS entry, so this round used the live ref and refreshed the status document.

## Source and test files fully read

Nine source blobs were newly read in full and exact blob SHA-checked against the pinned inventory:

- `src/extremities/capture.js`
- `src/extremities/foot-shape-controls.js`
- `src/extremities/index.js`
- `src/extremities/nails.js`
- `src/extremities/smoothing.js`
- `src/extremities/toe-contact.js`
- `src/extremities/toe-refinement.js`
- `src/clothing/cloth-contact.js`
- `src/clothing/fitted-grip.js`

Seven test files were newly read in full and exact blob SHA-checked:

- `tests/extremities/foot-rig.test.mjs`
- `tests/extremities/nail-seat.test.mjs`
- `tests/extremities/smoothing.test.mjs`
- `tests/extremities/tip-contact.test.mjs`
- `tests/extremities/toe-contact.test.mjs`
- `tests/extremities/toe-gather.test.mjs`
- `tests/extremities/toe-refinement.test.mjs`

Previously verified `foot-rig.js`, `folds.js`, `pads.js`, `footsie-solver.js` and the relevant specialist sources were re-read to verify dependency edges; these were not double-counted. Caller excerpts were checked in `src/studio/figure.js` and `src/app/digit-thumbnail.js`.

## Technical findings

### Foot capture and motion solver boundaries

- `capture.js::createFootCapture` is a small instance-local adapter that composes `createPoser`, `digitAngles`, `createFolds` and `createFootContact`. A call to `pose(digits)` builds the reference digit angles, runs the poser with reference/correctives enabled but clearance/ground disabled, then runs folds in the same ungrounded rest frame. It retains the last frame and exposes contact apply/pressure handles.
- Exact pinned code search found the direct symbol reference in `tests/extremities/foot-rig.test.mjs` only; no production consumer was established. This must not be conflated with seated or Footsie dispatch in `motion/frame.js`.
- `footsie-solver.js::footsieSolver` is a different motion-track support route. It reconstructs captured digit channels, applies digit/lock/spring controls, derives ankle/ball/CoP/pole targets, computes shared pelvis motion, runs the support solve, evaluates the folded/skinned surface, finds transverse room, seats the ankle/heel, solves again and applies pad contact. It is neither the manual `foot-rig` authoring route nor the test-facing `createFootCapture` wrapper.

### Three non-equivalent toe constraints

Do not combine these into one generic toe-contact solver:

1. `pads.js::createToeContact`: pairwise little-toe/ring-toe skin-sample signed-gap correction along the posed ball transverse axis; bounded displacement is at most 1.95 mm.
2. `foot-rig.js::separate`: whole toe-chain gather/separation projection across adjacent edge/shaft samples, with a shared travel budget and alternating pair sweeps.
3. `toe-contact.js::createToeSurfaceContact`: actual adjacent toe-patch triangle contact. It binds welded IDs into per-digit maps, adjacency and triangle lists; uses the shared BVH; applies barycentric/inverse-mobility correction; redistributes displaced support to mobile one-ring neighbors; and reprojects for at most four passes.

### Manual foot rig, material smoothing and viewport-only refinement

- `foot-rig.js` precomputes side-specific toe ray/surface/wall/edge/shaft samples from anchor, joint transforms, influence IDs, offsets and weights. The per-frame closure composes toe spring, toe turn/gather, chain spacing, web fill, crease relaxation, ground clamp and contact layers. Three.js vector/quaternion types serve as transform/math wrappers around this data-oriented work; they are not the underlying geometry contract.
- `nails.js` maps millimetre nail-bed records and last-phalanx material frames to a per-vertex Float32 mask. `smoothing.js` accounts for edge-diagonal changes in neighbor moments, displacement smoothing, flexor spring adjacency and material-normal reconstruction. Its relevant direct callers include `folds.js`, `foot-rig.js` and `toe-base.js`.
- `toe-refinement.js` is explicitly viewport-only. It produces a separate patch and must not mutate simulation positions, pressure caches, export data or welded IDs. It uses local toe-region colliders, the shared BVH and posed plate bounds to decide whether parent-edge midpoints can be rounded. The identified render consumers are `studio/figure.js::syncDigits` and `app/digit-thumbnail.js`; both own disposal.
- `foot-shape-controls.js` registers controls and computes bounded pairwise gap multipliers; it is control normalization, not a contact kernel.

### Shared cloth BVH and fitted-grip consumer

- `cloth-contact.js` is a shared geometry primitive, not a clothing-private utility. It stores triangle bounds/order/centroids/children in typed arrays, partitions along the longest axis, uses at most six triangles per leaf and falls back to median split when split progress is poor or recursion becomes too deep.
- `closest` is AABB branch-and-bound with nearest-child-first traversal and triangle Voronoi-region closest-point/barycentric calculation. Its face, barycentric and normal/separation values are written into mutable fields on the tree object. This makes the current query object non-reentrant; native code should separate immutable BVH state from caller-owned query scratch/results.
- `encloses` tests candidate surface intersections along the z axis; `sweep` traverses a segment against triangle geometry and returns travel fraction plus sliding support. These are separate operations with different geometric contracts.
- `treeFor` caches by surface identity, verifies source-array identity/count and provides full or localized refit. `bodyColliders` caches posed body collider sets; `gripCollider` creates owner-local filtered skin colliders; `releaseGripCollider` is part of fitted garment lifecycle. Traversal scratch has a fixed 64-entry capacity that must be verified against real topology and made explicit.
- Pinned search shows `layerTree` shared by toe contact/refinement and clothing surface users. `fitted-grip.js::resolveClearance` uses `gripCollider`, repeated `sweep` plus slide corrections and final `closest` separation. `advanceGrip` uses a semi-implicit spring recurrence with up to 240 Hz substeps. It is an interaction/clearance route, not the cloth drape solver.

## Documentation and inventory commits

- Inventory batch: `d8a9041170bc0c3b50bdc36e1ccf1fe0dc1eb573`.
- Body/Rig specialist: `a4020ff745f94cbf5069a69b183538e4e7c75e3a`.
- Hair/Clothing specialist: `b327af12cfea3e3d44efab308b2b80b038a2f7fd`; formatting correction: `807d13d59eee9f9d91571f11ceaaa2277ba127d2`.
- Global plan count: `9ebabfc3f6cb9cd4734649a2b2d667249e402ca6`.
- Work status: `6bf7f0f916f3c953f7a60d9270a83e332c00da88`.
- Work log: `df5a96544346933c20130541db89962944f41e7c`.

`SOURCE_FILE_INVENTORY.csv` now has 174/2,938 blobs marked CONTENT_VERIFIED; 2,764 remain NOT_READ_IN_CENSUS, while all 159 directory entries remain TREE_TYPE_VERIFIED. Exactly 16 rows were promoted this round: nine source blobs and seven test blobs.

## Not completed / evidence limits

- No tests were executed. Full source read and a test file's assertions are not evidence that the tests pass.
- `tests/clothing/fitted-grip.test.mjs` was fetched, but its complete content was not available for full review; it remains NOT_READ_IN_CENSUS. `tests/platform/foot-contact.test.mjs` and `tests/extremities/foot-fields.test.mjs` remain open.
- The complete `fitted.js` pointer/update/dispose/release lifecycle and its UI/animation callers have not been closed.
- The complete `createFootCapture` production caller graph remains unproven. Code-search references are not exhaustive proof of dynamic/indirect call edges.
- Remaining global requirements include all source blob semantic roles, producer/consumer/caller graphs, worker/service ownership, model-data provenance, asset rights, independent numeric/visual oracles and the other Humanoit workstreams.
- Humanoit README states that its original code/documentation are MIT-licensed, while third-party assets/components have separate terms. No model files, binaries or other private assets were downloaded or copied in this round.

## Required next step

Continue SD-0 and do not start implementation. First close the fitted-grip lifecycle by reading `fitted.js` around pointer/update/dispose and fully reading `tests/clothing/fitted-grip.test.mjs`; then finish the foot-contact and foot-fields test/source provenance gap. Continue the remaining repository batches under `SOURCE_DECOMPOSITION_PLAN.md` §6.

The global implementation-readiness gate in `SOURCE_DECOMPOSITION_PLAN.md` §8 remains **CLOSED**. No Numanoit C11, HLSL, Win32, D3D, runtime, build or executable test implementation was created.
