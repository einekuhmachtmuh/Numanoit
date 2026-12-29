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


## 17. Body engine / pose / rig / inverse dynamics：第二輪 source 下沉

查核來源固定為 Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4。本節是目前已讀 source 範圍內的下沉紀錄；不等於所有 Body / Pose / Motion / Dynamics callers、assets、tests 都已追完。

### 17.1 Application engine split 與真實入口

src/app/models.js 的 getEngine(key) 明確選擇兩條不同路徑：

| engine | Entry / load | Runtime path | 不可混淆之處 |
|---|---|---|---|
| epic | loadEpic({native:false}) | Epic package / procedural evaluation，browser 下另外 enable reference/head | 與 Momentum rig 不是同一套 source/data model |
| momentum | dynamic import src/body/index.js::loadBody | MHR v1.2.2 source-derived 127-joint body solver | 依賴自己的 FMR1/body model data；不得假設只靠 source code 就可載入 |

project(key, engine) 把 engine、preset、targets、pose、angles、translations、detail、foot contact 等放進 project state。共同的 calculate/evaluate 先處理 foot contact，再按 engine 分支呼叫相應 evaluator；Momentum 分支將 angle keys 映射成 130 個 pose delta slots，再呼叫該 body engine 的 evaluate。因此 migration 應分開追 app-level project state contract、Epic evaluator、Momentum evaluator；不能把 app 共用欄位視為 solver 內部同一份 schema。

下一層尚待追查：preset registry、UI edit commands、undo/redo、dirty state、保存遷移、各 preset 對 engine 的實際映射、所有 evaluate callers 及 runtime package loaders。

### 17.2 Momentum body rig：已讀到 scalar / sparse-array 層

src/body/rig.js 的 source header 註明它是 Meta MHR v1.2.2 的 JavaScript evaluation port；source code 使用 sparse rows、方向向量資料和 affine skinning palette。已讀到的底層資料結構：

- rig state：joints[127*3]、rotations[127*4]、scales[127]。
- local joint channels：127*7 Float64 values；parameters 以 paramRow/paramCol/paramData sparse accumulation。
- joint hierarchy：按 parents 順序遍歷；每個 joint 把 Euler channels 組成 quaternion，乘上 pre-rotation；子 joint 的 local offset 經 parent quaternion / parent scale 轉到 world position。
- pose corrective features：750 個 feature scalars；透過 nnRow/nnCol/nnData 累積到 3,000 個 hidden scalars，再逐項 ReLU。
- shape / pose deltas：packed(data,key) 預先把 sparse ranges 展開成 per-row starting offsets，apply 時按 coefficient、scale、range span 累積至 output；這是專用 sparse data representation，尚需追 producers/writers 和授權，不是允許在 Numanoit 加入通用 compression codec 的依據。
- skin palette：127 組 3×4 affine transforms；每個 vertex 讀取最多 8 個 original influences，對 XYZ 做 weighted affine accumulation。source 明確保留八個 influences；不能直接假設只用 GLTF 常見四個 weights 就保留相同結果。

src/body/index.js::loadBody 是這個資料模型的主要 loader/evaluator owner；本輪僅抽查其 load/evaluate 路徑，尚未把所有 inputs、archive records、presets、controls、shape/pose delta producers 和 tests 閉合。

**Asset boundary：** tests/body/engine.test.mjs 的 Momentum engine test 需要 body/momentum.fmr。FMR1 archive/package 及其 MHR-derived model data 已在既有規則中排除；本輪沒有下載或讀取這個 model asset。故該測試不能被直接當成可供 Numanoit source-only migration 使用的 acceptance fixture。若要驗證 generic native kernels，須另建 Numanoit 自有 synthetic/procedural data 與獨立 oracle，不得抽取或重包 Humanoit/MHR private model data。

### 17.3 Epic pose pipeline：Three.js wrapper 與資料核心分層

src/posing/index.js::createPoser 是 Epic pose/deform pipeline 的一個主要入口，並非上節的 127-joint Momentum createRig：

