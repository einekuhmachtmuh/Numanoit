# 文件職責與閱讀路由

文件狀態：**工作流程索引；不取代 WORKING_RULES.md 的強制規則，也不取代各文件自身的技術契約。**

本文件的目的，是讓新工作者先了解 repository 中各份文件的職責，再依任務選讀必要文件。它不是要求每次工作從頭讀完所有文件。

## 1. 每次工作固定啟動程序

1. 讀 repository root 的 `WORKING_RULES.md`。
2. 讀 `docs/WORK_PROMPT.txt`，確認本次工作程序。
3. 讀本文件，按任務路由決定需要的背景文件。
4. 讀 `docs/WORK_STATUS.md`，確認當前 branch、HEAD、已核實狀態、blockers 和下一項工作。
5. 檢查目前 branch 的實際 tree、相關 source/header、call sites、tests、build inputs、assets 和 licenses。文件中的 proposed API 不代表 source 中已存在。
6. 只有任務涉及近期歷史、未結工作或先前驗證時，才按需要讀 `WORK_LOG.md`、`LAST_WORK_REPORT.md`；不可用歷史文件覆蓋當前 source 狀態。

每次都要先確認最新 branch HEAD。任何文件中記錄的 commit SHA 都是該文件所述的查核基準，不可自動視為現在的 HEAD。

## 2. 文件職責總表

| 文件 | 唯一主要職責 | 何時必讀 | 不應用來做什麼 |
|---|---|---|---|
| `README.md` | 專案定位、固定技術目標、簡短入口 | 第一次認識 repository、對外介紹或入口失效時 | 不保存詳細研究、歷史或逐模組契約 |
| `WORKING_RULES.md` | 所有工作共用的強制工程、證據、資源管理、授權及驗收規則 | 每次工作 | 不記錄本輪狀態或長篇演算法研究 |
| `docs/WORK_PROMPT.txt` | 每次工作如何啟動、切片、實作、驗證及收尾 | 每次工作 | 不取代技術限制或文件職責索引 |
| `docs/DOCUMENT_MAP.md` | 全部文件的職責、權威邊界及任務選讀路由 | 每次工作 | 不重複各技術文件內容 |
| `docs/WORK_STATUS.md` | 最新可核實的 branch/repository 狀態、已完成／未完成、blockers、下一步及驗收證據 | 每次工作 | 不保存逐日細節或長篇研究 |
| `docs/FEATURE_SCOPE_OPTIONS.md` | 產品範圍選項、已核准選擇及仍需獨立決策的範圍 | 涉及功能新增、刪除、延後、產品 parity 或範圍衝突時 | 不定義實作階段或 C API |
| `docs/TRANSLATE.md` | Humanoit 全 repo 的來源結構、依賴、瀏覽器／平台替換、授權及移植總覽 | 涉及原 repo 結構、功能邊界、外部依賴、browser API、build/deployment 或跨模組移植時 | 不取代完整 source call-site audit 或低階演算法追溯 |
| `docs/SOURCE_LOWER_LAYER_AUDIT.md` | Humanoit 下游實際呼叫鏈、Momentum FMR/solver、Three.js 責任拆解、目前已讀 source 的算法和資料證據 | 涉及 Humanoit source 行為、Momentum/FMR、mesh/rig、數值算法或 Three.js 去物件化時 | 不宣稱已完整追溯 Meta MHR/PyMomentum 上游；不保存新的上游追溯計畫 |
| `docs/MHR_SOURCE_TRACE_PLAN.md` | Meta MHR/PyMomentum source semantics、上游 evaluator 分層、operation map 和 source differences | 涉及 MHR/Momentum 演算法、transform/FK/skin/pose-corrective 行為時 | 不要求下載 MHR assets、不定義 Numanoit C API、不代表 parity |\n| `docs/NATIVE_REIMPLEMENTATION_PLAN.md` | 不取得 MHR assets，以 C11 flat-data kernels 重建 Humanoit 實際 consumers 的權威方案、資料/算法界線、GPU 分工、stages 和 acceptance | 涉及 MHR 功能收編、OOP 拆解、native body solver 或整體移植方向時 | 不代表已有 C implementation、model data 或 MHR visual parity |
| `docs/IMPLEMENT_PLAN.md` | 產品架構、phase 順序、依賴、每階段交付物和 acceptance gates | 設計或改變架構／實作順序、選擇下一個 milestone、調整 gate 時 | 不保存函式級完整 signature、逐日歷史或測試輸出 |
| `docs/IMPLEMENT_DETAIL.md` | Proposed C API、資料 layout、owner/lifetime、錯誤、同步、shader ABI 和逐模組測試契約 | 修改／實作模組、binary format、resource ownership、threading 或 C/HLSL ABI 時 | 不把未實作介面寫成既存 source；不取代 source audit |
| `docs/NAMING_CONVENTIONS.md` | C/HLSL identifier、type、file 與 public API 命名規則 | 新增或修改 C/HLSL source/header、模組或 API 時 | 不定義模組架構或執行流程 |
| `docs/WORK_LOG.md` | append-only 日期化研究、決策、修改和驗證歷史 | 需要追蹤決策來源、歷史差異或連續工作時 | 不代表最新狀態；不覆寫舊紀錄 |
| `docs/LAST_WORK_REPORT.md` | 最近一輪工作摘要、實際修改、驗證範圍、限制與下一步 | 接續上一輪工作或需要快速了解最近一次交接時 | 不作為當前 branch/source 的權威證據 |

