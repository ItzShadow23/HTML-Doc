# **فصل 6 - عنوان‌ها در HTML (HTML Headings)**

در این فصل با عنوان‌ها (Headings) در HTML آشنا می‌شویم. عنوان‌ها یکی از عناصر مهم در ساختار صفحات وب هستند و برای مشخص کردن موضوع اصلی صفحه، بخش‌های مختلف و زیر‌بخش‌ها استفاده می‌شوند.

با استفاده صحیح از Headingها می‌توانیم ساختار محتوای صفحه را برای کاربران، مرورگرها، موتورهای جست‌وجو و فناوری‌های کمکی قابل‌درک‌تر کنیم.

در این فصل موارد زیر را بررسی می‌کنیم:

- معرفی Headingها و سطوح مختلف آن‌ها
    
- تفاوت بین `h1` تا `h6`
    
- نحوه ایجاد ساختار سلسله‌مراتبی عنوان‌ها
    
- اهمیت Headingها در SEO و Accessibility
    
- فاصله پیش‌فرض عنوان‌ها در مرورگر
    
- تغییر اندازه عنوان‌ها با CSS
    
- اشتباهات رایج هنگام استفاده از Headingها
    

## **1. مقدمه**

در یک صفحه وب معمولاً با انواع مختلفی از محتوا روبه‌رو هستیم؛ مانند عنوان اصلی، عنوان بخش‌ها، زیرعنوان‌ها و متن‌های توضیحی.

برای مثال، در یک مقاله آموزشی ممکن است ساختار زیر را داشته باشیم:

```
HTML Tutorial
│
├── Introduction
│
├── HTML Elements
│   ├── Opening Tags
│   └── Closing Tags
│
└── HTML Attributes
    ├── Global Attributes
    └── Custom Attributes
```

برای پیاده‌سازی چنین ساختاری در HTML از Headingها استفاده می‌کنیم.

Headingها به ما کمک می‌کنند محتوای صفحه را به بخش‌های منطقی تقسیم کنیم و رابطه بین قسمت‌های مختلف را مشخص کنیم.

## **2. توضیح مفهومی (What Are HTML Headings?)**

### **2.1. Heading چیست؟**

Heading در HTML به معنی عنوان یا تیتر است.

از Heading برای مشخص کردن عنوان صفحه، عنوان بخش‌ها و زیرعنوان‌ها استفاده می‌شود.

HTML دارای 6 سطح Heading است:

```
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

- `<h1>` مهم‌ترین سطح عنوان را مشخص می‌کند.
    
- `<h6>` کم‌اهمیت‌ترین سطح عنوان را مشخص می‌کند.
    
- سطوح بین آن‌ها برای ساخت سلسله‌مراتب محتوا استفاده می‌شوند.
    

### **2.2. سطوح مختلف Heading**

**Heading 1**

```
<h1>Heading 1</h1>
```

**Heading 2**

```
<h2>Heading 2</h2>
```

**Heading 3**

```
<h3>Heading 3</h3>
```

**Heading 4**

```
<h4>Heading 4</h4>
```

**Heading 5**

```
<h5>Heading 5</h5>
```

**Heading 6**

```
<h6>Heading 6</h6>
```

هر سطح نسبت به سطح قبلی از نظر اهمیت ساختاری پایین‌تر است.

### **2.3. تفاوت سطوح Heading**

|عنصر|کاربرد|
|---|---|
|`<h1>`|عنوان اصلی صفحه|
|`<h2>`|عنوان بخش‌های اصلی|
|`<h3>`|زیرعنوان‌های بخش‌ها|
|`<h4>`|زیرعنوان‌های سطح پایین‌تر|
|`<h5>`|عنوان‌های سطح پنجم|
|`<h6>`|عنوان‌های سطح ششم|

نکته مهم: سطح Heading نشان‌دهنده اهمیت و جایگاه ساختاری عنوان است، نه صرفاً اندازه ظاهری آن.

### **2.4. فاصله پیش‌فرض Headingها**

مرورگرها به‌صورت پیش‌فرض برای Headingها مقداری فاصله در نظر می‌گیرند.

این فاصله معمولاً از طریق Margin ایجاد می‌شود و در اطراف عنوان قرار می‌گیرد.

برای مثال:

```
<h1>HTML Tutorial</h1>
<p>Learn HTML step by step.</p>

