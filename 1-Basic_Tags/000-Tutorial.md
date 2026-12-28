# **🎓 فصل 1 - آشنایی با HTML (Introduction to HTML)**

## **1. مقدمه (Introduction)**

**HTML (HyperText Markup Language)** زبان استاندارد نشانه‌گذاری برای ساخت صفحات وب است. تقریباً تمام وب‌سایت‌هایی که در اینترنت مشاهده می‌کنیم، برای تعریف ساختار و محتوای خود از HTML استفاده می‌کنند.

HTML به مرورگر می‌گوید:

- چه محتوایی در صفحه وجود دارد.
- کدام قسمت عنوان است.
- کدام قسمت پاراگراف است.
- چه تصاویری باید نمایش داده شوند.
- چه لینک‌هایی وجود دارند.
- اطلاعات چگونه دسته‌بندی و سازمان‌دهی شوند.
- کدام بخش‌ها فرم، جدول، فهرست یا محتوای چندرسانه‌ای هستند.

HTML به‌تنهایی مسئول طراحی ظاهری یا منطق تعاملی وب‌سایت نیست؛ بلکه در کنار CSS و JavaScript استفاده می‌شود.

### **چرا باید HTML یاد بگیریم؟**

HTML اولین قدم در مسیر توسعه وب (Web Development) است.

بدون شناخت HTML، درک صحیح بسیاری از مفاهیم Frontend دشوار خواهد بود.

مهم‌ترین کاربردهای HTML:
- ساختاردهی صفحات وب
- نمایش متن، تصویر، ویدئو و صوت
- ایجاد لینک بین صفحات
- ساخت فرم‌های ثبت‌نام و ورود
- ایجاد جدول‌ها و فهرست‌ها
- تعریف ساختار معنایی صفحات (Semantic Structure)
- کمک به دسترس‌پذیری (Accessibility)
- کمک به موتورهای جستجو برای درک محتوای صفحه (SEO)

### **ارتباط HTML با CSS و JavaScript**

در توسعه Frontend معمولاً از 3 فناوری اصلی استفاده می‌کنیم:
ساختار و محتوای صفحه را تعریف می‌کند.
مثال: عنوان، پاراگراف، تصویر و دکمه.

**CSS – Presentation**
ظاهر و نحوه نمایش صفحه را کنترل می‌کند.
مثال: رنگ، اندازه، فونت، فاصله و چیدمان.

**JavaScript – Behavior**
رفتار و تعاملات صفحه را مدیریت می‌کند.
مثال: کلیک، اعتبارسنجی فرم و تغییر محتوای صفحه.

برای درک بهتر، یک وب‌سایت را مانند یک ساختمان در نظر بگیر:

- HTML: اسکلت و ساختار ساختمان
- CSS: طراحی داخلی، رنگ و دکوراسیون
- JavaScript: سیستم‌های هوشمند و امکانات تعاملی

## **2. توضیح مفهومی (Main Explanation)**

### **2.1. HTML چیست؟**
HTML مخفف عبارت زیر است:
**HyperText Markup Language**

معنی اجزای این عبارت:

| واژه      | معنی        | توضیح                                                 |
| --------- | ----------- | ----------------------------------------------------- |
| HyperText | ابرمتن      | متنی که می‌تواند به صفحات یا منابع دیگر لینک شود.     |
| Markup    | نشانه‌گذاری | استفاده از تگ‌ها برای مشخص کردن ساختار و معنای محتوا. |
| Language  | زبان        | مجموعه‌ای از قواعد و ساختارهای مشخص برای تعریف محتوا. |

نکته مهم: HTML یک زبان برنامه‌نویسی (Programming Language) نیست؛ بلکه یک زبان نشانه‌گذاری (Markup Language) است.

تفاوت اصلی این است که HTML برای تعریف ساختار محتوا استفاده می‌شود، اما زبان‌های برنامه‌نویسی قابلیت اجرای منطق، محاسبات و الگوریتم‌ها را دارند.

### **2.2. HTML چگونه کار می‌کند؟**

فرایند نمایش یک صفحه HTML به‌صورت ساده به شکل زیر است:

1. توسعه‌دهنده یک فایل HTML ایجاد می‌کند.
2. کد HTML در فایل ذخیره می‌شود.
3. مرورگر (Browser) فایل را دریافت می‌کند.
4. مرورگر کد HTML را تجزیه می‌کند (Parsing).
5. مرورگر ساختار درختی DOM را ایجاد می‌کند.
6. مرورگر با کمک CSS و JavaScript صفحه را پردازش می‌کند.
7. نتیجه نهایی روی صفحه نمایش داده می‌شود.

