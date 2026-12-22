# Nabi 0.2.8

<!-- date: 2026-12-21 -->

<div class="lead-sm">Faster vector and scalar loops on x86_64, and precise async timers on Windows. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series that speeds up generated code on x86_64 and fixes timer precision on Windows. Existing programs build as before.

- On x86_64, loops over checked 32-bit products and byte dot products are now vectorized with SSE2, and with SSE4.1 or AVX2 when `-C target-cpu` allows. A checked product still panics on overflow exactly as before. Optimized scalar loops also keep more values in registers. A byte dot product runs about 9 times faster at the SSE2 baseline.
- On Windows, `task::sleep` and other async timers wake as precisely as `thread::sleep`, instead of up to a millisecond late.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.8).
