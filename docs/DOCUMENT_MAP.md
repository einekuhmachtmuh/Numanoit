# 文件職責與閱讀路由

文件狀態：**文件索引與權威邊界**。本文件負責說明每份文件擁有什麼內容、何時選讀，以及遇到衝突時應回到哪一份權威文件；不複製技術規格。

## 1. 每次工作固定啟動程序

1. 依序讀 repository root 的 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md。
2. 即時確認目前 branch、HEAD、repository tree；文件中的 SHA 只描述該次歷史查核基準。
3. 按本文件任務路由閱讀相關完整文件，接著查實際 source/header、direct/indirect callers、tests、build inputs、assets 和 licenses。
4. 只有需要歷史決策或上一輪交接時才讀 WORK_LOG.md、LAST_WORK_REPORT.md；歷史紀錄不可覆蓋目前 HEAD、source 或 test evidence。
5. 文件中的 proposed API、plan、fixture 或 gate 不代表已有 source、build 或測試結果。

## 2. 文件職責總表

| 文件 | 唯一主要職責／權威內容 | 不應重複或取代的內容 |
|---|---|---|
| README.md | 專案定位、固定技術目標、簡短入口 | 不保存詳盡研究、歷史或逐模組契約 |
| WORKING_RULES.md | 強制工程限制、證據規則、資源管理、資產與授權規則 | 不維護本輪狀態或長篇 source trace |
| docs/WORK_PROMPT.txt | 每輪工作的啟動、切片、執行、驗證和收尾程序 | 不重複技術限制或 source facts |
| docs/DOCUMENT_MAP.md | 文件職責、權威邊界、任務選讀路由 | 不重複各技術文件內容 |
| docs/WORK_STATUS.md | 最新可核實狀態、source pins、完成度、blockers、下一工作項目 | 不保存逐日歷史或長篇數學推導 |
| docs/FEATURE_SCOPE_OPTIONS.md | Option B 等產品範圍決策、必要／延後／排除 workflow | 不定義 C API、source semantics 或實作階段細節 |
| docs/TRANSLATE.md | Humanoit 全 repo 結構、功能與依賴總覽、browser/platform 替換、授權和 build/distribution 研究 | 不保存逐函式演算法 trace 或跨模組 audit completion matrix |
| docs/SOURCE_DECOMPOSITION_PLAN.md | Humanoit 全 repository inventory、跨 feature source/call graph、OOP/framework 下沉工作包、審計狀態與 implementation-readiness gate | 不重複各模組詳細數學／格式規格；不表示 audit 已完成 |
| docs/SOURCE_FILE_INVENTORY.csv | Pinned Humanoit tree 逐項 path/object/SHA/size/初步角色候選清冊；標示尚未閱讀的內容狀態 | 不代表 path-based role candidate 已經 content-verified，也不記錄完整 call graph 或 license clearance |
| docs/SOURCE_LOWER_LAYER_AUDIT.md | Humanoit 下游實際 caller/callee、feature consumer、legacy FMR1 data layout、Three.js responsibility 與 downstream algorithm evidence | 不擁有 Meta MHR/PyMomentum primitive 的唯一詳細規格 |
| docs/MHR_SOURCE_TRACE_PLAN.md | Meta MHR pure-Torch、PyMomentum-backed path、Momentum C++ primitive 的實際 source semantics，以及三條 evaluator 的差異 | 不定義 Numanoit C API、不代表 parity、不要求下載 assets |
| docs/NATIVE_REIMPLEMENTATION_PLAN.md | No-asset Numanoit C11 flat-data architecture、profile/workspace/kernel contract、CPU/GPU boundary、N0–N8 technical work and gates | 不重述上游 source audit；不代表 native source 已實作 |
| docs/IMPLEMENT_PLAN.md | 全產品 architecture、phase sequence、cross-project dependencies 和 product acceptance gates | 不複製 N0–N8 演算法細節或函式級 C contract |
| docs/FILE_FORMAT_DESIGN.md | Humanoit archive/codec source evidence、Numanoit raw/uncompressed native project schema、Blender-facing GLB core profile、外部 7-Zip 轉檔邊界與 format gates | 不代表 schema 已凍結、converter 已完成或 Blender round-trip 已測試 |
| docs/IMPLEMENT_DETAIL.md | Proposed C API、資料 layout、ownership/lifetime、error、thread synchronization、shader ABI 和 module-level test contract | 不作為既有 source 證據或代替 source audit |
| docs/NAMING_CONVENTIONS.md | C/HLSL identifiers、types、files、public API naming | 不定義模組架構或執行流程 |
| docs/WORK_LOG.md | Append-only 日期化研究、決策、修改與驗證歷史 | 不代表最新狀態；不得覆寫舊紀錄 |
| docs/LAST_WORK_REPORT.md | 最近一輪工作摘要、實際修改、驗證界線與下一步 | 不取代目前 branch/source 狀態或 WORK_LOG |

### 權威分工（不可互換）

- **Humanoit whole-repository readiness**：SOURCE_DECOMPOSITION_PLAN.md；全 tree classification 不等於每份 source 都已追完，global gate 必須以每個必要功能的 source/call graph evidence 為準。
- **Humanoit downstream facts**：SOURCE_LOWER_LAYER_AUDIT.md。回答「原 app 哪裡呼叫、為了哪個 feature、傳什麼資料」。
- **Upstream implementation facts**：MHR_SOURCE_TRACE_PLAN.md。回答「MHR/PyMomentum/Momentum 實際如何運算、底層表示與 backend 有什麼差異」。
- **Numanoit native design**：NATIVE_REIMPLEMENTATION_PLAN.md。回答「去掉 OOP/framework 後，用哪些 C data views、arrays、kernels、workspace、fixtures 和 gates 重建」。
- **Whole-repository migration context**：TRANSLATE.md。回答「Humanoit 全 repo 有哪些功能、package、platform/browser/service/license dependency」。
- **Whole-repository source audit and readiness**：SOURCE_DECOMPOSITION_PLAN.md。回答「每個 feature 的 source/call graph 尚追到哪一層、哪些 work packages 未閉合、何時才可開始 implementation」。
- **Product delivery order**：IMPLEMENT_PLAN.md。回答「整個產品依什麼次序交付」；body solver 的細部 N0–N8 委派 native plan。

