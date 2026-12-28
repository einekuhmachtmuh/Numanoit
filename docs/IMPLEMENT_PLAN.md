# Numanoit 原生移植計畫

文件職責：定義目標、範圍、架構、實作順序與驗收 gates；不保存逐次 source-change 日誌或最新測試數字。原始依賴與 browser I/O 研究以 TRANSLATE.md 為準；函式／resource contract 以 IMPLEMENT_DETAIL.md 為準；目前狀態以 WORK_STATUS.md 為準。

目標平台：Windows x64、Win32 API、Direct3D 11.1 Feature Level 11_1、HLSL SM5.0。Build host：MSYS2 UCRT64 GCC。Runtime language：C11。

## 1. 目的與驗收定義

Numanoit 將 Humanoit 1.4.0 的核准功能以純 C 建立為獨立 Windows application。移植目標是有可檢驗的資料／行為契約，不是逐行轉寫 JavaScript，也不要求重現 Three.js 物件模型。

驗收分成互相獨立、不可互相冒充的軌道：

1. **Platform acceptance**：Win32 lifecycle、DPI、input、file dialogs、filesystem、error handling、shutdown。
2. **Graphics acceptance**：D3D11.1 device／context1、FL 11_1、swap chain、resource ownership、shader ABI、resize/device loss。
3. **Geometry/numerical acceptance**：mesh topology、transform、morph、skin、BVH、fit、IK、cloth／hair solver 與 finite/range invariants。
4. **Data compatibility**：.humanoit archive、GLB 2.0、OBJ、skeleton/animation subset、assets、migration、round trip。
5. **Visual acceptance**：固定 asset、camera、lighting、viewport、color space、render settings 下比較 image and geometry diagnostics。
6. **Interaction acceptance**：camera, selection, picking, edit controls, drag, undo/redo, save/load workflow。
7. **Performance acceptance**：相同硬體／driver／scene／input 下量測 CPU、GPU、memory、upload、synchronization 和 frame time。
8. **Standalone release**：PE imports 不含 MSYS2/Cygwin runtime；無 MSYS2 環境下冷啟動、讀取 assets、保存 project、shutdown。
9. **License/security acceptance**：每個隨附 asset／library 有來源、授權、notice；外部資料經大小、路徑、schema、hash 與內容驗證。

一項功能只有在對應 gate 全部通過後，才能標示完成。Render pass 成功不代表整個 editor feature 完成；一個畫面相似也不代表資料或數值相容。

## 2. 權威來源與衝突處理

1. 使用者固定的純 C／Win32／D3D11.1／UCRT64／standalone 要求及本計畫。
2. TRANSLATE.md：Humanoit source、package、browser I/O、services、license 與尚待查核項目。
3. 已核准的功能契約、資料格式、native test fixtures 與本 branch source。
4. Microsoft 官方 Win32／D3D11.1 API 文件及 library upstream documentation/source。
5. Humanoit pinned source snapshot：只證明 legacy code 的實際行為，不自動成為新架構或物理模型的規範。
6. Silk native-d3d11-stable-0.0 branch：只作為純 C、Win32、D3D11.1、UCRT64 build、PE audit、documentation workflow 與 optimization guide 的參考。
7. 第三方 models、weights、textures、fonts、WASM、private data、package downloads：依各自 publisher/license terms，而不是由 Humanoit MIT code license 推定。

與 Humanoit 不同的設計應記錄為「platform replacement」、「architecture change」、「algorithm change」、「format migration」或「feature exclusion」，並提供原因、風險及測試。不得把重寫的算法描述為 Humanoit 原有實作。

## 3. 固定功能範圍與排除項

### 3.1 核心 native foundation

- Win32 window/message lifecycle、DPI、pointer/keyboard input、file dialogs。
- D3D11.1 renderer、camera、mesh/texture/material、depth/blend/rasterizer states、shader loading。
- C math、mesh storage、geometry processing、BVH、resource lifetime。
- QPC timing、CPU job system、logging、error propagation。
- Safe project file I/O、SHA-256、archive validation、atomic save。
- GLB 2.0／OBJ subset import/export，固定 test fixtures。

### 3.2 功能分層

