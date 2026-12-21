# Nabi 0.2.7

<!-- date: 2026-12-21 -->

<div class="lead-sm">64비트 RISC-V, POWER, IBM Z Linux가 qemu로 검증한 지원 타깃이 되었습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

지원 타깃을 넓힌 0.2 시리즈의 패치 릴리스입니다. 기존 프로그램은 그대로 빌드됩니다.

- `riscv64gc-unknown-linux-gnu`, `powerpc64le-unknown-linux-gnu`, `s390x-unknown-linux-gnu`를 메인테이너 스위치 없이 `--target`으로 바로 쓸 수 있고, 모든 릴리스 아카이브에 이 타깃들의 런타임이 들어갑니다.
- 이 타깃들은 qemu에서 검증합니다. 전체 테스트 코퍼스를 매일 밤 `-O0`과 `-O2`로 돌립니다. 아직 실제 하드웨어에서는 돌려 보지 않아서, 이 타깃으로 빌드하면 그렇다는 안내가 한 줄 나옵니다. 실제 기기에서 돌려 본 결과를 알려 주시면 반영하겠습니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.7)에 있습니다.
