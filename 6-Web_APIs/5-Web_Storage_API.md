# **فصل 5: HTML Web Storage API**

## **1. مقدمه**

یکی از قابلیت‌های مهم HTML5، امکان ذخیره‌سازی اطلاعات در مرورگر کاربر است.

**Web Storage API** به برنامه‌های تحت وب (Web Applications) اجازه می‌دهد اطلاعات را به‌صورت محلی (Locally) در مرورگر ذخیره کنند.

قبل از معرفی Web Storage، توسعه‌دهندگان معمولاً از Cookie برای ذخیره اطلاعات استفاده می‌کردند. اما Cookieها محدودیت‌هایی داشتند؛ از جمله اینکه معمولاً همراه درخواست‌های HTTP به سرور ارسال می‌شدند.

Web Storage این امکان را فراهم می‌کند که اطلاعات بیشتری را در مرورگر ذخیره کنیم، بدون اینکه در هر درخواست به سرور ارسال شوند.

### **کاربردهای Web Storage**

- ذخیره نام کاربر
    
- نگهداری تنظیمات ظاهری وب‌سایت
    
- ذخیره تم روشن یا تاریک
    
- نگهداری اطلاعات سبد خرید
    
- ذخیره تعداد بازدیدها یا کلیک‌ها
    
- حفظ وضعیت یک فرم
    
- نگهداری اطلاعات موقت یک جلسه کاربری
    

### **مزایای Web Storage**

- ذخیره اطلاعات در مرورگر کاربر
    
- دسترسی آسان با JavaScript
    
- عدم ارسال خودکار اطلاعات همراه درخواست‌های HTTP
    
- امکان ذخیره اطلاعات به‌صورت Key-Value
    
- سادگی استفاده
    
- مناسب برای نگهداری تنظیمات و اطلاعات کوچک
    

## **2. انواع Web Storage**

Web Storage API دو شیء اصلی برای ذخیره اطلاعات ارائه می‌دهد:

1. `localStorage`
    
2. `sessionStorage`
    

هر دو شیء امکان ذخیره اطلاعات به‌صورت جفت‌های Key-Value را فراهم می‌کنند؛ اما تفاوت اصلی آن‌ها در مدت زمان نگهداری اطلاعات است.

### **2.1. localStorage**

شیء `localStorage` اطلاعات را بدون تاریخ انقضای خودکار ذخیره می‌کند.

یعنی اطلاعات حتی پس از بستن مرورگر نیز باقی می‌مانند.

مثال:

```
localStorage.setItem("username", "Ali");
```

در این مثال:

- `username` کلید (Key) است.
    
- `Ali` مقدار (Value) است.
    

برای دریافت اطلاعات:

```
const username = localStorage.getItem("username");

console.log(username);
```

خروجی:

```
Ali
```

اطلاعات ذخیره‌شده در `localStorage` تا زمانی باقی می‌مانند که:

- کاربر آن‌ها را حذف کند.
    
- برنامه با JavaScript آن‌ها را حذف کند.
    
- داده‌های سایت از تنظیمات مرورگر پاک شوند.
    
- مرورگر یا سیستم طبق سیاست‌های ذخیره‌سازی خود آن‌ها را حذف کند.
    

**نکته:** عبارت «بدون تاریخ انقضا» به این معنا نیست که اطلاعات برای همیشه تضمین‌شده هستند؛ بلکه Web Storage به‌صورت پیش‌فرض زمان انقضای مشخصی برای آن‌ها تعیین نمی‌کند.

### **2.2. sessionStorage**

شیء `sessionStorage` اطلاعات را برای مدت یک جلسه مرورگر (Browser Session) ذخیره می‌کند.

اطلاعات آن معمولاً با بسته شدن تب مربوطه حذف می‌شوند.

مثال:

```
sessionStorage.setItem("username", "Ali");
```

دریافت اطلاعات:

```
const username = sessionStorage.getItem("username");

console.log(username);
```

خروجی:

```
Ali
```

ویژگی‌های `sessionStorage`:

- اطلاعات برای همان جلسه نگهداری می‌شوند.
    
- با بسته شدن تب، اطلاعات آن جلسه از بین می‌روند.
    
- هر تب معمولاً فضای ذخیره‌سازی Session جداگانه‌ای دارد.
    
- بارگذاری مجدد صفحه باعث حذف اطلاعات نمی‌شود.
    

### **2.3. مقایسه localStorage و sessionStorage**

|ویژگی|localStorage|sessionStorage|
|---|---|---|
|مدت نگهداری|بدون انقضای خودکار|مدت یک جلسه|
|باقی ماندن بعد از Refresh|بله|بله|
|باقی ماندن بعد از بستن تب|بله|خیر|
|اشتراک بین تب‌های یک Origin|بله|معمولاً خیر|
|ارسال خودکار به سرور|خیر|خیر|
|دسترسی با JavaScript|بله|بله|
|نوع ذخیره‌سازی|Key-Value|Key-Value|

**نکته مهم:** هر دو نوع Storage بر اساس Origin از هم جدا می‌شوند.

Origin ترکیبی از موارد زیر است:

- Protocol
    
- Host
    
- Port
    

برای مثال، این دو آدرس Origin متفاوتی دارند:

```
https://example.com
http://example.com
```

زیرا Protocol آن‌ها متفاوت است.

همچنین این دو آدرس نیز Origin متفاوتی دارند:

