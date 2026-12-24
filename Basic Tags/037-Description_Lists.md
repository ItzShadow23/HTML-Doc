# **فصل 37 - HTML Description Lists (فهرست‌های توضیحی)**

## **1. مقدمه**

در HTML سه نوع اصلی فهرست وجود دارد:

- **Unordered List:** فهرست نامرتب با تگ `<ul>`
    
- **Ordered List:** فهرست مرتب با تگ `<ol>`
    
- **Description List:** فهرست توضیحی با تگ `<dl>`
    

در فصل‌های قبل با دو نوع اول آشنا شدیم. در این فصل نوع سوم، یعنی **فهرست توضیحی (Description List)** را بررسی می‌کنیم.

از فهرست توضیحی برای نمایش مجموعه‌ای از اصطلاحات (Terms) و توضیحات مربوط به آن‌ها استفاده می‌شود.

برای مثال:

- واژه‌نامه اصطلاحات برنامه‌نویسی
    
- فرهنگ لغت
    
- توضیح ویژگی‌های یک محصول
    
- مشخصات فنی یک دستگاه
    
- پرسش و پاسخ‌های کوتاه
    
- نام و توضیحات بخش‌های مختلف یک سیستم
    

در فهرست توضیحی، برخلاف فهرست‌های مرتب و نامرتب، معمولاً از شماره یا Bullet استفاده نمی‌شود؛ بلکه هر اصطلاح همراه با توضیح آن نمایش داده می‌شود.

## **2. تگ‌های اصلی Description List**

برای ایجاد فهرست توضیحی از 3 تگ اصلی استفاده می‌کنیم:

|تگ|نام|کاربرد|
|---|---|---|
|`<dl>`|Description List|تعریف محدوده فهرست توضیحی|
|`<dt>`|Description Term|تعریف اصطلاح یا عنوان|
|`<dd>`|Description Details|ارائه توضیح مربوط به اصطلاح|

### **2.1. تگ** `<dl>`

تگ `<dl>` محدوده یک فهرست توضیحی را مشخص می‌کند.

تمام اصطلاحات و توضیحات مربوط به آن‌ها درون این تگ قرار می‌گیرند.

```
<dl>
    ...
</dl>
```

### **2.2. تگ** `<dt>`

تگ `<dt>` برای تعریف یک اصطلاح، عنوان یا نام استفاده می‌شود.

```
<dt>HTML</dt>
```

در این مثال، `HTML` یک اصطلاح است که قرار است توضیح داده شود.

### **2.3. تگ** `<dd>`

تگ `<dd>` برای ارائه توضیحات مربوط به اصطلاحی که در `<dt>` تعریف شده است، استفاده می‌شود.

```
<dd>A markup language used to structure web pages.</dd>
```

مرورگر به‌صورت پیش‌فرض محتوای `<dd>` را با فاصله‌ای از سمت چپ نمایش می‌دهد تا تفاوت آن با اصطلاح مشخص باشد.

## **3. ساختار کلی Description List**

ساختار پایه یک فهرست توضیحی به شکل زیر است:

```
<dl>
    <dt>Term</dt>
    <dd>Description of the term</dd>
</dl>
```

در این ساختار:

- `<dl>` فهرست توضیحی را ایجاد می‌کند.
    
- `<dt>` اصطلاح موردنظر را مشخص می‌کند.
    
- `<dd>` توضیح مربوط به آن اصطلاح را ارائه می‌دهد.
    

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Description List</title>
</head>
<body>

    <h1>Drinks</h1>

    <dl>
        <dt>Coffee</dt>
        <dd>Black hot drink</dd>

        <dt>Milk</dt>
        <dd>White cold drink</dd>
    </dl>

</body>
</html>
```

در این مثال:

- `Coffee` یک اصطلاح است.
    
- `Black hot drink` توضیح مربوط به Coffee است.
    
- `Milk` اصطلاح دوم است.
    
- `White cold drink` توضیح مربوط به Milk است.
    

مرورگر توضیحات را به‌صورت پیش‌فرض کمی به داخل منتقل می‌کند.

## **4. چند توضیح برای یک اصطلاح**

هر اصطلاح می‌تواند بیش از یک توضیح داشته باشد.

برای این کار چند تگ `<dd>` را بعد از یک `<dt>` قرار می‌دهیم.

### **مثال**

```
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dd>A standard markup language for web pages.</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
    <dd>A language used to style HTML documents.</dd>
</dl>
```

در این مثال:

- HTML دو توضیح دارد.
    
- CSS نیز دو توضیح دارد.
    
- هر دو توضیح به اصطلاحی مربوط هستند که قبل از آن‌ها تعریف شده است.
    

این ساختار برای زمانی مناسب است که یک اصطلاح به چند روش نیاز به توضیح داشته باشد.

## **5. چند اصطلاح برای یک توضیح**

گاهی یک توضیح به چند اصطلاح مرتبط است.

در این شرایط می‌توانیم چند `<dt>` را قبل از یک `<dd>` قرار دهیم.

### **مثال**

```
<dl>
    <dt>HTML</dt>
    <dt>HyperText Markup Language</dt>
    <dd>A markup language used to structure web pages.</dd>
