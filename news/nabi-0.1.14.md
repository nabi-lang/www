# Nabi 0.1.14: a debugger, parallel builds, a moving collector

<!-- date: 2026-12-08 -->

<div class="lead-sm">Nabi 0.1.14 adds a debugger, builds in parallel, moves objects while programs run, speaks TLS 1.2, runs browser programs on the JS event loop, and gives the language server much more to do. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

`nabi debug` is a Debug Adapter Protocol server. It drives lldb-dap or gdb, builds the program before it launches, and stops on a panic. A panic now prints a backtrace with `at path:line` for each frame, at every opt level.

Hot reload is an option of `nabi run`: `nabi run --hot` swaps code into the running program, `nabi run --release --hot` does the same with an optimized build, and `nabi run --watch` rebuilds and restarts on each save. The `nabi dev` command is gone.

The compiler checks generic bodies and optimizes MIR on `NABI_JOBS` threads, and the output is the same at any thread count. After an edit it checks again only the generic bodies the edit touched. The optimizer gains global value numbering, heap-to-stack promotion and a new register allocator, and sums floats in vectors under `-C float-reassoc`.

The collector marks on worker threads and keeps precise stack maps, so roots can stay in registers. Behind `-C gc-load-barrier` it also moves objects out of fragmented blocks while the program runs.

`std::net::tls` speaks TLS 1.2 beside 1.3, picks a certificate by SNI and runs over any stream, with AES and SHA-256 on hardware instructions. Browser programs run on the JS event loop through `app.run()`, and call into JavaScript with `std::js::call` and `std::js::fetch`.

The language server finds references and renames across a whole package, and adds inlay hints, semantic tokens, code actions, call hierarchy and pull diagnostics. The standard library adds `fs::Watcher`, temporary files and directories, `std::terminal`, `Command::pty`, task groups, semaphores, `OnceCell` and `Lazy`, BLAKE3, Argon2id, and base32 and percent encoding.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.14).
