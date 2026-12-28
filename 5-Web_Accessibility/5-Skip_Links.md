# **فصل 5: لینک‌های پرش در دسترس‌پذیری وب (Skip Links)**

## **1. مقدمه**

یکی از اصول مهم در طراحی وب‌سایت‌های دسترس‌پذیر (Accessible Websites)، فراهم کردن امکان دسترسی سریع به محتوای اصلی صفحه است.

بسیاری از صفحات وب در ابتدای خود بخش‌هایی مانند موارد زیر دارند:

- لوگوی وب‌سایت
    
- سربرگ (Header)
    
- منوی ناوبری (Navigation)
    
- لینک‌های ورود و ثبت‌نام
    
- بخش جستجو (Search)
    

کاربری که با ماوس از وب‌سایت استفاده می‌کند، می‌تواند به‌راحتی روی محتوای موردنظر خود کلیک کند؛ اما کاربری که فقط از صفحه‌کلید استفاده می‌کند، ممکن است مجبور شود بارها کلید `Tab` را فشار دهد تا از تمام لینک‌های ابتدای صفحه عبور کند و به محتوای اصلی برسد.

این موضوع در وب‌سایت‌هایی که منوهای طولانی دارند، می‌تواند بسیار خسته‌کننده باشد.

برای حل این مشکل از مفهومی به نام **Skip Links** استفاده می‌شود.

### **Skip Link چیست؟**

Skip Link لینکی است که به کاربر اجازه می‌دهد از بخش‌های تکراری یا غیرضروری صفحه عبور کند و مستقیماً به بخش مهم‌تری مانند محتوای اصلی منتقل شود.

به زبان ساده، Skip Link یک لینک پرش است که مسیر پیمایش صفحه‌کلیدی را کوتاه می‌کند.

برای مثال، فرض کنید ساختار یک صفحه به شکل زیر باشد:

```
Website
│
├── Logo
│
├── Main Navigation
│   ├── Home
│   ├── About
│   ├── Services
│   ├── Products
│   └── Contact
│
├── Search
│
├── Main Content
│
└── Footer
```

بدون Skip Link، کاربر صفحه‌کلید باید از تمام لینک‌های منو و سایر عناصر قابل تمرکز عبور کند.

اما با استفاده از Skip Link، می‌تواند مستقیماً به بخش Main Content منتقل شود.

### **مزایای Skip Links**

- کاهش تعداد دفعات فشردن کلید `Tab`
    
- افزایش سرعت پیمایش با صفحه‌کلید
    
- بهبود تجربه کاربران نابینا و کم‌بینا
    
- دسترسی سریع‌تر به محتوای اصلی
    
- کاهش نیاز به عبور مکرر از منوهای تکراری
    
- بهبود دسترس‌پذیری وب‌سایت
    

## **2. ساختار Skip Link در HTML**

برای ساخت Skip Link معمولاً از یک عنصر لینک (`a`) استفاده می‌کنیم.

این لینک باید به شناسه (ID) بخشی که قرار است کاربر به آن منتقل شود، اشاره کند.

### **Syntax**

```
<a href="#target-id" class="skip-link">
    Skip to main content
</a>
```

در این ساختار:

|بخش|توضیح|
|---|---|
|`<a>`|ایجاد یک لینک|
|`href="#target-id"`|مشخص کردن مقصد لینک|
|`class="skip-link"`|تعیین کلاس CSS برای استایل‌دهی|
|متن لینک|توضیح مقصد و عملکرد لینک|

برای اینکه لینک به مقصد موردنظر منتقل شود، باید همان ID در عنصر مقصد تعریف شده باشد.

مثال:

```
<a href="#main" class="skip-link">
    Skip to main content
</a>

<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
</nav>

<main id="main">
    <h1>Welcome</h1>
    <p>This is the main content of the page.</p>
</main>
```

در این مثال:

- لینک دارای `href="#main"` است.
    
- عنصر `main` دارای `id="main"` است.
    
- با فعال کردن لینک، مرورگر به مقصد مشخص‌شده منتقل می‌شود.
    

**نکته مهم:** مقدار بعد از `#` در ویژگی `href` باید دقیقاً با مقدار `id` مقصد مطابقت داشته باشد.

## **3. چرا Skip Link باید اولین لینک صفحه باشد؟**

یکی از مهم‌ترین قوانین طراحی Skip Link این است که باید در ابتدای محتوای صفحه قرار بگیرد.

بهترین محل معمولاً بلافاصله بعد از باز شدن عنصر `body` است.

مثال:

```
<body>

    <a href="#main" class="skip-link">
        Skip to main content
    </a>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
    </nav>

    <main id="main">
        <h1>Welcome to My Website</h1>
    </main>

</body>
```

