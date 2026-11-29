# Nabi 0.1.10: 재귀 타입 검사가 빨라짐

<!-- date: 2026-11-29 -->

<div class="lead-sm">Nabi 0.1.10은 재귀 타입을 쓰는 코드의 검사를 몇 배 빠르게 합니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

채널로 보낸 값을 그 뒤에 다시 쓰지 않는지 보는 검사가 트리나 인터프리터의 값·스코프 같은 재귀 타입에서 느려졌습니다. [interp 예제](https://github.com/nabi-lang/nabi/tree/main/examples/interp)는 이 검사에만 26초가 걸렸는데, 이제 0.7초입니다. 찾는 에러는 그대로입니다: 예제와 인덱스의 모든 패키지에서 결과가 바뀌지 않았습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.10)에 있습니다.
