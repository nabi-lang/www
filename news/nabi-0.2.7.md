# Nabi 0.2.7

<!-- date: 2026-12-21 -->

<div class="lead-sm">64-bit RISC-V, POWER and IBM Z Linux become supported targets, tested under qemu. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series that widens the list of supported targets. Existing programs build as before.

- `riscv64gc-unknown-linux-gnu`, `powerpc64le-unknown-linux-gnu` and `s390x-unknown-linux-gnu` now work with `--target` directly, without the maintainers' switch, and every release archive ships their runtimes.
- They are tested under qemu: the whole test corpus runs nightly at `-O0` and `-O2`. They have not run on real hardware yet, so a build for one of them prints a one-line note saying so. Reports from real machines are welcome.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.7).
