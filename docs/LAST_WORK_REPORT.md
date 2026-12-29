# Last Work Report — 2026-12-29

## Round objective and boundary

Continue the source-first Humanoit decomposition by reading the complete application motion facade and its immediate source branches, then separate procedural sampling, external skeleton adaptation, Creator sequence pairing, worker preview/cache rendering, contact analysis, body bake, voice/performance and their distinct cancellation/session lifetimes.

This round performed source research and documentation only. No Numanoit implementation was started.

## Verified baselines

- Numanoit `main` at task start: `22f5ea7644772bbec5676acbe702d37d454a9cab`.
- Humanoit live `main` remains pinned at 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`; the pinned source did not drift.
- Humanoit recursive tree: 3,097 entries, 159 directories, 2,938 blobs; tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`; response not truncated.
- Required startup sequence was followed, beginning with `WORKING_RULES.txt`, then `docs/WORK_PROMPT.txt`, `docs/DOCUMENT_MAP.md`, `docs/WORK_STATUS.md`, live refs and the latest handoff.
- Inventory at this round's end: 217/2,938 blobs CONTENT_VERIFIED; 2,721 remain NOT_READ_IN_CENSUS; all 159 directory objects remain TREE_TYPE_VERIFIED.
- The global gate in `SOURCE_DECOMPOSITION_PLAN.md §8` remains CLOSED.

## Newly full-read source blobs: 7

All seven full reads matched the exact pinned Humanoit blob SHA and the corresponding inventory row before promotion:

| Path | Pinned blob SHA | Scope |
|---|---|---|
| `src/app/motion.js` | `c6310e1d72137597f2e4533a6b28ba8c93e75bc3` | Full 860-line motion facade, source dispatch, playback/capture/analysis/bake/export lifecycle |
| `src/app/sequence-panel.js` | `6a85b192afd3e406a159319ee93993ea0e106d54` | Creator body/face sequence controller and import UI |
| `src/app/voice-panel.js` | `2662056426cb7b737e0bd263e422ade75770ed47` | Voice/performance attachment workflow, Companion audio bake and export |
| `src/motion/preview-cache.js` | `30456b3108d80fda6e5b033985e5090ed546e9c7` | Worker sample receiver, render buffers, local/streamed playback and seek adapter |
| `src/motion/routines.js` | `61e6fb563873eb589f9c7b09b725dd974b6ff336` | Five-second procedural routine composition |
| `src/motion/sequences.js` | `38b7023324f47ed6e54f4fed409b1740307eb46a` | Body/face sequence pairing and CSV parser/interpolator |
| `src/motion/voice.js` | `a39e68b2f959e6cea27e94b8d58b62e9d7476782` | UHV1 packet validation, audio metadata and face-channel decoding |

Supporting files re-read or cross-checked but not counted as new promotions because they were already CONTENT_VERIFIED: `src/motion/clip.js`, `src/motion/external.js`, `src/app/preview-bake.js`, and `src/dynamics/bake.js`.

## Source findings

### 1. Motion facade and explicit state ownership

`motionPlayback(ctx)` is an application coordinator, not the motion algorithm. It aggregates clip selection/loading, playback controls, playhead/RAF, player ownership, capture, contact analysis, assistant review, dynamic preview jobs, baking, project snapshot/export and UI synchronization.

Its closure combines state with different lifetimes: selected clip and track mode; player/ready/loading/enabled; time/rendered/direction/speed; task generation and RAF/waiting handles; capture AbortController; contact-analysis identity; review token; still/export suspension count; and a separate previewBake controller. A native design should not reproduce these as one generic per-character object. State records and owners must be separated by playback session, source clip, capture session, analysis history, preview job, decoded frame and export transaction.

### 2. Distinct source branches

