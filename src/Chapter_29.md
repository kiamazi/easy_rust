# مجموعه‌های دیگر

تایپ‌های مجموعه‌ای زیادی در Rust وجود دارند. می‌توانید آنها را در مستندات کتابخانه استاندارد در این آدرس: [https://doc.rust-lang.org/beta/std/collections/](https://doc.rust-lang.org/beta/std/collections/) ببینید. این صفحه توضیحات خوبی برای چرایی استفاده از هر کدام از تایپ‌ها دارد، بنابراین اگر نمی‌دانید چه مجموعه‌ای را می‌خواهید، سری به این صفحه بزنید. این مجموعه‌ها همه در `std::collections` کتابخانه استاندارد هستند. بهترین راه برای استفاده از آن‌ها، استفاده از عبارت `use` برای `import` کردن آن‌هاست، همانطور که با `enum`ها انجام دادیم. 

ما با `HashMap` شروع می‌کنیم، که بسیار رایج است.

## HashMap (و BTreeMap)

‫HashMap مجموعه‌ای است که از **کلید**ها و **مقدار**ها ساخته شده است. شما از کلید برای جستجوی مقداری که با کلید مطابقت دارد استفاده می‌کنید. می‌توانید یک `HashMap` جدید را با `HashMap::new()` ایجاد و از `.insert(key, value)` برای افزودن یک کلید-مقدار استفاده کنید.

در نظر داشته باشید که `HashMap` مجموعه‌ی مرتب شده یا دارای ترتیب ثابت نیست، بنابراین اگر همه کلیدهای یک `HashMap` را با هم چاپ کنید، احتمالا هر بار با ترتیب متفاوتی چاپ می‌شوند. بیایید با هم یک مثال را ببینیم:

```rust
use std::collections::HashMap; // This is so we can just write HashMap instead of std::collections::HashMap every time

struct City {
    name: String,
    population: HashMap<u32, u32>, // This will have the year and the population for the year
}

fn main() {

    let mut tallinn = City {
        name: "Tallinn".to_string(),
        population: HashMap::new(), // So far the HashMap is empty
    };

    tallinn.population.insert(1372, 3_250); // insert three dates
    tallinn.population.insert(1851, 24_000);
    tallinn.population.insert(2020, 437_619);


    for (year, population) in tallinn.population { // The HashMap is HashMap<u32, u32> so it returns a two items each time
        println!("In the year {} the city of {} had a population of {}.", year, tallinn.name, population);
    }
}
```

ممکن است این را چاپ کند:

```text
In the year 1372 the city of Tallinn had a population of 3250.
In the year 2020 the city of Tallinn had a population of 437619.
In the year 1851 the city of Tallinn had a population of 24000.
```

یا شاید این چاپ شود:

```text
In the year 1851 the city of Tallinn had a population of 24000.
In the year 2020 the city of Tallinn had a population of 437619.
In the year 1372 the city of Tallinn had a population of 3250.
```

همان‌طور که می‌بینید که هیچ ترتیب ثابتی در کار نیست.

اگر `HashMap`ی می‌خواهید که بتوانید آن را مرتب کنید، می‌توانید از `BTreeMap` استفاده کنید. در واقع آنها بسیار شبیه یکدیگر هستند، بنابراین ما می‌توانیم به سرعت `HashMap` خود را به یک `BTreeMap` تغییر دهیم. می‌بینید که تقریبا همان کد است:

```rust
use std::collections::BTreeMap; // Just change HashMap to BTreeMap

struct City {
    name: String,
    population: BTreeMap<u32, u32>, // Just change HashMap to BTreeMap
}

fn main() {

    let mut tallinn = City {
        name: "Tallinn".to_string(),
        population: BTreeMap::new(), // Just change HashMap to BTreeMap
    };

    tallinn.population.insert(1372, 3_250);
    tallinn.population.insert(1851, 24_000);
    tallinn.population.insert(2020, 437_619);

    for (year, population) in tallinn.population {
        println!("In the year {} the city of {} had a population of {}.", year, tallinn.name, population);
    }
}
```

اکنون همیشه چاپ خواهد شد:

```text
In the year 1372 the city of Tallinn had a population of 3250.
In the year 1851 the city of Tallinn had a population of 24000.
In the year 2020 the city of Tallinn had a population of 437619.
```

بیایید به `HashMap` برگردیم.

با قرار دادن نام کلید در براکت‌های مربعی `[ ]` می‌توانید مقداری که آن کلید در `HashMap` ذخیره کرده را دریافت کنید. در مثال بعدی، مقدار کلید `Bielefeld` را که `Germany` است، به دست می‌آوریم. اما مراقب باشید، زیرا در صورت وجود نداشتن کلید، برنامه از کار می‌افتد. برای مثال، اگر بنویسید `println!("{:?}", city_hashmap["Bielefeldd"]);` برنامه از کار خواهد افتاد، زیرا کلید `Bielefeldd` وجود ندارد.

اگر مطمئن نیستید که یک کلید وجود دارد، می‌توانید از `.get()` استفاده کنید که یک `Option` را برمی‌گرداند. اگر وجود داشته باشد، `Some(value)` خواهد بود، و در غیر این صورت به جای خراب کردن برنامه، `None` را دریافت خواهید کرد. به همین دلیل `.get()` راه امن‌تری برای دریافت مقدار از `HashMap` است.

```rust
use std::collections::HashMap;

fn main() {
    let canadian_cities = vec!["Calgary", "Vancouver", "Gimli"];
    let german_cities = vec!["Karlsruhe", "Bad Doberan", "Bielefeld"];

    let mut city_hashmap = HashMap::new();

    for city in canadian_cities {
        city_hashmap.insert(city, "Canada");
    }
    for city in german_cities {
        city_hashmap.insert(city, "Germany");
    }

    println!("{:?}", city_hashmap["Bielefeld"]);
    println!("{:?}", city_hashmap.get("Bielefeld"));
    println!("{:?}", city_hashmap.get("Bielefeldd"));
}
```

این را چاپ خواهد کرد:

```text
"Germany"
Some("Germany")
None
```

این به این دلیل است که *Bielefeld* وجود دارد، اما *Bielefeldd* وجود ندارد.

اگر کلیدی از قبل در یک `HashMap` وجود داشته باشد و سعی کنید دوباره کلیدی با همان نام را اضافه کنید، مقدار قبلی کلید بازنویسی خواهد شد:

```rust
use std::collections::HashMap;

fn main() {
    let mut book_hashmap = HashMap::new();

    book_hashmap.insert(1, "L'Allemagne Moderne");
    book_hashmap.insert(1, "Le Petit Prince");
    book_hashmap.insert(1, "섀도우 오브 유어 스마일");
    book_hashmap.insert(1, "Eye of the World");

    println!("{:?}", book_hashmap.get(&1));
}
```

این کد `Some("Eye of the World")` را چاپ می‌کند، زیرا آخرین موردی بود که از `.insert()` برای آن استفاده کردید.

بررسی وجود یک ورودی آسان است، می‌توانید با `.get()` نتیجه‌ی `Option` پاسخ را بررسی کنید:

```rust
use std::collections::HashMap;

fn main() {
    let mut book_hashmap = HashMap::new();

    book_hashmap.insert(1, "L'Allemagne Moderne");

    if book_hashmap.get(&1).is_none() { // is_none() returns a bool: true if it's None, false if it's Some
        book_hashmap.insert(1, "Le Petit Prince");
    }

    println!("{:?}", book_hashmap.get(&1));
}
```

این `Some("L\'Allemagne Moderne")` را چاپ می کند زیرا از قبل کلیدی برای `1` وجود داشت، بنابراین ما `Le Petit Prince` را وارد نکردیم.

‫`HashMap` یک متد بسیار جالب به نام `.entry()` دارد که قطعا می‌خواهید آن را امتحان کنید. با آن می‌توانید سعی کنید یک ورودی را بررسی کنید، اگر کلید از قبل وجود داشت مقدار آن را بر می‌گرداند و اگر از قبل وجود نداشت می‌توانید از متدی دیگری مانند `.or_insert()` برای درج مقدار کلید استفاده کنید. بخش جالب این است که در پاسخ، یک reference قابل تغییر به شما بر می‌گرداند که در صورت نیاز مقدار ذخیره شده را تغییر دهید. 

اولین مثال ما کدی است که در آن هر بار که عنوان کتاب را در `HashMap` وارد می‌کنیم، اگر آن عنوان وجود نداشت، `true` را به عنوان مقدار به آن اختصاص می‌دهیم.

بیایید تصور کنیم که یک کتابخانه داریم و می‌خواهیم وضعیت کتاب‌هایمان را پیگیری کنیم.

```rust
use std::collections::HashMap;

fn main() {
    let book_collection = vec!["L'Allemagne Moderne", "Le Petit Prince", "Eye of the World", "Eye of the World"]; // Eye of the World appears twice

    let mut book_hashmap = HashMap::new();

    for book in book_collection {
        book_hashmap.entry(book).or_insert(true);
    }
    for (book, true_or_false) in book_hashmap {
        println!("Do we have {}? {}", book, true_or_false);
    }
}
```

این را چاپ می‌کند:

```text
Do we have Eye of the World? true
Do we have Le Petit Prince? true
Do we have L'Allemagne Moderne? true
```

اما این دقیقا همان چیزی نیست که ما می خواهیم. شاید بهتر باشد تعداد کتاب ها را بشماریم تا بدانیم از *Eye of the World* دو نسخه داریم. ابتدا بیایید ببینیم `.entry()` و `.or_insert()` چه می‌کنند. `.entry()` در واقع یک `enum` به نام `Entry` برمی‌گرداند:

```rust
pub fn entry(&mut self, key: K) -> Entry<K, V> // 🚧
```


[این صفحه‌ی مستندات Entry است](https://doc.rust-lang.org/std/collections/hash_map/enum.Entry.html). اینجا یک نسخه ساده از کد را داریم. `K` به معنای کلید(Key) و `V` به معنای مقدار(Value) است.

```rust
// 🚧
use std::collections::hash_map::*;

enum Entry<K, V> {
    Occupied(OccupiedEntry<K, V>),
    Vacant(VacantEntry<K, V>),
}
```

وقتی `.or_insert()` را فراخوانی می‌کنیم، به enum نگاه می‌کند و تصمیم می‌گیرد که چه کاری انجام دهد.

```rust
fn or_insert(self, default: V) -> &mut V { // 🚧
    match self {
        Occupied(entry) => entry.into_mut(),
        Vacant(entry) => entry.insert(default),
    }
}
```

بخش جالب این است که یک reference قابل تغییر `mut` را برمی‌گرداند: `&mut V`. به این معنی که می‌توانید از `let` برای پیوست کردن آن به یک متغیر استفاده کنید، و با تغییر مقدار متغیر، مقدار را در `HashMap` نیز تغییر دهید. حالا کد مثال قبلی را اصلاح می‌کنیم، اگر ورودی مورد نظر وجود نداشته باشد، برای هر کتاب یک عدد 0 درج می کنیم. و اگر ورودی از قبل موجود باشد، برای افزایش تعداد از `+= 1` در reference استفاده می‌کنیم. حالا کد ما به این شکل در می‌آید:

```rust
use std::collections::HashMap;

fn main() {
    let book_collection = vec!["L'Allemagne Moderne", "Le Petit Prince", "Eye of the World", "Eye of the World"];

    let mut book_hashmap = HashMap::new();

    for book in book_collection {
        let return_value = book_hashmap.entry(book).or_insert(0); // return_value is a mutable reference. If nothing is there, it will be 0
        *return_value +=1; // Now return_value is at least 1. And if there was another book, it will go up by 1
    }

    for (book, number) in book_hashmap {
        println!("{}, {}", book, number);
    }
}
```


بخش مهم عبارت است از `let return_value = book_hashmap.entry(book).or_insert(0);`. اگر `let` را بردارید، `book_hashmap.entry(book).or_insert(0)` را دریافت خواهید کرد. بدون `let` پاسخی که بر می‌گردد هیچ اهمیتی ندارد: 0 را وارد می کند و هیچ کس reference قابل تغییر به این مقدار را نمی‌گیرد. بنابراین ما آن را به `return_value` متصل می کنیم تا بتوانیم 0 را نگه داریم. سپس مقدار را، 1 واحد افزایش می‌دهیم، که به همین دلیل، مقدار حداقل برای هر کتابی که وارد لیست `HashMap` ما می‌شود 1 خواهد بود. به همین ترتیب وقتی `.entry()` دوباره به *Eye of the World* بر می‌خورد، چون کلید از قبل وجود داشته، مقدار جدیدی برای آن وارد نمی‌کند و یک reference تغییر پذیر به مقدار قبلی را بر می‌گرداند، `&mut 1` و ما آن را به 2 افزایش می‌دهیم، و در نهایت این خروجی را چاپ می‌کند:

```text
L'Allemagne Moderne, 1
Le Petit Prince, 1
Eye of the World, 2
```


همچنین می‌توانید کارهای دیگری را با `.or_insert()` انجام دهید، مانند insert کردن یک vec به عنوان Value و سپس push کردن به آن vec. بیایید تصور کنیم که از مردان و زنان در خیابان پرسیده‌ایم که درباره یک سیاستمدار چه فکری می‌کنند و از آنها بخواهیم از 0 تا 10 به او امتیاز بدهند. سپس می‌خواهیم اعداد را کنار هم بگذاریم تا ببینیم آیا آن سیاستمدار در بین مردان محبوبیت بیشتری دارد یا زنان. کد ما می‌تواند به این شکل باشد:


```rust
use std::collections::HashMap;

fn main() {
    let data = vec![ // This is the raw data
        ("male", 9),
        ("female", 5),
        ("male", 0),
        ("female", 6),
        ("female", 5),
        ("male", 10),
    ];

    let mut survey_hash = HashMap::new();

    for item in data { // This gives a tuple of (&str, i32)
        survey_hash.entry(item.0).or_insert(Vec::new()).push(item.1); // This pushes the number into the Vec inside
    }

    for (male_or_female, numbers) in survey_hash {
        println!("{:?}: {:?}", male_or_female, numbers);
    }
}
```

این را چاپ می‌کند:

```text
"female", [5, 6, 5]
"male", [9, 0, 10]
```

خط مهم این است: `survey_hash.entry(item.0).or_insert(Vec::new()).push(item.1);`. اگر با «female» مواجه شد، بررسی می کند که آیا کلید «female» از قبل در `HashMap` وجود دارد یا نه. اگر نه، این کلید را می‌سازد و یک `Vec::new()` به عنوان مقدار آن وارد می‌کند، و بعد از آن امتیاز سیاستمدار را به وکتور ساخته شده push می‌کند. اما اگر کلید «female» از قبل در `HashMap` وجود داشت، یک Vec جدید به عنوان مقدار وارد نمی‌کند و تنها عدد امتیاز را به وکتور push می‌کند.

## HashSet و BTreeSet

یک `HashSet` در واقع یک `HashMap` است که فقط کلید دارد. در بالای [صفحه HashSet](https://doc.rust-lang.org/std/collections/struct.HashSet.html) به این شکل آن را  توضیح می‌دهد:

```text
A hash set implemented as a HashMap where the value is ().
```
«یک پیاده سازی از HashMap که مقدار در آن () است.» بنابراین یک `HashMap` است با کلیدهایش، اما بدون مقدار برای کلید‌ها.

اگر فقط می‌خواهید بدانید که آیا یک کلید وجود دارد یا وجود ندارد، اغلب از `HashSet` استفاده می‌کنید.

تصور کنید که 100 عدد تصادفی دارید و هر عدد بین 1 تا 100 است. اگر کدی برای ساختن این اعداد بنویسید، احتمال دارد که برخی از اعداد بیش از یک بار ظاهر شوند، در حالی که برخی دیگر اصلا ظاهر نمی‌شوند. حالا اگر آنها را در `HashSet` قرار دهید، لیستی غیر تکراری و یکتا از تمام اعداد ظاهر شده خواهید داشت.

```rust
use std::collections::HashSet;

fn main() {
    let many_numbers = vec![
        94, 42, 59, 64, 32, 22, 38, 5, 59, 49, 15, 89, 74, 29, 14, 68, 82, 80, 56, 41, 36, 81, 66,
        51, 58, 34, 59, 44, 19, 93, 28, 33, 18, 46, 61, 76, 14, 87, 84, 73, 71, 29, 94, 10, 35, 20,
        35, 80, 8, 43, 79, 25, 60, 26, 11, 37, 94, 32, 90, 51, 11, 28, 76, 16, 63, 95, 13, 60, 59,
        96, 95, 55, 92, 28, 3, 17, 91, 36, 20, 24, 0, 86, 82, 58, 93, 68, 54, 80, 56, 22, 67, 82,
        58, 64, 80, 16, 61, 57, 14, 11];

    let mut number_hashset = HashSet::new();

    for number in many_numbers {
        number_hashset.insert(number);
    }

    let hashset_length = number_hashset.len(); // The length tells us how many numbers are in it
    println!("There are {} unique numbers, so we are missing {}.", hashset_length, 100 - hashset_length);

    // Let's see what numbers we are missing
    let mut missing_vec = vec![];
    for number in 0..100 {
        if number_hashset.get(&number).is_none() { // If .get() returns None,
            missing_vec.push(number);
        }
    }

    print!("It does not contain: ");
    for number in missing_vec {
        print!("{} ", number);
    }
}
```

این را چاپ می‌کند:

```text
There are 66 unique numbers, so we are missing 34.
It does not contain: 1 2 4 6 7 9 12 21 23 27 30 31 39 40 45 47 48 50 52 53 62 65 69 70 72 75 77 78 83 85 88 97 98 99
```

یک `BTreeSet` شبیه `HashSet` است، به همان شکلی که `BTreeMap` شبیه به `HashMap` است. اگر کلیدهای ذخیره شده در یک `HashSet` را چاپ کنیم، نمی‌دانیم ترتیب آن چگونه خواهد بود:

```rust
for entry in number_hashset { // 🚧
    print!("{} ", entry);
}
```

شاید این را چاپ کند، شاید هم نه:

```text
67 28 42 25 95 59 87 11 5 81 64 34 8 15 13 86 10 89 63 93 49 41 46 57 60 29 17 22 74 34 8 15 13 86 10 89 63 93 49 41 46 57 60 29 17 22 74 34 8 6 11 6 35 90 56 54 91 19 94 44 3 0 68 80 51 92 24 20 82 26 58 33 55 96 37 66 79 73
```

اما تقریبا هرگز دوبار آن را با یک ترتیب چاپ نخواهد کرد.

در اینجا نیز، اگر به ترتیب ثابت نیاز دارید، می‌توانید `HashSet` خود را به `BTreeSet` تغییر دهید. در کد ما، فقط باید دو تغییر ایجاد کنیم تا از `HashSet` به یک `BTreeSet` سوئیچ کنیم.

```rust
use std::collections::BTreeSet; // Change HashSet to BTreeSet

fn main() {
    let many_numbers = vec![
        94, 42, 59, 64, 32, 22, 38, 5, 59, 49, 15, 89, 74, 29, 14, 68, 82, 80, 56, 41, 36, 81, 66,
        51, 58, 34, 59, 44, 19, 93, 28, 33, 18, 46, 61, 76, 14, 87, 84, 73, 71, 29, 94, 10, 35, 20,
        35, 80, 8, 43, 79, 25, 60, 26, 11, 37, 94, 32, 90, 51, 11, 28, 76, 16, 63, 95, 13, 60, 59,
        96, 95, 55, 92, 28, 3, 17, 91, 36, 20, 24, 0, 86, 82, 58, 93, 68, 54, 80, 56, 22, 67, 82,
        58, 64, 80, 16, 61, 57, 14, 11];

    let mut number_btreeset = BTreeSet::new(); // Change HashSet to BTreeSet

    for number in many_numbers {
        number_btreeset.insert(number);
    }
    for entry in number_btreeset {
        print!("{} ", entry);
    }
}
```

اکنون مجموعه‌ی ما همیشه به همین ترتیب چاپ می‌شود:

```text
0 3 5 8 10 11 13 14 15 16 17 18 19 20 22 24 25 26 28 29 32 33 34 35 36 37 38 41 42 43 49 49 5 60 61 63 64 66 67 68 71 73 74 76 79 80 81 82 84 86 87 89 90 91 92 93 94 95 96
```

## BinaryHeap

‫`BinaryHeap` یک تایپ مجموعه‌ای جالب است، زیرا اغلب نامرتب است اما در عین حال کمی نظم دارد. بزرگ‌ترین آیتم را در جلو نگه می‌دارد، اما سایر موارد به هر ترتیبی می‌توانند باشند.

بیایید مانند مثال‌های قبل از یک لیست از اعداد برای مثال استفاده کنیم:

```rust
use std::collections::BinaryHeap;

fn show_remainder(input: &BinaryHeap<i32>) -> Vec<i32> { // This function shows the remainder in the BinaryHeap. Actually an iterator would be
                                                         // faster than a function - we will learn them later.
    let mut remainder_vec = vec![];
    for number in input {
        remainder_vec.push(*number)
    }
    remainder_vec
}

fn main() {
    let many_numbers = vec![0, 5, 10, 15, 20, 25, 30]; // These numbers are in order

    let mut my_heap = BinaryHeap::new();

    for number in many_numbers {
        my_heap.push(number);
    }

    while let Some(number) = my_heap.pop() { // .pop() returns Some(number) if a number is there, None if not. It pops from the front
        println!("Popped off {}. Remaining numbers are: {:?}", number, show_remainder(&my_heap));
    }
}
```

این چاپ می‌شود:

```text
Popped off 30. Remaining numbers are: [25, 15, 20, 0, 10, 5]
Popped off 25. Remaining numbers are: [20, 15, 5, 0, 10]
Popped off 20. Remaining numbers are: [15, 10, 5, 0]
Popped off 15. Remaining numbers are: [10, 0, 5]
Popped off 10. Remaining numbers are: [5, 0]
Popped off 5. Remaining numbers are: [0]
Popped off 0. Remaining numbers are: []
```

می‌توانید ببینید که عدد در اندیس 0 همیشه بزرگترین عدد است: 25، 20، 15، 10، 5، سپس 0. اما اندیس‌های دیگر در هر تکرار متفاوتند.

یک مثال خوب برای نشان دادن استفاده از `BinaryHeap`، مدیریت لیستی از کارهایی است که باید انجام شوند. در اینجا یک `BinaryHeap<(u8, &str)>` ایجاد می‌کنیم که در آن `u8` یک عدد برای مشخص کردن درجه اهمیت کار است. `&str` شرحی از کارهایی است که باید انجام داد.

```rust
use std::collections::BinaryHeap;

fn main() {
    let mut jobs = BinaryHeap::new();

    // Add jobs to do throughout the day
    jobs.push((100, "Write back to email from the CEO"));
    jobs.push((80, "Finish the report today"));
    jobs.push((5, "Watch some YouTube"));
    jobs.push((70, "Tell your team members thanks for always working hard"));
    jobs.push((30, "Plan who to hire next for the team"));

    while let Some(job) = jobs.pop() {
        println!("You need to: {}", job.1);
    }
}
```

همیشه همین خروجی را چاپ می‌کند:

```text
You need to: Write back to email from the CEO
You need to: Finish the report today
You need to: Tell your team members thanks for always working hard
You need to: Plan who to hire next for the team
You need to: Watch some YouTube
```

## VecDeque

‫`VecDeque` یک `Vec` است که مناسب برای بیرون کشیدن آیتم‌ها از آن هم از ابتدای لیست و هم انتهای لیست است. شاید مهم‌ترین دلیل وجود تایپ مجموعه‌ای `VecDeque` در Rust، این باشد که `Vec` برای بیرون کشیدن آخرین آیتم از آن عالی عمل می‌کند، اما در بیرون کشیدن اولین آیتم از آن چندان عالی نیست. وقتی از `.pop()` روی `Vec` استفاده می‌کنید، فقط آخرین مورد در سمت راست را حذف می‌کند و هیچ چیز دیگری جابه‌جا نمی‌شود. اما اگر آن را از قسمت دیگری بردارید، همه موارد سمت راست از یک موقعیت به سمت چپ منتقل می شوند. می‌توانید این را در توضیحات `.remove()` ببینید:


```text
Removes and returns the element at position index within the vector, shifting all elements after it to the left.
```
عنصر را از ایندکس مشخص شده در وکتور حذف و به عنوان پاسخ برمی‌گرداند، و همه عناصر بعد از آن را به چپ منتقل می‌کند.

بنابراین اگر این کار را انجام دهید:

```rust
fn main() {
    let mut my_vec = vec![9, 8, 7, 6, 5];
    my_vec.remove(0);
}
```

`9` را حذف می کند. `8` از ایندکس 1 به ایندکس 0، `7` از ایندکس 2 به 1 و غیره منتقل می‌شود. یک پارکینگ بزرگ را تصور کنید که هر بار که یک ماشین از آن خارج می‌شود، تمام ماشین‌های سمت راست آن باید جابه‌جا شوند.

برای مثال، کد زیر برای کامپیوتر یعنی **خیلی** کار برای انجام. در واقع، اگر آن را در Playground اجرا کنید، احتمالا از کار دست می‌کشد زیرا کار بسیار زیادی است.

```rust
fn main() {
    let mut my_vec = vec![0; 600_000];
    for i in 0..600000 {
        my_vec.remove(0);
    }
}
```

این یک `Vec` از 600,000 (ششصدهزار) صفر است. هر بار که از `remove(0)` روی آن استفاده می‌کنید، هر صفر باقی‌مانده در لیست، یک فاصله به سمت چپ حرکت می‌کند. و البته آن‌را 600,000 بار انجام می‌دهد.

اما لازم نیست در مورد این مشکل هنگام کار با `VecDeque` نگران باشید. معمولا کمی کندتر از `Vec` است، اما اگر مجبور باشید کارها را در هر دو طرف انجام دهید، بسیار سریع‌تر است. شما فقط می‌توانید از `VecDeque::from` با یک `Vec` برای ساختن آن استفاده کنید. بعد از یک اصلاح کوچک، کد ما در بالا به شکل زیر در می‌آید:

```rust
use std::collections::VecDeque;

fn main() {
    let mut my_vec = VecDeque::from(vec![0; 600000]);
    for i in 0..600000 {
        my_vec.pop_front(); // pop_front is like .pop but for the front
    }
}
```

اکنون بسیار سریع‌تر است و Playground به جای تسلیم شدن از اجرای آن، در کمتر از یک ثانیه آن‌را انجام خواهد داد.

در مثال بعدی ما یک `Vec` از کارهایی برای انجام داریم. سپس یک `VecDeque` از آن می‌سازیم و از `.push_front()` برای قرار دادن آنها در جلوی لیست استفاده می‌کنیم، بنابراین اولین آیتمی که اضافه می‌کنیم در سمت راست خواهد ماند. در ضمن هر آیتم یک `(&str، bool)` است: `&str` شرح کاری است که می‌خواهیم انجام بدهیم و `false` به این معنی است که هنوز انجام نشده است. ما از تابع `done()` برای بیرون آوردن یک آیتم از پشت لیست استفاده می‌کنیم، اما نمی‌خواهیم آن را حذف کنیم. در عوض، `false` را به `true` تغییر می‌دهیم و آن را به جلو فشار می‌دهیم تا بتوانیم آن را حفظ کنیم.

در پایان کد ما به این شکل دیده خواهد شد:

```rust
use std::collections::VecDeque;

fn check_remaining(input: &VecDeque<(&str, bool)>) { // Each item is a (&str, bool)
    for item in input {
        if item.1 == false {
            println!("You must: {}", item.0);
        }
    }
}

fn done(input: &mut VecDeque<(&str, bool)>) {
    let mut task_done = input.pop_back().unwrap(); // pop off the back
    task_done.1 = true;                            // now it's done - mark as true
    input.push_front(task_done);                   // put it at the front now
}

fn main() {
    let mut my_vecdeque = VecDeque::new();
    let things_to_do = vec!["send email to customer", "add new product to list", "phone Loki back"];

    for thing in things_to_do {
        my_vecdeque.push_front((thing, false));
    }

    done(&mut my_vecdeque);
    done(&mut my_vecdeque);

    check_remaining(&my_vecdeque);

    for task in my_vecdeque {
        print!("{:?} ", task);
    }
}
```

و در خروجی این چاپ خواهد شد:

```text
You must: phone Loki back
("add new product to list", true) ("send email to customer", true) ("phone Loki back", false)
```