**DOM (Document Object Model)** یک مدل درختی از عناصر HTML است که مرورگر آن را ایجاد می‌کند و JavaScript می‌تواند از طریق آن به عناصر صفحه دسترسی داشته باشد.

### **2.3. HTML Element چیست؟**

در HTML، برای تعریف محتوا از عنصر یا Element استفاده می‌کنیم.

یک عنصر HTML معمولاً از قسمت‌های زیر تشکیل می‌شود:
مثال:
```
<p>Hello World</p>
```

اجزای این مثال:

|قسمت|مقدار|توضیح|
|---|---|---|
|Opening Tag|`<p>`|تگ شروع عنصر|
|Content|`Hello World`|محتوای عنصر|
|Closing Tag|`</p>`|تگ پایان عنصر|
|Element|کل عبارت|عنصر کامل HTML|

### **2.4. HTML Tag چیست؟**
Tag یا تگ، نشانه‌ای است که معمولاً داخل علامت‌های زاویه‌ای قرار می‌گیرد.

مثال:
```
<h1>Welcome</h1>
<p>This is a paragraph.</p>
```

در این مثال:

- `<h1>` برای تعریف عنوان اصلی استفاده می‌شود.
- `<p>` برای تعریف پاراگراف استفاده می‌شود.

تفاوت Tag و Element:

- **Tag:** فقط نشانه شروع یا پایان است.
- **Element:** ساختار کامل شامل تگ‌ها و محتوای مربوط به آن‌ها است.

### **2.5. انواع عناصر HTML**

عناصر HTML از نظر ساختار به چند دسته تقسیم می‌شوند.

**الف) عناصر معمولی (Normal Elements)**

این عناصر معمولاً دارای تگ شروع و تگ پایان هستند.

```
<h1>HTML Tutorial</h1>
<p>Learning HTML is easy.</p>
```

**ب) عناصر بدون محتوای داخلی (Void Elements)**

این عناصر تگ پایان جداگانه ندارند و نمی‌توانند محتوای داخلی داشته باشند.

```
<img src="image.jpg" alt="Sample Image">

<br>

<hr>

<input type="text">
```

چند نمونه مهم:

|Element|کاربرد|
|---|---|
|`<img>`|نمایش تصویر|
|`<br>`|ایجاد شکست خط|
|`<hr>`|ایجاد جداکننده موضوعی|
|`<input>`|دریافت اطلاعات از کاربر|
|`<meta>`|تعریف اطلاعات متادیتا|
|`<link>`|ارتباط با منابع خارجی|

> نکته: در HTML، نوشتن `/` در انتهای Void Element مانند `<br />` مجاز است، اما برای HTML معمولی ضروری نیست.

### **2.6. HTML Attribute چیست؟**

Attribute یا ویژگی، اطلاعات اضافی درباره یک عنصر HTML ارائه می‌دهد.

مثال:
```
<a href="https://example.com">Visit Website</a>
```

در این مثال:
- `a` نوع عنصر را مشخص می‌کند.
- `href` یک Attribute است.
- `https://example.com` مقدار Attribute است.

ساختار عمومی:
```
<tag attribute="value">Content</tag>
```

نمونه‌های دیگر:
```
<img src="photo.jpg" alt="A beautiful landscape">

<input type="text" placeholder="Enter your name">

<p class="description">HTML Tutorial</p>
```

### **2.7. ساختار درختی HTML (Nested Elements)**

عناصر HTML می‌توانند داخل یکدیگر قرار بگیرند. به این مفهوم Nesting گفته می‌شود.

مثال:
```
<div>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</div>
```

در این مثال:

- `div` عنصر والد (Parent) است.
- `h1` و `p` عناصر فرزند (Children) هستند.
- `h1` و `p` نسبت به یکدیگر عناصر خواهر و برادر (Siblings) محسوب می‌شوند.

**قانون مهم:** عناصر باید به ترتیب صحیح باز و بسته شوند.

صحیح:
```
<div>
    <p>Hello <strong>World</strong></p>
</div>
```

اشتباه:
```
<div>
    <p>Hello <strong>World</p></strong>
</div>
```

## **3. ساختار و قواعد HTML (Syntax / Structure / Rules)**

### **3.1. ساختار استاندارد یک سند HTML**

هر صفحه HTML باید دارای ساختار مشخصی باشد.

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
</head>

<body>
    <h1>Hello World</h1>
    <p>This is my first HTML page.</p>
</body>

