# Nabi 0.1.13: a sturdier REPL, plainer errors

<!-- date: 2026-12-04 -->

<div class="lead-sm">Nabi 0.1.13 fixes REPL sessions that broke on package types, says why a cell crashed, and drops the errors that special-cased other languages. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

The REPL now keeps a value whose type lives in a package's private module by its public path, so a session that computes `10g + 10.2kg` keeps working in the cells after it. Package functions that take `any Trait`, such as `sparse::cg`, run in a cell, and a comment after a statement's `;` is no longer a parse error. A method chain split over lines that start with `.` is one cell in piped input, `:load` and Jupyter.

A cell that crashes now says how (a signal or an exception, with the address) and in which function, methods named as `Type::method`. A value that is an iterator says so and how to see its items, and a value without `Debug` says how to show it.

Errors state Nabi's own rules and nothing else. Forms from other languages, such as `let mut`, `++`, `null` or `Vec`, are ordinary errors now, and E0012 is no longer reported. Method-call errors number arguments from the first one after the receiver.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.13).
