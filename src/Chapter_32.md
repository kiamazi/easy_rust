# trait (ویژگی)

ما قبلا ویژگی‌ها را دیده‌ایم: `Debug`, `Copy` و `Clone`. این‌ها همگی یک ویژگی هستند. برای دادن یک ویژگی به یک تایپ، باید آن را پیاده‌سازی کنید. از آنجا که بعضی از ویژگی‌ها مانند سه ویژگی قبلی که نام بردیم، بسیار مورد استفاده هستند، برای بسیاری از تایپ‌ها، آن‌ها از قبل پیاده‌سازی شده‌اند. وقتی `#[derive(Debug)]` را می‌نویسید این اتفاق می‌افتد: شما به‌طور خودکار `Debug` را پیاده‌سازی می‌کنید.

```rust
#[derive(Debug)]
struct MyStruct {
    number: usize,
}

fn main() {}
```

اما کار برای traitهای دیگر دشوارتر است،  باید آنها را خودمان با `impl` پیاده‌سازی کنیم. برای مثال، `Add` (که در `std::ops::Add` یافت می‌شود) برای اضافه کردن دو چیز استفاده می‌شود. اما Rust دقیقا نمی‌داند که چگونه می‌خواهید چیزها را به هم اضافه کنید، بنابراین باید این را خودتان به او بگویید.

```rust
struct ThingsToAdd {
    first_thing: u32,
    second_thing: f32,
}

fn main() {}
```

ما می‌توانیم `first_thing` را به `second_thing` اضافه کنیم، اما باید اطلاعات بیشتری ارایه کنیم. شاید ما پاسخ را به صورت یک عدد اعشاری `f32` بخواهیم، چیزی شبیه به این:

```rust
// 🚧
let result = self.second_thing + self.first_thing as f32
```

یا شاید یک عدد صحیح `u32` بخواهیم، مانند این:

```rust
// 🚧
let result = self.second_thing as u32 + self.first_thing
```

یا شاید بخواهیم `self.first_thing` را به شکل یک رشته در کنار `self.second_thing` قرار دهیم و بگوییم که اگر 55 را به 33.4 اضافه کنیم، انتظار 5533.4 را داریم و نه 88.4.

پس بیایید ابتدا نحوه ایجاد یک ویژگی را بررسی کنیم. نکته مهمی که باید در مورد `trait` به خاطر بسپارید این است که آنها در مورد نحوه رفتار هستند. برای ایجاد یک ویژگی، `trait` را بنویسید و سپس توابع را برای آن ایجاد کنید.

```rust
struct Animal { // A simple struct - an Animal only has a name
    name: String,
}

trait Dog { // The dog trait gives some functionality
    fn bark(&self) { // It can bark
        println!("Woof woof!");
    }
    fn run(&self) { // and it can run
        println!("The dog is running!");
    }
}

impl Dog for Animal {} // Now Animal has the trait Dog

fn main() {
    let rover = Animal {
        name: "Rover".to_string(),
    };

    rover.bark(); // Now Animal can use bark()
    rover.run();  // and it can use run()
}
```

این کد مشکلی ندارد، اما `rover` که سگ نیست، پس احتمالا ما نمی‌خواهیم با اجرای متد `run` عبارت «The **dog** is running» چاپ شود. اما اگر بخواهید می‌توانید متدهایی که یک `trait` به شما می‌دهد را بازنویسی کنید، اما فراموش نکنید که ورودی و خروجی متد بازنویسی شده، باید اعلان(امضا) یکسانی با متد مرجع داشته باشند. این بدان معناست که باید همان چیزهایی را دریافت کند و برگرداند که متد مرجع(قبل از بازنویسی) می‌گرفت و برمی‌گرداند. برای مثال، می‌توانیم متد `.run()` را تغییر دهیم، اما باید از امضا پیروی کنیم. امضا می‌گوید:

```rust
// 🚧
trait Dog {
  //......
  fn run(&self) {
      println!("The dog is running!");
  }
  //......
```

اعلان ` fn run(&self) {` به این معنی است که تابع `run` یک `&self` را می‌گیرد و چیزی بر نمی‌گرداند. بنابراین شما نمی توانید در بازنویسی این کار را انجام دهید:

```rust
impl Dog for Animal {
   //......
  fn run(&self) -> i32 { // ⚠️
      5
  }
  //......
```

در اینجا Rust به ما خواهد گفت:

```text
   = note: expected fn pointer `fn(&Animal)`
              found fn pointer `fn(&Animal) -> i32`
```

اما ما می‌توانیم این کار را انجام دهیم:

```rust
struct Animal { // A simple struct - an Animal only has a name
    name: String,
}

trait Dog { // The dog trait gives some functionality
    fn bark(&self) { // It can bark
        println!("Woof woof!");
    }
    fn run(&self) { // and it can run
        println!("The dog is running!");
    }
}

impl Dog for Animal {
    fn run(&self) {
        println!("{} is running!", self.name);
    }
}

fn main() {
    let rover = Animal {
        name: "Rover".to_string(),
    };

    rover.bark(); // Now Animal can use bark()
    rover.run();  // and it can use run()
}
```

اکنون `Rover is running!` را چاپ می‌کند. دیگر کد ما مشکلی ندارد زیرا ما `()` را برمی گردانیم، یا همان «هیچ چیز»، و این دقیقا همان چیزی است که این ویژگی از همان اول می‌گفت.


وقتی در حال نوشتن یک trait هستید، اگر بخواهید می‌توانید فقط امضای یک تابع را بنویسید. اما اگر این کار را انجام دهید، تابع هنگام پیاده‌سازی باید نوشته شود. بیایید آن را امتحان کنیم. اکنون `bark()` و `run()` را تغییر می‌دهیم تا فقط وجود آن‌ها را از قبل اعلام کرده باشیم `fn bark(&self);` و `fn run(&self);`. این یک تابع کامل نیست، بنابراین هنگام پیاده‌سازی باید آن را بنویسید.

```rust
struct Animal {
    name: String,
}

trait Dog {
    fn bark(&self); // bark() says it needs a &self and returns nothing
    fn run(&self); // run() says it needs a &self and returns nothing.
                   // So now we have to write them ourselves.
}

impl Dog for Animal {
    fn bark(&self) {
        println!("{}, stop barking!!", self.name);
    }
    fn run(&self) {
        println!("{} is running!", self.name);
    }
}

fn main() {
    let rover = Animal {
        name: "Rover".to_string(),
    };

    rover.bark();
    rover.run();
}
```

بنابراین وقتی یک trait را ایجاد می‌کنید، باید به این فکر کنید که: «کدام توابع را باید از همان ابتدا بنویسم؟ و کدام توابع هنگام پیاده‌سازی مجدد باید نوشته شوند؟» اگر فکر می‌کنید باید هر بار از تابع به‌صورت یکسانی استفاده شود، تابع را از همان ابتدا بنویسید. اما اگر فکر می‌کنید هر بار به‌طور متفاوتی از آن استفاده خواهد شد، فقط امضای تابع را بنویسید.

## پیاده‌سازی Display
بیایید ویژگی Display را برای struct خود پیاده سازی کنیم. ابتدا یک struct ساده می‌سازیم:

```rust
struct Cat {
    name: String,
    age: u8,
}

fn main() {
    let mr_mantle = Cat {
        name: "Reggie Mantle".to_string(),
        age: 4,
    };
}
```

حالا می خواهیم `mr_mantle` را چاپ کنیم. تخصیص دادن Debug آسان است:

```rust
#[derive(Debug)]
struct Cat {
    name: String,
    age: u8,
}

fn main() {
    let mr_mantle = Cat {
        name: "Reggie Mantle".to_string(),
        age: 4,
    };

    println!("Mr. Mantle is a {:?}", mr_mantle);
}
```

اما چاپ Debug زیباترین راه برای نمایش خروجی نیست:

```text
Mr. Mantle is a Cat { name: "Reggie Mantle", age: 4 }
```