</dl>
```

در این مثال:

- `HTML` یک اصطلاح است.
    
- `HyperText Markup Language` نام کامل آن است.
    
- توضیح بعدی به این اصطلاحات مربوط می‌شود.
    

**نکته:** در Description List رابطه بین اصطلاحات و توضیحات مهم است. بنابراین باید ترتیب عناصر را طوری تنظیم کنیم که ارتباط آن‌ها واضح باشد.

## **6. استفاده از عناصر HTML داخل Description List**

تگ‌های `<dt>` و `<dd>` فقط به متن ساده محدود نیستند و می‌توانند شامل عناصر HTML دیگری باشند.

برای مثال:

- Heading
    
- Paragraph
    
- Link
    
- Strong
    
- Emphasis
    
- سایر عناصر محتوایی مجاز
    

### **مثال: استفاده از Heading**

```
<dl>
    <dt>
        <h3>HTML</h3>
    </dt>

    <dd>
        <p>HTML defines the structure of web pages.</p>
    </dd>

    <dt>
        <h3>CSS</h3>
    </dt>

    <dd>
        <p>CSS controls the appearance of web pages.</p>
    </dd>
</dl>
```

### **مثال: استفاده از لینک**

```
<dl>
    <dt>HTML</dt>
    <dd>
        Learn more about
        <a href="#html">HTML</a>.
    </dd>

    <dt>CSS</dt>
    <dd>
        Learn more about
        <a href="#css">CSS</a>.
    </dd>
</dl>
```

### **مثال: استفاده از متن تأکیدی**

```
<dl>
    <dt>Frontend Development</dt>
    <dd>
        Focuses on the <strong>user interface</strong>
        and user interaction.
    </dd>

    <dt>Backend Development</dt>
    <dd>
        Focuses on <em>server-side logic</em>
        and data processing.
    </dd>
</dl>
```

## **7. استفاده از Description List برای واژه‌نامه**

یکی از کاربردهای رایج Description List ساخت واژه‌نامه (Glossary) است.

در واژه‌نامه، هر اصطلاح همراه با تعریف آن نمایش داده می‌شود.

### **مثال**

```
<h1>Programming Glossary</h1>

<dl>
    <dt>HTML</dt>
    <dd>
        A markup language used to define the structure
        of web pages.
    </dd>

    <dt>CSS</dt>
    <dd>
        A stylesheet language used to control the
        appearance of web pages.
    </dd>

    <dt>JavaScript</dt>
    <dd>
        A programming language used to add interactivity
        to web pages.
    </dd>

    <dt>DOM</dt>
    <dd>
        Document Object Model, a programming interface
        for HTML and XML documents.
    </dd>
</dl>
```

این روش برای ساخت بخش Glossary در مستندات آموزشی و پروژه‌های برنامه‌نویسی بسیار کاربردی است.

## **8. استفاده از Description List برای مشخصات محصول**

می‌توانیم از Description List برای نمایش ویژگی‌ها و مشخصات یک محصول استفاده کنیم.

### **مثال**

```
<h2>Product Specifications</h2>

<dl>
    <dt>Product Name</dt>
    <dd>MacBook Pro</dd>

    <dt>Processor</dt>
    <dd>Apple Silicon</dd>

    <dt>Memory</dt>
    <dd>16 GB</dd>

    <dt>Storage</dt>
    <dd>512 GB SSD</dd>

    <dt>Operating System</dt>
    <dd>macOS</dd>
</dl>
```

در این مثال:

- عنوان هر ویژگی داخل `<dt>` قرار گرفته است.
    
- مقدار آن ویژگی داخل `<dd>` قرار گرفته است.
    

## **9. استفاده از Description List برای FAQ**

از Description List می‌توان برای نمایش پرسش‌ها و پاسخ‌های ساده نیز استفاده کرد.

در این ساختار:

- پرسش در `<dt>` قرار می‌گیرد.
    
- پاسخ در `<dd>` قرار می‌گیرد.
    

### **مثال**

```
<h1>Frequently Asked Questions</h1>

<dl>
    <dt>What is HTML?</dt>
    <dd>
        HTML is a markup language used to structure web pages.
    </dd>

    <dt>What is CSS?</dt>
    <dd>
        CSS is used to style HTML elements.
    </dd>

    <dt>What is JavaScript?</dt>
    <dd>
        JavaScript is used to add interactivity to web pages.
    </dd>
</dl>
```

**نکته:** اگر هدف ساخت پرسش و پاسخ‌های باز و بسته‌شونده باشد، عنصر `<details>` و `<summary>` نیز گزینه مناسبی است. اما برای نمایش ساده اصطلاح و توضیح، Description List انتخاب مناسبی خواهد بود.

## **10. گروه‌بندی اصطلاحات و توضیحات با** `<div>`

در HTML می‌توانیم برای گروه‌بندی هر مجموعه از اصطلاح و توضیحات آن از `<div>` استفاده کنیم.

این روش به‌خصوص زمانی مفید است که بخواهیم هر گروه را جداگانه با CSS طراحی کنیم.

### **مثال**

```
<dl>
    <div>
        <dt>HTML</dt>
        <dd>Defines the structure of web pages.</dd>
    </div>

    <div>
        <dt>CSS</dt>
        <dd>Defines the appearance of web pages.</dd>
    </div>

    <div>
        <dt>JavaScript</dt>
        <dd>Adds interactivity to web pages.</dd>
    </div>
