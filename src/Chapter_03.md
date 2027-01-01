# کامنت‌ها (Comments)
**[این فصل را در YouTube ببینید](https://youtu.be/fJ7jBZG_Rpo)**

کامنت‌ها نوشته می‌شوند تا برنامه‌نویسان آن‌ها را بخوانند، نه کامپیوترها. نوشتن کامنت‌ها برای کمک به دیگران برای درک کد شما خوب است، همچنین بعدا به شما در درک کد خود کمک خواهند کرد.(بسیاری از مردم کد خوبی می‌نویسند اما فراموش می‌کنند که چرا آن را نوشته اند.) برای نوشتن کامنت در Rust معمولا از `//` استفاده می‌کنید:

```rust
fn main() {
    // Rust programs start with fn main()
    // You put the code inside a block. It starts with { and ends with }
    let some_number = 100; // We can write as much as we want here and the compiler won't look at it
}
```

وقتی این کار را انجام می دهید، کامپایلر به هر چیزی که در سمت راست `//` نوشته شده باشد، نگاه نمی‌کند.

نوع دیگری از کامنت وجود دارد که با `/*` شروع و `*/` پایان می‌یابند. این نوع از کامنت‌ها برای نوشتن در وسط کد یا نوشتن نظرات چند خطی مفید هستند.

```rust
fn main() {
let some_number/*: i16*/ = 100;
}
```

در واقع برای کامپایلر، `let some_number/*: i16*/ = 100;` در اصل `let some_number = 100;` خواهد بود. 

فرم `/* */` همچنین برای نظرات بسیار طولانی که بیش‌از از یک خط هستند، مفید است. در این مثال می‌بینید که برای هر خط باید `//` بنویسید. اما اگر `/*` را تایپ کنید، تا زمانی که آن را با `*/` تمام نکنید، میتوانید به نوشتن کامنت ادامه دهید.

```rust
fn main() {
    let some_number = 100; /* Let me tell you
    a little about this number.
    It's 100, which is my favourite number.
    It's called some_number but actually I think that... */

    let some_number = 100; // Let me tell you
    // a little about this number.
    // It's 100, which is my favourite number.
    // It's called some_number but actually I think that...
    
    // --- یا ---
    
    /* a little about this number.
    It's 100, which is my favourite number.
    It's called some_number but actually I think that... */
}
```


