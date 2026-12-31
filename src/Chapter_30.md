# تایپ‌های عمومی (Generics)

همان‌طور که دیدید، در Rust هنگام ساختن یک تابع، اگر آن تابع ورودی یا خروجی داشته باشد، تایپ آن‌ها را هم باید مشخص کنیم:

```rust
fn return_number(number: i32) -> i32 {
    println!("Here is your number.");
    number
}

fn main() {
    let number = return_number(5);
}
```

اما اگر بخواهید چیزی عمومی‌تر از `i32` را به عنوان ورودی بگیرید چه؟ مثلا هر تایپ عددی، `i8, i32, i64, ...` برای این کار می‌توانید از تایپ‌های عمومی استفاده کنید. Generics به این معنی: «شاید یک نوع، شاید یک نوع دیگر».

برای جنریک‌ها، از براکت‌های زاویه‌ای(`< >`) به همراه نام تایپ داخل آن‌ها استفاده می‌کنیم، مانند این: `<T>` این به معنای «هر تایپی که برای تابع خواهید فرستاد» است. معمولا نامگذاری تایپ‌های جنریک با یک حرف بزرگ (T، U، V و غیره) انجام می‌شود، اگرچه لازم نیست فقط از یک حرف استفاده کنید.

حالا بیایید تابع مثال قبل را با عمومی کردن تایپ آن تغییر دهیم:

```rust
fn return_number<T>(number: T) -> T {
    println!("Here is your number.");
    number
}

fn main() {
    let number = return_number(5);
}
```

قسمت مهم `<T>` بعد از نام تابع است. بدون آن، Rust فکر خواهد کرد که T یک تایپ مشخص و نه یک تایپ عمومی است، چیزی مانند `String` یا `i8`.

بیایید برای آسان‌تر کردن درک موضوع، به جای یک نام تک‌حرفی به تایپ عمومی خود یک نام کامل بدهیم. مثلا `T` را به `MyType` تغییر نام می‌دهیم، اما قبل از آن بگذارید اپراتورهای زاویه‌ای بعد از نام تابع را حذف کنیم و ببینیم چه اتفاقی می‌افتد:

```rust
fn return_number(number: MyType) -> MyType { // ⚠️
    println!("Here is your number.");
    number
}
```

این کد کار نخواد کرد، زیرا همان‌طور که می‌بینید، از نظر کامپایلر `MyType` یک تایپ مشخص است، نه عمومی. بنابراین باید کد را به این شکل اصلاح کنیم و اکنون کار می کند:

```rust
fn return_number<MyType>(number: MyType) -> MyType {
    println!("Here is your number.");
    number
}

fn main() {
    let number = return_number(5);
}
```

پس میتوانیم بگوییم نام تایپ (مثلا `T`) برای چشم انسان نوشته می‌شود، اما اپراتورهای زاویه‌ای بعد از نام تابع(`<>`) برای چشم‌های کامپایلر است. بدون آن، از نظر کامپایلر این یک تایپ عمومی نیست.

اکنون به نوع `T` برمی‌گردیم، زیرا کد Rust معمولا از `T` استفاده می‌کند.

به یاد دارید که در Rust برخی از تایپ‌ها دارای ویژگی **Copy**، برخی **Clone**، برخی **Display**، برخی **Debug** و... غیره هستند. مثلا می‌توانیم از `{:?}` برای چاپ کدی که ویژگی **Debug** دارد استفاده کنیم. بنابراین اکنون می‌بینید که اگر بخواهیم `T` را چاپ کنیم، مشکل داریم:

```rust
fn print_number<T>(number: T) {
    println!("Here is your number: {:?}", number); // ⚠️
}

fn main() {
    print_number(5);
}
```

این کد کار نمی‌کند، زیرا `print_number` برای چاپ `number` به ویژگی **Debug** نیاز دارد، اما آیا `T` یک تایپ با ویژگی `Debug` است؟ شاید باشد، شاید هم نه. شاید `#[derive(Debug)]` نداشته باشد، چه کسی می‌داند. کامپایلر هم نمی‌داند پس خطا خواهد داد:

```text
error[E0277]: `T` doesn't implement `std::fmt::Debug`
  --> src\main.rs:29:43
   |
29 |     println!("Here is your number: {:?}", number);
   |                                           ^^^^^^ `T` cannot be formatted using `{:?}` because it doesn't implement `std::fmt::Debug`
```

پیام خطا: «`Debug` برای T پیاده‌سازی نشده است». بنابراین آیا باید Debug را برای T پیاده سازی کنیم؟ نه، چون ما هم نمی‌دانیم `T` چیست. اما از آنجایی که می‌دانیم قرار است اعداد را برای این تابع ارسال کنیم و ویژگی Debug برای همه تایپ‌های عددی پیاده‌سازی شده، می‌توانیم به تابع بگوییم: «نگران نباش، زیرا هر تایپ T که برای این تابع ارسال کنم، حتما دارای Debug خواهد بود» یا به شکل دیگر: «نگران نباش، اگر تایپ T که برایت ارسال کردم، Debug نداشت، تو اجازه داری که آن را نپذیری و برنامه را متوقف کنی».

```rust
use std::fmt::Debug; // Debug is located at std::fmt::Debug. So now we can just write 'Debug'.

fn print_number<T: Debug>(number: T) { // <T: Debug> is the important part
    println!("Here is your number: {:?}", number);
}

fn main() {
    print_number(5);
}
```

