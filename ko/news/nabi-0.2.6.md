# Nabi 0.2.6

<!-- date: 2026-12-20 -->

<div class="lead-sm">panic 경로가 가운데 끼지 않는 핫 루프, wasm32에서 빌드되는 C 소스, autodiff와 함께 쓰는 단위 연산, cfg로 빠진 import의 더 분명한 오류. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스입니다. 최적화된 루프가 더 빠르고 고르게 돌고, wasm32에서 C를 쓸 수 있으며, 단위 연산과 cfg 오류를 고쳤습니다. 기존 프로그램은 그대로 빌드됩니다.

- 최적화된 네이티브 코드가 panic 검사와 느린 경로를 함수 끝으로 옮겨, 핫 루프가 끊김 없이 돕니다. 위쪽의 상관없는 코드가 바뀌어도 루프 속도가 더는 흔들리지 않고, 할당과 `match`가 많은 프로그램이 빨라졌습니다.
- C 소스와 `nabi cc`, `nabi bindgen`이 wasm32-unknown-unknown에서 동작해, sqlite처럼 C 코드가 있는 패키지도 브라우저용으로 빌드됩니다.
- units와 autodiff처럼 다른 패키지도 숫자가 왼쪽에 오는 연산자를 정의할 때, `2.0 / 3.0km` 같은 식이 제대로 동작합니다.
- `#[cfg]`로 빠진 `use`가 가져왔을 이름을 쓰면, 함수나 타입처럼 어떤 cfg가 필요한지 알려 줍니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.6)에 있습니다.
