# Last Work Report

## 結論

本輪依序讀取 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，確認 main branch、HEAD 與 repository tree；再依規則追讀 Meta MHR、Momentum/PyMomentum、Humanoit 的 pinned source，以及本專案三份權威研究／規劃文件。

本輪完成兩項工作：

1. 修正 skin influence source boundary：Humanoit Momentum body CPU LBS 是 fixed 8-slot；optional CSR offsets 屬於獨立的 translatePose helper；4-slot applySkin4 屬於 export adapter。
2. 把 OOP/framework wrappers 對應到 plain data、explicit workspace 和 primitive functions；並新增六項 machine-readable N1 starter vectors。

沒有新增 Numanoit C/HLSL/build/test source，沒有執行 Numanoit implementation tests、build 或 runtime。

## 查核基準

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- Branch: main
- 本輪開始時 main HEAD：c180c504ee817b201ecaa042c71c2f32d104e4db
- 本輪文件更新 commits：
  - MHR_SOURCE_TRACE_PLAN.md: 1ef16ffff9595ec87491902fa6939859826c2c74
  - SOURCE_LOWER_LAYER_AUDIT.md: e965dcb7bb8660685f9fcc29829e262fa29f5a2e
  - NATIVE_REIMPLEMENTATION_PLAN.md wrapper map: a33e9d36cedd52ac2557997833af90368a437380
  - WORK_LOG.md source-correction entry: ebcf04126c5f29d5044f5c7d6beac4498e82c762
  - LAST_WORK_REPORT.md source-correction report: 4fbf374a4566ab3ca80c77e654a19ed7cdadaeeb
  - WORK_STATUS.md source-correction status: 3262dff646fe2a86d2d4c304a0a5e095fb5c9db1
  - docs/N1_CORE_FIXTURES.json: e82c23da18028e39bec49e3ee1bfe32b5c63fa85
  - NATIVE_REIMPLEMENTATION_PLAN.md fixture link/status: d654ddef9610a58955b0155a34cfe0c926004318
  - WORK_LOG.md fixture entry: ae4ec8470ef097a198d74f8659ce6519792757b8
- External source pins：Meta MHR 137525d1f27011afe65e475b9b3071518d43f954；Meta Momentum/PyMomentum d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6；Humanoit b802c2a8429c640fa871c23e3491e76a5778f9f4。只代表本輪已讀 snapshot，不宣稱為最新 upstream。

## 本輪 source findings

### Humanoit body skinning / translation / export

1. scripts/body/pack.py 將 MHR skin_weights 存入 weights、skin_indices 存入 jointIds；src/body/archive.js 驗證 weights.length === 73639 * 8。
2. src/body/rig.js::skin() 固定每個 vertex 讀 8 slots，weight <= 1e-5 即 break；它沒有 skin.offsets/ragged LBS branch。
3. src/body/archive.js 的單數 offset 是 joint translation offsets，不是 skin influence row offsets。
4. src/posing/translate.js::translatePose 是獨立 pose-edit kernel，可接受 optional skin.offsets CSR rows；沒有 offsets 時 fallback 到固定 8 slots。它將 manual offsets 轉到 parent rotating frame、累加 parent joint delta、更新 joints 與 optional skin-matrix translation，再依 weights 傳播 vertex delta。src/body/index.js 和 src/epic/stance.js 均使用這個 helper，因此它是 Body/Epic shared utility，不是 rig.js LBS。
5. src/math/mesh.js::applySkin4 使用 CSR offsets，只取每 vertex 前四項並重新正規化；src/studio/rig-export.js::skinSurface 把結果用於 GLTF/Three.js export。此 export adapter 不限制 CPU body evaluator。

### Momentum rotation / FK

- Momentum JointStateT::set 的 loop 依 Z、Y、X 反向索引逐項 right-multiply，實際 product 是 q_pre * q_z * q_y * q_x。
- joint_state.h 的 rz * ry * rx 說明與 loop 相符；joint_state.cpp 同段 inline comment 卻錯寫 R_pre * R_x * R_y * R_z。已精確定位為 cpp inline comment 的局部錯誤。
- SkeletonT constructor enforce parent index < child index，SkeletonStateT 因此前提做單一 forward pass；Numanoit 仍須自行驗證並產生 FK schedule。
- TransformT、ParameterTransformT、SkinWeights/applySSD 的 low-level semantics 已記錄於 MHR_SOURCE_TRACE_PLAN.md；不移植 Eigen、STL、C++ template、Dispenso 或 framework lifecycle。

## Native decomposition planning

