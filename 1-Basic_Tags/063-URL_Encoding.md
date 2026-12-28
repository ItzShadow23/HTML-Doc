# **فصل 63 - رمزگذاری آدرس‌های اینترنتی (HTML URL Encoding)**

## **1. مقدمه**

در وب، برای دسترسی به صفحات، تصاویر، فایل‌ها و سایر منابع از آدرس اینترنتی (URL) استفاده می‌کنیم.

URLها معمولاً از حروف انگلیسی، اعداد و تعدادی کاراکتر خاص تشکیل می‌شوند؛ اما گاهی لازم است در آدرس اینترنتی از کاراکترهایی استفاده کنیم که خارج از مجموعه ASCII هستند.

برای مثال:

- فاصله (Space)
    
- حروف فارسی و عربی
    
- حروف چینی و ژاپنی
    
- نمادهایی مانند `€` و `©`
    
- برخی کاراکترهای خاص مانند `&`، `?` و `#`
    

برای انتقال صحیح این کاراکترها در URL از روشی به نام **URL Encoding** استفاده می‌شود.

در این فصل یاد می‌گیریم:

- URL چیست و از چه بخش‌هایی تشکیل می‌شود.
    
- URL Encoding چه کاربردی دارد.
    
- کاراکترها چگونه به فرمت Percent-Encoding تبدیل می‌شوند.
    
- تفاوت `%20` و `+` چیست.
    
- چگونه متن فارسی را در URL استفاده کنیم.
    
- چگونه با JavaScript آدرس‌ها را Encode و Decode کنیم.
    
- تفاوت Encoding در بخش‌های مختلف URL چیست.
    

## **2. آدرس اینترنتی چیست؟ (URL)**

URL مخفف Uniform Resource Locator است و به آدرسی گفته می‌شود که محل یک منبع در اینترنت را مشخص می‌کند.

برای مثال:

```
https://www.example.com/products/index.html
```

این آدرس به مرورگر کمک می‌کند تا منبع موردنظر را از سرور دریافت کند.

URL می‌تواند شامل نام دامنه (Domain Name) یا آدرس IP باشد.

مثال با نام دامنه:

```
https://www.example.com
```

مثال با IP:

```
http://192.168.1.10
```

مرورگر با استفاده از URL درخواست دسترسی به منبع موردنظر را ارسال می‌کند.

## **3. ساختار URL**

یک URL معمولاً از بخش‌های مختلفی تشکیل می‌شود.

ساختار کلی:

```
scheme://prefix.domain:port/path/filename?query#fragment
```

مثال:

```
https://www.example.com:443/products/index.html?category=books&id=25#details
```

اجزای URL:

|بخش|مقدار نمونه|کاربرد|
|---|---|---|
|Scheme|`https`|نوع پروتکل|
|Prefix|`www`|پیشوند اختیاری دامنه|
|Domain|`example.com`|نام دامنه|
|Port|`443`|شماره پورت|
|Path|`/products/`|مسیر منبع|
|Filename|`index.html`|نام فایل|
|Query|`?category=books&id=25`|پارامترهای درخواست|
|Fragment|`#details`|بخش مشخصی از سند|

### **3.1. Scheme**

Scheme مشخص می‌کند از چه نوع پروتکلی یا سازوکاری برای دسترسی به منبع استفاده می‌شود.

نمونه‌های رایج:

|Scheme|مفهوم|کاربرد|
|---|---|---|
|`http`|Hypertext Transfer Protocol|انتقال صفحات وب|
|`https`|HTTP Secure|انتقال امن صفحات وب|
|`ftp`|File Transfer Protocol|انتقال فایل|
|`file`|File URL|دسترسی به فایل محلی|
|`mailto`|Mail URL|ایجاد لینک ایمیل|
|`tel`|Telephone URL|ایجاد لینک تماس|

مثال:

```
<a href="https://example.com">Website</a>

<a href="mailto:info@example.com">Send Email</a>

<a href="tel:+123456789">Call Us</a>
```

نکته: همه Schemeها پروتکل انتقال وب نیستند؛ برای مثال `mailto` و `tel` معمولاً برنامه مناسب دستگاه را برای انجام عملیات باز می‌کنند.

### **3.2. Domain**

Domain نامی است که برای شناسایی یک وب‌سایت یا میزبان استفاده می‌شود.

مثال:

```
www.example.com
```

بخش‌های آن:

- `www`: پیشوند یا Subdomain
    
- `example`: نام دامنه
    
- `com`: دامنه سطح بالا (Top-Level Domain)
    

### **3.3. Port**

Port شماره‌ای است که سرویس موردنظر روی میزبان از طریق آن در دسترس قرار می‌گیرد.

مثال:

```
https://example.com:443
```

پورت‌های رایج:

|Protocol|Default Port|
|---|---|
|HTTP|80|
|HTTPS|443|
|FTP|21|

معمولاً هنگام استفاده از پورت پیش‌فرض، نیازی به نوشتن آن در URL نیست.

### **3.4. Path**

Path مسیر دسترسی به منبع در سرور را مشخص می‌کند.

مثال:

```
https://example.com/products/books/
```

در این مثال:

```
/products/books/
```

مسیر منبع است.

### **3.5. Query String**

Query String برای ارسال پارامترها و داده‌های موردنیاز یک درخواست استفاده می‌شود.

مثال:

```
https://example.com/search?q=html&category=tutorial
```

در این URL:

- `?` شروع Query String است.
    
- `q=html` یک پارامتر است.
    
- `&` پارامترها را از هم جدا می‌کند.
    
- `category=tutorial` پارامتر دوم است.
    

### **3.6. Fragment**

