# Numanoit 工作狀態

更新日期：2026-12-28
工作 branch：main
目前狀態：**documentation baseline created; native implementation not started.**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- Initial repository was empty when inspected.
- Initial documentation commits created README.md, WORKING_RULES.md and docs/TRANSLATE.md.
- No C source/header, HLSL, Makefile, build script, test source, binary asset manifest or runtime executable has been created.
- No MSYS2 UCRT64 build, Windows runtime test, D3D11 device test, PE import audit or performance test has been executed.

## 2. Research baseline

Humanoit audit snapshot:
- Repository: https://github.com/azakhary/humanoit
- Commit: b802c2a8429c640fa871c23e3491e76a5778f9f4
- Release commit date: 2026-12-27.
- Recursive repository tree: 3,097 entries; GitHub response not marked truncated.
- package.json direct dependencies and representative call sites were inspected.
- Three.js WebGL renderer, browser storage/file APIs, project archive validation, MediaPipe detector, meshoptimizer, BVH, MCP/Companion and license records were inspected.
- package-lock v3 已解析：182 package instances／178 unique names、21 production-marked／161 dev-marked entries；transitive ownership 與 source call-site mapping 尚未逐項完成。

Silk engineering reference:
- Repository: https://github.com/einekuhmachtmuh/silk
- Branch: native-d3d11-stable-0.0
- Inspected HEAD: 40c08efaf926e120814f2e01ca3693ae4b16982b
- D3D_11_1_OPT_GUIDE, README, Makefile, IMPLEMENT_PLAN, IMPLEMENT_DETAIL, WORK_STATUS, WORK_LOG, LAST_WORK_REPORT and naming conventions were sampled for engineering/document structure.
- Silk code and optimization claims have not been independently revalidated on Numanoit hardware.

## 3. Current docs

- README.md: project target and reading order.
- WORKING_RULES.md: mandatory workflow, C-only/platform/build, recursive impact, evidence and licensing rules.
- docs/TRANSLATE.md: initial source audit, dependencies, browser I/O conversion, license/security limits and phase outline.
- docs/IMPLEMENT_PLAN.md: phase definitions and acceptance gates.
- docs/IMPLEMENT_DETAIL.md: proposed interfaces, ownership, data/renderer/thread contracts.
- docs/NAMING_CONVENTIONS.md: naming rules.
- docs/WORK_LOG.md: dated research/documentation history.
- docs/LAST_WORK_REPORT.md: initial research and documentation report.
- docs/WORK_PROMPT.txt: task resumption instructions.

## 4. Next task

**P0 — complete source audit and feature contract freeze.**

1. Enumerate package-lock.json transitive dependency graph and all direct package import sites.
2. Audit all storage keys, IndexedDB schema/version, project autosave/recovery, archive schema and migration logic.
3. Build file-by-file Three.js/addon import map and all shader/material pass inventory.
4. Inventory Web APIs, workers, fetch endpoints, Companion routes and MCP tool schemas.
5. Establish approved synthetic fixtures and a license/provenance register.
6. Propose a minimum feature set for first native runnable milestone before creating renderer/application modules.

Only after this baseline should P1 create the Win32 shell and D3D11.1 smoke renderer.

## 5. Acceptance evidence

No implementation gates have passed. The only completed work is source inspection and documentation creation. This document must not be interpreted as evidence of a working build or executable.
