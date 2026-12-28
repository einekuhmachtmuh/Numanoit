# Last Work Report

## 結論

本輪依序讀取 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，確認 main branch、HEAD 和 repository tree；再依規則讀取上游 source trace、Humanoit downstream audit、native reimplementation plan、工作 log 與前次交接。

本輪主要工作是繼續把 OOP/framework abstraction 下沉到資料與 primitive operation，並修正既有 source audit 中一項重要的 influence-layout 混淆。確認結果：

- Humanoit Momentum body CPU LBS 是固定 8-slot，不是 CSR/ragged。
- Humanoit translatePose 是獨立的 pose-edit kernel，支援 optional CSR offsets；由 Body 與 Epic stance 共用，不能把它的輸入格式歸到 rig.js LBS。
- Humanoit applySkin4 是 4-slot GLTF/rig export adapter，不限制 CPU solver。
- Momentum JointState loop 實際 product 是 q_pre * q_z * q_y * q_x；header 說明相符，但 joint_state.cpp inline comment 把後三者反寫成 Rx * Ry * Rz。這是局部 comment error，numeric fixture 仍未執行。
- Native plan 新增 wrapper-to-data/kernel map，指定哪些 OOP/Framework 層可直接拿掉、哪些資料／數學行為必須保留。

本輪只更新規劃與研究文件，未新增 C/HLSL/build/test source，未執行任何 numeric tests 或 native build。

## 查核基準

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- Branch: main
- 本輪開始時 main HEAD：c180c504ee817b201ecaa042c71c2f32d104e4db
- 本輪文件更新提交：
  - MHR_SOURCE_TRACE_PLAN.md: 1ef16ffff9595ec87491902fa6939859826c2c74
  - SOURCE_LOWER_LAYER_AUDIT.md: e965dcb7bb8660685f9fcc29829e262fa29f5a2e
  - NATIVE_REIMPLEMENTATION_PLAN.md: a33e9d36cedd52ac2557997833af90368a437380
  - WORK_LOG.md: ebcf04126c5f29d5044f5c7d6beac4498e82c762
- 固定 external source refs：Meta MHR 137525d1f27011afe65e475b9b3071518d43f954；Meta Momentum/PyMomentum d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6；Humanoit b802c2a8429c640fa871c23e3491e76a5778f9f4。這些只是已讀 snapshot，不宣稱是最新 upstream。
- repository 目前只有 README、規則和規劃／研究文件；沒有 Numanoit C source/header、HLSL、build script、test source、executable 或可驗證 native model profile。

## 本輪 source findings

### Humanoit body skinning / translation / export

1. scripts/body/pack.py 將 MHR skin_weights 寫入 weights、skin_indices 寫入 jointIds；src/body/archive.js 驗證 weights.length === 73639 * 8。
2. src/body/rig.js::skin() 固定每個 vertex 讀 8 slots，weight <= 1e-5 即 break。它沒有 skin.offsets/ragged LBS branch。
3. src/body/archive.js 中單數 offset 是 joint translation offsets，不是 skin influence offsets。
4. src/posing/translate.js::translatePose 接受 optional skin.offsets CSR spans；若沒有 offsets 則 fallback 固定 8 slots。它將 manual offsets 轉到 parent rotating frame、累加 parent joint deltas、更新 joints 與 optional skin-matrix translation，再依 weights 傳播到 positions。src/body/index.js 與 src/epic/stance.js 均使用此 helper；它是 shared pose-edit kernel，與 rig.js LBS 分離。
5. src/math/mesh.js::applySkin4 讀 CSR offsets，只取每 vertex 前四 influences 並重新正規化；src/studio/rig-export.js::skinSurface 將其用於 GLTF/Three.js export。不可把 4-slot export 格式當成 CPU solver contract。

### Momentum rotation / FK / math primitives