Fragment برای اشاره به بخش مشخصی از یک سند استفاده می‌شود.

مثال:

```
https://example.com/docs.html#installation
```

در این مثال:

```
#installation
```

مرورگر را به بخشی از سند که شناسه `installation` دارد هدایت می‌کند.

نمونه HTML:

```
<h2 id="installation">Installation</h2>
```

## **4. URL Encoding چیست؟**

URL Encoding روشی برای تبدیل کاراکترهای خاص و غیر ASCII به فرمتی مناسب برای قرار گرفتن در URL است.

در این روش، کاراکترها به شکل زیر نمایش داده می‌شوند:

```
%HH
```

در این ساختار:

- `%` نشان‌دهنده شروع یک بخش رمزگذاری‌شده است.
    
- `HH` یک مقدار Hexadecimal دو رقمی است.
    

برای مثال، در UTF-8:

```
Space → %20
```

کاراکتر فاصله به مقدار Hexadecimal `20` تبدیل می‌شود و سپس علامت `%` به ابتدای آن اضافه می‌شود.

### **4.1. چرا به URL Encoding نیاز داریم؟**

URLها دارای ساختار مشخصی هستند و برخی کاراکترها در آن‌ها نقش خاصی دارند.

برای مثال:

- `?` شروع Query String است.
    
- `&` جداکننده پارامترها است.
    
- `#` شروع Fragment است.
    
- `/` جداکننده بخش‌های Path است.
    
- `=` جداکننده نام و مقدار پارامتر است.
    

اگر بخواهیم همین کاراکترها را به‌عنوان داده معمولی ارسال کنیم، باید در بخش مناسب URL آن‌ها را Encode کنیم.

همچنین برخی کاراکترها مانند فاصله و حروف فارسی مستقیماً در فرم استاندارد ASCII قابل نمایش نیستند.

URL Encoding این مشکل را برطرف می‌کند.

### **4.2. فرمت Percent-Encoding**

روش استاندارد رمزگذاری URL با نام Percent-Encoding شناخته می‌شود.

مثال:

|Character|Encoded|
|---|---|
|Space|`%20`|
|`!`|`%21`|
|`#`|`%23`|
|`$`|`%24`|
|`%`|`%25`|
|`&`|`%26`|
|`+`|`%2B`|
|`/`|`%2F`|
|`=`|`%3D`|
|`?`|`%3F`|
|`@`|`%40`|

نکته: این مقادیر زمانی به‌عنوان داده Encode می‌شوند که در بخش مربوط به URL نیاز به نمایش آن‌ها به‌صورت داده داشته باشیم. کاراکترهای ساختاری URL را نباید بدون توجه به موقعیتشان به‌صورت یکسان Encode کرد.

## **5. نحوه عملکرد URL Encoding**

برای درک بهتر، فرض کنید می‌خواهیم متن زیر را در URL قرار دهیم:

```
Hello World
```

این متن شامل یک فاصله است.

در روش Percent-Encoding، فاصله به `%20` تبدیل می‌شود:

```
Hello%20World
```

بنابراین URL زیر:

```
https://example.com/search?q=Hello%20World
```

می‌تواند متن موردنظر را در قالب Query String ارسال کند.

### **5.1. تبدیل کاراکتر به Hexadecimal**

در UTF-8 هر کاراکتر ابتدا به یک یا چند بایت تبدیل می‌شود.

سپس هر بایت به نمایش Hexadecimal تبدیل می‌شود و در قالب `%HH` قرار می‌گیرد.

مثال برای حرف `A`:

```
Character: A
Unicode: U+0041
UTF-8 Byte: 41
URL Encoding: A
```

حرف `A` جزو کاراکترهای Unreserved است؛ بنابراین نیازی به Percent-Encoding ندارد.

مثال برای فاصله:

```
Character: Space
UTF-8 Byte: 20
URL Encoding: %20
```

مثال برای علامت `©`:

```
Character: ©
Unicode: U+00A9
UTF-8 Bytes: C2 A9
URL Encoding: %C2%A9
```

بنابراین یک کاراکتر ممکن است به چند بخش `%HH` تبدیل شود.

## **6. تفاوت Space و + در URL Encoding**

یکی از نکات مهم URL Encoding، تفاوت `%20` و `+` است.

### **6.1. استفاده از %20**

در Percent-Encoding استاندارد، فاصله به شکل زیر نمایش داده می‌شود:

```
Hello%20World
```

این نمایش در بخش‌های مختلف URL قابل استفاده است.

### **6.2. استفاده از +**

در قالب `application/x-www-form-urlencoded` که برای داده‌های فرم استفاده می‌شود، فاصله معمولاً به علامت `+` تبدیل می‌شود.

مثال:

```
Hello+World
```

این روش در Query Stringهایی که با قواعد فرم Encode شده‌اند بسیار رایج است.

### **6.3. مقایسه**

|Character|Percent-Encoding|Form Encoding|
|---|---|---|
|Space|`%20`|`+`|
|`+`|`%2B`|`%2B`|
|`&`|`%26`|`%26`|
|`=`|`%3D`|`%3D`|

مثال:

```
Original: Hello World

Percent-Encoding:
Hello%20World

Form Encoding:
Hello+World
```

نکته بسیار مهم: علامت `+` در همه بخش‌های URL به معنی فاصله نیست. این تفسیر مخصوص قواعد Form Encoding است.

اگر مقدار واقعی داده یک علامت `+` باشد، در Form Encoding باید آن را به `%2B` تبدیل کنیم.

## **7. URL Encoding و کاراکترهای غیر ASCII**

در HTML5، Encoding پیش‌فرض صفحات وب UTF-8 است.

