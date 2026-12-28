# Native C + D3D11.1 重建計畫：MHR 功能收編與底層演算法拆解

文件狀態：**核准方向的權威規劃文件；目前是 SOURCE-INVESTIGATION / DESIGN，並非已實作或已驗收。**

## 0. 不可誤解的移植目標

Numanoit 不以下載 Meta MHR、複製 MHR 模型資產、解析 Humanoit FMR1，或把 MHR/PyMomentum runtime 搬進專案作為移植方法。

本計畫的目標是：**從 Humanoit 實際使用到 MHR／Momentum 的功能與 source call paths 出發，追到可獨立定義的數學運算、資料流與演算法；再以自有 C11 資料結構和函式重建這些功能，並把真正需要繪圖的輸出交給 D3D11.1。**

下列項目一律不是 Numanoit runtime dependency，也不是預設移植目標：

- MHR NPZ、FBX、原始 release bundle、MHR FMR repack 或 Humanoit private model package。
- Python、NumPy、SciPy、PyTorch、Triton、PyMomentum、Eigen、Dispenso、Three.js、JavaScript engine、Node.js。
- MHR、Momentum、Humanoit 的 class/object hierarchy、framework lifecycle、hidden allocations 或 serialization wrapper。
- Humanoit 專用 FMR1 parser / packer。它們只用來查明 legacy data semantics，不是 Numanoit 新格式。

可讀上游 source 作為研究參考，不等於複製其程式碼。若日後需要逐段改作或直接使用任何上游實作，必須先依 WORKING_RULES.md 的授權規則審查對應 license、notice 和衍生作品義務。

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
| posing/translate.js translatePose | parent control frame、joint world rotation、manual offsets、skin influences、joint/palette/position arrays | REIMPLEMENT | parent-frame delta propagation + weighted vertex delta；不得混入 FK 或 render callback |
| app/auto-align/features.js、controls.js、appearance/projection.js、wizard/portrait-fit.js | joint ids、landmark/mark positions、camera projection、photo detections、fit parameter selection | NATIVE UI/PROJECTION REPLACEMENT；photo inference 可 OPTIONAL | stable semantic joint map、projection records、fit-input mapping；detection provider 獨立 |
| app/overlay.js（由 app/editor.js 建立） | parents、joint names、current joint positions、side/digit filtering、projected lines | NATIVE UI REPLACEMENT | solver 輸出 joint spans + debug-line projection；不建立 skeleton objects |
| app/control-finder.js → app/control-regions.js | neutral anchor、regions、joint influences、surface vertex id、UI control catalog | NATIVE UI REPLACEMENT | region classifier + semantic control id table；不得依賴 JS object catalog |
| app/measurement-report.js | body controls、measurements、landmarks、keypoints、library landmarks | NATIVE UI REPLACEMENT / feature layer | typed measurement/landmark records；index-space 明確區分 canonical/render/posed |
| studio/fabric.js、figure.js、stage.js | anchor、regions、surface fields、geometry、materials、scene/render state | REIMPLEMENT data kernels + NATIVE RENDERER | CPU vertex-field generation + HLSL inputs + renderer-owned GPU resources；不搬 Three.js object graph |
| dynamics/body-momentum.js → dynamics/support-audit.js | selected joint positions、segment model、finite-difference history、force/moment/wrench/work | SEPARATE PHYSICS FEATURE | independent body-link mechanics module；這不是 Meta Momentum C++ character solver |
| studio/rig-export.js skinSurface / GLTF export | canonical-to-render baseIndex、export skin attributes | EXPORT-ONLY | explicit export conversion；不得反向限制 CPU solver 的 influence count |

