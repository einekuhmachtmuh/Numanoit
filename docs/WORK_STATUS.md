# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
前一完整工作批次的 task-start live main HEAD：`e526c4ecb3e7b7925aeedf3675e13ab1c8d8a90d`。
本次續查開始時 live main HEAD：`03d1b1a0c0b17df7e0805659e7915606ae75348b`；其後僅提交 source-audit / inventory / plan / index / work-log / status documentation commits。
- 以上兩個 SHA 分別記錄前一批次起點和本次續查起點；每次重新啟動仍須查詢 GitHub live ref/tree。
本輪開始時 SHA 僅為 baseline；每次啟動仍須重新查詢 GitHub live ref/tree。

## 1. 一句話狀態

**Option B 已核准；Humanoit 全 repository source audit 尚未完成，SOURCE_DECOMPOSITION_PLAN.md §8 global readiness gate 仍關閉；Numanoit production C11/HLSL/runtime/build/test implementation 尚未開始。**

## 2. 已核准且不可自行變更的決策

- Option B：分階段建立 native character editor。
- Hair grooming 與 Clothing pattern/sewing 是長期必要核心，但排在第一個 body/editor milestone 之後；不可因早期 slice 延後而降為 optional。
- MHR 方向是 source-code algorithm reimplementation；不下載 MHR model assets、不引入 MHR NPZ/FBX/FMR1 parser/packer、不宣稱 MHR real-model parity。
- Numanoit 不提供 compression/decompression、archive codec、specialized cache bit-packing 或 quantization-for-size。Native project/settings/index/cache/internal messages 一律 binary-only；只保留不可推導且屬核准功能的資料，否則移除。GLB 2.0 JSON 僅是外部互通邊界；legacy archive 若獲准轉換，只能由獨立 offline converter + 使用者自行安裝的 7-Zip 處理標準封裝層。
- Target：C11 + Win32 + D3D11.1 Feature Level 11_1 + SM5.0 + MSYS2 UCRT64 build + MSYS2-independent Windows PE runtime。
- D3D11 immediate context 只由 renderer owner thread 操作。

## 3. Repository 與 source baselines

