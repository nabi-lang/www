# Roadmap

<div class="lead-sm">What is being built, in the order it ships. A version ships when its work is done; there are no dates. Every item is tracked in a <a href="https://github.com/nabi-lang/nabi/milestones">GitHub milestone</a>.</div>

<div class="rm-legend"><span class="rm-pill now">In progress</span><span class="rm-pill next">Next</span><span class="rm-pill later">Later</span><span class="rm-pill done">Shipped</span></div>

## Next

<div class="rm">
<section class="rm-card next">
<header><span class="rm-ver">0.2</span><span class="rm-pill next">Next</span></header>
<h3>More targets</h3>
<ul>
<li>Embedded RISC-V (<code>riscv32imac-unknown-none-elf</code>), once it runs on real hardware</li>
<li>IBM Power and IBM Z Linux (<code>powerpc64le-unknown-linux-gnu</code>, <code>s390x-unknown-linux-gnu</code>) on real hardware; supported, tested under qemu, since 0.2.7</li>
</ul>
</section>
</div>

## Later

<div class="rm">
<section class="rm-card later">
<header><span class="rm-pill later">Later</span></header>
<h3>MLIR kernels</h3>
<ul>
<li>MLIR through the <code>codegen-llvm</code> component: marked kernel functions are compiled for offload while the rest of the program keeps Nabi's own code generator</li>
</ul>
</section>
</div>

## Shipped

<div class="rm-log">
<div class="rm-entry"><span class="rm-ver">0.2.21</span><time datetime="2027-01-02">2027-01-02</time><p>Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.21">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.20</span><time datetime="2027-01-01">2027-01-01</time><p>Bits are part of the language, in patterns and struct fields; large values passed as <code>ref</code> are changed in place; tuples can have any length; associated types take parameters; and a <code>match</code> on integers needs no <code>_</code> when its ranges leave no gap. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.20">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.19</span><time datetime="2026-12-31">2026-12-31</time><p>A value with a <code>drop</code> that is taken out of a container, given to a task or never named is released where its owner leaves, TLS connects to PostgreSQL 17 and older, async code is faster, and <code>nabi compat</code> shows what a new version of a package breaks. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.19">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.18</span><time datetime="2026-12-30">2026-12-30</time><p>Async servers no longer slow down and leak on long connections, a rare hang of async sockets on Windows is gone, and <code>int</code> works in <code>match</code>, <code>for</code> and constants. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.18">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.17</span><time datetime="2026-12-29">2026-12-29</time><p>Garbage collection pauses on large heaps are several times shorter, a heap profiler shows what uses memory, tests can take generated inputs, and 128-bit integers are in. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.17">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.16</span><time datetime="2026-12-27">2026-12-27</time><p>A loop that could run once too often in an optimized build is fixed, and sorting, dict counting, text operations and <code>nabi check</code> are several times faster. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.16">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.15</span><time datetime="2026-12-27">2026-12-27</time><p>Release WebAssembly modules are up to 18 times smaller, and small programs compile a quarter faster. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.15">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.14</span><time datetime="2026-12-27">2026-12-27</time><p>Intel Macs are a supported target, and async WASI programs no longer hang after a socket is closed. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.14">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.13</span><time datetime="2026-12-26">2026-12-26</time><p>Android phones and tablets, iPhones and iPads are now supported targets, tested on real devices. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.13">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.12</span><time datetime="2026-12-25">2026-12-25</time><p>64-bit RISC-V Linux is now tested on real hardware every night, not only under qemu. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.12">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.11</span><time datetime="2026-12-25">2026-12-25</time><p>NABION for large and untrusted data: streaming and async reading and writing, much less memory, and field renames in derive. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.11">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.10</span><time datetime="2026-12-24">2026-12-24</time><p>Builds that mix the native and LLVM code generators in one program, to test that they work together. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.10">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.9</span><time datetime="2026-12-24">2026-12-24</time><p>An optional LLVM code generator, installed as a component and checked against the native one. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.9">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.8</span><time datetime="2026-12-21">2026-12-21</time><p>Faster vector and scalar loops on x86_64, and precise async timers on Windows. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.8">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.7</span><time datetime="2026-12-21">2026-12-21</time><p>64-bit RISC-V, POWER and IBM Z Linux become supported targets, tested under qemu. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.7">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.6</span><time datetime="2026-12-20">2026-12-20</time><p>Hot loops laid out without panic paths in the middle, C sources that build for wasm32, quantity math that works alongside autodiff, and clearer errors for cfg-dropped imports. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.6">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.5</span><time datetime="2026-12-19">2026-12-19</time><p>Download progress bars, faster SIMD mask reductions, safe plugins after unload, child processes that never inherit other threads' pipes, and seven new examples. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.5">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.4</span><time datetime="2026-12-17">2026-12-17</time><p>Exact <code>gc::Frame</code> pause reports, <code>Frame::cancel</code>, no offered collections inside <code>no_collect</code> regions, and REPL interrupts that land at once. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.4">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.3</span><time datetime="2026-12-14">2026-12-14</time><p>Packages for more than one target: per-target native and C entries, bindgen that merges targets into <code>#[cfg]</code> items, js glue for wasm packages, and steadier frame-paced GC pauses. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.3">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.2</span><time datetime="2026-12-13">2026-12-13</time><p>Groundwork for games: a frame-paced collector, C bindings for SDL3 and WebGPU headers with constants and enums, <code>thread::sleep_until</code>, and clearer type errors. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.2">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.1</span><time datetime="2026-12-12">2026-12-12</time><p>API docs as one file for package sites, the language server for the browser, a compiler that runs about 3x faster under gVisor, and move-check and REPL fixes. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.1">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.0</span><time datetime="2026-12-10">2026-12-10</time><p>Unix sockets move to <code>net::unix</code> and work on Windows, process groups are one <code>Command</code> method on every OS, and Windows ARM64 gets variadic C definitions and C ABI fixes. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.0">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.15</span><time datetime="2026-12-09">2026-12-09</time><p>Fixes a compiler crash at -O2 that broke release builds using the stats package, and variadic calls through function pointers. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.15">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.14</span><time datetime="2026-12-08">2026-12-08</time><p>A debugger, faster parallel builds, a collector that moves objects while programs run, TLS 1.2, browser programs on the JS event loop, and a much fuller language server. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.14">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.13</span><time datetime="2026-12-04">2026-12-04</time><p>The REPL keeps values by their public types and says why a cell crashed; errors state only Nabi's own rules, and forms from other languages are ordinary errors. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.13">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.12</span><time datetime="2026-12-01">2026-12-01</time><p>The REPL and the Jupyter kernel start with every official package, complete only the session's, link packages with dependencies, and save scripts that <code>nabi run</code> runs. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.12">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.11</span><time datetime="2026-11-30">2026-11-30</time><p>Status output in the logo's pink, csh and tcsh in the installer, HTTPS with TLS 1.2 for every download, and a package index mirror. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.11">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.10</span><time datetime="2026-11-29">2026-11-29</time><p>Checking code with recursive types, such as trees and interpreters, is many times faster. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.10">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.9</span><time datetime="2026-11-28">2026-11-28</time><p>Ten example programs in <code>examples/</code>, <code>filter_map</code> and <code>is_terminal</code> in std, typed derive attribute values, and fixes found while writing them. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.9">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.8</span><time datetime="2026-11-28">2026-11-28</time><p>The <code>units</code> package 0.1.2 bundled, which converts with <code>-></code> (<code>5km -> mi</code>). <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.8">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.7</span><time datetime="2026-11-28">2026-11-28</time><p>Operators can bind <code>-></code>, so unit conversions read <code>5km -> mi</code> with no Unicode arrow to type. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.7">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.6</span><time datetime="2026-11-28">2026-11-28</time><p>Clearer errors when two types differ only in const parameters, such as mixing units, and the <code>units</code> package 0.1.1 bundled. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.6">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.5</span><time datetime="2026-11-24">2026-11-24</time><p>A fix release: the <code>table</code> package, and projects that depend on it, build again after a 0.1.4 regression. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.5">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.4</span><time datetime="2026-11-24">2026-11-24</time><p>Pattern and inference fixes, and errors for habits from other languages that say what to write instead. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.4">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.3</span><time datetime="2026-11-22">2026-11-22</time><p><code>nabi audit</code> checks the packages pinned in <code>nabi.lock</code> against the registry's security advisories. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.3">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.2</span><time datetime="2026-11-22">2026-11-22</time><p>A fix release: packages whose types go through <code>any</code>, such as <code>spatial</code> and <code>sparse</code>, build again as dependencies. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.2">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.1</span><time datetime="2026-11-22">2026-11-22</time><p>A fix release: each package sees only its own dependencies, and the toolchain bundles the updated official packages. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.1">Release notes</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.0</span><time datetime="2026-11-22">2026-11-22</time><p>The first release of Nabi: the compiler, the <code>nabi</code> package tool, the language server, the runtime, the standard library and 20 official packages, with Nabi's own code generator and linker for 17 supported targets and release archives for 8 hosts. <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.0">Release notes</a></p></div>
</div>

