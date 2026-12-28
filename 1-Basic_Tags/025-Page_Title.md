# **فصل 25 - HTML Page Title**

## **1. مقدمه**

هر صفحه وب معمولاً یک عنوان دارد که موضوع و محتوای آن صفحه را مشخص می‌کند.

برای مثال، وقتی یک وب‌سایت را در مرورگر باز می‌کنید، عنوان آن معمولاً در قسمت بالای پنجره یا روی Tab مرورگر نمایش داده می‌شود.

در HTML برای تعیین عنوان صفحه از عنصر `<title>` استفاده می‌کنیم.

عنوان صفحه یکی از بخش‌های مهم ساختار HTML است و علاوه بر مرورگر، در مواردی مانند Bookmarkها و نتایج موتورهای جست‌وجو نیز کاربرد دارد.

در این فصل یاد می‌گیریم:

- چگونه برای یک صفحه HTML عنوان تعریف کنیم.
    
- عنصر `<title>` در کدام بخش سند قرار می‌گیرد.
    
- چه تفاوتی بین Page Title و Heading وجود دارد.
    
- چگونه عنوان مناسب برای صفحات وب بنویسیم.
    
- عنوان صفحه چه تأثیری بر SEO و تجربه کاربری دارد.
    

## **2. عنصر Title چیست؟**

عنصر `<title>` عنوان یک سند HTML را مشخص می‌کند.

این عنصر داخل بخش `<head>` قرار می‌گیرد و محتوای آن یک متن ساده است.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>HTML Tutorial</title>
</head>
<body>

    <h1>Welcome to HTML</h1>

    <p>This is an HTML tutorial.</p>

</body>
</html>
```

در این مثال:

- عنوان صفحه برابر `HTML Tutorial` است.
    
- این عنوان داخل `<head>` قرار گرفته است.
    
- محتوای اصلی صفحه داخل `<body>` قرار دارد.
    

**نکته:** عنصر `<title>` محتوای قابل مشاهده داخل صفحه نیست؛ بلکه عنوان سند را برای مرورگر و سایر سرویس‌ها تعریف می‌کند.

## **3. محل قرارگیری Title**

عنصر `<title>` باید داخل عنصر `<head>` قرار بگیرد.

ساختار صحیح:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>
</head>
<body>

    <h1>Welcome</h1>

</body>
</html>
```

ساختار کلی:

```
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <!-- Page Content -->
</body>
</html>
```

تفاوت بخش‌ها:

|عنصر|کاربرد|
|---|---|
|`<html>`|ریشه سند HTML|
|`<head>`|نگهداری اطلاعات و تنظیمات سند|
|`<title>`|تعریف عنوان سند|
|`<body>`|نگهداری محتوای قابل مشاهده صفحه|

**نکته:** هر سند HTML باید یک عنوان مشخص و معنادار داشته باشد. در یک سند معتبر، نباید چند عنصر `<title>` تعریف کنید.

## **4. کاربردهای Page Title**

عنوان صفحه در بخش‌های مختلفی استفاده می‌شود.

### **4.1. نمایش در Browser Tab**

یکی از کاربردهای اصلی Title نمایش عنوان صفحه در Tab مرورگر است.

```
<head>
    <title>HTML Learning</title>
</head>
```

مرورگر از این عنوان برای شناسایی صفحه استفاده می‌کند.

### **4.2. نمایش در Browser Title Bar**

در برخی مرورگرها یا محیط‌های دسکتاپ، عنوان صفحه در نوار عنوان مرورگر (Title Bar) نیز نمایش داده می‌شود.

### **4.3. نمایش در Bookmarks**

وقتی کاربر صفحه‌ای را به Bookmarks اضافه می‌کند، عنوان صفحه می‌تواند به‌عنوان نام پیش‌فرض آن Bookmark استفاده شود.

بنابراین عنوان باید کوتاه، واضح و قابل تشخیص باشد.

### **4.4. نمایش در Search Engine Results**

موتورهای جست‌وجو ممکن است از محتوای `<title>` برای ساخت عنوان قابل کلیک صفحه در نتایج جست‌وجو استفاده کنند.

برای مثال:

```
<head>
    <title>HTML Tutorial for Beginners</title>
</head>
```

این عنوان می‌تواند به موتور جست‌وجو کمک کند تا موضوع صفحه را بهتر تشخیص دهد.

