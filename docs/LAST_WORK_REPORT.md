# Last Work Report — 2026-12-29

## Scope and baselines

Continued the Numanoit audit from task-start live main HEAD 03d1b1a0c0b17df7e0805659e7915606ae75348b. Read the startup documents in the required order, beginning with WORKING_RULES.txt. The Humanoit source pin remains 1.4.0 at b802c2a8429c640fa871c23e3491e76a5778f9f4; no pin drift was observed.

The work remained within source research and documentation. The hard stop in SOURCE_DECOMPOSITION_PLAN.md §8 was observed: no production implementation was started.

## Completed bounded source trace

Added docs/source-audit/HAIR_CLOTHING_AUDIT.md §16.2.3, tracing the separate Humanoit tailored /api/clothing/bake path. The trace covers:

- clothingWorkspace / createTailored closure state, rest queue, input snapshots, cancellation and stale-result fences;
- sparse eight-corner body bind lattice, trilinear interpolation, fitted display projection, leg partition and fold-clearance helpers;
- process service and Companion command selection, separating solve.py from the distinct sewn-pattern garment.py route;
- Python panel proxy construction, material/anchor/stitch terms, 1/120 s NeDO stepping, transfer weights back to the high-resolution garment and final clearance;
- Python Body ownership wrapper down to the full C++17 Body BVH source;
- NeDO flat ClothModel buffers, rest-geometry preprocessing, NedoSolver step ordering, NumPy VT/EE contact and DAT reference algorithms, plus selected C99 native interfaces;
- optional Apple MLX optimizer boundary and the 50-sample pullover motion/seam/fold-support path.

This is a bounded route trace, not a complete Clothing audit or complete NeDO source audit. In particular, the C99 translation unit and ABI were inspected only at selected functions/ranges; scalar/SIMD, NumPy/C/MLX parity and all failure/concurrency behavior remain unverified.

## Inventory

Read and SHA/byte-size verified 19 previously unverified Humanoit blobs:

- 11 runtime sources under src/clothing;
- 1 source test, tests/clothing/tailored.test.mjs;
- 7 solver/setup files under scripts/cloth-bake.

The inventory now records:

- 3,097 total tree entries;
- 159/159 directory objects TREE_TYPE_VERIFIED;
- 446/2,938 blobs CONTENT_VERIFIED;
- 2,492/2,938 blobs still NOT_READ_IN_CENSUS.

Exact paths, blob SHAs, byte counts and classification notes are recorded in docs/SOURCE_FILE_INVENTORY.csv.

## Important distinctions and constraints

The legacy drape cache uses Int16 displacement quantization. That representation is not accepted as a Numanoit project/cache design under the existing no-compression/no-quantization rule.

The tailored path's Body BVH is C++17; it is research evidence, not code that can be directly inserted into the C11 target. NeDO-Blender is pinned to 50feb2ca5fa6e9c20010ca0a78c32f7b3c757720 and declares GPL-3.0-or-later. NeDO-Metal is pinned to 6322482fb651c9f0c5016c982587b8d3acc442a2 and declares Apache-2.0 with upstream NeDO/Newton/Warp/MLX notices. The original NeDO source/weights provenance is recorded in those notices. No license clearance is claimed; every reused component and model weight requires a separate rights decision.

## Tests and execution

tests/clothing/tailored.test.mjs was read, not executed. No Humanoit/Numanoit tests, builds, Python probes, solver processes, GPU readbacks, numerical parity runs or benchmarks were executed. No Humanoit source was modified. No Numanoit production C11/HLSL/Win32/D3D/runtime/build/test implementation was created.

## Documents updated

- docs/source-audit/HAIR_CLOTHING_AUDIT.md: added §16.2.3 tailored route / backend / primitive trace.
- docs/SOURCE_FILE_INVENTORY.csv: verified the 19-blob batch; 446/2,938 content-verified.
- docs/SOURCE_DECOMPOSITION_PLAN.md: updated Clothing evidence and current SD-0 counts; global gate remains CLOSED.
- docs/SOURCE_LOWER_LAYER_AUDIT.md: updated the §16 specialist index and Clothing status description.
- docs/WORK_LOG.md: appended the source pin, bounded findings, execution limits and remaining work.
- docs/WORK_STATUS.md: updated current source counts and workstream evidence.
- docs/LAST_WORK_REPORT.md: replaced with this handoff report.

## Remaining work / next order

1. Continue SD-0 first: content-review the remaining 2,492 Humanoit blobs and map semantic roles to features, callers, tests, assets and rights. Do not infer semantic verification from path/extension candidates.
2. Close SD-1 async/event/callback/failure paths and SD-8 format writer/reader/migration edges in the prescribed order.
3. Continue Clothing from the new §16.2.3 trace: all createLayer and wardrobe callers; complete NeDO C99 translation-unit/ABI/threading/failure closure; independent Body BVH, contact, DAT, seam, fold and solver fixtures; parity matrix; renderer/material/shader and persistence closure.
4. Keep Hair and other workstreams at their documented levels until their own workflows and dependencies are closed.

Status: Clothing remains INITIAL SAMPLE. Humanoit inventory audit remains IN PROGRESS. SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED. No production implementation.
