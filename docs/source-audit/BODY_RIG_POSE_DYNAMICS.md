# Humanoit 下游 source audit：Body / Rig / Pose / Dynamics

文件職責：集中保存 body/MHR 下游使用鏈、Epic/Momentum engine 分流、rig/pose consumers、geometry kernels 與 dynamics source evidence。Meta MHR/PyMomentum 的上游 primitive 語意仍只以 MHR_SOURCE_TRACE_PLAN.md 為準。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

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

**Facade / engine split and runtime caller closure (2026-12-29 source read).** `src/app/models.js::getEngine(key,onProgress)` keeps one Promise per engine key in a module-local object; a rejected Promise is removed so a later request can retry. The `epic` branch calls `loadEpic({native:false})`; every other key currently takes the Momentum branch, dynamically imports `src/body/index.js`, calls `loadBody`, then returns a shallow adapter record with engine label, UI control descriptors, presets/poses and `triangles = data.indices`. This facade does not make the two engines equivalent.

`calculate(body,s,extra)` selects the appropriate evaluator by `s.engine`. For Momentum it merges defaults and project targets, builds a 130-element `Float32Array` of manual pose deltas from numeric angle keys (degrees converted to radians), forwards named-joint angle edits and translations, and calls `body.evaluate(values,pose,options)`; Epic instead forwards its separate option record to `body.evaluate`. Foot-contact setup is also conditional on body soles / requested contact. The wrapper is state-to-solver translation, not a numerical kernel.

The current GitHub code-search results for `rigControls` show the record is created by `body/index.js`, returned on the model, and directly inspected by `tests/body/engine.test.mjs`; no additional application consumer was found in that search pass. Treat it as diagnostic/introspection metadata unless a later complete call-graph pass identifies a UI consumer. This negative search result is not a proof that no indirect/reflection consumer exists.

Additional source:
- [body/parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js)
- [body/pose-data.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/pose-data.js)
- [body/rig-controls.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig-controls.js)
- [scripts/body/poses.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/poses.py)
- [tests/body/engine.test.mjs](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/body/engine.test.mjs)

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

`readArchive({url,onProgress,signal,bytes})` 的實際順序是：若傳入 `bytes`，以 bytes 建立 stream；否則明確 URL 走 `fetch`，預設路徑走 `packFetch(new URL('body/momentum.fmr', document.baseURI))`；對 response body 經 `DecompressionStream('gzip')` 後再交給 `unpack`。Reader 以 `DataView` 讀 magic／header length，以 `JSON.parse` 取得 descriptors，再建立指向同一 decompressed ArrayBuffer 的 typed-array views。它驗證 format、header 上限與對齊、kind allowlist、offset/count 為 safe non-negative integers，以及上列主要 topology dimensions；typed-array constructor 另會拒絕其本身不允許的 byte alignment／越界 view。這份 legacy reader 並沒有在 JS 層逐項證明所有 descriptor 無重疊、無重複語義欄位、所有 payload 數值 finite 或每個 array count 都符合完整 schema；不可把固定幾個 dimension checks 誇大成完整 hostile-input validator。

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

src/body/parameters.js 定義 29 個使用者 controls，分 Body、Torso、Legs、Arms、Head 五組；height 預設 173 cm、範圍 145–210，其餘 controls 預設 0、範圍 -100–100、step 1。normalized() 將數值夾在範圍內，除 height 外都乘 0.01。configure() 把 controls 轉成 204 個 rig parameter channels，並建立 45 個 identity coefficients；有些 controls 同時影響 basis coefficient、骨長／關節通道與姿勢修正，不能簡化成「一個 slider = 一個 morph target」。

`pose-data.js` 是 runtime 讀取的靜態角度資料，包含 13 組各 9 個 scalar 值的方向匹配結果。它不是獨立手寫的通用 pose library：`scripts/body/poses.py` 讀取外部 `MHR_ASSETS_DEST/assets/rig.npz`，從 parameter transform、joint offsets、parents、prerotations 和 limits 建立 FK，使用 SciPy `least_squares` 對手臂／腿段方向與足部 yaw 做 bounded fitting，加入 reference regularization 後輸出五位小數，再寫成 `pose-data.js`。因此 runtime 使用的是生成後資料，而不是在每次 pose evaluation 時呼叫 SciPy。這些角度資料有 MHR rig asset provenance；Numanoit 不應複製這些靜態 arrays，需以自有 skeleton／方向目標重新建立並生成自己的 pose data。

`rig-controls.js::describeRig(data)` 把 `parameterNames/limits/jointNames/paramRow/paramCol/paramData` 轉成 frozen descriptor array：以 index ranges 命名 group、按 axis table 解釋 row、按 sparse column 建立 parameter-to-joint target lists，並以 index 範圍標示單位。它不做 FK、skinning 或 constraint solving；是 sparse rig metadata 的人類可讀 view。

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
11. Return the body instance's reusable frame-result buffers to the caller.

**Closure state and buffer lifetime.** `createBody(data)` allocates `anchor`, `weldedIndices`, `shape/rest/v/n`, parameter/identity scratch, output record `m`, and the `cache/scale/floor` state once, then returns a plain record containing data plus `evaluate/evaluateRaw` functions. `createRig(data)` similarly captures its 127-joint transform arrays, local channels, 750 pose features, 3,000 hidden values, corrective scratch, identity-mesh cache and rest/posed states. These closures are the actual state owners; the returned functions mutate captured arrays and do not construct a fresh solver object per frame.

The `m` result object and its typed-array fields are allocated once by `resultBuffers()`; `finish()` overwrites those arrays and returns the same `m` object. Therefore a later `evaluate()` or `evaluateRaw()` invalidates the previous contents even if the JS object identity is unchanged. Any consumer retaining a historical frame, passing data to an asynchronous worker, or comparing after another evaluation must copy/transfer an owned buffer or validate a generation token. This replaces the earlier, over-broad description of the result as immutable.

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

## 12. Meta MHR / PyMomentum source boundary

This document audits Humanoit downstream consumers. Upstream source semantics and implementation differences are tracked in [MHR_SOURCE_TRACE_PLAN.md](../MHR_SOURCE_TRACE_PLAN.md); the no-asset native extraction approach is authoritative in [NATIVE_REIMPLEMENTATION_PLAN.md](../NATIVE_REIMPLEMENTATION_PLAN.md).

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
- Momentum C++ primitive 的資料表示、參數順序、TRS composition、FK precondition、skin-weight layout、LBS 與 source 註解不一致處，唯一詳細記錄見 [MHR_SOURCE_TRACE_PLAN.md §4.1–4.2](../MHR_SOURCE_TRACE_PLAN.md)。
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

### 17.3 Epic pose pipeline：Three.js object wrappers → explicit typed-array kernels

`src/epic/index.js::loadEpic` creates the Epic pose closure with `stanceSolver(data, createPoser(data))`. This is separate from Momentum's `src/body/rig.js::createRig`; the two engines must keep their own joint/skin schemas and numerical behavior.

The full `src/posing/index.js::createPoser` path is now read down to the actual array writes:

1. **Workspace / ownership.** One poser instance owns per-joint `Quaternion[]` (`q/world/bind`), `Vector3[]` (`origin`), `Matrix4[]` (`mat`), a `Float64Array(count*12)` affine palette, a `Float64Array(count*9)` channel buffer, and reusable vector/quaternion/matrix scratch. The public result arrays are Float32 for positions/joints/rotations, while pose channels and the affine palette use Float64. These buffers are reused across calls; a native port should make this workspace explicit rather than allocate a graph of per-joint objects.
2. **Local transform and frame selection.** `forward(rest)` reads bind positions and rotations. The translation/control frame is `segmentDrivers[i] ?? parents[i]`, not necessarily the FK parent. When it differs from the joint, the bind-frame offset and rotation are transformed by the inverse bind rotation of that control frame. The channel delta `d[9*i..]` is then applied: translation adds to XYZ, scale is `1 + d[6..8]`, and the local rotation is `bind * q[i]`. `Matrix4.compose(t,r,s)` constructs the local affine transform.
3. **FK and palette.** For a non-root joint, the world matrix is `parentWorld * local` via `premultiply(parent)`; the world quaternion is accumulated in the same parent-before-child order and normalized before writing the Float32 `rotations` array. After all joints are evaluated, the code reuses each matrix to form `world * inverse(bindTransform)`; the first three matrix rows are copied into 12 Float64 coefficients per joint. The bind inverse uses unit scale at the origin joint, while the posed local matrix can contain non-uniform scale. Do not replace this with quaternion-only skinning: ancestor non-uniform scale can produce shear, and all 12 affine coefficients are intentionally retained.
4. **Corrective evaluation.** `createCorrectives` constructs driver solvers from sparse solver data. It groups sparse output rows into linear channels and per-joint quaternion columns; uses twist/swing projection, radial kernels, an inverted interpolation matrix and per-driver weights; writes linear offsets and pre-multiplies corrected quaternions; then redistributes swing/twist into corrective helper joints. Its LU-like factorization has Float32 rounding points (`Math.fround`), scaled pivot selection and a (10^{-12}) degeneracy guard. These are observable semantics, not an invitation to substitute a generic least-squares solver.
5. **Affine skinning.** `bindDeform` captures each `Matrix4.elements` reference once. For each vertex it first reads source (x,y,z), then walks the CSR range `offsets[i]..offsets[i+1]`; each influence reads joint index and weight and accumulates three rows of the 3×4 affine matrix:
   `u += f*(m[0]*x + m[4]*y + m[8]*z + m[12])` (and corresponding Y/Z rows). It writes one output triple after the row is complete, so the source explicitly permits `src` and `out` to alias. It preserves all twelve coefficients and every supplied influence.
6. **Post-solve correction order.** On active support poses, `prepareFootLock` may adjust the opposite leg against the actual posed soles. `clearance.placeArms` then corrects arm/body overlap (except sitting); if either adjustment or a manual edit occurred, the saved channel state is restored and the full corrective → FK → deform solve runs again. Optional `clearance.relief` then edits the surface/palette. Grounding is last: the minimum Y across all vertices is subtracted from positions and joints (and from captured local TRS when present). Reordering these stages changes output.

**Object-removal boundary.** Three.js `Vector3`, `Quaternion` and `Matrix4` are convenience containers/operation wrappers around arithmetic. The migration contract is the exact storage layout, multiplication order, normalization, zero/degenerate behavior, aliasing, precision, matrix column-major convention and shear preservation—not the class names. In this path, the innermost deform loop is already scalar/typed-array code; the remaining object overhead is concentrated in FK setup, per-joint transforms and temporary vectors/quaternions. A minimal native workspace should represent those as contiguous arrays and explicit scratch, then compare each stage independently.

Three.js is pinned by Humanoit's package manifest to `three@0.181.2`; the corresponding upstream r181 source commit inspected was `f265b19cceb299184bcc26653ad53452c4349e70`. Relevant contracts checked in `Vector3.js`, `Quaternion.js`, `Matrix4.js` and `Euler.js` include: `applyQuaternion` using the two-cross-product form (unit quaternion assumed); `multiply` = this·q and `premultiply` = q·this; `setFromUnitVectors` has an antiparallel branch at (1 + dot < 10^{-8}); zero-length quaternion normalization returns identity while zero Vector3 normalization remains zero; `Matrix4` is column-major; Euler conversion has order-specific branches and a gimbal threshold. These edge cases must be fixtured before replacing Three.js.

