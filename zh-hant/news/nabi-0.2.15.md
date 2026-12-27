# Nabi 0.2.15

<!-- date: 2026-12-27 -->

<div class="lead-sm">發行建置的 WebAssembly 模組最多縮小到原來的十八分之一，小程式的編譯時間減少四分之一。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的一個效能版本。程式無須改動。

用 `nabi build --release` 為瀏覽器建置的 hello 程式現在是 34 KB，之前是 607 KB。`wasm32-wasip2` 的從 913 KB 降到 57 KB。這些模組過去帶有執行階段與 C 函式庫的除錯資訊，現在不再包含。函式名稱仍然保留；需要除錯資訊時加上 `-g`。減少的大小是固定的，所以程式越大，縮小的比例越小。

編譯器的工作也變少了。在 Apple 晶片的 Mac 上，有快取時以 `-O2` 編譯 hello 從 68 ms 降到 51 ms。在瀏覽器中執行的語言伺服器不再每次重新剖析標準函式庫，檢查一次編輯從 184 ms 降到 39 ms。

執行時，配置記憶體與格式化整數所需的指令更少。一個大量配置的基準測試少用約 10% 的 CPU 週期；很少配置記憶體的程式不會有差別。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.15)。
