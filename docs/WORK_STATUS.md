# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪開始時 live main HEAD：516f5d7fa145bd6a0a2a676223bd6d82680480b8；本狀態檔本次同步前 main HEAD：41e4e0370c2445ce693904e331147249f50ed259。本檔更新後仍以 GitHub 實際 branch ref/read-back 為準。
目前狀態：**Option B 已核准；no-MHR-asset source algorithm reimplementation 已確立；MHR/Momentum/Humanoit source 已追至主要資料表示與 primitive loop；Humanoit shared translatePose 已拆成 scalar operations，並確認 controlFrame 與 FK parents 必須分開；N1.1 已有七項 machine-readable vectors（新增 POSE-TRANSLATE-15），expected values 已獨立核算但尚未對 Numanoit implementation 執行；其餘 fixtures、executable oracle/test harness 與 tolerance calibration 待完成；Humanoit consumer inventory 仍 PARTIAL；animation/GLTF object graph 已分類為後續 adapter；Numanoit C/HLSL/native implementation 尚未開始。**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- 本輪開始時 live main HEAD 為 516f5d7fa145bd6a0a2a676223bd6d82680480b8；本輪 source audit、fixture JSON、native plan、WORK_LOG 和 LAST_WORK_REPORT 的最終內容 commits 列於 LAST_WORK_REPORT.md。本狀態檔本次同步前 main HEAD 為 41e4e0370c2445ce693904e331147249f50ed259。
- Repository tree 目前只有 README、工程規則和規劃／研究文件；沒有 Numanoit C source/header、HLSL、build script、test source、runtime executable 或已驗證的 native model profile。
- 本輪只更新規劃與研究文件。沒有執行 MSYS2 UCRT64 build、Windows runtime、D3D11.1 device test、PE import audit、unit test 或 performance benchmark。
- Source inspection 不等於 implementation、build 或 test pass。

## 2. 已核准產品範圍與移植原則

- Option B：分階段建立 native character editor。
- Hair grooming：長期必要核心，排在第一個 body/editor milestone 之後。
- Clothing pattern/sewing：長期必要核心，排在第一個 body/editor milestone 之後。
- 第一 milestone 仍涵蓋 Win32 shell/diagnostics、D3D11.1 static renderer、C math/mesh/data、native body baseline、project persistence/interchange contract 和 basic Body/Face editor。
- MHR 工作方向是 source-code algorithm reimplementation，不取得 MHR model assets；Numanoit 用自有 procedural/synthetic profile 驗證通用 kernels，不宣稱 MHR real-model parity。
- 模型資料（mesh、topology、shape vectors、skin weights、inverse-bind transforms、trained corrective weights）不能由算法 source 唯一推導；FMR1/NPZ/FBX 及 private model package 不是 Numanoit target。
- CPU C kernels 是 correctness reference；D3D11.1 優先負責 rendering。Compute shader 只在 profiling 證明收益後加入。

## 3. Source baseline pins

- Meta MHR v1.2.2：137525d1f27011afe65e475b9b3071518d43f954。
- Meta Momentum/PyMomentum v0.1.114：d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6。
- Humanoit 1.4.0：b802c2a8429c640fa871c23e3491e76a5778f9f4。
- Three.js r181：f265b19cceb299184bcc26653ad53452c4349e70（本輪用於追查 Quaternion/Vector3 scalar primitives）。
- 以上只代表本輪已讀 source 的固定查核點，不宣稱為最新 upstream；下一輪 source investigation 應重新核對版本。

## 4. 已查證的 source paths（仍非完整 audit）

### MHR / Momentum 上游

