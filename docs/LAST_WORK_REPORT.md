# Last Work Report — 2026-12-29

## 工作目標與界線

依 WORKING_RULES.txt 繼續深化 Humanoit / AnyHair Hair source decomposition，這輪集中補完既有 HAIR_CLOTHING_AUDIT.md §16.5.10 留下的 CurveRefiner method semantics、caller lifecycle、底層 surface support/query primitives 與 test boundary。只做 source reading、交叉核對和規劃文件更新；沒有開始任何 Numanoit production implementation。

## 起始基準

- Numanoit branch：main；本輪開始時 live HEAD：6aa344939fdba555bb50f5de1a76b3c5b80286df。
- Humanoit：1.4.0，commit b802c2a8429c640fa871c23e3491e76a5778f9f4；重新查詢 live main，仍指向同一 pinned commit。
- AnyHair：baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f；pinned recursive tree 250 entries、26 directories、224 blobs、未截斷。
- Humanoit inventory 狀態未變：3,097 entries；159 directories 已 TREE_TYPE_VERIFIED；2,938 blobs 中 348 CONTENT_VERIFIED、2,590 NOT_READ_IN_CENSUS。本輪新增的 AnyHair upstream reads 不會提升 Humanoit inventory 計數。

## 本輪 read 與核對的 pinned source

| File | Blob SHA | Size / scope |
|---|---|---|
| AnyHair native/src/precision_curve_refiner.cpp | 1bd9db806de8b6e6a3d147c1721fed7b1902b999 | 2,640 lines |
| AnyHair native/src/precision_internal.hpp | ed528ebad99929e85f5fbe2d2dd9b53de20c8cb0 | 439 lines |
| AnyHair native/src/precision_edits.cpp | bfe110d5a7f5dba8bbecbe9c7bc46ec0b22222a9 | 2,139 lines |
| AnyHair native/src/precision_postpass.cpp | 0f6b05f07cce4d7465036daa2fe679e4215b9850 | 2,996 lines |
| AnyHair native/src/spatial_and_manifold.cpp | ce80be7f81920715fb5f17ff5c8da1e978a82ed1 | 3,691 lines |
| AnyHair native/src/groom_internal.hpp | 6b012029c6385b79d412d2486526bc8b8daf1d18 | 995 lines |
| AnyHair native/CMakeLists.txt | d680f8004b330faea78671bc5d6e32d85b55e9ae | 62 lines |
| AnyHair .github/workflows/ci.yml | cd357821b40a7af6d49a167a2fe5c7c23f811b98 | CI job definitions |
| AnyHair tests/test_front_auto_bvh4.py | 9d50baa4a83c255dbdd3132b93e7e66812c1d182 | 326 lines |
| AnyHair tests/test_groom_contracts.py | 676012c3476dd82958fa12a751c3cd39f94f2da7 | 870 lines |
| AnyHair tests/test_v010_unified_cpp.py | f8e787a9ddf261f419cc287cf4235f52ddf10e26 | 1,177 lines |

Full files were fetched through the pinned commit; semantic review is method-level/selected-range and does not imply every function or branch in each translation unit has been closed.

## 新增底層結論

1. CurveRefiner 是短生命週期 fitting workspace，不是每條 strand 的永久物件。它持有唯讀 SourceAnalysis / GeodesicField references 與 mm scalar，另持有 authored snapshot、work/proposal/comb/metric/system scratch arrays、controls/sites 和 12-way incoming chord records。RootedRefinement::fit 在 batch 內建立並重用 refiner；recover_siblings 的 parallel worker 有自己的 refiner/proposal state；resume_bending、recover、run 與 finish_sampling 位於不同 postpass stage。
2. run 的完整主要次序已補到 method-level：arclength resampling → return/repeated-stroke policy → optional crown-flow correction → six Jacobi passes → elastic/local bend fitting → physical length/turn metric → DP station selection → control relaxation → residual chord/bend repair → part launch/corner repair → monotone stream_u。
3. fit_bends、relax_elastic、choose_stations、relax_controls、redistribute_residual_chords、redistribute_long_strand、round_supported_corners、roll_part_launch、recover、filter_residual、expand_bending_span 與 relax_emitted_bends 的主要約束和 fallback 次序已寫入 §16.5.10.6。它們分別處理 lane-constrained local fitting、pentadiagonal elastic correction、ordered DP chord selection、bounded local control movement、local/global chord repair、finite-radius fillets、part-seam launch、bounded recovery 與 local banded least-squares correction；不是一個 generic spline/resample function。
4. 資料模型已攤平：immutable source context、authored lane snapshot、mutable per-curve samples、arc stations、metric/linear-system buffers、DP chord records、output point span 與 stream_u ownership。Native 方向只提出 explicit input/output spans + reusable caller-owned CurveWorkspace；容量、alignment、overflow 和 allocation-failure contract 尚未核實，不能據此直接寫 C11。
5. 已追到底層 support/query：has_exterior_within → has_within 使用 AABB squared-distance pruning、binary BVH/BVH4 traversal、triangle closest-point barycentric calculation 和 squared-distance test；BVH4 有 SSE2/NEON 及 scalar fallback。nearest_exterior 使用相同索引做 nearest witness；source_span_supported 用 midpoint 與長 segment quarter witnesses；exterior_edit_supported 使用 endpoint/midpoint/quarter witnesses；crosses_cavity 是 cavity barrier BVH segment ray-any-hit；crosses_part 是 parting signed-distance crossing + on-part check。
6. 測試邊界已明確：front_auto_bvh4 是 BVH4/open-head/crown regression；groom_contracts 是 architecture/ABI/field ownership contract；v010_unified_cpp 是 host/integration test source。已讀內容未見直接 CurveRefiner unit test / dedicated numerical oracle。這是對目前 inspected test surface 的結論，不能推論沒有任何間接 integration coverage。
7. CMake 把 precision edits / CurveRefiner / postpass 編入 C++20 desktop shared library。已讀 CI 工作列 web 與 Python/MCP/Groom contract jobs；本輪沒有 build。沒有測試、runtime、benchmark 或 visual parity 執行。

