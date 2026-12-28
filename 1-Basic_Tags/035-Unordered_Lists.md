# **فصل 35 - HTML Unordered Lists (فهرست‌های نامرتب)**

## **1. مقدمه**

در HTML از فهرست‌ها (Lists) برای نمایش مجموعه‌ای از آیتم‌های مرتبط استفاده می‌کنیم. برای مثال:

- فهرست مهارت‌های برنامه‌نویسی
    
- فهرست محصولات یک فروشگاه
    
- فهرست امکانات یک نرم‌افزار
    
- فهرست لینک‌های منوی یک وب‌سایت
    

یکی از انواع فهرست‌ها، **فهرست نامرتب (Unordered List)** است.

در فهرست نامرتب، ترتیب قرارگیری آیتم‌ها اهمیت خاصی ندارد و هر آیتم با یک نشانگر (Marker) مانند دایره نمایش داده می‌شود.

برای ساخت این نوع فهرست از دو تگ اصلی استفاده می‌کنیم:

- `<ul>`: برای تعریف فهرست نامرتب (Unordered List).
    
- `<li>`: برای تعریف هر آیتم فهرست (List Item).
    

## **2. ساختار فهرست نامرتب**

### **تگ** `<ul>`

تگ `<ul>` محدوده یک فهرست نامرتب را مشخص می‌کند. تمام آیتم‌های فهرست باید داخل این تگ قرار بگیرند.

### **تگ** `<li>`

تگ `<li>` برای تعریف هر آیتم (Item) درون فهرست استفاده می‌شود.

**ساختار کلی:**

```
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>
```

مرورگر به‌صورت پیش‌فرض قبل از هر آیتم یک نشانگر دایره‌ای کوچک و مشکی نمایش می‌دهد.

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Unordered List</title>
</head>
<body>

    <h1>My Favorite Drinks</h1>

    <ul>
        <li>Coffee</li>
        <li>Tea</li>
        <li>Milk</li>
    </ul>

</body>
</html>
```

در این مثال:

- `<ul>` فهرست را ایجاد می‌کند.
    
- هر `<li>` یک آیتم مستقل است.
    
- مرورگر برای هر آیتم یک Bullet نمایش می‌دهد.
    

## **3. انواع نشانگرها در Unordered List**

به‌صورت پیش‌فرض، نشانگر آیتم‌های `<ul>` یک دایره توپر است؛ اما می‌توانیم ظاهر آن را با CSS تغییر دهیم.

برای این کار از ویژگی `list-style-type` استفاده می‌کنیم.

### **ویژگی** `list-style-type`

این ویژگی نوع نشانگر (Marker) آیتم‌های فهرست را مشخص می‌کند.

مقادیر اصلی آن:

|مقدار|توضیح|
|---|---|
|`disc`|دایره توپر؛ مقدار پیش‌فرض|
|`circle`|دایره توخالی|
|`square`|مربع توپر|
|`none`|بدون نشانگر|

### **3.1. مقدار** `disc`

با استفاده از `disc`، نشانگرها به شکل دایره توپر نمایش داده می‌شوند.

```
<ul style="list-style-type: disc;">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

این مقدار حالت پیش‌فرض `<ul>` است.

### **3.2. مقدار** `circle`

با استفاده از `circle`، نشانگرها به شکل دایره توخالی نمایش داده می‌شوند.

```
<ul style="list-style-type: circle;">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### **3.3. مقدار** `square`

با استفاده از `square`، نشانگرها به شکل مربع توپر نمایش داده می‌شوند.

```
<ul style="list-style-type: square;">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### **3.4. مقدار** `none`

با استفاده از `none`، نشانگرهای فهرست حذف می‌شوند.

```
<ul style="list-style-type: none;">
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
</ul>
```

این مقدار معمولاً برای ساخت منوهای وب‌سایت و فهرست‌هایی که قرار است با CSS طراحی شوند کاربرد دارد.

### **مقایسه مقادیر**

|مقدار|شکل نشانگر|
|---|---|
|`disc`|●|
|`circle`|○|
|`square`|■|
|`none`|بدون نشانگر|

## **4. روش‌های اعمال CSS به فهرست**

می‌توانیم ویژگی `list-style-type` را به روش‌های مختلفی به فهرست اعمال کنیم.

### **4.1. Inline CSS**