بنابراین اگر می‌خواهیم خروجی بهتری داشته باشیم، باید `Display` را برای `Cat` پیاده‌سازی کنیم. در [https://doc.rust-lang.org/std/fmt/trait.Display.html](https://doc.rust-lang.org/std/fmt/trait.Display.html) می توانیم اطلاعات مربوط به Display و یک مثال را ببینیم. می‌گوید:

```rust
use std::fmt;

struct Position {
    longitude: f32,
    latitude: f32,
}

impl fmt::Display for Position {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "({}, {})", self.longitude, self.latitude)
    }
}

fn main() {}
```

در مورد برخی از بخش‌های این کد هنوز حرفی نزده‌ایم و آن‌ها را هنوز نمی‌فهمیم، مانند `<'_>` و آنچه `f` انجام می‌دهد(نگران نباشید، در بخش‌های بعدی در مورد آن‌ها هم یاد خواهیم گرفت). اما ما sturct را می‌شناسیم و  `Position` را متوجه می‌شویم: این فقط دو `f32` است. همچنین می‌دانیم که ` self.longitude`(طول) و `self.latitude`(عرض) فیلدهای sturct هستند. بیایید به کد خودمان بازگردیم، بنابر چیزی که از مثال دیدیم شاید بتوانیم از کد این مثال برای struct خود با `self.name` و `self.age` استفاده کنیم. همچنین، `write!` هم بسیار شبیه `println!` است، بنابراین بسیار آشنا است. پس این را می‌نویسیم:

```rust
use std::fmt;

struct Cat {
    name: String,
    age: u8,
}

impl fmt::Display for Cat {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} is a cat who is {} years old.", self.name, self.age)
    }
}

fn main() {}
```

عالی شد، بیایید تابع `fn main()` را هم اضافه کنیم. حالا کد ما به شکل زیر است:

```rust
use std::fmt;

struct Cat {
    name: String,
    age: u8,
}

impl fmt::Display for Cat {
  fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
      write!(f, "{} is a cat who is {} years old.", self.name, self.age)
  }
}

fn main() {
    let mr_mantle = Cat {
        name: "Reggie Mantle".to_string(),
        age: 4,
    };

    println!("{}", mr_mantle);
}
```

موفق شدیم! اکنون وقتی از `{}` برای چاپ استفاده می‌کنیم، این خروجی را می‌گیریم که خیلی بهتر از قبلی به نظر می‌رسد:

```text
Reggie Mantle is a cat who is 4 years old.
```


به هر حال، اگر `Display` را پیاده سازی کنید، sturct شما متد `ToString` را هم به صورت رایگان دریافت خواهد کرد. دلیلش این است که شما از ماکرو `format!` برای تابع `.fmt()` استفاده می‌کنید، که به شما امکان می‌دهد یک `String` با `.to_string()` بسازید. بنابراین می‌توانیم کاری شبیه به این انجام دهیم که در آن `reggie_mantle` را به تابعی که `رشته` یا هر چیز دیگری می‌خواهد، ارسال کنیم.

```rust
use std::fmt;
struct Cat {
    name: String,
    age: u8,
}

impl fmt::Display for Cat {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{} is a cat who is {} years old.", self.name, self.age)
    }
}

fn print_cats(pet: String) {
    println!("{}", pet);
}

fn main() {
    let mr_mantle = Cat {
        name: "Reggie Mantle".to_string(),
        age: 4,
    };

    print_cats(mr_mantle.to_string()); // Turn him into a String here
    println!("Mr. Mantle's String is {} letters long.", mr_mantle.to_string().chars().count()); // Turn him into chars and count them
}
```

این خروجی چاپ را چاپ می‌کند:

```text
Reggie Mantle is a cat who is 4 years old.
Mr. Mantle's String is 42 letters long.
```



## تعیین رفتار تایپ با کمک traitها
چیزی که در مورد traitها باید به خاطر داشت این است که آنها در مورد رفتار چیزی هستند. `struct` شما چگونه عمل می‌کند؟ چه کاری می‌تواند انجام دهد؟ trait پاسخی برای همین سوال‌هاست. اگر به برخی از traitهایی که تاکنون دیده‌ایم فکر کنید، می‌بینید همه آن‌ها در مورد رفتار هستند: `Copy` کاری است که یک تایپ می‌تواند انجام دهد. `Display` نیز کار دیگری است که یک تایپ می‌تواند انجام دهد. `ToString` یک ویژگی دیگر است، و همچنین کاری است که یک تایپ می تواند انجام دهد: می تواند به یک `String` تبدیل شود. در ویژگی `Dog` که قبلا با هم ساختیم، کلمه *Dog* به معنای کاری نیست که می‌تواند انجام دهید، به این معنی است که متدهایی را ارایه می‌دهد که به Dog توانایی انجام کارهایی را می‌دهد. می‌توانید آن را برای `struct Poodle` یا `struct Beagle` پیاده‌سازی کنید و همه آنها متدهای `Dog` را دریافت می‌کنند.

بیایید به مثال دیگری نگاه کنیم که حتی بیشتر به رفتار فقط مرتبط است. ما یک بازی فانتزی با چند شخصیت ساده را تصور خواهیم کرد. یکی `Monster`(هیولا)، دو تای دیگر `Wizard`(جادوگر) و `Ranger`(تکاور). `Monster` فقط `health`(سلامت) دارد، و ما می توانیم به آن حمله کنیم، دو نفر دیگر هنوز چیزی ندارند. اما ما دو `trait`(توانایی) برای آن‌ها در نظر میگیریم، یکی `FightClose` نام دارد و به شما امکان می‌دهد از نزدیک مبارزه کنید. دیگری `FightFromDistance` است و به شما امکان می‌دهد از راه دور بجنگید. فقط `Ranger` می تواند از `FightFromDistance` استفاده کند. کد ما تا اینجا این شکلی به نظر می‌رسد:

```rust
struct Monster {
    health: i32,
}

struct Wizard {}
struct Ranger {}

trait FightClose {
    fn attack_with_sword(&self, opponent: &mut Monster) {
        opponent.health -= 10;
        println!(
            "You attack with your sword. Your opponent now has {} health left.",
            opponent.health
        );
    }
    fn attack_with_hand(&self, opponent: &mut Monster) {
        opponent.health -= 2;
        println!(
            "You attack with your hand. Your opponent now has {} health left.",
            opponent.health
        );
    }
}
impl FightClose for Wizard {}
impl FightClose for Ranger {}

trait FightFromDistance {
    fn attack_with_bow(&self, opponent: &mut Monster, distance: u32) {
        if distance < 10 {
            opponent.health -= 10;
            println!(
                "You attack with your bow. Your opponent now has {} health left.",
                opponent.health
            );
        }
    }
    fn attack_with_rock(&self, opponent: &mut Monster, distance: u32) {
        if distance < 3 {
            opponent.health -= 4;
        }
        println!(
            "You attack with your rock. Your opponent now has {} health left.",
            opponent.health
        );
    }
}
impl FightFromDistance for Ranger {}

fn main() {
    let radagast = Wizard {};
    let aragorn = Ranger {};

    let mut uruk_hai = Monster { health: 40 };

    radagast.attack_with_sword(&mut uruk_hai);
    aragorn.attack_with_bow(&mut uruk_hai, 8);
}
```

خروجی:

```text
You attack with your sword. Your opponent now has 30 health left.
You attack with your bow. Your opponent now has 20 health left.
```

در واقع Rust همیشه `self` را به شکل اتوماتیک به عنوان اولین ورودی به متدهای یک trait ارسال می‌کند، اما در حال حاضر نمی‌توانیم کار زیادی با آن انجام دهیم. دلیلش این است که Rust نمی‌داند trait در آینده برای چه تایپ‌هایی پیاده سازی خواهد شد و آن تایپ چطور از آن استفاده خواهد کرد. این می تواند یک `Wizard` باشد، می تواند یک `Ranger` باشد، می‌تواند یک struct جدید به نام `Toefocfgetobjtnode` یا هر چیز دیگری باشد. برای اینکه به `self` کمی عملکرد بدهیم، می‌توانیم ویژگی‌های لازم را به `trait` اضافه کنیم. برای مثال اگر بخواهیم با `{:?}` آن‌را چاپ کنیم، به `Debug` نیاز داریم. فقط با نوشتن آن بعد از `:` (یک دونقطه) می توانید آن را به trait اضافه کنید. بیایید به جادوگر و تکاور خود هم `health`(سلامتی) بدهیم و به آن‌ها اجازه دهیم با ویژگی `Debug` هم چاپ شوند. حالا کد ما به شکل زیر است:


```rust
struct Monster {
    health: i32,
}

#[derive(Debug)] // Now Wizard has Debug
struct Wizard {
    health: i32, // Now Wizard has health
}
#[derive(Debug)] // So does Ranger
struct Ranger {
    health: i32, // So does Ranger
}

trait FightClose: std::fmt::Debug { // Now a type needs Debug to use FightClose
    fn attack_with_sword(&self, opponent: &mut Monster) {
        opponent.health -= 10;
        println!(
            "You attack with your sword. Your opponent now has {} health left. You are now at: {:?}", // We can now print self with {:?} because we have Debug
            opponent.health, &self
        );
    }
    fn attack_with_hand(&self, opponent: &mut Monster) {
        opponent.health -= 2;
        println!(
            "You attack with your hand. Your opponent now has {} health left.  You are now at: {:?}",
            opponent.health, &self
        );
    }
}
impl FightClose for Wizard {}
impl FightClose for Ranger {}

trait FightFromDistance: std::fmt::Debug { // We could also do trait FightFromDistance: FightClose because FightClose needs Debug
    fn attack_with_bow(&self, opponent: &mut Monster, distance: u32) {
        if distance < 10 {
            opponent.health -= 10;
            println!(
                "You attack with your bow. Your opponent now has {} health left.  You are now at: {:?}",
                opponent.health, self
            );
        }
    }
    fn attack_with_rock(&self, opponent: &mut Monster, distance: u32) {
        if distance < 3 {
            opponent.health -= 4;
        }
        println!(
            "You attack with your rock. Your opponent now has {} health left.  You are now at: {:?}",
            opponent.health, self
        );
    }
}
impl FightFromDistance for Ranger {}

fn main() {
    let radagast = Wizard { health: 60 };
    let aragorn = Ranger { health: 80 };

    let mut uruk_hai = Monster { health: 40 };

    radagast.attack_with_sword(&mut uruk_hai);
    aragorn.attack_with_bow(&mut uruk_hai, 8);
}
```

خروجی حالا این شکلی خواهد بود:

```text
You attack with your sword. Your opponent now has 30 health left. You are now at: Wizard { health: 60 }
You attack with your bow. Your opponent now has 20 health left.  You are now at: Ranger { health: 80 }
```

در یک بازی واقعی شاید بهتر باشد این کد برای عملکرد بهتر، بخش‌های بیشتری داشته باشد و قسمت‌هایی از آن بسته به نوع تایپ بازنویسی شود، این پیام `You are now at: Wizard { health: 60 }` خیلی جالب به نظر نمی‌رسد و شاید حتی کمی خنده‌دار باشد. به همین دلیل است که متدهای درون traitها معمولا ساده هستند، زیرا شما نمی‌دانید که برای چه تایپی قرار است از آن استفاده کنید. برای مثال نمی‌توانید چیزهایی مانند `self.0 += 10` را بنویسید. اما این مثال نشان می‌دهد که می‌توانیم از trait های دیگری در درون trait که در حال نوشتن آن هستیم استفاده کنیم. و وقتی این کار را انجام می‌دهیم، متدهایی را به دست می‌آوریم که می‌توانیم از آن‌ها استفاده کنیم.


## اعمال محدودیت با کمک trait
یکی دیگر از راه‌های استفاده از یک trait، استفاده از `trait bounds`(محدودیت‌های ویژگی) است. به معنای «محدودیت‌های اعمال شده توسط یک ویژگی». نوشتن trait محدود کننده آسان است زیرا این trait در واقع به هیچ متد یا هیچ چیز دیگری نیاز ندارد. بیایید کد خود را با چیزی مشابه اما متفاوت بازنویسی کنیم. این بار trait ما هیچ متدی ندارد، اما توابع دیگری داریم که استفاده از آنها نیاز به پیاده شدن یک trait برای تایپ ورودی دارد.

```rust
use std::fmt::Debug;  // So we don't have to write std::fmt::Debug every time now

struct Monster {
    health: i32,
}

#[derive(Debug)]
struct Wizard {
    health: i32,
}
#[derive(Debug)]
struct Ranger {
    health: i32,
}

trait Magic{} // No methods for any of these traits. They are just trait bounds
trait FightClose {}
trait FightFromDistance {}

impl FightClose for Ranger{} // Each type gets FightClose,
impl FightClose for Wizard {}
impl FightFromDistance for Ranger{} // but only Ranger gets FightFromDistance
impl Magic for Wizard{}  // and only Wizard gets Magic

fn attack_with_bow<T: FightFromDistance + Debug>(character: &T, opponent: &mut Monster, distance: u32) {
    if distance < 10 {
        opponent.health -= 10;
        println!(
            "You attack with your bow. Your opponent now has {} health left.  You are now at: {:?}",
            opponent.health, character
        );
    }
}

fn attack_with_sword<T: FightClose + Debug>(character: &T, opponent: &mut Monster) {
    opponent.health -= 10;
    println!(
        "You attack with your sword. Your opponent now has {} health left. You are now at: {:?}",
        opponent.health, character
    );
}

fn fireball<T: Magic + Debug>(character: &T, opponent: &mut Monster, distance: u32) {
    if distance < 15 {
        opponent.health -= 20;
        println!("You raise your hands and cast a fireball! Your opponent now has {} health left. You are now at: {:?}",
    opponent.health, character);
    }
}

fn main() {
    let radagast = Wizard { health: 60 };
    let aragorn = Ranger { health: 80 };

    let mut uruk_hai = Monster { health: 40 };

    attack_with_sword(&radagast, &mut uruk_hai);
    attack_with_bow(&aragorn, &mut uruk_hai, 8);
    fireball(&radagast, &mut uruk_hai, 8);
}
```

باید چیزی تقریبا شبیه به این چاپ بشود:

```text
You attack with your sword. Your opponent now has 30 health left. You are now at: Wizard { health: 60 }
You attack with your bow. Your opponent now has 20 health left.  You are now at: Ranger { health: 80 }
You raise your hands and cast a fireball! Your opponent now has 0 health left. You are now at: Wizard { health: 60 }
```

بنابراین می‌توانید ببینید که هنگام استفاده از traitها، راه‌های زیادی برای انجام یک کار وجود دارد. همه چیز به این بستگی دارد که چه چیزی برای برنامه‌ای که می‌نویسید بهتر است.

حال بیایید به نحوه پیاده‌سازی برخی از traitهای اصلی که در Rust استفاده می‌کنید نگاهی بیاندازیم.

## ویژگی From

‫*From* یک ویژگی بسیار راحت برای استفاده است، و شما این را می‌دانید زیرا قبلا آن را بسیار دیده‌اید. با *From* می‌توانید یک `String` از یک `&str` بسازید، یا تایپ‌های مختلف دیگری از بسیاری از تایپ‌های دیگر. به عنوان مثال، `Vec` از *From* برای ساخته شدن از موارد زیر استفاده می‌کند:

```text
From<&'_ [T]>
From<&'_ mut [T]>
From<&'_ str>
From<&'a Vec<T>>
From<[T; N]>
From<BinaryHeap<T>>
From<Box<[T]>>
From<CString>
From<Cow<'a, [T]>>
From<String>
From<Vec<NonZeroU8>>
From<Vec<T>>
From<VecDeque<T>>
```

این‌جا تعداد زیادی `Vec::from()` داریم که هنوز آن‌ها را امتحان نکرده‌ایم. بیایید چند تا وکتور با آن‌ها بسازیم و ببینیم چه می‌شود.

```rust
use std::fmt::Display; // We will make a generic function to print them so we want Display

fn print_vec<T: Display>(input: &Vec<T>) { // Take any Vec<T> if type T has Display
    for item in input {
        print!("{} ", item);
    }
    println!();
}

fn main() {

    let array_vec = Vec::from([8, 9, 10]); // Try from an array
    print_vec(&array_vec);

    let str_vec = Vec::from("What kind of vec will I be?"); // An array from a &str? This will be interesting
    print_vec(&str_vec);

    let string_vec = Vec::from("What kind of vec will a String be?".to_string()); // Also from a String
    print_vec(&string_vec);
}
```

اعداد زیر را چاپ می‌کند:

```text
8 9 10
87 104 97 116 32 107 105 110 100 32 111 102 32 118 101 99 32 119 105 108 108 32 73 32 98 101 63
87 104 97 116 32 107 105 110 100 32 111 102 32 118 101 99 32 119 105 108 108 32 97 32 83 116 114 105 110 103 32 98 101 63
```

اگر به تایپ نگاه کنید، وکتور دوم و سوم `Vec<u8>` است که به معنی بایت‌های `&str` و `String` است. همانطور که می‌ببینید `From` بسیار انعطاف پذیر است و موارد استفاده زیادی دارد. بیایید آن را با تایپ‌های خودمان امتحان کنیم.

ما دو struct می‌سازیم و سپس `From` را برای یکی از آنها پیاده‌سازی می‌کنیم. یک struct با نام `City` و دیگری `Country` خواهد بود. این کاری است که می‌خواهیم بتوانیم در نهایت انجام دهیم:

`let country_name = Country::from(vector_of_cities)`

کدی شبیه به این خواهیم داشت:

```rust
#[derive(Debug)] // So we can print City
struct City {
    name: String,
    population: u32,
}

impl City {
    fn new(name: &str, population: u32) -> Self { // just a new function
        Self {
            name: name.to_string(),
            population,
        }
    }
}
#[derive(Debug)] // Country also needs to be printed
struct Country {
    cities: Vec<City>, // Our cities go in here
}

impl From<Vec<City>> for Country { // Note: we don't have to write From<City>, we can also do
                                   // From<Vec<City>>. So we can also implement on a type that
                                   // we didn't create
    fn from(cities: Vec<City>) -> Self {
        Self { cities }
    }
}

impl Country {
    fn print_cities(&self) { // function to print the cities in Country
        for city in &self.cities {
            // & because Vec<City> isn't Copy
            println!("{:?} has a population of {:?}.", city.name, city.population);
        }
    }
}

fn main() {
    let helsinki = City::new("Helsinki", 631_695);
    let turku = City::new("Turku", 186_756);

    let finland_cities = vec![helsinki, turku]; // This is the Vec<City>
    let finland = Country::from(finland_cities); // So now we can use From

    finland.print_cities();
}
```

این را چاپ می‌کند:

```text
"Helsinki" has a population of 631695.
"Turku" has a population of 186756.
```

می‌توانید ببینید که `From` از تایپ‌هایی که شما ایجاد نکرده‌اید مانند `Vec`یا `i32` و غیره به راحتی قابل پیاده‌سازی است. در اینجا یک مثال دیگر را می‌بینیم که در آن یک وکتور ایجاد می‌کنیم که دارای دو وکتور است. وکتور اول دارای اعداد زوج و وکتور دوم دارای اعداد فرد است. با `From` می‌توانید یک وکتور `i32` به آن بدهید و آن را به یک `Vec<Vec<i32>>` تبدیل می‌کند: وکتوری که وکتورهایی از `i32` را در خود جای می‌دهد.

```rust
use std::convert::From;

struct EvenOddVec(Vec<Vec<i32>>);

impl From<Vec<i32>> for EvenOddVec {
    fn from(input: Vec<i32>) -> Self {
        let mut even_odd_vec: Vec<Vec<i32>> = vec![vec![], vec![]]; // A vec with two empty vecs inside
                                                                    // This is the return value but first we must fill it
        for item in input {
            if item % 2 == 0 {
                even_odd_vec[0].push(item);
            } else {
                even_odd_vec[1].push(item);
            }
        }
        Self(even_odd_vec) // Now it is done so we return it as Self (Self = EvenOddVec)
    }
}

fn main() {
    let bunch_of_numbers = vec![8, 7, -1, 3, 222, 9787, -47, 77, 0, 55, 7, 8];
    let new_vec = EvenOddVec::from(bunch_of_numbers);

    println!("Even numbers: {:?}\nOdd numbers: {:?}", new_vec.0[0], new_vec.0[1]);
}
```

این را چاپ می‌کند:

```text
Even numbers: [8, 222, 0, 8]
Odd numbers: [7, -1, 3, 9787, -47, 77, 55, 7]
```

تایپی مانند `EvenOddVec` احتمالا به‌عنوان یک تایپ عمومی(جنریک) `T` بهتر باشد و کارایی بیشتری داشته باشد، چون می‌توانیم از تایپ‌های عددی متفاوتی در آن استفاده کنیم. اگر دوست داشتید برای تمرین، سعی کنید مثال را عمومی کنید.

## گرفتن یک String و یک `&str` در یک تابع

گاهی اوقات شما تابعی را می‌خواهید که بتواند هم `String` و هم `&str` را بگیرد. شما می‌توانید این کار را با جنریک و ویژگی `AsRef` انجام دهید. `AsRef` برای refrence دادن از یک تایپ به تایپ دیگر استفاده می شود. اگر به مستندات `String` نگاه کنید، می‌بینید که `AsRef` برای بسیاری از تایپ‌ها دارد:

[https://doc.rust-lang.org/std/string/struct.String.html](https://doc.rust-lang.org/std/string/struct.String.html)

بیایید به چندتا از آن‌ها نگاه کنیم.

`AsRef<str>`:

```rust
// 🚧
impl AsRef<str> for String

fn as_ref(&self) -> &str
```

`AsRef<[u8]>`:

```rust
// 🚧
impl AsRef<[u8]> for String

fn as_ref(&self) -> &[u8]
```

`AsRef<OsStr>`:

```rust
// 🚧
impl AsRef<OsStr> for String

fn as_ref(&self) -> &OsStr
```

می‌ببینید که `&self` را می‌گیرد و به تایپ دیگری refrence می‌دهد. به این معنی است که اگر نوع T عمومی دارید، می توانید بگویید که این جنریک از نوعی باید باشد که به ویژگی `AsRef<str>` نیاز دارد. اگر این کار را انجام دهید، می‌تواند یک `&str` و یا یک `String` را همزمان به عنوان ورودی قبول کند.

بیایید با تابع جنریک(عمومی) شروع کنیم. البته این کد هنوز کار نمی‌کند:

```rust
fn print_it<T>(input: T) {
    println!("{}", input) // ⚠️
}

fn main() {
    print_it("Please print me");
}
```

کامپایلر Rust می‌گوید: `error[E0277]: T doesn't implement std::fmt::Display`. که به ما می‌گوید Display توسط T پیاده‌سازی نشده. بیایید کد را اصلاح کنیم:

```rust
use std::fmt::Display;

fn print_it<T: Display>(input: T) {
    println!("{}", input)
}

fn main() {
    print_it("Please print me");
}
```

اکنون کار می‌کند و `Please print me` را چاپ می‌کند. این خوب است، اما T هنوز می‌تواند چیزهای زیادی باشد. با مشخص کردن فقط `Display` به عنوان ویژگی مورد نیاز T می‌تواند `i8` یا `f32` یا هر چیز دیگری با ویژگی Display باشد. بنابراین `AsRef<str>` را هم اضافه می‌کنیم و اکنون T باید تایپی باشد که هر دو ویژگی `AsRef<str>` و `Display` برای آن پیاده‌سازی شده است.

```rust
use std::fmt::Display;

fn print_it<T: AsRef<str> + Display>(input: T) {
    println!("{}", input)
}

fn main() {
    print_it("Please print me");
    print_it("Also, please print me".to_string());
    // print_it(7); <- This will not print
}
```

اکنون تایپ‌هایی مانند `i8` را به عنوان ورودی نمی‌پذیرد.

فراموش نکنید که وقتی معرفی ویژگی‌های پیاده‌سازی شده طولانی شد می‌توانید از `where` برای نوشتن تابع استفاده کنید. اگر `Debug` را اضافه کنیم، تعریف تابع به این شکل می‌شود:
`fn print_it<T: AsRef<str> + Display + Debug>(input: T)`
که طولانی و احتمالا زشت است. بنابراین می‌توانیم آن را به این صورت بنویسیم:

```rust
use std::fmt::{Debug, Display}; // add Debug

fn print_it<T>(input: T) // Now this line is easy to read
where
    T: AsRef<str> + Debug + Display, // and these traits are easy to read
{
    println!("{}", input)
}

fn main() {
    print_it("Please print me");
    print_it("Also, please print me".to_string());
}
```