```
https://example.com
https://shop.example.com
```

زیرا Host آن‌ها متفاوت است.

## **3. دسترسی به Web Storage**

برای استفاده از Web Storage در JavaScript می‌توانیم از اشیای زیر استفاده کنیم:

```
window.localStorage
```

و:

```
window.sessionStorage
```

از آنجایی که `window` در محیط مرورگر در دسترس است، معمولاً می‌توانیم نام `window` را حذف کنیم.

```
localStorage
```

یا:

```
sessionStorage
```

هر دو روش معتبر هستند.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Web Storage</title>
</head>
<body>

    <script>
        window.localStorage.setItem("name", "Ali");

        const name = window.localStorage.getItem("name");

        console.log(name);
    </script>

</body>
</html>
```

خروجی:

```
Ali
```

## **4. بررسی پشتیبانی مرورگر از Web Storage**

قبل از استفاده از Web Storage می‌توانیم بررسی کنیم که مرورگر از این قابلیت پشتیبانی می‌کند یا خیر.

یکی از روش‌های بررسی، استفاده از `typeof` است.

Syntax:

```
typeof(Storage) !== "undefined"
```

اگر نتیجه شرط `true` باشد، قابلیت Web Storage در محیط مرورگر شناسایی شده است.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Storage Support</title>
</head>
<body>

    <p id="result"></p>

    <script>
        const result = document.getElementById("result");

        if (typeof(Storage) !== "undefined") {
            result.textContent = "Web Storage is supported!";
        } else {
            result.textContent = "Web Storage is not supported!";
        }
    </script>

</body>
</html>
```

### **نکته تکمیلی**

بررسی `typeof(Storage)` فقط وجود API را بررسی می‌کند.

در بعضی شرایط ممکن است مرورگر API را بشناسد، اما به دلیل محدودیت‌های امنیتی، تنظیمات حریم خصوصی یا محدودیت فضای ذخیره‌سازی، عملیات نوشتن با خطا مواجه شود.

بنابراین در برنامه‌های واقعی بهتر است عملیات Storage را نیز با `try...catch` مدیریت کنیم.

مثال:

```
try {
    localStorage.setItem("test", "value");

    console.log("Storage is available.");
} catch (error) {
    console.log("Storage is unavailable.");
}
```

## **5. ذخیره اطلاعات با setItem()**

متد `setItem()` برای ذخیره اطلاعات در Web Storage استفاده می‌شود.

Syntax:

```
storage.setItem(key, value);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`key`|نام کلید|
|`value`|مقدار ذخیره‌شونده|

مثال:

```
localStorage.setItem("username", "Ali");

localStorage.setItem("age", "25");

localStorage.setItem("country", "Iran");
```

در این مثال 3 مقدار ذخیره شده‌اند.

برای ذخیره اطلاعات در `sessionStorage` نیز از همین متد استفاده می‌کنیم.

```
sessionStorage.setItem("theme", "dark");
```

### **نکته مهم: ذخیره اطلاعات به‌صورت String**

مقادیر Web Storage به‌صورت رشته (String) ذخیره می‌شوند.

مثال:

```
localStorage.setItem("age", 25);
```

حتی اگر مقدار `25` عدد باشد، هنگام ذخیره‌سازی به رشته تبدیل می‌شود.

دریافت مقدار:

```
const age = localStorage.getItem("age");

console.log(typeof age);
```

خروجی:

```
string
```

اگر به عدد نیاز داشته باشیم، باید آن را تبدیل کنیم.

```
const age = Number(localStorage.getItem("age"));

console.log(typeof age);
```

خروجی:

```
number
```

## **6. دریافت اطلاعات با getItem()**

متد `getItem()` برای دریافت مقدار ذخیره‌شده بر اساس کلید استفاده می‌شود.

Syntax:

```
storage.getItem(key);
```

مثال:

```
localStorage.setItem("username", "Ali");

const username = localStorage.getItem("username");

console.log(username);
```

خروجی:

```
Ali
```

### **دریافت کلیدی که وجود ندارد**

اگر کلید موردنظر وجود نداشته باشد، متد `getItem()` مقدار `null` برمی‌گرداند.

مثال:

```
const email = localStorage.getItem("email");

console.log(email);
```

خروجی:

```
null
```

می‌توانیم با استفاده از شرط بررسی کنیم که آیا مقدار وجود دارد یا خیر.

```
const username = localStorage.getItem("username");

if (username !== null) {
    console.log("Welcome " + username);
} else {
    console.log("Username not found.");
}
```

### **استفاده از مقدار پیش‌فرض**

```
const theme = localStorage.getItem("theme") || "light";

console.log(theme);
```

در این مثال اگر مقدار `theme` وجود نداشته باشد یا مقدار آن یک رشته خالی باشد، مقدار `light` استفاده می‌شود.

اگر بخواهیم فقط نبودن مقدار را بررسی کنیم:

```
const storedTheme = localStorage.getItem("theme");

const theme = storedTheme === null ? "light" : storedTheme;
```

## **7. حذف اطلاعات با removeItem()**

متد `removeItem()` برای حذف یک کلید مشخص از Storage استفاده می‌شود.

Syntax:

```
storage.removeItem(key);
```

مثال:

```
localStorage.setItem("username", "Ali");

localStorage.removeItem("username");
```

پس از اجرای دستور، کلید `username` از `localStorage` حذف می‌شود.

بررسی نتیجه:

```
const username = localStorage.getItem("username");

