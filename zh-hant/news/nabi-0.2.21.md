# Nabi 0.2.21

<!-- date: 2027-01-02 -->

<div class="lead-sm">這個版本的重點是速度。像模擬器那樣在迴圈中依整數選擇操作的程式，速度約為 0.2.20 的 2.5 倍；走訪列表的迴圈和整數排序也更快了。用 <code>nabi toolchain update</code> 更新，或從<a href="../download.html">下載頁面</a>重新安裝。</div>

**不需要修改原始碼。** 用 `--release` 重新建置就會變快。程式的輸出，以及迴圈中檢查失敗的那一輪，都和以前一樣。

**迴圈中的大型 `match`。** 模擬器讀取一條指令，選擇要做的事，然後回到開頭。下面的程式就這樣執行一台有七條指令的機器。

```nabi
struct Cpu { a: u8; b: u8; pc: usize; steps: u64; }

fn run(ref cpu: Cpu, code: List<u8>) {
    loop {
        let op = code[cpu.pc];
        cpu.pc += 1;
        cpu.steps += 1;
        match op {
            0x00 => return,
            0x04 => cpu.b = cpu.b.wrapping_add(1),
            0x05 => cpu.b = cpu.b.wrapping_sub(1),
            0x3c => cpu.a = cpu.a.wrapping_add(1),
            0x78 => cpu.a = cpu.b,
            0x80 => cpu.a = cpu.a.wrapping_add(cpu.b),
            0x20 => {
                let to = code[cpu.pc] as usize;
                cpu.pc = if cpu.b != 0 { to } else { cpu.pc + 1 };
            },
            _ => panic(f"no instruction {op:#04x}"),
        }
    }
}

fn main() {
    let cpu = Cpu { a: 0, b: 10, pc: 0, steps: 0 };
    run(ref cpu, [0x80u8, 0x05, 0x20, 0, 0x00].to_list());
    println(f"a = {cpu.a}, {cpu.steps} steps");
}
```

輸出是 `a = 55, 31 steps`。現在這樣的 `match` 透過一張表一次跳躍，只有常數不同的分支共用程式碼，一條指令結束後直接進入下一條。

我們用一個更大的模擬器核心執行一億條指令來測量。程式有三個：短迴圈、較長的迴圈和隨機指令。

| 時間                   | 0.2.20 | 0.2.21 |
| ---------------------- | -----: | -----: |
| Apple M6, 程式 1       | 449 ms | 158 ms |
| Apple M6, 程式 2       | 554 ms | 197 ms |
| Apple M6, 程式 3       | 554 ms | 219 ms |
| Ryzen 7 8845HS, 程式 1 | 692 ms | 266 ms |
| Ryzen 7 8845HS, 程式 2 | 726 ms | 282 ms |
| Ryzen 7 8845HS, 程式 3 | 733 ms | 289 ms |

**走訪列表的迴圈。** `v[i]` 每次都檢查索引，`+` 每次都檢查溢位。如果迴圈的範圍允許，這些檢查現在只在迴圈前做一次。超出範圍的索引仍然在同一輪以同樣的訊息 panic。讀取相鄰元素的迴圈，以及在整數和浮點數之間轉換的迴圈，會使用向量指令。

**整數排序。** 整數列表按數位排序，長列表會更快。

**編譯時間變長。** CPU 時間在 `-O2` 下多 7%，在 `-O3` 下多 14%。

**修正。** 用不同選項同時建置同一份原始碼時，可能失敗或弄混增量建置檔案。使用需要手動開啟的 `-C gc-load-barrier` 建置時，從列舉中讀出的值可能仍是回收器移動物件之前的位址。更早的版本也有這個問題，如果你使用這個選項，請更新。

全部變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.21)。
