# Last Work Report — 2026-12-29

## 工作目標與範圍

依既定 source-first 計畫，將 Humanoit 的 motion facade 與其完整 editor/UI/project/event callers 往下拆解，繼續追查 face/depth、prompt/Companion/voice，以及 hair lock solver、contact/friction、game LOD 和 portrait player。此輪只做原始碼研究、inventory 和規劃文件更新；沒有開始 Numanoit implementation。

## 起始與固定來源

- Numanoit live main at task start：`22f5ea7644772bbec5676acbe702d37d454a9cab`。
- Humanoit source pin：1.4.0 `b802c2a8429c640fa871c23e3491e76a5778f9f4`；重新查詢 live main 後仍指向同一 commit，無 source-pin drift。
- Humanoit tree：3,097 entries = 159 directories + 2,938 blobs；tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`，non-truncated。
- 本輪所有新 promoted inventory rows 都先讀完整個 file，再比對 pinned blob SHA；search excerpt 或部分 ranges 未當成 full read。
- 最新 inventory read-back：277/2,938 blobs `CONTENT_VERIFIED`；2,661 blobs `NOT_READ_IN_CENSUS`；159/159 directories `TREE_TYPE_VERIFIED`。SD-0 仍未完成。

## 完整讀取的新增來源（67 blobs）

完整 path/SHA/role description 均記錄在 `docs/SOURCE_FILE_INVENTORY.csv`。本輪新增來源如下：

**Motion facade 與 caller closure**
- `src/app/motion.js`（860 lines）、`src/app/editor.js`（1,079 lines）、`src/app/sequence-panel.js`、`src/app/voice-panel.js`。
- `src/app/preview-toolbar.js`、`src/app/settings/session.js`、`src/app/projects.js`、`src/app/parts.js`、`src/app/foot-tests.js`、`src/automation/controls.js`、`src/app/dialogs.js`、`src/app/shell.js`.
- `src/motion/preview-cache.js`、`src/motion/routines.js`、`src/motion/sequences.js`、`src/motion/voice.js`.

**Face/depth/prompt/Companion/voice**
- `src/app/prompt-panel.js`、`src/motion/performance-take.js`、`src/motion/face-performance.js`、`src/app/face-capture.js`、`src/app/performance-detector.js`、`src/app/performance-media.js`、`src/app/depth-capture.js`.
- `src/motion/prompted.js`、`src/app/package-install.js`、`src/platform/companion.js`、`src/platform/web/companion.js`、`services/motion-prompt.mjs`、`services/speech.mjs`、`scripts/speech/metahuman.py`.
- `src/motion/depth-sequence.js`、`src/motion/depth-tracker.js`、`src/app/export.js`.

**Hair solver / live / game / portrait**
- `src/hair-studio/locks/motion.js`、`friction.js`、`motion-contact.js`、`live.js`、`frames.js`。
- `src/hair-studio/dynamics.js`、`contact.js`、`scalp-field.js`.
- `src/hair-studio/locks/game.js`、`game-clip.js`、`game-core.js`、`cards.js`、`game-rig.js`、`game-glb.js`、`package.js`、`package-worker.js`.
- `src/hair-studio/locks/portrait-strands.js`、`render-geometry.js`、`cards-atlas.js`、`portrait-pose.js`、`portrait-programs.js`、`view-bins.js`、`support.js`、`game-portrait.js`、`portrait-bake.js`、`portrait-player.js`.

**Test source only**
- `tests/motion/face-performance.test.mjs`、`depth.test.mjs`、`voice.test.mjs`、`tests/platform/motion-prompt.test.mjs`.
- `tests/hair-studio/lock-motion.test.mjs`、`lock-friction.test.mjs`、`portrait-pose.test.mjs`、`portrait-player.test.mjs`.
- These were all read in full and SHA-verified but not executed. No test pass is claimed.

Earlier full-read support files rechecked in context but not counted as new: `src/motion/clip.js`、`external.js`、`app/preview-bake.js`、`dynamics/bake.js`；Companion `native.mjs`、`server.mjs`、`main.mjs` had already been verified earlier.

## 技術結論

### Motion/application

1. `motionPlayback(ctx)` is an application facade, not a motion solver. It owns UI/playhead/RAF, selected clip, player, loading generation, capture abort, contact analysis, Assistant review token, previewBake controller and temporary still/export suspension. These have distinct owners and lifetimes.
2. Built-in Idle is an absolute-time procedural sampler (body 30 Hz, face 60 Hz). Routine composition is a second layer: 5-second stance curve, expression events, eye pre-samples and loop seam crossfade. Neither is the external animation path.
3. GLB/FBX follows a separate adapter: Three.js loaders, self-contained source URI, source skeleton aliases, bind/rest calibration, `AnimationMixer.setTime`, then retarget into fitted body joints and optional foot placement. Loader/parser internals remain untraced opaque third-party dependencies.
4. Creator body/face sequences pair by seconds without stretching one clock to the other. Face CSV validates strict increasing timestamps, channel names/range, stores Float32 samples with Float64 times, binary-searches and linearly interpolates.
5. `preview-cache.js` is a render-resource adapter maintaining Three.js geometry/BufferAttribute identities, receiving worker transferable buffers and implementing local/stream seek, prefetch, exact review frames and last-valid-frame fallback. It is not the physical solver.
6. Contact analysis (`solveContacts`) checkpoints contact/cage before native source ticks and stores load/pad/touch history. Body bake (`bakeMotion`) advances native source ticks, snapshots/restores for fractional output samples, then captures and packs frames. Their outputs and consumers differ.
7. Full editor/caller source reads show project workspace park/unpark, editor tab/engine changes, settings, Space/Escape keyboard paths, Sitting/foot-test controls and Assistant review are different command/lifecycle inputs. Project snapshot does not serialize the active player/worker runtime.

### Face/depth/prompt/voice

1. Face performance transforms MediaPipe landmarks into head-local eye-span-relative measures; named measurements bind to model raw channels; rest calibration, suppression, exponential filtering and missing-frame decay produce Float32 face controls (the current model path contains 263 channels). MediaPipe model/runtime and model channel mapping remain external/data dependencies.
2. Depth data is a little-endian Uint16 sensor raster (mm). Four-neighbor bilinear sampling rejects depth discontinuities; neutral anchors define stable/moving regions; head pose is registered via a 6-DOF transform solved by Gaussian elimination + robust IRLS; moving expression templates are fit with nonnegative coordinate descent. Sensor raster, head transform and expression score are distinct domains.
3. Prompted motion is an orchestrator/provider bridge returning GLB; it then uses the ordinary external skeleton importer. Loopback service/Companion validates origin, Host, bearer grant, allowlisted request and cancellation; POST is not automatically replayed when response status is uncertain.
4. Voice is another optional path: mono Float32 PCM at 16 kHz → loopback service → isolated Python/ONNX Runtime with private Unreal MetaHuman AudioEncoder/AnimationDecoder payloads and face.bin mapping → UHV1 packet → 50 Hz face track. The private assets are not in repository and were not downloaded; source availability does not establish redistribution rights. Treat as OPTIONAL/EXCLUDE unless an independently authorized replacement is specified.

### Hair

1. Hair has at least two non-interchangeable solver families: dense guide XPBD at 120 Hz, and reduced 24-station lock solver at 60 Hz. Lock state includes parent followers, split/merge, length constraints, contact rails/chords, friction, fan, sleep/wake and checkpoints. `live.js` converts render time to fixed 60 Hz updates; game shake uses 30 fps output with two 60 Hz substeps per frame.
2. Contact data is multi-layer: garment signed-distance field (~6 mm voxel), scalp polar field (160×96), lock-specific contact probes/friction history and separately packed portrait support samples. They have different coordinate/grid schemas.
3. Game LOD is offline geometry processing: density volume → surface nets → silhouette protection → meshoptimizer budgets → crown refit; card ribbons and view-dependent fine strands are distinct. Reduced rig is path-weighted cluster/chain construction and top-four skinning influence quantization.
4. Portrait UHP1 is specialized compact pose/packet serialization and GPU player: fixed/moving station palettes, quantized position/quaternion, fan/slip, typed-array payload, view cells/support/atlas and validated player allocation. It uses specialized size quantization/archive; these formats and codecs are excluded from Numanoit's scope. The player owns immutable shared textures separately from actor-local time/draw/light state.
5. Hair is upgraded only to PARTIAL for the audited lock/live/game/portrait subset. Guide authoring, brush/trim/import, session/cache/worker, all shader variants, complete reader/writer/migration, third-party internals, rights and independent numerical oracle remain open.

## 文件與 inventory 更新

- `BODY_RIG_POSE_DYNAMICS.md §§17.8.11–17.8.12`: motion facade/callers, face/depth/prompt/voice and service source boundaries.
- `HAIR_CLOTHING_AUDIT.md §§16.3–16.4`: two hair solver families, contact/friction/scalp, game LOD/portrait player and tests.
- `APP_WORKSPACE_PERSISTENCE.md §18.3`: full editor-owned motion lifecycle cross-reference.
- `SOURCE_LOWER_LAYER_AUDIT.md` and `DOCUMENT_MAP.md`: route updates and accurately distinguish Hair PARTIAL subset from Clothing INITIAL SAMPLE.
- `SOURCE_DECOMPOSITION_PLAN.md`: workstream coverage and 277/2,938 count update; global gate remains CLOSED.
- `WORK_STATUS.md` and `WORK_LOG.md`: refreshed status and this continuation record.
- Key commits before the last status/handoff/index updates: inventory `048340defd118830f2be62bca71c7a7d8e04fd27`; Body/Rig `626d84371ae4be14e286b5d6c47bfc438426a40e`; Hair `76b3d65682db48a3dbb44bc9be76288d7da8710c`; App/Workspace `728cb75858367a36821fec46ff1a5ede53b4ed68`; plan `b3814651e26f47107041356aada6513d51e19ab4`. Final current HEAD must be confirmed from live ref after the remaining writes.

## 驗證界線

- Inventory direct read-back confirmed 277/2,938 CONTENT_VERIFIED; 2,661 unread blobs; 159/159 tree objects verified.
- No tests were executed. No compiler, build, runtime, benchmark or executable validation was run.
- No Numanoit production C11/HLSL/Win32/D3D/runtime/build/executable-test implementation was started.
- No Humanoit private model assets, other assets or binaries were downloaded/copied.
- All workstreams remain incomplete; Hair is PARTIAL only for sampled subset; Clothing and Head/Face remain INITIAL SAMPLE outside described slices.
- Global `SOURCE_DECOMPOSITION_PLAN.md §8` remains CLOSED. The unread source census and remaining required workflows, external dependencies, format schemas, rights and independent oracles block implementation.

## 下一步

1. Continue SD-0 bounded batches. Every promotion requires complete file read and exact pinned blob SHA; keep all other rows unread.
2. Continue Hair SD-3 from `locks/session.js`, `cache.js`, `worker.js`, then trace guide/strand authoring, brush/trim/import and their UI/data producers through `hair-studio/index.js`/preview/storage. Close ownership, job cancellation, shader paths and test/oracle coverage.
3. Complete Clothing SD-4 end-to-end: pattern → panel/seam → triangulation/weld → garment build/fit → drape/contact → materials/backend → persistence/export.
4. Continue Body/Head/Face, Rig/Dynamics, Renderer and platform/schema/service/rights tasks; explicitly trace or exclude GLTF/FBX, MediaPipe, ONNX, meshoptimizer and other third-party implementation boundaries.
5. Do not implement until every global §8 requirement passes.
