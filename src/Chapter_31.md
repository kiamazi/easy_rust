# Option و Result

حالا که enum و generic را می‌شناسیم، می‌توانیم `Option` و `Result` را درک کنیم. Rust از این دو enum برای ایمن‌تر کردن کد استفاده می‌کند.

با `Option` شروع می‌کنیم.

## Option

وقتی مقداری دارید که ممکن است وجود داشته باشد یا وجود نداشته باشد، از `Option` استفاده می‌کنید. وقتی یک مقدار وجود دارد، برابر با `Some(value)` خواهد بود و زمانی که وجود ندارد، فقط `None` است، در اینجا یک مثال از یک کد بد را بررسی می‌کنیم که می‌تواند با `Option` بهبود یابد.

```rust
    // ⚠️
fn take_fifth(value: Vec<i32>) -> i32 {
    value[4]
}

fn main() {
    let new_vec = vec![1, 2];
    let index = take_fifth(new_vec);
}
```

وقتی کد را اجرا می‌کنیم، وحشت(panic) می‌کند. این پیامی است که هنگام خروج به ما نشان خواهد داد:

```text
thread 'main' panicked at 'index out of bounds: the len is 2 but the index is 4', src\main.rs:34:5
```

وحشت یا Panic به این معنی است که برنامه قبل از اینکه مشکل بروز پیدا کند، متوقف می‌شود. Rust می‌بیند که تابع چیزی غیرممکن می‌خواهد و متوقف می‌شود. «پشته را باز می‌کند»(مقادیر را از پشته خارج می‌کند) می‌بیند که شما اندیس 4 وکتور را می‌خواهید برگردانید، اما این وکتور فقط 2 آیتم دارد، پس به شما می‌گوید «متاسفم، نمی توانم این کار را انجام دهم».

بنابراین اکنون نوع بازگشت را از `i32` به `Option<i32>` تغییر می‌دهیم. این به این معنی است که «به جای `i32` به من یک `Some(i32)` بده اگر چیزی که می‌خواهم وجود دارد، و برای من `None` را برگردان اگر چیزی نیست». اصطلاحا می‌گوییم `i32` در `Option` پیچیده شده است، به این معنی که در داخل یک `Option` قرار دارد. البته شما باید کاری انجام دهید تا مقدار را استخراج کنید.

```rust
fn take_fifth(value: Vec<i32>) -> Option<i32> {
    if value.len() < 5 { // .len() gives the length of the vec.
                         // It must be at least 5.
        None
    } else {
        Some(value[4])
    }
}

fn main() {
    let new_vec = vec![1, 2];
    let bigger_vec = vec![1, 2, 3, 4, 5];
    println!("{:?}, {:?}", take_fifth(new_vec), take_fifth(bigger_vec));
}
```

این کد `None, Some(5)` را چاپ می‌کند. این خوب است، زیرا اکنون دیگر وحشت نداریم. اما چگونه مقدار 5 را بدست آوریم؟

می‌توانیم مقدار داخل یک گزینه را با `.unwrap()` دریافت کنیم، اما مراقب `.unwrap()` باشید. درست مثل باز کردن یک جعبه ناشناس است: «شاید چیزی خوب درونش باشد یا شاید هم یک مار عصبانی». فقط وقتی از `.unwrap()` استفاده کنید، که از نتیجه کاملا مطمین باشید. اما به یاد داشته باشید، اگر `None` را unwrap کنید، برنامه دچار وحشت خواهد شد.

```rust
// ⚠️
fn take_fifth(value: Vec<i32>) -> Option<i32> {
    if value.len() < 5 {
        None
    } else {
        Some(value[4])
    }
}

fn main() {
    let new_vec = vec![1, 2];
    let bigger_vec = vec![1, 2, 3, 4, 5];
    println!("{:?}, {:?}",
        take_fifth(new_vec).unwrap(), // this one is None. .unwrap() will panic!
        take_fifth(bigger_vec).unwrap()
    );
}
```

پیام این است:

```text
thread 'main' panicked at 'called `Option::unwrap()` on a `None` value', src\main.rs:14:9
```

وقتی که از نتیجه مطمین نیستیم، مجبور نیستیم از `.unwrap()` استفاده کنیم. به جای آن ما می‌توانیم از `match` استفاده کنیم. اگر مقداری در `Some` داشتیم، آن را چاپ کنیم، و اگر نتیجه `None` بود، از خواندن مقدار چشم‌پوشی کنیم. مثلا:

