# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">Packages for more than one target: per-target native and C entries, bindgen that merges targets into <code>#[cfg]</code> items, js glue for wasm packages, and steadier frame-paced GC pauses. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `target:` on `native` entries and lists of `c` blocks, so one manifest serves every target (#347)
- `nabi bindgen --target a,b,c` writes one bindings file for several targets, with what differs under `#[cfg(..)]` (#349)
- wasm32 packages can ship js glue modules that `nabi.mjs` loads with the program (#348)
- Frame-paced minor pauses are shorter and steadier: p99 under 1 ms in `pause/frame-goal` (#350)

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3)에 있습니다.