**نکته:** موتورهای جست‌وجو همیشه دقیقاً همان متن `<title>` را نمایش نمی‌دهند و ممکن است بر اساس محتوای صفحه، عبارت دیگری را انتخاب کنند.

## **5. نوشتن یک Title مناسب**

عنوان صفحه باید محتوای واقعی صفحه را به‌درستی توصیف کند.

یک عنوان مناسب باید ویژگی‌های زیر را داشته باشد:

- توصیفی و معنادار باشد.
    
- موضوع اصلی صفحه را مشخص کند.
    
- مختصر و قابل خواندن باشد.
    
- برای هر صفحه تا حد امکان منحصربه‌فرد باشد.
    
- از تکرار غیرضروری کلمات کلیدی جلوگیری کند.
    
- با محتوای واقعی صفحه هماهنگ باشد.
    

### **5.1. عنوان نامناسب**

```
<title>Page</title>
```

مشکل: مشخص نیست صفحه درباره چه موضوعی است.

### **5.2. عنوان بهتر**

```
<title>HTML Tutorial</title>
```

موضوع صفحه مشخص‌تر شده است.

### **5.3. عنوان توصیفی‌تر**

```
<title>HTML Tutorial for Beginners - Web Development</title>
```

این عنوان موضوع صفحه و مخاطب آن را بهتر معرفی می‌کند.

### **5.4. استفاده از نام وب‌سایت**

در پروژه‌های واقعی می‌توان نام وب‌سایت یا برند را نیز در عنوان قرار داد.

```
<title>HTML Tutorial | Code Academy</title>
```

در این مثال:

- `HTML Tutorial` موضوع صفحه است.
    
- `Code Academy` نام وب‌سایت است.
    

این روش می‌تواند به شناسایی بهتر صفحات یک وب‌سایت کمک کند.

## **6. تفاوت Title و Heading**

یکی از اشتباهات رایج در HTML، یکسان در نظر گرفتن `<title>` و Headingها مانند `<h1>` است.

این دو عنصر کاربرد متفاوتی دارند.

### **6.1. عنصر Title**

عنوان سند را مشخص می‌کند و داخل `<head>` قرار می‌گیرد.

```
<head>
    <title>HTML Tutorial</title>
</head>
```

### **6.2. عنصر H1**

عنوان اصلی محتوای قابل مشاهده صفحه را مشخص می‌کند و داخل `<body>` قرار می‌گیرد.

```
<body>
    <h1>Learn HTML from Zero</h1>
</body>
```

### **6.3. مقایسه**

|ویژگی|`<title>`|`<h1>`|
|---|---|---|
|محل قرارگیری|داخل `<head>`|معمولاً داخل `<body>`|
|کاربرد|عنوان سند|عنوان اصلی محتوا|
|نمایش در صفحه|معمولاً خیر|بله|
|استفاده در Tab مرورگر|بله|خیر|
|استفاده در SEO|بله|به درک ساختار محتوا کمک می‌کند|
|تعداد پیشنهادی|یک عنوان برای هر سند|متناسب با ساختار محتوا|

مثال ترکیبی:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>CSS Tutorial for Beginners</title>
</head>
<body>

    <h1>Learn CSS from Zero</h1>

    <p>
        CSS is used to style HTML documents.
    </p>

</body>
</html>
```

در این مثال عنوان مرورگر و عنوان محتوای صفحه متفاوت هستند، اما هر دو یک موضوع را توصیف می‌کنند.

## **7. مباحث تکمیلی و کاربردی**

### **7.1. تفاوت Title و Meta Description**

این دو مفهوم در SEO اهمیت دارند، اما وظایف متفاوتی دارند.

**Title**

عنوان اصلی سند HTML را مشخص می‌کند.

```
<title>HTML Tutorial for Beginners</title>
```

**Meta Description**

توضیح کوتاهی درباره محتوای صفحه ارائه می‌دهد.

```
<meta
    name="description"
    content="Learn HTML step by step with practical examples and exercises."
>
```

مثال کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>HTML Tutorial for Beginners</title>

    <meta
        name="description"
        content="Learn HTML step by step with practical examples."
    >
</head>
<body>

    <h1>HTML Tutorial</h1>

</body>
</html>
```

مقایسه:

|ویژگی|Title|Meta Description|
|---|---|---|
|وظیفه|عنوان صفحه|توضیح صفحه|
|عنصر HTML|`<title>`|`<meta>`|
|محل قرارگیری|`<head>`|`<head>`|
|نمایش در Tab|بله|خیر|
|کاربرد در SEO|مهم|می‌تواند در Snippet نتایج جست‌وجو استفاده شود|

