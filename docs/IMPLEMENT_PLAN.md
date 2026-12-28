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

- **Core geometry/editor**：body/head geometry、shape parameters、morph、surface fitting、picking、camera、material baseline。
- **Character detail**：skin、eyes、face、extremities、portrait、hair.
- **Garment**：wardrobe、pattern/sewing、fit、skirt、cloth and textile appearance.
- **Rig and motion**：skeleton、skin weights、IK、pose、animation import/export.
- **Optional integration**：MediaPipe auto-align、cloud provider APIs、voice、Companion、MCP、NeDO/Python/CUDA tools、publisher package installer。

完整純 C parity 的界線：遠端 provider API 可透過 native HTTP/TLS client 呼叫；本機核心演算法、服務與協定實作必須是 C。若仍以 Node/Python/Blender/WASM interpreter subprocess 提供功能，該項只能列為 optional external integration，不能標示為完整純 C port。

### 3.3 Feature scope decision gate

最終產品範圍由 [FEATURE_SCOPE_OPTIONS.md](FEATURE_SCOPE_OPTIONS.md) 列出的 Option A/B/C 及單項決策共同決定。這些選項目前皆為 proposal，尚未視為使用者批准。

- P0 必須凍結：Hair grooming 是否屬於第一個產品 milestone、Clothing pattern/sewing 是否屬於第一個產品 milestone、cloth solver 時程、Rig/Animation parity、.humanoit compatibility level、base character asset acquisition/distribution policy。
- 不需要等待範圍決策即可先完成：source inventory、license/provenance audit、synthetic fixtures、格式文件與 API research。
- 未選定產品範圍前，不應大規模建立 renderer feature modules、hair/cloth solver 或 project schema，以免在尚未決定的功能上形成架構負擔。
- 建議工程策略為 Option B：先建立可用 native character editor，保留 Hair/Clothing 長期擴充邊界；browser hosting、Companion/MCP、AI Wizard/cloud providers、voice、SAFE-Hair 與研究型 anatomy UI 暫不納入。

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

### Phase 0 — Source/data contract freeze

Deliverables:
- 與使用者確認 FEATURE_SCOPE_OPTIONS.md 中的產品範圍與單項決策；未決項目維持 UNKNOWN，不得默認採用最大 scope。
- 完成 dependency closure（package.json + package-lock）、import/call-site index、Web API usage index。
- 完成 initial feature scope，license/provenance register。
- 對 .humanoit、GLB、OBJ、rig/animation、asset hash、project library 建立 format notes。
- 設定 synthetic fixtures，不引用未核准 assets。

Gate:
- 所有第一階段功能有具體輸入／輸出／錯誤契約。
- 不存在未註明的 mandatory Node/Python/JS/WASM runtime dependency。
- 每個隨附 fixture 均可再散布。

### Phase 1 — Win32 shell

Deliverables:
- WinMain、DPI-aware window、message pump、WM_SIZE/WM_DPICHANGED、input/focus/capture lifecycle。
- QPC timing、logging、error reporting、clean shutdown。
- IFileOpenDialog／IFileSaveDialog wrapper；LocalAppData path provider。
- Memory/handle ownership utilities。

Gate:
- Debug/Release builds；window create/resize/focus/minimize/restore/close tests。
- No leaked handles in repeated create/destroy tests.
- No long-running work inside WndProc.

### Phase 2 — D3D11.1 baseline

Deliverables:
- D3D11 device FL 11_1、ID3D11Device1/context1 query、DXGI swap chain、RTV/DSV。
- ResizeBuffers lifecycle、viewport、clear/present、device-removal handling。
- SM5.0 VS/PS；offline CSO compiler tool。
- Basic static indexed mesh、camera、depth, culling, texture/sampler、simple lighting。

Gate:
- Device creation reports exact adapter/feature level/driver.
- Shader manifest and C/HLSL layout tests pass.
- D3D objects release cleanly on resize/shutdown.
- PE import audit: app does not import D3DCompiler or MSYS2 runtime DLLs.

