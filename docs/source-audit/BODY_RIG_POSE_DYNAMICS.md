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

Tests inspected as source only (not executed):
- `tests/posing/ik.test.mjs` runs fixtures for both Epic and Momentum engines; it checks link lengths, end positions, mirrored motion, stable ankle orientation, camera-elevation behavior and reset-to-input.
- `tests/posing/solver.test.mjs` checks ground placement, shape-dependent weights, unit world rotations, segment lengths, named poses, corrective repeatability, two-foot support and arm/hand interactions.
- `tests/motion/footsie-track.test.mjs` checks interpolation, loop continuation, measured sole clearance, stale/truncated/nonfinite tracks, explicit toe overrides, separating-plane behavior and shared-pelvis IK.
- `tests/rig/body-tracks.test.mjs` uses a synthetic 3-bone rig to test non-uniform stretch, helper transforms, track conversion and parent-space rebasing.
- `tests/dynamics/whole-load.test.mjs`, `ankle-mechanics.test.mjs` and `series-fibre.test.mjs` cover selected dynamics primitives. `tests/body/engine.test.mjs` requires `body/momentum.fmr`; that private/model asset is not a portable native acceptance fixture under the current asset restriction.

Status: Body/MHR, Rig/Pose and Dynamics remain **PARTIAL**, not SOURCE-TRACED. The 31 files marked CONTENT_VERIFIED in this round are a bounded source/test slice, not the complete caller closure, producer graph, native backend oracle, or rights clearance.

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
