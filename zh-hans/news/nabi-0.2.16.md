# Nabi 0.2.16

<!-- date: 2026-12-27 -->

<div class="lead-sm">修复了优化构建中循环可能多执行一次的错误；排序、字典计数、文本操作和 <code>nabi check</code> 快了数倍。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

**请升级，并重新构建你的发布程序。** 这个版本修复了一个可能给出错误结果却不报错的问题，从 0.1.0 到 0.2.15 的所有版本都受影响。

受影响的是先把计数器加一、再用 `>=` 判断的 `loop` 或 `while true`，例如 `loop { i += 1; if i >= n { break; } }`。在 `-O1` 及以上（包括 `nabi build --release`），其中一部分循环会多执行一次。`for` 循环、`while i < n` 和 `-O0` 构建一直是正确的。源代码无需改动，用 0.2.16 重新构建即可。

其余的改动是性能，数据在 Apple 芯片的 Mac 上测得。整数列表的排序快了约六倍。遍历 `xs[i * n + j]` 的循环（例如矩阵乘法）最多快四倍。用 `d[word, default: 0] += 1` 计数时只查找一次键，用时不到原来的一半。`find`、`replace`、`join`、`trim`、hex 和 base64 也更快了。

等待工具的时间也更短。我们的 playground 会在编译时计算很大的表，它的第一次 `nabi check` 从 7.7 秒降到 0.7 秒。检查一个没有改动的大型包从 0.74 秒降到 0.06 秒；在大型包中，语言服务器检查一次编辑快了三到十倍。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.16)。
