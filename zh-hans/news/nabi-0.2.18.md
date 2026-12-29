# Nabi 0.2.18

<!-- date: 2026-12-30 -->

<div class="lead-sm">长连接上的服务器不再越来越慢、越占越多内存，Windows 上异步套接字卡住的问题已修复，<code>int</code> 可用于 <code>match</code>、<code>for</code> 和常量。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

**如果你在运行服务器，请升级并重新构建。** 反复等待通道或带时限等待的任务，会把每次等待留下的东西一直保留到任务结束。`http` 服务器的连接正是这样的任务：同一连接上的请求越多，响应越慢，占用的内存也越多。这个问题已经修复。Linux 上的一个小型服务器在 64 个连接下每秒可处理约 67,000 个请求，此前是 14,000 个，内存只用五分之一。

**在 Windows 上也请升级。** 即使数据已经到达，套接字的异步读写仍可能永远等待。不停来回收发数据的程序最容易遇到。

**日常代码中的 `int`。** `match` 可以对 `int` 以及 `i128`、`u128` 使用字面量和范围。`for` 可以遍历 `int` 的范围，常量可以是任意大小，而 `let total = 0;` 在后面当作 `int` 使用时就是 `int`。

```nabi
fn size(n: int) -> str {
    match n {
        ..0 => "negative",
        0..=9 => "one digit",
        10.. => "more",
    }
}

const HUGE: int = 1 << 100;

fn main() {
    let total = 0;
    for i in 0..HUGE {
        if i == 5 { break; }
        total += i;
    }
    println(f"{size(-3)}, {size(7)}, {size(HUGE)}, {total}");
}
```

**宏。** 宏或 derive 内部的名称可能与使用它的代码中的名称混在一起，结果出错却没有任何报错。如果你编写含有闭包的宏，请重新构建。

**名称写错的 `#[cfg]`。** `#[cfg(target_os = "darwin")]` 和 `#[cfg(unix)]` 过去会悄悄地为假。现在它们会给出警告，并说明应该怎么写。

有一处改动可能使原有代码无法编译：`impl` 中没有写 `pub` 的常量，不能再从其他模块读取。完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.18)。
