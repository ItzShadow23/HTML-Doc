# **فصل 47 - HTML Head Element**

## **1. مقدمه**

در HTML هر صفحه وب از بخش‌های مختلفی تشکیل شده است. دو بخش اصلی هر سند HTML عبارت‌اند از:

- `<head>`: بخشی برای نگهداری اطلاعات و تنظیمات مربوط به سند که معمولاً مستقیماً در محتوای قابل مشاهده صفحه نمایش داده نمی‌شوند.
    
- `<body>`: بخشی که محتوای اصلی و قابل مشاهده صفحه، مانند عنوان‌ها، پاراگراف‌ها، تصاویر، لینک‌ها و فرم‌ها در آن قرار می‌گیرند.
    

عنصر `<head>` یکی از بخش‌های مهم ساختار HTML است؛ زیرا اطلاعاتی مانند عنوان صفحه، نوع کاراکترها، توضیحات صفحه، تنظیمات نمایش در موبایل، فایل‌های CSS و فایل‌های JavaScript را مدیریت می‌کند.

در این فصل با ساختار `<head>` و عناصر مهمی که داخل آن قرار می‌گیرند آشنا می‌شویم.

## **2. عنصر HTML Head چیست؟**

عنصر `<head>` یک Container برای نگهداری Metadata یا فراداده‌های سند HTML است.

**Metadata** به معنی «داده درباره داده» است. در HTML، Metadata اطلاعاتی درباره خود سند ارائه می‌دهد؛ برای مثال:

- عنوان صفحه چیست؟
    
- سند از چه نوع Character Encoding استفاده می‌کند؟
    
- توضیحات صفحه چیست؟
    
- نویسنده صفحه چه کسی است؟
    
- صفحه چگونه در دستگاه‌های مختلف نمایش داده شود؟
    
- کدام فایل CSS باید به صفحه متصل شود؟
    
- کدام فایل JavaScript باید اجرا شود؟
    

عنصر `<head>` در ساختار سند HTML، بعد از `<html>` و قبل از `<body>` قرار می‌گیرد.

### **ساختار کلی سند HTML**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>My First Website</title>
</head>

<body>
    <h1>Welcome to My Website</h1>
    <p>This is the main content of the page.</p>
</body>

</html>
```

در این مثال:

- `<!DOCTYPE html>` نوع سند را HTML5 معرفی می‌کند.
    
- `<html>` عنصر ریشه سند است.
    
- `<head>` اطلاعات و تنظیمات سند را نگهداری می‌کند.
    
- `<meta charset="UTF-8">` نوع کدگذاری کاراکترها را مشخص می‌کند.
    
- `<title>` عنوان سند را تعیین می‌کند.
    
- `<body>` محتوای اصلی صفحه را در بر می‌گیرد.
    

**نکته:** محتوای داخل `<head>` معمولاً در قسمت اصلی صفحه نمایش داده نمی‌شود؛ اما تنظیمات آن می‌توانند بر نحوه نمایش، عملکرد، دسترس‌پذیری و شناسایی صفحه توسط موتورهای جستجو تأثیر بگذارند.

## **3. عناصر مهم داخل Head**

عناصر اصلی و رایج داخل `<head>` عبارت‌اند از:

|Element|کاربرد|
|---|---|
|`<title>`|تعیین عنوان صفحه|
|`<meta>`|تعریف Metadata|
|`<style>`|نوشتن CSS داخلی|
|`<link>`|اتصال منابع خارجی مانند فایل CSS|
|`<script>`|تعریف یا اتصال JavaScript|
|`<base>`|تعیین آدرس پایه برای URLهای نسبی|

در ادامه هرکدام را به‌صورت جداگانه بررسی می‌کنیم.

## **4. عنصر Title**

عنصر `<title>` عنوان سند HTML را مشخص می‌کند.

این عنوان معمولاً در بخش‌های زیر نمایش داده می‌شود:

- عنوان تب مرورگر (Browser Tab)
    
- نوار عنوان مرورگر (Browser Title Bar)
    
- عنوان صفحه هنگام اضافه‌شدن به Favorites یا Bookmarks
    
- عنوان پیشنهادی صفحه در نتایج موتورهای جستجو (Search Results)
    

### **Syntax**

```
<title>Page Title</title>
```

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>HTML Tutorial</title>
</head>

<body>
    <h1>Learn HTML</h1>
    <p>Welcome to the HTML tutorial.</p>
</body>

</html>
```

در این مثال، عبارت `HTML Tutorial` عنوان سند است و در تب مرورگر نمایش داده می‌شود.

### **قوانین و نکات Title**

- هر سند HTML باید یک عنصر `<title>` داشته باشد.
    
- داخل `<title>` باید متن قرار بگیرد، نه عناصر HTML دیگر.
    
- عنوان باید دقیق، مرتبط و قابل فهم باشد.
    
- بهتر است عنوان هر صفحه با صفحات دیگر سایت متفاوت و متناسب با محتوای همان صفحه باشد.
    
- عنوان صفحه یکی از اطلاعات مهم برای SEO است.
    

### **Example نامناسب**

```
<title>Page</title>
```

این عنوان اطلاعات مفیدی درباره محتوای صفحه ارائه نمی‌دهد.

### **Example مناسب**

```
<title>HTML Tables Tutorial - Complete Guide</title>
```

این عنوان موضوع صفحه را به شکل واضح‌تری مشخص می‌کند.

**نکته SEO:** عنوان مناسب می‌تواند به موتورهای جستجو و کاربران کمک کند موضوع صفحه را بهتر تشخیص دهند؛ اما به‌تنهایی تضمین‌کننده رتبه بالاتر در نتایج جستجو نیست.

