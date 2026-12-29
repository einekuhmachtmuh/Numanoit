# Last Work Report — 2026-12-29

## Scope and source baselines

Continued source-only decomposition of Numanoit against the pinned Humanoit 1.4.0 source at `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`. The pinned recursive tree remains 3,097 entries: 159 directories and 2,938 blobs. No Humanoit source was modified.

## Work completed

### JSON dependency / format audit

Read and SHA/size-verified 21 previously unverified Humanoit inventory rows: six project/archive/state-format sources, ten source modules with JSON import or parser usage, and five JSON data files. The 17 fully read production modules with confirmed JSON format/data dependencies are:

- `src/app/storage.js`, `src/platform/project-file.js`, `services/character-body/archive.mjs`, `src/epic/archive.js`
- `src/body/archive.js`, `src/motion/depth-sequence.js`, `scripts/speech/metahuman.py`
- `src/portrait/creator-eyes.js`, `src/content/accessories.js`, `src/content/body-presets.js`, `src/epic/design.js`, `src/motion/sitting-setup.js`
- `src/portrait/head-properties.js`, `src/portrait/makeup.js`, `src/posing/templates.js`, `src/skin/creator.js`, `src/state/source.js`

This is a verified lower bound from fully read modules, not a complete repository-wide total. `src/state/binary.js` and `src/app/project-zip-worker.js` were also read as format/control comparisons; they do not themselves define JSON formats.

Seven JSON-bearing Humanoit data-format families were identified:

1. `.humanoit` project ZIP with `project.json` and optional face/lip/wardrobe JSON sidecars.
2. FRMA v1: JSON descriptor + aligned little-endian typed-array payload, then gzip.
3. FMR1: private MHR-derived archive with JSON descriptors; explicitly excluded.
4. Depth sequence: JSON metadata plus U16LE raw sample data; the face-capture workflow is out of scope.
5. UHV1 speech output: binary header, JSON channel-name list and U16 scores; the voice workflow is out of scope.
6. Creator eye settings: custom `humanoit.eyes/1` / `ultrahuman.eyes/1` JSON import/export.
7. Accessory package: custom `humanoit-accessories-1` JSON collection.

Package/service manifests, browser `localStorage` preferences, source-imported static JSON assets and GLB 2.0 JSON are classified separately, not counted as additional user-file format families. Four verified JSON assets contain only the empty object `{}` (3 bytes each); their six direct import sites have no records to preserve. They should be removed with the dead imports/lookups, not converted to binary. Non-empty pose/identity/body/accessory records remain gated on approved product scope, actual consumers, provenance and rights; only indispensable non-derivable data should become bounded binary records.

A pinned-commit code search for `type:'json'` returned 88 paths (28 `src/`, 19 `services/`, 13 `scripts/`, 25 `tests/`, two `companion/`, one `docs/`). These are code-search hits, not 88 formats or all production dependencies. A `JSON.parse` search reached its 100-result limit, so the exact number of parse sites is unknown and the repository-wide audit remains incomplete.

### Policy and documents

Added a concise JSON/structured-data policy to `WORKING_RULES.txt`:

- Native project/settings/index/cache/internal messages are binary-only.
- Retain only authoritative data required by an approved feature that cannot be deterministically derived; otherwise remove the data or workflow.
- Use explicitly bounded, versioned binary records/raw typed arrays; this is data-layout design, not compression.
- Do not add a general JSON parser/serializer or JSON IPC to the native runtime.
- JSON mandated by an external standard is allowed only at its interchange boundary. GLB 2.0 remains the explicit exception: its first chunk is JSON, so replacing that chunk with a private binary structure would break glTF 2.0 compatibility. Validate and translate the JSON at import/export boundaries only.
- Legacy JSON input is allowed only through a separately approved offline converter; no native legacy JSON writer/archive reader.

Updated `FILE_FORMAT_DESIGN.md`, `FORMAT_STORAGE_CONSUMERS.md`, `SOURCE_DECOMPOSITION_PLAN.md`, `WORK_STATUS.md`, `TRANSLATE.md`, `RENDERER_NATIVE_BOUNDARIES.md`, `IMPLEMENT_DETAIL.md`, `SOURCE_FILE_INVENTORY.csv` and `WORK_LOG.md`. Rejected the generic `yyjson` native dependency and removed the proposed `nm_json` module. Native compression/codec, lossy quantization and size-only bit-packing prohibitions remain unchanged.

## Coverage and gate

- Humanoit tree: 3,097 entries; 159/159 directory objects type-verified.
- Blob content reviewed: **409/2,938**.
- Blob content still unreviewed: **2,529/2,938**.
- The 21 newly verified inventory rows were promoted only after full reads and exact pinned blob SHA/size reconciliation.
- Application, Body, Platform/Storage and the overall source decomposition remain PARTIAL; `SOURCE_DECOMPOSITION_PLAN.md §8` remains CLOSED.

## Explicitly not done

The JSON import/search audit is not complete; the dynamic parser search hit its result limit and many modules/manifests/locales still need exact producer/reader/consumer review. No product code was changed. No test suite was executed, no build/runtime/benchmark/parity was run, and no MHR/FMR assets were downloaded. No Numanoit C11, HLSL, Win32, D3D, runtime, build or test implementation was started.

## Next work

Continue bounded SD-0 inventory batches (2,529 blobs remain). Prioritize the remaining `src/` JSON imports and dynamic parse/writer paths, determine actual feature scope and data provenance, then continue source-to-consumer tracing. For each retained feature, flatten object/class wrappers through the underlying scalar loops, array layouts, memory allocation/ownership, scheduling, API and error/cancellation boundaries. Do not begin production implementation until every §8 global gate condition is met.
