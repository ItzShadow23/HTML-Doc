# **فصل 48 - HTML Layout Elements and Techniques**

## **1. مقدمه**

یکی از مهم‌ترین مراحل طراحی یک وب‌سایت، مشخص‌کردن ساختار و چیدمان (Layout) صفحه است.

هر صفحه وب معمولاً از قسمت‌های مختلفی تشکیل می‌شود؛ برای مثال:

- Header: بخش بالایی صفحه که معمولاً شامل لوگو، عنوان یا اطلاعات معرفی است.
    
- Navigation: بخش لینک‌های مسیریابی برای جابه‌جایی بین صفحات.
    
- Main Content: محتوای اصلی صفحه.
    
- Sidebar: بخش کناری برای نمایش اطلاعات تکمیلی یا لینک‌های مرتبط.
    
- Footer: بخش پایینی صفحه که معمولاً شامل اطلاعات تکمیلی، کپی‌رایت و لینک‌های دیگر است.
    

HTML برای تعریف ساختار و معنای این بخش‌ها از عناصر مختلفی استفاده می‌کند و CSS وظیفه چیدمان و ظاهر آن‌ها را بر عهده دارد.

در این فصل یاد می‌گیریم:

- Layout در طراحی وب چیست؟
    
- چگونه بخش‌های مختلف یک صفحه را تعریف کنیم؟
    
- عناصر معنایی (Semantic Elements) چه کاربردی دارند؟
    
- چه روش‌هایی برای ایجاد Layout چندستونه وجود دارد؟
    
- تفاوت CSS Framework، Float، Flexbox و Grid چیست؟
    
- چگونه یک Layout استاندارد و Responsive بسازیم؟
    

## **2. HTML Layout چیست؟**

**HTML Layout** به ساختار و تقسیم‌بندی یک صفحه وب به قسمت‌های مختلف گفته می‌شود.

هدف از Layout این است که محتوا به شکلی منظم، قابل فهم و قابل استفاده نمایش داده شود.

برای مثال، یک وب‌سایت خبری ممکن است ساختاری مشابه زیر داشته باشد:

```
+--------------------------------------+
|                HEADER                |
+--------------------------------------+
|              NAVIGATION              |
+----------------------+---------------+
|                      |               |
|     MAIN CONTENT     |    SIDEBAR    |
|                      |               |
|                      |               |
+----------------------+---------------+
|                FOOTER                |
+--------------------------------------+
```

در این ساختار:

- Header در قسمت بالایی قرار دارد.
    
- Navigation شامل لینک‌های اصلی سایت است.
    
- Main Content محتوای اصلی را نمایش می‌دهد.
    
- Sidebar اطلاعات جانبی را نمایش می‌دهد.
    
- Footer در قسمت پایینی صفحه قرار دارد.
    

### **چرا Layout اهمیت دارد؟**

- **Organization:** محتوا را به قسمت‌های مشخص و منظم تقسیم می‌کند.
    
- **Readability:** خواندن و درک محتوا را آسان‌تر می‌کند.
    
- **User Experience:** تجربه کاربری را بهبود می‌دهد.
    
- **Accessibility:** به فناوری‌های کمکی مانند Screen Reader کمک می‌کند ساختار صفحه را بهتر درک کنند.
    
- **SEO:** ساختار معنایی مناسب می‌تواند به موتورهای جستجو در فهم محتوای صفحه کمک کند.
    
- **Maintainability:** مدیریت و توسعه کد را ساده‌تر می‌کند.
    

**نکته مهم:** HTML ساختار و معنای محتوا را مشخص می‌کند؛ اما تعیین موقعیت، اندازه، فاصله و نحوه نمایش بخش‌ها معمولاً با CSS انجام می‌شود.

## **3. ساختار کلی یک Layout در HTML**

یک Layout ساده معمولاً شامل بخش‌های زیر است:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Layout</title>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
    </nav>

    <main>
        <section>
            <h2>Welcome</h2>
            <p>This is the main content.</p>
        </section>

        <aside>
            <h3>Related Links</h3>
            <a href="/blog">Blog</a>
        </aside>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>

</html>
```

در این مثال:

- `<header>` بخش معرفی سایت است.
    
- `<nav>` لینک‌های مسیریابی را نگهداری می‌کند.
    
- `<main>` محتوای اصلی صفحه را مشخص می‌کند.
    
- `<section>` یک بخش موضوعی از محتوا است.
    
- `<aside>` محتوای جانبی را مشخص می‌کند.
    
- `<footer>` بخش پایانی صفحه است.
    

در ادامه هرکدام از عناصر مهم Layout را بررسی می‌کنیم.

## **4. عناصر معنایی HTML برای Layout**

HTML5 عناصر معنایی مختلفی برای تعریف قسمت‌های یک صفحه ارائه می‌دهد.

**Semantic Element** عنصری است که علاوه بر نگهداری محتوا، درباره نوع و مفهوم آن نیز اطلاعات مشخصی ارائه می‌کند.

برای مثال، عنصر `<nav>` نشان می‌دهد که محتوای داخل آن مربوط به Navigation است.

در مقابل، عنصر `<div>` به‌تنهایی معنای خاصی درباره محتوای خود ارائه نمی‌کند.

### **عناصر مهم Semantic در Layout**

|Element|کاربرد|
|---|---|
|`<header>`|تعریف Header برای صفحه یا یک بخش|
|`<nav>`|تعریف مجموعه‌ای از لینک‌های مسیریابی|
|`<main>`|مشخص‌کردن محتوای اصلی صفحه|
|`<section>`|تعریف یک بخش موضوعی|
|`<article>`|تعریف محتوای مستقل|
|`<aside>`|تعریف محتوای جانبی|
|`<footer>`|تعریف Footer برای صفحه یا یک بخش|
|`<details>`|نمایش اطلاعات تکمیلی باز و بسته‌شونده|
|`<summary>`|تعریف عنوان برای عنصر `<details>`|

### **4.1. عنصر Header**

عنصر `<header>` برای تعریف بخش معرفی یک صفحه یا یک قسمت از محتوا استفاده می‌شود.

معمولاً شامل موارد زیر است:

- لوگو
    
- عنوان وب‌سایت
    
- توضیحات ابتدایی
    
- لینک‌های معرفی
    
- گاهی Navigation
    

### **Syntax**

```
<header>
    Content
</header>
```

### **Example**

```
<header>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</header>
```

در این مثال، Header شامل عنوان و توضیح ابتدایی سایت است.

### **استفاده از Header داخل Article**

عنصر `<header>` فقط برای ابتدای کل صفحه نیست؛ می‌توان از آن برای معرفی یک Article یا Section نیز استفاده کرد.

```
<article>
    <header>
        <h2>Introduction to HTML</h2>
        <p>Published on December 24, 2026</p>
    </header>

    <p>HTML is the standard markup language for web pages.</p>
</article>
```

در این مثال، Header مربوط به Article است، نه کل وب‌سایت.

**نکته:** یک صفحه می‌تواند چند عنصر `<header>` داشته باشد؛ اما نباید از آن برای نمایش محتوایی استفاده کرد که واقعاً نقش معرفی یا سربرگ ندارد.

### **4.2. عنصر Nav**

عنصر `<nav>` برای مشخص‌کردن مجموعه‌ای از لینک‌های اصلی مسیریابی استفاده می‌شود.

این لینک‌ها معمولاً کاربر را به صفحات یا بخش‌های مهم سایت هدایت می‌کنند.

### **Syntax**

```
<nav>
    Navigation Links
</nav>
```

### **Example**

```
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
</nav>
```

### **استفاده از Nav همراه با List**

برای ساخت Navigation معمولاً از لیست‌های نامرتب استفاده می‌شود.

```
<nav>
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/blog">Blog</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>
```

استفاده از `<ul>` و `<li>` ساختار معنایی لینک‌ها را مشخص می‌کند.

### **چند Navigation در یک صفحه**

یک صفحه می‌تواند چند عنصر `<nav>` داشته باشد؛ برای مثال Navigation اصلی و Navigation مربوط به فهرست مطالب.

```
<header>
    <h1>HTML Tutorial</h1>

    <nav aria-label="Main navigation">
        <a href="/">Home</a>
        <a href="/tutorials">Tutorials</a>
        <a href="/about">About</a>
    </nav>
</header>

<main>
    <nav aria-label="Table of contents">
        <a href="#intro">Introduction</a>
        <a href="#elements">Elements</a>
    </nav>
