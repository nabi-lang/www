# Nabi 0.2.9

<!-- date: 2026-12-24 -->

<div class="lead-sm">An optional LLVM code generator, installed as a component and checked against the native one. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series that adds an optional LLVM code generator. Nabi's own code generator stays the default, and existing programs build as before.

- `nabi component add codegen-llvm` installs the LLVM code generator as a separate, signed release asset. Build with it using `-C codegen-backend=llvm`, or set `codegen_backend: "llvm"` in a `nabi.nabion` profile. `nabi component list`, `update` and `remove` manage it.
- `nabi test --cross-check=llvm` builds every test with both code generators, runs each build and fails a test whose two runs exit or print differently. Nabi's own test suite runs this way on every change.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.9).
