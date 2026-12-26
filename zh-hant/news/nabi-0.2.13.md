# Nabi 0.2.13

<!-- date: 2026-12-26 -->

<div class="lead-sm">Android phones and tablets and iPhones and iPads are supported targets, tested on real devices. 用 <code>nabi toolchain update</code> 升級，或從<a href="../download.html">下載頁</a>重新安裝。</div>

<!-- A draft from the CHANGELOG: title the post after the version,
     write the Highlights as prose in this language, then drop this comment. -->

- `nabi build --target aarch64-linux-android` builds programs and shared libraries for Android 10 and later; before a release the test corpus runs on phones (#434)
- `nabi build --target aarch64-apple-ios` builds for iOS 13.4 and later: a static library, or an XCFramework that Swift calls, tested on an iPhone; the macOS archive ships the runtime (#437)
- A program no longer hangs at exit when C calls Nabi code after `main` returned (#436)

完整變更見[發行說明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.13)。
