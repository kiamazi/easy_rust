# ‫crateهای خارجی

در این‌جا منظورمان از crateهای خارجی «crate شخص دیگری» است.

برای این بخش شما *تقریبا* نیاز به نصب Rust دارید، اما ما همچنان می‌توانیم فقط از Playground استفاده کنیم. اکنون می‌خواهیم یاد بگیریم که چگونه crateهایی را که دیگران نوشته‌اند import(وارد) کنیم. این کار در Rust به دو دلیل مهم است:

- وارد(import) کردن crateهای دیگر بسیار آسان است و
- کتابخانه استاندارد Rust بسیار کوچک است.

که به این معنی است: در Rust طبیعی است که برای بسیاری از عملکردهای اساسی یک crate خارجی وارد کنید. ایده این است که اگر استفاده از crateهای خارجی آسان باشد، پس می‌توانید بهترین را از بینشان انتخاب کنید. شاید یک نفر برای یک کارکرد خاص یک crate بسازد و بعد شخص دیگری crate بهتری بسازد.

در این کتاب ما فقط به برخی از محبوب‌ترین crateها نگاه خواهیم کرد، crateهایی که همه کسانی که از Rust استفاده می‌کنند می‌شناسند.

برای شروع یادگیری crateهای خارجی، ما با رایج ترین آنها شروع می کنیم: `rand`.

## rand

آیا متوجه شده‌اید که بر خلاف خیلی از کتاب‌ها و آموزش‌های موجود برای زبان‌های برنامه نویسی دیگر، ما هنوز از اعداد تصادفی استفاده نکرده‌ایم؟ دلیلش این است که اعداد تصادفی در کتابخانه استاندارد نیستند. اما crate‌های زیادی وجود دارند که به نوعی می‌توان به آن‌ها «کتابخانه تقریبا استاندارد» گفت زیرا همه از آن‌ها استفاده می‌کنند. در هر صورت، وارد کردن یک crate بسیار آسان است. اگر روی کامپیوتر خود Rust را نصب کرده‌اید و یک پروژه جدید Rust را بسازید، فایلی به نام `Cargo.toml` وجود دارد که این اطلاعات را دارد. یک فایل `Cargo.toml` در ابتدا شبیه به این است:

```text
[package]
name = "rust_book"
version = "0.1.0"
authors = ["David MacLeod"]
edition = "2018"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
```

حالا اگر می‌خواهید`rand` را اضافه کنید، آن را در `crates.io` جستجو کنید، جایی که همه crate‌ها در آنجا قرار می‌گیرند. این شما را به `https://crates.io/crates/rand` می‌رساند. و وقتی روی آن کلیک می‌کنید، صفحه‌ای را می‌بینید که می‌گوید `Cargo.toml   rand = "0.7.3"`. تنها کاری که انجام می‌دهید این است که در قسمت وابستگی‌ها `[dependencies]` آن را مانند زیر اضافه کنید:

```text
[package]
name = "rust_book"
version = "0.1.0"
authors = ["David MacLeod"]
edition = "2018"

# See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html

[dependencies]
rand = "0.7.3"
```

