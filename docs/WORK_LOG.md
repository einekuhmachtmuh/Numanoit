# Numanoit 工作紀錄

本文件保存日期化研究、設計決策、source changes 與驗證範圍。最新狀態以 WORK_STATUS.md 為準；本文件中的舊狀態不得覆蓋 current status。

## 2026-12-28 — Repository initialization and Humanoit source audit

### 起始狀態

- Numanoit repository 在本輪檢查時為空 repository，沒有 main branch ref，也沒有可沿用的 source 或工作文件。
- 因此本輪採首次提交方式建立 README 與工作文件；沒有覆寫既有檔案。
- Humanoit source snapshot：b802c2a8429c640fa871c23e3491e76a5778f9f4，commit message 為 Release Humanoit 1.4.0 (#175)，commit date 2026-12-27。
- Silk reference branch：native-d3d11-stable-0.0；查核時 HEAD 40c08efaf926e120814f2e01ca3693ae4b16982b。

### Research completed

- Read Humanoit repository tree and principal manifests/entrypoints.
- Inspected package.json: 20 direct production dependencies and 7 direct development dependencies. Parsed package-lock v3: 182 package instances, 178 unique names, 21 production-marked entries (including transitive scheduler), 161 dev-marked entries and 53 optional entries (overlapping with dev flags). Per-package consumer/source attribution remains pending.
- Inspected representative Three.js stage/figure, project storage/archive validation, browser folder/file adapters, MediaPipe detector, meshoptimizer call sites, BVH call sites, MCP server/bridge, Companion entry and service integrations.
- Read Humanoit license summary and Companion documentation to identify third-party, model/data and external tool boundaries.
- Read Silk D3D_11_1_OPT_GUIDE and sampled its README, Makefile, implementation plan/detail, work status/log/report and naming conventions as engineering/document structure references.
- Verified key Microsoft Learn pages for D3D11.1 feature overview, timestamp/disjoint query behavior, WinHTTP and IFileOpenDialog.
- Further verified D3D11CreateDevice (explicit FL 11_1 request; NULL feature-level list omits 11_1), SHGetKnownFolderPath, QueryPerformanceCounter, and BCryptOpenAlgorithmProvider/CreateHash/HashData/FinishHash/CloseAlgorithmProvider/GenRandom. The official API links were added to TRANSLATE.md; corresponding handle/path ownership is noted.

### Documentation created

- README.md
- WORKING_RULES.md
- docs/TRANSLATE.md
- docs/IMPLEMENT_PLAN.md
- docs/IMPLEMENT_DETAIL.md
- docs/WORK_STATUS.md
- docs/NAMING_CONVENTIONS.md
- docs/WORK_PROMPT.txt
- docs/WORK_LOG.md
- docs/LAST_WORK_REPORT.md

### Decisions recorded

- Target remains C11 + Win32 + D3D11.1 FL 11_1 + SM5.0 + MSYS2 UCRT64 build + MSYS2-independent runtime.
- The project is a native reimplementation with explicit feature/data compatibility, not a direct WebGLRenderer substitution.
- Browser storage, archive security, project migration, native UI, geometry algorithms, AI inference, cloud integration, Companion and MCP are separate subsystems.
- D3D11 immediate context belongs to one renderer thread; CPU workers do not call it.
- Initial release excludes services that are not necessary to prove a native editor/renderer baseline.
- Asset provenance and redistribution permissions are mandatory acceptance criteria.

### Validation and limitations

- GitHub create-file calls succeeded. All ten repository files were subsequently fetched from main for read-back verification; the TRANSLATE.md dependency-count correction and expanded source index were also read back.
- No Numanoit C source or shader was created.
- No MSYS2 UCRT64 compiler, Windows SDK/D3D runtime or Windows machine was used.
- No build, test, D3D11 runtime, PE import audit, standalone run or performance measurement was executed.
- The Humanoit audit is broad but not complete: package-lock counts and major transitive groups are recorded, but consumer/source attribution, every source call site, every project migration path, all built-in asset manifests and all shader passes remain to be inventoried.


## 2026-12-28 — Expanded source audit and feature-scope options

### Work performed

- Re-read current Numanoit WORKING_RULES.md and WORK_PROMPT.txt before continuing. Corrected malformed inline-code delimiters in the WORKING_RULES workflow bullet and added FEATURE_SCOPE_OPTIONS.md to the required reading order for scope work.
- Re-fetched Humanoit main and confirmed it still points to Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4.
- Read Humanoit README, editor guide, packages guide, Companion guide, browser/MCP architecture guide, local setup guide and LICENSES.md.
- Inspected representative source consumers for Three.js renderer/materials and embedded ShaderMaterial programs; project archive/library and browser file handles; MediaPipe; BVH; meshoptimizer; hair mesh-to-groom worker; cloth backend adapter; React/ReactDOM; Zod; Acorn; pako; accessory validation; rig optimization; scan reduction and export.
- Counted representative source directory entries from the recursive tree. These are tree-entry counts, not LOC, complexity estimates or the number of files that must be ported.
- Confirmed the distinction between core Hair/Clothing authoring and optional SAFE-Hair/NeDO/Companion integrations.
- Created docs/FEATURE_SCOPE_OPTIONS.md with Option A/B/C, feature-level retain/defer/omit recommendations, package-removal conditions, project compatibility choices and asset distribution choices.
- Updated docs/TRANSLATE.md and docs/IMPLEMENT_PLAN.md to add the source-level feature boundary audit and a scope-decision gate before large-scale implementation.
- Updated README.md and docs/WORK_PROMPT.txt navigation, WORKING_RULES.md reading order and WORK_STATUS.md.

### Main decisions proposed, not approved

- Recommended engineering strategy: Option B (phased native character editor); keep Hair/Clothing as long-term core workflows but defer high-cost solver slices.
- Proposed exclusions from the native application: browser hosting APIs, Companion/MCP, AI Wizard and cloud-provider workflows, voice, SAFE-Hair portrait generation, MediaPipe inference, anatomy/research-only inspectors and developer-only web/QA tools.
- Proposed project compatibility strategy: .humanoit read-only importer followed by a versioned Numanoit native project format, subject to user choice.
- Proposed asset strategy: synthetic development fixtures and user-supplied/licensed model assets; do not redistribute the default Epic/MetaHuman pack without explicit rights.

### Validation and limitations

- Key claims have source references pinned to the Humanoit 1.4.0 commit, including actual consumer files for the dependencies discussed.
- The source audit remains incomplete: all imports, all shader passes, all localStorage keys, every project migration, all asset manifests and every optional solver path remain to be mapped.
- No Numanoit C source/header/HLSL/build/test code was created. No UCRT64 build, Windows runtime, D3D11.1 device test, PE audit or performance measurement was run.
- Option A/B/C and individual compatibility choices remain unselected. No product feature was deleted from actual application source; Numanoit has no application source yet.


## 2026-12-28 — Option B approval and low-level source audit

### Scope decision

- User selected Option B.
- Hair grooming and Clothing pattern/sewing are required long-term core functions, deliberately scheduled after the first body/editor milestone. They are not deleted or optional.
- Independent decisions remain open: Momentum-only vs Epic engine scope, MHR asset acquisition/right-to-redistribute, .humanoit compatibility, GLB/OBJ subset and detailed solver parity.

### Source-level investigation

- Re-read WORKING_RULES.md and WORK_PROMPT.txt, then re-read current work status, plan, feature options, translation and implementation detail before source changes.
- Confirmed Numanoit main at task start was a726d4dab7c8f1f0dfeb763206438c61d35aa751; recursive tree had 12 entries and was not truncated.
- Pinned Humanoit main at b802c2a8429c640fa871c23e3491e76a5778f9f4; inspected app/models.js/runtime.js, body/index.js/archive.js/rig.js/parameters.js/shape.js/regions.js/creases.js/forefoot.js, scripts/body/pack.py, studio/stage.js/figure.js and project-file/storage/license sources.
- Distinguished Epic character component decoder path from Momentum FMR path. The Momentum call chain is the selected source algorithm baseline for initial native body work; it is not Epic Face parity.
- Traced FMR1 gzip/header/JSON typed-array descriptors; canonical versus UV-split topology; 8 influence weights; 127-joint FK/quaternion/affine palette; 45 identity coefficients; 204 parameters; 750 pose features; 3,000 hidden ReLU units; corrective vectors; 8-weight LBS; anatomical sculpt, forefoot and crease passes.
- Read Three.js r181 BufferGeometry, BufferAttribute, WebGLRenderer and OrbitControls source excerpts. Native design keeps array and draw/resource responsibilities, not class hierarchy.
- Confirmed public/body tracked tree has LICENSE.txt and NOTICE.txt only, no momentum.fmr. scripts/body/pack.py expects local MHR assets. Actual model data/hash/redistribution remains blocked pending acquisition and rights review.
- Read upstream fflate 0.8.4 source/package.json, zlib 1.3.1 source/license, yyjson source/header/license, cgltf 1.15 source/license and miniz API header/license. zlib/yyjson/cgltf are candidates only; no package was vendored or built. miniz is not selected as direct gzip replacement because the inspected header states its zlib-style API does not support gzip headers.

### Documentation changes

- Added docs/SOURCE_LOWER_LAYER_AUDIT.md with source call graph, FMR1 layout, algorithm order, data-oriented C structures, D3D responsibilities, candidate C libraries, diagnostics, test fixtures, blockers and pinned source index.
- Updated FEATURE_SCOPE_OPTIONS.md to mark Option B selected; Hair grooming and Clothing pattern/sewing required-later core.
- Updated IMPLEMENT_PLAN.md with phases 0–12: diagnostics/shell, static D3D renderer, C geometry/data, Momentum solver, storage/interchange, first editor, face/skin, required hair/clothing authoring, solvers, rig/animation, optional integrations and release.
- Updated IMPLEMENT_DETAIL.md for NM_DEBUG/structured errors, FMR1/Momentum arrays and explicit draw-packet architecture.
- Updated TRANSLATE.md with low-level source/package results.
- Updated WORKING_RULES.md, README.md and WORK_PROMPT.txt for debug rules and source-audit read order.
- Updated WORK_STATUS.md and this WORK_LOG.md; latest report updated separately.

### Validation and limitations

- Changes are documentation only. No Humanoit or Silk repository files changed.
- No Numanoit C source/header/HLSL/build.sh/test source or asset was created.
- No UCRT64 compiler build, unit test, Windows/D3D11 runtime test, PE import audit, clean VM test or performance measurement was executed.
- Source audit is deeper for the Momentum first-body path but is not exhaustive for all Humanoit call sites, shader passes, asset packages, hair grooming internals, pattern/sewing internals, storage migrations or every dependency consumer.
- Option B approval does not approve .humanoit compatibility or MHR asset redistribution.
