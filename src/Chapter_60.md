# گشت و گذار در کتابخانه استاندارد

اکنون که مقدار زیادی Rust را می‌شناسیم، می‌توانید بیشتر چیزهای داخل کتابخانه استاندارد را درک کنید. کد داخل آن دیگر چندان ترسناک نیست. بیایید نگاهی به برخی از قسمت‌های موجود در آن بیندازیم که هنوز یاد نگرفته‌ایم. در این تور بیشتر قسمت‌های کتابخانه استاندارد را که برای استفاده از آن‌ها نیازی به نصب Rust ندارید را مرور می‌کنیم. و ما بسیاری از مواردی را که از قبل می‌شناسیم را هم مجددا بررسی خواهیم کرد تا بتوانیم آنها را با درک بیشتری یاد بگیریم.

## آرایه‌ها

در گذشته (قبل از Rust 1.53)، آرایه‌ها `Iterator` را پیاده‌سازی نمی‌کردند و باید برای استفاده از آن‌ها در حلقه‌ها، متدهایی مانند `.iter()` را بر روی آن‌ها استفاده می‌کردید.(مردم همچنین از `&` برای دریافت یک برش در حلقه‌های `for` استفاده می‌کردند). این کد در گذشته کار نمی‌کرد:

```rust
fn main() {
    let my_cities = ["Beirut", "Tel Aviv", "Nicosia"];

    for city in my_cities {
        println!("{}", city);
    }
}
```
کامپایلر این پیام را می‌داد:

```text
error[E0277]: `[&str; 3]` is not an iterator
 --> src\main.rs:5:17
  |
  |                 ^^^^^^^^^ borrow the array with `&` or call `.iter()` on it to iterate over it
```

خوشبختانه، این مشکل دیگر وجود ندارد! بنابراین هر سه این موارد کار می‌کنند:

```rust
fn main() {
    let my_cities = ["Beirut", "Tel Aviv", "Nicosia"];

    for city in my_cities {
        println!("{}", city);
    }
    for city in &my_cities {
        println!("{}", city);
    }
    for city in my_cities.iter() {
        println!("{}", city);
    }
}
```

این را چاپ می‌کند:

```text
Beirut
Tel Aviv
Nicosia
Beirut
Tel Aviv
Nicosia
Beirut
Tel Aviv
Nicosia
```



اگر می‌خواهید متغیرهایی را از یک آرایه دریافت کنید، می‌توانید نام آنها را در `[]` قرار دهید تا آن را تخریب کنید. این مانند استفاده از یک تاپل در دستورات `match` یا تخریب ساختار(destruct) برای دریافت متغیرها از یک ساختار(struct) است.

```rust
fn main() {
    let my_cities = ["Beirut", "Tel Aviv", "Nicosia"];
    let [city1, city2, city3] = my_cities;
    println!("{}", city1);
}
```

این کد `Beirut` را چاپ می‌کند.

## char

می‌توانید از متد `.escape_unicode()` برای دریافت عدد یونیکد روی `char` استفاده کنید:

```rust
fn main() {
    let korean_word = "청춘예찬";
    for character in korean_word.chars() {
        print!("{} ", character.escape_unicode());
    }
}
```

این کد عبارت `\u{ccad} \u{cd98} \u{c608} \u{cc2c}` را چاپ می‌کند.


می‌توانید با استفاده از trait(ویژگی) `From` از `u8` یک `char` دریافت کنید، اما برای `u32` از `TryFrom` استفاده کنید زیرا ممکن است `From` کار نکند. تعداد اعداد در `u32` بسیار بیشتر از کاراکترها در یونیکد است. ما می‌توانیم این را با یک آزمایش ساده ببینیم:

```rust
use std::convert::TryFrom; // You need to bring TryFrom in to use it
use rand::prelude::*;      // We will use random numbers too

fn main() {
    let some_character = char::from(99); // This one is easy - no need for TryFrom
    println!("{}", some_character);

    let mut random_generator = rand::thread_rng();
    // This will try 40,000 times to make a char from a u32.
    // The range is 0 (std::u32::MIN) to u32's highest number (std::u32::MAX). If it doesn't work, we will give it '-'.
    for _ in 0..40_000 {
        let bigger_character = char::try_from(random_generator.gen_range(std::u32::MIN..std::u32::MAX)).unwrap_or('-');
        print!("{}", bigger_character)
    }
}
```

تقریبا هر بار یک `-` ایجاد می‌کند. این بخشی از خروجی است که خواهید دید:

```text
------------------------------------------------------------------------𤒰---------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-------------------------------------------------------------춗--------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------
------------򇍜----------------------------------------------------
```

پس کار درستی بود که از `TryFrom` استفاده کردیم.

همچنین، از اواخر آگوست 2020، می‌توانید `String` را از `char` دریافت کنید.(`String` ویژگی `From<char>` را پیاده‌سازی می‌کند) فقط `String::from()` را بنویسید و یک `char` درون آن قرار دهید.


## اعداد صحیح (Integers)

متدهای ریاضی زیادی برای این تایپ‌ها وجود دارد، به علاوه تعدادی متدهای(غیر ریاضی) دیگر. در اینجا برخی از مفیدترین آنها آورده شده است.



‫`.checked_add()`, `.checked_sub()`, `.checked_mul()`, `.checked_div()`. اگر فکر می‌کنید ممکن است عددی به دست آورید که در تایپ مورد انتظار جا نشود، اینها متدهای خوبی هستند. آنها یک `Option` برمی‌گردانند تا بتوانید با خیال راحت بررسی کنید که ریاضی شما بدون ایجاد وحشت در برنامه کار می‌کند.

```rust
fn main() {
    let some_number = 200_u8;
    let other_number = 200_u8;

    println!("{:?}", some_number.checked_add(other_number));
    println!("{:?}", some_number.checked_add(1));
}
```

این را چاپ می‌کند:

```text
None
Some(201)
```

جمع اعداد `some_number` و `other_number` برابر 400 می‌شود، می‌دانیم که 400 در `u8` جا نمی‌شود، اما در اینجا برنامه به جای وحشت کردن، تنها با برگرداندن یک `None` به کار خود ادامه داد.

متوجه خواهید شد که در صفحه مستندات مربوط به اعداد صحیح، بارها `rhs` نوشته شده است. این مخفف «right hand side» به معنای «سمت راست» است، که اینجا منظور از آن، همان عبارت سمت راست در یک عملیات ریاضی است. برای مثال، در `5 + 6`، `5` در سمت چپ و `6` در سمت راست است، بنابراین اینجا منظور از `rhs` همان `6` است. این یک کلمه کلیدی نیست، اما شما آن را زیاد خواهید دید، بنابراین خوب است که در موردش بدانید.

تا در این مبحث هستیم، بیایید نحوه پیاده سازی `Add`(جمع) را بیاموزیم. پس از پیاده سازی `Add`، می توانید از `+` روی تایپ‌هایی که می‌سازید استفاده کنید. شما باید خودتان `Add` را پیاده سازی کنید زیرا جمع یا افزودن می‌تواند معانی زیادی داشته باشد. در اینجا مثالی که در صفحه کتابخانه استاندارد آمده است را با هم ببینیم:

