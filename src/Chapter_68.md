# کار با فایل‌ها

اکنون که از Rust در کامپیوتر استفاده می‌کنیم، می‌توانیم کار با فایل‌ها را شروع کنیم. متوجه خواهید شد که از این‌جا به بعد، ما شروع به دیدن بیشتر و بیشتر `Result`ها در کد خود خواهیم کرد. به این دلیل که وقتی شروع به کار با فایل‌ها و موارد مشابه می‌کنید، بسیاری از چیزها ممکن است اشتباه پیش بروند. ممکن است فایلی وجود نداشته باشد، یا شاید کامپیوتر نتواند آن را بخواند، یا به آن اجازه دسترسی نداشته باشید و مشکلاتی مانند این‌ها.

احتمالا به یاد دارید که اگر می‌خواستید از عملگر `?` استفاده کنید، تابعی که در آن قرار دارد باید یک `Result` را به عنوان خروجی برمی‌گرداند. اگر نمی‌توانید نوع خطا را به خاطر بسپارید، می‌توانید به آن چیزی ندهید و به کامپایلر اجازه بدهید آن را به شما بگوید. بیایید این را در تابعی امتحان کنیم که سعی می کند یک عدد با `.parse()` بسازد.

```rust
// ⚠️
fn give_number(input: &str) -> Result<i32, ()> {
    input.parse::<i32>()
}

fn main() {
    println!("{:?}", give_number("88"));
    println!("{:?}", give_number("5"));
}
```

کامپایلر به ما می‌گوید که دقیقا چه کاری باید انجام دهیم:

```text
error[E0308]: mismatched types
 --> src\main.rs:4:5
  |
3 | fn give_number(input: &str) -> Result<i32, ()> {
  |                                --------------- expected `std::result::Result<i32, ()>` because of return type
4 |     input.parse::<i32>()
  |     ^^^^^^^^^^^^^^^^^^^^ expected `()`, found struct `std::num::ParseIntError`
  |
  = note: expected enum `std::result::Result<_, ()>`
             found enum `std::result::Result<_, std::num::ParseIntError>`
```

عالی! بنابراین ما فقط مقدار بازگشتی را به آنچه کامپایلر می‌گوید تغییر می‌دهیم:

```rust
use std::num::ParseIntError;

fn give_number(input: &str) -> Result<i32, ParseIntError> {
    input.parse::<i32>()
}

fn main() {
    println!("{:?}", give_number("88"));
    println!("{:?}", give_number("5"));
}
```

حالا برنامه کار می‌کند!

```text
Ok(88)
Ok(5)
```

حالا می‌خواهیم از `?` استفاده کنیم تا فقط مقدار را در صورت کارکرد و خطا را در صورت عدم کارکرد برای ما برگرداند. اما چگونه این کار را در `fn main()` انجام دهیم؟ اگر بخواهیم از `?` در main استفاده کنیم، کار نخواهد کرد.

```rust
// ⚠️
use std::num::ParseIntError;

fn give_number(input: &str) -> Result<i32, ParseIntError> {
    input.parse::<i32>()
}

fn main() {
    println!("{:?}", give_number("88")?);
    println!("{:?}", give_number("5")?);
}
```

خواهد گفت:

```text
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `std::ops::Try`)
  --> src\main.rs:8:22
   |
7  | / fn main() {
8  | |     println!("{:?}", give_number("88")?);
   | |                      ^^^^^^^^^^^^^^^^^^ cannot use the `?` operator in a function that returns `()`
9  | |     println!("{:?}", give_number("5")?);
10 | | }
   | |_- this function should return `Result` or `Option` to accept `?`
```

اما در واقع `main()` می‌تواند یک `Result` برگرداند، درست مانند هر تابع دیگری. اگر تابع ما کار کند، نمی‌خواهیم چیزی را برگردانیم (تابع `main()` هیچ‌چیزی را برای چیزهای دیگر(توابع و...) ارسال نمی‌کند). و اگر کار نکرد همان خطایی را که دریافت کرده‌ایم برمی‌گردانیم. بنابراین می‌توانیم آن را به این صورت بنویسیم:

```rust
use std::num::ParseIntError;

fn give_number(input: &str) -> Result<i32, ParseIntError> {
    input.parse::<i32>()
}

fn main() -> Result<(), ParseIntError> {
    println!("{:?}", give_number("88")?);
    println!("{:?}", give_number("5")?);
    Ok(())
}
```

