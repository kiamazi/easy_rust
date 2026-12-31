# بستار (Closure)

به شکلی می‌توان گفت، بستار یا Closureها توابعی هستند که نیازی به نام ندارند. گاهی اوقات آنها را lambda هم می‌نامند. تشخیص دادنشان هم آسان است زیرا از `||` به جای `()` استفاده می‌کنند. آنها در Rust بسیار رایج هستند، و هنگامی که یاد بگیرید از آنها استفاده کنید، تعجب خواهید کرد که چگونه بدون آنها زندگی می‌کردید.

شما می‌توانید یک closure را به یک متغیر اختصاص بدهید، و زمانی که از آن متغیر استفاده می‌کنید دقیقا شبیه یک تابع به نظر می رسد:

```rust
fn main() {
    let my_closure = || println!("This is a closure");
    my_closure();
}
```

این closure ورودی نمی‌گیرد: `||` و این پیام را چاپ می‌کند: `This is a closure`.

در بین `||` می‌توانیم متغیرها و انواع ورودی را مانند داخل `()` برای یک تابع اضافه کنیم:

```rust
fn main() {
    let my_closure = |x: i32| println!("{}", x);

    my_closure(5);
    my_closure(5+5);
}
```

این را چاپ می‌کند:

```text
5
10
```

هنگامی که closure پیچیده‌تر می‌شود، می‌توانید آن را شبیه به یک بلوک کد بنویسید. البته از آنجایی که این یک تساوی است و نه یک بلوک مستقل، `;` را در انتهای بلوک فراموش نکنید.

```rust
fn main() {
    let my_closure = || {
        let number = 7;
        let other_number = 10;
        println!("The two numbers are {} and {}.", number, other_number);
          // This closure can be as long as we want, just like a function.
    }; // <-- dont forget ;

    my_closure();
}
```

بستارها(closurها) در برخورد با متغیرها رفتار متفاوت و خاص‌تری دارند، آن‌ها می‌توانند به متغیرهای خارج از closure هم دسترسی داشته باشند، حتی اگر در هنگم ساختشان فقط `||` را نوشته باشید. بنابراین می‌توانید از کار کردن کد زیر مطمین باشید:

```rust
fn main() {
    let number_one = 6;
    let number_two = 10;

    let my_closure = || println!("{}", number_one + number_two);
    my_closure();
}
```

`16` را چاپ می‌کند. شما نیازی به قرار دادن چیزی در `||` نداشتید زیرا closure می‌تواند `number_one` و `number_two` را خارج از بلوک کد خودش ببیند و آنها را با هم جمع کند.

به هر حال، نام **بستار** یا **closure** از آنجا می‌آید که آن‌ها متغیرها را می‌گیرند و آنها را در داخل یک محیط «بسته» محصور می‌کنند. و اگر بخواهیم خیلی درست‌تر بگوییم:

- یک `||` که به متغیری خارج از حصار خود دسترسی ندارد یک **تابع ناشناس** است. ناشناس به معنای «نام نداشتن». بیشتر شبیه یک تابع معمولی کار می‌کند.
- یک `||` که به متغیرهایی خارج از محدوده‌ی خود دسترسی پیدا می‌کند یک «بستار» است. متغیرهای اطراف خود را برای استفاده از آنها وارد «حصار» خود می‌کند.

اما مردم معمولا همه توابع `||` را closure می‌نامند، بنابراین لازم نیست نگران نام آن باشید. ما به هر چیزی با `||` یک «closure» می‌گوییم، اما به یاد داشته باشید که می‌تواند به معنای «تابع ناشناس» هم باشد.

چرا دانستن تفاوت خوب است؟ به این دلیل که یک تابع ناشناس در واقع همان کد ماشین را می‌سازد که یک تابع با نام می‌سازد. آنها احساس کدهای «high level»(سطح بالا) بودن دارند، بنابراین گاهی اوقات مردم فکر می‌کنند که کد ماشین پیچیده‌تر خواهد بود. اما کد ماشینی که Rust از آن‌ها می‌سازد به همان سرعت یک تابع معمولی است.


حالا بیایید به کارهای دیگری که closure می‌تواند انجام دهد نگاه کنیم:

```rust
fn main() {
    let number_one = 6;
    let number_two = 10;

    let my_closure = |x: i32| println!("{}", number_one + number_two + x);
    my_closure(5);
}
```

این closure مقادیر `number_one` و `number_two` را می‌گیرد. ما همچنین به آن یک متغیر جدید `x` هم دادیم و گفتیم که `x` برابر 5 است. سپس هر سه را با هم جمع کرده و `21` را چاپ می‌کند.

خیلی وقت‌ها در Rust شماclosureها را می‌بینید که در داخل یک متد استفاده شده‌اند، به این دلیل است که داشتن یک closure در داخل متد بسیار راحت است. ما در بخش قبلی closureهایی را درون  `.map()` و `.for_each()` دیدیم. در آن بخش نوشتیم `|x|` تا آیتم بعدی را در یک تکرارکننده وارد کنیم، و این یک closure بود.

## unwrap_or_else
در اینجا مثال دیگری را می‌بینیم: متد `unwrap_or` که می‌دانیم اگر `unwrap` کار نکرد و مقداری را برنگرداند، می‌توانید از آن برای دادن مقدار استفاده کنید. در بخش‌های قبلی آن را به این شکل نوشته بودیم: `let fourth = my_vec.get(3).unwrap_or(&0);`. اما یک متد `unwrap_or_else` نیز وجود دارد که دارای یک closure در داخل خود است. بنابراین می‌توانید این کار را انجام دهید:

```rust
fn main() {
    let my_vec = vec![8, 9, 10];

    let fourth = my_vec.get(3).unwrap_or_else(|| { // try to unwrap. If it doesn't work,
        if my_vec.get(0).is_some() {               // see if my_vec has something at index [0]
            &my_vec[0]                             // Give the number at index 0 if there is something
        } else {
            &0 // otherwise give a &0
        }
    });

    println!("{}", fourth);
}
```

