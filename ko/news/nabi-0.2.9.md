# Nabi 0.2.9

<!-- date: 2026-12-24 -->

<div class="lead-sm">선택해서 설치하는 LLVM 코드 생성기가 생기고, 자체 코드 생성기와 결과를 맞춰 볼 수 있게 되었습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스로, 선택해서 설치하는 LLVM 코드 생성기가 추가되었습니다. 기본값은 계속 Nabi 자체 코드 생성기이고, 기존 프로그램은 전과 똑같이 빌드됩니다.

- `nabi component add codegen-llvm`으로 LLVM 코드 생성기를 설치합니다. 서명된 별도 릴리스 파일로 배포됩니다. `-C codegen-backend=llvm`을 주거나 `nabi.nabion` 프로필에 `codegen_backend: "llvm"`을 적으면 이 코드 생성기로 빌드합니다. `nabi component list`, `update`, `remove`로 관리합니다.
- `nabi test --cross-check=llvm`은 모든 테스트를 두 코드 생성기로 각각 빌드해 실행하고, 두 실행의 종료 상태나 출력이 다르면 그 테스트를 실패로 처리합니다. Nabi 자체 테스트도 변경마다 이렇게 돌아갑니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.9)에 있습니다.
