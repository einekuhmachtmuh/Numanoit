# Humanoit 下游 source audit：Format / Storage Consumers

文件職責：集中保存 Humanoit 格式、project/model/cache writer-reader 的代表性實際 consumer evidence。Numanoit 格式決策與驗收規格的唯一權威仍是 FILE_FORMAT_DESIGN.md。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

### 15. Project / model / cache formats and their consumers (2026-12-29)

This section records the lower-level writer/reader boundary found during the format pass. It does not close the global Humanoit consumer inventory.

| Path | Writer / reader evidence | Actual consumer boundary | Numanoit consequence |
|---|---|---|---|
| Project ZIP | `src/app/storage.js::projectFiles/bundle/readProject`; `src/app/project-zip-worker.js`; `src/platform/project-file.js` | project save/export/import; hash-addressed `assets/<sha256>`, project JSON and optional sidecars | preserve archive validation/migration if compatibility is approved; do not treat ZIP as a geometry data layout |
| FRMA v1 | `services/character-body/archive.mjs::encodeBody`; `src/epic/archive.js::readArchive` | JSON descriptor + aligned typed arrays, gzip, then Epic/character body setup | the layout concept is evidence only; underlying data provenance/license and target engine are separate gates |
| FMR1 legacy body | `scripts/body/pack.py`; `src/body/archive.js::readArchive/unpack` | historical Momentum body package loading | exclude from Numanoit implementation/data acquisition under WORKING_RULES |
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