هنگام Encode کردن متن‌های غیر ASCII، ابتدا بایت‌های UTF-8 آن‌ها به Percent-Encoding تبدیل می‌شوند.

### **7.1. نمونه کاراکترهای رایج**

|Character|Windows-1252|UTF-8|
|---|---|---|
|`€`|`%80`|`%E2%82%AC`|
|`£`|`%A3`|`%C2%A3`|
|`©`|`%A9`|`%C2%A9`|
|`®`|`%AE`|`%C2%AE`|
|`À`|`%C0`|`%C3%80`|
|`Á`|`%C1`|`%C3%81`|
|`Â`|`%C2`|`%C3%82`|
|`Ã`|`%C3`|`%C3%83`|
|`Ä`|`%C4`|`%C3%84`|
|`Å`|`%C5`|`%C3%85`|

توجه: مقادیر ستون UTF-8 مربوط به Percent-Encoding بایت‌های UTF-8 هستند. در پروژه‌های جدید وب باید از UTF-8 استفاده کنید.

### **7.2. مثال برای متن فارسی**

فرض کنید متن زیر را داریم:

```
سلام
```

در UTF-8 بایت‌های این متن به شکل زیر هستند:

```
D8 B3 D9 84 D8 A7 D9 85
```

نمایش Percent-Encoding:

```
%D8%B3%D9%84%D8%A7%D9%85
```

بنابراین یک URL دارای متن فارسی می‌تواند به شکل زیر باشد:

```
https://example.com/search?q=%D8%B3%D9%84%D8%A7%D9%85
```

### **7.3. مثال برای Emoji**

کاراکتر 😀 در UTF-8 به چهار بایت تبدیل می‌شود:

```
F0 9F 98 80
```

Percent-Encoding:

```
%F0%9F%98%80
```

مثال URL:

```
https://example.com/search?q=%F0%9F%98%80
```

## **8. استفاده از URL Encoding در HTML**

در HTML معمولاً URLها را در ویژگی‌هایی مانند `href` و `src` قرار می‌دهیم.

مرورگر در بسیاری از شرایط می‌تواند URLهای دارای کاراکترهای Unicode را مدیریت کند؛ اما هنگام ساخت URL، به‌خصوص برای داده‌های Query String، بهتر است از Encoding صحیح استفاده کنیم.

### **8.1. استفاده در لینک‌ها (href)**

```
<a href="https://example.com/search?q=Hello%20World">
  Search
</a>
```

در این مثال، عبارت `Hello World` با `%20` در URL قرار گرفته است.

### **8.2. استفاده در تصاویر (src)**

```
<img
  src="https://example.com/images/my%20photo.jpg"
  alt="My Photo"
>
```

در این مثال نام فایل شامل فاصله است و فاصله به `%20` تبدیل شده است.

### **8.3. استفاده در فرم‌ها**

وقتی یک فرم HTML ارسال می‌شود، مرورگر داده‌های فرم را بر اساس روش ارسال و نوع Encoding مشخص‌شده پردازش می‌کند.

مثال:

```
<form action="/search" method="get">
  <label for="q">Search:</label>

  <input
    type="text"
    id="q"
    name="q"
  >

  <button type="submit">Search</button>
</form>
```

اگر کاربر عبارت زیر را وارد کند:

```
Hello World
```

مرورگر معمولاً درخواست را با Query String مشابه زیر ارسال می‌کند:

```
/search?q=Hello+World
```

در این حالت از قواعد `application/x-www-form-urlencoded` استفاده شده است.

### **8.4. ویژگی enctype**

ویژگی `enctype` نوع رمزگذاری داده‌های فرم را مشخص می‌کند.

مثال:

```
<form
  action="/submit"
  method="post"
  enctype="application/x-www-form-urlencoded"
>
  <input type="text" name="username">

  <button type="submit">Submit</button>
</form>
```

مقادیر رایج `enctype`:

|Value|کاربرد|
|---|---|
|`application/x-www-form-urlencoded`|ارسال معمول داده‌های فرم با Encoding مخصوص فرم|
|`multipart/form-data`|ارسال فایل و داده‌های فرم به‌صورت بخش‌های جداگانه|
|`text/plain`|ارسال داده‌ها به شکل متن ساده|

نکته: URL Encoding با رمزگذاری امنیتی (Encryption) متفاوت است. Percent-Encoding فقط نمایش داده‌ها را برای استفاده در URL تغییر می‌دهد و اطلاعات را محرمانه نمی‌کند.

## **9. رمزگذاری و رمزگشایی URL در JavaScript**

JavaScript توابع داخلی مختلفی برای Encode و Decode کردن متن‌ها دارد.

این توابع برای ساخت URLهای پویا و مدیریت داده‌های کاربران بسیار کاربردی هستند.

مهم‌ترین توابع:

|Function|کاربرد|
|---|---|
|`encodeURI()`|Encode کردن URL کامل با حفظ کاراکترهای ساختاری|
|`decodeURI()`|Decode کردن URL کامل|
|`encodeURIComponent()`|Encode کردن یک بخش از URL|
|`decodeURIComponent()`|Decode کردن یک بخش از URL|

### **9.1. تابع encodeURI()**

این تابع برای Encode کردن یک URL کامل استفاده می‌شود.

مثال:

```
const url = "https://example.com/search?q=Hello World";

const encodedURL = encodeURI(url);

console.log(encodedURL);
```

خروجی:

```
https://example.com/search?q=Hello%20World
```

نکته مهم: `encodeURI()` کاراکترهای ساختاری مانند `?`، `&`، `=` و `#` را حفظ می‌کند؛ زیرا ممکن است بخشی از ساختار URL باشند.

