# Nabi 0.1.9: 예제, std 보강, 버그 수정

<!-- date: 2026-11-28 -->

<div class="lead-sm">Nabi 0.1.9는 저장소에 완성된 프로그램 열 개를 더하고, std의 빈 곳을 채우고, 그 프로그램을 쓰며 찾은 문제를 고칩니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

[예제](https://github.com/nabi-lang/nabi/tree/main/examples)는 내 컴퓨터에서 돌리는 프로그램입니다: 병렬 grep, JSON REST 서버, async 채팅 서버, CSV 보고서, 크래시에 안전한 키-값 저장소, 작은 인터프리터, 직접 만든 derive로 만드는 CLI 파서, 패스 트레이서, 케플러 법칙으로 검증하는 궤도 시뮬레이션, C 연동. CI가 Linux, macOS, Windows에서 하나하나 빌드하고 테스트합니다.

std에 `Iterator::filter_map`, 표준 스트림과 파일의 `is_terminal()`, 배열의 `join`, `fs::sync_dir`이 생기고 `IoError`가 prelude에 들어갑니다. Windows 콘솔에서 ANSI 색이 나옵니다. `@derive` 블록은 `@derive_attr(arg, short)`로 `#[arg(short = "v")]`의 값을 읽고, derive가 만든 코드의 에러는 그 `#[derive]`를 가리킵니다.

블록 arm 뒤의 arm에는 쉼표가 필요 없고, 큰 `match`의 디버그 빌드는 스택을 훨씬 적게 쓰며, 서버를 kill해도 버퍼에 있던 출력이 사라지지 않습니다. 코드를 고치라고 할 수 있는 변경이 두 가지 있습니다: `nabi fmt`가 `use a::{..}` 안의 이름을 정렬하고, 새 `unused_fields` lint가 읽지 않는 private 필드를 경고합니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.1.9)에 있습니다.