## **5. عنصر Style**

عنصر `<style>` برای نوشتن CSS داخلی (Internal CSS) در سند HTML استفاده می‌شود.

با استفاده از این عنصر می‌توان ظاهر عناصر صفحه را بدون ساخت فایل CSS جداگانه تنظیم کرد.

### **Syntax**

```
<style>
    CSS Rules
</style>
```

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Internal CSS Example</title>

    <style>
        body {
            background-color: powderblue;
        }

        h1 {
            color: red;
        }

        p {
            color: blue;
        }
    </style>
</head>

<body>
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
</body>

</html>
```

در این مثال:

- رنگ پس‌زمینه صفحه آبی روشن است.
    
- رنگ عنوان قرمز است.
    
- رنگ پاراگراف آبی است.
    

### **تفاوت Internal CSS و External CSS**

**Internal CSS** درون عنصر `<style>` و در همان فایل HTML نوشته می‌شود.

**External CSS** در یک فایل جداگانه با پسوند `.css` قرار می‌گیرد و با عنصر `<link>` به HTML متصل می‌شود.

Internal CSS:

```
<head>
    <style>
        h1 {
            color: red;
        }
    </style>
</head>
```

External CSS:

```
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

### **چه زمانی از Style استفاده کنیم؟**

- زمانی که استایل‌ها فقط برای یک صفحه مورد نیاز هستند.
    
- برای نمونه‌های آموزشی و آزمایشی.
    
- برای صفحات کوچک و مستقل.
    

برای پروژه‌های بزرگ‌تر معمولاً External CSS انتخاب مناسب‌تری است؛ زیرا مدیریت و استفاده مجدد از استایل‌ها را آسان‌تر می‌کند.

## **6. عنصر Link**

عنصر `<link>` رابطه بین سند فعلی و یک منبع خارجی (External Resource) را مشخص می‌کند.

رایج‌ترین کاربرد آن اتصال فایل CSS به صفحه HTML است.

### **Syntax**

```
<link rel="relationship" href="file-path">
```

دو Attribute مهم آن عبارت‌اند از:

- `rel`: نوع رابطه بین سند فعلی و منبع خارجی را مشخص می‌کند.
    
- `href`: آدرس منبع خارجی را تعیین می‌کند.
    

### **اتصال فایل CSS**

فرض کنید ساختار پروژه به شکل زیر باشد:

```
project/
│
├── index.html
│
└── css/
    └── style.css
```

برای اتصال فایل CSS به HTML:

```
<head>
    <link rel="stylesheet" href="css/style.css">
</head>
```

محتوای فایل `style.css`:

```
body {
    background-color: lightgray;
}

h1 {
    color: darkblue;
}
```

مرورگر با مشاهده عنصر `<link>`، فایل CSS را دریافت می‌کند و قوانین آن را روی سند اعمال می‌کند.

### **اتصال چند فایل CSS**

می‌توان چند فایل CSS را به یک صفحه متصل کرد:

```
<head>
    <link rel="stylesheet" href="css/reset.css">
    <link rel="stylesheet" href="css/main.css">
    <link rel="stylesheet" href="css/responsive.css">
</head>
```

ترتیب اتصال فایل‌ها می‌تواند بر نتیجه نهایی Cascade در CSS تأثیر بگذارد.

### **کاربردهای دیگر Link**

عنصر `<link>` فقط برای اتصال CSS نیست. با مقادیر متفاوت `rel` می‌توان رابطه‌های دیگری را نیز تعریف کرد.

مثلاً:

```
<link rel="icon" href="favicon.ico">
```

این کد یک Favicon برای صفحه مشخص می‌کند.

یا:

```
<link rel="preconnect" href="https://fonts.googleapis.com">
```

این دستور به مرورگر اعلام می‌کند که احتمالاً به منبع مشخص‌شده نیاز خواهد داشت و می‌تواند اتصال اولیه را زودتر برقرار کند.

**نکته:** عنصر `<link>` معمولاً داخل `<head>` قرار می‌گیرد و یک Void Element است؛ یعنی تگ بسته ندارد.

## **7. عنصر Meta**

عنصر `<meta>` برای تعریف Metadata سند HTML استفاده می‌شود.

اطلاعاتی که با این عنصر تعریف می‌شوند معمولاً در محتوای قابل مشاهده صفحه نمایش داده نمی‌شوند؛ اما مرورگرها، موتورهای جستجو و سرویس‌های دیگر می‌توانند از آن‌ها استفاده کنند.

کاربردهای مهم `<meta>` عبارت‌اند از:

- تعیین Character Encoding
    
- تعریف توضیحات صفحه
    
- معرفی نویسنده صفحه
    
- تنظیم Viewport
    
- تعریف برخی اطلاعات و دستورالعمل‌های مرتبط با صفحه
    

### **7.1. تعیین Character Set**

با استفاده از Attribute به نام `charset` می‌توان نوع کدگذاری کاراکترهای سند را مشخص کرد.

```
<meta charset="UTF-8">
```

**UTF-8** یک Character Encoding است که از طیف گسترده‌ای از کاراکترها و زبان‌ها پشتیبانی می‌کند.

برای مثال، با استفاده از UTF-8 می‌توان متن‌های فارسی، انگلیسی و بسیاری از زبان‌های دیگر را در یک سند HTML نمایش داد.

```
<head>
    <meta charset="UTF-8">
    <title>Persian Website</title>
</head>
```

**نکات مهم:**