1. 建立 per-pose instance workspace：joint quaternion/world quaternion、bind quaternion、origin vector、Matrix4、affine palette、channel delta buffer、translation/rotation/scale scratch。
2. configure(data) 產生 preset pose channels；createCorrectives 計算 joint/channel correctives；segmentMotion 處理具有 segment drivers 的特殊 local frame。
3. forward(rest) 對每個 joint 做 local TRS composition，依 parent 結合 world matrices/quaternions，再計算相對 bind transform 的 3×4 skin palette。
4. bindDeform 對每個 vertex 依 sparse offsets/jointIds/weights 讀取 source XYZ，以 3×4 affine matrices 加權累積；inner loop 沒有 per-vertex heap object，但 matrix wrapper 與 array ownership 尚待拆開。
5. active pose path 會依條件執行 correctives、forward、deform、foot lock、arm clearance，必要時重新 solve；最後做 surface relief 和 ground correction。這些階段順序是行為契約，不能只保留最後的 vertex output。
6. translatePose 將 hand-authored offsets 先變換到 parent rotating frame，沿 ancestor 累積 joint translations，更新 joint / affine matrix translation，再以 sparse skin weights 將 delta 累積到每個 vertex。

去物件化不是重寫 inner arithmetic 的理由：這一段主要工作是把 Three.js Quaternion/Vector3/Matrix4 的 layout、multiplication order、normalization、decomposition、aliasing 和 shear preservation 逐個轉成可測試的 scalar/array contract；把每個 pose instance 的 closure scratch 改為明確 workspace；保留每一階段的 data ownership、in-place aliasing 和 execution order。

### 17.4 Epic shape-dependent skin weights：單獨的 model-data contract

src/posing/skin.js 的 loadPoseSkin 讀取 posing/skin-v1.bin（或 direct component），檢查資料 header 後建立 typed-array views。source 中驗證的 model table 尺寸為：

- 54,412 vertices；
- 342 bones；
- 243,038 sparse influence entries；
- 每個 entry 16 個 Float32 coefficients（bias + 15 global body coordinates）。

skinForShape 會以 15 個 global coordinates 為 key cache weights；可走 predictor 或每列 affine dot product；低於 0.005 的 weights 被略過，每列保留最多 12 個 strongest influences、依 descending weight 排序後 normalize，若全列沒有有效 influence 則用 fallback。可選 balanceSkinRow 會再調整 row。

這是 Epic pose skinning table，不可與 Momentum 的 127-joint / 8-influence rig 混成同一個 skin schema。其 runtime loader 使用 gzip/fflate 解開 binary，故 Numanoit 不得複製這個 loader/decompressor；模型表本身亦不能因 source 可讀就推定可再散布。應另查其生成器、package provenance、license 與所有 callers；未獲准的模型資料排除在 native source port 之外。

### 17.5 Whole-body inverse dynamics / support / ankle：數值核心已讀樣本

src/dynamics/support-audit.js::bindSupportAudit 將以下模組串成一條輸入 pose 的 inverse-dynamics workflow：

bindBody → bodyMomentum → centredMomentum → normalSupport → groundSupport → ankleWork/solveAnkle

具體責任：

- bindBody 先以 joint names 綁定人體 landmark indices；由 hip/shoulder/upperarm 等點建立 body axes；將 trunk/head/arm/leg links 的 COM、mass fraction、radius 和 pivot 建成 plain records。若 skeleton 缺少必要 marker，直接拒絕，不虛構 torso。
- bodyMomentum 以 world-space XYZ scalar arrays、有限差分速度／加速度、segment angular change、mass/inertia 和 gravity 推出 links 的 force/spin，再以 COM 求總 wrench；cargo 使用獨立 mass 和 torso frame offset。
- 它只在 frame gap 0 < dt <= 0.12s 且同一 input key 時延續 history；centre-difference 要兩個連續 intervals，所以 support audit 前幾個 frame 不應假設已有穩定 load estimate。
- normalSupport 根據 raw vertical acceleration、contact share、前一段 stance/flight history、half-sine impulse 與 deficit memory 算 causal normal-support estimate；它限制 transient slew，並保留 unresolved impulse，不允許負接觸或把空中需求硬塞成腳底 support。
- groundSupport 依 sole patches 解 normal pressure：每個 pressure solve 最多 38 iterations；再以最多 20 次 tilt distribution iteration / line search 找 CoP；traction 受 Coulomb friction cone 與 yaw torque constraints 限制。不可行的 force/moment 留在 residual，不回填到 feet。
- ankleWork 呼叫 solveAnkle，將 moment demand 分解成 active/passive/defect/assist residual，並以相鄰時間 samples 的 trapezoidal integration 累積 work。Residual 不是額外 muscle force。
- proximalLoads 以 distal subtree wrench 減去 ground-contact wrench，向 hip/trunk 遞迴；rootDriver 另計 pelvis reference 的 translation/rotation work。