## Libraries

<div class="lead-sm">The standard library stays narrow: language support, collections, text, numbers, time, I/O, networking and TLS. Everything else is a first-party package with its own version, published to <a href="https://packages.nabi-lang.org">packages.nabi-lang.org</a>. The first-party packages come with the toolchain: code that uses one gets it added on its first build, with no <code>nabi add</code>.</div>

<div class="rm">
<section class="rm-card done">
<header><span class="rm-ver">0.1</span><span class="rm-pill done">Shipped</span></header>
<h3>First-party packages</h3>
<ul>
<li>Science on core's <code>Array</code>: <code>linalg</code>, <code>sparse</code>, <code>autodiff</code>, <code>signal</code>, <code>table</code> (with Arrow and Parquet), <code>stats</code>, <code>special</code>, <code>optimize</code>, <code>interpolate</code>, <code>spatial</code>, <code>ode</code>, <code>units</code> and <code>plot</code></li>
<li>Formats and the web: <code>json</code>, <code>toml</code>, <code>csv</code>, <code>http</code> and <code>markdown</code>, and <code>nabi-syntax</code> for highlighting</li>
<li><code>regex</code>: linear-time matching (no backtracking), Unicode classes, captures, iteration and replacement</li>
</ul>
</section>
<section class="rm-card done">
<header><span class="rm-pill done">Shipped</span></header>
<h3>Everyday packages</h3>
<ul>
<li><code>cli</code>: argument parsing with generated help, subcommands and shell completions</li>
<li><code>log</code>: leveled, structured logging with pluggable sinks and an env filter</li>
<li><code>compress</code>: deflate, zlib and gzip, streaming, and zstd decoding; zstd encoding comes next</li>
<li><code>uuid</code>: versions 4, 7 and 5, parsing and formatting</li>
<li><code>sqlite</code>: SQLite bindings with the library built in</li>
<li><code>yaml</code>: YAML 1.2 read and write, with <code>#[derive(Yaml)]</code></li>
</ul>
</section>
</div>

Archives and the install script: [Download](download.html).
