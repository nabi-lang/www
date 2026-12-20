# Nabi 0.2.6

<!-- date: 2026-12-20 -->

<div class="lead-sm">中间不再夹着 panic 路径的热循环，可为 wasm32 构建的 C 源码，能与 autodiff 一起使用的量纲运算，以及对被 cfg 去掉的导入更清楚的错误。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本：优化后的循环更快也更稳定，wasm32 上可以使用 C，并修正了量纲运算和 cfg 错误。现有程序照常构建。

- 优化后的原生代码把 panic 检查和慢路径移到函数末尾，热循环可以一路直行。上方无关代码的改动不再让循环速度忽快忽慢，大量分配和 `match` 的程序也更快了。
- C 源码、`nabi cc` 和 `nabi bindgen` 支持 wasm32-unknown-unknown，因此像 sqlite 这样带 C 代码的包也能为浏览器构建。
- 当其他包也定义了数字在左侧的运算符时（例如 units 与 autodiff 一起使用），`2.0 / 3.0km` 这样的表达式也能正常工作。
- 使用被 `#[cfg]` 去掉的 `use` 本应导入的名字时，会像函数和类型一样说明需要哪个 cfg。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.6)。