## 3. 依任務選讀

| 任務類型 | 必讀／優先文件 | 進一步查證 |
|---|---|---|
| 產品範圍、功能新增／刪除／延後、parity | FEATURE_SCOPE_OPTIONS.md、IMPLEMENT_PLAN.md | TRANSLATE.md、實際 UI/call sites、license |
| Humanoit repo、package、browser API、platform replacement、build/deployment | TRANSLATE.md、SOURCE_DECOMPOSITION_PLAN.md | SOURCE_LOWER_LAYER_AUDIT.md、完整 imports/callers、IMPLEMENT_DETAIL.md |
| 全 repo source audit、OOP 去封裝、工作包追蹤、實作前 gate | SOURCE_DECOMPOSITION_PLAN.md、SOURCE_FILE_INVENTORY.csv | TRANSLATE.md、SOURCE_LOWER_LAYER_AUDIT.md、所有 specialist source docs/tests |
| MHR/PyMomentum/Momentum 算法、TRS、quaternion、FK、skin、corrective | MHR_SOURCE_TRACE_PLAN.md | pinned Meta/Humanoit source、SOURCE_LOWER_LAYER_AUDIT.md、numeric fixtures |
| Humanoit body downstream feature／call graph／legacy data | SOURCE_LOWER_LAYER_AUDIT.md | 完整 app entry points、indirect callers、asset/schema owners、tests |
| Native C11 body kernels、OOP 剝除、SoA/CSR、workspace、profile | NATIVE_REIMPLEMENTATION_PLAN.md、IMPLEMENT_DETAIL.md | MHR_SOURCE_TRACE_PLAN.md、SOURCE_LOWER_LAYER_AUDIT.md、NAMING_CONVENTIONS.md |
| Win32/D3D11.1 renderer、shader、GPU optimization | IMPLEMENT_PLAN.md、IMPLEMENT_DETAIL.md、TRANSLATE.md | Microsoft official API docs、Silk native references、shader/build/tests |
| Project/archive/GLB/OBJ/file format/migration | FILE_FORMAT_DESIGN.md、IMPLEMENT_DETAIL.md、IMPLEMENT_PLAN.md | TRANSLATE.md、SOURCE_LOWER_LAYER_AUDIT.md、實際 parser/writer、security fixtures、Blender importer、license；壓縮只由獨立外部工具處理 |
| Third-party library、compiler、build、PE import、package | TRANSLATE.md | upstream pinned source/version/license、build graph、PE audit |
| New/changed C/HLSL public symbols | NAMING_CONVENTIONS.md、IMPLEMENT_DETAIL.md | source/header、all callers/callees、tests/build inputs |
| Test、benchmark、runtime acceptance | WORKING_RULES.md、IMPLEMENT_PLAN.md | reference fixtures、IMPLEMENT_DETAIL.md、硬體／driver／build evidence |
| 工作交接、狀態與歷史 | WORK_STATUS.md、LAST_WORK_REPORT.md | WORK_LOG.md、目前 branch commits/source/tests |

「優先文件」不能取代原始碼查核。任何原 repo behavior、API semantics、資料欄位或演算法順序的結論，都應引用對應 pinned source 和已查明的呼叫鏈。

## 4. 權威邊界與衝突處理

- **Numanoit 實際行為**：目前工作 branch 的 source/header、build scripts、tests 和可重現 runtime evidence。
- **External source behavior**：該議題明確記錄的 upstream tag/commit；不得混用不同版本的行為。
- **產品範圍**：使用者已核准的決策與 FEATURE_SCOPE_OPTIONS.md。
- **上游 MHR/Momentum source semantics**：MHR_SOURCE_TRACE_PLAN.md；若與 downstream 說明不同，保留兩邊 evidence 並追到實際 consumer，不以 class 名稱推定一致。
- **Humanoit 下游使用面**：SOURCE_LOWER_LAYER_AUDIT.md；它不改寫上游 primitive 的語義。
- **Native C/API/resource contract**：NATIVE_REIMPLEMENTATION_PLAN.md + IMPLEMENT_DETAIL.md；尚無 source 的項目一律標 proposed。
- **產品 phase 和 acceptance**：IMPLEMENT_PLAN.md；技術子計畫的詳細 gate 仍由對應 specialist document 擁有。
- **工程限制**：WORKING_RULES.md。技術規格與強制規則衝突時，先記錄、查證並修正權威文件。
- **Current status / history**：WORK_STATUS.md 是現在狀態；WORK_LOG.md 是 append-only 歷史；LAST_WORK_REPORT.md 是最近一輪摘要。
- **Silk**：只作純 C／Win32／D3D11.1 工程模式參考；不可假設 Numanoit 已有相同 source。
- **MHR assets**：MHR source investigation 不是 asset acquisition；不得下載或引入 MHR model assets，也不得把 synthetic fixtures 說成 real-model parity。

發現文件矛盾時，先列出矛盾、各自 commit/source 基準與可驗證證據，再修改真正擁有該主題的文件。不得為了表面一致而把尚未查證的假設改寫成事實。