در این روش، CSS مستقیماً داخل ویژگی `style` عنصر نوشته می‌شود.

```
<ul style="list-style-type: square;">
    <li>Python</li>
    <li>Java</li>
    <li>C++</li>
</ul>
```

### **4.2. Internal CSS**

در این روش، قوانین CSS داخل تگ `<style>` در بخش `<head>` نوشته می‌شوند.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <style>
        ul {
            list-style-type: circle;
        }
    </style>
</head>
<body>

    <ul>
        <li>Frontend</li>
        <li>Backend</li>
        <li>Database</li>
    </ul>

</body>
</html>
```

### **4.3. External CSS**

در این روش، CSS در یک فایل جداگانه نوشته می‌شود.

**فایل** `index.html`**:**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <ul class="skills">
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
    </ul>

</body>
</html>
```

**فایل** `style.css`**:**

```
.skills {
    list-style-type: square;
}
```

استفاده از External CSS برای پروژه‌های بزرگ و زمانی که چند صفحه از یک سبک مشترک استفاده می‌کنند، مناسب‌تر است.

## **5. Nested Unordered Lists (فهرست‌های تو در تو)**

گاهی لازم است یک آیتم از فهرست، خودش شامل یک فهرست دیگر باشد.

به این ساختار Nested List یا فهرست تو در تو گفته می‌شود.

برای ساخت آن، یک `<ul>` جدید را داخل تگ `<li>` مربوط به آیتم والد قرار می‌دهیم.

### **مثال ساده**

```
<ul>
    <li>Coffee</li>
    <li>
        Tea
        <ul>
            <li>Black Tea</li>
            <li>Green Tea</li>
        </ul>
    </li>
    <li>Milk</li>
</ul>
```

در این مثال:

- `Coffee` یک آیتم اصلی است.
    
- `Tea` یک آیتم اصلی است.
    
- `Black Tea` و `Green Tea` زیرمجموعه `Tea` هستند.
    
- `Milk` یک آیتم اصلی است.
    

### **ساختار تو در تو با چند سطح**

می‌توانیم چندین سطح از فهرست‌های تو در تو ایجاد کنیم.

```
<ul>
    <li>Programming
        <ul>
            <li>Frontend
                <ul>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </li>
            <li>Backend
                <ul>
                    <li>Python</li>
                    <li>PHP</li>
                </ul>
            </li>
        </ul>
    </li>
    <li>Database
        <ul>
            <li>MySQL</li>
            <li>MongoDB</li>
        </ul>
    </li>
</ul>
```

در این ساختار، فهرست‌ها چند سطح دارند و هر سطح زیرمجموعه یک آیتم در سطح بالاتر است.

**نکته مهم:** فهرست داخلی باید داخل `<li>` مربوط به آیتم والد قرار بگیرد، نه مستقیماً داخل `<ul>` والد.

### **تغییر نشانگر در سطوح مختلف**

می‌توانیم برای هر سطح از فهرست، نشانگر متفاوتی تعریف کنیم.

```
<style>
    .main-list {
        list-style-type: disc;
    }

    .main-list ul {
        list-style-type: circle;
    }

    .main-list ul ul {
        list-style-type: square;
    }
</style>

<ul class="main-list">
    <li>Frontend
        <ul>
            <li>HTML
                <ul>
                    <li>Elements</li>
                    <li>Attributes</li>
                </ul>
            </li>
            <li>CSS</li>
        </ul>
    </li>
</ul>
```

در این مثال:

- سطح اول از `disc` استفاده می‌کند.
    
- سطح دوم از `circle` استفاده می‌کند.
    
- سطح سوم از `square` استفاده می‌کند.
    

## **6. استفاده از عناصر HTML داخل List Item**

تگ `<li>` فقط برای نمایش متن ساده نیست؛ بلکه می‌تواند شامل سایر عناصر HTML نیز باشد.

برای مثال:

- Heading
    
- Paragraph
    
- Link
    
- Image
    
- Button
    
- سایر فهرست‌ها
    

### **مثال: استفاده از لینک**

```
<ul>
    <li>
        <a href="https://example.com">Visit Website</a>
    </li>
    <li>
        <a href="https://example.com/about">About Us</a>
    </li>
</ul>
```

### **مثال: استفاده از تصویر**

```
<ul>
    <li>
        <img src="html.png" alt="HTML Logo">
        HTML
    </li>
    <li>
        <img src="css.png" alt="CSS Logo">
        CSS
    </li>
</ul>
```

