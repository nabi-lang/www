# Nabi 0.2.5

<!-- date: 2026-12-19 -->

<div class="lead-sm">下载进度条，更快的 SIMD 掩码归约，卸载后仍安全的插件，不再继承其他线程管道的子进程，以及七个新示例。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本：新增示例，加快 SIMD，并修正了进程和插件。现有程序照常构建。

- `nabi toolchain update`、包下载以及 nabi.sh 和 install.ps1 安装脚本在终端上显示进度条。
- `Mask::any`、`all` 和 `count` 编译为单个向量归约，因此按掩码退出的 SIMD 循环比标量版本更快。
- 子进程不再继承其他线程同时创建的管道或套接字，因此子进程退出时其管道会读到结束。`process::Child` 可以移入线程闭包。
- 卸载后调用插件不再崩溃，`PluginError` 实现了 `Error`，热重载会列出改动的函数。
- 七个新示例：hot-reload、plugins、vault、task-runner、curve-fit、mandelbrot 和一个 wasm 组件。
- 在同时有库和程序的包中，`nabi test` 会构建 README 文档测试；作为 match 分支体的复合赋值或元组赋值会提示写在块中。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.5)。
