# Last Work Report

## 本輪完成內容

- 依規定順序讀取 Numanoit 的四份啟動文件，並先搜尋既有 SOURCE_DECOMPOSITION_PLAN、TRANSLATE、SOURCE_LOWER_LAYER_AUDIT、HAIR_CLOTHING_AUDIT、APP_WORKSPACE_PERSISTENCE 和 MHR_SOURCE_TRACE_PLAN 分析；未建立重複 specialist 文件。
- 更新 `WORKING_RULES.txt` 的 SOURCE READING AND REUSE，要求跨 Humanoit／dependency 比較功能語意，並沿 callers 檢查資料契約、units、coordinate spaces、precision、state/lifetimes、failure behavior，再決定合併 kernel、分立 module/backend 或排除。Commit：`65df621c1e6ad0ee6882c0e83f903bbc9ccc93ad`。
- 深入閱讀 Humanoit 1.4.0 pinned Companion source：HTTP composition/server/pairing/native probes、browser Companion client、Companion Projects adapter、filesystem service、MCP WebSocket bridge、release build/install/update/unpack、Windows/macOS launcher/setup。
- 檢查 selected Companion test source declarations，涵蓋 HTTP security/routing、reconnect/no-replay、native probes、projects conflict、release integrity、platform packaging；僅讀取，未執行。
- 核對 community README 與四個空目錄標記。對 19 個 Companion files + 5 個 community entries 更新 `SOURCE_FILE_INVENTORY.csv` 的 semantic role / evidence / CONTENT_VERIFIED 狀態。Commit：`3935b6f09c84904cd64df6781ad7b2b1160864c9`。
- 同步 `TRANSLATE.md` §6、`SOURCE_DECOMPOSITION_PLAN.md` SD-0 counts、`WORK_STATUS.md`，並在 append-only `WORK_LOG.md` 留下 source evidence、去重判斷和限制。

## 關鍵判斷

- Companion HTTP bearer-token pairing 與 MCP WebSocket nonce/challenge/proof 是不同協定及 trust/lifecycle boundaries，不能合併成單一 auth/session protocol。
- Browser `companion-projects.js` 是 ProjectStore adapter；實際 filesystem/path/security/revision/atomic-write logic 位於 `services/projects.mjs`。Browser directory、Companion adapter 和 local service 介面相似但 semantics 不同。
- Companion build/install/update/ZIP 是外圍 distribution plane，NeDO/speech 是 optional subprocess backends；不屬 Numanoit first executable，也不推翻 no-compression、no-Node/Python core policy。
- Hair 的 60 Hz Hybrid lock solver 和 120 Hz dense guide/XPBD solver 即使都屬 hair dynamics，也有不同 state/integrator/contact contracts；不得因名稱或共同 frame primitives 就合併。

## 現況與限制

- SD-0：47/2,938 blob contents CONTENT_VERIFIED；2,891 仍 NOT_READ_IN_CENSUS；159/159 directories TREE_TYPE_VERIFIED。尚未完成。
- Companion/MCP、Hair、Clothing、Body/MHR/Momentum/Epic、Rig/Pose/Dynamics、Renderer/Storage 等整體 source workflows 仍未閉合；本輪只增加 Companion source-boundary sample，不表示整個 Humanoit 已追溯完成。
- Selected tests are source inspection only. No Humanoit or Numanoit tests/builds were run. No assets or private binaries were downloaded. No Numanoit production implementation was started.
- `SOURCE_DECOMPOSITION_PLAN.md` §8 global readiness gate remains CLOSED. 不得開始 production C11/HLSL/Win32/D3D/runtime/build/test implementation。

## 下一步

繼續 SD-0：按 tree inventory 逐檔讀取其餘 2,891 blobs，將 source/build/test/data/asset/license roles 連到實際 producers、consumers、callers 和 tests；然後依序閉合 SD-1 Application/Editor/Workspace 與 SD-8 storage/formats。遇到功能重疊時執行 WORKING_RULES.txt 新增的 semantic-overlap 檢查。只有全部通過 SOURCE_DECOMPOSITION_PLAN.md §8 才能開始正式移植。