### **مثال: استفاده از توضیحات**

```
<ul>
    <li>
        <h3>HTML</h3>
        <p>HTML defines the structure of web pages.</p>
    </li>
    <li>
        <h3>CSS</h3>
        <p>CSS controls the appearance of web pages.</p>
    </li>
</ul>
```

این قابلیت باعث می‌شود بتوانیم ساختارهای پیچیده‌تری با فهرست‌ها ایجاد کنیم.

## **7. Horizontal Lists (فهرست‌های افقی)**

به‌صورت پیش‌فرض، آیتم‌های فهرست به شکل عمودی و زیر یکدیگر نمایش داده می‌شوند.

اما گاهی می‌خواهیم آیتم‌ها در کنار یکدیگر قرار بگیرند؛ برای مثال، هنگام ساخت منوی ناوبری (Navigation Menu).

برای این کار می‌توانیم از CSS استفاده کنیم.

### **7.1. ساخت منوی افقی با** `float`

در روش معرفی‌شده در W3Schools، از ویژگی `float: left` برای قرار دادن آیتم‌ها کنار یکدیگر استفاده می‌شود.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Horizontal List</title>

    <style>
        ul {
            list-style-type: none;
            margin: 0;
            padding: 0;
            overflow: hidden;
            background-color: #333;
        }

        li {
            float: left;
        }

        li a {
            display: block;
            color: white;
            text-align: center;
            padding: 16px;
            text-decoration: none;
        }

        li a:hover {
            background-color: #111;
        }
    </style>
</head>
<body>

    <ul>
        <li><a href="#home">Home</a></li>
        <li><a href="#news">News</a></li>
        <li><a href="#contact">Contact</a></li>
        <li><a href="#about">About</a></li>
    </ul>

</body>
</html>
```

**بررسی CSS:**

|ویژگی|کاربرد|
|---|---|
|`list-style-type: none`|حذف نشانگرهای فهرست|
|`margin: 0`|حذف فاصله خارجی پیش‌فرض|
|`padding: 0`|حذف فاصله داخلی پیش‌فرض|
|`overflow: hidden`|مدیریت محتوای شناور در روش استفاده‌شده|
|`background-color`|تعیین رنگ پس‌زمینه منو|
|`float: left`|قرار دادن آیتم‌ها در کنار یکدیگر|
|`display: block`|تبدیل لینک به یک ناحیه بلوکی|
|`color`|تعیین رنگ متن لینک|
|`text-align: center`|وسط‌چین کردن متن|
|`padding`|ایجاد فاصله داخلی|
|`text-decoration: none`|حذف خط زیر لینک|
|`:hover`|تعریف ظاهر لینک هنگام قرار گرفتن نشانگر ماوس روی آن|

### **7.2. ساخت منوی افقی با Flexbox**

امروزه برای ساخت منوهای افقی، استفاده از Flexbox معمولاً انتخاب مناسب‌تری نسبت به `float` است.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Flexbox Navigation</title>

    <style>
        ul {
            display: flex;
            list-style: none;
            margin: 0;
            padding: 0;
            background-color: #333;
        }

        li a {
            display: block;
            color: white;
            padding: 16px;
            text-decoration: none;
        }

        li a:hover {
            background-color: #111;
        }
    </style>
</head>
<body>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#news">News</a></li>
            <li><a href="#contact">Contact</a></li>
            <li><a href="#about">About</a></li>
        </ul>
    </nav>

</body>
</html>
```

در این روش:

- `display: flex` آیتم‌های فهرست را در یک ردیف قرار می‌دهد.
    
- `list-style: none` نشانگرها را حذف می‌کند.
    
- `padding` فضای داخلی لینک‌ها را تنظیم می‌کند.
    

### **7.3. ساخت منوی افقی با فاصله بین آیتم‌ها**

با استفاده از `gap` می‌توانیم فاصله بین آیتم‌های فهرست را مدیریت کنیم.

```
<style>
    ul {
        display: flex;
        list-style: none;
        gap: 24px;
        padding: 0;
    }
</style>

<ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#services">Services</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#contact">Contact</a></li>
</ul>
```

ویژگی `gap` فاصله بین آیتم‌ها را مشخص می‌کند و برخلاف استفاده از `margin` روی تک‌تک آیتم‌ها، مدیریت فاصله‌ها را ساده‌تر می‌کند.