البته یک closure می‌تواند بسیار ساده باشد. برای مثال می‌توانید فقط این را بنویسید: `let fourth = my_vec.get(3).unwrap_or_else(|| &0);`. همیشه نیازی به استفاده از `{}` و نوشتن کدهای پیچیده نیست. تا زمانی که `||` را آن‌جا قرار داده باشید، کامپایلر می‌داند که این closure شماست.

## map
به متدهایی که برای کار کردن به یک closure یا بستار درون خود نیاز دارند «closure method» یا «شیوه بستاری» می‌گوییم. متداول ترین closure متدی که در Rust پیدا می‌کنید احتمالا `.map()` باشد. بیایید دوباره نگاهی به آن بیندازیم. این یکی از راه‌ها برای استفاده از آن است:

```rust
fn main() {
    let num_vec = vec![2, 4, 6];

    let double_vec = num_vec        // take num_vec
        .iter()                     // iterate over it
        .map(|number| number * 2)   // for each item, multiply by two
        .collect::<Vec<i32>>();     // then make a new Vec from this
    println!("{:?}", double_vec);
}
```

## enumerate
یک مثال خوب دیگر استفاده از `.for_each()` بعد از `.enumerate()` است. متد `.enumerate()` یک تکرار کننده با شماره ایندکس و آیتم به ما می‌دهد. برای مثال: `[10، 9، 8]` به `(0، 10)، (1، 9)، (2، 8)` تبدیل می‌شود. تایپ هر آیتم در اینجا `(usize, i32)` است. بنابراین می‌توانید این کد را بنویسید:

```rust
fn main() {
    let num_vec = vec![10, 9, 8];

    num_vec
        .iter()      // iterate over num_vec
        .enumerate() // get (index, number)
        .for_each(|(index, number)| println!("Index number {} has number {}", index, number)); // do something for each one
}
```

که این را چاپ می‌کند:

```text
Index number 0 has number 10
Index number 1 has number 9
Index number 2 has number 8
```

در این مثال به جای `map` از `for_each` استفاده کردیم. `map` یعنی **انجام کاری با** هر آیتم و بازگردان یک مقدار(قبلی یا جدید)، و `for_each` به معنای **انجام کاری به ازای هر آیتم** است. همچنین، `map` کاری انجام نمی‌دهد مگر اینکه از متدی مانند `collect` برای جمع‌آوری مقادیری که برگردانده استفاده کنید.

## collect
در واقع، این نکته جالب در مورد تکرار کننده‌ها است. اگر سعی کنید بدون روشی مانند `collect` از `map` استفاده کنید، کامپایلر به شما می‌گوید که هیچ کاری انجام نشده. هرچند وحشت نمی‌کند، اما اخطار خواهد داد که کاری انجام نداده‌اید.

```rust
fn main() {
    let num_vec = vec![10, 9, 8];

    num_vec
        .iter()
        .enumerate()
        .map(|(index, number)| println!("Index number {} has number {}", index, number));

}
```

کامپایلر خواهد گفت:

```text
warning: unused `std::iter::Map` that must be used
 --> src\main.rs:4:5
  |
4 | /     num_vec
5 | |         .iter()
6 | |         .enumerate()
7 | |         .map(|(index, number)| println!("Index number {} has number {}", index, number));
  | |_________________________________________________________________________________________^
  |
  = note: `#[warn(unused_must_use)]` on by default
  = note: iterators are lazy and do nothing unless consumed
```

این خطا نیست، تنها یک **اخطار** است: پس برنامه به خوبی اجرا می‌شود. اما چرا `num_vec` کاری انجام نمی‌دهد؟ برای متوجه شدن می‌توانیم به انواع آن نگاه دوباره بیندازیم.

- ‫`let num_vec = vec![10, 9, 8];` در حال حاضر یک `Vec<i32>` داریم.
- ‫`.iter()` اکنون یک `Iter<i32>`، یک تکرار کننده با آیتم‌های `i32` داریم.
- ‫`.enumerate()` حالا یک `Enumerate<Iter<i32>>` داریم. یک تایپ `Enumerate` از تایپ `Iter` از `i32`.
- ‫`.map()` اکنون یک `Map<Enumerate<Iter<i32>>>` داریم. یک تایپ `Map` از تایپ `Enumerate` از تایپ `Iter` از `i32`.

تنها کاری که انجام دادیم این بود که یک ساختار خیلی خیلی پیچیده‌تر ساختیم. `Map<Enumerate<Iter<i32>>>` یک ساختار آماده کار است، اما دقت کنید: **آماده** کار است، نه بیشتر، فقط آماده است ولی هیچ کاری نمی‌کند تا زمانی که به آن بگوییم چه کاری انجام دهد. Rust این گونه رفتار می‌کند زیرا باید سریع باشد. نمی خواهد کارها را بدون هیچ دلیل و نتیجه‌ای انجام دهد:

- تکرار روی تمام `i32`ها در Vec
- سپس تمام `i32`های تکرارکننده را برشماری کند
- سپس روی تمام `i32`های برشمرده شده map را اعمال کند

‫Rust فقط می‌خواهد یک محاسبه انجام دهد، بنابراین ساختار را ایجاد می‌کند و منتظر می‌ماند. حالا اگر بگوییم `.collect::<Vec<i32>>()` می‌داند چه کاری باید انجام دهد و شروع به حرکت می‌کند. این یعنی: «تکرارکننده‌ها(iteratorها) تنبل هستند و کاری انجام نمی‌دهند مگر اینکه از آن‌ها استفاده شود». پس تکرار کننده‌ها تا زمانی که از آن‌ها مستقیما «استفاده» نکنید کاری انجام نمی‌دهند.
> پس اگر از این به بعد در مستندات هرجا عبارت «تنبل» یا «lazy» را دیدیم، دیگر گیج نمی‌شویم، چون حالا می‌دانیم این یعنی تا زمانی که نیازی نباشد و دلیل و نتیجه‌ی مشخصی وجود نداشته باشد، آن چیز کاری نمی‌کند، فقط آماده به کار می‌ماند.

## zip
شما حتی می‌توانید چیزهای پیچیده‌ای مانند `HashMap` را با استفاده از `.collect()` ایجاد کنید، چرا که بسیار قدرتمند است. در اینجا مثالی از نحوه قرار دادن دو vec در یک `HashMap` را بررسی می‌کنیم. ابتدا دو وکتور می‌سازیم و سپس از `.into_iter()` روی آن‌ها استفاده می‌کنیم تا یک تکرارکننده مقادیر به دست آوریم. سپس از متد `.zip()` استفاده می‌کنیم. این روش دو تکرار کننده می‌گیرد و آنها را مانند زیپ به هم وصل می کند. در نهایت، ما از `.collect()` برای ساخت `HashMap` استفاده می‌کنیم.

این هم کد:

```rust
use std::collections::HashMap;