```rust
fn take_fifth(value: Vec<i32>) -> Option<i32> {
    if value.len() < 5 {
        None
    } else {
        Some(value[4])
    }
}

fn handle_option(my_option: Vec<Option<i32>>) {
  for item in my_option {
    match item {
      Some(number) => println!("Found a {}!", number),
      None => println!("Found a None!"),
    }
  }
}

fn main() {
    let new_vec = vec![1, 2];
    let bigger_vec = vec![1, 2, 3, 4, 5];
    let mut option_vec = Vec::new(); // Make a new vec to hold our options
                                     // The vec is type: Vec<Option<i32>>. That means a vec of Option<i32>.

    option_vec.push(take_fifth(new_vec)); // This pushes "None" into the vec
    option_vec.push(take_fifth(bigger_vec)); // This pushes "Some(5)" into the vec

    handle_option(option_vec); // handle_option looks at every option in the vec.
                               // It prints the value if it is Some. It doesn't touch it if it is None.
}
```

این چاپ خواهد شد:

```text
Found a None!
Found a 5!
```

از آنجایی که ما جنریک‌ها را می‌شناسیم، می‌توانیم کد `Option` را به راحتی بخوانیم. منطق Optionها چیزی شبیه به این کد است:

```rust
enum Option<T> {
    None,
    Some(T),
}

fn main() {}
```

نکته مهمی که باید به خاطر بسپارید:
- در `Some` مقداری از تایپ `T`(هر تایپی) دارید. همچنین توجه داشته باشید که براکت‌های زاویه بعد از نام `enum` در اطراف `T` چیزی است که به کامپایلر می‌گوید که این یک تایپ عمومی(جنریک) است. هیچ ویژگی مانند `Display` یا هر چیز دیگری برای محدود کردن آن ندارد، بنابراین می‌تواند هر چیزی باشد.
- اما در `None`، شما چیزی ندارید.

بنابراین در بازو‌های `match` برای `Option` نمی‌توانید بگویید:

```rust
// 🚧
Some(value) => println!("The value is {}", value),
None(value) => println!("The value is {}", value),
```

زیرا `None` فقط `None` است.

البته راه‌های ساده‌تری برای استفاده از Option وجود دارد. در این کد، از متدی به نام `.is_some()` استفاده می‌کنیم تا به ما بگوید که نتیجه یک `Some` است یا خیر. (روشی به نام `.is_none()` نیز وجود دارد). در این روش ساده‌تر، برای کد مثال قبل، دیگر به تابع `handle_option()` نیازی نداریم. همچنین برای Optionها هم به `vec` نیازی نخواهیم داشت.

```rust
fn take_fifth(value: Vec<i32>) -> Option<i32> {
    if value.len() < 5 {
        None
    } else {
        Some(value[4])
    }
}

fn main() {
    let new_vec = vec![1, 2];
    let bigger_vec = vec![1, 2, 3, 4, 5];
    let vec_of_vecs = vec![new_vec, bigger_vec];
    for vec in vec_of_vecs {
        let inside_number = take_fifth(vec);
        if inside_number.is_some() {
            // .is_some() returns true if we get Some, false if we get None
            println!("We got: {}", inside_number.unwrap()); // now it is safe to use .unwrap() because we already checked
        } else {
            println!("We got nothing.");
        }
    }
}
```

این چاپ می‌شود:

```text
We got nothing.
We got: 5
```

## Result

تا حدودی، Result مشابه Option است، اما تفاوت اینجاست:

- در Option ما با `Some` یا `None` سر و کار داریم (دارای مقدار یا بدون ارزش)،
- اما در Result با `Ok` یا `Err` (نتیجه خوب یا نتیجه خطا) کار خواهیم داشت.

بنابراین `Option` برای زمانی است که به این فکر می‌کنید که: «شاید چیزی وجود داشته باشد، و شاید هم نباشد». اما `Result` برای وقتی است که می‌خواهید بدانید: «اجرای فرآیند آیا شکست خورده یا نه».

برای مقایسه، در اینجا به منطق کدهای Option و Result نگاه میکنیم.

```rust
enum Option<T> {
    None,
    Some(T),
}

enum Result<T, E> {
    Ok(T),
    Err(E),
}

fn main() {}
```

می‌بینیم که Result مقداری در داخل `Ok` و مقداری در داخل `Err` دارد. به این دلیل که خطاها معمولا حاوی اطلاعاتی هستند که آن‌ها را توصیف می‌کنند.