## **8. نکات تکمیلی و پیشرفته**

### **8.1. تفاوت** `list-style` **و** `list-style-type`

هر دو ویژگی برای کنترل ظاهر نشانگرها استفاده می‌شوند، اما کاربرد آن‌ها یکسان نیست.

`list-style-type` فقط نوع نشانگر را مشخص می‌کند:

```
ul {
    list-style-type: square;
}
```

اما `list-style` یک ویژگی کوتاه‌نویسی (Shorthand) است که می‌تواند چند ویژگی مربوط به نشانگر فهرست را تنظیم کند.

```
ul {
    list-style: square inside;
}
```

ویژگی‌های قابل تنظیم از طریق `list-style` عبارت‌اند از:

- `list-style-type`: نوع نشانگر
    
- `list-style-position`: موقعیت نشانگر
    
- `list-style-image`: تصویر نشانگر
    

### **8.2. ویژگی** `list-style-position`

این ویژگی تعیین می‌کند نشانگر فهرست در چه موقعیتی نسبت به محتوای آیتم قرار بگیرد.

دو مقدار اصلی آن عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`outside`|نشانگر خارج از محدوده محتوای آیتم قرار می‌گیرد؛ مقدار پیش‌فرض|
|`inside`|نشانگر در داخل محدوده محتوای آیتم قرار می‌گیرد|

مثال:

```
<style>
    .outside {
        list-style-position: outside;
    }

    .inside {
        list-style-position: inside;
    }
</style>

<h3>Outside</h3>
<ul class="outside">
    <li>HTML is used to structure web pages.</li>
    <li>CSS is used to style web pages.</li>
</ul>

<h3>Inside</h3>
<ul class="inside">
    <li>HTML is used to structure web pages.</li>
    <li>CSS is used to style web pages.</li>
</ul>
```

در آیتم‌هایی که متن آن‌ها چند خط می‌شود، تفاوت این دو مقدار بهتر قابل مشاهده است.

### **8.3. استفاده از تصویر به‌عنوان نشانگر**

با `list-style-image` می‌توانیم به‌جای نشانگرهای معمولی از تصویر استفاده کنیم.

```
<style>
    ul {
        list-style-image: url("marker.png");
    }
</style>

<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

در این مثال، تصویر `marker.png` به‌عنوان نشانگر آیتم‌ها استفاده می‌شود.

**نکته:** کنترل اندازه و موقعیت تصویر نشانگر با `list-style-image` محدود است. برای طراحی نشانگرهای سفارشی با کنترل بیشتر می‌توان از pseudo-elementهایی مانند `::before` استفاده کرد.

### **8.4. ساخت نشانگر سفارشی با** `::before`

```
<style>
    ul {
        list-style: none;
        padding: 0;
    }

    li::before {
        content: "✓";
        color: green;
        margin-right: 10px;
    }
</style>

<ul>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ul>
```

در این مثال:

- `list-style: none` نشانگر پیش‌فرض را حذف می‌کند.
    
- `::before` یک محتوای مجازی قبل از متن هر آیتم ایجاد می‌کند.
    
- `content` محتوای نشانگر سفارشی را مشخص می‌کند.
    
- `margin-right` فاصله نشانگر تا متن را تنظیم می‌کند.
    

### **8.5. ساخت فهرست راست‌چین برای زبان فارسی**

برای نمایش درست فهرست‌های فارسی می‌توانیم از ویژگی `direction` استفاده کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">

    <style>
        ul {
            direction: rtl;
            list-style-type: disc;
        }
    </style>
</head>
<body>

    <h2>مهارت‌های موردنیاز</h2>

    <ul>
        <li>یادگیری HTML</li>
        <li>یادگیری CSS</li>
        <li>یادگیری JavaScript</li>
    </ul>

</body>
</html>
```

ویژگی‌های مهم:

- `lang="fa"` زبان سند را فارسی معرفی می‌کند.
    
- `dir="rtl"` جهت نوشتار را راست به چپ تعیین می‌کند.
    
- `direction: rtl` جهت نمایش فهرست را تنظیم می‌کند.
    

### **8.6. استفاده از فهرست برای ساخت Navigation**

برای ساخت منوی ناوبری بهتر است فهرست را داخل عنصر معنایی `<nav>` قرار دهیم.