**نکته:** موتورهای جست‌وجو ممکن است به‌جای Meta Description، بخشی از محتوای صفحه را در نتایج نمایش دهند.

### **7.2. عنوان منحصربه‌فرد برای هر صفحه**

در یک وب‌سایت چندصفحه‌ای بهتر است هر صفحه عنوان مخصوص خود را داشته باشد.

مثال:

```
<!-- index.html -->
<title>Home | My Website</title>
```

```
<!-- about.html -->
<title>About Us | My Website</title>
```

```
<!-- contact.html -->
<title>Contact Us | My Website</title>
```

مزایا:

- تشخیص راحت‌تر صفحات در Tabهای مرورگر.
    
- شناسایی بهتر صفحات در Bookmarks.
    
- کمک به موتورهای جست‌وجو برای درک موضوع هر صفحه.
    
- جلوگیری از ابهام در عنوان صفحات مختلف.
    

### **7.3. طول مناسب Title**

عنوان صفحه باید به اندازه‌ای باشد که موضوع آن را به‌خوبی منتقل کند.

عنوان خیلی کوتاه:

```
<title>HTML</title>
```

عنوان بیش از حد طولانی:

```
<title>
    The Complete and Ultimate HTML Tutorial for Every Beginner
    Who Wants to Learn All HTML Concepts and Become a Professional
</title>
```

عنوان مناسب‌تر:

```
<title>HTML Tutorial for Beginners | Web Development</title>
```

**نکته:** محدودیت ثابت و قطعی برای تعداد کاراکترهای Title وجود ندارد. موتورهای جست‌وجو ممکن است عنوان‌های طولانی را متناسب با فضای نمایش کوتاه کنند.

### **7.4. استفاده صحیح از کلمات کلیدی**

عنوان صفحه می‌تواند شامل کلمه کلیدی اصلی (Primary Keyword) باشد.

مثال:

```
<title>Python Tutorial for Beginners</title>
```

در این مثال:

- موضوع اصلی: Python
    
- مخاطب: Beginners
    

از تکرار غیرطبیعی کلمات کلیدی خودداری کنید.

مثال نامناسب:

```
<title>
    HTML Tutorial HTML Course HTML Learning HTML Guide
</title>
```

مثال بهتر:

```
<title>HTML Tutorial: Learn Web Development</title>
```

### **7.5. استفاده از نام برند**

در وب‌سایت‌های حرفه‌ای می‌توان نام برند را به انتهای عنوان اضافه کرد.

```
<title>JavaScript Tutorial | Code Academy</title>
```

یک الگوی رایج برای وب‌سایت‌ها:

```
Page Topic | Website Name
```

مثال:

```
About Us | My Website
```

یا:

```
HTML Tutorial | Frontend Academy
```

این الگو اجباری نیست؛ مهم این است که عنوان برای کاربر واضح و مفید باشد.

### **7.6. استفاده از زبان فارسی در Title**

عنوان صفحه می‌تواند فارسی باشد.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">

    <title>آموزش HTML از مقدماتی تا پیشرفته</title>
</head>
<body>

    <h1>آموزش HTML</h1>

</body>
</html>
```

نکات:

- برای سند فارسی از `lang="fa"` استفاده کنید.
    
- برای جهت نوشتار راست‌به‌چپ از `dir="rtl"` استفاده کنید.
    
- عنوان باید با محتوای واقعی صفحه هماهنگ باشد.
    
- استفاده از زبان فارسی در Title مشکلی ندارد.
    

### **7.7. تغییر Title با JavaScript**

عنوان صفحه علاوه بر HTML، با JavaScript نیز قابل تغییر است.

برای این کار از ویژگی `document.title` استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Original Title</title>
</head>
<body>

    <h1>JavaScript Title Example</h1>

    <button onclick="changeTitle()">
        Change Title
    </button>

    <script>
        function changeTitle() {
            document.title = "New Page Title";
        }
    </script>

</body>
</html>
```

در این مثال با کلیک روی دکمه، عنوان صفحه تغییر می‌کند.

روش مستقیم:

```
document.title = "My New Title";
```

دریافت عنوان فعلی:

```
console.log(document.title);
```

