# Last Work Report

## 結論

本輪依指定順序重新閱讀 `WORKING_RULES.md`、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md`、`docs/WORK_STATUS.md)，再核對 live `main` branch、HEAD 和 recursive tree。沿既定計畫追查 Humanoit 下游 consumer，並把共享 pose translation helper 拆到 Three.js scalar primitives。

本輪深化的核心結果：

1. `translatePose` 不只是呼叫 Three.js `Quaternion`/`Vector3` 的包裝：它是一個獨立 additive pose-edit kernel，精確順序為 local offset scale conversion → control-frame quaternion rotation → control-frame delta inheritance → joint/palette translation update → CSR/fixed-slot influence-weighted vertex delta。
2. `controlFrame = segmentDrivers[i] ?? parents[i]`，不等同 FK `parents[])。Native profile 必須分開保存/precompute 兩張 index arrays；把它們混成一張會讓 procedural anatomical segment 的 manual translation 使用錯誤 rotation frame 和 inherited delta。
3. Three.js r181 的 quaternion normalization 和 vector rotation 已追到 scalar equations；這個 kernel 不需要任何 Quaternion/Vector3 object。
4. Animation/GLTF rig export 中的 Three.js `Group/Bone/Skeleton/AnimationClip` object graph 已分類為 adapter/後續 feature，不是 CPU body solver 核心。
5. 新增 machine-readable `POSE-TRANSLATE-15`；N1 starter vectors 由六項增至七項。此 fixture 仍是 specification，並沒有對 Numanoit C implementation 執行。

沒有新增 Numanoit C/HLSL/build/test source。N0 inventory 仍 PARTIAL，N1 executable gate 尚未通過；本輪只完成 source inspection、規劃和 fixture specification。

## 查核基準

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- Branch: `main`。
- 本輪開始時 live HEAD：`516f5d7fa145bd6a0a2a676223bd6d82680480b8`（2026-12-28 22:10:26 UTC）。此前 WORK_STATUS 記載的 `d354874...` 已落後於 live branch。
- 最新 live HEAD（本報告更新前）：`7aa1e4506eabab25ee3f603111565464c559f03a`；包含本輪 source audit、fixture、native plan、work log 和文件數學分隔符修正。本報告與 WORK_STATUS 更新後的最終 HEAD 以最後一次 GitHub ref read-back 為準。
- Humanoit 1.4.0: `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- Three.js r181: `mrdoob/three.js@f265b19cceb299184bcc26653ad53452c4349e70`。
- Meta MHR 1.2.2: `facebookresearch/MHR@137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum 0.1.114: `facebookresearch/momentum@d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- 這些是本輪讀取 source 的 pinned snapshots，不宣稱為 upstream 最新版。

## Source findings

### 1. 主 body evaluator 已大量使用 plain arrays

Humanoit Momentum body path 的 `src/body/rig.js` 使用 Float64/Float32 typed arrays、scalar quaternion multiplication、sparse row accumulation、parent-before-child loops、3×4 palette construction、fixed-eight-influence loops。其 `createRig()` closure 隱藏的主要是 reusable workspace/cache（local channels、palette、features、hidden activations、corrected mesh、rest/posed state 和 identity cache）；不應把它重建成 C object-per-joint/object-per-vertex graph。Native 方向是將這些既有 arrays/scratch ownership 顯式化為 caller-owned `NmBodyWorkspace`。

`src/body/index.js` 的 `createBody/evaluate` 負責輸入檢查、shape/sculpt/forefoot/lip、rest/posed evaluation、balance、translation 和 finish；不應將所有選項與 geometry finish 塞回單一巨大 C function。

### 2. translatePose scalar decomposition

Pinned source:
- https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/translate.js
- https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/character/body-tree.js
- https://github.com/mrdoob/three.js/blob/r181/src/math/Quaternion.js
- https://github.com/mrdoob/three.js/blob/r181/src/math/Vector3.js

Source behavior:

- Manual move offset 以 metres 表示，先除以 evaluator `scale`。
- 使用 `controlFrame(data,i)` 選擇 parent/control frame；有 frame 時取其 world quaternion normalize，將 offset 旋轉到 world axes。
- 對非 root joint，當次 delta 還要加上 control-frame 已累積的 delta。
- 更新 joint positions；若有 optional `skinMatrices`，更新每個 row-major 3×4 palette translation column（element 3、7、11）。
- 最後依 skin row 的 joint indices/weights，將 joint deltas 加到已 skinned vertex positions；它不重做 FK 或 LBS。

Three.js r181 lowest operations:

- Quaternion components are `xyzw`。
- `Quaternion.normalize()` 以四分量 Euclidean norm 正規化；zero quaternion 變 identity。
- `Vector3.applyQuaternion()` 假設 unit quaternion，計算 \(t=2(q_{xyz}\times v)\)、\(v'=v+q_wt+q_{xyz}\times t\)。

重要 source boundary：

- `body-tree.js::controlFrame` 回傳 `segmentDrivers[i] ?? parents[i]`；FK parent 與 authored control frame 可不同。
- `translatePose` 有 `skin.offsets` 時使用 CSR；無 offsets 才 fallback fixed-eight，且該 fallback 遇 `weight <= 1e-5` 即停止。CSR branch 沒有同一 early-break。
- 這與 `body/rig.js::skin()` 的 fixed-eight LBS、以及 `math/mesh.js::applySkin4` 的 export CSR-to-four-slot conversion，三者不可混為同一 skin kernel。
- Direct runtime call sites 至少包括 `body/index.js` 和 `epic/stance.js`；`tests/rig/body-tracks.test.mjs` 是 test consumer。Epic stance 保留獨立 backend 身分。
- Three.js zero quaternion fallback 不是 `body/rig.js::mulQ` 的行為；Numanoit Q-NORM-03 尚待決定 zero/non-finite policy。

### 3. Animation / rig export object graph

- `src/rig/body-tracks.js::setBodyPose` 將 world joint arrays 轉成 Three Bone local TRS。
- `trackTable/resetAssembly` 管理 Bone properties、Three animation tracks 和 bind-pose reset。
- `src/studio/rig-export.js::posedRig` 由 flat pose arrays 建立 Group/Bone/Skeleton/Matrix4 tree。
- `skinSurface/applySkin4` 只負責 GLTF/Three skin attributes 的四-slot export。
- 這些屬 animation/export adapter；Numanoit 若進入 Rig/Animation phase，應用 flat node-parent arrays、local TRS arrays、track descriptors、timestamps/value arrays 與 format-specific writer，不能把 Three.js scene/animation class graph 搬進 solver。

## Fixture update

新增 `docs/N1_CORE_FIXTURES.json` vector:

| Fixture | 檢查 |
|---|---|
| POSE-TRANSLATE-15 | 3-joint case；FK parents=[-1,0,0]，control frames=[-1,0,1]；joint 1 的 world rotation 是 +90° Z；scale=2；兩個 manual moves 經縮放和旋轉後沿 control frame 累積；CSR skin influence 將 delta 傳到 vertex；optional palette translation 同步 |

Expected values:

- joint 1 delta = (0.5, 0, 0)
- joint 2 delta = (0.25, 0, 0)
- vertex delta = (0.35, 0, 0)
- updated vertex = (1.35, 2, 3)
- palette translation columns for joints 1/2 分別增加 (0.5,0,0)/(0.25,0,0)。

Expected values 以 Three.js scalar quaternion-vector formula 和獨立加權和核對。這只確認 fixture oracle specification；不是 C test pass。

## 文件與 commits

- `docs/SOURCE_LOWER_LAYER_AUDIT.md` — 最終內容 commit `a4efc63ba058d0d0d84f806f25d7ab4663a415ff`（初始 source-audit commit `bbed3b9a80bc409ccc41a1f26bc1343c80134099`）：新增 §14.3 scalar pose translation/control-frame trace、§14.4 animation/export adapter classification；既有 PARTIAL section 移至 §14.5，read-back 後修正公式分隔符。
- `docs/N1_CORE_FIXTURES.json` — `78dddfa7524d6c3036509d5ca82a764dcc2704c8`：新增 POSE-TRANSLATE-15；machine-readable starter set 共七項。
- `docs/NATIVE_REIMPLEMENTATION_PLAN.md` — 最終內容 commit `8a016627497a51d8922d2e90bd4bd7d84e98d634`（初始功能 commit `477389fccca59d243c3692f9a3ee824b9ed95263`）：新增 §4.4 pose-edit kernel contract 與 N1.1 fixture row，並修正 inline-math delimiters。
- `docs/WORK_LOG.md` — 最新 append commit `7aa1e4506eabab25ee3f603111565464c559f03a`：記錄 scalar trace、fixture、read-back 及公式分隔符修正。
- `WORK_STATUS.md` 將在本報告更新後同步；最終 branch ref/tree 另做 read-back 核對。

## Repository state and limitations

本輪 live tree 只有 README、規則與 docs/規劃研究檔；沒有 Numanoit C source/header、HLSL、build script、test source、runtime executable 或 native model profile。因此：

- Source inspection / scalar formula cross-check 不等於 Numanoit implementation。
- `N1_CORE_FIXTURES.json` 是 machine-readable specification，不是 executable test harness。
- N0 downstream consumer inventory 仍 PARTIAL；尚未閉合所有 editor entry points、Epic/DNA/IK/conform、auto-align、garment/hair、animation/export 和 project persistence indirect callers。
- N1 其餘 machine-readable fixtures、executable scalar oracle、test runner 與 precision tolerance calibration 未完成。
- 沒有執行 UCRT64 build、C unit tests、Windows/D3D11.1 runtime、PE import audit、benchmark 或 MHR real-model parity。
- 沒有下載 MHR NPZ/FBX/FMR1/private model assets，沒有新增 runtime dependency。

## 下一步

1. Read-back 本輪所有文件和 fixture JSON，確認最新 main HEAD/tree、文件 links 和 fixture parse。
2. 補齊 Q-NORM-03、FK-05、FK-INVALID-06、CSR-ORDER-08、MORPH-09、LBS-EDGE-11、SPACE-13、PREC-14 的 machine-readable vectors。
3. N0 持續逐條追查 Epic/DNA/IK/conform、auto-align、animation/export、garment/hair、project persistence 的 entry/caller/data ownership/feature mapping；不得因搜索結果而宣稱 call graph 完整。
4. 建立獨立 scalar executable oracle/test harness；N1 通過前不凍結 C ABI/profile contract，也不宣稱進入 native implementation。
5. 待 N1 gate 完成後才進 N2 C scalar/math kernels；compute shader 和 D3D GPU skinning 仍由 profiling 決定，非先行需求。
