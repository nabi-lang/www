# Nabi 0.2.8

<!-- date: 2026-12-21 -->

<div class="lead-sm">Faster vector and scalar loops on x86_64, and precise async timers on Windows. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- x86_64 vectorizes checked 32-bit products and byte dot products (SSE2, SSE4.1 and AVX2), and optimized scalar loops keep more values in registers: a byte dot product runs about 9x faster at the SSE2 baseline (#406)
- `task::sleep` and other async timers on Windows wake as precisely as `thread::sleep` instead of up to a millisecond late (#405)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.8).
