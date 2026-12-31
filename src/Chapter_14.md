# بیشتر در مورد چاپ

در Rust می‌توانید تقریبا چیزها را به هر شکلی که می‌خواهید پرینت کنید. در اینجا مواردی که باید در مورد پرینت بدانید را با هم مرور می‌کنیم.

## escape
با افزودن `\n` یک خط جدید را چاپ می‌کند و `\t` یک تب(فرورفتگی) ایجاد می‌کند:

```rust
fn main() {
    // Note: this is print!, not println!
    print!("\t Start with a tab\nand move to a new line");
}
```

دقت داشته باشید که در کد بالا از `print!` استفاده کرده‌ایم و نه `println!`

که این خروجی را چاپ خواهد کرد:

```text
         Start with a tab
and move to a new line
```

در داخل `""` می‌توانید بدون مشکل به شکل چند خطی بنویسید، اما مراقب فاصله‌ها باشید:

```rust
fn main() {
    // نکته: بعد از خط اول باید بقیه خط‌ها را بدون فاصله از سمت چپ بنویسید
    // در غیر این صورت فاصله‌ها چاپ خواهند شد
    println!("Inside quotes
you can write over
many lines
and it will print just fine.\n");

    println!("If you forget to write
    on the left side, the spaces
    will be added when you print.");
}
```

این متن چاپ می‌شود:

```text
Inside quotes
you can write over
many lines
and it will print just fine.

If you forget to write
    on the left side, the spaces
    will be added when you print.
```

کاراکترهایی مانند `\n` را که تاثیر متفاوتی در فرآیند چاپ می‌گذارند را با نام کاراکترهای escape می‌شناسیم، اگر نمی‌خواهید این کاراکترها تاثیری در متن داشته باشند، برای مثال می‌خواهید در خروجی دقیقا بنویسید `\n` و نمی‌خواهید که یک خط جدید چاپ شود، می‌توانید یک `\` دیگر در ابتدای آن اضافه کنید:

```rust
fn main() {
    println!("Here are two escape characters: \\n and \\t");
}
```

این خروجی چاپ خواهد شد:

```text
Here are two escape characters: \n and \t
```

در واقع `\\` هم یک escape character است که یک `\` را چاپ می‌کند. `\"` هم یک escape دیگر است که یک `"` را چاپ خواهد کرد.

## r\#
گاهی اوقات شما تعداد زیادی علامت نقل قول و کاراکتر escape دارید و می‌خواهید Rust همه چیز را نادیده بگیرد. برای این کار می‌توانید `r#` را به ابتدا و قبل از علامت نقل قول `"` و یک `#` را به پایان و بعد از علامت نقل قول اضافه کنید.

```rust
fn main() {
    println!("He said, \"You can find the file at c:\\files\\my_documents\\file.txt.\" Then I found the file."); // We used \ five times here
    println!(r#"He said, "You can find the file at c:\files\my_documents\file.txt." Then I found the file."#)
}
```

هر ۲ یک چیز را چاپ خواهند کرد، اما استفاده از `r#` خواندن متن را آسان‌تر می‌کند.

```text
He said, "You can find the file at c:\files\my_documents\file.txt." Then I found the file.
He said, "You can find the file at c:\files\my_documents\file.txt." Then I found the file.
```


اگر نیاز به چاپ متنی دارید که در آن از `"#` استفاده شده، می‌توانید رشته خود را با `r##` شروع کنید و با `##` تمام کنید و اگر به یکی بیشتر نیاز دارید، باز هم می‌توانید یک `#` دیگر در هر طرف اضافه کنید.

در اینجا چهار مثال آورده شده است:

```rust
fn main() {

    let my_string = "'Ice to see you,' he said."; // single quotes
    let quote_string = r#""Ice to see you," he said."#; // double quotes
    let hashtag_string = r##"The hashtag "#IceToSeeYou" had become very popular."##; // Has one "# so we need at least ##
    let many_hashtags = r####""You don't have to type "###" to use a hashtag. You can just use #.""####; // Has three ### so we need at least ####

    println!("{}\n{}\n{}\n{}\n", my_string, quote_string, hashtag_string, many_hashtags);

}
```

