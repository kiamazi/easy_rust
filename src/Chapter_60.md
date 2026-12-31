# توسعه آزمون محور

ممکن است هنگام مطالعه در مورد Rust یا زبان‌های برنامه‌نویسی دیگر، عبارت «**Test-driven development**» یا «**توسعه مبتنی بر تست**» یا «**توسعه آزمون محور**» را مشاهده کنید. این یکی از راه‌های نوشتن برنامه است و برخی آن را دوست دارند در حالی که برخی دیگر چیز دیگری را ترجیح می‌دهند. «توسعه مبتنی بر تست» به معنای «**ابتدا نوشتن تست و سپس نوشتن کد**» است. وقتی این کار را انجام می‌دهید، تست‌های زیادی برای هر کاری که می‌خواهید کدتان انجام دهد، خواهید داشت. سپس شروع به نوشتن کد می کنید و تست‌ها را اجرا می‌کنید تا ببینید آیا آن را درست انجام داده‌اید یا خیر. پس تست‌ها همیشه وجود دارند تا هنگام اضافه کردن بخش‌های جدید یا بازنویسی کد، به شما نشان دهند که آیا مشکلی پیش آمده است یا نه. این کار در Rust بسیار آسان است، زیرا کامپایلر اطلاعات زیادی در مورد مواردی که باید اصلاح شود را ارایه می‌دهد. بیایید یک مثال کوچک از توسعه مبتنی بر تست بنویسیم و ببینیم چگونه به نظر می‌رسد.

بیایید ماشین حسابی را تصور کنیم که ورودی را از کاربر می‌گیرد. می تواند جمع(+) و تفریق(-) کند. اگر کاربر بنویسد `5 + 6` باید 11 را برگرداند، اگر کاربر بنویسد `5 + 6 - 7` باید 4 را برگرداند و غیره. قبل از نوشتن کد، ما کارمان را با نوشتن توابع تست شروع می‌کنیم. همچنین می‌توانید ببینید که نام توابع در تست‌ها معمولا طولانی هستند. به این دلیل که شما ممکن است تست‌های زیادی را اجرا کنید و می‌خواهید بفهمید که کدام تست‌ها شکست خورده‌اند.

ما تصور می‌کنیم که یک تابع به نام `math()` قرار است همه کارها را انجام دهد. این تابع یک `i32` را برمی‌گرداند(ما از اعشار استفاده نمی‌کنیم). از آنجا که هنوز کد آن را ننوشته‌ایم اما برای تست، باید چیزی را برگرداند، فعلا فقط `6` را هر بار برمی‌گردانیم. سپس سه تابع تست می‌نویسیم. البته همه آنها شکست خواهند خورد. حالا کد به شکل زیر است:

```rust
fn math(input: &str) -> i32 {
    6
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_plus_one_is_two() {
        assert_eq!(math("1 + 1"), 2);
    }
    #[test]
    fn one_minus_two_is_minus_one() {
        assert_eq!(math("1 - 2"), -1);
    }
    #[test]
    fn one_minus_minus_one_is_two() {
        assert_eq!(math("1 - -1"), 2);
    }
}
```

این اطلاعات را به ما می‌دهد:

```text
running 3 tests
test tests::one_minus_minus_one_is_two ... FAILED
test tests::one_minus_two_is_minus_one ... FAILED
test tests::one_plus_one_is_two ... FAILED
```

و تمام اطلاعات مربوط به ``thread 'tests::one_plus_one_is_two' panicked at 'assertion failed: `(left == right)` `` را هم به ما می‌دهد که فعلا نیازی به ذکر همه آن‌ها در اینجا نداریم. همین ۳ خط فعلا برایمان کافی است.

حالا به نحوه ساخت ماشین حساب فکر کنیم. ما تمام اعداد و نمادهای `+-` را می پذیریم. کاراکتر فضای خالی(space) را هم مجاز به حساب می‌آوریم، اما هیچ چیز دیگری را قبول نمی‌کنیم. بیایید با یک `const` شروع کنیم که حاوی تمام این مقادیر است. سپس از `.chars()` برای تکرار هر کاراکتر و `.all()` استفاده می‌کنیم تا مطمین شویم ورودی که برای تابع ارسال شده، یک ورودی معتبر است.

سپس یک تست اضافه می‌کنیم که باید وحشت کند. برای انجام این کار، `#[should_panic]` را اضافه کنید: اکنون اگر وحشت کند، تست موفق خواهد بود.

حالا کد به شکل زیر است:

