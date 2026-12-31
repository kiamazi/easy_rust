# حلقه‌ها

با کمک حلقه‌ها می‌توانید به Rust بگویید که کاری را تا زمانی که بخواهید متوقف شود ادامه دهد.

## loop

شما می‌توانید از `loop` برای شروع حلقه‌ای استفاده کنید که هرگز متوقف نمی‌شود، مگر اینکه به آن بگویید چه زمانی باید «شکسته» (`break`) شود.

```rust
fn main() { // This program will never stop
    loop {

    }
}
```

حالا بیایید به کامپایلر بگوییم چه زمانی حلقه باید شکسته شود

```rust
fn main() {
    let mut counter = 0; // set a counter to 0
    loop {
        counter +=1; // increase the counter by 1
        println!("The counter is now: {}", counter);
        if counter == 5 { // stop when counter == 5
            break;
        }
    }
}
```

این چاپ خواهد شد:

```text
The counter is now: 1
The counter is now: 2
The counter is now: 3
The counter is now: 4
The counter is now: 5
```

### برچسب نام
اگر یک حلقه در داخل یک حلقه دیگر دارید(حلقه‌های تو در تو)، می‌توانید برای هر یک از آن‌ها یک نام انتخاب کنید. با نام‌ها، می‌توانید به Rust بگویید که کدام یک از حلقه‌ها باید شکسته(`break`) شوند. برای نامگذاری حلقه‌ها از `'` (که «تیک» نامیده می‌شود) و یک `:` استفاده کنید:

```rust
fn main() {
    let mut counter = 0;
    let mut counter2 = 0;
    println!("Now entering the first loop.");

    'first_loop: loop {
        // Give the first loop a name
        counter += 1;
        println!("The counter is now: {}", counter);
        if counter > 9 {
            // Starts a second loop inside this loop
            println!("Now entering the second loop.");

            'second_loop: loop {
                // now we are inside 'second_loop
                println!("The second counter is now: {}", counter2);
                counter2 += 1;
                if counter2 == 3 {
                    break 'first_loop; // Break out of 'first_loop so we can exit the program
                }
            }
        }
    }
}
```

نتیجه:

```text
Now entering the first loop.
The counter is now: 1
The counter is now: 2
The counter is now: 3
The counter is now: 4
The counter is now: 5
The counter is now: 6
The counter is now: 7
The counter is now: 8
The counter is now: 9
The counter is now: 10
Now entering the second loop.
The second counter is now: 0
The second counter is now: 1
The second counter is now: 2
```

### بازگرداندن مقدار
در زمان شکستن یک حلقه، شما می‌توانید از `break` برای برگرداندن یک مقدار هم استفاده کنید. باید مقدار را درست بعد از `break` بنویسید و یادتان نرود، در پایان بلوک از یک `;` استفاده کنید. در اینجا یک مثال با یک `loop` و یک `break` که به متغیر `my_number` مقدار دهی می‌کند را با هم می‌بینیم.

```rust
fn main() {
    let mut counter = 5;
    let my_number = loop {
        counter +=1;
        if counter % 53 == 3 {
            break counter;
        }
    }; // <- یک نقطه‌ویرگول در پایان بلوک
    println!("{}", my_number);
}
```


## while

حلقه «while» حلقه‌ای است که تا زمانی که چیزی هنوز `true` باشد ادامه می‌یابد. در هر تکرار حلقه، Rust بررسی می‌کند که آیا هنوز آن چیز `true` است یا خیر. اگر آن چیز `false` شود، Rust حلقه را متوقف می‌کند.

```rust
fn main() {
    let mut counter = 0;

    while counter < 5 {
        counter +=1;
        println!("The counter is now: {}", counter);
    }
}
```

## for

یک حلقه `for` به شما امکان می‌دهد به Rust بگویید در هر تکرار حلقه چه کاری انجام دهد، و حلقه پس از چند بار مشخص تکرار باید متوقف شود. حلقه‌های `for` اغلب از **محدوده** استفاده می‌کنند. برای ایجاد محدوده از `..` و `..=` استفاده می‌کنیم.

- `..` یک محدوده **انحصاری** ایجاد می کند: `0..3` محدوده‌ای از `0، 1، 2` را ایجاد می کند.
- `..=` یک محدوده **شامل** ایجاد می کند: `0..=3` = `0، 1، 2، 3`.

```rust
fn main() {
    for number in 0..3 {
        println!("The number is: {}", number);
    }

    for number in 0..=3 {
        println!("The next number is: {}", number);
    }
}
```