<h2>Introduction</h2>
<p>HTML is a markup language.</p>
```

مرورگر به‌صورت پیش‌فرض بین عنوان‌ها و سایر محتواها فاصله ایجاد می‌کند.

این فاصله‌ها قابل تغییر هستند و می‌توانیم با CSS آن‌ها را مدیریت کنیم.

## **3. ساختار و قواعد استفاده از Headingها**

### **3.1. استفاده از h1 برای عنوان اصلی**

عنصر `h1` معمولاً برای عنوان اصلی صفحه استفاده می‌شود.

مثال:

```
<h1>HTML Tutorial</h1>
```

این عنوان موضوع اصلی صفحه را مشخص می‌کند.

### **3.2. استفاده از h2 برای بخش‌های اصلی**

اگر صفحه چند بخش اصلی داشته باشد، می‌توانیم از `h2` برای عنوان آن‌ها استفاده کنیم.

```
<h1>HTML Tutorial</h1>

<h2>Introduction</h2>
<p>Introduction to HTML.</p>

<h2>HTML Elements</h2>
<p>Learn about HTML elements.</p>

<h2>HTML Attributes</h2>
<p>Learn about HTML attributes.</p>
```

در این مثال، تمام بخش‌های اصلی زیرمجموعه عنوان اصلی صفحه هستند.

### **3.3. استفاده از h3 برای زیر‌بخش‌ها**

اگر یک بخش اصلی شامل چند قسمت کوچک‌تر باشد، می‌توانیم از `h3` استفاده کنیم.

```
<h1>HTML Tutorial</h1>

<h2>HTML Elements</h2>

<h3>Opening Tags</h3>
<p>Tags that start an element.</p>

<h3>Closing Tags</h3>
<p>Tags that end an element.</p>

<h2>HTML Attributes</h2>

<h3>Global Attributes</h3>
<p>Attributes available for many HTML elements.</p>
```

ساختار این مثال:

```
HTML Tutorial (h1)
│
├── HTML Elements (h2)
│   ├── Opening Tags (h3)
│   └── Closing Tags (h3)
│
└── HTML Attributes (h2)
    └── Global Attributes (h3)
```

### **3.4. ترتیب منطقی Headingها**

بهتر است Headingها را براساس ساختار محتوای صفحه مرتب کنیم.

ساختار پیشنهادی:

```
<h1>Travel Guide</h1>

<h2>Europe</h2>

<h3>France</h3>
<p>Information about France.</p>

<h3>Italy</h3>
<p>Information about Italy.</p>

<h2>Asia</h2>

<h3>India</h3>
<p>Information about India.</p>

<h3>Thailand</h3>
<p>Information about Thailand.</p>
```

ساختار سلسله‌مراتبی:

```
Travel Guide (h1)
│
├── Europe (h2)
│   ├── France (h3)
│   └── Italy (h3)
│
└── Asia (h2)
    ├── India (h3)
    └── Thailand (h3)
```

این ساختار باعث می‌شود رابطه بین بخش‌ها مشخص باشد.

### **3.5. استفاده از یک h1 در هر صفحه**

در آموزش W3Schools توصیه شده است که در هر صفحه فقط از یک `h1` استفاده کنیم؛ زیرا این عنوان موضوع اصلی صفحه را نشان می‌دهد.

مثال:

```
<h1>JavaScript Tutorial</h1>

<h2>Introduction</h2>
<h2>Variables</h2>
<h2>Functions</h2>
```

این روش ساختار ساده و قابل‌درکی ایجاد می‌کند.

نکته تکمیلی: در استاندارد HTML استفاده از چند `h1` در یک صفحه از نظر فنی ممنوع نیست؛ اما استفاده از یک عنوان اصلی و سپس Headingهای سطح پایین‌تر، معمولاً ساختار روشن‌تری ایجاد می‌کند.

### **3.6. Heading فقط برای عنوان است**

از Headingها فقط برای عنوان‌گذاری استفاده کنید.

روش نامناسب:

```
<h1>This is a very large text.</h1>
<h2>This is a bold text.</h2>
```

اگر هدف فقط بزرگ یا ضخیم کردن متن باشد، باید از CSS استفاده کنیم.

روش مناسب:

```
<p style="font-size: 30px; font-weight: bold;">
    This is a large text.
</p>
```

در این مثال، متن همچنان یک Paragraph است و فقط ظاهر آن تغییر کرده است.

## **4. تغییر اندازه Headingها با CSS (Size Headings with CSS)**

هر Heading در مرورگر دارای اندازه پیش‌فرض (Default Font Size) است.

به‌طور معمول، `h1` بزرگ‌ترین اندازه و `h6` کوچک‌ترین اندازه را دارد.

اما اندازه پیش‌فرض Headingها اجباری نیست و می‌توانیم آن را با CSS تغییر دهیم.

### **4.1. استفاده از font-size**

برای تغییر اندازه عنوان از ویژگی CSS به نام `font-size` استفاده می‌کنیم.

مثال:

```
<h1 style="font-size: 60px;">
    Heading 1
