# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">게임을 위한 기반: 프레임에 맞춰 도는 GC, 상수와 enum까지 바인딩하는 SDL3·WebGPU용 C 바인딩, <code>thread::sleep_until</code>, 더 알아보기 쉬운 타입 오류. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

게임을 위한 기반을 다지는 0.2 시리즈의 패치 릴리스입니다. 프로그램은 그대로 빌드됩니다. 이번 `nabi bindgen`으로 바인딩을 다시 생성하면 조금 고칠 곳이 생길 수 있습니다(아래 enum 항목).

- `bare::gc::Frame`은 수집기를 프레임 루프에 맞춥니다. 프레임마다 `begin`과 `end`를 부르면, minor 수집이 프레임 끝에서 정한 멈춤 예산 안에 돕니다. `counters`, `last_pauses`, `allocated`로 잠금 없이 동작을 볼 수 있습니다. 오래된 큰 객체가 쌓여도 minor 멈춤이 더 길어지지 않습니다.
- `nabi bindgen`이 SDL3, webgpu.h 같은 실제 C 헤더를 다룹니다. `static const` 값과 `WGPU_*_INIT` 초기화식을 `const`로 바인딩하고, `--allow`, `--block`과 헤더 단위 옵션으로 바인딩할 대상을 고르며, `--const-type`으로 매크로 상수의 타입을 정하고, `--use`로 다른 모듈의 선언을 재사용합니다.
- 이름 있는 C enum은 값마다 variant가 하나인 Nabi enum이 됩니다. 그 값을 정수와 비교하던 코드는 조금 고쳐야 합니다. 플래그 enum은 `--int-enum`으로 정수로 남길 수 있습니다.
- `std::thread::sleep_until(deadline)`은 `Instant`까지 잠듭니다. 일정한 주기로 도는 루프에 씁니다.
- 타입 불일치 오류가 합 타입을 별칭 이름으로 보여 주고, `pub use m::*`가 `extern` 함수도 다시 내보내며, `Dict` 자리의 `{}`에는 `Dict::new()`를 쓰라고 알려 줍니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2)에 있습니다.