بنابراین برای Encode کردن مقدار یک پارامتر به‌تنهایی انتخاب مناسبی نیست.

### **9.2. تابع decodeURI()**

برای Decode کردن URL کامل از `decodeURI()` استفاده می‌کنیم.

```
const encodedURL =
  "https://example.com/search?q=Hello%20World";

const decodedURL = decodeURI(encodedURL);

console.log(decodedURL);
```

خروجی:

```
https://example.com/search?q=Hello World
```

این تابع بخش‌های ساختاری URL را به‌عنوان ساختار حفظ می‌کند.

### **9.3. تابع encodeURIComponent()**

این تابع برای Encode کردن یک بخش مستقل از URL استفاده می‌شود.

مثلاً:

- مقدار یک Query Parameter
    
- نام یک فایل
    
- بخشی از یک مسیر
    
- مقدار واردشده توسط کاربر
    

مثال:

```
const search = "Hello World";

const encodedSearch = encodeURIComponent(search);

console.log(encodedSearch);
```

خروجی:

```
Hello%20World
```

این تابع علاوه بر فاصله، کاراکترهایی مانند `&`، `=`، `?` و `/` را نیز Encode می‌کند.

مثال:

```
const value = "HTML & CSS";

console.log(encodeURIComponent(value));
```

خروجی:

```
HTML%20%26%20CSS
```

### **9.4. تابع decodeURIComponent()**

برای بازگرداندن مقدار Encode شده به متن اصلی از این تابع استفاده می‌کنیم.

```
const encodedValue = "HTML%20%26%20CSS";

const decodedValue =
  decodeURIComponent(encodedValue);

console.log(decodedValue);
```

خروجی:

```
HTML & CSS
```

### **9.5. تفاوت encodeURI و encodeURIComponent**

|ویژگی|`encodeURI()`|`encodeURIComponent()`|
|---|---|---|
|کاربرد|URL کامل|یک بخش از URL|
|فاصله|Encode می‌شود|Encode می‌شود|
|`?`|حفظ می‌شود|Encode می‌شود|
|`&`|حفظ می‌شود|Encode می‌شود|
|`=`|حفظ می‌شود|Encode می‌شود|
|`/`|حفظ می‌شود|Encode می‌شود|
|`#`|حفظ می‌شود|Encode می‌شود|

مثال:

```
const text = "HTML & CSS";

console.log(encodeURI(text));

console.log(encodeURIComponent(text));
```

خروجی:

```
HTML%20&%20CSS

HTML%20%26%20CSS
```

برای قرار دادن داده داخل Query String معمولاً `encodeURIComponent()` مناسب‌تر است.

### **9.6. مدیریت خطا هنگام Decode**

اگر رشته Encode شده ناقص یا نامعتبر باشد، توابع Decode ممکن است خطای `URIError` ایجاد کنند.

مثال:

```
try {
  const result = decodeURIComponent("%E0%A4%A");

  console.log(result);
} catch (error) {
  console.error("Invalid URL encoding");
}
```

به همین دلیل هنگام پردازش داده‌های غیرقابل اعتماد، بهتر است Decode را در یک ساختار مدیریت خطا انجام دهید.

## **10. استفاده از URL و URLSearchParams**

در JavaScript یک API به نام `URL` وجود دارد که برای ساخت و مدیریت URLها استفاده می‌شود.

همچنین `URLSearchParams` برای مدیریت Query String بسیار کاربردی است.

### **10.1. ساخت URL**

```
const url = new URL("https://example.com/search");

console.log(url.href);
console.log(url.hostname);
console.log(url.pathname);
```

خروجی:

```
https://example.com/search

example.com

/search
```

### **10.2. اضافه کردن Query Parameter**

```
const url = new URL("https://example.com/search");

url.searchParams.set("q", "Hello World");

console.log(url.href);
```

خروجی:

```
https://example.com/search?q=Hello+World
```

در این مثال `URLSearchParams` مقدار پارامتر را با قواعد Form Encoding مدیریت می‌کند.

### **10.3. اضافه کردن چند پارامتر**

```
const url = new URL("https://example.com/search");

url.searchParams.set("q", "HTML CSS");
url.searchParams.set("category", "tutorial");
url.searchParams.set("page", "2");

console.log(url.href);
```

خروجی:

```
https://example.com/search?q=HTML+CSS&category=tutorial&page=2
```

### **10.4. دریافت مقدار پارامتر**

```
const url = new URL(
  "https://example.com/search?q=HTML&category=tutorial"
);

console.log(url.searchParams.get("q"));

console.log(url.searchParams.get("category"));
```

خروجی:

```
HTML

tutorial
```

### **10.5. بررسی وجود پارامتر**

```
const url = new URL(
  "https://example.com/search?q=HTML"
);

console.log(url.searchParams.has("q"));

console.log(url.searchParams.has("category"));
```

خروجی:

```
true

false
```

### **10.6. حذف پارامتر**

```
const url = new URL(
  "https://example.com/search?q=HTML&category=books"
);

url.searchParams.delete("category");

console.log(url.href);
```

خروجی:

```
https://example.com/search?q=HTML
```

### **10.7. تفاوت URLSearchParams و encodeURIComponent**

`encodeURIComponent()` برای Encode کردن یک مقدار مستقل استفاده می‌شود.

اما `URLSearchParams` ساختار Query String را نیز مدیریت می‌کند.

برای مثال:

```
const params = new URLSearchParams();

params.set("q", "HTML & CSS");
params.set("page", "2");

console.log(params.toString());
```

خروجی:

```
q=HTML+%26+CSS&page=2
```

در اینجا:

- مقدار `q` به‌درستی Encode شده است.
    