console.log(username);
```

خروجی:

```
null
```

همین متد برای `sessionStorage` نیز کاربرد دارد.

```
sessionStorage.removeItem("token");
```

## **8. حذف تمام اطلاعات با clear()**

متد `clear()` تمام کلیدها و مقادیر موجود در Storage مربوطه را حذف می‌کند.

Syntax:

```
storage.clear();
```

مثال:

```
localStorage.setItem("username", "Ali");

localStorage.setItem("theme", "dark");

localStorage.setItem("language", "en");

localStorage.clear();
```

پس از اجرای `clear()` تمام اطلاعات مربوط به `localStorage` در Origin فعلی حذف می‌شوند.

**نکته مهم:** این متد فقط اطلاعات Storage مربوط به همان Origin و همان نوع Storage را حذف می‌کند.

برای مثال:

```
localStorage.clear();
```

اطلاعات `sessionStorage` را حذف نمی‌کند.

همچنین:

```
sessionStorage.clear();
```

اطلاعات `localStorage` را دست‌کاری نمی‌کند.

## **9. ذخیره و دریافت اطلاعات با استفاده از Property**

علاوه بر `setItem()` و `getItem()`، می‌توانیم از روش Property نیز برای دسترسی به مقادیر استفاده کنیم.

مثال:

```
localStorage.username = "Ali";

console.log(localStorage.username);
```

خروجی:

```
Ali
```

روش دیگر:

```
localStorage["username"] = "Ali";

console.log(localStorage["username"]);
```

اما روش پیشنهادی برای کدنویسی استاندارد استفاده از `setItem()` و `getItem()` است.

```
localStorage.setItem("username", "Ali");

const username = localStorage.getItem("username");
```

دلایل استفاده از این متدها:

- خوانایی بهتر کد
    
- جلوگیری از تداخل با نام Propertyهای خود Storage
    
- مدیریت بهتر کلیدهایی که نام‌های خاص دارند
    

## **10. بررسی تعداد آیتم‌های Storage با length**

ویژگی `length` تعداد کلیدهای ذخیره‌شده در Storage را برمی‌گرداند.

مثال:

```
localStorage.setItem("name", "Ali");

localStorage.setItem("age", "25");

localStorage.setItem("theme", "dark");

console.log(localStorage.length);
```

خروجی:

```
3
```

اگر یک کلید را حذف کنیم:

```
localStorage.removeItem("age");

console.log(localStorage.length);
```

خروجی:

```
2
```

## **11. دریافت نام کلیدها با key()**

متد `key()` برای دریافت نام کلید موجود در یک موقعیت مشخص استفاده می‌شود.

Syntax:

```
storage.key(index);
```

پارامتر `index` موقعیت کلید موردنظر را مشخص می‌کند.

مثال:

```
localStorage.setItem("name", "Ali");

localStorage.setItem("age", "25");

localStorage.setItem("theme", "dark");

console.log(localStorage.key(0));

console.log(localStorage.key(1));

console.log(localStorage.key(2));
```

خروجی:

```
name
age
theme
```

اگر Index معتبر نباشد، مقدار `null` برگردانده می‌شود.

### **نکته**

ترتیب کلیدها را نباید برای منطق حساس برنامه تضمین‌شده فرض کنیم.

## **12. پیمایش اطلاعات Storage**

برای مشاهده تمام کلیدها و مقادیر ذخیره‌شده می‌توانیم از حلقه استفاده کنیم.

### **12.1. استفاده از حلقه for**

```
localStorage.setItem("name", "Ali");

localStorage.setItem("age", "25");

localStorage.setItem("country", "Iran");

for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i);

    const value = localStorage.getItem(key);

    console.log(key, value);
}
```

خروجی:

```
name Ali
age 25
country Iran
```

### **12.2. استفاده از Object.keys()**

می‌توانیم کلیدهای Storage را با `Object.keys()` دریافت کنیم.

```
const keys = Object.keys(localStorage);

console.log(keys);
```

سپس اطلاعات را پیمایش کنیم:

```
Object.keys(localStorage).forEach(function(key) {
    console.log(key, localStorage.getItem(key));
});
```

## **13. ذخیره اشیاء و آرایه‌ها در Web Storage**

یکی از محدودیت‌های Web Storage این است که فقط اطلاعات را به‌صورت String ذخیره می‌کند.

اما در برنامه‌نویسی معمولاً نیاز داریم اطلاعات پیچیده‌تری مانند Object و Array را ذخیره کنیم.

برای این کار از متدهای زیر استفاده می‌کنیم:

- `JSON.stringify()`
    
- `JSON.parse()`
    

### **13.1. متد JSON.stringify()**

این متد یک مقدار JavaScript مانند Object یا Array را به رشته JSON تبدیل می‌کند.

مثال:

```
const user = {
    name: "Ali",
    age: 25,
    country: "Iran"
};

const userJSON = JSON.stringify(user);

console.log(userJSON);
```

خروجی:

```
{"name":"Ali","age":25,"country":"Iran"}
```

اکنون می‌توانیم رشته JSON را در Storage ذخیره کنیم.

```
localStorage.setItem("user", userJSON);
```

### **13.2. متد JSON.parse()**

این متد رشته JSON را به مقدار JavaScript تبدیل می‌کند.

مثال:

```
const userJSON = localStorage.getItem("user");

const user = JSON.parse(userJSON);

