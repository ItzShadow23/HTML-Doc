# **فصل 19 - HTML Link Bookmarks (نشانک‌ها و لینک به بخش‌های صفحه)**

## **1. مقدمه**

گاهی یک صفحه وب طولانی است و محتوای زیادی دارد. در چنین شرایطی، کاربر برای رسیدن به بخش موردنظر خود باید صفحه را به سمت بالا یا پایین پیمایش (Scroll) کند.

HTML قابلیتی به نام Bookmark دارد که به ما اجازه می‌دهد برای بخش‌های مختلف یک صفحه، مقصد مشخصی تعریف کنیم و با استفاده از لینک‌ها مستقیماً به آن بخش‌ها برویم.

برای مثال، فرض کنید یک مقاله آموزشی شامل 10 فصل است. می‌توانیم در ابتدای صفحه یک فهرست مطالب ایجاد کنیم تا کاربر با کلیک روی نام هر فصل، مستقیماً به همان قسمت منتقل شود.

**کاربردهای Bookmark در HTML:**

- ایجاد فهرست مطالب برای مقاله‌های طولانی.
    
- ساخت Navigation داخلی برای صفحات طولانی.
    
- انتقال سریع به بخش مشخصی از یک صفحه.
    
- ایجاد لینک به بخش مشخصی از صفحه‌ای دیگر.
    
- ساخت دکمه بازگشت به ابتدای صفحه.
    
- ایجاد ساختار مناسب برای مستندات آموزشی و راهنماها.
    

برای ایجاد Bookmark در HTML از ترکیب ویژگی `id` و ویژگی `href` استفاده می‌کنیم.

## **2. HTML Bookmark چیست؟**

Bookmark در HTML به یک موقعیت مشخص در صفحه اشاره می‌کند که می‌توان با استفاده از یک لینک به آن منتقل شد.

برای ساخت Bookmark به 2 مرحله نیاز داریم:

1. تعیین مقصد با استفاده از ویژگی `id`.
    
2. ایجاد لینک به مقصد با استفاده از ویژگی `href` و علامت `#`.
    

### **2.1. ایجاد Bookmark با ویژگی id**

ابتدا باید به عنصری که می‌خواهیم مقصد لینک باشد، یک `id` اختصاص دهیم.

```
<h2 id="chapter-1">Chapter 1</h2>
```

در این مثال:

- `h2` عنوان فصل است.
    
- `id` یک شناسه منحصربه‌فرد برای عنصر تعریف می‌کند.
    
- `chapter-1` مقدار شناسه است.
    

با این کار، عنصر موردنظر به یک مقصد قابل ارجاع در صفحه تبدیل می‌شود.

### **2.2. ایجاد لینک به Bookmark**

پس از تعیین مقصد، می‌توانیم با استفاده از تگ `<a>` به آن لینک بدهیم.

```
<a href="#chapter-1">
    Go to Chapter 1
</a>
```

در این مثال:

- `href` مقصد لینک را مشخص می‌کند.
    
- `#` نشان‌دهنده ارجاع به یک Fragment در URL است.
    
- `chapter-1` شناسه مقصد است.
    

با کلیک روی لینک، مرورگر صفحه را به موقعیتی منتقل می‌کند که عنصر دارای `id="chapter-1"` در آن قرار دارد.

### **2.3. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Bookmarks</title>
</head>
<body>

    <h1>HTML Tutorial</h1>

    <a href="#chapter-1">
        Go to Chapter 1
    </a>

    <br>

    <a href="#chapter-2">
        Go to Chapter 2
    </a>

    <br>

    <h2 id="chapter-1">Chapter 1</h2>
    <p>This is the first chapter.</p>

    <h2 id="chapter-2">Chapter 2</h2>
    <p>This is the second chapter.</p>

</body>
</html>
```

در این مثال:

- دو Bookmark با شناسه‌های `chapter-1` و `chapter-2` ایجاد کرده‌ایم.
    
- دو لینک برای دسترسی به آن‌ها ساخته‌ایم.
    
- با کلیک روی هر لینک، مرورگر به بخش مربوطه منتقل می‌شود.
    

## **3. ساختار و Syntax لینک‌های Bookmark**

ساختار کلی ایجاد Bookmark به شکل زیر است:

### **3.1. تعریف مقصد**

```
<element id="bookmark-name">
    Content
</element>
```

مثال:

```
<h2 id="about">
    About Us
</h2>
```

### **3.2. ایجاد لینک به مقصد**

```
<a href="#bookmark-name">
    Link Text
</a>
```

مثال:

```
<a href="#about">
    Go to About
</a>
```

### **3.3. اجزای ساختار**

|بخش|کاربرد|
|---|---|
|`id`|تعیین شناسه مقصد|
|`bookmark-name`|نام شناسه مقصد|
|`href`|مشخص کردن مقصد لینک|
|`#`|اشاره به یک Fragment|
|`Link Text`|متن قابل مشاهده لینک|

**نکته مهم:** مقدار بعد از `#` باید با مقدار `id` مقصد مطابقت داشته باشد.

مثال صحیح:

```
<h2 id="contact">Contact</h2>

<a href="#contact">Go to Contact</a>
```

مثال اشتباه:

```
<h2 id="contact">Contact</h2>

<a href="#about">Go to Contact</a>
```

در مثال اشتباه، لینکی به شناسه `about` ایجاد شده است؛ درحالی‌که چنین شناسه‌ای در صفحه وجود ندارد.

## **4. لینک به بخش مشخصی از همان صفحه**

یکی از رایج‌ترین کاربردهای Bookmark، ایجاد لینک‌های داخلی (Internal Page Links) است.

این لینک‌ها کاربر را بدون باز کردن صفحه جدید، به بخش دیگری از همان صفحه منتقل می‌کنند.

### **4.1. مثال فهرست مطالب**

