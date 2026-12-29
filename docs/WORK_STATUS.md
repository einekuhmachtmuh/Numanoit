# Numanoit 工作狀態

更新日期：2026-12-29
工作 branch：main
本輪開始時 live main HEAD：`5d41d5e1ebb99c93054655fb21461284bf3e75ac`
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

- Numanoit：本輪開始時 main HEAD 為 `5d41d5e1ebb99c93054655fb21461284bf3e75ac`。本輪已提交 inventory `d8a9041170bc0c3b50bdc36e1ccf1fe0dc1eb573`、Body/Rig audit `a4020ff745f94cbf5069a69b183538e4e7c75e3a`、Hair/Clothing BVH+grip audit `b327af12cfea3e3d44efab308b2b80b038a2f7fd`、格式修正 `807d13d59eee9f9d91571f11ceaaa2277ba127d2`、首輪 SD-0 plan `9ebabfc3f6cb9cd4734649a2b2d667249e402ca6`、本輪 fitted lifecycle inventory `6463d3a1446615c5810dc6203e53404715dd412d`、Clothing audit `269b159e44dda31f8dbd4c7ff65cdd70e8a5b8e8`、更新後 SD-0 plan `f1e50fb9f2f12ab265c28fb69bd0306d915740de`、Work log `df5a96544346933c20130541db89962944f41e7c` 與 handoff `362d58808bf5de6fafcdf9ce761bb5cfedad08f0`。本輪 follow-up 另提交 fitted-lifecycle inventory `6463d3a1446615c5810dc6203e53404715dd412d`、Clothing audit `269b159e44dda31f8dbd4c7ff65cdd70e8a5b8e8`、coverage plan `f1e50fb9f2f12ab265c28fb69bd0306d915740de`、status refresh `fade9a4817267e5a3fc690b0f81ab61eb0de59ec`、Work log `135d366a26a6a67d256b6444f3d425a17b640314` 與 handoff `2eaffc65cfab867749d7bd3e69db720ea02130c6`。本狀態頁亦已同步；啟動時和更新後均須以 live ref 為準。
- Humanoit：1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`；本輪重新查詢 live main，仍指向同一 commit，未發生 source-pin drift。
- Original NeDO：`zhojyu/nedo@ef77a7c9738d705e24c7d5644e4ef968ea6f485a`；NeDO-Blender：`Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720`；NeDO-Metal：`eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2`（Humanoit setup pins）。
- Meta MHR：v1.2.2，commit `137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum：v0.1.114，commit `d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Eigen source analysis：5.0.1 tag commit `bc3b39870ecb690a623a3f49149a358b95c5781d`；Momentum CMake accepts 5.0.x, while pinned pixi environment resolves 5.0.1.
- Humanoit recursive tree census：3,097 entries（159 directories、2,938 blobs），未截斷；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`。本輪繼前一 lower-leg/calf/plantar batch 後，再完整讀取 9 個 source blobs（foot capture/toe rig/contact/refinement、shared cloth BVH/fitted grip）和 7 個 extremity tests；另重讀 `footsie-solver.js`、`foot-rig.js`、`folds.js` 以閉合 source dependencies。詳細算法、caller index、state/lifetime 與未閉合邊界記於 `BODY_RIG_POSE_DYNAMICS.md` §§17.8.4、17.8.9–17.8.10 及 `HAIR_CLOTHING_AUDIT.md` §16.2。
- `SOURCE_FILE_INVENTORY.csv` 共 3,097 rows：159 個 directory object 已標 TREE_TYPE_VERIFIED；2,938 個 blobs 中 179 個已完整讀取並標 CONTENT_VERIFIED，另 2,759 個仍為 NOT_READ_IN_CENSUS。整份 inventory 尚未完成 content-verified classification。

## 4. Audit coverage（權威狀態見 SOURCE_DECOMPOSITION_PLAN.md §5）

