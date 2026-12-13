# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">Groundwork for games: a frame-paced collector, C bindings for SDL3 and WebGPU headers with constants and enums, <code>thread::sleep_until</code>, and clearer type errors. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `bare::gc::Frame` runs minor collections at frame ends within a pause budget, and minor pauses no longer grow with old large objects (#338)
- `nabi bindgen` binds what SDL3 and webgpu.h need: `static const` values, `WGPU_*_INIT` initializers, filters by name or header, and shared modules (`--use`) (#337)
- `nabi bindgen` binds a named C enum as a Nabi enum; regenerated bindings that compared enum values to integers need small edits, or `--int-enum` (#343)
- `std::thread::sleep_until(deadline)` for fixed-rate loops (#342)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2).
