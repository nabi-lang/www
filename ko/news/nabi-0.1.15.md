# Nabi 0.1.15

<!-- date: 2026-12-09 -->

<div class="lead-sm">stats 패키지를 쓰는 release 빌드를 깨뜨리던 -O2 컴파일러 크래시와, 함수 포인터를 통한 가변 인자 호출을 고쳤습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.1.14의 버그 수정 릴리스입니다.

- `stats` 패키지를 쓰는 프로그램의 `nabi build --release`가 더 이상 내부 컴파일러 에러로 멈추지 않습니다. -O2의 값 번호 매기기가 두 배열을 합치면서, 버린 쪽을 가리키는 원소 읽기를 남겼습니다.
- nabicc로 컴파일한 C 코드가 Apple arm64와 wasm32에서 가변 인자 함수 포인터를 통해서도 직접 호출과 똑같이 가변 인자를 넘깁니다.
- 툴체인 타입을 `any`에 담는 라이브러리에 의존하는 패키지가 더 이상 비공개 std 경로에서 E0034로 실패하지 않습니다.
- `tests/`와 `benches/`에서 `gen.nabi`처럼 키워드 이름을 가진 파일도 빌드됩니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.15)에 있습니다.
