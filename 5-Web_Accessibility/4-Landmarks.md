# **فصل 4: نواحی نشانه‌گذاری در دسترس‌پذیری وب (Web Accessibility Landmarks)**

## **1. مقدمه**

یکی از اصول مهم در طراحی وب‌سایت‌های دسترس‌پذیر (Accessible Websites)، تقسیم‌بندی صحیح محتوای صفحه به بخش‌های مشخص و قابل شناسایی است.

کاربران عادی معمولاً با نگاه کردن به صفحه می‌توانند بخش‌های مختلف یک وب‌سایت را تشخیص دهند؛ برای مثال:

- سربرگ (Header)
    
- منوی اصلی (Navigation)
    
- محتوای اصلی (Main Content)
    
- نوار کناری (Sidebar)
    
- بخش جستجو (Search)
    
- پانوشت (Footer)
    

اما کاربران نابینا یا کم‌بینا که از صفحه‌خوان (Screen Reader) استفاده می‌کنند، ممکن است نتوانند این بخش‌ها را صرفاً با مشاهده ظاهری صفحه تشخیص دهند.

HTML برای حل این مشکل از مفهومی به نام **Landmarks** استفاده می‌کند.

### **Landmark چیست؟**

Landmark یک ناحیه معنایی و مشخص در صفحه وب است که هدف و نوع محتوای آن را برای فناوری‌های کمکی (Assistive Technologies) مشخص می‌کند.

به کمک Landmarks، کاربران صفحه‌خوان می‌توانند:

- فهرست بخش‌های اصلی صفحه را مشاهده کنند.
    
- مستقیماً به بخش موردنظر خود منتقل شوند.
    
- بدون نیاز به خواندن تمام محتوای صفحه، ساختار آن را درک کنند.
    
- سریع‌تر بین بخش‌های مختلف وب‌سایت جابه‌جا شوند.
    

برای مثال، کاربری که وارد یک صفحه طولانی شده است، می‌تواند به‌جای پیمایش تمام محتوا، مستقیماً به بخش `main` منتقل شود.

### **چرا Landmarks اهمیت دارند؟**

فرض کنید یک وب‌سایت شامل موارد زیر باشد:

```
Website
│
├── Header
│   └── Logo
│
├── Navigation
│   ├── Home
│   ├── About
│   └── Contact
│
├── Main Content
│   ├── Article
│   └── Content
│
├── Sidebar
│   └── Related Links
│
└── Footer
    └── Copyright
```

اگر این ساختار با عناصر معنایی HTML پیاده‌سازی شود، صفحه‌خوان می‌تواند بخش‌های مختلف آن را تشخیص دهد.

در نتیجه، کاربر می‌تواند مستقیماً به بخش Navigation، Main یا Footer منتقل شود.

## **2. عناصر HTML ایجادکننده Landmark**

HTML دارای عناصر معنایی (Semantic Elements) مختلفی است که به‌صورت خودکار نقش Landmark ایجاد می‌کنند.

این عناصر علاوه بر سازمان‌دهی محتوا، اطلاعات ساختاری مهمی را در اختیار مرورگر و فناوری‌های کمکی قرار می‌دهند.

### **2.1. عنصر** `<header>` **— نقش Banner**

عنصر `header` برای نمایش سربرگ یک صفحه یا یک بخش از محتوا استفاده می‌شود.

وقتی این عنصر در سطح اصلی صفحه قرار بگیرد، معمولاً نقش دسترس‌پذیری `banner` را ایجاد می‌کند.

کاربردهای رایج:

- نمایش لوگوی وب‌سایت
    
- نمایش نام وب‌سایت
    
- معرفی کلی صفحه
    
- قرار دادن عناصر ابتدایی صفحه
    

مثال:

```
<body>

    <header>
        <h1>My Website</h1>
        <p>Welcome to my website</p>
    </header>

</body>
```

در این مثال، `header` در سطح اصلی صفحه قرار گرفته است؛ بنابراین نقش Landmark آن `banner` خواهد بود.

**نکته مهم:**

هر عنصر `header` الزاماً Landmark از نوع `banner` ایجاد نمی‌کند.

اگر `header` داخل یک عنصر `article` یا `section` قرار بگیرد، معمولاً فقط سربرگ همان بخش محسوب می‌شود و نقش `banner` در سطح صفحه ایجاد نمی‌کند.

مثال:

```
<article>

    <header>
        <h2>HTML Tutorial</h2>
        <p>Published on December 26</p>
    </header>

    <p>
        HTML is the standard markup language for web pages.
    </p>

</article>
```

در این مثال، `header` متعلق به مقاله است، نه کل صفحه.

### **2.2. عنصر** `<nav>` **— نقش Navigation**

عنصر `nav` برای مشخص کردن بخش‌های ناوبری (Navigation) صفحه استفاده می‌شود.

این عنصر به مرورگر و فناوری‌های کمکی اعلام می‌کند که لینک‌های داخل آن برای جابه‌جایی در وب‌سایت یا صفحه در نظر گرفته شده‌اند.

کاربردهای رایج:

- منوی اصلی وب‌سایت
    
- منوی صفحات داخلی
    
- لینک‌های پیمایش صفحه
    
- منوی پایین صفحه
    

مثال:

```
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
</nav>
```

