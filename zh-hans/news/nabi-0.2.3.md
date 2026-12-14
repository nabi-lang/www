# Nabi 0.2.3

<!-- date: 2026-12-14 -->

<div class="lead-sm">面向多个目标的包：按目标区分的原生与 C 条目，把多个目标合并为 <code>#[cfg]</code> 项的 bindgen，wasm 包的 JS 胶水模块，以及更平稳的按帧 GC 停顿。 用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

这是 0.2 系列的补丁版本：现在一个包就能支持所有目标。现有程序和清单照常构建。

- `native` 条目（`Dep::native`、`Dep::system`、`Dep::framework`）可以带 `target:`，`c` 可以是一组块，每块有自己的 `target:`。构建只取与其目标匹配的部分；锁文件全部保留。
- `nabi bindgen --target a,b,c` 一次为多个目标绑定头文件并写成一个文件，各目标不同之处放在 `#[cfg(..)]` 下。`--merge` 合并逐个目标生成的文件。
- 为 `wasm32-unknown-unknown` 构建的包可以附带 JavaScript 胶水模块（`nabi.nabion` 中的 `js: { modules: [..] }`），`nabi.mjs` 会随程序一起加载。
- 按帧的次要回收更短更平稳：`gc::Frame` 根据测得的开销确定新生代大小，次要回收无需扫描全部大对象即可找到被改动的那些。在 `pause/frame-goal` 基准中 p99 保持在 1 ms 以下。
- 依赖中的 `#[export_name]` 函数不再导致程序链接因重复符号而失败。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.3)。
