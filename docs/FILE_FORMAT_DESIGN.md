# Numanoit 檔案格式與壓縮設計

狀態：**PROPOSED；尚未凍結任何 binary schema、codec、precision budget 或 C ABI。**
查核日期：2026-12-29。
外部 Humanoit source pin：`azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`（Humanoit 1.4.0）。
Blender compatibility reference：Blender 5.3.0；本文件的規劃不是 Blender runtime acceptance。

## 1. 先分清三種不同目的的檔案

不能用一個「Blender readable」格式同時代替 native project、interchange 和 Blender 專案：

| 輸出 | 主要用途 | 必須保存的資料 | Blender 能否直接讀 |
|---|---|---|---|
| `.numanoit`（暫定副檔名） | Numanoit 原生可編輯 project | 原始 authoring state、body/face、mesh、rig、hair guides、garment patterns、材質參數、asset references、undo/save metadata、可選 cache | **不要求**。它是 Numanoit 專用 project container |
| `.glb` | Blender 與其他 DCC/engine 的 interchange | 可交換的 mesh、material、texture、node hierarchy、skin、morph target、animation | **要求**。以 glTF 2.0 core 為相容基線 |
| `.blend` | Blender 使用者在 Blender 內保存的工作檔 | Blender scene、node graph、modifier、collection 等 Blender-native data | 由 Blender 自行保存；Numanoit 不應自行產生或仿造 |

因此，不能把 Numanoit 的完整 project state 塞進 GLB，再宣稱 Blender 會保留所有原生編輯能力。GLB 是交換模型／場景的格式，不是 Numanoit authoring database。匯出 GLB 後，使用者可在 Blender 另存為 `.blend`；完整可編輯來源仍由 `.numanoit` 保存。

## 2. Humanoit 1.4.0：已確認的格式與壓縮用途

以下是對固定 commit 的 source inspection，不代表 Humanoit 全部資料格式已完成盤點。

| Source / data | 實際表示或流程 | 分類 | 對 Numanoit 的判斷 |
|---|---|---|---|
| `src/app/storage.js`、`src/platform/project-file.js`、`src/app/project-zip-worker.js` | Project 以 ZIP 封裝 `project.json`、sidecar JSON、thumbnail 和 `assets/<sha256>`；writer 使用 `fflate`，一般 project ZIP 設 level 1，worker 將同步打包工作移出 UI thread | Archive/container + deflate | ZIP 的主要價值是多檔案封裝、攜帶 metadata/sidecar/asset、方便匯入匯出；worker 的價值是降低 UI thread 阻塞，不是縮小格式本身 |
| `src/platform/project-file.js` | 檢查副檔名、compressed size、entry count、每檔與總解壓大小、允許的 asset path、重複名稱、JSON/sidecar digest、GLB 基本 header/chunk | Archive validation | 安全限制是 reader contract；Numanoit 不可只解 ZIP 後直接信任 entry path、長度或 JSON |
| `services/character-body/archive.mjs` → `src/epic/archive.js` | FRMA v1：JSON descriptor + 對齊的 typed-array slices，附 dtype、offset、count；整體 gzip；writer 對 uncompressed payload 做 SHA-256 reference check | Binary data layout + gzip | 「descriptor + typed arrays」值得研究；FRMA payload 和其私有模型資料不是 Numanoit 格式或可再散布資產 |
| `src/body/archive.js`、`scripts/body/pack.py` | 歷史 FMR1 gzip/package path | Legacy private model archive | 明確排除；不複製、不下載、不解析 FMR1，不把它變成 Numanoit importer |
| `src/state/binary.js` | Body/Face state 使用 little-endian binary writer/reader，含 magic/version、matrix dimensions、typed numeric fields；writer 輸出後立即以 reader 自我驗證 | Binary serialization，非 compression | 直接證明 binary serialization 不等於 compression；可研究其 versioned little-endian contract，但不得照搬其固定 3.2 MB writer buffer |
| `src/hair-studio/import.js` | HAI1–HAI5 以 magic/counts 描述 Float32/Uint32/Uint16/Int32/Uint8 arrays；optional flow map、coverage、width、lock IDs | Domain-specific binary layout，非通用 compression | 其優勢是省掉 per-element JSON object/number representation；仍須審核版本相容、大小、index 和 alignment |
| `src/hair-studio/locks/codec.js` | L1：stationary tags、代表 lock row alias、active-mask + Int16 quantized displacement、極端值 raw Float32 row；有明確 decode validation | Specialized lossy display/cache codec | source 註明不把量化後結果回饋 physics；誤差註記低於 0.015 mm。可研究作為 preview/cache 的獨立 codec，不可用作 solver authoritative state |
| `src/dynamics/cache.js` | 每個 frame 先將 positions 相對 root translation 量化為 Int16，保留 joints/rotations Float32，optional refinement mask Uint8，再以獨立 DEFLATE block 儲存；frame table 支援逐 frame inflate | Lossy frame-cache quantization + block compression | 對可重建的 bake/cache 有用；不可直接拿來存 authoritative simulation state |
| `src/posing/decode-solver.js` | Base64 string → gzip decode → rows/columns Uint16 與 basis Float32 views | Binary payload wrapped in text + gzip | Base64 只適合 text-only transport；若改成可直接讀取的 binary asset，可省去 Base64 expansion 和額外 decode/copy。需先找到該 table 的完整生成與分發路徑 |
| `src/clothing/stocking-pack.js` | contact masks 使用 skip/count/data spans 解碼 | Sparse run-length representation | 對稀疏 mask 可能有效；要追到生成端和實際資料分布後才決定是否沿用 |
| `src/clothing/textile-pack.js` | 以 catalog key 查找 PNG URL | Asset lookup，不是 compression | 不應把 pack 名稱或 URL registry 誤分類成 codec |
| `src/app/export.js`、`src/hair-studio/locks/game.js` | 將 GLB、README、manifest 等多個輸出檔放進 ZIP；已有 PNG/JPEG/GLB 等 payload | Delivery bundle | 外層 ZIP 是交付封裝，不是 GLB 的替代格式；對已壓縮 payload 不應盲目再壓一次 |

