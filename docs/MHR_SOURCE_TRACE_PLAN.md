# MHR 上游 source investigation（不取得模型資產）

文件狀態：**source-only investigation plan；不得解讀為下載 MHR、打包 MHR assets 或引入 MHR runtime 的工作指示。** Numanoit 的正式重建方向以 [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md) 為準。

## 1. 目標與禁止事項

追溯 Meta MHR、Momentum/PyMomentum 以及 Humanoit 真正呼叫到的程式路徑，目的在找出需要重寫的數學行為、資料語意、數值順序和功能 consumers。Numanoit 不下載或要求 MHR model assets，不把 NPZ、FBX、FMR1 或 Humanoit private package 作為建置、測試、runtime、release 或 acceptance dependency。

明確禁止將下列行為列為本計畫的 gate 或預設工作：
- 下載 MHR common / LOD bundles、raw assets.zip、FBX 或其他模型資料。
- 在 Numanoit 內建立 MHR archive、NPZ 或 FMR1 loader/packer。
- 將 MHR real-asset parity 設成 native solver contract freeze 前提。
- 不得把 MHR model weights 設為 source-independent C/Win32/D3D 工作的前置條件。MHR assets 本身不應阻止日後不依賴該資料的工作；但 Numanoit 另受全 repository global gate 約束：Humanoit 全 repository audit 通過前，任何 production C11/HLSL/Win32/D3D/runtime/build/test implementation 均不得開始，詳見 SOURCE_DECOMPOSITION_PLAN.md §8。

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
| LBS | _torch_rig.py | linear_skinning.cpp | rig.js skin() | weighted transforms; each source path has its own influence-row contract |
| Surface normals | separate mesh path | linear_skinning.cpp has a normal-transform caveat | body/index.js normals() | canonical topology face accumulation and safe normalization |
| Body sculpt/fairing | not MHR core | not assumed | shape.js / creases.js / forefoot.js | separate Humanoit-derived geometry kernels |

這是已讀關鍵 source 的 operation map，不代表整個 upstream call graph 已完成。對未讀函式要標 PENDING，不可由 class 名稱推論。

### 4.1 Momentum C++ primitive：資料表示與實際運算

以下是對 pinned Momentum source 的讀碼記錄；它描述的是該 commit 的實際實作，不自動等同 Numanoit contract。

