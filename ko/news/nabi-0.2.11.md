# Nabi 0.2.11

<!-- date: 2026-12-25 -->

<div class="lead-sm">NABION for large and untrusted data: streaming and async reading and writing, much less memory, and field renames in derive. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabion::Reader` and `nabion::Writer` read and write a document a part at a time, from blocking or async streams: a 157 MB file of a million rows is read in 44 MB of memory (#425, #426)
- `#[nabion(rename = "x")]`, `alias = "x"`, `skip` and `omit_none` say how `#[derive(Nabion)]` names, leaves out and accepts fields (#427)
- `std::nabion` reads a document in about a third of the memory, and a hostile one is an error, not a crash: values nest at most 256 deep, both read and written (#423, #424, #425)

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.11)에 있습니다.
