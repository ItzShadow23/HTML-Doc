# `<title>`

## **1. معرفی و توضیحات**

تگ `<title>` برای تعیین عنوان یک سند HTML استفاده می‌شود.

عنوانی که داخل این تگ قرار می‌گیرد، معمولاً در بخش Tab مرورگر نمایش داده می‌شود و به کاربران کمک می‌کند صفحه موردنظر خود را شناسایی کنند.

همچنین عنوان صفحه می‌تواند در نتایج موتورهای جستجو، تاریخچه مرورگر و بخش‌هایی از پیش‌نمایش لینک‌ها نمایش داده شود.

تگ `<title>` باید داخل تگ `<head>` قرار بگیرد.

مثال:

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <title>HTML Tutorial</title>

</head>

<body>

    <h1>Welcome to HTML</h1>

    <p>This is my first webpage.</p>

</body>

</html>
```

در این مثال، عنوان صفحه `HTML Tutorial` است.

**نکته:** محتوای تگ `<title>` مستقیماً داخل بدنه صفحه نمایش داده نمی‌شود؛ بلکه برای معرفی و شناسایی سند استفاده می‌شود.

## **2. نحوه استفاده (Syntax)**

ساختار کلی تگ `<title>` به شکل زیر است:

```
<head>

    <title>Page Title</title>

</head>
```

توضیح بخش‌های مختلف:

- `<title>`: تگ باز عنوان صفحه.
    
- `Page Title`: متن عنوان صفحه.
    
- `</title>`: تگ بسته عنوان صفحه.
    

نکات مهم:

- تگ `<title>` باید داخل `<head>` قرار بگیرد.
    
- هر سند HTML باید یک عنوان مشخص داشته باشد.
    
- این تگ دارای تگ باز و بسته است.
    
- محتوای آن باید متنی باشد.
    

## **3. محل نمایش عنوان صفحه**

عنوان تعریف‌شده در `<title>` می‌تواند در قسمت‌های مختلف مرورگر و سرویس‌های اینترنتی نمایش داده شود.

### **3.1. نمایش در Tab مرورگر**

یکی از اصلی‌ترین کاربردهای تگ `<title>` نمایش عنوان صفحه در Tab مرورگر است.

مثال:

```
<head>

    <title>My Website</title>

</head>
```

[Any Chance Tab Groups Will Ever Come? - Page 3 - Firefox Development - Mozilla Discourse](https://images.openai.com/static-rsc-4/dKfBk3vRs_14KI2U6sp4aiMzXsgXUqicBzV1v1ttjz6wlqGii16Hqz-396QurcZuirALr4_hJAC6iC8FiEQ5VoiA95xZutHtDjZp3NmNgK-3e3TiRMarGZQFhBR-1g_iEUxZXj1t2RpGNwzc7-WKjDnWuv6_EeD-Ao_DgRMKthM?purpose=inline)
[discourse.mozilla.org](https://discourse.mozilla.org/t/any-chance-tab-groups-will-ever-come/121265?page=3&utm_source=chatgpt.com)

در این حالت، عبارت `My Website` به‌عنوان نام صفحه در Tab مرورگر نمایش داده می‌شود.

### **3.2. نمایش در نتایج موتورهای جستجو**

موتورهای جستجو ممکن است از عنوان تعریف‌شده در `<title>` برای نمایش عنوان نتیجه جستجو استفاده کنند.

مثال:

```html
<head>

    <title>Learn HTML - Complete HTML Tutorial</title>

</head>
```

عنوان ممکن است در نتایج جستجو به شکل زیر نمایش داده شود:

[Master the Digital Landscape: Complete Content Marketing Guide!](https://images.openai.com/static-rsc-4/vP0hJv1L0EU5vIeNmHmwYgPPYCjiHbCb9qthArHAH9QuBYSIU7NH2MwYi0h_QLAwufmFquQGTfLBVheLrgIGtQk6r8FYL6duSFHGGo_8_mAMVUy6Yu6jwY7lX68A3UrW3dEc31kwO9IoUEA0a43rbm-_X2s9gIDInHbAlHc2hfg?purpose=inline)
[scribblersindia.com](https://scribblersindia.com/blog/content-marketing-guide/?utm_source=chatgpt.com)

**نکته:** موتورهای جستجو همیشه دقیقاً از متن `<title>` استفاده نمی‌کنند و ممکن است بر اساس محتوای صفحه و عبارت جستجو، عنوان دیگری نمایش دهند.

### **3.3. نمایش در تاریخچه مرورگر**

عنوان صفحه می‌تواند در بخش History مرورگر نمایش داده شود.

برای مثال، وقتی کاربر صفحه‌ای را بازدید می‌کند، مرورگر ممکن است عنوان آن را در تاریخچه بازدیدها ذخیره کند.

### **3.4. نمایش در Bookmark**

هنگام ذخیره یک صفحه در بخش Bookmark مرورگر، عنوان صفحه معمولاً به‌عنوان نام پیش‌فرض Bookmark استفاده می‌شود.

مثال:

```html
<head>

    <title>JavaScript Documentation</title>

