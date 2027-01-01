# impl Trait

‫`Impl Trait` مشابه جنریک است. به یاد دارید که جنریک‌ها از یک تایپ T(یا هر نام دیگری) استفاده می‌کنند که پس از کامپایل شدن برنامه در مورد آن‌ها تصمیم گیری می‌شود. ابتدا به یک تایپ بنیادی نگاه کنیم:

```rust
fn gives_higher_i32(one: i32, two: i32) {
    let higher = if one > two { one } else { two };
    println!("{} is higher.", higher);
}

fn main() {
    gives_higher_i32(8, 10);
}
```

این کد چاپ می‌کند: `10 is higher.`.

اما این فقط `i32` را قبول می‌کند، حالا بیایید آن را عمومی(جنریک) کنیم. بیایید جزییات را بشماریم: ۱) می‌خواهیم یک مقایسه عددی انجام دهیم(آیا متغیر `one` از `two` بزرگ‌تر است؟) و ۲) همچنین می‌خواهیم با `{}` چاپ کنیم. بنابراین تایپ T ما باید تایپی باشد که دو ویژگی `PartialOrd` برای مقایسه‌پذیری و `Display` برای چاپ را از قبل داشته باشد..

```rust
use std::fmt::Display;

fn gives_higher_i32<T: PartialOrd + Display>(one: T, two: T) {
    let higher = if one > two { one } else { two };
    println!("{} is higher.", higher);
}

fn main() {
    gives_higher_i32(8, 10);
}
```

حالا بیایید به `impl Trait` نگاه کنیم که مشابه همین است. فقط به جای مشخص کردن تایپ `T` برای تابع، می‌توانیم `impl Trait` دلخواه را داخل پرانتز‌های تابع مشخص کنیم. حالا تابع ما فقط تایپی را قبول می‌کند که آن ویژگی‌ها را پیاده‌سازی کرده باشد. مانند این مثال:

```rust
fn prints_it(input: impl Into<String> + std::fmt::Display) { //‫ هر چیزی که بتواند به یک String تبدیل شود و ویژگی Dispay را داشته باشد را قبول می‌کند
    println!("You can print many things, including {}", input);
}

fn main() {
    let name = "Tuon";
    let string_name = String::from("Tuon");
    prints_it(name);
    prints_it(string_name);
}
```

بخش جالب‌تر این است که می‌توانیم `impl Trait` را برگردانیم، و این به ما امکان می‌دهد closureها را هم برگردانیم زیرا اعلان‌های تابع آنها trait هستند. می‌توانید این را در اعلان متدهایی که آنها را دارند مشاهده کنید. برای مثال، این امضای `.map()` است:

```rust
fn map<B, F>(self, f: F) -> Map<Self, F>     // 🚧
    where
        Self: Sized,
        F: FnMut(Self::Item) -> B,
    {
        Map::new(self, f)
    }
```

‫`fn map<B, F>(self, f: F)` به این معنی است که دو تایپ عمومی خواهیم داشت. `F` تابعی است که یک آیتم را از کانتینر اجرای `.map()` می‌گیرد و `B` نوع برگشتی آن تابع است. سپس بعد از `where`، محدودیت‌های ویژگی‌ها(`Trait Bound`) را می‌بینیم. (Trait Bound به معنای «باید این ویژگی را داشته باشد».) یکی `Sized` است و دیگری اعلان یک closure است که باید یک `FnMut` باشد، که `Self::Item` را به عنوان ورودی closure بگیرد، که همان تکرارکننده‌ای است که به آن می‌دهید. سپس `B` را برمی گرداند.

بنابراین ما می‌توانیم همین کار را برای بازگشت یک closure انجام دهیم. برای برگرداندن یک closure، از `impl` و سپس اعلان closure استفاده کنید. هنگامی که آن را برگردانید، می توانید از آن درست مانند یک تابع استفاده کنید. در اینجا یک مثال کوچک از یک تابع است که بسته به متنی که در آن قرار داده‌اید به شما یک closure می‌دهد. اگر «double» یا «triple» را در آن قرار دهید، آن را در 2 یا 3 ضرب می‌کند و در غیر این صورت همان عدد را به شما می‌دهد. از آنجا که این یک closure است، ما می‌توانیم هر کاری که بخواهیم انجام دهیم، بنابراین پیامی را نیز چاپ می‌کنیم.

