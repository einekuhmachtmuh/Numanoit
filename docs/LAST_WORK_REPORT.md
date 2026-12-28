# 本輪工作報告（2026-12-28：文件路由改善與 MHR 上游追溯準備）

## 結論

已新增專用文件地圖，並修改核心工作規則與工作提示，使新工作者先固定讀取工作規則、工作提示、文件地圖和 current status，再按任務類型選讀必要文件，而不是每次無差別讀完整個 docs。已另建 MHR upstream source trace preparation plan，將 Meta MHR、PyMomentum、MHR 的兩種 reference path、Humanoit FMR/JS port、Numanoit C target 分開追溯。

Phase 0 現在要求先通過 MHR-TRACE-READY 才能凍結 Momentum C solver/data contract；Win32 shell、D3D11.1 static renderer 和 synthetic foundation 可平行先行。

## 本輪確認的 MHR 關係

1. Meta MHR v1.2.2 release metadata 提供 common bundle（對應 rig.npz）與 LOD0 bundle（對應 lod0.npz），Meta release-check source 會驗證 converted bundles 與原始 assets 的轉換關係。
2. MHR v1.2.2 lockfile 固定 PyMomentum 0.1.114 的 platform-specific package builds；MHR conversion code 將 source Momentum version 記入 rig data。
3. MHR 有 pure-Torch path（mhr._model.MHR + mhr._torch_rig.TorchCharacter）及 PyMomentum-backed path（mhr.mhr.MHR + pymomentum.torch.character.Character）。Meta 的 parity test 比較兩條實作，不能把它們混成一個 implementation。
4. PyMomentum 的 C++ library、Python geometry bindings、Torch FK/skinning 和可選 Triton backends 是不同層。
5. Humanoit 的 scripts/body/pack.py 將 MHR NPZ repack 為 Humanoit FMR1；src/body/rig.js 評估 repacked data；src/body/index.js 又加入 Humanoit-specific shape/edit/fairing/normalization/render preparation。FMR1 不是 Meta MHR 原始 canonical schema。
6. MHR repository code Apache-2.0、Momentum/PyMomentum repository code MIT；release bundle 內 embedded model/data LICENSE 未讀取，不能據此推論 assets 可再散布。

## 新增與更新文件

- 新增 docs/DOCUMENT_MAP.md：全部文件的主要職責、閱讀時機、權威邊界和任務路由。
- 新增 docs/MHR_SOURCE_TRACE_PLAN.md：source/data chain、pinned refs、欄位 lineage、algorithm trace、asset/license gate、M0–M8 phases、MHR-TRACE-READY criteria。
- 更新 WORKING_RULES.md、docs/WORK_PROMPT.txt：固定啟動程序改為 task-based document routing。
- 更新 README.md：新增 document map 和 MHR trace plan 入口。
- 更新 docs/IMPLEMENT_PLAN.md：Phase 0 加入 MHR upstream trace；Phase 4 parity gate 改為依 MHR-TRACE-READY。
- 更新 docs/IMPLEMENT_DETAIL.md：區分 Meta MHR NPZ 與 Humanoit FMR1，將未完成 trace 前的 MHR contract 標為 provisional。
- 更新 docs/SOURCE_LOWER_LAYER_AUDIT.md：把原文件界定為 Humanoit downstream audit，修正「找不到上游來源」與「沒有 local binary verification」的差別。
- 更新 docs/TRANSLATE.md：加入獨立上游 trace plan 入口。
- 更新 docs/WORK_STATUS.md、docs/WORK_LOG.md：記錄目前狀態和本輪歷史。

## 驗證界線

- 文件新增/更新均收到 GitHub repository write 成功回應。已從 main 重新 fetch 全部 14 份文件；recursive tree 未截斷（15 個 entries，含 docs directory），預期路徑齊全，inline-code delimiter scan 未發現未配對 backticks。
- MHR common ZIP 的 release metadata：241,332 bytes，SHA-256 e8fa874ccdaa12a87ee830d5aac84581c68bde6dceb919836d75c39671c05724。
- MHR LOD0 ZIP 的 release metadata：105,456,872 bytes，SHA-256 9fb40c41bb2a629c670c2133bde36341546ee37a08ed0128ea2cbe3eb8fb9183。
- 上述是 GitHub Release metadata；本輪未下載 archive bytes、未本地重算 hash、未檢查 ZIP members 或 embedded LICENSE。
- 未執行 MHR official parity test、Humanoit JS evaluation、Numanoit C comparison 或任何 build/test/runtime/performance test。
- Numanoit 仍無 C/HLSL source、build.sh、test source 或 runtime executable。
- MHR 上游 source trace 尚未完成；不得宣稱 MHR-TRACE-READY、numerical parity 或 model-data redistribution clearance。

## 下一個工作切片

先完成 M1/M2：在 repository checkout 外的 private scratch 下載 common + LOD0 bundle，驗證 SHA-256、檢查 ZIP members/embedded LICENSE，然後建立 rig.npz/lod0.npz → FMR1 arrays → Humanoit JS consumer 的第一版欄位 lineage table。若工具不能取得或驗證，明確保留 blocker 並提供官方 release URLs。

不依賴 MHR assets 的 Win32 shell、D3D11.1 static renderer 和 synthetic C foundation 可平行實作；合成測試結果不得稱作 MHR parity。