```
<nav aria-label="Main Navigation">
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/blog">Blog</a></li>
        <li><a href="/services">Services</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>
```

استفاده از `<nav>` باعث می‌شود مرورگرها و فناوری‌های کمکی بتوانند بخش ناوبری صفحه را بهتر تشخیص دهند.

ویژگی `aria-label` نیز برای معرفی نام این بخش به فناوری‌های کمکی مانند Screen Reader استفاده می‌شود.

## **9. Common Mistakes (اشتباهات رایج)**

### **اشتباه 1: استفاده از** `<li>` **خارج از فهرست**

کد نامناسب:

```
<li>HTML</li>
<li>CSS</li>
```

کد صحیح:

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

تگ `<li>` باید درون یک فهرست معتبر مانند `<ul>` یا `<ol>` قرار بگیرد.

### **اشتباه 2: استفاده از** `<ul>` **برای هر آیتم**

کد نامناسب:

```
<ul>
    <li>HTML</li>
</ul>

<ul>
    <li>CSS</li>
</ul>
```

اگر آیتم‌ها به یک فهرست تعلق دارند، بهتر است همگی در یک `<ul>` قرار بگیرند.

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

### **اشتباه 3: قرار دادن فهرست داخلی خارج از** `<li>`

کد نامناسب:

```
<ul>
    <li>Programming</li>
    <ul>
        <li>Python</li>
    </ul>
</ul>
```

کد صحیح:

```
<ul>
    <li>Programming
        <ul>
            <li>Python</li>
        </ul>
    </li>
</ul>
```

### **اشتباه 4: استفاده از** `<br>` **برای ساخت فهرست**

کد نامناسب:

```
HTML<br>
CSS<br>
JavaScript
```

کد صحیح:

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

وقتی داده‌ها ماهیت فهرستی دارند، استفاده از عناصر معنایی فهرست بهتر از جدا کردن متن‌ها با `<br>` است.

### **اشتباه 5: حذف نشانگر بدون توجه به ساختار**

حذف نشانگر با `list-style: none` در طراحی منوها رایج است؛ اما نباید به این دلیل ساختار معنایی فهرست را حذف کنیم.

حتی اگر نشانگرها نمایش داده نشوند، استفاده از `<ul>` و `<li>` برای گروه‌بندی آیتم‌های مرتبط همچنان مفید است.

### **اشتباه 6: استفاده از** `float` **برای تمام چیدمان‌ها**

`float` در روش قدیمی ساخت منوهای افقی کاربرد داشته است، اما برای چیدمان‌های جدید معمولاً Flexbox یا Grid انتخاب مناسب‌تری هستند.

## **10. Key Notes (نکات کلیدی)**

- برای ایجاد فهرست نامرتب از `<ul>` استفاده می‌کنیم.
    
- هر آیتم فهرست با `<li>` تعریف می‌شود.
    
- نشانگر پیش‌فرض فهرست نامرتب `disc` است.
    
- ویژگی `list-style-type` برای تغییر نوع نشانگر استفاده می‌شود.
    
- مقادیر اصلی `list-style-type` شامل `disc`، `circle`، `square` و `none` هستند.
    
- برای ایجاد فهرست تو در تو، یک فهرست جدید را داخل `<li>` والد قرار می‌دهیم.
    
- آیتم‌های `<li>` می‌توانند شامل عناصر HTML دیگری مانند لینک، تصویر و پاراگراف باشند.
    
- برای ساخت منوی افقی می‌توان از `float` یا Flexbox استفاده کرد.
    
- برای طراحی منوهای جدید، Flexbox معمولاً گزینه مناسب‌تری است.
    
- حذف نشانگرهای فهرست به معنای حذف ساختار معنایی آن نیست.
    
- برای ساخت منوی ناوبری بهتر است از `<nav>` استفاده کنیم.
    

## **11. Glossary (واژه‌نامه)**

|اصطلاح|معنی|
|---|---|
|List|فهرست|
|Unordered List|فهرست نامرتب|
|Ordered List|فهرست مرتب|
|List Item|آیتم فهرست|
|Bullet|نشانگر فهرست|
|Marker|علامت یا نشانگر|
|Nested List|فهرست تو در تو|
|Horizontal List|فهرست افقی|
|Navigation Menu|منوی ناوبری|
|Navigation|ناوبری|
|List Style|سبک فهرست|
|Shorthand Property|ویژگی کوتاه‌نویسی|
|Flexbox|سیستم چیدمان انعطاف‌پذیر|
|Float|شناور کردن عنصر|
|Pseudo-element|شبه‌عنصر|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Semantic HTML|HTML معنایی|

