# Humanoit 下游 source audit：Format / Storage Consumers

文件職責：集中保存 Humanoit 格式、project/model/cache writer-reader 的代表性實際 consumer evidence。Numanoit 格式決策與驗收規格的唯一權威仍是 FILE_FORMAT_DESIGN.md。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

## 15. Project / model / cache formats and their consumers (2026-12-29)

This section records the lower-level writer/reader boundary found during the format pass. It does not close the global Humanoit consumer inventory.

| Path | Writer / reader evidence | Actual consumer boundary | Numanoit consequence |
|---|---|---|---|
| Project ZIP | `src/app/storage.js::projectFiles/bundle/readProject`; `src/app/project-zip-worker.js`; `src/platform/project-file.js` | project save/export/import; hash-addressed `assets/<sha256>`, project JSON and optional sidecars | preserve archive validation/migration if compatibility is approved; do not treat ZIP as a geometry data layout |
| FRMA v1 | `services/character-body/archive.mjs::encodeBody`; `src/epic/archive.js::readArchive` | JSON descriptor + aligned typed arrays, gzip, then Epic/character body setup | the layout concept is evidence only; underlying data provenance/license and target engine are separate gates |
| FMR1 legacy body | `scripts/body/pack.py`; `src/body/archive.js::readArchive/unpack` | historical Momentum body package loading | exclude from Numanoit implementation/data acquisition under WORKING_RULES |
| Shared package IO / integrity gate | `src/platform/pack-reader.js::packFetch/attachPack`; `src/platform/web/pack.js::packResponse/checked`; `src/platform/web/page-pack.js::pagePack`; `services/package-catalog.mjs`; `services/pack-files.json` | `packFetch` selects network or mounted local reader; web pack routes admit allowlisted Runtime/Addons keys and verify expected byte length plus SHA-256 before returning bytes; worker reads use one-shot `MessageChannel` requests rather than sharing filesystem paths or credentials | platform transport/security layer only; do not port the package catalogue, page/worker bridge or legacy asset route into Numanoit unless a distinct required workflow is approved |

### 15.1 Momentum FMR1: archive reader versus package transport (2026-12-29)

The FMR1 path is two separate layers, not one archive class:

1. **Archive/format layer.** `src/body/archive.js::readArchive/unpack` fetches or accepts compressed bytes, streams them through browser GZIP decompression, reads the FMR1 prefix and JSON descriptor table, then creates typed-array views into the decompressed backing buffer. This is the legacy model-data decoder described in [BODY_RIG_POSE_DYNAMICS.md §3.1](BODY_RIG_POSE_DYNAMICS.md).
2. **Package transport layer.** `src/platform/pack-reader.js::packFetch` chooses ordinary fetch or a mounted local page reader. In local-reader mode it rejects non-same-origin URLs, URL credentials/query/fragment and non-GET methods, then delegates to the mounted reader. The same module's `attachPack(worker)` sends an initialization message and serves worker read requests over one-shot `MessageChannel` ports; the owner page retains the reader and workers receive bytes/status/headers, not filesystem paths or pairing credentials.
3. **Web package gate.** `src/platform/web/pack.js::checked` resolves a manifest record, checks expected file size, reads bytes, computes SHA-256 and checks the exact size/digest pair before returning the file. `packResponse` exposes allowlisted runtime/add-on files and a small set of API routes. `services/package-catalog.mjs` classifies the Momentum add-on as a Meta MHR v1.2.2 package; `services/pack-files.json` records `Addons/body/momentum.fmr` as 42,592,437 bytes with SHA-256 `b584baefddb3e20e293329398f0d48749d9733900e2080cacdb0b72e6a4e5336`. This is metadata verification, not a read or inspection of the 42 MB payload.
4. **Embedded-page reader.** `pagePack(present,readFile)` creates a reader that limits access to present package keys or catalogued content files, uses `packResponse` for route decoding, and invalidates the reader/revokes generated image URLs when closed. Current repository code-search surfaced `pagePack` in its definition and its platform test; this pass did not establish a production caller, so its live wiring remains unresolved rather than assumed.
5. **Package inventory/status is separate.** `src/platform/packages.js` mounts a package inventory and queries the Companion/local service for status. It does not decode FMR1 payloads. The UI/package-status route and the `packFetch` data-read path must remain distinct in the call graph.

`tests/platform/page-pack.test.mjs` asserts no network fallback for absent optional maps, fail-closed behavior for unknown/private routes, same-origin/GET restrictions, abort handling and closed-reader behavior. It was read but not run. No claim of test pass or end-to-end package load is made here.