fn main() {
    let some_numbers = vec![0, 1, 2, 3, 4, 5]; // a Vec<i32>
    let some_words = vec!["zero", "one", "two", "three", "four", "five"]; // a Vec<&str>

    let number_word_hashmap = some_numbers
        .into_iter()                 // now it is an iter
        .zip(some_words.into_iter()) // inside .zip() we put in the other iter. Now they are together.
        .collect::<HashMap<_, _>>();

    println!("For key {} we get {}.", 2, number_word_hashmap.get(&2).unwrap());
}
```

این را چاپ خواهد کرد:

```text
For key 2 we get two.
```

می‌بینید که تایپ را برای `collect` به این صورت نوشتیم: `<HashMap<_, _>>`. این اطلاعات برای Rust کافی است که در مورد تایپ `HashMap<i32, &str>` بتواند تصمیم‌گیری کند. اما در صورت تمایل می‌توانید `.collect::<HashMap<i32, &str>>();` را بنویسید، یا اگر ترجیح می‌دهید می‌توانید آن را به این صورت بنویسید:

```rust
use std::collections::HashMap;

fn main() {
    let some_numbers = vec![0, 1, 2, 3, 4, 5]; // a Vec<i32>
    let some_words = vec!["zero", "one", "two", "three", "four", "five"]; // a Vec<&str>
    let number_word_hashmap: HashMap<_, _> = some_numbers  // Because we tell it the type here...
        .into_iter()
        .zip(some_words.into_iter())
        .collect(); // we don't have to tell it here
}
```
## char_indices
متد دیگری مانند `.enumerate()` اما برای `char`(کاراکتر)ها داریم `char_indices` (Indices به معنای «Indexes»، اندیس‌ها) که به همان ترتیب هم کار می‌کند. بیایید تصور کنیم که یک رشته بزرگ داریم که از اعداد 3 رقمی تشکیل شده است.

```rust
fn main() {
    let numbers_together = "140399923481800622623218009598281";

    for (index, number) in numbers_together.char_indices() {
        match (index % 3, number) {
            (0..=1, number) => print!("{}", number), // just print the number if there is a remainder
            _ => print!("{}\t", number), // otherwise print the number with a tab space
        }
    }
}
```

این را چاپ خواهد کرد: `140     399     923     481     800     622     623     218     009     598    281`.



## |_| در یک closur

گاهی اوقات ممکن است `|_|` را در یک closur ببینید. به این معنی است که closur نیاز به یک آرگومان دارد (مانند `x`)، اما شما نمی خواهید از آن استفاده کنید. پس `|_|` به این معنی است: "خوب، این closur یک آیتم ورودی می‌خواهد، اما من اسمی برای آن نمی‌گذارم زیرا به آن اهمیتی نمی‌دهم".

در اینجا نمونه‌ای از یک خطا در صورت عدم انجام این کار را ببینیم:

```rust
fn main() {
    let my_vec = vec![8, 9, 10];

    println!("{:?}", my_vec.iter().for_each(|| println!("We didn't use the variables at all"))); // ⚠️
}
```

‫Rust به ما خواهد گفت:

```text
error[E0593]: closure is expected to take 1 argument, but it takes 0 arguments
  --> src\main.rs:28:36
   |
28 |     println!("{:?}", my_vec.iter().for_each(|| println!("We didn't use the variables at all")));
   |                                    ^^^^^^^^ -- takes 0 arguments
   |                                    |
   |                                    expected closure that takes 1 argument
```

مثل همیشه کامپایلر به ما کمک می‌کند:

```text
help: consider changing the closure to take and ignore the expected argument
   |
28 |     println!("{:?}", my_vec.iter().for_each(|_| println!("We didn't use the variables at all")));
```

این توصیه خوبی است. اگر `||` را به `|_|` تغییر دهید، کار خواهد کرد.

## متدهای مفید برای closureها و تکرارکننده‌ها

هنگامی که با کار با closureها عادت کنید و با آن‌ها راحت شوید، Rust به یک زبان بسیار سرگرم کننده تبدیل می‌شود. با closure می‌توانید متدهای **زنجیره‌ای** را به یکدیگر متصل کنید و کارهای زیادی را با کد بسیار کم انجام دهید. در اینجا بیایید نگاهی بیندازیم به تعدادی از closureها و متدهای مورد استفاده آن‌ها که هنوز ندیده‌ایم.

### filter
`.filter()`: این به شما امکان می‌دهد که فقط آیتم‌هایی را که می‌خواهید در یک تکرارکننده نگه دارید. بیایید ماه‌های سال را فیلتر کنیم.

```rust
fn main() {
    let months = vec!["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"];

    let filtered_months = months
        .into_iter()                         // make an iter
        .filter(|month| month.len() < 5)     // We don't want months more than 5 bytes in length.
                                             // We know that each letter is one byte so .len() is fine
        .filter(|month| month.contains("u")) // Also we only like months with the letter u
        .collect::<Vec<&str>>();

    println!("{:?}", filtered_months);
}
```

این `["June", "July"]` را چاپ می‌کند.


### filter_map
‫`.filter_map()`. دلیل نامگذاری آن هم این است که: `.filter()` و `.map()` را انجام می‌دهد. closure باید یک `Option<T>` برگرداند، و سپس `filter_map()` مقدار هر `Option` را در صورتی که `Some` باشد، می‌گیرد. برای مثال، اگر `.filter_map()` را روی یک `vec![Some(2)، None، Some(3)]` اعمال کنید، `[2، 3]` را برمی‌گرداند.

در ینجا مثالی با یک struct به نام `Company`(شرکت) خواهیم نوشت. هر شرکت یک `name` دارد که یک فیلد `String` است، اما `CEO`(مدیرعامل) ممکن است اخیرا استعفا داده باشد. بنابراین فیلد `CEO` یک `Option<String>` است. ما `.filter_map()` را روی Company انجام می‌دهیم تا فقط نام مدیر عامل را حفظ کنیم.

```rust
struct Company {
    name: String,
    ceo: Option<String>,
}

