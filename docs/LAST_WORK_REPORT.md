# Last Work Report — 2026-12-29

## 工作目標與界線

依 WORKING_RULES.txt 與既有文件路由，繼續拆解 Humanoit Hair 主視窗的 strands renderer、adaptive preview、fine-strand GPU path 與 worker/lifecycle。只進行 source research、inventory 和規劃文件更新；沒有開始 Numanoit production implementation。

## 起始基準

- Numanoit live main task-start HEAD：360e07ef9e64cc63b1a24ab80558960c381ff20e。
- Humanoit：1.4.0，pinned commit b802c2a8429c640fa871c23e3491e76a5778f9f4；重新查詢 live main，未發現 source-pin drift。
- Humanoit recursive tree：3,097 entries（159 directories、2,938 blobs），tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71，未截斷。
- AnyHair upstream pin：baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f，來自 Humanoit NOTICE；本輪未擴張到無 Humanoit consumer evidence 的 AnyHair renderer/card paths。

## 新增完整 read 並核對 pinned blob SHA 的檔案

**Runtime source（18）**
- src/hair-studio/render.js
- src/hair-studio/strand-spans.js
- src/hair-studio/strand-preview.js
- src/hair-studio/strand-preview-worker.js
- src/hair-studio/strand-lookahead.js
- src/hair-studio/strand-order-worker.js
- src/hair-studio/strand-budget.js
- src/hair-studio/strand-preview-order.js
- src/hair-studio/strand-reduction.js
- src/hair-studio/strand-visibility.js
- src/hair-studio/strand-detail.js
- src/hair-studio/strand-light.js
- src/hair-studio/locks/optics.js
- src/hair-studio/root-pigment.js
- src/hair-studio/guide-width.js
- src/hair-studio/headwear.js
- src/studio/rig-light.js
- src/hair-studio/mannequin.js

**Test source（7；讀取，未執行）**
- tests/hair-studio/strand-detail.test.mjs
- tests/hair-studio/strand-preview.test.mjs
- tests/hair-studio/strand-preview-worker.test.mjs
- tests/hair-studio/strand-lookahead.test.mjs
- tests/hair-studio/strand-playback.test.mjs
- tests/hair-studio/strand-suspension.test.mjs
- tests/hair-studio/guide-width.test.mjs

Every one of these 25 paths was read in full and compared with the exact blob SHA from the pinned Humanoit tree before its inventory status was promoted. The SHA ledger is SOURCE_FILE_INVENTORY.csv; the detailed table is HAIR_CLOTHING_AUDIT.md §16.5.6.

## 新增 source findings

1. **Factory/caller boundary** — hair-studio/index.js::hairStudio() is the confirmed production factory caller of render.js::strands(). figure.js composes the scene and panel.js owns editor/UI lifecycle. strands() is a closure-based renderer coordinator/resource owner, not a Hair domain model: it combines draw representation, camera order, GPU resources, preview and lookahead workers, portrait borrowing, suspend/resume and disposal.
2. **Distinct draw representations** — ordinary ribbons, shared ribbons and fine strands have different geometry/data layouts. The fine path consumes cubic Hermite span subdivision, per-camera order and shader reconstruction. They must not be collapsed into one generic strand representation.
3. **Fine-strand subdivision and order** — source uses 24 stations per fiber, 12 phase units per knot interval, 1–12 subdivisions, average target 3, 8192 depth bins and inner/outer order. Span selection and depth sorting are distinct operations; ordering also depends on motion, fractional trim and contact offsets.
4. **Adaptive viewport preview** — private input snapshot → projected Hermite paths → opaque-body raster visibility / 26-direction angular visibility → visibility-weighted span reduction → grouped plan transition. This creates a view-dependent draw plan and does not mutate authoritative fitted fiber arrays.
5. **Separate playback lookahead** — the preview worker computes visibility/LOD. The lookahead worker precomputes playback depth order and validates ticket, plan identity and transition state. Generation IDs and ticket IDs represent different state machines; transferred-buffer ownership and failure fallback also differ.
6. **GPU layout** — fine path prepares rest path + arc length, per-fiber info, optional trim/width, per-guide root length/width, 3D extinction/light volume and per-view span/index maps. GLSL reconstructs curve position/tangent and applies motion/contact/root pigment/light. Three.js texture layouts do not automatically define a D3D11 contract.
7. **Shared lower-level primitive boundary** — locks/optics.js::densityGrid() is consumed by the main fine-strand renderer; bakeOptics() in the same file remains lock-renderer-specific. root-pigment packDye() and guide-width packLockWidth() are separate lock/portrait representations.
8. **Policy consequence** — Humanoit packs transient span/width/pigment data for renderer use. Numanoit explicitly excludes specialized bit-packing and quantization-for-size. A future approved native contract must use explicit semantic fields/arrays and isolate the GPU upload layout from authoritative data.
9. **Adapters** — headwear.js handles beanie/scalp shader clearance; rig-light.js computes studio lighting directions; mannequin.js provides temporary portrait rendering and restoration. These are not guide-generation kernels.

