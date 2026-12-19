# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">下載進度列，更快的 SIMD 遮罩歸約，卸載後仍安全的外掛，不再繼承其他執行緒管線的子行程，以及七個新範例。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本：新增範例，加快 SIMD，並修正了行程和外掛。現有程式照常建置。

- `nabi toolchain update`、套件下載以及 nabi.sh 和 install.ps1 安裝腳本在終端機上顯示進度列。
- `Mask::any`、`all` 和 `count` 編譯為單一向量歸約，因此依遮罩離開的 SIMD 迴圈比純量版本更快。
- 子行程不再繼承其他執行緒同時建立的管線或通訊端，因此子行程結束時其管線會讀到結尾。`process::Child` 可以移入執行緒閉包。
- 卸載後呼叫外掛不再當掉，`PluginError` 實作了 `Error`，熱重載會列出變動的函式。
- 七個新範例：hot-reload、plugins、vault、task-runner、curve-fit、mandelbrot 和一個 wasm 元件。
- 在同時有程式庫和程式的套件中，`nabi test` 會建置 README 文件測試；作為 match 分支本體的複合指派或元組指派會提示寫在區塊中。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5)。
