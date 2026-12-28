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
4. 基礎 body model slice 能由明確的參數輸入產生 deterministic geometry；若核准的 Momentum Human Rig 資料尚未取得，先以 synthetic reference model 驗證資料流，**不得宣稱與 Humanoit/MHR parity**。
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

## 3. Momentum 最底層資料與運算順序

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

**資產可用性阻塞：** 本次 recursive tree 查核，public/body/ 只見 LICENSE.txt 與 NOTICE.txt；未發現 momentum.fmr。Packer 的預設來源是使用者本機 ~/Humanoit/PrivateAssets/Models/Momentum/assets/{rig.npz,lod0.npz}，不是可從 Humanoit 公開 repo 直接 build 的 tracked input。故 MHR model data acquisition、exact hashes、redistribution permission 和生成流程仍是 BLOCKED/PENDING；在此之前只能用 synthetic fixtures 驗證 parser 與演算法。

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

這表示 C implementation 至少要拆為 nm_mhr_parameters、nm_quaternion、nm_skeleton_fk、nm_skin_palette；不要建立一堆 C++-style Joint classes 或每個 vertex 各自 heap object。Parents 順序、根 joint 特例、quaternion normalization、scale composition、inverse-bind convention 和 matrix row/column memory order必須有獨立 fixtures。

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
| NmMhrData | FMR descriptor、base vertices、indices、baseIndex、8 weights/joint ids、parents、offsets、inverse bind、packed shape/pose arrays | immutable asset owner |
| NmMhrWorkspace | identity mesh cache、local channels、FK arrays、quaternion/affine palette、features/hidden/corrective scratch | solver instance; preallocated |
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
| fflate@0.8.4 | zipSync/unzipSync for .humanoit; package source src/index.ts | Do not port TypeScript implementation. Evaluate zlib for gzip/raw DEFLATE and implement a bounded ZIP32 container layer that understands central-directory/local-header consistency. |
| zlib 1.3.1 | not used by Humanoit as npm package; native replacement candidate | Candidate for gzip (.fmr), raw DEFLATE streams in ZIP, CRC/adler functions. Use upstream C source; pin release commit; compile source into Numanoit build. No binary runtime dependency. |
| yyjson | native replacement candidate for FMR/project JSON manifests | C89 parser/writer with one header and one C source. Use read-only immutable DOM or token walk; explicitly reject duplicate schema keys, unexpected fields, extreme nesting and non-finite numbers at application layer. |
| cgltf 1.15 | native replacement candidate, not a Humanoit package dependency | C99 single-header glTF 2.0/GLB parser and validator; use for import/accessor decoding only after validating extensions/buffers. It does not provide a complete exporter; writer remains a separate module. |
| three-mesh-bvh@0.9.5 | picking, nearest surface/contact/overlap consumers | Not required for the first static draw. Later implement C BVH or compare a C library; keep brute-force reference for correctness. Do not port the JS class tree. |
| meshoptimizer@0.25.0 | simplify game meshes, scan reduction, garment preview patches | Postpone with those workflows; any later native choice must have actual C API/source, license, and quality tests. |
| acorn@8.19.2 | safe parser for generated JS literal tables | Native format should be JSON/binary; do not embed a JavaScript parser/evaluator. |
| @mediapipe/tasks-vision | browser WASM face/pose inference | Not part of core geometry or renderer; omit from first milestone and retain manual edits. |
| React / scheduler / lucide | Wizard and selected UI components | Rebuild required UI controls natively; not runtime dependencies. |

### 6.1 Verified upstream source records

