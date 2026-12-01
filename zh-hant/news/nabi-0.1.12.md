# Nabi 0.1.12：內建套件的 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 讓 REPL 與 Jupyter 核心啟動時就帶有全部官方套件，只補全工作階段中已有的內容，並把工作階段儲存為 <code>nabi run</code> 能執行的指令碼。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

現在 `nabi repl` 一開始就有 `json`、`regex`、`units`、`table` 等官方套件：寫下 `use json;` 即可使用。在儲存格用到某個套件之前不會建置任何東西，也不會寫入清單。`nabi repl --packages json,regex` 只帶這些套件啟動，`--packages none` 不帶任何套件，`nabi jupyter install --packages .. --name ..` 可以安裝各自帶有不同套件的核心。

`table`、`stats` 等有相依的套件現在也能在工作階段中連結。`:deps` 列出工作階段的套件，`:remove` 移除一個套件，`:doc json` 顯示套件的文件與項目。在 `use units::` 後按 Tab，會依欄列出套件的項目及其種類。只提供工作階段中的套件。

儲存格中會拋出錯誤的呼叫不再需要 `try`。`:save` 會在 `nabi run` 需要的地方補回 `try`，因此儲存的工作階段可以直接作為指令碼執行。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)。
