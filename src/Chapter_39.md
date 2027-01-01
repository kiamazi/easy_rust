# تغییرپذیری داخلی

## سلول (Cell)

**تغییرپذیری داخلی** یعنی داشتن کمی تغییرپذیری در داخل. به یاد دارید که چگونه در Rust باید برای تغییر یک متغیر از `mut` استفاده می‌کردیم؟ اما راه‌هایی برای تغییر آنها بدون `mut` هم وجود دارد. این به لطف راه‌هایی است که Rust دارد تا به شما اجازه دهد با خیال راحت مقادیر داخل یک struct تغییر ناپذیر را تغییر دهید. هر یک از این راه‌ها از قوانینی پیروی می‌کند که اطمینان حاصل می‌کند که تغییر مقادیر همچنان ایمن است.

ابتدا، اجازه دهید به یک مثال ساده نگاه کنیم که در آن ما می‌خواهیم یک `struct` به نام `PhoneModel` را با چندین فیلد بسازیم:

```rust
struct PhoneModel {
    company_name: String,
    model_name: String,
    screen_size: f32,
    memory: usize,
    date_issued: u32,
    on_sale: bool,
}

fn main() {
    let super_phone_3000 = PhoneModel {
        company_name: "YY Electronics".to_string(),
        model_name: "Super Phone 3000".to_string(),
        screen_size: 7.5,
        memory: 4_000_000,
        date_issued: 2020,
        on_sale: true,
    };

}
```

بهتر است فیلدهای `PhoneModel` تغییرناپذیر باشند، زیرا نمی‌خواهیم داده‌ها تغییر کنند. برای مثال `date_issued`(تاریخ ساخت) و `screen_size`(اندازه صفحه) هرگز تغییر نمی‌کنند.

اما اینجا یک فیلد به نام `on_sale`(موجود برای فروش) هم وجود دارد. یک مدل تلفن در ابتدای تولید برای فروش موجود است؟ پاسخ: `true`، اما بعد از مدتی شرکت فروش آن را متوقف می‌کند. آیا می‌توانیم فقط این یک فیلد را قابل تغییر کنیم؟ چون نمی‌خواهیم `let mut super_phone_3000` بنویسیم چرا که اگر این کار را انجام دهیم، آنگاه همه فیلدها تغییرپذیر خواهند شد.

‫Rust راه‌های زیادی برای ایجاد امکان تغییرپذیری ایمن در داخل چیزی دارد که تغییر ناپذیر است. ساده ترین راه `Cell`(سلول) نام دارد. ابتدا از `use std::cell::Cell` استفاده می‌کنیم تا بتوانیم هر بار به جای `std::cell::Cell` فقط بنویسیم `Cell`.

سپس `on_sale: bool` را به `on_sale: Cell<bool>` تغییر می‌دهیم. حالا این یک bool نیست: یک `Cell` است که یک `bool` را در خود جای می‌دهد.

‫`Cell` متدی به نام `.set()` دارد که می‌توانید با آن مقدار را تغییر دهید. ما از `.set()` برای تغییر `on_sale` از `true` به `false` استفاده می‌کنیم.

```rust
use std::cell::Cell;

struct PhoneModel {
    company_name: String,
    model_name: String,
    screen_size: f32,
    memory: usize,
    date_issued: u32,
    on_sale: Cell<bool>,
}

fn main() {
    let super_phone_3000 = PhoneModel {
        company_name: "YY Electronics".to_string(),
        model_name: "Super Phone 3000".to_string(),
        screen_size: 7.5,
        memory: 4_000_000,
        date_issued: 2020,
        on_sale: Cell::new(true),
    };

    // 10 years later, super_phone_3000 is not on sale anymore
    super_phone_3000.on_sale.set(false);
}
```

‫«Cell» برای همه تایپ‌ها کار می‌کند، اما برای کپی تایپ‌های ساده(copy Types) بهترین کارکرد را دارد زیرا مقادیر را بر می‌گرداند و نه referenceها را. برای مثال، `Cell` متدی به نام `get()` برای گرفتن مقدار ذخیره شده دارد که فقط روی تایپ‌های کپی کار می‌کند.

راه دیگری که می‌توانید استفاده کنید، RefCell است.

## RefCell

‫`RefCell` روش دیگری برای تغییر مقادیر بدون نیاز به اعلام `mut` است. این در واقع مخفف «reference cell» است و مانند `Cell` عمل می‌کند اما به جای کپی از referenceها استفاده می‌کند.

بیایید یک مثال را ببینیم، ما یک struct به نام `User` ایجاد خواهیم کرد. تا اینجا می توانید ببینید که شبیه به `Cell` است:

```rust
use std::cell::RefCell;

#[derive(Debug)]
struct User {
    id: u32,
    year_registered: u32,
    username: String,
    active: RefCell<bool>,
    // Many other fields
}

fn main() {
    let user_1 = User {
        id: 1,
        year_registered: 2020,
        username: "User 1".to_string(),
        active: RefCell::new(true),
    };

    println!("{:?}", user_1.active);
}
```

که `RefCell { value: true }` را چاپ می‌کند.

