# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">Download progress bars, faster SIMD mask reductions, safe plugins after unload, child processes that never inherit other threads' pipes, and seven new examples. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `nabi toolchain update`, package downloads and the installers show a download progress bar (#378)
- `Mask::any`, `all` and `count` compile to a single vector reduction (#383)
- A child process no longer inherits pipes another thread is creating, and a `process::Child` can be moved into a thread (#381)
- Plugins are safe to call after unload, and hot reload names the changed functions (#382)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5).