</dl>
```

در این ساختار:

- `<dl>` محدوده کلی فهرست را مشخص می‌کند.
    
- هر `<div>` یک گروه از اصطلاح و توضیحات مرتبط را نگه می‌دارد.
    
- `<dt>` اصطلاح را مشخص می‌کند.
    
- `<dd>` توضیح اصطلاح را ارائه می‌دهد.
    

**نکته:** استفاده از `<div>` برای گروه‌بندی این عناصر در HTML معتبر است؛ اما نباید هر عنصر دلخواهی را بدون توجه به ساختار معنایی داخل `<dl>` قرار دهیم.

## **11. استایل‌دهی Description List با CSS**

مرورگر برای Description List ظاهر پیش‌فرضی در نظر می‌گیرد؛ اما می‌توانیم با CSS ظاهر آن را تغییر دهیم.

### **11.1. تغییر ظاهر اصطلاح و توضیحات**

```
<style>
    dt {
        font-weight: bold;
        color: #333;
    }

    dd {
        margin-left: 20px;
        color: #666;
    }
</style>

<dl>
    <dt>HTML</dt>
    <dd>A markup language for web pages.</dd>

    <dt>CSS</dt>
    <dd>A stylesheet language for web pages.</dd>
</dl>
```

در این مثال:

- `font-weight: bold` اصطلاحات را ضخیم نمایش می‌دهد.
    
- `color` رنگ متن را مشخص می‌کند.
    
- `margin-left` فاصله توضیحات از سمت چپ را تنظیم می‌کند.
    

### **11.2. ایجاد فاصله بین گروه‌ها**

```
<style>
    dt {
        font-weight: bold;
        margin-top: 16px;
    }

    dd {
        margin-left: 20px;
        margin-bottom: 8px;
    }
</style>

<dl>
    <dt>HTML</dt>
    <dd>Defines the structure of web pages.</dd>

    <dt>CSS</dt>
    <dd>Controls the visual appearance of web pages.</dd>

    <dt>JavaScript</dt>
    <dd>Adds dynamic behavior to web pages.</dd>
</dl>
```

### **11.3. طراحی هر گروه با استفاده از** `<div>`

```
<style>
    dl {
        margin: 0;
    }

    dl div {
        background-color: #f2f2f2;
        padding: 16px;
        margin-bottom: 12px;
        border-radius: 8px;
    }

    dt {
        font-weight: bold;
        margin-bottom: 8px;
    }

    dd {
        margin: 0;
    }
</style>

<dl>
    <div>
        <dt>HTML</dt>
        <dd>Defines the structure of web pages.</dd>
    </div>

    <div>
        <dt>CSS</dt>
        <dd>Controls the appearance of web pages.</dd>
    </div>

    <div>
        <dt>JavaScript</dt>
        <dd>Adds interactivity to web pages.</dd>
    </div>
</dl>
```

در این روش، هر گروه به‌صورت یک بخش مستقل طراحی می‌شود.

### **11.4. ساخت Description List با CSS Grid**

یکی از روش‌های مناسب برای نمایش مشخصات و ویژگی‌های محصولات، استفاده از CSS Grid است.

```
<style>
    dl {
        display: grid;
        grid-template-columns: 150px 1fr;
        gap: 12px;
    }

    dt {
        font-weight: bold;
    }

    dd {
        margin: 0;
    }
</style>

<dl>
    <dt>Product</dt>
    <dd>Laptop</dd>

    <dt>Processor</dt>
    <dd>Intel Core i7</dd>

    <dt>Memory</dt>
    <dd>16 GB</dd>

    <dt>Storage</dt>
    <dd>512 GB SSD</dd>
</dl>
```

در این مثال:

- `display: grid` ساختار Grid را فعال می‌کند.
    
- `grid-template-columns` دو ستون ایجاد می‌کند.
    
- ستون اول برای اصطلاحات است.
    
- ستون دوم برای توضیحات است.
    
- `gap` فاصله بین خانه‌های Grid را تنظیم می‌کند.
    
- `margin: 0` فاصله پیش‌فرض `<dd>` را حذف می‌کند.
    

### **11.5. طراحی واکنش‌گرا با CSS Grid**

می‌توانیم با استفاده از `minmax()` و `auto-fit` ساختاری ایجاد کنیم که با اندازه صفحه سازگار شود.

```
<style>
    dl {
        display: grid;
        grid-template-columns: repeat(
            auto-fit,
            minmax(250px, 1fr)
        );
        gap: 16px;
    }

    dl div {
        padding: 16px;
        background-color: #f2f2f2;
        border-radius: 8px;
    }

    dt {
        font-weight: bold;
        margin-bottom: 8px;
    }

    dd {
        margin: 0;
    }
</style>

<dl>
    <div>
        <dt>HTML</dt>
        <dd>Defines page structure.</dd>
    </div>

    <div>
        <dt>CSS</dt>
        <dd>Styles page elements.</dd>
    </div>

    <div>
        <dt>JavaScript</dt>
        <dd>Adds page interactivity.</dd>
    </div>
