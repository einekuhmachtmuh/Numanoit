# Humanoit 下游 source audit — 文件索引

文件職責：本文件是下游 source audit 的**穩定入口與章節路由**，不再承載長篇分析。詳細證據按功能分置於 `docs/source-audit/`；本索引保留原始章節編號，讓既有工作紀錄可追溯。

查核基準：Humanoit 1.4.0，commit [`b802c2a8429c640fa871c23e3491e76a5778f9f4`](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4)。

## 1. 權威邊界

| 問題 | 唯一詳細權威 |
|---|---|
| Humanoit 下游：哪個 app/feature 呼叫何種資料與運算 | 本索引所列的 `source-audit/*.md` |
| MHR pure-Torch、PyMomentum-backed path、Momentum C++ primitive 的上游行為 | [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md) |
| 全 Humanoit tree 分類、跨 feature call graph、coverage register、global implementation gate | [SOURCE_DECOMPOSITION_PLAN.md](SOURCE_DECOMPOSITION_PLAN.md) |
| Numanoit 自有 C11 data contract、kernels、workspace 與 N0–N8 技術 gate | [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md) |
| 產品 phase、交付順序與 acceptance | [IMPLEMENT_PLAN.md](IMPLEMENT_PLAN.md) |
| C API、ownership/lifetime、error、threading、shader ABI | [IMPLEMENT_DETAIL.md](IMPLEMENT_DETAIL.md) |
| Native project / GLB schema 與轉檔政策 | [FILE_FORMAT_DESIGN.md](FILE_FORMAT_DESIGN.md) |
| 全 repository dependency、browser/platform、license 與 build overview | [TRANSLATE.md](TRANSLATE.md) |

同一項 source fact 只在其所屬的 specialist file 維護。下游紀錄不複製上游 primitive 的完整數學說明；native design 只記錄其 own contract 和必要的 source pointer。

## 2. 原始章節路由（沿用舊編號）

| 原章節 | 主題 | 詳細內容 |
|---|---|---|
| §1–§4 | 產品範圍、Body/Momentum/Epic source call graph、legacy body data、native data-flow boundary | [BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md) |
| §5–§11 | Three.js renderer responsibilities、外部 package consumers、native module decomposition、diagnostics、test boundary、source index | [RENDERER_NATIVE_BOUNDARIES.md](source-audit/RENDERER_NATIVE_BOUNDARIES.md) |
| §12–§14 | MHR upstream/downstream authority boundary、no-asset correction、實際 consumers、translatePose 與 rig-export 下沉 | [BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md) |
| §15 | Project/model/cache format 的 writer/reader consumers（代表性樣本） | [FORMAT_STORAGE_CONSUMERS.md](source-audit/FORMAT_STORAGE_CONSUMERS.md) |
| §16 | Hair guide/lock/dynamics/contact/friction/game LOD/portrait（§16.3–16.4）、authoring/guide-follower/picking/import/local surface flow/SAFE-Hair/AnyHair native boundary（§16.5）、main strands renderer/cubic span/adaptive preview/visibility workers/GLSL（§16.5.6）、AnyHair mesh-solve caller/ABI/WASM-vs-desktop boundary（§16.5.7）、canonical geometry/half-edge/BVH/BVH4/KD/Flow/geodesic（§16.5.8）、structural lock/clump/root fitting/RootedRefinement and all six postpass stages/D3D11 envelope accelerator（§16.5.9.1–.9）、pre-root precision edits/CurveRefiner/facial API split/helper semantics and all precision_edits.cpp function bodies（§16.5.10.1–.7）、Humanoit Refine/Shape authoring, typed-array follower kernels, stable ID/trim mapping, worker/cache/session, exposure/section layout, moving garment support/material flow, view-dependent draw lanes, GLSL adapter/disposal and 9 regression test sources（§16.5.11）；Clothing template dispatch/Couture owner/procedural cut/three sheet solver paths/support/self-contact/wrap inertia（§16.2.1）、Loose closure/display-mesh ownership/motion preview raw attachments/sewn-pattern NeDO/Warp/MLX route（§16.2.2）、tailored UI/workspace → solve.py → Body C++17 BVH → NeDO flat arrays/selected C99 VT/EE/DAT/network kernels，含 pullover motion/seam support（§16.2.3） | [HAIR_CLOTHING_AUDIT.md](source-audit/HAIR_CLOTHING_AUDIT.md) |
| §17.3–§17.8.12 | Body/Pose scalar kernels、interactive IK、motion facade、internal PBIK retarget、external GLB/FBX adapter、seated/toe/contact、soft-body XPBD、lower-leg/calf/modal and full-space tissue、plantar 8-patch/11-chamber contact、kneel contact、engine leg ordering、editor/UI/project/keyboard callers、face performance/depth registration、prompt/Companion/voice service、remaining call graph boundaries | [BODY_RIG_POSE_DYNAMICS.md](source-audit/BODY_RIG_POSE_DYNAMICS.md) |
| §18 | Application entry、Editor ctx/gesture、Workspace/history、autosave/recovery、project storage backends | [APP_WORKSPACE_PERSISTENCE.md](source-audit/APP_WORKSPACE_PERSISTENCE.md) |