impl Company {
    fn new(name: &str, ceo: &str) -> Self {
        let ceo = match ceo {
            "" => None,
            ceo => Some(ceo.to_string()),
        }; // ceo is decided, so now we return Self
        Self {
            name: name.to_string(),
            ceo,
        }
    }

    fn get_ceo(&self) -> Option<String> {
        self.ceo.clone() // Just returns a clone of the CEO (struct is not Copy)
    }
}

fn main() {
    let company_vec = vec![
        Company::new("Umbrella Corporation", "Unknown"),
        Company::new("Ovintiv", "Doug Suttles"),
        Company::new("The Red-Headed League", ""),
        Company::new("Stark Enterprises", ""),
    ];

    let all_the_ceos = company_vec
        .into_iter()
        .filter_map(|company| company.get_ceo()) // filter_map needs Option<T>
        .collect::<Vec<String>>();

    println!("{:?}", all_the_ceos);
}
```

عبارت`["Unknown", "Doug Suttles"]` چاپ خواهد شد.

### ok
دیدیم که `.filter_map()` به `Option` نیاز دارد، پس `Result` چطور؟ مشکلی نیست: متدی به نام `.ok()` وجود دارد که `Result` را به `Option` تبدیل می‌کند. به آن `.ok()` می‌گویند زیرا تنها چیزی که می‌تواند ارسال کند نتیجه `Ok` است(اطلاعات `Err` از دست خواهند رفت). به یاد دارید که `Option` یک `Option<T>` است در حالی که `Result` یک `Result<T, E>` است همراه با اطلاعاتی هم برای `Ok` و هم `Err`. بنابراین وقتی از `.ok()` استفاده می‌کنید، هرگونه اطلاعات `Err` از دست می‌رود و به `None` تبدیل می‌شود.

### parse
استفاده از `.parse()` یک مثال خوب برای نشان دادن استفاده از `ok()` است، در این مثال سعی می‌کنیم ورودی‌های کاربر را تجزیه کنیم. `.parse()` در اینجا یک `&str` را می‌گیرد و سعی می‌کند آن را به `f32` تبدیل کند. یک `Result` برمی‌گرداند، و ما از `filter_map()` استفاده می‌کنیم، پس فقط خطاها را حذف می‌کنیم. هر چیزی که `Err` باشد به `None` تبدیل می‌شود و با `.filter_map()` فیلتر می‌شود.

```rust
fn main() {
    let user_input = vec!["8.9", "Nine point nine five", "8.0", "7.6", "eleventy-twelve"];

    let actual_numbers = user_input
        .into_iter()
        .filter_map(|input| input.parse::<f32>().ok())
        .collect::<Vec<f32>>();

    println!("{:?}", actual_numbers);
}
```

کد ما در خروجی این را چاپ خواهد کرد: `[8.9, 8.0, 7.6]`.

### ok_or و ok_or_else
در مقابل `.ok()` ما `.ok_or()` و `ok_or_else()` را داریم. این یک `Option` را به `Result` تبدیل می‌کند. این متد `ok_or()` نامیده می‌شود زیرا `Result` یک `Ok` **یا** یک `Err` برمی‌گرداند، پس باید به آن اطلاع دهید که مقدار `Err` چه چیزی خواهد بود. دلیل آن این است که `None` در `Option` هیچ اطلاعاتی ندارد. همچنین حالا دیگر می‌دانید که قسمت *else* در نام این یکی از این متدها به معنای این است که یک closure دارد.

در مثال شرکت، می‌توانیم `Option` خود را از `Company` بگیریم و از این طریق آن را به `Result` تبدیل کنیم. برای رسیدگی به خطاها در طولانی مدت، خوب خواهد بود که تایپ خطای خود را ایجاد کنیم، اما در حال حاضر فقط به آن یک پیغام خطا می دهیم، بنابراین یک `Result<String, &str>` خواهیم داشت.

```rust
// Everything before main() is exactly the same
struct Company {
    name: String,
    ceo: Option<String>,
}

impl Company {
    fn new(name: &str, ceo: &str) -> Self {
        let ceo = match ceo {
            "" => None,
            ceo => Some(ceo.to_string()),
        };
        Self {
            name: name.to_string(),
            ceo,
        }
    }

    fn get_ceo(&self) -> Option<String> {
        self.ceo.clone()
    }
}

fn main() {
    let company_vec = vec![
        Company::new("Umbrella Corporation", "Unknown"),
        Company::new("Ovintiv", "Doug Suttles"),
        Company::new("The Red-Headed League", ""),
        Company::new("Stark Enterprises", ""),
    ];

    let mut results_vec = vec![]; // Pretend we need to gather error results too

    company_vec
        .iter()
        .for_each(|company| results_vec.push(company.get_ceo().ok_or("No CEO found")));

    for item in results_vec {
        println!("{:?}", item);
    }
}
```

این خط بزرگترین تغییر ما در کد است:

```rust
// 🚧
.for_each(|company| results_vec.push(company.get_ceo().ok_or("No CEO found")));
```

به این معنی است: «برای هر Company، از `get_ceo()` استفاده کن. اگر برای آن مقداری دریافت کردی، مقدار را در داخل `Ok` و اگر نه، `No CEO found` را در `Err` ارسال کن. سپس آن را به vec اضافه کن.»

بنابراین وقتی `results_vec` را چاپ می‌کنیم این خروجی را دریافت می‌کنیم:

```text
Ok("Unknown")
Ok("Doug Suttles")
Err("No CEO found")
Err("No CEO found")
```

اکنون ما هر چهار ورودی را داریم. حالا بیایید از `.ok_or_else()` استفاده کنیم تا بتوانیم از closure استفاده کنیم و پیام خطای بهتری دریافت کنیم. اکنون فضایی برای استفاده از `format!` برای ایجاد `String` و قرار دادن نام شرکت در آن داریم. سپس `String` را برمی‌گردانیم.

```rust
// Everything before main() is exactly the same
struct Company {
    name: String,
    ceo: Option<String>,
}

