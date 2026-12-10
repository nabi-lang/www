# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix sockets move to <code>net::unix</code> and work on Windows, process groups are one <code>Command</code> method on every OS, and Windows ARM64 gets variadic C definitions and C ABI fixes. 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- Unix domain sockets live in `net::unix` and `UnixListener` / `UnixStream` work on Windows 10 1803 and later (#302)
- `Command::process_group` works on every OS; Windows takes `process_group(0)` for a new group (#302)
- nabicc compiles variadic C function definitions for aarch64-pc-windows-msvc, and variadic calls there now match MSVC (#304, #314)

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0)。