و سپس Cargo بقیه کارها را برای شما انجام خواهد داد. حالا می‌توانید شروع به نوشتن کدهایی مانند [این نمونه کد](https://docs.rs/rand/0.7.3/rand/) در مستندات `rand` کنید. برای دسترسی به مستندات، می‌توانید روی دکمه `docs` در [صفحه rand در crates.io](https://crates.io/crates/rand) کلیک کنید.

در مورد Cargo اگر از Playground استفاده می‌کنید: خوشبختانه، Playground در حال حاضر صد crate برتر را از قبل نصب کرده است. بنابراین شما هنوز نیازی به نوشتن در `Cargo.toml` ندارید. در مورد Playground می‌توانید تصور کنید که یک لیست طولانی مانند این با صد crate دارد:

```text
[dependencies]
rand = "0.7.3"
some_other_crate = "0.1.0"
another_nice_crate = "1.7"
```

پس برای استفاده از `rand` در Playground، فقط لازم است این کار را انجام دهید.

```rust
use rand; // This means the whole crate rand
          // On your computer you can't just write this;
          // you need to write in the Cargo.toml file first

fn main() {
    for _ in 0..5 {
        let random_u16 = rand::random::<u16>();
        print!("{} ", random_u16);
    }
}
```

هر بار یک شماره `u16` متفاوت چاپ می‌کند، مانند `42266 52873 56528 46927 6867`.


توابع اصلی در `rand` دو تابع `random` و `thread_rng` هستند(rng مخفف «random number generator» به معنای «تولید کننده اعداد تصادفی»). و در واقع اگر به `random` نگاه کنید، می‌گوید: «به سادگی یک میانبر برای `thread_rng().gen()` است». بنابراین در واقع فقط `thread_rng` است که تقریبا همه کارها را انجام می‌دهد.

در اینجا یک مثال ساده از اعداد 1 تا 10 آورده شده است. برای به دست آوردن آن‌ها، از `.gen_range()` بین 1 و 11 استفاده می‌کنیم.

```rust
use rand::{thread_rng, Rng}; // Or just use rand::*; if we are lazy

fn main() {
    let mut number_maker = thread_rng();
    for _ in 0..5 {
        print!("{} ", number_maker.gen_range(1, 11));
    }
}
```

این پنج عدد تصادفی را چاپ می‌کند. مثلا `7 2 4 8 6`.

با اعداد تصادفی می‌توانیم کارهای سرگرم کننده‌ای مانند ساختن شخصیت برای یک بازی انجام دهیم. برای ساختن آنها از `rand` و برخی چیزهای دیگر که یاد گرفته‌ایم استفاده خواهیم کرد. در این بازی شخصیت‌های ما دارای شش مشخصه هستند و شما از d6 برای آنها استفاده می‌کنید. d6 یک تاس است که وقتی آن را پرتاب می کنید 1، 2، 3، 4، 5 یا 6 را نشان می‌دهد. هر کاراکتر یک d6 را سه بار می‌چرخاند، بنابراین هر مشخصه بین 3 تا 18 است.

اما این روش گاهی اوقات ممکن است ناعادلانه باشد مثلا اگر شخصیت شما هر بار که تاس بریزد اعداد 1و2 را به دست بیاورد و مجموع اعدادی که برای آن مشخصه به دست می‌آورد عدد کوچکی مانند 3 یا 4 باشد. برای مثال اگر قدرت شما 3 باشد، نمی‌توانید چیزی را حمل کنید. یک راه‌حل برای این مشکل می‌تواند این باشد که از d6 چهار بار استفاده کنیم. ما تاس را چهار بار می‌ریزیم و کمترین عدد را دور می‌اندازیم. مثلا اگر 3، 3، 1، 6 بیایند، 3، 3، 6 = 12 را نگه خواهیم داشت. ما هر ۲ حالت را می‌نویسیم تا بازیکن امکان تصمیم‌گیری بیشتری داشته باشد.

حالا کد ساده خالق شخصیت‌مان را می‌نویسیم. ما یک struct به نام `Character` برای مشخصه‌های شخصیت ایجاد می‌کنیم، و `Display` را هم برای آن پیاده‌سازی می‌کنیم تا آن‌طور که می‌خواهیم چاپ شود.

```rust
use rand::{thread_rng, Rng}; // Or just use rand::*; if we are lazy
use std::fmt; // Going to impl Display for our character


struct Character {
    strength: u8,
    dexterity: u8,    // This means "body quickness"
    constitution: u8, // This means "health"
    intelligence: u8,
    wisdom: u8,
    charisma: u8, // This means "popularity with people"
}

fn three_die_six() -> u8 { // A "die" is the thing you throw to get the number
    let mut generator = thread_rng(); // Create our random number generator
    let mut stat = 0; // This is the total
    for _ in 0..3 {
        stat += generator.gen_range(1..=6); // Add each time
    }
    stat // Return the total
}

fn four_die_six() -> u8 {
    let mut generator = thread_rng();
    let mut results = vec![]; // First put the numbers in a vec
    for _ in 0..4 {
        results.push(generator.gen_range(1..=6));
    }
    results.sort(); // Now a result like [4, 3, 2, 6] becomes [2, 3, 4, 6]
    results.remove(0); // Now it would be [3, 4, 6]
    results.iter().sum() // Return this result
}

enum Dice {
    Three,
    Four
}

impl Character {
    fn new(dice: Dice) -> Self { // true for three dice, false for four
        match dice {
            Dice::Three => Self {
                strength: three_die_six(),
                dexterity: three_die_six(),
                constitution: three_die_six(),
                intelligence: three_die_six(),
                wisdom: three_die_six(),
                charisma: three_die_six(),
            },
            Dice::Four => Self {
                strength: four_die_six(),
                dexterity: four_die_six(),
                constitution: four_die_six(),
                intelligence: four_die_six(),
                wisdom: four_die_six(),
                charisma: four_die_six(),
            },
        }
    }
    fn display(&self) { // We can do this because we implemented Display below
        println!("{}", self);
        println!();
    }
}

impl fmt::Display for Character { // Just follow the code for in https://doc.rust-lang.org/std/fmt/trait.Display.html and change it a bit
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(
            f,
            "Your character has these stats:
strength: {}
dexterity: {}
constitution: {}
intelligence: {}
wisdom: {}
charisma: {}",
            self.strength,
            self.dexterity,
            self.constitution,
            self.intelligence,
            self.wisdom,
            self.charisma
        )
    }
}



fn main() {
    let weak_billy = Character::new(Dice::Three);
    let strong_billy = Character::new(Dice::Four);
    weak_billy.display();
    strong_billy.display();
}
```

چیزی شبیه به این را چاپ خواهد کرد:

```rust
Your character has these stats:
strength: 9
dexterity: 15
constitution: 15
intelligence: 8
wisdom: 11
charisma: 9

Your character has these stats:
strength: 9
dexterity: 13
constitution: 14
intelligence: 16
wisdom: 16
charisma: 10
```

شخصیت با چهار بار تاس ریختن معمولا در بیشتر موارد کمی بهتر است.


## rayon

‫`rayon` یک crate محبوب است که به شما امکان می دهد به کد Rust خود سرعت بیشتری بدهید. دلیل محبوبیت آن هم این است که بدون نیاز به چیزهایی مانند `thread::spawn` رشته‌های پردازش(thread) را ایجاد می‌کند. به عبارت دیگر، به دلیل موثر بودن در کنار آسان بودن نوشتن کد، محبوب است. مثلا:

- ‫`.iter()`, `.iter_mut()`, `into_iter()` در rayon به این صورت نوشته می شود:
- ‫`.par_iter()`, `.par_iter_mut()`, `par_into_iter()`. بنابراین شما فقط `par_` را اضافه می‌کنید و کد شما بسیار سریعتر می‌شود. (par مخفف «parallel» به معنای «موازی» است که به «پردازش موازی» اشاره می‌کند).

متدهای دیگر هم به همین صورت هستند: `.par_chars()` به جای `.chars()` و غیره.

در اینجا نمونه‌ای از یک کد ساده را می‌بینیم که باعث می‌شود کامپیوتر کارهای زیادی انجام دهد:

```rust
fn main() {
    let mut my_vec = vec![0; 200_000];
    my_vec.iter_mut().enumerate().for_each(|(index, number)| *number+=index+1);
    println!("{:?}", &my_vec[5000..5005]);
}
```

یک وکتور با 200,000 آیتم ایجاد می‌کند: هر کدام 0 است. سپس `.enumerate()` را فراخوانی می‌کند تا اندیس هر عدد را دریافت کند و 0 را به عدد اندیس تغییر می‌دهد. برای چاپ خیلی طولانی است، بنابراین ما فقط موارد 5000 تا 5004 را چاپ می کنیم. با وجود زیاد بودن اعداد در وکتور، این کد هنوز در Rust بسیار سریع اجرا می‌شود، اما اگر می‌خواهید می‌توانید با Rayon آن را سریع‌تر هم کنید. کد تقریبا یکسان خواهد بود:

```rust
use rayon::prelude::*; // Import rayon

fn main() {
    let mut my_vec = vec![0; 200_000];
    my_vec.par_iter_mut().enumerate().for_each(|(index, number)| *number+=index+1); // add par_ to iter_mut
    println!("{:?}", &my_vec[5000..5005]);
}
```

همین و نه چیزی بیشتر! `rayon` متدهای زیادی برای سفارشی کردن کاری که می‌خواهید انجام دهید دارد، اما در ساده‌ترین حالت استفاده از آن، فقط افزودن `par_` برای سریع‌تر کردن برنامه کافی است.

## serde

‫`serde` هم یک crate محبوب دیگر است که به شما امکان می‌دهد مقادیرتان را **به** و **از**  فرمت‌هایی مانند JSON، YAML و غیره تبدیل کنید. رایج‌ترین روش استفاده از آن ایجاد یک `struct` با دو خاصیت در بالای آن است. [مستندات serde](https://serde.rs/):

```rust
#[derive(Serialize, Deserialize, Debug)]
struct Point {
    x: i32,
    y: i32,
}
```

نسبت دادن خاصیت‌های `Serialize` و `Deserialize` به struct چیزی است که تبدیل را آسان می‌کند(نام `serde` نیز از همین‌جا می آید). اگر آنها را در struct خود دارید، می توانید فقط یک متد را فراخوانی کنید تا آن را به JSON یا هر چیز دیگری تبدیل کنید.

## regex

یکی دیگر از crateهای محبوب RegEx است. [regex](https://crates.io/crates/regex) به شما امکان می‌دهد با استفاده از [عبارات منظم](https://en.wikipedia.org/wiki/Regular_expression) در متن جستجو کنید. فرض کنید که متنی طولانی دارید که کلمه‌ی رنگ در آن به شکل‌های مختلف تکرار شده و می‌خواهید همه آن‌ها را پیدا کرده و حرف `c` کوچک را به `C` بزرگ تغییر دهید. یک راه این است که تک‌تک دنبال تمام آن‌ها بگردید یا می‌توانید از regex استفاده کنید و تمام مواردی مانند `colour`, `color`, `colours` و `colors` را از طریق یک جستجوی منطبق با الگوها پیدا کنید.

```regex
/c(ol(:?ors|our|or|ours))/
```
عبارات منظم(`Regular expressions`) زبان دیگری هستند که اگر می‌خواهید از آنها استفاده کنید باید جداگانه آن‌را یاد بگیرید.

## chrono

‫[chrono](https://crates.io/crates/chrono) در واقع crate اصلی برای افرادی است که برای کار کردن با «زمان» نیاز به عملکردهای بیشتری دارند. البته در ادامه به کتابخانه استاندارد نگاه خواهیم کرد که توابعی برای کار با «زمان» دارد، اما اگر به چیزهای بیشتری نیاز دارید، این crate خوبی برای شماست.


