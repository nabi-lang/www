# Nabi 0.1.10: faster checks on recursive types

<!-- date: 2026-11-29 -->

<div class="lead-sm">Nabi 0.1.10 makes checking code with recursive types many times faster. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

The check that a value sent through a channel is not used afterwards got slow on recursive types: a tree, or an interpreter's values and scopes. Checking the [interp example](https://github.com/nabi-lang/nabi/tree/main/examples/interp) took 26 seconds in that check alone; it now takes 0.7. The check finds the same errors as before: across the examples and every package in the index, its results did not change.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.10).
