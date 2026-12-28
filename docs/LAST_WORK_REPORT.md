# 本輪工作報告（2026-12-29：primitive source trace 與文件權威收斂）

## 結論

已依序閱讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，檢查 Numanoit 起始 HEAD/tree，並直接讀取 pinned MHR、Momentum 與 Humanoit 的關鍵 primitive source。已更新上游 source trace、native plan、downstream audit、文件索引及交接狀態，移除主要重複內容。

本輪開始時 main HEAD：eab5041a49c57eb754788f2ea91834889b830198。起始 tree 有 15 個 tracked blobs，沒有 Numanoit C/HLSL/build/test source。工作僅涉及研究與文件，不代表 native implementation 已開始。

## 新確認的底層 source facts

1. Momentum TransformT<T> 本質上保存 quaternion、translation、uniform scalar scale；composition 是 t1 + q1.rotate(s1*t2)、q1*q2、s1*s2。Quaternion unit length 由 caller 負責，該 struct 不強制 normalize。
2. Eigen Quaternion coeffs storage 為 [x,y,z,w]，constructor 則採 (w,x,y,z)。Numanoit 的 C/HLSL/serialization layout 必須自行明訂。
3. Momentum joint parameter channels 是 [tx,ty,tz,rx,ry,rz,sc]。JointStateT::set 形成 local translation、pre-rotation、Euler axis product、exp2(log2Scale)，再 compose parent。
4. **Source discrepancy**：Momentum joint_state.cpp 的 loop 從 Z、Y、X 順序右乘，實際 code product 是 qpre*qz*qy*qx；同一段 inline comment 卻寫 Rpre*Rx*Ry*Rz。未有 non-commuting numeric fixtures 前，rotation semantics 仍 PENDING。
5. Momentum SkeletonT constructor enforce parent-before-child；SkeletonStateT::set 因而使用 single forward pass。MHR pure-Torch uses pmi level schedule；Humanoit JS uses parent-index traversal。
6. Parameter mapping 各自不同：Momentum row-major sparse A*p + offsets；MHR reference dense einsum mapping，joint offsets另處理；Humanoit 以 param row/column/data arrays 累加。
7. Skinning 也不同：MHR 選 weight > 1e-5；Momentum 固定 8-slot、exact-zero break、setter 靜默 truncate 且不 normalize；Humanoit fixed-slot 用 <=1e-5 break 並另有 ragged offsets path。這些都不是 Numanoit core 應沿用的 contract。
8. Momentum mesh normal path 用 3×3 linear transform 並註記 non-uniform-scale 下非正確 inverse-transpose。Numanoit native plan 保留 canonical-topology normal recomputation 作首版策略。

精確 source details 和 evaluator 差異已集中於 MHR_SOURCE_TRACE_PLAN.md。

## 文件收斂

已修改：
- WORKING_RULES.md、docs/WORK_PROMPT.txt
- docs/MHR_SOURCE_TRACE_PLAN.md
- docs/SOURCE_LOWER_LAYER_AUDIT.md
- docs/NATIVE_REIMPLEMENTATION_PLAN.md
- docs/TRANSLATE.md
- docs/IMPLEMENT_PLAN.md
- docs/DOCUMENT_MAP.md
- docs/WORK_STATUS.md
- docs/WORK_LOG.md
- docs/LAST_WORK_REPORT.md

新的權威分工：
- SOURCE_LOWER_LAYER_AUDIT：Humanoit downstream callers、feature consumers、legacy layout 和 Three.js responsibilities。
- MHR_SOURCE_TRACE_PLAN：MHR/PyMomentum/Momentum primitive 的 upstream source semantics 和 cross-backend differences。
- NATIVE_REIMPLEMENTATION_PLAN：Numanoit C11 data layout、kernel contracts、workspace、CPU/GPU boundary、N0–N8。
- TRANSLATE：全 repository 功能／依賴／platform／license overview。
- IMPLEMENT_PLAN：產品整體 phase；body solver 詳細 gates 委派 native plan。

## 驗證與限制

- 已讀取並比較 pinned source files；source inspection 不是 executable parity test。
- 本輪沒有 C/HLSL implementation、build script 或 tests 可供執行；沒有執行 UCRT64 build、Windows/D3D11.1 runtime、PE import audit、unit tests 或 benchmark。
- 沒有下載 MHR assets、沒有加入模型資料，也沒有新增 runtime dependency。
- 本報告最後更新前，main HEAD 已重新查核為 a432e94d662554f01bdbb99aca1251a9aa96a1c8；recursive tree 為 16 entries / 15 tracked blobs。11 份修改文件已 read-back，relative-link scan 為 0 broken links，heading-level scan 為 0 level jumps；新增的 pinned source links 對應本輪實際讀取的 files。更新本報告本身會再產生一筆 handover commit，最終 HEAD 以該次 GitHub update 回傳值為準。

## 下一步

優先建立 N1 手算與 executable fixtures：非交換旋轉、pre-rotation、parent composition、root、多 root、parent-order permutations、quaternion normalization、precision、inverse-bind palette、skin threshold/zero-gap/CSR rows、normal transforms 和 coordinate/unit rules。並繼續補齊 N0 downstream consumer call graph。只有 fixtures 通過後，才凍結 joint/FK native API 並開始 N2 scalar/math kernels。
