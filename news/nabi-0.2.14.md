# Nabi 0.2.14

<!-- date: 2026-12-27 -->

<div class="lead-sm">Intel Macs are a supported target, and async WASI programs no longer hang after a socket is closed. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `nabi build --target x86_64-apple-darwin` builds for Intel Macs with macOS 10.12 and later, from an Apple silicon Mac; the test corpus runs on an Intel Mac every night (#443)
- An async WASI program that closed a socket another task had waited for could hang at full CPU; it no longer does (#442)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.14).