این عنصر یک Landmark با نقش `navigation` ایجاد می‌کند.

**نکته:**

از `nav` برای هر مجموعه لینک استفاده نکنید. این عنصر باید برای بخش‌های مهم ناوبری صفحه به کار برود.

### **2.3. عنصر** `<main>` **— نقش Main**

عنصر `main` محتوای اصلی و منحصربه‌فرد صفحه را مشخص می‌کند.

محتوای داخل این عنصر باید بخش اصلی و مرتبط با موضوع صفحه باشد.

کاربردهای رایج:

- محتوای اصلی مقاله
    
- اطلاعات اصلی یک صفحه محصول
    
- محتوای صفحه درباره ما
    
- محتوای اصلی صفحه آموزش
    

مثال:

```
<main>

    <h1>Learn HTML</h1>

    <p>
        HTML is used to structure web pages.
    </p>

    <h2>HTML Elements</h2>

    <p>
        HTML elements are the building blocks of web pages.
    </p>

</main>
```

این عنصر Landmark با نقش `main` ایجاد می‌کند.

**قانون مهم:**

در هر صفحه، معمولاً باید فقط یک عنصر `main` وجود داشته باشد.

از قرار دادن چند عنصر `main` که هم‌زمان در صفحه قابل مشاهده و فعال هستند خودداری کنید.

همچنین نباید `main` را داخل عناصری مانند `header`، `footer`، `nav`، `article` یا `aside` قرار دهید.

### **2.4. عنصر** `<aside>` **— نقش Complementary**

عنصر `aside` برای نمایش محتوای جانبی و تکمیلی (Complementary Content) استفاده می‌شود.

این محتوا معمولاً به محتوای اصلی مرتبط است، اما برای درک محتوای اصلی ضروری نیست.

کاربردهای رایج:

- مقالات مرتبط
    
- مطالب پیشنهادی
    
- اطلاعات تکمیلی
    
- نوار کناری
    
- لینک‌های مفید
    

مثال:

```
<main>

    <article>
        <h1>What is HTML?</h1>

        <p>
            HTML is a markup language used to create web pages.
        </p>
    </article>

    <aside>
        <h2>Related Articles</h2>

        <ul>
            <li><a href="/css">Learn CSS</a></li>
            <li><a href="/javascript">Learn JavaScript</a></li>
        </ul>
    </aside>

</main>
```

در این مثال، `aside` محتوای تکمیلی مرتبط با مقاله را نمایش می‌دهد.

اگر `aside` در سطح اصلی صفحه قرار بگیرد، معمولاً نقش Landmark آن `complementary` خواهد بود.

**نکته:**

هر عنصر `aside` الزاماً Landmark مستقل ایجاد نمی‌کند. محل قرارگیری آن و ساختار معنایی صفحه اهمیت دارد.

### **2.5. عنصر** `<footer>` **— نقش Contentinfo**

عنصر `footer` برای نمایش اطلاعات پایانی یک صفحه یا یک بخش از محتوا استفاده می‌شود.

کاربردهای رایج:

- اطلاعات کپی‌رایت
    
- اطلاعات تماس
    
- لینک‌های قانونی
    
- لینک‌های مرتبط
    
- اطلاعات نویسنده
    

مثال:

```
<footer>

    <p>&copy; 2026 My Website</p>

    <a href="/privacy">Privacy Policy</a>

    <a href="/terms">Terms of Service</a>

</footer>
```

اگر `footer` در سطح اصلی صفحه قرار بگیرد، معمولاً Landmark آن `contentinfo` خواهد بود.

اما اگر داخل یک `article` یا `section` قرار داشته باشد، معمولاً فقط پانوشت همان بخش محسوب می‌شود.

مثال:

```
<article>

    <h2>Introduction to HTML</h2>

    <p>
        HTML is a markup language.
    </p>

    <footer>
        <p>Written by John</p>
    </footer>

</article>
```

در این مثال، `footer` مربوط به مقاله است، نه کل صفحه.

### **2.6. عنصر** `<search>` **— نقش Search**

عنصر `search` برای مشخص کردن بخشی از صفحه که شامل قابلیت جستجو است استفاده می‌شود.

این عنصر یک Landmark با نقش `search` ایجاد می‌کند.

مثال:

```
<search>

    <form action="/search" method="get">

        <label for="query">Search:</label>

        <input
            type="search"
            id="query"
            name="q"
        >

        <button type="submit">
            Search
        </button>

    </form>

</search>
```

در این مثال، عنصر `search` مشخص می‌کند که فرم داخل آن برای جستجو در نظر گرفته شده است.

**تفاوت** `<search>` **و** `<input type="search">`**:**

- `<search>` یک ناحیه معنایی برای قابلیت جستجو ایجاد می‌کند.
    
- `<input type="search">` یک فیلد ورودی برای دریافت عبارت جستجو ایجاد می‌کند.
    

این دو عنصر کاربرد متفاوتی دارند و جایگزین یکدیگر نیستند.

### **2.7. عنصر** `<section>` **— نقش Region**

عنصر `section` برای تقسیم محتوای صفحه به بخش‌های موضوعی استفاده می‌شود.

به‌طور معمول، `section` به‌تنهایی یک Landmark ایجاد نمی‌کند.