## 3. 依任務選讀

| 任務類型 | 除固定啟動文件外，優先讀取 | 進一步按影響讀取 |
|---|---|---|
| 產品範圍、功能取捨、是否移植某 workflow | `FEATURE_SCOPE_OPTIONS.md`、`IMPLEMENT_PLAN.md` | `TRANSLATE.md`、實際 UI/call sites、license |
| Humanoit 入口、模組、package、browser API、平台替換 | `TRANSLATE.md` | `SOURCE_LOWER_LAYER_AUDIT.md`、完整 source/call sites、`IMPLEMENT_DETAIL.md` |
| MHR/PyMomentum 演算法與 source differences | `MHR_SOURCE_TRACE_PLAN.md`、`NATIVE_REIMPLEMENTATION_PLAN.md`、`SOURCE_LOWER_LAYER_AUDIT.md` | pinned Meta/Humanoit source、`IMPLEMENT_DETAIL.md`、數學 fixtures |\n| native C kernel/data-oriented body solver | `NATIVE_REIMPLEMENTATION_PLAN.md`、`IMPLEMENT_PLAN.md`、`IMPLEMENT_DETAIL.md` | `NAMING_CONVENTIONS.md`、pinned source、tests/build graph |
| 模組／API／資料結構／ownership／錯誤處理 | `IMPLEMENT_DETAIL.md`、`NAMING_CONVENTIONS.md` | `IMPLEMENT_PLAN.md`、相關 source/header、全部 call sites 和 tests |
| Win32/D3D11.1/renderer/shader/optimization | `IMPLEMENT_PLAN.md`、`IMPLEMENT_DETAIL.md`、`TRANSLATE.md` 的 D3D11.1/build 章節 | Silk 對應文件、Microsoft 官方 API 文件、shader/build/tests |
| archive/project/GLB/OBJ/file format/migration | `IMPLEMENT_DETAIL.md`、`IMPLEMENT_PLAN.md` | `TRANSLATE.md`、source parser/writer、fixtures、license/security |
| 外部 library、compiler、build、PE import、package | `TRANSLATE.md`、`IMPLEMENT_PLAN.md` | upstream source/version/license、實際 build graph、PE audit |
| 新增／修改 C/HLSL 檔案或 public symbol | `NAMING_CONVENTIONS.md`、`IMPLEMENT_DETAIL.md` | 完整 caller/callee、tests、build inputs |
| 測試、效能量測、runtime acceptance | `IMPLEMENT_PLAN.md`、`WORKING_RULES.md` | `IMPLEMENT_DETAIL.md`、reference fixtures、相關 log、硬體／driver 紀錄 |
| 工作交接、狀態修正、歷史查證 | `WORK_STATUS.md`、`LAST_WORK_REPORT.md` | `WORK_LOG.md`、實際 branch commits/source/tests |

「優先讀取」不代表可以只看文件而不讀實際 source。凡聲稱原 repo 行為、API 語意、資料欄位或演算法順序，都要讀取對應 pinned source 和完整相關呼叫鏈。

## 4. 權威邊界與衝突處理

- **實際程式行為**：目前 branch 的 source/header、build scripts、tests 和可重現 runtime evidence；外部原 repo 的行為則以本次明確 pinned 的 upstream commit 為準。
- **產品範圍**：使用者已核准的決策及 `FEATURE_SCOPE_OPTIONS.md`。
- **實作順序與 gate**：`IMPLEMENT_PLAN.md`。
- **C/API/resource contract**：`IMPLEMENT_DETAIL.md`，但未有 source 的介面一律是 proposed。
- **目前狀態**：`WORK_STATUS.md`，且須與當前 repository HEAD/tree、source 和驗證證據一致。
- **歷史脈絡**：`WORK_LOG.md`、`LAST_WORK_REPORT.md`，不可覆蓋目前 source 證據。
- **工程限制**：`WORKING_RULES.md`；若技術規格與工程限制衝突，先記錄並查證，不可自行略過。
- **Silk**：只作純 C／Win32／D3D11.1 工程流程、文件結構和已驗證 native pattern 的參考；不得假設 Numanoit 有相同 source，也不得把 hosiery-specific design 當成通用規則。
- **MHR/PyMomentum**：`MHR_SOURCE_TRACE_PLAN.md` 只負責上游 source investigation；`NATIVE_REIMPLEMENTATION_PLAN.md` 負責 no-asset 原生重建。算法 source、model data、Humanoit downstream consumers 和獨立 engine 路徑必須分開，禁止下載或引入 MHR assets。

遇到文件矛盾，先列出矛盾項、各自的 commit/source 基準和可驗證證據，再修正真正負責該議題的權威文件。不得只為了讓文件一致而把尚未查證的假設寫成事實。
