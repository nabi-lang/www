# Nabi 0.1.12: 공식 패키지와 함께 시작하는 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12는 REPL과 Jupyter 커널을 툴체인에 든 모든 공식 패키지와 함께 시작하고, 세션을 <code>nabi run</code>으로 실행되는 스크립트로 저장합니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

`nabi repl`과 Jupyter 커널은 이제 공식 패키지를 갖춘 채로 시작합니다. `use json;`이 바로 되고, 셀에서 쓰기 전에는 아무것도 빌드하지 않습니다. 세션에 둘 패키지는 `--packages <names>`로 고릅니다(`none`이면 없음). `table`이나 `stats`처럼 의존성이 있는 패키지도 REPL에서 링크됩니다. `:deps`는 세션의 패키지를 보여 주고, `:remove`는 하나를 빼며, `:doc json`은 쓰기 전에 패키지 문서를 보여 줍니다.

셀에서는 예외를 던지는 호출에 `try`를 쓰지 않아도 되고, 오류가 나면 출력됩니다. `:save`가 `try`를 다시 넣어 주므로 저장한 스크립트는 `nabi run`으로 실행됩니다. 자동 완성은 세션의 패키지만, 종류와 함께 여러 열로 보여 줍니다.

`nabi jupyter install --packages <names>`는 커널의 패키지를 유지하고, `--name <id>`로 커널 여러 개를 나란히 설치할 수 있습니다. Windows에서는 PowerShell 7 안에서 띄운 Windows PowerShell에서도 `install.ps1`이 동작합니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)에 있습니다.
