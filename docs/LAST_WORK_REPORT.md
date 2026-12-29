# Last Work Report — 2026-12-29

## 工作範圍與來源 pin

本次從 Numanoit `main` 的 live HEAD `c8ce4fd2969c8a33e9e1bb7f46faa9dd7f35e871` 繼續。前一工作批次起點 `e526c4ecb3e7b7925aeedf3675e13ab1c8d8a90d` 到本次續查起點已有 9 個文件 commits；沒有因此把先前記錄的 task-start SHA 當成目前 live HEAD。

依序重新讀取 `WORKING_RULES.txt`、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md`、`docs/WORK_STATUS.md)，先查既有 Hair specialist owner，將本次分析補入 `docs/source-audit/HAIR_CLOTHING_AUDIT.md`，沒有建立重複的 audit 文件。

- Humanoit：`azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`。
- AnyHair：`baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f`。

## 本次完成的 source decomposition

### 1. Precision edits

完整讀取 AnyHair `native/src/precision_edits.cpp`，2,139 lines / 108,769 bytes。現在該檔所有 in-file function bodies 都已有 source-level semantic review，內容包括：

- Bang rim 的 shape-preserving Hermite/PCHIP-like spline、slope constraints、trim/extend binary search 和逐段 support validation。
- Ahoge return 的 apex/descending-leg/crown-bed 判斷及 terminal opening。
- `CrownContinuations` 的 spatial hash、donor eligibility、27-cell candidate query、score/top-8 selection、intermediate handoff geometry 和 per-segment support/barrier validation。
- Crown gap repair 的 triangle-area/occupancy weighting、deterministic seed、scalp pin、flow-guided strand generation、donor graft。
- Unsupported return、folded-tip/tail release、distal retrace/hook、peer-supported return/neck repair、crest rounding/fairing 等 terminal edits。

已將 class/隱藏狀態轉成可描述的資料責任：cell buckets/entries、candidate score、handoff controls、per-curve proposed paths、surface query/support predicates、stage budgets 和 row-local commit。這是去物件化分析，不是已完成 Numanoit data schema 或 implementation spec。

### 2. RootedRefinement / postpass

完整讀取 AnyHair `native/src/precision_postpass.cpp`，2,996 lines / 162,194 bytes，並以 `c_api.cpp::refine_draft()` 核對 caller 和實際 stage 順序：

```text
synthesize_clumps
  -> open_ahoge_tips
  -> snap_bang_rim
  -> bridge_crown_gaps
  -> root_groom
  -> shaft radius ceiling
  -> refine_rooted_curves
       -> fit_and_comb
       -> recover_siblings
       -> refine_silhouettes
       -> resolve_sampling
       -> reseat_and_pack
       -> clear_and_compact
```

已逐項拆解各 stage 的資料輸入、暫存狀態、candidate validation、commit/rollback 和 output remapping。也核實 hair-card strips 有不同 stage graph：`refine_rooted_curves()` 在 strip branch 只執行 `clear_and_compact()`，不執行普通 mesh 的 fitting/comb/sibling/sampling/reseat pipeline。

### 3. D3D11 / HLSL lower layer

完整讀取 AnyHair `gpu_surface_accel.hpp` 和 `gpu_surface_accel_d3d11.cpp`（1,549 lines / 58,387 bytes），追到：

- BVH4 node/triangle structured buffers、immutable SRV、constant buffers、UAV、staging buffer 及其 host/shader ABI。
- `CS_NearestExteriorBatch` 的 BVH4 nearest traversal。
- `CS_FitEnvelopeResident` 的每 curve 32-thread group、groupshared control buffers、surface correction、tangent bend projection、chord clamp、cavity/part checks 和 result flags。
- D3D11 device/context creation、dynamic DLL loading、HLSL CS 5.0 compile/cache、dispatch、Map/Unmap、staging readback、resource unbind、COM Release 和 CPU fallback。
- GPU `needs_cpu` / `valid_geom` 結果狀態及 CPU double-ray fallback。

一項直接影響 Numanoit 設計的差異：AnyHair accelerator 自行建立 D3D11 immediate context，再以 process-wide mutex 序列化；Numanoit `WORKING_RULES.txt` 規定 immediate-context 操作由 renderer owner thread 負責。因此 AnyHair host architecture 不能直接照搬，只能研究 shader algorithm、buffer representation、fallback contract 和可驗證的 query semantics。

## Test / execution status

讀取了 AnyHair 下列 test sources 的代表性 ranges，確認其 output-level contract：