```rust
use std::ops::Add; // first bring in Add

#[derive(Debug, Copy, Clone, PartialEq)] // PartialEq is probably the most important part here. You want to be able to compare numbers
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Self; // Remember, this is called an "associated type": a "type that goes together".
                        // In this case it's just another Point

    fn add(self, other: Self) -> Self {
        Self {
            x: self.x + other.x,
            y: self.y + other.y,
        }
    }
}
```

حالا بیایید `Add` را برای تایپ خودمان پیاده‌سازی کنیم. تصور کنید که می‌خواهیم دو کشور را با هم جمع کنیم تا بتوانیم اقتصاد آنها را با هم مقایسه کنیم:

```rust
use std::fmt;
use std::ops::Add;

#[derive(Clone)]
struct Country {
    name: String,
    population: u32,
    gdp: u32, // This is the size of the economy
}

impl Country {
    fn new(name: &str, population: u32, gdp: u32) -> Self {
        Self {
            name: name.to_string(),
            population,
            gdp,
        }
    }
}

impl Add for Country {
    type Output = Self;

    fn add(self, other: Self) -> Self {
        Self {
            name: format!("{} and {}", self.name, other.name), // We will add the names together,
            population: self.population + other.population, // and the population,
            gdp: self.gdp + other.gdp,   // and the GDP
        }
    }
}

impl fmt::Display for Country {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(
            f,
            "In {} are {} people and a GDP of ${}", // Then we can print them all with just {}
            self.name, self.population, self.gdp
        )
    }
}

fn main() {
    let nauru = Country::new("Nauru", 10_670, 160_000_000);
    let vanuatu = Country::new("Vanuatu", 307_815, 820_000_000);
    let micronesia = Country::new("Micronesia", 104_468, 367_000_000);

    // We could have given Country a &str instead of a String for the name. But we would have to write lifetimes everywhere
    // and that would be too much for a small example. Better to just clone them when we call println!.
    println!("{}", nauru.clone());
    println!("{}", nauru.clone() + vanuatu.clone());
    println!("{}", nauru + vanuatu + micronesia);
}
```

این را چاپ می‌کند:

```text
In Nauru are 10670 people and a GDP of $160000000
In Nauru and Vanuatu are 318485 people and a GDP of $980000000
In Nauru and Vanuatu and Micronesia are 422953 people and a GDP of $1347000000
```

بعدا در این کد می‌توانیم `.fmt()` را تغییر دهیم تا عددها را به نحوی نمایش دهیم که خواندن آن‌ها آسان‌تر باشد.

سه مورد دیگر `Sub`, `Mul` و `Div` هستند و روش پیاده‌سازی‌شان اساسا با `Add` یکسان است.