</main>
```

استفاده از `aria-label` به کاربران Screen Reader کمک می‌کند هدف هر Navigation را تشخیص دهند.

**نکته:** هر مجموعه لینک نباید الزاماً داخل `<nav>` قرار بگیرد. این عنصر بیشتر برای بخش‌های مهم مسیریابی مناسب است.

### **4.3. عنصر Main**

عنصر `<main>` محتوای اصلی و منحصربه‌فرد صفحه را مشخص می‌کند.

محتوای داخل Main معمولاً چیزی است که صفحه برای ارائه آن ایجاد شده است.

### **Syntax**

```
<main>
    Main Content
</main>
```

### **Example**

```
<body>

    <header>
        <h1>News Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/news">News</a>
    </nav>

    <main>
        <h2>Latest News</h2>

        <article>
            <h3>Technology News</h3>
            <p>Latest technology updates...</p>
        </article>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
```

### **قوانین Main**

- در هر صفحه معمولاً فقط یک عنصر `<main>` وجود دارد.
    
- محتوای اصلی و منحصربه‌فرد صفحه باید داخل آن قرار بگیرد.
    
- محتوای تکراری بین صفحات مانند Navigation اصلی، Header و Footer معمولاً داخل Main قرار نمی‌گیرد.
    
- عنصر `<main>` نباید داخل `<article>`, `<aside>`, `<header>`, `<footer>` یا `<nav>` قرار بگیرد.
    

**نکته:** استفاده از Main برای دسترس‌پذیری مهم است؛ زیرا Screen Readerها می‌توانند با کمک Landmarkها مستقیماً به محتوای اصلی صفحه منتقل شوند.

### **4.4. عنصر Section**

عنصر `<section>` برای تعریف یک بخش موضوعی از سند HTML استفاده می‌شود.

هر Section معمولاً یک موضوع مشخص دارد و اغلب با یک Heading معرفی می‌شود.

### **Syntax**

```
<section>
    <h2>Section Title</h2>
    Content
</section>
```

### **Example**

```
<main>

    <section>
        <h2>About Us</h2>
        <p>We build modern websites.</p>
    </section>

    <section>
        <h2>Our Services</h2>
        <p>We provide web development services.</p>
    </section>

    <section>
        <h2>Contact Us</h2>
        <p>Contact us for more information.</p>
    </section>

</main>
```

در این مثال، محتوای صفحه به سه بخش موضوعی تقسیم شده است.

### **چه زمانی از Section استفاده کنیم؟**

زمانی از Section استفاده کنید که:

- محتوا دارای یک موضوع مشخص باشد.
    
- بخواهید چند قسمت مرتبط را گروه‌بندی کنید.
    
- هر قسمت بتواند عنوان مستقلی داشته باشد.
    

**نکته:** برای گروه‌بندی صرفاً ظاهری، معمولاً `<div>` مناسب‌تر است. Section باید تا حد امکان معنای موضوعی مشخصی داشته باشد.

### **4.5. عنصر Article**

عنصر `<article>` برای تعریف محتوای مستقل و خودکفا (Self-contained Content) استفاده می‌شود.

یعنی محتوایی که می‌تواند جدا از سایر قسمت‌های صفحه نیز معنا داشته باشد.

موارد استفاده:

- مقاله‌های وبلاگ
    
- اخبار
    
- پست‌های انجمن
    
- نظرات کاربران
    
- مطالب آموزشی مستقل
    

### **Syntax**

```
<article>
    Content
</article>
```

### **Example**

```
<article>
    <h2>What is HTML?</h2>

    <p>
        HTML stands for HyperText Markup Language.
        It is used to structure web pages.
    </p>

    <p>
        HTML provides elements for headings,
        paragraphs, images, links, and more.
    </p>
</article>
```

در این مثال، Article یک محتوای مستقل درباره HTML است.

### **چند Article در یک صفحه**

```
<main>

    <h1>Latest Articles</h1>

    <article>
        <h2>HTML Basics</h2>
        <p>Learn the fundamentals of HTML.</p>
    </article>

    <article>
        <h2>CSS Basics</h2>
        <p>Learn how to style web pages.</p>
    </article>

    <article>
        <h2>JavaScript Basics</h2>
        <p>Learn how to add interactivity.</p>
    </article>

</main>
```

هر Article یک محتوای مستقل است.

### **تفاوت Section و Article**

|ویژگی|Section|Article|
|---|---|---|
|کاربرد|گروه‌بندی موضوعی محتوا|تعریف محتوای مستقل|
|استقلال|لزوماً مستقل نیست|باید تا حد مناسبی مستقل باشد|
|کاربرد رایج|بخش‌های یک صفحه|مقاله، خبر، پست|
|Heading|معمولاً دارد|معمولاً دارد|

مثال ترکیبی:

```
<main>

    <section>
        <h2>Latest News</h2>

        <article>
            <h3>Technology News</h3>
            <p>Technology content...</p>
        </article>

        <article>
            <h3>Business News</h3>
            <p>Business content...</p>
        </article>
    </section>

</main>
```

در این ساختار:

- Section موضوع کلی اخبار را مشخص می‌کند.
    
- هر Article یک خبر مستقل را نگهداری می‌کند.
    

### **4.6. عنصر Aside**

عنصر `<aside>` برای نمایش محتوایی استفاده می‌شود که ارتباط جانبی با محتوای اصلی دارد.

این محتوا معمولاً مکمل محتوای اصلی است، اما بخش اصلی آن محسوب نمی‌شود.

موارد استفاده:

- Sidebar
    
- لینک‌های مرتبط
    
- تبلیغات
    
- معرفی مطالب پیشنهادی
    
- توضیحات تکمیلی
    
- اطلاعات نویسنده
    

### **Syntax**

```
<aside>
    Related Content
</aside>
```

### **Example**

```
<main>
    <article>
        <h1>Learning HTML</h1>
        <p>HTML is used to structure web pages.</p>
    </article>

    <aside>
        <h2>Related Topics</h2>
        <ul>
            <li><a href="/css">CSS</a></li>
            <li><a href="/javascript">JavaScript</a></li>
        </ul>
    </aside>
</main>
```

در این مثال، Article محتوای اصلی است و Aside لینک‌های مرتبط را نمایش می‌دهد.

### **تفاوت Aside و Sidebar**

- `aside` یک عنصر معنایی HTML است.
    
- `sidebar` معمولاً نامی برای یک ناحیه کناری در طراحی صفحه است.
    

بنابراین، هر Sidebar می‌تواند با استفاده از `<aside>` ساخته شود؛ اما هر عنصر `<aside>` لزوماً نباید از نظر ظاهری در کنار صفحه قرار بگیرد.

### **4.7. عنصر Footer**

عنصر `<footer>` برای تعریف بخش پایانی یک صفحه یا یک قسمت از محتوا استفاده می‌شود.

معمولاً شامل موارد زیر است:

- اطلاعات کپی‌رایت
    
- اطلاعات نویسنده
    
- اطلاعات تماس
    
- لینک‌های مرتبط
    
- اطلاعات حقوقی
    
- لینک‌های شبکه‌های اجتماعی
    

### **Syntax**

```
<footer>
    Footer Content
</footer>
```

### **Example**

```
<footer>
    <p>Copyright 2026 My Website.</p>

    <a href="/privacy">Privacy Policy</a>
    <a href="/terms">Terms of Service</a>
</footer>
```

### **Footer داخل Article**

مانند Header، Footer نیز می‌تواند برای یک بخش مستقل استفاده شود.

```
<article>
    <h2>Introduction to CSS</h2>

    <p>CSS is used to style HTML elements.</p>

    <footer>
        <p>Written by John Doe</p>
    </footer>
</article>
```

در این مثال، Footer مربوط به همان Article است.

### **4.8. عناصر Details و Summary**

عنصر `<details>` برای نمایش اطلاعاتی استفاده می‌شود که کاربر می‌تواند آن‌ها را باز یا بسته کند.

عنصر `<summary>` عنوان یا توضیح کوتاهی برای بخش Details تعریف می‌کند.

### **Example**

```
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML is the standard markup language
        for creating web pages.
    </p>
</details>
```

در این مثال:

- `<summary>` عنوان قابل کلیک را نمایش می‌دهد.
    
- `<details>` محتوای تکمیلی را نگهداری می‌کند.
    
- کاربر می‌تواند محتوا را باز یا بسته کند.
    

### **باز بودن پیش‌فرض Details**

با استفاده از Attribute به نام `open` می‌توان مشخص کرد که Details هنگام بارگذاری صفحه باز باشد.

```
<details open>
    <summary>HTML Information</summary>
    <p>HTML stands for HyperText Markup Language.</p>
