# گرفتن ورودی از کاربر

## stdin
یکی از راه‌های آسان برای دریافت ورودی از کاربر، `std::io::stdin` است. مخفف «standard input» به معنای «ورودی استاندارد» است که معمولا همیشه همان ورودی از صفحه کلید است. با `stdin()` می‌توانید ورودی کاربر را دریافت کنید، و سپس آن را در یک `&mut String` با `.read_line()` قرار دهید. در اینجا یک مثال ساده از آن وجود دارد، اما هم کار می‌کند و هم کار نمی‌کند:

```rust
use std::io;

fn main() {
    println!("Please type something, or x to escape:");
    let mut input_string = String::new();

    while input_string != "x" { // This is the part that doesn't work right
        input_string.clear(); // First clear the String. Otherwise it will keep adding to it
        io::stdin().read_line(&mut input_string).unwrap(); // Get the stdin from the user, and put it in read_string
        println!("You wrote {}", input_string);
    }
    println!("See you later!");
}
```

خروجی می‌تواند شبیه به این باشد:

```text
Please type something, or x to escape:
something
You wrote something

Something else
You wrote Something else

x
You wrote x

x
You wrote x

x
You wrote x
```

ورودی ما را می‌گیرد و پس می‌دهد، و حتی می داند که `x` را تایپ کرده‌ایم. ولی از برنامه خارج نشد، تنها راه خروج این است که پنجره را ببندید یا `ctrl` و `c` را تایپ کنید. بیایید `{}` را به `{:?}` در `println!` تغییر دهیم تا اطلاعات بیشتری به دست آوریم (یا اگر آن یکی ماکرو را دوست دارید می‌توانید از `dbg!(&input_string)` استفاده کنید. حالا میگوید:

```text
Please type something, or x to escape:
something
You wrote "something\n"
Something else
You wrote "Something else\n"
x
You wrote "x\n"
x
You wrote "x\n"
```

> نکته: بسته به اینکه از چه سیستم‌عاملی استفاده می‌کنید، ممکن است پیام‌ها کمی متفاوت باشند و به جای `\n` به شما مثلا `\r\n` نمایش داده شود. `You wrote "x\r\n"`

به این دلیل که ورودی صفحه کلید در واقع فقط `something` نیست، بلکه `something` به علاوه کلید `Enter` است. یک روش آسان برای رفع این مشکل وجود دارد به نام `.trim()` که تمام کاراکترهای فضای خالی را حذف می‌کند. همه [این کاراکترها](https://doc.rust-lang.org/reference/whitespace.html) کاراکتر فضای خالی به حساب می‌آیند:

```text
U+0009 (horizontal tab, '\t')
U+000A (line feed, '\n')
U+000B (vertical tab)
U+000C (form feed)
U+000D (carriage return, '\r')
U+0020 (space, ' ')
U+0085 (next line)
U+200E (left-to-right mark)
U+200F (right-to-left mark)
U+2028 (line separator)
U+2029 (paragraph separator)
```

بنابراین `x\r\n` یا `x\n` به `x` تنها تبدیل می‌شود. حالا کار میکند:

```rust
use std::io;

fn main() {
    println!("Please type something, or x to escape:");
    let mut input_string = String::new();

    while input_string.trim() != "x" {
        input_string.clear();
        io::stdin().read_line(&mut input_string).unwrap();
        println!("You wrote {}", input_string);
    }
    println!("See you later!");
}
```

این را چاپ خواهد کرد:

```text
Please type something, or x to escape:
something
You wrote something

Something
You wrote Something

x
You wrote x

See you later!
```

## Args
نوع دیگری از ورودی کاربر به نام `std::env::Args` وجود دارد (env مخفف environment به معنای محیط است). `Args` چیزی است که کاربر هنگام شروع برنامه تایپ می‌کند. در واقع همیشه حداقل یک `Arg` در یک برنامه وجود دارد. بیایید برنامه‌ای بنویسیم که آن‌ها را با استفاده از `std::env::args()` چاپ کند تا ببینیم چه هستند.

```rust
fn main() {
    println!("{:?}", std::env::args());
}
```

اگر بنویسیم `cargo run` چیزی شبیه به این‌ها را چاپ می‌کند:

```text
Args { inner: ["target\\debug\\rust_book.exe"] }

// --- یا ---

Args { inner: ["target/debug/rust_book"] }
```

بیایید ورودی بیشتری به آن بدهیم و ببینیم چه کار می‌کند. `cargo run but with some extra words` را اجرا می‌کنیم. به ما می‌دهد:

```text
Args { inner: ["target\\debug\\rust_book.exe", "but", "with", "some", "extra", "words"] }

// --- یا ---

Args { inner: ["target/debug/rust_book"، "but"، "with"، "some"، "extra"، "words"] }
```

جالب بود. و وقتی به [صفحه مستندات Args](https://doc.rust-lang.org/std/env/struct.Args.html) نگاه می‌کنیم، می‌بینیم که `IntoIterator` را پیاده سازی می‌کند. که یعنی ما می‌توانیم همه چیزهایی را که درباره تکرارکننده‌ها می‌دانیم برای خواندن و تغییر آن انجام دهیم. بیایید این را امتحان کنیم:

```rust
use std::env::args;

fn main() {
    let input = args();

    for entry in input {
        println!("You entered: {}", entry);
    }
}
```

حالا خواهد گفت:

```text
You entered: target\debug\rust_book.exe
You entered: but
You entered: with
You entered: some
You entered: extra
You entered: words
```

می‌توانید ببینید که اولین آرگومان همیشه نام برنامه است، که اغلب می‌خواهید از آن بگذرید، مانند این:

```rust
use std::env::args;

fn main() {
    let input = args();

    input.skip(1).for_each(|item| {
        println!("You wrote {}, which in capital letters is {}", item, item.to_uppercase());
    })
}
```

که چاپ خواهد کرد:

```text
You wrote but, which in capital letters is BUT
You wrote with, which in capital letters is WITH
You wrote some, which in capital letters is SOME
You wrote extra, which in capital letters is EXTRA
You wrote words, which in capital letters is WORDS
```

یکی از کاربردهای رایج `Args` دریافت تنظیمات و ترجیحات کاربر است. می‌توانید مطمین شوید که کاربر ورودی مورد نیاز شما را می‌نویسد و فقط در صورتی برنامه را اجرا می‌کنید که درست باشد. در اینجا یک برنامه کوچک وجود دارد که حروف را بزرگ یا کوچک می‌کند:

```rust
use std::env::args;

enum Letters {
    Capitalize,
    Lowercase,
    Nothing,
}

fn main() {
    let mut changes = Letters::Nothing;
    let input = args().collect::<Vec<_>>();

    if input.len() > 2 {
        match input[1].as_str() {
            "capital" => changes = Letters::Capitalize,
            "lowercase" => changes = Letters::Lowercase,
            _ => {}
        }
    }

    for word in input.iter().skip(2) {
      match changes {
        Letters::Capitalize => println!("{}", word.to_uppercase()),
        Letters::Lowercase => println!("{}", word.to_lowercase()),
        _ => println!("{}", word)
      }
    }
    
}
```

در اینجا چند نمونه از آنچه ارایه می‌دهد آورده شده است:

ورودی: `cargo run please make capitals`:

```text
make capitals
```

ورودی: `cargo run capital`:

```text
// Nothing here...
```

ورودی: `cargo run capital I think I understand now`:

```text
I
THINK
I
UNDERSTAND
NOW
```

ورودی: `cargo run lowercase Does this work too?`

```text
does
this
work
too?
```

## Vars
علاوه بر `Args` ارایه شده توسط کاربر، موجود در `std::env::args()` همچنین ما `Vars` را هم داریم که متغیرهای سیستم هستند. اینها تنظیمات اولیه برنامه است که کاربر آن را تایپ نکرده است. می‌توانید از `std::env::vars()` استفاده کنید تا همه آنها را به شکل `(String, String)` ببینید. بسیار زیاد هستند. برای مثال:

```rust
fn main() {
    for item in std::env::vars() {
        println!("{:?}", item);
    }
}
```

فقط با انجام این کار تمام اطلاعات مربوط به این جلسه‌ی اجرای سیستم کاربر را نشان می‌دهد. اطلاعاتی مانند این را نشان خواهد داد:

```text
("CARGO", "/playground/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/bin/cargo")
("CARGO_HOME", "/playground/.cargo")
("CARGO_MANIFEST_DIR", "/playground")
("CARGO_PKG_AUTHORS", "The Rust Playground")
("CARGO_PKG_DESCRIPTION", "")
("CARGO_PKG_HOMEPAGE", "")
("CARGO_PKG_NAME", "playground")
("CARGO_PKG_REPOSITORY", "")
("CARGO_PKG_VERSION", "0.0.1")
("CARGO_PKG_VERSION_MAJOR", "0")
("CARGO_PKG_VERSION_MINOR", "0")
("CARGO_PKG_VERSION_PATCH", "1")
("CARGO_PKG_VERSION_PRE", "")
("DEBIAN_FRONTEND", "noninteractive")
("HOME", "/playground")
("HOSTNAME", "f94c15b8134b")
("LD_LIBRARY_PATH", "/playground/target/debug/build/backtrace-sys-3ec4c973f371c302/out:/playground/target/debug/build/libsqlite3-sys-fbddfbb9b241dacb/out:/playground/target/debug/build/ring-cadba5e583648abb/out:/playground/target/debug/deps:/playground/target/debug:/playground/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-unknown-linux-gnu/lib:/playground/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib")
("PATH", "/playground/.cargo/bin:/playground/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin")
("PLAYGROUND_EDITION", "2018")
("PLAYGROUND_TIMEOUT", "10")
("PWD", "/playground")
("RUSTUP_HOME", "/playground/.rustup")
("RUSTUP_TOOLCHAIN", "stable-x86_64-unknown-linux-gnu")
("RUST_RECURSION_COUNT", "1")
("SHLVL", "1")
("SSL_CERT_DIR", "/usr/lib/ssl/certs")
("SSL_CERT_FILE", "/usr/lib/ssl/certs/ca-certificates.crt")
("USER", "playground")
("_", "/usr/bin/timeout")
```

اگر به این اطلاعات نیاز دارید، `Vars` همان چیزی است که می‌خواهید.

ساده‌ترین راه برای به دست آوردن یک `Var`، استفاده از ماکرو `env!` است. شما فقط نام متغیر را به آن می‌دهید و یک `&str` با مقدار آن به شما می‌دهد. اگر املای متغیر اشتباه باشد یا وجود نداشته باشد، کار نخواهد کرد، بنابراین اگر مطمین نیستید، به جای آن از `option_env!` استفاده کنید. اگر این را در Playground بنویسیم:

```rust
fn main() {
    println!("{}", env!("USER"));
    println!("{}", option_env!("ROOT").unwrap_or("Can't find ROOT"));
    println!("{}", option_env!("CARGO").unwrap_or("Can't find CARGO"));
}
```

این خروجی را می‌گیریم:

```text
playground
Can't find ROOT
/playground/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/bin/cargo
```

بنابراین `option_env!` همیشه ماکرو امن‌تری خواهد بود. اما اگر واقعا می‌خواهید برنامه زمانی که نمی‌تواند یک متغیر محیطی را پیدا کنید از کار بیفتد `env!` گزینه‌ی بهتریست. 


