# Nabi 0.1.12：內建官方套件的 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 讓 REPL 與 Jupyter 核心一啟動就帶有工具鏈附帶的所有官方套件，並能把工作階段儲存為可用 <code>nabi run</code> 執行的指令碼。以 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

`nabi repl` 與 Jupyter 核心現在啟動時就帶有官方套件：`use json;` 立即可用，在儲存格用到之前不會建置任何東西。以 `--packages <names>` 選擇工作階段包含哪些套件（`none` 表示不包含）。有相依套件的套件（如 `table` 與 `stats`）也能在 REPL 中連結。`:deps` 列出工作階段的套件，`:remove` 移除一個，`:doc json` 在使用前顯示套件的文件。

儲存格中會擲出錯誤的呼叫不需要 `try`：出錯時會印出錯誤。`:save` 會把 `try` 加回去，因此儲存的指令碼可以用 `nabi run` 執行。自動完成只列出工作階段中的套件，並依種類分欄顯示。

`nabi jupyter install --packages <names>` 會保留核心的套件，`--name <id>` 可以並排安裝多個核心。在 Windows 上，從 PowerShell 7 中啟動的 Windows PowerShell 現在也能執行 `install.ps1`。

完整的變更列表請見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)。
