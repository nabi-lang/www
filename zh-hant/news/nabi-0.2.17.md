# Nabi 0.2.17

<!-- date: 2026-12-29 -->

<div class="lead-sm"><code>nabi run --heap-profile</code> 顯示程式的記憶體用在哪裡，測試可以帶參數，新增 128 位元整數，大型堆積上的垃圾回收暫停也短了很多。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

**查看記憶體用在哪裡。** `nabi run --heap-profile` 執行你的程式，然後印出記憶體用得最多時哪些型別占著記憶體、是什麼讓它們存活，以及是哪些行配置了它們。對於伺服器，用 `nabi build --heap-profile` 建置，並以 `NABIR_HEAP_PROFILE=<file>` 啟動：該檔案保存堆積接近最大時的狀態，用 `nabi inspect <file>` 查看。

**帶參數的測試。** 給 `#[test]` 函式寫一個參數，例如 `xs: List<i64>`，`nabi test` 就會用 100 個產生的輸入來執行它。若有輸入失敗，它會尋找以同樣方式失敗的最小輸入，並連同能再次產生它的種子一起印出。自己的型別加上 `#[derive(Generate)]` 即可。

**語言方面。** `i128` 與 `u128` 是新的 128 位元整數。`**` 可以用於 `int`。`A` 與 `B` 都有的方法，可以直接在 `A | B` 型別的值上呼叫，無須 `match`。

**更短的暫停。** 存活物件為 1 GB 時，最長的垃圾回收暫停從 79 毫秒降到 12 毫秒，在 12 核心的 Apple 晶片 Mac 上測得。只有一兩個核心時，改善較小。

我們還寫了一個產生隨機程式並比較各最佳化等級結果的工具，以及一個用 Nabi 撰寫的小型 Web 服務。它們發現的錯誤已經修正，其中包括：TLS 交握被取消時沒有關閉 socket，以及建置會因 `nabi.nabion` 中相依套件的順序而失敗。

若你使用 LLVM 程式碼產生器，請重新安裝該元件：它的版本必須與編譯器相同。完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.17)。
