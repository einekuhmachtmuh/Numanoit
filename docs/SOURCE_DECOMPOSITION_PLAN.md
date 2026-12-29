# Humanoit 全 repository source decomposition 藍圖

狀態：**AUDIT IN PROGRESS；尚未授權開始 Numanoit production implementation。**

本文件是全 repository 的總體 audit plan 與 coverage register。它要求先追查 Humanoit 的實際功能、資料流、依賴與底層運算，再決定 Numanoit 的 native replacement。各模組詳細 downstream source facts 由 SOURCE_LOWER_LAYER_AUDIT.md 索引至 docs/source-audit/ specialist files；MHR_SOURCE_TRACE_PLAN.md 擁有 upstream primitive semantics；TRANSLATE.md 與 FILE_FORMAT_DESIGN.md 分別擁有 dependency/platform 與 native format design。本文件只追蹤整體覆蓋度、相依順序與實作前 gate。

## 1. 固定 source baseline 與 inventory 範圍

- Humanoit repository：azakhary/humanoit。
- 本輪 pinned source：Humanoit 1.4.0，commit b802c2a8429c640fa871c23e3491e76a5778f9f4（release commit，2026-12-27）。
- Recursive tree：3,097 entries，159 directories，2,938 blobs，API 回應 truncated=false；Humanoit root tree SHA：9f87847df26956b0fce3f41dcf651f7eb47c0d71。
- Tree census：src/ 1,453 files；tests/ 743；scripts/ 388；services/ 80；public/ 150；docs/ 39。以上是 tree metadata 統計，不代表每份檔案已閱讀。

所有 3,097 個 tree entries 都必須進行用途分類；所有會影響核准產品功能、資料格式、依賴、security、build 或 redistribution 的 runtime source、scripts、tests、assets manifest 與 service entry points 必須追到實際 producer/consumer。對圖片、模型、字型或其他大型資產不要求逐 byte 逆向，但必須列出 manifest、用途、hash/version、來源與授權狀態；不能因 tree 已枚舉就視為完成。

## 2. 逐功能追溯模型：從 UI 一直追到 scalar / OS boundary

每條必要 workflow 都要建立可驗證路徑：

application entry → UI / command → feature controller → domain orchestration → data/schema owner → algorithm → primitive arithmetic / data movement → library/framework/OS API → worker/service boundary → persistence/export → tests/fixtures

每個 feature 至少回答：

1. 使用者操作從哪個 editor entry point 開始？有哪些 feature flags、engine branches、preset modes 和 failure routes？
2. 每一層呼叫誰、傳入哪些資料、輸出由誰消費？列出 direct 與 indirect callers，包含 function references、callbacks、worker messages、event bus、dynamic imports 與 generated tables。
3. 真正 authoritative state 是什麼？哪些只是 preview、render mesh、cache、derived values、temporary workspace 或 export adapter？
4. 每一個 data field 的 dtype、count、stride、index space、coordinate frame、unit、precision、normalization、sentinel、range 和 version 是什麼？
5. 演算法每一步如何運算？將高階 API、object method、matrix/vector method、geometry helper、shader function 下沉到可獨立驗證的 scalar formula / array loop / memory operation。
6. 第三方 library 做了哪些工作？追到實際版本 source，而不是停在 import 名稱或 API 文件；不能移植的部分要標明 replacement 或 exclusion。
7. Worker/service/process 做什麼？其 input/output protocol、thread ownership、cancellation、cache、error propagation、external executable、license/runtime dependency 是什麼？
8. 哪些 data 被存檔、壓縮、量化、轉碼或丟棄？writer/reader 是否對稱？是否有 migration 或隱式 fallback？
9. 哪些 tests 真正覆蓋這條行為？test fixture 是獨立 oracle 還是從被測函式生成？哪些 correctness、error、boundary、regression、visual/performance 情況缺失？
10. Native replacement 是 REIMPLEMENT / NATIVE REPLACEMENT / OPTIONAL / EXCLUDE / OPEN DECISION 哪一類？理由與不支援時失去的功能是什麼？