اما اگر یک `section` نام قابل دسترس (Accessible Name) داشته باشد، می‌تواند نقش Landmark با نام `region` ایجاد کند.

برای نام‌گذاری آن می‌توان از `aria-label` یا `aria-labelledby` استفاده کرد.

مثال با `aria-label`:

```
<section aria-label="Popular Articles">

    <h2>Popular Articles</h2>

    <ul>
        <li><a href="/html">HTML Tutorial</a></li>
        <li><a href="/css">CSS Tutorial</a></li>
        <li><a href="/javascript">JavaScript Tutorial</a></li>
    </ul>

</section>
```

مثال با `aria-labelledby`:

```
<section aria-labelledby="latest-title">

    <h2 id="latest-title">
        Latest Articles
    </h2>

    <ul>
        <li><a href="/article-1">Article 1</a></li>
        <li><a href="/article-2">Article 2</a></li>
    </ul>

</section>
```

در مثال دوم، عنوانی که شناسه `latest-title` دارد، نام قابل دسترس بخش را مشخص می‌کند.

**نکته مهم:**

هر `section` نباید الزاماً Landmark باشد. فقط بخش‌هایی را به‌عنوان Region نام‌گذاری کنید که اهمیت ساختاری مستقلی دارند و کاربران واقعاً به آن‌ها نیاز دارند.

## **3. جدول کامل HTML Landmarks**

جدول زیر عناصر مهم HTML و نقش دسترس‌پذیری آن‌ها را نشان می‌دهد.

|HTML Element|Landmark Role|کاربرد|
|---|---|---|
|`<header>`|`banner`|سربرگ اصلی صفحه|
|`<nav>`|`navigation`|منوی ناوبری|
|`<main>`|`main`|محتوای اصلی صفحه|
|`<aside>`|`complementary`|محتوای تکمیلی|
|`<footer>`|`contentinfo`|اطلاعات پایانی صفحه|
|`<search>`|`search`|ناحیه جستجو|
|`<section>` با نام|`region`|بخش مهم و نام‌گذاری‌شده|

توجه کنید که نقش‌های بالا بر اساس موقعیت و ساختار معنایی عناصر تعیین می‌شوند؛ بنابراین هر عنصر HTML در هر موقعیتی الزاماً نقش یکسانی نخواهد داشت.

## **4. نام‌گذاری Landmarkها**

گاهی یک صفحه دارای چند Landmark از یک نوع است.

برای مثال ممکن است یک وب‌سایت دو منوی ناوبری داشته باشد:

- منوی اصلی در بالای صفحه
    
- منوی لینک‌های مهم در پایین صفحه
    

اگر هر دو `nav` بدون نام باشند، کاربران صفحه‌خوان ممکن است نتوانند به‌راحتی تشخیص دهند کدام منو را انتخاب کنند.

برای حل این مشکل، می‌توان از ویژگی‌های ARIA استفاده کرد.

### **4.1. استفاده از** `aria-label`

ویژگی `aria-label` یک نام قابل دسترس برای یک عنصر مشخص می‌کند.

مثال:

```
<nav aria-label="Main Navigation">

    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>

</nav>

<nav aria-label="Footer Navigation">

    <a href="/privacy">Privacy</a>
    <a href="/terms">Terms</a>

</nav>
```

در این مثال:

- منوی اول با نام `Main Navigation` شناخته می‌شود.
    
- منوی دوم با نام `Footer Navigation` شناخته می‌شود.
    

در نتیجه کاربران صفحه‌خوان می‌توانند بین این دو Landmark تمایز قائل شوند.

### **4.2. استفاده از** `aria-labelledby`

ویژگی `aria-labelledby` برای نام‌گذاری یک عنصر با استفاده از متن عنصر دیگری استفاده می‌شود.

مثال:

```
<h2 id="main-menu-title">
    Main Menu
</h2>

<nav aria-labelledby="main-menu-title">

    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>

</nav>
```

در این مثال، عنوان `Main Menu` نام قابل دسترس عنصر `nav` خواهد بود.

### **تفاوت** `aria-label` **و** `aria-labelledby`

|ویژگی|کاربرد|
|---|---|
|`aria-label`|تعریف مستقیم نام دسترس‌پذیر به‌صورت متن|
|`aria-labelledby`|تعیین نام با ارجاع به شناسه یک یا چند عنصر دیگر|

مثال:

```
<nav aria-label="Main Navigation">
    ...
</nav>
```

در مقابل:

```
<h2 id="navigation-title">
    Main Navigation
</h2>

<nav aria-labelledby="navigation-title">
    ...
</nav>
```

**نکته:** اگر متن مناسبی از قبل در صفحه وجود دارد که می‌تواند نام Landmark باشد، معمولاً استفاده از `aria-labelledby` انتخاب مناسبی است. در غیر این صورت می‌توان از `aria-label` استفاده کرد.

## **5. ساختار استاندارد یک صفحه با Landmarks**

اکنون می‌توانیم عناصر مختلف Landmark را در یک صفحه کامل HTML ترکیب کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Accessible Website</title>
</head>

