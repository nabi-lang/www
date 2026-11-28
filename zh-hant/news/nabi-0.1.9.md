# Nabi 0.1.9：範例、std 補充與修正

<!-- date: 2026-11-28 -->

<div class="lead-sm">Nabi 0.1.9 在儲存庫中加入十個完整程式，補上 std 的空缺，並修正撰寫這些程式時發現的問題。以 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

[範例](https://github.com/nabi-lang/nabi/tree/main/examples)是在本機執行的程式：平行 grep、JSON REST 伺服器、async 聊天伺服器、CSV 報表、當機安全的鍵值儲存、小型直譯器、以自訂 derive 產生的命令列剖析器、路徑追蹤器、以克卜勒定律驗證的軌道模擬，以及 C 互通。CI 在 Linux、macOS 與 Windows 上逐一建置並測試。

std 新增 `Iterator::filter_map`、標準串流與檔案的 `is_terminal()`、陣列的 `join`、`fs::sync_dir`，`IoError` 進入 prelude；Windows 主控台可顯示 ANSI 色彩。`@derive` 區塊可用 `@derive_attr(arg, short)` 讀取 `#[arg(short = "v")]` 的值，derive 產生程式碼中的錯誤會指向產生它的 `#[derive]`。

區塊分支之後的分支不再需要逗號，大型 `match` 的除錯建置使用的堆疊大幅減少，伺服器被終止時緩衝中的輸出也不再遺失。有兩處變更可能要求修改程式碼：`nabi fmt` 現在會排序 `use a::{..}` 中的名稱，新的 `unused_fields` lint 會警告從未讀取的私有欄位。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.9)。
