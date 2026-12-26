# Nabi 0.2.13

<!-- date: 2026-12-26 -->

<div class="lead-sm">Android 手机和平板、iPhone 和 iPad 现在是受支持的目标，并已在真实设备上测试。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的一个补丁版本，新增两个目标：Nabi 代码现在可以在手机和平板的应用中运行。

- `nabi build --target aarch64-linux-android` 为运行 Android 10（API 级别 29）及更高版本的 arm64 设备构建程序和共享库，需要 Android NDK。见[第 30 章](docs:learn/30-android.html)。
- `nabi build --target aarch64-apple-ios` 为运行 iOS 13.4 及更高版本的 iPhone 和 iPad 构建静态库，或供 Swift 调用的 XCFramework，需要装有 Xcode 的 Mac。见[第 28 章](docs:learn/28-ios.html)。

发布之前，测试语料在真实手机上以 `-O0` 和 `-O2` 运行，没有失败：Android 上约 1,840 个程序，iOS 18 的 iPhone 上约 1,780 个。少数应用不允许运行的程序（例如启动其他程序的）被跳过。完整的语料尚未在 iOS 26 或 iPad 上运行过，iOS 设备上的回溯也未测试。

在 iPhone 上的运行发现了两个错误，均已修复：

- TLS 客户端在 iOS 上无法工作，因为系统不向应用列出根证书。现在会就每个服务器的证书询问系统。
- 当 C 在 `main` 返回之后调用 Nabi 代码时（例如 `atexit` 回调），程序可能在退出时挂起。

用 Xcode 链接 Nabi 库时，不再为其中每个目标文件显示警告；读取嵌套很深的 NABION 时占用的栈也更少。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.13)。
