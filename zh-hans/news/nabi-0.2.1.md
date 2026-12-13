# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API docs as one file for package sites, the language server for the browser, a compiler that runs about 3x faster under gVisor, and move-check and REPL fixes. 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabi doc --format nabion|json` writes a package's API as one file, and `nabi doc --sandbox` documents unvetted packages offline with includes confined to the package (#324)
- Each release ships the language server built for the browser, `nabils-<version>-wasm32.tar.gz` (#325)
- Nabic reuses at most `NABI_JOBS` worker threads per process; a small compile under gVisor runs about 3x faster (#331)
- wasm32-wasip2 programs exit with their own exit code (#328)

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1)。