</html>
```

بررسی اجزای ساختار:

|بخش|کاربرد|
|---|---|
|`<!DOCTYPE html>`|معرفی سند به‌عنوان HTML مدرن|
|`<html>`|عنصر ریشه سند|
|`lang="en"`|مشخص کردن زبان اصلی سند|
|`<head>`|نگهداری اطلاعات و تنظیمات سند|
|`<meta charset="UTF-8">`|تعیین کدگذاری کاراکترها|
|`<meta name="viewport">`|تنظیم نحوه نمایش در دستگاه‌های مختلف|
|`<title>`|تعیین عنوان صفحه در مرورگر|
|`<body>`|نگهداری محتوای قابل نمایش صفحه|

### **3.2. معرفی قسمت‌های اصلی**

**DOCTYPE**

```
<!DOCTYPE html>
```

این دستور در ابتدای سند قرار می‌گیرد و به مرورگر اعلام می‌کند که سند از استاندارد HTML مدرن استفاده می‌کند.

DOCTYPE یک HTML Element معمولی نیست.

**HTML Element**

```
<html lang="en">
    ...
</html>
```

عنصر ریشه سند است و تمام عناصر اصلی صفحه داخل آن قرار می‌گیرند.

**Head Element**

```
<head>
    <title>My Website</title>
    <meta charset="UTF-8">
</head>
```

این بخش برای اطلاعاتی استفاده می‌شود که معمولاً مستقیماً در محتوای صفحه نمایش داده نمی‌شوند.

موارد متداول:
- عنوان صفحه
- اطلاعات متادیتا
- اتصال فایل CSS
- اطلاعات مربوط به نمایش صفحه
- منابع موردنیاز سند

**Body Element**

```
<body>
    <h1>Welcome</h1>
    <p>This is my website.</p>
</body>
```

محتوای اصلی قابل مشاهده صفحه در این قسمت قرار می‌گیرد.

### **3.3. قواعد نوشتن HTML**

- تگ‌ها باید داخل علامت‌های `<` و `>` قرار بگیرند.
- نام تگ‌ها معمولاً به‌صورت حروف کوچک نوشته می‌شود.
- عناصر معمولی باید به‌درستی بسته شوند.
- عناصر باید Nesting صحیح داشته باشند.
- Attributeها باید در تگ شروع نوشته شوند.
- بهتر است مقدار Attributeها داخل کوتیشن قرار بگیرد.
- برای خوانایی بیشتر، از Indentation استفاده شود.
- برای زبان فارسی، از `lang="fa"` استفاده شود.
- برای نمایش صحیح حروف فارسی، از UTF-8 استفاده شود.

نمونه مناسب:

```
<!DOCTYPE html>
<html lang="fa">
<head>
    <meta charset="UTF-8">
    <title>وب‌سایت من</title>
</head>
<body>
    <h1>سلام دنیا</h1>
    <p>به اولین وب‌سایت من خوش آمدید.</p>
</body>
</html>
```

### **3.4. پسوند فایل HTML**

فایل‌های HTML معمولاً با یکی از پسوندهای زیر ذخیره می‌شوند:

- `.html`
- `.htm`

مثال:

```
index.html
about.html
contact.html
```

پسوند `.html` در پروژه‌های امروزی رایج‌تر است.

## **4. مثال‌های آموزشی (Examples)**

در این قسمت با چند مثال ساده، نحوه استفاده از HTML را تمرین می‌کنیم.

### **مثال 1: ساخت اولین صفحه HTML**

**هدف:** نمایش یک عنوان و یک پاراگراف در مرورگر.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>First Page</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Welcome to HTML.</p>
</body>
</html>
```

**نتیجه مورد انتظار:**

# **Hello World**

Welcome to HTML.

نمایش تقریبی صفحه در مرورگر

توضیحات:

- `h1` عنوان اصلی صفحه را مشخص می‌کند.
- `p` برای نمایش پاراگراف استفاده می‌شود.
- `title` عنوان سند را مشخص می‌کند.
- `body` محتوای قابل مشاهده را در خود نگهداری می‌کند.

### **مثال 2: استفاده از Attribute**

**هدف:** ایجاد لینک به یک وب‌سایت دیگر.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>HTML Links</title>
</head>
<body>
    <h1>Useful Website</h1>

    <a href="https://www.google.com">
        Visit Google
    </a>
</body>
</html>
```

توضیحات:
- `a` عنصر ایجاد لینک است.
- `href` آدرس مقصد لینک را مشخص می‌کند.
- متن داخل عنصر، محتوایی است که کاربر روی آن کلیک می‌کند.

### **مثال 3: استفاده از تصاویر**

**هدف:** نمایش یک تصویر در صفحه وب.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>HTML Images</title>
</head>
<body>
    <h1>My Image</h1>

    <img
        src="images/photo.jpg"
        alt="A beautiful landscape"
        width="400"
    >
</body>
</html>
```

توضیحات:

- `img` برای نمایش تصویر است.
- `src` مسیر تصویر را مشخص می‌کند.
- `alt` متن جایگزین تصویر است.
- `width` عرض تصویر را مشخص می‌کند.

### **مثال 4: ساختار تو در تو**

**هدف:** ساخت یک بخش شامل عنوان، توضیحات و لینک.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>My Website</title>
</head>
<body>

    <div>
        <h1>About Me</h1>

        <p>
            I am learning HTML and Web Development.
        </p>

        <a href="about.html">Read More</a>
    </div>

</body>
</html>
```

توضیحات:
- `div` یک بخش عمومی برای گروه‌بندی عناصر است.
- `h1` عنوان بخش را مشخص می‌کند.
- `p` توضیحات را نمایش می‌دهد.
- `a` کاربر را به صفحه دیگری هدایت می‌کند.

### **مثال 5: یک صفحه HTML با ساختار بهتر**

**هدف:** استفاده از عناصر معنایی HTML برای سازمان‌دهی صفحه.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
</head>
<body>

    <header>
        <h1>My Portfolio</h1>

        <nav>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
        </nav>
    </header>

    <main>
        <section id="about">
            <h2>About Me</h2>
            <p>I am a Frontend Developer.</p>
        </section>

        <section id="skills">
            <h2>My Skills</h2>
            <p>HTML, CSS, JavaScript</p>
        </section>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

در این مثال از عناصر Semantic استفاده شده است:
- `header`: بخش سربرگ
- `nav`: بخش ناوبری
- `main`: محتوای اصلی
- `section`: بخش مستقل از محتوا
- `footer`: بخش پایانی صفحه

## **5. مثال‌های کاربردی (Practical Examples)**

HTML در پروژه‌های واقعی کاربردهای بسیار زیادی دارد.

### **5.1. ساخت وب‌سایت شخصی (Personal Website)**

با HTML می‌توان ساختار یک وب‌سایت شخصی را ایجاد کرد.

بخش‌های احتمالی:
- Header
- Navigation
- About Me
- Skills
- Projects
- Contact
- Footer

### **5.2. ساخت صفحه ورود (Login Page)**

HTML برای تعریف فرم ورود استفاده می‌شود.

```
<form>
    <label for="username">Username:</label>
    <input type="text" id="username">

    <label for="password">Password:</label>
    <input type="password" id="password">

    <button type="submit">Login</button>
</form>
```

این کد ساختار فرم را ایجاد می‌کند؛ اما برای احراز هویت واقعی، به منطق سمت سرور یا یک سیستم احراز هویت نیاز داریم.

### **5.3. ساخت صفحه محصولات (Product Page)**

```
<article>
    <img src="product.jpg" alt="Laptop">

    <h2>Laptop</h2>

    <p>A powerful laptop for developers.</p>

    <p>Price: $999</p>

    <button type="button">Buy Now</button>
</article>
```

### **5.4. ساخت مستندات آموزشی (Documentation)**

HTML برای ساخت مستندات فنی، راهنماها و صفحات آموزشی نیز استفاده می‌شود.

برای مثال:
- عنوان فصل‌ها
- توضیحات مفاهیم
- نمونه کدها
- جدول‌ها
- فهرست مطالب
- لینک بین بخش‌های مختلف

## **6. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: فراموش کردن تگ پایانی**

اشتباه:

```
<p>Hello World
```

روش صحیح:

```
<p>Hello World</p>
```

توضیح: عناصر معمولی باید به‌درستی بسته شوند. البته برخی عناصر مانند `img` تگ پایانی ندارند.

### **اشتباه 2: Nesting اشتباه**

اشتباه:

```
<p>
    Hello <strong>World</p>
</strong>
```

روش صحیح:

```
<p>
    Hello <strong>World</strong>
</p>
```

توضیح: عناصر باید به ترتیب معکوس باز شدن، بسته شوند.

### **اشتباه 3: استفاده از عنصر اشتباه برای هدف موردنظر**

اشتباه:

```
<h1>This is a paragraph.</h1>
```

اگر محتوا واقعاً یک پاراگراف است، بهتر است از `p` استفاده شود:

```
<p>This is a paragraph.</p>
```

توضیح: عناصر HTML باید بر اساس معنای محتوا انتخاب شوند، نه صرفاً ظاهر پیش‌فرض آن‌ها.

### **اشتباه 4: فراموش کردن Attribute مربوط به تصویر**

اشتباه:

```
<img src="photo.jpg">
```

روش بهتر:

```
<img src="photo.jpg" alt="A mountain landscape">
```

توضیح: `alt` به دسترس‌پذیری کمک می‌کند و در صورت بارگذاری نشدن تصویر نیز می‌تواند متن جایگزین نمایش دهد.

### **اشتباه 5: قرار دادن محتوای صفحه داخل Head**

اشتباه:

```
<head>
    <h1>Hello World</h1>
