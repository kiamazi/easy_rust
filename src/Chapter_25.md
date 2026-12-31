# Enums
**این فصل را در YouTube ببینید: [بخش 1](https://youtu.be/SRnqNTJUgjs)، [بخش 2](https://youtu.be/F_EcbWM63lk)، [بخش 3](https://youtu .be/2uh64U9JesA) و [قسمت 4](https://youtu.be/LOHVUYTc5Us)**

‫`enum` مخفف enumerations(شمارش) است. آنها بسیار شبیه به یک struct هستند، اما متفاوت. تفاوت اینجاست:

- وقتی یک چیز **و** چیز دیگر را می خواهید از یک `struct` استفاده کنید.
- هنگامی که یک چیز **یا** چیز دیگری را می خواهید از `enum` استفاده کنید.

بنابراین structها برای ذخیره **چیزهای زیاد** کنار هم هستند، در حالی که enumها برای انتخاب از بین **گزینه‌های زیاد**.

برای تعریف یک enum یک `enum` را بنویسید و سپس یک بلوک کد `{}` همراه با گزینه‌های مورد نظرتان درون آن که با کاما از هم جدا شده‌اند. درست مانند struct، قسمت آخر می‌تواند کاما داشته باشد یا نداشته باشد. ما یک فهرست به نام `ThingsInTheSky` ایجاد خواهیم کرد:

```rust
enum ThingsInTheSky {
    Sun,
    Stars,
}

fn main() {}
```

این یک enum است زیرا می‌توانید خورشید را ببینید، **یا** ستاره‌ها را: باید یکی را انتخاب کنید. این گزینه‌ها **variant** نامیده می‌شوند.

```rust
// create the enum with two choices
enum ThingsInTheSky {
    Sun,
    Stars,
}

// With this function we can use an i32 to create ThingsInTheSky.
fn create_skystate(time: i32) -> ThingsInTheSky {
    match time {
        6..=18 => ThingsInTheSky::Sun, // Between 6 and 18 hours we can see the sun
        _ => ThingsInTheSky::Stars, // Otherwise, we can see stars
    }
}

// With this function we can match against the two choices in ThingsInTheSky.
fn check_skystate(state: &ThingsInTheSky) {
    match state {
        ThingsInTheSky::Sun => println!("I can see the sun!"),
        ThingsInTheSky::Stars => println!("I can see the stars!")
    }
}

fn main() {
    let time = 8; // it's 8 o'clock
    let skystate = create_skystate(time); // create_skystate returns a ThingsInTheSky
    check_skystate(&skystate); // Give it a reference so it can read the variable skystate
}
```

این چاپ می‌شود `I can see the sun!`.

## ذخیره «داده» در enum 
شما همچنین می‌توانید به یک enum «داده» هم اضافه کنید.

```rust
enum ThingsInTheSky {
    Sun(String), // Now each variant has a string
    Stars(String),
}

fn create_skystate(time: i32) -> ThingsInTheSky {
    match time {
        6..=18 => ThingsInTheSky::Sun(String::from("I can see the sun!")), // Write the strings here
        _ => ThingsInTheSky::Stars(String::from("I can see the stars!")),
    }
}

fn check_skystate(state: &ThingsInTheSky) {
    match state {
        ThingsInTheSky::Sun(description) => println!("{}", description), // Give the string the name description so we can use it
        ThingsInTheSky::Stars(n) => println!("{}", n), // Or you can name it description. Or anything else - it doesn't matter
    }
}

fn main() {
    let time = 8; // it's 8 o'clock
    let skystate = create_skystate(time); // create_skystate returns a ThingsInTheSky
    check_skystate(&skystate); // Give it a reference so it can read the variable skystate
}
```

همان همان متن قبلی چاپ خواهد شد: `I can see the sun!`

## import
شما همچنین می‌توانید یک enum را «import» کنید تا نیازی به نوشتن تایپ enum هر بار که می‌خواهید به یک variant اشاره کنید نداشته باشید. در اینجا یک مثال را با هر ۲ حالت با و بدون import کردن بررسی می‌کنیم. در پیاد‌ه‌سازی اول باید هر بار که مقدار ارسالی را با حالت روحی خود تطبیق می‌دهیم، `Mood::` را تایپ کنیم:

```rust
enum Mood {
    Happy,
    Sleepy,
    NotBad,
    Angry,
}

fn match_mood(mood: &Mood) -> i32 {
    let happiness_level = match mood {
        Mood::Happy => 10, // Here we type Mood:: every time
        Mood::Sleepy => 6,
        Mood::NotBad => 7,
        Mood::Angry => 2,
    };
    happiness_level
}

fn main() {
    let my_mood = Mood::NotBad;
    let happiness_level = match_mood(&my_mood);
    println!("Out of 1 to 10, my happiness is {}", happiness_level);
}
```

در خروجی `Out of 1 to 10, my happiness is 7` چاپ می‌شود.

حالا بیایید enum خود را import کنیم، تا حجم تایپ کردنمان را کمتر کنیم. این کار را با استفاده از `use Mood::` انجام می‌دهیم و برای import کردن همه چیز، از `*` استفاده می‌کنیم. توجه کنید: هرچند کلید derefrence هم `*` بود، اما اینجا کاملا متفاوت است و همان معنی را نمی‌دهد.

```rust
enum Mood {
    Happy,
    Sleepy,
    NotBad,
    Angry,
}

fn match_mood(mood: &Mood) -> i32 {
    use Mood::*; // We imported everything in Mood. Now we can just write Happy, Sleepy, etc.
    let happiness_level = match mood {
        Happy => 10, // We don't have to write Mood:: anymore
        Sleepy => 6,
        NotBad => 7,
        Angry => 2,
    };
    happiness_level
}

fn main() {
    let my_mood = Mood::Happy;
    let happiness_level = match_mood(&my_mood);
    println!("Out of 1 to 10, my happiness is {}", happiness_level);
}
```

## تبدیل enum به مقدار
بخش‌های یک `enum` را همچنین می‌توان به یک عدد صحیح تبدیل کرد. به این دلیل که Rust به هر بازوی یک `enum` عددی می‌دهد که از 0 شروع می‌شود. اگر enum شما هیچ داده‌ای درخودش نداشته باشد، می‌توانید از همین مقدار پیش فرض استفاده کنید.

```rust
enum Season {
    Spring, // If this was Spring(String) or something it wouldn't work
    Summer,
    Autumn,
    Winter,
}

fn main() {
    use Season::*;
    let four_seasons = vec![Spring, Summer, Autumn, Winter];
    for season in four_seasons {
        println!("{}", season as u32);
    }
}
```

این چاپ خواهد شد:

```text
0
1
2
3
```

البته شما اگر بخواهید می‌توانید عدد متفاوتی به هر variant بدهید، Rust اهمیتی نمی‌دهد و می‌تواند به همان روش قبل از این اعداد جدید استفاده کند. فقط یک `=` و عدد خود را به variant مورد نظرتان اختصاص بدهید. لازم نیست اگر نمی‌خواهید به همه آنها یک مقدار جدید بدهید. اما اگر این کار را نکنید، Rust به بازویی که مقدار ندارد مقداری برابر با مقدار بازوی قبلی بعلاوه 1 می‌دهد.

```rust
enum Star {
    BrownDwarf = 10,
    RedDwarf = 50,
    YellowStar = 100,
    RedGiant = 1000,
    DeadStar, // فکر میکنید این بازو چه مقداری خواهد داشت؟?
}

fn main() {
    use Star::*;
    let starvec = vec![BrownDwarf, RedDwarf, YellowStar, RedGiant];
    for star in starvec {
        match star as u32 {
            size if size <= 80 => println!("Not the biggest star."), // Remember: size doesn't mean anything. It's just a name we chose so we can print it
            size if size >= 80 => println!("This is a good-sized star."),
            _ => println!("That star is pretty big!"),
        }
    }
    println!("What about DeadStar? It's the number {}.", DeadStar as u32);
}
```

این را چاپ می‌کند:


```text
Not the biggest star.
Not the biggest star.
This is a good-sized star.
This is a good-sized star.
What about DeadStar? It's the number 1001.
```

به شکل پیش‌فرض قدار `DeadStar` باید 4 می‌بود، اما اکنون 1001 است.

## Enumها برای استفاده از تایپ‌های چندگانه

می‌دانید که آیتم‌های یک `Vec`، آرایه و غیره همه باید از یک تایپ باشند(فقط تاپل‌ها متفاوت هستند). اما می‌توانید از enum برای قرار دادن تایپ‌های مختلف کنار یکدیگر استفاده کنید.

تصور کنید می‌خواهیم یک `Vec` با اعداد `u32` و `i32` همزمان داشته باشیم. البته، می‌توانید یک `Vec<(u32, i32)>` (یک vec از تاپل‌‌های `(u32، i32)`) بسازید، اما در موقعیتی هستیم که مقادیر تکی و نه مجموعه‌ای می‌خواهیم. بنابراین در اینجا می توانید از enum استفاده کنید. بگذارید در اینجا به یک مثال ساده نگاه کنیم:

```rust
enum Number {
    U32(u32),
    I32(i32),
}

fn main() {}
```

حالا این‌جا دو گزینه وجود دارد: variant اول با نام `U32` که یک `u32` در خود نگه می‌دارد، و variant دوم با نام `I32` با مقدار `i32` در داخلش. `U32` و `I32` فقط نام‌هایی هستند که ما ساخته‌ایم. آن‌ها می‌توانستند `UThirtyTwo` یا `IThirtyTwo` یا هر چیز دیگری باشند.

حالا، اگر آنها را در یک `Vec` قرار دهیم، فقط یک `Vec<Number>` خواهیم داشت، یک vec که مقادریری از نوع `Number` در خود ذخیره می‌کند، و کامپایلر خوشحال است زیرا همه از یک تایپ هستند. کامپایلر اهمیتی نمی‌دهد که `u32` یا `i32` در variantها داشته باشیم زیرا همه چیز در یک تایپ واحد به نام «Number» قرار دارد. و از آنجایی که یک enum است، شما می‌توانید هرکدام را انتخاب کنید، که این دقیقا همان چیزی است که ما می‌خواهیم. برای انتخاب تایپ هر عدد از متد `.is_positive()` استفاده خواهیم کرد. اگر `true` باشد، `U32` و اگر `false` باشد، `I32` را انتخاب خواهیم کرد.


```rust
enum Number {
    U32(u32),
    I32(i32),
}

fn get_number(input: i32) -> Number {
    let number = match input.is_positive() {
        true => Number::U32(input as u32), // change it to u32 if it's positive
        false => Number::I32(input), // otherwise just give the number because it's already i32
    };
    number
}


fn main() {
    let my_vec = vec![get_number(-800), get_number(8)];

    for item in my_vec {
        match item {
            Number::U32(number) => println!("It's a u32 with the value {}", number),
            Number::I32(number) => println!("It's an i32 with the value {}", number),
        }
    }
}
```

این همان چیزی را چاپ خواهد کرد که ما می‌خواستیم ببینیم:

```text
It's an i32 with the value -800
It's a u32 with the value 8
```


