# Nabi 0.2.17

<!-- date: 2026-12-29 -->

<div class="lead-sm"><code>nabi run --heap-profile</code> shows what uses your program's memory, tests can take parameters, 128-bit integers are here, and garbage collection pauses on large heaps are much shorter. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

**See what uses the memory.** `nabi run --heap-profile` runs your program and then prints which types held the memory when there was most of it, what kept them alive and which lines allocated them. For a server, build with `nabi build --heap-profile` and start it with `NABIR_HEAP_PROFILE=<file>`: the file is kept near the largest heap, and `nabi inspect <file>` prints it.

**Tests that take parameters.** Give a `#[test]` function a parameter such as `xs: List<i64>`, and `nabi test` runs it on 100 generated inputs. When one fails, it looks for the smallest input that fails the same way and prints it, with the seed that makes it again. `#[derive(Generate)]` does this for your own types.

**In the language.** `i128` and `u128` are the 128-bit integers. `**` works on `int`. A method that both `A` and `B` have can be called on a value of type `A | B` without a `match`.

**Shorter pauses.** With 1 GB of live objects, the longest garbage collection pause went from 79 to 12 ms, measured on an Apple silicon Mac with 12 cores. With one or two cores the gain is smaller.

We also wrote a tool that generates random programs and compares what each optimization level makes of them, and a small web service in Nabi. The bugs both of them found are fixed, among them a TLS handshake that left its socket open when it was cancelled, and a build that failed depending on the order of the dependencies in `nabi.nabion`.

If you use the LLVM code generator, install the component again: it has to be of the same version as the compiler. The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.17).
