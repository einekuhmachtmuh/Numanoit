# Numanoit Naming Conventions

本規範適用於 Numanoit C source、header、HLSL、build targets、test names 與 project-owned documentation。外部 Win32、COM、DXGI、D3D11 symbols 保留官方名稱。

## 1. C identifiers

| Identifier | Rule | Example |
|---|---|---|
| Project prefix | numanoit_ for process/global product symbols | numanoit_main |
| Module function | nm_<module>_<verb>[_<object>] | nm_mesh_build_normals |
| Type | NmPascalCase | NmMesh, NmRenderer, NmProjectStore |
| Struct tag | same as typedef type | typedef struct NmMesh NmMesh; |
| Enum type | Nm<Name> | NmResult, NmPrimitiveTopology |
| Enum member | NM_<DOMAIN>_<VALUE> | NM_RESULT_INVALID_ARGUMENT |
| Macro | NM_UPPER_SNAKE_CASE | NM_MAX_PROJECT_BYTES |
| Local variable | lower_snake_case | vertex_count |
| Parameter | lower_snake_case | out_mesh |
| Struct member | lower_snake_case | index_count |
| Static private function | nm_<module>_<verb> | nm_bvh_partition |
| File | lower_snake_case.c/.h | renderer_d3d11.c |
| Test | test_<module>_<behavior>.c | test_project_archive.c |

## 2. Public API rules

- Public declarations must be prefixed by nm_<module>_.
- Return status explicitly; use NmResult or a documented typed enum for expected errors.
- Output parameters use out_ prefix. Input immutable pointers are const.
- Count/size pairs use size_t or a documented fixed-width integer; validate conversion before passing to Win32/D3D APIs with narrower types.
- Ownership is explicit in function documentation: owned, borrowed, transferred, or output allocation.
- Functions that allocate have a matching destroy/free function, or return memory allocated by a documented allocator.
- Do not expose raw global state when a context object can own it.

## 3. Win32 and D3D naming

- Keep HWND, HANDLE, HRESULT, ID3D11DeviceContext1, DXGI_FORMAT and other platform API names unchanged.
- Project wrappers use nm_win32_*, nm_dialog_*, nm_file_*, nm_renderer_*.
- COM owner members include interface name or documented role; release all owned references.
- HLSL semantics, registers and resource slots follow the shader manifest; names are stable and validated by reflection.
- C/HLSL shared types carry explicit layout documentation and static assertions.

## 4. Files and directories

- Source names are lower_snake_case; one module per focused source/header pair where practical.
- Public headers declare interface and data ownership, not private implementation details.
- Tests name the behavior/invariant under test, not implementation line numbers.
- Build outputs belong under build/; distributable artifacts under dist/; neither directory is source.
- Generated CSO, manifests and license reports identify their source revision/tool version.

## 5. Avoid

- Hungarian notation for project-owned identifiers.
- Unprefixed global functions, macros or mutable globals.
- Ambiguous names such as data, temp, object, value where a domain-specific name is available.
- Reusing Three.js class names as if their semantics automatically apply to native structures.
- Abbreviations that hide units, coordinate spaces or ownership.