</head>
```

روش صحیح:

```
<head>
    <title>My Website</title>
</head>

<body>
    <h1>Hello World</h1>
</body>
```

توضیح: محتوای اصلی قابل مشاهده باید در `body` قرار بگیرد.

### **اشتباه 6: استفاده بیش از حد از Div**

اشتباه:
```
<div>
    <div>Website Header</div>
    <div>Navigation</div>
    <div>Main Content</div>
    <div>Footer</div>
</div>
```

روش بهتر:
```
<header>
    Website Header
</header>

<nav>
    Navigation
</nav>

<main>
    Main Content
</main>

<footer>
    Footer
</footer>
```

توضیح: عناصر Semantic معنای محتوای صفحه را بهتر مشخص می‌کنند.

## **7. نکات مهم و کلیدی (Key Notes)**

- HTML یک زبان نشانه‌گذاری است، نه زبان برنامه‌نویسی.
- HTML ساختار صفحه را تعریف می‌کند.
- CSS ظاهر صفحه را مدیریت می‌کند.
- JavaScript رفتار و تعاملات صفحه را کنترل می‌کند.
- فایل‌های HTML معمولاً با پسوند `.html` ذخیره می‌شوند.
- `<!DOCTYPE html>` باید در ابتدای سند قرار بگیرد.
- عنصر `html` ریشه سند است.
- عنصر `head` شامل اطلاعات و تنظیمات سند است.
- عنصر `body` شامل محتوای اصلی صفحه است.
- `title` عنوان سند را مشخص می‌کند.
- `meta charset="UTF-8"` برای پشتیبانی از کاراکترهای مختلف استفاده می‌شود.
- `lang` زبان اصلی محتوای سند را مشخص می‌کند.
- عناصر معمولی معمولاً تگ شروع و پایان دارند.
- عناصر Void تگ پایان جداگانه ندارند.
- Attributeها اطلاعات اضافی درباره عناصر ارائه می‌کنند.
- عناصر می‌توانند داخل یکدیگر قرار بگیرند.
- Nesting صحیح برای ساختار معتبر HTML اهمیت دارد.
- بهتر است از عناصر Semantic به‌جای استفاده بی‌دلیل از `div` استفاده شود.
- HTML به‌تنهایی سیستم ورود کاربران یا ذخیره اطلاعات در پایگاه داده ایجاد نمی‌کند.

## **8. نکات تکمیلی و فراتر از منبع (Beyond the Source)**

### **8.1. HTML5 چیست؟**

HTML5 نام نسخه مهمی از HTML است که قابلیت‌های جدیدی برای ساخت صفحات وب معرفی کرد.

از جمله:
- عناصر Semantic مانند `header`، `footer` و `article`
- پشتیبانی بهتر از Audio و Video
- قابلیت‌های Canvas و SVG
- بهبود ساختار فرم‌ها
- امکانات مرتبط با Web Applications

امروزه استاندارد HTML به‌صورت Living Standard توسعه پیدا می‌کند؛ بنابراین بهتر است HTML را یک فناوری در حال تکامل بدانیم، نه استانداردی که در نسخه HTML5 متوقف شده باشد.

### **8.2. تفاوت HTML و XHTML**

|ویژگی|HTML|XHTML|
|---|---|---|
|مبنا|استاندارد HTML|HTML مبتنی بر قواعد XML|
|حساسیت به ساختار|قواعد HTML|سخت‌گیری XML|
|حروف تگ‌ها|معمولاً کوچک|کوچک|
|بستن عناصر|مطابق قواعد HTML|باید مطابق قواعد XML باشد|
|Attributeها|قواعد HTML|باید مقداردهی صحیح داشته باشند|

در توسعه معمول وب، استفاده از HTML مدرن رایج‌تر است.

### **8.3. Semantic HTML چیست؟**

Semantic HTML به معنای استفاده از عناصر بر اساس مفهوم و نقش واقعی آن‌ها است.

مقایسه:

روش عمومی:

```
<div class="header">
    My Website
</div>
```

روش معنایی:

```
<header>
    My Website
</header>
```

برخی عناصر مهم Semantic:

|Element|مفهوم|
|---|---|
|`header`|سربرگ|
|`nav`|ناوبری|
|`main`|محتوای اصلی|
|`section`|بخش موضوعی|
|`article`|محتوای مستقل|
|`aside`|محتوای جانبی|
|`footer`|پابرگ|

استفاده صحیح از این عناصر می‌تواند در دسترس‌پذیری، نگهداری کد و درک ساختار صفحه توسط موتورهای جستجو مؤثر باشد.

### **8.4. HTML و Accessibility**

Accessibility به معنای قابل استفاده بودن وب‌سایت برای افراد با توانایی‌ها و شرایط مختلف است.

HTML نقش مهمی در دسترس‌پذیری دارد.

مثال:

```
<label for="email">Email Address</label>

