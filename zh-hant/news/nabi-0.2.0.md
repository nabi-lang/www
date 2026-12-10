# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix 通訊端移到 <code>net::unix</code> 並可在 Windows 上使用，行程群組在所有作業系統上都由一個 <code>Command</code> 方法設定，Windows ARM64 支援可變參數 C 函式定義並修正了 C ABI。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的第一個版本。部分匯入路徑有變動，0.1 專案需要做下面「遷移」中的少量修改。

- Unix 網域通訊端位於 `net::unix`。`UnixListener` 和 `UnixStream` 現在也可在 Windows 10 1803 及之後的版本上使用；`UnixDatagram` 仍僅限 Unix，在 Windows 上會拋出 `Unsupported`。
- `Command::process_group` 在所有作業系統上可用。在 Windows 上，`process_group(0)` 會讓子行程在新的行程群組中啟動。
- nabicc 可以為 aarch64-pc-windows-msvc 編譯可變參數 C 函式定義，那裡的可變參數呼叫和 16 位元組聚合現在遵循 MSVC ABI。
- 全部 26 個官方套件已為 0.2 系列發佈，並隨工具鏈一起提供。固定在 0.1 的專案仍會解析到 0.1 版本。

## 遷移

- `use os::unix::net::{UnixListener, UnixStream, UnixDatagram}` 改為 `use net::unix::{...}`。
- `send_with_fd` 和 `recv_with_fd` 是 `UnixSocketExt` 的方法，Unix 上的 prelude 會引入它：呼叫方式不變。
- 刪除 `use os::unix::process::CommandExt`，直接呼叫 `cmd.process_group(pgid)`。
- Windows 上的 `new_process_group()` 改為 `process_group(0)`。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0)。