console.log(user.name);

console.log(user.age);
```

خروجی:

```
Ali
25
```

### **13.3. ذخیره مستقیم Object**

```
const user = {
    name: "Ali",
    age: 25
};

localStorage.setItem("user", JSON.stringify(user));
```

### **13.4. دریافت مستقیم Object**

```
const user = JSON.parse(localStorage.getItem("user"));

console.log(user.name);
```

### **13.5. ذخیره Array**

```
const products = [
    "Laptop",
    "Mobile",
    "Tablet"
];

localStorage.setItem("products", JSON.stringify(products));
```

دریافت Array:

```
const products = JSON.parse(localStorage.getItem("products"));

console.log(products[0]);
```

خروجی:

```
Laptop
```

**نکته مهم:** اگر رشته ذخیره‌شده JSON معتبر نباشد، `JSON.parse()` خطا ایجاد می‌کند.

بنابراین بهتر است هنگام خواندن اطلاعات، خطاهای احتمالی را مدیریت کنیم.

```
try {
    const user = JSON.parse(localStorage.getItem("user"));

    console.log(user);
} catch (error) {
    console.log("Invalid JSON data.");
}
```

## **14. مثال کاربردی: شمارش تعداد کلیک‌ها با localStorage**

یکی از مثال‌های رایج Web Storage، شمارش تعداد کلیک‌های کاربر است.

در این مثال تعداد کلیک‌ها حتی پس از بسته شدن مرورگر نیز باقی می‌ماند.

### **کد کامل**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Click Counter</title>
</head>

<body>

    <h2>Click Counter</h2>

    <p id="result"></p>

    <button onclick="clickCounter()">
        Click Me
    </button>

    <script>
        function clickCounter() {
            let count = Number(
                localStorage.getItem("clickcount") || 0
            );

            count++;

            localStorage.setItem("clickcount", count);

            document.getElementById("result").textContent =
                "You clicked " + count + " times.";
        }

        document.getElementById("result").textContent =
            "You clicked " +
            (localStorage.getItem("clickcount") || 0) +
            " times.";
    </script>

</body>
</html>
```

### **بررسی عملکرد**

**مرحله 1: دریافت مقدار قبلی**

```
let count = Number(localStorage.getItem("clickcount") || 0);
```

مقدار ذخیره‌شده دریافت می‌شود. اگر وجود نداشته باشد، مقدار `0` در نظر گرفته می‌شود.

**مرحله 2: افزایش مقدار**

```
count++;
```

یک واحد به تعداد کلیک‌ها اضافه می‌شود.

**مرحله 3: ذخیره مقدار جدید**

```
localStorage.setItem("clickcount", count);
```

مقدار جدید در Storage ذخیره می‌شود.

**مرحله 4: نمایش نتیجه**

```
document.getElementById("result").textContent =
    "You clicked " + count + " times.";
```

نتیجه در صفحه نمایش داده می‌شود.

## **15. مثال کاربردی: شمارش کلیک‌ها با sessionStorage**

در این مثال نیز تعداد کلیک‌ها را ذخیره می‌کنیم؛ اما فقط برای مدت یک جلسه.

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Session Click Counter</title>
</head>

<body>

    <h2>Session Click Counter</h2>

    <p id="result"></p>

    <button onclick="clickCounter()">
        Click Me
    </button>

    <script>
        function clickCounter() {
            let count = Number(
                sessionStorage.getItem("clickcount") || 0
            );

            count++;

            sessionStorage.setItem("clickcount", count);

            document.getElementById("result").textContent =
                "You clicked " + count +
                " times in this session.";
        }

        document.getElementById("result").textContent =
            "You clicked " +
            (sessionStorage.getItem("clickcount") || 0) +
            " times in this session.";
    </script>

