# Nabi 0.2.7

<!-- date: 2026-12-21 -->

<div class="lead-sm">64-bit RISC-V, POWER and IBM Z Linux become supported targets, tested under qemu. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `--target riscv64gc-unknown-linux-gnu`, `powerpc64le-unknown-linux-gnu` and `s390x-unknown-linux-gnu` work without the maintainer switch, and every archive ships their runtimes; they are tested under qemu only, and a build for one says so (#400)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.7).
