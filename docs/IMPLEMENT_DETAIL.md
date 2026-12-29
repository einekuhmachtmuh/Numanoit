# Numanoit 逐模組實作契約

文件職責：定義 proposed C interfaces、resource ownership、lifetime、error handling、synchronization 與 test obligations。這些介面除非有對應 source/header，否則一律是 PROPOSED，不代表已存在。

目標：C11、Win32 API、D3D11.1 FL 11_1、SM5.0、MSYS2 UCRT64 build、standalone Windows runtime。

## 0. 共通契約

### 0.1 命名與語意

- Project-owned symbols 使用 numanoit_ prefix。
- Public module APIs 使用 module-specific prefix，例如 nm_renderer_、nm_project_、nm_mesh_。
- Type 使用 NmPascalCase；enum members/macros 使用 NM_UPPER_SNAKE_CASE；local variables/parameters 使用 lower_snake_case。
- Win32/D3D11 external API symbols 不改名。
- 文件先定義資料語意，再定義 C layout；不可從 JS object field order 反推 C ABI。

### 0.2 座標、矩陣、單位

未完成源資料核對前，不固定左／右手座標、矩陣 row/column convention、角度單位或長度單位。第一個 geometry phase 必須明確選定並記入 FORMAT_AND_COORDINATES.md 或本文件後續章節。

最低要求：
- 所有 transform 需定義 local/world space 與 multiplication order。
- Position、direction、normal、tangent 使用不同語意；direction 不應套用 translation，normal 必須正確處理 non-uniform scale。
- NaN/Inf、zero-length normalization、degenerate triangles、overflow 和 out-of-range index 有定義行為。
- C/HLSL shared structs 用 sizeof、offsetof、_Static_assert 和 shader reflection 驗證；不可假設 float3 packing。
- 所有 external inputs 必須驗證 finite/range/count/byte size before allocation or GPU upload。

### 0.3 Ownership model

| Resource | Owner | Borrowing rule | Release |
|---|---|---|---|
| HWND/HINSTANCE | NmWin32App | other modules receive HWND as borrowed | app shutdown; renderer destroyed before HWND |
| D3D11 device/context/context1 | NmRenderer | feature modules cannot release or call immediate context | renderer shutdown |
| D3D11 resource/view/state/shader | renderer resource registry or explicit owner | borrowed handles documented per draw packet | owner release before device |
| CPU mesh arrays | NmMesh / feature data object | const borrowed spans while alive | matching mesh destroy |
| Project archive bytes | NmProjectReader transaction | read-only borrowed spans | transaction end |
| Project files/temp files | NmProjectStore | file handles never escape owner | close/delete/atomic replace |
| Worker job payload | submitting module until completion or transferred ownership | callback may not outlive payload | join/cancel drain before owner destroy |
| GPU query slots | NmGpuProfiler | no reuse before query result consumed/discarded | profiler shutdown |
| COM interfaces | creator module using COM helper | AddRef only for explicit shared ownership | Release exactly once per owned ref |

### 0.4 Error contract

- Use explicit NmResult/status enums for expected failures; preserve HRESULT/GetLastError for platform diagnostics.
- No silent fallback for unsupported required FL, corrupt archives, unsupported schema or missing mandatory assets.
- Partial initialization must be unwindable. Each init routine has matching destroy and supports safe destroy after partial init.
- Error messages include API/operation, relevant path or object id where safe, error code and recoverability.
- Avoid global mutable error buffers; caller-owned error records or bounded logger.
- C has no exceptions: expected failures return status; multi-resource routines use one cleanup path and preserve the first failure while releasing everything already acquired.

### 0.5 Debug and validation macros

Proposed compile switch:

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

NM_ASSERT is for internal invariants only. Every external-input validation remains active in both build modes. Macro arguments must be side-effect-free; never place COM calls, allocation, validation, file writes, GPU calls or cleanup inside debug-only macros. build.sh debug/release modes are proposed and do not exist yet. Debug can enable symbols, allocation counters, D3D object labels and the optional D3D debug layer; missing debug-layer runtime must not alter required FL 11_1 or release behavior.

