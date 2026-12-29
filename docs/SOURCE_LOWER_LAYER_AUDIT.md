# Humanoit 第一階段核心功能：底層 source audit

文件狀態：**Humanoit 下游 source-level design audit；不是已移植程式碼，也不是 build/test 結果。Meta MHR/PyMomentum 上游追溯方法另見 [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md)。**

查核基準：
- Humanoit 1.4.0：commit b802c2a8429c640fa871c23e3491e76a5778f9f4（2026-12-27）。
- Numanoit：main；本輪開始時 HEAD a726d4dab7c8f1f0dfeb763206438c61d35aa751。
- 第三方 source 版本與 commit 見第 8 節；只將已讀取的內容當成證據，不以 package 名稱推定行為。

## 1. 已核准的產品範圍

使用者已選定 Option B：先建立可運作的 native character editor，逐階段完成平台、rendering、基礎 body/face、project persistence 與 interchange。以下兩項是**長期必要核心功能**，不是刪除或 optional：

- Hair grooming：保留 authored groom／lock、strand shaping/editing、材質與輸出工作流；移植順序排在第一個可驗證 body/editor milestone 之後。
- Clothing pattern/sewing：保留 2D pattern、panel、seam 與 sewing 關係；移植順序排在第一個可驗證 body/editor milestone 之後。

延後只表示 phase order，不代表降低最終產品範圍。後續 cloth drape/native solver、advanced hair dynamics、Rig/Animation parity 另設驗收 gate。SAFE-Hair photo generation、MediaPipe inference、NeDO/Blender/PyTorch/CUDA、Companion、MCP、voice、cloud provider 和 research-only anatomy tools 仍是可分離的外圍系統，不因上述核心承諾而自動納入。

Option B 第一個可驗證 slice 應以一條最小端到端資料路徑為目標：

1. Win32 建立視窗、輸入與診斷／錯誤路徑。
2. D3D11.1 FL 11_1 建立 swap chain，繪製 deterministic static indexed mesh。
3. C mesh/data core 能載入自製 synthetic fixture、算 bounds/normals，並將資料送至 renderer。
4. 基礎 body model slice 以 Numanoit 自有 procedural/synthetic profile 產生 deterministic geometry；不取得 MHR assets，**不得宣稱與 Humanoit/MHR model parity**。
5. 對應的最小 project state 能 save/reopen；其 .humanoit compatibility level 仍須獨立決策。

這個順序刻意先建立平台和靜態 mesh，再接 CPU body solver。不要用一個大型 UI/scene framework 把 renderer、data model、solver 綁在一起。

## 2. Source call graph：從 editor 入口追到底層演算法

### 2.1 Momentum 路徑

Humanoit 有不同 body engine，不是單一模型路徑。這一輪選作研究基準的是可在 repository 內找到演算法 source 的 Momentum path：

- src/app/editor.js
- src/app/runtime.js：engineFor/stateFor/bindRuntime
- src/app/models.js：getEngine/calculate/evaluate
- src/body/index.js：loadBody/createBody
- src/body/archive.js：readArchive/unpack
- src/body/rig.js：createRig
- src/body/parameters.js、shape.js、regions.js、creases.js、forefoot.js
- src/studio/figure.js：createFigure/update
- src/studio/stage.js：createStage/update/render
- 最後接原本的 Three.js WebGLRenderer。

