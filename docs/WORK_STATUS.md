# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪開始時 live main HEAD：`360e07ef9e64cc63b1a24ab80558960c381ff20e`
- 本輪開始前最後一個 audit/handoff commit：`623c0b575a8475bcc4054f254c053295085b2c10`。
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

- Numanoit：前期紀錄的 main baseline 為 `22f5ea7644772bbec5676acbe702d37d454a9cab`；其後各輪文件／inventory commits 均以 live main 為準。
- 本輪來源／文件更新已分多個 commits；本頁更新前最後確認的重要 commits：inventory hair/portrait batch `048340defd118830f2be62bca71c7a7d8e04fd27`、Body/Rig motion+face/depth/voice analysis `626d84371ae4be14e286b5d6c47bfc438426a40e`、Hair lower-layer analysis `76b3d65682db48a3dbb44bc9be76288d7da8710c`、App/Workspace lifecycle update `728cb75858367a36821fec46ff1a5ede53b4ed68`、source decomposition plan refresh `b3814651e26f47107041356aada6513d51e19ab4`。 其後交接／索引／狀態 commits：WORK_LOG `2e8df34a7aee4f6af9be5c35a0582b8cc1515cfe`、SOURCE_LOWER_LAYER_AUDIT `2e1fe6f484475bd0fe6f40508e942273f26b8d81`、DOCUMENT_MAP `94487fe5f77715c4615f767e5a453b949d4ef9fb`、LAST_WORK_REPORT `7a9587290ac5b9a5a3663f4bfa6104947b7c7d83`。
- Humanoit：1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`；本輪重新查詢 live main，仍指向同一 commit，未發生 source-pin drift。
- 本輪（2026-12-29）新增文件 commits：Hair renderer audit `90bdcdb1c90383af551f92058116eea1d9299720`、inventory `439e409d2d483bc222b85aa72976364574a27d12`、coverage plan `89dee122e062f2e779e515f23bb40232294e66d9`、lower-layer index `fc2b112f38fbf277c33481a797840c22df81d13c`、work log `31932bb347c24cb93cf29ce57142e78648c61d9f`。WORK_STATUS 與 LAST_WORK_REPORT 更新後的 commit SHA 另於本輪交接記錄。
- Original NeDO：`zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a`；NeDO-Blender：`Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720`；NeDO-Metal：`eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2`（Humanoit setup pins）。
- Meta MHR：v1.2.2，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：v0.1.114，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Eigen source analysis：5.0.1 tag commit `bc3b39870ecb690a623a3f49149a358b95c5781d`；Momentum CMake accepts 5.0.x, while pinned pixi environment resolves 5.0.1.
- Humanoit recursive tree census：3,097 entries（159 directories、2,938 blobs），未截斷；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`。前期已完整讀取多批 source/test，最近兩批新增 27 個 Hair authoring/geometry/picking/import/local surface/SAFE-Hair/panel/figure blobs（20 runtime source、1 script、4 tests、2 legal/notice）以及本輪 18 個 Hair renderer/preview/worker/shader/runtime source + 7 個 test source。新增 25 個檔案逐一完整讀取並核對 Humanoit pinned blob SHA；七個 tests 只讀未執行。AnyHair v1.3.0 native upstream 仍只讀 selected C++/C ABI ranges，未完成 translation-unit audit。`Native-Web.txt`（1,920 行）工具回傳遭截斷，仍未驗證。詳細 evidence 見 HAIR_CLOTHING_AUDIT.md §§16.5–16.5.6。
- `SOURCE_FILE_INVENTORY.csv` 共 3,097 rows：159 個 directory object 已標 TREE_TYPE_VERIFIED；2,938 個 blobs 中 345 個已完整讀取並標 CONTENT_VERIFIED，另 2,593 個仍為 NOT_READ_IN_CENSUS。整份 inventory 尚未完成 content-verified classification。

## 4. Audit coverage（權威狀態見 SOURCE_DECOMPOSITION_PLAN.md §5）

