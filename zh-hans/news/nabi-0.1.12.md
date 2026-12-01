# Nabi 0.1.12：自带官方包的 REPL

<!-- date: 2026-12-01 -->

<div class="lead-sm">Nabi 0.1.12 让 REPL 和 Jupyter 内核一启动就带有工具链附带的所有官方包，并能把会话保存为可用 <code>nabi run</code> 运行的脚本。用 <code>nabi toolchain update</code> 更新，或从<a href="../download.html">下载页面</a>重新安装。</div>

`nabi repl` 和 Jupyter 内核现在启动时就带有官方包：`use json;` 立即可用，在单元格用到之前不会构建任何东西。用 `--packages <names>` 选择会话包含哪些包（`none` 表示不包含）。带有依赖的包（如 `table` 和 `stats`）也能在 REPL 中链接。`:deps` 列出会话的包，`:remove` 移除一个，`:doc json` 在使用前显示包的文档。

单元格中会抛出错误的调用无需 `try`：出错时会打印错误。`:save` 会把 `try` 加回去，因此保存的脚本可以用 `nabi run` 运行。补全只列出会话中的包，并按种类分列显示。

`nabi jupyter install --packages <names>` 会保留内核的包，`--name <id>` 可以并排安装多个内核。在 Windows 上，从 PowerShell 7 中启动的 Windows PowerShell 现在也能运行 `install.ps1`。

完整的变更列表见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.12)。
