# نام‌های مستعار برای تایپ‌ها (Type aliases)


## تایپ مستعار
«تایپ مستعار» به معنای «دادن نام جدید به یک تایپ» است. ساختن یک تایپ مستعار بسیار آسان است. و معمولا زمانی از آنها استفاده می‌کنید که یک تایپ خیلی طولانی دارید و نمی‌خواهید هر بار آن را بنویسید. همچنین وقتی می‌خواهید به یک تایپ نام بهتری بدهید که به راحتی به خاطر سپرده شود. در اینجا دو نمونه از Type aliase آورده شده است.

در اینجا تایپی داریم که دشوار نیست، اما می‌خواهید خواندن و درک کردن کد را برای سایر افراد(یا برای خودتان) آسان‌تر کنید:

```rust
type CharacterVec = Vec<char>;

fn main() {}
```

و در اینجا یک تایپ داریم که خواندن آن بسیار دشوار است:

```rust
// this return type is extremely long
fn returns<'a>(input: &'a Vec<char>) -> std::iter::Take<std::iter::Skip<std::slice::Iter<'a, char>>> {
    input.iter().skip(4).take(5)
}

fn main() {}
```

اما می‌توانیم آن را به این صورت تغییر دهیم:

```rust
type SkipFourTakeFive<'a> = std::iter::Take<std::iter::Skip<std::slice::Iter<'a, char>>>;

fn returns<'a>(input: &'a Vec<char>) -> SkipFourTakeFive {
    input.iter().skip(4).take(5)
}

fn main() {}
```

و البته، می‌توانید از import کردن آیتم‌ها هم برای کوتاه‌تر کردن تایپ کمک بگیرید:

```rust
use std::iter::{Take, Skip};
use std::slice::Iter;

fn returns<'a>(input: &'a Vec<char>) -> Take<Skip<Iter<'a, char>>> {
    input.iter().skip(4).take(5)
}

fn main() {}
```

بنابراین، بسته به آنچه دوست دارید، می‌توانید تصمیم بگیرید که برای کد شما چه چیزی بهتر است.

توجه داشته باشید که این یک تایپ واقعی جدید نیست بلکه فقط یک نام برای استفاده به جای یک تایپ دیگر است. بنابراین وقتی در مثالی که حالا می‌بینیم `type File = String;` را بنویسید، کامپایلر فقط یک `String` را می‌بیند. پس `true` چاپ می شود:

```rust
type File = String;

fn main() {
    let my_file = File::from("I am file contents");
    let my_string = String::from("I am file contents");
    println!("{}", my_file == my_string);
}
```

## تایپ جدید
پس اگر یک تایپ واقعی جدید می خواهید چه؟

اگر تایپ‌فایل جدید می خواهید که کامپایلر آن را به عنوان `File` ببیند، می‌توانید آن را در یک struct قرار دهید. (این در اصطلاح «تایپ‌جدید» نامیده می‌شود)

```rust
struct File(String); // File is a wrapper around String

fn main() {
    let my_file = File(String::from("I am file contents"));
    let my_string = String::from("I am file contents");
}
```

اکنون این کار نخواهد کرد، زیرا آنها دو تایپ متفاوت هستند:

```rust
struct File(String); // File is a wrapper around String

fn main() {
    let my_file = File(String::from("I am file contents"));
    let my_string = String::from("I am file contents");
    println!("{}", my_file == my_string);  // ⚠️ cannot compare File with String
}
```

اگر می خواهید رشته داخل را مقایسه کنید، می توانید از `my_file.0` استفاده کنید:

```rust
struct File(String);

fn main() {
    let my_file = File(String::from("I am file contents"));
    let my_string = String::from("I am file contents");
    println!("{}", my_file.0 == my_string); // my_file.0 is a String, so this prints true
}
```

و در حال حاضر این تایپ هیچ trait(ویژگی) ندارد، بنابراین شما می‌توانید آنها را خودتان پیاده سازی کنید. این دیگر برای ما خیلی تعجب آور نیست:

```rust
#[derive(Clone, Debug)]
struct File(String);
```

