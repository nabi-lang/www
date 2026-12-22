# Nabi 0.2.8

<!-- date: 2026-12-21 -->

<div class="lead-sm">x86_64 上的向量與純量迴圈更快，Windows 上的非同步計時器更準。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的修補版本，加快 x86_64 上產生的程式碼，並修正 Windows 上的計時精度。現有程式照常建置。

- 在 x86_64 上，帶溢位檢查的 32 位元乘法和位元組內積迴圈現在用 SSE2 向量化，`-C target-cpu` 允許時使用 SSE4.1 或 AVX2。溢位時仍和以前一樣 panic。最佳化後的純量迴圈也把更多值留在暫存器中。位元組內積在 SSE2 基準上快了約 9 倍。
- 在 Windows 上，`task::sleep` 等非同步計時器和 `thread::sleep` 一樣準時喚醒，不再最多晚一毫秒。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.8)。
