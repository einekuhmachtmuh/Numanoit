# Last Work Report — 2026-12-29

## 工作範圍

依 WORKING_RULES.txt 繼續 Numanoit source decomposition。這輪沿既有 Hair/Clothing owner 擴展到 Humanoit Loose garment、motion preview、NeDO packet/service 和 sewn-pattern solver selected lower layers；只做 pinned source reading、SHA 核對及規劃文件/inventory 更新，沒有進入 production implementation。

## Baseline

- Numanoit：main；task-start live HEAD b701611f192e759c5f08f9fe2c08fe47ba9530c3。
- Humanoit：1.4.0，commit b802c2a8429c640fa871c23e3491e76a5778f9f4；重新核對無 source-pin drift。
- Humanoit tree：3,097 entries（159 directories、2,938 blobs）；tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71。
- Inventory：159/159 directories TREE_TYPE_VERIFIED；371/2,938 blobs CONTENT_VERIFIED；2,567 blobs NOT_READ_IN_CENSUS。

## 本輪新增 source trace

- Loose live path：closure owns pattern/rest/cloth/pins/held/pose/cache/render/lifecycle; bakeInput().valid() rejects stale result application.
- Display path：coarse authoritative simulation cloth is sampled into a subdivided/fold-split display mesh; display clearance must not mutate physical particle positions.
- Motion preview：raw per-sample attachment buffers remain separate from preview display arrays; multi-sample NeDO packet produces returned cloth state then render attributes.
- Backend path：garmentInput → bake-request → /api/clothing/nedo/garment → cloth-bake service → garment.py；fixed 1/300 s and 5 iterations. Selected Warp kernels and NeDO-Metal MLX/Warp low layers were read. Tailored /api/clothing/bake → solve.py → NedoSolver is a separate route and remains open.
- Native/licensing boundary：pattern portable route uses Warp for physical/contact/DAT work and NeDO native network_forward for optimizer inference；NeDO-Blender GPL-3.0-or-later and NeDO-Metal Apache-2.0/NOTICE must be handled separately.
- New source-level tests：9 loose + 8 preview-garments cases read, not run.

## Files updated

| File | Change |
|---|---|
| docs/source-audit/HAIR_CLOTHING_AUDIT.md | Added §16.2.2 with source hashes, data ownership, backend split, selected kernel trace and remaining scope. |
| docs/SOURCE_FILE_INVENTORY.csv | Promoted 8 new Humanoit blobs after complete content read and exact SHA/size verification. |
| docs/SOURCE_DECOMPOSITION_PLAN.md | Updated Clothing evidence, SD-4 output and global inventory counters; status remains INITIAL SAMPLE. |
| docs/SOURCE_LOWER_LAYER_AUDIT.md | Updated §16 routing and Clothing status summary. |
| docs/WORK_STATUS.md | Corrected task-start baseline, updated inventory counters/Clothing evidence/next scope. |
| docs/WORK_LOG.md | Appended this source batch. |
| docs/LAST_WORK_REPORT.md | Refreshed handoff. |

## Validation and limits

- 8 inventory rows promoted; target rows were verified against Humanoit pinned blob SHA and byte size. Inventory totals: 371 verified + 2,567 unread = 2,938 blobs.
- 17 regression cases read; no tests executed. No build, native compilation, runtime/visual comparison, parity test or benchmark.
- No Numanoit C11/HLSL/Win32/D3D/runtime implementation started.
- Clothing remains INITIAL SAMPLE; Hair remains PARTIAL; all other workstream states unchanged unless recorded in SOURCE_DECOMPOSITION_PLAN.md.
- SOURCE_DECOMPOSITION_PLAN.md §8 global implementation-readiness gate remains CLOSED.

## Next work

1. Continue SD-0 bounded batches; 2,567 Humanoit blobs still need full content verification and semantic role/source mapping.
2. Continue SD-4 with tailored /api/clothing/bake → solve.py → NedoSolver; then fitted/other pattern variants, solve-cache/drape persistence, complete callers and worker cancellation/error/late-result edges, material/shader/render and independent numerical oracles.
3. Continue SD-3 Hair branches already listed in WORK_STATUS.md; avoid repeating the completed CurveRefiner method-level material.
4. Complete the remaining SD packages and global §8 review before any production implementation.

## Documentation commits

- HAIR_CLOTHING_AUDIT.md: 661a9f36758c389a22cfcdae3e46cecf24d072a2
- SOURCE_FILE_INVENTORY.csv: 9e34bc74c702aa4882b5742ac3f3f640abb024d8
- SOURCE_DECOMPOSITION_PLAN.md: 30add83d0ada08182c9994aa02db0ec078da557d
- SOURCE_LOWER_LAYER_AUDIT.md: 2eb25e0efb9a69536876a04a8bffd459deec34f9
- WORK_STATUS.md: d14c43935f44ba6a13afb0dfb702d1118f978723
- WORK_LOG.md: bf037ff8e180243a7274235f0e9de5dfc30cea93