## Test source coverage

The seven test sources inspect span coverage/tip boundaries, subdivision and transition budgets, fractional trim/contact-aware sorting, adaptive worker cache/generation behavior, lookahead ticket/plan invalidation, dense/compact contact paths, renderer resource suspension/resumption, thumbnail failure cleanup, and guide-width/root mapping. These are existing regression assertions, not results from this session. No test was executed and no pass is claimed; independent numeric oracles remain required.

## 文件更新與計數

- HAIR_CLOTHING_AUDIT.md §16.5.6: added exact pinned source/test table, caller chain, draw representation, Hermite subdivision, adaptive visibility/reduction, the two worker state machines, GPU texture/GLSL layout, density/light/root/width data, resource ownership and remaining closure.
- SOURCE_FILE_INVENTORY.csv: promoted 18 runtime source rows to RUNTIME_SOURCE/CONTENT_VERIFIED and 7 test rows to CONTENT_VERIFIED with TEST_SOURCE_OR_FIXTURE retained.
- SOURCE_DECOMPOSITION_PLAN.md: updated Hair evidence, workstream gaps, census and role counts.
- SOURCE_LOWER_LAYER_AUDIT.md: updated the §16 route.
- WORK_LOG.md: appended this source audit record.
- WORK_STATUS.md: refreshed the current task-start HEAD, Hair source coverage, census counts and next work order.

Inventory read-back after the first batch confirmed 345/2,938 CONTENT_VERIFIED and 2,593 NOT_READ_IN_CENSUS; 159/159 directory objects remain TREE_TYPE_VERIFIED. Hair is still PARTIAL. Global SOURCE_DECOMPOSITION_PLAN.md §8 gate remains CLOSED.

## Validation and limits

- Source reads were pinned to Humanoit 1.4.0; all 25 new files matched their recorded blob SHAs.
- Tests were read but not executed. No compiler, build, runtime, benchmark, visual parity or independent oracle was run.
- No Numanoit C/HLSL/Win32/D3D/runtime/build or executable test implementation was created.
- AnyHair native review remains selected ranges, not complete translation-unit coverage. Native-Web.txt was later fully read and inventory-verified; its own notice still leaves exact Emscripten compiler revision and actual binary linkage unconfirmed. Third-party source/toolchain/rights audit remains incomplete.
- Persistent HAI/GLB/project/library/portrait/runtime readers/writers/migrations and full renderer/GPU consumer graph remain open.

## Required next work

1. Continue SD-0 bounded batches: 2,590 blobs remain unverified; update only after complete read and exact SHA match.
2. Close main strands callers through all panel/editor callbacks, other scene/portrait/game paths, export/package and format readers/writers.
3. Complete shader/material/pass/texture/upload/shadow consumers and derive D3D11 formats, synchronization and owner-thread contracts from the exact dependency source.
4. Complete HAI/GLB/project/library/portrait/runtime writer-reader-migration mapping without introducing archive codec or packed persistent fields.
5. Read all remaining AnyHair pinned C++ translation units/helpers, SIMD/scalar/thread/error/allocation/free paths and relevant tests in full.
6. Build independent hand-checkable Hermite/span, voxel splat, counting-sort and visibility fixtures.
7. Do not begin production implementation until every requirement in SOURCE_DECOMPOSITION_PLAN.md §8 passes.


---

## Follow-up — AnyHair actual caller / ABI / native boundary (2026-12-29)

This follow-up extends §16.5.6 rather than replacing its renderer findings.

### Verified Humanoit consumer chain
- readWig() parses OBJ/GLB, evaluates current skinned mesh vertices, flattens positions/indices and may extract a texture flow map.
- import.solve() can short-circuit to surfaceFibers(); otherwise converts coordinates and calls meshSolve().
- meshSolve() owns one cancellable Worker per solve, with AbortSignal/pagehide/180-second timeout/transferable input buffers.
- solver-worker.js selects wasm32/wasm64 and threaded/single-thread mode, copies inputs to WASM memory, invokes mtg_wasm_solve and mtg_wasm_pack_gpu, copies outputs, destroys the native session, and transfers typed-array buffers.
- import.js converts the resulting render/guide paths into Humanoit followMesh() or compressSolve() output.

### Important excluded-path candidate
The worker produces GpuPrepacked and scalp arrays, but sampleFibers(), followMesh() and compressSolve() consume the render/guide arrays and return new objects without propagating groom.gpu or the scalp buffers. No downstream GpuPrepacked/groom.gpu consumer was found in this pinned-tree search. Thus GPU packing/XPBD/strip-index payload is currently generated and transferred but discarded by the verified importer normalization path. It is REVIEW / possible EXCLUDE, not an absolute repository-wide exclusion until all callers are closed.