### 17.4 Epic shape-dependent skin weights：sparse data → predictor → bounded CSR rows

`src/posing/skin.js::loadPoseSkin` validates the Epic pose-skin component before creating typed-array views. At the pinned source it expects 54,412 vertices, 342 bones and 243,038 sparse influence entries; each entry carries 16 Float32 coefficients (one bias plus 15 global body coordinates). The runtime loader can obtain this component through a direct component reader or a gzip package path. This binary/table is model data, not a general-purpose algorithm license.

`skinForShape(data)` captures a reusable output workspace and caches against the exact 15-value global-coordinate vector and the table identity. For each source influence it computes either the learned predictor output or the explicit affine form (w_j = c_{j,0} + \sum_{k=1}^{15} c_{j,k}g_k). It drops values below 0.005, keeps at most 12 strongest entries in descending order (insertion into the row), falls back to the original first influence if a row becomes empty, then normalizes the retained row by its sum. The result is CSR: `offsets`, `jointIds`, `weights`. Optional `balanceSkinRow` redistributes small weight increments between the tied strongest group and the rest, using a Float32-representable (2^{-24}) or (2^{-25}) step while preserving rank order.

The learned path is a low-rank linear predictor, not an opaque neural runtime: `src/character/student.js::predict` computes encoder features over `cols × rank`, then decoder accumulation over `rank × rows`; `jacobian` materializes the exact linear derivative, storing it as Float32, while `jacobianRow` applies `Math.fround`. `src/posing/solver-data.js` selects direct component, worker data or decoded generated tables; `src/posing/decode-solver.js` gunzips a base64 packed table into Uint16 row/column arrays and a Float32 basis. `src/character/centered.js` restores CSR channel routing and centers predictors. These loader/data-selection layers are boundaries to document, not numerical kernels to conflate.

Do not mix this Epic shape-dependent skin contract with Momentum's 127-joint / fixed 8-influence rig in §17.2. Do not copy the package binary, trained coefficients, table generator or decompression/loading path into Numanoit without independent provenance and rights review. Source readability does not establish redistribution permission. The full producer/exporter lineage and the complete upstream rights chain remain OPEN.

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

Direct consumers and tests are distinguished by solver responsibility; similarly named leg operations are not interchangeable.

| Symbol / layer | Verified callers or tests (source read) | Still open |
|---|---|---|
| `prepareLegs` | `src/posing/poses.js`; `src/motion/footsie-solver.js`; `src/motion/foot-tests.js`; `tests/motion/footsie-track.test.mjs` | All clip variants, support history and every preset/caller branch |
| `prepareFootLock` | `src/posing/index.js::createPoser` active support-pose path; definition in `src/posing/legs.js`; indirectly covered by `tests/posing/solver.test.mjs` | Both engine skeleton variants, all sole configurations, whether every threshold branch has an independent oracle |
| `createClearance` | `src/posing/index.js::createPoser` | Every arm pose / topology branch, relief consumers, all correction and relax invariants |
| `poseDrag` | `src/app/pose-gizmo.js`, `src/posing/support-lock.js`, `src/posing/contact-pose.js`; `tests/posing/ik.test.mjs`, `tests/clothing/fitted.test.mjs` | All indirect callers, full editor command/undo path, non-epic/non-momentum skeleton adapters |
| `boneTwist` | `src/app/pose-gizmo.js`; `tests/posing/ik.test.mjs` | UI gesture lifecycle and all bone-name/paired-joint variants |
| `footsieSolver` | `src/motion/frame.js::animateIdentity`; `src/motion/footsie.js`/track; `tests/motion/footsie-track.test.mjs` | Loader ownership, all capture variants, all time-seek/replay transitions and platform paths |
| `footTestSolver` | `src/motion/frame.js::animateIdentity`; definition in `src/motion/foot-tests.js` | Full set of test clips, heel-sit path, integration with frame caching and contact |
| `bindDeform` | `src/posing/index.js::createPoser`; `src/posing/deform.js` | Independent aliasing/shear fixture, malformed CSR rows and all alternate skin producers |
| `createCorrectives` | `src/posing/index.js`; `src/posing/correctives.js`; generated `solver-data.js` | Solver-data producer, every driver/radius/cut and numerical oracle/rounding boundary |
| `skinForShape` / `predict` | `createPoser`, `loadPoseSkin`, `student.js`, `direct.js`; `tests/posing/solver.test.mjs` | All generated predictors, binary lineage, direct/worker routing and rights |
| `bodyMomentum` | `src/dynamics/support-audit.js`, `tests/dynamics/whole-load.test.mjs` | Other indirect users, data-key edge cases, independent numeric oracle |
| `groundSupport` | `support-audit.js`, `tests/dynamics/whole-load.test.mjs` | Complete pad generation, degenerate soles, all residual branches |
| `normalSupport` | `support-audit.js`, dynamics tests | Cadence/seek/phase-reset matrix and independent pulse-integral oracle |
| `legBalance` / `solveAnkle` | `src/dynamics/calf-mechanics.js`, `calf-study.js`, `calf-load.js`, ankle/fibre tests | Full parameter provenance, activation states and impossible-demand edge cases |
| `createRig` (Momentum) | `src/body/index.js` | Complete loader/data producer/preset graph and all external consumers |

### 17.7 Interactive IK, support fitting and Footsie: do not merge their solvers

Three different leg/pose mechanisms are now evidenced:

1. `prepareLegs` is a preset/motion support solver. It builds two sole patches from bind-space anchors, solves the left and right hip–knee–ankle chains against a common plane, and writes channel deltas. It is used by named stance configuration and motion captures.
2. `prepareFootLock` is a post-skin support correction. It compares the actual posed lowest sole heights; below an absolute gap of 0.0002 m it does nothing. Otherwise it length-preservingly reconstructs one leg's knee from the existing upper/lower segment lengths, then converts the adjusted world rotations back into local rest-relative Euler channels. It runs in the Epic poser only for support poses selected by that caller.
3. `poseDrag` is an interactive authoring solver. `src/posing/ik.js` handles a two-link limb, a middle-joint hinge, hip pivot/paired movement, torso distribution and generic parent-joint rotation. It snapshots the actual posed frame, respects camera/reference planes, clamps reach/bend, supports mirrored edits and retains ground-height state. It is called from the pose gizmo, support-lock fitting and contact-pose fitting; it is not a synonym for either stance solver.

The Footsie path is its own motion capture and support solver: `frame.js::animateIdentity` selects `footsieSolver`; that function prepares `prepareLegs`, folds and foot-contact evaluators, derives ankle/ball targets from sampled feet and per-side load, performs a first rig solve, computes a separating plane from seven transverse slopes, fits sole clearance/heel sink, performs a second rig solve, then applies contact and returns pressure/load metadata. `footsieTrack` validates packed frame metadata and quaternion rows, interpolates quaternion channels with `Quaternion.slerpFlat`, and carries previous-load history. `frame.js` also selects the separate `footTestSolver`; its source was read, but the full frame integration/caller graph was not.

Lower-level source contracts now observed include: `src/math/mesh.js` triangle-area-weighted normal accumulation and CSR topology construction (neighbor multiplicity/order are retained); `src/posing/deform.js` alias-safe scalar 3×4 affine accumulation; `src/body/rig.js` Momentum's separate 127-joint scalar FK/palette and fixed eight-influence path; `src/body/shape.js` cubic ring interpolation and scalar anatomical sculpt; `src/character/student.js` low-rank predictor/Jacobian loops; and `src/posing/correctives.js` f32-rounded pivot/kernel math. These are the current verified peel-down endpoints, not a claim that all engine callers, binary producers, or external model data have been traced.



### 17.8 Motion playback, retargeting, capture branches and secondary dynamics: lower-layer continuation

