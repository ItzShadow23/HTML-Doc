# **فصل 54 - HTML Semantic Elements**

## **1. مقدمه**

در HTML می‌توانیم با استفاده از تگ‌های مختلف، ساختار یک صفحه وب را ایجاد کنیم. اما همه تگ‌ها از نظر معنایی یکسان نیستند.

برخی از تگ‌ها فقط برای گروه‌بندی و سازمان‌دهی عناصر استفاده می‌شوند، در حالی که برخی دیگر معنای مشخصی دارند و به مرورگر، توسعه‌دهنده و ابزارهای کمکی می‌گویند محتوای داخل آن‌ها چه نقشی دارد.

به این نوع تگ‌ها **Semantic Elements** یا عناصر معنایی گفته می‌شود.

برای مثال:

- `<div>` یک بخش عمومی ایجاد می‌کند، اما مشخص نمی‌کند آن بخش چه کاربردی دارد.
    
- `<header>` مشخص می‌کند که محتوا مربوط به بخش معرفی یا سربرگ است.
    
- `<nav>` مشخص می‌کند که محتوا شامل لینک‌های اصلی پیمایش است.
    
- `<article>` مشخص می‌کند که محتوا یک مطلب مستقل است.
    

استفاده صحیح از عناصر معنایی باعث می‌شود ساختار صفحات وب خواناتر، قابل فهم‌تر و دسترس‌پذیرتر باشد.

## **2. Semantic Elements چیست؟**

**Semantic Element** عنصری است که معنای مشخصی از محتوای خود را منتقل می‌کند.

به عبارت دیگر، نام تگ به ما می‌گوید که محتوای داخل آن چه نقشی در صفحه دارد.

### **2.1. Semantic در برابر Non-Semantic**

عناصر HTML را از نظر معنایی می‌توان به دو گروه تقسیم کرد:

**Non-Semantic Elements**

این عناصر به‌تنهایی معنای مشخصی درباره محتوای داخلی خود ارائه نمی‌دهند.

نمونه‌ها:

- `<div>`
    
- `<span>`
    

**Semantic Elements**

این عناصر نقش و مفهوم مشخصی دارند.

نمونه‌ها:

- `<header>`
    
- `<nav>`
    
- `<main>`
    
- `<section>`
    
- `<article>`
    
- `<aside>`
    
- `<footer>`
    
- `<figure>`
    

مثال:

```
<!-- Non-Semantic -->
<div class="header">
    <h1>My Website</h1>
</div>

<!-- Semantic -->
<header>
    <h1>My Website</h1>
</header>
```

هر دو کد می‌توانند ظاهری مشابه داشته باشند، اما کد دوم معنای مشخص‌تری دارد.

نکته مهم: Semantic بودن یک عنصر به معنای داشتن ظاهر خاص نیست. ظاهر عناصر با CSS قابل تغییر است و معنای آن‌ها مستقل از ظاهرشان باقی می‌ماند.

## **3. مهم‌ترین Semantic Elements در HTML**

در HTML عناصر معنایی متعددی وجود دارند. مهم‌ترین آن‌ها عبارت‌اند از:

|Element|کاربرد|
|---|---|
|`<header>`|سربرگ صفحه یا یک بخش|
|`<nav>`|بخش لینک‌های پیمایش|
|`<main>`|محتوای اصلی صفحه|
|`<section>`|گروه‌بندی موضوعی محتوا|
|`<article>`|محتوای مستقل و قابل انتشار|
|`<aside>`|محتوای جانبی و مرتبط|
|`<footer>`|پابرگ صفحه یا یک بخش|
|`<figure>`|محتوای مستقل مانند تصویر یا نمودار|
|`<figcaption>`|توضیح یا عنوان Figure|
|`<details>`|نمایش اطلاعات تکمیلی باز و بسته‌شونده|
|`<summary>`|عنوان قابل کلیک برای Details|
|`<mark>`|برجسته‌کردن بخشی از متن|
|`<time>`|مشخص‌کردن تاریخ یا زمان|

در ادامه هر کدام را بررسی می‌کنیم.

## **4. عنصر** `<header>`

عنصر `<header>` برای مشخص‌کردن بخش معرفی یا سربرگ یک صفحه یا یک بخش از محتوا استفاده می‌شود.

معمولاً می‌توان اطلاعات زیر را در آن قرار داد:

- نام وب‌سایت یا شرکت
    
- لوگو
    
- عنوان اصلی
    
- توضیحات ابتدایی
    
- فرم جستجو
    
- لینک‌های پیمایش
    

### **4.1. Header صفحه اصلی**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>
</head>
<body>

    <header>
        <h1>My Website</h1>
        <p>Welcome to my website</p>
    </header>

</body>
</html>
```

### **4.2. Header در داخل Article**

عنصر `<header>` فقط برای سربرگ کل صفحه نیست. می‌توانیم برای یک مقاله یا بخش مستقل نیز از آن استفاده کنیم.

```
<article>

    <header>
        <h2>Introduction to HTML</h2>
        <p>Published by John Doe</p>
    </header>

    <p>
        HTML is the standard markup language
        for creating web pages.
    </p>

</article>
```

در این مثال، `<header>` اطلاعات ابتدایی مقاله را مشخص می‌کند.

### **4.3. نکات مهم Header**

- در یک صفحه می‌توان چندین عنصر `<header>` داشت.
    
- هر Article یا Section می‌تواند Header مخصوص خودش را داشته باشد.
    
- قرار دادن `<header>` داخل یک `<header>` دیگر مجاز نیست.
    
- `<header>` نباید داخل `<footer>` یا `<address>` قرار بگیرد.
    

## **5. عنصر** `<nav>`

عنصر `<nav>` برای مشخص‌کردن بخش‌هایی استفاده می‌شود که لینک‌های اصلی پیمایش (Navigation Links) را در خود دارند.

این لینک‌ها معمولاً کاربران را به صفحات یا بخش‌های مهم وب‌سایت هدایت می‌کنند.

موارد استفاده:

- منوی اصلی وب‌سایت
    
- منوی کناری
    
- فهرست مطالب
    
- لینک‌های پیمایش یک بخش
    

### **5.1. مثال ساده**

```
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
</nav>
```

### **5.2. Navigation با لیست**

برای سازمان‌دهی بهتر لینک‌ها می‌توانیم از لیست استفاده کنیم.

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

### **5.3. استایل‌دهی Navigation با CSS**

```
<style>
    nav {
        background-color: #222;
        padding: 15px;
    }

    nav ul {
        list-style: none;
        display: flex;
        gap: 20px;
        margin: 0;
        padding: 0;
    }

    nav a {
        color: white;
        text-decoration: none;
    }

    nav a:hover {
        color: orange;
    }
