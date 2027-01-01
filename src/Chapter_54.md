# Deref و DerefMut

‫`Deref` همان traitی است که به شما امکان می‌دهد از `*` برای dereference کردن چیزی استفاده کنید. ما قبلا هنگام استفاده از tuple struct برای ایجاد یک تایپ جدید، کلمه `Deref` را دیدیم و اکنون زمان یادگیری آن است.

ما می‌دانیم که یک reference(ارجاع) با یک value(مقدار) یکسان نیستند:

```rust
// ⚠️
fn main() {
    let value = 7; // This is an i32
    let reference = &7; // This is a &i32
    println!("{}", value == reference);
}
```

و Rust حتی یک `false` هم بر نمی‌گرداند زیرا از اساس این دو را با هم مقایسه نمی کند.

```text
error[E0277]: can't compare `{integer}` with `&{integer}`
 --> src\main.rs:4:26
  |
4 |     println!("{}", value == reference);
  |                          ^^ no implementation for `{integer} == &{integer}`
```

البته راه حل اینجا `*` است. که باعث می‌شود `true` چاپ شود:

```rust
fn main() {
    let value = 7;
    let reference = &7;
    println!("{}", value == *reference);
}
```


حال بیایید یک تایپ ساده را تصور کنیم که فقط یک عدد را در خود جای دهد. این مانند یک `Box` خواهد بود، و ما ایده‌هایی برای برخی عملکردهای اضافی برای آن داریم. اما اگر فقط یک عدد به آن بدهیم، نمی‌تواند کار زیادی با آن انجام دهد.

ما نمی‌توانیم روی struct مانند `Box` از `*` استفاده کنیم:

```rust
// ⚠️
struct HoldsANumber(u8);

fn main() {
    let my_number = HoldsANumber(20);
    println!("{}", *my_number + 20);
}
```

خطا این است:

```text
error[E0614]: type `HoldsANumber` cannot be dereferenced
  --> src\main.rs:24:22
   |
24 |     println!("{:?}", *my_number + 20);
```

ما البته می‌توانیم این کار را انجام دهیم: `println!("{:?}", my_number.0 + 20);`. اما ما فقط یک `u8` دیگر را با 20 جمع می‌کنیم. خوب بود اگر می‌توانستیم `my_number` را مستقیما با 20 جمع کنیم. پیام `cannot be dereferenced` به ما سرنخی می‌دهد: باید `Deref` را پیاده سازی کنیم. آن چیز ساده‌ای که `Deref` را پیاده‌سازی می‌کند، گاهی اوقات «smart pointer»(اشاره‌گر هوشمند) نامیده می‌شود. یک اشاره‌گر هوشمند می‌تواند به آیتم خود اشاره کند، اطلاعاتی در مورد آن داشته باشد و از متدهای آن استفاده کند. در حال حاضر می‌توانیم `my_number.0` را جمع کنیم زیرا یک `u8` است، اما نمی‌توانیم کار دیگری با `HoldsANumber` انجام دهیم: به جز `Debug` که تنها چیزی است که فعلا به آن دسترسی داریم.

واقعیت جالب: `String` در واقع یک اشاره گر هوشمند به `&str` و `Vec` یک اشاره‌گر هوشمند به آرایه است(خیلی از تایپ‌های دیگر هم همینطور هستند). پس در واقع ما از همان ابتدای یادگیری Rust داشتیم از اشاره‌گرهای هوشمند استفاده می‌کردیم.

