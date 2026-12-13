# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API docs as one file for package sites, the language server for the browser, a compiler that runs about 3x faster under gVisor, and move-check and REPL fixes. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `nabi doc --format nabion|json` writes a package's API as one file, and `nabi doc --sandbox` documents unvetted packages offline with includes confined to the package (#324)
- Each release ships the language server built for the browser, `nabils-<version>-wasm32.tar.gz` (#325)
- Nabic reuses at most `NABI_JOBS` worker threads per process; a small compile under gVisor runs about 3x faster (#331)
- wasm32-wasip2 programs exit with their own exit code (#328)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1).
