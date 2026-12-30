# `<body>`

## **1. معرفی و توضیحات**

تگ `<body>` یکی از عناصر اصلی و ضروری در ساختار یک سند HTML است که محتوای اصلی و قابل مشاهده صفحه وب را در بر می‌گیرد.

تمام محتوایی که قرار است به‌صورت مستقیم در صفحه مرورگر نمایش داده شود، معمولاً داخل این تگ قرار می‌گیرد.

برای مثال، موارد زیر درون `<body>` قرار می‌گیرند:

- عنوان‌ها و متن‌ها
    
- تصاویر و ویدئوها
    
- لینک‌ها
    
- لیست‌ها و جدول‌ها
    
- فرم‌ها و ورودی‌ها
    
- دکمه‌ها
    
- بخش‌های مختلف صفحه مانند Header، Main و Footer
    
- عناصر تعاملی و محتوای چندرسانه‌ای
    

هر سند HTML استاندارد باید دارای یک عنصر `<body>` باشد.

مثال:

```
<!DOCTYPE html>

<html lang="en">

<head>
    <title>My Website</title>
</head>

<body>

    <h1>Welcome to My Website</h1>

    <p>This is a paragraph.</p>

    <img src="image.jpg" alt="Example Image">

    <a href="https://example.com">Visit Website</a>

</body>

</html>
```

در این مثال، تمام محتوای قابل مشاهده صفحه داخل تگ `<body>` قرار گرفته است.

**نکته:** تگ `<body>` یک تگ جفتی است و باید با `</body>` بسته شود.

## **2. نحوه استفاده (Syntax)**

ساختار کلی تگ `<body>` به شکل زیر است:

```
<body>

    <!-- Visible page content -->

</body>
```

این تگ معمولاً بعد از تگ `<head>` و قبل از بسته شدن تگ `<html>` قرار می‌گیرد.

ساختار استاندارد سند:

```
<!DOCTYPE html>

<html>

<head>
    <title>My Website</title>
</head>

<body>

    <h1>Hello World</h1>

    <p>Welcome to HTML.</p>

</body>

</html>
```

توضیح بخش‌ها:

- `<html>`: ریشه اصلی سند HTML.
    
- `<head>`: اطلاعات و تنظیمات مربوط به سند.
    
- `<body>`: محتوای اصلی و قابل مشاهده صفحه.
    

## **3. ویژگی‌های تگ** `<body>` **(Attributes)**

تگ `<body>` از ویژگی‌های عمومی HTML (Global Attributes) و همچنین برخی ویژگی‌های رویدادی (Event Attributes) پشتیبانی می‌کند.

### **3.1. ویژگی** `id`

برای اختصاص یک شناسه منحصربه‌فرد به عنصر `<body>` استفاده می‌شود.

```
<body id="main-page">

    <h1>Welcome</h1>

</body>
```

در CSS می‌توان از این شناسه برای انتخاب عنصر استفاده کرد:

```
#main-page {
    background-color: lightgray;
}
```

### **3.2. ویژگی** `class`

برای اختصاص یک یا چند کلاس به عنصر استفاده می‌شود.

```
<body class="dark-theme">

    <h1>My Website</h1>

</body>
```

استفاده در CSS:

```
.dark-theme {
    background-color: #222;
    color: white;
}
```

### **3.3. ویژگی** `style`

برای تعریف استایل CSS به‌صورت مستقیم روی عنصر استفاده می‌شود.

```
<body style="background-color: lightblue;">

    <h1>Hello World</h1>

</body>
```

در این مثال، رنگ پس‌زمینه صفحه به آبی روشن تغییر می‌کند.

### **3.4. ویژگی** `title`

برای تعیین اطلاعات توضیحی درباره عنصر استفاده می‌شود.

```
<body title="Main Website Content">

    <h1>Welcome</h1>

</body>
```

این ویژگی معمولاً برای ارائه اطلاعات تکمیلی به کار می‌رود.

### **3.5. ویژگی** `onload`

این ویژگی برای اجرای JavaScript هنگام بارگذاری کامل سند و منابع وابسته به آن استفاده می‌شود.

```
<body onload="showMessage()">

    <h1>Welcome</h1>

    <script>
        function showMessage() {
            alert("Page Loaded Successfully!");
        }
    </script>

</body>
```

در این مثال، پس از بارگذاری کامل صفحه، تابع `showMessage()` اجرا می‌شود.

### **3.6. ویژگی** `onunload`

