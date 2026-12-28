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

### 3.1 MHR pure-Torch

- mhr/_model.py：identity + face shape blend、parameter conversion、skeleton state、pose correctives、skinning 的高層執行順序。
- mhr/_torch_rig.py：quaternion product/rotation、Euler XYZ conversion、TRS state composition、FK、blendshape linear accumulation、parameter mapping、LBS。
- mhr/utils.py：Euler rotation 6D/9D representation 和 sparse layer abstraction。
- mhr/io.py：pose correctives network architecture；source 定義 125×6 feature input、125×24 hidden dimension、ReLU 和 3×vertex_count output projection。
- mhr/_rig_schema.py：rig/LOD array schema、joint/vertex/influence/FK-schedule shape checks。
- scripts/convert_assets.py：將原始 character/backend data 轉成 pure-Torch rig arrays 的開發流程。

Numanoit 只重建函數語意及可驗證 kernels，不移植 Torch modules、tensor/autograd、state_dict、NPZ loader 或資料資產。

### 3.2 MHR PyMomentum-backed path

mhr/mhr.py 透過 pymomentum.geometry.Character.load_fbx、PyMomentum geometry data 和 pymomentum.torch.character.Character 建立另一條 evaluator。這條路徑和 3.1 的 TorchCharacter 不是同一份 implementation；Meta 的 scripts/tests/test_torch_rig_parity.py 對照兩者的 vertices、skeleton state 和 input gradients。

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

1. **Euler rotation order**：MHR pure-Torch 的 Euler-to-quaternion formula、Humanoit rig.js 的 quaternion construction、Momentum joint_state.cpp reverse-axis loop/comment 不能先假設等價。以單軸、雙軸、三軸非交換 rotations 建 fixtures，直接比較 rotation matrix。
2. **Quaternion convention**：xyzw/wxyz storage、Hamilton product operand order、pre-rotation 左右乘、normalization 時機。
3. **FK schedule**：MHR uses precomputed fk_indices/fk_sizes; Humanoit loops joint array; Momentum source documents parent-before-child requirement. Validate acyclicity and either accept topological order or produce a schedule.
4. **Root joint**：Humanoit special-cases parent < 0; MHR Torch and Momentum state constructor semantics must be compared on root offset/rotation/scale.
5. **Scale**：MHR/Humanoit channels store log2 scale and apply exp2; confirm composition semantics and reject non-finite/out-of-range values.
6. **Coordinate/units**：MHR tests document right-handed axes (+X character-left, +Y up, +Z forward); Humanoit solver stores raw model geometry in centimetres before conversion to metres; verify every boundary rather than copying constants.
7. **LBS influences**：Humanoit evaluator reads up to eight sorted slots, while a separate render binding stores four. Native core must not silently truncate; use variable-length influences.
8. **Normals**：Momentum C++ source explicitly notes top-left matrix normal transform is not inverse-transpose for non-uniform scale. Humanoit recomputes vertex normals from posed triangles; Numanoit should define its own correct normal method.
9. **Precision/order**：MHR Torch computes skeleton state in double and casts back; Humanoit uses Float64 scratch for rig and Float32 geometry; accumulation order can differ. Define precision and tolerance per kernel.
10. **Corrective network**：MHR network structure is inspectable; trained weights and corrective shape vectors are data and cannot be recreated from source code alone.

差異尚未解完前，不可聲稱 Numanoit 對應了哪條 reference path 的 exact parity；但這不阻止先實作 generic C kernels。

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
| Euler/FK/root/precision source differences | IDENTIFIED; TEST SPEC PENDING |
| 完整各 consumer call graph | PENDING |
| Native C math tests and fixtures | NOT STARTED |
| Native C/HLSL/build/runtime | NOT STARTED |
| MHR asset acquisition | NOT PART OF PLAN |
| FMR1 parser/packer | NOT PART OF PLAN |
| MHR real-asset numerical/visual parity | OUT OF SCOPE under current no-asset direction |

下一步按 N0/N1 執行：完成 consumers inventory、逐函式核對 source operation semantics，建立 rotation/FK/skin hand-calculated fixtures；之後依 NATIVE_REIMPLEMENTATION_PLAN.md 開始 C kernels，不等待任何 MHR download。


文件狀態：**追溯計畫與已確認的來源地圖；不是完整 source audit、不是資產已下載證明、不是授權意見，也不是 Numanoit 實作或 parity 結果。**

