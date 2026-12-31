# تایپ‌ها

‫Rust تایپ‌های زیادی دارد که به شما امکان می‌دهد با اعداد، کاراکترها و غیره کار کنید. برخی ساده‌اند، برخی دیگر پیچیده‌تر هستند، و حتی می‌توانید تایپ خود را ایجاد کنید.

**تایپ‌های ابتدایی**
**[این فصل را در YouTube ببینید](https://youtu.be/OxTPU5UGMhs)**

‫‫Rust تایپ‌های ساده‌ای دارد که به آنها **تایپ‌های ابتدایی** می‌گویند. ما با اعداد صحیح(integer) و کاراکتر(`char`) شروع خواهیم کرد.

## اعداد صحیح (integers)

اعداد صحیح اعدادی کامل و بدون اعشار هستند. دو نوع عدد صحیح وجود دارد:

- اعداد صحیح با علامت (signed)
- اعداد صحیح بدون علامت(unsigned)

‫Signed به معنای `+` (علامت مثبت) و `-` (علامت منفی) است، بنابراین اعداد صحیح علامت‌دار می‌توانند مثبت (مثلا 8+)، منفی (مثلا 8-) یا صفر باشند. اما اعداد صحیح بدون علامت فقط می‌توانند مثبت یا صفر باشند، زیرا علامت ندارند.

اعداد صحیح علامت‌دار عبارتند از: `i8`, `i16`, `i32`, `i64`, `i128` و `isize`.
اعداد صحیح بدون‌علامت عبارتند از: `u8`, `u16`, `u32`, `u64`, `u128` و `usize`.

عدد بعد از **i** یا **u** به معنای تعداد بیت‌های عدد است، بنابراین اعداد با بیت‌های بیشتر می‌توانند بزرگتر باشند. ۸ بیت = یک بایت، بنابراین `i8` یک بایت است، `i64`، هشت بایت است، و غیره. تایپ‌های عددی با اندازه‌های بزرگ‌تر می‌توانند اعداد بزرگتری را در خود جای دهند. برای مثال، `u8` می‌تواند تا 255 را نگه دارد، اما `u16` می‌تواند تا 65535 را نگه دارد. و `u128` می‌تواند تا 340282366920938463463374607431768211455 را نگه دارد.

پس `isize` و `usize` چه هستند؟ این‌ها به معنای تعداد بیت‌های موجود در نوع کامپیوتر شما است.(تعداد بیت‌های موجود در کامپیوتر شما **معماری** کامپیوتر شما نامیده می‌شود.) بنابراین `isize` و `usize` در یک کامپیوتر ۳۲بیتی برابر `i32` و `u32` است و `isize` و `usize` در کامپیوتر ۶۴بیتی برابر `i64` و `u64` است.

دلایل زیادی برای وجود تایپ‌های مختلف اعداد صحیح وجود دارد. یکی از دلایل عملکرد کامپیوتر است: پردازش تعداد کمتری از بایت‌ها، کار سریع‌تری است. برای مثال عدد `-10`، در تایپ `i8` برابر `11110110` اما در تایپ `i128` برابر با `11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111110110` است.
اما چند کاربرد دیگر هم دارد، از جمله:

در Rust به کاراکترها `char` می‌گویند. هر `char` یک عدد دارد: حرف `A` برابر عدد 65 است، در حالی که کاراکتر `友` («دوست» در چینی) برابر 21451 است. این لیست اعداد برای کاراکترها، «یونیکد»(unicode) نام دارد. یونیکد از اعداد کوچک‌تر برای کاراکترهایی استفاده می‌کند که بیشتر استفاده می‌شوند، مانند A تا Z، یا ارقام 0 تا 9 یا فاصله.

```rust
fn main() {
    let first_letter = 'A';
    let space = ' '; // A space inside ' ' is also a char
    let other_language_char = 'Ꮔ'; // Thanks to Unicode, other languages like Cherokee display just fine too
    let cat_face = '😺'; // Emojis are chars too
}
```

کاراکترهایی که بیشتر استفاده می‌شوند دارای اعداد کمتر از 256 هستند و می‌توانند در یک `u8` قرار بگیرند. به یاد داشته باشید `u8` می‌تواند ۲۵۶ عدد را شامل شود، ۰ به علاوه تمام اعداد از ۱ تا ۲۵۵(در مجموع ۲۵۶ عدد).
پس Rust می‌تواند با استفاده از کلمه کلیدی `as`، با خیال راحت `u8` را به عنوان `char` **قالب‌دهی** کند.

قالب‌دهی با `as` مفید است زیرا Rust بسیار سخت‌گیر است و همیشه نیاز به دانستن تایپ‌ها دارد و به شما اجازه نمی‌دهد از دو تایپ مختلف در کنار هم استفاده کنید، حتی اگر هر دو عدد صحیح باشند. به عنوان مثال، این کد کار نخواهد کرد:

⚠️
```rust
fn main() { // main() is where Rust programs start to run. Code goes inside {} (curly brackets)

    let my_number = 100; // We didn't write a type of integer,
                         // so Rust chooses i32. Rust always
                         // chooses i32 for integers if you don't
                         // tell it to use a different type

    println!("{}", my_number as char); // ⚠️
}
```

دلیلش اینجاست:

```text
error[E0604]: only `u8` can be cast as `char`, not `i32`
 --> src\main.rs:3:20
  |
3 |     println!("{}", my_number as char);
  |                    ^^^^^^^^^^^^^^^^^
```

خوشبختانه ما به راحتی می‌توانیم این مشکل را با `as` برطرف کنیم. ما نمی‌توانیم `i32` را به‌عنوان `char` انتخاب کنیم، اما می‌توانیم `i32` را به‌عنوان `u8` انتخاب کنیم. و سپس می‌توانیم همین کار را از `u8` به `char` انجام دهیم. بنابراین در یک خط از `as` استفاده می‌کنیم تا `my_number` را `u8` کنیم و دوباره آن را به `char` تبدیل کنیم. حالا این کد کامپایل خواهد شد:

```rust
fn main() {
    let my_number = 100;
    println!("{}", my_number as u8 as char);
}
```

این کد `d` را چاپ می کند زیرا `char` آن برابر 100 است.

با این حال، راه ساده‌تر این است که به Rust بگویید که `my_number` یک `u8` است. در اینجا نحوه انجام آن را می‌بینم:

```rust
fn main() {
    let my_number: u8 = 100; //  change my_number to my_number: u8
    println!("{}", my_number as char);
}
```

این‌ها دو دلیل برای وجود تایپ‌های عددی مختلف در Rust بودند، اما دلایل دیگری هم وجود دارد: `usize` اندازه‌ای است که Rust برای **فهرست بندی** یا **ایندکس** کردن استفاده می کند. (ایندکس کردن به معنای «کدام مورد اول است»، «کدام مورد دوم است» و غیره) `usize` بهترین اندازه برای فهرست کردن است، زیرا:

- یک ایندکس نمی‌تواند منفی باشد، بنابراین باید یک عدد بدون علامت باشد
- باید بزرگ باشد، زیرا گاهی اوقات شما نیاز دارید که خیلی چیزها را ایندکس کنید، اما
- نمی‌تواند u64 باشد زیرا کامپیوترهای ۳۲ بیتی نمی‌توانند از u64 استفاده کنند.

بنابراین Rust از `usize` استفاده می‌کند تا کامپیوتر شما بتواند بیشترین تعدادی را که برای فهرست‌بندی می‌تواند بخواند، دریافت کند.

## کاراکتر (char)

حالا بیایید در مورد `char` بیشتر بیاموزیم. دیدید که یک `char` همیشه یک کاراکتر(یک حرف، علامت یا نشانه) است و برای تعریف کردن آن از علامت نقل قول تکی `'` استفاده می‌کنیم.

کد زیر به ما یک ارور را نشان خواهد داد، چون یک کاراکتر را با علامت نقل قول دوتایی `"` تعریف کردیم

⚠️
```rust
fn main() {
    let character: char = "a";
    println!("{}", character)
}
```

خروجی شبیه این خواهد بود

```text
error[E0308]: mismatched types
 --> src/main.rs:2:27
  |
2 |     let character: char = "a";
  |                    ----   ^^^ expected `char`, found `&str`
  |                    |
  |                    expected due to this
  |
help: if you meant to write a `char` literal, use single quotes
  |
2 |     let character: char = 'a';
  |                           ~~~
```
همانطور که میبینید کامپایلر به ما راهنمایی کرده که از علامت نقل قول تکی `'` برای تعریف کاراکتر استفاده کنیم، پس حالا این کد بدون مشکل کار خواهد کرد

```rust
fn main() {
    let character: char = 'a';
    println!("{}", character)
}
```


همه «کاراکترها» از 4 بایت حافظه استفاده می‌کنند، زیرا ۴ بایت برای نگهداری هر نوع کاراکتری کافی است:
- حروف و نمادهای اصلی معمولا به ۱ بایت از این ۴ بایت نیاز دارند: `ab 1 2 + - = $ @`
- حروفی مانند الفبای آلمانی به ۲ بایت از ۴ بایت نیاز دارند: `ä ö ü ß è é à ñ`
- حروف کره‌ای، ژاپنی یا چینی به ۳ یا ۴ بایت نیاز دارند: `国 안 녕`

هنگام استفاده از کاراکترها به عنوان بخشی از یک رشته(string)، رشته به گونه‌ای کدگذاری می‌شود که کمترین مقدار حافظه مورد نیاز برای هر کاراکتر را استفاده کند.

ما می توانیم از `.len()` استفاده کنیم تا خودمان این را ببینیم:

```rust
fn main() {
    println!("Size of a char: {}", std::mem::size_of::<char>()); // 4 bytes
    println!("Size of string containing 'a': {}", "a".len()); // .len() gives the size of the string in bytes
    println!("Size of string containing 'ß': {}", "ß".len());
    println!("Size of string containing '国': {}", "国".len());
    println!("Size of string containing '𓅱': {}", "𓅱".len());
}
```

که این را چاپ می‌کند:

```text
Size of a char: 4
Size of string containing 'a': 1
Size of string containing 'ß': 2
Size of string containing '国': 3
Size of string containing ''𓅱: 4
```

می توانید ببینید که `a` یک بایت است، `ß` آلمانی دو بایت، `国` ژاپنی سه، و `𓅱` در الف‌بای مصر باستان چهار بایت است.

```rust
fn main() {
    let slice = "Hello!";
    println!("Slice is {} bytes.", slice.len());
    let slice2 = "안녕!"; // Korean for "hi"
    println!("Slice2 is {} bytes.", slice2.len());
}
```

این متن را چاپ می کند:

```text
Slice is 6 bytes.
Slice2 is 7 bytes.
```

‫`slice` دارای ۶ کاراکتر و ۶ بایت است، اما `slice2` دارای ۳ کاراکتر و ۷ بایت است.

اگر `.len()` اندازه را به بایت برمی‌گرداند، پس در مورد فهمیدن تعداد کاراکترها چه؟ بعدا با این متدها آشنا خواهیم شد، اما فعلا فقط می‌توانید به یاد بسپارید که `.chars().count()` این کار را انجام می‌دهد. `.chars().count()` آنچه را که نوشته‌اید به کاراکتر تبدیل می‌کند و سپس تعداد آنها را می‌شمارد.


```rust
fn main() {
    let slice = "Hello!";
    println!("Slice is {} bytes and also {} characters.", slice.len(), slice.chars().count());
    let slice2 = "안녕!";
    println!("Slice2 is {} bytes but only {} characters.", slice2.len(), slice2.chars().count());
}
```

نتیجه این خواهد بود:

```text
Slice is 6 bytes and also 6 characters.
Slice2 is 7 bytes but only 3 characters.
```

## اعداد اعشاری (float)

تایپ «اعداد اعشاری» با «اعداد صحیح» در Rust متفاوت است، اعداد اعشاری را با تایپ float مشخص می‌کنیم. `5.5` یک `float` و `6` یک `integer` است. `5.0` نیز یک `float` است و حتی `5.`

```rust
fn main() {
    let my_float = 5.; // Rust sees . and knows that it is a float
}
```

برای تعریف اعداد اعشاری Rust به ما ۲ تایپ `f32` و `f64` را ارایه می‌کند. مانند تعریف تایپ در اعداد صحیح، عدد بعد از `f` تعداد بیت‌ها را نشان می‌دهد. اما بر خلاف اعداد صحیح که اگر تایپ را مشخص نمی‌کردید پیش فرض کامپایلر `i32` بود برای اعداد اعشاری اگر تایپ را مشخص نکرده باشید، کامپایلر `f64` را انتخاب می‌کند.

برای انجام هر نوع عملیاتی بر روی اعداد صحیح یا اعشاری، تمام اعداد بایداز یک تایپ باشند. بنابراین نمی‌توانید `f32` را با `f64` یا `i32` جمع کنید.

```rust
// ⚠️
fn main() {
    let my_float: f64 = 5.0; // This is an f64
    let my_other_float: f32 = 8.5; // This is an f32

    let third_float = my_float + my_other_float; // ⚠️
    println!("{}", third_float);
}
```

وقتی می خواهید این را اجرا کنید، Rust به شما خواهد گفت:

```text
error[E0308]: mismatched types
 --> src\main.rs:5:34
  |
5 |     let third_float = my_float + my_other_float;
  |                                  ^^^^^^^^^^^^^^ expected `f64`, found `f32`
```

هنگامی که شما از تایپ اشتباه استفاده می‌کنید، کامپایلر خطایی حاوی این الگو را به شما نشان خواهد داد  `expected (type), found (type)`. در واقع کامپایلر کد شما را به این صورت می‌خواند:

```rust
// ⚠️
fn main() {
    let my_float: f64 = 5.0;
    // کامپایلر یک عدد اعشاری ۶۴ بیتی می‌بیند

    let my_other_float: f32 = 8.5;
    // کامپایلر یک عدد اعشاری ۳۲ بیتی می‌بیند

    let third_float = my_float + 
    // شما می‌خواهید یک عدد اعشاری ۶۴ بیتی را با عدد دیگری جمع کنید، عدد دیگر هم باید یک اعشار ۶۴ بیتی باشد، پس کامپایلر توقع دیدن یک عدد اعشاری ۶۴ بیتی را دارد

    let third_float = my_float + my_other_float; 
    // ⚠️ اما کامپایلر در اینجا یک عدد اعشاری ۳۲ بیتی را پیدا می‌کند، پس نمی‌تواند آن‌ها را با هم جمع کند
}
```

بنابراین حالا دیگر هنگامی که خطای `expected (type), found (type)` یا «(تایپ) مورد انتظار، (تایپ) یافت شده» را می‌بینید، می‌دانید که چرا کامپایلر از شما انتظار تایپ متفاوتی را داشته.

همانند کاری که در مثال کاراکترها کردیم، می‌توانید `f32` را با استفاده از `as` به شکل `f64` قالب‌دهی کنید:

```rust
fn main() {
    let my_float: f64 = 5.0;
    let my_other_float: f32 = 8.5;

    let third_float = my_float + my_other_float as f64; // به کامپایلر می‌گوییم از متغیر دوم مانند یک اعشار ۶۴ بیتی استفاده کند
    println!("{}", third_float);
}
```

یا حتی ساده‌تر، تایپ را مشخص نکنید. Rust به شکل پیش‌فرض برای هر ۲ متغیر از تایپ پیش فرض `f64` استفاده می‌کند.(در باره تشخیص تایپ‌ها در فصل بعد توضیحات بیشتری را خواهید دید)

```rust
fn main() {
    let my_float = 5.0; // Rust will choose f64
    let my_other_float = 8.5; // Here again it will choose f64

    let third_float = my_float + my_other_float;
    println!("{}", third_float);
}
```

## کوچکترین و بزرگترین مقادیر در یک تایپ

اگر می‌خواهید کوچک‌ترین و بزرگ‌ترین اعداد یک تایپ را ببینید، می توانید از MIN و MAX بعد از نام تایپ استفاده کنید:

```rust
fn main() {
    println!("The smallest i8 is {} and the biggest i8 is {}.", i8::MIN, i8::MAX); // hint: printing std::i8::MIN means "print MIN inside of the i8 section in the standard library"
    println!("The smallest u8 is {} and the biggest u8 is {}.", u8::MIN, u8::MAX);
    println!("The smallest i16 is {} and the biggest i16 is {}.", i16::MIN, i16::MAX);
    println!("The smallest u16 is {} and the biggest u16 is {}.", u16::MIN, u16::MAX);
    println!("The smallest i32 is {} and the biggest i32 is {}.", i32::MIN, i32::MAX);
    println!("The smallest u32 is {} and the biggest u32 is {}.", u32::MIN, u32::MAX);
    println!("The smallest i64 is {} and the biggest i64 is {}.", i64::MIN, i64::MAX);
    println!("The smallest u64 is {} and the biggest u64 is {}.", u64::MIN, u64::MAX);
    println!("The smallest i128 is {} and the biggest i128 is {}.", i128::MIN, i128::MAX);
    println!("The smallest u128 is {} and the biggest u128 is {}.", u128::MIN, u128::MAX);

}
```

این چاپ خواهد شد:

```text
The smallest i8 is -128 and the biggest i8 is 127.
The smallest u8 is 0 and the biggest u8 is 255.
The smallest i16 is -32768 and the biggest i16 is 32767.
The smallest u16 is 0 and the biggest u16 is 65535.
The smallest i32 is -2147483648 and the biggest i32 is 2147483647.
The smallest u32 is 0 and the biggest u32 is 4294967295.
The smallest i64 is -9223372036854775808 and the biggest i64 is 9223372036854775807.
The smallest u64 is 0 and the biggest u64 is 18446744073709551615.
The smallest i128 is -170141183460469231731687303715884105728 and the biggest i128 is 170141183460469231731687303715884105727.
The smallest u128 is 0 and the biggest u128 is 340282366920938463463374607431768211455.
```


