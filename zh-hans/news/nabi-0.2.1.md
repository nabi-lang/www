# Nabi 0.2.1

<!-- date: 2026-12-12 -->

<div class="lead-sm">API 文档可写成供包站点使用的单个文件，语言服务器提供浏览器版本，编译器在 gVisor 下快约 3 倍，并修复了移动检查和 REPL。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本。没有破坏性变更：升级后重新构建即可。

- `nabi doc --format nabion` 或 `--format json` 把包的整个 API 写成一个文件，即包站点读取的格式。`nabi doc --sandbox` 为未经审查的包生成文档：离线运行，include 不能越出包目录。
- 每个版本都附带为浏览器构建的语言服务器 `nabils-<version>-wasm32.tar.gz`。
- 编译器每个进程最多保留 `NABI_JOBS` 个工作线程并重复使用。gVisor 下的小型编译快约 3 倍。
- wasm32-wasip2 程序以自身的退出码退出。
- 移动检查不再把在循环体或另一个 `if`、`match` 分支中新建的值误报为已发送（E0105）。
- 增量构建在修改后不再把函数错误地链接到另一个函数的闭包或 `async` 体。
- 失败的 REPL 单元不再丢失之前排队的阻塞任务，线程启动期间也不再使会话卡住或崩溃。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.1)。
