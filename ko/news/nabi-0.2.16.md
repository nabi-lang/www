# Nabi 0.2.16

<!-- date: 2026-12-27 -->

<div class="lead-sm">A loop that could run once too often in an optimized build is fixed, and sorting, dict counting, text operations and <code>nabi check</code> are several times faster. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- **Wrong results fixed; rebuild release programs.** In every version since 0.1.0, a `loop` or `while true` that adds one to its counter and then tests it with `>=`, as in `loop { i += 1; if i >= n { break; } }`, could run one round too many at `-O1` and above, with no error. `for` loops, `while i < n` and `-O0` builds were right (#452)
- Sorting a list of integers is about six times faster, a matrix product up to four times, and counting words in a dict about twice (#451, #453)
- The first `nabi check` of a package that computes tables at compile time takes 0.7 s instead of 7.7 in our largest case, and checking an unchanged package takes 0.06 s instead of 0.74 (#450)

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.16)에 있습니다.
