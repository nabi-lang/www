# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">Builds that mix the native and LLVM code generators in one program, to test that they work together. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A small patch release of the 0.2 series that adds one testing aid for the optional LLVM code generator. Existing programs build as before.

- `-C codegen-backend-mix=llvm` compiles about half of a program's codegen units with LLVM and the rest with Nabi's own code generator, then links them into one program. Calls, stack unwinding and garbage collection then cross between the two, which `nabi test --cross-check=llvm` alone does not exercise. `nabi test` takes the option too, and `-vv` shows which units LLVM compiled. It needs the component: `nabi component add codegen-llvm`.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10).