impl Company {
    fn new(name: &str, ceo: &str) -> Self {
        let ceo = match ceo {
            "" => None,
            name => Some(name.to_string()),
        };
        Self {
            name: name.to_string(),
            ceo,
        }
    }

    fn get_ceo(&self) -> Option<String> {
        self.ceo.clone()
    }
}

fn main() {
    let company_vec = vec![
        Company::new("Umbrella Corporation", "Unknown"),
        Company::new("Ovintiv", "Doug Suttles"),
        Company::new("The Red-Headed League", ""),
        Company::new("Stark Enterprises", ""),
    ];

    let mut results_vec = vec![];

    company_vec.iter().for_each(|company| {
        results_vec.push(company.get_ceo().ok_or_else(|| {
            let err_message = format!("No CEO found for {}", company.name);
            err_message
        }))
    });

    for item in results_vec {
        println!("{:?}", item);
    }
}
```

این خروجی را به ما می‌دهد:

```text
Ok("Unknown")
Ok("Doug Suttles")
Err("No CEO found for The Red-Headed League")
Err("No CEO found for Stark Enterprises")
```

### and_then
‫`.and_then()` یک متد مفید است که یک `Option` را می‌گیرد و به شما اجازه می‌دهد کاری را با مقدار آن انجام دهید و آن را برگردانید. بنابراین ورودی آن یک `Option` و خروجی آن نیز یک `Option` است. این به نوعی مانند یک: «باز کردن، سپس کاری انجام دادن، و دوباره پیچیدن» امن است.

یک مثال ساده برای نشان دادن کارکرد آن، کار با عددی است که از یک vec با استفاده از `.get()` دریافت می‌کنیم، زیرا یک `Option` برمی‌گرداند. حالا می‌توانیم آن را به `and_then()` منتقل کنیم، و اگر `Some` است، یک عملیات ریاضی روی آن انجام دهیم. اگر `None` باشد، فقط آن را عبور می‌دهد.

```rust
fn main() {
    let new_vec = vec![8, 9, 0]; // just a vec with numbers

    let number_to_add = 5;       // use this in the math later
    let mut empty_vec = vec![];  // results go in here


    for index in 0..5 {
        empty_vec.push(
            new_vec
               .get(index)
                .and_then(|number| Some(number + 1))
                .and_then(|number| Some(number + number_to_add))
        );
    }
    println!("{:?}", empty_vec);
}
```

این خروجی: `[Some(14), Some(15), Some(6), None, None]` چاپ می‌شود. می‌توانید ببینید که `None` فیلتر نمی‌شود، فقط بازگردانده می‌شود.



### and
‫`.and()` به نوعی مانند `bool` برای `Option` است. می‌توانید `Option`های زیادی را با یکدیگر تطبیق دهید، و اگر همه آنها `Some` باشند، گزینه آخر را ارائه می‌دهد. و اگر حتی یکی از آنها `None` باشد، `None` را برمی‌گرداند.

ابتدا در اینجا یک مثال `bool` برای کمک به تصور کردن وضعیت را ببینیم. می‌توانید ببینید که اگر از `&&` (و) استفاده کنید، حتی یک `false` همه وضعیت را `false` می‌کند.

```rust
fn main() {
    let one = true;
    let two = false;
    let three = true;
    let four = true;

    println!("{}", one && three); // prints true
    println!("{}", one && two && three && four); // prints false
}
```


این همان چیزی است که با `.and()` داریم. تصور کنید ما پنج عملیات انجام می‌دهیم و نتایج را در یک `Vec<Option<&str>>` ثبت می‌کنیم. اگر عملیات موفق بود، `Some("success!")` را به عنوان نتیجه و اگر نه `None`. سپس این 5 عملیات را دو بار دیگر هم انجام می‌دهیم. و آن‌ها را هم به همین ترتیب در 2 وکتور دیگر ذخیره می‌کنیم. و در پایان از `.and()` استفاده می‌کنیم تا فقط اندیس‌هایی را که همیشه `Some` دریافت کرده‌اند نشان دهیم.

```rust
fn main() {
    let first_try = vec![Some("success!"), None, Some("success!"), Some("success!"), None];
    let second_try = vec![None, Some("success!"), Some("success!"), Some("success!"), Some("success!")];
    let third_try = vec![Some("success!"), Some("success!"), Some("success!"), Some("success!"), None];

    for i in 0..first_try.len() {
        println!("{:?}", first_try[i].and(second_try[i]).and(third_try[i]));
    }
}
```

این چاپ می‌شود:

```text
None
None
Some("success!")
Some("success!")
None
```

اولین مورد (اندیس 0) `None` است زیرا اندیس 0 در `second_try` یک `None` است. مورد دوم هم `None` است زیرا اندیس 1 در `first_try` هم `None` است. مورد بعدی `Some("success!")` است زیرا  هیچکدام از وکتورهای `first_try` یا `second try` یا `third_try` در اندیس 2 `None` را ثبت نکرده‌اند.

### any و all
استفاده از `.any()` و `.all()` در تکرارکننده‌ها بسیار آسان است. آنها بسته به ورودی شما یک `bool` برمی‌گردانند. در این مثال ما یک vec بسیار بزرگ (حدود 20000 مورد) با تمام کاراکترهای `a` تا `働` می‌سازیم. سپس یک تابع ایجاد می‌کنیم تا بررسی کنیم که آیا یک کاراکتر در داخل آن وجود دارد یا خیر.

و بعد از آن یک vec کوچک‌تر می‌سازیم و از آن می‌پرسیم که آیا تماما الفبایی است؟ (با متد `.is_alphabetic()`). همچنین از آن می‌پرسیم که آیا همه کاراکترها کمتر از کاراکتر کره‌ای «행» هستند؟

همچنین، توجه داشته باشید که باید از یک مشخصه reference(یعنی یک `&`) در نام متغیر ورودی closure استفاده کنید، زیرا `.iter()` یک reference(`&`) به ما می‌دهد و برای مقایسه با یک `&` دیگر به یک `&` نیاز دارید.

```rust
fn in_char_vec(char_vec: &Vec<char>, check: char) {
    println!("Is {} inside? {}", check, char_vec.iter().any(|&char| char == check));
}

