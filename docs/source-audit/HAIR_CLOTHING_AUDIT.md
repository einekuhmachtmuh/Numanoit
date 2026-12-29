# Humanoit 下游 source audit：Hair / Clothing

文件職責：集中保存 Hair grooming/guide/lock/dynamics 與 Clothing pattern/sewing/mesh/contact 的第一輪 source samples。此文件明確維持 INITIAL SAMPLE，不得升級成完整 workflow audit。

查核基準：Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本文件是 source-level evidence／設計拆解，不代表 Numanoit 已實作、已通過測試，或整體 Humanoit audit 已完成。

閱讀規則：下方沿用原始 `SOURCE_LOWER_LAYER_AUDIT.md` 的章節編號，以便對照既有工作紀錄；若需更新，先核對該章是否已有相同 source path、symbol、consumer 或資料格式分析，再擴充此權威章節，不另開重複段落。

---

## 16. Hair / Clothing source samples：目前只完成第一輪下沉

本節記錄本輪實際讀取的 Humanoit 1.4.0 source samples，目的在建立下一輪 trace order；這不是 Hair/Clothing 完整 call graph，也不授權開始 native implementation。

### 16.1 Hair guide、frame、lock 與 dynamics

| Source | 本輪確認的責任 | 去物件化方向 | 尚待追查 |
|---|---|---|---|
| src/hair-studio/curves.js | 884 lines；groom settings/validation、guide presets、CatmullRomCurve3 construction、typed-array guide/strand operations | 將 Vector3/CatmullRomCurve3 轉成 fixed-stride XYZ arrays、explicit curve sampling/tangent functions；保留 source sampling order | 所有 exported functions、callers、guide/lock mutation、groom state、scalp/surface dependency、preset tests |
| src/hair-studio/locks/build.js | 將 cluster、frames、optics、cards、exposure、section bindings 組成 lock build pipeline | 各 stage 接收 plain spans 和 caller-owned output/workspace；不建立隱藏 object lifecycle | 所有 stage 的 writer/reader、cluster determinism、cache invalidation、worker boundaries |
| src/hair-studio/locks/frames.js | 289 lines；centers/normals/binormals/tangents arrays、transportFrames、orientation/envelope/kind；部分 Three.js Vector3 wrappers | 把 curve frame transport、orthogonalization、orientation scoring、roll 和 envelope 轉成 scalar array kernels | 全部 degenerate tangent / zero-length / twist cases、source test fixtures、exact frame handedness |
| src/hair-studio/dynamics.js | 124 lines；dt=1/120、Float32 arrays、active points、distance spans 1/2/4、iterative constraints/collision/inertia | 現有數值 core 已接近 data-oriented；保留為逐步數學 audit 標的，不再包成 HairSystem class | 穩定性、integrator/constraint order、collider schema、fixed timestep callers、tests 和 bake workflow |
| src/hair-studio/locks/codec.js | L1 preview/display motion cache 使用 Int16 quantization、active masks 和 parent-row reuse | 不移植此 lossy codec；native authoritative state 需保存 raw values 或按需重算 | 所有 L1 consumers、cache invalidation、是否允許完全不保存該 cache |
| src/hair-studio/mesh-solve.js | 透過 Worker 呼叫 AnyHair v1.3.0 WASM solver 做 mesh-to-groom conversion | 分離 import adapter、worker protocol、solver algorithm 與 optional third-party dependency | upstream license/source、WASM/runtime dependency、inputs/outputs、workflow 是否列為必要 |
| src/hair-studio/import.js | GLB/OBJ mesh read、HAI1–HAI5 typed-array layouts、flow map、strand arrays、Three.js BufferGeometry conversion | importer outputs 先轉 plain mesh/groom views；HAI legacy format 不直接成為 native schema | 所有 HAI version writer/readers、extension use、GLB assets、flow-map source、round-trip tests |

### 16.2 Clothing pattern / mesh / contact / cloth backend

| Source | 本輪確認的責任 | 去物件化方向 | 尚待追查 |
|---|---|---|---|
| src/clothing/pattern.js | 394 lines；2D panel/seam/pin pattern records、Bezier sampling、edge length、outline、inside-panel tests、schema validation | pattern point/control records 可保持 flat arrays；seam/panel IDs 轉 integer-indexed tables；明確 curve sampling | 所有 panel/seam edit operations、serialization、undo/redo、caller graph 和 test coverage |
| src/clothing/pattern-mesh.js | 334 lines；seam boundaries、sampling、triangulation、half-edge adjacency、local edge improvement；使用 Three.js ShapeUtils/Vector2 | 把 ShapeUtils triangulation 抽離；native triangulator 需明確其演算法、tie-break、epsilon、orientation 和 degeneracy | exact triangulation source/contract、panel hole handling、boundary constraints、fixtures |
| src/clothing/pattern-weld.js | 39 lines；union-find/DSU weld map | 直接轉成 parent/rank/remap arrays，確認 path compression/union order | 所有 callers、weld seam meaning、index stability、tests |
| src/clothing/cloth-contact.js | 343 lines；完整讀取：array-backed BVH build/refit、AABB branch-and-bound、triangle closest-point、point enclosure、segment sweep；另提供 body/grip collider caches | 直接保留 order/box/centroid/left/right/bounds arrays；固定 leaf threshold、split fallback、refit invalidation、query scratch/result ownership | complete API/callback callers、degenerate/stack bounds、reentrancy、precision edge cases、independent tests |
| src/clothing/fitted-grip.js | 326 lines；pick/barycentric binding、connected stitch patch、weighted pull field、semi-implicit spring、tear shake、body sweep/closest clearance | pick/handle/workspace/state 分離；Vector3/Box3/Triangle 僅作 frame/math wrappers；pull recurrence、stitch weights、sweep constraints 以 plain arrays/scalars 表示 | complete UI pointer/worker lifecycle、test execution、dt/seek/cancel parity |
| src/clothing/fitted-patch.js | 48 lines；UV seam weld-back、WeakMap stitch graph、connected patch radius search | baseVertex weld remap → topology() adjacency arrays；queue-based distance relaxation、caller-owned scratch | graph invalidation on every geometry/topology mutation、all shell rebuild callers |
| src/clothing/knit-surface.js | 158 lines；damage test/session, preview/committed marks, projection, repair and cache disposal | separate damage state from proxy/render mesh; explicit owner lifecycle for damage chart and stitch adjacency release | all damage-test event callers, async bake/export lifecycle, history/undo ownership |
| src/clothing/fitted.js | 649 lines；fitted garment runtime owner: shell/material rebuild, pointer pull/release, pins/tears, frame deformation, grip clearance, reset/dispose | keep shell topology, interaction handles, spring state, damage session, renderer resources and collider cache as distinct records/lifetimes | complete UI event and workspace race/cancel closure, worker ownership and all indirect callers |
| src/clothing/contact.js | 218 lines；garment band descriptors, tear/grip patch extraction, contact signatures and neutral waist-contact samples | plain patch/plane/sample records; material-coordinate formulas and contact-region dispatch are independent of render objects | direct consumers mapped across live editor, preview/sitting, committed publication/review and speculative library fit; full indirect UI/worker/cancel closure remains open |
| src/clothing/cloth-bending.js | 60 lines；由 rest/source positions 建 local frames / bending data，typed arrays | 明確輸入 strides、frame coordinate basis、output ownership | 全部 call sites、frame stability、zero-area behavior、tests |
| src/clothing/drape.js | 84 lines；hash cache key、Int16 delta pack/unpack、Base64 cache representation | 不移植 compact cache encoder；追 authoritative drape state 與可重算性，再決定 raw cache 或 discard | writer/reader full chain、precision/error、cache users、invalidations |
| src/clothing/nedo.js | 將 pattern/body/frames/anchors/fabric/folds/tacks 組成 backend packet；對 service output decode | 將 packet schema 與 solver service 拆開；C-native solver 必須另行追源碼或以新演算法規格重建 | NeDO Python/CUDA/Metal implementation、license、protocol、solver semantics、完整 call graph |
| src/clothing/cloth-host.js | 選擇 Companion backend metal/cuda/cpu，保存 backend preferences | 平台 adapter，不屬 cloth physics kernel | backend capability negotiation、service error/cancel、Windows path、optional parity |

本輪已把 `src/clothing/cloth-contact.js` 全文追到幾何 primitive。其 `layout(p,t)` 以 triangle corner positions 建每面 AABB 與 centroid；資料分別存於 `order:Uint32Array`、`box`（與 positions 精度一致）、`sum:Float64Array`、`left/right:Int32Array`、`bounds:Float32Array`。BVH 以最長 bounds 軸切分、centroid pivot 分派，leaf 最多 6 面；遇到無法有效切分或深度超過 30 時退回 median split。這是自己的 binary hierarchy，不是 Three.js `MeshBVH` 的 opaque API。

`treeFor(surface)` 以 WeakMap 按 surface object identity cache tree，同時檢查 positions/indices identity 與 triangle count。一般 `refit()` 自底向上重算 leaf / parent bounds；skin mode 另保存 previous position snapshot，先找變動 vertex 的 old-position AABB，在 extent 小於 0.5 m 時只 refit 與該區域相交的 subtree。查詢 scratch 的 stack/distances 長度固定 64；這項 capacity 假設、recursive build depth 與 mutable tree result 欄位都必須在 native contract 中明確化。

- `closest(x,y,z,limit,exclude)` 是 branch-and-bound nearest-triangle query，先下探 AABB 距離較小的 child，再依 triangle Voronoi regions 算最近點與 barycentric `u/v`，回寫 `face/u/v/nx/ny/nz/dx/dy/dz` 到同一 tree object。它不是純函式：連續呼叫會覆寫結果，故共享 tree 不可被視為可 reentrant query context；native 應將 immutable BVH 與 caller-owned query scratch/result 分離。
- `encloses(x,y,z)` 對目前 AABB 內的候選 triangles 做沿 z 軸的平面投影／交點搜尋，要求 sample 前後皆有正確方向的 boundary hit，避免把開放邊界或兩肢之間的最近面誤認為封閉內部。
- `sweep(x,y,z,dx,dy,dz,margin,supportNormal)` 遍歷 segment swept AABB，做 segment/triangle plane+barycentric crossing test，回傳可行 travel fraction；若沿同一支持面滑動，另以 `slide` 記錄需補的 lift。它與 `closest` 的事後 separation 修正配合，兩者不是同一種 query。
- 公開 adapter 分成 `layerTree(cloth)`、`bodyColliders(body,frame)`、`gripCollider(body,frame,box,owner)` 與 `releaseGripCollider(owner)`。前者讓 clothing、toe contact/refinement 共用相同 tree kernel；第二者以 body 為 key cache posed/refinement surface；第三者以 owner 為 key 建帶 drift margin 的 local triangle subset，透過 six plane masks 判斷 reuse 是否仍成立。這些 cache ownership 與 invalidation 是重要的資料生命週期，不是演算法本身。

src/clothing/fitted.js::createFitted 現已全文追完，確認它是 fitted garment runtime 的 owner，而非 grip solver 本身。它保存 shell/mesh/frame/patch、handles/pins/held pointer、knit session/rupture、material/group 與 dirty/disposed flags。公開 pull/release/pin/slide/tear/repair/reset/dispose 形成 pointer/edit lifecycle；每幀 update 會依 shape/refinement signature rebuild shell、重映 handles/pins、呼叫 advance，然後逐 vertex 累積 grip/pull displacement，最後視 grip 狀態呼叫 resolveClearance 或 releaseGripCollider。stopInteraction 會 cancel held interaction、清空 handles/pins 並釋放 collider；useTest、reset、dispose 都經過這個 stop path。形狀重建時保留仍有效 handles/pins 並重新 prepareGrip，這是不可忽略的 state transition。

