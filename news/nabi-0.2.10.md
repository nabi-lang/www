# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">Builds that mix the native and LLVM code generators in one program, to test that they work together. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `-C codegen-backend-mix=llvm` compiles about half of a program's codegen units with LLVM and the rest natively, so calls, unwinding and garbage collection cross between the two; it is a testing aid, and `nabi test` takes it too (#420)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10).
