# Numanoit Working Rules

**狀態：專案強制規則。** 所有後續研究、程式碼、shader、build、test、文件與資產變更均適用。

## 1. 先確認工作狀態

1. 每次工作啟動時，依序讀本文件、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md` 和 `docs/WORK_STATUS.md`。先確認 repository 當前 branch、HEAD 與 tree，再依 `DOCUMENT_MAP.md` 的任務路由選讀文件；不得預設每次都必須讀完所有 docs。
2. 涉及產品範圍、功能刪減／延後或 parity 時，讀 `docs/FEATURE_SCOPE_OPTIONS.md`；涉及 Humanoit repo 結構、依賴、browser I/O、平台替換或授權總覽時，讀 `docs/TRANSLATE.md`。
3. 涉及 Humanoit 下游 caller 或 feature consumer 時，先讀 docs/SOURCE_LOWER_LAYER_AUDIT.md，再依主題讀 docs/source-audit/ 下的 specialist file：Body/Rig/Pose/Dynamics、Renderer/Dependencies、Format/Storage、Hair/Clothing、Application/Workspace/Persistence。涉及 Meta MHR/PyMomentum evaluator layers、Momentum C++ primitive 與跨實作差異時，讀 docs/MHR_SOURCE_TRACE_PLAN.md；涉及 Numanoit C11 資料模型、kernel contract、拆解順序與驗收時，讀 docs/NATIVE_REIMPLEMENTATION_PLAN.md。各文件只維護其權威範圍，不複製整段 source facts。MHR trace 僅作 source investigation，不代表下載或引入 MHR assets。
4. 涉及 phase/gate/架構順序時讀 `docs/IMPLEMENT_PLAN.md`；涉及 C API、資料 layout、ownership、lifetime、error、synchronization 或 shader ABI 時讀 `docs/IMPLEMENT_DETAIL.md`；新增／修改 C/HLSL symbol 時讀 `docs/NAMING_CONVENTIONS.md`。
5. 需要近期工作連續性或追查決策歷史時，按需讀 `docs/LAST_WORK_REPORT.md` 和相關 `docs/WORK_LOG.md` 區段。歷史文件不能覆蓋當前 HEAD、source、tests 或 runtime evidence。
6. 以 repository 當前 branch HEAD 為唯一 current source of truth。舊報告、舊 log、其他 branch 或外部對話中的描述不能代表目前 source 狀態；外部 repo 則必須固定並記錄實際查核的 tag/commit。
7. 不得只因文件寫了某個函式、模組或功能，就聲稱它已存在。文件中的介面若尚未實作，必須標示 proposed；source edit、compile、test、runtime 與 acceptance 是不同狀態。
8. 修改前確認目標檔案、分支、既有內容、呼叫點、資料 owner、build inputs、asset/license 和測試；不能以猜測覆寫既有檔案。

## 2. 不可變更的技術限制

- Numanoit runtime 以 C11 撰寫；禁止 C++ source、C++ wrapper、C++ runtime dependency 及以 C++ 編譯器間接產生 runtime 功能。
- 完整純 C runtime 不得依賴 Node.js、Python、JavaScript engine、browser/WASM host 或其他 non-C interpreter/process 來實作核心功能。CreateProcessW 啟動外部程式只可作明確標示的 optional interoperability，不得宣稱該功能已完成純 C 移植。遠端服務可透過 WinHTTP 等 OS API 呼叫，但本機核心邏輯仍須由 Numanoit C 程式承擔。
- 使用 Win32 API；不移植瀏覽器 DOM、WebGL、JavaScript engine 或 Node.js 作為 Numanoit 核心 runtime。
- **Numanoit 不提供任何壓縮／解壓縮功能。** C11 runtime、native file/project API、GLB/OBJ importer/exporter 與 native tests 不得實作 ZIP、GZIP、DEFLATE、zlib、LZ、meshopt、Draco 或自訂通用／專用 compression codec；不得加入 fflate、pako、zlib、miniz 或等價 codec dependency。不得為減少檔案大小而移植 Humanoit 的 cache quantization/bit-packing codec。SHA-256 是 integrity/identity，不是 compression。
- Numanoit native project 與第一版 GLB profile 使用明確、未壓縮的資料表示。可使用有語意必要的 typed arrays、CSR、索引及欄位布局；不得把稀疏表示、資料結構和 compression 混稱。不得以量化或自訂 bitstream 偷渡壓縮功能。
- 舊式 .humanoit ZIP、gzip 外層或其他封裝檔若經另行批准需要轉換，只能由**獨立的離線 converter script/tool** 處理；它可呼叫使用者自行安裝的 7-Zip 等外部程式。不得把 7-Zip 隨 Numanoit runtime 打包、設為 runtime dependency、由 editor 自動啟動，或把外部 tool 的 archive extraction 說成已完成 schema conversion。外部工具只處理其支援的標準封裝／壓縮層；自訂 L1、量化 cache、專用 bitstream 仍須另行追查 decoder，或明確排除。
- Graphics API 固定為 Direct3D 11.1，最低要求 Feature Level 11_1；shader 使用 SM5.0。不得無聲降級為 D3D11.0、SM5.1、SM6、D3D12 或 Vulkan。
- MSYS2 UCRT64 只作 build host。交付 PE 不得 import MSYS2、Cygwin 或 MinGW runtime DLL；每次 Release 都須檢查完整 PE import table。
- 不得把「`-static` 已加入 linker flags」當作沒有 runtime dependency 的證明。以最終 EXE 和所有交付 DLL 的實際 import table／乾淨 Windows 環境測試為準。
- D3D11 immediate context 只由 renderer owner thread 操作。CPU workers 不得呼叫 immediate-context API。
- GPU optimization 必須以功能正確、數值正確、同步正確及可重複量測為前提；不得將理論、API 可用性或單次測試寫成普遍效能保證。

## 3. 研究與證據

1. 每項重要結論都要回到實際 Humanoit source、Microsoft 官方 API 文件、library upstream 或可核實的 license text。
2. 外部來源須記錄 URL、頁面／文件標題、作者或發布者及查核日期。沒有個人作者的官方文件標示「未標示個人作者；發布者：Microsoft」。
3. 學術研究只用於其研究範圍所支持的主張；不得只憑論文標題或摘要推導硬體通用結論。
4. performance、thread-safety、format compatibility、numerical parity、license permission 不能以直覺假設。未核實項目標示 TODO／UNKNOWN／BLOCKED。
5. 不引用未確認存在的文件，不杜撰原文、作者、版本、benchmark 或測試結果。

## 4. 遞迴影響檢查

每次修改既有 source 或文件前，先辨識並檢查：

- 所有 direct／indirect call sites、include／import、function pointer、callback 及 worker entry；
- data layout、serialization、file format、ABI、alignment、ownership、lifetime 與 cleanup order；
- CPU／GPU 資料流、resource binding、hazard、thread synchronization 及 device-loss／resize 路徑；
- build graph、compiler flags、link libraries、runtime imports、packaging 與 test fixtures；
- 專案保存、舊版相容、匯入／匯出、library migration、asset licensing 及安全驗證；
- 對應的回歸測試及其未覆蓋部分。

檢查必須沿著受影響依賴遞迴到邊界；若無法完成，明確列出未檢查項目，不可宣稱「完全無影響」。

## 5. C 與資源管理

- 所有 heap allocation、COM interface、Win32 handle、D3D object、file handle、thread、query、mapping 與 external process 都必須有明確 owner、成功／失敗路徑及單一釋放責任。
- 公開函式定義輸入限制、輸出與 ownership、錯誤回傳、部分成功與 cleanup contract。
- C 沒有 exceptions；以 `NmResult`／typed status、caller-owned error record 與明確 cleanup path 表達錯誤。多步驟初始化採單一 `goto cleanup` unwind；destroy 必須可安全處理 zero／partial initialization。
- Debug/Release 的外部輸入驗證必須一致。`assert` 只檢查通過驗證後的 programmer invariants，不得代替檔案、網路、project、shader 或模型資料的 runtime validation。
- `NM_DEBUG` 只控制額外診斷（assert、debug log、資源 label／計數）；不得把有 side effects 的 initialization、validation、release、file I/O 或 D3D calls 放進 debug-only macro。`build.sh debug`／`build.sh release` 的旗標與輸出必須可追溯；script 建立前均屬 proposed。
- 檔案寫入先寫暫存檔、flush／close 並檢查錯誤，再以同磁碟原子替換策略更新；不可讓失敗寫入破壞上一份有效 project。
- 所有外部檔案、網路資料、shader bytecode、asset package 與 IPC 訊息都必須驗證大小、版本、範圍、hash、格式及路徑。
- 不在 WindowProc、render critical section 或 immediate-context submission 中執行長時間阻塞工作。

## 6. 測試與效能聲明

- 先建立可驗證的 reference／golden fixtures，再修改演算法。
- 測試需分離資料格式、數值演算法、平台 API、渲染、互動、package／PE audit 與實機 acceptance。
- Debug 與 Release 都要 build；不能用 Debug PASS 代替 Release。
- 每筆效能數據記錄 GPU、driver、Windows、build type、scene、resolution、shader revision、warm-up、sample count、分位數與測量範圍。
- GPU timestamp query 的 disjoint／frequency／未 ready／dropped/error 狀態須正確處理；GPU pass time 不等同 end-to-end frame time。
- 沒有修改後測試證據，必須標示 pending；修改前 log 不能當作修改後驗收。

## 7. 資產與授權

- Numanoit 的 MHR 移植路線是 source-code algorithm reimplementation，不是下載 MHR。禁止把 MHR NPZ、FBX、release bundles、FMR1、Humanoit private model packages 或其 parser/packer 列為 Numanoit 預設 build、test、runtime、release dependency；不得為了通過文件 gate 自行下載這些 assets。
- MHR model data（mesh、topology、shape vectors、skin weights、inverse-bind transforms、trained corrective weights）不是由演算法 source 自動推導出的資料。沒有明確可用的資料就使用 Numanoit 自有 procedural/synthetic profile，並且不得宣稱 MHR visual/numerical parity。
- 不得因 Humanoit repository 的 MIT code license 而假設其中所有 models、textures、data、artwork、weights、WASM、font 或第三方程式都可再散布。
- 每項要複製、轉換、烘焙或打包的資產均需追溯來源、版本、license／terms、notice、限制和 derivative 規則。
- 未明確允許再散布的資產不得加入 Numanoit source、test fixture、build output 或 release package。
- 原始專案的 private、noncommercial、publisher-gated 或 distribution-pending assets 一律視為不得再散布，直到取得明確授權證據。

## 8. 文件規範

- `README.md` 是專案入口；`DOCUMENT_MAP.md` 是全部文件的職責與任務選讀索引；兩者都不取代技術規格。
- `WORK_PROMPT.txt` 定義每次工作的執行步驟；本文件定義不可違反的工程限制與證據規則。
- `FEATURE_SCOPE_OPTIONS.md` 負責產品範圍決策；`TRANSLATE.md` 負責 Humanoit 全 repo 的來源、依賴、browser/platform 替換與授權總覽。
- `SOURCE_DECOMPOSITION_PLAN.md` 負責 Humanoit 全 repository 分類、跨模組 source/call graph audit、OOP/framework wrapper 下沉工作包與 implementation-readiness gate；它不取代各 specialist source evidence 文件。
- `SOURCE_LOWER_LAYER_AUDIT.md` 是 Humanoit 下游 source audit 的穩定索引；詳細 evidence 分置於 `docs/source-audit/` 的 Body/Rig/Pose/Dynamics、Renderer/Native Boundaries、Format/Storage、Hair/Clothing、Application/Workspace/Persistence 五份 specialist files。
- `MHR_SOURCE_TRACE_PLAN.md` 是上游 source facts 的唯一詳細權威：負責 MHR pure-Torch、PyMomentum-backed path、Momentum C++ primitives、Humanoit evaluator cross-check 與 source differences。
- `NATIVE_REIMPLEMENTATION_PLAN.md` 負責把已查證的上游行為轉成 Numanoit 自有 C11 data contract、function kernels、workspace 與 N0–N8 work gates；不得重述上游 source audit 作為第二份權威。
- `IMPLEMENT_PLAN.md` 負責 phase、架構順序和 acceptance gates；`IMPLEMENT_DETAIL.md` 負責 proposed C API、資料契約、ownership、lifetime、error、synchronization 和 shader ABI；`NAMING_CONVENTIONS.md` 負責 C/HLSL 命名。
- `WORK_STATUS.md` 負責最新 current state；`WORK_LOG.md` 是日期化歷史；`LAST_WORK_REPORT.md` 是最近一輪完整交接。三者不可互相代替。
- 閱讀 Humanoit、MHR、Momentum 或任何依賴的原始碼前，必須先查 DOCUMENT_MAP 並搜尋對應 specialist file 是否已有相同 source path、symbol、consumer、格式或演算法的分析；若已存在且 source pin 相符，先重用並核對其 coverage，不得為了記錄本次閱讀而另開新文件或重複段落。發現新 revision、新 consumer、缺漏、矛盾或新測試證據時，優先更新既有權威章節並清楚標示差異與來源基準。
- 其他文件或段落的新增也必須遵守相同原則：先搜尋現有內容與 owner，優先補入原章節；只有主題沒有合適 owner、且具獨立長期維護價值時才新增檔案／章節。新增須同步更新 DOCUMENT_MAP、相關索引及交叉引用；不得按工作日期不斷 append 重複主題。任務路由與各文件不可越權的範圍統一見 `docs/DOCUMENT_MAP.md`。
- 文件中的完成狀態必須能由 commit、source、build log、test log 或 runtime evidence 支持。
- 發現既有文件互相矛盾時，先記錄矛盾並查證，不得靜默選一份改寫成好像從未存在差異。