- فاصله با `+` نمایش داده شده است.
    
- علامت `&` داخل مقدار به `%26` تبدیل شده است.
    
- علامت `&` بین پارامترها به‌عنوان جداکننده حفظ شده است.
    

این روش برای ساخت Query String معمولاً ساده‌تر و مطمئن‌تر از اتصال دستی رشته‌ها است.

## **11. تفاوت Encoding در بخش‌های مختلف URL**

یکی از نکات مهم این است که تمام قسمت‌های URL با قواعد یکسانی مدیریت نمی‌شوند.

برای مثال:

- Path دارای قواعد مربوط به Segmentهای مسیر است.
    
- Query String می‌تواند با قواعد Form Encoding پردازش شود.
    
- Fragment بخشی جداگانه از URL است.
    
- Scheme و Domain نیز قواعد خاص خود را دارند.
    

### **11.1. Encoding در Query Parameter**

فرض کنید مقدار جستجو این باشد:

```
HTML & CSS
```

نباید مقدار را به‌صورت خام به URL اضافه کنیم:

```
https://example.com/search?q=HTML & CSS
```

روش مناسب:

```
const query = "HTML & CSS";

const url = "https://example.com/search?q=" +
  encodeURIComponent(query);

console.log(url);
```

خروجی:

```
https://example.com/search?q=HTML%20%26%20CSS
```

### **11.2. Encoding در Path Segment**

فرض کنید نام یک فایل شامل فاصله باشد:

```
my document.html
```

می‌توان آن را به شکل زیر Encode کرد:

```
const filename = "my document.html";

const url = "https://example.com/files/" +
  encodeURIComponent(filename);

console.log(url);
```

خروجی:

```
https://example.com/files/my%20document.html
```

نکته: `encodeURIComponent()` کاراکتر `/` را نیز Encode می‌کند. بنابراین آن را برای یک Segment مستقل استفاده کنید، نه برای Encode کردن یک مسیر کامل چندبخشی.

### **11.3. Encoding در Fragment**

فرض کنید شناسه یک بخش دارای فاصله باشد:

```
const section = "Getting Started";

const url = "https://example.com/docs#" +
  encodeURIComponent(section);

console.log(url);
```

خروجی:

```
https://example.com/docs#Getting%20Started
```

در این مثال مقدار Fragment به‌صورت مستقل Encode شده است.

## **12. امنیت و نکات مهم URL Encoding**

URL Encoding یک روش تبدیل داده است، نه یک روش امنیتی.

در زمان ساخت و پردازش URL باید به چند نکته توجه کنیم.

### **12.1. URL Encoding رمزگذاری امنیتی نیست**

مثال:

```
Hello → Hello
```

و:

```
سلام → %D8%B3%D9%84%D8%A7%D9%85
```

هر فردی می‌تواند با Decode کردن مقدار دوم، متن اصلی را به دست آورد.

بنابراین اطلاعات حساس مانند رمز عبور یا کلیدهای محرمانه را نباید صرفاً به دلیل Encode شدن در URL قرار داد.

### **12.2. جلوگیری از Parameter Injection**

فرض کنید یک کاربر مقدار زیر را وارد کند:

```
admin&role=admin
```

اگر این مقدار بدون Encode شدن به Query String اضافه شود، ممکن است به‌عنوان پارامترهای جداگانه تفسیر شود.

روش صحیح:

```
const username = "admin&role=admin";

const url = new URL("https://example.com/profile");

url.searchParams.set("username", username);

console.log(url.href);
```

خروجی:

```
https://example.com/profile?username=admin%26role%3Dadmin
```

در این حالت، مقدار واردشده در یک پارامتر باقی می‌ماند.

### **12.3. تفاوت URL Encoding و HTML Escaping**

این دو مفهوم یکسان نیستند.

URL Encoding برای قرار دادن داده در URL استفاده می‌شود.

HTML Escaping برای نمایش امن متن در HTML و جلوگیری از تفسیر اشتباه کاراکترها به‌عنوان Markup استفاده می‌شود.

مثال URL Encoding:

```
A&B → A%26B
```

مثال HTML Escaping:

```
A&B → A&amp;B
```

اگر یک URL را در ویژگی HTML مانند `href` قرار می‌دهید، باید قواعد هر دو Context را رعایت کنید:

- ابتدا URL را به‌درستی بسازید.
    
- سپس آن را به‌عنوان مقدار Attribute در HTML قرار دهید.
    
- برای داده‌های غیرقابل اعتماد، از روش‌های امن DOM مانند `setAttribute()` استفاده کنید.
    
- همچنین Scheme و مقصد URL را اعتبارسنجی کنید؛ زیرا Encoding به‌تنهایی جلوی URLهای مخرب مانند `javascript:` را نمی‌گیرد.
    

### **12.4. از Double Encoding جلوگیری کنید**

Double Encoding زمانی رخ می‌دهد که یک مقدار قبلاً Encode شده، دوباره Encode شود.

مثال:

```
Original: Hello World

First Encoding:
Hello%20World

Second Encoding:
Hello%2520World
```

چرا؟

چون علامت `%` در Encoding دوم به `%25` تبدیل می‌شود.

بنابراین باید بدانید مقدار ورودی قبلاً Encode شده است یا خیر.

### **12.5. از Decode چندباره خودداری کنید**

Decode کردن بیش از حد نیز می‌تواند مشکلات امنیتی ایجاد کند.

برای مثال، ممکن است یک سیستم مقدار را چند بار Decode کند و کاراکترهایی که قبلاً به‌صورت داده بی‌خطر به نظر می‌رسیدند، به کاراکترهای ساختاری تبدیل شوند.

