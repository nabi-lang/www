# Nabi 0.1.11：粉紅色輸出、csh、僅限 HTTPS

<!-- date: 2026-11-30 -->

<div class="lead-sm">Nabi 0.1.11 以標誌的粉紅色顯示狀態，支援在 csh 與 tcsh 中安裝，並且只透過 HTTPS 與 TLS 1.2 下載。以 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

`Compiling`、`Finished` 與安裝指令碼的狀態詞由天藍色改為粉紅色。安裝指令碼會寫入 `~/.nabi/env.csh` 並設定 `~/.tcshrc` 或 `~/.cshrc`。安裝指令碼與 `nabi toolchain` 的所有下載都只走 HTTPS（TLS 1.2 或更新），安裝指令也隨之改為：`curl --proto '=https' --tlsv1.2 -sSf https://nabi.sh | sh`。

在 GitHub 較慢或無法連線的地方，用 `NABI_DIST=https://dist.nabi-lang.org` 從鏡像安裝：工具鏈現在會記住它用於之後的更新，並從鏡像讀取套件索引。

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.1.11)。
