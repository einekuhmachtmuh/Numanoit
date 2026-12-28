# 本輪工作報告（2026-12-28：深入 consumer inventory 與低階 primitive source audit）

## 結論

已依指定順序重讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，並按文件路由檢查 native plan、MHR source trace、Humanoit lower-layer audit、implementation plan/detail、work log 和既有報告。

本輪延續 no-asset source algorithm reimplementation。主要工作不是開始寫 native solver，而是把 source wrapper 逐層拆到可獨立定義的 array operations，並把下游 consumers 分類。source inspection 仍為 PARTIAL；Numanoit 的 C/HLSL/build/test implementation 仍未開始。

## 重要 source 修正

1. **MHR pure-Torch 身分**：MHR _torch_rig.py 的 module docstring 將 TorchCharacter 定義為 pure-PyTorch adapter，並註明 MHR runtime 尚未使用它。mhr/mhr.py production-facing MHR subclass 從 PyMomentum geometry Character 建立 pymomentum.torch.character.Character backend。parity test 對照兩條路徑且受 MHR_TEST_ASSETS gate；本輪沒有執行該測試。
2. **Euler product**：MHR pure-Torch Euler expansion、Momentum joint_state.cpp 的 Z/Y/X quaternion right-multiplication，以及 Humanoit rig.js 的 Euler/mulQ 公式，source algebra 初步一致為 qpre * qz * qy * qx。原先把 Momentum reverse-axis comment 當成可能不同順序的風險，已修正為公式初步對齊、numeric fixtures 尚待建立／執行。
3. **Transform primitive**：Momentum TransformT 的基本 state 是 quaternion + translation + uniform scale；composition 為 t1 + R(q1)(s1*t2)、q1*q2、s1*s2。JointStateT local build 使用 translationOffset、pre-rotation、qz*qy*qx 和 exp2(log2Scale)。
4. **Parameter mapping**：Momentum ParameterTransformT::apply(ModelParameters) 是 sparse matrix-vector multiply 加 offsets；header 中 offsets 已標 deprecated。CharacterParameters 另有可選 offsets；MHR pure-Torch parameter map 與 per-joint translation offsets 必須分層處理。
5. **FK ordering**：Momentum SkeletonStateT 以 joint order 做 single pass 並要求 parent precedes child；MHR pure-Torch 使用 precomputed FK level schedule；Humanoit body rig loop 依 joint array 遞進。root、非拓樸順序與精度差異仍需要數值 fixtures。
6. **Skin influence boundary**：Momentum SkinWeights 固定 8 欄；setter 不 enforce normalization，超過 8 欄會靜默丟棄，LBS 按第一個 zero slot 結束。Humanoit body/rig.js 支援 ragged offsets 或 fixed 8 slots，fixed slots 以 weight <= 1e-5 終止。Humanoit applySkin4 取前 4 個 influence 並重正規化，僅供 rig/GLTF export，不能當成 CPU body solver 的限制。
7. **Normals**：Momentum normal mesh path 的線性 3×3 transform 對 non-uniform scale 不是 inverse-transpose；Humanoit body finish 則在 canonical topology 上重新累加 triangle cross products 再 normalize。Numanoit 需要自訂且測試明確的 normal contract。
8. **Manual pose translation / physics**：translatePose 是 parent-frame delta propagation，會同步更新 joints、skin matrices 和按 weights 傳播的 vertex positions；bodyMomentum.js 是 Humanoit 自有的 body-link mechanics，不是 Meta Momentum skeletal solver。

## N0 consumer 分類進展

| 分類 | 已確認範圍 | native direction |
|---|---|---|
| REIMPLEMENT | body evaluation、parameter/shape mapping、FK/correctives/LBS、regions/fairing/forefoot、manual pose translation | C data kernels + profile data + workspaces |
| NATIVE UI / projection replacement | auto-align landmarks/controls、skeleton overlay、control-region picker、measurement report | stable semantic IDs + typed records + projection/UI code |
| NATIVE RENDERER / data bridge | fabric vertex fields、figure/stage geometry/render flow | CPU fields + HLSL + D3D11 renderer；不搬 Three.js object tree |
| SEPARATE PHYSICS FEATURE | bodyMomentum / support audit | 獨立 whole-body mechanics scope，不與 Meta Momentum 混淆 |
| EXPORT-ONLY | 4-influence GLTF skin attribute conversion | explicit export adapter，不限制 core skin bindings |

此 inventory 仍是 PARTIAL；尚未逐一關閉 repository 所有 entry points、auto-align subfeatures、studio material passes、garment/hair bridges、Epic branches、persistence effects 和所有 function-level dependencies。

## Numanoit 文件變更

- 更新 docs/NATIVE_REIMPLEMENTATION_PLAN.md：新增具體 consumer/primitive boundary 表；修正 pure-Torch 身分與 Euler product 說明；詳列 TransformT、ParameterTransform、skin influence 和 manual translation。
- 更新 docs/MHR_SOURCE_TRACE_PLAN.md：重寫兩條 MHR evaluator path 的定位；補上 Momentum transform、parameter map、LBS influence 和 normal caveats；更新 Euler/fixture 狀態。
- 更新 docs/SOURCE_LOWER_LAYER_AUDIT.md：新增第 14 節，列出 downstream feature boundary、primitive source facts 和未完成範圍。
- 更新 docs/WORK_STATUS.md：同步 source findings、N0 分類和下一個 N0/N1 工作項目。
- 追加 docs/WORK_LOG.md：記錄 source refs、讀取範圍、發現、文件修改與驗證界線。
- 重寫 docs/LAST_WORK_REPORT.md：提供本輪交接摘要。

## 驗證結果與界線

- 本輪深入查核開始時 Numanoit main HEAD：b4cdbf6f1244c3e72e35d9350588c19aac005f46。文件更新已透過 GitHub contents API 寫入 main；本報告寫入前的 main HEAD 為 7faefef99aacdb798ba19a73dfc72e98e14eaf64。
- 已重新從 pinned external source 讀取上述函式與 consumers；這是 source reading，不是執行期 parity evidence。
- 沒有下載 MHR assets、沒有新增 model data 或 runtime dependency。
- 沒有建立 Numanoit C/HLSL/build/test source；沒有執行 MHR parity test、C unit test、MSYS2 UCRT64 build、Windows/D3D11 runtime、PE import audit 或 benchmark。
- 不宣稱 Numanoit solver 已實作、不宣稱 MHR/Humanoit real-model parity、不把 source algebra 初步對應說成 test pass。

## 下一步

繼續 P0 — N0/N1：

1. 對 runtime/editor entry points、auto-align branches、studio material passes、garment/hair bridges、Epic branches、persistence effects 完成 caller/callee/data-flow audit，為每項標示 REIMPLEMENT / NATIVE UI REPLACEMENT / OPTIONAL / EXCLUDE。
2. 建立可手算且能實際執行的 fixtures：1/2/4/7-joint hierarchies、root initialization、parent-order permutations、單軸/雙軸/三軸非交換 rotations、pre-rotation、uniform scale、coordinate/unit conversion、inverse-bind palette、ragged/zero/invalid skin influences、normal transforms、Float32/Float64 tolerance。
3. 再將已核對的 primitive contract 映射到 C11 API、flat arrays/CSR/SoA 和 preallocated workspace；先建立 CPU reference，不提早引入 D3D compute shader。

此階段仍不得以 MHR asset download、FMR1 parser/packer 或 private model package 作為 gate。