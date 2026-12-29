# Last Work Report

## 本輪結論

本輪在既有 source decomposition gate 下完成兩部分研究：

1. 第二輪 Body/Rig/Pose/Dynamics source trace，已寫入 SOURCE_LOWER_LAYER_AUDIT.md §17，並把相關 workstream 狀態標記為 PARTIAL。
2. 建立 Humanoit pinned tree 的 path-based file inventory ledger：SOURCE_FILE_INVENTORY.csv，共 3,097 rows。但所有 file rows 均標記 NOT_READ_IN_CENSUS，因此這只是 SD-0 的初步角色候選盤點，不是內容驗證或完整 source audit。

Numanoit production implementation 仍未開始；no-compression policy 維持不變。

## Source baseline

- Humanoit 1.4.0 commit：b802c2a8429c640fa871c23e3491e76a5778f9f4
- Humanoit root tree：9f87847df26956b0fce3f41dcf651f7eb47c0d71
- Tree：3,097 entries；159 directories；2,938 blobs；API response not truncated.
- Numanoit main HEAD before this SD-0 documentation commit: 6bb2764707d128faf0a4ae8e12c02411eaf5b170

## New Body/Rig/Pose/Dynamics findings

- App has distinct Epic and Momentum engine branches.
- Momentum rig: 127 joints, 127×7 local channels, sparse parameter rows, 750 corrective features into 3,000 ReLU hidden scalars, 3×4 affine skin palette, up to 8 influences per vertex.
- Epic poser: hierarchical forward transforms, bind-relative affine palette, sparse weighted deform, correctives, foot lock, arm clearance, surface relief and ground correction; separate 54,412-vertex / 342-bone shape-dependent skin table.
- Support audit: bindBody → bodyMomentum → centredMomentum → normalSupport → groundSupport → ankleWork/solveAnkle; explicit contact/friction constraints and residuals.
- FMR1 body/momentum.fmr is excluded; Epic skin-v1.bin provenance/rights remain open. Tests were inspected only, not executed.
- Details: SOURCE_LOWER_LAYER_AUDIT.md §17.

## SD-0 inventory

- Added SOURCE_FILE_INVENTORY.csv: all 3,097 tree objects with path/type/mode/SHA/size, provisional role label, rule basis and NOT_READ_IN_CENSUS status.
- Candidate counts: 1,449 source; 743 tests; 389 scripts/tools; 96 docs/legal; 136 assets/data; 75 UI/styles; 21 build/manifest; 25 structured data pending; 4 empty markers; 159 directories.
- Role assignments are based on path/extension, not file content. The 0 UNKNOWN_PENDING count means every entry received a candidate label, not that all semantics were identified.
- Next SD-0 work: review file contents, identify generated/obsolete/vendor/source roles, map runtime sources and scripts to actual workflows/callers/tests/assets/license.

## Updated files this round

- SOURCE_FILE_INVENTORY.csv (new).
- SOURCE_DECOMPOSITION_PLAN.md (inventory ledger and content-verification gate wording).
- DOCUMENT_MAP.md (inventory responsibility/index).
- WORK_STATUS.md (SD-0 status).
- WORK_LOG.md (append-only record).
- LAST_WORK_REPORT.md (handover).

## Not done

- No C11/HLSL/runtime/build/test source or production code.
- No Numanoit tests executed; no UCRT64 build; no Windows/D3D runtime; no PE audit; no Blender executable round-trip.
- No 7-Zip invocation or converter script.
- No MHR/private model assets downloaded/read.
- Global implementation-readiness gate remains closed.
