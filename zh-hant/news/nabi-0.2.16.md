# Nabi 0.2.16

<!-- date: 2026-12-27 -->

<div class="lead-sm">修正了最佳化建置中迴圈可能多執行一次的錯誤；排序、字典計數、文字操作與 <code>nabi check</code> 快了數倍。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

**請升級，並重新建置你的發行程式。** 這個版本修正了一個可能給出錯誤結果卻不報錯的問題，從 0.1.0 到 0.2.15 的所有版本都受影響。

受影響的是先把計數器加一、再用 `>=` 判斷的 `loop` 或 `while true`，例如 `loop { i += 1; if i >= n { break; } }`。在 `-O1` 及以上（包括 `nabi build --release`），其中一部分迴圈會多執行一次。`for` 迴圈、`while i < n` 與 `-O0` 建置一直是正確的。原始碼無須改動，用 0.2.16 重新建置即可。

其餘的改動是效能，數據在 Apple 晶片的 Mac 上測得。整數串列的排序快了約六倍。走訪 `xs[i * n + j]` 的迴圈（例如矩陣乘法）最多快四倍。用 `d[word, default: 0] += 1` 計數時只查找一次鍵，用時不到原來的一半。`find`、`replace`、`join`、`trim`、hex 與 base64 也更快了。

等待工具的時間也更短。我們的 playground 會在編譯時計算很大的表，它的第一次 `nabi check` 從 7.7 秒降到 0.7 秒。檢查一個沒有改動的大型套件從 0.74 秒降到 0.06 秒；在大型套件中，語言伺服器檢查一次編輯快了三到十倍。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.16)。
