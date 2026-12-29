# Humanoit 下游 source audit：Renderer / Dependencies / Native Boundaries

文件職責：集中保存 Three.js renderer 職責、依賴 consumers、native module candidate、diagnostics 與代表性 test contracts。正式產品 phase 由 IMPLEMENT_PLAN.md 管理，C API／ownership 由 IMPLEMENT_DETAIL.md 管理。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

## 5. Three.js renderer 對應：只重建責任，不翻譯 class hierarchy

### 5.1 Actual stage responsibilities

src/studio/stage.js creates a Scene, PerspectiveCamera, WebGLRenderer, shadow settings, controls, figure/floor/light/seat, resize observer, browser event handlers, quality pipeline and a render scheduler. src/studio/figure.js creates BufferGeometry, attributes, Mesh and Group; its update path writes CPU position/normal arrays, manages UV-split render geometry, bounds and feature meshes.

The native first pass should **not** port every light/floor/temporal-quality/portrait material. Start with:
- one Win32 HWND and one swap chain;
- one static/dynamic interleaved or separate vertex buffer and index buffer;
- one SM5.0 VS/PS pair;
- projection/view/world matrices in documented constant-buffer layout;
- depth test, back-face culling, solid fill, viewport, clear and present;
- CPU bounds/normals fixture;
- explicit resize/recreate and device-removed cleanup.

### 5.2 Algorithm extraction from Three.js

- BufferGeometry：no class port; native NmMeshData descriptors.
- BufferAttribute：no event/version objects; dirty generation/ranges tracked in the mesh owner.
- Mesh/Group/Object3D：first slice uses feature-owned transform arrays and explicit draw packets; no general scene graph unless later features prove it necessary.
- OrbitControls：no DOM event dispatcher or subclass. Implement a small Win32 camera state machine using pointer delta, wheel, capture/focus cancellation and spherical camera math; initially orbit/pan/dolly only.
- WebGLRenderer：no line-by-line translation. D3D11.1 has explicit input layout, shaders, constant buffers, blend/depth/rasterizer states, SRVs/samplers, RTV/DSV, swap chain and resource lifetime; map only the passes actually used by the native feature.
- ShaderMaterial：inventory source GLSL per material/pass then rewrite to HLSL SM5.0. src/studio/fabric.js is a composed shader program importing many feature-specific GLSL fragments; it cannot be treated as one simple body shader. Initial clay shader is deliberately a reduced visual feature, not parity.