این قابلیت در برنامه‌های تک‌صفحه‌ای (Single Page Applications) نیز کاربرد دارد؛ برای مثال زمانی که کاربر بین بخش‌های مختلف برنامه جابه‌جا می‌شود.

### **7.8. Title و SEO**

SEO مخفف Search Engine Optimization و به معنای بهینه‌سازی برای موتورهای جست‌وجو است.

Title یکی از اطلاعات مهم صفحه برای موتورهای جست‌وجو محسوب می‌شود.

عنوان مناسب می‌تواند به موارد زیر کمک کند:

- معرفی موضوع صفحه به موتور جست‌وجو.
    
- نمایش عنوان مرتبط در نتایج جست‌وجو.
    
- کمک به کاربر برای تشخیص ارتباط نتیجه با جست‌وجوی خود.
    
- افزایش احتمال انتخاب نتیجه مناسب توسط کاربر.
    

مثال:

```
<title>HTML Images Tutorial - Responsive Images</title>
```

این عنوان موضوع صفحه را به شکل مشخص معرفی می‌کند.

**نکته مهم:** Title به‌تنهایی رتبه صفحه را تعیین نمی‌کند. کیفیت محتوا، تجربه کاربری، ساختار صفحه، عملکرد سایت و عوامل متعدد دیگری نیز در SEO تأثیر دارند.

### **7.9. عنوان صفحه در وب‌سایت‌های چندبخشی**

در پروژه‌های بزرگ، بهتر است یک الگوی مشخص برای عنوان صفحات تعریف شود.

مثال:

| صفحه | Title |  
|---|---|  
| صفحه اصلی | `Home | My Website` |  
| درباره ما | `About Us | My Website` |  
| تماس با ما | `Contact | My Website` |  
| آموزش HTML | `HTML Tutorial | My Website` |  
| آموزش CSS | `CSS Tutorial | My Website` |

این کار باعث ایجاد نظم و یکپارچگی در عنوان صفحات می‌شود.

### **7.10. بررسی Title در Developer Tools**

برای بررسی عنوان صفحه می‌توانید از Developer Tools مرورگر استفاده کنید.

روش اول:

- صفحه را باز کنید.
    
- کلید `F12` را فشار دهید.
    
- بخش Elements را باز کنید.
    
- عنصر `<head>` را پیدا کنید.
    
- عنصر `<title>` را بررسی کنید.
    

روش دوم با JavaScript:

```
console.log(document.title);
```

روش سوم:

```
console.log(
    document.querySelector("title").textContent
);
```

هر دو روش می‌توانند متن عنوان صفحه را دریافت کنند.

## **8. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: قرار دادن Title داخل Body**

کد نامناسب:

```
<body>
    <title>My Website</title>
</body>
```

کد صحیح:

```
<head>
    <title>My Website</title>
</head>
```

### **اشتباه 2: استفاده از عنوان عمومی**

کد نامناسب:

```
<title>Document</title>
```

کد بهتر:

```
<title>HTML Tutorial for Beginners</title>
```

### **اشتباه 3: یکسان بودن Title تمام صفحات**

اگر تمام صفحات یک وب‌سایت عنوان یکسان داشته باشند، تشخیص آن‌ها برای کاربران و موتورهای جست‌وجو دشوارتر می‌شود.

### **اشتباه 4: اشتباه گرفتن Title با H1**

کد نامناسب:

```
<body>
    <title>HTML Tutorial</title>
</body>
```

کد صحیح:

```
<head>
    <title>HTML Tutorial</title>
</head>

<body>
    <h1>Learn HTML</h1>
</body>
```

### **اشتباه 5: عنوان نامرتبط با محتوا**

اگر عنوان صفحه درباره HTML باشد، اما محتوای آن درباره CSS باشد، کاربر و موتور جست‌وجو با اطلاعات متناقض مواجه می‌شوند.

### **اشتباه 6: تکرار بیش از حد کلمات کلیدی**

استفاده غیرطبیعی از کلمات کلیدی نه‌تنها عنوان را ناخوانا می‌کند، بلکه می‌تواند تجربه کاربری را نیز کاهش دهد.

### **اشتباه 7: فراموش کردن Title**

هر صفحه HTML باید عنوانی مشخص و متناسب با محتوای خود داشته باشد.

## **9. نکات کلیدی (Key Notes)**

- عنصر `<title>` عنوان سند HTML را مشخص می‌کند.
    
- `<title>` باید داخل `<head>` قرار بگیرد.
    
