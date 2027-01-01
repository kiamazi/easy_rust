# نوشتن ماکرو

نوشتن ماکروها می‌تواند بسیار پیچیده باشد. احتمالا شما هرگز نیازی به نوشتن یک ماکرو ندارید، اما به هرحال گاهی اوقات ممکن است آن‌ها را بخواهید زیرا آنها بعضی از کارها را بسیار راحت می‌کنند. نوشتن ماکروها جالب است زیرا آنها تقریبا یک زبان متفاوت هستند. برای نوشتن یک ماکرو، شما در واقع از یک ماکرو دیگر به نام `macro_rules!` استفاده می‌کنید. سپس نام ماکرو خود را اضافه می‌کنید و بلوک `{}` را باز می‌کنید. داخل بلوک به نوعی مانند یک عبارت `match` است.

در اینجا یک ماکرو داریم که فقط `() ` را می‌گیرد، و فقط 6 را برمی‌گرداند:

```rust
macro_rules! give_six {
    () => {
        6
    };
}

fn main() {
    let six = give_six!();
    println!("{}", six);
}
```

اما این دقیقا یک عبارت `match` نیست، زیرا یک ماکرو در واقع چیزی را کامپایل نمی‌کند. فقط یک ورودی می‌گیرد و یک خروجی می‌دهد. سپس کامپایلر بررسی می‌کند که آیا منطقی است یا خیر. به همین دلیل است که یک ماکرو مانند «کدی است که کد می‌نویسد». به یاد دارید که خروجی در بازوهای یک عبارت `match` واقعی باید از یک تایپ باشد، به همین دلیل است که این کد کار نمی‌کند:

```rust
fn main() {
// ⚠️
    let my_number = 10;
    match my_number {
        10 => println!("You got a ten"),
        _ => 10,
    }
}
```

کامپایلر شکایت می‌کند که می‌خواهید `()` را در یک مورد و `i32` را در مورد دیگر برگردانید.

```text
error[E0308]: `match` arms have incompatible types
 --> src\main.rs:5:14
  |
3 | /     match my_number {
4 | |         10 => println!("You got a ten"),
  | |               ------------------------- this is found to be of type `()`
5 | |         _ => 10,
  | |              ^^ expected `()`, found integer
6 | |     }
  | |_____- `match` arms have incompatible types
```

اما ماکرو اهمیتی نمی‌دهد، زیرا فقط یک خروجی می‌دهد. این یک کامپایلر نیست، کد قبل از کد است. بنابراین می‌توانید این کار را انجام دهید:

```rust
macro_rules! six_or_print {
    (6) => {
        6
    };
    () => {
        println!("You didn't give me 6.");
    };
}

fn main() {
    let my_number = six_or_print!(6);
    six_or_print!();
}
```

این کد خوب کار می‌کند و `You didn't give me 6.` را چاپ می‌‌کند. همچنین می‌توانید ببینید که این واقعا یک بازوی `match` نیست زیرا مورد `_` وجود ندارد. ما فقط می‌توانیم `(6)` یا `()` را به آن بدهیم. هر چیز دیگری خطا می‌دهد. و `6` که ما به آن می‌دهیم حتی یک `i32` نیست، بلکه فقط یک ورودی 6 است. در واقع می توانید هر چیزی را به عنوان ورودی یک ماکرو تنظیم کنید، زیرا فقط به ورودی نگاه می‌کند تا ببیند چه چیزی دریافت می‌کند. مثلا:

```rust
macro_rules! might_print {
    (THis is strange input 하하はは哈哈 but it still works) => {
        println!("You guessed the secret message!")
    };
    () => {
        println!("You didn't guess it");
    };
}

fn main() {
    might_print!(THis is strange input 하하はは哈哈 but it still works);
    might_print!();
}
```

این ماکروی عجیب فقط به دو چیز پاسخ می دهد: `()` و `(THis is strange input 하하はは哈哈 but it still works)`. و نه هیچ چیز دیگر. چاپ می‌کند:

```text
You guessed the secret message!
You didn't guess it
```

بنابراین یک ماکرو دقیقا از دستور زبان Rust پیروی نمی‌کند. اما یک ماکرو همچنین می‌تواند انواع ورودی‌هایی را که شما به آن می‌دهید درک کند. این مثال را در نظر بگیرید:

```rust
macro_rules! might_print {
    ($input:expr) => {
        println!("You gave me: {}", $input);
    }
}

fn main() {
    might_print!(6);
}
```

