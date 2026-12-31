# نمایش و اشکال‌زدا (Display, Dibug)
**[این فصل را در YouTube ببینید](https://youtu.be/jd3pC248c0o)**

متغیرهای ساده در Rust را می توان با `{}` در داخل `println!` چاپ کرد، اما برخی از متغیرها را نمی‌توان با این روش چاپ کرد و شما باید **چاپ اشکال زدا (debug print)** را انجام دهید. debug print برای برنامه‌نویس چاپ می‌شود، زیرا معمولا اطلاعات بیشتری را نشان می‌دهد. اشکال زدایی گاهی زیبا به نظر نمی‌رسد، زیرا اطلاعات اضافی برای کمک به شما دارد.

چگونه متوجه می شوید که به `{:?}` و نه `{}` نیاز دارید؟ کامپایلر به شما خواهد گفت. مثلا:

```rust
// ⚠️
fn main() {
    let doesnt_print = ();
    println!("This will not print: {}", doesnt_print); // ⚠️
}
```

وقتی این کد را اجرا می‌کنیم، کامپایلر می گوید:

```text
error[E0277]: `()` doesn't implement `std::fmt::Display`
 --> src\main.rs:3:41
  |
3 |     println!("This will not print: {}", doesnt_print);
  |                                         ^^^^^^^^^^^^ `()` cannot be formatted with the default formatter
  |
  = help: the trait `std::fmt::Display` is not implemented for `()`
  = note: in format strings you may be able to use `{:?}` (or {:#?} for pretty-print) instead
  = note: required by `std::fmt::Display::fmt`
  = note: this error originates in a macro (in Nightly builds, run with -Z macro-backtrace for more info)
```

که اطلاعات زیادی را نمایش می‌دهد. اما بخش مهم آن، این است: `you may be able to use {:?} (or {:#?} for pretty-print) instead`. به شما پیشنهاد می‌دهد که می‌توانید `{:?}` و یا `{:#?}` را امتحان کنید.

`{:#?}` یا (چاپ زیبا) مانند `{:?}` است اما با قالب بندی متنوع‌تر و در خطوط بیشتری چاپ می‌شود.

بنابراین Display یا «نمایش» به معنای چاپ با `{}` و Debug یا «نمایش اشکال زدا» به معنای چاپ با `{:?}` است.

یک چیز دیگر: اگر خط جدیدی نمی‌خواهید، می‌توانید از `print!` بدون `ln` استفاده کنید.

```rust
fn main() {
print!("این یک خط جدید چاپ نمی کند");
println!("، بنابراین این در همان خط خواهد بود");
}
```

 چاپ می‌شود: `این یک خط جدید چاپ نمی کند، بنابراین این در همان خط خواهد بود`.


