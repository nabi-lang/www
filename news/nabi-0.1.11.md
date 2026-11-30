# Nabi 0.1.11: pink output, csh, HTTPS only

<!-- date: 2026-11-30 -->

<div class="lead-sm">Nabi 0.1.11 prints its status in the logo's pink, installs for csh and tcsh, and downloads over HTTPS with TLS 1.2 only. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

`Compiling`, `Finished` and the installer's own status words are now pink instead of sky blue. The installer writes `~/.nabi/env.csh` and sets up `~/.tcshrc` or `~/.cshrc`. Every download, by the installer and by `nabi toolchain`, goes over HTTPS with TLS 1.2 or newer, and the install command shows it: `curl --proto '=https' --tlsv1.2 -sSf https://nabi.sh | sh`.

Where GitHub is slow or blocked, install from the mirror with `NABI_DIST=https://dist.nabi-lang.org`: the toolchain now remembers it for later updates and reads the package index from its mirror too.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.1.11).