فرض کنید یک مقاله آموزشی شامل 4 بخش باشد.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Guide</title>
</head>
<body>

    <h1>HTML Guide</h1>

    <h2>Table of Contents</h2>

    <ul>
        <li><a href="#introduction">Introduction</a></li>
        <li><a href="#elements">HTML Elements</a></li>
        <li><a href="#attributes">HTML Attributes</a></li>
        <li><a href="#conclusion">Conclusion</a></li>
    </ul>

    <h2 id="introduction">Introduction</h2>
    <p>Introduction to HTML.</p>

    <h2 id="elements">HTML Elements</h2>
    <p>Learn about HTML Elements.</p>

    <h2 id="attributes">HTML Attributes</h2>
    <p>Learn about HTML Attributes.</p>

    <h2 id="conclusion">Conclusion</h2>
    <p>Final notes about HTML.</p>

</body>
</html>
```

در این مثال:

- یک فهرست مطالب ایجاد شده است.
    
- هر آیتم فهرست به یک بخش مشخص لینک دارد.
    
- هر بخش دارای یک `id` منحصربه‌فرد است.
    
- با کلیک روی هر آیتم، مرورگر به بخش مربوطه منتقل می‌شود.
    

### **4.2. استفاده از عناصر معنایی HTML**

برای ساختاردهی بهتر فهرست مطالب می‌توانیم از عناصر معنایی (Semantic Elements) استفاده کنیم.

```
<nav aria-label="Table of Contents">

    <h2>Table of Contents</h2>

    <ul>
        <li><a href="#introduction">Introduction</a></li>
        <li><a href="#html-elements">HTML Elements</a></li>
        <li><a href="#html-attributes">HTML Attributes</a></li>
    </ul>

</nav>

<main>

    <section id="introduction">
        <h2>Introduction</h2>
        <p>Introduction content.</p>
    </section>

    <section id="html-elements">
        <h2>HTML Elements</h2>
        <p>Elements content.</p>
    </section>

    <section id="html-attributes">
        <h2>HTML Attributes</h2>
        <p>Attributes content.</p>
    </section>

</main>
```

در این مثال:

- `<nav>` برای مشخص کردن بخش Navigation استفاده شده است.
    
- `<main>` محتوای اصلی صفحه را مشخص می‌کند.
    
- `<section>` هر بخش مستقل از محتوا را مشخص می‌کند.
    
- `aria-label` توضیحی برای شناسایی Navigation توسط فناوری‌های کمکی ارائه می‌دهد.
    

## **5. لینک به Bookmark در یک صفحه دیگر**

Bookmark فقط برای جابه‌جایی در همان صفحه نیست. می‌توانیم از یک صفحه HTML به بخش مشخصی از صفحه دیگر نیز لینک بدهیم.

برای این کار، آدرس صفحه مقصد را به همراه `#id` در ویژگی `href` قرار می‌دهیم.

### **5.1. Syntax**

```
<a href="page.html#bookmark-name">
    Link Text
</a>
```

### **5.2. مثال**

فرض کنید ساختار پروژه به شکل زیر باشد:

```
website/
│
├── index.html
│
└── html-guide.html
```

در فایل `html-guide.html`:

```
<h2 id="chapter-4">
    Chapter 4
</h2>

<p>
    This is Chapter 4 content.
</p>
```

در فایل `index.html`:

```
<a href="html-guide.html#chapter-4">
    Go to Chapter 4
</a>
```

با کلیک روی لینک:

1. مرورگر فایل `html-guide.html` را باز می‌کند.
    
2. شناسه `chapter-4` را در صفحه مقصد پیدا می‌کند.
    
3. صفحه را به موقعیت آن عنصر منتقل می‌کند.
    

### **5.3. استفاده از مسیر نسبی**

فرض کنید ساختار پروژه کمی پیچیده‌تر باشد:

```
website/
│
├── index.html
│
├── pages/
│   └── about.html
│
└── articles/
    └── html-guide.html
```

در فایل `index.html` می‌توانیم بنویسیم:

```
<a href="articles/html-guide.html#chapter-4">
    Read Chapter 4
</a>
```

در فایل `about.html` نیز می‌توانیم به همان مقصد لینک بدهیم:

```
<a href="../articles/html-guide.html#chapter-4">
    Read Chapter 4
</a>
```

**نکته:** مسیر فایل و شناسه مقصد دو بخش مستقل از URL هستند. ابتدا باید مسیر صحیح صفحه را مشخص کنیم و سپس با `#` به شناسه مقصد اشاره کنیم.

## **6. لینک بازگشت به ابتدای صفحه (Back to Top)**

یکی از کاربردهای مفید Bookmark، ایجاد لینک بازگشت به بالای صفحه است.

برای این کار، کافی است به یک عنصر در ابتدای صفحه `id` بدهیم و از بخش‌های پایین صفحه به آن لینک ایجاد کنیم.

### **6.1. روش اول: استفاده از id**

در ابتدای صفحه:

```
<body>

    <header id="top">
        <h1>My Website</h1>
    </header>

    <main>
        <h2>Article</h2>

        <p>Article content...</p>

        <a href="#top">
            Back to Top
        </a>
    </main>

</body>
```

در این مثال:

- عنصر `header` دارای شناسه `top` است.
    
- لینک `href="#top"` به ابتدای صفحه اشاره می‌کند.
    

### **6.2. روش دوم: استفاده از Fragment خالی**

در HTML می‌توانیم با استفاده از `href="#"` به ابتدای صفحه برویم.

```
<a href="#">
    Back to Top
</a>
```

با این حال، استفاده از یک شناسه مشخص مانند `#top` معمولاً واضح‌تر و قابل کنترل‌تر است.

### **6.3. افزودن Scroll Behavior**

به‌صورت پیش‌فرض، جابه‌جایی به Bookmark معمولاً به شکل فوری انجام می‌شود.

با CSS می‌توانیم رفتار پیمایش را تغییر دهیم:

```
html {
    scroll-behavior: smooth;
}
```

در این حالت، هنگام کلیک روی لینک Bookmark، حرکت صفحه به مقصد به‌صورت نرم (Smooth Scrolling) انجام می‌شود.

نمونه کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Back to Top</title>

    <style>
        html {
            scroll-behavior: smooth;
        }

        section {
            min-height: 500px;
            padding: 20px;
        }
    </style>
