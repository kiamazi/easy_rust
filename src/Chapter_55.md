# ‫Box اطراف traitها

‫`Box` برای بازگرداندن traitها بسیار کاربردی است. دیدیم که می‌توانید traitها را در توابع عمومی مانند این مثال بنویسید:

```rust
use std::fmt::Display;

struct DoesntImplementDisplay {}

fn displays_it<T: Display>(input: T) {
    println!("{}", input);
}

fn main() {}
```

این تابع فقط ورودی‌هایی با ویژگی `Display` را می‌گیرد، بنابراین نمی تواند ساختار `DoesntImplementDisplay` ما را بپذیرد. اما می‌تواند بسیاری از تایپ‌های دیگر مانند `String` را دریافت کند.

شما همچنین دیدید که ما می‌توانیم از `impl Trait` برای بازگرداندن traitها یا closureهای دیگر استفاده کنیم. `Box` را می توان به روشی مشابه استفاده کرد. شما می‌توانید از یک `Box` استفاده کنید زیرا در غیر این صورت کامپایلر اندازه مقدار را نمی‌داند. این مثال نشان می دهد که یک trait را می‌توان روی چیزی با هر اندازه‌ای استفاده کرد:

```rust
#![allow(dead_code)] // Tell the compiler to be quiet
use std::mem::size_of; // This gives the size of a type

trait JustATrait {} // We will implement this on everything

enum EnumOfNumbers {
    I8(i8),
    AnotherI8(i8),
    OneMoreI8(i8),
}
impl JustATrait for EnumOfNumbers {}

struct StructOfNumbers {
    an_i8: i8,
    another_i8: i8,
    one_more_i8: i8,
}
impl JustATrait for StructOfNumbers {}

enum EnumOfOtherTypes {
    I8(i8),
    AnotherI8(i8),
    Collection(Vec<String>),
}
impl JustATrait for EnumOfOtherTypes {}

struct StructOfOtherTypes {
    an_i8: i8,
    another_i8: i8,
    a_collection: Vec<String>,
}
impl JustATrait for StructOfOtherTypes {}

struct ArrayAndI8 {
    array: [i8; 1000], // This one will be very large
    an_i8: i8,
    in_u8: u8,
}
impl JustATrait for ArrayAndI8 {}

fn main() {
    println!(
        "{}, {}, {}, {}, {}",
        size_of::<EnumOfNumbers>(),
        size_of::<StructOfNumbers>(),
        size_of::<EnumOfOtherTypes>(),
        size_of::<StructOfOtherTypes>(),
        size_of::<ArrayAndI8>(),
    );
}
```

وقتی اندازه اینها را چاپ می کنیم، `2, 3, 32, 32, 1002` نمایش داده می‌شود. اما اگر این کار را انجام دهید، کامپایلر یک پیام خطا نشان می‌دهد:

```rust
// ⚠️
fn returns_just_a_trait() -> JustATrait {
    let some_enum = EnumOfNumbers::I8(8);
    some_enum
}
```

می‌گوید:

```text
error[E0746]: return type cannot have an unboxed trait object
  --> src\main.rs:53:30
   |
53 | fn returns_just_a_trait() -> JustATrait {
   |                              ^^^^^^^^^^ doesn't have a size known at compile-time
```

و این درست است، زیرا اندازه می تواند 2، 3، 32، 1002 یا هر چیز دیگری باشد. بنابراین آن را در `Box` قرار می‌دهیم. در اینجا کلمه کلیدی `dyn` را نیز اضافه می کنیم. `dyn` کلمه‌ای است که به ما نشان می‌دهد در مورد یک trait صحبت می‌کنیم، نه یک struct یا چیز دیگری.

بنابراین می‌توانید تابع را به این شکل تغییر دهید:

```rust
// 🚧
fn returns_just_a_trait() -> Box<dyn JustATrait> {
    let some_enum = EnumOfNumbers::I8(8);
    Box::new(some_enum)
}
```

و اکنون کار می‌کند، زیرا روی stack فقط یک `Box` است و ما اندازه `Box` را می‌دانیم.

شما این را به شکل `Box<dyn Error>` زیاد می‌بینید، زیرا گاهی اوقات ممکن است بیش از یک خطای احتمالی وجود داشته باشد.

ما می‌توانیم به سرعت دو نوع خطا ایجاد کنیم تا این را نشان دهیم. برای ایجاد یک نوع خطای رسمی، باید `std::error::Error` را برای آن پیاده‌سازی کنیم. این بخش آسان است: فقط `impl std::error::Error {}` را می‌نویسیم. اما خطاها همچنین به `Debug` و `Display` نیاز دارند تا بتوانند اطلاعاتی درباره مشکل ارایه دهند. `Debug` راحت است، به راحتی می‌نویسیم `#[derive(Debug)]`، اما `Display` به متد `.fmt()` نیاز دارد. قبلا یک بار این کار را انجام دادیم.

کد به شکل زیر است:

```rust
use std::error::Error;
use std::fmt;

#[derive(Debug)]
struct ErrorOne;

impl Error for ErrorOne {} // Now it is an error type with Debug. Time for Display:

impl fmt::Display for ErrorOne {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "You got the first error!") // All it does is write this message
    }
}


#[derive(Debug)] // Do the same thing with ErrorTwo
struct ErrorTwo;

impl Error for ErrorTwo {}

impl fmt::Display for ErrorTwo {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "You got the second error!")
    }
}

// Make a function that just returns a String or an error
fn returns_errors(input: u8) -> Result<String, Box<dyn Error>> { // With Box<dyn Error> you can return anything that has the Error trait

    match input {
        0 => Err(Box::new(ErrorOne)), // Don't forget to put it in a box
        1 => Err(Box::new(ErrorTwo)),
        _ => Ok("Looks fine to me".to_string()), // This is the success type
    }

}

fn main() {

    let vec_of_u8s = vec![0_u8, 1, 80]; // Three numbers to try out

    for number in vec_of_u8s {
        match returns_errors(number) {
            Ok(input) => println!("{}", input),
            Err(message) => println!("{}", message),
        }
    }
}
```

این چاپ خواهد شد:

```text
You got the first error!
You got the second error!
Looks fine to me
```

اگر `Box<dyn Error>` را نداشتیم و این را می‌نوشتیم، مشکل داشتیم:

```rust
// ⚠️
fn returns_errors(input: u8) -> Result<String, Error> {
    match input {
        0 => Err(ErrorOne),
        1 => Err(ErrorTwo),
        _ => Ok("Looks fine to me".to_string()),
    }
}
```

به شما خواهد گفت:

```text
21  | fn returns_errors(input: u8) -> Result<String, Error> {
    |                                 ^^^^^^^^^^^^^^^^^^^^^ doesn't have a size known at compile-time
```

این تعجب آور نیست، زیرا می‌دانیم که یک trait می‌تواند روی بسیاری از چیزها کار کند و هر کدام اندازه‌های متفاوتی دارند.


