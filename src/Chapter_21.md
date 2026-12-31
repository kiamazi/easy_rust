# بردار (Vector)
**[این فصل را در YouTube ببینید](https://youtu.be/Eh-DsRnDKmw)**

همانطور که `&str` و `String` را داریم، آرایه‌ها و بردارها را هم داریم. آرایه‌ها با عملکرد و انعطاف کمتر، اما سریع‌تر هستند، و بردارها با عملکردهای بیشتر، اما کندتر هستند. (البته، Rust همیشه بسیار سریع است، بنابراین بردارها کند نیستند، فقط کند**تر** از آرایه‌ها هستند.) تایپ آن‌ها `Vec` نوشته می‌شود، و شما می‌توانید آن را فقط "vec" بنامید.

دو راه اصلی برای اعلام بردار وجود دارد. یکی مانند `String` با استفاده از `new`:

```rust
fn main() {
    let name1 = String::from("Windy");
    let name2 = String::from("Gomesy");

    let mut my_vec = Vec::new();
    // If we run the program now, the compiler will give an error.
    // It doesn't know the type of vec.

    my_vec.push(name1); // Now it knows: it's Vec<String>
    my_vec.push(name2);
}
```

می‌توانید ببینید که یک `Vec` همیشه چیز دیگری هم داخل خود دارد، و `<>`(براکت‌های زاویه‌ای) برای تعریف همین چیز دیگر هستند. یک `Vec<String>` یک بردار شامل یک یا چند `String` است. همچنین می‌توانید تایپ‌های بیشتری در آن داشته باشید. مثلا:

- ‫`Vec<(i32, i32)>` این یک `Vec` است که در آن هر مورد یک تاپل است: `(i32، i32)`.
‫- `Vec<Vec<String>>` این یک `Vec` است که `Vec`های `String` دیگری در خود دارد. مثلا می‌خواهید کتاب مورد علاقه‌تان را به‌عنوان `Vec<String>` ذخیره کنید. سپس دوباره با کتاب دیگری این کار را انجام می‌دهید و `Vec<String>` دیگری ذخیره می‌کنید. برای نگه داشتن هر دو کتاب، آنها را در `Vec` دیگری قرار می دهید که یک `Vec<Vec<String>>` خواهد بود.

به جای استفاده از `.push()` و صبر کردن برای تعیین تایپ توسط Rust، می‌توانیم تایپ را در همان زمان تعریف کردن vector خودمان به کامپایلر اعلام کنیم.

```rust
fn main() {
    let mut my_vec: Vec<String> = Vec::new(); // The compiler knows the type
                                              // so there is no error.
}
```

می‌بینید که موارد ذخیره شده در Vectorها باید همه از یک تایپ باشند.

یکی دیگر از راه‌های آسان برای ایجاد یک Vector، استفاده از ماکرو `vec!` است. شبیه به تعریف یک آرایه اما با یک `vec!` در جلوی آن.

```rust
fn main() {
    let mut my_vec = vec![8, 10, 10];
}
```

تایپ `Vec<i32>` است که به آن `Vec of i32` یا «بردار اعداد ۳۲بیتی» هم می‌گویند.

شما می‌توانید یک vec را نیز مانند یک آرایه برش دهید، به همان صورت و همان روش.

```rust
fn main() {
    let vec_of_ten = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    // Everything is the same as above except we added vec!.
    let three_to_five = &vec_of_ten[2..5];
    let start_at_two = &vec_of_ten[1..];
    let end_at_five = &vec_of_ten[..5];
    let everything = &vec_of_ten[..];

    println!("Three to five: {:?},
        start at two: {:?}
        end at five: {:?}
        everything: {:?}", three_to_five, start_at_two, end_at_five, everything);
}
```

از آنجایی که vec از یک آرایه کندتر است، می‌توانیم از روش‌هایی برای سریع‌تر کردن آن استفاده کنیم. یک vec دارای **ظرفیت** است که به معنای فضای اختصاص داده شده به آن در حافظه است. وقتی یک آیتم جدید را روی بردار push می‌کنید، به ظرفیت نزدیک و نزدیک‌تر می‌شود. سپس اگر از ظرفیت عبور کنید، vec فضای جدیدی در حافظه درخواست می‌کند و ظرفیت خودش را دو برابر می‌کند و آیتم‌های تازه را در این فضای جدید کپی می‌کند. به این عمل تخصیص مجدد ظرفیت می‌گویند. از متدی به نام `.capacity()` برای بررسی ظرفیت یک vector در حین اضافه کردن موارد به آن می‌توان استفاده کرد.

مثلا:

```rust
fn main() {
    let mut num_vec = Vec::new();
    println!("{}", num_vec.capacity()); // 0 elements: prints 0
    num_vec.push('a'); // add one character
    println!("{}", num_vec.capacity()); // 1 element: prints 4. Vecs with 1 item always start with capacity 4
    num_vec.push('a'); // add one more
    num_vec.push('a'); // add one more
    num_vec.push('a'); // add one more
    println!("{}", num_vec.capacity()); // 4 elements: still prints 4.
    num_vec.push('a'); // add one more
    println!("{}", num_vec.capacity()); // prints 8. We have 5 elements, but it doubled 4 to 8 to make space
}
```

این چاپ می‌کند:

```text
0
4
4
8
```

بنابراین این بردار دو بار برای گرفتن ظرفیت جدید، عملیات تخصیص را انجام می‌دهد: 0 به 4 و 4 به 8. با دانستن این ظرفیت، ما می‌توانیم عملکرد vec را سریع‌تر کنیم:

```rust
fn main() {
    let mut num_vec = Vec::with_capacity(8); // Give it capacity 8
    num_vec.push('a'); // add one character
    println!("{}", num_vec.capacity()); // prints 8
    num_vec.push('a'); // add one more
    println!("{}", num_vec.capacity()); // prints 8
    num_vec.push('a'); // add one more
    println!("{}", num_vec.capacity()); // prints 8.
    num_vec.push('a'); // add one more
    num_vec.push('a'); // add one more // Now we have 5 elements
    println!("{}", num_vec.capacity()); // Still 8
}
```

این بردار 0 تخصیص مجدد دارد که بهتر است. بنابراین اگر مطمین هستید که چه تعداد آیتم را قرار است در بردار ذخیره کنید، می‌توانید از `Vec::with_capacity()` برای سریع‌تر کردن آن استفاده کنید.

به یاد دارید که می‌توانستیم از `.into()` برای تبدیل `&str` به `String` استفاده کنیم؟ از همان روش می توانیم برای تبدیل یک آرایه به `Vec` هم استفاده کرد. تنها باید به `.into()` بگوییم که یک `Vec` می‌خواهیم، اما مجبور نیستیم نوع `Vec` را مشخص کنیم. می‌توانیم جای تایپ را با یک خط تیره `_` پر کنیم و به کامپایلر اجازه بدهیم تایپ را برایمان مشخص کند(استنتاج): `Vec<_>`.

```rust
fn main() {
    let my_vec: Vec<u8> = [1, 2, 3].into();
    let my_vec2: Vec<_> = [9, 0, 10].into(); // Vec<_> means "choose the Vec type for me"
                                             // Rust will choose Vec<i32>
}
```


