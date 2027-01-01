# Nabi 0.2.20

<!-- date: 2027-01-01 -->

<div class="lead-sm">이제 패턴과 구조체 필드에서 비트를 바로 다룰 수 있습니다. <code>ref</code>로 넘긴 큰 값은 그 자리에서 바뀌고, 튜플은 길이 제한 없이 다룰 수 있으며, 연관 타입에 매개변수를 쓸 수 있습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

**결과가 틀리던 문제 두 가지를 고쳤으니, 새 버전으로 올리고 다시 빌드하세요.** `f(n, bump(ref n), n)`에서 첫 번째 인자에 `bump`가 바꾼 뒤의 값이 들어갔습니다. 이제 인자는 적힌 순서대로 읽습니다. `a[f()][i] = v`에서는 `f`가 두 번 실행되었습니다.

**비트.** 기계어, 파일 형식, 하드웨어 레지스터는 정수 하나에 여러 값을 담습니다. 이제 패턴으로 이 값을 나눌 수 있습니다. `0`과 `1`은 그대로 맞아야 하고, 글자는 그 자리의 비트에 이름을 붙입니다. 구조체 필드도 같은 방식으로 쓸 수 있습니다.

```nabi
#[derive(Debug)]
enum Mode { HBlank = 0, VBlank = 1, Oam = 2, Draw = 3 }

#[repr(u8)]
struct Lcd {
    #[bits(7)] on: bool;
    #[bits(3..6)] lines: u8;
    #[bits(0..2)] mode: Mode;
}

fn decode(op: u8) -> str {
    match op {
        0b01_110_110 => "halt",
        0b01_ddd_sss => f"ld r{d}, r{s}",
        0b10_ooo_sss => f"alu {o}, r{s}",
        _ => "other",
    }
}

fn main() {
    println(decode(0x41));
    println(decode(0x76));
    println(decode(0x90));

    let lcd = Lcd::from_bits(0x83);
    lcd.mode = Mode::VBlank;
    println(f"{lcd.on} {lcd.mode:?} {lcd.to_bits()}");
}
```

출력은 `ld r0, r1`, `halt`, `alu 2, r0`, `true VBlank 129`입니다. 필드에 들어가지 않는 값은 컴파일러가 알 수 있으면 오류이고, 아니면 실행 중에 패닉이 납니다. 최적화하면 시프트와 마스크를 직접 쓴 것과 비용이 같습니다. 정수에는 `bit`, `with_bits`, `carrying_add` 같은 메서드도 생겼습니다.

**큰 값을 복사하지 않습니다.** 256바이트가 넘는 값은 주소로 넘깁니다. 64KB 배열을 가진 구조체의 `ref self` 메서드는 전에는 구조체 전체를 복사했지만, 이제 배열을 그 자리에서 바꿉니다. `async` 함수의 큰 지역 변수는 아직 복사됩니다.

**길이 제한 없는 튜플.** `(H, ..T)`는 첫 원소와 나머지로 이루어진 튜플이고, `fn(..T) -> R`은 매개변수가 몇 개든 되는 함수입니다. 이제 impl 하나로 모든 튜플을 다룰 수 있고, 원소가 12개를 넘는 튜플도 출력하고 비교할 수 있습니다.

**매개변수가 있는 연관 타입.** 트레이트에 `type Of<T>;`를 선언하고, 제네릭 코드에서 `F::Of<i32>`로 쓸 수 있습니다.

**정수의 `match`.** 리터럴과 범위가 빈틈없이 덮으면 `_`가 필요 없습니다. 빠진 값이 있으면 오류가 `21..=29`처럼 그 범위를 알려 줍니다.

**`drop`이 있는 값.** 함수 값에 넘겼는데 함수가 보관하지 않은 값과, 시작하기 전에 취소된 태스크에 넘긴 값도 해제됩니다. 0.2.19에서는 아직 새던 경우입니다.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.20)에 있습니다.
