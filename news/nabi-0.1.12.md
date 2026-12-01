# Nabi 0.1.12: a REPL with the packages in it

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 starts the REPL and the Jupyter kernel with every official package, completes only what the session has, and saves scripts that <code>nabi run</code> runs. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

`nabi repl` now has `json`, `regex`, `units`, `table` and the other official packages from the start: write `use json;` and use it. Nothing is built until a cell uses a package, and nothing is written to a manifest. `nabi repl --packages json,regex` starts with only those, `--packages none` with none, and `nabi jupyter install --packages .. --name ..` installs kernels with their own set.

Packages with dependencies, such as `table` and `stats`, now link in a session. `:deps` lists the session's packages, `:remove` takes one out, and `:doc json` shows a package's documentation and items. Tab after `use units::` lists the package's items in columns with their kinds. Only packages in the session are offered.

A cell's throwing call no longer needs `try`. `:save` adds it back where `nabi run` needs it, so a saved session runs as a script.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12).
