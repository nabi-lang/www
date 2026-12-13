# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">Groundwork for games: a frame-paced collector, C bindings for SDL3 and WebGPU headers with constants and enums, <code>thread::sleep_until</code>, and clearer type errors. 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `bare::gc::Frame` runs minor collections at frame ends within a pause budget, and minor pauses no longer grow with old large objects (#338)
- `nabi bindgen` binds what SDL3 and webgpu.h need: `static const` values, `WGPU_*_INIT` initializers, filters by name or header, and shared modules (`--use`) (#337)
- `nabi bindgen` binds a named C enum as a Nabi enum; regenerated bindings that compared enum values to integers need small edits, or `--int-enum` (#343)
- `std::thread::sleep_until(deadline)` for fixed-rate loops (#342)

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2)。
