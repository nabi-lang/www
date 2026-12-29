# Nabi 0.2.17

<!-- date: 2026-12-29 -->

<div class="lead-sm">Garbage collection pauses on large heaps are several times shorter, a heap profiler shows what uses memory, tests can take generated inputs, and 128-bit integers are in. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- Garbage collection pauses are shorter on large heaps: with 1 GB live, the longest went from 79 to 12 ms on a machine with several cores (#460)
- `nabi run --heap-profile` records what uses the heap and what keeps it alive, and `nabi inspect` prints it (#459)
- A `#[test]` function may take parameters: `nabi test` runs it on generated inputs and shows the smallest that fails (#459)
- `i128` and `u128`, `**` on `int`, and calling a method that every term of a sum type has (#457)
- A program whose dependencies store values into `any`, such as `log` next to `http`, could fail to build depending on their order; it no longer does (#458)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.17).
