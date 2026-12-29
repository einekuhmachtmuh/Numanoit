# Last Work Report

## 本輪結論

本輪完成 Humanoit Editor / Workspace / Persistence 的第一輪跨檔案下沉，寫入 SOURCE_LOWER_LAYER_AUDIT.md §18。主要成果不是宣稱整個 app 已 audit 完，而是把目前可見的狀態與生命週期拆成可獨立核查的 transaction、workspace、history、autosave/recovery、project schema、platform backend 和 binary cursor。

另修正 MHR specialist plan 與全 repository implementation gate 的衝突：MHR weights 不需成為 source-independent 工作的前置條件，但全 Humanoit audit gate 通過前，所有 Numanoit production implementation 仍然禁止。

## Source baseline

- Numanoit main baseline before this documentation round: 0846f387dd8ed758ef46d2030ed3136b5be4d1f7
- Numanoit tree SHA: bc018491a5e84e545bf87845bfdce4467d68b308
- Humanoit pin: azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4
- Humanoit source tree: 3,097 entries / 159 directories / 2,938 blobs; recursive tree not truncated.
- Humanoit commit message: Release Humanoit 1.4.0; date 2026-12-27. GitHub release-by-tag query did not return a 1.4.0 Release object, so no Releases page is claimed.

## New source findings

- src/start.js dispatches editor/body/lab/face into separate dynamic entry routes.
- app/editor.js uses a large mutable ctx record and closure-bound factories (bindRuntime, projectWorkspace, editorSession, bindDialogs and feature workspaces), not one simple Editor class hierarchy.
- Gesture edits are transaction-like: pending checkpoint, drag preview, commit/abort; undo is capped at 90 and new commit clears redo. snapshots.js provides structural sharing and typed-array-aware equality; reset.js defines tab-specific state projections.
- projects.js parks workspace/document/history/origin/selection context. This does not prove each parked workspace owns a separate renderer.
- project-autosave.js is a ticket/deadline/cancellation state machine coupled to Assistant pairing and permissions: 3 s minimum delay, 10 s completion cooldown, 20 s maximum delay, 500 ms busy retry. This is not generic autosave semantics.
- .humanoit uses ZIP + JSON documents + SHA-256-addressed attachments + thumbnail. Creator binary body/face state, gzip preset source, skin table and HAI/FRMA/FMR formats are separate data boundaries.
- Browser File System Access, Companion and local Vite project service share an interface but have different permission, locking, revision and atomic-write semantics.
- Native de-objectification candidates now distinguish editor state, workspace sessions, engine cache/workspace, renderer resources, transaction/history, autosave tickets, file IO adapters and bounded byte cursors.

Details and pinned links: SOURCE_LOWER_LAYER_AUDIT.md §18.

## Current coverage

| Area | Status | Remaining |
|---|---|---|
| SD-0 tree census | COMPLETE | All blob contents/roles and file-to-feature mappings remain incomplete |
| Application / Editor / Workspace | PARTIAL | All event/command/MCP callers, permissions, settings, session races and worker/service closure |
| Platform / Storage / Formats | PARTIAL | Every schema, writer/reader/migration, asset producer/consumer, GLB extension and OS edge case |
| Body/MHR, Rig/Pose, Dynamics | PARTIAL | All callers, provenance and independent fixture closure |
| Hair / Clothing | INITIAL SAMPLE | Complete authoring/render/persistence/export/test paths |
| Other feature groups | INITIAL SAMPLE / PARTIAL | Full source inventory and workflow closure |

The 3,097-row SOURCE_FILE_INVENTORY.csv remains path-based; rows have not been promoted to content-verified roles. It is not a completed SD-0 audit.

## Tests and limitations

- Inspected selected app, platform, Companion, binary-state and migration test files/test names.
- No test was executed; no test pass is claimed.
- Some Humanoit tests depend on local/private Epic model assets and are not Numanoit acceptance fixtures.
- No Humanoit/MHR private model assets were downloaded.
- No Numanoit C11/HLSL/runtime/build/test implementation, 7-Zip converter, UCRT64 build, Windows/D3D runtime, Blender executable test or benchmark was performed.
- Numanoit no-compression policy remains unchanged.

## Files updated this round

- SOURCE_LOWER_LAYER_AUDIT.md — added §18.
- MHR_SOURCE_TRACE_PLAN.md — aligned N0/N1 wording with global hard gate.
- SOURCE_DECOMPOSITION_PLAN.md — registered Application/Editor/Workspace source coverage and remaining closure.
- WORK_LOG.md — appended this research entry.
- WORK_STATUS.md — updated below.
- LAST_WORK_REPORT.md — refreshed handover.

## Next work

Keep the global hard gate closed. Continue in the planned order: finish SD-0 content-verified role classification and feature mapping; then complete the full SD-1 app entry/UI/command/gesture/settings/session trace, and SD-8 schema/storage/format closure. Do not start production C11/HLSL/runtime/build/test work before SOURCE_DECOMPOSITION_PLAN.md §8 passes.