</style>
```

### **5.4. نکات مهم Nav**

- همه لینک‌های صفحه نباید داخل `<nav>` قرار بگیرند.
    
- فقط بخش‌های مهم پیمایش باید با `<nav>` مشخص شوند.
    
- برای لینک‌های پراکنده در متن معمولاً نیازی به `<nav>` نیست.
    
- Screen Readerها می‌توانند بخش‌های Navigation را شناسایی کنند و امکان پیمایش سریع‌تری در اختیار کاربران قرار دهند.
    
- اگر چند Navigation در صفحه وجود داشته باشد، می‌توان با `aria-label` نقش هر کدام را مشخص کرد.
    

مثال:

```
<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<nav aria-label="Footer navigation">
    <a href="/privacy">Privacy</a>
    <a href="/terms">Terms</a>
</nav>
```

## **6. عنصر** `<main>`

عنصر `<main>` محتوای اصلی و منحصربه‌فرد صفحه را مشخص می‌کند.

محتوای داخل آن باید موضوع اصلی صفحه را تشکیل دهد؛ یعنی بخشی که کاربر برای مشاهده آن وارد صفحه شده است.

مثال:

```
<header>
    <h1>Learning Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/courses">Courses</a>
</nav>

<main>
    <h2>HTML Course</h2>

    <p>
        Learn HTML from beginner to advanced level.
    </p>

    <section>
        <h3>Introduction</h3>
        <p>Learn the basics of HTML.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

### **6.1. نکات مهم Main**

- معمولاً در هر صفحه فقط یک عنصر `<main>` وجود دارد.
    
- محتوای تکراری بین صفحات مانند Header، Navigation و Footer معمولاً داخل Main قرار نمی‌گیرد.
    
- `<main>` نباید داخل عناصر `<article>`, `<aside>`, `<header>`, `<footer>` یا `<nav>` قرار بگیرد.
    
- برای Screen Readerها یک Landmark مهم ایجاد می‌کند.
    

**Landmark** به بخش مهمی از صفحه گفته می‌شود که ابزارهای کمکی می‌توانند آن را شناسایی کنند و کاربران با سرعت بیشتری به آن دسترسی پیدا کنند.

## **7. عنصر** `<section>`

عنصر `<section>` برای گروه‌بندی محتوایی استفاده می‌شود که از نظر موضوعی به یکدیگر مرتبط هستند.

هر Section معمولاً شامل یک عنوان است و یک موضوع مشخص را توضیح می‌دهد.

موارد استفاده:

- فصل‌های یک مقاله
    
- بخش معرفی
    
- بخش اخبار
    
- اطلاعات تماس
    
- بخش ویژگی‌های یک محصول
    
- بخش‌های مختلف یک صفحه
    

### **7.1. مثال ساده**

```
<section>
    <h2>About HTML</h2>

    <p>
        HTML stands for HyperText Markup Language.
    </p>
</section>

<section>
    <h2>About CSS</h2>

    <p>
        CSS is used to style HTML documents.
    </p>
</section>
```

در این مثال، دو موضوع مستقل از یکدیگر در دو Section قرار گرفته‌اند.

### **7.2. Section با چند زیرمجموعه**

```
<section>
    <h2>Frontend Development</h2>

    <section>
        <h3>HTML</h3>
        <p>HTML defines the structure of web pages.</p>
    </section>

    <section>
        <h3>CSS</h3>
        <p>CSS controls the appearance of web pages.</p>
    </section>

    <section>
        <h3>JavaScript</h3>
        <p>JavaScript adds interactivity to web pages.</p>
    </section>
</section>
```

### **7.3. چه زمانی از Section استفاده کنیم؟**

زمانی از `<section>` استفاده کنید که محتوای شما یک بخش موضوعی مشخص داشته باشد.

اگر صرفاً به یک Container برای استایل‌دهی یا گروه‌بندی نیاز دارید و محتوا موضوع مشخصی ندارد، استفاده از `<div>` مناسب‌تر است.

مثال:

```
<div class="container">
    <section>
        <h2>Our Services</h2>
        <p>We provide web development services.</p>
    </section>
</div>
```

## **8. عنصر** `<article>`

عنصر `<article>` برای محتوای مستقل و خودکفا (Independent and Self-contained Content) استفاده می‌شود.

محتوای یک Article باید به‌گونه‌ای باشد که بتوان آن را جدا از سایر بخش‌های وب‌سایت نیز درک و منتشر کرد.

موارد استفاده:

- مقاله‌های وبلاگ
    
- پست‌های انجمن
    
- نظرات کاربران
    
- اخبار
    
- کارت‌های محصول
    
- محتوای مستقل آموزشی
    

### **8.1. مثال ساده**

```
<article>
    <h2>What is HTML?</h2>

    <p>
        HTML is the standard markup language
        for creating web pages.
    </p>
</article>
```

### **8.2. چند Article در یک صفحه**

```
<section>
    <h2>Popular Browsers</h2>

    <article>
        <h3>Google Chrome</h3>
        <p>A web browser developed by Google.</p>
    </article>

    <article>
        <h3>Mozilla Firefox</h3>
        <p>A web browser developed by Mozilla.</p>
    </article>

    <article>
        <h3>Microsoft Edge</h3>
        <p>A web browser developed by Microsoft.</p>
    </article>

</section>
```

در این مثال، Section یک موضوع کلی را مشخص می‌کند و هر Article یک محتوای مستقل درباره آن موضوع است.

### **8.3. Article همراه با Header و Footer**

```
<article>

    <header>
        <h2>Learning CSS Grid</h2>
        <p>Author: John Doe</p>
        <p>Category: CSS</p>
    </header>

    <section>
        <h3>Introduction</h3>

        <p>
            CSS Grid is a two-dimensional layout system.
        </p>
    </section>

    <section>
        <h3>Advantages</h3>

        <p>
            CSS Grid makes complex layouts easier.
        </p>
    </section>

    <footer>
        <p>Published on December 24, 2026</p>
    </footer>

</article>
```

## **9. تفاوت Section و Article**

یکی از نکات مهم Semantic HTML، تشخیص تفاوت بین `<section>` و `<article>` است.