- **Built-in procedural motion:** `motion/clip.js` samples an absolute time into raw face channels and joint rotation/translation/scale arrays. Body and face clocks differ (30 Hz and 60 Hz). `motion/routines.js` layers a five-second stance curve, expression cues, pre-sampled eye track and loop crossfade over Idle. These are deterministic procedural samplers, not a common keyframe decoder.
- **External GLB/FBX:** `motion/external.js::readMotion` dynamically loads GLTFLoader or FBXLoader, restricts external URIs to self-contained blob/data resources, maps source skeleton names through aliases, obtains available bind/rest data, evaluates absolute time through AnimationMixer and converts source skeleton transforms to fitted body joint frames. Optional foot placement is an additional branch. Loader/parser/AnimationMixer internals remain an external opaque boundary; the external animation route is not the built-in procedural sampler.
- **Creator sequence:** `app/sequence-panel.js` owns temporary body/face selection and custom imports. `motion/sequences.js::sequencePair` pairs body and face by seconds without stretching one to the other's clock. Body supplies skeletal channels; face supplies raw channels. Face CSV validates row count, time monotonicity, unique/known channels and [0,1] range; stores Float32 values and Float64 times; then binary-searches and linearly interpolates. The UI's Live Link option is disabled and is not an implemented integration.
- **Worker preview/take:** `app/preview-bake.js` owns worker/cache job requests. Preview workers produce body/face/garment samples; `motion/preview-cache.js::openPreview` is the main/render-side adapter that maintains Three.js geometry and BufferAttribute identity, receives transferable buffers, buffers local/streamed frames, schedules prefetch, handles seeks and exact review frames. Its `dynamicPose` is a display fallback to the last decoded model during playback, not a physical solver.
- **Contact analysis:** UI contact solve gets committed tool descriptors and calls `dynamics/bake.js::solveContacts`. It saves a dynamics/cage checkpoint before each native source tick, steps the solver and records loads, pad loads and touch counts for deterministic history restore.
- **Body bake:** `bakeMotion` samples original source ticks even when output FPS differs. Fractional output samples temporarily evaluate and restore dynamics/physics state before frame capture and packing. This is a baked body surface track, not the same artifact as contact-analysis history.
- **Voice/performance:** Optional Companion audio processing downsamples/downmixes to mono Float32 16 kHz, submits a local service request, validates UHV1 output and stores it with source audio as a project attachment. `motion/voice.js` reads 50 Hz face channels. Video/performance capture is a separate path through faceCapture/performance-take. Service and decoder closure remain open. Voice export imports fflate for ZIP; this must remain outside Numanoit's explicitly excluded compression/archive scope.
- **Prompted motion:** `promptPanel` inserts generated clips into the facade's local clip registry. Provider/service path and `motion/prompted.js` were not fully traced this round; classify it as an external optional integration until its dependencies and rights are verified.

### 3. Cancellation and lifetime boundaries

- Playback clip loads use a task generation; stale async loads cannot replace a later selection. Audio callbacks compare the active audio identity. Stop aborts capture, advances the task generation, clears audio handlers/blob URL, stops preview and disposes player. A late take delivered after playback is disabled is disposed.
- PreviewBake/previewJobs have a separate worker/client lifecycle. Previously verified behavior: unready cancel aborts and terminates the worker; a ready job may be retained in a bounded idle pool; generation invalidation prevents stale results from being accepted. This is not the same token as the UI clip-load generation.
- Contact analysis validity depends on clip selection, planted state, settings/tools and model identity. It is not automatically equivalent to the current visible playhead.
- Assistant garment review borrows the standing decoder only while idle, uses an independent token and 10-minute deadline, requests exact review frames and tears down in finally.
- Live capture has its own AbortController and is stopped when the page becomes hidden. It is not governed by the ordinary clip task generation.
- `still(fn)` is a temporary publication/export boundary: it suspends motion, can hide dynamics, delegates to `clothing.committed` and restores in finally. It is not an ordinary pause and does not make runtime objects part of the project snapshot.

