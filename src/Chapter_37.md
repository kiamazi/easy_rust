# تکرار کننده (iterator)

تکرار کننده ساختاری است که می‌تواند آیتم‌های مجموعه را یک به یک به شما بدهد. در واقع، ما قبلا از تکرارکننده‌ها زیاد استفاده کرده‌ایم: حلقه `for` به شما یک تکرارکننده می‌دهد. هنگامی که می‌خواهید از iterator استفاده کنید، باید نوع آن را انتخاب کنید:

## iter / iter_mut / into_iter
- ‫`.iter()` برای تکرار کننده‫ referenceها
- ‫`.iter_mut()` برای تکرار کننده‫ referenceهای قابل تغییر
- ‫`.into_iter()` برای تکرار کننده مقادیر‫ (نه referenceها)

حلقه `for` در واقع فقط یک تکرارکننده است که مالک مقادیر خود است. به همین دلیل است که می‌تواند آن‌ها را قابل تغییر کند و می‌توانید هنگام استفاده از for، آن مقادیر را تغییر دهید.

می‌توانیم از تکرار کننده‌ها مانند این استفاده کنیم:

```rust
fn main() {
    let vector1 = vec![1, 2, 3]; // we will use .iter() and .into_iter() on this one
    let vector1_a = vector1.iter().map(|x| x + 1).collect::<Vec<i32>>();
    let vector1_b = vector1.into_iter().map(|x| x * 10).collect::<Vec<i32>>();

    let mut vector2 = vec![10, 20, 30]; // we will use .iter_mut() on this one
    vector2.iter_mut().for_each(|x| *x += 100);

    println!("{:?}", vector1_a);
    println!("{:?}", vector2);
    println!("{:?}", vector1_b);
}
```

این را چاپ می‌کند:

```text
[2, 3, 4]
[110, 120, 130]
[10, 20, 30]
```

## map و foreach
در دو مورد اول از متدی به نام `.map()` استفاده کردیم. این متد به شما امکان می‌دهد روی هر آیتم کاری انجام دهید، سپس مقدار جدید آن آیتم را باز گردانید. در آخرین مورد از متد `.for_each()` استفاده کردیم. این متد فقط به شما امکان می‌دهد برای هر آیتم کاری انجام دهید، اما مقدار بازگشتی ندارد. `.iter_mut()` به اضافه `for_each()` اساسا فقط یک حلقه `for` است. در داخل هر متد می‌توانیم برای هر آیتم یک نام بگذاریم (که آن را x نامیدیم) و از آن برای تغییر آن استفاده کنیم. به این موارد closure(بستار) می‌گویند و در قسمت بعدی با آن‌ها آشنا خواهیم شد.

بیایید یک بار دیگر مثال بالا را مرور کنیم.

ابتدا از `.iter()` روی `vector1` برای دریافت referenceها استفاده کردیم. هر آیتم را با 1 جمع کردیم و آن را به یک Vec جدید تبدیل کردیم. `vector1` هنوز زنده است زیرا ما فقط از referenceها استفاده کردیم: ما خود مقادیر را از آن نگرفتیم. اکنون `vector1` و یک Vec جدید به نام `vector1_a` داریم. از آنجایی که `.map()` فقط مقادیر را بر می‌گرداند، باید از `.collect()` برای تبدیل آن به `Vec` استفاده کنیم.

سپس از `into_iter` برای به دست آوردن یک تکرار کننده بر اساس مقدار از `vector1` استفاده کردیم. این `vector1` را از بین می‌برد(`into_iter` مالکیت آن را می‌گیرد و برای خود نگه می‌دارد)، این کاری است که `into_iter()` انجام می‌دهد. بنابراین بعد از اینکه `vector1_b` را ساختیم، دیگر نمی توانیم از `vector1` استفاده کنیم.

در نهایت از `.iter_mut()` برای `vector2` استفاده کردیم. قابل تغییر است، بنابراین ما نیازی به استفاده از `.collect()` برای ایجاد یک Vec جدید نداریم. در عوض، مقادیر را در همان Vec با مراجع قابل تغییر تغییر می‌دهیم. بنابراین `vector2` هنوز وجود دارد. از آنجا که ما به یک Vec جدید نیاز نداریم، از `for_each` استفاده می‌کنیم: این دقیقا مانند یک حلقه `for` است.


## چگونه یک تکرار کننده کار می‌کند

یک تکرار کننده با استفاده از روشی به نام `.next()` کار می‌کند که یک `Option` را باز می‌گرداند. وقتی از یک تکرار کننده استفاده می‌کنید، Rust بارها و بارها `next()` را فرا می‌خواند. اگر `Some` دریافت کرد، ادامه می‌دهد. اگر `None` دریافت کرد، متوقف می‌شود.

آیا ماکرو `assert_eq!` را به خاطر دارید؟ در مستندات، شما همیشه آن را می‌بینید. در اینجا `assert_eq!` به خوبی به ما نشان می‌دهد که یک تکرار کننده چگونه کار می‌کند.

```rust
fn main() {
    let my_vec = vec!['a', 'b', '거', '柳']; // Just a regular Vec

    let mut my_vec_iter = my_vec.iter(); // This is an Iterator type now, but we haven't called it yet

    assert_eq!(my_vec_iter.next(), Some(&'a'));  // Call the first item with .next()
    assert_eq!(my_vec_iter.next(), Some(&'b'));  // Call the next
    assert_eq!(my_vec_iter.next(), Some(&'거')); // Again
    assert_eq!(my_vec_iter.next(), Some(&'柳')); // Again
    assert_eq!(my_vec_iter.next(), None);        // Nothing is left: just None
    assert_eq!(my_vec_iter.next(), None);        // You can keep calling .next() but it will always be None
}
```