- بهتر است تعریف `charset` در ابتدای بخش `<head>` قرار بگیرد.
    
- در صفحات HTML مدرن معمولاً از UTF-8 استفاده می‌شود.
    
- استفاده از Encoding نامناسب می‌تواند باعث نمایش نادرست حروف و کاراکترها شود.
    

### **7.2. تعریف Description**

با استفاده از `name="description"` می‌توان توضیح مختصری درباره محتوای صفحه تعریف کرد.

```
<meta name="description" content="Learn HTML, CSS, and JavaScript with practical examples.">
```

در این مثال:

- `name="description"` مشخص می‌کند که Metadata مربوط به توضیحات صفحه است.
    
- `content` متن توضیحات را نگهداری می‌کند.
    

این توضیحات ممکن است توسط موتورهای جستجو برای نمایش خلاصه صفحه در نتایج جستجو استفاده شوند.

### **7.3. تعریف Author**

با استفاده از `name="author"` می‌توان نویسنده یا تولیدکننده محتوای صفحه را مشخص کرد.

```
<meta name="author" content="John Doe">
```

این اطلاعات معمولاً برای کاربران در محتوای صفحه نمایش داده نمی‌شوند؛ بلکه بخشی از Metadata سند هستند.

### **7.4. تنظیم Viewport**

Viewport به ناحیه قابل مشاهده صفحه وب در مرورگر گفته می‌شود.

اندازه Viewport در دستگاه‌های مختلف یکسان نیست؛ برای مثال:

- در موبایل معمولاً عرض Viewport کوچک‌تر است.
    
- در تبلت فضای بیشتری در اختیار صفحه قرار دارد.
    
- در دسکتاپ معمولاً عرض Viewport بزرگ‌تر است.
    

برای تنظیم Viewport از کد زیر استفاده می‌کنیم:

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

این کد یکی از مهم‌ترین Metadataها برای طراحی صفحات Responsive است.

در ادامه اجزای آن را بررسی می‌کنیم.

`name="viewport"`

مشخص می‌کند که این Metadata مربوط به تنظیمات Viewport است.

`width=device-width`

عرض Layout Viewport را با عرض دستگاه هماهنگ می‌کند.

`initial-scale=1.0`

میزان Zoom اولیه صفحه هنگام بارگذاری را روی مقدار 1 قرار می‌دهد.

### **مثال مقایسه‌ای**

بدون Viewport:

```
<head>
    <title>Without Viewport</title>
</head>
```

با Viewport:

```
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>With Viewport</title>
</head>
```

در دستگاه‌های موبایل، نبود تنظیم Viewport می‌تواند باعث شود مرورگر صفحه را با یک عرض مجازی بزرگ‌تر نمایش دهد و سپس آن را کوچک کند. در نتیجه متن‌ها و عناصر ممکن است بسیار کوچک دیده شوند.

**نکته:** وجود Viewport به‌تنهایی یک صفحه را Responsive نمی‌کند؛ برای طراحی Responsive باید از CSS مناسب، Media Queries، Flexbox، Grid و سایر تکنیک‌های طراحی واکنش‌گرا نیز استفاده کرد.

### **7.5. سایر Metaهای کاربردی**

علاوه بر موارد بالا، Metadataهای دیگری نیز وجود دارند.

**تعیین Theme Color:**

```
<meta name="theme-color" content="#ffffff">
```

این Metadata در مرورگرهای پشتیبانی‌کننده می‌تواند رنگ پیشنهادی رابط مرورگر برای صفحه را مشخص کند.

**تعیین Robots:**

```
<meta name="robots" content="index, follow">
```

این دستورالعمل به خزنده‌های موتور جستجو اعلام می‌کند که صفحه می‌تواند Index شود و لینک‌های آن دنبال شوند؛ البته رفتار نهایی به موتور جستجو و شرایط صفحه وابسته است.

**تعیین زبان یا اطلاعات دیگر:**

برای تعیین زبان اصلی سند بهتر است از Attribute زبان در عنصر `<html>` استفاده شود، نه یک Meta دلخواه:

```
<html lang="fa">
```

## **8. تنظیم Viewport و Responsive Design**

از آنجا که تنظیم Viewport اهمیت زیادی دارد، بهتر است آن را دقیق‌تر بررسی کنیم.

### **Viewport چیست؟**

Viewport محدوده‌ای از صفحه وب است که کاربر در پنجره مرورگر خود مشاهده می‌کند.

در طراحی وب باید توجه کنیم که یک صفحه ممکن است در اندازه‌های مختلف نمایش داده شود.

برای مثال، یک صفحه با عرض ثابت 1200px ممکن است در یک نمایشگر دسکتاپ مناسب باشد؛ اما در موبایلی با عرض کمتر، باعث ایجاد اسکرول افقی شود.

### **ساختار استاندارد Viewport**

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### **Example کامل Responsive**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Page</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 1000px;
            margin: auto;
        }

        img {
            max-width: 100%;
            height: auto;
        }
    </style>
</head>

<body>
    <div class="container">
        <h1>Responsive Website</h1>
        <p>This page adapts to different screen sizes.</p>
    </div>
</body>

</html>
```

در این مثال:

- Viewport با عرض دستگاه هماهنگ می‌شود.
    
- Container حداکثر عرض مشخصی دارد.
    
- تصویر از عرض Container خارج نمی‌شود.
    

### **نکته درباره Maximum Scale و User Scaling**

در گذشته گاهی از تنظیماتی مانند `maximum-scale=1` یا `user-scalable=no` برای محدودکردن Zoom استفاده می‌شد.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
```

