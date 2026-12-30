# `<head>`

## **1. معرفی و توضیحات**

تگ `<head>` یکی از عناصر اصلی ساختار سند HTML است که برای نگهداری اطلاعات و تنظیمات مربوط به صفحه وب استفاده می‌شود.

محتویات این تگ معمولاً مستقیماً در بخش قابل مشاهده صفحه مرورگر نمایش داده نمی‌شوند، بلکه اطلاعاتی را در اختیار مرورگر، موتورهای جستجو و سایر ابزارهای وب قرار می‌دهند.

برای مثال، موارد زیر معمولاً داخل `<head>` قرار می‌گیرند:

- عنوان صفحه (`<title>`)
    
- اطلاعات متا (`<meta>`)
    
- لینک فایل‌های CSS (`<link>`)
    
- کدهای CSS داخلی (`<style>`)
    
- اسکریپت‌های JavaScript (`<script>`)
    
- اطلاعات مربوط به آیکون سایت (Favicon)
    
- اطلاعات مربوط به نمایش واکنش‌گرا (Responsive Design)
    
- اطلاعات مربوط به موتورهای جستجو (SEO)
    

مثال:

```
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <h1>Welcome to My Website</h1>

    <p>This is my webpage.</p>

</body>

</html>
```

در این مثال:

- `<meta>` اطلاعات مربوط به سند را مشخص می‌کند.
    
- `<title>` عنوان صفحه را تعیین می‌کند.
    
- `<link>` فایل CSS خارجی را به سند متصل می‌کند.
    
- `<body>` محتوای قابل مشاهده صفحه را نگهداری می‌کند.
    

**نکته:** تگ `<head>` با تگ `<header>` متفاوت است. تگ `<head>` برای اطلاعات و تنظیمات سند استفاده می‌شود، اما `<header>` بخشی از محتوای صفحه است.

## **2. نحوه استفاده (Syntax)**

ساختار کلی تگ `<head>` به شکل زیر است:

```
<head>

    <!-- Metadata -->
    <meta charset="UTF-8">

    <!-- Page Title -->
    <title>My Website</title>

    <!-- CSS File -->
    <link rel="stylesheet" href="style.css">

</head>
```

تگ `<head>` معمولاً بعد از تگ `<html>` و قبل از تگ `<body>` قرار می‌گیرد.

ساختار کلی سند:

```
<!DOCTYPE html>

<html lang="en">

<head>
    <!-- Document Information -->
</head>

<body>
    <!-- Visible Page Content -->
</body>

</html>
```

توضیح بخش‌ها:

- `<html>`: ریشه اصلی سند HTML.
    
- `<head>`: اطلاعات و تنظیمات مربوط به سند.
    
- `<body>`: محتوای اصلی صفحه.
    

## **3. عناصر قابل استفاده داخل** `<head>`

تگ `<head>` می‌تواند شامل چندین عنصر HTML باشد که هرکدام وظیفه مشخصی دارند.

### **3.1. تگ** `<title>`

برای تعیین عنوان صفحه وب استفاده می‌شود.

عنوان مشخص‌شده معمولاً در Tab مرورگر نمایش داده می‌شود.

مثال:

```
<head>

    <title>HTML Tutorial</title>

</head>
```

در این مثال، عنوان صفحه `HTML Tutorial` خواهد بود.

نکات مهم:

- هر سند HTML باید یک عنوان مشخص داشته باشد.
    
- عنوان صفحه در نتایج موتورهای جستجو نیز ممکن است نمایش داده شود.
    
- بهتر است عنوان هر صفحه توصیفی و مرتبط با محتوای آن باشد.
    
- تگ `<title>` باید داخل `<head>` قرار بگیرد.
    

### **3.2. تگ** `<meta>`

برای تعریف اطلاعات متا (Metadata) درباره سند HTML استفاده می‌شود.

این اطلاعات می‌توانند شامل مواردی مانند نوع کاراکترها، توضیحات صفحه، نویسنده و تنظیمات نمایش صفحه باشند.

مثال:

```
<head>

    <meta charset="UTF-8">

    <meta name="description" content="Learn HTML from beginner to advanced.">

    <meta name="author" content="John Doe">

</head>
```

در این مثال:

- `charset`: نوع کدگذاری کاراکترها را مشخص می‌کند.
    
- `description`: توضیح مختصری درباره صفحه ارائه می‌دهد.
    
- `author`: نام نویسنده صفحه را مشخص می‌کند.
    

تگ `<meta>` در ادامه به‌صورت جداگانه قابل بررسی است.

### **3.3. تگ** `<link>`

برای ایجاد ارتباط بین سند HTML و منابع خارجی استفاده می‌شود.

یکی از رایج‌ترین کاربردهای آن اتصال فایل CSS است.

مثال:

```
<head>

    <link rel="stylesheet" href="style.css">

</head>
```

در این مثال:

- `rel="stylesheet"` مشخص می‌کند منبع خارجی یک فایل CSS است.
    
