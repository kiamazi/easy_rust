# کانال (Channel)

کانال یک راه آسان برای استفاده از threadهای زیادی است که همه به یک مکان ارسال می‌شوند. آنها نسبتا محبوب هستند زیرا کنار هم قرار دادن آنها بسیار ساده است. می‌توانید با `std::sync::mpsc` یک کانال در Rust ایجاد کنید. `mpsc` مخفف «multiple producer, single consumer» به معنای «تولیدکننده چندگانه، مصرف‌کننده واحد» است، که اشاره به این دارد: «thread(رشته)های زیادی به یک مکان ارسال می‌کند». برای راه اندازی یک کانال، از `channel()` استفاده می‌کنیم. این یک `Sender`(فرستنده) و یک `Receiver`(گیرنده) ایجاد می‌کند که به هم گره خورده‌اند. این را می‌توانید در اعلان تابع مشاهده کنید:

```rust
// 🚧
pub fn channel<T>() -> (Sender<T>, Receiver<T>)
```

بنابراین باید یک نام برای فرستنده و یکی برای گیرنده انتخاب کنید. معمولا چیزی مانند `let (sender, receiver) = channel();` برای شروع می‌بینید. از آنجایی که Generic(عمومی) است، اگر چیزی شبیه به این کد را بنویسید، Rust تایپ آن را نمی‌داند:

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel(); // ⚠️
}
```

کامپایلر می‌گوید:

```text
error[E0282]: type annotations needed for `(std::sync::mpsc::Sender<T>, std::sync::mpsc::Receiver<T>)`
  --> src\main.rs:30:30
   |
30 |     let (sender, receiver) = channel();
   |         ------------------   ^^^^^^^ cannot infer type for type parameter `T` declared on the function `channel`
   |         |
   |         consider giving this pattern the explicit type `(std::sync::mpsc::Sender<T>, std::sync::mpsc::Receiver<T>)`, where
the type parameter `T` is specified
```

پیشنهاد می‌کند یک تایپ برای `Sender` و `Receiver`(فرستنده و گیرنده) مشخص کنید. اگر بخواهید می‌توانید این کار را انجام دهید:

```rust
use std::sync::mpsc::{channel, Sender, Receiver}; // Added Sender and Receiver here

fn main() {
    let (sender, receiver): (Sender<i32>, Receiver<i32>) = channel();
}
```

اما شما مجبور نیستید حتما تایپ‌ها را مشخص کنید. وقتی شروع به استفاده از `Sender` و `Receiver` کردید، Rust می‌تواند تایپ آن را حدس بزند.

پس بیایید ساده‌ترین راه برای استفاده از یک کانال را بررسی کنیم.

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel();

    sender.send(5);
    receiver.recv(); // recv = receive, not "rec v"
}
```

اکنون کامپایلر تایپ آن را می داند. `sender` یک `Result<(), SendError<i32>>` و `receiver` یک `Result<i32, RecvError>` است. حالا می‌توانیم از `.unwrap()` استفاده کنیم تا ببینیم آیا ارسال کار می‌کند یا باید از مدیریت خطا استفاده کنیم. بیایید `.unwrap()` و همچنین `println!` را اضافه کنیم تا ببینیم چه چیزی دریافت می‌کنیم:

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel();

    sender.send(5).unwrap();
    println!("{}", receiver.recv().unwrap());
}
```

این کد `5` را چاپ می‌کند.

یک `channel` مانند یک `Arc` است زیرا می‌توانید آن را شبیه سازی کنید و کلون‌ها را به رشته‌های دیگر ارسال کنید. بیایید دو thread بسازیم و مقادیر را برای `receiver`(گیرنده) ارسال کنیم. این کد کار می‌کند، اما دقیقا آن چیزی نیست که ما می‌خواهیم:

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel();
    let sender_clone = sender.clone();

    std::thread::spawn(move|| { // move sender in
        sender.send("Send a &str this time").unwrap();
    });

    std::thread::spawn(move|| { // move sender_clone in
        sender_clone.send("And here is another &str").unwrap();
    });

    println!("{}", receiver.recv().unwrap());
}
```

