# اپراتور علامت سوال (?)

یک راه کوتاه‌تر برای تعامل با `Result` (و `Option`)، کوتاه‌تر از `match` و حتی کوتاه‌تر از `if let` وجود دارد. به آن «اپراتور علامت سوال» می گویند و فقط یک `?` است. بعد از تابعی که نتیجه‌ای را برمی‌گرداند، می‌توانید `?` را اضافه کنید. این کار را خواهد کرد:

- اگر `Ok` باشد، آنچه را که در `Result` است، بر می‌گرداند.
- اگر `Err` باشد خطای به وقوع پیوسته را باز می‌گرداند.

به عبارت دیگر، تقریبا همه کارها را برای شما انجام می‌دهد.

می‌توانیم `.parse()` را دوباره امتحان کنیم. ما تابعی به نام `parse_str` خواهیم نوشت که سعی می‌کند `&str` را به `i32` تبدیل کند:

```rust
use std::num::ParseIntError;

fn parse_str(input: &str) -> Result<i32, ParseIntError> {
    let parsed_number = input.parse::<i32>()?; // <-- Here is the question mark
    Ok(parsed_number)
}

fn main() {}
```

بیایید دقیق‌تر به آن نگاه کنیم:

```rust
fn parse_str(input: &str) -> Result<i32, ParseIntError> {
```

این تابع یک `&str` را می‌گیرد. اگر `Ok` باشد، یک `i32` را که در `Ok` پیچیده شده‌است باز می‌گرداند و اگر `Err` باشد، `ParseIntError` را پیچیده شده در `Err` بر می‌گرداند.

```rust
let parsed_number = input.parse::<i32>()?;
```

سپس سعی می‌کنیم ورودی(`&str`) را به یک عدد(`i32`) parse کنیم، و در انتهای تابع `parse` یک `?` را اضافه می‌کنیم. این به این معنی است که: «بررسی کن که آیا خطایی وجود خواهد داشت یا نه، و اگر خطایی وجود نداشت آنچه را که در داخل Result وجود دارد را باز گردان». اگر مشکلی بود و خطایی رخ داده باشد، کار تابع `parse_str` همین‌جا تمام می‌شود و `Err` را برمی‌گرداند. اما اگر مشکلی نباشد به خط بعدی می‌رود. در خط بعدی `parsed_number` را داخل `Ok()` قرار می‌دهد و `OK` را به عنوان نتیجه برمی‌گرداند. دقت کنید که ما حتما باید پاسخ نهایی را در `Ok` بپیچیم زیرا در تعریف تابع، مقدار بازگشتی تابع یک Result مشخص شده است: `Result<i32, ParseIntError>` است، نه `i32`.

اکنون می‌توانیم تابع خود را امتحان کنیم. بیایید ببینیم که با یک vec از `&str` چه می‌کند.

```rust
fn parse_str(input: &str) -> Result<i32, std::num::ParseIntError> {
    let parsed_number = input.parse::<i32>()?;
    Ok(parsed_number)
}

fn main() {
    let str_vec = vec!["Seven", "8", "9.0", "nice", "6060"];
    for item in str_vec {
        let parsed = parse_str(item);
        println!("{:?}", parsed);
    }
}
```

این چاپ می‌شود:

```text
Err(ParseIntError { kind: InvalidDigit })
Ok(8)
Err(ParseIntError { kind: InvalidDigit })
Err(ParseIntError { kind: InvalidDigit })
Ok(6060)
```

چگونه `std::num::ParseIntError` را پیدا کردیم؟ یک راه آسان این است که دوباره از کامپایلر «پرسش» کنید.

```rust
fn main() {
    let failure = "Not a number".parse::<i32>();
    failure.rbrbrb(); // ⚠️ Compiler: "What is rbrbrb()???"
}
```

کامپایلر متوجه نمی‌شود و می‌گوید:

```text
error[E0599]: no method named `rbrbrb` found for enum `std::result::Result<i32, std::num::ParseIntError>` in the current scope
 --> src\main.rs:3:13
  |
3 |     failure.rbrbrb();
  |             ^^^^^^ method not found in `std::result::Result<i32, std::num::ParseIntError>`
```

بنابراین `std::result::Result<i32, std::num::ParseIntError>` همان چیزی است که ما نیاز داریم.

ما نیازی به نوشتن `std::result::Result` نداریم زیرا `Result` همیشه در صحنه حاضر و آماده استفاده است(اصطلاحا همیشه in scope است). Rust این کار را برای همه تایپ‌هایی که زیاد استفاده می‌شوند انجام می‌دهد، بنابراین نیازی به نوشتن `std::result::Result` یا `std::collections::Vec` و غیره نیست.

ما هنوز با چیزهایی مانند فایل‌ها کار نمی‌کنیم، بنابراین اپراتور `?` هنوز شاید خیلی مفید به نظر نرسد. اما در اینجا یک مثال بی‌فایده اما سریع دیگر می‌زنیم که نشان می‌دهد چگونه می‌توانید از `?` در یک خط استفاده کنید. به جای فقط ساختن مستقیم یک `i32` با `.parse()`، کارهای بیشتری انجام خواهیم داد. یک `u16` می‌سازیم، سپس آن را به `String`، سپس `u32`، سپس دوباره به `String` و در نهایت به `i32` تبدیل می‌کنیم.

```rust
use std::num::ParseIntError;

fn parse_str(input: &str) -> Result<i32, ParseIntError> {
    let parsed_number = input.parse::<u16>()?.to_string().parse::<u32>()?.to_string().parse::<i32>()?; // Add a ? each time to check and pass it on
    Ok(parsed_number)
}

fn main() {
    let str_vec = vec!["Seven", "8", "9.0", "nice", "6060"];
    for item in str_vec {
        let parsed = parse_str(item);
        println!("{:?}", parsed);
    }
}
```

این همان نتیجه قبلی را چاپ می‌کند، اما این بار سه `Result` را در یک خط بررسی کردیم. بعدا این کار را با فایل‌ها انجام خواهیم داد، زیرا آنها همیشه`Result` را برمی‌گردانند زیرا ممکن است بسیاری از چیزها اشتباه پیش بروند.

این موارد را تصور کنید: می‌خواهید یک فایل را باز کنید، روی آن چیزی بنویسید و آن را ببندید. ابتدا باید فایل را با موفقیت پیدا کنید(این یک `Result` است). سپس باید با موفقیت روی آن بنویسید(این هم یک `Result` است). با `?` می توانید این کارها را در یک خط انجام دهید.