همیشه Decode را مطابق قرارداد داده و فقط به تعداد لازم انجام دهید.

## **13. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از فاصله خام در URL**

نامناسب:

```
https://example.com/search?q=Hello World
```

مناسب:

```
https://example.com/search?q=Hello%20World
```

### **اشتباه 2: استفاده از encodeURI برای مقدار پارامتر**

نامناسب:

```
const value = "HTML & CSS";

const result = encodeURI(value);
```

در این حالت `&` Encode نمی‌شود و ممکن است به‌عنوان جداکننده پارامترها تفسیر شود.

مناسب:

```
const value = "HTML & CSS";

const result = encodeURIComponent(value);
```

### **اشتباه 3: Encode کردن URL کامل با encodeURIComponent**

نامناسب:

```
const url = "https://example.com/search?q=HTML";

console.log(encodeURIComponent(url));
```

این کار تمام کاراکترهای ساختاری URL را نیز Encode می‌کند.

برای URL کامل از `encodeURI()` یا API مربوط به `URL` استفاده کنید.

### **اشتباه 4: اشتباه گرفتن + با فاصله**

علامت `+` همیشه به معنی فاصله نیست.

در Percent-Encoding معمولی، علامت `+` یک کاراکتر مستقل است و فاصله با `%20` نمایش داده می‌شود.

در Form Encoding، `+` به معنی فاصله است.

### **اشتباه 5: فراموش کردن Encode کردن کاراکترهای خاص**

اگر مقدار پارامتر شامل `&` یا `=` باشد و Encode نشود، ممکن است ساختار Query String تغییر کند.

### **اشتباه 6: Encode کردن چندباره داده**

نامناسب:

```
let value = "Hello World";

value = encodeURIComponent(value);

value = encodeURIComponent(value);
```

این کار باعث Double Encoding می‌شود.

### **اشتباه 7: تصور اینکه URL Encoding امنیت ایجاد می‌کند**

URL Encoding فقط نحوه نمایش داده‌ها را تغییر می‌دهد و اطلاعات را مخفی یا رمزگذاری امنیتی نمی‌کند.

### **اشتباه 8: Encode کردن کل Path به‌جای Segment**

نامناسب:

```
const path = "/products/my book";

console.log(encodeURIComponent(path));
```

در این حالت `/`ها نیز Encode می‌شوند.

مناسب:

```
const filename = "my book";

const path = "/products/" +
  encodeURIComponent(filename);

console.log(path);
```

### **اشتباه 9: استفاده از Decode برای داده نامعتبر بدون مدیریت خطا**

نامناسب:

```
const value = decodeURIComponent("%E0%A4%A");
```

مناسب:

```
try {
  const value = decodeURIComponent("%E0%A4%A");

  console.log(value);
} catch (error) {
  console.error("Invalid encoded value");
}
```

## **14. نکات کلیدی (Key Notes)**

- URL مخفف Uniform Resource Locator است.
    
- URL آدرس دسترسی به یک منبع را مشخص می‌کند.
    
- URL معمولاً شامل Scheme، Domain، Port، Path، Query و Fragment است.
    
- URL Encoding برای نمایش کاراکترهای خاص و غیر ASCII در URL استفاده می‌شود.
    
- روش Percent-Encoding از ساختار `%HH` استفاده می‌کند.
    
- مقدار `HH` نمایش Hexadecimal یک بایت است.
    
- در UTF-8، هر کاراکتر ممکن است به چند بایت تبدیل شود.
    
- فاصله در Percent-Encoding با `%20` نمایش داده می‌شود.
    
- فاصله در Form Encoding معمولاً با `+` نمایش داده می‌شود.
    
- علامت واقعی `+` در Form Encoding با `%2B` نمایش داده می‌شود.
    
- UTF-8 Encoding پیشنهادی برای صفحات HTML5 است.
    
- متن فارسی و Emoji نیز می‌توانند با UTF-8 در URL قرار بگیرند.
    
- `encodeURI()` برای Encode کردن URL کامل استفاده می‌شود.
    
- `encodeURIComponent()` برای Encode کردن یک بخش مستقل از URL مناسب است.
    
- `decodeURI()` و `decodeURIComponent()` عملیات Decode را انجام می‌دهند.
    
- `URLSearchParams` مدیریت Query String را ساده‌تر می‌کند.
    
- URL Encoding با HTML Escaping تفاوت دارد.
    
- URL Encoding روش رمزگذاری امنیتی نیست.
    
- باید از Double Encoding و Decode چندباره غیرضروری جلوگیری کرد.
    
- برای ساخت URLهای پویا، استفاده از APIهای `URL` و `URLSearchParams` توصیه می‌شود.
    

## **15. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|URL|آدرس اینترنتی|
|Uniform Resource Locator|مکان‌یاب یکنواخت منبع|
|URL Encoding|رمزگذاری URL|
|Percent-Encoding|رمزگذاری درصدی|
|URL Decoding|رمزگشایی URL|
|Scheme|نوع پروتکل یا سازوکار دسترسی|
|Domain|دامنه|
|Subdomain|زیردامنه|
|Port|پورت|
|Path|مسیر|
|Filename|نام فایل|
|Query String|رشته پارامترهای درخواست|
|Query Parameter|پارامتر درخواست|
|Fragment|شناسه بخش مشخصی از سند|
|ASCII|استاندارد کاراکترهای پایه|
|UTF-8|روش رمزگذاری Unicode|
|Hexadecimal|مبنای شانزده|
|Percent Sign|علامت درصد|
|Form Encoding|رمزگذاری مخصوص داده‌های فرم|
|`encodeURI()`|تابع Encode کردن URL کامل|
|`decodeURI()`|تابع Decode کردن URL کامل|
|`encodeURIComponent()`|تابع Encode کردن یک بخش URL|
|`decodeURIComponent()`|تابع Decode کردن یک بخش URL|
|URL API|رابط برنامه‌نویسی مدیریت URL|
|URLSearchParams|رابط مدیریت Query String|
|Double Encoding|رمزگذاری دوباره|
|Parameter Injection|تزریق پارامتر|
|HTML Escaping|تبدیل کاراکترها برای استفاده امن در HTML|
|Encryption|رمزگذاری امنیتی|
|Decoding|رمزگشایی|
|`application/x-www-form-urlencoded`|قالب رمزگذاری داده‌های فرم|
|`multipart/form-data`|قالب ارسال چندبخشی داده و فایل|

