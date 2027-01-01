# کنترل روند (Control flow)
**این فصل را در YouTube ببینید: [قسمت 1](https://youtu.be/UAymDOpv_us) و [بخش 2](https://youtu.be/eqysTfiiQZs)**


## if / else / else if
کنترل روند(یا جریان) به این معنی است که به کد خود بگویید در شرایط مختلف چه کاری انجام دهد. ساده‌ترین کنترل روند `if` است.

```rust
fn main() {
    let my_number = 5;
    if my_number == 7 {
        println!("It's seven");
    }
}
```

توجه داشته باشید که از `==` استفاده کردیم و نه `=`. تفاوت چیست؟ `==` برای مقایسه است، اما `=` برای **تخصیص** دادن مقدار. همچنین توجه داشته باشید که شرط را به این شکل نوشتیم:

```
if my_number == 7
```

و نه:

```
if (my_number == 7)
```

در Rust برای نوشتن شرط‌های `if` به پرانتز نیازی ندارید.

برای کنترل بیشتر شرط‌ها، دو گزینه دیگر هم داریم: `else if` و `else`

```rust
fn main() {
    let my_number = 5;
    if my_number == 7 {
        println!("It's seven");
    } else if my_number == 6 {
        println!("It's six")
    } else {
        println!("It's a different number")
    }
}
```

این کد `It's a different number` را چاپ می کند زیرا `my_number` با 7 یا 6 برابر نیست.

می‌توانید با `&&` (و - and) و `||` (یا  - or) شرایط بیشتری اضافه کنید.

```rust
fn main() {
    let my_number = 5;
    if my_number % 2 == 1 && my_number > 0 { // (% 2) : باقی‌مانده بعد از تقسیم بر 2
        println!("It's a positive odd number");
    } else if my_number == 6 {
        println!("It's six")
    } else {
        println!("It's a different number")
    }
}
```

این کد `It's a positive odd number` را چاپ می‌کند زیرا وقتی 5 را بر 2 تقسیم می‌کنید، باقیمانده 1 خواهید داشت و همچنین 5 بزرگتر از 0 است.


## match
می‌توانید ببینید که خواندن تعداد زیادی `if`, `else` و `else if` کار دشواری خواهد شد. در این مورد می توانید به جای آن‌ها از `Match` استفاده کنید، که بسیار تمیزتر به نظر خواهد رسید. اما شما باید برای هر نتیجه ممکن یک مطابقت تعریف کنید. به عنوان مثال، این کد کار نخواهد کرد:

```rust
fn main() {
    let my_number: u8 = 5;
    match my_number {
        0 => println!("it's zero"),
        1 => println!("it's one"),
        2 => println!("it's two"),
        // ⚠️
    }
}
```

کامپایلر می‌گوید:

```text
error[E0004]: non-exhaustive patterns: `3u8..=std::u8::MAX` not covered
 --> src\main.rs:3:11
  |
3 |     match my_number {
  |           ^^^^^^^^^ pattern `3u8..=std::u8::MAX` not covered
```

کامپایلر می‌گوید که «شما در مورد عداد 0 تا 2 به من گفتید که چه کار کنم، اما تایپ `u8` می‌تواند تا 255 برود. در مورد 3 چطور؟ 4 چطور؟ در مورد 5 چطور؟» و غیره. برای رفع این خطا، می توانید `_` را اضافه کنید که به معنای «هرچیز دیگری» است.

```rust
fn main() {
    let my_number: u8 = 5;
    match my_number {
        0 => println!("it's zero"),
        1 => println!("it's one"),
        2 => println!("it's two"),
        _ => println!("It's some other number"),
    }
}
```

حالا این کد به جای خطا این متن: `It's some other number` را چاپ می‌کند.

در مورد Match این موارد را به خاطر بسپارید:

- شما `match` را می‌نویسید و سپس یک بلوک کد `{}` ایجاد می‌کنید.
- **الگو**یی که میخواهید تطابق در مقایسه با آن انجام شود را در سمت چپ بنویسید و از یک `=>` ( پیکان چاق-fat arrow) استفاده کنید تا بگویید وقتی الگو مطابقت دارد چه کاری باید انجام شود.
- هر خط یک"**بازو**" نامیده می شود.
- بین بازوها کاما(`,`) قرار دهید، نه نقطه‌ویرگول (`;`).

### let match
شما می‌توانید یک متغیر را با یک Match مقدار دهی کنید:

```rust
fn main() {
    let my_number = 5;
    let second_number = match my_number {
        0 => 0,
        5 => 10,
        _ => 2,
    };
}
```

‫`second_number` برابر 10 خواهد بود. آیا به نقطه‌ویرگول در پایان بلوک توجه کردید؟ درواقع با استفاده از  match، ما به کامپایلر این را گفته‌ایم: `let second_number = 10;`.


یک match باید تنها یک تایپ را برگرداند. بنابراین شما نمی‌توانید کاری مشابه این مثال را انجام دهید:

```rust
fn main() {
    let my_number = 10;
    let some_variable = match my_number {
        10 => 8,
        _ => "Not ten", // ⚠️
    };
}
```

کامپایلر به شما خواهد گفت:

```text
error[E0308]: `match` arms have incompatible types
  --> src\main.rs:17:14
   |
15 |       let some_variable = match my_number {
   |  _________________________-
16 | |         10 => 8,
   | |               - this is found to be of type `{integer}`
17 | |         _ => "Not ten",
   | |              ^^^^^^^^^ expected integer, found `&str`
18 | |     };
   | |_____- `match` arms have incompatible types
```

این کد نیز به همین دلیل کار نخواهد کرد:

```rust
fn main() {
    let some_variable = if my_number == 10 { 8 } else { "something else "}; // ⚠️
}
```

اما این یکی کار می‌کند، زیرا match نیست، بنابراین هر بار یک عبارت `let` متفاوت دارید:

```rust
fn main() {
    let my_number = 10;

    if my_number == 10 {
        let some_variable = 8;
    } else {
        let some_variable = "Something else";
    }
}
```

### استفاده از تاپل‌ها در match
شما می‌توانید مطابقت‌ها را با چیزهای پیچیده‌تری نیز انجام دهید. مثلا می‌توانیم از تاپل استفاده کنیم.

```rust
fn main() {
    let sky = "cloudy";
    let temperature = "warm";

    match (sky, temperature) {
        ("cloudy", "cold") => println!("It's dark and unpleasant today"),
        ("clear", "warm") => println!("It's a nice day"),
        ("cloudy", "warm") => println!("It's dark but not bad"),
        _ => println!("Not sure what the weather is."),
    }
}
```

این کد `It's dark but not bad` را چاپ می‌کند، زیرا `sky` و `temperature` به ترتیب با "cloudy" و "warm" مطابقت دارند.

### گارد تطبیق (match guard)
حتی می‌توانید `if` را در `match` قرار دهید. به این روش «گارد تطبیق» (match guard) می‌گویند:

```rust
fn main() {
    let children = 5;
    let married = true;

    match (children, married) {
        (children, married) if married == false => println!("Not married with {} children", children),
        (children, married) if children == 0 && married == true => println!("Married but no children"),
        _ => println!("Married? {}. Number of children: {}.", married, children),
    }
}
```

این متن چاپ خواهد شد: `Married? true. Number of children: 5.`

### نادیده گرفتن مقادیر
می‌توانید هر چند بار که می خواهید در match از _ استفاده کنید. در این مثال ما سه رنگ داریم اما هر بار فقط یکی را بررسی می‌کنیم:

```rust
fn match_colours(rbg: (i32, i32, i32)) {
    match rbg {
        (r, _, _) if r < 10 => println!("Not much red"),
        (_, b, _) if b < 10 => println!("Not much blue"),
        (_, _, g) if g < 10 => println!("Not much green"),
        _ => println!("Each colour has at least 10"),
    }
}

fn main() {
    let first = (200, 0, 0);
    let second = (50, 50, 50);
    let third = (200, 50, 0);

    match_colours(first);
    match_colours(second);
    match_colours(third);

}
```

این چاپ می‌شود:

```text
Not much blue
Each colour has at least 10
Not much green
```

این همچنین به ما نشان می‌دهد که تطبیق در `match` چگونه کار می‌کنند، در مثال اول فقط `Not much blue` چاپ شد. اما مقدار سبز در تاپل `first` نیز برابر 0 است. `match` همیشه زمانی که یک مطابقت را پیدا می‌کند متوقف می‌شود و بقیه موارد را بررسی نمی‌کند. مثال بالا نمونه خوبی از کدی است که به خوبی کامپایل می شود اما کد مورد نظر شما نیست.

می‌توانید یک تطبیق `match` واقعا بزرگ برای رفع آن ایجاد کنید، اما احتمالا بهتر است از حلقه `for` استفاده کنید. به زودی در مورد حلقه‌ها صحبت خواهیم کرد.

## نام‌گذاری مقادیر در match
همچنین می‌توانید از `@` برای دادن نام به مقدارهای مورد تطابق در الگوی `match` استفاده کنید و سپس می‌توانید از آن‌ها در کدی که می‌خواهید در صورت تطبیق اجرا شوند، استفاده کنید. در این مثال ما یک ورودی `i32` را در یک تابع، مورد مطابقت قرار می‌دهیم. اگر ورودی عددی برابر 4 یا 13 باشد، می‌خواهیم از آن عدد در عبارت `println!` استفاده کنیم. در غیر این صورت، ما نیازی به استفاده از آن نداریم.

```rust
fn match_number(input: i32) {
    match input {
    number @ 4 => println!("{} is an unlucky number in China (sounds close to 死)!", number),
    number @ 13 => println!("{} is unlucky in North America, lucky in Italy! In bocca al lupo!", number),
    _ => println!("Looks like a normal number"),
    }
}

fn main() {
    match_number(50);
    match_number(13);
    match_number(4);
}
```

که این را چاپ می‌کند:

```text
Looks like a normal number
13 is unlucky in North America, lucky in Italy! In bocca al lupo!
4 is an unlucky number in China (sounds close to 死)!
```


