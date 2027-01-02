# 路线图

<div class="lead-sm">正在开发的内容，按发布顺序排列。每个版本在其工作完成后发布，不设日期。每一项都在 <a href="https://github.com/nabi-lang/nabi/milestones">GitHub 里程碑</a>中跟踪。</div>

<div class="rm-legend"><span class="rm-pill now">进行中</span><span class="rm-pill next">下一步</span><span class="rm-pill later">以后</span><span class="rm-pill done">已发布</span></div>

## 下一步

<div class="rm">
<section class="rm-card next">
<header><span class="rm-ver">0.2</span><span class="rm-pill next">下一步</span></header>
<h3>更多目标</h3>
<ul>
<li>嵌入式 RISC-V（<code>riscv32imac-unknown-none-elf</code>），在真实硬件上运行后加入</li>
<li>在真实硬件上验证 IBM Power 和 IBM Z Linux（<code>powerpc64le-unknown-linux-gnu</code>、<code>s390x-unknown-linux-gnu</code>）；自 0.2.7 起它们是在 qemu 下测试的已支持目标</li>
</ul>
</section>
</div>

## 以后

<div class="rm">
<section class="rm-card later">
<header><span class="rm-pill later">以后</span></header>
<h3>MLIR 内核</h3>
<ul>
<li>通过 <code>codegen-llvm</code> 组件使用 MLIR：标记的内核函数会被编译为卸载（offload）执行的代码，程序的其余部分仍由 Nabi 自己的代码生成器编译</li>
</ul>
</section>
</div>

## 已发布

