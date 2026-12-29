# Nabi 0.2.18

<!-- date: 2026-12-30 -->

<div class="lead-sm">長連線上的伺服器不再越來越慢、越占越多記憶體，Windows 上非同步 socket 卡住的問題已修正，<code>int</code> 可用於 <code>match</code>、<code>for</code> 與常數。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

**如果你在執行伺服器，請升級並重新建置。** 反覆等待通道或帶時限等待的任務，會把每次等待留下的東西一直保留到任務結束。`http` 伺服器的連線正是這樣的任務：同一連線上的請求越多，回應越慢，占用的記憶體也越多。這個問題已經修正。Linux 上的一個小型伺服器在 64 條連線下每秒可處理約 67,000 個請求，先前是 14,000 個，記憶體只用五分之一。

**在 Windows 上也請升級。** 即使資料已經到達，socket 的非同步讀寫仍可能永遠等待。不停來回收發資料的程式最容易遇到。

**日常程式碼中的 `int`。** `match` 可以對 `int` 以及 `i128`、`u128` 使用字面值與範圍。`for` 可以走訪 `int` 的範圍，常數可以是任意大小，而 `let total = 0;` 在後面當作 `int` 使用時就是 `int`。

```nabi
fn size(n: int) -> str {
    match n {
        ..0 => "negative",
        0..=9 => "one digit",
        10.. => "more",
    }
}

const HUGE: int = 1 << 100;

fn main() {
    let total = 0;
    for i in 0..HUGE {
        if i == 5 { break; }
        total += i;
    }
    println(f"{size(-3)}, {size(7)}, {size(HUGE)}, {total}");
}
```

**巨集。** 巨集或 derive 內部的名稱可能與使用它的程式碼中的名稱混在一起，結果出錯卻沒有任何錯誤訊息。如果你撰寫含有閉包的巨集，請重新建置。

**名稱寫錯的 `#[cfg]`。** `#[cfg(target_os = "darwin")]` 與 `#[cfg(unix)]` 過去會悄悄地為假。現在它們會給出警告，並說明應該怎麼寫。

有一處改動可能使原有程式碼無法編譯：`impl` 中沒有寫 `pub` 的常數，不能再從其他模組讀取。完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.18)。
