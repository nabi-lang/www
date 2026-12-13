# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">Groundwork for games: a frame-paced collector, C bindings for SDL3 and WebGPU headers with constants and enums, <code>thread::sleep_until</code>, and clearer type errors. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `bare::gc::Frame` runs minor collections at frame ends within a pause budget, and minor pauses no longer grow with old large objects (#338)
- `nabi bindgen` binds what SDL3 and webgpu.h need: `static const` values, `WGPU_*_INIT` initializers, filters by name or header, and shared modules (`--use`) (#337)
- `nabi bindgen` binds a named C enum as a Nabi enum; regenerated bindings that compared enum values to integers need small edits, or `--int-enum` (#343)
- `std::thread::sleep_until(deadline)` for fixed-rate loops (#342)

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2)에 있습니다.
