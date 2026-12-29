# Numanoit 檔案格式與外部轉檔政策

狀態：**政策已核准；native schema 仍 PROPOSED；converter 尚未實作。**

本文件保留 Humanoit legacy formats 的 source evidence，並定義 Numanoit 自身的檔案責任。政策優先於舊版設計草案：**Numanoit 本身完全不提供壓縮或解壓縮，也不使用 JSON 作為 native project／settings／index／cache／internal-message schema。** 原先 ZIP/DEFLATE、gzip、zlib、meshopt、專用 cache codec、quantization-for-size 和 compression benchmark 的候選方案全部撤回，不得沿用舊章節當成尚待採用的 runtime feature。JSON 僅允許出現在外部標準強制的互通邊界（目前為 GLB 2.0），或經獨立核准的離線 legacy converter 輸入端；核心政策見 `WORKING_RULES.txt`。

## 1. 三種不同目的的檔案

1. **Numanoit native project**：保存完整、可編輯的 Numanoit authoring state，使用 versioned binary records、raw typed data blocks 和 references；native app 只讀寫未壓縮 binary/raw content，不保存 JSON。
2. **Blender interchange**：使用 glTF 2.0 GLB core 表達標準 mesh/material/skin/morph/animation subset；GLB 2.0 強制要求 JSON chunk，因此 JSON 僅在 GLB import/export boundary 存在，讀入後立即轉成 native arrays，輸出時由 native arrays 生成；它不取代 native project。
3. **Legacy conversion / external backup**：舊 Humanoit project 或需要壓縮保存的完整 project，由獨立 converter / 使用者外部工具處理。外部 7-Zip 可包裝／展開標準 archive；Numanoit editor 不讀取 7z archive，也不啟動 7-Zip。

SHA-256、schema validation、content addressing、atomic save 是完整性與安全機制，不是 compression。CSR、typed arrays、index tables 是資料語意／layout；不得與 entropy codec 混淆。

## 2. Humanoit 1.4.0：已確認的 legacy format evidence

Source pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4。本節描述 legacy behavior，不代表 Numanoit 要實作相同 codec。

| Format / path | Source evidence | 實際性質 | Numanoit decision |
|---|---|---|---|
| .humanoit project | src/app/storage.js::projectFiles/bundle/readProject、src/app/project-zip-worker.js、src/platform/project-file.js | ZIP 封裝 project JSON、sidecars 與 assets/<sha256>；reader 做 path/count/size/hash validation | Numanoit 不讀寫此格式；僅在另行核准的 offline converter 輸入端讀取必要欄位，轉成 native binary；未核准即排除 |
| FRMA v1 | services/character-body/archive.mjs::encodeBody、src/epic/archive.js::readArchive | JSON descriptor + aligned little-endian typed-array slices，外層 gzip | 不納入 runtime；如有核准的合法 sample，可離線拆外層並研究 schema |
| FMR1 | scripts/body/pack.py、src/body/archive.js | historical/private MHR-derived package | 依 WORKING_RULES 排除；不得下載、解析或轉換 |
| State binary | src/state/binary.js | versioned little-endian state serialization | 只參考明確欄位／版本設計；不代表 Numanoit 應照搬 |
| HAI1–HAI5 | src/hair-studio/import.js | typed-array hair asset layout | 只作來源 evidence；需追完整 writer/reader/consumer 才可設計 native hair schema |
| Hair L1 | src/hair-studio/locks/codec.js | per-key sparse/alias + Int16 quantized motion cache | 不移植為 Numanoit cache codec；不得將量化 cache 當 authoritative solver state |
| Dynamics cache | src/dynamics/cache.js | per-frame position quantization + Float32 channels + DEFLATE blocks | 不移植 quantization/DEFLATE block codec；先研究是否直接 raw 保存或重算 |
| Pose solver table | src/posing/decode-solver.js | Base64 → gzip → typed arrays | 追 writer/generator；若資料需要採用，轉成 raw arrays，不移植 gzip |
| Stocking mask | src/clothing/stocking-pack.js | skip/count/data sparse spans | custom sparse layout 仍需追 writer/consumer；不把它稱為 generic compression |

