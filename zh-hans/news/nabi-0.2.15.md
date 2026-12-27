# Nabi 0.2.15

<!-- date: 2026-12-27 -->

<div class="lead-sm">发布构建的 WebAssembly 模块最多缩小到原来的十八分之一，小程序的编译时间减少四分之一。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的一个性能版本。程序无需改动。

用 `nabi build --release` 为浏览器构建的 hello 程序现在是 34 KB，之前是 607 KB。`wasm32-wasip2` 的从 913 KB 降到 57 KB。这些模块过去带有运行时和 C 库的调试信息，现在不再包含。函数名仍然保留；需要调试信息时加上 `-g`。减少的大小是固定的，所以程序越大，缩小的比例越小。

编译器的工作也变少了。在 Apple 芯片的 Mac 上，有缓存时以 `-O2` 编译 hello 从 68 ms 降到 51 ms。在浏览器中运行的语言服务器不再每次重新解析标准库，检查一次编辑从 184 ms 降到 39 ms。

运行时，分配内存和格式化整数所需的指令更少。一个分配密集的基准测试少用约 10% 的 CPU 周期；很少分配内存的程序不会有差别。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.15)。