</head>
<body>

    <header id="top">
        <h1>My Website</h1>
    </header>

    <main>

        <section>
            <h2>Section 1</h2>
            <p>Content of Section 1.</p>
        </section>

        <section>
            <h2>Section 2</h2>
            <p>Content of Section 2.</p>
        </section>

        <section>
            <h2>Section 3</h2>
            <p>Content of Section 3.</p>
        </section>

    </main>

    <a href="#top">
        Back to Top
    </a>

</body>
</html>
```

## **7. استفاده از Bookmark در Navigation**

می‌توانیم Bookmarkها را برای ساخت منوی Navigation داخلی یک صفحه استفاده کنیم.

این روش برای صفحات Landing Page، مستندات و وب‌سایت‌های آموزشی بسیار کاربردی است.

### **7.1. مثال Navigation داخلی**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Navigation Bookmarks</title>

    <style>
        html {
            scroll-behavior: smooth;
        }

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

        section {
            min-height: 400px;
            padding: 20px;
        }
    </style>
</head>
<body>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <main>

        <section id="home">
            <h1>Home</h1>
            <p>Welcome to our website.</p>
        </section>

        <section id="about">
            <h2>About</h2>
            <p>Information about our company.</p>
        </section>

        <section id="services">
            <h2>Services</h2>
            <p>Our services.</p>
        </section>

        <section id="contact">
            <h2>Contact</h2>
            <p>Contact information.</p>
        </section>

    </main>

</body>
</html>
```

در این مثال، تمام لینک‌های Navigation به بخش‌های مختلف همان صفحه اشاره می‌کنند.

## **8. نکات مهم درباره ویژگی id**

از آنجایی که Bookmarkها بر اساس ویژگی `id` ساخته می‌شوند، شناخت قوانین و محدودیت‌های این ویژگی اهمیت زیادی دارد.

### **8.1. یکتا بودن id**

مقدار `id` باید در یک سند HTML یکتا باشد.

اشتباه:

```
<h2 id="about">About Us</h2>

<h2 id="about">About Our Team</h2>
```

در این مثال، دو عنصر دارای یک `id` یکسان هستند.

روش صحیح:

```
<h2 id="about">About Us</h2>

<h2 id="team">About Our Team</h2>
```

### **8.2. حساسیت به حروف بزرگ و کوچک**

مقدار شناسه و Fragment باید دقیقاً با یکدیگر مطابقت داشته باشند.

مثال:

```
<h2 id="Chapter-1">Chapter 1</h2>

<a href="#Chapter-1">Go to Chapter 1</a>
```

در این مثال مقدارها با یکدیگر مطابقت دارند.

اما مثال زیر اشتباه است:

```
<h2 id="Chapter-1">Chapter 1</h2>

<a href="#chapter-1">Go to Chapter 1</a>
```

زیرا `Chapter-1` و `chapter-1` از نظر حروف بزرگ و کوچک متفاوت هستند.

### **8.3. انتخاب نام مناسب برای id**

بهتر است شناسه‌ها:

- معنادار باشند.
    
- کوتاه و قابل فهم باشند.
    
- با محتوای مقصد ارتباط داشته باشند.
    
- در یک صفحه تکراری نباشند.
    
- در نام‌گذاری آن‌ها از یک الگوی ثابت استفاده شود.
    

مثال مناسب:

```
<h2 id="html-elements">HTML Elements</h2>

<h2 id="html-attributes">HTML Attributes</h2>

<h2 id="html-comments">HTML Comments</h2>
```

### **8.4. استفاده از فاصله در id**

بهتر است برای مقدار `id` از فاصله استفاده نکنیم.

نام‌گذاری مناسب:

```
<h2 id="html-basics">HTML Basics</h2>
```

نام‌گذاری نامناسب:

```
<h2 id="html basics">HTML Basics</h2>
```

برای نام‌گذاری شناسه‌ها می‌توانیم از حروف، اعداد، خط تیره و زیرخط استفاده کنیم. همچنین `id` نباید خالی باشد و بهتر است با یک نام معنادار تعریف شود.

## **9. تفاوت id و class در Bookmark**

یکی از نکات مهم، تفاوت ویژگی‌های `id` و `class` است.

هر دو برای شناسایی عناصر HTML استفاده می‌شوند، اما کاربرد متفاوتی دارند.

### **9.1. ویژگی id**

ویژگی `id` یک شناسه برای یک عنصر مشخص ایجاد می‌کند.

```
<h2 id="about">About Us</h2>
```

می‌توانیم با استفاده از آن به عنصر لینک بدهیم:

```
<a href="#about">Go to About</a>
```

### **9.2. ویژگی class**

ویژگی `class` برای دسته‌بندی عناصر استفاده می‌شود و می‌تواند در چند عنصر تکرار شود.

```
<h2 class="section-title">About Us</h2>

<h2 class="section-title">Our Services</h2>
```

برای ایجاد Bookmark نمی‌توانیم مستقیماً از `class` به‌عنوان مقصد Fragment استفاده کنیم.

مثال نادرست:

```
<h2 class="about">About Us</h2>

<a href="#about">Go to About</a>
```

در این مثال، عنصر دارای `id="about"` نیست.

روش صحیح:

```
<h2 id="about" class="section-title">
    About Us
</h2>

<a href="#about">Go to About</a>
```

در این مثال:

- `id` برای شناسایی مقصد Bookmark استفاده شده است.
    
- `class` برای اعمال استایل CSS استفاده می‌شود.
    

## **10. Common Mistakes (اشتباهات رایج)**

### **10.1. فراموش کردن علامت**

اشتباه:

```
<h2 id="about">About</h2>

<a href="about">Go to About</a>
```

در این مثال، مرورگر `about` را به‌عنوان مقصد یک URL معمولی در نظر می‌گیرد، نه Fragment شناسه.

روش صحیح:

```
<a href="#about">Go to About</a>
```

### **10.2. یکسان نبودن id و href**

اشتباه:

```
<h2 id="contact">Contact</h2>

<a href="#about">Contact</a>
```

روش صحیح:

```
<h2 id="contact">Contact</h2>

<a href="#contact">Contact</a>
```

### **10.3. استفاده از id تکراری**

اشتباه:

```
<h2 id="chapter">Chapter 1</h2>

<h2 id="chapter">Chapter 2</h2>
```

روش صحیح:

```
<h2 id="chapter-1">Chapter 1</h2>

<h2 id="chapter-2">Chapter 2</h2>
```

### **10.4. استفاده از class به‌جای id**

اشتباه:

```
<h2 class="services">Services</h2>

<a href="#services">Go to Services</a>
```

روش صحیح:

```
<h2 id="services" class="services">Services</h2>

<a href="#services">Go to Services</a>
```

### **10.5. اشتباه در مسیر صفحه مقصد**

فرض کنید ساختار پروژه به شکل زیر باشد:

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
<a href="about.html#team">Our Team</a>
```

مسیر اشتباه است؛ زیرا فایل `about.html` داخل پوشه `pages` قرار دارد.

روش صحیح:

```
<a href="pages/about.html#team">Our Team</a>
```

### **10.6. استفاده از شناسه نامفهوم**

نمونه نامناسب:

```
<h2 id="section1">HTML Attributes</h2>
```

نمونه بهتر:

```
<h2 id="html-attributes">HTML Attributes</h2>
```

شناسه‌های معنادار باعث می‌شوند ساختار صفحه قابل فهم‌تر و نگهداری آن آسان‌تر شود.

### **10.7. قرار دادن Bookmark روی عنصر نامناسب**

از نظر فنی می‌توانیم روی بسیاری از عناصر HTML ویژگی `id` قرار دهیم، اما بهتر است مقصد را روی عنوان یا بخش اصلی موردنظر تعریف کنیم.

نمونه مناسب:

```
<section id="installation">
    <h2>Installation</h2>
    <p>Installation instructions...</p>
</section>
```

در این حالت با کلیک روی Bookmark، کل بخش موردنظر به‌عنوان مقصد انتخاب می‌شود.

## **11. Key Notes (نکات کلیدی)**

- Bookmark برای انتقال کاربر به موقعیت مشخصی از صفحه استفاده می‌شود.
    
- برای ایجاد مقصد Bookmark از ویژگی `id` استفاده می‌کنیم.
    
- برای لینک دادن به Bookmark از ویژگی `href` استفاده می‌کنیم.
    
- علامت `#` برای اشاره به Fragment در URL استفاده می‌شود.
    
- مقدار بعد از `#` باید با `id` مقصد مطابقت داشته باشد.
    
- می‌توانیم در یک صفحه Bookmarkهای متعددی ایجاد کنیم.
    
- امکان لینک دادن به Bookmark در یک صفحه دیگر نیز وجود دارد.
    
- برای ساخت لینک بازگشت به ابتدای صفحه می‌توانیم از `href="#top"` استفاده کنیم.
    
- برای پیمایش نرم از `scroll-behavior: smooth` استفاده می‌شود.
    
- مقدار `id` باید در یک سند HTML یکتا باشد.
    
- برای Bookmark نمی‌توانیم مستقیماً از `class` به‌عنوان مقصد استفاده کنیم.
    
- بهتر است نام شناسه‌ها معنادار و قابل فهم باشد.
    
- برای صفحات طولانی، Bookmarkها به بهبود Navigation و تجربه کاربری کمک می‌کنند.
    

## **12. Beyond the Source (مباحث تکمیلی)**

### **12.1. URL Fragment چیست؟**

Fragment بخشی از URL است که بعد از علامت `#` قرار می‌گیرد.

مثال:

```
https://example.com/articles/html.html#html-elements
```

اجزای این URL:

|بخش|توضیح|
|---|---|
|`https://`|پروتکل|
|`example.com`|نام دامنه|
|`/articles/html.html`|مسیر صفحه|
|`#html-elements`|Fragment|

Fragment مشخص می‌کند که مرورگر باید به کدام بخش از منبع منتقل شود.

در HTML، Fragment معمولاً با مقدار یک `id` مطابقت داده می‌شود.

**نکته فنی:** Fragment Identifier معمولاً به سرور ارسال نمی‌شود و در سمت مرورگر برای تعیین موقعیت یا بخش موردنظر استفاده می‌شود.

### **12.2. تفاوت لینک داخلی و Bookmark**

این دو مفهوم به یکدیگر نزدیک هستند، اما دقیقاً یکسان نیستند.

**Internal Link**

لینکی است که به یک منبع یا صفحه دیگر در همان وب‌سایت اشاره می‌کند.

```
<a href="about.html">
    About Us
</a>
```

**Bookmark Link**

لینکی است که به یک موقعیت مشخص در صفحه اشاره می‌کند.

```
<a href="#about">
    Go to About
</a>
```

همچنین می‌توانیم این دو را ترکیب کنیم:

```
<a href="about.html#team">
    Meet Our Team
</a>
```

در این مثال، لینک به صفحه دیگری می‌رود و سپس بخش مشخصی از آن صفحه را هدف قرار می‌دهد.

### **12.3. استفاده از CSS برای جلوگیری از پنهان شدن عنوان زیر Header ثابت**

در طراحی وب‌سایت‌ها ممکن است یک Navigation در بالای صفحه ثابت باشد.

اگر از `position: fixed` برای Header استفاده کنیم، هنگام انتقال به Bookmark ممکن است عنوان مقصد زیر Header قرار بگیرد.

برای حل این مشکل می‌توانیم از `scroll-margin-top` استفاده کنیم.

```
<header class="header">
    <nav>
        <a href="#introduction">Introduction</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>

    <section id="introduction">
        <h2>Introduction</h2>
        <p>Introduction content.</p>
    </section>

    <section id="services">
        <h2>Services</h2>
        <p>Services content.</p>
    </section>

    <section id="contact">
        <h2>Contact</h2>
        <p>Contact content.</p>
    </section>

</main>
```