### Native source boundary
- c_api.cpp and wasm_api.cpp were fetched fully and symbol-indexed, but only selected ranges were semantically reviewed.
- Native ABI has borrowed inputs and opaque owner-managed outputs; individual arrays must not be freed separately, and output views are valid only while the owner remains alive.
- Selected solver stage graph: input/config validation → structural source analysis/canonical frame → flow/features → geodesic solve/flow rectification/path tracing → structural locks/clumps → root grooming/curve refinement → bake/pack/stats.
- wasm_api.cpp separately converts browser textures, handles session lifetime, constructs braid/XPBD guides and applies GPU byte/point budgets, decimation and strip-index generation. This is adapter logic, not the portable solver core.
- Native threading differs by build target: Windows Threadpool, Emscripten pthread range pool, and native std::jthread.

### Build and dependency boundary
- build_wasm.py compiles 22 translation units, including solver, card generation, c_api and wasm_api. Build inclusion does not prove a Humanoit API caller. Current worker evidence covers mesh-to-groom exports; cards remain not-yet-excluded.
- Desktop CMake is a separate MSVC/Win32 DLL path with D3D11 surface acceleration and optional TBB; do not conflate it with the browser WASM runtime.
- Native-Web.txt was fully read (1,920 lines) and SHA-verified. It lists AnyHair/MediaPipe, Eigen, Abseil, TensorFlow Lite, ruy, FlatBuffers, TCMalloc, OpenCV, gemmlowp, Protocol Buffers, XNNPACK, pthreadpool, Emscripten/musl and LLVM notices. Exact toolchain and linked binary inventory remain unconfirmed.

### Updated repository state
- Humanoit inventory: 348/2,938 blobs CONTENT_VERIFIED; 2,590 remain NOT_READ_IN_CENSUS; 159 directories TREE_TYPE_VERIFIED.
- Added HAIR_CLOTHING_AUDIT.md §16.5.7, updated SOURCE_LOWER_LAYER_AUDIT.md §16 route, SOURCE_DECOMPOSITION_PLAN.md, WORK_STATUS.md and WORK_LOG.md.
- New read files include import.js, mesh-solve.js, flow.js, curves.js, types.ts, alembicExport.ts, solver-worker.js, Native-Web.txt, web-assets.txt, src/platform/web/worker.js and mesh-solve.test.mjs. The three new inventory promotions were Native-Web.txt, web-assets.txt and mesh-solve.test.mjs.
- The mesh-solve browser test was read but not executed. No WASM/native build, browser integration, runtime test, benchmark or GPU validation was run.
- Hair remains PARTIAL and global SOURCE_DECOMPOSITION_PLAN.md §8 gate remains CLOSED. No production implementation was started.

### Required next work
1. Complete AnyHair solver translation units and helpers, beginning with spatial/manifold/source analysis, flow/features, geodesic/clumps, strand rooting/root fitting, precision edits/refiner/postpass, facial/structural evidence; include SIMD/scalar, allocation, exception and thread paths.
2. Close all native API exports and Humanoit consumers, including cards and any alternative solver routes.
3. Produce independent fixtures for source classification, flow, geodesic, path tracing, clump/lock synthesis, root fitting, curve refinement and bake/pack.
4. Continue the remaining Humanoit source inventory and close persistent HAI/GLB/project/Alembic consumers.
5. Keep Hair PARTIAL until full caller/source/test/rights/oracle closure; do not pass §8 or start production code prematurely.


---

## Follow-up — AnyHair geometry / topology / Flow / geodesic decomposition (2026-12-29)

- Added HAIR_CLOTHING_AUDIT.md §16.5.8 from the pinned AnyHair v1.3.0 source. It records data ownership and index domains, canonical frame, exact half-edge welding/twin rules, binary BVH/BVH4 and KD support queries, texture/curvature Flow, feature aggregation, face-based Dijkstra, barycentric surface tracing, scalp/core routing, root eligibility predicates, Cards API boundary and test evidence classes.
- Source files were fully retrieved and SHA-pinned; the large spatial_and_manifold.cpp, flow_and_features.cpp, geodesic_and_clumps.cpp, groom_internal.hpp, strand_root_fitting.cpp and precision_postpass.cpp were only semantically inspected in selected ranges. structural_evidence.cpp/.hpp and explicit_root_support.hpp were read fully. This is not a complete AnyHair native audit.
- solve_geodesic() is a face graph Dijkstra using twin/neighbor adjacency and validated links, not vertex graph shortest path. trace_arm() crosses triangle interiors using barycentric derivative and exact edge fractions. scalp_route() reconstructs a support-checked core path and rejects unsafe shortcuts.
- ManifoldTopology creates twins only from exactly two non-degenerate, oppositely directed exterior face incidences; boundaries/non-manifold/same-wound/cavity edges remain cuts.
- Cards v2 exports are a separate MTG_BUILD_CARDS_V2 API. The current Humanoit importer Worker has no observed Cards export call; this does not globally exclude Cards from AnyHair.
- Existing tests were classified as synthetic integration, scalp asset integration, ABI/AST contracts, Cards output geometry, CLI/filesystem and facial integration. No test was run. Independent oracle backlog includes exhaustive BVH, SIMD/scalar parity, topology truth tables, analytical tensor, hinge transport, exact Dijkstra, barycentric crossing and scalp/root support fixtures.
- Updated lower-layer route, Hair status row, plan and WORK_STATUS. Humanoit inventory remains 348/2,938 blobs verified, 2,590 unverified; no new Humanoit blobs were read in this AnyHair-only source batch.
- No build/runtime/benchmark/production implementation occurred. Hair remains PARTIAL; global §8 implementation gate remains CLOSED.


