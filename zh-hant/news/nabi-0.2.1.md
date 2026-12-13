# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API 文件可寫成供套件網站使用的單一檔案，語言伺服器提供瀏覽器版本，編譯器在 gVisor 下快約 3 倍，並修正了移動檢查和 REPL。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本。沒有破壞性變更：升級後重新建置即可。

- `nabi doc --format nabion` 或 `--format json` 把套件的整個 API 寫成一個檔案，即套件網站讀取的格式。`nabi doc --sandbox` 為未經審查的套件產生文件：離線執行，include 不能超出套件目錄。
- 每個版本都附帶為瀏覽器建置的語言伺服器 `nabils-<version>-wasm32.tar.gz`。
- 編譯器每個行程最多保留 `NABI_JOBS` 個工作執行緒並重複使用。gVisor 下的小型編譯快約 3 倍。
- wasm32-wasip2 程式以自身的結束碼結束。
- 移動檢查不再把在迴圈本體或另一個 `if`、`match` 分支中新建的值誤報為已傳送（E0105）。
- 增量建置在修改後不再把函式錯誤地連結到另一個函式的閉包或 `async` 本體。
- 失敗的 REPL 儲存格不再遺失之前排入的阻塞工作，執行緒啟動期間也不再使工作階段卡住或當機。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1)。