| Workstream | 目前狀態 | 核心缺口 |
|---|---|---|
| SD-0 tree census | INVENTORY COMPLETE；159/159 directories TREE_TYPE_VERIFIED；345/2,938 blobs CONTENT_VERIFIED；semantic role verification PARTIAL | 其餘 2,593 blobs 的內容角色、source-to-feature mapping、generated/vendor classification、asset/license |
| Application / Editor / Workspace | PARTIAL | 已完整讀取 editor.js、shell/dialog keyboard dispatch、preview toolbar、settings/session、projects、parts、foot tests、automation controls；仍需其他 panels/tools/MCP callers、全部 project races、async error/cancel/late-result 與 worker/service edges |
| Body / MHR / Momentum / Epic | PARTIAL | 已增加 face performance/depth registration 與 voice channel trace；仍缺 model/DNA mapping provenance、GLTF/FBX loader internals、全 caller/worker coverage、model-data provenance 和 independent fixtures |
| Rig / Pose / Motion | PARTIAL | 已完整讀取 app motion facade、editor/UI/settings/project/keyboard callers、procedural/sequence/preview cache、face/depth/voice/prompt/Companion paths、contact history/bake；仍缺 GLTF/FBX/MediaPipe/ONNX runtime internals、所有 dynamic/indirect callers、worker failure branches、format writers/readers、rights 和 independent oracle matrix |
| Dynamics | PARTIAL | garment pressure/local-grip 已追到 createPressure/loads/local-loads/refine scalar kernels 與部分 caller branches；全 motion/app command graph、其餘 worker/service edges、參數 provenance、solver stability 與 independent oracle 仍未閉合 |
| Hair | PARTIAL（新增 authoring/curves/flow/cluster、brush/scissors/picker、import/local surface-flow、SAFE-Hair、panel/figure、AnyHair native selected ranges，以及 main strands renderer、cubic span/GLSL、adaptive visibility/reduction、preview/lookahead workers、GPU texture/light、root pigment/width、thumbnail/headwear/light adapters） | 完整 producer/caller graph、panel/editor/scene/export consumers、shader/material/pass 與 D3D upload/synchronization、HAI/GLB/project/portrait reader/writer/migration、完整 AnyHair native units/helpers/SIMD/thread/error paths、dependency/toolchain/rights 與 independent numerical oracles |
| Clothing | INITIAL SAMPLE（新增 fitted lifecycle、contact descriptors 與 dynamics bridge） | 完整 pattern/seam/garment/drape/solver/material/persistence workflow、完整數值 kernels/callers/independent fixtures；本輪已把 prepareContacts 的直接 consumers 與 source-of-truth modes 分類，但 indirect UI/worker closure 未完成 |
| Head / Face / Portrait / Skin | INITIAL SAMPLE | 完整 sculpt、landmark、material、texture、animation graph |
| Conform / Scan / Auto-align | INITIAL SAMPLE | fitting solvers、worker/data/provider graph |
| Studio / Renderer / Shaders | INITIAL SAMPLE | 所有 GLSL materials/passes、texture/light/shadow/SSS dependencies |
| Platform / Storage / Formats | PARTIAL | every schema migration、asset producer/consumer、GLB extension、filesystem edge cases |
| Automation / Services / Companion / MCP | INITIAL SAMPLE | tool schemas、auth/session、service protocols、external executables |
| Scripts / Tests / Assets / Rights | INITIAL SAMPLE | 全檔案分類、independent test/oracle mapping、asset provenance |

Hair 於 2026-12-29 的 §16.3–§16.5.6 累積 source samples：§16.3–§16.4 包含 lock frame/live adapter、60 Hz reduced lock solver、120 Hz dense XPBD、contact/friction/scalp fields、game LOD/cards/reduced rig/portrait UHP1 player；§16.5 包含 authoring/guide-follower、curves/flow/cluster、brush/scissors/picker/import、local surface-flow、SAFE-Hair service、panel/figure、AnyHair native selected ranges；§16.5.6 新增主 strands renderer、cubic span selection、adaptive preview/reduction/visibility workers、playback lookahead、fine-strand GLSL/texture data、density/light bake、root pigment/guide width、headwear/light/thumbnail adapters。Hair 仍為 PARTIAL，並非全 Hair workflow 完成。兩個 solver 的 timestep 分別為 1/60 與 1/120，演算法和自由度不同，不得合併推論。本輪七個 renderer-related test sources 僅讀取，未執行。

Companion/MCP 已新增 source-boundary sample：讀取 HTTP server/pairing/native probes、browser client、projects adapter/service、MCP bridge、release/build/update/unpack 及平台 launcher/setup。HTTP bearer pairing 與 MCP WebSocket challenge/proof 是不同協定；Companion Projects 是 adapter，filesystem service 位於 services/projects.mjs。Companion/MCP 仍屬 INITIAL SAMPLE／optional integration plane；tests 僅讀未執行，所有 tool/caller/permission/right parity 尚未閉合。

NeDO／cloth 已從 Humanoit caller 追到 pinned external sources：Tailored 1/120 solver、pattern 1/300 solver、NeDO-Blender C99/NumPy parity、NeDO-Metal MLX/Warp two-layer path，以及 Humanoit portable hybrid 與 optional CUDA/Apple optimizer adapters。Learned optimizer 是跨 framework 重複 backend；collision/search/DAT 與整體 solver policies 則非直接 interchangeable。NeDO-Blender GPL-3.0-or-later implementation 不列為可直接移植來源；原始 NeDO／NeDO-Metal Apache-2.0 仍須保留 attribution/third-party notices。NeDO/Clothing 仍為 INITIAL SAMPLE，全部 callers、完整 kernel semantics、weights/provenance、rights review 和 independent parity matrix 尚未閉合。

