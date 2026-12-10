# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix sockets move to <code>net::unix</code> and work on Windows, process groups are one <code>Command</code> method on every OS, and Windows ARM64 gets variadic C definitions and C ABI fixes. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- Unix domain sockets live in `net::unix` and `UnixListener` / `UnixStream` work on Windows 10 1803 and later (#302)
- `Command::process_group` works on every OS; Windows takes `process_group(0)` for a new group (#302)
- nabicc compiles variadic C function definitions for aarch64-pc-windows-msvc, and variadic calls there now match MSVC (#304, #314)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0).