|ویژگی|`<section>`|`<article>`|
|---|---|---|
|کاربرد|گروه‌بندی موضوعی|محتوای مستقل|
|استقلال محتوا|لزوماً مستقل نیست|باید مستقل و خودکفا باشد|
|کاربرد رایج|بخش‌های یک صفحه|مقاله، خبر و پست|
|عنوان|معمولاً دارای عنوان|معمولاً دارای عنوان|

برای درک بهتر:

فرض کنید یک وب‌سایت آموزشی دارید.

- کل بخش آموزش HTML می‌تواند یک `<section>` باشد.
    
- مقاله‌ای درباره HTML Attributes می‌تواند یک `<article>` باشد.
    
- بخش‌های مختلف همان مقاله می‌توانند با `<section>` مشخص شوند.
    

### **9.1. قرارگیری Article داخل Section**

```
<section>
    <h2>Programming Articles</h2>

    <article>
        <h3>Introduction to Python</h3>
        <p>Python is a programming language.</p>
    </article>

    <article>
        <h3>Introduction to JavaScript</h3>
        <p>JavaScript is used in web development.</p>
    </article>
</section>
```

### **9.2. قرارگیری Section داخل Article**

```
<article>
    <h2>Complete HTML Guide</h2>

    <section>
        <h3>Introduction</h3>
        <p>Learn what HTML is.</p>
    </section>

    <section>
        <h3>HTML Elements</h3>
        <p>Learn about HTML elements.</p>
    </section>

    <section>
        <h3>HTML Attributes</h3>
        <p>Learn about HTML attributes.</p>
    </section>
</article>
```

هر دو روش معتبر هستند. انتخاب ساختار مناسب به ارتباط معنایی محتوا بستگی دارد.

## **10. عنصر** `<aside>`

عنصر `<aside>` برای مشخص‌کردن محتوای جانبی استفاده می‌شود.

محتوای Aside معمولاً ارتباط غیرمستقیم با محتوای اصلی دارد، اما برای درک بهتر موضوع می‌تواند مفید باشد.

موارد استفاده:

- Sidebar
    
- اطلاعات تکمیلی
    
- مطالب مرتبط
    
- تبلیغات
    
- معرفی نویسنده
    
- نقل‌قول جانبی
    

### **10.1. مثال ساده**

```
<article>
    <h2>HTML Tutorial</h2>

    <p>
        HTML is used to structure web pages.
    </p>
</article>

<aside>
    <h3>Related Topics</h3>

    <ul>
        <li>CSS Tutorial</li>
        <li>JavaScript Tutorial</li>
    </ul>
</aside>
```

### **10.2. Aside داخل Article**

گاهی اطلاعات جانبی مستقیماً به یک مقاله مربوط هستند.

```
<article>
    <h2>What is CSS?</h2>

    <p>
        CSS stands for Cascading Style Sheets.
    </p>

    <aside>
        <h3>Did You Know?</h3>

        <p>
            CSS can also be used to create animations.
        </p>
    </aside>
</article>
```

### **10.3. استایل‌دهی Aside**

```
<style>
    aside {
        width: 30%;
        padding: 15px;
        margin: 15px;
        background-color: #f0f0f0;
        border-left: 4px solid #333;
    }
</style>
```

نکته: عنصر `<aside>` به‌خودی‌خود Sidebar ایجاد نمی‌کند. این عنصر فقط معنای محتوای جانبی را مشخص می‌کند. نحوه قرارگیری آن در صفحه با CSS تعیین می‌شود.

## **11. عنصر** `<footer>`

عنصر `<footer>` برای مشخص‌کردن پابرگ (Footer) یک صفحه یا یک بخش از محتوا استفاده می‌شود.

معمولاً اطلاعات زیر در Footer قرار می‌گیرند:

- اطلاعات نویسنده
    
- اطلاعات Copyright
    
- اطلاعات تماس
    
- لینک اسناد مرتبط
    
- لینک‌های قوانین و حریم خصوصی
    
- لینک‌های شبکه‌های اجتماعی
    

### **11.1. Footer صفحه**

```
<footer>
    <p>Copyright © 2026 My Website</p>

    <a href="/privacy">Privacy Policy</a>
    <a href="/terms">Terms of Service</a>
</footer>
```

### **11.2. Footer داخل Article**

```
<article>
    <h2>Introduction to HTML</h2>

    <p>
        HTML is the foundation of web development.
    </p>

    <footer>
        <p>Written by John Doe</p>
        <p>Published on December 24, 2026</p>
    </footer>
</article>
```

### **11.3. نکات مهم Footer**

- می‌توان چندین Footer در یک صفحه داشت.
    
- Footer می‌تواند متعلق به کل صفحه یا یک Article و Section باشد.
    
- Footer لزوماً نباید در انتهای HTML document قرار بگیرد.
    
- Footer نباید داخل Header یا Footer دیگری قرار بگیرد.
    

## **12. عناصر** `<figure>` **و** `<figcaption>`

این دو عنصر برای نمایش محتوای مستقل همراه با توضیح یا عنوان آن استفاده می‌شوند.

### **12.1. عنصر Figure**

عنصر `<figure>` برای محتوای مستقلی مانند موارد زیر استفاده می‌شود:

- تصویر
    
- نمودار
    
- دیاگرام
    
- قطعه کد
    
- تصویرسازی
    
- نمونه‌های آموزشی
    

### **12.2. عنصر Figcaption**

عنصر `<figcaption>` برای مشخص‌کردن عنوان یا توضیح یک Figure استفاده می‌شود.

این عنصر می‌تواند اولین یا آخرین فرزند مستقیم Figure باشد.

### **12.3. مثال با تصویر**

```
<figure>
    <img
        src="images/mountain.jpg"
        alt="A mountain landscape"
    >

    <figcaption>
        Fig 1. Mountain landscape
    </figcaption>
</figure>
```

در این مثال:

- `<figure>` محتوای مستقل را مشخص می‌کند.
    
- `<img>` تصویر را نمایش می‌دهد.
    
- `<figcaption>` توضیح تصویر را ارائه می‌دهد.
    

### **12.4. مثال با نمودار**

```
<figure>
    <h3>Monthly Sales</h3>

    <p>January: 100</p>
    <p>February: 150</p>
    <p>March: 200</p>

    <figcaption>
        Monthly sales statistics for 2026
    </figcaption>
</figure>
```

### **12.5. مثال با کد**

