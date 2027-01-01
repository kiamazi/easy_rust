# Arc

یادتان هست که برای دادن یک متغیر به بیش از یک مالک از `Rc` استفاده کردیم. حالا اگر همین کار را بخواهیم برای thread(رشته‌ها) انجام دهیم، به یک `Arc` نیاز داریم. `Arc` مخفف «atomic reference counter» به معنای «شمارگر ارجاع اتمی» است. اتمی به این معنی که از پردازنده کامپیوتر استفاده می‌کند. و کارکرد آن به این شکل است که باعث می‌شود نوشتن روی متغیرها در هرزمان فقط یک‌بار مجاز باشد، و فقط توسط یک thread در یک‌زمان اجازه ثبت یا تغییر متغیر داده می‌شود و threadهای دیگر باید صبر کنند تا متغیر آزاد شود. این مهم است زیرا اگر دو رشته‌پردازش‌گر به طور همزمان داده‌ها را بنویسند، نتیجه اشتباهی خواهید گرفت. برای مثال، تصور کنید اگر بتوانید این کار را در Rust انجام دهید:

```rust
// 🚧
let mut x = 10;

for i in 0..10 { // Thread 1
    x += 1
}
for i in 0..10 { // Thread 2
    x += 1
}
```

اگر Thread 1 و Thread 2 با هم شروع شوند، شاید این اتفاق بیفتد:

- ‫Thread 1 می‌بیند متغیر برابر 10 است، با 1 جمع می‌کند و 11 را روی متغیر می‌نویسد. سپس Thread 2 می‌بیند مقدار برابر 11 است، می‌نویسد 12. تا اینجا مشکلی وجود ندارد.
- ‫Thread 1 مقدار 12 را می‌بیند. در همان زمان، Thread 2 هم متغیر را می‌خواند و 12 را می‌بیند. Thread 1 مقدار 13 را می‌نویسد. و از آنجایی که ارتباطی با Thread 2 ندارد و از هم بی‌خبر هستند، پس Thread 2 هم همان 13 را می‌نویسد. اکنون ما 13 را داریم، اما باید 14 باشد. این یک مشکل بزرگ است.

یک `Arc` از پردازنده استفاده می‌کند تا مطمئن شود که این اتفاق نمی‌افتد، بنابراین این روشی است که باید زمانی که با بیش از یک رشته‌ی پردازشی(thread) سر و کار دارید استفاده کنید. هرچند اگر تنها یک رشته داشته باشید، از آنجایی که با مشکل تداخل بین رشته‌ها روبرو نیستید، شاید `Arc` بهترین گزینه نباشد، زیرا `Rc` کمی سریع‌تر است.

با این حال، نمی‌توانید داده‌ها را فقط با `Arc` تغییر دهید. بنابراین داده‌ها را در یک `Mutex` قرار می‌دهید، و سپس `Mutex` را در یک `Arc` می‌پیچید.

حالا بیایید از `Mutex` در داخل `Arc` برای تغییر مقدار یک عدد استفاده کنیم. ابتدا یک thread راه‌اندازی می‌کنیم:

```rust
fn main() {

    let handle = std::thread::spawn(|| {
        println!("The thread is working!") // Just testing the thread
    });

    handle.join().unwrap(); // Make the thread wait here until it is done
    println!("Exiting the program");
}
```

تا اینجا فقط چاپ شده است:

```text
The thread is working!
Exiting the program
```

خوب حالا بیایید آن را در یک حلقه `for` در بازه‌ی `0..5` قرار دهیم:

```rust
fn main() {

    let handle = std::thread::spawn(|| {
        for _ in 0..5 {
            println!("The thread is working!")
        }
    });

    handle.join().unwrap();
    println!("Exiting the program");
}
```

این هم کار می‌کند. موارد زیر را دریافت می‌کنیم:

```text
The thread is working!
The thread is working!
The thread is working!
The thread is working!
The thread is working!
Exiting the program
```

حالا بیایید یک thread دیگر بسازیم. هر دو رشته کاری مشابه را انجام می‌دهند. می‌بینید که threadها هم‌زمان کار می‌کنند. اگر کد زیر را چندین بار اجرا کنید، خواهید دید که گاهی اوقات ابتدا می‌گوید `Thread 1 is working!`، اما گاهی اوقات `Thread 2 is working!` اول است. به این می گویند **concurrency** یا **هم‌زمانی** که به معنای «اجرا شدن هم‌زمان، کنار هم‌دیگر» است.

```rust
fn main() {

    let thread1 = std::thread::spawn(|| {
        for _ in 0..5 {
            println!("Thread 1 is working!")
        }
    });

    let thread2 = std::thread::spawn(|| {
        for _ in 0..5 {
            println!("Thread 2 is working!")
        }
    });

    thread1.join().unwrap();
    thread2.join().unwrap();
    println!("Exiting the program");
}
```

یکی از این‌ها چاپ خواهد شد:

```text
Thread 1 is working!
Thread 1 is working!
Thread 1 is working!
Thread 1 is working!
Thread 1 is working!
Thread 2 is working!
Thread 2 is working!
Thread 2 is working!
Thread 2 is working!
Thread 2 is working!
Exiting the program

// --- یا ---

Thread 2 is working!
// ...
Thread 1 is working!
// ...
Exiting the program
```