</body>
</html>
```

تفاوت اصلی با مثال قبلی فقط استفاده از `sessionStorage` به‌جای `localStorage` است.

با بسته شدن تب، اطلاعات مربوط به آن جلسه از بین می‌روند.

## **16. رویداد Storage**

Web Storage یک رویداد به نام `storage` دارد.

این رویداد زمانی اجرا می‌شود که اطلاعات Storage از یک سند دیگر تغییر کند.

مثال:

```
window.addEventListener("storage", function(event) {
    console.log("Storage changed!");

    console.log("Key:", event.key);

    console.log("Old Value:", event.oldValue);

    console.log("New Value:", event.newValue);
});
```

اطلاعات مهم رویداد:

|Property|توضیح|
|---|---|
|`event.key`|کلید تغییرکرده|
|`event.oldValue`|مقدار قبلی|
|`event.newValue`|مقدار جدید|
|`event.storageArea`|نوع Storage تغییرکرده|
|`event.url`|آدرس سندی که تغییر را ایجاد کرده است|

### **مثال کاربردی**

فرض کنید دو تب از یک وب‌سایت باز هستند.

در تب اول:

```
localStorage.setItem("theme", "dark");
```

در تب دوم:

```
window.addEventListener("storage", function(event) {
    if (event.key === "theme") {
        console.log("Theme changed to:", event.newValue);
    }
});
```

با تغییر مقدار در تب اول، رویداد Storage در تب دوم اجرا می‌شود.

**نکته مهم:**

- رویداد `storage` در همان سندی که تغییر را ایجاد کرده اجرا نمی‌شود.
    
- تغییر `localStorage` می‌تواند در سندهای دیگر همان Origin اطلاع‌رسانی شود.
    
- تغییر `sessionStorage` فقط در سندهای مرتبط با همان Storage و معمولاً در محدوده همان تب اطلاع‌رسانی می‌شود.
    

## **17. تفاوت Web Storage و Cookies**

هر دو قابلیت برای نگهداری اطلاعات در مرورگر استفاده می‌شوند، اما تفاوت‌های مهمی دارند.

|ویژگی|Web Storage|Cookies|
|---|---|---|
|محل ذخیره|مرورگر|مرورگر|
|ارسال خودکار به سرور|خیر|معمولاً بله|
|حجم قابل ذخیره|بیشتر از Cookie|محدودتر|
|زمان انقضا|بر اساس نوع Storage|قابل تنظیم|
|دسترسی با JavaScript|بله|بسته به تنظیمات|
|کاربرد رایج|تنظیمات و داده‌های محلی|مدیریت Session و ارتباط با سرور|

### **چه زمانی از Web Storage استفاده کنیم؟**

برای مواردی مانند:

- ذخیره تم وب‌سایت
    
- نگهداری تنظیمات کاربر
    
- ذخیره اطلاعات موقت فرم
    
- نگهداری وضعیت رابط کاربری
    

### **چه زمانی از Cookie استفاده کنیم؟**

برای مواردی مانند:

- مدیریت Session سمت سرور
    
- نگهداری اطلاعات احراز هویت با تنظیمات امنیتی مناسب
    
- ارسال اطلاعات مشخص همراه درخواست‌های HTTP
    

**نکته امنیتی:** اطلاعات حساس مانند رمز عبور، توکن‌های احراز هویت و اطلاعات محرمانه را نباید بدون بررسی امنیتی در Web Storage ذخیره کرد. کدهای JavaScript در همان Origin می‌توانند به اطلاعات آن دسترسی داشته باشند؛ بنابراین آسیب‌پذیری XSS می‌تواند باعث افشای این اطلاعات شود.

## **18. محدودیت‌های Web Storage**

Web Storage با وجود سادگی، محدودیت‌هایی دارد.

### **18.1. محدودیت حجم**

فضای ذخیره‌سازی Web Storage محدود است و مقدار دقیق آن به مرورگر و شرایط محیط بستگی دارد.

بنابراین نباید برای ذخیره فایل‌های حجیم از آن استفاده کنیم.

### **18.2. ذخیره‌سازی فقط به‌صورت String**

اطلاعات در Web Storage به‌صورت رشته ذخیره می‌شوند.

برای ذخیره Object و Array باید از JSON استفاده کنیم.

### **18.3. همگام بودن عملیات**

متدهای Web Storage به‌صورت Synchronous اجرا می‌شوند.

یعنی عملیات خواندن و نوشتن می‌تواند اجرای JavaScript را تا پایان عملیات متوقف کند.

برای داده‌های حجیم یا عملیات پرتکرار، این مسئله می‌تواند روی عملکرد برنامه تأثیر بگذارد.

### **18.4. امنیت اطلاعات**

اطلاعات Web Storage برای JavaScript همان Origin قابل دسترسی هستند.

بنابراین:

- رمز عبور را در آن ذخیره نکنید.
    
- اطلاعات حساس را بدون ضرورت ذخیره نکنید.
    
- ورودی‌های کاربران را اعتبارسنجی کنید.
    
- از وب‌سایت در برابر حملات XSS محافظت کنید.
    

### **18.5. وابستگی به Origin**

اطلاعات Storage برای هر Origin جداگانه نگهداری می‌شوند.

بنابراین دو وب‌سایت با Origin متفاوت نمی‌توانند مستقیماً به Storage یکدیگر دسترسی داشته باشند.

## **19. تفاوت Web Storage و IndexedDB**

هر دو برای ذخیره‌سازی اطلاعات در مرورگر استفاده می‌شوند، اما برای نیازهای متفاوتی طراحی شده‌اند.

|ویژگی|Web Storage|IndexedDB|
|---|---|---|
|نوع داده|String|داده‌های ساختاریافته|
|پیچیدگی|ساده|پیشرفته‌تر|
|عملیات|Synchronous|Asynchronous|
|ذخیره Object|با JSON|به‌صورت مستقیم‌تر|
|حجم داده|محدودتر|مناسب داده‌های حجیم‌تر|
|جست‌وجو و Index|ندارد|دارد|
|کاربرد|تنظیمات و اطلاعات کوچک|داده‌های پیچیده و حجیم|

مثال‌هایی از کاربرد IndexedDB:

- برنامه‌های Offline
    
- ذخیره اطلاعات محصولات
    
- ذخیره داده‌های ساختاریافته
    
- برنامه‌های تحت وب پیچیده
    

## **20. نکات تکمیلی و حرفه‌ای**

### **20.1. استفاده از try...catch برای ذخیره‌سازی**

ممکن است عملیات ذخیره‌سازی با خطا مواجه شود.

بنابراین بهتر است در برنامه‌های واقعی از مدیریت خطا استفاده کنیم.

```
try {
    localStorage.setItem("username", "Ali");

    console.log("Data saved successfully.");
} catch (error) {
    console.log("Storage error:", error);
}
```

### **20.2. ساخت توابع عمومی برای Storage**

به‌جای تکرار کدهای ذخیره‌سازی می‌توانیم توابع عمومی ایجاد کنیم.

```
function saveData(key, value) {
    try {
        localStorage.setItem(key, JSON.stringify(value));
    } catch (error) {
        console.error("Save failed:", error);
    }
}