```
<figure>
    <pre><code>
function greet() {
    console.log("Hello World");
}
    </code></pre>

    <figcaption>
        Example of a JavaScript function
    </figcaption>
</figure>
```

نکته: هر تصویر الزاماً به Figure نیاز ندارد. اگر تصویر صرفاً بخشی از محتوای عادی صفحه باشد، استفاده مستقیم از `<img>` نیز کاملاً مناسب است.

## **13. عناصر** `<details>` **و** `<summary>`

این دو عنصر برای نمایش اطلاعات تکمیلی به شکل باز و بسته‌شونده استفاده می‌شوند.

### **13.1. عنصر Details**

عنصر `<details>` یک بخش ایجاد می‌کند که کاربر می‌تواند محتوای آن را نمایش دهد یا مخفی کند.

### **13.2. عنصر Summary**

عنصر `<summary>` عنوان قابل مشاهده و قابل کلیک برای بخش Details را مشخص می‌کند.

### **13.3. مثال ساده**

```
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML stands for HyperText Markup Language.
    </p>
</details>
```

در این مثال، کاربر با کلیک روی عنوان می‌تواند محتوای اضافی را باز یا بسته کند.

### **13.4. استفاده از Open**

ویژگی `open` باعث می‌شود Details در ابتدا باز باشد.

```
<details open>
    <summary>HTML Information</summary>

    <p>
        HTML is the standard markup language for web pages.
    </p>
</details>
```

### **13.5. چند Details در یک صفحه**

```
<h2>Frequently Asked Questions</h2>

<details>
    <summary>What is HTML?</summary>
    <p>HTML defines the structure of web pages.</p>
</details>

<details>
    <summary>What is CSS?</summary>
    <p>CSS defines the presentation of web pages.</p>
</details>

<details>
    <summary>What is JavaScript?</summary>
    <p>JavaScript adds interactivity to web pages.</p>
</details>
```

### **13.6. استفاده از Name برای گروه‌بندی Details**

می‌توان با استفاده از ویژگی `name` چند عنصر Details را در یک گروه قرار داد تا در حالت عادی فقط یکی از آن‌ها باز باشد.

```
<details name="faq">
    <summary>What is HTML?</summary>
    <p>HTML is a markup language.</p>
</details>

<details name="faq">
    <summary>What is CSS?</summary>
    <p>CSS is a style sheet language.</p>
</details>

<details name="faq">
    <summary>What is JavaScript?</summary>
    <p>JavaScript is a programming language.</p>
</details>
```

این قابلیت برای ساخت Accordionهای ساده و بدون JavaScript کاربرد دارد.

## **14. عنصر** `<mark>`

عنصر `<mark>` برای برجسته‌کردن یا علامت‌گذاری بخشی از متن استفاده می‌شود.

مرورگرها معمولاً متن داخل این عنصر را با پس‌زمینه زرد نمایش می‌دهند.

### **14.1. مثال ساده**

```
<p>
    HTML is the <mark>standard markup language</mark>
    for creating web pages.
</p>
```

### **14.2. استفاده در نتایج جستجو**

```
<p>
    Search results for:
    <mark>Semantic HTML</mark>
</p>
```

### **14.3. تغییر ظاهر Mark با CSS**

```
<style>
    mark {
        background-color: lightblue;
        color: black;
        padding: 2px 5px;
        border-radius: 3px;
    }
</style>
```

نکته: `<mark>` برای مشخص‌کردن متن مرتبط یا برجسته در یک زمینه خاص استفاده می‌شود. برای تأکید معنایی و اهمیت متن، معمولاً `<strong>` یا `<em>` انتخاب مناسب‌تری است.

## **15. عنصر** `<time>`

عنصر `<time>` برای مشخص‌کردن تاریخ یا زمان استفاده می‌شود.

این عنصر به مرورگرها و ابزارهای پردازش اطلاعات کمک می‌کند تا محتوای مربوط به زمان را بهتر تشخیص دهند.

### **15.1. مثال ساده**

```
<p>
    The meeting is at
    <time>10:00</time>.
</p>
```

### **15.2. استفاده از Datetime**

ویژگی `datetime` مقدار استاندارد و قابل پردازش تاریخ یا زمان را مشخص می‌کند.

```
<p>
    Published on
    <time datetime="2026-12-24">
        December 24, 2026
    </time>
</p>
```

در این مثال:

- مقدار `datetime` برای ماشین‌ها و ابزارهای پردازش اطلاعات است.
    
- متن داخل Time برای نمایش به کاربر است.
    

### **15.3. نمایش تاریخ و زمان**

```
<p>
    Event starts at
    <time datetime="2026-12-24T18:30">
        6:30 PM
    </time>
</p>
```

### **15.4. نمایش تاریخ با منطقه زمانی**

```
<time datetime="2026-12-24T18:30+03:30">
    December 24, 2026 - 6:30 PM
</time>
```

### **15.5. قالب‌های قابل استفاده در Datetime**

نمونه‌های رایج:

|نوع|نمونه|
|---|---|
|تاریخ|`2026-12-24`|
|زمان|`18:30`|
|تاریخ و زمان|`2026-12-24T18:30`|
|تاریخ و زمان با منطقه زمانی|`2026-12-24T18:30+03:30`|
|ماه|`2026-12`|
|هفته|`2026-W52`|
|مدت زمان|`PT2H30M`|

نکته: ویژگی `datetime` برای ارائه مقدار قابل پردازش است و خود مرورگر لزوماً متن قابل مشاهده را به شکل خودکار به فرمت محلی کاربر تبدیل نمی‌کند.

## **16. ترکیب Semantic Elements در یک صفحه کامل**

حالا که با عناصر معنایی آشنا شدیم، می‌توانیم از آن‌ها برای ساخت ساختار یک وب‌سایت واقعی استفاده کنیم.

### **16.1. ساختار کلی صفحه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Semantic HTML Website</title>
</head>

<body>

    <header>
        <h1>My Website</h1>

        <p>Learn Web Development</p>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/courses">Courses</a>
        <a href="/blog">Blog</a>
        <a href="/contact">Contact</a>
    </nav>

    <main>

        <section>
            <h2>Welcome</h2>

            <p>
                Welcome to our web development website.
            </p>
        </section>

        <section>
            <h2>Latest Articles</h2>

            <article>
                <header>
                    <h3>Introduction to HTML</h3>

                    <p>
                        Published on
                        <time datetime="2026-12-24">
                            December 24, 2026
                        </time>
                    </p>
                </header>

                <p>
                    Learn the basics of HTML.
                </p>

                <footer>
                    <p>Author: John Doe</p>
                </footer>
            </article>

            <article>
                <header>
                    <h3>Introduction to CSS</h3>
                </header>

                <p>
                    Learn how to style web pages.
                </p>
            </article>

        </section>

        <aside>
            <h2>Related Courses</h2>

            <ul>
                <li>JavaScript</li>
                <li>React</li>
                <li>Node.js</li>
            </ul>
        </aside>

    </main>

    <footer>
        <p>Copyright © 2026 My Website</p>
    </footer>

