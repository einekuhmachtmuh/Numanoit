# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪開始時 live main HEAD：`46a01d540caa839dd518c964d90253a2887bb90a`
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

- Numanoit：本輪開始時 main HEAD 為 `22f5ea7644772bbec5676acbe702d37d454a9cab`。本輪新增 commits：inventory 主批 `68d4e06c0557e4a8d64052afe77a09fd9e7e764e`、Body/Rig pressure kernel audit `89155db4f3595a77ea4a088859564fb77bea5e4b`、Body/Rig test-status correction `5c051f3a4882cecc2b3bf861acef3b1e15b392d0`、App/Workspace audit `a1a3aef53f7a3066d978350ca7c610bc816e134e`、Hair/Clothing contact caller audit `b2e305c7e5b0db7b07c974580b4a1e78cd088985`、第一輪 coverage plan `da671eb7c22ade85a568281e35c6e42f1c127e43`、preview outfit/store inventory `19af9ba45799a7be2c7f2f9dd8c77fc637edf450`、preview producer/canonical cache audit `4272508de227c2585d3f6a13374847778ee43fa7`、更新後 coverage plan `2ee77c864006fa7ebc23dd992fd8fe8742ea8c2c`、WORK_STATUS refresh `a3524928000bf41dfd5e1a2959f157d36876e1a1`、WORK_LOG `c710bfc730310e31f01b95cb1ee4317cfed444a7`、LAST_WORK_REPORT `95b6fe8bf56bb8c4ef2bf4232d9d31da341392ec` 與 handoff 計數修正 `452657e0a2816bbf2839f79540b013390fbf201e`、Work Log 公式記法修正 `75e1fc0faf9f09ce04b64016ecd22d43c5eee754`。本狀態頁更新後仍須以 live ref 為準。
- 本輪來源／文件更新已分多個 commits；本頁更新前最後確認的重要 commits：inventory hair/portrait batch `048340defd118830f2be62bca71c7a7d8e04fd27`、Body/Rig motion+face/depth/voice analysis `626d84371ae4be14e286b5d6c47bfc438426a40e`、Hair lower-layer analysis `76b3d65682db48a3dbb44bc9be76288d7da8710c`、App/Workspace lifecycle update `728cb75858367a36821fec46ff1a5ede53b4ed68`、source decomposition plan refresh `b3814651e26f47107041356aada6513d51e19ab4`。 其後交接／索引／狀態 commits：WORK_LOG `2e8df34a7aee4f6af9be5c35a0582b8cc1515cfe`、SOURCE_LOWER_LAYER_AUDIT `2e1fe6f484475bd0fe6f40508e942273f26b8d81`、DOCUMENT_MAP `94487fe5f77715c4615f767e5a453b949d4ef9fb`、LAST_WORK_REPORT `7a9587290ac5b9a5a3663f4bfa6104947b7c7d83`。
- Humanoit：1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`；本輪重新查詢 live main，仍指向同一 commit，未發生 source-pin drift。
- Original NeDO：`zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a`；NeDO-Blender：`Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720`；NeDO-Metal：`eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2`（Humanoit setup pins）。
- Meta MHR：v1.2.2，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：v0.1.114，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Eigen source analysis：5.0.1 tag commit `bc3b39870ecb690a623a3f49149a358b95c5781d`；Momentum CMake accepts 5.0.x, while pinned pixi environment resolves 5.0.1.
- Humanoit recursive tree census：3,097 entries（159 directories、2,938 blobs），未截斷；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`。前一輪完整讀取 26 個 source blobs 與 5 個 test blobs，涵蓋 garment contact/workspace/pressure/preview workers 及對應 regression fixtures。前幾輪已完整讀取 26 個 source + 5 個 test、67 個 source/test 與 16 個 Hair lock/session/cache/worker source/test blobs。本輪再完整讀取並核對 27 個 Humanoit blobs：20 runtime source、1 script、4 Hair test sources、AnyHair LICENSE 與 NOTICE。範圍包含完整 `figure.js` / `panel.js`、authoring/curves/flow/cluster、brush/scissors/lock-picker、import、local surface-flow、SAFE-Hair、worker 與 portrait scalp/surface。另追讀 AnyHair v1.3.0 固定 upstream revision 的 C API、WASM adapter、核心 native source selected ranges。`Native-Web.txt`（1,920 行）工具回傳遭截斷，未升級驗證。所有 27 個 promoted rows 均先核對 pinned blob SHA。測試原始碼僅閱讀，未執行。詳細 evidence 見 HAIR_CLOTHING_AUDIT.md §16.5。
- `SOURCE_FILE_INVENTORY.csv` 共 3,097 rows：159 個 directory object 已標 TREE_TYPE_VERIFIED；2,938 個 blobs 中 320 個已完整讀取並標 CONTENT_VERIFIED，另 2,618 個仍為 NOT_READ_IN_CENSUS。整份 inventory 尚未完成 content-verified classification。

