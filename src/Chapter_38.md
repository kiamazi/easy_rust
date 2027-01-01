# طول عمر

طول عمر به این معنی است: «متغیر چه مدتی عمر می‌کند». شما فقط باید نگران طول عمر در مورد referencesها باشید. این به این دلیل است که referencesها نمی‌توانند بیشتر از شیئی که از آن آمده‌اند عمر کنند. به عنوان مثال، این تابع کار نمی‌کند:

```rust
fn returns_reference() -> &str {
    let my_string = String::from("I am a string");
    &my_string // ⚠️
}

fn main() {}
```

مشکل این است که `my_string` فقط در `returns_reference` زندگی می‌کند. ما سعی می‌کنیم `&my_string` را برگردانیم، اما `&my_string` نمی تواند بدون `my_string` وجود داشته باشد. بنابراین کامپایلر می گوید نه.

این کد نیز کار نمی‌کند:

```rust
fn returns_str() -> &str {
    let my_string = String::from("I am a string");
    "I am a str" // ⚠️
}

fn main() {
    let my_str = returns_str();
    println!("{}", my_str);
}
```

البته خیلی به کار کردن نزدیک است. کامپایلر می‌گوید:

```text
error[E0106]: missing lifetime specifier
 --> src\main.rs:6:21
  |
6 | fn returns_str() -> &str {
  |                     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but there is no value for it to be borrowed from
help: consider using the `'static` lifetime
  |
6 | fn returns_str() -> &'static str {
  |                     ^^^^^^^^
```

کامپایلر به ما می‌گوید «مشخص‌کننده‌ی طول عمر را فراموش کردید»(`missing lifetime specifier`). به این معنی است که باید یک `'` را به طول عمر اضافه کنیم. سپس می‌گوید که «این تابع یک مقدار قرض گرفته شده را بر می‌گرداند، اما مقداری برای قرض گرفتن از آن وجود ندارد»(`this function's return type contains a borrowed value, but there is no value for it to be borrowed from`). این یعنی که `I am a str` از هیچ چیزی قرض گرفته نشده. و در آخر هم می‌گوید «با نوشتن `&'static str` از *طول‌عمر ایستا* استفاده کنید»(`consider using the 'static lifetime`). کامپایلر می‌گوید که فکر می‌کند ما باید خروجی را به یک «رشته‌ی حرفی»(string literal) تبدیل کنیم.

حالا کار میکند:

```rust
fn returns_str() -> &'static str {
    let my_string = String::from("I am a string");
    "I am a str"
}

fn main() {
    let my_str = returns_str();
    println!("{}", my_str);
}
```

کار می‌کند چون ما یک `&str` را با یک طول عمر `static`(ایستا) برگرداندیم. در حالی که، `my_string` فقط می‌تواند به‌عنوان `String` برگردانده شود: نمی‌توانیم reference به آن را برگردانیم زیرا در خط بعدی می‌میرد.

بنابراین اکنون `fn returns_str() -> &'static str` به Rust می گوید: «نگران نباش، ما فقط یک string literal را برمی‌گردانیم». string literal در کل برنامه زنده می‌ماند، بنابراین Rust خوشحال است. این تا حدودی شبیه به جنریک است. وقتی به کامپایلر چیزی شبیه `<T: Display>` می‌گوییم، قول می‌دهیم که فقط از ورودی‌هایی با ویژگی `Display` استفاده می‌کنیم. طول عمر هم شبیه به این است: ما هیچ تغییری در طول عمر متغیر ندادیم. ما فقط به کامپایلر می‌گوییم که طول عمر ورودی‌ها چقدر خواهد بود.

اما برای مشخص کردن طول عمر، ما فقط گزینه `'static` را نداریم، گزینه‌های دیگری هم هستند. در واقع، هر متغیری یک طول عمر دارد، اما معمولا مجبور نیستیم آن را بنویسیم. کامپایلر بسیار هوشمند است و معمولا خودش می‌تواند آن را بفهمد. ما فقط باید طول عمر را زمانی بنویسیم که کامپایلر نمی‌داند.

در اینجا مثال دیگری از طول عمر را خواهیم دید. تصور کنید می‌خواهیم یک structure به نام `City` ایجاد کنیم و به آن یک `&str` برای نام بدهیم. احتمالا به این دلیل این‌کار را می‌کنیم که عملکرد سریع‌تری نسبت به `String` ارایه می‌دهد. بنابراین ما آن را به این صورت می نویسیم(البته هنوز کار نمی کند):

