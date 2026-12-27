# Nabi 0.2.14

<!-- date: 2026-12-27 -->

<div class="lead-sm">Intel Macs are a supported target, and async WASI programs no longer hang after a socket is closed. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A small patch release of the 0.2 series: one new target and one fix.

`nabi build --target x86_64-apple-darwin` on an Apple silicon Mac builds a program for Intel Macs with macOS 10.12 or later. Every archive for macOS carries the runtime for it, so there is nothing more to install. The whole test corpus ran on an Intel Mac with macOS 26 at `-O0` and `-O2` before this release, and it now does every night. The toolchain itself still needs an Apple silicon Mac; there is no release archive for Intel ones.

The fix is for async programs on WebAssembly with WASI. A program that closed a socket while the runtime still watched it could stop making progress and keep a CPU core busy. Earlier releases have the bug, so update if you run network programs under WASI.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.14).
