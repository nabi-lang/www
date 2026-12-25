# Nabi 0.2.11

<!-- date: 2026-12-25 -->

<div class="lead-sm">NABION for large and untrusted data: streaming and async reading and writing, much less memory, and field renames in derive. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series about `std::nabion`, the library that reads and writes NABION.

- `nabion::Reader` and `nabion::Writer` work on a document a part at a time, so memory follows the largest part instead of the whole file: in our test, a 157 MB file of a million rows was read in 44 MB of memory, where reading it whole took 3.1 GB. Their `_async` methods do the same over async streams.
- `#[derive(Nabion)]` takes options on fields: `#[nabion(rename = "x")]` writes and reads another name, `alias = "x"` also accepts an old one, `skip` leaves the field out, and `omit_none` does not write a field that is `none`.
- Reading a whole document takes about a third of the memory it did. Documents from people you do not trust are safer to read, too: deep nesting, which could crash a program, is now an error.

Two things to know when updating. Values may nest at most 256 deep, both read and written. And a key in a derive attribute that the derive does not read in that place, such as a field's option on the type, is now a compile error instead of being ignored.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.11).