<body>

    <!-- Page Header -->
    <header>

        <h1>My Website</h1>

        <p>Learn Web Development</p>

    </header>

    <!-- Main Navigation -->
    <nav aria-label="Main Navigation">

        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/courses">Courses</a>
        <a href="/contact">Contact</a>

    </nav>

    <!-- Search Area -->
    <search>

        <form action="/search" method="get">

            <label for="search-input">
                Search Website:
            </label>

            <input
                type="search"
                id="search-input"
                name="q"
            >

            <button type="submit">
                Search
            </button>

        </form>

    </search>

    <!-- Main Content -->
    <main>

        <h1>Welcome to My Website</h1>

        <section aria-labelledby="about-title">

            <h2 id="about-title">
                About Us
            </h2>

            <p>
                We provide web development tutorials.
            </p>

        </section>

        <section aria-labelledby="courses-title">

            <h2 id="courses-title">
                Our Courses
            </h2>

            <ul>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>

        </section>

    </main>

    <!-- Complementary Content -->
    <aside aria-label="Related Resources">

        <h2>Related Resources</h2>

        <ul>
            <li><a href="/html">HTML Guide</a></li>
            <li><a href="/css">CSS Guide</a></li>
        </ul>

    </aside>

    <!-- Footer -->
    <footer>

        <p>&copy; 2026 My Website</p>

        <nav aria-label="Footer Navigation">

            <a href="/privacy">Privacy Policy</a>
            <a href="/terms">Terms</a>

        </nav>

    </footer>

</body>

</html>
```

### **بررسی ساختار مثال**

|بخش|عنصر|نقش دسترس‌پذیری|
|---|---|---|
|سربرگ|`<header>`|`banner`|
|منوی اصلی|`<nav>`|`navigation`|
|جستجو|`<search>`|`search`|
|محتوای اصلی|`<main>`|`main`|
|بخش درباره ما|`<section>`|`region`|
|بخش دوره‌ها|`<section>`|`region`|
|محتوای جانبی|`<aside>`|`complementary`|
|پانوشت|`<footer>`|`contentinfo`|
|منوی پانوشت|`<nav>`|`navigation`|

با این ساختار، صفحه‌خوان می‌تواند بخش‌های اصلی صفحه را شناسایی کند و کاربران را مستقیماً به آن‌ها منتقل کند.

## **6. تفاوت Landmark با Semantic HTML**

این دو مفهوم ارتباط نزدیکی با یکدیگر دارند، اما دقیقاً یکسان نیستند.

### **Semantic HTML چیست؟**

Semantic HTML به استفاده از عناصر HTML بر اساس معنا و کاربرد واقعی آن‌ها گفته می‌شود.

برای مثال:

- `header` برای سربرگ
    
- `nav` برای ناوبری
    
- `main` برای محتوای اصلی
    
- `article` برای محتوای مستقل
    
- `footer` برای اطلاعات پایانی
    

هدف Semantic HTML این است که ساختار و معنای محتوا به‌درستی مشخص شود.

### **Landmark چیست؟**

Landmark نقش مشخصی در ساختار دسترس‌پذیری صفحه است که به فناوری‌های کمکی اجازه می‌دهد بخش‌های مهم صفحه را شناسایی کنند.

### **تفاوت اصلی**

|Semantic HTML|Landmark|
|---|---|
|درباره معنا و ساختار عناصر HTML است.|درباره شناسایی نواحی مهم صفحه توسط فناوری‌های کمکی است.|
|به مرورگر و توسعه‌دهندگان اطلاعات معنایی می‌دهد.|به کاربران فناوری‌های کمکی امکان پیمایش سریع می‌دهد.|
|شامل عناصر مختلفی مانند `article` و `section` است.|شامل نقش‌هایی مانند `main` و `navigation` است.|
|هدف آن ساختاردهی صحیح محتواست.|هدف آن بهبود پیمایش و دسترسی به بخش‌های صفحه است.|

**نکته:** بسیاری از عناصر Semantic HTML به‌صورت خودکار Landmark ایجاد می‌کنند، اما همه عناصر معنایی Landmark نیستند.

برای مثال:

- `main` یک Landmark است.
    
- `nav` یک Landmark است.
    
- `article` به‌تنهایی Landmark محسوب نمی‌شود.
    
- `section` فقط در صورت داشتن نام قابل دسترس، نقش `region` می‌گیرد.
    

## **7. تفاوت Landmark با عناصر ظاهری**

یکی از اشتباهات رایج این است که توسعه‌دهندگان تصور می‌کنند استفاده از کلاس‌های CSS یا عناصر عمومی مانند `div` به‌تنهایی می‌تواند ساختار دسترس‌پذیر ایجاد کند.

مثال نامناسب:

```
<div class="header">
    <h1>My Website</h1>
</div>

<div class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div class="main">
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</div>
```

در این مثال، کلاس‌های CSS فقط برای استایل‌دهی هستند و نقش معنایی Landmark ایجاد نمی‌کنند.

نسخه بهتر:

```
<header>
    <h1>My Website</h1>
</header>

<nav aria-label="Main Navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</main>
```

در نسخه دوم، عناصر HTML به‌درستی معنا و نقش بخش‌های صفحه را مشخص می‌کنند.

**نکته کلیدی:** CSS ظاهر صفحه را کنترل می‌کند، اما Semantic HTML ساختار معنایی آن را مشخص می‌کند.

## **8. اشتباهات رایج در استفاده از Landmarks**

### **اشتباه 1: استفاده از چند عنصر** `<main>`

کد نامناسب:

```
<main>
    <h1>Home</h1>
