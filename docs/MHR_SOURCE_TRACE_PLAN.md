# MHR 上游 source investigation（不取得模型資產）

文件狀態：**source-only investigation plan；不得解讀為下載 MHR、打包 MHR assets 或引入 MHR runtime 的工作指示。** Numanoit 的正式重建方向以 [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md) 為準。

## 1. 目標與禁止事項

追溯 Meta MHR、Momentum/PyMomentum 以及 Humanoit 真正呼叫到的程式路徑，目的在找出需要重寫的數學行為、資料語意、數值順序和功能 consumers。Numanoit 不下載或要求 MHR model assets，不把 NPZ、FBX、FMR1 或 Humanoit private package 作為建置、測試、runtime、release 或 acceptance dependency。

明確禁止將下列行為列為本計畫的 gate 或預設工作：
- 下載 MHR common / LOD bundles、raw assets.zip、FBX 或其他模型資料。
- 在 Numanoit 內建立 MHR archive、NPZ 或 FMR1 loader/packer。
- 將 MHR real-asset parity 設成 native solver contract freeze 前提。
- 因缺少 MHR model weights 而延後不依賴它們的 C/Win32/D3D implementation。

這些資料可說明原模型的具體數值，但本專案目前採用「source algorithm reimplementation + self-owned model profile」路線。

## 2. 固定查核版本

