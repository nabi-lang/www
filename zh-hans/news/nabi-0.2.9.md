# Nabi 0.2.9

<!-- date: 2026-12-24 -->

<div class="lead-sm">An optional LLVM code generator, installed as a component and checked against the native one. 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabi component add codegen-llvm` installs an optional LLVM code generator, and `-C codegen-backend=llvm` (or `codegen_backend` in a `nabi.nabion` profile) builds with it; the native code generator stays the default (#410, #413, #414)
- `nabi test --cross-check=llvm` runs every test from both code generators and fails one whose output or exit differs (#416)

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.9)。
