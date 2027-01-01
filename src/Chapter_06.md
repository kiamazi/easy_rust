# چاپ "سلام، دنیا!"
**این فصل را در YouTube ببینید: [Video 1](https://youtu.be/yYlPHRl2geQ)، [Video 2](https://youtu.be/DTCSfBJJZb8)**

اگر از طریق خط فرمان یک برنامه Rust جدید را ایجاد کنید، کد پیش‌فرض، این چند خط را در خود دارد:

```rust
fn main() {
    println! ("hello, world!");
}
```

- `fn` کلمه کلیدی تعریف تابع است،
- `main` تابعی است که برنامه را شروع می کند،
- `()` به این معنی است که ما هیچ متغیری برای شروع به تابع ندادیم.
- `{}` یک **بلوک کد** نامیده می‌شود. این فضایی است که کد در آن زندگی می‌کند.

‫`println!` یک **ماکرو** است که در کنسول چاپ می‌شود. عملکرد این **ماکرو** مانند تابعی است که برای شما یک خروجی را چاپ می‌کند. ماکروها بعد از خود یک `!` دارند. در ادامه با ساخت ماکروها و تفاوت آن‌ها با توابع آشنا خواهیم شد. در حال حاضر، به یاد داشته باشید که `!` به این معنی است که با یک ماکرو طرف هستید.

برای آشنایی با `;`، تابع دیگری ایجاد خواهیم کرد. ابتدا، در `main` عدد 8 را چاپ می‌کنیم:

```rust
fn main() {
    println!("hello, world number {}!", 8);
}
```

`{}` در `println!` به معنای «قرار دادن متغیر در اینجا» است. این کد `hello, world number 8!` را چاپ می‌کند.


ما می‌توانیم متغیرهای بیشتر را برای چاپ در نظر بگیریم:

```rust
fn main() {
    println!("Hello, worlds number {} and {}!", 8, 9);
}
```

که `Hello, worlds number 8 and 9!` را چاپ می‌کند.

حالا بیایید یک تابع ایجاد کنیم.

```rust
fn number() -> i32 {
    8
}

fn main() {
    println!("Hello, world number {}!", number());
}
```

این کد هم مانند مثال اول `hello, world number 8!` را چاپ می کند. وقتی `Rust` به `number()` نگاه می‌کند، یک تابع را می بیند. این تابع:

- هیچ چیزی را نمی گیرد (زیرا `()` دارد)
- یک `i32` را به عنوان پاسخ برمی‌گرداند. `->` («فلش لاغر» هم به آن می‌گوییم) نشان می‌دهد که تابع چه چیزی را برمی‌گرداند.

داخل تابع فقط `8` است. چون `;` درآخر این خط وجود ندارد، پس این مقداری است که برمی‌گرداند. اگر `;` داشت، چیزی بر نمی‌گرداند (یک `()` برمی گرداند). اگر `;` در آخر این خط بود Rust این برنامه را کامپایل نمی‌کرد، زیرا کامپایلر توقع پاسخ یک `i32` از این تابع را دارد و `;` باعث می‌شود یک `()` برگردانده شود و نه یک `i32`:

```rust
// ⚠️
fn main() {
    println!("Hello, world number {}", number());
}

fn number() -> i32 {
    8;  // ⚠️
}
```

```text
5 | fn number() -> i32 {
  |    ------      ^^^ expected `i32`, found `()`
  |    |
  |    implicitly returns `()` as its body has no tail or `return` expression
6 |     8;
  |      - help: consider removing this semicolon
```

در واقع کامپایلر می‌گوید: «شما به من گفتید که `number()` یک `i32` را برمی‌گرداند، اما شما یک `;` اضافه کردید پس چیزی بر نمی‌گردد.» بنابراین کامپایلر حذف نقطه ویرگول را پیشنهاد می‌کند.

شما همچنین می توانید `return 8;` را بنویسید، اما در Rust مرسوم است که فقط `;` را برای `return` کردن بردارید.

هنگامی که می‌خواهید متغیرهایی را به یک تابع بدهید، آنها را در اعلان `()` تابع قرار دهید. و البته که نام و تایپ متغیر را هم باید مشخص کنید.

```rust
fn multiply(number_one: i32, number_two: i32) { // Two i32s will enter the function. We will call them number_one and number_two.
    let result = number_one * number_two;
    println!("{} times {} is {}", number_one, number_two, result);
}

fn main() {
    multiply(8, 9); // We can give the numbers directly
    let some_number = 10; // Or we can declare two variables
    let some_other_number = 2;
    multiply(some_number, some_other_number); // and put them in the function
}
```

همچنین می‌توانیم یک `i32` را برگردانیم. حاصل را در یک متغیر ذخیره کنید و فقط در پایان تابع نام آن متغیر را بدون نقه ویرگول وارد کنید:

```rust
fn multiply(number_one: i32, number_two: i32) -> i32 {
    let result = number_one * number_two;
    println!("{} times {} is {}", number_one, number_two, result);
    result // this is the i32 that we return
}

fn main() {
    let multiply_result = multiply(8, 9); // We used multiply() to print and to give the result to multiply_result
}
```