</main>

<main>
    <h1>About</h1>
</main>
```

در یک صفحه نباید چند Landmark اصلی هم‌زمان وجود داشته باشد.

کد بهتر:

```
<main>

    <section>
        <h1>Home</h1>
    </section>

    <section>
        <h2>About</h2>
    </section>

</main>
```

### **اشتباه 2: استفاده از** `<nav>` **برای هر مجموعه لینک**

کد نامناسب:

```
<nav>
    <a href="/article">Read Article</a>
    <a href="/download">Download</a>
</nav>
```

اگر این لینک‌ها صرفاً لینک‌های مرتبط با یک محتوا هستند و نقش ناوبری مهمی ندارند، بهتر است از عناصر معمولی استفاده شود.

کد بهتر:

```
<div>
    <a href="/article">Read Article</a>
    <a href="/download">Download</a>
</div>
```

### **اشتباه 3: استفاده از** `section` **بدون عنوان**

کد نامناسب:

```
<section>
    <p>Some content here.</p>
</section>
```

این بخش عنوان مشخصی ندارد و به‌تنهایی Landmark از نوع `region` ایجاد نمی‌کند.

کد بهتر:

```
<section aria-labelledby="news-title">

    <h2 id="news-title">
        Latest News
    </h2>

    <p>Some news content here.</p>

</section>
```

### **اشتباه 4: نام‌گذاری نکردن Landmarkهای هم‌نوع**

کد نامناسب:

```
<nav>
    <a href="/">Home</a>
</nav>

<nav>
    <a href="/privacy">Privacy</a>
</nav>
```

کد بهتر:

```
<nav aria-label="Main Navigation">
    <a href="/">Home</a>
</nav>

<nav aria-label="Footer Navigation">
    <a href="/privacy">Privacy</a>
</nav>
```

### **اشتباه 5: استفاده نادرست از** `header` **و** `footer`

به یاد داشته باشید که `header` و `footer` درون `article` یا `section` معمولاً Landmarkهای سراسری صفحه ایجاد نمی‌کنند.

مثال:

```
<article>

    <header>
        <h2>HTML Basics</h2>
    </header>

    <p>Learn the basics of HTML.</p>

    <footer>
        <p>Written by John</p>
    </footer>

</article>
```

در این ساختار، سربرگ و پانوشت متعلق به مقاله هستند.

### **اشتباه 6: استفاده بیش از حد از Region**

کد نامناسب:

```
<section aria-label="Part 1">
    ...
</section>

<section aria-label="Part 2">
    ...
</section>

<section aria-label="Part 3">
    ...
</section>

<section aria-label="Part 4">
    ...
</section>
```

اگر تمام بخش‌های کوچک صفحه را به Landmark تبدیل کنید، فهرست Landmarkها شلوغ می‌شود و پیدا کردن بخش‌های مهم دشوار خواهد شد.

بهتر است فقط بخش‌های مهم و مستقل را نام‌گذاری کنید.

## **9. نکات تکمیلی و حرفه‌ای**

### **9.1. ترتیب Landmarkها باید منطقی باشد**

ساختار HTML بهتر است با ترتیب منطقی محتوای صفحه مطابقت داشته باشد.

مثال:

```
<header>
    ...
</header>

<nav aria-label="Main Navigation">
    ...
</nav>

<main>
    ...
</main>

<aside>
    ...
</aside>

<footer>
    ...
</footer>
```

این ترتیب به کاربران صفحه‌خوان کمک می‌کند ساختار صفحه را راحت‌تر درک کنند.

### **9.2. Landmark جایگزین Heading نیست**

استفاده از Landmark به این معنا نیست که دیگر نیازی به Headingها نداریم.

برای مثال:

```
<main>

    <h1>HTML Tutorial</h1>

    <section aria-labelledby="elements-title">

        <h2 id="elements-title">
            HTML Elements
        </h2>

        <p>HTML elements define the structure of a page.</p>

    </section>

</main>
```

در این مثال:

- `main` ناحیه اصلی صفحه را مشخص می‌کند.
    
- `h1` عنوان اصلی صفحه را مشخص می‌کند.
    
- `section` یک بخش موضوعی را مشخص می‌کند.
    
- `h2` عنوان بخش را مشخص می‌کند.
    

هرکدام وظیفه متفاوتی دارند.

### **9.3. Landmarkها به معنی تغییر ظاهر صفحه نیستند**

استفاده از عناصر معنایی HTML به‌خودی‌خود باعث ایجاد طراحی گرافیکی خاصی نمی‌شود.

برای مثال:

```
<header>
    <h1>My Website</h1>
</header>
```

این کد صرفاً ساختار معنایی سربرگ را مشخص می‌کند.

برای تغییر ظاهر آن باید از CSS استفاده کنید.

### **9.4. Landmarks و ARIA**

عناصر Semantic HTML معمولاً به‌صورت خودکار نقش دسترس‌پذیری مناسب را ایجاد می‌کنند.

بنابراین نیازی نیست همیشه نقش ARIA را به‌صورت دستی تعریف کنید.

کد مناسب:

```
<nav aria-label="Main Navigation">
    <a href="/">Home</a>
