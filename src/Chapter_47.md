# پردازش موازی [یا] رشته‌های چندگانه (Multiple threads)


## استفاده از هسته‌های بیشتر
اگر از چندین رشته استفاده کنید، می‌توانید چندین کار را همزمان انجام دهید. کامپیوترهای مدرن بیش از یک هسته دارند، بنابراین می‌توانند بیش از یک کار را همزمان انجام دهند و Rust به شما امکان استفاده از آنها را می‌دهد. Rust از رشته‌هایی استفاده می کند که به آنها «OS threads» یا «رشته‌های سیستم‌عامل» می‌گویند. رشته سیستم‌عامل به این معنی است که سیستم‌عامل رشته‌ی پردازش را روی یک هسته متفاوت ایجاد می‌کند.(بعضی از زبان های دیگر از «green threads» یا «رشته‌های سبز» استفاده می‌کنند که قدرت کمتری دارند).


شما رشته‌هایی را با `std::thread::spawn` ایجاد می‌کنید و سپس یک closure می‌سازید تا به آن بگویید چه کاری انجام دهد. thread(رشته)ها جالب هستند زیرا همزمان اجرا می‌شوند و می‌توانید آن را تست کنید تا ببینید چه اتفاقی می‌افتد. در اینجا یک مثال ساده داریم:

```rust
fn main() {
    std::thread::spawn(|| {
        println!("I am printing something");
    });
}
```

اگر این را اجرا کنید، هر بار متفاوت خواهد بود. گاهی اوقات چاپ می شود و گاهی اوقات چاپ نمی‌شود(این به سرعت کامپیوتر شما بستگی دارد). به این دلیل که گاهی اوقات `main()` قبل از اتمام رشته تمام می‌شود. و هنگامی که `main()` به پایان رسید، برنامه به پایان می‌رسد. مشاهده این مورد در حلقه `for` آسانتر است:

```rust
fn main() {
    for _ in 0..10 { // set up ten threads
        std::thread::spawn(|| {
            println!("I am printing something");
        });
    }   // Now the threads start.
}       // How many can finish before main() ends here?
```

معمولا حدود چهار رشته قبل از پایان‌های `main` چاپ می‌شوند، اما همیشه متفاوت است. اگر کامپیوتر شما سریع‌تر است، ممکن است هیچ‌کدام را چاپ نکند. همچنین، گاهی اوقات رشته‌ها وحشت می‌کنند:

```text
thread 'thread 'I am printing something
thread '<unnamed><unnamed>thread '' panicked at '<unnamed>I am printing something
' panicked at 'thread '<unnamed>cannot access stdout during shutdown' panicked at '<unnamed>thread 'cannot access stdout during
shutdown
```

این خطا زمانی است که thread سعی می‌کند کاری را درست در زمانی که برنامه در حال خاموش شدن است انجام دهد.

می‌توانید چیزی به کامپوتر بگویید تا فورا خاموش نشود:

```rust
fn main() {
    for _ in 0..10 {
        std::thread::spawn(|| {
            println!("I am printing something");
        });
    }
    for _ in 0..1_000_000 { // make the program declare "let x = 9" one million times
                            // It has to finish this before it can exit the main function
        let _x = 9;
    }
}
```

## JoinHandle
برنامه را به اندازه کافی معطل می‌کنیم که مطمین باشیم thread ها کارشان را به پایان می‌رسانند. اما این یک راه احمقانه برای دادن زمان به threadها برای اتمام است. راه بهتر این است که رشته‌ها را به یک متغیر متصل کنید. اگر `let` را اضافه کنید، یک `JoinHandle` ایجاد خواهید کرد. شما می توانید این را در تعریف `spawn` مشاهده کنید:

```text
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T,
    F: Send + 'static,
    T: Send + 'static,
```

‫(`f` یک closure است، ما بعدا یاد خواهیم گرفت که چگونه closureها را در تابع‌هایمان قرار دهیم)

بنابراین اکنون هر بار یک `JoinHandle` داریم.

```rust
fn main() {
    for _ in 0..10 {
        let handle = std::thread::spawn(|| {
            println!("I am printing something");
        });

    }
}
```

حالا `handle` یک `JoinHandle` است. با آن چه کنیم؟ ما از متدی به نام `.join()` استفاده می‌کنیم. این متد به این معنی است: «صبر کن تا تمام رشته‌ها تمام شوند»(منتظر می‌ماند تا threadها به آن بپیوندند). بنابراین اکنون فقط `handle.join()` را بنویسید و برنامه منتظر می‌ماند تا کار همه رشته‌ها تمام شود.

```rust
fn main() {
    for _ in 0..10 {
        let handle = std::thread::spawn(|| {
            println!("I am printing something");
        });

        handle.join(); // Wait for the threads to finish
    }
}
```

## انواع تایپ یک closure
اکنون با سه نوع closure آشنا خواهیم شد.آن‌ها عبارتند از:

- ‫`FnOnce`: کل مقدار را می‌گیرد
- ‫`FnMut`: یک reference قابل تغییر می‌گیرد
- ‫`Fn`: یک reference معمولی می‌گیرد