دو موضوع شروع به ارسال می‌کنند و سپس ما `println!` را اجرا می‌کنیم. بسته به اینکه کدام رشته اول تمام شده است، ممکن است بگوید `Send a &str this time` یا `And here is another &str`. بیایید یک handle اتصال ایجاد کنیم تا آنها را منتظر نگه داریم.

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel();
    let sender_clone = sender.clone();
    let mut handle_vec = vec![]; // Put our handles in here

    handle_vec.push(std::thread::spawn(move|| {  // push this into the vec
        sender.send("Send a &str this time").unwrap();
    }));

    handle_vec.push(std::thread::spawn(move|| {  // and push this into the vec
        sender_clone.send("And here is another &str").unwrap();
    }));

    for _ in handle_vec { // now handle_vec has 2 items. Let's print them
        println!("{:?}", receiver.recv().unwrap());
    }
}
```

این را چاپ می‌کند:

```text
"Send a &str this time"
"And here is another &str"
```

حالا بیایید به جای چاپ یک `results_vec` بسازیم.

```rust
use std::sync::mpsc::channel;

fn main() {
    let (sender, receiver) = channel();
    let sender_clone = sender.clone();
    let mut handle_vec = vec![];
    let mut results_vec = vec![];

    handle_vec.push(std::thread::spawn(move|| {
        sender.send("Send a &str this time").unwrap();
    }));

    handle_vec.push(std::thread::spawn(move|| {
        sender_clone.send("And here is another &str").unwrap();
    }));

    for _ in handle_vec {
        results_vec.push(receiver.recv().unwrap());
    }

    println!("{:?}", results_vec);
}
```

اکنون نتایج در vec ما هستند: `["Send a &str this time", "And here is another &str"]`.

حالا بیایید تصور کنیم که کارهای زیادی برای انجام دادن داریم و می‌خواهیم از threadها استفاده کنیم. ما یک vec بزرگ با 1 میلیون آیتم داریم که همه آنها 0 هستند. می خواهیم هر 0 را به 1 تغییر دهیم. از ده thread استفاده می‌کنیم و هر رشته یک دهم کار را انجام می‌دهد. ما یک vec جدید ایجاد می کنیم و از `.extend()` برای قرار دادن کارها در آن استفاده می‌کنیم.

```rust
use std::sync::mpsc::channel;
use std::thread::spawn;

fn main() {
    let (sender, receiver) = channel();
    let hugevec = vec![0; 1_000_000];
    let mut newvec = vec![];
    let mut handle_vec = vec![];

    for i in 0..10 {
        let sender_clone = sender.clone();
        let mut work: Vec<u8> = Vec::with_capacity(hugevec.len() / 10); // new vec to put the work in. 1/10th the size
        work.extend(&hugevec[i*100_000..(i+1)*100_000]); // first part gets 0..100_000, next gets 100_000..200_000, etc.
        let handle =spawn(move || { // make a handle

            for number in work.iter_mut() { // do the actual work
                *number += 1;
            };
            sender_clone.send(work).unwrap(); // use the sender_clone to send the work to the receiver
        });
        handle_vec.push(handle);
    }

    for handle in handle_vec { // stop until the threads are done
        handle.join().unwrap();
    }

    while let Ok(results) = receiver.try_recv() {
        newvec.push(results); // push the results from receiver.recv() into the vec
    }

    // Now we have a Vec<Vec<u8>>. To put it together we can use .flatten()
    let newvec = newvec.into_iter().flatten().collect::<Vec<u8>>(); // Now it's one vec of 1_000_000 u8 numbers

    println!("{:?}, {:?}, total length: {}", // Let's print out some numbers to make sure they are all 1
        &newvec[0..10], &newvec[newvec.len()-10..newvec.len()], newvec.len() // And show that the length is 1_000_000 items
    );

    for number in newvec { // And let's tell Rust that it can panic if even one number is not 1
        if number != 1 {
            panic!();
        }
    }
}
```