關鍵更正：Humanoit body/rig.js 的 CPU LBS 使用原始 skin binding，支援最多 8 influences，且在固定槽路徑以 weight <= 1e-5 終止；若提供 skin.offsets，則逐 vertex 遍歷 offsets 範圍。body/index.js 另外生成 4-slot skinIndices/skinWeights；math/mesh.js applySkin4 只取每 vertex 前 4 個 influence，對保留權重重新 normalization，studio/rig-export.js skinSurface 將它們寫成 Three.js skinIndex/skinWeight，屬 GLTF/rig export contract，不是 CPU body solver contract。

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
- **NmMorphSet**：base_positions、shape_count、shape deltas、expression deltas；每個 shape 可是 dense、CSR 或 run-compressed view。
- **NmCorrectiveModel**：feature_count、hidden_count、sparse first-layer matrix、activation kind、output vectors；所有 dimensions 由 profile 明示。
- **NmSolverWorkspace**：caller/module-owned scratch arrays（local transforms、world transforms、features、hidden values、palettes、temporary positions/normals）；初始化時分配、每次 evaluate 重用。
- **NmBodyProfile**：將上述 immutable inputs 與 Humanoit-style authored control mapping 綁定為一個有版本的自有資料集；不是 MHR/FMR file format。
- **NmBodyResult**：positions、normals、joint states、bounds、dirty generations；明確規定 result 的 borrowed lifetime。

不可把 127 joints、204 pose channels、45 identity channels、750 features、3,000 hidden units 寫成 Numanoit 通用常數。它們只描述所查的某一 source/model profile；通用 kernels 應接受任意合法 dimensions。

### 4.2 Function-oriented kernel boundaries

每個函式只處理一項可測量工作，避免一個 evaluate() 巨型函式承擔配置、解碼、數學、UI 和 GPU submission：

1. **nm_sparse_accumulate**：CSR row × coefficient 向量累加至 caller output。
2. **nm_blendshape_accumulate**：base + weighted shape deltas；可分 dense/sparse implementations。
3. **nm_euler_xyz_to_quat / nm_quat_multiply / nm_quat_rotate**：明確固定 xyzw layout、Hamilton product、normalization policy。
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

## 5. 數學核心及必須驗證的語意

### 5.1 Parameter transform

上游有把 model parameter vector 映射到 joint parameter vector的矩陣運算；Momentum ParameterTransform 是線性矩陣乘法加 offset。Native kernel 只需計算資料陣列，不需 ParameterTransform class、name registry 或 ParameterSet abstraction。

一般形式為：

q = A p + b

A 可為 dense 或 CSR。Numanoit 的 generic kernel 不假設 A 的 shape；body profile validator 確保 row/column counts 對應 joint_count × parameters_per_joint。

### 5.2 Blend shapes

一般 operation：

v = v_base + Σ(c_i × shape_i)

Identity、face expression 和 pose corrective 必須用不同 typed/count range 或 profile descriptor，不以魔術 offset 混用。Source dimensions 是 model data metadata，而不是演算法常數。

### 5.3 Joint transform / FK

每個 joint 的 local values 至少涉及 translation XYZ、rotation XYZ 和 log2 scale。正 scale 可以 exp2(log2Scale) 得到。World transform 依 parent chain 組合。

目前已讀公式顯示 Euler quaternion product 初步一致，不應把 Momentum 註解中的 reverse order 直接判成另一種 convention：MHR _euler_xyz_to_quaternion 的展開式對應 qz * qy * qx；Momentum JointStateT::set 先設 q = qpre，再按 Z、Y、X 依序執行 q *= q_axis，結果亦為 qpre * qz * qy * qx；Humanoit rig.js 的 mulQ 與 Euler 展開式對應相同 Hamilton product。這是 source-level algebra comparison，不是已執行的數值 parity test。仍須建立單軸、雙軸、三軸非交換 rotations，並驗證 quaternion、rotation matrix、rotated basis vectors、pre-rotation 和 parent composition 的一致性。

Momentum 的低階 TransformT 在 momentum/math/transform.h 中不是一般 4×4 matrix object，而是分開保存 quaternion rotation、translation vector、uniform scalar scale；operator* 的 primitive 是 t = t1 + q1.rotate(s1 * t2)、q = q1 * q2、s = s1 * s2，即 first transform compose second transform。JointStateT::set 的 local translation 是 joint.translationOffset + parameter[0:3]，local rotation 是 preRotation * qz * qy * qx，scale 是 exp2(parameter[6])，再與 parent state compose。