只讀入口函式或只看類別名稱不算完成；只看一個 wrapper 的 API 也不算追到底層。開始新一輪 source reading 前，先查 DOCUMENT_MAP 與既有 specialist evidence；已有相同 source pin、path/symbol 和 consumer 分析時先重用，再只補缺漏或版本差異。新證據原則上回填既有 feature section，不按日期建立重複章節。

## 3. 去物件化與底層化規則

### 3.1 Class / object / closure

- 將 class instance 狀態攤平成明確 data record、contiguous arrays、index tables 與 caller-owned workspace；method 轉成純函式或明確 state-transition functions。
- 將 constructor、factory、hidden closure state、implicit lazy initialization、cache ownership 和 dispose lifecycle 拆成明確 init/update/reset/destroy contracts。
- 將 polymorphism / subclass override 轉成 enum/tag + explicit dispatch table；只有確實需要動態替換時才保留 dispatch。
- Object graph 轉成 stable integer IDs、parent/index arrays、spans、CSR 或 SoA；不以每個 vertex/joint/particle/pattern point 建立 heap object。
- 對每個 conversion 說明誰擁有原始資料、轉換何時發生、是否複製、何時可釋放、是否破壞 identity 或精度。

### 3.2 Mathematics / geometry / renderer

- Three.js Vector/Quaternion/Matrix 方法逐個還原成 component scalar operations；必須核實 layout、multiplication order、normalization、zero/NaN policy、coordinate handedness 和 rounding。
- Catmull-Rom / Bezier / Frenet / parallel-transport frame / closest-point / triangulation / BVH / skinning 等 helper 必須追到公式、資料結構、迴圈順序、termination、epsilon 和 degenerate cases。
- Three.js BufferGeometry、Material、Mesh、Group、Bone、Skeleton、AnimationClip 等是資料／render adapters；原生設計使用 mesh arrays、material descriptors、draw packets、joint/animation channels，不複製 scene object graph。
- GLSL shader 將逐 material/pass 追查 vertex attributes、uniforms、textures、blend/depth/raster state、color-space、shadow and post-processing dependencies，再獨立轉成 HLSL contract；不可只翻譯 shader 字串。
- WebGLRenderer、DOM、OrbitControls、requestAnimationFrame 等 platform wrapper 必須分離成 Win32/D3D11 lifecycle、input state、camera math、render scheduling；不是一比一照搬類別。

### 3.3 Concurrency / persistence / service

- Worker、Promise、message channel、shared buffer、cancel token 和 cache lock 轉成明確 job graph、input/output ownership、completion/error state、join/cancel semantics。
- IndexedDB/localStorage/File System Access API 追到所有 keys、stores、versions、migration、atomic writes、autosave/recovery，然後才決定 Win32 filesystem replacement。
- Network/Companion/MCP/NeDO/ML provider 路徑要分清 local algorithm、remote service、optional tool 和 external process；不能把 subprocess 的輸出當作 native algorithm 已移植。
- Archive/codec 僅作 legacy behavior evidence；Numanoit 不提供 compression/decompression。需要舊檔案轉換時另立 external converter script，見 FILE_FORMAT_DESIGN.md。
- JSON 依 WORKING_RULES.txt 分類：native project/settings/index/cache/internal messages 一律 binary-only；保留資訊須不可推導且屬核准功能，否則刪除。GLB 2.0 JSON 僅為外部標準邊界；legacy .humanoit JSON 只可經另行核准的 offline converter 讀取。每條 JSON source 都要追 writer/reader/consumer，不能只統計副檔名。

## 4. Whole-repository workstreams