function getData(key) {
    try {
        const data = localStorage.getItem(key);

        return data === null ? null : JSON.parse(data);
    } catch (error) {
        console.error("Read failed:", error);

        return null;
    }
}
```

استفاده:

```
const user = {
    name: "Ali",
    age: 25
};

saveData("user", user);

const savedUser = getData("user");

console.log(savedUser);
```

### **20.3. ذخیره تنظیمات تم وب‌سایت**

یکی از کاربردهای محبوب `localStorage` نگهداری تم انتخابی کاربر است.

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Theme Storage</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 30px;
        }

        .dark {
            background-color: #222;
            color: white;
        }

        .light {
            background-color: white;
            color: black;
        }
    </style>
</head>

<body>

    <h1>Theme Example</h1>

    <button onclick="changeTheme('light')">
        Light Mode
    </button>

    <button onclick="changeTheme('dark')">
        Dark Mode
    </button>

    <script>
        function changeTheme(theme) {
            document.body.className = theme;

            localStorage.setItem("theme", theme);
        }

        const savedTheme = localStorage.getItem("theme") || "light";

        document.body.className = savedTheme;
    </script>

</body>
</html>
```

در این مثال:

- کاربر می‌تواند تم را تغییر دهد.
    
- انتخاب او در `localStorage` ذخیره می‌شود.
    
- با بارگذاری مجدد صفحه، تم قبلی بازیابی می‌شود.
    

### **20.4. ذخیره اطلاعات فرم**

می‌توانیم اطلاعات یک فرم را در مرورگر ذخیره کنیم تا با Refresh شدن صفحه از بین نروند.

مثال:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Form Storage</title>
</head>

<body>

    <input type="text" id="username" placeholder="Enter your name">

    <button onclick="saveName()">
        Save
    </button>

    <script>
        const input = document.getElementById("username");

        input.value = localStorage.getItem("username") || "";

        function saveName() {
            localStorage.setItem("username", input.value);
        }
    </script>

</body>
</html>
```

**نکته:** این روش برای فرم‌های ساده مناسب است؛ اما برای اطلاعات حساس یا فرم‌های حاوی داده محرمانه باید از راهکارهای امن‌تری استفاده شود.

## **21. اشتباهات رایج**

### **اشتباه 1: فراموش کردن تبدیل نوع داده**

نادرست:

```
localStorage.setItem("age", 25);

const age = localStorage.getItem("age");

console.log(age + 5);
```

خروجی:

```
255
```

زیرا مقدار ذخیره‌شده String است.

درست:

```
const age = Number(localStorage.getItem("age"));

console.log(age + 5);
```

خروجی:

```
30
```

### **اشتباه 2: ذخیره مستقیم Object**

نادرست:

```
const user = {
    name: "Ali",
    age: 25
};

localStorage.setItem("user", user);
```

در این حالت Object به رشته‌ای مانند `[object Object]` تبدیل می‌شود.

درست:

```
localStorage.setItem("user", JSON.stringify(user));
```

### **اشتباه 3: فراموش کردن JSON.parse()**

نادرست:

```
const user = localStorage.getItem("user");

console.log(user.name);
```

در این حالت `user` یک رشته است.

درست:

```
const user = JSON.parse(localStorage.getItem("user"));

console.log(user.name);
```

### **اشتباه 4: استفاده از کلید اشتباه**

نادرست:

```
localStorage.setItem("username", "Ali");

console.log(localStorage.getItem("user"));
```

خروجی:

```
null
```

درست:

```
localStorage.setItem("username", "Ali");

console.log(localStorage.getItem("username"));
```

### **اشتباه 5: تصور حذف اطلاعات localStorage با Refresh**

اطلاعات `localStorage` با Refresh صفحه حذف نمی‌شوند.

برای حذف یک کلید:

```
localStorage.removeItem("username");
```

برای حذف همه کلیدها:

```
localStorage.clear();
```

### **اشتباه 6: استفاده از localStorage برای اطلاعات محرمانه**

ذخیره اطلاعاتی مانند رمز عبور یا توکن حساس در `localStorage` می‌تواند خطر امنیتی ایجاد کند.

برای مدیریت Session و احراز هویت، باید راهکارهای امنیتی مناسب سمت سرور و Cookieهای امن مانند `HttpOnly`، `Secure` و `SameSite` را بررسی کرد.

## **22. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Web Storage|ذخیره‌سازی اطلاعات در مرورگر|
|Web Storage API|رابط برنامه‌نویسی ذخیره‌سازی وب|
|localStorage|ذخیره‌سازی پایدار مرورگر|
|sessionStorage|ذخیره‌سازی مخصوص یک جلسه|
|Storage|فضای ذخیره‌سازی|
|Key|کلید|
|Value|مقدار|
|Key-Value Pair|جفت کلید و مقدار|
|Origin|مبدأ وب شامل Protocol، Host و Port|
|Browser Session|جلسه مرورگر|
|`setItem()`|ذخیره مقدار|
|`getItem()`|دریافت مقدار|
|`removeItem()`|حذف یک کلید|
|`clear()`|حذف تمام اطلاعات Storage|
|`key()`|دریافت نام کلید با Index|
|`length`|تعداد کلیدهای ذخیره‌شده|
|String|رشته متنی|
|JSON|قالب تبادل داده|
|`JSON.stringify()`|تبدیل مقدار JavaScript به JSON|
|`JSON.parse()`|تبدیل JSON به مقدار JavaScript|
|Cookie|کوکی مرورگر|
|IndexedDB|پایگاه داده سمت مرورگر|
|Synchronous|همگام|
|Asynchronous|ناهمگام|
|XSS|حمله تزریق اسکریپت بین‌سایتی|
|Storage Event|رویداد تغییر Storage|
|Persistence|ماندگاری اطلاعات|

## **23. تمرین‌ها**

### **تمرین 1: ذخیره نام کاربر**

یک برنامه بنویسید که نام کاربر را در `localStorage` ذخیره کند و سپس آن را نمایش دهد.

**پاسخ:**

```
<!DOCTYPE html>
<html lang="en">
<body>

    <script>
        localStorage.setItem("username", "Ali");

        const username = localStorage.getItem("username");

        document.write(username);
    </script>