```rust
#[derive(Debug)]
struct City {
    name: &str, // ⚠️
    date_founded: u32,
}

fn main() {
    let my_city = City {
        name: "Ichinomiya",
        date_founded: 1921,
    };
}
```

کامپایلر می‌گوید:

```text
error[E0106]: missing lifetime specifier
 --> src\main.rs:3:11
  |
3 |     name: &str,
  |           ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
2 | struct City<'a> {
3 |     name: &'a str,
  |
```

‫Rust به یک طول عمر برای `&str` نیاز دارد زیرا `&str` یک reference است. وقتی مقداری که `name` به آن اشاره می‌کند حذف شود چه اتفاقی می افتد؟ این ناامن خواهد بود.

بیایید قبل از اینکه ببینیم کامپایلر چه چیزی گفته و چه راهنمایی کرده، ابتدا راه حل قبل را برای حل این مشکل بررسی کنیم. اگر از `'static` استفاده کنیم چه می‌شود، آیا این راه حل کار می‌کند؟ قبلا یک بار استفاده کردیم و کار کرد، پس بیایید امتحان کنیم:

```rust
#[derive(Debug)]
struct City {
    name: &'static str, // change &str to &'static str
    date_founded: u32,
}

fn main() {
    let my_city = City {
        name: "Ichinomiya",
        date_founded: 1921,
    };

    println!("{} was founded in {}", my_city.name, my_city.date_founded);
}
```

خوب، این کار می‌کند. و شاید این همان چیزی باشد که شما برای struct می‌خواستید. با این حال، توجه داشته باشید که ما فقط می‌توانیم «string literals» را بگیریم، نه reference به چیز دیگری. بنابراین این کار نخواهد کرد:

```rust
#[derive(Debug)]
struct City {
    name: &'static str, // must live for the whole program
    date_founded: u32,
}

fn main() {
    let city_names = vec!["Ichinomiya".to_string(), "Kurume".to_string()]; // city_names does not live for the whole program

    let my_city = City {
        name: &city_names[0], // ⚠️ This is a &str, but not a &'static str. It is a reference to a value inside city_names
        date_founded: 1921,
    };

    println!("{} was founded in {}", my_city.name, my_city.date_founded);
}
```

کامپایلر می‌گوید:

```text
error[E0597]: `city_names` does not live long enough
  --> src\main.rs:12:16
   |
12 |         name: &city_names[0],
   |                ^^^^^^^^^^
   |                |
   |                borrowed value does not live long enough
   |                requires that `city_names` is borrowed for `'static`
...
18 | }
   | - `city_names` dropped here while still borrowed
```

درک این موضوع مهم است، زیرا referenceی که در `City.name` ذخیره کردیم در واقع به اندازه کافی عمر می‌کند، اما ما قول دادیم که فقط از یک `&'static str` برای مقدار `name` استفاده کنیم و مشکل همین است.

بنابراین اکنون آنچه را که کامپایلر قبلا پیشنهاد کرده بود امتحان می‌کنیم. گفته بود `struct City<'a>` و `name: &'a str` را امتحان کنید. این‌ها به این معنی است که تنها referenceهایی را برای `name` می‌پذیرد که به اندازه `City` زنده بمانند.


```rust
#[derive(Debug)]
struct City<'a> { // City has lifetime 'a
    name: &'a str, // and name also has lifetime 'a.
    date_founded: u32,
}

fn main() {
    let city_names = vec!["Ichinomiya".to_string(), "Kurume".to_string()];

    let my_city = City {
        name: &city_names[0],
        date_founded: 1921,
    };

    println!("{} was founded in {}", my_city.name, my_city.date_founded);
}
```

همچنین به یاد داشته باشید که در صورت تمایل می توانید به جای `a` هر چیز دیگری را بنویسید. این شبیه به جنریک است که در آن `T` و `U` را می‌نویسیم اما در واقع می‌توانیم هر چیزی را بنویسیم.

```rust
#[derive(Debug)]
struct City<'city> { // The lifetime is now called 'city
    name: &'city str, // and name has the 'city lifetime
    date_founded: u32,
}

fn main() {}
```

