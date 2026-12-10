# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix 套接字移到 <code>net::unix</code> 并可在 Windows 上使用，进程组在所有操作系统上都由一个 <code>Command</code> 方法设置，Windows ARM64 支持可变参数 C 函数定义并修复了 C ABI。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的第一个版本。部分导入路径有变化，0.1 项目需要做下面“迁移”中的少量修改。

- Unix 域套接字位于 `net::unix`。`UnixListener` 和 `UnixStream` 现在也可在 Windows 10 1803 及以后版本上使用；`UnixDatagram` 仍仅限 Unix，在 Windows 上会抛出 `Unsupported`。
- `Command::process_group` 在所有操作系统上可用。在 Windows 上，`process_group(0)` 会让子进程在新的进程组中启动。
- nabicc 可以为 aarch64-pc-windows-msvc 编译可变参数 C 函数定义，那里的可变参数调用和 16 字节聚合现在遵循 MSVC ABI。
- 全部 26 个官方包已为 0.2 系列发布，并随工具链一起提供。固定在 0.1 的项目仍会解析到 0.1 版本。

## 迁移

- `use os::unix::net::{UnixListener, UnixStream, UnixDatagram}` 改为 `use net::unix::{...}`。
- `send_with_fd` 和 `recv_with_fd` 是 `UnixSocketExt` 的方法，Unix 上的 prelude 会引入它：调用方式不变。
- 删除 `use os::unix::process::CommandExt`，直接调用 `cmd.process_group(pgid)`。
- Windows 上的 `new_process_group()` 改为 `process_group(0)`。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0)。