現有 source audit 只閱讀上述代表性 writer/reader 和部分 callers；並未閉合所有 binary producers、asset manifests、migration chains 或間接 consumer。

### 2.1 已知 project ZIP limits 只屬 legacy security evidence

Humanoit src/platform/project-file.js 的 source 顯示 compressed input 上限 256 MB、expanded aggregate 上限 350 MB、最多 256 entries，並對特定 JSON/thumbnail/asset paths 設定單檔限制。這些數字不能直接當作 Numanoit native format contract；若獨立 converter 使用外部解壓縮工具，仍需在解壓前後採取自身的資源限制和驗證。

## 3. Blender-facing GLB 2.0 profile

第一個 interchange baseline 定為 **glTF 2.0 core GLB，不要求任何 compressed extension 或 quantization extension**。

- 使用標準 scene/node/mesh/accessor/bufferView/material/texture/skin/morph/animation fields；Numanoit-specific optional annotations 可放 extras，不能把必要的 scene semantics 只藏在 extras。
- 頂點與 animation numeric accessors 使用明確、可核對的原生 component types；第一版採 Float32 attributes 和標準 index types。
- 不輸出 EXT_meshopt_compression、KHR_meshopt_compression、KHR_draco_mesh_compression 或需要專用 decoder 的 extension。
- 第一版不採 KHR_mesh_quantization 作為縮小檔案的方式；需要量化表示的 feature 另作明確產品決策，不可在「不壓縮」政策下暗中加入 bit-packing。
- PNG/JPEG 等已由使用者提供的 image bytes 可以原樣引用／保存；Numanoit 不重新編碼或壓縮圖片。
- Node hierarchy、skin joint order、inverse bind matrices、TRS/matrix conversion、coordinate handedness、unit、winding 和 interpolation 必須由 interchange contract 明確指定。

GLB 是 interchange，不是 native project archive；Blender import/export compatibility 仍須實際 executable fixtures 驗證。Blender manual 列出某 extension 不等於 Numanoit 已支援它。

## 4. Native .numanoit raw-data design

本節所有 schema 仍是 PROPOSED。**不設 codec、compression mode、compressed size、uncompressed size 或 compression ratio 欄位。**

### 4.1 Metadata 與 bulk data 分離

Metadata 使用 versioned binary records（directory project 的 index/manifest 亦為 binary）；不得使用 JSON、JSON number arrays 或 Base64。
- project UUID、schema version、application version；
- scene/object stable IDs、名稱、visibility、material assignment；
- asset references、provenance/license IDs；
- unit/coordinate profile、feature flags、migration history；
- each block 的 semantic/type、schema version、dtype、shape/count、stride、offset、byte length、alignment、endianness、hash。

Bulk data 直接保存 raw bytes：
- positions/rest positions、normals/tangents、UV/color；
- triangle indices、topology、mesh groups；
- joint parent/control-frame arrays、TRS、inverse-bind matrices；
- CSR skin offsets / joint indices / weights；
- morph basis/deltas、shape coefficients、corrective tables；
- hair guides/links/lock groups；
- cloth pattern/seam/vertex/constraint data；
- animation timestamps/value arrays；
- original texture/image bytes and thumbnails；
- authoritative state and any retained raw bake data.

### 4.2 Typed block contract

每個 block 至少明訂：
- stable block ID、semantic/type、schema version；
- scalar type（U8/I8/U16/I16/U32/I32/F32/F64）；
- dimensions/count、component count、element stride、byte length；
- little-endian encoding、alignment、64-bit offset；
- SHA-256/content identity；
- owner and lifetime after read.

所有 offset/length 的加總與乘法必須 overflow-safe；檢查 ranges 不重疊、不越界、alignment 合法、typed span 長度吻合後才建立 views。不得依檔案 count 直接進行無界 allocation。原生 writer 保存的就是 raw data，不會在 write path 呼叫 compressor。

SoA/CSR 可用來忠實表示 sparse data，前提是其索引、zero/default semantics 和 ordering 明確。不得使用 run-length、dictionary、bitstream、delta/entropy codec 或 lossy quantization 僅為縮小檔案。

