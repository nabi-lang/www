# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API docs as one file for package sites, the language server for the browser, a compiler that runs about 3x faster under gVisor, and move-check and REPL fixes. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series. Nothing breaks: update and rebuild.

- `nabi doc --format nabion` or `--format json` writes a package's whole API as one file, the form package sites read. `nabi doc --sandbox` documents a package you have not vetted: it runs offline, and includes cannot reach outside the package.
- Each release now ships the language server built for the browser, as `nabils-<version>-wasm32.tar.gz`.
- The compiler keeps at most `NABI_JOBS` worker threads per process and reuses them. A small compile under gVisor runs about 3x faster.
- A wasm32-wasip2 program exits with its own exit code.
- The move checker no longer reports a value as sent (E0105) when it was made fresh in a loop body or in another `if` or `match` arm.
- An incremental build no longer links a function to another function's closure or `async` body after an edit.
- A failing REPL cell no longer loses a queued blocking job, and no longer hangs or crashes the session when threads are starting.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1).