fn main() {
    let char_vec = ('a'..'働').collect::<Vec<char>>();
    in_char_vec(&char_vec, 'i');
    in_char_vec(&char_vec, '뷁');
    in_char_vec(&char_vec, '鑿');

    let smaller_vec = ('A'..'z').collect::<Vec<char>>();
    println!("All alphabetic? {}", smaller_vec.iter().all(|&x| x.is_alphabetic()));
    println!("All less than the character 행? {}", smaller_vec.iter().all(|&x| x < '행'));
}
```

خروجی:

```text
Is i inside? true
Is 뷁 inside? false
Is 鑿 inside? false
All alphabetic? false
All less than the character 행? true
```

به هر حال، `.any()` فقط تا زمانی که یک مورد منطبق را پیدا کند به بررسی ادامه می‌دهد و با پیدا کردن اولین پاسخ متوقف می‌شود. اگر مطابقتی پیدا کرده باشد، همه آیتم‌های باقی‌مانده را بررسی نمی‌کند.

### rev
اگر می‌خواهید از `.any()` در `Vec` استفاده کنید، و در وضعیت قابل پیش‌بینی که کنترل چیدمان آیتم‌ها را کاملا در اختیار دارید هستید، ممکن است ایده‌ی خوبی باشد که آیتم‌هایی را که ممکن است به مطابقتی که در نظر دارید شبیه باشند، در نزدیکی قسمت جلویی قرار دهید. یا اگر فکر می‌کنید در نزدیکی قسمت پشتی جایشان بهتر است، می توانید از `.rev()` بعد از `.iter()` برای معکوس کردن تکرار کننده استفاده کنید. در اینجا یک مثال برای این توضیحاتی که گفتیم را برای یک vec نمونه داریم:

```rust
fn main() {
    let mut big_vec = vec![6; 1000];
    big_vec.push(5);
}
```

این `Vec` دارای 1000 `6` و به دنبال آن یک `5` است. بیایید تصور کنیم که می‌خواهیم از `.any()` استفاده کنیم تا ببینیم آیا این vec حاوی 5 است یا نه. ابتدا مطمئن شویم که `.rev()` را اعمال کرده‌ایم. به یاد داشته باشید، یک `Iterator` همیشه متد `.next()` را دارد که به شما امکان می‌دهد هر بار کاری را که انجام می‌دهد آن‌را بررسی کنید.

```rust
fn main() {
    let mut big_vec = vec![6; 1000];
    big_vec.push(5);

    let mut iterator = big_vec.iter().rev();
    println!("{:?}", iterator.next());
    println!("{:?}", iterator.next());
}
```

چاپ می‌کند:

```text
Some(5)
Some(6)
```

همه چیز درست است: ابتدا یک `Some(5)`(آخرین آیتم) و سپس 1000 `Some(6)` به دنبال آن. بنابراین می توانیم این کد را بنویسیم:

```rust
fn main() {
    let mut big_vec = vec![6; 1000];
    big_vec.push(5);

    println!("{:?}", big_vec.iter().rev().any(|&number| number == 5));
}
```

و چون `.rev()` است، فقط یک بار `.next()` را فراخوانی می‌کند و متوقف می‌شود. در حالی‌که اگر از `.rev()` استفاده نکرده بودیم، قبل از توقف `.next()` را 1001 بار فراخوانی می‌کرد. این کد آن را نشان می‌دهد:

```rust
fn main() {
    let mut big_vec = vec![6; 1000];
    big_vec.push(5);

    let mut counter = 0; // Start counting
    let mut big_iter = big_vec.into_iter(); // Make it an Iterator

    loop {
        counter +=1;
        if big_iter.next() == Some(5) { // Keep calling .next() until we get Some(5)
            break;
        }
    }
    println!("Final counter is: {}", counter);
}
```

چاپ می‌کند: `Final counter is: 1001`، بنابراین می‌دانیم که باید 1001 بار `.next()` را فراخوانی می‌کرده تا اینکه 5 را پیدا کند.

### find و position
‫`.find()` به شما می‌گوید که آیا تکرارکننده چیزی را دارد یا نه، و `.position()` به شما می‌گوید که کجاست. `.find()` با `.any()` متفاوت است زیرا یک `Option` با مقدار داخل (یا `None`) برمی‌گرداند. در همین حال، `.position()` نیز یک `Option` با شماره ایندکس موقعیت یا `None` است. به عبارت دیگر:

- ‫`.find()`: «سعی خواهم کرد آن را برای شما پیدا کنم»
- ‫`.position()`: «سعی خواهم کرد مکانش را برایتان پیدا کنم»

در اینجا یک مثال ساده را می‌بینیم:

```rust
fn main() {
    let num_vec = vec![10, 20, 30, 40, 50, 60, 70, 80, 90, 100];

    println!("{:?}", num_vec.iter().find(|&number| number % 3 == 0)); // find takes a reference, so we give it &number
    println!("{:?}", num_vec.iter().find(|&number| number * 2 == 30));

    println!("{:?}", num_vec.iter().position(|&number| number % 3 == 0));
    println!("{:?}", num_vec.iter().position(|&number| number * 2 == 30));

}
```

این را چاپ می‌کند:

```text
Some(30) // This is the number itself
None // No number inside times 2 == 30
Some(2) // This is the position
None
```

### cycle
با `.cycle()` می توانید یک حلقه تکرار کننده ایجاد کنید که برای همیشه تکرار می‌شود. این نوع تکرار کننده به خوبی با `.zip()` کار می‌کند تا چیزی جدید ایجاد کند، مانند این مثال که `Vec<(i32, &str)>` ایجاد می‌کند:

```rust
fn main() {
    let even_odd = vec!["even", "odd"];

    let even_odd_vec = (0..6)
        .zip(even_odd.into_iter().cycle())
        .collect::<Vec<(i32, &str)>>();
    println!("{:?}", even_odd_vec);
}
```

اگرچه `.cycle()` ممکن است هرگز به پایان نرسد، اما تکرار کننده دیگر یعنی `zip` تنها شش بار اجرا می‌شود. این بدان معناست که تکرار کننده ساخته شده توسط `.cycle()` بعد از آن دیگر یک فراخوانی `.next()` دریافت نمی‌کند، بنابراین پس از شش بار تکرار به پایان می‌رسد. خروجی این است:

```
[(0, "even"), (1, "odd"), (2, "even"), (3, "odd"), (4, "even"), (5, "odd")]
```

### skip و take
چیزی مشابه را می توان با محدوده‌ای که پایانی ندارد انجام داد. اگر محدوده را `0..` تعریف کنید، محدوده‌ای ایجاد می‌کنید که هرگز متوقف نمی‌شود. شما می‌توانید به راحتی این کار را بکنید:

```rust
fn main() {
    let ten_chars = ('a'..).take(10).collect::<Vec<char>>();
    let skip_then_ten_chars = ('a'..).skip(1300).take(10).collect::<Vec<char>>();

    println!("{:?}", ten_chars);
    println!("{:?}", skip_then_ten_chars);
}
```

هر دو از بین یک لیست بزرگ از تمام کاراکترهای زبانی، ده کاراکتر را چاپ می‌کنند، اما دومی 1300 جایگاه اول را رد کرده و ده حرف را به زبان ارمنی چاپ می کند.

```
['a'، 'b'، 'c'، 'd'، 'e'، 'f'، 'g'، 'h'، 'i'، 'j']
['յ', 'ն', 'շ', 'ո', 'չ', 'պ', 'ջ', 'ռ', 'ս', 'վ']
```

### fold
یکی دیگر از متدهای محبوب `.fold()` نام دارد. از این برای جمع کردن آیتم‌ها در یک تکرار کننده استفاده می‌شود، اما می‌توانید کارهای بیشتری نیز با آن انجام دهید. تا حدودی شبیه `.for_each()` است. در `.fold()`، ابتدا یک مقدار پایه (مثلا اگر می‌خواهید آیتم‌ها را با هم جمع کنید، 0)، سپس یک کاما، سپس closure را اضافه می‌کنید. closure دو مورد به شما می‌دهد: «مقدار محاسبه شده تا کنون» و «آیتم بعدی». بیایید ابتدا یک مثال ساده را بررسی کنیم، در این مثال از `.fold()` را برای جمع کردن تمام اعداد یک لیست با یکدیگر استفاده می‌کنیم.

```rust
fn main() {
    let some_numbers = vec![9, 6, 9, 10, 11];

    println!("{}", some_numbers
        .iter()
        .fold(0, |total_so_far, next_number| total_so_far + next_number)
    );
}
```

بنابراین:

- در مرحله 1 کار با عدد پایه 0 برای متغیر `total_so_far` و `next_number` یا همان آیتم بعدی(در این مرحله اولین آیتم، اندیس 0) شروع می‌شود و این ۲ را با هم جمع می‌کند: 9 را برمی‌گرداند.
- در تکرار بعدی آن 9 را می‌گیرد و با عدد بعدی، یعنی 6 جمع می‌کند: 15 را برمی‌گرداند.
- سپس آن 15 را می گیرد و با 9 جمع می‌کند: 24 را برمی‌گرداند.
- سپس آن 24 و 10 را جمع می‌کند: 34 را برمی‌گرداند.
- در نهایت آن 34 را می‌گیرد و با 11 جمع می‌کند: 45 را برمی‌گرداند. این آخرین اندیس بود پس `45` چاپ خواهد شد.


اما لازم نیست که از `.fold()` فقط برای جمع کردن چیزها استفاده کنیم. در این مثال یک `String` می‌سازیم. هر کاراکتر را می‌گیریم و یک `-` آن اضافه می‌کنیم.

```rust
fn main() {
    let a_string = "I don't have any dashes in me.";

    println!(
        "{}",
        a_string
            .chars() // Now it's an iterator
            .fold("-".to_string(), |mut string_so_far, next_char| { // Start with a String "-". Bring it in as mutable each time along with the next char
                string_so_far.push(next_char); // Push the char on, then '-'
                string_so_far.push('-');
                string_so_far} // Don't forget to pass it on to the next loop
            ));
}
```

این را چاپ می‌کند:

```text
-I- -d-o-n-'-t- -h-a-v-e- -a-n-y- -d-a-s-h-e-s- -i-n- -m-e-.-
```


این‌ها هم چند متد راحت دیگر هستند:

### take_while
‫`.take_while()` که تا زمانی که از حلقه `true` برگردانده شود، تکرار حلقه‌ی یک `iterator`(تکرارکننده) را ادامه می‌دهد.(برای مثال، `take while x > 5`)

### cloned
‫`.cloned()` که یک کلون در داخل تکرار کننده ایجاد می‌کند. این یک reference را به یک مقدار تبدیل می کند.

### by_ref
‫`.by_ref()` که باعث می شود تکرار کننده یک reference بگیرد. این خوب است برای این‌که مطمئن شوید پس از استفاده از `Vec` یا چیزی شبیه به آن می‌توانید یک تکرارکننده بسازید.

### map_while و skip_while
بسیاری از متدهای`_while` دیگر: `.skip_while()`، `.map_while()` و غیره.

### sum
‫`.sum()`: فقط همه چیز را با هم جمع می‌کند.


### chunks و windows
‫`.chunks()` و `.windows()` دو راه برای برش یک وکتور به اندازه دلخواه هستند. اندازه دلخواه را داخل پرانتز قرار می‌دهید. فرض کنید یک وکتور با 10 آیتم دارید و یک لیست 3تایی از آن‌ها می‌خواهید. به این صورت عمل می‌کند:

- ‫`.chunks(3)` به شما چهار برش می دهد: `[0، 1، 2]`، سپس `[3، 4، 5]`، سپس `[6، 7، 8]` و در نهایت `[9]`. همان‌طور که میبینید سعی خواهد کرد برش‌هایی شامل سه آیتم بسازد، اما اگر سه آیتم باقی نمانده باشد، وحشت نمی‌کند. فقط آنچه را که باقی مانده به شما می‌دهد.

- ‫`.windows(3)` ابتدا برشی از `[0، 1، 2]` را به شما می‌دهد. سپس یک اندیس جلو می‌رود و به شما `[1، 2، 3]` را می‌دهد. این کار را انجام می‌دهد تا در نهایت به آخرین برش سه‌تایی برسد و متوقف شود.

حالا بیایید آنها را روی یک وکتور ساده از اعداد استفاده کنیم:

```rust
fn main() {
    let num_vec = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 0];

    for chunk in num_vec.chunks(3) {
        println!("{:?}", chunk);
    }
    println!();
    for window in num_vec.windows(3) {
        println!("{:?}", window);
    }
}
```

این را چاپ می‌کند:

```text
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
[0]