این ویژگی برای اجرای JavaScript هنگام تخلیه یا ترک سند توسط مرورگر استفاده می‌شد.

```
<body onunload="console.log('Page unloaded')">

    <h1>Welcome</h1>

</body>
```

**نکته:** رویداد `unload` امروزه منسوخ‌شده (Deprecated) محسوب می‌شود و برای مدیریت خروج از صفحه بهتر است از روش‌های جدیدتر مانند `pagehide` استفاده شود.

### **3.7. ویژگی‌های عمومی (Global Attributes)**

علاوه بر ویژگی‌های بالا، تگ `<body>` از تمام ویژگی‌های عمومی HTML پشتیبانی می‌کند.

چند نمونه:

**ویژگی** `lang`**:**

```
<body lang="fa">
```

زبان محتوای عنصر را مشخص می‌کند.

**ویژگی** `dir`**:**

```
<body dir="rtl">
```

جهت پیش‌فرض نمایش متن را راست به چپ مشخص می‌کند.

**ویژگی** `hidden`**:**

```
<body hidden>
```

عنصر را از نمایش معمول در صفحه مخفی می‌کند.

**ویژگی** `data-*`**:**

```
<body data-theme="dark">
```

برای ذخیره اطلاعات سفارشی استفاده می‌شود.

## **4. ویژگی‌های قدیمی تگ** `<body>`

در نسخه‌های قدیمی HTML، تگ `<body>` دارای ویژگی‌هایی برای تنظیم ظاهر صفحه بود.

این ویژگی‌ها در HTML5 منسوخ شده‌اند و بهتر است از CSS به‌جای آن‌ها استفاده شود.

### **4.1. ویژگی** `bgcolor`

برای تعیین رنگ پس‌زمینه صفحه استفاده می‌شد.

روش قدیمی:

```
<body bgcolor="lightblue">
```

روش استاندارد امروزی:

```
<body>

    <style>
        body {
            background-color: lightblue;
        }
    </style>

</body>
```

### **4.2. ویژگی** `background`

برای تعیین تصویر پس‌زمینه صفحه استفاده می‌شد.

روش قدیمی:

```
<body background="background.jpg">
```

روش استاندارد امروزی:

```
<style>
    body {
        background-image: url("background.jpg");
    }
</style>
```

### **4.3. ویژگی** `text`

برای تعیین رنگ پیش‌فرض متن صفحه استفاده می‌شد.

روش قدیمی:

```
<body text="blue">
```

روش استاندارد امروزی:

```
body {
    color: blue;
}
```

### **4.4. ویژگی** `link`

برای تعیین رنگ لینک‌های بازدیدنشده استفاده می‌شد.

روش قدیمی:

```
<body link="blue">
```

روش استاندارد امروزی:

```
a:link {
    color: blue;
}
```

### **4.5. ویژگی** `vlink`

برای تعیین رنگ لینک‌های بازدیدشده استفاده می‌شد.

روش قدیمی:

```
<body vlink="purple">
```

روش استاندارد امروزی:

```
a:visited {
    color: purple;
}
```

### **4.6. ویژگی** `alink`

برای تعیین رنگ لینک هنگام فعال بودن آن استفاده می‌شد.

روش قدیمی:

```
<body alink="red">
```

روش استاندارد امروزی:

```
a:active {
    color: red;
}
```

**نکته:** ویژگی‌های `bgcolor`، `background`، `text`، `link`، `vlink` و `alink` برای استفاده در HTML مدرن توصیه نمی‌شوند.

## **5. رویدادهای (Events) مرتبط با تگ** `<body>`

تگ `<body>` می‌تواند برای مدیریت رویدادهای مختلف مرورگر استفاده شود.

برخی از رویدادهای مهم عبارت‌اند از:

### **5.1. رویداد** `onload`

هنگامی اجرا می‌شود که سند و منابع وابسته به آن بارگذاری شده باشند.

```
<body onload="pageLoaded()">

    <h1>Welcome</h1>

    <script>
        function pageLoaded() {
            console.log("Page is fully loaded.");
        }
    </script>

</body>
```

### **5.2. رویداد** `onresize`

هنگام تغییر اندازه پنجره مرورگر اجرا می‌شود.

```
<body onresize="windowResized()">

    <h1>Resize the browser window</h1>

    <script>
        function windowResized() {
            console.log("Window size changed.");
        }
    </script>

</body>
```

### **5.3. رویداد** `onscroll`

هنگام اسکرول کردن صفحه اجرا می‌شود.

