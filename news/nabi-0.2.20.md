# Nabi 0.2.20

<!-- date: 2027-01-01 -->

<div class="lead-sm">Bits are part of the language now, in patterns and in struct fields. Large values passed as <code>ref</code> are changed in place, tuples can have any length, and associated types take parameters. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

**Two wrong results are fixed, so update and build again.** In `f(n, bump(ref n), n)` the first argument got the value from after `bump`; arguments are now read in the order written. And in `a[f()][i] = v`, `f` ran twice.

**Bits.** Machine code, file formats and hardware registers pack several values into one integer. A pattern can now take them apart: `0` and `1` must match, and each letter names the bits it covers. A struct can do the same with its fields:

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

It prints `ld r0, r1`, `halt`, `alu 2, r0` and `true VBlank 129`. A value that does not fit its field is an error when the compiler knows it, and a panic otherwise. Optimized, this costs the same as shifts and masks written by hand. Integers also have `bit`, `with_bits`, `carrying_add` and more.

**Large values stay where they are.** A value over 256 bytes is passed by its address. A `ref self` method on a struct with a 64 KB array changes that array in place, where it used to copy the whole struct. A large local variable of an `async` function is still copied.

**Tuples of any length.** `(H, ..T)` is a tuple with a first element and any rest, and `fn(..T) -> R` is a function with any parameters. One impl can now cover every tuple, and tuples of more than 12 elements can be printed and compared.

**Associated types with parameters.** A trait can declare `type Of<T>;`, and generic code can use it as `F::Of<i32>`.

**`match` on integers.** When literals and ranges leave no gap, no `_` is needed. When they do leave one, the error names it, such as `21..=29`.

**Values with a `drop`.** They are also released when they were given to a function value that does not keep them, or to a task cancelled before it starts. 0.2.19 still leaked these.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.20).
