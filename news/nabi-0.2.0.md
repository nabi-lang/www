# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix sockets move to <code>net::unix</code> and work on Windows, process groups are one <code>Command</code> method on every OS, and Windows ARM64 gets variadic C definitions and C ABI fixes. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

The first release of the 0.2 series. It breaks a few imports, so 0.1 projects need the small changes under Migration.

- Unix domain sockets live in `net::unix`. `UnixListener` and `UnixStream` now work on Windows 10 1803 and later too; `UnixDatagram` stays Unix-only and throws `Unsupported` on Windows.
- `Command::process_group` works on every OS. On Windows, `process_group(0)` starts the child in a new process group.
- nabicc compiles variadic C function definitions for aarch64-pc-windows-msvc, and variadic calls and 16-byte aggregates there now follow the MSVC ABI.
- All 26 official packages are published for the 0.2 series and come with the toolchain. Projects pinned to 0.1 keep resolving the 0.1 releases.

## Migration

- `use os::unix::net::{UnixListener, UnixStream, UnixDatagram}` becomes `use net::unix::{...}`.
- `send_with_fd` and `recv_with_fd` are methods of `UnixSocketExt`, which the prelude brings in on Unix: the calls do not change.
- Drop `use os::unix::process::CommandExt` and call `cmd.process_group(pgid)` directly.
- On Windows, `new_process_group()` becomes `process_group(0)`.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0).