</dl>
```

در این روش، تعداد ستون‌ها با توجه به فضای موجود تغییر می‌کند.

## **12. تفاوت Description List با Table**

گاهی ممکن است برای نمایش اطلاعاتی مانند مشخصات محصول، بین Description List و Table تردید داشته باشیم.

هر دو می‌توانند اطلاعات ساختاریافته نمایش دهند، اما کاربرد معنایی آن‌ها متفاوت است.

|ویژگی|Description List|Table|
|---|---|---|
|تگ اصلی|`<dl>`|`<table>`|
|ساختار|اصطلاح و توضیح|ردیف و ستون|
|کاربرد|تعریف و توصیف اطلاعات|داده‌های جدولی|
|ارتباط اطلاعات|Term و Description|Row و Column|
|مثال|واژه‌نامه|جدول قیمت‌ها|

### **چه زمانی از Description List استفاده کنیم؟**

وقتی اطلاعات به شکل یک عنوان و توضیح یا مقدار مرتبط با آن هستند.

```
<dl>
    <dt>Username</dt>
    <dd>developer01</dd>

    <dt>Email</dt>
    <dd>user@example.com</dd>
</dl>
```

### **چه زمانی از Table استفاده کنیم؟**

وقتی اطلاعات در قالب ردیف‌ها و ستون‌های مرتبط با یکدیگر قرار می‌گیرند.

```
<table>
    <tr>
        <th>Product</th>
        <th>Price</th>
    </tr>

    <tr>
        <td>Laptop</td>
        <td>1200</td>
    </tr>

    <tr>
        <td>Keyboard</td>
        <td>80</td>
    </tr>
</table>
```

**نکته:** فقط به دلیل ظاهر دو ستونی اطلاعات نباید از Table استفاده کنیم. انتخاب عنصر باید بر اساس مفهوم و ارتباط داده‌ها باشد.

## **13. Accessibility و نکات معنایی**

### **13.1. استفاده درست از** `<dl>`

از Description List برای اطلاعاتی استفاده کنید که واقعاً رابطه اصطلاح و توضیح دارند.

نمونه مناسب:

```
<dl>
    <dt>HTTP</dt>
    <dd>HyperText Transfer Protocol.</dd>

    <dt>DNS</dt>
    <dd>Domain Name System.</dd>
</dl>
```

### **13.2. ترتیب عناصر**

در ساختار معمول، اصطلاح یا اصطلاحات با `<dt>` تعریف می‌شوند و توضیحات مرتبط با آن‌ها در `<dd>` قرار می‌گیرند.

```
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language.</dd>
</dl>
```

### **13.3. استفاده از Heading برای عنوان فهرست**

اگر Description List بخشی از یک صفحه آموزشی است، می‌توانیم عنوان مناسبی برای آن تعریف کنیم.

```
<h2>Web Development Terms</h2>

<dl>
    <dt>HTML</dt>
    <dd>A markup language.</dd>

    <dt>CSS</dt>
    <dd>A stylesheet language.</dd>
</dl>
```

### **13.4. استفاده از زبان فارسی**

برای نمایش صحیح فهرست توضیحی فارسی، می‌توانیم زبان و جهت نوشتار صفحه را مشخص کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>واژه‌نامه HTML</title>
</head>
<body>

    <h1>واژه‌نامه توسعه وب</h1>

    <dl>
        <dt>HTML</dt>
        <dd>زبان نشانه‌گذاری برای ساختاردهی صفحات وب.</dd>

        <dt>CSS</dt>
        <dd>زبان استایل‌دهی برای تعیین ظاهر صفحات وب.</dd>

        <dt>JavaScript</dt>
        <dd>زبان برنامه‌نویسی برای ایجاد تعامل در صفحات وب.</dd>
    </dl>

</body>
</html>
```

### **13.5. استفاده از ویژگی‌های CSS منطقی**

برای طراحی صفحات چندزبانه بهتر است به‌جای وابستگی به جهت چپ و راست، از ویژگی‌های منطقی CSS استفاده کنیم.

مثال:

```
dd {
    margin-inline-start: 20px;
}
```

ویژگی `margin-inline-start` با جهت نوشتار سازگار است:

- در حالت LTR فاصله از سمت چپ ایجاد می‌کند.
    
- در حالت RTL فاصله از سمت راست ایجاد می‌کند.
    

این ویژگی برای پروژه‌هایی که از چند زبان پشتیبانی می‌کنند مناسب‌تر است.

## **14. Common Mistakes (اشتباهات رایج)**

### **اشتباه 1: استفاده از** `<li>` **در Description List**

کد نامناسب:

```
<dl>
    <li>HTML</li>
    <li>CSS</li>
</dl>
```

کد صحیح:

```
<dl>
    <dt>HTML</dt>
    <dd>A markup language.</dd>

    <dt>CSS</dt>
    <dd>A stylesheet language.</dd>
</dl>
```

تگ `<li>` برای فهرست‌های `<ul>` و `<ol>` استفاده می‌شود، نه برای تعریف اصطلاح در Description List.

### **اشتباه 2: استفاده از** `<dd>` **بدون اصطلاح مشخص**

کد نامناسب:

```
<dl>
    <dd>A markup language.</dd>
</dl>
```

کد مناسب:

```
<dl>
    <dt>HTML</dt>
    <dd>A markup language.</dd>
</dl>
```

