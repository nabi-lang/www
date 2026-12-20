# Nabi 0.2.6

<!-- date: 2026-12-20 -->

<div class="lead-sm">Hot loops laid out without panic paths in the middle, C sources that build for wasm32, quantity math that works alongside autodiff, and clearer errors for cfg-dropped imports. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series: faster and steadier optimized loops, C on wasm32, and fixes to quantity math and cfg errors. Existing programs build as before.

- Optimized native code moves panic checks and slow paths to the end of each function, so a hot loop runs straight through. Loop speed no longer swings when unrelated code above it changes, and allocation-heavy and match-heavy programs run faster.
- C sources, `nabi cc` and `nabi bindgen` work for wasm32-unknown-unknown, so packages with C code, such as sqlite, build for the browser.
- A number on the left of a quantity, like `2.0 / 3.0km`, works even when another package also defines scalar-left operators, as units does alongside autodiff.
- Using a name that a `#[cfg]`-dropped `use` would have imported now says which cfg it needs, as it already did for functions and types.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.6).