- عنوان صفحه معمولاً در Browser Tab نمایش داده می‌شود.
    
- عنوان می‌تواند در Bookmarks استفاده شود.
    
- موتورهای جست‌وجو ممکن است از Title برای نمایش عنوان نتیجه جست‌وجو استفاده کنند.
    
- هر صفحه بهتر است Title منحصربه‌فرد داشته باشد.
    
- عنوان باید کوتاه، دقیق و توصیفی باشد.
    
- `<title>` با `<h1>` متفاوت است.
    
- برای توضیح کوتاه صفحه از Meta Description استفاده می‌شود.
    
- می‌توان با JavaScript و `document.title` عنوان صفحه را تغییر داد.
    
- عنوان مناسب یکی از بخش‌های مهم بهینه‌سازی SEO است.
    
- عنوان طولانی ممکن است در نتایج جست‌وجو کوتاه شود.
    

## **10. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Page Title|عنوان صفحه|
|Title Element|عنصر عنوان|
|Browser Tab|زبانه مرورگر|
|Title Bar|نوار عنوان|
|Bookmark|نشانک|
|Heading|عنوان محتوایی|
|Search Engine|موتور جست‌وجو|
|SEO|بهینه‌سازی موتور جست‌وجو|
|Meta Description|توضیحات متا|
|Primary Keyword|کلمه کلیدی اصلی|
|Unique Title|عنوان منحصربه‌فرد|
|Browser History|تاریخچه مرورگر|
|Developer Tools|ابزارهای توسعه‌دهنده|
|DOM|مدل شیء سند|
|document.title|ویژگی عنوان سند در JavaScript|
|SPA|برنامه تک‌صفحه‌ای|
|Search Result|نتیجه جست‌وجو|
|Snippet|بخش خلاصه نتیجه جست‌وجو|
|Search Intent|هدف جست‌وجوی کاربر|

## **11. تمرین‌ها (Exercises)**

### **تمرین 1: Title ساده**

یک صفحه HTML بسازید که عنوان آن `My First Website` باشد.

### **تمرین 2: عنوان فارسی**

برای یک صفحه آموزشی HTML یک عنوان فارسی مناسب تعریف کنید.

### **تمرین 3: Title و H1**

صفحه‌ای بسازید که:

- Title آن `CSS Tutorial for Beginners` باشد.
    
- عنوان اصلی محتوای آن `Learn CSS` باشد.
    

### **تمرین 4: چند صفحه**

برای صفحات زیر عنوان‌های منحصربه‌فرد تعریف کنید:

- Home
    
- About Us
    
- Contact Us
    
- Services
    

### **تمرین 5: Meta Description**

یک صفحه HTML بسازید که دارای Title و Meta Description مناسب باشد.

### **تمرین 6: عنوان SEO Friendly**

برای یک مقاله با موضوع آموزش JavaScript یک عنوان مناسب و توصیفی بنویسید.

### **تمرین 7: اصلاح عنوان**

عنوان زیر را به شکل بهتری بازنویسی کنید:

```
<title>HTML HTML HTML Tutorial HTML Course</title>
```

### **تمرین 8: JavaScript**

برنامه‌ای بنویسید که با کلیک روی یک دکمه، عنوان صفحه از `Home` به `Dashboard` تغییر کند.

### **تمرین 9: دریافت Title**

با JavaScript عنوان فعلی صفحه را دریافت کرده و در Console نمایش دهید.

### **تمرین 10: رفع اشکال**

کد زیر را اصلاح کنید:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
</head>
<body>

    <title>My Website</title>

    <h1>Welcome</h1>

</body>
</html>
```

### **تمرین 11: تحلیل**

توضیح دهید چرا Title و H1 نباید به‌عنوان دو عنصر یکسان در نظر گرفته شوند.

### **تمرین 12: پروژه چندصفحه‌ای**

برای یک وب‌سایت آموزشی شامل صفحات Home، HTML، CSS و JavaScript، عنوان‌های مناسب و منحصربه‌فرد طراحی کنید.

## **12. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Website</title>
</head>
<body>

    <h1>Welcome</h1>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<title>آموزش HTML از مقدماتی تا پیشرفته</title>
```

### **پاسخ تمرین 3**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>CSS Tutorial for Beginners</title>
</head>
<body>

    <h1>Learn CSS</h1>

</body>
</html>
```

### **پاسخ تمرین 4**

```
<!-- Home -->
<title>Home | My Website</title>

