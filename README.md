# Numanoit

Numanoit 是將 [Humanoit](https://github.com/azakhary/humanoit) 的核准功能重建為 **C11、Win32 API 與 Direct3D 11.1** 原生 Windows 程式的專案。

建置目標為 MSYS2 UCRT64；交付 PE 必須能在未安裝 MSYS2 的 Windows 環境獨立執行。這是目標，不代表目前已完成原生實作或 PE dependency audit。

## 工作入口

每次工作依序讀取：

1. [WORKING_RULES.txt](WORKING_RULES.txt) — 強制工程與證據規則。
2. [WORK_PROMPT.txt](docs/WORK_PROMPT.txt) — 工作啟動、查找既有分析、執行和驗證程序。
3. [DOCUMENT_MAP.md](docs/DOCUMENT_MAP.md) — 文件 owner、權威邊界與任務選讀路由。
4. [WORK_STATUS.md](docs/WORK_STATUS.md) — 最新可核實狀態和下一步。

先讀索引再按主題選讀，不需要每次讀完所有研究文件。

## 研究與設計文件

- [SOURCE_DECOMPOSITION_PLAN.md](docs/SOURCE_DECOMPOSITION_PLAN.md)：Humanoit 全 repository audit、coverage register、work packages 與 production implementation hard gate。
- [SOURCE_LOWER_LAYER_AUDIT.md](docs/SOURCE_LOWER_LAYER_AUDIT.md)：Humanoit 下游 source audit 索引；按 Body/Rig、Renderer、Format、Hair/Clothing、Application/Workspace 閱讀 [specialist analyses](docs/source-audit/)。
- [MHR_SOURCE_TRACE_PLAN.md](docs/MHR_SOURCE_TRACE_PLAN.md)：Meta MHR / PyMomentum / Momentum C++ 上游 source semantics；不下載模型資產。
- [TRANSLATE.md](docs/TRANSLATE.md)：Humanoit repository、dependencies、platform/browser replacement、license 和 build/distribution 總覽。
- [FEATURE_SCOPE_OPTIONS.md](docs/FEATURE_SCOPE_OPTIONS.md)：已核准產品範圍與必要／延後／排除 workflows。
- [NATIVE_REIMPLEMENTATION_PLAN.md](docs/NATIVE_REIMPLEMENTATION_PLAN.md)：Native body/rig flat-data kernels、workspace 與 N0–N8 technical gates。
- [FILE_FORMAT_DESIGN.md](docs/FILE_FORMAT_DESIGN.md)：Native raw/uncompressed project 與 GLB profile 設計。
- [IMPLEMENT_PLAN.md](docs/IMPLEMENT_PLAN.md)：產品 phase 和 acceptance order。
- [IMPLEMENT_DETAIL.md](docs/IMPLEMENT_DETAIL.md)：Proposed C API、ownership/lifetime、threading、error 和 shader ABI。
- [NAMING_CONVENTIONS.md](docs/NAMING_CONVENTIONS.md)：C/HLSL 命名規範。

## 固定技術目標

- Runtime source：C11；禁止 C++、C++ wrapper 或 C++ runtime dependency。
- Platform：Win32 API；原生 UI、輸入、檔案、執行緒與程序生命週期。
- Graphics：Direct3D 11.1，最低 Feature Level 11_1；Shader Model 5.0。
- Build：MSYS2 UCRT64 GCC；Release artifact 不依賴 MSYS2／Cygwin runtime DLL。
- Rendering：D3D11 immediate context 僅由 renderer owner thread 操作；worker 僅執行 CPU 工作。
- Data：不提供 compression/decompression；native project 與 GLB 使用明確 raw/uncompressed representation。

## 目前狀態

Option B 已核准：Hair grooming 與 Clothing pattern/sewing 是長期必要核心，但排在第一個 body/editor milestone 之後。Humanoit 1.4.0 tree 已完整枚舉，內容角色驗證與全 repository source/call graph audit 仍未完成。全域 readiness gate 尚未通過，因此 Numanoit production C11/HLSL/runtime/build/test implementation 尚未開始。MHR 路線為 source algorithm reimplementation，不下載 MHR model assets；沒有相應模型資料時不宣稱 real-model parity。詳見 [WORK_STATUS.md](docs/WORK_STATUS.md)。

## 上游來源

- [Humanoit](https://github.com/azakhary/humanoit) — [查核 snapshot](https://github.com/azakhary/humanoit/commit/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [Silk native D3D11.1 engineering reference](https://github.com/einekuhmachtmuh/silk/tree/native-d3d11-stable-0.0) — 僅作工程流程參考。