چرا باید در ابتدای صفحه باشد؟

زیرا کاربر صفحه‌کلید معمولاً با فشردن کلید `Tab` از اولین عنصر قابل تمرکز صفحه شروع به پیمایش می‌کند.

اگر Skip Link اولین لینک صفحه باشد، کاربر می‌تواند بلافاصله آن را مشاهده و فعال کند.

اما اگر این لینک بعد از منوی اصلی قرار بگیرد، کاربر مجبور خواهد بود ابتدا از منو عبور کند؛ در نتیجه هدف اصلی Skip Link از بین می‌رود.

### **ترتیب صحیح**

```
1. Skip Link
2. Header
3. Navigation
4. Search
5. Main Content
6. Footer
```

این ترتیب به کاربر اجازه می‌دهد پیش از عبور از عناصر تکراری، مسیر مستقیمی به محتوای اصلی داشته باشد.

## **4. مخفی کردن Skip Link با CSS**

در بسیاری از وب‌سایت‌ها، Skip Link به‌صورت پیش‌فرض قابل مشاهده نیست.

دلیل آن این است که این لینک بیشتر برای کاربران صفحه‌کلید و فناوری‌های کمکی طراحی شده است و ممکن است طراح نخواهد همیشه در ظاهر صفحه دیده شود.

اما یک نکته بسیار مهم وجود دارد:

**Skip Link نباید به شکلی مخفی شود که امکان دریافت Focus را از دست بدهد.**

برای این کار از CSS استفاده می‌کنیم تا لینک در حالت عادی خارج از محدوده قابل مشاهده صفحه قرار بگیرد و هنگام دریافت Focus ظاهر شود.

### **مثال CSS**

```
.skip-link {
    position: absolute;
    left: 10px;
    top: -50px;
    padding: 8px 16px;
    background: #000;
    color: #fff;
}

.skip-link:focus {
    top: 10px;
}
```

### **بررسی کد**

**ویژگی** `position: absolute`

عنصر را از جریان عادی صفحه خارج می‌کند و امکان تعیین موقعیت دقیق آن را فراهم می‌سازد.

**ویژگی** `left: 10px`

فاصله لینک از سمت چپ صفحه را مشخص می‌کند.

**ویژگی** `top: -50px`

لینک را به بالای محدوده قابل مشاهده صفحه منتقل می‌کند؛ بنابراین در حالت عادی دیده نمی‌شود.

**ویژگی** `padding`

فاصله داخلی لینک را مشخص می‌کند تا فضای مناسبی برای کلیک یا فعال‌سازی با صفحه‌کلید داشته باشد.

**ویژگی** `background`

رنگ پس‌زمینه لینک را تعیین می‌کند.

**ویژگی** `color`

رنگ متن لینک را مشخص می‌کند.

**ویژگی** `:focus`

این Pseudo-class زمانی فعال می‌شود که عنصر Focus دریافت کند.

در نتیجه:

```
.skip-link:focus {
    top: 10px;
}
```

وقتی کاربر با صفحه‌کلید به Skip Link برسد، لینک به موقعیت قابل مشاهده منتقل می‌شود.

### **رفتار Skip Link**

|وضعیت|ظاهر لینک|
|---|---|
|حالت عادی|خارج از محدوده قابل مشاهده|
|هنگام دریافت Focus|در بالای صفحه قابل مشاهده|
|پس از انتقال Focus|بسته به وضعیت Focus و CSS ممکن است دوباره مخفی شود|

## **5. چرا نباید از** `display: none` **استفاده کنیم؟**

یکی از اشتباهات رایج در پیاده‌سازی Skip Link استفاده از `display: none` برای مخفی کردن آن است.

کد نامناسب:

```
.skip-link {
    display: none;
}
```

مشکل این روش چیست؟

وقتی یک عنصر دارای `display: none` باشد:

- از نمایش صفحه حذف می‌شود.
    
- در ترتیب پیمایش صفحه‌کلید قرار نمی‌گیرد.
    
- معمولاً نمی‌تواند Focus دریافت کند.
    
- صفحه‌خوان نیز آن را به‌عنوان یک عنصر قابل دسترس در ساختار عادی صفحه در نظر نمی‌گیرد.
    

در نتیجه، کاربر نمی‌تواند با کلید `Tab` به Skip Link برسد.

### **روش صحیح**

```
.skip-link {
    position: absolute;
    left: 10px;
    top: -50px;
}

.skip-link:focus {
    top: 10px;
}
```