### 2.1 可確定的結論

1. Humanoit 使用 `fflate` 不表示每一份資料都需要 gzip。它同時提供 ZIP、gzip、DEFLATE 和 archive parsing；不同 caller 的目的不同。
2. `.humanoit` project ZIP 解決的是 **多檔案封裝、sidecar、asset identity、migration 和 portability**。ZIP 的壓縮率不是 project schema 的唯一設計目標。
3. FRMA、HAI、state binary 是序列化／layout；L1、frame cache quantization 才是對資料值做專用壓縮或有損表示。這些概念不可混用。
4. Worker 化可避免長時間同步壓縮阻塞 UI，但不會令 uncompressed source representation 更緊湊。
5. 已壓縮的 PNG/JPEG/WebP/GLB/ZIP payload 通常不應無條件再包一層高成本 DEFLATE；應按 entry type 決定 STORE 或 compressor。
6. 對 solver state，儲存壓縮不等於計算時壓縮。runtime kernel 應持續使用經驗證的 Float32/Float64/整數 views；量化只可發生在明確標示的輸出、cache 或可接受誤差的 interchange boundary。

### 2.2 仍未確定的 source questions

- Humanoit 各 built-in GLB / user asset 實際使用哪些 `extensionsUsed` / `extensionsRequired`；`vite.config.js` 出現 Draco / meshopt decoder prebundle，不能單憑 prebundle 宣稱 runtime GLB 正在使用這些 compression extensions。
- Hair、cloth、DNA/Epic、pose、animation 所有 binary payload 的生成端、完整 caller chain、版本遷移與精度契約仍需逐一追完。
- `stocking-pack.js` 的 RLE writer、contact data 各 run 的統計分布與壓縮效益尚未完成核對。
- `posing/solver-data.js` Base64 gzip 字串的 upstream generator、實際 byte count 和所有 consumers 尚未形成完整 trace。
- 此次沒有在實際 Blender 安裝上匯入 GLB，也沒有做格式 round-trip、檔案大小或時間 benchmark。

## 3. 建議的 Blender-facing interchange：GLB 2.0