Pinned source links:
- [pack reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/pack-reader.js)
- [package status adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/packages.js)
- [web package response](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/pack.js)
- [embedded page reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/web/page-pack.js)
- [package catalog](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/package-catalog.mjs)
- [package file manifest](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/pack-files.json)
- [page package tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/platform/page-pack.test.mjs)
| State binary | `src/state/binary.js::writeBodyState/writeFaceState` and matching readers | save/read fixed-template body and face state; little-endian typed fields and schema versions | binary serialization removes text representation overhead without requiring compression |
| HAI binary | `src/hair-studio/import.js::encodeAsset/decodeAsset` | hair studio custom source assets; multiple format revisions | preserve typed-array schema concepts, not its Three.js or project object model |
| L1 hair motion | `src/hair-studio/locks/codec.js::packLockMotion/unpackLockMotion`; callers include sitting/preview cache paths | per-key preview/display motion cache; lossy quantization and parent-row sharing | separate cache codec only; never reuse as authoritative hair/physics state |
| Dynamics bake cache | `src/dynamics/cache.js::captureFrame/packFrames/openBake` | random-access frame playback; per-frame deflate blocks and quantized positions | block compression can support random access, but requires explicit cache invalidation and error tests |
| Pose solver table | `src/posing/decode-solver.js::decodeSolver` | Base64→gzip→typed-array decoding | investigate direct binary packaging after tracing all table generators and references |
| Stocking mask | `src/clothing/stocking-pack.js` | skip/count/data sparse span decoding shared by render/placement/pose workers | writer and real data distribution remain TODO |

The archive/format investigation now has representative writer and reader evidence. The following are still open: all GLB required/used extensions, all hair/cloth/motion binary generators, complete indirect caller graph, asset version migration, and the license status of every bundled payload. No complete-repository audit is claimed.


### 15.2 JSON-bearing source formats: necessity and Numanoit decision

This is a bounded audit of the JSON-bearing paths read at Humanoit 1.4.0
`b802c2a8429c640fa871c23e3491e76a5778f9f4`; it is not a whole-tree
claim. It distinguishes persistent file schemas from transport, manifests
and external standards.

| JSON-bearing path | Verified role | Decision under the JSON policy |
|---|---|---|
| `.humanoit`: `project.json`, optional `faces.json`, `lips.json`, `wardrobe.json` | Editable project state and user-authored presets inside a ZIP container; attachment bytes are separate `assets/<sha256>` entries. | Do not implement a native JSON reader/writer or ZIP runtime. If a read-only importer is separately approved, an offline converter may read these legacy JSON documents and map only required non-derivable fields to the native binary schema. Otherwise exclude compatibility. |
| FRMA v1 | Binary header + JSON descriptor (schema/version/names/array types/offsets/counts) + aligned little-endian typed arrays; writer then gzip-compresses the whole payload. | Legacy Epic package path. No Numanoit runtime parser or gzip. Do not retain until required consumer, legal data provenance and exact necessary descriptor fields are approved; if ever required, write versioned binary descriptors. |
| FMR1 | GZIP-wrapped private MHR-derived model package with JSON array descriptors and binary arrays. | Explicitly excluded by `WORKING_RULES.txt`; do not acquire, parse, convert or redistribute. |
| Depth sequence | `depth.json` metadata + `depth.raw` U16 little-endian samples in a ZIP, or standalone JSON with frame arrays. | Video/depth face-capture workflow is outside approved scope; remove the workflow rather than port its JSON/ZIP path. |
| UHV1 speech output | Binary UHV1 header + JSON channel-name list + U16 scores, generated by the Python/ONNX voice pipeline. | Voice/audio-to-face is outside approved scope; remove the pipeline and packet support. |
| Eye settings file | `src/portrait/creator-eyes.js::eyePresetFile/readEyePreset` accepts custom `humanoit.eyes/1` and `ultrahuman.eyes/1` JSON documents with a name and paired left/right eye settings. | If eye-preset import/export is retained, replace it with a versioned binary record (bounded name + fixed group/field layout, enum indices and explicit scalar types); otherwise remove the JSON reader/writer and UI path. It is not an external standard. |
| Accessory collection package | `src/content/accessories.js::parseAccessories/accessoryPackage` accepts `humanoit-accessories-1` JSON; 1–32 designs can contain bands and polyline paths. `src/clothing/definitions.js` imports the bundled silver-jewelry JSON. | This is a real user package format, not an interchange standard. Retain only if accessories are approved as a core feature; if retained use a bounded/versioned binary package with string spans and count/offset checks, and binary built-in records. Otherwise remove package import/export, catalog and manifest paths.
| `services/pack-files.json` | Static service/package manifest: path, expected byte length and SHA-256, not an authoring-state format or IPC payload. | Package/Companion service is not in the native product scope; do not port. If a separately approved native package index later proves necessary, use a bounded binary manifest only for indispensable metadata. |
| Browser `localStorage` preference | JSON-encoded saved-project selection string; not a portable file and not authoritative project state. | Browser storage is removed. No corresponding native JSON file; any necessary native preference must be a versioned binary record or a deterministic default. |
| GLB 2.0 | External interchange format; its first chunk MUST contain glTF JSON, followed by optional binary buffer chunk. | Keep the approved GLB boundary only. Parse/emit JSON solely for standards compatibility, validate it, and immediately map to/from native arrays; never reuse it as native project or cache schema. |