معمولا `'a, 'b, 'c` و غیره را می‌نویسیم زیرا این روش سریع و پذیرفته شده برای نوشتن نام طول عمرهاست. اما اگر بخواهید همیشه می توانید آن را تغییر دهید. یک نکته خوب این است که تغییر طول عمر به یک نام «قابل خواندن برای انسان» اگر کد خیلی پیچیده شده باشد، می‌تواند به شما در خواندن آن کمک کند.

بیایید دوباره به مقایسه traitها برای جنریک‌ها نگاه کنیم. مثلا:

```rust
use std::fmt::Display;

fn prints<T: Display>(input: T) {
    println!("T is {}", input);
}

fn main() {}
```

وقتی می‌نویسید `T: Display`، به این معنی است که «لطفا T را فقط در صورتی که دارای Display باشد بگیر». اما این به این معنی نیست که: «من Display را به T می‌دهم».

همین امر برای طول عمر هم صادق است. وقتی `a` را اینجا می نویسید:

```rust
#[derive(Debug)]
struct City<'a> {
    name: &'a str,
    date_founded: u32,
}

fn main() {}
```

این به معنی است که: «لطفا فقط در صورتی برای `name` ورودی بگیر که حداقل به اندازه `City` زنده بماند». اما به این معنا نیست که: «من ورودی `name` را تا زمانی که `City` زنده است زنده نگه می‌دارم».

اکنون می‌توانیم درباره `<'_>` که قبلا دیدیم بیاموزیم. این «طول عمر ناشناس»(anonymous lifetime) نامیده می‌شود و نشانگر استفاده از referenceهاست. به عنوان مثال، وقتی structها را پیاده‌سازی می‌کنید، Rust آن را به شما پیشنهاد می‌کند. در اینجا یک struct وجود دارد که تقریبا کار می‌کند، اما هنوز نه:

```rust
    // ⚠️
struct Adventurer<'a> {
    name: &'a str,
    hit_points: u32,
}

impl Adventurer {
    fn take_damage(&mut self) {
        self.hit_points -= 20;
        println!("{} has {} hit points left!", self.name, self.hit_points);
    }
}

fn main() {}
```

ما هر کاری را که باید برای `struct` انجام می‌دادیم، انجام دادیم: ابتدا گفتیم که `name` از یک `&str` می‌آید. که یعنی ما به یک طول عمر هم نیاز داریم، بنابراین به آن `<'a>` را دادیم. سپس ما مجبور شدیم همین کار را برای `struct` هم انجام دهیم تا نشان دهیم که آنها حداقل به اندازه این طول عمر زنده می‌مانند. اما Rust به ما می‌گوید که این کار را هم باید انجام دهیم:

```text
error[E0726]: implicit elided lifetime not allowed here
 --> src\main.rs:6:6
  |
6 | impl Adventurer {
  |      ^^^^^^^^^^- help: indicate the anonymous lifetime: `<'_>`
```

از ما می‌خواهد که طول عمر ناشناس را اضافه کنیم تا نشان دهیم که اینجا یک reference در حال استفاده است. پس اگر آن را بنویسیم Rust راضی می‌شود:

```rust
struct Adventurer<'a> {
    name: &'a str,
    hit_points: u32,
}

impl Adventurer<'_> {
    fn take_damage(&mut self) {
        self.hit_points -= 20;
        println!("{} has {} hit points left!", self.name, self.hit_points);
    }
}

fn main() {}
```

طول عمر به گونه‌ای ساخته شده است که همیشه مجبور نباشید چیزهایی مانند `impl<'a> Adventurer<'a>` را بنویسید، زیرا struct از قبل طول عمر را نشان می‌دهد.

موضوع «طول عمر» در Rust می تواند دشوار باشد، اما در اینجا چند نکته برای جلوگیری از استرس گرفتن بیش از حد در مورد آنها را می‌توانیم مرور کنیم:

- اگر می‌خواهید فعلا از آن‌ها اجتناب کنید، می‌توانید با تایپ‌هایی که مالکیت‌شان متعلق به شماست کار کنید، از کلون‌ها(clone) و غیره استفاده کنید.
- در بیشتر مواقع، زمانی که کامپایلر یک طول عمر می خواهد، در نهایت `<'a>` را اینجا و آنجا می‌نویسید و در نهایت همه چیز کار می‌کند. این فقط راهی است برای گفتن «نگران نباش، من چیزی به تو نمی‌دهم که به اندازه کافی عمر نکند».
- شما می توانید تمرین کنید تا هر بار که کدی می‌نویسید طول عمر را کمی بیشتر کشف کنید. یک کد با مقادیر دارای مالکیت بنویسید، سپس یکی را به reference تبدیل کنید. کامپایلر شروع به شکایت می‌کند، اما پیشنهاداتی نیز ارایه می دهد، پیشنهادها را اجرا کنید و تفاوت را مقایسه کنید. و اگر خیلی پیچیده شد، می‌توانید همه چیز را به حالت اول برگردانید و دفعه بعد دوباره امتحان کنید.

