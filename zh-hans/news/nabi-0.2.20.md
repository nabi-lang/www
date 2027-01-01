# Nabi 0.2.20

<!-- date: 2027-01-01 -->

<div class="lead-sm">现在可以在模式和结构体字段中直接处理位。用 <code>ref</code> 传递的大型值会就地修改，元组可以是任意长度，关联类型可以带参数。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

**修复了两处会得到错误结果的问题，请升级并重新构建。** 在 `f(n, bump(ref n), n)` 中，第一个参数得到的是 `bump` 修改之后的值；现在参数按书写顺序读取。在 `a[f()][i] = v` 中，`f` 会运行两次。

**位。** 机器码、文件格式和硬件寄存器常把多个值放进一个整数。现在可以用模式把它们拆开：`0` 和 `1` 必须匹配，字母则为所在的位命名。结构体的字段也可以这样写：

```nabi
#[derive(Debug)]
enum Mode { HBlank = 0, VBlank = 1, Oam = 2, Draw = 3 }

#[repr(u8)]
struct Lcd {
    #[bits(7)] on: bool;
    #[bits(3..6)] lines: u8;
    #[bits(0..2)] mode: Mode;
}

fn decode(op: u8) -> str {
    match op {
        0b01_110_110 => "halt",
        0b01_ddd_sss => f"ld r{d}, r{s}",
        0b10_ooo_sss => f"alu {o}, r{s}",
        _ => "other",
    }
}

fn main() {
    println(decode(0x41));
    println(decode(0x76));
    println(decode(0x90));

    let lcd = Lcd::from_bits(0x83);
    lcd.mode = Mode::VBlank;
    println(f"{lcd.on} {lcd.mode:?} {lcd.to_bits()}");
}
```

输出是 `ld r0, r1`、`halt`、`alu 2, r0` 和 `true VBlank 129`。放不进字段的值，编译器能确定时会报错，否则在运行时 panic。优化后，开销与手写移位和掩码相同。整数还新增了 `bit`、`with_bits`、`carrying_add` 等方法。

**大型值不再复制。** 超过 256 字节的值按地址传递。对于含有 64 KB 数组的结构体，`ref self` 方法以前会复制整个结构体，现在直接就地修改数组。`async` 函数中的大型局部变量目前仍会复制。

**任意长度的元组。** `(H, ..T)` 是由第一个元素和其余元素组成的元组，`fn(..T) -> R` 是参数个数任意的函数。现在一个 impl 就能覆盖所有元组，超过 12 个元素的元组也可以打印和比较。

**带参数的关联类型。** trait 可以声明 `type Of<T>;`，泛型代码用 `F::Of<i32>` 来使用它。

**整数的 `match`。** 字面量和范围没有空缺时，不需要写 `_`。有空缺时，错误会指出缺少的部分，例如 `21..=29`。

**带有 `drop` 的值。** 交给函数值而函数没有保留的值，以及交给在启动前就被取消的任务的值，现在也会释放。0.2.19 中这些值仍会泄漏。

完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.20)。