این را چاپ خواهد کرد:

```text
The number is: 0
The number is: 1
The number is: 2
The next number is: 0
The next number is: 1
The next number is: 2
The next number is: 3
```

همچنین توجه داشته باشید که `number` نام متغیری است که 0..3 در هربار تکرار برمی‌گرداند. می‌توانستیم آن را `n` یا `ntod_het___hno_f` یا هر چیز دیگری بنامیم. می‌توانیم از این نام در `println!` یا هر قسمت دیگر از کد استفاده کنیم.

اگر هم به نام متغیر نیاز ندارید، از `_` استفاده کنید.

```rust
fn main() {
    for _ in 0..3 {
        println!("Printing the same thing three times");
    }
}
```

نتیجه:

```text
Printing the same thing three times
Printing the same thing three times
Printing the same thing three times
```

هر بار همان متن تکراری چاپ شد، چون هیچ عددی را برای چاپ شدن به خروجی ندادیم.

و به یاد داشته باشید، اگر نام متغیری را انتخاب کنید اما از آن استفاده نکنید، Rust آن را به شما گوشزد خواهد کرد:

```rust
fn main() {
    for number in 0..3 {
        println!("Printing the same thing three times");
    }
}
```

خروجی این کد شبیه همان خروجی است که کد قبلی چاپ می‌کرد. برنامه به خوبی کامپایل می شود، اما Rust به شما یادآوری می‌کند که از `number` استفاده نکرده‌اید:

```text
warning: unused variable: `number`
 --> src\main.rs:2:9
  |
2 |     for number in 0..3 {
  |         ^^^^^^ help: if this is intentional, prefix it with an underscore: `_number`
```

در این‌جا Rust پیشنهاد می‌کند نام متغیر را به `_number` تغییر بدهیم(به جای `_`). قرار دادن `_` در مقابل نام متغیر به این معنی است: «**شاید** بعدا از آن استفاده کنم شاید هم نه». اما استفاده از `_` یعنی «**اصلا** به این متغیر اهمیت نمی‌دهم». بنابراین اگر هنوز نمی‌دانید که بعدا از یک متغیر استفاده می‌کنید یا نه، و نمی‌خواهید کامپایلر در مورد آن به شما چیزی بگوید، می‌توانید `_` را جلوی نام متغیر قرار دهید.

این کد "56" را چاپ می کند. `break counter;` به معنای «شکستن حلقه و برگرداندن مقدار counter» است. و از آنجایی که کل بلوک با `let` شروع می‌شود، `my_number` مقدار را بازگشتی را دریافت می‌کند.


اکنون که می‌دانیم چگونه از حلقه‌ها استفاده کنیم، یک راه حل بهتر برای رفع مشکلی که با `match` در مثالی که قبلا در مورد رنگ‌ها داشتیم را می‌توانیم بررسی کنیم. این راه حل بهتری است زیرا ما می‌خواهیم همه چیز را با هم مقایسه کنیم و با یک حلقه `for` می‌توانیم همه گزینه‌ها را بررسی کنیم.

```rust
fn match_colours(rbg: (i32, i32, i32)) {
    println!("Comparing a colour with {} red, {} blue, and {} green:", rbg.0, rbg.1, rbg.2);
    let new_vec = vec![(rbg.0, "red"), (rbg.1, "blue"), (rbg.2, "green")]; // Put the colours in a vec. Inside are tuples with the colour names
    let mut all_have_at_least_10 = true; // Start with true. We will set it to false if one colour is less than 10
    for item in new_vec {
        if item.0 < 10 {
            all_have_at_least_10 = false; // Now it's false
            println!("Not much {}.", item.1) // And we print the colour name.
        }
    }
    if all_have_at_least_10 { // Check if it's still true, and print if true
        println!("Each colour has at least 10.")
    }
    println!(); // Add one more line
}

fn main() {
    let first = (200, 0, 0);
    let second = (50, 50, 50);
    let third = (200, 50, 0);

    match_colours(first);
    match_colours(second);
    match_colours(third);
}
```

این خروجی چاپ خواهد شد:

```text
Comparing a colour with 200 red, 0 blue, and 0 green:
Not much blue.
Not much green.

Comparing a colour with 50 red, 50 blue, and 50 green:
Each colour has at least 10.

Comparing a colour with 200 red, 50 blue, and 0 green:
Not much green.
```


