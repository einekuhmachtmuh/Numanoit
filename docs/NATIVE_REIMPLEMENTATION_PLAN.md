# Native C + D3D11.1 重建計畫：MHR 功能收編與底層演算法拆解

文件狀態：**核准方向的權威規劃文件；目前是 SOURCE-INVESTIGATION / DESIGN，並非已實作或已驗收。**

## 0. 不可誤解的移植目標

**Implementation gate：** 本文件的 N0–N8 只管理 MHR/body technical slice；它不授權先行實作。任何 Numanoit production implementation 必須先通過 SOURCE_DECOMPOSITION_PLAN.md §8 的全 Humanoit repository audit gate。未通過前，只做 source research、文件和獨立手算 fixture 規格。

Numanoit 不以下載 Meta MHR、複製 MHR 模型資產、解析 Humanoit FMR1，或把 MHR/PyMomentum runtime 搬進專案作為移植方法。

本計畫的目標是：**從 Humanoit 實際使用到 MHR／Momentum 的功能與 source call paths 出發，追到可獨立定義的數學運算、資料流與演算法；再以自有 C11 資料結構和函式重建這些功能，並把真正需要繪圖的輸出交給 D3D11.1。**

下列項目一律不是 Numanoit runtime dependency，也不是預設移植目標：

- MHR NPZ、FBX、原始 release bundle、MHR FMR repack 或 Humanoit private model package。
- Python、NumPy、SciPy、PyTorch、Triton、PyMomentum、Eigen、Dispenso、Three.js、JavaScript engine、Node.js。
- MHR、Momentum、Humanoit 的 class/object hierarchy、framework lifecycle、hidden allocations 或 serialization wrapper。
- Humanoit 專用 FMR1 parser / packer。它們只用來查明 legacy data semantics，不是 Numanoit 新格式。

可讀上游 source 作為研究參考，不等於複製其程式碼。若日後需要逐段改作或直接使用任何上游實作，必須先依 WORKING_RULES.txt 的授權規則審查對應 license、notice 和衍生作品義務。

### 0.1 關鍵技術界線：演算法與模型資料不能混為一談

演算法可從 source 重建；source 未提供的實際模型資料不能憑演算法推導出來。MHR 的 base mesh、topology、45 個 identity shape vectors、face-expression vectors、skin weights、inverse-bind transforms、pose-corrective network weights 和訓練後 corrective vectors 都是具體資料，不是由 FK/LBS 公式唯一決定的結果。

因此，不取得 MHR model assets 的前提下：

1. 可以重建參數映射、blend-shape accumulation、transform/FK、pose feature extraction、generic sparse network、LBS、normal generation、body-space shaping、fairing、grounding 和 rendering integration 等演算法。
2. 可以使用 Numanoit 自行建立、程序生成、使用者提供且具明確權利的 model profile，或可再散布的 synthetic fixtures。
3. 不可以宣稱輸出與 Humanoit 的 MHR model、真實 MHR vertices、learned correctives 或外觀達成數值／視覺 parity。
4. 如未來確實需要精確重建某個模型外觀，必須另有經確認可使用的 mesh、weights、topology 和模型參數資料；這是獨立資料決策，不得暗中改回下載 MHR 的工作方式。

## 1. 已固定的 source 基準

本計畫只對下列已 pin 的 source snapshot 作出 source-level 描述。後續開始新工作仍須確認 upstream ref 是否需要更新，不得把舊 SHA 當作自動最新。