### 4.3 移除 representation overhead，而不是壓縮 bytes

允許的格式設計工作：
1. Native metadata/state 一律不用 JSON；numeric data 不用 JSON number arrays 或 Base64，改用 raw typed blocks。
2. 以 SHA-256 reference 去重 immutable assets；hash 不會改變 payload bytes。
3. 避免保存可低成本且確定性重建的 derived data，但不得丟棄使用者 authoritative edits。
4. 按實際最大 count 選擇可證明足夠的 U16/U32 indices；不可依當前 sample 猜測上界。
5. 使用 CSR 表示語意上稀疏的 influences/morph/contact rows；這是資料結構，不另套 codec。
6. 保留 original image bytes；solver authoritative arrays 使用原定 precision，不量化。

不允許的 bytes-reduction path：ZIP/GZIP/DEFLATE、LZ 系列、zlib、meshopt/Draco、custom compression、cache-specific Int16 packing、quantization solely for file-size reduction、RLE、implicit lossy delta encoding。

### 4.4 Payload storage policy

| Payload | Native policy |
|---|---|
| Manifest / metadata | fixed/versioned binary records；raw 保存；不使用 JSON text |
| Float32/F64 solver arrays | 原精度 raw blocks；不得自動 quantize/compress |
| Sparse geometry / influences | explicit CSR arrays + raw values |
| GLB mesh/skin/morph/animation | glTF 2.0 core accessors；不使用 compressed extension |
| PNG/JPEG/EXR/source textures | 原始輸入 bytes 原樣保存；Numanoit 不重新編碼 |
| Preview / bake cache | 不移植 legacy compressed/quantized cache codec；可 raw 保存或確定性重算 |
| External backup/archive | project 關閉並 flush 後，由使用者在外部 7-Zip 等工具建立；Numanoit app 不讀取／啟動它 |

### 4.5 Native project container decision remains open

不使用 ZIP/7z 作為 Numanoit runtime container，也不在 C11 runtime 寫 archive codec。待 F0/F1 source evidence 完成後，才在下列兩種 raw storage 方式中決定：
- directory-based project：binary index/manifest records + named raw block files；
- single-file uncompressed container：固定 header + section directory + raw blocks。

選擇依 random access、atomic save、migration、crash recovery、large file handling 和 path security 需求；不是依 compression ratio。外部 7-Zip 可在 project 已關閉後對整個 directory 或 single file 做備份包裝。

## 5. Legacy conversion：獨立 script + external 7-Zip

Numanoit editor 不直接開啟 .humanoit、7z archive、gzip payload 或 Humanoit private project。若日後決定提供 legacy conversion，需另立 offline tool：

1. 使用者明確指定 source project、7-Zip executable path 和 destination；不假設 7-Zip 安裝位置。
2. Script 透過 process API 以 argument list 啟動 7-Zip，避免 shell command concatenation/injection；記錄 tool version、exit code 和 input hash。
3. 先解壓到新建且權限受控的 temporary directory；不得直接使用 archive member path 寫入使用者目標目錄。
4. 驗證 file count、total expanded bytes、per-file bytes、path normalization、duplicate names、symlinks/reparse points、expected files、hashes 和 schema version；失敗即丟棄 temp output。
5. 完成 extraction 後，再由獨立 semantic converter 讀取 Humanoit legacy JSON documents/sidecars/asset references，只映射不可推導且核准保留的資料，轉成中介 binary/raw schema；不得把 JSON schema 帶入 Numanoit runtime 或 native project。schema conversion 不是 7-Zip 功能。
6. 產生 Numanoit native project 後，使用 Numanoit raw schema validator / independent validator 驗證；不修改原檔。
7. 對失敗轉換保留原檔，產生明確 diagnostic；不得部分覆寫有效 native project。

**7-Zip 只能處理它支援的標準 archive/compression layers。** 它不會自動理解 Humanoit object semantics、project migrations、L1 hair motion、quantized dynamics cache、custom sparse codecs、meshopt/Draco bufferView formats 或任何自訂 bitstream。這些路徑必須各自找到合法 source、writer、reader、fixtures，另行做 decoder/transformer，或標為 EXCLUDED。FMR1/MHR private data 仍按 WORKING_RULES 排除。

