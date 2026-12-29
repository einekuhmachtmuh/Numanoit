# Humanoit 下游 source audit：Application / Workspace / Persistence

文件職責：集中保存 app entry、editor state/gesture、workspace/history、autosave/recovery、project storage/backend 與 OS boundary 的 first-trace evidence。全 repository completeness 仍由 SOURCE_DECOMPOSITION_PLAN.md 管理。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

## 18. Application / workspace / persistence：從 UI gesture 下沉到 storage backend（first trace）

本節固定使用 Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4。這是跨檔案的代表性追蹤，不是整個 SD-1、SD-8 或全 repository call graph 已完成；本輪只讀取列出的 source 範圍與選定 tests，未執行 tests。

### 18.1 真正存在的啟動入口不是單一 Editor

src/start.js 的 entry table 以動態 import 分派四種入口：editor、body、lab、face。其主要路徑為：

根目錄 HTML entry 已逐檔讀取；六個 HTML 檔並非六套獨立 editor：
| HTML page | 已核實的入口行為 |
|---|---|
| [index.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/index.html) / [editor.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/editor.html) | 兩者 Git blob SHA 相同；均設定 `data-entry="editor"` 並載入 `src/start.js`。 |
| [body-preview.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/body-preview.html) | 設定 `data-entry="body"`，載入同一 start dispatcher。 |
| [lab.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/lab.html) | 設定 `data-entry="lab"`，載入同一 start dispatcher。 |
| [face-lab.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/face-lab.html) | 設定 `data-entry="face"`，載入同一 start dispatcher。 |
| [face.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/face.html) | 舊 bookmark compatibility redirect；將舊 query 的 tab/region 轉成 editor.html 的 tab/tool/precision/focus，再以 `location.replace` 導向 editor，不直接啟動另一個 face engine。 |

這一層只證明 HTML→entry-key 的 dispatch，不代表每個入口內的 UI event、feature controller、worker 或 persistence caller 已閉合；後續仍須沿 start.js 與各 workflow 下沉。

- editor：start.js → app/editor.js → runtime.js / models.js → shell.js / feature modules → studio/stage.js。
- body：start.js → main.js，直接建立 Epic body studio，使用 localStorage 的 forma.preview.* 保存 preview state。
- lab：start.js → lab.js，直接 getEngine / project / calculate，再建立 stage；這是 source-review/lab surface，不等於一般 Editor lifecycle。
- face：start.js → precision/studio.js，是獨立的 face precision editor，有自身 document、undo/redo、localStorage draft 和 stage/viewport。

因此不能把 Humanoit 簡化為「一個 editor class」。至少存在四種 entry workflow；只有 editor 入口完整接入 projectWorkspace、automation session 與一般 project file workflow。body/lab/face 的資料保存與生命周期需個別決定是否屬 Numanoit Option B 的必要功能。

### 18.2 Editor ctx、gesture transaction 與 undo/redo

app/editor.js 建立大型 mutable ctx record，含 project state、UI selection、runtime/model refs、stage/view handles、undo/redo stacks、pending gesture snapshot、saved projects、active origin、feature controllers 與 automation session。其 closure factories/feature binders 包含 bindRuntime(ctx)、projectWorkspace(ctx)、editorSession(ctx)、bindDialogs(ctx)、clothingWorkspace 等。這些不是單一 class inheritance hierarchy；主要封裝形式是共享 ctx + closure-private state + callback injection。

由 source 已讀片段確認的 edit transaction：

1. 第一次 edit 在 ctx.pending 為空時建立 checkpoint（state snapshot + origin）。
2. phase 為 drag 時保留同一 pending checkpoint；中間輸入只更新 state、preview geometry、clothing surface 與 viewport，不逐個新增 undo entry。
3. commit/release 才完成必要的 body/groom/pose/support processing，產生 frozen snapshot，只有與 before snapshot 不同才記錄 undo。
4. abortEdit 會取消 async measurement/preview，還原 pending snapshot，重新 draw/panel/repaint。
5. remember 將 snapshot 推入 undo，最多保留 90 entries，清空 redo，並通知 project recovery state 已變更。
6. travel(dir) 從 undo/redo 移動 snapshot；先處理 garment replacement confirmation，再經 setup() 重建/恢復 engine、stage、clothing、motion、view；成功後移動另一側 stack 並通知 recovery。

