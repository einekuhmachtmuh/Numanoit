# Numanoit 工作狀態

更新日期：2026-12-28
工作 branch：main
目前狀態：**Option B 已核准；底層 source audit 已擴充；native implementation 尚未開始。**

## 1. Repository baseline

- Repository: https://github.com/einekuhmachtmuh/Numanoit
- 本輪開始時 main HEAD：a726d4dab7c8f1f0dfeb763206438c61d35aa751。
- Source of truth：repository main branch current HEAD；歷史 commit 僅作為狀態起點，不覆蓋目前內容。
- Repository 目前仍只有 Markdown/TXT 規劃文件，沒有 Numanoit C source/header、HLSL、build.sh、test source、binary asset manifest 或 runtime executable。
- 沒有執行 MSYS2 UCRT64 build、Windows runtime、D3D11 device test、PE import audit 或 performance test。

## 2. 已核准產品範圍

- Option B：分階段建立 native character editor。
- Hair grooming：**長期必要核心**，在第一個 body/editor milestone 後實作；不能從 roadmap 刪除或降為 optional。
- Clothing pattern/sewing：**長期必要核心**，在第一個 body/editor milestone 後實作；不能從 roadmap 刪除或降為 optional。
- 第一 milestone：Win32 shell + diagnostics、D3D11.1 static-mesh renderer、C math/mesh/data、Momentum body-solver baseline（MHR data 尚未可用時以 synthetic fixtures）、project persistence/interchange contract、basic Body/Face editor。
- 仍待獨立決定：Momentum-only 或含 Epic engine、MHR data supply/redistribution、.humanoit import compatibility、GLB/OBJ subset、Hair/Clothing solver depth、Rig/Animation parity。

## 3. 本輪新增 source-level findings

Humanoit pinned source：b802c2a8429c640fa871c23e3491e76a5778f9f4（Humanoit 1.4.0，2026-12-27）。

- 將 Epic 與 Momentum body source 分開。第一個底層演算法研究切片以 Momentum 的 body/index.js → archive.js → rig.js → shape/region/fairing/forefoot 為基線。
- 拆解 FMR1 gzip wrapper、JSON array descriptor、typed-array payload spans、73,639 canonical vertices、UV seam remap、8 weights/vertex、127 joints、204 rig channels、45 identity channels、750 pose features、3,000 hidden units、corrective network、affine palette 和 8-influence LBS。
- 拆解 body evaluate 順序：parameter config → identity/shape blend → bind-space sculpt/corrections → FK/palette → optional corrective network → LBS → fairing → floor/height normalize → normals → UV expansion。
- Three.js class hierarchy 改為 plain C contiguous arrays、preallocated solver workspace、draw packets 和 renderer-owned GPU resources；Win32 input 驅動 camera state machine。
- 檢查 fflate 0.8.4 source 為 TypeScript；檢查 C 候選 zlib 1.3.1、yyjson、cgltf 1.15；確認 miniz header 的 gzip limitation。候選未 vendored/build/link。
- 確認 Humanoit tracked public/body 只有 LICENSE.txt/NOTICE.txt，未見 momentum.fmr；Packer 使用使用者本機 MHR assets。MHR model data supply/hash/redistribution gate 尚未完成。
- 增加 Debug/Release error contract：NmResult + caller-owned NmError、partial-init-safe cleanup、NM_DEBUG assertion/debug logging；外部資料驗證在 Debug/Release 都必須執行。

詳見：
- docs/SOURCE_LOWER_LAYER_AUDIT.md
- docs/FEATURE_SCOPE_OPTIONS.md
- docs/IMPLEMENT_PLAN.md
- docs/IMPLEMENT_DETAIL.md
- docs/TRANSLATE.md

## 4. 工作文件

- README.md：目標、文件導覽和目前 scope。
- WORKING_RULES.md：工程規範、低階 source audit 讀取順序、錯誤與 debug-mode 規則。
- docs/WORK_PROMPT.txt：resume/read-first 指引。
- docs/FEATURE_SCOPE_OPTIONS.md：Option B 已核准；Hair/Clothing required-later。
- docs/SOURCE_LOWER_LAYER_AUDIT.md：本輪底層 source、資料格式、演算法、C module、外部 libraries 和 tests。
- docs/TRANSLATE.md：原 repo、package、platform mapping 和 source-level findings。
- docs/IMPLEMENT_PLAN.md：Phase 0–12 和 acceptance gates。
- docs/IMPLEMENT_DETAIL.md：Proposed APIs、ownership、error/debug、geometry、MHR、renderer、archive contracts。
- docs/WORK_LOG.md：日期化工作歷史。
- docs/LAST_WORK_REPORT.md：最近一次工作報告。
- docs/NAMING_CONVENTIONS.md：C/HLSL naming rules。

## 5. 下一個工作項目

**P1 — 建立第一條可編譯 vertical slice：**
1. 實作 build.sh debug/release 與最小 diagnostics/error module。
2. Win32 HWND/message lifecycle、QPC/logging、清楚的 partial-init cleanup。
3. 建立 D3D11.1 FL 11_1 smoke renderer，draw 一個 synthetic indexed mesh。
4. 補上 C mesh/math unit fixtures、Debug/Release 相同 invalid-input tests。
5. 再接 Momentum FMR/parser/solver；在實際 MHR data 未供應前保持 synthetic-only，不宣稱 model parity。

## 6. Acceptance evidence

- Option B selection and roadmap state：已更新並從 main read-back 確認。
- Low-level source audit：source files / upstream package source 已抽樣實讀；不是全部 Humanoit repository 或所有 shader/feature source 的完整 audit。
- Numanoit native implementation：尚未開始。
- No UCRT64 build, compiler/test, Windows/D3D11 runtime, PE import audit, clean VM run or performance benchmark has been executed.
- No third-party dependency has been vendored or selected as a final lockfile entry.