</body>
</html>
```

### **تمرین 2: حذف یک کلید**

یک کلید به نام `email` در Storage ذخیره کنید و سپس آن را حذف کنید.

**پاسخ:**

```
localStorage.setItem("email", "ali@example.com");

localStorage.removeItem("email");

console.log(localStorage.getItem("email"));
```

خروجی:

```
null
```

### **تمرین 3: ذخیره یک Object**

یک Object شامل نام، سن و کشور ایجاد کنید و آن را در `localStorage` ذخیره کنید.

**پاسخ:**

```
const user = {
    name: "Ali",
    age: 25,
    country: "Iran"
};

localStorage.setItem("user", JSON.stringify(user));

const savedUser = JSON.parse(localStorage.getItem("user"));

console.log(savedUser);
```

### **تمرین 4: ساخت شمارنده کلیک**

یک دکمه بسازید که با هر کلیک، عدد شمارنده افزایش پیدا کند و مقدار آن در `sessionStorage` ذخیره شود.

**پاسخ:**

```
<!DOCTYPE html>
<html lang="en">
<body>

    <h2 id="counter">0</h2>

    <button onclick="increaseCounter()">
        Click
    </button>

    <script>
        let count = Number(sessionStorage.getItem("count") || 0);

        document.getElementById("counter").textContent = count;

        function increaseCounter() {
            count++;

            sessionStorage.setItem("count", count);

            document.getElementById("counter").textContent = count;
        }
    </script>

</body>
</html>
```

### **تمرین 5: ساخت سیستم ذخیره تم**

یک برنامه ایجاد کنید که کاربر بتواند تم روشن و تاریک را انتخاب کند و انتخاب او پس از Refresh باقی بماند.

**پاسخ:**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <style>
        .light {
            background: white;
            color: black;
        }

        .dark {
            background: #222;
            color: white;
        }
    </style>
</head>

<body>

    <h1>Theme Settings</h1>

    <button onclick="setTheme('light')">
        Light
    </button>

    <button onclick="setTheme('dark')">
        Dark
    </button>

    <script>
        function setTheme(theme) {
            document.body.className = theme;

            localStorage.setItem("theme", theme);
        }

        const theme = localStorage.getItem("theme") || "light";

        document.body.className = theme;
    </script>

</body>
</html>
```

## **24. Mini Project: ساخت سیستم مدیریت کارها (Todo List)**

در این پروژه یک برنامه ساده مدیریت کارها می‌سازیم که اطلاعات آن در `localStorage` ذخیره می‌شوند.

### **امکانات پروژه**

- اضافه کردن کار جدید
    
- نمایش لیست کارها
    
- حذف کارها
    
- ذخیره خودکار اطلاعات
    
- بازیابی اطلاعات پس از Refresh
    
