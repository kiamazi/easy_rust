# Struct
**این فصل را در یوتیوب ببینید: [بخش 1](https://youtu.be/W23uQghBOFk) و [قسمت 2](https://youtu.be/GSVhrjLCuNA)**

با Structها می‌توانید تایپ‌های خودتان را ایجاد کنید. شما همیشه از Structها در Rust استفاده خواهید کرد زیرا بسیار راحت هستند. ساختارها با کلمه کلیدی `struct` ایجاد می‌شوند. نام ساختار باید به صورت UpperCamelCase باشد(حروف بزرگ برای هر کلمه، بدون فاصله). اگر یک ساختار را تماما با حروف کوچک بنویسید، کامپایلر به شما آن را گوشزد خواهد کرد.

سه نوع ساختار وجود دارد. 

## unit struct
‫«unit struct» یا «ساختار تک». تک در این‌جا به معنی فقط یک قسمت دارد، نام ساختار. برای ساختار تک، فقط نام و نقطه ویرگول را بنویسید.

```rust
struct FileDirectory;
fn main() {}
```

## tuple struct
‫«tuple struct» یا «ساختار تاپل» یا «ساختار بی‌نام». «بی‌نام» است زیرا فقط باید تایپ‌ها را بنویسید نه نام فیلدها. tuple structها زمانی خوب هستند که به یک ساختار ساده نیاز دارید و نیازی به نام برای هر فیلد ندارید.

```rust
struct Colour(u8, u8, u8);

fn main() {
    let my_colour = Colour(50, 0, 50); // Make a colour out of RGB (red, green, blue)
    println!("The second part of the colour is: {}", my_colour.1);
}
```

این چاپ می‌شود؛ `The second part of the colour is: 0`.

## named struct
«ساختار با نام». این احتمالا رایج‌ترین نوع ساختار است. در این struct شما نام و تایپ فیلدها را در داخل یک بلوک کد `{}` تعریف می‌کنید. توجه داشته باشید که بعد از یک ساختار با نام نقطه‌ویرگول نمی‌گذاریم، زیرا یک بلوک کد کامل است.

```rust
struct Colour(u8, u8, u8); // Declare the same Colour tuple struct

struct SizeAndColour {
    size: u32,
    colour: Colour, // And we put it in our new named struct
}

fn main() {
    let my_colour = Colour(50, 0, 50);

    let size_and_colour = SizeAndColour {
        size: 150,
        colour: my_colour
    };
}
```

فیلدها را با کاما در یک ساختار با نام جدا می‌کنیم. برای آخرین فیلد می‌توانید کاما اضافه کنید یا نه، این به شما بستگی دارد. `SizeAndColour` بعد از `colour` یک کاما داشت:

```rust
struct Colour(u8, u8, u8);

struct SizeAndColour {
    size: u32,
    colour: Colour, // <---
}

fn main() {}
```

اما شما به آن نیاز ندارید هرچند گذاشتن کاما می تواند ایده خوبی باشد، زیرا گاهی اوقات ترتیب فیلدها را تغییر می‌دهید:

```rust
struct Colour(u8, u8, u8); // Declare the same Colour tuple struct

struct SizeAndColour {
    size: u32,
    colour: Colour // No comma here
}

fn main() {}
```

سپس تصمیم می‌گیریم ترتیب را تغییر دهیم...

```rust
struct SizeAndColour {
    colour: Colour // ⚠️ Whoops! Now this doesn't have a comma.
    size: u32,
}

fn main() {}
```

اما به هیچ وجه خیلی مهم نیست، بنابراین می‌توانید انتخاب کنید که از کاما استفاده کنید یا نه.


بیایید یک ساختار `Country` برای مثال ایجاد کنیم. ساختار `Country` دارای فیلدهای `population`، `capital` و `leader_name` است.

```rust
struct Country {
    population: u32,
    capital: String,
    leader_name: String
}

fn main() {
    let population = 500_000;
    let capital = String::from("Elista");
    let leader_name = String::from("Batu Khasikov");

    let kalmykia = Country {
        population: population,
        capital: capital,
        leader_name: leader_name,
    };
}
```

دقت کردید که دوبار یک چیز را نوشتیم؟ `population: population`, `capital: capital` و `leader_name: leader_name`. در واقع، شما نیازی به انجام این کار ندارید. اگر نام فیلد و نام متغیر یکسان است، لازم نیست آن را دو بار بنویسید.

```rust
struct Country {
    population: u32,
    capital: String,
    leader_name: String
}

fn main() {
    let population = 500_000;
    let capital = String::from("Elista");
    let leader_name = String::from("Batu Khasikov");

    let kalmykia = Country {
        population,
        capital,
        leader_name,
    };
}
```


