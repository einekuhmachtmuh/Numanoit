# Numanoit

Numanoit 是將 [Humanoit](https://github.com/azakhary/humanoit) 的指定功能移植為 **純 C、Win32 API 與 Direct3D 11.1** 原生 Windows 程式的專案。

建置環境為 MSYS2 UCRT64；交付的 EXE 必須能在未安裝 MSYS2 的 Windows 環境獨立執行。這是移植目標，不代表目前已完成原生實作或已通過 PE dependency audit。

## 文件閱讀順序

1. [TRANSLATE.md](docs/TRANSLATE.md)：Humanoit 原始碼、第三方依賴、瀏覽器 I/O、授權限制與 native 對應研究。
2. [FEATURE_SCOPE_OPTIONS.md](docs/FEATURE_SCOPE_OPTIONS.md)：建議不移植、延後及保留的功能，以及三種產品範圍供決策。
3. [IMPLEMENT_PLAN.md](docs/IMPLEMENT_PLAN.md)：分階段目標、相依關係與驗收 gates。
4. [IMPLEMENT_DETAIL.md](docs/IMPLEMENT_DETAIL.md)：模組、函式、資源 ownership、資料契約及錯誤處理。
5. [WORK_STATUS.md](docs/WORK_STATUS.md)：目前可核實狀態與下一個工作項目。
6. [WORK_LOG.md](docs/WORK_LOG.md)：日期化工作歷史；不取代 current status。
7. [LAST_WORK_REPORT.md](docs/LAST_WORK_REPORT.md)：最近一次工作報告及驗證界線。
8. [NAMING_CONVENTIONS.md](docs/NAMING_CONVENTIONS.md)：C／HLSL 命名規範。
9. [WORK_PROMPT.txt](docs/WORK_PROMPT.txt) 與 [WORKING_RULES.md](WORKING_RULES.md)：後續工作流程與強制規則。

## 固定技術目標

- Application source：C11；不得以 C++、C++/CLI 或 C++ wrapper 實作 Numanoit runtime。
- Platform：Win32 API；原生 UI、檔案對話框、輸入、執行緒、儲存及程序生命週期。
- Graphics：Direct3D 11.1，最低目標 Feature Level 11_1；shader target 限於 Shader Model 5.0。
- Build：MSYS2 UCRT64 GCC；Release artifact 不得依賴 MSYS2／Cygwin runtime DLL。
- Distribution：獨立的 Windows executable 與必要資產；build-time shader tools、測試工具及開發工具不得混入 runtime package。
- Rendering thread：唯一擁有 D3D11 immediate context 的執行緒；worker 僅處理可安全平行化的 CPU 工作。

## 目前狀態

本 repository 目前建立的是研究與規劃文件。尚無 Numanoit C source、shader、build system、測試結果或已驗證的 Windows executable。不得將文件中的 proposed API、候選方案或預期效能描述成已實作事實。

## 來源

- [Humanoit 原始專案](https://github.com/azakhary/humanoit)
- [Humanoit 1.4.0 source snapshot](https://github.com/azakhary/humanoit/commit/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [Silk native-d3d11-stable-0.0 branch](https://github.com/einekuhmachtmuh/silk/tree/native-d3d11-stable-0.0) — 只作為純 C／Win32／D3D11.1 文件及工程流程參考，不代表 Numanoit 已有相同實作。
