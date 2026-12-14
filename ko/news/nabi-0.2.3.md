# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">여러 타깃을 위한 패키지: 타깃별 네이티브·C 항목, 여러 타깃을 <code>#[cfg]</code> 항목으로 합치는 bindgen, wasm 패키지의 JS 연결 모듈, 더 고른 프레임 단위 GC 멈춤. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스입니다. 이제 패키지 하나로 모든 타깃을 지원할 수 있습니다. 기존 프로그램과 매니페스트는 그대로 빌드됩니다.

- `native` 항목(`Dep::native`, `Dep::system`, `Dep::framework`)에 `target:`을 쓸 수 있고, `c`는 블록마다 `target:`을 가진 목록이 될 수 있습니다. 빌드는 자기 타깃에 맞는 것만 쓰고, lock 파일에는 모두 남습니다.
- `nabi bindgen --target a,b,c`는 헤더를 여러 타깃으로 한 번에 바인딩해 파일 하나로 쓰고, 타깃마다 다른 부분은 `#[cfg(..)]` 아래에 둡니다. `--merge`는 타깃별로 따로 만든 파일을 합칩니다.
- `wasm32-unknown-unknown`용 패키지가 JavaScript 연결 모듈을 함께 낼 수 있고(`nabi.nabion`의 `js: { modules: [..] }`), `nabi.mjs`가 프로그램과 함께 불러옵니다.
- 프레임 단위 minor 수집이 더 짧고 고르게 끝납니다. `gc::Frame`이 측정한 비용으로 young 영역 크기를 정하고, minor 수집이 큰 객체를 모두 훑지 않고 바뀐 것만 찾습니다. `pause/frame-goal` 벤치마크에서 p99가 1ms 아래로 유지됩니다.
- 의존성의 `#[export_name]` 함수 때문에 프로그램 링크가 중복 심볼로 실패하던 문제를 고쳤습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3)에 있습니다.