- Meta MHR v1.2.2: [137525d1f27011afe65e475b9b3071518d43f954](https://github.com/facebookresearch/MHR/tree/137525d1f27011afe65e475b9b3071518d43f954)
- Meta Momentum / PyMomentum v0.1.114: [d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6](https://github.com/facebookresearch/momentum/tree/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6)
- Humanoit 1.4.0: [b802c2a8429c640fa871c23e3491e76a5778f9f4](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4)

開始新一輪仍要重新查 upstream refs / repository state；上述 commits 是本輪已讀 source 的固定證據，不代表最新 upstream release。

## 3. 分開四條 source/evaluation paths

### 3.1 MHR pure-Torch reference adapter（不是 production PyMomentum backend）

`mhr/_torch_rig.py` module docstring 明確寫明 TorchCharacter 是 pure-PyTorch evaluation，提供 PyMomentum Character 的對應 methods，供 _model.MHR.forward 呼叫；同段明確註記 The MHR runtime does not use it yet。因此它是從 converted assets 建立、可閱讀與可測的 reference adapter，不應稱為 production runtime evaluator。

- mhr/_model.py：identity + face shape blend、parameter conversion、skeleton state、pose correctives、skinning 的高層執行順序。
- mhr/_torch_rig.py：quaternion product/rotation、Euler XYZ conversion、TRS state composition、FK、blendshape linear accumulation、parameter mapping、LBS。
- mhr/utils.py：Euler rotation 6D/9D representation 和 sparse layer abstraction。
- mhr/io.py：pose correctives network architecture；source 定義 125×6 feature input、125×24 hidden dimension、ReLU 和 3×vertex_count output projection。
- mhr/_rig_schema.py：rig/LOD array schema、joint/vertex/influence/FK-schedule shape checks。
- scripts/convert_assets.py：將原始 character/backend data 轉成 pure-Torch rig arrays 的開發流程。

Numanoit 只重建函數語意及可驗證 kernels，不移植 Torch modules、tensor/autograd、state_dict、NPZ loader 或資料資產。

### 3.2 MHR PyMomentum-backed path

`mhr/mhr.py` 是 production-facing entry：pymomentum.geometry.Character.load_fbx() 載入 geometry Character，MHR.__init__ 再以 pymomentum.torch.character.Character(character) 建立 backend，並繼承 _model.MHR 的高層 forward。它和 3.1 的 TorchCharacter 不是同一份 evaluator implementation。scripts/tests/test_torch_rig_parity.py 將 PyMomentum-backed evaluator 與 pure-Torch adapter 比較 vertices、skeleton states 和 input gradients；該測試受 MHR_TEST_ASSETS gate，缺少 assets 時 skip。本次 source inspection 沒有執行該 parity test。

Numanoit 不移植 FBX loader、Python binding、PyTorch binding 或 PyMomentum runtime。需要的低階運算要沿 PyMomentum C++ source 另行查證。

### 3.3 Momentum C++ / PyMomentum primitives

優先調查：
- momentum/character/parameter_transform.cpp：parameter vector → joint-local parameter vector。
- momentum/character/joint_state.cpp：translation、pre-rotation、Euler channels、log2 scale、parent composition。
- momentum/character/skeleton_state.cpp：hierarchy traversal、world joint transforms、local/world conversion。
- momentum/character/linear_skinning.cpp：world × inverse-bind palette 和 weighted point/normal operations。
- momentum/character/blend_shape.cpp：base shape + basis-vector accumulation，以及 coefficient fitting（需先證明 Humanoit runtime 真有使用才納入）。

Momentum class hierarchy、Eigen、templates、STL allocations、Dispenso parallel_for 和 binding layers 都不作為 Numanoit source architecture。

### 3.4 Humanoit downstream JS

Humanoit scripts/body/pack.py 是 legacy asset conversion；src/body/archive.js 讀 FMR1；src/body/rig.js 執行 array-based rig evaluator；src/body/index.js 在其外加上 body-specific controls、sculpt、forefoot/lip correction、fairing、height/floor normalization、normal 和 render topology expansion。

FMR1 是 Humanoit repack，不是 Meta MHR canonical schema，也不是 Numanoit 目標格式。具體 dimensions、packed spans 和 quantization 只用來理解歷史 evaluator；Numanoit 的 model profile 必須自有版本、資料契約和 loader。

## 4. 目前已查證的 operation map

| Kernel / behavior | Meta reference | Momentum C++ source | Humanoit consumer | Native extraction task |
|---|---|---|---|---|
| Parameter map | _torch_rig.py _ParameterTransform | parameter_transform.cpp | rig.js sparse row accumulation / parameters.js configure | generic dense/CSR matrix-vector + offset |
| Euler/quaternion | _torch_rig.py | joint_state.cpp | rig.js mulQ / jointState | quaternion primitives + verified Euler order |
| TRS composition | _torch_rig.py _state_multiply | joint_state.cpp | rig.js parent transform propagation | explicit local/world transform composition |
| FK schedule | _torch_rig.py _Skeleton | skeleton_state.cpp | rig.js joint loop | validated parent schedule and forward pass |
| Shape blend | _model.py, _torch_rig.py | blend_shape.cpp | rig.js packed() / blend() | generic shape basis accumulation |
| Pose features | _model.py, utils.py | no assumption of identical backend path | rig.js features buffer | rotation matrix → 6D features |
| Pose corrective network | io.py, _model.py | not assumed to be Momentum BlendShape | rig.js sparse hidden → ReLU → packed pose vectors | generic sparse layer + activation + output projection |
| Skin palette | _torch_rig.py | linear_skinning.cpp | rig.js palette() | world × inverse-bind affine transforms |
| LBS | _torch_rig.py | linear_skinning.cpp | rig.js skin() | weighted transforms over validated variable influences |
| Surface normals | separate mesh path | linear_skinning.cpp has a normal-transform caveat | body/index.js normals() | canonical topology face accumulation and safe normalization |
| Body sculpt/fairing | not MHR core | not assumed | shape.js / creases.js / forefoot.js | separate Humanoit-derived geometry kernels |

這是已讀關鍵 source 的 operation map，不代表整個 upstream call graph 已完成。對未讀函式要標 PENDING，不可由 class 名稱推論。

## 5. 必須逐項解決的 source differences

1. **Euler quaternion product**：已直接讀取 MHR _euler_xyz_to_quaternion、Humanoit rig.js 的 Euler construction/mulQ、Momentum joint_state.cpp 的 Z→Y→X right-multiplication。三者的公式初步對應 qpre * qz * qy * qx；Momentum source 所寫 reverse-axis traversal 不等於最終 quaternion product 次序不同。仍建立單軸、雙軸、三軸非交換 rotation fixtures，將 source-level algebra 與 executable numeric evidence 分開標示。
2. **Quaternion convention**：xyzw/wxyz storage、Hamilton product operand order、pre-rotation 左右乘、normalization 時機。
3. **FK schedule**：MHR uses precomputed fk_indices/fk_sizes; Humanoit loops joint array; Momentum source documents parent-before-child requirement. Validate acyclicity and either accept topological order or produce a schedule.
4. **Root joint**：Humanoit special-cases parent < 0; MHR Torch and Momentum state constructor semantics must be compared on root offset/rotation/scale.
5. **Scale**：MHR/Humanoit channels store log2 scale and apply exp2; confirm composition semantics and reject non-finite/out-of-range values.
6. **Coordinate/units**：MHR tests document right-handed axes (+X character-left, +Y up, +Z forward); Humanoit solver stores raw model geometry in centimetres before conversion to metres; verify every boundary rather than copying constants.
7. **LBS influences**：Humanoit rig.js 讀 skin.offsets 的 ragged range，若沒有 offsets 則讀固定 8 slots，並在固定槽路徑以 weight <= 1e-5 終止。Momentum SkinWeights 固定 8 欄，setter 對超過 8 的資料靜默截斷且不負責 normalization；applySSD 以第一個 zero weight 停止。Humanoit applySkin4/studio/rig-export.js::skinSurface 只在 GLTF/rig export 時產生 4-influence attributes，保留前四項並重新正規化，不能當成 CPU solver 規格。Native core uses validated variable-length influences。
8. **Normals**：Momentum C++ source explicitly notes top-left matrix normal transform is not inverse-transpose for non-uniform scale. Humanoit recomputes vertex normals from posed triangles; Numanoit should define its own correct normal method.
9. **Precision/order**：MHR Torch computes skeleton state in double and casts back; Humanoit uses Float64 scratch for rig and Float32 geometry; accumulation order can differ. Define precision and tolerance per kernel.
10. **Corrective network**：MHR network structure is inspectable; trained weights and corrective shape vectors are data and cannot be recreated from source code alone.

Momentum TransformT 在 momentum/math/transform.h 將 transform 表示為 quaternion + translation + uniform scalar scale；其 composition 可直接下沉為 t1 + R(q1)(s1*t2)、q1*q2、s1*s2。joint_state.cpp 的 local channels 是 translationOffset + XYZ translation、pre-rotation 後接 Z/Y/X quaternion right-multiplication、exp2(log2Scale)；skeleton_state.cpp 的單 pass 明確要求 parent index 先於 child。parameter_transform.cpp::apply(ModelParameters) 是 sparse matrix-vector product 加 offsets；MHR pure-Torch adapter 則以 matrix multiplication 轉 joint params，並在 skeleton local builder separately 加 joint offsets。

Momentum linear_skinning.cpp 的 point LBS 先計算 worldTransform * inverseBindPose，再對每個 vertex 的 influences 累加 weighted affine point；另一 mesh overload 對 normal 使用 linear 3×3 block，source TODO 明確指出 non-uniform scale 時不是 inverse-transpose。Humanoit 的 body path 不是直接複製該 normal transform，而是對 posed canonical triangles 做 cross-product accumulation 再 normalize。

差異尚未全部經 fixture 解決前，不可聲稱 Numanoit 對應了哪條 reference path 的 exact parity；但這不阻止先實作 generic C kernels。

## 6. 不移植的上游 wrapper / tooling

以下為明確排除項：
- MHR classes: MHR, TorchCharacter, _Skeleton, _Mesh, _BlendShape, _ParameterTransform, _LinearBlendSkinning.
- Momentum C++ classes and framework: JointStateT, SkeletonStateT, ParameterTransformT, BlendShape, Eigen matrices, templates, Dispenso jobs.
- PyMomentum Python geometry/Torch bindings and Triton backends.
- MHR scripts/convert_assets.py, NPZ and FBX loaders, asset download clients.
- Humanoit FMR1 archive parser/packer and private body package.

保留的是可在 C 內清楚定義的 primitive operations，不保留其物件模型、data acquisition 或 packaging decisions。

## 7. Model-data 與 parity boundary

Source code 告訴我們如何使用 model arrays，不能提供 source code 本身未包含的實際 mesh、morph basis、skin weights、inverse-bind pose、trained network weights 和 topology。既然 Numanoit 不下載 MHR，這些資料不得列為目前 blocker，也不得假稱已由演算法恢復。

目前測試應只用：
- 手算 toy skeleton/mesh/weights；
- Numanoit 自行建立且具 source/provenance 的 procedural model profile；
- 使用者明確提供並確認可在該用途使用的 data（若未來另行決策）。

Synthetic tests 只能證明 kernel contract 和內部 consistency，不是 MHR real-asset parity。真實 MHR visual/vertex parity 在目前 no-asset direction 下標為 OUT OF SCOPE。

## 8. Source license separation

目前已知 source repositories 分別聲明：
- Meta MHR source code: Apache-2.0.
- Meta Momentum/PyMomentum source code: MIT.
- Humanoit repository code 和 public/body MHR-derived notice/license 需分別閱讀。

這些 code licenses 不替任何 MHR model data、private weights 或轉換後 asset 自動授權。Numanoit 以獨立實作為方向，不代表可無條件複製程式碼；採用具體源碼片段前仍需保留適用 notice 並核對條款。此文件不是法律意見。

## 9. 現有進度與下一步

| 項目 | 狀態 |
|---|---|
| 固定 MHR/Momentum/Humanoit source refs | RECORDED |
| MHR pure-Torch 與 PyMomentum-backed path 區分 | SOURCE-REVIEWED |
| 主要數學 kernels source sampling | PARTIAL |
| Humanoit body path consumers | PARTIAL |
| Euler quaternion product | source formulas preliminarily align as qpre * qz * qy * qx; executable fixture PENDING |
| FK/root/precision source differences | IDENTIFIED; TEST SPEC PENDING |
| 完整各 consumer call graph | PENDING |
| Native C math tests and fixtures | NOT STARTED |
| Native C/HLSL/build/runtime | NOT STARTED |
| MHR asset acquisition | NOT PART OF PLAN |
| FMR1 parser/packer | NOT PART OF PLAN |
| MHR real-asset numerical/visual parity | OUT OF SCOPE under current no-asset direction |

下一步按 N0/N1 執行：完成 consumers inventory、逐函式核對 source operation semantics，建立 rotation/FK/skin hand-calculated fixtures；之後依 NATIVE_REIMPLEMENTATION_PLAN.md 開始 C kernels，不等待任何 MHR download。