</head>
```

اگر کاربر این صفحه را Bookmark کند، عبارت `JavaScript Documentation` می‌تواند نام پیش‌فرض آن باشد.

## **4. ویژگی‌های تگ** `<title>` **(Attributes)**

تگ `<title>` برخلاف بسیاری از تگ‌های HTML، ویژگی اختصاصی مهمی ندارد.

این تگ از ویژگی‌های عمومی HTML (Global Attributes) پشتیبانی می‌کند.

برخی از این ویژگی‌ها عبارت‌اند از:

### **4.1. ویژگی** `id`

برای اختصاص یک شناسه به عنصر استفاده می‌شود.

```html
<head>

    <title id="page-title">HTML Tutorial</title>

</head>
```

### **4.2. ویژگی** `class`

برای اختصاص یک یا چند کلاس به عنصر استفاده می‌شود.

```html
<head>

    <title class="document-title">My Website</title>

</head>
```

### **4.3. ویژگی** `lang`

زبان متن عنوان را مشخص می‌کند.

```html
<head>

    <title lang="fa">آموزش HTML</title>

</head>
```

### **4.4. ویژگی** `dir`

جهت نمایش متن را مشخص می‌کند.

```html
<head>

    <title dir="rtl">آموزش HTML</title>

</head>
```

**نکته:** این ویژگی‌ها از نظر HTML قابل استفاده هستند، اما معمولاً برای تگ `<title>` نیازی به تعریف آن‌ها نیست.

## **5. اصول نوشتن عنوان مناسب برای صفحه (Title Best Practices)**

انتخاب عنوان مناسب اهمیت زیادی در تجربه کاربری و SEO دارد.

### **5.1. عنوان باید توصیفی و مرتبط باشد**

عنوان باید موضوع اصلی صفحه را به‌درستی مشخص کند.

نامناسب:

```
<title>Page 1</title>
```

مناسب:

```html
<title>HTML Tutorial for Beginners</title>
```

عنوان دوم اطلاعات بیشتری درباره محتوای صفحه ارائه می‌دهد.

### **5.2. برای هر صفحه عنوان منحصربه‌فرد بنویسید**

بهتر است هر صفحه وب عنوان اختصاصی خود را داشته باشد.

مثال:

صفحه اصلی:

```html
<title>My Website - Home</title>
```

صفحه درباره ما:

```html
<title>About Us - My Website</title>
```

صفحه تماس با ما:

```html
<title>Contact Us - My Website</title>
```

استفاده از عنوان‌های متفاوت به شناسایی بهتر صفحات کمک می‌کند.

### **5.3. از عنوان‌های بیش از حد طولانی خودداری کنید**

عنوان باید مختصر و مفید باشد.

مثال نامناسب:

```html
<title>
    Welcome to Our Website Where You Can Learn Everything
    About HTML CSS JavaScript and Many Other Technologies
</title>
```

مثال مناسب:

```html
<title>Web Development Tutorials - My Website</title>
```

**نکته:** محدودیت ثابت و رسمی برای تعداد کاراکترهای عنوان وجود ندارد؛ اما موتورهای جستجو ممکن است عنوان‌های طولانی را در نتایج جستجو کوتاه کنند.

### **5.4. از کلمات کلیدی مرتبط استفاده کنید**

بهتر است عنوان شامل کلمات کلیدی مرتبط با موضوع صفحه باشد.

مثال:

```html
<title>HTML Forms Tutorial - Learn HTML</title>
```

در این مثال، عبارت `HTML Forms` موضوع اصلی صفحه را مشخص می‌کند.

از تکرار غیرطبیعی کلمات کلیدی خودداری کنید.

### **5.5. نام برند را در عنوان قرار دهید**

در بسیاری از وب‌سایت‌ها، نام برند در انتهای عنوان قرار می‌گیرد.

مثال:

```html
<title>HTML Tutorial - Learn Web Development | Code Academy</title>
```

این روش به شناسایی برند در نتایج جستجو کمک می‌کند.

## **6. تفاوت تگ** `<title>` **با تگ** `<h1>`

این دو تگ ممکن است متن مشابهی داشته باشند، اما کاربرد متفاوتی دارند.

**تگ** `<title>`

عنوان سند HTML را مشخص می‌کند و داخل `<head>` قرار می‌گیرد.

```html
<head>

    <title>HTML Tutorial</title>

