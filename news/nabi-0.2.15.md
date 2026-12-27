# Nabi 0.2.15

<!-- date: 2026-12-27 -->

<div class="lead-sm">Release WebAssembly modules are up to 18 times smaller, and small programs compile a quarter faster. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A performance release of the 0.2 series. Programs need no changes.

A hello program built with `nabi build --release` for the browser is now 34 KB; it was 607 KB. For `wasm32-wasip2` it is 57 KB, down from 913 KB. Those modules carried the debug info of the runtime and the C library, which is now left out. Function names stay, and `-g` keeps the debug info when you want it. The saving is a fixed amount, so a large program shrinks by a smaller share.

The compiler does less work. On an Apple silicon Mac, a hello at `-O2` with a warm cache compiles in 51 ms instead of 68. The language server that runs in the browser checks an edit in 39 ms instead of 184, because it no longer parses the standard library again each time.

At run time, allocating memory and formatting integers take fewer instructions. One allocation-heavy benchmark uses about 10% fewer CPU cycles; programs that allocate little will see no difference.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.15).
