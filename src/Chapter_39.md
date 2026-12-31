# ماکروی `dbg!` و `.inspect`

‫`dbg!` یک ماکرو بسیار مفید است که اطلاعات سریع را چاپ می‌کند. جایگزین خوبی برای `println!` است، زیرا اطلاعات بیشتری را ارایه می‌دهد و تایپ‌کردنش هم راحت‌تر است:

```rust
fn main() {
    let my_number = 8;
    dbg!(my_number);
}
```

این را چاپ می‌کند: `[src\main.rs:4] my_number = 8`

اما در واقع، می‌توانید `dbg!` را در خیلی جاهای دیگر هم استفاده کنید و حتی کد را در آن بپیچید. به عنوان مثال به این کد نگاه کنید:

```rust
fn main() {
    let mut my_number = 9;
    my_number += 10;

    let new_vec = vec![8, 9, 10];

    let double_vec = new_vec.iter().map(|x| x * 2).collect::<Vec<i32>>();
}
```

این کد یک عدد قابل تغییر ایجاد می‌کند و آن را تغییر می‌دهد. سپس یک vec ایجاد می‌کند و از `iter` و `map` و `collect` برای ایجاد یک vec جدید استفاده می‌کند. می‌توانیم `dbg!` را تقریبا در همه جای این کد قرار دهیم. `dbg!` از کامپایلر می پرسد: «در این لحظه چه کار می‌کنی؟» و پاسخ را به شما می‌گوید.

```rust
fn main() {
    let mut my_number = dbg!(9);
    dbg!(my_number += 10);

    let new_vec = dbg!(vec![8, 9, 10]);

    let double_vec = dbg!(new_vec.iter().map(|x| x * 2).collect::<Vec<i32>>());

    dbg!(double_vec);
}
```

این‌ها را چاپ می‌کند:

```text
[src\main.rs:3] 9 = 9
```

و:

```text
[src\main.rs:4] my_number += 10 = ()
```

و:

```text
[src\main.rs:6] vec![8, 9, 10] = [
    8,
    9,
    10,
]
```

و این یکی، که حتی مقادیر درون عبارت را هم به شما نشان می‌دهد:

```text
[src\main.rs:8] new_vec.iter().map(|x| x * 2).collect::<Vec<i32>>() = [
    16,
    18,
    20,
]
```

و:

```text
[src\main.rs:10] double_vec = [
    16,
    18,
    20,
]
```

‫`.inspect` کمی شبیه به `dbg!` است اما شما مانند `map` از آن در یک تکرارکننده استفاده می‌کنید. آیتم تکرارکننده را به شما می‌دهد و می‌توانید آن را چاپ کنید یا هر کار دیگری که بخواهید. برای مثال، اجازه دهید دوباره به `double_vec` خود نگاه کنیم.

```rust
fn main() {
    let new_vec = vec![8, 9, 10];

    let double_vec = new_vec
        .iter()
        .map(|x| x * 2)
        .collect::<Vec<i32>>();
}
```

ما می خواهیم اطلاعات بیشتری در مورد کاری که کد انجام می‌دهد داشته باشیم. بنابراین `inspect()` را در دو مکان اضافه می‌کنیم:

```rust
fn main() {
    let new_vec = vec![8, 9, 10];

    let double_vec = new_vec
        .iter()
        .inspect(|first_item| println!("The item is: {}", first_item))
        .map(|x| x * 2)
        .inspect(|next_item| println!("Then it is: {}", next_item))
        .collect::<Vec<i32>>();
}
```

خروجی:

```text
The item is: 8
Then it is: 16
The item is: 9
Then it is: 18
The item is: 10
Then it is: 20
```

و چون `.inspect` یک closure را می‌گیرد، می‌توانیم هر چقدر که می‌خواهیم کد درون آن‌را طولانی و پیچیده بنویسیم:

```rust
fn main() {
    let new_vec = vec![8, 9, 10];

    let double_vec = new_vec
        .iter()
        .inspect(|first_item| {
            println!("The item is: {}", first_item);
            match **first_item % 2 { // first item is a &&i32 so we use **
                0 => println!("It is even."),
                _ => println!("It is odd."),
            }
            println!("In binary it is {:b}.", first_item);
        })
        .map(|x| x * 2)
        .collect::<Vec<i32>>();
}
```

این را چاپ می‌کند:

```text
The item is: 8
It is even.
In binary it is 1000.
The item is: 9
It is odd.
In binary it is 1001.
The item is: 10
It is even.
In binary it is 1010.
```