در این روش، عنصر همچنان در ساختار صفحه و ترتیب Focus باقی می‌ماند؛ اما فقط زمانی که کاربر به آن Focus بدهد، به محدوده قابل مشاهده منتقل می‌شود.

### **تفاوت روش‌های مخفی‌سازی**

|روش|نتیجه|مناسب Skip Link|
|---|---|---|
|`display: none`|حذف از نمایش و ترتیب Focus|خیر|
|`visibility: hidden`|مخفی شدن و عدم دریافت Focus در حالت مخفی|خیر|
|`opacity: 0`|نامرئی شدن ظاهری، اما امکان باقی ماندن در ترتیب Focus|با ملاحظات|
|انتقال با `top` منفی|مخفی شدن خارج از محدوده دید، همراه با امکان دریافت Focus|بله|

## **6. انتقال Focus به محتوای اصلی**

یکی از نکات مهم در طراحی Skip Link، مدیریت Focus پس از فعال شدن لینک است.

فرض کنید کد زیر را داشته باشیم:

```
<a href="#main" class="skip-link">
    Skip to main content
</a>

<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main id="main">
    <h1>Welcome</h1>
</main>
```

وقتی کاربر لینک را فعال می‌کند، مرورگر به مقصد دارای ID مشخص‌شده منتقل می‌شود.

در مرورگرهای مدرن، Fragment Navigation معمولاً باعث می‌شود مقصد در موقعیت مناسب قرار بگیرد و Focus نیز به مقصد قابل تمرکز منتقل شود. با این حال، رفتار دقیق Focus ممکن است به مرورگر و نوع عنصر مقصد بستگی داشته باشد.

برای اطمینان از انتقال Focus، می‌توان از ویژگی `tabindex="-1"` استفاده کرد.

مثال:

```
<a href="#main" class="skip-link">
    Skip to main content
</a>

<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main id="main" tabindex="-1">
    <h1>Welcome</h1>
    <p>This is the main content.</p>
</main>
```

### **چرا از** `tabindex="-1"` **استفاده می‌کنیم؟**

این ویژگی باعث می‌شود عنصر:

- بتواند به‌صورت برنامه‌نویسی‌شده Focus دریافت کند.
    
- در ترتیب عادی پیمایش با `Tab` قرار نگیرد.
    
- برای مقصد Skip Link مناسب باشد.
    

**نکته:** استفاده از `tabindex="-1"` روی مقصد Skip Link در همه ساختارها الزامی نیست. اگر رفتار مرورگر و مقصد به‌درستی Focus را مدیریت می‌کنند، ممکن است نیازی به آن نباشد.

## **7. استفاده از چند Skip Link**

در برخی وب‌سایت‌ها، فقط انتقال به محتوای اصلی کافی نیست.

برای مثال، یک صفحه ممکن است شامل بخش‌های زیر باشد:

- Main Content
    
- Main Navigation
    
- Search
    
- Footer
    

در چنین شرایطی می‌توان چند Skip Link تعریف کرد.

مثال:

```
<body>

    <a href="#main" class="skip-link">
        Skip to main content
    </a>

    <a href="#search" class="skip-link">
        Skip to search
    </a>

    <a href="#footer" class="skip-link">
        Skip to footer
    </a>

    <header>
        <h1>My Website</h1>
    </header>

    <search id="search">
        <form action="/search" method="get">
            <label for="query">Search:</label>
            <input type="search" id="query" name="q">
            <button type="submit">Search</button>
        </form>
    </search>

    <nav aria-label="Main Navigation">
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>

    <main id="main" tabindex="-1">
        <h1>Welcome</h1>
        <p>Main content goes here.</p>
    </main>

    <footer id="footer" tabindex="-1">
        <p>Copyright 2026</p>
    </footer>

</body>
```

در این مثال سه لینک پرش داریم.

هر لینک به یک بخش مشخص از صفحه اشاره می‌کند.

**نکته کاربردی:** تعداد Skip Linkها باید متناسب با نیاز کاربران باشد. ایجاد تعداد زیادی لینک پرش می‌تواند خودش به مانعی در پیمایش صفحه‌کلیدی تبدیل شود.

همچنین اگر مقصد یک Skip Link یک Landmark مشخص مانند `main` یا `search` باشد، بهتر است نام لینک با مقصد آن هماهنگ باشد.

## **8. تفاوت Skip Link با Landmark**

Skip Link و Landmark هر دو به بهبود پیمایش کاربران کمک می‌کنند، اما وظایف متفاوتی دارند.

### **Landmark چیست؟**

Landmark ناحیه‌های مهم صفحه را مشخص می‌کند تا فناوری‌های کمکی بتوانند ساختار صفحه را شناسایی کنند.