توضیحات باید ارتباط مشخصی با اصطلاح یا اصطلاحات داشته باشند.

### **اشتباه 3: استفاده از** `<dt>` **برای توضیحات**

کد نامناسب:

```
<dl>
    <dt>HTML is used to structure web pages.</dt>
</dl>
```

کد مناسب:

```
<dl>
    <dt>HTML</dt>
    <dd>HTML is used to structure web pages.</dd>
</dl>
```

### **اشتباه 4: استفاده از Description List برای داده‌های جدولی**

اگر داده‌ها ماهیت جدولی دارند، استفاده از `<table>` مناسب‌تر است.

### **اشتباه 5: استفاده از فاصله و خط جدید برای شبیه‌سازی فهرست**

کد نامناسب:

```
<p>
    HTML - Markup Language<br>
    CSS - Stylesheet Language<br>
    JavaScript - Programming Language
</p>
```

کد معنایی مناسب‌تر:

```
<dl>
    <dt>HTML</dt>
    <dd>Markup Language</dd>

    <dt>CSS</dt>
    <dd>Stylesheet Language</dd>

    <dt>JavaScript</dt>
    <dd>Programming Language</dd>
</dl>
```

### **اشتباه 6: استفاده از Description List برای هر نوع محتوای متنی**

هر مجموعه‌ای از عنوان و متن الزاماً یک Description List نیست. باید بین عنوان و توضیح رابطه معنایی وجود داشته باشد.

## **15. Key Notes (نکات کلیدی)**

- برای ساخت فهرست توضیحی از `<dl>` استفاده می‌کنیم.
    
- برای تعریف اصطلاح از `<dt>` استفاده می‌کنیم.
    
- برای توضیح اصطلاح از `<dd>` استفاده می‌کنیم.
    
- یک اصطلاح می‌تواند چند توضیح داشته باشد.
    
- چند اصطلاح می‌توانند به یک توضیح مشترک مرتبط باشند.
    
- می‌توان داخل `<dt>` و `<dd>` از عناصر HTML مجاز دیگری استفاده کرد.
    
- می‌توان با `<div>` گروه‌های اصطلاح و توضیحات را دسته‌بندی کرد.
    
- برای طراحی Description List می‌توان از CSS Grid و Flexbox استفاده کرد.
    
- Description List برای واژه‌نامه، مشخصات محصول و اطلاعات عنوان-مقدار کاربرد دارد.
    
- برای نمایش داده‌های جدولی بهتر است از `<table>` استفاده کنیم.
    
- برای نمایش فهرست توضیحی فارسی می‌توان از `lang="fa"` و `dir="rtl"` استفاده کرد.
    
- انتخاب نوع فهرست باید بر اساس مفهوم و ساختار اطلاعات باشد.
    

## **16. Glossary (واژه‌نامه)**

|اصطلاح|معنی|
|---|---|
|Description List|فهرست توضیحی|
|Description Term|اصطلاح یا عنوان|
|Description Details|توضیحات اصطلاح|
|Term|اصطلاح|
|Definition|تعریف|
|Description|توضیح|
|Glossary|واژه‌نامه|
|Dictionary|فرهنگ لغت|
|Specification|مشخصات|
|Product Specification|مشخصات محصول|
|FAQ|پرسش‌های متداول|
|Semantic HTML|HTML معنایی|
|Grouping|گروه‌بندی|
|CSS Grid|سیستم چیدمان شبکه‌ای CSS|
|Accessibility|دسترس‌پذیری|
|Logical Properties|ویژگی‌های منطقی CSS|

## **17. Exercises (تمرین‌ها)**

### **تمرین 1: ساخت Description List ساده**

یک فهرست توضیحی با 3 اصطلاح زیر ایجاد کنید:

- HTML
    
- CSS
    
- JavaScript
    

برای هر اصطلاح یک توضیح کوتاه بنویسید.

### **تمرین 2: واژه‌نامه برنامه‌نویسی**

یک واژه‌نامه شامل 5 اصطلاح برنامه‌نویسی ایجاد کنید.

اصطلاحات پیشنهادی:

- Variable
    
- Function
    
- Loop
    
- Array
    
- Object
    

### **تمرین 3: چند توضیح برای یک اصطلاح**

یک Description List بسازید که اصطلاح HTML دارای 3 توضیح متفاوت باشد.

### **تمرین 4: چند اصطلاح برای یک توضیح**

یک فهرست توضیحی ایجاد کنید که شامل این اصطلاحات باشد:

- HTML
    
- HyperText Markup Language
    

هر دو اصطلاح باید به یک توضیح مشترک مرتبط باشند.

### **تمرین 5: استفاده از عناصر HTML**

یک Description List بسازید که:

- هر اصطلاح با `<strong>` نمایش داده شود.
    
- توضیحات شامل یک پاراگراف باشند.
    
- حداقل یک لینک در توضیحات وجود داشته باشد.
    

### **تمرین 6: مشخصات محصول**

برای یک لپ‌تاپ Description List ایجاد کنید.

مشخصات:

- Product Name
    
- Processor
    
- RAM
    
- Storage
    
- Display
    
- Operating System
    

### **تمرین 7: ساخت FAQ**

یک فهرست پرسش و پاسخ شامل 5 سؤال درباره HTML ایجاد کنید.

