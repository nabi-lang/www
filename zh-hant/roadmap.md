# 路線圖

<div class="lead-sm">正在開發的項目，依發布順序排列。版本在工作完成後發布，沒有預定日期。每個項目都在 <a href="https://github.com/nabi-lang/nabi/milestones">GitHub 里程碑</a>中追蹤。</div>

<div class="rm-legend"><span class="rm-pill now">進行中</span><span class="rm-pill next">下一步</span><span class="rm-pill later">之後</span><span class="rm-pill done">已發布</span></div>

## 下一步

<div class="rm">
<section class="rm-card next">
<header><span class="rm-ver">0.2</span><span class="rm-pill next">下一步</span></header>
<h3>更多目標</h3>
<ul>
<li>嵌入式 RISC-V（<code>riscv32imac-unknown-none-elf</code>），在實體硬體上執行後加入</li>
<li>在實體硬體上驗證 IBM Power 與 IBM Z Linux（<code>powerpc64le-unknown-linux-gnu</code>、<code>s390x-unknown-linux-gnu</code>）；自 0.2.7 起它們是在 qemu 下測試的已支援目標</li>
</ul>
</section>
</div>

## 之後

<div class="rm">
<section class="rm-card later">
<header><span class="rm-pill later">之後</span></header>
<h3>MLIR 核心函式</h3>
<ul>
<li>透過 <code>codegen-llvm</code> 元件使用 MLIR：標記的核心函式會編譯成卸載（offload）到其他裝置上執行的程式碼，程式的其餘部分仍由 Nabi 自己的程式碼產生器處理</li>
</ul>
</section>
</div>

## 已發布