CSS:

```
.header {
    position: fixed;
    top: 0;
    width: 100%;
    background-color: #222;
    padding: 15px;
}

.header a {
    color: white;
    margin-right: 20px;
}

html {
    scroll-behavior: smooth;
}

section {
    min-height: 500px;
    padding: 20px;
    scroll-margin-top: 80px;
}
```

ویژگی `scroll-margin-top` یک فاصله اضافی در بالای مقصد پیمایش ایجاد می‌کند.

در این مثال، مقدار `80px` باعث می‌شود مقصد کمی پایین‌تر از لبه بالای صفحه قرار بگیرد.

### **12.4. استفاده از scroll-padding-top**

روش دیگری برای کنترل موقعیت مقصد پیمایش، استفاده از `scroll-padding-top` روی Scroll Container است.

```
html {
    scroll-behavior: smooth;
    scroll-padding-top: 80px;
}
```

تفاوت کلی:

- `scroll-margin-top` روی عنصر مقصد اعمال می‌شود.
    
- `scroll-padding-top` روی Scroll Container اعمال می‌شود.
    

در صفحات معمولی، عنصر `html` اغلب Scroll Container اصلی صفحه است.

### **12.5. استفاده از Bookmark برای ساخت Table of Contents**

یکی از مهم‌ترین کاربردهای Bookmark، ایجاد فهرست مطالب (Table of Contents) است.

در مستندات فنی، مقاله‌ها، کتاب‌های الکترونیکی و جزوه‌های آموزشی از این روش استفاده می‌شود.

نمونه ساختار:

```
<article>

    <h1>HTML Complete Guide</h1>

    <nav aria-label="Table of Contents">

        <h2>Table of Contents</h2>

        <ol>
            <li><a href="#introduction">Introduction</a></li>
            <li><a href="#basic-syntax">Basic Syntax</a></li>
            <li><a href="#elements">Elements</a></li>
            <li><a href="#attributes">Attributes</a></li>
            <li><a href="#conclusion">Conclusion</a></li>
        </ol>

    </nav>

    <section id="introduction">
        <h2>Introduction</h2>
        <p>Introduction content...</p>
    </section>

    <section id="basic-syntax">
        <h2>Basic Syntax</h2>
        <p>Basic syntax content...</p>
    </section>

    <section id="elements">
        <h2>Elements</h2>
        <p>Elements content...</p>
    </section>

    <section id="attributes">
        <h2>Attributes</h2>
        <p>Attributes content...</p>
    </section>

    <section id="conclusion">
        <h2>Conclusion</h2>
        <p>Conclusion content...</p>
    </section>

</article>
```

این ساختار برای جزوه‌ها و مستندات HTML بسیار کاربردی است؛ زیرا کاربر می‌تواند بدون پیمایش دستی، به موضوع موردنظر دسترسی پیدا کند.

### **12.6. Bookmark و Accessibility**

هنگام طراحی Bookmark باید به دسترس‌پذیری (Accessibility) نیز توجه کنیم.

نکات مهم:

- متن لینک باید مشخص کند که کاربر به کدام بخش منتقل می‌شود.
    
- مقصد Bookmark باید عنوان یا بخش معناداری باشد.
    
- لینک‌ها باید با صفحه‌کلید قابل استفاده باشند.
    
- ترتیب Navigation باید منطقی باشد.
    
- در صورت استفاده از Header ثابت، مقصد نباید زیر آن پنهان شود.
    
- برای فهرست مطالب بهتر است از `<nav>` و یک نام قابل شناسایی مانند `aria-label` استفاده کنیم.
    

مثال مناسب:

```
<nav aria-label="Article Contents">

    <h2>Article Contents</h2>

    <ul>
        <li><a href="#installation">Installation Guide</a></li>
        <li><a href="#configuration">Configuration Guide</a></li>
        <li><a href="#troubleshooting">Troubleshooting</a></li>
    </ul>

</nav>
```

### **12.7. استفاده از Bookmark در صفحات چندبخشی**

در یک وب‌سایت چندصفحه‌ای، هر صفحه می‌تواند Bookmarkهای مستقل خود را داشته باشد.

مثال:

```
website/
│
├── index.html
│
├── html/
│   ├── index.html
│   └── elements.html
│
└── css/
    ├── index.html
    └── selectors.html
```

در فایل `index.html` اصلی:

```
<a href="html/elements.html#block-elements">
    HTML Block Elements
</a>

<a href="css/selectors.html#class-selector">
    CSS Class Selector
</a>
```

در فایل `html/elements.html`:

```
<h2 id="block-elements">Block Elements</h2>
```

در فایل `css/selectors.html`:

```
<h2 id="class-selector">Class Selector</h2>
```

با این روش می‌توانیم یک سیستم Navigation بین صفحات و بخش‌های مختلف آن‌ها ایجاد کنیم.

## **13. Glossary (واژه‌نامه)**

|اصطلاح|معنی و توضیح|
|---|---|
|Bookmark|نشانک یا مقصد مشخص در صفحه|
|Anchor Link|لینک به موقعیت مشخص|
|Fragment|بخش مشخص‌کننده قسمتی از URL|
|Fragment Identifier|شناسه موقعیت در URL|
|`id`|ویژگی ایجاد شناسه یکتا|
|`href`|ویژگی تعیین مقصد لینک|
|`#`|علامت معرفی Fragment|
|Internal Link|لینک داخلی|
|External Link|لینک خارجی|
|Table of Contents|فهرست مطالب|
|Navigation|سیستم جابه‌جایی بین بخش‌ها یا صفحات|
|Scroll|پیمایش صفحه|
|Smooth Scrolling|پیمایش نرم|
|Scroll Container|عنصری که محتوای آن پیمایش می‌شود|
|Scroll Margin|فاصله بیرونی در مقصد پیمایش|
|Scroll Padding|فاصله داخلی در محدوده پیمایش|
|Semantic HTML|HTML معنایی|
|Accessibility|دسترس‌پذیری|
|Fixed Header|سربرگ ثابت|
|Unique Identifier|شناسه منحصربه‌فرد|
|Parent Directory|پوشه والد|
|Relative Path|مسیر نسبی|

