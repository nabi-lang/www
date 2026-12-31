# Nabi 0.2.19

<!-- date: 2026-12-31 -->

<div class="lead-sm">文件、套接字等带有 <code>drop</code> 的值，从容器中取出、交给任务或没有命名时不再泄漏；TLS 可以连接 PostgreSQL 17 及更早版本；<code>nabi compat</code> 能列出包的新版本会破坏什么。用 <code>nabi toolchain update</code> 升级，或从<a href="../download.html">下载页</a>重新安装。</div>

**如果你的程序里有带 `drop` 的值，请升级并重新构建。** 文件、套接字这样的值有时没有被释放：从容器中取出或从通道收到的值、被新值替换掉的旧值，以及没有命名的值。任务捕获的参数也可能已经提前被释放。下面的程序以前只输出 `one left` 和 `end`，现在离开列表的两扇门都会关上：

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

最后仍留在列表里的那扇门不会关上，因为容器不会释放留在其中的值。交给编译器无法确定的函数值的值，以及交给在启动前就被取消的任务的值，目前也不会释放。

**与旧服务器的 TLS。** 除 X25519 外，也可以用 P-256 和 P-384 交换密钥。PostgreSQL 17 及更早版本需要它。

**异步更快，程序更小。** 用即将发布的 `http` 0.2.3 构建的 Linux 小型服务器，每秒处理的请求从 90,000 个增加到约 207,000 个。原生程序小了约 2%。

**`nabi compat`。** 它把包的公开 API 与已发布的版本比较，列出会破坏使用者代码的改动。`nabi publish` 也会做这项检查，如果使用者会当作更新取得的版本将破坏他们的代码，就会停下；加上 `--allow-breaking` 仍可发布。

**宏。** 宏或 derive 中的名字可能被当成使用处的变量或循环标签，不报错却得到错误的结果。如果你使用宏，请重新构建。

有些以前能编译的代码现在会报错：从容器中取出的值交给别处之后再使用（E0133），以及没有关闭必须关闭的值（E0134）。完整变更见[发布说明](https://github.com/nabi-lang/nabi/releases/tag/v0.2.19)。
