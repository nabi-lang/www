# Nabi 0.2.13

<!-- date: 2026-12-26 -->

<div class="lead-sm">Android phones and tablets, iPhones and iPads are now supported targets, tested on real devices. Update with <code>nabi toolchain update</code>, or install again from the <a href="../download.html">download page</a>.</div>

A patch release of the 0.2 series that adds two targets, so Nabi code now runs in apps on phones and tablets.

- `nabi build --target aarch64-linux-android` builds programs and shared libraries for arm64 devices with Android 10 (API level 29) or later. It needs the Android NDK. See [chapter 30](docs:learn/30-android.html).
- `nabi build --target aarch64-apple-ios` builds a static library for iPhones and iPads with iOS 13.4 or later, or an XCFramework that Swift calls. It needs a Mac with Xcode. See [chapter 28](docs:learn/28-ios.html).

Before this release the test corpus ran on real phones at `-O0` and `-O2`, with no failures: about 1,840 programs on Android and 1,780 on an iPhone with iOS 18. A few that an app is not allowed to run, such as those that start other programs, are skipped. The whole corpus has not run on iOS 26 or on an iPad yet, and backtraces are not tested on iOS devices.

Running on the iPhone found two bugs, both fixed here:

- TLS clients did not work on iOS, because the system does not list its root certificates to an app. They now ask the system about each server's certificates.
- A program could hang at exit when C called Nabi code after `main` had returned, as an `atexit` callback does.

Linking a Nabi library with Xcode no longer prints a warning for each object in it, and reading deeply nested NABION takes less stack.

The full list of changes is in the [release notes](https://github.com/nabi-lang/nabi/releases/tag/v0.2.13).