- Numanoit：前期紀錄的 main baseline 為 `22f5ea7644772bbec5676acbe702d37d454a9cab`；其後各輪文件／inventory commits 均以 live main 為準。
- 本輪來源／文件更新已分多個 commits；截至本次續查，最新相關 commits：AnyHair/mesh conversion audit `c0b7dd7183e2c7278b16b99dee22562de2d24887`、inventory `16d884b4a54fa4a8133ca3199b4706c58b1c59af`、lower-layer index `507396ac44442d715087b582b9721bb8f1b4e943`、coverage plan `0b86ff0a23a13a1b86bd87ddbb186d8e7dfe08f1`。此前 commits 見 Git history。inventory hair/portrait batch `048340defd118830f2be62bca71c7a7d8e04fd27`、Body/Rig motion+face/depth/voice analysis `626d84371ae4be14e286b5d6c47bfc438426a40e`、Hair lower-layer analysis `76b3d65682db48a3dbb44bc9be76288d7da8710c`、App/Workspace lifecycle update `728cb75858367a36821fec46ff1a5ede53b4ed68`、source decomposition plan refresh `b3814651e26f47107041356aada6513d51e19ab4`。 其後交接／索引／狀態 commits：WORK_LOG `2e8df34a7aee4f6af9be5c35a0582b8cc1515cfe`、SOURCE_LOWER_LAYER_AUDIT `2e1fe6f484475bd0fe6f40508e942273f26b8d81`、DOCUMENT_MAP `94487fe5f77715c4615f767e5a453b949d4ef9fb`、LAST_WORK_REPORT `7a9587290ac5b9a5a3663f4bfa6104947b7c7d83`。
- Humanoit：1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`；本輪重新查詢 live main，仍指向同一 commit，未發生 source-pin drift。
- 本輪起點前同日文件 commits：Hair renderer audit `90bdcdb1c90383af551f92058116eea1d9299720`、inventory `439e409d2d483bc222b85aa72976364574a27d12`、coverage plan `89dee122e062f2e779e515f23bb40232294e66d9`、lower-layer index `fc2b112f38fbf277c33481a797840c22df81d13c`、work log `31932bb347c24cb93cf29ce57142e78648c61d9f`。
- 本次續查新增 commits：Body audit `9a54b5fe875bdbec2904e07d0680aad6983ba095`、Format/Storage audit `983ea866b023fb0a4b16963e075a39cb52dd0915`、inventory `c16eea425882f883bf88b04b756eff1339920659`、plan `7622d24e0390718b1115115d82ce79d07e51a36d`、work log `f906678ad73eb6257fbd1d272cdb357a997db1ab`、last report `b6a765631522e2cf73af63fdcb4813d674e7f9c2`。
- Original NeDO：`zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a`；NeDO-Blender：`Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720`；NeDO-Metal：`eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2`（Humanoit setup pins）。
- Meta MHR：v1.2.2，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：v0.1.114，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Eigen source analysis：5.0.1 tag commit `bc3b39870ecb690a623a3f49149a358b95c5781d`；Momentum CMake accepts 5.0.x, while pinned pixi environment resolves 5.0.1.
- Humanoit recursive tree census：3,097 entries（159 directories、2,938 blobs），未截斷；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`。
- 本輪 Humanoit Clothing batch（Humanoit 1.4.0 @ `b802c2a8429c640fa871c23e3491e76a5778f9f4`）完整讀取並核對 12 個 runtime blobs：`definitions.js`、`couture.js`、`jacket-builder.js`、`cloth-sheet.js`、`couture-cut.js`、`suspended-sheet.js`、`shawl-solve.js`、`support-field.js`、`pattern-fit.js`、`cloth-bending.js`、`fold-contact.js`、`wrap-inertia.js`；另有 3 個 tests：`cloth-sheet.test.mjs`、`couture.test.mjs`、`panel-seams.test.mjs`。詳細 SHA 與語義見 HAIR_CLOTHING_AUDIT.md §16.2.1。前期已完整讀取多批 source/test；本輪已完整讀取並核對 pinned blob SHA 的主 strands renderer 18 個 runtime + 7 個 tests，以及 AnyHair consumer follow-up 的 import.js、mesh-solve.js、flow.js、curves.js、types.ts、alembicExport.ts、solver-worker.js、Native-Web.txt（1,920 lines）、web-assets.txt、mesh-solve.test.mjs 等。AnyHair c_api.cpp / wasm_api.cpp 已取得全檔與 function index，但僅 selected ranges 完整語義檢視；native solver translation units 尚未逐檔讀完。Tests 僅讀未執行。詳細 evidence 見 HAIR_CLOTHING_AUDIT.md §§16.5.6–16.5.7。
- `SOURCE_FILE_INVENTORY.csv` 共 3,097 rows：159 個 directory object 已標 TREE_TYPE_VERIFIED；2,938 個 blobs 中 427 個已完整讀取並標 CONTENT_VERIFIED，另 2,492 個仍為 NOT_READ_IN_CENSUS。整份 inventory 尚未完成 content-verified classification。

## 4. Audit coverage（權威狀態見 SOURCE_DECOMPOSITION_PLAN.md §5）