</details>
```

این عناصر برای ساخت FAQ، توضیحات تکمیلی و بخش‌های قابل باز و بسته شدن کاربرد دارند.

## **5. روش‌های ایجاد Layout در CSS**

برای ساخت Layoutهای چندستونه و پیچیده، روش‌های مختلفی در CSS وجود دارد.

چهار روش اصلی که در این فصل بررسی می‌کنیم:

1. CSS Frameworks
    
2. CSS Float
    
3. CSS Flexbox
    
4. CSS Grid
    

هر روش ویژگی‌ها و کاربردهای خاص خود را دارد.

### **5.1. CSS Frameworks**

CSS Framework مجموعه‌ای از کدها، کلاس‌ها و ابزارهای آماده CSS است که فرایند طراحی و پیاده‌سازی رابط کاربری را سریع‌تر می‌کند.

به‌جای اینکه تمام استایل‌ها را از ابتدا بنویسیم، می‌توانیم از کلاس‌ها و Componentهای آماده استفاده کنیم.

برخی از Frameworkهای معروف:

- **Bootstrap:** یک Framework محبوب برای ساخت رابط‌های کاربری Responsive.
    
- **W3.CSS:** یک Framework سبک CSS از W3Schools.
    
- **Tailwind CSS:** یک Utility-first CSS Framework که با کلاس‌های کوچک و ترکیبی کار می‌کند.
    
- **Foundation:** یک Framework برای ساخت رابط‌های کاربری Responsive.
    

### **مثال استفاده از Bootstrap**

در این مثال از کلاس‌های Bootstrap برای ساخت Layout استفاده می‌کنیم.

ابتدا Bootstrap را به سند HTML متصل می‌کنیم:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Bootstrap Layout</title>

    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
        rel="stylesheet"
    >
</head>

<body>

    <div class="container">
        <div class="row">

            <div class="col-md-8">
                <h2>Main Content</h2>
                <p>This is the main content area.</p>
            </div>

            <div class="col-md-4">
                <h2>Sidebar</h2>
                <p>This is the sidebar.</p>
            </div>

        </div>
    </div>

</body>

</html>
```

در این مثال:

- `container` یک Container برای محتوا ایجاد می‌کند.
    
- `row` یک ردیف برای ستون‌ها می‌سازد.
    
- `col-md-8` فضایی معادل 8 ستون از سیستم 12 ستونی Bootstrap را در اندازه‌های Medium و بزرگ‌تر اشغال می‌کند.
    
- `col-md-4` فضایی معادل 4 ستون را اشغال می‌کند.
    

در مجموع، دو ستون تمام عرض سیستم 12 ستونی را پر می‌کنند.

### **مزایای CSS Framework**

- افزایش سرعت توسعه
    
- وجود کلاس‌های آماده
    
- پشتیبانی از Responsive Design
    
- یکپارچگی ظاهری اجزای سایت
    
- کاهش نیاز به نوشتن CSS تکراری
    

### **معایب CSS Framework**

- ممکن است کدهای CSS غیرضروری وارد پروژه شوند.
    
- یادگیری و تسلط بر کلاس‌های Framework زمان‌بر است.
    
- سفارشی‌سازی بعضی طراحی‌ها ممکن است دشوار شود.
    
- وابستگی بیش‌ازحد به Framework می‌تواند درک CSS پایه را کاهش دهد.
    

**نکته:** Framework جایگزین HTML و CSS نیست؛ بلکه ابزاری برای سریع‌تر و منظم‌تر کردن توسعه رابط کاربری است.

### **5.2. CSS Float**

ویژگی `float` در CSS برای قرار دادن یک عنصر در سمت چپ یا راست Container استفاده می‌شود.

این ویژگی در ابتدا بیشتر برای قرار دادن تصاویر در کنار متن طراحی شده بود؛ اما در گذشته از آن برای ساخت Layoutهای چندستونه نیز استفاده می‌شد.

### **مقادیر Float**

|Value|کاربرد|
|---|---|
|`left`|قرارگیری عنصر در سمت چپ|
|`right`|قرارگیری عنصر در سمت راست|
|`none`|غیرفعال‌کردن Float|
|`inline-start`|قرارگیری در ابتدای جهت نوشتار|
|`inline-end`|قرارگیری در انتهای جهت نوشتار|

### **Syntax**

```
selector {
    float: left;
}
```

### **Example: قرار دادن تصویر کنار متن**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <style>
        img {
            float: left;
            width: 150px;
            margin-right: 15px;
        }
    </style>
</head>

<body>

    <img src="image.jpg" alt="Example image">

    <p>
        This text flows around the image.
        The image is positioned on the left side.
        The remaining text uses the available space.
    </p>

</body>

</html>
```

در این مثال:

- تصویر به سمت چپ شناور می‌شود.
    
- متن در فضای باقی‌مانده کنار تصویر قرار می‌گیرد.
    
- `margin-right` بین تصویر و متن فاصله ایجاد می‌کند.
    

### **استفاده از Float برای ساخت دو ستون**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <style>
        .sidebar {
            float: left;
            width: 30%;
            background-color: lightgray;
            padding: 20px;
            box-sizing: border-box;
        }

        .content {
            float: left;
            width: 70%;
            padding: 20px;
            box-sizing: border-box;
        }
    </style>
</head>

<body>

    <div class="sidebar">
        <h2>Sidebar</h2>
        <p>Sidebar content.</p>
    </div>

    <div class="content">
        <h2>Main Content</h2>
        <p>Main content goes here.</p>
    </div>

</body>

</html>
```

در این مثال:

- Sidebar سی درصد عرض را اشغال می‌کند.
    
- Content هفتاد درصد عرض را اشغال می‌کند.
    
- هر دو عنصر به سمت چپ Float شده‌اند.
    

### **مشکل Float و ارتفاع Container**

یکی از مشکلات رایج Float این است که عناصر شناور ممکن است از جریان عادی صفحه خارج شوند و Container والد، ارتفاع آن‌ها را به‌درستی در محاسبه ارتفاع خود لحاظ نکند.

برای مثال:

```
<div class="container">
    <div class="column">Column 1</div>
    <div class="column">Column 2</div>
</div>
```

```
.column {
    float: left;
    width: 50%;
}
```

ممکن است Container والد ارتفاع مورد انتظار را نداشته باشد.

### **روش اول: Clearfix**

یک روش قدیمی و شناخته‌شده برای حل این مشکل، استفاده از Clearfix است.

```
.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

سپس:

```
<div class="container clearfix">
    <div class="column">Column 1</div>
    <div class="column">Column 2</div>
</div>
```

در این روش، Pseudo-element بعد از محتوای Container ایجاد می‌شود و Floatها را پاک می‌کند.

### **ویژگی Clear**

ویژگی `clear` مشخص می‌کند که یک عنصر در کنار کدام Floatها اجازه قرارگیری ندارد.

مقادیر رایج:

|Value|کاربرد|
|---|---|
|`left`|جلوگیری از قرارگیری کنار Float چپ|
|`right`|جلوگیری از قرارگیری کنار Float راست|
|`both`|جلوگیری از قرارگیری کنار هر دو|
|`none`|عدم اعمال محدودیت|

Example:

```
<div class="box">Floating Box</div>

<p>This paragraph may appear beside the box.</p>

<p class="clear">This paragraph starts below the float.</p>
```

```
.box {
    float: left;
    width: 150px;
    height: 100px;
    background-color: lightblue;
}

.clear {
    clear: both;
}
```

**نکته:** Float هنوز برای چیدمان متن در کنار تصویر کاربرد دارد؛ اما برای ساخت Layoutهای اصلی و چندستونه در پروژه‌های جدید معمولاً Flexbox و Grid انتخاب‌های مناسب‌تری هستند.

### **5.3. CSS Flexbox**

Flexbox یا Flexible Box Layout یک سیستم چیدمان یک‌بعدی در CSS است.

منظور از یک‌بعدی بودن این است که عناصر را می‌توان در یک محور اصلی مرتب کرد:

- افقی (Row)
    
- عمودی (Column)
    

Flexbox برای موارد زیر بسیار کاربردی است:

- ساخت Navigation
    
- قرار دادن عناصر در یک ردیف
    
- ساخت Card Layoutهای ساده
    
- تنظیم فاصله بین عناصر
    
- ترازکردن افقی و عمودی
    
- ساخت Header و Footerهای انعطاف‌پذیر
    

### **فعال‌کردن Flexbox**

برای فعال‌کردن Flexbox کافی است به Container ویژگی زیر را بدهیم:

```
.container {
    display: flex;
}
```

با این کار Container به یک Flex Container تبدیل می‌شود و فرزندان مستقیم آن Flex Item خواهند بود.

### **Example**

```
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
</div>
```

```
.container {
    display: flex;
    gap: 10px;
}

