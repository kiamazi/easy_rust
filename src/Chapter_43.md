# Rc

‫Rc مخفف «reference counter» به معنای «شمارنده ارجاع» است. می‌دانید که در Rust، هر متغیر فقط می‌تواند یک مالک داشته باشد. به همین دلیل است که این کد کار نمی‌کند:

```rust
fn takes_a_string(input: String) {
    println!("It is: {}", input)
}

fn also_takes_a_string(input: String) {
    println!("It is: {}", input)
}

fn main() {
    let user_name = String::from("User MacUserson");

    takes_a_string(user_name);
    also_takes_a_string(user_name); // ⚠️
}
```

بعد از اینکه `takes_a_string` متغیر `user_name` را گرفت، دیگر نمی‌توانید از آن استفاده کنید. اما اگر `user_name.clone()` را به آن می‌دادید، دیگر مشکلی نبود. اما گاهی اوقات یک متغیر بخشی از یک struct است و شاید شما نتوانید ساختار را clone(شبیه‌سازی) کنید. یا شاید `String` واقعا طولانی است و شما نمی‌خواهید آن را clone کنید. اینها دلایلی برای وجود `Rc` است که به شما امکان می‌دهد برای یک متغیر بیش از یک مالک داشته باشید. `Rc` مانند یک کارمند اداری خوب است: ثبت می‌کند که چه کسی مالکیت دارد و چند نفر. سپس هنگامی که تعداد مالکان به 0 کاهش یابد، متغیر می‌تواند ناپدید شود.

در اینجا نحوه استفاده از `Rc` آمده است. ابتدا دو struct را تصور کنید: یکی به نام `City` و دیگری به نام `CityData` که `City` اطلاعاتی برای یک شهر دارد و `CityData` همه شهرها را در دو `Vec` کنار هم قرار می‌دهد.

```rust
#[derive(Debug)]
struct City {
    name: String,
    population: u32,
    city_history: String,
}

#[derive(Debug)]
struct CityData {
    names: Vec<String>,
    histories: Vec<String>,
}

fn main() {
    let calgary = City {
        name: "Calgary".to_string(),
        population: 1_200_000,
           // Pretend that this string is very very long
        city_history: "Calgary began as a fort called Fort Calgary that...".to_string(),
    };

    let canada_cities = CityData {
        names: vec![calgary.name], // This is using calgary.name, which is short
        histories: vec![calgary.city_history], // But this String is very long
    };

    println!("Calgary's history is: {}", calgary.city_history);  // ⚠️
}
```

البته که کار نمی‌کند زیرا `canada_cities` اکنون مالک داده‌ی `city_history` است و `calgary` دیگر مالک این داده‌ها نیست. می‌گوید:

```text
error[E0382]: borrow of moved value: `calgary.city_history`
  --> src\main.rs:27:42
   |
24 |         histories: vec![calgary.city_history], // But this String is very long
   |                         -------------------- value moved here
...
27 |     println!("Calgary's history is: {}", calgary.city_history);  // ⚠️
   |                                          ^^^^^^^^^^^^^^^^^^^^ value borrowed here after move
   |
   = note: move occurs because `calgary.city_history` has type `std::string::String`, which does not implement the `Copy` trait
```

ما می‌توانیم نام را شبیه‌سازی کنیم: `names: vec![calgary.name.clone()]` اما نمی‌خواهیم همین کار را با `city_history` هم انجام دهیم، زیرا که بسیار طولانی است. پس چه کار کنیم؟ ما می‌توانیم از یک `Rc` استفاده کنیم.

اعلان `use` را اضافه کنید:

```rust
use std::rc::Rc;

fn main() {}
```

سپس `Rc` را در اطراف `String` قرار دهید.

```rust
use std::rc::Rc;

#[derive(Debug)]
struct City {
    name: String,
    population: u32,
    city_history: Rc<String>,
}

#[derive(Debug)]
struct CityData {
    names: Vec<String>,
    histories: Vec<Rc<String>>,
}

fn main() {}
```

