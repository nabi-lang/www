# Nabi 0.2.14

<!-- date: 2026-12-27 -->

<div class="lead-sm">Intel Mac을 이제 정식 빌드 대상으로 지원하고, 비동기 WASI 프로그램이 소켓을 닫은 뒤 멈추던 문제를 고쳤습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 작은 패치 릴리스입니다. 새 빌드 대상 하나와 버그 수정 하나를 담았습니다.

Apple 실리콘 Mac에서 `nabi build --target x86_64-apple-darwin`을 실행하면 macOS 10.12 이상의 Intel Mac용 프로그램이 나옵니다. 필요한 런타임은 macOS용 압축 파일에 모두 들어 있어 따로 설치할 것이 없습니다. 릴리스 전에 macOS 26을 쓰는 Intel Mac에서 테스트 코퍼스 전체를 `-O0`과 `-O2`로 돌렸고, 이제 매일 밤 돌립니다. toolchain 자체는 여전히 Apple 실리콘 Mac이 필요하며, Intel Mac용 릴리스 압축 파일은 없습니다.

버그 수정은 WASI를 쓰는 WebAssembly 비동기 프로그램에 관한 것입니다. 런타임이 아직 지켜보고 있는 소켓을 프로그램이 닫으면, 더 진행하지 못한 채 CPU 코어 하나를 계속 쓸 수 있었습니다. 이전 릴리스에도 있는 버그이니, WASI에서 네트워크 프로그램을 돌린다면 업데이트하세요.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.14)에 있습니다.
