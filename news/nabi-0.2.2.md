# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">Groundwork for games: a frame-paced collector, C bindings for SDL3 and WebGPU headers with constants and enums, <code>thread::sleep_until</code>, and clearer type errors. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series, laying groundwork for games. Programs build as before; bindings regenerated with this `nabi bindgen` may need small edits (see the enums below).

- `bare::gc::Frame` paces the collector to a frame loop: call `begin` and `end` each frame, and minor collections run at frame ends within the pause budget you give. `counters`, `last_pauses` and `allocated` show what it does without taking a lock. Minor pauses also no longer grow as old large objects pile up.
- `nabi bindgen` handles real C headers such as SDL3 and webgpu.h. It binds `static const` values and `WGPU_*_INIT` initializers as `const`s, chooses what to bind with `--allow`, `--block` and the header forms, sets macro constant types with `--const-type`, and reuses another module's declarations with `--use`.
- A named C enum becomes a Nabi enum with one variant per value. Code that compared those values to integers needs a small change; `--int-enum` keeps flag enums as integers.
- `std::thread::sleep_until(deadline)` sleeps until an `Instant`, for loops that run at a fixed rate.
- A type mismatch names a sum by its alias, `pub use m::*` re-exports `extern` functions, and `{}` where a `Dict` is expected says to write `Dict::new()`.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2).