</h1>
```

در این مثال اندازه متن Heading برابر با `60px` است.

### **4.2. تغییر اندازه سایر Headingها**

```
<h1 style="font-size: 50px;">Heading 1</h1>
<h2 style="font-size: 40px;">Heading 2</h2>
<h3 style="font-size: 30px;">Heading 3</h3>
<h4 style="font-size: 25px;">Heading 4</h4>
<h5 style="font-size: 20px;">Heading 5</h5>
<h6 style="font-size: 16px;">Heading 6</h6>
```

### **4.3. تفاوت اندازه ظاهری و اهمیت Heading**

فرض کنید می‌خواهیم عنوان اصلی صفحه از نظر ظاهری کوچک‌تر از یک زیرعنوان باشد.

می‌توانیم اندازه آن‌ها را با CSS تغییر دهیم:

```
<h1 style="font-size: 20px;">
    Main Page Title
</h1>

<h2 style="font-size: 40px;">
    Section Title
</h2>
```

در این مثال:

- `h1` همچنان عنوان اصلی صفحه است.
    
- `h2` همچنان عنوان سطح دوم است.
    
- اندازه ظاهری آن‌ها تغییری در جایگاه معنایی‌شان ایجاد نمی‌کند.
    

**نکته مهم:** برای انتخاب Heading مناسب، ابتدا به ساختار و اهمیت محتوا توجه کنید و سپس با CSS ظاهر آن را تنظیم کنید.

### **4.4. تغییر اندازه Heading با CSS خارجی**

در پروژه‌های واقعی بهتر است استایل‌ها را در فایل CSS جداگانه قرار دهیم.

ساختار پروژه:

```
My-Website/
│
├── index.html
└── css/
    └── style.css
```

محتوای `index.html`:

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Headings</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <h1>Main Heading</h1>
    <h2>Section Heading</h2>
    <h3>Subsection Heading</h3>
</body>
</html>
```

محتوای `style.css`:

```
h1 {
    font-size: 40px;
}

h2 {
    font-size: 30px;
}

h3 {
    font-size: 24px;
}
```

در این روش، ساختار HTML از استایل CSS جدا می‌شود و مدیریت ظاهر صفحه آسان‌تر خواهد بود.

## **5. اهمیت Headingها (Headings Are Important)**

Headingها فقط برای نمایش عنوان‌های بزرگ نیستند؛ بلکه نقش مهمی در سازمان‌دهی محتوای صفحات وب دارند.

### **5.1. اهمیت برای کاربران**

کاربران معمولاً تمام محتوای یک صفحه را از ابتدا تا انتها نمی‌خوانند.

بسیاری از افراد ابتدا عنوان‌ها را بررسی می‌کنند تا موضوع صفحه و بخش‌های موردنظر خود را پیدا کنند.

برای مثال، در یک مقاله آموزشی:

```
<h1>Python Tutorial</h1>

<h2>Introduction</h2>
<p>Introduction to Python.</p>

<h2>Variables</h2>
<p>Learn about variables.</p>

<h2>Functions</h2>
<p>Learn about functions.</p>
```

کاربر می‌تواند با مشاهده عنوان‌ها به‌سرعت متوجه شود که صفحه شامل چه موضوعاتی است.

### **5.2. اهمیت برای موتورهای جست‌وجو (SEO)**

موتورهای جست‌وجو از Headingها برای درک بهتر ساختار و محتوای صفحات وب استفاده می‌کنند.

عنوان‌ها به موتورهای جست‌وجو کمک می‌کنند موضوع اصلی صفحه و ارتباط بین بخش‌های مختلف آن را بهتر تشخیص دهند.

مثال:

```
<h1>Complete HTML Tutorial</h1>

<h2>HTML Introduction</h2>

<h2>HTML Elements</h2>

<h2>HTML Attributes</h2>

<h2>HTML Forms</h2>
```

در این مثال، موضوع اصلی صفحه و بخش‌های آموزشی آن مشخص هستند.

**نکته:** استفاده صحیح از Headingها به درک بهتر ساختار صفحه کمک می‌کند، اما به‌تنهایی تضمین‌کننده رتبه بهتر در نتایج جست‌وجو نیست.

### **5.3. اهمیت برای Accessibility**

فناوری‌های کمکی (Assistive Technologies) مانند Screen Readerها می‌توانند از ساختار Headingها برای پیمایش محتوای صفحه استفاده کنند.