بنابراین حالا کامپایلر می داند: «خوب، این تایپ T دارای Debug خواهد بود». اکنون کد کار می‌کند، زیرا `i32` دارای Debug است. از آنجایی که این تابع فقط آیتم ورودی خود را چاپ می‌کند، پس ما حتی می‌توانیم تایپ‌های مختلف دیگری را هم به آن بدهیم: `String` یا `&str` و غیره، هر تایپی که می‌دانیم ویژگی Debug را دارد.

حتی می‌توانیم یک ساختار ایجاد کنیم و با `#[derive(Debug)]` به آن ویژگی Debug بدهیم و آن را نیز چاپ کنیم. تابع ما می‌تواند `i32`، ساختار `Animal` و هر مورد دیگری با ویژگی Debug را بگیرد:

```rust
use std::fmt::Debug;

#[derive(Debug)]
struct Animal {
    name: String,
    age: u8,
}

fn print_item<T: Debug>(item: T) {
    println!("Here is your item: {:?}", item);
}

fn main() {
    let charlie = Animal {
        name: "Charlie".to_string(),
        age: 1,
    };

    let number = 55;

    print_item(charlie);
    print_item(number);
}
```

این چاپ می‌شود:

```text
Here is your item: Animal { name: "Charlie", age: 1 }
Here is your item: 55
```

گاهی اوقات در یک تابع عمومی به بیش از یک تایپ نیاز داریم. ما باید نام هر تایپ را بنویسیم و به نحوه استفاده از آن فکر کنیم. در این مثال دو تایپ مختلف می‌خواهیم. ابتدا تایپ T که می‌خواهیم آن را چاپ کنیم. و از آنجایی که چاپ با `{}` زیباتر است، بنابراین برای `T` به `Display` نیاز داریم.

تایپ بعدی U است و قرار است دو متغیر `num_1` و `num_2` از تایپ U باشند (قرار است U به نوعی یکی از تایپ‌های عدد باشد). ما می‌خواهیم آنها را با هم مقایسه کنیم، بنابراین به ویژگی `PartialOrd` نیاز داریم. این ویژگی به ما امکان می‌دهد از مواردی مانند `<`, `>`, `==` و امثال این‌ها برای مقایسه ۲ متغیر با هم استفاده کنیم. ما می‌خواهیم آنها را نیز چاپ کنیم، بنابراین برای `U` نیز به `Display` نیاز داریم.

```rust
use std::fmt::Display;
use std::cmp::PartialOrd;

fn compare_and_display<T: Display, U: Display + PartialOrd>(statement: T, num_1: U, num_2: U) {
    println!("{}! Is {} greater than {}? {}", statement, num_1, num_2, num_1 > num_2);
}

fn main() {
    compare_and_display("Listen up!", 9, 8);
}
```

این چاپ خواهد شد:

```text
Listen up!! Is 9 greater than 8? true
```

بیایید به اعلان تابع، دقیق‌تر نگاه کنیم:

```rust
fn compare_and_display<T: Display, U: Display + PartialOrd>(statement: T, num_1: U, num_2: U)
```

می‌گوید:

- نام تابع `compare_and_display` است،
- اولین تایپ T است و جنریک است. باید نوعی باشد که بتواند با `{}` چاپ شود.
- تایپ بعدی U است و این هم یک تایپ عمومی است. باید نوعی باشد که بتواند با `{}` چاپ شود، همچنین، باید نوعی باشد که بتواند مقایسه شود (از `>`، `<` و `==` بتوان بری آن استفاده کرد).

اکنون می‌توانیم به `compare_and_display` تایپ‌های مختلفی بدهیم. متغیر `statement` می‌تواند یک `String`، یک `&str` یا هر چیزی با ویژگی Display باشد.

برای آسان‌تر خواندن توابع عمومی، می‌توانیم آن‌ها را به صورت زیر با کمک یک `where` درست قبل از شروع بلوک کد بنویسیم:

```rust
use std::cmp::PartialOrd;
use std::fmt::Display;

fn compare_and_display<T, U>(statement: T, num_1: U, num_2: U)
where
    T: Display,
    U: Display + PartialOrd,
{
    println!("{}! Is {} greater than {}? {}", statement, num_1, num_2, num_1 > num_2);
}

fn main() {
    compare_and_display("Listen up!", 9, 8);
}
```

استفاده از `where` مخصوصا زمانی که تایپ‌های عمومی(Generic) زیادی دارید ایده خیلی خوبی است.

همچنین توجه داشته باشید:

- اگر یک متغیر با تایپ T و متغیر دیگری هم با تایپ T دارید، زمان ارسال به تابع دقت کنید که هر ۲ باید از یک تایپ باشند.
- اگر یک متغیر تایپ T و متغیر دگیری با تایپ U دارید، این ۲ می‌توانند متفاوت باشند یا می‌توانند تایپ یکسان داشته باشند.

مثلا:

```rust
use std::fmt::Display;

fn say_two<T: Display, U: Display>(statement_1: T, statement_2: U) { // Type T needs Display, type U needs Display
    println!("I have two things to say: {} and {}", statement_1, statement_2);
}

fn main() {

    say_two("Hello there!", String::from("I hate sand.")); // Type T is a &str, but type U is a String.
    say_two(String::from("Where is Padme?"), String::from("Is she all right?")); // Both types are String.
}
```

این چاپ می‌کند:

```text
I have two things to say: Hello there! and I hate sand.
I have two things to say: Where is Padme? and Is she all right?
```

