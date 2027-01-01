# ‫Crate و module

هر بار که کدی را در Rust می‌نویسید، آن را در یک `crate` می‌نویسید. `crate` فایل یا فایل‌هایی است که برای کار کردن کد شما در کنار هم قرار می‌گیرند. در داخل فایلی که می‌نویسید، می‌توانید یک `mod` نیز بسازید. `mod` فضایی برای توابع، structها و غیره است و به چند دلیل استفاده می‌شود:

- ساختن کد: به شما کمک می‌کند در مورد ساختار کلی کد خود فکر کنید. این می‌تواند مهم باشد زیرا کد شما بزرگتر و بزرگتر می‌شود.
- خواندن کد: مردم می‌توانند کد شما را راحت تر درک کنند. برای مثال، نام `std::collections::HashMap` به شما می‌گوید که در `std` داخل ماژول `collections` قرار دارد. این به شما اشاره می‌کند که شاید تایپ‌های مجموعه‌ای بیشتری در `collections` وجود داشته باشد که می‌توانید امتحان کنید.
- حریم خصوصی: همه چیز به صورت خصوصی شروع می‌شود. این به شما امکان می‌دهد تا از استفاده مستقیم کاربران از توابع جلوگیری کنید.

برای ایجاد یک `mod`، فقط `mod` را بنویسید و یک بلوک کد را با `{}` شروع کنید. ما یک ماژول به نام `print_things` خواهیم ساخت که دارای عملکردهای مرتبط با چاپ است.

```rust
mod print_things {
    use std::fmt::Display;

    fn prints_one_thing<T: Display>(input: T) { // Print anything that implements Display
        println!("{}", input)
    }
}

fn main() {}
```

می بینید که ما `use std::fmt::Display;` را داخل `print_things` نوشتیم، چراکه این یک فضای جداگانه است. اگر `use std::fmt::Display;` را در `main()` می‌نوشتیم، کمکی نمی‌کرد. همچنین، در حال حاضر هنوز نمی‌توانیم تابع `prints_one_thing` را از `main()` فراخوانی کنیم. بدون کلمه کلیدی `pub` در مقابل `fn` یک تابع خصوصی باقی می‌ماند. بیایید سعی کنیم آن را بدون `pub` فراخوانی کنیم:

```rust
// 🚧
fn main() {
    crate::print_things::prints_one_thing(6);
}
```

‫`crate` به معنای «داخل همین پروژه» است، اما برای مثال ساده‌ی ما که همین یک فایل را دارد، «داخل همین فایل» معنی می‌دهد. در داخل آن مود `print_things` و سپس تابع `prints_one_thing()` قرار دارد. می‌توانید هر بار آن را بنویسید، یا می‌توانید `use` را برای `import`(وارد) کردن آن بنویسید. حالا می‌توانیم خطایی را ببینیم که می‌گوید این یک تابع خصوصی است:

```rust
// ⚠️
mod print_things {
    use std::fmt::Display;

    fn prints_one_thing<T: Display>(input: T) {
        println!("{}", input)
    }
}

fn main() {
    use crate::print_things::prints_one_thing;

    prints_one_thing(6);
    prints_one_thing("Trying to print a string...".to_string());
}
```

پیام خطایی که نمایش داده می‌شود:

```text
error[E0603]: function `prints_one_thing` is private
  --> src\main.rs:10:30
   |
10 |     use crate::print_things::prints_one_thing;
   |                              ^^^^^^^^^^^^^^^^ private function
   |
note: the function `prints_one_thing` is defined here
  --> src\main.rs:4:5
   |
4  |     fn prints_one_thing<T: Display>(input: T) {
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```
درک اینکه تابع `prints_one_thing` خصوصی است آسان است. همچنین با `src\main.rs:4:5` به ما نشان می‌دهد که کجا تابع را پیدا کنیم. این مفید است زیرا شما می توانید `mod` را نه فقط در یک فایل، بلکه در تعداد زیادی فایل دیگر نیز بنویسید.

حالا فقط به جای `fn` می‌نویسیم `pub fn` و همه چیز کار می‌کند.

```rust
mod print_things {
    use std::fmt::Display;

    pub fn prints_one_thing<T: Display>(input: T) {
        println!("{}", input)
    }
}

fn main() {
    use crate::print_things::prints_one_thing;

    prints_one_thing(6);
    prints_one_thing("Trying to print a string...".to_string());
}
```

این را چاپ می‌کند:

```text
6
Trying to print a string...
```

در مورد `pub` برای struct، enum، trait یا ماژول چطور؟ `pub` برای آن‌ها اینگونه عمل می کند:

- ‫`pub` برای یک struct: آن را عمومی می‌کند، اما آیتم‌ها عمومی نیستند. برای عمومی کردن هر آیتم، باید `pub` را برای آن هم بنویسید.
- ‫`pub` برای یک enum یا trait: همه چیز عمومی می‌شود. این منطقی است زیرا trait مربوط به دادن رفتار یکسان به چیزی است. و enumها در مورد انتخاب بین آیتم‌ها هستند و برای انتخاب آنها باید همه آنها را ببینید.
- ‫`pub` برای یک ماژول: یک ماژول سطح بالا `pub` خواهد بود زیرا اگر `pub` نباشد، هیچ‌کس نمی‌تواند به چیزی در آن دسترسی پیدا کند. اما ماژول‌های داخل ماژول‌ها برای عمومی بودن نیاز به `pub` دارند.

