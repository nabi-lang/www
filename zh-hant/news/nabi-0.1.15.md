# Nabi 0.1.15

<!-- date: 2026-12-09 -->

<div class="lead-sm">修正了在 -O2 下導致使用 stats 套件的發佈建置失敗的編譯器當機，以及透過函式指標的可變參數呼叫。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.1.14 的錯誤修正版本。

- 使用 `stats` 套件的程式執行 `nabi build --release` 時不再因內部編譯器錯誤而停止。-O2 的值編號在合併兩個陣列時，留下了指向被丟棄陣列的元素讀取。
- 由 nabicc 編譯的 C 程式碼在 Apple arm64 和 wasm32 上透過可變參數函式指標呼叫時，也能像直接呼叫一樣正確傳遞可變參數。
- 相依於在 `any` 中存放工具鏈型別的函式庫的套件，不再在私有 std 路徑上報 E0034。
- `tests/` 和 `benches/` 中以關鍵字命名的檔案（例如 `gen.nabi`）現在可以建置。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.15)。
