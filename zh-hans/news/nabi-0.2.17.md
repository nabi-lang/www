# Nabi 0.2.17

<!-- date: 2026-12-29 -->

<div class="lead-sm"><code>nabi run --heap-profile</code> 显示程序的内存用在哪里，测试可以带参数，新增 128 位整数，大堆上的垃圾回收停顿也短了很多。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

**查看内存用在哪里。** `nabi run --heap-profile` 运行你的程序，然后打印内存占用最多时哪些类型占着内存、是什么使它们存活，以及是哪些行分配了它们。对于服务器，用 `nabi build --heap-profile` 构建，并以 `NABIR_HEAP_PROFILE=<file>` 启动：该文件保存堆接近最大时的状态，用 `nabi inspect <file>` 查看。

**带参数的测试。** 给 `#[test]` 函数写一个参数，例如 `xs: List<i64>`，`nabi test` 就会用 100 个生成的输入来运行它。如果有输入失败，它会寻找以同样方式失败的最小输入，并连同能再次生成它的种子一起打印。自己的类型加上 `#[derive(Generate)]` 即可。

**语言方面。** `i128` 和 `u128` 是新的 128 位整数。`**` 可以用于 `int`。`A` 和 `B` 都有的方法，可以直接在 `A | B` 类型的值上调用，无需 `match`。

**更短的停顿。** 存活对象为 1 GB 时，最长的垃圾回收停顿从 79 毫秒降到 12 毫秒，在 12 核的 Apple 芯片 Mac 上测得。只有一两个核心时，改善较小。

我们还写了一个生成随机程序并比较各优化级别结果的工具，以及一个用 Nabi 编写的小型 Web 服务。它们发现的错误已经修复，其中包括：TLS 握手被取消时没有关闭套接字，以及构建会因 `nabi.nabion` 中依赖的顺序而失败。

如果你使用 LLVM 代码生成器，请重新安装该组件：它的版本必须与编译器相同。完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.17)。