### Phase 3 — C data and geometry foundation

Deliverables:
- Explicit mesh/attribute/index format、vectors/matrices/quaternions、bounds、normal/tangent pipeline。
- Ray/triangle and BVH build/refit/query.
- Morph target and skinning CPU reference.
- Geometry invariant tests and deterministic fixtures.

Gate:
- Fixed golden inputs match expected numeric outputs within defined tolerances.
- BVH and brute-force queries agree on nearest hit, tie cases and degenerates.
- Transform/normal/skin tests cover scale, handedness, coordinate conversion and finite values.

### Phase 4 — Project/storage foundation

Deliverables:
- Safe ZIP/DEFLATE reader/writer, .humanoit read-only importer.
- Project schema versioning, assets SHA-256, content-addressed storage, atomic save.
- GLB 2.0 and OBJ parser/writer subset; unsupported feature report.
- File dialogs, recent projects, autosave/recovery.

Gate:
- Malformed archive rejection, traversal/zip-bomb/duplicate/path tests.
- Synthetic project round-trip and hash verification.
- Failure during save leaves previous valid project intact.
- GLB reader/writer round-trip through independent validator/viewer.

### Phase 5 — Core character/editor slice

Deliverables:
- One baseline body/head asset that is license-cleared or synthetic.
- Shape controls and morph/deformation pipeline.
- D3D material/lighting/shadow baseline.
- Picking, selection, camera and save/load.
- Native parameter panels with stable command/state model.

Gate:
- Fixed scene screenshots and numerical geometry checks.
- UI/input regression; repeated project save/load.
- No access to web/DOM/Node APIs; offline startup.

### Phase 6 — Face, skin and appearance

Deliverables:
- Head/face geometry, eyes, skin maps, material layers, lighting/SSS approximation where justified.
- Texture decode and asset pipeline using WIC or licensed C library.
- Hair and face feature slices, each separately gated.

Gate:
- Fixed material/image reference scenes.
- Numeric checks for texture coordinates, normals, color-space and alpha.
- License check for every bundled map/font/model.

### Phase 7 — Garment, hair and simulation

Deliverables:
- Garment mesh/pattern/seam model; fit and surface contact.
- Hair curve/groom representation and strand/tube/card rendering.
- Cloth/hair CPU solver baseline; fixed timestep, contacts and deterministic regression.
- Selected compute-shader acceleration only after CPU reference.

Gate:
- Solver numerical tests independent of renderer.
- CPU/GPU result tolerances documented.
- Stability/convergence tests across step size, mesh density and contact conditions.
- Performance report with baseline and post-change data.

### Phase 8 — Rig, pose and animation

Deliverables:
- Skeleton, bone mapping, skin weights, morphs, transforms, IK and animation curves.
- GLB skin/animation roundtrip; external FBX only if subset defined.

Gate:
- Bone hierarchy and matrix convention tests.
- Per-frame deformation parity against approved fixture.
- Export re-import and independent viewer validation.

### Phase 9 — Optional integrations

Each feature receives a separate design/decision:
- Face/pose model inference.
- Native hair solver or optional process adapter.
- Cloth bake, speech and external tools.
- HTTP package download, signature/hash and license terms.
- MCP and local IPC protocol.

Gate:
- Threat model, permission boundaries, data disclosure, update/rollback and uninstall tests.
- Optional service failure cannot corrupt editor/project data.
- No background service starts without explicit user action.

### Phase 10 — Optimization and standalone release

Deliverables:
- CPU/GPU profiler, memory/IO telemetry for local diagnostics, regression baseline.
- D3D11.1 optimization slices selected from measurements.
- Release packaging, asset manifest, notices, PE audit.

Gate:
- Same workload benchmark before/after; performance claims limited to measured hardware/software.
- Debug and Release test suites pass.
- All PE imports reviewed; no MSYS2/Cygwin DLL.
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