此 converter 現在只是規劃；尚未建立 script、測試、下載或安裝 7-Zip，也未承諾支援所有 Humanoit project version。

## 6. Acceptance gates

### F0 — Complete legacy format evidence
- 逐一追完 required workflows 的 writer/reader/generator/consumer/migration paths。
- 對每個 payload 記錄 source pin、owner、producer、consumer、schema/version、raw/encoded layers、precision/lossiness、license。
- 列出所有 built-in/package GLB extension manifests；不能只依 Vite prebundle 或 manual extension list 推論實際使用。
- 所有未讀 custom codec 要標明 UNSUPPORTED/PENDING，不從名稱猜測。

### F1 — Raw native format contract
- 凍結 binary manifest/index records、raw block schema、endianness、alignment、offset、typed arrays、migration、hash、atomic save/security rules；native metadata 不得退回 JSON。
- 明訂 directory project 或 single-file uncompressed container，不能含 codec fields。
- 凍結 GLB core allow-list、coordinate/unit/winding/skin/morph/animation rules；不含 compression extensions。
- Converter schema 與 native schema 分離。

### F2 — C11 raw reader/writer
- 只實作 binary record/raw block I/O、bounded schema validation、hash、atomic save；不得加入 JSON parser/serializer、archive parser、encoder/decoder/compressor/decompressor。
- Debug/Release 同等驗證；所有 allocations 有上限；errors/ownership 按 IMPLEMENT_DETAIL.md。
- 不在 Numanoit core 讀取 legacy compressed archives。

### F3 — Golden fixtures / correctness
- Empty/single triangle/multi-material/shared asset/high-index mesh/multiple skin influences/morph/animation/hair arrays/garment arrays。
- Malformed/truncated files、duplicate block IDs、overlapping offsets、bad alignment、bad hashes、oversized counts、integer overflow、unsupported schema versions。
- Raw lossless block round-trip；GLB core fixtures 在 Blender executable 實際 import/export/readback。
- Legacy converter 若另行核准，為 extraction limits、path traversal、duplicate file、invalid schema、hash mismatch、partial failure 建立獨立 tests。

### F4 — External archive workflow (not a Numanoit runtime gate)
- 僅在決定交付 legacy converter 時執行；測試 7-Zip tool discovery/version、argument safety、exit status、temporary workspace cleanup、resource limits、semantic conversion 和 round-trip。
- 不做 Numanoit compression ratio/throughput benchmark；不把外部工具性能寫成 Numanoit feature result。

## 7. Source references

Humanoit 1.4.0 pinned source:
- [Project storage / ZIP writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [Project ZIP worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/project-zip-worker.js)
- [Project archive validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [FRMA writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-body/archive.mjs)
- [FRMA reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/archive.js)
- [Legacy FMR1 reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [Editable-state binary](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [Khronos glTF 2.0 / GLB specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) — GLB 2.0 requires a JSON chunk as its first chunk; this is an external interoperability exception, not a native Numanoit schema.
- [Hair HAI formats](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [Hair L1 cache codec](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/codec.js)
- [Dynamics cache](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/cache.js)
- [Pose solver table decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/decode-solver.js)
- [Stocking mask decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/stocking-pack.js)

Blender / Khronos references:
- Blender Foundation, [Blender 5.3 release page](https://www.blender.org/releases/5-3/).
- Blender Manual, [glTF 2.0 Import/Export 5.3](https://docs.blender.org/manual/en/5.3/addons/scene_gltf2.html).
- Khronos Group, [glTF 2.0 specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html).
- Khronos Group, [EXT_meshopt_compression specification](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Vendor/EXT_meshopt_compression/README.md) — historical reference only; not supported by Numanoit.

## 8. Evidence boundary

- Humanoit tree census is complete for the pinned 3,097 entries, but only representative source files were inspected; global audit remains PARTIAL.
- Legacy format facts are source findings, not Numanoit implementation decisions.
- No converter script has been created or executed; no 7-Zip invocation or test has occurred.
- No Numanoit C11 reader/writer, compression code, GLB exporter, fixture or benchmark exists.