<input
    type="email"
    id="email"
    name="email"
>
```

استفاده از `label` باعث می‌شود ورودی فرم معنای مشخص‌تری داشته باشد و کاربران ابزارهای کمکی بتوانند بهتر با آن تعامل کنند.

### **8.5. HTML و SEO**

SEO مخفف Search Engine Optimization است.

HTML می‌تواند به موتورهای جستجو برای شناخت بهتر محتوای صفحات کمک کند.

نمونه:

```
<head>
    <title>HTML Tutorial for Beginners</title>

    <meta
        name="description"
        content="Learn HTML from beginner to advanced."
    >
</head>
```

موارد مهم:
- عنوان مناسب برای صفحه
- توضیحات متا (Meta Description)
- ساختار صحیح Headingها
- استفاده از عناصر Semantic
- متن جایگزین مناسب برای تصاویر
- ساختار منطقی لینک‌ها

> نکته: استفاده از HTML معنایی به‌تنهایی تضمین‌کننده رتبه بهتر در موتورهای جستجو نیست.

### **8.6. HTML و DOM**

وقتی مرورگر یک سند HTML را دریافت می‌کند، ساختار آن را به شکل یک درخت از اشیا نمایش می‌دهد.

مثال:

```
<body>
    <h1>Hello</h1>
    <p>Welcome</p>
</body>
```

نمای ساده DOM:

```
Document
└── html
    ├── head
    └── body
        ├── h1
        │   └── "Hello"
        └── p
            └── "Welcome"
```

JavaScript می‌تواند از طریق DOM عناصر را پیدا کند، تغییر دهد، حذف کند یا عناصر جدیدی بسازد.

### **8.7. مسیر یادگیری HTML**

صفحه آموزشی W3Schools فقط به ساختار اولیه HTML محدود نیست و موضوعات متنوعی را پوشش می‌دهد.

مسیر موضوعی آن را می‌توان به این شکل دسته‌بندی کرد:

## **HTML Learning Roadmap**

1. **HTML Fundamentals**
    Introduction، Editors، Basic، Elements، Attributes
2. **Text and Formatting**
    Headings، Paragraphs، Styles، Formatting، Quotations، Comments
3. **Links and Media**
    Links، Images، Favicon، Audio، Video
4. **HTML Data Structures**
    Tables، Lists، Forms، Input Types
5. **HTML Layout**
    Block & Inline، Div، Classes، ID، Layout، Responsive
6. **Semantic HTML**
    Semantic Elements، Accessibility، ARIA
7. **Advanced HTML**
    Canvas، SVG، Iframes، APIs، Web Components، Security

این دسته‌بندی یک نقشه یادگیری پیشنهادی بر اساس سرفصل‌های موجود در W3Schools است، نه ترتیب اجباری استاندارد HTML.

## **9. واژه‌نامه تخصصی (Glossary)**

|اصطلاح انگلیسی|معادل فارسی|توضیح|
|---|---|---|
|HTML|زبان نشانه‌گذاری|زبان استاندارد ساختار صفحات وب|
|HyperText|ابرمتن|متن دارای ارتباط با منابع دیگر|
|Markup Language|زبان نشانه‌گذاری|زبان تعریف ساختار و معنای محتوا|
|Tag|تگ|نشانه شروع یا پایان یک عنصر|
|Element|عنصر|ساختار کامل HTML|
|Attribute|ویژگی|اطلاعات اضافی یک عنصر|
|Content|محتوا|اطلاعات داخل عنصر|
|Nesting|تودرتویی|قرارگیری عناصر داخل یکدیگر|
|Parent|والد|عنصر دربرگیرنده عناصر دیگر|
|Child|فرزند|عنصری که داخل عنصر دیگری قرار دارد|
|Sibling|خواهر و برادر|عناصری با والد مشترک|
|Void Element|عنصر بدون تگ پایان|عنصری که محتوای داخلی ندارد|
|DOCTYPE|نوع سند|اعلام نوع و استاندارد سند|
|Head|سربرگ سند|محل قرارگیری اطلاعات متادیتا|
|Body|بدنه سند|محل محتوای اصلی صفحه|
|DOM|مدل شیء سند|نمایش درختی ساختار صفحه|
|Semantic HTML|HTML معنایی|استفاده از عناصر بر اساس مفهوم|
|Accessibility|دسترس‌پذیری|امکان استفاده افراد مختلف از وب‌سایت|
|SEO|بهینه‌سازی موتور جستجو|بهبود قابلیت شناسایی محتوا توسط موتورهای جستجو|
|Browser|مرورگر|نرم‌افزار نمایش صفحات وب|
|Parsing|تجزیه|پردازش ساختار کد|
|Metadata|فراداده|اطلاعات توصیفی درباره سند|

## **10. سوالات تمرینی (Exercises)**

تمرین‌ها را بدون مراجعه به پاسخ‌ها حل کن.

### **تمرین 1 - مفهومی (Beginner)**

به سؤالات زیر پاسخ بده:
- HTML مخفف چیست؟
- آیا HTML یک زبان برنامه‌نویسی است؟ چرا؟
- تفاوت HTML، CSS و JavaScript چیست؟
- تفاوت Tag و Element چیست؟

### **تمرین 2 - تشخیص ساختار (Beginner)**

کد زیر را بررسی کن:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Learning HTML</p>
</body>
</html>
```

