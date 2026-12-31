# وقتی که panic و unwrap خوب هستند

‫Rust یک ماکرو `panic!` دارد که می‌توانید از آن برای ایجاد وحشت برای برنامه استفاده کنید. کاربردش ساده است:

```rust
fn main() {
    panic!("Time to panic!");
}
```

هنگامی که برنامه را اجرا می‌کنید، پیام`"Time to panic!"` نشان داده می‌شود: `thread 'main' panicked at 'Time to panic!', src\main.rs:2:3`

به یاد دارید که `src\main.rs` دایرکتوری و نام فایل است و `2:3` شماره خط و ستون. با این اطلاعات می‌توانید محل خطای کد را پیدا کنید و آن را اصلاح کنید.

‫`panic!` یک ماکرو خوب، برای اطمینان از این است که متوجه بشوید چه زمانی چیزی خارج از شرایطی که برایش در نظر گرفته بودید کار می‌کند. به عنوان مثال، این تابع به نام `prints_three_things` همیشه اندیس [0]، [1] و [2] را از یک وکتور چاپ می‌کند. از آنجایی که ما قصد داریم که همیشه یک بردار با سه آیتم به آن بدهیم(شرطی که برای خودمان در نظر گرفتیم)، پس هیچ مشکلی وجود ندارد:

```rust
fn prints_three_things(vector: Vec<i32>) {
    println!("{}, {}, {}", vector[0], vector[1], vector[2]);
}

fn main() {
    let my_vec = vec![8, 9, 10];
    prints_three_things(my_vec);
}
```

`8، 9، 10` را چاپ می‌کند و همه چیز خوب است.

اما تصور کنید که بعدا کدهای بیشتری می‌نویسیم و فراموش می‌کنیم که `my_vec` فقط می‌تواند سه آیتم داشته باشد. اکنون `my_vec` در این قسمت از برنامه دارای شش آیتم است(بی‌توجهی به شرط در نظر گرفته شده برای خودمان):

```rust
fn prints_three_things(vector: Vec<i32>) {
  println!("{}, {}, {}", vector[0], vector[1], vector[2]);
}

fn main() {
  let my_vec = vec![8, 9, 10, 10, 55, 99]; // Now my_vec has six things
  prints_three_things(my_vec);
}
```

هیچ خطایی رخ نمی‌دهد، زیرا [0] و [1] و [2] همگی در این `Vec` وجود دارند. برنامه هنوز کار می‌کند، ولی ما خارج از شرایطی هستیم که در نظر داشتیم. اگر واقعا داشتن فقط سه آیتم مهم بود چه؟ ما نمی‌دانیم که مشکلی وجود دارد زیرا برنامه وحشت‌زده نمی‌شود. باید کد را به این شکل می‌نوشتیم:

```rust
fn prints_three_things(vector: Vec<i32>) {
    if vector.len() != 3 {
        panic!("my_vec must always have three items") // will panic if the length is not 3
    }
    println!("{}, {}, {}", vector[0], vector[1], vector[2]);
}

fn main() {
    let my_vec = vec![8, 9, 10];
    prints_three_things(my_vec);
}
```

اکنون می‌دانیم که آیا وکتور سه آیتم دارد یا خیر زیرا همانطور که برایش مشخص کرده‌ایم در غیر از این حالت، برنامه وحشت می‌کند:

```rust
    // ⚠️
fn prints_three_things(vector: Vec<i32>) {
    if vector.len() != 3 {
        panic!("my_vec must always have three items")
    }
    println!("{}, {}, {}", vector[0], vector[1], vector[2]);
}

fn main() {
    let my_vec = vec![8, 9, 10, 10, 55, 99];
    prints_three_things(my_vec);
}
```

این خروجی را به ما بر می‌گرداند:

```text
thread 'main' panicked at 'my_vec must always have three items', src\main.rs:8:9
```
 
 با تشکر از `panic!` حالا ما دیگر فراموش نخواهیم کرد که `my_vec` حتما باید ۳ آیتم داشته باشد. `panic!` یک ماکروی خوب برای ایجاد یادآوری در کد شما است.

