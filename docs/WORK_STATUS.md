# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪 source-analysis 更新前 live main HEAD：0846f387dd8ed758ef46d2030ed3136b5be4d1f7
本輪 source-analysis 更新前 main tree：bc018491a5e84e545bf87845bfdce4467d68b308
以上 SHA 是本輪文件修改前的 baseline；每次工作仍須重新查 GitHub live branch/ref，不以此文件代替即時狀態。

目前狀態：**Option B 已核准；no-MHR-asset source algorithm reimplementation 路線維持；Humanoit pinned tree 已完整枚舉，但 3,097 entries 的 content-verified role classification 與全 repository source/call graph audit 仍 PARTIAL；Application/Editor/Workspace 與 Platform/Storage/Formats 已有第一輪跨檔案 source trace 但仍 PARTIAL；Hair / Clothing 仍只有代表性 source samples；Body/Rig/Pose/Dynamics 已補充第二輪數值 source samples但仍 PARTIAL；Numanoit production C11/HLSL/runtime/build/test implementation NOT STARTED。使用者已決定 Numanoit 不提供壓縮或解壓縮；native project/GLB 以 raw uncompressed data 為方向，舊檔案如獲准轉換才使用獨立 offline converter + 使用者自行安裝的 7-Zip。**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- 本輪文件修改前 live main HEAD/tree 如上。
- Repository 目前沒有 Numanoit C source/header、HLSL、build script、test source、runtime executable 或已驗證 native model profile。
- 本輪只準備 source-audit / planning 文件，不代表產品實作開始。
- 未執行 MSYS2 UCRT64 build、Windows/D3D11.1 runtime、PE import audit、Numanoit tests、Blender executable round-trip、7-Zip conversion 或 performance benchmark。

## 2. 已核准產品範圍與技術決策

- Option B：分階段建立 native character editor。
- Hair grooming 與 Clothing pattern/sewing 是長期必要核心；source audit 必須覆蓋完整 authoring workflow，不可只保留 static mesh output。
- MHR 移植是 source-code algorithm reimplementation，不下載 MHR model data；只對 Numanoit 自有 synthetic/procedural profiles 驗證 generic kernels，不宣稱 MHR real-model parity。
- **No-compression decision：** Numanoit runtime、file APIs、GLB/OBJ import/export 與 tests 不提供 ZIP/GZIP/DEFLATE、zlib、LZ、meshopt、Draco、自訂 compression codec、專用 cache bit-packing 或 quantization-for-size。SHA-256 是 identity/integrity，不是 compression。
- Native project 與初版 GLB profile 使用 raw uncompressed data；SoA/CSR/typed arrays 是資料表示，不屬 compression。
- 舊 .humanoit ZIP 或 gzip 外層如日後核准轉換，使用獨立 offline converter script 呼叫使用者自行安裝的 7-Zip 處理標準封裝層；之後另做 semantic schema conversion。Numanoit editor 不直接開啟 legacy archive、不自動啟動 7-Zip、不把外部工具當 runtime dependency。
- 7-Zip 不會自動解析 Humanoit custom L1 / quantized dynamics cache / meshopt/Draco / private payload；須獨立追 source，或明確排除。FMR1/MHR private model data 仍排除。
- D3D11.1 優先負責 rendering；GPU compute 等 CPU reference correctness 和 profiling 完成後再決策。

## 3. Humanoit source baseline and census

- Humanoit 1.4.0 source pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4。
- Recursive tree：3,097 entries、159 directories、2,938 blobs，API 回應未截斷；tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71。
- Directory counts：src 1,453；tests 743；scripts 388；services 80；public 150；docs 39 files。
- 已新增 SOURCE_FILE_INVENTORY.csv，含 3,097 rows 的 path-based role candidates、Git object SHA/size 與 NOT_READ_IN_CENSUS 狀態。候選分類尚未經逐檔內容驗證。
- Tree enumeration 完整只表示可取得的目錄項目已列舉；不代表 3,097 entries 已逐檔閱讀、語意分類或追完 caller graph。
- 每個 workstream 的實際 coverage 由 SOURCE_DECOMPOSITION_PLAN.md 維護。

## 4. Source work completed in this round

