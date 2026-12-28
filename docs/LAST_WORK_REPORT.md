# 本輪工作報告（2026-12-28：Humanoit 深化 source audit 與功能範圍取捨）

## 本輪新增研究（續）

本輪依 Numanoit 的 WORKING_RULES.md 與 WORK_PROMPT.txt 繼續查核 Humanoit 1.4.0 的實際功能與依賴 consumers，並新增 [FEATURE_SCOPE_OPTIONS.md](FEATURE_SCOPE_OPTIONS.md)。

**主要產品邊界：** Humanoit README 明確定位的三個創作工作流是 Body/Face、Hair、Clothing；完全刪除 Hair grooming 或 Clothing pattern/sewing 會改變產品定位。相對地，browser hosting、Companion/MCP、AI Wizard/cloud providers、voice、SAFE-Hair、MediaPipe inference、Footsie/BodyParts3D anatomy studies 等可作為周邊系統獨立排除或延後。

**建議但未批准的工程策略：Option B。** 先完成 Win32/D3D11.1 shell、body/face 基礎編輯、project persistence、GLB/OBJ subset 與 static asset display；保留 Hair/Clothing 的資料模型擴充邊界，後續再分階段實作 hair grooming、pattern/sewing、native C cloth solver 及 rig/animation。AI/cloud/voice/Companion/MCP/研究型 inspectors 不阻擋第一個 native milestone。

本輪也確認：
- `three-mesh-bvh` 有 picking/contact/nearest-surface/overlap consumers；若保留這些功能，需要 C BVH 或等價 spatial acceleration。
- `meshoptimizer` 用於 game mesh simplification、scan reduction 與 garment preview patch simplification，可按相應功能 deferred。
- `fflate` 是 .humanoit ZIP read/write 的依賴；移除 browser/IndexedDB 不會消除舊 project archive compatibility 的工作。
- `pako` 的已確認用途位於 Companion archive path；不保留 Companion 時可不移植。
- `zod` 除 MCP/protocol 外也驗證 accessory packages；不能只因刪掉 MCP 就認定所有 validation 可刪。
- `React` 僅在 Wizard 與 NixieFX picker 等區域使用；可按功能取捨，不需移植 React runtime。
- project I/O 應分開考慮 .humanoit archive 與 browser IndexedDB library/folder handles；後者可由 Win32 filesystem/COM 替代，前者是否支援需另作決策。

## 結論

已建立 Numanoit 的第一版工作文件，並完成 Humanoit 1.4.0 的第一輪結構、20 個 direct production dependencies、7 個 direct devDependencies、182 個 lockfile package instances／178 個 unique names（21 production-marked、161 dev-marked）、代表性 source call sites、browser I/O、project archive、Companion/MCP、asset licensing 與 Silk D3D11.1 工程文件研究。

這是 planning/source audit checkpoint，不是 Humanoit 完整 source audit，也不是 Numanoit native implementation。

## 變更

### 首次 repository scaffold（前一輪）

首次檢查時 Numanoit 是空 repository；以下十份檔案在前一輪首次建立，沒有覆寫既有檔案：

1. README.md — 專案目標與文件導覽。
2. WORKING_RULES.md — 純 C、Win32、D3D11.1、UCRT64 standalone、遞迴影響檢查、授權與驗證規則。
3. docs/TRANSLATE.md — 原始 source／依賴／browser I/O／project storage／archive／Companion/MCP／license／D3D11.1 初步分析。
4. docs/IMPLEMENT_PLAN.md — 分階段目標、架構、驗收 gates、優化政策。
5. docs/IMPLEMENT_DETAIL.md — proposed C modules/API、resource ownership、Win32/file/archive/geometry/renderer/threading/shader contracts。
6. docs/WORK_STATUS.md — 工作狀態。
7. docs/NAMING_CONVENTIONS.md — C/HLSL 命名規範。
8. docs/WORK_PROMPT.txt — 工作啟動流程。
9. docs/WORK_LOG.md — 日期化研究紀錄。
10. docs/LAST_WORK_REPORT.md — 工作報告。

