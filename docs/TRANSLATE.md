# Humanoit → Numanoit 移植研究與初步規劃

文件狀態：**source audit 初稿完成；native design 尚待逐模組驗證；尚無 Numanoit runtime 實作或 build 證據。**

查核基準：
- Humanoit：azakhary/humanoit，main snapshot commit b802c2a8429c640fa871c23e3491e76a5778f9f4（Humanoit 1.4.0，2026-12-27）。
- D3D11.1 工程參考：einekuhmachtmuh/silk 的 native-d3d11-stable-0.0 branch，查核時 HEAD 為 40c08efaf926e120814f2e01ca3693ae4b16982b。
- 本文件描述已讀取的原始碼與檔案；不等於已完成完整逐行 source audit、license opinion、binary audit 或 native build。

## 1. 結論與移植邊界

Humanoit 不是單純 Three.js viewer。其主要功能包括角色建立與編輯、身體及臉部形狀、hair grooming、clothing/pattern/sewing、cloth preview／simulation、pose／rig／animation、材質與皮膚、project/library、GLB／OBJ 匯入匯出、照片與量測工具、package installation，以及 Companion／MCP automation。README 描述數種主要創作工作流，程式碼範圍遠超過 renderer。

因此，本案應採取 **native application reimplementation with behavioral/data compatibility**，而非逐檔逐行翻譯 JavaScript。目標是移植明確選定的功能契約、核心資料模型、幾何演算法與使用者可見行為；HTML／DOM／Three.js 內部 object graph 不應成為 Numanoit 的架構依賴。

### 1.1 固定目標

| 項目 | Numanoit 目標 |
|---|---|
| Runtime language | C11；runtime、工具與測試原則上均以 C 實作。不得以 C++ wrapper 將 C++ library 包成 C API。 |
| Window／UI | Win32 API；COM Common Item Dialog；必要時使用 Direct2D／DirectWrite／WIC。 |
| Renderer | Direct3D 11.1；最低 Feature Level 11_1；SM5.0（vs_5_0、ps_5_0、cs_5_0）。 |
| Build host | MSYS2 UCRT64 GCC／GNU Make；MSYS2 只作編譯環境，不是執行環境。 |
| Delivery | Windows PE executable + 明確列出的資產；禁止依賴 MSYS2／Cygwin runtime DLL。 |
| Rendering ownership | 單一 renderer owner thread 操作 immediate context；worker 僅做 CPU 工作。 |
| Data compatibility | 對 GLB 2.0（JSON 僅限標準 boundary）、OBJ 與已核實的 asset metadata 定義明確契約；`.humanoit` 僅是 legacy evidence，除非另行核准 offline converter，否則不讀寫。 |
| Scope control | 雲端、MCP、AI detection、髮型／布料外部 solver、publisher packages 分階段處理，不假裝是 D3D11 renderer 的一部分。 |

**D3D11.1 只替代圖形 API，不會替代 JavaScript engine、React、DOM、filesystem、ZIP、ML inference、HTTP、MCP、Node.js、Python 或外部工具。** 每一項都要分別處理。

### 1.2 必須修正的前提

1. **Three.js 不是唯一外部 library。** package.json 有 20 個 production dependencies 與 7 個 devDependencies；另有 repository 內的 WASM、Python scripts、Companion native tools、外部模型及內容 packages。
2. **不應移植所有 3,097 個 tree entries。** 該 tree 同時包含 source、QA scripts、研究工具、private/local content、models、fonts、docs、browser pages 與 optional backends。必須按功能與授權劃定 scope。
3. **不能把所有外部依賴都「改成 Win32」。** Win32 適合 window、input、filesystem、threads、HTTP、crypto、dialogs；幾何、compression、mesh optimization、ML inference 各有自己的演算法／library 問題。
4. **純 C 不等於所有第三方演算法都要從零發明。** 可使用有清楚 C API、授權與 runtime 相容性的 C library；但不能直接把 C++ upstream library 當成純 C dependency。
5. **不能以相同畫面作為唯一等價標準。** 數值、資料格式、project migration、rig／animation、geometry、interaction、材質、效能及錯誤處理須各有 acceptance gate。
6. **Humanoit 的 MIT code license 不涵蓋所有內容。** 必須逐項核對 models、textures、datasets、weights、font、WASM、第三方 source 與 derived assets。

## 2. 原始 repository 結構與功能切分

查核的 recursive Git tree 有 3,097 entries，GitHub tree response 未標示 truncated。主要目錄：

| 路徑 | 已確認用途 | Native 移植方向 |
|---|---|---|
| src/app/ | Editor workflow、project、UI、settings、export、photo、storage | Win32 application/controller、project services、UI widgets；移除 DOM 依賴 |
| src/studio/ | Three.js stage、figure、camera、materials、lighting、viewport | D3D11 renderer、scene graph／draw packets、camera、material |
| src/character/、src/body/、src/head/、src/epic/ | Body/head data、shape、morph、identity、anatomy、fit | C data model、mesh pipeline、morph／deformation algorithms |
| src/portrait/、src/skin/ | Eyes、lashes、makeup、skin、surface shading | Geometry／texture／material port；部分 rendering model 重寫 |
| src/hair-studio/、src/hair/ | Strand/groom authoring、hair preview、import/export、solver integration | C curve/groom data、CPU/GPU geometry and rendering；WASM solver 另行處理 |
| src/clothing/、src/wardrobe/、src/skirt/ | Garment patterns、seams、fit、fabric、knit、surface、cloth | C pattern/mesh/solver modules + D3D11 render |
| src/posing/、src/rig/、src/motion/ | Rig、skinning、IK、poses、animations、external FBX/GLB | C skeleton/animation formats、CPU deformation、GPU skinning |
| src/conform/、src/extremities/、src/math/ | Spatial fitting、BVH queries、mesh processing、math | C geometry/math/BVH modules |
| src/platform/ | Browser host abstraction、project files、package reader、Companion、browser filesystem | Win32 platform layer + file/data services |
| src/automation/、mcp/ | Tool schemas、editor session、MCP server/bridge | Initial scope excluded；不實作 native MCP/JSON-RPC command protocol 或 Winsock WebSocket bridge |
| services/、companion/ | Node HTTP service、package downloads、native subprocesses、provider APIs | Optional companion process or native service adapters; do not mix with renderer |
| scripts/、tests/ | Build/QA/research/import/fit/export/testing scripts | Keep only reproducible, rights-cleared tests and C tooling relevant to Numanoit |
| public/、skills/、docs/ | Models, images, fonts, WASM, guides, licenses, browser assets | Asset-by-asset license gate; never bulk-copy |

原始 entry points：
- index.html loads src/start.js.
- src/start.js selects editor/body/lab/face entrypoints, initializes browser locale/workspace and local/web package paths.
- src/app/editor.js is the principal editor application; its UI is largely imperative DOM rather than a single React application.
- src/studio/stage.js explicitly creates THREE.WebGLRenderer and OrbitControls.
- React is used in the wizard and NixieFX color-picker views, not as proof that the entire editor is React-based.

References: [README](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/README.md), [package.json](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/package.json), [index.html](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/index.html), [src/start.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/start.js), [src/app/editor.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/editor.js), [src/studio/stage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/stage.js), [src/studio/figure.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/figure.js).

## 3. NPM direct dependencies 與替代方案

以下版本取自查核 snapshot 的 package.json。直接 dependencies 為 20 個 production packages 與 7 個 devDependencies。另已解析 package-lock.json（lockfileVersion 3）：182 個 package instances、178 個不同 package 名稱；其中 21 個 package entries 標記為 production closure（20 個 direct production packages 加上 transitive scheduler），161 個 entries 標記為 development；53 個 entries 帶 optional 標記（與 dev 標記有重疊）。這是 lockfile dependency closure 計數，不代表 178 個 package 都是 Numanoit runtime dependency，也不代表每個 transitive package 的 consumer/call site 已完成歸屬。

### 3.1 Production dependencies

