# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">為遊戲打基礎：按影格執行的垃圾回收器，能繫結常數和列舉的 SDL3 與 WebGPU C 繫結，<code>thread::sleep_until</code>，以及更清楚的型別錯誤。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本，為遊戲打下基礎。程式照常建置；用這一版 `nabi bindgen` 重新產生的繫結可能需要少量修改（見下面的列舉）。

- `bare::gc::Frame` 讓回收器配合影格迴圈：每個影格呼叫 `begin` 和 `end`，次要回收就在影格結尾、在給定的停頓預算內進行。`counters`、`last_pauses` 和 `allocated` 不必加鎖即可觀察其行為。舊的大型物件越積越多時，次要停頓也不再變長。
- `nabi bindgen` 能處理 SDL3、webgpu.h 這樣的真實 C 標頭檔：把 `static const` 值和 `WGPU_*_INIT` 初始化器繫結為 `const`，用 `--allow`、`--block` 及以標頭檔為單位的選項選擇繫結內容，用 `--const-type` 設定巨集常數的型別，用 `--use` 重用另一個模組的宣告。
- 具名 C 列舉成為每個值一個變體的 Nabi 列舉。把這些值和整數比較的程式碼需要小改；旗標列舉可用 `--int-enum` 保留為整數。
- `std::thread::sleep_until(deadline)` 睡眠到某個 `Instant`，適合固定頻率的迴圈。
- 型別不符時以別名稱呼和型別，`pub use m::*` 也會重新匯出 `extern` 函式，在需要 `Dict` 的位置寫 `{}` 會提示改用 `Dict::new()`。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2)。
