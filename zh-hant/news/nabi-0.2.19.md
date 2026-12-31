# Nabi 0.2.19

<!-- date: 2026-12-31 -->

<div class="lead-sm">檔案、socket 等帶有 <code>drop</code> 的值，從容器中取出、交給任務或沒有命名時不再洩漏；TLS 可以連線 PostgreSQL 17 及更早版本；<code>nabi compat</code> 能列出套件的新版本會破壞什麼。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

**如果你的程式裡有帶 `drop` 的值，請升級並重新建置。** 檔案、socket 這樣的值有時沒有被釋放：從容器中取出或從通道收到的值、被新值取代的舊值，以及沒有命名的值。任務捕獲的參數也可能已經提前被釋放。下面的程式以前只輸出 `one left` 和 `end`，現在離開串列的兩扇門都會關上：

```nabi
struct Door { name: str }

impl Drop for Door {
    fn drop(ref self) { println(f"{self.name} closed"); }
}

fn main() {
    let doors = List::new();
    doors.push(Door { name: "front" });
    doors.push(Door { name: "back" });
    doors.pop();
    println("one left");
    doors[0] = Door { name: "new front" };
    println("end");
}
```

最後仍留在串列裡的那扇門不會關上，因為容器不會釋放留在其中的值。交給編譯器無法確定的函式值的值，以及交給在啟動前就被取消的任務的值，目前也不會釋放。

**與舊伺服器的 TLS。** 除 X25519 外，也可以用 P-256 和 P-384 交換金鑰。PostgreSQL 17 及更早版本需要它。

**非同步更快，程式更小。** 用即將發布的 `http` 0.2.3 建置的 Linux 小型伺服器，每秒處理的請求從 90,000 個增加到約 207,000 個。原生程式小了約 2%。

**`nabi compat`。** 它把套件的公開 API 與已發布的版本比較，列出會破壞使用者程式碼的改動。`nabi publish` 也會做這項檢查，如果使用者會當作更新取得的版本將破壞他們的程式碼，就會停下；加上 `--allow-breaking` 仍可發布。

**巨集。** 巨集或 derive 中的名稱可能被當成使用處的變數或迴圈標籤，不報錯卻得到錯誤的結果。如果你使用巨集，請重新建置。

有些以前能編譯的程式碼現在會報錯：從容器中取出的值交給別處之後再使用（E0133），以及沒有關閉必須關閉的值（E0134）。完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.19)。
