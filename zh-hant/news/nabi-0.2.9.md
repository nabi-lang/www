# Nabi 0.2.9

<!-- date: 2026-12-24 -->

<div class="lead-sm">選用的 LLVM 程式碼產生器，以元件形式安裝，並可與 Nabi 自己的程式碼產生器對照檢查。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的修補版本，新增了選用的 LLVM 程式碼產生器。預設仍是 Nabi 自己的程式碼產生器，現有程式的建置方式不變。

- 以 `nabi component add codegen-llvm` 安裝 LLVM 程式碼產生器，它以單獨簽署的發行檔案提供。使用 `-C codegen-backend=llvm`，或在 `nabi.nabion` 的建置設定檔中寫 `codegen_backend: "llvm"`，即可用它建置。以 `nabi component list`、`update` 與 `remove` 管理它。
- `nabi test --cross-check=llvm` 以兩種程式碼產生器分別建置並執行每個測試；兩次執行的結束狀態或輸出不同，該測試即失敗。Nabi 自己的測試在每次變更時都這樣執行。

完整的變更清單見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.9)。
