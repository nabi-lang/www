# Nabi 0.2.11

<!-- date: 2026-12-25 -->

<div class="lead-sm">更適合處理大型與不可信的 NABION 資料：支援串流與非同步讀寫，記憶體用量大幅減少，derive 可以重新命名欄位。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的修補版本，改進了讀寫 NABION 的標準函式庫模組 `std::nabion`。

- `nabion::Reader` 與 `nabion::Writer` 每次只處理文件的一部分，因此記憶體用量取決於最大的那一部分，而不是整個檔案：在我們的測試中，讀取一個有一百萬列的 157 MB 檔案只用了 44 MB 記憶體，而一次讀入整份則需要 3.1 GB。它們的 `_async` 方法可以對非同步串流做同樣的事。
- `#[derive(Nabion)]` 的欄位現在可以帶選項：`#[nabion(rename = "x")]` 以另一個名稱讀寫，`alias = "x"` 同時接受舊名稱，`skip` 略去該欄位，`omit_none` 不寫出值為 `none` 的欄位。
- 一次讀入整份文件所需的記憶體約為先前的三分之一。讀取來源不可信的文件也更安全：過去可能使程式當掉的深層巢狀結構，現在會回報為錯誤。

升級時有兩點需要注意。無論讀或寫，值最多只能巢狀 256 層。另外，如果 derive 屬性中的某個鍵在所處位置不會被讀取，例如把欄位的選項寫在型別上，現在會產生編譯錯誤，而不再被忽略。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.11)。