| Workstream | Tree scope / key areas | Required trace |
|---|---|---|
| A. Entry / UI / application state | src/start.js、src/app/ (284)、src/wizard/ | app entry points、editor routes、commands、panels、gesture/input ownership、dirty state、undo/redo、settings、feature flags |
| B. Body / character / MHR / Epic / DNA | src/body/ (10)、character/ (53)、epic/ (41)、dna/ (14) | parameter mapping、shape/morph、FK/LBS、correctives、pose/translation、Epic-specific model and controls、DNA import/export、profile data |
| C. Head / face / portrait / skin | src/head/ (63)、portrait/ (79)、skin/ (28)、lips/ (20) | anatomy/tissue/surface、facial landmarks and handles、eyes/teeth/lips、groom/fibers、skin/material/texture maps、facial animation |
| D. Hair authoring / groom / render / motion | src/hair-studio/ (132)、portrait/、studio/ | guide/strand schema、preset generation、flow/surface attachment、frame transport、lock grouping、groom editing、mesh import/solver、render fibers/shadows、dynamics、cache/export |
| E. Clothing / pattern / sewing / cloth | src/clothing/ (173)、wardrobe/ (7)、skirt/ (2)、extremities/ (92) | 2D pattern geometry、panel/seam/tack graph、triangulation/welding、garment construction/fit、fabric fields、contact/BVH、drape/cloth solver、shoes/hosiery/accessories、render/export |
| F. Rig / pose / IK / animation / motion | src/rig/ (31)、posing/ (21)、motion/ (48)、app pose tools | joint hierarchy、control frames、IK constraints、pose mixing、tracks/interpolation、retargeting、face/body/hair/garment playback、export skeleton |
| G. Dynamics / biomechanics | src/dynamics/ (44) | independent Humanoit mechanics、contact/support/wrench、tissue/fiber/foot solvers、fixed timestep、stability、bake/caches |
| H. Conform / fit / scan / auto-align | src/conform/ (50)、src/app/auto-align/ | scan import、landmark projection、surface registration、fit solvers、photo workflows、worker staging、provider/model dependency |
| I. Renderer / material / precision / shaders | src/studio/ (56)、precision/ (35)、assembly/ | scene/figure assembly、material construction、GLSL programs、geometry attributes、lighting/shadow/SSS/transparency、bake/export pipelines |
| J. Platform / storage / formats / migration | src/platform/ (39)、src/state/ (11)、src/app/storage.js and project modules | file ownership、IndexedDB/localStorage、project records、legacy migration、binary layouts、GLB/OBJ、writer-reader symmetry、security |
| K. Automation / services / Companion / MCP | src/automation/ (51)、services/ (80)、companion/ (19)、mcp/ (5) | JSON-RPC/MCP、protocol schema、auth/session、local ports、external executables、remote APIs、Python/Node/CUDA/ML boundaries |
| L. Build / scripts / tests / assets / rights | scripts/ (388)、tests/ (743)、public/ (150)、skills/ (23)、manifests/docs/config | all generators/packers/migration tools、test linkage/coverage、asset manifests and provenance、licenses/notices、build and release dependency |

Numbers in the table are directory file counts from the pinned tree; overlapping references between workstreams are intentional and are not additive totals.

## 5. 目前 source audit coverage register

Status vocabulary: NOT STARTED / INITIAL SAMPLE / PARTIAL / SOURCE-TRACED / TEST-SPECIFIED / ACCEPTED / EXCLUDED. SOURCE-TRACED means the relevant workflow call graph and lower-level operations are documented; it does not mean Numanoit tests pass.

