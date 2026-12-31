# Nabi 0.2.19

<!-- date: 2026-12-31 -->

<div class="lead-sm">A file, a socket or anything else with a <code>drop</code> no longer leaks when it is taken out of a container, given to a task or never named, TLS connects to PostgreSQL 17 and older, and <code>nabi compat</code> shows what a new version of a package breaks. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

**If your program has values with a `drop`, update and build it again.** Such a value, a file or a socket for example, was not always released: not when it was taken out of a container or received from a channel, not when a new one took its place, and not when nothing named it. A task could also find that a parameter it had captured was already released. This program printed only `one left` and `end` before; now both doors that leave the list are closed:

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

The door still in the list at the end is not closed: a container does not release what is left in it. The same goes for a value given to a function value the compiler does not know, and for one given to a task that is cancelled before it starts.

**TLS with older servers.** Keys are exchanged on P-256 and P-384 too, not only X25519. PostgreSQL 17 and older need that.

**Faster async, smaller programs.** A small `http` server on Linux, built with the coming `http` 0.2.3, answers about 207,000 requests per second where it was 90,000. Native programs are about 2% smaller.

**`nabi compat`.** It compares the public API of your package with a published version and lists what breaks its users. `nabi publish` runs it too, and stops when a version that users take as an update would break them; `--allow-breaking` publishes it anyway.

**Macros.** A name in a macro or derive could be taken for a variable or loop label of the code that uses it, with a wrong result and no error. If you use macros, build again.

Some code that compiled before is now an error: using a value after it was taken out of a container and given away (E0133), and never closing one that must be closed (E0134). The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.19).
