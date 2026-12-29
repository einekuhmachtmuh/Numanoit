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