| Workstream | Current evidence | Status | Main remaining closure |
|---|---|---|---|
| Tree census | recursive tree enumerated, 3,097 entries, not truncated; path-based CSV candidate ledger created | INVENTORY COMPLETE | content-verify every file role and connect runtime files to feature/workflow |
| Application/Editor/Workspace | start.js dispatch; full 1,079-line editor motion construction/setup/tab/project/draw paths; full preview-toolbar/settings/session/projects/parts/foot-tests/automation/controls/dialogs/shell; workspace/undo/autosave/recovery and project backends | PARTIAL | remaining editor event/callback routes, all other tool/panel/MCP callers, complete async race/cancel/error/late-result coverage, every storage writer/reader/migration and worker/service edge |
| Body/MHR/Momentum | MHR upstream primitives; Humanoit engine split; Momentum 127-joint rig/sparse shape-pose/8-weight skinning; Epic pose/deform; procedural clip sampler, routine composition, internal retarget FK + PBIK; lower-leg/calf/plantar kernels; face performance + depth registration path; 29-control/204-channel/45-identity mapping; offline pose fitting generator and generated-data provenance; rig-controls metadata boundary; reusable evaluator-buffer ownership | PARTIAL | complete model-data provenance/rights, all pose/body/face callers, external GLB/FBX parser internals, remaining shape/crease/forefoot branches, independent numerical fixtures and runtime parity oracle |
| Head/Face/Portrait/Skin | face performance measurement/binding/filtering, MediaPipe adapter, depth raster registration/expression basis, body/face track import and voice channel attachment samples | INITIAL SAMPLE | sculpt/landmark/material/texture/eye/lip graph, model/raw-channel mapping provenance, every face capture source, independent coordinate/measurement oracles and reader/writer closure |
| Hair | prior authoring/lock/session/cache/worker/build/game/portrait and renderer samples; §§16.5.7–.10.7 cover AnyHair mesh/WASM boundary, geometry/BVH/Flow/geodesic, structural locks/root fitting, CurveRefiner, complete in-file precision_edits.cpp function semantics, all six RootedRefinement stages, CPU tube/envelope checks and D3D11/HLSL resident envelope backend; §16.5.11 traces Humanoit Refine/Shape UI → guide-keyed edit arrays → follower gather/soften/stagger → stable fiber IDs/trim → worker/cache/session lifecycle → rest-space risks/exposure/section layout → moving garment support/material flow → view-dependent lane selection → GLSL resource disposal, including 9 pinned regression tests read | PARTIAL | cross-translation-unit helpers/callers; geodesic_and_clumps.cpp, strand_rooting.cpp, strand_root_fitting.cpp and facial_hair.cpp semantic closure; scalar/SIMD and CPU/GPU parity; parallel_ranges/thread/allocation/error/overflow/resource lifecycle; all Humanoit Hair panels/edit operations/callers/readers/writers/migrations; portrait/game/export and remaining shader/material/pass/D3D mapping; dependency/toolchain/rights; independent geometric, motion and GPU oracles. This slice does not close Hair or substitute for SD-0 |
| Clothing | sampled pattern/mesh/weld/contact/backend and fitted lifecycle; §16.2.1 Couture; §16.2.2 Loose/pattern route; §16.2.3 tailored /api/clothing/bake from workspace/closure through solve.py, C++17 body BVH, NeDO flat buffers, NumPy references and selected C99 kernels; 28 relevant test cases read, not run | INITIAL SAMPLE | remaining createLayer callers and wardrobe variants, full NeDO C99/TU + ABI/worker closure, all readers/writers/cache migrations, renderer/material/shader stages, CPU/C/MLX parity, rights and independent numeric oracles |
| Rig/Pose/Motion | motion facade and full editor/UI/settings/project/keyboard caller chain; Idle/routine/GLB-FBX/Creator sequence; worker preview cache; contact history and deterministic bake; face-performance/depth/voice/prompted clip branches; capture/Companion service source; lower-leg and plantar kernels | PARTIAL | remaining indirect callers/dynamic imports, MediaPipe/ONNX/GLTF/FBX runtime internals, camera/depth device adapters, every worker late-result/error branch, clock/coordinate/channel schemas, format writers/readers, rights and independent solver fixtures |
| Dynamics | bodyMomentum/centredMomentum and support-audit; lower-leg bind/surface modes, calf fibres and temporal state; reduced-order calfSolid and separate full-space calfVolume; plantar 8-patch/11-chamber contact; kneel contact; sole/COP and ankle mechanics; dynamics engine leg-stage ordering | PARTIAL | complete capture/toe/manual-foot callers, worker/service event closure, parameter provenance, solver edge cases/stability and independent oracle matrix |
| Conform/Scan/Auto-align | selected projection/control consumers | INITIAL SAMPLE | full scans, landmark workers, fitting solvers, external model/provider and UI paths |
| Studio/Renderer/Shaders | selected stage/figure/fabric and Three.js scene objects | INITIAL SAMPLE | all GLSL programs, passes, materials, texture maps and frame scheduling |
| Platform/Storage/Formats | project ZIP reader/writer, IndexedDB/File System Access, Companion/local service adapters, Creator binary cursor, Momentum FMR archive reader and separate package transport/integrity/worker-read boundary | PARTIAL | every schema migration, asset producer/consumer and production caller of the embedded page reader, GLB extension, filesystem edge case and project recovery route |
| Automation/Services/Companion/MCP | Companion browser/server/native bridges and allowlisted loopback voice/prompt routes traced for motion/voice; earlier MCP/service samples remain representative only | INITIAL SAMPLE | all MCP tools/schemas/permissions, all Companion services/processes, service auth/error/rate/upgrade matrix, external provider dependencies and executable/license closure |
| Scripts/Tests/Assets/Rights | tree counts; representative test/source references; body pose generator and selected body/platform regression tests read | INITIAL SAMPLE | classify all files, map each accepted feature to independent tests and asset/license evidence; tests remain unexecuted |

