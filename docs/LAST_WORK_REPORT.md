# Last Work Report — 2026-12-29

## 工作目標與界線

本輪先依規定讀取 WORKING_RULES.txt 及四份啟動/狀態文件，將 workflow-first、跨檔追蹤與 JS/Python language-aware 下鑽整合進 docs/WORK_PROMPT.txt。其後沿 Humanoit Hair lock preparation execution path 讀碼，穿透 session、request coordinator、worker、builder、cache、render 與 export adapter。只做 source research、inventory 和文件更新；沒有開始 Numanoit production implementation。

## 起始與固定來源

- Numanoit live main 起始 HEAD：675b51f4419ec33f8f40f50059de84e82ccfa920。
- 本輪 source audit / prompt / inventory update commit：623c0b575a8475bcc4054f254c053295085b2c10。
- Humanoit 1.4.0 pinned commit：b802c2a8429c640fa871c23e3491e76a5778f9f4；重新查詢 live main 後仍相同，無 source-pin drift。
- Humanoit recursive tree：3,097 entries（159 directories、2,938 blobs），tree SHA 9f87847df26956b0fce3f41dcf651f7eb47c0d71，未截斷。
- 本輪新增完整 reads 均先讀全檔，再以 pinned blob SHA 核對；search snippets/partial file ranges 不當成完整讀取證據。

## 新增完整讀取來源（16 blobs）

**Hair runtime / source identity**
- src/hair-studio/index.js
- src/hair-studio/trim.js
- src/hair-studio/preview.js

**Lock state / request / build / cache**
- src/hair-studio/locks/session.js
- src/hair-studio/locks/prepare.js
- src/hair-studio/locks/worker.js
- src/hair-studio/locks/cache.js
- src/hair-studio/locks/build.js
- src/hair-studio/locks/runtime.js

**Render / contact / export / version**
- src/hair-studio/locks/render.js
- src/hair-studio/locks/field.js
- src/hair-studio/locks/runtime-worker.js
- src/hair-studio/bake.js
- services/preview-version.mjs

**Test source only**
- tests/hair-studio/lock-session.test.mjs
- tests/hair-studio/lock-prepare.test.mjs

Existing verified files (including locks/live.js, locks/view-bins.js and locks/package.js) were reused for cross-checks, not counted as newly promoted. panel.js and studio/figure.js were only inspected at relevant caller excerpts; neither was promoted.

## 技術結論

1. **Entry/caller boundaries:** Epic figure creates hairStudio after portrait creation; app/parts routes Hairstyle subpanel to hairPanel. hairStudio owns fit/model/Three root closure; panel obtains the studio API. display() schedules an automatic build in visible Hybrid/Locks mode; explicit Rebuild uses ensureLocks({rebuild:true}). Motion setup, static-card/GLB export, game package, live export and QA scripts are additional ensureLocks consumers. The complete panel/editor lifecycle graph remains open.
2. **Stable source identity:** lockInput consumes fitted and trimmed fibers. trim.js::fiberKey maps current output rows back to original imported-link, preset or cascade child/guide identity. Sparse trim cuts and lock source labels are attached to that stable source mapping, not current draw order.
3. **Request coordinator:** prepare.js snapshots typed-array views before asynchronous work, hashes revision + lockVersion + cut + field names/types/lengths/exact bytes with SHA-256, coalesces same-key requests, tracks independent clients/cancellation and transfers snapshots to a module Worker. Last-client cancellation terminates the worker; consumers do not share mutable result ownership.
4. **Builder/worker/cache:** locks/worker.js loads and validates cached bake first, then falls back to pure buildLocks typed-array stages. cache.js is an isolated IndexedDB disposable geometry cache (usage + geometry), capped by 12 entries/128 MiB LRU. Cache write failure does not discard a successfully computed bake.
5. **Versioning scope:** Vite preview-version plugin derives lockVersion from the esbuild import dependency graph rooted at locks/build.js plus package-lock.json. It does not hash every Hair UI/session/cache/export/render file. The same plugin's Python cloth source hashing is a separate version path, not a Hair Python backend.
6. **Session lifecycle:** session.js is a closure-owned state machine. Rebind cancels stale work and disposes prior view; matching ensure calls join a pending job; successful worker + render + ready callback replace the previous bake/view. Errors or stale replies preserve/ignore state appropriately; disposal detaches listeners and ignores late replies.
7. **Downstream boundaries:** render.js converts bake arrays to Three.js geometry/textures/shaders/resources. preview.js selects reduced 60 Hz lock solver vs dense 120 Hz strand solver. Game package uses package.js/package-worker.js; live export uses runtime.js/runtime-worker.js and a distinct manifest/ZIP serializer. These are not the lock generation worker.
8. **Test evidence:** lock-session tests use controlled prepare/render doubles; lock-prepare tests use mocked Worker/IndexedDB. Both test files were read fully but not executed. They are source evidence, not test passes.

Detailed evidence and pinned source links are in HAIR_CLOTHING_AUDIT.md §16.4.7. The lock generation/session/cache branch has been traced at source level, but this does not close the entire Hair workflow.

## 文件與 inventory 狀態

- WORK_PROMPT.txt：納入 execution-path-first 與 JS/Python language-specific tracing principle，未另建重複規範。
- HAIR_CLOTHING_AUDIT.md §16.4.7：記錄 lock input identity、snapshot/digest、worker/cache/builder/session lifecycle、export worker separation and remaining gaps.
- SOURCE_DECOMPOSITION_PLAN.md：Hair remains PARTIAL; global gate remains CLOSED.
- SOURCE_FILE_INVENTORY.csv：新增 16 source/test rows CONTENT_VERIFIED。提交後 read-back 已確認 293/2,938 blobs CONTENT_VERIFIED、2,645 unread；159/159 directories TREE_TYPE_VERIFIED。
- WORK_STATUS.md、WORK_LOG.md：同步 coverage、next steps 與 audit history。

## 驗證與限制

- Inventory SHA checks are based on pinned Humanoit 1.4.0 blobs. Final read-back confirmed all 16 promotions and counts.
- No tests, build, browser runtime, benchmark or independent numerical oracle were executed.
- No Humanoit private/model assets were downloaded or copied.
- No Numanoit C11/HLSL/Win32/D3D/runtime/build/production-test source was implemented.
- Hair still lacks complete guide/follower authoring and brush/import producer graph, full UI/editor lifecycle, remaining workers/shaders/backends, all readers/schema migrations, third-party source/rights and independent numerical oracle coverage.
- All-source census still has 2,645 unread blobs; other workstreams and global acceptance evidence remain incomplete. SOURCE_DECOMPOSITION_PLAN.md §8 remains CLOSED.

## 下一步

1. Continue SD-0 bounded batches; only complete full-file reads with exact pinned SHA may be promoted.
2. Continue Hair SD-3 from guide/follower producers, brush/lock-picker, authoring/import and full trim caller graph; then close remaining render/shader/worker/reader/schema edges.
3. Complete Clothing SD-4 pattern → panel/seam → triangulation/weld → garment fit/drape/contact → backend/material/persistence/export.
4. Continue application, Body/Head/Face, Rig/Dynamics, renderer/platform/formats/services/rights workstreams. Trace Python sources by their own runtime/data semantics rather than treating them as JS wrappers.
5. Do not begin any production implementation until every SOURCE_DECOMPOSITION_PLAN.md §8 requirement passes.