snapshots.js 的 freeze() 不是單純 JSON stringify：對 plain object/array 做結構共享，typed arrays 依 bytes 比較後沿用或 slice，非 plain object 以 structuredClone 複製；sameValue() 對 typed arrays、非有限數值、custom serialization 與欄位順序有特別處理。reset.js 另外定義 tab-specific restore projection：只還原該 tab 擁有的 state keys、attachments 和 look keys，避免 reset 破壞其他 tab 的 edits。

這對 native state design 的含義：不要把每個 UI slider 動作都轉成獨立 history object。最低限度要把 gesture begin/update/commit/abort 分成明確 transaction；用 explicit snapshot/delta storage；定義 typed data ownership、history limit、redo invalidation、reset projection、async job cancellation 與 derived-state rebuild order。Numanoit 尚未選定 snapshot 或 command-log 策略，兩者不可在沒有成本／恢復語意比較前先凍結。

### 18.3 Project workspace 是多個 session state，不是多個同時 renderer

projects.js 的 projectWorkspace(ctx) 管理 active workspace 與被暫停的 workspace records；切換時保存/恢復 project state、origin、undo/redo、tab/subtab、collection/query 等編輯上下文。renderer/stage 是目前 active editor context 的資源，不能因 workspace record 存在就推論每個 parked project 都有獨立 GPU scene。previousWorkspace/readWorkspaceProject 另讀取 workspace metadata / project file。完整跨 tab、project switching、park/unpark callers 仍未查完。

projects.js 與 app/project-catalog.js 將儲存後端抽成 projectStore 介面；project-library.js 是 IndexedDB object store wrapper，儲存 projects/assets；storage.js 負責 project state normalization、libraries、bundle/readProject 等資料邊界。這幾層責任不同，不應合併成單一 Project class。

本輪完整讀取 Humanoit src/clothing/workspace.js 後，確認 clothingWorkspace(ctx) 是 active editor 的 garment-runtime owner：它用 closure-private records Map<itemId,{item,instance}> 保存 createLayer 建立的 fitted/loose/tailored runtime；project snapshots 和 undo records 不持有這些 runtime objects。update() 依 wardrobe identity/type 清除已刪除或替換的 runtime，按 body-to-outer layer order 更新 instances，維護 layer colliders；clear() 會 cancel garment bake、rest queue、gesture、animation frame，detach preview，並逐一 dispose instances。Hide/visibility change 走 stopInteraction()；trimHidden() 只會在特定條件下淘汰 stateless/reconstructible stretch-fit meshes，保留 solved drape、damage tests、pins 和 active interactions。

contactLayer(id) 是給 Dynamics contact builder 的窄介面，不等同取得任意 garment object：若 layer 不存在、publication 進行中或 moving preview 正在使用已解碼 frame，直接回傳 undefined；否則檢查 layer.contactCurrent 與目前 item，再按 motionActive 切換 committed/draft damage session，最後才把 layer 提供給 prepareContacts。因此 live editor 能讀取 draft tear/grip coverage；committed publication、review、library fit 和 motion committedTools 則傳 layerFor=undefined，只使用 committed damageBake。這是兩種不同的 source-of-truth policy，不可在 native implementation 合併。

committed(fn) 對 save/review/export 類操作會暫時 detach live garment instances，使用 committedBody(ctx) 重建 authored/committed body frame 和 garment layers，無論同步成功或 exception/Promise settle 都 restore 原始 runtime records；這保留 live pins、draft damage、solver buffers。workspace.js 也把 movingDepth、previewSurface、animateGrip、onFrame 分開處理：純 garment pull 可只更新 garment mesh；具 pressure/contact 的活動層會強制完整 stack/body pressure update。這些是 state ownership / scheduling predicates，不是 mesh solver 的幾何數學。

 
Motion controller 是由 active Editor runtime 持有、但不應併入 garment workspace 的 state domain。已完整讀取 src/app/editor.js（1,079 lines）以及 preview-toolbar.js、settings/session.js、projects.js、parts.js、foot-tests.js、automation/controls.js、dialogs.js、shell.js。Editor 在 clothing workspace/dynamics 後建立 motionPlayback(ctx)，project setup/switch 依 restore、engine、tab 和 dynamic state 決定 stop/park/resume；project workspace 另外管理 document/origin/history/tab，並不序列化 player/worker runtime。Keyboard Space/Escape 由 shell/dialog event adapters 路由到 toolbar/motion commands；foot tests 與 Sitting 有獨立 clip UI；Assistant review 有獨立 safety gate/token/frame set。這些文件均已核對 pinned blob SHA 並提升 inventory。完整 source branch/lifetime 與 face/depth/prompt/voice paths 見 [BODY_RIG_POSE_DYNAMICS.md §§17.8.11–17.8.12](BODY_RIG_POSE_DYNAMICS.md)；hair solver/export/player 另見 [HAIR_CLOTHING_AUDIT.md §16.4](HAIR_CLOTHING_AUDIT.md)。