‫`Result<T, E>` به این معنی است که باید به این فکر کنید که چه چیزی را می‌خواهید برای `Ok` برگردانید، و چه چیزی را برای `Err`. در واقع، شما می‌توانید هر تصمیمی بگیرید. حتی این هم اشکالی ندارد:

```rust
fn check_error() -> Result<(), ()> {
    Ok(())
}

fn main() {
    check_error();
}
```

- تابع `fn check_error() -> Result<(), ()> {` می‌گوید اگر `Ok` بود یک `()`(تاپل خالی) را در داخل OK به ما برمی‌گرداند و اگر `Err` بود هم یک `()` را درون آن برمی‌گرداند. 
- در نهایت `Ok` را با یک `()` درون آن برمی‌گرداند.

در واقع پاسخ را چیزی شبیه به این در نظر بگیرید`Result::OK(())` و نه یک `OK(())` تنها.

کامپایلر به ما هشدار جالبی می‌دهد:

```text
warning: unused `std::result::Result` that must be used
 --> src\main.rs:6:5
  |
6 |     check_error();
  |     ^^^^^^^^^^^^^^
  |
  = note: `#[warn(unused_must_use)]` on by default
  = note: this `Result` may be an `Err` variant, which should be handled
```

این درست است: ما فقط `Result` را برگرداندیم، اما ممکن است خطایی(`Err`) در کار باشد. پس بیایید کمی هم به کنترل خطا بپردازیم، حتی اگر هنوز واقعا کاری انجام نمی‌دهیم که باعث بروز خطا بشود.

```rust
fn give_result(input: i32) -> Result<(), ()> {
    if input % 2 == 0 {
        return Ok(())
    } else {
        return Err(())
    }
}

fn main() {
    if give_result(5).is_ok() {
        println!("It's okay, guys")
    } else {
        println!("It's an error, guys")
    }
}
```

این چاپ می‌شود: `It's an error, guys`. تبریک می‌گویم، ما همین حالا اولین خطای خود را در Rust مدیریت کردیم.

به یاد داشته باشید، چهار روش برای بررسی آسان نتایج Option و Result عبارتند از:

```
.is_some()
.is_none()
.is_ok()
.is_err()
```


گاهی اوقات یک تابع در Result از یک `String` برای مقدار `Err` استفاده می‌کند. این بهترین روش نیست، اما کمی بهتر از آن چیزی است  تا کنون انجام داده‌ایم.

```rust
fn check_if_five(number: i32) -> Result<i32, String> {
    match number {
        5 => Ok(number),
        _ => Err("Sorry, the number wasn't five.".to_string()), // This is our error message
    }
}

fn main() {
    let mut result_vec = Vec::new(); // Create a new vec for the results

    for number in 2..7 {
        result_vec.push(check_if_five(number)); // push each result into the vec
    }

    println!("{:?}", result_vec);
}
```

و چیزی که از vec ما چاپ خواهد شد این است:

```text
[Err("Sorry, the number wasn\'t five."), Err("Sorry, the number wasn\'t five."), Err("Sorry, the number wasn\'t five."), Ok(5),
Err("Sorry, the number wasn\'t five.")]
```

درست مانند None در Option استفاده از `.unwrap()` روی `Err` هم برنامه‌ی ما را دچار وحشت می‌کند.

```rust
    // ⚠️
fn main() {
    let error_value: Result<i32, &str> = Err("There was an error"); // Create a Result that is already an Err
    println!("{}", error_value.unwrap()); // Unwrap it
}
```

برنامه وحشت می‌کند و پیام زیر را چاپ می‌کند:

```text
thread 'main' panicked at 'called `Result::unwrap()` on an `Err` value: "There was an error"', src\main.rs:30:20
```

این اطلاعات به شما کمک می‌کند کد خود را اصلاح کنید.`src\main.rs:30:20` به معنی این است که: «در فایل `main.rs` در پوشه `src`، در خط 30 و ستون 20» مشکلی وجود دارد. بنابراین دقیقا می‌دانید برای بررسی کد خود و رفع مشکل آن به کجا باید بروید.

شما همچنین می‌توانید تایپ‌های خطای خود را ایجاد کنید. توابع Result در کتابخانه استاندارد Rust و البته خیلی از افراد دیگر در کدهایشان معمولا این کار را انجام می‌دهند. به عنوان مثال، این تابع از کتابخانه استاندارد را ببینیم:

```rust
// 🚧
pub fn from_utf8(vec: Vec<u8>) -> Result<String, FromUtf8Error>
```