Blender 官方 5.3 glTF manual 將 glTF 2.0 列為 File → Import/Export 格式，並列出 mesh、Principled BSDF material、texture、camera、punctual light、extras/custom properties、animation、shape key 和 skinning 等 importer 功能。其 Import extension list 明確列出：

- `KHR_mesh_quantization`
- `EXT_meshopt_compression`
- `KHR_meshopt_compression`

官方文件沒有在該 Import 清單列出 `KHR_draco_mesh_compression`。因此 Blender-first exporter 不應把 Draco 設成必要 extension；要使用之前須以指定 Blender 版本實際驗證，而不能把 Export options 當成 Import support。

截至 2026-12-29，Blender 官方 Release page 顯示 5.3.0 是最新 stable，初次發布日期為 2026-11-10；5.2 為 LTS。故本設計採以下相容分層：

| Profile | 目標 | 輸出規則 |
|---|---|---|
| `glb-core` | 最廣泛 glTF/Blender 相容 | 只用 glTF 2.0 core；標準 Float32 attributes；不要求壓縮 extensions |
| `glb-blender-5.3` | 明確指定 Blender 5.3+ | 可使用經 Blender 5.3 importer 驗證的 `KHR_mesh_quantization` 和 meshopt extension；extension、decoder、精度和 fallback policy 均須明確 |
| `glb-lossless-fallback` | 第三方 importer 相容優先 | 保留標準 uncompressed bufferView 作 fallback；接受較大檔案，不以壓縮率犧牲可讀性 |

### 3.1 GLB 資料布局

- 使用 GLB binary container，不使用將整份 binary 轉成 Base64 的 `.gltf` JSON-only transport。
- JSON chunk 只保存 scene/node/mesh/material/skin/animation/accessor/bufferView/extension metadata；大陣列進 BIN chunk。
- Mesh attributes 和 index buffers 以 bufferView/accessor 表示；同一個 immutable geometry/texture/asset 只保存一次，透過 node/mesh/material references 重用。
- Position、normal、tangent、UV、color、joint indices、weights、morph deltas、animation channels 各自具有明確 dtype、component count、count、offset、stride、normalization 和 semantic。
- 在合法且有益時，index 選擇最小型別：最大 index 可由 16-bit 表示才使用 unsigned short，否則使用 unsigned int；不得截斷 index。
- Joint indices/weights 不可為了配合舊 exporter 而在 native core 只保留四個 influence。glTF writer 應以標準 `JOINTS_n/WEIGHTS_n` sets 表達已核准的影響數；Blender 對多組 influence 的匯入結果要有獨立測試。
- Node hierarchy、skin joint order、inverse bind matrices、TRS/matrix conversion、coordinate handedness、unit 和 winding 都必須由 interchange contract 明確指定；不得依賴當前 Three.js object defaults。
- Numanoit-specific identifiers/annotations 放在 glTF `extras` 或標準允許的 custom properties；不得把必要 geometry/material semantics 只放進 extras。Blender 儲存再匯出後是否保留每個 extras field，仍需逐類測試。
- Morph targets 初期採一般 glTF accessor；只有確認 Blender importer 對 sparse accessor、quantized morph 和 meshopt morph views 的讀取行為後，才開放更激進的 sparse representation。

### 3.2 Quantization 與 meshopt

`KHR_mesh_quantization` 可以讓部分 mesh attributes 使用 8/16-bit component types，以 mesh-local range/grid 交換 precision 和 transmission size。這是 **資料表示本身變緊湊**，不等同 gzip。需要為每個 attribute 定義 inverse transform、range、rounding、maximum reconstruction error 和 visual regression；不同 mesh 可選不同精度，不能對全場景套用一個猜測的 scale。

`EXT_meshopt_compression` 在 glTF 的 bufferView 層級針對 attributes、triangle/index data、morph targets 和 animation payload 做專用 bitstream encoding；它能利用一般 gzip/DEFLATE 不易識別的資料冗餘。KHRonos spec 同時允許對 meshopt bitstream 再套一般 DEFLATE，但這是否有額外收益必須量測，不能預設雙層壓縮更好。

