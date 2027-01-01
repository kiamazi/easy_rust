# تایپ‌های کپی (copy type)

برخی از تایپ‌ها در Rust بسیار ساده هستند. به آنها **تایپ‌های کپی** یا **copy types** می‌گویند. این تایپ‌های ساده همه در stack ذخیره می‌شوند و کامپایلر اندازه آنها را می‌داند. این بدان معناست که کپی کردن آنها بسیار آسان است، بنابراین کامپایلر همیشه زمانی که برای یک تابع ارسالشان می‌کنید، آن‌ها را کپی می‌کند. همیشه کپی می‌شوند زیرا آنقدر کوچک و ساده هستند که دلیلی برای کپی نکردن وجود ندارد. بنابراین لازم نیست نگران مالکیت این نوع باشید، چرا که مالکیت آن‌ها منتقل نمی‌شود، بلکه یک کپی از آن‌ها به تابع فرستاده می‌شوند و نه خود متغیر و مالکیت آن.

این انواع ساده عبارتند از: اعداد صحیح، اعداد اعشاری، بولی (`true` و `false`)، و `char`.

چگونه متوجه می‌شوید که یک تایپ، کپی را **پیاده سازی می کند**؟  می‌توانید مستندات را بررسی کنید. به عنوان مثال، در اینجا مستندات برای char را نگاه می‌کنیم:

[https://doc.rust-lang.org/std/primitive.char.html](https://doc.rust-lang.org/std/primitive.char.html)

سمت چپ در بخش **Trait Implementations** می‌توانید **Copy**, **Debug** و **Display** را ببینید. بنابراین می‌دانید که یک `char`:

- هنگام ارسال آن به یک تابع کپی می شود (**Copy**)
- می تواند از `{}` برای چاپ استفاده کند (**Display**)
- می تواند از `{:?}` برای چاپ استفاده کند (**Debug**)

```rust
fn prints_number(number: i32) { // There is no -> so it's not returning anything
                             // If number was not copy type, it would take it
                             // and we couldn't use it again
    println!("{}", number);
}

fn main() {
    let my_number = 8;
    prints_number(my_number); // Prints 8. prints_number gets a copy of my_number
    prints_number(my_number); // Prints 8 again.
                              // No problem, because my_number is copy type!
}
```

اما اگر به مستندات String نگاه کنید، خواهید دید که یکی از تایپ‌های کپی نیست.

[https://doc.rust-lang.org/std/string/struct.String.html](https://doc.rust-lang.org/std/string/struct.String.html)

در سمت چپ **Trait Implementations** می توانید به ترتیب حروف الفبا نگاه کنید. A، B، C... می‌بینید که **Copy** در C وجود ندارد. اما **Clone** وجود دارد. **Clone** شبیه **Copy** است، اما معمولا به حافظه بیشتری نیاز دارد. همچنین، باید آن را با `.clone()` فراخوانی کنید. کلون مانند کپی خودبه‌خود انجام نمی‌شود.

در این مثال، `prints_country()` نام کشور را چاپ می‌کند، یک `String`. ما می‌خواهیم آن را دو بار چاپ کنیم، اما نمی‌توانیم:

```rust
fn prints_country(country_name: String) {
    println!("{}", country_name);
}

fn main() {
    let country = String::from("Kiribati");
    prints_country(country);
    prints_country(country); // ⚠️
}
```

ولی حالا دیگر پیام خطا را به خوبی درک می‌کنیم:

```text
error[E0382]: use of moved value: `country`
 --> src\main.rs:4:20
  |
2 |     let country = String::from("Kiribati");
  |         ------- move occurs because `country` has type `std::string::String`, which does not implement the `Copy` trait
3 |     prints_country(country);
  |                    ------- value moved here
4 |     prints_country(country);
  |                    ^^^^^^^ value used here after move
```

بخش مهم این است: `which does not implement the Copy trait` «ویژگی کپی را پیاده‌سازی نکرده». اما در مستندات دیدیم که String ویژگی `Clone` را پیاده سازی می‌کند. بنابراین می توانیم `.clone()` را به کد خود اضافه کنیم. این یک Clone ایجاد می‌کند و ما آن را به تابع ارسال می‌کنیم. اکنون `country` هنوز زنده است، بنابراین می‌توانیم از آن استفاده کنیم.

```rust
fn prints_country(country_name: String) {
    println!("{}", country_name);
}

fn main() {
    let country = String::from("Kiribati");
    prints_country(country.clone()); // make a clone and give it to the function. Only the clone goes in, and country is still alive
    prints_country(country);
}
```

البته، اگر `String` خیلی بزرگ باشد، `.clone()` می‌تواند باعث اشغال حافظه زیادی بشود. یک `String` می‌تواند یک کتاب کامل باشد، و هر بار که `.clone()` را فرا می‌خوانیم، کتاب را کپی می‌کند. بنابراین استفاده از `&` برای ارسال یک reference، راه سریعتری است. به عنوان مثال، این کد یک `&str` را به انتهای یک `String` اضافه می‌کند و سپس هر بار که از آن در یک تابع استفاده می‌شود، یک کلون از آن ایجاد می‌کند:

```rust
fn get_length(input: String) { // Takes ownership of a String
    println!("It's {} words long.", input.split_whitespace().count()); // splits to count the number of words
}

fn main() {
    let mut my_string = String::new();
    for _ in 0..50 {
        my_string.push_str("Here are some more words "); // push the words on
        get_length(my_string.clone()); // gives it a clone every time
    }
}
```

این را چاپ می‌کند:

```text
It's 5 words long.
It's 10 words long.
...
It's 250 words long.
```

این کد ۵۰ کلون(شبیه‌سازی) می‌سازد.

در اینجا همان کد را دوباره می‌نویسیم که به جای clone از یک reference استفاده می‌کند که روش بهتری است:

```rust
fn get_length(input: &String) {
    println!("It's {} words long.", input.split_whitespace().count());
}

fn main() {
    let mut my_string = String::new();
    for _ in 0..50 {
        my_string.push_str("Here are some more words ");
        get_length(&my_string);
    }
}
```

صفر به جای 50 کلون.