شرایط:

- پرسش‌ها داخل `<dt>` باشند.
    
- پاسخ‌ها داخل `<dd>` باشند.
    
- برای هر سؤال یک پاسخ مستقل داشته باشید.
    

### **تمرین 8: گروه‌بندی با** `<div>`

یک Description List شامل 4 اصطلاح بسازید.

شرایط:

- هر اصطلاح و توضیح آن داخل یک `<div>` قرار بگیرند.
    
- هر گروه پس‌زمینه متفاوتی داشته باشد.
    
- بین گروه‌ها فاصله وجود داشته باشد.
    

### **تمرین 9: طراحی با CSS Grid**

یک Description List برای مشخصات یک حساب کاربری ایجاد کنید.

اطلاعات:

- Username
    
- Email
    
- Role
    
- Account Status
    
- Registration Date
    

شرایط:

- از CSS Grid استفاده کنید.
    
- عنوان‌ها در ستون اول باشند.
    
- مقادیر در ستون دوم نمایش داده شوند.
    
- فاصله مناسبی بین ردیف‌ها وجود داشته باشد.
    

### **تمرین 10: فهرست فارسی**

یک واژه‌نامه فارسی شامل 5 اصطلاح توسعه وب ایجاد کنید.

شرایط:

- زبان سند فارسی باشد.
    
- جهت صفحه RTL باشد.
    
- اصطلاحات از توضیحات قابل تشخیص باشند.
    
- از CSS برای طراحی استفاده کنید.
    

### **تمرین 11: تشخیص نوع فهرست**

برای هر مورد مشخص کنید که استفاده از کدام نوع فهرست مناسب‌تر است: `<ul>`، `<ol>` یا `<dl>`.

- مراحل نصب یک نرم‌افزار
    
- فهرست مهارت‌های برنامه‌نویسی
    
- واژه‌نامه اصطلاحات HTML
    
- رتبه‌بندی 5 محصول
    
- مشخصات یک لپ‌تاپ
    
- فهرست زبان‌های برنامه‌نویسی
    
- مراحل ثبت‌نام در یک وب‌سایت
    

### **تمرین 12: پروژه ترکیبی**

یک صفحه مستندات برای یک زبان برنامه‌نویسی ایجاد کنید.

شرایط:

- یک عنوان اصلی داشته باشد.
    
- از Description List برای واژه‌نامه استفاده کنید.
    
- حداقل 6 اصطلاح تعریف کنید.
    
- برای هر اصطلاح یک توضیح بنویسید.
    
- از `<div>` برای گروه‌بندی استفاده کنید.
    
- با CSS ظاهر فهرست را طراحی کنید.
    
- صفحه باید از زبان فارسی پشتیبانی کند.
    

## **18. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<dl>
    <dt>HTML</dt>
    <dd>A markup language used to structure web pages.</dd>

    <dt>CSS</dt>
    <dd>A stylesheet language used to style web pages.</dd>

    <dt>JavaScript</dt>
    <dd>A programming language used to add interactivity.</dd>
</dl>
```

### **پاسخ تمرین 2**

```
<h2>Programming Glossary</h2>

<dl>
    <dt>Variable</dt>
    <dd>A named storage location for data.</dd>

    <dt>Function</dt>
    <dd>A reusable block of code.</dd>

    <dt>Loop</dt>
    <dd>A structure used to repeat instructions.</dd>

    <dt>Array</dt>
    <dd>A data structure used to store multiple values.</dd>

    <dt>Object</dt>
    <dd>A data structure containing properties and values.</dd>
</dl>
```

### **پاسخ تمرین 3**

```
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language.</dd>
    <dd>A standard markup language for web pages.</dd>
    <dd>Used to define the structure of web content.</dd>
</dl>
```

### **پاسخ تمرین 4**

```
<dl>
    <dt>HTML</dt>
    <dt>HyperText Markup Language</dt>
    <dd>A standard markup language used to structure web pages.</dd>
</dl>
```

### **پاسخ تمرین 5**

```
<dl>
    <dt>
        <strong>HTML</strong>
    </dt>

    <dd>
        <p>
            HTML is used to structure web pages.
            <a href="#html">Learn more</a>.
        </p>
    </dd>

    <dt>
        <strong>CSS</strong>
    </dt>

    <dd>
        <p>
            CSS is used to style web pages.
            <a href="#css">Learn more</a>.
        </p>
    </dd>
</dl>
```

### **پاسخ تمرین 6**

```
<h2>Laptop Specifications</h2>

<dl>
    <dt>Product Name</dt>
    <dd>MacBook Pro</dd>

    <dt>Processor</dt>
    <dd>Apple Silicon</dd>

    <dt>RAM</dt>
    <dd>16 GB</dd>

    <dt>Storage</dt>
    <dd>512 GB SSD</dd>

    <dt>Display</dt>
    <dd>14-inch Retina Display</dd>

    <dt>Operating System</dt>
    <dd>macOS</dd>
</dl>
```

### **پاسخ تمرین 7**

```
<h2>HTML FAQ</h2>