</nav>
```

کد غیرضروری:

```
<nav role="navigation" aria-label="Main Navigation">
    <a href="/">Home</a>
</nav>
```

در مثال دوم، `role="navigation"` غیرضروری است؛ زیرا عنصر `nav` از قبل همین نقش را دارد.

قاعده کلی در دسترس‌پذیری این است:

**تا جای ممکن از HTML معنایی استاندارد استفاده کنید و فقط در صورت نیاز از ARIA کمک بگیرید.**

## **10. بررسی و تست Landmarkها**

برای اطمینان از اینکه Landmarkهای صفحه به‌درستی تعریف شده‌اند، باید آن‌ها را بررسی کنید.

### **روش اول: استفاده از Screen Reader**

صفحه‌خوان‌ها معمولاً امکان مشاهده فهرست Landmarkهای صفحه را فراهم می‌کنند.

کاربر می‌تواند:

- فهرست Landmarkها را باز کند.
    
- نوع هر Landmark را تشخیص دهد.
    
- نام آن را مشاهده کند.
    
- مستقیماً به آن منتقل شود.
    

### **روش دوم: استفاده از ابزارهای توسعه‌دهنده مرورگر**

برخی ابزارهای توسعه‌دهنده و افزونه‌های دسترس‌پذیری امکان مشاهده ساختار Accessibility Tree را فراهم می‌کنند.

Accessibility Tree ساختاری است که مرورگر برای ارائه اطلاعات دسترس‌پذیری عناصر صفحه در اختیار فناوری‌های کمکی قرار می‌دهد.

### **روش سوم: بررسی ساختار HTML**

کد صفحه را بررسی کنید و مطمئن شوید:

- صفحه یک `main` اصلی دارد.
    
- منوهای مهم با `nav` مشخص شده‌اند.
    
- بخش‌های اصلی از عناصر معنایی استفاده می‌کنند.
    
- Landmarkهای هم‌نوع نام مناسب دارند.
    
- `section`های مهم دارای نام قابل دسترس هستند.
    
- ساختار صفحه منطقی است.
    

## **11. واژه‌نامه تخصصی (Glossary)**

|اصطلاح|معنی|
|---|---|
|Landmark|ناحیه نشانه‌گذاری‌شده در صفحه|
|Web Accessibility|دسترس‌پذیری وب|
|Screen Reader|صفحه‌خوان|
|Assistive Technology|فناوری کمکی|
|Semantic HTML|HTML معنایی|
|Banner|نقش سربرگ اصلی صفحه|
|Navigation|نقش ناوبری|
|Main|نقش محتوای اصلی|
|Complementary|نقش محتوای تکمیلی|
|Contentinfo|نقش اطلاعات پایانی صفحه|
|Search|نقش ناحیه جستجو|
|Region|نقش بخش نام‌گذاری‌شده|
|Accessible Name|نام قابل دسترس|
|`aria-label`|تعریف مستقیم نام دسترس‌پذیر|
|`aria-labelledby`|تعیین نام با ارجاع به عنصر دیگر|
|Accessibility Tree|درخت دسترس‌پذیری|
|DOM|مدل شیءگرای سند|
|Assistive Navigation|پیمایش با فناوری‌های کمکی|
|Heading|عنوان یا تیتر|
|Main Content|محتوای اصلی|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1: تشخیص Landmark**

کد زیر را بررسی کنید و نقش دسترس‌پذیری هر بخش را مشخص کنید.

```
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</main>

<aside>
    <p>Related Links</p>
</aside>

<footer>
    <p>Copyright 2026</p>
</footer>
```

**پاسخ:**

|عنصر|نقش|
|---|---|
|`header`|`banner`|
|`nav`|`navigation`|
|`main`|`main`|
|`aside`|`complementary`|
|`footer`|`contentinfo`|

### **تمرین 2: اصلاح کد**

کد زیر را به ساختار معنایی و دسترس‌پذیر تبدیل کنید.

```
<div class="header">
    <h1>My Website</h1>
</div>

<div class="menu">
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div class="content">
    <h2>Welcome</h2>
</div>
```

**پاسخ:**

```
<header>
    <h1>My Website</h1>
</header>

<nav aria-label="Main Navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
</main>
```

### **تمرین 3: نام‌گذاری Navigation**

یک صفحه دارای دو منوی ناوبری است. منوی اول برای بخش اصلی وب‌سایت و منوی دوم برای لینک‌های قانونی است.

کد مناسب را بنویسید.

**پاسخ:**

```
<nav aria-label="Main Navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<nav aria-label="Legal Navigation">
    <a href="/privacy">Privacy Policy</a>
    <a href="/terms">Terms</a>
</nav>
```

### **تمرین 4: ایجاد Region**

یک بخش برای نمایش مقالات جدید ایجاد کنید که عنوان آن `Latest Articles` باشد.

**پاسخ:**

```
<section aria-labelledby="latest-articles-title">

    <h2 id="latest-articles-title">
        Latest Articles
    </h2>

    <ul>
        <li><a href="/article-1">Article 1</a></li>
        <li><a href="/article-2">Article 2</a></li>
    </ul>

</section>
```

### **تمرین 5: تشخیص اشتباه**

آیا کد زیر ساختار مناسبی دارد؟ چرا؟

```
<main>
    <h1>Home Page</h1>