src/dynamics/ankle-mechanics.js、series-fibre.js、calf-load.js 還包括 segment inertia、肌肉 geometry / series-fibre equilibrium 與 activation/rate state；本輪只抽查其核心入口和部分方程，完整肌肉單位／參數來源、所有 branches、parameter fitting、test oracles 仍未完成。

另外，src/dynamics/engine.js 是另一條更廣泛的 pose-contact simulation path：已抽查部分 sections，包含 foot/sole contact、support load、root spring-damper history、兩段腿部 IK、toe-pad deformation、skin re-deform、calf spread 等；整個 file 的完整 caller graph 和每個 state transition 尚未 audit。不得把 support-audit 這條 inverse-dynamics diagnostic path 誤當成 dynamics engine 的全部功能。

### 17.6 Tests / callers / remaining closure

本輪已查得部分 direct consumers：

| Symbol | 已確認 caller/test | 未閉合範圍 |
|---|---|---|
| bodyMomentum | src/dynamics/support-audit.js、tests/dynamics/whole-load.test.mjs | 其他 indirect users、data key edge cases、independent numeric oracle |
| groundSupport | support-audit.js、tests/dynamics/whole-load.test.mjs | complete pad generation, degenerate soles, all residual branches |
| normalSupport | support-audit.js、dynamics tests | cadence/seek/phase reset matrix and independent pulse integral oracle |
| legBalance | src/dynamics/calf-mechanics.js、ankle tests | full parameter provenance and all callers |
| solveAnkle | support-audit.js、calf-mechanics.js、calf-study.js、calf-load.js and tests | muscle geometry, all activation states and impossible-demand edge cases |
| prepareFootLock | src/posing/index.js、src/posing/legs.js | all skeleton variants, toe/sole configurations and callers |
| prepareLegs | src/posing/poses.js、src/motion/footsie-solver.js、src/motion/foot-tests.js and motion tests | full motion clip integration and history semantics |
| createClearance | src/posing/index.js | arm clearance geometry details, surface-relief consumers |
| createRig (Momentum) | src/body/index.js | complete loader/data producer/preset graph and all external consumers |

Tests inspected as source only (not executed):
- tests/rig/body-tracks.test.mjs uses a synthetic 3-bone rig to test non-uniform stretch, helper transforms, track conversion and parent-space rebasing; it can inform a data-independent test design.
- tests/dynamics/whole-load.test.mjs includes synthetic input-body cases for momentum, support phase, contact and residual behavior.
- tests/dynamics/ankle-mechanics.test.mjs and tests/dynamics/series-fibre.test.mjs cover portions of ankle and fibre behavior.
- tests/body/engine.test.mjs requires body/momentum.fmr; this conflicts with the no-MHR/private-model-asset rule and is not a portable native acceptance fixture.

Status after this round: Body/MHR, Rig/Pose and Dynamics are **PARTIAL**, not SOURCE-TRACED. Source code sampling and caller search do not close model-data provenance, full test oracles, presets, UI command graph, all workers, or all motion feature paths.