<dl>
    <dt>What is HTML?</dt>
    <dd>HTML is a markup language for web pages.</dd>

    <dt>What does HTML stand for?</dt>
    <dd>HyperText Markup Language.</dd>

    <dt>What is an HTML element?</dt>
    <dd>An element consists of a start tag, content and an end tag in many common cases.</dd>

    <dt>What is an HTML attribute?</dt>
    <dd>An attribute provides additional information about an element.</dd>

    <dt>What is the purpose of the head element?</dt>
    <dd>The head element contains metadata about the document.</dd>
</dl>
```

### **پاسخ تمرین 8**

```
<style>
    dl div {
        background-color: #f2f2f2;
        padding: 16px;
        margin-bottom: 12px;
        border-radius: 8px;
    }

    dt {
        font-weight: bold;
        margin-bottom: 8px;
    }

    dd {
        margin: 0;
    }
</style>

<dl>
    <div>
        <dt>HTML</dt>
        <dd>Defines web page structure.</dd>
    </div>

    <div>
        <dt>CSS</dt>
        <dd>Defines web page styles.</dd>
    </div>

    <div>
        <dt>JavaScript</dt>
        <dd>Adds interactivity to web pages.</dd>
    </div>

    <div>
        <dt>DOM</dt>
        <dd>Represents the document as a tree of objects.</dd>
    </div>
</dl>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Account Information</title>

    <style>
        dl {
            display: grid;
            grid-template-columns: 150px 1fr;
            gap: 12px;
            max-width: 500px;
        }

        dt {
            font-weight: bold;
        }

        dd {
            margin: 0;
        }
    </style>
</head>
<body>

    <h1>Account Information</h1>

    <dl>
        <dt>Username</dt>
        <dd>developer01</dd>

        <dt>Email</dt>
        <dd>user@example.com</dd>

        <dt>Role</dt>
        <dd>Administrator</dd>

        <dt>Account Status</dt>
        <dd>Active</dd>

        <dt>Registration Date</dt>
        <dd>2026-01-15</dd>
    </dl>

</body>
</html>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>واژه‌نامه توسعه وب</title>

    <style>
        body {
            font-family: Tahoma, sans-serif;
            direction: rtl;
        }

        dl {
            margin: 0;
        }

        dl div {
            background-color: #f2f2f2;
            padding: 16px;
            margin-bottom: 12px;
            border-radius: 8px;
        }

        dt {
            font-weight: bold;
            margin-bottom: 8px;
        }

        dd {
            margin: 0;
        }
    </style>
</head>
<body>

    <h1>واژه‌نامه توسعه وب</h1>

    <dl>
        <div>
            <dt>HTML</dt>
            <dd>زبان نشانه‌گذاری برای ساختاردهی صفحات وب.</dd>
        </div>

        <div>
            <dt>CSS</dt>
            <dd>زبان استایل‌دهی برای طراحی ظاهر صفحات وب.</dd>
        </div>

        <div>
            <dt>JavaScript</dt>
            <dd>زبان برنامه‌نویسی برای ایجاد تعامل در صفحات وب.</dd>
        </div>

        <div>
            <dt>DOM</dt>
            <dd>مدلی از ساختار سند HTML به شکل درختی از اشیا.</dd>
        </div>

        <div>
            <dt>HTTP</dt>
            <dd>پروتکلی برای انتقال اطلاعات در وب.</dd>
        </div>
    </dl>

</body>
</html>
```

### **پاسخ تمرین 11**

|مورد|نوع فهرست مناسب|
|---|---|
|مراحل نصب نرم‌افزار|`<ol>`|
|فهرست مهارت‌های برنامه‌نویسی|`<ul>`|
|واژه‌نامه اصطلاحات HTML|`<dl>`|
|رتبه‌بندی محصولات|`<ol>`|
|مشخصات لپ‌تاپ|`<dl>`|
|فهرست زبان‌های برنامه‌نویسی|`<ul>`|
|مراحل ثبت‌نام|`<ol>`|

### **پاسخ تمرین 12**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>مستندات JavaScript</title>

    <style>
        body {
            font-family: Tahoma, sans-serif;
            line-height: 1.8;
            background-color: #fafafa;
            padding: 20px;
        }

        dl {
            margin: 0;
        }

        dl div {
            background-color: white;
            border: 1px solid #ddd;
            padding: 16px;
            margin-bottom: 12px;
            border-radius: 8px;
        }

        dt {
            font-weight: bold;
            color: #333;
            margin-bottom: 8px;
        }

        dd {
            margin: 0;
            color: #666;
        }
    </style>
</head>
<body>

    <h1>مستندات JavaScript</h1>

    <p>
        در این بخش با اصطلاحات پایه JavaScript آشنا می‌شویم.
    </p>

    <h2>واژه‌نامه</h2>

    <dl>
        <div>
            <dt>Variable</dt>
            <dd>متغیری برای ذخیره اطلاعات در برنامه.</dd>
        </div>

        <div>
            <dt>Function</dt>
            <dd>بخشی از کد که برای انجام یک وظیفه مشخص استفاده می‌شود.</dd>
        </div>

        <div>
            <dt>Array</dt>
            <dd>ساختاری برای ذخیره مجموعه‌ای از مقادیر.</dd>
        </div>

        <div>
            <dt>Object</dt>
            <dd>ساختاری برای نگهداری اطلاعات به شکل ویژگی و مقدار.</dd>
        </div>

        <div>
            <dt>Loop</dt>
            <dd>ساختاری برای اجرای تکراری دستورات.</dd>
        </div>

        <div>
            <dt>Event</dt>
            <dd>رویدادی که در پاسخ به یک اتفاق مشخص رخ می‌دهد.</dd>
        </div>
    </dl>

</body>
</html>
```