<div class="rm-log">
<div class="rm-entry"><span class="rm-ver">0.2.21</span><time datetime="2027-01-02">2027-01-02</time><p>Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.21">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.20</span><time datetime="2027-01-01">2027-01-01</time><p>可以在模式和结构体字段中直接处理位；用 <code>ref</code> 传递的大型值会就地修改；元组可以是任意长度；关联类型可以带参数；范围没有空缺的整数 <code>match</code> 不需要 <code>_</code>。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.20">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.19</span><time datetime="2026-12-31">2026-12-31</time><p>文件、套接字等带有 <code>drop</code> 的值，从容器中取出、交给任务或没有命名时不再泄漏；TLS 可以连接 PostgreSQL 17 及更早版本；异步代码更快；<code>nabi compat</code> 能列出包的新版本会破坏什么。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.19">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.18</span><time datetime="2026-12-30">2026-12-30</time><p>长连接上的服务器不再越来越慢、越占越多内存，Windows 上异步套接字卡住的问题已修复，<code>int</code> 可用于 <code>match</code>、<code>for</code> 和常量。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.18">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.17</span><time datetime="2026-12-29">2026-12-29</time><p><code>nabi run --heap-profile</code> 显示程序的内存用在哪里，测试可以带参数，新增 128 位整数，大堆上的垃圾回收停顿也短了很多。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.17">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.16</span><time datetime="2026-12-27">2026-12-27</time><p>修复了优化构建中循环可能多执行一次的错误；排序、字典计数、文本操作和 <code>nabi check</code> 快了数倍。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.16">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.15</span><time datetime="2026-12-27">2026-12-27</time><p>发布构建的 WebAssembly 模块最多缩小到原来的十八分之一，小程序的编译时间减少四分之一。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.15">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.14</span><time datetime="2026-12-27">2026-12-27</time><p>Intel Mac 现在是受支持的构建目标，异步 WASI 程序在关闭套接字后不再挂起。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.14">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.13</span><time datetime="2026-12-26">2026-12-26</time><p>Android 手机和平板、iPhone 和 iPad 现在是受支持的目标，并已在真实设备上测试。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.13">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.12</span><time datetime="2026-12-25">2026-12-25</time><p>64 位 RISC-V Linux 现在每晚都在真实硬件上测试，而不再只在 qemu 下测试。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.12">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.11</span><time datetime="2026-12-25">2026-12-25</time><p>更适合处理大型和不可信的 NABION 数据：支持流式与异步读写，内存占用大幅减少，derive 可以重命名字段。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.11">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.10</span><time datetime="2026-12-24">2026-12-24</time><p>可以在同一个程序中混用 Nabi 自己的代码生成器和 LLVM，测试两者能否协同工作。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.10">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.9</span><time datetime="2026-12-24">2026-12-24</time><p>可选的 LLVM 代码生成器，以组件形式安装，并可与 Nabi 自己的代码生成器对照检查。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.9">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.8</span><time datetime="2026-12-21">2026-12-21</time><p>x86_64 上更快的向量与标量循环，以及 Windows 上更准的异步计时器。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.8">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.7</span><time datetime="2026-12-21">2026-12-21</time><p>64 位 RISC-V、POWER 和 IBM Z Linux 成为受支持的目标，在 qemu 下测试。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.7">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.6</span><time datetime="2026-12-20">2026-12-20</time><p>中间不再夹着 panic 路径的热循环，可为 wasm32 构建的 C 源码，能与 autodiff 一起使用的量纲运算，以及对被 cfg 去掉的导入更清楚的错误。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.6">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.5</span><time datetime="2026-12-19">2026-12-19</time><p>下载进度条，更快的 SIMD 掩码归约，卸载后仍安全的插件，不再继承其他线程管道的子进程，以及七个新示例。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.5">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.4</span><time datetime="2026-12-17">2026-12-17</time><p>精确的 <code>gc::Frame</code> 停顿报告，<code>Frame::cancel</code>，<code>no_collect</code> 区域内不再进行的提议回收，以及立即生效的 REPL 中断。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.4">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.3</span><time datetime="2026-12-14">2026-12-14</time><p>面向多个目标的包：按目标区分的原生与 C 条目，把多个目标合并为 <code>#[cfg]</code> 项的 bindgen，wasm 包的 JS 胶水模块，以及更平稳的按帧 GC 停顿。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.3">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.2</span><time datetime="2026-12-13">2026-12-13</time><p>为游戏打基础：按帧运行的回收器，SDL3 与 WebGPU 的 C 绑定，<code>thread::sleep_until</code>，更清楚的类型错误。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.2">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.1</span><time datetime="2026-12-12">2026-12-12</time><p>API 文档写成单个文件，浏览器版语言服务器，gVisor 下编译快约 3 倍，修复移动检查和 REPL。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.1">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.0</span><time datetime="2026-12-10">2026-12-10</time><p>Unix 套接字移到 <code>net::unix</code> 并可在 Windows 上使用，进程组在所有操作系统上由一个 <code>Command</code> 方法设置，Windows ARM64 支持可变参数 C 函数定义并修复了 C ABI。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.0">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.15</span><time datetime="2026-12-09">2026-12-09</time><p>修复了在 -O2 下导致使用 stats 包的发布构建失败的编译器崩溃，以及通过函数指针的可变参数调用。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.15">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.14</span><time datetime="2026-12-08">2026-12-08</time><p>调试器、更快的并行构建、在程序运行时移动对象的回收器、TLS 1.2、运行在 JS 事件循环上的浏览器程序，以及功能更完整的语言服务器。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.14">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.13</span><time datetime="2026-12-04">2026-12-04</time><p>REPL 按公开类型保存值并说明单元格崩溃原因；错误只陈述 Nabi 自己的规则，其他语言的写法是普通错误。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.13">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.12</span><time datetime="2026-12-01">2026-12-01</time><p>REPL 与 Jupyter 内核启动时带有全部官方包，只补全会话中的包，可链接有依赖的包，并保存 <code>nabi run</code> 能运行的脚本。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.12">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.11</span><time datetime="2026-11-30">2026-11-30</time><p>状态输出改为标志的粉色，安装脚本支持 csh 与 tcsh，所有下载使用 HTTPS 与 TLS 1.2，并提供包索引镜像。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.11">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.10</span><time datetime="2026-11-29">2026-11-29</time><p>使用递归类型（如树和解释器）的代码检查快了好几倍。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.10">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.9</span><time datetime="2026-11-28">2026-11-28</time><p><code>examples/</code> 中的十个示例程序、std 的 <code>filter_map</code> 与 <code>is_terminal</code>、读取 derive 属性值，以及编写示例时发现的问题的修复。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.9">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.8</span><time datetime="2026-11-28">2026-11-28</time><p>附带用 <code>-></code> 换算的 <code>units</code> 包 0.1.2（<code>5km -> mi</code>）。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.8">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.7</span><time datetime="2026-11-28">2026-11-28</time><p>运算符可以绑定 <code>-></code>，单位换算写作 <code>5km -> mi</code>，无需输入 Unicode 箭头。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.7">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.6</span><time datetime="2026-11-28">2026-11-28</time><p>仅 const 参数不同的两个类型（如混用单位）的错误信息更清楚，并附带 <code>units</code> 包 0.1.1。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.6">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.5</span><time datetime="2026-11-24">2026-11-24</time><p>修复版本：因 0.1.4 的回归而无法构建的 <code>table</code> 包及依赖它的项目恢复构建。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.5">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.4</span><time datetime="2026-11-24">2026-11-24</time><p>修复模式和推断，来自其他语言习惯的写法会得到说明应改写成什么的错误。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.4">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.3</span><time datetime="2026-11-22">2026-11-22</time><p><code>nabi audit</code> 用注册表的安全公告检查 <code>nabi.lock</code> 中锁定的包。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.3">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.2</span><time datetime="2026-11-22">2026-11-22</time><p>修复版本：类型经过 <code>any</code> 的包（如 <code>spatial</code> 和 <code>sparse</code>）再次可以作为依赖构建。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.2">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.1</span><time datetime="2026-11-22">2026-11-22</time><p>修复版本：每个包只能看到自己的依赖，工具链附带更新后的官方包。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.1">发布说明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.0</span><time datetime="2026-11-22">2026-11-22</time><p>Nabi 的第一个版本：编译器、<code>nabi</code> 包管理工具、语言服务器、运行时、标准库和 20 个官方包，带有 Nabi 自己的代码生成器和链接器，支持 17 个目标，并为 8 个主机提供发布压缩包。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.0">发布说明</a></p></div>
</div>

