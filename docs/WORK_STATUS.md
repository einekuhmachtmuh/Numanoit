# Numanoit 工作狀態

更新日期：2026-12-28
工作 branch：main
目前狀態：**Option B 已核准；Humanoit 下游 Momentum source audit 已建立；MHR upstream trace preparation 已建立；native implementation 尚未開始。**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- 本次工作啟動時 main HEAD：`51a9791d975a97329369f24eeef42999dd74ef83`（docs: clarify current branch source of truth）。
- 本次新增文件前的文件系列提交基準：`a09611ce30c4dbc0ef2b371a5a15700093641a2b`；後續文件更新會繼續推進 main。**目前 HEAD 必須在每次工作開始時即時查詢，不以本欄舊 SHA 代替。**
- Repository 目前仍只有 Markdown/TXT 規劃文件，沒有 Numanoit C source/header、HLSL、build.sh、test source、binary asset manifest 或 runtime executable。
- 沒有執行 MSYS2 UCRT64 build、Windows runtime、D3D11 device test、PE import audit 或 performance test。

## 2. 已核准產品範圍與仍待決項

- Option B：分階段建立 native character editor。
- Hair grooming：**長期必要核心**，在第一個 body/editor milestone 後實作；不能從 roadmap 刪除或降為 optional。
- Clothing pattern/sewing：**長期必要核心**，在第一個 body/editor milestone 後實作；不能從 roadmap 刪除或降為 optional。
- 第一 milestone：Win32 shell + diagnostics、D3D11.1 static-mesh renderer、C math/mesh/data、Momentum body-solver baseline、project persistence/interchange contract、basic Body/Face editor。
- 仍待獨立決定：Momentum-only 或含 Epic engine、MHR model data 的 local-use/redistribution policy、.humanoit import compatibility、GLB/OBJ subset、Hair/Clothing solver depth、Rig/Animation parity。
- Phase 0 已改為要求先完成 MHR upstream trace；不依賴 MHR assets 的 Win32 shell、D3D11.1 renderer 和 synthetic geometry/tests 可平行先行。

## 3. Humanoit downstream source audit

Humanoit pinned source：`b802c2a8429c640fa871c23e3491e76a5778f9f4`（Humanoit 1.4.0，2026-12-27）。

- Epic 與 Momentum 是不同 body engine 路徑。Epic character package decoder 和 Momentum FMR/rig evaluator 不可合併成同一格式或 solver。
- Momentum downstream path：`src/app/models.js` → `src/body/index.js` → `src/body/archive.js` → `src/body/rig.js` → shape/regions/creases/forefoot helpers。
- FMR1 是 Humanoit packer 將 MHR converted NPZ arrays repack 成 gzip-wrapped typed-array container 的格式；不是 Meta MHR 原始 NPZ schema。
- 已抽樣追蹤 FMR descriptor、canonical/UV-split topology、8 influences、127 joints、204 rig channels、45 identity channels、750 pose features、3,000 hidden ReLU units、corrective vectors、affine palette 和 LBS；這不是所有 source branches 的完整 audit。
- `src/body/index.js` 另外加入 Humanoit proportional sculpt、forefoot/lip adjustment、fairing、height/floor normalization、normals 和 render topology expansion；必須與 MHR core evaluator 分開驗證。

詳見 `docs/SOURCE_LOWER_LAYER_AUDIT.md`。

## 4. MHR upstream trace — 初步確認與狀態

Pinned source baselines：
- Meta MHR v1.2.2：`137525d1f27011afe65e475b9b3071518d43f954`。
- Meta Momentum/PyMomentum v0.1.114：`d4583d9c8cc29a4d2754a9b42962d5aa2bff3ff6`。
- Humanoit 1.4.0：`b802c2a8429c640fa871c23e3491e76a5778f9f4`。

已確認：
- MHR v1.2.2 official release metadata 提供 common bundle（對應 `rig.npz`）和 LOD0 bundle（對應 `lod0.npz`）；Meta 的 release-check source 會驗證 bundles 和原始 assets 的轉換關係。
- common ZIP metadata：241,332 bytes，SHA-256 `e8fa874ccdaa12a87ee830d5aac84581c68bde6dceb919836d75c39671c05724`。
- LOD0 ZIP metadata：105,456,872 bytes，SHA-256 `9fb40c41bb2a629c670c2133bde36341546ee37a08ed0128ea2cbe3eb8fb9183`。
- MHR v1.2.2 `pixi.lock` 使用 PyMomentum 0.1.114 的 platform-specific package builds；`convert_assets.py` 也把 source Momentum version 寫入 rig data。
- MHR 有 pure-Torch path（`mhr._model.MHR` + `mhr._torch_rig.TorchCharacter`）和 PyMomentum-backed path（`mhr.mhr.MHR` + `pymomentum.torch.character.Character`）；Meta 提供 parity test 比較兩者。
- PyMomentum C++ source、Python geometry bindings、Torch FK/skinning backend 是不同層；不得把它們概括為單一「MHR Python solver」。
- MHR repository code 為 Apache-2.0；Momentum/PyMomentum repository code 為 MIT。這兩者不決定 release archive 內 model data 的全部散布權利。

