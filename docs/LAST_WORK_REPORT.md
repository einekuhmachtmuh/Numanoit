# Last Work Report — 2026-12-29

## 工作目標與界線

依 `WORKING_RULES.txt` 與既有文件路由，繼續深化 Humanoit source decomposition，優先從 Hair 尚未閉合的 guide/follower authoring、brush/picking、import/local surface generation、SAFE-Hair 與 mesh-to-groom Worker 往下追。只做 source research、inventory 與規劃文件更新；沒有開始 Numanoit production implementation。

## 起始基準

- Numanoit live `main` 起始 HEAD：`46a01d540caa839dd518c964d90253a2887bb90a`；tree SHA：`a32ba74c30ab8dc094db861e1341ba410dc895a5`。
- Humanoit 1.4.0 pinned commit：`b802c2a8429c640fa871c23e3491e76a5778f9f4`，重新查詢後無 source-pin drift。
- Humanoit tree：3,097 entries（159 directories、2,938 blobs），tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`，未截斷。
- AnyHair source pin 由 Humanoit `public/hair-solver/NOTICE.txt` 固定為 `baitouwuya/any-hair@77e1a58f20c695d42f1124364e97740c1180e09f`。

## 新增完整讀取並核對 blob SHA 的 27 個 Humanoit blobs

**Runtime source（20）**
- `src/studio/figure.js`
- `src/hair-studio/panel.js`
- `src/hair-studio/author.js`
- `src/hair-studio/brush.js`
- `src/hair-studio/flow.js`
- `src/hair-studio/flow-map.js`
- `src/hair-studio/lock-picker.js`
- `src/hair-studio/create.js`
- `src/hair-studio/curves.js`
- `src/hair-studio/import.js`
- `src/hair-studio/line-field.js`
- `src/hair-studio/locks/cluster.js`
- `src/hair-studio/scissors.js`
- `src/portrait/surface.js`
- `src/portrait/scalp.js`
- `src/hair-studio/surface-flow.js`
- `src/hair-studio/mesh-solve.js`
- `src/hair-studio/safe-hair.js`
- `src/hair-studio/service.js`
- `public/hair-solver/solver-worker.js`

**Script（1）**
- `scripts/fit/author-hair.mjs`

**Test source（4；只讀未執行）**
- `tests/hair-studio/author.test.mjs`
- `tests/hair-studio/create.test.mjs`
- `tests/hair-studio/cut-brush.test.mjs`
- `tests/hair-studio/lock-picker.test.mjs`

**Legal/notice（2）**
- `public/hair-solver/LICENSE`
- `public/hair-solver/NOTICE.txt`

Exact blob SHAs for all 27 reads are recorded in `docs/SOURCE_FILE_INVENTORY.csv`. The 1,920-line `public/licenses/Native-Web.txt` response was truncated; it remains `NOT_READ_IN_CENSUS` and is not included in the 27-file count.

## 新增 source findings

1. **De-encapsulation is not just class removal.** `figure.js` is a composition root; `panel.js` uses context-keyed state, `WeakMap`, closures, AbortController and dynamic imports. UI routing, document/job state, async generation, resource ownership and numeric data need separate contracts.
2. **Guide/follower authoring is already largely flat data.** `author.js` and `curves.js` produce typed arrays; `curves.js` contains guide styling, child/follower generation and spatial linking. Treat this as array kernels and explicit index domains, not object-per-point graph.
3. **Flow/cluster are distinct numerical stages.** `line-field.js::alignFlow` forms a tangent tensor field and smooths estimated direction. `locks/cluster.js` uses descriptors, hard seams, representative refinement and motion probes; it is not plain k-means.
4. **Brush/picker/scissors mix adapters with geometry.** Pointer events, projection, depth/occlusion and undo/edit state must be separated from spatial enumeration and exact distance/intersection kernels.
5. **Three generation routes are distinct:** recipe→guide/follower arrays; local UV/scalp surface-flow strand construction; AnyHair mesh-to-groom Worker. SAFE-Hair is a separate external result parser/registration/collision-validation adapter.
6. **AnyHair is source-traceable beyond WASM.** Humanoit Notice identifies the upstream revision and states worker/32-bit loader modifications while WASM files and 64-bit loader are unmodified. Upstream provides C++20 source, C ABI header and Emscripten build script.
7. **AnyHair pipeline mapped from entry/source ranges:** mesh validation and source analysis → flow/features → geodesic → directed-flow correction → tracing → structural locks → clump synthesis → edits/rooting/refinement → bake/pack/free. This is not a complete per-function audit.
8. **Numeric ID domains must remain distinct:** vertex, face, half-edge, component, feature, curve, lock, structural lock and scalp-face IDs are 32-bit upstream, but semantically distinct.
9. **Candidate native design direction only:** pointer+count borrowed views; owner+capacity for owned buffers; explicit IDs/index ranges; worker generation/cancel state; independent renderer packing adapter. No C11 API/source implemented.

Selected AnyHair source files/ranges are documented with exact upstream blob SHAs in `HAIR_CLOTHING_AUDIT.md §16.5.3`. The large C++ translation units were not all read end-to-end; no complete AnyHair audit is claimed.

## 文件與 inventory

- `HAIR_CLOTHING_AUDIT.md §16.5`：新增 authoring/geometry/picking/import/local surface/SAFE-Hair trace 與 AnyHair native boundary。
- `SOURCE_FILE_INVENTORY.csv`：本輪新增 27 個 CONTENT_VERIFIED rows；20 個標為 RUNTIME_SOURCE，script/test/legal roles 依內容確認；public worker 從 ASSET_OR_DATA 修正為 RUNTIME_SOURCE，LICENSE 修正為 DOCUMENTATION_OR_LEGAL。
- `SOURCE_DECOMPOSITION_PLAN.md`：coverage/gate register 更新；global gate 維持 CLOSED。
- `SOURCE_LOWER_LAYER_AUDIT.md`：更新 §16 路由與 Hair status。
- `WORK_STATUS.md`：更新 live baseline、coverage、下一步。
- `WORK_LOG.md`：追加本輪紀錄。

## 數量、驗證與限制

- Inventory rows：3,097。
- Directories：159/159 `TREE_TYPE_VERIFIED`。
- Blobs：320/2,938 `CONTENT_VERIFIED`；2,618 remain `NOT_READ_IN_CENSUS`。
- All 27 newly promoted paths were checked against exact pinned Humanoit blob SHA before promotion.
- Four new Humanoit test files were read only; none executed.
- No Humanoit/Numanoit build, browser runtime, numerical benchmark, independent oracle, native compiler or parity test was run.
- AnyHair C++ review covers selected ranges/declarations, not all native units/tests. Third-party license/toolchain/dependency/rights review remains open.
- `Native-Web.txt` was not fully read; no legal inventory completion is claimed.
- No private/model assets downloaded, no upstream code copied, and no production C11/HLSL/Win32/D3D/runtime/build/test implementation started.
- Hair remains PARTIAL; global implementation-readiness gate §8 remains CLOSED.

## 下一步

1. Continue Hair consumer closure: trace exact callers/data contracts for guide/follower, surface-flow, brush/scissors/picker, each import version and SAFE-Hair service.
2. Complete AnyHair native source audit file-by-file: all geometry/BVH/topology helpers, flow/features, geodesic/clump, rooting, precision postpasses, SIMD/scalar paths, threading, memory/error semantics and independent upstream tests.
3. Continue Hair GPU/render/format reader/writer/migration paths and rights/toolchain/asset provenance.
4. Continue SD-0 bounded batches for the remaining 2,618 Humanoit blobs and all other required workstreams.
5. Do not start Numanoit production implementation until every requirement in `SOURCE_DECOMPOSITION_PLAN.md §8` passes.
