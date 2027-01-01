# Nabi 0.2.20

<!-- date: 2027-01-01 -->

<div class="lead-sm">現在可以在模式和結構欄位中直接處理位元。用 <code>ref</code> 傳遞的大型值會就地修改，元組可以是任意長度，關聯型別可以帶參數。用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

**修正了兩處會得到錯誤結果的問題，請升級並重新建置。** 在 `f(n, bump(ref n), n)` 中，第一個引數得到的是 `bump` 修改之後的值；現在引數依書寫順序讀取。在 `a[f()][i] = v` 中，`f` 會執行兩次。

**位元。** 機器碼、檔案格式和硬體暫存器常把多個值放進一個整數。現在可以用模式把它們拆開：`0` 和 `1` 必須相符，字母則為所在的位元命名。結構的欄位也可以這樣寫：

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

輸出是 `ld r0, r1`、`halt`、`alu 2, r0` 和 `true VBlank 129`。放不進欄位的值，編譯器能確定時會報錯，否則在執行時 panic。最佳化後，成本與手寫位移和遮罩相同。整數還新增了 `bit`、`with_bits`、`carrying_add` 等方法。

**大型值不再複製。** 超過 256 位元組的值以位址傳遞。對於含有 64 KB 陣列的結構，`ref self` 方法以前會複製整個結構，現在直接就地修改陣列。`async` 函式中的大型區域變數目前仍會複製。

**任意長度的元組。** `(H, ..T)` 是由第一個元素和其餘元素組成的元組，`fn(..T) -> R` 是參數個數任意的函式。現在一個 impl 就能涵蓋所有元組，超過 12 個元素的元組也可以列印和比較。

**帶參數的關聯型別。** trait 可以宣告 `type Of<T>;`，泛型程式碼用 `F::Of<i32>` 來使用它。

**整數的 `match`。** 字面值和範圍沒有空缺時，不需要寫 `_`。有空缺時，錯誤會指出缺少的部分，例如 `21..=29`。

**帶有 `drop` 的值。** 交給函式值而函式沒有保留的值，以及交給在啟動前就被取消的任務的值，現在也會釋放。0.2.19 中這些值仍會洩漏。

完整變更請見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.20)。