</body>
</html>
```

### **16.2. ساختار درختی صفحه**

ساختار معنایی کد بالا را می‌توان به شکل زیر نمایش داد:

```
body
│
├── header
│   ├── h1
│   └── p
│
├── nav
│   └── a
│
├── main
│   │
│   ├── section
│   │   ├── h2
│   │   └── p
│   │
│   ├── section
│   │   ├── h2
│   │   ├── article
│   │   │   ├── header
│   │   │   ├── p
│   │   │   └── footer
│   │   │
│   │   └── article
│   │
│   └── aside
│
└── footer
```

این ساختار نشان می‌دهد که عناصر Semantic چگونه می‌توانند در کنار یکدیگر قرار بگیرند.

## **17. تفاوت Semantic HTML و CSS Layout**

یکی از اشتباهات رایج این است که تصور کنیم عناصر Semantic وظیفه چیدمان صفحه را بر عهده دارند.

در واقع، HTML و CSS وظایف متفاوتی دارند.

**HTML Semantic**

- مشخص‌کردن مفهوم و نقش محتوا
    
- سازمان‌دهی معنایی صفحه
    
- کمک به ابزارهای کمکی
    
- ایجاد ساختار قابل فهم
    

**CSS Layout**

- تعیین محل قرارگیری عناصر
    
- مشخص‌کردن عرض و ارتفاع
    
- ایجاد ستون‌ها و ردیف‌ها
    
- تنظیم فاصله‌ها
    
- طراحی Responsive
    

مثال:

```
<header class="site-header">
    <h1>My Website</h1>
</header>

<main class="layout">
    <section class="content">
        <h2>Main Content</h2>
    </section>

    <aside class="sidebar">
        <h2>Sidebar</h2>
    </aside>
</main>
```

```
.site-header {
    background-color: #222;
    color: white;
    padding: 20px;
}

.layout {
    display: grid;
    grid-template-columns: 3fr 1fr;
    gap: 20px;
    padding: 20px;
}

.content,
.sidebar {
    padding: 20px;
    background-color: #f2f2f2;
}
```

در این مثال:

- HTML نقش هر بخش را مشخص می‌کند.
    
- CSS نحوه نمایش و چیدمان آن‌ها را تعیین می‌کند.
    

## **18. Semantic HTML و Accessibility**

یکی از مهم‌ترین دلایل استفاده از Semantic HTML، افزایش دسترس‌پذیری (Accessibility) است.

دسترس‌پذیری یعنی طراحی وب‌سایت به شکلی که افراد با توانایی‌ها و شرایط مختلف بتوانند از آن استفاده کنند.

برای مثال، برخی کاربران از Screen Reader استفاده می‌کنند.

**Screen Reader** نرم‌افزاری است که محتوای صفحه را برای کاربر می‌خواند و به او کمک می‌کند در ساختار صفحه حرکت کند.

### **18.1. نقش عناصر معنایی**

عناصر معنایی به Screen Reader کمک می‌کنند بخش‌های مختلف صفحه را تشخیص دهد.

برای مثال:

- `<header>` بخش معرفی را مشخص می‌کند.
    
- `<nav>` بخش پیمایش را مشخص می‌کند.
    
- `<main>` محتوای اصلی را مشخص می‌کند.
    
- `<footer>` اطلاعات پایانی را مشخص می‌کند.
    

### **18.2. استفاده از Div در برابر Semantic HTML**

ساختار غیرمعنایی:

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

<div class="footer">
    <p>Copyright 2026</p>
</div>
```

ساختار معنایی:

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

<footer>
    <p>Copyright 2026</p>
</footer>
```

ساختار دوم نقش هر بخش را واضح‌تر مشخص می‌کند.

## **19. Semantic HTML و SEO**

یکی دیگر از مزایای Semantic HTML، کمک به بهینه‌سازی موتورهای جستجو (SEO) است.

موتورهای جستجو برای درک بهتر محتوای صفحات از ساختار HTML استفاده می‌کنند.

استفاده صحیح از عناصر معنایی می‌تواند به آن‌ها کمک کند موضوعات و بخش‌های مختلف صفحه را بهتر تشخیص دهند.

نکات مهم:

- برای محتوای اصلی از `<main>` استفاده کنید.
    
- برای مقاله‌ها از `<article>` استفاده کنید.
    
- محتوای مرتبط را در `<section>` قرار دهید.
    
- از Headingها به شکل منطقی استفاده کنید.
    
- محتوای جانبی را با `<aside>` مشخص کنید.
    
- برای تصاویر دارای توضیح، از `<figure>` و `<figcaption>` استفاده کنید.
    

نکته مهم: استفاده از Semantic HTML به‌تنهایی رتبه بهتر در موتورهای جستجو را تضمین نمی‌کند. کیفیت محتوا، سرعت صفحه، تجربه کاربری، لینک‌ها و عوامل دیگر نیز در SEO تأثیرگذار هستند.

## **20. عناصر Semantic در برابر Div و Span**

دو عنصر `<div>` و `<span>` از عناصر عمومی HTML هستند.

|ویژگی|`<div>`|`<span>`|Semantic Elements|
|---|---|---|---|
|معنای مشخص|خیر|خیر|بله|
|کاربرد عمومی|بله|بله|نقش مشخص|
|نوع نمایش پیش‌فرض|Block|Inline|وابسته به عنصر|
|مناسب برای گروه‌بندی|بله|بله|در موارد معنایی|
|کمک به ساختار معنایی|خیر|خیر|بله|

### **20.1. چه زمانی از Div استفاده کنیم؟**

زمانی که به یک Container عمومی نیاز داریم و محتوای آن نقش معنایی مشخصی ندارد.

```
<div class="card">
    <h2>Product Name</h2>
    <p>Product description</p>