Pinned baseline for every Humanoit path in this section: `azakhary/humanoit`b802c2a8429c640fa871c23e3491e76a5778f9f4`. This is a source inspection at the pinned commit; no Humanoit test or build was executed.

#### 17.8.1 `animateIdentity`: integration facade and frame-state lifetime

`src/motion/frame.js::animateIdentity` is not a single animation kernel. It is the composition point for clip sampling, internal/external retargeting, the Epic poser, capture-specific solvers, face playback, toe relaxation, secondary tissue motion, lower-leg response, contact, normals and project-pose serialization.

The state transition observed in the full source is:

1. Derive body/face participation from `clip.body`, `bodyTrack`, `faceTrack`, `clip.external` and `clip.footTest`.
2. Construct the clip sampler against the currently loaded rig. For a body track, construct the poser and choose either the clip's external `bind` function or the internal retargeter.
3. Choose exactly one capture branch, in precedence order: seated, Footsie, then foot-test. These solvers are not interchangeable merely because each returns a posed frame.
4. Allocate a 9-scalar-per-joint Float64 channel array and a position-sized Float32 normal scratch array. Bind optional air-toe and soft-body state to this preview instance.
5. For each absolute-time sample, clear channels, sample keys, update face channels, convert the source track, run the selected capture or poser, apply secondary motion, then lower-leg/contact/knee corrections and normals.
6. `pose()` requests the ordinary completed sample; `forDynamics()` requests a deferred leg-completion path so the dynamics caller can run its own stage before all leg work is finalized.
7. `apply(project)` converts the currently sampled result back to editable project values. It removes transient support fields, preserves root-height semantics, writes nonzero joint angle/offset channels and handles captured toe/contact state and face expression separately.

The returned object is a closure-backed preview session (`pose`, `forDynamics`, `apply`, `physics`, current `time`, current `model`, and reusable `channels`). Its hidden state includes the last time/frame, face-presence flags, reusable channel/normal buffers, sampler state and secondary-solver histories. A native design should make those state records and lifetimes explicit; it should not translate this facade into one monolithic C routine or assume that every preview owns an independent copy of the editable project/model.

#### 17.8.2 Built-in track: absolute-time sampler → bind retarget → PBIK → poser

The built-in clip source `src/motion/clip.js` currently declares one Idle body track: 30 Hz, 1,360 frames, with length `(frames - 1) / 30`; its face stream is 60 Hz with 2,720 frames. Its sampler allocates/reuses Float32 arrays for raw face controls, local XYZW rotations, local translations and scales. It evaluates trigonometric functions from the requested absolute time, clamps the time to the track interval, and therefore does not require advancing mutable animation state frame by frame. Random seek, reverse seek and chunked evaluation are intended to sample the same time function. This is a procedural source track, not a packaged motion asset.

The internal path is `clip.sampler → createRetargeter → prepareRetargetPass → fk → createFBIK/plant → 9-channel poser data`. `createRetargeter` compiles against one fitted target bind pose. It checks joint-array dimensions and exact parent hierarchy; constructs source bind and target rest transforms; converts source local rotations/translations into the retarget skeleton; scales source translations by 100 at the FK input boundary; rescales motion relative to the fitted pelvis; interpolates source chain rotations with a hemisphere-corrected normalized linear quaternion blend; builds four endpoint goals; invokes PBIK and an analytical planted-stance pass; then writes ZYX Euler radians and the free pelvis translation back into the 9-value-per-joint channel array. The pelvis translation output is scaled by 0.01 at the channel boundary. These unit conversions and operation order are part of the observed implementation contract and must be checked against the target poser units before any port.

The static retarget profile contains 64 addressed source joints, 28 interpolation chains, 18 active PBIK bodies, and four endpoint pins (left/right ball and hand). It configures 20 sub-iterations followed by 20 full iterations, a 20-degree maximum angular step, mass factor 1, relaxation 1.3, a -35-degree calf hinge and -45-degree lower-arm hinge. This profile is configuration data; the solver's arithmetic is in retarget.js and retarget-pbik.js.

The PBIK peel-down is now visible beyond the Three.js object wrapper:

- Each active rigid body stores its input/world quaternion, centre, child list, inverse-input rotation, local offset, free/stiffness factor, mass-derived weight, torque factor and lock/subtree flags.
- Initialization sets each centre to the arithmetic mean of the body joint and its participating child joints; mass is accumulated from child distances. It derives weight and torque from the profile constants and relaxation.
- Pin constraints compute a lever arm, cross it with the endpoint error, apply a clamped quaternion spin and translate the body centre.
- Joint constraints compare the two world-space pivot positions, distribute positional/angular corrections using the two body weights and torque factors, and project configured hinge axes.
- Each iteration visits endpoint pins, then joints in stored order; the final pass exactly aligns configured hinge directions. An initial subtree-only pass precedes the full pass. The un-stretch pass restores connected link lengths progressively.
- The quaternion correction temporarily allows a non-unit value; `pinOffset` explicitly compensates the residual `1 - |q|²`, and the relevant correction paths normalize at defined points. A native port must preserve these intermediate semantics, not replace them with an assumed unit-quaternion shortcut.
- After PBIK, `plantedStance` analytically reconstructs the two knee positions from upper/lower segment lengths and the fitted knee plane, handles a whole-pose drop if the ankle target exceeds reach, and pins ankle/toe orientations. It is a separate post-pass, not part of the PBIK iteration itself.

`src/rig/body-fit.js::bodyMotionBasis` is a second real consumer of `createRetargeter`: it samples the built-in Idle clip, converts each sample to channels, runs the poser and records skin palettes for the body-fit basis. The retargeter is therefore not solely a playback implementation detail.

`tests/motion/retarget.test.mjs` contains seven source-level tests: profile dimensions and endpoint configuration; zero-motion bind preservation on two target presets; unit scale for all bundled body samples; reconstruction of world transforms from output channels compared with the PBIK pass; seek-order determinism; finite output and fixed segment lengths across the track; and rejection of hierarchy/dimension/sample errors. These tests were read, not executed. Several fixtures load the QA rig and Epic preset/model path, so this file is not yet an independent, redistributable native oracle. The matrix reconstruction is a useful cross-representation check but still uses the same PBIK implementation as its expected result.

#### 17.8.3 External GLB/FBX motion is a different importer and retarget algorithm

`src/motion/external.js::readMotion` does not call the internal `createRetargeter` or PBIK. It loads a self-contained GLB or FBX through Three.js GLTFLoader/FBXLoader, rejects non-blob/non-data external URL dependencies, selects a clip with quaternion tracks, maps normalized MetaHuman/Mixamo/SOMA-style bone names, captures bind transforms (FBX inverse-bind matrices when available, otherwise the loaded world transforms), and uses an AnimationMixer for absolute-time evaluation. Imported render meshes/materials are disposed; the imported hierarchy is a sampling source, not a stage object.

Its `bind` closure compiles source/target local and world rotations, maps the source skeleton to the fitted body's joint list, applies a height ratio and produces poser channels from the evaluated hierarchy. Foot placement is enabled only when the source is recognized as standing and has the required bind information. That optional stage calls `src/motion/foot-place.js::footPlacer`, which preserves foot paths by solving each two-link leg analytically: a softly limited near-full-extension distance, a projected knee pole, the triangle-law along-distance, a perpendicular knee height and two `setFromUnitVectors` rotations. This is not the internal full-body PBIK solver and must remain a separate input/backend path until common numerical contracts and coverage prove equivalence.

The lower-level boundary is still partly external: GLTFLoader/FBXLoader, AnimationMixer and their parser/dependency behavior have not been independently decomposed in this round. The source adapter is understood; a claim that the complete GLB/FBX import pipeline or its format semantics are source-traced would be premature.

The indexed direct `animateIdentity` references found in the pinned repository are:
- Product/runtime callers: `src/dynamics/bake.js`, `src/rig/animation.js`, `src/app/calf-dialog.js`, `src/motion/preview-live.js`, `src/automation/pose.js`, `src/motion/preview-section.js`, `src/motion/sitting-section.js`, and `src/app/motion.js`.
- QA/tool callers: `scripts/rig/simulate.mjs`, `scripts/qa/glute-motion.mjs`, `scripts/qa/breast-physics.mjs`, `scripts/rig/readback.mjs`, and `scripts/hair-studio/measure-locks.mjs`.
- Test references: `tests/epic/tissue.test.mjs`, `tests/epic/glutes.test.mjs`, `tests/motion/playback.test.mjs`, `tests/motion/routines.test.mjs`, `tests/motion/preview-face.test.mjs`, `tests/motion/face-playback.test.mjs`, `tests/motion/heel-sit-frame.test.mjs`, `tests/dynamics/runtime.test.mjs`, `tests/rig/pose-mix-glb.test.mjs` (stub/mocking path), and `tests/head/performance-playback.test.mjs`.

This list is the result of pinned-repository code-search references plus the inspected paths; it is an indexed direct-reference set, not proof that all dynamic imports, indirect callbacks, worker boundaries or runtime event callers have been closed. `readMotion` also appears in `src/motion/prompted.js`, `src/automation/pose.js`, `src/app/sequence-panel.js` and `src/app/motion.js`, with companion/platform tests. Those routes still need contextual reads and their loaders/services/permission transitions mapped.

#### 17.8.4 Seated capture, toe relaxation and contact are separate stateful subsystems

`src/motion/sitting.js` defines a 4,655-frame, 30 Hz seated capture. Its reader expects exactly `frames × 60` finite Float32 values (two 30-value foot records per sample), interpolates the recorded foot channels, and blends a whole-number loop of the Idle face/spine track around the capture. The seated solver maps captured foot values through `digitPose`, configures the sitting pose, blends selected upper-body Idle channels, runs the poser and fold pass, measures both soles after pose correction, applies independent foot-height corrections, adjusts the supporting lower arm against the opposite leg/seat clearance, solves again and then applies foot contact. The recorded values, pose synthesis, fold relaxation, lower-arm correction and pad contact are separate stages.

The ordinary airborne-toe path is also not just a visual tweak. `airToes` binds each foot's sole samples and rest grade; at each absolute-time pose it measures the current sole gap/floor, tests explicit keyed-bend locks, and optionally calls `createToeRelax`. `restProfile` supplies character-side default curl and tip limits, while `toeSpring` supplies a distinct load-responsive model. The relaxation closure binds toe joints and CSR skin influences once, computes MTP/IP/DIP rotations in the current joint frames, blends the transformed toe vertices by skin weights, checks floor/neighbor clearance and produces normals. Its supporting `foot-shape-distance` routine builds a longest-centroid-axis AABB hierarchy and evaluates triangle-edge/triangle closest distances and crossings. These are geometric operations which can be expressed as explicit point/triangle arrays; the Three.js Vector/Matrix/Triangle/Ray objects are wrappers and scratch owners, not the definition of the geometry contract.

`toe-spring.js` contains a separate scalar moment model: it derives bounded stiffness, damping, friction, yield and rest-angle parameters; evaluates lever, contact-normal, tanh friction and tendon terms; and finds a static supported curl using 14 bisection steps. Its captured Footsie path uses a periodic trajectory integrated at 240 Hz with an implicit viscous update, ten substeps per 24 Hz sample, an initial warm-up period and a WeakMap cache keyed by the private support track. The cache is an implementation/lifetime optimization; the input support channels and the numeric recurrence are the relevant contract.

`createFootContact` is the binding layer, while `dynamics/pad-contact.js::createContactStep` is the classic eight-patch deformation kernel; both are source-read in §§17.8.7–17.8.10. The enhanced 11-chamber field, manual foot-rig path and kneeling contact are separately documented there.

The remaining capture/Footsie/toe files have now been read, but their routes remain distinct:

- `src/extremities/capture.js::createFootCapture` is a small per-instance composition closure: it binds `createPoser`, `digitAngles`, `createFolds` and `createFootContact`; `pose(digits)` invokes the poser with reference/correctives enabled and clearance/ground disabled, runs folds in the same ungrounded rest frame, and returns the resulting positions. It retains the last frame and exposes the contact apply/pressure handles. Pinned code search found its only direct symbol consumer in `tests/extremities/foot-rig.test.mjs`; no production caller was established. Do not equate this test-facing helper with the seated or Footsie capture dispatch in `motion/frame.js`.
- `src/motion/footsie-solver.js::footsieSolver` is a separate track solver. It reconstructs digit channels from captured 30-value foot records, applies keyed toe locks and spring deltas, derives ankle/ball levers, CoP and pole targets, shares a pelvis transform between both legs, runs the support solve, evaluates the folded/skinned surface, finds a transverse separating allowance, seats the ankle/heel, solves again, and finally applies pad contact. The helper `seatAnkle` adjusts ankle height and calls `heelSink`; `lowerHeel` uses a quaternion about the ankle-to-ball lever. This is not the manual authoring `foot-rig` path.
- `src/extremities/toe-contact.js` contains two lower-level operations. `webLimit` restricts fifth-toe travel from current tip/base samples. `createToeSurfaceContact` binds welded vertex IDs into per-digit patches, adjacency and triangle lists, then owns Float32 position/normal/delta scratch. It reuses the clothing BVH through `layerTree`, queries each adjacent wall in both directions, rejects non-opposing or overly lateral faces, uses barycentric gradients and inverse mobility to distribute corrections across the source point and opposing triangle, then returns displaced area to unloaded mobile one-ring neighbors. A bounded reprojection loop (maximum four passes) checks the result before positions are copied back. Its topology/cache is closure-owned, while every call supplies the current posed position array.

The source reads close these individual files, not their entire dynamic call graph or global feature readiness. Caller, workspace ownership and remaining evidence are tracked in §17.8.10; §8 of SOURCE_DECOMPOSITION_PLAN remains the global hard stop.

#### 17.8.5 Soft-body motion reaches a tetrahedral XPBD kernel

`src/epic/soft-body.js` builds breast/glute cages with 27 rest nodes and 48 tetrahedra per cage (two layers × eight circumferential segments × three tetrahedra), binds the surface patch to cage nodes with normalized Gaussian weights, and gives each driving joint its own particle state and transform history. The playback path resets to equilibrium on a seek, direction reversal, long time gap, large translation or large rotation; otherwise it subdivides motion to at most 180 Hz. Each cage supports snapshot/restore of its time, direction, transform, particle positions and velocities. `src/epic/torso.js::poseTorso` also invokes soft-body motion after skinning, and `torsoPreview` creates its own cage-motion path during an interactive sculpt preview: the solver is not exclusive to animation playback.

The lower solver is `src/epic/tissue.js::tissue`, whose source comment declares metres, seconds, kilograms and pascals. It constructs linear tetrahedron rest gradients using cross products divided by the signed determinant; rejects elements with `abs(det) < 1e-11`; uses `abs(det)/6` for volume and density 980 for lumped nodal mass. At each projection it forms the deformation-gradient columns from current positions and rest gradients, derives `J = det(F)` and the Frobenius norm, then solves a coupled 2×2 system for deviatoric and volumetric XPBD multipliers. The bulk coefficient supplied by the cage solver is `32 × mu`; lambda accumulators are reset per step; the default step performs three passes with alternating forward/reverse tetrahedron order. A separate global volume projection uses accumulated nodal volume gradients. The cage solver then updates velocities from corrected positions and applies unilateral cage-wall and inter-cage separation corrections.

The file comment attributes the stable Neo-Hookean formulation to a Macklin & Müller MIG 2021 reference, but its complete bibliographic identity and equation correspondence have not been independently checked in this audit. Treat the attribution as a source comment, not a verified citation or permission to copy code. The implementation itself has been read; physical calibration, timestep stability, degenerate/near-inverted element tests, material parameter provenance and an independent numerical oracle remain open.

#### 17.8.6 Remaining closure and native implications

The additional sources above expose several peel-down boundaries, but this is not a completed Motion/Body/Dynamics workflow:
- Full caller/context reads remain for the indexed playback, bake, preview, sequence-panel, automation, rig-export and Companion/platform paths; worker transfer and cancellation/lifetime rules are not closed.
- Lower-leg, calf tissue, plantar contact, manual foot rig and kneeling contact are now source-read through the kernels listed in §§17.8.7–17.8.10; their runtime/event/capture caller closure and calibration/oracle work remain open.
- Imported Three.js GLTF/FBX parsing, AnimationMixer, capture/toe-relax dependencies and the full face/head projection/attachment path remain open.
- Footsie, seated capture, external motion and built-in Idle have distinct input data and solvers; do not flatten them to one generic motion routine.
- Tests in this section were inspected as source only. They were not run, and fixture use of repository/private character data is not a portable acceptance fixture. No independent C11 reference outputs, adversarial malformed-buffer corpus, per-kernel boundary matrix, or visual regression oracle was produced.
- Model packages, packed solver data, trained coefficients and motion assets need their own producer/provenance and rights review. Reading an algorithm does not authorize copying its data or redistributing its assets.

Pinned source links (all Humanoit links use the baseline stated above):
- [Motion frame orchestration](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/frame.js)
- [Built-in motion sampler](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/clip.js)
- [Internal retargeting](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/retarget.js)
- [Retarget profile](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/retarget-data.js)
- [PBIK primitive](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/retarget-pbik.js)
- [External GLB/FBX adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/external.js)
- [Foot placement](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/foot-place.js)
- [Seated capture solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/sitting.js)
- [Toe relaxation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/extremities/relax.js)
- [Toe spring/contact model](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/toe-spring.js)
- [Tetrahedral tissue solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/tissue.js)
- [Cage motion and state](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/soft-body.js)
- [Torso preview consumer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/torso.js)
- [Retarget tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/motion/retarget.test.mjs)
- [Playback tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/motion/playback.test.mjs)

Tests inspected as source only (not executed):
- `tests/posing/ik.test.mjs` runs fixtures for both Epic and Momentum engines; it checks link lengths, end positions, mirrored motion, stable ankle orientation, camera-elevation behavior and reset-to-input.
- `tests/posing/solver.test.mjs` checks ground placement, shape-dependent weights, unit world rotations, segment lengths, named poses, corrective repeatability, two-foot support and arm/hand interactions.
- `tests/motion/footsie-track.test.mjs` checks interpolation, loop continuation, measured sole clearance, stale/truncated/nonfinite tracks, explicit toe overrides, separating-plane behavior and shared-pelvis IK.
- `tests/rig/body-tracks.test.mjs` uses a synthetic 3-bone rig to test non-uniform stretch, helper transforms, track conversion and parent-space rebasing.
- `tests/dynamics/whole-load.test.mjs`, `ankle-mechanics.test.mjs` and `series-fibre.test.mjs` cover selected dynamics primitives. `tests/body/engine.test.mjs` requires `body/momentum.fmr`; that private/model asset is not a portable native acceptance fixture under the current asset restriction.

Status: Body/MHR, Rig/Pose and Dynamics remain **PARTIAL**, not SOURCE-TRACED. The current inventory has 158/2,938 CONTENT_VERIFIED blobs across all workstreams; the new lower-leg/foot batch is a bounded source/test slice, not the complete caller closure, producer graph, native backend oracle, or rights clearance.

Humanoit and upstream source links (Humanoit links pinned at `b802c2a8429c640fa871c23e3491e76a5778f9f4`):
- [Epic engine assembly](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/index.js)
- [Epic poser / FK / solve order](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/index.js)
- [Stance support and foot lock](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/legs.js)
- [Arm clearance and surface relaxation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/clearance.js)
- [Interactive two-link / hip / torso IK](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/ik.js)
- [Footsie support solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/footsie-solver.js)
- [Scalar affine skin deformation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/deform.js)
- [Shape-dependent skinning weights](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/skin.js)
- [Low-rank predictor](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/character/student.js)
- [Momentum scalar rig](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)
- [Pose IK tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/posing/ik.test.mjs)
- [Solver tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/posing/solver.test.mjs)
- [Footsie track tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/motion/footsie-track.test.mjs)
- [Three.js r181 Quaternion source](https://github.com/mrdoob/three.js/blob/f265b19cceb299184bcc26653ad53452c4349e70/src/math/Quaternion.js)
- [Three.js r181 Matrix4 source](https://github.com/mrdoob/three.js/blob/f265b19cceb299184bcc26653ad53452c4349e70/src/math/Matrix4.js)
- [Three.js r181 Vector3 source](https://github.com/mrdoob/three.js/blob/f265b19cceb299184bcc26653ad53452c4349e70/src/math/Vector3.js)
- [Three.js r181 Euler source](https://github.com/mrdoob/three.js/blob/f265b19cceb299184bcc26653ad53452c4349e70/src/math/Euler.js)


#### 17.8.7 Lower-leg bind：material frame、surface fit 與 cache ownership

本節補完先前只讀到部分的 `src/extremities/lower-leg.js`。它是 lower-leg feature 的組合層，不是單一 muscle solver；公開入口 `lowerLeg`、`shapeCalves`、`applyLowerLeg`、`beforeLegIK`、`finishKnees` 分別處理 binding、rest-shape edit、pose response、IK 前 undo 與 IK 後 knee finish。

- `axes` 以 ankle→knee 定義 shin `up`，由 foot/ball 得出 toe heading，將 bind-frame heading 經 shin quaternion transport，再正交化得到 `front`，以 cross product 得到 side-specific `out`。Pitch 和 flexion 是投影後向量的 `atan2`，不是世界 Y 位移；整條腿的 rigid transform 不應改變相對姿態 cue。
- `bindLeg` 依 side sign 和 anchor height 選 skin vertices，再投影到 `up/out/front` 三軸。沿 shin 分成 24 stations；每個 station 在鄰近範圍收集 x/z min/max，形成 ellipse-like section，之後以相鄰 row smoothing、linear interpolation 取得 section。每個 sample 再轉成 normalized radial `a,b`，套用 static/active surface modes、ankle/height/radius fades、belly/fill/balance 權重。它是由 mesh 本身擬合的程序化 envelope，不是 anatomy scan。
- surface modes 的一階 volume balance 不是按 vertex count 做平均：對實際 triangle 計算 cross-product area normal，累加各 mode 的 normal flux 和 weighted area，再從每個 point 的 mode weights 扣除相應 balance term。這是 mesh topology / triangle winding / local skin area 的依賴；只有輸出總量看似為零並不足以證明 contact 或細部形狀正確。
- cache 是 module-level `WeakMap`，key 為 `rest.positions` array identity；value 另保存 `body.anchor`、`body.triangles`、`rest.joints`、`rest.rotations` identity，以及兩側 leg fit。每側 binding 使用 sparse snapshot 比對局部 rest positions 和決定 frame 的 joints/rotations；原地改寫 shape 會使相應側重綁，另一側可保留。內部還有 `inside`、`field`、`fibres`、`fold`、`knee`、`stance`、`solveLoad` 等 closure state。Native 不能只複製「每角色一個 leg object」：應將 rest-generation、side binding、各 workspace、動態 history 和其 owner/lifetime 明確分開。
- `shapeCalves` 產生新的 rest positions，不改原始 rest buffers 或 skeleton joints。Calf mass 形成 muscle envelope，calf fat 形成獨立 outer cover；`calfCore` 保留肌肉核心、`calfPadding` 記錄外層 padding。骨骼/插入 landmarks 由未編輯 section 保存；`calfMedialLength`、`calfLateralLength`、`soleusHeight` 只改指定插入端。這不是骨長、joint 或 skeleton resizing。
- `lowerLegDrive` 將相對 pitch、knee flexion、支撐量及 plantar forefoot-vs-heel pressure imbalance 映射成 gastrocnemius、soleus、anterior、lateral、Achilles 等 normalized visual drives。Source comment 已標明這些是 visual drivers，不是 force 或 EMG；不能把控制值反推成經量測校準的肌肉 activation。
- `plantarSupport` 只讀 bind sole map 上近地面的 heel/forefoot pressure peak；`calfExcursion` 估算 posterior medial/lateral path 長度變化，並以 thigh transport 和 heel insertion 對齊。兩者都是 geometry-derived cue，不是穿戴感測器量測值。

#### 17.8.8 Lower-leg response 與兩條 tissue solver 路徑

`applyLowerLeg` 將 surface mode、fibre、temporal state 與可選 tissue result 合併後寫回 skin positions：

1. 取得當前 shin frame、support/load、pressure 和 `lowerLegDrive`；若有 finite timestamp 且需要自動支撐，才建立 `bindStance`。
2. 有 `motion.time` 時以 `calfStep` 更新 temporal state；再由 `bindCalfLoad` 估計支撐 arm、ankle/knee moment、muscle/fibre demand，交給 `loadedCalf` 得到 drive、glide、fullness 等 state。seek、過大 dt、replay 與 undo 都是不同分支，不可假設每次呼叫就是 forward integration。
3. `calfFibres` 把各 muscle drive/slide/extension 分配至低解析度 fibre rows，再以空間權重及 radial balance 回寫 skin lift。Static controls `calfDefinition`、`shinMuscles`、`achillesTransition` 則經獨立 surface modes 套用。
4. 有記錄的 solid mode 時，使用 recorded modal coefficients；有 `calfVolume` setting 且 volume field 可用時，才呼叫 `applyCalfVolume`。這一段不應在 playback/replay 時額外重新做一次 solver integration。

同一功能存在兩條不等價的 tissue solver：

- **Editor lower-leg 的 reduced-order route：** `calf-cage.js` 建立 annular material cage、regional weights、surface embedding 和 tetra cells；`tissue-basis.js` 組裝 tangent/banded system 並對候選 load vectors 做 factor/solve；`calf-projection.js` 將肌群、acceleration、surface load 投影成有限 modal basis；`small-system.js` 對小型 modal matrix 做 dense Cholesky 和 forward/back substitution；`calf-solid.js` 將 modal solve、material expansion、surface map 與 bounded corrector 組合。Corrector 再以 full mesh internal force、inertia、external/contact force 和 reduced basis 做 bounded line search；`calf-material.js` 由 tetra determinant `J` 計算 volume/material response，`calf-surface.js` 將 cage motion 映射到 actual skin 並做 area/flux correction。這不是把所有 skin vertices 當 unknown 的 unrestricted runtime solver。
- **Dynamics Lab 的 full-space route：** `tissue-mesh.js` 直接對 tetra mesh 計算 deformation gradient、edge/tet energy、internal force/gradient，再以 L-BFGS/line search 和 inverted-element rejection 做 full-space solve；`calf-volume.js` 將它接到 calf cage/skin。其 wrapper 是 `calf-mechanics.js`，由 `calf-study.js`、`src/app/calf-lab.js` 提供可選 inspector/study UI。它不是 editor 的 `calf-solid` 同一條 production call path。Tests 會比較兩者輸出，但這只是一個 repository-internal cross-model comparison，不能單獨構成物理真值。
- `calf-contact.js` 將 probe/obstacle constraint 綁至 cage sample，計算 penalty/reaction 和 contact correction；`calf-surface-contact.js::seatProbe` 是另一個幾何修正器，透過 triangle closest-point/barycentric weights 將 sphere clearance correction 分攤回表面 vertices。不可將兩者統稱為同一 generic collision solver。
- `app/calf-replay.js` 可將 shape 傳至 `calf-replay-worker.js`；worker 執行 `buildCage → projectCalf`，將 modal buffers 以 transferable buffers 回傳。Replay/cache、worker request/cancel/error/late response 和 buffer ownership 是獨立生命週期。Worker 只預計算 fit；不是把全部 frame dynamics 丟進 worker。
- `body-momentum.js` 是 Humanoit 自己的 whole-body inverse-dynamics implementation，經 joint markers 與 rigid links 計算 segment kinematics、COM、linear/angular momentum 及 contact wrench；它不是 Meta Momentum skeletal engine。`ankle-mechanics.js` 提供 two-link sagittal segment/inverse-dynamics、ankle muscle units、moment equilibrium 和 `pedalStep`；`series-fibre.js` 是該路徑內的 unilateral Hill-like muscle/tendon series element。這些內部 parameter/gain 仍屬 source constants，沒有在此 audit 中以實驗資料驗證。
- `sole-samples.js` 把 foot topology 綁成 12 個 support patches，供 load arm / COP / ankle mechanics 使用；這與下面的 8 patch pad deformation 或 11 chamber plantar field 是不同表徵。

#### 17.8.9 Plantar contact、manual foot rig、kneeling contact 與 engine ordering

Humanoit 足底至少有三個不同層次，不能合成「foot physics」單一物件：

- `foot-contact.js` 是 sole binding/adapter：檢查 engine/body/skin/sole topology 是否相容，將 sole samples 整理成 packed XYZ/pressure inputs，再包裝 pad solver。已讀的主要调用者包括 seated、Footsie、capture 與 manual `foot-rig` 路徑。
- `pad-contact.js::createContactStep` 有八個 patch groups（五趾、heel、arch、ball）；每個 foot closure 保存上一幀 strain 相關狀態，但 pressure 在每次 solve 重設。Classic `spread` 依 patch center 和 height smooth weights 壓低 plantar band，並以 radial bulge 把位移分散到周邊；此分支和 enhanced chamber response 可混合，但比例由 `padResponse` 控制。
- Enhanced `createPadContact` lazily 建立一次 `createPlantarField` closure。後者以 11 個 chambers（heel、五個 metatarsal heads、五個 toe regions）的 bind-space ray ownership、height/travel tables、heel-weight/arch bridge、toe-tip fade 建立 per-sample records；每步以 posed samples 找 chamber minimum gap、centroid、depth、pressure/load、recover/rebound，再更新垂直 compression、toe release 和 lateral tissue spread。Closure 自己保存 `low/sx/sz/sum/depth/load/release/chamber` arrays；`padRecovery`、`padSpread`、`soleFriction`、各 pad softness 和 `dt` 都影響更新。這是具備局部 memory 的 reduced contact model，不是連續體 foot FEM。
- `motionPadInputs` 只把會影響 physical pad response 的 controls 複製到 motion-key inputs；cosmetic controls 不應令 motion bake 失效。Unloading 時可以保留 strain recovery，但 pressure/support 必須歸零。這一點直接影響 deterministic seek 和 cache invalidation。
- `foot-rig.js` 是 manual toe/foot authoring closure，保存 toe ray、patch、skin weights、spring/contact scratch；有鄰趾 separation、web/fold relaxation、manual spring、toe surface contact 和 normal update。它不等同 Dynamics Engine 裡的 `createPadContact`。`pads.js::createToeContact` 是另一個 toe geometric constraint helper，按 joint-bound skin samples/posed transverse axis 解決 toe gap。
- `foot-rig.js::createFootRig` 的初始化會先以 anchor、joint base/rotation、joint IDs、offsets 和 weights 綁定每側各 toe 的 ray/surface/wall/edge/shaft samples；每幀的 `deform` 再從目前 controls 組合 spring、toe turn、toe gather、arch/fan/fold、web fill、ground clamp 和 contact。其 `separate` 以相鄰 toe edge/shaft 的 signed transverse gap 建立四組 pair constraints，再以交替方向的七次 relaxation sweep 解整條 toe chain；`projectTurn` 對整條 offsets 做共同 travel-budget projection，必要時最多增加 5 mm 對稱 travel。這些已大量使用 typed arrays/records，但仍混用 Three.js Vector3/Quaternion 作為 frame 與局部運算物件；移植時應把 joint transforms、sample tables、scratch、load/history 和 output ownership 分開表示。
- 三個 toe-contact 方法不能合併：`pads.js::createToeContact` 對 little-toe / ring-toe 的 bind-space skin samples 做 pairwise signed-gap 檢查，依 posed ball transverse axis 將受影響 samples 位移，最大 1.95 mm；`foot-rig.js::separate` 是整條 toe chain 的間距／gather 約束；`toe-contact.js::createToeSurfaceContact` 是 BVH triangle-to-triangle surface projection。它們輸入、輸出、約束尺度和 call timing 都不同。
- `nails.js::createNailMask` 以 millimetre nail-bed records、last-phalanx joint frame 和每個 vertex 的 first joint influence 建立 Float32 mask；此 mask 令 nail samples 在 toe contact 裡維持 collider 而不作可移動質點。`digitNormals`/ `digitSmoothing`/ `flexorSprings` 則利用 edge-rotation diagonal swaps 修正鄰接 moment、material normals 和 flexor spring links；直接 callers 包含 `folds.js`、`foot-rig.js` 與 `toe-base.js`。這些屬 mesh topology / material-frame contract，不能只用一般平均法線或 vertex-neighbor smoothing 取代。
- `toe-refinement.js::createToeRefinement` 是 viewport-only nail/tip refinement；它明確不把 render patch 接回 simulation frame，避免改變 pressure cache、export 和 clothing 所依賴的 welded vertex IDs。它經 `createPatch/reconstruct` 建立 side-local patch，再以 `layerTree` 為其他 toe regions 建 BVH，結合 posed plate bounds 決定可移動的 parent-edge midpoints。已找到的主要 consumers 是 `studio/figure.js::syncDigits` 和 `app/digit-thumbnail.js`；兩者都在 render/thumbnail owner 釋放時 dispose refinement state。這與 authoritative foot rig/contact 是不同的 render-only branch。
- `foot-shape-controls.js::gapFactor` 只提供四對 toe-gap controls 的乘法因子並 clamp 至 0.25–2；它是 control schema/normalization，不是 contact solver。
- `kneel-contact.js::bindKneel` 把 knee/heel projected contact rasterize 到固定格點，再對 lower/upper tissue layers 以串聯 stiffness 估計 support/deformation，最後散佈回 skin/seat mask；它沒有把反力回饋到 rigid-body solve。Seated `heel-sit.js` 的 angle-limit bisection、`ankle-bridge.js` 的 Achilles/ankle contour correction 與 kneel contact 各有獨立用途；kneeling path 也不等於 standing sole solver。
- 完整讀取 `src/dynamics/engine.js` 後，其 leg stage 的可見先後順序為：restore/undo source calf response → two-link leg/toe pose and joint transforms → CSR skinning → optional region softening/hand/palm contact → each leg obtains `bindSole` and `createPadContact` if applicable → chamber update and classic compression/pressure → `applyLowerLeg` on the solved trajectory → `finishKnees` → normals → pressure/band/probe solve → frame dynamics/history output。Capture/garment-only branch 會 bypass 一部分 dynamic contact stage。每次 step 以新 history object 取代上一份；native port 必須保留 stage ordering、branch predicates 和 history reset，不可只把各函式按名稱串接。
#### Garment-to-body pressure：從 patch record 到 local scalar kernel

本輪把上一節提到的 fitted grip / tear patches 再往下追到 src/dynamics/pressure.js、loads.js、local-loads.js、refine.js 與 traction.js。這不是單一 Contact object；真正的資料鏈是 contact.js::prepareContacts 建立 plain patch descriptors → createDynamics 的 garments/step 分支 → createPressure field builder → temporary mesh patch / scalar field apply → 將結果寫回 frame positions/normals/pressure。

- prepareContacts 輸出三種不同輸入：band/waist 壓力描述（garments）、tear opening 的 sample(point) local lift patch、grip 的 vector/grip/attached(point) displacement patch；另外提供 activeSources、contactAt、contactTime、elasticEdges。有 runtime layer 時，tear/grip 取目前 draft/test marks 和 coverage；沒有 layer 時，tear marks 從 committed damageBake 建立 fallback patch。activeSources 用來移除已隱藏／已刪除 garment 留下的 local grip state。
- createDynamics(...).garments(source,input,tools) 是 clothing-only solve：不執行 stance、IK、skinning 或 leg tissue stage，只把 source positions/normals 複製到 scratch，清空 pressure，呼叫 solvePressure，有 garmentPressure 才回傳 frame。沒有 garment/patch 且沒有 retained local state，或 source 已 baked，便重設 pressure subsystem 並直接回傳原 frame。step 則是完整 motion solve，pressure stage 位於 leg/tissue/sole deformation 之後；source.footsie 分支跳過 standing IK，但仍可執行 captured surface 上的 pressure solve。reset() 清除 motion history 和 pressure state；clearGarments() 只呼叫 solvePressure.reset()，兩者不可互換。
- createPressure 先呼叫 createLoadFields.build(tools,softness)，之後才按順序加入 cuff、ring、probe、support plane。它建立 mask/weights；需要局部 refinement 時呼叫 createPatch(mask)、reconstruct()，再依 field 順序對原始 points 和 refinement 的 parent-generated points 呼叫 apply()，最後執行 finish()。結果分成 garmentPressure fields、pressure map 和 frame deformation；pressureMap 路徑以 traction.js 對 triangle cross-product area 做 Float64 weighted accumulation，而不是直接複製每個頂點的局部 load。
- loads.js::createLoadFields 保存 per-garment/per-side response arrays，並以 contactTime 驅動 recovery；時間倒退會清除此 load history。Band indentation 是 limit * (1 - exp(-12 * load * max(0, softness)))，但實際 field 還受 side、material coordinates、elastic edge、stack travel cap 和 contact coverage 約束。撕裂／grip local patch 由 local-loads.js 追加到同一 field list。
- local-loads.js::createLocalLoads 有獨立的 states Map、footprint WeakMap、anchor reference、rise/drag scratch。Tear patch 以 sample(point) 得到強度，將 Math.fround(limit * clamp(intensity)) 作為法向 rise，並以 rise[] 避免多個來源重複增加同一位移。Grip patch 則將 vector 轉成 posed-space goal，gain 為 (feet ? 0.2 : 1) * 0.065 * grip * compliance * attachment；每個 state 使用最多 240 Hz 的 damped spring substeps，value 長度限制為 8 mm。多個 grip 同時作用時，以共享 drag array 在每個 sample 分配同一 travel cap；最後來源解除後，state 不立即刪除，而是衰減至 recovering=false 才移除。此 kernel 不是 fitted-grip.js 的 garment-space spring：前者移動人體 skin sample，後者移動 garment stitch。
- refine.js::createPatch 是 pressure field 的局部 geometry kernel，不是 Three.js subdivision wrapper。它保留原始 vertices 為 prefix，以 shared-edge pair key 建立唯一 midpoint；每個 triangle 按 mask 的 1/2/3 marked-corner topology 做 conforming split，最多允許 1 或 2 層。parents 存新增點的 endpoint pairs；reconstruct 以 endpoint tangent planes 投影 chord midpoint，按 endpoint fade 權重重建位置與法線。finishPatch 將 positions 回寫 frame，按 coarse/refined weight 混合法線；refreshContactNormals 在 body topology 可用時，只更新 masked vertices 及其 incident neighbors，否則退回全 mesh normals。uvLayout 另處理 UV seam copies，position/weld topology 仍共享相同 displaced point。
- pressure.js 的 field mask、refine.js 的 parents、local-loads.js 的 per-sample rise/drag 以及 loads.js 的 per-source response history 是四種不同 index/state domains。Native port 應將 immutable body topology、per-frame field mask、temporary patch parent table、per-garment recovery state 和 per-grip spring state 分開持有，不能把它們全塞在一個 garment/contact instance 中。

#### Caller/workflow 與 state lifetime

目前已核對到的 contact workflow 分成不同權威來源和 runtime lifetime：

- Live editor：app/dynamics.js 每次 update 從 clothingWorkspace.contactLayer(id) 取得 layerFor，用 prepareContacts(wardrobe,layerFor,model)；contactTime 取 motion playhead 毫秒或 performance.now()。contactLayer 在 publication/moving preview 時不回傳 live layer，正常編輯時才依 contactCurrent 切換 draft damage session。沒有 active garment 時 clearGarments() 清除 local pressure recovery。
- Regular preview bake：preview-worker.js 把一般 routine 分割至多個 section-worker；每個 preview-section.bake 自己建立 createDynamics、instances Map 和 layerFor。每個 sample 的可見順序為 prepareContacts → sim.step → update garment layer，故本 sample 的 body pressure 使用前一個 garment-layer state；之後才更新該 sample 的 tear/grip geometry。普通 section worker 在回傳 section 後即 terminate。
- Sitting / take stream：sitting-stream.js 以多個 persistent worker lane 讀取 interval；每個 section-worker 首次接收 stream input 時建立並保存 sittingSection closure，該 closure 保留 createDynamics 和 garment instances 跨 interval 重用。sittingSection 依 cached/take physics/garments-only 分支選 sim.step 或 sim.garments，並在 capture 的 feet 已包含 support 時避免重新做 standing solve。Full-take publish 會 terminate lanes；非 full-take 則由上層 decoder/job lifecycle 管理。
- Committed publication/review：committedBody、reviewOutfit、app/dynamics.js::committedTools 和 library-prepare 傳入 layerFor=undefined，因此只讀 committed damageBake / garment fit descriptors，不讀 viewport draft grip/pin buffer。committedBody 每次建立 detached createDynamics(...).garments()，不改 authored model arrays；reviewOutfit 以 fresh disposable layer 重建外觀；library preparation 是 one-shot speculative fit，不推進 live solver。
- Worker owner：previewBake 以 previewJobs 管理 job；previewJobs 將 worker/cache solve 歸 job 所有，client 只持有連線。未 ready 的 request 被 cancel 時 AbortController.abort() 並 worker.terminate()；ready job release 可以 park 到有限 idle pool 重用；previewBake.detach 增加 generation、解除 fit watch 並 release client。這與 stream lane 的跨 interval closure 是不同 lifecycle。

- Preview input producer：motion/preview-input.js::previewInput 從 editor ctx 產生明確的 body/model/state/item records，不把整個 ctx、workspace Map、garment runtime 或 renderer objects 傳給 worker。一般 body data 帶 joint names、sliced parents、topology、anchor、triangles、regions；model data 帶 posed/rest positions、joints、rotations、skin 和 rest/head fields。Sitting/Footsie 才額外 slice skin influence offsets/jointIds/weights、建立 dynamic soles、攜帶 plantarRest/foot-motion inputs；普通 routine 以 motionPadInputs → motionToeInputs → motionLegInputs 只保留會影響 motion 的 digit controls。Take、Sitting、Footsie 的差異由 setPreviewTake 與 template 分支顯式決定。
- Garment worker input 由 previewOutfit 取 visible non-jewelry layers，並以 motionOutfit(items,template) 去除 presentation-only fields；但保留 cut、pin/elastic pressure、物理 regions 和 committed damageBake。Stocking 有獨立的字段規則，partial/opening marks 必須保留，因其 mask 會影響 baked layout；transient viewport pins/grips 不在此 worker input record 中。這與 live editor 的 contactLayer path 有意區隔。
- preview-store.js::previewBodyKey 以 revision/template/routine/engine/physics/motionOutfit/cuff/stature/samples/version 作 signature，另對 body triangles、rest/current positions、joints/rotations 等 typed arrays 做 SHA-256；hair track key 再獨立計算。這表示 garment physical input 會使 body bake identity 改變，而 cosmetic garment/viewport changes 可經 previewOutfit/motionOutfit 排除。IndexedDB 將 base body samples 和 per-hair tracks 分開儲存，並以 revision、generation、layout/track validation 及 512 MiB capacity 管理 cache；generation replacement 在單一 transaction 內更新，避免 late hair solve 附著到新 body generation。
- previewInput 本身在既有 inventory 已標 CONTENT_VERIFIED；本輪另完整讀取 preview-outfit.js 與 preview-store.js，新增 SHAs 已記錄在 inventory。app/motion.js 仍只有 contact timeline / committedTools / bake action 等相關 ranges 被讀取，不能標成完整內容核實。

以上 direct consumers 已完整讀取的範圍，仍不是所有 indirect/dynamic caller 的窮盡證明；app/motion.js 本輪只核對了 committedTools → solveContacts/bakeMotion 相關片段，未完整讀取整個 860-line module。

#### 17.8.10 Callers、tests 與尚未閉合的證據

Pinned code-search 與直接讀取提供了以下 caller 入口（這是目前索引到的入口集合，不宣稱已證明所有 dynamic/indirect references）：

- Lower-leg：`src/motion/frame.js`、`src/epic/index.js`、`src/dynamics/engine.js`；`heel-sit.js` 將 `applyLowerLeg` 用於 seated angle fitting；`calf-mechanics.js` 和 `support-audit.js` 使用相同 leg binding 做 standalone diagnostics。
- Foot contact：`createFootContact` 的 adapters 被 seated、Footsie 和 manual foot-rig stages 使用；Dynamics Engine 亦直接 `bindSole → createPadContact`，不是透過 `createFootContact` 的唯一入口。
- Toe/manual rig：`createExtremities` 由 `src/epic/index.js` 組裝到 Epic body pipeline；它的 `finish` 經 `createFolds` 延遲建立 `createFootRig`。`folds.js` 另持有左右 `pads.js::createToeContact` closures。Pinned code search 的 `createFootCapture` 只找到定義和 `foot-rig.test.mjs`，未找到 production caller；`createToeSurfaceContact` 由 `foot-rig.js` 懶建立，`createToeRefinement` 的 render consumers 為 `studio/figure.js` 和 `app/digit-thumbnail.js`。
- Shared geometry primitive：`layerTree` 由 `toe-contact.js`、`toe-refinement.js)、`clothing/cloth-sheet.js`、`clothing/loose-surface.js) 和 `clothing/suspended-sheet.js` 等使用；完整 BVH primitive 與 fitted-grip consumer 詳見 HAIR_CLOTHING_AUDIT.md §16.2。這是跨功能依賴，不應在 native design 中歸屬為 clothing-only helper。
- Full-space calf lab：`calf-study.js → calf-mechanics.js → calf-volume.js/tissue-mesh.js`；不是普通 editor playback path。
- Worker：`calf-replay.js` 建立/管理 worker；`calf-replay-worker.js` 只建立 cage projection fit。此 worker 的 error/late-result/cancel 路徑仍需從所有 UI owner/caller 關閉。

本輪及前一 batch 已完整讀取但未執行的測試包含：`tests/extremities/lower-leg.test.mjs`、`tests/dynamics/plantar.test.mjs`、`tests/dynamics/ankle-mechanics.test.mjs`、`tests/dynamics/kneel-contact.test.mjs`、`tests/dynamics/calf-load.test.mjs`、`tests/extremities/foot-rig.test.mjs`、`tests/extremities/toe-contact.test.mjs`、`tests/extremities/toe-gather.test.mjs`、`tests/extremities/tip-contact.test.mjs`、`tests/extremities/smoothing.test.mjs`、`tests/extremities/nail-seat.test.mjs`、`tests/extremities/toe-refinement.test.mjs`、`tests/app/committed-body.test.mjs`、`tests/clothing/contact.test.mjs`、`tests/clothing/stocking-session.test.mjs`、`tests/platform/foot-contact.test.mjs` 和 `tests/extremities/foot-fields.test.mjs`。這些測試的 assertion 是 source-level regression evidence；未執行不能稱為 pass，也不能視作獨立人體力學驗證。

剩餘未完成項目：
- 已讀完的 `capture.js`、`footsie-solver.js`、`toe-contact.js`、`foot-rig.js`、`toe-refinement.js` 仍缺完整 direct/indirect/dynamic caller closure、owner lifecycle 和跨 renderer/motion branch 的執行順序；code-search results 不是動態 call graph 完成證明。特別是 `createFootCapture` 尚未找到 production consumer。
- `src/app/motion.js` 已於 2026-12-29 本輪完整讀取 860 行並核對 pinned blob SHA；但 `src/app/editor.js`、其他 UI/event/settings/project/export callers 仍只有選定 ranges 或 code-search evidence，尚未完整讀取及建立窮盡的 indirect/dynamic call graph。

- `calf-load`、`ankle-mechanics`、`series-fibre` 的 anthropometric/activation/material constants 尚未追完原始參數來源或 empirical validation；source behavior 不等於生理正確性。
- Garment pressure/local-grip source slice 已讀至 createPressure → createLoadFields → createLocalLoads → createPatch/reconstruct/finishPatch，並確認 prepareContacts 的 live/editor、preview、sitting、committed 和 library consumers。這只收斂此 bridge，不改變 Dynamics / Clothing workstream 的 PARTIAL / INITIAL SAMPLE 狀態。
- 全部 Motion/Body/Dynamics 工作流程、renderer/worker/service consumers、model-data producers、asset rights 與 portable independent numeric/visual oracles 仍未閉合。此新增 lower-leg/foot slice 不改變各 workstream 的 PARTIAL 狀態，也不通過 SOURCE_DECOMPOSITION_PLAN.md §8。


 
#### 17.8.11 Application motion facade、來源分支與 session/job lifetime

本輪完整讀取 Humanoit 1.4.0 pinned source **src/app/motion.js**（860 lines，blob SHA **c6310e1d72137597f2e4533a6b28ba8c93e75bc3**），並完整讀取 **sequence-panel.js**、**routines.js**、**sequences.js**、**preview-cache.js**、**voice-panel.js**、**voice.js**；**clip.js**、**external.js**、**preview-bake.js**、**dynamics/bake.js** 是先前已完整核實的 supporting source。以下補足 app facade 與既有 lower-layer solver 之間的責任分界。

**Facade 不等於 solver。** motionPlayback(ctx) 把 UI、playhead、clip registry、載入、preview jobs、capture、analysis、bake/export 與停止/恢復聚合在一個 closure。它保存的狀態至少包括 selected clip / previous voice、mode、direction、speed、repeat、ready/player、loading/enabled、time/rendered、task generation、RAF/waiting handles、capture AbortController、contact analysis、review token、suspended count，以及 previewBake controller。這些變數具有不同 owner 和有效期；不能以一個泛用 Motion object 或單一 per-character solver state 取代。

**應拆開的 motion source branches：**

1. **Built-in procedural track。** motion/clip.js::sampler 是絕對時間取樣器，輸出 raw face channels、joint quaternion/translation/scale arrays；其 body source clock 為 30 Hz，face track 為 60 Hz，並直接用確定性週期函數計算姿勢。它不是從逐幀 keyframe file 解碼。motion/routines.js::loadRoutine 在 Idle sampler 上疊加 5 秒 routine 的 stance curve、expression cues 與預取 eye track，另處理循環接縫 crossfade；這是另一層 procedural composition。兩者之後才進入已在 §17.8.1–17.8.2 描述的 animateIdentity bind/retarget/pose path。
2. **External skeleton clip。** motion/external.js::readMotion 依副檔名動態載入 Three.js GLTFLoader 或 FBXLoader，限制外部 URI 為 self-contained blob/data，搜尋有效 quaternion animation，正規化骨名並按來源 skeleton alias map 對位；對 FBX 有 skeleton inverse-bind 時讀取 bind-world，之後用 AnimationMixer.setTime(absoluteTime) 評估來源骨架，再將來源 world rotation / pelvis displacement 換算到 fitted body joint frame，必要時再用 foot placement。這個 adapter 與內建 Idle sampler 的資料來源、mapping、rest calibration 都不同。GLTF/FBX parser、loader 及 AnimationMixer 內部尚未從 Three.js source 完整下沉，不能聲稱外部格式路徑已完全 source-traced。
3. **Creator body/face sequence。** app/sequence-panel.js::sequenceControls 管理 in-memory custom Map 與 body/face 選擇；motion/sequences.js::sequencePair 分別載入 body 和 face，兩者使用 seconds 對時而不拉伸某一方去符合另一方，body 提供 rotations/translations/scales，face 提供 raw channels。faceCSV 是獨立 parser：檢查時間從零嚴格遞增、欄名唯一且已知、值域 0–1、樣本數及平均 rate 上限；資料存為 Float32 channels + Float64 times，以 binary search 找相鄰樣本並線性插值。UI 中的 Live Link 選項目前 disabled，不能當成已實作連線路徑。
4. **Worker-baked preview/take。** app/preview-bake.js::previewBake 持有 worker/cache job control；preview-worker.js、preview-section.js、sitting-stream.js 等計算與發布 sample；motion/preview-cache.js::openPreview 在 main/render side 建立穩定的 Group/Mesh/BufferGeometry/BufferAttribute，接收 worker transferable buffers，維持 positions/normals/joints/rotations/face/contact/garment arrays，並實作 local/stream seek、one-request-in-flight、stale prefetch、buffering 與 exact review frame。dynamicPose 主要是 playhead 與最後有效 frame 的顯示 fallback，不是物理 solver。Renderer object graph 應視為 adapter/resource owner，不是 native motion core。
5. **Contact analysis 與 deterministic bake。** contacts() 從 ctx.dynamics.committedTools() 取得 committed contact descriptors，呼叫 dynamics/bake.js::solveContacts。後者以 clip 原生 fps 重播 source tick，在每個 sample 前保存 contact/cage checkpoint，再記錄 loads、pad loads 及 touch count，產生可 scrub/reverse restore 的歷史。bakePanel() 則呼叫 bakeMotion；後者按原始 clip tick 推進 solver，即使輸出 fps 不同仍保留 source-tick ordering，對 fractional sample 暫存/還原 dynamics 與 physics state，最後 captureFrame → packFrames。這兩種輸出用途不同：一者為 contact history/analysis，另一者為 baked body surface track。
6. **Voice/performance capture。** voice-panel.js 的 optional local Companion route 將錄音 decode/downmix 至 mono Float32 16 kHz，向 local service POST，檢查回傳 UHV1 packet，再連同原音訊 bytes 作 project attachment；motion/voice.js::readVoice 按 little-endian header/metadata 驗證後，解出 50 Hz raw face channels。Video/performance capture 另由 faceCapture / performance-take.js 處理。這與一般 body motion clip 不同；Companion service/backend、permissions、video decoder 與 full export contract 尚待獨立查核。Voice export 另動態載入 fflate 打 ZIP；這不能直接移入 Numanoit，因本專案已明確排除 compression/archive codec。
7. **Prompted clip。** promptPanel 以 addClip 將結果注入目前 facade 的 local clip registry；provider/Companion availability、生成協定與來源檔 motion/prompted.js 尚未在本輪完整追完，先列為 external optional integration，而不是內建 motion kernel。

**不同生命週期不可合併：**

- **User playback session：** playhead time 由 RAF 更新；task generation 防止慢速 clip load 在切換後覆蓋新 selection；audio callbacks 比較 audio identity；stop() 會 abort capture、增加 task generation、撤除 audio handlers / blob URL、停止 preview 並 dispose player。showTake() 在 facade 已不接受結果時 dispose late result。
- **Preview job / decoder：** preview worker/cache 由 previewBake / previewJobs 控制，不等同 RAF clock。先前已核實 previewJobs 對未 ready cancel 會 abort controller 並 terminate worker；ready release 可進有限 idle pool；generation 用來拒絕舊結果。preview-cache.js 的 queued sample、transferred buffer、render geometry 各有不同 ownership。
- **Contact analysis：** analysis 以 selected、planted flag、settings/tools tag 和 model identity 判斷有效性；solveContacts 另外保存逐 sample history。它不跟隨普通 UI playhead 自動成立，也不能將 analysis.before 當成 project-persistent data。
- **Assistant garment review：** reviewGarments 只在 idle、安全 tab 啟動，建立獨立 token 與 10-minute deadline，逐 frame reviewFrame 精確取樣，並在 finally teardown；這是借用 standing decoder 的暫時工作，不等同使用者播放。
- **Live capture：** beginCapture 有自己的 AbortController；停止或 document hidden 會 abort。其 signal 與 asynchronous detector 的 lifetime 不應依賴一般 clip load token。
- **Still/export transaction：** still(fn) 增加 suspended，必要時 hide dynamics，透過 clothing.committed(fn,forceStill) 在 committed scene 下產生縮圖/輸出，再於 finally 恢復 frame；它是暫時的 publication boundary，不是一般 pause，也不代表儲存一份完整 runtime object graph。

**已查得的 caller 入口（非窮盡 call graph）：** editor.js 建立 ctx.motion，並在 project replace/open、startClip、tab switch 與 URL startup 分支呼叫 projectClip、stop、start、startRoutine 或 restoreRoutine；preview-toolbar.js 提供 Space 與 Dynamic controls；parts.js / foot-tests.js 分別進入 motion panel、Sitting clip 與 foot strip；settings/session.js 寫入 routine/fullTake；projects.js 在 save/session change 使用 still / restoreRoutine；clothing/workspace.js 由 damage test 進入 garmentTest routine；automation/controls.js 呼叫 reviewGarments；export.js、dialogs.js、projects.js 使用 still；hair package path 讀取 gameHairClip。Code search 另顯示 dynamics、foot-lift、rigging、hair grooming、lips、gaze、clothing 和 fitting features 把 active/dynamic/loading/time/template 當作互斥或 refresh predicates。這些搜尋結果只證明已索引的直接引用，不證明所有 dynamic imports、event delegation、callbacks、worker late-result 或 project race 已閉合。

editor.js 本輪只讀取 motion construction、project reset/resume、tab switch、draw 與 URL-startup 的相關範圍；整份 1,079 行尚未完整讀取，也未提升 inventory。projects.js、preview-toolbar.js、settings/session.js、parts.js、foot-tests.js、automation/controls.js 等 caller 本輪只讀取特定片段或 code-search results，均未提升 inventory。prompted.js、performance-take.js、face-capture.js、Companion voice service、Three loader internals、preview error/late-result 全分支和 export readers/writers 仍需逐檔閉合。

**Native 去物件化規劃含義（尚非實作規格）：** 將 clip descriptor/clock、procedural sample arrays、retarget input/output、solver history、preview job token、decoded frame block、render buffers、committed export snapshot 分成明確的資料與生命週期；每項 buffer 指定 producer、consumer、mutability、alignment/precision、owner 與 cancellation/transfer 規則。把 motionPlayback 的 UI facade/closure、Three.js scene graph、GLTF/FBX import adapter、worker protocol 和純數值 solver 分層，而不是逐一複刻 JavaScript object/API。AnimationMixer / GLTFLoader / FBXLoader 尚屬外部 opaque boundary；Renderer buffers 不應與 simulation state 共用 owner；voice ZIP/export 和 Numanoit 排除的 compression 需隔離。所有 units、coordinate frames、sample clocks、interpolation order、reset/seek/reverse behavior 和 independent oracle 仍需在後續 source pass 關閉後，才能形成 native acceptance contract。


#### 17.8.12 Face performance、Depth、Prompt/Companion、voice backend 與 editor caller closure

本節接續 §17.8.11，將先前只列為 open boundary 的 face/depth、prompted motion、Companion voice service 與 UI command path 向下補齊。本輪新增的 source/test paths 與 exact pinned blob SHAs 已記入 `SOURCE_FILE_INVENTORY.csv`；所有 test 檔只讀取，沒有執行。

**A. Face performance：landmarks → head-local measures → rig raw controls**

- `src/app/performance-detector.js` 是 detector adapter：建立 MediaPipe Tasks FaceLandmarker CPU runtime、下載/取得其 model package，設定 one-face detection 與 output blendshapes/transformed landmarks。模型 binary 及 MediaPipe 實際 inference kernel 不在本輪可讀 source 範圍，不能把它當成 Humanoit 自己實作的 detector。
- `src/app/performance-media.js` 分開處理本機 video seek sampling 與 live camera RAF sampling；camera track、video element、MediaStream track stop 和 AbortController 由 media sampler 擁有。這些生命週期不是 face solver 的時間狀態。
- `src/app/face-capture.js` 統籌 explicit permission、camera/video/depth source、detector、landmark sample、recording 與 cancellation；document/page lifecycle abort 後，需釋放 source tracks。它是 capture orchestrator，不是 landmark geometry kernel。
- `src/motion/face-performance.js::faceMeasures` 把 normalized landmarks 轉到以 eye span 為尺度的 head-local measurements；其目的在消除 camera translation、scale、yaw/roll 等姿態干擾，再量測 asymmetric eyelid/blink、smile、jaw、brow、chin、mouth closure 等幾何 excursion。它不是單純直接複製 MediaPipe blendshape scalar。
- `bindFacePerformance(names,poses)` 將模型 rig raw channel 名稱映射到 measure 名稱；`performanceTracker` 維持 rest calibration、closed-lip/jaw suppression、exponential temporal filtering、missing-frame decay/hold，最後輸出 Float32 raw face channel array（模型目前此路徑含 263 channels）。Rig mapping 是 model data dependency；需另追來源、版本與 rights，不能以測試 fixtures 代替。
- `src/motion/performance-take.js` 負責 normalize/validate/resample 與 CSV/metadata track representation；它不是 detector，也不是 face solver。face output track 的錄製 frame rate 與後續 body clip clock 不應假定完全相同。

**B. Depth camera sequence：raw 16-bit pixels → registration → expression scores**

- `src/motion/depth-sequence.js` 驗證 depth sequence metadata，使用 16-bit little-endian packed raster；寬高限制 32–4096、pixel count 上限 4M、FPS 1–120、frame count/time/總 byte budget 都有界限。JSON/ZIP 形式是 Humanoit legacy input wrapper；ZIP 解包依賴不可直接移入 Numanoit 的 archive path。
- `src/app/depth-capture.js` 透過 manual three-anchor/neutral calibration UI 提供眼部與嘴部參考；這些 anchor 是 calibration input，不是 detector 結果。
- `src/motion/depth-tracker.js` 的 pixel sampler 對四個鄰近 depth samples 做 bilinear interpolation，但若四角深度差超過 25 mm 門檻就拒絕該 pixel。Neutral anchors 建立 eye centre、closed-lip 與 moving/stable zones；stable landmarks 用 6-DOF rigid registration 對齊 neutral frame，線性 6×6 system 以 Gaussian elimination 求增量，並以 robust IRLS 降低 outliers。之後從 moving regions 抽 expression templates，透過非負 coordinate descent 估計 bounded [0,1] expression scores。
- 因此 depth path 有三種資料域：sensor raster（uint16 depth）、registration state（head-local rigid transform / stable landmarks）、expression basis/score。三者不能合併成一個 Face object，也不可把 depth raster 的 millimetres 當作 Humanoit head model 的 metres 而不經明確 transform。
- 本輪只閱讀 depth schema/tracker 和其測試 source；未追完所有 camera vendor、depth sensor native driver、calibration UI event 和 project writer/migration paths。

**C. Prompted motion：prompt UI → local provider → GLB adapter**

- `src/app/prompt-panel.js` 負責 prompt input、provider status polling、busy/error UI 與將生成結果交給現有 clip registry；不執行生成演算法。
- `src/motion/prompted.js` 優先走本機 editor endpoint，必要時透過 Companion bridge；完成狀態檢查後 POST prompt，驗證 response content type/GLB byte boundary，最後交由 `motion/external.js::readMotion`。因此生成模型輸出不是另一套 retarget kernel；它仍需經 external skeleton parser/mapping。Provider/GLB bytes 是 external data，不能當作 Humanoit 自己可重現的 source algorithm。
- `services/motion-prompt.mjs` 是 loopback-only HTTP relay：只開指定 status/motions routes、限制 Host/origin、限制 prompt body（8 KiB）、設定 status/motion timeout（5 s / 180 s），將請求轉送到 `HUMANOIT_MOTION_PORT` 指向的本地 provider（預設 5880），再以 GLB response boundary 回傳。
- `src/platform/web/companion.js` 的 browser client 有 explicit pairing/grant、feature capability、exact route allowlist、bearer session、AbortController；motion route 只有在 pairing/capability 允許時才能使用。POST 在 response lost 時不自動 retry，避免不可判定的重複生成副作用。
- `companion/server.mjs` 驗證 local/loopback address、Host、allowed editor Origin、Bearer grant、allowed method/path、request body/rate/concurrency；`companion/main.mjs` 掛載 motion/voice 等 local services 並發布 capabilities。這是一條本機整合與安全邊界，不是 motion math。
- Native 設計若不重建 Companion，應把此路徑定為 OPTIONAL/EXTERNAL；必須清楚說明 prompt feature 缺失，而不是將一個假 provider stub 標成完成。

**D. Voice backend：PCM → private ONNX payload → UHV1**

- `src/app/voice-panel.js` 將 user recording decode/downmix 成 mono Float32 16 kHz PCM；`services/speech.mjs` 接受 octet-stream，要求 payload 為 4-byte float multiple、大小不超過 10 分鐘（16,000 × 4 × 600 bytes）、最小長度受限且單 process 只允許一個 job。Client disconnect 會 abort Python child，不能把此 cancellation 省略。
- `companion/native.mjs` 以獨立 Python virtual environment 啟動 `scripts/speech/metahuman.py --pcm`，並檢查 `PrivateAssets/Speech` 內 face.bin、Unreal DataDefs、AudioEncoder/AnimationDecoder .uasset。Native capability probe 有正/負 cache，但 probe 結果只代表 local asset/runtime 可用。
- `scripts/speech/metahuman.py` 使用 NumPy/ONNX Runtime，從 Unreal .uasset payload 讀取 ONNX AudioEncoder/AnimationDecoder，按 DataDefs 控制次序與 face.bin GUI→raw control mapping 轉換；每 1,400 audio frames 為一 chunk，重疊 100 frames 做 crossfade，輸出 little-endian UHV1 header + JSON metadata + uint16 facial scores。此處的 model、DNA control mapping 和 Unreal private data 不在 repo，也沒有被下載；來源可讀不等於資產具有可再散布授權。
- `src/motion/voice.js` 解析 UHV1 header/metadata，對命名 channel 做 track interpolation；原音訊仍另行附掛。voice service 的 output face tracks 是 50 Hz，與面部 landmark capture 30 Hz 及 body clip 30/60 Hz 有不同 clocks。
- 對 Numanoit 而言，若不納入 MetaHuman private models/runtime，應將 Companion Speech2Face 列為 OPTIONAL/EXCLUDE；不可以空輸出或 fake model 替代。若保留 voice input，只能明確設計自己的來源與數據路徑；不應引用 Unreal binary assets 或其 proprietary payload。

**E. Editor、project、keyboard、panel、automation 的已完整 caller path**

本輪已完整讀取並 SHA-verifies：`src/app/editor.js`（1,079 lines）、`preview-toolbar.js`、`settings/session.js`、`projects.js`、`parts.js`、`foot-tests.js`、`automation/controls.js`、`dialogs.js`、`shell.js`。這些 files 已提升 inventory，並非只有 search excerpts。

- Editor 初始化先建立 clothing workspace/dynamics，再建立 `motionPlayback(ctx)` 並掛到 `ctx.motion`。Project setup 依 restore/engine/tab/current dynamic state 決定 stop/park/resume；切 tab、pose/joint selection、voice panel 等走不同 interlock。它是持續屬於 active editor 的 controller，而不是 project snapshot 內的 serializable object。
- Project workspace 切換時會 park 舊 project 的 document/origin/history/tab context，再 mount 新 project；mount 失敗須恢復既有 active workspace。motion state 依 policy stop、resume routine 或 projectClip，不能與 ProjectStore 的 bytes revision 混在一起。
- Settings/session 只將 routine/fullTake preferences 放在 browser settings；project clip / body sequence 是另一個 project content route。
- `shell.js` 裝配 toolbar、panel、tab navigation；`dialogs.js::ctx.events` 裝配 window/document keyboard and pointer event dispatch。Space 由 preview toolbar 依 tab/state 路由到 motion play 或 turntable，Escape 可呼叫 cancelPreview。事件綁定不是 solver；它卻是完整 command/lifecycle graph 必須納入的入口。
- `parts.js`/ `foot-tests.js` 控制 Sitting/foot-test clip；`automation/controls.js` 在安全 tab/idle/outfit/model version 條件成立時才啟動固定 frame set 的 garment review，並在 finally restore camera/render state。Assistant review 不等同使用者 playback。
- Export 的 `still(fn)` 是 temporarily committed scene transaction，使用者可見 export route 與 project save/thumbnail route 不可合併成同一個 serialization call。

**F. Regression test sources（僅閱讀，沒有執行）**

本輪完整閱讀的 test source 包括：
- `tests/motion/face-performance.test.mjs`：head-local scale/yaw invariance、calibration、closed-lip jaw suppression、blink/smile asymmetry、missing-frame decay 與 CSV resampling/round-trip assertions。
- `tests/motion/depth.test.mjs`：synthetic depth rasters、JSON/ZIP parity、head rigid movement registration、wink/jaw/smile/brow tracking、noise/missing frames/invalid bounds assertions。
- `tests/motion/voice.test.mjs`：UHV1 validation、named-channel interpolation、audio tail、metadata slot assertions。
- `tests/platform/motion-prompt.test.mjs`：local editor/Companion relay、Host/Origin/size limits、provider errors/timeouts、abort 與 no-retry behavior。
- `tests/hair-studio/lock-motion.test.mjs` / `lock-friction.test.mjs`：parent/leaf coupling、sleep/wake/split、contact rails/chords、pins/tie、snapshot/restore、helical chord constraints、tangential friction、fan/slide/sleep behavior。
- `tests/hair-studio/portrait-pose.test.mjs` / `portrait-player.test.mjs`：independent CPU pose decoder、quaternion sign/linear interpolation、quantized bounds, corrupt binary rejection、GPU texture resource sharing/disposal、view draw capacity、support-frame layout。
  
測試原始碼內有 assertions 和 synthetic fixtures，但本輪沒有執行 tests。不能將這些 assertions 寫成 test pass、parity、performance 或 runtime correctness 結果。

**G. Current native boundary and unresolved details**

- Face landmark/depth transform、sample clocks、basis solve 可作為研究對象，但仍要將 Three.js Vector/Quaternion 與 MediaPipe coordinate transforms 還原成 scalar operations，檢查 all coordinate handedness/units and degenerate behavior，再設計 independent oracle。
- GLTF/FBX parser + AnimationMixer、MediaPipe runtime/model、ONNX Runtime/private Unreal assets、Companion server/provider、fflate/ZIP、game portrait archive/runtime、camera/depth sensor drivers 都是 external/dependency boundaries；每個應分別決定 REIMPLEMENT / OPTIONAL / EXCLUDE。不可假定都能直接移植。
- Body/face/depth/voice tracks 的 clock、quantization、channel index、missing sample semantics 尚未合成一份 format contract；CSV/UHV1/JSON/ZIP/GLB reader/writer/migration graph 仍未全閉合。
- 本輪新增 caller path 仍不等同全 repository exhaustive call graph：剩餘 dynamic imports、MCP callbacks、other panels/tools、worker failure/late-result、project race、export variants 仍要沿 SD-0/SD-1/SD-8/SD-9 完整覆蓋。
- 所有分支仍屬 PARTIAL；本節只是補證據，沒有將 Rig/Pose/Motion、Face、Services 或 Hair 標成 SOURCE-TRACED/ACCEPTED。
