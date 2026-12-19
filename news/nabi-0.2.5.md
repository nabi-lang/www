# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">Download progress bars, faster SIMD mask reductions, safe plugins after unload, child processes that never inherit other threads' pipes, and seven new examples. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series: new examples, a faster SIMD path, and fixes to processes and plugins. Existing programs build as before.

- `nabi toolchain update`, package downloads and the nabi.sh and install.ps1 installers show a progress bar on a terminal.
- `Mask::any`, `all` and `count` compile to a single vector reduction, so a SIMD loop that exits on a mask runs faster than its scalar form.
- A child process no longer inherits pipes or sockets another thread is creating at the same moment, so its pipes reach end of file when it exits. A `process::Child` can be moved into a thread closure.
- Calling a plugin after it is unloaded no longer crashes, `PluginError` implements `Error`, and hot reload names the functions it changed.
- Seven new examples: hot-reload, plugins, vault, task-runner, curve-fit, mandelbrot and a wasm component.
- `nabi test` builds README doc tests in a package with both a library and a program, and a compound or tuple assignment as a match arm body says to write it in a block.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5).