### 本輪新建與更新（2026-12-28）

**新建：**
- docs/FEATURE_SCOPE_OPTIONS.md — 不移植／延後／保留功能矩陣、Option A/B/C、依賴移除條件、project compatibility 與 asset distribution decisions。

**更新：**
- WORKING_RULES.md — 修正工作流程文件的 Markdown backticks，並將 feature-scope 文件加入讀取順序。
- README.md — 加入 FEATURE_SCOPE_OPTIONS.md 導覽。
- docs/WORK_PROMPT.txt — 加入功能範圍決策時必讀 FEATURE_SCOPE_OPTIONS.md。
- docs/TRANSLATE.md — 加入實際 dependency consumer、solver、project compatibility、shader migration 與可分離功能的 source-level audit。
- docs/IMPLEMENT_PLAN.md — 加入正式 scope-decision gate，避免未定範圍前大規模建立 renderer/solver/schema。
- docs/WORK_STATUS.md — 記錄 source/feature-scope research expanded、native implementation 尚未開始與 user decision pending。
- docs/WORK_LOG.md — 記錄本輪 source audit、建議及驗證界線。
- docs/LAST_WORK_REPORT.md — 整理本輪研究與驗證狀態。


## 原始碼觀察所得的關鍵結論

- Humanoit 是大型 browser/editor application，Three.js WebGL renderer 只是其中一個 graphics subsystem。
- 原始 project I/O 同時用 IndexedDB library、IndexedDB folder handles 與 File System Access API；三者用途不同。
- .humanoit project 是 ZIP archive，有 entry count、aggregate expanded size、recognized entry names、asset naming、per-entry size 與 GLB validation checks；native port 必須保留安全邊界。
- MediaPipe, meshoptimizer, BVH, fflate, pako, acorn, zod, React, lucide, MCP/WS、Vite/build stack 的角色不同，不能統稱為 Three.js dependencies。
- Companion 提供 HTTP/local package/native process/cloud service integration；不是 renderer dependency。
- Humanoit license summary 明確排除或限制多類模型、資料、圖像、第三方程式與私有資產；不得整包複製 public assets 作為 Numanoit resources。
- Silk 的 D3D11.1 guide 可作 API feature/optimization reference，但每項功能仍須 capability check、ownership analysis 與實機 profiling。
- 補充查核 Microsoft Win32：D3D11CreateDevice 的 pFeatureLevels=NULL 預設清單不含 FL 11_1；若要 FL 11_1 必須明確提供 array。另核實 SHGetKnownFolderPath、QueryPerformanceCounter、BCryptOpenAlgorithmProvider/CreateHash/HashData/FinishHash/CloseAlgorithmProvider、BCryptGenRandom 的官方文件與 handle lifecycle。

## 驗證結果

- 本輪已從 main branch 回讀本次新增／更新的 README、WORKING_RULES、WORK_PROMPT、WORK_STATUS、WORK_LOG、LAST_WORK_REPORT、FEATURE_SCOPE_OPTIONS、TRANSLATE 及 IMPLEMENT_PLAN；Recursive Git tree 不截斷，文件路徑均存在。
- 已核實 Microsoft Learn official pages 的標題／發布者／核心 API 說明，並將 URL 列入 TRANSLATE.md；特別記錄 D3D11CreateDevice 對 FL 11_1 的明確 feature-level request 要求。
- 本輪沒有修改 Humanoit 或 Silk repository。
- 本輪沒有修改 Humanoit 或 Silk repository；僅修改 Numanoit 文件。
- 本輪沒有執行 Numanoit build/test，也沒有 Windows/D3D11 runtime 或 PE import audit。
- 已解析 npm lockfile closure 的 package count，但尚未完成 transitive dependency consumer mapping、全部 imported call-site inventory、所有 shaders/material pass、localStorage key/IndexedDB migration audit、asset-by-asset redistribution clearance。

## 下一個工作項目

P0 — 使用者選定 Option A/B/C 或單項 scope；同時繼續完成 transitive consumer mapping、project migration、GLSL/HLSL pass inventory 與 asset rights register。

