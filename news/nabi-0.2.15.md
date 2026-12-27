# Nabi 0.2.15

<!-- date: 2026-12-27 -->

<div class="lead-sm">Release WebAssembly modules are up to 18 times smaller, and small programs compile a quarter faster. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `nabi build --release` for WebAssembly leaves out the debug info of the runtime and the C library: a hello for the browser is 34 KB instead of 607, and one for `wasm32-wasip2` 57 KB instead of 913; `-g` keeps it (#447)
- A hello compiles at `-O2` in 51 ms instead of 68 with a warm cache, on an Apple silicon Mac (#447)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.15).