حالا دیگر وقتی از نوع `File` استفاده می‌کنید، می‌توانید آن را Clone یا برای Debug چاپ کنید، اما ویژگی‌های String را ندارد مگر اینکه از `.0` برای رسیدن به رشته‌ی درون آن استفاده کنید. اما در کد افراد دیگر، تنها در صورتی می‌توانید از `.0` استفاده کنید که با `pub` برای عموم علامت‌گذاری شده باشد. و به همین دلیل است که این تایپ‌ها از ویژگی `Deref` بسیار استفاده می‌کنند. بعدا در مورد هر دو `pub` و `Deref` یاد خواهیم گرفت.

## ‫Import کردن و تغییر نام در داخل یک تابع

معمولا `use` را در بالای برنامه می نویسید، مانند این:

```rust
use std::cell::{Cell, RefCell};

fn main() {}
```

اما قبلا در مثال‌ها دیدیم که شما می‌توانید این کار را در هر جایی انجام دهید، به خصوص در توابعی که با enumهایی که نام‌های طولانی دارند کار می‌کنند. به عنوان مثال:

```rust
enum MapDirection {
    North,
    NorthEast,
    East,
    SouthEast,
    South,
    SouthWest,
    West,
    NorthWest,
}

fn main() {}

fn give_direction(direction: &MapDirection) {
    match direction {
        MapDirection::North => println!("You are heading north."),
        MapDirection::NorthEast => println!("You are heading northeast."),
        // So much more left to type...
        // ⚠️ because we didn't write every possible variant
    }
}
```

حالا `MapDirection` را در داخل تابع وارد می‌کنیم. اکنون در داخل تابع شما می توانید فقط بنویسید `North` یا هرکدام از جهت‌های جغرافیای دیگر را.

```rust
enum MapDirection {
    North,
    NorthEast,
    East,
    SouthEast,
    South,
    SouthWest,
    West,
    NorthWest,
}

fn main() {}

fn give_direction(direction: &MapDirection) {
    use MapDirection::*; // Import everything in MapDirection
    let m = "You are heading";

    match direction {
        North => println!("{} north.", m),
        NorthEast => println!("{} northeast.", m),
        // This is a bit better
        // ⚠️
    }
}
```

همانطور که دیدیم `::*` به معنی «import کردن همه چیز بعد از ::» است. در مورد مثال ما، این به معنای`North` و `NorthEast` و... بقیه جهت‌ها تا `NorthWest` است. وقتی کد دیگران را import می‌کنید هم می‌توانید این کار را انجام دهید، اما اگر کد بسیار بزرگ باشد، ممکن است کمی مشکل باشد. اگر آیتم‌هایی با نام مشابه با آیتم‌های کد شما داشته باشد چه؟ بنابراین معمولا بهتر است هیچ‌وقت از `::*` استفاده نکنید مگر اینکه کاملا مطمئن باشید. اغلب اوقات بخشی به نام `prelude` در کدی که دیگران با شما به اشتراک می‌گذارند وجود دارد که شامل تمام آیتم‌های اصلی که احتمالا به آن نیاز دارید می‌شود. بنابراین معمولا از آن به این صورت استفاده می کنید: `name::prelude::*`. در بخش `modules` و `crates` در این مورد بیشتر صحبت خواهیم کرد.

همچنین می توانید از `as` برای تغییر نام استفاده کنید. به عنوان مثال، شاید شما از کد شخص دیگری استفاده می‌کنید و نمی‌توانید نام‌ها را در یک enum تغییر دهید:

```rust
enum FileState {
    CannotAccessFile,
    FileOpenedAndReady,
    NoSuchFileExists,
    SimilarFileNameInNextDirectory,
}

fn main() {}
```

بنابراین می توانید ۱) همه چیز را وارد کنید و ۲) نام‌ها را تغییر دهید:

```rust
enum FileState {
    CannotAccessFile,
    FileOpenedAndReady,
    NoSuchFileExists,
    SimilarFileNameInNextDirectory,
}

fn give_filestate(input: &FileState) {
    use FileState::{
        CannotAccessFile as NoAccess,
        FileOpenedAndReady as Good,
        NoSuchFileExists as NoFile,
        SimilarFileNameInNextDirectory as OtherDirectory
    };
    match input {
        NoAccess => println!("Can't access file."),
        Good => println!("Here is your file"),
        NoFile => println!("Sorry, there is no file by that name."),
        OtherDirectory => println!("Please check the other directory."),
    }
}

fn main() {}
```

حالا دیگر به جای `FileState::SimilarFileNameInNextDirectory` می‌توانید فقط بنویسید `OtherDirectory`.