.item {
    background-color: lightblue;
    padding: 20px;
}
```

در این مثال، عناصر به‌صورت پیش‌فرض در یک ردیف قرار می‌گیرند.

### **Flex Direction**

ویژگی `flex-direction` جهت محور اصلی را مشخص می‌کند.

|Value|کاربرد|
|---|---|
|`row`|قرارگیری از ابتدا تا انتهای محور افقی|
|`row-reverse`|قرارگیری در جهت معکوس ردیف|
|`column`|قرارگیری در محور عمودی|
|`column-reverse`|قرارگیری در جهت معکوس ستون|

Example:

```
.container {
    display: flex;
    flex-direction: column;
}
```

در این حالت عناصر به‌جای ردیف، به‌صورت عمودی قرار می‌گیرند.

### **Justify Content**

ویژگی `justify-content` نحوه توزیع Flex Itemها را در محور اصلی مشخص می‌کند.

مقادیر پرکاربرد:

|Value|کاربرد|
|---|---|
|`flex-start`|قرارگیری در ابتدای محور اصلی|
|`flex-end`|قرارگیری در انتهای محور اصلی|
|`center`|قرارگیری در مرکز|
|`space-between`|فاصله برابر بین عناصر|
|`space-around`|فضای اطراف هر عنصر|
|`space-evenly`|فاصله یکنواخت بین عناصر و لبه‌ها|

Example:

```
.container {
    display: flex;
    justify-content: space-between;
}
```

### **Align Items**

ویژگی `align-items` نحوه ترازشدن عناصر را در محور متقاطع (Cross Axis) مشخص می‌کند.

|Value|کاربرد|
|---|---|
|`stretch`|کشیده‌شدن عناصر در محور متقاطع|
|`flex-start`|تراز در ابتدای محور متقاطع|
|`flex-end`|تراز در انتهای محور متقاطع|
|`center`|تراز در مرکز|
|`baseline`|تراز براساس خط پایه متن|

Example:

```
.container {
    display: flex;
    align-items: center;
    height: 200px;
}
```

در این مثال، عناصر در محور متقاطع در مرکز قرار می‌گیرند.

### **Flex Wrap**

به‌صورت پیش‌فرض Flex Itemها تلاش می‌کنند در یک خط باقی بمانند.

با استفاده از `flex-wrap` می‌توان اجازه داد عناصر در صورت کمبود فضا به خط بعد منتقل شوند.

|Value|کاربرد|
|---|---|
|`nowrap`|باقی‌ماندن در یک خط|
|`wrap`|انتقال به خط بعد در صورت نیاز|
|`wrap-reverse`|انتقال به خطوط در جهت معکوس|

Example:

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.item {
    flex: 1 1 200px;
}
```

### **Gap**

ویژگی `gap` فاصله بین Flex Itemها را مشخص می‌کند.

```
.container {
    display: flex;
    gap: 20px;
}
```

می‌توان فاصله سطر و ستون را جداگانه نیز تعیین کرد:

```
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 20px;
    column-gap: 30px;
}
```

### **Flex Property**

ویژگی کوتاه‌شده `flex` نحوه رشد، کوچک‌شدن و اندازه پایه یک Flex Item را مشخص می‌کند.

```
.item {
    flex: 1;
}
```

در بسیاری از کاربردهای رایج، این دستور باعث می‌شود آیتم‌ها فضای آزاد را به‌صورت مساوی تقسیم کنند.

### **Example: ساخت Layout با Flexbox**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Flexbox Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .layout {
            display: flex;
            gap: 20px;
        }

        .sidebar {
            flex: 1;
            background-color: lightgray;
            padding: 20px;
        }

        .content {
            flex: 3;
            background-color: lightblue;
            padding: 20px;
        }
    </style>
</head>

<body>

    <div class="layout">

        <aside class="sidebar">
            <h2>Sidebar</h2>
            <p>Sidebar content.</p>
        </aside>

        <main class="content">
            <h2>Main Content</h2>
            <p>Main content area.</p>
        </main>

    </div>

</body>

</html>
```

در این مثال:

- Container اصلی دارای `display: flex` است.
    
- Sidebar مقدار `flex: 1` دارد.
    
- Main Content مقدار `flex: 3` دارد.
    
- فضای در دسترس تقریباً به نسبت 1 به 3 بین دو بخش تقسیم می‌شود.
    

**نکته:** Flexbox برای چیدمان یک‌بعدی مناسب است؛ اگر بخواهیم هم‌زمان ردیف‌ها و ستون‌ها را با کنترل دقیق مدیریت کنیم، CSS Grid انتخاب مناسب‌تری خواهد بود.

### **5.4. CSS Grid**

CSS Grid یک سیستم چیدمان دوبعدی (Two-dimensional Layout) در CSS است.

برخلاف Flexbox که تمرکز اصلی آن بر یک محور است، Grid امکان کنترل هم‌زمان ردیف‌ها و ستون‌ها را فراهم می‌کند.

Grid برای موارد زیر بسیار مناسب است:

- ساخت Layout کلی وب‌سایت
    
- ساخت صفحات چندستونه
    
- طراحی Dashboard
    
- ساخت Gallery
    
- چیدمان Cardها
    
- ساخت ساختارهای پیچیده و Responsive
    

### **فعال‌کردن Grid**

```
.container {
    display: grid;
}
```

با این دستور، عنصر به Grid Container تبدیل می‌شود و فرزندان مستقیم آن Grid Item خواهند بود.

### **تعریف ستون‌ها با Grid Template Columns**

ویژگی `grid-template-columns` تعداد و اندازه ستون‌ها را مشخص می‌کند.

Example:

```
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

در این مثال سه ستون با عرض 200px ایجاد می‌شوند.

### **استفاده از درصد**

```
.container {
    display: grid;
    grid-template-columns: 30% 70%;
}
```

در این مثال:

- ستون اول سی درصد عرض را می‌گیرد.
    
- ستون دوم هفتاد درصد عرض را می‌گیرد.
    

### **استفاده از Fraction Unit**

واحد `fr` برای تقسیم فضای آزاد Grid بین ستون‌ها استفاده می‌شود.

```
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

در این مثال، فضای در دسترس بین ستون‌ها به نسبت زیر تقسیم می‌شود:

- ستون اول: 1 سهم
    
- ستون دوم: 2 سهم
    
- ستون سوم: 1 سهم
    

### **تعریف ردیف‌ها با Grid Template Rows**

ویژگی `grid-template-rows` اندازه ردیف‌ها را مشخص می‌کند.

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 100px 200px;
}
```

در این مثال:

- دو ستون هم‌اندازه داریم.
    
- ردیف اول 100px ارتفاع دارد.
    
- ردیف دوم 200px ارتفاع دارد.
    

### **فاصله بین Grid Itemها**

با استفاده از `gap` می‌توان فاصله بین ردیف‌ها و ستون‌ها را تعیین کرد.

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

یا به‌صورت جداگانه:

```
.container {
    row-gap: 15px;
    column-gap: 25px;
}
```

### **Repeat Function**

برای تعریف چند ستون یا ردیف مشابه می‌توان از تابع `repeat()` استفاده کرد.

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

این دستور معادل سه ستون با اندازه `1fr` است.

### **Minmax Function**

تابع `minmax()` حداقل و حداکثر اندازه یک Track را مشخص می‌کند.

```
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(200px, 1fr));
}
```

در این مثال، هر ستون حداقل 200px فضا نیاز دارد و در صورت وجود فضای آزاد می‌تواند رشد کند.

### **Auto Fit و Auto Fill**

این دو مقدار برای ایجاد Gridهای انعطاف‌پذیر کاربرد دارند.