## 文件更新

| File | 本輪變更 |
|---|---|
| docs/source-audit/HAIR_CLOTHING_AUDIT.md | 新增 §16.5.10.6；更新 §16.5.10.5 semantic coverage 說明 |
| docs/SOURCE_DECOMPOSITION_PLAN.md | 更新 Hair coverage register 與 current-state description |
| docs/SOURCE_LOWER_LAYER_AUDIT.md | 更新 §16 route 與 Hair status |
| docs/WORK_STATUS.md | 更新本輪起始 HEAD、Hair status、next source work order、inventory/implementation state |
| docs/WORK_LOG.md | Append-only 新增本輪 source peel-down 記錄 |
| docs/LAST_WORK_REPORT.md | 本檔替換為本輪 handoff |

文件 commits（依序）：
- HAIR_CLOTHING_AUDIT.md §16.5.10.6：b7151f8658d5995fb4c735cfa5b061746330b2d1
- HAIR_CLOTHING_AUDIT.md semantic coverage refresh：caa94d1fa6d12ef97941d5444388ccd6e1cc203b
- SOURCE_DECOMPOSITION_PLAN.md：cfff52294150b55159b3189257abf54676a689df
- SOURCE_LOWER_LAYER_AUDIT.md：35181b46656f5f0bf493e3a87595a3427e3fec39
- WORK_STATUS.md：25b2b01bdde19f062cabc963c78d263dc4cc6561
- WORK_LOG.md：d8e6fb8dfc0a3fa6fac0f113a7e1b5ec574a0d81

SOURCE_FILE_INVENTORY.csv 未更動，因為本輪沒有新增 Humanoit blob 的 content verification。

## Validation and limits

- 本輪沒有執行 tests、CMake build、WASM build、Blender integration、runtime comparison 或 benchmark。
- 沒有建立 Numanoit C11/HLSL/Win32/D3D/runtime/build/test production source。
- Hair remains PARTIAL；global SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED。
- 2,590 Humanoit blobs 尚未完成 content verification；完整 Hair UI/editor/scene/export/persistence caller graph、facial/Cards output consumers、precision_edits 全部 fallback、precision_postpass 全 stage、SIMD/thread/exception/allocation/cleanup 和 independent oracles 均仍未閉合。
- AnyHair source audit 是 Humanoit 上游依賴的研究證據，不等於 Humanoit 本身的 file inventory、caller graph 或 implementation requirement 已完成。

## Required next work

1. 先閉合 precision_edits.cpp 所有 candidate/fallback/trim branches，及 precision_postpass.cpp 其餘 stage/data lifetime/worker/error paths。
2. 依 caller graph 續讀 geodesic_and_clumps.cpp、strand_rooting.cpp、strand_root_fitting.cpp、facial_hair.cpp/headers，以及 C/WASM/Cards exports and consumers；明確驗證 scalar/SIMD parity、thread scheduling、allocation reuse/overflow、exception/error/cleanup。
3. 為 CurveRefiner 與支撐查詢定義獨立 reference oracles：degenerate vectors、duplicate/near-zero stations、closed/open surfaces、multiple sheets、part seams、return hooks、ribbon、control-cap saturation、line-search fallback、stream_u monotonicity。
4. 按 SD-0 bounded-batch policy 持續讀取剩餘 2,590 Humanoit blobs，建立 source/feature/test/asset/license mapping；並依 SD-4/SD-2/SD-5/SD-6/SD-7/SD-8/SD-9/SD-10 收斂其餘 workstreams。
5. 僅在 SOURCE_DECOMPOSITION_PLAN.md §8 全部要求通過後，才開始 production implementation。
