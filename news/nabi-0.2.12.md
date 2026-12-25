# Nabi 0.2.12

<!-- date: 2026-12-25 -->

<div class="lead-sm">64-bit RISC-V Linux is now tested on real hardware every night, not only under qemu. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A small patch release of the 0.2 series, about one target: `riscv64gc-unknown-linux-gnu`.

- Every night the test corpus, the C ABI tests and the plugin tests now run on a real riscv64 machine, at `-O0` and `-O2`. Until now they ran only under qemu. The first full run on hardware passed without a change to the compiler.
- A build for riscv64 no longer prints the note that it is tested under qemu only. ppc64le and s390x still print it, until they run on real machines too.

The machines are lent by [RISE](https://riseproject.dev), which runs free riscv64 runners for open source projects. Their CPU has no standard vector extension, so chips that have one are not covered yet.

Nothing else changed in the language, the standard library or the tools.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.12).