| Workstream | 目前狀態 | 核心缺口 |
|---|---|---|
| SD-0 tree census | INVENTORY COMPLETE；159/159 directories TREE_TYPE_VERIFIED；446/2,938 blobs CONTENT_VERIFIED；semantic role verification PARTIAL | 其餘 2,492 blobs 的內容角色、source-to-feature mapping、generated/vendor classification、asset/license |
| Application / Editor / Workspace | PARTIAL | 已完整讀取 editor.js、shell/dialog keyboard dispatch、preview toolbar、settings/session、projects、parts、foot tests、automation controls；仍需其他 panels/tools/MCP callers、全部 project races、async error/cancel/late-result 與 worker/service edges |
| Body / MHR / Momentum / Epic | PARTIAL | 新增 Momentum facade、29 controls→204 rig channels/45 identity coefficients、外部 MHR rig.npz→SciPy pose-data generator、rig-controls metadata 與 evaluator reusable-buffer lifetime；仍缺完整 model/data provenance、剩餘 shape/crease/forefoot branches、所有 callers/workers、GLTF/FBX internals 和 independent fixtures |
| Rig / Pose / Motion | PARTIAL | 已完整讀取 app motion facade、editor/UI/settings/project/keyboard callers、procedural/sequence/preview cache、face/depth/voice/prompt/Companion paths、contact history/bake；仍缺 GLTF/FBX/MediaPipe/ONNX runtime internals、所有 dynamic/indirect callers、worker failure branches、format writers/readers、rights 和 independent oracle matrix |
| Dynamics | PARTIAL | garment pressure/local-grip 已追到 createPressure/loads/local-loads/refine scalar kernels 與部分 caller branches；全 motion/app command graph、其餘 worker/service edges、參數 provenance、solver stability 與 independent oracle 仍未閉合 |
| Hair | PARTIAL（§16.5.11 涵蓋 Humanoit Refine/Shape authoring、typed-array follower kernels、stable fiber identity/trim、worker/cache/session、exposure/section selection、moving garment support 與 GLSL render adapter；§16.5.9.9 完成 AnyHair `precision_postpass.cpp` 六個 RootedRefinement stage 的 in-file semantic audit，並拆出 CPU tube/envelope 與 D3D11/HLSL resident backend；§16.5.10.7 完成 `precision_edits.cpp` 全部 in-file function-body semantic audit；9 個 Humanoit regression test sources 與本批 3 個 AnyHair test sources read, not run） | AnyHair cross-TU helper/caller closure、`geodesic_and_clumps.cpp` / `strand_rooting.cpp` / `strand_root_fitting.cpp` / `facial_hair.cpp` full semantics、SIMD/scalar and CPU/GPU parity、thread/allocation/error/overflow/resource lifecycle；Humanoit 所有 Hair tools/edit operations、portrait/game/export callers、persistent schema migration、shader/material/pass/D3D upload；worker/session failure/late-result；independent geometry/motion/GPU oracles；rights/toolchain |
| Clothing | INITIAL SAMPLE（Couture、Loose/pattern 與 tailored /api/clothing/bake 路徑；§16.2.3 已追至 solve.py、C++17 Body BVH、NeDO flat buffers、NumPy reference 與 selected C99 kernels；28 test cases read, not run） | 所有 createLayer/wardrobe callers、NeDO full C99/ABI/worker closure、cache/storage migration、materials/shaders/render stages、CPU/C/MLX parity、rights 和 independent numerical oracles |
| Head / Face / Portrait / Skin | INITIAL SAMPLE | 完整 sculpt、landmark、material、texture、animation graph |
| Conform / Scan / Auto-align | INITIAL SAMPLE | fitting solvers、worker/data/provider graph |
| Studio / Renderer / Shaders | INITIAL SAMPLE | 所有 GLSL materials/passes、texture/light/shadow/SSS dependencies |
| Platform / Storage / Formats | PARTIAL | 新增 FMR1 archive 與 package transport 分層、manifest size/SHA-256 gate、worker MessageChannel read bridge；本輪核實五種 JSON-bearing Humanoit data-format families，並分類 package manifest、browser preference 與 GLB 2.0 boundary。native JSON 已禁止；仍缺 every schema migration、asset producer/consumer、GLB extension、filesystem edge cases |
| Automation / Services / Companion / MCP | INITIAL SAMPLE | tool schemas、auth/session、service protocols、external executables |
| Scripts / Tests / Assets / Rights | INITIAL SAMPLE | 新增 body pose generator 與部分 body/platform tests 的 source read；仍需全檔案分類、independent test/oracle mapping、asset provenance；tests 未執行 |

Hair 於 2026-12-29 的 §16.3–§16.5.11 累積 source samples（本次另新增 §16.5.9.9 與 §16.5.10.7）：§16.3–§16.4 涵蓋 lock frame/live adapter、60 Hz reduced lock solver、120 Hz dense XPBD、contact/friction/scalp fields、game LOD/cards/reduced rig/portrait UHP1 player；§16.5 包含 authoring/guide-follower、curves/flow/cluster、brush/scissors/picker/import、local surface-flow、SAFE-Hair service、panel/figure、AnyHair native boundary；§16.5.6 深入主 strands renderer、cubic span、adaptive preview/visibility workers、GLSL/texture lifecycle；§16.5.7 追 mesh conversion caller、C ABI、WASM/desktop build boundary；§16.5.8 拆 canonical geometry、half-edge、BVH/BVH4/KD、Flow、face-geodesic/path routing；§16.5.9 拆 structural locks/clumps、master/render root fitting、undercoat、fiber compaction、RootedRefinement 與 strip branch；§16.5.10.1–.5 記錄 pre-root edits、CurveRefiner state overview 與 AnyHair facial/Humanoit portrait path 分流；§16.5.10.6 新增 CurveRefiner core run/recovery helper semantics、flat scratch ownership、RootedRefinement caller lifecycle、BVH/BVH4 closest-point/ray/segment support primitives 及 test/oracle boundaries；§16.5.9.9 完整追讀六個 RootedRefinement stage 的 in-file bodies、sampling donor recovery、reseat/pack、tube clearance/output remap，並拆解 optional D3D11/HLSL resident envelope backend；§16.5.10.7 完整追讀 precision_edits.cpp 的 rim/ahoge/crown continuation/gap generation/terminal-return edits，形成可攤平的 flat workspace 與 validation boundaries；§16.5.11 再將 Humanoit Hair Refine/Shape、typed-array curve mutations、stable source/render/guide/lock identity、lock worker/cache/session ownership、exposure/section layout、incremental garment support/material motion、view-dependent draw-list、GLSL upload/disposal 和 9 個 test sources 串接至一條 bounded trace。Hair 仍為 PARTIAL；目前只有 precision_edits.cpp 與 precision_postpass.cpp 完成 in-file function/stage semantic review，其外部 helper、其他 AnyHair native translation units、所有 API consumers 與 Humanoit 全 workflow 尚未完成 full semantic closure。兩個 solver 的 timestep 分別為 1/60 與 1/120，演算法和自由度不同，不得合併推論。本輪讀取的 test sources 仍未執行。