| 層 | 固定查核基準 | 主要用途 |
|---|---|---|
| Meta MHR | [commit 137525d1f27011afe65e475b9b3071518d43f954](https://github.com/facebookresearch/MHR/tree/137525d1f27011afe65e475b9b3071518d43f954) | Pure-Torch reference、模型 forward、rig schema、pose correctives |
| Meta Momentum / PyMomentum | [commit d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6](https://github.com/facebookresearch/momentum/tree/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6) | C++ 基礎數學實作、parameter transform、joint state、FK、skinning |
| Humanoit | [commit b802c2a8429c640fa871c23e3491e76a5778f9f4](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4) | 真正的 legacy consumer、JS port、body-specific additions、editor integration |
| Numanoit | 每輪工作啟動時查詢 main HEAD | 本專案目前規格與後續 C/HLSL 實作 |

重要 source entry points：

- MHR pure-Torch: [mhr/_model.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/_model.py), [mhr/_torch_rig.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/_torch_rig.py), [mhr/utils.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/utils.py), [mhr/io.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/io.py), [mhr/_rig_schema.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/_rig_schema.py).
- PyMomentum-backed MHR path: [mhr/mhr.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/mhr.py).
- Momentum low-level code: [joint_state.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/joint_state.cpp), [skeleton_state.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skeleton_state.cpp), [parameter_transform.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/parameter_transform.cpp), [linear_skinning.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/linear_skinning.cpp), [blend_shape.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/blend_shape.cpp).
- Humanoit body path: [models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js), [body/index.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js), [body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js), [body/parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js), [body/shape.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/shape.js), [body/regions.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/regions.js), [body/creases.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/creases.js), [body/forefoot.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/forefoot.js), [posing/translate.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js).

## 2. 必須分開的實作層

### 2.1 Meta MHR pure-Torch reference adapter

`mhr/_torch_rig.py` 的 module docstring 明確指出：`TorchCharacter` 是依 converted assets 建立的 pure-PyTorch evaluation，提供 `pymomentum.torch.character.Character` 對應的方法，供 `MHR.forward` 呼叫；同一段註記亦寫明 MHR runtime does not use it yet。真正的 `mhr/mhr.py` production-facing `MHR` subclass 會載入 `pymomentum.geometry.Character`，再以 `pymomentum.torch.character.Character(character)` 建立 evaluator。`scripts/tests/test_torch_rig_parity.py` 是比較兩條路徑的 parity test，而且需要 `MHR_TEST_ASSETS`，未提供 assets 時會 skip。故 pure-Torch 應作為可讀的 reference adapter，而非誤稱 production backend。

Numanoit 只研究各數學函式的輸入／輸出與資料相依，不移植 nn.Module、tensor batching、autograd、state_dict 或 file loader。

主要 operation chain：

1. identity/face coefficients 對 base vertices 與 shape vectors 作線性累加。
2. model parameter vector 經 parameter transform 轉成 joint-local parameters。
3. 每個 joint 由 translation offset、translation、pre-rotation、Euler XYZ rotation 和 log2 scale 建立 local TRS。
4. 按 FK schedule 累積 parent/world transforms。
5. 從 joint rotations 產生 6D rotation features。
6. 若啟用 pose correctives，執行 sparse linear layer、ReLU 和 corrective-output projection。
7. 以 world transform 和 inverse-bind transform 形成 skin transforms，再依 skin influences 做 weighted point transform。

### 2.2 Momentum / PyMomentum

Momentum C++ source 有獨立的 Transform、JointState、SkeletonState、ParameterTransform、BlendShape 和 skinning abstractions。它是演算法參考，不代表 Humanoit 每一條 MHR path 都直接呼叫同一個 C++ function。

應把 class method 下沉成具明確 span、count、stride、output 與 error 的 module function；不把 Eigen、C++ templates、STL ownership、Dispenso 或 Python bindings 帶進 Numanoit。

### 2.3 Humanoit runtime JS port

Humanoit 的 Momentum body runtime 以以下路徑工作：

models.js → body/index.js → archive.js → rig.js，並組合 parameters.js、shape.js、regions.js、creases.js、forefoot.js、pose-data.js 等模組。

rig.js 是已轉換資料上的 evaluator；index.js 還加入 Humanoit 自己的 proportional controls、bind-space sculpt、forefoot/lip changes、fairing、ground/height adjustment、normals 和 render topology expansion。這些功能不是 Meta MHR core 的同義詞，必須分別歸屬、分別驗證。

### 2.4 開發工具與非核心路徑

- scripts/body/pack.py：legacy NPZ→FMR1 data conversion tool。只作欄位來源研究，不移植成 Numanoit parser/packer。
- scripts/body/parity.py：Humanoit 歷史 parity harness。只參考測試方法，不代表 Numanoit 已有 parity。
- scripts/body/poses.py：讀取 MHR parameter arrays，離線以 SciPy least_squares 求 pose presets；Numanoit runtime 不依賴 SciPy。需保留的是目標方向、限制和優化問題的語意。
- services/character-head、services/character-dna、services/character-body：各自的 head/DNA/MetaHuman data conversion paths。某處使用名為 Momentum 的 Python virtual environment，不足以證明它使用 MHR solver；必須依實際 imported modules 和資料格式分流。
- src/dynamics/body-momentum.js：Humanoit 使用 joint/body geometry 計算力、momentum、wrench、work 的模組，不等於 Meta Momentum C++ runtime。
- Epic engine 與 MHR Momentum engine 是獨立 character path，不可合併為一個資料模型。

## 3. Humanoit 對 MHR 的實際功能使用面

以下是目前已找到的具體使用者，不應把它們全塞進單一 solver：

| 使用面 | Source / entry | 真正依賴的資料或行為 | Numanoit 重建範圍 |
|---|---|---|---|
| Body shape/evaluate | app/models.js、body/index.js | 參數控制、identity/expressions、joint state、mesh update | Native body evaluator 和自有 model profile |
| Rig/FK/LBS | body/rig.js | parent hierarchy、rotation、scale、inverse bind、weights | 通用 rig/skin kernels |
| Body proportional edit | body/parameters.js、body/shape.js | UI controls 到 shape/rig channels 的映射、解剖區域偏移 | Native control mapping + bind-space geometry |
| Surface region/fairing | body/regions.js、body/creases.js、body/forefoot.js | per-vertex masks、topology adjacency、pose-dependent smoothing、toe/lip correction | 可獨立測試的 geometry kernels |
| Pose presets | body/pose-data.js、scripts/body/poses.py | 固定 joint target，離線方向擬合 | Native preset representation；runtime 不需 SciPy |
| Manual joint translation | posing/translate.js | parent frame offset、joint/palette update、按 skin weights 傳播 vertex delta | Native pose-edit kernel |
| Auto-align | app/auto-align/features.js | MHR joint names、joint/vertex landmarks、camera projection、photo feature mapping | Native joint-id map、landmark projection、fit operation；photo detection inference 可另行排除 |
| Skeleton overlay | app/overlay.js | names/parents/side/digit filtering、joint line projection | Native debug draw data，不需要 MHR class |
| Control-region selection | app/control-regions.js | region masks、coordinates、body UI controls | Native region labels/masks |
| Studio garment/material bridge | studio/fabric.js、studio/figure.js | body regions、anchor coordinates、surface fields、render material inputs | Native vertex fields + HLSL; 不搬 Three.js objects |
| Body momentum/dynamics | dynamics/body-momentum.js | joint-derived links/axes、finite differences、force/moment/work | 獨立 physics kernel；不得冒稱 Meta MHR solver |
| Developer QA | scripts/body/pack.py、parity.py、poses.py | conversion、reference comparison、offline pose fitting | 只保留測試/規格意義，不帶入 runtime |

本表是已讀 source 的功能 inventory，不代表 Humanoit 全 repository 所有 MHR name/engine branches 已完成完整 call-graph audit。每個新增 consumer 都要補進此表或明確記錄排除原因。

### 3.1 2026-12-28 深入查核：consumer 與 primitive 的實際邊界

| 實際 consumer / 呼叫鏈 | 讀取或產生的資料 | Numanoit 分類 | 去封裝後的工作單位 |
|---|---|---|---|
| app/models.js calculate → body/index.js evaluate → body/rig.js | body controls、identity coefficients、rig parameters、pose/expressions、canonical mesh、joint state、skinned positions | REIMPLEMENT | profile validation、parameter mapping、shape accumulation、FK、correctives、LBS、geometry finish |
| body/index.js → regions.js / creases.js / forefoot.js / shape.js | per-vertex influences、region masks、welded topology、bind-space positions、pose-dependent corrections | REIMPLEMENT | typed arrays + independent geometry kernels；profile constants 作資料而非全域人體常數 |
| body/index.js / epic/stance.js → posing/translate.js translatePose | parent control frame、joint world rotation、manual offsets、skin influences、joint/palette/position arrays；Body 與 Epic 共用 helper | REIMPLEMENT | shared parent-frame delta propagation + weighted vertex delta；不得混入 FK 或 render callback |
| app/auto-align/features.js、controls.js、appearance/projection.js、wizard/portrait-fit.js | joint ids、landmark/mark positions、camera projection、photo detections、fit parameter selection | NATIVE UI/PROJECTION REPLACEMENT；photo inference 可 OPTIONAL | stable semantic joint map、projection records、fit-input mapping；detection provider 獨立 |
| app/overlay.js（由 app/editor.js 建立） | parents、joint names、current joint positions、side/digit filtering、projected lines | NATIVE UI REPLACEMENT | solver 輸出 joint spans + debug-line projection；不建立 skeleton objects |
| app/control-finder.js → app/control-regions.js | neutral anchor、regions、joint influences、surface vertex id、UI control catalog | NATIVE UI REPLACEMENT | region classifier + semantic control id table；不得依賴 JS object catalog |
| app/measurement-report.js | body controls、measurements、landmarks、keypoints、library landmarks | NATIVE UI REPLACEMENT / feature layer | typed measurement/landmark records；index-space 明確區分 canonical/render/posed |
| studio/fabric.js、figure.js、stage.js | anchor、regions、surface fields、geometry、materials、scene/render state | REIMPLEMENT data kernels + NATIVE RENDERER | CPU vertex-field generation + HLSL inputs + renderer-owned GPU resources；不搬 Three.js object graph |
| dynamics/body-momentum.js → dynamics/support-audit.js | selected joint positions、segment model、finite-difference history、force/moment/wrench/work | SEPARATE PHYSICS FEATURE | independent body-link mechanics module；這不是 Meta Momentum C++ character solver |
| studio/rig-export.js skinSurface / GLTF export | canonical-to-render baseIndex、export skin attributes | EXPORT-ONLY | explicit export conversion；不得反向限制 CPU solver 的 influence count |

來源契約必須分 kernel 記錄：Humanoit Momentum body CPU LBS 在 `src/body/rig.js::skin()` 固定每 vertex 8 slots，並以 `weight <= 1e-5` 終止；`src/body/archive.js` 與 `scripts/body/pack.py` 的 body archive 也固定 `weights` 為 8 欄。`src/posing/translate.js` 的 optional `skin.offsets` CSR branch 是獨立 pose-edit helper 的介面，Body 與 Epic stance 共用它；Body archive 傳入時採 fixed-8 fallback，且 archive 的 `offset`（單數）是 joint translation offsets。`src/math/mesh.js::applySkin4` 才是讀取 CSR skin offsets 的 4-influence export adapter：它取前四項並重新正規化，再供 `studio/rig-export.js::skinSurface` 寫 GLTF/Three.js skin attributes。此 export contract 不限制 CPU body solver。

Momentum C++ 的 SkinWeights 又是另一種表示：固定 8 欄；SkinWeights::set 將超過 8 個 influences 靜默截斷，且不 enforce weight normalization；applySSD 在第一個 zero weight 停止。Numanoit 不應複製這些限制：core 應使用 validated CSR/ragged influences，拒絕 invalid indices、NaN/Inf 和不符合 profile policy 的 weight rows，export adapter 才可按明確格式限制 influences。

translatePose 是獨立於 FK/LBS 的 pose-edit kernel：把每個 joint 的手動 offset 先轉成 parent rotating frame，沿 parent 累加 translation delta，再同步更新 joints、skin matrices，最後按 skin weights 將 delta 傳播到 positions。它只用 Three.js Quaternion/Vector3 作向量運算包裝，底層可轉成 C scalar/quaternion/vector kernels。

bodyMomentum.js 是 Humanoit 自己的 mechanics：由指定 joint markers 建 links，使用相鄰時間樣本建立速度／加速度、angular/spin terms，再累加 force 和 moment。support-audit.js、knee-surface.js 等 consumers 才把它接到支持力與 ankle audit；不能因模組名稱帶 Momentum 就歸入 Meta Momentum 的 skeletal solver。

## 4. 剝除物件導向封裝：原生資料核心

### 4.1 資料表示

使用 plain C records + contiguous arrays。模組之間傳遞 const/mutable spans、count、stride 和 explicit result，不以每個 joint、vertex、material、scene node 建立 heap object。

建議的資料群組（名稱均為 proposed）：

- **NmMeshView**：vertex_count、index_count、positions、normals、UVs、indices、attribute descriptors、canonical/render mapping。
- **NmRigDefinition**：joint_count、parent_indices、translation_offsets、pre_rotation_xyzw、inverse_bind、FK order/schedule、joint-name-to-index table。
- **NmRigParameters**：parameter_count、parameter_values、parameter-to-joint transform（CSR 或 dense）、offsets、limits。
- **NmSkinBinding**：per-vertex influence offsets、joint_indices、weights；使用 CSR/ragged representation，不假定固定 4 或 8 slots。
- **NmMorphSet**：base_positions、shape_count、shape deltas、expression deltas；每個 shape 可是 dense 或 CSR raw arrays；不使用 run-length/bitstream compression。 
- **NmCorrectiveModel**：feature_count、hidden_count、sparse first-layer matrix、activation kind、output vectors；所有 dimensions 由 profile 明示。
- **NmSolverWorkspace**：caller/module-owned scratch arrays（local transforms、world transforms、features、hidden values、palettes、temporary positions/normals）；初始化時分配、每次 evaluate 重用。
- **NmBodyProfile**：將上述 immutable inputs 與 Humanoit-style authored control mapping 綁定為一個有版本的自有資料集；不是 MHR/FMR file format。
- **NmBodyResult**：positions、normals、joint states、bounds、dirty generations；明確規定 result 的 borrowed lifetime。

不可把 127 joints、204 pose channels、45 identity channels、750 features、3,000 hidden units 寫成 Numanoit 通用常數。它們只描述所查的某一 source/model profile；通用 kernels 應接受任意合法 dimensions。

### 4.2 Function-oriented kernel boundaries

每個函式只處理一項可測量工作，避免一個 evaluate() 巨型函式承擔配置、解碼、數學、UI 和 GPU submission：

1. **nm_sparse_accumulate**：CSR row × coefficient 向量累加至 caller output；明訂 row_offsets/column_indices/values、index width、sorted/duplicate policy、aliasing 和 reduction order。預設使用 canonical column order 的 deterministic scalar accumulation；若未來加入 pairwise/SIMD/GPU reduction，必須以另一個明確 mode 和 tolerances 驗證，不可默默改變結果。
2. **nm_blendshape_accumulate**：base + weighted shape deltas；可分 dense/sparse implementations。
3. **nm_euler_xyz_to_quat / nm_quat_multiply / nm_quat_rotate**：明確固定 xyzw layout、Hamilton product component equations、vector-rotation convention、normalization/invalid-input policy；不得直接複製 Eigen quaternion operator 的 undefined-on-nonunit contract。
4. **nm_parameter_map_apply**：dense 或 CSR parameter transform + offset。
5. **nm_joint_local_build**：translation offset、rotation convention、pre-rotation、positive scale。
6. **nm_fk_evaluate**：按預先驗證的 parent schedule 累積 world position/rotation/scale；不得假設 parent order 而不驗證。
7. **nm_pose_features_build**：rotation matrix columns → 6D feature；identity pose zero 的特例和 flatten order 固定。
8. **nm_sparse_dense_layer / nm_relu / nm_corrective_project**：generic sparse first layer、activation 和 output projection。
9. **nm_skin_palette_build**：world transform × inverse bind 的 affine palette。
10. **nm_lbs_positions**：每 vertex 依 variable-length influences 累積 transformed positions。
11. **nm_normals_from_triangles**：以 canonical topology 做 area-weighted face cross product、vertex sum 和 finite-safe normalize。
12. **nm_topology_expand**：從 canonical/welded vertices 展開至 render/UV seam vertices。
13. **nm_body_sculpt / nm_region_masks / nm_fairing**：獨立的 Humanoit-derived geometry operations，不塞入 FK 或 renderer。
14. **nm_pose_translate / nm_ground / nm_height_fit**：獨立幾何更新，不隱藏在 render callback。

Function API 必須明示 counts、buffer length、aliasing 是否允許、finite/range rules、scratch capacity、mutation target 和 error return。沒有資料就傳空 span/NULL 的語意必須逐函式定義。

### 4.3 將 source wrappers 下沉為 plain data 與 primitive kernels

以下只定義 Numanoit 的去封裝映射；上游 class/function 的精確語意以 [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md) 為準。Humanoit 下游 caller 由 [SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md) 索引，Body/Rig/Pose/Dynamics 的細節見 [BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md)。

| Source wrapper / abstraction | 隱藏在 wrapper 內的狀態或工作 | Numanoit 去封裝形式 | 第一階段應排除的封裝責任 |
|---|---|---|---|
| Momentum `TransformT` | quaternion、translation、uniform scale；operator overload 執行 compose / point transform | 固定 layout 的 scalar/vector arrays；`nm_transform_compose`、`nm_transform_point`；需要保留一般 affine 時用明確 3×4 palette | C++ template、Eigen object/expression、implicit operator overload；不得把一般 inverse-bind 強制壓成 TRS |
| Momentum `JointStateT` | local/world transform，加上 translation/rotation derivative axes 與 dirty flag | `parent_indices`、joint channels、pre-rotation arrays、local/world TRS arrays；分開 `nm_joint_local_build` 和 `nm_fk_evaluate` | 第一個只供視覺 FK 的 body slice 不建立每 joint object，也不計算 IK/Jacobian-only derivative arrays；未來 IK 另立 kernel |
| Momentum `SkeletonT` / `SkeletonStateT` | hierarchy ownership、parent-order invariant、state vector 與單 pass FK | parent-index array + validated topological `fk_order`；`nm_fk_schedule_validate` 和 `nm_fk_evaluate` | 不遞迴建立 joint nodes；不以 source constructor precondition 代替 profile validation |
| Momentum `ParameterTransformT` | sparse matrix、offsets、parameter names/sets、pose constraints、active masks、blend/expression/locator metadata | dense 或 CSR numeric arrays + 明確 dimensions；optional names/control metadata 由 editor profile 持有 | 不搬 `ParameterSet`、hash map、name lookup、solver active-set 或 optimizer abstractions 到數學核心 |
| Momentum `SkinWeights` / `applySSD` | 固定 8 欄矩陣、setter truncation、parallel range loop、palette construction 與 output vector allocation | validated CSR `influence_offsets/joint_indices/weights`；獨立 `nm_skin_palette_build` 和 `nm_lbs_positions` 寫入 caller output | 不複製 8-slot limit、silent truncation、zero-terminated row、Dispenso、每次呼叫配置回傳 vector |
| MHR `torch.nn.Module` rig components | registered buffers、batch dimensions、gather/index-select/index-add、autograd/module lifecycle | typed array views + explicit dimensions/strides；以 row/vertex loops 實作 parameter map、FK、morph、corrective、LBS | 不搬 Tensor、Module、autograd、device transfer、state_dict 或 framework dispatch |
| Humanoit `createRig()` closure | closure 私有的 palette、local channels、features、hidden state、cached identity mesh 與 reusable typed-array scratch | `NmBodyWorkspace` 明確擁有所有 scratch/caches；`nm_body_state_build`、`nm_corrective_evaluate`、`nm_skin_palette_build`、`nm_lbs_positions` 分別呼叫 | 不用 closure 隱藏可變狀態；不把配置、cache invalidation、geometry output 和 renderer 綁成單一 `evaluate()` |
| Humanoit `translatePose` | parent-frame offset、沿 parent 傳遞 joint delta、同步 optional palette 與 vertex positions | 獨立 `nm_pose_translate`，輸入 parent/control-frame map、world rotations、joint deltas、skin CSR rows；支援 caller-owned scratch | 不併入 FK 或 LBS；不依賴 Three.js Quaternion/Vector3 或 scene object |
| Humanoit `applySkin4` / `skinSurface` | render/GLTF export 將 CSR influences 壓成前四項並重新正規化 | export-only adapter，輸出明確格式的 4-slot arrays | 不讓 GLTF 的 JOINTS_0/WEIGHTS_0 限制 core skin binding |

特別注意：`NmSolverWorkspace` 是顯式 ownership boundary，不應成為另一個 OOP service locator。每個 kernel 只接受需要的 immutable views、mutable output spans 和 scratch spans；workspace 可由 caller 配置並傳入，亦可由一個明確 init/destroy pair 管理，但不得有 hidden global state。沒有被第一階段使用的 solver derivative、parameter authoring metadata、export material state 與 renderer resources 不放入 body numeric kernel。


### 4.4 Pose-edit translation：獨立 control-frame kernel

`translatePose` 必須與 FK、palette construction、LBS 分離。它接收已算出的 pose，增加 joint translation，將同一組 delta 沿 control-frame chain 累加，並把 delta 傳到既有 skinned positions。它不改 rotations/scales、不重新執行 FK、不重新計算每個 vertex 的完整 affine LBS，也不計算法線。

**資料契約（proposed，尚未凍結）：**

| Data span | Meaning | Mutability |
|---|---|---|
| `parent_indices[joint_count]` | FK hierarchy parent；只由 FK 與 node hierarchy 使用 | immutable |
| `control_frame_indices[joint_count]` | pose-edit frame；由 profile 的 optional segment-driver mapping 與 FK parent 預先解析 | immutable |
| `world_rotation_xyzw[joint_count * 4]` | control-frame world rotations，xyzw | immutable |
| `move_xyz[joint_count * 3]` + presence bits | optional authored offsets；字串 joint names 在 profile/application boundary 轉成 index | immutable input |
| `skin.row_offsets[vertex_count + 1]`、`joint_indices[]`、`weights[]` | variable-length skin influence CSR | immutable |
| `joint_delta_xyz[joint_count * 3]` | 累積後的 world-space translation deltas | caller-owned scratch |
| `joint_positions_xyz[]`、`positions_xyz[]` | 既有 pose positions，套用 delta 後的結果 | mutable output |
| optional `skin_palette_3x4[]` | 每 joint row-major 3×4 palette；只更新 translation columns | optional mutable output |

Profile preparation 將 source 的 `controlFrame(data,i) = segmentDrivers[i] ?? parents[i]` 編譯成 `control_frame_indices[i]`。**這個陣列不能與 `parent_indices[]` 合併。** FK hierarchy parent 決定骨架層級；control frame 決定 manual offset 要使用哪一個 world rotation，以及從哪一個先前 joint delta 繼承位移。Numanoit profile validator 應要求 control-frame sentinel/index 合法且對 forward pass 可用（root sentinel 或已先計算的 joint index）；source valid body-tree 產生的 index 順序可供 toy fixture 驗證，但不得只靠 source constructor precondition 而不驗證 Numanoit profile。

對 joint i，令 \(c_i\) 為其 control frame，\(m_i\) 為可選 offset，\(s\) 為 coordinate conversion scale：

1. \(u_i := m_i/s\)；未提供 offset 時為零向量。
2. 若 \(c_i \ge 0\) 且 \(c_i \ne i\)，先將 \(u_i\) 以 normalized \(q_{c_i}\) 旋轉到 world axes；root sentinel 不旋轉。
3. \(d_i := u_i + d_{c_i}\)（存在 control frame 時），否則 \(d_i := u_i\)。
4. 將 \(d_i\) 加到 joint position；若提供 3×4 skin palette，另加到各矩陣 translation column（row-major element 3、7、11）。
5. vertex v 的 position 加上 \(\sum_{k=rowOffsets[v]}^{rowOffsets[v+1]-1} w_k d_{jointIndex[k]}\)。

這是 additive pose edit，不是再做一次 LBS。Numanoit core 使用 validated variable-length CSR；不實作 Humanoit source 在沒有 `skin.offsets` 時的 fixed-8 fallback，也不把其 `weight <= 1e-5` early-break 當作 native contract。weights 的合法性、是否要求 sum-to-one、是否允許負值及 normalization 由 profile policy 定義；這個 kernel 只依已驗證的 CSR rows 執行明確加權和。

**Scalar math boundary：** Three.js r181 的 `Quaternion.normalize()` 是四個 scalar 的 norm/divide（zero quaternion 會改成 identity）；`Vector3.applyQuaternion()` 是 \(t=2(q_{xyz}\times u)\)、\(u'=u+q_wt+q_{xyz}\times t\)。Numanoit 應用既有 xyzw quaternion primitive 實作，不建立 Vector3/Quaternion objects。Non-finite quaternion、zero quaternion 和 normalization policy 必須由 Q-NORM-03 明訂；不能直接複製 Humanoit `body/rig.js::mulQ` 的 zero-norm divide-by-zero 行為。

候選 kernel 名稱為 `nm_pose_translate`；它接受 immutable parent/control-frame/rotation/move/CSR views、caller-owned delta scratch、joint/vertex mutable spans，以及可空的 palette output。具體 C signature、Float32/Float64 specialization、aliasing rules 和 buffer lifetime，待 N1 fixtures 完成後才凍結。不可由 kernel 自行讀取 joint name、配置每次呼叫的 heap buffers、查找 profile metadata、更新 D3D resource 或觸發 UI event。

Machine-readable hand-calculable case：[`POSE-TRANSLATE-15`](N1_CORE_FIXTURES.json) 特別令 FK parent of joint 2 為 0、control frame 為 1；joint 1 有 +90° Z world rotation。這可同時抓出錯用 parent array、錯誤 quaternion frame、忘記沿 control frame 累加 delta、meter/coordinate scale 換算錯誤、CSR 權重傳播錯誤和 palette translation 未同步。Expected values 已獨立 scalar cross-check；fixture 尚未對 Numanoit code 執行。

Source baseline：
- [Humanoit translate.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js)
- [Humanoit body-tree.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/character/body-tree.js)
- [Three.js r181 Quaternion.js](https://github.com/mrdoob/three.js/blob/r181/src/math/Quaternion.js)
- [Three.js r181 Vector3.js](https://github.com/mrdoob/three.js/blob/r181/src/math/Vector3.js)

## 5. 數學核心及必須驗證的語意

### 5.1 Parameter transform

上游有把 model parameter vector 映射到 joint parameter vector的矩陣運算；Momentum ParameterTransform 是線性矩陣乘法加 offset。Native kernel 只需計算資料陣列，不需 ParameterTransform class、name registry 或 ParameterSet abstraction。

一般形式為：

q = A p + b

A 可為 dense 或 CSR。Numanoit 的 generic kernel 不假設 A 的 shape；body profile validator 確保 row/column counts 對應 joint_count × parameters_per_joint。Momentum pinned Eigen RowMajor sparse product 使用 two-accumulator interleaving，因此同一矩陣的 floating-point result 不應被當成唯一 canonical sum order。Numanoit 初版應自訂 deterministic scalar order（例如依 row 內 canonical column order），並用 double reference / float tolerance fixtures 測試；要做 backend-specific bitwise parity，需另行仿照特定 Eigen execution path，不可僅以數學等價推斷。

### 5.2 Blend shapes

一般 operation：

v = v_base + Σ(c_i × shape_i)

Identity、face expression 和 pose corrective 必須用不同 typed/count range 或 profile descriptor，不以魔術 offset 混用。Source dimensions 是 model data metadata，而不是演算法常數。

### 5.3 Joint transform / FK

Momentum/MHR/Humanoit 的具體 quaternion、TRS、joint-channel、root、parent-order 與 evaluator 差異，集中以 [MHR_SOURCE_TRACE_PLAN.md §4.1–5](MHR_SOURCE_TRACE_PLAN.md) 為上游證據。本節只定義 Numanoit 應提供的 native contract，不另寫一份上游 source narrative。

Native contract（proposed）：

- Profile 必須明示 joint count、parent index span、translation offsets、pre-rotation layout、joint parameter stride、scalar precision、scale representation 和 FK schedule。7-channel [tx,ty,tz,rx,ry,rz,sc] 是 Momentum pinned source 的資料慣例，不是所有 Numanoit kernels 的隱含固定維度。
- 初始 joint transform 可用 SoA arrays 分別保存 translation、quaternion、uniform scalar scale；inverse-bind palette 是 affine 3×4/4×4 data view，不可假定每個 inverse-bind 都能無損壓成 TRS。
- Quaternion component layout（建議 C boundary 明示 xyzw）、Hamilton product operand order、normalization/invalid-quaternion policy 和 Euler composition order 必須在 API contract 逐項固定；不得沿用 Eigen storage、Torch tensor layout 或 JS array convention 的隱含假設。
- nm_joint_local_build 只把 profile offsets、joint channels、pre-rotation 和 scale channels 轉成 local state；不得在同一函式混入 FK、skin palette、UI control 或 renderer work。
- nm_fk_evaluate 只依已驗證的 parent schedule 計算 world transforms。Profile validator 必須拒絕 out-of-range parent、self-parent、cycle、錯誤 schedule 和非 finite local values；不得假設 joint array 已排序而靜默讀取尚未計算的 parent。
- Workspace 預先配置 local/world translation、rotation、scale 與 schedule scratch；每次 evaluate 不為單一 joint 建立 heap object。若 parent order 正確，可直接單 pass；若來源資料次序不同，先產生並驗證 topological schedule。
- Root joint 要明確選擇 identity-parent 或 profile-defined root transform；多 root、空 skeleton、root translation/rotation/scale、parentless sentinel 都要有獨立 fixture。
- Float32/Float64 的選擇、轉換邊界、accumulation order 和 tolerance 是各 kernel contract 的欄位，不可由「GPU」或「reference」標籤推定。

Rotation semantics 仍屬 NUMERIC-TEST-PENDING，但 source-level discrepancy 已精確定位：`joint_state.cpp` 的 Z、Y、X 反向迴圈依序右乘，程式實際得到 `q_pre * q_z * q_y * q_x`；同檔 loop comment 卻寫 `R_pre * R_x * R_y * R_z`。`joint_state.h` 的總體說明寫 `rz * ry * rx`，與程式迴圈相符。MHR pure-Torch 與 Humanoit JS 的 Euler formula 可作代數對照，但尚未執行 Numanoit-owned non-commuting fixture。需先驗證 pre-rotation、parent composition、rotated basis vectors，再凍結 C API convention。

### 5.4 Pose correctives

MHR v1.2.2 的 source traces a 6D rotation feature per non-global joint; 其 predictor architecture 在 io.py 定義為 sparse linear layer → ReLU → dense projection，第一層 input 為 125 × 6，hidden 為 125 × 24，最後輸出 vertex xyz correction。這些 weights 和 corrective vectors 是模型資料。

Numanoit 可重建 generic kernels 和測試介面，但 synthetic weights 只能驗證 sparse multiply、ReLU、projection、layout 和 precision；不能重現訓練後 correction quality。

### 5.5 Skinning 和 normals

一般 LBS：

M_j = G_j × inverseBind_j

v'_i = Σ_k(w_ik × M_{joint(i,k)} × [v_i,1])

不能默默截斷 influences。使用 CSR influence offsets 讓每 vertex 影響數可變；validator 要檢查 joint index、weight finite/range 和 weight-sum policy。若來源 profile 使用 zero-terminated fixed slots，必須在 importer/reference adapter 中明確處理，不能當成所有模型通用規則。

Momentum C++ 的 skinning source 註記其 normal transform 在 non-uniform scale 下不是正確 inverse-transpose。Humanoit body path 另有依三角形重算 normals 的邏輯。Numanoit 以自身明確的 normal contract 為準：最初使用 posed canonical topology 重算面積加權 normals；若之後需要直接 transform normals，必須使用正確 inverse-transpose 並處理 singular transform。

### 5.6 Humanoit-specific shape finish

body/shape.js、regions.js、creases.js 和 forefoot.js 內有 Humanoit 對 body profile 的額外行為。這些不是由 MHR forward 自動提供的通用演算法。逐項抽成純函式、將 profile constants 作為具版本的資料，並建立 synthetic geometry fixtures；不將特定數值直接偽裝為普遍人體模型常數。

## 6. D3D11.1 的正確角色

CPU C implementation 是 canonical reference 和 correctness oracle。D3D11.1 首先負責 rendering，不等於整個模型數學必須放 GPU。

建議順序：

1. CPU 上完成所有 native kernels，建立 deterministic tests 和 profiling。
2. D3D11.1 renderer 消費 CPU output arrays，以 dynamic vertex buffer 更新必要 ranges。
3. 只有在 CPU profiling 顯示 vertex-parallel workload 是實際瓶頸時，才考慮 SM5.0 compute shader。
4. 可評估的 GPU candidate：large vertex-wise blend-shape accumulation、corrective projection、LBS、normal generation、topology expansion。
5. joint FK 的數量相對少，先保留 CPU；只有測量證明有益且同步/依賴成本合理才考慮 GPU。
6. 每個 GPU kernel 必須保留同輸入 CPU reference、resource hazard contract、dispatch bounds checks、precision/tolerance test 和 timestamp measurement。

D3D11 immediate context 僅 renderer owner thread 可操作。worker 可執行純 CPU kernels，完成後交付 owned buffer 或 completion record。

## 7. 分階段工作與 gates

### N0 — Source consumer inventory（進行中）

- 為所有 MHR/Momentum consumers 記錄 entry point、caller/callee、輸入資料、輸出資料、功能使用點和 engine branch。
- 將 runtime solver、editor consumers、build-time scripts、optional services、Epic/DNA independent paths 分組。
- 對每個 consumer 建立 native replacement decision：REIMPLEMENT / REPLACE WITH NATIVE UI / OPTIONAL / EXCLUDE。
- Gate：所有已找到 MHR-specific names / engine branches 有 owner 或明確排除標註；inventory 的未覆蓋範圍公開列出。

### N1 — Mathematical specification and convention fixtures

- 寫出 vector/quaternion/TRS/affine/sparse/morph/LBS 的數學契約。
- 為 rotation ordering、root、FK schedule、coordinate axes、unit、inverse bind、normal policy 建立獨立手算 fixtures。
- Gate：每個 convention 有可驗算的數值測試；所有仍不同的 reference semantics 以 SOURCE-DIFF 標示。

### N1.1 — Fixture manifest（先定義預期，再實作）

以下是 N1 的最小可手算 fixture 規格。這些是**待建立的測試資料與 oracle**，不是已存在的 test source 或 PASS 結果。每個 fixture 應同時保存輸入陣列、預期輸出、容許誤差、測試目的及其對應 source path；不得只保存一張「看起來正確」的圖片。

| ID | 最小輸入／條件 | 必須檢查的結果 | 要排除的錯誤 |
|---|---|---|---|
| Q-ABI-01 | identity quaternion 與 90° X/Y/Z axis quaternion；C boundary 固定 xyzw | identity=(0,0,0,1)；90° X=(√½,0,0,√½)，90° Y=(0,√½,0,√½)，90° Z=(0,0,√½,√½) | 將 Eigen constructor 的 wxyz 誤當成 memory layout；分量錯置 |
| Q-ROT-02 | qx、qy 均為 +90°；分別計算 qy*qx 與 qx*qy，旋轉 basis vector ez=(0,0,1) | qy*qx 對 ez 得 (0,-1,0)；qx*qy 對 ez 得 (1,0,0) | 把乘法順序／Euler axis order 當成可交換；此 fixture 用於裁定實際 joint loop 的數值語意 |
| Q-NORM-03 | q=(0,0,0,2)、zero quaternion、含 NaN/Inf 的 quaternion | 依最終 API policy 明確拒絕或 normalize；zero/非 finite 不得產生靜默 NaN | 把 Eigen 不自動 normalize 的 primitive 行為誤當成 Numanoit public contract |
| TRS-04 | parent: Rz(+90°), t=(1,0,0), s=2；child local: identity, t=(1,0,0), s=1 | child world translation=(1,2,0)，world rotation=Rz(+90°)，world scale=2 | composition operand 反向、先平移後縮放次序錯誤 |
| FK-05 | root 0；children 1/2；另有獨立 root 3；再提供 parent index permutation | parent-before-child schedule 與先拓樸排序後 schedule 對應相同 joint world states；多 root 各自從明訂 root transform 起算 | 把 Momentum 的 parent-before-child precondition 當成所有輸入自然成立；漏算第二 root |
| FK-INVALID-06 | parent 越界、self-parent、cycle、schedule 重複／遺漏／非拓樸 | validator 明確回傳對應 error；不得讀取未計算 parent state | 以 assert 或未初始化 scratch 掩蓋 malformed profile |
| CSR-07 | A=[[2,0,-1],[0,3,4]]，p=[5,2,1]，b=[7,-2] | A*p+b=[16,8]；同一輸入分別以 dense 與 CSR 得到相同數學結果 | row/column index 互換、offset 套用錯層、漏掉負係數 |
| CSR-ORDER-08 | 同一 row 含大／小量級混合係數，分別執行 canonical scalar、Eigen two-accumulator reference | 記錄各自結果與誤差；Numanoit canonical scalar 結果可重現，不要求與 Eigen bitwise 相同 | 將數學等價誤認為 floating-point reduction order 相同 |
| MORPH-09 | base vertex=(1,2,3)；兩個 shape delta=(2,0,-1)、(-1,4,0)；coefficients=(0.5,2) | output=(0,10,2.5) | shape stride、channel index、加權累加錯誤 |
| LBS-10 | vertex=(1,0,0)；identity influence weight 0.25；translation (0,2,0) influence weight 0.75 | output=(1,1.5,0)；CSR row 長度 0/1/多項分開測試 | 固定 4/8 slots、zero-gap termination、錯誤 joint index |
| POSE-TRANSLATE-15 | 3 joints；FK parents=[-1,0,0]，control frames=[-1,0,1]；joint 1 的 world rotation 為 +90° Z；scale=2；joint 1/2 分別移動 (1,0,0)/(0,0.5,0) metres；單 vertex CSR weights=(0.4,0.6) | deltas：joint 1=(0.5,0,0)、joint 2=(0.25,0,0)；vertex=(1.35,2,3)；palette translation columns 同步增加 | 混用 FK parent 與 control frame、錯誤旋轉框架、漏掉繼承 delta、漏除 coordinate scale、CSR 權重與 palette synchronization 錯誤 |
| LBS-EDGE-11 | weight row 含負值、NaN/Inf、sum=0、sum≠1、joint index 越界 | 每種情況依 profile weight policy 明確接受／拒絕；不得由 kernel 默默 truncate 或 normalize | 混淆資料驗證、policy normalization 與 LBS arithmetic |
| NRM-12 | 單三角形 p0=(0,0,0), p1=(1,0,0), p2=(0,1,0) | face cross=(0,0,1)，三個頂點的 normalized normal 均為 +Z；degenerate triangle 另測 finite-safe policy | winding、cross operand 順序、除以零 |
| SPACE-13 | 明確 RH/Y-up/+Z、長度單位及一個非對稱點／方向向量 | position、direction、normal、camera projection 各自套用正確轉換；normal 不可當 position 加 translation | 只用對稱模型導致軸向／handedness 錯誤未被發現 |
| PREC-14 | 同一組資料分別以 Float32、Float64 執行；包含 cancellation 與累加次序敏感資料 | 記錄 absolute/relative error、RMS/max、固定 reduction order；不以單一 epsilon 涵蓋所有量級 | 無條件宣稱 cross-backend parity 或把 compiler fast-math 影響忽略 |

**Machine-readable starter set：**[N1_CORE_FIXTURES.json](N1_CORE_FIXTURES.json) contains Q-ABI-01、Q-ROT-02、TRS-04、CSR-07、LBS-10、NRM-12、POSE-TRANSLATE-15 的 input/expected-output records。Expected values 已用獨立 scalar arithmetic 與手算交叉核對；這只表示 fixture oracle specification 已檢查，不表示對 Numanoit implementation 執行過測試。JSON 內 Float32/Float64 tolerances 是 proposed values，尚未 calibration。Q-NORM-03、FK-05、FK-INVALID-06、CSR-ORDER-08、MORPH-09、LBS-EDGE-11、SPACE-13、PREC-14 仍待轉為 machine-readable records。

**Q-ROT-02 的裁定規則：**必須把 Momentum source loop 的實際乘法順序、header/comment 文字、MHR pure-Torch 公式及 Humanoit JS 公式分欄記錄；以同一組非交換角度輸入計算各路徑輸出。若代數結果一致，結論只可升級為「公式一致」；只有獨立 executable fixture 實際通過後，才可標示該 fixture 的數值驗證完成。不得把 source comment 當作 oracle。

**Fixture 執行契約：**
- 每個數值 fixture 同時提供可手算的 reference expression 與 machine-readable input/output；測試程式不得從被測函式自身產生 expected value。
- 先測 pure scalar reference，再測 C implementation；未來 SIMD／GPU implementation 必須另列 backend，沿用同一輸入並報告誤差，不覆寫 scalar oracle。
- Exact integer/index/invariant checks 與 floating tolerance checks 分開；浮點測試至少記錄 absolute error、relative error、RMS error、maximum error。
- 編譯器、optimization flags、floating-point contraction／fast-math policy 必須固定並記錄；否則不得將差異直接歸因於演算法。
- 本節所有 fixture 在實際建立並執行前均為 **SPECIFIED / NOT EXECUTED**；不得更新為 PASS。

### N2 — C scalar/math kernels

- C11 vectors、quaternions、matrices、finite-safe scalar functions、sparse/dense accumulation。
- Gate：Debug/Release tests、randomized property tests、overflow/NaN/Inf/degenerate cases。

### N3 — Native model-profile data contract

- 定義自有 versioned profile，使用 user-authored/procedural/synthetic data；不讀 MHR NPZ 或 FMR1。
- 建立 generic rig、morph、skin、corrective data views 和 preallocated workspace。
- Gate：格式 validator 可拒絕 malformed counts、indices、spans、non-finite data 和 inconsistent parent schedules。

### N4 — CPU body evaluation pipeline

- parameter map → shape accumulation → local joint state → FK → pose features/correctives → palette/LBS → normals/finish。
- 先使用簡單 synthetic rig/mesh，再使用 Numanoit 自有 procedural/profile fixture。
- Gate：每個 kernel unit test；整條 pipeline deterministic；不存在每 vertex/joint per-frame heap allocations。

### N5 — Humanoit downstream feature capture

- body controls/sculpt/regions/fairing/forefoot/landmarks/pose presets/manual translations/grounding。
- Gate：每項功能有獨立 fixtures、數值 invariants 和明確差異列表；未重建項目不可默認完成。

### N6 — Editor integration and D3D11.1 rendering

- Native controls invoke C kernels; update geometry; queue renderer upload; display and select body geometry.
- Gate：Win32 command → solver → mesh → D3D11 draw → project save/reopen vertical slice。

### N7 — Profiling and selected GPU kernels

- 依實測瓶頸選 compute candidates；CPU reference 繼續保留。
- Gate：同輸入 correctness tolerance、無 race/hazard、可重複 GPU timing 和端到端效能報告。

### N8 — Feature completeness audit

- 逐一檢查本文件第 3 節中 REIMPLEMENT 的 consumer；確認 UI behavior、persistence、render path、error cases 和 license boundary。
- Gate：只對明確通過之功能標示 ACCEPTED；不把演算法相似稱為整個 Humanoit feature parity。

## 8. 驗證策略：不靠真實 MHR binary

建立 Numanoit-owned fixtures：

- 1、2、4、7 joint toy skeleton：root、chain、branch、non-topological input、invalid parent、pre-rotation。
- 3–8 vertex triangle/quad meshes：UV seam duplicate、welded topology、isolated vertex、degenerate triangle、non-uniform transform。
- Small dense/CSR parameter matrix with nonzero offsets and known solution.
- Two/three blendshapes with analytically known coefficients.
- Small pose-feature matrix + sparse ReLU network with known hand-computable output.
- Variable-length skin influences with 0/1/multiple joints and weight-sum edge cases.
- Body sculpt/region/fairing profiles on simple cylinders/ellipsoids with known symmetry and bounds.
- Manual joint translation propagation fixture for nested joints and weighted vertices.

比較層級：

1. exact invariants：counts、indices、parent tree、finite result、bounds、sum rules。
2. exact/simple numeric：integer-index and hand-calculated scalar/vector output.
3. floating numeric：absolute/relative tolerance, RMS/max, deterministic order.
4. visual：fixed synthetic profile/camera/light/render settings, image diff plus geometry diff.
5. runtime/performance：specified CPU/GPU/driver/build/scene and sample distribution.

此測試方案驗證重建的數學和軟體行為，不驗證 MHR model data parity。

## 9. 已知風險與待解差異

上游事實與三種 evaluator 差異集中維護於 [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md)；Humanoit 下游 consumer/use-site 由 [SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md) 索引至 specialist files，其中 body/pose/rig/dynamics 見 [BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md)。本節只記錄對 native reconstruction 的未解影響，避免再複製 source facts。

- **Rotation semantics — NUMERIC-TEST-PENDING**：Momentum joint_state.cpp 的實際乘法 loop 與 inline comment 對 product order 的敘述不同；需以非交換旋轉 fixture 判定，而非從註解擇一。
- **Root and FK schedule — PENDING**：為多 root、root local/world transform、topological/level schedule、錯誤 parent order 和 permutation 建立 deterministic tests。
- **Quaternion policy — PENDING**：明訂 xyzw ABI、finite/degenerate rejection、normalization boundary 和 product rounding；確認不同 reference path 的 normalization 差異。
- **Skin binding — native decision**：core 採 validated CSR/ragged influences，不複製固定 8 欄、靜默 truncate、zero-terminated row 等 legacy limitation；profile adapter 可明確讀取舊式固定槽資料。
- **Precision/order — PENDING**：各 stage 指定 float/double、conversion point、deterministic reduction order、absolute/relative tolerance。
- **Normals — native decision**：第一版由 posed canonical topology 重算面積加權 normals；direct normal transform 僅能採正確 inverse-transpose 並處理 singular matrices。
- **Corrective/model data — DATA-BLOCKED FOR PARITY**：演算法可用 synthetic fixtures 驗證；trained weights、mesh、morph vectors、skin weights 等缺失時，不得宣稱 MHR real-model parity。
- **Consumer completeness — PARTIAL**：N0 仍須沿所有 downstream import/call sites、UI feature、format 和 engine branch 收斂 inventory。

## 10. Current completion status

- Source baseline pins: RECORDED.
- First source implementation slices reviewed: PARTIAL.
- Consumer inventory: PARTIAL; further search and call-site verification required.
- N1.1 hand-calculable fixture manifest: SPECIFIED; machine-readable starter vectors Q-ABI/Q-ROT/TRS/CSR/LBS/NRM: WRITTEN and independently arithmetic-checked; executable test source: NOT STARTED; proposed tolerances: NOT CALIBRATED.
- Native C/HLSL/build/test source: NOT STARTED.
- Real MHR numerical or visual parity: OUT OF SCOPE under the no-MHR-asset direction.
- MHR binary download/NPZ/FMR parser or model asset incorporation: NOT A TASK.

The authoritative task order is in IMPLEMENT_PLAN.md. This document describes how to extract and rebuild source behavior; WORK_STATUS.md records the current verified state.
