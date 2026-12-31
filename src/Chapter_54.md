# Box

‫`Box` یک تایپ بسیار راحت در Rust است. وقتی از `Box` استفاده می‌کنید، می‌توانید به جای stack، یک تایپ را روی heap قرار دهید. برای ایجاد یک `Box` جدید، فقط از `Box::new()` استفاده کنید و آیتم را داخل آن قرار دهید.

```rust
fn just_takes_a_variable<T>(item: T) {} // Takes anything and drops it.

fn main() {
    let my_number = 1; // This is an i32
    just_takes_a_variable(my_number);
    just_takes_a_variable(my_number); // Using this function twice is no problem, because it's Copy

    let my_box = Box::new(1); // This is a Box<i32>
    just_takes_a_variable(my_box.clone()); // Without .clone() the second function would make an error
    just_takes_a_variable(my_box); // because Box is not Copy
}
```

در ابتدا تصور اینکه کجا از آن استفاده کنید سخت است، اما در Rust زیاد از آن استفاده می‌کنید. به یاد دارید که `&` برای `str` استفاده می‌شود، زیرا کامپایلر اندازه `str` را نمی‌داند: می‌تواند هر طولی داشته باشد. اما طول ارجاع `&` همیشه یکسان است، بنابراین کامپایلر می‌تواند از آن استفاده کند. `Box` مشابه همین است. همچنین، می‌توانید از `*` در `Box` برای رسیدن به مقدار استفاده کنید، درست مانند `&`:

```rust
fn main() {
    let my_box = Box::new(1); // This is a Box<i32>
    let an_integer = *my_box; // This is an i32
    println!("{:?}", my_box);
    println!("{:?}", an_integer);
}
```

به همین دلیل است که Box را «smart pointer» یا «اشاره‌گر هوشمند» می‌نامند، زیرا مانند یک reference(ارجاع) `&` است(نوعی اشاره‌گر) اما می‌تواند کارهای بیشتری انجام دهد.

همچنین می توانید از یک Box برای ایجاد structهایی که خودشان را به عنوان یکی از فیلدهای داخلی‌شان می‌شناسند، استفاده کنید. اینها **recursive** یا **بازگشتی** نامیده می‌شوند، به این معنی که در داخل `struct A` ممکن است `struct A` دیگری وجود داشته باشد. گاهی اوقات می‌توانید از Boxها برای ایجاد لیست‌های پیوندی استفاده کنید، اگرچه این لیست ها در Rust چندان محبوب نیستند. اما اگر می‌خواهید یک struct بازگشتی ایجاد کنید، می‌توانید از `Box` استفاده کنید. اما ابتدا ببینیم اگر بدون `Box` تلاش کنیم چه اتفاقی می‌افتد:


```rust
struct List {
    item: Option<List>, // ⚠️
}
```

این `List` ساده یک آیتم دارد که ممکن است `Some<List>`(یک List دیگر) یا `None` باشد. از آنجایی که می‌توانید `None` را انتخاب کنید، برای همیشه بازگشتی نخواهد بود. اما کامپایلر هنوز اندازه را نمی‌داند:

```text
error[E0072]: recursive type `List` has infinite size
  --> src\main.rs:16:1
   |
16 | struct List {
   | ^^^^^^^^^^^ recursive type has infinite size
17 |     item: Option<List>,
   |     ------------------ recursive without indirection
   |
   = help: insert indirection (e.g., a `Box`, `Rc`, or `&`) at some point to make `List` representable
```

می‌ببینید که حتی کامپایلر پیشنهاد می‌کند `Box` را امتحان کنید. بنابراین بیایید یک `Box` در اطراف List قرار دهیم:

```rust
struct List {
    item: Option<Box<List>>,
}
fn main() {}
```

اکنون کامپایلر با `List` مشکلی ندارد، زیرا همه چیز پشت یک `Box` قرار دارد و اندازه یک `Box` را می‌داند. یک لیست بسیار ساده می‌تواند شبیه به این باشد:

```rust
struct List {
    item: Option<Box<List>>,
}

impl List {
    fn new() -> List {
        List {
            item: Some(Box::new(List { item: None })),
        }
    }
}

fn main() {
    let mut my_list = List::new();
}
```

حتی بدون دیتا و ورودی هم کمی پیچیده است و Rust از این نوع الگو زیاد استفاده نمی‌کند. زیرا همانطور که می دانید Rust قوانین سختگیرانه‌ای در مورد قرض گرفتن و مالکیت دارد. اما اگر می‌خواهید فهرستی مانند این(یک لیست پیوندی) بسازید، `Box` می‌تواند کمک کند.

یک `Box` همچنین به شما امکان می‌دهد از `std::mem::drop` روی آن استفاده کنید، زیرا روی heap قرار دارد. که گاهی اوقات می‌تواند کارهایی را راحت‌تر کند.


