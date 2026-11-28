# Nabi 0.1.9：示例、std 补充与修复

<!-- date: 2026-11-28 -->

<div class="lead-sm">Nabi 0.1.9 在仓库中加入十个完整程序，补上 std 的空缺，并修复编写这些程序时发现的问题。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

[示例](https://github.com/nabi-lang/nabi/tree/main/examples)是在本机运行的程序：并行 grep、JSON REST 服务器、async 聊天服务器、CSV 报表、崩溃安全的键值存储、小型解释器、用自定义 derive 生成的命令行解析器、路径追踪器、以开普勒定律验证的轨道模拟，以及 C 互操作。CI 在 Linux、macOS 和 Windows 上逐一构建并测试。

std 新增 `Iterator::filter_map`、标准流与文件的 `is_terminal()`、数组的 `join`、`fs::sync_dir`，`IoError` 进入 prelude；Windows 控制台可显示 ANSI 颜色。`@derive` 块可用 `@derive_attr(arg, short)` 读取 `#[arg(short = "v")]` 的值，derive 生成代码中的错误会指向生成它的 `#[derive]`。

块分支之后的分支不再需要逗号，大型 `match` 的调试构建占用的栈大幅减少，服务器被终止时缓冲中的输出也不再丢失。有两处变化可能要求修改代码：`nabi fmt` 现在会排序 `use a::{..}` 中的名称，新的 `unused_fields` lint 会警告从未读取的私有字段。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.9)。
