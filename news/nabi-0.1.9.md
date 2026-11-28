# Nabi 0.1.9: examples, std gaps and fixes

<!-- date: 2026-11-28 -->

<div class="lead-sm">Nabi 0.1.9 adds ten whole programs to the repository, fills gaps in std, and fixes what writing them turned up. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

The [examples](https://github.com/nabi-lang/nabi/tree/main/examples) are programs to run on your machine: a parallel grep, a JSON REST server, an async chat server, a CSV report, a crash-safe key-value store, a small interpreter, a CLI parser from a user derive, a path tracer, an orbit simulation checked against Kepler, and C interop. CI builds and tests each one on Linux, macOS and Windows.

std gains `Iterator::filter_map`, `is_terminal()` on the standard streams and files, `join` on arrays, `fs::sync_dir`, and `IoError` in the prelude; Windows consoles show ANSI colours. A `@derive` block reads `#[arg(short = "v")]` values with `@derive_attr(arg, short)`, and an error in derived code points at the `#[derive]` that made it.

A match arm after a block arm needs no comma, debug builds of a large `match` use a fraction of the stack, and buffered output is no longer lost when a server is killed. Two changes can ask for edits: `nabi fmt` now sorts the names inside `use a::{..}`, and the new `unused_fields` lint warns on private fields that are never read.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.9).
