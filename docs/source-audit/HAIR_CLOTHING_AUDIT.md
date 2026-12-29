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


### 16.2.1 Couture generator、sheet solvers 與 lower-level contact kernels

查核基準為 Humanoit 1.4.0，commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`。本批完整讀取並核對下列 pinned blobs；此為 selected Couture path，不代表整個 Clothing workflow 已完成。

**Wardrobe dispatch 與 runtime owner。**

- `definitions.js` 定義 built-in templates、fabric/surface/contact/tool metadata。`surfaceFamily(item)` 讀取 template surface；有 `item.pattern` 且 family 不是 `couture` 時改派至 `loose`。這是 dispatch policy，不是 solver。
- `layers.js::createLayer` 依 `surfaceFamily` 分別呼叫 jewelry/couture/loose/tailored/fitted factories；同一 constructor boundary 供 live editing 與 Dynamic worker 共用。Couture 只是其中一種 surface family。
- pinned code search 定位 `createLayer` references 至 `clothing/workspace.js`、`motion/preview-section.js`、`motion/sitting-section.js`、`automation/review-outfit.js` 和 `hair-studio/outfit.js`（最後者將它作為 `fittedOutfit` 預設 factory）。這是 direct-reference evidence，不等於 indirect UI/worker/cancel/late-result edges 已閉合。
- `couture.js::createCouture` 是 render/resource owner：持有 Three.js Group/Mesh/BufferGeometry/Materials、rest-pose anchors、surface-clearance workspace、pins/drag、pose snapshot cache 與 dispose lifecycle。build 呼叫 `cutCouture)，為每張 sheet 建 solver closure；update 重建姿態位置、執行各 solver、處理 wrap support/pin/drag 與 clearance projection，再更新 normals/bounding sphere。回傳 object API 是 scene/resource/UI adapter，不是 physics kernel。
- `poseCache` 對 positions/normals/joints/rotations 做 exact element comparison，只有 load/half 一致才 restore positions；這是 performance cache，與 persisted state、各 solver reset state 不同。

**Geometry generation 與 fitted coordinate mapping。**

- `jacket-builder.js::jacketBuilder` 是 append-only geometry writer：flat positions/uv/regions arrays、Map face groups、tri/quad index append，finish 壓成 Float32Array/Uint32Array 並檢查 positions/UV finite。face group 依第一個 vertex 的 region，該 invariant 由 generator 保證。
- `couture-cut.js::cutCouture` 是 procedural generator，不積分物理 state。它將 sunveil/suntunic panel、cord、ornament、sheet ranges、bindings、occlusion、dye channels 寫入 builder；cord 以 transported local normal/binormal 建 round thread cross-section。sunveil 有 open rectangular scarf grid、wrap mobility、dye/brocade/underturn，train/chiffon 共用 suspended grid；suntunic 以 rest-body triangle clipping 建 torso/sleeve skin binding，再生成 belt/overskirt/pleat。
- `pattern-fit.js` 提供 `waistHeight`、`sections`、`arrangement`、`attachAnchors`、`updateAnchors`。sections 建 posed-body 水平切面兩側 monotone envelopes 並按 arc length resample；arrangement 將 2D pattern coordinates 透過 body sections、piecewise width、ease/length/offset 映至 3D；anchors 以 body BVH closest triangle、barycentric weights 和 local triangle basis 追蹤 animated skin。它是 pattern placement/attachment，不是 cloth integration。袖片、trouser、seated-pleat helpers 尚未在本批讀完。

**三種 sheet algorithm 不可合併。**

| Path | State / discretization | Primitive operations | Boundary still open |
|---|---|---|---|
| regular `clothSheet` | coarse grid `(closed?cols:cols+1) × (rows+1)`；Float32 p/prev/base/target/delta；source-index/corner-weight transfer | structural/shear/diagonal/two-edge links；guided Verlet-like integration；3 次 alternating constraint sweep；gravity、spring-to-target、allowance clamp、body closest-contact；bilinear displacement transfer | remaining garment variants, parameter provenance, stability/precision oracle and render/material effects |
| `suspendedSheet` | independent per-sheet Float32 state；seam row fixed；grid interpolation plus trim residual | Verlet-like motion、structural/tension-only spans、material-frame bending、vertex-face and edge-edge self-contact、body/layer frictional collision、patch-grip transfer、sleep hysteresis | degenerate topology/hash capacity bounds, self-contact oracle, layer ordering and cancellation lifecycle |
| `shawlSolve` | 64 sectors × 48 rows cylindrical `(angle, y-slope·r, r)` field；14 mm cell step；shared slide state | flat-UV rest links; body/underlayer support; tension-only forces; gravity projected along slide direction; friction/damping; constrained slide; separate wrap inertia | numerical conditioning/seam continuity, support cache invalidation, independent wrap oracle |

1. `clothSheet` 依 `s.wrap` 分流至 `shawlSolve`；否則建立 coarse particle net、source mapping、link types/rest lengths 和 four-corner weights。hanging/train/chiffon 再進 `suspendedSheet`；一般 sheet 使用 local closure 的 p/prev/base/target/delta。普通 path 在未 ready 或 `dt` 不在 `(0,0.15]` 時 reset，使用 20 個 1/60 s substeps；一般步數為 `ceil(dt*60)`，每步三次 alternating constraint sweep。cut source coordinates 建 rest lengths 時乘 `0.001*scale` 轉為 metres；scale 是 avatar size ratio。它不是 finite-element continuum solver。
2. `suspendedSheet` 額外建跨多個 grid cells 的 material bending arcs、長跨度 tension links、patch-grab 和 fold crossing。固定 seam row 不參與 movable update；loaded 狀態增加 constraint passes。outward panel 可使用 `supportField`，否則對 outward layers 建 `layerTree`。其 `foldContact` 同時處理 vertex-to-triangle 與 edge-to-edge segment crossing，並依 previous positions 判斷 original contact side。
3. `supportField(direction)` 將 body/layers 投影到 local support frame 的 176×200 grid，pitch=0.008 m；以 6×6 footprint maximum depth 合成 unilateral support surface，再施加 open-edge slope limit。`fit` 依 pose/buffer snapshots exact-change reuse；`resolve` bilinear 取樣高度、centered finite differences 算 normal，做 unilateral separation 並修正 previous-position 的 tangential friction。這與 `cloth-contact.js` BVH closest-triangle projection 不同。
4. `clothBending` 從 rest source samples 擬合 overlapping patch 的 rotating material frame，將 local samples 轉入 frame coordinates；projection 時依當前 patch frame 重建位置，重疊區以 count 平均後乘 strength 回寫。這是 material-frame curvature preservation，不是 world-space smoothing。
5. `foldContact` 使用固定大小 hash arrays (`first[8192]`、edge bucket `heads[16384]`) 建 candidate lists。face test 計算 triangle normal、barycentric coordinates、original-side sign；optional edgePairs 用 segment closest points 處理 vertex 未穿面的 edge crossing。固定容量、hash collision 密度、degenerate triangles/segments 和 worst-case candidate count 均須先建立 native bounds。
6. `shawlSolve` 的 tension-link rest length 取 flat UV distance，不是初始 draped 3D distance；shared grid 使相鄰 folds 沿共同方向移動，以 body/underlayers 建 cylindrical support/contact maps，算內側接觸限制，再將 gravity、link tension、friction/damping 投影至 slide DOF。之後呼叫 `wrapInertia`，其 state 使用約 33 mm spatial cells、每點八個 cell corners 的 interpolation weights、neighbor connections、damped dynamics 與 patch-distributed grip/pins。這是另一層三維 displacement field，不能與 radial slide field 合併成單一 scalar。
7. `cloth-contact.js::layerTree/bodyColliders` 是外部 shared triangle BVH；ordinary sheet 用 body closest query，suspended sheet 可透過 layerTree 查 underlayers；該 BVH data structure/closest/sweep semantics 已在本節前面的 Clothing owner 記錄，不重複。Toe contact/refinement 也引用 layerTree，故它是 Clothing/Extremities 共用 geometry primitive。

**Test-source evidence。** 本批完整讀取三個 pinned test files，共 10 tests：`cloth-sheet.test.mjs` 的 5 tests 涵蓋 gravity/marker transfer、seek reset、grip/pin/release、supportField snapshot、in-place BVH refit；`couture.test.mjs` 的 4 tests 涵蓋 scarf grid topology/UV、preview continuous color、wrap support response、train/chiffon shared sewn edge；`panel-seams.test.mjs` 的 1 test 涵蓋 seam settlement、independent region UVs 和 geometry group/index。它們是 synthetic regression contracts；本輪未執行，不能標示 PASS，也不是完整 numerical oracle。

**Pinned source reads / blob SHA。**

| Source | Blob SHA | Lines |
|---|---|---:|
| `src/clothing/definitions.js` | `09ceaa1d341e31bc54d2882825b30c502e21364b` | 137 |
| `src/clothing/couture.js` | `5a2e83c82e1cf66f8fce2b30475ae423e31539a2` | 311 |
| `src/clothing/jacket-builder.js` | `f64b8544aa32e3034d4b9c4f320d64561e67c22d` | 60 |
| `src/clothing/cloth-sheet.js` | `09b2b08a9dc9c372b3e3e9fc02785563f10c9c49` | 147 |
| `src/clothing/couture-cut.js` | `254f40bd6b55928d73afff763a5af33fd437dd01` | 505 |
| `src/clothing/suspended-sheet.js` | `0a750d6d73102d15aea529fae8e85d9ba3ace0f4` | 245 |
| `src/clothing/shawl-solve.js` | `c2c75b36ed96120d94ec4e622ba381aa60ababd8` | 259 |
| `src/clothing/support-field.js` | `e66c83d457df84391161de6ad1dc5fe454ea0d57` | 113 |
| `src/clothing/pattern-fit.js` | `64fa20275ca744a1adece22d96a8c7824196a431` | 267 |
| `src/clothing/cloth-bending.js` | `2aa94a0c0f1977f620d6de78eff91632e0350c3f` | 60 |
| `src/clothing/fold-contact.js` | `e556752418660172d181f9861d4b29d05a7798ef` | 128 |
| `src/clothing/wrap-inertia.js` | `ec0102a94a71b9c10589a473d11c0d67bc2c790d` | 166 |
| `tests/clothing/cloth-sheet.test.mjs` | `3719148f20d20c1975f6690b1feaf6d610df8fa1` | 125 |
| `tests/clothing/couture.test.mjs` | `826baaff9d078c68c884278c8c6ef2bffd30b160` | 156 |
| `tests/clothing/panel-seams.test.mjs` | `ec75ac59cdafc89985853c6163b1f2ed14470f5b` | 27 |

[definitions](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/definitions.js) · [couture](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/couture.js) · [jacket-builder](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/jacket-builder.js) · [cloth-sheet](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-sheet.js) · [couture-cut](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/couture-cut.js) · [suspended-sheet](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/suspended-sheet.js) · [shawl-solve](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/shawl-solve.js) · [support-field](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/support-field.js) · [pattern-fit](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern-fit.js) · [cloth-bending](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-bending.js) · [fold-contact](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/fold-contact.js) · [wrap-inertia](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/wrap-inertia.js) · [cloth-sheet tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/clothing/cloth-sheet.test.mjs) · [couture tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/clothing/couture.test.mjs) · [panel seam tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/clothing/panel-seams.test.mjs).

**本批結論仍為 selected source trace。** Couture generator/runtime ownership 與三種 sheet solvers 已拆到 local state/data fields/numerical operations；skirt/tailored/loose/fitted/NeDO workflows、material/shader/renderer pass、wardrobe serialization and library readers/writers、workspace worker cancellation、pattern sleeve/trouser/seated dependencies、physical edge oracles、precision stability and independent references remain open。Clothing stays **INITIAL SAMPLE**; global §8 remains **CLOSED**.

### 16.2.2 Loose pattern runtime、motion preview 與 NeDO 底層路徑

查核基準仍為 Humanoit 1.4.0，commit b802c2a8429c640fa871c23e3491e76a5778f9f4。本節把 16.2.1 的 Couture path 與另一條 pattern/loose path 分開；兩者共用 factory/部分幾何 helper，但 state owner、solver 和 backend 並不相同。

**Pinned Humanoit source reads。** 下列八個 blobs 均完整讀取，並與 inventory 中的 exact blob SHA/size 核對。preview-worker、layers/definitions、Companion native bridge、cloth-bake service 與 Python backend 是既有已讀依賴，不重複列為本批新增 inventory rows。

| Source | Blob SHA | Lines |
|---|---|---:|
| src/clothing/loose.js | 1a5eb55a0b0001015dab76c54a0e828b41587b12 | 329 |
| src/clothing/loose-surface.js | 87c3c7ff8acf55477734f6e2b3671de881cd19e8 | 194 |
| src/motion/preview-cloth.js | 17e47331032493636972a4f78c6a9979358ed626 | 81 |
| src/clothing/nedo.js | 7bb1ad04eeb25b2a49197e337128fcf8fceeb411 | 146 |
| src/clothing/bake-request.js | c69e0dcf223cf198e0b91cde8a4cee414fe7d566 | 50 |
| src/clothing/cloth-host.js | 29a08befbd88287dcac7b740fbc87b2e51c2b4df | 64 |
| tests/clothing/loose.test.mjs | 635b425e15e9bd22f49ee4e33619a0eec4081bed | 279 |
| tests/motion/preview-garments.test.mjs | 6599365b49548a01301b8d42390c5e4c4ecff622 | 169 |

**Factory 與 closure state。**

- definitions.js::surfaceFamily 對 pattern-backed non-Couture item 選 loose family；layers.js::createLayer 再 dispatch 至 createLoose。createLoose 不是 class instance，而是持有多個 mutable local 的 closure，最後回傳方法/getter facade。去物件化時應把隱藏 state 分成 PatternDesign、PatternLayout、RestFit、AuthoritativeCloth、Pin/HeldInteraction、PoseSnapshot、DrapeCacheKey、RenderResources 和 Lifecycle 等明確 records；不能只把 façade methods 改成 C functions 就算完成。
- module-level WeakMap 以 body object identity cache collision-pose snapshot，並以 positions element comparison 判斷 version 是否增加；dynamicPreview 使用 ephemeral version 0。這不是 garment saved state，也不是 per-layer solver history。
- createLoose 的 rebuild/update path 依 shape/fit/cut/drape key、pose version、pins/held state 和 cache validity 決定重建或重用。bakeInput().valid() 是 stale-result fence：disposed、item/key 改變、held/pin 集合變更或 rotation 超過 epsilon 時，舊結果不得套回目前 garment。這個 guard 是 concurrency correctness contract，不是 UI convenience。
- pick/pull/pin/release/repair/reset/dispose 共用同一 closure state；若改成 flat data，pointer capture、local/world transform、pin identity、reset invalidation 與 disposal 必須由 caller-owned records 明確傳遞。

**Authoritative simulation mesh 與 display mesh 分離。**

- patternSurface 以 pattern layout 建立 coarse particle positions 的 copy、indices、pinned mask、rest/strain/damage/contact 等 solver-side arrays。它是 NeDO 的 simulation input，不是 Three.js render mesh。
- loose-surface.js::displayMesh 用 WeakMap 按 cloth object cache 顯示資料；coarse triangle 進一步 subdivision，splitFolds 對 crease 邊做 corner-fan split，使摺線兩側 normals 可獨立。輸出 positions/UV/grain/strain/damage/contact/edge-distance 等 render attributes。
- display.sync() 將 authoritative cloth fields sample 到 subdivided display vertices，並可執行 body/inner-layer clearance。clearBody、clearInnerLayers、clearCreases 修正的是 display buffer；這些 display projection 不可回寫到 solver cloth positions，否則會把渲染細分與避面修飾污染成物理 state。
- loose.js::surface 再把 display arrays 包成 BufferGeometry、material groups、trim lines 與 Mesh；sync 更新 normals、attribute dirty flags 和 bounds；dispose 釋放 geometry/material。這一層是 renderer/resource owner，不是 solver。

**Live loose 與 motion preview 是兩條 orchestration path。**

- Live path：createLayer → createLoose → meshPattern/patternSurface → displayMesh。update 會 refit anchors/rest、讀取或失效 drape cache、處理 pin/held/waist contact、建 body collider、量 strain/contact，再同步 display。dynamicPreview 中會複製粒子 positions 供 bake，避免 render subdivision 進入 solver。
- Motion path：preview-worker → previewCloth。它對一組 sample poses 建 pattern parts，將各 sample 原始 garment attachment buffers 分開保存，再以單一多 sample packet 送入 garmentInput/solveGarments；solver 回來後更新 authoritative cloth，測量 strain、同步 display，再把 display attributes 寫入 preview sample buffers。後續 bake 不應從顯示用細分 mesh 反向建立 raw attachment。
- preview worker 將時間區間切成最多六個 section，使用 warm/overlap sample，完成後 join；相同 preview key 由 navigator.locks 序列化。worker termination 能中止 worker，但目前讀到的 message protocol 沒有獨立 cooperative cancel command；真正 bake request 另有 AbortSignal。完整 reload/tab race、晚到結果和 worker/service teardown 尚未閉合。

**NeDO packet 與 process boundary。**

- garmentInput 先 weld pattern parts，生成 index remap、pose patterns、edge elastic、gather folds、pleats、hem coverage；再把 positions、faces、pins、body frames/body faces、fabric、fold/tack constraints 打包為 JSON/base64 Float32 arrays。Material mapping 會將 weight/hem 映至 mass scale、bend 映至 hinge stiffness、warp/weft/shear 映至 stretch scale，並將 damping 縮放後送入 backend。這是 adapter/schema conversion，不應與 solver 混在同一個 C API。
- solveGarments 呼叫 requestBake，回來後驗證 backend 名稱、result length 與 finite values；read(part,key,out) 依 weld map gather 每個原始 pattern part 的輸出。settlePattern 是單姿態 fit adapter，和 live/dynamic multi-sample solve 的 caller policy 不同。
- bake-request.js 負責 JSON/NDJSON transport、progress stream decoding、rebuild no-cache、AbortSignal 傳遞與 cachedSolve handoff；cloth-host.js 負責 localhost/Companion capability 選擇和偏好保存。二者均非 physics kernel。
- services/cloth-bake.mjs 是 process owner：local host/origin checks、request size limits、garment/cloth separate serial lanes、in-memory bounded cache、timeout/abort/child termination、progress output。companion/native.mjs 選擇 runtime Python 與 command。/api/clothing/nedo/garment 與 /api/clothing/bake 是不同 endpoint/lane，不能視作一個通用 cloth service。

**Sewn-pattern solver 的底層計算。**

- scripts/cloth-bake/garment.py 固定 HZ=300、ITERATIONS=5；只接受 count=1 靜態 fit 或 count=50（五秒、10 Hz）動態序列。它驗證 base64 Float32 coordinates、mesh/pin indices、fabric 與 fold/tack constraints，限制 garment 40,000 vertices、body 100,000 vertices。
- 靜態 fit 最多 600 steps；每 30 steps 計算 free vertices 位移的 95th percentile，連續三個 100 ms windows 低於 3 mm 即可停止，且至少運行 150 steps；否則保留較安靜的 late frame。動態 fit 先 settle 60 steps，連續跨 sample 邊界推進，再以 3 samples overlap crossfade loop seam。
- garment.py::metal 使用 MLX/Metal 的 MetalSolver 與 GarmentOptimizer，網路 layers 轉 FP16；pleat_gradient 另編譯 analytic Metal kernel，以 per-vertex incident list 累積 signed dihedral fold 與 tack-length spring gradient。這不是 Warp CPU path 的同一個 kernel。
- Portable path garment_portable.py::Solver 以 Warp arrays/kernels 儲存 faces/edges/hinges/mass/material、BVH candidate pairs、body mesh、projection buffers、gradient/displacement 和 optimizer history。Pairs.detect 為 vertex-triangle 和 edge-edge primitive 建 AABB/BVH，refit 後輸出候選 pair；capacity 不足時 doubling，最高 2,097,152 pairs。advance 先建 moving-body planes，再做 contact projection；每個 iteration 執行 inertia/gravity/body contact、stretch/bend、VT/EE self-contact/friction、pleat gradient、learned network update，最後再次 project。
- 下沉至 NeDO-Metal pinned source eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2：forces.py 包含 Neo-Hookean membrane stretch、signed dihedral bend、cubic contact potential、smoothed tangential friction、VT/EE narrow-phase gradient；truncate.py 根據 VT/EE separating planes 算每點可接受 displacement fraction，再投影 candidate，必要時 refresh contacts；broadphase.py 建 moving-body contact plane；scene.py::rest_geometry 從 rest triangles 建 inverse material matrix、area、mass、unique edges、hinges 與 hinge weights；metal_solver.py 把 contact search、resident DAT、force evaluation、optimizer inference 和 projection 串成 iteration。
- Optional CUDA path garment_cuda.py 只在 HUMANOIT_CUDA_GRAPH=1 且依賴可載入時採用 CUDA graph/PyTorch network；不能把它等同 Warp CPU + native C network 或 Apple MLX/Metal path。Portable Solver 本身要求 _nedo_blender_native 可取得 CPU network backend；native network wrapper 在特定 unsupported/error 情況可回退 NumPy forward，但缺少 native module 時此 pattern solver 初始化會失敗，不能籠統宣稱完全無 native dependency。

**NeDO native boundary 與 provenance。**

- Humanoit setup.sh 固定 Ni-zav/nedo-blender@50feb2ca5fa6e9c20010ca0a78c32f7b3c757720 與 eDeveloperOZ/NeDO-Metal@6322482fb651c9f0c5016c982587b8d3acc442a2，不是追隨其 floating main。NeDO-Blender tree 的 root license 與 nedo_core.c 標示 GPL-3.0-or-later；nedo_core.c 有 Apple GCD/Accelerate、Windows Threadpool/SRWLOCK、Unix pthread worker paths，並含 AVX2/FMA x64 paths。此 native translation unit 尚未完整逐函式 audit。
- 對目前 loose pattern portable path，garment_portable.Solver 的 step 明確呼叫 native.network_forward 作 learned optimizer；Warp 執行主要 cloth force/contact/DAT kernels。NeDO-Blender 的其他 C99 physics APIs 是不同 consumer 路徑，特別是另一條 tailored /api/clothing/bake → solve.py → NedoSolver，尚待完整讀完 solve.py/callers，不能假設 loose path 已使用全部 C99 kernels。
- NeDO-Metal root LICENSE 為 Apache-2.0；NOTICE 追溯 NeDO research/weights、Newton DAT、NVIDIA Warp body query、Apple MLX Metal kernel 等 upstream provenance，並含 Apple MIT notice。這些授權與 attribution 必須在任何重用前做獨立 rights review；本輪沒有複製 upstream code，也不把 GPL integration code列為可直接移植來源。

