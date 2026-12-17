# Nabi 0.2.4

<!-- date: 2026-12-17 -->

<div class="lead-sm">정확한 <code>gc::Frame</code> 멈춤 보고, <code>Frame::cancel</code>, <code>no_collect</code> 구간 안에서는 하지 않는 제안 수집, 바로 멈추는 REPL 인터럽트. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

0.2 시리즈의 패치 릴리스입니다. 프레임 단위 수집기와 REPL을 고쳤습니다. 기존 프로그램은 그대로 빌드됩니다.

- `gc::FrameGc::max_pause_ns`가 마지막 64개만이 아니라 프레임 안의 모든 멈춤을 셉니다.
- `gc::Frame::cancel`은 열린 프레임을 수집 없이 닫습니다. 프레임을 연 채로 끝난 스레드가 더는 수집을 붙잡지 않고, `Frame::new`는 멈춤 목표를 낮추기만 해서 예산이 다른 프레임들은 가장 작은 예산을 따릅니다.
- `gc::collect_young_within`과 `gc::Frame::end`는 수집을 제안만 합니다. 어느 스레드에서든 `gc::no_collect` 구간이 열려 있으면 수집하지 않습니다. 명시적인 `gc::collect`는 그대로 수집합니다.
- REPL이나 Jupyter 셀을 인터럽트하면 컴파일이 시작되기 전 셀을 준비하는 중에도 바로 멈춥니다.
- `nabi fmt`가 `where` 조건마다 들여쓰기를 지키고, `?` 자리의 정밀도가 컬렉션 안의 숫자 하나하나에 적용됩니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.4)에 있습니다.