مثال:

```
<header>
    <h1>My Website</h1>
</header>

<nav aria-label="Main Navigation">
    ...
</nav>

<main id="main">
    ...
</main>

<footer>
    ...
</footer>
```

### **Skip Link چیست؟**

Skip Link یک لینک قابل فعال‌سازی است که کاربر را مستقیماً به مقصد مشخصی در صفحه منتقل می‌کند.

مثال:

```
<a href="#main" class="skip-link">
    Skip to main content
</a>
```

### **مقایسه**

|ویژگی|Landmark|Skip Link|
|---|---|---|
|هدف|مشخص کردن نواحی مهم صفحه|پرش مستقیم به یک بخش|
|روش پیاده‌سازی|عناصر معنایی HTML یا نقش‌های ARIA|عنصر لینک با مقصد مشخص|
|استفاده توسط صفحه‌خوان|بله|بله|
|استفاده با صفحه‌کلید|بله|بله|
|نیاز به `href`|خیر|بله|
|نیاز به مقصد مشخص|خیر|بله|
|نمونه|`<main>`|`<a href="#main">`|

**نتیجه:** Landmark ساختار صفحه را مشخص می‌کند، اما Skip Link امکان عبور سریع از بخش‌های تکراری را فراهم می‌کند.

بهترین وب‌سایت‌های دسترس‌پذیر معمولاً از هر دو تکنیک استفاده می‌کنند.

## **9. تفاوت Skip Link با Tab Navigation**

این دو مفهوم نیز ارتباط نزدیکی دارند.

### **Tab Navigation**

Tab Navigation به پیمایش بین عناصر قابل تمرکز صفحه با استفاده از کلید `Tab` گفته می‌شود.

مثال:

```
Tab
  ↓
Logo Link
  ↓
Home Link
  ↓
About Link
  ↓
Contact Link
  ↓
Search Input
  ↓
Main Content Link
```

در این روش، کاربر باید از عناصر قابل تمرکز به ترتیب عبور کند.

### **Skip Link**

Skip Link به کاربر اجازه می‌دهد بخشی از این مسیر را نادیده بگیرد.

```
Tab
  ↓
Skip to Main Content
  ↓
Enter
  ↓
Main Content
```

در نتیجه، کاربر مجبور نیست از تمام لینک‌های منوی اصلی عبور کند.

## **10. طراحی Skip Link حرفه‌ای با CSS**

در این بخش یک نسخه کامل‌تر از Skip Link را پیاده‌سازی می‌کنیم.

هدف این است که:

- لینک در حالت عادی مخفی باشد.
    
- هنگام دریافت Focus ظاهر شود.
    
- در بالای صفحه قرار بگیرد.
    
- کنتراست مناسبی داشته باشد.
    
- برای کاربران صفحه‌کلید قابل تشخیص باشد.
    

### **HTML**

```
<body>

    <a href="#main-content" class="skip-link">
        Skip to main content
    </a>

    <header>
        <h1>My Website</h1>
    </header>

    <nav aria-label="Main Navigation">
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/services">Services</a>
        <a href="/contact">Contact</a>
    </nav>

    <main id="main-content" tabindex="-1">

        <h1>Welcome to My Website</h1>

        <p>
            This is the main content of the website.
        </p>

    </main>

</body>
```

### **CSS**

```
.skip-link {
    position: absolute;
    top: -100px;
    left: 10px;
    z-index: 1000;

    padding: 12px 20px;

    background-color: #000;
    color: #fff;

    font-size: 16px;
    text-decoration: none;

    border-radius: 4px;
}

.skip-link:focus {
    top: 10px;
    outline: 3px solid orange;
    outline-offset: 3px;
}

main:focus {
    outline: none;
}
```

### **بررسی ویژگی‌های جدید**

**ویژگی** `z-index`

این ویژگی ترتیب قرارگیری عناصر روی یکدیگر را کنترل می‌کند.

```
z-index: 1000;
```

در این مثال، Skip Link در لایه‌ای بالاتر قرار می‌گیرد تا عناصر دیگر آن را نپوشانند.

**ویژگی** `border-radius`

گوشه‌های لینک را گرد می‌کند.

**ویژگی** `text-decoration`

خط زیر متن لینک را کنترل می‌کند.

**ویژگی** `outline`

هنگام Focus یک محدوده مشخص دور لینک ایجاد می‌کند.

**نکته مهم درباره** `main:focus`**:**

در مثال بالا از `outline: none` برای حذف کادر Focus عنصر `main` استفاده شده است. این کار فقط زمانی مناسب است که طراحی دیگری برای نشان دادن محل Focus وجود داشته باشد یا موقعیت Focus به شکل واضح دیگری قابل تشخیص باشد. حذف نشانگر Focus بدون جایگزین مناسب، دسترس‌پذیری را کاهش می‌دهد.

