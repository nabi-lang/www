# Nabi 0.2.7

<!-- date: 2026-12-21 -->

<div class="lead-sm">64 位 RISC-V、POWER 和 IBM Z Linux 成为受支持的目标，在 qemu 下测试。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本，扩大了受支持目标的范围。现有程序照常构建。

- `riscv64gc-unknown-linux-gnu`、`powerpc64le-unknown-linux-gnu` 和 `s390x-unknown-linux-gnu` 现在无需维护者开关即可直接用于 `--target`，每个发布归档都附带它们的运行时。
- 它们在 qemu 下测试：完整的测试语料每晚以 `-O0` 和 `-O2` 运行。它们尚未在真实硬件上运行过，因此为它们构建时会打印一行提示说明这一点。欢迎提供真实机器上的测试结果。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.7)。
