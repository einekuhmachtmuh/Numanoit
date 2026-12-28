# Numanoit 工作狀態

更新日期：2026-12-28
工作 branch：main
目前狀態：**Option B 已核准；no-asset source algorithm reimplementation 已確立；MHR/Momentum/Humanoit source investigation 擴大但仍屬 PARTIAL；Euler quaternion product source-level 初步對齊；Numanoit native implementation 尚未開始。**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- 本輪開始時 main HEAD：`e7a7aae1a54beeeaeea193a0b4bdc72f0314eb0e`。
- 2026-12-28 深入 source audit 開始時 main HEAD：`b4cdbf6f1244c3e72e35d9350588c19aac005f46`；後續文件更新另有連續 commits，下一輪仍須重新查 HEAD/tree。
- 本輪文件修改持續推進 main；請每次工作開始重新查詢 branch、HEAD 和 tree，不以本欄 SHA 作為當前 HEAD。
- Repository 目前仍只有規劃／研究文件，沒有 Numanoit C source/header、HLSL、build.sh、test source、runtime executable 或已驗證的 model profile。
- 沒有執行 MSYS2 UCRT64 build、Windows runtime、D3D11.1 device test、PE import audit 或 performance test。

## 2. 已核准產品範圍與移植原則

- Option B：分階段建立 native character editor。
- Hair grooming：長期必要核心，排在第一個 body/editor milestone 之後。
- Clothing pattern/sewing：長期必要核心，排在第一個 body/editor milestone 之後。
- 第一 milestone 仍是 Win32 shell + diagnostics、D3D11.1 static renderer、C math/mesh/data、native body baseline、project persistence/interchange contract、basic Body/Face editor。
- **本輪明確方向：不是下載 MHR，而是以原始碼為行為依據，將 Humanoit 實際用到的 MHR/Momentum 功能拆成演算法與 data-flow，再以 C11 + Win32 + D3D11.1 自行重建。**
- 禁止把 MHR NPZ/FBX/release bundles、Humanoit FMR1、private model packages 或 parser/packer 作為 Numanoit build/test/runtime/release dependency。
- 演算法與模型資料分開：base mesh、topology、shape vectors、skin weights、inverse-bind transforms 和 trained corrective weights 不能只由公式推導。第一版以 Numanoit 自有 procedural/synthetic model profile 驗證；不宣稱 MHR real-model parity。
- CPU C kernels 是 correctness reference；D3D11.1 優先做 renderer。Compute shader 只在 profiling 證明收益後加入。

## 3. Source baseline pins