- **First native milestone**：Win32/D3D11.1、C mesh/data、以 source algorithms 重建的 native body-shaping baseline（使用 Numanoit 自有 procedural/synthetic model profile）、camera/picking、minimal project state、GLB/OBJ subset。
- **Long-term required core (deferred after first milestone)**：Hair grooming authoring；Clothing 2D pattern/panel/seam/sewing authoring。兩者必須在資料 schema、asset id、undo/redo transaction 和 geometry ownership 設計中預留，不得縮減成 static-only optional feature。
- **Later character detail**：完整 Face/portrait、skin/eyes/material layers、advanced facial corrective、extremities。
- **Later rig and motion**：skeleton、skin weights、IK、pose、animation import/export；基本 body pose 與完整 rig authoring 分開驗收。
- **Later simulation**：native C cloth solver、hair dynamics、contact/drape；CPU reference 先行，D3D compute 後評估。
- **Optional integration**：MediaPipe auto-align、cloud provider APIs、voice、Companion、MCP、NeDO/Python/CUDA tools、publisher package installer。

完整純 C parity 的界線：遠端 provider API 可透過 native HTTP/TLS client 呼叫；本機核心演算法、服務與協定實作必須是 C。若仍以 Node/Python/Blender/WASM interpreter subprocess 提供功能，該項只能列為 optional external integration，不能標示為完整純 C port。

### 3.3 Feature scope decision gate

使用者已於 2026-12-28 明確核准 [FEATURE_SCOPE_OPTIONS.md](FEATURE_SCOPE_OPTIONS.md) 的 Option B，故產品範圍不再等待 A/B/C 決策。