## 1. Win32 application and platform layer

### 1.1 Proposed types

- NmWin32App：HINSTANCE、HWND、window class state、DPI、input state、shutdown flag。
- NmWindowState：client pixel size、minimized/focused/captured flags、pending resize、display scale。
- NmInputState：buttons、keys, pointer positions, gesture owner, wheel delta。
- NmPlatformError：operation id, Win32 error/HRESULT, bounded UTF-8 diagnostic.

### 1.2 Proposed functions

- nm_app_init(NmWin32App *, HINSTANCE, const NmAppConfig *, NmError *)
- nm_app_run(NmWin32App *)
- nm_app_request_shutdown(NmWin32App *)
- nm_app_destroy(NmWin32App *)
- nm_win32_create_window(...)
- nm_win32_window_proc(HWND, UINT, WPARAM, LPARAM)
- nm_win32_pump_messages(NmWin32App *, BOOL wait_when_idle)
- nm_win32_update_dpi(...)
- nm_win32_show_error_dialog(...)

Window procedure scope:
- Handle WM_NCCREATE, WM_SIZE, WM_DPICHANGED, WM_MOUSE*, WM_KEY*, WM_CAPTURECHANGED, WM_KILLFOCUS, WM_SETFOCUS, WM_CLOSE, WM_DESTROY.
- Update compact app/input state; do not load models, parse projects, run solver, wait on workers or compile shaders.
- Capture/focus cancellation must release gesture owner and stop drag safely.
- WM_CLOSE requests shutdown; destruction order is coordinated outside WndProc.

### 1.3 Frame timing

- QPC provides monotonic wall-clock timing.
- Maintain separate display delta and fixed simulation accumulator.
- Clamp pathological elapsed time after debugger pause/suspend; record dropped/capped time.
- Do not advance simulation using variable render delta if solver expects fixed step.
- Idle/on-demand rendering may sleep in message wait; continuous simulation schedules frames explicitly.

## 2. Native file and project platform

**Format authority:** Humanoit legacy format evidence, Numanoit raw/uncompressed project schema, external converter boundary and Blender GLB core profile are maintained in [FILE_FORMAT_DESIGN.md](FILE_FORMAT_DESIGN.md). This section owns only proposed C APIs, ownership, error handling and raw file I/O contracts. Numanoit runtime has no compression/archive codec API. All schema choices remain proposed until F0/F1 pass.

### 2.1 Proposed functions

- nm_path_get_local_app_data(...)
- nm_dialog_pick_project_folder(...)
- nm_dialog_open_project(...)
- nm_dialog_save_project(...)
- nm_file_read_all(path, limit, allocator, out_bytes, error)
- nm_file_write_atomic(path, bytes, size, error)
- nm_file_exists / nm_file_stat / nm_file_enumerate
- nm_project_store_init / nm_project_store_destroy
- nm_project_store_list / nm_project_store_open / nm_project_store_save
- nm_asset_store_put / nm_asset_store_get / nm_asset_store_remove

Use wide Win32 APIs for filesystem paths. UTF-8 is the internal serialized text encoding; conversion to UTF-16 happens at OS boundary.

Atomic save outline:
1. Validate destination name and parent directory.
2. Create uniquely named temp in same volume with CREATE_NEW.
3. Write all bytes and verify exact count.
4. FlushFileBuffers and close; check every result.
5. Reopen/validate when required.
6. MoveFileExW with replacement policy; retain backup or rollback according to project durability requirement.
7. Clean abandoned temp files only within Numanoit-owned temp directory.

Do not use archive member paths directly as output paths. The archive reader maps accepted logical asset ids to generated safe names.

### 2.2 Raw project reader/writer API

Proposed functions:
- nm_project_reader_open(...)
- nm_project_reader_validate(...)
- nm_project_reader_find_block(...)
- nm_project_reader_read_block(...)
- nm_project_writer_begin(...)
- nm_project_writer_write_block(...)
- nm_project_writer_commit(...)
- nm_project_migrate(...)