</main>

<main>
    <h1>About Page</h1>
</main>
```

**پاسخ:**

خیر. وجود دو Landmark اصلی هم‌زمان در یک صفحه ساختار مناسبی نیست.

باید از یک `main` استفاده شود و بخش‌های مختلف داخل آن قرار بگیرند.

```
<main>

    <section>
        <h1>Home Page</h1>
    </section>

    <section>
        <h2>About Page</h2>
    </section>

</main>
```

## **13. پروژه کوچک (Mini Project)**

### **ساخت یک صفحه وب دسترس‌پذیر با استفاده از Landmarks**

در این پروژه یک صفحه وب کامل طراحی می‌کنیم که شامل بخش‌های زیر باشد:

- Header
    
- Main Navigation
    
- Search
    
- Main Content
    
- Sections
    
- Aside
    
- Footer
    
- Footer Navigation
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Accessible Learning Website</title>

    <style>

        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            margin: 0;
            line-height: 1.6;
        }

        header,
        footer {
            background-color: #222;
            color: white;
            padding: 20px;
        }

        nav {
            background-color: #444;
            padding: 15px;
        }

        nav a {
            color: white;
            margin-right: 15px;
            text-decoration: none;
        }

        main {
            padding: 20px;
            width: 70%;
            float: left;
        }

        aside {
            background-color: #f2f2f2;
            padding: 20px;
            width: 30%;
            float: right;
        }

        section {
            margin-bottom: 30px;
        }

        search {
            display: block;
            padding: 15px;
            background-color: #eee;
        }

        input {
            padding: 8px;
        }

        button {
            padding: 8px 15px;
            cursor: pointer;
        }

        footer {
            clear: both;
        }

        a:focus,
        button:focus,
        input:focus {
            outline: 3px solid orange;
            outline-offset: 3px;
        }

    </style>

</head>

<body>

    <header>

        <h1>Learning Website</h1>

        <p>Learn HTML, CSS and JavaScript</p>

    </header>

    <nav aria-label="Main Navigation">

        <a href="/">Home</a>
        <a href="/html">HTML</a>
        <a href="/css">CSS</a>
        <a href="/javascript">JavaScript</a>

    </nav>

    <search>

        <form action="/search" method="get">

            <label for="search">
                Search Courses:
            </label>

            <input
                type="search"
                id="search"
                name="q"
                placeholder="Enter course name"
            >

            <button type="submit">
                Search
            </button>

        </form>

    </search>

    <main>

        <h1>Welcome to Learning Website</h1>

        <section aria-labelledby="html-title">

            <h2 id="html-title">
                HTML Course
            </h2>

            <p>
                Learn how to structure web pages using HTML.
            </p>

            <a href="/html">
                Learn HTML
            </a>

        </section>

        <section aria-labelledby="css-title">

            <h2 id="css-title">
                CSS Course
            </h2>

            <p>
                Learn how to style web pages using CSS.
            </p>

            <a href="/css">
                Learn CSS
            </a>

        </section>

        <section aria-labelledby="js-title">

            <h2 id="js-title">
                JavaScript Course
            </h2>

            <p>
                Learn how to add interactivity to websites.
            </p>

            <a href="/javascript">
                Learn JavaScript
            </a>

        </section>

    </main>

    <aside aria-label="Related Resources">

        <h2>Related Resources</h2>

        <ul>
            <li><a href="/blog">Blog</a></li>
            <li><a href="/tutorials">Tutorials</a></li>
            <li><a href="/exercises">Exercises</a></li>
        </ul>

    </aside>

    <footer>

        <p>
            &copy; 2026 Learning Website
        </p>

        <nav aria-label="Footer Navigation">

            <a href="/privacy">Privacy Policy</a>

            <a href="/terms">Terms of Service</a>

            <a href="/contact">Contact Us</a>

        </nav>

    </footer>

</body>

</html>
```

### **ویژگی‌های دسترس‌پذیری پروژه**

|ویژگی|توضیح|
|---|---|
|`header`|ایجاد Landmark سربرگ|
|`nav`|مشخص کردن بخش‌های ناوبری|
|`search`|مشخص کردن بخش جستجو|
|`main`|تعیین محتوای اصلی|
|`section`|تقسیم محتوای اصلی به بخش‌های موضوعی|
|`aria-labelledby`|نام‌گذاری بخش‌های اصلی|
|`aside`|مشخص کردن محتوای تکمیلی|
|`footer`|ایجاد Landmark اطلاعات پایانی|
|`aria-label`|متمایز کردن منوهای ناوبری|
|`label`|معرفی فیلد جستجو به کاربران|

**نکته پروژه:** در این مثال برای سادگی از `float` استفاده شده است. در پروژه‌های واقعی می‌توان از CSS Grid یا Flexbox برای طراحی چیدمان واکنش‌گرا استفاده کرد.

## **14. سؤالات ارزیابی (Quiz)**

### **سؤالات چهارگزینه‌ای**

**1. Landmark چیست؟**

الف) یک ویژگی CSS

ب) یک ناحیه معنایی و قابل شناسایی در صفحه

ج) یک نوع تصویر

د) یک نوع فرم

**پاسخ: ب**

**2. کدام عنصر نقش** `main` **را ایجاد می‌کند؟**

