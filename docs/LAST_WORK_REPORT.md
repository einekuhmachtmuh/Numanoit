# 本輪工作報告（2026-12-28：Option B 核准與 Humanoit 底層 source audit）

## 結論

已按使用者決策將 Option B 設為核准執行範圍。Hair grooming 與 Clothing pattern/sewing 明確保留為長期必要核心功能，但移至第一個 body/editor milestone 之後；不得從 roadmap 刪除、也不得改標成 optional。

本輪最大成果是把第一個 Body/Face 研究路徑由 Three.js/editor wrapper 往下追至 Momentum 的 FMR data、joint solver、corrective network、skinning、mesh topology 和 renderer handoff，並將結果寫入獨立文件。這是一份 source-level design audit，不是 native implementation。

## 重要 source findings

1. Humanoit 有 Epic 與 Momentum 兩條 body engine 路徑。Epic character package decoder（character arrays/bind/student/face patches）與 Momentum FMR loader/solver 不是同一格式。本輪把 Momentum 作為第一個底層演算法研究基線；這不等於已承諾 Epic Face parity。
2. Momentum source 有 FMR1 gzip container，header 描述 typed numeric arrays；solver 使用 45 identity coefficients、204 rig parameter channels、127 joints、750 pose features、3,000 hidden units、corrective vector spans、3×4 affine palette 和最多 8 influences 的 linear blend skinning。
3. Body evaluation 還包括 bind-space anatomical sculpt、region masks、forefoot correction、crease fairing、height/floor normalization、weighted normals 和 welded-to-UV-split mesh expansion。它們不是 Three.js Renderer 的功能。
4. Three.js BufferGeometry/BufferAttribute 是 mesh attributes/index 的管理抽象；Mesh/Group/Scene 是 object hierarchy；WebGLRenderer 是 WebGL state/resource submission。Numanoit 應使用 plain C arrays、data descriptors、preallocated solver workspaces 和 explicit draw packets，不複製 JS class/OOP 結構。
5. Humanoit public/body tracked tree 只有 LICENSE.txt 和 NOTICE.txt，未見 momentum.fmr；scripts/body/pack.py 讀取使用者本機 MHR input archives。真實 MHR data acquisition、hash 和 redistribution gate 尚未完成，先用 synthetic fixture，不能宣稱模型 parity。
6. 已核查 fflate 0.8.4 是 TypeScript；zlib 1.3.1、yyjson、cgltf 1.15 是可行的純 C/C99 候選 source；miniz header 明示 zlib-style API 不支援 gzip headers，故不當作直接 FMR gzip 替代。候選尚未 vendored/build/link。

## 文件變更

**新增**
- docs/SOURCE_LOWER_LAYER_AUDIT.md：Momentum source call graph、FMR1 格式、底層演算法次序、C data-oriented architecture、D3D11 renderer boundary、external package audit、debug/error policy、tests/blockers/source references。

**更新**
- FEATURE_SCOPE_OPTIONS.md：Option B 已核准；Hair grooming 與 Clothing pattern/sewing required-later。
- IMPLEMENT_PLAN.md：重排為 Phase 0–12；第一 milestone 在 Phase 6 結束；Phase 8 正式實作必要 Hair/Clothing authoring。
- IMPLEMENT_DETAIL.md：增加結構化錯誤與 NM_DEBUG、Momentum FMR/solver data contract、第一階段 draw-packet renderer。
- TRANSLATE.md：增加底層 source audit 摘要、C dependencies 與限制。
- WORKING_RULES.md：增加 Debug/Release validation 與 debug macro 原則。
- README.md、WORK_PROMPT.txt：更新文件導覽與低階 source audit read-order。
- WORK_STATUS.md、WORK_LOG.md：更新核准範圍、研究成果、阻塞和下一步。
- LAST_WORK_REPORT.md：本文件改為本輪最新報告。

## 下一個實作順序

P1 應先建置 build.sh debug/release、NmResult/NmError/logging、Win32 shell 和 D3D11.1 static-mesh smoke renderer，再做 synthetic mesh/math tests。其後接 FMR1 parser 與 Momentum solver；只有在 MHR asset supply/rights verified 後，才做真實模型 parity。Hair grooming 與 Clothing pattern/sewing 保持 required scope，排在 body/editor milestone 後。

## 驗證範圍與限制

- Numanoit main 起始 HEAD 已確認為 a726d4dab7c8f1f0dfeb763206438c61d35aa751；recursive tree 12 entries、not truncated。新增 source audit 後本輪變更的 11 個文件均已從 main read-back；索引、Option B、Phase 0–12、錯誤/debug 規則與無 native implementation 狀態核對通過。
- Humanoit source pinned 至 b802c2a8429c640fa871c23e3491e76a5778f9f4，Three.js source 參考 r181；C candidate versions/commits 均列於 SOURCE_LOWER_LAYER_AUDIT.md。
- 本輪只改 Numanoit 文件；沒有修改 Humanoit 或 Silk。
- 沒有建立任何 Numanoit C/HLSL/build/test source、沒有編譯、沒有執行 unit tests、沒有 Windows/D3D11.1 runtime、沒有 PE import audit、clean VM run 或 performance benchmark。
- 本輪只深入 Momentum 第一 body path，未完成所有 Humanoit feature modules、全部 hair grooming internals、pattern/sewing solver、shader passes、storage migrations、每一 dependency consumer 和 asset rights 的完整審核。
- Option B 選擇不等於 .humanoit compatibility、Epic engine scope、MHR data redistribution、GLB extension set 或 Rig/Animation parity 已獲批准。
