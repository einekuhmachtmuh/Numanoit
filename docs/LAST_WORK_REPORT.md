# Last Work Report

## 結論

本輪把 Humanoit 全 repository source decomposition 設為 Numanoit production implementation 的 global hard gate，並依使用者決定撤回 Numanoit 內部所有壓縮／解壓縮與 codec 方案。**目前仍未開始任何 Numanoit C11/HLSL/runtime/build/test implementation。**

新增 SOURCE_DECOMPOSITION_PLAN.md，將 Humanoit 全 repo 拆成 inventory、feature call graphs、底層 scalar/data operations、third-party/service boundaries、persistence/formats、tests 和 asset/license work packages。Tree census 已完整，但 source audit 仍 PARTIAL；Hair/Clothing 僅完成第一輪 representative source sample。

## 查核基準

- Numanoit repository：https://github.com/einekuhmachtmuh/Numanoit
- 本輪文件更新前 live branch：main
- 本輪文件更新前 live HEAD：712fa7859f1061d2ca5c33e14f5178b5ed878c2b
- 本輪文件更新前 tree：cf8523656048ee81e2b354200e509e7b429b5470
- Humanoit 1.4.0 source pin：azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4
- Humanoit recursive tree：3,097 entries；159 dirs；2,938 blobs；not truncated。src 1,453、tests 743、scripts 388、services 80、public 150、docs 39 files。
- Tree census 是 metadata inventory，不等於逐檔閱讀或 complete call graph。

## Source samples

- 已查看 Humanoit README、AGENTS、LICENSES、package manifest，並抽查 stage/figure renderer assembly、project storage/archive、Hair curves/locks/frames/dynamics/import/meshSolve 和 Clothing pattern/mesh/weld/contact/bending/drape/NeDO。
- Hair 的 curves/locks 有 Three.js Vector3/CatmullRomCurve3 wrappers，但 frame/dynamics 大量使用 contiguous typed arrays；Hair dynamics 已有 iterative constraint solver；meshSolve 是 AnyHair Worker/WASM adapter。
- Clothing pattern 使用 plain records/curve sampling；pattern mesh 使用 ShapeUtils triangulation 加 local half-edge edge operations；weld 是 union-find；cloth contact 是 flattened BVH；NeDO 是 backend/service adapter。
- SOURCE_LOWER_LAYER_AUDIT.md §16 記錄本輪 sample facts 與待追查範圍。它們沒有完成 Hair/Clothing feature trace，也不是實作規格。

## Planning changes

1. 新增 SOURCE_DECOMPOSITION_PLAN.md：定義全 repository workstreams、SD-0..SD-11、per-module evidence record、coverage register 和 global implementation-readiness gate。
2. IMPLEMENT_PLAN.md Phase 0 現在要求先完成 whole-repository source decomposition；在通過 gate 前不得先寫 shell、renderer、parser、solver、build 或 executable test implementation。
3. Numanoit compression policy changed to external-only:
   - native project/GLB raw and uncompressed;
   - no ZIP/GZIP/DEFLATE/zlib/fflate/pako/miniz, meshopt/Draco compression, specialized cache codec or quantization-for-size in Numanoit runtime;
   - old .humanoit conversion, if approved, is a separate offline script using a user-installed 7-Zip for standard archive extraction, followed by semantic schema conversion;
   - 7-Zip does not decode arbitrary custom cache bitstreams or grant asset rights.
4. Updated WORKING_RULES, WORK_PROMPT, DOCUMENT_MAP, FILE_FORMAT_DESIGN, TRANSLATE, IMPLEMENT_PLAN, IMPLEMENT_DETAIL and NATIVE_REIMPLEMENTATION_PLAN; added Hair/Clothing source samples to SOURCE_LOWER_LAYER_AUDIT; synchronized WORK_STATUS and WORK_LOG.

## Evidence boundary / not done

- Documentation update is distinct from runtime implementation.
- Humanoit source audit is still PARTIAL. The 3,097-entry tree is not read file-by-file. Hair and Clothing remain INITIAL SAMPLE; other feature paths retain PARTIAL/INITIAL SAMPLE states.
- Native container (directory vs single raw file) and schema are not frozen.
- External converter is only a proposed workflow; no script created, no 7-Zip process launched and no sample .humanoit imported.
- No C/HLSL/build/test source, UCRT64 build, Windows/D3D runtime, PE audit, Blender application round-trip, or performance benchmark was done.
- No MHR assets, Humanoit proprietary assets, private packages or third-party data were downloaded or modified.

## Next action

Follow SOURCE_DECOMPOSITION_PLAN.md SD-0, then continue through the feature work packages. No production implementation starts until §8 global readiness gate passes.