در صورت امکان، یک closure سعی می‌کند از `Fn` استفاده کند. اما اگر نیاز به تغییر مقدار داشته باشد از `FnMut` استفاده می‌کند و اگر لازم باشد کل مقدار را بگیرد، از `FnOnce` استفاده می‌کند. `FnOnce` نام خوبی است زیرا توضیح می‌دهد که چه کاری انجام می‌دهد: یک بار مقدار را می‌گیرد و دیگر نمی‌تواند دوباره آن را بگیرد.

به عنوان مثال:

```rust
fn main() {
    let my_string = String::from("I will go into the closure");
    let my_closure = || println!("{}", my_string);
    my_closure();
    my_closure();
}
```
می‌دانیم که `String` یک `Copy` نیست، پس `my_closure()` یک `Fn` است: یک reference را می‌گیرد.

اما اگر `my_string` را تغییر دهیم، `FnMut` خواهد بود.

```rust
fn main() {
    let mut my_string = String::from("I will go into the closure");
    let mut my_closure = || {
        my_string.push_str(" now");
        println!("{}", my_string);
    };
    my_closure();
    my_closure();
}
```

این چاپ می‌شود:

```text
I will go into the closure now
I will go into the closure now now
```

و اگر بر اساس مقدار کاری کنید، `FnOnce` خواهد بود.

```rust
fn main() {
    let my_vec: Vec<i32> = vec![8, 9, 10];
    let my_closure = || {
        my_vec
            .into_iter() // into_iter takes ownership
            .map(|x| x as u8) // turn it into u8
            .map(|x| x * 2) // multiply by 2
            .collect::<Vec<u8>>() // collect into a Vec
    };
    let new_vec = my_closure();
    println!("{:?}", new_vec);
}
```

ما بر اساس یک مقدار کاری کردیم، مقدار`my_vec` را گرفتیم، و به خاطر استفاده از `.into_iter()` مالکیت آن را منتقل کردیم پس در پایان بلوک کد closure این مقدار به پایان زندگی خود می‌رسد. بنابراین نمی‌توانیم `my_closure()` را بیش از یک بار اجرا کنیم. زیرا در دفعه دوم اجرا متغیر `my_vec` دیگر زنده نیست. دلیل این نام‌گذاری هم از همین‌جا می‌آید، این closure را فقط یک بار(Once) می‌توانیم اجرا کنیم.

## move
دوباره به موضوع اصلی برگردیم، threadها. بیایید سعی کنیم از یک مقدار از خارج از محدوده(scope) استفاده کنیم:

```rust
fn main() {
    let mut my_string = String::from("Can I go inside the thread?");

    let handle = std::thread::spawn(|| {
        println!("{}", my_string); // ⚠️
    });

    handle.join();
}
```

کامپایلر می‌گوید که این کد کار نمی‌کند.

```text
error[E0373]: closure may outlive the current function, but it borrows `my_string`, which is owned by the current function
  --> src\main.rs:28:37
   |
28 |     let handle = std::thread::spawn(|| {
   |                                     ^^ may outlive borrowed value `my_string`
29 |         println!("{}", my_string);
   |                        --------- `my_string` is borrowed here
   |
note: function requires argument type to outlive `'static`
  --> src\main.rs:28:18
   |
28 |       let handle = std::thread::spawn(|| {
   |  __________________^
29 | |         println!("{}", my_string);
30 | |     });
   | |______^
help: to force the closure to take ownership of `my_string` (and any other referenced variables), use the `move` keyword
   |
28 |     let handle = std::thread::spawn(move || {
   |                                     ^^^^^^^
```

این یک پیام طولانی است، اما مفید است: می‌گوید ``use the `move` keyword`` «از کلمه کلیدی `move` استفاده کنید». مشکل این است که ما می‌توانیم هر کاری بر روی `my_string` انجام دهیم، در حالی‌که رشته هم از آن استفاده می‌کند، اما مالک آن نیست. این ناامن خواهد بود.

بیایید چیز دیگری را امتحان کنیم که کار نمی‌کند:

```rust
fn main() {
    let mut my_string = String::from("Can I go inside the thread?");

    let handle = std::thread::spawn(|| {
        println!("{}", my_string); // now my_string is being used as a reference
    });

    std::mem::drop(my_string);  // ⚠️ We try to drop it here. But the thread still needs it.

    handle.join();
}
```

به نظر می‌رسد که باید مقدار را با `move` بگیریم. اکنون امن است:

```rust
fn main() {
    let mut my_string = String::from("Can I go inside the thread?");

    let handle = std::thread::spawn(move|| { // <-- MOVE
        println!("{}", my_string);
    });

    std::mem::drop(my_string);  // ⚠️ we can't drop, because handle has it. So this won't work

    handle.join();
}
```

‫`my_string` را نمی‌توانیم drop کنیم، چون handle هنوز آن‌را دارد. پس `std::mem::drop` را حذف می‌کنیم و کد ما دیگر مشکلی ندارد. `handle` متغیر `my_string` را می‌گیرد و کد ما امن است.

```rust
fn main() {
    let my_string = String::from("Can I go inside the thread?");

    let handle = std::thread::spawn(move|| { // <-- MOVE
        println!("{}", my_string);
    });

    handle.join().unwrap();
}
```

فقط به یاد داشته باشید: اگر به یک مقدار در یک thread از خارج از thread نیاز دارید، باید از `move` استفاده کنید.