- MHR pure-Torch reference adapter：mhr/_model.py、mhr/_torch_rig.py、mhr/utils.py、mhr/io.py、mhr/_rig_schema.py；_torch_rig.py docstring 明確指出 TorchCharacter 是 reference adapter，MHR runtime 尚未使用它。
- MHR PyMomentum-backed path：mhr/mhr.py 載入 PyMomentum geometry Character 並建立 pymomentum.torch.character.Character backend；與 pure-Torch adapter 分開。Parity test 受 MHR assets gate，本輪未執行。
- 已直接檢查 Momentum 的 TransformT、JointStateT、SkeletonT/SkeletonStateT、ParameterTransformT、SkinWeights、applySSD，以及 Eigen aliases。精確資料表示、函式路徑與 source URL 集中記錄於 MHR_SOURCE_TRACE_PLAN.md。
- Momentum primitive 的重要事實：TransformT 是 quaternion + translation + uniform scalar scale；joint channels 為 [tx,ty,tz,rx,ry,rz,sc]；parameter map 為 row-major sparse matrix operation；SkeletonState 是依 parent-before-child array 單 pass；Momentum skin binding 是固定 8 欄。
- Momentum dependency boundary：CMake 接受 Eigen 5.0.x；Pixi constraint 為 >=5.0.0,<5.1，鎖檔在 win-64 等平台 resolve 到 5.0.1。Eigen 5.0.1 source docs 已核對 Quaternion Hamilton product、q×v optimized cross formula、row-major sparse compressed arrays 和 sparse×vector two-accumulator reduction；詳見 MHR_SOURCE_TRACE_PLAN.md §4.1–4.3。
- **Rotation comment inconsistency**：Momentum joint_state.cpp loop 從 Z、Y、X 逐項右乘，實際 code multiplication sequence 為 qpre*qz*qy*qx；joint_state.h 的 rz*ry*rx 說明與 loop 相符，但 joint_state.cpp 同段 inline comment 錯寫 Rpre*Rx*Ry*Rz。MHR pure-Torch / Humanoit JS 可做代數對照；non-commuting rotation numeric fixtures 尚未建立，故仍 NUMERIC-TEST-PENDING。
- Skin influence 行為需按 kernel 分開：MHR pure-Torch 以 weight > 1e-5 篩選；Momentum applySSD 固定 8 slots 並遇 exact zero 停止；Humanoit body archive／rig.js 也是固定 8 slots、以 weight <= 1e-5 停止，沒有 CSR LBS branch。Humanoit translatePose 是獨立 pose-edit helper，支援 optional offsets，並由 Body 與 Epic stance 共用；applySkin4 的 CSR/前四項重新正規化屬 GLTF/export。Numanoit core 仍採 validated variable-length influences，不複製 legacy fixed-slot truncation。
- MHR pure-Torch FK 使用 pmi level schedule 並在計算區段轉 double；Momentum 使用已排序 joint array single pass；Humanoit JS 以 joint array 單迴圈。Root semantics、precision/accumulation order 和 normal behavior 仍需 fixtures。
- 本輪未檢查 Eigen 所有 SIMD/architecture specializations，也未執行 Eigen/Momentum numeric tests；source trace 不等於 bitwise 或 cross-backend parity。

### Humanoit downstream consumers

- Runtime body path：src/app/models.js → src/body/index.js → src/body/rig.js，搭配 parameters.js、shape.js、regions.js、creases.js、forefoot.js。
- FMR1 archive.js / scripts/body/pack.py 是 Humanoit legacy package loader/converter，只作歷史資料 layout evidence；不屬 Numanoit target。
- Pose/translation：src/body/pose-data.js、scripts/body/poses.py、src/posing/translate.js。
- Additional consumers：src/app/auto-align/features.js（joint/landmark mapping）、src/app/overlay.js（skeleton overlay）、src/app/control-regions.js（region controls）、src/studio/fabric.js / figure.js（surface/material data）、src/dynamics/body-momentum.js（Humanoit body-link force/moment/work calculation）。
- src/posing/translate.js 是獨立 additive pose-edit kernel，由 src/body/index.js 與 src/epic/stance.js 直接呼叫；Three.js r181 Quaternion/Vector3 可攤成 scalar norm、cross product 與 vector rotation。controlFrame(data,i)=segmentDrivers[i]??parents[i]，所以 native profile 必須將 FK parents[] 和 control_frame_indices[] 分開保存；optional skin.offsets 是此 helper 的 CSR interface，不代表 body/rig.js LBS 使用 CSR。它只更新 joints、optional palette translation columns 和已 skinned positions，不重做 FK/LBS。
- src/rig/body-tracks.js 的 setBodyPose/trackTable/resetAssembly 與 src/studio/rig-export.js 的 posedRig/skinSurface 屬 animation/GLTF adapters；其 Three Bone/Skeleton/AnimationClip object graph 不屬 CPU body solver。src/app/measurement-report.js 消費 landmarks/keypoints；src/dynamics/body-momentum.js 是 Humanoit 自己的 body-link mechanics，不是 Meta Momentum solver。
- scripts/body/poses.py 是離線 SciPy least-squares pose fitting，不是 runtime dependency。
- services/character-head、character-dna、character-body 和 Epic engine 是獨立 data/engine paths；不能依 virtualenv 名稱或 Momentum 字串將它們歸類成 MHR solver。

