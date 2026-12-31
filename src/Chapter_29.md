# ارجاع(Reference) و عملگر نقطه

یاد گرفتیم که برای رسیدن به مقدار ذخیره شده در یک reference باید از `*` استفاده کنیم. به این دلیل که تایپ reference با تایپ مقداری که ذخیره شده متفاوت است.

این کد کار نمی‌کند:

```rust
fn main() {
    let my_number = 9;
    let reference = &my_number;

    println!("{}", my_number == reference); // ⚠️
}
```

کامپایلر چاپ می‌کند:

```text
error[E0277]: can't compare `{integer}` with `&{integer}`
 --> src\main.rs:5:30
  |
5 |     println!("{}", my_number == reference);
  |                              ^^ no implementation for `{integer} == &{integer}`
```

پیام واضح است، `i32` و `&i32` با هم یکی نیستند.خط 5 را به `println!("{}", my_number == *reference);` تغییر می‌دهیم و همه چیز درست می‌شود، اکنون کد در خروجی `true` را چاپ می‌کند، زیرا `i32 == i32` است، نه `i32 == &i32`. به این می گویند dereferencing یا «باز ارجاع».

اما وقتی از یک متد استفاده می‌کنید، Rust برای شما dereference را خودش انجام خواهد داد. `.` در یک متد، عملگر نقطه نامیده می‌شود و باز ارجاع را خودش انجام می‌دهد.

ابتدا بیایید یک ساختار با یک فیلد `u8` بسازیم. سپس در یک متغیر جدید به آن reference می‌دهیم و سعی می‌کنیم یک مقایسه بین آن‌ها انجام دهیم. برای شروع این کد کار نخواهد کرد:

```rust
struct Item {
    number: u8,
}

fn main() {
    let item = Item {
        number: 8,
    };

    let reference_number = &item.number; // reference number type is &u8

    println!("{}", reference_number == 8); // ⚠️ &u8 and u8 cannot be compared
}
```

برای اینکه آن کار کند، باید dereference شود: `println!("{}", *reference_number == 8);`.

در کد قبلی ما یک reference به فیلد مورد نظر را مستقیما در یک متغیر جدید ذخیره کردیم، پس نیاز به dereference داشتیم، اما همانطور که گفتیم با عملگر نقطه`.`، نیازی به استفاده از `*` نداریم. بیایید کد بالا را با یک روش دیگر بنویسیم:

```rust
struct Item {
    number: u8,
}

fn main() {
    let item = Item {
        number: 8,
    };

    let reference_item = &item;

    println!("{}", reference_item.number == 8); // we don't need to write *reference_item.number
}
```

همانطور که دیدید، دیگر نیازی به dereference کردن نداشتیم، عملگر نقطه خودش مقدار پشت reference را برای ما dereference کرد.


حالا بیایید متدی برای `Item` ایجاد کنیم که متغیر `number` را با یک عدد دیگر مقایسه می‌کند. یادتان نرود، ما نیازی به استفاده از `*` نداریم:

```rust
struct Item {
    number: u8,
}

impl Item {
    fn compare_number(&self, other_number: u8) { // takes a reference to self
        println!("Are {} and {} equal? {}", self.number, other_number, self.number == other_number);
            // We don't need to write *self.number
    }
}

fn main() {
    let item = Item {
        number: 8,
    };

    let reference_item = &item; // This is type &Item
    let reference_item_two = &reference_item; // This is type &&Item

    item.compare_number(8); // the method works
    reference_item.compare_number(8); // it works here too
    reference_item_two.compare_number(8); // and here

}
```

بنابراین فقط به یاد داشته باشید: وقتی از عملگر `.` استفاده می‌کنید، نیازی به نگرانی در مورد `*` ندارید.


