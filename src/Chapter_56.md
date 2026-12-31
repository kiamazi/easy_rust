# ‫Default و الگوی سازنده(builder pattern)

می‌توانید ویژگی `Default` را برای دادن مقادیر پیش‌فرضی که فکر می‌کنید ممکن است زیاد استفاده شوند برای `struct` یا `enum`، پیاده‌سازی کنید. و کار الگوی سازنده این است که به کاربران اجازه دهد هر زمان که می‌خواهند به راحتی تغییراتی را در پیش‌فرض‌ها ایجاد کنند. ابتدا به `Default` نگاه می‌کنیم. در واقع، بیشتر تایپ‌های عمومی در Rust از قبل `Default` دارند. مقادیر پیش‌فرض آن‌ها نا آشنا نیستند: 0، "" (string خالی)، `false`، و غیره.

```rust
fn main() {
    let default_i8: i8 = Default::default();
    let default_str: String = Default::default();
    let default_bool: bool = Default::default();

    println!("'{}', '{}', '{}'", default_i8, default_str, default_bool);
}
```

این را چاپ خواهد کرد: `'0', '', 'false'`.

بنابراین `Default` مانند تابع `new` است با این تفاوت که لازم نیست چیزی وارد کنید. ابتدا یک `struct` می‌سازیم که هنوز `Default` را پیاده‌سازی نمی‌کند. این struct یک تابع `new` دارد که از آن برای ساختن کاراکتری به نام Billy با مشخصه‌هایی که در ورودی از ما می‌گیرد استفاده می‌کنیم.

```rust
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
}

enum LifeState {
    Alive,
    Dead,
    NeverAlive,
    Uncertain
}

impl Character {
    fn new(name: String, age: u8, height: u32, weight: u32, alive: bool) -> Self {
        Self {
            name,
            age,
            height,
            weight,
            lifestate: if alive { LifeState::Alive } else { LifeState::Dead },
        }
    }
}

fn main() {
    let character_1 = Character::new("Billy".to_string(), 15, 170, 70, true);
}
```

اما شاید ما بخواهیم در دنیایمان بیشتر شخصیت‌هایی که Billy نام دارند، 15 ساله، قد 170، وزن 70 و زنده باشند. ما می‌توانیم `Default` را پیاده‌سازی کنیم تا بتوانیم `Character::default()` را بنویسیم. این کاری است که باید انجام دهیم:

```rust
#[derive(Debug)]
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
}

#[derive(Debug)]
enum LifeState {
    Alive,
    Dead,
    NeverAlive,
    Uncertain,
}

impl Character {
    fn new(name: String, age: u8, height: u32, weight: u32, alive: bool) -> Self {
        Self {
            name,
            age,
            height,
            weight,
            lifestate: if alive {
                LifeState::Alive
            } else {
                LifeState::Dead
            },
        }
    }
}

impl Default for Character {
    fn default() -> Self {
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
        }
    }
}

fn main() {
    let character_1 = Character::default();

    println!(
        "The character {:?} is {:?} years old.",
        character_1.name, character_1.age
    );
}
```

این را چاپ می‌کند: `The character "Billy" is 15 years old.` خیلی راحت!

حالا برویم سراغ الگوی سازنده. ما Billyهای زیادی خواهیم داشت، بنابراین پیش فرض را حفظ می‌کنیم. اما به هرحال این Billyها کمی متفاوت خواهند بود. الگوی سازنده به ما امکان می‌دهد تا متدهای بسیار کوچک را زنجیره‌ای کنیم تا هر بار یک مقدار را تغییر دهیم. در اینجا یکی از این روش ها برای `Character` را می‌نویسیم:

```rust
fn height(mut self, height: u32) -> Self {    // 🚧
    self.height = height;
    self
}
```

توجه داشته باشید که این یک `mut self` می‌خواهد. ما قبلا این را یک بار دیده بودیم. و دقت کنید یک ارجاع قابل تغییر(`&mut self`) نیست. مالکیت `Self` را می‌گیرد و با `mut` قابل تغییر خواهد بود، حتی اگر قبلا تغییرپذیر نبوده است. به این دلیل که `.height()` مالکیت کامل دارد و هیچ کس دیگری نمی‌تواند آن را لمس کند، بنابراین تغییرپذیر بودن آن بی‌خطر است. سپس `self.height` را تغییر می‌دهد و `Self` (که `Character` است) را برمی‌گرداند.

پس بیایید سه تا از این متدهای سازنده را داشته باشیم. آنها تقریبا یکسان هستند:

```rust
fn height(mut self, height: u32) -> Self {     // 🚧
    self.height = height;
    self
}

fn weight(mut self, weight: u32) -> Self {
    self.weight = weight;
    self
}

fn name(mut self, name: &str) -> Self {
    self.name = name.to_string();
    self
}
```