**Tests 與目前缺口。**

- tests/clothing/loose.test.mjs 有 9 cases，覆蓋 template/design isolation、trim/picking、pull/pin/reset、pose refit、waist wake/contact、layers clearance 和 pleat shading；tests/motion/preview-garments.test.mjs 有 8 cases，覆蓋 preview/cache identity、attachment reuse、rebuild、malformed result、stale drape invalidation、private first-fit 和 portrait edits。這 17 cases 已讀，沒有執行。
- 尚未閉合：完整 createLayer indirect caller/UI pointer lifecycle；pattern sleeve/trouser/seated dependencies；solve-cache.js/drape serialization cache writer-reader；完整 worker cancellation/reload/late-result/service failure graph；solve.py tailored route 與完整 NeDO C99 call map；garment_portable 所依賴的 NeDO-Metal separators.py、resident DAT、Metal search/force subpaths；所有 scalar/SIMD/native-vs-NumPy parity 和 independent numeric oracles；materials/shaders/render stages、wardrobe persistence/migrations、GLB/project/library readers/writers、asset/license decisions。
- 本節僅是選定 loose/pattern/preview/backend trace，不代表 Clothing complete 或 NeDO dependency closure。Clothing 維持 **INITIAL SAMPLE**；global §8 readiness gate 維持 **CLOSED**。

