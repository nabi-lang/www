# Nabi 0.2.4

<!-- date: 2026-12-17 -->

<div class="lead-sm">Exact <code>gc::Frame</code> pause reports, <code>Frame::cancel</code>, no offered collections inside <code>no_collect</code> regions, and REPL interrupts that land at once. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `gc::FrameGc::max_pause_ns` counts every pause of the frame, and `gc::Frame::cancel` closes a frame without collecting (#364)
- `gc::collect_young_within` and `gc::Frame::end` no longer collect while a `gc::no_collect` region is open (#366)
- Interrupting a REPL or Jupyter cell ends it at once, also before its compile starts (#365)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.4).
