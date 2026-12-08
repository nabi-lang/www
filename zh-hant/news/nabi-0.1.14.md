# Nabi 0.1.14：除錯器、平行建置、搬移物件的回收器

<!-- date: 2026-12-08 -->

<div class="lead-sm">Nabi 0.1.14 新增除錯器，平行建置，在程式執行時搬移物件，支援 TLS 1.2，讓瀏覽器程式執行在 JS 事件迴圈上，並大幅擴充了語言伺服器的功能。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

`nabi debug` 是一個 Debug Adapter Protocol 伺服器。它驅動 lldb-dap 或 gdb，在啟動前建置程式，並在 panic 時停下。現在 panic 在所有最佳化等級下都會印出回溯，每一幀帶有 `at path:line`。

熱重載成為 `nabi run` 的選項：`nabi run --hot` 把程式碼換入正在執行的程式，`nabi run --release --hot` 用最佳化建置做同樣的事，`nabi run --watch` 在每次儲存時重新建置並重新啟動。`nabi dev` 指令已移除。

編譯器在 `NABI_JOBS` 個執行緒上檢查泛型函式本體並最佳化 MIR，無論執行緒數多少，輸出都相同。編輯之後只重新檢查編輯涉及的泛型函式本體。最佳化器新增全域值編號、堆積到堆疊提升和新的暫存器配置器，並在 `-C float-reassoc` 下以向量方式求浮點和。

回收器在工作執行緒上標記，並維護精確的堆疊映射，因此根可以留在暫存器中。開啟 `-C gc-load-barrier` 後，它還會在程式執行時把物件移出碎片化的區塊。

`std::net::tls` 在 1.3 之外支援 TLS 1.2，依 SNI 選擇憑證，可執行在任何串流之上，AES 與 SHA-256 使用硬體指令。瀏覽器程式透過 `app.run()` 執行在 JS 事件迴圈上，並用 `std::js::call` 和 `std::js::fetch` 呼叫 JavaScript。

語言伺服器可在整個套件中尋找參考和重新命名，並新增內嵌提示、語意標記、程式碼動作、呼叫階層和拉取式診斷。標準函式庫新增 `fs::Watcher`、暫存檔案與目錄、`std::terminal`、`Command::pty`、工作群組、號誌、`OnceCell` 與 `Lazy`、BLAKE3、Argon2id，以及 base32 與百分比編碼。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.14)。
