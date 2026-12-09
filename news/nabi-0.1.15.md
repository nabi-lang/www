# Nabi 0.1.15

<!-- date: 2026-12-09 -->

<div class="lead-sm">Fixes a compiler crash at -O2 that broke release builds using the stats package, and variadic calls through function pointers. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A bug-fix release for 0.1.14.

- `nabi build --release` of a program that uses the `stats` package no longer stops with an internal compiler error. Value numbering at -O2 joined two arrays and left an element read naming the one it dropped.
- C code compiled by nabicc passes variadic arguments correctly through a variadic function pointer on Apple arm64 and wasm32, as a direct call does.
- A package depending on a library that stores toolchain types in `any` no longer fails with E0034 on a private std path.
- Files in `tests/` and `benches/` named after a keyword, such as `gen.nabi`, build.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.15).
