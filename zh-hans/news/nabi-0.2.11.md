# Nabi 0.2.11

<!-- date: 2026-12-25 -->

<div class="lead-sm">更适合处理大型和不可信的 NABION 数据：支持流式与异步读写，内存占用大幅减少，derive 可以重命名字段。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

0.2 系列的补丁版本，改进了读写 NABION 的标准库模块 `std::nabion`。

- `nabion::Reader` 和 `nabion::Writer` 每次只处理文档的一部分，因此内存占用取决于最大的那一部分，而不是整个文件：在我们的测试中，读取一个有一百万行的 157 MB 文件只用了 44 MB 内存，而一次性读入需要 3.1 GB。它们的 `_async` 方法可以对异步流做同样的事。
- `#[derive(Nabion)]` 的字段现在可以带选项：`#[nabion(rename = "x")]` 用另一个名字读写，`alias = "x"` 同时接受旧名字，`skip` 略去该字段，`omit_none` 不写出值为 `none` 的字段。
- 一次性读入文档所需的内存约为之前的三分之一。读取来源不可信的文档也更安全：过去可能使程序崩溃的深层嵌套，现在会报告为错误。

升级时有两点需要注意。无论读还是写，值最多只能嵌套 256 层。另外，如果 derive 属性中的某个键在所处位置不会被读取，例如把字段的选项写在类型上，现在会产生编译错误，而不再被忽略。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.11)。
