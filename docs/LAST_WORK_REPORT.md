# Last Work Report

## 結論

本輪完成 Humanoit archive/binary/compression 的一組 lower-layer source trace，並新增 Numanoit native project + Blender GLB interchange 的專用格式規劃。**Humanoit 全 repo audit 仍 PARTIAL；Numanoit implementation 尚未開始。**

最重要的結論：

1. ZIP、gzip、DEFLATE、binary serialization、quantization 和專用 codec 是不同層次。Humanoit project ZIP 的主要作用是 project/sidecar/assets 封裝與 portability；它不證明數值資料本身的格式設計已最佳化。
2. 已追到 FRMA、FMR1、state binary、HAI、hair L1、dynamics frame cache、pose solver payload 等代表性 reader/writer。當中只有部分使用真正 compression；其餘是 typed-array serialization 或 cache-specific lossy encoding。
3. Blender-facing interchange 應採 glTF 2.0 GLB；Numanoit 原生 `.numanoit` project 另保存完整 authoring state。GLB 不能取代原生 project，也不應將 Numanoit 的必要編輯語意只藏在 extras。
4. Blender 5.3 官方 importer 明列 `KHR_mesh_quantization`、`EXT_meshopt_compression`、`KHR_meshopt_compression`。但 meshopt 的 Numanoit implementation 必須符合 pure C11 runtime 限制；沒有合規 encoder/decoder 時，先輸出 core GLB，不引入 C++/WASM runtime。
5. 格式優化先處理 schema redundancy（JSON numeric arrays、Base64 payload、重複 assets、可重建 derived data），再評估 typed-array blocks、SoA/CSR、index width、quantization 和 per-block compression。solver authoritative state 不應為檔案縮小而量化。

本輪沒有任何壓縮率、速度、記憶體或 Blender round-trip 的實測結果。

## 查核基準

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- Branch: `main`
- 本輪開始 live HEAD: `b662644830900a8b16d6e6e1c20a4884e3a81fe5`
- 本輪開始 tree SHA: `6354e006a17d0d2c3b5f5a14c545afcf911b93b8`
- Humanoit 1.4.0: `azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4`
- Humanoit recursive tree: 3,097 entries, API not truncated; only relevant representative files were read, not all entries.
- Blender official reference checked 2026-12-29: Blender 5.3.0 (released 2026-11-10); Blender 5.2 LTS remains available.
- No MHR model assets, FMR1 data, private model package or new runtime dependency was downloaded or added.

## Humanoit source findings

### Project archive

- `src/app/storage.js::projectFiles` generates `project.json` and optional sidecar JSON; immutable attachments use `assets/<sha256>`.
- `bundle` uses `zipSync(files,{level:1})`; when Worker is available, `src/app/project-zip-worker.js` moves synchronous archive work off the UI thread.
- `src/platform/project-file.js` validates allowed project/asset names, entry count, expanded-size limits, JSON/sidecar hashes and attachment digests. Source limits include 256 MB input, 350 MB aggregate expanded payload and 256 entries.
- Meaning: ZIP is valuable as a portable multi-file project container. It is not itself a poor numeric representation and should not be removed just because a compression utility exists.

### Binary data and actual compression

- FRMA v1: `services/character-body/archive.mjs::encodeBody` writes an 8-byte header, JSON descriptor and aligned little-endian typed-array slices, then gzip level 5; `src/epic/archive.js` reads it. This is a meaningful typed-array data layout wrapped in gzip, but the payload is not a Numanoit target asset.
- FMR1: `scripts/body/pack.py` and `src/body/archive.js` represent the historical private Momentum model package. It remains excluded by project rules.
- `src/state/binary.js`: magic/version + little-endian numeric fields, no generic compression.
- `src/hair-studio/import.js`: HAI1–HAI5 typed-array binary layout, no generic compression.
- `src/hair-studio/locks/codec.js`: L1 random-access hair motion cache; sparse active mask, parent-row reuse, Int16 quantization and Float32 escape. Its source says not to feed quantized cache state back into physics and documents positional error below 0.015 mm.
- `src/dynamics/cache.js`: root-relative Int16 position quantization + Float32 joints/rotations + optional mask, with each frame independently DEFLATE-compressed for playback.
- `src/posing/decode-solver.js`: Base64 text to gzip to Uint16/Float32 arrays; possible improvement is direct binary resource packaging, but generator/callgraph remains open.
- `src/clothing/stocking-pack.js`: skip/count/data sparse spans; writer and distribution remain to be traced.