## **11. اشتباهات رایج در پیاده‌سازی Skip Links**

### **اشتباه 1: قرار دادن Skip Link در انتهای صفحه**

کد نامناسب:

```
<header>
    ...
</header>

<nav>
    ...
</nav>

<main id="main">
    ...
</main>

<a href="#main" class="skip-link">
    Skip to main content
</a>
```

مشکل:

کاربر برای رسیدن به لینک باید از بخش‌های قبلی عبور کند؛ بنابراین لینک دیگر کاربرد اصلی خود را از دست می‌دهد.

روش صحیح:

```
<body>

    <a href="#main" class="skip-link">
        Skip to main content
    </a>

    <header>
        ...
    </header>

    <nav>
        ...
    </nav>

    <main id="main">
        ...
    </main>

</body>
```

### **اشتباه 2: استفاده از** `display: none`

کد نامناسب:

```
.skip-link {
    display: none;
}
```

مشکل:

لینک نمی‌تواند از طریق Tab Focus دریافت کند.

روش صحیح:

```
.skip-link {
    position: absolute;
    top: -50px;
}

.skip-link:focus {
    top: 10px;
}
```

### **اشتباه 3: نداشتن مقصد مشخص**

کد نامناسب:

```
<a href="#main">
    Skip to main content
</a>

<main>
    ...
</main>
```

مشکل:

لینک به عنصری با `id="main"` اشاره می‌کند، اما چنین شناسه‌ای در صفحه تعریف نشده است.

روش صحیح:

```
<a href="#main">
    Skip to main content
</a>

<main id="main">
    ...
</main>
```

### **اشتباه 4: استفاده از متن نامفهوم**

کد نامناسب:

```
<a href="#main">
    Click here
</a>
```

مشکل:

متن لینک مقصد آن را به‌خوبی مشخص نمی‌کند.

روش صحیح:

```
<a href="#main">
    Skip to main content
</a>
```

### **اشتباه 5: حذف نشانگر Focus**

کد نامناسب:

```
.skip-link:focus {
    outline: none;
}
```

مشکل:

کاربر ممکن است متوجه نشود کدام عنصر در حال حاضر Focus دارد.

روش صحیح:

```
.skip-link:focus {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

### **اشتباه 6: استفاده از ID تکراری**

کد نامناسب:

```
<main id="main">
    ...
</main>

<footer id="main">
    ...
</footer>
```

مشکل:

مقادیر `id` باید در یک سند یکتا باشند. وجود ID تکراری می‌تواند باعث شود مقصد لینک به‌درستی مشخص نشود.

روش صحیح:

```
<main id="main">
    ...
</main>

<footer id="footer">
    ...
</footer>
```

## **12. نکات تکمیلی و حرفه‌ای**

### **12.1. Skip Link باید قابل مشاهده باشد**

اگرچه در حالت عادی می‌توان Skip Link را مخفی کرد، اما وقتی کاربر با صفحه‌کلید به آن می‌رسد، باید به‌وضوح دیده شود.

به همین دلیل استفاده از `:focus` اهمیت زیادی دارد.

### **12.2. متن Skip Link باید واضح باشد**

متن لینک باید عملکرد آن را مشخص کند.

نمونه‌های مناسب:

```
<a href="#main">Skip to main content</a>
```

```
<a href="#navigation">Skip to navigation</a>
```

```
<a href="#footer">Skip to footer</a>
```

### **12.3. مقصد لینک باید منطقی باشد**

در بیشتر وب‌سایت‌ها، مهم‌ترین مقصد Skip Link همان محتوای اصلی صفحه است.

به همین دلیل رایج‌ترین متن آن عبارت زیر است:

```
Skip to main content
```

### **12.4. از انیمیشن‌های طولانی استفاده نکنید**

می‌توان برای ظاهر شدن Skip Link از Transition استفاده کرد، اما این تغییر باید سریع و قابل پیش‌بینی باشد.

مثال:

```
.skip-link {
    position: absolute;
    top: -60px;
    left: 10px;
    transition: top 0.2s ease;
}