و برای پیاده‌سازی `+=`، `-=`، `*=` و `/=` فقط `Assign` را اضافه کنید: `AddAssign`, `SubAssign`, `MulAssign` و `DivAssign`. می‌توانید فهرست کامل را [اینجا](https://doc.rust-lang.org/std/ops/index.html#structs) ببینید، تعداد بسیار بیشتری وجود دارد. مثلا `%` به عنوان `Rem` نامیده می شود، `-`(منفی قبل از اعداد) به نام `Neg` و غیره.

```text
A + B -> Add
A - B -> Sub
A * B -> Mul
A / B -> Div
A += B -> AddAssign
A -= B -> SubAssign
A *= B -> MulAssign
A /= B -> DivAssign
A % B -> Rem
-A -> Neg
```
## اعداد اعشاری (Floats)

‫`f32` و `f64` تعداد بسیار زیادی متد دارند که هنگام انجام عملیات ریاضی از آنها استفاده می‌کنید. در اینجا ما به آنها نگاه نمی‌کنیم، به جای آن به سراغ چند متد دیگر می‌رویم که ممکن است برایتان کاربردی باشند. آنها عبارتند از: `.floor()`, `.ceil()`, `.round()` و `.trunc()`. همه این‌ها یک `f32` یا `f64` را برمی‌گردانند که مانند یک عدد صحیح است و فقط `0` بعد از نقطه(اعشار) وجود دارد. این کاری است که انجام می‌دهند:

- ‫`.floor()`: پایین ترین عدد صحیح بعدی را به شما می دهد.
- ‫`.ceil()`: بالاترین عدد صحیح بعدی را به شما می دهد.
- ‫`.round()`: اگر 0.5 یا بیشتر باشد یک عدد بالاتر یا اگر کمتر از 0.5 باشد همان عدد را به شما می دهد. این همان گرد کردن است و به شما یک عدد رند می دهد(عددی که شکل کوتاه و ساده ای دارد).
- ‫`.trunc()`: فقط قسمت بعد از اعشار را قطع می کند. Truncate اینجا به معنای «بریدن» است.

در اینجا یک تابع ساده برای چاپ آنها را می‌نویسیم:

```rust
fn four_operations(input: f64) {
    println!(
"For the number {}:
floor: {}
ceiling: {}
rounded: {}
truncated: {}\n",
        input,
        input.floor(),
        input.ceil(),
        input.round(),
        input.trunc()
    );
}

fn main() {
    four_operations(9.1);
    four_operations(100.7);
    four_operations(-1.1);
    four_operations(-19.9);
}
```

این را چاپ می‌کند:

```text
For the number 9.1:
floor: 9
ceiling: 10
rounded: 9 // because less than 9.5
truncated: 9

For the number 100.7:
floor: 100
ceiling: 101
rounded: 101 // because more than 100.5
truncated: 100

For the number -1.1:
floor: -2
ceiling: -1
rounded: -1
truncated: -1

For the number -19.9:
floor: -20
ceiling: -19
rounded: -20
truncated: -19
```

‫`f32` و `f64` متدهایی به نام `.max()` و `.min()` دارند که بین دو عدد، عدد بزرگ‌تر یا کوچک‌تر را به شما می‌دهند.(برای تایپ‌های دیگر، باید حتما از `std::cmp::max` و `std::cmp::min` استفاده کنید.) در اینجا راهی برای استفاده از آن‌ها با `.fold()` برای به دست آوردن بزرگ‌ترین یا کوچک‌ترین عدد یک مجموعه را بررسی می‌کنیم. می‌توانید دوباره ببینید که `.fold()` فقط برای جمع‌کردن اعداد نیست.

```rust
fn main() {
    let my_vec = vec![8.0_f64, 7.6, 9.4, 10.0, 22.0, 77.345, 10.22, 3.2, -7.77, -10.0];
    let maximum = my_vec.iter().fold(f64::MIN, |current_number, next_number| current_number.max(*next_number)); // Note: start with the lowest possible number for an f64.
    let minimum = my_vec.iter().fold(f64::MAX, |current_number, next_number| current_number.min(*next_number)); // And here start with the highest possible number
    println!("{}, {}", maximum, minimum);
}
```

## bool

در Rust می‌توانید `bool` را در صورت تمایل به یک عدد صحیح تبدیل کنید، انجام این کار بی‌خطر است. اما شما نمی‌توانید این کار را برعکس انجام دهید. همانطور که می بینید، `true` به 1 و `false` به 0 تبدیل می‌شود.

```rust
fn main() {
    let true_false = (true, false);
    println!("{} {}", true_false.0 as u8, true_false.1 as i32);
}
```

این`1 0` را چاپ می‌کند. یا اگر به کامپایلر تایپ را بگویید می توانید از `.into()` استفاده کنید:

```rust
fn main() {
    let true_false: (i128, u16) = (true.into(), false.into());
    println!("{} {}", true_false.0, true_false.1);
}
```

این همان خروجی قبلی را چاپ می‌کند.

از Rust 1.50 (منتشر شده در فوریه 2021) به بعد، متدی به نام `then()` وجود دارد که `bool` را به `Option` تبدیل می‌کند. با `then()` یک closure می‌نویسید و اگر آیتم `true` باشد closure فراخوانی می‌شود. همچنین، هر چیزی که از closure بازگردانده می‌شود، داخل `Option` می‌رود. در اینجا یک مثال کوچک را ببینیم:

```rust
fn main() {

    let (tru, fals) = (true.then(|| 8), false.then(|| 8));
    println!("{:?}, {:?}", tru, fals);
}
```

این کد حالا `Some(8), None` را چاپ می‌کند.

و حالا یک مثال بزرگتر:

```rust
fn main() {
    let bool_vec = vec![true, false, true, false, false];
    
    let option_vec = bool_vec
        .iter()
        .map(|item| {
            item.then(|| { // Put this inside of map so we can pass it on
                println!("Got a {}!", item);
                "It's true, you know" // This goes inside Some if it's true
                                      // Otherwise it just passes on None
            })
        })
        .collect::<Vec<_>>();

    println!("Now we have: {:?}", option_vec);

    // That printed out the Nones too. Let's filter map them out in a new Vec.
    let filtered_vec = option_vec.into_iter().filter_map(|c| c).collect::<Vec<_>>();

    println!("And without the Nones: {:?}", filtered_vec);
}
```

و این چیزی است که این کد چاپ می‌کند:

```text
Got a true!
Got a true!
Now we have: [Some("It\'s true, you know"), None, Some("It\'s true, you know"), None, None]
And without the Nones: ["It\'s true, you know", "It\'s true, you know"]
```


## Vec

‫Vec متدهای زیادی دارد که ما هنوز آنها را بررسی نکرده‌ایم. بیایید با `.sort()` شروع کنیم. `.sort()` متد غافل‌گیر کننده‌ای نیست. از یک `&mut self` برای مرتب‌سازی وکتور استفاده می‌کند.

```rust
fn main() {
    let mut my_vec = vec![100, 90, 80, 0, 0, 0, 0, 0];
    my_vec.sort();
    println!("{:?}", my_vec);
}
```

این `[0, 0, 0, 0, 0, 80, 90, 100]` را چاپ می‌کند. اما یک راه جالب دیگر برای مرتب‌سازی وجود دارد که `.sort_unstable()` نام دارد و معمولا سریع‌تر است. می‌تواند سریعتر باشد زیرا به ترتیب اعداد اگر یک عدد مشابه باشند اهمیتی نمی‌دهد. در `.sort()` معمولی، آخرین `0، 0، 0، 0، 0` بعد از `.sort()` به همان ترتیبی که بودند در اندیس‌های قبلی باقی خواهند ماند. اما `.sort_unstable()` ممکن است آخرین صفر را به اندیس 0، سپس سومین صفر را به اندیس 2 و غیره منتقل کند.


‫`.dedup()` مخفف «de-duplicate» به معنای «عدم تکرار» است. آیتم‌هایی را که در بردار یکسان هستند، حذف می‌کند، اما فقط در صورتی که در کنار یکدیگر باشند. مثال بعدی `"sun", "moon"` کمتری نسبت به آنچه در وکتور هست را چاپ می‌کند:

```rust
fn main() {
    let mut my_vec = vec!["sun", "sun", "moon", "moon", "sun", "moon", "moon"];
    my_vec.dedup();
    println!("{:?}", my_vec);
}
```

از «sun» در کنار «sun» دیگر خلاص می‌شود، سپس «moon» در کنار یک «moon» و دوباره با «moon» در کنار «moon» دیگر. نتیجه این است: `["sun", "moon", "sun", "moon"]`.

اگر می‌خواهید هر تکراری را حذف کنید، ابتدا `.sort()` کنید که همه آیتم‌های مشابه کنار یکدیگر قرار بگیرند و سپس `.dedup()`:

```rust
fn main() {
    let mut my_vec = vec!["sun", "sun", "moon", "moon", "sun", "moon", "moon"];
    my_vec.sort();
    my_vec.dedup();
    println!("{:?}", my_vec);
}
```

نتیجه: `["moon", "sun"]`.


## String

به یاد دارید که قبلا گفتیم `String` به نوعی شبیه `Vec` است. در واقع آنقدر شبیه است که می‌توانید از متدهای مشابه بسیاری برای آن‌ها استفاده کنید. برای مثال، می‌توانید یک `String` را با `String::with_capacity()` شروع کنید. یا اگر می‌خواهید می‌توانید یک `char` را با `.push()` به آخر رشته فشار دهید(اضافه کنید) یا یک `&str` را با `.push_str()`. در اینجا نمونه‌ای از `String` را می‌بینیم که تخصیص‌های زیادی دارد.

```rust
fn main() {
    let mut push_string = String::new();
    let mut capacity_counter = 0; // capacity starts at 0
    for _ in 0..100_000 { // Do this 100,000 times
        if push_string.capacity() != capacity_counter { // First check if capacity is different now
            println!("{}", push_string.capacity()); // If it is, print it
            capacity_counter = push_string.capacity(); // then update the counter
        }
        push_string.push_str("I'm getting pushed into the string!"); // and push this in every time
    }
}
```

چاپ خواهد کرد:

```text
35
70
140
280
560
1120
2240
4480
8960
17920
35840
71680
143360
286720
573440
1146880
2293760
4587520
```

ما مجبور شدیم 18 بار دوباره تخصیص دهیم(همه چیز را کپی کنیم). اما اکنون ظرفیت نهایی را می‌دانیم. بنابراین فورا به آن ظرفیت می‌دهیم و نیازی به تخصیص مجدد نداریم: فقط یک بار مشخص کردن ظرفیت `String` کافی است.

```rust
fn main() {
    let mut push_string = String::with_capacity(4587520); // We know the exact number. Some different big number could work too
    let mut capacity_counter = 0;
    for _ in 0..100_000 {
        if push_string.capacity() != capacity_counter {
            println!("{}", push_string.capacity());
            capacity_counter = push_string.capacity();
        }
        push_string.push_str("I'm getting pushed into the string!");
    }
}
```

و این `4587520` را چاپ می‌کند. عالی! ما هرگز مجبور به تخصیص مجدد نشدیم.

البته در پایان کد، طول واقعی قطعا کمتر از این است. اما اگر 100,001 بار، 101,000 بار و غیره را هم امتحان کنید، باز هم می‌گوید `4587520`. به این دلیل که ظرفیت هر بار دو برابر ظرفیت قبلی است. می‌توانیم آن را با `.shrink_to_fit()` کوچک کنیم(همانطور که برای یک `Vec`). `String` ما بسیار بزرگ است و نمی‌خواهیم چیزی بیشتر به آن اضافه کنیم، بنابراین می‌توانیم آن را کمی کوچک‌تر کنیم. اما فقط در صورت اطمینان این کار را انجام دهید. در اینجا دلیل آن را می‌بینیم:

```rust
fn main() {
    let mut push_string = String::with_capacity(4587520);
    let mut capacity_counter = 0;
    for _ in 0..100_000 {
        if push_string.capacity() != capacity_counter {
            println!("{}", push_string.capacity());
            capacity_counter = push_string.capacity();
        }
        push_string.push_str("I'm getting pushed into the string!");
    }
    push_string.shrink_to_fit();
    println!("{}", push_string.capacity());
    push_string.push('a');
    println!("{}", push_string.capacity());
    push_string.shrink_to_fit();
    println!("{}", push_string.capacity());
}
```

این را چاپ می‌کند:

```text
4587520
3500000
7000000
3500001
```

ابتدا اندازه `4587520` را داشتیم، اما از همه آن استفاده نکردیم. ما از `.shrink_to_fit()` استفاده کردیم و اندازه را به `3500000` کاهش دادیم. اما پس از آن متوجه می‌شویم که فراموش کردیم یک `a` را فشار دهیم. وقتی این کار را انجام دادیم، Rust دید که ما به فضای بیشتری نیاز داریم و به ما دو برابر داد: اکنون `7000000` است. اوووپسسس(خیلی بزرگ شد!) بنابراین دوباره `.shrink_to_fit()` را انجام دادیم و به `3500001` کاهش یافت.

‫`.pop()` برای `String` درست مانند یک `Vec` کار می‌کند.

```rust
fn main() {
    let mut my_string = String::from(".daer ot drah tib elttil a si gnirts sihT");
    loop {
        let pop_result = my_string.pop();
        match pop_result {
            Some(character) => print!("{}", character),
            None => break,
        }
    }
}
```

عبارت `This string is a little bit hard to read.` را چاپ می‌کند زیرا از آخرین کاراکتر شروع به برداشتن و خواندن می‌کنیم.

‫`.retain()` متدی است که از یک closure استفاده می‌کند که برای `String` نادر است. این دقیقا مانند `.filter()` برای یک تکرارکننده است.

```rust
fn main() {
    let mut my_string = String::from("Age: 20 Height: 194 Weight: 80");
    my_string.retain(|character| character.is_alphabetic() || character == ' '); // Keep if a letter or a space
    dbg!(my_string); // Let's use dbg!() for fun this time instead of println!
}
```

این را چاپ می‌کند:

```text
[src\main.rs:4] my_string = "Age  Height  Weight "
```


## OsString و CString

‫`std::ffi` بخشی از `std` است که به شما کمک می‌کند از Rust با زبان‌های دیگر یا سیستم‌عامل‌های مختلف استفاده کنید. دارای انواعی مانند `OsString` و `CString` است که در واقع `String` برای سیستم عامل یا `String` برای زبان C هستند. هر کدام نوع `&str` خود را نیز دارند: `OsStr` و `CStr`. در اینجا `ffi` مخفف «foreign function interface» به معنای «رابط عملکرد بیرونی» است.

زمانی که مجبورید با سیستم عاملی که یونیکد ندارد کار کنید، می توانید از `OsString` استفاده کنید. همه stringهای Rust یونیکد هستند، اما هر سیستم عاملی آن را ندارد. در اینجا توضیح ساده از کتابخانه استاندارد در مورد اینکه چرا `OsString` داریم را نقل قول می‌کنیم:

- یک string در یونیکس(لینوکس و غیره) ممکن است تعداد زیادی بایت در کنار هم باشد که صفر ندارند. و گاهی اوقات آنها را به عنوان Unicode UTF-8 می‌خوانید.
- یک string در ویندوز ممکن است از مقادیر تصادفی 16 بیتی ساخته شده باشد که صفر ندارند. و گاهی اوقات آنها را به عنوان Unicode UTF-16 می‌خوانید.
- در Rust، رشته ها همیشه UTF-8 معتبر هستند که ممکن است حاوی صفر باشد.

بنابراین یک `OsString` ساخته می‌شود تا توسط همه آنها خوانده شود.

می‌توانید همه کارهای معمولی را با یک `OsString` مانند `OsString::from("Write something here")` انجام دهید. همچنین یک روش جالب به نام `.into_string()` دارد که سعی می‌کند آن را به یک `String` معمولی تبدیل کند. یک `Result` برمی‌گرداند، اما قسمت `Err` فقط `OsString` اصلی است:

```rust
// 🚧
pub fn into_string(self) -> Result<String, OsString>
```

بنابراین اگر کار نکرد، فقط آن را پس می‌گیرید. شما نمی‌توانید `.unwrap()` را فراخوانی کنید زیرا باعث وحشت می‌شود، اما می‌توانید از `match` برای بازگرداندن `OsString` استفاده کنید. بیایید آن را با فراخوانی متدهایی که وجود ندارند آزمایش کنیم.

```rust
use std::ffi::OsString;

fn main() {
    // ⚠️
    let os_string = OsString::from("This string works for your OS too.");
    match os_string.into_string() {
        Ok(valid) => valid.thth(),           // Compiler: "What's .thth()??"
        Err(not_valid) => not_valid.occg(),  // Compiler: "What's .occg()??"
    }
}
```

کامپایلر دقیقا آنچه را که می خواهیم بدانیم به ما می‌گوید:

```text
error[E0599]: no method named `thth` found for struct `std::string::String` in the current scope
 --> src/main.rs:6:28
  |
6 |         Ok(valid) => valid.thth(),
  |                            ^^^^ method not found in `std::string::String`

error[E0599]: no method named `occg` found for struct `std::ffi::OsString` in the current scope
 --> src/main.rs:7:37
  |
7 |         Err(not_valid) => not_valid.occg(),
  |                                     ^^^^ method not found in `std::ffi::OsString`
```
`valid` is `String`
می بینیم که تایپ `valid`(معتبر) `String` است و تایپ `not_valid`(نامعتبر) `OsString`.

## mem

‫`std::mem` متدهای بسیار جالبی دارد. برخی از آنها را قبلا دیده بودیم، مانند `.size_of()`, `.size_of_val()` و `.drop()`:


```rust
use std::mem;

fn main() {
    println!("{}", mem::size_of::<i32>());
    let my_array = [8; 50];
    println!("{}", mem::size_of_val(&my_array));
    let mut some_string = String::from("You can drop a String because it's on the heap");
    mem::drop(some_string);
    // some_string.clear();   If we did this it would panic
}
```

این را چاپ می‌کند:

```text
4
200
```

در اینجا چند متد دیگر `mem` را خواهیم دید:

### swap
‫`swap()`: با این کار می‌توانید مقادیر بین دو متغیر را تغییر دهید. برای انجام این کار از یک مرجع قابل تغییر برای هر کدام استفاده می‌کنید. وقتی دو چیز دارید که می‌خواهید مقادیرشان را جابجا کنید و Rust به دلیل قوانین قرض گرفتن به شما اجازه این کار را نمی‌دهد یا زمانی که می‌خواهید به سرعت دو متغیر را سوییچ کنید این متد مفید است.

اینجا یک مثال داریم:

```rust
use std::{mem, fmt};

struct Ring { // Create a ring from Lord of the Rings
    owner: String,
    former_owner: String,
    seeker: String, // seeker means "person looking for it"
}

impl Ring {
    fn new(owner: &str, former_owner: &str, seeker: &str) -> Self {
        Self {
            owner: owner.to_string(),
            former_owner: former_owner.to_string(),
            seeker: seeker.to_string(),
        }
    }
}

impl fmt::Display for Ring { // Display to show who has it and who wants it
        fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
            write!(f, "{} has the ring, {} used to have it, and {} wants it", self.owner, self.former_owner, self.seeker)
        }
}

fn main() {
    let mut one_ring = Ring::new("Frodo", "Gollum", "Sauron");
    println!("{}", one_ring);
    mem::swap(&mut one_ring.owner, &mut one_ring.former_owner); // Gollum got the ring back for a second
    println!("{}", one_ring);
}
```

چاپ خواهد شد:

```text
Frodo has the ring, Gollum used to have it, and Sauron wants it
Gollum has the ring, Frodo used to have it, and Sauron wants it
```

### replace
‫`replace()`: این مانند swap است و در واقع از swap در داخل کد استفاده می‌کند، همانطور که می‌بینید:

```rust
pub fn replace<T>(dest: &mut T, mut src: T) -> T {
    swap(dest, &mut src);
    src
}
```

فقط یک مبادله انجام می‌دهد و سپس مورد دیگر را برمی‌گرداند. با این کار شما مقدار را با چیز دیگری که در آن قرار داده‌اید جایگزین می‌کنید. و از آنجایی که مقدار قدیمی را برمی‌گرداند پس اگر می‌خواهید آن مقدار را هم از دست ندهید، برای نگه‌داشتن آن باید از `let` استفاده کنید. در اینجا یک مثال سریع داریم:

```rust
use std::mem;

struct City {
    name: String,
}

impl City {
    fn change_name(&mut self, name: &str) {
        let old_name = mem::replace(&mut self.name, name.to_string());
        println!(
            "The city once called {} is now called {}.",
            old_name, self.name
        );
    }
}

fn main() {
    let mut capital_city = City {
        name: "Constantinople".to_string(),
    };
    capital_city.change_name("Istanbul");
}
```

این را چاپ می‌کند: `The city once called Constantinople is now called Istanbul.`.

### take
متد `.take()` مانند `.replace()` است اما مقدار پیش فرض را در آیتم باقی می‌گذارد. به یاد دارید که مقادیر پیش فرض معمولا مواردی مانند 0، "" و غیره هستند. اعلان آن به این صورت است:

```rust
// 🚧
pub fn take<T>(dest: &mut T) -> T
where
    T: Default,
```

بنابراین می‌توانید کاری شبیه به این انجام دهید:

```rust
use std::mem;

fn main() {
    let mut number_vec = vec![8, 7, 0, 2, 49, 9999];
    let mut new_vec = vec![];

    number_vec.iter_mut().for_each(|number| {
        let taker = mem::take(number);
        new_vec.push(taker);
    });

    println!("{:?}\n{:?}", number_vec, new_vec);
}
```

و همانطور که می‌بینید، همه اعداد را با 0 جایگزین کرد: هیچ اندیسی حذف نشد.

```text
[0, 0, 0, 0, 0, 0]
[8, 7, 0, 2, 49, 9999]
```



البته، برای تایپ خود می‌توانید `Default`(پیش‌فرض) را برای هر چیزی که می‌خواهید پیاده‌سازی کنید. بیایید به مثالی نگاه کنیم که در آن یک `Bank`(بانک) و یک `Robber`(دزد) داریم. هر بار که او از `Bank` سرقت می‌کند، پول را از باجه می‌گیرد. اما باجه می‌تواند هر زمان که بخواهد از صندوق پشتی پول بردارد، بنابراین همیشه 50 دلار پول دارد. ما تایپ خودمان را بر این اساس می‌سازیم تا همیشه 50 داشته باشد. در اینجا نحوه کارکرد آن‌را ببینیم:

```rust
use std::mem;
use std::ops::{Deref, DerefMut}; // We will use this to get the power of u32

struct Bank {
    money_inside: u32,
    money_at_desk: DeskMoney, // This is our "smart pointer" type. It has its own default, but it will use u32
}

struct DeskMoney(u32);

impl Default for DeskMoney {
    fn default() -> Self {
        Self(50) // default is always 50, not 0
    }
}

impl Deref for DeskMoney { // With this we can access the u32 using *
    type Target = u32;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

impl DerefMut for DeskMoney { // And with this we can add, subtract, etc.
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.0
    }
}

impl Bank {
    fn check_money(&self) {
        println!(
            "There is ${} in the back and ${} at the desk.\n",
            self.money_inside, *self.money_at_desk // Use * so we can just print the u32
        );
    }
}

struct Robber {
    money_in_pocket: u32,
}

impl Robber {
    fn check_money(&self) {
        println!("The robber has ${} right now.\n", self.money_in_pocket);
    }

    fn rob_bank(&mut self, bank: &mut Bank) {
        let new_money = mem::take(&mut bank.money_at_desk); // Here it takes the money, and leaves 50 because that is the default
        self.money_in_pocket += *new_money; // Use * because we can only add u32. DeskMoney can't add
        bank.money_inside -= *new_money;    // Same here
        println!("She robbed the bank. She now has ${}!\n", self.money_in_pocket);
    }
}

fn main() {
    let mut bank_of_klezkavania = Bank { // Set up our bank
        money_inside: 5000,
        money_at_desk: DeskMoney(50),
    };
    bank_of_klezkavania.check_money();

    let mut robber = Robber { // Set up our robber
        money_in_pocket: 50,
    };
    robber.check_money();

    robber.rob_bank(&mut bank_of_klezkavania); // Rob, then check money
    robber.check_money();
    bank_of_klezkavania.check_money();

    robber.rob_bank(&mut bank_of_klezkavania); // Do it again
    robber.check_money();
    bank_of_klezkavania.check_money();

}
```

این متن چاپ خواهد شد:

```text
There is $5000 in the back and $50 at the desk.

The robber has $50 right now.

She robbed the bank. She now has $100!

The robber has $100 right now.

There is $4950 in the back and $50 at the desk.

She robbed the bank. She now has $150!

The robber has $150 right now.

There is $4900 in the back and $50 at the desk.
```

می‌بینید که همیشه 50 دلار پشت میز است.


## پیش درآمد (prelude)

کتابخانه استاندارد یک پیش درآمد دارد، به همین دلیل است که برای ایجاد یک `Vec` نیازی به نوشتن مواردی مانند `use std::vec::Vec` نیست. می‌توانید همه موارد را [اینجا](https://doc.rust-lang.org/std/prelude/index.html#prelude-contents) ببینید، و تقریبا همه آنها را می‌شناسید:

- ‫`std::marker::{Copy, Send, Sized, Sync, Unpin}`. قبلا `Unpin` را ندیده‌اید، زیرا تقریبا برای هر تایپی استفاده می‌شود(مانند `Sized` که بسیار رایج است). `pin`(سنجاق کردن) یعنی نگذارید چیزی حرکت کند. در این مورد، `pin` به این معنی است که نمی‌تواند در حافظه جابه‌جا شود، اما اکثر موارد دارای `Unpin` هستند، بنابراین شما می‌توانید آن‌ها را جا‌به‌جا کنید. به همین دلیل است که توابعی مانند `std::mem::replace` کار می‌کنند، زیرا پین نشده‌اند.
- `std::ops::{Drop, Fn, FnMut, FnOnce}`.
- `std::mem::drop`
- `std::boxed::Box`.
- ‫`std::borrow::ToOwned`. قبلا این را با `Cow` دیدید، که می‌تواند محتوای قرض‌گرفته شده را بگیرد و مالک آن شود. برای این کار از `.to_owned()` استفاده می‌کند. همچنین می‌توانید از `.to_owned()` در `&str` برای دریافت `String` و همین‌طور برای سایر مقادیر قرض‌شده استفاده کنید.
- `std::clone::Clone`
- `std::cmp::{PartialEq, PartialOrd, Eq, Ord}`.
- `std::convert::{AsRef, AsMut, Into, From}`.
- `std::default::Default`.
- ‫`std::iter::{Iterator, Extend, IntoIterator, DoubleEndedIterator, ExactSizeIterator}`ما قبلا از `.rev()` برای یک تکرار کننده استفاده کردیم: این در واقع یک `DoubleEndedIterator` می‌سازد. یک `ExactSizeIterator` چیزی شبیه به `0..10` است: از قبل می‌داند که `.len()` آن 10 است. سایر تکرارکننده‌ها طول را به طور قطع نمی‌دانند.
- `std::option::Option::{self, Some, None}`.
- `std::result::Result::{self, Ok, Err}`.
- `std::string::{String, ToString}`.
- `std::vec::Vec`.

اگر به دلایلی پیش درآمد را نخواهید چه؟ فقط `#![no_implicit_prelude]` را اضافه کنید. بیایید آن را امتحان کنیم و شکایت کردن کامپایلر را تماشا کنیم:

```rust
// ⚠️
#![no_implicit_prelude]
fn main() {
    let my_vec = vec![8, 9, 10];
    let my_string = String::from("This won't work");
    println!("{:?}, {}", my_vec, my_string);
}
```

حالا Rust نمی‌داند می‌خواهید چه کاری انجام دهید:

```text
error: cannot find macro `println` in this scope
 --> src/main.rs:5:5
  |
5 |     println!("{:?}, {}", my_vec, my_string);
  |     ^^^^^^^

error: cannot find macro `vec` in this scope
 --> src/main.rs:3:18
  |
3 |     let my_vec = vec![8, 9, 10];
  |                  ^^^

error[E0433]: failed to resolve: use of undeclared type or module `String`
 --> src/main.rs:4:21
  |
4 |     let my_string = String::from("This won't work");
  |                     ^^^^^^ use of undeclared type or module `String`

error: aborting due to 3 previous errors
```

بنابراین برای این کد ساده باید به Rust بگویید که از crate خارجی(`extern`) به نام `std` و سپس از آیتم‌هایی که می‌خواهید استفاده کند. در اینجا هر کاری که باید انجام دهیم فقط برای ایجاد یک Vec و یک String و چاپ آن را مرور می‌کنیم:

```rust
#![no_implicit_prelude]

extern crate std; // Now you have to tell Rust that you want to use a crate called std
use std::vec; // We need the vec macro
use std::string::String; // and string
use std::convert::From; // and this to convert from a &str to the String
use std::println; // and this to print

fn main() {
    let my_vec = vec![8, 9, 10];
    let my_string = String::from("This won't work");
    println!("{:?}, {}", my_vec, my_string);
}
```

و حالا بالاخره کار می‌کند و `[8, 9, 10], This won't work` را چاپ می‌کند. بنابراین می‌توانید ببینید که چرا Rust از پیش درآمد استفاده می‌کند. اما اگر بخواهید، نیازی به استفاده از آن ندارید. و حتی می‌توانید از `#![no_std]` استفاده کنید(این را یک بار کردیم) برای زمانی که حتی نمی‌توانید از چیزی مانند حافظه stack استفاده کنید. اما در بیشتر مواقع لازم نیست اصلا به عدم استفاده از پیش درآمد یا `std` فکر کنید.

پس چرا ما قبلا کلمه کلیدی `extern` را ندیدیم؟ به این دلیل است که دیگر آنقدرها به آن نیاز ندارید. پیش از این، هنگام آوردن یک crate خارجی باید از آن استفاده می‌کردید. مثلا برای استفاده از `rand` در گذشته، باید می‌نوشتید:

```rust
extern crate rand;
```

و سپس عبارت `use` برای modها، traitها و غیره که می‌خواهید استفاده کنید. اما کامپایلر Rust اکنون دیگر به این کمک نیاز ندارد، شما فقط می توانید از `use` استفاده کنید و می‌داند کجا آن را پیدا کند. بنابراین دیگر تقریبا هرگز به `extern crate` نیاز ندارید، اما در کد Rust دیگران ممکن است همچنان آن را در بالای کد ببینید.



## time

‫`std::time` جایی است که می‌توانید توابع برای زمان را از آن دریافت کنید.(اگر توابع بیشتری می‌خواهید، crateهایی مانند `chrono` می‌تواند برایتان استفاده داشته باشد.) ساده‌ترین تابع فقط گرفتن زمان سیستم با `Instant::now()` است.

```rust
use std::time::Instant;

fn main() {
    let time = Instant::now();
    println!("{:?}", time);
}
```

اگر آن را چاپ کنید، چیزی شبیه این دریافت خواهید کرد: `Instant { tv_sec: 2738771, tv_nsec: 685628140 }`. این در مورد ثانیه ها و نانوثانیه ها صحبت می‌کند، اما خیلی مفید نیست. اگر به عنوان مثال به 2738771 ثانیه نگاه کنید(این مثال در August نوشته شده)، 31.70 روز است(`2738771/60/60/24=31.7`). این ربطی به ماه یا روز سال ندارد. اما صفحه مستندات `Instant` به ما می‌گوید که قرار نیست به تنهایی مفید باشد. می‌گوید که «مبهم است و فقط برای مدت زمان مفید است». مبهم به معنای «تو نمی توانی آن را بفهمی» و مدت زمان به معنای «چقدر گذشته». بنابراین فقط در هنگام انجام کارهایی مانند مقایسه زمان مفید است.

اگر به traitهای سمت چپ نگاه کنید، یکی از آنها `Sub<Instant>` است. به این معنی که می توانیم از `-` برای تفریق یکی از دیگری استفاده کنیم. و وقتی روی [src] کلیک می‌کنیم تا ببینیم چه کاری انجام می‌دهد، می‌گوید:

```rust
impl Sub<Instant> for Instant {
    type Output = Duration;

    fn sub(self, other: Instant) -> Duration {
        self.duration_since(other)
    }
}
```

بنابراین یک `Instant` طول می‌کشد و از `.duration_since()` برای دادن `Duration` استفاده می‌کند. بیایید آن را چاپ کنیم. ما دو `Instant::now()` را درست در کنار هم می‌سازیم، سپس برنامه را برای مدتی مشغول می‌کنیم. سپس یک `Instant::now()` دیگر می‌سازیم. در نهایت، خواهیم دید که چقدر طول کشید.

```rust
use std::time::Instant;

fn main() {
    let time1 = Instant::now();
    let time2 = Instant::now(); // These two are right next to each other

    let mut new_string = String::new();
    loop {
        new_string.push('წ'); // Make Rust push this Georgian letter onto the String
        if new_string.len() > 100_000 { //  until it is 100,000 bytes long
            break;
        }
    }
    let time3 = Instant::now();
    println!("{:?}", time2 - time1);
    println!("{:?}", time3 - time1);
}
```

چیزی شبیه به این را چاپ می‌کند:

```text
1.025µs
683.378µs
```

این مقدار کمی بیش از 1 میکروثانیه در مقابل 683 میکروثانیه است. می‌توانیم ببینیم که Rust برای انجام این‌کار به زمان کمی نیاز داشت.

یک کار سرگرم کننده وجود دارد که ما می توانیم تنها با یک `Instant` انجام دهیم. می‌توانیم آن را  با `format!("{:?}", Instant::now());` به یک `String` تبدیل کنیم:

```rust
use std::time::Instant;

fn main() {
    let time1 = format!("{:?}", Instant::now());
    println!("{}", time1);
}
```

که چیزی شبیه به `Instant { tv_sec: 2740773, tv_nsec: 632821036 }` را چاپ می‌کند. این مفید نیست، اما اگر از `iter()` و `.rev()` و `.skip(2)` استفاده کنیم، می‌توانیم `}` و ` ` را در پایان رد کنیم. ما می‌توانیم از آن برای ایجاد یک سازنده‌ی اعداد تصادفی استفاده کنیم.

```rust
use std::time::Instant;

fn bad_random_number(digits: usize) {
    if digits > 9 {
        panic!("Random number can only be up to 9 digits");
    }
    let now = Instant::now();
    let output = format!("{:?}", now);

    output
        .chars()
        .rev()
        .skip(2)
        .take(digits)
        .for_each(|character| print!("{}", character));
    println!();
}

fn main() {
    bad_random_number(1);
    bad_random_number(1);
    bad_random_number(3);
    bad_random_number(3);
}
```

این کد چیزی شبیه به این خروجی را چاپ خواهد کرد:

```text
6
4
967
180
```

این تابع `bad_random_number`(عدد تصادفی بد) نامیده می‌شود، زیرا سازنده اعداد تصادفی خیلی خوبی نیست. Rust برای این‌کار crateهای بهتری دارد که اعداد تصادفی با کدی حتی کمتر از `rand` می‌سازند مانند `fastrand`. اما این مثال خوبی بود از این‌که چگونه می توانید از تخیل خود برای انجام کاری با `Instant` استفاده کنید.

وقتی در یک thread هستید، می‌توانید از `std::thread::sleep` استفاده کنید تا thread برای مدتی متوقف شود. وقتی این کار را انجام می‌دهید، باید به آن مدت زمان بدهید. برای این کار لازم نیست بیش از یک thread بسازید زیرا هر برنامه حداقل روی یک رشته قرار دارد. `sleep` به `Duration` نیاز دارد، بنابراین می‌تواند بداند چه مدت باید بخوابد. می‌توانید واحد را به این صورت انتخاب کنید: `Duration::from_millis()` یا `Duration::from_secs` و غیره. یک مثال ببینیم:

```rust
use std::time::Duration;
use std::thread::sleep;

fn main() {
    let three_seconds = Duration::from_secs(3);
    println!("I must sleep now.");
    sleep(three_seconds);
    println!("Did I miss anything?");
}
```

این را چاپ می‌کند:

```text
I must sleep now.
Did I miss anything?
```

‫thread برای سه ثانیه کاری انجام نمی‌دهد. معمولا زمانی از `.sleep()` استفاده می‌کنید که threadهای زیادی دارید که باید چیزی را به تعداد زیاد امتحان کنند، مانند اتصال. در حالی‌که می‌خواهید گاهی اوقات آن را بررسی کند اما شما نمی‌خواهید که thread از پردازنده شما برای 100,000 بار در یک ثانیه استفاده کند. بنابراین می‌توانید `Duration` را تنظیم کنید، و هر بار که بیدار می‌شود، سعی می‌کند وظیفه‌اش را انجام دهد.


## سایر ماکروها


بیایید نگاهی به ماکروهای دیگر بیندازیم.

### unreachable!

این ماکرو به نوعی مانند `todo!()` است، با این تفاوت که برای کدهایی است که هرگز انجام نخواهید داد. شاید شما یک `match` در یک enum داشته باشید که می‌دانید هرگز یکی از بازوها را انتخاب نمی‌کند، بنابراین هرگز نمی‌توانید به کد دسترسی پیدا کنید. اگر اینطور است، می توانید `unreachable!()`را بنویسید تا کامپایلر بداند که می تواند آن قسمت را نادیده بگیرد.

به عنوان مثال، فرض کنید برنامه‌ای دارید که وقتی مکانی را برای زندگی انتخاب می‌کنید چیزی می‌نویسد. آن مکان‌ها در اوکراین هستند و همه آنها به جز چرنوبیل خوب هستند. برنامه شما به کسی اجازه نمی‌دهد چرنوبیل را انتخاب کند، زیرا در حال حاضر مکان خوبی برای زندگی نیست. اما enum خیلی وقت پیش در کد شخص دیگری ساخته شده است و شما نمی‌توانید آن را تغییر دهید. بنابراین در یک بازوی `match` می‌توانید از این ماکرو استفاده کنید:

```rust
enum UkrainePlaces {
    Kiev,
    Kharkiv,
    Chernobyl, // Pretend we can't change the enum - Chernobyl will always be here
    Odesa,
    Dnipro,
}

fn choose_city(place: &UkrainePlaces) {
    use UkrainePlaces::*;
    match place {
        Kiev => println!("You will live in Kiev"),
        Kharkiv => println!("You will live in Kharkiv"),
        Chernobyl => unreachable!(),
        Odesa => println!("You will live in Odesa"),
        Dnipro => println!("You will live in Dnipro"),
    }
}

fn main() {
    let user_input = UkrainePlaces::Kiev; // Pretend the user input is made from some other function. The user can't choose Chernobyl, no matter what
    choose_city(&user_input);
}
```

چاپ خواهد کرد: `You will live in Kiev`.

دیدن و خواندن `unreachable!()` در کد برای شما هم خوب است زیرا یادآوری می‌کند که بخشی از کد غیرقابل دسترسی است و شما باید مطمین باشید که کد در واقع غیرقابل دسترسی می‌ماند. اگر کامپایلر `unreachable!()` را فراخوانی کند، برنامه دچار وحشت می‌شود.

همچنین، اگر کدهای غیرقابل دسترسی داشته باشید که کامپایلر از آن مطلع باشد، به شما خواهد گفت. در اینجا یک مثال سریع آورده شده است:

```rust
fn main() {
    let true_or_false = true;

    match true_or_false {
        true => println!("It's true"),
        false => println!("It's false"),
        true => println!("It's true"), // Whoops, we wrote true again
    }
}
```

خواهد گفت:

```text
warning: unreachable pattern
 --> src/main.rs:7:9
  |
7 |         true => println!("It's true"),
  |         ^^^^
  |
```

اما `unreachable!()` برای زمانی است که کامپایلر نمی‌تواند بداند، مانند مثال قبلی ما.



### column!, line!, file!, module_path!

این چهار ماکرو به نوعی شبیه `dbg!()` هستند، زیرا شما آنها را برای ارایه اطلاعات debug(اشکال‌زدایی) استفاده می‌کنید. اما آنها هیچ متغیری را نمی گیرند، شما فقط آنها را با براکت‌ها استفاده می‌کنید و هیچ چیز دیگری. یادگیری آنها با هم آسان است:

- ‫`column!()` ستونی را که در آن نوشته‌اید به شما می‌دهد.
‫- `file!()` نام فایلی را که در آن نوشته‌اید را به شما می‌دهد.
- ‫`line!()` خطی را که در آن نوشته اید به شما می‌دهد و
- ‫`module_path!` ماژول را در جایی که هست به شما می‌دهد.

کد بعدی هر سه را در یک مثال ساده نشان می‌دهد. ما وانمود خواهیم کرد که کدهای بسیار بیشتری وجود دارد (modهایی درون mod)، زیرا به این دلیل است که می‌خواهیم از این ماکروها استفاده کنیم. می‌توانید یک برنامه Rust بزرگ را روی بسیاری از modها و فایل‌ها تصور کنید.

```rust
pub mod something {
    pub mod third_mod {
        pub fn print_a_country(input: &mut Vec<&str>) {
            println!(
                "The last country is {} inside the module {}",
                input.pop().unwrap(),
                module_path!()
            );
        }
    }
}

fn main() {
    use something::third_mod::*;
    let mut country_vec = vec!["Portugal", "Czechia", "Finland"];
    
    // do some stuff
    println!("Hello from file {}", file!());

    // do some stuff
    println!(
        "On line {} we got the country {}",
        line!(),
        country_vec.pop().unwrap()
    );

    // do some more stuff

    println!(
        "The next country is {} on line {} and column {}.",
        country_vec.pop().unwrap(),
        line!(),
        column!(),
    );

    // lots more code

    print_a_country(&mut country_vec);
}
```

چاپ خواهد کرد:

```text
Hello from file src/main.rs
On line 23 we got the country Finland
The next country is Czechia on line 32 and column 9.
The last country is Portugal inside the module rust_book::something::third_mod
```


### cfg!

می‌دانیم که می‌توانید از ویژگی‌هایی مانند `#[cfg(test)]` و `#[cfg(windows)]` استفاده کنید تا به کامپایلر بگویید در موارد خاص چه کاری انجام دهد. هنگامی که `test` را مشخص می‌کنید، زمانی آن‌را اجرا می‌کند که Rust را در حالت تست اجرا می‌کنید، کد را اجرا می‌کند(اگر در کامپیوترتان کد را اجرا می‌کنید، وقتی که `cargo test` را اجرا کرده باشید). و هنگامی که از `windows` استفاده می‌کنید، اگر کاربر از ویندوز استفاده می‌کند، کد را اجرا می کند. اما شاید بخواهید فقط یک قسمت خیلی کوچک از کد را بسته به سیستم عامل و غیره تغییر دهید. در آن زمان است که این ماکرو مفید است. به شما یک `bool` برمی گرداند.

```rust
fn main() {
    let helpful_message = if cfg!(target_os = "windows") { "backslash" } else { "slash" };

    println!(
        "...then in your hard drive, type the directory name followed by a {}. Then you...",
        helpful_message
    );
}
```

این بسته به سیستم شما متفاوت چاپ می شود. Rust Playground روی گنو/لینوکس اجرا می شود، بنابراین چاپ می‌شود:

```text
...then in your hard drive, type the directory name followed by a slash. Then you...
```

‫`cfg!()` برای هر نوع پیکربندی کار می‌کند. در اینجا مثالی از یک تابع داریم که هنگام استفاده از آن در یک تست متفاوت اجرا می‌شود.

```rust
#[cfg(test)] // cfg! will know to look for the word test
mod testing {
    use super::*;
    #[test]
    fn check_if_five() {
        assert_eq!(bring_number(true), 5); // This bring_number() function should return 5
    }
}

fn bring_number(should_run: bool) -> u32 { // This function takes a bool as to whether it should run
    if cfg!(test) && should_run { // if it should run and has the configuration test, return 5
        5
    } else if should_run { // if it's not a test but it should run, print something. When you run a test it ignores println! statements
        println!("Returning 5. This is not a test");
        5
    } else {
        println!("This shouldn't run, returning 0."); // otherwise return 0
        0
    }
}

fn main() {
    bring_number(true);
    bring_number(false);
}
```

اکنون بسته به پیکربندی هر بار متفاوت اجرا می‌شود. اگر فقط برنامه را اجرا کنید، این را به شما می‌دهد:

```text
Returning 5. This is not a test
This shouldn't run, returning 0.
```

اما اگر آن را در حالت تست(`cargo test`) اجرا کنید، چون تست همیشه در این حالت 5 را برمیگرداند، با موفقیت پاس میشود.

```text
running 1 test
test testing::check_if_five ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```