</div>
```

در این مثال، Div برای گروه‌بندی عناصر و استایل‌دهی استفاده شده است.

### **20.2. چه زمانی از Span استفاده کنیم؟**

زمانی که بخواهیم بخشی از متن یا عناصر Inline را گروه‌بندی کنیم.

```
<p>
    My favorite color is
    <span class="highlight">blue</span>.
</p>
```

### **20.3. قانون انتخاب**

برای انتخاب عنصر مناسب این سؤال را مطرح کنید:

«آیا این بخش از صفحه یک نقش معنایی مشخص دارد؟»

- اگر بله، از عنصر Semantic مناسب استفاده کنید.
    
- اگر خیر، استفاده از `<div>` یا `<span>` می‌تواند مناسب باشد.
    

## **21. نکات پیشرفته و تکمیلی**

### **21.1. Semantic بودن فقط به نام تگ محدود نیست**

عناصر دیگری مانند `<img>` و `<table>` نیز معنای مشخصی دارند.

مثلاً:

```
<img src="logo.png" alt="Company Logo">
```

عنصر Image مشخص می‌کند که محتوای آن یک تصویر است.

```
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>John</td>
        <td>25</td>
    </tr>
</table>
```

عنصر Table مشخص می‌کند که محتوا ساختار جدولی دارد.

بنابراین Semantic Elements فقط محدود به عناصر مربوط به Layout نیستند.

### **21.2. استفاده صحیح از Headingها**

عناصر Heading مانند `<h1>` تا `<h6>` نیز در ساختار معنایی صفحه نقش دارند.

```
<main>
    <h1>Web Development</h1>

    <section>
        <h2>HTML</h2>

        <article>
            <h3>HTML Elements</h3>
            <p>Learn about HTML elements.</p>
        </article>
    </section>

    <section>
        <h2>CSS</h2>

        <article>
            <h3>CSS Selectors</h3>
            <p>Learn about CSS selectors.</p>
        </article>
    </section>
</main>
```

Headingها باید ساختار منطقی محتوا را نشان دهند، نه صرفاً اندازه متن را.

### **21.3. تفاوت HTML5 و Semantic Elements**

در HTML5 عناصر معنایی جدیدی برای ساختاربندی بهتر صفحات معرفی شدند.

از جمله:

- `<header>`
    
- `<footer>`
    
- `<nav>`
    
- `<main>`
    
- `<article>`
    
- `<section>`
    
- `<aside>`
    

این عناصر به توسعه‌دهندگان کمک کردند به جای استفاده بیش‌ازحد از Div، ساختار معنادارتری ایجاد کنند.

### **21.4. استفاده از ARIA**

ARIA مخفف Accessible Rich Internet Applications است.

ARIA مجموعه‌ای از ویژگی‌ها است که برای بهبود دسترس‌پذیری رابط‌های وب استفاده می‌شود.

در بسیاری از موارد، عناصر Semantic به‌تنهایی اطلاعات لازم را منتقل می‌کنند و نیازی به اضافه‌کردن Roleهای تکراری ARIA نیست.

مثال نامناسب:

```
<nav role="navigation">
    <a href="/">Home</a>
</nav>
```

در این مثال، `role="navigation"` معمولاً اضافی است؛ زیرا خود `<nav>` همین نقش را دارد.

مثال مناسب برای یک بخش عمومی:

```
<div role="status">
    Your changes have been saved.
</div>
```

نکته: از ARIA برای تکمیل دسترس‌پذیری استفاده کنید، نه برای جایگزین‌کردن بی‌دلیل عناصر معنایی HTML.

### **21.5. تفاوت ظاهر و معنا**

ممکن است دو عنصر ظاهر یکسانی داشته باشند، اما معنای متفاوتی منتقل کنند.

```
<article class="card">
    <h2>HTML Course</h2>
    <p>Learn HTML.</p>
</article>
```

```
<div class="card">
    <h2>HTML Course</h2>
    <p>Learn HTML.</p>
</div>
```

CSS می‌تواند ظاهر هر دو را کاملاً یکسان کند، اما از نظر معنایی Article نشان‌دهنده یک محتوای مستقل است و Div چنین مفهومی ندارد.

## **22. اشتباهات رایج (Common Mistakes)**

### **22.1. استفاده بیش‌ازحد از Div**

اشتباه:

```
<div class="header">
    <h1>My Website</h1>
</div>
```

بهتر:

```
<header>
    <h1>My Website</h1>
</header>
```

### **22.2. استفاده از Section برای هر Container**

اشتباه:

```
<section class="container">
    <div>Some content</div>
</section>
```

اگر این بخش موضوع معنایی مشخصی ندارد، Div انتخاب مناسب‌تری است.

### **22.3. قرار دادن همه لینک‌ها در Nav**

همه لینک‌های موجود در یک صفحه، Navigation اصلی محسوب نمی‌شوند.

برای مثال، یک لینک داخل پاراگراف معمولاً نیازی به قرارگرفتن داخل Nav ندارد.

### **22.4. استفاده از Article برای محتوای غیرمستقل**

اگر محتوای یک بخش بدون اطلاعات اطراف خود قابل درک نیست، ممکن است Section یا Div انتخاب مناسب‌تری باشد.

### **22.5. استفاده از Main چندگانه**

در یک صفحه معمولاً فقط یک Main باید وجود داشته باشد.

### **22.6. استفاده از Figure برای تمام تصاویر**

هر تصویر نیازی به Figure ندارد. زمانی از Figure استفاده کنید که تصویر یا محتوای موردنظر یک واحد مستقل باشد و بتوان برای آن توضیح یا عنوان ارائه کرد.

### **22.7. اشتباه گرفتن Mark با Strong**

`<mark>` برای برجسته‌کردن متن در یک زمینه خاص است.

`<strong>` برای نشان‌دادن اهمیت محتوای متن استفاده می‌شود.

این دو عنصر کاربرد معنایی متفاوتی دارند.

### **22.8. استفاده نکردن از Alt برای تصاویر**

اشتباه:

```
<figure>
    <img src="logo.png">
    <figcaption>Company Logo</figcaption>
</figure>
```

بهتر:

```
<figure>
    <img src="logo.png" alt="Company Logo">
    <figcaption>Company Logo</figcaption>