- `tests/test_v010_unified_cpp.py`：explicit scalp/head clearance、root pin/barycentric/UV、gather index、exterior chord 和 curvature/sampling。
- `tests/test_front_auto_bvh4.py`：BVH4、open-head clearance 和 crown roots。
- `tests/test_groom_contracts.py`：native data/ABI/field ownership contracts。

這些 tests 沒有在本次執行；讀取的範圍沒有找到專用 CPU-vs-D3D11 envelope parity test 或 HLSL intermediate-state readback oracle。沒有執行 Humanoit/AnyHair/Numanoit build、tests、runtime、GPU readback、benchmark 或 parity run。

本次只讀取上游 AnyHair repository，沒有增加 Humanoit 的 inventory rows。Numanoit inventory 仍為：

- 3,097 tree entries：159 directories、2,938 blobs。
- 159/159 directories：`TREE_TYPE_VERIFIED`。
- 427/2,938 blobs：`CONTENT_VERIFIED`。
- 2,511/2,938 blobs：仍為 `NOT_READ_IN_CENSUS`。

## 已更新文件

- `docs/source-audit/HAIR_CLOTHING_AUDIT.md`：新增 §16.5.9.9（RootedRefinement 全 stages、sampling recovery、D3D11/HLSL backend）與 §16.5.10.7（precision edits 全 in-file functions）；同步修正 source semantic coverage 註記。
  - Commit：`11b1a7efbcc475a7c1dc7d8e7556192cb7f1bc7f`
- `docs/SOURCE_DECOMPOSITION_PLAN.md`：更新 427/2,938、2,511 uninspected 和 Hair closure description。
  - Commit：`121f4fae294d77ef6eac139088e82388b3a2233b`
- `docs/SOURCE_LOWER_LAYER_AUDIT.md`：更新 §16 source route 和 Hair status。
  - Commit：`4846c7904cceaf69604e2bfd6b86191375dc78f0`
- `docs/WORK_STATUS.md`：記錄本次 live baseline、source coverage、remaining work 和 gate。
  - Commit：`d5f00f1c045891829d753f6834eb70131644beda`
- `docs/WORK_LOG.md`：追加本批 source pin、stage trace、test limitations 和下一步。
  - Commit：`4adf1e7604cd2af120f784cb28ec6e60b8b5955f`
- `docs/LAST_WORK_REPORT.md`：更新為本次續查交接報告。

## Remaining gaps

這次不是 Humanoit 全 repository audit 的完成，也不是 Hair subsystem 的完成。Humanoit 本身本次沒有新增 source blobs 的內容查核；SD-0 還有 2,511 blobs 未完成 full content/semantic-role review。AnyHair 上游 source research 也不能替代這項工作。

Hair 仍為 PARTIAL。尚待閉合的重點：

- AnyHair cross-translation-unit helpers/callers，以及 `geodesic_and_clumps.cpp`、`strand_rooting.cpp`、`strand_root_fitting.cpp`、`facial_hair.cpp` 的完整 semantic coverage。
- C/WASM/Cards exports 和所有 direct/indirect consumers。
- `parallel_ranges`、thread scheduling、SIMD/scalar parity、buffer allocation/reuse/overflow、exception/error/cleanup、GPU scheduling 和 resource lifetime。
- CPU/GPU numerical parity、GPU readback、獨立幾何/外觀 oracle。
- Humanoit 所有 Hair tools/edit operations、portrait/game/export、persistent readers/writers/migrations、shader/material/pass/D3D transfer、worker/session failure/late-result。
- 第三方 dependency、toolchain、license 和 data provenance。

## 下一步順序

依 `SOURCE_DECOMPOSITION_PLAN.md §6`，不因 Hair 單一 upstream 檔案已深入分析而跳過全域工作順序：

1. 優先繼續 SD-0：逐檔完成剩餘 2,511 個 Humanoit blobs 的內容、semantic role、feature/caller/test/asset/license mapping。
2. 依序完成 SD-1 async/event/callback/failure graph 與 SD-8 format writer/reader/migration closure。
3. 後續 Hair work 依 call graph 追完 AnyHair 其他 native translation units、headers/helpers、C/WASM/Cards consumers，再建立獨立 numeric/GPU oracles。
4. SD-0～SD-11 及 `SOURCE_DECOMPOSITION_PLAN.md §8` readiness evidence 全部通過之前，不開始 Numanoit production implementation。

**Global implementation gate：CLOSED。** 本次沒有建立 Numanoit production C11、HLSL、Win32、D3D、runtime、build 或 executable test code。