Momentum ParameterTransformT::apply(ModelParameters) 的實際運算是 transform * parameters + offsets；header 將 offsets 標為 deprecated。另一個 CharacterParameters overload 另有可選 offsets。MHR pure-Torch _ParameterTransform 只執行矩陣乘向量，joint translation offsets 另存在 _Skeleton；不可混淆 parameter-map bias 與 per-joint translation offset。

目前仍待 fixtures 證明：MHR fk_indices/fk_sizes 的 level schedule 對不同 parent trees 的排列結果；Momentum SkeletonStateT 單 pass 的 parent-before-child precondition；Humanoit body/rig.js 的 parent-index ordering；root 的 local/world initialization；三者的 precision 與 accumulation order。

另須驗證：
- quaternion component layout、Hamilton product operand order、normalization time；
- pre-rotation 是左乘或右乘；
- root joint 是否直接採 local state；
- parent index 是否保證小於 child index，FK schedule 是否需要多層批次；
- scale composition 是 uniform scalar 還是 per-axis；
- point / direction / normal 的 transform 差別；
- coordinate handedness、+X/+Y/+Z、angle unit、length unit、matrix layout。

MHR coordinate-system test 對其模型軸向的描述是 right-handed、+X character-left、+Y up、+Z forward；此為 MHR source reference，不可未經 Numanoit coordinate contract 核准直接套用至整個 app。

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

- **Euler convention**：目前三份 source 的 quaternion product 展開可對應為 qpre * qz * qy * qx；hand-computable fixtures 尚未建立／執行，故仍不能標為 ACCEPTED。
- **FK schedule**：MHR pure-Torch uses precomputed FK indices/sizes; Humanoit JS iterates parent array; Momentum C++ single pass requires parents-before-children. Numanoit must validate or prepare its own schedule.
- **Root treatment**：Humanoit source root special case, reference implementation transform defaults, and Momentum behavior require fixtures.
- **Quaternion precision**：MHR pure-Torch explicitly computes FK state in double before casting to input dtype; Humanoit JS uses Float64 scratch; C reference should define precision by kernel, not blanket float32.
- **Skin influences**：Humanoit body evaluator 的 binding 可走 offsets/ragged path 或固定 8-slot path；Momentum SkinWeights 固定 8 slots。Humanoit applySkin4 只為 GLTF/rig export 取前 4 並重新正規化。Native core uses validated variable-length influences; any export cap is explicitly separate。
- **Normals**：Momentum's direct normal path has a non-uniform scale caveat; choose and test Numanoit behavior.
- **Pose corrective data**：network architecture can be reimplemented; learned weights and output blendshape vectors cannot be reconstructed from code alone.
- **Model profile**：no model-data parity without actual legally usable geometry and weights. First native baseline must be self-owned/procedural/synthetic and labeled accordingly.
- **Feature consumers**：MHR joint naming drives auto-align, overlay, material fields and controls. A new rig model needs its own stable semantic joint IDs and versioned mapping; names alone are not a durable binary ABI.
- **Licensing**：MHR source is Apache-2.0; Momentum/PyMomentum source is MIT; Humanoit has its own code and third-party/data notices. These are not blanket permission for model assets. No model asset is needed or to be downloaded under this plan.

## 10. Current completion status

- Source baseline pins: RECORDED.
- First source implementation slices reviewed: PARTIAL.
- Consumer inventory: PARTIAL; further search and call-site verification required.
- Mathematical convention specification: NOT STARTED as a checked-in test spec.
- Native C/HLSL/build/test source: NOT STARTED.
- Real MHR numerical or visual parity: OUT OF SCOPE under the no-MHR-asset direction.
- MHR binary download/NPZ/FMR parser or model asset incorporation: NOT A TASK.

The authoritative task order is in IMPLEMENT_PLAN.md. This document describes how to extract and rebuild source behavior; WORK_STATUS.md records the current verified state.
