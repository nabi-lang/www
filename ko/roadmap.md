# 로드맵

<div class="lead-sm">만들고 있는 것을 나오는 순서대로 적었습니다. 버전은 할 일이 끝나면 나오며, 날짜는 정하지 않습니다. 항목마다 <a href="https://github.com/nabi-lang/nabi/milestones">GitHub 마일스톤</a>에서 추적합니다.</div>

<div class="rm-legend"><span class="rm-pill now">진행 중</span><span class="rm-pill next">다음</span><span class="rm-pill later">나중</span><span class="rm-pill done">출시됨</span></div>

## 다음

<div class="rm">
<section class="rm-card next">
<header><span class="rm-ver">0.2</span><span class="rm-pill next">다음</span></header>
<h3>대상 늘리기</h3>
<ul>
<li>임베디드 RISC-V(<code>riscv32imac-unknown-none-elf</code>)를 실제 하드웨어에서 돌려 본 뒤 지원</li>
<li>IBM Power, IBM Z Linux(<code>powerpc64le-unknown-linux-gnu</code>, <code>s390x-unknown-linux-gnu</code>)를 실제 하드웨어에서 검증. 0.2.7부터 qemu로 테스트한 지원 대상입니다</li>
</ul>
</section>
</div>

## 나중

<div class="rm">
<section class="rm-card later">
<header><span class="rm-pill later">나중</span></header>
<h3>MLIR 커널</h3>
<ul>
<li><code>codegen-llvm</code> 구성 요소를 통한 MLIR: 표시한 커널 함수는 오프로드용으로 컴파일하고, 나머지 프로그램은 Nabi 자체 코드 생성기를 그대로 씁니다</li>
</ul>
</section>
</div>

## 출시됨

