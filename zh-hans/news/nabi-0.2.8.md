# Nabi 0.2.8

<!-- date: 2026-12-21 -->

<div class="lead-sm">x86_64 上的向量与标量循环更快，Windows 上的异步计时器更准。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的补丁版本，加快 x86_64 上生成的代码，并修正 Windows 上的计时精度。现有程序照常构建。

- 在 x86_64 上，带溢出检查的 32 位乘法和字节点积循环现在用 SSE2 向量化，`-C target-cpu` 允许时使用 SSE4.1 或 AVX2。溢出时仍和以前一样 panic。优化后的标量循环也把更多值留在寄存器中。字节点积在 SSE2 基线上快了约 9 倍。
- 在 Windows 上，`task::sleep` 等异步计时器和 `thread::sleep` 一样准时唤醒，不再最多晚一毫秒。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.8)。
