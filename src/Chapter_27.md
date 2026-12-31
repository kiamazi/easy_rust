# پیاده‌سازی structها و enumها (impl)

از اینجا می‌توانید شروع به دادن قدرت واقعی به structها و enumهای خود کنید. برای فراخوانی توابع در `struct` یا `enum`، از یک بلوک `impl` استفاده کنید. به این توابع **متد**(`method`) می‌گویند. دو نوع متد در بلوک `impl` وجود دارد.

-  متدها: `self` (یا `&self` یا `&mut self`) را می‌گیرند. متدهای معمولی از یک `.` (نقطه) استفاده می‌کنند. `.clone()` مثالی از یک متد معمولی است.
- توابع وابسته(که در برخی از زبان ها به عنوان متدهای `static` شناخته می‌شوند): `self` را نمی‌گیرند. اینجا منظور از وابسته «مرتبط با ...» است. آنها متفاوت نوشته و فراخوانی می‌شوند، با استفاده از `::`. برای مثال `String::from()` یک تابع وابسته است، و همچنین `Vec::new()`. 
توابع وابسته اغلب برای ایجاد متغیرهای جدید استفاده می‌شوند.

در مثال بعدی ما قصد داریم پیاده‌سازی از حیوانات را بسازیم و آنها را چاپ کنیم.

برای یک `struct` یا `enum` جدید، اگر می‌خواهید از `{:?}` برای چاپ استفاده کنید، باید ویژگی **Debug** را به آن بدهید. اگر `#[derive(Debug)]` را بالای `struct` یا `enum` بنویسید، می‌توانید آن را با `{:?}` چاپ کنید. این پیام‌های دارای `#[]` **خاصیت** نامیده می‌شوند. گاهی اوقات می‌توانید از آنها استفاده کنید تا به کامپایلر بگویید که به ساختار شما توانایی‌هایی مانند `Debug` بدهد. خاصیت‌های زیادی وجود دارد که بعدا با آنها آشنا خواهیم شد. اما `derive` احتمالا رایج‌ترین است و شما آن را در بالای structها و enumها زیاد خواهید دید.

```rust
#[derive(Debug)]
struct Animal {
    age: u8,
    animal_type: AnimalType,
}

#[derive(Debug)]
enum AnimalType {
    Cat,
    Dog,
}

impl Animal {
    fn new() -> Self {
        // Self means Animal.
        // You can also write Animal instead of Self

        Self {
            // When we write Animal::new(), we always get a cat that is 10 years old
            age: 10,
            animal_type: AnimalType::Cat,
        }
    }

    fn change_to_dog(&mut self) { // because we are inside Animal, &mut self means &mut Animal
                                  // use .change_to_dog() to change the cat to a dog
                                  // with &mut self we can change it
        println!("Changing animal to dog!");
        self.animal_type = AnimalType::Dog;
    }

    fn change_to_cat(&mut self) {
        // use .change_to_cat() to change the dog to a cat
        // with &mut self we can change it
        println!("Changing animal to cat!");
        self.animal_type = AnimalType::Cat;
    }

    fn check_type(&self) {
        // we want to read self
        match self.animal_type {
            AnimalType::Dog => println!("The animal is a dog"),
            AnimalType::Cat => println!("The animal is a cat"),
        }
    }
}



fn main() {
    let mut new_animal = Animal::new(); // Associated function to create a new animal
                                        // It is a cat, 10 years old
    new_animal.check_type();
    new_animal.change_to_dog();
    new_animal.check_type();
    new_animal.change_to_cat();
    new_animal.check_type();
}
```

این را چاپ می‌کند:

```text
The animal is a cat
Changing animal to dog!
The animal is a dog
Changing animal to cat!
The animal is a cat
```


به یاد داشته باشید که Self(تایپ Self) و self(متغیر self) اختصار هستند.(اختصار = راه کوتاه برای نوشتن)

بنابراین در کد ما، `Self = Animal`. همچنین `fn change_to_dog(&mut self)` به معنای `fn change_to_dog(&mut Animal)` است.

در اینجا یک مثال کوچک دیگر داریم. این بار از `impl` برای `enum` استفاده خواهیم کرد:

```rust
enum Mood {
    Good,
    Bad,
    Sleepy,
}

impl Mood {
    fn check(&self) {
        match self {
            Mood::Good => println!("Feeling good!"),
            Mood::Bad => println!("Eh, not feeling so good"),
            Mood::Sleepy => println!("Need sleep NOW"),
        }
    }
}

fn main() {
    let my_mood = Mood::Sleepy;
    my_mood.check();
}
```

این عبارت چاپ خواهد شد:

```
Need sleep NOW
```


