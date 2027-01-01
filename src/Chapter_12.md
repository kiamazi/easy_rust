# رشته‌ها (String)
**[این فصل را در YouTube ببینید](https://youtu.be/pSyaGzGg26o)**

‫Rust دو نوع رشته اصلی دارد: `String` و `&str`. تفاوت آن‌ها در چیست؟

- ‫`&str` یک رشته ساده است. وقتی `let my_variable = "Hello, world!"` را می‌نویسید، یک `&str` ایجاد می‌کنید. `&str` بسیار سریع است.
- ‫`String` یک رشته پیچیده‌تر است. کمی کندتر است، اما عملکردهای بیشتری دارد. `String` یک اشاره‌گر است با داده‌هایی روی heap.

همچنین توجه داشته باشید که `&str` دارای `&` در جلوی آن است زیرا برای استفاده از `str` به یک مرجع نیاز دارید. این به دلیلی است که در بالا دیدیم: stack باید اندازه را بداند. بنابراین به آن یک `&` می‌دهیم که اندازه‌اش را می‌داند و آن را خوشحال می‌کنیم. همچنین، چون از `&` برای تعامل با `str` استفاده می‌کنید، مالک آن نیستید. اما `String` یک نوع **مالکیت** است. به زودی خواهیم فهمید که چرا دانستن آن مهم است.

‫`&str` و `String` هر دو `UTF-8` هستند. برای مثال می توانید بنویسید:

``` rust
fn main() {
    let name = "서태지"; // This is a Korean name. No problem, because a &str is UTF-8.
    let other_name = String::from("Adrian Fahrenheit Țepeș"); // Ț and ș are no problem in UTF-8.
}
```

می‌توانید در `String::from("Adrian Fahrenheit Țepeș")` ببینید که ساختن `String` از یک `&str` آسان است. با وجود تمام تفاوت‌هایشان، این دو نوع به شکل نزدیکی با یکدیگر مرتبط هستند.

به لطف UTF-8 حتی می‌توانید از ایموجی‌ها هم به راحتی در متن رشته‌ی خود استفاده کنید.

```rust
fn main() {
    let name = "😂";
    println!("My name is actually {}", name);
}
```

در کامپیوتر شما باید این متن چاپ شود: `My name is actually 😂`، مگر اینکه خط فرمان شما توانایی استفاده و چاپ `utf8` را نداشته باشد که در این‌صورت `My name is actually ` را چاپ خواهد کرد. اما Rust با ایموجی‌ها یا هر یونیکد دیگری مشکلی ندارد.

بیایید دوباره به دلیل استفاده از `&` برای `str` نگاه کنیم تا مطمین شویم که دلیلش را متوجه شده‌ایم.

- ‫`str` یک تایپ با اندازه پویا است (اندازه پویا = اندازه می‌تواند متفاوت باشد). برای مثال، نام‌های "서태지" و "Adrian Fahrenheit Țepeș" اندازه یکسانی ندارند:

```rust
fn main() {

    println!("A String is always {:?} bytes. It is Sized.", std::mem::size_of::<String>()); // std::mem::size_of::<Type>() به شما سایز یک نوع را به بایت می‌دهد
    println!("And an i8 is always {:?} bytes. It is Sized.", std::mem::size_of::<i8>());
    println!("And an f64 is always {:?} bytes. It is Sized.", std::mem::size_of::<f64>());
    println!("But a &str? It can be anything. '서태지' is {:?} bytes. It is not Sized.", std::mem::size_of_val("서태지")); // std::mem::size_of_val() به شما سایز یک متغیر را به بایت می‌دهد
    println!("And 'Adrian Fahrenheit Țepeș' is {:?} bytes. It is not Sized.", std::mem::size_of_val("Adrian Fahrenheit Țepeș"));
}
```

این را چاپ می‌کند:

```text
A String is always 24 bytes. It is Sized.
And an i8 is always 1 bytes. It is Sized.
And an f64 is always 8 bytes. It is Sized.
But a &str? It can be anything. '서태지' is 9 bytes. It is not Sized.
And 'Adrian Fahrenheit Țepeș' is 25 bytes. It is not Sized.
```

به همین دلیل است که ما به یک `&` نیاز داریم، زیرا `&` یک اشاره‌گر می‌سازد و Rust اندازه اشاره‌گر را می‌داند. بنابراین اشاره‌گر روی stack می‌رود. اگر آن را `str` می‌نوشتیم، Rust نمی‌دانست چه کاری انجام دهد زیرا اندازه را نمی‌دانست.



راه‌های زیادی برای ساخت `String` وجود دارد. در اینجا برخی از آن‌ها را مرور می‌کنیم:

- ‫`String::from("This is the string text");` این متدی برای `String` است که متنی را می‌گیرد و یک String از آن ایجاد می‌کند.
- ‫`"This is the string text".to_string()`. این روشی برای `&str` است که آن را به یک String تبدیل می‌کند.
- ماکرو `format!`. مانند `println!` است با این تفاوت که به جای چاپ، یک String ایجاد می‌کند. بنابراین می‌توانید این کار را انجام دهید:

```rust
fn main() {
    let my_name = "Billybrobby";
    let my_country = "USA";
    let my_home = "Korea";

    let together = format!(
        "I am {} and I come from {} but I live in {}.",
        my_name, my_country, my_home
    );
}
```

اکنون یک String به نام `together` داریم، اما هنوز آن را چاپ نکرده‌ایم.

- یکی دیگر از راه‌های ساخت یک String متد `.into()` است، اما کمی با روش‌هایی که قبلا گفتیم متفاوت است زیرا `.into()` فقط برای ساخت `String` نیست. برخی از تایپ‌ها به راحتی می‌توانند با استفاده از `From` و `.into()` به تایپ دیگری تبدیل شوند. و اگر `From` دارید، `.into()` را نیز دارید. `From` واضح‌تر است زیرا از قبل تایپ را مشخص کرده‌اید: شما و کامپایلر می‌دانید که `String::from(«Some str»)` یک `String` از یک `&str` است. اما با `.into()`، گاهی اوقات کامپایلر نمی‌داند شما چه چیزی می‌خواهید:

```rust
fn main() {
    let my_string = "Try to make this a String".into(); // ⚠️
}
```

‫Rust نمی‌داند چه تایپی را می‌خواهید، زیرا بسیاری از تایپ‌ها را می توان از `&str` ساخت. پیغام خطا به ما می‌گوید: «من می توانم یک `&str` را به چیزهای زیادی تبدیل کنم. کدام یک را می‌خواهید؟»

```text
error[E0282]: type annotations needed
 --> src\main.rs:2:9
  |
2 |     let my_string = "Try to make this a String".into();
  |         ^^^^^^^^^ consider giving `my_string` a type
```

بنابراین می‌توانید این کار را انجام دهید:

```rust
fn main() {
    let my_string: String = "Try to make this a String".into();
}
```

و اکنون یک رشته دریافت می‌کنید.