## **12. Exercises (تمرین‌ها)**

### **تمرین 1: ساخت فهرست ساده**

یک فهرست نامرتب با 5 زبان برنامه‌نویسی ایجاد کنید.

شرایط:

- از `<ul>` استفاده کنید.
    
- هر زبان باید یک `<li>` مستقل داشته باشد.
    

### **تمرین 2: تغییر نشانگرها**

یک فهرست شامل 4 مهارت بسازید و آن را در 4 حالت نمایش دهید:

- `disc`
    
- `circle`
    
- `square`
    
- `none`
    

### **تمرین 3: فهرست تو در تو**

یک فهرست برای دسته‌بندی فناوری‌های برنامه‌نویسی ایجاد کنید.

ساختار موردنظر:

```
Programming
├── Frontend
│   ├── HTML
│   ├── CSS
│   └── JavaScript
└── Backend
    ├── Python
    ├── PHP
    └── Node.js
```

### **تمرین 4: استفاده از عناصر HTML در فهرست**

یک فهرست ایجاد کنید که هر آیتم شامل موارد زیر باشد:

- یک عنوان با `<h3>`
    
- یک پاراگراف با `<p>`
    
- یک لینک با `<a>`
    

### **تمرین 5: ساخت منوی افقی**

یک منوی ناوبری با 4 گزینه بسازید:

- Home
    
- About
    
- Services
    
- Contact
    

شرایط:

- نشانگرهای فهرست حذف شوند.
    
- آیتم‌ها افقی باشند.
    
- لینک‌ها رنگ سفید داشته باشند.
    
- پس‌زمینه منو تیره باشد.
    
- هنگام Hover رنگ پس‌زمینه لینک تغییر کند.
    

### **تمرین 6: استفاده از Flexbox**

تمرین قبل را این بار با `display: flex` پیاده‌سازی کنید.

شرایط:

- از `float` استفاده نکنید.
    
- بین آیتم‌ها فاصله مشخصی وجود داشته باشد.
    
- نشانگرهای فهرست حذف شوند.
    

### **تمرین 7: فهرست فارسی**

یک فهرست راست‌چین با 5 مهارت برنامه‌نویسی ایجاد کنید.

شرایط:

- زبان سند فارسی باشد.
    
- جهت صفحه RTL باشد.
    
- نشانگرها دایره توپر باشند.
    

### **تمرین 8: نشانگر سفارشی**

یک فهرست ایجاد کنید که به‌جای Bullet معمولی، از علامت `✓` استفاده کند.

شرایط:

- نشانگر پیش‌فرض حذف شود.
    
- از `::before` استفاده کنید.
    
- رنگ نشانگر سبز باشد.
    

### **تمرین 9: فهرست چندسطحی**

یک فهرست برای ساختار یک وب‌سایت ایجاد کنید.

ساختار پیشنهادی:

```
Website
├── Pages
│   ├── Home
│   ├── About
│   └── Contact
├── Assets
│   ├── Images
│   ├── CSS
│   └── JavaScript
└── Components
    ├── Header
    ├── Footer
    └── Sidebar
```

### **تمرین 10: ترکیب HTML و CSS**

یک فهرست از محصولات فروشگاه بسازید.

شرایط:

- هر محصول یک آیتم مستقل باشد.
    
- نام محصول با `<h3>` نمایش داده شود.
    
- توضیحات محصول با `<p>` نمایش داده شود.
    
- برای هر محصول یک لینک جزئیات قرار دهید.
    
- نشانگرهای پیش‌فرض حذف شوند.
    
- برای هر آیتم فاصله داخلی و پس‌زمینه مناسب تعریف کنید.
    

## **13. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<ul>
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>C++</li>
    <li>PHP</li>
</ul>
```

### **پاسخ تمرین 2**

```
<h3>Disc</h3>
<ul style="list-style-type: disc;">
    <li>HTML</li>
    <li>CSS</li>
</ul>

<h3>Circle</h3>
<ul style="list-style-type: circle;">
    <li>HTML</li>
    <li>CSS</li>
</ul>

