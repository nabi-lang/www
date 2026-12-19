# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">다운로드 진행 표시줄, 더 빠른 SIMD 마스크 리덕션, unload 뒤에도 안전한 plugin, 다른 스레드의 파이프를 물려받지 않는 자식 프로세스, 새 예제 일곱 개. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스입니다. 예제를 더하고, SIMD를 빠르게 하고, 프로세스와 plugin을 고쳤습니다. 기존 프로그램은 그대로 빌드됩니다.

- `nabi toolchain update`, 패키지 내려받기, nabi.sh와 install.ps1 설치 스크립트가 터미널에서 진행 표시줄을 보여 줍니다.
- `Mask::any`, `all`, `count`가 벡터 리덕션 하나로 컴파일되어, 마스크로 빠져나가는 SIMD 루프가 스칼라 버전보다 빠릅니다.
- 다른 스레드가 같은 순간에 만드는 파이프나 소켓을 자식 프로세스가 더는 물려받지 않아, 자식이 끝나면 파이프가 제대로 끝에 닿습니다. `process::Child`를 스레드 클로저로 옮길 수 있습니다.
- unload한 plugin을 불러도 더는 죽지 않고, `PluginError`가 `Error`를 구현하며, hot reload가 바뀐 함수를 알려 줍니다.
- 새 예제 일곱 개: hot-reload, plugins, vault, task-runner, curve-fit, mandelbrot, wasm 컴포넌트.
- 라이브러리와 프로그램이 함께 있는 패키지에서 `nabi test`가 README 문서 테스트를 빌드하고, `match` 갈래 본문의 복합 대입이나 튜플 대입은 블록에 쓰라고 안내합니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5)에 있습니다.
