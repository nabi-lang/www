# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API docs as one file for package sites, the language server for the browser, a compiler that runs about 3x faster under gVisor, and move-check and REPL fixes. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabi doc --format nabion|json` writes a package's API as one file, and `nabi doc --sandbox` documents unvetted packages offline with includes confined to the package (#324)
- Each release ships the language server built for the browser, `nabils-<version>-wasm32.tar.gz` (#325)
- Nabic reuses at most `NABI_JOBS` worker threads per process; a small compile under gVisor runs about 3x faster (#331)
- wasm32-wasip2 programs exit with their own exit code (#328)

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1)에 있습니다.
