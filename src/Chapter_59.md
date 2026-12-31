# تست

اکنون که ماژول‌ها را درک می‌کنیم، تست موضوع خوبی برای یادگیری است. تست کردن کد در Rust بسیار آسان است، زیرا می‌توانید تست‌هایی را درست در کنار کد خود بنویسید.

ساده ترین راه برای شروع آزمایش اضافه کردن `#[test]` به بالای یک تابع است. در اینجا یک مثال ساده داریم:

```rust
#[test]
fn two_is_two() {
    assert_eq!(2, 2);
}
```

اما اگر بخواهید آن را در Playground اجرا کنید، این خطا را نشان می دهد: ``error[E0601]: `main` function not found in crate `playground`` پیدا نشد. دلیلش این است که شما از _Run_ برای تست‌ها استفاده نمی کنید، بلکه از _Test_ استفاده می‌کنید. همچنین، شما از تابع `main()` برای تست‌ها استفاده نمی‌کنید، آنها بیرون می‌مانند. برای اجرای آن در Playground، روی `···` در کنار _RUN_ کلیک کنید و آن را به _Test_ تغییر دهید. حالا اگر روی آن کلیک کنید، تست را اجرا می کند. (اگر Rust را قبلا نصب کرده‌اید، برای این کار عبارت `cargo test` را تایپ کنید)

خروجی این خواهد بود:

```text
running 1 test
test two_is_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

بیایید `assert_eq!(2, 2)` را به `assert_eq!(2, 3)` تغییر دهیم و ببینیم چه اتفاقی می‌افتد. هنگامی که یک تست با شکست مواجه می‌شود، اطلاعات بسیار بیشتری دریافت می‌کنید:

```text
running 1 test
test two_is_two ... FAILED

failures:

---- two_is_two stdout ----
thread 'two_is_two' panicked at 'assertion failed: `(left == right)`
  left: `2`,
 right: `3`', src/lib.rs:3:5
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace


failures:
    two_is_two

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

‫`assert_eq!(left, right)` راه اصلی برای تست یک تابع در Rust است. اگر کار نکرد، یعنی مقادیر متفاوتی را مقایسه کرده: چپ 2 است، اما سمت راست 3 است.

‫`RUST_BACKTRACE=1` به چه معناست؟ این تنظیمی است در کامپیوتر شما که باعث می‌شود کامپایلر اطلاعات بیشتری در مورد خطاها ارایه کند. خوشبختانه Playground نیز آن را دارد: روی `···` در کنار `STABLE` کلیک کنید و backtrace را روی `ENABLED` قرار دهید. اگر این کار را انجام دهید، **خیلی** اطلاعات بیشتری به شما می‌دهد:

```text
failures:

---- two_is_two stdout ----
thread 'two_is_two' panicked at 'assertion failed: `(left == right)`
  left: `2`,
 right: `3`', src/lib.rs:3:5
stack backtrace:
   0: rust_begin_unwind
             at /rustc/cb75ad5db02783e8b0222fee363c5f63f7e2cf5b/library/std/src/panicking.rs:493:5
   1: core::panicking::panic_fmt
             at /rustc/cb75ad5db02783e8b0222fee363c5f63f7e2cf5b/library/core/src/panicking.rs:92:14
   2: playground::two_is_two
             at ./src/lib.rs:3:5
   3: playground::two_is_two::{{closure}}
             at ./src/lib.rs:2:1
   4: core::ops::function::FnOnce::call_once
             at /rustc/cb75ad5db02783e8b0222fee363c5f63f7e2cf5b/library/core/src/ops/function.rs:227:5
   5: core::ops::function::FnOnce::call_once
             at /rustc/cb75ad5db02783e8b0222fee363c5f63f7e2cf5b/library/core/src/ops/function.rs:227:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.


failures:
    two_is_two

test result: FAILED. 0 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
```

معمولا نیازی به استفاده از Backtrace ندارید مگر اینکه واقعا نتوانید پیدا کنید که مشکل از کجاست. اما خوشبختانه ما نیازی به درک همه آن نداریم. اگر به خواندن ادامه دهید، در نهایت خط 2 را می‌بینید که در آن کلمه `playground` نوشته شده است، این جایی است که در مورد کد شما صحبت می‌کند. همه چیزهای دیگر مربوط به کاری است که Rust در کتابخانه‌های دیگر برای اجرای برنامه شما انجام می‌دهد. اما این دو خط به شما نشان می‌دهد که به خط 2 و خط 3 playground نگاه کرده است، که یک اشاره برای بررسی وجود دارد. دوباره آن قسمت را ببینیم:

```text
   2: playground::two_is_two
             at ./src/lib.rs:3:5
   3: playground::two_is_two::{{closure}}
             at ./src/lib.rs:2:1
```

حالا بیایید دوباره backtrace را خاموش کنیم و به تست‌های معمولی برگردیم. اکنون چند تابع دیگر را می‌نویسیم و از توابع تست برای آزمایش آن‌ها استفاده می‌کنیم:

```rust
fn return_two() -> i8 {
    2
}
#[test]
fn it_returns_two() {
    assert_eq!(return_two(), 2);
}

fn return_six() -> i8 {
    4 + return_two()
}
#[test]
fn it_returns_six() {
    assert_eq!(return_six(), 6)
}
```

حالا هر دو تست را اجرا میکند:

```text
running 2 tests
test it_returns_two ... ok
test it_returns_six ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

خیلی سخت نبود.

معمولا می‌خواهید تست‌ها را در ماژول خودشان قرار دهید. برای انجام این کار، از همان کلمه کلیدی `mod` استفاده کنید و `#[cfg(test)]` را بالای آن اضافه کنید(مطمینم که فراموش نکرده‌اید: `cfg` مخفف «configure» به معنای پیکربندی است). همچنین در بالای هر تست هم `#[test]` را بنویسید، به این دلیل که اگر به جای playground کدتان را با کامپایلر نصب شده Rust روی کامپیوتر اجرا کنید، می‌توانید آزمایش‌های پیچیده‌تری انجام دهید. شما می‌توانید یک تست یا همه آنها را اجرا کنید یا چند تست را اجرا کنید. همچنین فراموش نکنید که `use super::*;` را هم بنویسید، زیرا ماژول تست باید از توابع بالای خود استفاده کند. حالا کد ما به این صورت خواهد بود:

```rust
fn return_two() -> i8 {
    2
}
fn return_six() -> i8 {
    4 + return_two()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_returns_six() {
        assert_eq!(return_six(), 6)
    }
    #[test]
    fn it_returns_two() {
        assert_eq!(return_two(), 2);
    }
}
```