The statuses deliberately distinguish a directory census from source-level understanding. No row becomes SOURCE-TRACED merely because files are listed or a search result matched.

## 6. Work package sequence

| Package | Order / dependency | Output |
|---|---|---|
| SD-0 | Start here; fixed source pin | path-based inventory ledger for all entries (created; provisional); then content-verified roles, file-to-feature mapping, source/test/assets/rights index |
| SD-1 | After SD-0 | app entry, commands, UI, settings, preferences, gesture and lifecycle graph |
| SD-2 | Body/MHR plus Head/Face | lower-level algorithm and data flow; upstream reference differences; self-owned synthetic fixture specifications |
| SD-3 | Hair authoring/render/motion | guide geometry, frame transport, strand hierarchy, groom state, workers, shaders, solver interfaces, persistence |
| SD-4 | Clothing pattern/sewing/garment | panel/seam graph, curve sampling, triangulation, weld, fitted coordinate mapping, procedural couture cuts, regular/suspended/wrap and loose-pattern/NeDO paths, display-vs-simulation ownership, contact/support, preview and backend/process boundary |
| SD-5 | Rig/pose/IK/motion/dynamics | joint/control frames, solvers, interpolation, contact, simulation, cache/export |
| SD-6 | Conform/scan/auto-align | geometry/projection/fitting mathematics, external ML providers and UI |
| SD-7 | Studio/material/shader/render | stage/figure assembly flattened to draw data, complete shader/pass inventory and HLSL responsibility |
| SD-8 | Platform/storage/formats/migration | persistence, recovery, binary-only native schemas, GLB JSON boundary, writer/reader closure, separately approved legacy JSON conversion or exclusion |
| SD-9 | Automation/services/scripts/tests/assets/license | protocol and process graph, test matrix, asset provenance, build/release impact |
| SD-10 | Cross-feature closure | full indirect call graph, data ownership matrix, duplicated/derived data map, dependency-removal consequences |
| SD-11 | Readiness review | per-feature source-traced decisions, explicit remaining exclusions and approved native implementation contracts |

Do not skip ahead because one subsystem looks easier. Work packages can run in parallel only when their source dependencies and data contracts are independent; the implementation gate remains global.

SD-0 execution policy: process bounded directory batches against the fixed tree/commit, rather than treating the inventory as a one-time filename exercise. Prioritize root manifests/build configuration and entry points, then required Option B source workflows and their dependencies, followed by services/platform code, scripts/generators, tests/fixtures, assets/manifests/rights, and remaining documentation/vendor/obsolete content. For each batch, read each selected blob in full, record its exact path and blob SHA, classify its semantic role, connect it to its producer/caller/consumer/test or explain why it has none, and update only the corresponding inventory rows. A path/extension guess, search excerpt, directory listing or source link is not CONTENT_VERIFIED. Keep uninspected blobs as NOT_READ_IN_CENSUS; update coverage counts only after a complete read-back check. This batching policy does not weaken gate §8.1: every blob must eventually receive a content-verified role or an evidence-backed obsolete/unknown explanation.

## 7. Per-module evidence record

