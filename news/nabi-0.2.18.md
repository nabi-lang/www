# Nabi 0.2.18

<!-- date: 2026-12-29 -->

<div class="lead-sm">Async servers no longer slow down and leak on long connections, a rare hang of async sockets on Windows is gone, and <code>int</code> works in <code>match</code>, <code>for</code> and constants. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- **Servers: update.** A task that waited on channels or with time limits again and again, such as a kept-alive connection of an `http` server, slowed down and used more memory with every wait. A hello server on Linux answers about five times as many requests per second, in a fifth of the memory (#467)
- **Windows: update.** An async socket read or write could wait forever for data that had arrived (#470)
- `match` takes literals and ranges on `int`, `i128` and `u128`; `for i in 0..n`, constants past `i64` and `let i = 0` followed by a use as `int` work too (#468)
- A macro or derive could mix a name of its template with one of the caller's and give a wrong result without an error (#468)
- A `#[cfg]` test that can never hold, such as `target_os = "darwin"` or `unix`, is a warning that says what to write (#468)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.18).
