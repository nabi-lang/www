# Nabi 0.2.21

<!-- date: 2027-01-02 -->

<div class="lead-sm">이번 버전은 속도를 높였습니다. 에뮬레이터처럼 반복문 안에서 정수를 보고 할 일을 고르는 프로그램이 0.2.20보다 약 2.5배 빠르고, 리스트를 도는 반복문과 정수 정렬도 빨라졌습니다. <code>nabi toolchain update</code>로 올리거나 <a href="../download.html">내려받기 페이지</a>에서 다시 설치하세요.</div>

**소스는 고칠 필요가 없습니다.** `--release`로 다시 빌드하면 빨라집니다. 프로그램의 출력과, 반복문에서 검사가 실패하는 차례는 그대로입니다.

**반복문 안의 큰 `match`.** 에뮬레이터는 명령어를 읽고, 할 일을 고르고, 다시 처음으로 돌아갑니다. 아래는 명령어가 일곱 개인 기계를 그렇게 실행하는 프로그램입니다.

```nabi
struct Cpu { a: u8; b: u8; pc: usize; steps: u64; }

fn run(ref cpu: Cpu, code: List<u8>) {
    loop {
        let op = code[cpu.pc];
        cpu.pc += 1;
        cpu.steps += 1;
        match op {
            0x00 => return,
            0x04 => cpu.b = cpu.b.wrapping_add(1),
            0x05 => cpu.b = cpu.b.wrapping_sub(1),
            0x3c => cpu.a = cpu.a.wrapping_add(1),
            0x78 => cpu.a = cpu.b,
            0x80 => cpu.a = cpu.a.wrapping_add(cpu.b),
            0x20 => {
                let to = code[cpu.pc] as usize;
                cpu.pc = if cpu.b != 0 { to } else { cpu.pc + 1 };
            },
            _ => panic(f"no instruction {op:#04x}"),
        }
    }
}

fn main() {
    let cpu = Cpu { a: 0, b: 10, pc: 0, steps: 0 };
    run(ref cpu, [0x80u8, 0x05, 0x20, 0, 0x00].to_list());
    println(f"a = {cpu.a}, {cpu.steps} steps");
}
```

출력은 `a = 55, 31 steps`입니다. 이제 이런 `match`는 표를 보고 한 번에 점프합니다. 상수만 다른 갈래는 코드를 함께 쓰고, 명령어 하나가 끝나면 바로 다음 명령어로 넘어갑니다.

더 큰 에뮬레이터 코어로 명령어 1억 개를 실행해 쟀습니다. 프로그램은 짧은 반복, 긴 반복, 무작위 명령어의 세 가지입니다.

| 시간                       | 0.2.20 | 0.2.21 |
| -------------------------- | -----: | -----: |
| Apple M6, 프로그램 1       | 449 ms | 158 ms |
| Apple M6, 프로그램 2       | 554 ms | 197 ms |
| Apple M6, 프로그램 3       | 554 ms | 219 ms |
| Ryzen 7 8845HS, 프로그램 1 | 692 ms | 266 ms |
| Ryzen 7 8845HS, 프로그램 2 | 726 ms | 282 ms |
| Ryzen 7 8845HS, 프로그램 3 | 733 ms | 289 ms |

**리스트를 도는 반복문.** `v[i]`는 매번 인덱스를 검사하고, `+`는 오버플로를 검사합니다. 반복 범위로 미리 알 수 있으면 이제 이 검사를 반복문 앞에서 한 번만 합니다. 범위를 벗어난 인덱스는 전과 같은 차례에 같은 메시지로 패닉이 납니다. 이웃한 원소를 읽거나 정수와 실수를 서로 바꾸는 반복문은 벡터 명령어를 씁니다.

**정수 정렬.** 정수 리스트는 자릿수로 정렬합니다. 긴 리스트에서 더 빨라집니다.

**컴파일은 더 오래 걸립니다.** CPU 시간을 `-O2`에서 7%, `-O3`에서 14% 더 씁니다.

**고친 문제.** 같은 소스를 다른 옵션으로 동시에 빌드하면 실패하거나 증분 빌드 파일이 섞일 수 있었습니다. 직접 켜야 하는 `-C gc-load-barrier`로 빌드하면, enum에서 읽은 값이 GC가 객체를 옮기기 전의 주소로 남을 수 있었습니다. 이 문제는 이전 버전에도 있으니, 이 옵션을 쓴다면 새 버전으로 올리세요.

전체 변경 사항은 [릴리스 노트](https://github.com/nabi-lang/nabi/releases/tag/v0.2.21)에 있습니다.
