# Humanoit → Numanoit 功能範圍取捨建議

文件狀態：**Option B 已由使用者於 2026-12-28 核准。** Hair grooming 與 Clothing pattern/sewing 明確保留為長期必要核心功能，但排在第一個可驗證 body/editor milestone 之後。本文件不把 deferred feature 視為已移植。

查核基準：
- Humanoit source：main，commit b802c2a8429c640fa871c23e3491e76a5778f9f4（Humanoit 1.4.0）。
- Numanoit 工作規則：本 repository main branch 的 WORKING_RULES.txt 與 docs/WORK_PROMPT.txt。
- 原始功能依據：Humanoit README、docs/editor.md、docs/packages.md、docs/companion.md、docs/browser-and-mcp.md、LICENSES.md，以及下列 source modules。

## 1. 先決定要移植的是哪一種產品

Humanoit README 將產品定位明確描述為三種創作工作流：

1. **Body / Face**：角色身體與臉部形體編輯。
2. **Hair**：個別髮束／lock 的 grooming、修剪、染色、造型與輸出。
3. **Clothing**：2D garment patterns、panel sewing、fit、cloth draping／simulation。

README 也將 Humanoit 定位為可 shape、dress and animate 3D characters 的 editor。因此，若 Numanoit 完全刪除 Hair 或 Clothing authoring，就不再是完整保留 Humanoit 的三大創作工作流；這可以是合理的產品決策，但應明確稱為縮減版 character editor，而不是 full feature port。

建議把下列兩件事分開決定：

- **產品核心是否保留**：Body/Face、Hair grooming、Pattern/Sewing、Rig/Animation。
- **周邊服務是否保留**：browser hosting、Companion、MCP、AI providers、voice、MediaPipe、anatomy studies、developer labs。

後者大多可獨立拿掉，不必讓其阻擋核心 native editor。

## 2. 原始碼規模與模組邊界

依 Humanoit 1.4.0 recursive tree，以目錄前綴統計的檔案／tree entries 數量如下。這是檔案數量，不是 LOC、複雜度或需要逐檔移植的數量。

| 原始目錄 | entries | 功能 |
|---|---:|---|
| src/app | 294 | Editor、panels、commands、project/storage、export、dialogs、optional labs |
| src/studio | 56 | Three.js stage、figure assembly、materials、lighting、rendering |
| src/hair-studio | 134 | Hair authoring、strand locks、brush、fit、import/export、preview、solver adapters |
| src/clothing | 174 | Garment patterns、drafting、sewing、drape、fit、surface、materials、cloth adapters |
| src/rig | 31 | Skeleton、skin、morph、optimization、animation/GLB export |
| src/posing | 21 | IK、pose、contact、support locks、deformation |
| src/motion | 48 | Animation clips、retarget、performance、voice、prompted motion、preview |
| src/platform | 40 | Browser/native host abstraction、project file、package/library、Companion |
| src/automation | 51 | Editor command schemas、tool catalog、MCP-facing application commands |
| services | 88 | Node services、package downloads、converters、cloud/provider、solver adapters |
| mcp | 5 | MCP server、bridge、discovery、paired editor |
| tests | 770 | JS test and fixture tree entries |

特別注意：
- src/studio/stage.js 建立 THREE.WebGLRenderer、OrbitControls，並使用 requestAnimationFrame；src/studio/figure.js 組裝 body、hair、portrait、wardrobe、skirt、skin、garment 等眾多 feature components。
- 多個 ShaderMaterial 的 vertexShader／fragmentShader 直接嵌在 JavaScript modules，而不是獨立 GLSL files。Native 移植需按 material/pass 將 GLSL logic 重寫為 HLSL SM5.0，不能只將 renderer constructor 換掉。
- tests/ 的 770 entries 不是 770 項都要照搬成 C tests。應保留對被選功能的資料／數值／格式 invariants，建立 C unit tests 與 golden fixtures；Browser/UI/Companion 測試則不屬於 native core。
- 這些數字用於界定研究範圍，不等於 1,500 個 source files 全都屬於 runtime。研究、QA、docs、assets、build scripts、private packages 均混在 repository tree 內。

## 3. 建議功能分級

### A. 不需要移植到 native app 的 Web／網站功能