این چاپ خواهد شد:

```text
'Ice to see you,' he said.
"Ice to see you," he said.
The hashtag "#IceToSeeYou" had become very popular.
"You don't have to type "###" to use a hashtag. You can just use #."
```

البته `r#` کاربرد دیگری هم دارد: با استفاده از آن می‌توانید از یک کلمه کلیدی(کلماتی مانند `let`، `fn` و سایر کلماتی که برای Rust معنی مخصوصی دارند) به عنوان نام متغیر استفاده کنید.

```rust
fn main() {
    let r#let = 6; // The variable's name is let
    let mut r#mut = 4; // This variable's name is mut
    
    r#mut = r#mut + r#let;
    
    println!("let = {}, mut = {}", r#let, r#mut)
}
```

این عملکرد به این دلیل توسط `r#` ارائه می‌شود زیرا نسخه‌های قدیمی‌تر Rust کلمات کلیدی کمتری نسبت به Rust در حال حاضر داشتند، بنابراین با `r#` می‌توانید از بروز خطا در نام متغیرهایی که قبلا کلمات کلیدی نبودند جلوگیری کنید.

یا شاید به دلایلی **واقعا** به یک تابع با نامی مانند `return` نیاز دارید. پس می توانید آن را به این شکل بنویسید:

```rust
fn r#return() -> u8 {
    println!("Here is your number.");
    8
}

fn main() {
    let my_number = r#return();
    println!("{}", my_number);
}
```

این متن چاپ خواهد شد:

```text
Here is your number.
8
```

احتمالا شما هیچ‌وقت به این ویژگی نیاز پیدا نخواهید کرد، اما اگر واقعا نیاز به استفاده از یک کلمه کلیدی به عنوان نام یک متغیر دارید، پیشنهاد می‌کنم که دوباره در مورد آن فکر کنید، شاید پشیمان شدید، اما به هرحال اگر پشیمان نشدید یا شرایط به گونه‌ای بود که واقعا هیچ راه دیگری ندارید و مجبور هستید، می‌توانید از `r#` استفاده کنید.


## بایت
اگر می‌خواهید بایت‌های `&str` یا `char` را چاپ کنید، می‌توانید `b` را قبل از رشته بنویسید. این برای همه کاراکترهای ASCII کار خواهد کرد. اینها همه کاراکترهای ASCII هستند:

```text
☺☻♥♦♣♠♫☼►◄↕‼¶§▬↨↑↓→∟↔▲▼123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
```

پس وقتی که شما این کد را اجرا کنید:

```rust
fn main() {
    println!("{:?}", b"This will look like numbers");
    println!("{:?}", b'a');
}
```

نتیجه این خواهد بود:

```text
[84, 104, 105, 115, 32, 119, 105, 108, 108, 32, 108, 111, 111, 107, 32, 108, 105, 107, 101, 32, 110, 117, 109, 98, 101, 114, 115]
97
```

خروجی برای `char` **بایت** و برای `&str` یک **رشته‌ی بایت** نامیده می‌شود.


همچنین در صورت نیاز می توانید `b` و `r` را با هم استفاده کنید:

```rust
fn main() {
    println!("{:?}", br##"I like to write "#"."##);
}
```

این چاپ خواهد شد: 

```
[73، 32، 108، 105، 107، 101، 32، 116، 111، 32، 119، 114، 105، 116، 101، 32، 34، 35، 34، 46]
```



همچنین یک escape یونیکد وجود دارد که به شما امکان می دهد هر کاراکتر یونیکد را در داخل یک رشته چاپ کنید: `\u{}`. یک عدد هگزادسیمال داخل `{}` نوشته می‌شود تا آن را چاپ کند. در اینجا یک مثال کوتاه از نحوه دریافت عدد یونیکد و نحوه چاپ مجدد آن آورده شده است.