- [fflate package.json](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/package.json) states version 0.8.4 and MIT; [src/index.ts](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/src/index.ts) is TypeScript. Upstream commit: cdd3dcc97a2441145b8195fdf11119e9275e95c4 (2026-12-07).
- [zlib 1.3.1 zlib.h](https://github.com/madler/zlib/blob/v1.3.1/zlib.h) describes gzip and raw DEFLATE support; [inflate.c](https://github.com/madler/zlib/blob/v1.3.1/inflate.c); [LICENSE](https://github.com/madler/zlib/blob/v1.3.1/LICENSE). Tag commit: 51b7f2abdade71cd9bb0e7a373ef2610ec6f9daf (2024-01-22). zlib license is its own permissive license, not MIT.
- [yyjson README](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/README.md), [yyjson.h](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.h), [yyjson.c](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.c), [LICENSE](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/LICENSE). README describes ANSI C / C89; source commit 40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc (2026-12-24), MIT.
- [cgltf.h](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/cgltf.h) declares version 1.15 and C99 single-file implementation; [LICENSE](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/LICENSE). Commit 85cd62382dfea638278962690cf515023f33ed00 (2026-02-02), MIT.
- [miniz.h](https://github.com/richgel999/miniz/blob/347653fb1b4dec254f71cebe3b6ca40fdaeab458/miniz.h) describes DEFLATE/ZIP, and explicitly notes no gzip header support in the zlib-style API. It is therefore not selected as the direct FMR gzip replacement. This does not assert that a custom gzip wrapper is impossible; it avoids adding a custom format wrapper when zlib already supports gzip.
- [Three.js r181 source](https://github.com/mrdoob/three.js/tree/r181), release commit f265b19cceb299184bcc26653ad53452c4349e70; Humanoit lockfile resolves Three 0.181.2.

All candidate C libraries remain **not vendored / not built / not linked**. Before adoption: pin exact source, retain license and notices, inspect compile-time configuration, audit allocator callbacks and integer types, compile under UCRT64 C11, run their relevant test suites, inspect PE imports, and check security advisories. zlib/yyjson/cgltf are recommendations based on inspected public source—not yet approved dependency lock.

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
| nm_compress.c/.h | zlib gzip/raw DEFLATE wrappers, strict output limits | no archive path extraction |
| nm_mhr_archive.c/.h | FMR1 header/descriptor parse and typed spans | no project ZIP handling |
| nm_mhr_solver.c/.h | Momentum params, shape, FK, corrective, 8-weight LBS, fairing stages | no renderer API calls |
| nm_project_zip.c/.h | ZIP central directory, limits, entry lookup, CRC/DEFLATE, project schema bridge | no generic extract-to-filesystem |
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

1. FMR parser: valid minimal FMR1; bad magic; unsupported version; truncated header/payload; unknown array kind; duplicate descriptor/key; misaligned offset; offset/count multiplication overflow; span overlap; excessive counts; truncated gzip; wrong checksum; expanded-size limit.
2. Mesh: one triangle with known RH/Y-up/+Z normal; degenerate triangle; isolated vertex; UV seam duplicates; welded/render index correspondence; bounds with negative/large coordinates.
3. Quaternion/FK: identity, 90° axis rotation, parent-child translation, non-unit quaternion rejection/normalization rule, scale composition and singular inverse bind.
4. Packed shapes: one nonzero channel/span, quantization extremes, signed values, zero scale and accumulation order.
5. Corrective network: deterministic sparse row/column fixture, ReLU negative/zero/positive cases, exact shape count.
6. Skinning: identity palette and one/two/eight nonzero influences; verify all eight are evaluated and output is finite.
7. Solver end-to-end: fixed controls/pose produce expected bounds, positions, normals and joint locations. Compare with a pinned JS-generated golden fixture only if the exact input model data is licensed and available; otherwise use independently specified synthetic data and label it as algorithm smoke coverage, not Humanoit parity.
8. Renderer: static indexed triangle; resize/recreate; shader bytecode/layout failure; resource partial-init unwind; device removed/reset; shutdown with outstanding CPU upload completion.
9. Persistence: .humanoit adversarial archives, duplicate entries, traversal paths, CRC mismatch, ratio/size limits, unsupported extensions, SHA mismatch, atomic-save interruption and project reopen.
10. Debug and Release: same invalid-input cases must reject the same data; only diagnostic detail may differ.

No golden output, timing or performance number is asserted until tests are created and run.

## 10. Blockers and unresolved decisions

- Humanoit public Git tree does not track the generated `momentum.fmr`; its packer reads local MHR v1.2.2 `rig.npz` and `lod0.npz`. Meta's official MHR v1.2.2 release metadata lists the common bundle (`rig.npz`) and LOD0 bundle (`lod0.npz`) with sizes/digests, so an upstream source has been located. The bundles have not been downloaded or locally re-hashed in this work; their embedded `LICENSE.txt`, exact NPZ contents and redistribution conditions remain pending.
- Whether Option B's first Body/Face milestone uses Momentum as the only initial engine or must also load Epic-format projects remains a separate scope/compatibility decision. This audit recommends Momentum as the first algorithm source, not a claim of Epic parity.
- .humanoit read-only import vs native format-only policy is still not explicitly selected by the user. Option B selection alone does not resolve this.
- Exact ZIP feature subset, ZIP64/data-descriptor support, extension policy and legacy schema migration require fixture inventory before code.
- zlib/yyjson/cgltf are inspected candidates only; no vendoring or compile tests exist.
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


## 12. Meta MHR / PyMomentum upstream lineage boundary

This document audits the **Humanoit downstream path** and its native translation implications. It does not claim a complete audit of Meta's MHR or Momentum/PyMomentum implementations. Their source relationships, pinned versions, field-level investigation procedure and MHR-TRACE-READY gate are specified in [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md).

Initial pinned upstream refs:
- [Meta MHR v1.2.2](https://github.com/facebookresearch/MHR/tree/v1.2.2), commit `137525d1f27011afe65e475b9b3071518d43f954`.
- [Meta Momentum/PyMomentum v0.1.114](https://github.com/facebookresearch/momentum/tree/v0.1.114), commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`.
- [Humanoit 1.4.0](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4).

Important distinction:
- MHR pure-Torch evaluation (`mhr._model.MHR` + `mhr._torch_rig.TorchCharacter`) and MHR PyMomentum-backed evaluation (`mhr.mhr.MHR` + `pymomentum.torch.character.Character`) are separate implementations. Meta's v1.2.2 parity test compares them on real assets; neither may be confused with Humanoit's JavaScript port.
- `scripts/body/pack.py` converts Meta's NPZ arrays into Humanoit FMR1. `src/body/rig.js` evaluates that repacked data; `src/body/index.js` adds Humanoit-specific shaping, fairing, normalization and rendering preparation.
- The MHR v1.2.2 release lists `mhr-assets-v1-common.zip` and `mhr-assets-v1-lod0.zip`; release metadata exists, but the local binaries and embedded asset license were not verified in this task. Therefore the old statement "no upstream asset source found" is no longer accurate; the remaining blocker is local byte/license verification and full numerical lineage, not absence of a public release link.

Do not freeze the final C Momentum solver contract or claim MHR parity until the upstream trace plan's MHR-TRACE-READY gate has passed.