- **Quaternion representation**：momentum/math/types.h 將 Quaternion<T> alias 到 Eigen::Quaternion<T>。Eigen 5.0.1 source 明確規定 coeffs()/pointer-map 的 memory order 是 [x,y,z,w]，scalar constructor 的 argument order 是 (w,x,y,z)；default Eigen Quaternion constructor 本身不初始化，而 TransformT default constructor 明確呼叫 Quaternion::Identity()。跨 C/HLSL/profile/serialization boundary 必須自行明訂 layout，不能以 constructor order 推斷 memory order。
- **TRS primitive**：TransformT<T> 只保存 quaternion rotation、3D translation、uniform scalar scale，default value 是 identity。Point transform 是 t + q.rotate(s*p)。TransformT × TransformT 的 operator* 為 t = t1 + q1.rotate(s1*t2)、q = q1*q2、s = s1*s2，左側 transform 後作用；TransformT × Eigen::Affine3 則回傳 general Affine3，因右側可含 shear/non-uniform scale。Quaternion unit length 由 caller 負責，TransformT 不強制 normalization。fromMatrix 以 linear block 第一欄 norm 當 scale，並依 uniform-scaled rotation precondition 建立 quaternion；不是 general affine decomposition。
- **Eigen quaternion arithmetic boundary**：Eigen 5.0.1 的 Quaternion×Quaternion 是標準 Hamilton product。令 `a=(aw,ax,ay,az)`、`b=(bw,bx,by,bz)`，則 `a*b=(aw*bw-ax*bx-ay*by-az*bz, aw*bx+ax*bw+ay*bz-az*by, aw*by+ay*bw+az*bx-ax*bz, aw*bz+az*bw+ax*by-ay*bx)`；輸出 constructor 依次給出 w、x、y、z，product 本身不 normalize。Quaternion×Vector3 使用最佳化式 `u = 2(q_vec × v)`、`v' = v + q_w u + q_vec × u`，沒有先除以 quaternion norm；source 對 rotation interpretation 要求 unit quaternion。`toRotationMatrix()` 的 component expansion 為 `[[1-2(y²+z²), 2(xy-zw), 2(xz+yw)], [2(xy+zw), 1-2(x²+z²), 2(yz-xw)], [2(xz-yw), 2(yz+xw), 1-2(x²+y²)]]`。Momentum TransformT::rotate/point transform 是透過該 Eigen vector operator，故其 arithmetic path 不等於 MHR/Humanoit 每次乘法後 normalize 的 JS/Torch wrapper。
- **Affine conversion boundary**：fromMatrix() 假定線性區塊是無 shear、無 non-uniform scale、無 reflection 的 uniform-scaled rotation。實作以第一欄長度估 scale，再除以 scale 建 quaternion；source TODO 明示尚未偵測 non-uniform scale/shear/reflection。因此 Numanoit 不可把此函式當一般 affine decomposition。
- **Joint definition and seven channels**：kParametersPerJoint 是 7，順序 [tx,ty,tz,rx,ry,rz,sc]；JointT 另有 parent、preRotation 和 parent-local translationOffset。JointStateT::set 以 identity parent 作 root 起點，local translation = translationOffset + XYZ channels，local rotation 從 pre-rotation 開始，接著依 loop 次序 Z、Y、X 逐項右乘 axis quaternion，local scale = exp2(log2Scale)，最後 world = parent * local。
- **Rotation comment inconsistency**：joint_state.h 說 rotation order 是 rz * ry * rx；joint_state.cpp 的 loop 實際執行 qpre * qz * qy * qx，但同一段註解卻寫成 Rpre * Rx * Ry * Rz。這是 source 內部的文字／程式不一致。MHR pure-Torch 與 Humanoit JS 的 explicit quaternion expansion 可與 code multiplication sequence 作初步代數對照；在 non-commuting rotation fixture 未執行前，不能把跨實作 numeric equivalence 標為已驗證。
- **Skeleton schedule**：SkeletonT constructor 檢查每個 parent 是 invalid sentinel 或 parent < jointIndex；SkeletonStateT::set 因此前提只做 joint index 遞增的 single forward pass，child 直接讀取已計算的 parent state。後者本身不修復或排序錯誤 hierarchy；若直接輸入違反前提的 array，可能讀到未計算 state。Numanoit 應在 profile boundary 驗證並建立明確 schedule。
- **Parameter mapping**：SparseRowMatrix<T> 是 Eigen::SparseMatrix<T, RowMajor>。在 pinned Eigen 5.0.1，row-major SparseMatrix 以 `outerIndex`（row range）、`innerIndex`（column index）、`value` arrays 表示；`innerNonZeros` 為 optional，未配置時資料為 compressed。Momentum 的右乘 operand 是 column vector，故 Eigen SparseDenseProduct 的 RowMajor/column-vector specialization 逐 row 用 InnerIterator 走訪，並將交錯 entries 分派到 `tmp_a`、`tmp_b` 兩個 accumulators：第 1、3、5…個 iterator value 加入 `tmp_a`，第 2、4、6…個加入 `tmp_b`，最後以 `tmp_a + tmp_b` 寫回。這與 scalar reference 常用的單一左至右 sum 有不同 floating-point reduction order。ParameterTransformT::apply(ModelParameters) 計算 A*p + offsets；header 將內部 offsets 標成 deprecated。另一 overload apply(CharacterParameters) 計算 A*pose，再將非空的 CharacterParameters.offsets 加入結果。這兩種 offset 所屬層級不同；MHR pure-Torch adapter 的 dense matrix mapping 本身不加 bias，joint translation offset 另由 skeleton local build 加入。
- **Skin binding and LBS**：Momentum SkinWeights 是每 vertex 固定 8 欄、row-major 的 joint-index/weight matrix。header 說 weight sum 預期為 1，但 setter 不做 normalization；setter 會靜默截掉超過 8 個 influences，且 per-row wgt 長度不足屬於未滿足的 precondition。applySSD 先建立 worldTransform * inverseBindPose palette，再逐 vertex 執行 Σ weight * (M * [position,1])；第一個 exact zero weight 就停止，並假設 active slots 連續排列。這些是 legacy implementation behaviors，不是 Numanoit 應複製的限制。
- **Normals and parallelism**：mesh overload 將 palette 的 3×3 linear block 乘 normal，再做 weighted accumulation 和 normalize；source TODO 指出 non-uniform scale 時這不是正確 inverse-transpose。dispenso::parallel_for 的 chunk size 是該 source implementation 的執行策略，不是數學 contract，也不構成 Numanoit dependency。

