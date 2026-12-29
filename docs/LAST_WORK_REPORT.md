# Last Work Report — 2026-12-29

## Scope and pinned sources

Continued source-only decomposition of Numanoit against Humanoit 1.4.0 at azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4. Numanoit main at task start was e526c4ecb3e7b7925aeedf3675e13ab1c8d8a90d. Humanoit main was rechecked and still points to the pinned commit.

Read startup files in required order: WORKING_RULES.txt, docs/WORK_PROMPT.txt, docs/DOCUMENT_MAP.md, docs/WORK_STATUS.md. Read existing Hair specialist audit before selecting the bounded source slice; existing CurveRefiner/AnyHair work was not duplicated.

## Work completed

### Groom refinement and shape authoring

Traced panel.js callers into lock-refine-panel.js and lock-shape.js. Decomposed the Refine recipe into guide-keyed four-integer rows, separate guide-width state, mixed-value pending edits, undo commit, and motion refresh behavior. Read lock-refine.js and its direct curves.js/trim.js consumers: perpendicular gather, two-pass length-weighted soften, deterministic hashed stagger, stable fiberKey mapping, fractional shortened stations and width interpolation.

Separated the browser Shape event adapter (pointer capture, RAF preview, AbortController, cancellation and cleanup) from shape-stroke.js numeric path mapping (camera/root transforms, screen arc-length resampling, Float64 scratch, suffix displacement, fractional-tip correction, integer edit recipe and bounded coalescing).

### Lock preparation and renderer lifecycle

Traced lockInput → lockSession → prepareLocks → worker → buildLocks/cache → hybridHair. Recorded array snapshot ownership, SHA-256 ephemeral cache key, worker coalescing and per-client cancellation, transferable ArrayBuffers, disposable IndexedDB bake cache, old-view preservation, render rollback and resource disposal.

### Adaptive sections and garment support

Traced buildLocks stages: clusterLocks → buildFrames → bakeOptics → buildCards → bakeExposure → bindSections. Decomposed 24-station fibers into 23 spans / six 4-span blocks; 66 octahedral view directions; rest-space section-risk/layout; deterministic 12% exposure budget; packed path/tangent data; view-dependent three-bin union, lane expansion and represented optical mass.

Compared contact.js::contactField with locks/field.js::createLockField. The latter is a per-stream closure workspace with near/far grids, surface topology history, barycentric material correspondence, tangential motion, cache invalidation, gap/project/support queries and reset. Followed support.js CPU helpers into render-shaders.js GLSL and render.js Three texture/geometry/material ownership. Identified source transport quantization and noted it is not directly eligible under Numanoit's no-lossy-quantization policy.

### Regression test sources and inventory

Read nine pinned Hair test sources: lock-refine.test.mjs, lock-shape.test.mjs, lock-bends.test.mjs, lock-exposure.test.mjs, lock-sections.test.mjs, lock-support.test.mjs, lock-field.test.mjs, lock-field-motion.test.mjs and lock-render.test.mjs. These cover synthetic and integration behavior but include shared-implementation comparisons; there is no independent physical/visual/GPU oracle for the complete workflow. No test was executed.

After full source reads and exact pinned blob SHA/size reconciliation, promoted 18 previously unverified inventory rows (nine runtime/source + nine tests). Inventory is now 427/2,938 CONTENT_VERIFIED, 2,511/2,938 NOT_READ_IN_CENSUS, with 159/159 directories TREE_TYPE_VERIFIED. The remaining 2,511 files remain uninspected; no status was inferred from filenames alone.

### Documents updated

- HAIR_CLOTHING_AUDIT.md: added §16.5.11 for the bounded Humanoit Hair refinement/shape/lock/support/section/render trace.
- SOURCE_FILE_INVENTORY.csv: promoted exactly 18 rows after SHA/size verification.
- SOURCE_DECOMPOSITION_PLAN.md: updated Hair evidence and remaining closure; Hair remains PARTIAL.
- SOURCE_LOWER_LAYER_AUDIT.md: updated §16 routing.
- WORK_STATUS.md: updated task-start HEAD, coverage, counts and next steps.
- WORK_LOG.md: appended this round's audit record.
- LAST_WORK_REPORT.md: replaced with this report.

## Remaining work and limitations

This does not close the full Hair workflow. Still pending: all Humanoit panels/edit operations and indirect callers; portrait/game/export; all persistence writers/readers/migrations; every shader/material/pass and native D3D mapping; async worker failure/late-result and resource allocation contracts; independent geometry, motion, visual and GPU readback oracles. AnyHair precision_edits.cpp/precision_postpass.cpp full branch closure and other native translation-unit parity also remain open.

No Humanoit source was changed. No Humanoit tests/build/WebGL shader compilation/GPU readback/benchmark was run. No Numanoit production C11, HLSL, Win32, D3D, runtime, build or test implementation was created or executed. No assets were downloaded.

SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED. SD-0 continues to have priority under §6; 2,511 blobs still need content verification. Production implementation remains prohibited until every global readiness requirement is evidenced.
