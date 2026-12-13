# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API 문서를 패키지 사이트용 파일 하나로 쓰고, 언어 서버가 브라우저용으로 나오며, gVisor 아래 컴파일이 약 3배 빨라지고, 이동 검사와 REPL이 고쳐졌습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스입니다. 깨지는 변경은 없으니 올리고 다시 빌드하면 됩니다.

- `nabi doc --format nabion` 또는 `--format json`은 패키지의 API 전체를 파일 하나로 씁니다. 패키지 사이트가 읽는 형식입니다. `nabi doc --sandbox`는 검증하지 않은 패키지를 문서화합니다. 오프라인으로 돌고, include는 패키지 밖으로 나가지 못합니다.
- 릴리스마다 브라우저용으로 빌드한 언어 서버 `nabils-<version>-wasm32.tar.gz`가 함께 나옵니다.
- 컴파일러는 프로세스마다 작업 스레드를 `NABI_JOBS`개까지만 두고 다시 씁니다. gVisor 아래의 작은 컴파일이 약 3배 빨라집니다.
- wasm32-wasip2 프로그램이 자기 종료 코드로 끝납니다.
- 이동 검사가 루프 본문이나 다른 `if`, `match` 갈래에서 새로 만든 값을 보냈다고(E0105) 잘못 보고하지 않습니다.
- 증분 빌드가 수정 후 함수를 다른 함수의 클로저나 `async` 본문에 잘못 링크하지 않습니다.
- 실패한 REPL 셀이 직전에 대기열에 넣은 블로킹 작업을 잃지 않고, 스레드가 시작되는 중에도 세션을 멈추거나 죽이지 않습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1)에 있습니다.