fitted-patch.js::stitches(shell) 以 WeakMap cache graph，先將 render-face indices 經 baseVertex weld 回物理頂點，再呼叫 math/mesh.js::topology 建 neighbor offsets/indices。connectedPatch 對 seed triangle 設定初始 Euclidean distances，再以 FIFO queue 反覆鬆弛鄰邊長度，並以 Math.fround 保持 Float32-like distance rounding；這不是 priority-queue Dijkstra。Optional eligible(i) 用來排除已破損／不可拉動的 stitches。Topology cache 的釋放由 knit-surface.js::releaseTools 呼叫 releaseStitches(shell)，同一路徑也釋放 damage chart；因此 graph lifetime 應隨 shell/damage session lifecycle 管理，而不是永久附著在 mesh。

knit-surface.js 自己管理 damage test/session、committed marks、preview marks、suspended/inactive state、tear runs 與 proxy repair mesh。它把原始 shell faces 保留給 repair picking 和其他 layers collision；project marks 時分離 visual damage 與 cut/contact support。當 shell/test/committed marks/revision 改變時執行 sync/project；乾淨 session switch、reset、dispose 會清除工具快取。這說明 fitted garment 的 damage graph、grip adjacency graph 和 rendered shell 雖共享頂點來源，卻是不同 ownership/lifetime。

fitted-grip.test.mjs 的 322 行已完整讀取，包含 14 個 source-level regression cases：UV seam barycentric pick、opening/angular falloff、timed hold/hysteresis、不同 update rate 的 hold boundary、60/120/240 Hz presentation 下的 240 Hz spring、foot gather plane、shake/release、inward-vs-lateral constraints、lifted strain shading、moving material-point follow、swept clearance、local grip-collider cache invalidation、sparse BVH refit 和 shallow-fold sliding。Fixtures 是 synthetic shell/triangle geometry；本輪未執行測試，不代表 assertions 已通過。

contact.js::prepareContacts 讀取每個 fitted layer 的 gripContacts()，把目前 pins/held grip 轉成帶 side、center、radius、vector、support region 和 attached contact callback 的 dynamic patch records。Pinned search 找到的 consumers 包括 app/committed-body.js、motion/preview-section.js、motion/sitting-section.js、clothing/library-prepare.js 和 app/dynamics.js；資料之後進入 createDynamics().garments(...)。因此 fitted grip 不止修改 garment vertices，也會成為 body/cloth contact solver 的輸入。這是與 ordinary cloth drape 不同的 cross-subsystem coupling。

Pinned code search 顯示 layerTree 還被 toe-contact.js、toe-refinement.js、cloth-sheet.js、loose-surface.js、suspended-sheet.js 使用；bodyColliders 有多個 fitted/loose garment consumers；gripCollider 主要經 fitted-grip.js，釋放由 fitted.js 管理。這些是目前索引到的 direct references，不等於所有 dynamic import、UI event、worker cancellation 和 indirect callers 已閉合。Toe paths 的專屬 caller/ownership 細節另記於 BODY_RIG_POSE_DYNAMICS.md §17.8.9。

`contact.js::garmentContacts` 將 authored wardrobe region settings 轉成 material-coordinate pressure descriptors：band/waist plane、load、limit、half-width、bulge、recovery、spread 和 sweep。`fittedBandKeys` 保留既有 serialized field order；`contactSignature` 只提取 motion cache key 所需的 fit/contact/damage subset。這幾個 functions 不持有 mesh、renderer 或 solver instance。

`prepareContacts(wardrobe,layerFor,model)` 才是 runtime bridge：對每個 visible item 建 `activeSources`，按 layer existence 選 draft tearFields/contactAtHole 或 committed `damageBake` fallback，再把 opening marks 轉成 local patches；`layer.gripContacts()` 另轉成帶 `key=id/gripId`、center/side/radius/vector/grip/attached callback 的 patch records。回傳的 `contactAt`、`elasticEdges` 是 closure functions，並非可直接 JSON serialize 的 project data。這要求 native job boundary 明確區分 persisted garment descriptors、per-frame patch records 和 process-local callbacks。

Direct consumers 已讀到／核對到：`app/committed-body.js`、`app/dynamics.js`、`motion/preview-section.js`、`motion/sitting-section.js`、`clothing/library-prepare.js`；`automation/review-outfit.js` 透過 `committedBody` 建 committed review frame；`app/motion.js` 的 contact timeline 與 motion bake 透過 `committedTools()` 取得 committed descriptors。各路徑的 `layerFor` policy 不同：live editor、preview、sitting 可使用 workspace layer；committed publication/review、library one-shot fit 和 motion bake 不讀 viewport draft，避免把 temporary pins/tears 帶進 saved/baked output。

關鍵狀態差異：live editor 的 `contactLayer(id)` 在 publication/moving preview 時回傳 undefined，否則先做 `contactCurrent` 檢查，再切換 draft session；workspace hide/clear/dispose 會停止 grip 並釋放 runtime collider。Regular preview 每個 section 建新的 dynamics/layer owners；sitting stream 則在持久 worker closure 裡跨 interval 保留它們。pressure/local spring 的實際數值 kernels 與 frame stage ordering 詳見 BODY_RIG_POSE_DYNAMICS.md §17.8.9；此處只維護 garment-side descriptor、source-of-truth 與 caller contract。

`tests/clothing/contact.test.mjs` 和 `tests/clothing/stocking-session.test.mjs` 已完整讀取：前者含 band pressure/recovery、elastic edge、opening/grip local patch、shared travel cap、side isolation、committed fallback 等 synthetic regression cases；後者含 test/draft/committed damage session、playback isolation、staged grip cancel/rupture、repair 和 invalid publish guards。兩者均未執行，不能標示 pass。

這輪 source samples 顯示：Humanoit 並非所有 subsystem 都以 class/object 封裝演算法。pattern、cloth-contact、cloth-bending、hair dynamics 已大量使用 plain records / typed arrays / scalar loops；需拆的是其上游 orchestration、Three.js math/geometry adapters、storage/cache encoding、worker/service boundary 及第三方 backend。不能以「全面重寫 class」取代逐函式 evidence。

