# Nabi 0.1.10：遞迴型別的檢查更快

<!-- date: 2026-11-29 -->

<div class="lead-sm">Nabi 0.1.10 讓使用遞迴型別的程式碼檢查快了好幾倍。以 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

檢查經由通道傳送的值之後不再被使用的那一步，在遞迴型別上變得很慢：樹，或直譯器的值與作用域。檢查 [interp 範例](https://github.com/nabi-lang/nabi/tree/main/examples/interp) 時這一步就要 26 秒，現在只要 0.7 秒。它找出的錯誤與以前相同：在範例和索引中的所有套件上，結果都沒有變化。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.10)。