<!-- About Us -->
<title>About Us | My Website</title>

<!-- Contact Us -->
<title>Contact Us | My Website</title>

<!-- Services -->
<title>Our Services | My Website</title>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>HTML Tutorial for Beginners</title>

    <meta
        name="description"
        content="Learn HTML with simple explanations and practical examples."
    >
</head>
<body>

    <h1>HTML Tutorial</h1>

</body>
</html>
```

### **پاسخ تمرین 6**

```
<title>JavaScript Tutorial for Beginners | Web Development</title>
```

### **پاسخ تمرین 7**

نسخه پیشنهادی:

```
<title>HTML Tutorial for Beginners</title>
```

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Home</title>
</head>
<body>

    <h1>My Dashboard</h1>

    <button onclick="changeTitle()">
        Change Title
    </button>

    <script>
        function changeTitle() {
            document.title = "Dashboard";
        }
    </script>

</body>
</html>
```

### **پاسخ تمرین 9**

```
console.log(document.title);
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>
</head>
<body>

    <h1>Welcome</h1>

</body>
</html>
```

### **پاسخ تمرین 11**

`<title>` عنوان سند را مشخص می‌کند و در بخش `<head>` قرار می‌گیرد؛ اما `<h1>` عنوان اصلی محتوای قابل مشاهده صفحه است و داخل `<body>` قرار می‌گیرد.

### **پاسخ تمرین 12**

```
<!-- index.html -->
<title>Home | Learning Website</title>
```

```
<!-- html.html -->
<title>HTML Tutorial | Learning Website</title>
```

```
<!-- css.html -->
<title>CSS Tutorial | Learning Website</title>
```

```
<!-- javascript.html -->
<title>JavaScript Tutorial | Learning Website</title>
```

## **13. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<title>` در HTML چه کاربردی دارد؟
    
2. عنصر `<title>` باید در کدام بخش سند قرار بگیرد؟
    
3. آیا Title داخل محتوای قابل مشاهده صفحه نمایش داده می‌شود؟
    
4. عنوان صفحه در کدام قسمت مرورگر نمایش داده می‌شود؟
    
5. Title چه کاربردی در Bookmarks دارد؟
    
6. Title چه تأثیری بر SEO دارد؟
    
7. چرا هر صفحه باید عنوان منحصربه‌فرد داشته باشد؟
    
8. تفاوت `<title>` و `<h1>` چیست؟
    
9. تفاوت Title و Meta Description چیست؟
    
10. چه ویژگی‌هایی یک Title مناسب را مشخص می‌کنند؟
    
11. آیا طول مشخص و ثابتی برای Title وجود دارد؟
    
12. چرا نباید کلمات کلیدی را بیش از حد در Title تکرار کنیم؟
    
13. چگونه می‌توان نام برند را به Title اضافه کرد؟
    
14. آیا می‌توان از زبان فارسی در Title استفاده کرد؟
    
15. ویژگی `document.title` در JavaScript چه کاربردی دارد؟
    
16. چگونه می‌توان عنوان صفحه را با JavaScript تغییر داد؟
    
17. چگونه می‌توان عنوان فعلی صفحه را در Console نمایش داد؟
    
18. آیا موتور جست‌وجو همیشه متن دقیق Title را نمایش می‌دهد؟
    
19. چرا استفاده از عنوان عمومی مانند `Document` مناسب نیست؟
    
20. چه رابطه‌ای بین عنوان صفحه و تجربه کاربری وجود دارد؟
    

## **14. خلاصه فصل (Summary)**

در این فصل با عنصر `<title>` و نقش آن در ساختار صفحات HTML آشنا شدیم.

مهم‌ترین مفاهیم:

|مفهوم|کاربرد|
|---|---|
|`<title>`|تعریف عنوان سند|
|`<head>`|محل قرارگیری Title|
|`<h1>`|عنوان اصلی محتوای صفحه|
|Meta Description|توضیح کوتاه صفحه|
|SEO|بهینه‌سازی برای موتورهای جست‌وجو|
|`document.title`|دریافت یا تغییر عنوان صفحه با JavaScript|

**نتیجه:** عنصر `<title>` یکی از اجزای مهم هر سند HTML است. یک عنوان مناسب باید محتوای صفحه را به‌درستی معرفی کند، برای کاربر قابل فهم باشد و به موتورهای جست‌وجو در شناخت موضوع صفحه کمک کند.

# **پایان فصل 25 - HTML Page Title**