.skip-link:focus {
    top: 10px;
}
```

### **12.5. به کاربران دارای حساسیت حرکتی توجه کنید**

برخی کاربران برای کنترل صفحه از صفحه‌کلیدهای جایگزین یا ابزارهای ورودی کمکی استفاده می‌کنند.

Skip Link با کاهش تعداد تعاملات موردنیاز، می‌تواند تجربه این کاربران را نیز بهبود دهد.

### **12.6. در صفحات مختلف از Skip Link یکسان استفاده کنید**

در وب‌سایت‌هایی که چندین صفحه دارند، بهتر است Skip Link در ساختار مشترک صفحات قرار بگیرد.

برای مثال، اگر تمام صفحات دارای یک منوی اصلی هستند، کاربران می‌توانند در همه صفحات از یک روش ثابت برای عبور از منو استفاده کنند.

## **13. تست و بررسی Skip Link**

پس از پیاده‌سازی Skip Link، باید مطمئن شوید که به‌درستی کار می‌کند.

### **روش تست با صفحه‌کلید**

1. صفحه وب را باز کنید.
    
2. کلید `Tab` را فشار دهید.
    
3. بررسی کنید که Skip Link اولین عنصر قابل تمرکز باشد.
    
4. بررسی کنید که لینک هنگام Focus قابل مشاهده شود.
    
5. کلید `Enter` را فشار دهید.
    
6. بررسی کنید که صفحه به محتوای اصلی منتقل شود.
    
7. بررسی کنید که ادامه پیمایش صفحه‌کلید از محل مناسبی انجام شود.
    

### **چک‌لیست بررسی**

- Skip Link در ابتدای `body` قرار دارد.
- Skip Link با کلید `Tab` قابل دسترسی است.
- لینک هنگام Focus قابل مشاهده می‌شود.
- از `display: none` برای مخفی کردن آن استفاده نشده است.
- مقصد لینک دارای ID معتبر است.
- مقدار `href` با ID مقصد مطابقت دارد.
- متن لینک واضح و قابل فهم است.
- نشانگر Focus قابل مشاهده است.
- انتقال به محتوای اصلی به‌درستی انجام می‌شود.
- لینک در تمام صفحات موردنیاز وجود دارد.

## **14. واژه‌نامه تخصصی (Glossary)**

|اصطلاح|معنی|
|---|---|
|Skip Link|لینک پرش|
|Skip Navigation|عبور از منوی ناوبری|
|Main Content|محتوای اصلی|
|Keyboard Navigation|پیمایش با صفحه‌کلید|
|Keyboard User|کاربر صفحه‌کلید|
|Focus|تمرکز یا انتخاب عنصر|
|Focusable Element|عنصر قابل دریافت Focus|
|`Tab`|کلید حرکت به عنصر بعدی|
|`Enter`|کلید فعال‌سازی لینک یا کنترل|
|`href`|ویژگی تعیین مقصد لینک|
|Fragment Identifier|شناسه مقصد در URL|
|`id`|شناسه یکتای عنصر|
|`tabindex`|ویژگی کنترل قابلیت دریافت Focus|
|`:focus`|انتخاب‌گر حالت Focus در CSS|
|`display: none`|مخفی کردن کامل عنصر از نمایش|
|`position: absolute`|موقعیت‌دهی مطلق عنصر|
|Assistive Technology|فناوری کمکی|
|Screen Reader|صفحه‌خوان|
|Accessibility|دسترس‌پذیری|
|Landmark|ناحیه نشانه‌گذاری‌شده|

## **15. تمرین‌ها (Exercises)**

### **تمرین 1: ساخت Skip Link ساده**

یک Skip Link ایجاد کنید که کاربر را به عنصر `main` منتقل کند.

**پاسخ:**

```
<a href="#main">
    Skip to main content
</a>

<main id="main">
    <h1>Welcome</h1>
</main>
```

### **تمرین 2: مخفی کردن Skip Link**

با استفاده از CSS کاری کنید که لینک در حالت عادی دیده نشود، اما هنگام Focus ظاهر شود.

**پاسخ:**

```
.skip-link {
    position: absolute;
    top: -50px;
    left: 10px;
}

.skip-link:focus {
    top: 10px;
}
```

### **تمرین 3: تشخیص اشتباه**

مشکل کد زیر چیست؟

```
<a href="#main" class="skip-link">
    Skip to main content
</a>

<main>
    <h1>Welcome</h1>
</main>
```

**پاسخ:**

لینک به `#main` اشاره می‌کند، اما عنصر مقصد دارای `id="main"` نیست.

نسخه صحیح:

```
<a href="#main" class="skip-link">
    Skip to main content
</a>

<main id="main">
    <h1>Welcome</h1>
</main>
```

### **تمرین 4: اصلاح CSS**

کد زیر را اصلاح کنید تا Skip Link با صفحه‌کلید قابل دسترسی باشد.

```
.skip-link {
    display: none;
}
```

**پاسخ:**

```
.skip-link {
    position: absolute;
    top: -50px;
    left: 10px;
}

.skip-link:focus {
    top: 10px;
}
```