已查看 Humanoit README、AGENTS、LICENSES、package manifest 與 repository structure，並抽查：
- App/render/storage：stage.js、figure.js、storage.js、project-file.js。
- Hair：curves.js、locks/build.js、locks/frames.js、locks/codec.js、dynamics.js、mesh-solve.js、import.js。
- Clothing：pattern.js、pattern-mesh.js、pattern-weld.js、cloth-contact.js、cloth-bending.js、drape.js、nedo.js、cloth-host.js。

- Application / Workspace：start.js、editor.js、runtime.js、models.js、projects.js、snapshots.js、reset.js、project-autosave.js、project-recovery.js、assistant-recovery.js、shell.js。
- Storage / Platform：storage.js、project-library.js、project-catalog.js、legacy-project.js、project-file.js、web project-store/projects/handles/Companion adapter、services/projects.mjs、project-zip-worker.js。
- Automation / State formats：automation/session.js、automation/files.js、files-protocol.js、state/binary.js、state/source.js。

已確認的初步觀察：
- stage.js / figure.js 包含 Three.js scene/camera/renderer/controls/material/geometry assembly，需拆成 camera/input state、mesh/material descriptors、draw packets、resource ownership 和 render pass responsibilities。
- Hair curves 有 Vector3/CatmullRomCurve3 wrappers，但已有大量 typed-array guide/strand processing；lock frame transport 使用中心/切線/法線/副法線陣列；hair dynamics 以固定 timestep、Float32 arrays 和迭代 constraints/collision/inertia 運作；meshSolve 是 AnyHair Worker/WASM adapter。
- Clothing pattern 多數已是 plain 2D records + Bezier operations；pattern mesh 包含 Three.js ShapeUtils triangulation 與 local half-edge improvement；weld 是 union-find；cloth contact 有 flattened BVH；bending 已使用 typed arrays；NeDO 是 backend packet/service adapter，不等於 cloth physics solver。
- 因此不可把「拆 OOP」理解成不加區分地重寫所有類別。應逐條 feature workflow 找出真正有狀態的 wrapper、hidden allocation/lifecycle、第三方 framework 和 service boundaries，再把演算法核實成 scalar formulas/array loops/data movement。
- 詳細 sample facts 與 source links 已加到 SOURCE_LOWER_LAYER_AUDIT.md §16；其狀態仍是 INITIAL SAMPLE，不是完整 Hair/Clothing audit。

## 5. Global source decomposition plan

新增 SOURCE_DECOMPOSITION_PLAN.md，作為 Humanoit 全 repository source audit 的總體 coverage register 與 work package plan：
- SD-0：全部 3,097 tree entries 的 file-role inventory / feature mapping。
- SD-1：app entry、UI、commands、settings、lifecycle、autosave。
- SD-2：Body/MHR、Head/Face、底層數學與資料。
- SD-3：Hair authoring/groom/strand/render/motion/dynamics。
- SD-4：Clothing pattern/sewing/garment/contact/cloth。
- SD-5：Rig/Pose/IK/Motion/Dynamics。
- SD-6：Conform/Scan/Auto-align。
- SD-7：Studio/material/GLSL/render passes。
- SD-8：Platform/storage/formats/migrations。
- SD-9：Automation/services/Companion/MCP/scripts/tests/assets/license。
- SD-10：跨 feature call graph、ownership、duplicated/derived data closure。
- SD-11：readiness review。

**Global hard gate：** 在整體 audit 完成前，不建立任何 Numanoit production C11/HLSL/runtime/build/test implementation，包括 Win32 shell、renderer、project reader/writer 和 executable tests。這撤回了舊版「Win32 shell / static renderer 可以與 MHR source audit 平行」的規劃。只允許 source investigation、規劃、獨立手算與 reference fixture specification。完整條件見 SOURCE_DECOMPOSITION_PLAN.md §8。

## 6. Current source coverage