<div class="rm-log">
<div class="rm-entry"><span class="rm-ver">0.2.21</span><time datetime="2027-01-02">2027-01-02</time><p>Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.21">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.20</span><time datetime="2027-01-01">2027-01-01</time><p>패턴과 구조체 필드에서 비트를 바로 다루고, <code>ref</code>로 넘긴 큰 값은 그 자리에서 바뀝니다. 튜플은 길이 제한 없이 다룰 수 있고, 연관 타입에 매개변수를 쓸 수 있으며, 범위가 빈틈없는 정수 <code>match</code>에는 <code>_</code>가 필요 없습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.20">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.19</span><time datetime="2026-12-31">2026-12-31</time><p>파일이나 소켓처럼 <code>drop</code>이 있는 값을 컨테이너에서 꺼내거나 태스크에 넘기거나 이름 없이 만들었을 때 새던 문제를 고쳤고, TLS로 PostgreSQL 17 이하에 연결할 수 있으며, 비동기 코드가 빨라졌고, <code>nabi compat</code>으로 패키지의 새 버전이 무엇을 깨뜨리는지 볼 수 있습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.19">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.18</span><time datetime="2026-12-30">2026-12-30</time><p>연결을 오래 유지하는 서버가 점점 느려지고 메모리를 채우던 문제와 Windows에서 비동기 소켓이 멈추던 문제를 고쳤고, <code>int</code>를 <code>match</code>, <code>for</code>, 상수에서 쓸 수 있습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.18">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.17</span><time datetime="2026-12-29">2026-12-29</time><p><code>nabi run --heap-profile</code>로 프로그램이 메모리를 어디에 쓰는지 볼 수 있고, 테스트가 매개변수를 받으며, 128비트 정수가 생겼고, 큰 힙에서 GC 멈춤이 훨씬 짧아졌습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.17">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.16</span><time datetime="2026-12-27">2026-12-27</time><p>최적화 빌드에서 반복문이 한 번 더 돌 수 있던 버그를 고쳤고, 정렬과 딕셔너리 집계, 문자열 처리, <code>nabi check</code>가 몇 배 빨라졌습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.16">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.15</span><time datetime="2026-12-27">2026-12-27</time><p>릴리스 빌드한 WebAssembly 모듈이 최대 18배 작아지고, 작은 프로그램의 컴파일 시간이 4분의 1 줄었습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.15">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.14</span><time datetime="2026-12-27">2026-12-27</time><p>Intel Mac을 이제 정식 빌드 대상으로 지원하고, 비동기 WASI 프로그램이 소켓을 닫은 뒤 멈추던 문제를 고쳤습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.14">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.13</span><time datetime="2026-12-26">2026-12-26</time><p>Android 휴대폰과 태블릿, iPhone과 iPad를 이제 정식 지원하며, 실제 기기에서 테스트했습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.13">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.12</span><time datetime="2026-12-25">2026-12-25</time><p>64비트 RISC-V Linux를 이제 qemu뿐 아니라 실제 하드웨어에서도 매일 밤 테스트합니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.12">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.11</span><time datetime="2026-12-25">2026-12-25</time><p>크거나 믿을 수 없는 NABION 데이터를 다루기 좋아졌습니다. 스트리밍과 비동기로 읽고 쓰고, 메모리를 훨씬 적게 쓰며, derive에서 필드 이름을 바꿀 수 있습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.11">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.10</span><time datetime="2026-12-24">2026-12-24</time><p>한 프로그램 안에서 자체 코드 생성기와 LLVM을 섞어 빌드해, 둘이 함께 잘 동작하는지 시험할 수 있습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.10">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.9</span><time datetime="2026-12-24">2026-12-24</time><p>선택해서 설치하는 LLVM 코드 생성기가 생기고, 자체 코드 생성기와 결과를 맞춰 볼 수 있게 되었습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.9">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.8</span><time datetime="2026-12-21">2026-12-21</time><p>x86_64에서 더 빨라진 벡터·스칼라 루프와 Windows에서 정확해진 비동기 타이머. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.8">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.7</span><time datetime="2026-12-21">2026-12-21</time><p>64비트 RISC-V, POWER, IBM Z Linux가 qemu로 검증한 지원 타깃이 되었습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.7">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.6</span><time datetime="2026-12-20">2026-12-20</time><p>panic 경로가 가운데 끼지 않는 핫 루프, wasm32에서 빌드되는 C 소스, autodiff와 함께 쓰는 단위 연산, cfg로 빠진 import의 더 분명한 오류. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.6">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.5</span><time datetime="2026-12-19">2026-12-19</time><p>다운로드 진행 표시줄, 더 빠른 SIMD 마스크 리덕션, unload 뒤에도 안전한 plugin, 다른 스레드의 파이프를 물려받지 않는 자식 프로세스, 새 예제 일곱 개. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.5">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.4</span><time datetime="2026-12-17">2026-12-17</time><p>정확한 <code>gc::Frame</code> 멈춤 보고, <code>Frame::cancel</code>, <code>no_collect</code> 구간 안에서는 하지 않는 제안 수집, 바로 멈추는 REPL 인터럽트. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.4">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.3</span><time datetime="2026-12-14">2026-12-14</time><p>여러 타깃을 위한 패키지: 타깃별 네이티브·C 항목, 여러 타깃을 <code>#[cfg]</code> 항목으로 합치는 bindgen, wasm 패키지의 JS 연결 모듈, 더 고른 프레임 단위 GC 멈춤. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.3">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.2</span><time datetime="2026-12-13">2026-12-13</time><p>게임을 위한 기반: 프레임에 맞춰 도는 GC, SDL3·WebGPU용 C 바인딩, <code>thread::sleep_until</code>, 더 알아보기 쉬운 타입 오류. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.2">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.1</span><time datetime="2026-12-12">2026-12-12</time><p>API 문서를 파일 하나로, 브라우저용 언어 서버, gVisor 아래 약 3배 빠른 컴파일, 이동 검사와 REPL 수정. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.1">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.0</span><time datetime="2026-12-10">2026-12-10</time><p>Unix 소켓이 <code>net::unix</code>로 옮겨 Windows에서도 동작, 프로세스 그룹은 모든 OS에서 <code>Command</code> 메서드 하나, Windows ARM64에 가변 인자 C 함수 정의와 C ABI 수정. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.0">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.15</span><time datetime="2026-12-09">2026-12-09</time><p>stats 패키지를 쓰는 release 빌드를 깨뜨리던 -O2 컴파일러 크래시, 함수 포인터를 통한 가변 인자 호출 수정. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.15">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.14</span><time datetime="2026-12-08">2026-12-08</time><p>디버거, 더 빠른 병렬 빌드, 프로그램 실행 중에 객체를 옮기는 컬렉터, TLS 1.2, JS 이벤트 루프 위의 브라우저 프로그램, 훨씬 풍부해진 언어 서버. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.14">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.13</span><time datetime="2026-12-04">2026-12-04</time><p>REPL이 값을 공개 타입으로 기억하고 셀이 죽은 이유를 알려 줌, 에러는 Nabi 자체 규칙만 말하고 다른 언어의 형태는 일반 에러. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.13">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.12</span><time datetime="2026-12-01">2026-12-01</time><p>REPL과 Jupyter 커널이 공식 패키지 전부와 함께 시작, 세션에 있는 패키지만 자동 완성, 의존성 있는 패키지 링크, <code>nabi run</code>으로 실행되는 스크립트 저장. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.12">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.11</span><time datetime="2026-11-30">2026-11-30</time><p>상태 출력이 로고의 분홍색으로, 설치 스크립트의 csh·tcsh 지원, 모든 다운로드에 HTTPS와 TLS 1.2, 패키지 인덱스 미러. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.11">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.10</span><time datetime="2026-11-29">2026-11-29</time><p>트리나 인터프리터처럼 재귀 타입을 쓰는 코드의 검사가 몇 배 빨라짐. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.10">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.9</span><time datetime="2026-11-28">2026-11-28</time><p><code>examples/</code>의 예제 프로그램 열 개, std의 <code>filter_map</code>과 <code>is_terminal</code>, derive 속성 값 읽기, 그리고 예제를 쓰며 찾은 문제의 수정. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.9">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.8</span><time datetime="2026-11-28">2026-11-28</time><p><code>-></code>로 변환하는 <code>units</code> 패키지 0.1.2를 함께 담습니다(<code>5km -> mi</code>). <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.8">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.7</span><time datetime="2026-11-28">2026-11-28</time><p>연산자로 <code>-></code>를 묶을 수 있어, 단위 변환을 유니코드 화살표 없이 <code>5km -> mi</code>로 씁니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.7">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.6</span><time datetime="2026-11-28">2026-11-28</time><p>const 매개변수만 다른 두 타입(단위 혼용 등)에 대한 오류가 더 분명해지고, <code>units</code> 패키지 0.1.1을 함께 담습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.6">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.5</span><time datetime="2026-11-24">2026-11-24</time><p>수정 릴리스입니다. 0.1.4의 회귀로 빌드되지 않던 <code>table</code> 패키지와 이에 의존하는 프로젝트가 다시 빌드됩니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.5">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.4</span><time datetime="2026-11-24">2026-11-24</time><p>패턴과 추론을 고치고, 다른 언어의 습관에서 나온 코드에 무엇을 대신 쓸지 알려 주는 오류를 냅니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.4">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.3</span><time datetime="2026-11-22">2026-11-22</time><p><code>nabi audit</code>가 <code>nabi.lock</code>에 고정된 패키지를 레지스트리의 보안 권고와 대조합니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.3">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.2</span><time datetime="2026-11-22">2026-11-22</time><p>수정 릴리스입니다. <code>spatial</code>과 <code>sparse</code>처럼 타입이 <code>any</code>를 거치는 패키지가 다시 의존성으로 빌드됩니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.2">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.1</span><time datetime="2026-11-22">2026-11-22</time><p>수정 릴리스입니다. 각 패키지는 자기 의존성만 보고, toolchain은 갱신된 공식 패키지를 담습니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.1">릴리스 노트</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.0</span><time datetime="2026-11-22">2026-11-22</time><p>Nabi의 첫 릴리스입니다. 컴파일러, <code>nabi</code> 패키지 도구, 언어 서버, 런타임, 표준 라이브러리와 공식 패키지 20개를 담았고, Nabi 자체 코드 생성기와 링커로 지원 타겟 17개를, 릴리스 아카이브로 호스트 8개를 지원합니다. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.0">릴리스 노트</a></p></div>
</div>