目的：在 Numanoit 凍結 Momentum parser/solver contract 或開始真正移植前，沿著 Meta MHR 的原始資產、PyMomentum 的資料建立與數值運算、MHR 官方 reference implementation、Humanoit 的 FMR repack/JavaScript port，建立可逐欄位、逐運算、逐測試核對的證據鏈。目標不是照抄 Python/C++/JavaScript，而是理解每個輸入、轉換、運算、數值精度與資料語意，再決定哪些功能可由獨立純 C 實作承擔。

## 1. 查核基準及目前證據狀態

本計畫建立時查核到的 refs：

| 專案 | 版本／ref | commit | 本計畫中的角色 |
|---|---|---|---|
| Meta MHR | `v1.2.2` | `137525d1f27011afe65e475b9b3071518d43f954` | 模型定義、原始資料轉換、converted asset schema、PyTorch reference 與 parity tests |
| Meta Momentum / PyMomentum | `v0.1.114` | `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6` | MHR 轉換使用的 C++ library、Python geometry bindings、Torch backend/FK/skinning |
| Humanoit | `main` | `b802c2a8429c640fa871c23e3491e76a5778f9f4` | 下游 MHR 1.2.2 FMR packer、archive parser、JS rig 和 Humanoit 額外 anatomy/editor transforms |
| Numanoit | `main`，本計畫文件修改前 | `51a9791d975a97329369f24eeef42999dd74ef83` | 目標專案起始文件狀態；不是新文件修改後的 HEAD |

以上 refs 是本次查核基準。後續工作開始時必須再次查詢 branch/tag/ref；不可因本文件記有 SHA 就假設 upstream 沒有更新。Numanoit 文件修改本身也會改變 main HEAD。

**目前已確認：**
- MHR v1.2.2 release 存在，Meta MHR repository 標示 Apache-2.0。
- MHR v1.2.2 release metadata 列出 common 和 LOD 0 converted bundles；Meta 的 `scripts/check_release_assets.py` 明確把 common bundle 對應到 `rig.npz`，LOD bundle 對應到 `lod<N>.npz`，並檢查 bundle 內容與原始 `assets.zip` 轉換結果一致。
- MHR v1.2.2 `pixi.lock` 將 PyMomentum 固定在 0.1.114 的 platform-specific conda builds；`scripts/convert_assets.py` 會把安裝中的 PyMomentum version 寫入 `rig.npz` 的 `source_momentum_version`。
- MHR 同時有兩種重要 evaluation path：純 PyTorch `mhr._model.MHR` + `mhr._torch_rig.TorchCharacter`，以及載入原始 FBX/Model 的 `mhr.mhr.MHR` + `pymomentum.torch.character.Character`。官方 parity test 會比較兩條路徑。
- Humanoit 的 `scripts/body/pack.py` 使用 MHR v1.2.2 的 `rig.npz` 和 `lod0.npz` 產生 FMR1；Humanoit `src/body/rig.js` 自稱是 MHR v1.2.2 的 JS evaluation，並有額外 Humanoit body/editor 計算。
- Humanoit Git tree 沒有追蹤 `momentum.fmr`；Humanoit package 文件稱 Legacy Momentum 模型及兩張 studio map 沒有 public site package download/build path。

**尚未完成／不可宣稱：**
- 未在本次工作環境下載 common/LOD0 ZIP 或 `assets.zip`，未對本地檔案重新計算 SHA-256，未讀取 archive 內實際 `LICENSE.txt`。
- 尚未逐欄位完成 `rig.npz`／`lod0.npz` → FMR1 descriptor/payload → JS consumer → proposed C owner 的 lineage。
- 尚未完整逐函式追完 PyMomentum C++、Python bindings、Torch/Triton backends；目前只是 source tree/關鍵檔案抽樣。
- 尚未用同一組 real assets 執行 Meta official parity test、Humanoit JS output 或 Numanoit C output。
- 尚未取得任何可支持 Numanoit MHR numerical parity 的測試結果；MHR 模型資料的再散布權利亦未完成判定。

## 2. 先釐清：MHR、PyMomentum、Humanoit Momentum 是不同層

不能把「MHR」當成一份 Python 檔案，也不能把「Momentum」當成單一 solver：