---

## Follow-up — AnyHair clump / root / refinement pipeline (2026-12-29)

- Added HAIR_CLOTHING_AUDIT.md §16.5.9 with the c_api solve-stage order, separate structural/motion lock domains, macro-guide/render-fiber synthesis, master-first root fitting, undercoat candidate generators, constrained fiber sampling/compaction, ordinary RootedRefinement order, optional D3D11 envelope acceleration and hair-card strip bypass path.
- Four large AnyHair translation units were fully fetched and symbol-indexed, but semantic review remains selected-range only: geodesic_and_clumps.cpp, strand_rooting.cpp, strand_root_fitting.cpp, precision_postpass.cpp. Do not interpret file retrieval as complete semantic audit.
- Confirmed ordinary pipeline: structural locks/clump draft → ahoge/bang/crown edits → master/render rooting and undercoat/refill → fit/comb → sibling recovery → silhouette envelope → sampling repair → reseat/pack → tube clearance/compaction.
- Confirmed source.strips branch directly builds painted UV lanes and scalp pins; rooted refinement skips volume comb, sibling recovery, silhouette and sampling repair, running clearance/compaction only.
- Confirmed structural lock, clump grouping, macro guide, render fiber and motion lock IDs are separate index/ownership domains.
- Confirmed refine_silhouettes may use Windows-only non-Emscripten D3D11 GpuSurfaceAccel for large groom counts, with CPU fallback; it is not the browser WASM solver's required backend.
- Humanoit inventory remains 348/2,938 CONTENT_VERIFIED; 2,590 blobs unread. No new Humanoit files were read in this AnyHair upstream batch.
- No build/tests/runtime/benchmark or production implementation occurred. Hair remains PARTIAL; global §8 gate remains CLOSED.
- Next: finish full semantic audit of the fetched TUs and dependencies; inspect precision_edits.cpp, precision_curve_refiner.cpp, facial_hair.cpp and headers; close Cards/facial API callers; produce independent fitting/compaction/clearance oracles.


---

## Follow-up — AnyHair precision edits, CurveRefiner and Facial API (2026-12-29)

- Added HAIR_CLOTHING_AUDIT.md §16.5.10: pre-root ahoge/bang/crown edits, CurveRefiner scratch-state/data responsibilities and constrained path-fitting flow, plus separate AnyHair facial solver API vs Humanoit portrait facial-fibers implementation.
- Full pinned blobs were read and SHA-verified for precision_edits.cpp, precision_curve_refiner.cpp, precision_internal.hpp, facial_hair.cpp/.hpp and wasm_api.cpp; Humanoit portrait/facial-fibers.js was also read at the pinned Humanoit commit. Semantic inspection remains selected-range, not complete per-function audit.
- CurveRefiner run() is materially more than a spline resampler: it preserves root/gather prefix, trims returns, constructs supported comb targets, performs bounded relaxation and elastic/bend fitting, selects controls by geometric error/budget, repairs residual chords/bends and guarantees monotone stream_u. Some helpers and degeneracy cases remain open.
- AnyHair has an independent mtg_wasm_solve_facial()/solve_facial_hair() API. Humanoit uses its own portrait facial-fibers.js path; pinned-tree search found no direct caller of AnyHair's facial API. This is a scoped negative finding, not global upstream exclusion.
- Humanoit inventory stays 348/2,938 verified and 2,590 unverified; this upstream source batch did not add Humanoit inventory rows.
- No tests/build/runtime/benchmark/production implementation ran. Hair remains PARTIAL; global §8 gate remains CLOSED.
- Next: complete CurveRefiner helper semantics, pre-root edit fallbacks, native facial consumers and all remaining solver translation-unit/helper/SIMD/thread/allocation paths; build independent numerical fixtures only after kernels are fully specified.
