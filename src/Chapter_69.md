# cargo doc

شاید متوجه شده باشید که مستندات مختلف در Rust تقریبا همیشه یکسان به نظر می‌رسند. در سمت چپ می‌توانید `struct` و `trait` را ببینید، نمونه‌های کد در سمت راست هستند، و غیره. این به این دلیل است که شما می‌توانید به‌طور خودکار فقط با تایپ کردن `cargo doc` مستندسازی کنید.

حتی ساختن یک پروژه که هیچ کاری نمی‌کند هم می‌تواند به شما در یادگیری traitهای Rust کمک کند. برای مثال، در اینجا دو struct وجود دارد که تقریبا هیچ کاری انجام نمی‌دهند، و یک `fn main()` که آن هم هیچ کاری انجام نمی‌دهد.

```rust
struct DoesNothing {}
struct PrintThing {}

impl PrintThing {
    fn prints_something() {
        println!("I am printing something");
    }
}

fn main() {}
```


اما اگر `cargo doc --open` را اجرا کنید، می‌توانید اطلاعات بسیار بیشتری از آنچه انتظار داشتید ببینید. در صفحه نخست به شما این را نشان می‌دهد:

```text
Crate rust_book

Structs
DoesNothing
PrintThing

Functions
main
```

اما اگر روی یکی از structها کلیک کنید، traitهای زیادی را به شما نشان می‌دهد که فکر نمی‌کردید وجود داشته باشند:

```text
Struct rust_book::DoesNothing
[+] Show declaration
Auto Trait Implementations
impl RefUnwindSafe for DoesNothing
impl Send for DoesNothing
impl Sync for DoesNothing
impl Unpin for DoesNothing
impl UnwindSafe for DoesNothing
Blanket Implementations
impl<T> Any for T
where
    T: 'static + ?Sized,
[src]
[+]
impl<T> Borrow<T> for T
where
    T: ?Sized,
[src]
[+]
impl<T> BorrowMut<T> for T
where
    T: ?Sized,
[src]
[+]
impl<T> From<T> for T
[src]
[+]
impl<T, U> Into<U> for T
where
    U: From<T>,
[src]
[+]
impl<T, U> TryFrom<U> for T
where
    U: Into<T>,
[src]
[+]
impl<T, U> TryInto<U> for T
where
    U: TryFrom<T>,
```

این به دلیل تمام traitهایی است که Rust به طور خودکار برای هر تایپ ایجاد می‌کند.

اگر تعدادی کامنت-سَنَد(کامنت‌هایی که به جای `//` با `///` نوشته می‌شوند) را اضافه کنیم، می‌توانید آنها را هم هنگام اجرای `cargo doc` ببینید.

```rust
/// This is a struct that does nothing
struct DoesNothing {}
/// This struct only has one method.
struct PrintThing {}
/// It just prints the same message.
impl PrintThing {
    fn prints_something() {
        println!("I am printing something");
    }
}

fn main() {}
```


اکنون چاپ خواهد شد:

```text
Crate rust_book
Structs
DoesNothing This is a struct that does nothing
PrintThing  This struct only has one method.
Functions
main
```

وقتی از crateهای دیگران استفاده می‌کنید، `cargo doc` بسیار مفید خواهد بود. از آنجایی که این crateها همه در وب‌سایت‌های مختلف هستند، جستجوی همه آنها ممکن است کمی طول بکشد. اما اگر از `cargo doc` استفاده کنید، همه آنها را در یک مکان روی هارد دیسک خود خواهید داشت.