</head>
```

این عنوان معمولاً در Tab مرورگر نمایش داده می‌شود.

**تگ** `<h1>`

عنوان اصلی محتوای قابل مشاهده صفحه را مشخص می‌کند و داخل `<body>` قرار می‌گیرد.

```html
<body>

    <h1>Welcome to HTML Tutorial</h1>

</body>
```

این عنوان داخل محتوای صفحه نمایش داده می‌شود.

تفاوت اصلی:

- `<title>` برای معرفی سند به مرورگر و سرویس‌های دیگر استفاده می‌شود.
    
- `<h1>` برای معرفی عنوان اصلی محتوای صفحه به کار می‌رود.
    
- `<title>` داخل `<head>` قرار می‌گیرد.
    
- `<h1>` داخل `<body>` قرار می‌گیرد.
    

مثال استفاده هم‌زمان:

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <title>HTML Tutorial - Complete Guide</title>

</head>

<body>

    <h1>Welcome to HTML Tutorial</h1>

    <p>Learn HTML step by step.</p>

</body>

</html>
```

## **7. استفاده از JavaScript برای تغییر عنوان صفحه**

با استفاده از JavaScript می‌توان عنوان صفحه را در زمان اجرای برنامه تغییر داد.

برای این کار از ویژگی `document.title` استفاده می‌شود.

مثال:

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <title>Home Page</title>

</head>

<body>

    <h1>Welcome to My Website</h1>

    <button onclick="changeTitle()">
        Change Page Title
    </button>

    <script>

        function changeTitle() {

            document.title = "New Page Title";

        }

    </script>

</body>

</html>
```

در این مثال، با کلیک روی دکمه، عنوان صفحه از `Home Page` به `New Page Title` تغییر می‌کند.

روش دیگر استفاده از JavaScript:

```js
document.title = "JavaScript Tutorial";
```

برای دریافت عنوان فعلی صفحه:

```js
console.log(document.title);
```

برای مثال، اگر عنوان صفحه `HTML Tutorial` باشد، خروجی دستور بالا به شکل زیر خواهد بود:

```
HTML Tutorial
```

## **8. نکات مهم درباره تگ** `<title>`

- تگ `<title>` برای تعیین عنوان سند HTML استفاده می‌شود.
    
- این تگ باید داخل `<head>` قرار بگیرد.
    
- هر سند HTML باید یک عنوان مشخص داشته باشد.
    
- بهتر است در هر سند فقط یک تگ `<title>` وجود داشته باشد.
    
- محتوای آن معمولاً در Tab مرورگر نمایش داده می‌شود.
    
- عنوان صفحه ممکن است در نتایج موتورهای جستجو نمایش داده شود.
    
- عنوان در تاریخچه و Bookmark مرورگر نیز کاربرد دارد.
    
- متن عنوان مستقیماً داخل محتوای صفحه نمایش داده نمی‌شود.
    
- برای عنوان قابل مشاهده داخل صفحه از `<h1>` استفاده می‌شود.
    
- برای هر صفحه بهتر است عنوان اختصاصی و توصیفی تعریف شود.
    
- عنوان‌های بسیار طولانی ممکن است در نتایج جستجو کوتاه شوند.
    
- با استفاده از `document.title` می‌توان عنوان صفحه را با JavaScript تغییر داد.
    

## **9. نمونه کامل استفاده از تگ** `<title>`

در مثال زیر یک سند HTML با عنوان مناسب، اطلاعات متا و محتوای اصلی ایجاد شده است.

```html
<!DOCTYPE html>

<html lang="fa" dir="rtl">

<head>

    <!-- Character Encoding -->
    <meta charset="UTF-8">

    <!-- Responsive Design -->
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <!-- Page Description -->
    <meta name="description"
          content="آموزش کامل HTML از مقدماتی تا پیشرفته">

    <!-- Page Title -->
    <title>آموزش HTML - راهنمای کامل یادگیری HTML</title>

    <!-- External CSS -->
    <link rel="stylesheet" href="style.css">

</head>

<body>

    <header>

        <h1>آموزش HTML</h1>

        <p>
            به دوره آموزش زبان HTML خوش آمدید.
        </p>

    </header>

    <main>

        <section>

            <h2>معرفی HTML</h2>

            <p>
                HTML زبان استاندارد برای ساختاردهی صفحات وب است.
            </p>

        </section>

    </main>

</body>

</html>
```

در این مثال، تگ `<title>` عنوان کلی سند را مشخص می‌کند، درحالی‌که تگ `<h1>` عنوان اصلی قابل مشاهده در محتوای صفحه را نمایش می‌دهد.

---
