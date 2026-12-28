# **فصل 17 - HTML Links (لینک‌ها و پیوندها)**

## **1. مقدمه**

یکی از مهم‌ترین قابلیت‌های HTML، امکان ایجاد لینک (Link) یا پیوند است. لینک‌ها به کاربران اجازه می‌دهند با کلیک روی یک متن، تصویر یا عنصر دیگر، به صفحه‌ای دیگر منتقل شوند.

لینک‌ها اساس ارتباط بین صفحات وب هستند. بدون وجود آن‌ها، کاربران نمی‌توانستند به‌راحتی بین صفحات مختلف یک وب‌سایت یا وب‌سایت‌های متفاوت جابه‌جا شوند.

برای ساخت لینک در HTML از تگ `<a>` استفاده می‌کنیم.

**کاربردهای لینک در HTML:**

- انتقال کاربر به صفحه‌ای دیگر در همان وب‌سایت.
    
- انتقال کاربر به یک وب‌سایت خارجی.
    
- باز کردن یک صفحه در تب یا پنجره جدید مرورگر.
    
- ایجاد لینک روی تصاویر.
    
- ایجاد لینک برای ارسال ایمیل.
    
- ایجاد مسیرهای ارتباطی بین بخش‌های مختلف یک وب‌سایت.
    

## **2. تگ Anchor و ساختار لینک**

تگ `<a>` که به آن Anchor Element گفته می‌شود، برای ایجاد پیوند (Hyperlink) استفاده می‌شود.

### **2.1. Syntax**

ساختار اصلی لینک در HTML به شکل زیر است:

```
<a href="URL">Link Text</a>
```

اجزای این ساختار:

|بخش|توضیح|
|---|---|
|`<a>`|تگ آغازین لینک|
|`href`|ویژگی تعیین مقصد لینک|
|`URL`|آدرس مقصد|
|`Link Text`|متنی که کاربر مشاهده می‌کند|
|`</a>`|تگ پایانی لینک|

ویژگی `href` مهم‌ترین ویژگی تگ `<a>` است؛ زیرا مقصدی را مشخص می‌کند که کاربر پس از کلیک روی لینک به آن منتقل می‌شود.

### **2.2. اولین لینک HTML**

```
<a href="https://www.w3schools.com/">
    Visit W3Schools
</a>
```

در این مثال:

- کاربر عبارت `Visit W3Schools` را مشاهده می‌کند.
    
- با کلیک روی آن، مرورگر آدرس مشخص‌شده در `href` را باز می‌کند.
    

### **2.3. لینک بدون متن یا مقصد مناسب**

برای ساخت لینک قابل استفاده، باید متن مشخص و مقصد معتبری در نظر بگیریم.

```
<a href="https://example.com"></a>
```

این لینک متن قابل مشاهده‌ای ندارد و برای کاربران کاربرد مناسبی نخواهد داشت.

نمونه بهتر:

```
<a href="https://example.com">
    Visit Example Website
</a>
```

## **3. رفتار پیش‌فرض لینک‌ها در مرورگر**

مرورگرها به‌صورت پیش‌فرض لینک‌ها را با ظاهر مشخصی نمایش می‌دهند.

|وضعیت|ظاهر پیش‌فرض|
|---|---|
|Unvisited Link|آبی و زیرخط‌دار|
|Visited Link|بنفش و زیرخط‌دار|
|Active Link|قرمز و زیرخط‌دار|

### **3.1. Unvisited Link**

لینکی که کاربر هنوز آن را باز نکرده است.

### **3.2. Visited Link**

لینکی که کاربر قبلاً از طریق مرورگر خود باز کرده است.

### **3.3. Active Link**

لینکی که در لحظه فعال‌سازی، معمولاً هنگام کلیک، در وضعیت Active قرار دارد.

### **3.4. تغییر ظاهر لینک با CSS**