**Global gate 尚未通過。** 不得因單一 subsystem 文件已很詳細而開始任何 production C11/HLSL/Win32/D3D/runtime/build/test implementation。允許的工作限於 source research、文件重組、設計規格與獨立手算 fixture specification。詳見 SOURCE_DECOMPOSITION_PLAN.md §8。

## 5. Native implementation / execution state

- Numanoit C source/header：NOT STARTED。
- HLSL / CSO / renderer / Win32 runtime：NOT STARTED。
- build script / UCRT64 build：NOT STARTED。
- Executable tests：NOT STARTED；`N1_CORE_FIXTURES.json` 是 specification，`implementation_execution=NOT_RUN`，tolerances 尚未 calibration。
- Windows/D3D11 runtime、PE import audit、Blender executable round-trip、7-Zip converter、benchmark：NOT RUN。
- No MHR/private model assets or Humanoit assets downloaded for this project. Three.js dependency semantics were checked against upstream r181 source commit `f265b19cceb299184bcc26653ad53452c4349e70`; no upstream code copied.

## 6. 下一步（依序）

1. 繼續完成 SD-0：目前 345/2,938 blobs 已 CONTENT_VERIFIED；逐檔讀取其餘 2,593 blobs 並建立 feature/source/test/asset/license mapping，不可把 role_candidate 當成已驗證角色。依 SOURCE_DECOMPOSITION_PLAN.md §6 的 bounded-batch policy 執行，每批讀回核對後才更新 CSV。
2. 繼續 SD-1：雖已完整讀取主要 motion/editor callers，仍須掃描其他 panels/tools/MCP、event references、dynamic imports，並閉合 async worker/service cancel/error/late-result 與 project/tab race。
3. 完成 SD-8 所需 format writer/reader/migration/GLB extension/asset provenance closure。
4. 依 SD-3 繼續 Hair：主 strands renderer 已讀至 render.js、fine-strand Hermite span/GLSL、adaptive visibility/reduction、preview Worker 與 playback lookahead Worker；下一步閉合其 panel/editor/scene/export/package 間接 callers，完整 shader/material/pass/texture/upload/shadow consumers，HAI/GLB/project/library/portrait/runtime readers/writers/migrations；再逐檔讀完 AnyHair native translation units/helpers/SIMD/threading/error/allocation/free 與 independent tests/oracles。不要重複盤點已讀的 authoring/guide-follower、brush/picker/import、local surface-flow、SAFE-Hair、lock session/cache；並完成 SD-4 Clothing pattern/seam/garment/drape/backend，之後依 SD-2/5/6/7/8/9/10 收斂其他 workstreams。
5. Motion/Body/Dynamics 已新增內建 PBIK、外部骨架路徑、toe/foot rigs、toe contact、capture wrapper、Footsie solver 與 XPBD 的低階 source sample；lower-leg、兩條 calf tissue paths、plantar 8-patch/11-chamber contact、kneel contact 與 dynamics engine leg ordering 已讀至 source-level kernels。但 `createFootCapture` 尚未找到 production caller，toe/manual-foot/viewport refinement、face/GLB loader、workers 與全部 direct/indirect callers 仍未閉合，不可提升至 SOURCE-TRACED。
6. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。

## 7. 文件入口

- 啟動順序、任務路由與 no-duplicate-analysis rule：[DOCUMENT_MAP.md](DOCUMENT_MAP.md)。
- Humanoit 下游 source evidence 索引：[SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。
- 全 repository coverage/gate：[SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- 歷史與本輪研究過程：[WORK_LOG.md](WORK_LOG.md)；最近交接：[LAST_WORK_REPORT.md](LAST_WORK_REPORT.md)。

本輪補充：Humanoit Hair authoring/geometry/picking/import/local generation/SAFE-Hair/panel/figure 分支新增 27 個完整 blob reads（20 runtime source、1 script、4 tests、2 legal/notice），另本輪新增 18 個 main strands renderer/adaptive preview/visibility/reduction/worker/fine-strand GLSL/optics/root pigment/guide width/headwear/light/thumbnail runtime source 和 7 個相關 test sources；總 inventory 現為 345/2,938 CONTENT_VERIFIED、2,593 未讀。AnyHair v1.3.0 native upstream 仍只追到 selected C++/C ABI ranges；Native-Web.txt 未完整讀取。所有本輪 test source 只讀未執行。Hair 仍為 PARTIAL，global SOURCE_DECOMPOSITION_PLAN.md §8 readiness gate 仍 CLOSED；未開始任何 Numanoit production source/build/runtime/test implementation。詳細 evidence 見 HAIR_CLOTHING_AUDIT.md §16.5.6、SOURCE_DECOMPOSITION_PLAN.md 與 WORK_LOG.md。
