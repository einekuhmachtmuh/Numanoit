# Last Work Report

## 本輪工作

- 依照啟動順序閱讀 `WORKING_RULES.txt`、`docs/WORK_PROMPT.txt`、`docs/DOCUMENT_MAP.md`、`docs/WORK_STATUS.md`；先查既有 source audit owner，未建立重複 specialist 文件。
- 在 `WORKING_RULES.txt` 的 SOURCE READING AND REUSE 加入 cross-source semantic-overlap 規則：沿 exact callers 比較 inputs/outputs、units、coordinate spaces、precision、state/lifetimes、failure behavior，再決定 consolidate kernel、separate module/backend 或 exclude。Commit：`65df621c1e6ad0ee6882c0e83f903bbc9ccc93ad`。
- 深入讀取 Humanoit 1.4.0 Companion/MCP control plane、browser client、projects adapter、filesystem service、release/update/build/install/platform launchers，並補上 source-boundary analysis。Commit：`be22d794b86648dca72ad9c8eb48732ae69d8f0b`。
- 由 `services/cloth-bake.mjs` 沿 child process、tailored/pattern garment scripts、portable/CUDA/Metal/Apple optimizer adapters，追到 original NeDO、NeDO-Blender、NeDO-Metal 的 network、solver、collision/DAT、C99/Warp/Metal kernels 與 selected test sources。相關拆解加入 `TRANSLATE.md` §13.4.1。Commit：`e5f009e50d63bc800f3b235cf24c0de45b28554c`。
- 對 7 個 Humanoit cloth service/backend/setup files 完整閱讀後，更新 `SOURCE_FILE_INVENTORY.csv`。連同前一輪 Companion/community entries，目前 54/2,938 blob contents 已標 CONTENT_VERIFIED，另 2,884 仍 NOT_READ_IN_CENSUS。Inventory commits：`3935b6f09c84904cd64df6781ad7b2b1160864c9`、`865b01ce95441ce1afd315df511aed3af60276af`。
- 同步 `SOURCE_DECOMPOSITION_PLAN.md`、`WORK_STATUS.md`、append-only `WORK_LOG.md`。Coverage count commit：`523b4059c4e190b1a529b5a917bcff6e371feba1`；status commit：`6d83b9fc9e58a78792a3ce0e06735110583fefbc`；log commit：`548985de6b4db4e6c95124735c01259936e58d2f`。

## 核心去重／模組化結論

- Humanoit Companion HTTP bearer pairing 與 MCP WebSocket challenge/proof 是不同 transport/security/lifecycle contracts；不合併成單一 auth/session protocol。
- Browser Companion Projects 是 adapter；filesystem/path/revision/atomic-write owner 是 `services/projects.mjs`；browser directory backend 的 semantics 又不同。
- NeDO learned optimizer 在 PyTorch、NumPy、C99、MLX/Metal 和 optional CUDA 中有多份 backend implementation。對 Numanoit 應定義單一數學 contract/reference 和 C11 baseline；未來 backend 透過 parity tests 替換，不保留數份 solver policy。
- NeDO-Blender C99/NumPy selected kernels 具有明確 source parity tests；NeDO-Metal Warp/Metal collision/DAT 與 NeDO-Blender hash/BVH paths 有功能重疊但資料結構、候選排序、buffer growth、refresh 和數值契約不同，不能直接合併。
- Humanoit portable garment backend 明確混合 NeDO-Metal Warp broadphase/forces/truncate 與 NeDO-Blender network/weights/C99 native bridge；Metal、CUDA、portable 不是同一 solver 的簡單 device switch。
- General cloth/tet、tailored 1/120 與 pattern 1/300 solver 的 state/constraints/material/time-step/post-process 不同，維持分立 solver policy；只抽出經 caller 與數值契約證明等價的底層 primitive。
- NeDO-Blender project license 為 GPL-3.0-or-later；original NeDO 和 NeDO-Metal 為 Apache-2.0。GPL implementation 不作為可直接搬入 Numanoit 的來源；仍須完成 Numanoit license compatibility/attribution review。

## 現況與限制

- SD-0：54/2,938 blobs CONTENT_VERIFIED；2,884 remain NOT_READ_IN_CENSUS；159/159 directories TREE_TYPE_VERIFIED。尚未完成。
- Companion/MCP、Clothing/NeDO 和 Hair 皆仍為 INITIAL SAMPLE；Body/MHR/Momentum/Epic、Rig/Pose/Dynamics、Renderer/Storage 等完整 workflows 也仍未閉合。
- Tests were inspected as source only; none were executed. No Numanoit tests/builds were run. No model weights, sample garment/body/motion assets or binary assets downloaded.
- No production C11/HLSL/Win32/D3D/runtime/build/test implementation started. `SOURCE_DECOMPOSITION_PLAN.md` §8 global implementation-readiness gate remains CLOSED.

## 下一步

依既有順序繼續 SD-0，逐檔讀取餘下 2,884 blobs 並連結 source→feature→caller→consumer→test→rights；其後依工作包閉合 SD-1 Application/Editor/Workspace 與 SD-8 format/storage，繼續完成 Hair、Clothing/NeDO、Body/MHR、Rig/Pose/Dynamics、Renderer、Services 和 test/license graph。每遇到重複功能，先證明數學與資料契約等價，再決定共用 primitive 或保留獨立 backend。只有 §8 全部要求通過後才開始正式移植。
