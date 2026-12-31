# Attributes

قبلا کدی مانند `#[derive(Debug)]` را دیده‌اید: این نوع کد، **attribute** یا **خاصیت** نامیده می‌شود. قطعات کوچکی از کد هستند که اطلاعاتی را به کامپایلر می‌دهند. ایجاد آنها آسان نیست، اما استفاده از آنها بسیار آسان است. اگر یک Attribute را فقط با `#` بنویسید، روی کد خط بعدی تأثیر می‌گذارد. اما اگر آن را با `#!` بنویسید، همه چیز را در فضای خودش تحت تأثیر قرار می‌دهد.

در اینجا به برخی از Attributeهایی که بسیار خواهید دید نگاه می‌اندازیم:

## ‫[allow(dead_code)] و [allow(unused_variables)]
‫`#[allow(dead_code)]` و `#[allow(unused_variables)]`. اگر کدی بنویسید که از آن استفاده نمی‌کنید، Rust آن را کامپایل می‌کند اما به شما در مورد آن اطلاع می‌دهد. برای مثال، در اینجا یک struct وجود دارد که هیچ چیزی در آن وجود ندارد، و همچنین یک متغیر هم داریم، که بعد از تعریف اولیه، از آن‌ها هیچ استفاده‌ای نمی‌کنیم.

```rust
struct JustAStruct {}

fn main() {
    let some_char = 'ん';
}
```

اگر این را کامپایل کنید، Rust به شما یادآوری می‌کند که از آنها استفاده نکرده‌اید:

```text
warning: unused variable: `some_char`
 --> src\main.rs:4:9
  |
4 |     let some_char = 'ん';
  |         ^^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_some_char`
  |
  = note: `#[warn(unused_variables)]` on by default

warning: struct is never constructed: `JustAStruct`
 --> src\main.rs:1:8
  |
1 | struct JustAStruct {}
  |        ^^^^^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default
```

ما می‌دانیم که می‌توانید قبل از نام متغیر یک `_` بنویسید تا کامپایلر ساکت شود:

```rust
struct _JustAStruct {}

fn main() {
    let _some_char = 'ん';
}
```

اما همچنین شما می‌توانید از attributeها نیز استفاده کنید. در پیام دیدیم که کامپایلر از این دو عبارت استفاده کرده بود:`#[warn(unused_variables)]` و `#[warn(dead_code)]`. در کد ما، `JustAStruct` کد مرده(`dead_code`)، و `some_char` یک متغیر استفاده نشده(`unused_variables`) است. متضاد `warn`(اخطار) `allow`(اجازه) است، بنابراین می توانیم این را بنویسیم و کامپایلر دیگر شکایتی نمی‌کند:

```rust
#![allow(dead_code)]
#![allow(unused_variables)]

struct Struct1 {} // Create five structs
struct Struct2 {}
struct Struct3 {}
struct Struct4 {}
struct Struct5 {}

fn main() {
    let char1 = 'ん'; // and four variables. We don't use any of them but the compiler is quiet
    let char2 = ';';
    let some_str = "I'm just a regular &str";
    let some_vec = vec!["I", "am", "just", "a", "vec"];
}
```

البته برخورد با کدهای مرده و متغیرهای استفاده نشده مهم است. اما گاهی اوقات می‌خواهید کامپایلر برای مدتی ساکت باشد. یا ممکن است لازم باشد کدی را نشان دهید یا Rust را به افراد آموزش دهید و نمی‌خواهید آنها را با پیام‌های کامپایلر گیج کنید.

## ‫[derive(TraitName)]
‫`#[derive(TraitName)]` به شما امکان می‌دهد برخی از traitها را برای structها و enumهایی که ایجاد می‌کنید استخراج(derive) کنید. با بسیاری از traitهای مشترک که می‌توانند به طور خودکار استخراج شوند کار می‌کند. برخی مانند `Display` نمی‌توانند به طور خودکار derive شوند، زیرا برای `Display` باید نحوه نمایش را انتخاب کنید:

```rust
// ⚠️
#[derive(Display)]
struct HoldsAString {
    the_string: String,
}

fn main() {
    let my_string = HoldsAString {
        the_string: "Here I am!".to_string(),
    };
}
```

پیام خطا این را به شما خواهد گفت:

```text
error: cannot find derive macro `Display` in this scope
 --> src\main.rs:2:10
  |
2 | #[derive(Display)]
  |
```

## محدودیت در derive 
اما برای ویژگی‌هایی که می‌توانند به‌طور خودکار استخراج شوند، می‌توانید هر تعداد از آن‌ها را که دوست دارید وارد کنید. بیایید به `HoldsAString` هفت ویژگی در یک خط بدهیم، فقط برای سرگرمی، حتی اگر تنها به یکی از آن‌ها بیشتر نیاز ندارد.

```rust
#[derive(Debug, PartialEq, Eq, Ord, PartialOrd, Hash, Clone)]
struct HoldsAString {
    the_string: String,
}

fn main() {
    let my_string = HoldsAString {
        the_string: "Here I am!".to_string(),
    };
    println!("{:?}", my_string);
}
```

همچنین، می‌توانید یک struct قابل `Copy` بسازید. البته اگر و فقط اگر تمام فیلدهای آن ویژگی `Copy` را داشته باشند. `HoldsAString` دارای یک فیلد با تایپ `String` است که می‌دانیم کپی‌تایپ نیست، بنابراین نمی‌توانید از `#[derive(Copy)]` برای این struct استفاده کنید. اما برای struct در مثال زیر می‌توانید:

```rust
#[derive(Clone, Copy)] // You also need Clone to use Copy
struct NumberAndBool {
    number: i32, // i32 is Copy
    true_or_false: bool // bool is also Copy. So no problem
}

fn does_nothing(input: NumberAndBool) {

}

fn main() {
    let number_and_bool = NumberAndBool {
        number: 8,
        true_or_false: true
    };

    does_nothing(number_and_bool);
    does_nothing(number_and_bool); // If it didn't have copy, this would make an error
}
```

## [cfg()]
‫`#[cfg()]` مخفف «configuration» به معنای «پیکربندی» است و به کامپایلر می‌گوید که آیا کد را اجرا کند یا نه. معمولا آن را به این صورت می بینید: `#[cfg(test)]`. از آن هنگام نوشتن توابع تست استفاده می‌کنیم تا کامپایلر بداند که نباید آنها را اجرا کند مگر اینکه در حال تست باشید. به این شکل می‌توانید تست‌هایی را برای اطمینان از اینکه کد طبق انتظار کار می‌کند در کنار کد اصلی داشته باشید، اما کامپایلر آنها را اجرا نمی‌کند مگر اینکه شما به آن بگویید.

یک مثال دیگر با استفاده از `cfg` که شاید زیاد ببینید `target_os` است: `#[cfg(target_os = "windows")]`. با استفاده از آن می‌توانید به کامپایلر بگویید که کد را فقط روی یک سیستم‌عامل مشخص، مثلا ویندوز یا لینوکس یا هر چیز دیگری اجرا کند.

## [no_std]
‫`#![no_std]` یک attribute جالب است که به Rust می‌گوید کتابخانه استاندارد را وارد نکند. این بدان معناست که شما `Vec` یا `String` و هر چیز دیگری از کتابخانه استاندارد را ندارید. این را معمولا در کدی که برای دستگاه‌های کوچک، که حافظه یا فضای ذخیره‌سازی زیادی ندارند مشاهده خواهید کرد.

شما می توانید مستندات تعداد زیادی attribute دیگر را که در موردشان در این فصل حرفی نزدیم در مستندات Rust در [این لینک](https://doc.rust-lang.org/reference/attributes.html) ببینید.


