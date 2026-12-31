# تخریب (Destructuring)

بیایید به تخریب نگاه بیشتری بیندازیم. با استفاده از `let` می‌توانید مقادیر را از یک struct یا enum دریافت کنید. قبل‌تر یاد گرفتیم که به این کار اصطلاحا «تخریب» می‌گوییم، زیرا ما مقادیر یک ساختار را در متغیرهای خارج از ساختار ذخیره می‌کنیم، این کار شبیه به تخریب و تجزیه یک ساختار به عناصر تشکیل دهنده‌اش است. حالا شما مقادیر را جداگانه دارید. ابتدا یک مثال ساده:

```rust
struct Person { // make a simple struct for a person
    name: String,
    real_name: String,
    height: u8,
    happiness: bool
}

fn main() {
    let papa_doc = Person { // create variable papa_doc
        name: "Papa Doc".to_string(),
        real_name: "Clarence".to_string(),
        height: 170,
        happiness: false
    };

    let Person { // destructure papa_doc
        name: a,
        real_name: b,
        height: c,
        happiness: d
    } = papa_doc;

    println!("They call him {} but his real name is {}. He is {} cm tall and is he happy? {}", a, b, c, d);
}
```

این را چاپ می‌کند:

```text
They call him Papa Doc but his real name is Clarence. He is 170 cm tall and is he happy? false
```

می‌بینید که این نوعی حرکت رو به عقب است. ابتدا می‌گوییم `let papa_doc = Person { fields }` برای ایجاد struct. سپس می‌گوییم `let Person { fields } = papa_doc` تا گام قبلی را تخریب کند.

شما نیازی به نوشتن `name: a` ندارید، فقط می‌توانید بنویسید `name`. اما در اینجا `name: a` را نوشتیم زیرا می‌خواستیم از متغیری با نام `a` استفاده کنیم.

حالا یک مثال بزرگ‌تر. در این مثال ما یک struct برای `City` داریم. به آن یک تابع `new` برای ساخت نمونه‌های جدید می‌دهیم. و یک تابع `process_city_values` برای انجام کار با مقادیر. در تابع ما فقط یک `Vec` ایجاد می‌کنیم، اما می‌توانید تصور کنید که پس از تخریب آن می‌توانیم چه کارهای بیشتری انجام دهیم.

```rust
struct City {
    name: String,
    name_before: String,
    population: u32,
    date_founded: u32,
}

impl City {
    fn new(name: String, name_before: String, population: u32, date_founded: u32) -> Self {
        Self {
            name,
            name_before,
            population,
            date_founded,
        }
    }
}

fn process_city_values(city: &City) {
    let City {
        name,
        name_before,
        population,
        date_founded,
    } = city;
        // now we have the values to use separately
    let two_names = vec![name, name_before];
    println!("The city's two names are {:?}", two_names);
}

fn main() {
    let tallinn = City::new("Tallinn".to_string(), "Reval".to_string(), 426_538, 1219);
    process_city_values(&tallinn);
}
```

این چاپ خواهد شد:

```text
The city's two names are ["Tallinn", "Reval"]
```