متدهای زیادی برای کار با RefCell وجود دارد. دو مورد از آنها `.borrow()` و `.borrow_mut()` هستند. با این متدها می‌توانید همان کاری را که با `&` و `&mut` انجام می‌دهید را انجام دهید. قوانین یکسان است:

- قرض گرفتن زیاد مشکلی ندارد،
- یک قرض قابل‌تغییر مشکلی ندارد،
- اما قابل‌تغییر و تغییر‌ناپذیر با هم، مشکل دارد و خوب نیست.

تغییر مقدار در RefCell بسیار آسان است:

```rust
// 🚧
user_1.active.replace(false);
println!("{:?}", user_1.active);
```

و متدهای بسیار دیگری هم وجود دارند، مانند `replace_with` که از closure استفاده می‌کند:

```rust
// 🚧
let date = 2020;

user_1
    .active
    .replace_with(|_| if date < 2000 { true } else { false });
println!("{:?}", user_1.active);
```

اما باید مراقب `RefCell` باشید، زیرا قرض گرفتن‌ها را در زمان Runtime(اجرا) بررسی می‌کند، نه زمان کامپایل. Runtime یعنی زمانی که برنامه **واقعا** در حال اجراست (پس از کامپایل). به همین خاطر این کد کامپایل می‌شود، حتی اگر اشتباه باشد:

```rust
use std::cell::RefCell;

#[derive(Debug)]
struct User {
    id: u32,
    year_registered: u32,
    username: String,
    active: RefCell<bool>,
    // Many other fields
}

fn main() {
    let user_1 = User {
        id: 1,
        year_registered: 2020,
        username: "User 1".to_string(),
        active: RefCell::new(true),
    };

    let borrow_one = user_1.active.borrow_mut(); // first mutable borrow - okay
    let borrow_two = user_1.active.borrow_mut(); // second mutable borrow - not okay
}
```

اما اگر آن را اجرا کنید، برنامه بلافاصله وحشت می‌کند.

```text
thread 'main' panicked at 'already borrowed: BorrowMutError', C:\Users\mithr\.rustup\toolchains\stable-x86_64-pc-windows-msvc\lib/rustlib/src/rust\src\libcore\cell.rs:877:9
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
error: process didn't exit successfully: `target\debug\rust_book.exe` (exit code: 101)
```

این قسمت پیام مهم است: `already borrowed: BorrowMutError`. بنابراین وقتی از یک RefCell استفاده می‌کنید، برای بررسی کد خود، آن را هم کامپایل **و** هم اجرا کنید.

## Mutex

‫`Mutex` روش دیگری برای تغییر مقادیر بدون اعلام `mut` است. Mutex مخفف «mutual exclusion» به معنای «محدودیت دوطرفه» است که به معنای «فقط یک بار در یک زمان» است، و همچنین از آنجایی که برای نوشتن یا حتی خواندن مستقیم یک مقدار حتما باید Mutex را قفل کنید، این یک «محدودیت برای هر دو طرف، خواندن و نوشتن» هم می‌تواند معنی بدهد. و به همین دلیل `Mutex` واقعا ایمن است، زیرا در یک زمان، تنها به یک فرآیند اجازه می‌دهد آن را تغییر دهد. برای این کار از `.lock()` استفاده می‌کند که مانند قفل کردن یک در از داخل است. شما به اتاقی می‌روید، در را قفل می‌کنید و حالا می‌توانید چیزهای داخل اتاق را عوض کنید. هیچ کس دیگری نمی‌تواند وارد شود و مانع شما شود، زیرا شما در را قفل کرده‌اید.

شاید درک `Mutex` از طریق مثال آسان‌تر باشد، پس بیایید شروع کنیم:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5); // A new Mutex<i32>. We don't need to say mut
    let mut mutex_changer = my_mutex.lock().unwrap(); // mutex_changer is a MutexGuard
                                                     // It has to be mut because we will change it
                                                     // Now it has access to the Mutex
                                                     // Let's print my_mutex to see:

    println!("{:?}", my_mutex); // This prints "Mutex { data: <locked> }"
                                // So we can't access the data with my_mutex now,
                                // only with mutex_changer

    println!("{:?}", mutex_changer); // This prints 5. Let's change it to 6.

    *mutex_changer = 6; // mutex_changer is a MutexGuard<i32> so we use * to change the i32

    println!("{:?}", mutex_changer); // Now it says 6
}
```

اما `mutex_changer` پس از اتمام کار همچنان یک قفل دارد. چگونه جلوی آن را بگیریم؟ زمانی که `MutexGuard` از محدوده خارج شود، قفل `Mutex` باز می‌شود. «خروج از محدوده» به این معنی است که بلوک کد به پایان رسیده است. مثلا:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);
    {
        let mut mutex_changer = my_mutex.lock().unwrap();
        *mutex_changer = 6;
    } // mutex_changer goes out of scope - now it is gone. It is not locked anymore

    println!("{:?}", my_mutex); // Now it says: Mutex { data: 6 }
}
```