Companion/MCP 已新增 source-boundary sample：讀取 HTTP server/pairing/native probes、browser client、projects adapter/service、MCP bridge、release/build/update/unpack 及平台 launcher/setup。HTTP bearer pairing 與 MCP WebSocket challenge/proof 是不同協定；Companion Projects 是 adapter，filesystem service 位於 services/projects.mjs。Companion/MCP 仍屬 INITIAL SAMPLE／optional integration plane；tests 僅讀未執行，所有 tool/caller/permission/right parity 尚未閉合。

NeDO／cloth 已確認是兩條 backend：/api/clothing/nedo/garment 的 sewn-pattern path 固定 1/300 s、5 iterations，經 Warp CPU/CUDA 或 Apple MLX/Metal；/api/clothing/bake 的 tailored path 已在 HAIR_CLOTHING_AUDIT.md §16.2.3 從 workspace/closure 追到 solve.py、C++17 Body BVH、NeDO flat arrays、NumPy reference 與 selected C99 kernels，但完整 C translation-unit/ABI/caller/parity audit 仍未完成。Loose portable Solver 目前以 NeDO native extension 的 network_forward 作 learned optimizer，而 Warp 負責主要力、contact 與 DAT kernels。NeDO-Blender GPL-3.0-or-later native integration 不列為可直接移植來源；NeDO-Metal Apache-2.0 與其 NOTICE 中 NeDO/Newton/Warp/MLX provenance 必須保留並另做 rights review。兩條 path 的完整 callers、C99/TU closure、weights/provenance、rights 和 independent parity matrix 均未閉合。

**Global gate 尚未通過。** 不得因單一 subsystem 文件已很詳細而開始任何 production C11/HLSL/Win32/D3D/runtime/build/test implementation。允許的工作限於 source research、文件重組、設計規格與獨立手算 fixture specification。詳見 SOURCE_DECOMPOSITION_PLAN.md §8。

## 5. Native implementation / execution state

- Numanoit C source/header：NOT STARTED。
- HLSL / CSO / renderer / Win32 runtime：NOT STARTED。
- build script / UCRT64 build：NOT STARTED。
- Executable tests：NOT STARTED；`N1_CORE_FIXTURES.json` 是 specification，`implementation_execution=NOT_RUN`，tolerances 尚未 calibration。
- Windows/D3D11 runtime、PE import audit、Blender executable round-trip、7-Zip converter、benchmark：NOT RUN。
- No MHR/private model assets or Humanoit assets downloaded for this project. Three.js dependency semantics were checked against upstream r181 source commit `f265b19cceb299184bcc26653ad53452c4349e70`; no upstream code copied.

## 6. 下一步（依序）