Numanoit 的工程限制是純 C11 runtime，不可把 C++/WASM/JavaScript decoder 變成核心 runtime dependency。故：
- 初始 `glb-core` exporter 只需 C11 writer，輸出標準 Float32 GLB。
- C11 quantization writer 可作下一步，因為它主要是有界數值轉換及 accessor metadata。
- meshopt output 只有在找到或完成符合規則的 **C11 encoder**、完成 license/source audit 並通過 Blender 5.3 import tests 後，才納入 Numanoit runtime。不可直接以 C++ meshoptimizer library 違反 C11 限制。
- 若無合規 C11 meshopt encoder，仍可產生 Blender 可讀的 core GLB；不應為壓縮率而引入不符合限制的 runtime。
- 不將 `KHR_draco_mesh_compression` 列入第一輪 exporter。

## 4. Native `.numanoit` project 的侵略性資料布局規劃

本節規劃的是 Numanoit 自身編輯資料，不要求 Blender 解析。不要把 project file 和 GLB interchange 合併成同一 schema。

### 4.1 Metadata 與 bulk data 分離

Metadata／低頻率資料保留結構化 manifest（例如 JSON 或明確的 versioned records）：
- project UUID、schema version、application version；
- scene/object stable IDs、名稱、visibility、material assignment；
- asset references、provenance/license IDs；
- unit/coordinate profile、feature flags、migration history；
- 每個 binary chunk 的 type/version/dtype/shape/stride/count/offset/length/hash/compression mode。

Bulk numeric data 不使用 JSON number arrays，也不使用 Base64 string：
- positions/rest positions、normals/tangents、UV/color；
- triangle indices、topology、mesh groups；
- joint parent/control-frame arrays、TRS、inverse-bind matrices；
- CSR skin offsets / joint indices / weights；
- morph basis/deltas、shape coefficients、corrective tables；
- hair guides/links/lock groups；
- cloth pattern/seam/vertex/constraint data；
- animation timestamps/value arrays；
- texture/image payload、bake cache 和 thumbnail。

### 4.2 Typed-array / section contract

每個 block 應能獨立尋址和驗證，descriptor 至少需有：
- stable block ID、semantic/type、schema version；
- scalar type（U8/I8/U16/I16/U32/I32/F32/F64；暫不假設所有 host endian）；
- dimensions/count、component count、element stride、byte length；
- little-endian encoding、alignment、offset；
- stored size、uncompressed size、codec/mode；
- checksum/hash 和 optional content-addressed identity；
- precision profile / quantization parameters（只有該 block 是有損時）。

所有 offset/length 的加總與乘法須用 overflow-safe 檢查；驗證 offset 不重疊、不越界、alignment 符合 descriptor、typed view 長度吻合，之後才建立 borrowed span。不能依檔案提供的 count 直接 malloc 未限制的 array。

建議 native runtime 的資料以 SoA/CSR/flat arrays 為主，不採 per-object/per-vertex object graph。對每類 kernel 由 caller-owned workspace 重用 scratch；file representation 不必和所有 runtime kernel layout 相同，但轉換步驟須可量測、可測試。

### 4.3 Redundancy removal 優先於 generic compression

按以下順序減少 bytes：

1. **Deduplicate**：相同 immutable asset 以 SHA-256/content ID 存一份，多個 nodes/materials 引用同一 block；hash 用於 identity/integrity，不可冒充 compression。
2. **Remove derived data**：可低成本、確定性重建的 normals/tangents/bounds/BVH/cache，不應自動重複保存；但若為重現使用者 bake/避免 expensive solve 而保存，需以 block policy 明確標示。
3. **Use compact scalar types**：數量上界能證明時使用 U16 indices、U8 flags/masks、I16 bounded deltas；不能因當前樣本恰好 fit 就硬截斷。
4. **Use sparse structures where data is actually sparse**：variable-length skin influences 用 CSR；稀疏 morph/shape deltas、mask、contact map 可用 sparse indices 或 RLE，但需保留明確的 zero/default semantics。
5. **Exploit shared structure**：同一 topology、多個 material/pose 共用 mesh block；static/rest data 與 per-frame changing channels 分離；animation 用時間和值 arrays，不複製整個 scene object graph。
6. **Quantize only with explicit error budgets**：位置、法線、quaternion、UV、morph 和 cloth/hair cache 分別定義 error metric；不要一個 quantization scale 通吃。
7. **Then compress**：只有在已去除 schema redundancy 後，對仍具有 byte-level redundancy 的 block 使用 compression。

