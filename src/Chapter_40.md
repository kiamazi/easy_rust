# Cow

این نام مخفف «clone on write» به معنی «کلون کردن هنگام نوشتن» است، با گاو، آن را اشتباه نگیرید.

‫Cow یک enum بسیار راحت است. به شما امکان می‌دهد در صورت عدم نیاز به `String` یک `&str` و در صورت نیاز `String` را برگردانید. (همچنین می‌تواند همین کار را با آرایه در مقابل Vec و غیره انجام دهد)

برای درک آن، اجازه دهید به اعلان آن نگاه کنیم. می‌گوید:

```rust
pub enum Cow<'a, B>
where
    B: 'a + ToOwned + ?Sized,
 {
    Borrowed(&'a B),
    Owned(<B as ToOwned>::Owned),
}

fn main() {}
```

حالا دیگر می‌دانیم که `'a` یعنی با referenceها کار می‌کند. ویژگی `ToOwned` به این معنی است که تایپی است که می‌تواند به یک تایپ دارای مالکیت تبدیل شود. برای مثال، `str` معمولا یک reference (`&str`) است و می‌توانید آن را به یک `String` مالکیت‌دار تبدیل کنید.

بعدی `?Sized` است، به معنای «شاید اندازه مشخص داشته باشد، شاید هم نه». تقریبا هر تایپ در Rust دارای اندازه است، اما انواعی مانند `str` اینگونه نیستند. به همین دلیل است که ما به یک `&` برای `str` نیاز داریم، زیرا کامپایلر اندازه را نمی‌داند. بنابراین اگر یک ویژگی می‌خواهید که بتواند از چیزی مانند `str` استفاده کند، `?Sized` را اضافه کنید.

بعدی واریانت‌های `enum` هستند. `Borrowed` و `Owned`.

تصور کنید تابعی دارید که`Cow<'static, str>` را برمی‌گرداند. اگر به تابع بگویید `"My message".into()` را برگرداند، به تایپ نگاه می‌کند: "My message" یک `str` است. این یک نوع `Borrowed`(قرض گرفته شده) است، بنابراین `Borrowed(&'a B)` را انتخاب می‌کند و تبدیل به `Cow::Borrowed(&'static str)` می‌شود.

و اگر یک `format!("{}", "My message").into()` به آن بدهید، به تایپ آن نگاه می‌کند. این بار یک `String` است، زیرا `format!` یک `String` می‌سازد. بنابراین این بار `Owned` را انتخاب می‌کند.

در اینجا به یک مثال برای امتحان کردن `Cow` نگاه می‌کنیم. ما یک عدد را در تابعی قرار می دهیم که یک `Cow<'static, str>` را برمی‌گرداند. بسته به عدد، `&str` یا `String` ایجاد می‌کند. سپس از `.into()` برای تبدیل آن به `Cow` استفاده می‌کنیم. وقتی این کار را انجام می‌دهیم، `Cow::Borrowed` یا `Cow::Owned` را انتخاب می‌کند. سپس ما یک مطابقت انجام می‌دهیم تا ببینیم کدام یک را انتخاب کرده است.

```rust
use std::borrow::Cow;

fn modulo_3(input: u8) -> Cow<'static, str> {
    match input % 3 {
        0 => "Remainder is 0".into(),
        1 => "Remainder is 1".into(),
        remainder => format!("Remainder is {}", remainder).into(),
    }
}

fn main() {
    for number in 1..=6 {
        match modulo_3(number) {
            Cow::Borrowed(message) => println!("{} went in. The Cow is borrowed with this message: {}", number, message),
            Cow::Owned(message) => println!("{} went in. The Cow is owned with this message: {}", number, message),
        }
    }
}
```

این چاپ می‌شود:

```text
1 went in. The Cow is borrowed with this message: Remainder is 1
2 went in. The Cow is owned with this message: Remainder is 2
3 went in. The Cow is borrowed with this message: Remainder is 0
4 went in. The Cow is borrowed with this message: Remainder is 1
5 went in. The Cow is owned with this message: Remainder is 2
6 went in. The Cow is borrowed with this message: Remainder is 0
```

‫`Cow` متدهای دیگری هم دارد، مانند `into_owned` یا `into_borrowed`، در صورت نیاز می‌توانید آن را تغییر دهید.


