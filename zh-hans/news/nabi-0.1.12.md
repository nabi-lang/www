# Nabi 0.1.12：自带包的 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 让 REPL 和 Jupyter 内核启动时就带有全部官方包，只补全会话中已有的内容，并把会话保存为 <code>nabi run</code> 能运行的脚本。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

现在 `nabi repl` 一开始就有 `json`、`regex`、`units`、`table` 等官方包：写下 `use json;` 即可使用。在单元格用到某个包之前不会构建任何东西，也不会写入清单。`nabi repl --packages json,regex` 只带这些包启动，`--packages none` 不带任何包，`nabi jupyter install --packages .. --name ..` 可以安装各自带有不同包的内核。

`table`、`stats` 等有依赖的包现在也能在会话中链接。`:deps` 列出会话的包，`:remove` 移除一个包，`:doc json` 显示包的文档和条目。在 `use units::` 后按 Tab，会按列列出包的条目及其种类。只提供会话中的包。

单元格中会抛出错误的调用不再需要 `try`。`:save` 会在 `nabi run` 需要的地方补回 `try`，因此保存的会话可以直接作为脚本运行。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)。