- Meta MHR v1.2.2：`137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum v0.1.114：`d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Humanoit 1.4.0：`b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- 以上是已讀 source 的基準，不代表最新 upstream；新一輪必須重新核對 refs。

## 4. 已查證的 source paths（仍非完整 audit）

### MHR / Momentum 上游

- MHR pure-Torch reference adapter：`mhr/_model.py`、`mhr/_torch_rig.py`、`mhr/utils.py`、`mhr/io.py`、`mhr/_rig_schema.py`；`_torch_rig.py` docstring 明確說明 runtime 尚未使用 TorchCharacter。
- MHR PyMomentum-backed production-facing path：`mhr/mhr.py`，載入 PyMomentum geometry Character 並建立 `pymomentum.torch.character.Character` backend；與 pure-Torch adapter 分開。parity test 受 MHR assets gate，本輪未執行。
- Momentum C++ primitives：`joint_state.cpp`、`skeleton_state.cpp`、`parameter_transform.cpp`、`linear_skinning.cpp`、`blend_shape.cpp`。
- 已追至底層 primitive：`TransformT` = quaternion + translation + uniform scale；composition 為 `t1 + R(q1)(s1*t2), q1*q2, s1*s2`。`ParameterTransformT::apply` = sparse matrix-vector product + offsets；`JointStateT` = translation offset + pre-rotation + `qz*qy*qx` + `exp2(log2Scale)`；`SkeletonStateT` 單 pass 要求 parent-before-child。
- MHR pose-corrective network architecture 在 `mhr/io.py` 可見：125×6 feature input、125×24 hidden layer、ReLU、dense output；weights/corrective vectors 是模型資料，不是 source 算法。
- Euler quaternion product 的三份 source formula 初步一致為 `qpre * qz * qy * qx`，但尚無 executable fixtures；仍待核對 root initialization、FK schedule/parent ordering、coordinate axes/units、precision/accumulation order、inverse bind、normal transform。

### Humanoit downstream consumers

- Runtime body path：`src/app/models.js` → `src/body/index.js` → `src/body/rig.js`，搭配 `parameters.js`、`shape.js`、`regions.js`、`creases.js`、`forefoot.js`。
- FMR1 `archive.js` / `scripts/body/pack.py` 是 Humanoit legacy package loader/converter，只供理解歷史資料 layout；不屬 Numanoit target。
- Pose/translation：`src/body/pose-data.js`、`scripts/body/poses.py`、`src/posing/translate.js`。
- Additional consumers：`src/app/auto-align/features.js`（joint/landmark mapping）、`src/app/overlay.js`（skeleton overlay）、`src/app/control-regions.js`（region controls）、`src/studio/fabric.js` / `figure.js`（surface/material data）、`src/dynamics/body-momentum.js`（Humanoit body-link force/moment/work calculation）。
- 進一步查明：`src/posing/translate.js` 是 parent-frame delta propagation 的獨立 kernel；`src/app/measurement-report.js` 消費 landmarks/keypoints；`src/studio/rig-export.js::skinSurface` 的 4-weight arrays 是 GLTF/export only；`src/dynamics/body-momentum.js` 是 Humanoit 自己的 body-link mechanics，不是 Meta Momentum solver。
- `scripts/body/poses.py` 是離線 SciPy least-squares pose fitting；不可當成 runtime dependency。
- `services/character-head`、`character-dna`、`character-body` 和 Epic engine 是獨立 data/engine paths；不能只依 virtualenv 名稱或 Momentum 字串把它們歸類成 MHR solver。

上述是 source sampling 和已找到的 consumers，不代表所有 call sites/features 已逐一追完。完整狀態依 NATIVE_REIMPLEMENTATION_PLAN.md 與 SOURCE_LOWER_LAYER_AUDIT.md 更新。

## 5. 文件權威與工作路由

- `README.md`：專案入口和固定技術目標。
- `WORKING_RULES.md`：工程限制、證據、授權與 no-MHR-asset 強制規則。
- `docs/WORK_PROMPT.txt`：每次工作程序。
- `docs/DOCUMENT_MAP.md`：文件職責、權威界線和任務路由。
- `docs/FEATURE_SCOPE_OPTIONS.md`：Option B 和產品功能範圍。
- `docs/TRANSLATE.md`：Humanoit 全 repo 結構、依賴、browser/platform replacement 和 license。
- `docs/SOURCE_LOWER_LAYER_AUDIT.md`：Humanoit downstream source consumers、legacy evaluator 和低階拆解。
- `docs/MHR_SOURCE_TRACE_PLAN.md`：Meta MHR/PyMomentum source semantics 和 implementation differences；source-only，不下載 assets。
- `docs/NATIVE_REIMPLEMENTATION_PLAN.md`：no-asset C11 data-oriented kernels、consumer inventory、model-data boundary、D3D strategy、N0–N8 plan。
- `docs/IMPLEMENT_PLAN.md`：phase、依賴、acceptance gates。
- `docs/IMPLEMENT_DETAIL.md`：proposed API/data layout/ownership/lifetime/error/thread/shader contracts。
- `docs/WORK_LOG.md`：append-only 工作歷史。
- `docs/LAST_WORK_REPORT.md`：最近一輪完整交接。

## 6. 下一個工作項目

**P0 — N0/N1: consumer inventory + mathematical convention fixtures**
1. 逐一追完已找到 consumers 的 import/call sites、輸入、輸出和 UI feature mapping，標記 REIMPLEMENT / NATIVE UI REPLACEMENT / OPTIONAL / EXCLUDE。
   - 分類已確認的主要群組：body evaluation/geometry/pose-edit = REIMPLEMENT；auto-align/overlay/control-region/measurement = NATIVE UI or projection replacement；bodyMomentum = separate physics feature；GLTF 4-influence conversion = export-only。
2. 對照 MHR pure-Torch、Momentum C++ 和 Humanoit JS，寫出 Euler order、quaternion、root、FK schedule、scale、coordinate/unit 和 skin influence 的手算 fixtures；不可先假設三條 implementation 等價。
3. 定義 generic C data model/profile view 與 scratch ownership；不採用 127/204/45/750/3000/8 作通用常數。
4. 之後實作 scalar/math kernels，再進 parameter map、shape accumulation、FK、corrective、LBS、body finish。
5. Win32 shell、D3D11.1 static renderer 和 C mesh foundation 可平行先行，不依賴 body model data。

## 7. Acceptance evidence / limitations

- Option B：已核准並記錄。
- No-MHR-asset native direction：已寫入 WORKING_RULES、WORK_PROMPT、DOCUMENT_MAP、MHR trace、native plan、implementation plan/detail、source audit、TRANSLATE 和 README。
- MHR/Momentum upstream source inspection：PARTIAL；已查 MHR production/pure-Torch path、Momentum TransformT/ParameterTransform/JointState/SkeletonState/SkinWeights/LBS 和 Humanoit consumer details；尚未形成完整 source trace/fixed numeric fixtures。
- Humanoit downstream consumer inventory：PARTIAL；本輪擴大了 inventory，未宣稱全 repo 完整。
- C/HLSL/build/test implementation：NOT STARTED。
- MHR real-model vertex/visual parity：在目前 no-asset 方向下 OUT OF SCOPE。
- MHR binary download / NPZ/FMR1 parser / model asset incorporation：NOT A TASK。
- 本輪沒有執行 UCRT64 build、C tests、Windows/D3D11 runtime、PE audit 或 benchmark。
- 本輪沒有下載 MHR bundles，沒有新增模型資產或第三方 runtime dependency。