| Workstream | Current evidence | Status |
|---|---|---|
| Tree census | Recursive tree 3,097 entries, not truncated; CSV role candidates remain path-based | INVENTORY COMPLETE |
| Application/Editor/Workspace | Separate editor/body/lab/face entry routes; ctx/gesture/history/workspace/autosave/recovery/project backends sampled | PARTIAL |
| Body/MHR/Momentum | App engine split; Momentum 127-joint rig/8-weight affine palette; Epic pose/deform; FMR1 asset gate; support audit linkage | PARTIAL |
| Head/Face/Portrait/Skin | Directory census and selected app/portrait integration samples | INITIAL SAMPLE |
| Hair | Curves, lock frame/build, dynamics, import and AnyHair adapter samples | INITIAL SAMPLE |
| Clothing | Pattern, triangulation, weld, contact BVH, bending, drape and NeDO adapter samples | INITIAL SAMPLE |
| Rig/Pose/Motion | Epic createPoser/forward/deform/translatePose, body-track export, synthetic rig test | PARTIAL |
| Dynamics | bodyMomentum/centredMomentum, normalSupport, groundSupport, support-audit composition, selected ankle mechanics | PARTIAL |
| Conform/Scan/Auto-align | selected projection/control consumers | INITIAL SAMPLE |
| Studio/Renderer/Shaders | stage.js, figure.js and fabric/Three scene assembly samples | INITIAL SAMPLE |
| Platform/Storage/Formats | ZIP project reader/writer, browser/Companion/local stores, Creator binary cursor and gzip source samples | PARTIAL |
| Automation/Services/Companion/MCP | tree/docs/manifests and selected protocol/service samples | INITIAL SAMPLE |
| Scripts/Tests/Assets/Rights | tree census plus selected examples | INITIAL SAMPLE |

A directory census, search result or sample file does not qualify as SOURCE-TRACED. Per-feature closure requires entry points, direct/indirect callers, data owners, writers/readers, worker/service boundaries, third-party implementations, tests, fixtures, asset provenance and licensing.

## 7. Document authority

- DOCUMENT_MAP.md owns document responsibilities and read routes.
- SOURCE_DECOMPOSITION_PLAN.md owns whole-repository audit coverage, SD work packages and global readiness gate.
- SOURCE_LOWER_LAYER_AUDIT.md owns Humanoit downstream call-chain samples and lower-layer consumer evidence.
- MHR_SOURCE_TRACE_PLAN.md owns upstream MHR/PyMomentum/Momentum implementation semantics and differences.
- NATIVE_REIMPLEMENTATION_PLAN.md owns MHR/body native flat-data/kernel plan, subordinate to global gate.
- FILE_FORMAT_DESIGN.md owns legacy format evidence, raw native format proposal and external converter boundary.
- TRANSLATE.md owns whole-repository dependency/platform/license overview.
- IMPLEMENT_PLAN.md owns product phase and acceptance order; IMPLEMENT_DETAIL.md owns proposed C API/resource/ABI contracts.
- WORK_STATUS is current status; WORK_LOG is append-only history; LAST_WORK_REPORT is latest handover.

## 8. Next work items

**P0 — SD-0: full file-role inventory and feature mapping**

1. Review every row in SOURCE_FILE_INVENTORY.csv; replace path-based candidate labels with content-verified roles, classify generated/obsolete/vendor entries and document rationale. Map every entry to its feature/workflow or explain exclusion.
2. Map every runtime source and script to actual workflow, imports/callers, test, asset/data inputs and package/build dependency. Follow function references, callbacks, event bus, workers, dynamic imports and generated tables; simple text search is not enough.
3. Continue app entry/UI/controller/command tracing, including state mutation, undo/redo, autosave/recovery, localStorage and IndexedDB migrations.
4. Close Hair and Clothing from the sample source lists through every exported function, caller, writer/reader, tests and worker/service dependency.
5. Then trace Head/Face/Portrait/Skin, Rig/Pose/IK/Motion, Dynamics, Conform/Scan, renderer/material/shader, external services and all assets/licenses.
6. Keep the format work separate: trace every writer/reader/generator/migration and GLB extension; raw native schema remains proposed; converter only if approved.
7. For each required Option B workflow, produce scalar-level algorithm specification, data/ownership schema, independent fixture/test matrix and explicit REIMPLEMENT / NATIVE REPLACEMENT / OPTIONAL / EXCLUDE decision.
8. Pass SOURCE_DECOMPOSITION_PLAN.md §8 global readiness gate before starting any production implementation.

## 9. Acceptance evidence / limitations

