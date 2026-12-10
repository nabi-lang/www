# Nabi 0.2.0

<!-- date: 2026-12-10 -->

<div class="lead-sm">Unix 소켓이 <code>net::unix</code>로 옮겨 Windows에서도 동작하고, 프로세스 그룹은 모든 OS에서 <code>Command</code> 메서드 하나로 정하며, Windows ARM64는 가변 인자 C 함수 정의와 C ABI 수정을 받았습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 첫 릴리스입니다. 몇몇 import가 바뀌므로 0.1 프로젝트는 아래 마이그레이션의 작은 수정이 필요합니다.

- Unix 도메인 소켓은 `net::unix`에 있습니다. `UnixListener`와 `UnixStream`은 이제 Windows 10 1803 이후에서도 동작하고, `UnixDatagram`은 Unix 전용으로 남아 Windows에서는 `Unsupported`를 던집니다.
- `Command::process_group`이 모든 OS에서 동작합니다. Windows에서는 `process_group(0)`이 자식을 새 프로세스 그룹에서 시작합니다.
- nabicc가 aarch64-pc-windows-msvc용 가변 인자 C 함수 정의를 컴파일하고, 그곳의 가변 인자 호출과 16바이트 집합체가 이제 MSVC ABI를 따릅니다.
- 공식 패키지 26개가 모두 0.2 시리즈용으로 게시되어 툴체인에 함께 들어 있습니다. 0.1에 고정된 프로젝트는 계속 0.1 릴리스를 받습니다.

## 마이그레이션

- `use os::unix::net::{UnixListener, UnixStream, UnixDatagram}`는 `use net::unix::{...}`가 됩니다.
- `send_with_fd`와 `recv_with_fd`는 Unix에서 prelude가 가져오는 `UnixSocketExt`의 메서드입니다. 호출은 바뀌지 않습니다.
- `use os::unix::process::CommandExt`를 지우고 `cmd.process_group(pgid)`를 바로 호출하세요.
- Windows의 `new_process_group()`은 `process_group(0)`이 됩니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.0)에 있습니다.
