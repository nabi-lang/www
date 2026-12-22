# Nabi 0.2.8

<!-- date: 2026-12-21 -->

<div class="lead-sm">x86_64에서 벡터·스칼라 루프가 빨라지고, Windows의 비동기 타이머가 정확해졌습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

x86_64에서 생성 코드를 빠르게 하고 Windows의 타이머 정확도를 고친 0.2 시리즈의 패치 릴리스입니다. 기존 프로그램은 그대로 빌드됩니다.

- x86_64에서 오버플로를 검사하는 32비트 곱셈과 바이트 내적 루프를 SSE2로 벡터화하고, `-C target-cpu`가 허용하면 SSE4.1이나 AVX2를 씁니다. 오버플로가 나면 이전과 똑같이 panic합니다. 최적화된 스칼라 루프도 값을 레지스터에 더 많이 둡니다. 바이트 내적은 SSE2 기준으로 약 9배 빨라졌습니다.
- Windows에서 `task::sleep` 같은 비동기 타이머가 최대 1밀리초 늦게 깨던 것이 `thread::sleep`만큼 정확하게 깹니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.8)에 있습니다.