### 4. Caller evidence and remaining uncertainty

Indexed callers include editor initialization/project replacement/tab and URL startup; preview toolbar and Space key; sequence, pose and foot-test panels; playback settings; project save/session restore; clothing garment-test control; automation outfit review; export/dialog still snapshots; and hair package consumption of gameHairClip. Dynamics, foot-lift, rigging, hair grooming, lips, gaze, clothing and fitting modules also use motion state as interlock/refresh predicates.

This is not a complete call graph. `src/app/editor.js` was fetched but only selected ranges were read: controller construction, project stop/resume/reset, projectClip dispatch, tab switching, draw/refresh and URL startup. The full 1,079-line file remains unread and NOT_READ_IN_CENSUS. `projects.js`, `preview-toolbar.js`, `settings/session.js`, `parts.js`, `foot-tests.js`, `automation/controls.js` and other caller files were read only in selected excerpts or code search and were not promoted. Dynamic imports, event delegation, all late-result/error paths, full export readers/writers and all project races remain open.

## Documentation and inventory updates

- Promoted seven inventory rows after full reads and exact SHA checks; inventory now 217/2,938 CONTENT_VERIFIED, with 2,721 unread blobs and 159/159 directories TREE_TYPE_VERIFIED.
- Added `BODY_RIG_POSE_DYNAMICS.md §17.8.11`: facade decomposition, distinct source branches, caller evidence, job/session lifetime separation and native de-objectification implications.
- Added an editor-owned motion lifecycle cross-reference in `APP_WORKSPACE_PERSISTENCE.md §18.3`.
- Updated `SOURCE_DECOMPOSITION_PLAN.md` coverage language/counts and `WORK_STATUS.md` next steps. Rig/Pose/Motion, Application/Editor/Workspace and Body/Dynamics remain PARTIAL. No workstream was marked SOURCE-TRACED or ACCEPTED.
- Relevant commits in this round: inventory `adc83954faf6420df12c2962b40af901c88e884b`; Body/Rig specialist `82317d310648cde7ae2e6aa7122e1e42f5388490`; App/Workspace cross-reference `1650b395b1f7a27bfd87085fbfdeeb7724838fcb`; plan `ad92f1a7df8828c0ced535f79350fe589cd7fad3`; work log `18f33a12cf62eb0c0717b127e8141be391ee24ef`; status `2140aa1ba3ef4de505d2143cb2051943ee4ca52f`.

## Validation and limits

- No Humanoit tests were executed; reading tests from earlier rounds remains source inspection only.
- No Numanoit compiler/build/runtime/benchmark or executable test was run; no implementation was created.
- No Humanoit model assets, assets or binaries were downloaded or copied.
- 2,721 blobs remain uninspected. The global §8 gate cannot pass until all files have evidence-backed roles, all required workflows and call graphs are mapped, all computational stages/data contracts and dependencies/rights are accounted for, schemas/tests/oracles are closed and each native feature has a decision contract.

## Required next step

1. Fully read `src/app/editor.js` (1,079 lines) and trace all project replacement, tab/subtab, URL dispatch, draw/refresh, startup and event paths that call or inspect ctx.motion.
2. Fully read caller modules already identified: `preview-toolbar.js`, `settings/session.js`, `projects.js`, `parts.js`, `foot-tests.js`, `automation/controls.js`, and export/hair package paths; follow all indirect callback and async lifecycle edges.
3. Continue into `prompted.js`, `performance-take.js`, `face-capture.js`, Companion voice service, Three.js loader semantics and preview error/cancel/late-result branches.
4. Continue bounded SD-0 batches: 2,721 blobs remain NOT_READ_IN_CENSUS. Only promote fully read, exact-SHA-matched content.
5. Keep the §8 implementation gate CLOSED. Do not start Numanoit production C11, HLSL, Win32, D3D, runtime, build or executable-test implementation before every gate requirement passes.
