# Last Work Report

## 本輪完成

- 已先讀取 `WORKING_RULES.txt`，並按啟動順序檢查工作提示、文件地圖、工作狀態與既有 source audit。
- 在 `WORKING_RULES.txt` 與 `docs/WORK_PROMPT.txt` 加入語言彈性：繁體中文為預設但非強制；大型 source audit、call-graph tracing、algorithm/API decomposition 可優先使用英文，保留原始 identifiers / API names / source terms，不為語言一致重複製作雙語文件。
- Humanoit source pin 未漂移：1.4.0 commit `b802c2a8429c640fa871c23e3491e76a5778f9f4`，recursive tree SHA `9f87847df26956b0fce3f41dcf651f7eb47c0d71`，共 3,097 entries、2,938 blobs。
- 在前一輪完整讀取 `src/start.js` 的基礎上，本輪又完整讀取 31 個 Body/Pose/Rig/Motion source/test blobs，核對每個 blob SHA，並更新 inventory。總計 86/2,938 blobs CONTENT_VERIFIED；2,852 remain NOT_READ_IN_CENSUS。
- 深化 `BODY_RIG_POSE_DYNAMICS.md` §17.3–17.7：Epic createPoser 的 local/control-frame → FK → 3×4 affine palette → CSR deformation → foot lock/clearance/relief/grounding；shape-dependent skin weights 與低秩 predictor；三種不同的 leg solver；poseDrag callers；Footsie motion chain；Momentum scalar rig；Three.js r181 的數學邊界。
- 把各 source/test 的角色、SHA 與本輪查核結果寫回 `SOURCE_FILE_INVENTORY.csv`；同步 `SOURCE_DECOMPOSITION_PLAN.md`、`WORK_STATUS.md`、`WORK_LOG.md` 及本交接報告。

## 主要技術判斷

- Epic `createPoser` 與 Momentum `createRig` 是兩套不同 solver/data contract。Epic 使用 CSR sparse skinning，shape-dependent table 最大保留 12 influences；Momentum rig 使用 127 joints 與 fixed 8 influences。不得合併其 schema。
- `bindDeform` 的 innermost vertex loop 已是 scalar arithmetic；真正需要拆除的是 FK 前段的 per-joint Three.js object graph，並保持 column-major matrix、parent*local order、nonuniform-scale shear、aliasing 和 precision。
- `prepareLegs`（stance/motion support）、`prepareFootLock`（post-skin sole correction）與 `poseDrag`（interactive IK）是三個不同演算法；Footsie 又有獨立的 capture/support/re-solve/contact flow。
- Three.js `0.181.2` 的部分 primitives 已追到原始 arithmetic 及零向量、antiparallel、Euler singularity 等分支；仍需做獨立 fixtures 和全 caller closure。

## 尚未完成／限制

- 86/2,938 只佔 2.93%；尚有 2,852 blobs 未逐檔讀取，Humanoit 全 repository audit 沒有完成。
- 本輪只讀了 `src/motion/frame.js` 的部分內容，因此 inventory 仍維持 NOT_READ_IN_CENSUS；不得把局部 caller trace 冒充完整 read。
- Tests were inspected but not executed. No build/runtime/benchmark/native compilation was performed.
- Model tables, binary assets and generated solver coefficients still need producer/provenance/license review. No Humanoit model assets were downloaded.
- `SOURCE_DECOMPOSITION_PLAN.md` §8 remains CLOSED. No production C11/HLSL/Win32/D3D/runtime implementation was started.

## 下一步

繼續 SD-0 bounded batches，逐檔讀完剩餘 blobs；Body/Pose 下一批優先補齊 `frame.js` 完整流程、所有 motion clip/worker callers、solver-data producers、generated tables 與 independent numerical fixtures。然後回到整體 Humanoit audit，完成 Hair、Clothing、Head/Face、Renderer、App/Workspace、Storage/Formats、Services、Tests/Rights 的全 caller/data/asset graph。只有 §8 全部要求通過後才開始 production implementation。