به سؤالات پاسخ بده:

- عنصر ریشه کدام است؟
- کدام قسمت عنوان صفحه را مشخص می‌کند؟
- کدام قسمت محتوای قابل مشاهده را نگهداری می‌کند؟
- چند عنصر درون `body` قرار گرفته‌اند؟

### **تمرین 3 - اصلاح کد (Intermediate)**

اشکالات کد زیر را پیدا و اصلاح کن:

```
<html>
<head>
    <h1>My Website</h1>
</head>

<body>
    <p>Hello World
    <strong>Welcome</p>
    </strong>
</body>
```

### **تمرین 4 - ساخت صفحه شخصی (Intermediate)**

یک صفحه HTML بساز که شامل موارد زیر باشد:
- عنوان صفحه: `My Profile`
- یک عنوان اصلی با نام خودت
- یک پاراگراف درباره خودت
- یک تصویر
- یک لینک به یک وب‌سایت دلخواه
- یک بخش برای معرفی مهارت‌ها

از ساختار استاندارد HTML استفاده کن.

### **تمرین 5 - پروژه کوچک (Advanced)**

یک صفحه معرفی محصول بساز.

موارد موردنیاز:
- Header
- Navigation
- تصویر محصول
- نام محصول
- توضیحات
- قیمت
- دکمه خرید
- Footer

در این تمرین از عناصر Semantic و ساختار صحیح HTML استفاده کن.

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

- HTML مخفف HyperText Markup Language است.
- HTML زبان نشانه‌گذاری است، زیرا برای تعریف ساختار محتوا استفاده می‌شو و به‌تنهایی زبان اجرای الگوریتم‌ها نیست.
- HTML ساختار، CSS ظاهر و JavaScript رفتار صفحه را مدیریت می‌کند.
- Tag نشانه شروع یا پایان است؛ Element ساختار کامل شامل تگ و محتوای مربوط به آن است.

### **پاسخ تمرین 2**

- عنصر ریشه: `html`
- عنوان صفحه: `title`
- محتوای قابل مشاهده: `body`
- تعداد عناصر مستقیم داخل `body`: برابر با 2 عنصر (`h1` و `p`)

### **پاسخ تمرین 3**

کد اصلاح‌شده:
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>My Website</title>
</head>

<body>
    <h1>My Website</h1>

    <p>
        Hello World
        <strong>Welcome</strong>
    </p>
</body>

</html>
```

اشکالات اصلاح‌شده:
- اضافه شدن `DOCTYPE`
- انتقال `h1` از `head` به `body`
- بسته شدن صحیح `p`
- بسته شدن صحیح `strong`
- اضافه شدن `title` برای عنوان سند
- اضافه شدن کدگذاری UTF-8

### **پاسخ تمرین 4**

نمونه راه‌حل:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Profile</title>
</head>

<body>

    <header>
        <h1>My Name</h1>
    </header>

    <main>
        <section>
            <h2>About Me</h2>
            <p>I am learning Web Development.</p>
            <img src="profile.jpg" alt="My Profile">
        </section>

        <section>
            <h2>My Skills</h2>
            <p>HTML, CSS, JavaScript</p>
        </section>

        <a href="https://github.com">My GitHub</a>
    </main>

</body>

</html>
```

### **پاسخ تمرین 5**

نمونه ساختار:
```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product Page</title>
</head>

<body>

    <header>
        <h1>My Store</h1>

        <nav>
            <a href="#product">Product</a>
            <a href="#footer">Contact</a>
        </nav>
    </header>

    <main>
        <article id="product">
            <h2>Smartphone</h2>

            <img src="phone.jpg" alt="Smartphone">

            <p>A modern smartphone.</p>

            <p>Price: $500</p>

            <button type="button">Buy Now</button>
        </article>
    </main>

    <footer id="footer">
        <p>Copyright 2026</p>
    </footer>

</body>

</html>
```

