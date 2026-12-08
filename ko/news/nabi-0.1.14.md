# Nabi 0.1.14: 디버거, 병렬 빌드, 객체를 옮기는 컬렉터

<!-- date: 2026-12-08 -->

<div class="lead-sm">Nabi 0.1.14는 디버거를 더하고, 병렬로 빌드하며, 프로그램 실행 중에 객체를 옮기고, TLS 1.2를 지원하고, 브라우저 프로그램을 JS 이벤트 루프 위에서 돌리며, 언어 서버가 할 수 있는 일을 크게 늘렸습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

`nabi debug`는 Debug Adapter Protocol 서버입니다. lldb-dap이나 gdb를 구동하고, 실행 전에 프로그램을 빌드하며, 패닉이 나면 멈춥니다. 이제 패닉은 모든 최적화 수준에서 각 프레임의 `at path:line`이 담긴 백트레이스를 출력합니다.

핫 리로드는 `nabi run`의 옵션이 되었습니다. `nabi run --hot`은 실행 중인 프로그램에 코드를 바꿔 넣고, `nabi run --release --hot`은 최적화 빌드로 같은 일을 하며, `nabi run --watch`는 저장할 때마다 다시 빌드하고 재시작합니다. `nabi dev` 명령은 없어졌습니다.

컴파일러는 제네릭 본문 검사와 MIR 최적화를 `NABI_JOBS`개의 스레드에서 하며, 스레드 수와 관계없이 결과가 같습니다. 편집 뒤에는 그 편집이 건드린 제네릭 본문만 다시 검사합니다. 최적화기에는 전역 값 번호 매기기, 힙에서 스택으로의 승격, 새 레지스터 할당기가 생겼고, `-C float-reassoc`에서는 실수 합을 벡터로 계산합니다.

컬렉터는 작업 스레드에서 표시하고 정확한 스택 맵을 유지하므로 루트가 레지스터에 남을 수 있습니다. `-C gc-load-barrier`를 켜면 프로그램이 실행되는 동안 조각난 블록에서 객체를 옮기기도 합니다.

`std::net::tls`는 1.3과 함께 TLS 1.2를 지원하고, SNI로 인증서를 고르며, 어떤 스트림 위에서도 동작하고, AES와 SHA-256은 하드웨어 명령으로 처리합니다. 브라우저 프로그램은 `app.run()`으로 JS 이벤트 루프 위에서 실행되고, `std::js::call`과 `std::js::fetch`로 JavaScript를 호출합니다.

언어 서버는 패키지 전체에 걸쳐 참조를 찾고 이름을 바꾸며, 인레이 힌트, 시맨틱 토큰, 코드 액션, 호출 계층, 풀 진단을 더했습니다. 표준 라이브러리에는 `fs::Watcher`, 임시 파일과 디렉터리, `std::terminal`, `Command::pty`, 태스크 그룹, 세마포어, `OnceCell`과 `Lazy`, BLAKE3, Argon2id, base32와 퍼센트 인코딩이 추가되었습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.14)에 있습니다.
