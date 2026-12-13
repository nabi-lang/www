# Nabi 0.2.2

<!-- date: 2026-12-13 -->

<div class="lead-sm">为游戏打基础：按帧运行的垃圾回收器，能绑定常量和枚举的 SDL3 与 WebGPU C 绑定，<code>thread::sleep_until</code>，以及更清楚的类型错误。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本，为游戏打下基础。程序照常构建；用这一版 `nabi bindgen` 重新生成的绑定可能需要少量修改（见下面的枚举）。

- `bare::gc::Frame` 让回收器配合帧循环：每帧调用 `begin` 和 `end`，次要回收就在帧末、在给定的停顿预算内进行。`counters`、`last_pauses` 和 `allocated` 无需加锁即可观察其行为。旧的大对象越积越多时，次要停顿也不再变长。
- `nabi bindgen` 能处理 SDL3、webgpu.h 这样的真实 C 头文件：把 `static const` 值和 `WGPU_*_INIT` 初始化器绑定为 `const`，用 `--allow`、`--block` 及按头文件的选项选择绑定内容，用 `--const-type` 设定宏常量的类型，用 `--use` 复用另一个模块的声明。
- 具名 C 枚举成为每个值一个变体的 Nabi 枚举。把这些值和整数比较的代码需要小改；标志枚举可用 `--int-enum` 保留为整数。
- `std::thread::sleep_until(deadline)` 睡眠到某个 `Instant`，适合固定频率的循环。
- 类型不匹配时用别名称呼和类型，`pub use m::*` 也会重新导出 `extern` 函数，在需要 `Dict` 的位置写 `{}` 会提示改用 `Dict::new()`。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.2)。