### 18.4 Autosave / recovery 是獨立的狀態機，而且與 Assistant 權限耦合

project-autosave.js 的 queueSave() 只接受具備 .humanoit file、version、folderId，且 active origin 未變、store connected、assistant paired/linked/control/files 權限成立的 ticket。它會先 fingerprint 當前 state 並要求 recovery.ensure(signature)，再排入 pending ticket。schedule/run 管理 deadline、cancel、snapshot、pack、commit 和 failure state。

已確認的時間規則：
- 最早不會早於 queue request 後 3 秒；
- 同一 origin 的完成後 cooldown 至少 10 秒；
- pending batch 最長等待 20 秒，達上限後 sealed snapshot 可先提交，較新的 edit 保留為下一批；
- busy（loading、drag pending、hair preview、compare、clothing draft/baking、dialog、assistant 未 paired 等）時以 500 ms 後再試；
- file/version/folder/origin/authorization 不一致、abort、state fingerprint 不一致時取消，不可把 stale snapshot 寫入目前檔案。

這不是「無條件自動保存」：source 將 autosave queue 與 Assistant pairing/permissions 結合。若 Numanoit 不重建相同 Assistant feature，不應照搬此 dependency；若要保留 autosave，必須重新定義自己的 ticket validity、busy policy、durability、failure recovery 與跨 process conflict contract。

project-recovery.js 是另一條 user-selected legacy rig recovery path：只有使用者選擇 sibling project 才讀 archive；先驗證 rig signature、identity 與附件 SHA-256，並在所有驗證通過後才加入 attachments。assistant-recovery.js 則是另一種 per-tab recovery store：存在獨立 IndexedDB store，以 session/history identity、revision/signature 管理；它不是 project autosave archive，也不是一般 project file。三種機制須分開分類：project autosave、user-directed legacy recovery、Assistant per-tab recovery。

### 18.5 .humanoit archive 與 schema：ZIP container 不是 project state schema

storage.js 的 projectFiles()/bundle()/readProject() 顯示 .humanoit 是 ZIP container，核心內容包括 project.json、可選的 faces.json / lips.json / wardrobe.json、assets/<sha256> 和 thumbnail.jpg。attachments 以 SHA-256 ID 驗證；reader 驗證檔名、entry 數、展開總量、附件完整性與 project budget，並可讀 legacy JSON input。storage.js 同時負責很多 libraries/normalization/migration，故其 735-line scope 不能只視為一個 archive codec。

project-file.js 另提供檔名、大小、GLB header、archive entry 等 validation；project-recovery.js 和 services/projects.mjs 也會讀 ZIP。project-zip-worker.js 將 zipSync 移入 Worker，並以 transferable ArrayBuffer 傳輸結果。Humanoit source 使用 fflate ZIP level 1；這屬其 legacy project format，**不能移植為 Numanoit runtime codec**，也不能因 Numanoit no-compression policy 而假設 Humanoit project file 本身是 raw data。

此外至少要區分以下不同格式／資料通路：

- .humanoit：ZIP project container + JSON documents + content-addressed assets。
- src/state/binary.js：Epic Creator body/face binary state，little-endian，固定 magic/version/model/template dimensions；Reader/Writer class 其實只包 offset/DataView/capacity。它與 .humanoit ZIP 是不同層級，不能把它當成 ZIP entry schema。
- src/state/source.js：按 fingerprint 載入原始 preset source，可能對 gzip bytes 做 gunzip；這與 project ZIP 解包不同。
- src/posing/skin.js：另有 shape-dependent skin table loader/data dependency；不能因 Reader/Writer 的 binary contract已可讀就當成 model-data redistribution 已獲授權。
- HAI1–HAI5、FRMA、FMR1、GLB/OBJ 等又各有獨立 reader/writer；仍須逐項追 manifest、producer、consumer、migration、license。