Every source module or indivisible feature slice gets an entry with:
- an explicit peel-down chain: user action/entry point → feature controller → adapter/wrapper → orchestration → algorithm → math/geometry primitive → scalar operation, array loop, memory movement or opaque external boundary; include exact path/symbol at each observed edge;
- a role label for each layer: UI/authoring, state transition, data conversion, algorithm, cache, renderer adapter, resource owner, worker/service transport or external dependency. Do not infer roles from names alone;
- the terminal operation actually observed. For an opaque, generated, native, GPU or proprietary boundary, state what cannot be inspected and mark the unresolved scope rather than claiming the source has been traced to the bottom;
- for mathematical kernels: formulas, loop/order of accumulation, data layout/stride/indexing, precision, units, coordinate frame, normalization, epsilon and degenerate/NaN behavior, plus all relevant callers;
- for OOP/framework removal: separate stored state from behavior, expose hidden closure/object state and lifecycle, identify allocation/copy/cache behavior, and test whether the same primitive is used by all backends before proposing a shared kernel;
- for CPU/GPU paths: trace CPU preparation, upload/layout, bindings, shader inputs, per-stage operations, synchronization and output consumers; shader text alone is not a complete rendering contract;
- for asynchronous paths: trace callback/event registration, worker messages, cancellation, completion/error propagation, ownership transfer and persistence effects.
- source repository, commit, path and exact symbol/range;
- user-visible workflow and all entry points;
- caller/callee graph including tests, workers, callbacks and dynamic paths;
- data schema, dtype, dimensions, stride, index tables, units, coordinate spaces and version;
- algorithm sequence reduced to scalar operations / array loops / buffer movement;
- third-party source version, used API subset, hidden allocation/lifecycle and license;
- state owner, workspace/cache lifetime, thread/process ownership and failure cleanup;
- persistence/export/cache transformations and exact writer/reader;
- tests and independent fixture/oracle; untested cases;
- native decision, excluded behavior, compatibility loss and unresolved evidence.

If a field cannot be established, mark UNKNOWN / PENDING; do not fill it using what would be convenient for the native design.

## 8. Global implementation-readiness gate (hard stop)

**No Numanoit production source implementation may begin before this gate passes.** This includes C11 runtime modules, HLSL, renderer shell, application shell, format parser/writer, solver modules, build integration and executable tests. This hard stop replaces earlier notes that allowed the Win32 shell or static renderer to be developed in parallel with source audit.

Gate requirements:
1. All 3,097 entries in the pinned Humanoit tree have a content-verified role classification (runtime source, build/source generator, test, document, asset/data, license/notice, third-party/vendor, deployment/tool, or obsolete/unknown with explanation). The CSV path/extension role candidates and NOT_READ_IN_CENSUS markers are not sufficient to pass this requirement.
2. Every workflow required by approved Option B has mapped entry points, direct/indirect callers, state/data owners, readers/writers, worker/service boundaries, actual third-party consumers, and relevant tests.
3. All computational stages intended for native replacement have been reduced to inspectable algorithms and primitive data operations, with units, coordinate spaces, ordering, precision, error cases and ownership specified.
4. All OOP/framework wrappers on those paths have been classified as data model, algorithm, renderer adapter, UI adapter, resource owner or external integration; hidden state and allocation/lifetime requirements are explicit.
5. Every external dependency has a consumer list and decision; every model/package/asset has a rights/provenance decision or is excluded.
6. All persistent schemas and format transformations on required workflows have writer/reader/migration coverage; Numanoit compression remains OUT OF SCOPE and external conversion is separately specified.
7. Test inventory is linked to source behavior; missing independent oracles, fixtures, error/boundary coverage and visual regression requirements are listed.
8. Each required feature has a signed-off REIMPLEMENT / NATIVE REPLACEMENT / OPTIONAL / EXCLUDE decision and a native acceptance contract; remaining unknowns are either closed or explicitly excluded from the first target.

The gate does not require reproducing every optional marketing, telemetry, commerce, cloud, ML or Companion feature. It does require classifying them and proving that excluding them does not silently remove a feature represented as required. Any unresolved required workflow blocks production implementation. Passing this gate is a planning/evidence milestone, not a claim of runtime parity.

## 9. Relationship to specialist plans

- Body/MHR source facts and numeric differences: MHR_SOURCE_TRACE_PLAN.md.
- Humanoit downstream callers and feature evidence: SOURCE_LOWER_LAYER_AUDIT.md index → source-audit/BODY_RIG_POSE_DYNAMICS.md, RENDERER_NATIVE_BOUNDARIES.md, FORMAT_STORAGE_CONSUMERS.md, HAIR_CLOTHING_AUDIT.md, APP_WORKSPACE_PERSISTENCE.md.
- Whole-repository dependencies, browser/platform and license overview: TRANSLATE.md.
- Native body flat-data/kernel extraction: NATIVE_REIMPLEMENTATION_PLAN.md.
- File format and external converter boundary: FILE_FORMAT_DESIGN.md.
- Product phase/acceptance: IMPLEMENT_PLAN.md. Phase 0 now means this global audit gate; later phases cannot start until it passes.