## impl Iterator for <YOUR_TYPE>
پیاده سازی `Iterator` برای struct یا enum خودتان خیلی سخت نیست. ابتدا بیایید یک کتابخانه برای کتاب‌هایمان بسازیم و بعد در مورد گسترش آن فکر کنیم.

```rust
#[derive(Debug)] // we want to print it with {:?}
struct Library {
    library_type: LibraryType, // this is our enum
    books: Vec<String>, // list of books
}

#[derive(Debug)]
enum LibraryType { // libraries can be city libraries or country libraries
    City,
    Country,
}

impl Library {
    fn add_book(&mut self, book: &str) { // we use add_book to add new books
        self.books.push(book.to_string()); // we take a &str and turn it into a String, then add it to the Vec
    }

    fn new() -> Self { // this creates a new Library
        Self {
            library_type: LibraryType::City, // most are in the city so we'll choose City
                                             // most of the time
            books: Vec::new(),
        }
    }
}

fn main() {
    let mut my_library = Library::new(); // make a new library
    my_library.add_book("The Doom of the Darksword"); // add some books
    my_library.add_book("Demian - die Geschichte einer Jugend");
    my_library.add_book("구운몽");
    my_library.add_book("吾輩は猫である");

    println!("{:?}", my_library.books); // we can print our list of books
}
```

کد به خوبی کار می‌کند. اکنون می‌خواهیم `Iterator` را برای کتابخانه پیاده‌سازی کنیم تا بتوانیم از آن در حلقه `for` استفاده کنیم. در حال حاضر اگر یک حلقه `for` را امتحان کنیم، کار نمی‌کند:

```rust
for item in my_library {
    println!("{}", item); // ⚠️
}
```

می‌گوید:

```text
error[E0277]: `Library` is not an iterator
  --> src\main.rs:47:16
   |
47 |    for item in my_library {
   |                ^^^^^^^^^^ `Library` is not an iterator
   |
   = help: the trait `std::iter::Iterator` is not implemented for `Library`
   = note: required by `std::iter::IntoIterator::into_iter`
```

اما می‌توانیم Library را با `impl Iterator for Library` به یک تکرارکننده تبدیل کنیم. اطلاعات مربوط به ویژگی `Iterator` در اینجا در کتابخانه استاندارد موجود است: [https://doc.rust-lang.org/std/iter/trait.Iterator.html](https://doc.rust-lang.org/std/iter/trait.Iterator.html)

در سمت چپ بالای صفحه می‌گوید: `Associated Types: Item`(تایپ‌های مرتبط: Item) و `Required Methods: next`(متدهای مورد نیاز: next). تایپ مرتبط ما `String` خواهد بود، زیرا می‌خواهیم تکرارکننده Stringها را به ما بدهد.

در همان صفحه مستندات یک مثال هست:

```rust
// an iterator which alternates between Some and None
struct Alternate {
    state: i32,
}

impl Iterator for Alternate {
    type Item = i32;

    fn next(&mut self) -> Option<i32> {
        let val = self.state;
        self.state = self.state + 1;

        // if it's even, Some(i32), else None
        if val % 2 == 0 {
            Some(val)
        } else {
            None
        }
    }
}

fn main() {}
```

می‌توانید ببینید که در زیر `impl Iterator for Alternate` نوشته شده است `type Item = i32`. این همان تایپ مرتبط است.

به کتابخانه‌ی خودمان برگردیم. تکرارکننده ما برای فهرست کتاب‌های ما خواهد بود که یک `Vec<String>` است. وقتی next را فراخوانی می‌کنیم، یک `String` به ما می‌دهد. بنابراین ما `type Item = String;` را خواهیم نوشت. این تایپ مرتبط ماست.

برای پیاده سازی `Iterator`، باید تابع `fn next()` را بنویسید. اینجاست که شما تصمیم می‌گیرید که تکرار کننده چه کاری انجام دهد. برای `Library` ما، می‌خواهیم ابتدا آخرین کتاب‌ها را به ما بدهد. بنابراین ما از `match` با `.pop()` استفاده می‌کنیم که اگر `Some` باشد آخرین مورد را حذف می‌کند. ما همچنین می‌خواهیم کنار هر آیتم " is found!"(پیدا شد!) هم چاپ بشود. حالا کد ما به این شکل در خواهد آمد:

```rust
#[derive(Debug, Clone)]
struct Library {
    library_type: LibraryType,
    books: Vec<String>,
}

#[derive(Debug, Clone)]
enum LibraryType {
    City,
    Country,
}

impl Library {
    fn add_book(&mut self, book: &str) {
        self.books.push(book.to_string());
    }

    fn new() -> Self {
        Self {
            library_type: LibraryType::City,
            // most of the time
            books: Vec::new(),
        }
    }
}

impl Iterator for Library {
    type Item = String;

    fn next(&mut self) -> Option<String> {
        match self.books.pop() {
            Some(book) => Some(book + " is found!"), // Rust allows String + &str
            None => None,
        }
    }
}

fn main() {
    let mut my_library = Library::new();
    my_library.add_book("The Doom of the Darksword");
    my_library.add_book("Demian - die Geschichte einer Jugend");
    my_library.add_book("구운몽");
    my_library.add_book("吾輩は猫である");

    for item in my_library.clone() { // we can use a for loop now. Give it a clone so Library won't be destroyed
        println!("{}", item);
    }
}
```

این را چاپ می‌کند:

```text
吾輩は猫である is found!
구운몽 is found!
Demian - die Geschichte einer Jugend is found!
The Doom of the Darksword is found!
```