## **16. تمرین‌ها (Exercises)**

### **سطح مقدماتی**

**تمرین 1: تشخیص اجزای URL**

URL زیر را بررسی کنید و اجزای آن را مشخص کنید:

```
https://www.example.com:443/products/index.html?category=books&id=10#details
```

موارد زیر را پیدا کنید:

- Scheme
    
- Domain
    
- Port
    
- Path
    
- Filename
    
- Query String
    
- Fragment
    

**تمرین 2: تبدیل فاصله**

متن زیر را به فرمت Percent-Encoding تبدیل کنید:

```
Hello World
```

**تمرین 3: تشخیص کاراکترهای Encode شده**

معنی مقادیر زیر را مشخص کنید:

```
%20
%26
%3D
%3F
%2F
%40
```

**تمرین 4: نمایش URL در HTML**

یک لینک HTML ایجاد کنید که کاربر را به صفحه جستجوی زیر هدایت کند:

```
https://example.com/search?q=Hello World
```

**تمرین 5: تفاوت Space و Plus**

تفاوت دو مقدار زیر را توضیح دهید:

```
Hello%20World
```

```
Hello+World
```

### **سطح متوسط**

**تمرین 6: رمزگذاری متن فارسی**

متن زیر را به UTF-8 Percent-Encoding تبدیل کنید:

```
سلام
```

**تمرین 7: رمزگذاری نمادها**

مقادیر زیر را در UTF-8 به Percent-Encoding تبدیل کنید:

```
©
€
😀
```

**تمرین 8: استفاده از encodeURI**

با استفاده از JavaScript، یک URL دارای فاصله را Encode کنید.

**تمرین 9: استفاده از encodeURIComponent**

مقدار زیر را با `encodeURIComponent()` Encode کنید:

```
HTML & CSS
```

**تمرین 10: Decode کردن URL**

با استفاده از JavaScript مقدار زیر را Decode کنید:

```
Hello%20World
```

### **سطح پیشرفته**

**تمرین 11: ساخت Query String**

با استفاده از `URLSearchParams` یک Query String با پارامترهای زیر بسازید:

- `q`: مقدار `HTML & CSS`
    
- `category`: مقدار `tutorial`
    
- `page`: مقدار `2`
    

**تمرین 12: دریافت پارامترها**

URL زیر را در JavaScript پردازش کنید و مقدار پارامترهای `q` و `page` را دریافت کنید:

```
https://example.com/search?q=JavaScript&page=3
```

**تمرین 13: جلوگیری از Parameter Injection**

کاربر مقدار زیر را وارد می‌کند:

```
admin&role=admin
```

یک URL بسازید که کل این مقدار در یک پارامتر به نام `username` قرار بگیرد.

**تمرین 14: جلوگیری از Double Encoding**

با JavaScript نشان دهید چگونه می‌توان از Encode کردن مجدد یک مقدار جلوگیری کرد. توضیح دهید چرا تشخیص وضعیت Encoding اهمیت دارد.

**تمرین 15: Mini URL Builder**

یک برنامه JavaScript طراحی کنید که:

- یک آدرس پایه دریافت کند.
    
- چند پارامتر Query دریافت کند.
    
- مقادیر را به‌درستی Encode کند.
    
- URL نهایی را بسازد.
    
- امکان دریافت و Decode کردن پارامترها را داشته باشد.
    
- در صورت نامعتبر بودن URL، خطای مناسبی نمایش دهد.
    

## **17. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

|Component|Value|
|---|---|
|Scheme|`https`|
|Domain|`www.example.com`|
|Port|`443`|
|Path|`/products/`|
|Filename|`index.html`|
|Query String|`?category=books&id=10`|
|Fragment|`#details`|

### **پاسخ تمرین 2**

```
Hello%20World
```

### **پاسخ تمرین 3**

|Encoded|Character|
|---|---|
|`%20`|Space|
|`%26`|`&`|
|`%3D`|`=`|
|`%3F`|`?`|
|`%2F`|`/`|
|`%40`|`@`|

### **پاسخ تمرین 4**

```
<a href="https://example.com/search?q=Hello%20World">
  Search
</a>
```

### **پاسخ تمرین 5**

- `%20` نمایش استاندارد Percent-Encoding برای فاصله است.
    
- `+` در Form Encoding معمولاً به معنی فاصله است.
    
- در سایر Contextها، `+` می‌تواند یک کاراکتر واقعی باشد.
    

### **پاسخ تمرین 6**

```
%D8%B3%D9%84%D8%A7%D9%85
```

### **پاسخ تمرین 7**

|Character|UTF-8 Percent-Encoding|
|---|---|
|©|`%C2%A9`|
|€|`%E2%82%AC`|
|😀|`%F0%9F%98%80`|

### **پاسخ تمرین 8**

```
const url = "https://example.com/search?q=Hello World";

const encodedURL = encodeURI(url);

console.log(encodedURL);
```

