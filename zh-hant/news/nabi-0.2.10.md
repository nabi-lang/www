# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">Builds that mix the native and LLVM code generators in one program, to test that they work together. 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `-C codegen-backend-mix=llvm` compiles about half of a program's codegen units with LLVM and the rest natively, so calls, unwinding and garbage collection cross between the two; it is a testing aid, and `nabi test` takes it too (#420)

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10)。