</figure>
```

توضیح Figure جایگزین Alt نیست؛ این دو نقش متفاوتی دارند.

## **23. نکات کلیدی (Key Notes)**

- Semantic Elements معنای مشخصی به محتوای صفحه می‌دهند.
    
- `<div>` و `<span>` عناصر Non-Semantic هستند.
    
- `<header>` برای محتوای معرفی و سربرگ استفاده می‌شود.
    
- `<nav>` بخش لینک‌های اصلی پیمایش را مشخص می‌کند.
    
- `<main>` محتوای اصلی صفحه را مشخص می‌کند.
    
- `<section>` برای گروه‌بندی موضوعی محتوا است.
    
- `<article>` برای محتوای مستقل و خودکفا است.
    
- `<aside>` برای محتوای جانبی استفاده می‌شود.
    
- `<footer>` اطلاعات پایانی صفحه یا یک بخش را مشخص می‌کند.
    
- `<figure>` محتوای مستقلی مانند تصویر یا نمودار را مشخص می‌کند.
    
- `<figcaption>` توضیح Figure را مشخص می‌کند.
    
- `<details>` و `<summary>` برای ساخت محتوای باز و بسته‌شونده استفاده می‌شوند.
    
- `<mark>` متن را برجسته می‌کند.
    
- `<time>` تاریخ یا زمان را مشخص می‌کند.
    
- Semantic HTML به Accessibility و فهم بهتر ساختار صفحه کمک می‌کند.
    
- Semantic HTML به‌تنهایی تضمین‌کننده رتبه بهتر SEO نیست.
    
- HTML معنای محتوا را مشخص می‌کند و CSS ظاهر و چیدمان آن را کنترل می‌کند.
    

## **24. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Semantic|معنایی|
|Non-Semantic|غیرمعنایی|
|Semantic HTML|HTML معنایی|
|Element|عنصر|
|Container|محفظه یا ظرف|
|Header|سربرگ|
|Navigation|پیمایش|
|Main Content|محتوای اصلی|
|Section|بخش موضوعی|
|Article|مقاله یا محتوای مستقل|
|Aside|محتوای جانبی|
|Footer|پابرگ|
|Figure|محتوای مستقل تصویری یا توضیحی|
|Figcaption|عنوان یا توضیح Figure|
|Details|جزئیات|
|Summary|خلاصه یا عنوان|
|Mark|علامت‌گذاری و برجسته‌سازی|
|Time|زمان|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Landmark|ناحیه مهم معنایی صفحه|
|SEO|بهینه‌سازی موتور جستجو|
|ARIA|ویژگی‌های دسترس‌پذیری رابط‌های وب|
|Self-contained|خودکفا و مستقل|
|Nesting|تودرتو قرارگرفتن عناصر|
|Layout|چیدمان|

## **25. تمرین‌ها (Exercises)**

### **تمرین 1**

Semantic Element چیست؟ توضیح دهید چه تفاوتی با Non-Semantic Element دارد.

### **تمرین 2**

تفاوت `<div>` و `<section>` را توضیح دهید.

### **تمرین 3**

برای ساخت سربرگ یک وب‌سایت از چه عنصری استفاده می‌کنیم؟

### **تمرین 4**

عنصر `<nav>` چه کاربردی دارد؟ آیا باید تمام لینک‌های صفحه داخل آن قرار بگیرند؟

### **تمرین 5**

عنصر `<main>` چه نقشی در ساختار صفحه دارد؟

### **تمرین 6**

تفاوت `<article>` و `<section>` را با مثال توضیح دهید.

### **تمرین 7**

آیا قرار دادن `<article>` داخل `<section>` مجاز است؟

### **تمرین 8**

برای نمایش اطلاعات جانبی یک مقاله از چه عنصری استفاده می‌کنیم؟

### **تمرین 9**

تفاوت `<figure>` و `<figcaption>` چیست؟

### **تمرین 10**

با استفاده از `<details>` و `<summary>` یک بخش پرسش و پاسخ بسازید.

### **تمرین 11**

عنصر `<mark>` چه کاربردی دارد؟ تفاوت آن با `<strong>` چیست؟

### **تمرین 12**

ویژگی `datetime` در عنصر `<time>` چه کاربردی دارد؟

### **تمرین 13**

چرا استفاده از Semantic HTML برای Accessibility مفید است؟

### **تمرین 14**

ساختار زیر را از نظر معنایی اصلاح کنید:

```
<div class="header">
    <h1>My Website</h1>
</div>

<div class="navigation">
    <a href="/">Home</a>
</div>

<div class="content">
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</div>

<div class="footer">
    <p>Copyright 2026</p>
</div>
```

### **تمرین 15**

یک صفحه وب بسازید که شامل موارد زیر باشد:

- Header با عنوان وب‌سایت
    
- Nav با حداقل 4 لینک
    
- Main برای محتوای اصلی
    
- Section برای دسته‌بندی مطالب
    
- حداقل 2 Article
    
- Aside برای مطالب مرتبط
    
- Footer برای اطلاعات Copyright
    
- یک Figure همراه با Figcaption
    
- یک Details همراه با Summary
    

## **26. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

Semantic Element عنصری است که نقش و مفهوم مشخصی دارد.

برای مثال، `<header>` نشان‌دهنده بخش معرفی است، اما `<div>` فقط یک Container عمومی ایجاد می‌کند.

### **پاسخ تمرین 2**

`<div>` یک Container عمومی و بدون معنای مشخص است.

`<section>` برای گروه‌بندی محتوای مرتبط از نظر موضوعی استفاده می‌شود و معمولاً عنوان دارد.

### **پاسخ تمرین 3**

از عنصر `<header>` استفاده می‌کنیم.

### **پاسخ تمرین 4**

`<nav>` برای مشخص‌کردن بخش‌های اصلی پیمایش استفاده می‌شود.

خیر، همه لینک‌های صفحه نباید داخل Nav باشند؛ فقط بخش‌های مهم Navigation باید در آن قرار بگیرند.

### **پاسخ تمرین 5**

`<main>` محتوای اصلی و منحصربه‌فرد صفحه را مشخص می‌کند.

### **پاسخ تمرین 6**

`<section>` یک گروه موضوعی از محتوا ایجاد می‌کند، در حالی که `<article>` محتوایی مستقل و خودکفا را مشخص می‌کند.

مثال:

```
<section>
    <h2>Programming</h2>

    <article>
        <h3>Learn Python</h3>
        <p>Python is a programming language.</p>
    </article>
</section>
```

### **پاسخ تمرین 7**

بله، قرار دادن Article داخل Section کاملاً مجاز است.

همچنین می‌توان Section را داخل Article قرار داد.

### **پاسخ تمرین 8**

از عنصر `<aside>` استفاده می‌کنیم.

### **پاسخ تمرین 9**

`<figure>` محتوای مستقلی مانند تصویر یا نمودار را مشخص می‌کند.

`<figcaption>` عنوان یا توضیح آن محتوا را مشخص می‌کند.

### **پاسخ تمرین 10**

```
<details>
    <summary>What is HTML?</summary>
    <p>HTML is a markup language.</p>