<h3>Square</h3>
<ul style="list-style-type: square;">
    <li>HTML</li>
    <li>CSS</li>
</ul>

<h3>None</h3>
<ul style="list-style-type: none;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

### **پاسخ تمرین 3**

```
<ul>
    <li>Programming
        <ul>
            <li>Frontend
                <ul>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </li>

            <li>Backend
                <ul>
                    <li>Python</li>
                    <li>PHP</li>
                    <li>Node.js</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>
```

### **پاسخ تمرین 4**

```
<ul>
    <li>
        <h3>HTML</h3>
        <p>HTML is used to structure web pages.</p>
        <a href="#html">Learn HTML</a>
    </li>

    <li>
        <h3>CSS</h3>
        <p>CSS is used to style web pages.</p>
        <a href="#css">Learn CSS</a>
    </li>

    <li>
        <h3>JavaScript</h3>
        <p>JavaScript adds interactivity to web pages.</p>
        <a href="#javascript">Learn JavaScript</a>
    </li>
</ul>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Navigation Menu</title>

    <style>
        ul {
            list-style: none;
            margin: 0;
            padding: 0;
            display: flex;
            background-color: #333;
        }

        li a {
            display: block;
            color: white;
            padding: 16px;
            text-decoration: none;
        }

        li a:hover {
            background-color: #111;
        }
    </style>
</head>
<body>

    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

</body>
</html>
```

### **پاسخ تمرین 6**

```
<style>
    ul {
        display: flex;
        list-style: none;
        gap: 20px;
        padding: 0;
    }

    li {
        background-color: #eee;
        padding: 12px;
    }
</style>

<ul>
    <li>Home</li>
    <li>About</li>
    <li>Services</li>
    <li>Contact</li>
</ul>
```

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">

    <style>
        ul {
            direction: rtl;
            list-style-type: disc;
        }
    </style>
</head>
<body>

    <h2>مهارت‌های برنامه‌نویسی</h2>

    <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
        <li>Python</li>
        <li>PHP</li>
    </ul>

</body>
</html>
```

### **پاسخ تمرین 8**

```
<style>
    ul {
        list-style: none;
        padding: 0;
    }

    li::before {
        content: "✓";
        color: green;
        margin-right: 10px;
    }
</style>

<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### **پاسخ تمرین 9**

```
<ul>
    <li>Website
        <ul>
            <li>Pages
                <ul>
                    <li>Home</li>
                    <li>About</li>
                    <li>Contact</li>
                </ul>
            </li>

            <li>Assets
                <ul>
                    <li>Images</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </li>

            <li>Components
                <ul>
                    <li>Header</li>
                    <li>Footer</li>
                    <li>Sidebar</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product List</title>

    <style>
        ul {
            list-style: none;
            padding: 0;
        }

        li {
            background-color: #f2f2f2;
            padding: 16px;
            margin-bottom: 12px;
            border-radius: 8px;
        }

        h3 {
            margin-top: 0;
        }

        a {
            color: blue;
            text-decoration: none;
        }
    </style>
</head>
<body>

    <h1>Products</h1>

    <ul>
        <li>
            <h3>Laptop</h3>
            <p>A powerful laptop for programming.</p>
            <a href="#laptop">View Details</a>
        </li>

        <li>
            <h3>Keyboard</h3>
            <p>A mechanical keyboard for developers.</p>
            <a href="#keyboard">View Details</a>
        </li>

        <li>
            <h3>Mouse</h3>
            <p>An ergonomic mouse for daily work.</p>
            <a href="#mouse">View Details</a>
        </li>
    </ul>

</body>
</html>
```

## **14. Mini Project (پروژه کوچک)**

**عنوان پروژه: ساخت منوی ناوبری و فهرست دسته‌بندی وب‌سایت**

هدف پروژه، ساخت یک صفحه HTML است که در آن از فهرست نامرتب برای ایجاد منوی ناوبری و دسته‌بندی مطالب استفاده شود.

### **بخش اول: Navigation Menu**

یک منوی افقی با گزینه‌های زیر ایجاد کنید:

- Home
    
- Tutorials
    
- Projects
    
- About
    
- Contact
    

الزامات:

- از `<nav>` استفاده کنید.
    
- ساختار منو با `<ul>` و `<li>` باشد.
    
- منو با Flexbox طراحی شود.
    
- نشانگرهای پیش‌فرض حذف شوند.
    