### 4.4 Compression policy by payload

| Payload | 建議 |
|---|---|
| JSON/text manifest、CSV、少量 metadata | 可用 DEFLATE；若放在 ZIP entry，level 1 通常先作 latency baseline，之後以量測決定 |
| Raw Float32/F64 arrays | 先評估 quantization/sparse/delta representation；再測 DEFLATE。不得直接用 cache codec 覆寫 authoritative state |
| Mesh attributes / indices / morph / animation（GLB） | core GLB first；進一步使用 glTF quantization/meshopt，受 Blender importer 和 C11 encoder gates 限制 |
| PNG/JPEG/WebP/EXR/已壓縮 GLB/ZIP | 預設 STORE/no additional deflate；除非實測確有收益 |
| Runtime solver state/workspace | 不壓縮；保持自然 aligned arrays，避免每步 encode/decode |
| Bake/preview/cache | 可用 block compression 和 bounded quantization；需有精度、random-access、cache invalidation 和 fallback tests |
| Hair/cloth specialized data | 只有確認 distribution、error tolerance、consumer 和 writer/reader 對稱後才使用專用 codec |
| Reproducible source / license / user data | 不因 compression/optimization 改變 provenance、notice 或 redistribution constraints |

### 4.5 Container choice：先保留可審核的 archive，再以量測決定是否換 container

第一版不應只為了「不用 ZIP」就重新發明 archive parser。可行基線：
- `.numanoit` 先使用 versioned archive/container，manifest + named blocks；每個 entry 能選 STORE 或 DEFLATE。
- 不可將 ZIP level 1 套用所有 entries；已壓縮檔案用 STORE，raw numeric arrays 才評估 compression。
- 若之後證明 ZIP central directory、whole-file loading、duplicate paths 或 random access 是實際瓶頸，再評估固定 header + section directory 的自有 chunk container（64-bit offsets/lengths、per-block codec、checksum、atomic rewrite）。需要以真實 profile 證明它比 ZIP 更值得維護。
- 讀取端保留 bounded reader、duplicate/path/traversal rejection、entry and aggregate limits、schema migration、hash validation、atomic save；不能因自有 container 而省略安全檢查。
- 初始 Humanoit importer 若核准，仍為 read-only compatibility path；其 ZIP/JSON schema 和 Numanoit native format 不共用 version number 或 type tags。

## 5. Codec 和 runtime dependency 約束

- `fflate` 是 Humanoit JavaScript project 的 ZIP/gzip/DEFLATE utility；不是 Numanoit C library，也不會因 Numanoit 有 compression requirement 而成為 runtime dependency。
- `pako` 的已確認 Humanoit consumer 是 Companion archive repack path；Numanoit 初始 native runtime 不依賴 Companion/pako。
- `IMPLEMENT_DETAIL.md` 目前的 zlib 是 C11 runtime 可評估的 gzip/raw-DEFLATE candidate；尚未完成 version/source/license/build/PE-import audit，不表示已核准採用。
- ZIP parser/writer、zlib wrapper、SHA-256、JSON parser 需分別定義 API/ownership/error/resource limits；不要把 archive parser 和 compression codec 封成一個無法測試的巨型 class。
- Compression decode 必須限制 uncompressed size、ratio、block count 和 output allocation；所有 corrupt/truncated/overflow/unsupported-version paths 均須可恢復錯誤。

## 6. Acceptance gates（未完成前不宣稱格式完成）

### F0 — Source evidence
- 完成 Humanoit project/archive writer/reader、所有 hair/cloth/pose/motion binary producers/consumers、GLB extensions、asset manifest 和 migration chains。
- 對每種 payload 記錄 source pin、owner、consumer、用途、lossless/lossy、精度、license。
- `fflate` search results 不算完整 consumer graph；需逐項追 direct/indirect callers。