```
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

- `auto-fit`: ستون‌های ممکن را ایجاد می‌کند و فضای ستون‌های خالی را می‌تواند بین ستون‌های موجود توزیع کند.
    
- `auto-fill`: تا جای ممکن Track ایجاد می‌کند و فضای Trackهای خالی را حفظ می‌کند.
    

این الگو برای ساخت Card Layoutهای Responsive بسیار کاربردی است.

### **Example: ساخت Layout با Grid**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Grid Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .container {
            display: grid;
            grid-template-columns: 1fr 3fr;
            gap: 20px;
        }

        .sidebar {
            background-color: lightgray;
            padding: 20px;
        }

        .content {
            background-color: lightblue;
            padding: 20px;
        }
    </style>
</head>

<body>

    <div class="container">

        <aside class="sidebar">
            <h2>Sidebar</h2>
            <p>Sidebar content.</p>
        </aside>

        <main class="content">
            <h2>Main Content</h2>
            <p>Main content area.</p>
        </main>

    </div>

</body>

</html>
```

در این مثال:

- Container به Grid تبدیل شده است.
    
- دو ستون ایجاد شده‌اند.
    
- ستون اول یک سهم و ستون دوم سه سهم از فضای در دسترس را دریافت می‌کند.
    

### **Grid Template Areas**

یکی از قابلیت‌های کاربردی Grid، نام‌گذاری نواحی مختلف Layout است.

```
.container {
    display: grid;

    grid-template-columns: 1fr 3fr;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

در این مثال، ساختار Layout به شکل زیر است:

```
+-------------------------------+
|             HEADER            |
+-----------+-------------------+
|  SIDEBAR  |       MAIN        |
+-----------+-------------------+
|             FOOTER            |
+-------------------------------+
```

این قابلیت خوانایی و مدیریت Layoutهای پیچیده را بسیار ساده‌تر می‌کند.

### **مقایسه Flexbox و Grid**

|ویژگی|Flexbox|Grid|
|---|---|---|
|نوع Layout|یک‌بعدی|دوبعدی|
|محور اصلی|یک محور در هر جهت چیدمان|ردیف و ستون هم‌زمان|
|کنترل ردیف و ستون|محدودتر|دقیق‌تر|
|کاربرد|Navigation، Toolbar، Card Row|Page Layout، Dashboard، Gallery|
|تعریف نواحی|به شکل مستقیم ندارد|Grid Areas|
|Responsive|بله|بله|

**نکته:** Flexbox و Grid رقیب یکدیگر نیستند. در پروژه‌های واقعی معمولاً از هر دو استفاده می‌شود؛ برای مثال Grid برای Layout اصلی صفحه و Flexbox برای چیدمان آیتم‌های داخل Header.

## **6. مقایسه چهار روش اصلی Layout**

تا اینجا با چهار روش ایجاد Layout آشنا شدیم. حالا بهتر است بدانیم هرکدام چه زمانی انتخاب مناسبی هستند.

|روش|کاربرد اصلی|وضعیت استفاده در پروژه‌های جدید|
|---|---|---|
|CSS Framework|توسعه سریع با ابزارهای آماده|بسیار رایج|
|Float|قرارگیری متن کنار تصاویر|محدودتر از گذشته|
|Flexbox|چیدمان یک‌بعدی|بسیار رایج|
|Grid|چیدمان دوبعدی و ساختار صفحات|بسیار رایج|

### **چه زمانی از هر روش استفاده کنیم؟**

**CSS Framework:**

- وقتی سرعت توسعه اهمیت زیادی دارد.
    
- وقتی می‌خواهیم از Componentها و کلاس‌های آماده استفاده کنیم.
    
- وقتی پروژه به یک سیستم طراحی مشخص نیاز دارد.
    

**Float:**

- وقتی می‌خواهیم متن اطراف تصویر قرار بگیرد.
    
- وقتی با پروژه‌های قدیمی‌تر کار می‌کنیم.
    
- برای Layout اصلی صفحات جدید معمولاً انتخاب اول نیست.
    

**Flexbox:**

- وقتی عناصر باید در یک ردیف یا ستون مرتب شوند.
    
- وقتی به ترازکردن و توزیع فضای عناصر نیاز داریم.
    
- وقتی ساختار چیدمان ساده و یک‌بعدی است.
    

**Grid:**

- وقتی به ردیف و ستون به‌صورت هم‌زمان نیاز داریم.
    
- وقتی ساختار صفحه چند ناحیه مشخص دارد.
    
- وقتی می‌خواهیم Layoutهای پیچیده و Responsive بسازیم.
    

## **7. ساخت یک Layout کامل با Semantic HTML و CSS Grid**

حالا می‌توانیم تمام مفاهیمی را که یاد گرفتیم در یک مثال ترکیبی استفاده کنیم.

هدف ساخت یک صفحه وب با بخش‌های زیر است:

- Header
    
- Navigation
    
- Sidebar
    
- Main Content
    
- Footer
    

### **ساختار پروژه**

```
website/
│
├── index.html
│
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

### **فایل HTML**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Complete Website Layout</title>

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <header class="header">
        <h1>My Website</h1>
        <p>Learn Web Development</p>
    </header>

    <nav class="navigation">
        <a href="/">Home</a>
        <a href="/tutorials">Tutorials</a>
        <a href="/projects">Projects</a>
        <a href="/contact">Contact</a>
    </nav>

    <div class="layout">

        <aside class="sidebar">
            <h2>Topics</h2>

            <ul>
                <li><a href="/html">HTML</a></li>
                <li><a href="/css">CSS</a></li>
                <li><a href="/javascript">JavaScript</a></li>
            </ul>
        </aside>

        <main class="main-content">

            <section>
                <h2>Welcome</h2>

                <p>
                    Welcome to my website.
                    Here you can learn web development.
                </p>
            </section>

            <section>
                <h2>Latest Articles</h2>

                <article>
                    <h3>HTML Basics</h3>
                    <p>Learn the fundamentals of HTML.</p>
                </article>

                <article>
                    <h3>CSS Basics</h3>
                    <p>Learn how to style web pages.</p>
                </article>
            </section>

        </main>

    </div>

    <footer class="footer">
        <p>Copyright 2026 - My Website</p>
    </footer>

</body>

</html>
```

### **فایل CSS**

```
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
}

.header {
    background-color: #333;
    color: white;
    padding: 30px;
    text-align: center;
}

.navigation {
    display: flex;
    gap: 20px;
    background-color: #444;
    padding: 15px;
}

.navigation a {
    color: white;
    text-decoration: none;
}

.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 20px;
    padding: 20px;
}

.sidebar {
    background-color: #f0f0f0;
    padding: 20px;
}

.main-content {
    padding: 20px;
    background-color: #fafafa;
}

article {
    padding: 15px;
    margin-bottom: 15px;
    background-color: #e8e8e8;
}

.footer {
    background-color: #333;
    color: white;
    padding: 20px;
    text-align: center;
}
```

### **بررسی ساختار**

در این پروژه از HTML و CSS به شکل جداگانه استفاده کرده‌ایم.

**در HTML:**

- ساختار معنایی صفحه را تعریف کردیم.
    
- محتوا را با عناصر Semantic دسته‌بندی کردیم.
    
- از Section و Article برای گروه‌بندی محتوای اصلی استفاده کردیم.
    

**در CSS:**

- با Flexbox لینک‌های Navigation را کنار هم قرار دادیم.
    
- با Grid یک Layout دو ستونه ساختیم.
    
- با Padding و Margin فاصله‌های مناسب ایجاد کردیم.
    
- با Background و Color ظاهر بخش‌ها را مشخص کردیم.
    

این مثال نشان می‌دهد که می‌توان از چند تکنیک مختلف Layout در یک صفحه استفاده کرد.

## **8. نکات تکمیلی برای طراحی Layout حرفه‌ای**

### **8.1. تفاوت Structure و Layout**

این دو مفهوم به یکدیگر مرتبط هستند، اما یکسان نیستند.

**Structure:**

ساختار معنایی و منطقی محتوا را مشخص می‌کند.

مثال:

```
<header>
    <h1>Website</h1>
</header>

<main>
    <article>
        <h2>Article Title</h2>
        <p>Article content.</p>
    </article>
</main>

<footer>
    <p>Copyright</p>
</footer>
```

**Layout:**

موقعیت و نحوه نمایش عناصر را مشخص می‌کند.

مثال:

```
body {
    display: grid;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}
```

HTML مشخص می‌کند چه بخش‌هایی داریم و CSS مشخص می‌کند این بخش‌ها چگونه نمایش داده شوند.

### **8.2. تفاوت Semantic و Non-Semantic Elements**

عناصر HTML از نظر معنایی می‌توانند متفاوت باشند.

**Semantic Elements:**

عناصری هستند که مفهوم مشخصی دارند.

مانند:

```
<header></header>
<nav></nav>
<main></main>
<section></section>
<article></article>
<aside></aside>
<footer></footer>
```

**Non-Semantic Elements:**

عناصری هستند که به‌تنهایی مفهوم خاصی درباره محتوای داخلی خود ندارند.

دو نمونه مهم:

```
<div></div>
<span></span>
```

برای مثال:

```
<div class="card">
    <h2>HTML</h2>
    <p>Learn HTML basics.</p>