## 10. Current state

- Humanoit pinned tree census: COMPLETE; content-verified coverage is 446/2,938 blobs and all 159 directory types are verified; 2,492 blobs remain NOT_READ_IN_CENSUS; remaining file-role/content audit and source/call graph audit: PARTIAL.
- Application/Editor/Workspace: PARTIAL; this round fully read motionPlayback callers through editor, shell/dialog event dispatch, toolbar, settings/session, projects, panels, foot tests and automation review. All other callers, indirect callback paths, races and asynchronous failure branches remain open.
- Body/MHR: PARTIAL; the 2026-12-29 follow-up read the Momentum engine facade, 29-control normalization and 204-channel/45-identity mapping, the MHR-derived offline pose-data generator, rig-controls metadata projection, FMR1 reader checks and body evaluator buffer reuse. Static pose arrays depend on external MHR rig.npz and are not reusable Numanoit data. Remaining model-data provenance/rights, all callers, lower-level shape/crease/forefoot closure and independent fixtures remain open.
- Rig/Pose/Motion and Dynamics: PARTIAL; this round read full app motion facade and editor/UI caller chain, procedural/sequence, face/depth/voice/prompt branches, Companion bridges and contact/bake handoff. GLTF/FBX/MediaPipe/ONNX dependency internals, all indirect callers, worker failure paths, format closure, provenance and independent oracles remain open.
- Platform/Storage/Formats: PARTIAL; this follow-up separated FMR1 decoding from package transport, inspected manifest size/SHA checks and the worker read bridge. The production caller of the embedded page reader was not established. Every schema migration and producer/consumer edge remains open.
- Clothing: INITIAL SAMPLE; §16.2.1 traces a selected Couture generator/sheet path; §16.2.2 adds Loose closure/runtime ownership, display-vs-authoritative mesh separation, multi-sample preview attachments and the sewn-pattern NeDO/Warp/MLX route. §16.2.3 now traces the tailored /api/clothing/bake path through workspace/closure, solve.py, C++17 Body BVH, NeDO flat arrays, NumPy references and selected C99 interfaces. 28 related test sources have been read, not executed. Remaining: all createLayer/wardrobe callers, complete NeDO C99/ABI/worker closure, storage/cache migrations, render/material/shader stages, numerical parity, rights and independent oracles.\n- Hair: PARTIAL; prior batches cover authoring/lock/session/cache, game/portrait, renderer, import/ABI and native stage graph. §16.5.8–§16.5.9 decompose geometry/Flow/geodesic, structural locks/clumps, root fitting, undercoat, compact fibers and RootedRefinement. §16.5.10.1–.5 covers pre-root edits and the facial API split; §16.5.10.6–.7 now trace CurveRefiner run/recovery helper semantics, caller-owned scratch, BVH/BVH4 support predicates, every in-file precision_edits.cpp function body and its candidate/rollback rules. §16.5.9.9 now covers all six RootedRefinement stages, sampling donor recovery, point packing, final authored/inferred tube clearance, output remapping and the D3D11/HLSL envelope backend. This remains partial cross-translation-unit semantic coverage, not full Hair closure. Remaining: external helper/caller closure; other native translation units; parallel/thread/error/allocation behavior; SIMD/scalar and CPU/GPU parity; all facial/Cards API callers; full Humanoit UI/editor/scene/export/persistence consumers; shader/material/pass and D3D upload/synchronization; dependency/toolchain/rights; independent numerical and visual oracles. Clothing remains INITIAL SAMPLE; pattern/garment/backend closure remains open.
- Head/Face/Portrait/Skin remains INITIAL SAMPLE beyond the sampled performance/depth/voice branch; Conform/Scan and Studio/Renderer remain INITIAL SAMPLE; Automation/Services/Companion/MCP remains INITIAL SAMPLE beyond the traced motion/voice relay.
- Numanoit production C/HLSL/build/test/runtime implementation: NOT STARTED.
- Compression/decompression in Numanoit: EXCLUDED; external archive conversion: PROPOSED, not implemented.

 
### 1.1 Machine-readable inventory ledger (SD-0, provisional)