### 4.2 三條 evaluator 的已見差異

| Concern | MHR pure-Torch reference | Momentum C++ primitive | Humanoit JS evaluator |
|---|---|---|---|
| Runtime identity | _torch_rig.py 明言 runtime 尚未使用；供 reference/parity path | PyMomentum 使用的 C++ operation layer | Humanoit 自己的 legacy JS array evaluator |
| Parameter map | dense einsum(A,p)，不在該 operation 加 matrix bias；joint offset 另加 | row-major sparse A*p + offsets；另一 overload 可加 character offsets | paramData/paramRow/paramCol 逐項累加到 local channels；joint translation offset 另加 |
| Quaternion normalization | state composition / vector rotation 會 normalize 輸入 quaternion | TransformT 不強制 unit quaternion；caller 維持 invariant | mulQ 對每次輸出 quaternion normalization |
| FK | 按 pmi level schedule 做 batched parent/child gather，計算區段使用 double 再 cast 回輸入 dtype | 依已排序 joint array 單 pass；constructor enforce parent-before-child | joint array 單迴圈，依 parent index 讀先前 state |
| Skin influence termination | 以 weight > 1e-5 篩選 flattened entries，再 scatter-add | 固定 8 slots，第一個 exact zero weight break | Momentum body rig 固定 8 slots，以 weight <= 1e-5 break；另有 translatePose optional offsets，但它是 pose-edit，不是 LBS |
| Output and precision | Torch tensor/autograd semantics；FK temporary double | template scalar 可為 float/double；Eigen storage and operations | joint/palette/features scratch Float64，mesh output Float32 |
| Normals | 該 evaluator path 的主要 LinearBlendSkinning 以 point path 為核心，不能由此推定 Humanoit finish normals | direct matrix normal path 有 non-uniform-scale caveat | body finish 另在 canonical topology 重算 normals |

表格只涵蓋本次已讀 operation；不代表完整 repository call graph，也不代表三種 backend 的 parity。尤其 influence threshold、quaternion normalization、FK schedule、root handling、normal generation 和 accumulation order 都需要 Numanoit-owned executable fixtures。
### 4.3 本輪直接檢查的 pinned source files

以下均以 §2 記錄的 repository commit 為基準。Repository publisher：Meta Platforms, Inc.（MHR、Momentum）；Humanoit repository publisher/maintainer：Humanoit upstream project。

