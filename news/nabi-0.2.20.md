# Nabi 0.2.20

<!-- date: 2027-01-01 -->

<div class="lead-sm">Bits are part of the language, in patterns (<code>0b01_ddd_sss</code>) and in struct fields (<code>#[bits(0..2)]</code>), large values passed as <code>ref</code> are changed in place, tuples can have any length, associated types take parameters, and a <code>match</code> on integers needs no <code>_</code> when its ranges leave no gap. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- **Arguments are read in the order written: update.** `f(n, bump(ref n), n)` passed the changed `n` both times, and an index inside an assignment's target, `a[f()][i] = v`, ran `f` twice (#490, #482)
- Bit patterns: `0b01_ddd_sss` matches the fixed bits and binds `d` and `s` (#491)
- Fields of bits: `#[bits(0..2)] mode: Mode` in a struct with an unsigned `#[repr]`, with `to_bits` and `from_bits` (#493)
- A value over 256 bytes is passed by address, so a `ref` parameter or `ref self` on a struct with large arrays copies nothing (#482)
- Tuples of any length: `(H, ..T)`, `fn(..T) -> R`, and the bound `Tuple` (#492)
- Associated types with parameters: `type Of<T>;` (#488)
- Literals and ranges that leave no gap make a `match` on an integer or `char` exhaustive (#483)
- Single bits, carries and mixed signs on the fixed-width integers (#484)
- A value with a `drop` is also released when a function value does not keep it, or when its task is cancelled before it starts (#487)
- A large local variable of an `async` function is still copied when it is passed on

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.20).