以上是已讀 source sampling 和已找到的 consumers，不代表所有 call sites/features 已逐一追完。完整分工與下游細節依 SOURCE_LOWER_LAYER_AUDIT.md；上游 primitive evidence 依 MHR_SOURCE_TRACE_PLAN.md；native design 依 NATIVE_REIMPLEMENTATION_PLAN.md。

## 5. 文件權威與工作路由

文件的唯一職責和任務路由只在 DOCUMENT_MAP.md 維護。本文件只記錄目前狀態，不再重複列出每份文件的完整職責說明。

## 6. 下一個工作項目

**P0 — N0/N1：finish consumer inventory and executable convention fixtures**

1. 依 NATIVE_REIMPLEMENTATION_PLAN.md §7 N1.1，七項 starter vectors Q-ABI/Q-ROT/TRS/CSR/LBS/NRM/POSE-TRANSLATE 已寫入 docs/N1_CORE_FIXTURES.json 並獨立核算；接著補齊 Q-NORM、FK、CSR-ORDER、MORPH、LBS-EDGE、SPACE、PREC vectors，再建立 executable scalar oracle/tests。
2. 為 root、multiple roots、parent index permutations、topological and level-wise FK schedules、invalid parent/cycle 建立小 skeleton fixtures。
3. 分別測試 MHR Torch、Momentum applySSD、Humanoit fixed-8 body LBS、Humanoit translatePose 的 CSR/fixed-8 兩條分支：active rows、zero gaps、threshold boundary、non-normalized weights、out-of-range joint index、ragged rows；pose translation 另測 FK parent 與 control frame 不同、nested delta、scale conversion 和 optional palette synchronization。Ragged LBS 是 Numanoit native core contract，不可誤稱 Humanoit body rig 已支援；machine-readable starter vectors 不是 executable tests。
4. 補上 precision/accumulation order、inverse-bind palette、normal transformation 和 coordinate/unit fixtures；source comments 與程式不一致之處不得以註解作為唯一依據。
5. 持續沿所有 downstream consumers 補全 entry points、indirect callers、UI feature mapping、engine branches、inputs/outputs 和 REIMPLEMENT / NATIVE UI REPLACEMENT / OPTIONAL / EXCLUDE classification。
6. 完成後才凍結 native joint/FK API 和 profile data contract，進入 N2 scalar/math kernels。Win32 shell、D3D11.1 static renderer 與 C mesh foundation 可按獨立依賴平行準備。

## 7. Acceptance evidence / limitations

- Option B：已核准並記錄。
- No-MHR-asset native direction：已固定；MHR assets、NPZ/FBX/FMR1 parser/packer 不是 implementation gate。
- MHR/Momentum upstream source inspection：PARTIAL；已直接讀 primitive headers/implementation，精確定位 joint_state.cpp inline comment error；已分開 Humanoit fixed-8 body LBS、translatePose optional CSR helper 和 4-weight export adapter。Three.js r181 quaternion normalization/vector rotation 已下沉到 scalar equations；control-frame mapping 與 FK parent 已明確分開。N1.1 七項 machine-readable vectors（含 POSE-TRANSLATE-15）已寫入並核算，但尚未對實作執行。
- Humanoit downstream consumer inventory：PARTIAL；已確認 Body 與 Epic 共用 translatePose helper，補查 controlFrame consumers、animation/GLTF adapter boundary；仍未閉合全 repository call graph、所有 feature/UI consumers、garment/hair bridges、Epic/DNA/IK/conform branches 和 project persistence dependencies。
- Numanoit C/HLSL/build/test implementation：NOT STARTED；NATIVE_REIMPLEMENTATION_PLAN.md §4.3–4.4 是 source wrapper／pose-edit kernel 的去封裝規劃，不是實作；N1_CORE_FIXTURES.json 是 machine-readable specification，不是 executable test source。
- MHR real-model vertex/visual parity：在 no-asset route 下 OUT OF SCOPE。
- 本輪沒有執行 UCRT64 build、C tests、Windows/D3D11 runtime、PE audit 或 benchmark；沒有下載 MHR bundles、加入 model assets 或新增 runtime dependency。