Source links (Humanoit pin b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [curves.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/curves.js)
- [lock frame transport](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/frames.js)
- [hair dynamics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/dynamics.js)
- [Hair mesh solver adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/mesh-solve.js)
- [Clothing pattern](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern.js)
- [Pattern mesh](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern-mesh.js)
- [Cloth contact BVH](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-contact.js)
- [Fitted garment grip and swept clearance](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/fitted-grip.js)
- [Fitted garment lifecycle owner](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/fitted.js)
- [Welded stitch topology / connected patch](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/fitted-patch.js)
- [Knit damage session owner](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/knit-surface.js)
- [Garment-to-body dynamic contact adapters](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/contact.js)
- [Fitted grip regression fixtures](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/clothing/fitted-grip.test.mjs)
- [NeDO backend adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/nedo.js)

### 16.3 Lower-layer trace: frame transport, two motion solvers and contact primitives

查核 pin：Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4。本節只表示指定 source paths / symbols 已向下追查，不代表全 Hair workflow 完成。

#### 16.3.1 Lock frame data and scalar transport

curves.js exports N=24 and stride=N*3; each guide/lock centerline therefore stores 24 XYZ stations (72 scalar values). locks/frames.js performs most of its work directly on typed arrays:

- buildFrames(input, clusters) selects one representative guide per cluster and allocates centers, tangents, normals, binormals, radii, coreRadii, arcLengths, normalized u, curvature, twist, kinds and tie arrays. It validates that each representative belongs to its own group and that its hold value is finite.
- trace(frame, rest, extraTwist) searches forward for the first nonzero outgoing chord, normalizes it, and forms a tangent bisector from the previous and outgoing unit chords. If their sum has length <= 1e-5 it falls back to the outgoing chord; if neither exists it uses (0,-1,0).
- The root normal is initialized from the head-radial direction crossed with the tangent, with a fallback axis for a degenerate cross product. Subsequent stations use shortest-rotation parallel transport: d=1+dot(T_prev,T); for d>1e-6 the normal is corrected, projected onto the plane perpendicular to the new tangent, then normalized. B=T×N. Rest twist and extra motion twist rotate N/B using sin/cos. Each station checks finiteness of its position, inverse normal length and angle.
- transportFrames(rest, centers, target, extraTwist) requires exact center-array length equality and an extra-twist count equal to station count. It rejects target arrays that alias rest tangent/normal/binormal arrays, and otherwise reuses target typed arrays. The transport itself is array arithmetic; it does not require one Vector3 allocation per station.
- localOffset computes (point-center) dot (N,B,T); worldPoint computes center + N*x + B*y + T*z. Both are independently testable coordinate transforms.
- measure accumulates center-to-center chord length into arcLengths, computes curvature as 2*asin(min(1, |Delta T|/2))/distance, and creates normalized arc coordinate u. envelope sorts absolute member offsets at each station, taking maximum and approximately 95th-percentile width/depth for outer/core radii, each with 0.00005 m clearance. motionAxes applies five passes of [0.25, 0.5, 0.25] smoothing only to curl/braid axes, retaining the original microgeometry.
- orient and kind still use Three.js Vector3 scratch objects. The used primitives are array load, dot, cross, normalize, angle, length and scalar arithmetic. Three.js r181 Vector3 is a small mutable XYZ wrapper; these operations can be flattened to local scalar variables without preserving the Three.js object hierarchy. This classifies the algorithm boundary; it is not a direction to copy Three.js wholesale.

orient computes each station's member width/depth covariance (xx,xy,yy), adds a radial-facing bias to a double-angle score so the principal line is sign-insensitive, applies three-sample [1,2,1] smoothing, unwraps roll modulo PI and limits station-to-station roll change to 0.32 rad. The face sign is resolved once for the whole lock. kind first respects explicit braid/tail/short/curl/wave choices; automatic classification uses smoothed tangent turn, net spin and endpoint bend. These are concrete Humanoit heuristics; replacing them with total path length or a single curvature threshold would not preserve the source behavior.

#### 16.3.2 Hybrid lock solver: a separate algorithm family

locks/motion.js::createLockSolver (310 lines) is not a wrapper around dynamics.js::simulate. It owns a separate state layout, timestep, integrator, contact pipeline and test suite:

- lockDt=1/60 s. Each lock has 24 stations. The fixed region is determined by max(2, tie+1, floor(hold*23)+1); inverse mass ramps after that region by 0.32 per station up to 1.
- parent[] groups leaf locks and selects a leader. A primary leader advances independently. A leaf normally borrows the leader's displacement/twist while retaining its own rest curve. A leaf may temporarily become independent when contact push, displacement error or grip crosses a threshold; it is not equivalent to copying a parent transform.
- Kind selects complex/softness parameters. Curl/wave/braid and short locks use every station as dynamic nodes; longer simple locks may use every second station, then reconstruct intermediate stations from retained rest/axis offsets. Ringlets constrain axis length to preserve coil phase.
- advance updates torsional spin/twist, then node positions using damped velocity, force, wind, angular acceleration, rest-position gain and parent coupling. It smooths displacement curvature in alternating directions, then runs three distance-correction passes. This is not XPBD; the dense solver's lambda formulation must not be assumed here.
- step uses the 60 Hz clock, wakes sleeping locks when drive changes or wind is present, calls lockContacts.resolve and lockFriction.correct, and updates velocity/twist/spin/separation/sleep state. A lock may sleep after 15 qualifying quiet steps.
- snapshot/restore includes positions, velocity, twist, spin, quiet, separate, drive and contact/friction state. restore checks every array length before rebuilding delta. This is a continuing-simulation checkpoint contract, not a positions-only snapshot.
- smoothLockSeam modifies motion/twist/fan over four adjacent loop samples to reduce velocity discontinuity while preserving root stations and not welding first/last poses.

The two contact modules are also explicit lower-level boundaries:

- locks/motion-contact.js::lockContacts probes the lock envelope's center, transverse rails and between-station chords. probe distributes a projected surface correction across adjacent centerline stations according to interpolation weights. resolve records scalp/ear ellipsoid/dressed-surface displacement, edge indentation, contact normals, torque and cached surface data. This is more than one collision test at the centerline.
- locks/friction.js::lockFriction decomposes relative motion into surface-normal/tangential components, allows easier longitudinal slip along the lock tangent, calculates traction using pressure, friction and kind-specific grip/spread, and smooths local impulse/fan to neighboring stations. followCurlAxes rotates curl helical chords to the moved axis using shortest rotation while preserving chord length; it does not modify the solver rest state.

The helpers inside locks/field.js and the complete provenance of moving contact surfaces, cache invalidation and every caller of the contact/friction modules remain pending. The lock solver is not yet a complete implementation specification.

#### 16.3.3 Dense strand/guide dynamics: another solver

dynamics.js::simulate is a separate 120 Hz guide/strand path:

- dt=1/120 s. rest and prev are separate Float32Array copies; delta reserves four floats per point but this solver writes xyz displacement. Do not assign the Hybrid solver's fourth-channel twist meaning to this output.
- Inverse weights are built from holds. Active points are interleaved over groups of four guides and stations j=2..N-1. Three rest-distance constraint sets use spans 1, 2 and 4.
- Each step first performs a damped-Verlet-like update with shake, gravity, wind, inertia, angular acceleration and a rest-shape penalty. It then clears constraint lambdas and performs four XPBD distance-correction passes. Span-1 compliance is 0.0002; span-2/4 compliance is (1-stiffness)*0.18+0.002. Contact projection and ellipsoid colliders are applied during the passes.
- Scalp projection runs after the constraint passes. Contact/scalp positional corrections are also applied to prev so the next step does not interpret projection as an artificial launch. delta stores xyz offset from rest.
- shakeForce produces a finite pulse only for t<1.65 s. bakeMotion runs four 1/120 s steps per output frame, hence 30 fps; the default 90 frames represent 3 seconds. hair-studio/bake.js writes the result as guides.f32 with layout frame, guide, point, xyz.

Its contact boundary is also concrete. scalp-field.js::fromScalp samples a 160x96 polar scalp map bilinearly and applies radial/neck correction. contact.js::fromContact trilinearly samples an 81x97x89 volume with 0.006 m cells, estimates a finite-difference gradient with h=0.004 m, and projects for at most four passes. earColliders contains two ellipsoid records. Dimensions, axis order, origin, units, margins and out-of-grid behavior all belong to the native data contract.

#### 16.3.4 Call graph and lifecycle boundaries

Confirmed callers and paths at the pinned revision:

- Lock bake: locks/build.js::buildLocks -> clusterLocks -> buildFrames -> bakeOptics -> buildCards -> bakeExposure -> bindSections. anime-locks.js also builds illustrated bundles; it may append accent locks and rebuild frames.
- Hybrid render: locks/render.js::framePalette.applyMotion combines xyz delta and twist into centers, calls followCurlAxes and transportFrames, then updates the frame texture. anime-motion.js::illustratedMotion samples guide motion or hybrid lock deltas, applies offset correction and body/support/scalp projection before frame transport.
- Interactive solver: hair-studio/index.js::shake selects createLockSolver for Hybrid mode and simulate otherwise. The dense worker path runs strand-worker.js; local fallback calls the same simulate function. Worker initialization sends styled.out/holds/kick/contact/scalp; later messages send until/settings/pose and transfer the pose buffer back. index.js allows one in-flight request and falls back to synchronous solving on worker errors.
- Preview: preview.js::previewHair uses createLockSolver when a rig exists; without a rig it styles the guides and uses simulate. Preview therefore has two solver paths. The rig path derives translation/angular motion from actor transforms and quaternion changes, advances at lockDt and provides snapshot/restore.
- Export: hair-studio/bake.js uses dense bakeMotion for its guide-motion export; Hybrid/game/portrait consumers include locks/game-clip.js and locks/portrait-pose.js. game-clip.js::gameShake runs the 60 Hz lock solver twice per 30 fps output frame.
- locks/live.js::createLiveLocks resamples actor transforms at 60 Hz and derives translation/angular acceleration. locks/worker.js prepares lock bakes and delegates persistence to locks/cache.js. Cache schemas, worker cancellation, generation and failure cleanup are still untraced.

#### 16.3.5 Existing tests and evidence gaps

The following tests were located and read; they were not executed in this work round:

- tests/hair-studio/lock-frames.test.mjs: orthonormal frame basis, local/world round trip, 90-degree bend, roll/twist, flat/reversed/repeated samples, ringlet phase/handedness, braid/tail ties and zero-length path.
- tests/hair-studio/lock-motion.test.mjs: parent leader, sleep/wake, moving collar, edge/chord probes, pins/tie, snapshot/restore, scalp/ear constraints, ringlet chord length and loop seam.
- tests/hair-studio/lock-friction.test.mjs: friction impulse, material motion across substeps, sleeping wake, kind-specific fan, edge-only contact, curl axis preservation and checkpoint restoration.
- tests/hair-studio/strand-only.test.mjs: strand editing/trim mapping and dense solver delta finiteness/nonzero behavior.
- tests/hair-studio/lock-shape.test.mjs: shape strokes, archive round trip, worker/local dense solver equivalence, input validation and UI transaction.
- tests/hair-studio/scalp-field.test.mjs: scalp field projection.

Remaining work includes complete exported-symbol/caller coverage for curves.js presets and groom operations; the full guide/follower/import/author/fit/brush/trim data lineage; deterministic lock-cluster contract; locks/cache.js, locks/session.js and locks/worker.js schemas and lifecycle; all material/contact input provenance, coordinate transforms, units and stale-field rules; all portrait/game/GLB/HAI readers/writers; AnyHair WASM and Companion/service backend decisions; complete Hair test/fixture coverage and independent numerical oracles. No performance or correctness parity is inferred from test names or source inspection.

Source links (all Humanoit at b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [curves.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/curves.js)
- [lock frames](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/frames.js)
- [lock solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/motion.js)
- [lock contacts](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/motion-contact.js)
- [lock friction](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/friction.js)
- [dense dynamics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/dynamics.js)
- [scalp field](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/scalp-field.js)
- [contact field](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/contact.js)
- [lock build pipeline](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/build.js)
- [Hair runtime owner](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/index.js)
- [preview branches](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/preview.js)
- [strand worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-worker.js)
- [frame tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-frames.test.mjs)
- [motion tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-motion.test.mjs)
- [friction tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-friction.test.mjs)
- [Three.js r181 Vector3](https://github.com/mrdoob/three.js/blob/r181/src/math/Vector3.js)
- [Three.js r181 CatmullRomCurve3](https://github.com/mrdoob/three.js/blob/r181/src/extras/curves/CatmullRomCurve3.js)



### 16.4 Live lock ownership、game LOD、portrait pose format 與 player boundary

本輪繼續由 §16.3 的兩個 solver 下沉，並追到 game/portrait export 的資料轉換與接收端。這一節仍是 source-level decomposition，不是 Numanoit hair implementation specification。

#### 16.4.1 Live runtime 與 lock solver 的分工

`src/hair-studio/locks/live.js::createLiveLocks` 是 live adapter，內部建立 `createLockSolver`，但自身另外保存 scalp transform history、filtered linear/angular velocity、contact field revision、carry time 和 prior snapshot。它把每幀 scalp matrix 轉成 head-space pivot/rotation，對 noisy pose 設 still thresholds，將 accepted pose 在 `lockDt=1/60` 時鐘上重取樣；display frame 高於 60 Hz 也不直接以 render delta 解 solver。Catch-up 最多 4 steps；負 elapsed、大於 0.25 s、過大的 translation 或 rotation discontinuity 會 reset，而不是形成瞬間 impulse。這是把任意 render clock 轉成固定 simulation clock 的 adapter，不是 solver 本身。

`src/hair-studio/locks/frames.js::buildFrames` 對每條 reduced lock 使用 24 stations。Frame 是右手座標：T 沿髮絲、N 跨 ribbon、B=T×N 指向 strip face；中心點及 local distance 以 metres 表示。它先依兩段 unit chord 做 tangent bisector，再以 shortest rotation/parallel transport 延續 N/B，並處理 cusp、repeated knots、zero-length path；之後計算 arc length、normalized u、curvature、twist、lock kind（straight/wave/curl/braid/tail/short）、tie point、roll orientation、outer/core envelope radii。這些是明確的數值資料和建置步驟，不是 Three.js Curve object 的等價物。

`createLockSolver` 的 state 以 typed arrays 維持 positions/delta/velocity/spin/contact/support/fan；每個 parent 通常只有一條 dynamic spine，leaf followers 借用 parent motion 但保留自己的 rest curve。若局部 collision 足夠大，leaf 才會 promote 成獨立 state；support 消失後可重新 merge。Solver 另外維護 spring/rest response、wind、linear/angular acceleration、twist、curl-axis、surface friction、sleep/wake、snapshot/restore 和 loop seam smoothing。這些欄位應拆成 rest rig、dynamic state、contact material history、sleep flags、checkpoint，而非複製一個 Lock class。

#### 16.4.2 兩個 hair solver 家族不得合併

| Path | 固定時鐘 | State/constraint | 已知 caller |
|---|---:|---|---|
| `hair-studio/dynamics.js::simulate` | 120 Hz（dt=1/120） | dense guide/strand positions；XPBD distance constraints 分成 1/2/4-span，四個 solve passes；rest attraction、pin/hold、wind、linear/angular acceleration、scalp/collider/contact projection | `preview.js` 的 dense branch、`game-clip.js::shakeForce` 作 force source；另有 dense bake path |
| `hair-studio/locks/motion.js::createLockSolver` | 60 Hz（`lockDt=1/60`） | 每 parent 一條 reduced 24-station spine、followers、coarse node stride、spring/rest、length preservation、twist/spin、contact rails/chords、material friction/fan、sleep/split/merge/checkpoint | `locks/live.js`、`locks/game-clip.js`、preview hybrid branch、`hair-studio/index.js` |

`game-clip.js::gameShake` 是 30 fps、90 frames；每個 output frame 執行兩個 60 Hz lock substeps，並另取 `shakeForce(t)`。不得將它誤報成 dense 120 Hz solver 的 output，亦不能從 `hair-studio/dynamics.js` 的 dt 推導 lock solver dt。Dense solver 和 reduced lock solver 的自由度、constraint、collision probing、state/checkpoint 都不同，必須獨立建模、測試與決策。

#### 16.4.3 Contact、friction 與 scalar surface boundary

- `locks/motion-contact.js::lockContacts` 根據 lock cross-section envelope 做 center/rail/chord probes；對 scalp、ellipsoid colliders、garment contact field 取得 gap 並投影。它會保留 support tangent plane/normal 等暫態資料以減少重算，並產生 twist torque。中心點無接觸不表示 ribbon edge 沒有接觸。
- `locks/friction.js::lockFriction` 讀 contact material point displacement，在 normal/tangent 分量中分離 slip；記住每個 material point 的 displacement/history，因此 support gap 不變時仍可產生沿表面的 tangential pull。它依 lock kind 分別處理 straight/wave/curl/braid spread，並有 pressure/grip hysteresis、fan accumulation、released state 和 `followCurlAxes` 的 helical basis transport。
- `hair-studio/contact.js` 是 garment signed-distance field，不是 solver-specific collision class：以約 6 mm cell rasterize mesh triangles 的 front/back depth，再沿 grid 做 signed propagation，CPU `gap/project` 與 shader follower path 共用同一 field contract。原始 surface triangle、voxel field、projection result 和 friction material movement 是不同資料層。
- `hair-studio/scalp-field.js` 是 160×96 polar scalp radius field，另處理 ear rim concavity、neck extension 和 radial projection；CPU/GLSL 使用相同的 field meaning。它不是 garment contact volume，也不能套用相同 dimensions/indexing。
- `locks/support.js` 將 support contact 壓成有界 packed field，供 portrait player 的 support atlas/shader 使用。它是 export representation，不是 live contact authority。CPU field、shader lookup、baked support samples 要分別核實 transform、grid origin、quantization 與 out-of-range policy。

#### 16.4.4 Game geometry / LOD / atlas 是離線建置，不是 motion simulation

`locks/game-core.js::gameCores` 以已完成 hair curves 作 density field：依 fiber samples rasterize 3D grid、累積 weighted axes、低通、percentile threshold，再用 surface nets 抽 mesh；對 silhouette 用 deterministic directional samples 保護輪廓，之後交 meshoptimizer simplify 並限制近/中/遠 LOD budget，最後重 fit crown 與 nearest-station mapping。這是幾何抽取/LOD build pipeline，不是 solver。

`locks/cards.js::buildCards` 依 parent hierarchy、fiber lock membership 和 vertex budget 分配 ribbon/card；將 fiber 投影到 local frame、按 arc length 建 cross-section，估計 widths，選兩/三 rail strip 並依 chord error 自適應細分。生成的是 positions/UV/index/lock/station typed arrays。它與 `portrait-strands.js::portraitStrands` 產生的 fine strands 不同：後者按 view exposure、part/temple/cheek silhouette 等 score 排序，分四 pools 配額，按實際 spatial error 做 adaptive station reduction，再建 fine ribbon geometry。

`locks/cards-atlas.js::bakeAtlas` 不是簡單貼圖 bake：按 card strips 安排 tile/gutter，對 fiber 子樣本 rasterize optical mass、seed、variation、direction/flow/depth；建立 coverage + flow RGBA8 planes，複製 mip gutter 並按 integrated opacity downsample。其 opacity 由 `1-exp(-mass)` 類 optical accumulation 決定，flow 用 doubled-angle space 平均方向與 coherence。這些資料供 shader 還原 fiber direction/coverage；不得把其 texture packing 當作物理髮絲 state。

`locks/render-geometry.js` 則建立 Three.js render geometry / DataTexture / InstancedBufferGeometry，維護 detail/card attributes、dye/width updates 和 camera-relative card depth-order。這層是 render-resource adapter；Native 可保留生成的 numeric buffers 和 draw ordering，但不應複製 Three.js object identity/resource lifecycle。

#### 16.4.5 Reduced game rig 與 GLB / UHP1 data conversion

- `locks/game-rig.js::gameRig` 以 path-weighted k-means 在有限 station 上決定 reduced skeleton chain；對每 clip frame 求 weighted lock centres/twist，限制 bone translation/swing，再以 spatial lookup quantize 到每 vertex top-four joint weights。它不等於原始 guide rig。
- `locks/game-glb.js::gameGlb` 把 card/detail geometry、joints/weights、animation、PNG atlas、glTF buffers/accessors/skins/animations 組成 GLB；此路徑依賴 Three.js 與 `fflate`。PNG zlib、GLB writer、ZIP/archive 均是 Humanoit export machinery，不可搬入 Numanoit 的 runtime 或 archive codec。
- `locks/game-portrait.js` 產生 portable close-up portrait GLB，仍消費已建好的 card/detail/optics/rig output；它不自行執行 physics。
- `locks/portrait-pose.js::bakePortraitPose` 將 24-station pose keys 轉為 fixed + moving sample palette。Fixed stations 只存一個 sample；移動 stations 以 key-major order 存位置與 unit quaternion，index 指向 sample row。Position 依 axis bounds 做 16-bit quantization、quaternion 各分量編碼成 16-bit、fan/slip 另存 packed scalar；reader 需 shortest-sign quaternion interpolation。它是有尺寸上限的 specialised size codec，明確屬 Numanoit 不實作的 data-compression/quantization-for-size 範圍。
- `locks/portrait-bake.js` 將 UHP1 magic + JSON metadata/layout + aligned typed-array payload 串成最多 64 MiB 的 packet，另包 pose index/data、card positions/UV/path/direction/width/dye、fine detail paths、flags、view-cell table、exposure masks、atlas mip planes 與 optional support/scalp arrays。它還會呼叫 fflate 做 portrait archive。Numanoit 不提供 UHP1 writer、reader、archive 或同類 specialised packed runtime format。
- `locks/portrait-player.js::readPortrait` 將 UHP1 視為不可信輸入：先檢查 packet size/header/version/layout、typed-array offsets/counts、indices/ranges/pose references/texture limits，再分配 GPU resources。Player 將 actor-independent pose/map/support textures shared；每 actor 有自己的 draw list/represented/support tile/light/time state，最後依 view cell 選 draw set 並由 portrait GLSL/HLSL programs 取樣。這是另一個 player protocol/render adapter，不是可無條件移植的 generic hair API。

#### 16.4.6 已讀 test sources 與 remaining closure

本輪完整讀取但未執行：
- `tests/hair-studio/lock-motion.test.mjs`：parent follower coupling、sleep/wake、contact split/merge、edge/chord probes、pins/ties、snapshot continuation、scalp/ear bounds、ringlet chord-length invariants、loop seam.
- `tests/hair-studio/lock-friction.test.mjs`：tangential drag、no-contact/no-material-history cases、substep displacement partition、sleeping wake/release、kind-specific fan、edge-only contact、curl helical offsets、checkpoint continuation.
- `tests/hair-studio/portrait-pose.test.mjs`：independent test decoder、quaternion sign shortest interpolation、fixed/moving sample layout、quantized bounds、malformed/oversized buffer rejection。
- `tests/hair-studio/portrait-player.test.mjs`：archive manifest and GLB levels、shared immutable texture ownership、per-actor playback/render state、GPU resource disposal、view-dependent draw capacity、support atlas layer boundaries、corrupt index/layout rejection.

這些 test bodies 提供可參照的 assertions，但尚未執行；portrait-player tests 還依賴 `fflate` archive fixtures / Three.js resources。不能把 read 當 pass。

Hair 全 workflow 仍未閉合：`locks/session.js`、`cache.js`、`worker.js`、build/trim/import/brush/authoring UI、all guide/follower data producer、all shader variants、portrait manifest/schema consumers、export/reader/migration、AnyHair WASM、third-party meshoptimizer/Three.js/fflate internals、private assets/rights、error/cancel/late results 和 independent numerical oracle matrix 仍須繼續追查。因此 Hair 仍是 PARTIAL，不得因兩類 solver 和 game player 已深入就提升為 SOURCE-TRACED。

#### 16.4.7 Lock preparation session、cache 與 worker lifecycle

本節沿實際 execution path 拆解 Hair lock bake 的 closure、typed-array snapshot、worker ownership、cache 與 export adapter。此分支是 JavaScript；不把 Humanoit 其他 Python service 的版本雜湊誤當成 Hair Python backend。

**入口與資料 owner**

- Epic figure 建立 portrait 後才建立 Hair Studio；src/studio/figure.js 的已查核片段顯示 hairStudio(body,portrait.group)。Editor tab route 經 src/app/parts.js 在 sub === 'Hairstyle' 時呼叫 hairPanel(ctx,hair)。hairPanel 取得 ctx.stage.figure.studio。本輪只讀 panel.js、figure.js 相關片段，沒有完整讀完兩檔，因此其完整 caller graph 仍未閉合。
- hairStudio(body,parent) 在 src/hair-studio/index.js 建立 Three Group 與閉包狀態；lockSession(root,ready) 是 viewport lifecycle owner，ensureLocks 只是 session.ensure 的薄 adapter。fit() 產生 fitted/styled/fiber/contact/scalp 資料後呼叫 session.bind({base,current,fibers,scalp,contact})。clear()/attach()/dispose() 停止 solver、unbind 或 dispose session，防止舊異步工作污染新 fit。
- display() 在 root 可見且 Hybrid/Locks 模式需要 lock 時呼叫 session.schedule()；schedule 使用 125 ms debounce。Hair panel 的「Rebuild locks」直接呼叫 studio.ensureLocks({rebuild:true})，watcher 以 AbortController signal 管理。本輪僅確認 UI 相關 source 片段，完整 panel/editor lifecycle 尚待讀取。
- 同一 API 還被 motion prepare、game package、GLB/static-card export、live export 和 automation/QA scripts 使用；不能以單一 UI button 代表全部 callers。

**從 fitted fibers 到穩定 source identity**

- lockInput(base,style,fibers) 將最終 fitted/trimmed output 轉為 builder input：out、ids、inner、holds、zones、cut、keys，並視來源附上 sourceLocks/wisps；輸入不是原始 source groom。
- trim.js 的 fiberKey() 將輸出 fiber 映射回原始來源：imported fibers 依 links/count 取樣；一般 preset 使用 identity；cascade 依 child ordinal 與 guide 重組 key。trimFibers() 共用 mapping，將 sparse Scissors cuts 與 stagger refinement 套回正確 fiber，並為縮短曲線建立 Float32 guide-times。原始 identity、render index、lock cluster index 是不同 index space。
- lockInput 的 keys/sourceLocks 讓 builder 將來源標籤與目前排列分開保存；不可把目前 draw order 當成穩定來源 ID。

**prepareLocks：snapshot、digest、coalescing 與 cancellation**

- locks/prepare.js 是 request coordinator，不是 solver。它先對每個 typed-array field 做 slice snapshot，避免 hashing/worker 啟動前 editor 覆寫來源 buffer；再依 field 名、typed-array constructor、length 與精確 view bytes 計算 SHA-256。
- lock key 包含 schema revision、Vite 注入的 lockVersion、cut，以及 out/ids/keys/holds/zones/sourceLocks/inner/wisps。digest 針對 view 的 byteOffset/byteLength 範圍，不包含 backing ArrayBuffer 的無關 prefix/suffix；lock-prepare.test.mjs 對 subarray、padding、field mutation、material/unrelated fields 有 assertions。
- 模組層級 pending Map 依 digest 合併相同 request。多個 consumer 各自保有 client/promise/cancellation；取消一個 consumer 不會中止其他 consumer，最後一個 client 取消才 terminate worker。rebuild 可取代正在做 cache lookup 的舊 request；不同 consumer 不共享可變結果 ownership。
- Browser path 以 module Worker 啟動 locks/worker.js，透過 postMessage transfer list 傳送 snapshot arrays。這是 ownership transfer；snapshot 與 editor 原始 buffers 已分離。

**Worker、builder 與 cache 是不同責任**

- locks/worker.js 先嘗試 loadLocks(key)，再驗證 bake 關鍵 shape：fiberLocks 長度、rig.frames、clusters.groups、cards.atlas coverage、optics arrays、view-bin bindings 與 exposure。cache miss/invalid 才 dynamic import locks/build.js 執行 buildLocks(input,progress)。
- buildLocks 是純資料 pipeline：clusterLocks → buildFrames → bakeOptics → buildCards → bakeExposure → bindSections，輸出 rig/clusters/cards/optics/fiberLocks/exposure/bindings；沒有用 class instance 作為主要資料契約。
- view-bins.js 驗證 exposure resolution/block layout、directions、mask dimensions，以及 path/tip-length/bindings arrays 的型別與容量；這不等於完整 archive reader validation。
- locks/cache.js 使用獨立 IndexedDB database forma.hair-locks，只存 usage 與 geometry bake rows，不存 project、原始 wig、groom authoring state 或 motion playback。saveLocks 在同一 read-write transaction 中刪除淘汰 rows 並寫入 bake/usage；LRU 受 12 entries 與 128 MiB budget 限制。storage/quota error 不會抹掉已算出的 bake，worker 仍可回傳結果並標示 storageError。
- Worker 以 Set 去重共享 ArrayBuffer 並建立 transfer list；回傳 bake 時轉移各 backing buffer。這個 buffer-transfer boundary 與 prepareLocks 的 consumer result ownership 必須分開分析。

**Build-version scope 與 Python boundary**

- services/preview-version.mjs 的 inputs() 以 esbuild 對 src/hair-studio/locks/build.js 建立 bundle metafile，收集 builder 的 transitive source inputs，再把 package-lock.json 納入版本 hash。previewVersionPlugin 將結果輸出為 virtual:dynamic-version 的 lockVersion；prepare.js 將此值納入 lock key。
- lockVersion 對應 lock builder import graph 與 package-lock，不是整個 hair-studio UI、session/cache/worker、runtime ZIP writer 或全部 shader resources。資料 validation 是另一層；不得聲稱該 digest 涵蓋整個 Hair application。
- 同一 preview-version.mjs 有獨立 clothVersions() 路徑，讀取 scripts/cloth-bake 下的 garment.py、garment_portable.py、garment_cuda.py 等 Python source。這是 clothing endpoint versioning，不是 Hair lockVersion 的 Python backend；本輪沒有追完這些 Python solver 的內部演算法。

**Session 的 commit/rollback 與顯示生命週期**

- locks/session.js 是 closure-owned state machine，保存 fit/job/timer/hybrid/bake/status/listeners。bind(newFit) 會 cancel 舊 job、清除 timer、dispose 舊 hybrid、清掉 bake，再發布 idle status。
- ensure() 對相容 in-flight job 回傳同一 promise；若 bake 已有效且未要求 rebuild，直接重用；否則建立 AbortController 並呼叫 prepare(lockInput(...))。worker 完成後才呼叫 render 建立 replacement view；replacement 加入 root、ready callback 成功後才提交新 bake/view 並釋放舊 view。
- worker、geometry validation/render 或 ready callback 失敗時，上一個有效 bake/view 仍保留；過期 job、rebind 或 dispose 後抵達的 progress/result/error 不得復活舊 viewport。watch(fn,signal) 帶立即狀態回放與 AbortSignal unsubscribe；publish 防範 listener 執行時重入 bind 所造成的舊狀態通知。
- index.js 的 ready callback 重新檢查 root visibility、目前 groom、playback 與 lock mode，再 display/applyMotion/shake/render。這是 UI/session 與 simulation/render 的交界，不是 worker build 演算法。

**下游 consumer 與兩個 export worker**

- locks/render.js 的 hybridHair 將 bake arrays 轉成 Three Group、BufferGeometry、DataTexture、shader uniforms 與 dispose lifecycle；render resource identity 是 adapter，不是 lock rig 資料模型。
- preview.js 明確分流：有 rig 時建立 60 Hz createLockSolver；沒有 rig 時走 120 Hz dense simulate。兩者共用 pose input，但 state/layout/contact path 不同。
- bake.js 的 GLB 路徑先 fittedCards() → studio.ensureLocks() → locks/game.js::staticMesh；game export 走 locks/package.js，取得 bake/可選 motion clip 後啟動 package-worker.js。live export 則走 locks/runtime.js → runtime-worker.js，產生另一套 manifest/layout/typed-array member 的 live ZIP。這兩種 export workers 都不是 lock generation 的 locks/worker.js。
- runtime-worker.js 驗證 little-endian、typed-array constructors/shapes、legacy fibers 與 fitted runtime fit 一致、hierarchy/index ranges，再輸出 forma.hair.locks manifest、arrays、GLSL 與 ZIP。這是 Humanoit runtime export codec，不等於 Numanoit 已核准的 native project/GLB format，也不能直接搬入 Numanoit。

**已讀測試與證據邊界**

- tests/hair-studio/lock-session.test.mjs 完整讀取：lockInput 原始 identity、trim/cascade key mapping、ensure promise coalescing、reentrant watchers、debounce、rebind/dispose、stale replies、replacement rollback 與舊 view preservation。其 prepare/render 由 test doubles 提供，不是 browser Worker/render integration test。
- tests/hair-studio/lock-prepare.test.mjs 完整讀取：digest exact view bytes、builder purity/array contracts、buffer deduplication/transfer、LRU/byte budgets、IndexedDB quota fallback、shared request/client cancellation、forced rebuild、bad worker messages 與 recovery。Worker/IndexedDB 是 mocked boundary。
- 上述兩個 test bodies 均未執行；沒有宣稱 test pass、browser runtime pass 或 numerical parity。

Source links（均固定 Humanoit 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4）：
- [Hair Studio runtime owner](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/index.js)
- [lock input/session](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/session.js)
- [request hashing and worker clients](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/prepare.js)
- [generation worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/worker.js)
- [disposable geometry cache](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/cache.js)
- [pure lock builder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/build.js)
- [stable fiber identity and trim](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/trim.js)
- [lock build version plugin](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/preview-version.mjs)
- [Three.js hybrid render adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/render.js)
- [live runtime writer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/runtime-worker.js)
- [game package adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/package.js)
- [live simulation preview](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/preview.js)
- [session tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-session.test.mjs)
- [prepare/cache tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-prepare.test.mjs)

§16.4.7 記錄的是 lock preparation/session/cache/worker bounded branch；本輪 §16.5 補入 guide/follower authoring、brush/picker/import、local surface generation、SAFE-Hair 與 AnyHair worker/upstream solver samples。Hair 全 workflow 仍為 PARTIAL。仍未閉合的項目包括所有 producer/caller graph、完整 panel/editor lifecycle、shader/D3D consumers、其餘 worker/backend、storage/reader/schema migrations、AnyHair 完整內部單元與 tests、第三方依賴/toolchain/rights，以及 independent numerical oracles。§16.5 已完整讀取 panel.js、figure.js；這不代表所有 caller 已追完。


### 16.5 Hair authoring、guide/follower generation、picking 與 AnyHair native boundary

本節沿 §16.4.7 之後尚未閉合的 Hair producer 路徑繼續追讀。Humanoit 基準固定為 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本輪完整讀取並核對 inventory blob SHA 的 Humanoit blobs 共 27 個：20 個 runtime source、1 個 script、4 個 test source、2 個 legal/notice files。每個 path 與 SHA 已寫入 `SOURCE_FILE_INVENTORY.csv`。`public/licenses/Native-Web.txt` 有 1,920 行，本輪回傳遭截斷，沒有升級為 CONTENT_VERIFIED，仍為 NOT_READ_IN_CENSUS。

#### 16.5.1 已完整讀取的 Humanoit source

**Composition / editor / authoring**
- `src/studio/figure.js`（`dba5ebc972a86d2feea5cf6e353d7ce0d63470fa`）：完整讀取；`createFigure` 是 composition root，建立並連接 body/portrait/studio/wardrobe/renderer 等 subsystem。它不是應移植的單一 domain object。
- `src/hair-studio/panel.js`（`86ab60b1ef13e6c61a4e1f0430e5bebe2cf2f3d8`）：完整 585 行；包含 event routing、context lookup、`WeakMap` per-context state、closure、`AbortController` watcher cleanup、dynamic import 與 UI dispatch。拆解時分離 view adapter、edit command、document reference、job/cancel state 和 disposable resources。
- `src/hair-studio/author.js`（`e192c4730823b8b0de17f7a4a7f1a17caa370f88`）：recipe parsing/interpolation 與 guide/follower typed-array production；輸出已是連續 numeric buffers，不應重建 object-per-point graph。
- `src/hair-studio/create.js`（`e702de82b40f9c7d1c1fc06a32ad81df7ab0ac50`）：portrait/SAFE-Hair/Meshy/Companion/service orchestration 與 persistence；external operation adapters 不等於 hair geometry solver。

**Geometry / flow / selection / edit**
- `src/hair-studio/curves.js`（`5f5adfc96cf87867bcce7d15e0e96e38d83bb59a`）：完整 884 行；guide styling、follower construction、curve linking 與 spatial link-grid。資料契約包括 24 stations、72 position scalars/curve、480 guides、20,000 followers。link grid 使用局部 covariance/direction estimation 與鄰域候選，不是 object identity 或單純全域 nearest-neighbour。
- `src/hair-studio/line-field.js`（`1f766eff8f718c6795294e4595d9acc0ce0adeb8`）：`alignFlow` 將 curve tangent 組成 symmetric tensor field，估計方向後做 spline/tridiagonal smoothing；是獨立 numeric kernel。
- `src/hair-studio/flow.js`（`085e1787a17c0f276fb09a2da4c749f84237be71`）及 `flow-map.js`（`1c04fca11b5fd413184224bb21f496fe34988a7d`）：flow/guide selection、root hold 與 image/UV field mapping；UI/texture representation 要與 scalar field 分離。
- `src/hair-studio/locks/cluster.js`（`314ec4160755e4feada1650dd0034b4577214f5d`）：curve descriptors、hard seams、spatial partitions、farthest-point/two-means 類分割與 representative refinement。`motionFeatures` 會用 dynamics probes 比較形狀響應；不能將整個 lock clustering 誤寫成 vanilla k-means。
- `src/hair-studio/brush.js`（`ff0bf1cb25ed50d3b4b0a88ddf59cd5bb22308e6`）、`scissors.js`（`0933603cfc38b55bd8ebe4cab05f46d4062108bd`）及 `lock-picker.js`（`9ab82c6d2324967e1ca1284f3799e056af1644f2`）：pointer/event state、screen-space projection、depth/occlusion、segment/tile filtering、curve intersection、selection 與 edit/undo。需區分 input adapter、camera projection、depth query、candidate enumeration、exact geometric kernel、edit transaction；不把 DOM/pointer 或 Three.js object 當作數值核心。
- `src/hair-studio/import.js`（`b60c60f726d1aaaaafe04bf4acacdfc5def7b71a`）：OBJ/GLB 與多代 HAI groom import/validation/conversion，並路由到 local surface 或 AnyHair solver。Reader、validation、data conversion 和 solver dispatch 是不同責任。
- `src/portrait/surface.js`（`24f4ffd6d3fd9e89017b6070b3982e487099137c`）及 `src/portrait/scalp.js`（`21572acace6cda97ece7daa244a158479951e7a7`）：portrait surface basis/geometry adapter、scalp distance field、triangle barycentric rasterization、bilinear sampling 與 hairline/chart data。需把 `Surface` object wrapper 與 scalar/array operations 分離。
- `src/hair-studio/surface-flow.js`（`d53866ccd387615da84abd7cb76ea413a5d88708`）：local surface-driven strand generation；UV chart、scalp coverage、height/flow field、root sampling 後直接生成 strand paths。這不是 AnyHair mesh-to-groom solver。

**External service / worker boundary**
- `src/hair-studio/mesh-solve.js`（`3475679a912ebe81b61cf78495490212fb280b16`）與 `public/hair-solver/solver-worker.js`（`d0980ea43f7bdfe92f623b40deffd8916f643ac2`）：Worker message/error/timeout/cancel、WASM memory/input/output transfer 與 solver invocation。Worker protocol、buffer ownership、WASM ABI 和 native algorithm 要分開描述。
- `src/hair-studio/safe-hair.js`（`dbfc7f28f28aeba58faa1b927de3ff4ba6c2c5a8`）及 `service.js`（`2511a220a04e1acb292f0d6479824e83ad81fb9d`）：SAFE-Hair response parsing/registration、scalp fitting/collision validation 與 Companion service adapter。它們消費服務輸出，不是 local authoring kernel。
- `scripts/fit/author-hair.mjs`（`3502b3209778b3a62148c761eb8bd2cd847d6822`）：fit/authoring script，會產生 archive output。Numanoit no-compression/no-archive-codec 決策不因此改變，不引入 ZIP implementation。

#### 16.5.2 必須分開的三條生成路徑

1. **Recipe/guide/follower path**：`author.js` / `curves.js` 建立可編輯 guide/follower flat arrays；`style`、`children`、`linkFibers`、`linkGrid` 是資料轉換與幾何 kernel。
2. **Local surface-flow path**：`surface-flow.js` 依 portrait scalp chart、coverage、field 與 sampling 產生 strand data；`portrait/scalp.js` 提供 surface/scalp primitives。
3. **Mesh-to-groom worker path**：`mesh-solve.js` 把 mesh/config 交給 worker，透過 WASM C ABI 執行 AnyHair。SAFE-Hair 是另一條 external service result adapter，不可與這條 native solver path 混作同一演算法。

三條路徑的輸入、ownership、演算法、失敗語意及 external dependencies 不同；未來 module map 必須分開標註。

#### 16.5.3 AnyHair native source pin 與 ABI

Humanoit `public/hair-solver/NOTICE.txt`（`a4cd0ff9c2f3c29b93c810ed198f8001df20d1be`）把 solver 指向 [baitouwuya/any-hair @ `77e1a58f20c695d42f1124364e97740c1180e09f`](https://github.com/baitouwuya/any-hair/tree/77e1a58f20c695d42f1124364e97740c1180e09f)，標示 Mesh-to-groom solver v1.3.0、Apache License 2.0。Notice 說明 Humanoit 修改 `solver-worker.js` 與 32-bit `mesh_to_groom.js` loader；WASM files 和 64-bit loader 標示為 unmodified。Humanoit `public/hair-solver/LICENSE`（`01411704697d0578b09391ac5549ff74e531201d`）為完整 Apache 2.0 license text。此為來源/notice evidence，不代表 third-party legal review 已完成。

已追讀 AnyHair 固定 revision 的下列 source entry/ranges（只代表讀取區段，不代表巨大 translation units 全檔已完成 audit）：
- `native/include/mesh_to_groom_c_api.h`（`012b822d77aa79a09f14fa54d3b398046e74539c`）：packed C ABI、ABI version 101、input mesh/config/output records、borrowed input lifetime 與 `mtg_free_groom` owner release。
- `native/src/wasm_api.cpp`（`9bfdc56e8571ff91afeb8a8f9fd50e63204cc590`）：WASM linear-memory allocation/copy、C API call 與 GPU packing adapter。
- `native/src/c_api.cpp`（`ba70e5d332963ade4e53e4538f475620cfca6c00`）：`mtg_solve_groom_ex` 到 `solve`、analysis/prepare/refine/bake/free 呼叫邊界。
- `native/src/groom_internal.hpp`（`6b012029c6385b79d412d2486526bc8b8daf1d18`）：internal data model/type declarations。
- `native/src/spatial_and_manifold.cpp`（`ce80be7f81920715fb5f17ff5c8da1e978a82ed1`）、`flow_and_features.cpp`（`88016383d0d9fdf33a6da4d00beea36350a9bb89`）、`geodesic_and_clumps.cpp`（`f359f646a45a8f89879e864d94cb022ffb884c2e`）：source mesh analysis、flow/features、geodesic、streamline tracing、structural lock 與 clump synthesis selected ranges。
- `native/src/strand_rooting.cpp`（`9fac5f3406263651cda5ee114c4649e2ee9fd3b5`）、`precision_internal.hpp`（`ed528ebad99929e85f5fbe2d2dd9b53de20c8cb0`）、`precision_edits.cpp`（`bfe110d5a7f5dba8bbecbe9c7bc46ec0b22222a9`）、`precision_curve_refiner.cpp`（`1bd9db806de8b6e6a3d147c1721fed7b1902b999`）、`precision_postpass.cpp`（`0f6b05f07cce4d7465036da2fe679e4215b9850`）：rooting、edit/tube support、curve refinement 與 postpass selected declarations/ranges。
- `build_wasm.py`（`9bd836b3c451407b5f2cd935d762757830f819e1`）：build source list 與 Emscripten flags；C++20、WASM threads/SIMD、32/64-bit variants。Compiler version 未由此 pin。

#### 16.5.4 Solver call graph 與資料模型

已從 C API entry 和 selected native ranges 建立主線；每個 function 內部仍須逐檔逐函式補齊：

```text
mtg_solve_groom_ex
  -> mtg::solve / solve_draft
    -> validate_options / validate_mesh
    -> analyze_structure
      -> analyze_source
        -> rough_frame / canonical_mesh / measure_faces
        -> BVH + manifold topology
        -> front-axis / cranial fit / face classification
        -> scalp / exterior surface cloud
    -> prepare_groom
      -> build_flow_and_features
      -> solve_geodesic
      -> rectify_directed_flow
      -> trace_geodesic_paths
      -> build_structural_locks
    -> refine_draft
      -> synthesize_clumps
      -> open_ahoge_tips / snap_bang_rim / bridge_crown_gaps
      -> root_groom
      -> refine_rooted_curves
    -> bake_and_pack
  -> mtg_free_groom
```

目前直接確認的低層計算包括：
- `analyze_source`：canonical frame、face measurement、BVH、half-edge twins、connected components、exterior/cavity/mannequin/accessory classification、head/scalp fitting。
- `build_flow_and_features`：updo/raised-stem detection、initial flow、piece description、feature segmentation、seed emission、island linking。
- `solve_geodesic`：positive-cost priority-queue flood；triangle-centre distances、flow coherence/alignment、feature penalties 與 explicit route links 決定 traversal cost；unreachable components 另走 supported scalp/core connection。
- `rectify_directed_flow`：spatial cell contraction、area-weighted direction/potential aggregation、neighbour gradient、normal-aware tangent transport 與 fixed-pass smoothing。
- `trace_geodesic_paths`：area-stratified seeds、forward/back integration、feature-specific path limits、visibility/coverage checks 與 bounded refill。
- `build_structural_locks`：lane preparation、posterior undercoat、raised rails、scalp routes、representative/eligible lock selection。
- `synthesize_clumps`：依 render budget/lane area allocation 建立 guide/render curves，配置 layer/depth/width/tip/density/flyaway parameters。
- `root_groom`、`refine_rooted_curves`：master-stream fitting、render batches、follicle/coverage、undercoat refill、supported tube clearance、sibling recovery、silhouette/sampling refinement、reseat/pack。已讀部分尚不足以重建全部 numerical contract。

AnyHair internal headers 有多個語意獨立的 32-bit ID domains：vertex、face、half-edge、component、feature、curve、lock、structural lock、scalp face。它們不可因 representation 同為 int32 而混用。內部 records 分別保存 borrowed mesh view、owned canonical mesh、BVH、manifold topology、surface cloud、source analysis、flow/feature field、geodesic field、trace set、structural locks、groom draft 和 final output。

將來如以 C11 重建，候選的去物件化方向是明確分離：
- borrowed input view：pointer + count + documented lifetime；
- owned intermediate：pointer + count + capacity + owner/release；
- stable index domains：各自 typedef/validated range，不共享未標記 integer；
- worker boundary：message schema、cancel token、generation ID、transfer/ownership states；
- numerical kernels：只收明確 arrays/config/output buffers，不隱藏於 scene/entity object；
- renderer/GPU packing：獨立 consumer adapter，不把 AnyHair WebGPU pack layout 誤當 D3D11 contract。

以上是 source-derived decomposition direction，不是正式 C11 API 設計，也未證明 parity；全域 gate 通過前不可實作。

#### 16.5.5 Tests、rights 與尚未完成事項

完整讀取但未執行：
- `tests/hair-studio/author.test.mjs`（`b38ef72b6f2bf5a4847a745266b62577692a20a2`）：authoring recipe/array assertions。
- `tests/hair-studio/create.test.mjs`（`b29a82b0222b2aea14779f117d7590fb571de318`）：browser/localStorage/external service create/poll/cancel/resume。
- `tests/hair-studio/cut-brush.test.mjs`（`122d6139023885beca6d26291af4d1bad17655b8`）：synthetic brush/cut behavior。
- `tests/hair-studio/lock-picker.test.mjs`（`0fd147f0b778041bf8d83b1852eaf2b381c078a8`）：mocked projection/depth/occlusion/picking。

Remaining Hair closure:
1. 完整追完 authoring/import/preset/scalp producers、brush/picker/scissors callers、panel/figure/editor caller graph 與每個 command 的 state owner。
2. 追完 local surface-flow、AnyHair 與 SAFE-Hair 的 downstream renderer/shader/worker/backend/format consumers，含 GPU buffer layouts。
3. HAI formats、GLB/Alembic import、portrait/project storage、migration、export readers/writers 的 schema/validation/round-trip closure；不把 ZIP/archive implementation 帶入 Numanoit。
4. AnyHair native units 目前只有 selected ranges；尚需完整 source、helpers、SIMD/scalar alternatives、threading、WASM memory/exception/error paths、C API allocation/free 與 independent test oracles。
5. 對照 bundled WASM/toolchain、AnyHair source/build scripts、linked dependencies、licenses/NOTICE 與 asset/model provenance；`Native-Web.txt` 本輪未完整讀取，不可視為 rights audit 完成。
6. 為 numeric kernels 建立獨立可手算 fixture / oracle；目前 Humanoit tests 僅讀取，未執行。

本節提升的是 27 個指定 Humanoit blobs 的 content verification 與 Hair 局部 source trace，不是 Hair SOURCE-TRACED，也不是整個 Humanoit audit 完成。Global implementation-readiness gate 仍 CLOSED。


### 16.5.6 主視窗 Strands renderer、adaptive preview、GPU span reconstruction 與 lifecycle

本節把主視窗 strands() 路徑與既有 §16.3–§16.5 的 lock renderer、guide authoring、dense dynamics 分開。Humanoit 固定基準仍為 1.4.0 commit b802c2a8429c640fa871c23e3491e76a5778f9f4。本節新讀取 18 個 runtime blobs 與 7 個 test blobs，逐一比對 pinned blob SHA。測試僅讀取，沒有執行。這是 renderer/worker slice 的 source-level decomposition，不代表 Hair workflow 已 SOURCE-TRACED。

#### 16.5.6.1 已完整讀取的 source 與 test

**Runtime source（18）**

| Source | Pinned blob SHA | Source-level boundary |
|---|---|---|
| src/hair-studio/render.js | 7ca6d7654b57bb812fbe4fa8f2c5a4f56e0a5de1 | strands() composition/resource owner；ordinary/shared ribbons、fine strands、CPU order、shader、motion/contact/surface、preview/lookahead 與 suspend/resume |
| src/hair-studio/strand-spans.js | 8224b476be4359230cdd19c4d3d0f6dc604bddd3 | cubic span subdivision、minimax pattern table、per-camera depth order、atlas |
| src/hair-studio/strand-preview.js | 94494d63010f3ce2e9c1b359cc1fb730f29bf3a4 | adaptive viewport preview controller、view cache、generation/reply validation、Worker lifecycle |
| src/hair-studio/strand-preview-worker.js | fab3245364d4edaf0b3487ffb97f639adbcbf1d0 | private preview snapshot、body/scalp/contact preparation、orbit/portrait/moving visibility plans |
| src/hair-studio/strand-lookahead.js | b9e4d577be75e3f56f53df4fcf3789a8498d58b6 | playback depth-sort prefetch、ticket validation、transfer-buffer recycling |
| src/hair-studio/strand-order-worker.js | bf344decdfe9832c4cdb55e4c1d4a1a88dcc6222 | playback sorting Worker endpoint |
| src/hair-studio/strand-budget.js | 22543b539960aeee1f1e6fe4662899b05aa35bbe | viewport density scaling、span quotas、group transitions |
| src/hair-studio/strand-preview-order.js | f2e36b372ffe32a38dc3811b83c646c97f532700 | initial spans、256-group transition、depth-bin sort、index texture |
| src/hair-studio/strand-reduction.js | 406ebda4d4e0e48b77d92929bda147719dec6a2f | projected Hermite samples、visibility-weighted subdivision reduction、portrait/moving plans |
| src/hair-studio/strand-visibility.js | f4b4a9405ae04c1930a89ced5c2fc424992f060a | view frame、opaque-body raster occlusion、front-to-back transmission、26-direction angular visibility |
| src/hair-studio/strand-detail.js | bb1314cbe90ff032c3ea79039110c88a3f76519a | fine-strand texture layout、geometry setup、root/finish uniforms、GLSL strand reconstruction and shading |
| src/hair-studio/strand-light.js | 197914ed034fd96095db302b4005cec1939bb3f2 | density-volume → RGBA8 light/transmittance/tilt bake |
| src/hair-studio/locks/optics.js | d2c9706e44ef4822595c93f06c9c03bb32b5e485 | shared densityGrid() voxel splat and separate lock-only bakeOptics() |
| src/hair-studio/root-pigment.js | e8930b4f65d140a62f5eff47f2b3d58a3a6f11e4 | root-length units, CPU/GLSL pigment semantics; additional packed lock/portrait pigment representations |
| src/hair-studio/guide-width.js | 18a4dd069d43a7e347115a2f28b8086a77296877 | guide width percentage, copy-on-write editing; separate lock-width encoding helper |
| src/hair-studio/headwear.js | f5d4dfe0c84e78d2a37037e53261c3a2a30d0c5a | beanie fit parameters and shader-side scalp/nape clearance |
| src/studio/rig-light.js | b30ba0affee46e210fd0189bd67227aa2323938e | studio light rig and key-light direction adapter consumed by renderer |
| src/hair-studio/mannequin.js | 3294cd473f4137787469fd6aa47fa9193a5866bb | mannequin mesh and temporary portrait/thumbnail render adapter |

**Test source（7；全部讀取，未執行）**

| Test | Pinned blob SHA | Inspected assertions / boundary |
|---|---|---|
| tests/hair-studio/strand-detail.test.mjs | 1ffb067b2a9dc01fcf2742c126059e46b0dd4f03 | root units、texture channels、span endpoints、trim/width、light bake、contact offsets、mode switch、suspend/resume |
| tests/hair-studio/strand-preview.test.mjs | f2b86a0cbf997a60baa3b70831f4eacc32490841 | adaptive budget、initial coverage、body occlusion、span reduction、group transition、fractional depth sort、viewport/Worker behavior |
| tests/hair-studio/strand-preview-worker.test.mjs | c2e9a07fd0333abd8399ebde4a1bfbd8e7761346 | worker settings update vs fresh worker、rest-position cache equivalence、generation filtering、worker reuse/disposal |
| tests/hair-studio/strand-lookahead.test.mjs | c8de65c53d031a1cc83985ec916741c41340f496 | prefetched sort vs direct sort、stale view/plan/ticket rejection、transfer-buffer ownership |
| tests/hair-studio/strand-playback.test.mjs | 86dcfd9f429939c945290274b6fea4c47ab35acf | dense/compact contact directory equivalence、frame-buffer reuse、contact modes、tint masks、ribbon/motion behavior |
| tests/hair-studio/strand-suspension.test.mjs | 197516d690b3792726bb2c71cc49b5a5cefbe772 | resource release exactly once、live paint/contact/tint through suspend、resume reconstruction、orbit order and thumbnail failure cleanup |
| tests/hair-studio/guide-width.test.mjs | b2c6257d91578fa96ba806266791e6241d82b22c | percentage validation/copy-on-write、archive/GLB/portrait/Runtime paths、motion recipe independence、shared/fine/Hybrid width bindings |

#### 16.5.6.2 入口與 caller chain

目前可觀察的主路徑為：

- studio/figure.js composition root
- hair-studio/panel.js editor/UI lifecycle
- hair-studio/index.js::hairStudio(body,parent)
- hair-studio/render.js::strands(...)
- sharedRibbon / ribbons / ribbonOrder，或 detailGeometry / strandOrder
- strandPreview → strand-preview-worker.js
- strandLookahead → strand-order-worker.js
- mesh.onBeforeRender / onAfterRender
- suspend / resume / dispose

src/hair-studio/index.js 是目前確認的 production factory caller；其中把 strands() 的 paint、update、useContact、useSurface、prepareOrder、suspend、resume 等方法接回 hair-studio controller。Brush/edit 路徑更新 guide/fiber buffers 後會呼叫 paint/update；motion playback 將 frame motion/contact 交給 renderer；thumbnail 的 hairThumbnail() 暫時 resume view、借用 portrait order，最後恢復原狀。Tests 另外直接建構 strands()。本次尚未完成 panel/editor 所有間接 event/callback、其他 scene/stage consumer 與所有 export/reader 的閉合，因此不得把此 caller chain 說成完整。

strands() 並不是單純的 Hair domain object。它是把以下責任放在同一 closure 的 renderer coordinator：持有現有 fitted fiber view、選擇 draw representation、建立 GPU resources、每幀排序、維護 Worker、更新 shader uniforms、暫時借用 portrait draw state、以及控制 GPU resource suspension/disposal。native 分解應分出 caller-owned groom/fiber data、pure CPU kernels、renderer upload/command adapter、asynchronous preview job、playback prefetch job 和 renderer resource owner；不應照抄一個 HairRenderer class 再把 Three.js types 逐一換名。

#### 16.5.6.3 Draw representation 與 cubic span kernel

render.js 具有至少三種不可混同的 representation：

1. **Ordinary ribbons**：以來源 knot/guide data 建 ribbon geometry，ribbonOrder() 依 camera/motion 做 CPU depth ordering；這條路徑沒有 detailed span texture reconstruction。
2. **Shared ribbons**：多 fiber 共用 ribbon geometry/中心資料，保留各 fiber 的 ID、shade、width 等 attributes；camera far/wide 路徑可切換 draw density/order。它和 per-fiber ribbons 是不同 geometry layout。
3. **Fine strands**：detailGeometry() 建立細 strand textures，strandOrder() 先對每段 cubic path 自適應切 span，再依 view 排序；GPU shader 依 span descriptors 重建 curve positions/tangents、trim/time、width/taper、motion/contact 與 shading。

strand-spans.js 的 base curve 有 N=24 個 stations，每個 knot interval 以 12 個 phase units 表示。它不是固定每段切 12 份，而是先用 cubic Hermite curve 的 curvature/error shape 建立 pattern lookup，再選 1–12 個子 span。source 註解把 cubic 的 midpoint deviation 寫成 (t-s)^2(E+H(s+t-1))，並以 midpoint 與兩個 quarter samples 的最大偏差做 minimax cost；dynamic tolerance 再依 segment length、crown height 與 exposed lift 調整。每 fiber 的平均 subdivision target 為 3；超過 budget 時由高 subdivision count 開始逐級降低。這個選擇器與後續 depth sort 是兩個不同運算。

strandOrder() 對每個 span 的 midpoint depth 建 8192 個 depth bins，另以 inner/outer layer bit 分開排序；使用 counting-sort prefix offsets，再將 descriptors 寫入 near/far integer texture。camera 旋轉時，depth 需同時計入 rest knot、guide motion、fractional trim time 和 garment/body contact offset。對 unchanged view，order 可以沿用；wide/playback path 另有 skip policy。此處是 renderer scheduling/data layout，不是可持久化的 groom schema。

**Numanoit representation policy：**Humanoit 的 span descriptor、bend components、depth/layer key、contact texture byte 與部分 lock pigment/width float tricks 均屬 transient encoding / GPU adapter representation。Numanoit 明確排除 specialized bit-packing、quantization-for-size 與壓縮；不可照搬 uint32 descriptor packing 或把多欄資料藏入 float ID。若這個演算法經 gate 核准，native CPU contract 應使用明確的 fiber index、knot index、phase start、phase end/step、layer、bend vector、depth、group range 等普通 typed fields / arrays；GPU upload layout 是另一份 renderer contract，必須說明轉換、精度和同步，不得把 GPU codec 當作 authoritative project data。

#### 16.5.6.4 Adaptive preview：visibility 與 LOD 是第二套演算法

strandPreview() 只在符合 canReduce(order)、adaptive settings、viewport 與 Worker 條件時建立。它把本次 fitted groom 的必要輸入複製成 worker 私有 snapshot；Worker 先將 body positions 轉到 rest actor frame，再建 scalp/contact samplers。每次 camera direction/scale 變動時產生新的 view-dependent plan，而不是改寫來源 fibers.out、guide IDs、trim 或 fit。

Preview reduction 的主序列為：

source fiber/path + guide finish + body/scalp/contact snapshot
→ projectStrands（Hermite samples、trim、width、root/tip profile）
→ viewAxes
→ rasterBody（opaque body only）
→ visibility / angularVisibility
→ reduceStrands（visibility-weighted recursive split selection）
→ previewOrder / strandTransition
→ depth sort and GPU span/index upload

visibility() 先以 body triangle rasterization 建 screen-space depth grid，再由 front-to-back segment order 累積 hair transmission；只有當 grid 四角都能證明被 body occlude 才剔除，並保留 margin。這條路徑 rasterize opaque body，不能據此推論 garment occlusion 已納入。Fast-turn angularVisibility() 由 fitted extinction volume 對 26 個 lattice directions 累積 transmission，再估計 hair visibility；它不是逐 camera 的精確 raster visibility。

reduceStrands() 把 geometric chord deviation、pigment/width feature error、arc spacing 與 visibility weight 組成 split score；遞迴選最高分 sample，然後 quickselect 決定符合 span budget 的 cut threshold。輸出 span descriptors、centers 和 group ranges。Portrait plan 與 moving plan 的 budget/threshold/bias 不同，不能當作同一個 static LOD factor。初始 draw plan 在 20,000 fibers 時仍先覆蓋每根 fiber 從 root 到 tip；後續再按 view 建 reduced plan。256 個 interleaved fiber groups 讓 plan transition 逐組切換，避免部分 fiber 被拆斷，並控制切換時的 draw count。

strand-preview.js 與 strand-lookahead.js 雖都建立 Worker，工作完全不同：
- **Preview worker**：計算 view visibility/LOD plans；以 generation ID 丟棄舊設定回覆；同一 fit 共用 worker；新 settings 可更新 worker snapshot 中 mutable fields；失敗時回退 full detail。
- **Lookahead worker**：播放前預算下一個 sample 的 depth ordering；使用 ticket（camera axis）、plan identity、transition 狀態作 consume gate；result 不符合就 miss 並讓主執行緒照常 sort；worker failure 回退同步 sorting。

兩條 Worker 的 buffer ownership、cancel/failure、request coalescing、generation/ticket 語意不能合併成一個 generic worker manager。Transferable buffers 在交給 Worker 後會 detach；回收時必須明確記錄 owner，不能讓 live motion/contact texture 與 worker 同時以為自己擁有同一段可寫記憶體。

#### 16.5.6.5 Texture/geometry layout、lighting 與其他 adapter

strand-detail.js::detailGeometry() 將 source fibers 轉成以下 GPU data maps（dimensions 依 fiber count / row padding 計算）：
- fiberPath：RGBA float per station，XYZ rest position + cumulative rest arc length；
- fiberInfo：RGBA float per fiber，guide ID、shade seed/value、accent/dye weight、signed total length（符號另標示 undercoat/fine-wisp 類別）；
- optional fiberShape：RG float per station，source trim/time coordinate 與 per-knot width；
- rootLengths：兩 row per guide，root regrowth length（metres）和 guide width ratio；
- extinction：3D RGBA texture，來自 strand density volume 與 bakeStrandLight()，用於 optical depth / sky depth / bent-light direction；
- orderedSpans / spanIndices：per-view draw-order descriptors / indirection。

細節 shader 使用這些 maps 取相鄰 knot、建立 chord-scaled Hermite tangent，計算曲線 position、axis、arc distance、tip/root fade、fiber width、motion/contact displacement、pigment/root regrowth 和 light response。這份 source 已把 GPU attribute fetch、integer texture、3D texture、vertex/fragment shader 職責標出；但完整 shader consumer、所有 material variants、D3D11 resource format/support、sampler limits、upload/synchronization 與 output consumers 仍須和 renderer specialist audit 合併查完。Three.js texture layout 不能直接假定可一對一映射 D3D11。

locks/optics.js::densityGrid() 是 main fine-strand renderer 目前直接共用的 lower-level voxel splat primitive：依 curve segment length 將 optical mass trilinearly 分配到相鄰 8 voxels，輸出 Float32 volume、dimensions、origin 和 reciprocal cell scale。其同檔 bakeOptics() 則是 lock renderer 的 per-lock normal/binormal visibility/sheen bake；不可因共享一個檔案就把整個 lock bake 視作 main strands() caller。

strand-light.js::bakeStrandLight() 把 Float32 density volume 轉為 RGBA8：R 儲 optical mass、G 儲沿 fitted light direction 的 accumulated depth、BA 以 128 為 neutral 編碼兩個 tilt/gradient components。shader 在 runtime 取樣同一 volume 做 transmittance 與 bent-light response。此 RGBA8 是 renderer texture bake，不是 native persistent data format。

root-pigment.js 的 source root length 以 millimetres 儲存，rootLength() clamp 至 0–120 mm 後轉 metres；GLSL hairGrowth() 沿 rest-curve arc distance 做 per-guide/per-fiber onset variation，hairPigment() 以 log/optical-density interpolation 混合 root dye 和 end pigment。CPU pigmentSampler() 是另外的 CPU counterpart，但需逐一核對其 seed/threshold 是否與 shader 完全一致，不能只因函式名稱相近就宣稱 parity。guide-width.js 的 width 是百分比，預設 100%；copy-on-write 更新只保留非預設 array，所有恢復 100% 後刪除欄位。這是 groom setting contract；其 packLockWidth() 和 root-pigment.js::packDye() 是不同 lock/portrait paths 的 transient encoding，不納入 Numanoit native data contract。

headwear.js 提供 beanie fit parameters 及 fitToScalp() shader adjustment；rig-light.js 產生 studio key/fill/rim/ambient/light positions，renderer 用 keyVector() 得到 strand shading direction。這兩者是 garment/scene/material adapters，不是 strand generation kernel。它們的 downstream callers 與 material insertion points 尚須與 renderer specialist audit 完整閉合。

mannequin.js::hairThumbnail() 暫時 resume 已 suspended 的 hair view，clone material（共享非 motion texture sources）、建立 neutral mannequin/light/camera/target，借用 withPortraitOrder() 畫出 neutral portrait，再 readback 到 canvas JPEG；finally 還原 renderer target 並釋放 temporary target/bust/material/motion。這是 thumbnail/render adapter，並非 hair asset source 或 project format writer。讀取失敗時依靠 finally 清理；test source 有覆蓋，但本輪沒有執行。

#### 16.5.6.6 去物件化後應明確拆開的 state 與 ownership

strands() closure 目前至少隱藏以下不同 lifetime，後續 native design 必須逐項指定 owner、mutability、thread 與 release point：

| State / resource | 語意 owner | 更新 / 失效事件 | 不應混在一起的責任 |
|---|---|---|---|
| fitted fiber arrays（positions/IDs/times/widths/shade） | hair authoring/fit pipeline | authoring、trim、import、refit | authoritative groom data 與 GPU draw cache |
| guide motion texture + rest version | motion/playback owner；renderer 持有 GPU mirror | sample update/reset/clip switch | playback time、preview worker snapshot、rest curve |
| scalp/body/contact fields | body/wardrobe/contact producers；renderer/worker 分別持有 read snapshot | fit/contact/body changes | CPU contact solver、viewport surface collision、GPU drape correction |
| geometry/material/texture maps | renderer resource owner | strand mode/detail changes、suspend/resume/dispose | persistent project state、CPU algorithm buffers |
| ordered spans / near-far atlas / index map | per-camera draw-order owner | camera, motion, contact, width/trim, LOD changes | source knot order and authoritative fiber identity |
| preview worker + generation | one visible fitted view | settings invalidation, suspension, disposal, worker failure | playback lookahead worker and its ticket |
| lookahead worker + ticket/result | playback prefetch owner | next frame, direction/plan change, consume, failure | preview worker generation |
| borrowed portrait draw state | thumbnail call scope | enter/exit/failure | active viewport order and motion/contact state |

suspend() 的目的不是把 Hair domain object 停用，而是 release preview worker / lookahead / GPU order/detail resources、dispose geometry，並 detach geometry attributes/index 以避免 cached render lists 仍保留 CPU backing arrays；仍需保留 fitted fibers、motion、guide edits 與可重建 state。resume() 重建 geometry/order，dispose() 才是 terminal cleanup。Thumbnail 的 portrait borrowing 另有 try/finally restore，不能與 view suspension 混同。未來 C11 不應以一個 opaque struct 同時持有 immutable input、mutable playback state、GPU handles 和 worker ticket；應拆成 plain data views、owner-managed allocations、renderer handles 與 explicit job-state records。

#### 16.5.6.7 尚未閉合與下一步

1. **Callers**：目前已確認 hair-studio/index.js 直接建立主 view，並抽查 figure/panel、brush/edit、motion、thumbnail 和 test consumers；仍須逐個閉合 UI commands、其他 scene/portrait/game renderer、dynamic import、export/package/GLB/Alembic consumers 與所有 resource failure paths。
2. **GPU**：雖已完整讀取主 strand renderer 與 detail GLSL，仍未完整讀取/分類整個 Humanoit 的 shader/material/pass tree；需核對所有 shader insertion points、texture capabilities、CPU upload layouts、render ordering、shadow/depth consumers 和 Three.js r181 implementation behavior，再建立 D3D11 mapping。Shader source read 不等於 GPU pipeline 全部 trace。
3. **Persistent formats**：仍需追 HAI versions、GLB extensions、project/library/import/export/thumbnail/published portrait/runtime readers/writers/migrations；將 source schema 與 renderer-only atlas/texture encoding 分開，並依 Numanoit no-compression/no-packed-storage 規則作明確 REIMPLEMENT/EXCLUDE 判斷。
4. **Tests/oracles**：本輪七個 tests 完整讀取但未執行；其 assertions 多數是 source regression tests，部分依賴 mocks/Three.js internals，不能直接充當獨立數值 oracle。仍需由手算 cubic/Hermite/voxel splat/counting sort/visibility fixtures 建立 independent expected outputs，並列出 degenerate/NaN/out-of-bounds/large-budget/Worker stale/error/lost-context cases。
5. **AnyHair**：主 strand renderer 不是 AnyHair solver；AnyHair 仍須按 §16.5.3–§16.5.5 對 pinned C++20 translation units、helpers、SIMD/scalar code、threading、exceptions/allocation/free、WASM differences 和 independent tests 逐檔完整追完。不可因這輪 renderer 完整讀取而宣稱 AnyHair 完成。
6. **Rights/toolchain**：Humanoit Native-Web.txt 仍未完整讀取；third-party Three.js/GLSL/build toolchain、license/provenance 與所有 generated shader/resource rights review 未完成。

因此 Hair 仍為 **PARTIAL**，global SOURCE_DECOMPOSITION_PLAN.md §8 implementation-readiness gate 仍 **CLOSED**。本輪沒有執行 tests/build/runtime/benchmark，也沒有建立 Numanoit C11/HLSL/Win32/D3D production source。

Source links（全部固定到 Humanoit 1.4.0 pin）：
- [main strand renderer](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/render.js)
- [cubic span subdivision and sorting](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-spans.js)
- [adaptive preview controller](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-preview.js)
- [preview worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-preview-worker.js)
- [preview order and transitions](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-preview-order.js)
- [preview reduction kernels](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-reduction.js)
- [visibility kernels](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-visibility.js)
- [detail texture and GLSL](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-detail.js)
- [playback lookahead](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/strand-lookahead.js)
- [density voxel grid](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/optics.js)