Source links (all Humanoit links use pin b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [loose.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/loose.js) · [loose-surface.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/loose-surface.js) · [preview-cloth.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/motion/preview-cloth.js)
- [nedo.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/nedo.js) · [bake-request.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/bake-request.js) · [cloth-host.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-host.js)
- [loose tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/clothing/loose.test.mjs) · [preview garment tests](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/motion/preview-garments.test.mjs)
- [Humanoit garment solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/cloth-bake/garment.py) · [portable solver](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/scripts/cloth-bake/garment_portable.py) · [process service](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/services/cloth-bake.mjs) · [native runtime selector](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/companion/native.mjs)
- [NeDO-Blender pinned source](https://github.com/Ni-zav/nedo-blender/tree/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720) · [NeDO-Metal pinned source](https://github.com/eDeveloperOZ/NeDO-Metal/tree/6322482fb651c9f0c5016c982587b8d3acc442a2)

### 16.2.3 Tailored fitting / drape：從 workspace closure 下沉至 NeDO、C++ BVH 與 native C primitives

查核基準：Humanoit 1.4.0，commit b802c2a8429c640fa871c23e3491e76a5778f9f4。本節補足 §16.2.2 尚未讀完的 /api/clothing/bake tailored solve path。它與 /api/clothing/nedo/garment sewn-pattern solver 是不同 route、不同 process command、不同 Python entry point；不得將兩條路徑的 backend、時間步長、cache 或 kernel 混為一談。

#### 16.2.3.1 Route 與 caller graph

已核對的主要路徑：

- clothing editor / project action → clothingWorkspace → createLayer / createTailored
- restQueue 或 bakeProjectDrape → instance.bakeInput() 輸入快照 → solveStill()
- 非 pattern garment → solveDrape() → /api/clothing/bake
- pattern garment → settlePattern() → /api/clothing/nedo/garment（另一條路徑）
- services/cloth-bake.mjs → Companion native command builder → Python venv → scripts/cloth-bake/solve.py
- solve.py → TailoredSolver(NedoSolver) → Body BVH（body.py → body.cpp）與 nedo_sim solver/native extension
- solver displacement → transfer 回高解析 render mesh → collision/fold validation → drape snapshot / project writeback

workspace 負責 layer identity、gesture、publication/busy 狀態、queue、project write 與 render lifecycle；它不是物理核心。createTailored 是 closure factory，不是 class。它保存 cut/geometry、rest/reference pose、skin binding、drape offsets、pins、drag、strain、contact samples、preview buffers、worker identity、支持層與 dirty/disposed state。公開 group/update/pick/pull/pin/reset/dispose 介面遮蔽了多個不同生命週期，native 設計不應把它們合併為單一 garment object。

restQueue 是有狀態的 async scheduler：只允許一個 active solve，約每 350 ms 排程一次；busy 時以約 40 ms 間隔等待 editor idle，執行中約每 100 ms 檢查 snapshot 是否仍有效。切換 layer、pose、drape、pins、drag 或相關設定會使舊結果失效；worker / solve promise 回來後再以 instance identity 與 snapshot validity fence 阻止 stale result 寫回。顯式 bakeProjectDrape 還會檢查 project state、pose、pending/motion 狀態、layer visibility/membership 和 snapshot，成功後才更新 project、重設 layer 並 flush recovery。這些 race/cancel/error/late-result 行為是產品語義，不是可省略的 UI 包裝。

process boundary 也必須分開：services/cloth-bake.mjs 有獨立 garment/cloth serial lanes；companion/native.mjs 的 command builder 以 backend 參數是否存在選擇 garment.py 或 solve.py。/api/clothing/bake 走 solve.py；/api/clothing/nedo/garment 走 garment.py。服務端執行 local-host/origin、request-size、timeout/abort/child termination、stdout/progress parsing 等控制，不執行 solver equations。

#### 16.2.3.2 createTailored 的 closure 與 data ownership

createTailored 的 façade 背後應拆成下列彼此獨立的 plain-data responsibilities：

| 現有狀態／行為 | 去物件化後的資料與函式責任 | 邊界 |
|---|---|---|
| garment item / cut / geometry / regions | cut descriptor、panel topology、material region table、render mesh handles | geometry generation 與 renderer resource ownership 分開 |
| rest/ref/body pose | rest positions、reference pose、pose key、body surface view | immutable source pose 與 per-frame posed arrays 分開 |
| bind/follow closures | bind lattice、triangle IDs、barycentric weights、joint IDs/quaternions、lookup scratch | 不把 Three Vector3/Quaternion 當 canonical data |
| drape/base/original/delta | authoritative displacement snapshot、base pose identity、rotation signature | display preview 不得成為 persisted solver truth |
| pin/drag/pull/strain | pin bitset/index array、drag command、pull kernel parameters、strain buffer | user interaction state 不與 cloth state 混合 |
| contact/support/collider | contact sample table、support layer references、BVH handles/cache keys | cache owner、invalidator、query scratch/result 明確分離 |
| restQueue / Worker | job ID、generation、cancel flag、input snapshot、output buffers、completion/error state | 不以 closure identity 作為唯一 native contract |
| group/material/mesh/dispose | renderer-owned handles、owner thread、explicit release order | worker 不得操作 D3D immediate context |

這個結構並非要求把每個 object mechanically 改成 C struct；要先辨明哪些欄位是持久資料、哪些是可重算派生量、哪些是短命 scratch、哪些是 resource handle。舊 closure 的 mutable state 不能在未標明 owner/lifetime 前跨 worker 或跨 frame 共享。

#### 16.2.3.3 Front-end fitting 與 display geometry

tailored-bind.js 的 bind 不是一般 linear blend skinning。它以約 0.022 的 body-space lattice stride 對 garment vertex 建索引，查詢 lattice cell 的八個 corners；每個 corner 以 body BVH nearest-triangle query 記錄 triangle IDs、barycentric weights、dominant joint/reference quaternion 和 surface offset。follow.interpolate 對八個 lattice samples 做 trilinear interpolation；follow.bind / follow.surface / follow.drape 分別處理 posed-surface 跟隨、skin surface 對應和以 joint-relative quaternion 旋轉 baked displacement。這是一種稀疏近似 bind lattice，並非每個 garment vertex 直接存四個 skin weights 的通用骨架綁定。Three quaternion arithmetic 仍是 framework dependency，需要以鎖定版本的實際實作核對運算順序與 degenerate cases。

stretch-fit.js 的 cutPanels 將 garment design 轉成 body/region geometry 與 per-region occlusion arrays。project() 對每個 garment vertex 做 closest surface query；一般 nearest query 有約 0.032 的捕獲半徑，clearance 預設 0.002，命中後依 nearest triangle normal 做 separation，深度過大時另走 foldClearance。foldClearance 會以局部鄰域權重平滑 contact normal/depth，最多再做三輪 closest-push。這些是 fitted/display geometry 的 body-clearance kernel，不等於 NeDO cloth self-contact 或 DAT。

stretch-worker.js 是單訊息 Worker adapter：接收輸入、呼叫 refitStretch、transfer typed-array outputs；owner 以 Worker identity 判定結果是否仍屬當前 job，並 terminate 舊 worker。worker 本身沒有完整 job protocol、version/cancel state 或獨立錯誤 schema；onerror/messageerror 時回退同步路徑。這項行為應在 native job contract 另行表示。

leg-bind.js 對裙／褲／上衣依幾何座標量化和 DSU 邊連通分割左右腿，再建立兩套獨立 bind，於 split 附近用約 0.04 的 vertical blend width 平滑交接。它不是單純的一次全身 bind。night.js 是 design registry/adapter；pullover-contact.js 從 region groups 抽取 lower-garment support triangles；二者不構成新的 physics solver。

#### 16.2.3.4 Python tailored solve：低解析 pattern proxy 到 render mesh transfer

solve.py 使用 metres、Y-up 座標。輸入由 JSON/stdin 讀取，solver 在低解析 garment proxy 上求解，再把 displacement transfer 回原始較高解析 garment mesh。主要 stages：

1. 檢查 garment regions、面索引、positions、pins、fabric 與 fold/tack parameters；按 garment type 建 panel proxy。
2. panel/station sampling 依約 0.022 的 arc-length 間距抽樣；bodice/sleeve 透過 resampling、region table 和 seam correspondence 形成低解析 cloth mesh。
3. 對近鄰 seam samples 建 weld graph；用 connected components 得到 weld groups，移除退化 triangles，建立 neckline constraints。
4. 建 Body collider 與 NedoSolver；material settings 轉成 density/stretch/shear/bend/friction/damping 等 solver parameters。
5. TailoredSolver.compute_gradient 先呼叫 NedoSolver.compute_gradient，再加上回復至 source cut 的 anchor/restoring term，以及 neckline stitch/tack constraints；它不是獨立重寫整個基礎力學。
6. 以 dt=1/120、每個 substep 最多六次 learned-optimizer iteration 推進；jacket settle 約 36 steps，sweater/knit 約 90 steps。每步先查 body closest/gap，再送入 SimControl 與 solver；之後對低於 margin 的未固定點做 clearance correction，並校正 velocity。
7. transfer_weights 用 scipy cKDTree 為高解析 vertices 找最多 24 個 proxy neighbours，以 compact radial kernel 權重正規化；transfer 再用這些 weights 把 proxy displacement gather 回 render mesh。
8. finish 階段恢復 pins、修正 body penetration，必要時分離 folded geometry，並對輸出做 finite / crossing / clearance validation。

這些 stages 不能與 Humanoit sewn-pattern route 的 1/300 s、Warp/MLX 路徑合併。時間步長、mesh representation、optimizer、contact 與資料入口都不同。

#### 16.2.3.5 Body collision：Python object 下沉到 C++17 BVH primitive

body.py 的 Body object 是 Python ownership wrapper：它驗證 mesh buffer、建立 native handle、refit、closest、crossings，最後 release。底層 body.cpp 是獨立 C++17 implementation，不是 Blender/Three.js BVH adapter：

- V/Box/Shape 是固定 3D scalar records；primitive operations 是 dot/cross/normalize、AABB overlap/distance、triangle closest point（Voronoi-region cases）和 segment-triangle intersection。
- BVH 以最長 bounds axis median split，leaf 最多六個 primitives；refit 自底向上更新 bounds。
- closest query 以 AABB lower bound 做 branch-and-bound，triangle query 回傳 closest point/face/normal/gap；inside/outside 另以 parity rays 作修正。
- crossings 以 segment/triangle hits 判斷 garment-body intersection；normal smoothing 以 weld groups 聚合。
- 大型 query 使用 Apple GCD 分塊；這是上游平台分支，不等於 Numanoit Win32 thread-pool design。

C++ source 以 C ABI 暴露 create/release/refit/smooth/closest/hits；Python 透過 ctypes 取得 pointer。此層已讀取 body.cpp 全檔，但尚未完成所有 Python ctypes failure/lifetime/Windows compiler branches 的獨立驗證。C++17 也不是可直接併入 Numanoit C11 的 source；需保留演算法契約並重新驗證整數範圍、浮點精度、stack bounds、allocation failure 與 thread ownership。

#### 16.2.3.6 NeDO：從 solver class 到 flat model、NumPy reference 與 C99 kernels

Humanoit setup 固定 NeDO-Blender commit 50feb2ca5fa6e9c20010ca0a78c32f7b3c757720；其 Python package 提供 NedoSolver / LearnedOptimizer，並透過 optional _nedo_blender_native extension 呼叫 C99 implementation。對這個 tailored caller，已讀到的底層資料不是 opaque Cloth object，而是 ClothModel flat arrays：

| Buffer | Shape / representation | 用途 |
|---|---|---|
| rest | N×3 float32 | rest positions |
| faces | F×3 int32 | triangle indices |
| edges | E×2 int32 | unique undirected edges |
| bending_indices | H×4 int32 | opposite vertices + shared hinge edge |
| hinge_length | H float32 | rest hinge edge length |
| dm_inverse | F×2×2 float32 | per-triangle inverse rest material matrix |
| face_area / vertex_area | F / N float32 | area-based material/mass terms |
| rest_edge_length | E float32 | stretch reference |
| pinned | N bool | fixed vertices |
| vt_filter / ee_filter | sorted int64 keys | topological self-contact exclusions |
| stitch_indices / stitch_ratios | S×3 int32 / S float32 | compliant sewing constraints |

build_cloth_model 先正規化 contiguous dtypes，再可選擇 10-bit-per-axis Morton vertex/face ordering；之後從每個 triangle 建局部 2D orthonormal basis、Dm inverse、area，累積每 vertex area；由 topology 建 unique edges、相鄰 faces、hinges、hinge length；最後建 vertex/face 與 edge/edge exclusion keys，並附加 stitch-aware DSU filters。compute_dihedral_angles 以 double intermediate、cross products 和 atan2 取得 signed hinge angle。這些是可獨立表示的數值前處理，不需要長期持有 ClothModel instance 才能理解。

NedoSolver.step 的一般 cloth path（本 tailored caller 未啟用 joint-body DAT）可展成：
- predict：由當前 positions/velocity、inertia、gravity/control 形成 candidate；
- detect/reuse contact snapshot：建立 VT/EE self-contact pairs；
- initial DAT projection：在初始 candidate 上最多 refresh 八輪；
- learned iterations：compute_gradient → graph network forward → apply update → pins/body-contact projection → DAT projection；需要時 refresh contact snapshot；
- history update：保存實際「投影後」的 update，而不是未投影 network proposal；
- velocity update：velocity=(candidate-old_position)/dt，提交 positions/frame。

compute_gradient 包含 inertia/gravity/wind/body contact、stretch/bend、stitch/attachment 與 self-contact；TailoredSolver 只在其上加 tailored anchor/restoring 與 neckline stitch terms。

Collision reference functions 將 broad phase 和 narrow phase 分開。NumPy detect_self_contacts_numpy 用 spatial hash 尋找 vertex-triangle（VT）及 edge-edge（EE）candidate，對 oversized AABB 使用 fallback，再以 sorted topology filters 排除鄰近拓樸對。cloth_contact_gradient_numpy 對 VT 使用 triangle closest point/barycentric weights；對 EE 使用 segment-segment closest parameters；penalty load 與 penetration² 成正比，normal force 分配至參與頂點，friction 取相對位移的 tangential component 並作小速度平滑。DAT 則對 VT/EE candidate 建 separating axis，選可認證的正 gap，按雙方接近速度分配 separating plane，求每 vertex 沿 proposed motion 可走的 fraction，最後加上相對 contact snapshot reference 的保守 sphere budget；若接近 budget 邊界則要求 refresh。

C99 native translation unit nedo_core.c 提供相應的 nedo_vertex_grad、nedo_cloth_elasticity_grad_ex、nedo_detect_self_contacts、nedo_cloth_contact_grad、nedo_dat_project、nedo_network_forward_dn 等 interfaces。已讀 selected function ranges：native broad phase 以 Morton code + BVH 查詢 VT/EE；DAT 以 expanded AABB、scalar separating-plane tests、per-vertex fraction 與 conservative budget 截斷位移；network forward 將九個 features、CSR neighbour means、normalization、MLP/residual graph blocks、direction/scale heads 展開為 tensor loops / SGEMM。Python native_bridge 將 contiguous arrays 傳入 extension；CPython module wrapper 建立 buffer views，部分 calls 會 release GIL。C kernel 內有 scratch locks 與 platform worker-pool branches。

這還不是 NeDO 全套 C source audit：本節只記錄 tailored consumer 實際所依賴的 selected interfaces/ranges；nedo_core.c 其他 functions、build/link flags、all failure paths、scalar/SIMD parity、NumPy-vs-C oracle 和 concurrency proof 尚未完整閉合。不得把「存在 C99 backend」理解成其所有行為已被本專案驗證。

#### 16.2.3.7 Optional Metal optimizer、pullover motion 與 drape serialization

Apple Silicon optional AppleOptimizer 將 learned update 移交 MLX/Metal，但仍以 NeDO native adapter 保留 CPU-side contact / physics queries。它把 graph/pinned arrays 傳至 MLX、載入 safetensors weights、compile predict update；因此它是 hybrid optimizer backend，不是完整 Metal cloth solver，也不能推論 GPU contact / DAT 已覆蓋。

knit_motion.py 將 50 個 10 Hz body/cut samples 解碼、以 120 Hz solver substeps 推進；先作 90-step settle，再每個 sample interval 推進 12 substeps，並以 5 samples overlap 處理 loop seam。pullover.py 用 sample index 對應 sewn edges，不用單純 spatial weld，以免袖子與身片在空間接近時誤縫。Pullover pattern 把 panel grids、material zones、grip、faces 和 seam-connected components 攤為 arrays。swept_folds 以 moving triangle normal 的 Bernstein control signs 預選可能翻面的 cells；preserve_faces / preserve_motion 對 seam-connected vertices 做 bounded correction，單次修正尺度約 0.0007 m。Supports 將 wearer 和至多八個下層 garment layers 作 one-way collision；為了跨越 pleat ridge 的窄縫，使用約 6 mm rolling contact patch，再在各 frame 驗證 crossings / gap。這是 pullover motion 的專用附加層，不代表所有 fitted garments 都走同一演算法。

drape.js 的 project-facing cache 使用 Int16 displacement packing：位置差以 100,000 倍取整，精度約 0.01 mm，另有 Base64 transport。這是 Humanoit legacy persistence/cache 方案，受 Numanoit binary-only / no-compression / no-quantization-for-size 規則限制；不得複製為 Numanoit project/cache representation。Numanoit 應另定無損且可版本化的 authoritative state schema，或證明該 cache 可從其他 state 重算而完全移除。

#### 16.2.3.8 Tests、dependency rights 與未閉合事項

已完整讀取 tests/clothing/tailored.test.mjs；它檢查 legacy sweater schema migration、jacket/sweater follow/bend、pin/pull/reset/dispose、finite positions/indices/material regions、pose change/revert 和 project round-trip fields。它是 Humanoit 自己的 regression source，不是獨立物理 oracle。本輪沒有執行此 test，也沒有執行 build、Python probe、solver、GPU readback 或 numerical parity。

| External source | Pinned identity / evidence | Rights and technical status |
|---|---|---|
| Ni-zav/nedo-blender | 50feb2ca5fa6e9c20010ca0a78c32f7b3c757720；LICENSE / notices 已讀 | GPL-3.0-or-later integration；不可直接假定能把其 wrapper/native code 併入 Numanoit；需正式 rights review |
| eDeveloperOZ/NeDO-Metal | 6322482fb651c9f0c5016c982587b8d3acc442a2；LICENSE / NOTICE / network source 已讀 | Apache-2.0 package；NOTICE 指向 NeDO、Newton、Warp、MLX 與 Apple code；每個實際重用 component/weights 仍須核對 provenance、license、attribution |
| zhojyu/nedo | ef77a7c9738d705e24c7d5644e4ef968ea6f485a（NeDO-Metal NOTICE 所列） | research implementation / pretrained weights provenance；weights 不因 package 有轉換副本就自動成為 Numanoit 可用資產 |

仍未閉合：
- createLayer 的所有 direct/indirect editor, project, wardrobe, preview, automation callers 與每一條 publish/export path；
- all cancellation, worker replacement, service restart, timeout, process crash, partial stdout, project recovery and late-result branches；
- all garment types / templates / fitted variants / pattern vs non-pattern migration and schema readers/writers；
- full NeDO C99 translation-unit semantic coverage、module.c ABI / buffer / GIL / allocation failures、native thread pool ownership 和 all Windows-specific build/runtime branches；
- independent fixture/oracle：BVH closest/crossings、degenerate triangles、non-manifold topology、DAT VT/EE edge cases、friction limit、seam weld invariants、fold-over, body/garment multilayer clearance、solver convergence and deterministic replay；
- NumPy/C/optional MLX numerical comparisons, thread-count determinism, allocation failure, overflow and race testing；
- materials/shaders/render stages, GLB/project/library persistence, assets/weights provenance, full licensing decision；
- Numanoit target is C11 + Win32; C++17 Body BVH and NeDO third-party native extension are research evidence only, not accepted implementation dependencies.

**結論：** /api/clothing/bake 已從 Humanoit tailored UI/workspace 路徑下沉到 Python solve orchestration、C++17 body BVH、NeDO flat cloth buffers、NumPy reference algorithms 及 selected C99 kernel interfaces。這是 bounded source trace，不是 Clothing complete，也不是 NeDO source audit complete。Clothing 維持 INITIAL SAMPLE；global implementation gate 繼續 CLOSED。

Pinned Humanoit blob index (all source links use b802c2a8429c640fa871c23e3491e76a5778f9f4)：

| Path | Blob SHA | Bytes |
|---|---|---:|
| src/clothing/tailored.js | 2e4da8999e2a8d7214847d7aa0340d34c6e54d66 | 16851 |
| src/clothing/tailored-bind.js | 406d7a0a5b38a22d0129ad0ea0d601e42e68308d | 3366 |
| src/clothing/stretch-fit.js | d8772fe9154fabda75bd4014ae68026da65fc4e4 | 2732 |
| src/clothing/stretch-worker.js | 27a2248db202e259862bd506b39ea19e19df8e18 | 201 |
| src/clothing/rest-fit.js | 1e78cdd33e7ba8cff296bbf3ff97f54327c8d3b7 | 4398 |
| src/clothing/leg-bind.js | 29de81a9180c88b3f9a8ccfa2f17bafa8bda1fc9 | 3588 |
| src/clothing/drape.js | 902c2a065a1ed865b738369a237f8af874615a24 | 4303 |
| src/clothing/pullover-contact.js | 3d6764fad30b755f42a7a7c50efdefdf292de127 | 1143 |
| src/clothing/night.js | 5b35ea6d16ed0b41f7b3c58c30a98366d229e1a4 | 1506 |
| src/clothing/project-bake.js | 903bcd7361a98194800e42d67133f396d1a19565 | 1063 |
| src/clothing/fold-clearance.js | 71045ae0acf10670ea184fcdf689b973917b68bd | 2762 |
| tests/clothing/tailored.test.mjs | 9cb41ccc7b2cd7891fd6dbbfabe6f733ce2519a5 | 3337 |
| scripts/cloth-bake/solve.py | a4908f8acd8c8a444656770bd6396562b18780c2 | 19906 |
| scripts/cloth-bake/body.py | c508a8a2bade2ef384c3d638c7817992678cc10d | 5002 |
| scripts/cloth-bake/body.cpp | 401df9e0fe0482193a338a407fba58f0c4421cef | 10004 |
| scripts/cloth-bake/fold.py | 60bff4c0aa015d2f4d462ca2d5dbbba6b2514a1f | 3712 |
| scripts/cloth-bake/paths.sh | 4764cf3045f0808ca071af086b8f94b17733d3f9 | 1147 |
| scripts/cloth-bake/knit_motion.py | fdb889365e9cf52a4904f531de1df64fed145a33 | 6335 |
| scripts/cloth-bake/pullover.py | 34e90cad585a756ca742c97c0a89e32919ca5d7c | 20583 |

External source links:
- [NeDO solver.py](https://github.com/Ni-zav/nedo-blender/blob/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720/nedo_sim/core/solver.py)
- [NeDO geometry.py](https://github.com/Ni-zav/nedo-blender/blob/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720/nedo_sim/core/geometry.py)
- [NeDO collision.py](https://github.com/Ni-zav/nedo-blender/blob/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720/nedo_sim/core/collision.py)
- [NeDO native bridge](https://github.com/Ni-zav/nedo-blender/blob/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720/nedo_sim/core/native_bridge.py)
- [NeDO C99 kernels](https://github.com/Ni-zav/nedo-blender/blob/50feb2ca5fa6e9c20010ca0a78c32f7b3c757720/nedo_sim/core/native/nedo_core.c)
- [NeDO-Metal optimizer network](https://github.com/eDeveloperOZ/NeDO-Metal/blob/6322482fb651c9f0c5016c982587b8d3acc442a2/src/nedo_metal/network.py)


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


### 16.5.7 AnyHair mesh-to-groom consumer、WASM ABI 與 native solver boundary（selected-range audit）

本節把 Humanoit 的實際 mesh conversion consumer 與 AnyHair v1.3.0 upstream native implementation 分開。Humanoit pin：b802c2a8429c640fa871c23e3491e76a5778f9f4；AnyHair pin：77e1a58f20c695d42f1124364e97740c1180e09f。此節完整讀取了 Humanoit 的 import/worker/type/export/test/asset-manifest/native notice，以及 AnyHair build scripts；AnyHair 的 c_api.cpp、wasm_api.cpp 雖取得完整檔案與 function index，但只讀取指定 ranges，故仍是 **selected-range audit**，不是完整 translation-unit audit。

#### 16.5.7.1 Humanoit 呼叫鏈與輸入前處理

目前確認的 direct call chain：

\`\`\`text
Hair Studio UI / import caller
  -> src/hair-studio/import.js::readWig(file)
       OBJLoader / readLocalGLB
       traverse meshes, evaluate getVertexPosition()
       flatten positions + triangle indices
       optional source texture UV/flow map extraction
  -> src/hair-studio/import.js::solve(geo,fit,...)
       optional local surfaceFibers() shortcut
       else construct AnyHair mesh input + coordinate transform
  -> src/hair-studio/mesh-solve.js::meshSolve(...)
       one dedicated cancellable Worker per solve
  -> public/hair-solver/solver-worker.js
       load wasm32/wasm64 module
       copy typed-array inputs into WASM heap
       _mtg_wasm_solve(...)
       _mtg_wasm_pack_gpu(...)
       copy selected native outputs to independent JS typed arrays
       _mtg_wasm_destroy(session)
       postMessage(..., transferList)
  -> import.js
       fit.follow ? flow.js::followMesh() : curves.js::compressSolve()
  -> Humanoit editable guide/follower arrays
\`\`\`

\`readWig()\` 支援 OBJ 與 GLB；對 skinned mesh 使用 \`getVertexPosition()\` 後再乘 mesh world matrix，取得目前 pose 的 vertex positions，而不是單純使用未變形的 position attribute。它把 mesh 合併成 flat positions/indices；只有所有 mesh 共用適當 base texture 且 triangle 數量符合限制時才抽取 texture UV/flow map。幾何尺寸、triangle count、texture dimensions 受明確上限約束；原 Three.js geometry/material/texture 在抽取後會 dispose。

\`solve()\` 先檢查 local surface-flow fast path：\`radius && flowMap.coverage && fit.follow && !fit.parting && !fit.longLocks\` 時嘗試 \`surfaceFibers()\`，成功便不啟動 AnyHair。否則建立 solver input，將 Humanoit local coordinates 轉成 AnyHair solver frame（每 vertex 以 \(y'=-z\)、\(z'=y-1.61\) 轉換），將 positions/indices 複製成 Float32Array/Int32Array，選擇性加入 unpacked flow map。設定值目前固定為 frontAxis 4、seed 317、strandCount 20,000、pointsPerCurve 24、flowPrecision 2、root radius 0.108 mm、tip radius 0.028 mm、volumeLoft 1、head clearance 1.5 mm，parting 取 fit 設定。

\`meshSolve()\` 為每次 solve 建立獨立 Worker；訊號已取消時不啟動。它監聽 AbortSignal 與 pagehide，設定 180 秒 timeout，接收 progress/done/error，並在 finally 中 remove listeners、clear timer、terminate Worker。positions/indices 與選用的 UV/base texture buffer 透過 transferable list 傳送，因此 caller 端 buffer ownership 轉移；取消時以 terminate Worker 結束該次工作。這個 lifecycle 不應與 renderer 的 preview/lookahead Worker 混為一談。

Worker 的 module loader 依 cross-origin isolation 與 shared memory 能力選擇 threaded/single-thread 路徑，嘗試 wasm64 後可 fallback 到 wasm32；Humanoit NOTICE 記錄它修改了 solver-worker.js 的 non-isolated single-worker、cache versioning、memory-error handling，以及 32-bit loader 的 pthread-pool skip。WASM build 同時產出 32-bit 和 64-bit 模組，但這不代表所有環境都走同一 thread configuration。

#### 16.5.7.2 Solver output 的實際消費範圍與未使用 GPU payload

\`solver-worker.js\` 在 WASM solve 後會建立兩種 output：

1. **Lossless curve result**：guide/render curve offsets、positions、radii、source colors、root UV、lock IDs、scalp mesh、frame metadata 與 stats。
2. **GPU prepacked payload**：parentPts、shadePts、links、curvesMeta、stripIndices、densityIndexCounts、guideLines、XPBD guides 與 skin-bind data。

\`types.ts\` 的 \`GroomBuffers\` 將第二類資料放在 \`gpu: GpuPrepacked\`，並註明 parent/shade buffers 對應 \`finish.wgsl\` / \`hair.wgsl\`。但目前已讀取的 consumer dataflow 顯示：

- \`import.js::solve()\` 在 Worker resolve 後只把整個 groom 傳給 \`followMesh()\` 或 \`compressSolve()\`。
- \`curves.js::sampleFibers()\` 只讀 \`renderCount\`、\`renderOffsets\`、\`renderPositions\` 和必要的 \`renderLockId\`。
- \`flow.js::followMesh()\` 以 render fibers 做 flow alignment，再呼叫 \`groupFibers()\` 建立新的 src/links/fibers result。
- \`curves.js::compressSolve()\` 使用 render fibers、guide positions/offsets 和 lock IDs，重新 resample/smooth/comb/link，再建立新的 result object。
- 這兩個結果都沒有保留 \`groom.gpu\`；scalp buffers 也沒有進入這兩個 return objects。
- \`meshSolve()\` 的已確認 production caller 是 \`import.js\`；搜尋到的 test caller 是 \`tests/hair-studio/mesh-solve.test.mjs\`。本節在 pinned tree 的 source search 沒找到 \`GpuPrepacked\` 或 \`groom.gpu\` 的 downstream runtime consumer。

因此，對目前已確認的 mesh conversion flow，\`mtg_wasm_pack_gpu()\` 建立並傳送的 GPU payload 在 importer normalization 後被捨棄。這是 source dataflow finding，不是對 Humanoit 所有歷史分支或外部 consumer 的絕對否定；仍應在全 tree inventory/search closure 完成前保留 caveat。但 Numanoit 的移植規劃應先把它標為 **REVIEW / possible EXCLUDE**，不能因為 upstream worker 每次都執行它，就認定它是 Hair authoring 的必要演算法。

同理，\`GpuPrepacked\` 裡的 16-float/12-float records、4-word links、f32 curve offsets、primitive-restart strip indices、density lookup table、2x/3x Catmull-Rom subdivision codes，以及 XPBD GPU guide/skin-bind records，都是 renderer/physics adapter payload。它們不是 HAI/Hair project 的 persistent schema，也不能替代 native domain model。

#### 16.5.7.3 WASM ABI ownership 與 native solver pipeline

\`mesh_to_groom_c_api.h\` 定義 MTG ABI v1，使用 size/version-tagged structs。已讀取 header 的 descriptor 與相關 \`c_api.cpp\` validation ranges，可確認主要 contract：

- Input pointer buffers 由 caller 借給 API，只在呼叫期間讀取；alignment、struct_size、abi_version、buffer alignment、size overflow、finite float、mesh indices/material indices、texture stride/dimensions、normal channel range、flow-prior dimensions/confidence/probability、scalp mask/indices 與 solve options 都會先驗證。
- Output \`MtgOutputGroom\` 透過 opaque \`owner\` 持有所有 native arrays 與 diagnostics；view pointers 只在 owner 存活期間有效。caller 不可自行 free individual arrays，也不可複製指標後 free owner；消費完成需呼叫 \`mtg_free_groom\`。originating DLL 必須在 API output 使用期間保持載入。
- Error status 與 thread-local last-error 由 API wrapper 回報；C++ exceptions 不得越過 C ABI。WASM wrapper 將 status/OOM/error 轉換為 worker message。
- Native output arrays 依 contiguous offsets 分 guide prefix 與 render suffix；worker 以 offsets 建立獨立的 typed-array slices 後才 destroy native session，故 postMessage 後的 ownership 不依賴 WASM heap/session。

\`c_api.cpp\` 已取得全檔與 1,864-line function index，完整檢視 selected ranges（threading/helpers、validation、solve orchestration）：

\`\`\`text
solve()
  -> validate output header / empty destination
  -> validate scalp/prior/config/input mesh
  -> solve_draft<false>()
       validate_options()
       validate_mesh()
       validate_flow_prior()
       check render/point budget
       analyze_structure()
         analyze_source()
         canonical frame / scale checks
         face classification and active-triangle requirement
       [source hair-strip special case]
       prepare_groom()
         build_flow_and_features()
         solve_geodesic()
         rectify_directed_flow()
         trace_geodesic_paths()
         build_structural_locks()
       refine_draft()
         synthesize_clumps()
         open_ahoge_tips()
         snap_bang_rim()
         bridge_crown_gaps()
         root_groom()
         shaft radius ceiling
         refine_rooted_curves()
       finish callback
         bake_and_pack()
         stats + JSON
         publish MtgOutputGroom views/owner
\`\`\`

這個 pipeline 提示 native solver 並不是單一「mesh to hair」演算法，而是 source topology/classification、canonicalization、surface/flow/feature analysis、geodesic field、path tracing、structural lock/clump synthesis、rooting/postpass、geometry bake/packing 等不同階段。後續須從每個 stage function 追入底層 data structure 與 numerical primitive；不要把 \`solve_draft()\` 當成要一比一重寫的 monolithic function。

#### 16.5.7.4 Thread pool、WASM adaptation 與 GPU packer

\`c_api.cpp\` 的 \`parallel_ranges()\` 在不同 build mode 有不同 worker backend：Windows 使用 Windows Threadpool API；Emscripten pthread build 使用 lazy \`SolveRangePool\`/thread-local range worker；non-Windows native path 使用 \`std::jthread\`；有 worker 可用時採 grain-based range distribution，nested range work 會避免重複建立 pool。Emscripten pthread team 與 source analysis 所使用的 pthread phases 有明確先後／回收界線。這是平台 adapter，不是演算法本身；Numanoit 若要移植 pure kernels，應由 caller 注入 parallel range scheduler 或先定義 single-thread reference，禁止把 WebAssembly worker bootstrap 搬進 native domain layer。

\`wasm_api.cpp\` 同樣已取得全檔與 1,733-line function index，但本節只完整檢視 selected ranges：
- Session wrapper 持有 \`MtgOutputGroom\` 與 \`MtgGpuPack\`；\`with_source_mesh()\` 將 worker 傳入的 RGBA8 texture 轉成 C API 所需 Float32 representation，再呼叫 \`mtg_solve_groom()\`。
- \`make_head_config()\` 補上 worker-facing defaults，\`mtg_wasm_solve()\` 是此流程的 WASM entry。
- \`mtg_wasm_pack_gpu_budgeted()\` 讀取 native groom arrays、估算 point/byte budgets、為 braid 建 cluster/centerline、選 XPBD simulation guides、建立 per-point skin binds、依 density 排序 render curves、在 cap 不足時做 curve decimation/thinning，並產生 2x/3x centripetal Catmull-Rom strip indices。
- Physics guide 使用 16 stations；source 會按 guide budget 選擇代表 guides、以 32-guide batch 配對 station、為每 station 寫入 8-float transient record。這些是 shader/physics adapter formats，不是 persistent groom records。
- \`mtg_wasm_destroy()\` 釋放 session；buffer accessors 在 destroy 前讀取。WASM wrapper 將所需 arrays 複製出來後才 destroy。

\`mtg_wasm_pack_gpu_budgeted()\` 的 adaptive thinning、braid clustering、GPU strip-index generation 和 XPBD bindings 目前只被確認為 worker output preparation。因 16.5.7.2 的 consumer finding，它們對 Humanoit mesh import 主流程可能是額外成本；須以 complete consumer and runtime call closure 決定是否 EXCLUDE，而非當作 solver core。

#### 16.5.7.5 Build graph、桌面 DLL 與 WASM build 的差異

已完整讀取 AnyHair pinned \`build_wasm.py\`、\`native/CMakeLists.txt\` 與 Humanoit \`solver-worker.js\`。WASM build 使用 C++20、Emscripten、O3/LTO、no RTTI、SIMD、pthread/threaded variants，產生 wasm32/wasm64 loader/runtime。Build script 收入 22 個 translation units，包含：

- Solver side：spatial_and_manifold、flow_and_features、geodesic_and_clumps、strand_root_fitting、strand_rooting、precision_edits、precision_curve_refiner、precision_postpass、facial_hair、structural_evidence、c_api、wasm_api。
- Card side：card_geometry、card_v2_common、card_ribbon_locks、card_anime_v2、card_vroid_v3、card_realistic_v2、card_groom_v2、card_wlr_field、card_wlr_fit、card_wlr_bed。

**Build inclusion 不等於 Humanoit consumer。** 已確認的 mesh-solve worker 呼叫 \`mtg_wasm_solve\`、\`mtg_wasm_pack_gpu\`、groom/gpu accessors；本輪沒有找到此 worker 呼叫 cards v1/v2 exports 的證據。Cards translation units 是 build artifact 的內容，但是否存在其他 Humanoit caller 尚須全 tree closure，暫列 **NO DIRECT CALLER FOUND / NOT YET EXCLUDED**。

Desktop \`native/CMakeLists.txt\` 是另一套 MSVC/Win32 C++20 DLL build，收錄 \`gpu_surface_accel_d3d11.cpp\`，可選 Windows x64 oneTBB，並非 Humanoit browser worker 的 WASM runtime path；不能把 desktop D3D11 helper 假定為 browser solver 的 GPU backend，也不能由此排除 Numanoit 可能選擇 D3D11 reimplementation。WASM build 的 Emscripten compiler version 沒有 pin，Humanoit Native-Web.txt 也明確說明實際 linked library inventory 尚未完全確定。

Humanoit \`src/platform/web/worker.js\` 對同源 hair-solver worker response 加上 COEP: require-corp，以支援 isolated host 的 nested worker asset；這是 service-worker deployment/isolation adapter，不是 solver ABI。 \`services/web-assets.txt\` 明確列出 worker、wasm32/wasm64 loaders/binaries 與 legal notices。

#### 16.5.7.6 Test、license 與 remaining closure

新增讀取（均固定到 Humanoit pin，無 production implementation）：
- \`src/hair-studio/import.js\` — blob \`b60c60f726d1aaaaafe04bf4acacdfc5def7b71a\`
- \`src/hair-studio/mesh-solve.js\` — blob \`3475679a912ebe81b61cf78495490212fb280b16\`
- \`src/hair-studio/flow.js\` — blob \`085e1787a17c0f276fb09a2da4c749f84237be71\`
- \`src/hair-studio/curves.js\` — blob \`5f5adfc96cf87867bcce7d15e0e96e38d83bb59a\`
- \`src/hair-studio/types.ts\` — blob \`73f7618759a1c56b2a7f853c712dd5413433619f\`
- \`src/hair-studio/alembicExport.ts\` — blob \`42ac03fd07d5e990f056417857afe57ed59831e4\`
- \`public/hair-solver/solver-worker.js\` — blob \`d0980ea43f7bdfe92f623b40deffd8916f643ac2\`
- \`public/hair-solver/NOTICE.txt\` — blob \`a4cd0ff9c2f3c29b93c810ed198f8001df20d1be\`
- \`public/licenses/Native-Web.txt\` — blob \`792bf49f52123284e88aaa9c1e63cf8f130a1c96\`；完整 1,920 lines read，包含 AnyHair/MediaPipe、Eigen、Abseil、TensorFlow Lite、ruy、FlatBuffers、TCMalloc、OpenCV、gemmlowp、Protocol Buffers、XNNPACK、pthreadpool、Emscripten/musl、LLVM libc++/libc++abi/compiler-rt/clang notices。Notice 明確指出不確定實際 binary linkage 與 compiler revision。
- \`services/web-assets.txt\` — blob \`0f18fa3f9ff7aba9cd55531c64c1817cc9dc2f44\`
- \`src/platform/web/worker.js\` — blob \`453910b1f4b391963a5e4d1b35aa06b07a365f99\`
- \`tests/hair-studio/mesh-solve.test.mjs\` — blob \`24f7250673f85299b04da8a3e16fca06f16478b6\`；read-only 測試 cancellation/retry、isolated/non-isolated mode、single-page worker behavior、progress markers、guide/render counts 與 HAI encode/decode roundtrip。本輪未執行。

AnyHair native tree 有 34 個 native source/header entries；\`c_api.cpp\`（1,864 lines）和 \`wasm_api.cpp\`（1,733 lines）取得完整內容與 function index，但只讀 selected code ranges。其餘 solver translation units（spatial_and_manifold、flow_and_features、geodesic_and_clumps、strand_root_fitting、strand_rooting、precision_edits、precision_curve_refiner、precision_postpass、facial_hair、structural_evidence）仍須完整讀取；相關 helper headers、SIMD/scalar branches、allocation/exception/thread paths 與 independent tests 亦未完成。Humanoit \`Native-Web.txt\` 已完整讀取並在 inventory 標記 CONTENT_VERIFIED；這只完成 notice 文件，不等於第三方 linked binary provenance 已閉合。

**Hair remains PARTIAL.** §16.5.7 is consumer/ABI/build boundary audit, not solver algorithm completion. 本輪未執行 WASM build、native build、browser integration test、solver test、benchmark、GPU validation 或 numeric oracle；未創建 Numanoit production C/C++/HLSL/Win32/D3D source。Global \`SOURCE_DECOMPOSITION_PLAN.md §8\` implementation-readiness gate remains **CLOSED**。

Pinned source links:
- [Humanoit import pipeline](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/import.js)
- [Humanoit mesh worker adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/mesh-solve.js)
- [Humanoit WASM worker](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/public/hair-solver/solver-worker.js)
- [Humanoit GroomBuffers types](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/types.ts)
- [AnyHair native C API](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/c_api.cpp)
- [AnyHair WASM adapter](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/wasm_api.cpp)
- [AnyHair WASM build](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/build_wasm.py)
- [AnyHair native CMake build](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/CMakeLists.txt)


### 16.5.8 AnyHair 幾何、拓樸、空間索引、Flow 與 Geodesic 基礎層

本節由 §16.5.7 的 solve-stage graph 再往下追。這批 AnyHair upstream source 固定於 \`77e1a58f20c695d42f1124364e97740c1180e09f\`。大型 translation units 已取得完整 pinned blob、完整文字與 function index；但只有本文標出的 ranges 做了逐段 semantic inspection。因此「完整 fetch」不代表「完整 semantic audit」，AnyHair native status 仍是 **PARTIAL**。

#### 16.5.8.1 Data structures：先把 object surface 還原成資料與 ownership

\`native/src/groom_internal.hpp\`（995 lines）是這條 pipeline 的內部 data contract。選讀的型別可分成：

| Type | 實際資料／責任 | Ownership／邊界 |
|---|---|---|
| \`CanonicalFrame\` | origin、scale、front axis、scene/canonical unit conversion | 將 caller 的 world mesh 映射到 solver canonical frame；不是 mesh object |
| \`MeshView\` | positions、indices、UV、normals、colors、materials 的 spans | borrowed view；不擁有 importer buffers |
| \`CanonicalMesh\` | canonical Vec3f vertices、Triangle indices | owning vectors；是後續幾何算法的 solver-space snapshot |
| \`FaceInfo\` | face normal、twice-area、component、classification | 每 face 的 derived data |
| \`ManifoldTopology\` | welded vertex representative、directed half-edge twin | adjacency/cut map，與 triangle index storage 分離 |
| \`SurfaceRef\` / \`SurfaceHit\` | face + barycentric coordinates；hit position/normal/distance | surface location，不是 duplicated world-space point ownership |
| \`TriangleBvh\` | binary nodes、primitive order、packed leaf triangles、可選 BVH4 nodes | spatial acceleration data，依 mesh rebuild |
| \`SurfaceCloud\` | surface samples + KD tree nodes | 用於近鄰 support queries；與 triangle BVH 的 triangle queries 不同 |
| \`SurfaceFilter\` | normal/component/feature constraints | query policy，不是 BVH mutation |
| \`SourceAnalysis\` | frame、mesh、faces、topology、strips、exterior/cavity BVHs、surface cloud、head/scalp/cavity/parting profiles | pipeline aggregate；不應直接移植成 opaque domain object |
| \`FlowAndFeatures\` | per-face flow、feature IDs、links、seeds、raised regions、braid evidence | 由 source geometry/texture 建立的中間場資料 |
| \`GeodesicField\` | per-face distance、upstream predecessor | path-routing field；不是最終 groom curve |
| \`GroomDraft\` | lanes、roots、draft fibers、guides/render data staging | 後續 root/refinement/bake pipeline 的暫存輸入 |

**去物件化結論：**需要保留的不是上述 struct 名稱，而是欄位間的 invariants：誰借用、誰擁有；哪個 index domain（vertex/face/half-edge/guide/fiber）有效；何時 mesh/frame 改動使 BVH、component、flow、geodesic 失效；哪些 derived arrays 可以重建。C API 的 caller-owned inputs、opaque output owner 與這些 internal working arrays 是三種不同 lifetime。

#### 16.5.8.2 Canonical geometry 與 manifold topology

\`spatial_and_manifold.cpp\`（3,691 lines）已完整 fetch，選讀了 BVH builder/query、topology、canonicalization、face measurement、front resolution、head/aperture fitting、surface cloud 與 scalp/support query ranges。

1. **Canonical frame**：\`rough_frame()\` 從輸入 mesh 取 bounded deterministic sample（最多 65,536 vertices），使用 robust quantiles 估計左右/上下範圍，並以預期 head-width 比例建立 solver scale/origin；若 front axis 不明，後續 \`resolve_front()\` 才試探方向。這個 frame 是所有 mm/radius/clearance 閾值的共同單位基礎。任何移植都必須把 scene unit、canonical mm、world transform 分開，不能把裸 float 當成一致單位。
2. **Canonical mesh**：\`canonical_mesh()\` 把 borrowed \`MeshView\` 中的 vertices 轉到 canonical frame，並建立 owning triangle array；\`measure_faces()\` 以 cross product 計算 face normal/area，將幾何退化面分開標記。
3. **Front/head resolution**：\`resolve_front()\` 以候選 cardinal directions、角度／仰角／左右偏移 ray probes 比較可觀察的 escape/opening，再依 confidence 判定；不夠明確會回報 ambiguous-front error，而不是任意猜方向。若需修正 canonical orientation，vertices、faces 與 spatial indices 必須一致更新／重建。\`fit_head()\` 再由多方位 rays 擬合 head ellipsoid，提供 skull radius、center 等尺度參考。
4. **Aperture/cavity**：\`classify_aperture()\` 以 frontal grid probes 結合來源顏色／明暗與眉、唇、額部幾何線索，分辨 face opening、cavity/mannequin 面與可作外部支撐的 surface。這不是單純對 input normals 做 front/backface culling。
5. **Manifold topology**：\`topology()\` 先依完全相同的 canonical coordinates 建 exact welded-vertex representatives；near-coincident vertices 不會自動 weld。對每個 directed half-edge 排序其 undirected endpoint pair，只有恰好兩個 non-degenerate incidents、方向相反，而且兩面都分類為 exterior 時才建立 reciprocal twin。Boundary、non-manifold、多於兩個 incidents、same-wound、interior/cavity edges 都保留為 cut。這份 twin table 是 flow smoothing、triangle crossing、geodesic、strand tracing 共用的拓樸契約。
6. **Support cloud**：\`make_cloud()\` 對 surface samples 建 KD tree，以 alternating axis median partition 建立近鄰索引；用途是點／局部 support 查詢，不取代 triangle ray/nearest-hit BVH。

#### 16.5.8.3 BVH 是一組可拆分的空間 primitive，不是一個 generic Mesh class

\`make_bvh()\` 先為每個 selected triangle 建 primitive AABB/center，再按當前節點 center extent 最大軸建立 12-bin SAH histogram。prefix/suffix bounds 估算切分 cost；通常 leaf target 為 6 triangles，深度上限 56。小節點若 split cost 不優於 leaf cost 會停止；partition 無效或深層嚴重偏斜時用 deterministic axis/face tie-break 的 median \`nth_element\` fallback。這是 build-time partition policy，並非 exact optimal SAH solver。

建立 binary BVH 後，\`build_bvh4()\` 將其展開成最多四個 child slots 的 wide nodes，優先將 bounds surface area 最大的 internal child 展開。query side 同時保留 binary path 與 wide path。BVH4 的 box-distance/ray-entry kernels 有 SSE2、NEON 與 scalar fallback；SIMD 是 acceleration implementation，不應改變 geometric predicates。

目前讀到的主要 query primitives：
- AABB point-distance lower bound、ray slab clipping（對 zero direction 與 reciprocal overflow 避免 \`0 * infinity\`）、near-first child traversal。
- Triangle ray intersection，回傳 \`SurfaceRef\` barycentric weights、position、unit normal、distance；可 ignore source face。
- Closest point on triangle 的七個 Voronoi regions（vertex、edge、interior），以預先計算 edges 降低 per-triangle work。
- \`nearest_exterior()\`、\`has_exterior_within()\` 以 \`SurfaceFilter\` 套用 component/feature/normal constraints；\`source_span_supported()\` 與 \`scalp_approach_supported()\` 把單點 query 延伸成線段 support checks。
- Filtered tree 會移除不符合的 leaves、重算 tight bounds、壓縮空 subtree，再重建 BVH4。

這些 primitives 的結果並非純粹「碰撞」：它們同時支援 source classification、scalp root projection、cavity clear、path continuity、head/garment barrier 與 root eligibility。移植時應先定義每種 query 的 semantics（distance 是 squared/linear、normal 是 geometric/outward、filter 是 inclusive/exclusive、tie-break 是否 deterministic），再選 acceleration structure；不能讓 SIMD traversal 直接成為 domain API。

#### 16.5.8.4 Flow field 與 feature evidence

\`flow_and_features.cpp\`（1,770 lines）已完整 fetch，選讀 texture, tensor, flow initialization/smoothing, feature classification, islands/branch evidence ranges。

- **Texture sampling**：先處理 wrap addressing、UV interpolation、texture encoding/linearization、material index 與 base color/opacity。texture map 會按 material reference 去重，依 face/texture budget 選 resolution。
- **Structure tensor**：\`make_tensor()\` 將來源 texture resample 到 bounded resolution，area-average source texels，計算 texture derivatives 與 2D structure tensor \((dx^2, dx\,dy, dy^2)\)，以 energy percentile 正規化後做 separable horizontal/vertical Gaussian smoothing。它把 painted flow direction 轉成可查詢的 local orientation evidence；不是把 texture RGB 當成直接的 tangent vector。
- **Per-face direction evidence**：\`initialize_flow()\` 對 exterior triangles 結合 curvature-derived line、texture tensor line、geometry fallback（roof/whorl/updo）及 optional neural prior。當 curvature/texture 已有高可信線索時會降低 prior influence。它先以 twin、fold/sharp-facing、part crossing、prior cut probability 建 edge cuts，再做 3 passes tangent smoothing；跨面 smoothing 使用 hinge transport，並依 coherence/unoriented angle agreement 加權。
- **Macro features**：\`describe_pieces()\`、\`detect_updo_bun()\`、\`find_raised_stems()\`、\`find_connected_crests()\` 與 \`classify_feature()\` 把 local per-face field 聚合為 connected geometric pieces、updo/raised structures、bang/cheek/ahoge 等 feature evidence。
- **Branch evidence**：後段以 deterministic union-find/island aggregation 分析不同 height bands、counter-winding、normal/axis alignment 與 repeated bulges，產生 braid/plait section evidence。這些證據會供後續 lane/structural lock routing 使用；不應把 feature label 當成 input mesh 的原生 metadata。

因此這一層至少要拆為 texture decode/wrap、UV/material lookup、derivative/structure tensor、curvature direction、field fusion、hinge transport、edge-cut policy、component aggregation、feature predicates。這些是不同數值 kernel 和 policy，並不是一個 \`FlowSolver\` 可以概括的黑盒。

#### 16.5.8.5 Face-geodesic field、surface tracing 與 core routing

\`geodesic_and_clumps.cpp\`（3,786 lines）已完整 fetch；本輪語義檢視 \`solve_geodesic()\`、部分 \`trace_arm()\`、posterior lane、cavity/core query 與 \`scalp_route()\` ranges。

\`solve_geodesic()\` 的 graph node 是 active face，不是 vertex。邊主要來自允許通過的 twin/neighbor adjacency，另可加入已驗證的 flow links；raised regions 有額外限制。多個 crown seeds 以 priority queue 執行 Dijkstra。基本 neighbor cost 為 center-to-center distance，再乘以 flow coherence 與方向偏離權重；bang fringe 有額外 upward/sideways penalty。relax 時使用 \`nextafter\` 保證浮點 distance 嚴格遞增。對 cut-off 後沒有 crown seed 的 connected component，先以 BFS 找最接近 crown 的 proximal face，再要求 scalp pin projection 與 scalp-approach support 通過，才建立新 seed。最後沿 topological twin/validated link 擴張 upstream reachability，並由 \`connect_core_islands()\` 處理 separated core lobes。

\`trace_arm()\` 不是在 vertex graph 上追 predecessor，而是在 triangle interior 以 barycentric coordinates 穿越真實 edge/hinge：計算三個 barycentric weights 沿 heading 的 derivative，選最先到達的 edge，保留精確 crossing fraction，再用 twin/flow compatibility 進入相鄰 triangle。沿途有 parting/cavity cut、return-to-prior-stroke、crown potential reversal、axial tip return 與有限 handoff probes。這些規則阻止幾何上近的兩個 surface locations 被不受支撐的直線 chord 接起來。

\`scalp_route()\` 由 geodesic upstream face chain 還原 supported core path；遇到不安全的粗 chord 時遞迴細分 face chain，或嘗試 measured shallow/hinge/bypass stations，每一段都重新驗證 scalp approach/cavity constraints。最後才投影 scalp pin、縮減不必要 stations 和 round interior corners。這說明 path result 不只是 Dijkstra predecessors：它還是一組具幾何與拓樸證據的 supported route。

#### 16.5.8.6 Root eligibility 不等同 surface collision

\`explicit_root_support.hpp\` 僅宣告兩個 root-specific predicates，實作位於 \`strand_root_fitting.cpp\`，並在 \`precision_postpass.cpp\` 多處使用：

- \`cranial_follicle()\` 根據 canonical head frame、back/side/nape flare allowance 與 nearby scalp evidence，判斷 root 是否屬於允許的 cranial/nape follicle region。它排除不適合的 face/neck/side roots，並非一般最近表面距離。
- \`supported_lower_launch()\` 檢查低於 head-center threshold 的 launch prefix；累積低位 path travel，必要時沿線以 bounded pitch 重新 query scalp/exterior support，或檢查 distal tube enclosure。它避免頸部／nape 的兩個遠端面只因空間相近就被 chord 跨接。

\`precision_postpass.cpp\` 會在 authored scalp pin / root tube clearance 與 final postpass 再檢查這些條件。這兩個 predicate 應維持為明確 domain rule，不能合併進 BVH nearest distance 或一般 collision margin。

#### 16.5.8.7 Cards boundary：shared helper 不等於 Humanoit importer dependency

\`structural_evidence.cpp\`（398 lines）與 header 已完整讀取。它包含 \`structural_guide()\`、\`card_root_underlap()\`、\`structural_station()\`、\`probe_structural_section()\`、\`probe_structural_hem()\` 等 helper；多數 downstream callers 位於 card_v2_common/card_realistic/card_wlr branches。Cards v2 API 在 \`wasm_api.cpp\` 透過獨立 \`mtg_wasm_solve_cards_v2()\` 與 cards accessors 暴露，且由 \`MTG_BUILD_CARDS_V2\` 控制。Humanoit pinned \`solver-worker.js\` 只呼叫 mesh-to-groom \`mtg_wasm_solve\` 與 \`mtg_wasm_pack_gpu\`，未發現 cards export call。

因此 Cards path **不是目前已確認的 Humanoit mesh-import consumer**；但 AnyHair 自己的 build 包含 Cards translation units、另一組 C/WASM exports，並有獨立測試。除非 Humanoit whole-tree consumer closure 與產品 scope 證明無其他入口，不能從 AnyHair 整體 audit 中刪除。反過來，也不能因 build_wasm.py 編入 Cards 就把它當成 mesh-to-groom solver 的必要部分。

#### 16.5.8.8 Test evidence 分級

本輪重新讀取／建立 function index 的 AnyHair pinned tests：

| Test | SHA | 實際證據類型 | 目前可以支持的結論 |
|---|---|---|---|
| \`tests/test_front_auto_bvh4.py\` | \`9d50baa4a83c255dbdd3132b93e7e66812c1d182\` | synthetic two-wall wig integration regression | AUTO frame 與多個 explicit cardinal runs 的 output parity、head clearance、pole/thread determinism；不是對所有 BVH queries 的獨立 unit oracle |
| \`tests/test_prefab_scalp.py\` | \`15b183b81abef75bfa303869478f1867735239cd\` | Blender asset / scalp geometry integration | scalp surface topology、mask/UV/orientation、clearance 等真實資產契約；依賴 Blender fixture，不是 pure kernel oracle |
| \`tests/test_groom_contracts.py\` | \`676012c3476dd82958fa12a751c3cd39f94f2da7\` | ABI/layout、AST/source contract、selected geometry regression | struct sizes/offsets、configuration mapping、curve chord/gather and shader-control contracts；部分測試驗證 source spelling，不等同 runtime behavior |
| \`tests/test_cards_contract.py\` | \`f3f2f2bf92cec8b3e0c13d48c87a3796f39b853d\` | Cards v2 ABI and output geometry regression | card output budgets、normals/tangents/UV/ribbons/atlas metrics；屬 Cards branch |
| \`tests/test_hair_card_strands.py\` | \`d3555f26f5818e6094d18859f53baf619e1b9720\` | card strand/render payload regression | embedded bangs、curved strips、painted wisps、texture alpha、transparent ordering；屬 Cards/renderer |
| \`tests/test_cli_contract.py\` | \`489824e3779bc4a5fc7f742422e51b6e9553790f\` | Python CLI/filesystem/schema integration | CLI commands、path alias、dry-run、export and end-to-end orchestration，不是 native geometric kernel oracle |
| \`tests/test_facial_groom.py\` | \`397689228de912142f3485adf0b006ba558fa5ac\` | facial-groom integration and ABI contract | facial branch 的 geometry, curve, visibility and output contracts；不能直接等同 Humanoit head-hair import expectations |

以上測試均只讀取／建立 index，沒有執行。當前缺少的 independent oracle 至少包括：reference nearest-triangle exhaustive scan vs BVH；BVH4/SIMD vs scalar traversal parity；half-edge twin truth-table fixtures；structure tensor analytical gradients；hinge transport invariants；small planar mesh Dijkstra exact result；barycentric triangle crossing exact edge fraction；scalp-approach/cavity segment analytic fixtures；root support threshold boundary fixtures。這些應先作設計與預期值推導，並非現在建立 executable tests（§8 尚未放行）。

#### 16.5.8.9 已讀程度與剩餘工作

| Source | Pinned SHA | 本輪讀取程度 |
|---|---|---|
| \`groom_internal.hpp\` | \`6b012029c6385b79d412d2486526bc8b8daf1d18\` | 全檔 fetch；selected type definitions semantically inspected |
| \`spatial_and_manifold.cpp\` | \`ce80be7f81920715fb5f17ff5c8da1e978a82ed1\` | 全檔 fetch/function index；BVH build/query、topology、frame/front/head/cavity/scalp ranges inspected |
| \`flow_and_features.cpp\` | \`88016383d0d9fdf33a6da4d00beea36350a9bb89\` | 全檔 fetch/function index；texture/tensor/flow smoothing/feature/branch ranges inspected |
| \`geodesic_and_clumps.cpp\` | \`f359f646a45a8f89879f864d94cb022ffb884c2e\` | 全檔 fetch/function index；Dijkstra、trace arm、posterior lane、cavity/core/scalp route ranges inspected |
| \`structural_evidence.cpp\` / \`.hpp\` | \`349e32d143906fa37663a807df5cf981a930a215\` / \`23bb43682fae07ebe75217a27146d8d38c4d046e\` | 全檔讀取；Card/structural consumers partially mapped |
| \`explicit_root_support.hpp\` | \`b84b309ccf036ca22d121241eb12d51a8cbd1bd7\` | 全檔讀取；兩個 implementations 及 callers 讀 selected ranges |
| \`strand_root_fitting.cpp\` / \`precision_postpass.cpp\` | \`22a5332d167c60d784b9e7c940748238a1009a37\` / \`0f6b05f07cce4d7465036daa2fe679e4215b9850\` | 全檔 fetch/function index；selected root-support and postpass ranges inspected |

Remaining native audit must read the above large files end-to-end semantically, then continue \`strand_rooting.cpp\`、\`precision_edits.cpp\`、\`precision_curve_refiner.cpp\`、\`facial_hair.cpp\` 與其 headers/helpers；補齊 scalar/SIMD differences、allocation/exception paths、thread scheduling、data invariants、all API consumers、native regression tests 與 independent numeric oracles。Do not treat these initial layers as completion of AnyHair or Humanoit.

Pinned source links:
- [internal data contracts](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/groom_internal.hpp)
- [spatial and manifold primitives](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/spatial_and_manifold.cpp)
- [flow and feature field](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/flow_and_features.cpp)
- [geodesic and clump routing](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/geodesic_and_clumps.cpp)
- [structural evidence helpers](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/structural_evidence.cpp)
- [explicit root support predicates](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/explicit_root_support.hpp)
- [front/BVH4 regression test](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/tests/test_front_auto_bvh4.py)


### 16.5.9 AnyHair structural locks、clump synthesis、root fitting 與 rooted postpass

本節由 §16.5.8 的 face-geodesic/core routes 繼續追到 groom draft、rooted fibers 與最後的 path validation。固定 AnyHair v1.3.0 commit：77e1a58f20c695d42f1124364e97740c1180e09f。以下大型 translation units 均已取得完整 pinned blobs，但只對列出的 stage/function ranges 做語義檢查；不能視為完整逐行 audit。此節不代表 AnyHair Hair solver 已完成。

#### 16.5.9.1 Native pipeline 的實際 stage boundary

由 c_api.cpp::solve_draft() / refine_draft() 可確認 ordinary head-hair path 的順序：

\`\`\`text
analyze_structure()
  -> prepare_structure_field()
  -> trace_geodesic_paths()
  -> build_structural_locks()
  -> synthesize_clumps()
  -> open_ahoge_tips()
  -> snap_bang_rim()
  -> bridge_crown_gaps()
  -> root_groom()
  -> shaft_ceiling()
  -> refine_rooted_curves()
  -> finish()/publish output
\`\`\`

這個順序有實質資料依賴：geodesic traces 與 structural locks 先存在，clump synthesis 才能產生 macro guide/render candidate draft；crown/parting postpasses 在 root fitting 前修改 draft；root_groom 再把 guide/root path 變成有 scalp pin、gather/rail boundary 與 sampled control points 的 rooted curves；最後 rooted refinement 才能對所有實際 fiber path 做 comb、repair、clearance 和 compaction。不能把整串折成一個 HairGenerator class 或一個「mesh-to-strands」函式。

若 source.strips 非空，solve_draft() 走另一條專用路徑：root_hair_strips() 後只呼叫 refine_rooted_curves() 的 strip branch，再 finish；不會進入普通 prepare_groom() / geodesic trace / structural-lock / clump / root_groom pipeline。這不是普通 mesh 路徑的簡單參數分支。

#### 16.5.9.2 Structural lock、macro guide、render fiber 與 motion lock 是四種不同概念

build_structural_locks() 以 Lane 為主要輸入：先整理 posterior columns / undercoat support、primary/fallback scalp routes 與 lane continuity，再依 source component、raised region、方向和鄰近距離建立 lane groups。Group 邊界受到 part bank、aperture、scalp support 等條件限制；結構性 lock 是後續 clump / guide organization 的幾何分組，不是最終 strand ID，也不是 physics lock。

synthesize_clumps() 將 lane sections 展開成 GroomDraft：
- 建立結構用 macro-guide candidates，供後續 render fibers 對齊、crown flow reference、root master/follower 與 motion grouping 使用；
- 依 section、lane、feature、width/plume 等資訊生成 render-fiber candidates；
- 以 source budgets、control-point budgets 與 deterministic lane/section allocation 控制輸出數量；
- 保留 guide/render 的分界、lock/component/feature metadata、point spans 和 profile data。

它不是把每束髮封裝成一個 clump object；本質是把 supported surface paths 轉成一份具索引、span、profile 與 group metadata 的暫存陣列資料。後續應把 lane grouping、macro guide selection、render candidate generation、budget allocator 和 draft writer 分成不同可驗證步驟。

group_motion_locks() 在 emit_rooted_groom() 後才執行；它把 curve 按 root/guide 的空間鄰近、tier、updo、side 等 key 分組，並在需要時合併至有限 group count。這是 DCC/physics playback 的 motion-group ID，不等於前述 structural lane lock、clump grouping、guide curve ID 或 render fiber ID。這四種 index domain 不可互相代用。

#### 16.5.9.3 root_groom：master-first fitting、render batches 與 undercoat

root_groom() 的主要工作不是一次把每條 render curve 投影到 scalp，而是建立一組 ownership/lifetime 不同的 rooted data：

1. **Route/lane staging**：普通 geodesic paths 依 scalp route / bridge metadata 分 lane；每條 stream 綁定來源 guide、feature、component、lock 與 candidate priority。
2. **Master rooted fibers**：fit_root_masters() 先為每條 structural stream 嘗試 primary scalp route；經 fiber_profile()、repair_stream()、root_on_route()、compact_fiber() 建立有 root pin/gather 的 master。失敗的 stream 會保留待選 route/candidate，之後由 route cache、forced fallback 或 graft-distal path 重試。Master 提供自己的外部 shaft profile 與 guide reference。
3. **Render batches**：fit_render_batches() 以 bounded batches（source 中每批 256）處理大量 render candidates。每個 batch 擁有獨立暫存 points/spans；先檢查 follicle footprint、thin-tier eligibility 和 source support，再嘗試以 master exterior profile / offset 建立 follower。這裡會保留各 follower 自己的 scalp pin 與 root emergence，而不是直接複製 donor 的 root。
4. **Root coverage/refill**：select_and_refill_roots() 按 scalp component/island、lock、inner/canopy layer、spacing 和 budget 選取 roots；若 coverage 不足，會以受限 lateral/nearby scalp shifts 尋找候選並重新驗證 footprint、head/part/cavity/support。這是 root placement/budget policy，不是 curve fitting 本身。
5. **Undercoat / scalp bed**：undercoat_matches() 以 scalp triangle area 建立 deterministic area-weighted samples，並配合 exterior cloud 找 wall-fill candidates；candidate 分類包含 authored loft、head bed、follicle seat、visible seat、wall patch 等。對應生成器 grow_authored_loft()、grow_head_bed()、grow_recessed_bed()、grow_wall_fill() 依不同幾何空間與支撐條件產生填補纖維。這些不是普通 render-fiber 的同義詞。
6. **Emit/ownership transfer**：emit_rooted_groom() 將 master guides 與 render batches 排成輸出 d.curves / d.points，重新映射 curve/guide/lock indices，並建立 motion groups。當 master/batch 已持有自己的 fitted point arrays 後，原始 draft point arena 與暫存 scalp-route data 可以釋放；後續只使用新的 rooted representation。

應分別記錄 source route、master root、render follower、undercoat fiber、scalp pin、gather index、surface rail start、point span、structural lock、motion lock 的 owner 和 index domain。不要將這些欄位包在單一 opaque HairObject 中。

#### 16.5.9.4 fit_fiber / bind_fiber / compact_fiber 是受幾何約束的曲線建立，不是任意 spline wrapper

strand_root_fitting.cpp 的主要低層流程：

- fiber_profile() 從 curve kind、source feature、root/shaft/tip、lock、undercoat/thin/raised 等 metadata 派生 fitting constraints；profile 決定 radius/depth、return clearance、repair reach、stem/scalp-fill 等行為。
- repair_stream() 檢查 route/core/exterior samples 的順序、return/self-nearness、part/cavity crossing、source support 與不合理的 chord；必要時用受支撐的 route stations 或 bypass 修復，不允許單純以直線跨過缺失 surface support。
- root_on_route() 把 geodesic/scalp route 結果與 exterior stream 接起來，找出合法 scalp pin、launch 和 gather boundary；explicit scalp/head 時還要通過 cranial_follicle()、supported_lower_launch() 等 root predicates。
- fit_fiber() 從 root/core/exterior knots 構造 follicle-jet（position/tangent/curvature）資料，依 tangent bend、curved-section arc estimate 和 spacing 適應性地插入 control samples。每段先以多個 section probes 估計弧長，再按 curvature / launch / gap-span 情況決定 sample count；生成點必須滿足 segment length、turn、cavity clearance、head/part guards、scalp approach、exterior source support 與 near-return 限制。其輸出仍是 draft-point path，不是 GPU curve texture。
- bind_fiber() 將最終 path 的 cumulative arc length 正規化成嚴格遞增的 stream_u∈[0,1]，記錄 gather/rail offsets，並補齊 radius、volume-depth、root/guide metadata。這是對 path 資料做綁定與 reparameterization，不是 memory ownership/garbage collector 的 bind。
- compact_fiber() 是 constrained path simplification + fillet repair：只有在相鄰 chord、turn angle、source support、cavity/part 和 fixed root/gather constraints 都成立時才能刪除或合併 control；不夠圓滑時會插入 bevel/fillet controls，必要時把修正點 re-seat 到同一 exterior sheet。其目標包含 control-count/gather-index ceiling（一般最多 56 controls，並偏好壓到約 50），不能視為單純 Ramer–Douglas–Peucker decimation。

因此未來若有核准的 native implementation，應把 path sampling、surface-supported chord predicate、root pin/gather fitting、arc parameterization、control simplification/fillet、radius/profile interpolation 拆開；各演算法應各自定義 degenerate input 和保留條件。不要只移植一個名為 CurveFitter 的 class。

#### 16.5.9.5 RootedRefinement：ordinary mesh path 與 strip path 使用不同 stage graph

由 precision_postpass.cpp::refine_rooted_curves() 可確認 ordinary path 的實際順序：

\`\`\`text
fit_and_comb()
  -> recover_siblings()
  -> refine_silhouettes()
  -> resolve_sampling()
  -> reseat_and_pack()
  -> clear_and_compact()
\`\`\`

而 !source.strips.empty() 時，所有 lanes 已在自己的 strip chart 中完成 sampling/pinning，函式直接呼叫 clear_and_compact() 後返回。註解指出 volume comb/refill 可能讓 strip fibers 穿越 UV seams/masks，因此刻意略過其他普通 mesh 的 postpasses。

各 stage 的責任：

- **fit_and_comb()**：先由 macro guides 建 crown reference field（按 part bank 分 cell），再以 guide stream 對每條 render curve 建 measured-flow reference；使用 CurveRefiner 重擬合。若實際 point count 超出 budget，才用較粗 spacing 做第二次 fit。接著執行 4 次 local comb sweep：只聚合同 component / compatible surface-layer 的方向 witnesses；計算 consensus tangent 後，把整段 control displacement 當作 coupled system 求解，而非逐點硬轉 heading。移動仍需滿足 cavity/part/source-support/chord/strain 條件。
- **recover_siblings()**：先計算 per-curve residual，建立同 (lock_id, source_component) 的 fault-free donor sets。高 residual curve 先試 macro guide，再找最多六個近鄰 siblings；align_with_sibling() 只借 shaft geometry，不得把 donor 的 follicle/root launch 取代目標 curve 自己的 scalp pin。candidate 必須改善 residual，且 exterior segment length / support 合格。
- **refine_silhouettes()**：以 nearest-exterior envelope 將 crown、distal lock、under-head 等區域的 unsupported shaft 調回合理 shell clearance，同時解決 curvature/segment-length/cavity/part constraints。Windows native、非 Emscripten 且 curve count 至少 4096 時可建立 GpuSurfaceAccel，以 curve descriptors + float4 positions 執行 resident envelope fit；部分結果需要 CPU fallback，其餘仍走 CPU。這是 optional platform acceleration，不能把 D3D11 surface acceleration誤認為 solver 的唯一演算法或 browser WASM backend。
- **resolve_sampling()**：檢查每條曲線的 sampling faults；依序試 finished sampling、residual-angle polish、原始 fitted path、原始 rooted path、同 lock/component 的 sibling donor，必要時重新選同 scalp island 的 root pin；最後對部分 rear paths 做 narrower silhouette refit。Angle polish 可做 terminal-cap reparameterization、bevel insertion、bounded local Laplacian relaxation、control reclamation，所有改動仍要保留 source support、segment gap、cavity/part 與 point-count constraints。
- **reseat_and_pack()**：針對 sparse shell/crown seam/rear regions 找可作 donor 的 nearby samples，在受限距離內 reseat 並重新驗證 path residual / sampling / part/cavity/support；再把 per-curve spans 緊密打包回 d.points，更新 point offsets/counts 與 gather indices。此階段有額外 donor budget，並非無上限補點。
- **clear_and_compact()**：對 explicit scalp/head path 使用 clear_authored_tube() 或對普通 head 使用 clear_curve_tube()；若 tube clearance 需要 trim/adjust，還必須重驗 authored root prefix、scalp approach、source support 和 lower launch。blocked pin/no-clear-prefix curves 會被剔除，並重映射 guide/lock indices、compact point arrays；若剩餘 root/guides 不足則回報 no-groom error。

這裡的 RootedRefinement 是暫時組織 stage state 的 helper aggregate；各方法改寫 GroomDraft 的不同欄位，不能把它當成最終 Hair runtime class。

#### 16.5.9.6 Hair-card strip branch：不同 source representation 與不同 invariants

solve_draft() 允許在沒有 Cards API、explicit scalp 或 neural prior 限制時辨識 source strips。若 strips 存在，root_hair_strips() 直接從 source mesh/material/UV/painted alpha 建立 lanes：
- find_hair_strips() 區分具有 exposed open faces 的真實 hair-card sheets 與 smooth welded UV seams；
- ribbon_chart() / planar_chart() 建立 strip chart coordinates；measure_strip() 找 endpoints/axes；
- slice_strip() 以 transverse coordinate 與原始 triangles 的交會取得 lane sections，保留 barycentric surface references；
- paint_lane() 依 texture alpha/connected painted interval 切 lane；
- sample_strip() 沿 lane arc 做約 5 mm nominal spacing 和 tip taper；
- pin_strip_fibers() 以細分 scalp triangles 建 patch/island，重建 scalp UV atlas 並 bind root data。

這條路徑已有自己的 painted interval、UV chart、sheet continuity、scalp pin 與 lane sampling constraints；因此 postpass 刻意只跑 clearance/compaction。不得把它轉成普通 mesh 的 Flow/geodesic/undercoat 流程，也不能在沒有證據下宣稱它與一般 Hair import 同等重要或已被 Humanoit consumer 使用。

#### 16.5.9.7 Ownership / data layout 需要保留的邊界

| Data | 建立階段 | 生命週期／失效條件 | 不可混同 |
|---|---|---|---|
| Lane / structural lock metadata | build_structural_locks | source topology/flow/routes/part bank 變更時重建 | motion lock ID |
| Macro guide draft | synthesize_clumps | draft stage；在 root master fitting 後轉成 rooted guide | final render fiber |
| Render candidate draft | synthesize_clumps | root batch fitting 消費；source/candidate budget 變更時重建 | GPU-prepacked output |
| Master rooted fiber | fit_root_masters | master route/profile 變更時重建；提供 shaft profile donor | render follower / donor root pin |
| Render batch points/spans | fit_render_batches | batch-local scratch；emit 後複製/轉移到 GroomDraft | original d.points arena |
| Undercoat candidate/path | undercoat_matches + grow_* | 補 coverage；依 follicle/scalp/wall support 驗證 | ordinary visible render candidate |
| Rooted d.curves/d.points | emit_rooted_groom | 之後由 postpasses trim/edit/repack；輸出時才 bake/publish | draft route/geodesic arrays |
| Postpass extras/reference/sibling maps | RootedRefinement | 單次 refine call scratch；每 stage 依最新 fitted paths 更新或失效 | persistent project data |

Future native contracts should express these as plain arrays/spans plus explicit owners and phase transitions. Avoid object wrappers whose destructors implicitly free arrays still referenced by a batch, worker, renderer or output owner.

#### 16.5.9.8 Tests、oracles 與 audit completeness

這批 source file 的 exact SHA / size：

| Source | SHA | Size | Semantic audit coverage |
|---|---|---:|---|
| geodesic_and_clumps.cpp | f359f646a45a8f89879f864d94cb022ffb884c2e | 190,718 bytes / 3,786 lines | Full pinned fetch/function index; selected semantic ranges for build_structural_locks, synthesize_clumps, group_motion_locks |
| strand_rooting.cpp | 9fac5f3406263651cda5ee114c4649e2ee9fd3b5 | 127,277 bytes / 2,536 lines | Full pinned fetch/function index; selected semantic ranges for undercoat, master/render fitting, refill, emit, root_groom and strip branch |
| strand_root_fitting.cpp | 22a5332d167c60d784b9e7c940748238a1009a37 | 203,455 bytes / 3,892 lines | Full pinned fetch/function index; selected semantic ranges for profile/stream repair, root route, fit_fiber, bind_fiber and compact_fiber |
| precision_postpass.cpp | 0f6b05f07cce4d7465036daa2fe679e4215b9850 | 162,194 bytes / 2,996 lines | Full pinned fetch; all six RootedRefinement stages, CPU envelope/tube helpers, stage ordering and output packing semantically read in §16.5.9.9; cross-TU helpers/parity still pending |

No native test/build/runtime/benchmark ran. A useful future independent-oracle list is: deterministic lane grouping under shuffled input; structural-lock vs motion-lock ID invariants; area-uniform scalp triangle sampling; root-pin/gather boundary invariants; stream_u strict monotonicity and arc reparameterization; fit_fiber section arc-length convergence; chord/cavity/support predicates against exhaustive surface references; compact_fiber geometry error/fillet invariants; master/follower root independence; batch compaction offsets; comb energy/residual change; sibling donor selection determinism; CPU vs D3D11 envelope-fit parity; sampling repair termination/control ceiling; tube clearance preserve-root guarantees; strip branch UV/alpha seam invariance. These are design specifications, not executable tests or claims of expected pass.

**Hair remains PARTIAL.** The listed large AnyHair translation units were fetched fully. precision_edits.cpp and precision_postpass.cpp now have all in-file function bodies semantically reviewed (§16.5.9.9 and §16.5.10.7); geodesic_and_clumps.cpp, strand_rooting.cpp, strand_root_fitting.cpp and facial_hair.cpp still have selected-range semantic coverage. Helper headers, full SIMD/scalar branches, complete exception/allocation/thread behavior and all consumer/output relationships remain open. No Numanoit implementation was started; global SOURCE_DECOMPOSITION_PLAN.md §8 gate remains CLOSED.

Pinned source links:
- [AnyHair solve orchestration](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/c_api.cpp)
- [structural locks and clump synthesis](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/geodesic_and_clumps.cpp)
- [root construction and hair-card strip branch](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/strand_rooting.cpp)
- [root fitting and constrained compaction](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/strand_root_fitting.cpp)
- [rooted postpass](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_postpass.cpp)



#### 16.5.9.9 RootedRefinement 全 stage 語義、sampling recovery 與 D3D11 envelope backend

本節依固定 AnyHair v1.3.0 commit `77e1a58f20c695d42f1124364e97740c1180e09f`，補足 §16.5.9.5 的 RootedRefinement 摘要。已逐段讀完 `precision_postpass.cpp`（2,996 lines / 162,194 bytes）與 `gpu_surface_accel_d3d11.cpp`（1,549 lines / 58,387 bytes），並讀取 GPU interface/header、C API caller 和代表性 integration tests。這表示本輪對列出的 stage body 有 source-level semantic coverage；不等於整個 Hair dependency graph、所有外部 helper、native error/resource behavior 或 CPU/GPU numerical parity 已閉合。

**真實 caller 與 state owner。** `c_api.cpp::refine_draft()` 的 pinned caller 將 `open_ahoge_tips → snap_bang_rim → bridge_crown_gaps → root_groom → shaft radius ceiling → refine_rooted_curves` 依序串接。前四個 draft/root stages 依序讀寫 `GroomDraft`；最後一個建立單次呼叫的 `RootedRefinement` work aggregate，持有對 `SourceAnalysis`、`FlowAndFeatures`、`GeodesicField`、`SolveOptions`、`GroomDraft` 的 reference，並建立每 curve 的 `Extra`、batch、reference、sibling map 與 point-budget state。這些不是 persistent per-strand objects：在函式返回時，工作 aggregate 與其 scratch vectors 隨本次 solve 結束；最終有效幾何寫回 `GroomDraft::curves/points`。

**fit_and_comb。** Macro guides 先以 part-bank-aware 的 5 mm spatial cells 建立 `CrownFlow` reference，再為 render paths 依 guide identity、`stream_u`、support face/flow、outward normal 和 bank 建 per-path reference。Fitting 每批最多 192 curves；undercoat、thin-tier 和 authored-shell path 依 predicate copy-through，其餘各自進入 `CurveRefiner`。初始 fitting spacing 依 parent count 在 14–24 mm 之間決定；若估計 points 超過 budget，且第二次較疏重算仍有預算空間，才以 25 mm spacing retry。其後做四輪 crown comb：在約 4 mm local cells 中按 flow mode 累積方向 witnesses，以 support component、surface normal、bank 和 tangent agreement 排除不相容 witness；每個 point 的位移不是獨立硬轉方向，而是對局部 coupled scalar system 求解，再依 normal / total movement envelope、parting、cavity、segment length 和 source support 驗證。Root/launch 區域有較小的 displacement cap。這裡應分離 guide-reference builder、spatial witness gather、direction consensus、per-curve displacement solve 與 candidate validator。

**recover_siblings。** 先對 fitted curves 計算 residual，再以 `(lock_id, source_component)` 分組可用 siblings。只有 residual 高於約 1.02 的曲線才建立 recovery proposal；先試其原 master guide，再試最多六個近鄰 sibling donors。Donor 只提供 shaft geometry，不應覆蓋目標 curve 的 scalp pin/root identity；braid bundle、authored shell、source component、cavity/part 和 source support 都有額外限制。被接受的是 candidate path，不是 donor object 或 donor lifecycle。

**refine_silhouettes。** CPU `fit_envelope` 將每段 chord 的 1/4、1/2、3/4、終點作 envelope probes，對 unsupported span 施加 surface-normal/radial correction；每個 proposal 同時受 root immobility、位移上限、part/cavity、曲率角及 exterior segment length 限制。Dirty-segment version tags 用於略過未變動的 segment。遇到無法收斂時，不任意保留半成品，而是搜尋可通過 tube/support 檢查的 prefix 或拒絕 proposal。完成 silhouette fitting 後，仍可能接著做 residual-angle polish、crown reseat、unsupported-tail release、folded-tip release、distal continuation、peer-supported return release、compact crown return trimming、short-crown tip seating、raised crest rounding/fairing 或 feather-terminal repair；這些都是不同 predicate 驅動的 sequential edits，不是一個泛用 smooth pass。

**resolve_sampling。** Sampling repair 先對每條非 authored-shell curve 檢查 `sampling_fault`；順序是已完成 path、`finish_sampling`、residual-angle polish、fitted path、原始 rooted path，接著才嘗試 sibling alignment。Sibling pool 依 lock/source component 建立；局部嘗試最多 12 個候選。若仍失敗，會先檢查末端 fault 是否可安全 trim，再進入全域 unresolved recovery。全域 donor 集合只包含當時 fault-free paths，並按 13 mm root cell 建索引；candidate 要求同 source component、braid/updo/stem-routing 類別一致，root/tip/中段 gap 各有硬上限，score 才加 lock/feature penalty。Recover 成功的 row 會在後續查詢前重新登記成 donor。Explicit scalp + closed head 下，不會因找不到 donor 就任意合成新的 root；非 explicit scalp 才可能改試同 donor 的 root-shift/pin path。此處 donor ordering、in-place row mutation 與 index invalidation 是實際演算法語意，不能簡化成「找最近曲線」。

**reseat_and_pack。** 只對特定 rear/crown seam shell samples 建立局部候選；使用 7.7 mm shaft spatial cells、約 1.8 mm shell-cell occupancy 與有界 donor budget。對每個 exterior sample，先統計已覆蓋的不同 rows，再選 source component 相同、outward normal 足夠一致且 root/join 附近有可移動弧長的 strand。沿 arc station 形成 bell-shaped/eased displacement，檢查 parting、cavity、sampling、curve residual、source span support 與 open-head guard；每條 curve 最多 reseat 一次。最後重新計算 point count，超過 `INT32_MAX` 就回報 `MTG_LIMIT_EXCEEDED`，否則按 row 順序將各 curve path 緊密 pack 回單一 point array，重寫 offset/count/gather-end。這是有條件的 coverage repair + array compaction，不是壓縮編碼。

**clear_and_compact。** 只有輸入含 explicit head 或 explicit scalp 時才進行最後 tube clearance。Explicit scalp 或 open explicit head 走 `clear_authored_tube`；普通 closed head 走 `clear_curve_tube`。每條 curve 獨立產生 clearance status/keep-prefix；authored-shell path 被調整/裁短後，還要重驗 root prefix、scalp approach、parting、cavity 與 source span support。Explicit scalp 情況另驗證 lower launch，並計算 invalid pin/contact launch/surviving root diagnostics。若出現 blocked pin/no-clear-prefix 或 trimming，會按保留下來的 guide 再建立 guide/lock remap，移動 packed point spans、更新 curve offsets/counts、截短 gather index，並刪除失敗 render/guide rows；若剩餘資料不構成完整 groom，回傳 `MTG_NO_GROOM`。因此 output remap 是 clearance 後置資料操作的一部分，並非 renderer 的工作。

**D3D11 GPU branch：host 與 shader 都不是透明的函式替換。** `refine_silhouettes` 在 `_WIN32 && !__EMSCRIPTEN__` 且至少 4,096 curves 時，才嘗試 `GpuSurfaceAccel::create`。Backend 另建 D3D11 device/immediate context，動態載入 `d3d11.dll`、`d3dcompiler_47.dll`，要求硬體 device，先試 feature level 11_1，再試 11_0；HLSL 編譯目標為 `cs_5_0`。Shader source 內嵌於 C++，DXBC 可依 FNV-1a64(source + entry + flags) 存入 `LOCALAPPDATA`，否則 `TEMP` 下的 `AnyHair/dxbc_cache`；這是 binary shader cache，不是 Numanoit project data。

- `GpuBvhTri` 為 64 bytes，`Bvh4Node` 為 128 bytes；`GpuCurveDesc` 和 `GpuCurveResult` 各 16 bytes。Host 先把 immutable exterior/cavity BVH4 nodes/triangles 建成 structured SRV；每次 envelope call 再建立 descriptors、input/output structured buffers、UAV 和 CPU-readable staging buffers。
- `CS_NearestExteriorBatch` 每 query 64 threads，對 BVH4 做 nearest-triangle traversal；`CS_FitEnvelopeResident` 每 curve 一個 32-thread group，curve controls 暫存於 groupshared arrays（上限 64），在 GPU resident 狀態中執行多輪 local relaxation，避免每輪往返 CPU/GPU。
- Shader 內部仍明確實作 triangle closest-point barycentric calculation、AABB distance、cavity segment ray/triangle tests、piecewise-linear parting lookup、surface correction、tangent bend projection、chord clamp、segment/cavity validity 與 peak-turn checks。它不只是把 `std::vector` 或 C++ class 移到 GPU。
- `GpuCurveResult::packed`：bits 0–15 表示 passes；bit 16 modified；bit 17 needs_cpu；bit 18 valid_geom。Distal tube containment 需 CPU 雙 ray 判斷時，shader 設 needs_cpu；GPU host 只在 needs_cpu row 再呼叫精確 CPU `fit_envelope`。Invalid geometry 不被接受；host 不把 invalid result 寫回 path。
- Backend 遇到 open explicit head、parting knots 超過 64、device/library/compiler/compile/upload/resource/dispatch/map failure 等情形會拒絕或回報 false，外層改由 CPU 路徑繼續。Shader 和 CPU 的 operation order 不同，GPU 以 32-thread parallel proposal/同步 barrier 更新，CPU 使用 sequential loops + versioned dirty segments；相同閾值不構成 bitwise/numerical equivalence proof。
- Host D3D11 runtime 使用 process-wide mutex 保護 shared context；device 以 `D3D11_CREATE_DEVICE_SINGLETHREADED` 建立。Runtime 是 `static` pointer 指向 heap-allocated singleton；shader/device/context 和兩個 constant buffers 維持 process lifetime。每個 `D3D11SurfaceAccel` 持有 immutable BVH buffers/SRVs；GPU query I/O buffers 會擴張重用；resident envelope call 的 temporary buffers/staging 由 local COM owner 在呼叫結束時 Release。每次 readback 後 unbind SRV/UAV/CS；map/dispatch failures 亦有相應 unbind 路徑。
- Interface 還宣告 `nearest_exterior_batch`，其 64-thread query shader、query/result/staging buffer grow-and-reuse 機制已存在；本輪尚未閉合它在 pinned upstream 全 source tree 的實際 caller，因此不將其列為 Humanoit 已使用的必要行為。

**對 Numanoit 的重要限制。** Numanoit `WORKING_RULES.txt` 限定 D3D11 immediate-context 操作權屬 renderer owner thread；AnyHair accelerator 則自行建立 context，透過 mutex 從 solver/backend 呼叫。不能直接照搬其 worker-call architecture；應先決定 GPU compute 是否由 renderer owner thread 排程，或採用經審核的 command-list/CPU path。Shader-model、buffer layout、BVH traversal、fallback contract 可作演算法研究資料，但 AnyHair 的 dynamic DLL loading、device lifetime、shader cache 路徑和 readback policy 不是 Numanoit 既定設計。

**Test surface / oracle status。** 已讀取 pinned `tests/test_v010_unified_cpp.py` 中 explicit scalp/head contact clearance、root barycentric/UV pin、gather index、exterior chord 及 curvature checks；`tests/test_front_auto_bvh4.py` 中 BVH4/open-head/crown root tests；`tests/test_groom_contracts.py` 中 native field/ABI ownership contracts。這些提供 output-level integration/contract evidence，但在本輪檢查的 tests 中沒有找到專用 CPU-vs-D3D11 envelope parity test，也沒有直接測量 HLSL intermediate states 的 readback oracle。所有 test sources 僅閱讀，未執行；不能宣稱 GPU path 已被測試通過。

Exact pinned blobs:
| File | Blob SHA | Size / lines | Coverage |
|---|---|---:|---|
| `native/src/precision_postpass.cpp` | `0f6b05f07cce4d7465036daa2fe679e4215b9850` | 162,194 bytes / 2,996 lines | All six RootedRefinement stages, envelope/tube helpers, final stage ordering and output compaction read |
| `native/src/gpu_surface_accel.hpp` | `d4f2f3d6c656fa36467c9727849176f9a1cdc279` | 2,722 bytes / 80 lines | POD ABI, GPU interface, failure/fallback conditions |
| `native/src/gpu_surface_accel_d3d11.cpp` | `f5f6a891630202076656ce06030c8081d8d505ee` | 58,387 bytes / 1,549 lines | HLSL nearest/envelope kernels, D3D11 runtime, upload, dispatch, staging, cache, COM ownership |
| `native/src/groom_internal.hpp` | `6b012029c6385b79d412d2486526bc8b8daf1d18` | 41,719 bytes / 995 lines | Draft POD/source context/interface boundaries read in selected ranges |
| `native/src/c_api.cpp` | `ba70e5d332963ade4e53c4538f475620cfca6c00` | 93,588 bytes / 1,864 lines | refine_draft caller range read; other API entry/error paths remain selected-range |
| `tests/test_v010_unified_cpp.py` | `f8e787a9ddf261f419cc287cf4235f52ddf10e26` | 69,573 bytes / 1,177 lines | Root/contact/sampling/output integration checks read |
| `tests/test_front_auto_bvh4.py` | `9d50baa4a83c255dbdd3132b93e7e66812c1d182` | 15,154 bytes / 326 lines | BVH4, open-head and crown integration checks read |
| `tests/test_groom_contracts.py` | `676012c3476dd82958fa12a751c3cd39f94f2da7` | 50,070 bytes / 870 lines | Architecture/ABI/field ownership contracts read |

Pinned sources: [precision_postpass.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_postpass.cpp), [gpu_surface_accel.hpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/gpu_surface_accel.hpp), [gpu_surface_accel_d3d11.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/gpu_surface_accel_d3d11.cpp), [c_api.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/c_api.cpp).

**尚未閉合。** `RootedRefinement` 的 stage bodies 及其 CPU/GPU envelope implementation 已讀；但 `precision_postpass` 所依賴的完整 `CurveRefiner` internals、parallel_ranges backend、所有 scalar/SIMD query parity、exception/allocation overflow、GPU call scheduling、所有 C/WASM/Cards consumers 仍未完成跨檔案閉合。這一節不等於 Hair solver 完成。

### 16.5.10 AnyHair pre-root precision edits、CurveRefiner 與 Facial API 分流

本節把 §16.5.9 中仍然抽象的 precision edits / curve fitting 往下拆，並確認 AnyHair facial solver 與 Humanoit portrait facial fibers 是兩條不同路徑。固定 AnyHair v1.3.0 pin：77e1a58f20c695d42f1124364e97740c1180e09f；Humanoit pin：b802c2a8429c640fa871c23e3491e76a5778f9f4。以下大型 translation units 均已完整 fetch，並以 pinned blob SHA 固定；語義檢查仍只涵蓋本文標示的 selected ranges，不能視為逐行完整 audit。

#### 16.5.10.1 Rooting 前的 draft edits 不是 renderer effects

ordinary mesh path 在 root_groom() 前會依序套用 open_ahoge_tips()、snap_bang_rim()、bridge_crown_gaps()。這些函式改寫的是尚未 rooted 的 GroomDraft path/point spans；不是 shader deformation，也不是 Hair Studio runtime 的 brush edit。

- **open_ahoge_tips()**：先檢查 ahoge path 的 return-cut / hook topology，保留 stem/root 與受保護的 crest controls，只重新處理 descending tail。其目的在解除不合理的 tip return，而不是無條件把曲線端點延長。
- **snap_bang_rim()**：先從符合單調高度條件的 rim knots 建立 RimSpline；只處理指定 bang feature、非 macro-guide、非 stem-routed 且有足夠 controls 的候選。對 tip 做 spline fitting 時仍受到 source component / surface support 與 curve kind 限制。
- **bridge_crown_gaps()**：CrownContinuations 以 crown guides 建立 spatial hash（source cell pitch 約 18 mm），為 broken measured-cap fragments 查找 downstream continuation；候選需比較 gap、direction、outward orientation、source component、part bank 與 support，並以三個 handoff stations 連接。另一條候選路徑從 scalp/part 附近建立受限 seeds，再驗證 surface support、covered mask、cavity/part barrier。它不是以最近端點做直線 stitching。

這些 edits 具有不同的輸入索引、局部幾何限制與失敗回退；未來 native decomposition 應把 ahoge return recognition、bang rim spline construction、crown spatial index、candidate scoring、supported handoff construction、draft span rewrite 分開。不能以一個泛化的 post-process flag 取代它們。

#### 16.5.10.2 CurveRefiner 是受約束的幾何 fitting kernel，不是通用 spline class

\`precision_internal.hpp\` 中的 CurveRefiner 保存對 SourceAnalysis 與 GeodesicField 的參照，以及 mm 單位、ArcStations、輸入／工作路徑、proposal/comb buffers、measure/bending/diagonal/lower/second/return-reach arrays、controls/sites 與候選 chord table。它同時保留 return support、barrier clearance、span fitting、motion limiting 等 predicate。這些是單次 path refinement 的 scratch state，並非持久化 groom object。

已讀到的主要 internal stages 包含：

- trim_return / remove_repeated_stroke：辨識並裁去不合理 return stroke，保留允許的 braid/updo coil 等特例。
- fit_bends / relax_elastic：依 path curvature、bend allowance 與支持條件，建立曲線彎曲 proposal，並對多個 control 的位移作 coupled relaxation。source 註解指出 elastic bending system 會形成 banded structure；對 XYZ 三個座標使用同一組 scalar solve，而不是逐點獨立地把 tangent 旋向目標。
- choose_stations / relax_controls：以 arc measure、physical bend、curvature density 與 chord error 選擇輸出 controls；必須同時符合 root-prefix/gather 控制點上限、最小間隔、barrier、shell span 與 segment constraints。離散 station selection 會在必要時配合 control relaxation，而非單純等距 resample。
- redistribute_residual_chords / fair_residual_bends / redistribute_long_strand / relax_emitted_bends：輸出後再次調整長 chord 與殘留 bend，使控制點分佈不因前面減少 controls 而產生過大的局部幾何誤差。
- roll_part_launch / round_supported_corners：特別處理 part launch 與受 surface support 的角點 fillet；圓角必須通過 chord-length、part crossing、barrier 與 exterior support 檢查。
- filter_residual / expand_bending_span：在保留原始 root/gather prefix、surface lane proximity、part/cavity/barrier 與 return support 的前提下，嘗試不同的 filter width / station allocation，修復剩餘 strain。

已讀取的 CurveRefiner::run() 主流程可概括為：

\`\`\`text
clamp gather boundary
  -> ArcStations / prefix / suffix metric
  -> trim return and repeated strokes
  -> build supported crown/flow comb targets
  -> bounded Jacobi relaxation
  -> elastic relaxation + bend fitting
  -> measure curvature / bend / chord error
  -> choose discrete control stations
  -> relax controls and emit
  -> residual chord / long-strand / bend repair
  -> part-launch roll / supported corner rounding
  -> enforce monotone stream_u
\`\`\`

其中 root-prefix 可能被明確保留；其餘 suffix 才可按 fit budget 重取樣。輸出 stream_u 起點固定 0、末端固定 1，並由後向前使用 nextafter 保證嚴格遞增。這個參數化不等同於簡單的 control index / (count - 1)。

**重要限制：**目前已讀到 run() 與部分 helper 的關鍵區段，但 fit_bends、relax_elastic、choose_stations、relax_controls、部分 filter/recovery helpers 的全部數學細節和退化條件尚未閉合。此處是 stage decomposition，不是足以直接重寫的完整演算法規格。

#### 16.5.10.3 Facial grooming 是 AnyHair 的獨立 solver API

AnyHair 的 \`wasm_api.cpp::mtg_wasm_solve_facial()\` 是獨立 export，接收 facial mesh、triangle UV/color、base texture、normal texture、optional base scalp、optional collider，以及 preset / flags / guide/render counts / points per curve / seed / forward-up axes / thread count / length-density-width / launch / clump-frizz-curl / edge feather / mouth setback 等參數。它建立 \`MtgFacialGroomConfig\`，再呼叫 \`solve_groom_session()\` 的 facial-config 路徑；\`facial_hair.hpp::solve_facial_hair()\` 回傳 own-buffer \`GroomStorage\`。

selected ranges 顯示 facial solver 有自己的流程：
1. 將 mesh 建立獨立 topology/frame，決定 closed-volume 或 open-shell。
2. 建立 facial field，辨識 mouth region。
3. 由 explicit base scalp 或 inferred skin 建立 binding surface；optional collider 與 closed-volume sculpt BVH 另行建立。
4. 依 surface area 做 deterministic guide/render candidate distribution，先 dart-throw 建立通過 clearance 的 guide spines，再建立 parent relationships。
5. 依 guide parent 生成 followers；grow() 對各 fiber 做 facial-specific length/density/width/curl/frizz/clump/launch and mouth-clearance handling。
6. 以 batches append curve/point channels，產生 facial-specific color、radius、volume-depth、AO、surface/ribbon normal 等 output。

此 API 的 domain 是 beard / mustache / peach-fuzz 等 facial fibers；它不等於 scalp head-hair 的 Flow → geodesic → structural lock → clump → scalp-root pipeline。也不能只因二者都回傳 GroomStorage 就視為相同 schema/constraints/consumer。

#### 16.5.10.4 Humanoit portrait facial fibers 是另一條實際路徑

Humanoit pinned \`src/portrait/facial-fibers.js\`（427 lines）有自己的 \`facialFibers()\` composition：
- 來源來自 \`beard-sites.js\`、\`face-groom.js\`、\`groom-regions.js\`、\`fiber-contact.js\`、\`fiber-ribbon.js\`、\`surface.js\`、\`fidelity-settings.js\`、\`fiber-pose.js\`、\`fiber-light.js\`、\`facial-roots.js\`。
- \`localPaths()\` 對每個 root 積分 varying unit heading，於 segment midpoints 更新方向以維持要求的弧長，並把 center/transverse radius cache 成 typed-array path；局部 edit 時只重用仍對應同一 root object 的 contiguous runs。
- \`distantSkin()\` 使用分層 spatial hash / horizon samples 搜尋遠近 roots 的遮蔽／間距關係；\`build()\` 組織 roots/followers/rings/dots，\`paint()\` 更新 ribbon vertex channels。
- pose 可走 GPU \`gpuPose()\` 或 CPU \`poseCPU()\`；後者會按 local face frame、clearance、lift 和 neighboring geometry 更新 paths。
- \`facialFibers()\` 管理 per-layer geometry/material/state、update/hide/dispose 與 rendering lifecycle。

Humanoit pinned tree 搜尋 AnyHair 的 \`mtg_wasm_solve_facial\`、\`mtg_solve_facial_groom\`、\`FacialGroomConfig\` 等 symbols，沒有發現直接 caller；目前可確認的 portrait facial path 是 Humanoit 自己的 Three.js / typed-array implementation。這個 negative search 只能支持「目前 pinned Humanoit tree 未找到 direct AnyHair facial consumer」，不能推論 AnyHair facial API 在其他應用或未追完的動態載入路徑絕對無用。

#### 16.5.10.5 Source pins、semantic coverage 與剩餘工作

| Source | Pinned blob SHA | Size | 本輪 semantic coverage |
|---|---|---:|---|
| \`native/src/precision_edits.cpp\` | \`bfe110d5a7f5dba8bbecbe9c7bc46ec0b22222a9\` | 108,769 bytes / 2,139 lines | Full pinned fetch；all function bodies semantically reviewed, including bang/ahoge, CrownContinuations, crown gap generation and all terminal/return repairs；cross-TU helpers remain pending |
| \`native/src/precision_curve_refiner.cpp\` | \`1bd9db806de8b6e6a3d147c1721fed7b1902b999\` | 139,804 bytes / 2,640 lines | Full fetch/index；run/recover/resume_bending、fit_bends、relax_elastic、choose_stations、relax_controls、residual chord/bend repairs、corner/part-launch repair 與 supporting predicates 已作 method-level semantic review；完整 TU closure 仍未完成 |
| \`native/src/precision_internal.hpp\` | \`ed528ebad99929e85f5fbe2d2dd9b53de20c8cb0\` | 21,336 bytes / 439 lines | Full fetch；CurveRefiner scratch fields and method boundaries inspected |
| \`native/src/facial_hair.cpp\` | \`d2f63b7a6051e41de6f6dca2c25de11f68852fb6\` | 107,596 bytes / 2,109 lines | Full fetch/index；entry, field/skin setup, guides/followers, batch output ranges inspected |
| \`native/src/facial_hair.hpp\` | \`c61605795e371d3d3c521eb3e3a5a0d01b738b41\` | 450 bytes / 15 lines | Full header read |
| \`native/src/wasm_api.cpp\` | \`9bfdc56e8571ff91afeb8a8f9fd50e63204cc590\` | 86,096 bytes / 1,733 lines | Full fetch/index；mtg_wasm_solve_facial wrapper selected range inspected |
| Humanoit \`src/portrait/facial-fibers.js\` | \`f00dae6433fe03aee21ff634958d228dde3f6c0d\` | 17,477 bytes / 427 lines | Full source read；local path/build/pose/paint/lifecycle function map inspected |

本輪已補 CurveRefiner 核心 helper 與 support/query primitive 的 method-level semantics（詳見 §16.5.10.6），但未將整個 precision_edits.cpp、precision_postpass.cpp 或 facial_hair.cpp 標記為完整 semantic closure。仍需補齊 precision edits 全部 candidate/fallback logic、facial solver 所有 field/skin/collider/grow helpers、facial output consumers、各 solver branches 的 exception/thread/allocation behavior、scalar/SIMD parity 與 independent oracles；facial-specific native tests 仍未執行，也沒有執行任何 C++/WASM build 或 runtime comparison。

Hair remains **PARTIAL**；本節沒有把 AnyHair facial API 擴張成 Humanoit mesh-import requirement，也沒有從目前未找到 consumer 的事實推論可直接刪除 upstream source。Global \`SOURCE_DECOMPOSITION_PLAN.md §8\` implementation-readiness gate remains **CLOSED**；沒有建立 Numanoit production C/C++/HLSL/Win32/D3D source。

Pinned source links:
- [precision draft edits](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_edits.cpp)
- [curve refinement kernel](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_curve_refiner.cpp)
- [curve refinement state contract](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_internal.hpp)
- [facial solver implementation](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/facial_hair.cpp)
- [facial solver declaration](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/facial_hair.hpp)
- [facial WASM adapter](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/wasm_api.cpp)
- [Humanoit portrait facial fibers](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/portrait/facial-fibers.js)

#### 16.5.10.6 CurveRefiner method semantics、source-support predicates 與可去物件化的資料模型

本節將前述「受約束 fitting」再向下拆到資料表、scalar geometry helpers 與實際 caller。Source 固定為 AnyHair v1.3.0 commit 77e1a58f20c695d42f1124364e97740c1180e09f；以下不是把 C++ method 名稱機械改成 C 函式名稱，而是辨認其輸入狀態、scratch ownership、幾何條件與可驗證的更新規則。

**Caller 與生命週期。** precision_postpass.cpp 的 RootedRefinement::fit 階段，以 batch 為單位建立一個 CurveRefiner，於 batch 內逐條曲線重用其 scratch，輸出到該 batch 自己的 packed point/span/join arrays。recover_siblings 的 parallel range worker 各自建立 CurveRefiner 與 proposal vector，讀取已完成的 fitted paths，再寫入各自 curve row 的 extra result。fit_and_comb 會對局部 trial 呼叫 resume_bending；recover_siblings 呼叫 recover；尾端 sampling recovery 可重新呼叫 run，而 resolve_sampling 另外呼叫 sampling_fault / finish_sampling。因此應將「單曲線演算法狀態」與「batch/worker/output ownership」分開；CurveRefiner 本身不是全域服務，也不是每個 Hair strand 的永久 domain object。

**資料模型與狀態攤平。**

| 現有欄位／型別 | 實際語意 | Native 設計時應保留的資料責任 |
|---|---|---|
| SourceAnalysis、GeodesicField、mm | 只讀 source geometry、support/query 索引、geodesic progress、canonical millimetre scale | immutable source-context + 明確單位，不複製到每條 curve |
| ArcStations::distance | 對 DraftPoint path 累加相鄰 Euclidean chord 的弧長表 | float array + count；只由指定 path 版本建立，修改 path 後必須重建 |
| authored | 修改前的固定路徑快照；limit_motion、位移 envelope、return support 以它為基準 | 不可變 position/sample/radius/depth/stream_u slice |
| work、proposal、comb、comb_target、measure、bending、diagonal、lower、second、return_reach | 局部可修改站點、Jacobi proposal、flow heading、目標偏移、物理弧長/曲率 metric、linear-system bands 與回返支撐距離 | caller-owned scratch arrays；每個欄位記錄 capacity、有效長度、單位及初始化範圍 |
| controls、sites、incoming | emitted control sequence、work-site index、每 endpoint 的 12 種 predecessor chord 候選 | packed index/control arrays；DP 狀態以明確索引存取 |
| DraftPoint | position/outward/support(face+barycentric)/radius/volume_depth/stream_u 的複合記錄 | 可保留 AoS input/output ABI；計算熱區可拆 SoA，不可丟失 support identity 與 stream mapping |
| preserve_return_support | 是否計算並驗證 authored return-contact envelope | per-solve flag，明確由 ribbon/braid/updo policy 決定 |

這些欄位顯示 CurveRefiner class 主要是「持有 immutable references + 暫存陣列 + 一組有序 operation」。不需要在 C11 中模擬 C++ class、method dispatch 或 per-strand heap object。可行的設計方向是：一份共享唯讀 SourceGeometryContext；一筆明確 CurveInput/CurveOutput span；一個可重用 CurveWorkspace（各陣列以 caller-supplied memory 或單次 arena 配置）；每個 operation 以 context、input slice、workspace、output slice 作為顯式參數。這只是資料責任提案，容量、對齊、溢位與 allocation failure contract 尚未簽核，不能直接視為 implementation spec。

**輸入重取樣與主流程。**

1. run 將 scalp gather end clamp 到 [1, path_count-2]，依 path 的累積 Euclidean arclength 重取樣：prefix 基準間距 5.5 mm；suffix 基準 pitch 在 3.58/4.5 mm 間選擇，取決於外部弧長相對 skull radius。首尾 DraftPoint 保留原值。stem-routed、braid、updo coil 等分支不共用所有 return-trim 規則；非 ribbon 且非 braid/updo coil 才執行 repeated-stroke removal。
2. authored=work 建立本輪 fitting 的 immutable lane。非 ribbon、無 braid 且非 updo 的路徑另外建立 return-support reach。若有 crown direction，先將 direction/normal 沿 stream_u 插值，整合每個連續 crown run 的 heading correction，再扣除平均 drift，讓局部 run 旋轉而不整段平移；每個 correction 需先經 parting/cavity/exterior support 檢查。
3. 六輪 Jacobi proposal 以相鄰 chord 長度權重混合 midpoint，使用 bend density 與 distal/interior allowance 計算 excess；較嚴重的 bend 會引入兩格鄰點的修正。每個候選先經 authored-lane displacement 與 normal-distance clamp，再要求 return support、barrier、parting 與 exterior support 均成立，最後按 alternating parity 更新，避免同一輪兩側邊同時使用未接受的位置。
4. relax_elastic、fit_bends 之後，系統建立 physical length/turn metric；crown、distal lock、一般 strand 使用不同 bend/pitch 權重。prefix count 至少 2 且不超過 max_gather_controls=8；外部 suffix 最少滿足 24 mm chord ceiling 的基本數量，整體受 max_curve_controls=56 限制。這個 56 是中途 fitter 的 control cap，不是最終 packed output 一律不超過 56 的保證。
5. station selection 先嘗試一般 DP lattice，必要時再走 tight-budget 變體；之後還有 chord certification、插回 witness station、control relaxation、residual repair。非 ribbon 再進行 residual bend fairness 和 part launch roll；最後再做 coupled emitted-bend relaxation 與 chord redistribution。輸出端固定 stream_u 首值 0、末值 1，並由尾向頭用 nextafter(next,0) 強制嚴格遞增。stream_u 是沿 authored/master path 的參數，不等於 control index，也不能在刪點後單純重設成等距 index。

**核心幾何 fitting helpers。**

- fit_bends 只處理 non-ribbon 路徑。它以 turn per physical span 找局部高彎曲視窗，從半徑/視窗候選中建構 cubic-like span；候選必須同時滿足 endpoint/tangent 方向、最大位移、距 authored polyline 的 lateral envelope、normal displacement、component support、parting/cavity/barrier 與 bend peak 限制。它是在 lane envelope 內重建角點，不是自由 spline fitting。
- relax_elastic 將高於 interior/distal bend-density threshold 的區段轉成 positional correction。三個座標共用同一個 pentadiagonal system factorization；root 與 tip 是固定邊界。更新採 alternating parity，並逐點檢查 displacement、part/cavity、barrier、same-component exterior support、normal reach 與 return support。此處的 matrix bandwidth 來自二階差分耦合，並非任意 dense solver。
- choose_stations 在有序 station lattice 上做動態規劃。候選 edge 最多跨 12 個 source stations，需滿足 root/exterior 不同的 chord 下限/上限、arc length、line deviation、barrier；cost 包含 pitch deviation、geometric deviation、curvature/cosine penalty 與 distal curl 未有 exterior witness 的 penalty。每個 DP state 保存前一個 endpoint、chord count、prefix count；backtrack 得出 sites。tight-budget 是獨立的 cost/threshold 變體，不是等價的簡單減少 sample 數。
- relax_controls 對 DP 結果做多輪 alternating local correction，修正 turn cap 與短弧多重彎曲；解算梯度只涉及局部相鄰控制點，line search 依序縮小步長，並以 segment length、barrier、parting、source support、authored motion envelope 作可行性檢查。
- redistribute_residual_chords 與 redistribute_long_strand 是兩個不同的修復器：前者在局部視窗內重新配置 arc stations，必要時從直線段借 control budget；後者只有發現 chord 超過 26 mm 時才對 suffix 做較全域的 arc/angle-density redistribution。兩者都必須保留 root/gather/tip 語意和 geometric support，不能合併成 uniform resample。
- round_supported_corners 使用 CircularSpan 的有限半徑圓弧替換可容納的尖角；radius 由轉角與兩側可用 chord 決定，候選半徑需滿足 minimum radius、segment length、control/gather budget、barrier、parting 及局部 exterior witness。不可行時保留原角，不會無條件切角。
- roll_part_launch 是 part seam 專用入口修復：從 seam tangent/slope 建構 lift arch，以 20 probes 的 length/turn metric 取 4–8 個 stations；必須在 scalp 上方、沿指定 bank 單調離開 part，通過 exterior edit support 與 cavity barrier，並保留/重接既有 stream mapping。其條件不適用於一般 strand 或 ribbon。
- recover 在原 residual score 大於 1 時最多跑兩輪 local repair：supported-corner rounding → recovery-mode fair residual bends → chord redistribution → long-strand redistribution → emitted-bend relaxation。候選只有在 score 有實質改善，且正向與反向都留在原始 lane envelope、外部 chord [2,26] mm、barrier/support 有效時才被接受。之後仍不合格才呼叫 filter_residual 與最多兩輪 expand_bending_span。
- filter_residual 沿弧長對 polyline 的 velocity-change 做有限支撐 cubic smoothing；兩端以 odd reflection 固定端點行為，prefix bend 低時可完全保護 scalp prefix。不同 kernel width、target turn、spacing 逐一生成候選，再以雙向 lane envelope、surface support、part/cavity/barrier 和 residual score 淘汰。
- expand_bending_span 依局部 bend activity 判斷在哪些 chord 插點，只有在 control cap 已滿時才嘗試從幾乎直線且可直接 bridge 的 span 刪點騰空間；新控制仍需通過位移、chord、parting 與 residual 改善條件。
- relax_emitted_bends 將所有位置先轉成 mm 數值，建立局部三維約束 least-squares system，half-band=14；目標包含單點轉角、2/3-turn 短窗與 chord range。用四級 line search，並做 chord projection；recover 模式可 slide contact，若整體步長無法改善，才退化為逐控制點的 projected motion fallback。只有最後位移達 0.001 mm 的控制才寫回。

**Residual 判定不是單一「平滑度」分數。** curve_residual 取多個違規比例的 maximum：exterior chord 超過 26 mm、低於約 2 mm、turning angle 超過約 0.734 rad、短距離 2/3-turn 累積角超標；physical mode 再加入 interior/distal 的 turn-per-mm cap。score ≤1 只代表這些離散幾何條件符合，不代表 source appearance、render quality 或整條 grooming workflow 已達 parity。

**底層 support/query primitive。**

- Vec3f 是三個 float 的 POD；dot 是三項乘加，cross 是三維 determinant，length=sqrt(dot(v,v))，unit 用 max(length(v),1e-20) 防止除零，mix=a+(b-a)t；turning 用 atan2(length(cross(p,q)),dot(p,q))，不經 acos。ArcStations 只累加相鄰點 Euclidean chord；不是理想曲線積分。
- has_exterior_within 最終進入 has_within：先測 BVH AABB 到 query point 的 squared distance，再走 binary BVH 或 BVH4；leaf 逐三角形取得 closest barycentric weights/closest point，最後比較 distance² 與 reach²。BVH4 有 SSE2/NEON 路徑；查詢也保留 scalar fallback。這是「是否有符合 filter 的外部 triangle 在半徑內」，不等價於 ray visibility 或 solid containment。
- nearest_exterior 使用相同 BVH nearest traversal，回傳 closest SurfaceHit，normal 取 face cross normalization；SurfaceFilter 可限制 component、feature、normal dot。source_span_supported 在 span midpoint 要有同一 component 的 exterior witness；span 長度超過 2*reach 時，再要求 quarter/three-quarter witness。exterior_edit_supported 則檢查 endpoint 和 midpoint，span 大於 9 mm 時再檢查兩個 quarter points；crown/distal zones 會切換到更嚴格的 point support test。
- crosses_cavity 將 segment 正規化後交給 cavity barrier BVH 的 ray-any-hit；crosses_part 先看 parting signed-distance 是否變號，再確認交點位於 part curve。CurveRefiner::barrier_clear 另外拒絕 open-head edit blocked endpoint；fit_span 再加上 exterior_edit_supported。return_supported 是獨立的 return-shell proximity check，不能用一般 barrier_clear 代替。

**數值邊界與分流。** mm 是 canonical millimetre scalar，不是無因次 local unit；主要 exterior chord 通常被限制於約 2–26 mm，內部 gather prefix 有較短的合法段，root launch 有獨立 clearance。ribbon 會收緊 motion/lane limits，並跳過多個一般 strand bend fit；braid/updo/undercoat/keep-authored paths 也在 postpass 有 bypass 或不同 trim policy。part seam、distal lock、return hook、cavity、open explicit head 都是獨立可行性條件，不能揉成一個泛用 collision flag。

**測試與未閉合邊界。** AnyHair pinned tree 有 tests/test_front_auto_bvh4.py（BVH4 front-axis/open-head/crown query regressions）、tests/test_groom_contracts.py（architecture/ABI/field-ownership contracts）、tests/test_v010_unified_cpp.py（host/integration contracts），但已讀檔中沒有直接呼叫 CurveRefiner 或建立其演算法 oracle 的 dedicated unit test；這只表示目前檢查過的 test surface 未見專用測試，不能推論 repository 不存在任何間接 integration coverage。native/CMakeLists.txt 將 precision_edits/curve_refiner/postpass 編入 C++20 shared library；pinned .github/workflows/ci.yml 的已讀工作只列 web type/test 與 Python/MCP/Groom contract jobs，不能據此宣稱本輪有完成 native build。測試檔與 CI 僅讀取，沒有執行。

| Newly inspected pinned file | Blob SHA | Scope |
|---|---|---|
| native/src/spatial_and_manifold.cpp | ce80be7f81920715fb5f17ff5c8da1e978a82ed1 | BVH/BVH4 point-near, nearest, ray-any-hit, segment support primitives |
| native/src/groom_internal.hpp | 6b012029c6385b79d412d2486526bc8b8daf1d18 | POD vector and SourceAnalysis/mesh/BVH ownership contracts |
| native/src/precision_postpass.cpp | 0f6b05f07cce4d7465036daa2fe679e4215b9850 | RootedRefinement callers, batch/worker instance lifetime, run/recover/resume/sampling call sites |
| native/CMakeLists.txt | d680f8004b330faea78671bc5d6e32d85b55e9ae | C++20 desktop shared-library source membership |
| tests/test_front_auto_bvh4.py | 9d50baa4a83c255dbdd3132b93e7e66812c1d182 | BVH4/open-head/crown regression test surface; not CurveRefiner unit oracle |
| tests/test_groom_contracts.py | 676012c3476dd82958fa12a751c3cd39f94f2da7 | architecture / ABI / field ownership contracts |
| tests/test_v010_unified_cpp.py | f8e787a9ddf261f419cc287cf4235f52ddf10e26 | host/integration contract source; no direct CurveRefiner symbol found |
| .github/workflows/ci.yml | cd357821b40a7af6d49a167a2fe5c7c23f811b98 | pinned CI job definitions; read-only inspection |

Pinned source links: [precision_curve_refiner.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_curve_refiner.cpp), [precision_internal.hpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_internal.hpp), [precision_edits.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_edits.cpp), [spatial_and_manifold.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/spatial_and_manifold.cpp), [groom_internal.hpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/groom_internal.hpp), [precision_postpass.cpp](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/src/precision_postpass.cpp), [native CMake source list](https://github.com/baitouwuya/any-hair/blob/77e1a58f20c695d42f1124364e97740c1180e09f/native/CMakeLists.txt).

**本輪結論與尚待完成事項。** CurveRefiner 的核心演算法鏈、scratch-state、主要 local/global repair、source-support guard 與 postpass caller 已由 selected ranges 擴展到 method-level semantics；但不能標記整份 Hair source closure 完成。仍需逐一 closure precision_edits 的所有 fallback/trim branches、precision_postpass 其他 stage/exception/allocation/thread edges、各 source file 的 scalar/SIMD parity、facial/Cards exports and consumers、Humanoit 實際 UI→native→renderer/persistence 的完整 direct/indirect call graph，並以自製 reference oracle 驗證 degenerate vectors、duplicate stations、near-zero chords、closed/open surfaces、multiple sheets、part seam、ribbon、return hook、control-cap saturation、non-monotone stream_u 與 line-search fallback。No native implementation or tests have been run; Hair remains PARTIAL and global §8 remains CLOSED.




#### 16.5.10.7 precision_edits.cpp 全函式語義與 CrownContinuations 的資料化拆解

本節補足 §16.5.10.5 原先只列 selected ranges 的缺口。已讀完 pinned `native/src/precision_edits.cpp` 全部 2,139 lines / 108,769 bytes；以下按資料輸入、條件、proposal、validation 與 commit 分開記錄。Source SHA 為 `bfe110d5a7f5dba8bbecbe9c7bc46ec0b22222a9`。

**Bang rim fitting。** `RimSpline` 將依高度排序的 `RimKnot` 轉成 shape-preserving cubic Hermite interpolant：端點斜率限制，內點斜率以相鄰 secants 的 weighted harmonic mean 計算；`eval` 由 knot interval 對 z 與 slope 做 Hermite evaluation。建立 spline 前先要求 rim run 至少兩個點且高度嚴格遞增；duplicate/non-increasing y 不建立 spline。對符合 bang feature、distal tangent 向下、root/support face 有效且不是 macro/guide routing 的候選，`fit_tip` 先尋找 slope/距離合格的 rim，計算 gap；若髮尾超過 rim，使用固定 14 次 binary search 找 trim station；若髮尾不足，沿 tangent 延伸，但限制最大 16 mm 與 lateral deviation。候選 path 的每個新 segment 都要通過 point/midpoint support 與 cavity test；整條 candidate 完成 validation 後才 commit，避免半條 curve 已被修改。

**Ahoge return opening。** `ahoge_return_cut` 先排除 braided/updo 等類別，再尋找上升 apex 與下降 terminal leg。以相對 skull radius、stem segment proximity 和 crown-bed support 判斷是否為重複折返；需要開啟時，用 clearance predicate + binary search 找到第一個重新進入受支撐區域的 station。`open_ahoge_tips` 保留 stem/crest 前段，只重排/裁短下降尾段，使用 `ArcStations` 與 `at_index` 保留 fractional station 上的 sample attributes。這不是單純依 z 值刪除點。

**CrownContinuations：class 的實際內容。** 它持有 immutable source/draft references、head center/skull radius/mm、18 mm spatial cell size，以及 `CellKey → Downstream` multimap；Downstream 只包含 guide id、segment/station、fractional station 與 direction。建索引時排除 raised/過短/過高候選，要求剩餘 downstream arc length 與 crown zone 條件；rooted guide 的長 segment 約每 8 mm 建 slot，non-rooted guide 使用單 slot。Graft 查詢目標周圍 27 cells，依 root state 要求約 1.5–18 mm 或 1.5–21 mm 的 gap，並檢查 forward direction、outward normal、source component、part bank、braid/feature context。先排序分數，最多試 top 8；每個 candidate 建立三個中繼 points 的 eased handoff，逐段檢查 cavity/part、外表面支撐及 0.25/0.5/0.75/1.0 probes，全部通過才 append donor tail。去除 class 時，應留下 cell-key array、bucket offsets/entries、candidate scoring、handoff builder 和 validation；不保留 hidden map 或 per-instance object identity。

**bridge_crown_gaps：coverage-driven generation。** 以 `render_budget()` 與 guide count 得到 bounded repair count，先由 scalp/cap faces 建 occupancy。對符合 hairline/aperture、component/bank 條件的 patch 計算 triangle area（由 Gram determinant 得出），結合未覆蓋比例、patch area、rim/bank weights 建 deterministic cumulative distribution；另沿 valley/parting line 補充 seed。每個 seed 綁定 scalp triangle/barycentric/UV island，根據 local flow tangent、part slope、radial/down/fan direction 建 strand。取樣時同時檢查 head/cavity/part crossing、外表面/牆面 support、aperture、distal continuation；必要時由 `CrownContinuations` graft 到 measured downstream guide。Generated row 帶有 `ScalpPin`、feature/layer/kind、density/flyaway key、radius ramp 與 `feather_tip` 等 attributes。並行生成先放入 row-local repair arrays，完成後再回寫 `GroomDraft` 並更新 guide count/stats；不同 patch direction 可各保留獨立 master，不可把所有結果合成一條 shared guide。

**其他 terminal / return repairs。**
- `reseat_crown_span` 用 arc span/chord/curvature/source support 限制 cubic bridge 候選，嘗試不同 padding/handle 與 inward inset；要求 join chord、turn、cavity/part/bank 和 residual 合格。
- `return_support_reaches` 預算每段到 exterior shell 的支撐距離；`unsupported_return` 用 source `stream_u` 對應 authored stations，計算 turn/sweep、長度與 gap 門檻。這些資料是 return-specific，不應與普通 surface nearest cache 合併。
- `reseat_unsupported_return` 以 cubic bridge/handle proposals 修復 unsupported return，重驗 source envelope、join、barrier 與 physical residual；失敗時保留原路徑。
- `trim_free_tip` 可在 fractional arc station 裁尾並補 interpolated point，重設最後 stream_u=1，依剩餘 length taper radius；`release_folded_tip` 將無法容納 fillet 的尖銳 terminal fold 裁至 fold，若可行才補一段 supported exterior chord。
- `release_unsupported_tail` 對 deep lower tail 逐段檢查 wall support，超過允許 unsupported run 才裁剪；`distal_retrace_cap` 尋找近距離反向重疊 segment 並保留 outgoing extremum；`supported_distal_hook` 是低位 hook 的特例且要求 scalp/support evidence。
- `open_compact_crown_return`、`closed_return_station`、`ahoge_return_cut` 是三種不同 closed-return detector；其輸入幾何形態、curve categories、sweep/height/length threshold 不同，不能改成單一 angle cutoff。
- `feather_terminal` 對 braid/plait/paired-tail 保留 lane count 並調整 transverse direction；`continue_distal_tip` 只延續特定 lower distal lock，依 flow/exterior support 與 4.6–6.7 mm pitch 逐步前進，限制 self-loop 與 physical strain；`bed_short_crown_tip` 將短 crown tip 拉回 radial surface 但保留原 terminal fade。
- `release_sparse_return` / `release_isolated_neck` 用 peer-tangent spatial field 判斷是否為共享 return/neck geometry；`release_compact_crest` 裁除重新進入 crown sheet 的小型 crest。Peer support 是鄰近方向的統計證據，不代表 source topology connection。
- `round_terminal_crest` 對 raised/stem-routed crest 嘗試 CircularSpan/Bezier-like rounding，失敗可退回 trim；`fair_raised_crest` 則用 bounded chord-midpoint/Laplacian-style displacement 降低 raised arch roughness，並保留 source support、cavity 與 residual。

**直接的去物件化結果。** `precision_edits.cpp` 的真實責任可攤為五個 flat workspaces：RimSpline knots/slopes；CrownContinuation cell buckets/entries；per-row proposed DraftPoint buffers；surface/support query caches；per-stage counters/budget. 演算法則分為 spline evaluation、binary-search trim/extend、spatial candidate lookup/ranking、area-weighted seed selection、curve handoff generation、support/barrier validation、trim/release/fairing。只有 immutable `SourceAnalysis/FlowAndFeatures` 可以共享；每條 curve 的 output proposal 與 repair status 需由單一 row writer commit。任何 native replacement 還要定義 count/capacity/overflow、parallel write ownership、deterministic seed、failed candidate rollback 與 stream_u interpolation contract。

本節只表示已讀此 translation unit 的全部 function bodies；其依賴的 `nearest_exterior`、`crosses_cavity`、`source_span_supported`、`FlowAndFeatures`、`GroomDraft` 仍須與其他 translation unit 的完整 callers/representations 合併核對。No executable test was run.

### 16.5.11 Humanoit Hair refinement、adaptive lock sections 與 moving garment support 的底層拆解

本節把 Humanoit 1.4.0 的 Hair authoring、lock bake、動態 garment support 和 GPU detail rendering 接成一條可追查的路徑。Source 固定為 azakhary/humanoit@b802c2a8429c640fa871c23e3491e76a5778f9f4；本節只記錄已讀取的 pinned source 與 tests，沒有修改或執行 Humanoit。

#### 16.5.11.1 兩個不同的 refinement workflow

Humanoit 有兩個名稱相近但資料語意完全不同的 refinement：

1. Groom refinement：修改 follower curve 的 gather、bend smoothing 和 tip length，是 authoring recipe 的一部分。
2. Lock-section refinement：保留部分 render fibers 的額外 geometric spans，並在 moving garment support 下修正 span/tip，是 bake/render-time 的幾何與視圖選擇。

前者的輸入是 guide-keyed groom edit 和 follower arrays；後者的輸入是 fitted/trimmed fiber paths、lock rig、曝光視圖遮罩、camera view 和 support field。兩者不能共用一個泛稱的 refine kernel。

#### 16.5.11.2 Groom refinement：UI recipe 到 typed-array curve mutation

直接入口已由 src/hair-studio/panel.js 查到：panel 匯入 refineLocks，對應 src/hair-studio/lock-refine-panel.js；Shape/Sculpt 則由同一 panel 依 tool mode 建立 shapeTool。refineLocks 的 selection 來源是 studio.styled.zones、ui.zone 與 ui.guideFilter，不是 persisted recipe。它把四個 UI 欄位分成兩種 state：
- Gather、Soften bends、Stagger tips 三欄呼叫 setRefinement，寫入 groom.edits 的唯一 {op:'Refine', locks} table。
- Local thickness 另呼叫 setGuideWidth，不寫入 Refine row。
- Mixed values 由 UI 的 pending、mixed 和當前 guide values 管理；null 代表保留各 guide 舊值。按 Apply 時透過 ctx.edit 建立 undo checkpoint，完成後 refresh studio；若前三欄造成 refit 且 motion 正在運行，另外 refresh motion。寬度-only 變更被刻意分離，不觸發同一條 motion-bake invalidation。

lock-refine.js 的資料契約是每列四個 integer：[guideId, gatherPercent, bendPercent, staggerMillimetres]。驗證條件為 guide ID 唯一且位於有效範圍、gather 在 [-100,100]、bend 在 [0,100]、stagger 在 [0,30] mm。Recipe 不保存 selection。清除最後一列會刪除整個 Refine edit；更新時建立替換 row，避免直接改寫先前 undo checkpoint 指向的 row。

數值 kernel 可拆成以下 primitive：

- distance(out,k) 對相鄰 XYZ samples 做三項差平方、加總及平方根。
- gatherStrand 先以原始 follower spans 累加 arc length，再取 guide 上相鄰 station 的 tangent-like axis。它以投影係數 (a·x)/(x·x) 扣除沿 axis 的分量，只留下橫向 displacement；因此不會沿 guide tangent 拖動 follower。gatherPercent 是無因次係數（正值每百分點乘 0.0085、負值每百分點乘 0.006），不是 8.5 mm／6 mm 的固定位移；位移向量另受 min(15 mm, 目前累積弧長四分之一) 限制，並以 u²(3-2u) 由根部平滑增加。axis 平方長度小於 10^-15 時略過。
- softenStrand 執行兩次 snapshot-based relaxation。對每一個內部 station，以左右相鄰 chord 長度作反向權重，建構長度加權的兩鄰目標；轉角越尖，權重越大。兩端不更新；左右 chord 長度乘積小於 10^-14 時跳過。這不是 Catmull-Rom 重建，也不是無條件 Laplacian smoothing。
- refineFollowers 先把 row table 建成 guide ID lookup，再逐 follower 以 ids[i] 找該 guide 的 recipe；單次配置一條 stride 大小的 scratch row，先 gather 後 soften，直接改寫 follower out。輸入 guide path 是 styled.out，而不是修改 guide 本身。

curves.js 在 children() 內呼叫 refineFollowers(out,ids,styled.out,rows,stride)，然後回傳 {out,ids,shade,inner,widths}。固定 N=24、stride=72，所以每條曲線為 24 個 XYZ station；這裡的 out 是 fitted follower data，不是 renderer vertex buffer。

Tip stagger 是另一個時間點的 operation。UI 雖容許 30 mm，但 staggerEnd 對單條 curve 先計算總弧長，再用 stable source key 的 32-bit multiplicative hash 產生 u∈[0,1)，實際縮短量不超過 min(0.03 m,0.2L)u。它由 tip 向 root 反向遍歷 chord，回傳 fractional station；不直接把末端變成某個整數 knot。

trim.js::trimFibers 將這個結果與 Scissors cut 合併：Scissors 使用 fiberKey(base,count,i) 對回原始 source ID；refinement stagger 則使用 ids[i] 對回 guide row。最終 end 是 scissor end 和 stagger end 中較早者。若需縮短，shorten 由後往前重取樣，輸出 fractional times，並同步插值 strand width。這裡至少有四種 index/identity：原始 archive fiber key、rendered follower index、guide ID、lock cluster ID；不能用一個 integer ID 取代全部。

#### 16.5.11.3 Shape stroke：數值 kernel 與 UI/event adapter 分離

shapeTool 是 lock-shape.js 中的 browser interaction adapter，不是 shape geometry algorithm。它擁有 DOM ring/canvas、pointer capture、event listeners、requestAnimationFrame、AbortController、orbit enable state、brush state 和 drag snapshot。Pointer move 只排入 preview frame；pointer up 才經 ctx.edit 提交；pointer cancel、lost capture、Escape、blur、resize、tool change 和 disposer 都走清理路徑。這些 lifecycle 在 C11/Win32 不能被當成一個 shape class 原樣搬移，必須拆成明確 input state、preview command、commit command、cancel/reset 和 event subscription ownership。

純資料運算在 shape-stroke.js::shapeStroke：
- Stroke 開始時固定 inverse(root.matrixWorld) * camera.matrixWorld 與 projection matrix，並由 picked hit 的 fiber/segment/station 建立可追蹤 suffix path。
- Drawn path 和原 strand path 都按累積 screen-space arc length 插值；binary search 找到 distance interval，避免 pointer sampling frequency 直接改變 station 對應。
- 使用 Float64Array(stride) 累積 local displacement；只移動 hit station 之後的 suffix，保留 root 與未命中的 prefix。對 fractional trim endpoint，以 least-squares 權重把 residual 分給最後兩個 guide stations。
- 以兩輪 neighbor smoothing 降低 stroke kink；最後用 10^5 scale 將 metre displacement 轉成 integer edit units，且將最大單點變位限制在 0.18 m 內。輸出是 {op:'Shape',hits} recipe，不是直接持有 Three Vector3。
- commitShape 依 guide ID 合併 additive stroke；Tint/Untint/Refine/Scissors/Pin/Cut/Grow 等獨立 edits 不必切斷 Shape coalescing，但 positional brush edit 會阻止跨越合併。合併超出 50,000 integer units 時保留獨立 stroke，而不是溢位後截斷。

#### 16.5.11.4 Lock preparation：穩定 identity、worker ownership 與 cache state machine

locks/session.js::lockInput 由最終 fitted/trimmed fibers 建立 downstream input。它將 fiberKey 轉成 keys，依需要建立 sourceLocks 和 wisps，並連同 out、ids、inner、holds、zones、cut 傳入 bake。這一步把 archive identity、render order 與 lock topology 分開。

lockSession 是 per-viewport closure 狀態：fit/job/timer/hybrid/bake/status/listeners。其 state machine 是 idle → building → ready/error；新 fit 會 cancel 舊 job、dispose 舊 hybrid；重建時舊有效 mesh 保持可見，直到新 render 已成功加入 root 並通過 ready()，才 dispose 舊資源。若 attach/ready 中途錯誤，會 rollback 到舊 bake/mesh；若 viewport 已 rebound，則不能復活舊 fit。C11 端應將 session state、job generation、cancel token、renderer resource owner、observer registrations 明確列為不同資料，而不是模擬 closure。

prepare.js 的 revision 為 5，hash input fields 是 out、ids、keys、holds、zones、sourceLocks、inner、wisps。它在第一次 await 前複製所有輸入 view，避免原 owner 在 digest 期間改寫/釋放陣列；以 SHA-256、constructor name、length、cut 和 dynamic version 建立 ephemeral cache key。相同 key 可共享 worker job，但每個 client 有各自的 AbortSignal；最後一位 client 取消時才 terminate worker。多 client 時以 structuredClone 複製結果，隔離各 client 對 returned buffers 的 ownership。

worker.js 先嘗試讀 IndexedDB cache，檢查必要 bake fields 及 validBindings/validExposure；miss 才動態載入 buildLocks。之後 bakeStorage 以 backing ArrayBuffer identity 去重，建立 transferable buffer list 和 bytes tally。Cache forma.hair-locks 只儲存可重建的 geometry bake，容量 128 MiB、最多 12 entries；usage + geometry 在同一 transaction 做 publication/eviction。這不是 project/authoritative groom store。

Numanoit 的 binary-only/no-compression policy 不允許直接複製 Humanoit IndexedDB implementation、JSON.stringify key schema 或任何舊 ZIP/JSON .hair archive compatibility。SHA-256 content identity 可作 native cache key 的候選，但 native cache layout、eviction、lifetime、crash recovery 和 cancellation contract 仍須在 SD-8/SD-9 核准；不能因來源已有 cache class 就自動複製。

#### 16.5.11.5 Build pipeline：rest-space risk、exposure、section layout

buildLocks 的資料流程是：

lockInput → clusterLocks → buildFrames → bakeOptics → buildCards → bakeExposure → bindSections。

這些步驟只建立 lock/atlas/section bake data；hybridHair 之後才把它轉成 Three Group、BufferGeometry、DataTexture、ShaderMaterial 和 uniforms。

每條 fiber 有 N-1=23 spans；view-bins.js 的 blockSize=4，故每條 fiber 分成 6 個 section blocks。View lattice 是 66 個方向（4r²+2，r=4），viewWeights 在 L1/octahedral sphere 上找到相鄰三方向與 barycentric weights，而不是每次 camera change 對全部方向做排序。

contact-bends.js::sectionRisks 對每個 fiber/block 掃描該 block 的 chords。候選判斷使用約 12 mm 短跨度、24 mm 長跨度、front-side z 與 body/contact gap 等條件；低於 head/body exclusion height 的 span 可被 body mask 標記。重要的是 build.js 呼叫 bindSections(input,rig,fiberLocks) 時沒有傳 contact，因此 bake 階段採保守候選：只要符合 front/long 風險類型，便不能假定衣物沒有造成幾何危險。真正 pose-time correction 在後續 renderer 取得 moving support 後才有資料。

sectionLayout 對每個兩-span replacement 計算 chord approximation 的 perpendicular error，並存入 error/body/round/risks byte arrays；curly/braid/wave 類型可用 Hermite midpoint 分支；每 section 的 capacity 依風險保留 2 或 4 lanes。這是 rest-space geometric simplification policy，不是 collision response。

exposure.js::exposureClassifier 對指定 view direction 將 fiber spans 投影成 occupancy/continuity grids，考量 contour、part/hairline、tip、facing 和 depth；以 deterministic priority/histogram 控制每個方向的 section budget，預設上限約為全部候選 sections 的 12%，避免每個 view 都保留所有被遮蔽的 detail。輸出 per-view section flags，bakeExposure 將 66 個方向的 flags 打包成 Uint32 masks。測試以 synthetic curtain、occluded sheet、asymmetric excursion、part gap 和 isolated long strand 覆蓋 selection 行為；這些是合成視覺幾何 fixture，不是實際人物/服裝的獨立視覺 oracle。

section-bindings.js::bindSections 以 frame basis 將 fitted paths 轉為 local path/tangent buffers，供 texture path 使用；octahedral tangent 以兩個 11-bit component 編碼後裝入可精確表示的 float integer。這是 GPU transport representation，應獨立記錄精度誤差和 shader decode，不應與 source geometry 的 canonical coordinates 混用。

#### 16.5.11.6 Moving garment support：從 triangle scalar rasterization 到 shader correction

Humanoit 有兩套相關但不同的 contact field：

- contact.js::contactField 是較完整的 reference path。它依 cell=0.006m、origin [-0.24,0.96,-0.222]、size 81×97×89 建立 near/far depth；把三角形投影到 XY cell 並用 barycentric coordinates 求 Z，接著做 Y/X directional sweep、7-point weighting（center 權重 6，六鄰點各 1）與 U8 signed-distance representation。fromContact 透過 trilinear interpolation 取 gap，對 XYZ 做 h=4 mm 的 finite difference gradient，最多 4 次 projection，預設 margin 6 mm；gradient 近零時往 +Y 12 mm fallback。
- locks/field.js::createLockField 是 per-motion-stream incremental workspace。Closure 隱藏 near/far/lastNear/lastFar/column/raw/flags/data/flow/history/v/clip arrays。它逐 mesh vertex 和 triangle rasterize depth extrema，保存 surface ID、index topology 與 previous positions；用 triangle barycentric coordinate 對應上一個 pose 的 material point，記錄 tangential displacement。Moving query 只混合同 owner、同 depth side、深度相近的相鄰 cell，避免在 folds / hidden garment layers 之間跨面插值。它也有 dirty-row invalidation、cached gap samples、support export 和 reset。這個 closure 至少應拆成明確 LockFieldWorkspace（所有 array/capacity）、surface-history records、raster/update/query functions 和 reset/destroy lifecycle；不能把 273-line closure 翻譯成一個 C struct method bag 而仍保留隱藏所有權。

lock-field.test.mjs 把 stateful field 與 contactField reference 在三個 rotation/shape updates 下比較：每次 5,000 個 deterministic random gap samples，gap tolerance 0.51 mm；另比較每回合 200 個 project samples 的 moved flag 與座標，座標 tolerance 0.51 mm。這證明 pinned implementation 對該 reference path 的一致性，不是獨立於兩份同源算法的 physical oracle。Vertex-only seam、head anchor exclusion、topology/cache invalidation 亦有 synthetic test。

locks/support.js 把 near/far 支援面轉成 renderer 可讀的兩側 support map。其 RGBA8 transport 使用 scale 64、bias 32768 表示 signed depth；6 mm cell 對應約 0.09375 mm 一個 code step。CPU projectSupport/projectSpan 和 shader drapeSupport/spanProjection 執行有限輪 clearance correction；長 chord 可插入中間 row，原始 endpoint 保持不變。這個 depth encoding 是來源的 GPU transport quantization，不是 canonical source geometry；Numanoit 現行規則禁止 lossy quantization / size-only packing，故不能直接照搬。Native renderer 應先採明確精度 contract，再決定用 float texture/buffer 或其他無損表示；不能將此 RGBA8 packing 當成通用 native cache/file format。

#### 16.5.11.7 View-dependent section selection 和 Three.js renderer boundary

render-sections.js::sectionSelection 依 camera direction 取三個 view bins，對應 exposure masks 做 union；對 section block 和 3-bit mask 建 histogram，計算每個 lock 的 represented optical mass，並在 view cell、LOD level 或 support-enabled state 變更時重建 compact draw list。Fade weights 在來源程式的 0.23–0.75 interval 平滑過渡。它產生 drawList/represented DataTexture，並依 section risk、chord error、body flag 及 round/Hermite case 選取 base lane、2 或 4 個 correction lanes，或專用 lane codes 7/8；7/8 是 lane identifiers，不代表 8 條一般 correction lanes。這是視角相關的 geometry selection 和 optical-mass preservation，不是單純 frustum culling。

render-shaders.js 是 GLSL shader source。Card/detail/shadow passes 讀取 frame/path/fiber/support/coverage/flow textures；fine detail 在支持開啟時，對最後 endpoint 使用 guardTip，對 span midpoint 使用 support projection 或 Hermite reconstruction。CPU projectSpan/guardTip 主要供 diagnostic/tests，實際每幀路徑是 vertex shader 的 GLSL。因而需分開追蹤 CPU data preparation、texture encoding、shader decode、vertex lane selection、raster pass 和 resource disposal；不能只讀 CPU helper 就宣稱完整 GPU equivalent。Native D3D11 HLSL 尚未建立，不可把 GLSL 字串改名當成 HLSL spec。

locks/render.js::hybridHair 是 Three adapter/resource owner：建立 Group、幾何、DataTexture、ShaderMaterial、uniforms、render callbacks；framePalette closure 持有 rest/current frames、center/twist arrays 和上傳 texture；useSupport 會先 copy support bytes 至 texture 自有 backing storage，防止 decoder reuse/transfer 後覆寫已上傳的 snapshot；dispose 釋放各 material、texture、geometry。這些應拆成 renderer-thread-owned resource handles 與純 bake arrays。Native D3D immediate context 只能由 renderer owner thread 操作，worker 只產生可轉移的 CPU bake data。

#### 16.5.11.8 測試覆蓋與可信程度

| Pinned test source | 覆蓋範圍 | 證據限制 |
|---|---|---|
| lock-refine.test.mjs | mixed fields、validation、gather/soften、stagger/scissors、fractional times/widths、motion/render contacts、HAI5 round trip | archive path 使用 Humanoit legacy ZIP/JSON；不可推導為 Numanoit 必須相容 |
| lock-shape.test.mjs | orthographic/perspective stroke、trimmed endpoint、Shape edit merge、worker-vs-local simulation、DOM pointer/cancel/RAF lifecycle | worker-vs-local 是實作互相比較；沒有真實使用者輸入/獨立外觀 oracle |
| lock-bends.test.mjs | support span correction、terminal tip guard、rest-space risk masks | synthetic boxes/straight/curl fixture |
| lock-exposure.test.mjs | sparse contour、tip/roots、occlusion、part gap、budget/validation | synthetic curtain sheets；不是 production haircut reference |
| lock-sections.test.mjs | 66-view lattice、mask/draw-list、represented mass、packed tangent、dynamic lanes | 多數是 deterministic algebraic fixtures；尚未提供獨立 shader output comparison |
| lock-support.test.mjs | depth encoding、ridge extension、two-sided projection、interpolated support、span threshold | source CPU kernel only; no GPU readback parity |
| lock-field.test.mjs | dynamic field/reference comparison、seams、head exclusion、cache invalidation | reference contactField 同屬 Humanoit；不是獨立物理 truth oracle |
| lock-field-motion.test.mjs | sliding/deforming surface material-point correspondence、owner/side/topology/reset | synthetic surface tests；沒有完整 cloth solver coupling |
| lock-render.test.mjs | rest path geometry、frame palette reset、dye/coverage、view/zoom、support snapshots、dynamic rows、dispose | Three/mock camera-level test；沒有 D3D device/debug-layer/GPU pixel oracle |

以上 test source 全部只讀取，沒有執行。特別是沒有跑任何 Humanoit tests、build、WebGL shader compile、GPU readback 或 visual benchmark。測試數量和 test title 不能取代 independent reference data。

#### 16.5.11.9 去物件化後的候選資料責任與未閉合項

| 現有 closure/object | 拆開後應顯示的資料／函式責任 | 尚須驗證 |
|---|---|---|
| Refine panel / shapeTool | UI selection + pending edit state；event command records；preview buffer；commit/cancel/dispose；groom edit arrays | 全 panel route、undo/history、tool switch、tab unmount 和 late callback |
| refineFollowers | immutable guide span + mutable follower span + row lookup + one scratch curve | 所有 guide styles、missing tangent、NaN/degenerate and large-count behavior |
| LockField closure | voxel grids、surface history/topology、material flow、cache flags、raster/update/query scratch arrays | multiple surfaces/layer IDs、reentrant use、allocation failure、all reset/rebind/seek paths |
| lockSession / worker client | explicit phase/job/generation/cancel/listener/result state; immutable job input; owned output buffers | multi-viewport race、abort after worker completion、render failure、postMessage transfer and process shutdown |
| sectionSelection closure | bins/masks, histogram, lock counts, draw-list and mass buffers, current view/LOD/support key | all camera transitions, zero/invalid view input, maximum capacity and overflow |
| framePalette / hybridHair | rest/current frame arrays, upload staging, texture/geometry/material handles and owner thread | all shader variants, context loss/recovery, D3D binding/resource lifetime, draw order and readback |
| IndexedDB cache | disposable bake records + LRU metadata + size budget | native cache format and crash/eviction policy; cache is not authoritative project state |

仍未閉合：index.js、preview.js、anime-motion.js、portrait/game player、export/bake、all tests and scripts 的完整 direct/indirect graph；所有 shader variants、material/atlas upload 和 D3D stage mapping；所有 groom edit operations、save/load migrations；worker race/failure paths 和 resource allocation error contracts；獨立於 Humanoit 本身的 Hair geometry/reference fixtures。AnyHair native solver 的 upstream branch 仍是另一條 source track，不代表 Humanoit Hair audit 可以標 SOURCE-TRACED。

**結論：** 本節將一個 bounded Hair slice 從 editor controls 追到 edit records、typed-array curve kernels、stable fiber identity、worker/cache ownership、rest-space section classification、moving material support、shader correction 和 disposal boundary；這是 source decomposition 的增量，不是 Hair workflow 完成。Hair 保持 PARTIAL，SD-0 仍有 2,511 個 blobs 未完成 content verification，SOURCE_DECOMPOSITION_PLAN.md §8 global gate 繼續 CLOSED。不得開始 production implementation。


#### 16.5.11.10 Exact pinned source and test blobs

以下每個瀏覽連結都固定到同一個 Humanoit 1.4.0 commit；SHA 欄為該 commit 下的 Git blob identity，與 source fetch 結果及 Numanoit inventory 對照。這些列中部分在先前批次已完成內容驗證，本輪只把仍未驗證的 18 列提升為 CONTENT_VERIFIED。已讀 source 不等於整個 repository 已完成 inventory。

| Pinned source path | Git blob SHA | Source |
|---|---|---|
| src/hair-studio/curves.js | 5f5adfc96cf87867bcce7d15e0e96e38d83bb59a | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/curves.js) |
| src/hair-studio/trim.js | 017e46148b4c85b9892e81da667e0986ec69542a | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/trim.js) |
| src/hair-studio/lock-refine.js | c48689ba6e17e3154fbb787615c066979a969d4e | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/lock-refine.js) |
| src/hair-studio/lock-refine-panel.js | 58a8060c0ac2c04dac6a750abac7e447ac28a833 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/lock-refine-panel.js) |
| src/hair-studio/lock-shape.js | f73aab1846fc3f2e4a6294e2bac5d07b6dd88536 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/lock-shape.js) |
| src/hair-studio/shape-stroke.js | e4cc26c48f2c867dbb1c6a2fbd9c039591d8131c | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/shape-stroke.js) |
| src/hair-studio/contact.js | 961849d18f2891842dafe7f377464f265e7941a1 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/contact.js) |
| src/hair-studio/locks/contact-bends.js | 789a1a03f326cebdecb7e48666dbf07493d113d4 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/contact-bends.js) |
| src/hair-studio/locks/exposure.js | 16dc3ae910cb2c4b86868141e4e5b8bbe690d431 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/exposure.js) |
| src/hair-studio/locks/section-bindings.js | b0d460e0f59f96bc921d99dd84c1671be0f37008 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/section-bindings.js) |
| src/hair-studio/locks/support.js | b9dd27625ffa2aa46ea28d36f3953c1fb28d6c7e | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/support.js) |
| src/hair-studio/locks/view-bins.js | 54bef11d3c80da94fe10df6db6e9f06891d1ae80 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/view-bins.js) |
| src/hair-studio/locks/render-shaders.js | 4a60a0b390cae3d0789b2cf40ae721b48f6c9c8e | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/render-shaders.js) |
| src/hair-studio/locks/build.js | b66f312c24c92f4d2a92b2c01d3fc20845574ea2 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/build.js) |
| src/hair-studio/locks/render-sections.js | 4c4bf531195094e5d2e9fd6eba429bb21d5efa6b | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/render-sections.js) |
| src/hair-studio/locks/field.js | f25d450d77c96c78ab4f7cdd69d20bdeadf6cfcb | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/field.js) |
| src/hair-studio/locks/render.js | 544a84488f0b3259fad62fb0c84978691ca00501 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/render.js) |
| src/hair-studio/locks/session.js | 19291b981e18082487d359fb0ac13cdf1ac18cef | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/session.js) |
| src/hair-studio/locks/prepare.js | 7df7cb6b2a035e9279bcb5748ba03edbb60f8e35 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/prepare.js) |
| src/hair-studio/locks/worker.js | a6ff672f6c0528071fc50187b48ed9484703a0e2 | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/worker.js) |
| src/hair-studio/locks/cache.js | 2aa1a8e8f38d426a887e727ea6c1dab23074325b | [source](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/cache.js) |
| tests/hair-studio/lock-refine.test.mjs | 4cf3705c7670fdaafd072d171e91006e9f04396f | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-refine.test.mjs) |
| tests/hair-studio/lock-shape.test.mjs | d9078c87a7155316b0170574df6510f7b6ca9a8a | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-shape.test.mjs) |
| tests/hair-studio/lock-bends.test.mjs | 336329de0c1d6792af9c5675faf5e4893a6f5d81 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-bends.test.mjs) |
| tests/hair-studio/lock-exposure.test.mjs | 693eddd81c334abe78c4d3c8c790c6cc3a0de132 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-exposure.test.mjs) |
| tests/hair-studio/lock-sections.test.mjs | 7ae7b98632227baf705a8ce8c24b4b5390ee85bc | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-sections.test.mjs) |
| tests/hair-studio/lock-support.test.mjs | cc0315e5e3d55d627f28615c909d3e8238987561 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-support.test.mjs) |
| tests/hair-studio/lock-field.test.mjs | 9dd7803952fef800c553b1fb56e5cd1a1306e920 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-field.test.mjs) |
| tests/hair-studio/lock-field-motion.test.mjs | 4d276c4e03ecc15e354b58c3770842f5b022f415 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-field-motion.test.mjs) |
| tests/hair-studio/lock-render.test.mjs | 5977baaf19f727b45b57664a87824086ddf55556 | [test](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/tests/hair-studio/lock-render.test.mjs) |