- `href="style.css"` مسیر فایل CSS را مشخص می‌کند.
    

همچنین می‌توان از `<link>` برای اتصال Favicon استفاده کرد:

```
<head>

    <link rel="icon" href="favicon.ico">

</head>
```

### **3.4. تگ** `<style>`

برای نوشتن کدهای CSS داخلی (Internal CSS) استفاده می‌شود.

مثال:

```
<head>

    <style>

        body {
            background-color: lightgray;
            font-family: Arial, sans-serif;
        }

        h1 {
            color: blue;
        }

    </style>

</head>
```

در این مثال، استایل‌های تعریف‌شده روی عناصر صفحه اعمال می‌شوند.

تفاوت `<style>` و `<link>`:

- `<style>` برای نوشتن CSS داخل سند HTML است.
    
- `<link>` برای اتصال یک فایل CSS خارجی استفاده می‌شود.
    

### **3.5. تگ** `<script>`

برای قرار دادن یا اتصال کدهای JavaScript استفاده می‌شود.

مثال:

```
<head>

    <script>

        function showMessage() {
            alert("Hello World!");
        }

    </script>

</head>
```

همچنین می‌توان یک فایل JavaScript خارجی را متصل کرد:

```
<head>

    <script src="script.js" defer></script>

</head>
```

ویژگی `defer` باعث می‌شود مرورگر دانلود اسکریپت را در کنار پردازش HTML انجام دهد و اجرای آن را تا زمان تکمیل پردازش سند به تعویق بیندازد.

**نکته:** اسکریپت‌هایی که داخل `<head>` قرار می‌گیرند، در صورت نداشتن ویژگی‌هایی مانند `defer` یا `async` ممکن است پردازش HTML را متوقف کنند.

### **3.6. تگ** `<base>`

برای تعیین آدرس پایه (Base URL) و هدف پیش‌فرض لینک‌های نسبی در یک سند استفاده می‌شود.

مثال:

```
<head>

    <base href="https://example.com/">

</head>

<body>

    <a href="about.html">About Us</a>

    <img src="images/logo.png" alt="Logo">

</body>
```

در این مثال، مرورگر آدرس‌های نسبی را نسبت به آدرس پایه مشخص‌شده تفسیر می‌کند.

بنابراین:

```
about.html
```

به شکل زیر در نظر گرفته می‌شود:

```
https://example.com/about.html
```

همچنین:

```
images/logo.png
```

به شکل زیر تفسیر می‌شود:

```
https://example.com/images/logo.png
```

نکات مهم:

- در هر سند HTML حداکثر یک تگ `<base>` می‌توان استفاده کرد.
    
- این تگ باید قبل از عناصری قرار بگیرد که آدرس‌های نسبی دارند.
    
- بهتر است در صورت عدم نیاز از آن استفاده نشود؛ زیرا روی نحوه تفسیر تمام URLهای نسبی سند تأثیر می‌گذارد.
    

## **4. ویژگی‌های تگ** `<head>` **(Attributes)**

تگ `<head>` از ویژگی‌های عمومی HTML (Global Attributes) پشتیبانی می‌کند.

برخی از این ویژگی‌ها عبارت‌اند از:

### **4.1. ویژگی** `id`

برای اختصاص یک شناسه منحصربه‌فرد به عنصر استفاده می‌شود.

```
<head id="document-head">

    <title>My Website</title>

</head>
```

### **4.2. ویژگی** `class`

برای اختصاص کلاس به عنصر استفاده می‌شود.

```
<head class="main-head">

    <title>My Website</title>

</head>
```

### **4.3. ویژگی** `style`

برای تعریف استایل CSS به‌صورت مستقیم استفاده می‌شود.

```
<head style="color: black;">

    <title>My Website</title>

</head>
```

البته اعمال استایل ظاهری روی `<head>` کاربرد معمولی ندارد؛ زیرا محتوای این بخش برای نمایش مستقیم صفحه طراحی نشده است.

### **4.4. ویژگی** `lang`

زبان محتوای عنصر را مشخص می‌کند.

```
<head lang="fa">

    <title>وب‌سایت من</title>

</head>
```

**نکته:** معمولاً بهتر است زبان اصلی سند را روی تگ `<html>` مشخص کنید.

## **5. تفاوت تگ** `<head>` **با تگ** `<header>`

این دو تگ از نظر نام شبیه هستند، اما کاربرد کاملاً متفاوتی دارند.

**تگ** `<head>`

برای نگهداری اطلاعات و تنظیمات سند HTML استفاده می‌شود.

مثال:

```
<head>

    <meta charset="UTF-8">

    <title>My Website</title>

    <link rel="stylesheet" href="style.css">

</head>
```

**تگ** `<header>`

برای ایجاد بخش سربرگ در محتوای صفحه استفاده می‌شود.

این بخش معمولاً شامل مواردی مانند لوگو، عنوان سایت، منوی اصلی و اطلاعات معرفی است.

مثال:

```
<body>

    <header>

        <h1>My Website</h1>

        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
        </nav>

    </header>

</body>
```

تفاوت اصلی:

- `<head>` بخشی از ساختار اطلاعاتی سند است.
    
- `<header>` بخشی از محتوای صفحه است و می‌تواند در مرورگر نمایش داده شود.
    

## **6. ترتیب قرارگیری عناصر داخل** `<head>`

برای عناصر داخل `<head>` ترتیب مشخصی وجود دارد که رعایت آن می‌تواند به عملکرد صحیح صفحه کمک کند.

یک ساختار مناسب:

```
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="HTML learning website">

    <title>HTML Tutorial</title>

    <link rel="icon" href="favicon.ico">

    <link rel="stylesheet" href="style.css">

    <script src="script.js" defer></script>

</head>

<body>

    <h1>Welcome to HTML</h1>

</body>

</html>
```

نکات مربوط به ترتیب:

- بهتر است `charset` در ابتدای `<head>` قرار بگیرد.
    
- اطلاعات مربوط به Viewport معمولاً در ابتدای سند قرار می‌گیرند.
    
- عنوان صفحه با `<title>` مشخص می‌شود.
    
- فایل‌های CSS با `<link>` متصل می‌شوند.
    
- اسکریپت‌های JavaScript می‌توانند با ویژگی `defer` در `<head>` قرار بگیرند.
    

## **7. رفتار مرورگر هنگام پردازش** `<head>`

هنگامی که مرورگر یک سند HTML را دریافت می‌کند، از ابتدای سند شروع به پردازش آن می‌کند.

پس از مشاهده تگ `<head>`، اطلاعات و منابع تعریف‌شده در آن را بررسی می‌کند.

برای مثال:

```
<head>

    <title>My Website</title>

    <link rel="stylesheet" href="style.css">

    <script src="script.js" defer></script>

</head>
```

مرورگر در این مثال:

1. عنوان صفحه را شناسایی می‌کند.
    
2. فایل CSS را دریافت و پردازش می‌کند.
    
3. فایل JavaScript را دریافت می‌کند.
    
4. به پردازش ادامه سند HTML می‌پردازد.
    

**نکته:** تمام منابع داخل `<head>` رفتار یکسانی ندارند. برای مثال، فایل CSS معمولاً روی نحوه نمایش صفحه تأثیر می‌گذارد و اسکریپت بدون `defer` یا `async` می‌تواند پردازش HTML را متوقف کند.

## **8. نکات مهم درباره تگ** `<head>`

- تگ `<head>` یکی از بخش‌های اصلی سند HTML است.
    
- این تگ داخل `<html>` قرار می‌گیرد.
    
- معمولاً قبل از `<body>` نوشته می‌شود.
    
- محتوای آن معمولاً مستقیماً در صفحه نمایش داده نمی‌شود.
    
- تگ `<title>` باید داخل آن قرار بگیرد.
    
- اطلاعات متا با استفاده از `<meta>` تعریف می‌شوند.
    
- فایل‌های CSS خارجی با `<link>` متصل می‌شوند.
    
- CSS داخلی با `<style>` نوشته می‌شود.
    
- JavaScript را می‌توان با `<script>` در آن قرار داد.
    
- تگ `<base>` برای تعیین آدرس پایه سند استفاده می‌شود.
    
- در هر سند HTML فقط یک عنصر `<head>` وجود دارد.
    
- تگ `<head>` با تگ `<header>` تفاوت دارد.
    
- بهتر است اطلاعات مربوط به زبان سند در `<html>` تعریف شود.
    

## **9. نمونه کامل استفاده از تگ** `<head>`

در مثال زیر یک سند HTML5 با تنظیمات متداول و استاندارد ساخته شده است.

```
<!DOCTYPE html>

<html lang="fa" dir="rtl">

<head>

    <!-- Character Encoding -->
    <meta charset="UTF-8">

    <!-- Responsive Design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- SEO Description -->
    <meta name="description" content="آموزش کامل HTML از مقدماتی تا پیشرفته">

    <!-- Author -->
    <meta name="author" content="Web Developer">

    <!-- Page Title -->
    <title>آموزش HTML</title>

    <!-- Favicon -->
    <link rel="icon" href="favicon.ico">

    <!-- External CSS -->
    <link rel="stylesheet" href="style.css">

    <!-- Internal CSS -->
    <style>

        body {
            font-family: Arial, sans-serif;
            background-color: #f5f5f5;
        }

        h1 {
            color: blue;
        }

    </style>

    <!-- External JavaScript -->
    <script src="script.js" defer></script>

</head>

<body>

    <header>

        <h1>آموزش HTML</h1>

    </header>

    <main>

        <p>
            به دوره آموزش HTML خوش آمدید.
        </p>

    </main>

</body>

</html>
```

در این مثال، تگ `<head>` تمام اطلاعات موردنیاز برای معرفی سند، تنظیمات نمایش، استایل‌دهی و اتصال منابع خارجی را نگهداری می‌کند.

---