# Numanoit 工作紀錄

本文件保存日期化研究、設計決策、source changes 與驗證範圍。最新狀態以 WORK_STATUS.md 為準；本文件中的舊狀態不得覆蓋 current status。

## 2026-12-28 — Repository initialization and Humanoit source audit

### 起始狀態

- Numanoit repository 在本輪檢查時為空 repository，沒有 main branch ref，也沒有可沿用的 source 或工作文件。
- 因此本輪採首次提交方式建立 README 與工作文件；沒有覆寫既有檔案。
- Humanoit source snapshot：b802c2a8429c640fa871c23e3491e76a5778f9f4，commit message 為 Release Humanoit 1.4.0 (#175)，commit date 2026-12-27。
- Silk reference branch：native-d3d11-stable-0.0；查核時 HEAD 40c08efaf926e120814f2e01ca3693ae4b16982b。

### Research completed

- Read Humanoit repository tree and principal manifests/entrypoints.
- Inspected package.json: 20 direct production dependencies and 7 direct development dependencies. Parsed package-lock v3: 182 package instances, 178 unique names, 21 production-marked entries (including transitive scheduler), 161 dev-marked entries and 53 optional entries (overlapping with dev flags). Per-package consumer/source attribution remains pending.
- Inspected representative Three.js stage/figure, project storage/archive validation, browser folder/file adapters, MediaPipe detector, meshoptimizer call sites, BVH call sites, MCP server/bridge, Companion entry and service integrations.
- Read Humanoit license summary and Companion documentation to identify third-party, model/data and external tool boundaries.
- Read Silk D3D_11_1_OPT_GUIDE and sampled its README, Makefile, implementation plan/detail, work status/log/report and naming conventions as engineering/document structure references.
- Verified key Microsoft Learn pages for D3D11.1 feature overview, timestamp/disjoint query behavior, WinHTTP and IFileOpenDialog.
- Further verified D3D11CreateDevice (explicit FL 11_1 request; NULL feature-level list omits 11_1), SHGetKnownFolderPath, QueryPerformanceCounter, and BCryptOpenAlgorithmProvider/CreateHash/HashData/FinishHash/CloseAlgorithmProvider/GenRandom. The official API links were added to TRANSLATE.md; corresponding handle/path ownership is noted.

### Documentation created

- README.md
- WORKING_RULES.md
- docs/TRANSLATE.md
- docs/IMPLEMENT_PLAN.md
- docs/IMPLEMENT_DETAIL.md
- docs/WORK_STATUS.md
- docs/NAMING_CONVENTIONS.md
- docs/WORK_PROMPT.txt
- docs/WORK_LOG.md
- docs/LAST_WORK_REPORT.md

### Decisions recorded

- Target remains C11 + Win32 + D3D11.1 FL 11_1 + SM5.0 + MSYS2 UCRT64 build + MSYS2-independent runtime.
- The project is a native reimplementation with explicit feature/data compatibility, not a direct WebGLRenderer substitution.
- Browser storage, archive security, project migration, native UI, geometry algorithms, AI inference, cloud integration, Companion and MCP are separate subsystems.
- D3D11 immediate context belongs to one renderer thread; CPU workers do not call it.
- Initial release excludes services that are not necessary to prove a native editor/renderer baseline.
- Asset provenance and redistribution permissions are mandatory acceptance criteria.

### Validation and limitations

- GitHub create-file calls succeeded. All ten repository files were subsequently fetched from main for read-back verification; the TRANSLATE.md dependency-count correction and expanded source index were also read back.
- No Numanoit C source or shader was created.
- No MSYS2 UCRT64 compiler, Windows SDK/D3D runtime or Windows machine was used.
- No build, test, D3D11 runtime, PE import audit, standalone run or performance measurement was executed.
- The Humanoit audit is broad but not complete: package-lock counts and major transitive groups are recorded, but consumer/source attribution, every source call site, every project migration path, all built-in asset manifests and all shader passes remain to be inventoried.


## 2026-12-28 — Expanded source audit and feature-scope options

### Work performed

- Re-read current Numanoit WORKING_RULES.md and WORK_PROMPT.txt before continuing. Corrected malformed inline-code delimiters in the WORKING_RULES workflow bullet and added FEATURE_SCOPE_OPTIONS.md to the required reading order for scope work.
- Re-fetched Humanoit main and confirmed it still points to Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4.
- Read Humanoit README, editor guide, packages guide, Companion guide, browser/MCP architecture guide, local setup guide and LICENSES.md.
- Inspected representative source consumers for Three.js renderer/materials and embedded ShaderMaterial programs; project archive/library and browser file handles; MediaPipe; BVH; meshoptimizer; hair mesh-to-groom worker; cloth backend adapter; React/ReactDOM; Zod; Acorn; pako; accessory validation; rig optimization; scan reduction and export.
- Counted representative source directory entries from the recursive tree. These are tree-entry counts, not LOC, complexity estimates or the number of files that must be ported.
- Confirmed the distinction between core Hair/Clothing authoring and optional SAFE-Hair/NeDO/Companion integrations.
- Created docs/FEATURE_SCOPE_OPTIONS.md with Option A/B/C, feature-level retain/defer/omit recommendations, package-removal conditions, project compatibility choices and asset distribution choices.
- Updated docs/TRANSLATE.md and docs/IMPLEMENT_PLAN.md to add the source-level feature boundary audit and a scope-decision gate before large-scale implementation.
- Updated README.md and docs/WORK_PROMPT.txt navigation, WORKING_RULES.md reading order and WORK_STATUS.md.

### Main decisions proposed, not approved

- Recommended engineering strategy: Option B (phased native character editor); keep Hair/Clothing as long-term core workflows but defer high-cost solver slices.
- Proposed exclusions from the native application: browser hosting APIs, Companion/MCP, AI Wizard and cloud-provider workflows, voice, SAFE-Hair portrait generation, MediaPipe inference, anatomy/research-only inspectors and developer-only web/QA tools.
- Proposed project compatibility strategy: .humanoit read-only importer followed by a versioned Numanoit native project format, subject to user choice.
- Proposed asset strategy: synthetic development fixtures and user-supplied/licensed model assets; do not redistribute the default Epic/MetaHuman pack without explicit rights.

### Validation and limitations

- Key claims have source references pinned to the Humanoit 1.4.0 commit, including actual consumer files for the dependencies discussed.
- The source audit remains incomplete: all imports, all shader passes, all localStorage keys, every project migration, all asset manifests and every optional solver path remain to be mapped.
- No Numanoit C source/header/HLSL/build/test code was created. No UCRT64 build, Windows runtime, D3D11.1 device test, PE audit or performance measurement was run.
- Option A/B/C and individual compatibility choices remain unselected. No product feature was deleted from actual application source; Numanoit has no application source yet.


## 2026-12-28 — Option B approval and low-level source audit

### Scope decision

- User selected Option B.
- Hair grooming and Clothing pattern/sewing are required long-term core functions, deliberately scheduled after the first body/editor milestone. They are not deleted or optional.
- Independent decisions remain open: Momentum-only vs Epic engine scope, MHR asset acquisition/right-to-redistribute, .humanoit compatibility, GLB/OBJ subset and detailed solver parity.

### Source-level investigation

- Re-read WORKING_RULES.md and WORK_PROMPT.txt, then re-read current work status, plan, feature options, translation and implementation detail before source changes.
- Confirmed Numanoit main at task start was a726d4dab7c8f1f0dfeb763206438c61d35aa751; recursive tree had 12 entries and was not truncated.
- Pinned Humanoit main at b802c2a8429c640fa871c23e3491e76a5778f9f4; inspected app/models.js/runtime.js, body/index.js/archive.js/rig.js/parameters.js/shape.js/regions.js/creases.js/forefoot.js, scripts/body/pack.py, studio/stage.js/figure.js and project-file/storage/license sources.
- Distinguished Epic character component decoder path from Momentum FMR path. The Momentum call chain is the selected source algorithm baseline for initial native body work; it is not Epic Face parity.
- Traced FMR1 gzip/header/JSON typed-array descriptors; canonical versus UV-split topology; 8 influence weights; 127-joint FK/quaternion/affine palette; 45 identity coefficients; 204 parameters; 750 pose features; 3,000 hidden ReLU units; corrective vectors; 8-weight LBS; anatomical sculpt, forefoot and crease passes.
- Read Three.js r181 BufferGeometry, BufferAttribute, WebGLRenderer and OrbitControls source excerpts. Native design keeps array and draw/resource responsibilities, not class hierarchy.
- Confirmed public/body tracked tree has LICENSE.txt and NOTICE.txt only, no momentum.fmr. scripts/body/pack.py expects local MHR assets. Actual model data/hash/redistribution remains blocked pending acquisition and rights review.
- Read upstream fflate 0.8.4 source/package.json, zlib 1.3.1 source/license, yyjson source/header/license, cgltf 1.15 source/license and miniz API header/license. zlib/yyjson/cgltf are candidates only; no package was vendored or built. miniz is not selected as direct gzip replacement because the inspected header states its zlib-style API does not support gzip headers.

### Documentation changes

- Added docs/SOURCE_LOWER_LAYER_AUDIT.md with source call graph, FMR1 layout, algorithm order, data-oriented C structures, D3D responsibilities, candidate C libraries, diagnostics, test fixtures, blockers and pinned source index.
- Updated FEATURE_SCOPE_OPTIONS.md to mark Option B selected; Hair grooming and Clothing pattern/sewing required-later core.
- Updated IMPLEMENT_PLAN.md with phases 0–12: diagnostics/shell, static D3D renderer, C geometry/data, Momentum solver, storage/interchange, first editor, face/skin, required hair/clothing authoring, solvers, rig/animation, optional integrations and release.
- Updated IMPLEMENT_DETAIL.md for NM_DEBUG/structured errors, FMR1/Momentum arrays and explicit draw-packet architecture.
- Updated TRANSLATE.md with low-level source/package results.
- Updated WORKING_RULES.md, README.md and WORK_PROMPT.txt for debug rules and source-audit read order.
- Updated WORK_STATUS.md and this WORK_LOG.md; latest report updated separately.

### Validation and limitations

- Changes are documentation only. No Humanoit or Silk repository files changed.
- No Numanoit C source/header/HLSL/build.sh/test source or asset was created.
- No UCRT64 compiler build, unit test, Windows/D3D11 runtime test, PE import audit, clean VM test or performance measurement was executed.
- Source audit is deeper for the Momentum first-body path but is not exhaustive for all Humanoit call sites, shader passes, asset packages, hair grooming internals, pattern/sewing internals, storage migrations or every dependency consumer.
- Option B approval does not approve .humanoit compatibility or MHR asset redistribution.

## 2026-12-28 — Document routing and MHR upstream trace preparation

### 起始與查核基準

- 本輪工作開始時 Numanoit main HEAD：`51a9791d975a97329369f24eeef42999dd74ef83`。
- 建立文件地圖與 MHR trace plan 前的 main HEAD：`a09611ce30c4dbc0ef2b371a5a15700093641a2b`。
- Meta MHR：tag `v1.2.2`，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：tag `v0.1.114`，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Humanoit 1.4.0：commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- Silk 工程文件參考：branch `native-d3d11-stable-0.0`，查核 HEAD `40c08efaf926e120814f2e01ca3693ae4b16982b`。

### Document routing changes

- 新增 `docs/DOCUMENT_MAP.md`：逐份定義 README、WORKING_RULES、WORK_PROMPT、DOCUMENT_MAP、WORK_STATUS、FEATURE_SCOPE_OPTIONS、TRANSLATE、SOURCE_LOWER_LAYER_AUDIT、MHR_SOURCE_TRACE_PLAN、IMPLEMENT_PLAN、IMPLEMENT_DETAIL、NAMING_CONVENTIONS、WORK_LOG、LAST_WORK_REPORT 的唯一主要職責、何時閱讀、不可越權的範圍。
- 更新 WORKING_RULES.md：每次固定讀取 rules/prompt/document map/status，再依任務路由選讀，不再以讀完大部分 docs 作為每項工作的粗略方式。
- 重寫 `docs/WORK_PROMPT.txt`：加入 task routing、source/readback、MHR 分層追溯和 trace gate。
- 更新 README.md 文件入口，加入 DOCUMENT_MAP 和 MHR_SOURCE_TRACE_PLAN。
- 明確定義 source/code、model/data、converted assets 的 provenance/license 必須分開。

### MHR upstream source findings

- MHR v1.2.2 converted release 提供 common bundle 和 LOD0 bundle；Meta 的 release check source 把兩者分別映射到 `rig.npz` 和 `lod0.npz`。
- GitHub release metadata：common ZIP 241,332 bytes，SHA-256 `e8fa874ccdaa12a87ee830d5aac84581c68bde6dceb919836d75c39671c05724`；LOD0 ZIP 105,456,872 bytes，SHA-256 `9fb40c41bb2a629c670c2133bde36341546ee37a08ed0128ea2cbe3eb8fb9183`。本輪沒有下載 bytes 或重算本地 hash。
- MHR v1.2.2 `pixi.lock` 固定 PyMomentum 0.1.114 platform package variants；`convert_assets.py` 會把 source Momentum version 記入 rig data。
- 分清 MHR pure-Torch (`mhr._model.MHR`/`_torch_rig.TorchCharacter`) 和 PyMomentum-backed (`mhr.mhr.MHR`/`pymomentum.torch.character.Character`) evaluation paths；官方 test `scripts/tests/test_torch_rig_parity.py` 比較兩者在 real assets 下的 vertices、skeleton state 和 input gradients。
- PyMomentum C++ character/parameter transform/joint/skeleton/skinning/blend-shape source、PyMomentum geometry bindings、Torch/Triton backend 是不同層；目前只讀取了關鍵檔案，完整 call graph 未完成。
- Humanoit `scripts/body/pack.py` 取 NPZ 組成 FMR1；`archive.js` 解析 FMR1；`rig.js` 是 MHR v1.2.2 的 JS evaluation path；`body/index.js` 另疊 Humanoit-specific sculpt/forefoot/fairing/height normalization/normal/UV handling。
- MHR repository code license Apache-2.0、Momentum/PyMomentum repository code license MIT 是不同授權；release ZIP 內 embedded model/data LICENSE 尚未讀取，distribution rights 不作推論。

### Planning and specification changes

- 新增 `docs/MHR_SOURCE_TRACE_PLAN.md`：建立 Meta raw assets → PyMomentum conversion → MHR pure-Torch/PyMomentum-backed references → Humanoit NPZ/FMR1/JS → Numanoit C 的資料鏈和 call graph；列出欄位 lineage、算法 trace、asset checks、license gates、M0–M8 phases、MHR-TRACE-READY 條件和下一個 M1/M2 work slice。
- 更新 `IMPLEMENT_PLAN.md` Phase 0：MHR upstream trace gate 必須在 Momentum C solver contract freeze 前通過；Win32 shell、D3D11.1 static renderer 和 synthetic foundation 可平行。
- 更新 Phase 4：真實 MHR parity 需 MHR-TRACE-READY、local bytes/hash/license/source revisions 驗證；不以 public release metadata 取代實際驗證。
- 更新 `IMPLEMENT_DETAIL.md`：說明 FMR1 是 Humanoit repack，不是 Meta MHR canonical NPZ schema；現有 Momentum field/order 暫屬 provisional。
- 更新 `SOURCE_LOWER_LAYER_AUDIT.md`：將範圍界定為 Humanoit downstream audit，修正 MHR upstream source blocker 說法並連結新 plan。
- 更新 `TRANSLATE.md`：連結獨立 MHR upstream trace plan，避免混淆各層 evaluator。

### Validation and limitations

- GitHub write operations succeeded. All 14 repository documents were fetched again from main; the recursive tree was not truncated (15 entries including the docs directory), all expected document paths were present, and an inline-code delimiter scan found no unpaired backticks.
- 本輪沒有下載 common/LOD0/原始 assets.zip，沒有本地 digest verification 或 archive license inspection。
- 沒有執行 Meta parity test、Humanoit JS runtime comparison 或 Numanoit C tests。
- 沒有建立 Numanoit C/HLSL/build/test source，沒有 UCRT64 build、Windows/D3D11 runtime、PE audit 或 benchmark。
- MHR_SOURCE_TRACE_PLAN 是準備規劃，不是完整低階 source audit；PyMomentum 的 C++/binding/Torch/Triton 呼叫鏈及全部數值語意仍待逐步追蹤。
- MHR code license、PyMomentum code license、model-data embedded license 和 generated asset redistribution rights 沒有合併判定；模型散布仍 pending。

## 2026-12-28 — No-asset native MHR reimplementation direction and source decomposition

### 起始與查核基準

- Numanoit main HEAD at task start: e7a7aae1a54beeeaeea193a0b4bdc72f0314eb0e.
- Meta MHR v1.2.2: 137525d1f27011afe65e475b9b3071518d43f954.
- Meta Momentum/PyMomentum v0.1.114: d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6.
- Humanoit 1.4.0: b802c2a8429c640fa871c23e3491e76a5778f9f4.
- 依使用者指定順序讀取 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md；確認 main branch。

### Source investigation

- 讀取 MHR pure-Torch: mhr/_torch_rig.py、mhr/_model.py、mhr/utils.py、mhr/io.py、mhr/_rig_schema.py、scripts/convert_assets.py、scripts/tests/test_torch_rig_parity.py、tests/test_coordinate_system.py。
- 讀取 MHR PyMomentum-backed entry mhr/mhr.py；確認其透過 pymomentum.geometry.Character.load_fbx 和 pymomentum.torch.character.Character 建立另一條 evaluator。
- 讀取 Momentum C++ joint_state.cpp、skeleton_state.cpp、linear_skinning.cpp；先前已抽樣 parameter_transform.cpp、blend_shape.cpp。
- 確認 MHR pose-corrective predictor 在 mhr/io.py 是 sparse linear → ReLU → dense projection；input 是 125×6、hidden 是 125×24、output 對應 vertices xyz。其 learned weights/corrective vectors 是 model data。
- 確認 MHR schema/converter 需要 joints、FK schedule、inverse bind、mesh topology、skin arrays、shape vectors 等 arrays。source code 不包含可單憑公式還原的完整模型資料。
- 讀取 Humanoit body/rig/archive/parameters、shape/regions/creases/forefoot、body pack/parity/poses scripts，及 auto-align、overlay、control regions、fabric、posing translate、body dynamics、studio figure 等 consumers。
- 找到 editor uses MHR joint semantics outside body evaluator；將 body-link dynamics module 識別為 Humanoit physics code，不等於 Meta Momentum C++ solver。
- 分清 character-head、character-dna、character-body、Epic engine paths；不按 Momentum virtualenv 名稱推定為 MHR runtime。
- 發現 Euler rotation ordering、root handling、FK schedule、coordinate/unit、precision、LBS influence count 和 normal transform 都有需建立 fixtures 的語意差異，不能先假設純 Torch/C++/JS 三路完全相同。

### 方向修正與規劃

- 明確採 no-MHR-asset route：不下載 MHR NPZ/FBX/release bundles，不引入 FMR1，不建立 MHR/FMR parser/packer，不把 MHR real model parity 設為 implementation gate。
- 新增 docs/NATIVE_REIMPLEMENTATION_PLAN.md：將 source consumers、算法/data boundary、flat arrays/CSR/SoA/workspaces、primitive kernels、CPU/GPU分工、N0–N8 stages、synthetic acceptance fixtures 和 model-data limitation 寫成權威計畫。
- 重寫 docs/MHR_SOURCE_TRACE_PLAN.md 為 source-only investigation；清除舊 M1/M2 asset download 和 MHR-TRACE-READY gate。
- 更新 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md，防止後續 agent 回到 asset acquisition。
- 更新 docs/IMPLEMENT_PLAN.md：Phase 0 改為 source behavior extraction；Phase 4 改為自有 model profile 的 native body evaluation；去除 FMR1 parser 和 MHR asset gates。
- 更新 docs/IMPLEMENT_DETAIL.md：以 NmBodyProfile、NmRigWorkspace、NmSkinBinding、NmMeshView、NmBodyResult 定義 proposed native data contracts。
- 更新 docs/SOURCE_LOWER_LAYER_AUDIT.md：將 FMR1/NPZ 降為 legacy reference data；改正 asset-blocker 說法；擴大 downstream consumers inventory。
- 更新 docs/TRANSLATE.md、README.md、docs/WORK_STATUS.md；工作報告會記錄最終 HEAD 和 read-back 檢查結果。
- MHR real model output cannot be reconstructed without base mesh/topology/morph/skin/inverse-bind/trained corrective data. Initial model must be Numanoit-owned procedural/synthetic or separately user-provided and licensed; no claim of MHR parity.

### Validation and limitations

- GitHub document writes returned success; final commit/readback checks will be recorded in LAST_WORK_REPORT.md and this log.
- 本輪沒有下載 MHR assets；此為依使用者明確方向，不是工具下載失敗。
- 沒有建立 C/HLSL/build/test source，沒有 UCRT64 build、C tests、Windows/D3D11 runtime、PE audit 或 benchmark。
- Source trace 和 consumer inventory 是 PARTIAL；本輪讀取了關鍵函式和 consumer samples，仍需完成完整 call-site inventory 和 fixtures。
- 沒有做 MHR real-asset numerical/visual parity，且該項在目前 no-asset direction 下 OUT OF SCOPE。

### Final repository read-back verification

- Final verification before this log entry: main HEAD 7ecd1c0e8db5c8e734ee6996e54007766a14de8b; recursive tree was not truncated and contained 15 tracked blobs.
- Re-fetched all 13 changed/current documents from main. All were readable; Markdown inline-code delimiter counts were even; no per-line unmatched backticks; no broken relative links were found by the repository-path check; no literal `\\n` row separators remained.
- Duplicate section headings in WORK_LOG are expected because the log is append-only and each dated work slice uses the same subsection labels.
- GitHub compare from the task-start HEAD e7a7aae1a54beeeaeea193a0b4bdc72f0314eb0e to the verified HEAD showed 18 commits ahead, 0 behind, and 13 changed files (including one new plan document).
- This is documentation/source-inspection verification only. It is not a C build, numerical unit test, Windows/D3D11 runtime test, model parity result or performance benchmark.


## 2026-12-28：N0 深入 consumer inventory 與 primitive source audit

### 查核基準與讀取範圍

- Numanoit main 在本輪深入查核開始時 HEAD：b4cdbf6f1244c3e72e35d9350588c19aac005f46。依序重讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，再讀 NATIVE_REIMPLEMENTATION_PLAN.md、MHR_SOURCE_TRACE_PLAN.md、SOURCE_LOWER_LAYER_AUDIT.md、IMPLEMENT_PLAN.md、IMPLEMENT_DETAIL.md、LAST_WORK_REPORT.md 和 WORK_LOG.md。
- 使用固定 source pins：MHR 137525d1f27011afe65e475b9b3071518d43f954；Momentum d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6；Humanoit b802c2a8429c640fa871c23e3491e76a5778f9f4。以 GitHub recursive tree 核對三份 external repository trees，未使用 MHR assets。
- 追讀 MHR mhr/mhr.py、_model.py、_torch_rig.py、utils.py、io.py、_rig_schema.py 和 parity test；Momentum parameter_transform.cpp/.h、joint_state.cpp/.h、skeleton_state.cpp、linear_skinning.cpp/.h、skin_weights.cpp/.h、math/transform.h/.cpp、character/types.h；Humanoit models.js、runtime.js、body/index.js、rig.js、parameters.js、shape.js、regions.js、creases.js、forefoot.js、rig-controls.js、pose-data.js、posing/translate.js、math/mesh.js、studio/rig-export.js、app/auto-align/features.js、auto-align/controls.js、app/overlay.js、control-regions.js、measurement-report.js、studio/fabric.js、figure.js、stage.js、dynamics/body-momentum.js、support-audit.js。

### Source-level findings

- MHR _torch_rig.py docstring 把 TorchCharacter 定位為 pure-PyTorch evaluation adapter，並註明 MHR runtime 尚未使用。production-facing mhr/mhr.py 載入 PyMomentum geometry Character，建立 pymomentum.torch.character.Character，再沿 _model.MHR forward。parity test 受 MHR_TEST_ASSETS gate；本輪只讀 code，未執行 parity test。
- Momentum TransformT 不是一般 4×4 matrix wrapper；核心欄位為 quaternion、translation、uniform scale，composition 為 t1 + R(q1)(s1*t2)、q1*q2、s1*s2。JointStateT local channels 使用 translationOffset + XYZ translation、preRotation * qz * qy * qx 和 exp2(log2Scale)。
- ParameterTransformT::apply(ModelParameters) 是 sparse transform * parameter vector + offsets；header 將 offsets 標 deprecated。CharacterParameters overload 可另外加 parameters.offsets。MHR pure-Torch matrix mapping 與 per-joint translation offsets 是不同層，不應在 C contract 混成同一欄。
- MHR pure-Torch Euler formula、Momentum Z/Y/X right-multiplication、Humanoit rig.js Euler/mulQ 展開式，source algebra 初步對應 qpre * qz * qy * qx。先前文件把 Momentum reverse-axis comment 描述成可能的 order mismatch，已修正為公式初步一致、numeric fixtures pending。尚未執行旋轉矩陣比較。
- Momentum SkeletonStateT 採 joint array single pass，要求 parents precede children；MHR uses precomputed FK level schedule；Humanoit body rig loop 亦以 joint array 遞進。仍需 fixture 驗證 root initialization、不同 tree ordering、precision/accumulation order。
- Momentum SkinWeights 固定 8 columns，文件期望 normalized weights 但 setter 不 enforce normalization，並靜默丟棄超過 8 influences；LBS applySSD 在第一個 zero slot 結束。Humanoit body/rig.js 讀 offsets/ragged binding 或固定 8 slots，固定槽以 weight <= 1e-5 終止。Humanoit applySkin4 只為 rig/GLTF export 取前 4 influences 並重正規化；不能視作 CPU body evaluator 限制。
- Momentum normal mesh path 對 normal 乘線性 3×3 block，source TODO 指出 non-uniform scale 不等於 inverse-transpose。Humanoit body finish 重算 canonical topology face normals，再 normalize。Numanoit normal contract 必須明確選定並測試。
- translatePose 是獨立 pose-edit kernel：parent rotating frame offset → world delta → parent delta propagation → joint/palette updates → weighted vertex delta。bodyMomentum.js 是 Humanoit 以 joint markers/segment model/history 實作的獨立 whole-body mechanics，不是 Meta Momentum skeletal/skin pipeline。
- 已建立較細的 N0 consumer 類別：body evaluation/geometry/manual pose edit 為 REIMPLEMENT；auto-align/overlay/control-region/measurement 為 NATIVE UI/projection replacement；bodyMomentum 為 separate physics feature；GLTF four-weight conversion 為 export-only。完整 call-site inventory 仍未完成。

### 文件變更

- 更新 docs/NATIVE_REIMPLEMENTATION_PLAN.md：新增 N0 consumer / primitive 詳細查核表；釐清 MHR pure-Torch 的 reference-only 身分；更正 Euler product；補充 Momentum TransformT、ParameterTransform、skin influences 和 manual translation 的 primitive semantics。
- 更新 docs/MHR_SOURCE_TRACE_PLAN.md：分開 PyMomentum production-facing evaluator 與 pure-Torch adapter；補上 parameter offset、transform composition、8-slot skinning 和 normal source caveats；把 Euler mismatch 風險修正為 formula alignment pending numeric fixtures。
- 更新 docs/SOURCE_LOWER_LAYER_AUDIT.md：新增 consumer/feature boundary 表及未完成範圍。
- 更新 docs/WORK_STATUS.md：同步 source findings、主要分類和 N0/N1 下一步。
- 本日後續更新 WORK_LOG.md 和 LAST_WORK_REPORT.md 作為交接。

### 驗證界線與剩餘工作

- 本輪是 pinned-source inspection 和 GitHub documents update；沒有下載 MHR model assets，沒有建立 Numanoit C/HLSL/build/test source，沒有執行 MHR parity test、C tests、UCRT64 build、Windows/D3D11 runtime、PE import audit 或 benchmark。
- N0 consumer inventory 仍為 PARTIAL；尚須逐一關閉各 runtime/editor entry points、auto-align subfeatures、studio material fields、garment/hair bridges、Epic branches、persistence effects 和 native replacement decisions。
- N1 fixtures 尚未建立或執行：1/2/4/7-joint parent-tree ordering、root local/world behavior、單軸/雙軸/三軸非交換 rotations、pre-rotation、uniform scale、coordinate/unit conversion、inverse-bind palette、ragged/zero/invalid influences、normal transforms、Float32/Float64 accumulation tolerance。
- 不可把 source algebra comparison 寫成 executable pass；不得宣稱 Humanoit/MHR real-model parity。
## 2026-12-29 — Primitive source trace and document authority consolidation

### 查核基準與來源

- 本輪開始時 Numanoit main HEAD：eab5041a49c57eb754788f2ea91834889b830198；啟動時依序讀取 WORKING_RULES.md、WORK_PROMPT.txt、DOCUMENT_MAP.md、WORK_STATUS.md。
- 固定外部 source refs：Meta MHR v1.2.2 137525d1f27011afe65e475b9b3071518d43f954；Meta Momentum/PyMomentum v0.1.114 d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6；Humanoit 1.4.0 b802c2a8429c640fa871c23e3491e76a5778f9f4。
- 直接讀取 Momentum transform.h/.cpp、types.h、joint_state.h/.cpp、skeleton.h/.cpp、skeleton_state.cpp、parameter_transform.h/.cpp、skin_weights.h/.cpp、linear_skinning.cpp；MHR _torch_rig.py/_model.py；Humanoit src/body/rig.js。這些檔案與 commit links 已集中於 MHR_SOURCE_TRACE_PLAN.md。
- Numanoit repository tree 起始時只有 15 個 tracked blobs，沒有 C/HLSL/build/test source；本輪工作限於 source investigation 與文件規劃。

### Source-level findings

- Momentum TransformT 是 quaternion + translation + uniform scale；其 point/compose operations 可用純資料與 scalar/vector functions 重建，不需要移植 class 或 Eigen。
- Eigen quaternion coeff storage 是 xyzw，但 constructor 次序為 wxyz；此差異必須在 native data/serialization/HLSL boundary 明訂。
- Joint parameter vector 使用七個 channels [tx,ty,tz,rx,ry,rz,sc]；JointStateT 先組 local translation/pre-rotation/Euler rotation/exp2 scale，再與 parent state compose。
- Momentum joint_state.cpp 的 loop 實際從 Z、Y、X 順序右乘，code expression 為 qpre*qz*qy*qx；同段 inline comment 卻聲稱 Rpre*Rx*Ry*Rz。此為已確認的 source comment/code inconsistency；numeric convention 尚未 fixture-verified。
- SkeletonT constructor enforce parent index precedes child；SkeletonStateT::set 因此前提只做 single forward pass。MHR pure-Torch 使用 pmi level schedule；Humanoit JS 使用其 parent-index loop。
- Momentum ParameterTransform 使用 row-major sparse matrix；ModelParameters overload 加 offsets，CharacterParameters overload 可再加 character offsets。MHR pure-Torch 是 dense matrix mapping，joint translation offsets 分開加入；Humanoit 累加 sparse row entries。
- Skinning 差異：Momentum 固定 8 columns、setter 靜默 truncate、不 normalize、first exact zero break；MHR pure-Torch 使用 >1e-5 mask/scatter；Humanoit fixed-slot path 用 <=1e-5 break，另有 ragged offsets path。Humanoit export 4-weight path 不等於 CPU core limit。Momentum normal path 對 non-uniform scale 有 source TODO caveat。
- No legacy truncation/threshold/parallel runtime wrapper is adopted as Numanoit contract; native core direction remains validated variable-length CSR/ragged data.

### 文件變更與去重

- WORKING_RULES.md：明確劃分 downstream audit、upstream trace、native plan 的權威邊界。
- docs/WORK_PROMPT.txt：保留工作程序，固定移植原則改成引用工程規則與 specialist documents。
- docs/MHR_SOURCE_TRACE_PLAN.md：加入 Momentum primitive representation/operations、rotation comment inconsistency、FK/parameter-map/skinning details 和三 evaluator comparison。
- docs/SOURCE_LOWER_LAYER_AUDIT.md：移除重複的 upstream primitive facts，保留 backend identity 與 Humanoit downstream consumers。
- docs/NATIVE_REIMPLEMENTATION_PLAN.md：Joint/FK section 改成 Numanoit contract；native risk section 引用 upstream canonical source trace。
- docs/TRANSLATE.md：刪除重複 body/MHR solver audit，回歸 whole-repository platform/dependency/license overview。
- docs/IMPLEMENT_PLAN.md：Phase 0/4 改為引用 N0/N1、N2–N5 technical gates，不再維護第二套詳細 body solver gates。
- docs/DOCUMENT_MAP.md：重寫文件職責、權威邊界與任務路由。
- docs/WORK_STATUS.md：更新日期、狀態、source code/comment discrepancy、下一步 fixtures 和未執行項目。
- docs/LAST_WORK_REPORT.md：覆寫成本輪完整交接摘要。

### 驗證界線與剩餘工作

- 本輪依 pinned source 直接讀碼；沒有執行 Numanoit C/C++ build、tests、runtime、D3D11.1、PE audit 或 benchmark。
- 沒有新增 C/HLSL/build/test source，沒有取得或加入 MHR model assets，沒有新增第三方 runtime dependency。
- 文件修改後仍須逐檔 read-back，檢查標題層級、relative links、跨文件狀態與最新 main HEAD；尚未完成該 read-back 前不得稱文件驗證完成。
- 下一步優先是 N1 numeric fixtures 和 N0 downstream consumer coverage；source algebra preliminary check 不能替代 executable evidence。

### Final read-back verification

- 本輪修改的 11 份文件均由 main 重新 fetch/read back；GitHub 回傳的 blob SHA 與各檔內容已重新確認。
- recursive tree 檢查得到 16 entries / 15 tracked blobs；tracked file list 與本輪起始 15 個檔案相同，沒有意外新增／刪除 repository files。
- Markdown relative-link scan：0 broken relative links；heading-level scan：0 level jumps。
- MHR_SOURCE_TRACE_PLAN.md 加入的 Momentum、MHR、Humanoit pinned file URLs 對應本輪實際 fetch/read 的 source paths 和固定 commit。
- 這些是文件／source read-back checks，不是 C build、unit test、numeric fixture execution、D3D runtime 或 parity test。

- **狀態更正**：本節前一段「尚未完成該 read-back」是中途記錄；後續逐檔 read-back 已完成，以上檢查結果取代該暫時狀態。

## 2026-12-29 — Eigen 5.0.1 primitive and reduction trace

### Dependency resolution evidence

- Pinned Momentum CMakeLists.txt uses find_package(Eigen3 CONFIG REQUIRED) and rejects versions lower than 5.0.0 or at least 5.1.0; this is a 5.0.x acceptance range, not an unconditional 5.0.1-only requirement.
- Pinned pixi.toml requires eigen >=5.0.0,<5.1; pixi.lock resolves Eigen 5.0.1 packages, including win-64. This separates package-lock resolution from the broader CMake system-package boundary.
- Eigen 5.0.1 release commit: bc3b39870ecb690a623a3f49149a358b95c5781d. Directly inspected versioned Eigen 5.0.1 source documentation for Quaternion.h, SparseMatrix.h, SparseDenseProduct.h (page banner: 5.0.1-dev+bc3b3987).

### Primitive findings

- Eigen Quaternion coefficients are stored xyzw; scalar constructor is wxyz; pointer map expects xyzw. Eigen default Quaternion constructor is uninitialized, while Momentum TransformT default constructor explicitly installs Quaternion::Identity().
- Quaternion product is the Hamilton product with explicit component formulas. Quaternion × Vector3 uses u=2(q_vec×v), v'=v+q_w*u+q_vec×u; rotation interpretations require normalized q, and this path does not normalize.
- TransformT point/operator semantics were confirmed directly in Momentum transform.h/.cpp; TransformT × Affine3 returns a general Affine3 to preserve possible shear/non-uniform scale. fromMatrix assumes uniform-scaled rotation and is not a general decomposition.
- Eigen row-major SparseMatrix data has outer/inner index arrays, value array, and optional per-outer nonzero counts; compressed state is indicated by the optional counts being absent. For Momentum's RowMajor sparse matrix × dense vector path, SparseDenseProduct iterates each row and interleaves entries into two accumulators before adding tmp_a+tmp_b. Therefore floating-point result order can differ from a single sequential dot-product accumulation.
- Numanoit native plan now specifies its own deterministic row reduction order and treats SIMD/pairwise/GPU reduction as an explicitly tested separate mode; no Eigen object/expression templates are proposed as a dependency.

### Limits

- This trace covers Eigen quaternion and row-major sparse × vector source paths exercised by the examined Momentum types; it does not cover every Eigen architecture/SIMD specialization, compiler lowering, or runtime codegen.
- No standalone Eigen/Momentum binary tests or Numanoit numeric fixtures were executed. Mathematical source expressions and documentation are evidence for planning, not a claim of bitwise or cross-backend numeric parity.

## 2026-12-29 — N1 hand-calculable fixture specification

### 起始狀態與依據
- 本輪開始時 main HEAD：af1d8aca5e5269ee3f3285fcc7e2349635af9365；已依序讀取四份啟動文件，並重新讀取 NATIVE_REIMPLEMENTATION_PLAN.md、MHR_SOURCE_TRACE_PLAN.md、SOURCE_LOWER_LAYER_AUDIT.md、IMPLEMENT_PLAN.md、IMPLEMENT_DETAIL.md、LAST_WORK_REPORT.md 與 WORK_LOG.md。
- 本輪 source baseline 沿用已固定的 MHR v1.2.2、Momentum/PyMomentum v0.1.114、Humanoit 1.4.0 與 Eigen 5.0.1 source pins；沒有將舊 commit 描述成最新 upstream。
- 當前狀態仍是 source investigation/design；repository 沒有 Numanoit C/HLSL/build/test source。此輪只進行規劃文件深化。

### 工作內容
- 在 NATIVE_REIMPLEMENTATION_PLAN.md §7 新增 N1.1 fixture manifest，將抽象的「建立 numeric fixtures」拆成具體 ID、輸入、手算預期和待排除錯誤。
- 覆蓋 quaternion xyzw ABI、constructor/layout 混淆、non-commuting qy*qx 與 qx*qy、normalization/invalid quaternion policy、TRS composition、multiple roots、parent-order permutation、malformed FK schedule、dense/CSR parameter map、floating reduction order、blend-shape accumulation、variable-length LBS、weight validation、triangle normal、coordinate/unit、Float32/Float64 precision。
- 特別將 Momentum joint loop、header/comment、MHR pure-Torch 與 Humanoit JS 的 rotation semantics 對照規則寫明：source algebra agreement 不等於 executable numeric pass；expected outputs 不得由被測函式自行產生。
- 更新 WORK_STATUS.md：明確標示 fixture manifest 已規格化，但 executable tests 仍未建立／未執行；C/HLSL/native implementation 仍 NOT STARTED。

### 驗證界線
- 本輪只更新規劃／狀態文件。沒有新增 C/HLSL/test source，沒有執行任何 numeric fixture、C build、UCRT64 build、Windows/D3D11 runtime、PE import audit 或 benchmark。
- Fixture manifest 中的 expected values 是手算規格；實際 test oracle、machine-readable fixtures、C test runner 與 tolerance calibration 仍 PENDING。
- N0 downstream consumer inventory 仍 PARTIAL；未宣稱完整 call graph、所有 editor feature、Epic branch 或 persistence dependency 已閉合。
- 沒有下載 MHR assets、沒有加入任何 model data 或 runtime dependency。

### 下一步
1. 將 Q-ABI/Q-ROT/TRS/CSR/LBS/normal 基本 fixture 轉成 machine-readable test vectors，獨立核算 expected values。
2. 繼續追查 Humanoit 剩餘 entry points、garment/hair bridges、Epic branches、project persistence 和所有 indirect callers。
3. 只有在 rotation/root/FK/precision/skin contracts 有 executable evidence 後，才凍結 native joint/FK API 並進入 N2。


## 2026-12-29 — Correct skinning source boundaries and deepen primitive decomposition

### 查核基準

- 本輪開始時 Numanoit main HEAD：c180c504ee817b201ecaa042c71c2f32d104e4db；依序重新讀取四份啟動文件，並按任務路由重讀 SOURCE_LOWER_LAYER_AUDIT.md、MHR_SOURCE_TRACE_PLAN.md、NATIVE_REIMPLEMENTATION_PLAN.md、WORK_LOG.md 和前一份 LAST_WORK_REPORT.md。
- 固定外部 source pins：Meta MHR 137525d1f27011afe65e475b9b3071518d43f954；Meta Momentum/PyMomentum d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6；Humanoit b802c2a8429c640fa871c23e3491e76a5778f9f4。這些只代表本輪逐檔檢查的 snapshot。
- 直接檢查 Humanoit src/body/archive.js、scripts/body/pack.py、src/body/rig.js、src/posing/translate.js、src/epic/stance.js、src/math/mesh.js、src/body/index.js；並複核 Momentum joint_state.cpp/.h、skeleton.cpp、skeleton_state.cpp、transform.h、parameter_transform.cpp、skin_weights.cpp/.h、linear_skinning.cpp，及 MHR mhr/_torch_rig.py。

### 新確認的 source facts 與既有誤述修正

- Humanoit Momentum body data 的 writer scripts/body/pack.py 將 skin_weights 存入 weights、將 skin_indices 存入 jointIds；src/body/archive.js 檢查 weights.length === 73639 * 8。該 archive 的 offset 是 joint translation offset 欄位，並非 skin influence row offsets。
- Humanoit src/body/rig.js::skin() 每個 vertex 固定讀 8 slots，遇 weight <= 1e-5 即 break；此 function 不讀 skin.offsets，因此不是 ragged LBS implementation。
- Humanoit src/posing/translate.js::translatePose 是另一個獨立 pose-edit kernel：支援 optional skin offsets，若無 offsets 則 fallback 到固定 8 slots；它把 manual offset 轉成 parent rotating frame、沿 parent 累加 joint delta、更新 joints／optional skin matrix translations，再按 influences 傳播 vertex deltas。該 helper 被 src/body/index.js 和 src/epic/stance.js 呼叫，故是 Body/Epic shared utility，而非 rig.js LBS。
- Humanoit src/math/mesh.js::applySkin4 使用 CSR offsets 取每 vertex 前四個 influences，對保留 weights 重新正規化；結果供 src/studio/rig-export.js::skinSurface / GLTF export 使用。這是 export adapter，不是 body CPU evaluator 的限制。
- Momentum JointStateT::set 的 code loop 依 Z、Y、X 反向索引逐項右乘，實際 product 為 q_pre * q_z * q_y * q_x；joint_state.cpp 同段 inline comment 寫成 R_pre * R_x * R_y * R_z。Header 的 joint hierarchy 說明為 rz * ry * rx，與實際 loop 一致；故要精確記錄為 .cpp inline comment 局部錯誤，不能泛稱 header/code 全面互相衝突。仍未執行 Numanoit-owned non-commuting fixture。
- Humanoit recursive tree 含有獨立 Epic engine、DNA/head、hair/clothing、project persistence、services 和 QA/scripts；本輪只確認上述 direct callers，不宣稱 N0 全 repo call graph 已結束。

### 文件變更

- docs/MHR_SOURCE_TRACE_PLAN.md（commit 1ef16ffff9595ec87491902fa6939859826c2c74）：修正 evaluator influence comparison；明確區分 fixed-8 body LBS、optional-CSR pose-edit helper 和 4-weight export path；加入相應 pinned source paths。
- docs/SOURCE_LOWER_LAYER_AUDIT.md（commit e965dcb7bb8660685f9fcc29829e262fa29f5a2e）：修正 Body LBS 的資料格式描述；補充 Body/Epic 共用 translatePose call sites 和 kernel boundary。
- docs/NATIVE_REIMPLEMENTATION_PLAN.md（commit a33e9d36cedd52ac2557997833af90368a437380）：新增 §4.3，將 TransformT、JointStateT、SkeletonStateT、ParameterTransformT、SkinWeights/applySSD、Torch modules、Humanoit createRig closure、translatePose、applySkin4 映射到 plain arrays、explicit workspace 和 function-oriented kernels；指出第一階段 visual FK 可排除 IK-only derivatives 與 wrapper lifecycle。
- 本工作紀錄及狀態／交接文件隨後同步更新。

### 驗證界線

- 以上 source facts 由固定 commit 的實際檔案讀取支持；文件更新透過 GitHub contents API 完成。尚須 read-back 檢查所有被修改文件及最新 main tree。
- 沒有新增 C/HLSL/build/test source；沒有執行 numeric fixtures、C build、UCRT64 build、Windows/D3D11 runtime、PE import audit、MHR parity 或 benchmark。
- N1.1 仍是 specified manifest；machine-readable vectors、獨立 executable oracle 與 test runner 尚未建立或執行。N0 downstream call-site inventory 仍 PARTIAL。
- 沒有下載或加入 MHR assets、FMR1 assets 或其他 legacy model data；沒有新增 runtime dependency。

### 下一步

1. 將 Q-ABI/Q-ROT/TRS/CSR/LBS/NRM 及 root/FK 小案例製作成 machine-readable vectors，expected outputs 由獨立 scalar reference／手算導出。
2. 建立 source-difference matrix：MHR Torch、Momentum C++、Humanoit body rig、Humanoit translatePose 各自的 quaternion normalization、influence termination、FK schedule、precision、root 和 normal contract。
3. 繼續 N0 對 editor entry points、auto-align subfeatures、garment/hair bridges、Epic/DNA、project persistence 和 indirect callers 的逐項 audit；保持 PARTIAL 直到有完整 evidence。
4. N1 gate 通過後才凍結 C joint/FK/profile contract，進入 N2 scalar/math kernels。


### N1 machine-readable core fixture starter set

- 新增 docs/N1_CORE_FIXTURES.json（commit e82c23da18028e39bec49e3ee1bfe32b5c63fa85），提供 Q-ABI-01、Q-ROT-02、TRS-04、CSR-07、LBS-10、NRM-12 六項 machine-readable input/expected-output records。
- Q-ROT-02 的 Hamilton products 與 ez basis rotations 另以獨立 scalar quaternion arithmetic 核算；TRS-04、CSR-07、LBS-10、NRM-12 的預期結果亦逐項手算。JSON 可被 parse；expected values 只屬 fixture specification。
- 更新 NATIVE_REIMPLEMENTATION_PLAN.md（commit d654ddef9610a58955b0155a34cfe0c926004318），在 N1.1 manifest 連結 JSON，標示已涵蓋的六項 starter vectors、其餘待轉換 fixture IDs，以及 tolerance 尚未 calibration。
- 尚無 C test source／fixture runner，沒有把 vectors 對任何 Numanoit implementation 執行；Float32/Float64 tolerances 只是初始 proposal。N1 gate 未完成。

## 2026-12-29 — Pose translation scalar trace and control-frame fixture

### 查核基準

- Numanoit branch：main；本輪開始時 live HEAD 為 `516f5d7fa145bd6a0a2a676223bd6d82680480b8`。本輪開始時狀態文件記載的 `d354874...` 已不是 live HEAD。
- Humanoit 1.4.0：`b802c2a8429c640fa871c23e3491e76a5778f9f4`；直接讀取 `src/posing/translate.js`、`src/character/body-tree.js`、`src/body/rig.js`、`src/body/index.js`、`src/epic/stance.js`、`src/math/mesh.js`、`src/rig/body-tracks.js`、`src/studio/rig-export.js`。
- Three.js r181：`f265b19cceb299184bcc26653ad53452c4349e70`；直接讀取 `src/math/Quaternion.js` 和 `src/math/Vector3.js`。
- 本輪仍沿用 MHR 1.2.2 與 Momentum 0.1.114 的既定 pins；本次未把新查核範圍擴大到 MHR model assets。

### 新的 source-level findings

1. `translatePose` 實際是獨立 additive pose-edit kernel：offset 先按 `scale` 換算，再以 control-frame world quaternion 旋轉；每 joint delta 再繼承 control-frame 的既有 delta；接著更新 joint positions、optional skin-palette 3×4 translation columns，並按 skin influence rows 把 delta 加到已 skinned vertex positions。它不執行 FK，也不重算完整 LBS。
2. `controlFrame(data,i)` 的規則為 `segmentDrivers[i] ?? parents[i]`。FK `parents[]` 與 pose-edit `controlFrame[]` 不是同義資料；procedural body-tree 可令兩者不同。Numanoit 要將它們存為兩個明確 index arrays，並在 profile validation 階段建立 control-frame mapping。
3. `translatePose` 在有 `skin.offsets` 時走 CSR rows；沒有 offsets 時才使用 fixed-eight fallback 並於 `weight <= 1e-5` 停止。CSR path 本身不使用此 early-break threshold。這和 Humanoit Body CPU LBS 的 fixed-eight contract 是兩件事。
4. Three.js r181 `Quaternion.normalize()` 對 zero quaternion 指派 identity；`Vector3.applyQuaternion()` 的最低層是 \(t=2(q_{xyz}\times v)\)、\(v'=v+q_wt+q_{xyz}\times t\)。此處可以直接 scalarize，無須 C++/JS-style Quaternion 或 Vector3 objects。zero/non-finite policy 仍由 Q-NORM-03 定義。
5. 確認兩個 direct runtime call sites：`src/body/index.js` 和 `src/epic/stance.js`；`tests/rig/body-tracks.test.mjs` 是 test consumer。Epic stance 的 factory 有其他上層 consumer，但不因此把 Epic solver 混入 Momentum body path。
6. `src/rig/body-tracks.js` 的 `setBodyPose/trackTable/resetAssembly` 與 `src/studio/rig-export.js` 的 `posedRig/skinSurface` 屬 animation/GLTF adapter：會建立 Three Bone/Skeleton/AnimationClip object graph；其輸入主要已是 flat joint/rotation/scale/skin arrays。這些 class graph 不屬 CPU body solver，未來 native animation/export 應另以 flat node/track/accessor arrays 表示。

### Fixture 與文件變更

- `docs/SOURCE_LOWER_LAYER_AUDIT.md` commit `bbed3b9a80bc409ccc41a1f26bc1343c80134099`：新增 §14.3 `translatePose` scalar operation trace、control-frame distinction、Three.js primitive equations、runtime/test caller separation；新增 §14.4 將 animation/rig export object graph 標為 adapter/deferred feature；原 incomplete inventory section 移為 §14.5。
- `docs/N1_CORE_FIXTURES.json` commit `78dddfa7524d6c3036509d5ca82a764dcc2704c8`：新增 `POSE-TRANSLATE-15`。Fixture 使用三個 joints，令 joint 2 的 FK parent 為 0、control frame 為 1；用 joint 1 的 +90° Z rotation 測量 manual offset；加上 scale conversion、CSR vertex propagation 和 optional palette translation synchronization。N1 machine-readable starter vectors 由 6 項增至 7 項。
- `POSE-TRANSLATE-15` 的 expected deltas 為 joint 1=(0.5,0,0)、joint 2=(0.25,0,0)，weighted vertex delta=(0.35,0,0)，output position=(1.35,2,3)。以上以獨立 scalar quaternion-vector formula 和加權和 cross-check；float round-off 約為 \(10^{-17}\) 級，JSON oracle 使用精確簡化值。
- `docs/NATIVE_REIMPLEMENTATION_PLAN.md` commit `477389fccca59d243c3692f9a3ee824b9ed95263`：新增 §4.4 proposed pose-translation kernel data contract、兩張 parent/control-frame maps、CSR-only native policy、validation 和 non-frozen API boundary；N1.1 加入 POSE-TRANSLATE-15。

### 驗證界線

- 已直接讀取並對照上述 pinned source；JSON fixture 已構造並 parse，數值由獨立 scalar formula 核對。
- 這不是 Numanoit C implementation test。Repository 目前仍沒有 C/HLSL/build/test source，故 fixture execution 仍 `NOT_RUN`。
- 未執行 UCRT64 build、Windows/D3D11 runtime、PE import audit、performance benchmark 或真實 MHR parity；未下載任何 MHR/FMR1 model asset，未新增 runtime dependency。
- N0 consumer inventory 仍 `PARTIAL`；本輪只將已找到的 runtime/test/export call boundaries 分類，不宣稱全 repo call graph 已閉合。

### 下一步

1. 先 read-back 核對三份剛更新的文件與 JSON，再更新 WORK_STATUS/LAST_WORK_REPORT。
2. 將 Q-NORM-03、FK-05、FK-INVALID-06、CSR-ORDER-08、MORPH-09、LBS-EDGE-11、SPACE-13、PREC-14 補成 machine-readable vectors。
3. 繼續 N0，逐項追完 Epic/DNA/IK/conform、auto-align、animation/export、garment/hair、project persistence 的 indirect callers 和資料邊界。
4. N1 executable scalar oracle 和 tests 通過前，不凍結 C signature/profile ABI、不開始聲稱已實作。

## 2026-12-29 — Documentation read-back and notation correction

### Read-back results

- Re-fetched the source audit, native plan, fixture JSON, work log, last report and work status from `main`.
- `docs/N1_CORE_FIXTURES.json` parses as JSON and contains seven fixture IDs: Q-ABI-01, Q-ROT-02, TRS-04, CSR-07, LBS-10, NRM-12 and POSE-TRANSLATE-15.
- The new pose fixture's stored expected outputs were read back exactly: joint deltas (0,0,0), (0.5,0,0), (0.25,0,0); updated vertex (1.35,2,3); optional palette translations updated for joints 1 and 2.
- The read-back exposed missing inline-math delimiters caused by string escaping. Corrected them in the source audit, native plan, work log and last report; corrected the remaining control-frame condition in the audit separately.

### Corrective commits

- `docs/SOURCE_LOWER_LAYER_AUDIT.md` final notation correction: `a4efc63ba058d0d0d84f806f25d7ab4663a415ff`.
- `docs/NATIVE_REIMPLEMENTATION_PLAN.md` math delimiter correction: `8a016627497a51d8922d2e90bd4bd7d84e98d634`.
- `docs/WORK_LOG.md` math delimiter correction before this entry: `81349cd55207c62010078769f886acf51c48fef1`.
- `docs/LAST_WORK_REPORT.md` math delimiter correction: `41d798478189bc4817070113f37534ba544bc44a`.
- JSON fixture and original feature-content commits remain recorded in the preceding work-log entry.

### Verification boundary

This was a documentation read-back and JSON parse, not execution of a Numanoit kernel. The fixture manifest still says `implementation_execution: NOT_RUN` and `tolerance_status: PROPOSED_NOT_CALIBRATED`. The final repository ref/tree check and final status sync remain to be recorded after the remaining document updates.

## 2026-12-29 — Humanoit lower-level format audit and Blender interchange plan

### 起始狀態與 pins

- 依序重讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md。
- Numanoit main 起始 live HEAD：`b662644830900a8b16d6e6e1c20a4884e3a81fe5`；tree SHA：`6354e006a17d0d2c3b5f5a14c545afcf911b93b8`。此 HEAD 的提交只更新 WORK_STATUS，未修改 source。
- Humanoit 1.4.0 source pin：`b802c2a8429c640fa871c23e3491e76a5778f9f4`；recursive tree 有 3,097 entries，API 回應未 truncated。Tree 完整枚舉不代表逐一閱讀所有 files。
- Blender 官方 release/manual 與 Khronos glTF extension docs 以 2026-12-29 為查核日。

### Source audit

- Project ZIP：檢查 `src/app/storage.js`、`src/app/project-zip-worker.js`、`src/platform/project-file.js`。確認 project JSON/sidecars/hash-addressed asset、level-1 ZIP、Worker packaging、256 MB compressed limit、350 MB expanded aggregate limit、最多 256 entries 等 source-level constraints。
- FRMA v1：直接對照 `services/character-body/archive.mjs::encodeBody` 和 `src/epic/archive.js::readArchive`。格式為 JSON descriptor + 4-byte aligned little-endian typed-array slices，再 gzip level 5；屬 binary layout + compression。不是 Numanoit 可直接採用的模型資料。
- FMR1：對照 `scripts/body/pack.py` 與 `src/body/archive.js`，確認為歷史 private body package，依 WORKING_RULES 排除，不下載、不複製、不建立 parser。
- State/HAI：`src/state/binary.js` 和 `src/hair-studio/import.js` 是版本化 little-endian/typed-array serialization，不應與 gzip/DEFLATE codec 混稱。
- Hair L1：`src/hair-studio/locks/codec.js` 使用 stationary/alias/active mask、Int16 displacement 和 raw Float32 escape；source 明確禁止將量化 cache state 回饋 physics，註記位置誤差低於 0.015 mm。
- Dynamics cache：`src/dynamics/cache.js` 使用 root-relative Int16 position quantization、Float32 joints/rotations、optional refinement mask 及 per-frame DEFLATE blocks；這是 bake/cache path。
- 另確認 `src/posing/decode-solver.js` Base64→gzip→typed arrays 與 `src/clothing/stocking-pack.js` skip/count/data spans；generator 或資料分布仍待查。
- 已把 format findings 和 source links 寫入 TRANSLATE.md §15、SOURCE_LOWER_LAYER_AUDIT.md §15；完整方案集中在 FILE_FORMAT_DESIGN.md。

### Blender / Khronos format research

- Blender 5.3.0 官方 release page 顯示初次發布日 2026-11-10，並列為最新 stable；Blender 5.2 為 LTS。
- Blender 5.3 glTF importer 文件列出 glTF core features、extras/custom properties、animation/shape key/skinning，並將 `KHR_mesh_quantization`、`EXT_meshopt_compression`、`KHR_meshopt_compression` 列入 Import extension list。
- Khronos `EXT_meshopt_compression` specification 說明其作用於 bufferView，涵蓋 attributes、triangle/index data、morph targets 和 animation inputs/outputs；這是對幾何／動畫資料冗餘有針對性的 codec，不等同 generic ZIP。
- Blender importer 的列舉未包含 `KHR_draco_mesh_compression`；本輪因此不把 Draco 設為 Blender-first required extension。尚未實際在 Blender app 上測試，文件列表不是 runtime acceptance。
- 考量 Numanoit 強制 pure C11 runtime，meshopt 只有在 C11 encoder/decoder source、license 和 tests 通過後才可整合；不得直接引入 C++/WASM decoder。初始 Blender output 以 glTF 2 core GLB 為 baseline，quantization 可另設精度 gate。

### Planning decision / proposed boundary

- 分開 Numanoit native project（保存全部 authoring state）與 GLB interchange（Blender 可讀的 mesh/material/rig/morph/animation）。GLB 不會代替完整 `.numanoit` editing project；Blender 使用者可在匯入後另存 `.blend`。
- 對 native project 先減少 JSON/Base64 的 numeric-array representation overhead、重複 assets 和 derived data，再使用 typed blocks/SoA/CSR、適當 index width 和 per-block compression；不把 ZIP/gzip 套到已壓縮 image/GLB/ZIP。
- Solver authoritative state 不量化；lossy quantization 只允許在有明確 error budget、cache invalidation 和 readback tests 的 export/cache boundary。
- ZIP 目前仍可作 native project container baseline；只有實測證明 whole-file loading/central directory/random access 等造成瓶頸，才考慮自有 64-bit chunk container，避免無必要地重造 archive parser。
- 全部 schema、precision、codec selection 都是 PROPOSED，未凍結。

### Documentation changes

- 新增 `docs/FILE_FORMAT_DESIGN.md`（commit `a021fabaf1fc9107cd5c7599be726e5e9d47f658`）。
- 更新 `docs/DOCUMENT_MAP.md`，加入 file-format authority 與任務路由（commit `8e2774126b4648d24b1f17e7168c65d37ac868ba`；後續補齊 authority row 的修正 commit `2098a284152dc9fa2db0225929ff309fdcf50d2a`）。
- 更新 `docs/IMPLEMENT_DETAIL.md`，將 API/ownership contract 與格式 schema 分開（commit `4e250ac882da7cfe8f5a605696fc71b369f3f1e9`）。
- 更新 `docs/TRANSLATE.md`（commit `e054d36b39c0f03e705af5d8d220299d1e6fad91`）及 `docs/SOURCE_LOWER_LAYER_AUDIT.md`（commit `45b4d6f7303292fbf0eacec61b07c514a23165fd`）。
- 所有變更限於 documentation；未修改 Numanoit code、Humanoit source 或 assets。

### Verification and limitations

- 已從 GitHub main read-back 新增的 format design 與各文件更新，核對文件路由、source pins 和 section 尾端。
- 未讀完 Humanoit 的 3,097 entries；所有 hair/cloth/Epic/DNA/IK/conform/GLB extension/project migration consumers 尚未閉合。整體 Humanoit audit 仍 PARTIAL。
- 未執行 Blender 5.3 import/round-trip、Numanoit C11 build/test、format fuzz/security tests、壓縮率／時間／記憶體 benchmark；沒有任何實測數字。
- 未下載 MHR/FMR1/private model assets，也未新增任何 runtime dependency。
- Numanoit 仍沒有 C/HLSL/build/test source；本輪不代表 implementation started。

### 下一步

1. 優先完成 Humanoit downstream N0 consumer graph 與 N1 executable convention tests；不因規劃文件增加就跳過既定 gate。
2. 依 FILE_FORMAT_DESIGN.md F0 逐一追完所有 archive/binary writer、reader、indirect callers、asset manifest、extensions、migration 和 license。
3. F0 完成後才凍結 F1 native project/GLB schema；先做 core GLB Blender import fixtures，再測 quantization/meshopt profile。
4. 未通過 N1/F1 前不建立正式 native codec/reader/writer source，不聲稱完成 parity 或 compression benefit。


## 2026-12-29 — Global source decomposition gate and external-only compression policy

### Starting baseline
- 依序讀取 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md。
- Numanoit main 起始 live HEAD：712fa7859f1061d2ca5c33e14f5178b5ed878c2b；tree：cf8523656048ee81e2b354200e509e7b429b5470。此為本輪 documentation update 前的基準。
- Humanoit 1.4.0 source pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4；recursive tree 3,097 entries / 159 directories / 2,938 blobs，API 未截斷。

### Source work performed
- 核對 Humanoit tree census：src 1,453、tests 743、scripts 388、services 80、public 150、docs 39 files。這是 tree metadata 統計，不代表逐檔閱讀完成。
- 閱讀 Humanoit README、AGENTS、LICENSES、package manifest 和主要 repository structure。
- 直接抽查 stage.js / figure.js 的 Three.js scene/render assembly、project-file.js ZIP validation、storage.js project persistence、hair curves/locks/frames/dynamics/import/meshSolve 及 clothing pattern/pattern-mesh/weld/cloth-contact/cloth-bending/drape/nedo/cloth-host。
- Hair samples 已辨識 CatmullRomCurve3/Vector3 wrappers、typed-array frame transport、lock build pipeline、constraint-based hair dynamics、AnyHair Worker/WASM adapter、HAI binary layout。
- Clothing samples 已辨識 plain pattern records、Bezier/edge sampling、ShapeUtils triangulation wrapper、local half-edge improvements、union-find weld、flattened BVH contact、array bending data、lossy cache representation 和 NeDO service packet boundary。
- 上述均屬 representative samples；沒有宣稱 Hair/Clothing 或整體 Humanoit call graph 完成。

### Planning decisions
- 新增 SOURCE_DECOMPOSITION_PLAN.md，建立全 repository audit workstreams、coverage register、per-module evidence schema、SD-0..SD-11 work packages 和 global implementation-readiness hard gate。
- Phase 0 改為全 Humanoit source decomposition；在 global gate 通過前，不開始任何 Numanoit production C11/HLSL/runtime/build/test implementation，包括原先允許平行進行的 Win32 shell / static renderer。
- Numanoit 不提供壓縮／解壓縮。native project/GLB 使用 raw uncompressed data；刪除 runtime ZIP/GZIP/DEFLATE/zlib/meshopt/Draco/cache codec/quantization-for-size 路線。
- 舊 .humanoit ZIP 若日後核准轉換，規劃為獨立 offline converter script 呼叫使用者已安裝的 7-Zip 展開標準 archive，再由 semantic converter 做 schema migration。converter 未實作；不假設 7-Zip 可解析自訂 cache codec。
- 更新 WORKING_RULES、WORK_PROMPT、DOCUMENT_MAP、FILE_FORMAT_DESIGN、TRANSLATE、IMPLEMENT_PLAN、IMPLEMENT_DETAIL、NATIVE_REIMPLEMENTATION_PLAN；增補 SOURCE_LOWER_LAYER_AUDIT Hair/Clothing samples；WORK_STATUS 和 LAST_WORK_REPORT 同步狀態。

### Validation and limitations
- 本輪尚未建立 Git tree/commit 或更新 main ref；所有修改仍需整合、commit、read-back verification。
- 沒有 Numanoit C/HLSL/build/test source 修改，沒有 Humanoit source/asset 修改。
- 沒有 UCRT64 build、Numanoit tests、Windows/D3D runtime、PE audit、Blender executable test、7-Zip invocation 或 benchmark。
- Humanoit 3,097 entries 只完成 tree census；所有 source/call graph coverage 仍 PARTIAL；Hair/Clothing 僅 INITIAL SAMPLE。


## 2026-12-29 — Body / Rig / Pose / Dynamics second source-decomposition pass

### Source trace added
- Confirmed src/app/models.js::getEngine branches into two distinct engines: epic via loadEpic and momentum via src/body/index.js::loadBody; project state is shared at app level but solver data model is not.
- Read src/body/rig.js: 127-joint state, sparse parameter accumulation into 127×7 channels, quaternion hierarchy propagation, 750 corrective features to 3,000 ReLU hidden values, packed sparse shape/pose delta application, 127 affine 3×4 matrices and up to 8 influences per vertex.
- Read src/posing/index.js, deform.js, translate.js, skin.js: Epic createPoser workspace, hierarchy forward transform, bind-relative affine palette, sparse weighted vertex deformation, corrective/foot lock/arm clearance/surface relief/ground order; manual translation is parent-frame + ancestor additive and sparse-weighted to vertices. Epic skin table source states 54,412 vertices / 342 bones / 243,038 entries / 16 Float32 coefficients per entry, with at most 12 strongest influences after threshold and normalization.
- Read src/dynamics/body-momentum.js, support-audit.js, support-wrench.js, support-impulse.js, selected ankle-mechanics.js, series-fibre.js and selected dynamics/engine.js sections. Support audit order: bindBody → bodyMomentum → centredMomentum → normalSupport → groundSupport → ankleWork/solveAnkle. Pressure solve, CoP/tilt distribution, friction-cone traction, normal-support impulse history and unresolved residual were inspected in source.
- Search confirmed selected callers for bodyMomentum, groundSupport, normalSupport, legBalance, solveAnkle, prepareFootLock, prepareLegs and createClearance.
- Inspected source of body-track tests and selected synthetic dynamics tests; tests were not executed.

### Asset / test boundary
- tests/body/engine.test.mjs requires body/momentum.fmr. That FMR1/MHR-derived model asset is excluded under the existing no-MHR/private-model-asset rule. It cannot be used as a Numanoit acceptance fixture or copied as native model data.
- The Epic posing/skin-v1.bin table is also a model data dependency. Its source, generation process and redistribution rights remain to be audited; source code readability does not authorize model-data redistribution.
- A native algorithm test suite must use Numanoit-owned synthetic/procedural model data and independently defined expected results. No MHR or Humanoit model asset was downloaded in this round.

### Status
- Added SOURCE_LOWER_LAYER_AUDIT.md §17.
- Updated SOURCE_DECOMPOSITION_PLAN coverage rows: Body/MHR PARTIAL, Rig/Pose PARTIAL, Dynamics PARTIAL.
- Updated WORK_STATUS and LAST_WORK_REPORT.
- Full app command/preset/undo/persistence graph, model asset provenance, all IK/animation/motion callers, full dynamics-engine state machine and independent numerical oracles remain open.
- No Numanoit C/HLSL/runtime/build/test code, no UCRT64 build, no runtime tests, and no 7-Zip invocation occurred.

 
## 2026-12-29 — SD-0 path-based source inventory created

- Re-fetched the pinned Humanoit 1.4.0 recursive tree at commit b802c2a8429c640fa871c23e3491e76a5778f9f4; verified tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71, 3,097 entries, 159 directories, 2,938 blobs, not truncated.
- Generated docs/SOURCE_FILE_INVENTORY.csv with 3,097 rows and Git object metadata (path, type, mode, SHA, size), provisional role candidate, classification basis and NOT_READ_IN_CENSUS marker.
- The role candidates were assigned using paths/extensions only; no claim that every file's semantic purpose, generated status, runtime use, asset provenance or license has been verified.
- Candidate counts: DIRECTORY 159; SOURCE_CANDIDATE 1,449; TEST_SOURCE_OR_FIXTURE 743; SCRIPT_OR_TOOL 389; DOCUMENTATION_OR_LEGAL 96; ASSET_OR_DATA 136; UI_ENTRY_OR_STYLESHEET 75; BUILD_DEPLOYMENT_OR_MANIFEST 21; STRUCTURED_DATA_OR_MANIFEST_PENDING 25; EMPTY_DIRECTORY_MARKER 4; UNKNOWN_PENDING 0.
- Updated SOURCE_DECOMPOSITION_PLAN.md, DOCUMENT_MAP.md and WORK_STATUS.md. SD-0 remains in progress until content verification and file-to-feature mapping are complete.
- No production code, tests, builds, archive conversion, or 7-Zip invocation performed.


## 2026-12-29 — Editor / Workspace / Persistence lower-layer trace

### Baseline and source pins
- Numanoit main baseline before this documentation round: 0846f387dd8ed758ef46d2030ed3136b5be4d1f7; tree bc018491a5e84e545bf87845bfdce4467d68b308.
- Humanoit source remained pinned to azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4; its main branch still resolved to this commit at the time of verification.
- The pinned commit is titled "Release Humanoit 1.4.0" (2026-12-27); GitHub's release-by-tag endpoint for 1.4.0 returned NOT_FOUND, so only the commit identity is claimed, not a GitHub Releases entry.

### Source trace
- Read the four required Numanoit startup documents in mandated order, then followed DOCUMENT_MAP routing to SOURCE_DECOMPOSITION_PLAN, SOURCE_LOWER_LAYER_AUDIT, MHR_SOURCE_TRACE_PLAN, NATIVE_REIMPLEMENTATION_PLAN, TRANSLATE, FILE_FORMAT_DESIGN, IMPLEMENT_PLAN and IMPLEMENT_DETAIL.
- Traced Humanoit entry dispatch in src/start.js: editor/body/lab/face are separate dynamic entry routes; body/main.js, lab.js and precision/studio.js are not the same Editor lifecycle.
- Inspected app/editor.js ctx aggregation, bindRuntime/projectWorkspace/editorSession factories, edit checkpoint/drag/commit/abort, frozen snapshots, undo/redo, setup and project save paths.
- Inspected snapshots.js structural sharing/typed-array equality, reset.js tab-specific restore projection, runtime.js engine/asset cache, models.js engine split, projects.js workspace state, project-autosave.js ticket scheduler, project-recovery.js user-selected legacy recovery and assistant-recovery.js per-tab recovery.
- Traced persistence layers: storage.js JSON/attachment/archive functions; project-library.js IndexedDB stores; project-file.js validation; project-zip-worker.js worker ZIP operation; legacy-project.js schema normalization; source.js gzip/fingerprint source record; state/binary.js Creator body/face binary cursor.
- Compared three project backends: browser File System Access + navigator.locks, Companion request adapter, local Vite service at services/projects.mjs. Verified local service path/origin validation, revision/conflict checks, temporary file + lock + rename/link write paths and bounded Windows rename retries.
- Inspected automation/session.js and automation/files.js boundaries to confirm file operations depend on projectStore and assistant permission/command dispatch.

### Findings
- Editor is not one class hierarchy: it is a large mutable ctx record with closure-bound controller factories and explicit resource references.
- Gestures use transaction-like pending checkpoints; drag previews do not each create undo records; commit records only changed snapshots; abort restores the checkpoint. Undo history is capped at 90 and a new edit clears redo.
- freeze/sameValue implements structural sharing and typed-array-aware comparison; reset operations are projections over selected state domains.
- Workspace parking preserves document/history/origin/selection context, but does not prove every parked workspace owns a separate renderer or GPU resources.
- Autosave is a ticket state machine coupled to assistant pairing/link/control/files authorization; timing policy is minimum 3 s, 10 s completion cooldown, 20 s maximum delay, and 500 ms busy retry. This must not be copied as generic autosave semantics without a decision about the Assistant feature.
- .humanoit uses a ZIP container with project JSON, optional JSON documents, SHA-256-addressed assets and thumbnail. Creator body/face state binary, preset gzip source, skin table and HAI/FRMA/FMR formats are separate data paths.
- Browser, Companion and local development project stores share an interface but have different permission, identity, locking, version and atomic-write semantics.
- Added SOURCE_LOWER_LAYER_AUDIT.md §18; registered Application/Editor/Workspace and richer Platform/Storage coverage in SOURCE_DECOMPOSITION_PLAN.md.

### Planning correction
- MHR_SOURCE_TRACE_PLAN.md previously implied that C kernels could begin after N0/N1 once no MHR download was required. This conflicted with the higher-level global readiness hard gate.
- Corrected the wording: MHR weights are not a prerequisite for source-independent research, but no production C11/HLSL/Win32/D3D/runtime/build/test implementation may begin before SOURCE_DECOMPOSITION_PLAN.md §8 passes.

### Test/source inspection and limitations
- Inspected selected tests: app projects/autosave/legacy-project/project-size; platform project-store/web/start-editor; Companion projects; state binary; character-runtime project migration. Tests were not executed.
- Some tests require local/private Epic character assets. No Humanoit model data, MHR/FMR1 package or private asset was downloaded.
- Only selected files and ranges were read; no claim of full 3,097-blob content verification or complete caller closure. Hair/Clothing remain INITIAL SAMPLE; App and Platform remain PARTIAL.
- No Numanoit implementation source, test, build integration, runtime, 7-Zip converter or benchmark was created or run. The global implementation gate remains closed.


## 2026-12-29 — Source-audit architecture refactor and existing-analysis reuse rule

### Baseline and required reading
- 本輪文件重組開始時 Numanoit main HEAD：`c737b735a452edc952af49f612234ae511873568`。
- 依使用者指定順序讀取 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md。
- 檢查 README、FEATURE_SCOPE_OPTIONS、TRANSLATE、SOURCE_DECOMPOSITION_PLAN、SOURCE_LOWER_LAYER_AUDIT、MHR_SOURCE_TRACE_PLAN、NATIVE_REIMPLEMENTATION_PLAN、FILE_FORMAT_DESIGN、IMPLEMENT_PLAN、IMPLEMENT_DETAIL、NAMING_CONVENTIONS、N1_CORE_FIXTURES、WORK_LOG 和既有交接／狀態頁。
- 原 SOURCE_LOWER_LAYER_AUDIT.md 約 80 KB；其 §1–§18 包含 Body/Rig/Pose/Dynamics、Renderer/dependencies、Format/Storage、Hair/Clothing、Application/Workspace 等不同閱讀單位，且已有可辨識的主題邊界。

### Changes
- 新增 docs/source-audit/BODY_RIG_POSE_DYNAMICS.md，承接原 §1–4、§12–14、§17。
- 新增 docs/source-audit/RENDERER_NATIVE_BOUNDARIES.md，承接原 §5–11。
- 新增 docs/source-audit/FORMAT_STORAGE_CONSUMERS.md，承接原 §15。
- 新增 docs/source-audit/HAIR_CLOTHING_AUDIT.md，承接原 §16。
- 新增 docs/source-audit/APP_WORKSPACE_PERSISTENCE.md，承接原 §18。
- SOURCE_LOWER_LAYER_AUDIT.md 改為穩定索引，保留舊章節編號路由、權威邊界、目前 coverage 和既有 source analysis 的重用原則。
- WORKING_RULES.md / WORK_PROMPT.txt / DOCUMENT_MAP.md 加入閱讀既有分析、比對 source pins、優先回填同一 owner、只有真正新增獨立主題才建新檔的規則。
- WORK_STATUS.md 改為 current-only 狀態頁；過去研究／歷史依舊留在本 append-only log。
- README、SOURCE_DECOMPOSITION_PLAN、NATIVE_REIMPLEMENTATION_PLAN、IMPLEMENT_PLAN、TRANSLATE、LAST_WORK_REPORT 的文件路由已同步。

### Verification boundaries
- 本輪是文件結構重組和既有 source findings 搬移；不是新增 source audit completeness，也不是產品實作。
- 原章節內容搬移時保留原始段落與章節編號；僅修正拆入子目錄後的 root-relative Markdown links。
- No Numanoit production source/build/test changes; no Humanoit source or asset changes.
- C/UCRT64 build、numeric test execution、Windows/D3D runtime、PE audit、Blender app test、7-Zip conversion 和 benchmark 均未執行。


## 2026-12-29 — Rename working rules to plain text and simplify navigation

- 依序閱讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md；本輪基準 main HEAD 為 `970b261fe16dbba7184df7fa13d4bd91d0afa014`。
- 新增 repository root 的 WORKING_RULES.txt，將強制規則重新編排為快速檢查、硬性技術邊界、研究證據、影響檢查、C/ownership、test/performance、assets/licenses、document ownership。
- 現行入口及文件路由更新為 WORKING_RULES.txt：README.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/FEATURE_SCOPE_OPTIONS.md、docs/NATIVE_REIMPLEMENTATION_PLAN.md。
- 舊 WORKING_RULES.md 的歷史名稱保留於本工作紀錄的先前 entries；不回寫過往紀錄。
- 本輪僅修改文件，沒有 C/HLSL/build/test/runtime/assets 變更；沒有執行 build、tests、Windows/D3D runtime、PE audit 或 benchmark。

## 2026-12-29 — Hair frame transport and motion lower-layer trace

### Baselines and source ownership
- 本輪開始時 Numanoit main HEAD：84a7c0c43d4ca3ef9706b2de6e18c9f46e5c6d84；Humanoit 1.4.0 main 仍指向 pinned commit b802c2a8429c640fa871c23e3491e76a5778f9f4。
- 依 WORKING_RULES.txt、WORK_PROMPT.txt、DOCUMENT_MAP.md、WORK_STATUS.md 的強制順序啟動；先閱讀 SOURCE_DECOMPOSITION_PLAN、SOURCE_LOWER_LAYER_AUDIT 和 HAIR_CLOTHING_AUDIT 的既有章節，沒有新增重複 specialist file。
- Humanoit pin 的 release commit message 為 Release Humanoit 1.4.0 (#175)，日期 2026-12-27；live main 與原 pin 相同。

### Source evidence added
- 更新 docs/source-audit/HAIR_CLOTHING_AUDIT.md §16.3，新增 frame transport scalar/data flow、Hybrid lock solver、dense strand/guide dynamics、contact/friction primitives、caller/lifecycle branches 與 test evidence。
- 查閱 locks/frames.js、locks/motion.js、locks/motion-contact.js、locks/friction.js、locks/field.js、locks/build.js、locks/live.js、locks/game-clip.js、locks/worker.js、locks/render.js、anime-motion.js、anime-locks.js、hair-studio/index.js、preview.js、dynamics.js、strand-worker.js、strand-preview-worker.js、scalp-field.js、contact.js 等指定 source files。
- 查閱 lock-frames、lock-motion、lock-friction、strand-only、lock-shape、scalp-field tests；僅讀取，沒有執行。
- 比對 Three.js r181 Vector3 的 primitive operations；該 source 只用於確認 wrapper 可被攤平為 XYZ scalar data and operations，沒有把 framework source 誤稱為 Numanoit code。

### Findings
- Hair Hybrid lock path 與 dense guide/strand path 是兩套獨立 solver。Hybrid lock solver lockDt=1/60，使用 parent/leaf sharing、dynamic nodes、torsion/bend/rest-length correction、surface contact/friction、sleep/wake 與 full-state snapshot/restore；dense solver dt=1/120，使用 guide inverse weights、span 1/2/4 distance constraints、four-pass XPBD、scalp/contact projections 與 ellipsoid colliders。
- previewHair 根據是否有 rig 選擇不同 solver；index.js 也按 Hybrid mode 選擇 solver。Worker/local fallback 對 dense path 共用 simulate，但不能推論 Hybrid 与 dense 數值等價。
- Frame basis、local/world coordinate transform、arc length/curvature/envelope、roll transport 多數已降到 typed-array loops 和 scalar arithmetic。Three.js Vector3 只在部分 orientation/classification helper 用作 mutable XYZ scratch container。
- Contact 不只有 centerline test；Hybrid 有 center/rail/chord probes 和 material friction，dense path 有 polar scalp map、3D contact volume、bilinear/trilinear sampling 與 finite-difference projection。

### Limits and work order
- Hair audit 仍為 INITIAL SAMPLE。尚未閉合全曲線/preset/groom callers、guide/follower/import/author/trim lineage、cluster determinism、cache/session/storage schemas、all worker lifecycles、moving contact provenance、game/portrait/HAI/GLB reader-writer chains、AnyHair WASM and service/license decisions、完整 test matrix 與 independent oracles。
- 沒有執行任何 test；沒有執行 build、Windows/D3D runtime、PE import audit 或 benchmark。沒有修改 Numanoit production source、HLSL、build、test code 或 assets。
- 本輪的 Hair evidence expansion 不改變 SD-0 → SD-1 → SD-8 → remaining work packages 的既定順序，也不改變 SOURCE_DECOMPOSITION_PLAN.md §8 global hard gate。SD-0 的 3,097-entry content-verified classification 仍未完成。

## 2026-12-29 — SD-0 root, entrypoint, build and CI content-verification pass

### Live baselines and read procedure
- Numanoit main live HEAD at task start: `548f1855cf2ce42c5a433d297c3dab9feaadb11b`.
- Humanoit `main` still points to `b802c2a8429c640fa871c23e3491e76a5778f9f4` (1.4.0); recursive tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`, 3,097 entries, 159 trees and 2,938 blobs, `truncated=false`.
- Re-read the four mandatory startup files in order and followed DOCUMENT_MAP to SOURCE_DECOMPOSITION_PLAN, SOURCE_LOWER_LAYER_AUDIT, TRANSLATE and the existing APP_WORKSPACE_PERSISTENCE specialist. No duplicate specialist document was created.

### SD-0 content verification
- Read the full contents of 23 Humanoit blobs: `.gitignore`, `AGENTS.md`, `AUTHORS`, `CONTRIBUTING.md`, `LICENSE`, `LICENSES.md`, `README.md`, `SECURITY.md`; six root HTML pages; `package.json`, `package-lock.json`, `vite.config.js`; and the six files under `.github/` (funding metadata, issue/PR templates and two workflows).
- Marked all 159 directory objects `TREE_TYPE_VERIFIED`; marked those 23 read files `CONTENT_VERIFIED`. The other 2,915 blob rows remain `NOT_READ_IN_CENSUS`. Updated role labels for the two GitHub issue templates from a YAML-extension guess to their verified governance/documentation role.
- Verified `index.html` and `editor.html` share one Git blob and both use `data-entry="editor"`; `body-preview.html`, `lab.html`, and `face-lab.html` select body/lab/face entry keys; `face.html` is a legacy query-mapping redirect to `editor.html`, not an independent face engine.
- Parsed the full npm lockfile: lockfileVersion 3; 20 direct production dependencies, 7 direct dev dependencies, 182 lockfile package instances and 178 distinct package names. Read `vite.config.js` to separate web build inputs/plugins from local development service plugins and its dev-only MCP child-process setup.
- Read both GitHub workflows. The CI workflow runs Node 24 on Ubuntu, public tests, license/package audits and web build for PRs/main pushes; it does not run the full test script or the separately defined web/workspace/export QA scripts. The other workflow checks package source availability on manual/scheduled triggers.
- Read repository policies and notices. Humanoit's MIT license covers original code/documentation and only the three explicitly listed Soft Porcelain v1 maps; LICENSES.md excludes most models/data/artwork/media and records separate third-party, private and pending-rights material.

### Owner-document changes
- Updated `SOURCE_FILE_INVENTORY.csv` with the verified directory/file status and content-based classification notes.
- Extended `APP_WORKSPACE_PERSISTENCE.md` §18.1 with the HTML-to-entry-key mapping.
- Extended `TRANSLATE.md` §9 with the upstream Vite/build/CI execution boundaries and what CI does not run.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` SD-0 ledger counts without changing the global gate or claiming SD-0 complete.

### Limits and validation
- This is root/control-plane inventory work, not a complete application call graph or a lower-level algorithm audit. The source callers of each entry and all remaining feature/module files still need review.
- No Humanoit tests/build were run; this work only inspected their definitions. No Numanoit build/tests, Windows/D3D runtime, PE audit, benchmark, asset conversion or implementation was performed.
- The global implementation gate in SOURCE_DECOMPOSITION_PLAN.md §8 remains closed. Hair remains INITIAL SAMPLE; App/Workspace remains PARTIAL; SD-0 remains IN PROGRESS.

## 2026-12-29 — Companion source-boundary, duplicate-function and SD-0 verification pass

### Baselines and reading route
- 本輪 Numanoit live main 起始 HEAD：`6a9a65103f376a09b0276d14827bbb410544a723`；Humanoit source pin：1.4.0 `b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- 依序重讀 `WORKING_RULES.txt`、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md`、`docs/WORK_STATUS.md`，並先查既有 TRANSLATE 與 APP_WORKSPACE_PERSISTENCE 專題內容，避免重複建立 Companion 文件。

### Rule and inventory
- 在 `WORKING_RULES.txt` 的 SOURCE READING AND REUSE 加入跨 Humanoit／dependency 的 semantic-overlap 判斷：必須沿 exact callers 比對 inputs/outputs、units、coordinate spaces、precision、state/lifetimes、failure behavior，再判定 consolidated kernel、separate module/backend 或 exclude。規則 commit：`65df621c1e6ad0ee6882c0e83f903bbc9ccc93ad`。
- 完整讀取並分類 19 個 Companion source/launcher/build files，以及 community README 和四個 zero-byte .gitkeep；`SOURCE_FILE_INVENTORY.csv` 新增 24 個 CONTENT_VERIFIED，commit：`3935b6f09c84904cd64df6781ad7b2b1160864c9`。
- SD-0 內容已驗證總數從 23 增至 47/2,938 blobs；2,891 blobs 仍為 NOT_READ_IN_CENSUS，159 directories 仍為 TREE_TYPE_VERIFIED。SD-0 並未完成。

### Companion source decomposition and overlap decisions
- HTTP service：`companion/main.mjs` composition；`companion/server.mjs` route/Host/Origin/grant/request lifecycle；`companion/pairing.mjs` one-use approval and bearer-token session lifecycle；`companion/native.mjs` optional NeDO/speech subprocess commands and capability probes。
- Browser boundary：`src/platform/web/companion.js` is the editor-side approval/client/capability/update/request lifecycle; `companion-projects.js` is a ProjectStore adapter. Actual filesystem permissions/path validation/revision conflict/temporary-write/atomic-publish live in `services/projects.mjs`. Do not merge the adapter with the file service or browser directory backend.
- MCP boundary：`mcp/bridge.mjs` uses WebSocket nonce/challenge/proof, correlation IDs, schema validation, cancellation and no replay of sent commands. It is not the same protocol as Companion HTTP bearer pairing; do not unify them based on localhost or superficial token similarity.
- Release boundary：`companion/build.mjs`, `cli-build.mjs`, `runtimes.mjs`, platform builders/launchers/setup are build/install tools; `update.mjs` and `unpack.mjs` handle Companion release activation. Their ZIP/fflate uses do not justify a Numanoit compression library.
- `tests/companion` selected server/reconnect/native/projects/self-update/package/Windows/macOS/ports test declarations were inspected as test-source evidence only. Tests were not executed; test names or assertions do not prove passing behavior.

### Consequences and limits
- Companion/MCP stays optional and out of the first Numanoit executable. The native service bridge, browser grant store, MCP control plane, release packaging and local Python/NeDO/speech jobs are independent integration concerns. If later approved, define separate protocol/security/job-lifetime gates first.
- Hair's Hybrid lock and dense guide solvers remain distinct algorithms; shared frame/vector scalar primitives are candidates for separately verified common kernels, not a reason to merge solver state/integrators/contact pipelines.
- No Humanoit/Numanoit tests or builds were run; no model/private assets downloaded; no production C11/HLSL/Win32/D3D/runtime/build/test implementation started. SOURCE_DECOMPOSITION_PLAN.md §8 remains closed.
- Next work remains SD-0 content census, then SD-1 caller/event/command closure and SD-8 format/storage producer-consumer closure. Further lower-layer tracing must follow those dependencies and update existing owner documents only.

## 2026-12-29 — Humanoit cloth/NeDO caller and backend decomposition

### Exact source pins
- Humanoit: `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`.
- Original NeDO: `zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a` (Apache-2.0).
- NeDO-Blender: `Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720` (GPL-3.0-or-later project, with Apache-2.0 upstream notices).
- NeDO-Metal: `eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2` (Apache-2.0 repository, with third-party NOTICE).

### Humanoit call chain and backend selection
- `services/cloth-bake.mjs` validates localhost requests, bounds payloads, serializes jobs per lane, cancels child processes, caches small RAM results and calls `companion/native.mjs::bakeCommand`.
- Tailored cloth path: `scripts/cloth-bake/solve.py` builds `TailoredSolver(NedoSolver)`; adds rest-target restoring force and optional neckline stitch gradient to the general solver; uses 1/120 s and six learned updates. `apple_optimizer.py` swaps only the optimizer call to MLX and delegates native methods, preserving CPU contact/other methods.
- Pattern path: `scripts/cloth-bake/garment.py` uses 1/300 s and five learned updates. Its Metal route calls NeDO-Metal `MetalSolver` / MLX `GarmentOptimizer`. Its portable route imports NeDO-Metal Warp `broadphase`, `forces`, `truncate`, `scene`, while importing NeDO-Blender `LearnedOptimizer`, `MeshGraph`, checkpoint and C99 `native_bridge`. This is a deliberate hybrid integration, not a single upstream backend.
- Optional CUDA path `garment_cuda.py::DeviceNetwork` contains another PyTorch implementation of the learned-network forward path over Warp CSR adjacency/CUDA graph. Humanoit therefore has multiple network backend implementations and separate solver policies.

### Functional overlap decisions
- Learned optimizer: original PyTorch, NumPy, C99, MLX/Metal and optional PyTorch CUDA copies implement the same learned optimizer family (9 input features, graph-mean block, 96-wide hidden representation, direction and global scale heads). The source test files specify C99-vs-NumPy parity thresholds and MLX fused-kernel/reference exact-array comparisons for selected shapes. Numanoit should define one numerical contract/reference and one C11 baseline; additional backend code must be tested against the same contract. Architecture similarity does not establish bit-identical floating-point behavior for all shapes/dtypes/orders.
- NeDO-Blender C99 vs NumPy is genuine selected-kernel backend duplication: parity tests cover cloth gradients (<1e-4), tet gradients (<1e-3), network displacement/log-scale (<1e-5), and separate tests cover contact gradients / DAT projections. Tests were read, not executed.
- Collision / broadphase / DAT: NeDO-Blender's hash/C99-Morton-BVH and NeDO-Metal's Warp BVH/MetalPairs/body-query/resident-DAT have overlapping VT/EE and truncation responsibilities, but different candidate search, ordering, memory/buffer growth, refresh and numeric paths. Keep independent backends/contracts until exact pair and projection equivalence is proven.
- Solver orchestration: general NeDO cloth/tet solver, tailored 1/120 workflow, and pattern 1/300 two-layer workflow have different material maps, constraints, state and post-processing. Do not flatten them into one generic solver merely because they share a learned optimizer.
- Lowest visible primitives include scalar vector/determinant/normal derivative functions, per-vertex/per-face/per-tet loops, dihedral bending, closest-point VT/EE queries, Morton/BVH construction/traversal, DAT plane/truncation, CSR neighbor reduction, activations/LayerNorm and tiled SGEMM/AVX2-FMA. OS scheduling uses Win32 Thread Pool, Apple GCD and Linux pthread in the GPL project; do not copy those project-specific wrappers as an assumed Numanoit design.

### Evidence and remaining restrictions
- Source files inspected include Humanoit cloth service, garment.py, garment_portable.py (full line ranges), garment_cuda.py, apple_optimizer.py, setup scripts, NeDO upstream network/solver/DAT/graph, NeDO-Blender network/energies/collision/native C99 bridge/core and selected parity/regression tests, NeDO-Metal MLX network/GarmentOptimizer/Warp solver/forces/DAT/body query and selected tests/NOTICE/LICENSE.
- NeDO-Blender's GPL project implementation is not treated as directly portable into Numanoit absent an explicit license compatibility decision. Prefer an independent C11 implementation from the Apache-2.0 upstream mathematical/source contract where appropriate; retain required notices for any Apache-derived material.
- Source tests only; none executed. No external model weights, sample garments, bodies, motion assets or binaries downloaded. No Numanoit implementation started.
- `SOURCE_FILE_INVENTORY.csv` adds seven content-verified Humanoit paths: `services/cloth-bake.mjs`, `scripts/cloth-bake/garment.py`, `garment_portable.py`, `garment_cuda.py`, `apple_optimizer.py`, `setup.sh`, `setup-windows.ps1`. Inventory now 54/2,938 CONTENT_VERIFIED; 2,884 remain NOT_READ_IN_CENSUS.
- Findings recorded in `TRANSLATE.md` §13.4.1; coverage remains INITIAL SAMPLE and global gate §8 remains CLOSED.


## 2026-12-29 — Language policy and SD-0 startup-dispatcher verification

### Baselines and startup checks
- Read `WORKING_RULES.txt`, `docs/WORK_PROMPT.txt`, `docs/DOCUMENT_MAP.md` and `docs/WORK_STATUS.md` in the required order.
- Re-queried live refs: Numanoit `main` started at `eaadae1d7c60b5b23f7f1e4147e4357b4145be6f`; Humanoit `main` still equals the pinned 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`. The Humanoit recursive tree remains 3,097 entries (159 directories, 2,938 blobs), with tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`.
- Reused the existing Application owner analysis in `source-audit/APP_WORKSPACE_PERSISTENCE.md` §18.1 rather than duplicating its four-entry workflow analysis.
- Fully read Humanoit `src/start.js` at the pinned commit (blob `7a3579257cc9d43bc250c8929949372761031d31`, 5,239 bytes). The file is a shared entry dispatcher: it selects editor/body/lab/face, performs entry-specific locale and project setup, branches between web workspace and local character readiness, then dispatches to the selected module. It is routing/orchestration, not a body or geometry kernel.
- Re-read `package.json` and `vite.config.js`; their inventory entries were already CONTENT_VERIFIED and remain unchanged.

### Changes
- Added a language policy to `WORKING_RULES.txt`: Traditional Chinese remains the default, but English is explicitly allowed/preferred for large source audits and technical decomposition when it improves precision, speed and source fidelity.
- Updated `docs/WORK_PROMPT.txt` to remove the conflicting mandatory Traditional-Chinese-only instruction and make the same language policy actionable.
- Added a bounded-batch SD-0 execution policy to `SOURCE_DECOMPOSITION_PLAN.md`; directory listings, extensions and search excerpts cannot count as full content verification.
- Expanded the per-module evidence record so each required path records the explicit peel-down chain to scalar/array/memory operations or a clearly identified opaque boundary. It also requires state/lifecycle, numerical, CPU/GPU and asynchronous ownership details.
- Updated `SOURCE_FILE_INVENTORY.csv`: `src/start.js` is now CONTENT_VERIFIED with its exact pinned blob SHA and routing-layer role. SD-0 now stands at 55/2,938 verified blobs; 2,883 remain NOT_READ_IN_CENSUS.

### Validation and limits
- Changed documents will be fetched again after writing to verify their content and Git blob SHAs.
- This was a documentation/source-audit round only. No Humanoit tests were executed; no Numanoit build, runtime, C11, HLSL, Win32, D3D or test implementation was created.
- SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED. Source audit is far from complete; no implementation readiness is claimed.


## 2026-12-29 — Epic/Momentum pose kernels, support solvers and test callers

### Pinned sources and files fully read
- Humanoit `main` remains exactly pinned to 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`; the recursive tree SHA remains `9f87847df26956b0fce3f41dcf651f7eb47c0d71`.
- Fully read 31 previously NOT_READ_IN_CENSUS blobs and checked their returned blob SHAs against the inventory: `src/posing/{index,legs,clearance,poses,ik,deform,skin,correctives,shoulders,solver-data,decode-solver}.js`; `src/math/mesh.js`; `src/motion/{footsie-solver,foot-tests,footsie}.js`; `src/app/pose-gizmo.js`; `src/posing/{support-lock,contact-pose}.js`; `src/character/{body-tree,student,skin-balance,centered,direct}.js`; `src/body/{rig,index,shape}.js`; `src/epic/{index,package-reader}.js`; and `tests/{posing/ik,posing/solver,motion/footsie-track}.test.mjs`.
- Also checked the exact Three.js dependency version `0.181.2` and read the corresponding upstream r181 `Vector3`, `Quaternion`, `Matrix4`, and `Euler` implementation at commit `f265b19cceb299184bcc26653ad53452c4349e70`. This is dependency-source analysis, not an additional Humanoit inventory blob.

### Technical findings
- Expanded `BODY_RIG_POSE_DYNAMICS.md` §17.3–17.7 with the Epic `createPoser` workspace/FK/palette/deform sequence, control-frame vs FK-parent distinction, 12-coefficient affine skinning, CSR row semantics, aliasing, corrective numerical behavior and post-solve correction order.
- Recorded Epic shape-dependent skinning as its own 54,412-vertex / 342-bone / 243,038-entry model-data contract. The learned path is low-rank encoder/decoder arithmetic; table loading and trained coefficients remain provenance/rights boundaries.
- Traced three separate leg mechanisms: `prepareLegs` (preset/motion support), `prepareFootLock` (post-skin posed sole-gap correction), and `poseDrag` (interactive authoring IK). Added direct callers for `support-lock`, `contact-pose`, `pose-gizmo`, Footsie and foot-test motion.
- Read `bindDeform` down to its scalar 3×4 CSR vertex loop; read Momentum `createRig` separately down to scalar quaternion FK, sparse parameter accumulation, 750 pose features, 3,000 ReLU values, 127 affine palette rows and fixed 8-influence skinning.
- Recorded `createCorrectives` Float32 pivot/fround behavior, `student.js` rank-factor predictor/Jacobian loops, `skin-balance.js` representable quantization, `math/mesh.js` area-weighted normals and CSR neighbor topology.
- Test source was read for 9 solver tests, 7 Footsie-track tests, and the Epic/Momentum shared IK test suite. Tests were not executed.

### Inventory and validation
- `SOURCE_FILE_INVENTORY.csv`: 31 exact rows promoted to CONTENT_VERIFIED with their pinned blob SHAs and semantic descriptions. Total coverage is now 86/2,938; 2,852 blobs remain NOT_READ_IN_CENSUS. The Humanoit source audit is still partial.
- `SOURCE_DECOMPOSITION_PLAN.md` and `WORK_STATUS.md` refreshed to the same 86/2,938 count. Per-file inventory remains stricter than source sampling: only the 31 complete reads above were promoted; `src/motion/frame.js` was only partially inspected and remains NOT_READ_IN_CENSUS.
- No tests, build, runtime, benchmark, native compiler or renderer were run. No implementation or model assets were added. Global implementation-readiness gate §8 remains CLOSED.


## 2026-12-29 — Motion/Pose retargeting, capture dispatch and secondary dynamics peel-down

### Pinned sources and verified reads
- Re-queried live refs before work: Numanoit main started at `ab0bfbcab31ac0f64a290f9154e733a95a83ac75`; Humanoit main remains exactly `b802c2a8429c640fa871c23e3491e76a5778f9f4`; no Humanoit source-pin drift.
- Read `src/motion/frame.js`, `retarget.js`, `retarget-data.js`, `retarget-pbik.js`, `clip.js`, `external.js`, `foot-place.js`; `src/rig/body-fit.js`; `src/motion/sitting.js`; `src/motion/face-player.js`; `src/posing/poses.js` (re-read, unchanged); `src/dynamics/air-toes.js`, `toe-spring.js`; `src/epic/soft-body.js`, `tissue.js`, `torso.js`; `src/extremities/foot-shape-distance.js`, `relax.js`, `foot-contact.js`, `local-normals.js`, `angles.js`, `controls.js`, `rest-profile.js`, `folds.js`, `captured-toes.js`; and `tests/motion/retarget.test.mjs`, `tests/motion/playback.test.mjs`.
- Promoted 26 previously unread blobs to CONTENT_VERIFIED after full reads and checking the returned blob SHAs against the pinned inventory. `src/posing/poses.js` had already been CONTENT_VERIFIED and was not counted again.
- `animateIdentity` code search indexed direct references in playback, bake, rig export, calf dialog, live/section preview, automation, sitting, app motion, QA scripts and tests. This remains an indexed direct-reference set, not a proof of complete dynamic/indirect callers.

### Lower-layer findings
- `animateIdentity` is a closure-backed integration/session facade. It owns reusable 9-value-per-joint channels, normals scratch, last sampled frame/time, sampler and optional face/toe/tissue state; separates ordinary pose sampling, deferred dynamics sampling and project-pose application. Capture dispatch precedence is seated → Footsie → foot-test.
- Built-in Idle uses a procedural absolute-time sampler (30 Hz body / 60 Hz face). Its internal path compiles target bind data, converts source FK channels, applies four endpoint goals through a separate PBIK pass, then performs analytical planted-knee reconstruction and emits poser channels.
- PBIK is now traced to rigid-body centroid/weight setup, pin/joint/hinge constraint corrections, bounded quaternion updates, subtree/full iteration order, progressive un-stretch and final endpoint reconstruction. `createRetargeter` is also used by `src/rig/body-fit.js::bodyMotionBasis`, not only playback.
- External GLB/FBX import is a distinct path: Three.js loaders + AnimationMixer, name normalization/mapping, bind transforms, height scale, channel extraction and optional analytical two-link `footPlacer`; it does not route through internal PBIK. Loader/parser internals remain a third-party boundary.
- Seated capture independently interpolates 4,655 × 60 finite Float32 values at 30 Hz, maps captured foot channels, blends upper body Idle channels, runs pose/fold, measures/corrects each sole, adjusts the supporting arm, re-solves and applies contact.
- Toe relaxation was traced through rest profile, spring moment, 14-step static bisection, 240 Hz periodic implicit integration, toe skin-weighted vertex transforms, AABB triangle-gap search, floor/neighbor clearance and local normal update. `createFootContact` remains a wrapper around unread `dynamics/pad-contact.js::createContactStep`.
- Soft-body was traced from 27-node/48-tetra cage and Gaussian skin bindings through particle state, seek/reset/snapshot logic to tetrahedral deformation-gradient evaluation, coupled 2×2 XPBD multipliers, alternating passes and global volume correction. `epic/torso.js` is another preview/sculpt consumer.
- Tests inspected: seven retarget tests and five playback tests. They were not executed; the suites use repository QA rig/Epic/head data and are not yet independent portable native oracles. The tissue source comment includes a Macklin & Müller MIG 2021 attribution, whose full bibliography/equation mapping still needs separate verification.

### Documentation and inventory
- Expanded `docs/source-audit/BODY_RIG_POSE_DYNAMICS.md` §17.8 rather than creating a duplicate specialist document. It records frame/session lifetime, two retarget paths, exact PBIK sequence/profile, direct caller index, seated/toe/contact and tissue XPBD paths, plus explicit remaining boundaries.
- Updated `docs/SOURCE_FILE_INVENTORY.csv`: 26 new exact blob rows now CONTENT_VERIFIED. Current count is 112/2,938; 2,826 remain NOT_READ_IN_CENSUS; all 159 directory objects remain TREE_TYPE_VERIFIED.
- Updated `docs/SOURCE_DECOMPOSITION_PLAN.md` and `docs/WORK_STATUS.md`. Body/MHR, Rig/Pose/Motion and Dynamics remain PARTIAL. `SOURCE_DECOMPOSITION_PLAN.md` §8 remains CLOSED.
- Replaced `docs/LAST_WORK_REPORT.md` with this complete handoff.

### Validation and limits
- Re-read edited files and confirm their returned blob SHAs after writes.
- No Humanoit tests were run. No Numanoit test, build, benchmark, compiler, renderer, C11, HLSL or Win32 implementation was created. No Humanoit model/package/motion assets were downloaded.
- Remaining lower-layer work includes `src/extremities/lower-leg.js` and its submodules, `dynamics/pad-contact.js`, folds/pad rig/contact dependencies, complete face/head projection/attachment, Three.js loader internals, and caller/worker/service closure. Global implementation gate remains closed.


## 2026-12-29 — Lower-leg, calf tissue, plantar contact and kneeling source peel-down

### 查核基準與啟動順序

- Numanoit `main` 在本輪開始時 live HEAD：`8c3e2557a999f96f0448d7f2039ef3cd36965d0c`；Humanoit 1.4.0 固定 pin：`b802c2a8429c640fa871c23e3491e76a5778f9f4`，recursive tree SHA：`9f87847df26956b0fce3f41dcf651f7eb47c0d71`。本輪重新檢查 Humanoit live main，與固定 pin 相同，無 source drift。
- 按工作規則依序讀取 `WORKING_RULES.txt`、`WORK_PROMPT.txt`、`DOCUMENT_MAP.md`、`WORK_STATUS.md`，再讀取既有 `SOURCE_DECOMPOSITION_PLAN.md`、`SOURCE_LOWER_LAYER_AUDIT.md`、`SOURCE_FILE_INVENTORY.csv` 和 `BODY_RIG_POSE_DYNAMICS.md`。依 authority routing 擴充既有 §17.8，沒有另建重複 specialist file。
- 全樹 3,097 entries、159 tree objects、2,938 blobs 不變。Inventory 起始為 112/2,938 CONTENT_VERIFIED；本輪依完整內容讀取、精確 path、Humanoit pinned blob SHA 和更新前 pending status 逐項交叉核對。

### 完整讀取範圍

本輪新增 41 個 source blob 全文讀取，精確 blob SHA 和分類說明均記入 `SOURCE_FILE_INVENTORY.csv`：

- Lower-leg / extremities：`src/extremities/lower-leg.js`、`lower-leg-heel.js`、`foot-response.js`、`lower-leg-contours.js`、`lower-leg-motion.js`、`calf-fibres.js`、`knee-surface.js`、`knee-fold.js`、`foot-rig.js`、`pads.js`、`ankle-bridge.js`。
- Dynamics：`src/dynamics/pad-contact.js`、`calf-load.js`、`moving-calf.js`、`calf-solid.js`、`calf-cage.js`、`calf-projection.js`、`calf-corrector.js`、`calf-material.js`、`calf-surface.js`、`tissue-basis.js`、`tissue-mesh.js`、`tissue-activity.js`、`small-system.js`、`calf-volume.js`、`plantar.js`、`calf-mechanics.js`、`calf-study.js`、`support-audit.js`、`calf-contact.js`、`body-momentum.js`、`ankle-mechanics.js`、`series-fibre.js`、`sole-samples.js`、`calf-surface-contact.js`、`kneel-contact.js`、`engine.js`。
- Motion / application / worker：`src/motion/heel-sit.js`、`src/motion/preview-input.js`、`src/app/calf-replay.js`、`src/app/calf-replay-worker.js`。
- 完整讀取五個 synthetic tests：`tests/extremities/lower-leg.test.mjs`、`tests/dynamics/plantar.test.mjs`、`tests/dynamics/ankle-mechanics.test.mjs`、`tests/dynamics/kneel-contact.test.mjs`、`tests/dynamics/calf-load.test.mjs`。它們只被讀取，沒有執行。
- `src/extremities/foot-contact.js` 在先前 inventory 已是 CONTENT_VERIFIED；本輪重讀確認 wrapper 與 direct engine path 關係，不重複計數。大型 `tests/platform/foot-contact.test.mjs` 的 fetch 輸出未完整核讀，因此沒有升級該列。

### Lower-layer 技術結論

- `lower-leg.js` 是組合／binding layer，不是 single solver。已拆出 ankle/knee material frame、24-station radial fit、ellipse-like cross sections、static/active surface modes、triangle-area-weighted first-order volume/flux correction，以及以 `rest.positions` identity 為 WeakMap key 的兩側 binding cache。Sparse snapshots 比對局部 rest positions/joints/rotations 的原地變更；leg fit、fibre rows、volume field、stance/load solver、knee folds 和 inspector state 各有 closure lifetime。
- `shapeCalves` 另產生 muscle core 與 padding cover，保留 underlying joints/skeleton/insertion frame；calf mass 與 calf fat 分屬不同幾何層。長度與 soleus controls 只移動指定 insertion，不是骨架 resizing。
- `lowerLegDrive` 將相對 pitch、knee flexion、support load 及 plantar forefoot-vs-heel pressure imbalance 映射為 normalized visual muscle drivers。Source 明確聲明這些不是 force 或 EMG；不能將控制值反推為經量測校準的肌肉 activation。
- Motion path 的 `calfStep`、`loadedCalf` 有 dt/seek/replay/undo 分支；`calfLoad` 由 foot support samples、rigid-link balance、ankle moment arms 和 muscle units 估計負載；`calfFibres` 將 regional drive/slide/extension 展開為 skin fields。這些是 Humanoit 程式中的估算模型，來源常數與生理校準未驗證。
- 區分兩條不等價 tissue routes：editor path 的 reduced-order `calfSolid`（annular cage → tetra/tangent basis → modal projection → small dense solve → bounded nonlinear corrector → skin surface projection），與 Dynamics Lab 的 full-space `calfVolume`（`tissueMesh` full tetra/edge energy + gradient + L-BFGS/line search）。`calfMechanics`/`calfStudy` 是 optional lab wrapper，不是 editor ordinary runtime solver。
- `calfContact` 是 cage-bound probe/obstacle constraint；`calfSurfaceContact::seatProbe` 是 triangle closest-point/barycentric clearance correction。兩者不是同一 generic collision solver。
- `body-momentum.js` 是 Humanoit 自行實作的 whole-body rigid-link inverse dynamics，不是 Meta Momentum rig。`ankle-mechanics.js` 提供 two-link sagittal balance、ankle muscle units、moment equilibrium 和 pedal step；`series-fibre.js` 是 unilateral muscle/tendon series element。這些 model parameters 未以獨立 empirical data 驗證。
- 足底至少有八個 manual/classic patch groups、十一個 enhanced plantar chambers，以及供 load/COP 使用的 12-zone sole samples。Enhanced plantar closure 持有 gap/centroid/depth/load/release arrays；strain 可以 recovery，但 airborne/unloaded pressure/support 必須清零。
- `foot-rig.js` 是 manual toe/foot authoring closure；`pads.js::createToeContact` 是另一個 geometric helper。`kneel-contact.js::bindKneel` 使用 projected grid 和 lower/upper series compliance，沒有把反力回饋 rigid-body solve；seated angle-limit、Achilles bridge、standing plantar solver 亦各自獨立。
- `engine.js` 全文以連續重疊 line ranges 讀取。可見 leg order：pre-IK removal → analytic two-link pose → joint transforms → CSR skinning → optional softness/hand contact → sole chamber/classic pad response → solved-frame `applyLowerLeg` → `finishKnees` → normals/pressure solve/output/history replacement。Capture/garment-only branches 會 bypass 部分 stages；stage ordering、branch predicates 和 history reset 是 native parity contract。
- `calf-replay.js` / `calf-replay-worker.js` 的 worker path 只建立 cage 並計算 modal projection fit，將 mode buffers transfer 回主執行緒；並非把整個 frame dynamics 放進 worker。

### Caller、test 與未完成邊界

- 目前 indexed references 顯示 `applyLowerLeg` 由 frame/epic/dynamics engine、heel-sit fitting、calf mechanics 和 support audit 使用；`createFootContact` 由 seated/Footsie/capture/manual foot rig 路徑使用，而 Dynamics Engine 直接 `bindSole → createPadContact`。這是 indexed references，不是所有 indirect callback/worker/UI event callers 已完成的證明。
- 五個已完整讀取 test files 使用 synthetic fixtures，含 lower-leg shape/flux/mirror/seek/replay/pre-IK undo、worker fallback、11-chamber plantar pressure/recovery/airborne/arch、ankle moments/COM/series fibre、kneel two-layer contact/tessellation/seat/bridge、calf load signed moment 等 regression assertions。沒有執行 tests，不能稱為 PASS，也不能視為獨立人體力學真值。
- 尚待讀取／閉合：`src/extremities/capture.js`、`src/motion/footsie-solver.js`、`src/extremities/toe-contact.js` 與其他 toe/capture dependencies；完整 `tests/platform/foot-contact.test.mjs`；UI event → dynamic import → worker owner/cancel/error/late-result routes；biomechanics constants provenance、獨立 numerical/visual oracle。
- 此 source batch 不代表全 Humanoit 其他 subsystem 已完成；Body/MHR、Rig/Pose/Motion、Dynamics 仍 PARTIAL。

### 文件更新與驗證狀態

- 擴充 `docs/source-audit/BODY_RIG_POSE_DYNAMICS.md` §§17.8.7–17.8.10；更新 `SOURCE_LOWER_LAYER_AUDIT.md` 路由、`SOURCE_DECOMPOSITION_PLAN.md`、`WORK_STATUS.md`、`SOURCE_FILE_INVENTORY.csv` 和本 log/report。
- Inventory 嚴格升級 46 rows（41 source + 5 tests），從 112 增至 158/2,938 CONTENT_VERIFIED；2,780 blobs 保持 NOT_READ_IN_CENSUS；159/159 directories 仍 TREE_TYPE_VERIFIED。
- `SOURCE_DECOMPOSITION_PLAN.md` §8 gate 保持 CLOSED。沒有新增 C11/HLSL/Win32/D3D/runtime/build/test implementation；沒有執行 Humanoit/Numanoit tests、compiler、build、runtime 或 benchmark；沒有下載 Humanoit/MHR model/package/assets。

## 2026-12-29 — Foot/toe contact, viewport refinement and shared BVH peel-down

### Baselines and source pin
- Numanoit `main` live HEAD at the start of this round: `5d41d5e1ebb99c93054655fb21461284bf3e75ac`. Humanoit live `main` remained pinned to 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`; no source-pin drift.
- Humanoit recursive tree remained 3,097 entries: 159 directories and 2,938 blobs, tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`.
- Followed the established document ownership: extended `BODY_RIG_POSE_DYNAMICS.md` §§17.8.4, 17.8.9–17.8.10 and `HAIR_CLOTHING_AUDIT.md` §16.2. No duplicate specialist file was created.

### Full source and test reads
- Nine previously unread source blobs were read in full and their returned blob SHAs matched the pinned inventory rows: `src/extremities/capture.js`, `foot-shape-controls.js`, `index.js`, `nails.js`, `smoothing.js`, `toe-contact.js`, `toe-refinement.js`; `src/clothing/cloth-contact.js` and `fitted-grip.js`.
- Seven previously unread test blobs were read in full and SHA-checked: `tests/extremities/foot-rig.test.mjs`, `nail-seat.test.mjs`, `smoothing.test.mjs`, `tip-contact.test.mjs`, `toe-contact.test.mjs`, `toe-gather.test.mjs`, and `toe-refinement.test.mjs`.
- Re-read already verified `src/extremities/foot-rig.js`, `folds.js`, `pads.js`, `src/motion/footsie-solver.js`, and the existing source audit to establish dependencies and callers; these rereads were not counted again.
- Read caller excerpts from `src/studio/figure.js` and `src/app/digit-thumbnail.js`; code search was also used for `createFootCapture`, `createToeContact`, `createToeSurfaceContact`, `digitNormals`, `layerTree`, `bodyColliders`, `gripCollider`, `releaseGripCollider`, `closest`, `sweep` and `encloses`. Search results are direct-reference evidence, not proof of an exhaustive dynamic call graph.

### Lower-layer findings
- Three different toe constraints are now explicitly distinguished: `pads.js::createToeContact` applies a bounded pairwise little-toe/ring-toe signed-gap correction along the posed ball axis; `foot-rig.js::separate` projects a whole toe chain's gather/separation offsets under a shared travel budget; `toe-contact.js::createToeSurfaceContact` performs adjacent toe-patch triangle contact using barycentric correction and local volume redistribution. Their inputs, scales, timing and outputs are not interchangeable.
- `capture.js::createFootCapture` is a small per-instance composition closure around poser, digit angles, folds and foot-contact handles. Pinned symbol search found only its test consumer; no production caller was established. It must not be conflated with seated/Footsie capture dispatch.
- `footsie-solver.js::footsieSolver` is a separate motion support solver. It reconstructs captured digit channels, computes support/CoP/ankle and pole targets, shares pelvis motion, runs support solve and fold, evaluates the skinned surface, seats ankle/heel, resolves again and applies pad contact.
- `foot-rig.js` prebinds side-specific toe rays, skin influence samples, walls, edges and sole masks; per-frame deformation combines spring response, toe heading, chain gap projection, web fill, crease relaxation, grounding and multiple contact layers. It is mostly records/typed arrays and scalar loops with Three.js vector/quaternion wrappers for frame operations.
- `toe-contact.js` builds per-digit welded-patch maps, adjacency and triangle records; a shared BVH query finds opposing faces; barycentric gradients and inverse mobility distribute contact across the source vertex and opposing triangle; area/support-weighted bulge redistributes displaced material to mobile one-ring neighbors; reprojection is bounded to four passes. The closure owns topology and scratch, while posed positions are per-call input.
- `nails.js` derives a per-vertex Float32 nail mask from millimetre nail-bed records and last-phalanx frames. `smoothing.js` handles edge-diagonal moment corrections, calibrated displacement sums, flexor spring links and material-normal repair. The relevant caller set includes `folds.js`, `foot-rig.js` and `toe-base.js`.
- `toe-refinement.js` is a viewport-only patch, explicitly separate from simulation/export/pressure buffers. It builds local toe-region colliders, reuses the shared triangle BVH, checks posed nail-plate bounds, and adjusts parent-edge midpoints; the render owner is `studio/figure.js`, with a separate thumbnail use in `app/digit-thumbnail.js`.
- `cloth-contact.js` is a cross-subsystem geometry primitive, not a clothing-private helper. Its BVH uses typed arrays for triangle AABBs/order/children/bounds, longest-axis centroid splits, a six-triangle leaf threshold and median fallback for poor splits/depth >30. It implements AABB branch-and-bound `closest` with triangle Voronoi-region/barycentric tests, z-axis enclosure testing, and segment/triangle `sweep` with sliding support. The `closest` results are mutable fields on the tree object; the fixed 64-entry traversal scratch and non-reentrant result state must be made explicit if ported.
- `layerTree` is used by toe contact/refinement and several clothing surfaces; `bodyColliders` caches posed body colliders; `gripCollider` binds an owner-local, box-restricted skin collider; `releaseGripCollider` is part of the fitted garment lifecycle. `fitted-grip.js::resolveClearance` uses swept clearance, up to three slide corrections and a final closest-point check; `advanceGrip` runs a semi-implicit spring with up to 240 Hz substeps. This remains an interaction/clearance layer, not the cloth drape solver.
- Humanoit's README identifies original code/documentation as MIT-licensed and says third-party components/assets carry separate terms. No model assets or Humanoit binaries were downloaded or copied in this round.

### Inventory and document updates
- `SOURCE_FILE_INVENTORY.csv`: promoted exactly 16 rows after full reads and exact SHA checks, from 158 to 174 / 2,938 CONTENT_VERIFIED; 2,764 blobs remain NOT_READ_IN_CENSUS; all 159 directories remain TREE_TYPE_VERIFIED.
- Extended `BODY_RIG_POSE_DYNAMICS.md` with capture/Footsie/toe kernel separation, toe rig, nails, smoothing and viewport-refinement lifecycle/callers.
- Extended `HAIR_CLOTHING_AUDIT.md` with the scalar BVH build/query/refit details and fitted-grip consumer; corrected inserted paragraph spacing and reread the result.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` and `WORK_STATUS.md` to 174/2,938; Body/Rig/Dynamics remain PARTIAL, Hair/Clothing remain INITIAL SAMPLE, and global gate §8 remains CLOSED.

### Validation, limits and next boundary
- Re-fetched the inventory and specialist documents after writes. No test suite was executed; reading test source is not a test pass. The `tests/clothing/fitted-grip.test.mjs` fetch was not fully visible for complete review, so it remains NOT_READ_IN_CENSUS; `tests/platform/foot-contact.test.mjs` and `tests/extremities/foot-fields.test.mjs` also remain open.
- The `createFootCapture` production consumer remains unproven; the complete `fitted.js` pointer/dispose/release lifecycle, UI and worker routes, all direct/indirect callers, independent numeric/visual oracles, model-data producers and asset rights remain incomplete.
- No Numanoit C11/HLSL/Win32/D3D/runtime/build/test implementation was created. No Humanoit tests, build, compiler, benchmark or runtime were executed.
- Next bounded source batch should close `fitted.js` and its grip event/disposal ownership, fully read the fitted-grip and foot-contact/foot-fields test sources, then continue SD-0 by the planned tree/workflow batches. Implementation remains prohibited until SOURCE_DECOMPOSITION_PLAN.md §8 passes.

## 2026-12-29 — Fitted garment owner, knit cache and dynamics-contact bridge

### Additional full reads
- Read `src/clothing/fitted.js` in four contiguous ranges covering all 649 lines; pinned blob SHA `90d76628e6e83804e98f0432cf2816decc31a7af`.
- Read all 322 lines of `tests/clothing/fitted-grip.test.mjs` in three contiguous ranges; pinned blob SHA `215fa207ce65c6af65f1598d39d271f9597b5ef6`.
- Fully read `src/clothing/fitted-patch.js` (48 lines, SHA `7fb5367575c462649c64e2c453d351564f0c329f`), `src/clothing/knit-surface.js` (158 lines, SHA `05dfdda9a1f9716cab818001a733058a6578d1f9`), and `src/clothing/contact.js` (218 lines, SHA `c82cef2281e45d1b889cb08e8766a22f9855f169`).
- Used pinned code search for `createFitted`, `stopInteraction`, `gripContacts`, `prepareContacts` and `releaseStitches` to establish currently indexed callers. Search results are direct-reference evidence, not an exhaustive dynamic call graph.

### Technical findings
- `createFitted` is the fitted garment runtime owner. It owns shell/mesh/frame/patch, pointer handles/pins/held state, staged knit session/rupture, renderer resources and disposed state. Its public pick/pull/release/pin/slide/tear/repair/reset/dispose methods form the editing lifecycle. Each update can rebuild the shell, remap persistent handles/pins and re-run grip preparation; then it advances pull/grip state, applies per-vertex deformation and resolves clearance. `stopInteraction` cancels the held action, clears handles/pins and releases the grip collider; test switch, reset, dispose and hidden-layer handling route through this stop operation.
- `fitted-patch.js::stitches` maps render faces through `baseVertex` to physical welded IDs and delegates adjacency construction to `math/mesh.js::topology`. Its `connectedPatch` is a FIFO queue-based shortest edge-path relaxation with `Math.fround` distance rounding; it is not priority-queue Dijkstra. Optional eligibility filters damaged/unavailable stitches.
- `knit-surface.js` independently owns damage-test/session state, committed/preview marks, suspension, tear runs and repair proxy geometry. `releaseTools` disposes damage/stitch caches through `releaseDamageChart` and `releaseStitches`; reset, clean session changes and disposal invalidate these tools. The graph's lifetime is shell/damage-session scoped, not a permanent mesh property.
- `fitted-grip.test.mjs` contains 14 source-level regression cases using synthetic shell/triangle fixtures: seam barycentrics, opening and angular falloff, timed hold/hysteresis, update-rate independent thresholds, 240 Hz spring at 60/120/240 Hz presentation, pull-plane gathering, shake/release, inward/lateral constraints, lifted shading, moving material-point follow, swept clearance, local collider cache invalidation, sparse BVH refit and shallow-fold slide. The test source was read only; it was not run.
- `contact.js::prepareContacts` converts a layer's current `gripContacts()` into dynamic patch records with center/side/radius/vector/support and an attached coverage callback. Pinned references show consumers in `app/committed-body.js`, `motion/preview-section.js`, `motion/sitting-section.js`, `clothing/library-prepare.js` and `app/dynamics.js`, which feed `createDynamics().garments(...)`. Fitted grip therefore supplies body/cloth dynamic contact inputs; it is not only a render-side garment drag.
- The fitted garment route now has a traceable chain: pointer/edit owner → grip spring/weights → garment vertex displacement → shared BVH sweep/closest → gripContacts → prepareContacts dynamic patches → dynamics garment stage. The damage/test graph and the stitch adjacency graph remain distinct caches with explicit invalidation.

### Inventory and documentation
- Promoted exactly five new blobs after full reads and exact pinned SHA verification: four sources (`fitted.js`, `fitted-patch.js`, `knit-surface.js`, `contact.js`) plus one test (`fitted-grip.test.mjs`). Coverage advanced from 174 to 179 / 2,938 CONTENT_VERIFIED; 2,759 remain NOT_READ_IN_CENSUS; all 159 directories remain TREE_TYPE_VERIFIED.
- Extended `HAIR_CLOTHING_AUDIT.md` §16.2 with fitted owner lifecycle, queue-based adjacency, knit damage cache invalidation, complete fitted-grip test-source coverage and the dynamic contact bridge.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` and `WORK_STATUS.md` to 179/2,938; clothing remains INITIAL SAMPLE, Dynamics remains PARTIAL, and §8 remains CLOSED.

### Remaining limits and next task
- Search found direct consumers of `prepareContacts`, but full caller and stage-order closure across preview, sitting, committed body, library preparation, worker and all export paths remains incomplete. Large `workspace.js`, `rig/garments.js` and other callers were inspected only by excerpts and were not promoted in the inventory.
- `tests/platform/foot-contact.test.mjs`, `tests/extremities/foot-fields.test.mjs`, and other remaining test sources are still outstanding. This batch executed no test.
- No Numanoit implementation, compiler, build, runtime or benchmark was run. Global implementation-readiness gate remains CLOSED.

## 2026-12-29 — Garment contact scalar kernels, editor ownership and preview worker data boundary

### Baselines
- Numanoit main at round start: `6ca75e24c4ca5182d8d1f6985e13be44f2ee93fa`.
- Humanoit 1.4.0 main remained pinned to `b802c2a8429c640fa871c23e3491e76a5778f9f4`; no source-pin drift.
- Humanoit tree remains 3,097 entries: 159 directory objects and 2,938 blobs, tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`.
- Required startup sequence was re-read from `WORKING_RULES.txt`, `docs/WORK_PROMPT.txt`, `docs/DOCUMENT_MAP.md`, `docs/WORK_STATUS.md` and the latest `docs/LAST_WORK_REPORT.md`.

### Newly full-read and SHA-verified source blobs (26)
- App / workspace / review: `src/app/committed-body.js`, `src/app/dynamics.js`, `src/app/preview-bake.js`, `src/automation/review-outfit.js`, `src/clothing/garment-tests.js`, `src/clothing/layers.js`, `src/clothing/library-prepare.js`, `src/clothing/workspace.js`.
- Pressure / geometry kernels: `src/dynamics/bake.js`, `contact.js`, `loads.js`, `local-loads.js`, `pressure.js`, `probe-volume.js`, `refine.js`, `traction.js`.
- Preview / sitting / cache: `src/motion/preview-decode.js`, `preview-jobs.js`, `preview-outfit.js`, `preview-section.js`, `preview-store.js`, `preview-worker.js`, `section-worker.js`, `sitting-section.js`, `sitting-stream.js`.
- Rig export: `src/rig/garments.js`.
- The source blob SHAs and role descriptions are recorded in `SOURCE_FILE_INVENTORY.csv`; the two additional input/cache files read after the first inventory update were `preview-outfit.js` and `preview-store.js`.
- `src/motion/preview-input.js` was re-read in full as the upstream worker producer, but its inventory row was already CONTENT_VERIFIED and was not counted again.
- `src/dynamics/engine.js` was read in the relevant complete ranges for this path but was already CONTENT_VERIFIED; `src/app/motion.js` was only read in selected ranges and was deliberately not promoted.

### Newly full-read test blobs (5)
- `tests/app/committed-body.test.mjs`
- `tests/clothing/contact.test.mjs`
- `tests/clothing/stocking-session.test.mjs`
- `tests/extremities/foot-fields.test.mjs`
- `tests/platform/foot-contact.test.mjs`

All test files above were read but not executed. No passing test result is claimed.

### Source findings: pressure and local deformation

- `contact.js::prepareContacts` produces process-local patch descriptors rather than a serializable contact object: committed/draft tear patches, local grip displacement patches, side/support/center/radius/vector/attached callbacks, `activeSources`, `contactAt`, `contactTime` and elastic-edge callbacks.
- `createDynamics().garments()` is a clothing-only path: it does not run IK, stance, skinning or leg tissue; it applies pressure/local fields to source skin positions and returns the frame only when a garment-pressure result exists. `step()` runs the same pressure subsystem after body/leg/sole deformation. `reset()` clears motion history and pressure state; `clearGarments()` clears only garment/load recovery state. Baked frames bypass/reset these branches.
- `pressure.js::createPressure` unions band/waist fields with cuff, ring, probe and support-plane fields; builds a contact mask; allocates a local conforming patch when refinement is needed; reconstructs midpoint positions/normals; applies each field to original and parent-generated points; and returns pressure bands/probe plus the modified frame. `traction.js` computes per-vertex pressure-map values by triangle cross-product area weighting in Float64 accumulation.
- `loads.js::createLoadFields` holds per-garment/per-side response arrays, edge bindings and recovery timing. A time reversal resets this history. Band indentation uses the scalar capped exponential response limit * (1 - exp(-12 * load * max(0, softness))), then applies material coordinate, side, contact, elastic edge and stacking rules.
- `local-loads.js::createLocalLoads` owns a separate grip-state Map, footprint WeakMap, anchor reference and rise/drag scratch. Tear patches apply a normal lift using `Math.fround(limit * clamp(intensity))`; grip patches apply vector displacement with a region-dependent gain, 240 Hz damped updates and an 8 mm state cap. Multiple grips share a per-sample travel budget. Released sources persist while recovery settles, then are removed.
- The local-load spring is not the garment-side `fitted-grip.js` spring. The former displaces posed body skin samples; the latter moves garment stitches and uses the shared BVH for clearance.
- `refine.js` provides the geometry substrate: a shared-edge key ensures conforming midpoint reuse; original vertices remain a stable prefix; new vertices are represented by endpoint parent pairs; marked-corner topology selects one/two-level subdivision; midpoint reconstruction uses endpoint tangent planes; finish blends coarse and refined normals; local contact-normal refresh uses body topology where available. This is a domain-specific contact patch kernel, not a generic Three.js mesh subdivision call.
- Keep immutable body topology, per-frame mask, temporary patch parents, per-garment recovery arrays and per-grip spring states as distinct data/lifetime domains.

### Caller, state and worker findings

- Live editor: `app/dynamics.js` obtains a layer through workspace `contactLayer(id)`, then uses `prepareContacts(wardrobe,layerFor,model)`; `contactTime` is motion time in milliseconds or `performance.now()`. Workspace hides/disposes runtime layers and gates access during publication/moving preview.
- Regular preview: `preview-section.bake` creates worker-local dynamics and garment-instance Map. Per sample it builds `prepareContacts`, executes `sim.step`, and only then updates the garment layer; therefore the body pressure solve sees the previous sample's layer state. Ordinary section workers are terminated after their section completes.
- Sitting/take stream: `sitting-stream.js` reuses persistent worker lanes; `section-worker.js` caches a `sittingSection` closure that retains dynamics and garment instances across interval jobs. Full-take publication terminates lanes; its lifetime differs from ordinary preview bake.
- Committed publication/review: `committedBody`, review outfit and library preparation use `layerFor=undefined`; they read committed damageBake/garment descriptors, not viewport draft pins/grips. `committedBody` runs detached `createDynamics().garments()` without mutating authored model arrays.
- `previewJobs` separates job ownership from client connection. An unready cancelled request aborts and terminates its worker; a ready released job may be parked in a bounded idle pool. `previewBake.detach` invalidates request generation and releases the client; sitting stream workers have their own persistent interval lifetime.
- `previewInput` creates explicit body/model/state/item records instead of passing the full editor ctx or live garment runtime. Sitting/Footsie add sliced skin-influence arrays, soles and plantar/foot inputs. Ordinary routines add only relevant toe/pad/leg motion controls.
- `previewOutfit/motionOutfit` remove presentation-only fields while retaining cut, pin/elastic pressure, physical garment regions and committed damageBake needed by the contact solve. Transient viewport grip/pin handles are not part of that worker input.
- `previewBodyKey` combines template/routine/engine/physics/filtered outfit/cuff/body versions with SHA-256 digests of body triangles, posed/rest positions, rotations and joints. Hair tracks are keyed separately. The IndexedDB cache stores body samples and hair tracks separately, validates revisions/layouts/generations, and writes a generation atomically. This is bake identity/cache ownership, not solver history.
- `workspace.js` owns garment instance records and exposes `contactLayer(id)` as a guarded interface. Publication detaches live layers, derives a committed body via `committedBody`, and restores the live records afterwards. It does not store runtime objects inside project undo snapshots.

### Test-source evidence (not execution)
- `tests/clothing/contact.test.mjs` covers band pressure/recovery, side isolation, elastic edges, opening/grip patches, shared travel cap, committed fallback and source immutability.
- `tests/clothing/stocking-session.test.mjs` covers draft/committed damage separation, publish/repair/reset, playback isolation, staged hold cancellation/rupture and invalid session guards.
- `tests/app/committed-body.test.mjs` checks committed pressure does not mutate authored body or wardrobe and is repeatable.
- `tests/platform/foot-contact.test.mjs` covers sole topology/skin identity, worker serialization, preview forward/reverse replay and backward-seek history reset.
- `tests/extremities/foot-fields.test.mjs` covers foot cosmetic/finish controls, nails and kneeling heel clearance; it is not itself the garment local-load kernel test.

### Inventory and document writes
- Inventory advanced from 179 to 210 / 2,938 CONTENT_VERIFIED. Exactly 26 new source blobs and five test blobs were promoted after complete reads and SHA verification; 2,728 remain NOT_READ_IN_CENSUS; all 159 directories remain TREE_TYPE_VERIFIED.
- Extended `BODY_RIG_POSE_DYNAMICS.md` §17.8.9–17.8.10 with pressure/local-load scalar kernels, contact workflows, preview input producer and cache identity; corrected old test-status text.
- Extended `APP_WORKSPACE_PERSISTENCE.md` §18.3 and §18.8 with live clothing workspace record ownership, contactLayer gating, committed detach/restore and cross-boundary tests.
- Extended `HAIR_CLOTHING_AUDIT.md` §16.2 with prepareContacts descriptor semantics, direct consumer modes and Body specialist cross-reference.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` and `WORK_STATUS.md` to 210/2,938. Application/Workspace remains PARTIAL; Body/Rig/Dynamics remains PARTIAL; Hair/Clothing remains INITIAL SAMPLE; global implementation gate remains CLOSED.

### Limits and next step
- `app/motion.js` was only inspected around committedTools, solveContacts, bakeMotion and routine lifecycle; its full command/session/control branches remain unread and unverified.
- Not all callers, indirect/dynamic imports, async races, worker error/cancel/late-result paths or all export routes have been closed. The complete 3,097-entry tree remains far from content verification.
- No tests were executed. No compiler, build, runtime, benchmark or implementation was created.
- Next source task: fully read `app/motion.js` and the remaining motion command/session callers; then inspect any remaining preview/cache and export dependencies before returning to bounded SD-0 directory batches. Global implementation remains prohibited until SOURCE_DECOMPOSITION_PLAN.md §8 passes.


## 2026-12-29 — Motion facade、sequence branches 與 preview buffer lifetime

### Baselines and source pin
- Numanoit live main at task start: `22f5ea7644772bbec5676acbe702d37d454a9cab`; startup instructions were re-read in the required order beginning with `WORKING_RULES.txt`.
- Humanoit live main remains pinned at 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`; pinned tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`, 3,097 entries (159 directories / 2,938 blobs), no source-pin drift.
- Plan §8 was re-read. Its global implementation-readiness gate remains CLOSED.

### Newly full-read source blobs and exact SHAs
- `src/app/motion.js` — `c6310e1d72137597f2e4533a6b28ba8c93e75bc3`, all 860 lines.
- `src/app/sequence-panel.js` — `6a85b192afd3e406a159319ee93993ea0e106d54`.
- `src/app/voice-panel.js` — `2662056426cb7b737e0bd263e422ade75770ed47`.
- `src/motion/preview-cache.js` — `30456b3108d80fda6e5b033985e5090ed546e9c7`.
- `src/motion/routines.js` — `61e6fb563873eb589f9c7b09b725dd974b6ff336`.
- `src/motion/sequences.js` — `38b7023324f47ed6e54f4fed409b1740307eb46a`.
- `src/motion/voice.js` — `a39e68b2f959e6cea27e94b8d58b62e9d7476782`.
- Re-read supporting files for contextual cross-check: `src/motion/clip.js`, `src/motion/external.js`, `src/app/preview-bake.js`, `src/dynamics/bake.js`. Their inventory state was already CONTENT_VERIFIED; they were not counted as new promotions.
- Every promoted file was read in full and exact SHA matched the pinned Humanoit source and the existing inventory row. Seven rows were then promoted to CONTENT_VERIFIED. No test file was executed in this round.

### Source decomposition findings
- `motionPlayback(ctx)` is an application facade, not the motion solver. It aggregates clip registry, UI/playhead, load-generation tokens, RAF, player lifetime, capture AbortController, contact analysis, Assistant review, previewBake controller and temporary still/export suspension. These are distinct state owners and lifetimes.
- Motion source paths are not interchangeable: built-in Idle's absolute-time procedural body/face sampler; 5-second routine composition; external GLB/FBX skeleton loading/name mapping/bind calibration/AnimationMixer adapter; Creator body/face sequence pairing; face CSV parsing/interpolation; worker-baked preview; contact history solve; deterministic body-track bake; optional Companion voice/performance capture; prompted external generation.
- `sequences.js::sequencePair` composes body and face tracks in seconds without stretching one to the other. Its face CSV reader validates strictly increasing timestamps, known unique channels and [0,1] values, stores Float32 channels plus Float64 times and uses binary search followed by linear interpolation.
- `routines.js` composes Idle with a 5-second stance scalar curve, expression cues, pre-sampled eye track and loop seam crossfade. It is not a separate physical solver.
- `external.js::readMotion` is a distinct adapter: GLTFLoader/FBXLoader selection, self-contained URI restriction, skeleton aliases, bind/rest calibration, AnimationMixer absolute-time sampling, retarget into fitted body joint frames and optional foot placement. Third-party loader internals remain an opaque boundary.
- `preview-cache.js::openPreview` is a renderer/resource adapter. It owns stable Three.js geometry/attribute arrays, receives transferable buffers, manages queued samples, streamed/local seeks, buffering, exact review requests and last-valid-frame display behavior; this is not the physics solve.
- `solveContacts` captures contact/cage state before each source tick and records support/load summaries for replay. `bakeMotion` preserves the original source-tick progression even at another output rate and snapshots/restores solver state around fractional samples before packing frame data.
- Voice/performance is a separate optional attachment/service branch: audio is downmixed to mono Float32 at 16 kHz, Companion bake returns a validated UHV1 payload, and voice decode supplies 50 Hz face channels. Export dynamically imports fflate for ZIP; that archive/compression behavior is explicitly not a Numanoit implementation target.
- The facade uses multiple cancellation guards: incrementing task generation for clip loads; aborting capture separately; previewBake/previewJobs worker abort/terminate and generation invalidation; late take disposal; a separate review token/deadline; and finally-based still/export restore. They must not be conflated as one cancellation token.
- Contact analysis is keyed to selected clip, planted flag, settings/tools and model identity; it is separate from the live playback playhead and worker preview result.
- Existing caller paths indexed include editor initialization/project replace/tab switch/URL startup, preview toolbar, sequence and foot-test panels, settings session, project save/session switch, clothing garment-test controls, automation outfit review, export/dialog still snapshots and hair game-clip packaging. Code search is not exhaustive proof of indirect/dynamic call closure.

### Partial caller reads and limits
- `src/app/editor.js` was fetched but only relevant ranges were inspected: motion controller construction; project replace/stop/resume; projectClip startup; tab switching; draw refresh; URL clip/routine startup. The full 1,079-line file remains unread and NOT_READ_IN_CENSUS.
- `projects.js`, `preview-toolbar.js`, `settings/session.js`, `parts.js`, `foot-tests.js`, `automation/controls.js` and other callers were inspected only in selected snippets/search. None was promoted in this round.
- `prompted.js`, `performance-take.js`, `face-capture.js`, Companion voice service, Three.js loader internals, remaining worker late-result/error branches, and all format writer/reader paths still need full source reads and caller closure.
- Tests, build, compiler, runtime, benchmark and executable validation were not run. No assets or binaries were downloaded or copied.

### Inventory and documentation updates
- Inventory moved from 210 to 217 / 2,938 CONTENT_VERIFIED; 2,721 blobs remain NOT_READ_IN_CENSUS; 159/159 directory objects remain TREE_TYPE_VERIFIED.
- Extended `BODY_RIG_POSE_DYNAMICS.md §17.8.11` with the motion facade, branch distinctions, job/session lifetimes, known callers and native de-objectification boundary.
- Added a cross-reference in `APP_WORKSPACE_PERSISTENCE.md §18.3` for editor-owned motion controller lifecycle; solver/preview detail remains in the Body/Rig specialist file.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` counts and the Rig/Pose/Motion coverage description. Workstream remains PARTIAL; no global readiness claim changed.
- Global implementation-readiness gate remains CLOSED. No Numanoit production C11/HLSL/Win32/D3D/runtime/build/test implementation was started.

### Required next source task
- Fully read `src/app/editor.js` (1,079 lines) and close motion controller lifecycle through full project-switch, tab-switch, URL dispatch, draw/refresh and event paths. Then fully read the caller modules already identified: `preview-toolbar.js`, `settings/session.js`, `projects.js`, `parts.js`, `foot-tests.js`, `automation/controls.js`, and relevant export/hair package paths; trace indirect callbacks and async job cleanup.
- Continue into `prompted.js`, `performance-take.js`, `face-capture.js`, external loader dependency semantics, and preview error/cancel/late-result branches. Only full-read SHA-matched blobs may be promoted.
- Continue bounded SD-0 batches; the remaining 2,721 blobs still require semantic role classification and mapping. Do not implement until every §8 requirement passes.


## 2026-12-29 — Motion callers, face/depth services and hair lock/portrait lower layers

### Source baseline and coverage
- Re-read the current project startup instructions and latest handoff; Numanoit task-start main HEAD was `22f5ea7644772bbec5676acbe702d37d454a9cab`.
- Humanoit remains pinned to 1.4.0 `b802c2a8429c640fa871c23e3491e76a5778f9f4`; no pin drift. Pinned tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`, 3,097 entries = 159 directories + 2,938 blobs.
- Starting from the already verified 210-source/test checkpoint, this continuation fully read and SHA-verified 67 additional blobs. The latest inventory read-back after these promotions showed 277/2,938 CONTENT_VERIFIED, 2,661 NOT_READ_IN_CENSUS, and 159/159 TREE_TYPE_VERIFIED directories. The CSV, not hand-counted source names, is the authority.
- Inventory rows were promoted only after full content reads and exact pinned blob SHA checks. Partial reads/search excerpts were not promoted.

### Newly full-read paths (grouped; exact blob SHAs in SOURCE_FILE_INVENTORY.csv)

**Motion facade and full editor caller path**
- `src/app/motion.js`, `src/app/sequence-panel.js`, `src/app/voice-panel.js`, `src/motion/preview-cache.js`, `src/motion/routines.js`, `src/motion/sequences.js`, `src/motion/voice.js`.
- `src/app/editor.js` (all 1,079 lines), `src/app/preview-toolbar.js`, `src/app/settings/session.js`, `src/app/projects.js`, `src/app/parts.js`, `src/app/foot-tests.js`, `src/automation/controls.js`, `src/app/dialogs.js`, `src/app/shell.js`.

**Face, depth, prompted motion, Companion and voice**
- `src/app/prompt-panel.js`, `src/motion/performance-take.js`, `src/motion/face-performance.js`, `src/app/face-capture.js`, `src/app/performance-detector.js`, `src/app/performance-media.js`, `src/app/depth-capture.js`.
- `src/motion/prompted.js`, `src/app/package-install.js`, `src/platform/companion.js`, `src/hair-studio/locks/package.js`, `src/hair-studio/locks/package-worker.js`, `src/app/export.js`, `src/motion/depth-sequence.js`, `src/motion/depth-tracker.js`, `services/motion-prompt.mjs`, `src/hair-studio/locks/game.js`, `src/hair-studio/locks/game-clip.js`.
- `services/speech.mjs`, `scripts/speech/metahuman.py`, `src/platform/web/companion.js`; companion `native.mjs`, `server.mjs` and `main.mjs` had already been full-read and SHA-verified in earlier work.

**Hair numerical kernels and game/portrait conversion**
- `src/hair-studio/locks/motion.js`, `friction.js`, `motion-contact.js`, `src/hair-studio/dynamics.js`, `contact.js`, `scalp-field.js`.
- `src/hair-studio/locks/game-core.js`, `cards.js`, `game-rig.js`, `game-glb.js`, `live.js`, `frames.js`, `portrait-strands.js`, `render-geometry.js`, `cards-atlas.js`, `portrait-pose.js`, `portrait-programs.js`, `view-bins.js`, `support.js`, `game-portrait.js`, `portrait-bake.js`, `portrait-player.js`.

**Test source inspection only**
- `tests/motion/face-performance.test.mjs`, `tests/motion/depth.test.mjs`, `tests/motion/voice.test.mjs`, `tests/platform/motion-prompt.test.mjs`.
- `tests/hair-studio/lock-motion.test.mjs`, `tests/hair-studio/lock-friction.test.mjs`, `tests/hair-studio/portrait-pose.test.mjs`, `tests/hair-studio/portrait-player.test.mjs`.
- These test files were read completely and promoted as CONTENT_VERIFIED test source, but no test was executed.

### New lower-layer findings

1. **Motion facade and state lifetimes:** `motionPlayback(ctx)` is an application coordinator, not the motion kernel. Full editor/caller reads show it is created once for active editor context; project switches park document/origin/history/tab state separately from motion runtime; tab/engine changes conditionally stop or resume routine/clip playback. Preview toolbar and `dialogs.js::ctx.events` route Space/Escape to motion commands. Session preferences, project state, player, preview worker, capture, contact history, Assistant review and still/export each have distinct owners and cancellation boundaries.
2. **Source branch separation:** procedural Idle (body 30 Hz / face 60 Hz); five-second routine composition; GLB/FBX AnimationMixer adapter; Creator paired body/face sequences + CSV interpolation; worker-baked preview cache; contact analysis history; deterministic body bake; face landmark capture; depth sequence tracking; prompted GLB; optional Companion voice. These branches share a UI facade, not an interchangeable solver or common clock.
3. **Face performance:** MediaPipe detector output is an input adapter. Humanoit computes head-local measures normalized by eye span, binds named measurements to model raw channels, applies rest calibration, suppression and temporal filtering, then records Float32 channels (current model path has 263 channels). MediaPipe model/runtime and raw channel mapping provenance are external/data boundaries.
4. **Depth sequence:** little-endian Uint16 depth raster in mm; bilinear sample is rejected for discontinuous neighboring depth (>25 mm in the read path); neutral anchors establish stable/moving regions; a 6-DOF rigid transform is solved via 6×6 Gaussian elimination + robust IRLS; moving expression basis is evaluated via nonnegative coordinate descent. Sensor raster, head-local registration and expression scores are distinct data domains.
5. **Prompt/Companion route:** prompt UI only orchestrates; local service relays to a provider and returns GLB; Companion checks loopback/Host/Origin/bearer grant/allowlisted routes and avoids replaying uncertain POST requests. Prompted GLB then follows the same external skeleton adapter; no generator solver is implied.
6. **Voice:** mono Float32 16 kHz PCM → loopback speech service → separate Python environment / ONNX Runtime loading private Unreal MetaHuman AudioEncoder/AnimationDecoder payloads and face.bin GUI-to-raw mapping → UHV1 packet → 50 Hz face channel reader. PrivateAssets are not in repository and were not downloaded; rights cannot be inferred. This is optional/external, not a reproducible in-repo algorithm.
7. **Hair solver distinction:** dense guide solver is XPBD at 120 Hz, while reduced lock solver is 60 Hz over 24 station spines with parent followers, split/merge, constraints, contact rails/chords, friction/fan and checkpoints. `live.js` adapts arbitrary render updates to the fixed 60 Hz clock; `game-clip.js` outputs 30 fps and runs two lock substeps per frame. They are separate state spaces and cannot be collapsed into a generic hair physics class.
8. **Hair export/player:** game LOD core/cards/reduced skeleton and GLB are offline conversion; portrait UHP1 pose quantization/packet packing is a specialised size codec; player validates binary layouts before allocating GPU textures and keeps shared immutable resources distinct from per-actor draw/time/light state. UHP1/archive/ZIP/size quantization and compression remain excluded from Numanoit.

### Documentation changes
- `BODY_RIG_POSE_DYNAMICS.md §§17.8.11–17.8.12`: full motion facade/caller path; face/depth/prompt/voice service layers, test source evidence and remaining dependencies.
- `HAIR_CLOTHING_AUDIT.md §§16.3–16.4`: two hair solvers, live lock frame/contact/friction, game LOD/card/rig pipeline, portrait UHP1 bake/player and tests.
- `APP_WORKSPACE_PERSISTENCE.md §18.3`: updated Editor-owned motion lifecycle and cross references.
- `SOURCE_DECOMPOSITION_PLAN.md`: updated workstream coverage; Hair is PARTIAL only for the sampled lock/game/portrait branches, Clothing remains INITIAL SAMPLE; global gate remains CLOSED.
- `WORK_STATUS.md`: refreshed counts, partial coverage and next steps in the following update.
- No workstream was promoted to SOURCE-TRACED or ACCEPTED.

### Validation and limits
- Inventory at the latest direct read-back: 277/2,938 CONTENT_VERIFIED; 2,661 blobs still NOT_READ_IN_CENSUS; 159/159 directories TREE_TYPE_VERIFIED.
- Tests above were not run; no compiler, build, runtime, benchmark or executable test was run.
- No Numanoit production code, HLSL, Win32/D3D runtime, build integration or executable tests were implemented.
- No Humanoit model assets, private assets, binaries or archives were downloaded/copied. Third-party GLTF/FBX/MediaPipe/ONNX/meshoptimizer/Three.js/fflate internals and all rights decisions remain open.
- Global `SOURCE_DECOMPOSITION_PLAN.md §8` remains CLOSED. All 2,661 unread blobs and all remaining required workflows/call graphs/schema/oracle decisions still block implementation.

### Next source work package
1. Continue SD-0 bounded batches; always read full files, verify pinned blob SHA, and update only evidence-backed rows.
2. Hair SD-3: next inspect `locks/session.js`, `cache.js`, `worker.js`, then trace authoring/guide/follower/brush/trim/import producer paths through `hair-studio/index.js`, preview and persistence. Close all shader variants, data lifetimes, errors and tests; do not infer parity from read tests.
3. Clothing SD-4: complete pattern→panel/seam→triangulation/weld→fit/drape/contact→backend→writer/reader and all materials/callers.
4. Resume Head/Face, Body/Rig/Dynamics, Renderer, Storage, Services and rights workstreams; trace third-party dependencies to exact source versions, or mark them opaque/optional/excluded with evidence.
5. Do not start production implementation until every global §8 requirement passes.

## 2026-12-29 — Hair lock preparation、session/cache 與 worker lifecycle

### 工作範圍與來源基準

- Numanoit main 起始 HEAD：675b51f4419ec33f8f40f50059de84e82ccfa920；確認本輪之前的 commits 只有研究/交接文件與 inventory 變更，沒有 production implementation。
- 本輪 source audit / prompt / inventory 更新 commit：623c0b575a8475bcc4054f254c053295085b2c10。
- Humanoit 固定 1.4.0 source pin：b802c2a8429c640fa871c23e3491e76a5778f9f4；live main 未漂移，tree 為 3,097 entries（159 directories、2,938 blobs）。
- 任務先讀 WORKING_RULES.txt、WORK_PROMPT.txt、DOCUMENT_MAP.md、WORK_STATUS.md。將 execution-path-first、跨檔 callers 與 JavaScript/Python language-aware de-encapsulation 規則整合進 WORK_PROMPT；沒有新增平行原則文件。

### 新增完整讀取的 16 個 source/test blobs

- Hair runtime / data identity：src/hair-studio/index.js、trim.js、preview.js。
- Lock request / state / cache / builder：src/hair-studio/locks/session.js、prepare.js、worker.js、cache.js、build.js、runtime.js。
- Rendering / contact / export：src/hair-studio/locks/render.js、field.js、runtime-worker.js、src/hair-studio/bake.js、services/preview-version.mjs。
- Test sources：tests/hair-studio/lock-session.test.mjs、tests/hair-studio/lock-prepare.test.mjs。
- 每個檔案均讀取完整內容並核對 pinned blob SHA 後才更新 inventory。既有已驗證的 live.js、view-bins.js、locks/package.js 等作為 caller/contract cross-check，不重複計入本輪新增數。
- panel.js、studio/figure.js 僅讀取有關 caller 片段，未列為 full-read，也未提升 inventory classification。

### 主要 source findings

1. lockInput 建立的是最終 fitted/trimmed fiber data；trim.js::fiberKey 依 imported links、preset identity 或 cascade child/guide mapping 還原穩定 source ID。render order、source fiber ID 與 lock cluster ID 必須分開。
2. locks/prepare.js 先複製 typed-array snapshots，再依 schema revision、lockVersion、cut、field names/types/lengths/exact view bytes 計算 SHA-256；同 key requests 共用 worker，各 consumer 獨立 cancel/result ownership，最後一位 consumer 才 terminate worker。
3. locks/worker.js 先載入並驗證 cache；miss/invalid 才呼叫純 builder buildLocks。locks/cache.js 使用獨立 IndexedDB geometry/usage stores，12-entry/128 MiB LRU；quota/write failure 不會使已生成 bake 失效。
4. buildLocks 是 typed-array assembly pipeline（cluster → frames → optics → cards → exposure → bindings），並非需要複製 class hierarchy 的 domain model。
5. locks/session.js 是 closure-owned viewport state machine，具有 bind/cancel/rebuild/observer/dispose 與 replacement commit/rollback；舊 view 在新 worker/build/render/ready 全部成功前仍保持有效。
6. lockVersion 僅由 build.js 的 esbuild import dependency graph 加 package-lock 計算，不代表整個 Hair Studio 或 export/render worker 都受同一 cache version 保護。preview-version.mjs 另行 hash clothing Python source，該路徑不屬於 Hair lockVersion。
7. locks/worker.js、locks/package.js 的 package-worker.js 與 locks/runtime.js/runtime-worker.js 是不同 worker pipelines；game package 與 live ZIP writer不可誤認為 lock generation worker。render.js 是 Three.js resource adapter，不是 lock-array source model。
8. preview.js 有 rig 時走 60 Hz reduced-lock solver，沒有 rig 時走 120 Hz dense solver；兩者雖共享 pose input，仍是不同 state space / integration branches。
9. lock-session.test.mjs 與 lock-prepare.test.mjs 完整讀取，但 prepare/render/Worker/IndexedDB boundary 以 mocks 驗證；兩個 test files 均未執行。

### 文件與 inventory

- WORK_PROMPT.txt：把 workflow-first 跨檔追讀與 JS/Python language-specific 下鑽合併進既有執行原則。
- HAIR_CLOTHING_AUDIT.md §16.4.7：記錄 lock input、digest、worker/cache/session lifecycle、export worker 分流、tests 與剩餘缺口。
- SOURCE_DECOMPOSITION_PLAN.md：Hair coverage 仍 PARTIAL；更新 293/2,938 verified 與 2,645 unread。
- SOURCE_FILE_INVENTORY.csv：新增 16 rows CONTENT_VERIFIED；SHA 逐檔與 pinned Humanoit source 核對。
- WORK_STATUS.md、LAST_WORK_REPORT.md：同步目前狀態、缺口及後續順序。

### 驗證與限制

- 提交後 read-back 已確認 inventory 為 293/2,938 CONTENT_VERIFIED、2,645 NOT_READ_IN_CENSUS；159/159 directories TREE_TYPE_VERIFIED，16 筆新增 row 的 status 與 pinned blob SHA 均核對通過。
- 未執行任何 Humanoit tests/build/runtime/benchmark；沒有 production test pass。
- 未變更 Numanoit C/HLSL/Win32/D3D/runtime/build source；未下載或複製 Humanoit assets/private assets。
- Hair 全 workflow 仍未 source-traced；guide/follower producer、brush/lock picker/import、full editor/panel lifecycle、remaining workers/shaders/readers/format migrations、third-party internals/rights 和 independent numerical oracles 仍阻擋 implementation。
- SOURCE_DECOMPOSITION_PLAN.md §8 global implementation-readiness gate 仍 CLOSED。



## 2026-12-29 — Hair authoring / picking / import / AnyHair native source peel-down

### Baselines
- Numanoit live main at task start: `46a01d540caa839dd518c964d90253a2887bb90a`; Humanoit 1.4.0 remains pinned at `b802c2a8429c640fa871c23e3491e76a5778f9f4`.
- Humanoit recursive tree remains 3,097 entries / 159 directories / 2,938 blobs; tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`.
- AnyHair source pin from Humanoit NOTICE: `baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f`.

### Newly full-read Humanoit blobs (27; exact SHAs in SOURCE_FILE_INVENTORY.csv)
- Runtime source (20): `src/studio/figure.js`, Hair `panel.js`, `author.js`, `brush.js`, `flow.js`, `flow-map.js`, `lock-picker.js`, `create.js`, `curves.js`, `import.js`, `line-field.js`, `locks/cluster.js`, `scissors.js`, portrait `surface.js` / `scalp.js`, `surface-flow.js`, `mesh-solve.js`, `safe-hair.js`, `service.js`, and `public/hair-solver/solver-worker.js`.
- Script: `scripts/fit/author-hair.mjs`.
- Tests read but not run: `author.test.mjs`, `create.test.mjs`, `cut-brush.test.mjs`, `lock-picker.test.mjs`.
- Full legal/notice reads: `public/hair-solver/LICENSE`, `NOTICE.txt`.
- `public/licenses/Native-Web.txt` is 1,920 lines and the returned body was truncated; it remains NOT_READ_IN_CENSUS and is not part of the 27 promotions.

### Source findings
1. Full figure/panel reads confirm composition root and closure-owned UI/state orchestration; panel includes WeakMap/context lookup, callbacks, AbortController and dynamic imports. Decomposition must separate UI adapter, document/job state, numeric arrays and resource lifetimes.
2. Full author/curves reads establish recipe→guide/follower typed-array path, 24-station geometry and guide/follower spatial linking. Line-field direction is estimated from a symmetric tangent tensor and smoothed; lock clustering combines descriptors, hard seams and motion response probes.
3. Brush/scissors/picker split into pointer/camera/depth adapters, tile/spatial candidate search and exact geometric tests/edit commands.
4. Three creation routes differ: guide/follower authoring; local surface-flow on scalp UV/chart; AnyHair mesh-to-groom Worker. SAFE-Hair is a separate service output adapter/registration path.
5. Humanoit NOTICE identifies AnyHair v1.3.0 upstream revision and worker/loader modifications. Followed that pin to C API, WASM adapter, internal records and selected native C++ ranges. Pipeline mapped to source mesh analysis → flow/features → geodesic → directed-flow correction → tracing → structural locks → clump synthesis → rooting/refinement → pack/free.
6. Upstream ID domains (vertex/face/half-edge/component/feature/curve/lock/structural lock/scalp face) share 32-bit representation but must not be conflated. C API borrowed input and owned output lifetimes also differ.
7. AnyHair C++ review used selected ranges/declarations, not complete end-to-end reviews. Tests/oracles have not run.

### Inventory and documentation
- Promoted 27 exact-SHA-verified blobs; count changed from 293 to 320 / 2,938; 2,618 remain unread; 159/159 directories verified.
- 20 newly classified RUNTIME_SOURCE, one SCRIPT_OR_TOOL, four TEST_SOURCE_OR_FIXTURE, and two DOCUMENTATION_OR_LEGAL. Public worker and LICENSE roles were corrected from path-derived labels.
- Extended HAIR_CLOTHING_AUDIT.md §16.5; refreshed SOURCE_DECOMPOSITION_PLAN.md and WORK_STATUS.md; updated SOURCE_LOWER_LAYER_AUDIT.md route; replaced LAST_WORK_REPORT.md.
- No Numanoit implementation source added.

### Validation / limits
- Every one of the 27 promoted paths was compared with its inventory blob SHA before changing review status.
- Four test files were read but not executed. No build/runtime/compiler/benchmark/parity/oracle was run.
- AnyHair third-party legal, toolchain, dependency and rights review remains pending. Native-Web.txt is not complete.
- Global implementation gate §8 remains CLOSED; no production C11/HLSL/Win32/D3D/runtime/build/test work began.


## 2026-12-29 — Main Hair strands renderer、adaptive preview 與 GPU span path

### Source baselines
- Numanoit main task-start HEAD：360e07ef9e64cc63b1a24ab80558960c381ff20e。
- Humanoit：1.4.0 pinned commit b802c2a8429c640fa871c23e3491e76a5778f9f4；重新查詢 live main，未發現 source-pin drift。
- AnyHair upstream 仍固定於 Humanoit NOTICE 指定的 baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f。本輪沒有把 AnyHair card/WebGPU/D3D renderer 之類未證明為 Humanoit consumer 的部分擴張成移植範圍。

### 新增完整 read + SHA verification
- Runtime source 18 個：src/hair-studio/render.js、strand-spans.js、strand-preview.js、strand-preview-worker.js、strand-lookahead.js、strand-order-worker.js、strand-budget.js、strand-preview-order.js、strand-reduction.js、strand-visibility.js、strand-detail.js、strand-light.js、locks/optics.js、root-pigment.js、guide-width.js、headwear.js、src/studio/rig-light.js、src/hair-studio/mannequin.js。
- Test source 7 個：tests/hair-studio/strand-detail.test.mjs、strand-preview.test.mjs、strand-preview-worker.test.mjs、strand-lookahead.test.mjs、strand-playback.test.mjs、strand-suspension.test.mjs、guide-width.test.mjs。
- 所有 25 個檔案均完整讀取並與固定 Humanoit commit 的 blob SHA 逐一核對；SHA 與內容角色寫入 SOURCE_FILE_INVENTORY.csv。7 個 test source 只讀未執行。

### Source findings
1. hair-studio/index.js::hairStudio() 是目前確認的 strands() production factory caller；figure/panel 是 composition/UI lifecycle。strands() 封裝了 renderer coordinator、GPU resource owner、per-frame depth ordering、preview Worker、playback lookahead、portrait borrowing 和 suspend/resume，不是 Hair domain object。
2. Draw representations 至少分 ordinary ribbons、shared ribbons、fine strands 三條。fine path 使用 cubic Hermite span subdivision；N=24 stations、phase unit 12、1–12 spans per knot interval、average target 3、8192 depth bins × inner/outer layer。
3. Adaptive viewport preview 是獨立算法：private snapshot → Hermite projection → opaque-body occlusion / 26-direction angular visibility → visibility-weighted reduction → grouped transition。它不改 authoritative fitted fibers。Playback lookahead Worker 只預算下一個 depth order，兩個 Worker 的 state/ticket/generation/buffer ownership 不能合併。
4. fine strand maps include rest XYZ + arc length, per-fiber identity/shade/dye, optional trim/width, per-guide root length/width, 3D extinction/light volume and per-view order. GPU shader reconstructs Hermite curve and applies motion/contact/root pigment/lighting.
5. locks/optics.js::densityGrid() 是 strands fine renderer 使用的 shared voxel splat primitive；同檔 bakeOptics() 是 lock renderer 專用，不可誤認為 strands consumer。root-pigment packDye 和 guide-width packLockWidth 亦屬其他 transient lock/portrait path。
6. Numanoit no-packed-storage policy 禁止照搬 transient uint descriptor/float ID packing、quantization-for-size 或 compression。未來若 gate 允許，native CPU data應明確分欄；GPU-specific upload representation 另行定義。
7. headwear、rig-light、mannequin 分別為 garment/scene/thumbnail adapters；thumbnail 會暫借 active view/resource，必須保留 try/finally restore semantics。

### Regression test scope（read only）
- Span coverage/tip boundaries、budget/reduction/transition、fractional trim and contact-aware order。
- Preview worker settings update vs fresh worker、cache equivalence、stale generation rejection。
- Playback lookahead vs direct sorting、ticket/plan invalidation、transfer ownership。
- Dense/compact contact mapping、suspend/resume resource lifecycle、thumbnail failure cleanup、root/guide-width mapping。
- 以上是 source assertions，不是本輪 test pass，也不能直接替代 independent mathematical oracles。

### Documentation and inventory
- Extended HAIR_CLOTHING_AUDIT.md §16.5.6 with source table, callers, renderer representation, Hermite subdivision, adaptive preview, GPU texture/GLSL, optical density, state ownership, test boundary and remaining closure.
- Updated SOURCE_LOWER_LAYER_AUDIT.md §16 route.
- Updated SOURCE_DECOMPOSITION_PLAN.md: Hair remains PARTIAL; inventory 345/2,938 CONTENT_VERIFIED and 2,593 NOT_READ_IN_CENSUS; runtime role counts 38 and SOURCE_CANDIDATE 1,404. The 159 directory entries remain TREE_TYPE_VERIFIED.
- Updated SOURCE_FILE_INVENTORY.csv: 18 source rows promoted to RUNTIME_SOURCE/CONTENT_VERIFIED; seven tests remain TEST_SOURCE_OR_FIXTURE and are CONTENT_VERIFIED.
- Global implementation readiness gate §8 remains CLOSED. No Numanoit implementation source, C11/HLSL/Win32/D3D runtime, build integration or executable tests were created.

### Remaining next work
1. Continue Hair call closure from strands() into panel/editor commands, all stage/portrait/game/export/package readers and dynamic/indirect consumers.
2. Complete renderer/GLSL/material/pass/texture/upload/shadow consumer map, then establish D3D11-specific resource/layout/synchronization contracts against exact dependency source.
3. Close HAI/GLB/project/library/portrait/runtime format writers/readers/migrations without introducing archive codec or packed persistent fields.
4. Read remaining AnyHair v1.3.0 native translation units/helpers in full, including SIMD/scalar branches, threading, error/allocation/free paths and relevant tests; current native audit remains selected ranges only.
5. Create independent cubic/Hermite/voxel/counting-sort/visibility fixtures and close failure/degenerate cases.
6. Continue SD-0 bounded inventory batches; 2,593 Humanoit blobs are still not content verified.


## 2026-12-29 follow-up — AnyHair consumer / ABI / build boundary

### Pinned upstreams and complete Humanoit reads
- Humanoit 1.4.0: b802c2a8429c640fa871c23e3491e76a5778f9f4.
- AnyHair v1.3.0 source: baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f (Humanoit NOTICE pin).
- Fully read and matched pinned blob SHA: src/hair-studio/import.js, mesh-solve.js, flow.js, curves.js, types.ts, alembicExport.ts, public/hair-solver/solver-worker.js, public/hair-solver/NOTICE.txt, public/licenses/Native-Web.txt (1,920 lines), services/web-assets.txt, src/platform/web/worker.js, tests/hair-studio/mesh-solve.test.mjs.
- The three rows newly promoted in SOURCE_FILE_INVENTORY.csv are Native-Web.txt, web-assets.txt and mesh-solve.test.mjs. web-assets.txt is classified as BUILD_DEPLOYMENT_OR_MANIFEST from its actual content. The browser test was read, not executed.

### Humanoit real mesh conversion path
- readWig(): OBJ/GLB parsing, evaluate current skinned vertex positions, flatten mesh, optional texture UV/flow-map extraction and source geometry disposal.
- import.solve(): checks local surfaceFibers() fast path; otherwise transforms Humanoit coordinates to solver coordinates, builds input buffers and config (20,000 render strands, 24 points/curve, flow precision 2, seed 317, root .108 mm, tip .028 mm, head clearance 1.5 mm).
- meshSolve(): one dedicated cancellable Worker per job; AbortSignal/pagehide/180-second timeout/message errors terminate the worker; transferable input arrays change ownership.
- solver-worker.js: wasm64/wasm32 selection/fallback, isolated/threaded vs non-isolated/single-thread mode, native heap allocations and copies, _mtg_wasm_solve, _mtg_wasm_pack_gpu, accessor copies, mtg_wasm_destroy before posting independent typed arrays.
- importer normalizes the result through followMesh() or compressSolve() into Humanoit guide/follower arrays.

### Important GPU payload consumer finding
- Worker returns raw guide/render/scalp arrays and GpuPrepacked payload.
- sampleFibers() reads renderCount/renderOffsets/renderPositions/renderLockId. followMesh() groups those render paths; compressSolve() uses render paths plus guide positions/offsets and lock IDs.
- Both functions construct new result objects and do not propagate groom.gpu; scalp mesh fields are also not propagated along this import solve result path.
- The checked pinned source tree search found no downstream GpuPrepacked/groom.gpu consumer. Thus AnyHair's mtg_wasm_pack_gpu output is currently generated and transferred but discarded by the verified Humanoit mesh-import normalization path. Classify GPU packing/XPBD/strip indices as REVIEW / possible EXCLUDE from the required solver core; do not make an absolute all-repository claim until all runtime consumers are closed.
- This is a high-value anti-porting result: upstream worker build behavior does not by itself establish that all its generated outputs are needed by Humanoit.

### Native ABI and stage graph (selected-range, not full TU semantic audit)
- mesh_to_groom_c_api.h defines versioned/size-tagged MTG ABI. Caller input pointers are borrowed for call duration; output arrays/diagnostics are owned by opaque output owner and remain valid until mtg_free_groom; individual buffers must not be freed/copied as independent owners; originating DLL must remain loaded while its API objects are used.
- c_api.cpp full file fetched and 1,864-line function map created. Selected ranges reviewed for alignment/header/buffer helpers, mesh/texture/scalp/prior/config validation, native threading backends and solve orchestration.
- solve_draft pipeline: validate_options/mesh/prior/budget → analyze_source/canonical frame/face classification → build_flow_and_features → solve_geodesic → rectify_directed_flow → trace_geodesic_paths → build_structural_locks → synthesize_clumps → ahoge/bang/crown postpasses → root_groom → shaft ceiling → refine_rooted_curves → bake_and_pack → stats/output owner.
- wasm_api.cpp full file fetched and 1,733-line function map created; only selected ranges reviewed. It wraps native output in session, converts source textures, provides head defaults, prepares XPBD physics guides and braid centerlines, fits point/byte budgets, decimates/thins strands and emits transient GPU records.
- Native threading adapter differs by platform: Windows Threadpool API, Emscripten pthread range pool, and std::jthread non-Windows native path. This scheduler/bootstrap logic must not be placed in the portable algorithm core.

### Build boundary
- build_wasm.py and native/CMakeLists.txt fully read. WASM C++20/Emscripten build compiles 22 translation units, including solver, cards, c_api and wasm_api; cards compile inclusion is not proof of a Humanoit card API caller.
- Current Humanoit mesh-solve worker directly calls mtg_wasm_solve and mtg_wasm_pack_gpu plus accessors. This review found no direct cards export call in that path; cards remain NO DIRECT CALLER FOUND / NOT YET EXCLUDED pending whole-tree closure.
- Desktop native CMake is a separate MSVC/Win32 DLL build including gpu_surface_accel_d3d11.cpp and optional TBB; do not confuse it with the browser WASM execution path.
- Native-Web.txt documents AnyHair and WebAssembly dependencies/notices, including MediaPipe/Eigen/Abseil/TensorFlow Lite/ruy/FlatBuffers/TCMalloc/OpenCV/gemmlowp/Protocol Buffers/XNNPACK/pthreadpool/Emscripten/musl/LLVM. It explicitly states compiler version and exact linked-library inventory remain unconfirmed.

### Inventory / status changes
- SOURCE_FILE_INVENTORY.csv is now 348/2,938 CONTENT_VERIFIED and 2,590 NOT_READ_IN_CENSUS; 159 directories remain TREE_TYPE_VERIFIED.
- Role count changed from DOCUMENTATION_OR_LEGAL 99 to 98 and BUILD_DEPLOYMENT_OR_MANIFEST 23 to 24 after semantically reclassifying web-assets.txt; all other role counts unchanged, grand total 3,097.
- HAIR_CLOTHING_AUDIT.md §16.5.7 records the actual caller, ABI ownership, stage graph, GPU payload consumer finding, build differences, rights/toolchain caveat and remaining work.
- SOURCE_LOWER_LAYER_AUDIT.md §16 route, SOURCE_DECOMPOSITION_PLAN.md Hair row/census, WORK_STATUS.md and LAST_WORK_REPORT.md updated.
- Hair remains PARTIAL; global SOURCE_DECOMPOSITION_PLAN.md §8 gate remains CLOSED. No tests/build/runtime/benchmark or production implementation run/created.

### Required next work
1. Complete AnyHair solver translation units and lower-level helpers in order: spatial/manifold/source analysis; flow/features; geodesic/clumps; strand root fitting/rooting; precision edit/refiner/postpass; facial/structural evidence; all data structures, allocation and parallel range schedulers.
2. Trace every native API export and Humanoit consumer, including card paths, and decide required vs unused outputs/branches.
3. Build hand-checkable numerical fixtures for geodesic, flow direction, path tracing, clump/lock synthesis, root fitting, curve refinement and bake/pack.
4. Close persistent HAI/GLB/project/Alembic consumers and renderer/material/shader paths.
5. Keep native source audit explicitly PARTIAL until each relevant translation unit and its dependencies/tests are read fully and independently verified.


## 2026-12-29 further source peel-down — AnyHair geometry / topology / flow / geodesic

### Pinned source evidence
- AnyHair v1.3.0: baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f.
- Full pinned blobs retrieved: groom_internal.hpp (995 lines), spatial_and_manifold.cpp (3,691), flow_and_features.cpp (1,770), geodesic_and_clumps.cpp (3,786), structural_evidence.cpp/.hpp, explicit_root_support.hpp, strand_root_fitting.cpp (3,892), precision_postpass.cpp (2,996).
- Full file retrieval and function indexing are not full semantic audit. The large translation units above were semantically inspected only in selected ranges. structural_evidence.cpp/.hpp and explicit_root_support.hpp were fully read; root predicate implementations and their callers were selected-range reads.

### Data/ownership layer
- MeshView is a borrowed span view; CanonicalMesh owns canonical vertices/triangles; CanonicalFrame owns coordinate/unit conversion semantics.
- FaceInfo, ManifoldTopology, SurfaceRef/Hit, TriangleBvh and SurfaceCloud are distinct per-face/topology/query/index structures.
- SourceAnalysis, FlowAndFeatures, GeodesicField and GroomDraft are stage aggregates. Preserve index domains, owner and invalidation boundaries; do not port aggregate struct names as opaque classes.
- Scene units, canonical millimetres and world transforms must remain explicit.

### Geometry/topology/query primitives
- rough_frame uses bounded deterministic mesh sampling and robust quantiles to establish canonical frame/scale.
- canonical_mesh creates solver-space owning arrays; measure_faces computes area/normal and degenerate classification.
- resolve_front probes candidate cardinal directions and can reject ambiguous input; corrected orientation requires spatial data rebuild. fit_head estimates head ellipsoid; classify_aperture combines frontal geometry and color evidence to mark face/cavity regions.
- ManifoldTopology exact-welds coincident canonical vertices. It forms a twin only from exactly two non-degenerate, oppositely directed incidences whose two faces are exterior. Boundary, non-manifold, same-wound and cavity edges remain cuts.
- BVH builder uses binned SAH (12 bins), leaf target 6 and depth cap 56 with deterministic median fallback; binary tree is collapsed to BVH4. SSE2/NEON/scalar query paths coexist. Triangle ray and closest-point/Voronoi queries are filtered by component/feature/normal; SurfaceCloud uses a separate median KD tree.
- These query contracts include root projection, path continuity, cavity/garment/head support and source classification, not generic collision alone.

### Flow/features
- make_tensor area-averages bounded texture resampling, builds UV-space structure tensor from derivatives, normalizes by an energy percentile and applies separable Gaussian smoothing.
- initialize_flow fuses curvature, painted texture direction, geometry fallback and optional prior; cut edges are established before three hinge-transport smoothing passes.
- Macro feature stage builds connected pieces, updo/raised structures, crests and feature IDs; branch evidence uses deterministic union/island aggregation and geometric winding/lobe cues.
- Separate texture decode/UV/material mapping, derivative/tensor kernel, curvature, prior fusion, hinge transport, cut policy and component/feature aggregation.

### Geodesic/path/root
- solve_geodesic is a face-graph Dijkstra, not vertex-graph shortest path. It uses twin/neighbor edges plus validated flow links; costs depend on geometric distance, flow coherence and alignment, with additional fringe penalties. Disconnected cut patches receive a new root only after proximal selection and scalp/support validation.
- trace_arm crosses triangle hinges by barycentric derivatives and exact edge fractions; it enforces parting/cavity, support continuity, previous-stroke return and tip-return rules.
- scalp_route reconstructs a support-checked core path along predecessor faces, subdividing unsafe chords and testing shallow/hinge/bypass stations before accepting a scalp pin.
- cranial_follicle and supported_lower_launch are distinct root eligibility predicates used in strand fitting/postpass; they are not reducible to nearest-surface collision distance.

### Cards/API boundary
- structural_evidence.cpp contains structural helpers used by Cards generators; Cards v2 has separate C/WASM exports gated by MTG_BUILD_CARDS_V2.
- Humanoit mesh import worker only directly calls mesh-to-groom solve and GPU pack exports; this is not enough to globally exclude Cards from the pinned AnyHair bundle. Keep Cards as separate API/workstream and confirm all whole-tree consumers before excluding.
- Source tests are split into synthetic front/BVH4 integration, scalp asset integration, ABI/AST contracts, card output geometry, CLI/filesystem integration and facial-specific integration. They are different evidence classes; none was executed.

### Test/oracle gap
The source-derived independent fixture backlog now includes: exhaustive triangle scan vs BVH; BVH4/SIMD/scalar parity; half-edge twin truth tables; analytical structure-tensor gradients; hinge transport invariants; exact planar-mesh Dijkstra; barycentric edge fraction; scalp-approach/cavity segment; root support threshold boundaries. These are fixture specifications to design after source semantics are complete, not runnable tests now.

### Documentation / state
- Added HAIR_CLOTHING_AUDIT.md §16.5.8.
- Updated SOURCE_LOWER_LAYER_AUDIT.md §16 route and Hair status.
- Updated SOURCE_DECOMPOSITION_PLAN.md Hair row; inventory counts remain 348/2,938 CONTENT_VERIFIED and 2,590 NOT_READ_IN_CENSUS because this batch reads AnyHair upstream files, not additional Humanoit blobs.
- Updated WORK_STATUS.md Hair coverage and exact next-read constraints.
- Tests/build/runtime/benchmark were not run; no Numanoit production source was created. Hair remains PARTIAL; global §8 gate remains CLOSED.

### Next source order
1. Complete semantic reading of the already fetched spatial_and_manifold.cpp and groom_internal.hpp, then flow_and_features.cpp and geodesic_and_clumps.cpp.
2. Fully trace strand_root_fitting.cpp and precision_postpass.cpp, then strand_rooting.cpp, precision_edits.cpp, precision_curve_refiner.cpp, facial_hair.cpp and headers.
3. Close all C/WASM exports and consumers including Cards/facial APIs; distinguish AnyHair feature scope from Humanoit mesh import.
4. Derive independent numeric fixtures only once each kernel's input/output invariants and degeneracy cases are explicit.


## 2026-12-29 further source peel-down — AnyHair clump / root / rooted refinement pipeline

### Pinned source and semantic coverage
- AnyHair v1.3.0 pin: baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f.
- Full pinned blobs + symbol index: geodesic_and_clumps.cpp (3,786 lines; f359f646a45a8f89879f864d94cb022ffb884c2e), strand_rooting.cpp (2,536; 9fac5f3406263651cda5ee114c4649e2ee9fd3b5), strand_root_fitting.cpp (3,892; 22a5332d167c60d784b9e7c940748238a1009a37), precision_postpass.cpp (2,996; 0f6b05f07cce4d7465036daa2fe679e4215b9850).
- These files were fully retrieved and function-indexed, but only selected ranges received semantic review. Do not mark full semantic audit.

### Stage order and data transformation
- c_api.cpp::solve_draft/refine_draft confirms ordinary path: analyze_structure → prepare_structure_field → trace_geodesic_paths → build_structural_locks → synthesize_clumps → open_ahoge_tips/snap_bang_rim/bridge_crown_gaps → root_groom → shaft_ceiling → refine_rooted_curves → finish.
- When source.strips is non-empty, solve_draft takes a dedicated root_hair_strips path then only clear_and_compact; it bypasses ordinary trace/structural lock/clump/root_groom stages.
- build_structural_locks groups lane routes by source component/raised region/direction/adjacency under part/aperture/scalp support constraints.
- synthesize_clumps translates supported lane sections into macro guide candidates and render fiber candidates with point spans, profile and budgets; it does not instantiate one opaque Clump object.
- group_motion_locks runs later after emit_rooted_groom. Its IDs group playback/DCC motion and are not structural locks, clump groups, guide indices or render fiber IDs.

### Root construction and ownership
- root_groom is master-first rather than direct scalp projection of every render fiber.
- fit_root_masters builds rooted master paths using profile/stream repair/root route/compaction, route caches and fallback/graft. These masters provide shaft/exterior profiles.
- fit_render_batches handles bounded 256-candidate batches, preserving each follower's own root pin/emergence while using master exterior profiles for shaft fitting.
- undercoat_matches uses deterministic area-weighted scalp triangle sampling and exterior cloud support; grow_authored_loft/grow_head_bed/grow_recessed_bed/grow_wall_fill create distinct fill fiber classes.
- select_and_refill_roots enforces component/island, lock, layer, spacing and budget. emit_rooted_groom remaps indices and produces new curve/point arrays; original draft point arena/route scratch can then be released.

### Curve fitting lower layers
- fiber_profile derives fitting policy from curve/source metadata.
- repair_stream enforces path order, source support, return, part/cavity and chord safety.
- root_on_route resolves scalp pin, launch and gather; root eligibility predicates remain separate.
- fit_fiber constructs position/tangent/curvature follicle jets and adaptively resamples by curvature, arc/spacing, launch and gap constraints; sampled points must satisfy support/clearance/turn/segment rules.
- bind_fiber computes cumulative normalized stream_u and gather/rail/radius/depth metadata.
- compact_fiber is constrained path simplification plus fillet/bevel repair, preserving root/gather, support, chord, turn and cavity constraints; not arbitrary polyline decimation.

### RootedRefinement ordinary path
- Exact call order in refine_rooted_curves(): fit_and_comb → recover_siblings → refine_silhouettes → resolve_sampling → reseat_and_pack → clear_and_compact.
- Strip source path skips all except clear_and_compact to preserve UV/paint lane continuity.
- fit_and_comb creates crown/part reference and performs 4 coupled comb sweeps under same component/surface-layer and geometric constraints.
- recover_siblings borrows donor shaft shape from same lock/component while preserving the receiving curve's own root.
- refine_silhouettes fits local shell envelope and supports Windows non-Emscripten D3D11 resident GpuSurfaceAccel for >=4096 curves, with CPU fallback. This is optional acceleration, not WASM core.
- resolve_sampling repairs residual angle/terminal sampling faults using bounded reparameterization, bevel/fillet, local relaxation and fallback candidates.
- reseat_and_pack supplies bounded local shell/crown/rear samples and compacts curve spans into d.points with new offsets/gather ends.
- clear_and_compact validates authored/ordinary tube clearance, root prefix/lower-launch support; rejects blocked roots, remaps guide/lock IDs and compacts curves/points.

### Documentation and remaining scope
- Added HAIR_CLOTHING_AUDIT.md §16.5.9.
- Updated SOURCE_LOWER_LAYER_AUDIT.md Hair route, SOURCE_DECOMPOSITION_PLAN.md Hair row, WORK_STATUS.md Hair summary and next source order.
- Humanoit inventory unchanged at 348/2,938 CONTENT_VERIFIED and 2,590 NOT_READ_IN_CENSUS; no Humanoit source blobs were added in this AnyHair-only batch.
- No tests/build/runtime/benchmark or implementation ran. Hair remains PARTIAL; §8 gate remains CLOSED.
- Independent fixture backlog: deterministic lane grouping, distinction of structural/motion IDs, area-uniform scalp sampling, root/gather boundaries, stream_u monotonicity, fiber fit arc-length convergence, compact_fiber error/fillet/support, master/follower pin independence, batch compaction, comb residual change, sibling donor determinism, CPU/D3D11 envelope parity, sampling repair termination and strip UV/alpha seam invariance.

### Next source order
1. Finish semantic audit of the four fetched large TUs (remaining ranges and helpers) and trace complete allocation/thread/exception/SIMD paths.
2. Read precision_edits.cpp, precision_curve_refiner.cpp and facial_hair.cpp plus their headers/dependencies.
3. Close C/WASM export consumers for Cards/facial and all Humanoit callers.
4. Derive independent numeric fixtures only after all relevant kernel invariants and degeneracies are explicit.


## 2026-12-29 further source peel-down — pre-root precision edits, CurveRefiner and Facial API boundary

### Pinned source reads
- AnyHair v1.3.0: baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f.
- Full source blobs fetched and SHA-verified: precision_edits.cpp (2,139 lines), precision_curve_refiner.cpp (2,640), precision_internal.hpp (439), facial_hair.cpp (2,109), facial_hair.hpp (15), wasm_api.cpp (1,733).
- Humanoit facial-fibers.js (427 lines) fully read at b802c2a8429c640fa871c23e3491e76a5778f9f4.
- Semantic coverage is selected ranges only, not full function-by-function audit.

### Pre-root edits
- open_ahoge_tips recognizes return-cut/hook conditions, preserves root/stem/crest controls and rewrites the descending tail.
- snap_bang_rim builds a monotone-height RimSpline and applies it only to eligible bang feature curves, not macro guides or stem-routed curves.
- bridge_crown_gaps uses CrownContinuations spatial hash (about 18 mm source cell pitch), ranks candidate guide continuations using gap/direction/outward/component/part/support evidence and builds supported handoff stations; alternative scalp seeds also require covered/support/barrier validation.
- These are draft topology/geometry edits before root_groom, not runtime renderer effects.

### CurveRefiner internals
- precision_internal.hpp shows a scratch owner with SourceAnalysis/GeodesicField references, mm units, ArcStations, source/work/proposal/comb buffers, metric/bending arrays, control/site candidates and chord-choice state.
- CurveRefiner::run handles gather/prefix preservation, return trimming/repeated-stroke removal, supported crown/flow target construction, bounded relaxation, elastic/bend fitting, control-station selection, control relaxation, residual chord and bend repair, part-launch handling, supported corner rounding and monotone stream_u.
- stream_u is explicitly normalized over arc/path ownership with endpoints 0/1 and strict monotonicity (nextafter correction); not normalized control indices.
- Helper groups include fit_bends, relax_elastic, choose_stations, relax_controls, residual filters/redistribution and corner/part-launch repair. Several helpers and degenerate/fallback cases remain incompletely traced; do not treat this as a complete implementable spec.

### Separate Facial API
- AnyHair wasm_api.cpp exports mtg_wasm_solve_facial() with its own facial config and calls a separate solve_facial_hair() GroomStorage pipeline. Selected code ranges indicate independent facial topology/field, mouth region, skin/base-scalp/collider binding, area-based guides/followers and facial-specific fiber growth/output channels.
- Humanoit pinned portrait facial path is src/portrait/facial-fibers.js and its own beard-sites/face-groom/region/contact/ribbon/surface/pose/light/root helpers. It builds local paths from roots and varying heading, maintains typed arrays/ribbons, and owns CPU/GPU pose and paint lifecycle.
- Pinned Humanoit tree search found no direct mtg_wasm_solve_facial / mtg_solve_facial_groom / FacialGroomConfig consumer. Treat AnyHair facial as a separate API with no direct current Humanoit consumer found; do not infer global upstream exclusion from a negative search.

### Inventory and status
- Added HAIR_CLOTHING_AUDIT.md §16.5.10.
- Updated SOURCE_LOWER_LAYER_AUDIT.md, SOURCE_DECOMPOSITION_PLAN.md Hair row, WORK_STATUS.md and work order.
- Humanoit inventory remains 348/2,938 CONTENT_VERIFIED and 2,590 NOT_READ_IN_CENSUS; this batch only read AnyHair and Humanoit facial sources already within pinned upstream set, no new Humanoit inventory promotions.
- No test/build/runtime/benchmark was executed; no Numanoit production source was created. Hair remains PARTIAL and global §8 gate CLOSED.

### Next
1. Complete CurveRefiner helper semantics, precision edit fallback logic and full facial helper/output consumer closure.
2. Complete selected-range semantic gaps across geodesic_and_clumps.cpp, strand_rooting.cpp, strand_root_fitting.cpp and precision_postpass.cpp; then inspect precision_edits.cpp/precision_curve_refiner.cpp/facial_hair.cpp end-to-end including scalar/SIMD, errors, allocations and threads.
3. Close Humanoit caller graph and AnyHair Cards/facial API callers; distinguish AnyHair upstream feature scope from Humanoit product consumers.
4. Derive independent numerical fixtures from fully specified kernels before any production implementation.

## 2026-12-29 further source peel-down — CurveRefiner method semantics and source-support primitives

### Baseline and scope
- Numanoit branch: main. Task-start live HEAD: 6aa344939fdba555bb50f5de1a76b3c5b80286df. Humanoit live main was rechecked and still points to pinned 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4.
- AnyHair upstream pin remains baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f. The pinned recursive tree is 250 entries / 26 directories / 224 blobs, not truncated.
- Work follows WORKING_RULES.txt: source research and planning/documentation only. No production C11/HLSL/Win32/D3D/runtime/build/test implementation.

### Additional complete source reads and blob identity
- native/src/precision_curve_refiner.cpp — 1bd9db806de8b6e6a3d147c1721fed7b1902b999; 2,640 lines.
- native/src/precision_internal.hpp — ed528ebad99929e85f5fbe2d2dd9b53de20c8cb0; 439 lines.
- native/src/precision_edits.cpp — bfe110d5a7f5dba8bbecbe9c7bc46ec0b22222a9; 2,139 lines.
- native/src/precision_postpass.cpp — 0f6b05f07cce4d7465036daa2fe679e4215b9850; 2,996 lines.
- native/src/spatial_and_manifold.cpp — ce80be7f81920715fb5f17ff5c8da1e978a82ed1; 3,691 lines.
- native/src/groom_internal.hpp — 6b012029c6385b79d412d2486526bc8b8daf1d18; 995 lines.
- native/CMakeLists.txt — d680f8004b330faea78671bc5d6e32d85b55e9ae; 62 lines.
- .github/workflows/ci.yml — cd357821b40a7af6d49a167a2fe5c7c23f811b98.
- tests/test_front_auto_bvh4.py — 9d50baa4a83c255dbdd3132b93e7e66812c1d182; 326 lines.
- tests/test_groom_contracts.py — 676012c3476dd82958fa12a751c3cd39f94f2da7; 870 lines.
- tests/test_v010_unified_cpp.py — f8e787a9ddf261f419cc287cf4235f52ddf10e26; 1,177 lines.

### Caller and state ownership
- precision_postpass.cpp confirms RootedRefinement::fit creates a CurveRefiner per batch and reuses it across the curves in that batch; recover_siblings creates worker-local refiner/proposal state; fit_and_comb calls resume_bending; recover_siblings calls recover; resolve_sampling runs sampling_fault/finish_sampling; a later fallback can refit from path_of and invoke finish_sampling again.
- CurveRefiner is an ephemeral workspace owner over immutable SourceAnalysis/GeodesicField references and scalar mm. authored is the fixed input lane; work/proposal/comb/comb_target/measure/bending/diagonal/lower/second/return_reach are mutable path/metric/system scratch arrays; controls/sites/incoming represent emitted controls, DP site IDs and 12-way predecessor chord records.
- Native de-objectification direction: shared immutable source context + explicit CurveInput/Output spans + reusable caller-owned CurveWorkspace arrays. Do not reproduce one C++ object per strand or hide scratch lifetime in a global cache. Exact capacities/alignment/overflow/allocation-failure contracts still need derivation before a native API can be approved.

### Method-level semantics added
- run: arclength-based source resampling with a preserved scalp prefix and path endpoints; return/repeated-stroke filtering; optional crown-flow correction; six Jacobi passes; elastic and local bend fits; physical length/turn metric; DP station selection; control relaxation; residual repair; special part-launch/corner passes; monotone stream_u output.
- fit_bends: local finite-span fit inside authored lane, with displacement/normal/source-component/part/cavity/barrier/bend checks; disabled for ribbon.
- relax_elastic: shared pentadiagonal factorization for xyz, fixed root/tip, alternating constrained updates.
- choose_stations: ordered dynamic-programming lattice, at most 12 source-station chord span, chord/arc/deviation/curvature/support costs, max 56 controls and max 8 gather controls; tight-budget branch is a distinct scoring mode.
- relax_controls: local alternating control corrections, line search and segment/source/barrier envelope projection.
- residual repair: local chord redistribution and suffix long-strand redistribution are distinct; supported-corner rounding uses finite-radius CircularSpan; part launch uses seam-specific arch construction; recover uses bounded multi-pass repair, then filter_residual and expand_bending_span; relax_emitted_bends uses a local banded least-squares system and projected fallback.
- curve_residual is a maximum of chord, angle, short-window cumulative-turn and physical turn-per-mm violation ratios. score <= 1 only certifies those discrete geometric limits, not appearance or end-to-end parity.
- The stream_u endpoints are forced to 0 and 1, with reverse nextafter correction for strict monotonicity; stream_u remains an authored/master path parameter, not a point index.

### Primitive support/query trace
- Vec3f is a three-float POD. Scalar helpers implement component add/subtract/multiply, dot, cross, sqrt length, epsilon-protected unit, linear mix, and atan2(cross magnitude,dot) turning.
- has_exterior_within -> has_within: AABB squared-distance pruning, binary BVH/BVH4 traversal, closest-point barycentric triangle query, squared-distance/reach test; BVH4 has SSE2/NEON code and scalar fallback.
- nearest_exterior uses the same traversal and FaceInfo filter for component/feature/normal compatibility. source_span_supported requires midpoint support on the same component and adds quarter/three-quarter witnesses when span length exceeds 2*reach. exterior_edit_supported checks endpoint/midpoint and, for spans above 9 mm, quarter witnesses, with stricter crown/distal point support.
- crosses_cavity normalizes the segment and performs ray-any-hit in the cavity barrier BVH; crosses_part checks parting signed-distance sign change and verifies the segment intersection lies on the part curve. barrier_clear and fit_span compose these guards with open-head and exterior support; return_supported is a separate shell proximity constraint, not generic collision.
- SourceAnalysis in groom_internal.hpp owns the canonical mesh, FaceInfo, topology, exterior/cavity BVHs, surface cloud, optional explicit head, cranial/cavity/parting profiles and scalp data; those are immutable per-solve inputs, not hidden CurveRefiner members.

### Test surface and limits
- Read tests include BVH4/open-head/crown regression tests, architecture/ABI/field ownership contracts and host/integration contracts. The inspected tests do not directly call CurveRefiner or provide a dedicated numerical oracle; indirect integration coverage remains possible and unproven either way.
- native/CMakeLists.txt includes the precision TUs in a C++20 desktop shared library. The inspected CI workflow defines web and Python/MCP/Groom contract jobs; this read does not establish that native compilation or a CurveRefiner test ran.
- Tests, build, runtime and benchmark were not executed. No Numanoit production source was created.
- The audit remains selected/method-level: not every precision_edits branch, precision_postpass stage, SIMD branch, thread schedule, error/exception path or buffer allocation path has been semantically closed. Facial and Cards export consumers and full Humanoit UI/editor/scene/export/persistence callers remain open.
- Numanoit Humanoit inventory is unchanged at 348/2,938 CONTENT_VERIFIED, with 2,590 NOT_READ_IN_CENSUS; AnyHair upstream reads do not promote Humanoit inventory rows. Hair remains PARTIAL; SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED.

### Documentation changed
- Extended HAIR_CLOTHING_AUDIT.md §16.5.10.6 with method-level CurveRefiner/data ownership/support primitive trace; refreshed §16.5.10.5 coverage wording.
- Updated SOURCE_DECOMPOSITION_PLAN.md Hair coverage and current-state notes.
- Updated SOURCE_LOWER_LAYER_AUDIT.md §16 route and Hair status.
- Updated WORK_STATUS.md baseline, Hair status, next source order and implementation/test state.
- SOURCE_FILE_INVENTORY.csv was not changed because this round did not add any newly content-verified Humanoit blob.

### Next source order
1. Close precision_edits.cpp candidate/fallback/trim branches and remaining precision_postpass stage semantics.
2. Trace geodesic_and_clumps.cpp, strand_rooting.cpp, strand_root_fitting.cpp, facial_hair.cpp/headers and all C/WASM/Cards exports/consumers, including scalar/SIMD parity, threads, allocation, error and cleanup.
3. Define independent CurveRefiner and support-query oracles for degeneracy, duplicate/near-zero stations, sheet multiplicity, part seams, hooks, ribbon, control-cap saturation and line-search fallback; then map tests to those invariants.
4. Continue SD-0 bounded batches to content-verify the remaining 2,590 Humanoit blobs; close Humanoit callers and writers/readers/migrations across required workstreams. Do not begin production implementation until global §8 passes.

# 2026-12-29 — Clothing Couture / sheet solver lower-layer trace

本輪依 WORKING_RULES.txt 與 SOURCE_DECOMPOSITION_PLAN.md §6/§8 進行 source-only research；Numanoit task-start live main HEAD 為 `cfe3028a11b63a52135cda2cdbc25a696c29c682`。Humanoit main pin 經再次查詢仍為 1.4.0 `b802c2a8429c640fa871c23e3491e76a5778f9f4`。

## 完整 source reads
在 Humanoit pinned tree 逐檔 fetch 完整內容並比對 inventory blob SHA：
- definitions.js、couture.js、jacket-builder.js、cloth-sheet.js、couture-cut.js
- suspended-sheet.js、shawl-solve.js、support-field.js、pattern-fit.js
- cloth-bending.js、fold-contact.js、wrap-inertia.js
- tests/clothing/cloth-sheet.test.mjs、tests/clothing/couture.test.mjs、tests/clothing/panel-seams.test.mjs

## 新增理解
- template/surface-family dispatch → createLayer → createCouture 的責任邊界已釐清；createCouture 持有 render-resource、pose cache、pin/drag/dispose 與 frame orchestration，不是物理 kernel。
- cutCouture 是 procedural mesh generator；jacketBuilder 是 array-backed region/index writer；pattern-fit 負責 2D-to-3D body mapping 與 barycentric skin anchors。
- clothSheet 有 regular / suspended / wrap 三條不同 solver path，state、constraint graph、contact path 和 reset policy 各不相同。
- 向下讀到 material-frame bending、vertex/triangle plus segment/segment fold self-contact、176×200 one-sided support grid、wrap shared displacement/inertia lattice。
- pinned code search 找到 createLayer 在 workspace、motion preview/sitting、outfit review 和 hair-studio outfit factory 的 references；這只是 direct-reference evidence，完整 indirect caller/cancel/error closure 仍 pending。
- 三個 test files 共 10 個 source-level regressions，已讀但未執行。

## Inventory and documents
- SOURCE_FILE_INVENTORY.csv：12 runtime + 3 test blobs 經完整讀取和 exact SHA/size check 後升級為 CONTENT_VERIFIED。總計 363/2,938 blobs verified；2,575 unread；159/159 directory types verified。
- HAIR_CLOTHING_AUDIT.md：在既有 Clothing owner 加入 §16.2.1，無新增重複報告。
- SOURCE_DECOMPOSITION_PLAN.md：更新 Clothing coverage、SD-4 output、inventory counts；Clothing remains INITIAL SAMPLE。
- SOURCE_LOWER_LAYER_AUDIT.md：更新 §16 route 和 Clothing status wording。
- WORK_STATUS.md：更新 task-start baseline、inventory counters、remaining Clothing scope。

## Limits
No Humanoit tests executed. No C11/HLSL/Win32/D3D/native code written. No build, runtime, benchmark or parity run. Global §8 implementation gate remains CLOSED.

## Next work
Continue SD-0 bounded batches and verify all remaining 2,575 Humanoit blobs; prioritize required Option B source dependencies and owners/callers before optional integrations. For SD-4 continue remaining Clothing patterns, tailored/loose/fitted/NeDO paths, wardrobe persistence and material/shader/render stages; then resume outstanding Hair branches and independent numerical oracles per global work package order.


# 2026-12-29 — Clothing Loose / motion preview / NeDO lower-layer trace

本輪依 WORKING_RULES.txt 與 SOURCE_DECOMPOSITION_PLAN.md SD-0/SD-4/§8 進行 source-only research。Numanoit task-start live main HEAD 為 b701611f192e759c5f08f9fe2c08fe47ba9530c3；Humanoit 1.4.0 pinned commit b802c2a8429c640fa871c23e3491e76a5778f9f4 再次核實無漂移。

## 完整 Humanoit source reads
- src/clothing/loose.js（329 lines）、loose-surface.js（194）、src/motion/preview-cloth.js（81）、src/clothing/nedo.js（146）、src/clothing/bake-request.js（50）、src/clothing/cloth-host.js（64）。
- tests/clothing/loose.test.mjs（279 lines / 9 cases）、tests/motion/preview-garments.test.mjs（169 lines / 8 cases）。
- 每個新增 blob 的 exact SHA、bytes、semantic role 已寫入 SOURCE_FILE_INVENTORY.csv；逐檔 SHA/line count/source links 位於 HAIR_CLOTHING_AUDIT.md §16.2.2。

## Lower-layer findings
- createLoose 是 closure-based runtime/resource owner，不是 solver class；它捕獲 pattern/design/rest/cloth/pins/held/pose/cache/render/lifecycle state。bakeInput().valid() 是 stale-result fence，需保留其 identity/pin/pose/disposal 條件。
- authoritative coarse simulation cloth 與 subdivided display mesh 分離。fold fan split、render interpolation、body/inner-layer clearance 是 display buffer 操作，不回寫 solver cloth positions。
- Live editor bake 與 motion preview 是不同 orchestration path；preview 保留 raw per-sample attachment buffers，NeDO output 轉成 display attributes 後才寫入 preview sample。preview worker 有 section warm/overlap、同 key lock；cooperative cancel and full late-result/teardown graph 尚未閉合。
- garmentInput 建立 weld/index maps、materials、pins、frames、fold/tack constraints 的 packet；bake-request/cloth-host 是 transport/platform adapters；cloth-bake.mjs/companion/native.mjs 是 queue/cache/timeout/abort/subprocess owners。
- Pattern sewn solver 固定 1/300 s、5 iterations，count=1 static 或 count=50 dynamic；已追到 NeDO-Metal forces.py、truncate.py、broadphase.py、scene.py、metal_solver.py、garment_network.py selected kernels。Warp CPU/CUDA 與 MLX/Metal 分開，optional CUDA graph 又是另一條。
- Humanoit setup pins Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720 和 eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2。Pattern portable path 使用 Warp physical/contact/DAT kernels 並呼叫 native network_forward；tailored /api/clothing/bake → solve.py → NedoSolver 是另一條尚未完整拆解的 consumer。
- NeDO-Blender C99 native file is GPL-3.0-or-later; NeDO-Metal root is Apache-2.0 with NOTICE tracing NeDO/Newton/Warp/MLX. No upstream code copied; rights/provenance review remains mandatory.

## Inventory and documents
- Promoted 8 Humanoit blobs to CONTENT_VERIFIED after full reads and exact pinned SHA/size match. Total now 371/2,938 verified; 2,567 remain NOT_READ_IN_CENSUS; all 159 directory object types remain verified.
- Updated HAIR_CLOTHING_AUDIT.md §16.2.2, SOURCE_FILE_INVENTORY.csv, SOURCE_DECOMPOSITION_PLAN.md, SOURCE_LOWER_LAYER_AUDIT.md, WORK_STATUS.md and this handoff.
- Clothing remains INITIAL SAMPLE; only selected source paths are decomposed. Global §8 readiness gate remains CLOSED.

## Limits and next work
- 17 new test cases were read but not executed. No CMake/UCRT/Metal/Warp build, runtime parity, visual comparison, benchmark or native compilation was run. No Numanoit production code was written.
- Continue SD-0 bounded inventory batches (2,567 blobs remain). For SD-4, next close the separate tailored solve.py → NedoSolver route, remaining pattern/fitted variants, cache/schema readers-writers, all preview/editor callers and cancellation/error/late-result branches; then map independent numeric oracles and rights. Continue the other SD packages in plan order; do not start production implementation before §8 passes.


# 2026-12-29 — Momentum Body pose-data / evaluator lifetime / package IO trace

本輪依 `WORKING_RULES.txt`、`DOCUMENT_MAP.md`、`WORK_PROMPT.txt` 及 `SOURCE_DECOMPOSITION_PLAN.md` 執行 source-only research。Numanoit live `main` 的本輪起始 HEAD 為 `8621148dd4b434522295a9f7c0e544e420472a64`；Humanoit 仍固定於 1.4.0 `b802c2a8429c640fa871c23e3491e76a5778f9f4`，本輪重新查詢沒有 upstream drift。

## Full source reads and inventory verification

本輪完整讀取並核對 pinned blob SHA/size，將 17 個原先 `NOT_READ_IN_CENSUS` blobs 升級為 `CONTENT_VERIFIED`：

- Momentum Body：`src/body/archive.js`、`src/body/pose-data.js`、`src/body/rig-controls.js`、`src/body/parameters.js`、`scripts/body/poses.py`、`tests/body/engine.test.mjs`。
- App / package IO：`src/app/models.js`、`src/platform/pack-reader.js`、`src/platform/packages.js`、`src/platform/web/page-pack.js`、`src/platform/web/pack.js`、`src/platform/web/pack-control.js`、`src/platform/web/start.js`。
- Package/content metadata and tests：`services/package-catalog.mjs`、`services/content-catalog.mjs`、`services/pack-files.json`、`tests/platform/page-pack.test.mjs`。

精確 SHA、size、role 與範圍摘要在 `SOURCE_FILE_INVENTORY.csv`。Inventory：388/2,938 blobs CONTENT_VERIFIED；2,550 remain NOT_READ_IN_CENSUS；159/159 tree objects remain TREE_TYPE_VERIFIED。

## Lower-layer findings

- `getEngine()` 是 app-level engine facade：每個 key 快取 Promise，Momentum 動態載入 `loadBody())，Epic 走獨立 `loadEpic()`；共用 `calculate()` 不代表共用 solver。Momentum project-state adapter 將 targets、角度轉 radians、translations 和 contact options 傳入 `body.evaluate()`。
- `parameters.js` 定義 29 個 controls，正規化後映射到 204 個 rig channels 和 45 個 identity coefficients。姿勢資料 `pose-data.js` 有 13 組靜態方向向量；`scripts/body/poses.py` 依賴外部 `MHR_ASSETS_DEST/assets/rig.npz`、NumPy FK 和 SciPy bounded `least_squares` 生成它。這是 MHR-derived data，不是可直接當作 Numanoit 自有 profile 的演算法常數。
- `rig-controls.js` 依 sparse parameter rows 產生 frozen parameter-to-joint descriptors，是 metadata view，不是 FK／skinning kernel。Repository code search 找到 `rigControls` 生產端只有 `body/index.js`，直接讀取出現在 body engine test；尚無足夠證據說它是使用者可見 controls。
- `archive.js` 的 legacy FMR1 reader 會接收 bytes 或從 `packFetch` 取得 gzip bytes，解壓後 parse magic/header/JSON descriptors，再建立 typed-array views。它只做固定 schema 與部分 topology dimension checks；不能將其描述成完整 hostile-input validator。FMR1/GZIP 路徑與 MHR asset 不納入 Numanoit runtime。
- `createBody()` 與 `createRig()` 透過 closures 持有 solver scratch、cache 和大量 typed arrays。尤其 `evaluate()` 每次覆寫並回傳同一個 `m` buffer record；下一次 evaluate/evaluateRaw 會使上一幀的 array contents 失效。Native workspaces 必須明訂 borrowed-buffer lifetime、copy/transfer 和 generation fence。
- FMR archive 與 package transport 是兩個層級：`packFetch`、package catalog、web package `checked()` 的 expected-size/SHA gate、worker 的 one-shot MessageChannel read bridge 分工不同。Momentum FMR manifest record 為 42,592,437 bytes、SHA-256 `b584baefddb3e20e293329398f0d48749d9733900e2080cacdb0b72e6a4e5336`；這是 manifest metadata，不是下載或檢查 payload。Embedded `pagePack` 的 production caller 本輪未確認，故維持 open question。

## Documents updated

- `BODY_RIG_POSE_DYNAMICS.md`：補強 §2.1 facade/caller、§3.1 FMR reader checks、§3.3 parameter/pose generator/metadata、§3.6 closure buffer lifetime，並修正舊文把結果 buffer 稱為 immutable 的不精確表述。
- `FORMAT_STORAGE_CONSUMERS.md`：增加 §15.1，區分 archive decoder、package transport、integrity gate、worker bridge 與 package status adapter。
- `SOURCE_FILE_INVENTORY.csv`：17 rows promoted only after full source reads and SHA/size reconciliation.
- `SOURCE_DECOMPOSITION_PLAN.md`：更新 Body / Platform coverage、SD-0 counts 與 current-state note。
- `WORK_LOG.md`：本節。
- `LAST_WORK_REPORT.md` 與 `WORK_STATUS.md`：本輪結束交接與 current state 同步。

## Limits

`tests/body/engine.test.mjs`、`tests/platform/page-pack.test.mjs` 及其他 test sources 僅閱讀，沒有執行。沒有下載 MHR model assets 或 42 MB FMR payload；沒有 build、runtime、benchmark、parity 或 D3D/Win32 test。沒有修改 Numanoit production source。SOURCE_DECOMPOSITION_PLAN.md §8 仍 CLOSED，故 production C11/HLSL/Win32/D3D/runtime/build/test implementation 仍 NOT STARTED。

## Next

繼續 SD-0 bounded source batches，2,550 blobs 尚未完成內容分類。依 work package 順序續追 required App/Body/Storage workflows 的 indirect callers、worker/service error/cancel/late-result、所有 producer/consumer 和 tests；Body 另需核實 shape/crease/forefoot 剩餘分支、profile/data provenance 與自有 synthetic oracle。保持既有 Hair/Clothing workstream 狀態，不以這批局部深入提升其成熟度。


# 2026-12-29 — JSON data-format necessity audit and binary-only policy

本輪依 `WORKING_RULES.txt`、`WORK_PROMPT.txt`、`DOCUMENT_MAP.md`、`WORK_STATUS.md` 啟動，Humanoit 固定 source pin 為 `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`。沒有變更 Humanoit repository；本輪僅更新 Numanoit 規則、source inventory 與研究文件。

## Source reads and inventory

- 重新完整讀取並核對 pinned blob SHA/size 的 21 個此前未驗證資料列：
  - 六個 format/storage source：`services/character-body/archive.mjs`、`src/app/storage.js`、`src/epic/archive.js`、`src/platform/project-file.js`、`src/state/binary.js`、`src/app/project-zip-worker.js`。
  - 十個直接使用 JSON data/import/reader 的 source modules：`src/content/accessories.js`、`src/content/body-presets.js`、`src/epic/design.js`、`src/motion/sitting-setup.js`、`src/portrait/creator-eyes.js`、`src/portrait/head-properties.js`、`src/portrait/makeup.js`、`src/posing/templates.js`、`src/skin/creator.js`、`src/state/source.js`。
  - 五個 JSON data files：`creator-evaluation.json`、`creator-character-data.json`、`creator-presets.json`、`sources.json`、`sitting-polish.json`（完整路徑及 SHA 在 inventory）。
- `SOURCE_FILE_INVENTORY.csv` 由 388 推進至 **409/2,938 CONTENT_VERIFIED**；**2,529** blobs 仍為 `NOT_READ_IN_CENSUS`；159/159 directory objects 維持 `TREE_TYPE_VERIFIED`。只提升完整讀取且 SHA/size 核對一致的資料列。
- 完整讀完的 17 個 production source modules 已確認直接 JSON file-format/data dependency（以上六個 storage/format modules 中部分屬同一模組重疊於 JSON；另有十個來源和先前讀取的 depth/speech modules）。這是逐檔已確認下限，不是全 repository 總數。Code search 的 `type:'json'` query 回傳 88 matching paths（src 28、services 19、scripts 13、tests 25、companion 2、docs 1），它們是 search hits 而不是 88 種檔案格式；`JSON.parse` query 回傳到 100-result 上限，精確總數未知。

## JSON format classification

已在 `FORMAT_STORAGE_CONSUMERS.md` 區分七種 JSON-bearing data-format families：
1. `.humanoit` ZIP project：`project.json` 及 optional face/lip/wardrobe sidecars。
2. FRMA v1：binary header + JSON descriptor + aligned little-endian typed arrays，外包 gzip。
3. FMR1：private MHR-derived archive，仍明確排除。
4. Depth sequence：`depth.json` metadata 與 U16LE raw samples，屬 face-capture workflow。
5. UHV1 speech output：binary header + JSON channel names + U16 scores，屬 voice workflow。
6. Creator eye settings：`humanoit.eyes/1`／`ultrahuman.eyes/1` custom JSON import/export。
7. Accessory package：`humanoit-accessories-1` custom JSON collection，含 bands/polyline patterns。

另分開分類 package/service JSON manifests、browser localStorage JSON preference、GLB 2.0 external interchange JSON，以及 source-module imported static JSON assets；均不重複冒充新的 user-file data-format families。四個已完整讀取的 JSON assets 是 3-byte `{}`（creator evaluation、creator character data、skin presets、source hashes）；六個 direct import sites 讀取不到任何 record，故沒有不可推導資訊，決策是移除空 imports/dead lookup，不要製造 binary 替代物。其餘非空 pose/identity/body/sitting/accessory data 必須先通過 approved feature scope、producer/consumer、provenance/rights 審核；僅在保留其功能且資料不可推導時才轉為 typed binary records。

## Policy/document changes

- `WORKING_RULES.txt` 新增 JSON and Structured-Data Policy：native project/settings/index/cache/internal messages 一律 binary-only；只有不可推導且屬核准功能的權威資料可保留；不加入 generic JSON parser/serializer 或 JSON IPC；GLB 2.0 是外部標準互通例外；legacy JSON 僅可在另行核准的 offline converter 輸入端讀取。
- 更新 `FILE_FORMAT_DESIGN.md`、`FORMAT_STORAGE_CONSUMERS.md`、`SOURCE_DECOMPOSITION_PLAN.md`、`WORK_STATUS.md`、`TRANSLATE.md`、`RENDERER_NATIVE_BOUNDARIES.md`、`IMPLEMENT_DETAIL.md`、`SOURCE_FILE_INVENTORY.csv`。拒絕原先候選 `yyjson` native dependency 與 `nm_json` module；GLB JSON 僅在 import/export boundary parse/emit，再轉 native arrays。
- Khronos glTF 2.0 GLB 規格要求 GLB 的第一個 chunk 為 JSON；將 JSON chunk 換成自訂 binary 會破壞 glTF 2.0 compatibility，因此保留此標準邊界，而不是將 JSON 帶進 native project schema。
- Native binary layout 仍遵守 NO COMPRESSION：不使用 entropy codec、gzip/ZIP/DEFLATE、lossy quantization、size-only bit-packing 或專用 cache codec。Typed arrays/SoA/CSR/index-width 選擇只屬 schema/layout。

## Limits and next work

- `JSON.parse` search 達到 100 結果上限；source tree 尚有其他 JSON import/manifest/dynamic parse 路徑未逐檔核對，故不能宣稱全 repo JSON dependency 已完成盤點。
- 只有已驗證的四個空 assets 被明確判定應移除；對非空 profiles/templates/accessory records 不先假定保留或刪除，須先確立 product scope、data provenance/rights 與實際 downstream consumer。
- 測試 source 僅讀取，未執行；未執行 build、runtime、benchmark、parity；未下載 MHR/FMR assets；未修改 Numanoit production source。
- Humanoit SD-0 仍為 409/2,938；2,529 blobs 未讀。下一批依 bounded-batch policy 續作 SD-0，優先閉合剩餘 `src/` JSON imports、dynamic parser/writer 及其實際 consumer，再追 OOP wrapper 至 scalar loops、array offsets、allocation/ownership、thread and API boundaries。Global `SOURCE_DECOMPOSITION_PLAN.md §8` gate 仍 CLOSED，未開始 production implementation。


## 2026-12-29 — Inventory CSV read-back correction

- Post-write parsing detected a missing final quote in the 15 inventory rows added in the JSON static-data follow-up. Repaired those row terminators and re-read the complete CSV; all 3,097 rows have eight quoted fields and valid row boundaries.
- Recomputed counts from the repaired file: 409/2,938 blobs are CONTENT_VERIFIED; 2,529 remain NOT_READ_IN_CENSUS; 159 directories are TREE_TYPE_VERIFIED. Role totals are ASSET_OR_DATA 139, RUNTIME_SOURCE 54, SOURCE_CANDIDATE 1,388, STRUCTURED_DATA_OR_MANIFEST_PENDING 21 (other role totals unchanged).
- The 17 fully read production modules with a confirmed JSON file/data dependency are: `src/app/storage.js`, `src/platform/project-file.js`, `services/character-body/archive.mjs`, `src/epic/archive.js`, `src/body/archive.js`, `src/motion/depth-sequence.js`, `scripts/speech/metahuman.py`, `src/portrait/creator-eyes.js`, `src/content/accessories.js`, `src/content/body-presets.js`, `src/epic/design.js`, `src/motion/sitting-setup.js`, `src/portrait/head-properties.js`, `src/portrait/makeup.js`, `src/posing/templates.js`, `src/skin/creator.js` and `src/state/source.js`. This is verified subset coverage, not the whole repository.


## 2026-12-29 — Humanoit Hair refinement、moving support 與 adaptive section 下層追蹤

### 起始狀態與 source pin

- 本輪 task-start live Numanoit main HEAD：e526c4ecb3e7b7925aeedf3675e13ab1c8d8a90d；該提交修訂 MCP/JSON-RPC 與 native legacy ZIP compatibility scope，沒有 production source changes。
- Humanoit 1.4.0 pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4；重新查詢 Humanoit main ref 仍指向該 commit。
- 依啟動順序先讀 WORKING_RULES.txt、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，再查閱既有 Hair audit、source inventory、coverage plan 和 index。沒有重做已有的 CurveRefiner/AnyHair helper 或既有主 renderer 描述。

### 本輪 source trace

- Authoring path：panel.js → lock-refine-panel.js → setRefinement / setGuideWidth → curves.js::children → refineFollowers → gatherStrand / softenStrand；另有 trim.js::trimFibers → fiberKey / staggerEnd / shorten。拆清 Refine row recipe 和 Local thickness 分開儲存；selection 不進 recipe；gather 移除 guide tangent component；soften 是兩輪 length-weighted snapshot relaxation；stagger 使用 stable key hash 和 fractional tip station，並與 Scissors 取較早 cut。
- Shape path：panel.js → lock-shape.js::shapeTool（DOM/pointer/RAF/AbortController lifecycle）→ shape-stroke.js::shapeStroke（camera/root transform、screen arc-length mapping、Float64 scratch、suffix-only displacement、fractional tip redistribution）→ commitShape（edit coalescing/overflow protection）。區分 UI event adapter 與數值資料 kernel。
- Lock lifecycle：locks/session.js::lockInput → lockSession → prepare.js（array snapshot、SHA cache key、worker coalescing、per-client cancel）→ worker.js（cache validation / buildLocks）→ cache.js（transient IndexedDB bake store、deduplicated ArrayBuffers、LRU/size budget）→ hybridHair replacement/rollback/dispose。
- Bake/data path：buildLocks → clusterLocks → buildFrames → bakeOptics → buildCards → bakeExposure → bindSections；sectionRisks/sectionLayout 的 rest-space candidate 和 section error 與 pose-time garment support correction 分離；每 fiber 23 spans / 6 blocks，view bins 66 directions。exposure bake 有 deterministic budget/histogram；sectionSelection union three view bins，產生 compact lane draw list 和 represented optical mass。
- Contact path：contact.js::contactField 是 full-field reference；locks/field.js::createLockField 是帶 topology history/material-flow/cache invalidation 的 per-stream workspace。它用 barycentric correspondence 記錄 garment tangential displacement；support.js 將 near/far field 映射到 RGBA8 texture；render-shaders.js 中實際 pose-time path 為 GLSL，render.js 的 Three resources 在 owner adapter 中建立/更新/釋放。
- 已辨認 OOP/closure 拆除方向：LockFieldWorkspace、LockSession/JobState、SectionSelectionWorkspace、FramePalette staging arrays、renderer-thread-owned resource handles；所有 arrays/capacity/lifetime/cancel/error/reset/dispose 必須明確化，不能只把 JS object 改成 C struct 並保留隱藏 state。
- 數值限制：support RGBA8 depth code 的 6mm cell / scale64 相當於約 0.09375mm per code step；它是 GPU transport quantization，不是 canonical model data。Numanoit 禁止 lossy quantization/size-only packing，因此不直接移植。Humanoit 的 JSON/ZIP legacy grooming test path 也不構成 Numanoit 格式相容義務。

### Tests / inventory

- 完整讀取 9 個 regression test sources：lock-refine、lock-shape、lock-bends、lock-exposure、lock-sections、lock-support、lock-field、lock-field-motion、lock-render。覆蓋 mixed fields、guide curve mutation、trim identity、pointer cancel、synthetic exposure/section masks、support depth/long spans、dynamic surface material motion、render palette/snapshot/dispose 等。
- 所有 tests 僅閱讀，未執行。lock-field 對 contactField 的 comparison 是同 repository reference，不是獨立物理 oracle；lock-shape worker/local simulation 比較也非外部真值；目前仍缺獨立幾何/外觀/GPU readback fixture。
- SHA/size 核對後將 18 個 previously-unverified rows（9 source/runtime + 9 tests）提升 CONTENT_VERIFIED；已核對的舊列不重複計數。Inventory 從 409/2,938 提升至 427/2,938；NOT_READ_IN_CENSUS 從 2,529 降至 2,511；159 directory rows 不變。
- 詳細 source path、symbol、公式、測試證據和限制新增於 HAIR_CLOTHING_AUDIT.md §16.5.11；SOURCE_LOWER_LAYER_AUDIT.md §16 index、SOURCE_DECOMPOSITION_PLAN.md §5 Hair row 和 WORK_STATUS.md 同步更新。

### Limits / gate

- 本輪僅 source research 和文件/inventory updates；沒有修改 Humanoit source，沒有建立 Numanoit C11/HLSL/Win32/D3D/runtime/build/test code。
- 沒有執行 Humanoit tests、build、WebGL shader compile、GPU readback、performance/visual benchmark；沒有執行 Numanoit build/runtime/tests。
- 未完成 Humanoit Hair 全 call graph；portrait/game/export、all panel/edit ops、persistence migration、all shader/material/pass and D3D stage mapping、worker/resource failure and late-result closure、independent numeric/visual oracle 仍 pending。
- SD-0 尚有 2,511 blobs 未作內容驗證；其餘 workstreams 仍未完成；Hair 仍 PARTIAL；SOURCE_DECOMPOSITION_PLAN.md §8 global gate CLOSED。

### Next

依 SOURCE_DECOMPOSITION_PLAN.md §6，不跳過 SD-0：續作 bounded inventory batches，逐檔 full read / SHA-size reconciliation / semantic role / producer-caller-consumer-test-rights mapping。其後閉合 SD-1 event/callback/async races，再完成 SD-8 schema writer/reader/migration；進入 SD-3 後，先續追 AnyHair precision_edits.cpp / precision_postpass.cpp remaining branches，再依 Hair graph 完成剩餘 Humanoit callers/shaders/persistence、tests 和 independent oracles。只有 §8 全部條件通過後才能開始 production implementation。



# 2026-12-29 — AnyHair precision edits、RootedRefinement 與 D3D11/HLSL 下層追蹤

## 起始狀態與 pinned sources

- 本次續查開始時 Numanoit `main` HEAD：`c8ce4fd2969c8a33e9e1bb7f46faa9dd7f35e871`；此 SHA 與前一批次的 task-start baseline `e526c4ecb3e7b7925aeedf3675e13ab1c8d8a90d` 不同。續查開始時 main 已前進 9 commits；比較結果為 ahead 9 / behind 0，差異均為文件。
- 依 `WORKING_RULES.txt`、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md`、`docs/WORK_STATUS.md` 的既定順序重新啟動；先搜尋既有 Hair specialist audit，將新發現寫回 `docs/source-audit/HAIR_CLOTHING_AUDIT.md`，沒有新增重複的 specialist 文件。
- Humanoit 仍固定於 `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`；本次新增的 upstream native research 固定於 `baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f`。AnyHair upstream source 不計入 Humanoit inventory。

## Source trace completed

### RootedRefinement and postpass

完整讀取 pinned `native/src/precision_postpass.cpp`（2,996 lines / 162,194 bytes），補足先前 selected-range coverage。由 `c_api.cpp::refine_draft()` 核對 stage caller 和順序：

```text
synthesize_clumps
  -> open_ahoge_tips
  -> snap_bang_rim
  -> bridge_crown_gaps
  -> root_groom
  -> shaft radius ceiling
  -> refine_rooted_curves
       -> fit_and_comb
       -> recover_siblings
       -> refine_silhouettes
       -> resolve_sampling
       -> reseat_and_pack
       -> clear_and_compact
```

另確認 strips branch 不走普通 mesh 的整套 postpass：`refine_rooted_curves()` 在 `a.strips` 非空時只執行 `clear_and_compact()` 後返回。

逐 stage 拆出 RootedRefinement data ownership、192-curve fitting batches、guide reference/CrownFlow、四輪 coupled comb、same-lock/component sibling recovery、silhouette/tube constraints、sampling fault repair 和 donor index 的動態更新、rear/crown seam reseat、point arena repack、explicit scalp/head launch validation、blocked row rejection，以及 guide/lock/point-offset remapping。

### Precision edits

完整讀取 pinned `native/src/precision_edits.cpp`（2,139 lines / 108,769 bytes），對所有 in-file function bodies 作語義檢查。覆蓋 bang rim PCHIP-like Hermite spline / trim-extend search、ahoge return opening、CrownContinuations spatial hash/top-8 graft handoff、crown gap triangle-area/occupancy weighting 與 flow-guided generation，以及 unsupported return、folded tip、distal hook/retrace、sparse peer return、crest rounding/fairing 等 terminal repairs。把 `CrownContinuations` class 內部狀態拆成 cell buckets、downstream entries、candidate score、handoff controls 和 per-segment validation，而不是照搬 class。

### D3D11 / HLSL backend

完整讀取 pinned `gpu_surface_accel.hpp`（80 lines）與 `gpu_surface_accel_d3d11.cpp`（1,549 lines / 58,387 bytes），包括 embedded HLSL 和 host path：

- BVH4 immutable SRV upload、exterior/cavity triangle buffers、constant-buffer packing、structured input/output buffers、UAV 與 staging buffers。
- `CS_NearestExteriorBatch` BVH4 query traversal；`CS_FitEnvelopeResident` 每 curve 一個 32-thread group、shared-memory controls、surface correction、tangent projection、chord clamps、cavity/part tests、geometry result flags。
- D3D11 device / immediate context creation、dynamic DLL loading、HLSL CS 5.0 runtime compile、FNV-1a source/entry/flags DXBC cache、Dispatch、Map/Unmap、staging readback、SRV/UAV/shader unbind、COM Release ownership 與 CPU fallback。
- `needs_cpu` / `valid_geom` 等 flags 的含義，以及 shader 要求 CPU double-ray test 時回退至 `fit_envelope`。GPU path 與 CPU path 操作順序不同；相同閾值不能當作 numerical parity 證明。
- AnyHair backend 自行建立 D3D11 device/immediate context，並以 process-wide mutex 序列化；Numanoit 規則要求 immediate-context 由 renderer owner thread 操作，因此這個 host ownership model 不可直接移植。

### Test evidence and limits

- 讀取 `tests/test_v010_unified_cpp.py`、`tests/test_front_auto_bvh4.py`、`tests/test_groom_contracts.py` 的代表性 ranges，核對 output-level scalp pin/contact/sampling/BVH4/ABI contracts。
- 在已檢查的 test ranges 中沒有找到專用 CPU-vs-D3D11 envelope parity test 或 HLSL intermediate-state readback oracle。這不代表全 upstream test tree 已全部審查。
- 所有 test source 僅閱讀，沒有執行任何 tests；沒有 build、runtime、GPU readback、benchmark 或 parity run。
- 沒有讀取新的 Humanoit blobs，沒有更動 `SOURCE_FILE_INVENTORY.csv`；其狀態維持 427/2,938 CONTENT_VERIFIED、2,511 NOT_READ_IN_CENSUS、159/159 directories TREE_TYPE_VERIFIED。

## Documents updated

- `docs/source-audit/HAIR_CLOTHING_AUDIT.md`：新增 §16.5.9.9（RootedRefinement all stages / D3D11 backend）及 §16.5.10.7（precision edits full function semantics）；同步修正相關 source semantic coverage 說明。Commit：`11b1a7efbcc475a7c1dc7d8e7556192cb7f1bc7f`。
- `docs/SOURCE_DECOMPOSITION_PLAN.md`：同步 427/2,938、2,511 uninspected，更新 Hair coverage 和 remaining closure。Commit：`121f4fae294d77ef6eac139088e82388b3a2233b`。
- `docs/SOURCE_LOWER_LAYER_AUDIT.md`：更新 §16 route 與 Hair status。Commit：`4846c7904cceaf69604e2bfd6b86191375dc78f0`。
- `docs/WORK_STATUS.md`：記錄本次續查 live HEAD、source coverage、remaining work 和 gate；Commit：`d5f00f1c045891829d753f6834eb70131644beda`。
- `docs/WORK_LOG.md`：記錄本批 pinned source、semantic coverage、test limits 和後續工作。
- `docs/LAST_WORK_REPORT.md`：更新為本批交接報告。

## Remaining work / gate

- Humanoit SD-0 仍有 2,511/2,938 blobs 未完成內容核查；本批 AnyHair upstream research 不計入 Humanoit inventory，不能減少此缺口。
- Hair remains PARTIAL：`precision_edits.cpp` 和 `precision_postpass.cpp` 的 in-file bodies 已逐項語義檢查，但外部 helper/caller、`geodesic_and_clumps.cpp`、`strand_rooting.cpp`、`strand_root_fitting.cpp`、`facial_hair.cpp`、C/WASM/Cards consumers、SIMD/scalar parity、thread/allocation/error/overflow/resource lifetime 仍未閉合。
- Humanoit Hair 的所有 panels/edit operations、portrait/game/export、persistent schema readers/writers/migrations、shader/material/pass/D3D transfer、worker/session failure/late-result 和獨立幾何/外觀/GPU oracles 仍待研究。
- 沒有修改 Humanoit source，沒有建立 Numanoit production C11/HLSL/Win32/D3D/runtime/build/test code；`SOURCE_DECOMPOSITION_PLAN.md §8` global gate 仍 CLOSED。

## Next order

1. 依 `SOURCE_DECOMPOSITION_PLAN.md §6` 優先繼續 SD-0 bounded batches，完成 Humanoit 剩餘 2,511 blobs 的實際內容、semantic role、feature/caller/test/asset/license mapping。
2. 依序完成 SD-1 async/event/callback and failure paths，以及 SD-8 format writers/readers/migrations。
3. 後續 Hair work 先依 upstream call graph 閉合 `geodesic_and_clumps.cpp`、`strand_rooting.cpp`、`strand_root_fitting.cpp`、`facial_hair.cpp` 和所有 direct/indirect API consumers；再補獨立 numeric/GPU oracles。
4. 只有 SD-0～SD-11 及 §8 的 readiness evidence 全部通過後，才開始 Numanoit production implementation。

### 2026-12-29 continued — tailored Clothing backend to NeDO primitives

Source baseline: Humanoit 1.4.0 at b802c2a8429c640fa871c23e3491e76a5778f9f4; Numanoit task-start live main HEAD: 03d1b1a0c0b17df7e0805659e7915606ae75348b.

Completed a bounded source batch for the separate Humanoit /api/clothing/bake path. Full-read and SHA/size-verified 19 previously unverified Humanoit blobs: 11 runtime files under src/clothing, tests/clothing/tailored.test.mjs, and seven scripts/cloth-bake files. Inventory is now 446/2,938 blobs CONTENT_VERIFIED, 2,492 NOT_READ_IN_CENSUS, and 159/159 directory objects TREE_TYPE_VERIFIED. Exact paths, SHAs, sizes and per-file read evidence are in SOURCE_FILE_INVENTORY.csv; semantic audit is in source-audit/HAIR_CLOTHING_AUDIT.md §16.2.3.

The traced route distinguishes the workspace and fitted-render owner from the asynchronous rest/bake queue, process service and Python solver. createTailored is a closure factory; the bind path uses a sparse eight-corner body lattice and trilinear interpolation, while the project-facing drape cache uses Int16 quantization and is explicitly not reusable under Numanoit's no-quantization/no-compression rule. The solver creates a low-resolution panel proxy, transfers displacements back to the render mesh, and uses a C++17 Body BVH for nearest/crossing queries.

The external NeDO caller is pinned to Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720. The tailored path creates flat ClothModel arrays, then uses NedoSolver prediction, self-contact candidate detection, DAT projection, material/contact gradients and learned graph-optimizer iterations. NumPy reference algorithms were read; selected C99 functions in nedo_core.c were traced to Morton-BVH VT/EE detection, scalar DAT clipping and graph-network forward. This is selected-interface evidence only, not a full NeDO translation-unit or ABI audit. Body collision implementation is separate C++17, not C11-ready. The optional Apple MLX branch replaces learned inference while retaining CPU/native contact and physics; it is not a full Metal cloth solver.

Pullover motion was also read through knit_motion.py and pullover.py: 50 samples at 10 Hz, 120 Hz solver substeps, index-defined seam connectivity, Bernstein-based swept-fold risk detection, seam-shared bounded corrections and one-way lower-garment support contacts. Third-party license files/notices were read: NeDO-Blender GPL-3.0-or-later, NeDO-Metal Apache-2.0; model/weights/upstream notices require separate rights review before any reuse.

tests/clothing/tailored.test.mjs was read but not executed. No tests, builds, Python probes, solver jobs, GPU readbacks, numerical parity runs or benchmarks were executed. No Humanoit source was modified. No Numanoit production C11/HLSL/Win32/D3D/runtime/build/test implementation was created. SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED. Clothing remains INITIAL SAMPLE; other callers, full NeDO C99 translation-unit/ABI closure, worker failures/races, persistence migrations, renderer/materials, rights and independent numerical oracles remain open.