| Workstream | 目前狀態 | 核心缺口 |
|---|---|---|
| SD-0 tree census | INVENTORY COMPLETE；159/159 directories TREE_TYPE_VERIFIED；179/2,938 blobs CONTENT_VERIFIED；semantic role verification PARTIAL | 其餘 2,759 blobs 的內容角色、source-to-feature mapping、generated/vendor classification、asset/license |
| Application / Editor / Workspace | PARTIAL | 所有 UI event/command、MCP permission、switch races、settings、worker edges |
| Body / MHR / Momentum / Epic | PARTIAL | 全部 UI/preset/worker callers、model-data provenance、shape-finish branches、face/GLB loader closure、independent fixtures |
| Rig / Pose / Motion | PARTIAL | 完整 direct/indirect/dynamic callers、worker/export/GLB contracts、loader/face/foot-contact closure 與數值 oracle |
| Dynamics | PARTIAL | 完整 capture/toe/manual-foot callers、worker/service event closure、參數 provenance、solver edge cases/stability 與獨立 oracle |
| Hair | INITIAL SAMPLE（已新增 §16.3 lower-layer trace） | 完整 guide→groom→render→motion→storage→export→test workflow；多數資料 lineage、cache/schema、全 callers、所有 backend 與 independent oracles 尚未閉合 |
| Clothing | INITIAL SAMPLE（新增 shared cloth BVH／fitted-grip lower-layer sample） | 完整 pattern/seam/garment/drape/solver/material/persistence workflow、完整數值 kernels/callers/independent fixtures；本輪已增加 fitted-grip lifecycle 與 dynamics contact bridge evidence |
| Head / Face / Portrait / Skin | INITIAL SAMPLE | 完整 sculpt、landmark、material、texture、animation graph |
| Conform / Scan / Auto-align | INITIAL SAMPLE | fitting solvers、worker/data/provider graph |
| Studio / Renderer / Shaders | INITIAL SAMPLE | 所有 GLSL materials/passes、texture/light/shadow/SSS dependencies |
| Platform / Storage / Formats | PARTIAL | every schema migration、asset producer/consumer、GLB extension、filesystem edge cases |
| Automation / Services / Companion / MCP | INITIAL SAMPLE | tool schemas、auth/session、service protocols、external executables |
| Scripts / Tests / Assets / Rights | INITIAL SAMPLE | 全檔案分類、independent test/oracle mapping、asset provenance |

Hair 於 2026-12-29 新增的 §16.3 只追查 frame transport、Hybrid lock solver、dense guide solver、contact/friction primitives、部分 workers/callers/tests；Hair 仍為 INITIAL SAMPLE，沒有提升為完整或可實作規格。兩個 solver 的 timestep 分別為 1/60 與 1/120，演算法不同，不得合併推論。列出的 tests 僅讀取，未執行。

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

1. 繼續完成 SD-0：目前核實 179/2,938 blobs；逐檔讀取其餘 2,759 blobs 並建立 feature/source/test/asset/license mapping，不可把 role_candidate 當成已驗證角色。依 SOURCE_DECOMPOSITION_PLAN.md §6 的 bounded-batch policy 執行，每批讀回核對後才更新 CSV。
2. 完成 SD-1 Application/Editor/Workspace 的 commands/events/settings/session/worker/caller closure。
3. 完成 SD-8 所需 format writer/reader/migration/GLB extension/asset provenance closure。
4. 依 SOURCE_DECOMPOSITION_PLAN.md 的 work package order 收斂 Hair、Clothing、Head/Face、Rig/Pose/Dynamics、Renderer、Services、Tests/Rights。
5. Motion/Body/Dynamics 已新增內建 PBIK、外部骨架路徑、toe/foot rigs、toe contact、capture wrapper、Footsie solver 與 XPBD 的低階 source sample；lower-leg、兩條 calf tissue paths、plantar 8-patch/11-chamber contact、kneel contact 與 dynamics engine leg ordering 已讀至 source-level kernels。但 `createFootCapture` 尚未找到 production caller，toe/manual-foot/viewport refinement、face/GLB loader、workers 與全部 direct/indirect callers 仍未閉合，不可提升至 SOURCE-TRACED。
6. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。

## 7. 文件入口

- 啟動順序、任務路由與 no-duplicate-analysis rule：[DOCUMENT_MAP.md](DOCUMENT_MAP.md)。
- Humanoit 下游 source evidence 索引：[SOURCE_LOWER_LAYER_AUDIT.md](SOURCE_LOWER_LAYER_AUDIT.md)。
- 全 repository coverage/gate：[SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md)。
- 歷史與本輪研究過程：[WORK_LOG.md](WORK_LOG.md)；最近交接：[LAST_WORK_REPORT.md](LAST_WORK_REPORT.md)。