استفاده از چنین محدودیت‌هایی معمولاً توصیه نمی‌شود؛ زیرا ممکن است توانایی کاربران، به‌ویژه افراد کم‌بینا، برای بزرگ‌نمایی محتوا را کاهش دهد.

## **9. عنصر Script**

عنصر `<script>` برای تعریف یا اتصال کدهای JavaScript در سند HTML استفاده می‌شود.

JavaScript می‌تواند برای موارد زیر به کار رود:

- ایجاد تعامل با کاربر
    
- تغییر محتوای HTML
    
- تغییر Style عناصر
    
- مدیریت رویدادها (Events)
    
- اعتبارسنجی فرم‌ها
    
- دریافت و ارسال اطلاعات
    
- ایجاد رفتارهای پویا در صفحه
    

### **9.1. JavaScript داخلی**

می‌توان کد JavaScript را مستقیماً داخل عنصر `<script>` نوشت.

```
<script>
    function showMessage() {
        alert("Hello JavaScript!");
    }
</script>
```

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>JavaScript Example</title>

    <script>
        function changeText() {
            document.getElementById("demo").textContent = "Hello JavaScript!";
        }
    </script>
</head>

<body>
    <h1>JavaScript in HTML</h1>

    <p id="demo">Original Text</p>

    <button onclick="changeText()">Change Text</button>
</body>

</html>
```

در این مثال:

- تابع `changeText()` تعریف شده است.
    
- با کلیک روی دکمه، تابع اجرا می‌شود.
    
- عنصر دارای `id="demo"` انتخاب می‌شود.
    
- متن آن تغییر می‌کند.
    

### **9.2. JavaScript خارجی**

به‌جای نوشتن کد JavaScript داخل HTML می‌توان آن را در یک فایل جداگانه قرار داد.

فرض کنید ساختار پروژه به شکل زیر باشد:

```
project/
│
├── index.html
│
└── js/
    └── script.js
```

محتوای فایل `script.js`:

```
function showMessage() {
    alert("Hello from external JavaScript!");
}
```

اتصال فایل به HTML:

```
<head>
    <script src="js/script.js" defer></script>
</head>
```

در این مثال:

- `src` مسیر فایل JavaScript را مشخص می‌کند.
    
- `defer` اجرای اسکریپت را تا زمان پردازش HTML به تعویق می‌اندازد.
    

### **9.3. ویژگی‌های مهم Script**

|Attribute|کاربرد|
|---|---|
|`src`|تعیین مسیر فایل JavaScript|
|`defer`|اجرای اسکریپت پس از پردازش HTML و پیش از رویداد DOMContentLoaded|
|`async`|دریافت فایل به‌صورت غیرهم‌زمان و اجرا پس از آماده‌شدن آن|
|`type`|تعیین نوع اسکریپت، مانند `module`|
|`integrity`|بررسی یکپارچگی فایل خارجی با SRI|
|`crossorigin`|تعیین نحوه درخواست Cross-Origin|
|`referrerpolicy`|کنترل اطلاعات Referrer هنگام دریافت منبع|

### **تفاوت Defer و Async**

هر دو Attribute برای بارگذاری اسکریپت خارجی مفید هستند؛ اما رفتار یکسانی ندارند.

**Defer:**

```
<script src="script.js" defer></script>
```

- دریافت فایل در کنار پردازش HTML انجام می‌شود.
    
- اجرای فایل پس از کامل‌شدن پردازش HTML صورت می‌گیرد.
    
- ترتیب اجرای اسکریپت‌های دارای `defer` حفظ می‌شود.
    
- برای اسکریپت‌هایی که به ساختار HTML وابسته هستند مناسب است.
    

**Async:**

```
<script src="analytics.js" async></script>
```

- دریافت فایل در کنار پردازش HTML انجام می‌شود.
    
- به‌محض آماده‌شدن فایل، اجرای آن آغاز می‌شود.
    
- ترتیب اجرای چند اسکریپت `async` تضمین نمی‌شود.
    
- برای اسکریپت‌های مستقل که وابستگی ترتیبی ندارند مناسب است.
    

### **نکته مهم**

ویژگی‌های `defer` و `async` در حالت معمول برای Scriptهای خارجی استفاده می‌شوند. همچنین برای Scriptهای `type="module"` رفتار پیش‌فرض Deferred وجود دارد.

## **10. عنصر Base**

عنصر `<base>` برای تعیین URL پایه (Base URL) و یا Target پیش‌فرض لینک‌ها در یک سند HTML استفاده می‌شود.

این عنصر بر نحوه تفسیر URLهای نسبی در صفحه تأثیر می‌گذارد.

### **Syntax**

```
<base href="base-url" target="default-target">
```

دو Attribute مهم آن:

- `href`: آدرس پایه را تعیین می‌کند.
    
- `target`: مقصد پیش‌فرض لینک‌ها و فرم‌هایی را مشخص می‌کند که Target جداگانه‌ای برای آن‌ها تعریف نشده است.
    

### **10.1. استفاده از Href**

فرض کنید کد زیر را داشته باشیم:

```
<head>
    <base href="https://example.com/">
</head>

<body>
    <a href="about.html">About Us</a>
</body>
```

در این مثال، لینک `about.html` به شکل زیر تفسیر می‌شود:

```
https://example.com/about.html
```

زیرا آدرس نسبی با Base URL ترکیب می‌شود.

### **10.2. استفاده از Target**

با استفاده از `target="_blank"` می‌توان مقصد پیش‌فرض لینک‌ها را تب جدید قرار داد.

```
<head>
    <base target="_blank">
</head>

