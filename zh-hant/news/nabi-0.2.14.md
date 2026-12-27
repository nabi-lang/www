# Nabi 0.2.14

<!-- date: 2026-12-27 -->

<div class="lead-sm">Intel Mac 現在是受支援的建置目標，非同步 WASI 程式在關閉 socket 後不再停住。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的一個小修補版本：一個新目標與一處修正。

在 Apple 晶片的 Mac 上，`nabi build --target x86_64-apple-darwin` 為執行 macOS 10.12 以上版本的 Intel Mac 建置程式。macOS 的發行壓縮檔都帶有所需的執行階段，無須另外安裝。發行之前，完整的測試語料在一台執行 macOS 26 的 Intel Mac 上以 `-O0` 與 `-O2` 跑過，現在每晚都會執行。工具鏈本身仍需要 Apple 晶片的 Mac；沒有給 Intel Mac 的發行壓縮檔。

修正針對使用 WASI 的 WebAssembly 非同步程式。程式關閉一個執行階段仍在監看的 socket 時，可能不再推進，並一直占滿一個 CPU 核心。更早的版本也有這個錯誤，如果你在 WASI 下執行網路程式，請升級。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.14)。
