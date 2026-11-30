# Nabi 0.1.11：粉色输出、csh、仅限 HTTPS

<!-- date: 2026-11-30 -->

<div class="lead-sm">Nabi 0.1.11 以标志的粉色显示状态，支持在 csh 和 tcsh 中安装，并且只通过 HTTPS 与 TLS 1.2 下载。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

`Compiling`、`Finished` 和安装脚本的状态词由天蓝色改为粉色。安装脚本会写入 `~/.nabi/env.csh` 并配置 `~/.tcshrc` 或 `~/.cshrc`。安装脚本与 `nabi toolchain` 的所有下载都只走 HTTPS（TLS 1.2 或更高），安装命令也随之改为：`curl --proto '=https' --tlsv1.2 -sSf https://nabi.sh | sh`。

在 GitHub 较慢或无法访问的地方，用 `NABI_DIST=https://dist.nabi-lang.org` 从镜像安装：工具链现在会记住它用于之后的更新，并从镜像读取包索引。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.11)。
