# Nabi 0.2.21

<!-- date: 2027-01-02 -->

<div class="lead-sm">This release is about speed. Programs that decide on integers in a loop, as an emulator does, run about 2.5 times as fast as in 0.2.20, and loops over lists and sorting integers are faster too. Update with <code>nabi toolchain update</code>, or install it again from the <a href="../download.html">download page</a>.</div>

**No source changes.** Build again with `--release` and the program is faster. What a program prints, and the turn of a loop at which a check fails, stay the same.

**One large `match` in a loop.** An emulator reads an instruction, picks what to do with it and goes around again. The program below does that for a machine with seven instructions.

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

It prints `a = 55, 31 steps`. Such a `match` is now one jump through a table, arms that differ only in a constant share their code, and the loop goes from one instruction straight to the next.

We measured a larger core with 100 million instructions, on three programs: a short loop, a longer one and random instructions.

| Time                      | 0.2.20 | 0.2.21 |
| ------------------------- | -----: | -----: |
| Apple M6, program 1       | 449 ms | 158 ms |
| Apple M6, program 2       | 554 ms | 197 ms |
| Apple M6, program 3       | 554 ms | 219 ms |
| Ryzen 7 8845HS, program 1 | 692 ms | 266 ms |
| Ryzen 7 8845HS, program 2 | 726 ms | 282 ms |
| Ryzen 7 8845HS, program 3 | 733 ms | 289 ms |

**Loops over lists.** Each access `v[i]` checks its index, and `+` checks for overflow. Where a loop's bounds allow it, those checks are now made once in front of the loop. An index that is out of bounds still panics at the same turn, with the same message. Loops that read neighboring elements, or convert between integers and floats, use vector instructions.

**Sorting integers.** Lists of integers are sorted by their digits, which is faster on long lists.

**Compiling takes longer.** It uses 7% more CPU time at `-O2` and 14% more at `-O3`.

**Fixed.** Two builds of one source with different options at the same time could fail or mix their incremental files. With `-C gc-load-barrier`, which is off unless you ask for it, a value read out of an enum could keep an address the collector had moved away from. That bug is in earlier versions too, so update if you build with the option.

All changes are in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.21).
