# Nabi 0.2.7

<!-- date: 2026-12-21 -->

<div class="lead-sm">64 位元 RISC-V、POWER 與 IBM Z Linux 成為受支援的目標，在 qemu 下測試。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

這是 0.2 系列的修補版本，擴大了受支援目標的範圍。現有程式照常建置。

- `riscv64gc-unknown-linux-gnu`、`powerpc64le-unknown-linux-gnu` 與 `s390x-unknown-linux-gnu` 現在不需維護者開關即可直接用於 `--target`，每個發行封存檔都附帶它們的執行環境。
- 它們在 qemu 下測試：完整的測試語料每晚以 `-O0` 與 `-O2` 執行。它們尚未在真實硬體上執行過，因此為它們建置時會印出一行提示說明這一點。歡迎提供真實機器上的測試結果。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.7)。
