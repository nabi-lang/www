# Nabi 0.2.13

<!-- date: 2026-12-26 -->

<div class="lead-sm">Android 휴대폰과 태블릿, iPhone과 iPad를 이제 정식 지원하며, 실제 기기에서 테스트했습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

타깃 둘을 더한 0.2 시리즈의 패치 릴리스입니다. 이제 휴대폰과 태블릿의 앱에서도 Nabi 코드가 돕니다.

- `nabi build --target aarch64-linux-android`는 Android 10(API 레벨 29) 이상의 arm64 기기용 프로그램과 공유 라이브러리를 빌드합니다. Android NDK가 필요합니다. [30장](docs:learn/30-android.html)을 보세요.
- `nabi build --target aarch64-apple-ios`는 iOS 13.4 이상의 iPhone과 iPad용 정적 라이브러리나, Swift에서 부르는 XCFramework를 빌드합니다. Xcode가 있는 Mac이 필요합니다. [28장](docs:learn/28-ios.html)을 보세요.

이번 릴리스 전에 테스트 코퍼스를 실제 휴대폰에서 `-O0`과 `-O2`로 돌렸고 실패는 없었습니다. Android에서 약 1,840개, iOS 18 iPhone에서 약 1,780개 프로그램입니다. 다른 프로그램을 시작하는 것처럼 앱에서 허용되지 않는 몇 개는 건너뛰었습니다. iOS 26과 iPad에서는 아직 코퍼스 전체를 돌리지 않았고, iOS 기기에서 백트레이스는 테스트하지 않았습니다.

iPhone에서 돌리면서 버그 두 개를 찾아 고쳤습니다.

- iOS에서 TLS 클라이언트가 동작하지 않았습니다. 시스템이 앱에 루트 인증서 목록을 주지 않기 때문입니다. 이제 서버의 인증서마다 시스템에 신뢰 여부를 묻습니다.
- `atexit` 콜백처럼 `main`이 끝난 뒤 C가 Nabi 코드를 부르면 프로그램이 종료되지 않고 멈출 수 있었습니다.

Xcode로 Nabi 라이브러리를 링크할 때 오브젝트마다 나오던 경고가 사라졌고, 깊게 중첩된 NABION을 읽을 때 스택을 덜 씁니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.13)에 있습니다.