```rust
fn returns_a_closure(input: &str) -> impl FnMut(i32) -> i32 {
    match input {
        "double" => |mut number| {
            number *= 2;
            println!("Doubling number. Now it is {}", number);
            number
        },
        "triple" => |mut number| {
            number *= 40;
            println!("Tripling number. Now it is {}", number);
            number
        },
        _ => |number| {
            println!("Sorry, it's the same: {}.", number);
            number
        },
    }
}

fn main() {
    let my_number = 10;

    // Make three closures
    let mut doubles = returns_a_closure("double");
    let mut triples = returns_a_closure("triple");
    let mut quadruples = returns_a_closure("quadruple");

    doubles(my_number);
    triples(my_number);
    quadruples(my_number);
}
```

حالا برویم سراغ یک مثال کمی طولانی‌تر. بیایید یک بازی را تصور کنیم که در آن شخصیت شما با هیولاهایی روبرو می‌شود که در شب قوی‌تر هستند. ما می‌توانیم یک فهرست به نام `TimeOfDay` برای پیگیری زمان ایجاد کنیم. شخصیت شما Simon نام دارد و دارای یک مقدار عددی به نام `character_fear` است که یک `f64` است و میزان ترس او را نشان خواهد داد. میزان ترس در شب بالا می‌رود و در روز پایین می‌آید. ما یک تابع `change_fear` خواهیم ساخت که ترس او را تغییر می‌دهد، اما کارهای دیگری مانند نوشتن پیام را نیز انجام می‌دهد. کد ما در نهایت می‌تواند شبیه این باشد:


```rust
enum TimeOfDay { // just a simple enum
    Dawn,
    Day,
    Sunset,
    Night,
}

fn change_fear(input: TimeOfDay) -> impl FnMut(f64) -> f64 { // The function takes a TimeOfDay. It returns a closure.
                                                             // We use impl FnMut(64) -> f64 to say that it needs to
                                                             // change the value, and also gives the same type back.
    use TimeOfDay::*; // So we only have to write Dawn, Day, Sunset, Night
                      // Instead of TimeOfDay::Dawn, TimeOfDay::Day, etc.
    match input {
        Dawn => |x| { // This is the variable character_fear that we give it later
            println!("The morning sun has vanquished the horrible night. You no longer feel afraid.");
            println!("Your fear is now {}", x * 0.5);
            x * 0.5
        },
        Day => |x| {
            println!("What a nice day. Maybe put your feet up and rest a bit.");
            println!("Your fear is now {}", x * 0.2);
            x * 0.2
        },
        Sunset => |x| {
            println!("The sun is almost down! This is no good.");
            println!("Your fear is now {}", x * 1.4);
            x * 1.4
        },
        Night => |x| {
            println!("What a horrible night to have a curse.");
            println!("Your fear is now {}", x * 5.0);
            x * 5.0
        },
    }
}

fn main() {
    use TimeOfDay::*;
    let mut character_fear = 10.0; // Start Simon with 10

    let mut daytime = change_fear(Day); // Make four closures here to call every time we want to change Simon's fear.
    let mut sunset = change_fear(Sunset);
    let mut night = change_fear(Night);
    let mut morning = change_fear(Dawn);

    character_fear = daytime(character_fear); // Call the closures on Simon's fear. They give a message and change the fear number.
                                              // In real life we would have a Character struct and use it as a method instead,
                                              // like this: character_fear.daytime()
    character_fear = sunset(character_fear);
    character_fear = night(character_fear);
    character_fear = morning(character_fear);
}
```

این را چاپ می‌کند:

```text
What a nice day. Maybe put your feet up and rest a bit.
Your fear is now 2
The sun is almost down! This is no good.
Your fear is now 2.8
What a horrible night to have a curse.
Your fear is now 14
The morning sun has vanquished the horrible night. You no longer feel afraid.
Your fear is now 7
```