هر یک از آن ها یک متغیر را تغییر می‌دهد و `Self` را باز می‌گرداند: این همان کاری است که الگوی سازنده انجام می‌دهد. بنابراین اکنون می‌توانیم چیزی شبیه به این بنویسیم تا یک کاراکتر بسازیم: `let character_1 = Character::default().height(180).weight(60).name("Bobby");`. اگر در حال ساختن یک کتابخانه برای استفاده دیگران هستید، این کار می‌تواند کار را برای آنها آسان کند. برای کاربر نهایی آسان است زیرا تقریبا شبیه به انگلیسی طبیعی است:

> ‪Give me a default character but with height of 180, weight of 60, and name of Bobby.
>
> یک کاراکتر پیش فرض به من بدهید اما با قد 180، وزن 60 و با نام Bobby.

تا اینجا کد ما به این صورت است:

```rust
#[derive(Debug)]
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
}

#[derive(Debug)]
enum LifeState {
    Alive,
    Dead,
    NeverAlive,
    Uncertain,
}

impl Character {
    fn new(name: String, age: u8, height: u32, weight: u32, alive: bool) -> Self {
        Self {
            name,
            age,
            height,
            weight,
            lifestate: if alive {
                LifeState::Alive
            } else {
                LifeState::Dead
            },
        }
    }

    fn height(mut self, height: u32) -> Self {
        self.height = height;
        self
    }

    fn weight(mut self, weight: u32) -> Self {
        self.weight = weight;
        self
    }

    fn name(mut self, name: &str) -> Self {
        self.name = name.to_string();
        self
    }
}

impl Default for Character {
    fn default() -> Self {
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
        }
    }
}

fn main() {
    let character_1 = Character::default().height(180).weight(60).name("Bobby");

    println!("{:?}", character_1);
}
```

آخرین متد برای افزودن معمولا `.build()` نامیده می‌شود. این روش نوعی بررسی نهایی است. وقتی به کاربر متدی مانند `.height()` می‌دهید، می‌توانید مطمین شوید که او فقط یک `u32()` می‌تواند وارد کند، اما اگر 5000 را برای قد وارد کند چه؟ ممکن است در بازی‌ای که می‌سازید درست نباشد. ما از یک متد نهایی به نام `.build()` استفاده خواهیم کرد که یک `Result` را برمی‌گرداند. در داخل آن، بررسی می‌کنیم که ورودی کاربر درست است یا خیر، و اگر درست است، `Ok(Self)` را برمی‌گردانیم.

ابتدا متد `.new()` را تغییر می‌دهیم. ما دیگر نمی‌خواهیم کاربرها برای خلق هر نوع شخصیتی آزاد باشند. بنابراین ما مقادیر را از `impl Default` به `.new()` منتقل می‌کنیم. و اکنون `.new()` هیچ ورودی نمی‌گیرد.

```rust
    fn new() -> Self {    // 🚧
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
        }
    }
```

کاری که کردیم به این معناست که ما دیگر نیازی به `impl Default` نداریم، زیرا`.new()` همه مقادیر پیش‌فرض را دارد. بنابراین می‌توانیم `impl Default` را حذف کنیم.

حالا کد ما به شکل زیر است:

```rust
#[derive(Debug)]
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
}

#[derive(Debug)]
enum LifeState {
    Alive,
    Dead,
    NeverAlive,
    Uncertain,
}

impl Character {
    fn new() -> Self {
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
        }
    }

    fn height(mut self, height: u32) -> Self {
        self.height = height;
        self
    }

    fn weight(mut self, weight: u32) -> Self {
        self.weight = weight;
        self
    }

    fn name(mut self, name: &str) -> Self {
        self.name = name.to_string();
        self
    }
}

fn main() {
    let character_1 = Character::new().height(180).weight(60).name("Bobby");

    println!("{:?}", character_1);
}
```

همان نتیجه قبلی چاپ می‌شود: `Character { name: "Bobby", age: 15, height: 180, weight: 60, lifestate: Alive }`.

ما تقریبا آماده نوشتن متد `.build()` هستیم، اما یک مشکل وجود دارد: چگونه کاربر را مجبور به استفاده از آن کنیم؟ در حال حاضر یک کاربر می تواند `let x = Character::new().height(76767);` را بنویسد و یک `Character` بگیرد. راه‌های زیادی برای انجام این کار وجود دارد و شاید شما بتوانید راه‌های خود را تصور کنید. اما در حال حاضر ما مقدار `can_use: bool` را به `Character` اضافه می‌کنیم.

```rust
#[derive(Debug)]       // 🚧
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
    can_use: bool, // Set whether the user can use the character
}

\\ Cut other code

    fn new() -> Self {
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
            can_use: true, // .new() always gives a good character, so it's true
        }
    }
```