## **14. Exercises (تمرین‌ها)**

تمرین‌ها را ابتدا بدون مشاهده پاسخ‌ها انجام دهید.

### **تمرین 1: اولین Bookmark**

یک صفحه HTML بسازید که شامل یک عنوان با شناسه `about` باشد.

الزامات:

- یک لینک با متن `Go to About` ایجاد کنید.
    
- لینک باید به عنوان موردنظر منتقل شود.
    
- از `id` و `href` استفاده کنید.
    

### **تمرین 2: ساخت فهرست مطالب**

یک صفحه آموزشی با 5 بخش ایجاد کنید:

- Introduction
    
- HTML Elements
    
- HTML Attributes
    
- HTML Headings
    
- Conclusion
    

الزامات:

- در ابتدای صفحه فهرست مطالب ایجاد کنید.
    
- هر آیتم به بخش مربوطه لینک داشته باشد.
    
- هر بخش یک `id` یکتا داشته باشد.
    

### **تمرین 3: لینک به صفحه دیگر**

دو فایل HTML ایجاد کنید.

الزامات:

- فایل اول `index.html` باشد.
    
- فایل دوم `guide.html` باشد.
    
- در فایل دوم بخشی با شناسه `chapter-2` ایجاد کنید.
    
- از فایل اول به آن بخش لینک بدهید.
    

### **تمرین 4: ساخت Back to Top**

یک صفحه طولانی با 4 بخش ایجاد کنید.

الزامات:

- در ابتدای صفحه یک عنصر با `id="top"` داشته باشید.
    
- در انتهای صفحه لینک `Back to Top` ایجاد کنید.
    
- با کلیک روی آن به ابتدای صفحه منتقل شوید.
    

### **تمرین 5: Smooth Scrolling**

یک صفحه با 4 بخش بسازید.

الزامات:

- برای هر بخش Bookmark ایجاد کنید.
    
- یک Navigation در ابتدای صفحه قرار دهید.
    
- از `scroll-behavior: smooth` استفاده کنید.
    

### **تمرین 6: بررسی idهای تکراری**

کد زیر را بررسی کنید:

```
<h2 id="html">HTML</h2>

<h2 id="css">CSS</h2>

<h2 id="html">JavaScript</h2>

<a href="#html">Go to HTML</a>

<a href="#javascript">Go to JavaScript</a>
```

موارد زیر را مشخص کنید:

- چه مشکلی در کد وجود دارد؟
    
- کدام `id` تکراری است؟
    
- کدام لینک مقصد معتبر ندارد؟
    
- کد را اصلاح کنید.
    

### **تمرین 7: Bookmark در پوشه‌های مختلف**

ساختار زیر را در نظر بگیرید:

```
website/
│
├── index.html
│
├── pages/
│   └── about.html
│
└── articles/
    └── html.html
```

در فایل `index.html` به بخش `elements` در فایل `html.html` لینک بدهید.

در فایل `about.html` نیز به همان بخش لینک ایجاد کنید.

### **تمرین 8: Navigation با Header ثابت**

یک Navigation با 4 لینک بسازید.

الزامات:

- Header در بالای صفحه ثابت باشد.
    
- هر لینک به یک بخش مشخص اشاره کند.
    
- از `scroll-behavior: smooth` استفاده کنید.
    
- از `scroll-margin-top` یا `scroll-padding-top` برای جلوگیری از قرار گرفتن عنوان زیر Header استفاده کنید.
    

### **تمرین 9: Table of Contents معنایی**

یک مقاله با 6 بخش طراحی کنید.

الزامات:

- از `<article>` برای محتوای مقاله استفاده کنید.
    
- از `<nav>` برای فهرست مطالب استفاده کنید.
    
- فهرست مطالب با `<ol>` یا `<ul>` ساخته شود.
    
- هر بخش با `<section>` مشخص شود.
    
- تمام بخش‌ها `id` یکتا داشته باشند.
    

### **تمرین 10: پروژه ترکیبی**

یک مستند آموزشی HTML طراحی کنید.

الزامات:

- حداقل 6 بخش داشته باشد.
    
- در ابتدای صفحه فهرست مطالب قرار بگیرد.
    
- هر بخش Bookmark مستقل داشته باشد.
    
- یک لینک برای بازگشت به ابتدای صفحه وجود داشته باشد.
    
- یک لینک به Bookmark در صفحه دیگری ایجاد کنید.
    
- از CSS برای Smooth Scrolling استفاده کنید.
    
- ساختار HTML معنایی باشد.
    
- نام‌گذاری تمام `id`ها معنادار و یکتا باشد.
    

## **15. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>First Bookmark</title>
</head>
<body>

    <a href="#about">
        Go to About
    </a>

    <h2 id="about">
        About Us
    </h2>

    <p>
        This is the About section.
    </p>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Guide</title>
</head>
<body>

    <h1>HTML Guide</h1>

    <nav aria-label="Table of Contents">

        <h2>Contents</h2>

        <ol>
            <li><a href="#introduction">Introduction</a></li>
            <li><a href="#elements">HTML Elements</a></li>
            <li><a href="#attributes">HTML Attributes</a></li>
            <li><a href="#headings">HTML Headings</a></li>
            <li><a href="#conclusion">Conclusion</a></li>
        </ol>

    </nav>

    <section id="introduction">
        <h2>Introduction</h2>
        <p>Introduction content.</p>
    </section>

    <section id="elements">
        <h2>HTML Elements</h2>
        <p>Elements content.</p>
    </section>

    <section id="attributes">
        <h2>HTML Attributes</h2>
        <p>Attributes content.</p>
    </section>

    <section id="headings">
        <h2>HTML Headings</h2>
        <p>Headings content.</p>
    </section>

    <section id="conclusion">
        <h2>Conclusion</h2>
        <p>Conclusion content.</p>
    </section>