### **تمرین 5: ایجاد چند Skip Link**

سه لینک پرش برای بخش‌های Main، Search و Footer ایجاد کنید.

**پاسخ:**

```
<body>

    <a href="#main">Skip to main content</a>
    <a href="#search">Skip to search</a>
    <a href="#footer">Skip to footer</a>

    <search id="search">
        <form action="/search">
            <label for="query">Search:</label>
            <input type="search" id="query" name="q">
            <button type="submit">Search</button>
        </form>
    </search>

    <main id="main" tabindex="-1">
        <h1>Main Content</h1>
    </main>

    <footer id="footer" tabindex="-1">
        <p>Copyright 2026</p>
    </footer>

</body>
```

## **16. پروژه کوچک (Mini Project)**

### **ساخت یک وب‌سایت با Skip Link و Keyboard Accessibility**

در این پروژه یک صفحه وب ایجاد می‌کنیم که کاربر بتواند با استفاده از صفحه‌کلید، بدون عبور از تمام لینک‌های منوی اصلی، مستقیماً به محتوای صفحه منتقل شود.

### **کد کامل HTML و CSS**

```
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Accessible Website</title>

    <style>

        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            margin: 0;
            line-height: 1.6;
        }

        .skip-link {
            position: absolute;
            top: -100px;
            left: 10px;
            z-index: 1000;

            padding: 12px 20px;

            background-color: #000;
            color: #fff;

            text-decoration: none;
            border-radius: 4px;
        }

        .skip-link:focus {
            top: 10px;
            outline: 3px solid orange;
            outline-offset: 3px;
        }

        header {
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
        }

        main {
            padding: 20px;
        }

        section {
            margin-bottom: 30px;
        }

        footer {
            background-color: #222;
            color: white;
            padding: 20px;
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

    <a href="#main-content" class="skip-link">
        Skip to main content
    </a>

    <header>

        <h1>My Learning Website</h1>

        <p>Learn Web Development</p>

    </header>

    <nav aria-label="Main Navigation">

        <a href="/">Home</a>
        <a href="/html">HTML</a>
        <a href="/css">CSS</a>
        <a href="/javascript">JavaScript</a>
        <a href="/contact">Contact</a>

    </nav>

    <main id="main-content" tabindex="-1">

        <h1>Welcome to My Website</h1>

        <section aria-labelledby="html-title">

            <h2 id="html-title">
                HTML Course
            </h2>

            <p>
                Learn how to create web page structures.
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
                Learn how to style web pages.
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
                Learn how to make web pages interactive.
            </p>

            <a href="/javascript">
                Learn JavaScript
            </a>

        </section>

    </main>

    <footer>

        <p>
            &copy; 2026 My Learning Website
        </p>

    </footer>

</body>

</html>
```

### **ویژگی‌های دسترس‌پذیری پروژه**

|ویژگی|کاربرد|
|---|---|
|Skip Link|عبور سریع از منوی اصلی|
|`href="#main-content"`|مشخص کردن مقصد لینک|
|`id="main-content"`|تعیین مقصد پرش|
|`tabindex="-1"`|امکان دریافت Focus برنامه‌نویسی‌شده|
|`:focus`|نمایش لینک هنگام دریافت Focus|
|`outline`|مشخص کردن عنصر دارای Focus|
|`nav`|مشخص کردن ناحیه ناوبری|
|`main`|تعیین محتوای اصلی|
|`aria-labelledby`|نام‌گذاری بخش‌های موضوعی|

## **17. سؤالات ارزیابی (Quiz)**

### **سؤالات چهارگزینه‌ای**

**1. Skip Link چیست؟**

الف) لینکی برای حذف یک صفحه

ب) لینکی برای انتقال سریع به بخش مشخصی از صفحه

ج) لینکی برای باز کردن پنجره جدید

د) لینکی برای دانلود فایل

**پاسخ: ب**

**2. بهترین محل قرارگیری Skip Link کجاست؟**

الف) انتهای صفحه

ب) داخل Footer

ج) ابتدای `body`

د) داخل آخرین بخش `main`

**پاسخ: ج**

**3. برای تعیین مقصد Skip Link از کدام ویژگی استفاده می‌شود؟**

الف) `src`

ب) `href`

ج) `class`

د) `style`

**پاسخ: ب**

**4. کدام CSS برای نمایش Skip Link هنگام دریافت Focus استفاده می‌شود؟**

الف) `:hover`

ب) `:active`

ج) `:focus`

د) `:visited`

**پاسخ: ج**

**5. چرا نباید از** `display: none` **برای مخفی کردن Skip Link استفاده کنیم؟**

