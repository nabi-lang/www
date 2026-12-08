# Nabi 0.1.14：调试器、并行构建、移动对象的回收器

<!-- date: 2026-12-08 -->

<div class="lead-sm">Nabi 0.1.14 新增调试器，并行构建，在程序运行时移动对象，支持 TLS 1.2，让浏览器程序运行在 JS 事件循环上，并大幅扩展了语言服务器的功能。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

`nabi debug` 是一个 Debug Adapter Protocol 服务器。它驱动 lldb-dap 或 gdb，在启动前构建程序，并在 panic 时停下。现在 panic 在所有优化级别下都会打印回溯，每一帧带有 `at path:line`。

热重载成为 `nabi run` 的选项：`nabi run --hot` 把代码换入正在运行的程序，`nabi run --release --hot` 用优化构建做同样的事，`nabi run --watch` 在每次保存时重新构建并重启。`nabi dev` 命令已移除。

编译器在 `NABI_JOBS` 个线程上检查泛型函数体并优化 MIR，无论线程数多少，输出都相同。编辑之后只重新检查编辑涉及的泛型函数体。优化器新增全局值编号、堆到栈提升和新的寄存器分配器，并在 `-C float-reassoc` 下以向量方式求浮点和。

回收器在工作线程上标记，并维护精确的栈映射，因此根可以留在寄存器中。开启 `-C gc-load-barrier` 后，它还会在程序运行时把对象移出碎片化的块。

`std::net::tls` 在 1.3 之外支持 TLS 1.2，按 SNI 选择证书，可运行在任何流之上，AES 与 SHA-256 使用硬件指令。浏览器程序通过 `app.run()` 运行在 JS 事件循环上，并用 `std::js::call` 和 `std::js::fetch` 调用 JavaScript。

语言服务器可在整个包中查找引用和重命名，并新增内嵌提示、语义标记、代码操作、调用层次和拉取式诊断。标准库新增 `fs::Watcher`、临时文件与目录、`std::terminal`、`Command::pty`、任务组、信号量、`OnceCell` 与 `Lazy`、BLAKE3、Argon2id，以及 base32 与百分号编码。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.14)。