برای افزودن یک reference جدید، باید `Rc` را `clone` کنید. اما صبر کنید، آیا نمی‌خواستیم از استفاده از `.clone()` اجتناب کنیم؟ دقیقا نه: ما نمی‌خواستیم کل `String` را clone کنیم. اما یک clone از `Rc` فقط pointer(نشانگر) را شبیه‌سازی می‌کند، اساسا بدون هزینه است. مثل این است که به جای ساختن یک جعبه کاملا جدید، یک برچسب نام روی جعبه کتاب قرار دهید تا نشان دهید که دو نفر صاحب آن هستند.

می‌توانید یک `Rc` به نام `item` را با `item.clone()` یا با `Rc::clone(&item)` شبیه‌سازی کنید. بنابراین `calgary.city_history ` دو مالک دارد. می‌توانیم تعداد مالکان را با `Rc::strong_count(&item)` بررسی کنیم. حالا بیایید یک مالک جدید اضافه کنیم:

```rust
use std::rc::Rc;

#[derive(Debug)]
struct City {
    name: String,
    population: u32,
    city_history: Rc<String>, // String inside an Rc
}

#[derive(Debug)]
struct CityData {
    names: Vec<String>,
    histories: Vec<Rc<String>>, // A Vec of Strings inside Rcs
}

fn main() {
    let calgary = City {
        name: "Calgary".to_string(),
        population: 1_200_000,
           // Pretend that this string is very very long
        city_history: Rc::new("Calgary began as a fort called Fort Calgary that...".to_string()), // Rc::new() to make the Rc
    };

    let canada_cities = CityData {
        names: vec![calgary.name],
        histories: vec![calgary.city_history.clone()], // .clone() to increase the count
    };

    println!("Calgary's history is: {}", calgary.city_history);
    println!("{}", Rc::strong_count(&calgary.city_history));
    let new_owner = calgary.city_history.clone();
}
```

این `2` را چاپ می کند. و `new_owner` اکنون یک `Rc<String>` است. اگر دوباره از `println!("{}", Rc::strong_count(&calgary.city_history));` استفاده کنیم، `3` چاپ می‌شود.

می‌دانم شما هم دقت کرده‌اید که نوشتیم `Rc::strong_count`، اما این یعنی چه؟ آیا داریم تعداد pointerهای قوی را می‌شماریم؟ جواب: بله! پس اگر pointer(اشاره‌گر) قوی وجود دارد، آیا pointer ضعیف هم وجود دارد؟ باز هم بله، وجود دارد.

اینجا قوی و ضعیف معانی استعاری هستند و در مورد مفید بودن یا کارکرد بهتر و بدتر آن‌ها نیست، پس البته که pointerهای ضعیف مفید هستند. اما چرا؟ چرا اصلا وجود دارند و چرا بسیار مفید هستند؟ 

این را تصور کنید: دو `Rc` به یکدیگر اشاره کنند، یعنی هرکدام در لیست مالکان دیگری باشند، واضح است که در این وضعیت هیچ‌کدام نمی‌توانند بمیرند. به این «reference cycle» یا «چرخه ارجاع» می‌گویند. اگر آیتم 1 دارای Rc به آیتم 2 و همین‌طور آیتم 2 هم دارای Rc به آیتم 1 باشد، پس تعداد مالکان نمی‌تواند به 0 برسد. برای حل این مشکل از referenceهای ضعیف استفاده می‌کنید. پس وقتی `Rc` ارجاع‌ها را می‌شمرد، اگر مالک قوی باقی نمانده بود و فقط مالک‌های ضعیف باقی‌مانده باشند، می‌تواند بمیرد(مانند وقتی که تعداد مالک‌ها به 0 می‌رسید). شما می‌توانید از `Rc::downgrade(&item)` به جای `Rc::clone(&item)` برای ایجاد referenceهای ضعیف و همچنین، از `Rc::weak_count(&item)` برای مشاهده تعداد آن‌ها استفاده می‌کنید.