Contract:
- These APIs operate only on the selected Numanoit native raw/uncompressed project format; no ZIP/7z/GZIP/DEFLATE parsing or decompression is permitted.
- Validate magic/version/schema, raw byte length, block count, dtype/shape/stride, 64-bit offset arithmetic, range overlap, alignment, duplicate block IDs, SHA-256 and total allocation budgets before exposing spans.
- Output paths are generated by Numanoit; no untrusted embedded path is used directly.
- A failed write leaves the last valid project intact through temp-file + flush + atomic replacement.
- Unknown required schema versions return explicit errors; unknown optional fields are preserved or explicitly rejected according to schema policy.
- Legacy .humanoit import/export functions do not belong to these C APIs. If later approved, external 7-Zip extraction and semantic conversion live in a separate offline tool, not the application/runtime.

## 3. C geometry and data core

### 3.1 Proposed modules

- nm_math：vectors, matrices, quaternions, bounds, finite checks.
- nm_mesh：vertex/index arrays, attributes, groups, morph targets, skin weights.
- nm_bvh：build/refit, ray queries, nearest triangle, bounds.
- nm_geometry：normal/tangent generation, transforms, simplification adapter, welding.
- nm_skin：skeleton, bone weights, morph and skin evaluation.
- nm_fit：surface fit, nearest-point and projection operations.

- nm_model_profile：Numanoit 自有版本化資料模型、flat-array spans、schema/range/overflow/finite checks；不讀 MHR NPZ、FBX 或 Humanoit FMR1。
- nm_parameter_map / nm_morph：dense/CSR parameter mapping 與 generic shape-basis accumulation。
- nm_rig / nm_skin：joint-local transforms、verified FK schedule、pose features、optional generic corrective network、inverse-bind palette、variable-length LBS。
- nm_body_geometry：regions、bind-space sculpt、fairing、ground/height fit、normals 和 canonical/render topology expansion。

### 3.2 Geometry contracts

- Index type, vertex count, attribute component/stride, primitive topology and ownership explicitly declared.
- A mesh with zero faces, isolated vertices, degenerate triangles or missing normals has deterministic accepted/rejected behavior.
- BVH must preserve source primitive ids and return deterministic tie results.
- BVH refit vs rebuild condition measured and validated; topology changes cannot use refit-only path.
- CPU reference functions remain available for tests even when a GPU implementation is introduced.
- All buffer sizes use checked multiplication/addition before allocation.

### 3.3 Native model-profile data contract

Humanoit 的 legacy body path 是 src/body/index.js → src/body/archive.js → src/body/rig.js → body-specific geometry helpers。它使用的 FMR1 是 Humanoit 將 MHR-derived arrays repack 後的 private/optional package format；不是 Meta MHR canonical schema，也不是 Numanoit target。MHR source algorithms 的查核見 [MHR_SOURCE_TRACE_PLAN.md](MHR_SOURCE_TRACE_PLAN.md)，完整 no-asset native extraction direction 見 [NATIVE_REIMPLEMENTATION_PLAN.md](NATIVE_REIMPLEMENTATION_PLAN.md)。

Numanoit 的資料契約應服務自有 model profile，並與模型運算分離：

- **NmBodyProfile**（proposed）：版本、units/axes、vertex/joint/shape/parameter counts、base mesh arrays、morph data、parent indices、pre-rotations、inverse bind、skin influence offsets/indices/weights、可選 corrective model 和 semantic joint map。不得假設任何固定的 MHR dimensions。
- **NmRigWorkspace**（proposed）：caller/solver-owned local/world transforms、quaternion arrays、pose features、hidden values、palette 和 temporary vertex buffers；初始化時分配、每次 evaluate 重用。
- **NmSkinBinding**（proposed）：variable-length influence offsets、joint indices、weights；不以固定 4 或 8 slots 限制通用核心。Profile adapter 如讀到 fixed-slot source data，須先將其轉成已驗證的 contiguous influence spans。
- **NmMeshView**（proposed）：canonical welded topology 與 render/UV-split topology 分開；normals 和 solver operations 以 canonical mesh 為基礎，renderer upload 前再展開 seam。
- **NmBodyResult**（proposed）：borrowed output spans、joint state、bounds 和 generation；明確規定下一次 evaluate 前的 lifetime，需長期保存則 copy/transfer。