## 库

<div class="lead-sm">标准库保持精简：语言支持、集合类型、文本、数值、时间、I/O、网络和 TLS。其他一切都是有独立版本的官方包，发布在 <a href="https://packages.nabi-lang.org">packages.nabi-lang.org</a> 上。官方包随工具链提供：使用某个官方包的代码在首次构建时会自动添加它，无需 <code>nabi add</code>。</div>

<div class="rm">
<section class="rm-card done">
<header><span class="rm-ver">0.1</span><span class="rm-pill done">已发布</span></header>
<h3>官方包</h3>
<ul>
<li>基于 core 的 <code>Array</code> 的科学计算：<code>linalg</code>、<code>sparse</code>、<code>autodiff</code>、<code>signal</code>、<code>table</code>（支持 Arrow 和 Parquet）、<code>stats</code>、<code>special</code>、<code>optimize</code>、<code>interpolate</code>、<code>spatial</code>、<code>ode</code>、<code>units</code> 和 <code>plot</code></li>
<li>数据格式与 Web：<code>json</code>、<code>toml</code>、<code>csv</code>、<code>http</code> 和 <code>markdown</code>，以及用于语法高亮的 <code>nabi-syntax</code></li>
<li><code>regex</code>：线性时间匹配（无回溯）、Unicode 字符类、捕获组、迭代和替换</li>
</ul>
</section>
<section class="rm-card done">
<header><span class="rm-pill done">已发布</span></header>
<h3>常用包</h3>
<ul>
<li><code>cli</code>：参数解析，自动生成帮助信息、子命令和 Shell 补全</li>
<li><code>log</code>：分级的结构化日志，输出目标可插拔，支持环境变量过滤</li>
<li><code>compress</code>：deflate、zlib 和 gzip，支持流式处理，以及 zstd 解压；zstd 压缩随后提供</li>
<li><code>uuid</code>：版本 4、7 和 5，解析和格式化</li>
<li><code>sqlite</code>：内置库的 SQLite 绑定</li>
<li><code>yaml</code>：YAML 1.2 读写，支持 <code>#[derive(Yaml)]</code></li>
</ul>
</section>
</div>

压缩包和安装脚本：[下载](download.html)。
