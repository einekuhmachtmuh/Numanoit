# Last Work Report

## 本輪完成

- 按規定先讀取 `WORKING_RULES.txt`，再讀取 `WORK_PROMPT.txt`、`DOCUMENT_MAP.md`、`WORK_STATUS.md`；接著查詢 live refs、工作索引與既有 specialist audit，沒有另建重複 source 文件。
- Numanoit `main` 本輪開始時 HEAD：`ab0bfbcab31ac0f64a290f9154e733a95a83ac75`。Humanoit `main` 仍固定於 1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`，tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`，3,097 entries（159 directories、2,938 blobs），無 source-pin drift。
- 本輪完整讀取並核對 26 個此前未標記內容驗證的 Humanoit blobs；另重讀一個先前已驗證的 `src/posing/poses.js`。inventory 現為 112/2,938 blobs CONTENT_VERIFIED，2,826 blobs NOT_READ_IN_CENSUS，159 個 directory objects 均 TREE_TYPE_VERIFIED。
- 在 `BODY_RIG_POSE_DYNAMICS.md` §17.8 深化 Motion/Pose source trace：`animateIdentity` stateful orchestration、內建 Idle sampler、內部 retarget FK/PBIK/analytic planted stance、外部 GLB/FBX loader/AnimationMixer/foot placement、seated capture、toe relaxation/contact、toe spring、tetrahedral tissue XPBD 及跨功能 consumers。
- 確認 `createRetargeter` 除播放以外也由 `src/rig/body-fit.js::bodyMotionBasis` 使用；`softBodyMotion` 也由 `src/epic/torso.js` 的 sculpt preview 使用。以 indexed direct-reference list 記錄 `animateIdentity` 呼叫者，但未把搜尋索引冒充完整動態 call graph。
- 同步 `SOURCE_FILE_INVENTORY.csv`、`SOURCE_DECOMPOSITION_PLAN.md`、`WORK_STATUS.md`、`WORK_LOG.md` 與本報告。

## 主要技術判斷

- `animateIdentity` 是 closure-backed preview/session facade，不是底層 solver。它管理 9-value-per-joint channel、frame/time、sampler、normal scratch、face/toe/soft-body state，並分開一般 pose、deferred dynamics pose 與 project apply。
- Built-in Idle 的 retarget path 與 external GLB/FBX path 不同：前者使用 bind-specific FK、four-pin PBIK 與 analytic planted stance；後者由 Three.js loader/AnimationMixer 取樣、骨名映射與另一套 footPlacer 完成。不能因兩者最後寫入相同 channels 就視作相同演算法。
- PBIK 已追到 centroid/weight、pin/joint/hinge constraints、clamped quaternion rotation、subtree/full passes、un-stretch 及 endpoint reconstruction。其 temporary non-unit quaternion residual correction 是實際數值語意，不能以「quaternion 正規化即可」簡化。
- Seated、Footsie、foot-test 是獨立 capture branches；toe relaxation、toe spring、pad contact 亦各有獨立資料與 lifetime。`createFootContact` 目前只讀到 binding/wrapper，`pad-contact` kernel 未讀。
- Soft-body 從 27-node/48-tetra cage 追到 deformation gradient、coupled 2×2 XPBD multiplier 與 global volume correction；但材料參數、穩定性與獨立 oracle 未建立。
- `tests/motion/retarget.test.mjs` 七項測試與 `tests/motion/playback.test.mjs` 五項測試只讀取，沒有執行；它們依賴 repository QA rig/Epic/head data，尚不能充作可攜、獨立 native acceptance oracle。

## 尚未完成／限制

- 112/2,938 只佔 3.81%；仍有 2,826 blobs 未逐檔內容驗證，Humanoit 全 repository source audit 未完成。
- `animateIdentity` 的 indexed direct references 尚未完成 UI event、indirect callback、worker/service、dynamic import 的上下文追蹤；`readMotion` loader caller closure亦未完成。
- `src/extremities/lower-leg.js` 本輪只有部分讀取，不列入 CONTENT_VERIFIED；lower-leg motion/heel/contour/calf/fibre/knee submodules 未閉合。
- `dynamics/pad-contact.js`、foot rig/pad/crease solver、完整 head/face projection/attachment，以及 Three.js GLTFLoader/FBXLoader/AnimationMixer 內部仍未追完。
- Tissue source code comment 有 Macklin & Müller MIG 2021 attribution，但論文完整書目與公式對應未獨立核實。
- Tests、build、runtime、benchmark、compiler、renderer 均未執行；沒有建立任何 Numanoit production C11/HLSL/Win32/D3D code，也沒有下載 Humanoit model/package/motion assets。
- `SOURCE_DECOMPOSITION_PLAN.md` §8 global implementation-readiness gate 仍 CLOSED；Body/MHR、Rig/Pose/Motion、Dynamics 仍為 PARTIAL。

## 下一步

繼續依 `SOURCE_DECOMPOSITION_PLAN.md` §6 的 bounded-batch SD-0 規則讀取剩餘 blobs；Motion/Body/Dynamics 後續優先補齊 lower-leg/contact/face 的真正 kernel 與 callers/workers，再處理全 repository 其他功能與 rights/test graph。沒有 §8 全項證據前，不開始任何 production implementation。