1. 繼續完成 SD-0：目前 446/2,938 blobs 已 CONTENT_VERIFIED；逐檔讀取其餘 2,492 blobs 並建立 feature/source/test/asset/license mapping，不可把 role_candidate 當成已驗證角色。依 SOURCE_DECOMPOSITION_PLAN.md §6 的 bounded-batch policy 執行，每批讀回核對後才更新 CSV。
2. 繼續 SD-1：雖已完整讀取主要 motion/editor callers，仍須掃描其他 panels/tools/MCP、event references、dynamic imports，並閉合 async worker/service cancel/error/late-result 與 project/tab race。
3. 完成 SD-8 所需 format writer/reader/migration/GLB extension/asset provenance closure。
4. 依 SD-3 繼續 Hair（但不改變 §6 的 SD-0 優先順序）：§16.5.10.6 的 CurveRefiner method semantics、§16.5.10.7 的 `precision_edits.cpp` 全部 in-file functions、§16.5.9.9 的 `precision_postpass.cpp` 六個 stage 與 D3D11/HLSL backend 已有專責紀錄，不重複重述。下一批先依 call graph 閉合 `geodesic_and_clumps.cpp`、`strand_rooting.cpp`、`strand_root_fitting.cpp`、`facial_hair.cpp` 及其 headers/helpers，再追所有 C/WASM/Cards exports/consumers；逐項核對 `parallel_ranges`、SIMD/scalar 分支、buffer allocation/reuse/overflow、exception/error/cleanup、GPU scheduling/resource lifetime 和 CPU/GPU numerical parity。建立獨立 CurveRefiner/RootedRefinement fixtures（degenerate vectors、duplicate stations、near-zero chords、closed/open sheet、part seam、return hook、ribbon、control-cap saturation、line-search fallback、sampling donor order、clearance prefix/rejection、GPU fallback）及 CPU/GPU readback oracles。另閉合 Humanoit UI/editor/scene/export/package callers、shader/material/pass/D3D transfer、HAI/GLB/project/library/portrait/runtime readers/writers/migrations。Humanoit 其餘 2,492 blobs 的 SD-0 content verification 仍是全域 gate 缺口；AnyHair upstream audit 不計入 Humanoit inventory，不能替代 SD-0。之後依 SD-1 至 SD-11 的既定順序完成其餘 workstreams。
5. Motion/Body/Dynamics 已新增內建 PBIK、外部骨架路徑、toe/foot rigs、toe contact、capture wrapper、Footsie solver 與 XPBD 的低階 source sample；lower-leg、兩條 calf tissue paths、plantar 8-patch/11-chamber contact、kneel contact 與 dynamics engine leg ordering 已讀至 source-level kernels。但 `createFootCapture` 尚未找到 production caller，toe/manual-foot/viewport refinement、face/GLB loader、workers 與全部 direct/indirect callers 仍未閉合，不可提升至 SOURCE-TRACED。
6. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。

## 7. 文件入口

