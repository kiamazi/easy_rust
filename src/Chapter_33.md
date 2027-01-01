# متدهای زنجیره‌ای (Chaining methods)

‫Rust یک زبان برنامه‌نویسی سیستمی مانند `C` و `C++` است و کد آن را می‌توان به صورت دستورات جداگانه در خطوط جداگانه نوشت، اما یک سبک functional(فانکشنال - تابع محور) نیز دارد. هر دو سبک خوب هستند، اما سبک فانکشنال معمولا کوتاه‌تر است. در اینجا مثالی از سبک غیر-فانکشنال(«سبک دستوری») برای ساخت `Vec` از مجموع اعداد بین 1 تا 10 آورده شده است:

```rust
fn main() {
    let mut new_vec = Vec::new();
    let mut counter = 1;

    while counter < 11 {
        new_vec.push(counter);
        counter += 1;
    }

    println!("{:?}", new_vec);
}
```

این کد `[1، 2، 3، 4، 5، 6، 7، 8، 9، 10]` را چاپ می‌کند.

و در اینجا یک مثال از سبک فانکشنال:

```rust
fn main() {
    let new_vec = (1..=10).collect::<Vec<i32>>();
    // Or you can write it like this:
    // let new_vec: Vec<i32> = (1..=10).collect();
    println!("{:?}", new_vec);
}
```

متد `.collect()` می‌تواند مجموعه‌هایی از انواع مختلف بسازد، بنابراین باید تایپ مجموعه‌ای که می‌خواهیم را به آن بگوییم.

با سبک فانکشنال می‌توانید متدها را زنجیره‌ای کنید. «متدهای زنجیره‌ای» به معنای کنار هم قرار دادن بسیاری از متدها در یک عبارت واحد است. در اینجا مثالی از تعداد زیادی متد زنجیره‌ای در کنار هم را می‌بینیم:

```rust
fn main() {
    let my_vec = vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    let new_vec = my_vec.into_iter().skip(3).take(4).collect::<Vec<i32>>();

    println!("{:?}", new_vec);
}
```

این کد یک Vec را با `[3، 4، 5، 6]` ایجاد می‌کند. این اطلاعات زیادی برای یک خط است، اما قرار دادن هر متد در یک خط جدید می‌تواند به راحت‌تر خواندن کد کمک کند. بیایید این کار را انجام دهیم:

```rust
fn main() {
    let my_vec = vec![0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

    let new_vec = my_vec
        .into_iter() // "iterate" over the items (iterate = work with each item inside it). into_iter() gives us owned values, not references
        .skip(3) // skip over three items: 0, 1, and 2
        .take(4) // take the next four: 3, 4, 5, and 6
        .collect::<Vec<i32>>(); // put them in a new Vec<i32>

    println!("{:?}", new_vec);
}
```

هنگامی که closure(بستار) و iterator(تکرار کننده) را یاد بگیریم، می‌توانید از سبک فانکشنال بهترین استفاده را ببرید. پس در ادامه آنها را یاد خواهیم گرفت.