## Format recommendation

### Native editable project

Provisional `.numanoit` project:
- structured manifest for IDs, schema/version, asset references, units, coordinates, migrations and block directory;
- bulk numeric data in explicit typed blocks, not JSON number arrays/Base64;
- SoA/CSR for kernel-facing geometry, skin influence, morph and hair/cloth data;
- deduplicate immutable blocks by content hash and do not store cheap derived data without a reason;
- per-entry STORE/DEFLATE policy; store already compressed assets without a second compression pass;
- separate authoritative state from preview/bake caches; lossy cache codecs never feed back into solver;
- keep a bounded archive reader and atomic write contract. Replace ZIP with a custom 64-bit chunk container only if profiling demonstrates a real random-access/size/latency reason.

### Blender interchange

- Export standard glTF 2.0 GLB core as the compatibility baseline: scene/node/mesh/material/texture/skin/morph/animation in standard accessors/bufferViews.
- Keep custom Numanoit annotations optional in `extras`; required scene semantics remain in standard glTF fields.
- Blender 5.3 supports mesh quantization and meshopt extensions according to its importer documentation. Quantization needs per-attribute error budgets and visual/numeric fixtures.
- Do not require Draco for Blender-first export until importer support is proven; it is not listed in the Blender 5.3 importer extension list.
- Meshopt codec integration has an additional pure-C11 gate. The Blender importer supporting a codec does not permit Numanoit to add a C++ or WebAssembly runtime dependency.
- Initial exporter may safely produce uncompressed core GLB if no compliant C11 meshopt encoder is ready.

## Documentation commits

- `docs/FILE_FORMAT_DESIGN.md` — `a021fabaf1fc9107cd5c7599be726e5e9d47f658`
- `docs/DOCUMENT_MAP.md` — `8e2774126b4648d24b1f17e7168c65d37ac868ba`, with authority-row correction `2098a284152dc9fa2db0225929ff309fdcf50d2a`
- `docs/IMPLEMENT_DETAIL.md` — `4e250ac882da7cfe8f5a605696fc71b369f3f1e9`
- `docs/TRANSLATE.md` — `e054d36b39c0f03e705af5d8d220299d1e6fad91`
- `docs/SOURCE_LOWER_LAYER_AUDIT.md` — `45b4d6f7303292fbf0eacec61b07c514a23165fd`
- `docs/WORK_LOG.md` — updated this round; see its latest 2026-12-29 entry.
- `docs/WORK_STATUS.md` — synchronized after the report.

## Evidence boundary / not done

- This was documentation and source inspection only. No C11 source/header, HLSL, build script, test source, executable or native model profile was created.
- No Blender executable was run. Manual importer support is documentation evidence, not demonstrated import success for Numanoit files.
- No size/time/peak-memory benchmark, compression ratio, codec selection benchmark, or visual regression was run.
- Humanoit audit is still PARTIAL. The 3,097-entry tree was enumerated, but not every source file/caller; remaining areas include complete hair/cloth, DNA/Epic/IK/conform branches, project migration and all built-in GLB extensions/assets.
- No UCRT64 build, Windows/D3D11.1 runtime, PE import audit, unit test or MHR parity test was run.

## Next actions

1. Continue N0 downstream consumer inventory and N1 executable scalar oracle/fixtures; do not bypass existing gates.
2. Complete FILE_FORMAT_DESIGN.md F0: trace every relevant writer/reader, indirect consumer, GLB extension, migration, asset manifest and license.
3. Only after F0, freeze the F1 native project and GLB schemas.
4. Implement/test core GLB and bounded C11 reader/writer first; add quantization and meshopt only after precision and pure-C codec gates pass.