- JointStateT::set 以 local translation、pre-rotation、Euler channels 和 exp2 scale 建立 local transform，再和 parent transform compose。
- loop 從 Z、Y、X 依序 right-multiply，實際 quaternion product 為 q_pre * q_z * q_y * q_x。
- joint_state.h 對 rotation order 的說明是 rz * ry * rx，與 loop 一致；joint_state.cpp 同一 loop 的 inline comment 卻寫 R_pre * R_x * R_y * R_z。來源矛盾是該行註解，而不是 header 與 executable loop 互相衝突。
- SkeletonT constructor enforce parent index < child index；SkeletonStateT::set 因此前提做單一 forward pass。Numanoit 應自行驗證並建立 schedule，不依賴未驗證的隱含排序。
- TransformT、ParameterTransformT、SkinWeights、applySSD 的詳細 source semantics 保留在 MHR_SOURCE_TRACE_PLAN.md；不把 Eigen、STL、Dispenso、C++ templates 或 framework lifecycle 移入 Numanoit。

## Native decomposition planning

NATIVE_REIMPLEMENTATION_PLAN.md 新增 §4.3，將主要 wrapper 對應到 plain data 與 primitive functions：

- TransformT → quaternion/translation/scale arrays、transform compose/point kernels；一般 affine palette 保持 3×4 data。
- JointStateT → joint definition arrays、local/world TRS arrays；第一個 visual FK slice 不需要 IK/Jacobian-only derivative axes。
- SkeletonT/SkeletonStateT → parent-index array、validated topological FK schedule 和 forward loop，不建立 joint object tree。
- ParameterTransformT → dense/CSR numeric arrays；names、ParameterSet、pose constraints、solver active sets 是 optional editor/solver metadata，不塞進核心算術。
- SkinWeights/applySSD → validated CSR influences、獨立 skin palette 和 LBS functions；不移植 fixed-8/truncation/Dispenso/vector allocation。
- MHR Torch modules → typed array views/loops；不移植 Tensor、nn.Module、autograd、index-add framework。
- Humanoit createRig closure → explicit NmBodyWorkspace 擁有 scratch/cache；拆成 state、corrective、palette、LBS kernels。
- translatePose → 獨立 shared pose-edit kernel；applySkin4 → export-only adapter。

此 mapping 不代表上述 native symbols 已實作；它只是將 source responsibility 明確分配。

## 文件更新

1. docs/MHR_SOURCE_TRACE_PLAN.md：更正三 evaluator influence table；區分 fixed-8 body LBS、optional-CSR pose-edit 和 4-slot export；增加 pinned source paths。
2. docs/SOURCE_LOWER_LAYER_AUDIT.md：修正 body CPU skinning source contract；補上 Body/Epic shared translatePose callers 與獨立 kernel description。
3. docs/NATIVE_REIMPLEMENTATION_PLAN.md：新增 wrapper/data/kernel decomposition matrix；精確記錄 Momentum loop/comment 的局部差異；fixture manifest 狀態保持未執行。
4. docs/WORK_LOG.md：append 本輪 source findings、文件提交、驗證界線與下一步。
5. docs/WORK_STATUS.md：本輪最後同步目前狀態和下一個工作項目。

## 驗證與限制

- 所列 source facts 以 pinned repository commit 的實際檔案內容為據；更新透過 GitHub contents API 執行。
- 仍須對本輪修改文件進行完整 read-back 和 recursive tree check；完成前不宣稱文件 read-back audit 結束。
- 未建立 machine-readable fixture vectors、C test runner 或 C/HLSL source；未執行 numeric fixtures、C/UCRT64 build、Windows/D3D11 runtime、PE import audit、MHR parity 或 performance benchmark。
- N1.1 目前只有 hand-calculable manifest；independent expected-value implementation 和 executable evidence 尚未建立。
- N0 Humanoit downstream inventory 仍 PARTIAL；本輪確認數個 direct paths，不代表所有 editor、garment/hair、Epic/DNA、services、persistence 和 indirect callers 已閉合。
- 未下載或加入 MHR model assets、FMR1 assets 或其他 legacy model data；沒有新增 runtime dependency。

## 下一步

1. 將 Q-ABI/Q-ROT/TRS/CSR/LBS/NRM 與 root/FK toy cases 轉為 machine-readable test vectors，expected values 必須獨立推導。
2. 補完 source-difference matrix，尤其 quaternion normalization、influence termination、FK schedule、root、precision/accumulation 和 normal policies。
3. 持續完成 N0 downstream consumer inventory，追完 editor entry points、auto-align、garment/hair bridges、Epic/DNA、project persistence 和 indirect callers。
4. N1 fixtures 有 executable evidence 後才凍結 joint/FK/profile contract，再進入 N2 C scalar/math kernels。