# ماکروی `todo!`

گاهی اوقات می‌خواهید کدتان را به شکل شماتیک بنویسید تا به شما کمک کند پروژه خود را تصور کنید. به عنوان مثال، یک پروژه ساده را برای انجام کاری با کتاب‌هایتان تصور کنید. کد زیر اسکلت‌بندی چیزی است که به نوشتن آن فکر می‌کنیم:

```rust
struct Book {} // Okay, first I need a book struct.
               // Nothing in there yet - will add later

enum BookType { // A book can be hardcover or softcover, so add an enum
    HardCover,
    SoftCover,
}

fn get_book(book: &Book) -> Option<String> {} // ⚠️ get_book should take a &Book and return an Option<String>

fn delete_book(book: Book) -> Result<(), String> {} // delete_book should take a Book and return a Result...
                                                    // TODO: impl block and make these functions methods...
fn check_book_type(book_type: &BookType) { // Let's make sure the match statement works
    match book_type {
        BookType::HardCover => println!("It's hardcover"),
        BookType::SoftCover => println!("It's softcover"),
    }
}

fn main() {
    let book_type = BookType::HardCover;
    check_book_type(&book_type); // Okay, let's check this function!
}
```

اما Rust از `get_book` و `delete_book` راضی نیست. می‌گوید:

```text
error[E0308]: mismatched types
  --> src\main.rs:32:29
   |
32 | fn get_book(book: &Book) -> Option<String> {}
   |    --------                 ^^^^^^^^^^^^^^ expected enum `std::option::Option`, found `()`
   |    |
   |    implicitly returns `()` as its body has no tail or `return` expression
   |
   = note:   expected enum `std::option::Option<std::string::String>`
           found unit type `()`

error[E0308]: mismatched types
  --> src\main.rs:34:31
   |
34 | fn delete_book(book: Book) -> Result<(), String> {}
   |    -----------                ^^^^^^^^^^^^^^^^^^ expected enum `std::result::Result`, found `()`
   |    |
   |    implicitly returns `()` as its body has no tail or `return` expression
   |
   = note:   expected enum `std::result::Result<(), std::string::String>`
           found unit type `()`
```

ولی ما در حال حاضر به `get_book` و `delete_book` اهمیتی نمی‌دهیم. اینجاست که می توانید از `todo!()` استفاده کنید. اگر آن را به تابع اضافه کنید، Rust دیگر شکایتی نمی‌کند و کد را کامپایل می‌کند.

```rust
struct Book {}

fn get_book(book: &Book) -> Option<String> {
    todo!() // todo means "I will do it later, please be quiet"
}

fn delete_book(book: Book) -> Result<(), String> {
    todo!()
}

fn main() {}
```

کد کامپایل می‌شود و می‌توانید نتیجه `check_book_type` را ببینید: `It's hardcover`

اما مراقب باشید، زیرا فقط کامپایل می‌شود اما نمی توانید از تابع استفاده کنید. اگر تابعی را با `todo!()` در داخل آن فراخوانی کنید، برنامه دچار وحشت می‌شود(panic).

همچنین، توابع `todo!()` به تایپ ورودی و خروجی واقعی نیاز دارند. اگر فقط این را بنویسید، کامپایل نمی شود:

```rust
struct Book {}

fn get_book(book: &Book) -> WorldsBestType { // ⚠️
    todo!()
}

fn main() {}
```

خواهد گفت:

```text
error[E0412]: cannot find type `WorldsBestType` in this scope
  --> src\main.rs:32:29
   |
32 | fn get_book(book: &Book) -> WorldsBestType {
   |                             ^^^^^^^^^^^^^^ not found in this scope
```

‫`todo!()` در واقع همان کاری را می‌کند که ماکرو دیگری به نام `unimplemented!()` انجام می‌دهد. برنامه‌نویسان از `unimplemented!()` استفاده زیادی می‌کردند، اما نوشتن نامش طولانی بود، بنابراین `todo!()` را ایجاد کردند که کوتاه‌تر است.


