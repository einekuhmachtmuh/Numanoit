# 本輪工作報告（2026-12-29：primitive source trace 與文件權威收斂）

## 結論

已依序閱讀 WORKING_RULES.md、docs/WORK_PROMPT.txt、docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md，檢查 Numanoit 起始 HEAD/tree，並直接追查 pinned MHR、Momentum、Humanoit 和 Momentum 所使用的 Eigen 5.0.1 primitive source。已更新上游 source trace、native plan、downstream audit、文件索引及交接狀態，移除主要重複內容。

本輪文件收斂開始時 main HEAD：eab5041a49c57eb754788f2ea91834889b830198。起始 tree 有 15 個 tracked blobs，沒有 Numanoit C/HLSL/build/test source。工作僅涉及研究與文件，不代表 native implementation 已開始。

## 深入到最底層後確認的 source facts

1. Momentum TransformT 是 quaternion、translation、uniform scalar scale 三個 field；default state 明確設為 identity。point transform 是 t + q.rotate(s*p)；TransformT×TransformT composition 是 (t1+q1.rotate(s1*t2), q1*q2, s1*s2)。TransformT×Affine3 會返回 general Affine3，以保留 shear/non-uniform scale；fromMatrix 只對 uniform-scaled rotation 成立。
2. Eigen 5.0.1 Quaternion 的 coefficient memory order 是 xyzw，scalar constructor 參數順序是 wxyz；default Quaternion constructor 不初始化。Momentum TransformT default constructor 主動使用 Quaternion::Identity()。
3. Eigen 5.0.1 quaternion product 是 Hamilton product，其 component equations 已寫入 MHR_SOURCE_TRACE_PLAN.md；Quaternion×Vector3 實際採用 u=2(q_vec×v)、v'=v+q_w*u+q_vec×u 的最佳化式，不做 normalization。toRotationMatrix 的 3×3 component expansion 也已追查。
4. Eigen SparseMatrix<T,RowMajor> 的 source storage 是 outer index、inner index、value arrays，另有 optional innerNonZeros；Momentum 參數映射的 sparse×column-vector RowMajor implementation 使用兩個交錯 accumulators 再合併。這會改變 floating-point reduction order，不能假定與 scalar left-to-right dot product bitwise 相同。
5. Momentum CMake 允許 Eigen 5.0.x（>=5.0.0 且 <5.1.0）；Pixi package constraint 同為 >=5.0.0,<5.1；其 pixi.lock 在 win-64 等平台 resolve 到 5.0.1。CMake system-package boundary 和 repository lock resolution 已分開記錄。
6. Joint channels 為 [tx,ty,tz,rx,ry,rz,sc]。Momentum joint_state.cpp loop 從 Z、Y、X 逐項右乘，實際 product qpre*qz*qy*qx；同段 inline comment 卻寫 Rpre*Rx*Ry*Rz。非交換 rotation numeric fixtures 尚未執行，因此 convention 仍 PENDING。
7. SkeletonT constructor enforce parent-before-child；SkeletonStateT::set 因此使用 single forward pass。MHR pure-Torch uses pmi level schedule；Humanoit JS uses parent-index traversal。
8. Parameter mapping evaluator path 不同：Momentum row-major sparse A*p + offsets，MHR reference dense einsum mapping 且 joint offsets 另處理，Humanoit 以 param row/column/data arrays 累加。
9. Skinning path 也不同：MHR 選 weight > 1e-5；Momentum 固定 8-slot、exact-zero break、setter 靜默 truncate 且不 normalize；Humanoit fixed-slot 用 <=1e-5 break 並另有 ragged offsets path。Numanoit core 應採 validated variable-length influences，而不複製 legacy constraints。
10. Momentum mesh normal path 用 3×3 linear transform 並註記 non-uniform-scale 下非正確 inverse-transpose；Numanoit native plan 首版採 canonical-topology normal recomputation。

Momentum dependency evidence、Eigen source links、MHR/Humanoit evaluator comparisons 和待解差異集中於 MHR_SOURCE_TRACE_PLAN.md。Numanoit deterministic reduction 和 native kernel contracts 集中於 NATIVE_REIMPLEMENTATION_PLAN.md。

## 文件職責收斂與變更

已修改：
- WORKING_RULES.md、docs/WORK_PROMPT.txt
- docs/DOCUMENT_MAP.md、docs/WORK_STATUS.md
- docs/MHR_SOURCE_TRACE_PLAN.md
- docs/SOURCE_LOWER_LAYER_AUDIT.md
- docs/NATIVE_REIMPLEMENTATION_PLAN.md
- docs/TRANSLATE.md、docs/IMPLEMENT_PLAN.md
- docs/WORK_LOG.md、docs/LAST_WORK_REPORT.md

權威邊界：
- SOURCE_LOWER_LAYER_AUDIT：Humanoit downstream callers、feature consumers、legacy layout 和 Three.js responsibilities。
- MHR_SOURCE_TRACE_PLAN：MHR/PyMomentum/Momentum/Eigen primitive source semantics 和 cross-backend differences。
- NATIVE_REIMPLEMENTATION_PLAN：Numanoit C11 flat-data、kernel contracts、workspace、CPU/GPU boundary、N0–N8。
- TRANSLATE：全 repository 功能、依賴、platform、browser API 與 license overview。
- IMPLEMENT_PLAN：產品整體 phase；body solver technical gates 委派 native plan。
- DOCUMENT_MAP：唯一文件職責與任務閱讀路由。

## 驗證與限制

- 11 份修改文件已由 GitHub fetch/read-back；文件 relative-link scan 為 0 broken links，Markdown heading level scan 為 0 level jumps。
- Recursive tree 起始／最後檢查維持 15 個 tracked blobs；本輪沒有新增、刪除或移動 repository files。
- 已讀 source links 固定到實際查核的 commit/tag。Eigen 5.0.1 source docs 頁首標示 5.0.1-dev+bc3b3987，對應 tag commit bc3b39870ecb690a623a3f49149a358b95c5781d。
- 本輪沒有 C/HLSL implementation、build script 或 tests 可供執行；沒有執行 UCRT64 build、Windows/D3D11.1 runtime、PE import audit、unit tests、Eigen/Momentum executable tests 或 benchmark。
- 沒有下載 MHR assets、沒有加入模型資料，也沒有新增 runtime dependency。
- 上述 source trace 尚未涵蓋每個 Eigen architecture/SIMD specialization、compiler lowering、runtime codegen；也沒有 numeric fixtures，因此不能宣稱 bitwise/cross-backend parity。

## 下一步

優先 N0/N1：繼續補齊 Humanoit downstream consumer call graph，並建立 independent hand-calculated/executable fixtures，覆蓋非交換旋轉、pre-rotation、parent composition、root/multiple root、FK permutation、quaternion layout/normalization、sparse reduction order、precision、inverse-bind palette、skin zero-gap/threshold/CSR rows、normal transforms、coordinate/unit rules。只有 fixtures 通過後，才凍結 joint/FK native API 並開始 N2 scalar/math kernels。