主要 source：
- [app/models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [app/runtime.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/runtime.js)
- [body/index.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js)
- [body/archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)
- [studio/figure.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/figure.js)
- [studio/stage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/stage.js)

### 2.2 Epic path 不可混入 Momentum path

src/app/models.js 的 getEngine('epic') 會呼叫 loadEpic({native:false})，並載入 Epic presets / Athletic body；其模型 identity、face、skin、fitting、character packages 有獨立資料格式和授權條件。Momentum 則透過 src/body/index.js 的 loadBody 載入 MHR-derived body archive。

兩者的關係只能在 app-level interface 作 feature selection，不能把 Epic 的 character/arrays.js、character/bind.js、character/student.js decoder 和 Momentum 的 body/archive.js、body/rig.js 當成同一套 FMR decoder。Epic character binary component 有自己的 header、affine rig、student predictor、face/fitting patches；Momentum FMR 是另一種 pack layout。

因此，本文件所寫的第一個 body solver slice 明確以 Momentum source 作演算法基線。它不等於 Epic high-detail Face creator 的完整移植。Momentum mesh 包含頭部幾何，且 rig API 有 optional expression inputs；但目前 app path 是否向一般 Body/Face UI 暴露所有 facial expression channels，仍要沿 UI controls 和實際 package data 另行核對。

## 3. Legacy MHR-derived body data 與演算法順序（僅作 source reference）

### 3.1 FMR1 container 與 array descriptors

src/body/archive.js 和 scripts/body/pack.py 共同顯示 FMR v1 layout：

- .fmr 外層是 gzip stream；解壓後開頭為 8-byte prefix。
- 前 4 bytes 為 ASCII FMR1。JS 以 big-endian getUint32(0) 比較 magic。
- offset 4 是 little-endian uint32 header byte count。
- 後續 header 是 UTF-8 JSON，長度在 packer 中補齊到 4-byte alignment。
- numeric payload 從 8 + headerSize 開始；JSON arrays 每個 descriptor 是 [kind, byteOffset, elementCount]。
- 原始 packer 的類型為 u8/i16/u16/u32/f32；offset 對齊 4-byte。
- archive loader 對格式版本與幾個主要陣列 dimensions 有 hard checks。source 固定檢查 73,639 base vertices、每 vertex 8 weights、147,274 triangles、127 parents、3,000 pose scales、117 shape scales，以及 UV/baseIndex count 關係。

重要 source：
- [archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [pack.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/pack.py)

原始 loader 用 browser DecompressionStream('gzip') 和 typed-array view。Native C 不能把這些 wrapper 照搬；應寫明確 little-endian reader，做 checked-add/multiply、alignment、file-range、element-count、duplicate field、finite-value、schema version 和總解壓大小檢查。不可直接將 untrusted JSON offset cast 成 pointer。先驗證整個 descriptor table，才建立 borrowed span。

**移植方向修正：** FMR1、NPZ 和 private MHR packages 只用於解釋 legacy evaluator 的資料 layout，不是 Numanoit 輸入格式或開發 gate。Numanoit 不下載 MHR assets、不移植 FMR1 parser/packer；以自有 model profile 和 synthetic/procedural data 驗證 kernels。此處描述的固定 dimensions 只適用於被查的 legacy profile。

### 3.2 Mesh topology 與 render seam

src/body/index.js:createBody 把原始 welded base vertices 與 render vertices 分開：

- base shape 以 canonical/welded vertices 儲存；Momentum source 預期 73,639 positions。
- baseIndex 將每個 render vertex 對應至 canonical base vertex；同一位置可因 UV seam 在 render mesh 重複。
- indices 指向 render vertex；weldedIndices 把 triangle corner remap 回 canonical topology。
- solver、skinning 和 normals 應在 welded topology 工作；需要 UV/material tiles 時，才將 attributes expand 到 render topology。
- 原始 MHR weights / joint ids 最多 8 influences；Body solver 每 vertex 累加 8 個 influences。程式另外建 4-influence skin arrays 是給輸出／renderer subset 用，不可為了簡化第一版而在 CPU reference solver 中默默截成 4 個。

### 3.3 Parameter mapping 與 shape basis

src/body/parameters.js 定義使用者參數及正規化。Height 預設 173 cm；其他 slider 的百分值轉成比例（乘 0.01）。configure() 把 body controls 編碼到 204 個 rig parameter channels，並建立 45 個 identity coefficients。這不是每個 slider 都單純對應一個 morph target。

src/body/rig.js 的 packed() 將形變向量按 channel 壓縮：每個 output direction 有 scale；用 offsets/ranges 指出非零的連續 vertex spans；data 以量化值保存。運算時對每個 channel 把 coefficient × scale 乘到 span data 累加至 output。Native 實作要明確定義 signed quantized type、scale、rounding 和 accumulation order，並建立 tolerance，不可假定直接轉 float32 會逐 bit 相同。

src/body/shape.js:sculpt() 是額外的 anatomical bind-space correction：胸／腰／臀、腿長／大腿／膝／小腿／腳弓、上臂／前臂及頸部等控制，按 region mask、bell/smooth profile 與 spline cross-section profile 改變 bind-space geometry。它應是獨立 C module，不塞入 renderer/shader。座標單位與 profile arrays 要保留來源註解與單位。

### 3.4 Joint transforms / forward kinematics

src/body/rig.js 的底層步驟：

1. 以 sparse parameter matrix 累加 rig local channels。
2. 每 joint 有 translation XYZ、rotation Euler XYZ、log2 scale channel；結合 parent、offset 和 prerotation。
3. Euler channels 轉 quaternion，沿 parent-before-child hierarchy 計算 world joint positions、rotations 和 scales。
4. 由 current world transforms 與 inverse bind transforms 建立每 joint 3×4 affine skin palette。
5. 中間 joint/quaternion/affine 計算用 Float64 arrays，再將可輸出的 pose/mesh 存入 Float32 arrays。

這表示 C implementation 應拆為 generic parameter-map、quaternion、skeleton-FK、skin-palette kernels；不要建立一堆 C++-style Joint classes 或每個 vertex 各自 heap object。Parents 順序、根 joint 特例、quaternion normalization、scale composition、inverse-bind convention 和 matrix row/column memory order必須有獨立 fixtures。

### 3.5 Corrective network、skinning 與 surface finish

createRig() 內的運算不是一般 GPU skinning 的等義詞：

- Identity shape blend：45 個 identity coefficients 作用於 packed shape vectors；expression coefficients 可用另一個 offset 起點疊加。
- Pose feature vector：由每個 joint rotation 計算 6 個 rotation-derived features（joint 2 之後），共 750 個 feature values。
- Corrective network：sparse nnRow/nnCol/nnData 先累加到 3,000 個 hidden units，再做 ReLU；hidden output 透過 packed pose vectors 修正 geometry。
- Palette：建立 127 個 3×4 affine matrices。
- Linear blend skinning：每個 canonical vertex 依最多 8 influences 將 transformed position 加權；source 不先 renormalize/截斷至四個 influences。
- Body path 另做 anatomical sculpt、forefoot refinement、lip alignment、crease fairing、height/floor normalization 和 weighted normals。

src/body/creases.js 的 fairing 是在 welded mesh 上預建 crease mask / adjacency，依 pose flex 更新 blend weight，再做 18 次鄰居平均迭代。它不是一般 mesh smoothing 全域效果；若延後這段，必須將該 pose crease behavior 註明為差異。
src/body/forefoot.js 以 bind-space toe axes / Gaussian-like gate 形塑 toe grooves 與 pads；是模型特定 correction，不是 renderer functionality。

Source:
- [parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js)
- [shape.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/shape.js)
- [regions.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/regions.js)
- [creases.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/creases.js)
- [forefoot.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/forefoot.js)

### 3.6 Algorithm execution order for the C body slice

The reference ordering in src/body/index.js:createBody/evaluate should be preserved until golden tests prove a deliberate change:

1. Validate controls and normalize units/ranges.
2. Map controls to rig parameters and identity coefficients.
3. Rebuild/cache identity blend only when identity coefficients change.
4. Apply anatomical bind-space sculpt; apply forefoot refinement and lip alignment where supported.
5. Compute rest-state joint transforms; build skinning palette.
6. If enabled, compute pose features → sparse corrective network → pose corrective geometry.
7. Apply pose joint transforms and skin canonical positions using all 8 source influences.
8. Apply crease fairing when the pose/detail path requests it.
9. Compute ground/floor correction and target stature scale.
10. Compute normals on canonical topology, then expand/duplicate to render topology and update bounds.
11. Publish immutable-for-this-frame CPU result spans to renderer upload layer.

This sequencing is a proposed C translation of inspected source behavior, not a promise that every option/branch has been enumerated. The Epic path, face/portrait, clothing and hair are not folded into this algorithm.

## 4. 剝除 Three.js/OOP 後的 native data flow

Three.js 的 BufferGeometry/BufferAttribute 是一組 index、typed attribute arrays、itemSize/stride、usage/version metadata；Mesh/Group 是 scene object hierarchy；WebGLRenderer 是 WebGL state/resource/submission system。Numanoit 不需要保留這些 class boundary。

Native core 以明確的 contiguous arrays + descriptor structs 表示：

| Proposed C data | Contents | Owner |
|---|---|---|
| NmMeshData | vertex_count、index_count、positions/normals/uv/indices、attribute stride/format、bounds、topology mapping | geometry/feature owner |
| NmBodyProfile | 自有版本化 base mesh、morph/rig/skin spans、semantic joint map 和 model metadata | immutable profile owner |
| NmBodyWorkspace | shape cache、local/world transforms、FK arrays、quaternion/affine palette、features/hidden/corrective scratch | solver instance; preallocated |
| NmBodyState | normalized user controls、pose selection、optional angles/translations、generation counter | application/project state |
| NmDrawPacket | borrowed mesh GPU buffers, material/shader id, transform, index count, draw flags | renderer frame list |
| NmRendererState | device/context/swapchain/RTV/DSV/state/shader/buffer registries | single renderer owner thread |

These are plain C data structures, not objects with methods, vtables, inheritance, RTTI or implicit lifecycle. Functions are module-level nm_<module>_<verb>(); ownership and mutability are explicit. Use scratch arenas/workspaces rather than per-frame heap allocations. A geometry result may be borrowed until the next solver call; if UI/worker lifetime exceeds that point, explicitly copy or transfer ownership.

Suggested pipeline:

Win32 input → command/state update → C solver arrays → mesh dirty generation → upload queue → renderer-owned D3D11 immediate context → Present

CPU workers may produce owned CPU buffers and completion messages. They never call the immediate context. The renderer thread consumes those buffers and retires resources after GPU use ends.

## 5. Three.js renderer 對應：只重建責任，不翻譯 class hierarchy

### 5.1 Actual stage responsibilities

src/studio/stage.js creates a Scene, PerspectiveCamera, WebGLRenderer, shadow settings, controls, figure/floor/light/seat, resize observer, browser event handlers, quality pipeline and a render scheduler. src/studio/figure.js creates BufferGeometry, attributes, Mesh and Group; its update path writes CPU position/normal arrays, manages UV-split render geometry, bounds and feature meshes.

The native first pass should **not** port every light/floor/temporal-quality/portrait material. Start with:
- one Win32 HWND and one swap chain;
- one static/dynamic interleaved or separate vertex buffer and index buffer;
- one SM5.0 VS/PS pair;
- projection/view/world matrices in documented constant-buffer layout;
- depth test, back-face culling, solid fill, viewport, clear and present;
- CPU bounds/normals fixture;
- explicit resize/recreate and device-removed cleanup.

### 5.2 Algorithm extraction from Three.js

- BufferGeometry：no class port; native NmMeshData descriptors.
- BufferAttribute：no event/version objects; dirty generation/ranges tracked in the mesh owner.
- Mesh/Group/Object3D：first slice uses feature-owned transform arrays and explicit draw packets; no general scene graph unless later features prove it necessary.
- OrbitControls：no DOM event dispatcher or subclass. Implement a small Win32 camera state machine using pointer delta, wheel, capture/focus cancellation and spherical camera math; initially orbit/pan/dolly only.
- WebGLRenderer：no line-by-line translation. D3D11.1 has explicit input layout, shaders, constant buffers, blend/depth/rasterizer states, SRVs/samplers, RTV/DSV, swap chain and resource lifetime; map only the passes actually used by the native feature.
- ShaderMaterial：inventory source GLSL per material/pass then rewrite to HLSL SM5.0. src/studio/fabric.js is a composed shader program importing many feature-specific GLSL fragments; it cannot be treated as one simple body shader. Initial clay shader is deliberately a reduced visual feature, not parity.

Three.js source references (r181):
- [BufferGeometry.js](https://github.com/mrdoob/three.js/blob/r181/src/core/BufferGeometry.js)
- [BufferAttribute.js](https://github.com/mrdoob/three.js/blob/r181/src/core/BufferAttribute.js)
- [WebGLRenderer.js](https://github.com/mrdoob/three.js/blob/r181/src/renderers/WebGLRenderer.js)
- [OrbitControls.js](https://github.com/mrdoob/three.js/blob/r181/examples/jsm/controls/OrbitControls.js)

## 6. External package source audit and proposed C replacements

| Humanoit dependency / source | Observed role | Native treatment |
|---|---|---|
| Three.js 0.181.2 | renderer, mesh containers, camera/math, materials | Do not link/port Three.js. Rebuild a narrow D3D11 draw pipeline and C array math. Upstream source is ES modules/classes, not a C runtime library. |
| fflate@0.8.4 | zipSync/unzipSync for .humanoit; package source src/index.ts | Do not port. Numanoit has no archive/compression runtime. If legacy conversion is approved, an independent offline script may call user-installed 7-Zip for standard ZIP extraction, followed by separate semantic schema conversion. |
| zlib 1.3.1 | not used by Humanoit as npm package; historically inspected as a possible replacement | **Rejected by the no-compression decision.** Do not vendor, compile, link, or expose zlib in Numanoit. Its prior source/license inspection is historical evidence only. |
| yyjson | native replacement candidate for FMR/project JSON manifests | C89 parser/writer with one header and one C source. Use read-only immutable DOM or token walk; explicitly reject duplicate schema keys, unexpected fields, extreme nesting and non-finite numbers at application layer. |
| cgltf 1.15 | native replacement candidate, not a Humanoit package dependency | C99 single-header glTF 2.0/GLB parser and validator; use for import/accessor decoding only after validating extensions/buffers. It does not provide a complete exporter; writer remains a separate module. |
| three-mesh-bvh@0.9.5 | picking, nearest surface/contact/overlap consumers | Not required for the first static draw. Later implement C BVH or compare a C library; keep brute-force reference for correctness. Do not port the JS class tree. |
| meshoptimizer@0.25.0 | simplify game meshes, scan reduction, garment preview patches | Postpone with those workflows; any later native choice must have actual C API/source, license, and quality tests. |
| acorn@8.19.2 | safe parser for generated JS literal tables | Native format should be JSON/binary; do not embed a JavaScript parser/evaluator. |
| @mediapipe/tasks-vision | browser WASM face/pose inference | Not part of core geometry or renderer; omit from first milestone and retain manual edits. |
| React / scheduler / lucide | Wizard and selected UI components | Rebuild required UI controls natively; not runtime dependencies. |

### 6.1 Verified upstream source records

- [fflate package.json](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/package.json) states version 0.8.4 and MIT; [src/index.ts](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/src/index.ts) is TypeScript. Upstream commit: cdd3dcc97a2441145b8195fdf11119e9275e95c4 (2026-12-07).
- [zlib 1.3.1 source/header/license](https://github.com/madler/zlib/tree/v1.3.1) was inspected in an earlier research round to assess a then-considered codec replacement. That proposal is withdrawn: source/license evidence is retained for history only; zlib is not an approved Numanoit dependency.
- [yyjson README](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/README.md), [yyjson.h](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.h), [yyjson.c](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.c), [LICENSE](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/LICENSE). README describes ANSI C / C89; source commit 40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc (2026-12-24), MIT.
- [cgltf.h](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/cgltf.h) declares version 1.15 and C99 single-file implementation; [LICENSE](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/LICENSE). Commit 85cd62382dfea638278962690cf515023f33ed00 (2026-02-02), MIT.
- [miniz.h](https://github.com/richgel999/miniz/blob/347653fb1b4dec254f71cebe3b6ca40fdaeab458/miniz.h) was inspected in the earlier codec-research stage. Its ZIP/DEFLATE API details are retained only as historical source evidence; no miniz/DEFLATE implementation is permitted in Numanoit under the current no-compression decision.
- [Three.js r181 source](https://github.com/mrdoob/three.js/tree/r181), release commit f265b19cceb299184bcc26653ad53452c4349e70; Humanoit lockfile resolves Three 0.181.2.

yyjson/cgltf remain unapproved candidates pending exact consumer, license, language/API and validation review. zlib is rejected and must not be reconsidered as a Numanoit runtime dependency under the current no-compression decision. Any future external converter is a separate tool and does not alter the Numanoit runtime dependency policy.

## 7. C module breakdown for the first implementation

| Module (proposed) | Exact responsibility | Explicit non-responsibility |
|---|---|---|
| nm_diag.c/.h | NmResult, caller-owned NmError, logging, debug assertions, HRESULT/Win32 mapping | no global mutable error string |
| nm_win32_app.c/.h | HWND lifecycle, message pump, DPI, capture/focus cancellation, file dialog boundary | no solver or D3D draw logic in WndProc |
| nm_renderer_d3d11.c/.h | D3D11.1 device/context1, swap chain, RTV/DSV, resize/device-loss, clear/present | no generic scene graph or browser event system |
| nm_renderer_draw.c/.h | explicit draw packet binding, input layout, constant buffers, indexed draw | no solver ownership |
| nm_math.c/.h | vector/quaternion/matrix, finite-safe normalize, transforms | no heap object per vector |
| nm_mesh.c/.h | mesh arrays, topology, UV seam mapping, normals, bounds, validation | no D3D resource ownership |
| nm_json.c/.h | yyjson boundary and schema validation helpers | no arbitrary JS parsing/eval |
| nm_project_raw.c/.h | raw native project block validation, bounded offsets/counts, schema checks, SHA-256 identity and atomic file replacement | no archive parsing or compression/decompression |
| nm_model_profile.c/.h | validate/read Numanoit-owned versioned profile arrays; no MHR NPZ/FMR1 parsing | no project ZIP handling |
| nm_body_eval.c/.h | parameter mapping, morph, FK, generic corrective, variable-influence LBS and body finish kernels | no renderer API calls |
| Legacy converter (separate offline tool, not a Numanoit module) | external 7-Zip invocation for standard archive extraction, then semantic schema transformation and independent validation | not linked into or launched by the Numanoit editor/runtime |
| nm_project.c/.h | application project state, versioning, asset hashes, atomic save/open | no model solver implementation |
| nm_gltf_import.c/.h | cgltf wrapper + supported GLB subset | no promise of full glTF extension coverage |

Implement one module at a time; do not generate all headers/sources before each data contract has tests. Names and API are PROPOSED.

## 8. Diagnostics, error handling and debug build policy

The current core rules already require explicit status, partial-init-safe destroy, ownership and failure cleanup. They do not yet define a concrete debug macro/build mode. Add a small C macro layer without hiding validation or resource side effects:

- NmResult describes expected failures (invalid argument, bounds, unsupported format/version, I/O, out of memory, Win32, HRESULT, corrupt data, cancellation, internal invariant).
- NmError is caller-owned and stores result, operation id, native code, and bounded message. Do not return pointers to stack messages or share a mutable global error buffer.
- Use a single cleanup path for multi-step resource initialization: initialize handles/pointers to null/zero, acquire sequentially, on failure goto cleanup; each destroy function tolerates zero/partial initialization.
- Every serialized/user-controlled bounds/schema/finite/hash check runs in Debug **and Release**. Assertions are only for programmer invariants after validation, never substitutes for input validation.
- Proposed build modes: build.sh debug defines NM_DEBUG=1, enables symbols and runtime invariant diagnostics; build.sh release defines NM_DEBUG=0, enables optimized build. The script does not exist yet; this is a contract, not an existing command.
- Proposed header:
  
      #ifndef NM_DEBUG
      #define NM_DEBUG 0
      #endif
      #if NM_DEBUG
      #define NM_ASSERT(expr) assert(expr)
      #define NM_DEBUG_LOG(...) nm_log_debug(__FILE__, __LINE__, __VA_ARGS__)
      #else
      #define NM_ASSERT(expr) ((void)0)
      #define NM_DEBUG_LOG(...) ((void)0)
      #endif

  Debug macro arguments must have no side effects. Do not wrap initialization, release, validation, file I/O or GPU API calls in compile-time debug macros.
- A release failure must still produce a structured error and unwind correctly. Debug may add assertions, object labels, shader names, D3D debug layer (only if installed) and allocation counters; the debug layer is optional diagnostics, not a runtime dependency or reason to fall back from FL 11_1.
- MSYS2 UCRT64 standalone policy remains: use the required system APIs, link owned C libraries into the application as decided, and inspect actual PE imports. Debug builds may deliberately use extra diagnostic runtime facilities, but release packaging must independently pass import audit.

## 9. Numerical, format and integration tests

Before porting full assets, create owned deterministic fixtures:

1. Native model profile validation: valid minimal self-owned profile; unsupported version; truncated arrays; duplicate fields; invalid offsets/counts; checked multiplication overflow; span overlap; excessive dimensions; invalid parent cycles; out-of-range skin joints; non-finite values.
2. Mesh: one triangle with known RH/Y-up/+Z normal; degenerate triangle; isolated vertex; UV seam duplicates; welded/render index correspondence; bounds with negative/large coordinates.
3. Quaternion/FK: identity, 90° axis rotation, parent-child translation, non-unit quaternion rejection/normalization rule, scale composition and singular inverse bind.
4. Packed shapes: one nonzero channel/span, quantization extremes, signed values, zero scale and accumulation order.
5. Corrective network: deterministic sparse row/column fixture, ReLU negative/zero/positive cases, exact shape count.
6. Skinning: identity palette and one/two/eight nonzero influences; verify all eight are evaluated and output is finite.
7. Solver end-to-end: fixed controls/pose produce expected bounds, positions, normals and joint locations. Compare with a pinned JS-generated golden fixture only if the exact input model data is licensed and available; otherwise use independently specified synthetic data and label it as algorithm smoke coverage, not Humanoit parity.
8. Renderer: static indexed triangle; resize/recreate; shader bytecode/layout failure; resource partial-init unwind; device removed/reset; shutdown with outstanding CPU upload completion.
9. Persistence: raw native project malformed/truncated blocks, duplicate block IDs, overlapping/out-of-range offsets, alignment, count/size overflow, schema version, SHA mismatch, atomic-save interruption and project reopen. If a separate legacy converter is approved, test its 7-Zip extraction limits, traversal/duplicate paths, process failures, cleanup and semantic schema validation outside Numanoit.
10. Debug and Release: same invalid-input cases must reject the same data; only diagnostic detail may differ.

No golden output, timing or performance number is asserted until tests are created and run.

## 10. Blockers and unresolved decisions

- Humanoit public Git tree does not track its generated `momentum.fmr`; its historical packer depends on local MHR NPZ arrays. Under the current user direction this is not a Numanoit blocker: do not download those assets and do not port the FMR parser/packer. Exact MHR model output parity is outside the no-asset scope.
- Whether Option B's first Body/Face milestone uses Momentum as the only initial engine or must also load Epic-format projects remains a separate scope/compatibility decision. This audit recommends Momentum as the first algorithm source, not a claim of Epic parity.
- Numanoit does not directly import/export .humanoit. If legacy conversion is later explicitly approved, it will be a separate offline script using user-installed 7-Zip for standard ZIP extraction and a separate schema converter; no direct ZIP reader belongs in the editor.
- Legacy converter coverage (supported .humanoit schema versions, sidecars, attachments and migration) remains an optional, separate decision; it is not a Numanoit ZIP/DEFLATE implementation requirement.
- yyjson/cgltf are inspected, unapproved candidates; zlib was considered historically but is now explicitly rejected by the no-compression policy.
- Three.js GLSL pass inventory is incomplete; the composite fabric shader and feature materials require separate passes and ABI review.
- No native implementation, build script, C/HLSL source, fixture, build, unit test, Windows runtime test, PE audit or performance benchmark was executed in this task.

## 11. Source index

Humanoit 1.4.0 pinned:
- [repository tree](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [src/body/index.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js)
- [src/body/archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [src/body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)
- [src/body/parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js)
- [src/body/shape.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/shape.js)
- [src/body/regions.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/regions.js)
- [src/body/creases.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/creases.js)
- [src/body/forefoot.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/forefoot.js)
- [scripts/body/pack.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/pack.py)
- [src/math/mesh.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/math/mesh.js)
- [src/studio/stage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/stage.js)
- [src/studio/figure.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/figure.js)
- [src/studio/fabric.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/fabric.js)
- [src/app/models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [src/platform/project-file.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [LICENSES.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/LICENSES.md)
- [MHR body LICENSE.txt](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/body/LICENSE.txt)
- [MHR body NOTICE.txt](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/body/NOTICE.txt)


## 12. Meta MHR / PyMomentum source boundary

This document audits Humanoit downstream consumers. Upstream source semantics and implementation differences are tracked in [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md); the no-asset native extraction approach is authoritative in [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md).

Pinned source refs:
- [Meta MHR v1.2.2](https://github.com/facebookresearch/MHR/tree/137525d1f27011afe65e475b9b3071518d43f954).
- [Meta Momentum/PyMomentum v0.1.114](https://github.com/facebookresearch/momentum/tree/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6).
- [Humanoit 1.4.0](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4).

MHR pure-Torch and PyMomentum-backed evaluation are separate paths; Humanoit JS/FMR is a third downstream evaluator. FMR1 and MHR arrays remain legacy reference data layouts only, not Numanoit target formats. Numanoit reimplements selected operations in C over self-owned procedural/synthetic profiles; it does not download MHR bundles, parse FMR1, or promise MHR real-model parity.

## 13. Scope correction: no-asset source reimplementation

本文件中的 FMR1 layout、固定 vertex/joint/channel counts 和 MHR-specific packed arrays 都是 Humanoit legacy behavior evidence，不是 Numanoit binary contract。Numanoit core 必須使用 generic count/layout kernels 和自有 versioned model profile。實際納入的下游 consumers 已擴展到 pose preset generation、manual translation、auto-align joint mapping、skeleton overlay、region/material fields、body momentum calculations；這些分別屬於 build-time tool、geometry consumer、UI projection 或獨立 physics kernel，不能統稱 MHR solver。

不因某個 service 使用 Momentum/Python virtualenv 就判定它屬於 MHR；services/character-head、character-dna、character-body 以及 Epic engine 必須按輸入格式和實際 imports 分別查核。Consumer inventory 目前仍是 PARTIAL。


## 14. 2026-12-28 深入 consumer 與低階 primitive 查核

本節補充已讀 source 的實際行為；不表示整個 repository 的 call graph 已全部完成。上游 evaluator 分層與數學細節以 MHR_SOURCE_TRACE_PLAN.md 為準，native kernel/data design 以 NATIVE_REIMPLEMENTATION_PLAN.md 為準。

### 14.1 Upstream evaluator 與 primitive 的權威界線

本文件只保留 downstream 追溯所需的 backend 身分，不重複維護上游數學規格：

- MHR pure-Torch reference adapter：mhr/_torch_rig.py 的 module docstring 明言 TorchCharacter 是 pure-PyTorch evaluation，MHR runtime 尚未使用它。
- MHR production-facing path：mhr/mhr.py 載入 PyMomentum geometry Character，並建立 pymomentum.torch.character.Character backend；不可與 pure-Torch adapter 混為同一 evaluator。
- Momentum C++ primitive 的資料表示、參數順序、TRS composition、FK precondition、skin-weight layout、LBS 與 source 註解不一致處，唯一詳細記錄見 [MHR_SOURCE_TRACE_PLAN.md §4.1–4.2](MHR_SOURCE_TRACE_PLAN.md)。
- 三條 evaluator 的 normalization、FK schedule、skin influence threshold、precision 和 root behavior 差異，以及 PENDING numeric fixtures，均以 MHR_SOURCE_TRACE_PLAN.md 為準。
- 本輪只讀 source，未執行受 MHR assets gate 的 parity test；Numanoit 不因此取得或要求任何 MHR model asset。

Humanoit 下游的實際 consumer、資料流和 native replacement decisions 仍由本文件 §14.2 負責。

### 14.2 Humanoit downstream 的實際 feature boundary

| Consumer | 已查到的具體使用 | Native decision |
|---|---|---|
| src/app/models.js → src/body/index.js → src/body/rig.js | body parameter map、shape、FK、correctives、LBS、canonical/render geometry finish | REIMPLEMENT as C data kernels |
| src/body/regions.js、creases.js、forefoot.js、shape.js | region masks、pose-dependent fairing、forefoot/lip/profile correction | REIMPLEMENT as independent geometry kernels |
| src/body/index.js → src/posing/translate.js；src/epic/stance.js → src/posing/translate.js | parent-frame manual offsets；同步 joints / skin matrices；按 influences 傳播 vertex deltas；Body 與 Epic stance 共用 helper | REIMPLEMENT as shared, independent pose-edit kernel |
| src/app/auto-align/features.js、controls.js、appearance/projection.js、wizard/portrait-fit.js | joint/landmark projection、photo marks、fit parameter mapping | NATIVE UI/projection replacement；photo inference provider separate |
| src/app/overlay.js / src/app/editor.js | skeleton/joint projection overlay | NATIVE debug/UI replacement |
| src/app/control-finder.js / control-regions.js | neutral surface region -> semantic body control lookup | NATIVE UI/control mapping |
| src/app/measurement-report.js | measurements、landmarks、keypoints | NATIVE typed records/UI |
| src/studio/fabric.js、figure.js、stage.js | body regions/anchor fields、material generation、scene/render orchestration | CPU field kernels + HLSL + native renderer; no Three.js object graph |
| src/dynamics/body-momentum.js → support-audit.js | body-link mechanics、finite-difference kinematics、wrench/work | SEPARATE physics feature, not Meta Momentum solver |
| src/studio/rig-export.js::skinSurface | 4 influence skinIndex/skinWeight export attributes | EXPORT-ONLY conversion |

Humanoit Momentum body CPU LBS 的來源契約是固定 8-slot，而非 ragged：`scripts/body/pack.py` 將 MHR `skin_weights` 和 `skin_indices` 寫為 `weights`、`jointIds`；`src/body/archive.js` 驗證 `weights.length === 73639 * 8`；`src/body/rig.js::skin()` 每 vertex 固定走訪 8 slots，遇 `weight <= 1e-5` 即 break。archive 中另有單數 `offset`，它是 joint translation offset，不是 skin row offsets。`src/math/mesh.js::applySkin4` 則讀取帶 CSR `offsets` 的 skin binding，只取每 vertex 前四項並重新正規化；`src/studio/rig-export.js::skinSurface` 將結果寫成 GLTF/Three.js export attributes，屬 export-only conversion。

`src/posing/translate.js::translatePose` 是獨立於 FK/LBS 的 pose-edit kernel：它可選擇接受 `skin.offsets` CSR rows；若不存在，則按 8 slots fallback。`src/body/index.js` 由 Momentum body archive 呼叫它，而 `src/epic/stance.js` 亦呼叫同一 helper；故 optional ragged offsets 屬於這個 shared pose-edit interface，不能回填成 `body/rig.js::skin()` 的行為。它使用 `controlFrame` 找 parent，將 offset 由 parent rotating frame 轉到 world axes，再沿 parent 累加 delta，同步 joints 與可選 skin matrix translation，最後按 influence weights 傳播 vertex delta；此 kernel 不重新執行 FK 或 LBS，應獨立覆蓋 nested edits、CSR/fixed-slot rows 和 palette synchronization。

bodyMomentum.js 是 Humanoit 的獨立 whole-body mechanics implementation；它建立 trunk/head/limb links，從 pose history 計算 linear/angular rates、force、spin 和 wrench。它不是 Meta Momentum 的 SkeletonState / LinearSkinning wrapper；其 feature scope 應單獨決策和驗收。

### 14.3 `translatePose`：Three.js wrapper 以下的 scalar operations

`src/posing/translate.js::translatePose` 是本次沿著 actual call sites 進一步下沉的重點。它不是 FK、joint rotation update 或 LBS 的第二個實作；它對已經算好的 pose 做一次 additive edit，並把同一組 joint translation deltas 同步反映到 joints、optional skin palette 和 vertices。

其輸入資料的真正關係如下：

- `parents[i]` 是 FK hierarchy 的 parent index。
- `controlFrame(data,i)` 回傳 `segmentDrivers[i] ?? parents[i]`。procedural body-tree version 2 可令 control frame 與 FK parent 不同；它是 authored translation/control frame，不可拿 `parents[]` 直接代替。
- `rotations[4*c..4*c+3]` 是 control frame 的 world quaternion，layout 為 Three.js 的 `xyzw`。
- `moves[jointName]` 是該 joint 的 parent/control-frame rotating coordinates 中的手動位移；source comment 將其單位定為 metres。程式以傳入的 `scale` 除回 solver coordinate。
- `skin.offsets` 若存在，為 variable-length CSR row offsets；若不存在，source fallback 到 fixed 8 slots，遇 `weight <= 1e-5` 即停止。CSR branch 不使用這個 threshold。
- `skinMatrices` 是 optional input/output；沒有提供時只更新 joints 與 positions。

令 \(c_i\) 為 control-frame index，\(o_i\) 為 joint i 的 optional manual offset，\(q_{c_i}\) 為 control frame 的 world quaternion。忽略 source 的浮點 round-off 後，source operation 可拆成：

1. \(u_i := o_i / scale\)；未提供 offset 時 \(u_i := (0,0,0)\)。
2. 若 \(c_i \ge 0\) 且 \(c_i \ne i\)，以 normalized \(q_{c_i}\) 將 \(u_i\) 做 active quaternion vector rotation；否則不做這次 rotation。
3. \(d_i := u_i + d_{c_i}\)（\(c_i \ge 0\) 時）；root/control-frame sentinel 時 \(d_i := u_i\)。
4. \(joint_i := joint_i + d_i\)。
5. 若 skin palette 存在，對 3×4 row-major matrix 的 translation column 加上 \(d_i\)：array index 為 \(12i+3\)、\(12i+7\)、\(12i+11\)。
6. 每個 vertex v 的 displacement 為其 influence row 的 \(\sum_k weight_k d_{jointIndex_k}\)，再加到既有 skinned position。這不是重新執行 \(\sum w_k(M_k p)\) 的 LBS。

這裡的 Three.js class operation 可直接攤平。r181 的 `Quaternion.normalize()` 計算四分量 Euclidean norm；norm 為零時將 quaternion 設成 identity，否則除以 norm。其 `Vector3.applyQuaternion(q)` 假設 q 是 unit quaternion，先算 \(t=2(q_{xyz}\times v)\)，再算 \(v' = v + q_w t + q_{xyz}\times t\)。因此 `translatePose` 不需要 C 中的 Quaternion/Vector3 object、method dispatch 或 heap allocation；只需固定 xyzw scalar expressions 和三個暫存 scalar。注意：Humanoit `body/rig.js::mulQ` 對 zero-norm product 沒有相同的 identity fallback；該行為不得跨 kernel 混同。Numanoit 的 zero/non-finite quaternion policy 仍由 Q-NORM-03 決定。

可驗證的 direct runtime call sites：
- `src/body/index.js` 在 pose skinning 和 floor/bounds 計算後呼叫 `translatePose`，再進入 `finish()`；因此手動 translation 不是 FK 或 LBS 的輸入階段。
- `src/epic/stance.js` 在 stance pose result 後共用同一 helper；Epic 的上游 data/solver 不因此變成 Momentum body archive。
- `tests/rig/body-tracks.test.mjs` 另有直接測試呼叫，應列為 test consumer，不要當 runtime entry point。
- `src/character/body-tree.js` 的 `controlFrame` 是索引選擇規則；其其他 consumers 包括 IK、pose gizmo、DNA rig、conform/fit 和 character regions，這些是不同 feature path，仍需各自查完整 caller chain。

**Native decomposition：** control-frame mapping 在 profile validation/build 階段轉為獨立 `control_frame_indices[]`；FK 仍只讀 `parent_indices[]`。pose-edit kernel 只讀兩張 index maps、world quaternion arrays、optional move arrays、skin CSR spans、joint/position outputs 和 caller-owned `joint_delta[]` scratch。不得用 joint-name hash lookup、`segmentDrivers` object、Three.js object 或隱藏的 per-call allocation。若來源的 `skinMatrices` 沒有對應輸出，傳明確 null/absent span；不得在此 kernel 重建 palette。Profile validator 應驗證 control-frame index 的 sentinel/range/order、scale 為 finite positive、move/quaternion finite、CSR offsets 與 influence indices 合法。這些是 Numanoit 的 proposed validation，不代表 Humanoit source 已做同等檢查。

Source:
- [Humanoit translate.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js)
- [Humanoit body-tree.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/character/body-tree.js)
- [Three.js r181 Quaternion.js](https://github.com/mrdoob/three.js/blob/r181/src/math/Quaternion.js)
- [Three.js r181 Vector3.js](https://github.com/mrdoob/three.js/blob/r181/src/math/Vector3.js)

### 14.4 Animation / rig export 的 object graph 是 adapter，不是 solver core

另兩條常被看到大量 Three.js objects 的 path，實際上位於 animation/export：

| Source path | Object wrapper 做的工作 | 可下沉的 data/kernel | Native scope |
|---|---|---|---|
| `src/rig/body-tracks.js::setBodyPose` | 將全域 joints/rotations/scales 轉成 Three Bone 的 local position/quaternion/scale；處理 segment stretch helper | 由 parent/control-frame matrices 產生 flat local-TRS arrays；segment stretch 另列 feature data | Rig/Animation phase；不阻擋第一個 body solver slice |
| `trackTable` / `resetAssembly` | 將 Bone properties 收集成 per-track row objects，建立 Three AnimationClip/KeyframeTrack 並重設 bind pose | joint-index + property-kind descriptors、flat timestamps/value arrays、明確 interpolation/hemisphere policy | Animation import/export feature；不是 body evaluator |
| `src/studio/rig-export.js::posedRig` | 由 arrays 建立 Group/Bone/Skeleton/Matrix4 tree，並計算 local bind transforms | glTF node parent-index array、local TRS/accessor data、skin joint list 與 inverse-bind matrices | Export adapter；不將 Three Bone hierarchy 搬進 native solver |
| `skinSurface` → `applySkin4` | 將 CSR binding 轉成前四個 skin indices/weights，並重新正規化以供 Three.js/GLTF | format-specific JOINTS/WEIGHTS writer | Export-only；不限制 core 的 variable-length CSR |

`setBodyPose` 的 parent-local conversion 也必須保留兩套索引的差異：FK parent 決定 glTF bone hierarchy；segment driver/stretch helper 是額外動畫控制結構，不能因其名稱相似而併入同一 parent array。當 Rig/Animation phase 開始時，先決定 output format 能表達的 node hierarchy、matrix/TRS policy、animation interpolation 和 scale/shear handling，再實作 flat-array writer；不應先複製 Three.js 的 `Object3D`、`Bone`、`Skeleton`、`AnimationClip` 類別。

Source:
- [Humanoit body-tracks.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/rig/body-tracks.js)
- [Humanoit rig-export.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/rig-export.js)
- [Humanoit animation.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/rig/animation.js)

### 14.5 本輪仍未完成的部分

- Consumer call-site inventory 仍是 PARTIAL；尤其所有 runtime/editor entry points、auto-align subfeatures、studio materials、garment/hair bridges、Epic-specific branches 和 project persistence effects 尚未逐一閉合。
- Euler algebra preliminary check 已完成；numeric fixtures、root behavior、FK schedule permutation、coordinate/unit boundary、precision/accumulation tolerance、normal behavior fixtures 尚未建立或執行。
- 本輪沒有新增 C/HLSL/build/test source，沒有執行 build、unit tests、Windows/D3D11 runtime、PE audit 或 benchmark。


### 15. Project / model / cache formats and their consumers (2026-12-29)

This section records the lower-level writer/reader boundary found during the format pass. It does not close the global Humanoit consumer inventory.

| Path | Writer / reader evidence | Actual consumer boundary | Numanoit consequence |
|---|---|---|---|
| Project ZIP | `src/app/storage.js::projectFiles/bundle/readProject`; `src/app/project-zip-worker.js`; `src/platform/project-file.js` | project save/export/import; hash-addressed `assets/<sha256>`, project JSON and optional sidecars | preserve archive validation/migration if compatibility is approved; do not treat ZIP as a geometry data layout |
| FRMA v1 | `services/character-body/archive.mjs::encodeBody`; `src/epic/archive.js::readArchive` | JSON descriptor + aligned typed arrays, gzip, then Epic/character body setup | the layout concept is evidence only; underlying data provenance/license and target engine are separate gates |
| FMR1 legacy body | `scripts/body/pack.py`; `src/body/archive.js::readArchive/unpack` | historical Momentum body package loading | exclude from Numanoit implementation/data acquisition under WORKING_RULES |
| State binary | `src/state/binary.js::writeBodyState/writeFaceState` and matching readers | save/read fixed-template body and face state; little-endian typed fields and schema versions | binary serialization removes text representation overhead without requiring compression |
| HAI binary | `src/hair-studio/import.js::encodeAsset/decodeAsset` | hair studio custom source assets; multiple format revisions | preserve typed-array schema concepts, not its Three.js or project object model |
| L1 hair motion | `src/hair-studio/locks/codec.js::packLockMotion/unpackLockMotion`; callers include sitting/preview cache paths | per-key preview/display motion cache; lossy quantization and parent-row sharing | separate cache codec only; never reuse as authoritative hair/physics state |
| Dynamics bake cache | `src/dynamics/cache.js::captureFrame/packFrames/openBake` | random-access frame playback; per-frame deflate blocks and quantized positions | block compression can support random access, but requires explicit cache invalidation and error tests |
| Pose solver table | `src/posing/decode-solver.js::decodeSolver` | Base64→gzip→typed-array decoding | investigate direct binary packaging after tracing all table generators and references |
| Stocking mask | `src/clothing/stocking-pack.js` | skip/count/data sparse span decoding shared by render/placement/pose workers | writer and real data distribution remain TODO |

The archive/format investigation now has representative writer and reader evidence. The following are still open: all GLB required/used extensions, all hair/cloth/motion binary generators, complete indirect caller graph, asset version migration, and the license status of every bundled payload. No complete-repository audit is claimed.

Source links (Humanoit pinned commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`):
- [project storage](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [project file validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [FRMA writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-body/archive.mjs)
- [FRMA reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/archive.js)
- [FMR1 legacy reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [state binary format](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [HAI formats](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [hair L1 codec](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/codec.js)
- [dynamics cache](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/cache.js)
- [pose solver table decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/decode-solver.js)


## 16. Hair / Clothing source samples：目前只完成第一輪下沉

本節記錄本輪實際讀取的 Humanoit 1.4.0 source samples，目的在建立下一輪 trace order；這不是 Hair/Clothing 完整 call graph，也不授權開始 native implementation。

### 16.1 Hair guide、frame、lock 與 dynamics

| Source | 本輪確認的責任 | 去物件化方向 | 尚待追查 |
|---|---|---|---|
| src/hair-studio/curves.js | 884 lines；groom settings/validation、guide presets、CatmullRomCurve3 construction、typed-array guide/strand operations | 將 Vector3/CatmullRomCurve3 轉成 fixed-stride XYZ arrays、explicit curve sampling/tangent functions；保留 source sampling order | 所有 exported functions、callers、guide/lock mutation、groom state、scalp/surface dependency、preset tests |
| src/hair-studio/locks/build.js | 將 cluster、frames、optics、cards、exposure、section bindings 組成 lock build pipeline | 各 stage 接收 plain spans 和 caller-owned output/workspace；不建立隱藏 object lifecycle | 所有 stage 的 writer/reader、cluster determinism、cache invalidation、worker boundaries |
| src/hair-studio/locks/frames.js | 289 lines；centers/normals/binormals/tangents arrays、transportFrames、orientation/envelope/kind；部分 Three.js Vector3 wrappers | 把 curve frame transport、orthogonalization、orientation scoring、roll 和 envelope 轉成 scalar array kernels | 全部 degenerate tangent / zero-length / twist cases、source test fixtures、exact frame handedness |
| src/hair-studio/dynamics.js | 124 lines；dt=1/120、Float32 arrays、active points、distance spans 1/2/4、iterative constraints/collision/inertia | 現有數值 core 已接近 data-oriented；保留為逐步數學 audit 標的，不再包成 HairSystem class | 穩定性、integrator/constraint order、collider schema、fixed timestep callers、tests 和 bake workflow |
| src/hair-studio/locks/codec.js | L1 preview/display motion cache 使用 Int16 quantization、active masks 和 parent-row reuse | 不移植此 lossy codec；native authoritative state 需保存 raw values 或按需重算 | 所有 L1 consumers、cache invalidation、是否允許完全不保存該 cache |
| src/hair-studio/mesh-solve.js | 透過 Worker 呼叫 AnyHair v1.3.0 WASM solver 做 mesh-to-groom conversion | 分離 import adapter、worker protocol、solver algorithm 與 optional third-party dependency | upstream license/source、WASM/runtime dependency、inputs/outputs、workflow 是否列為必要 |
| src/hair-studio/import.js | GLB/OBJ mesh read、HAI1–HAI5 typed-array layouts、flow map、strand arrays、Three.js BufferGeometry conversion | importer outputs 先轉 plain mesh/groom views；HAI legacy format 不直接成為 native schema | 所有 HAI version writer/readers、extension use、GLB assets、flow-map source、round-trip tests |

### 16.2 Clothing pattern / mesh / contact / cloth backend

| Source | 本輪確認的責任 | 去物件化方向 | 尚待追查 |
|---|---|---|---|
| src/clothing/pattern.js | 394 lines；2D panel/seam/pin pattern records、Bezier sampling、edge length、outline、inside-panel tests、schema validation | pattern point/control records 可保持 flat arrays；seam/panel IDs 轉 integer-indexed tables；明確 curve sampling | 所有 panel/seam edit operations、serialization、undo/redo、caller graph 和 test coverage |
| src/clothing/pattern-mesh.js | 334 lines；seam boundaries、sampling、triangulation、half-edge adjacency、local edge improvement；使用 Three.js ShapeUtils/Vector2 | 把 ShapeUtils triangulation 抽離；native triangulator 需明確其演算法、tie-break、epsilon、orientation 和 degeneracy | exact triangulation source/contract、panel hole handling、boundary constraints、fixtures |
| src/clothing/pattern-weld.js | 39 lines；union-find/DSU weld map | 直接轉成 parent/rank/remap arrays，確認 path compression/union order | 所有 callers、weld seam meaning、index stability、tests |
| src/clothing/cloth-contact.js | 343 lines；自有 flattened BVH、bounds、build/refit、closest triangle queries、typed-array scratch | 目前已是 data-oriented kernel；追 scalar distance/triangle math、BVH split/refit order，不複製 Three object tree | complete API callers、degenerate triangle、stack capacity、skin/refit correctness、tests |
| src/clothing/cloth-bending.js | 60 lines；由 rest/source positions 建 local frames / bending data，typed arrays | 明確輸入 strides、frame coordinate basis、output ownership | 全部 call sites、frame stability、zero-area behavior、tests |
| src/clothing/drape.js | 84 lines；hash cache key、Int16 delta pack/unpack、Base64 cache representation | 不移植 compact cache encoder；追 authoritative drape state 與可重算性，再決定 raw cache 或 discard | writer/reader full chain、precision/error、cache users、invalidations |
| src/clothing/nedo.js | 將 pattern/body/frames/anchors/fabric/folds/tacks 組成 backend packet；對 service output decode | 將 packet schema 與 solver service 拆開；C-native solver 必須另行追源碼或以新演算法規格重建 | NeDO Python/CUDA/Metal implementation、license、protocol、solver semantics、完整 call graph |
| src/clothing/cloth-host.js | 選擇 Companion backend metal/cuda/cpu，保存 backend preferences | 平台 adapter，不屬 cloth physics kernel | backend capability negotiation、service error/cancel、Windows path、optional parity |

這輪 source samples 顯示：Humanoit 並非所有 subsystem 都以 class/object 封裝演算法。pattern、cloth-contact、cloth-bending、hair dynamics 已大量使用 plain records / typed arrays / scalar loops；需拆的是其上游 orchestration、Three.js math/geometry adapters、storage/cache encoding、worker/service boundary 及第三方 backend。不能以「全面重寫 class」取代逐函式 evidence。

Source links (Humanoit pin b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [curves.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/curves.js)
- [lock frame transport](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/frames.js)
- [hair dynamics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/dynamics.js)
- [Hair mesh solver adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/mesh-solve.js)
- [Clothing pattern](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern.js)
- [Pattern mesh](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern-mesh.js)
- [Cloth contact BVH](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-contact.js)
- [NeDO backend adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/nedo.js)