- Option B: APPROVED.
- No-MHR-asset native direction: FIXED.
- Numanoit no-compression policy: FIXED at planning level; no runtime compression source exists.
- Humanoit pinned tree enumeration: COMPLETE; path-based candidate inventory created; content-verified role classification still PARTIAL.
- Humanoit full source/call-graph audit: PARTIAL; SD-0 candidate ledger exists but content validation / file-to-feature mapping remain open.
- Hair/Clothing complete trace: NOT COMPLETE; INITIAL SAMPLE only.
- MHR/body consumer inventory: PARTIAL; Momentum and Epic paths remain distinct; body/momentum.fmr-based test data is excluded; existing N1.1 machine-readable fixtures are specifications, not executable tests.
- Rig/Pose and Dynamics lower-layer source samples: PARTIAL; existing Humanoit tests were inspected, not executed.
- Native raw project / GLB schema: PROPOSED, not frozen.
- External 7-Zip converter: PROPOSED only; no script, no 7-Zip invocation.
- Numanoit C/HLSL/build/test implementation: NOT STARTED.
- No UCRT64 build, unit test, Windows/D3D runtime, PE audit, Blender app test or benchmark was run in this round.
- No MHR/private model assets or other Humanoit assets were downloaded or modified.


## 10. 本輪新增的 Body/Rig/Pose/Dynamics evidence

- Humanoit app 入口確認有 Epic 與 Momentum 兩個分離 engine branch；不能把兩種 rig/data model 混合設計。
- Momentum rig source 已追到 127 joints、127×7 local channels、sparse parameter accumulation、750 corrective features → 3,000 ReLU hidden values、3×4 affine palette、每 vertex 最多 8 influences。
- Epic pose source 已追到 createPoser workspace、hierarchical forward transforms、affine palette、sparse weighted deform、corrective / foot-lock / arm-clearance / surface-relief / ground stages；shape-dependent skin table為 54,412 vertices / 342 bones / 243,038 entries / 16 Float32 coefficients per entry，來源 provenance仍需查核。
- Support audit path 已追到 bindBody → bodyMomentum → centredMomentum → normalSupport → groundSupport → ankleWork/solveAnkle；normal pressure/CoP/traction and residual remain explicit.
- tests/body/engine.test.mjs requires body/momentum.fmr, excluded under no-MHR/private-model-asset rule. Synthetic independent tests must replace it for native verification.
- Detailed source evidence is in SOURCE_LOWER_LAYER_AUDIT.md §17; this remains PARTIAL and no tests were run.

 
## 11. SD-0 path-based inventory ledger

- Created docs/SOURCE_FILE_INVENTORY.csv from the pinned 1.4.0 recursive tree.
- 3,097 rows total: 159 tree objects and 2,938 blobs. Fields: path, object type, mode, object SHA, size bytes, role candidate, classification basis, content review status.
- Candidate roles: 1,449 source candidates; 743 test/fixture candidates; 389 script/tool candidates; 96 documentation/legal candidates; 136 asset/data candidates; 75 UI entry/style candidates; 21 build/manifest candidates; 25 structured-data/manifest-pending; 4 empty-directory markers; 159 directories.
- All file rows are explicitly marked NOT_READ_IN_CENSUS. These categories are path/extension hints, not verified semantics. SD-0 remains in progress.


## 12. 2026-12-29 Application / Workspace / Persistence source trace

- Humanoit pin：b802c2a8429c640fa871c23e3491e76a5778f9f4。Numanoit baseline before this round: HEAD 0846f387dd8ed758ef46d2030ed3136b5be4d1f7; tree bc018491a5e84e545bf87845bfdce4467d68b308.
- start.js has four separate dynamic entry routes: editor/body/lab/face. They must not be merged into one assumed Editor lifecycle.
- editor.js owns a large mutable ctx aggregate; controller factories use explicit ctx + closure state. Gesture edits use pending checkpoint, drag preview, commit/abort; undo limit 90; new committed edit clears redo.
- snapshots.js implements structural sharing / typed-array-aware equality; reset.js defines tab-specific state restore projections.
- projects.js parks workspace state/history/origin/selection; do not assume every parked project has its own renderer.
- projectAutosave is a deadline/cancellation ticket state machine and is coupled to Assistant pairing/permissions: 3 s earliest delay, 10 s cooldown, 20 s maximum delay, 500 ms busy retry.
- .humanoit ZIP container, JSON documents, SHA-256 attachment IDs and thumbnail are distinct from Creator body/face binary format, gzip source records, skin table, HAI/FRMA/FMR formats.
- Browser File System Access, Companion and local projects service share an interface but differ in permissions, locking, version/conflict and atomic-write semantics.
- Details and pinned source links: SOURCE_LOWER_LAYER_AUDIT.md §18. Tests were inspected, not executed; source trace remains PARTIAL.
