# 文件職責與閱讀路由

文件狀態：**索引與權威邊界**。本文件只回答「哪份文件擁有哪個主題、何時閱讀、發現新證據後應更新哪裡」，不複製技術規格。

## 1. 每次工作固定啟動程序

1. 依序讀 repository root 的 `WORKING_RULES.txt`、`docs/WORK_PROMPT.txt`、本文件、`docs/WORK_STATUS.md`。
2. 即時確認目前 branch、HEAD、repository tree；文件中的 SHA 只描述歷史查核基準。
3. 先依本文件找出主題 owner，再閱讀對應完整章節和 pinned source。不要無差別閱讀所有文件。
4. 只有需要歷史決策或上一輪交接時才讀 `WORK_LOG.md`、`LAST_WORK_REPORT.md`；歷史紀錄不能覆蓋目前 source/test evidence。
5. Proposed API、plan、fixture 或 gate 不代表已有 source、build 或測試結果。

## 2. 文件架構與唯一主要職責

### A. 工作控制與狀態

| 文件 | 唯一主要職責 |
|---|---|
| `README.md` | 專案定位、固定技術目標與最短入口 |
| `WORKING_RULES.txt` | 強制工程限制、證據、資源管理、資產／授權與文件維護規則 |
| `docs/WORK_PROMPT.txt` | 每輪啟動、先查既有分析、工作切片、驗證與收尾程序 |
| `docs/DOCUMENT_MAP.md` | 文件 owner、權威邊界與任務路由 |
| `docs/WORK_STATUS.md` | 最新可核實狀態、blockers 和下一步；不保存歷史 |
| `docs/WORK_LOG.md` | Append-only 日期化研究／決策／驗證歷史 |
| `docs/LAST_WORK_REPORT.md` | 最近一輪交接摘要；每輪完整覆寫 |

### B. 產品決策與執行設計

| 文件 | 唯一主要職責 |
|---|---|
| `docs/FEATURE_SCOPE_OPTIONS.md` | 已核准產品範圍、必要／延後／排除 workflows |
| `docs/IMPLEMENT_PLAN.md` | 全產品 phase、架構依賴與 acceptance order |
| `docs/IMPLEMENT_DETAIL.md` | Proposed C API、資料 layout、ownership/lifetime、error、threading、shader ABI |
| `docs/NAMING_CONVENTIONS.md` | C/HLSL identifiers、files、public API naming |
| `docs/FILE_FORMAT_DESIGN.md` | Native raw/uncompressed project、GLB profile、legacy conversion boundary 與 format gates |
| `docs/NATIVE_REIMPLEMENTATION_PLAN.md` | Native body/rig data contract、kernel/workspace decomposition、CPU/GPU boundary 與 N0–N8 technical gates |

### C. Repository research 與 source evidence

| 文件 | 唯一主要職責 |
|---|---|
| `docs/TRANSLATE.md` | Humanoit repo/function overview、NPM/external dependency、browser/platform、license、build/distribution 總覽 |
| `docs/SOURCE_DECOMPOSITION_PLAN.md` | 全 Humanoit tree classification、跨 feature call graph coverage、SD-0…SD-11 work packages、global implementation-readiness gate |
| `docs/SOURCE_FILE_INVENTORY.csv` | Pinned tree path/object/SHA/size 與 provisional role candidates；所有 NOT_READ_IN_CENSUS 仍需內容驗證 |
| `docs/SOURCE_LOWER_LAYER_AUDIT.md` | Humanoit 下游 source audit 的穩定索引；不承載長篇 source analysis |
| `docs/source-audit/BODY_RIG_POSE_DYNAMICS.md` | 下游 Body/Momentum/Epic、Rig/Pose、manual translate、geometry、motion retarget/PBIK、toe/contact、tissue dynamics、motion facade/editor callers、face/depth/prompt/voice source evidence（原 §1–4、§12–14、§17） |
| `docs/source-audit/RENDERER_NATIVE_BOUNDARIES.md` | Three.js renderer、dependency consumers、native module candidates、diagnostics/test boundaries（原 §5–11） |
| `docs/source-audit/FORMAT_STORAGE_CONSUMERS.md` | Humanoit project/model/cache format writer-reader consumer samples（原 §15）；格式方案仍以 FILE_FORMAT_DESIGN 為準 |
| `docs/source-audit/HAIR_CLOTHING_AUDIT.md` | Hair lock/live/solver/contact/friction/game LOD/portrait lower-layer evidence 與 Clothing pattern/mesh/contact samples（原 §16）；Hair 僅抽查子分支 PARTIAL，Clothing INITIAL SAMPLE |
| `docs/source-audit/APP_WORKSPACE_PERSISTENCE.md` | Application entry、Editor gesture/workspace/history、autosave/recovery、project backend（原 §18）；目前 PARTIAL |
| `docs/MHR_SOURCE_TRACE_PLAN.md` | Meta MHR pure-Torch、PyMomentum-backed path、Momentum C++ primitives 與 upstream implementation differences |

## 3. 任務選讀路由

