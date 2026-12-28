# Numanoit

Numanoit 是將 [Humanoit](https://github.com/azakhary/humanoit) 的指定功能移植為 **純 C、Win32 API 與 Direct3D 11.1** 原生 Windows 程式的專案。

建置環境為 MSYS2 UCRT64；交付的 EXE 必須能在未安裝 MSYS2 的 Windows 環境獨立執行。這是移植目標，不代表目前已完成原生實作或已通過 PE dependency audit。

## 文件閱讀順序

1. [TRANSLATE.md](docs/TRANSLATE.md)：Humanoit 原始碼、第三方依賴、瀏覽器 I/O、授權限制與 native 對應研究。
2. [SOURCE_LOWER_LAYER_AUDIT.md](docs/SOURCE_LOWER_LAYER_AUDIT.md)：Option B 第一階段功能的 source call graph、Momentum 底層演算法、資料格式、Three.js 去物件化及 C library 原始碼審核。
3. [FEATURE_SCOPE_OPTIONS.md](docs/FEATURE_SCOPE_OPTIONS.md)：已核准的 Option B 與其他功能範圍紀錄。
4. [IMPLEMENT_PLAN.md](docs/IMPLEMENT_PLAN.md)：分階段目標、相依關係與驗收 gates。
5. [IMPLEMENT_DETAIL.md](docs/IMPLEMENT_DETAIL.md)：模組、函式、資源 ownership、資料契約及錯誤處理。
6. [WORK_STATUS.md](docs/WORK_STATUS.md)：目前可核實狀態與下一個工作項目。
7. [WORK_LOG.md](docs/WORK_LOG.md)：日期化工作歷史；不取代 current status。
8. [LAST_WORK_REPORT.md](docs/LAST_WORK_REPORT.md)：最近一次工作報告及驗證界線。
9. [NAMING_CONVENTIONS.md](docs/NAMING_CONVENTIONS.md)：C／HLSL 命名規範。
10. [WORK_PROMPT.txt](docs/WORK_PROMPT.txt) 與 [WORKING_RULES.md](WORKING_RULES.md)：後續工作流程與強制規則。

## 固定技術目標

- Application source：C11；不得以 C++、C++/CLI 或 C++ wrapper 實作 Numanoit runtime。
- Platform：Win32 API；原生 UI、檔案對話框、輸入、執行緒、儲存及程序生命週期。
- Graphics：Direct3D 11.1，最低目標 Feature Level 11_1；shader target 限於 Shader Model 5.0。
- Build：MSYS2 UCRT64 GCC；Release artifact 不得依賴 MSYS2／Cygwin runtime DLL。
- Distribution：獨立的 Windows executable 與必要資產；build-time shader tools、測試工具及開發工具不得混入 runtime package。
- Rendering thread：唯一擁有 D3D11 immediate context 的執行緒；worker 僅處理可安全平行化的 CPU 工作。

## 目前狀態

使用者已核准 Option B：先完成 native shell、D3D11.1、資料／幾何、Momentum 基礎 body/editor 與 persistence；Hair grooming 和 Clothing pattern/sewing 是長期必要核心，但排在第一個 body/editor milestone 之後。Repository 目前仍只有研究與規劃文件，尚無 Numanoit C source、shader、build system、測試結果或已驗證的 Windows executable。不得將文件中的 proposed API、候選方案或預期效能描述成已實作事實。

## 來源

- [Humanoit 原始專案](https://github.com/azakhary/humanoit)
- [Humanoit 1.4.0 source snapshot](https://github.com/azakhary/humanoit/commit/b802c2a8429c640fa871c23e3491e76a5778f9f4)
- [Silk native-d3d11-stable-0.0 branch](https://github.com/einekuhmachtmuh/silk/tree/native-d3d11-stable-0.0) — 只作為純 C／Win32／D3D11.1 文件及工程流程參考，不代表 Numanoit 已有相同實作。