برای مثال، کاربری که از Screen Reader استفاده می‌کند، ممکن است بخواهد مستقیماً به بخش خاصی از یک مقاله منتقل شود.

اگر Headingها به‌صورت منطقی استفاده شده باشند، پیدا کردن بخش موردنظر آسان‌تر خواهد بود.

مثال:

```
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>
<p>HTML defines the structure of web pages.</p>

<h3>CSS</h3>
<p>CSS controls the appearance of web pages.</p>

<h3>JavaScript</h3>
<p>JavaScript adds interactivity.</p>

<h2>Backend Development</h2>

<h3>Server-Side Programming</h3>
<p>Backend technologies handle server-side logic.</p>
```

در این ساختار، رابطه بین موضوع اصلی، بخش‌ها و زیر‌بخش‌ها مشخص است.

## **6. مثال‌های آموزشی (Examples)**

### **Example 1: استفاده از تمام Headingها**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Headings</title>
</head>
<body>
    <h1>Heading 1</h1>
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>
</body>
</html>
```

هدف: آشنایی با 6 سطح Heading در HTML.

### **Example 2: ساختار یک مقاله**

```
<!DOCTYPE html>
<html>
<head>
    <title>Learning HTML</title>
</head>
<body>
    <h1>Learning HTML</h1>

    <h2>Introduction</h2>
    <p>HTML is a markup language.</p>

    <h2>HTML Elements</h2>
    <p>Elements define the structure of a webpage.</p>

    <h2>HTML Attributes</h2>
    <p>Attributes provide additional information.</p>
</body>
</html>
```

هدف: استفاده از `h1` برای عنوان اصلی و `h2` برای بخش‌های مقاله.

### **Example 3: ساختار چندسطحی**

```
<!DOCTYPE html>
<html>
<head>
    <title>Frontend Roadmap</title>
</head>
<body>
    <h1>Frontend Development Roadmap</h1>

    <h2>HTML</h2>

    <h3>Introduction</h3>
    <p>Learn the basics of HTML.</p>

    <h3>Elements</h3>
    <p>Understand HTML elements.</p>

    <h2>CSS</h2>

    <h3>Selectors</h3>
    <p>Learn how to select HTML elements.</p>

    <h3>Flexbox</h3>
    <p>Learn layout techniques.</p>

    <h2>JavaScript</h2>

    <h3>Variables</h3>
    <p>Learn how to store data.</p>

    <h3>Functions</h3>
    <p>Learn how to create reusable code.</p>
</body>
</html>
```

هدف: ساخت یک ساختار سلسله‌مراتبی برای محتوای آموزشی.

### **Example 4: تغییر اندازه Heading با CSS**

```
<!DOCTYPE html>
<html>
<head>
    <title>Custom Heading Sizes</title>
</head>
<body>
    <h1 style="font-size: 60px;">
        Main Heading
    </h1>

    <h2 style="font-size: 40px;">
        Section Heading
    </h2>

    <h3 style="font-size: 25px;">
        Subsection Heading
    </h3>
</body>
</html>
```

هدف: تغییر اندازه پیش‌فرض Headingها با استفاده از CSS.

## **7. مثال‌های کاربردی (Practical Examples)**

### **7.1. ساخت صفحه آموزشی HTML**

در این مثال یک صفحه آموزشی با ساختار منطقی ایجاد می‌کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>آموزش HTML</title>
</head>
<body>
    <h1>آموزش HTML</h1>

    <p>
        در این دوره با مفاهیم پایه HTML آشنا می‌شویم.
    </p>

    <h2>مقدمه</h2>

    <p>
        HTML زبان نشانه‌گذاری صفحات وب است.
    </p>

    <h2>عناصر HTML</h2>

    <h3>تگ‌های آغازین</h3>

    <p>
        تگ آغازین برای شروع یک عنصر استفاده می‌شود.
    </p>

    <h3>تگ‌های پایانی</h3>

    <p>
        تگ پایانی برای پایان دادن به یک عنصر استفاده می‌شود.
    </p>

    <h2>ویژگی‌های HTML</h2>

    <h3>ویژگی href</h3>

    <p>
        برای مشخص کردن مقصد لینک استفاده می‌شود.
    </p>

    <h3>ویژگی src</h3>

    <p>
        مسیر فایل منبع را مشخص می‌کند.
    </p>
</body>
</html>
```