尚未完成：
- 本輪未下載 common/LOD0 ZIP 或原始 assets.zip，未重新計算本地 SHA-256，也未閱讀 archive 內實際 `LICENSE.txt`。
- 未完成 NPZ→FMR1→JS 每個 array 的 lineage table。
- 未完成 PyMomentum C++/Python/Torch/Triton 完整 call graph；目前為關鍵檔案抽樣。
- 未在相同真實 assets 下執行 Meta reference parity、Humanoit JS comparison 或 Numanoit C comparison。
- 未完成 model-data redistribution review；不得把 release URL 可存取推論為 Numanoit 可再散布。

追溯程序與 MHR-TRACE-READY gate：`docs/MHR_SOURCE_TRACE_PLAN.md`。目前狀態是 **source refs pinned / release metadata located / local bytes unverified / full numerical trace pending / redistribution pending**。

## 5. 工作文件職責

- `README.md`：專案定位、固定技術目標和入口。
- `WORKING_RULES.md`：強制工程、證據、資源管理、授權及驗收規則。
- `docs/WORK_PROMPT.txt`：每次工作的啟動、執行、驗證和收尾程序。
- `docs/DOCUMENT_MAP.md`：所有 docs 的職責、權威邊界和任務選讀路由。
- `docs/FEATURE_SCOPE_OPTIONS.md`：Option B 決策和功能範圍。
- `docs/TRANSLATE.md`：Humanoit 全 repo、依賴、browser/platform mapping 和授權總覽。
- `docs/SOURCE_LOWER_LAYER_AUDIT.md`：Humanoit 下游 Momentum/FMR source call graph、資料及演算法 audit。
- `docs/MHR_SOURCE_TRACE_PLAN.md`：Meta MHR/PyMomentum → Humanoit port → Numanoit C 的上游追溯計畫和 gates。
- `docs/IMPLEMENT_PLAN.md`：Phase 0–12、實作相依與 acceptance gates。
- `docs/IMPLEMENT_DETAIL.md`：Proposed C API、ownership、error/debug、geometry、MHR、renderer、archive contracts。
- `docs/NAMING_CONVENTIONS.md`：C/HLSL naming rules。
- `docs/WORK_LOG.md`：append-only 日期化工作歷史。
- `docs/LAST_WORK_REPORT.md`：最近一輪完整工作報告。

實際選讀條件依 `docs/DOCUMENT_MAP.md`；不要求每個任務讀完所有 docs，但每次都必須讀工作規則、prompt、document map 和 current status。

## 6. 下一個工作項目

**P0 — MHR trace M1/M2：**
1. 在 Numanoit checkout 外的 private scratch 下載 Meta MHR v1.2.2 common + LOD0 bundles。
2. 驗 ZIP 安全結構、release size/digest、本地 SHA-256、NPZ member inventory，並閱讀實際 embedded `LICENSE.txt`。
3. 追 `mhr/_rig_schema.py`、`scripts/convert_assets.py`、Humanoit `scripts/body/pack.py`，建立第一版 `rig.npz`/`lod0.npz` → FMR1 array → JS consumer lineage table。
4. 若工具無法下載或驗證，保留 PENDING/BLOCKED 並提供官方連結；不改用不同版 MHR assets。

**可平行工作：**
- P1 — 建立 build.sh debug/release、最小 diagnostics/error module、Win32 shell。
- P2 — D3D11.1 FL 11_1 smoke renderer，draw synthetic indexed mesh。
- P3 — C math/mesh/data synthetic fixtures 及 Debug/Release 相同 invalid-input tests。

## 7. Acceptance evidence / limitations

- Option B selection：已記錄。
- Humanoit lower-layer source audit：已做關鍵 source 抽樣與 call graph；未涵蓋所有 features/branches。
- MHR upstream trace plan：已建立；尚未達 MHR-TRACE-READY。
- Document routing/core rules：已新增文件地圖並更新啟動規則；文件尚須持續依實際任務驗證其可用性。
- Numanoit native implementation：尚未開始。
- 本輪沒有執行 UCRT64 build、C tests、Windows/D3D11 runtime、PE import audit、clean VM run 或 performance benchmark。
- 沒有新增任何真實 MHR binary/asset 到 repository；沒有核准任何 model-data redistribution。
- 沒有第三方 dependency 被 vendored 或選為最終 lockfile dependency。