</div>
```

عنصر `<div>` فقط یک Container عمومی است.

اما:

```
<article>
    <h2>HTML</h2>
    <p>Learn HTML basics.</p>
</article>
```

عنصر `<article>` نشان می‌دهد که محتوای داخلی یک محتوای مستقل است.

**نکته:** Semantic بودن یک عنصر به معنای داشتن ظاهر خاص نیست. ظاهر عناصر Semantic را نیز می‌توان با CSS تغییر داد.

### **8.3. استفاده از Div برای Layout**

با اینکه عناصر Semantic برای تعریف ساختار صفحه مناسب هستند، اما عنصر `<div>` همچنان کاربرد بسیار زیادی دارد.

برای مثال، ممکن است بخواهیم چند عنصر را صرفاً برای اعمال یک Layout مشترک گروه‌بندی کنیم.

```
<div class="container">

    <header>
        <h1>My Website</h1>
    </header>

    <main>
        <h2>Welcome</h2>
        <p>Website content.</p>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</div>
```

در این مثال، Div یک Container عمومی برای مدیریت ساختار کلی صفحه است.

### **8.4. استفاده از Box Sizing**

یکی از مشکلات رایج در طراحی Layout، محاسبه اندازه عناصر است.

به‌صورت پیش‌فرض، `width` و `height` فقط محتوای عنصر را اندازه‌گیری می‌کنند و Padding و Border به اندازه نهایی اضافه می‌شوند.

برای مثال:

```
.box {
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```

عرض نهایی عنصر برابر با 350px خواهد بود:

\[ 300 + 20 + 20 + 5 + 5 = 350px \]

با استفاده از `box-sizing: border-box` می‌توان Padding و Border را داخل عرض تعیین‌شده محاسبه کرد.

```
* {
    box-sizing: border-box;
}
```

این روش در طراحی Layoutهای چندستونه بسیار کاربردی است.

### **8.5. استفاده از Max Width**

برای اینکه محتوای صفحه در نمایشگرهای بزرگ بیش‌ازحد کشیده نشود، می‌توان از `max-width` استفاده کرد.

```
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

در این مثال:

- Container نود درصد عرض فضای موجود را می‌گیرد.
    
- عرض آن از 1200px بیشتر نمی‌شود.
    
- `margin: 0 auto` آن را به‌صورت افقی در مرکز قرار می‌دهد.
    

### **8.6. Layout و Accessibility**

ساختار مناسب HTML به کاربران دارای محدودیت‌های بینایی یا حرکتی کمک می‌کند تا راحت‌تر با وب‌سایت تعامل داشته باشند.

نکات مهم:

- از عناصر Semantic برای تعریف قسمت‌های مختلف صفحه استفاده کنید.
    
- برای هر Navigation مهم یک نام قابل تشخیص تعریف کنید.
    
- Headingها را به ترتیب منطقی استفاده کنید.
    
- محتوای اصلی را داخل `<main>` قرار دهید.
    
- از عناصر HTML متناسب با مفهوم محتوا استفاده کنید.
    
- تنها به رنگ یا موقعیت بصری برای انتقال مفهوم متکی نباشید.
    

### **8.7. Layout و Responsive Design**

یک Layout حرفه‌ای باید در اندازه‌های مختلف صفحه قابل استفاده باشد.

برای مثال، ممکن است در دسکتاپ Sidebar و Main Content کنار هم قرار بگیرند؛ اما در موبایل بهتر باشد به‌صورت عمودی نمایش داده شوند.

برای این کار می‌توان از Media Query استفاده کرد.

```
.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 20px;
}

@media (max-width: 600px) {
    .layout {
        grid-template-columns: 1fr;
    }
}
```

در این مثال:

- در نمایشگرهای بزرگ‌تر از 600px، دو ستون داریم.
    
- در عرض 600px و کمتر، ستون‌ها به یک ستون تبدیل می‌شوند.
    

در فصل‌های مربوط به Responsive Design، Media Query و تکنیک‌های واکنش‌گرا را با جزئیات بیشتری بررسی خواهیم کرد.

## **9. اشتباهات رایج (Common Mistakes)**

### **9.1. استفاده از Div برای تمام قسمت‌های صفحه**

اشتباه:

```
<div class="header">Header</div>
<div class="nav">Navigation</div>
<div class="main">Main Content</div>
<div class="footer">Footer</div>
```

این کد از نظر ساختار ظاهری قابل استفاده است؛ اما معنای بخش‌ها را به‌خوبی مشخص نمی‌کند.

بهتر:

```
<header>Header</header>
<nav>Navigation</nav>
<main>Main Content</main>
<footer>Footer</footer>
```

### **9.2. استفاده نادرست از Main**

عنصر `<main>` برای محتوای اصلی صفحه است و نباید برای هر بخش کوچک یا محتوای جانبی استفاده شود.

اشتباه:

```
<main>
    <main>
        <h1>Welcome</h1>
    </main>
</main>
```

در هر صفحه معمولاً فقط یک Main وجود دارد.

### **9.3. اشتباه گرفتن Section و Div**

اگر هدف فقط گروه‌بندی عناصر برای استایل‌دهی باشد، استفاده از Section همیشه انتخاب مناسبی نیست.

برای گروه‌بندی عمومی:

```
<div class="container">
    <p>Content</p>
</div>
```

برای بخش موضوعی:

```
<section>
    <h2>About Us</h2>
    <p>Information about our company.</p>
</section>
```

### **9.4. استفاده از Float برای تمام Layoutها**

استفاده از Float برای ساخت تمام Layoutهای جدید می‌تواند مدیریت صفحه را دشوار کند.

برای Layoutهای اصلی بهتر است از Flexbox یا Grid استفاده شود.

### **9.5. فراموش کردن Clearfix**

در Layoutهای قدیمی مبتنی بر Float، نادیده‌گرفتن رفتار Container والد ممکن است باعث شود ارتفاع Container به‌درستی محاسبه نشود.

### **9.6. استفاده نادرست از Flexbox**

اشتباه:

```
.container {
    display: flex;
    align-items: center;
}
```

درحالی‌که تصور کنیم `align-items: center` همیشه عناصر را به‌صورت افقی در مرکز قرار می‌دهد.

در واقع، `align-items` عناصر را در محور متقاطع تراز می‌کند و جهت آن به `flex-direction` بستگی دارد.

### **9.7. استفاده نادرست از Grid**

اشتباه:

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

درحالی‌که تصور کنیم این کد به‌تنهایی در تمام اندازه‌های صفحه Responsive خواهد بود.

این کد همیشه سه ستون ایجاد می‌کند؛ برای تغییر تعداد ستون‌ها در عرض‌های مختلف باید از تکنیک‌هایی مانند `auto-fit` یا Media Query استفاده کنیم.

### **9.8. فراموش کردن Box Sizing**

در Layoutهای درصدی، استفاده‌نکردن از `box-sizing: border-box` می‌تواند باعث شود مجموع عرض عناصر از عرض Container بیشتر شود.

### **9.9. استفاده بیش‌ازحد از عناصر Semantic**

هر محتوایی لزوماً نباید داخل Section یا Article قرار بگیرد.

از Semantic Elements زمانی استفاده کنید که مفهوم آن‌ها با محتوای موردنظر مطابقت داشته باشد.

## **10. نکات کلیدی (Key Notes)**

- Layout به ساختار و چیدمان قسمت‌های مختلف یک صفحه وب گفته می‌شود.
    
- HTML وظیفه تعریف Structure و CSS وظیفه کنترل Layout و ظاهر را بر عهده دارد.
    
- `<header>` برای بخش معرفی صفحه یا یک قسمت از محتوا استفاده می‌شود.
    
- `<nav>` مجموعه لینک‌های اصلی مسیریابی را مشخص می‌کند.
    
- `<main>` محتوای اصلی و منحصربه‌فرد صفحه را مشخص می‌کند.
    
- `<section>` برای گروه‌بندی محتوای موضوعی استفاده می‌شود.
    
- `<article>` برای محتوای مستقل و خودکفا کاربرد دارد.
    
- `<aside>` محتوای جانبی و مرتبط با محتوای اصلی را مشخص می‌کند.
    
- `<footer>` بخش پایانی صفحه یا یک قسمت از محتوا را تعریف می‌کند.
    
- `<details>` و `<summary>` برای ساخت محتوای باز و بسته‌شونده استفاده می‌شوند.
    
- CSS Frameworkها ابزارها و کلاس‌های آماده‌ای برای توسعه سریع‌تر رابط کاربری ارائه می‌دهند.
    
- Float بیشتر برای قرارگیری متن در اطراف تصاویر مناسب است.
    
- Flexbox یک سیستم Layout یک‌بعدی است.
    
- Grid یک سیستم Layout دوبعدی است.
    
- Flexbox و Grid می‌توانند در یک پروژه به‌صورت هم‌زمان استفاده شوند.
    
- برای Layoutهای مدرن معمولاً Flexbox و Grid انتخاب‌های مناسبی هستند.
    
- استفاده از Semantic HTML به بهبود Accessibility و درک ساختار صفحه کمک می‌کند.
    
- برای طراحی Responsive باید از تکنیک‌هایی مانند Grid، Flexbox و Media Query استفاده کرد.
    

## **11. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Layout|چیدمان و ساختار صفحه|
|Structure|ساختار منطقی و معنایی محتوا|
|Semantic HTML|HTML دارای عناصر با معنای مشخص|
|Non-Semantic|عناصر بدون معنای محتوایی مشخص|
|Header|بخش معرفی یا سربرگ|
|Navigation|سیستم مسیریابی|
|Main Content|محتوای اصلی صفحه|
|Sidebar|ناحیه کناری صفحه|
|Footer|بخش پایانی صفحه|
|Section|بخش موضوعی محتوا|
|Article|محتوای مستقل|
|Aside|محتوای جانبی|
|Container|محفظه یا عنصر نگهدارنده|
|CSS Framework|مجموعه ابزارها و کلاس‌های آماده CSS|
|Float|شناورکردن عنصر در سمت چپ یا راست|
|Clearfix|روشی برای مدیریت Floatهای فرزند|
|Flexbox|سیستم چیدمان یک‌بعدی CSS|
|Flex Container|عنصر والد دارای `display: flex`|
|Flex Item|فرزند مستقیم Flex Container|
|Flex Direction|جهت محور اصلی Flexbox|
|Justify Content|توزیع عناصر در محور اصلی|
|Align Items|ترازکردن عناصر در محور متقاطع|
|Flex Wrap|انتقال عناصر به خط بعد|
|Grid|سیستم چیدمان دوبعدی CSS|
|Grid Container|عنصر والد دارای `display: grid`|
|Grid Item|فرزند مستقیم Grid Container|
|Grid Track|یک ردیف یا ستون در Grid|
|Grid Area|ناحیه‌ای از ساختار Grid|
|Fraction Unit|واحد `fr` برای تقسیم فضای آزاد|
|Responsive Design|طراحی سازگار با اندازه‌های مختلف|
|Media Query|قانون CSS برای اعمال استایل در شرایط مشخص|
|Accessibility|دسترس‌پذیری برای تمام کاربران|
|Landmark|ناحیه معنایی قابل تشخیص برای فناوری‌های کمکی|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1: ساختار پایه Layout**

یک صفحه HTML بسازید که دارای بخش‌های زیر باشد:

- Header
    
- Navigation
    
- Main
    
- Footer
    

### **تمرین 2: استفاده از Header و Footer**

یک Article ایجاد کنید که دارای Header و Footer اختصاصی خودش باشد.

Header باید عنوان مقاله و Footer باید نام نویسنده را نمایش دهد.

### **تمرین 3: Navigation**

یک Navigation با استفاده از `<nav>`, `<ul>`, `<li>` و `<a>` بسازید که شامل لینک‌های Home، About، Services و Contact باشد.

### **تمرین 4: استفاده از Section**

یک صفحه با سه Section ایجاد کنید:

- About Us
    
- Our Services
    
- Contact Us
    

هر Section باید عنوان و یک پاراگراف داشته باشد.

### **تمرین 5: استفاده از Article**

یک صفحه وبلاگ بسازید که شامل سه Article مستقل باشد.

هر Article باید عنوان، متن و اطلاعات نویسنده داشته باشد.

### **تمرین 6: استفاده از Aside**

یک صفحه ایجاد کنید که محتوای اصلی آن داخل Article و لینک‌های مرتبط آن داخل Aside قرار گرفته باشند.

### **تمرین 7: Details و Summary**

یک بخش FAQ با استفاده از `<details>` و `<summary>` بسازید که شامل سه سؤال و پاسخ باشد.

### **تمرین 8: Layout با Float**

یک تصویر را در سمت چپ قرار دهید و متن را در اطراف آن نمایش دهید.

### **تمرین 9: Layout دو ستونه با Float**

یک صفحه دو ستونه با استفاده از Float ایجاد کنید:

- Sidebar با عرض 30 درصد
    
- Main Content با عرض 70 درصد
    

### **تمرین 10: Layout با Flexbox**

سه Card در یک ردیف ایجاد کنید و با استفاده از Flexbox فاصله یکسانی بین آن‌ها قرار دهید.

### **تمرین 11: Flex Direction**

یک Container بسازید که عناصر آن به‌صورت عمودی قرار بگیرند.

### **تمرین 12: Layout با Grid**

یک Grid با سه ستون مساوی و سه ردیف ایجاد کنید.

### **تمرین 13: استفاده از Fraction Unit**

یک Layout با سه ستون ایجاد کنید که نسبت عرض آن‌ها به ترتیب 1، 2 و 3 باشد.

### **تمرین 14: Responsive Grid**

با استفاده از `repeat()`, `auto-fit` و `minmax()` یک Grid بسازید که تعداد ستون‌های آن با تغییر عرض Container به‌صورت خودکار تغییر کند.

### **تمرین 15: پروژه ترکیبی**

یک وب‌سایت آموزشی طراحی کنید که دارای بخش‌های زیر باشد:

- Header شامل عنوان سایت
    
- Navigation شامل لینک‌های اصلی
    
- Sidebar شامل دسته‌بندی مطالب
    
- Main شامل چند Article
    
- Footer شامل اطلاعات کپی‌رایت
    

برای طراحی:

- از Semantic HTML استفاده کنید.
    
- برای Layout اصلی از Grid استفاده کنید.
    
- برای Navigation از Flexbox استفاده کنید.
    
- برای فاصله‌گذاری از `gap` استفاده کنید.
    
- با Media Query یک Layout مناسب برای موبایل ایجاد کنید.
    

## **13. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Basic Layout</title>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>

    <main>
        <h2>Main Content</h2>
        <p>Welcome to my website.</p>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>

</html>
```

### **پاسخ تمرین 2**

```
<article>

    <header>
        <h1>Learning HTML</h1>
        <p>Introduction to HTML</p>
    </header>

    <p>
        HTML is the standard markup language
        for creating web pages.
    </p>

    <footer>
        <p>Written by John Doe</p>
    </footer>

</article>
```

### **پاسخ تمرین 3**

```
<nav>
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/services">Services</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>
```

### **پاسخ تمرین 4**

```
<main>

    <section>
        <h2>About Us</h2>
        <p>Information about our company.</p>
    </section>

    <section>
        <h2>Our Services</h2>
        <p>Information about our services.</p>
    </section>

    <section>
        <h2>Contact Us</h2>
        <p>Contact information.</p>
    </section>

</main>
```

### **پاسخ تمرین 5**

```
<main>

    <article>
        <h2>HTML Basics</h2>
        <p>Learn HTML fundamentals.</p>
        <footer>Written by John</footer>
    </article>

    <article>
        <h2>CSS Basics</h2>
        <p>Learn CSS fundamentals.</p>
        <footer>Written by Sarah</footer>
    </article>

    <article>
        <h2>JavaScript Basics</h2>
        <p>Learn JavaScript fundamentals.</p>
        <footer>Written by Alex</footer>
    </article>

</main>
```

### **پاسخ تمرین 6**

```
<main>

    <article>
        <h1>HTML Tutorial</h1>
        <p>Learn the basics of HTML.</p>
    </article>

    <aside>
        <h2>Related Topics</h2>

        <ul>
            <li><a href="/css">CSS</a></li>
            <li><a href="/javascript">JavaScript</a></li>
        </ul>
    </aside>

</main>
```

### **پاسخ تمرین 7**

```
<section>
    <h2>Frequently Asked Questions</h2>

    <details>
        <summary>What is HTML?</summary>
        <p>HTML is a markup language.</p>
    </details>

    <details>
        <summary>What is CSS?</summary>
        <p>CSS is used to style web pages.</p>
    </details>

    <details>
        <summary>What is JavaScript?</summary>
        <p>JavaScript adds interactivity to web pages.</p>
    </details>

</section>
```

### **پاسخ تمرین 8**

```
<style>
    img {
        float: left;
        width: 150px;
        margin-right: 15px;
    }
</style>

<img src="image.jpg" alt="Example image">

<p>
    This text flows around the image.
    The image is positioned on the left side.
</p>
```

### **پاسخ تمرین 9**

```
<style>
    * {
        box-sizing: border-box;
    }

    .sidebar {
        float: left;
        width: 30%;
        background-color: lightgray;
        padding: 20px;
    }

    .content {
        float: left;
        width: 70%;
        background-color: lightblue;
        padding: 20px;
    }

    .clearfix::after {
        content: "";
        display: table;
        clear: both;
    }
</style>

<div class="clearfix">

    <aside class="sidebar">
        <h2>Sidebar</h2>
    </aside>

    <main class="content">
        <h2>Main Content</h2>
    </main>

</div>
```

### **پاسخ تمرین 10**

```
<style>
    .container {
        display: flex;
        gap: 20px;
    }

    .card {
        flex: 1;
        padding: 30px;
        background-color: lightblue;
    }
</style>

<div class="container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
</div>
```

### **پاسخ تمرین 11**

```
<style>
    .container {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }
</style>

<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

### **پاسخ تمرین 12**

```
<style>
    .container {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        grid-template-rows: repeat(3, 100px);
        gap: 10px;
    }
</style>

<div class="container">
    <div>1</div>
    <div>2</div>
    <div>3</div>
    <div>4</div>
    <div>5</div>
    <div>6</div>
    <div>7</div>
    <div>8</div>
    <div>9</div>
</div>
```

### **پاسخ تمرین 13**

```
<style>
    .container {
        display: grid;
        grid-template-columns: 1fr 2fr 3fr;
        gap: 10px;
    }
</style>

<div class="container">
    <div>Column 1</div>
    <div>Column 2</div>
    <div>Column 3</div>
</div>
```

### **پاسخ تمرین 14**

```
<style>
    .container {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 20px;
    }

    .card {
        padding: 30px;
        background-color: lightblue;
    }
</style>

<div class="container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
    <div class="card">Card 4</div>
</div>
```

### **پاسخ تمرین 15**

**فایل** `index.html`**:**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Learning Website</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header class="header">
        <h1>Learning Website</h1>
        <p>Learn Web Development</p>
    </header>

    <nav class="navigation">
        <a href="/">Home</a>
        <a href="/tutorials">Tutorials</a>
        <a href="/projects">Projects</a>
        <a href="/contact">Contact</a>
    </nav>

    <div class="layout">

        <aside class="sidebar">
            <h2>Categories</h2>

            <ul>
                <li><a href="/html">HTML</a></li>
                <li><a href="/css">CSS</a></li>
                <li><a href="/javascript">JavaScript</a></li>
            </ul>
        </aside>

        <main class="content">

            <h2>Latest Tutorials</h2>

            <article>
                <h3>HTML Tutorial</h3>
                <p>Learn HTML from the beginning.</p>
            </article>

            <article>
                <h3>CSS Tutorial</h3>
                <p>Learn how to style web pages.</p>
            </article>

            <article>
                <h3>JavaScript Tutorial</h3>
                <p>Learn how to create interactive websites.</p>
            </article>

        </main>

    </div>

    <footer class="footer">
        <p>Copyright 2026 - Learning Website</p>
    </footer>

</body>

</html>
```

**فایل** `style.css`**:**

```
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
}