MHR v1.2.2 曾見 127 joints、204 pose channels、45 identity shapes、750 pose features、3,000 hidden units 等數值；它們是特定 source/model dimensions，不是 Numanoit 通用 layout。MHR 的 base mesh、shape vectors、skin weights、inverse bind 和 learned corrective parameters 是模型資料，不可能只靠程式碼公式重建。

不下載 MHR 的工作原則：
- 不新增 MHR NPZ/FBX/FMR1 parser、packer、archive decoder 或 model-data build step。
- 所有 tests 使用 hand-authored toy arrays、Numanoit 自有 procedural model profile 或明確可用的 user-supplied profile。
- Synthetic tests 只證明 kernel/data contract，不可標記 MHR visual/numerical parity。
- 若未來需要某特定模型資料，必須成為獨立且經使用者決策的 data/licensing scope，不得改寫本核心移植方法。

## 4. D3D11.1 renderer

### 4.1 Proposed state

NmRenderer owns:
- ID3D11Device / ID3D11Device1;
- ID3D11DeviceContext / ID3D11DeviceContext1;
- IDXGISwapChain or selected DXGI swap-chain interface;
- back-buffer RTV, depth texture/DSV;
- viewport/scissor, current output dimensions;
- shader/resource registries and GPU query ring;
- device/driver/feature diagnostics.

Renderer init:
1. Enumerate adapter policy.
2. Request only approved feature level(s), with 11_1 required for this target.
3. Create device and obtain Device1/Context1; record actual FL and feature support.
4. Create swap chain, RTV/DSV, viewport and initial states.
5. Load validated CSO manifest; do not call D3DCompile at runtime.
6. Publish renderer-ready state only after all required resources succeed.

Shutdown:
1. Stop new render submissions.
2. Wait for CPU tasks that can reference renderer-owned CPU upload data; GPU resource teardown follows D3D lifetime rules.
3. Release profiler queries and feature resources.
4. Release RTV/DSV/swapchain/context/device in dependency-safe order.
5. Destroy HWND only after renderer is no longer using it.

### 4.2 Threading contract

Only renderer owner thread uses immediate context. CPU workers may prepare arrays, cull inputs, build BVH, skin reference data, pack upload data and run numerical solvers. They communicate immutable/completed results through job completion queues. If deferred contexts are considered later, they need a separate design and profiling gate.

### 4.3 Dynamic resource policy

- Static buffers for immutable mesh data.
- Dynamic WRITE_DISCARD for whole-buffer replacement where old bytes are no longer referenced.
- WRITE_NO_OVERWRITE only for proven non-overlapping ranges; use explicit fence/query/frame ownership, never guess.
- D3D11.1 constant-buffer range binding only when feature support has been checked; offsets/counts follow API alignment and shader constant limits.
- Readback uses staging resources and asynchronous completion; no per-frame synchronous readback for routine rendering.
- Discard/copy/update flags are API-specific; no shared generic flag abstraction that hides semantic differences.

### 4.4 Proposed functions

- nm_renderer_init / nm_renderer_destroy
- nm_renderer_resize
- nm_renderer_begin_frame / nm_renderer_end_frame
- nm_renderer_submit_draw
- nm_renderer_upload_mesh / nm_renderer_update_dynamic_mesh
- nm_renderer_create_texture / nm_renderer_release_resource
- nm_renderer_load_shader_manifest
- nm_renderer_handle_device_removed
- nm_gpu_profiler_begin_scope / nm_gpu_profiler_end_scope / nm_gpu_profiler_poll

### 4.5 First renderer slice

