# Nabi 0.2.21

<!-- date: 2027-01-02 -->

<div class="lead-sm">这个版本的重点是速度。像模拟器那样在循环中根据整数选择操作的程序，速度约为 0.2.20 的 2.5 倍；遍历列表的循环和整数排序也更快了。用 <code>nabi toolchain update</code> 更新，或从<a href="../download.html">下载页面</a>重新安装。</div>

**不需要修改源代码。** 用 `--release` 重新构建就会变快。程序的输出，以及循环中检查失败的那一轮，都和以前一样。

**循环中的大型 `match`。** 模拟器读取一条指令，选择要做的事，然后回到开头。下面的程序就这样运行一台有七条指令的机器。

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

输出是 `a = 55, 31 steps`。现在这样的 `match` 通过一张表一次跳转，只有常量不同的分支共用代码，一条指令结束后直接进入下一条。

我们用一个更大的模拟器核心执行一亿条指令来测量。程序有三个：短循环、较长的循环和随机指令。

| 时间                   | 0.2.20 | 0.2.21 |
| ---------------------- | -----: | -----: |
| Apple M6, 程序 1       | 449 ms | 158 ms |
| Apple M6, 程序 2       | 554 ms | 197 ms |
| Apple M6, 程序 3       | 554 ms | 219 ms |
| Ryzen 7 8845HS, 程序 1 | 692 ms | 266 ms |
| Ryzen 7 8845HS, 程序 2 | 726 ms | 282 ms |
| Ryzen 7 8845HS, 程序 3 | 733 ms | 289 ms |

**遍历列表的循环。** `v[i]` 每次都检查索引，`+` 每次都检查溢出。如果循环的范围允许，这些检查现在只在循环前做一次。越界的索引仍然在同一轮以同样的消息 panic。读取相邻元素的循环，以及在整数和浮点数之间转换的循环，会使用向量指令。

**整数排序。** 整数列表按数位排序，长列表会更快。

**编译时间变长。** CPU 时间在 `-O2` 下多 7%，在 `-O3` 下多 14%。

**修复。** 用不同选项同时构建同一份源代码时，可能失败或弄混增量构建文件。使用需要手动开启的 `-C gc-load-barrier` 构建时，从枚举中读出的值可能仍是回收器移动对象之前的地址。更早的版本也有这个问题，如果你使用这个选项，请更新。

全部变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.21)。
