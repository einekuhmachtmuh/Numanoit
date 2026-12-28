# 本輪工作報告（2026-12-28：MHR 功能改採 no-asset 原生重建）

## 結論

已依序讀取工作規則、工作提示、文件地圖和工作狀態，確認並修正舊規劃方向。Numanoit 不以下載 MHR 或移植 FMR1 為方法；改為從 Humanoit 實際使用到的 source paths 追溯演算法，再以 C11 flat-data kernels、Win32 和 D3D11.1 重建。

新增權威文件：
- [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md)：功能 consumers、算法/模型資料界線、資料導向結構、kernel decomposition、CPU/GPU 分工、N0–N8 work stages 和 synthetic acceptance。
- [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md)：改為 source-only upstream investigation，不再有資產下載 gate。

## 已追溯的 source layers

1. **MHR pure-Torch**：mhr/_model.py、mhr/_torch_rig.py、mhr/utils.py、mhr/io.py、mhr/_rig_schema.py。
2. **MHR PyMomentum-backed**：mhr/mhr.py，以 PyMomentum geometry character 和 Torch character bindings 建立另一個 evaluator；和 pure-Torch path 分開。
3. **Momentum C++ primitives**：joint_state.cpp、skeleton_state.cpp、parameter_transform.cpp、linear_skinning.cpp、blend_shape.cpp。
4. **Humanoit JS downstream**：body/index.js、body/rig.js、parameters.js、shape.js、regions.js、creases.js、forefoot.js。
5. **Additional consumers**：pose-data / poses.py、posing/translate.js、app/auto-align/features.js、app/overlay.js、app/control-regions.js、studio/fabric.js、studio/figure.js、dynamics/body-momentum.js。

這些 modules 並非同一個 solver：UI consumers、離線 pose fitting、body geometry finishing、studio material fields 和 body physics 必須各自分類。character-head/DNA/body services 與 Epic path 亦不因名稱含 Momentum 就被併入 MHR core。

## 最低層 kernel 規劃

將 object/class wrappers 拆為：
- scalar/vector/quaternion/matrix primitives；
- dense/CSR parameter transform；
- base + weighted shape accumulation；
- joint-local TRS 和 validated hierarchy FK；
- rotation-derived 6D features；
- generic sparse layer + ReLU + output projection；
- inverse-bind skin palette；
- variable-length influence LBS；
- triangle normals、canonical/render topology expansion；
- body-specific regions、bind-space sculpt、fairing、forefoot/lip refinement；
- manual pose translation、grounding、height fitting。

以 flat arrays、spans、CSR/ragged influences、SoA joint state 和 preallocated workspace 為主；不移植 C++ class hierarchy、Eigen、Python/PyTorch/PyMomentum、JS/Three.js runtime 或 FMR1 format。

## 重要的不可假設項

MHR pure-Torch / Momentum C++ / Humanoit JS 的 Euler order、quaternion multiplication、root handling、FK schedule、coordinate convention、precision 和 normal transforms 必須透過 fixture 證明。Momentum skinning source 對 non-uniform scale normals 有 TODO caveat；Numanoit 應採正確且明確的 normal contract。

MHR model 的 mesh、topology、identity/face shape vectors、skin weights、inverse-bind transforms 和 trained corrective weights 是具體資料，無法從算法 source 自動恢復。因此 no-asset 路線可重建通用 kernels 和 Humanoit-derived behaviors，但不可能在缺乏那些 arrays 時宣稱 MHR real-model numerical/visual parity。第一個 baseline 使用自有 procedural/synthetic profile。

## 修改文件

- 新增：docs/NATIVE_REIMPLEMENTATION_PLAN.md。
- 重寫：docs/MHR_SOURCE_TRACE_PLAN.md。
- 更新：WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、README.md。
- 更新：docs/IMPLEMENT_PLAN.md、docs/IMPLEMENT_DETAIL.md、docs/SOURCE_LOWER_LAYER_AUDIT.md、docs/TRANSLATE.md。
- 更新：docs/WORK_STATUS.md、docs/WORK_LOG.md。

## 驗證界線

- GitHub main 最終 read-back 基準（更新工作紀錄前）：`7ecd1c0e8db5c8e734ee6996e54007766a14de8b`；recursive tree 未截斷，15 個 tracked blobs。回讀本輪 13 份文件均成功，inline-code delimiter 均成對、沒有單行未配對 backticks、repository-relative link 檢查沒有缺檔，亦沒有殘留字面 `\\n` 表格分隔符。
- 與本輪起始 HEAD `e7a7aae1a54beeeaeea193a0b4bdc72f0314eb0e` 比較：main ahead 18 commits、behind 0；本輪改動 13 個檔案，其中新增一份 native reimplementation plan。
- 上述僅是 GitHub 文件 read-back / tree / diff 驗證，不代表 source audit 完成，更不是 build/test/runtime/parity 結果。
- 未下載任何 MHR bundle/NPZ/FBX；這是本輪明確工作方向，不是技術阻礙。
- 沒有 Numanoit C/HLSL/build/test implementation；沒有 UCRT64 build、C unit tests、Windows/D3D11 runtime、PE import audit 或 performance benchmark。
- Source investigation / consumers inventory 仍是 PARTIAL；N0/N1（完整 consumer call-site inventory 和數值 convention fixtures）是下一個工作切片。
- MHR real-model parity 在目前 no-asset direction 下 OUT OF SCOPE；synthetic test 只證明 native kernels 的數學和資料契約。

## 下一步

依 NATIVE_REIMPLEMENTATION_PLAN.md 先完成 N0/N1：逐一追完實際 consumers 的 call paths，完成 Euler/quaternion/root/FK/units/precision/skin/normal 的可手算 fixtures；然後實作 C scalar/math kernels，再逐層接上 body evaluation pipeline。Win32 shell、D3D11.1 static renderer 和 generic C mesh foundation可平行進行。