- Hair grooming 與 Clothing pattern/sewing 是長期必要核心功能；實作排在第一個可驗證 body/editor milestone 之後。Phase 0 起必須保留 groom/strand 與 pattern/panel/seam/sewing graph 的資料擴充設計。
- 第一 milestone 聚焦 Win32/D3D11.1、C geometry/data、基礎 body/editor、project state 與 GLB/OBJ subset。
- 仍獨立待決：Momentum-derived body behavior 的首發 feature subset、Epic project import、.humanoit compatibility、GLB/OBJ extension subset、Hair/Clothing solver detail、Rig/Animation parity。MHR model assets 不屬於本專案預設資料路徑。
- Source-level 底層演算法與套件分析見 [SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。候選 library 未經 UCRT64 build/test 前，不列為已選 dependency。
- MHR 移植採 source-code algorithm reimplementation，不取得 MHR model data；以 Numanoit 自有 procedural/synthetic profile 測試通用演算法。沒有 MHR mesh/weights/trained correctives 時，不宣稱 MHR model parity。

### 3.4 Initial release exclusion

除非有獨立批准與 license/security gate，初期不實作：
- Cloud API keys/provider workflows、voice generation、MCP automation、Companion server。
- MediaPipe face/pose detection 與其模型。
- SAFE-Hair、private DNA、restricted/publisher-gated models、distribution-pending textile data。
- Python/Blender/CUDA/NeDO runtime dependency。
- 完整 FBX support；只支援明確定義的 import subset 或使用外部 conversion。
- 與核心編輯器無關的原始 web landing page、commerce、web telemetry、web-only integration。

排除不代表永遠不支援；只代表不得阻擋第一個可驗證 native renderer/editor baseline。

## 4. 建議架構

分成 platform、application、scene/data、geometry/simulation、renderer/resources、diagnostics/build 六個責任群組。分層依資料 owner 和 dependencies 劃分，不為層數而拆分。

| Layer | Proposed source groups | Owns |
|---|---|---|
| Platform | win32_app, win32_dialog, win32_file, win32_thread, win32_crypto, win32_time | HWND、OS handles、file handles、threads、system calls |
| Application | app, editor_state, commands, panels, project_controller | UI state、commands、user workflows |
| Data | project, archive, gltf, obj, asset_library, settings | serialized data、schema、migration、assets |
| Geometry | math, mesh, bvh, morph, skin, rig, fit | CPU arrays、algorithm state、derived geometry |
| Simulation | jobs, cloth, hair, motion | solver state、fixed-step clock、worker tasks |
| Renderer | renderer_d3d11, renderer_resources, renderer_draw, shader_manifest | D3D device/context/resources、draw packets、GPU queries |
| Diagnostics | log, profiler, test fixtures, PE audit | logs、timing samples、acceptance evidence |

資料流原則：Input → Application command → CPU model update → derived geometry/material data → upload staging → renderer-owned D3D11 submission → Present。Simulation worker 不可直接操作 renderer immediate context。

## 5. Implementation phases and gates

以下順序是 Option B 的核准執行順序。Phase 1–6 組成第一個 body/editor milestone；Hair grooming 和 Clothing pattern/sewing 在 Phase 8 開始正式 authoring implementation，並且仍是必要交付項。

### Phase 0 — Source behavior extraction and native contract

Deliverables:
- 記錄已核准 Option B；Hair grooming 與 Clothing pattern/sewing 是 required-later，不得降為 optional。
- 依 NATIVE_REIMPLEMENTATION_PLAN.md 建立 Humanoit MHR/Momentum consumers inventory；依 MHR_SOURCE_TRACE_PLAN.md 分清 MHR pure-Torch、PyMomentum-backed MHR、Momentum C++ 和 Humanoit JS evaluator。
- 追溯每個需要保留的 consumer 至 scalar/vector/matrix、sparse accumulation、TRS、FK、pose features、corrective network、LBS、normal、topology、sculpt/fairing 和 application integration primitives。
- 以 source-diff table 明示 rotation order、root handling、FK schedule、coordinate axes、units、precision、influence count、normal transform 等差異；將不能從 source 證明的部分標 UNKNOWN。
- 定義自有 versioned model-profile data contract；MHR archive、NPZ、FBX、FMR1 與 private model assets 均不是輸入格式或 gate。
- 建立自有 synthetic fixtures 和 Numanoit procedural profile；保留 source code provenance 與 license ledger。
- 決定 .humanoit compatibility、Epic project import、GLB/OBJ subset 等獨立格式／產品範圍；不把這些決策與 MHR asset acquisition 綁定。
- 保留 groom/strand、pattern/panel/seam/sewing graph 及 rig/animation 可版本化的 schema extension points。
- Win32 shell、D3D11.1 static renderer、C math/mesh、parameter/transform/FK kernels 和 synthetic tests 可按資料契約先行。

Gate:
- SOURCE-TRACE-READY：每個納入首發的 MHR-derived consumer 有 source entry point、call path、輸入/輸出、kernel owner、未解語意和 native replacement decision。
- Core mathematical conventions 有單元 fixtures；未解 rotation/FK/root/normal 等差異不得被默認。
- 每個第一 milestone data/API contract 定義 count、layout、owner、lifetime、error、cleanup、precision 和 tests。
- 無必需的 Node/Python/JS/WASM/PyTorch/PyMomentum/Triton runtime path。
- 不下載、不提交、不打包 MHR model assets；不建立 FMR1/NPZ/FBX parser 作為 Numanoit target。

### Phase 1 — Win32 shell and diagnostics

Deliverables:
- C11 WinMain、DPI-aware HWND、message pump、WM_SIZE/WM_DPICHANGED/input/focus/capture lifecycle。
- QPC timing、bounded logging、caller-owned error record、NmResult、partial-init-safe cleanup。
- build.sh debug/release mode；NM_DEBUG compile-time switch 僅控制 assertion/debug logs/diagnostic labels，不控制 runtime input validation。
- IFileOpenDialog/IFileSaveDialog wrapper、LocalAppData path provider、memory/handle ownership utilities。

Gate:
- Debug/Release builds；window create/resize/focus/minimize/restore/close tests。
- Repeated init/failure/destroy tests show no leaked handles.
- Release retains the same input validation and error cleanup behavior as Debug.
- No long-running work inside WndProc.

### Phase 2 — D3D11.1 static-mesh renderer

Deliverables:
- D3D11 device FL 11_1、ID3D11Device1/context1、DXGI swap chain、RTV/DSV、resize/device-removal handling。
- One static indexed mesh, one SM5.0 VS/PS pair, input layout, constant buffers, depth/rasterizer states, camera and present.
- Explicit draw packets; no general-purpose Three.js-style scene graph or class hierarchy.
- Offline CSO compilation and versioned shader manifest.

Gate:
- Device creation reports exact adapter/driver/actual FL; no silent FL downgrade.
- Shader C/HLSL layout and reflection checks pass.
- Resize, partial initialization and shutdown release resources in dependency-safe order.
- PE imports do not include D3DCompiler or MSYS2/Cygwin runtime DLLs.

### Phase 3 — C math, mesh and binary-data foundation

Deliverables:
- Vectors/quaternions/matrices/bounds/finite-safe normalization; mesh positions/normals/UV/index/attribute descriptors.
- Welded topology ↔ UV-split render topology mapping; weighted normals, bounds, explicit dirty generations.
- yyjson/zlib/cgltf remain candidates until their source is pinned, licensed, built and tested. Implement only wrappers actually needed.
- 自有 model-profile / project-data readers 應與 project ZIP parser 分開；不實作 MHR NPZ 或 Humanoit FMR1 parser。
- Ray/triangle reference path; BVH build/refit/query as a later sub-slice if the first editor's selection requires it.

Gate:
- Deterministic fixtures cover valid/invalid arrays, overflow, alignment, mesh topology, normals, transforms and quantization.
- All parser checks run in Debug and Release.
- No MHR model asset is required for these tests.

### Phase 4 — Native body evaluation baseline

Deliverables:
- 自有 model profile 的 dense/CSR parameter map、base mesh、morph/shape data、rig hierarchy、skin influences 和 optional corrective data；不讀取或轉換 MHR assets。
- General-purpose blend-shape accumulation、local transform、validated parent-order FK、pose features、generic sparse/ReLU corrective layer、inverse-bind palette、variable-influence LBS。
- Humanoit-derived body controls、bind-space sculpt、regions、forefoot/lip correction、crease fairing、height/floor normalization、normals 和 canonical-to-render topology expansion；每項是獨立 kernel。
- Preallocated solver workspace 和 canonical C numerical reference；renderer 只消費結果 arrays。
- 第一版 model profile 使用自有 procedural/synthetic geometry；其 profile ID、資料來源、dimensions、units、license 和 intended use 都需明確記錄。

Gate:
- 每個 math/geometry stage 有手算或 deterministic synthetic unit tests，並有 end-to-end native profile fixture。
- Parent hierarchy、rotation order、quaternion convention、scale、inverse bind、skin influence semantics、normal transform 和 floating precision 都通過明確 fixtures。
- No MHR model assets or FMR1 input are needed, downloaded, committed or packaged.
- 只能宣稱 synthetic/procedural native profile tests；MHR real-model vertex/visual parity 在 no-asset direction 下 OUT OF SCOPE。
- C output 必須有限、可重複且符合各 kernel 的 tolerance；GPU rendering 不取代 CPU correctness reference。

### Phase 5 — Project persistence and interchange

Deliverables:
- Versioned Numanoit project model, safe file I/O, SHA-256 via Windows CNG, atomic save/reopen.
- Strict ZIP32/DEFLATE layer for the selected project subset; .humanoit read-only importer only after the user-approved compatibility contract and fixture inventory.
- GLB 2.0/OBJ subset import/export. cgltf is import candidate; writer is separately implemented and validated.
- Content-addressed asset store; Hair/Clothing data schema slots remain versionable even before their authoring UI exists.

Gate:
- Malformed archive, traversal, duplicate, CRC, decompression ratio/size, hash, schema-version and partial-save tests.
- GLB independent-validator and round-trip tests for every supported primitive/attribute.
- Unsupported fields/extensions return explicit errors; no silent data loss.

### Phase 6 — First Body/Face editor milestone

Deliverables:
- Minimal native editor state/command model with basic body controls and static head/body display.
- Parameter controls invoke C solver; mesh changes become renderer upload ranges; camera, selection/picking, material baseline.
- Save/reopen supported native project state; licensed or synthetic baseline asset only.
- Basic pose preview may be included, but does not imply complete Rig/Animation authoring.

Gate:
- Win32 → command → solver → mesh → D3D draw → save/reopen vertical path passes.
- Geometry numeric and visual fixtures pass.
- Clean offline start; no browser/Node/Python/WASM runtime.

### Phase 7 — Face, skin and character appearance

Deliverables:
- Detailed face/eyes/skin maps/portrait and appearance material layers after source/data formats are mapped.
- HLSL SM5.0 pass inventory by material, input/output, resource slots, blend/depth/rasterizer state.
- WIC or selected licensed C image library; SSS only after baseline correctness.

Gate:
- Fixed geometry/material/lighting/colour-space reference scenes.
- Every bundled texture/model/font has asset provenance and redistribution clearance.

### Phase 8 — Required Hair grooming and Clothing pattern/sewing authoring

This phase is **required core scope**, not optional. Hair and Clothing may be implemented as independently testable sub-slices, but neither may be deleted from the roadmap.

Deliverables:
- Hair: groom/strand/lock data model, stable ids, selection and brush operations, curve/strand geometry, preview rendering, save/load/export.
- Clothing: 2D pattern/panel model, seam graph and sewing constraints, pattern edits/transactions, garment mesh generation, static fit/contact data.
- Project schema versioning, undo/redo transaction model and geometry/material linkage for both domains.
- Keep imported static hair/garment display separate from authored groom/pattern/sewing capability.

Gate:
- Hair strand/lock invariants, deterministic editing, round-trip and rendering fixtures.
- Pattern topology, seam endpoints/edge orientation, sewing pair validity, panel triangulation and project round-trip fixtures.
- One workflow cannot be marked complete merely because a static asset can be displayed.

### Phase 9 — Native C cloth and hair dynamics

Deliverables:
- CPU reference solvers with fixed timestep, documented units/integration/constraints/contact and deterministic state.
- Hair dynamics, cloth drape and fitting; only later evaluate D3D11.1 compute-shader passes.
- External AnyHair/NeDO/Python/Blender/WASM processes remain excluded from pure-C completion.

Gate:
- Numerical stability/convergence/contact regression across step size, mesh density and test conditions.
- CPU/GPU tolerance and benchmark evidence before acceleration claim.

### Phase 10 — Rig, pose and animation

Deliverables:
- Full skeleton/skin authoring, IK/contact, clip and animation curve editing/import/export.
- GLB skin/animation round-trip; FBX only for a named, tested subset.
- Keep solver model data and render palette upload separate.

Gate:
- Hierarchy, matrix convention, weights, animation interpolation and per-frame deformation tests.
- Export/re-import with independent viewer.

### Phase 11 — Optional integrations

Each feature receives a separate design/decision:
- Face/pose model inference and Auto Align.
- External hair conversion, cloth bake, speech and external tools.
- HTTP package download/signature/hash/license.
- MCP/local IPC/automation.

Gate:
- Threat model, permissions, data disclosure, update/rollback and uninstall tests.
- Optional service failure cannot corrupt editor/project data.
- No background service starts without explicit user action.

### Phase 12 — Optimization and standalone release

Deliverables:
- CPU/GPU profiler, memory/IO telemetry for local diagnostics and regression baseline.
- D3D11.1 optimization slices selected from measured bottlenecks.
- Release packaging, asset manifest, notices, PE audit and clean Windows VM test.

Gate:
- Same workload benchmark before/after; performance claims limited to measured system.
- Debug and Release test suites pass.
- Every PE import is reviewed; no MSYS2/Cygwin DLL.
- Clean Windows VM with no MSYS2, source checkout, Node, Python or development server launches and uses shipped features.
- Release archive contains only approved runtime files and licenses.

## 6. Optimization selection policy

Optimization is chosen by measured bottleneck, not API novelty. For each candidate:
1. record baseline scope, hardware, driver, scene, viewport, input and quality settings;
2. state correctness invariants and expected affected data;
3. design a minimal change and test;
4. recursively inspect call sites, resource ownership, ABI, shader bindings and cleanup;
5. measure build and runtime; compare distribution, not one frame;
6. reject or revert if no meaningful gain or if quality/correctness regresses.

D3D11.1 features are capability-gated. No-overwrite maps, constant-buffer range binding, discard, compute, UAVs, query rings and reduced precision are not unconditional optimization flags.

## 7. Completion state vocabulary

- PROPOSED：文件設計，沒有 source。
- IMPLEMENTED：有 source，但尚未完成 required tests。
- BUILD-PASS：指定環境 build success。
- TEST-PASS：指定 test suite success。
- RUNTIME-PASS：指定 Windows/driver/hardware runtime test success。
- ACCEPTED：該 phase 完整 acceptance gate 通過。
- BLOCKED：缺少授權、輸入、工具或可驗證證據。
- DEFERRED：明確延後，非已實作。

不得把 BUILD-PASS 等同 TEST-PASS、RUNTIME-PASS 或 ACCEPTED。