## **12. چالش عملی (Mini Project / Challenge)**

پروژه عملی

### **پروژه: ساخت اولین وب‌سایت شخصی (Personal Website)**

**هدف:** استفاده از مفاهیم پایه HTML برای ایجاد یک وب‌سایت چندبخشی.

**ابزارهای موردنیاز:**
- یک Code Editor مانند VS Code
- یک مرورگر مانند Chrome یا Firefox
- یک پوشه برای نگهداری فایل‌های پروژه

**ساختار پیشنهادی پروژه:**

```
personal-website/
│
├── index.html
│
└── images/
    ├── profile.jpg
    └── project.jpg
```

**امکانات موردنیاز:**

|بخش|توضیحات|
|---|---|
|Header|نام و عنوان وب‌سایت|
|Navigation|لینک به بخش‌های مختلف|
|About|معرفی شخصی|
|Skills|معرفی مهارت‌ها|
|Projects|معرفی پروژه‌ها|
|Contact|اطلاعات تماس|
|Footer|اطلاعات پایانی|

**مراحل انجام:**
1. ایجاد پوشه پروژه.
2. ایجاد فایل `index.html`.
3. نوشتن ساختار استاندارد HTML.
4. ایجاد بخش‌های مختلف با Semantic Elements.
5. اضافه کردن تصویر پروفایل.
6. ایجاد لینک‌های داخلی.
7. بررسی صفحه در مرورگر.
8. بررسی و اصلاح اشتباهات HTML.

**نتیجه مورد انتظار:**

یک وب‌سایت شخصی ساده که ساختار آن کاملاً با HTML ایجاد شده باشد.

فعلاً نیازی به CSS یا JavaScript نیست؛ تمرکز پروژه روی HTML است.

## **13. سوالات مصاحبه و ارزیابی (Interview / Review Questions)**

**سؤال 1: تفاوت HTML و HTML5 چیست؟**

پاسخ: HTML5 نام نسل مهمی از استاندارد HTML است که قابلیت‌هایی مانند عناصر Semantic، Audio، Video و Canvas را معرفی کرد. استاندارد HTML امروزی به‌صورت مستمر توسعه پیدا می‌کند.

**سؤال 2: تفاوت Head و Body چیست؟**

پاسخ: `head` اطلاعات و تنظیمات سند را نگهداری می‌کند، درحالی‌که `body` محتوای اصلی قابل مشاهده صفحه را در بر می‌گیرد.

**سؤال 3: تفاوت Attribute و Element چیست؟**

پاسخ: Element ساختار یک عنصر HTML است؛ Attribute اطلاعات اضافی درباره آن ارائه می‌دهد.

**سؤال 4: چرا استفاده از Semantic HTML اهمیت دارد؟**

پاسخ: زیرا معنای بخش‌های مختلف صفحه را مشخص می‌کند و به دسترس‌پذیری، نگهداری کد و درک بهتر ساختار صفحه کمک می‌کند.

**سؤال 5: DOM چیست و چه ارتباطی با HTML دارد؟**

پاسخ: DOM مدل درختی سند HTML است که مرورگر ایجاد می‌کند و JavaScript می‌تواند از طریق آن محتوای صفحه را مدیریت کند.

## **14. جمع‌بندی (Summary)**

در این فصل با HTML و نقش آن در توسعه وب آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:
- HTML زبان استاندارد نشانه‌گذاری صفحات وب است.
- HTML مسئول تعریف ساختار و محتوای صفحه است.
- هر عنصر HTML از ساختار مشخصی تشکیل می‌شود.
- Tag، Element و Attribute سه مفهوم اساسی در HTML هستند.
- عناصر می‌توانند به‌صورت تو در تو قرار بگیرند.
- هر سند HTML باید ساختار استاندارد داشته باشد.
- `head` و `body` دو بخش مهم سند هستند.
- مرورگر با پردازش HTML، ساختار DOM را ایجاد می‌کند.
- Semantic HTML به سازمان‌دهی بهتر محتوای صفحه کمک می‌کند.
- HTML در کنار CSS و JavaScript برای توسعه Frontend استفاده می‌شود.

### **بعد از مطالعه این فصل باید بتوانی:**

- مفهوم HTML را به‌صورت کامل توضیح بدهی.
    
- یک سند HTML استاندارد از ابتدا ایجاد کنی.
    
- عناصر و Attributeهای مختلف را تشخیص بدهی.
    
- ساختار درختی عناصر را درک کنی.
    
- یک صفحه وب ساده بدون CSS و JavaScript بسازی.
---