الف) `<section>`

ب) `<article>`

ج) `<main>`

د) `<div>`

**پاسخ: ج**

**3. عنصر** `nav` **چه نقشی ایجاد می‌کند؟**

الف) `banner`

ب) `navigation`

ج) `contentinfo`

د) `complementary`

**پاسخ: ب**

**4. کدام عنصر برای محتوای جانبی مناسب است؟**

الف) `<aside>`

ب) `<main>`

ج) `<search>`

د) `<header>`

**پاسخ: الف**

**5. کدام عنصر نقش** `contentinfo` **را ایجاد می‌کند؟**

الف) `<main>`

ب) `<nav>`

ج) `<footer>`

د) `<article>`

**پاسخ: ج**

**6. برای ایجاد Landmark جستجو از کدام عنصر استفاده می‌شود؟**

الف) `<input>`

ب) `<form>`

ج) `<search>`

د) `<button>`

**پاسخ: ج**

**7. کدام ویژگی برای نام‌گذاری مستقیم یک Landmark استفاده می‌شود؟**

الف) `class`

ب) `id`

ج) `aria-label`

د) `style`

**پاسخ: ج**

**8. کدام عنصر به‌تنهایی معمولاً Landmark ایجاد نمی‌کند؟**

الف) `<main>`

ب) `<nav>`

ج) `<article>`

د) `<search>`

**پاسخ: ج**

**9. برای ایجاد Landmark از نوع** `region` **چه چیزی لازم است؟**

الف) داشتن CSS

ب) داشتن نام قابل دسترس

ج) داشتن لینک

د) داشتن تصویر

**پاسخ: ب**

**10. هدف اصلی Landmarks چیست؟**

الف) افزایش سرعت اینترنت

ب) بهبود ظاهر وب‌سایت

ج) تسهیل پیمایش کاربران فناوری‌های کمکی

د) کاهش حجم تصاویر

**پاسخ: ج**

### **سؤالات تشریحی**

**11. تفاوت** `header` **در سطح صفحه با** `header` **داخل** `article` **چیست؟**

پاسخ: `header` در سطح صفحه معمولاً نقش `banner` دارد، اما `header` داخل `article` فقط سربرگ همان مقاله است و معمولاً Landmark سراسری ایجاد نمی‌کند.

**12. چرا نباید برای هر مجموعه لینک از** `nav` **استفاده کرد؟**

پاسخ: زیرا `nav` برای بخش‌های مهم ناوبری در نظر گرفته شده است. استفاده بیش از حد از آن باعث شلوغ شدن فهرست Landmarkها می‌شود.

**13. تفاوت** `aria-label` **و** `aria-labelledby` **چیست؟**

پاسخ: `aria-label` نام را مستقیماً به‌صورت متن تعریف می‌کند، اما `aria-labelledby` نام را از متن یک یا چند عنصر دیگر دریافت می‌کند.

**14. چرا وجود چند Landmark از نوع** `navigation` **ممکن است مشکل‌ساز شود؟**

پاسخ: زیرا کاربر صفحه‌خوان ممکن است نتواند منوهای مختلف را از یکدیگر تشخیص دهد. بهتر است برای هر منوی مهم نام مشخصی تعریف شود.

**15. چرا Landmark جایگزین Heading نیست؟**

پاسخ: Landmark ناحیه اصلی محتوا را مشخص می‌کند، درحالی‌که Heading عنوان و سلسله‌مراتب موضوعی محتوا را مشخص می‌کند. این دو مکمل یکدیگر هستند.

## **15. جمع‌بندی نهایی**

در این فصل با مفهوم Web Accessibility Landmarks آشنا شدیم.

Landmarks نواحی مهم صفحه را مشخص می‌کنند و به کاربران صفحه‌خوان اجازه می‌دهند بدون نیاز به پیمایش تمام محتوای صفحه، مستقیماً به بخش موردنظر خود منتقل شوند.

مهم‌ترین عناصر ایجادکننده Landmark عبارت‌اند از:

|عنصر|نقش|
|---|---|
|`<header>`|`banner`|
|`<nav>`|`navigation`|
|`<main>`|`main`|
|`<aside>`|`complementary`|
|`<footer>`|`contentinfo`|
|`<search>`|`search`|
|`<section>` همراه با نام|`region`|

نکات کلیدی این فصل:

- از عناصر Semantic HTML برای ساختاردهی صفحه استفاده کنید.
    
- در هر صفحه فقط یک Landmark اصلی `main` داشته باشید.
    
- منوهای ناوبری مهم را با `nav` مشخص کنید.
    
- برای Landmarkهای هم‌نوع، در صورت نیاز نام‌های متمایز تعریف کنید.
    
- از `aria-label` و `aria-labelledby` برای نام‌گذاری استفاده کنید.
    
- فقط بخش‌های مهم را به Region تبدیل کنید.
    
- Landmarkها را جایگزین Headingها نکنید.
    
- از ARIA زمانی استفاده کنید که HTML معنایی به‌تنهایی نیاز شما را برطرف نمی‌کند.
    

در نهایت، استفاده صحیح از Landmarks باعث می‌شود ساختار صفحه برای کاربران، مرورگرها و فناوری‌های کمکی قابل فهم‌تر و قابل پیمایش‌تر باشد.

---