این تابع یک وکتور از بایت‌های (`u8`) را می‌گیرد و سعی می‌کند یک `String` بسازد. نتیجه در صورت موفقیت یک `String` و در صورت خطا `FromUtf8Error` است. می‌توانید هر نامی که می‌خواهید روی تایپ خطای خود بگذارید.

استفاده از `match` برای استخراج مقادیر در `Option` و `Result` گاهی به کدهای طولانی نیاز دارد. برای مثال، متد `.get()` بر روی `Vec` یک `Option` را برمی‌گرداند.

```rust
fn main() {
    let my_vec = vec![2, 3, 4];
    let get_one = my_vec.get(0); // 0 to get the first number
    let get_two = my_vec.get(10); // Returns None
    println!("{:?}", get_one);
    println!("{:?}", get_two);
}
```

این را چاپ می‌کند:

```text
Some(2)
None
```

حالا می‌توانیم برای بدست آوردن مقادیر از `match` استفاده کنیم. بیایید از محدوده 0 تا 10 استفاده کنیم تا ببینیم آیا `my_vec` در این محدوده مقداری دارد یا خیر.

```rust
fn main() {
    let my_vec = vec![2, 3, 4];

    for index in 0..10 {
      match my_vec.get(index) {
        Some(number) => println!("The number is: {}", number),
        None => {}
      }
    }
}
```

این کد خوبی است، اما در آن ما هیچ کاری برای `None` انجام نمی‌دهیم زیرا برایمان اهمیتی ندارد. در اینجا می‌توانیم با استفاده از `if let` کد را کوچک‌تر کنیم. `if let` به این معنی است که «اگر مطابقتی وجود دارد کاری را انجام بده و اگر نه کاری نکن». استفاده از `if let` برای زمانی خوب است که شما نیازی به تطابق برای همه حالت‌های ممکن ندارید.

```rust
fn main() {
    let my_vec = vec![2, 3, 4];

    for index in 0..10 {
      if let Some(number) = my_vec.get(index) {
        println!("The number is: {}", number);
      }
    }
}
```

**مهم است که به خاطر داشته باشید**: `if let Some(number) = my_vec.get(index)` به معنای این است که: «کاری را انجام بده، اما تنها اگر `Some(number)` را از `my_vec.get(index)` دریافت کردی».

همچنین توجه داشته باشید: از یک `=` استفاده می‌کند و نه `==`. پس این یک تطابق بولی(Boolean) درست یا غلط نیست، بلکه یک مقدار دهی موفق یا نا موفق است.

‫`while let` مانند یک حلقه while برای `if let` است. تصور کنید که ما داده‌های یک ایستگاه هواشناسی مانند این را داریم:

```text
["Berlin", "cloudy", "5", "-7", "78"]
["Athens", "sunny", "not humid", "20", "10", "50"]
```

می‌خواهیم اعداد درون لیست را بدست آوریم، اما کاری با کلمات نداریم. پس می‌توانیم از متدی به نام `parse::<i32>()` استفاده کنیم. `parse()` متد است و `::<i32>` تایپ آن است. سعی خواهد کرد که در صورت امکان `&str` را به `i32` تبدیل کند. از آن‌جا که ممکن است در کاری که می‌کند موفق نشود، پس در پاسخ، این متد یک `Result` را برمی‌گرداند(مثلا اگر می‌خواهید `Billybrobby` را به مقدار عددی تبدیل کند، موفق نخواهد نشد زیرا این یک عدد نیست).

همچنین از `.pop()` هم استفاده خواهیم کرد. این متد آخرین آیتم را از وکتور حذف می‌کند و به ما بر‌می‌گرداند.

```rust
fn main() {
    let weather_vec = vec![
        vec!["Berlin", "cloudy", "5", "-7", "78"],
        vec!["Athens", "sunny", "not humid", "20", "10", "50"],
    ];
    for mut city in weather_vec {
        println!("For the city of {}:", city[0]); // In our data, every first item is the city name
        while let Some(information) = city.pop() {
            // This means: keep going until you can't pop anymore
            // When the vector reaches 0 items, it will return None
            // and it will stop.
            if let Ok(number) = information.parse::<i32>() {
                // Try to parse the variable we called information
                // This returns a result. If it's Ok(number), it will print it
                println!("The number is: {}", number);
            }  // We don't write anything here because we do nothing if we get an error. Throw them all away
        }
    }
}
```

این چاپ خواهد شد:

```text
For the city of Berlin:
The number is: 78
The number is: -7
The number is: 5
For the city of Athens:
The number is: 50
The number is: 10
The number is: 20
```


