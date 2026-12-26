# Nabi 0.2.13

<!-- date: 2026-12-26 -->

<div class="lead-sm">Android 手機與平板、iPhone 與 iPad 現在是受支援的目標，並已在實體裝置上測試。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的一個修補版本，新增兩個目標：Nabi 程式碼現在可以在手機與平板的 app 中執行。

- `nabi build --target aarch64-linux-android` 為執行 Android 10（API 級別 29）以上版本的 arm64 裝置建置程式與共享函式庫，需要 Android NDK。見[第 30 章](docs:learn/30-android.html)。
- `nabi build --target aarch64-apple-ios` 為執行 iOS 13.4 以上版本的 iPhone 與 iPad 建置靜態函式庫，或供 Swift 呼叫的 XCFramework，需要裝有 Xcode 的 Mac。見[第 28 章](docs:learn/28-ios.html)。

發行之前，測試語料在實體手機上以 `-O0` 與 `-O2` 執行，沒有失敗：Android 上約 1,840 個程式，iOS 18 的 iPhone 上約 1,780 個。少數 app 不允許執行的程式（例如啟動其他程式的）被略過。完整的語料尚未在 iOS 26 或 iPad 上執行過，iOS 裝置上的回溯也未測試。

在 iPhone 上的執行發現了兩個錯誤，都已修正：

- TLS 用戶端在 iOS 上無法運作，因為系統不向 app 列出根憑證。現在會就每個伺服器的憑證詢問系統。
- 當 C 在 `main` 返回之後呼叫 Nabi 程式碼時（例如 `atexit` 回呼），程式可能在結束時停住。

用 Xcode 連結 Nabi 函式庫時，不再為其中每個目的檔顯示警告；讀取巢狀很深的 NABION 時占用的堆疊也更少。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.13)。
