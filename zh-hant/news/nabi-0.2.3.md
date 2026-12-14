# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">面向多個目標的套件：依目標區分的原生與 C 項目，把多個目標合併為 <code>#[cfg]</code> 項的 bindgen，wasm 套件的 JS 膠水模組，以及更平穩的按影格 GC 停頓。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本：現在一個套件就能支援所有目標。現有程式和清單照常建置。

- `native` 項目（`Dep::native`、`Dep::system`、`Dep::framework`）可以帶 `target:`，`c` 可以是一組區塊，每塊有自己的 `target:`。建置只取與其目標相符的部分；鎖定檔全部保留。
- `nabi bindgen --target a,b,c` 一次為多個目標繫結標頭檔並寫成一個檔案，各目標不同之處放在 `#[cfg(..)]` 下。`--merge` 合併逐個目標產生的檔案。
- 為 `wasm32-unknown-unknown` 建置的套件可以附帶 JavaScript 膠水模組（`nabi.nabion` 中的 `js: { modules: [..] }`），`nabi.mjs` 會隨程式一起載入。
- 按影格的次要回收更短更平穩：`gc::Frame` 依據測得的開銷決定新生代大小，次要回收不必掃描全部大型物件即可找到被改動的那些。在 `pause/frame-goal` 基準中 p99 維持在 1 ms 以下。
- 相依套件中的 `#[export_name]` 函式不再導致程式連結因重複符號而失敗。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3)。