### 18.6 三種 ProjectStore backend 與實際 OS boundary

目前 source 至少有三種 project backend；介面相似，不代表實作機制相同。

| Backend | source implementation | 已確認責任 | native 下沉方向／待核實 |
|---|---|---|---|
| Browser directory | platform/web/project-store.js、projects.js、handles.js | showDirectoryPicker、IndexedDB 保存 FileSystemDirectoryHandle、navigator.locks、permission reauthorization、File System Access API | 將 directory handle/session object 拆成明確 folder identity、permission/session state、open/read/write ops；Win32 backend 不照搬 browser permission semantics |
| Browser Companion | companion-projects.js、companion.js | 對已配對 Companion 發 project requests；僅使用者配置 Companion Projects folder 時可用；共享 project store 介面 | 另列為 OPTIONAL remote adapter；協定、pairing/auth、disconnect/cancel 必須先分類，不能混進 local file kernel |
| Local development service | services/projects.mjs | 僅接受 loopback/local origin；檢查 path/name；O_NOFOLLOW/O_NONBLOCK 開檔；metadata/version conflict；temporary file、lock、rename/atomic create；Windows rename busy 時 retry | Win32 file API 對應必須逐項對照 CreateFile flags/share modes/reparse-point protection/lock/replace semantics；不可把 POSIX O_NOFOLLOW/rename 行為直接假定等價 |

Browser projects adapter 會用 Web Crypto SHA-256 對 project bytes 做 fingerprint，採用 createWritable({mode:'exclusive'})，先 stage/verify，然後 close，再回讀確認內容。project-store.js 的 navigator.locks 是跨 tab write serialization；它不等於 Companion 或 local service 的 file lock。

services/projects.mjs 的 revision 以 filesystem metadata stamp 加 SHA-256 revision bookkeeping 檢測外部 edits；保存時先以 exclusive temp file 寫入，再在 expected version 存在時取得 per-file lock、重新檢查 revision、rename 覆蓋；新檔使用 link 避免覆蓋既有名稱。Windows rename 遭 EPERM/EACCES/EBUSY 時按有限次數重試。這是 Node/Vite local dev service 的實際策略，不是已證實的 Win32 kernel implementation；要移植需另外查 Windows filesystem semantics、reparse points、share modes、durability/flush、atomic replacement、cross-process locking。

### 18.7 去物件化對照：只把 wrapper 還原為資料與生命週期

| Humanoit wrapper / object | 實際隱藏內容 | 候選的 explicit native representation（尚非凍結 API） |
|---|---|---|
| editor ctx | project state、UI state、engine cache、renderer refs、history、async task、callbacks 混在同一 aggregate | 分離 editor_document、editor_selection、workspace_session、engine_workspace、renderer_resources、async_job_table |
| bindRuntime(ctx) / closure cache | loaded engine promise、base files、asset identity、blend plan、LRU cache | 明確 engine_cache records、asset table、key/index、load state/error；將 asynchronous loading 留給 platform scheduler |
| projectWorkspace(ctx) | active + parked state、origin、history、selection、autosave hooks | workspace array + active_index；每個 workspace 保存 document/history/origin metadata；active renderer 資源獨立 |
| ctx.edit / remember / travel | gesture lifecycle、checkpoint、preview、commit/abort、undo/redo | transaction_begin/update/commit/abort；snapshot/delta pool；explicit undo cursor |
| projectAutosave closure | pending/sealed ticket、timer、weakmap failure/last completion、abort controller | fixed ticket records + monotonic deadlines + cancellation tokens + revision/fingerprint state |
| projectStore adapter | browser/Companion/local IO dispatch、permission、conflict/version | platform-neutral project ops contract + Win32-specific file handle implementation；adapter 僅在必要處 dispatch |
| Reader / Writer class | byte span、cursor、bounds checks、fixed buffer | reader_cursor {data,size,offset}; writer_cursor {data,capacity,offset}; bounded scalar read/write procedures |
| Three.js scene objects | camera/material/geometry/renderer/controls/resource lifetimes | CPU geometry arrays + explicit render packets/resource IDs + D3D11 resource owner/pass state |

