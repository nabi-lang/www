# Nabi 0.1.10：递归类型的检查更快

<!-- date: 2026-11-29 -->

<div class="lead-sm">Nabi 0.1.10 让使用递归类型的代码检查快了好几倍。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

检查通过通道发送的值之后不再被使用的那一步，在递归类型上变得很慢：树，或解释器的值与作用域。检查 [interp 示例](https://github.com/nabi-lang/nabi/tree/main/examples/interp) 时这一步就要 26 秒，现在只要 0.7 秒。它找出的错误与以前相同：在示例和索引中的所有包上，结果都没有变化。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.10)。
