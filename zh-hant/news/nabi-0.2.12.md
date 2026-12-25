# Nabi 0.2.12

<!-- date: 2026-12-25 -->

<div class="lead-sm">64 位元 RISC-V Linux 現在每晚都在實體硬體上測試，而不再只在 qemu 下測試。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的一個小型修補版本，只涉及一個目標：`riscv64gc-unknown-linux-gnu`。

- 測試語料、C ABI 測試與外掛測試現在每晚都在實體的 riscv64 機器上以 `-O0` 與 `-O2` 執行。在此之前它們只在 qemu 下執行。在硬體上的首次完整執行全部通過，編譯器不需任何修改。
- 為 riscv64 建置時，不再提示只在 qemu 下測試過。ppc64le 與 s390x 在實體機器上執行之前，仍會顯示該提示。

這些機器由 [RISE](https://riseproject.dev) 提供，它為開源專案免費提供 riscv64 執行器。其 CPU 沒有標準向量擴充，因此尚未涵蓋具有該擴充的晶片。

語言、標準函式庫與工具沒有其他變更。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.12)。