پیاده‌سازی `Deref` خیلی سخت نیست و مثال‌های موجود در کتابخانه استاندارد هم آسان هستند. [در اینجا کد نمونه از کتابخانه استاندارد را می‌توانید ببینید](https://doc.rust-lang.org/std/ops/trait.Deref.html):

```rust
use std::ops::Deref;

struct DerefExample<T> {
    value: T
}

impl<T> Deref for DerefExample<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.value
    }
}

fn main() {
    let x = DerefExample { value: 'a' };
    assert_eq!('a', *x);
}
```


ما همین مثال را دنبال می‌کنیم و اکنون `Deref` ما به این شکل است:

```rust
// 🚧
impl Deref for HoldsANumber {
    type Target = u8; // Remember, this is the "associated type": the type that goes together.
                      // You have to use the right type Target = (the type you want to return)

    fn deref(&self) -> &Self::Target { // Rust calls .deref() when you use *. We just defined Target as a u8 so this is easy to understand
        &self.0   // We chose &self.0 because it's a tuple struct. In a named struct it would be something like "&self.number"
    }
}
```

حالا می توانیم از `*` استفاده کنیم:

```rust
use std::ops::Deref;
#[derive(Debug)]
struct HoldsANumber(u8);

impl Deref for HoldsANumber {
    type Target = u8;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

fn main() {
    let my_number = HoldsANumber(20);
    println!("{:?}", *my_number + 20);
}
```

`40` چاپ می‌شود و ما نیازی به نوشتن `my_number.0` نداشتیم. این یعنی ما به متدهای `u8` دسترسی داریم و می‌توانیم متدهای خود را برای `HoldsANumber` بنویسیم. ما متد ساده خود را اضافه می‌کنیم و از متد دیگری که از `u8` در اختیار داریم به نام `.checked_sub()` استفاده می‌کنیم. متد `.checked_sub()` یک تفریق ایمن است که یک `Option` برمی‌گرداند. اگر بتواند تفریق را انجام دهد، پاسخ را در داخل `Some`، و اگر نتواند آن را انجام دهد، `None` را به شما می‌دهد. به یاد داشته باشید، `u8` نمی‌تواند منفی باشد، بنابراین انجام `.checked_sub()` ایمن‌تر است تا برنامه panic(وحشت) نکند.

```rust
use std::ops::Deref;

struct HoldsANumber(u8);

impl HoldsANumber {
    fn prints_the_number_times_two(&self) {
        println!("{}", self.0 * 2);
    }
}

impl Deref for HoldsANumber {
    type Target = u8;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

fn main() {
    let my_number = HoldsANumber(20);
    println!("{:?}", my_number.checked_sub(100)); // This method comes from u8
    my_number.prints_the_number_times_two(); // This is our own method
}
```

این را چاپ می‌کند:

```text
None
40
```

همچنین می‌توانیم `DerefMut` را پیاده‌سازی کنیم تا بتوانیم مقادیر را از طریق `*` تغییر دهیم. تقریبا شبیه همان کاری است که قبلا کردیم. قبل از اینکه بتوانید `DerefMut` را پیاده سازی کنید، به `Deref` نیاز دارید.

```rust
use std::ops::{Deref, DerefMut};

struct HoldsANumber(u8);

impl HoldsANumber {
    fn prints_the_number_times_two(&self) {
        println!("{}", self.0 * 2);
    }
}

impl Deref for HoldsANumber {
    type Target = u8;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl DerefMut for HoldsANumber { // You don't need type Target = u8; here because it already knows thanks to Deref
    fn deref_mut(&mut self) -> &mut Self::Target { // Everything else is the same except it says mut everywhere
        &mut self.0
    }
}

fn main() {
    let mut my_number = HoldsANumber(20);
    *my_number = 30; // DerefMut lets us do this
    println!("{:?}", my_number.checked_sub(100));
    my_number.prints_the_number_times_two();
}
```

می‌ببینید که `Deref` به تایپ شما قدرت و انعطاف زیادی می‌دهد.

به همین دلیل است که کتابخانه استاندارد می گوید: «Deref باید فقط برای نشانگرهای هوشمند اجرا شود تا از سردرگمی جلوگیری شود». دلیلش این است که می‌توانید با `Deref` کارهای عجیب و غریب برای یک تایپ پیچیده انجام دهید. بیایید یک مثال واقعا گیج‌کننده را تصور کنیم تا منظور آنها را بفهمیم. ما با یک struct به نام `Character` برای یک بازی شروع می‌کنیم. یک `Character` جدید به داده‌هایی مانند هوش و قدرت نیاز دارد. بنابراین فرضیات، اولین شخصیت ما این‌گونه است:

```rust
struct Character {
    name: String,
    strength: u8,
    dexterity: u8,
    health: u8,
    intelligence: u8,
    wisdom: u8,
    charm: u8,
    hit_points: i8,
    alignment: Alignment,
}

impl Character {
    fn new(
        name: String,
        strength: u8,
        dexterity: u8,
        health: u8,
        intelligence: u8,
        wisdom: u8,
        charm: u8,
        hit_points: i8,
        alignment: Alignment,
    ) -> Self {
        Self {
            name,
            strength,
            dexterity,
            health,
            intelligence,
            wisdom,
            charm,
            hit_points,
            alignment,
        }
    }
}

enum Alignment {
    Good,
    Neutral,
    Evil,
}

fn main() {
    let billy = Character::new("Billy".to_string(), 9, 8, 7, 10, 19, 19, 5, Alignment::Good);
}
```

حالا بیایید تصور کنیم که می‌خواهیم `hit_points` شخصیت را در یک vec بزرگ نگه داریم. شاید داده‌های هیولا را نیز در آنجا قرار دهیم و همه آنها را با هم نگه داریم. از آنجایی که `hit_points` یک `i8` است، `Deref` را پیاده‌سازی می‌کنیم تا بتوانیم انواع ریاضیات را روی آن انجام دهیم. اما به این نگاه کنید که اکنون تابع `main()` در کد ما چقدر عجیب به نظر می‌رسد:


```rust
use std::ops::Deref;

// All the other code is the same until after the enum Alignment
struct Character {
    name: String,
    strength: u8,
    dexterity: u8,
    health: u8,
    intelligence: u8,
    wisdom: u8,
    charm: u8,
    hit_points: i8,
    alignment: Alignment,
}

impl Character {
    fn new(
        name: String,
        strength: u8,
        dexterity: u8,
        health: u8,
        intelligence: u8,
        wisdom: u8,
        charm: u8,
        hit_points: i8,
        alignment: Alignment,
    ) -> Self {
        Self {
            name,
            strength,
            dexterity,
            health,
            intelligence,
            wisdom,
            charm,
            hit_points,
            alignment,
        }
    }
}

enum Alignment {
    Good,
    Neutral,
    Evil,
}

impl Deref for Character { // impl Deref for Character. Now we can do any integer math we want!
    type Target = i8;

    fn deref(&self) -> &Self::Target {
        &self.hit_points
    }
}



fn main() {
    let billy = Character::new("Billy".to_string(), 9, 8, 7, 10, 19, 19, 5, Alignment::Good); // Create two characters, billy and brandy
    let brandy = Character::new("Brandy".to_string(), 9, 8, 7, 10, 19, 19, 5, Alignment::Good);

    let mut hit_points_vec = vec![]; // Put our hit points data in here
    hit_points_vec.push(*billy);     // Push *billy?
    hit_points_vec.push(*brandy);    // Push *brandy?

    println!("{:?}", hit_points_vec);
}
```

حالا `[5، 5]` چاپ می‌شود. کد ما اکنون برای کسی که آن را بخواند بسیار عجیب به نظر خواهد رسید. می‌توانیم `Deref` را درست بالای `main()` بخوانیم و بفهمیم که `*billy` به معنای `i8` است، اما اگر کد زیادی وجود داشت چه؟ شاید کد ما 2000 خط باشد، و ناگهان باید بفهمیم که چرا `*billy` را `.push()` می‌کنیم و چه چیزی را در وکتور ذخیره می‌کنیم. `Character` پیچیده و دارای آیتم‌های زیادی است و مطمئنا چیزی بیش از تنها یک نشانگر هوشمند برای `i8` است.

البته، نوشتن `hit_points_vec.push(*billy)` ممنوع یا غیرقانونی نیست، اما ناپسند است و باعث می‌شود کد بسیار عجیب به نظر برسد. احتمالا یک متد ساده `.get_hp()` بسیار بهتر خواهد بود، یا ساختن یک struct دیگر که شخصیت‌ها را نگه دارد و با یک تکرارکننده `hit_points` را برای هر یک push کنید یا خیلی راه‌های ساده دیگر.

‫`Deref` قدرت زیادی می‌دهد، اما خوب است که همیشه مطمین شوید که کد منطقی باقی می‌ماند.