The audited paths therefore show **seven JSON-bearing Humanoit data-format
families** (`.humanoit`, FRMA, FMR1, depth sequence, UHV1, eye settings,
accessory packages), plus service-side JSON manifests and browser-local
JSON preferences. GLB 2.0 is a separate external-standard exception. The source files explicitly
read for these paths include `src/app/storage.js`,
`src/platform/project-file.js`, `services/character-body/archive.mjs`,
`src/epic/archive.js`, `src/body/archive.js`,
`src/motion/depth-sequence.js`, `scripts/speech/metahuman.py`,
`src/portrait/creator-eyes.js` and `src/content/accessories.js`.
This count is not exhaustive for the 2,544 Humanoit blobs still
`NOT_READ_IN_CENSUS`, nor does the 29-file `.json` tree-extension
count imply 29 runtime file formats.

### 15.3 Static JSON assets imported by source modules

These are source data imports rather than independent user-file formats.
They must still be evaluated under the binary-only rule when the owning
feature is retained.

| Asset | Verified consumer / role | Decision |
|---|---|---|
| `src/head/creator-evaluation.json` | Imported by `src/app/storage.js`; full file is exactly `{}` (3 bytes). The consumer defaults HeadScale, GlobalDelta and HighFrequencyDelta to 1. | No information exists to preserve. Remove the import; use explicit default constants. |
| `src/portrait/creator-character-data.json` | Imported by `head-properties.js`, `creator-eyes.js` and `makeup.js`; full file is exactly `{}` (3 bytes). Tests confirm `namedFeatures('asian')` is absent. | Remove all three imports; retain validated editor defaults only. Do not create a binary replacement for an empty dataset. |
| `src/skin/creator-presets.json` | Imported by `src/skin/creator.js`; full file is exactly `{}` (3 bytes), so `namedSkin` always falls back to defaults. | Remove the import and dead named-preset lookup. |
| `src/state/sources.json` | Imported by `src/state/source.js`; full file is exactly `{}` (3 bytes), making the original-file hash index empty and `originalBytes` unable to locate any record. | Remove the empty index and its unusable source passthrough path; do not retain a gzip/source-record dependency on this basis. |
| `src/posing/asian.pose.json`, `kawaii.pose.json` | Imported by `src/posing/templates.js` as sparse pose/joint-angle template records. | If these templates remain in the pose feature, compile to a fixed binary table keyed by rig joint indices and typed angle triples; otherwise remove the templates. |
| `src/survey/asian.identity.json`, `src/survey/petite.raw.json` | Imported by `src/epic/design.js` and `src/content/body-presets.js` as sparse identity channels and raw body control values. | Preserve only after feature necessity, exact source provenance and asset/data rights are established. If retained, store typed values with bounded sparse indices in a native binary table; do not port the JSON assets or assume they are independent of MHR-derived data. |
| `src/motion/sitting-polish.json` | Imported by `src/motion/sitting-setup.js`; a 225-byte fixed set of cosmetic/toe settings. | If Sitting remains, fold into a versioned compiled preset record; otherwise remove this preset data and setup path. |
| `src/content/silver-jewelry.json` | Bundled accessory collection imported by `src/clothing/definitions.js`. | Same feature gate as the accessory package above; a retained built-in collection becomes binary records, not JSON. |

A pinned-commit code search for static `type:'json'` imports returned
88 matching paths: 28 under `src/`, 19 under `services/`, 13 under
`scripts/`, 25 under `tests/`, two under `companion/` and one under
`docs/`. This is a search-hit distribution, not 88 distinct data formats
or a full content audit. A separate `JSON.parse` search returned 100 results (the query limit);
its exact total is therefore unknown, and the dynamic parse-path audit
remains incomplete. The four empty source assets above and
their six direct import sites were read in full and matched against the
pinned inventory; the relevant source modules were also read in full.
Other static resources (including locale files,
package/recipe manifests and remaining JSON-using source modules) still
require per-file producer/consumer and feature-scope review.

### 15.4 Transport and control data are not automatically file formats

`src/platform/pack-reader.js` transfers fetched bytes and status through
a one-shot `MessageChannel`; this is not a JSON file format and does not
justify inventing a new binary wrapper. MCP/JSON-RPC and Companion
protocols are optional integration workflows excluded by the approved
scope, not native-core formats. If a future approved IPC path needs to
carry indispensable data, specify its fields, ownership, lifetimes and
failure semantics first, then use a versioned binary message; otherwise
remove the protocol/workflow.


Source links (Humanoit pinned commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`):
- [project storage](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/app/storage.js)
- [project file validation](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/platform/project-file.js)
- [FRMA writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/character-body/archive.mjs)
- [FRMA reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/epic/archive.js)
- [FMR1 legacy reader](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/body/archive.js)
- [state binary format](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/state/binary.js)
- [HAI formats](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [hair L1 codec](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/codec.js)
- [dynamics cache](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/dynamics/cache.js)
- [pose solver table decoder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/posing/decode-solver.js)