</body>
</html>
```

### **پاسخ تمرین 3**

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Home</title>
</head>
<body>

    <a href="guide.html#chapter-2">
        Go to Chapter 2
    </a>

</body>
</html>
```

فایل `guide.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Guide</title>
</head>
<body>

    <h1>HTML Guide</h1>

    <section>
        <h2 id="chapter-1">Chapter 1</h2>
        <p>Chapter 1 content.</p>
    </section>

    <section>
        <h2 id="chapter-2">Chapter 2</h2>
        <p>Chapter 2 content.</p>
    </section>

</body>
</html>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Back to Top</title>
</head>
<body>

    <header id="top">
        <h1>My Website</h1>
    </header>

    <main>

        <section>
            <h2>Section 1</h2>
            <p>Content 1.</p>
        </section>

        <section>
            <h2>Section 2</h2>
            <p>Content 2.</p>
        </section>

        <section>
            <h2>Section 3</h2>
            <p>Content 3.</p>
        </section>

        <section>
            <h2>Section 4</h2>
            <p>Content 4.</p>
        </section>

    </main>

    <a href="#top">
        Back to Top
    </a>

</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Smooth Navigation</title>

    <style>
        html {
            scroll-behavior: smooth;
        }

        section {
            min-height: 400px;
            padding: 20px;
        }
    </style>
</head>
<body>

    <nav>
        <a href="#section-1">Section 1</a>
        <a href="#section-2">Section 2</a>
        <a href="#section-3">Section 3</a>
        <a href="#section-4">Section 4</a>
    </nav>

    <section id="section-1">
        <h2>Section 1</h2>
    </section>

    <section id="section-2">
        <h2>Section 2</h2>
    </section>

    <section id="section-3">
        <h2>Section 3</h2>
    </section>

    <section id="section-4">
        <h2>Section 4</h2>
    </section>

</body>
</html>
```

### **پاسخ تمرین 6**

مشکلات کد:

- شناسه `html` دو بار تکرار شده است.
    
- شناسه `javascript` برای هیچ عنصری تعریف نشده است.
    

نسخه اصلاح‌شده:

```
<h2 id="html">HTML</h2>

<h2 id="css">CSS</h2>

<h2 id="javascript">JavaScript</h2>

<a href="#html">Go to HTML</a>

<a href="#javascript">Go to JavaScript</a>
```

### **پاسخ تمرین 7**

فایل `index.html`:

```
<a href="articles/html.html#elements">
    HTML Elements
</a>
```

فایل `about.html`:

```
<a href="../articles/html.html#elements">
    HTML Elements
</a>
```

فایل `html.html`:

```
<h2 id="elements">
    HTML Elements
</h2>

<p>
    HTML Elements content.
</p>
```

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Fixed Navigation</title>

    <style>
        html {
            scroll-behavior: smooth;
            scroll-padding-top: 80px;
        }

        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 15px;
            background-color: #222;
        }

        header a {
            color: white;
            margin-right: 20px;
        }

        main {
            padding-top: 60px;
        }

        section {
            min-height: 400px;
            padding: 20px;
        }
    </style>
</head>
<body>

    <header>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>

        <section id="home">
            <h2>Home</h2>
        </section>

        <section id="about">
            <h2>About</h2>
        </section>

        <section id="services">
            <h2>Services</h2>
        </section>

        <section id="contact">
            <h2>Contact</h2>
        </section>

    </main>

</body>
</html>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Semantic Table of Contents</title>
</head>
<body>

    <article>

        <h1>HTML Documentation</h1>

        <nav aria-label="Article Contents">

            <h2>Table of Contents</h2>

            <ol>
                <li><a href="#introduction">Introduction</a></li>
                <li><a href="#elements">Elements</a></li>
                <li><a href="#attributes">Attributes</a></li>
                <li><a href="#headings">Headings</a></li>
                <li><a href="#paragraphs">Paragraphs</a></li>
                <li><a href="#conclusion">Conclusion</a></li>
            </ol>

        </nav>

        <section id="introduction">
            <h2>Introduction</h2>
            <p>Introduction content.</p>
        </section>

        <section id="elements">
            <h2>Elements</h2>
            <p>Elements content.</p>
        </section>

        <section id="attributes">
            <h2>Attributes</h2>
            <p>Attributes content.</p>
        </section>

        <section id="headings">
            <h2>Headings</h2>
            <p>Headings content.</p>
        </section>

        <section id="paragraphs">
            <h2>Paragraphs</h2>
            <p>Paragraphs content.</p>
        </section>

        <section id="conclusion">
            <h2>Conclusion</h2>
            <p>Conclusion content.</p>
        </section>

    </article>

</body>
</html>
```

### **پاسخ تمرین 10**

ساختار پیشنهادی:

```
html-documentation/
│
├── index.html
│
├── pages/
│   └── advanced.html
│
└── styles/
    └── style.css
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Documentation</title>

    <link rel="stylesheet" href="styles/style.css">
</head>
<body>

    <header id="top">
        <h1>HTML Documentation</h1>
    </header>

    <main>

        <nav aria-label="Table of Contents">

            <h2>Contents</h2>

            <ol>
                <li><a href="#introduction">Introduction</a></li>
                <li><a href="#elements">Elements</a></li>
                <li><a href="#attributes">Attributes</a></li>
                <li><a href="#headings">Headings</a></li>
                <li><a href="#paragraphs">Paragraphs</a></li>
                <li><a href="#conclusion">Conclusion</a></li>
            </ol>

        </nav>

        <article>

            <section id="introduction">
                <h2>Introduction</h2>
                <p>Introduction content.</p>
            </section>

            <section id="elements">
                <h2>HTML Elements</h2>
                <p>Elements content.</p>
            </section>

            <section id="attributes">
                <h2>HTML Attributes</h2>
                <p>Attributes content.</p>
            </section>

            <section id="headings">
                <h2>HTML Headings</h2>
                <p>Headings content.</p>
            </section>

            <section id="paragraphs">
                <h2>HTML Paragraphs</h2>
                <p>Paragraphs content.</p>
            </section>

            <section id="conclusion">
                <h2>Conclusion</h2>
                <p>Conclusion content.</p>
            </section>

        </article>

        <a href="pages/advanced.html#advanced-html">
            Advanced HTML
        </a>

        <p>
            <a href="#top">Back to Top</a>
        </p>

    </main>