[1, 2, 3]
[2, 3, 4]
[3, 4, 5]
[4, 5, 6]
[5, 6, 7]
[6, 7, 8]
[7, 8, 9]
[8, 9, 0]
```

به هر حال، `.chunks()` اگر چیزی به آن ندهید وحشت می‌کند. شما می‌توانید `.chunks(1000)` را برای وکتوری با تنها یک آیتم بنویسید، اما نمی‌توانید برای لیستی با طول بزرگتر از 0 بنویسید `.chunks()`.


### match_indices
‫`.match_indices()` به شما امکان می دهد همه چیز را از داخل یک `String` یا `&str` که با ورودی شما مطابقت دارد بیرون بیاورید و ایندکس را نیز به شما می‌دهد. شبیه `.enumerate()` است و یک تاپل را با دو آیتم برمی‌گرداند.

```rust
fn main() {
    let rules = "Rule number 1: No fighting. Rule number 2: Go to bed at 8 pm. Rule number 3: Wake up at 6 am.";
    let rule_locations = rules.match_indices("Rule").collect::<Vec<(_, _)>>(); // This is Vec<usize, &str> but we just tell Rust to do it
    println!("{:?}", rule_locations);
}
```

این را چاپ می‌کند:

```text
[(0, "Rule"), (28, "Rule"), (62, "Rule")]
```


### peek و peekable
‫`.peekable()` به شما امکان می‌دهد یک تکرارکننده بسازید که در آن بتوانید آیتم بعدی را ببینید. مانند فراخوانی `.next()` است (یک `Option` برمی‌گرداند) با این تفاوت که تکرار کننده حرکت نمی‌کند، بنابراین می‌توانید هر چند بار که می خواهید از آن استفاده کنید در حالی که هنوز در همان اندیس قبلی ایستاده‌اید. شما در واقع می‌توانید به آن به عنوان یک «توقف پذیر» فکر کنید، زیرا می‌توانید تا زمانی که بخواهید متوقف بمانید. بیایید مثالی را ببینیم برای استفاده از `.peek()` سه بار برای هر آیتم. می‌توانیم تا زمانی که از `.next()` برای رفتن به مورد بعدی استفاده کنیم همچنان از `.peek()` استفاده کنیم.

```rust
fn main() {
    let just_numbers = vec![1, 5, 100];
    let mut number_iter = just_numbers.iter().peekable(); // This actually creates a type of iterator called Peekable

    for _ in 0..3 {
        println!("I love the number {}", number_iter.peek().unwrap());
        println!("I really love the number {}", number_iter.peek().unwrap());
        println!("{} is such a nice number", number_iter.peek().unwrap());
        number_iter.next();
    }
}
```

این چاپ می‌شود:

```text
I love the number 1
I really love the number 1
1 is such a nice number
I love the number 5
I really love the number 5
5 is such a nice number
I love the number 100
I really love the number 100
100 is such a nice number
```

در اینجا مثال دیگری خواهیم داشت که در آن از `.peek()` برای مطابقت با یک آیتم استفاده می‌کنیم. پس از اتمام استفاده از آن، `.next()` را فراخوانی می کنیم.


```rust
fn main() {
    let locations = vec![
        ("Nevis", 25),
        ("Taber", 8428),
        ("Markerville", 45),
        ("Cardston", 3585),
    ];
    let mut location_iter = locations.iter().peekable();
    while location_iter.peek().is_some() {
        match location_iter.peek() {
            Some((name, number)) if *number < 100 => { // .peek() gives us a reference so we need *
                println!("Found a hamlet: {} with {} people", name, number)
            }
            Some((name, number)) => println!("Found a town: {} with {} people", name, number),
            None => break,
        }
        location_iter.next();
    }
}
```

این را چاپ می‌کند:

```text
Found a hamlet: Nevis with 25 people
Found a town: Taber with 8428 people
Found a hamlet: Markerville with 45 people
Found a town: Cardston with 3585 people
```

در نهایت، یک مثال دیگر که در آن از `.match_indices()` نیز استفاده می‌کنیم. در این مثال، بسته به تعداد کاراکترهای فاصله موجود در `&str`، نام‌ها را در یک `struct` قرار می‌دهیم.

```rust
#[derive(Debug)]
struct Names {
    one_word: Vec<String>,
    two_words: Vec<String>,
    three_words: Vec<String>,
}