Humanoit source links (all pinned at b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [Application engine selection / evaluate](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [Momentum body rig](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)
- [Momentum body data loader/evaluator](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js)
- [Epic poser](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/index.js)
- [Affine skin deformation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/deform.js)
- [Shape-dependent skinning table](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/skin.js)
- [Manual joint translation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js)
- [Body momentum / segment inverse dynamics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/body-momentum.js)
- [Ground support / contact wrench](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/support-wrench.js)
- [Causal support impulse](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/support-impulse.js)
- [Support audit composition](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/support-audit.js)
- [Ankle mechanics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/ankle-mechanics.js)
- [Body-track conversion tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/rig/body-tracks.test.mjs)
- [Whole-load dynamics tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/dynamics/whole-load.test.mjs)



## 18. Application / workspace / persistence：從 UI gesture 下沉到 storage backend（first trace）

本節固定使用 Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4。這是跨檔案的代表性追蹤，不是整個 SD-1、SD-8 或全 repository call graph 已完成；本輪只讀取列出的 source 範圍與選定 tests，未執行 tests。

### 18.1 真正存在的啟動入口不是單一 Editor

src/start.js 的 entry table 以動態 import 分派四種入口：editor、body、lab、face。其主要路徑為：

- editor：start.js → app/editor.js → runtime.js / models.js → shell.js / feature modules → studio/stage.js。
- body：start.js → main.js，直接建立 Epic body studio，使用 localStorage 的 forma.preview.* 保存 preview state。
- lab：start.js → lab.js，直接 getEngine / project / calculate，再建立 stage；這是 source-review/lab surface，不等於一般 Editor lifecycle。
- face：start.js → precision/studio.js，是獨立的 face precision editor，有自身 document、undo/redo、localStorage draft 和 stage/viewport。

因此不能把 Humanoit 簡化為「一個 editor class」。至少存在四種 entry workflow；只有 editor 入口完整接入 projectWorkspace、automation session 與一般 project file workflow。body/lab/face 的資料保存與生命周期需個別決定是否屬 Numanoit Option B 的必要功能。

### 18.2 Editor ctx、gesture transaction 與 undo/redo

app/editor.js 建立大型 mutable ctx record，含 project state、UI selection、runtime/model refs、stage/view handles、undo/redo stacks、pending gesture snapshot、saved projects、active origin、feature controllers 與 automation session。其 closure factories/feature binders 包含 bindRuntime(ctx)、projectWorkspace(ctx)、editorSession(ctx)、bindDialogs(ctx)、clothingWorkspace 等。這些不是單一 class inheritance hierarchy；主要封裝形式是共享 ctx + closure-private state + callback injection。

由 source 已讀片段確認的 edit transaction：

1. 第一次 edit 在 ctx.pending 為空時建立 checkpoint（state snapshot + origin）。
2. phase 為 drag 時保留同一 pending checkpoint；中間輸入只更新 state、preview geometry、clothing surface 與 viewport，不逐個新增 undo entry。
3. commit/release 才完成必要的 body/groom/pose/support processing，產生 frozen snapshot，只有與 before snapshot 不同才記錄 undo。
4. abortEdit 會取消 async measurement/preview，還原 pending snapshot，重新 draw/panel/repaint。
5. remember 將 snapshot 推入 undo，最多保留 90 entries，清空 redo，並通知 project recovery state 已變更。
6. travel(dir) 從 undo/redo 移動 snapshot；先處理 garment replacement confirmation，再經 setup() 重建/恢復 engine、stage、clothing、motion、view；成功後移動另一側 stack 並通知 recovery。

snapshots.js 的 freeze() 不是單純 JSON stringify：對 plain object/array 做結構共享，typed arrays 依 bytes 比較後沿用或 slice，非 plain object 以 structuredClone 複製；sameValue() 對 typed arrays、非有限數值、custom serialization 與欄位順序有特別處理。reset.js 另外定義 tab-specific restore projection：只還原該 tab 擁有的 state keys、attachments 和 look keys，避免 reset 破壞其他 tab 的 edits。

這對 native state design 的含義：不要把每個 UI slider 動作都轉成獨立 history object。最低限度要把 gesture begin/update/commit/abort 分成明確 transaction；用 explicit snapshot/delta storage；定義 typed data ownership、history limit、redo invalidation、reset projection、async job cancellation 與 derived-state rebuild order。Numanoit 尚未選定 snapshot 或 command-log 策略，兩者不可在沒有成本／恢復語意比較前先凍結。

### 18.3 Project workspace 是多個 session state，不是多個同時 renderer

projects.js 的 projectWorkspace(ctx) 管理 active workspace 與被暫停的 workspace records；切換時保存/恢復 project state、origin、undo/redo、tab/subtab、collection/query 等編輯上下文。renderer/stage 是目前 active editor context 的資源，不能因 workspace record 存在就推論每個 parked project 都有獨立 GPU scene。previousWorkspace/readWorkspaceProject 另讀取 workspace metadata / project file。完整跨 tab、project switching、park/unpark callers 仍未查完。

projects.js 與 app/project-catalog.js 將儲存後端抽成 projectStore 介面；project-library.js 是 IndexedDB object store wrapper，儲存 projects/assets；storage.js 負責 project state normalization、libraries、bundle/readProject 等資料邊界。這幾層責任不同，不應合併成單一 Project class。

### 18.4 Autosave / recovery 是獨立的狀態機，而且與 Assistant 權限耦合

project-autosave.js 的 queueSave() 只接受具備 .humanoit file、version、folderId，且 active origin 未變、store connected、assistant paired/linked/control/files 權限成立的 ticket。它會先 fingerprint 當前 state 並要求 recovery.ensure(signature)，再排入 pending ticket。schedule/run 管理 deadline、cancel、snapshot、pack、commit 和 failure state。

已確認的時間規則：
- 最早不會早於 queue request 後 3 秒；
- 同一 origin 的完成後 cooldown 至少 10 秒；
- pending batch 最長等待 20 秒，達上限後 sealed snapshot 可先提交，較新的 edit 保留為下一批；
- busy（loading、drag pending、hair preview、compare、clothing draft/baking、dialog、assistant 未 paired 等）時以 500 ms 後再試；
- file/version/folder/origin/authorization 不一致、abort、state fingerprint 不一致時取消，不可把 stale snapshot 寫入目前檔案。

這不是「無條件自動保存」：source 將 autosave queue 與 Assistant pairing/permissions 結合。若 Numanoit 不重建相同 Assistant feature，不應照搬此 dependency；若要保留 autosave，必須重新定義自己的 ticket validity、busy policy、durability、failure recovery 與跨 process conflict contract。

project-recovery.js 是另一條 user-selected legacy rig recovery path：只有使用者選擇 sibling project 才讀 archive；先驗證 rig signature、identity 與附件 SHA-256，並在所有驗證通過後才加入 attachments。assistant-recovery.js 則是另一種 per-tab recovery store：存在獨立 IndexedDB store，以 session/history identity、revision/signature 管理；它不是 project autosave archive，也不是一般 project file。三種機制須分開分類：project autosave、user-directed legacy recovery、Assistant per-tab recovery。

### 18.5 .humanoit archive 與 schema：ZIP container 不是 project state schema

storage.js 的 projectFiles()/bundle()/readProject() 顯示 .humanoit 是 ZIP container，核心內容包括 project.json、可選的 faces.json / lips.json / wardrobe.json、assets/<sha256> 和 thumbnail.jpg。attachments 以 SHA-256 ID 驗證；reader 驗證檔名、entry 數、展開總量、附件完整性與 project budget，並可讀 legacy JSON input。storage.js 同時負責很多 libraries/normalization/migration，故其 735-line scope 不能只視為一個 archive codec。

project-file.js 另提供檔名、大小、GLB header、archive entry 等 validation；project-recovery.js 和 services/projects.mjs 也會讀 ZIP。project-zip-worker.js 將 zipSync 移入 Worker，並以 transferable ArrayBuffer 傳輸結果。Humanoit source 使用 fflate ZIP level 1；這屬其 legacy project format，**不能移植為 Numanoit runtime codec**，也不能因 Numanoit no-compression policy 而假設 Humanoit project file 本身是 raw data。

此外至少要區分以下不同格式／資料通路：

- .humanoit：ZIP project container + JSON documents + content-addressed assets。
- src/state/binary.js：Epic Creator body/face binary state，little-endian，固定 magic/version/model/template dimensions；Reader/Writer class 其實只包 offset/DataView/capacity。它與 .humanoit ZIP 是不同層級，不能把它當成 ZIP entry schema。
- src/state/source.js：按 fingerprint 載入原始 preset source，可能對 gzip bytes 做 gunzip；這與 project ZIP 解包不同。
- src/posing/skin.js：另有 shape-dependent skin table loader/data dependency；不能因 Reader/Writer 的 binary contract已可讀就當成 model-data redistribution 已獲授權。
- HAI1–HAI5、FRMA、FMR1、GLB/OBJ 等又各有獨立 reader/writer；仍須逐項追 manifest、producer、consumer、migration、license。

### 18.6 三種 ProjectStore backend 與實際 OS boundary

目前 source 至少有三種 project backend；介面相似，不代表實作機制相同。

| Backend | source implementation | 已確認責任 | native 下沉方向／待核實 |
|---|---|---|---|
| Browser directory | platform/web/project-store.js、projects.js、handles.js | showDirectoryPicker、IndexedDB 保存 FileSystemDirectoryHandle、navigator.locks、permission reauthorization、File System Access API | 將 directory handle/session object 拆成明確 folder identity、permission/session state、open/read/write ops；Win32 backend 不照搬 browser permission semantics |
| Browser Companion | companion-projects.js、companion.js | 對已配對 Companion 發 project requests；僅使用者配置 Companion Projects folder 時可用；共享 project store 介面 | 另列為 OPTIONAL remote adapter；協定、pairing/auth、disconnect/cancel 必須先分類，不能混進 local file kernel |
| Local development service | services/projects.mjs | 僅接受 loopback/local origin；檢查 path/name；O_NOFOLLOW/O_NONBLOCK 開檔；metadata/version conflict；temporary file、lock、rename/atomic create；Windows rename busy 時 retry | Win32 file API 對應必須逐項對照 CreateFile flags/share modes/reparse-point protection/lock/replace semantics；不可把 POSIX O_NOFOLLOW/rename 行為直接假定等價 |

Browser projects adapter 會用 Web Crypto SHA-256 對 project bytes 做 fingerprint，採用 createWritable({mode:'exclusive'})，先 stage/verify，然後 close，再回讀確認內容。project-store.js 的 navigator.locks 是跨 tab write serialization；它不等於 Companion 或 local service 的 file lock。

services/projects.mjs 的 revision 以 filesystem metadata stamp 加 SHA-256 revision bookkeeping 檢測外部 edits；保存時先以 exclusive temp file 寫入，再在 expected version 存在時取得 per-file lock、重新檢查 revision、rename 覆蓋；新檔使用 link 避免覆蓋既有名稱。Windows rename 遭 EPERM/EACCES/EBUSY 時按有限次數重試。這是 Node/Vite local dev service 的實際策略，不是已證實的 Win32 kernel implementation；要移植需另外查 Windows filesystem semantics、reparse points、share modes、durability/flush、atomic replacement、cross-process locking。

### 18.7 去物件化對照：只把 wrapper 還原為資料與生命週期

| Humanoit wrapper / object | 實際隱藏內容 | 候選的 explicit native representation（尚非凍結 API） |
|---|---|---|
| editor ctx | project state、UI state、engine cache、renderer refs、history、async task、callbacks 混在同一 aggregate | 分離 editor_document、editor_selection、workspace_session、engine_workspace、renderer_resources、async_job_table |
| bindRuntime(ctx) / closure cache | loaded engine promise、base files、asset identity、blend plan、LRU cache | 明確 engine_cache records、asset table、key/index、load state/error；將 asynchronous loading 留給 platform scheduler |
| projectWorkspace(ctx) | active + parked state、origin、history、selection、autosave hooks | workspace array + active_index；每個 workspace 保存 document/history/origin metadata；active renderer 資源獨立 |
| ctx.edit / remember / travel | gesture lifecycle、checkpoint、preview、commit/abort、undo/redo | transaction_begin/update/commit/abort；snapshot/delta pool；explicit undo cursor |
| projectAutosave closure | pending/sealed ticket、timer、weakmap failure/last completion、abort controller | fixed ticket records + monotonic deadlines + cancellation tokens + revision/fingerprint state |
| projectStore adapter | browser/Companion/local IO dispatch、permission、conflict/version | platform-neutral project ops contract + Win32-specific file handle implementation；adapter 僅在必要處 dispatch |
| Reader / Writer class | byte span、cursor、bounds checks、fixed buffer | reader_cursor {data,size,offset}; writer_cursor {data,capacity,offset}; bounded scalar read/write procedures |
| Three.js scene objects | camera/material/geometry/renderer/controls/resource lifetimes | CPU geometry arrays + explicit render packets/resource IDs + D3D11 resource owner/pass state |

這張表是去物件化候選映射，不代表已確認 C ABI、memory layout、threading contract 或 native renderer design。尤其不能將 JavaScript Promise、WeakMap、DOM event、FileSystemHandle、Three.js object 逐一照名字翻成 C struct；先定義真正需要保存的狀態與操作，再決定是否需要 ID/index/resource table。

### 18.8 相關 tests 與 coverage 邊界

本輪確認存在以下 test files，並閱讀了部分內容／測試名稱：
- tests/app/projects.test.mjs：local projects service、revision conflict、stale tab、symlink/path、GLB create 等。
- tests/app/project-autosave.test.mjs：autosave/recovery transaction、deadline、abort、conflict、duplicated tab。
- tests/app/legacy-project.test.mjs：legacy rig migration、identity recovery、embedded attachments。
- tests/app/project-size.test.mjs：ZIP project budget、attachment SHA、Worker transferable archive。
- tests/platform/project-store.test.mjs、tests/platform/web.test.mjs：browser folder/Companion adapter、permission、file conflict、static allowlist。
- tests/companion/projects.test.mjs：Companion projects service configuration/auth/path boundary。
- tests/state/binary.test.mjs：Creator body/face binary round-trip/version/truncation/malformed data。
- tests/platform/start-editor.test.mjs：local editor port/worker serve boundary。
- tests/character-runtime/project-migration.test.mjs：private compatibility migration and verified records。

以上是 test-source inspection，不是執行結果；部分 tests 會讀取 Humanoit local/private Epic assets。不得把它們當作 Numanoit 可攜 fixtures，也未執行任何 test。Numanoit 應使用自己生成的 synthetic project bytes、synthetic attachments、fault-injected IO backend、independent SHA/round-trip/conflict oracles。

### 18.9 本節結論與尚未閉合項目

- 本輪已把 Editor state/gesture、workspace/history、autosave/recovery、project schema、browser/Companion/local backend、Creator binary cursor 分出不同責任層。
- 這些 source 顯示 Humanoit 的大量「物件導向封裝」其實是 closure/context 聚合、adapter objects 和 resource wrappers；真正數值資料多數已是 plain object/typed arrays。Native rewrite 的核心是顯式 state ownership、job lifetime、transaction boundaries、file-system semantics，而不是機械式把 class 改成 struct。
- App/Workspace/Project lifecycle 目前只能標 PARTIAL：尚未逐一追完所有 UI event callers、命令註冊與 dispatch、MCP permission transitions、project switching races、all settings/preferences, every storage writer/reader/migration, every asset producer/consumer、all worker/service edges、all tests。
- SD-0 3,097 entries 的內容分類仍未完成；Hair/Clothing 完整流程亦未閉合；global gate 仍未通過。任何 Numanoit production implementation 繼續禁止。

Pinned source links:
- [start.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/start.js)
- [editor.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/editor.js)
- [runtime.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/runtime.js)
- [models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [projects.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/projects.js)
- [snapshots.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/snapshots.js)
- [reset.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/reset.js)
- [project-autosave.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-autosave.js)
- [project-recovery.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-recovery.js)
- [assistant-recovery.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/assistant-recovery.js)
- [storage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [legacy-project.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/legacy-project.js)
- [project-file.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [web project-store.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/project-store.js)
- [web projects.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/projects.js)
- [Companion projects adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/companion-projects.js)
- [local projects service](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/projects.mjs)
- [automation session](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/automation/session.js)
- [automation files](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/automation/files.js)
- [Creator binary state](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [Creator source fingerprint](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/source.js)
