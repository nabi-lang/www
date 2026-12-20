# Nabi 0.2.6

<!-- date: 2026-12-20 -->

<div class="lead-sm">中間不再夾著 panic 路徑的熱迴圈，可為 wasm32 建置的 C 原始碼，能與 autodiff 一起使用的量綱運算，以及對被 cfg 移除的匯入更清楚的錯誤。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本：最佳化後的迴圈更快也更穩定，wasm32 上可以使用 C，並修正了量綱運算和 cfg 錯誤。現有程式照常建置。

- 最佳化後的原生程式碼把 panic 檢查和慢路徑移到函式末尾，熱迴圈可以一路直行。上方無關程式碼的變動不再讓迴圈速度忽快忽慢，大量配置和 `match` 的程式也更快了。
- C 原始碼、`nabi cc` 和 `nabi bindgen` 支援 wasm32-unknown-unknown，因此像 sqlite 這樣帶 C 程式碼的套件也能為瀏覽器建置。
- 當其他套件也定義了數字在左側的運算子時（例如 units 與 autodiff 一起使用），`2.0 / 3.0km` 這樣的運算式也能正常運作。
- 使用被 `#[cfg]` 移除的 `use` 本應匯入的名稱時，會像函式和型別一樣說明需要哪個 cfg。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.6)。
