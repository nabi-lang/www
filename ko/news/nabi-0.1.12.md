# Nabi 0.1.12: 패키지가 들어 있는 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12는 REPL과 Jupyter 커널을 공식 패키지 전부와 함께 시작하고, 세션에 있는 것만 자동 완성하며, <code>nabi run</code>으로 실행되는 스크립트로 저장합니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

이제 `nabi repl`에는 처음부터 `json`, `regex`, `units`, `table` 등 공식 패키지가 들어 있습니다. `use json;`을 쓰고 바로 쓰면 됩니다. 셀이 패키지를 쓰기 전에는 아무것도 빌드하지 않고, 매니페스트에도 쓰지 않습니다. `nabi repl --packages json,regex`는 그 패키지만, `--packages none`은 하나도 없이 시작하며, `nabi jupyter install --packages .. --name ..`으로 패키지 구성이 다른 커널을 설치할 수 있습니다.

`table`, `stats`처럼 의존성이 있는 패키지도 이제 세션에서 링크됩니다. `:deps`는 세션의 패키지를 보여 주고, `:remove`는 빼며, `:doc json`은 패키지의 문서와 항목을 보여 줍니다. `use units::` 뒤에서 탭을 누르면 패키지의 항목이 종류와 함께 칸을 맞춰 나옵니다. 세션에 있는 패키지만 나옵니다.

셀에서 에러를 던지는 호출에 더는 `try`가 필요 없습니다. `:save`가 `nabi run`에 필요한 곳에 `try`를 다시 넣어 주므로, 저장한 세션이 그대로 스크립트로 실행됩니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)에 있습니다.