```
<body onscroll="pageScrolled()">

    <div style="height: 2000px;">
        <h1>Scroll the page</h1>
    </div>

    <script>
        function pageScrolled() {
            console.log("Page is scrolling.");
        }
    </script>

</body>
```

### **5.4. رویداد** `onbeforeunload`

هنگام تلاش کاربر برای ترک صفحه، می‌تواند برای نمایش هشدار تأیید خروج استفاده شود.

```
<body>

    <script>
        window.addEventListener("beforeunload", function (event) {
            event.preventDefault();
        });
    </script>

</body>
```

در مرورگرهای امروزی، متن پیام هشدار توسط مرورگر کنترل می‌شود و امکان نمایش متن سفارشی دلخواه وجود ندارد.

**نکته:** رویدادهای بالا مختص تگ `<body>` نیستند و بسیاری از آن‌ها را می‌توان از طریق `window` نیز مدیریت کرد.

## **6. تفاوت تگ** `<body>` **با تگ** `<head>`

این دو تگ از عناصر اصلی سند HTML هستند، اما وظایف متفاوتی دارند.

**تگ** `<head>`

اطلاعات و تنظیمات مربوط به صفحه را نگهداری می‌کند.

مانند:

- عنوان صفحه
    
- اطلاعات متا
    
- لینک فایل‌های CSS
    
- اسکریپت‌های موردنیاز
    
- اطلاعات مربوط به موتورهای جستجو
    

**تگ** `<body>`

محتوای اصلی صفحه را نگهداری می‌کند.

مانند:

- متن‌ها و عنوان‌ها
    
- تصاویر و ویدئوها
    
- فرم‌ها
    
- دکمه‌ها
    
- منوها
    
- بخش‌های مختلف صفحه
    

مثال:

```
<!DOCTYPE html>

<html>

<head>

    <meta charset="UTF-8">

    <title>My Website</title>

    <style>
        body {
            font-family: Arial;
        }
    </style>

</head>

<body>

    <h1>Welcome to My Website</h1>

    <p>This is the main content.</p>

    <button>Click Me</button>

</body>

</html>
```

## **7. استفاده از CSS برای طراحی تگ** `<body>`

تگ `<body>` یکی از عناصر اصلی برای اعمال استایل‌های کلی صفحه است.

بسیاری از تنظیمات ظاهری وب‌سایت مانند رنگ پس‌زمینه، فونت، رنگ متن و فاصله‌های پیش‌فرض در این عنصر تعریف می‌شوند.

مثال:

```
<!DOCTYPE html>

<html lang="en">

<head>

    <title>Body Styling</title>

    <style>
        body {
            background-color: #f5f5f5;

            color: #333;

            font-family: Arial, sans-serif;

            margin: 0;

            padding: 20px;
        }
    </style>

</head>

<body>

    <h1>Hello World</h1>

    <p>This is a styled webpage.</p>

</body>

</html>
```

توضیح ویژگی‌های CSS:

- `background-color`: رنگ پس‌زمینه صفحه.
    
- `color`: رنگ پیش‌فرض متن.
    
- `font-family`: فونت پیش‌فرض متن.
    
- `margin`: فاصله خارجی عنصر.
    
- `padding`: فاصله داخلی عنصر.
    

**نکته:** تگ `<body>` لزوماً تمام فضای قابل مشاهده مرورگر را به‌تنهایی پر نمی‌کند. برای طراحی دقیق‌تر صفحه معمولاً از تنظیمات CSS مانند `min-height: 100vh` استفاده می‌شود.

## **8. نکات مهم درباره تگ** `<body>`

- تگ `<body>` محتوای اصلی سند HTML را در بر می‌گیرد.
    
- هر سند HTML استاندارد باید یک عنصر `<body>` داشته باشد.
    
- این تگ باید داخل `<html>` قرار بگیرد.
    
- تگ `<body>` بعد از `<head>` قرار می‌گیرد.
    
- محتوای قابل مشاهده صفحه معمولاً داخل آن نوشته می‌شود.
    
- از این تگ نباید چند نمونه مستقل در یک سند HTML ایجاد کرد.
    
- از ویژگی `style` می‌توان برای اعمال CSS مستقیم استفاده کرد.
    
- ویژگی‌های قدیمی مانند `bgcolor` و `text` در HTML5 منسوخ شده‌اند.
    
- برای طراحی ظاهر صفحه بهتر است از CSS استفاده شود.
    
- رویدادهایی مانند `onload` و `onscroll` را می‌توان روی این عنصر مدیریت کرد.