1. **Meta MHR**：定義 parametric human rig、identity/pose/expression parameters、原始資產、轉換後 asset schema、pose correctives，以及 reference evaluation。
2. **Meta Momentum / PyMomentum**：Momentum 是 C++ character/geometry library；PyMomentum 提供 Python bindings 與 Torch interfaces/backends。它負責讀取 FBX/parameterization、建立 character/skeleton/skin weights，並提供部分 FK、parameter transform、skinning 等運算。PyMomentum 0.1.114 的版本應從 MHR v1.2.2 lock 和轉換結果核對，不能只用目前最新版替代。
3. **MHR pure-PyTorch path**：`mhr._torch_rig.TorchCharacter` 是另一套 reference implementation；`mhr._model.MHR` 使用它。它不是 `pymomentum.torch.character.Character` 的另一個檔名。
4. **MHR PyMomentum-backed path**：`mhr.mhr.MHR` 讀原始 FBX/Model，經 `pymomentum.geometry.Character.load_fbx` 和 `pymomentum.torch.character.Character` 建立模型；它與 pure-PyTorch path 由 Meta 的 parity test 對照。
5. **Humanoit downstream path**：Humanoit 先把官方 converted NPZ 資料 repack 成 FMR1，再由自己的 JavaScript `rig.js` 解碼與運算；`body/index.js` 另外疊加 Humanoit 的 proportional sculpt、forefoot、fairing、ground/height normalization、normals 和 UV seam expansion。不能把這些額外運算都歸因於 Meta MHR。
6. **Numanoit target**：以純 C11 重建選定的資料和算法責任；不得把 Python、PyTorch、Triton、PyMomentum C++ library 或 JS engine 引入 Numanoit runtime。這不代表開發期不可使用獨立 reference tooling，但 reference tooling 不可成為 runtime dependency。

概念資料鏈：

```text
Meta MHR raw release assets
  ├─ rig / model parameterization / FBX LOD / corrective inputs
  └─ LICENSE and source provenance
          │
          ▼  MHR scripts/convert_assets.py + pinned PyMomentum
  rig.npz + lod<N>.npz + release manifest/hashes
          │
          ├─ pure Torch: mhr._model.MHR + mhr._torch_rig.TorchCharacter
          └─ PyMomentum-backed: mhr.mhr.MHR + pymomentum.torch.character.Character
                         │
                         └─ Meta parity tests (real assets)
          │
          ▼  Humanoit scripts/body/pack.py
  gzip(FMR1 + descriptor + typed-array payloads)
          │
          ▼  Humanoit src/body/archive.js + src/body/rig.js
          │
          ▼  Humanoit src/body/index.js + parameters/shape/regions/creases/forefoot
          │
          ▼  Numanoit C format/algorithm contracts and independent tests
```

圖中的兩條 MHR evaluation paths 是比較基準，不是先驗認定完全相同的數學實作；應按官方測試精度和每個階段的輸出逐一確認。

## 3. 主要 upstream source map

### 3.1 Meta MHR v1.2.2

