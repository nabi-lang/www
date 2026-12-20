# Nabi 0.2.6

<!-- date: 2026-12-20 -->

<div class="lead-sm">Hot loops laid out without panic paths in the middle, C sources that build for wasm32, quantity math that works alongside autodiff, and clearer errors for cfg-dropped imports. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- Optimized native code moves panic and slow paths out of hot loops, so loop speed no longer swings with code layout (#395)
- C sources and `nabi bindgen` work for wasm32-unknown-unknown, so packages like sqlite build for the browser (#393)
- `2.0 / 3.0km` works when another package also defines scalar-left operators, such as units with autodiff (#392)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.6).