<body>
    <a href="https://example.com">Visit Website</a>
</body>
```

در این مثال، لینک‌هایی که Target جداگانه‌ای ندارند، در یک Context جدید باز می‌شوند.

### **10.3. استفاده هم‌زمان از Href و Target**

```
<head>
    <base href="https://example.com/" target="_blank">
</head>

<body>
    <a href="about.html">About Us</a>
    <a href="contact.html">Contact Us</a>
</body>
```

در این مثال:

- URL پایه برابر با `https://example.com/` است.
    
- هر دو لینک به URL پایه وابسته هستند.
    
- لینک‌ها به‌صورت پیش‌فرض در Context جدید باز می‌شوند.
    

### **قوانین Base**

- در هر سند HTML فقط یک عنصر `<base>` مجاز است.
    
- عنصر `<base>` باید داخل `<head>` قرار بگیرد.
    
- حداقل یکی از Attributeهای `href` یا `target` باید تعریف شود.
    
- عنصر `<base>` روی URLهای نسبی سند تأثیر می‌گذارد.
    
- بهتر است در صورت استفاده، عنصر `<base>` قبل از عناصری قرار بگیرد که URLهای نسبی دارند.
    

### **نکته امنیتی**

هنگام استفاده از `target="_blank"` بهتر است در لینک‌های خارجی نیز به موضوع امنیت توجه کنید.

برای لینک‌هایی که مستقیماً `target="_blank"` دارند می‌توان از `rel="noopener"` استفاده کرد:

```
<a href="https://example.com" target="_blank" rel="noopener">
    Visit Website
</a>
```

این کار از دسترسی صفحه بازشده به `window.opener` جلوگیری می‌کند.

## **11. ساختار کامل و استاندارد Head**

اکنون که عناصر اصلی `<head>` را شناختیم، می‌توانیم یک ساختار کامل‌تر برای آن ایجاد کنیم.

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="A complete HTML learning website.">

    <meta name="author" content="Web Developer">

    <meta name="theme-color" content="#ffffff">

    <title>HTML Learning Website</title>

    <link rel="icon" href="favicon.ico">

    <link rel="stylesheet" href="css/style.css">

    <style>
        body {
            font-family: Arial, sans-serif;
        }
    </style>

    <script src="js/script.js" defer></script>
</head>

<body>
    <h1>Welcome to HTML Learning</h1>

    <p>Learn HTML step by step.</p>
</body>

</html>
```

در این مثال، عناصر `<head>` وظایف متفاوتی دارند:

|Element|وظیفه|
|---|---|
|`charset`|تعیین Character Encoding|
|`viewport`|تنظیم Layout Viewport|
|`description`|تعریف توضیحات صفحه|
|`author`|معرفی نویسنده|
|`theme-color`|پیشنهاد رنگ رابط مرورگر|
|`title`|تعیین عنوان صفحه|
|`link rel="icon"`|تعیین Favicon|
|`link rel="stylesheet"`|اتصال CSS خارجی|
|`style`|تعریف CSS داخلی|
|`script`|اتصال JavaScript خارجی|

**نکته:** ترتیب بالا یک نمونه خوانا و متداول است، نه یک ترتیب اجباری برای تمام عناصر. با این حال، قرار دادن `charset` در ابتدای Head و تنظیم Viewport در صفحات Responsive از توصیه‌های مهم است.

## **12. اشتباهات رایج (Common Mistakes)**

### **12.1. قرار دادن عناصر Head داخل Body**

اشتباه:

```
<body>
    <title>My Website</title>
    <meta charset="UTF-8">
</body>
```

درست:

```
<head>
    <title>My Website</title>
    <meta charset="UTF-8">
</head>
```

عناصر Metadata باید در محل مناسب خود، یعنی `<head>`، قرار بگیرند.

### **12.2. فراموش کردن Viewport**

اشتباه:

```
<head>
    <title>My Website</title>
</head>
```

بهتر:

```
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
</head>
```

### **12.3. استفاده از چند Title**

اشتباه:

```
<head>
    <title>Home</title>
    <title>About</title>
</head>
```

هر سند HTML باید یک عنوان مشخص و معنادار داشته باشد.

### **12.4. استفاده از چند Base**

اشتباه:

```
<head>
    <base href="https://example.com/">
    <base target="_blank">
</head>
```

در یک سند فقط یک عنصر `<base>` مجاز است.

درست:

```
<head>
    <base href="https://example.com/" target="_blank">
</head>
```

### **12.5. اشتباه در مسیر فایل‌های CSS و JavaScript**

اشتباه:

```
<link rel="stylesheet" href="style.css">
```

درحالی‌که فایل در پوشه `css` قرار دارد.

درست:

```
<link rel="stylesheet" href="css/style.css">
```

### **12.6. اشتباه در استفاده از Defer و Async**

اگر چند فایل JavaScript به ترتیب مشخصی وابسته باشند، استفاده از `async` ممکن است باعث اجرای آن‌ها در ترتیب غیرمنتظره شود.

برای اسکریپت‌های وابسته به ترتیب، معمولاً `defer` انتخاب مناسب‌تری است.

### **12.7. نوشتن HTML داخل Title**

اشتباه:

```
<title>
    <strong>My Website</strong>
