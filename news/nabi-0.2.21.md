# Nabi 0.2.21

<!-- date: 2027-01-02 -->

<div class="lead-sm">Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- A small emulator core, one large `match` in a loop, runs 2.5 to 2.8 times as fast as in 0.2.20 on an Apple M6 and a Ryzen 7 8845HS (#496)
- A loop's index and overflow checks are made once in front of it where its bounds allow. A check that fails still fails at the same turn, with the same message (#496)
- Lists of integers sort by their digits (#496)
- Compiling takes more CPU time: 7% at `-O2`, 14% at `-O3` (#496)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.21).