| 功能 | Source / evidence | 建議 | 刪除影響 |
|---|---|---|---|
| HTML landing page、browser launch、web hosting、static build/deploy | index.html、editor.html、src/start.js、vite.config.js、deploy/、services/web-* | **不移植** | 不影響 Win32 desktop editor；不再支援瀏覽器開啟 |
| DOM、CSS layout、browser permission、Origin、CORS、service worker、Web Locks | src/app/ui.js、src/platform/web/*、src/platform/web/worker.js | **以 Win32 原生 UI／message loop 取代** | UI 必須重寫；不保留 browser security/permission model |
| IndexedDB browser folder handles | src/platform/web/handles.js | **不移植** | 這是瀏覽器記住 directory handle 的機制，Win32 使用者選擇資料夾與 filesystem path 即可 |
| Browser localStorage | src/main.js、src/app/preferences.js、src/app/storage.js | **不移植 API** | 將必要設定存入 versioned settings file；不可因此刪除使用者設定或專案保存 |
| Browser project picker/File System Access API | src/platform/web/projects.js | **改用 COM IFileOpenDialog/IFileSaveDialog + Win32 file I/O** | 功能保留，Web API 不保留 |
| Vite/Rollup/esbuild/HMR/Playwright browser launch | package.json、vite.config.js、scripts/qa | **不進 runtime** | 改由 Makefile/GCC、C tests、native runtime tests；browser test harness 不搬入 |
| Donation/coffee/payment-return/web marketing | README、src/start.js、Vite coffee middleware | **不移植** | 不影響 character authoring |

此分類不是「整個 storage 不用移植」。Browser handle storage 可以刪除，但 project files、recent-project information、autosave/recovery、asset storage 與 project validation 必須另行設計。

### B. 建議第一階段排除的外部服務及 AI 功能

| 功能 | Source / evidence | 建議 | 原因／功能損失 |
|---|---|---|---|
| Companion installer、loopback HTTP server、package service、local runtime setup | companion/、services/package-service.mjs、src/platform/companion.js | **第一階段不移植** | 可減少本機 server、installer、update、auth、process lifecycle、Node/Python dependencies；失去遠端/本機服務代理與 package setup UI |
| MCP server、WebSocket bridge、assistant tool catalog | mcp/、src/automation/、src/platform/web/companion.js | **不移植，列為獨立 future extension** | MCP 不是角色編輯功能；保留它需另寫 C JSON-RPC/MCP transport、authorization、tool schemas、session state 與 threat model |
| AI Wizard、prompt graph、image review、automated outfit/head fitting | src/wizard/、src/automation/wizard.js、services/wizard.mjs、docs/browser-and-mcp.md | **不移植** | 依賴 MCP、Companion、cloud image/scan providers、project permission 與 review workflow；不是本機幾何編輯器的必要條件 |
| Nano Banana / Meshy / Tripo image-to-3D、cloud prompts、API-key manager | services/gcloud.mjs、services/wizard.mjs、src/app/api-keys.js、docs/companion.md | **不移植** | 會將 prompts/images 送到外部 provider、涉及帳號與費用；D3D11 不會替代雲端推論 |
| Prompted motion provider | src/motion/prompted.js、services/motion-prompt.mjs | **不移植** | 本質是 local provider adapter；可以用 GLB animation import 取代輸入形式，但不能稱為本機 prompt-to-motion parity |
| Voice/audio-to-face animation | src/motion/voice.js、services/speech.mjs、docs/companion.md | **不移植** | 依賴 MetaHuman speech model、mapping、Python environment 和 publisher terms；對普通 pose/animation editor 非必要 |
| SAFE-Hair portrait-to-3D generation | src/hair-studio/、services/safe-hair*.mjs、docs/companion.md | **不移植** | LICENSES.md 明載目前 model/reference data combination 僅供 internal noncommercial research；不得將該 model/data 或 derived template 放進公開 Numanoit distribution |
| Beard/face photo analysis | LICENSES.md Optional local beard analysis、skills/humanoit-hair | **不移植** | 需要 user-supplied checkpoint、Python detector、模型權利審核，與基本 hair grooming 無直接依賴 |

不移植以上服務，不代表不支援一般本機匯入。使用者仍可透過 Open/Import 選擇已有權利的 GLB/OBJ、影像或 project files；只是程式不替使用者呼叫第三方雲端生成服務。

### C. 建議保留基本功能，但可延後高成本子功能

| 子系統 | 必須保留的最低能力（若要維持 Humanoit 核心定位） | 可延後／排除的子功能 | 損失 |
|---|---|---|---|
| Body/Face | 基本 shape parameters、mesh deformation、face controls、viewport picking、project persistence | MediaPipe auto-detect、photo landmark inference、深層 tissue/skin research、非必要 face studies | 失去自動影像定位／分析，但仍可手動編輯形體 |
| Hair | Hair geometry、hair asset import、groom data model、basic lock/strand edit 與可見渲染（若保留第二個核心工作流） | SAFE-Hair photo generation、AnyHair mesh-to-groom worker、advanced dynamics/contact/flow simulation、Anime hair preview | 可以編輯/載入一般髮型，但不具備完整 photo-to-groom、mesh-to-groom 或 dynamic strand parity |
| Clothing | Garment mesh/outfit model、basic material/fit、至少明確決定是否保留 2D pattern/sewing | NeDO learned update、advanced cloth simulation、CUDA graph network、tear/damage package、私人 textile materials | 只保留靜態服裝時，失去布料自然下垂與接觸折皺；只保留 pattern/sewing 時，失去完整 drape preview |
| Pose/Rig | 明確的 transform convention、skeleton/skin data、至少 static pose 或 GLB rig import（依選定目標） | Advanced IK/support locks、contact inspector、motion retargeting、多 body pose transfer | 失去高階 pose solving 和動畫跨角色轉移 |
| Animation | 若要保留「animate characters」定位，需骨架、skin weights、clip playback 與 GLB animation export | Voice、prompted motion、video face capture、Footsie biomechanics clips | 失去 AI/voice motion source，不影響一般 skeletal clips |
| Renderer | D3D11.1 viewport、materials、texture、shadow/depth、camera、mesh upload、picking | Anime pipeline、研究用 fiber/skin inspectors、特殊 close-up optics、非必要 post-processing | 可能失去 Anime / advanced visual studies；Full realistic baseline 仍可保留 |
| Import/export | GLB 2.0 / OBJ 的 selected subset、明確錯誤回報、round-trip tests | FBX full support、game-ready optimized output、face curves bundles、assembly archive、advanced map bundles | 降低與專業 DCC/game-engine workflow 的互通範圍 |
| Measurements | 基本 bounding/scale/必要尺寸輸出 | 完整手指/足部/skin/pressure/contact CSV、advanced anatomy reports | 失去研究／量測型報表，不影響基本幾何編輯 |

Hair 与 Clothing 都是 Humanoit 的核心工作流，將整個子系統刪除屬於產品範圍改變，不是單純依賴清理。若暫時不做，建議保留清楚的 data format boundary，之後才不會迫使重寫 project schema。

### D. 可以直接視為開發／研究工具，而不必成為產品功能

- docs 中的 Calf mechanics、Footsie study、lower-leg anatomy inspector、BodyParts3D atlas viewer、arch lab、face fidelity study、research scans、fit comparison studies。
- scripts/ 下的 private package conversion、anatomy preprocessing、asset baking、precision research、release deployment、provider QA。
- browser-only debug panels、MCP guides、browser reconnection/recovery UI。
- QA test runner 的 Node.js/Playwright implementation。

建議只移植其背後真正用於核心產品的演算法與 regression invariants；不要把研究用 UI、研究資料集、私有量測資料及外部 Python workflow 全部搬入 Numanoit。研究型內容若將來變成正式產品功能，應另立功能與 license gate。

## 4. 依賴套件的實際移除條件

此表不是「看到套件就刪」。每個刪除都依賴功能範圍選擇；若保留其 consumer，應另找純 C/Win32 實作或自行移植演算法。

| 依賴 | 已核實的 source use | 可否不移植 | 條件／替代 |
|---|---|---|---|
| three | src/studio/stage.js、figure.js 及全域 geometry/render code | 不保留 JS library | 必須用 C data model + D3D11 renderer 重寫其責任 |
| three-mesh-bvh | src/head/picking.js、src/posing/inspect-contact.js、src/conform/scan-error.js、src/extremities/finger-nail-overlap.js 等 | 不可直接刪除而仍宣稱同等 picking/contact | 以 C BVH build/refit/query 取代；若初版僅小 mesh，可先用 brute-force reference，但大型 mesh/重複查詢效能與功能需重新驗證 |
| meshoptimizer | src/rig/optimize.js（game output）、src/conform/scan.js（scan reduction）、src/clothing/preview-patches.js（garment patch simplification） | 可以延後 | 初版不做 scan decimation、game-ready simplification 或需此演算法的 patch reduction；否則要選純 C implementation 或實作 C simplifier 並建立數值 regression |
| @mediapipe/tasks-vision | src/app/auto-align/detect.js、src/app/performance-detector.js | 可以不移植 | 不做 face/pose landmark auto-detection 和 video face performance tracking；可保留手動 references/landmark editing |
| react / react-dom / scheduler | src/wizard/*.jsx、src/app/nixie/picker.jsx；scheduler 為 react-dom dependency | 可以不移植 | 不移植 AI Wizard；NixieFX picker 用 Win32 color dialog 或自有 native widget 取代 |
| lucide-react | Wizard JSX icons | 可以不移植 | 不移植 Wizard；若要保留少數 icon，改為核准 SVG/bitmap/native drawing |
| lucide | src/app/ui.js、src/clothing/draft.js 等 UI icon creation | 可不用此 package | 需建立 Win32/Direct2D owner-draw icon resources；不能把 UI glyph 全部忽略 |
| clsx / tailwind-merge | src/app/nixie/vfx-editor/lib/utils.ts | 可以不移植 | 隨 React/NixieFX VFX picker UI 一併排除 |
| fflate | src/app/storage.js、src/platform/project-file.js：.humanoit ZIP bundle read/write | 不可只因不做 Browser UI 就刪除 | 若保留 .humanoit project import，需要純 C ZIP/DEFLATE reader；若也保留舊格式 writer，還需 writer/CRC/compatible compression tests |
| pako | services/character-tools/archive.mjs，Companion archive format | 可以不移植 | 不保留 Companion/Node archive service |
| acorn | src/platform/table.js，將 generated JavaScript literal tables parse 為資料 | 可不保留 parser | 把資料表轉為 JSON 或明確 binary schema；禁止 native runtime 執行任意 JavaScript |
| zod | src/automation/* protocol/MCP schemas，亦用於 src/content/accessories.js package validation | 不應直接把 schema checks 刪除 | 不保留 MCP 時可自行用 C validators；若保留 accessory package import，仍需 C schema/size/path validation |
| @modelcontextprotocol/sdk / ws | mcp/server.mjs、mcp/bridge.mjs、Companion paired WebSocket | 可以不移植 | 不支援 MCP/assistant automation |
| aws4fetch | deploy/bucket.mjs object storage deployment | 可以不移植 | 不做 Humanoit web deployment；native app 不需要 |
| vite / rollup / esbuild | Web build pipeline | 不移植 | UCRT64 GCC/Makefile + HLSL offline compiler |
| playwright-core | browser QA | 不進 native runtime | 用 C test harness、Win32 integration tests、實機手動驗收 |
| @fontsource 6 packages | Web typography | 可以不完全移植 | DirectWrite 用 Windows installed fonts；要確保畫面一致才另行核對/封裝具再散布權的 fonts |

關鍵區分：
- fflate 與 three-mesh-bvh 對核心資料／幾何功能有實際依賴，不是 browser framework；保留相應功能時需要 native replacement。
- pako、MCP SDK、ws、aws4fetch 是 Companion/deployment 邊界的依賴，刪掉相應服務後不需要 native replacement。
- zod 不能一概因為 MCP 被刪除而刪除，因為 accessories package validation 也使用它。
- meshoptimizer 可以按 feature gates 延後，而非先把它列為整個 editor 都不可少的 runtime dependency。

## 5. 三種可供選擇的產品範圍

### Option A — Humanoit 核心工作流全保留（長期目標）

保留 Body/Face、Hair grooming、Clothing pattern/sewing、cloth drape、Pose/Rig/Animation、GLB/OBJ、project save/load。刪除 Browser hosting、Companion/MCP、AI cloud/voice/Wizard、SAFE-Hair、MediaPipe inference、anatomy research UI 與 developer-only pages。

優點：仍保留 Humanoit README 的三種核心創作工作流與動畫定位。

代價：Three.js/GLSL material rewrite、髮絲資料／渲染、pattern/sewing、cloth solver、rig/animation、project migration 都需要原生重做；NeDO/Python/WASM 不得作為核心 runtime 依賴。這是最大的可行 scope，並非第一個 native milestone。

### Option B — 已核准：分階段保留核心，先做可用的 native character editor

第一個可用 milestone：
- Win32 shell + D3D11.1 renderer + camera/picking。
- Body/Face 基礎形體與參數編輯。
- 基本 project save/load、GLB/OBJ import/export。
- 能載入與展示授權的 static hair/garment assets，提供基本 placement/material。
- Basic static pose，必要時先匯入既有 GLB rig/animation，不先承諾完整 rig authoring。

後續 feature slices（均保留為產品核心／核准 roadmap，不是 optional deletion）：
1. Hair grooming：先 static lock/strand geometry、groom data、brush/selection/edit operations，再做動態與高階渲染。
2. Clothing pattern/sewing：先 2D pattern、panel、seam graph、sewing constraints，再做 fit、surface contact 與 drape。
3. Native C cloth simulation：先 CPU reference，再選擇性將經測試的 pass 移到 D3D11.1 compute。
4. Rigging/animation editor、IK、contact、advanced skin/facial deformation。
5. Advanced export、measurements、game-ready optimization。

第一 milestone 暫時不提供 strand-level hair grooming authoring、pattern/sewing editing、live cloth drape、full animation/rig authoring；這些明確排定在後續 phase，不能因此把 Hair 或 Clothing 從長期產品核心刪除。

優點：先驗證平台、renderer、data model、project persistence 與 standalone packaging，降低同時移植多個複雜 solver 的風險；仍有回到 Option A 的路徑。

### Option C — 縮減版 Character Shape Editor

保留 Body/Face shaping、viewport/material、project file、GLB/OBJ、static pose；Hair/Clothing 僅載入 static meshes，不開放 strand grooming、pattern/sewing 或 cloth simulation；不做 Rig/Animation authoring。

優點：最少的 native feature surface，最適合作為小型離線模型編輯器。

代價：實際上放棄 Humanoit 三大工作流中的 Hair/Clothing authoring 和 animate 定位；產品差異大，不能宣稱完整 Humanoit port。

## 6. 另外三項必須單獨決策的格式與資產問題

### 6.1 Project compatibility

Humanoit 專案的 ZIP bundle 並非單一 JSON：目前讀寫包含 project.json、可選 faces.json、lips.json、wardrobe.json、thumbnail.jpg，以及以 SHA-256 命名的 assets。Project library（IndexedDB）與使用者選定的 Projects folder 是兩個不同儲存層。Source 還保留 .humanoit、.ultrahuman、.forma legacy extensions。

可選方案：

- **P-A Full compatibility**：讀寫當前 .humanoit，並維持 legacy migration。成本最高，因為要同步大量 project fields、attachments、presets、rig、hair、wardrobe、migrations 與 asset checks。
- **P-B Recommended**：先做 .humanoit read-only importer，將支援的欄位映射到 versioned Numanoit native project format；新 project 只寫 Numanoit format。未知／unsupported fields 明確報告，禁止靜默丟失。
- **P-C No Humanoit project support**：只讀 GLB/OBJ，自己建立新專案格式。成本最低，但舊 Humanoit project 的 editable settings、groom、wardrobe 與 history 不會保留。

### 6.2 Character/model assets

Humanoit README 的 local preview 首次需要約 83 MB character data；docs/local-setup.md 說明其來源包含 MetaHuman/Epic data，需在顯示 publisher terms 並同意後另行下載。LICENSES.md 明示 MIT grant 不涵蓋大多數 models/data/artwork/media。

建議：
- 不把 Humanoit checkout 裡的 public/、Addons/ 或 private preview 當作可直接複製的素材庫。
- 開發初期用自製 synthetic meshes、procedural geometry、測試 textures。
- 產品使用時由使用者選擇合法取得的 GLB/OBJ/texture/model package；如需 managed installer，另做只下載明確授權 package 的 optional module。
- 沒有 base character asset，就不能宣稱完成預設角色畫面或 visual parity。

### 6.3 Old project asset migration

若讀入舊 .humanoit，project.json 的參數值不保證在沒有相應 model/rig/material maps/attachments 時可還原原外觀。Importer 必須回報 missing asset IDs、unsupported rig versions、unknown materials、legacy migration status；不能只驗證 ZIP 成功解壓就宣稱 project compatible。

## 7. 已採用的執行策略

Option B 已核准。Hair grooming 與 Clothing pattern/sewing 是目標產品的必要核心，僅在實作順序上延後至第一個 body/editor milestone 後。這不是把 Option A 留作未知選項，也不是將 Hair／Clothing 降為 optional。

第一個 milestone 不建議做：
- Browser/website/Companion/MCP/AI Wizard/voice/cloud generation。
- SAFE-Hair portrait generation、MediaPipe inference。
- Footsie/BodyParts3D anatomy studies、advanced biomechanics/pressure inspectors。
- NeDO/Python/CUDA external runtime、advanced cloth solver、hair mesh-to-groom solver。
- Anime pipeline、game-ready mesh optimization、advanced material maps、FBX full support。

第一個 milestone 應保留：
- 原生 viewport/render core、基本 body/face shaping、camera/picking、project persistence、GLB/OBJ subset、可替換的 user-supplied assets。
- Data model 須先為 hair groom、garment pattern/sewing、rig/animation 留出可版本化的擴充邊界，即使第一個 milestone 尚未實作它們。

雖然上述兩項排在第一個 milestone 之後，資料模型從 Phase 0 起就必須為 groom/strand、pattern/panel/seam/sewing graph 和 versioned assets 留出明確擴充點；不得先建立只能容納 static meshes 的封閉格式，再把後續 grooming/sewing 當成事後外挂。

## 8. Source references (pinned Humanoit 1.4.0 snapshot)

- [README.md — three creative workflows](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/README.md)
- [docs/editor.md — body, face, hair, clothing, pose and export workflows](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/docs/editor.md)
- [docs/companion.md — execution boundaries and optional models/solvers](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/docs/companion.md)
- [docs/packages.md — package inventory and local requirements](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/docs/packages.md)
- [docs/browser-and-mcp.md — browser/Companion/MCP architecture](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/docs/browser-and-mcp.md)
- [LICENSES.md — code versus data/model/artwork grants](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/LICENSES.md)
- [src/studio/stage.js — WebGLRenderer/OrbitControls/frame loop](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/stage.js)
- [src/studio/figure.js — scene assembly](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/figure.js)
- [src/hair-studio/mesh-solve.js — AnyHair worker adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/mesh-solve.js)
- [src/clothing/cloth-host.js — optional solver backend selection](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-host.js)
- [src/rig/optimize.js — Meshopt simplification](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/rig/optimize.js)
- [src/conform/scan.js — scan reduction](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/conform/scan.js)
- [src/clothing/preview-patches.js — garment preview patch simplification](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/preview-patches.js)
- [src/app/auto-align/detect.js — MediaPipe detector](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/auto-align/detect.js)
- [src/app/performance-detector.js — face performance detector](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/performance-detector.js)
- [src/platform/project-file.js — project archive validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [src/app/storage.js — project schema/normalization/bundling](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [src/app/project-library.js — browser library records](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-library.js)
- [src/platform/table.js — Acorn literal-data parser](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/table.js)
- [src/content/accessories.js — Zod accessory validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/content/accessories.js)
- [src/wizard/Wizard.jsx — React AI wizard](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/wizard/Wizard.jsx)
- [src/app/nixie/picker.jsx — React NixieFX picker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/nixie/picker.jsx)
- [services/character-tools/archive.mjs — pako usage](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-tools/archive.mjs)
- [mcp/server.mjs — MCP SDK/Zod consumer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/mcp/server.mjs)

本文件中的 Option B 已由使用者選定。仍未決的獨立問題包括 .humanoit 相容層級、Momentum/Epic 首發 engine 選擇、MHR 資產取得與再散布、GLB/OBJ 支援子集、cloth/hair solver 範圍及 Rig/Animation parity；不得把 Option B 選擇誤讀為這些問題也已獲批准。