## 라이브러리

<div class="lead-sm">표준 라이브러리는 좁게 유지합니다. 언어 지원, 컬렉션, 텍스트, 수, 시간, 입출력, 네트워크, TLS까지입니다. 나머지는 버전을 따로 매기는 공식 패키지로, <a href="https://packages.nabi-lang.org">packages.nabi-lang.org</a>에 공개합니다. 공식 패키지는 toolchain과 함께 설치되므로, 코드에서 쓰기만 하면 첫 빌드 때 추가되고 <code>nabi add</code>는 필요 없습니다.</div>

<div class="rm">
<section class="rm-card done">
<header><span class="rm-ver">0.1</span><span class="rm-pill done">출시됨</span></header>
<h3>공식 패키지</h3>
<ul>
<li>core의 <code>Array</code> 위의 과학 계산: <code>linalg</code>, <code>sparse</code>, <code>autodiff</code>, <code>signal</code>, <code>table</code>(Arrow와 Parquet 포함), <code>stats</code>, <code>special</code>, <code>optimize</code>, <code>interpolate</code>, <code>spatial</code>, <code>ode</code>, <code>units</code>, <code>plot</code></li>
<li>형식과 웹: <code>json</code>, <code>toml</code>, <code>csv</code>, <code>http</code>, <code>markdown</code>, 그리고 강조 표시용 <code>nabi-syntax</code></li>
<li><code>regex</code>: 선형 시간 매칭(백트래킹 없음), 유니코드 클래스, 캡처, 반복과 치환</li>
</ul>
</section>
<section class="rm-card done">
<header><span class="rm-pill done">출시됨</span></header>
<h3>일상용 패키지</h3>
<ul>
<li><code>cli</code>: 도움말, 하위 명령, 셸 자동 완성을 만들어 주는 인자 파싱</li>
<li><code>log</code>: 수준별 구조화 로깅, 출력 대상은 교체 가능, 환경 변수 필터</li>
<li><code>compress</code>: deflate, zlib, gzip, 스트리밍, zstd 압축 해제; zstd 압축은 다음 차례</li>
<li><code>uuid</code>: 버전 4, 7, 5, 파싱과 서식</li>
<li><code>sqlite</code>: 라이브러리가 함께 빌드되는 SQLite 바인딩</li>
<li><code>yaml</code>: YAML 1.2 읽기와 쓰기, <code>#[derive(Yaml)]</code></li>
</ul>
</section>
</div>

압축 파일과 설치 스크립트: [내려받기](download.html).