بیایید این کار را با کد خود انجام دهیم و ببینیم کامپایلر چه می‌گوید. ابتدا به عقب برمی‌گردیم و طول عمر را حذف می‌کنیم، و همچنین `Display` را پیاده سازی خواهیم کرد. `Display` فقط نام `Adventurer` را چاپ می‌کند.

```rust
// ⚠️
struct Adventurer {
    name: &str,
    hit_points: u32,
}

impl Adventurer {
    fn take_damage(&mut self) {
        self.hit_points -= 20;
        println!("{} has {} hit points left!", self.name, self.hit_points);
    }
}

impl std::fmt::Display for Adventurer {
        fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
            write!(f, "{} has {} hit points.", self.name, self.hit_points)
        }
}

fn main() {}
```

اولین شکایت کامپایلر این است:

```text
error[E0106]: missing lifetime specifier
 --> src\main.rs:2:11
  |
2 |     name: &str,
  |           ^ expected named lifetime parameter
  |
help: consider introducing a named lifetime parameter
  |
1 | struct Adventurer<'a> {
2 |     name: &'a str,
  |
```

کاری که پیشنهاد می‌کند انجام دهید: `<'a>` بعد از Adventurer، و `&'a str` برای name. بنابراین ما این کار را انجام می‌دهیم:

```rust
// ⚠️
struct Adventurer<'a> {
    name: &'a str,
    hit_points: u32,
}

impl Adventurer {
    fn take_damage(&mut self) {
        self.hit_points -= 20;
        println!("{} has {} hit points left!", self.name, self.hit_points);
    }
}

impl std::fmt::Display for Adventurer {
        fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
            write!(f, "{} has {} hit points.", self.name, self.hit_points)
        }
}

fn main() {}
```

اکنون از آن بخش‌ها راضی است، اما در مورد بلوک‌های `impl` می‌خواهد بیشتر بداند. از ما می‌خواهد اشاره کنیم که از referenceها استفاده می‌کنند:

```text
error[E0726]: implicit elided lifetime not allowed here
 --> src\main.rs:6:6
  |
6 | impl Adventurer {
  |      ^^^^^^^^^^- help: indicate the anonymous lifetime: `<'_>`

error[E0726]: implicit elided lifetime not allowed here
  --> src\main.rs:12:28
   |
12 | impl std::fmt::Display for Adventurer {
   |                            ^^^^^^^^^^- help: indicate the anonymous lifetime: `<'_>`
```

بسیار خوب، پس ما آنها را هم می‌نویسیم(`<'_>` ها را) و... اکنون کار می‌کند! حالا می‌توانیم یک `Adventurer` بسازیم و کارهایی را با آن انجام دهیم.

```rust
struct Adventurer<'a> {
    name: &'a str,
    hit_points: u32,
}

impl Adventurer<'_> {
    fn take_damage(&mut self) {
        self.hit_points -= 20;
        println!("{} has {} hit points left!", self.name, self.hit_points);
    }
}

impl std::fmt::Display for Adventurer<'_> {

        fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
            write!(f, "{} has {} hit points.", self.name, self.hit_points)
        }
}

fn main() {
    let mut billy = Adventurer {
        name: "Billy",
        hit_points: 100_000,
    };
    println!("{}", billy);
    billy.take_damage();
}
```

این را چاپ می‌کند:

```text
Billy has 100000 hit points.
Billy has 99980 hit points left!
```

همانطور که دیدید طول عمر معمولا چیزی نیست به جز خواسته‌ی کامپایلر که می‌خواهد از همه چیز مطمین باشد. و معمولا خودش آنقدر هوشمند است که تقریبا همیشه حدس بزند که چه طول عمری می‌خواهید، و شما کار خاصی در مورد آن نیاز نیست انجام دهید به جز این‌که هر از گاهی آن را به کامپایلر بگویید تا قوت قلب بگیرد و از همه چیز مطمین باشد.


