# Nabi 0.2.10

<!-- date: 2026-12-24 -->

<div class="lead-sm">可以在同一個程式中混用 Nabi 自己的程式碼產生器與 LLVM，測試兩者能否協同運作。 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

0.2 系列的小型修補版本，為選用的 LLVM 程式碼產生器新增了一個測試用選項。現有程式的建置方式不變。

- `-C codegen-backend-mix=llvm` 以 LLVM 編譯程式中大約一半的程式碼產生單元，其餘由 Nabi 自己的程式碼產生器編譯，再連結成一個程式。如此一來，函式呼叫、堆疊回溯與垃圾回收都會跨越兩種程式碼產生器的程式碼，而僅用 `nabi test --cross-check=llvm` 測不到這些情況。`nabi test` 也接受此選項，`-vv` 會顯示由 LLVM 編譯的單元。使用前需先安裝元件：`nabi component add codegen-llvm`。

完整的變更清單見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.10)。
