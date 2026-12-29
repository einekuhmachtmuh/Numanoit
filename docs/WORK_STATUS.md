# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪開始時 live main HEAD：`6a9a65103f376a09b0276d14827bbb410544a723`
本輪開始時 SHA 僅為 baseline；每次啟動仍須重新查詢 GitHub live ref/tree。

## 1. 一句話狀態

**Option B 已核准；Humanoit 全 repository source audit 尚未完成，SOURCE_DECOMPOSITION_PLAN.md §8 global readiness gate 仍關閉；Numanoit production C11/HLSL/runtime/build/test implementation 尚未開始。**

## 2. 已核准且不可自行變更的決策

- Option B：分階段建立 native character editor。
- Hair grooming 與 Clothing pattern/sewing 是長期必要核心，但排在第一個 body/editor milestone 之後；不可因早期 slice 延後而降為 optional。
- MHR 方向是 source-code algorithm reimplementation；不下載 MHR model assets、不引入 MHR NPZ/FBX/FMR1 parser/packer、不宣稱 MHR real-model parity。
- Numanoit 不提供 compression/decompression、archive codec、specialized cache bit-packing 或 quantization-for-size。Native project / initial GLB profile 採 raw uncompressed data；legacy archive 若獲准轉換，只能由獨立 offline converter + 使用者自行安裝的 7-Zip 處理標準封裝層。
- Target：C11 + Win32 + D3D11.1 Feature Level 11_1 + SM5.0 + MSYS2 UCRT64 build + MSYS2-independent Windows PE runtime。
- D3D11 immediate context 只由 renderer owner thread 操作。

## 3. Repository 與 source baselines