### **7.2. ساخت صفحه معرفی محصول**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Information</title>
</head>
<body>
    <h1>Smartphone X</h1>

    <p>
        A modern smartphone for everyday use.
    </p>

    <h2>Specifications</h2>

    <h3>Display</h3>
    <p>6.5-inch display.</p>

    <h3>Storage</h3>
    <p>256GB internal storage.</p>

    <h3>Battery</h3>
    <p>Long-lasting battery.</p>

    <h2>Price</h2>

    <p>$599</p>
</body>
</html>
```

### **7.3. ساخت صفحه مستندات برنامه‌نویسی**

این مثال به ساختار جزوه‌ها و مستندات آموزشی نیز نزدیک است.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Python Documentation</title>
</head>
<body>
    <h1>Python Documentation</h1>

    <h2>Getting Started</h2>

    <h3>Installation</h3>
    <p>Learn how to install Python.</p>

    <h3>First Program</h3>
    <p>Write your first Python program.</p>

    <h2>Python Basics</h2>

    <h3>Variables</h3>
    <p>Learn about variables.</p>

    <h3>Data Types</h3>
    <p>Understand different data types.</p>

    <h3>Operators</h3>
    <p>Learn about Python operators.</p>

    <h2>Advanced Topics</h2>

    <h3>Object-Oriented Programming</h3>
    <p>Learn about classes and objects.</p>
</body>
</html>
```

## **8. اشتباهات رایج (Common Mistakes)**

### **8.1. استفاده از Heading صرفاً برای بزرگ کردن متن**

اشتباه:

```
<h1>Welcome to My Website</h1>

<h1>This is a large paragraph.</h1>
```

اگر متن دوم عنوان جدیدی نیست، نباید از `h1` برای آن استفاده کنیم.

روش بهتر:

```
<h1>Welcome to My Website</h1>

<p style="font-size: 24px;">
    This is a large paragraph.
</p>
```

### **8.2. استفاده نامنظم از سطوح Heading**

ساختار نامناسب:

```
<h1>HTML Tutorial</h1>

<h4>Introduction</h4>

<h2>HTML Elements</h2>
```

ساختار بهتر:

```
<h1>HTML Tutorial</h1>

<h2>Introduction</h2>

<h2>HTML Elements</h2>
```

در ساختار دوم، رابطه سلسله‌مراتبی واضح‌تر است.

### **8.3. استفاده بیش از حد از h1**

ساختار نامناسب برای یک صفحه آموزشی معمولی:

```
<h1>HTML Tutorial</h1>
<h1>Introduction</h1>
<h1>HTML Elements</h1>
<h1>HTML Attributes</h1>
```

ساختار پیشنهادی:

```
<h1>HTML Tutorial</h1>

<h2>Introduction</h2>

<h2>HTML Elements</h2>

<h2>HTML Attributes</h2>
```

### **8.4. حذف سطح‌های میانی بدون دلیل**

ساختار نامناسب:

```
<h1>HTML Tutorial</h1>

<h2>HTML Elements</h2>

<h4>Opening Tags</h4>
```

اگر `Opening Tags` زیرمجموعه مستقیم `HTML Elements` باشد، بهتر است از `h3` استفاده کنیم.

ساختار بهتر:

```
<h1>HTML Tutorial</h1>

<h2>HTML Elements</h2>

<h3>Opening Tags</h3>
```

نکته: همیشه لازم نیست تمام 6 سطح Heading در هر صفحه استفاده شوند. فقط سطح‌هایی را به کار ببرید که با ساختار واقعی محتوا هماهنگ هستند.

### **8.5. اشتباه گرفتن Heading و Title**

این دو مفهوم متفاوت هستند.

**Title Element:**

```
<head>
    <title>HTML Tutorial</title>
</head>
```

عنوان سند را مشخص می‌کند و معمولاً در تب مرورگر نمایش داده می‌شود.

**Heading Element:**

```
<body>
    <h1>HTML Tutorial</h1>
</body>
```

عنوانی را مشخص می‌کند که در محتوای صفحه نمایش داده می‌شود.

## **9. نکات تکمیلی (Beyond the Source)**

### **9.1. تفاوت Heading و Paragraph**

هر دو برای نمایش متن استفاده می‌شوند، اما کاربرد متفاوتی دارند.

|ویژگی|Heading|Paragraph|
|---|---|---|
|تگ‌ها|`h1` تا `h6`|`p`|
|کاربرد|عنوان‌گذاری|نوشتن متن معمولی|
|نقش ساختاری|ایجاد سلسله‌مراتب محتوا|ایجاد بخش متنی|
|اندازه پیش‌فرض|وابسته به سطح Heading|معمولاً اندازه متن عادی|
|اهمیت معنایی|نشان‌دهنده عنوان و بخش|نشان‌دهنده پاراگراف|

مثال:

```
<h1>Introduction to HTML</h1>

<p>
    HTML is a markup language used to create web pages.
</p>
```

### **9.2. تفاوت Heading و Title**

|ویژگی|HTML Heading|HTML Title|
|---|---|---|
|تگ|`h1` تا `h6`|`title`|
|محل قرارگیری|معمولاً داخل body|داخل head|
|نمایش|در محتوای صفحه|معمولاً در تب مرورگر|
|کاربرد|عنوان‌گذاری محتوای صفحه|تعیین عنوان سند|

مثال:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome to My Website</h1>
</body>
</html>
```

### **9.3. Headingها و ساختار معنایی HTML (Semantic HTML)**

Headingها بخشی از Semantic HTML هستند.

Semantic HTML به استفاده از عناصر HTML براساس معنا و کاربرد واقعی آن‌ها اشاره دارد.

برای مثال:

```
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>

<p>HTML defines the structure of web pages.</p>
```

در این مثال، ساختار عناصر به‌خوبی مفهوم محتوای صفحه را مشخص می‌کند.

استفاده از عناصر معنایی باعث می‌شود ساختار صفحه برای مرورگرها، موتورهای جست‌وجو و فناوری‌های کمکی قابل‌درک‌تر باشد.

### **9.4. Headingها در صفحات فارسی**

در صفحات فارسی نیز از همان عناصر `h1` تا `h6` استفاده می‌کنیم.

برای مشخص کردن زبان و جهت نوشتار می‌توانیم از `lang` و `dir` استفاده کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>آموزش طراحی وب</title>
</head>
<body>
    <h1>آموزش طراحی وب</h1>

    <h2>مفاهیم پایه</h2>

    <h3>HTML</h3>
    <p>ساختار صفحات وب را تعریف می‌کند.</p>

    <h3>CSS</h3>
    <p>ظاهر و طراحی صفحات وب را مدیریت می‌کند.</p>

    <h2>مفاهیم پیشرفته</h2>

    <h3>Responsive Design</h3>
    <p>امکان نمایش مناسب صفحات در اندازه‌های مختلف را فراهم می‌کند.</p>
</body>
</html>
```

### **9.5. Headingها و Table of Contents**

در مستندات و مقالات طولانی می‌توانیم از ساختار Headingها برای ایجاد فهرست مطالب (Table of Contents) استفاده کنیم.

برای مثال:

```
HTML Tutorial
│
├── Introduction
├── HTML Elements
│   ├── Tags
│   └── Attributes
├── HTML Headings
└── HTML Paragraphs
```

چنین ساختاری به کاربران کمک می‌کند بخش‌های مختلف مستندات را سریع‌تر پیدا کنند.

## **10. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Heading|عنوان یا تیتر|
|HTML Heading|عنصر عنوان در HTML|
|Heading Level|سطح عنوان|
|Main Heading|عنوان اصلی|
|Subheading|زیرعنوان|
|Hierarchy|سلسله‌مراتب|
|Document Structure|ساختار سند|
|Section|بخش|
|Subsection|زیربخش|
|Font Size|اندازه فونت|
|Default Font Size|اندازه پیش‌فرض فونت|
|Margin|فاصله بیرونی|
|CSS|زبان استایل‌دهی صفحات وب|
|SEO|بهینه‌سازی برای موتورهای جست‌وجو|
|Search Engine|موتور جست‌وجو|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Assistive Technology|فناوری کمکی|
|Semantic HTML|HTML معنایی|
|Table of Contents|فهرست مطالب|
|Content Structure|ساختار محتوا|

## **11. تمرین‌ها (Exercises)**

### **تمرین 1: استفاده از Headingها**

یک فایل HTML ایجاد کنید که شامل تمام 6 سطح Heading باشد.

برای هر Heading یک متن متفاوت قرار دهید.

### **تمرین 2: ساختار مقاله**

یک صفحه HTML درباره موضوع `Web Development` بسازید.

شرایط:

- یک `h1` برای عنوان اصلی داشته باشد.
    
- حداقل 3 عنوان `h2` داشته باشد.
    
- هر بخش حداقل 2 پاراگراف داشته باشد.
    

### **تمرین 3: ساختار سلسله‌مراتبی**

ساختاری برای یک مقاله با موضوع `Frontend Development` ایجاد کنید.

ساختار موردنظر:

```
Frontend Development (h1)
│
├── HTML (h2)
│   ├── Elements (h3)
│   └── Attributes (h3)
│
├── CSS (h2)
│   ├── Selectors (h3)
│   └── Flexbox (h3)
│
└── JavaScript (h2)
    ├── Variables (h3)
    └── Functions (h3)
```

