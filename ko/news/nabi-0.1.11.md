# Nabi 0.1.11: 분홍색 출력, csh, HTTPS 전용

<!-- date: 2026-11-30 -->

<div class="lead-sm">Nabi 0.1.11은 상태를 로고의 분홍색으로 보여 주고, csh와 tcsh에도 설치되며, HTTPS와 TLS 1.2로만 내려받습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

`Compiling`, `Finished`와 설치 스크립트의 상태 단어가 하늘색에서 분홍색으로 바뀌었습니다. 설치 스크립트는 `~/.nabi/env.csh`를 만들고 `~/.tcshrc`나 `~/.cshrc`에 등록합니다. 설치 스크립트와 `nabi toolchain`의 모든 다운로드가 HTTPS와 TLS 1.2 이상으로만 이루어지고, 설치 명령도 그렇게 씁니다: `curl --proto '=https' --tlsv1.2 -sSf https://nabi.sh | sh`.

GitHub이 느리거나 막힌 곳에서는 `NABI_DIST=https://dist.nabi-lang.org`로 미러에서 설치하세요. 이제 툴체인이 이후 업데이트에도 그 미러를 기억하고, 패키지 인덱스도 미러에서 읽습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.11)에 있습니다.
