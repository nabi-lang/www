# Nabi 0.2.4

<!-- date: 2026-12-17 -->

<div class="lead-sm">精确的 <code>gc::Frame</code> 停顿报告，<code>Frame::cancel</code>，<code>no_collect</code> 区域内不再进行的提议回收，以及立即生效的 REPL 中断。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本：修正了按帧回收器和 REPL。现有程序照常构建。

- `gc::FrameGc::max_pause_ns` 现在统计帧内的每一次停顿，不论有多少次，而不只是最后 64 次。
- `gc::Frame::cancel` 关闭一个打开的帧而不进行回收。线程结束时仍打开的帧不再拖住回收，`Frame::new` 只会降低停顿目标，因此预算不同的帧保持最小的那个。
- `gc::collect_young_within` 和 `gc::Frame::end` 只是提议一次回收：只要任一线程上有打开的 `gc::no_collect` 区域，它们就不再回收。显式的 `gc::collect` 仍会回收。
- 中断 REPL 或 Jupyter 单元会立即结束它，包括单元仍在准备、编译尚未开始的时候。
- `nabi fmt` 保留每个 `where` 谓词的缩进，`?` 占位的精度作用于集合中的每个数字。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.4)。