اکنون می‌خواهیم مقدار `my_number` را تغییر دهیم. در حال حاضر `i32` است. ما آن را به `Arc<Mutex<i32>>` تغییر می‌دهیم: یک `i32` که می‌توان آن را تغییر داد و توسط `Arc` محافظت می‌شود.

```rust
// 🚧
let my_number = Arc::new(Mutex::new(0));
```

اکنون که این را داریم، می‌توانیم آن را clone کنیم. هر clone(شبیه‌سازی) می‌تواند به یک رشته مختلف برود. ما دو رشته داریم، بنابراین دو کلون می‌سازیم:

```rust
// 🚧
let my_number = Arc::new(Mutex::new(0));

let my_number1 = Arc::clone(&my_number); // This clone goes into Thread 1
let my_number2 = Arc::clone(&my_number); // This clone goes into Thread 2
```

اکنون که cloneهای امنی را به `my_number` متصل کرده‌ایم، می‌توانیم آن‌ها را بدون مشکل به threadهای دیگر انتقال دهیم(`move`).

```rust
use std::sync::{Arc, Mutex};

fn main() {
    let my_number = Arc::new(Mutex::new(0));

    let my_number1 = Arc::clone(&my_number);
    let my_number2 = Arc::clone(&my_number);

    let thread1 = std::thread::spawn(move || { // Only the clone goes into Thread 1
        for _ in 0..10 {
            *my_number1.lock().unwrap() +=1; // Lock the Mutex, change the value
        }
    });

    let thread2 = std::thread::spawn(move || { // Only the clone goes into Thread 2
        for _ in 0..10 {
            *my_number2.lock().unwrap() += 1;
        }
    });

    thread1.join().unwrap();
    thread2.join().unwrap();
    println!("Value is: {:?}", my_number);
    println!("Exiting the program");
}
```

برنامه چاپ می‌کند:

```text
Value is: Mutex { data: 20 }
Exiting the program
```

کار ما موفقیت آمیز بود.

حالا می‌توانیم دو رشته را در یک حلقه `for` به هم متصل کنیم و کد را کوچک‌تر کنیم.

ما باید handleها را  در یک متغیر ذخیره کنیم تا بتوانیم `.join()` را در خارج از حلقه فراخوانی کنیم. اگر این کار را در داخل حلقه انجام دهیم، قبل از شروع thread جدید، منتظر می‌ماند تا اولین thread تمام شود.

```rust
use std::sync::{Arc, Mutex};

fn main() {
    let my_number = Arc::new(Mutex::new(0));
    let mut handle_vec = vec![]; // JoinHandles will go in here

    for _ in 0..2 { // do this twice
        let my_number_clone = Arc::clone(&my_number); // Make the clone before starting the thread
        let handle = std::thread::spawn(move || { // Put the clone in
            for _ in 0..10 {
                *my_number_clone.lock().unwrap() += 1;
            }
        });
        handle_vec.push(handle); // save the handle so we can call join on it outside of the loop
                                 // If we don't push it in the vec, it will just die here
    }

    handle_vec.into_iter().for_each(|handle| handle.join().unwrap()); // call join on all handles
    println!("{:?}", my_number);
}
```

در نهایت `Mutex { data: 20 }` را چاپ می‌کند.

این پیچیده به نظر می رسد اما `Arc<Mutex<SomeType>>>` خیلی در Rust استفاده می‌شود، پس نگران نباشید، آن‌قدر آن‌را خواهید دید که برایتان طبیعی می‌شود. همچنین، همیشه می‌توانید کد خود را تمیزتر کنید. در ادامه همین کد را با یک عبارت `use` و دو تابع دیگر داریم. توابع کار جدیدی انجام نمی‌دهند، اما برای تمیز شدن و راحت‌تر خواندن کد، خط‌هایی از کد را از `main()` خارج می‌کنند. اگر خواندن مثال قبلی سخت است، می‌توانیم کد آن را شبیه به این بازنویسی کنیم:

```rust
use std::sync::{Arc, Mutex};
use std::thread::spawn; // Now we just write spawn

fn make_arc(number: i32) -> Arc<Mutex<i32>> { // Just a function to make a Mutex in an Arc
    Arc::new(Mutex::new(number))
}

fn new_clone(input: &Arc<Mutex<i32>>) -> Arc<Mutex<i32>> { // Just a function so we can write new_clone
    Arc::clone(&input)
}

// Now main() is easier to read
fn main() {
    let mut handle_vec = vec![]; // each handle will go in here
    let my_number = make_arc(0);

    for _ in 0..2 {
        let my_number_clone = new_clone(&my_number);
        let handle = spawn(move || {
            for _ in 0..10 {
                let mut value_inside = my_number_clone.lock().unwrap();
                *value_inside += 1;
            }
        });
        handle_vec.push(handle);    // the handle is done, so put it in the vector
    }

    handle_vec.into_iter().for_each(|handle| handle.join().unwrap()); // Make each one wait

    println!("{:?}", my_number);
}
```