الف) باعث تغییر رنگ لینک می‌شود.

ب) باعث حذف لینک از ترتیب Focus می‌شود.

ج) باعث افزایش حجم صفحه می‌شود.

د) باعث تغییر مقصد لینک می‌شود.

**پاسخ: ب**

**6. کدام ویژگی برای انتقال کاربر به مقصد لینک استفاده می‌شود؟**

الف) `id`

ب) `alt`

ج) `title`

د) `lang`

**پاسخ: الف**

**7. کدام متن برای Skip Link مناسب‌تر است؟**

الف) Click Here

ب) More

ج) Skip to main content

د) Link

**پاسخ: ج**

**8. هدف اصلی Skip Link چیست؟**

الف) افزایش سرعت بارگذاری صفحه

ب) کاهش تعداد تعاملات لازم برای رسیدن به محتوای اصلی

ج) تغییر ساختار HTML

د) مخفی کردن منوی اصلی

**پاسخ: ب**

**9. ویژگی** `tabindex="-1"` **چه کاربردی دارد؟**

الف) حذف عنصر از صفحه

ب) غیرفعال کردن عنصر

ج) امکان دریافت Focus برنامه‌نویسی‌شده بدون قرار گرفتن در ترتیب عادی Tab

د) مخفی کردن عنصر

**پاسخ: ج**

**10. کدام گزینه درباره Skip Link صحیح است؟**

الف) فقط با ماوس قابل استفاده است.

ب) باید همیشه با `display: none` مخفی شود.

ج) باید با صفحه‌کلید قابل دسترسی باشد.

د) نیازی به مقصد ندارد.

**پاسخ: ج**

### **سؤالات تشریحی**

**11. چرا Skip Link برای کاربران صفحه‌کلید اهمیت دارد؟**

پاسخ: زیرا این لینک به آن‌ها اجازه می‌دهد از منوها و بخش‌های تکراری عبور کنند و سریع‌تر به محتوای اصلی برسند.

**12. چرا Skip Link باید در ابتدای صفحه قرار بگیرد؟**

پاسخ: چون کاربر صفحه‌کلید از ابتدای صفحه با `Tab` شروع به پیمایش می‌کند و قرار گرفتن لینک در ابتدای صفحه باعث می‌شود قبل از عبور از منوها به آن دسترسی داشته باشد.

**13. تفاوت** `href="#main"` **و** `id="main"` **چیست؟**

پاسخ: `href="#main"` مقصد لینک را مشخص می‌کند، درحالی‌که `id="main"` شناسه عنصر مقصد را تعیین می‌کند.

**14. تفاوت Skip Link و Landmark چیست؟**

پاسخ: Landmark ناحیه مهم صفحه را مشخص می‌کند، اما Skip Link یک لینک برای انتقال مستقیم کاربر به مقصدی مشخص است.

**15. چرا هنگام Focus باید Skip Link قابل مشاهده باشد؟**

پاسخ: چون کاربر باید بتواند محل لینک و عملکرد آن را تشخیص دهد و بداند کدام عنصر در حال حاضر Focus دارد.

## **18. جمع‌بندی نهایی**

در این فصل با مفهوم Skip Links در دسترس‌پذیری وب آشنا شدیم.

Skip Link لینکی است که به کاربران اجازه می‌دهد از بخش‌های تکراری صفحه مانند منوهای ناوبری عبور کنند و مستقیماً به محتوای اصلی منتقل شوند.

مهم‌ترین نکات این فصل:

- Skip Link معمولاً اولین لینک قابل تمرکز صفحه است.
    
- برای ساخت آن از عنصر `a` استفاده می‌شود.
    
- مقصد لینک با `href="#id"` مشخص می‌شود.
    
- عنصر مقصد باید دارای ID معتبر باشد.
    
- برای مخفی کردن لینک می‌توان از موقعیت‌دهی CSS استفاده کرد.
    
- هنگام دریافت Focus باید لینک قابل مشاهده شود.
    
- استفاده از `display: none` برای مخفی کردن Skip Link اشتباه است.
    
- در صورت نیاز می‌توان از `tabindex="-1"` برای مدیریت Focus مقصد استفاده کرد.
    
- Skip Link و Landmark مکمل یکدیگر هستند.
    
- تست با صفحه‌کلید یکی از مهم‌ترین مراحل بررسی عملکرد Skip Link است.
    

**نتیجه نهایی:** Skip Links یکی از راهکارهای ساده اما بسیار مؤثر برای بهبود تجربه کاربران صفحه‌کلید و افزایش دسترس‌پذیری وب‌سایت‌ها هستند.

---