```rust
const OKAY_CHARACTERS: &str = "1234567890+- "; // کاراکتر فضای خالی را در انتها فراموش نکنید

fn math(input: &str) -> i32 {
    if !input.chars().all(|character| OKAY_CHARACTERS.contains(character)) {
        panic!("Please only input numbers, +-, or spaces");
    }
    6 // we still return a 6 for now
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_plus_one_is_two() {
        assert_eq!(math("1 + 1"), 2);
    }
    #[test]
    fn one_minus_two_is_minus_one() {
        assert_eq!(math("1 - 2"), -1);
    }
    #[test]
    fn one_minus_minus_one_is_two() {
        assert_eq!(math("1 - -1"), 2);
    }

    #[test]
    #[should_panic]  // Here is our new test - it should panic
    fn panics_when_characters_not_right() {
        math("7 + seven");
    }
}
```

حالا وقتی تست‌ها را اجرا می‌کنیم این نتیجه را می‌گیریم:

```text
running 4 tests
test tests::one_minus_two_is_minus_one ... FAILED
test tests::one_minus_minus_one_is_two ... FAILED
test tests::panics_when_characters_not_right ... ok
test tests::one_plus_one_is_two ... FAILED
```

یکی موفق شد! تابع `math()` ما اکنون فقط ورودی مناسب را می‌پذیرد.


مرحله بعدی نوشتن ماشین حساب واقعی است. این قسمت جالب در مورد طراحی تست‌ها قبل از نوشتن کد است: کد واقعی خیلی دیرتر شروع می‌شود. ابتدا منطق ماشین حساب را کنار هم قرار می‌دهیم. ما موارد زیر را می خواهیم:

- تمام فضاهای خالی باید حذف شوند. این کار با `.filter()` به راحتی انجام خواهد شد
- ورودی باید به اجزای کوچک‌تر(اعداد و علایم) خرد شده و در یک `Vec` ذخیره شود. `+` نیازی نیست به یک ورودی تبدیل شود، اما وقتی برنامه به یک `+` یا `-` می‌رسد باید بداند که عدد تمام شده است. برای مثال، ورودی `11+1` باید چیزی شبیه به این انجام دهد:
  +  `1` را ببینید، آن را به یک رشته خالی push کند.
  + `1` بعدی را ببینید، آن را به رشته push کند (اکنون `11` است).
  + یک `+` را ببینید، متوجه بشود که عدد به پایان رسیده است. این رشته را push کند به داخل vec، سپس رشته را پاک کند.
- برنامه باید تعداد `-` را شمارش کند. اگر تعداد علامت‌های `-` که کنار هم قرار گرفته‌اند عدد فرد(1، 3، 5...) بود به معنای تفریق، و اگر عدد زوج(2، 4، 6...)بود به معنای جمع خواهد بود. بنابراین `1--9` باید `10` بدهد، نه `-8`.
- برنامه باید هر چیزی را بعد از آخرین عدد حذف کند. `5+5+++++----` از همه کاراکترهای `OKAY_CHARACTERS` ساخته شده است، اما باید به `5+5` تبدیل شود. این کار با `.trim_end_matches()` آسان است، جایی که هر چیزی را که با انتهای یک `&str` مطابقت دارد حذف می‌کنید.

(نکته: `.trim_end_matches()` و `.trim_start_matches()` قبلا `trim_right_matches()` و `trim_left_matches()` بودند. اما سپس مردم متوجه مشکلات در منطق نام آن‌ها هنگام کار با زبان‌های راست به چپ شدند، right و left(راست و چپ) برای اشاره به ابتدا و انتهای رشته در زبان‌های راست‌چین درست به نظر نمی‌آیند. اما ممکن است هنوز نام‌های قدیمی‌تر را در برخی از کدها ببینید، آنها یکسان هستند.)

ابتدا فقط می‌خواهیم تمام تست ها را پشت سر بگذاریم. بعد از اینکه تست ها را پشت سر گذاشتیم، می توانیم «refactor»(بازنویسی) کنیم. Refactor به معنای بهتر کردن کد است، معمولا از طریق چیزهایی مانند structها، enumها و متدها. این کد ما برای موفقیت در آزمون‌هاست:

```rust
const OKAY_CHARACTERS: &str = "1234567890+- ";

fn math(input: &str) -> i32 {
    if !input.chars().all(|character| OKAY_CHARACTERS.contains(character)) ||
       !input.chars().take(2).any(|character| character.is_numeric())
    {
        panic!("Please only input numbers, +-, or spaces.");
    }

    let input = input.trim_end_matches(|x| "+- ".contains(x)).chars().filter(|x| *x != ' ').collect::<String>(); // Remove + and - at the end, and all spaces
    let mut result_vec = vec![]; // Results go in here
    let mut push_string = String::new(); // This is the string we push in every time. We will keep reusing it in the loop.
    for character in input.chars() {
        match character {
            '+' => {
                if !push_string.is_empty() { // If the string is empty, we don't want to push "" into result_vec
                    result_vec.push(push_string.clone()); // But if it's not empty, it will be a number. Push it into the vec
                    push_string.clear(); // Then clear the string
                }
            },
            '-' => { // If we get a -,
                if push_string.contains('-') || push_string.is_empty() { // check to see if it's empty or has a -
                    push_string.push(character) // if so, then push it in
                } else { // otherwise, it will contain a number
                result_vec.push(push_string.clone()); // so push the number into result_vec, clear it and then push -
                push_string.clear();
                push_string.push(character);
                }
            },
            number => { // number here means "anything else that matches". We selected the name here
                if push_string.contains('-') { // We might have some - characters to push in first
                    result_vec.push(push_string.clone());
                    push_string.clear();
                    push_string.push(number);
                } else { // But if we don't, that means we can push the number in
                    push_string.push(number);
                }
            },
        }
    }
    result_vec.push(push_string); // Push one last time after the loop is over. Don't need to .clone() because we don't use it anymore

    let mut total = 0; // Now it's time to do math. Start with a total
    let mut adds = true; // true = add, false = subtract
    let mut math_iter = result_vec.into_iter();
    while let Some(entry) = math_iter.next() { // Iter through the items
        if entry.contains('-') { // If it has a - character, check if it's even or odd
            if entry.chars().count() % 2 == 1 {
                adds = match adds {
                    true => false,
                    false => true
                };
                continue; // Go to the next item
            } else {
                continue;
            }
        }
        if adds == true {
            total += entry.parse::<i32>().unwrap(); // If there is no '-', it must be a number. So we are safe to unwrap
        } else {
            total -= entry.parse::<i32>().unwrap();
            adds = true;  // After subtracting, reset adds to true.
        }
    }
    total // Finally, return the total
}
   /// We'll add a few more tests just to make sure

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn one_plus_one_is_two() {
        assert_eq!(math("1 + 1"), 2);
    }
    #[test]
    fn one_minus_two_is_minus_one() {
        assert_eq!(math("1 - 2"), -1);
    }
    #[test]
    fn one_minus_minus_one_is_two() {
        assert_eq!(math("1 - -1"), 2);
    }
    #[test]
    fn nine_plus_nine_minus_nine_minus_nine_is_zero() {
        assert_eq!(math("9+9-9-9"), 0); // This is a new test
    }
    #[test]
    fn eight_minus_nine_plus_nine_is_eight_even_with_characters_on_the_end() {
        assert_eq!(math("8  - 9     +9-----+++++"), 8); // This is a new test
    }
    #[test]
    #[should_panic]
    fn panics_when_characters_not_right() {
        math("7 + seven");
    }
}
```

و حالا تست‌ها پاس می شوند!

```text
running 6 tests
test tests::one_minus_minus_one_is_two ... ok
test tests::nine_plus_nine_minus_nine_minus_nine_is_zero ... ok
test tests::one_minus_two_is_minus_one ... ok
test tests::eight_minus_nine_plus_nine_is_eight_even_with_characters_on_the_end ... ok
test tests::one_plus_one_is_two ... ok
test tests::panics_when_characters_not_right ... ok

test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

می‌بینید که در توسعه آزمون محور یک فرآیند رفت و برگشت وجود دارد. چیزی شبیه این است:

- ابتدا تمام تست هایی که فکرش را می‌کنید را بنویسید.
- سپس شروع به نوشتن کد می‌کنید.
- با نوشتن کد، ایده‌هایی برای تست‌های دیگر به دست می‌آورید.
- تست‌ها را اضافه می‌کنید و هر چه پیش می‌روید، تست‌های شما رشد می‌کنند. هر چه تعداد تست‌های بیشتری داشته باشید، تعداد دفعات بیشتری کد شما بررسی می‌شود.

البته تست‌ها همه چیز را بررسی نمی‌کنند و این اشتباه است که فکر کنیم «گذراندن همه تست‌ها = کد کامل است». اما تست‌ها برای زمانی که کد خود را تغییر می‌دهید عالی هستند. اگر بعدا کد خود را تغییر دهید و تست‌ها را اجرا کنید، اگر یکی از آنها کار نکرد، می‌دانید چه مشکلی را باید برطرف کنید.


