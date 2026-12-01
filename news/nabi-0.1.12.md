# Nabi 0.1.12: a REPL with the official packages

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 starts the REPL and the Jupyter kernel with every official package the toolchain carries, and saves sessions as scripts that <code>nabi run</code> runs. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

`nabi repl` and the Jupyter kernel now start with the official packages: `use json;` works at once, and nothing is built until a cell uses it. `--packages <names>` picks which ones a session has (`none` for none). Packages with dependencies, such as `table` and `stats`, link in the REPL too. `:deps` lists the session's packages, `:remove` drops one, and `:doc json` shows a package's docs before you use it.

A cell's throwing call needs no `try`: an error is printed instead. `:save` adds the `try` back, so the saved script runs with `nabi run`. Completion lists only the session's packages, in columns with their kinds.

`nabi jupyter install --packages <names>` keeps a kernel's packages, and `--name <id>` installs several kernels side by side. On Windows, `install.ps1` now works from Windows PowerShell started inside PowerShell 7.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12).