</body>
</html>
```

فایل `pages/advanced.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Advanced HTML</title>
</head>
<body>

    <h1 id="advanced-html">
        Advanced HTML
    </h1>

    <p>
        Advanced HTML documentation.
    </p>

    <a href="../index.html#top">
        Back to Main Documentation
    </a>

</body>
</html>
```

فایل `styles/style.css`:

```
html {
    scroll-behavior: smooth;
}

section {
    min-height: 300px;
    padding: 20px;
}

nav {
    padding: 20px;
    background-color: #f1f1f1;
}

nav a {
    color: #2563eb;
    text-decoration: none;
}

nav a:hover {
    text-decoration: underline;
}
```

## **16. Mini Project (پروژه عملی)**

**عنوان پروژه: HTML Documentation with Table of Contents**

یک وب‌سایت مستندات آموزشی طراحی کنید که کاربران بتوانند از طریق فهرست مطالب به بخش‌های مختلف آن دسترسی داشته باشند.

### **ساختار پیشنهادی**

```
html-documentation/
│
├── index.html
│
├── pages/
│   ├── html-elements.html
│   ├── html-attributes.html
│   └── advanced-html.html
│
└── styles/
    └── style.css
```

### **الزامات پروژه**

1. صفحه اصلی شامل معرفی مستندات باشد.
    
2. یک Table of Contents در صفحه اصلی ایجاد کنید.
    
3. حداقل 6 Bookmark در صفحه اصلی داشته باشید.
    
4. هر Bookmark به یک بخش مشخص اشاره کند.
    
5. برای هر بخش از `section` استفاده کنید.
    
6. یک Navigation برای جابه‌جایی بین صفحات ایجاد کنید.
    
7. حداقل 3 لینک به Bookmarkهای صفحات دیگر داشته باشید.
    
8. برای هر صفحه لینک بازگشت به صفحه اصلی ایجاد کنید.
    
9. یک لینک `Back to Top` در صفحات قرار دهید.
    
10. از `scroll-behavior: smooth` استفاده کنید.
    
11. شناسه‌های `id` باید یکتا و معنادار باشند.
    
12. در صورت استفاده از Header ثابت، موقعیت Bookmarkها را با CSS اصلاح کنید.
    
13. از عناصر معنایی HTML استفاده کنید.
    
14. استایل‌های پروژه را در فایل CSS جداگانه قرار دهید.
    

**هدف پروژه:** یادگیری ساخت یک سیستم مستندات چندصفحه‌ای با استفاده از Bookmark، Navigation داخلی و لینک به بخش‌های مشخص صفحات دیگر.

## **17. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. Bookmark در HTML چیست؟
    
2. برای ایجاد Bookmark از چه ویژگی HTML استفاده می‌کنیم؟
    
3. ویژگی `id` چه کاربردی دارد؟
    
4. چگونه به یک Bookmark در همان صفحه لینک می‌دهیم؟
    
5. علامت `#` در ویژگی `href` چه مفهومی دارد؟
    
6. چگونه از یک صفحه به Bookmark صفحه دیگری لینک می‌دهیم؟
    
7. تفاوت `href="#about"` و `href="about.html"` چیست؟
    
8. چگونه یک لینک Back to Top ایجاد می‌کنیم؟
    
9. آیا می‌توانیم در یک صفحه چند Bookmark داشته باشیم؟
    
10. چرا مقدار `id` باید در صفحه یکتا باشد؟
    
11. آیا می‌توانیم از `class` به‌عنوان مقصد Bookmark استفاده کنیم؟
    
12. تفاوت `id` و `class` چیست؟
    
13. Fragment در URL چیست؟
    
14. چگونه Smooth Scrolling را فعال می‌کنیم؟
    
15. ویژگی `scroll-margin-top` چه کاربردی دارد؟
    
16. تفاوت `scroll-margin-top` و `scroll-padding-top` چیست؟
    
17. چرا Bookmark در صفحات آموزشی و مستندات اهمیت دارد؟
    
18. چگونه یک Table of Contents ایجاد می‌کنیم؟
    
19. چگونه Bookmarkها را با عناصر Semantic HTML ترکیب می‌کنیم؟
    
20. هنگام استفاده از Header ثابت چه مشکلی ممکن است برای Bookmark ایجاد شود؟
    
21. چگونه از مخفی شدن عنوان مقصد زیر Header جلوگیری می‌کنیم؟
    
22. آیا Fragment Identifier معمولاً به سرور ارسال می‌شود؟
    

## **18. Summary (جمع‌بندی)**

در این فصل با Bookmarkها در HTML و نحوه لینک دادن به بخش‌های مشخص صفحات آشنا شدیم.

|مفهوم|کاربرد|
|---|---|
|Bookmark|تعیین یک موقعیت مشخص در صفحه|
|`id`|تعریف شناسه مقصد|
|`href="#id"`|لینک به Bookmark همان صفحه|
|`href="page.html#id"`|لینک به Bookmark صفحه دیگر|
|`#`|معرفی Fragment در URL|
|`Back to Top`|بازگشت به ابتدای صفحه|
|Table of Contents|ایجاد فهرست مطالب|
|`scroll-behavior`|کنترل رفتار پیمایش|
|`scroll-margin-top`|تنظیم فاصله مقصد پیمایش|
|`scroll-padding-top`|تنظیم فاصله داخلی محدوده پیمایش|
|`nav`|مشخص کردن بخش Navigation|
|`section`|مشخص کردن بخش مستقل محتوا|

Bookmark یکی از قابلیت‌های ساده اما بسیار کاربردی HTML است. با استفاده از آن می‌توانیم Navigation داخلی ایجاد کنیم، ساختار صفحات طولانی را بهبود دهیم و دسترسی کاربران به محتوای موردنظرشان را آسان‌تر کنیم.

---