و برای متدهای دیگر مانند `.height()` ما `can_use` را روی `false` قرار می‌دهیم. فقط `.build()` دوباره آن را روی `true` تنظیم می‌کند، بنابراین اکنون کاربر باید با `.build()` بررسی نهایی را انجام دهد. ما مطمئن می‌شویم که `height` بالای 200 و وزن بالای 300 نباشد. همچنین در بازی ما یک کلمه ممنوعه به نام `smurf` وجود دارد که نمی‌خواهیم شخصیت‌ها از آن به هیچ شکلی در نام کاراکتر استفاده کنند.

متد `.build()` ما به شکل زیر است:

```rust
fn build(mut self) -> Result<Character, String> {      // 🚧
    if self.height < 200 && self.weight < 300 && !self.name.to_lowercase().contains("smurf") {
        self.can_use = true;
        Ok(self)
    } else {
        Err("Could not create character. Characters must have:
1) Height below 200
2) Weight below 300
3) A name that is not Smurf (that is a bad word)"
            .to_string())
    }
}
```

‫`!self.name.to_lowercase().contains("smurf")` اطمینان حاصل می‌کند که کاربر چیزی مانند "SMURF" یا "IamSmurf" یا هرچیز دیگری که smurf داشته باشد را به برای نام شخصیت انتخاب نمی‌کند. کل `String` را به حروف کوچک تبدیل می‌کند، و با `.contains()` به جای `==` بررسی می‌کند. و `!` جلوی عبارت به معنای `not`(نه) است.

اگر همه چیز درست باشد، `can_use` را روی `true` تنظیم می‌کنیم و کاراکتر ساخته شده را در داخل `Ok` به کاربر می‌دهیم.

اکنون که کد ما تمام شد، سه کاراکتر را ایجاد می‌کنیم که کار نمی‌کند و یک کاراکتر که کار می‌کند. کد نهایی به شکل زیر است:

```rust
#[derive(Debug)]
struct Character {
    name: String,
    age: u8,
    height: u32,
    weight: u32,
    lifestate: LifeState,
    can_use: bool, // Here is the new value
}

#[derive(Debug)]
enum LifeState {
    Alive,
    Dead,
    NeverAlive,
    Uncertain,
}

impl Character {
    fn new() -> Self {
        Self {
            name: "Billy".to_string(),
            age: 15,
            height: 170,
            weight: 70,
            lifestate: LifeState::Alive,
            can_use: true,  // .new() makes a fine character, so it is true
        }
    }

    fn height(mut self, height: u32) -> Self {
        self.height = height;
        self.can_use = false; // Now the user can't use the character
        self
    }

    fn weight(mut self, weight: u32) -> Self {
        self.weight = weight;
        self.can_use = false;
        self
    }

    fn name(mut self, name: &str) -> Self {
        self.name = name.to_string();
        self.can_use = false;
        self
    }

    fn build(mut self) -> Result<Character, String> {
        if self.height < 200 && self.weight < 300 && !self.name.to_lowercase().contains("smurf") {
            self.can_use = true;   // Everything is okay, so set to true
            Ok(self)               // and return the character
        } else {
            Err("Could not create character. Characters must have:
1) Height below 200
2) Weight below 300
3) A name that is not Smurf (that is a bad word)"
                .to_string())
        }
    }
}

fn main() {
    let character_with_smurf = Character::new().name("Lol I am Smurf!!").build(); // This one contains "smurf" - not okay
    let character_too_tall = Character::new().height(400).build(); // Too tall - not okay
    let character_too_heavy = Character::new().weight(500).build(); // Too heavy - not okay
    let okay_character = Character::new()
        .name("Billybrobby")
        .height(180)
        .weight(100)
        .build();   // This character is okay. Name is fine, height and weight are fine

    // Now they are not Character, they are Result<Character, String>. So let's put them in a Vec so we can see them:
    let character_vec = vec![character_with_smurf, character_too_tall, character_too_heavy, okay_character];

    for character in character_vec { // Now we will print the character if it's Ok, and print the error if it's Err
        match character {
            Ok(character_info) => println!("{:?}", character_info),
            Err(err_info) => println!("{}", err_info),
        }
        println!(); // Then add one more line
    }
}
```

این چاپ خواهد شد:

```text
Could not create character. Characters must have:
1) Height below 200
2) Weight below 300
3) A name that is not Smurf (that is a bad word)

Could not create character. Characters must have:
1) Height below 200
2) Weight below 300
3) A name that is not Smurf (that is a bad word)

Could not create character. Characters must have:
1) Height below 200
2) Weight below 300
3) A name that is not Smurf (that is a bad word)

Character { name: "Billybrobby", age: 15, height: 180, weight: 100, lifestate: Alive, can_use: true }
```


