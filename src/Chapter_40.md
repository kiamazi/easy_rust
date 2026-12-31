# انواع تایپ‌های `&str`

بیش از یک نوع `&str` وجود دارد. این تایپ‌ها را داریم:

- رشته‌ی حرف‌ها(String literals): وقتی می نویسید `let my_str = "I am a &str"` این تایپ را می‌سازید. آنها برای کل برنامه دوام دارند، زیرا مستقیما در باینری نوشته می‌شوند. تایپ آن‌ها `&'static str` است. `'` به معنای طول عمر آن است و «رشته‌ی حرف‌ها» دارای طول عمری به نام `static`(ایستا) است.
- ‫str قرض گرفته‌شده: این حالت معمولی `&str` است، بدون طول عمر `static`. اگر یک `String` ایجاد کنید و یک reference به آن بدهید، Rust آن را در صورت نیاز به `&str` تبدیل می‌کند. مثلا:

```rust
fn prints_str(my_str: &str) { // it can use &String like a &str
    println!("{}", my_str);
}

fn main() {
    let my_string = String::from("I am a string");
    prints_str(&my_string); // we give prints_str a &String
}
```

ممکن است بپرسید، خوب پس منظورت از «طول عمر» چیست؟ در بخش بعد آن را یاد خواهیم گرفت، بیایید شروع کنیم.