### **تمرین 4: تغییر اندازه Headingها**

یک صفحه HTML ایجاد کنید و اندازه Headingها را به شکل زیر تنظیم کنید:

|Heading|Font Size|
|---|---|
|h1|50px|
|h2|40px|
|h3|30px|
|h4|25px|
|h5|20px|
|h6|16px|

برای تغییر اندازه از ویژگی `style` و CSS Property به نام `font-size` استفاده کنید.

### **تمرین 5: اصلاح ساختار**

کد زیر را از نظر سلسله‌مراتب Heading اصلاح کنید:

```
<h1>HTML Tutorial</h1>

<h3>Introduction</h3>

<h2>HTML Elements</h2>

<h5>Opening Tags</h5>

<h2>HTML Attributes</h2>

<h4>Global Attributes</h4>
```

### **تمرین 6: تشخیص Heading و Title**

یک سند HTML ایجاد کنید که:

- عنوان تب مرورگر آن `My Learning Page` باشد.
    
- عنوان اصلی محتوای صفحه `Welcome to My Website` باشد.
    
- دو بخش اصلی داشته باشد.
    
- هر بخش حداقل یک زیرعنوان داشته باشد.
    

### **تمرین 7: ساختار فارسی**

یک صفحه آموزشی فارسی درباره Frontend Development بسازید.

الزامات:

- استفاده از `lang="fa"` و `dir="rtl"`
    
- استفاده از یک `h1`
    
- استفاده از حداقل 3 عدد `h2`
    
- استفاده از چند `h3`
    
- استفاده از Paragraph برای توضیحات
    

## **12. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Headings</title>
</head>
<body>
    <h1>Heading 1</h1>
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>
</body>
</html>
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html>
<head>
    <title>Web Development</title>
</head>
<body>
    <h1>Web Development</h1>

    <h2>Frontend Development</h2>
    <p>Frontend is the visible part of a website.</p>
    <p>It includes HTML, CSS, and JavaScript.</p>

    <h2>Backend Development</h2>
    <p>Backend handles server-side operations.</p>
    <p>It manages data and application logic.</p>

    <h2>Full Stack Development</h2>
    <p>Full Stack developers work with frontend and backend.</p>
    <p>They understand different parts of a web application.</p>
</body>
</html>
```

### **پاسخ تمرین 3**

```
<!DOCTYPE html>
<html>
<head>
    <title>Frontend Development</title>
</head>
<body>
    <h1>Frontend Development</h1>

    <h2>HTML</h2>

    <h3>Elements</h3>
    <p>HTML elements define the structure of a webpage.</p>

    <h3>Attributes</h3>
    <p>Attributes provide additional information.</p>

    <h2>CSS</h2>

    <h3>Selectors</h3>
    <p>Selectors target HTML elements.</p>

    <h3>Flexbox</h3>
    <p>Flexbox is a layout system in CSS.</p>

    <h2>JavaScript</h2>

    <h3>Variables</h3>
    <p>Variables store data.</p>

    <h3>Functions</h3>
    <p>Functions contain reusable blocks of code.</p>
</body>
</html>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html>
<head>
    <title>Heading Sizes</title>
</head>
<body>
    <h1 style="font-size: 50px;">Heading 1</h1>
    <h2 style="font-size: 40px;">Heading 2</h2>
    <h3 style="font-size: 30px;">Heading 3</h3>
    <h4 style="font-size: 25px;">Heading 4</h4>
    <h5 style="font-size: 20px;">Heading 5</h5>
    <h6 style="font-size: 16px;">Heading 6</h6>
</body>
</html>
```

### **پاسخ تمرین 5**

```
<h1>HTML Tutorial</h1>

<h2>Introduction</h2>

<h2>HTML Elements</h2>

<h3>Opening Tags</h3>

<h2>HTML Attributes</h2>

<h3>Global Attributes</h3>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html>
<head>
    <title>My Learning Page</title>
</head>
<body>
    <h1>Welcome to My Website</h1>

    <h2>About Me</h2>

    <h3>My Background</h3>
    <p>I am learning web development.</p>

    <h2>My Skills</h2>

    <h3>Frontend Skills</h3>
    <p>HTML, CSS, and JavaScript.</p>