</title>
```

درست:

```
<title>My Website</title>
```

محتوای عنصر `<title>` باید متن ساده باشد.

### **12.8. استفاده نادرست از Base**

وجود عنصر `<base>` می‌تواند مسیر تمام URLهای نسبی صفحه را تغییر دهد. اگر آدرس پایه به‌درستی انتخاب نشود، ممکن است تصاویر، لینک‌ها و فایل‌های CSS و JavaScript به مسیر اشتباه اشاره کنند.

## **13. نکات کلیدی (Key Notes)**

- عنصر `<head>` محل نگهداری Metadata سند HTML است.
    
- عنصر `<head>` بین `<html>` و `<body>` قرار می‌گیرد.
    
- محتوای Head معمولاً مستقیماً در بدنه صفحه نمایش داده نمی‌شود.
    
- عنصر `<title>` عنوان سند را تعیین می‌کند و برای هر صفحه ضروری است.
    
- عنصر `<style>` برای تعریف Internal CSS استفاده می‌شود.
    
- عنصر `<link>` برای اتصال منابع خارجی مانند CSS و Favicon کاربرد دارد.
    
- عنصر `<meta>` اطلاعاتی مانند Character Encoding، Description و Viewport را تعریف می‌کند.
    
- استفاده از UTF-8 برای صفحات چندزبانه توصیه می‌شود.
    
- تنظیم Viewport برای نمایش صحیح صفحات در دستگاه‌های مختلف اهمیت دارد.
    
- عنصر `<script>` برای تعریف یا اتصال JavaScript استفاده می‌شود.
    
- `defer` و `async` رفتارهای متفاوتی در اجرای اسکریپت‌ها دارند.
    
- عنصر `<base>` آدرس پایه یا Target پیش‌فرض را مشخص می‌کند.
    
- در هر سند HTML فقط یک عنصر `<base>` مجاز است.
    
- استفاده از External CSS و JavaScript در پروژه‌های بزرگ به نگهداری بهتر کد کمک می‌کند.
    

## **14. مباحث تکمیلی (Beyond the Source)**

در این بخش چند مفهوم مرتبط و کاربردی را بررسی می‌کنیم که دانستن آن‌ها برای ساخت صفحات حرفه‌ای مفید است.

### **14.1. Open Graph Metadata**

Open Graph مجموعه‌ای از Metadataهاست که به سرویس‌های مختلف کمک می‌کند هنگام اشتراک‌گذاری یک صفحه، اطلاعاتی مانند عنوان، توضیحات و تصویر آن را نمایش دهند.

مثال:

```
<meta property="og:title" content="HTML Learning Website">
<meta property="og:description" content="Learn HTML from beginner to advanced.">
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.com/">
<meta property="og:image" content="https://example.com/images/preview.jpg">
```

کاربرد Attributeها:

|Property|کاربرد|
|---|---|
|`og:title`|عنوان صفحه|
|`og:description`|توضیحات صفحه|
|`og:type`|نوع محتوا|
|`og:url`|آدرس اصلی صفحه|
|`og:image`|تصویر پیش‌نمایش|

این اطلاعات به‌ویژه برای نمایش Preview هنگام اشتراک‌گذاری لینک در شبکه‌های اجتماعی کاربرد دارند.

### **14.2. Twitter Card Metadata**

برخی سرویس‌ها از Metadataهای مخصوص خود برای نمایش پیش‌نمایش لینک استفاده می‌کنند.

نمونه:

```
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="HTML Learning Website">
<meta name="twitter:description" content="Learn HTML step by step.">
<meta name="twitter:image" content="https://example.com/images/preview.jpg">
```

این Metadataها برای تعریف شکل پیش‌نمایش محتوا در سرویس‌های پشتیبانی‌کننده کاربرد دارند.

### **14.3. Canonical URL**

Canonical URL برای معرفی نسخه اصلی یک صفحه به موتورهای جستجو استفاده می‌شود.

```
<link rel="canonical" href="https://example.com/html-tutorial">
```

فرض کنید یک محتوا از چند URL مختلف قابل دسترسی باشد. با Canonical می‌توان نسخه ترجیحی آن را معرفی کرد.

این موضوع در مدیریت محتوای تکراری (Duplicate Content) اهمیت دارد.

**نکته:** Canonical یک راهنمایی برای موتور جستجو است و تضمین نمی‌کند که موتور جستجو حتماً همان URL را انتخاب کند.

### **14.4. Preload**

با استفاده از `rel="preload"` می‌توان به مرورگر اعلام کرد که یک منبع مهم احتمالاً به‌زودی مورد نیاز خواهد بود.

```
<link
    rel="preload"
    href="fonts/main-font.woff2"
    as="font"
    type="font/woff2"
    crossorigin
>
```

در این مثال، مرورگر برای دریافت یک فایل فونت مهم زودتر اقدام می‌کند.

Preload باید با دقت استفاده شود؛ زیرا دریافت زودهنگام منابع غیرضروری می‌تواند منابع شبکه را اشغال کند.

### **14.5. Preconnect**

با استفاده از `rel="preconnect"` می‌توان به مرورگر اعلام کرد که احتمالاً به یک Origin خارجی نیاز خواهد داشت.

```
<link rel="preconnect" href="https://fonts.googleapis.com">
```

این دستور می‌تواند بخشی از فرایند برقراری اتصال را زودتر انجام دهد.

### **14.6. تفاوت Preload و Preconnect**

|ویژگی|Preload|Preconnect|
|---|---|---|
|هدف|دریافت زودهنگام یک منبع|آماده‌سازی اتصال به یک Origin|
|محدوده|یک منبع مشخص|یک Origin|
|کاربرد|فونت، تصویر یا فایل مهم|سرویس خارجی و CDN|
|مثال|`rel="preload"`|`rel="preconnect"`|

### **14.7. Security Metadata و Content Security Policy**

Content Security Policy یا CSP یک مکانیزم امنیتی برای کنترل منابعی است که مرورگر اجازه بارگذاری آن‌ها را دارد.

برای مثال:

```
<meta
    http-equiv="Content-Security-Policy"
    content="default-src 'self'; img-src 'self' https:; script-src 'self'"