حالا `You gave me: 6` را چاپ می‌کند. بخش `$input:expr` مهم است. به این معنی است که: «اگر یک expression(عبارت) بود، نام متغیر `$input` را به آن بده». در ماکروها، متغیرها با `$` شروع می‌شوند. در این ماکرو، اگر یک عبارت به آن بدهید، آن را چاپ می‌کند. بیایید آن را بیشتر امتحان کنیم:

```rust
macro_rules! might_print {
    ($input:expr) => {
        println!("You gave me: {:?}", $input); // Now we'll use {:?} because we will give it different kinds of expressions
    }
}

fn main() {
    might_print!(()); // give it a ()
    might_print!(6); // give it a 6
    might_print!(vec![8, 9, 7, 10]); // give it a vec
}
```

این چاپ خواهد شد:

```text
You gave me: ()
You gave me: 6
You gave me: [8, 9, 7, 10]
```

همچنین توجه داشته باشید که نوشتیم `{:?}`، اما بررسی نمی‌کند که `&input` اشکال‌زدا(`Debug`) را پیاده‌سازی می‌کند یا خیر. فقط کد را می‌نویسد و سعی می‌کند آن را کامپایل کند و اگر نشد خطا می‌دهد.

اما یک ماکرو به جز `expr` چه چیزهای دیگری را می‌تواند ببیند؟ آنها عبارتند از: `block | expr | ident | item | lifetime | literal  | meta | pat | path | stmt | tt | ty | vis`. این قسمت پیچیده است. می‌توانید معنی هر یک از آنها را [اینجا](https://doc.rust-lang.org/beta/reference/macros-by-example.html) ببینید، جایی که می‌گوید:

- ‫item: یک آیتم
- ‫‫block: یک BlockExpression
- ‫‫stmt: یک دستور بدون نقطه ویرگول انتهایی(به جز عبارات آیتمی که نیاز به نقطه ویرگول دارند)
- ‫‫pat: یک الگو
- ‫‫expr: یک عبارت
- ‫‫ty: یک تایپ
- ‫‫ident: یک IDENTIFIER_OR_KEYWORD
- ‫‫path: یک مسیر به سَبْکِ TypePath
- ‫‫tt: یک TokenTree (یک token منفرد یا tokenهایی در جداکننده‌های منطبق ()، []، یا {})
- ‫‫meta: یک Attr، محتویات یک خاصیت
- ‫‫lifetime: یک LIFETIME_TOKEN
- ‫‫vis: a possibly empty Visibility qualifier
- ‫‫literal: تطابق‌های -?LiteralExpression


سایت خوب دیگری به نام cheats.rs وجود دارد، [اینجا](https://cheats.rs/#macros-attributes)،  که آنها را توضیح می‌دهد و برای هر کدام مثال می‌آورد.

با این حال، احتمالا برای اکثر ماکروها از `expr`, `ident` و `tt` استفاده خواهید کرد. `ident` مخفف identifier به معنای شناسه است و برای نام متغیرها یا تابع‌ها است. `tt` مخفف TokenTree و به نوعی به معنای هر نوع ورودی است. بیایید یک ماکرو ساده را با هر دو امتحان کنیم.

```rust
macro_rules! check {
    ($input1:ident, $input2:expr) => {
        println!(
            "Is {:?} equal to {:?}? {:?}",
            $input1,
            $input2,
            $input1 == $input2
        );
    };
}

fn main() {
    let x = 6;
    let my_vec = vec![7, 8, 9];
    check!(x, 6);
    check!(my_vec, vec![7, 8, 9]);
    check!(x, 10);
}
```

این ماکرو یک `ident`(مثلا نام یک متغیر) و یک عبارت را می‌گیرد و می‌بیند که آیا آنها یکسان هستند یا خیر. چاپ می‌کند:

```text
Is 6 equal to 6? true
Is [7, 8, 9] equal to [7, 8, 9]? true
Is 6 equal to 10? false
```

و در اینجا یک ماکرو وجود دارد که یک `tt` را می‌گیرد و آن را چاپ می‌کند. این ماکرو از یک ماکروی دیگر به نام `stringify!` برای ساختن یک رشته استفاده می‌کند.

```rust
macro_rules! print_anything {
    ($input:tt) => {
        let output = stringify!($input);
        println!("{}", output);
    };
}

fn main() {
    print_anything!(ththdoetd);
    print_anything!(87575oehq75onth);
}
```

این را چاپ می‌کند:

```text
ththdoetd
87575oehq75onth
```

اما اگر چیزی را با فاصله، کاما و غیره به آن بدهیم چاپ نمی‌شود. فکر می‌کند که بیش از یک مورد یا اطلاعات اضافی به آن می‌دهیم، بنابراین گیج می‌شود.

اینجاست که ماکروها شروع به سخت شدن می‌کنند.

برای دادن بیشتر از یک آیتم به ماکرو، باید از دستور زبان متفاوتی استفاده کنیم. به جای `$input`باید از `$($input1),*` استفاده کنیم. این به معنای صفر یا بیشتر است(این کار `*` است) که با کاما از هم جدا می‌شوند. اگر یک یا چند مورد می‌خواهید، به جای `*` از `+` استفاده کنید.

حالا ماکرو ما به شکل زیر است:

```rust
macro_rules! print_anything {
    ($($input1:tt),*) => {
        let output = stringify!($($input1),*);
        println!("{}", output);
    };
}


fn main() {
    print_anything!(ththdoetd, rcofe);
    print_anything!();
    print_anything!(87575oehq75onth, ntohe, 987987o, 097);
}
```

هر token tree را که با کاما از هم جدا شده‌اند می‌گیرد و از `stringify!` برای تبدیل آن به string استفاده می‌کند. سپس آن را چاپ می‌کند:

```text
ththdoetd, rcofe

87575oehq75onth, ntohe, 987987o, 097
```

اگر از `+` به جای `*` استفاده می‌کردیم، خطا می‌داد، زیرا یک بار به آن ورودی ندادیم. بنابراین `*` گزینه کمی امن‌تر است.

حالا می‌توانیم قدرت ماکروها را ببینیم. در مثال بعدی ما در واقع می‌توانیم توابع خود را بسازیم:

```rust
macro_rules! make_a_function {
    ($name:ident, $($input:tt),*) => { // First you give it one name for the function, then it checks everything else
        fn $name() {
            let output = stringify!($($input),*); // It makes everything else into a string
            println!("{}", output);
        }
    };
}


fn main() {
    make_a_function!(print_it, 5, 5, 6, I); // We want a function called print_it() that prints everything else we give it
    print_it();
    make_a_function!(say_its_nice, this, is, really, nice); // Same here but we change the function name
    say_its_nice();
}
```

این را چاپ می‌کند:

```text
5, 5, 6, I
this, is, really, nice
```


اکنون می‌توانیم شروع به درک سایر ماکروها کنیم. می‌بینید که برخی از ماکروهایی که قبلا استفاده کرده‌ایم بسیار ساده هستند. در اینجا مثالی برای `write!` است که از آن برای نوشتن روی فایل‌ها استفاده می‌کنیم:

```rust
macro_rules! write {
    ($dst:expr, $($arg:tt)*) => ($dst.write_fmt($crate::format_args!($($arg)*)))
}
```

در واقع برای استفاده از آن، این‌ها را وارد می‌کنیم:

- یک عبارت(`expr`) که نام متغیر `$dst` را دریافت می‌کند.
- همه چیزی بعد از آن. اگر `$arg:tt` را نوشته بود، فقط یک آیتم می‌گرفت، اما چون `$($arg:tt)*` را نوشته، صفر، یک یا هر تعدادی را می‌گیرد.

سپس `$dst` را برمی‌دارد و از متدی به نام `write_fmt` روی آن استفاده می‌کند. در داخل آن، از ماکروی دیگری به نام `format_args!` استفاده می‌کند که همه `$($arg)*` یا در واقع همه آرگومان‌هایی را که ما وارد می‌کنیم را می‌گیرد.



حالا بیایید نگاهی به ماکرو `todo!` بیندازیم. این همان چیزی است که وقتی می‌خواهید برنامه کامپایل شود اما هنوز کد خود را ننوشته‌اید از آن استفاده می‌کنید:

```rust
macro_rules! todo {
    () => (panic!("not yet implemented"));
    ($($arg:tt)+) => (panic!("not yet implemented: {}", $crate::format_args!($($arg)+)));
}
```

دو گزینه دارد: می توانید `()` یا تعدادی token trees(`tt`) را وارد کنید.

- اگر `()` را وارد کنید، فقط از `panic!` با یک پیام استفاده می‌کند. بنابراین می‌توانید به جای `todo!` بنویسید `panic!("not yet implemented")` و هر دو یکی خواهند بود.
- اگر آرگومان هایی را وارد کنید، سعی می‌کند آنها را چاپ کند. می‌توانید همان ماکرو `format_args!` را در داخل ببینید که مانند `println!` کار می‌کند.

بنابراین اگر این را هم بنویسید، کار می‌کند:

```rust
fn not_done() {
    let time = 8;
    let reason = "lack of time";
    todo!("Not done yet because of {}. Check back in {} hours", reason, time);
}

fn main() {
    not_done();
}
```

این چاپ خواهد شد:

```text
thread 'main' panicked at 'not yet implemented: Not done yet because of lack of time. Check back in 8 hours', src/main.rs:4:5
```


در داخل یک ماکرو حتی می‌توانید همان ماکرو را فراخوانی کنید:

```rust
macro_rules! my_macro {
    () => {
        println!("Let's print this.");
    };
    ($input:expr) => {
        my_macro!();
    };
    ($($input:expr),*) => {
        my_macro!();
    }
}

fn main() {
    my_macro!(vec![8, 9, 0]);
    my_macro!(toheteh);
    my_macro!(8, 7, 0, 10);
    my_macro!();
}
```

این ماکرو `()` یا «یک عبارت» یا «عبارات زیادی» را می‌گیرد. اما تمام عبارات را صرف نظر از آنچه وارد می‌کنید نادیده می‌گیرد و فقط `my_macro!` را در `()` فراخوانی می‌کند. بنابراین خروجی کد بالا فقط چهار بار تکرار `Let's print this` است.

شما می‌توانید همین را در ماکرو `dbg!` ببینید که خود را نیز فراخوانی می‌کند.

```rust
macro_rules! dbg {
    () => {
        $crate::eprintln!("[{}:{}]", $crate::file!(), $crate::line!()); //$crate means the crate that it's in.
    };
    ($val:expr) => {
        // Use of `match` here is intentional because it affects the lifetimes
        // of temporaries - https://stackoverflow.com/a/48732525/1063961
        match $val {
            tmp => {
                $crate::eprintln!("[{}:{}] {} = {:#?}",
                    $crate::file!(), $crate::line!(), $crate::stringify!($val), &tmp);
                tmp
            }
        }
    };
    // Trailing comma with single argument is ignored
    ($val:expr,) => { $crate::dbg!($val) };
    ($($val:expr),+ $(,)?) => {
        ($($crate::dbg!($val)),+,)
    };
}
```

‫`eprintln!` همان `println!` است با این تفاوت که به جای `io::stdout` روی `io::stderr` چاپ می‌کند. همچنین `eprint!` هم وجود دارد که خط جدیدی اضافه نمی‌کند.

ما می‌توانیم این را خودمان امتحان کنیم:

```rust
fn main() {
    dbg!();
}
```

که با بازوی اول مطابقت دارد، بنابراین نام فایل و نام خط را با ماکروهای `file!` و `line!` چاپ می‌کند. خروجی این خواهد بود: `[src/main.rs:2]`

بیایید آن را با این یکی امتحان کنیم:

```rust
fn main() {
    dbg!(vec![8, 9, 10]);
}
```

این با بازوی بعدی مطابقت دارد، زیرا یک عبارت است. سپس ورودی `tmp` را فراخوانی می‌کند و از این کد استفاده می کند:

```rust
` $crate::eprintln!("[{}:{}] {} = {:#?}", $crate::file!(), $crate::line!(), $crate::stringify!($val), &tmp);`
```

با `file!` و `line!` آماده چاپ می‌شود، سپس `$val` به یک `String` تبدیل می‌شود و در پایان `tmp` با `{:#?}` زیباتر از حالت پیش‌فرض چاپ می‌شود(pretty print). بنابراین برای ورودی ما این را خواهد نوشت:

```text
[src/main.rs:2] vec![8, 9, 10] = [
    8,
    9,
    10,
]
```

و برای بقیه بازوها فقط `dbg!` را درون خودش فراخوانی می‌کند، حتی اگر یک کاما اضافی بگذارید.

همانطور که می بینید، ماکروها بسیار پیچیده هستند! معمولا شما فقط می‌خواهید یک ماکرو به طور خودکار کاری را انجام دهد که یک تابع ساده نمی‌تواند به خوبی انجام دهد. بهترین راه برای یادگیری در مورد ماکروها این است که به نمونه‌های ماکرو دیگر نگاه کنید.

و فراموش نکنید که ماکروها هرچند قوی هستند، اما از الزامات زیر ساختی برای نوشتن کد به زبان Rust نیستند. افراد زیادی نمی‌توانند به سرعت و بدون مشکل ماکرو بنویسند. بنابراین فکر نکنید که لازم است همه چیز را در مورد ماکرو بدانید تا نحوه نوشتن در Rust را بفهمید. به آن‌ها به چشم یک آپشن اضافه نگاه کنید.

اما اگر ماکروهای دیگر را بخوانید و کمی آنها را تغییر دهید، به مرور زمان میتوانید به راحتی قدرت آنها را قرض بگیرید. پس شاید با نوشتن ماکروی خود به آرامش برسید.