Three.js source references (r181):
- [BufferGeometry.js](https://github.com/mrdoob/three.js/blob/r181/src/core/BufferGeometry.js)
- [BufferAttribute.js](https://github.com/mrdoob/three.js/blob/r181/src/core/BufferAttribute.js)
- [WebGLRenderer.js](https://github.com/mrdoob/three.js/blob/r181/src/renderers/WebGLRenderer.js)
- [OrbitControls.js](https://github.com/mrdoob/three.js/blob/r181/examples/jsm/controls/OrbitControls.js)

## 6. External package source audit and proposed C replacements

| Humanoit dependency / source | Observed role | Native treatment |
|---|---|---|
| Three.js 0.181.2 | renderer, mesh containers, camera/math, materials | Do not link/port Three.js. Rebuild a narrow D3D11 draw pipeline and C array math. Upstream source is ES modules/classes, not a C runtime library. |
| fflate@0.8.4 | zipSync/unzipSync for .humanoit; package source src/index.ts | Do not port. Numanoit has no archive/compression runtime. If legacy conversion is approved, an independent offline script may call user-installed 7-Zip for standard ZIP extraction, followed by separate semantic schema conversion. |
| zlib 1.3.1 | not used by Humanoit as npm package; historically inspected as a possible replacement | **Rejected by the no-compression decision.** Do not vendor, compile, link, or expose zlib in Numanoit. Its prior source/license inspection is historical evidence only. |
| yyjson | native replacement candidate for FMR/project JSON manifests | C89 parser/writer with one header and one C source. Use read-only immutable DOM or token walk; explicitly reject duplicate schema keys, unexpected fields, extreme nesting and non-finite numbers at application layer. |
| cgltf 1.15 | native replacement candidate, not a Humanoit package dependency | C99 single-header glTF 2.0/GLB parser and validator; use for import/accessor decoding only after validating extensions/buffers. It does not provide a complete exporter; writer remains a separate module. |
| three-mesh-bvh@0.9.5 | picking, nearest surface/contact/overlap consumers | Not required for the first static draw. Later implement C BVH or compare a C library; keep brute-force reference for correctness. Do not port the JS class tree. |
| meshoptimizer@0.25.0 | simplify game meshes, scan reduction, garment preview patches | Postpone with those workflows; any later native choice must have actual C API/source, license, and quality tests. |
| acorn@8.19.2 | safe parser for generated JS literal tables | Native format should be JSON/binary; do not embed a JavaScript parser/evaluator. |
| @mediapipe/tasks-vision | browser WASM face/pose inference | Not part of core geometry or renderer; omit from first milestone and retain manual edits. |
| React / scheduler / lucide | Wizard and selected UI components | Rebuild required UI controls natively; not runtime dependencies. |

### 6.1 Verified upstream source records

- [fflate package.json](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/package.json) states version 0.8.4 and MIT; [src/index.ts](https://github.com/101arrowz/fflate/blob/cdd3dcc97a2441145b8195fdf11119e9275e95c4/src/index.ts) is TypeScript. Upstream commit: cdd3dcc97a2441145b8195fdf11119e9275e95c4 (2026-12-07).
- [zlib 1.3.1 source/header/license](https://github.com/madler/zlib/tree/v1.3.1) was inspected in an earlier research round to assess a then-considered codec replacement. That proposal is withdrawn: source/license evidence is retained for history only; zlib is not an approved Numanoit dependency.
- [yyjson README](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/README.md), [yyjson.h](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.h), [yyjson.c](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/src/yyjson.c), [LICENSE](https://github.com/ibireme/yyjson/blob/40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc/LICENSE). README describes ANSI C / C89; source commit 40bb8a76e6bcd9f0635bb05b467e5eb783efc3cc (2026-12-24), MIT.
- [cgltf.h](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/cgltf.h) declares version 1.15 and C99 single-file implementation; [LICENSE](https://github.com/jkuhlmann/cgltf/blob/85cd62382dfea638278962690cf515023f33ed00/LICENSE). Commit 85cd62382dfea638278962690cf515023f33ed00 (2026-02-02), MIT.
- [miniz.h](https://github.com/richgel999/miniz/blob/347653fb1b4dec254f71cebe3b6ca40fdaeab458/miniz.h) was inspected in the earlier codec-research stage. Its ZIP/DEFLATE API details are retained only as historical source evidence; no miniz/DEFLATE implementation is permitted in Numanoit under the current no-compression decision.
- [Three.js r181 source](https://github.com/mrdoob/three.js/tree/r181), release commit f265b19cceb299184bcc26653ad53452c4349e70; Humanoit lockfile resolves Three 0.181.2.

yyjson/cgltf remain unapproved candidates pending exact consumer, license, language/API and validation review. zlib is rejected and must not be reconsidered as a Numanoit runtime dependency under the current no-compression decision. Any future external converter is a separate tool and does not alter the Numanoit runtime dependency policy.

## 7. C module breakdown for the first implementation

| Module (proposed) | Exact responsibility | Explicit non-responsibility |
|---|---|---|
| nm_diag.c/.h | NmResult, caller-owned NmError, logging, debug assertions, HRESULT/Win32 mapping | no global mutable error string |
| nm_win32_app.c/.h | HWND lifecycle, message pump, DPI, capture/focus cancellation, file dialog boundary | no solver or D3D draw logic in WndProc |
| nm_renderer_d3d11.c/.h | D3D11.1 device/context1, swap chain, RTV/DSV, resize/device-loss, clear/present | no generic scene graph or browser event system |
| nm_renderer_draw.c/.h | explicit draw packet binding, input layout, constant buffers, indexed draw | no solver ownership |
| nm_math.c/.h | vector/quaternion/matrix, finite-safe normalize, transforms | no heap object per vector |
| nm_mesh.c/.h | mesh arrays, topology, UV seam mapping, normals, bounds, validation | no D3D resource ownership |
| nm_json.c/.h | yyjson boundary and schema validation helpers | no arbitrary JS parsing/eval |
| nm_project_raw.c/.h | raw native project block validation, bounded offsets/counts, schema checks, SHA-256 identity and atomic file replacement | no archive parsing or compression/decompression |
| nm_model_profile.c/.h | validate/read Numanoit-owned versioned profile arrays; no MHR NPZ/FMR1 parsing | no project ZIP handling |
| nm_body_eval.c/.h | parameter mapping, morph, FK, generic corrective, variable-influence LBS and body finish kernels | no renderer API calls |
| Legacy converter (separate offline tool, not a Numanoit module) | external 7-Zip invocation for standard archive extraction, then semantic schema transformation and independent validation | not linked into or launched by the Numanoit editor/runtime |
| nm_project.c/.h | application project state, versioning, asset hashes, atomic save/open | no model solver implementation |
| nm_gltf_import.c/.h | cgltf wrapper + supported GLB subset | no promise of full glTF extension coverage |

Implement one module at a time; do not generate all headers/sources before each data contract has tests. Names and API are PROPOSED.

## 8. Diagnostics, error handling and debug build policy

The current core rules already require explicit status, partial-init-safe destroy, ownership and failure cleanup. They do not yet define a concrete debug macro/build mode. Add a small C macro layer without hiding validation or resource side effects:

- NmResult describes expected failures (invalid argument, bounds, unsupported format/version, I/O, out of memory, Win32, HRESULT, corrupt data, cancellation, internal invariant).
- NmError is caller-owned and stores result, operation id, native code, and bounded message. Do not return pointers to stack messages or share a mutable global error buffer.
- Use a single cleanup path for multi-step resource initialization: initialize handles/pointers to null/zero, acquire sequentially, on failure goto cleanup; each destroy function tolerates zero/partial initialization.
- Every serialized/user-controlled bounds/schema/finite/hash check runs in Debug **and Release**. Assertions are only for programmer invariants after validation, never substitutes for input validation.
- Proposed build modes: build.sh debug defines NM_DEBUG=1, enables symbols and runtime invariant diagnostics; build.sh release defines NM_DEBUG=0, enables optimized build. The script does not exist yet; this is a contract, not an existing command.
- Proposed header:
  
      #ifndef NM_DEBUG
      #define NM_DEBUG 0
      #endif
      #if NM_DEBUG
      #define NM_ASSERT(expr) assert(expr)
      #define NM_DEBUG_LOG(...) nm_log_debug(__FILE__, __LINE__, __VA_ARGS__)
      #else
      #define NM_ASSERT(expr) ((void)0)
      #define NM_DEBUG_LOG(...) ((void)0)
      #endif

  Debug macro arguments must have no side effects. Do not wrap initialization, release, validation, file I/O or GPU API calls in compile-time debug macros.
- A release failure must still produce a structured error and unwind correctly. Debug may add assertions, object labels, shader names, D3D debug layer (only if installed) and allocation counters; the debug layer is optional diagnostics, not a runtime dependency or reason to fall back from FL 11_1.
- MSYS2 UCRT64 standalone policy remains: use the required system APIs, link owned C libraries into the application as decided, and inspect actual PE imports. Debug builds may deliberately use extra diagnostic runtime facilities, but release packaging must independently pass import audit.

## 9. Numerical, format and integration tests

Before porting full assets, create owned deterministic fixtures:

1. Native model profile validation: valid minimal self-owned profile; unsupported version; truncated arrays; duplicate fields; invalid offsets/counts; checked multiplication overflow; span overlap; excessive dimensions; invalid parent cycles; out-of-range skin joints; non-finite values.
2. Mesh: one triangle with known RH/Y-up/+Z normal; degenerate triangle; isolated vertex; UV seam duplicates; welded/render index correspondence; bounds with negative/large coordinates.
3. Quaternion/FK: identity, 90° axis rotation, parent-child translation, non-unit quaternion rejection/normalization rule, scale composition and singular inverse bind.
4. Packed shapes: one nonzero channel/span, quantization extremes, signed values, zero scale and accumulation order.
5. Corrective network: deterministic sparse row/column fixture, ReLU negative/zero/positive cases, exact shape count.
6. Skinning: identity palette and one/two/eight nonzero influences; verify all eight are evaluated and output is finite.
7. Solver end-to-end: fixed controls/pose produce expected bounds, positions, normals and joint locations. Compare with a pinned JS-generated golden fixture only if the exact input model data is licensed and available; otherwise use independently specified synthetic data and label it as algorithm smoke coverage, not Humanoit parity.
8. Renderer: static indexed triangle; resize/recreate; shader bytecode/layout failure; resource partial-init unwind; device removed/reset; shutdown with outstanding CPU upload completion.
9. Persistence: raw native project malformed/truncated blocks, duplicate block IDs, overlapping/out-of-range offsets, alignment, count/size overflow, schema version, SHA mismatch, atomic-save interruption and project reopen. If a separate legacy converter is approved, test its 7-Zip extraction limits, traversal/duplicate paths, process failures, cleanup and semantic schema validation outside Numanoit.
10. Debug and Release: same invalid-input cases must reject the same data; only diagnostic detail may differ.

No golden output, timing or performance number is asserted until tests are created and run.

## 10. Blockers and unresolved decisions

- Humanoit public Git tree does not track its generated `momentum.fmr`; its historical packer depends on local MHR NPZ arrays. Under the current user direction this is not a Numanoit blocker: do not download those assets and do not port the FMR parser/packer. Exact MHR model output parity is outside the no-asset scope.
- Whether Option B's first Body/Face milestone uses Momentum as the only initial engine or must also load Epic-format projects remains a separate scope/compatibility decision. This audit recommends Momentum as the first algorithm source, not a claim of Epic parity.
- Numanoit does not directly import/export .humanoit. If legacy conversion is later explicitly approved, it will be a separate offline script using user-installed 7-Zip for standard ZIP extraction and a separate schema converter; no direct ZIP reader belongs in the editor.
- Legacy converter coverage (supported .humanoit schema versions, sidecars, attachments and migration) remains an optional, separate decision; it is not a Numanoit ZIP/DEFLATE implementation requirement.
- yyjson/cgltf are inspected, unapproved candidates; zlib was considered historically but is now explicitly rejected by the no-compression policy.
- Three.js GLSL pass inventory is incomplete; the composite fabric shader and feature materials require separate passes and ABI review.
- No native implementation, build script, C/HLSL source, fixture, build, unit test, Windows runtime test, PE audit or performance benchmark was executed in this task.

## 11. Source index

Humanoit 1.4.0 pinned:
- [repository tree](https://github.com/azakhary/humanoit/tree/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [src/body/index.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/index.js)
- [src/body/archive.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [src/body/rig.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/rig.js)
- [src/body/parameters.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/parameters.js)
- [src/body/shape.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/shape.js)
- [src/body/regions.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/regions.js)
- [src/body/creases.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/creases.js)
- [src/body/forefoot.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/forefoot.js)
- [scripts/body/pack.py](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/body/pack.py)
- [src/math/mesh.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/math/mesh.js)
- [src/studio/stage.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/stage.js)
- [src/studio/figure.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/figure.js)
- [src/studio/fabric.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/studio/fabric.js)
- [src/app/models.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/models.js)
- [src/platform/project-file.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [LICENSES.md](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/LICENSES.md)
- [MHR body LICENSE.txt](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/body/LICENSE.txt)
- [MHR body NOTICE.txt](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/body/NOTICE.txt)