سه ماکرو دیگر نیز وجود دارد که شبیه به `panic!` هستند که شما در تست کردن کدهایتان از آنها بسیار استفاده خواهید کرد. آنها عبارتند از: `assert!`, `assert_eq!`, `assert_ne!`.

بیایید ببینیم هرکدام چه معنایی دارند:

- ‫`adsert!()`: اگر قسمت داخل `()` درست نباشد، برنامه دچار وحشت می‌شود.
- ‫`assert_eq!()`: دو آیتم را داخل `()` می‌گیرد که باید برابر باشند.
- ‫`assert_ne!()`: دو مورد داخل `()` نباید برابر باشند.

چند مثال را ببینیم:

```rust
fn main() {
    let my_name = "Loki Laufeyson";

    assert!(my_name == "Loki Laufeyson");
    assert_eq!(my_name, "Loki Laufeyson");
    assert_ne!(my_name, "Mithridates");
}
```

این کد هیچ خروجی نخواهد داشت، زیرا هر سه ماکرو بدون هیچ مشکلی کارشان را تمام می‌کنند و این همان چیزی است که می‌خواهیم: اطمینان از اینکه همه چیز درست کار می‌کند.

در صورت تمایل می‌توانید یک پیام را نیز اضافه کنید که ماکرو در صورت برخورد با یک مشکل، آن را نمایش دهد.

```rust
fn main() {
    let my_name = "Loki Laufeyson";

    assert!(
        my_name == "Loki Laufeyson",
        "{} should be Loki Laufeyson",
        my_name
    );
    assert_eq!(
        my_name, "Loki Laufeyson",
        "{} and Loki Laufeyson should be equal",
        my_name
    );
    assert_ne!(
        my_name, "Mithridates",
        "You entered {}. Input must not equal Mithridates",
        my_name
    );
}
```

از آنجایی که این پیام‌ها فقط در صورتی نمایش داده می‌شوند که برنامه دچار وحشت شود. بنابراین برای دیدن یکی از این پیام‌ها بیایید این کد را اجرا کنیم:

```rust
fn main() {
    let my_name = "Mithridates";

    assert_ne!(
        my_name, "Mithridates",
        "You enter {}. Input must not equal Mithridates",
        my_name
    );
}
```

نمایش خواهد داد:

```text
thread 'main' panicked at 'assertion failed: `(left != right)`
  left: `"Mithridates"`,
 right: `"Mithridates"`: You entered Mithridates. Input must not equal Mithridates', src\main.rs:4:5
```

به ما می‌گوید: «تو گفتی که `left != right` (عبارت سمت چپ نباید برابر سمت راست باشد)، اما `left == right`». و بعد از آن پیام ما را نشان می‌دهد که می‌گوید `You entered Mithridates. Input must not equal Mithridates`

استفاده از `unwrap` وقتی که برنامه‌تان را می‌نویسید و می‌خواهید هر زمان مشکلی بروز کرد از کار بیفتد خوب است. بعدا، وقتی که نوشتن کد تمام شد و از درست بودن همه شرایط اطمینان پیدا کردید، بهتر است `unwrap` را به چیز دیگری تغییر دهید که برنامه را از کار نمی‌اندازد.

همچنین می‌توانید از `expect` استفاده کنید، که مانند `unwrap` است، اما کمی بهتر عمل می‌کند، زیرا شما پیام خود را به آن می‌دهید. کتاب‌های آموزشی معمولا این توصیه را می‌کنند: «اگر از `.unwrap()` زیاد استفاده می‌کنید، حداقل از `.expect()` برای ارسال پیام‌های خطای بهتر استفاده کنید».

این کد از کار خواهد افتاد:

```rust
   // ⚠️
fn get_fourth(input: &Vec<i32>) -> i32 {
    let fourth = input.get(3).unwrap();
    *fourth
}

fn main() {
    let my_vec = vec![9, 0, 10];
    let fourth = get_fourth(&my_vec);
}
```

پیام خطا این خواهد بود:  `thread 'main' panicked at 'called Option::unwrap() on a None value', src\main.rs:7:18`.

اکنون ما پیام خطای خودمان را با `expect` می‌نویسیم:

```rust
   // ⚠️
fn get_fourth(input: &Vec<i32>) -> i32 {
    let fourth = input.get(3).expect("Input vector needs at least 4 items");
    *fourth
}

fn main() {
    let my_vec = vec![9, 0, 10];
    let fourth = get_fourth(&my_vec);
}
```

دوباره از کار می‌افتد، اما پیام خطای بهتری نشان خواهد داد. `thread 'main' panicked at 'Input vector needs at least 4 items', src\main.rs:7:18`. `.expect()`. این کمی بهتر از پیامی است که `.unwrap()` نشان می‌داد، هرچند که همچنان به خاطر `None` دچار وحشت می‌شود.

اکنون بیایید مثال دیگری از یک عملکرد بد را بررسی کنیم، در اینجا تابعی داریم که سعی می‌کند دو بار `unwrap` را انجام دهد. این تابع به عنوان ورودی یک `Vec<Option<i32>>` را می‌گیرد، بنابراین ممکن است هر آیتم یک `Some<i32>` یا شاید یک `None` باشد.

```rust
fn try_two_unwraps(input: Vec<Option<i32>>) {
    println!("Index 0 is: {}", input[0].unwrap());
    println!("Index 1 is: {}", input[1].unwrap());
}

fn main() {
    let vector = vec![None, Some(1000)]; // This vector has a None, so it will panic
    try_two_unwraps(vector);
}
```

پیام این است: ``thread 'main' panicked at 'called `Option::unwrap()` on a `None` value', src\main.rs:2:32``. این پیام به ما نمی‌گوید که `.unwrap()` اول بود یا `.unwrap()` دوم که باعث بروز خطا شود، تا زمانی که خط مشخص شده در پیام خطا را بررسی کنیم. هرچند که در این کد اصولا بهتر است که ابتدا طول وکتور را بررسی کنیم و از `unwrap` هم استفاده نکنیم. اما ما که قصد انجام این تغییرات را نداریم پس حداقل با استفاده از `.expect()` شرایط را می‌توانیم **کمی** بهتر کنیم:

```rust
fn try_two_unwraps(input: Vec<Option<i32>>) {
    println!("Index 0 is: {}", input[0].expect("The first unwrap had a None!"));
    println!("Index 1 is: {}", input[1].expect("The second unwrap had a None!"));
}

fn main() {
    let vector = vec![None, Some(1000)];
    try_two_unwraps(vector);
}
```

این پیام کمی بهتر است: `thread 'main' panicked at 'The first unwrap had a None!', src\main.rs:2:32`. علاوه بر شماره خط حالا می‌دانیم کدام آیتم هم باعث بروز خطا شده، پس بهتر می‌توانیم مشکل را بررسی کنیم.


اگر می‌خواهید به جای برخورد با خطا، یک مقدار پیش‌فرض را دریافت کنید، می‌توانید از `unwrap_or` استفاده کنید. اگر این کار را انجام دهید برنامه هرگز وحشت نمی‌کند. یعنی:

- ۱) این خوب است زیرا برنامه شما هیچ‌وقت وحشت نمی‌کند، اما
- ۲) اگر می‌خواهید در صورت بروز مشکل برنامه دچار وحشت شود و از کار بیفتد، شاید خوب نباشد.

اما از آنجایی که معمولا نمی‌خواهیم برنامه‌مان دچار وحشت شود، پس `unwrap_or` معمولا متد خوبی است.

```rust
fn main() {
    let my_vec = vec![8, 9, 10];

    let fourth = my_vec.get(3).unwrap_or(&0); // If .get doesn't work, we will make the value &0.
                                              // .get returns a reference, so we need &0 and not 0
                                              // You can write "let *fourth" with a * if you want fourth to be
                                              // a 0 and not a &0, but here we just print so it doesn't matter

    println!("{}", fourth);
}
```

این `0` را چاپ می‌کند زیرا `.unwrap_or(&0)` حتی اگر `None` باشد، به جای وحشت کردن، باز هم یک پاسخ به ما بر می‌گرداند(مقدار پیش‌فرض که در اینجا 0 بود را برمی‌گرداند).