- نمایش وضعیت انجام کارها
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Todo List</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 40px auto;
            padding: 20px;
            background: #f4f4f4;
        }

        .container {
            background: white;
            padding: 20px;
            border-radius: 10px;
        }

        input {
            padding: 10px;
            width: 65%;
        }

        button {
            padding: 10px;
            cursor: pointer;
        }

        ul {
            padding: 0;
            list-style: none;
        }

        li {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            padding: 10px;
            margin-top: 10px;
            background: #eee;
            border-radius: 5px;
        }

        .completed {
            text-decoration: line-through;
            opacity: 0.6;
        }

        .delete {
            background: #dc3545;
            color: white;
            border: none;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>Todo List</h1>

        <input
            type="text"
            id="taskInput"
            placeholder="Enter a task"
        >

        <button onclick="addTask()">
            Add
        </button>

        <ul id="taskList"></ul>

    </div>

    <script>
        let tasks = [];

        try {
            tasks = JSON.parse(
                localStorage.getItem("tasks") || "[]"
            );

            if (!Array.isArray(tasks)) {
                tasks = [];
            }
        } catch (error) {
            tasks = [];
        }

        function saveTasks() {
            localStorage.setItem(
                "tasks",
                JSON.stringify(tasks)
            );
        }

        function renderTasks() {
            const taskList = document.getElementById("taskList");

            taskList.innerHTML = "";

            tasks.forEach(function(task, index) {
                const li = document.createElement("li");

                const span = document.createElement("span");

                span.textContent = task.text;

                if (task.completed) {
                    span.classList.add("completed");
                }

                span.addEventListener("click", function() {
                    toggleTask(index);
                });

                const deleteButton = document.createElement("button");

                deleteButton.textContent = "Delete";

                deleteButton.className = "delete";

                deleteButton.addEventListener("click", function() {
                    deleteTask(index);
                });

                li.appendChild(span);

                li.appendChild(deleteButton);

                taskList.appendChild(li);
            });
        }

        function addTask() {
            const input = document.getElementById("taskInput");

            const text = input.value.trim();

            if (text === "") {
                return;
            }

            tasks.push({
                text: text,
                completed: false
            });

            input.value = "";

            saveTasks();

            renderTasks();
        }

        function deleteTask(index) {
            tasks.splice(index, 1);

            saveTasks();

            renderTasks();
        }

        function toggleTask(index) {
            tasks[index].completed = !tasks[index].completed;

            saveTasks();

            renderTasks();
        }

        renderTasks();
    </script>

</body>
</html>
```

### **بررسی بخش‌های پروژه**

**1. تعریف آرایه کارها**

```
let tasks = [];
```

اطلاعات کارها در این آرایه نگهداری می‌شوند.

**2. بازیابی اطلاعات**

```
tasks = JSON.parse(
    localStorage.getItem("tasks") || "[]"
);
```

در ابتدای اجرای برنامه، اطلاعات ذخیره‌شده خوانده می‌شوند.

**3. ذخیره اطلاعات**

```
function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}
```

آرایه به JSON تبدیل و در `localStorage` ذخیره می‌شود.

**4. اضافه کردن کار**

```
tasks.push({
    text: text,
    completed: false
});
```

یک Object جدید به آرایه اضافه می‌شود.

**5. حذف کار**

```
tasks.splice(index, 1);
```

کار موردنظر از آرایه حذف می‌شود.

**6. تغییر وضعیت کار**

```
tasks[index].completed = !tasks[index].completed;
```

وضعیت انجام‌شدن کار تغییر می‌کند.

**7. نمایش مجدد اطلاعات**

```
renderTasks();
```

لیست کارها دوباره در صفحه نمایش داده می‌شود.

## **25. سؤالات ارزیابی**

1. Web Storage API چیست؟
    
2. Web Storage چه تفاوتی با Cookie دارد؟
    
3. انواع Web Storage کدام‌اند؟
    
4. تفاوت `localStorage` و `sessionStorage` چیست؟
    
5. اطلاعات `localStorage` چه زمانی حذف می‌شوند؟
    
6. اطلاعات `sessionStorage` چه زمانی حذف می‌شوند؟
    
7. ویژگی Origin در Web Storage چه مفهومی دارد؟
    
8. متد `setItem()` چه کاربردی دارد؟
    
9. متد `getItem()` چه کاری انجام می‌دهد؟
    
10. اگر یک کلید در Storage وجود نداشته باشد، `getItem()` چه مقداری برمی‌گرداند؟
    
11. متد `removeItem()` چه کاربردی دارد؟
    
12. تفاوت `removeItem()` و `clear()` چیست؟
    
13. ویژگی `length` چه اطلاعاتی برمی‌گرداند؟
    
14. متد `key()` چه کاربردی دارد؟
    
15. چرا اطلاعات Web Storage به‌صورت String ذخیره می‌شوند؟
    
16. چرا برای ذخیره Object از `JSON.stringify()` استفاده می‌کنیم؟
    
17. متد `JSON.parse()` چه کاری انجام می‌دهد؟
    
18. رویداد `storage` چه زمانی اجرا می‌شود؟
    
19. چرا عملیات Web Storage برای داده‌های حجیم مناسب نیست؟
    
20. تفاوت Web Storage و IndexedDB چیست؟
    

## **26. جمع‌بندی فصل**

در این فصل با Web Storage API و روش ذخیره‌سازی اطلاعات در مرورگر آشنا شدیم.

نکات کلیدی:

- Web Storage API برای ذخیره اطلاعات به‌صورت محلی در مرورگر استفاده می‌شود.
    
- دو نوع اصلی آن `localStorage` و `sessionStorage` هستند.
    
- `localStorage` اطلاعات را بدون تاریخ انقضای خودکار نگهداری می‌کند.
    
- `sessionStorage` اطلاعات را برای مدت یک جلسه نگهداری می‌کند.
    
- `setItem()` برای ذخیره اطلاعات استفاده می‌شود.
    
- `getItem()` برای دریافت اطلاعات کاربرد دارد.
    
- `removeItem()` یک کلید مشخص را حذف می‌کند.
    
- `clear()` تمام اطلاعات Storage مربوطه را حذف می‌کند.
    
- `length` تعداد کلیدهای ذخیره‌شده را مشخص می‌کند.
    
- `key()` نام کلید را بر اساس Index برمی‌گرداند.
    
- اطلاعات Web Storage به‌صورت String ذخیره می‌شوند.
    
- برای ذخیره Object و Array از `JSON.stringify()` استفاده می‌کنیم.
    
- برای بازیابی Object و Array از `JSON.parse()` استفاده می‌کنیم.
    
- رویداد `storage` تغییرات Storage را در سندهای دیگر اطلاع می‌دهد.
    
- Web Storage برای تنظیمات و اطلاعات کوچک مناسب است.
    
- برای اطلاعات پیچیده و حجیم‌تر می‌توان از IndexedDB استفاده کرد.
    
- اطلاعات حساس نباید بدون بررسی امنیتی در Web Storage ذخیره شوند.
    

---