خروجی:

```
https://example.com/search?q=Hello%20World
```

### **پاسخ تمرین 9**

```
const value = "HTML & CSS";

console.log(encodeURIComponent(value));
```

خروجی:

```
HTML%20%26%20CSS
```

### **پاسخ تمرین 10**

```
const value = "Hello%20World";

console.log(decodeURIComponent(value));
```

خروجی:

```
Hello World
```

### **پاسخ تمرین 11**

```
const params = new URLSearchParams();

params.set("q", "HTML & CSS");
params.set("category", "tutorial");
params.set("page", "2");

console.log(params.toString());
```

خروجی:

```
q=HTML+%26+CSS&category=tutorial&page=2
```

### **پاسخ تمرین 12**

```
const url = new URL(
  "https://example.com/search?q=JavaScript&page=3"
);

const query = url.searchParams.get("q");

const page = url.searchParams.get("page");

console.log(query);
console.log(page);
```

خروجی:

```
JavaScript
3
```

### **پاسخ تمرین 13**

```
const username = "admin&role=admin";

const url = new URL("https://example.com/profile");

url.searchParams.set("username", username);

console.log(url.href);
```

خروجی:

```
https://example.com/profile?username=admin%26role%3Dadmin
```

### **پاسخ تمرین 14**

برای جلوگیری از Double Encoding بهتر است وضعیت داده را در ساختار برنامه مشخص نگه داریم و به‌جای تشخیص حدسی، مقادیر خام را ذخیره کنیم.

```
const rawValue = "Hello World";

const encodedValue = encodeURIComponent(rawValue);

console.log(encodedValue);
```

در این روش، مقدار اصلی را نگه می‌داریم و فقط هنگام ساخت URL آن را Encode می‌کنیم.

نباید یک مقدار Encode شده را دوباره به تابع Encoding بدهیم.

### **پاسخ تمرین 15**

نمونه پیاده‌سازی یک URL Builder ساده:

```
function buildURL(baseURL, parameters) {
  try {
    const url = new URL(baseURL);

    for (const [key, value] of Object.entries(parameters)) {
      url.searchParams.set(key, value);
    }

    return url.href;

  } catch (error) {
    return "Invalid URL";
  }
}

function getParameter(urlString, key) {
  try {
    const url = new URL(urlString);

    return url.searchParams.get(key);

  } catch (error) {
    return null;
  }
}

const result = buildURL(
  "https://example.com/search",
  {
    q: "HTML & CSS",
    category: "tutorial",
    page: "2"
  }
);

console.log(result);

console.log(getParameter(result, "q"));
```

خروجی:

```
https://example.com/search?q=HTML+%26+CSS&category=tutorial&page=2

HTML & CSS
```

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. URL چیست؟
    
2. URL مخفف چه عبارتی است؟
    
3. اجزای اصلی URL کدام‌اند؟
    
4. Scheme چه کاربردی دارد؟
    
5. تفاوت HTTP و HTTPS چیست؟
    
6. Port در URL چه مفهومی دارد؟
    
7. Path چه چیزی را مشخص می‌کند؟
    
8. Query String چیست؟
    
9. Fragment چه کاربردی دارد؟
    
10. URL Encoding چیست؟
    
11. چرا به URL Encoding نیاز داریم؟
    
12. Percent-Encoding چیست؟
    
13. ساختار `%HH` به چه معناست؟
    
14. چرا فاصله در URL معمولاً با `%20` نمایش داده می‌شود؟
    
15. تفاوت `%20` و `+` چیست؟
    
16. چرا باید متن فارسی را با UTF-8 Encode کنیم؟
    
17. تفاوت Encoding در UTF-8 و Windows-1252 چیست؟
    
18. تابع `encodeURI()` چه کاربردی دارد؟
    
19. تابع `encodeURIComponent()` چه کاربردی دارد؟
    
20. تفاوت `encodeURI()` و `encodeURIComponent()` چیست؟
    
21. توابع `decodeURI()` و `decodeURIComponent()` چه کاری انجام می‌دهند؟
    
22. `URLSearchParams` چیست؟
    
23. چگونه با JavaScript یک Query Parameter اضافه می‌کنیم؟
    
24. Double Encoding چیست؟
    
25. چرا URL Encoding روش امنیتی برای مخفی کردن اطلاعات نیست؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با ساختار URL و نحوه رمزگذاری کاراکترها در آدرس‌های اینترنتی آشنا شدیم.

مباحث اصلی:

- تعریف URL و اجزای آن.
    
- آشنایی با Scheme، Domain، Port، Path، Query و Fragment.
    
- مفهوم URL Encoding و Percent-Encoding.
    
- تبدیل کاراکترها به فرمت `%HH`.
    
- تفاوت `%20` و `+`.
    
- رمزگذاری متن‌های فارسی و کاراکترهای Unicode.
    
- استفاده از URL Encoding در لینک‌ها، تصاویر و فرم‌ها.
    
- توابع `encodeURI()` و `decodeURI()`.
    
- توابع `encodeURIComponent()` و `decodeURIComponent()`.
    
- مدیریت URL با `URL` و `URLSearchParams`.
    
- تفاوت Encoding در Path، Query و Fragment.
    
- جلوگیری از Parameter Injection و Double Encoding.
    
- تفاوت URL Encoding با HTML Escaping و Encryption.
    

**مهم‌ترین نکته این فصل:** برای ساخت URLهای پویا، داده‌های هر بخش را متناسب با Context آن Encode کنید. برای Query String معمولاً `URLSearchParams` انتخاب مناسبی است و برای یک مقدار مستقل از `encodeURIComponent()` استفاده می‌شود.

---