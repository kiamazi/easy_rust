# تعریف متغیرها و بلوک‌های کد

## let
برای تعریف کردن متغیر ها از کلمه کلیدی `let` استفاده کنید(تعریف متغیر = به Rust بگویید یک متغیر بسازد).

```rust
fn main() {
    let my_number = 8;
    println!("Hello, number {}", my_number);
}
```

عمر متغیرها در داخل یک بلوک کد `{}` شروع و پایان می‌یابد. در این مثال، عمر `my_number` قبل از فراخوانی `println!` به پایان می‌رسد، زیرا در داخل بلوک کد خودش قرار دارد.

```rust
fn main() {
    {
        let my_number = 8; // my_number starts here
                           // my_number ends here!
    }

    println!("Hello, number {}", my_number); // ⚠️ there is no my_number and
                                             // println!() can't find it
}
```

برای برگرداندن مقدار می‌توانید از یک بلوک کد هم استفاده کنید:

```rust
fn main() {
    let my_number = {
        let second_number = 8;
        second_number + 9 // No semicolon, so the code block returns 8 + 9.
                          // It works just like a function
    };

    println!("My number is: {}", my_number);
}
```

اگر یک نقطه ویرگول داخل بلوک اضافه کنید، `()` (یا همان هیچ چیز) برمی‌گردد:

```rust
fn main() {
    let my_number = {
        let second_number = 8; // declare second_number,
        second_number + 9; // add 9 to second_number
                           // but we didn't return it!
                           // second_number dies now
    };

    println!("My number is: {:?}", my_number); // my_number is ()
}
```

اگر فصل قبل را خوانده باشید، میدانید که چرا `{:?}` نوشتیم و نه `{}`؟ در مورد آن صحبت کرده بودیم.


## تغییرپذیری (Mutability)
**[این فصل را در YouTube ببینید](https://youtu.be/Nyyd6qn7dZY)**

هنگامی که یک متغیر را با `let` تعریف می‌کنید، تغییرناپذیر است (نمی توان آن را تغییر داد).

این کد کار نخواهد کرد:

```rust
// ⚠️
fn main() {
    let my_number = 8;
    my_number = 10; // ⚠️
}
```

`error[E0384]: cannot assign twice to immutable variable my_number`

کامپایلر می‌گوید: «خطا[E0384]: نمی توان دو بار به متغیر تغییرناپذیر my_number مقداری را اختصاص داد». به این دلیل که اگر متغیر را فقط با `let` تعریف کنید، آن متغیر تغییرناپذیر است.

اما گاهی اوقات می‌خواهید متغیر خود را تغییر دهید. برای ایجاد متغیری که می‌توانید آن را تغییر دهید، `mut` را بعد از `let` اضافه کنید:

```rust
fn main() {
    let mut my_number = 8;
    my_number = 10;
}
```

حالا دیگر مشکلی برای اجرای این کد وجد ندارد.

با این حال، نمی‌توانید نوع یا همان تایپ متغیر را تغییر دهید: حتی `mut` به شما اجازه این کار را نمی‌دهد. این کد کار نخواهد کرد:

```rust
// ⚠️
fn main() {
    let mut my_variable = 8; // it is now an i32. That can't be changed
    my_variable = "Hello, world!"; // ⚠️
}
```

شما همان پیام «مورد انتظار» را از کامپایلر خواهید گرفت: `expected integer, found &str` "عدد صحیح مورد انتظار است، اما یک `&str` پیدا شد»، `&str` یک نوع رشته است که به زودی در مورد آن یاد خواهیم گرفت.


## Shadowing
**[این فصل را در YouTube ببینید](https://youtu.be/InULHyRGw7g)**

به استفاده از `let` برای تعریف یک متغیر جدید، اما، با نام مشابه با متغیری که از قبل وجود دارد، Shadowing گفته می‌شود. این کار به تغییر پذیری (Mutability) بسیار شبیه، اما کاملا متفاوت با آن است. در واقع می‌توان این کار را به نوعی بازتعریف یک متغیر دانست و نه تغییر آن، پس بر خلاف تغییر پذیری در این‌جا می‌توانیم تایپ متغیر را هم دوباره تعریف کنیم.

```rust
fn main() {
    let my_number = 8; // This is an i32
    println!("{}", my_number); // prints 8
    let my_number = 9.2; // This is an f64 with the same name. But it's not the first my_number - it is completely different!
    println!("{}", my_number) // Prints 9.2
}
```

در اینجا می‌گوییم که Shadowing را با یک `let binding` بر روی `my_number` انجام دادیم. 

پس آیا اولین `my_number` نابود شده است؟ نه، اما وقتی `my_number` را فرا می‌خوانیم، اکنون یک `f64` دریافت می‌کنیم. و از آنجایی که آن‌ها در محدوده یک بلوک قرار دارند(همان فضای بین دو آکولاد `{}`)، دیگر نمی‌توانیم اولین `my_number` را ببینیم.

اما اگر آنها در بلوک‌های مختلف باشند، می‌توانیم هر دو را ببینیم. مثلا:

```rust
fn main() {
    let my_number = 8; // This is an i32
    println!("{}", my_number); // prints 8
    {
        let my_number = 9.2; // This is an f64. It is not my_number - it is completely different!
        println!("{}", my_number) // Prints 9.2
                                  // But the shadowed my_number only lives until here.
                                  // The first my_number is still alive!
    }
    println!("{}", my_number); // prints 8
}
```

بنابراین وقتی Shadowing را بر روی یک متغیر انجام می‌دهید، آن را از بین نمی برید. شما آن را **مسدود** می کنید.

پس مزیت Shadowing چیست؟ Shadowing زمانی خوب است که شما نیاز به تغییر زیاد یک متغیر دارید. تصور کنید که می‌خواهید چندین عملیات ریاضی را بر روی یک متغیر انجام دهید:

```rust
fn times_two(number: i32) -> i32 {
    number * 2
}

fn main() {
    let final_number = {
        let y = 10;
        let x = 9; // x starts at 9 (f32)
        let x = times_two(x); // shadow with new x: 18 (f32)
        let x = x + y + 0.5; // shadow with new x: 28.5 (f64)
        x // return x: final_number is now the value of x
    };
    println!("The number is now: {}", final_number)
}
```

بدون Shadowing باید به اسامی مختلف برای یک متغیر فکر کنید، اگر کد بالا را بدون استفاده از Shadowin بنویسیم احتمالا چیزی شبیه به کد پایین خواهیم داشت:

```rust
fn times_two(number: i32) -> i32 {
    number * 2
}

fn main() {
    // Pretending we are using Rust without shadowing
    let final_number = {
        let y = 10;
        let x = 9; // x starts at 9
        let x_twice = times_two(x); // second name for x
        let x_twice_and_y = x_twice + y; // third name for x!
        x_twice_and_y // too bad we didn't have shadowing - we could have just used x
    };
    println!("The number is now: {}", final_number)
}
```

استفاده عمومی از Shadowin در Rust را در این مثال‌ها دیدید. Shadowin جایی اتفاق می‌افتد که می‌خواهید یک متغیر را بگیرید، کاری بر روی آن انجام دهید که مقدار یا تایپ آن تغییر پیدا می‌کند و دوباره کار دیگری انجام دهید که احتمالا باز هم تایپ را تغییر خواهد داد و...
معمولا از Shadowin برای کار با متغیرهای سریعی که خیلی به نام آن‌ها اهمیت نمی‌دهید استفاده خواهید کرد.


