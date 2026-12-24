# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">한 프로그램 안에서 자체 코드 생성기와 LLVM을 섞어 빌드해, 둘이 함께 잘 동작하는지 시험할 수 있습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 작은 패치 릴리스로, 선택 설치하는 LLVM 코드 생성기를 시험하는 옵션 하나가 추가되었습니다. 기존 프로그램은 전과 똑같이 빌드됩니다.

- `-C codegen-backend-mix=llvm`은 프로그램의 코드 생성 단위 가운데 절반쯤을 LLVM으로, 나머지를 Nabi 자체 코드 생성기로 컴파일해 한 프로그램으로 링크합니다. 그러면 함수 호출, 스택 되감기, 가비지 컬렉션이 두 코드 생성기의 코드를 넘나들게 되는데, 이는 `nabi test --cross-check=llvm`만으로는 시험되지 않는 부분입니다. `nabi test`에도 쓸 수 있고, `-vv`를 주면 LLVM이 컴파일한 단위가 표시됩니다. 먼저 `nabi component add codegen-llvm`으로 구성 요소를 설치해야 합니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10)에 있습니다.
