# Nabi 0.2.19

<!-- date: 2026-12-31 -->

<div class="lead-sm">파일이나 소켓처럼 <code>drop</code>이 있는 값을 컨테이너에서 꺼내거나 태스크에 넘기거나 이름 없이 만들었을 때 새던 문제를 고쳤고, TLS로 PostgreSQL 17 이하에 연결할 수 있으며, <code>nabi compat</code>으로 패키지의 새 버전이 무엇을 깨뜨리는지 볼 수 있습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

**`drop`이 있는 값을 쓴다면 새 버전으로 올리고 다시 빌드하세요.** 파일이나 소켓 같은 값이 해제되지 않을 때가 있었습니다. 컨테이너에서 꺼내거나 채널에서 받은 값, 새 값으로 바뀐 옛 값, 이름을 붙이지 않은 값이 그랬습니다. 태스크가 붙잡은 매개변수가 먼저 해제되어 있는 일도 있었습니다. 아래 프로그램은 전에는 `one left`와 `end`만 출력했지만, 이제 목록에서 나온 문 두 개가 모두 닫힙니다.

```nabi
struct Door { name: str }

impl Drop for Door {
    fn drop(ref self) { println(f"{self.name} closed"); }
}

fn main() {
    let doors = List::new();
    doors.push(Door { name: "front" });
    doors.push(Door { name: "back" });
    doors.pop();
    println("one left");
    doors[0] = Door { name: "new front" };
    println("end");
}
```

끝까지 목록에 남은 문은 닫히지 않습니다. 컨테이너는 안에 남은 값을 해제하지 않기 때문입니다. 컴파일러가 알 수 없는 함수 값에 넘긴 값과, 시작하기 전에 취소된 태스크에 넘긴 값도 아직 해제되지 않습니다.

**오래된 서버와의 TLS.** X25519뿐 아니라 P-256과 P-384로도 키를 교환합니다. PostgreSQL 17 이하에 필요합니다.

**더 빠른 비동기, 더 작은 프로그램.** 곧 나올 `http` 0.2.3으로 만든 Linux의 작은 서버가 초당 90,000건을 처리하던 것이 약 207,000건이 되었습니다. 네이티브 프로그램은 약 2% 작아졌습니다.

**`nabi compat`.** 패키지의 공개 API를 이미 공개한 버전과 비교해, 쓰는 쪽에서 깨지는 것을 보여 줍니다. `nabi publish`도 이 검사를 하고, 업데이트로 받게 될 버전이 사용자의 코드를 깨뜨리면 멈춥니다. 그래도 공개하려면 `--allow-breaking`을 붙이세요.

**매크로.** 매크로나 derive 안의 이름이 그것을 쓰는 코드의 변수나 반복문 라벨로 잘못 이어져, 오류 없이 틀린 결과가 나올 수 있었습니다. 매크로를 쓴다면 다시 빌드하세요.

컴파일되던 코드 가운데 이제 오류가 나는 것이 있습니다. 컨테이너에서 꺼낸 값을 다른 곳에 넘긴 뒤 다시 쓰면 E0133, 닫아야 하는 값을 닫지 않으면 E0134입니다. 전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.19)에 있습니다.
