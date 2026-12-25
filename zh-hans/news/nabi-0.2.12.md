# Nabi 0.2.12

<!-- date: 2026-12-25 -->

<div class="lead-sm">64 位 RISC-V Linux 现在每晚都在真实硬件上测试，而不再只在 qemu 下测试。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的一个小补丁版本，只涉及一个目标：`riscv64gc-unknown-linux-gnu`。

- 测试语料、C ABI 测试和插件测试现在每晚都在真实的 riscv64 机器上以 `-O0` 和 `-O2` 运行。此前它们只在 qemu 下运行。在硬件上的首次完整运行全部通过，编译器无需任何改动。
- 为 riscv64 构建时，不再提示只在 qemu 下测试过。ppc64le 和 s390x 在真实机器上运行之前，仍会显示该提示。

这些机器由 [RISE](https://riseproject.dev) 提供，它为开源项目免费提供 riscv64 运行器。其 CPU 没有标准向量扩展，因此尚未覆盖带有该扩展的芯片。

语言、标准库和工具没有其他变化。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.12)。