<div class="rm-log">
<div class="rm-entry"><span class="rm-ver">0.2.21</span><time datetime="2027-01-02">2027-01-02</time><p>Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.21">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.20</span><time datetime="2027-01-01">2027-01-01</time><p>可以在模式和結構欄位中直接處理位元；用 <code>ref</code> 傳遞的大型值會就地修改；元組可以是任意長度；關聯型別可以帶參數；範圍沒有空缺的整數 <code>match</code> 不需要 <code>_</code>。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.20">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.19</span><time datetime="2026-12-31">2026-12-31</time><p>檔案、socket 等帶有 <code>drop</code> 的值，從容器中取出、交給任務或沒有命名時不再洩漏；TLS 可以連線 PostgreSQL 17 及更早版本；非同步程式碼更快；<code>nabi compat</code> 能列出套件的新版本會破壞什麼。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.19">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.18</span><time datetime="2026-12-30">2026-12-30</time><p>長連線上的伺服器不再越來越慢、越占越多記憶體，Windows 上非同步 socket 卡住的問題已修正，<code>int</code> 可用於 <code>match</code>、<code>for</code> 與常數。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.18">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.17</span><time datetime="2026-12-29">2026-12-29</time><p><code>nabi run --heap-profile</code> 顯示程式的記憶體用在哪裡，測試可以帶參數，新增 128 位元整數，大型堆積上的垃圾回收暫停也短了很多。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.17">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.16</span><time datetime="2026-12-27">2026-12-27</time><p>修正了最佳化建置中迴圈可能多執行一次的錯誤；排序、字典計數、文字操作與 <code>nabi check</code> 快了數倍。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.16">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.15</span><time datetime="2026-12-27">2026-12-27</time><p>發行建置的 WebAssembly 模組最多縮小到原來的十八分之一，小程式的編譯時間減少四分之一。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.15">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.14</span><time datetime="2026-12-27">2026-12-27</time><p>Intel Mac 現在是受支援的建置目標，非同步 WASI 程式在關閉 socket 後不再停住。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.14">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.13</span><time datetime="2026-12-26">2026-12-26</time><p>Android 手機與平板、iPhone 與 iPad 現在是受支援的目標，並已在實體裝置上測試。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.13">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.12</span><time datetime="2026-12-25">2026-12-25</time><p>64 位元 RISC-V Linux 現在每晚都在實體硬體上測試，而不再只在 qemu 下測試。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.12">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.11</span><time datetime="2026-12-25">2026-12-25</time><p>更適合處理大型與不可信的 NABION 資料：支援串流與非同步讀寫，記憶體用量大幅減少，derive 可以重新命名欄位。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.11">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.10</span><time datetime="2026-12-24">2026-12-24</time><p>可以在同一個程式中混用 Nabi 自己的程式碼產生器與 LLVM，測試兩者能否協同運作。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.10">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.9</span><time datetime="2026-12-24">2026-12-24</time><p>選用的 LLVM 程式碼產生器，以元件形式安裝，並可與 Nabi 自己的程式碼產生器對照檢查。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.9">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.8</span><time datetime="2026-12-21">2026-12-21</time><p>x86_64 上更快的向量與純量迴圈，以及 Windows 上更準的非同步計時器。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.8">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.7</span><time datetime="2026-12-21">2026-12-21</time><p>64 位元 RISC-V、POWER 與 IBM Z Linux 成為受支援的目標，在 qemu 下測試。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.7">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.6</span><time datetime="2026-12-20">2026-12-20</time><p>中間不再夾著 panic 路徑的熱迴圈，可為 wasm32 建置的 C 原始碼，能與 autodiff 一起使用的量綱運算，以及對被 cfg 移除的匯入更清楚的錯誤。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.6">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.5</span><time datetime="2026-12-19">2026-12-19</time><p>下載進度列，更快的 SIMD 遮罩歸約，卸載後仍安全的外掛，不再繼承其他執行緒管線的子行程，以及七個新範例。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.5">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.4</span><time datetime="2026-12-17">2026-12-17</time><p>精確的 <code>gc::Frame</code> 停頓報告，<code>Frame::cancel</code>，<code>no_collect</code> 區域內不再進行的提議回收，以及立即生效的 REPL 中斷。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.4">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.3</span><time datetime="2026-12-14">2026-12-14</time><p>面向多個目標的套件：依目標區分的原生與 C 項目，把多個目標合併為 <code>#[cfg]</code> 項的 bindgen，wasm 套件的 JS 膠水模組，以及更平穩的按影格 GC 停頓。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.3">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.2</span><time datetime="2026-12-13">2026-12-13</time><p>為遊戲打基礎：按影格執行的回收器，SDL3 與 WebGPU 的 C 繫結，<code>thread::sleep_until</code>，更清楚的型別錯誤。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.2">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.1</span><time datetime="2026-12-12">2026-12-12</time><p>API 文件寫成單一檔案，瀏覽器版語言伺服器，gVisor 下編譯快約 3 倍，修正移動檢查和 REPL。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.1">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.2.0</span><time datetime="2026-12-10">2026-12-10</time><p>Unix 通訊端移到 <code>net::unix</code> 並可在 Windows 上使用，行程群組在所有作業系統上由一個 <code>Command</code> 方法設定，Windows ARM64 支援可變參數 C 函式定義並修正了 C ABI。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.2.0">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.15</span><time datetime="2026-12-09">2026-12-09</time><p>修正了在 -O2 下導致使用 stats 套件的發佈建置失敗的編譯器當機，以及透過函式指標的可變參數呼叫。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.15">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.14</span><time datetime="2026-12-08">2026-12-08</time><p>除錯器、更快的平行建置、在程式執行時搬移物件的回收器、TLS 1.2、執行在 JS 事件迴圈上的瀏覽器程式，以及功能更完整的語言伺服器。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.14">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.13</span><time datetime="2026-12-04">2026-12-04</time><p>REPL 依公開型別保存值並說明儲存格當掉原因；錯誤只陳述 Nabi 自己的規則，其他語言的寫法是一般錯誤。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.13">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.12</span><time datetime="2026-12-01">2026-12-01</time><p>REPL 與 Jupyter 核心啟動時帶有全部官方套件，只補全工作階段中的套件，可連結有相依的套件，並儲存 <code>nabi run</code> 能執行的指令碼。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.12">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.11</span><time datetime="2026-11-30">2026-11-30</time><p>狀態輸出改為標誌的粉紅色，安裝指令碼支援 csh 與 tcsh，所有下載使用 HTTPS 與 TLS 1.2，並提供套件索引鏡像。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.11">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.10</span><time datetime="2026-11-29">2026-11-29</time><p>使用遞迴型別（如樹和直譯器）的程式碼檢查快了好幾倍。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.10">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.9</span><time datetime="2026-11-28">2026-11-28</time><p><code>examples/</code> 中的十個範例程式、std 的 <code>filter_map</code> 與 <code>is_terminal</code>、讀取 derive 屬性值，以及撰寫範例時發現的問題的修正。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.9">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.8</span><time datetime="2026-11-28">2026-11-28</time><p>附帶以 <code>-></code> 換算的 <code>units</code> 套件 0.1.2（<code>5km -> mi</code>）。 <a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.8">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.7</span><time datetime="2026-11-28">2026-11-28</time><p>運算子可以繫結 <code>-></code>，單位換算寫作 <code>5km -> mi</code>，不必輸入 Unicode 箭頭。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.7">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.6</span><time datetime="2026-11-28">2026-11-28</time><p>僅 const 參數不同的兩個型別（如混用單位）的錯誤訊息更清楚，並附帶 <code>units</code> 套件 0.1.1。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.6">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.5</span><time datetime="2026-11-24">2026-11-24</time><p>修正版本：因 0.1.4 的回歸而無法建置的 <code>table</code> 套件及相依於它的專案恢復建置。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.5">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.4</span><time datetime="2026-11-24">2026-11-24</time><p>修正模式與推斷，沿用其他語言習慣的寫法會得到說明應改寫成什麼的錯誤。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.4">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.3</span><time datetime="2026-11-22">2026-11-22</time><p><code>nabi audit</code> 以登錄庫的安全性公告檢查 <code>nabi.lock</code> 中鎖定的套件。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.3">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.2</span><time datetime="2026-11-22">2026-11-22</time><p>修正版本：型別經過 <code>any</code> 的套件（例如 <code>spatial</code> 與 <code>sparse</code>）又能作為相依套件正常建置。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.2">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.1</span><time datetime="2026-11-22">2026-11-22</time><p>修正版本：每個套件只看得到自己的相依套件，工具鏈也隨附更新後的官方套件。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.1">發行說明</a></p></div>
<div class="rm-entry"><span class="rm-ver">0.1.0</span><time datetime="2026-11-22">2026-11-22</time><p>Nabi 的第一個版本：編譯器、<code>nabi</code> 套件工具、語言伺服器、執行環境、標準函式庫與 20 個官方套件，搭配 Nabi 自己的程式碼產生器與連結器，支援 17 個目標，並為 8 個主機提供發行壓縮檔。<a href="https://github.com/nabi-lang/nabi/releases/tag/v0.1.0">發行說明</a></p></div>
</div>