>
```

در این مثال:

- `default-src 'self'` منابع را به‌صورت پیش‌فرض به همان Origin محدود می‌کند.
    
- `img-src 'self' https:` اجازه دریافت تصاویر از Origin خود صفحه و منابع HTTPS را می‌دهد.
    
- `script-src 'self'` اسکریپت‌ها را به منابع همان Origin محدود می‌کند.
    

**نکته امنیتی:** برای پروژه‌های واقعی، تنظیم CSP از طریق HTTP Response Header معمولاً انعطاف‌پذیرتر و قابل‌کنترل‌تر است. استفاده از Meta CSP نیز محدودیت‌هایی دارد و جایگزین کامل Header نیست.

### **14.8. تفاوت Head و Header**

این دو اصطلاح ممکن است شبیه به نظر برسند؛ اما کاربرد کاملاً متفاوتی دارند.

`<head>`

بخشی از ساختار سند HTML است که Metadata را نگهداری می‌کند.

`<header>`

یک عنصر معنایی (Semantic Element) در HTML است که برای معرفی بخش ابتدایی یک صفحه یا یک قسمت از محتوا استفاده می‌شود.

مثال:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>My Website</title>
</head>

<body>
    <header>
        <h1>My Website</h1>
        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
        </nav>
    </header>
</body>

</html>
```

در این مثال:

- `<head>` اطلاعات سند را نگهداری می‌کند.
    
- `<header>` بخشی از محتوای قابل مشاهده صفحه است.
    

## **15. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Head|بخش Metadata سند HTML|
|Metadata|داده درباره داده|
|Body|بخش محتوای اصلی صفحه|
|Title|عنوان سند HTML|
|Character Encoding|روش نمایش و ذخیره کاراکترها|
|UTF-8|یک Character Encoding پرکاربرد|
|Viewport|محدوده قابل مشاهده صفحه|
|Responsive Design|طراحی سازگار با اندازه‌های مختلف صفحه|
|Internal CSS|کد CSS داخل سند HTML|
|External CSS|فایل CSS جداگانه|
|External Resource|منبع خارجی مانند فایل CSS یا JavaScript|
|Script|کد JavaScript یا اسکریپت|
|Async|بارگذاری و اجرای غیرهم‌زمان|
|Defer|به‌تعویق‌انداختن اجرای اسکریپت|
|Base URL|آدرس پایه برای URLهای نسبی|
|SEO|بهینه‌سازی برای موتورهای جستجو|
|Open Graph|استاندارد Metadata برای اشتراک‌گذاری محتوا|
|Canonical URL|آدرس نسخه ترجیحی یک صفحه|
|Preload|دریافت زودهنگام یک منبع|
|Preconnect|آماده‌سازی اتصال به یک Origin|
|CSP|سیاست امنیتی کنترل منابع صفحه|
|Origin|ترکیبی از Scheme، Host و Port|

## **16. تمرین‌ها (Exercises)**

### **تمرین 1: ساختار Head**

یک سند HTML بسازید که دارای `<head>` و `<body>` باشد.

### **تمرین 2: تعریف Title**

عنوان صفحه را برابر با `My Portfolio Website` قرار دهید.

### **تمرین 3: Character Encoding**

یک Meta برای تعیین UTF-8 به سند اضافه کنید.

### **تمرین 4: تعریف Description**

برای یک صفحه آموزشی HTML، توضیحات مناسبی با استفاده از `meta name="description"` تعریف کنید.

### **تمرین 5: تعریف Author**

نام نویسنده صفحه را با استفاده از Metadata مشخص کنید.

### **تمرین 6: تنظیم Viewport**

یک Viewport استاندارد برای صفحه تعریف کنید.

### **تمرین 7: Internal CSS**

با استفاده از `<style>`:

- رنگ پس‌زمینه صفحه را خاکستری کنید.
    
- رنگ عنوان را آبی کنید.
    
- رنگ پاراگراف را سبز کنید.
    

### **تمرین 8: External CSS**

یک فایل به نام `style.css` ایجاد کنید و آن را به سند HTML متصل کنید.

### **تمرین 9: External JavaScript**

یک فایل به نام `script.js` بسازید و آن را با استفاده از `<script>` به HTML متصل کنید.

### **تمرین 10: استفاده از Defer**

فایل JavaScript تمرین قبل را با استفاده از ویژگی `defer` متصل کنید.

### **تمرین 11: Favicon**

یک Favicon با نام `favicon.ico` برای صفحه تعریف کنید.

### **تمرین 12: Base URL**

یک Base URL به آدرس `https://example.com/` تعریف کنید و یک لینک نسبی با نام `about.html` بسازید.

### **تمرین 13: Open Graph**

برای یک صفحه وب Metadataهای زیر را تعریف کنید:

- Title
    
- Description
    
- URL
    
- Image
    

### **تمرین 14: Canonical**

برای یک صفحه با آدرس اصلی `https://example.com/products` یک Canonical URL تعریف کنید.

### **تمرین 15: پروژه ترکیبی**

یک سند HTML ایجاد کنید که در بخش Head دارای موارد زیر باشد:

- Character Encoding
    
- Viewport
    
- Title
    
- Description
    
- Author
    
- Favicon
    
- External CSS
    
- Internal CSS
    
- External JavaScript با `defer`
    

## **17. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>My Website</title>
</head>