## 4. Audit coverage（權威狀態見 SOURCE_DECOMPOSITION_PLAN.md §5）

| Workstream | 目前狀態 | 核心缺口 |
|---|---|---|
| SD-0 tree census | INVENTORY COMPLETE；159/159 directories TREE_TYPE_VERIFIED；320/2,938 blobs CONTENT_VERIFIED；semantic role verification PARTIAL | 其餘 2,618 blobs 的內容角色、source-to-feature mapping、generated/vendor classification、asset/license |
| Application / Editor / Workspace | PARTIAL | 已完整讀取 editor.js、shell/dialog keyboard dispatch、preview toolbar、settings/session、projects、parts、foot tests、automation controls；仍需其他 panels/tools/MCP callers、全部 project races、async error/cancel/late-result 與 worker/service edges |
| Body / MHR / Momentum / Epic | PARTIAL | 已增加 face performance/depth registration 與 voice channel trace；仍缺 model/DNA mapping provenance、GLTF/FBX loader internals、全 caller/worker coverage、model-data provenance 和 independent fixtures |
| Rig / Pose / Motion | PARTIAL | 已完整讀取 app motion facade、editor/UI/settings/project/keyboard callers、procedural/sequence/preview cache、face/depth/voice/prompt/Companion paths、contact history/bake；仍缺 GLTF/FBX/MediaPipe/ONNX runtime internals、所有 dynamic/indirect callers、worker failure branches、format writers/readers、rights 和 independent oracle matrix |
| Dynamics | PARTIAL | garment pressure/local-grip 已追到 createPressure/loads/local-loads/refine scalar kernels 與部分 caller branches；全 motion/app command graph、其餘 worker/service edges、參數 provenance、solver stability 與 independent oracle 仍未閉合 |
| Hair | PARTIAL（新增 authoring/curves/flow/cluster、brush/scissors/picker、import、local surface-flow、SAFE-Hair、panel/figure 與 AnyHair native selected ranges；lock session/cache 已前輪 full-read） | 完整 producer/caller graph、panel/editor lifecycle、shader/GPU consumers、reader/schema migration、完整 AnyHair native internals/threading/error paths、third-party toolchain/rights 與 executable numerical oracles |
| Clothing | INITIAL SAMPLE（新增 fitted lifecycle、contact descriptors 與 dynamics bridge） | 完整 pattern/seam/garment/drape/solver/material/persistence workflow、完整數值 kernels/callers/independent fixtures；本輪已把 prepareContacts 的直接 consumers 與 source-of-truth modes 分類，但 indirect UI/worker closure 未完成 |
| Head / Face / Portrait / Skin | INITIAL SAMPLE | 完整 sculpt、landmark、material、texture、animation graph |
| Conform / Scan / Auto-align | INITIAL SAMPLE | fitting solvers、worker/data/provider graph |
| Studio / Renderer / Shaders | INITIAL SAMPLE | 所有 GLSL materials/passes、texture/light/shadow/SSS dependencies |
| Platform / Storage / Formats | PARTIAL | every schema migration、asset producer/consumer、GLB extension、filesystem edge cases |
| Automation / Services / Companion / MCP | INITIAL SAMPLE | tool schemas、auth/session、service protocols、external executables |
| Scripts / Tests / Assets / Rights | INITIAL SAMPLE | 全檔案分類、independent test/oracle mapping、asset provenance |

