# Nabi 0.2.16

<!-- date: 2026-12-27 -->

<div class="lead-sm">A loop that could run once too often in an optimized build is fixed, and sorting, dict counting, text operations and <code>nabi check</code> are several times faster. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

**Please update and rebuild your release programs.** This version fixes a bug that could give wrong results with no error. It is in every version from 0.1.0 to 0.2.15.

The bug concerns a `loop` or `while true` that adds one to its counter and then tests it with `>=`, such as `loop { i += 1; if i >= n { break; } }`. At `-O1` and above, which includes `nabi build --release`, some of these loops ran one round too many. `for` loops, `while i < n` and `-O0` builds were always right. Nothing in your source needs to change: building again with 0.2.16 is enough.

The rest of the release is speed, measured on an Apple silicon Mac. Sorting a list of integers is about six times faster. Loops over `xs[i * n + j]`, such as a matrix product, run up to four times faster. Counting with `d[word, default: 0] += 1` looks the key up once and takes less than half the time. `find`, `replace`, `join`, `trim`, hex and base64 are faster too.

The tools wait less. The first `nabi check` of our playground, which computes large tables at compile time, takes 0.7 s instead of 7.7. Checking a large package in which nothing changed takes 0.06 s instead of 0.74, and the language server checks an edit three to ten times faster in a large package.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.16).
