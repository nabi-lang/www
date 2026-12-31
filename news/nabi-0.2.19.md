# Nabi 0.2.19

<!-- date: 2026-12-31 -->

<div class="lead-sm">A value with a <code>drop</code> that is taken out of a container, given to a task or never named is released where its owner leaves, TLS connects to PostgreSQL 17 and older, async code is faster, and <code>nabi compat</code> shows what a new version of a package breaks. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose, then drop this comment. -->

- **Programs with `drop`: update.** Files, sockets and other values with a `drop` could leak when they were taken out of a container, given to a task, replaced or never named, and a task could find a parameter it captured already released (#477)
- Code that uses a value after it was taken out of a container and given away, or never closes one that must be closed, compiled before and is now an error (E0133, E0134) (#477)
- TLS exchanges keys on P-256 and P-384 too, which PostgreSQL 17 and older need (#473)
- Async code runs faster, and native code is smaller (#475)
- `nabi compat` lists what the public API breaks for users of a published version, and `nabi publish` stops on such a change in a compatible version (#475)
- Names in a macro or derive template no longer mix with the caller's variables and labels (#474)
- Values left in a container are still not released, nor are ones given to a function value the compiler does not know, or to a task cancelled before it starts (#477)

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.19).