| 任務 | 必讀／優先文件 | 再查原始證據 |
|---|---|---|
| 產品範圍、新增／刪除／延後功能、parity | FEATURE_SCOPE_OPTIONS、IMPLEMENT_PLAN | 實際 UI/call sites、SOURCE_DECOMPOSITION_PLAN、license |
| 全 Humanoit audit、3,097-entry inventory、source coverage、global gate | SOURCE_DECOMPOSITION_PLAN、SOURCE_FILE_INVENTORY | TRANSLATE 與相關 source-audit specialists |
| Body / MHR / Momentum / Epic / Rig / Pose / Dynamics | SOURCE_LOWER_LAYER_AUDIT（index）、BODY_RIG_POSE_DYNAMICS、MHR_SOURCE_TRACE_PLAN | pinned upstream/downstream source、callers、tests、N1 fixtures |
| Three.js renderer、materials、external package consumers | RENDERER_NATIVE_BOUNDARIES、TRANSLATE | 完整 imports/callers、GLSL source、upstream license |
| Hair grooming / lock / dynamics / mesh-to-groom | HAIR_CLOTHING_AUDIT、SOURCE_DECOMPOSITION_PLAN §5 | 已有 lock/game/portrait lower-layer sample；仍需 guide/authoring/brush/trim/import、session/cache/worker、shaders、writer/reader、完整 tests/rights |
| Clothing pattern / panel / seam / sewing / cloth | HAIR_CLOTHING_AUDIT、FEATURE_SCOPE_OPTIONS | triangulation/weld/contact callers、solver/backend、persistence |
| Application / workspace / gesture / autosave / project storage | APP_WORKSPACE_PERSISTENCE、SOURCE_DECOMPOSITION_PLAN | commands/events、all writer/readers/migrations、platform tests |
| Format / native project / GLB / OBJ / migration | FILE_FORMAT_DESIGN、FORMAT_STORAGE_CONSUMERS | actual parser/writer, malformed-input tests, Blender importer, license |
| Native C11 kernels / data contract / ABI | NATIVE_REIMPLEMENTATION_PLAN、IMPLEMENT_DETAIL、NAMING_CONVENTIONS | 對應 MHR/downstream specialist source 與獨立 fixtures |
| Win32 / D3D11.1 / HLSL / build / PE audit | IMPLEMENT_PLAN、IMPLEMENT_DETAIL、TRANSLATE | Microsoft official docs、Silk reference、compiler/build/PE evidence |
| Third-party dependency / package / license | TRANSLATE、SOURCE_DECOMPOSITION_PLAN | exact upstream version, imports/callers, license/notice |
| 狀態／交接／歷史 | WORK_STATUS、LAST_WORK_REPORT | WORK_LOG 與目前 branch commits/source/tests |

「優先文件」不能取代原始碼查核。Source facts 必須保留 repository、commit、path/symbol、consumer purpose 與未確認範圍。

## 4. Source analysis 維護規則

1. 讀 source 前先找文件 owner，再搜尋既有分析中的 source path、symbol、caller、field、format、operation 和 source commit。
2. 若相同 source revision 的分析已回答問題，先重用其結論並確認本次所需 coverage；不得只因本次重新讀碼而建立新段落或文件。
3. 有新 source revision、新 consumer、新 backend、先前未追到的 lower-level operation、矛盾或 test evidence 時，優先補進原 specialist file 的既有主題章節，清楚區分舊／新 source baseline。
4. 只有主題沒有合適 owner、且內容形成可獨立長期維護的功能邊界時才新增 specialist file。新增後更新本表、SOURCE_LOWER_LAYER_AUDIT index 和相關 cross-references。
5. 不按工作日期不斷 append 重複的 feature/source chapter；依功能、資料格式或 layer ownership 編排。相同 source facts 用 cross-reference，不複製全文。
6. `SOURCE_FILE_INVENTORY.csv` 的 role candidate 不是 content-verified evidence；只有讀檔並連結 caller/build/manifest 後才能升級狀態。

## 5. 衝突處理與狀態權威

- Numanoit 實際行為：目前工作 branch source/header、build scripts、tests 與可重現 runtime evidence。
- External source behavior：該議題明確記錄的 upstream tag/commit。
- 產品範圍：使用者核准決策與 FEATURE_SCOPE_OPTIONS。
- MHR/Momentum source semantics：MHR_SOURCE_TRACE_PLAN；Humanoit downstream use-site：對應 source-audit specialist。
- Native C/API/resource contract：NATIVE_REIMPLEMENTATION_PLAN 與 IMPLEMENT_DETAIL；無 source 項目標 proposed。
- Whole-repository audit readiness：SOURCE_DECOMPOSITION_PLAN；不得由 tree census 或文件數量推論通過。
- Native format proposal：FILE_FORMAT_DESIGN；Humanoit historical reader/writer samples：FORMAT_STORAGE_CONSUMERS。
- 工程限制：WORKING_RULES.txt；當前狀態：WORK_STATUS；歷史：WORK_LOG；最近交接：LAST_WORK_REPORT。
- Silk 僅是工程參考，不代表 Numanoit 有相同 source。
- MHR source analysis 不授權下載 MHR model assets；synthetic fixtures 不代表 real-model parity。

發現文件矛盾時，列出各自 source baseline 並查原始證據，再修改真正擁有該主題的權威文件；不得靜默把未核實假設改成事實。