‫`Ok(())` را در پایان فراموش نکنید: این در Rust بسیار رایج است. این به معنای یک `()` در داخل `Ok` است، که همان مقدار بازگشتی است که ما در صورت درست کارکردن کد، به عنوان خروجی معرفی کرده‌ایم. اکنون چاپ می‌کند:

```text
88
5
```


شاید برای زمانی که فقط از `.parse()` استفاده می‌کنید خیلی مفید نباشد، اما با فایل‌ها خواهد بود. به این دلیل است که `?` تایپ‌های خطا را هم برای ما تغییر می‌دهد. [صفحه مستندات اپراتور ?](https://doc.rust-lang.org/std/macro.try.html) به زبان انگلیسی ساده می‌گوید:

```text
If you get an `Err`, it will get the inner error. Then `?` does a conversion using `From`. With that it can change specialized errors to more general ones. The error it gets is then returned.
```

> اگر `Err` دریافت کردید، خطای داخلی را دریافت می‌کند. سپس `?` با استفاده از `From` یک تبدیل را انجام می‌دهد. با آن می‌تواند خطاهای تخصصی را به خطاهای عمومی‌تر تغییر دهد. سپس خطای دریافت شده برگردانده می‌شود.


همچنین، Rust یک نوع `Result` مناسب هنگام استفاده از `File` و موارد مشابه دارد. `std::io::Result` نامیده می‌شود، و این همان چیزی است که معمولا در `main()` وقتی از `?` برای باز کردن و انجام کار روی فایل‌ها استفاده می‌کنید، می‌بینید. در واقع یک تایپ‌مستعار است:

```text
type Result<T> = Result<T, Error>;
```

یک `Result<T, Error>` است، اما ما فقط باید قسمت `Result<T>` را بنویسیم.

حالا بیایید برای اولین بار با فایل‌ها کار کنیم. `std::fs` جایی است که متدهایی که برای کار با فایل‌ها استفاده می‌کنیم قرار دارند و با `std::io::Write` هم می‌توانید در فایل‌ها بنویسید. با استفاده از آن می‌توانیم از `.write_all()` برای نوشتن در فایل استفاده کنیم.

- اخطار: مراقب باشید! اگر فایل از قبل در این مسیر وجود داشته باشد، همه اطلاعات موجود در آن فایل را پاک می‌کند.
- نکته: یک `b` حتما باید قبل از `"`، جایی که میخواهید متنی را در فایل بنویسید، وجود داشته باشد، چون فایل `byte`ها را می‌گیرد.

```rust
use std::fs;
use std::io::Write;

fn main() -> std::io::Result<()> {
    let mut file = fs::File::create("myfilename.txt")?; // Create a file with this name.
                       // مراقب باشید! اگر قبلا فایلی با این نام در همین مسیر داشته باشید,
                       // این دستور آن را کاملا پاک خواهد کرد.
    file.write_all(b"Let's put this in the file")?;     // Don't forget the b in front of ". That's because files take bytes.
    Ok(())
}
```

حالا اگر فایل جدید `myfilename.txt` را باز کنید، این متن را در آن می‌بینید: `Let's put this in the file`.

نیازی نیست که کاری را که در این مثال انجام دادیم را حتما در دو خط مجزا انجام دهیم، زیرا ما عملگر `?` را داریم. اگر کار کند نتیجه‌ای را که ما می‌خواهیم منتقل می‌کند، مانند زمانی که از متدهای زنجیره‌ای در یک تکرار کننده استفاده می‌کنید. این زمانی است که `?` کار ما را بسیار راحت می‌کند.

```rust
use std::fs;
use std::io::Write;

fn main() -> std::io::Result<()> {
    fs::File::create("myfilename.txt")?.write_all(b"Let's put this in the file")?;
    Ok(())
}
```

این کد می‌گوید «لطفا سعی کن یک فایل جدید را ایجاد کنی و بررسی کن که آیا کار را درست انجام دادی یا نه. اگر درست بود، از `.write_all()` استفاده کن و دوباره بررسی کن که آیا کار به درستی انجا شده یا نه».

و در واقع یک تابع نیز وجود دارد که هر دوی این کارها را با هم انجام می‌دهد که `std::fs::write` نامیده می‌شود. در داخل آن نام فایل مورد نظر و محتوایی را که می‌خواهید در آن بنویسید را مشخص می‌کنید. باز هم مراقب باشید! اگر فایل از قبل وجود داشته باشد، همه اطلاعات موجود در آن فایل را پاک می‌کند. همچنین، به شما امکان می‌دهد یک `&str` بدون `b` در مقابلش بنویسید، به این دلیل:

```rust
pub fn write<P: AsRef<Path>, C: AsRef<[u8]>>(path: P, contents: C) -> Result<()>
```

‫`AsRef<[u8]>` دلیل آن است که می‌توانید `&str` را به آن بدهید.

خیلی ساده است:

```rust
use std::fs;

fn main() -> std::io::Result<()> {
    fs::write("calvin_with_dad.txt", 
"
- کلوین: پدر چرا عکس‌های قدمی همه سیاه و سفید هستند؟ آن زمان‌ها فیلم رنگی نداشتند؟
+ پدر: معلوم است که داشتند. در واقع آن عکس‌ها همه رنگی هستند. این خود دنیا بود که
  در آن زمان‌ها سیاه و سفید بود.
- کلوین: واقعا؟
+ پدر: بله. دنیا تا ستال ۱۹۳۰ رنگی نشده بود...
")?;

    Ok(())
}
```

این فایلی است که ما ساختیم. گفتگوی یک شخصیت کمیک به نام کالوین و پدرش است که جواب جدی به سوال‌های او نمی‌دهد.

دیدید که با این روش چقدر آسان می‌توانیم به راحتی یک فایل برای استفاده ایجاد کنیم.



باز کردن یک فایل هم به سادگی ایجاد یک فایل است. شما فقط از `open()` به جای `create()` استفاده می‌کنید. پس از آن(اگر فایل شما را پیدا کرد)، می‌توانید کارهایی مانند `read_to_string()` را انجام دهید. برای انجام این کار می‌توانید یک `String` قابل تغییر ایجاد کنید و فایل را در آن بخوانید:

```rust
use std::fs;
use std::fs::File;
use std::io::Read; // this is to use the function .read_to_string()

fn main() -> std::io::Result<()> {
     fs::write("calvin_with_dad.txt", 
"Calvin: Dad, how come old photographs are always black and white? Didn't they have color film back then?
Dad: Sure they did. In fact, those photographs *are* in color. It's just the *world* was black and white then.
Calvin: Really?
Dad: Yep. The world didn't turn color until sometimes in the 1930s...")?;


    let mut calvin_file = File::open("calvin_with_dad.txt")?; // Open the file we just made
    let mut calvin_string = String::new(); // This String will hold it
    calvin_file.read_to_string(&mut calvin_string)?; // Read the file into it

    calvin_string.split_whitespace().for_each(|word| print!("{} ", word.to_uppercase())); // Do things with the String now

    Ok(())
}
```

که چاپ خواهد کرد:

```rust
CALVIN: DAD, HOW COME OLD PHOTOGRAPHS ARE ALWAYS BLACK AND WHITE? DIDN'T THEY HAVE COLOR FILM BACK THEN? DAD: SURE THEY DID. IN 
FACT, THOSE PHOTOGRAPHS *ARE* IN COLOR. IT'S JUST THE *WORLD* WAS BLACK AND WHITE THEN. CALVIN: REALLY? DAD: YEP. THE WORLD DIDN'T TURN COLOR UNTIL SOMETIMES IN THE 1930S...
```

خوب، حالا برویم سراغ مشکلی که قبلا در مورد آن اخطار داده بودیم. باید چه کار کنیم اگر بخواهیم فایلی بسازیم، تنها به شرطی که قبلا فایل دیگری با همین نام وجود نداشته باشد؟ شاید نخواهید برای ایجاد یک فایل جدید فایل دیگر را اگر از قبل وجود دارد حذف کنید. برای انجام این کار، یک struct به نام `OpenOptions` وجود دارد. در واقع، ما در تمام این مدت از `OpenOptions` استفاده کرده‌ایم و آن را نمی‌دانستیم. به کد `File::open` نگاهی بیندازید:

```rust
pub fn open<P: AsRef<Path>>(path: P) -> io::Result<File> {
        OpenOptions::new().read(true).open(path.as_ref())
    }
```

جالب است، به نظر می‌رسد همان الگوهای سازنده‌ای است که ما قبلا یاد گرفتیم. برای `File::create` هم همین است:

```rust
pub fn create<P: AsRef<Path>>(path: P) -> io::Result<File> {
        OpenOptions::new().write(true).create(true).truncate(true).open(path.as_ref())
    }
```

اگر به [صفحه مستندات OpenOptions](https://doc.rust-lang.org/std/fs/struct.OpenOptions.html) بروید، می‌توانید همه متدهایی را که می‌توانید استفاده کنید را مشاهده کنید. اکثرا `bool` می‌گیرند. از جمله:

- ‫`append()`: به این معنی است که «به جای حذف به محتوایی که قبلا آنجاست اضافه کنید».
- ‫`create()`: این به `OpenOptions` اجازه می‌دهد یک فایل ایجاد کند.
- ‫`create_new()`: این یعنی که فقط در صورتی یک فایل ایجاد کن که قبلا وجود نداشته باشد.
- ‫`read()`: اگر می‌خواهید که بتواند یک فایل را بخواند، این را روی `true` تنظیم کنید.
- `‫truncate()`: اگر می‌خواهید وقتی فایل را باز می‌کنید محتوای آن را به 0 تبدیل کنید(محتوای آن را حذف کنید)، این را روی `true` تنظیم کنید.
- ‫`write()`: این متد اجازه می‌دهد که در یک فایل بنویسید.

و در انتها از `.open()` با نام فایل استفاده می‌کنید و یک `Result` به شما می‌دهد. بیایید به یک مثال نگاه کنیم:

```rust
// ⚠️
use std::fs;
use std::fs::OpenOptions;

fn main() -> std::io::Result<()> {
     fs::write("calvin_with_dad.txt", 
"Calvin: Dad, how come old photographs are always black and white? Didn't they have color film back then?
Dad: Sure they did. In fact, those photographs *are* in color. It's just the *world* was black and white then.
Calvin: Really?
Dad: Yep. The world didn't turn color until sometimes in the 1930s...")?;

    let calvin_file = OpenOptions::new().write(true).create_new(true).open("calvin_with_dad.txt")?;

    Ok(())
}
```

ابتدا یک `OpenOptions` با `new` ساختیم(همیشه با `new` شروع کنید). سپس به آن توانایی `write`(نوشتن) دادیم. پس از آن، `create_new()` را روی `true` قرار دادیم و سعی کردیم فایلی را که ساخته بودیم باز کنیم. این کار نمی‌کند، که همان چیزی است که ما می‌خواهیم(چون می‌خواستیم ببینیم کامپایلر چه می‌گوید):

```text
Error: Os { code: 80, kind: AlreadyExists, message: "The file exists." }
```

بیایید سعی کنیم برای این‌که بتوانیم در یک فایل بنویسیم از `.append()` استفاده کنیم. برای نوشتن در فایل همچنین از `.write_all()` هم استفاده می‌کنیم، که همان متدی است که سعی می‌کند روی هر چیزی که به آن می‌دهید بنویسد.

همچنین، ما از ماکرو `write!` هم برای انجام همین کار استفاده خواهیم کرد. شما احتمالا این ماکرو را از زمانی که `impl Display` را برای کار روی structهای خود استفاده کردیم، به خاطر دارید. این بار ما از آن در یک فایل به جای buffer(حافظه‌میانی) استفاده می‌کنیم.

```rust
use std::fs;
use std::fs::OpenOptions;
use std::io::Write;

fn main() -> std::io::Result<()> {
    fs::write("calvin_with_dad.txt", 
"Calvin: Dad, how come old photographs are always black and white? Didn't they have color film back then?
Dad: Sure they did. In fact, those photographs *are* in color. It's just the *world* was black and white then.
Calvin: Really?
Dad: Yep. The world didn't turn color until sometimes in the 1930s...")?;

    let mut calvin_file = OpenOptions::new()
        .append(true) // Now we can write without deleting it
        .read(true)
        .open("calvin_with_dad.txt")?;
    calvin_file.write_all(b"And it was a pretty grainy color for a while too.\n")?;
    write!(&mut calvin_file, "That's really weird.\n")?;
    write!(&mut calvin_file, "Well, truth is stranger than fiction.")?;

    println!("{}", fs::read_to_string("calvin_with_dad.txt")?);

    Ok(())
}
```

این را چاپ می‌کند:

```text
Calvin: Dad, how come old photographs are always black and white? Didn't they have color film back then?
Dad: Sure they did. In fact, those photographs *are* in color. It's just the *world* was black and white then.
Calvin: Really?
Dad: Yep. The world didn't turn color until sometimes in the 1930s...And it was a pretty grainy color for a while too.
That's really weird.
Well, truth is stranger than fiction.
```


