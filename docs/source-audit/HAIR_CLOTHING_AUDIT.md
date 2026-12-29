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
| src/clothing/cloth-contact.js | 343 lines；自有 flattened BVH、bounds、build/refit、closest triangle queries、typed-array scratch | 目前已是 data-oriented kernel；追 scalar distance/triangle math、BVH split/refit order，不複製 Three object tree | complete API callers、degenerate triangle、stack capacity、skin/refit correctness、tests |
| src/clothing/cloth-bending.js | 60 lines；由 rest/source positions 建 local frames / bending data，typed arrays | 明確輸入 strides、frame coordinate basis、output ownership | 全部 call sites、frame stability、zero-area behavior、tests |
| src/clothing/drape.js | 84 lines；hash cache key、Int16 delta pack/unpack、Base64 cache representation | 不移植 compact cache encoder；追 authoritative drape state 與可重算性，再決定 raw cache 或 discard | writer/reader full chain、precision/error、cache users、invalidations |
| src/clothing/nedo.js | 將 pattern/body/frames/anchors/fabric/folds/tacks 組成 backend packet；對 service output decode | 將 packet schema 與 solver service 拆開；C-native solver 必須另行追源碼或以新演算法規格重建 | NeDO Python/CUDA/Metal implementation、license、protocol、solver semantics、完整 call graph |
| src/clothing/cloth-host.js | 選擇 Companion backend metal/cuda/cpu，保存 backend preferences | 平台 adapter，不屬 cloth physics kernel | backend capability negotiation、service error/cancel、Windows path、optional parity |

這輪 source samples 顯示：Humanoit 並非所有 subsystem 都以 class/object 封裝演算法。pattern、cloth-contact、cloth-bending、hair dynamics 已大量使用 plain records / typed arrays / scalar loops；需拆的是其上游 orchestration、Three.js math/geometry adapters、storage/cache encoding、worker/service boundary 及第三方 backend。不能以「全面重寫 class」取代逐函式 evidence。

Source links (Humanoit pin b802c2a8429c640fa871c23e3491e76a5778f9f4):
- [curves.js](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/curves.js)
- [lock frame transport](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/locks/frames.js)
- [hair dynamics](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/dynamics.js)
- [Hair mesh solver adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/hair-studio/mesh-solve.js)
- [Clothing pattern](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern.js)
- [Pattern mesh](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/pattern-mesh.js)
- [Cloth contact BVH](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/cloth-contact.js)
- [NeDO backend adapter](https://github.com/azakhary/humanoit/blob/b802c2a8429c640fa871c23e3491e76a5778f9f4/src/clothing/nedo.js)