**Momentum v0.1.114 — commit d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6**
- [momentum/math/types.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/math/types.h) — Eigen aliases、Quaternion component storage、affine types。
- [momentum/math/transform.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/math/transform.h) 與 [transform.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/math/transform.cpp) — TransformT representation、composition、inverse、matrix conversion。
- [momentum/character/types.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/types.h) — joint parameter stride and names。
- [momentum/character/joint.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/joint.h)、[joint_state.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/joint_state.h)、[joint_state.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/joint_state.cpp) — joint data、local transform construction、rotation order comment/code comparison。
- [momentum/character/skeleton.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skeleton.h)、[skeleton.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skeleton.cpp)、[skeleton_state.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skeleton_state.cpp) — parent index invariant、single-pass FK。
- [momentum/character/parameter_transform.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/parameter_transform.h) 與 [parameter_transform.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/parameter_transform.cpp) — sparse row matrix representation and apply overloads。
- [momentum/character/skin_weights.h](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skin_weights.h)、[skin_weights.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/skin_weights.cpp)、[linear_skinning.cpp](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/momentum/character/linear_skinning.cpp) — fixed influence layout、setter behavior、palette、point and normal LBS。

**Momentum dependency / Eigen boundary**
- [Momentum CMakeLists.txt](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/CMakeLists.txt) 使用 `find_package(Eigen3 CONFIG REQUIRED)`，並拒絕 `Eigen3_VERSION < 5.0.0` 或 `>= 5.1.0`；所以 CMake 接受 5.0.x，不是固定只能 5.0.1。
- [Momentum pixi.toml](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/pixi.toml) 的 constraint 是 `eigen >=5.0.0,<5.1`；對應 [pixi.lock](https://github.com/facebookresearch/momentum/blob/d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6/pixi.lock) 對本 repo 鎖定的 conda-forge environment resolved package 為 Eigen 5.0.1（包含 win-64）。因此本節 Eigen internal source check 以 Eigen 5.0.1 release tag 為基準；不能把 5.0.1 說成 CMake 對所有系統 package 的唯一容許版本。
- Eigen 5.0.1 tag commit：`bc3b39870ecb690a623a3f49149a358b95c5781d`。本輪直接核對官方 versioned source docs：[Quaternion.h](https://libeigen.gitlab.io/eigen/docs-5.0.1/Quaternion_8h_source.html)、[SparseMatrix.h](https://libeigen.gitlab.io/eigen/docs-5.0.1/SparseMatrix_8h_source.html)、[SparseDenseProduct.h](https://libeigen.gitlab.io/eigen/docs-5.0.1/SparseDenseProduct_8h_source.html)，其頁首標示 `5.0.1-dev+bc3b3987`。
**MHR v1.2.2 — commit 137525d1f27011afe65e475b9b3071518d43f954**
- [mhr/_torch_rig.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/_torch_rig.py) — pure-Torch primitive evaluator。
- [mhr/_model.py](https://github.com/facebookresearch/MHR/blob/137525d1f27011afe65e475b9b3071518d43f954/mhr/_model.py) — high-level MHR forward path。

**Humanoit 1.4.0 — commit b802c2a8429c640fa871c23e3491e76a5778f9f4**
- [src/body/archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js) — FMR1 body-array descriptors and fixed eight-slot weight dimension.
- [scripts/body/pack.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/pack.py) — legacy body archive writer and source array names.
- [src/body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js) — array-oriented JS FK、packed data、correctives、palette and fixed-slot LBS.
- [src/posing/translate.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js) — separate parent-frame joint-offset propagation and weighted vertex-delta kernel.
- [src/math/mesh.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/math/mesh.js) — topology, normal accumulation and four-influence export conversion.

上述 URLs 指向實際讀取的 pinned files；未列出的 helper、indirect callers、tests 和其他 model branches 仍不在此輪完整 audit 範圍。
## 5. 必須逐項解決的 source differences

1. **Euler quaternion product**：MHR _euler_xyz_to_quaternion、Humanoit rig.js 的 Euler expansion，以及 Momentum joint_state.cpp 的 Z→Y→X right-multiplication，可作初步代數對照；Momentum 同段註解寫出的 Rpre * Rx * Ry * Rz 與 loop 實際乘法次序不一致（詳 §4.1）。在單軸、雙軸、三軸 non-commuting rotation fixtures 執行前，狀態維持 SOURCE-REVIEWED / NUMERIC-TEST-PENDING，不得稱為三者已驗證一致。
2. **Quaternion convention**：xyzw/wxyz storage、Hamilton product operand order、pre-rotation 左右乘、normalization 時機。
3. **FK schedule**：MHR uses precomputed fk_indices/fk_sizes; Humanoit loops joint array; Momentum source documents parent-before-child requirement. Validate acyclicity and either accept topological order or produce a schedule.
4. **Root joint**：Humanoit special-cases parent < 0; MHR Torch and Momentum state constructor semantics must be compared on root offset/rotation/scale.
5. **Scale**：MHR/Humanoit channels store log2 scale and apply exp2; confirm composition semantics and reject non-finite/out-of-range values.
6. **Coordinate/units**：MHR tests document right-handed axes (+X character-left, +Y up, +Z forward); Humanoit solver stores raw model geometry in centimetres before conversion to metres; verify every boundary rather than copying constants.
7. **LBS influences**：Humanoit Momentum body archive 由 `scripts/body/pack.py` 寫出固定 8 欄 `weights` 與 `jointIds`；`src/body/archive.js` 驗證 `weights.length === 73639 * 8`，`src/body/rig.js::skin()` 每個 vertex 固定讀 8 slots，遇 `weight <= 1e-5` 即停止，沒有 `skin.offsets` 分支。`src/posing/translate.js` 是另一個 pose-edit kernel，接受 optional `skin.offsets` CSR rows；Body archive 的 `offset`（單數）是 joint translation offsets，並非 skin row offsets，而 Body/Epic callers 可共用此 helper。Momentum SkinWeights 固定 8 欄，setter 對超過 8 的資料靜默截斷且不負責 normalization；applySSD 以第一個 exact-zero weight 停止。Humanoit `applySkin4` / `studio/rig-export.js::skinSurface` 只在 GLTF/rig export 時取前四項並重新正規化，不能當成 CPU solver 規格。Native core uses validated variable-length influences。
8. **Normals**：Momentum C++ source explicitly notes top-left matrix normal transform is not inverse-transpose for non-uniform scale. Humanoit recomputes vertex normals from posed triangles; Numanoit should define its own correct normal method.
9. **Precision/order**：MHR Torch computes skeleton state in double and casts back; Humanoit uses Float64 scratch for rig and Float32 geometry; accumulation order can differ. Define precision and tolerance per kernel.
10. **Corrective network**：MHR network structure is inspectable; trained weights and corrective shape vectors are data and cannot be recreated from source code alone.

上游 primitive 的精確資料表示與運算只在 §4.1 記錄；本節只保留待解差異，避免同一 source facts 在兩處同步維護。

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
| Euler quaternion product | code-expression alignment is preliminary; Momentum inline comment conflicts with multiplication loop; executable fixtures PENDING |
| FK/root/precision source differences | IDENTIFIED; TEST SPEC PENDING |
| 完整各 consumer call graph | PENDING |
| Native C math tests and fixtures | NOT STARTED |
| Native C/HLSL/build/runtime | NOT STARTED |
| MHR asset acquisition | NOT PART OF PLAN |
| FMR1 parser/packer | NOT PART OF PLAN |
| MHR real-asset numerical/visual parity | OUT OF SCOPE under current no-asset direction |

下一步按 N0/N1 執行：完成 consumers inventory、逐函式核對 source operation semantics，建立 rotation/FK/skin hand-calculated fixtures。只有在 SOURCE_DECOMPOSITION_PLAN.md §8 global gate 通過後，才依 NATIVE_REIMPLEMENTATION_PLAN.md 的 N0–N8 gate 開始 C kernels；不等待任何 MHR download。