### F1 — Format contract
- 凍結 `.numanoit` manifest/chunk schema、endianness、offset/alignment、typed-array types、compression per-entry policy、migration、security limits。
- 凍結 GLB core profile、coordinate/unit/winding、skin influence、morph/animation、extras、extension allow-list。
- 分開 native authoring round-trip 和 Blender interchange round-trip。

### F2 — C11 codec / reader / writer
- Pure C11 parse/write/quantize/dequantize/deflate wrappers；沒有 C++、Node、Python、browser、WASM runtime。
- Debug/Release 同等驗證；所有 allocations 有上限；errors 和 ownership 按 `IMPLEMENT_DETAIL.md`。
- 不在本 gate 引入 MHR private assets、FMR1 或未授權 Humanoit model data。

### F3 — Golden fixtures / correctness
- Empty, single triangle, multi-material, shared asset, high-index mesh, multiple skin influences, morph, animation, large texture, hair cards, garment static mesh。
- Malformed/truncated files、duplicate block IDs、overlapping offsets、bad alignment、bad hashes、oversized uncompressed sizes、integer overflow、unsupported codecs/versions。
- Exact binary round-trip where lossless; explicit maximum-error and visual regression where lossy.
- `.glb` fixtures 在 Blender 5.3.0 實際 import；檢查 geometry counts、material/texture、UV、skin、morph、animation、extras，並讓 Blender 另存再讀回作 interoperability test。

### F4 — Compression / storage benchmark
同一組 synthetic fixtures 和之後明確 licensed/user-owned fixtures，比較：
- raw bytes、stored bytes、compression ratio；
- encode/decode wall time、peak transient memory、allocations；
- random block read、完整 project load/save latency；
- Blender import latency和 post-import geometry/material parity。
每筆結果記錄 CPU、OS、compiler/build、codec version/level、data fixture hash、sample count、warm-up 和 percentile。未實測前不預測壓縮率或速度。

## 7. Source references

### Humanoit 1.4.0 pinned source

- [Project storage / ZIP writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [Project ZIP worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-zip-worker.js)
- [Project archive validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [Legacy body archive reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [Body archive writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-body/archive.mjs)
- [Epic archive reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/archive.js)
- [Editable-state binary reader/writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [Hair binary HAI1–HAI5](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [Hair lock motion L1 codec](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/codec.js)
- [Dynamics frame cache](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/cache.js)
- [Pose solver table decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/decode-solver.js)
- [Stocking contact mask decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/stocking-pack.js)
- [Assembly/export ZIP policy](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/export.js)

### Blender and Khronos specifications

- Blender Foundation, [Blender 5.3 release page](https://www.blender.org/releases/5-3/) — initial release 2026-11-10; accessed 2026-12-29.
- Blender Manual, [glTF 2.0 Import/Export 5.3](https://docs.blender.org/manual/en/5.3/addons/scene_gltf2.html) — importer features/extensions; accessed 2026-12-29.
- Khronos Group, [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) — accessors, bufferViews and GLB container; accessed 2026-12-29.
- Khronos Group, [KHR_mesh_quantization](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_mesh_quantization/README.md) — quantized vertex attribute component types; accessed 2026-12-29.
- Khronos Group, [EXT_meshopt_compression](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/EXT_meshopt_compression/README.md) — per-bufferView geometry/animation compression modes and filters; accessed 2026-12-29.
- Khronos Group, [KHR_draco_mesh_compression](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_draco_mesh_compression/README.md) — importer fallback/required-extension considerations; accessed 2026-12-29.

## 8. 本輪 evidence boundary

- 已檢查 Numanoit 現有文件 contract 和 Humanoit 1.4.0 的上述代表性 writers/readers/callers。
- Humanoit tree 有 3,097 entries；本輪對 tree 作完整遞迴列舉與分類，但只閱讀了任務相關 representative source files 和搜尋命中，並未逐一閱讀所有 3,097 files。整體 call graph、GLB extension usage、全部 asset producers/consumers 仍為 PARTIAL。
- Blender 5.3 manual 的 extension list 是文件證據，不等於本輪實際執行 Blender 匯入測試。
- 沒有執行 Numanoit C11 encoder/decoder、沒有建立 project fixture、沒有 size/time benchmark、沒有做 Blender round-trip。
