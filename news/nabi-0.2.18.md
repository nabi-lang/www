# Nabi 0.2.18

<!-- date: 2026-12-30 -->

<div class="lead-sm">Servers on long connections no longer slow down and fill the memory, a hang of async sockets on Windows is gone, and <code>int</code> works in <code>match</code>, <code>for</code> and constants. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

**If you run a server, update and build it again.** A task that waits on channels or with time limits again and again kept something of every wait until it ended. The connection of an `http` server is such a task: the more requests came over one connection, the slower it answered and the more memory it held. That is fixed. A small server on Linux now answers about 67,000 requests per second over 64 connections, where it was 14,000, in a fifth of the memory.

**On Windows, update as well.** An async read or write of a socket could wait forever although its data had arrived. It showed up most in programs that send back and forth without a pause.

**`int` in everyday code.** `match` takes literals and ranges on `int`, and on `i128` and `u128`. A `for` loop runs over a range of `int`, a constant may be of any size, and `let total = 0;` becomes an `int` when a later line uses it as one.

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

**Macros.** A name inside a macro or derive could mix with one of the code that used it, and the result was wrong without an error. If you write macros with closures in them, build again.

**`#[cfg]` with a wrong name.** `#[cfg(target_os = "darwin")]` and `#[cfg(unix)]` were silently false. They are warnings now that say what to write.

One change can stop code from compiling: a constant in an `impl` without `pub` can no longer be read from another module. The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.18).