<body>
    <h1>Hello World</h1>
</body>

</html>
```

### **پاسخ تمرین 2**

```
<title>My Portfolio Website</title>
```

### **پاسخ تمرین 3**

```
<meta charset="UTF-8">
```

### **پاسخ تمرین 4**

```
<meta name="description" content="Learn HTML with simple explanations and practical examples.">
```

### **پاسخ تمرین 5**

```
<meta name="author" content="John Doe">
```

### **پاسخ تمرین 6**

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### **پاسخ تمرین 7**

```
<style>
    body {
        background-color: lightgray;
    }

    h1 {
        color: blue;
    }

    p {
        color: green;
    }
</style>
```

### **پاسخ تمرین 8**

```
<link rel="stylesheet" href="style.css">
```

### **پاسخ تمرین 9**

```
<script src="script.js"></script>
```

### **پاسخ تمرین 10**

```
<script src="script.js" defer></script>
```

### **پاسخ تمرین 11**

```
<link rel="icon" href="favicon.ico">
```

### **پاسخ تمرین 12**

```
<head>
    <base href="https://example.com/">
</head>

<body>
    <a href="about.html">About Us</a>
</body>
```

آدرس نهایی لینک:

```
https://example.com/about.html
```

### **پاسخ تمرین 13**

```
<meta property="og:title" content="My Website">
<meta property="og:description" content="Welcome to my website.">
<meta property="og:url" content="https://example.com/">
<meta property="og:image" content="https://example.com/preview.jpg">
```

### **پاسخ تمرین 14**

```
<link rel="canonical" href="https://example.com/products">
```

### **پاسخ تمرین 15**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="A practical HTML learning website.">

    <meta name="author" content="Web Developer">

    <title>HTML Learning Project</title>

    <link rel="icon" href="favicon.ico">

    <link rel="stylesheet" href="css/style.css">

    <style>
        body {
            font-family: Arial, sans-serif;
        }
    </style>

    <script src="js/script.js" defer></script>
</head>

<body>
    <h1>Welcome to HTML</h1>
    <p>Learn HTML step by step.</p>
</body>

</html>
```

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<head>` در HTML چه کاربردی دارد؟
    
2. تفاوت `<head>` و `<body>` چیست؟
    
3. Metadata چیست؟
    
4. عنصر `<title>` چه وظیفه‌ای دارد؟
    
5. چرا وجود Title در یک سند HTML اهمیت دارد؟
    
6. آیا می‌توان داخل `<title>` از عناصر HTML دیگر استفاده کرد؟
    
7. عنصر `<style>` چه کاربردی دارد؟
    
8. تفاوت Internal CSS و External CSS چیست؟
    
9. عنصر `<link>` چه وظیفه‌ای دارد؟
    
10. Attributeهای مهم عنصر `<link>` کدام‌اند؟
    
11. عنصر `<meta>` چه کاربردهایی دارد؟
    
12. چرا استفاده از UTF-8 توصیه می‌شود؟
    
13. Viewport چیست؟
    
14. `width=device-width` چه کاری انجام می‌دهد؟
    
15. `initial-scale=1.0` چه مفهومی دارد؟
    
16. آیا تعریف Viewport به‌تنهایی باعث Responsive شدن صفحه می‌شود؟
    
17. عنصر `<script>` چه کاربردی دارد؟
    
18. تفاوت JavaScript داخلی و خارجی چیست؟
    
19. تفاوت `async` و `defer` چیست؟
    
20. آیا ترتیب اجرای چند اسکریپت دارای `async` تضمین شده است؟
    
21. عنصر `<base>` چه کاربردی دارد؟
    
22. آیا می‌توان در یک سند HTML چند عنصر `<base>` داشت؟
    
23. تفاوت Attributeهای `href` و `target` در عنصر `<base>` چیست؟
    
24. Open Graph Metadata برای چه کاری استفاده می‌شود؟
    
25. تفاوت عناصر `<head>` و `<header>` چیست؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با عنصر `<head>` و کاربرد آن در ساختار اسناد HTML آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- `<head>` بخشی از سند HTML است که Metadata و تنظیمات صفحه را نگهداری می‌کند.
    
- `<title>` عنوان سند را مشخص می‌کند.
    
- `<style>` برای تعریف CSS داخلی استفاده می‌شود.
    
- `<link>` منابع خارجی مانند CSS و Favicon را به صفحه متصل می‌کند.
    
- `<meta>` اطلاعاتی مانند Encoding، Description، Author و Viewport را تعریف می‌کند.
    
- Viewport برای نمایش صحیح صفحات در دستگاه‌های مختلف اهمیت دارد.
    
- `<script>` برای تعریف یا اتصال JavaScript استفاده می‌شود.
    
- `async` و `defer` روش‌های متفاوتی برای مدیریت اجرای اسکریپت‌ها هستند.
    
- `<base>` آدرس پایه و Target پیش‌فرض URLهای نسبی را مشخص می‌کند.
    
- Metadataهای تکمیلی مانند Open Graph، Canonical و CSP در پروژه‌های حرفه‌ای کاربرد دارند.
    

**ساختار پیشنهادی برای بخش Head در یک صفحه HTML مدرن:**

```
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="Page description">

    <title>Page Title</title>

    <link rel="icon" href="favicon.ico">

    <link rel="stylesheet" href="css/style.css">

    <script src="js/script.js" defer></script>
</head>
```

این ساختار یک نقطه شروع مناسب برای بسیاری از صفحات HTML است و می‌توان آن را متناسب با نیاز پروژه گسترش داد.

---