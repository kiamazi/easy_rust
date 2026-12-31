# بستار(Closure) در توابع

> اگر فصل قبل را نخوانده‌اید، پیشنهاد می‌کنم قبل از ادامه خواندن این فصل، اول بخش «انواع تایپ‌های closure» را از فصل قبل بخوانید.

‫Closure عالی است. اما چگونه آنها را در توابع خودمان قرار دهیم؟

شما می‌توانید توابع خود را بسازید که closureها را می‌گیرند، اما در داخل تابع آنها آزادی کمتری دارند و تایپ آن‌ها را باید حتما تعیین کنید. در خارج از یک تابع، closure می تواند خودش بین `Fn`، `FnMut` و `FnOnce` تصمیم بگیرد، اما در داخل شما باید یکی را انتخاب کنید. بهترین راه برای درک، این است که به چند اعلان تابع نگاه کنیم.

در اینجا یک مثال برای `.all()` داریم. به یاد داریم که این متد، یک iterator(تکرارکننده) را بررسی می‌کرد تا ببیند آیا همه چیز `true` است (بسته به این که تصمیم شما `true` یا `false` است). در بخشی از اعلان آن چنین آمده است:


```rust
    fn all<F>(&mut self, f: F) -> bool    // 🚧
    where
        F: FnMut(Self::Item) -> bool,
```

‫`fn all<F>`: این به شما می‌گوید که یک تایپ عمومی `F` وجود دارد. خود closure همیشه عمومی(جنریک) است زیرا هر بار نوع متفاوتی دارد.

‫`(&mut self, f: F)`: `&mut self` به شما می‌گوید که این یک متد است. `f: F` معمولا چیزی است که برای closure می‌بینید: این نام و تایپ متغیر است. البته هیچ چیز خاصی در مورد `f` و `F` وجود ندارد و می‌توانند نام‌های متفاوتی داشته باشند. اگر می‌خواهید می‌توانید `my_closure: Closure` را بنویسید، مهم نیست. اما در اعلان‌ها تقریبا همیشه `f: F` را می‌بینید.

قسمت بعدی مربوط به closure است: `F: FnMut(Self::Item) -> bool`. در اینجا تصمیم می‌گیرد که closure از نوع `FnMut` باشد، بنابراین می‌تواند مقادیر را تغییر دهد. مقادیر `Self::Item` را تغییر می‌دهد، که تکرارکننده‌ای است که می‌گیرد. و باید `true` یا `false` را برگرداند.

در اینجا یک اعلان بسیار ساده‌تر برای closureداریم:

```rust
fn do_something<F>(f: F)    // 🚧
where
    F: FnOnce(),
{
    f();
}
```

در اینجا تابع `do_something` می‌گوید که یک closure را می‌گیرد، (`FnOnce` را به عنوان مقدار را می گیرد و این closure چیزی به عنوان ورودی نیاز ندارد) و چیزی بر نمی‌گرداند. بنابراین اکنون می‌توانیم این closure را فراخوانی کنیم که هیچ چیزی را نمی‌گیرد و هر کاری که دوست داریم انجام دهیم. ما یک `Vec` ایجاد می کنیم و سپس روی آن تکرار می‌کنیم تا نشان دهیم که تابع ما چه‌طور کار می‌کند.

```rust
fn do_something<F>(f: F)
where
    F: FnOnce(),
{
    f();
}

fn main() {
    let some_vec = vec![9, 8, 10];
    do_something(|| {
        some_vec
            .into_iter()
            .for_each(|x| println!("The number is: {}", x));
    })
}
```

برای مثال واقعی تر، دوباره یک struct به نام `City` ایجاد می‌کنیم. این بار `City` داده‌های بیشتری درباره جمعیت شهر در طول زمان دارد. برای تمام سال‌ها یک `Vec<u32>` و برای همه جمعیت‌ها هم یک `Vec<u32>` دیگر دارد.

‫`City` دو تابع دارد: `new()` برای ایجاد یک `City` جدید و `.city_data()` که یک ورودی closure دارد. وقتی از `.city_data()` استفاده می‌کنیم، به یک closure که سال و جمعیت را به عنوان ورودی می‌گیرد دسترسی داریم، بنابراین می‌توانیم آنچه را که می‌خواهیم با داده‌ها انجام دهیم. تایپ closure هم `FnMut` است بنابراین می‌توانیم داده‌ها را تغییر دهیم. کد ما شبیه به این خواهد بود:

```rust
#[derive(Debug)]
struct City {
    name: String,
    years: Vec<u32>,
    populations: Vec<u32>,
}

impl City {
    fn new(name: &str, years: Vec<u32>, populations: Vec<u32>) -> Self {

        Self {
            name: name.to_string(),
            years,
            populations,
        }
    }

    fn city_data<F>(&mut self, mut f: F) // We bring in self, but only f is generic F. f is the closure

    where
        F: FnMut(&mut Vec<u32>, &mut Vec<u32>), // The closure takes mutable vectors of u32
                                                // which are the year and population data
    {
        f(&mut self.years, &mut self.populations) // Finally this is the actual function. It says
                                                  // "use a closure on self.years and self.populations"
                                                  // We can do whatever we want with the closure
    }
}

fn main() {
    let years = vec![
        1372, 1834, 1851, 1881, 1897, 1925, 1959, 1989, 2000, 2005, 2010, 2020,
    ];
    let populations = vec![
        3_250, 15_300, 24_000, 45_900, 58_800, 119_800, 283_071, 478_974, 400_378, 401_694,
        406_703, 437_619,
    ];
    // Now we can create our city
    let mut tallinn = City::new("Tallinn", years, populations);

    // Now we have a .city_data() method that has a closure. We can do anything we want.

    // First let's put the data for 5 years together and print it.
    tallinn.city_data(|city_years, city_populations| { // We can call the input anything we want
        let new_vec = city_years
            .into_iter()
            .zip(city_populations.into_iter()) // Zip the two together
            .take(5)                           // but only take the first 5
            .collect::<Vec<(_, _)>>(); // Tell Rust to decide the type inside the tuple
        println!("{:?}", new_vec);
    });

    // Now let's add some data for the year 2030
    tallinn.city_data(|x, y| { // This time we just call the input x and y
        x.push(2030);
        y.push(500_000);
    });

    // We don't want the 1834 data anymore
    tallinn.city_data(|x, y| {
        let position_option = x.iter().position(|x| *x == 1834);
        if let Some(position) = position_option {
            println!(
                "Going to delete {} at position {:?} now.",
                x[position], position
            ); // Confirm that we delete the right item
            x.remove(position);
            y.remove(position);
        }
    });

    println!(
        "Years left are {:?}\nPopulations left are {:?}",
        tallinn.years, tallinn.populations
    );
}
```

در نهایت این کد نتیجه تمام دفعاتی را که `.city_data()` فراخوانی کرده‌ایم را چاپ می کند:

```text
[(1372, 3250), (1834, 15300), (1851, 24000), (1881, 45900), (1897, 58800)]
Going to delete 1834 at position 1 now.
Years left are [1372, 1851, 1881, 1897, 1925, 1959, 1989, 2000, 2005, 2010, 2020, 2030]
Populations left are [3250, 24000, 45900, 58800, 119800, 283071, 478974, 400378, 401694, 406703, 437619, 500000]
```