</details>
```

### **پاسخ تمرین 11**

`<mark>` برای برجسته‌کردن متن استفاده می‌شود.

`<strong>` اهمیت و جدی‌بودن محتوای متن را نشان می‌دهد.

### **پاسخ تمرین 12**

ویژگی `datetime` مقدار استاندارد تاریخ یا زمان را مشخص می‌کند تا ماشین‌ها بتوانند آن را پردازش کنند.

### **پاسخ تمرین 13**

زیرا Screen Readerها و ابزارهای کمکی می‌توانند ساختار صفحه و بخش‌های مهم آن را بهتر شناسایی کنند.

### **پاسخ تمرین 14**

```
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

### **پاسخ تمرین 15**

برای این تمرین باید ساختار کاملی با استفاده از تمام عناصر خواسته‌شده ایجاد کنید. هدف، تمرین انتخاب و ترکیب صحیح Semantic Elements است.

## **27. پروژه کوچک (Mini Project)**

**عنوان پروژه: طراحی یک وب‌سایت آموزشی با Semantic HTML**

یک صفحه وب برای یک وب‌سایت آموزشی طراحی کنید که ساختار معنایی استاندارد داشته باشد.

الزامات پروژه:

1. ایجاد Header شامل نام وب‌سایت و توضیح کوتاه.
    
2. ایجاد Navigation شامل لینک‌های اصلی.
    
3. ایجاد Main برای محتوای اصلی.
    
4. ایجاد چند Section برای موضوعات مختلف.
    
5. قرار دادن حداقل 3 Article مستقل.
    
6. استفاده از Header و Footer داخل یکی از Articleها.
    
7. ایجاد Aside برای نمایش مطالب مرتبط.
    
8. استفاده از Figure و Figcaption برای نمایش یک محتوای تصویری یا نموداری.
    
9. ایجاد بخش پرسش‌های متداول با Details و Summary.
    
10. استفاده از Mark برای برجسته‌کردن کلمات مهم.
    
11. استفاده از Time برای نمایش تاریخ انتشار مقاله‌ها.
    
12. استفاده از CSS برای طراحی و چیدمان صفحه.
    
13. رعایت ساختار منطقی Headingها.
    
14. رعایت اصول اولیه Accessibility.
    

**محدودیت:** تا حد امکان از Semantic Elements مناسب استفاده کنید و از به‌کارگیری غیرضروری Div خودداری کنید.

## **28. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. Semantic HTML چیست؟
    
2. چرا Semantic Elements اهمیت دارند؟
    
3. تفاوت Semantic و Non-Semantic Elements چیست؟
    
4. چرا استفاده از Div برای تمام بخش‌های صفحه توصیه نمی‌شود؟
    
5. کاربرد عنصر Header چیست؟
    
6. آیا می‌توان چند Header در یک صفحه داشت؟
    
7. آیا Header می‌تواند داخل Article قرار بگیرد؟
    
8. عنصر Nav چه کاربردی دارد؟
    
9. آیا تمام لینک‌های صفحه باید داخل Nav قرار بگیرند؟
    
10. عنصر Main چه تفاوتی با Div دارد؟
    
11. چرا معمولاً فقط یک Main در صفحه استفاده می‌شود؟
    
12. Section چه زمانی انتخاب مناسبی است؟
    
13. چه تفاوتی بین Section و Article وجود دارد؟
    
14. چه زمانی باید از Article استفاده کنیم؟
    
15. آیا Article می‌تواند شامل Section باشد؟
    
16. آیا Section می‌تواند شامل Article باشد؟
    
17. عنصر Aside چه کاربردی دارد؟
    
18. تفاوت Footer صفحه و Footer یک Article چیست؟
    
19. Figure و Figcaption چه تفاوتی دارند؟
    
20. آیا هر تصویر باید داخل Figure قرار بگیرد؟
    
21. Details و Summary چه کاربردی دارند؟
    
22. ویژگی Open در Details چه کاری انجام می‌دهد؟
    
23. ویژگی Name در Details چه کاربردی دارد؟
    
24. عنصر Mark چه تفاوتی با Strong دارد؟
    
25. عنصر Time چه کاربردی دارد؟
    
26. ویژگی Datetime چه اطلاعاتی را مشخص می‌کند؟
    
27. Semantic HTML چه تأثیری بر Accessibility دارد؟
    
28. Screen Reader چگونه از عناصر معنایی استفاده می‌کند؟
    
29. Semantic HTML چه کمکی به SEO می‌کند؟
    
30. تفاوت HTML Semantic و CSS Layout چیست؟
    
31. آیا می‌توان ظاهر عناصر Semantic را با CSS تغییر داد؟
    
32. ARIA چیست و چه ارتباطی با Semantic HTML دارد؟
    
33. آیا برای عنصر Nav به `role="navigation"` نیاز داریم؟
    

## **29. جمع‌بندی (Summary)**

در این فصل با Semantic HTML و عناصر معنایی آشنا شدیم.

مهم‌ترین نکته این است که HTML فقط برای نمایش محتوا نیست؛ بلکه ساختار و مفهوم محتوای صفحه را نیز مشخص می‌کند.

عناصر معنایی به ما کمک می‌کنند صفحات وب را به شکلی استانداردتر، قابل فهم‌تر و دسترس‌پذیرتر طراحی کنیم.

مهم‌ترین عناصر این فصل:

- `<header>` برای سربرگ
    
- `<nav>` برای پیمایش
    
- `<main>` برای محتوای اصلی
    
- `<section>` برای گروه‌بندی موضوعی
    
- `<article>` برای محتوای مستقل
    
- `<aside>` برای محتوای جانبی
    
- `<footer>` برای پابرگ
    
- `<figure>` و `<figcaption>` برای محتوای مستقل همراه با توضیح
    
- `<details>` و `<summary>` برای محتوای باز و بسته‌شونده
    
- `<mark>` برای برجسته‌سازی متن
    
- `<time>` برای مشخص‌کردن تاریخ و زمان
    

به خاطر داشته باشید که انتخاب عنصر مناسب باید بر اساس معنای محتوا انجام شود، نه صرفاً ظاهر یا محل قرارگیری آن.

---