- برای لینک‌ها حالت Hover تعریف شود.
    

### **بخش دوم: Categories**

یک فهرست دسته‌بندی برای محتوای آموزشی بسازید.

دسته‌بندی‌ها:

- Frontend
    
    - HTML
        
    - CSS
        
    - JavaScript
        
    
- Backend
    
    - Python
        
    - PHP
        
    - Node.js
        
    
- Database
    
    - MySQL
        
    - MongoDB
        
    

الزامات:

- از Nested Lists استفاده کنید.
    
- برای سطوح مختلف نشانگرهای متفاوت در نظر بگیرید.
    
- ساختار HTML معتبر باشد.
    

### **بخش سوم: Featured Topics**

یک فهرست از موضوعات منتخب ایجاد کنید.

الزامات:

- هر آیتم شامل عنوان و توضیح باشد.
    
- برای هر آیتم یک لینک قرار دهید.
    
- با CSS ظاهر آیتم‌ها را طراحی کنید.
    
- از نشانگر سفارشی استفاده کنید.
    

## **15. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. فهرست نامرتب (Unordered List) چیست؟
    
2. برای ساخت فهرست نامرتب از چه تگی استفاده می‌کنیم؟
    
3. کاربرد تگ `<li>` چیست؟
    
4. تفاوت `<ul>` و `<ol>` چیست؟
    
5. نشانگر پیش‌فرض `<ul>` چیست؟
    
6. ویژگی `list-style-type` چه کاربردی دارد؟
    
7. مقدار `disc` چه شکلی ایجاد می‌کند؟
    
8. تفاوت `circle` و `disc` چیست؟
    
9. مقدار `square` چه نوع نشانگری ایجاد می‌کند؟
    
10. مقدار `none` چه تغییری در فهرست ایجاد می‌کند؟
    
11. Nested List چیست؟
    
12. چگونه یک فهرست تو در تو ایجاد می‌کنیم؟
    
13. آیا می‌توان داخل `<li>` از تگ `<a>` استفاده کرد؟
    
14. آیا یک `<li>` می‌تواند شامل تصویر و پاراگراف باشد؟
    
15. چگونه یک فهرست عمودی را به فهرست افقی تبدیل می‌کنیم؟
    
16. ویژگی `float: left` چه کاربردی دارد؟
    
17. چرا برای ساخت منوهای جدید معمولاً Flexbox پیشنهاد می‌شود؟
    
18. ویژگی `list-style-position` چه کاربردی دارد؟
    
19. تفاوت `inside` و `outside` چیست؟
    
20. ویژگی `list-style-image` چه کاری انجام می‌دهد؟
    
21. چگونه با `::before` نشانگر سفارشی ایجاد می‌کنیم؟
    
22. چرا بهتر است منوی ناوبری داخل `<nav>` قرار بگیرد؟
    
23. آیا حذف نشانگرها با `list-style: none` ساختار معنایی فهرست را از بین می‌برد؟
    
24. برای نمایش صحیح فهرست فارسی چه ویژگی‌هایی می‌توان استفاده کرد؟
    
25. چرا نباید برای ساخت فهرست از چند خط متن و `<br>` به‌جای `<ul>` و `<li>` استفاده کنیم؟
    

## **16. Summary (جمع‌بندی)**

در این فصل با فهرست‌های نامرتب در HTML آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- `<ul>` برای تعریف فهرست نامرتب استفاده می‌شود.
    
- `<li>` برای تعریف آیتم‌های فهرست استفاده می‌شود.
    
- نشانگر پیش‌فرض فهرست نامرتب `disc` است.
    
- با `list-style-type` می‌توان نشانگرها را به `disc`، `circle`، `square` یا `none` تغییر داد.
    
- با قرار دادن یک فهرست داخل `<li>` می‌توان Nested List ایجاد کرد.
    
- آیتم‌های فهرست می‌توانند شامل عناصر HTML دیگری باشند.
    
- با CSS می‌توان فهرست‌های افقی و منوهای ناوبری ایجاد کرد.
    
- Flexbox یکی از روش‌های مناسب برای ساخت منوهای افقی است.
    
- با `list-style-position` و `list-style-image` می‌توان ظاهر نشانگرها را بیشتر کنترل کرد.
    
- با `::before` می‌توان نشانگرهای سفارشی ایجاد کرد.
    

---