- [MHR repository/tag](https://github.com/facebookresearch/MHR/tree/v1.2.2)
- [README](https://github.com/facebookresearch/MHR/blob/v1.2.2/README.md)：模型參數、入口、安裝與模型使用方式。
- [mhr/_rig_schema.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/_rig_schema.py)：converted NPZ schema 和 shape validation。
- [scripts/convert_assets.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/scripts/convert_assets.py)：原始資產經 PyMomentum 讀取及輸出 rig/LOD arrays 的核心轉換程式。
- [mhr/_model.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/_model.py)：pure-PyTorch MHR evaluation pipeline。
- [mhr/_torch_rig.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/_torch_rig.py)：pure-PyTorch parameter transform, skeleton/FK, blend shape 和 LBS。
- [mhr/mhr.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/mhr.py)：PyMomentum-backed MHR constructor/load path。
- [mhr/utils.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/utils.py)：rotation 6D features、SparseLinear 和 pose-corrective helper。
- [mhr/download_assets.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/mhr/download_assets.py)：release asset URLs、manifest/hash 驗證和安全解壓。
- [scripts/check_release_assets.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/scripts/check_release_assets.py)：確認 converted bundles 可由 pinned raw assets 再產生。
- [scripts/tests/test_torch_rig_parity.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/scripts/tests/test_torch_rig_parity.py)：pure Torch 與 PyMomentum reference 的 real-asset parity tests。
- [tests/test_coordinate_system.py](https://github.com/facebookresearch/MHR/blob/v1.2.2/tests/test_coordinate_system.py)：檢查文件及 real model 的軸向；文件標示 right-handed，+X 為角色左方、+Y 向上、+Z 為角色前方。
- [MHR v1.2.2 release](https://github.com/facebookresearch/MHR/releases/tag/v1.2.2)：release archives 與 GitHub 提供的 size/digest metadata。

### 3.2 Meta Momentum / PyMomentum v0.1.114

- [Momentum repository/tag](https://github.com/facebookresearch/momentum/tree/v0.1.114)
- [C++ parameter transform](https://github.com/facebookresearch/momentum/blob/v0.1.114/momentum/character/parameter_transform.cpp)。
- [C++ joint state](https://github.com/facebookresearch/momentum/blob/v0.1.114/momentum/character/joint_state.cpp)。
- [C++ skeleton state/FK](https://github.com/facebookresearch/momentum/blob/v0.1.114/momentum/character/skeleton_state.cpp)。
- [C++ linear skinning](https://github.com/facebookresearch/momentum/blob/v0.1.114/momentum/character/linear_skinning.cpp)。
- [C++ blend shape](https://github.com/facebookresearch/momentum/blob/v0.1.114/momentum/character/blend_shape.cpp)。
- [PyMomentum Torch character](https://github.com/facebookresearch/momentum/blob/v0.1.114/pymomentum/torch/character.py)。
- [PyMomentum Torch skeleton-state backend](https://github.com/facebookresearch/momentum/blob/v0.1.114/pymomentum/backend/skel_state_torch.py)。
- [PyMomentum parameter-transform binding](https://github.com/facebookresearch/momentum/blob/v0.1.114/pymomentum/geometry/array_parameter_transform.cpp)。
- [PyMomentum skeleton-state binding](https://github.com/facebookresearch/momentum/blob/v0.1.114/pymomentum/geometry/array_skeleton_state.cpp)。
- [PyMomentum skinning binding](https://github.com/facebookresearch/momentum/blob/v0.1.114/pymomentum/geometry/array_skinning.cpp)。

上述 source index 是追溯入口，不表示每個檔案已完整讀完。PyMomentum 的 Torch path 可依 backend selection 選擇 Torch 或 Triton；必須追出 MHR v1.2.2 的實際環境、呼叫點和 backend，而不是把所有 Torch/Triton 路徑當成同一數值實作。

### 3.3 Humanoit 下游

- [scripts/body/pack.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/pack.py)：讀 `rig.npz` / `lod0.npz`、建立 gzip FMR1、typed-array descriptors、sparse arrays 及 signed-int16 packed shape/pose vectors。
- [src/body/archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)：FMR1 gzip 解壓、header/descriptor 解析及維度檢查。
- [src/body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)：MHR v1.2.2 JavaScript evaluation、sparse parameter accumulation、joint transforms、corrective network、affine palette 和 LBS。
- [src/body/index.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js)：model lifecycle、raw/body evaluate、cache、shape/pose integration、floor/height normalization、normals 和 render topology。
- [src/body/parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js)、[shape.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/shape.js)、[regions.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/regions.js)、[creases.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/creases.js)、[forefoot.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/forefoot.js)：需逐一判斷是 MHR inherited data/algorithm 還是 Humanoit additions。

## 4. 必須逐階段回答的技術問題

### A. 原始資產與 provenance

- v1.2.2 raw `assets.zip`、common bundle 和 LOD0 bundle 各自包含哪些檔案？每個 FBX、model、corrective input、LICENSE 的來源、size、SHA-256 和版本為何？
- `rig.npz` 及 `lod0.npz` 是由哪個轉換函式、哪個 PyMomentum build、NumPy/Python/zlib 環境與 source asset revision 產生？`source_momentum_version` 是否和 lockfile 一致？
- GitHub release 的 digest metadata 只代表 GitHub 列出的 bundle digest；必須實際下載後重新計算，並在解壓後保存每個 member 的 size/hash。不能以 release metadata 代替本地 payload verification。
- 轉換 ZIP 內的 `LICENSE.txt`、MHR repo LICENSE、PyMomentum LICENSE 及 Humanoit 的 notice 是否分別涵蓋 code、source model、converted model 和 derivative data？逐一閱讀原文後才能決定可否放入 fixtures/build/release。

### B. Data lineage / schema mapping

對 `rig.npz` 與 `lod0.npz` 的每個欄位記錄：
1. NPZ field name、dtype、shape、order、finite/range invariants。
2. raw asset 或 PyMomentum Character 的來源 field/property。
3. `convert_assets.py` 轉換步驟及任何 normalization/cast/derived data。
4. FMR1 array 名稱、dtype、byte offset/count、alignment、compression/quantization。
5. Humanoit JS 的 consumer、索引單位、資料 owner 和 cache lifetime。
6. Numanoit C proposed structure/function 和對應 golden fixture。

至少覆蓋：parameter transform、parameter names/sets/limits、joint offsets/prerotations/parents、FK schedule、inverse bind pose、corrective activation/sparse indices/weights、base shape、identity/expression shape vectors、face topology、UV/UV-face topology、skin indices/weights、corrective blendshapes。不可只列 array name；必須追 source of truth。

### C. Numerical call graph

逐一建立「入口 → 函式 → 輸入/輸出 → 數值慣例 → downstream consumer」：

1. **Parameter transform**：model parameter ordering、sparse matrix orientation、offset/bias、limits/parameter sets、rigid/pose/scaling 分組；MHR 的 204 channels 是否對應 Humanoit 使用的 204 channels，哪一些被 UI controls 改寫或留零。
2. **Joint local state**：translation offset、XYZ Euler rotation、joint prerotation、log2 scale → quaternion/TRS；核對 Euler intrinsic/extrinsic wording、rotation multiplication order、quaternion component order、normalization policy。
3. **Forward kinematics**：joint parent hierarchy、root special case、prefix multiplication schedule、global state composition、double/float conversion、Torch/Triton/C++ backend differences。
4. **Identity and expression blend shapes**：45 identity coefficients、72 facial expression coefficients、base-shape accumulation、array ordering、shape vector precision 和 cache semantics。
5. **Pose correctives**：joint rotation → 6D features（first two rotation-matrix columns）；first two joints 是否排除、feature count、feature order、sparse activation matrix、hidden layer size/activation、packed pose displacement decode、是否與 LBS 前相加。
6. **Skinning**：inverse bind pose、joint global transforms、transform multiplication order、affine matrix layout、skin influence ordering/count/termination、weight normalization、threshold、parallel accumulation order。
7. **Humanoit post-process**：bind-space `sculpt`、region masks、forefoot/lip changes、fairing/creases、grounding、height normalize、normals、canonical/welded topology 和 UV/render topology expansion。拆開 `evaluateRaw` 和 full `evaluate`，列出 optional paths/cache invalidation。

對每項數學都必須從 source/headers/test 驗證前提及資料語意；若只由函式名稱或註解推導，標記 UNKNOWN。

### D. Reference implementation differences

至少三種 reference 分開處理：
- Meta MHR pure Torch：`mhr._model.MHR` + `mhr._torch_rig.TorchCharacter`；
- Meta MHR PyMomentum-backed：`mhr.mhr.MHR` + `pymomentum.torch.character.Character` 和實際 backend；
- Humanoit JS：`src/body/archive.js` + `src/body/rig.js` + `src/body/index.js`。

Meta official parity test 的 vertices/skeleton/gradient tolerance 必須按測試原文記錄，不可移用成 Numanoit 的接受門檻；Numanoit 需要另外定義與理由。Humanoit output 與 upstream MHR output 不同時，先按額外 sculpt/fairing/scale/pose/editor operations 解釋，不可一概標成 port error。

## 5. 執行階段與產物

| Gate | 工作 | 必要產物 | 通過條件 |
|---|---|---|---|
| M0 — Ref freeze | 核對 MHR、Momentum、Humanoit tags/commits、release/lockfile/依賴版本 | `MHR_SOURCE_TRACE_PLAN.md` 更新的 source register | 所有比較都綁定可重查 SHA；版本不一致明確標記 |
| M1 — Asset provenance | 下載 common/LOD0 release bundles 到 checkout 外的 private scratch；驗 ZIP、安全 member path、size、SHA、embedded notices | 不提交 binary 的 local manifest/hash report | 實際 bytes 已驗證；license/notice 狀態清楚；無資產進入 Git |
| M2 — Conversion lineage | 追 `convert_assets.py` 和 `_rig_schema.py`；建立每個 NPZ array 的 provenance/consumer table | 欄位 lineage table、conversion dependency record | 每個被 FMR 使用的 array 都有來源和 consumer；未使用欄位也有明確分類 |
| M3 — MHR evaluator | 追 `_model.py`、`_torch_rig.py)、`mhr.py)、official tests | stage graph、reference inputs/outputs、tolerance record | 能由 source 解釋整條 model evaluation；測試條件和 skip 條件已核實 |
| M4 — PyMomentum | 追 pinned C++、geometry bindings、Torch backend、backend selection、lockfile/ABI | C++/Python/Torch call graph、version/precision/backend matrix | MHR conversion 實際依賴和 runtime path 均能定位；未追完項目列明 |
| M5 — Humanoit port | 追 pack.py/FMR parser/rig.js/body/index.js 及所有 helper | NPZ→FMR→JS array mapping、upstream-vs-downstream delta list | 每個 algorithmic difference 有 source evidence 或標記 UNKNOWN |
| M6 — C contract draft | 根據 M0–M5 更新 `IMPLEMENT_DETAIL.md` 和 `SOURCE_LOWER_LAYER_AUDIT.md` | checked parser/API contracts、unit/precision/ownership map | 不把 JS artifact layout 誤當 upstream MHR canonical format；所有 C API 仍明確標示 proposed |
| M7 — Golden design | 設計 neutral、single-axis、combined pose、identity、expression、corrective on/off 和 edge-case cases | deterministic test-case specification 和 asset-local runner plan | 同一輸入能比較 MHR references、Humanoit path 和 Numanoit；容差有量綱和來源 |
| M8 — Trace readiness | 完成風險、license、未解問題及實作順序 review | trace report + WORK_STATUS updates | 下節 MHR-TRACE-READY 條件全數滿足，才可凍結 Momentum solver contract |

M1 可在 M3/M4 trace 進行期間平行準備，但不可因資產已取得就跳過 code lineage；M2–M5 可交錯進行，但每個欄位與演算法須標示 trace status。

## 6. Asset/source release records to verify locally

Meta MHR v1.2.2 GitHub release metadata currently reports:

| Release asset | Intended contents | Listed size | Listed digest |
|---|---|---:|---|
| [mhr-assets-v1-common.zip](https://github.com/facebookresearch/MHR/releases/download/v1.2.2/mhr-assets-v1-common.zip) | `rig.npz` + `LICENSE.txt`，由 Meta check script 對應 | 241,332 bytes | `e8fa874ccdaa12a87ee830d5aac84581c68bde6dceb919836d75c39671c05724` |
| [mhr-assets-v1-lod0.zip](https://github.com/facebookresearch/MHR/releases/download/v1.2.2/mhr-assets-v1-lod0.zip) | `lod0.npz` + `LICENSE.txt`，由 Meta check script 對應 | 105,456,872 bytes | `9fb40c41bb2a629c670c2133bde36341546ee37a08ed0128ea2cbe3eb8fb9183` |
| [assets.zip](https://github.com/facebookresearch/MHR/releases/download/v1.2.2/assets.zip) | 原始 assets bundle；Meta check script 以它重新轉換檢查 derived bundles | 198,943,157 bytes | `e4f4f205cd87c0fa106577ba1de4fc763e4eb197c924461d2ef7e6944e9d6b94` |

這些數值是 GitHub Release API 列出的 metadata，並非 Numanoit 已完成下載或本地 hash verification。M1 應優先取得 common + LOD0 bundles（若僅研究 Numanoit 的 LOD0 baseline）；需要驗證 conversion reproducibility 時，才評估是否另需原始 `assets.zip`。不要將大檔案放進 Numanoit Git 或 public fixtures。

## 7. License/provenance policy for this trace

- MHR v1.2.2 repository code 的 `LICENSE` 是 Apache-2.0。
- Momentum/PyMomentum v0.1.114 source 的 repository `LICENSE` 是 MIT；此為另一個 repository/license，不因被 MHR 使用而合併成 Apache-2.0。
- MHR release bundles 內的 `LICENSE.txt` 必須在 M1 實際解壓後閱讀並保存 SHA/notice record；不可只用 repository LICENSE 推斷模型資料權利。
- Humanoit `scripts/body/pack.py` 把輸入 `LICENSE.txt` 複製到 FMR output；需追明來源、用途、是否完整，以及 Humanoit `public/body/NOTICE.txt` 的 attribution。
- Numanoit 目前規則禁止未明確允許再散布的 assets 進入 Git、fixtures、build 或 release。即使可在本機用於研究，也要與 source checkout 分離。
- 若 Numanoit 直接複製 Meta/PyMomentum/Humanoit source code，應記錄各個檔案的原始 license、copyright/notice、改動和相容性；若獨立重寫，也不得聲稱原演算法已被驗證或取得資料權利。

## 8. MHR-TRACE-READY 與 implementation gate

只有下列條件全部有文件和 evidence，才能標記 **MHR-TRACE-READY**：

1. upstream tags/commits、PyMomentum version、Humanoit commit 和 release asset manifest 全部 pinned。
2. 目標 LOD 所需 archive 的實際 bytes 已下載、size/hash 驗證；archive members 和 license/notice 已檢查。
3. 每個進入 Humanoit FMR 的 NPZ array 都有完整 lineage、dtype/shape/units/ordering/precision/consumer。
4. Parameter transform、local state、FK、blend shape、pose corrective、LBS 和 Humanoit post-processing 的 call graph 追至具體 source/header/test。
5. MHR pure Torch、PyMomentum-backed、Humanoit JS 三條路徑的差異已列出；沒有把不同結果用一個籠統 tolerance 蓋過。
6. Coordinate axes、units、Euler/quaternion convention、matrix/palette layout、index topology 和 weight semantics 已由 source/tests/assets 核實。
7. Golden case 設計可重現，MHR 和 Humanoit reference output 的來源、比較方式與 tolerance 有記錄。
8. Code license、asset license、NOTICE、derivative/distribution 限制分開判斷。
9. Numanoit 的 C contract 僅記錄已驗證行為；所有尚未決定的功能、資料和數值差異明確標示。

MHR-TRACE-READY **不等於** Numanoit MHR implementation、BUILD-PASS、TEST-PASS、RUNTIME-PASS、numerical parity 或 redistribution clearance。這些仍需各自的 source/test/runtime/license acceptance gates。

## 9. 本輪初步 trace progress

| 工作 | 狀態 |
|---|---|
| Pin MHR v1.2.2 / Momentum v0.1.114 / Humanoit v1.4.0 source refs | 初步完成；開始下一輪仍須重查 upstream refs |
| 確認 common/LOD0 release assets metadata 和 NPZ member 對應 | metadata/source mapping 已確認；本地 binary 未下載/驗證 |
| 讀 MHR conversion/schema/model/TorchCharacter/parity/coordinate source | 關鍵檔案已抽樣；不是全檔逐行 audit |
| 讀 Momentum C++/PyMomentum 關鍵 paths | tree 與部分關鍵檔已讀；完整呼叫鏈及 backend 尚未完成 |
| 讀 Humanoit FMR packer/parser/rig/body evaluate | 關鍵檔已抽樣；尚未完成所有 helper/branches 的差異表 |
| NPZ→FMR→JS per-array lineage | 尚未開始完整整理 |
| Real-asset golden comparisons | 未執行 |
| License/asset redistribution review | 未完成；不可宣稱可再散布 |
| Numanoit C API freeze / MHR parity | 未開始 / BLOCKED by trace gates |

## 10. 下一個工作切片

先執行 **M1 — Asset provenance** 與 **M2 — Conversion lineage 的最小 vertical slice**：在 checkout 外的 private scratch 取得 Meta MHR v1.2.2 common + LOD0 bundles，驗證 metadata-listed digest，安全列出 ZIP members 並讀取 embedded license；接著逐欄檢查 `_rig_schema.py`、`convert_assets.py`、`scripts/body/pack.py`，建立第一版 rig/LOD0 NPZ → FMR1 array mapping。若工具無法取得或核實檔案，保留明確 blocker 並提供官方 release links，不可改用不相同版本代替。

獨立的 Win32 shell、D3D11.1 static renderer、synthetic mesh/math tests 可以按 `IMPLEMENT_PLAN.md` 繼續進行；它們不需要等待 MHR assets，也不可把 synthetic success 稱為 MHR parity。