The first renderer owns one HWND-backed swap chain and draws one validated static indexed mesh. Use a plain NmDrawPacket plus explicit VB/IB/transform/material ids; do not mirror Three.js Scene/Group/Mesh inheritance. The renderer thread alone updates D3D immediate context. CPU solver output is a borrowed/owned span consumed through a bounded upload queue. Resize releases/recreates dependent back-buffer views before ResizeBuffers; device-removal returns a structured failure and triggers orderly recreation or shutdown.

## 5. Shader and C/HLSL ABI

- Profiles fixed to vs_5_0, ps_5_0, cs_5_0.
- Runtime loads only offline-compiled CSO with explicit version/hash/manifest.
- Constant buffers have explicit packing and 16-byte register rules; range binding has D3D11.1 offset/count alignment requirements.
- StructuredBuffer, vertex input and constant buffer layouts are distinct contracts; do not reuse C struct layout blindly.
- Every shared struct gets _Static_assert(sizeof(...)) and offsetof checks; shader reflection validates bind slots, input semantics, resource type and cbuffer size.
- HLSL changes require shader compilation, reflection test, and a rendering fixture.

## 6. CPU jobs and simulation

Proposed NmJobSystem:
- fixed worker pool, bounded queue, shutdown state, cancellation token;
- task payload has explicit ownership and lifetime;
- synchronous parallel-for API joins before returning when caller stack data is used;
- serial fallback when workers unavailable or task too small;
- exceptions do not exist in C; callbacks return status and failures propagate to join result;
- no nested deadlocks; queue saturation and shutdown semantics tested;
- no pthread or libwinpthread dependency.

Simulation contract:
- fixed-step solver with explicit units, integration scheme, state arrays and deterministic update order;
- contact/picking uses a defined geometry snapshot for each step;
- render interpolation consumes a stable snapshot and never mutates authoritative solver state;
- solver tests do not require D3D11;
- CPU solver is reference before compute-shader acceleration.

## 7. GLB, OBJ and interchange

- GLB 2.0 is the sole currently approved JSON boundary: validate magic, version, declared total length, required first JSON chunk type/length/alignment, JSON schema semantics, BIN bounds, accessor offsets/strides and every referenced buffer view; immediately map validated content into native arrays. Do not reuse GLB JSON as an internal project schema or add a general-purpose native JSON module.
- glTF extension support is an explicit allow-list; unsupported required extension is a hard error or clearly documented skip, not silent corruption.
- OBJ parser supports a defined subset (v/vt/vn/f, index forms, groups/material references as approved); negative indices and triangulation need test coverage.
- Export uses deterministic ordering where possible, stable float serialization policy, correct coordinate and winding conversion, and independent viewer validation.
- FBX import is deferred until exact required subset, source/license and parser strategy are decided.

## 8. UI and input contract

- UI model is C data/state; widgets render/control but do not own project geometry.
- Every interactive control dispatches an explicit command; undoable changes are transactions with rollback.
- Selection and drag have a press-scoped owner; moving pointer across another object does not silently change active gesture.
- Focus loss/capture change cancels or completes gesture according to documented policy.
- UI event callbacks must not retain pointers into reallocatable project arrays without stable ids/generation checks.
- Renderer viewport coordinates account for DPI and client-area size; input transforms are tested at multiple scale factors.

## 9. Profiling and logging

CPU profiler: QPC-based scopes, bounded ring, per-scope count/mean/percentiles/max. GPU profiler: timestamp and disjoint query ring, asynchronous GetData; never spin-wait for result. Dropped, not-ready, disjoint and failed samples remain separate states.

Every result includes build type, commit, adapter, driver, OS, viewport, scene fixture and scope definition. CPU scope and GPU scope cannot be added unless their intervals are known non-overlapping and the metric definition permits it.

## 10. Current implementation state

All module names and functions in this document are proposed. Option B is approved; Hair grooming and Clothing pattern/sewing are required later-phase core. There are currently no Numanoit source files, no build.sh, no D3D resources, no C/HLSL ABI and no tests. Implementation status must be updated in WORK_STATUS.md and recorded in WORK_LOG.md only after source and evidence exist.