می‌توانیم ظاهر لینک‌ها را با CSS تغییر دهیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Link Styling</title>

    <style>
        a {
            color: blue;
            text-decoration: none;
        }

        a:hover {
            color: red;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        Visit Example
    </a>

</body>
</html>
```

در این مثال:

- `color` رنگ متن لینک را مشخص می‌کند.
    
- `text-decoration: none` خط زیر لینک را حذف می‌کند.
    
- `:hover` زمانی اعمال می‌شود که نشانگر ماوس روی لینک قرار بگیرد.
    

نکته: حالت‌های مختلف لینک مانند `:link`، `:visited`، `:hover` و `:active` در CSS قابل کنترل هستند.

## **4. ویژگی target در لینک‌ها**

به‌صورت پیش‌فرض، وقتی کاربر روی لینک کلیک می‌کند، صفحه مقصد در همان تب یا پنجره فعلی مرورگر باز می‌شود.

با استفاده از ویژگی `target` می‌توانیم محل باز شدن صفحه مقصد را مشخص کنیم.

### **4.1. مقادیر ویژگی target**

|مقدار|توضیح|
|---|---|
|`_self`|باز کردن صفحه در همان تب فعلی|
|`_blank`|باز کردن صفحه در تب یا پنجره جدید|
|`_parent`|باز کردن صفحه در قاب والد (Parent Frame)|
|`_top`|باز کردن صفحه در کل فضای پنجره مرورگر|

### **4.2. target="_self"**

مقدار پیش‌فرض ویژگی `target` برابر `_self` است.

```
<a href="https://example.com" target="_self">
    Open in Same Tab
</a>
```

این لینک مقصد را در همان تب فعلی باز می‌کند.

### **4.3. target="_blank"**

برای باز کردن لینک در تب یا پنجره جدید از `_blank` استفاده می‌کنیم.

```
<a href="https://example.com" target="_blank">
    Open in New Tab
</a>
```

این روش زمانی مفید است که بخواهیم کاربر بتواند صفحه فعلی را باز نگه دارد و مقصد لینک را جداگانه مشاهده کند.

**نکته امنیتی:** برای لینک‌های خارجی که با `_blank` باز می‌شوند، بهتر است از `rel="noopener noreferrer"` استفاده کنیم.

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer"
>
    Open Example
</a>
```

- `noopener` مانع دسترسی صفحه مقصد به پنجره بازکننده از طریق `window.opener` می‌شود.
    
- `noreferrer` اطلاعات ارجاع‌دهنده (Referrer) را برای مقصد ارسال نمی‌کند و در مرورگرهای مدرن، رفتار `noopener` را نیز شامل می‌شود.
    

### **4.4. target="_parent"**

این مقدار در صفحات دارای Frame یا iframe کاربرد دارد.

```
<a href="page.html" target="_parent">
    Open in Parent Frame
</a>
```

صفحه مقصد در قاب والد باز می‌شود. اگر قاب والد وجود نداشته باشد، رفتار آن عملاً مشابه باز شدن در فضای اصلی صفحه خواهد بود.

### **4.5. target="_top"**

این مقدار صفحه مقصد را در کل فضای پنجره مرورگر باز می‌کند و از محدودیت قاب‌های تو در تو خارج می‌شود.

```
<a href="page.html" target="_top">
    Open in Full Window
</a>
```

این مقدار بیشتر در ساختارهای قدیمی Frame و صفحات دارای iframe کاربرد دارد.

## **5. Absolute URL و Relative URL**

هنگام ایجاد لینک، باید آدرس مقصد را مشخص کنیم. آدرس‌ها در HTML می‌توانند به دو شکل اصلی باشند:

- Absolute URL
    
- Relative URL
    

### **5.1. Absolute URL**

آدرس مطلق (Absolute URL) آدرس کامل یک منبع در وب است.

معمولاً شامل موارد زیر است:

- Protocol مانند `https`.
    
- Domain Name مانند `example.com`.
    
- مسیر صفحه یا فایل، در صورت نیاز.
    

مثال:

```
<a href="https://www.w3.org/">
    Visit W3C
</a>

<a href="https://www.google.com/">
    Visit Google
</a>
```

در این مثال‌ها از آدرس کامل وب‌سایت‌ها استفاده شده است.

**ویژگی‌های Absolute URL:**

- معمولاً برای لینک دادن به وب‌سایت‌های خارجی استفاده می‌شود.
    
- مقصد آن مستقل از مسیر فایل HTML فعلی مشخص است.
    
- آدرس کامل منبع را در خود دارد.
    

### **5.2. Relative URL**

آدرس نسبی (Relative URL) آدرسی است که مقصد را نسبت به محل فایل فعلی مشخص می‌کند.

مثال:

```
<a href="about.html">
    About Us
</a>
```

در این مثال فرض می‌کنیم فایل `about.html` در همان پوشه فایل HTML فعلی قرار دارد.

نمونه دیگر:

```
<a href="pages/contact.html">
    Contact Us
</a>
```

در این حالت فایل مقصد داخل پوشه `pages` قرار دارد.

### **5.3. مقایسه Absolute و Relative URL**

|ویژگی|Absolute URL|Relative URL|
|---|---|---|
|آدرس کامل|دارد|ندارد|
|وابسته به مسیر فایل فعلی|خیر|بله|
|کاربرد رایج|لینک خارجی|لینک داخلی|
|نمونه|`https://example.com/about.html`|`about.html`|

### **5.4. مثال عملی با ساختار پوشه‌ها**

فرض کنید ساختار پروژه به شکل زیر باشد:

```
website/
│
├── index.html
│
├── about.html
│
├── contact.html
│
└── pages/
    ├── services.html
    └── products.html
```

اگر فایل `index.html` را باز کنیم، می‌توانیم به صفحات دیگر لینک بدهیم:

```
<a href="about.html">About</a>

<a href="contact.html">Contact</a>

<a href="pages/services.html">Services</a>

<a href="pages/products.html">Products</a>
```

همچنین می‌توانیم از مسیرهای Absolute URL برای لینک دادن به وب‌سایت‌های دیگر استفاده کنیم:

```
<a href="https://www.google.com/">
    Google
</a>
```

### **5.5. استفاده از ../ در مسیر نسبی**

فرض کنید فایل فعلی در پوشه `pages` قرار دارد:

```
website/
│
├── index.html
│
└── pages/
    └── about.html
```

برای رفتن از `about.html` به `index.html` باید یک سطح به عقب برگردیم:

```
<a href="../index.html">
    Home
</a>
```

علامت `../` به معنای رفتن به پوشه والد (Parent Directory) است.

برای مثال:

```
<a href="../../index.html">
    Main Page
</a>
```

در این حالت دو سطح به عقب برمی‌گردیم.

**نکته مهم:** مسیر نسبی بر اساس محل فایل HTML فعلی محاسبه می‌شود، نه بر اساس محل CSS یا محل قرارگیری لینک در ظاهر صفحه.

## **6. استفاده از تصویر به‌عنوان لینک**

تگ `<a>` فقط برای متن نیست. می‌توانیم یک تصویر را نیز داخل آن قرار دهیم تا با کلیک روی تصویر، کاربر به مقصد موردنظر منتقل شود.

### **6.1. Syntax**

```
<a href="URL">
    <img src="image.jpg" alt="Image Description">
</a>
```

در این ساختار:

- `<a>` مقصد لینک را مشخص می‌کند.
    
- `<img>` تصویر را نمایش می‌دهد.
    
- `href` آدرس مقصد را تعیین می‌کند.
    
- `src` مسیر فایل تصویر را مشخص می‌کند.
    
- `alt` متن جایگزین تصویر را تعیین می‌کند.
    

### **6.2. مثال ساده**

```
<a href="https://example.com">
    <img
        src="logo.png"
        alt="Example Website Logo"
        width="150"
    >
</a>
```

با کلیک روی تصویر، کاربر به وب‌سایت `example.com` منتقل می‌شود.

### **6.3. تصویر لینک‌شده با CSS**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Image Link</title>

    <style>
        .logo {
            width: 150px;
            height: auto;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        <img
            class="logo"
            src="logo.png"
            alt="Example Logo"
        >
    </a>

</body>
</html>
```

**نکات مهم:**

- بهتر است برای تصاویر لینک‌شده، مقدار `alt` هدف یا مقصد لینک را برای کاربران صفحه‌خوان نیز روشن کند.
    
- تصویر داخل تگ `<a>` قرار می‌گیرد.
    
- برای کنترل اندازه تصویر می‌توان از CSS استفاده کرد.
    
- برای ایجاد لینک قابل دسترس (Accessible Link)، تصویر باید متن جایگزین مناسبی داشته باشد.
    

## **7. ایجاد لینک برای ارسال ایمیل**

با استفاده از Scheme مخصوص `mailto:` می‌توانیم لینکی ایجاد کنیم که با کلیک روی آن، برنامه ایمیل کاربر باز شود.

### **7.1. Syntax**

```
<a href="mailto:email@example.com">
    Send Email
</a>
```

با کلیک روی لینک، برنامه ایمیل پیش‌فرض کاربر باز می‌شود و آدرس گیرنده در بخش مربوطه قرار می‌گیرد.

### **7.2. مثال**

```
<a href="mailto:contact@example.com">
    Contact Us
</a>
```

### **7.3. تعیین Subject**

می‌توانیم عنوان ایمیل را نیز مشخص کنیم.

```
<a href="mailto:contact@example.com?subject=Website%20Support">
    Send Support Email
</a>
```

در این مثال:

- `mailto:` نوع مقصد را مشخص می‌کند.
    
- `contact@example.com` آدرس گیرنده است.
    
- `?subject=` برای تعیین عنوان ایمیل استفاده می‌شود.
    
- `%20` کد URL برای فاصله است.
    

### **7.4. تعیین Body**

می‌توانیم متن اولیه ایمیل را نیز مشخص کنیم.

```
<a href="mailto:contact@example.com?subject=Support&body=Hello">
    Send Email
</a>
```

در این مثال عنوان ایمیل `Support` و متن اولیه آن `Hello` است.

### **7.5. تعیین چند گیرنده و اطلاعات ایمیل**

```
<a
    href="mailto:contact@example.com?cc=manager@example.com&subject=Support&body=Hello%20Team"
>
    Contact Support
</a>
```

پارامترهای متداول در `mailto:`:

|پارامتر|کاربرد|
|---|---|
|`cc`|تعیین گیرنده رونوشت|
|`bcc`|تعیین گیرنده رونوشت مخفی|
|`subject`|تعیین موضوع ایمیل|
|`body`|تعیین متن اولیه ایمیل|

**نکته:** `mailto:` ایمیل را مستقیماً ارسال نمی‌کند؛ بلکه برنامه ایمیل را باز می‌کند تا کاربر بتواند آن را بررسی و ارسال کند. همچنین کارکرد آن به تنظیمات دستگاه و مرورگر کاربر بستگی دارد.

## **8. استفاده از Button به‌عنوان لینک**

در HTML، تگ `<button>` به‌صورت پیش‌فرض برای انجام عملیات یا ارسال فرم استفاده می‌شود و به‌تنهایی یک لینک نیست.

اگر بخواهیم با کلیک روی دکمه، کاربر به صفحه دیگری منتقل شود، می‌توانیم از JavaScript استفاده کنیم.

### **8.1. مثال با JavaScript**

```
<button onclick="document.location='about.html'">
    About Us
</button>
```

در این مثال:

- `onclick` رویداد کلیک را مشخص می‌کند.
    
- `document.location` آدرس صفحه فعلی را تغییر می‌دهد.
    
- `about.html` مقصد موردنظر است.
    

### **8.2. روش پیشنهادی برای لینک‌های معمولی**

اگر هدف صرفاً انتقال کاربر به صفحه دیگری است، بهتر است از تگ `<a>` استفاده کنیم و آن را با CSS شبیه دکمه طراحی کنیم.

```
<a href="about.html" class="button">
    About Us
</a>
```

```
.button {
    display: inline-block;
    padding: 10px 20px;
    background-color: blue;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}
```

این روش از نظر معنایی مناسب‌تر است؛ زیرا عنصر همچنان یک لینک است و مرورگر و فناوری‌های کمکی می‌توانند ماهیت آن را تشخیص دهند.

**تفاوت اصلی:**

- `<a>` برای Navigation یا جابه‌جایی بین منابع و صفحات استفاده می‌شود.
    
- `<button>` برای انجام یک Action یا عملیات در صفحه استفاده می‌شود.
    

## **9. ویژگی title در لینک‌ها**

ویژگی `title` اطلاعات تکمیلی درباره یک عنصر HTML ارائه می‌دهد.

در لینک‌ها، معمولاً وقتی نشانگر ماوس روی لینک قرار می‌گیرد، مقدار `title` به‌صورت Tooltip نمایش داده می‌شود.

### **9.1. Syntax**

```
<a href="URL" title="Additional Information">
    Link Text
</a>
```

### **9.2. مثال**

```
<a
    href="https://www.w3schools.com/html/"
    title="Go to W3Schools HTML Section"
>
    HTML Tutorial
</a>
```

در این مثال:

- متن قابل مشاهده لینک `HTML Tutorial` است.
    
- مقدار `title` اطلاعات تکمیلی لینک را مشخص می‌کند.
    
- در بسیاری از مرورگرها با قرار دادن نشانگر ماوس روی لینک، Tooltip نمایش داده می‌شود.
    

**نکته مهم:** ویژگی `title` نباید جایگزین متن واضح لینک یا توضیحات قابل دسترس شود؛ زیرا نمایش آن در دستگاه‌های لمسی و برای برخی کاربران صفحه‌خوان قابل اتکا نیست.

## **10. بررسی بیشتر Absolute URL و Relative URL**

در این بخش، چند حالت متداول استفاده از مسیرها را بررسی می‌کنیم.

### **10.1. لینک به یک وب‌سایت خارجی**

```
<a href="https://www.w3schools.com/html/default.asp">
    HTML Tutorial
</a>
```

در این حالت از آدرس کامل استفاده شده است.

### **10.2. لینک به یک فایل در پوشه html**

```
<a href="/html/default.asp">
    HTML Tutorial
</a>
```

علامت `/` در ابتدای مسیر به ریشه وب‌سایت (Website Root) اشاره می‌کند.

### **10.3. لینک به فایلی در همان پوشه**

```
<a href="default.asp">
    HTML Tutorial
</a>
```

در این حالت فایل `default.asp` در همان پوشه فایل فعلی قرار دارد.

### **10.4. تفاوت مسیرهای رایج**

فرض کنید آدرس صفحه فعلی به شکل زیر باشد:

```
https://example.com/pages/about.html
```

|مسیر|مقصد|
|---|---|
|`contact.html`|`https://example.com/pages/contact.html`|
|`../index.html`|`https://example.com/index.html`|
|`/index.html`|`https://example.com/index.html`|
|`https://other.com/page.html`|`https://other.com/page.html`|

توجه کنید که `/` در ابتدای مسیر به ریشه دامنه اشاره می‌کند، درحالی‌که `../` به پوشه والد نسبت به مسیر فعلی برمی‌گردد.

## **11. Common Mistakes (اشتباهات رایج)**

### **11.1. فراموش کردن ویژگی href**

اشتباه:

```
<a>Visit Website</a>
```

در این مثال تگ `<a>` وجود دارد، اما مقصدی برای آن تعیین نشده است.

روش صحیح:

```
<a href="https://example.com">
    Visit Website
</a>
```

### **11.2. اشتباه در مسیر فایل**

فرض کنید ساختار پروژه به این شکل باشد:

```
website/
│
├── index.html
│
└── pages/
    └── about.html
```

اگر در `index.html` بنویسیم:

```
<a href="about.html">About</a>
```

مسیر اشتباه است؛ زیرا فایل `about.html` داخل پوشه `pages` قرار دارد.

روش صحیح:

```
<a href="pages/about.html">About</a>
```

### **11.3. استفاده نادرست از مسیر نسبی**

فرض کنید فایل فعلی در پوشه `pages` باشد و بخواهیم به فایل `index.html` در پوشه اصلی برویم.

اشتباه:

```
<a href="index.html">Home</a>
```

روش صحیح:

```
<a href="../index.html">Home</a>
```

### **11.4. استفاده از متن نامفهوم برای لینک**

اشتباه:

```
<a href="about.html">Click Here</a>
```

عبارت `Click Here` اطلاعاتی درباره مقصد لینک ارائه نمی‌دهد.

روش بهتر:

```
<a href="about.html">Read About Our Company</a>
```

متن لینک باید تا حد امکان مشخص کند که کاربر با کلیک روی آن به چه محتوایی منتقل خواهد شد.

### **11.5. استفاده از Button به‌جای Link**

اگر هدف انتقال کاربر به صفحه دیگری است، استفاده از `<button>` به‌جای `<a>` انتخاب معنایی مناسبی نیست.

روش پیشنهادی:

```
<a href="contact.html">
    Contact Us
</a>
```

### **11.6. استفاده نادرست از target="_blank"**

اشتباه رایج:

```
<a href="https://example.com" target="_blank">
    Open Website
</a>
```

روش بهتر:

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer"
>
    Open Website
</a>
```

### **11.7. فراموش کردن متن جایگزین تصویر لینک‌شده**

اشتباه:

```
<a href="index.html">
    <img src="logo.png">
</a>
```

روش صحیح:

```
<a href="index.html">
    <img src="logo.png" alt="Go to Homepage">
</a>
```

## **12. Key Notes (نکات کلیدی)**

- برای ایجاد لینک از تگ `<a>` استفاده می‌کنیم.
    
- ویژگی `href` مقصد لینک را مشخص می‌کند.
    
- متن بین تگ باز و بسته `<a>` همان متن قابل مشاهده لینک است.
    
- مقدار پیش‌فرض `target` برابر `_self` است.
    
- مقدار `_blank` صفحه مقصد را در تب یا پنجره جدید باز می‌کند.
    
- برای لینک خارجی معمولاً از Absolute URL استفاده می‌کنیم.
    
- برای لینک دادن به فایل‌های داخل پروژه معمولاً از Relative URL استفاده می‌کنیم.
    
- برای لینک کردن تصویر، تگ `<img>` را داخل `<a>` قرار می‌دهیم.
    
- برای ایجاد لینک ایمیل از `mailto:` استفاده می‌کنیم.
    
- ویژگی `title` می‌تواند اطلاعات تکمیلی درباره لینک ارائه دهد.
    
- برای انتقال به صفحه دیگر، `<a>` انتخاب مناسب‌تری از `<button>` است.
    
- برای ساخت لینک قابل دسترس، متن لینک باید مفهوم و مقصد آن را به‌خوبی بیان کند.
    
- مسیر نسبی بر اساس موقعیت فایل HTML فعلی محاسبه می‌شود.
    
- برای لینک‌هایی که با `_blank` باز می‌شوند، استفاده از `rel="noopener noreferrer"` روش مناسبی است.
    

## **13. Beyond the Source (مباحث تکمیلی)**

در این بخش چند مفهوم مهم و کاربردی مرتبط با لینک‌ها را بررسی می‌کنیم.

### **13.1. لینک به یک بخش مشخص از صفحه (Anchor Links)**

گاهی می‌خواهیم به‌جای باز کردن یک صفحه جدید، کاربر را به بخش مشخصی از همان صفحه منتقل کنیم.

برای این کار از ویژگی `id` و علامت `#` استفاده می‌کنیم.

ابتدا به بخش موردنظر یک `id` می‌دهیم:

```
<h2 id="about">About Us</h2>

<p>
    This section contains information about our company.
</p>
```

سپس لینکی برای رفتن به آن بخش ایجاد می‌کنیم:

```
<a href="#about">
    Go to About Section
</a>
```

با کلیک روی لینک، مرورگر به عنصری منتقل می‌شود که مقدار `id` آن `about` است.

**نکته:** مقدار `id` باید در یک صفحه یکتا باشد.

### **13.2. لینک به بخش مشخصی از یک صفحه دیگر**

می‌توانیم با استفاده از ترکیب مسیر صفحه و Fragment Identifier به یک بخش مشخص از صفحه دیگر منتقل شویم.

```
<a href="about.html#team">
    Meet Our Team
</a>
```

در فایل `about.html`:

```
<h2 id="team">Our Team</h2>
```

در این مثال:

- `about.html` صفحه مقصد است.
    
- `#team` بخش مشخص‌شده در آن صفحه است.
    

### **13.3. URL Fragment چیست؟**

Fragment بخشی از URL است که بعد از علامت `#` قرار می‌گیرد.

مثال:

```
https://example.com/about.html#team
```

در این آدرس:

- `https://example.com/about.html` آدرس صفحه است.
    
- `#team` شناسه بخش موردنظر در صفحه است.
    

Fragment معمولاً برای جابه‌جایی درون یک صفحه استفاده می‌شود و به‌طور معمول در درخواست HTTP به‌عنوان بخشی از مسیر منبع ارسال نمی‌شود.

### **13.4. لینک با شماره تلفن (Telephone Links)**

می‌توانیم با استفاده از Scheme به نام `tel:` لینک تماس تلفنی ایجاد کنیم.

```
<a href="tel:+1234567890">
    Call Us
</a>
```

با کلیک روی این لینک، در دستگاه‌هایی که از تماس تلفنی پشتیبانی می‌کنند، برنامه تماس باز می‌شود.

برای مثال در تلفن همراه، ممکن است شماره در صفحه تماس نمایش داده شود.

### **13.5. لینک برای دانلود فایل**

با استفاده از ویژگی `download` می‌توانیم به مرورگر اعلام کنیم که منبع لینک برای دانلود در نظر گرفته شده است.

```
<a href="files/guide.pdf" download>
    Download Guide
</a>
```

همچنین می‌توانیم نام پیشنهادی فایل دانلودشده را مشخص کنیم:

```
<a
    href="files/guide.pdf"
    download="HTML-Guide.pdf"
>
    Download HTML Guide
</a>
```

**نکات مهم:**

- ویژگی `download` تضمین نمی‌کند که در تمام شرایط فایل دانلود شود.
    
- این ویژگی معمولاً برای فایل‌های هم‌مبدأ (Same-Origin) کاربرد دارد.
    
- رفتار آن ممکن است به نوع فایل، تنظیمات مرورگر و پاسخ سرور وابسته باشد.
    

### **13.6. ویژگی rel در لینک‌ها**

ویژگی `rel` نوع ارتباط بین صفحه فعلی و منبع مقصد را مشخص می‌کند.

نمونه:

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer"
>
    Visit Example
</a>
```

مقادیر متداول `rel`:

|مقدار|کاربرد|
|---|---|
|`noopener`|جلوگیری از دسترسی صفحه مقصد به `window.opener`|
|`noreferrer`|جلوگیری از ارسال اطلاعات Referrer|
|`nofollow`|اعلام اینکه موتور جست‌وجو نباید رابطه تأییدشده‌ای با مقصد در نظر بگیرد|
|`external`|نشان دادن اینکه مقصد یک منبع خارجی است|
|`help`|اشاره به منبع راهنما|
|`author`|اشاره به اطلاعات نویسنده|

توجه داشته باشید که برخی مقادیر `rel` برای مرورگرها یا موتورهای جست‌وجو معنای متفاوتی دارند.

### **13.7. لینک‌های قابل دسترس (Accessible Links)**

لینک‌ها باید به شکلی نوشته شوند که تمام کاربران، از جمله افرادی که از صفحه‌خوان (Screen Reader) استفاده می‌کنند، بتوانند مفهوم و مقصد آن‌ها را درک کنند.

نمونه نامناسب:

```
<p>
    To learn HTML, <a href="html.html">click here</a>.
</p>
```

نمونه بهتر:

```
<p>
    Learn more about
    <a href="html.html">HTML fundamentals</a>.
</p>
```

نکات مهم:

- متن لینک باید توصیفی و معنادار باشد.
    
- از تکرار عبارت‌هایی مانند `Click Here` برای لینک‌های مختلف خودداری کنید.
    
- لینک‌ها باید با صفحه‌کلید قابل دسترسی باشند.
    
- وضعیت Focus باید در طراحی CSS قابل مشاهده باشد.
    
- لینک تصویرمحور باید متن جایگزین مناسبی داشته باشد.
    

### **13.8. تفاوت Link و Button**

این دو عنصر ممکن است از نظر ظاهری مشابه باشند، اما کاربرد متفاوتی دارند.

|ویژگی|`<a>`|`<button>`|
|---|---|---|
|هدف اصلی|انتقال به منبع دیگر|اجرای یک عملیات|
|ویژگی اصلی|`href`|`type` یا رویدادهای JavaScript|
|Navigation|بله|به‌صورت پیش‌فرض خیر|
|استفاده در فرم|می‌تواند خارج از فرم یا داخل آن باشد|می‌تواند کنترل فرم باشد|

مثال لینک:

```
<a href="profile.html">
    View Profile
</a>
```

مثال دکمه:

```
<button type="button" onclick="alert('Hello!')">
    Say Hello
</button>
```

قاعده کلی: اگر کاربر باید به مقصد دیگری منتقل شود، از `<a>` استفاده کنید؛ اگر باید عملیاتی انجام شود، از `<button>` استفاده کنید.

### **13.9. لینک‌های خارجی و ویژگی Referrer**

هنگامی که کاربر از یک صفحه به صفحه دیگری منتقل می‌شود، مرورگر ممکن است اطلاعاتی درباره صفحه مبدأ در قالب HTTP Referrer برای مقصد ارسال کند.

برای کنترل این رفتار می‌توانیم از ویژگی `referrerpolicy` استفاده کنیم.

```
<a
    href="https://example.com"
    referrerpolicy="no-referrer"
>
    Visit Example
</a>
```

در این مثال، اطلاعات Referrer برای درخواست مقصد ارسال نمی‌شود.

این ویژگی برای کنترل نحوه انتقال اطلاعات مربوط به صفحه مبدأ کاربرد دارد.

## **14. Glossary (واژه‌نامه)**

|اصطلاح|معنی و توضیح|
|---|---|
|Link|لینک یا پیوند|
|Hyperlink|پیوند قابل کلیک بین منابع|
|Anchor|عنصر HTML برای ایجاد لینک|
|Anchor Element|عنصر `<a>`|
|URL|آدرس منبع در وب|
|Absolute URL|آدرس کامل|
|Relative URL|آدرس نسبی|
|href|ویژگی تعیین مقصد لینک|
|target|ویژگی تعیین محل باز شدن مقصد|
|`_self`|باز شدن در تب فعلی|
|`_blank`|باز شدن در تب یا پنجره جدید|
|`_parent`|باز شدن در قاب والد|
|`_top`|باز شدن در فضای اصلی پنجره|
|Tooltip|راهنمای کوتاهی که معمولاً هنگام قرارگیری ماوس نمایش داده می‌شود|
|mailto|Scheme ایجاد لینک ایمیل|
|tel|Scheme ایجاد لینک تماس|
|Fragment|بخش مشخص‌کننده یک قسمت از URL|
|Anchor Link|لینک به بخش مشخصی از صفحه|
|Parent Directory|پوشه والد|
|Website Root|ریشه وب‌سایت|
|Navigation|جابه‌جایی بین صفحات یا منابع|
|Referrer|اطلاعات مربوط به صفحه مبدأ|
|Accessibility|دسترس‌پذیری برای کاربران مختلف|
|Screen Reader|نرم‌افزار خواندن محتوای صفحه|
|Same-Origin|منابعی با Origin یکسان|
|Download Attribute|ویژگی درخواست دانلود منبع لینک|

## **15. Exercises (تمرین‌ها)**

تمرین‌ها را ابتدا بدون مشاهده پاسخ‌ها انجام دهید.

### **تمرین 1: ساخت لینک ساده**

یک فایل HTML ایجاد کنید و یک لینک به وب‌سایت Google بسازید.

الزامات:

- از تگ `<a>` استفاده کنید.
    
- مقصد لینک Google باشد.
    
- متن لینک `Visit Google` باشد.
    

### **تمرین 2: لینک خارجی در تب جدید**

یک لینک به وب‌سایت GitHub ایجاد کنید.

الزامات:

- لینک در تب جدید باز شود.
    
- از `target="_blank"` استفاده کنید.
    
- نکات امنیتی مربوط به `rel` را رعایت کنید.
    

### **تمرین 3: لینک‌های داخلی**

ساختار زیر را ایجاد کنید:

```
website/
│
├── index.html
│
├── about.html
│
└── contact.html
```

در فایل `index.html` لینک‌هایی به دو صفحه دیگر بسازید.

### **تمرین 4: لینک تصویر**

یک تصویر را به‌عنوان لینک استفاده کنید.

الزامات:

- تصویر داخل تگ `<a>` قرار بگیرد.
    
- مقصد لینک یک وب‌سایت خارجی باشد.
    
- مقدار `alt` مناسب داشته باشد.
    
- اندازه تصویر با CSS کنترل شود.
    

### **تمرین 5: لینک ایمیل**

یک لینک ایمیل برای آدرس فرضی زیر بسازید:

```
support@example.com
```

الزامات:

- Subject برابر `Technical Support` باشد.
    
- Body برابر `Hello Support Team` باشد.
    

### **تمرین 6: لینک به بخش مشخصی از صفحه**

یک صفحه با 3 بخش مختلف بسازید:

- Introduction
    
- About
    
- Contact
    

در ابتدای صفحه لینک‌هایی قرار دهید که کاربر را به هر بخش منتقل کنند.

### **تمرین 7: لینک به صفحه دیگر و بخش مشخص آن**

دو فایل HTML ایجاد کنید.

در فایل اول لینکی بسازید که کاربر را به بخش `team` در فایل دوم منتقل کند.

### **تمرین 8: لینک دانلود**

یک لینک برای دانلود فایل فرضی `guide.pdf` بسازید.

نام پیشنهادی فایل دانلودشده باید `HTML-Guide.pdf` باشد.

### **تمرین 9: لینک تماس**

یک لینک تلفنی با شماره فرضی زیر ایجاد کنید:

```
+1234567890
```

### **تمرین 10: طراحی Navigation**

یک منوی Navigation ساده با 4 لینک بسازید:

- Home
    
- About
    
- Services
    
- Contact
    

الزامات:

- از HTML و CSS استفاده کنید.
    
- لینک‌ها در یک ردیف قرار بگیرند.
    
- زیرخط پیش‌فرض لینک‌ها حذف شود.
    
- هنگام Hover رنگ لینک تغییر کند.
    
- برای لینک فعلی یک کلاس CSS جداگانه در نظر بگیرید.
    

### **تمرین 11: تشخیص مسیر صحیح**

با توجه به ساختار زیر، مسیر صحیح لینک‌ها را مشخص کنید:

```
website/
│
├── index.html
│
├── pages/
│   ├── about.html
│   └── contact.html
│
└── articles/
    └── html.html
```

در فایل `pages/about.html` به موارد زیر لینک بدهید:

- `index.html`
    
- `contact.html`
    
- `html.html`
    

### **تمرین 12: Mini Navigation System**

یک سیستم Navigation برای یک وب‌سایت آموزشی طراحی کنید.

الزامات:

- صفحه اصلی داشته باشد.
    
- صفحه HTML داشته باشد.
    
- صفحه CSS داشته باشد.
    
- صفحه JavaScript داشته باشد.
    
- تمام صفحات به یکدیگر و صفحه اصلی لینک داشته باشند.
    
- از مسیرهای Relative URL استفاده کنید.
    
- یک لینک خارجی به GitHub اضافه کنید.
    
- لینک خارجی در تب جدید باز شود.
    

## **16. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<a href="https://www.google.com/">
    Visit Google
</a>
```

### **پاسخ تمرین 2**

```
<a
    href="https://github.com/"
    target="_blank"
    rel="noopener noreferrer"
>
    Visit GitHub
</a>
```

### **پاسخ تمرین 3**

کد فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>

    <h1>Home Page</h1>

    <a href="about.html">About</a>

    <a href="contact.html">Contact</a>

</body>
</html>
```

### **پاسخ تمرین 4**

```
<a href="https://example.com">
    <img
        src="logo.png"
        alt="Visit Example Website"
        class="logo"
    >
</a>
```

```
.logo {
    width: 150px;
    height: auto;
}
```

### **پاسخ تمرین 5**

```
<a
    href="mailto:support@example.com?subject=Technical%20Support&body=Hello%20Support%20Team"
>
    Contact Support
</a>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Anchor Links</title>
</head>
<body>

    <nav>
        <a href="#introduction">Introduction</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <section>
        <h2 id="introduction">Introduction</h2>
        <p>Welcome to our website.</p>
    </section>

    <section>
        <h2 id="about">About</h2>
        <p>Information about us.</p>
    </section>

    <section>
        <h2 id="contact">Contact</h2>
        <p>Contact information.</p>
    </section>

</body>
</html>
```

### **پاسخ تمرین 7**

فایل `index.html`:

```
<a href="about.html#team">
    Meet Our Team
</a>
```

فایل `about.html`:

```
<h2 id="team">Our Team</h2>

<p>Meet our team members.</p>
```

### **پاسخ تمرین 8**

```
<a href="guide.pdf" download="HTML-Guide.pdf">
    Download HTML Guide
</a>
```

### **پاسخ تمرین 9**

```
<a href="tel:+1234567890">
    Call Us
</a>
```

### **پاسخ تمرین 10**

فایل HTML:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Navigation</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav class="navbar">

        <a href="index.html" class="active">Home</a>

        <a href="about.html">About</a>

        <a href="services.html">Services</a>

        <a href="contact.html">Contact</a>

    </nav>

</body>
</html>
```

فایل CSS:

```
.navbar {
    display: flex;
    gap: 20px;
    padding: 15px;
    background-color: #222;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.navbar a:hover {
    color: orange;
}

.navbar a.active {
    color: yellow;
}
```

### **پاسخ تمرین 11**

فایل فعلی:

```
website/pages/about.html
```

مسیرهای صحیح:

```
<!-- index.html -->
<a href="../index.html">Home</a>

<!-- contact.html -->
<a href="contact.html">Contact</a>

<!-- html.html -->
<a href="../articles/html.html">HTML Article</a>
```

### **پاسخ تمرین 12**

ساختار پروژه:

```
website/
│
├── index.html
│
├── pages/
│   ├── html.html
│   ├── css.html
│   └── javascript.html
│
└── styles/
    └── style.css
```

نمونه فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Learning Website</title>
    <link rel="stylesheet" href="styles/style.css">
</head>
<body>

    <nav>
        <a href="index.html">Home</a>

        <a href="pages/html.html">HTML</a>

        <a href="pages/css.html">CSS</a>

        <a href="pages/javascript.html">JavaScript</a>

        <a
            href="https://github.com/"
            target="_blank"
            rel="noopener noreferrer"
        >
            GitHub
        </a>
    </nav>

    <main>
        <h1>Welcome to Learning Website</h1>
        <p>Choose a topic to start learning.</p>
    </main>

</body>
</html>
```

نمونه Navigation در فایل‌های داخل پوشه `pages`:

```
<nav>
    <a href="../index.html">Home</a>

    <a href="html.html">HTML</a>

    <a href="css.html">CSS</a>

    <a href="javascript.html">JavaScript</a>
</nav>
```

فایل CSS:

```
nav {
    display: flex;
    gap: 20px;
    padding: 15px;
    background-color: #222;
}

nav a {
    color: white;
    text-decoration: none;
}

nav a:hover {
    color: orange;
}
```

## **17. Mini Project (پروژه عملی)**

**عنوان پروژه: Multi-Page Personal Website**

یک وب‌سایت شخصی چندصفحه‌ای طراحی کنید که از لینک‌ها برای ارتباط بین صفحات مختلف استفاده کند.

### **ساختار پیشنهادی**

```
personal-website/
│
├── index.html
│
├── pages/
│   ├── about.html
│   ├── projects.html
│   └── contact.html
│
├── assets/
│   └── images/
│       └── profile.png
│
└── styles/
    └── style.css
```

### **الزامات پروژه**

1. صفحه اصلی شامل معرفی کوتاه باشد.
    
2. یک Navigation مشترک در صفحات ایجاد شود.
    
3. هر صفحه به صفحات دیگر لینک داشته باشد.
    
4. تصویر پروفایل به‌عنوان لینک صفحه اصلی استفاده شود.
    
5. صفحه Projects شامل لینک به پروژه‌های خارجی باشد.
    
6. لینک‌های خارجی در تب جدید باز شوند.
    
7. صفحه Contact شامل لینک ایمیل و تلفن باشد.
    
8. در صفحه اصلی لینک‌هایی برای انتقال به بخش‌های مختلف همان صفحه ایجاد شود.
    
9. از CSS برای طراحی ظاهر لینک‌ها استفاده شود.
    
10. تمام مسیرها به‌درستی و با توجه به ساختار پوشه‌ها تعیین شوند.
    

**هدف پروژه:** تسلط بر تگ `<a>`، ویژگی‌های `href` و `target`، مسیرهای نسبی و مطلق و ساختار Navigation در وب‌سایت‌های چندصفحه‌ای.

## **18. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. تگ `<a>` در HTML چه کاربردی دارد؟
    
2. تفاوت `href` و `src` چیست؟
    
3. ویژگی `target` چه کاری انجام می‌دهد؟
    
4. مقدار پیش‌فرض `target` چیست؟
    
5. تفاوت `_self` و `_blank` چیست؟
    
6. مقادیر `_parent` و `_top` چه کاربردی دارند؟
    
7. تفاوت Absolute URL و Relative URL چیست؟
    
8. در چه شرایطی از Relative URL استفاده می‌کنیم؟
    
9. علامت `../` در مسیر فایل چه مفهومی دارد؟
    
10. تفاوت `/` و `../` در مسیرها چیست؟
    
11. چگونه یک تصویر را به لینک تبدیل می‌کنیم؟
    
12. ویژگی `alt` در تصاویر لینک‌شده چه اهمیتی دارد؟
    
13. Scheme مربوط به ایجاد لینک ایمیل چیست؟
    
14. آیا `mailto:` ایمیل را مستقیماً ارسال می‌کند؟
    
15. چگونه برای یک لینک Subject و Body تعیین می‌کنیم؟
    
16. چگونه یک Button را به صفحه دیگری متصل می‌کنیم؟
    
17. چرا برای Navigation استفاده از `<a>` بهتر از `<button>` است؟
    
18. ویژگی `title` چه کاربردی دارد؟
    
19. چگونه به یک بخش مشخص از همان صفحه لینک می‌دهیم؟
    
20. Fragment Identifier چیست؟
    
21. چگونه به یک بخش از صفحه دیگر لینک می‌دهیم؟
    
22. ویژگی `download` چه کاربردی دارد؟
    
23. تفاوت `rel="noopener"` و `rel="noreferrer"` چیست؟
    
24. چرا متن لینک باید توصیفی و واضح باشد؟
    
25. چگونه یک لینک تلفنی ایجاد می‌کنیم؟
    
26. تفاوت Link و Navigation چیست؟
    
27. آیا لینک می‌تواند شامل عناصر HTML دیگری مانند تصویر باشد؟
    
28. چگونه ظاهر لینک را با CSS تغییر می‌دهیم؟
    

## **19. Summary (جمع‌بندی)**

در این فصل با سیستم لینک‌دهی در HTML آشنا شدیم.

مهم‌ترین مفاهیم:

|مفهوم|کاربرد|
|---|---|
|`<a>`|ایجاد لینک|
|`href`|تعیین مقصد لینک|
|`target`|تعیین محل باز شدن مقصد|
|`_self`|باز شدن در همان تب|
|`_blank`|باز شدن در تب جدید|
|Absolute URL|آدرس کامل منبع|
|Relative URL|آدرس نسبی منبع|
|`<img>` داخل `<a>`|ایجاد لینک تصویری|
|`mailto:`|ایجاد لینک ایمیل|
|`tel:`|ایجاد لینک تماس|
|`title`|ارائه اطلاعات تکمیلی|
|`id` و `#`|لینک به بخش مشخصی از صفحه|
|`download`|درخواست دانلود فایل|
|`rel`|مشخص کردن نوع ارتباط با مقصد|

لینک‌ها یکی از پایه‌های اصلی طراحی وب هستند. تسلط بر آن‌ها برای ساخت وب‌سایت‌های چندصفحه‌ای، Navigation، مستندات آموزشی و ساختاردهی ارتباط بین منابع ضروری است.

---