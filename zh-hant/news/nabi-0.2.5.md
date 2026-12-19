# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">Download progress bars, faster SIMD mask reductions, safe plugins after unload, child processes that never inherit other threads' pipes, and seven new examples. 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabi toolchain update`, package downloads and the installers show a download progress bar (#378)
- `Mask::any`, `all` and `count` compile to a single vector reduction (#383)
- A child process no longer inherits pipes another thread is creating, and a `process::Child` can be moved into a thread (#381)
- Plugins are safe to call after unload, and hot reload names the changed functions (#382)

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5)。