بنابراین بیایید یک struct به نام `Billy` در داخل `print_things` قرار دهیم. این struct تقریبا عمومی خواهد بود، اما نه کاملا. struct عمومی است، بنابراین می‌نویسیم `pub struct Billy`. داخل آن یک `name` و `times_to_print` خواهیم داشت. `name` عمومی نخواهد بود، زیرا در حال حاضر ما کاربر را در مورد نام به "Billy" محدود کرده‌ایم و قرار نیست نام دیگری انتخاب شود `"Billy".to_string()`. اما کاربر می‌تواند تعداد دفعات چاپ را انتخاب کند پس `times_to_print` یک فیلد عمومی خواهد بود. به نظر می‌رسد این کد خوب باشد:

```rust
mod print_things {
    use std::fmt::{Display, Debug};

    #[derive(Debug)]
    pub struct Billy { // Billy is public
        name: String, // but name is private.
        pub times_to_print: u32,
    }

    impl Billy {
        pub fn new(times_to_print: u32) -> Self { // That means the user needs to use new to create a Billy. The user can only change the number of times_to_print
            Self {
                name: "Billy".to_string(), // We choose the name - the user can't
                times_to_print,
            }
        }

        pub fn print_billy(&self) { // This function prints a Billy
            for _ in 0..self.times_to_print {
                println!("{:?}", self.name);
            }
        }
    }

    pub fn prints_one_thing<T: Display>(input: T) {
        println!("{}", input)
    }
}

fn main() {
    use crate::print_things::*; // Now we use *. This imports everything from print_things

    let my_billy = Billy::new(3);
    my_billy.print_billy();
}
```

این چاپ خواهد شد:

```text
"Billy"
"Billy"
"Billy"
```

به `*` وقتی که از آن برای وارد کردن همه چیز استفاده می‌کنید، «اپراتور glob» گفته می‌شود. glob مخفف «global» و در این‌جا به معنای «سراسری» یا «همه چیزها» است.

در داخل یک `mod` می‌توانید `mod`های دیگری ایجاد کنید. یک mod فرزند (یک mod در داخل یک mod) همیشه می‌تواند از هر چیزی در mod والد استفاده کند. شما می‌توانید این را در مثال بعدی ببینید که در آن ما یک `mod city` در داخل `mod province` در داخل `mod country` داریم(شهر/استان/کشور).

شما می‌توانید ساختار را اینگونه در نظر بگیرید: شما و دوستتان حتی اگر در یک کشور باشید، ممکن است با هم در یک استان نباشید. و حتی اگر در یک استان باشید، ممکن است در یک شهر نباشید. اما اگر با هم در یک شهر هستید، در یک استان و در یک کشور هستید.


```rust
mod country { // ماژول اصلی همیشه عمومی است
    fn print_country(country: &str) { // این یک تابع عمومی نیست
        println!("We are in the country of {}", country);
    }
    pub mod province { // مود را عمومی می‌کنیم

        fn print_province(province: &str) { // این هم یک تابع خصوصی است
            println!("in the province of {}", province);
        }

        pub mod city { // مود عمومی
            pub fn print_city(country: &str, province: &str, city: &str) {  // ولی این تابع عمومی است
                crate::country::print_country(country);
                crate::country::province::print_province(province);
                println!("in the city of {}", city);
            }
        }
    }
}

fn main() {
    crate::country::province::city::print_city("Canada", "New Brunswick", "Moncton");
}
```

بخش جالب این است که `print_city` می‌تواند به `print_province` و `print_country` دسترسی داشته باشد. دلیلش این است که `mod city` داخل دو mod دیگر قرار دارد، به همین خاطر برای استفاده از `print_province` به `pub` در مقابل آن نیازی ندارد. و این منطقی است: یک شهر برای حضور در یک استان و داخل یک کشور نیازی به انجام کاری ندارد.

احتمالا متوجه شده‌اید که `crate::country::province::print_province(province);` بسیار طولانی است. وقتی داخل یک ماژول هستیم، می‌توانیم از `super` برای آوردن آیتم‌ها از بالا استفاده کنیم. در واقع خود کلمه super در اینجا به معنای «بالاتر» است، مترادف «ارشد یا مافوق»، یا همان «والد» برای «فرزند». در مثال ما فقط یک بار از تابع استفاده کردیم، اما اگر بیشتر از آن استفاده می‌کردیم، ایده‌ی خوبی است که آن را ipmort کنید. همچنین اگر خواندن کد شما را آسان‌تر کند، حتی اگر فقط یک بار از تابع استفاده کنید، می‌تواند ایده خوبی باشد.

بعد از این تغییرات، کد تقریبا همان است که بود، اما خواندن آن کمی ساده‌تر شده:

```rust
mod country {
    fn print_country(country: &str) {
        println!("We are in the country of {}", country);
    }
    pub mod province {
        fn print_province(province: &str) {
            println!("in the province of {}", province);
        }

        pub mod city {
            use super::super::*; // use everything in "above above": that means mod country
            use super::*;        // use everything in "above": that means mod province

            pub fn print_city(country: &str, province: &str, city: &str) {
                print_country(country);
                print_province(province);
                println!("in the city of {}", city);
            }
        }
    }
}

fn main() {
    use crate::country::province::city::print_city; // bring in the function

    print_city("Canada", "New Brunswick", "Moncton");
    print_city("Korea", "Gyeonggi-do", "Gwangju"); // Now it's less work to use it again
}
```


