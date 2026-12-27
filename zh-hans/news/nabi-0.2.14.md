# Nabi 0.2.14

<!-- date: 2026-12-27 -->

<div class="lead-sm">Intel Mac 现在是受支持的构建目标，异步 WASI 程序在关闭套接字后不再挂起。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的一个小补丁版本：一个新目标和一处修复。

在 Apple 芯片的 Mac 上，`nabi build --target x86_64-apple-darwin` 为运行 macOS 10.12 及更高版本的 Intel Mac 构建程序。macOS 的发布压缩包都带有所需的运行时，无需另外安装。发布之前，完整的测试语料在一台运行 macOS 26 的 Intel Mac 上以 `-O0` 和 `-O2` 跑过，现在每晚都会运行。工具链本身仍需要 Apple 芯片的 Mac；没有面向 Intel Mac 的发布压缩包。

修复针对使用 WASI 的 WebAssembly 异步程序。程序关闭一个运行时仍在监视的套接字时，可能不再推进，并一直占满一个 CPU 核心。更早的版本也有这个错误，如果你在 WASI 下运行网络程序，请升级。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.14)。
