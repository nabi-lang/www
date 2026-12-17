# Nabi 0.2.4

<!-- date: 2026-12-17 -->

<div class="lead-sm">Exact <code>gc::Frame</code> pause reports, <code>Frame::cancel</code>, no offered collections inside <code>no_collect</code> regions, and REPL interrupts that land at once. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series: fixes to the frame-paced collector and the REPL. Existing programs build as before.

- `gc::FrameGc::max_pause_ns` now counts every pause of the frame, however many there were, instead of only the last 64.
- `gc::Frame::cancel` closes an open frame without collecting. A thread that ends with a frame still open no longer holds collections back, and `Frame::new` only ever lowers the pause goal, so frames with different budgets keep the smallest.
- `gc::collect_young_within` and `gc::Frame::end` only offer a collection: while a `gc::no_collect` region is open on any thread, they no longer collect. An explicit `gc::collect` still does.
- Interrupting a REPL or Jupyter cell ends it at once, also while the cell is still being prepared, before its compile starts.
- `nabi fmt` keeps the indent of every `where` predicate, and a precision on a `?` hole applies to each number inside a collection.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.4).