fn main() {
    let vec_of_names = vec![
        "Caesar",
        "Frodo Baggins",
        "Bilbo Baggins",
        "Jean-Luc Picard",
        "Data",
        "Rand Al'Thor",
        "Paul Atreides",
        "Barack Hussein Obama",
        "Bill Jefferson Clinton",
    ];

    let mut iter_of_names = vec_of_names.iter().peekable();

    let mut all_names = Names { // start an empty Names struct
        one_word: vec![],
        two_words: vec![],
        three_words: vec![],
    };

    while iter_of_names.peek().is_some() {
        let next_item = iter_of_names.next().unwrap(); // We can use .unwrap() because we know it is Some
        match next_item.match_indices(' ').collect::<Vec<_>>().len() { // Create a quick vec using .match_indices and check the length
            0 => all_names.one_word.push(next_item.to_string()),
            1 => all_names.two_words.push(next_item.to_string()),
            _ => all_names.three_words.push(next_item.to_string()),
        }
    }

    println!("{:?}", all_names);
}
```

خروجی ما این خواهد بود:

```text
Names { one_word: ["Caesar", "Data"], two_words: ["Frodo Baggins", "Bilbo Baggins", "Jean-Luc Picard", "Rand Al\'Thor", "Paul Atreides"], three_words:
["Barack Hussein Obama", "Bill Jefferson Clinton"] }
```