NATIVE_REIMPLEMENTATION_PLAN.md 新增 §4.3 wrapper-to-data/kernel map：
- TransformT → quaternion/translation/scale arrays、transform compose/point kernels；general affine palette 以明確 3×4 data 表示。
- JointStateT → joint definition arrays、local/world TRS arrays；視覺 FK 第一 slice 不需 IK/Jacobian-only derivative axes。
- SkeletonT/SkeletonStateT → parent-index arrays、validated topological schedule 和 forward loop。
- ParameterTransformT → dense/CSR numeric arrays；names、ParameterSet、pose constraints、solver active set 留在 optional authoring/solver layer。
- SkinWeights/applySSD → validated CSR influences、獨立 palette 與 LBS functions；不移植 fixed-eight/truncation/Dispenso/per-call vector allocation。
- Torch modules → typed array views/loops；不移植 Tensor、nn.Module、autograd、device lifecycle。
- Humanoit createRig closure → explicit NmBodyWorkspace；拆分 state、corrective、palette、LBS kernels。
- translatePose → 獨立 shared pose-edit kernel；applySkin4 → export-only adapter。

這些都是 proposed decomposition，並非已實作 C symbols。

## Machine-readable N1 starter vectors

新增 docs/N1_CORE_FIXTURES.json，包含六項 input/expected-output records：

| Fixture | 覆蓋內容 |
|---|---|
| Q-ABI-01 | xyzw identity 與 X/Y/Z 90° quaternion |
| Q-ROT-02 | qy*qx、qx*qy Hamilton products 和 ez basis rotation |
| TRS-04 | parent/child uniform-scale transform composition |
| CSR-07 | CSR matrix-vector product plus offset |
| LBS-10 | two-influence affine weighted point skinning |
| NRM-12 | single triangle cross product 與 area-weighted vertex normals |

Q-ROT-02 已用獨立 scalar quaternion calculation 核算；其他 vectors 的預期值逐項手算。檔案標示 expected values 為 independently checked、implementation execution 為 NOT_RUN、tolerances 為 PROPOSED_NOT_CALIBRATED。這不是 C tests 或 implementation PASS。

仍待轉成 machine-readable records：Q-NORM-03、FK-05、FK-INVALID-06、CSR-ORDER-08、MORPH-09、LBS-EDGE-11、SPACE-13、PREC-14。

## 文件更新

1. docs/MHR_SOURCE_TRACE_PLAN.md：修正 evaluator influence comparison；區分 fixed-8 body LBS、optional-CSR pose-edit 與 4-slot export。
2. docs/SOURCE_LOWER_LAYER_AUDIT.md：修正 body CPU skinning source contract；補充 Body/Epic shared translatePose call sites。
3. docs/NATIVE_REIMPLEMENTATION_PLAN.md：新增 §4.3 wrapper decomposition map，連結 machine-readable N1 vector file，更新 N1.1 completion status。
4. docs/N1_CORE_FIXTURES.json：新增六項 machine-readable vectors。
5. docs/WORK_LOG.md：append source correction 與 fixture-vector entries。
6. docs/LAST_WORK_REPORT.md、docs/WORK_STATUS.md：同步交接與狀態。

## 驗證與限制

- 本輪所列 source facts 由 pinned commit 實際 source reads 支持；machine-readable JSON 已由 JSON parser 驗證可解析，並以獨立 scalar arithmetic／手算核對所列 expected values。
- 文件與 JSON 已經 GitHub contents API 寫入；本輪最後仍須做 read-back、latest HEAD 和 recursive tree check。
- 沒有 Numanoit C/HLSL/build/test source；沒有執行 fixture runner、C/UCRT64 build、Windows/D3D11 runtime、PE import audit、MHR parity 或 benchmark。
- N1.1 只有六項 machine-readable starter vectors；remaining fixtures、test harness 和 tolerance calibration 尚未完成。
- N0 Humanoit consumer inventory 仍 PARTIAL；本輪不宣稱所有 editor、garment/hair、Epic/DNA、services、project persistence 和 indirect callers 已查完。
- 沒有下載或加入 MHR/FMR1 model assets，也沒有新增 runtime dependency。

## 下一步

1. 把 FK-05/FK-INVALID-06、Q-NORM-03、CSR-ORDER-08、MORPH-09、LBS-EDGE-11、SPACE-13、PREC-14 轉為 machine-readable records。
2. 為每個 kernel 分別定義 Float32/Float64 tolerances、absolute/relative/RMS/max reporting 和 compiler FP policy；在獨立 scalar oracle 固定後才校準。
3. 繼續 N0 downstream consumer inventory：editor entry points、auto-align subfeatures、garment/hair bridges、Epic/DNA branches、project persistence 和 indirect callers。
4. 通過 N1 numeric fixture gate 後才凍結 joint/FK/profile contract，再進入 N2 C scalar/math kernels。