# Nabi 0.2.12

<!-- date: 2026-12-25 -->

<div class="lead-sm">64비트 RISC-V Linux를 이제 qemu뿐 아니라 실제 하드웨어에서도 매일 밤 테스트합니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 작은 패치 릴리스로, 타깃 `riscv64gc-unknown-linux-gnu` 하나를 다룹니다.

- 테스트 코퍼스, C ABI 테스트, 플러그인 테스트를 매일 밤 실제 riscv64 기기에서 `-O0`과 `-O2`로 돌립니다. 지금까지는 qemu에서만 돌렸습니다. 하드웨어에서 처음 전체를 돌렸을 때 컴파일러를 고치지 않고 모두 통과했습니다.
- riscv64로 빌드할 때 qemu에서만 테스트했다는 안내가 더는 나오지 않습니다. ppc64le와 s390x는 실제 기기에서 돌려 볼 때까지 안내가 그대로 나옵니다.

기기는 오픈 소스 프로젝트에 riscv64 러너를 무료로 제공하는 [RISE](https://riseproject.dev)가 빌려줍니다. 이 기기의 CPU에는 표준 벡터 확장이 없어서, 벡터 확장이 있는 칩에서는 아직 확인하지 못했습니다.

언어, 표준 라이브러리, 도구에서 그 밖에 바뀐 것은 없습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.12)에 있습니다.