```rust
fn main() {
    println!("{:X}", 'س' as u32); // Cast char as u32 to get the hexadecimal value
    println!("{:X}", 'ل' as u32);
    println!("{:X}", 'ا' as u32);
    println!("{:X}", 'م' as u32);

    println!("\u{633}\u{644}\u{627}\u{645}"); // Try printing them with unicode escape \u
}
```

چاپ می‌کند:

```text
633
644
627
645
سلام
```


تا این‌جا می‌دانیم که `println!` می‌تواند از `{}`(برای نمایش) و `{:?}`(برای اشکال‌زدایی)، به علاوه `{:#?}`(برای چاپ زیبا) استفاده کند. اما راه‌های بیشتری برای چاپ وجود دارد.

## آدرس‌ها
به عنوان مثال، اگر یک reference(ارجاع) دارید، می توانید از `{:p}` برای چاپ **آدرس اشاره‌گر** استفاده کنید. آدرس اشاره‌گر به معنای مکان ذخیره‌سازی در حافظه کامپیوتر شما است.

```rust
fn main() {
    let number = 9;
    let number_ref = &number;
    println!("{:p}", number_ref);
}
```

این `0xe2bc0ffcfc` یا هر آدرس دیگری را چاپ می‌کند. بستگی به جایی در حافظه که کامپیوتر شما متغیر مورد نظرتان را ذخیره می‌کند دارد، پس همیشه یک عدد ثابت نیست و ممکن است هر بار متفاوت باشد.

## مبناهای عددی
یا می‌توانید اعداد باینری(مبنای۲)، هگزادسیمال(مبنای۱۶) و اکتال(مبنای۸) را چاپ کنید:

```rust
fn main() {
    let number = 555;
    println!("Binary: {:b}, hexadecimal: {:x}, octal: {:o}", number, number, number);
}
```

این چاپ خواهد شد:

```
Binary: 1000101011, hexadecimal: 22b, octal: 1053
```

## ترتیب‌ها و نام‌گذاری متغیرهای چاپ
یا می‌توانید برای تغییر ترتیب نمایش متغیرها، اندیس جایگاه آن‌ها را اضافه کنید. اولین متغیری که بعد از تمام شدن رشته‌ی چاپی می‌نویسید در اندیس ۰، متغیر بعدی در اندیس ۱ و... قرار می‌گیرند.

```rust
fn main() {
    let father_name = "Vlad";
    let son_name = "Adrian Fahrenheit";
    let family_name = "Țepeș";
    println!("This is {1} {2}, son of {0} {2}.", father_name, son_name, family_name);
}
```

به ترتیب `father_name` در اندیس ۰، `son_name` در اندیس ۱، و `family_name` در اندیس ۲ قرار دارند. بنابراین این متن چاپ خواهد شد:

```
This is Adrian Fahrenheit Țepeș, son of Vlad Țepeș
```



شاید شما یک رشته بسیار پیچیده برای چاپ با متغیرهای زیادی در داخل آکولاد `{}` داشته باشید. یا شاید لازم باشد یک متغیر را بیش از یک بار چاپ کنید، در این حالت افزودن نام متغیر به `{}` می‌تواند کمی از پیچیده‌گی‌ها را کم و خواندن رشته را ساده‌تر کند:

```rust
fn main() {
    println!(
        "{city1} is in {country} and {city2} is also in {country}, but {city3} is not in {country}.",
        city1 = "Seoul",
        city2 = "Busan",
        city3 = "Tokyo",
        country = "Korea"
    );
}
```

که چاپ خواهد شد:

```text
Seoul is in Korea and Busan is also in Korea,
but Tokyo is not in Korea.
```