## **19. Mini Project (پروژه کوچک)**

**عنوان پروژه: ساخت واژه‌نامه و مستندات Frontend**

هدف پروژه، طراحی یک صفحه مستندات آموزشی برای مفاهیم Frontend با استفاده از Description List است.

### **بخش اول: HTML Glossary**

یک واژه‌نامه برای HTML ایجاد کنید.

اصطلاحات پیشنهادی:

- Element
    
- Attribute
    
- Tag
    
- Heading
    
- Paragraph
    
- Link
    
- Image
    

### **بخش دوم: CSS Glossary**

یک واژه‌نامه برای CSS ایجاد کنید.

اصطلاحات پیشنهادی:

- Selector
    
- Property
    
- Value
    
- Declaration
    
- Flexbox
    
- Grid
    

### **بخش سوم: JavaScript Glossary**

یک واژه‌نامه برای JavaScript ایجاد کنید.

اصطلاحات پیشنهادی:

- Variable
    
- Function
    
- Array
    
- Object
    
- Event
    
- DOM
    

### **بخش چهارم: Design**

الزامات:

- از `<dl>`، `<dt>` و `<dd>` استفاده کنید.
    
- هر گروه اصطلاح و توضیح داخل یک `<div>` قرار بگیرد.
    
- اصطلاحات از توضیحات متمایز باشند.
    
- برای گروه‌ها پس‌زمینه و فاصله مناسب تعریف کنید.
    
- صفحه از زبان فارسی پشتیبانی کند.
    
- طراحی با اندازه‌های مختلف صفحه سازگار باشد.
    

## **20. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. Description List چیست؟
    
2. برای ایجاد Description List از چه تگی استفاده می‌کنیم؟
    
3. کاربرد تگ `<dt>` چیست؟
    
4. کاربرد تگ `<dd>` چیست؟
    
5. تفاوت `<ul>`، `<ol>` و `<dl>` چیست؟
    
6. آیا Description List شماره‌گذاری پیش‌فرض دارد؟
    
7. آیا یک `<dt>` می‌تواند چند `<dd>` داشته باشد؟
    
8. آیا چند `<dt>` می‌توانند به یک `<dd>` مرتبط باشند؟
    
9. آیا می‌توان داخل `<dt>` از عناصر HTML دیگر استفاده کرد؟
    
10. آیا می‌توان داخل `<dd>` از لینک استفاده کرد؟
    
11. چگونه یک واژه‌نامه با Description List ایجاد می‌کنیم؟
    
12. آیا می‌توان از Description List برای مشخصات محصول استفاده کرد؟
    
13. چگونه می‌توان گروه‌های Description List را با `<div>` جدا کرد؟
    
14. آیا استفاده از `<li>` داخل `<dl>` صحیح است؟
    
15. تفاوت Description List و HTML Table چیست؟
    
16. چه زمانی باید از `<table>` استفاده کنیم؟
    
17. ویژگی `display: grid` چه کاربردی در طراحی Description List دارد؟
    
18. ویژگی `grid-template-columns` چه کاری انجام می‌دهد؟
    
19. چگونه فاصله توضیحات از اصطلاح را با CSS تنظیم می‌کنیم؟
    
20. ویژگی `margin-inline-start` چه مزیتی نسبت به `margin-left` دارد؟
    
21. چرا باید از HTML معنایی برای نمایش اصطلاحات و توضیحات استفاده کنیم؟
    
22. چگونه یک Description List فارسی ایجاد می‌کنیم؟
    
23. آیا هر مجموعه عنوان و متن باید با Description List ساخته شود؟
    
24. چه تفاوتی بین FAQ ساخته‌شده با Description List و `<details>` وجود دارد؟
    
25. چرا انتخاب نوع فهرست باید بر اساس مفهوم اطلاعات باشد؟
    

## **21. Summary (جمع‌بندی)**

در این فصل با سومین نوع اصلی فهرست‌ها در HTML یعنی Description List آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- `<dl>` برای تعریف فهرست توضیحی استفاده می‌شود.
    
- `<dt>` اصطلاح یا عنوان را تعریف می‌کند.
    
- `<dd>` توضیحات مربوط به اصطلاح را نمایش می‌دهد.
    
- یک اصطلاح می‌تواند چند توضیح داشته باشد.
    
- چند اصطلاح می‌توانند یک توضیح مشترک داشته باشند.
    
- می‌توان از `<div>` برای گروه‌بندی اصطلاحات و توضیحات استفاده کرد.
    
- Description List برای واژه‌نامه، مشخصات محصول و اطلاعات عنوان-مقدار کاربرد دارد.
    
- با CSS می‌توان ظاهر فهرست را تغییر داد.
    
- CSS Grid برای ساخت فهرست‌های توضیحی چندستونی کاربردی است.
    
- برای داده‌های جدولی باید از `<table>` استفاده کرد.
    
- انتخاب نوع فهرست باید بر اساس ساختار معنایی اطلاعات انجام شود.
    

---