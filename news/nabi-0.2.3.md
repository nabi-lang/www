# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">Packages for more than one target: per-target native and C entries, bindgen that merges targets into <code>#[cfg]</code> items, js glue for wasm packages, and steadier frame-paced GC pauses. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- `target:` on `native` entries and lists of `c` blocks, so one manifest serves every target (#347)
- `nabi bindgen --target a,b,c` writes one bindings file for several targets, with what differs under `#[cfg(..)]` (#349)
- wasm32 packages can ship js glue modules that `nabi.mjs` loads with the program (#348)
- Frame-paced minor pauses are shorter and steadier: p99 under 1 ms in `pause/frame-goal` (#350)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3).