## فرمت متغیرها
روش چاپ پیچیده‌تری نیز در Rust در دسترس هست که اگر لازم باشد می‌توانید از آن نیز استفاده کنید. در اینجا روش انجام آن را توضیح می‌دهیم:

`{variable: padding alignment minimum.maximum}`

برای درک بهتر آن، بگذارید نگاهی به توضیح یک به یک آن‌ها بیندازیم:

- ۱) آیا متغیر شما نام دارد؟ اگر جواب مثبت است، پس ابتدا آن را بنویسید، دقیقا مانند مثال بالا که نام متغیر کشور را در آکولادها نوشتیم `{country}`، اگر هم متغیر بدون نام است، میتوانید آن را خالی بگذارید یا با شماره اندیس جایگاه این قسمت را عدد دهی کنید.
(سپس اگر می‌خواهید کارهای بیشتری انجام دهید، بعد از آن یک `:` اضافه کنید)

- ۲) آیا یک کاراکتر پر کننده برای مقدار خالی عرضی که تعیین می‌کنید می خواهید؟ به عنوان مثال اگر برای چاپ یک عدد طول ۵ کاراکتر را در نظر گرفته باشید و این عدد کمتر از ۵ رقم باشد، قسمت‌های خالی با ۰ پر شوند. مثلا ۵۵ با سه "صفر" قبل از آن `00055`.
(اگر کاراکتر پرکننده‌ای را مشخص نکنید از کاراکتر فاصله(space) به شکل پیش‌فرض استفاده خواهد شد)

- ۳) چه ترازی (چپ / وسط / راست) برای چیدمان در نظر دارید؟ برای چپ چین `<`، برای راست چین `>` و برای وسط چین از یک `^` استفاده کنید.

- ۴) آیا حداقل طول برای چاپ این متغیر می‌خواهید؟ (فقط یک عدد بنویسید)

- ۵) آیا حداکثر طول می خواهید؟ (عددی را با یک `.` در ابتدای آن بنویسید)

برای مثال، اگر بخواهم "a" را با پنج کاراکتر ㅎ در سمت چپ و پنج کاراکتر ㅎ در سمت راست آن بنویسم:

```rust
fn main() {
    let letter = "a";
    println!("{:ㅎ^11}", letter);
}
```

این `ㅎㅎㅎㅎㅎaㅎㅎㅎㅎㅎ` چاپ می‌شود. بیایید کد را با موارد ۱ تا ۵ در لیست بالا مقایسه کنیم تا بفهمیم کامپایلر چگونه این کد را می‌خواند.

- آیا نام متغیر می خواهید؟ `{:ㅎ^11}` هیچ نام متغیری وجود ندارد. هیچ چیز قبل از `:` وجود ندارد.
- آیا کاراکتر پر کننده می‌خواهید؟ `{:ㅎ^11}` بله. ㅎ بعد از `:` آمده
- یک `^` هم بعد از کاراکتر پر کننده نوشته شده، پس یعنی یک خروجی وسط چین می‌خواهیم.
- آیا حداقل طول می خواهید؟ `{:ㅎ^11}` بله: 11 بعد از آن نوشته شده.
- آیا حداکثر طول می خواهید؟ `{:ㅎ^11}` خیر: هیچ عددی با یک `.` قبل از آن وجود ندارد.

مثال بعدی نمونه‌ای از یک متن فرمت شده است.

```rust
fn main() {
    let title = "TODAY'S NEWS";
    println!("{:-^30}", title); // no variable name, pad with -, put in centre, 30 characters long
    let bar = "|";
    println!("{: <15}{: >15}", bar, bar); // no variable name, pad with space, 15 characters each, one to the left, one to the right
    let a = "SEOUL";
    let b = "TOKYO";
    println!("{city1:-<15}{city2:->15}", city1 = a, city2 = b); // variable names city1 and city2, pad with -, one to the left, one to the right
}
```

چاپ می‌کند:

```text
---------TODAY'S NEWS---------
|                            |
SEOUL--------------------TOKYO
```


