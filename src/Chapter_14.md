# ارسال ارجاع(reference) به توابع
**این فصل را در YouTube ببینید: [مرجع غیرقابل تغییر](https://youtu.be/mKWXt9YTavc) و [مرجعات قابل تغییر](https://youtu.be/kJV1wIvAbyk)**

 ‫referenceها برای توابع بسیار مفید هستند. قانون مقادیر در Rust این است: «یک مقدار فقط می‌تواند یک مالک داشته باشد».

این کد کار نخواهد کرد:

```rust
fn print_country(country_name: String) {
    println!("{}", country_name);
}

fn main() {
    let country = String::from("Austria");
    print_country(country); // We print "Austria"
    print_country(country); // ⚠️
}
```

این کار نمی کند زیرا `country` از بین رفته است. بیایید کد را بررسی کنیم:

- گام ۱: یک `String` به نام `country` ایجاد می‌کنیم. `country` مالک `String` و تابع `main` مالک `country` است.
- گام ۲: `country` را به `print_country` می‌دهیم. تابع `print_country` یک `->` ندارد، بنابراین چیزی به تابع `main` بر نمی‌گرداند. پس از اتمام کار تابع `print_country` و برگشتن به تابع `main`، دیگر `String` ما مرده است و `country` دیگر در `main` وجود ندارد.(آن را در `print_country` رها کردیم تا بمیرد)
- گام ۳: ما مجددا سعی می‌کنیم`country` را به `print_country` بدهیم، اما قبلا این کار را انجام داده‌ایم و `country` دیگر در تابع `main` وجود ندارد که بخواهد آن را به کسی بدهد.

البته می‌توانیم کاری کنیم که `String`مان را از `print_country` پس بگیریم، اما کمی ناخوشایند است.

```rust
fn print_country(country_name: String) -> String {
    println!("{}", country_name);
    country_name // return it here
}

fn main() {
    let country = String::from("Austria");
    let country = print_country(country); // we have to use let here now to get the String back
    print_country(country);
}
```

حالا این چاپ خواهد شد:

```text
Austria
Austria
```

هرچند راه بسیار بهتری برای رفع این مشکل وجود دارد، افزودن `&`

```rust
fn print_country(country_name: &String) {
    println!("{}", country_name);
}

fn main() {
    let country = String::from("Austria");
    print_country(&country); // We print "Austria"
    print_country(&country); // That was fun, let's do it again!
}
```

اکنون `print_country()` تابعی است که یک reference به یک `String` را میگیرد: یک `&String` را. و ما با نوشتن `&country` برای آن یک reference را ارسال می‌کنیم. با این کار به تابع `print_country` می‌گوییم **"تو می توانی به چیزی که برایت فرستادم نگاه کنی، اما من مالکیت آن را حفظ خواهم کرد"**.




حالا بیایید کاری مشابه با یک reference قابل تغییر انجام دهیم. در اینجا نمونه‌ای از تابعی را داریم که از یک متغیر قابل تغییر استفاده می‌کند.

```rust
fn add_hungary(country_name: &mut String) { // first we say that the function takes a mutable reference
    country_name.push_str("-Hungary"); // push_str() adds a &str to a String
    println!("Now it says: {}", country_name);
}

fn main() {
    let mut country = String::from("Austria");
    add_hungary(&mut country); // we also need to give it a mutable reference.
}
```

این کد `Now it says: Austria-Hungary` را چاپ می کند.

بنابراین برای نتیجه گیری:

- `‫fn function_name(variable: String)` یک `String` را می گیرد و مالک آن است. اگر چیزی برنگرداند، متغیر در داخل تابع می‌میرد.
- ‫`fn function_name(variable: &String)` یک `String` را قرض می‌گیرد و می‌تواند به آن نگاه کند.
- ‫`fn function_name(variable: &mut String)` یک `String` را قرض می‌گیرد و می‌تواند آن را تغییر دهد.

بیایید یک مثال را بررسی کنیم که شبیه به یک refrence قابل تغییر عمل می‌کند، اما اینطور نیست.

```rust
fn main() {
    let country = String::from("Austria"); // country is not mutable, but we are going to print Austria-Hungary. How?
    adds_hungary(country);
}

fn adds_hungary(mut country: String) { // Here's how: adds_hungary takes the String and declares it mutable!
    country.push_str("-Hungary");
    println!("{}", country);
}
```

چه طور ممکنه؟ به این دلیل است که `mut country` یک refrence نیست: پس از دریافت، `adds_hungary` مالک `country` است. (به یاد داشته باشید، `String` را می گیرد نه `&String`). لحظه‌ای که `adds_hungary` را فرا می‌خوانید، مالک آن می‌شود. `country` دیگر ربطی به `String::from("Austria")` ندارد. بنابراین `adds_hungary` می‌تواند `country` را به‌عنوان قابل تغییر در نظر بگیرد، و انجام این کار کاملا ایمن است.

گزارش کارمندمان و وضعیت مدیر را به خاطر دارید؟ در این شرایط مثل این است که کارمند مالکیت کامپیوتر خود را به مدیر می‌دهد. کارمند دیگر هرگز آن را لمس نمی‌کند، بنابراین مدیر می‌تواند هر کاری که می‌خواهد با آن انجام دهد.