- Numanoit：本輪開始時 main HEAD 為 `6a9a65103f376a09b0276d14827bbb410544a723`；本輪新增規則與 inventory commits 為 `65df621c1e6ad0ee6882c0e83f903bbc9ccc93ad`、`3935b6f09c84904cd64df6781ad7b2b1160864c9`。Humanoit Hair audit 的既有 source-document commit 為 `d81329934c8d88f8b5c0356de22f416925937dd8`。本狀態頁與本輪 log/report 亦會更新；請勿以本文件代替 live ref 查詢。
- Humanoit：1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- Meta MHR：v1.2.2，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：v0.1.114，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Eigen source analysis：5.0.1 tag commit `bc3b39870ecb690a623a3f49149a358b95c5781d`；Momentum CMake accepts 5.0.x, while pinned pixi environment resolves 5.0.1.
- Humanoit recursive tree census：3,097 entries（159 directories、2,938 blobs），未截斷；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`。
- `SOURCE_FILE_INVENTORY.csv` 共 3,097 rows：159 個 directory object 已標 TREE_TYPE_VERIFIED；2,938 個 blobs 中 47 個已完整讀取並標 CONTENT_VERIFIED，另 2,891 個仍為 NOT_READ_IN_CENSUS。整份 inventory 尚未完成 content-verified classification。

## 4. Audit coverage（權威狀態見 SOURCE_DECOMPOSITION_PLAN.md §5）

| Workstream | 目前狀態 | 核心缺口 |
|---|---|---|
| SD-0 tree census | INVENTORY COMPLETE；159/159 directories TREE_TYPE_VERIFIED；47/2,938 blobs CONTENT_VERIFIED；semantic role verification PARTIAL | 其餘 2,915 blobs 的內容角色、source-to-feature mapping、generated/vendor classification、asset/license |
| Application / Editor / Workspace | PARTIAL | 所有 UI event/command、MCP permission、switch races、settings、worker edges |
| Body / MHR / Momentum / Epic | PARTIAL | 完整 callers、model-data provenance、shape-finish branches、independent fixtures |
| Rig / Pose / Motion | PARTIAL | 全 IK/retarget/clip/export callers 與數值 oracle |
| Dynamics | PARTIAL | 完整 engine state machine、參數 provenance、所有 callers/edge cases |
| Hair | INITIAL SAMPLE（已新增 §16.3 lower-layer trace） | 完整 guide→groom→render→motion→storage→export→test workflow；多數資料 lineage、cache/schema、全 callers、所有 backend 與 independent oracles 尚未閉合 |
| Clothing | INITIAL SAMPLE | 完整 pattern/seam/garment/drape/solver/material/persistence workflow |
| Head / Face / Portrait / Skin | INITIAL SAMPLE | 完整 sculpt、landmark、material、texture、animation graph |
| Conform / Scan / Auto-align | INITIAL SAMPLE | fitting solvers、worker/data/provider graph |
| Studio / Renderer / Shaders | INITIAL SAMPLE | 所有 GLSL materials/passes、texture/light/shadow/SSS dependencies |
| Platform / Storage / Formats | PARTIAL | every schema migration、asset producer/consumer、GLB extension、filesystem edge cases |
| Automation / Services / Companion / MCP | INITIAL SAMPLE | tool schemas、auth/session、service protocols、external executables |
| Scripts / Tests / Assets / Rights | INITIAL SAMPLE | 全檔案分類、independent test/oracle mapping、asset provenance |

Hair 於 2026-12-29 新增的 §16.3 只追查 frame transport、Hybrid lock solver、dense guide solver、contact/friction primitives、部分 workers/callers/tests；Hair 仍為 INITIAL SAMPLE，沒有提升為完整或可實作規格。兩個 solver 的 timestep 分別為 1/60 與 1/120，演算法不同，不得合併推論。列出的 tests 僅讀取，未執行。

Companion/MCP 已新增一輪 source-boundary sample：讀取 Companion HTTP server/pairing/native probes、browser client、projects adapter/service、MCP bridge、release/build/update/unpack 及 Windows/macOS launcher/setup；另檢查多個 Companion test declarations。HTTP bearer pairing 與 MCP WebSocket challenge/proof 是不同協定；Companion Projects 是 adapter，實際 filesystem service 位於 services/projects.mjs。Companion/MCP 仍屬 INITIAL SAMPLE／optional integration plane；測試只讀未執行，NeDO／speech solver internals、所有 service callers 和 rights/feature parity 尚未閉合。

**Global gate 尚未通過。** 不得因單一 subsystem 文件已很詳細而開始任何 production C11/HLSL/Win32/D3D/runtime/build/test implementation。允許的工作限於 source research、文件重組、設計規格與獨立手算 fixture specification。詳見 SOURCE_DECOMPOSITION_PLAN.md §8。

## 5. Native implementation / execution state

- Numanoit C source/header：NOT STARTED。
- HLSL / CSO / renderer / Win32 runtime：NOT STARTED。
- build script / UCRT64 build：NOT STARTED。
- Executable tests：NOT STARTED；`N1_CORE_FIXTURES.json` 是 specification，`implementation_execution=NOT_RUN`，tolerances 尚未 calibration。
- Windows/D3D11 runtime、PE import audit、Blender executable round-trip、7-Zip converter、benchmark：NOT RUN。
- No MHR/private model assets or Humanoit assets downloaded for this project.

## 6. 下一步（依序）

1. 繼續完成 SD-0：目前只核實 23/2,938 blobs；逐檔讀取其餘 2,915 blobs 並建立 feature/source/test/asset/license mapping，不可把 role_candidate 當成已驗證角色。
2. 完成 SD-1 Application/Editor/Workspace 的 commands/events/settings/session/worker/caller closure。
3. 完成 SD-8 所需 format writer/reader/migration/GLB extension/asset provenance closure。
4. 依 SOURCE_DECOMPOSITION_PLAN.md 的 work package order 收斂 Hair、Clothing、Head/Face、Rig/Pose/Dynamics、Renderer、Services、Tests/Rights。
5. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。

## 7. 文件入口

- 啟動順序、任務路由與 no-duplicate-analysis rule：[DOCUMENT_MAP.md](DOCUMENT_MAP.md)。
- Humanoit 下游 source evidence 索引：[SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。
- 全 repository coverage/gate：[SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- 歷史與本輪研究過程：[WORK_LOG.md](WORK_LOG.md)；最近交接：[LAST_WORK_REPORT.md](LAST_WORK_REPORT.md)。