- 啟動順序、任務路由與 no-duplicate-analysis rule：[DOCUMENT_MAP.md](DOCUMENT_MAP.md)。
- Humanoit Body/Rig/Pose/Dynamics evidence：[source-audit/BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md)。
- Humanoit formats/storage consumer evidence：[source-audit/FORMAT_STORAGE_CONSUMERS.md](source-audit/FORMAT_STORAGE_CONSUMERS.md)。
- Humanoit 下游 source evidence 索引：[SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。
- 全 repository coverage/gate：[SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- 歷史與本輪研究過程：[WORK_LOG.md](WORK_LOG.md)；最近交接：[LAST_WORK_REPORT.md](LAST_WORK_REPORT.md)。

前一輪的 Hair／Clothing source reads 保留於 WORK_LOG.md 與 HAIR_CLOTHING_AUDIT.md；本狀態文件僅記錄其 workstream status，不以局部深入結果提高成熟度。

本輪補充：共再讀取並核對 21 個 Humanoit source/data blobs 的 pinned blob SHA/size，inventory 提升至 409/2,938 CONTENT_VERIFIED、2,529 NOT_READ_IN_CENSUS。JSON 格式盤點見 FORMAT_STORAGE_CONSUMERS.md §15.2–15.4：目前確認七種 JSON-bearing data-format families，並分開記錄 service manifests、browser preference、static JSON assets 與 GLB 2.0 boundary；88 個 `type:'json'` code-search hits 是路徑分布，不是格式數，`JSON.parse` search 已達 100-result 上限。四個被完整讀取的空 JSON assets 沒有不可推導資料，應移除而非二進位化；其餘 pose/identity/preset data 依 feature scope、provenance/rights gate 決定保留為 binary table 或移除。binary-only policy 已加入 WORKING_RULES.txt，FILE_FORMAT_DESIGN.md、TRANSLATE.md、FORMAT_STORAGE_CONSUMERS.md、RENDERER_NATIVE_BOUNDARIES.md 與 IMPLEMENT_DETAIL.md 同步更新。GLB 2.0 JSON 僅保留在標準互通邊界。測試僅讀未執行；未下載 MHR/FMR assets，未執行 build/runtime/benchmark/parity，未修改 Numanoit production source。Body、Platform/Storage 仍 PARTIAL；Clothing 仍 INITIAL SAMPLE；global §8 gate 仍 CLOSED。


本輪補充（2026-12-29）：依 Humanoit 1.4.0 pinned commit 完整讀取並 SHA/size 核對 18 個先前未驗證 blobs：9 個 Hair runtime/source（lock-refine、lock-refine-panel、lock-shape、shape-stroke、contact-bends、exposure、section-bindings、render-shaders、render-sections）及 9 個 Hair tests（lock-refine、lock-shape、lock-bends、lock-exposure、lock-sections、lock-support、lock-field、lock-field-motion、lock-render）。Inventory 更新為 446/2,938 CONTENT_VERIFIED、2,492 NOT_READ_IN_CENSUS；159 directories 不變。詳細數值和 call graph 在 HAIR_CLOTHING_AUDIT.md §16.5.11。Tests 僅讀取、沒有執行；沒有執行 Humanoit build / WebGL compile / GPU readback；沒有 Numanoit production code；§8 gate 繼續 CLOSED。


### 本次續查補充（2026-12-29）

- 本次續查起點 Numanoit main：`c8ce4fd2969c8a33e9e1bb7f46faa9dd7f35e871`；Humanoit source pin 未變；AnyHair native source 固定於 `baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f`。
- 已完成 `precision_edits.cpp` 全部 in-file function bodies 與 `precision_postpass.cpp` 六個 RootedRefinement stages 的 source-level semantic review；新增 §16.5.10.7、§16.5.9.9。另完整讀取 `gpu_surface_accel.hpp` / `gpu_surface_accel_d3d11.cpp`，追到 HLSL、BVH4 upload、D3D11 resources、dispatch/readback、fallback 與 COM ownership。
- 測試 source 僅讀取，未執行；沒有執行 build、runtime、GPU readback、benchmark 或 CPU/GPU parity。沒有新增 Humanoit inventory rows，故當時仍為 427/2,938 verified、2,511 uninspected、159/159 directories verified。
- 沒有修改 Humanoit source，沒有建立 Numanoit production C11/HLSL/Win32/D3D/runtime/build/test implementation；SOURCE_DECOMPOSITION_PLAN.md §8 仍 CLOSED。AnyHair D3D11 backend 自行建立 immediate context 並以 mutex 保護，與 Numanoit renderer-owner-thread 規則不同，不得直接照搬。


### 本次續查補充（2026-12-29，tailored Clothing）

- Numanoit task-start live main HEAD：03d1b1a0c0b17df7e0805659e7915606ae75348b。Humanoit source pin 仍為 b802c2a8429c640fa871c23e3491e76a5778f9f4。
- 完整讀取並核對 19 個 Humanoit blobs 的 pinned SHA/byte size：11 個 src/clothing runtime modules、1 個 tailored test、7 個 scripts/cloth-bake files。Inventory 為 446/2,938 CONTENT_VERIFIED、2,492 NOT_READ_IN_CENSUS，159/159 directories TREE_TYPE_VERIFIED。
- 新增 HAIR_CLOTHING_AUDIT.md §16.2.3：分開 /api/clothing/bake 與 /api/clothing/nedo/garment；追 createTailored closure、bind lattice、restQueue/job snapshot、project write fences、Python solve.py、Body C++17 BVH、NeDO ClothModel arrays、NumPy references、selected C99 kernels、pullover motion and lower-garment supports。
- External NeDO pins unchanged：NeDO-Blender 50feb2ca5fa6e9c20010ca0a78c32f7b3c757720、NeDO-Metal 6322482fb651c9f0c5016c982587b8d3acc442a2、original NeDO ef77a7c9738d705e24c7d5644e4ef968ea6f485a（NeDO-Metal NOTICE 所列）。GPL-3.0-or-later / Apache-2.0 and upstream weights/data provenance need formal rights review; no legal clearance asserted.
- Tailored regression test source was read, not executed. No test/build/probe/solver/GPU/parity/benchmark execution. No Humanoit source modification and no Numanoit production implementation. Clothing remains INITIAL SAMPLE; §8 implementation gate remains CLOSED.
