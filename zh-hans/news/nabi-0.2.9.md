# Nabi 0.2.9

<!-- date: 2026-12-24 -->

<div class="lead-sm">可选的 LLVM 代码生成器，以组件形式安装，并可与 Nabi 自己的代码生成器对照检查。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的补丁版本，新增了可选的 LLVM 代码生成器。默认仍是 Nabi 自己的代码生成器，现有程序的构建方式不变。

- 用 `nabi component add codegen-llvm` 安装 LLVM 代码生成器，它作为单独签名的发布文件提供。用 `-C codegen-backend=llvm`，或在 `nabi.nabion` 的构建配置中写 `codegen_backend: "llvm"`，即可用它构建。用 `nabi component list`、`update` 和 `remove` 管理它。
- `nabi test --cross-check=llvm` 用两种代码生成器分别构建并运行每个测试；两次运行的退出状态或输出不同，该测试即失败。Nabi 自己的测试在每次改动时都这样运行。

完整的变更列表见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.9)。