</body>
</html>
```

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>آموزش Frontend Development</title>
</head>
<body>
    <h1>آموزش Frontend Development</h1>

    <h2>HTML</h2>

    <h3>عناصر HTML</h3>
    <p>HTML برای تعریف ساختار صفحات وب استفاده می‌شود.</p>

    <h3>ویژگی‌های HTML</h3>
    <p>ویژگی‌ها اطلاعات اضافی درباره عناصر ارائه می‌دهند.</p>

    <h2>CSS</h2>

    <h3>Selectors</h3>
    <p>با Selectorها می‌توانیم عناصر HTML را انتخاب کنیم.</p>

    <h2>JavaScript</h2>

    <h3>Variables</h3>
    <p>متغیرها برای نگهداری داده‌ها استفاده می‌شوند.</p>
</body>
</html>
```

## **13. پروژه کوچک (Mini Project)**

Mini Project

**عنوان پروژه: ساخت مستندات آموزشی با Headingها**

در این پروژه باید یک صفحه مستندات آموزشی درباره Frontend Development ایجاد کنید.

ساختار پیشنهادی:

```
Frontend-Documentation/
│
└── index.html
```

**الزامات پروژه:**

**1. عنوان اصلی**

- یک `h1` برای عنوان اصلی مستندات قرار دهید.
    
- عنوان باید موضوع کلی صفحه را مشخص کند.
    

**2. بخش‌های اصلی**

- یک بخش برای HTML ایجاد کنید.
    
- یک بخش برای CSS ایجاد کنید.
    
- یک بخش برای JavaScript ایجاد کنید.
    
- عنوان هر بخش را با `h2` مشخص کنید.
    

**3. زیر‌بخش‌ها**

- برای هر بخش حداقل 2 زیرعنوان با `h3` ایجاد کنید.
    
- در صورت نیاز می‌توانید از `h4` برای زیر‌بخش‌های بیشتر استفاده کنید.
    

**4. توضیحات**

- برای هر عنوان حداقل یک Paragraph بنویسید.
    
- توضیحات باید با موضوع عنوان مرتبط باشند.
    

**5. استایل**

- اندازه Headingها را با CSS تنظیم کنید.
    
- برای استایل‌دهی بهتر از فایل CSS جداگانه استفاده کنید.
    

**نمونه ساختار نهایی:**

```
Frontend Documentation
│
├── HTML
│   ├── Introduction
│   └── Elements
│
├── CSS
│   ├── Introduction
│   └── Selectors
│
└── JavaScript
    ├── Introduction
    └── Variables
```

## **14. سؤالات ارزیابی و مصاحبه (Review Questions)**

**1. در HTML چند سطح Heading وجود دارد؟**

6 سطح، از `h1` تا `h6`.

**2. مهم‌ترین سطح Heading کدام است؟**

`h1`.

**3. کم‌اهمیت‌ترین سطح Heading کدام است؟**

`h6`.

**4. از h1 برای چه کاری استفاده می‌کنیم؟**

برای مشخص کردن عنوان اصلی صفحه یا موضوع اصلی محتوا.

**5. از h2 برای چه کاری استفاده می‌کنیم؟**

برای مشخص کردن بخش‌های اصلی صفحه.

**6. از h3 برای چه کاری استفاده می‌کنیم؟**

برای مشخص کردن زیر‌بخش‌های یک بخش اصلی.

**7. آیا Headingها فقط برای بزرگ کردن متن هستند؟**

خیر. وظیفه اصلی آن‌ها مشخص کردن ساختار و سلسله‌مراتب محتوای صفحه است.

**8. چگونه اندازه Heading را تغییر می‌دهیم؟**

با استفاده از CSS Property به نام `font-size`.

**9. چرا Headingها برای SEO اهمیت دارند؟**

زیرا به موتورهای جست‌وجو کمک می‌کنند ساختار و موضوع بخش‌های مختلف صفحه را بهتر درک کنند.

**10. چرا استفاده از Headingهای منطقی برای Accessibility اهمیت دارد؟**

زیرا فناوری‌های کمکی مانند Screen Reader می‌توانند از آن‌ها برای پیمایش و درک ساختار صفحه استفاده کنند.

**11. تفاوت h1 و title چیست؟**

`h1` عنوانی است که در محتوای صفحه نمایش داده می‌شود؛ `title` عنوان سند است که معمولاً در تب مرورگر نمایش داده می‌شود.

**12. آیا باید در هر صفحه دقیقاً از 6 سطح Heading استفاده کنیم؟**

خیر. فقط از سطح‌هایی استفاده می‌کنیم که برای ساختار محتوای صفحه لازم هستند.

**13. آیا استفاده از چند h1 از نظر HTML ممنوع است؟**

خیر، اما استفاده از یک عنوان اصلی و سپس Headingهای سطح پایین‌تر معمولاً ساختار واضح‌تری ایجاد می‌کند.

**پایان فصل 5 - HTML Headings**