原始章節編號刻意保留在分拆後的 specialist files，方便與既有 WORK_LOG 歷史對照；它們不是新的全域章節順序。

## 3. 目前覆蓋狀態

| 主題 | 狀態 | 權威進度表 |
|---|---|---|
| Body/MHR/Momentum、Epic、Rig/Pose/Dynamics | PARTIAL | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md) |
| Renderer / material / shader | INITIAL SAMPLE | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md) |
| Format / storage / migration | PARTIAL | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md)、[FILE_FORMAT_DESIGN.md](FILE_FORMAT_DESIGN.md) |
| Hair | PARTIAL（既有 Humanoit authoring/renderer/runtime traces；AnyHair precision_edits.cpp in-file function semantics、RootedRefinement six-stage semantics、CPU tube clearance 與 D3D11/HLSL backend 已深入；完整 cross-TU/API/consumer/parity/workflow 尚未閉合） | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md) |
| Clothing | INITIAL SAMPLE（selected Couture, sewn-pattern and tailored bake paths now traced to source primitives; full caller/workflow/backend closure remains open） | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md) |
| Application / Workspace / Persistence | PARTIAL | [SOURCE_DECOMPOSITION_PLAN.md §5](SOURCE_DECOMPOSITION_PLAN.md) |

這些文件是分階段 source samples，不代表完整 3,097-entry content verification、完整間接 caller graph、所有 writer/reader、測試執行或 parity。全域狀態一律以 SOURCE_DECOMPOSITION_PLAN.md 與 WORK_STATUS.md 為準。

## 4. 新增或延伸 source analysis 的規則

1. 先依 [DOCUMENT_MAP.md](DOCUMENT_MAP.md) 找出主題 owner，再在該 specialist file 搜尋 source path、symbol、consumer、format key 和既有結論。
2. 對照 source pin/commit：如果既有分析使用相同 commit 且已回答本次問題，直接引用並檢查其 coverage，不另寫一份同義分析。
3. 只有新 source revision、不同 consumer、不同 backend、缺失的 lower-level proof、發現矛盾或新增 test evidence，才在原權威章節補充差異；保留舊結論的來源基準，不以新文字掩蓋舊行為。
4. 只有主題尚無合適 owner，且內容形成可獨立維護的功能邊界時才建立新檔。新增後必須更新本索引、DOCUMENT_MAP 與相關任務路由。
5. 不以時間順序把同一主題不斷 append 成新的 §19、§20；按資料／功能責任把新證據放回既有章節。重複資料改成 cross-reference，不複製全文。
6. 本索引只改路由與狀態指標；不把 specialist evidence 複製回此處。

## 5. Source evidence 最低紀錄

每筆新增分析至少包含：pinned repository/commit、source path 和 symbol、direct/indirect caller 與 feature purpose、輸入/輸出資料語意、低階運算或資料移動、相關 tests/fixtures、已確認與未確認範圍。不能確認者標示 UNKNOWN/PENDING；讀過 source 不等於測試通過。
