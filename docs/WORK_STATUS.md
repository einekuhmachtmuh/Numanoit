# Numanoit 工作狀態

更新日期：2026-12-28
工作 branch：main
目前狀態：**source/feature-scope research expanded; native implementation not started; user scope decision pending.**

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
- package.json direct dependencies, package-lock v3 counts, representative call sites and feature-level consumers were inspected.
- Three.js WebGLRenderer/OrbitControls, embedded GLSL ShaderMaterial paths, body/face/hair/clothing/rig/motion modules, browser I/O, .humanoit archive validation, MediaPipe, meshoptimizer, three-mesh-bvh, React UI, Zod/Acorn consumers, MCP/Companion, optional cloth/hair solvers and license records were inspected.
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
- docs/TRANSLATE.md: expanded source-level feature/dependency boundary audit, browser I/O conversion, archive compatibility, native replacements and license/security limits.
- docs/FEATURE_SCOPE_OPTIONS.md: detailed retain/defer/omit matrix, three product-scope options, project-format and asset decisions.
- docs/IMPLEMENT_PLAN.md: phase definitions and acceptance gates.
- docs/IMPLEMENT_DETAIL.md: proposed interfaces, ownership, data/renderer/thread contracts.
- docs/NAMING_CONVENTIONS.md: naming rules.
- docs/WORK_LOG.md: dated research/documentation history.
- docs/LAST_WORK_REPORT.md: initial research and documentation report.
- docs/WORK_PROMPT.txt: task resumption instructions.

## 4. Next task

**P0 — source/data contract freeze and user feature-scope decision.**

1. 由使用者在 docs/FEATURE_SCOPE_OPTIONS.md 的 Option A/B/C 中選定長期 scope 與第一個 milestone；或逐項決定 Hair、Clothing、Rig/Animation、project compatibility、asset supply。
2. 完成 package-lock transitive dependency 的 consumer/source attribution，而不只記 package counts。
3. 完整列出 localStorage、IndexedDB、project autosave/recovery、archive schema、version migration 及 attachment ownership。
4. 建立 Three.js/addon loader/exporter map、GLSL ShaderMaterial → HLSL pass inventory、material/resource binding map。
5. 完成 Web APIs/workers/fetch/routes、Companion/MCP/service inventory；已建議不移植的服務可標記 excluded。
6. 建立 synthetic C test fixtures 與 asset provenance/license register，並凍結 .humanoit read-only/full/no-support 決策。

只有在 scope gate 與 source/data contracts 通過後，才進入 P1 Win32 shell / D3D11.1 smoke renderer。

## 5. Acceptance evidence

No implementation gates have passed. Completed work is source inspection, feature-scope analysis and documentation only; Option A/B/C has not been selected. This document must not be interpreted as evidence of a working build or executable.