| Package / pinned version | 在 Humanoit 的用途與證據 | Numanoit 對應策略 | 初步判定 |
|---|---|---|---|
| three@0.181.2 | WebGL scene graph、geometry、materials、camera、renderer；src/studio/stage.js、figure.js | C scene／mesh／material data model + D3D11 draw pipeline。不要複製 Three.js object hierarchy | **必須重寫** |
| three-mesh-bvh@0.9.5 | BVH spatial queries、ray／triangle／nearest surface；例如 src/head/picking.js、src/posing/contact-pose.js、src/conform/scan-error.js | 自行實作 C BVH build/refit/traversal，保留 query semantics、tie-breaking、triangle identity 與 tolerance | **C port／重寫** |
| meshoptimizer@0.25.0 | Mesh simplification、vertex/index remap、patch reduction；例如 src/rig/optimize.js、src/conform/scan.js、src/clothing/preview-patches.js | 選定必要算法，以 C 實作或採用經確認具有純 C implementation／API 的替代 library；不得以原 C++ library 編譯後稱純 C | **需要算法級研究** |
| @mediapipe/tasks-vision@0.10.35 | FaceLandmarker／PoseLandmarker、segmentation、WASM runtime；src/app/auto-align/detect.js、src/app/performance-detector.js | D3D11 不會取代 inference。先把 Auto Align 與 video face performance tracking 標為 optional；手動 reference/face editing 可獨立存在。只有選定需要影像推論後才研究 native inference runtime／model format／license | **高風險／獨立工作流** |
| fflate@0.8.4 | .humanoit ZIP project、archive；另有 body/archive.js 直接使用 browser DecompressionStream('gzip') | 不在 Numanoit runtime 重建 ZIP/gzip。若核准 legacy conversion，獨立 offline script 呼叫使用者已安裝的 7-Zip 處理標準 ZIP；其後由 semantic converter 驗證／轉換 schema | **只供外部轉換** |
| pako@2.1.0 | Companion archive packing；services/character-tools/archive.mjs | 不 port pako，不加入任何 C compression dependency；若該 Companion workflow 日後保留，需獨立確認其 archive contract 並改由核准的外部 tool/converter 處理，否則列為 optional/excluded | **不納入核心** |
| acorn@8.19.2 | src/platform/table.js 解析 generated JS literal tables；明確避免 import/eval 未信任 JS | 將必要且不可推導的 table 轉為 fixed/versioned binary records；可推導 table 直接生成／重建；不在 runtime 解析 JSON 或 JS | **應消除 parser 與舊表格格式依賴** |
| zod@4.6.7 | src/automation/*-protocol.js、MCP tool schemas；另有 src/content/accessories.js 用於 accessory package validation | C validators + bounds/type/enum validators；即使移除 MCP，若保留 accessory package import 仍需 native schema validation；若兩者皆刪除才可移除相應 validator layer | **C validation layer** |
| react@19.2.7、react-dom@19.2.7 | Wizard React UI 與 NixieFX picker；例如 src/wizard/Wizard.jsx、src/app/nixie/picker.jsx | 原生 dialog／panel／widget state machine；不要移植 React runtime | **UI 重寫** |
| scheduler@0.27.0（transitive） | React runtime 的排程相依；不是 package.json direct dependency | 不單獨移植；新 C UI/event loop 不應依賴 React scheduler | **隨 React 移除** |
| lucide@^0.554.0 | Main UI icon components；src/app/ui.js | 採用可合法再散布的 SVG／資產，透過 WIC／Direct2D 或 owner-draw render；逐項檢查 license | **UI 資產替代** |
| lucide-react@1.18.0 | React wizard icons | 與上列合併，使用 native icon resources | **UI 資產替代** |
| @fontsource-variable/geist@5.3.1、@fontsource-variable/manrope@5.3.2、@fontsource/ibm-plex-mono@5.3.2、@fontsource/ibm-plex-sans@5.3.0、@fontsource/jetbrains-mono@5.3.0、@fontsource/michroma@5.3.0 | Web fonts／CSS presentation；以上為 lockfile resolved versions | 優先使用 DirectWrite 系統字體；需要相同字體才封裝核准可再散布的字型，附 OFL notices | **可選** |
| clsx@2.1.1 | Class-name utility；目前 source search 未確認具體 runtime import | native UI style 不需要；確認無 direct usage 後從新 project dependency list 排除 | **待 call-site 確認** |
| tailwind-merge@3.6.0 | CSS class conflict merge utility；目前 source search 未確認具體 runtime import | native UI 不採 Tailwind class model；排除 | **待 call-site 確認** |

### 3.2 Development／deployment dependencies

| Package / version | 已確認用途 | Numanoit 處理 |
|---|---|---|
| vite@7.3.8 | Web development server／bundler | 不進 native runtime；以 Makefile／GCC |
| rollup@4.70.2 | Web bundling | 不進 native runtime |
| esbuild@0.28.2 | JS/TSX build／bundle | 不進 native runtime |
| playwright-core@1.66.0 | Browser QA automation | Native acceptance 改 Win32 test harness／實機 test，不納入 EXE |
| @modelcontextprotocol/sdk@1.32.2 | Node MCP server／stdio protocol | MCP 為不在 initial product scope 的 optional integration；不移植 SDK 或 C JSON-RPC/MCP subset。日後若另行核准，只能是外部 protocol adapter，不得把 JSON 引入 native storage/internal messages。 |
| ws@8.23.2 | Node WebSocket bridge | 若保留 paired editor bridge，改 Winsock WebSocket client/server 或另定 local IPC；不能假設純 Win32 有 WebSocket high-level API |
| aws4fetch@1.0.20 | deploy/bucket.mjs release object-store request signing | deployment-only，排除 native app |

### 3.3 主要 transitive dependencies（package-lock）

這些不是 package.json 的 direct dependencies。它們是 lockfile 解析出的 dependency closure；下表只列較有架構影響的群組。它們不能因此被當成 Humanoit browser editor 的 direct runtime imports。

| Parent dependency | Transitive packages／lockfile evidence | Native implication |
|---|---|---|
| @modelcontextprotocol/sdk@1.32.2（dev） | @hono/node-server、hono、express、cors、express-rate-limit、jose、eventsource、eventsource-parser、pkce-challenge、raw-body、ajv、ajv-formats、json-schema-typed、zod-to-json-schema、cross-spawn 等 | 這些屬於 MCP SDK 的 Node/server/transport/schema dependency closure；保留完整 Node MCP server 才有意義。不要將這些 Node packages 搬入 native core。 |
| vite@7.3.8（dev） | esbuild、fdir、picomatch、postcss、rollup、tinyglobby；optional fsevents | Web build/development toolchain，不是 native runtime dependency。 |
| esbuild@0.28.2（dev） | @esbuild/* 各平台 optional binary packages | build host 專用；UCRT64 native project 不需要把這些 JS bundler binaries 帶入 runtime。 |
| rollup@4.70.2（dev） | @types/estree、@rollup/rollup-* optional platform binaries | Web bundler dependency；不屬於 D3D renderer。 |
| react-dom@19.2.7（production） | scheduler@0.27.0 | 唯一額外 production-marked transitive package；隨 React UI 移除，不需要獨立移植。 |

package-lock v3 的 53 個 optional package entries 主要是 esbuild／Rollup 各平台 binaries 與 fsevents。這些 optional packages 不能被誤判為 Windows native app 必須攜帶的 runtime components。MCP SDK 間接依賴 Express/Hono 也不表示 Humanoit 主 editor 本身以 Express/Hono 作為 UI server；這裡記錄的是 package graph，而不是已證明的 source-level import。

### 3.4 Repository 內與 NPM 以外的 runtime dependency

| 元件 | 證據／用途 | Native 方案與 gate |
|---|---|---|
| public/hair-solver/*.wasm、JS worker glue | Hair solver package；有 AnyHair v1.3.0 notice | 不可把 JS/WASM 當成 native C。須研究 solver algorithm、輸入輸出與 license，再決定 C port 或 optional backend |
| public/hair-solver/mesh_to_groom*.wasm | Mesh-to-groom conversion | 建立可驗證的 C conversion pipeline；若算法依賴不可移植 model／binary，先標記 optional |
| Python scripts | Cloth bake、body/head conversions、hair fitting、asset preparation、QA | 多數是 build/content authoring，不是必然 runtime dependency；逐 script classify，runtime required parts 改 C 或保留為外部 optional tool |
| NeDO／Blender／Zig／PyTorch/CUDA | Cloth baking optional backend；README／license docs 指明另外安裝 | 不得混入 Numanoit core 或聲稱純 C；先確定是否保留外部 process integration |
| Character／body／head model packs | 由 Companion/Publisher source separately downloaded | 只允許有明確再散布權的 sample/test assets；user-side package installation 必須檢查 publisher terms |
| MediaPipe model files | Landmarker runtime inputs | 模型 license、weight redistribution 與 runtime 要獨立審核 |
| Local/private inputs | SAFE-Hair、private DNA、After Hours materials 等 | 不複製、不打包、不拿來當 public test fixtures |

Sources: [Humanoit package.json](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/package.json), [LICENSES.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/LICENSES.md), [hair solver notices](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/hair-solver), [MediaPipe notice](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/licenses/MediaPipe.txt), [Companion guide](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/docs/companion.md).

## 4. Three.js 與 graphics pipeline 的替換

### 4.1 Three.js responsibility map

| Three.js / addon 功能 | Humanoit use | D3D11/C design |
|---|---|---|
| WebGLRenderer | viewport render、canvas、draw submission | C renderer: device/context/swapchain、RTV/DSV、viewport、pipeline states、draw list |
| Scene／Group／Object3D | hierarchy、world/local transforms | compact scene nodes 或直接由 feature owners 建 draw packets；不複製大量動態 object allocation |
| BufferGeometry／BufferAttribute | positions/normals/UV/index/custom attributes/morph | 明確 typed mesh arrays、attribute descriptors、stride/offset；CPU data 與 GPU resource 分開 ownership |
| Mesh／SkinnedMesh | static/dynamic geometry、skin deformation | static/dynamic VB/IB、skin matrices、morph buffers；CPU reference 保留供 regression |
| ShaderMaterial／RawShaderMaterial | custom GLSL material passes | HLSL SM5.0 VS/PS/CS；逐 pass 對照 input/output/blend/depth/rasterizer/sampler/constant buffers |
| Texture／DataTexture／CanvasTexture | maps、procedural maps、render targets | D3D11 textures/SRV/RTV/UAV；WIC decode；procedural map 的 CPU/GPU generator |
| OrbitControls | orbit/pan/zoom | 自行定義 Win32 input state machine + camera basis；不複製 DOM event model |
| Raycaster／BVH addon | picking、surface queries | C ray-triangle/BVH traversal；必須固定 nearest-hit、backface、tie-break、coordinate transform 與 tolerance |
| GLTFLoader／OBJLoader | model import | 原生 GLB/glTF 2.0 + OBJ parser；validate chunk/buffer/offset/URI/material/animation/skin |
| GLTFExporter／OBJExporter | rigged/static model export | native GLB writer and OBJ writer；round-trip test、independent viewer read-back |
| FBXLoader | external animation import | FBX scope 很大；先定義支援 subset 或 conversion tool；不能宣稱完整 FBX parity |
| DRACOLoader／meshopt decoder | Vite prebundle entries; actual active call sites not established in this audit | 後續查清實際 input assets/extension usage；依 license/codec 決定 C decoder、offline decode 或 reject unsupported encoding |

### 4.2 原生 renderer 模組候選

- src/renderer_d3d11.c：D3D11 device/context/context1、DXGI swap chain、RTV/DSV、viewport、present、resize、device removal。
- src/renderer_resources.c：VB/IB/constant buffer/texture/SRV/RTV/UAV、shader、input layout、sampler、state objects。
- src/renderer_draw.c：draw packet sorting、pipeline state binding、instancing、indexed draw、pass boundaries。
- src/renderer_upload.c：dynamic upload arena、ring allocator、resource lifetime/hazard。
- src/shader_manifest.c：CSO path、entrypoint、input layout、constant-buffer contract、resource slots。
- shaders/*.hlsl：SM5.0 source; build-time compile to .cso。Runtime 只載入 compiled bytecode，不 import D3DCompiler DLL。

不得一次將全部 Three modules 直接翻譯。先從一個 static mesh、camera、depth、texture、lighting、transparent pass 建立可觀察 renderer baseline，再按功能導入。

## 5. Browser API 與 I/O 對應

### 5.1 UI／事件與 frame loop

| Web API／pattern | Native replacement | 注意事項 |
|---|---|---|
| DOM tree、HTML templates、CSS layout | Win32 HWND child controls / custom owner-draw; 必要時 Direct2D | UI state 與 renderer scene 分離；高頻 geometry update 不觸發整個 UI rebuild |
| React state/hooks | C application state + explicit event/action/update functions | 僅影響 wizard/picker，並非所有編輯器 UI 都是 React |
| DOM event listeners | WndProc / subclass / command routing | WndProc 僅做短操作與 state transition |
| Pointer capture / mouse events | SetCapture/ReleaseCapture、WM_MOUSEMOVE、WM_CAPTURECHANGED | 保留 press-scoped owner；focus loss/capture loss 必須清理 gesture |
| Keyboard | WM_KEYDOWN/UP、TranslateMessage、accelerators | 明確處理 key repeat、focus、IME、shortcut conflicts |
| requestAnimationFrame | PeekMessage loop + QPC clock + frame scheduler | idle rendering 可以 on-demand；固定 simulation timestep 與 render timestep 分開 |
| browser canvas capture | WIC encoder / D3D staging readback + WIC | GPU readback 可能同步；放入 capture path，不可每 frame 阻塞 |
| video/image preview | WIC；如需 camera/video 再研究 Media Foundation | MediaPipe/camera pipeline 是獨立 scope |

### 5.2 Project storage 與 file dialogs

已核實原始 project storage 有三個不同層次：

1. src/app/project-library.js 使用 IndexedDB forma.library，stores 為 projects 與 assets。
2. src/platform/web/handles.js 使用 IndexedDB humanoit.folders 保存 browser folder handles。
3. src/platform/web/projects.js 使用 File System Access API 操作使用者所選 Projects folder；包含 exclusive writable stream、檔案 size limit 與 SHA-256 digest。

Native 替換應分清楚：

| 原功能 | Native 方式 | 資料／安全要求 |
|---|---|---|
| IndexedDB project records | file-backed library database 或目錄 + manifest | 定義 version、migration、atomic update、index rebuild；先選定簡單可靠格式，不要為模仿 IndexedDB 引入複雜資料庫 |
| IndexedDB binary assets | content-addressed files，例如 assets/<sha256> | hash 對應、dedup、orphan cleanup、size limit、atomic installation |
| Browser directory picker | IFileOpenDialog + FOS_PICKFOLDERS | 使用者明確選擇；記錄 project root，不把敏感絕對路徑無故輸出到 log |
| Browser open/save picker | IFileOpenDialog／IFileSaveDialog | extension filter、Unicode path、overwrite prompt、cancel semantics |
| FileSystemFileHandle.getFile() | CreateFileW + GetFileSizeEx + ReadFile | size limit、short read、sharing violation、reparse point/path traversal policy |
| createWritable({mode:'exclusive'}) | CREATE_NEW temp file + WriteFile + FlushFileBuffers + MoveFileExW replace/move | 不允許未驗證資料覆蓋唯一有效 project；保留 collision/concurrency checks |
| native local preference | versioned binary settings record under %LOCALAPPDATA%\\Numanoit | atomic replace；schema version；可重建 defaults；不建立 JSON settings file |
| crypto.subtle.digest('SHA-256') | Windows CNG BCryptOpenAlgorithmProvider／BCryptHashData／BCryptFinishHash | test known-answer vectors，統一 hex lower-case encoding |

建議目錄初稿（尚待使用者確認 data root policy）：

- %LOCALAPPDATA%\\Numanoit\\settings.bin
- %LOCALAPPDATA%\\Numanoit\\library\\index.bin
- %LOCALAPPDATA%\\Numanoit\\library\\projects\\
- %LOCALAPPDATA%\\Numanoit\\library\\assets\\<sha256>
- %LOCALAPPDATA%\\Numanoit\\cache\\、logs\\、temp\\
- <user-selected Projects folder>\\*.humanoit 與 exports\\

不要將 project library、cache、private model packages 和使用者明確選擇的 project documents 混成一個可任意遞迴掃描的路徑。

### 5.3 Project archive format

Humanoit 的 .humanoit project 是 ZIP container；source evidence 和 entry validation 見 FILE_FORMAT_DESIGN.md。這只代表 legacy format behavior，不構成 Numanoit 應內建 ZIP reader 的理由。

Numanoit policy:
- Native project 使用未壓縮的 raw block/directory representation；不包含 ZIP、GZIP、DEFLATE 或自訂 archive/codec runtime。
- Numanoit editor 不直接讀取 .humanoit / .7z / .gz。若舊檔轉換獲批准，採獨立離線 converter script：呼叫使用者另行安裝的 7-Zip 展開標準封裝，再由 semantic converter 做 schema migration。
- 7-Zip extraction 不能取代 schema validation。必須檢查 exit code、展開路徑、file count、總量、per-file limits、duplicate paths、hashes 和 source schema；先輸出至 isolated temp directory，成功後才產生新 native project。
- 7-Zip 不會自動解碼 L1、quantized dynamics cache、custom sparse payload、meshopt/Draco bufferView 或其他專用 bitstream。沒有 writer/reader/source/fixture 的格式明確標為 unsupported。
- FMR1/MHR private model package 依 WORKING_RULES 排除；不能藉由外部 7-Zip 轉換規避資產規則。

之前提案中的 bounded ZIP32/DEFLATE reader、CRC/decompression-ratio tests 和直接 .humanoit importer 已撤回。未來 native raw project reader 仍須檢查 byte limits、offset overflow、duplicate block IDs、hash、schema 和 atomic save，但不是 archive decompressor。

## 6. Workers、external tools、network、crypto 與 automation

| Browser／Node service | 原始用途 | Native / external boundary |
|---|---|---|
| Web Workers | Hair、fit、conform、cloth、project ZIP 工作 | 必要 CPU jobs 可研究 Win32 thread/job system；明確 ownership、cancel、join、failure propagation。Project ZIP worker 不移植為 archive codec。 |
| DecompressionStream('gzip') | gzip model archives | 不在 Numanoit C11 runtime 重建 gzip。若舊檔案轉換獲批准，獨立 script 呼叫已安裝的 7-Zip；converter 另處理 schema。 |
| fflate | ZIP + DEFLATE + gzip | 不加入 Numanoit；.humanoit ZIP extraction 只屬外部 converter。 |
| pako | Companion archive repack | 不保留 Companion/runtime 時無需 native replacement；不得轉成 C compression dependency。 |
| fetch | package/model/provider/local service requests | WinHTTP；TLS、host allow-list、timeouts、redirect policy、content-length/stream limit、hash verification。 |
| Node http/net | Companion server/ports | 初期不需要；若保留 local service，用 Win32 HTTP Server API 或 Winsock，並限制 loopback、origin/token/authentication。 |
| ws | paired editor↔MCP WebSocket | 隨 optional MCP/Companion scope 排除；不實作 Winsock WebSocket。若日後另行核准，protocol adapter 必須獨立於 native data/storage schema。 |
| MCP SDK + zod | stdio MCP tools/resources、schema validation | initial scope excluded；native core 不加入 MCP/JSON-RPC 或 JSON schema runtime。若日後另行核准，維持獨立 external adapter，native messages 仍 binary-only。 |
| crypto.subtle／Node crypto | SHA-256、random IDs、auth/signing | BCrypt CNG；安全 random 使用 BCryptGenRandom；不得以弱 PRNG 替代 credentials。 |
| Node child_process | NeDO、Python、speech/hair tools | CreateProcessW 只能是明確 optional interop。離線 7-Zip converter 是獨立工具，不是 Numanoit runtime feature，也不代表 core pure C port 已完成。 |

**壓縮政策：** Numanoit 不提供 compression/decompression、zip/gzip/DEFLATE、specialized cache codec、quantization-for-size 或 meshopt/Draco extension。外部 7-Zip 由使用者在 Numanoit 關閉後自行使用，或由獨立離線 converter script 依明確授權與需求呼叫；Numanoit editor 不會自動執行外部壓縮程式。

**MCP／Companion 的 parity 不在第一個可執行版本內。** 但若最終聲稱完整取代 Humanoit，則需另立功能 gate、威脅模型與相容協定文件。

### 6.1 Companion source boundary（Humanoit 1.4.0 pinned source）

Companion 不是單一 native feature，也不是 geometry solver。其主要責任分層如下：

- `companion/main.mjs` 組裝 service；`server.mjs` 提供 loopback HTTP route、Host/Origin 驗證、bearer grant、request/concurrency limits 與 dispatch；`pairing.mjs` 管理 one-use approval、origin-bound token、session、persistence/revocation；`native.mjs` 才建立 NeDO／speech subprocess command 與 capability probes。
- `src/platform/web/companion.js` 是 browser-side connection/client：負責 approval popup、grant persistence、capability/update negotiation、route allowlist、disconnect 與 request cancellation。它不是 server implementation。
- `src/platform/web/companion-projects.js` 是 ProjectStore adapter；它將 list/read/save/hairstyle requests 送到 Companion。實際 filesystem policy、revision conflict、temporary file、atomic publish 與 path checks 位於既有 `services/projects.mjs`。這是遠端 adapter 與既有 project service 的分層，不是兩套可任意合併的 persistence kernel；Browser directory backend 的 permission/locking semantics 也不同。
- `mcp/bridge.mjs` 是另一條 MCP WebSocket control plane：使用 nonce/challenge/proof、request IDs、schema validation、timeouts、cancel 與不重播已送出的 commands。它與 Companion HTTP bearer-token pairing 使用不同 transport、trust boundary 和 lifecycle；不可只因都在 localhost 就合併成同一 auth/session protocol。
- `companion/build.mjs`、`cli-build.mjs`、`runtimes.mjs`、Windows/macOS build/launcher/setup files 是 build、distribution 或 optional installation tools；`update.mjs`／`unpack.mjs` 是 Companion release update path。其 ZIP/fflate operations 不屬 Numanoit data kernel，亦不改變本文件的 no-compression policy。

**移植分類：** 第一個 Numanoit executable 不移植 Companion/MCP parity，也不引入 Node/Python subprocess service。若後續確定要支援同等功能，先分別定義 local HTTP／WebSocket protocol、threat model、permissions、process/job lifetime 與 Windows APIs；只有在 input/output、error、lifetime 和 security contracts 完全相同時才抽共用底層 primitive。NeDO／speech solver 的數值實作另依其 pinned source、callers、tests 和 rights 追查，不能以 Companion capability probe 當成演算法驗證。

Selected test-source review（未執行）顯示 coverage 分層：`server.test.mjs` 檢查 HTTP origins/grants/routes/limits；`reconnect.test.mjs` 檢查 browser grant 與 reconnect/no-replay 行為；`projects.test.mjs` 檢查 adapter 到 project service 的 save/reopen/conflict；`native.test.mjs` 檢查 probe/job 使用相同 interpreter/environment；`self-update.test.mjs`、`package.test.mjs`、platform build tests 檢查 release hashes、path safety 和 package architecture。這些是測試定義的 source inspection，不是執行結果，也不構成 Numanoit implementation parity。

## 7. License／asset redistribution gate

Humanoit 的 LICENSES.md 明確區分 original code 與 models/data/artwork/media/third-party material。該 repo 的主要 code license 為 MIT，但不能把此授權擴大解讀成所有內容都可再散布。

本次已查明的風險類型：
- Unreal Engine publisher terms／OpenRigLogic 涵蓋部分 character model、rig、texture、DNA data。
- SAFE-Hair model/reference data 限制在 internal noncommercial research。
- BodyParts3D 有 CC BY 4.0 attribution requirement。
- Hair solver 包含 AnyHair v1.3.0 Apache 2.0 code/notice。
- MediaPipe Tasks Vision 與 WASM runtime 有獨立 Apache 2.0 notice；model files 另要確認來源與權利。
- NixieFX MIT、GroomLab derivative Apache 2.0、Separable SSS 與 fonts 有各自 notice。
- Stocking package 明示 distribution pending review。
- Footsie 2 package、MetaHuman speech data、NeDO、PyTorch/CUDA、local private textile maps 均有獨立條件。

操作規則：
1. 初期使用自製 synthetic geometry、數學 fixture、明確可再散布的 sample data；不複製原 repo 全部 public/ 或 Addons/。
2. 每個新 asset 建立 provenance record：原始 URL、作者／publisher、版本/hash、license URL、notice、可否修改／再散布、使用用途。
3. 即使「只轉檔」也可能構成 derivative；轉成 mesh、texture、preview、baked data 或 test fixture 不會自動消除授權限制。
4. 未取得允許證據的 assets 不放入 git、installer、release ZIP、CI artifact 或 screenshots。
5. 若某 feature 只能靠受限資料才能工作，該 feature 標示為 optional／blocked，不得把使用者本機私有資產偷偷包入 release。

Primary reference: [Humanoit LICENSES.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/LICENSES.md) and [Humanoit AGENTS.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/AGENTS.md).

## 8. D3D11.1 aggressive optimization: constraints before tactics

Silk 的 docs/D3D_11_1_OPT_GUIDE 可作為 feature/capability 與量測索引；Numanoit 必須重新驗證每項功能是否符合自身資料流與 GPU，不能整段複製成通用最速規則。

### 8.1 Capability and shader level

- 啟動時 request Feature Level 11_1；建立 D3D device 時必須明確提供包含 D3D_FEATURE_LEVEL_11_1 的 feature-level array，不能把 pFeatureLevels=NULL 當作自動選取 11_1（Microsoft 文件指出 NULL 預設清單不含 11_1）。若目標機沒有 D3D11.1 runtime，傳入 11_1 可能直接得到 E_INVALIDARG；若 adapter 不支援，則明確顯示錯誤並記錄 adapter/driver，不可偷偷降級。
- Direct3D 11.1 runtime/API 與 Feature Level 11_1 是不同概念：Numanoit 若要求完整 D3D11.1 interfaces/features，須同時確認 runtime interface（Device1/Context1）及 adapter FL 11_1。Microsoft 文件指出 D3D11.1 隨 Windows 8 起提供，Windows 7 只有 Platform Update 的 partial support；最低 Windows 版本仍須明確決定並實機驗證。
- 檢查 ID3D11Device1、ID3D11DeviceContext1 availability，並對可選 feature 呼叫 CheckFeatureSupport。
- HLSL 僅使用 SM5.0 profiles。FL 11_1 不表示可使用 D3D12、SM5.1 或 SM6 功能。
- shader 使用離線 build tool 編譯；app 讀取已驗證的 CSO。執行檔不得因 build-time shader compiler 而引入 D3DCompiler runtime import。

### 8.2 CPU／GPU uploads and buffers

- WRITE_DISCARD：只適用整個 dynamic allocation 將重寫的情境；舊內容不可再依賴。
- WRITE_NO_OVERWRITE：應用程式必須能證明寫入區間沒有覆蓋 GPU 尚在使用的 bytes；ring/arena allocator 必須以 frame/query/lifetime 管理區段。
- D3D11.1 no-overwrite dynamic constant buffer／SRV path 需查詢獨立 capability，不能因 FL 11_1 就假設所有 map scenario 支援。
- CopySubresourceRegion1／UpdateSubresource1 的 copy flags 與 Map flags 不同；不得混為一談。
- Constant buffer range binding 的 offsets/counts 以 16-byte constant 為單位，需符合 256-byte 對齊規則；資料 layout 仍用 sizeof、offsetof、_Static_assert 和 shader reflection 驗證。
- 分開 static geometry、dynamic geometry、transient upload、readback staging；不要對每次頂點修改都重新建立 buffer。

### 8.3 Compute and parallelism

- 不把所有 CPU loops 改成 compute shader。先測量 CPU cost、upload cost、dispatch overhead、GPU occupancy、register pressure、memory access 與 GPU contention。
- SM5 compute thread group 總數不超過 1024；group shared memory 上限、dispatch dimension 及 shader resource limits 依官方規格。
- Group barrier 只同步同一 thread group；沒有單一 Dispatch 內跨所有 groups 的一般 global barrier。跨 group producer/consumer phase 拆成多個 Dispatch。
- CPU workers 不持有 immediate context。GPU command submission、query poll、present 和 resource hazard management 由 renderer thread 統一負責。
- 適合先移 CPU→GPU 的工作：skin/morph/deformation、獨立 per-vertex transforms、部分布料／幾何更新；是否使用 CS 必須逐項確認演算法相依與同步成本。

### 8.4 Diagnostics and performance claims

- CPU：QPC scopes，記錄 p50/p95/p99、max、sample count、frame workload。
- GPU：timestamp query ring；timestamp 必須位於 disjoint interval，使用 Frequency 換算；Disjoint 或 Frequency=0 丟棄該 sample；GetData 尚未 ready 時延後輪詢，不能 busy-wait。
- GPU pass 不含 Present 時不得稱為 frame time；CPU+GPU scopes 也不可任意相加。
- 每次優化先新增 baseline 與 regression，再比較相同 machine/driver/build/scene/camera/viewport/quality/input。不能因減少 source instructions 或採用 compute shader 就宣稱 faster。
- D3D11.1 API guarantees 與 driver-specific performance hypotheses 必須分開寫。

### 8.5 Verified official references

以下文件標題和發布者已查核；頁面未標示個人作者者，作者欄為「未標示個人作者」，發布者為 Microsoft Learn。

| 文件標題 | 用途 | URL |
|---|---|---|
| Direct3D 11.1 Features | FL/API capability、context1、constant-buffer range、new D3D11.1 functions | https://learn.microsoft.com/en-us/windows/win32/direct3d11/direct3d-11-1-features |
| D3D11_FEATURE_DATA_D3D11_OPTIONS structure (d3d11.h) | options support query | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_feature_data_d3d11_options |
| D3D11_MAP enumeration (d3d11.h) | Map modes | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_map |
| How to: Use dynamic resources | dynamic buffer update patterns | https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources |
| ID3D11DeviceContext1::VSSetConstantBuffers1 method | cbuffer range binding example | https://learn.microsoft.com/en-us/windows/win32/api/d3d11_1/nf-d3d11_1-id3d11devicecontext1-vssetconstantbuffers1 |
| Registers - cs_5_0 | compute register/resource limits | https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/registers---cs-5-0 |
| numthreads | cs_5_0 thread-group dimensions and maximum threads | https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/sm5-attributes-numthreads |
| GroupMemoryBarrierWithGroupSync function | group synchronization semantics | https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/groupmemorybarrierwithgroupsync |
| D3D11_QUERY enumeration (d3d11.h) | timestamp/disjoint query rules | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_query |
| D3D11_QUERY_DATA_TIMESTAMP_DISJOINT structure (d3d11.h) | Frequency/Disjoint | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ns-d3d11-d3d11_query_data_timestamp_disjoint |
| ID3D11DeviceContext::GetData method | asynchronous query readback | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-getdata |
| IFileOpenDialog interface | native common file dialog | https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-ifileopendialog |
| D3D11CreateDevice function (d3d11.h) | explicit feature-level array、device/immediate-context creation；11_1 必須明確請求 | https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-d3d11createdevice |
| SHGetKnownFolderPath function (shlobj_core.h) | resolve FOLDERID_LocalAppData；returned PWSTR 以 CoTaskMemFree 釋放 | https://learn.microsoft.com/en-us/windows/win32/api/shlobj_core/nf-shlobj_core-shgetknownfolderpath |
| QueryPerformanceCounter function (profileapi.h) | high-resolution interval timing；與 QueryPerformanceFrequency 配對 | https://learn.microsoft.com/en-us/windows/win32/api/profileapi/nf-profileapi-queryperformancecounter |
| BCryptOpenAlgorithmProvider function (bcrypt.h) | open CNG hash/RNG algorithm provider | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcryptopenalgorithmprovider |
| BCryptCreateHash function (bcrypt.h) | create CNG hash object | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcryptcreatehash |
| BCryptHashData function (bcrypt.h) | append input bytes to hash operation | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcrypthashdata |
| BCryptFinishHash function (bcrypt.h) | retrieve final hash bytes | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcryptfinishhash |
| BCryptCloseAlgorithmProvider function (bcrypt.h) | release CNG algorithm provider handle | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcryptclosealgorithmprovider |
| BCryptGenRandom function (bcrypt.h) | system-preferred cryptographically secure random bytes | https://learn.microsoft.com/en-us/windows/win32/api/bcrypt/nf-bcrypt-bcryptgenrandom |
| WinHttpOpen function | Windows HTTP session | https://learn.microsoft.com/en-us/windows/win32/api/winhttp/nf-winhttp-winhttpopen |

## 9. MSYS2 UCRT64 build and standalone distribution

Silk 的 README／Makefile／PE audit 顯示一個可參考的 build pattern：UCRT64 GCC、explicit Win32/D3D import libraries、offline shader compilation、分離 build/dist 目錄與最後 PE import audit。這是工程參考，不能保證 Silk 的 exact flags 或 dependency list 對 Numanoit 也最佳。

### Humanoit upstream build graph and CI control plane（root files content-verified）

- `package.json` defines separate editor/development, web build, test, export QA, workspace QA, package/license audit, migration/recovery, package import/publish and Companion commands. The public test command is a selected test-file list; `npm test` is the wider Node test discovery command. Script existence is not evidence that any command passed.
- `vite.config.js` separates `web` and local development modes. In `web` mode it selects web-assets/preload plugins and build inputs `index.html`, `editor.html`, and `src/platform/web/worker.js`; in non-web mode the build-input branch includes `index.html`, `editor.html`, and `face.html`. Local development can register character/package/API-key/wizard/project/motion/hair/cloth/lip/speech service plugins. `__HUMANOIT_DEV_MCP__` is populated only for non-web `serve`, pointing to a Node child process running `mcp/server.mjs`; it is not part of the web production runtime.
- `npm run build` uses web mode with `dist/` as the output override; `npm run build:web` uses web mode with the configured `output/web` destination. README documents Node.js 22.12+ for local setup; the checked CI workflow uses Node 24, which is a CI environment choice and not proof of the minimum supported runtime.
- [`.github/workflows/ci.yml`](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/.github/workflows/ci.yml) runs on pull requests and pushes to `main`, on Ubuntu with Node 24. It runs `npm ci`, license check, source/package audit, `test:public`, `build:web`, and a final package audit. It does **not** run the full `npm test`, `test:web`, `test:workspace`, or `test:export` scripts in this workflow.
- [`.github/workflows/package-sources.yml`](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/.github/workflows/package-sources.yml) is a manual/scheduled check that invokes `scripts/qa/package-sources.mjs`; it is source availability QA, not a user-facing runtime service.

These files establish upstream build/test orchestration only. They do not close the per-feature test-to-source map, prove independent numerical oracles, or constitute Numanoit build/test evidence.

Required checks:
1. Build only in UCRT64 shell; record GCC version, target triple, Windows SDK headers and linker versions.
2. Keep source list, generated files and output paths deterministic.
3. Use C11 strict warnings; enable -Wall -Wextra -Werror -Wstrict-prototypes after baseline compiler compatibility is established.
4. Keep build-time shader compiler separate from application runtime.
5. Avoid accidental pthread dependency; use Win32 thread APIs or a C layer proven not to pull libwinpthread.
6. Link only explicit system import libraries and selected statically linked C dependencies.
7. objdump -p inspect every final PE. Reject MSYS2/Cygwin runtime DLLs and unexpected MinGW support DLLs. Windows system DLLs (e.g. Kernel32/UCRT) must be distinguished from MSYS2 distribution DLLs.
8. Run the release package in a clean Windows VM that has no MSYS2 installed; static import inspection alone does not detect all dynamic LoadLibrary paths.
9. Verify offline startup with no source checkout, no node_modules, no PATH dependencies and no development server.
10. Package only executable, CSO, approved assets and documented system prerequisites.

## 10. Recommended work sequence (source audit before implementation)

1. **Whole-repository census** — classify every pinned-tree entry; map runtime source, scripts, services, tests, assets/manifests, licenses and build inputs to feature workflows.
2. **Application/platform trace** — editor entry points, commands, UI state, project lifecycle, browser APIs, storage migrations, worker graph and all direct/indirect callers.
3. **Core domain trace** — Body/MHR, Head/Face/Portrait/Skin, Hair, Clothing, Rig/Pose/Motion/Dynamics and Conform/Scan. Follow each user workflow down to scalar arithmetic and array/memory operations.
4. **Renderer/material trace** — complete Three.js object responsibilities, geometry/material/lighting/shadow/SSS pipelines, all ShaderMaterial/GLSL passes and D3D11/HLSL replacement contracts.
5. **Format/data/asset trace** — every writer, reader, generator, migration, cache, GLB extension manifest, asset producer/consumer and license boundary. Native project remains raw/uncompressed; legacy converter remains separate.
6. **External integration trace** — Companion, MCP, cloud providers, MediaPipe, AnyHair, NeDO, Python/CUDA/Metal services and subprocess protocols; classify optional/excluded/native replacements.
7. **Tests and closure** — connect tests and independent fixtures to every required workflow, identify untested behavior, close indirect call graph and duplicated/derived data ownership.
8. **Global readiness review** — pass SOURCE_DECOMPOSITION_PLAN.md §8. Until then, no Numanoit production C/HLSL/runtime/build/test implementation is permitted.
9. **Only after readiness** — execute IMPLEMENT_PLAN.md phases in order, with specialist plans and gates.

## 11. Open decisions and unresolved research

- package-lock.json 已完成結構解析（182 package instances／178 unique names；21 production-marked／161 dev-marked entries）；尚未完成每個 transitive package 對應到 consuming package、source import、build script 或 runtime route 的逐項分類。
- DRACOLoader and meshopt decoder appear in Vite prebundle configuration; active runtime usage was not established during this audit.
- clsx and tailwind-merge are direct dependencies but their active runtime imports were not located in the sampled searches; verify full repository before declaring removable.
- Need a complete inventory of actual GLB extensions used by built-in/package assets; determine Draco/meshopt compression and FBX subset.
- Need a full list of localStorage keys, IndexedDB schemas, project/library migration versions, asset references and project autosave semantics.
- Need exact CPU/GPU algorithm mapping for deformation, cloth/hair solvers, material shaders, shadow passes and all worker tasks.
- Need identify all asset/data redistribution rights and external package download terms before selecting a deliverable feature set.
- Need decide whether MCP/Companion, face/pose detection, cloud API services, voice, cloth baking and external solvers are in target parity or optional extensions.
- Need decide supported Windows minimum version, GPU/driver baseline, display DPI, build architecture (x64/arm64) and WARP policy. The current target assumes Windows x64 until explicitly changed.
- No peer-reviewed algorithm survey or quantitative performance study is included here. No performance claim is made.

## 12. Source and engineering references

### Humanoit source (pinned audit snapshot)

- [Repository tree](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [package.json](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/package.json)
- [package-lock.json](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/package-lock.json)
- [README.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/README.md)
- [AGENTS.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/AGENTS.md)
- [vite.config.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/vite.config.js)
- [project storage](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [IndexedDB project library](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-library.js)
- [IndexedDB browser folder handles](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/handles.js)
- [generated data-table parser](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/table.js)
- [hair OBJ import](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [external FBX/GLB motion import](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/external.js)
- [GLB/OBJ rig export](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/rig-export.js)
- [Companion archive processing](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-tools/archive.mjs)
- [cloth bake service](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/cloth-bake.mjs)
- [Companion entry](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/companion/main.mjs)
- [MCP bridge](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/mcp/bridge.mjs)
- [project archive validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [browser filesystem adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/projects.js)
- [MediaPipe detector](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/auto-align/detect.js)
- [mesh simplification](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/rig/optimize.js)
- [MCP server](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/mcp/server.mjs)
- [Companion entry](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/companion/main.mjs)

### Silk native D3D11.1 engineering pattern

- [native-d3d11-stable-0.0 branch](https://github.com/einekuhmachtmuh/silk/tree/native-d3d11-stable-0.0)
- [D3D_11_1_OPT_GUIDE](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/D3D_11_1_OPT_GUIDE)
- [IMPLEMENT_PLAN.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/IMPLEMENT_PLAN.md)
- [IMPLEMENT_DETAIL.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/IMPLEMENT_DETAIL.md)
- [WORK_STATUS.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/WORK_STATUS.md)
- [WORK_LOG.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/WORK_LOG.md)
- [NAMING_CONVENTIONS.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/docs/NAMING_CONVENTIONS.md)
- [Makefile](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/Makefile)
- [README.md](https://github.com/einekuhmachtmuh/silk/blob/native-d3d11-stable-0.0/README.md)

以上是已查閱 source 的索引。任何新增功能均須再讀該功能完整 module、所有 call sites、tests、asset manifest 及上游 license；本文件不是逐函式完整 source audit 的替代品。


## 13. Source-level feature boundary audit (2026-12-28)

本節依 README/editor guide、代表性 source imports/call sites、packages/companion docs 及 LICENSES.md 補足實際功能依賴。詳細取捨與 Option A/B/C 見 [FEATURE_SCOPE_OPTIONS.md](FEATURE_SCOPE_OPTIONS.md)。

### 13.1 Core product workflows

Humanoit README 明確列出 Body/Face、Hair、Clothing 三種創作工作流；其中 hair 和 clothing 不能在不改變產品定位的情況下視為純周邊功能。

- Body/Face：src/app/editor.js、src/body/、src/head/、src/character/、src/portrait/、src/skin/。
- Hair authoring/rendering：src/hair-studio/、src/portrait/、src/studio/figure.js。一般 groom/lock editing 和 SAFE-Hair portrait generation 是不同功能；SAFE-Hair 是可選外部模型流程，不等於整個 Hair Studio。
- Clothing authoring：src/clothing/、src/wardrobe/、src/skirt/。Pattern draft/sew、static garment geometry、material editing 與 optional cloth-bake backend 必須分開處理。
- Rig/Pose/Animation：src/rig/、src/posing/、src/motion/；Voice、prompted motion、face performance tracking 不等同一般 skeletal clip playback。

### 13.2 High-confidence detachable systems

- Browser hosting/launch/static deployment、DOM/CSS、Origin/CORS、service worker、IndexedDB folder-handle persistence 都是 web platform implementation；native app 應用 Win32/COM/filesystem replacement，而不是保留 browser APIs。
- MCP/assistant integration 位於 mcp/、src/automation/、Companion bridge。它是可選 automation plane，並非 viewport 或 geometry core。
- AI Wizard、Google/Tripo/Meshy integrations 位於 src/wizard/、services/wizard.mjs、services/gcloud.mjs 等；涉及 external API、credential、data disclosure 和可能的 user charges。
- Voice 需要獨立 speech models、face mapping、Python environment 和 publisher terms；可從基本 pose/animation scope 移除。
- SAFE-Hair portrait generation 需要 separately installed research inputs，LICENSES.md 明確列出目前組合的 internal noncommercial research restriction；不得將 model/reference inputs 或 derived template 當作可再散布資產。
- Footsie 2、BodyParts3D lower-leg/facial atlases、calf mechanics、arch/face research labs 是額外 anatomy/inspection workflows；packages/editor docs 說明部分 atlas 是 on-demand optional resource，缺少時仍有 procedural/ordinary controls。它們不應成為基本 project load 或 renderer startup 的硬依賴。

### 13.3 Actual direct dependency consumers

- three-mesh-bvh 的 source consumers 至少包含 src/head/picking.js、src/posing/inspect-contact.js、src/conform/scan-error.js、src/extremities/finger-nail-overlap.js、src/extremities/leg-witness.js。若保留 picking/contact/nearest-surface/overlap 功能，native C BVH 或等價 spatial acceleration 是實際替代工作，不是單純刪 package。
- meshoptimizer 的已確認 consumers 包含 src/rig/optimize.js（game mesh simplification）、src/conform/scan.js（scan reduction）、src/clothing/preview-patches.js（garment patch simplification）。可延後對應輸出與 scan feature；不能只刪 dependency 而仍宣稱三者 parity。
- @mediapipe/tasks-vision 在 src/app/auto-align/detect.js 和 src/app/performance-detector.js；移除它會失去 image-based auto landmark detection 與 video face performance tracking，不會自動移除手動 reference fitting 或普通 face controls。
- React/react-dom 直接使用者是 src/wizard/*.jsx 與 src/app/nixie/picker.jsx；後者可用 native color dialog/widget 替代，前者整個 AI Wizard 可排除。scheduler 是 react-dom 的 transitive dependency。
- lucide-react 是 Wizard JSX icon set；lucide 用於 src/app/ui.js、src/clothing/draft.js 等 native-style UI 需重寫的圖標呈現。可換成合法 SVG/native drawing，不需要 port React icon runtime。
- clsx/tailwind-merge consumer 已確認於 src/app/nixie/vfx-editor/lib/utils.ts；若不移植 NixieFX React picker，這兩個包可一起排除。
- pako 的已確認 source use 是 services/character-tools/archive.mjs，屬 Companion archive path；不保留 Companion 就不需要 app runtime replacement。
- acorn 的 app use 是 src/platform/table.js：以 parser 將受限制的 generated JS literal tables 轉成資料。保留必要且不可推導的 table 時，改成 fixed/versioned binary records；可推導資料直接生成或移除，不引入 JSON/JS parser。
- zod 除 MCP/protocol 外，也用於 src/content/accessories.js。移除 MCP 不代表可無條件刪除所有 validation；若支援 accessory imports，需有 C schema validator。
- fflate 在 src/app/storage.js、src/platform/project-file.js 用於 legacy .humanoit project archive。Numanoit 不承諾 native ZIP compatibility；若日後另行核准 .humanoit import，僅以外部 7-Zip + offline semantic converter 處理。

### 13.4 Solver boundaries

- Hair mesh-to-groom adapter：src/hair-studio/mesh-solve.js 建立 worker，載入 public/hair-solver/solver-worker.js（AnyHair v1.3.0），再由 src/hair-studio/import.js 呼叫。這是 imported mesh-to-groom operation，不等於基本的 authored groom/lock editing；可以延後，但要明確失去該 import conversion workflow。
- Clothing cloth backend：src/clothing/cloth-host.js 透過 Companion backend selection 管理 metal/cuda/cpu backend；src/clothing/nedo.js 呼叫 bake request；docs/companion.md 指出 Windows x64 可使用 Warp CUDA 或 Warp CPU，並有可選 CUDA graph/PyTorch learned update。若 Numanoit 堅持完整純 C runtime，不能把 Python/NeDO subprocess 當成已完成 native port。可先保留 pattern/garment data、static geometry 與 sew workflow，將 native C cloth solver 獨立成後續演算法工作。
- Advanced cloth/hair solvers 不是 Direct3D renderer 的必要組件；compute shader 是否加速，須等 CPU reference 和數值測試先完成。

#### 13.4.1 NeDO dependency／backend decomposition（Humanoit 1.4.0 pinned source）

Humanoit 的 cloth service 不是直接呼叫一個「NeDO solver」：

- `services/cloth-bake.mjs` 透過 `companion/native.mjs::bakeCommand` 啟動獨立 Python job。Tailored cloth 進 `scripts/cloth-bake/solve.py`；pattern garment 進 `scripts/cloth-bake/garment.py`。兩條 workflow 的 time-step、material mapping、contact scene 和 post-process 不同。
- Tailored path 的 `TailoredSolver(NedoSolver)` 沿用 NeDO-Blender general solver，另加 rest-target spring 與 neckline stitch gradient；Humanoit 設定為 1/120 s、每步 6 次 learned updates。可選 `AppleOptimizer` 以 NeDO-Metal MLX network 取代 native network call，但透過 delegate 保留 NeDO-Blender native contact/elasticity methods。這是 backend adapter，不是另一套完整物理 solver。
- Pattern path 固定 1/300 s、5 次 learned updates。Metal backend 使用 NeDO-Metal 的 MLX optimizer、Warp/Metal two-layer `MetalSolver`、body/contact search 和 resident DAT；portable path 的 `garment_portable.py` 則混合 NeDO-Metal 的 Warp `broadphase/forces/truncate/scene` 與 NeDO-Blender 的 `LearnedOptimizer/MeshGraph/weights/native_bridge`。可選 `garment_cuda.py::DeviceNetwork` 再將同一 learned optimizer 手工複製到 PyTorch CUDA＋Warp graph。不能把這些組合只標成「CPU/GPU backend」而忽略各自 solver contract。

**功能重疊判斷：**

| 功能 | 原始／衍生實作 | 分類與 Numanoit 決策 |
|---|---|---|
| Learned optimizer | upstream PyTorch `zhojyu/nedo::nedo/nn/network.py`；NeDO-Blender NumPy `network.py`、C99 `nedo_network_forward_d1/dn`；NeDO-Metal MLX `network.py`／FP16 `GarmentOptimizer`；Humanoit optional PyTorch CUDA `DeviceNetwork` | 同一 9-feature、graph block、direction head、global scale head 的數值演算法家族；C99／NumPy 有 source parity tests，Metal FP16 fused path 有與 MLX reference 的 exact-array tests。Numanoit 應先只定義一份 optimizer contract 與 C11 reference；未來 GPU backend 必須對同一 contract 做 parity，不複製多份 solver policy。浮點 reduction／dtype／graph ordering 仍須逐項驗證，不能把「同一架構」宣稱成所有輸入 bit-identical。 |
| Cloth／tet elasticity、vertex gradient | NeDO-Blender `energies.py` 對應 `nedo_core.c` kernel；NeDO-Metal Warp `forces.py`／`elastic_geometry.metal`；Humanoit tailored／pattern material remapping | NeDO-Blender 的 C99／NumPy 對應 kernel 是同功能 backend；其 tests 對 cloth gradient 設 max diff < 1e-4、tet < 1e-3。NeDO-Metal 的部分公式相近，但參數化、timestep、gradient assembly 與 garment-only terms 不同；只可抽象經核實的數學 primitive，不合併整個 force pipeline。 |
| Self-contact／broadphase／DAT | NeDO-Blender NumPy spatial hash、C99 Morton/BVH、DAT；NeDO-Metal Warp BVH／MetalPairs／body query／resident DAT；Humanoit portable hybrid | 目的與 VT/EE pair、continuous projection 相似，但候選生成、buffer growth、body query、ordering、refresh 和 precision contract 不同。分類為可替換但需獨立驗證的 collision backends；不得僅按函式名稱合併。 |
| Solver orchestration | NeDO-Blender general cloth/tet solver；Humanoit tailored 1/120 path；pattern 1/300 two-layer path | 不同 simulation policy 與 state transitions。保留分立 solver modules；共用範圍限於已證明等價的 math/data primitives。 |

**向下拆到 primitive：** NeDO-Blender `nedo_core.c` 已直接包含 scalar `cross3/dot3/normal_deriv`、thread dispatch、per-vertex inertial/gravity/body-contact gradient、per-face Neo-Hookean gradient、four-vertex dihedral bending、tet elasticity、Morton/BVH build/query、VT/EE closest-point、DAT separation/truncation、CSR mean、SiLU/GELU/LayerNorm、tiled SGEMM 與 AVX2/FMA path。Windows 使用 Thread Pool，macOS 使用 GCD，Linux 使用 pthread；這是 OS worker／SIMD primitive，不是 Numanoit 必須照搬的 object/class architecture。NeDO-Metal 相應的 Warp kernels、Metal shader 和 CPU↔GPU buffer transfers 則須另外追查其 synchronization、rounding、memory lifetime 和 fallback。
 
**Source tests（只讀，未執行）：** NeDO-Blender `test_core_parity.py` 規定 selected cloth/tet/network C99-vs-NumPy tolerances；`test_physics_regressions.py` 涵蓋 contact gradient、DAT 和 collision cases。NeDO-Metal tests 包括 network fused-vs-reference、neighbor sum、body query-vs-Warp、DAT fractions、resident projection 和 two-layer contact tests。這些測試定義可作為移植時的 test matrix，並不代表本輪已執行或通過。

**License/source boundary：** 原始 `zhojyu/nedo` pinned source 為 Apache-2.0；`NeDO-Metal` repository 為 Apache-2.0，並有 Newton/Warp/Apple source notices；`nedo-blender` 整體為 GPL-3.0-or-later，其 C99 implementation 位於該 GPL project。Numanoit 未完成自身 license compatibility review 前，不複製 NeDO-Blender GPL implementation；應優先從 Apache-2.0 upstream／適用 notices 的來源獨立實作數學規格，且不要將 GPL C99 optimizations 當作可直接搬入的 backend。

Pinned source refs：
- Humanoit：`azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`
- Original NeDO：`zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a`
- NeDO-Blender：`Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720`
- NeDO-Metal：`eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2`

### 13.5 Project compatibility boundary

Current source has two project storage levels:
1. IndexedDB forma.library stores browser projects/assets records; IndexedDB humanoit.folders stores browser directory handles.
2. Humanoit legacy Projects folder stores `.humanoit` ZIP files containing `project.json`, optional JSON sidecars, thumbnail and assets. These are source evidence only; Numanoit has no native ZIP/JSON reader. If project import is separately approved, a one-way offline converter must enforce archive/entry/expanded-size/hash limits before mapping indispensable data to native binary records.

Native does not need to mimic IndexedDB/folder handles. Numanoit native project storage is raw and uncompressed; app runtime does not include ZIP/gzip/DEFLATE or direct .humanoit reader. If legacy compatibility is later approved, a separate offline converter script uses an external 7-Zip installation for standard archive extraction and a second semantic converter for project schema migration. It must preserve the original file and write only to a new destination after validation. This is not part of the core editor.

### 13.6 Render/shader migration scope

stage.js 使用 WebGLRenderer、OrbitControls 和 requestAnimationFrame；figure.js 組裝眾多 feature geometry/materials。ShaderMaterial sources 出現在 studio/floor.js、studio/bake.js、portrait/anime.js、clothing/shader.js、precision/scatter.js、portrait/anime-eyes.js 等，vertexShader/fragmentShader 片段內嵌 JavaScript modules。這意味著 GLSL→HLSL 工作必須逐 material/pass inventory，並不是只轉換幾個外部 shader files。



## 14. 詳細 source audit 與 native 重建文件路由

本文件只負責 Humanoit 全 repository 的來源結構、外部依賴、browser/platform 替換、授權與跨模組功能總覽。詳細 body solver source facts 不在此重述，避免與專門文件分岔：

- Humanoit 下游 caller 與 feature evidence：由 [SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md) 索引；Body/Rig/Pose/Dynamics、Renderer、Format/Storage、Hair/Clothing、Application/Workspace 五個 specialist analyses 位於 `docs/source-audit/`。
- Meta MHR pure-Torch / PyMomentum-backed evaluator、Momentum C++ primitive、operation-level source evidence 與 backend differences：見 [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md)。
- Humanoit 全 repository inventory、跨 feature source/call graph、OOP 去封裝工作包與實作前 global gate：見 [SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- No-asset C11 flat-data kernel、profile/workspace contract、CPU/GPU split 與 N0–N8 technical gates：見 [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md)。
- Option B 與 Hair grooming / Clothing pattern-sewing scope：見 [FEATURE_SCOPE_OPTIONS.md](FEATURE_SCOPE_OPTIONS.md)；整體產品 phase 及 gates：見 [IMPLEMENT_PLAN.md](IMPLEMENT_PLAN.md)。

外部 C library candidates 的 source pin、license、C language compatibility 與 adoption gates 只在 native implementation plan 的 dependency/source audit 維護；本文件的 package/dependency overview 不把候選項視為已 vendor、build、link 或核准 dependency。

本輪 source inspection 不能替代完整 consumer call graph、C implementation、build/test 或 Windows runtime evidence。沒有已取得且可用的 model data 時，Numanoit 仍只對自有 procedural/synthetic profile 驗證通用算法，不宣稱 MHR real-model parity。

## 15. Humanoit archive / binary payload / compression audit (2026-12-29)

本節紀錄本輪新增的 format-source evidence；schema、compression 結論與 Numanoit proposal 的權威文件為 [FILE_FORMAT_DESIGN.md](FILE_FORMAT_DESIGN.md)。

### 15.1 Tree scope and audit boundary

- Humanoit pinned tree：`b802c2a8429c640fa871c23e3491e76a5778f9f4`；recursive tree 回傳 3,097 entries，未被 API 截斷。代表性目錄包括 `src/app`、`src/clothing`、`src/hair-studio`、`src/motion`、`src/dynamics`、`src/epic`、`src/posing`、`src/rig`、`src/state`、`services`、`scripts`、`tests` 和 `companion`。
- 本輪完整枚舉 tree 並以 source search 找出 ZIP/gzip/DEFLATE、format/codec 路徑。Pinned tree 共 3,097 entries（159 directories、2,938 blobs），其中 src 1,453、tests 743、scripts 388、services 80、public 150、docs 39 files。這是 tree metadata census，不代表逐檔閱讀完成。
- 全 repository 的 source coverage、OOP 去封裝工作包和 hard implementation gate 由 [SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md) 追蹤。
- 目前只閱讀代表性 writer/reader/consumer；這不是逐檔 source audit，也不是完整 call graph。
- `vite.config.js` 出現 DRACOLoader 和 meshopt decoder prebundle 不能證明 built-in model 或 runtime GLB 實際啟用了該 extension；每個 GLB 的 extension manifest 與真正 consumer 仍待查。

### 15.2 Data representation vs compression

- `src/app/storage.js`：`projectFiles()` 產生 `project.json` 和可選 sidecar JSON，attachment 以 `assets/<sha256>` 保存；`bundle()` 以 `zipSync(files,{level:1})` 封裝，必要時在 Worker 執行。這是 project packaging/portability；Worker 主要避免同步封裝占用 UI thread。
- `src/platform/project-file.js`：legacy project ZIP reader 驗證 entry path/數目/expanded size、JSON、attachment hashes；可見限制包括 compressed file 上限 256 MB、expanded aggregate 上限 350 MB、最多 256 entries。Numanoit 不實作此 native reader；若 `.humanoit` converter 獲獨立核准，converter 必須自行驗證 archive limits、path、hash 與 schema。
- `services/character-body/archive.mjs` 的 FRMA v1 是 8-byte magic/JSON-size header、JSON descriptor 和 4-byte aligned little-endian typed-array slices，最後 gzip level 5；`src/epic/archive.js` 反向 gunzip、讀 descriptor 並建立 typed views。這是 binary layout + compression 的實例，不是 Numanoit 可直接採用的 model payload。
- `src/body/archive.js` + `scripts/body/pack.py` 是舊 FMR1 body package reader/writer，屬既有規則排除的 private model path；只作歷史格式研究，不是 Numanoit target。
- `src/state/binary.js` 是有 magic/version 和 little-endian typed numeric fields 的 binary serialization，不使用通用 compression；`src/hair-studio/import.js` 的 HAI1–HAI5 亦是 arrays/layout serialization。
- `src/hair-studio/locks/codec.js` 的 L1 是帶 stationary/alias/active-mask 的 per-key Int16 codec，source 明確說不得把 quantized cache state 回饋 physics；其 source 註記 position error < 0.015 mm。
- `src/dynamics/cache.js` 對每個 frame 使用 Int16 root-relative position quantization、Float32 joints/rotations、optional Uint8 refinement mask，再以獨立 DEFLATE block 保存。這是 bake/cache path，不是 authoritative solver-state format。
- `src/posing/decode-solver.js` 將 Base64 text 還原為 gzip payload 再讀 Uint16/Float32 arrays；是否應直接換成 binary resource，仍待找完整 generator/consumer。
- `src/clothing/stocking-pack.js` 讀取 skip/count/data spans；writer 和 run distribution 尚未完整 trace。

### 15.3 Native migration consequence

Numanoit 不做 compression，也不以 JSON 保存 native project、settings、indexes、cache 或 internal messages。保留的不可推導資料使用 versioned binary records/raw typed blocks；以 hash references 去重 immutable assets、採明確 typed arrays/SoA/CSR、選擇可證明足夠的 index widths、分開 authoritative state 與 derived cache；不採 codec、quantization-for-size 或自訂 bit packing。GLB 2.0 JSON 只留在標準互通邊界；legacy JSON 只可在另行核准的 offline converter 輸入端讀取。使用者可在 project 關閉後以外部 7-Zip 做備份；舊 .humanoit 如經核准，另以 offline script + 7-Zip 解封裝，再由 semantic converter 轉 schema。完整政策見 [FILE_FORMAT_DESIGN.md](FILE_FORMAT_DESIGN.md)。