- Ledger: [SOURCE_FILE_INVENTORY.csv](SOURCE_FILE_INVENTORY.csv)
- Rows: 3,097, including all 159 Git tree objects (directories) and 2,938 blobs (files); each row includes path, Git object type/mode/SHA, size where applicable, role candidate, classification basis and content-review status.
- The current role candidate has been assigned by repository path, filename convention and file extension. It is a first-pass inventory aid, not semantic classification from reading all file contents.
- Directory rows: all 159/159 tree objects now carry TREE_TYPE_VERIFIED, based on the pinned recursive tree object type; this verifies directory identity only, not descendants' semantic content.
- Blob rows: 446/2,938 carry CONTENT_VERIFIED after full content reads; 2,492 remain NOT_READ_IN_CENSUS. The latest follow-ups verified 21 format/data blobs, 18 Hair blobs, and this 19-blob tailored Clothing batch against exact pinned SHAs and sizes: six project/archive/state-format sources, ten source modules that directly import or parse JSON, and five JSON assets (four empty `{}` files plus the Sitting polish preset). The specialist format audit classifies seven JSON-bearing data-format families, while the static-data audit records which imports are empty, derivable, scope-gated or candidates for binary tables. Exact paths/roles are recorded in SOURCE_FILE_INVENTORY.csv and FORMAT_STORAGE_CONSUMERS.md. Momentum body archive/parameters/pose data/rig-controls, the pose generator, body engine test, app engine facade, package reader/status/web/page transports and their selected test, plus package/content manifests. Exact source findings are routed to BODY_RIG_POSE_DYNAMICS.md §§2.1, 3.1, 3.3, 3.6 and FORMAT_STORAGE_CONSUMERS.md §15.1. Earlier Couture/Loose, this tailored solve.py/Body/NeDO selected-kernel trace, and renderer/AnyHair batches remain documented in their existing owners. Some AnyHair native translation units remain selected-range semantic inspection rather than full closure. Tests were inspected, not executed. Exact evidence is in SOURCE_FILE_INVENTORY.csv and specialist audit files.
- The 446 content-verified Humanoit blobs combine earlier root/build/Companion/startup/Body/Pose/Rig/Dynamics/Clothing/Workspace, motion/editor/sequence/face/depth/voice and Hair batches with renderer/AnyHair, Couture/Loose and this body/package follow-up. External NeDO/NeDO-Metal repository reads do not add Humanoit inventory rows. AnyHair and NeDO native implementations remain at selected semantic ranges, not full translation-unit closure. Findings are routed through specialist source-audit files; 2,492 Humanoit blobs and full workstream graphs remain open.
- Current role-label counts across all rows: ASSET_OR_DATA 139; BUILD_DEPLOYMENT_OR_MANIFEST 24; DIRECTORY 159; DOCUMENTATION_OR_LEGAL 98; EMPTY_DIRECTORY_MARKER 4; RUNTIME_SOURCE 54; SCRIPT_OR_TOOL 392; SOURCE_CANDIDATE 1,388; STRUCTURED_DATA_OR_MANIFEST_PENDING 21; TEST_SOURCE_OR_FIXTURE 743; UI_ENTRY_OR_STYLESHEET 75. Sum = 3,097. These groups include both file and directory rows as noted; unreviewed rows still carry path/extension candidates.
- UNKNOWN_PENDING = 0 in this first-pass path/extension assignment. This only means every tree row received a candidate label; it does not mean that every semantic role is known or global gate requirement 1 has passed.
- SD-0 remains IN PROGRESS: verified batches now include root/control-plane/cloth-backend, Body/Pose/Motion, lower-leg/foot/dynamics, garment-contact/workspace/preview, full motion/editor callers, face/depth/Companion/voice, Hair lock/portrait/authoring/picking/import/local-surface/SAFE-Hair, main strand renderer/adaptive preview/visibility/light/shader, AnyHair caller/ABI/license-boundary samples, and the Momentum body/pose/package batch, and the tailored Clothing/NeDO batch. Next classify the remaining 2,492 blob contents, identify generated/obsolete/vendor files, map sources to workflows, and establish asset/third-party rights. Never upgrade NOT_READ_IN_CENSUS to reviewed without evidence.
