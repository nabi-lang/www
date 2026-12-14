# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">Packages for more than one target: per-target native and C entries, bindgen that merges targets into <code>#[cfg]</code> items, js glue for wasm packages, and steadier frame-paced GC pauses. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series: one package can now serve every target. Existing programs and manifests build as before.

- `native` entries (`Dep::native`, `Dep::system`, `Dep::framework`) take a `target:`, and `c` may be a list of blocks, each with its own `target:`. A build takes only what its target matches; the lock file keeps them all.
- `nabi bindgen --target a,b,c` binds a header for several targets at once and writes one file, with what differs under `#[cfg(..)]`. `--merge` joins files written one target at a time.
- A package built for `wasm32-unknown-unknown` can ship JavaScript glue modules (`js: { modules: [..] }` in `nabi.nabion`), and `nabi.mjs` loads them with the program.
- Frame-paced minor collections are shorter and steadier: `gc::Frame` sizes the young generation from measured costs, and minor collections find dirty large objects without scanning them all. In the `pause/frame-goal` benchmark, p99 stays under 1 ms.
- A dependency's `#[export_name]` function no longer fails the program's link with a duplicate symbol.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3).
