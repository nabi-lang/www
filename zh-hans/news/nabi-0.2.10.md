# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">可以在同一个程序中混用 Nabi 自己的代码生成器和 LLVM，测试两者能否协同工作。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的小型补丁版本，为可选的 LLVM 代码生成器新增了一个测试用选项。现有程序的构建方式不变。

- `-C codegen-backend-mix=llvm` 用 LLVM 编译程序中大约一半的代码生成单元，其余由 Nabi 自己的代码生成器编译，再链接成一个程序。这样，函数调用、栈展开和垃圾回收都会跨越两种代码生成器的代码，而仅用 `nabi test --cross-check=llvm` 测不到这些情况。`nabi test` 也接受该选项，`-vv` 会显示由 LLVM 编译的单元。使用前需先安装组件：`nabi component add codegen-llvm`。

完整的变更列表见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10)。
