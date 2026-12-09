# Nabi 0.1.15

<!-- date: 2026-12-09 -->

<div class="lead-sm">修复了在 -O2 下导致使用 stats 包的发布构建失败的编译器崩溃，以及通过函数指针的可变参数调用。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.1.14 的错误修复版本。

- 使用 `stats` 包的程序执行 `nabi build --release` 时不再因内部编译器错误而停止。-O2 的值编号在合并两个数组时，留下了指向被丢弃数组的元素读取。
- 由 nabicc 编译的 C 代码在 Apple arm64 和 wasm32 上通过可变参数函数指针调用时，也能像直接调用一样正确传递可变参数。
- 依赖于在 `any` 中存放工具链类型的库的包，不再在私有 std 路径上报 E0034。
- `tests/` 和 `benches/` 中以关键字命名的文件（例如 `gen.nabi`）现在可以构建。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.15)。