Hair 於 2026-12-29 的 §16.3–§16.5 累積 source samples：§16.3–§16.4 包含 lock frame/live adapter、60 Hz reduced lock solver、120 Hz dense XPBD、contact/friction/scalp fields、game LOD/cards/reduced rig/portrait UHP1 player；§16.5 新增 authoring/guide-follower、curves/flow/cluster、brush/scissors/picker/import、local surface-flow、SAFE-Hair service、panel/figure 與 AnyHair native selected ranges。Hair 仍為 PARTIAL，並非全 Hair workflow 完成。兩個 solver 的 timestep 分別為 1/60 與 1/120，演算法和自由度不同，不得合併推論。新列 tests 僅讀取，未執行。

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

1. 繼續完成 SD-0：目前核實 320/2,938 blobs；逐檔讀取其餘 2,618 blobs 並建立 feature/source/test/asset/license mapping，不可把 role_candidate 當成已驗證角色。依 SOURCE_DECOMPOSITION_PLAN.md §6 的 bounded-batch policy 執行，每批讀回核對後才更新 CSV。
2. 繼續 SD-1：雖已完整讀取主要 motion/editor callers，仍須掃描其他 panels/tools/MCP、event references、dynamic imports，並閉合 async worker/service cancel/error/late-result 與 project/tab race。
3. 完成 SD-8 所需 format writer/reader/migration/GLB extension/asset provenance closure。
4. 依 SD-3 繼續 Hair：先閉合本輪已讀的 figure/panel/author/brush/picker/import/curves/flow/cluster/surface-flow/SAFE-Hair 三條產生路徑之 direct/indirect callers；再追 shader/D3D/GPU consumers、format readers/writers/migrations 與全部 AnyHair native translation units、helpers、SIMD/threading/error semantics 和 independent tests。不要重複盤點已 source-read 的 lock session/cache/generation worker。再完成 SD-4 Clothing pattern/seam/garment/drape/backend，之後依 SD-2/5/6/7/8/9/10 收斂其他 workstreams。
5. Motion/Body/Dynamics 已新增內建 PBIK、外部骨架路徑、toe/foot rigs、toe contact、capture wrapper、Footsie solver 與 XPBD 的低階 source sample；lower-leg、兩條 calf tissue paths、plantar 8-patch/11-chamber contact、kneel contact 與 dynamics engine leg ordering 已讀至 source-level kernels。但 `createFootCapture` 尚未找到 production caller，toe/manual-foot/viewport refinement、face/GLB loader、workers 與全部 direct/indirect callers 仍未閉合，不可提升至 SOURCE-TRACED。
6. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。

## 7. 文件入口

- 啟動順序、任務路由與 no-duplicate-analysis rule：[DOCUMENT_MAP.md](DOCUMENT_MAP.md)。
- Humanoit 下游 source evidence 索引：[SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。
- 全 repository coverage/gate：[SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- 歷史與本輪研究過程：[WORK_LOG.md](WORK_LOG.md)；最近交接：[LAST_WORK_REPORT.md](LAST_WORK_REPORT.md)。

本輪補充：Humanoit Hair authoring/geometry/picking/import/local generation/SAFE-Hair/panel/figure 分支新增 27 個完整 blob reads（20 runtime source、1 script、4 tests、LICENSE、NOTICE），inventory 現為 320/2,938 CONTENT_VERIFIED、2,618 未讀；AnyHair v1.3.0 native upstream 已追至 selected C++/C ABI ranges，尚非完整 audit。Tests 只讀未執行，Native-Web.txt 未完整讀取。Hair 與 global gate 仍為 PARTIAL/CLOSED。相關證據見 HAIR_CLOTHING_AUDIT.md §16.5。
