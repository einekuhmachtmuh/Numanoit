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