اگر نمی‌خواهید از بلوک کد `{}` دیگری استفاده کنید، می‌توانید از `std::mem::drop(mutex_changer)` استفاده کنید. `std::mem::drop` به معنای «این را از محدوده خارج کنید».

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);
    let mut mutex_changer = my_mutex.lock().unwrap();
    *mutex_changer = 6;
    std::mem::drop(mutex_changer); // drop mutex_changer - it is gone now
                                   // and my_mutex is unlocked

    println!("{:?}", my_mutex); // Now it says: Mutex { data: 6 }
}
```

الیته باید خیلی مراقب استفاده از یک `Mutex` باشید، چراکه اگر متغیر دیگری سعی کند آن را «قفل» کند، تا باز شدن قفل منتظر می‌ماند، که این می‌تواند حتی یک انتظار ابدی باشد:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);
    let mut mutex_changer = my_mutex.lock().unwrap(); // mutex_changer has the lock
    let mut other_mutex_changer = my_mutex.lock().unwrap(); // other_mutex_changer wants the lock
                                                            // the program is waiting
                                                            // and waiting
                                                            // and will wait forever.

    println!("This will never print...");
}
```

یکی از متدهای دیگر `try_lock()` است. یک بار امتحان می‌کند و اگر قفل را نگرفت تسلیم می‌شود. سعی کنید `try_lock().unwrap()` را امتحان نکنید، چون اگر مقداری دریافت نکند، وحشت(panic) می‌کند. `if let` یا `match` بهتر هستند:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);
    let mut mutex_changer = my_mutex.lock().unwrap();
    let mut other_mutex_changer = my_mutex.try_lock(); // try to get the lock

    if let Ok(value) = other_mutex_changer {
        println!("The MutexGuard has: {}", value)
    } else {
        println!("Didn't get the lock")
    }
}
```

همچنین، برای تغییر `Mutex` نیازی به ایجاد یک متغیر جدید نیست. شما می‌توانید مستقیما این کار را انجام دهید:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);

    *my_mutex.lock().unwrap() = 6;

    println!("{:?}", my_mutex);
}
```

‫`*my_mutex.lock().unwrap() = 6;` به این معنی است: «قفل my_mutex را باز کن و مقدار آن را برابر 6 قرار بده». هیچ متغیری وجود ندارد که آن را نگه دارد، بنابراین نیازی به فراخوانی `std::mem::drop` هم ندارید. اگر بخواهید می‌توانید آن را صدها بار انجام دهید، مشکلی نیست:

```rust
use std::sync::Mutex;

fn main() {
    let my_mutex = Mutex::new(5);

    for _ in 0..100 {
        *my_mutex.lock().unwrap() += 1; // locks and unlocks 100 times
    }

    println!("{:?}", my_mutex);
}
```

## RwLock

‫`RwLock` مخفف «read write lock» به معنای «قفل خواندن و نوشتن» است. مانند `Mutex` است، اما همچنین مانند `RefCell`. برای تغییر یک مقدار از `.write().unwrap()` به جای `.lock().unwrap()` استفاده می‌کند. و همچنین، می‌توانید از `.read().unwrap()` برای خواندن یک مقدار استفاده کنید. و مانند `RefCell` است زیرا از این قوانین پیروی می کند:

- تعداد زیاد استفاده از `.read()` اشکالی ندارد،
- یک `.write()` مشکلی ندارد،
- اما بیش از یک `.write()`  - یا - `.read()` هم‌زمان با `.write()` مشکل دارد و درست نیست.

اگر بخواهید از `.write()` در زمانی که نتوانید به آن دسترسی پیدا کنید استفاده کنید، برنامه برای همیشه در حال اجرا می‌ماند:

```rust
use std::sync::RwLock;

fn main() {
    let my_rwlock = RwLock::new(5);

    let read1 = my_rwlock.read().unwrap(); // one .read() is fine
    let read2 = my_rwlock.read().unwrap(); // two .read()s is also fine

    println!("{:?}, {:?}", read1, read2);

    let write1 = my_rwlock.write().unwrap(); // uh oh, now the program will wait forever
}
```

برای حل این مشکل، اینجا هم از `std::mem::drop` استفاده می‌کنیم، درست مانند `Mutex`.

```rust
use std::sync::RwLock;
use std::mem::drop; // We will use drop() many times

fn main() {
    let my_rwlock = RwLock::new(5);

    let read1 = my_rwlock.read().unwrap();
    let read2 = my_rwlock.read().unwrap();

    println!("{:?}, {:?}", read1, read2);

    drop(read1);
    drop(read2); // we dropped both, so we can use .write() now

    let mut write1 = my_rwlock.write().unwrap();
    *write1 = 6;
    drop(write1);
    println!("{:?}", my_rwlock);
}
```

و می توانید از `try_read()` و `try_write()` هم استفاده کنید.

```rust
use std::sync::RwLock;

fn main() {
    let my_rwlock = RwLock::new(5);

    let read1 = my_rwlock.read().unwrap();
    let read2 = my_rwlock.read().unwrap();

    if let Ok(mut number) = my_rwlock.try_write() {
        *number += 10;
        println!("Now the number is {}", number);
    } else {
        println!("Couldn't get write access, sorry!")
    };
}
```