這張表是去物件化候選映射，不代表已確認 C ABI、memory layout、threading contract 或 native renderer design。尤其不能將 JavaScript Promise、WeakMap、DOM event、FileSystemHandle、Three.js object 逐一照名字翻成 C struct；先定義真正需要保存的狀態與操作，再決定是否需要 ID/index/resource table。

### 18.8 相關 tests 與 coverage 邊界

本輪確認存在以下 test files，並閱讀了部分內容／測試名稱：
- tests/app/projects.test.mjs：local projects service、revision conflict、stale tab、symlink/path、GLB create 等。
- tests/app/project-autosave.test.mjs：autosave/recovery transaction、deadline、abort、conflict、duplicated tab。
- tests/app/legacy-project.test.mjs：legacy rig migration、identity recovery、embedded attachments。
- tests/app/project-size.test.mjs：ZIP project budget、attachment SHA、Worker transferable archive。
- tests/platform/project-store.test.mjs、tests/platform/web.test.mjs：browser folder/Companion adapter、permission、file conflict、static allowlist。
- tests/companion/projects.test.mjs：Companion projects service configuration/auth/path boundary。
- tests/state/binary.test.mjs：Creator body/face binary round-trip/version/truncation/malformed data。
- tests/platform/start-editor.test.mjs：local editor port/worker serve boundary。
- tests/character-runtime/project-migration.test.mjs：private compatibility migration and verified records。
- 本輪另完整讀取但未執行 tests/app/committed-body.test.mjs、tests/clothing/contact.test.mjs 與 tests/clothing/stocking-session.test.mjs；分別覆蓋 committed-body immutability、garment contact/recovery/patches、draft damage/session publish/restore 與 grip release。它們是跨 editor/workspace/contact 的 regression assertions，不代表 workspace 全部 lifecycle 已測試。

以上是 test-source inspection，不是執行結果；部分 tests 會讀取 Humanoit local/private Epic assets。不得把它們當作 Numanoit 可攜 fixtures，也未執行任何 test。Numanoit 應使用自己生成的 synthetic project bytes、synthetic attachments、fault-injected IO backend、independent SHA/round-trip/conflict oracles。

### 18.9 本節結論與尚未閉合項目

- 本輪已把 Editor state/gesture、workspace/history、autosave/recovery、project schema、browser/Companion/local backend、Creator binary cursor 分出不同責任層。
- 這些 source 顯示 Humanoit 的大量「物件導向封裝」其實是 closure/context 聚合、adapter objects 和 resource wrappers；真正數值資料多數已是 plain object/typed arrays。Native rewrite 的核心是顯式 state ownership、job lifetime、transaction boundaries、file-system semantics，而不是機械式把 class 改成 struct。
- App/Workspace/Project lifecycle 目前只能標 PARTIAL：尚未逐一追完所有 UI event callers、命令註冊與 dispatch、MCP permission transitions、project switching races、all settings/preferences, every storage writer/reader/migration, every asset producer/consumer、all worker/service edges、all tests。
- SD-0 3,097 entries 的內容分類仍未完成；Hair/Clothing 完整流程亦未閉合；global gate 仍未通過。任何 Numanoit production implementation 繼續禁止。

Pinned source links:
- [start.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/start.js)
- [editor.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/editor.js)
- [runtime.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/runtime.js)
- [models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [projects.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/projects.js)
- [snapshots.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/snapshots.js)
- [reset.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/reset.js)
- [project-autosave.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-autosave.js)
- [project-recovery.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-recovery.js)
- [assistant-recovery.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/assistant-recovery.js)
- [storage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [legacy-project.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/legacy-project.js)
- [project-file.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [web project-store.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/project-store.js)
- [web projects.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/projects.js)
- [Companion projects adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/companion-projects.js)
- [local projects service](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/projects.mjs)
- [automation session](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/automation/session.js)
- [automation files](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/automation/files.js)
- [Creator binary state](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [Creator source fingerprint](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/source.js)