.header {
    padding: 25px;
    text-align: center;
    background-color: #333;
    color: white;
}

.navigation {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    padding: 15px;
    background-color: #444;
}

.navigation a {
    color: white;
    text-decoration: none;
}

.layout {
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 20px;
    padding: 20px;
}

.sidebar {
    padding: 20px;
    background-color: #eee;
}

.content {
    padding: 20px;
}

article {
    padding: 20px;
    margin-bottom: 15px;
    background-color: #f2f2f2;
}

.footer {
    padding: 20px;
    text-align: center;
    background-color: #333;
    color: white;
}

@media (max-width: 600px) {
    .layout {
        grid-template-columns: 1fr;
    }

    .navigation {
        flex-direction: column;
    }
}
```

## **14. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. HTML Layout چیست و چرا اهمیت دارد؟
    
2. تفاوت Structure و Layout چیست؟
    
3. چرا استفاده از Semantic HTML اهمیت دارد؟
    
4. تفاوت Semantic Elements و Non-Semantic Elements چیست؟
    
5. عنصر `<header>` چه کاربردی دارد؟
    
6. آیا می‌توان در یک صفحه چند عنصر `<header>` داشت؟
    
7. عنصر `<nav>` چه وظیفه‌ای دارد؟
    
8. آیا تمام لینک‌های صفحه باید داخل `<nav>` قرار بگیرند؟
    
9. عنصر `<main>` چه کاربردی دارد؟
    
10. چرا معمولاً فقط یک عنصر `<main>` در هر صفحه استفاده می‌شود؟
    
11. تفاوت `<section>` و `<article>` چیست؟
    
12. چه زمانی باید از `<div>` به‌جای `<section>` استفاده کنیم؟
    
13. عنصر `<aside>` چه کاربردی دارد؟
    
14. تفاوت `<aside>` و Sidebar چیست؟
    
15. عنصر `<footer>` چه کاربردی دارد؟
    
16. عناصر `<details>` و `<summary>` چگونه کار می‌کنند؟
    
17. CSS Framework چیست و چه مزایایی دارد؟
    
18. ویژگی `float` چه کاربردی دارد؟
    
19. تفاوت `float` و `clear` چیست؟
    
20. Clearfix چیست و چرا استفاده می‌شود؟
    
21. Flexbox چیست و چه نوع Layoutی ایجاد می‌کند؟
    
22. تفاوت `justify-content` و `align-items` چیست؟
    
23. ویژگی `flex-direction` چه کاربردی دارد؟
    
24. ویژگی `flex-wrap` چه کاری انجام می‌دهد؟
    
25. Grid چیست و چه تفاوتی با Flexbox دارد؟
    
26. واحد `fr` در CSS Grid چه مفهومی دارد؟
    
27. کاربرد `grid-template-columns` چیست؟
    
28. تفاوت `auto-fit` و `auto-fill` چیست؟
    
29. تابع `minmax()` چه کاربردی دارد؟
    
30. چگونه می‌توان با Grid یک Layout چندستونه Responsive ایجاد کرد؟
    

## **15. جمع‌بندی (Summary)**

در این فصل با مفهوم HTML Layout و روش‌های مختلف ساخت چیدمان صفحات وب آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- Layout به تقسیم‌بندی و چیدمان قسمت‌های مختلف صفحه گفته می‌شود.
    
- عناصر Semantic مانند Header، Nav، Main، Section، Article، Aside و Footer ساختار معنایی صفحه را مشخص می‌کنند.
    
- Details و Summary برای نمایش محتوای قابل باز و بسته شدن کاربرد دارند.
    
- CSS Frameworkها فرایند ساخت Layout را سریع‌تر می‌کنند.
    
- Float برای قرار دادن عناصر، به‌خصوص تصاویر، در کنار متن کاربرد دارد.
    
- Flexbox برای ساخت Layoutهای یک‌بعدی مناسب است.
    
- Grid برای ساخت Layoutهای دوبعدی و پیچیده کاربرد دارد.
    
- استفاده هم‌زمان از Flexbox و Grid در پروژه‌های واقعی بسیار رایج است.
    
- HTML ساختار و CSS نحوه نمایش محتوا را کنترل می‌کند.
    
- Semantic HTML به بهبود ساختار، دسترس‌پذیری و درک محتوای صفحه کمک می‌کند.
    

**یک ساختار مناسب برای شروع طراحی Layout صفحات وب:**

```
<body>

    <header>
        <h1>Website Title</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>

    <main>

        <section>
            <h2>Main Section</h2>

            <article>
                <h3>Article Title</h3>
                <p>Article content.</p>
            </article>
        </section>

        <aside>
            <h2>Related Content</h2>
        </aside>

    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
```

این ساختار یک نقطه شروع مناسب برای بسیاری از صفحات وب است و می‌توان با استفاده از CSS Flexbox، Grid و Media Queries آن را به Layoutهای حرفه‌ای و Responsive تبدیل کرد.

---