# Nabi 0.2.4

<!-- date: 2026-12-17 -->

<div class="lead-sm">精確的 <code>gc::Frame</code> 停頓報告，<code>Frame::cancel</code>，<code>no_collect</code> 區域內不再進行的提議回收，以及立即生效的 REPL 中斷。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本：修正了按影格回收器和 REPL。現有程式照常建置。

- `gc::FrameGc::max_pause_ns` 現在統計影格內的每一次停頓，不論有多少次，而不只是最後 64 次。
- `gc::Frame::cancel` 關閉一個開啟的影格而不進行回收。執行緒結束時仍開啟的影格不再拖住回收，`Frame::new` 只會降低停頓目標，因此預算不同的影格維持最小的那個。
- `gc::collect_young_within` 和 `gc::Frame::end` 只是提議一次回收：只要任一執行緒上有開啟的 `gc::no_collect` 區域，它們就不再回收。明確的 `gc::collect` 仍會回收。
- 中斷 REPL 或 Jupyter 儲存格會立即結束它，包括儲存格仍在準備、編譯尚未開始的時候。
- `nabi fmt` 保留每個 `where` 述詞的縮排，`?` 佔位的精度作用於集合中的每個數字。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.4)。