## 函式庫

<div class="lead-sm">標準函式庫維持精簡：語言支援、集合型別、文字、數值、時間、I/O、網路與 TLS。其餘功能都是各有獨立版本的官方套件，發布在 <a href="https://packages.nabi-lang.org">packages.nabi-lang.org</a> 上。官方套件隨工具鏈提供：程式碼用到某個官方套件時，第一次建置就會自動加入它，不需要 <code>nabi add</code>。</div>

<div class="rm">
<section class="rm-card done">
<header><span class="rm-ver">0.1</span><span class="rm-pill done">已發布</span></header>
<h3>官方套件</h3>
<ul>
<li>建立在 core 的 <code>Array</code> 之上的科學計算：<code>linalg</code>、<code>sparse</code>、<code>autodiff</code>、<code>signal</code>、<code>table</code>（支援 Arrow 與 Parquet）、<code>stats</code>、<code>special</code>、<code>optimize</code>、<code>interpolate</code>、<code>spatial</code>、<code>ode</code>、<code>units</code> 與 <code>plot</code></li>
<li>資料格式與 Web：<code>json</code>、<code>toml</code>、<code>csv</code>、<code>http</code> 與 <code>markdown</code>，以及用於語法標示的 <code>nabi-syntax</code></li>
<li><code>regex</code>：線性時間比對（無回溯）、Unicode 字元類別、擷取群組、迭代與取代</li>
</ul>
</section>
<section class="rm-card done">
<header><span class="rm-pill done">已發布</span></header>
<h3>常用套件</h3>
<ul>
<li><code>cli</code>：引數剖析，自動產生說明、子指令與 Shell 自動完成</li>
<li><code>log</code>：分級的結構化日誌，輸出目的地可抽換，支援環境變數篩選</li>
<li><code>compress</code>：deflate、zlib 與 gzip，支援串流處理，以及 zstd 解壓縮；zstd 壓縮隨後提供</li>
<li><code>uuid</code>：第 4、7、5 版，剖析與格式化</li>
<li><code>sqlite</code>：內建程式庫的 SQLite 繫結</li>
<li><code>yaml</code>：YAML 1.2 讀寫，支援 <code>#[derive(Yaml)]</code></li>
</ul>
</section>
</div>

壓縮檔與安裝指令碼：[下載](download.html)。
