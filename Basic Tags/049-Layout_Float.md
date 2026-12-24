# **فصل 49 - HTML Layout - CSS Float**

## **1. مقدمه**

یکی از بخش‌های مهم طراحی صفحات وب، نحوه قرارگیری عناصر در کنار یکدیگر است. به این موضوع **Page Layout** یا چیدمان صفحه گفته می‌شود.

در CSS روش‌های مختلفی برای ایجاد Layout وجود دارد؛ از جمله:

- `Float`
    
- `Flexbox`
    
- `Grid`
    
- `Position`
    

در این فصل با روش قدیمی‌تر و همچنان کاربردی `float` آشنا می‌شویم.

ویژگی `float` در ابتدا برای قرار دادن تصاویر در کنار متن و ایجاد حالت پیچیدن متن (Text Wrapping) طراحی شد؛ اما در گذشته توسعه‌دهندگان از آن برای ساخت ستون‌ها و چیدمان کامل صفحات وب نیز استفاده می‌کردند.

امروزه برای طراحی Layoutهای اصلی معمولاً Flexbox و Grid انتخاب‌های مناسب‌تری هستند؛ بااین‌حال، یادگیری Float اهمیت دارد؛ زیرا:

- در پروژه‌های قدیمی (Legacy Projects) هنوز استفاده می‌شود.
    
- برای قرار دادن متن در اطراف تصاویر کاربرد دارد.
    
- درک رفتار آن به فهم بهتر CSS Layout کمک می‌کند.
    

## **2. ویژگی Float چیست؟**

ویژگی `float` در CSS مشخص می‌کند که یک عنصر به سمت چپ یا راست جریان معمول محتوا شناور شود.

وقتی عنصری Float می‌شود:

- عنصر از جریان عادی صفحه (Normal Flow) خارج می‌شود؛ اما همچنان بخشی از Layout است.
    
- محتوای متنی و عناصر Inline می‌توانند در فضای خالی اطراف آن قرار بگیرند.
    
- عناصر Block ممکن است فضای پشت عنصر شناور را اشغال کنند.
    
- برای جلوگیری از تأثیر Float روی عناصر بعدی، گاهی به `clear` نیاز داریم.
    

### **Syntax**

```
selector {
    float: value;
}
```

مقادیر اصلی ویژگی `float` عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`left`|شناور شدن عنصر در سمت چپ|
|`right`|شناور شدن عنصر در سمت راست|
|`none`|غیرفعال کردن Float|
|`inherit`|ارث‌بری مقدار Float از والد|

مثال:

```
img {
    float: left;
}
```

در این مثال، تصویر به سمت چپ شناور می‌شود و متن می‌تواند در سمت راست آن قرار بگیرد.

## **3. Float Left**

با مقدار `left`، عنصر به سمت چپ Container شناور می‌شود.

### **Example**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Float Left</title>

    <style>
        img {
            float: left;
            width: 150px;
            margin-right: 15px;
        }
    </style>
</head>
<body>

    <img src="image.jpg" alt="A landscape">

    <p>
        This is a paragraph that wraps around the image.
        The text continues beside the image and moves below it
        when it reaches the bottom of the image.
    </p>

</body>
</html>
```

در این مثال:

- تصویر به سمت چپ شناور شده است.
    
- متن در سمت راست تصویر قرار می‌گیرد.
    
- با تمام شدن ارتفاع تصویر، متن می‌تواند تمام عرض صفحه را اشغال کند.
    
- `margin-right` بین تصویر و متن فاصله ایجاد می‌کند.
    

### **نکته**

ویژگی `float` به‌تنهایی فاصله مناسبی بین تصویر و متن ایجاد نمی‌کند. برای جلوگیری از چسبیدن متن به تصویر، معمولاً از `margin` استفاده می‌کنیم.

## **4. Float Right**

با مقدار `right`، عنصر به سمت راست Container شناور می‌شود.

### **Example**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Float Right</title>

    <style>
        img {
            float: right;
            width: 150px;
            margin-left: 15px;
        }
    </style>
</head>
<body>

    <img src="image.jpg" alt="A landscape">

    <p>
        This is a paragraph that wraps around the image.
        The image is positioned on the right side,
        while the text flows on its left side.
    </p>

</body>
</html>
```

در این مثال:

- تصویر در سمت راست قرار می‌گیرد.
    
- متن در سمت چپ تصویر جریان پیدا می‌کند.
    
- با پایان ارتفاع تصویر، متن می‌تواند از عرض کامل Container استفاده کند.
    
- `margin-left` فاصله بین متن و تصویر را ایجاد می‌کند.
    

## **5. Float None**

مقدار `none` حالت شناور بودن را غیرفعال می‌کند.

این مقدار، حالت پیش‌فرض ویژگی `float` است.

### **Example**

```
<style>
    img {
        float: none;
    }
</style>
```

در این حالت تصویر دیگر به سمت چپ یا راست شناور نیست و مطابق رفتار عادی خود در جریان سند قرار می‌گیرد.

این مقدار زمانی کاربرد دارد که بخواهیم Float تعریف‌شده در یک Rule دیگر را لغو کنیم.

```
<style>
    img {
        float: left;
    }

    .normal-image {
        float: none;
    }
</style>

<img src="image1.jpg" alt="Floating image">
<img src="image2.jpg" class="normal-image" alt="Normal image">
```

## **6. نحوه عملکرد Float در Normal Flow**

برای درک بهتر Float باید تفاوت آن با جریان عادی عناصر در CSS را بدانیم.

در حالت عادی:

- عناصر Block معمولاً در خط جدید قرار می‌گیرند.
    
- عناصر Inline می‌توانند در یک خط کنار یکدیگر باشند.
    
- هر عنصر فضای موردنیاز خود را در Layout اشغال می‌کند.
    

اما وقتی یک عنصر Float می‌شود، رفتار متفاوتی دارد.

### **Example**

```
<style>
    .box {
        width: 150px;
        height: 100px;
        background-color: lightblue;
        float: left;
    }

    p {
        background-color: lightgray;
    }
</style>

<div class="box"></div>

<p>
    This paragraph is placed next to the floated box.
    The paragraph text flows around the floated element.
</p>
```

در این مثال، متن پاراگراف در کنار Box شناور قرار می‌گیرد.

**نکته مهم:** عنصر Block بعدی ممکن است فضای زیر عنصر Float را اشغال کند؛ اما محتوای Inline آن، مانند متن، از ناحیه Float عبور نمی‌کند و در فضای باقی‌مانده جریان پیدا می‌کند.

## **7. ویژگی Clear**

یکی از مشکلات مهم هنگام استفاده از Float، تأثیر آن روی عناصر بعدی است.

ویژگی `clear` مشخص می‌کند که یک عنصر اجازه دارد در کنار عناصر Float قرار بگیرد یا باید از آن‌ها عبور کند و در زیر آن‌ها قرار بگیرد.

### **Syntax**

```
selector {
    clear: value;
}
```

مقادیر اصلی `clear` عبارت‌اند از:

|مقدار|کاربرد|
|---|---|
|`left`|جلوگیری از قرارگیری عنصر در کنار Floatهای سمت چپ|
|`right`|جلوگیری از قرارگیری عنصر در کنار Floatهای سمت راست|
|`both`|جلوگیری از قرارگیری عنصر در کنار Floatهای هر دو سمت|
|`none`|غیرفعال کردن Clear|
|`inherit`|ارث‌بری مقدار از والد|

### **7.1. Clear Left**

```
<style>
    .box {
        width: 150px;
        height: 100px;
        background-color: lightblue;
        float: left;
    }

    .content {
        clear: left;
    }
</style>

<div class="box"></div>

<p class="content">
    This paragraph starts below the floated box.
</p>
```

در این مثال، پاراگراف به دلیل `clear: left` در کنار Float سمت چپ قرار نمی‌گیرد.

### **7.2. Clear Right**

```
.content {
    clear: right;
}
```

این مقدار باعث می‌شود عنصر در کنار Floatهای سمت راست قرار نگیرد.

### **7.3. Clear Both**

یکی از پرکاربردترین مقادیر `clear`، مقدار `both` است.

```
<style>
    .left {
        float: left;
        width: 150px;
        height: 100px;
        background-color: lightblue;
    }

    .right {
        float: right;
        width: 150px;
        height: 100px;
        background-color: lightcoral;
    }

    .footer {
        clear: both;
        background-color: lightgray;
        padding: 15px;
    }
</style>

<div class="left">Left Box</div>

<div class="right">Right Box</div>

<footer class="footer">
    Footer
</footer>
```

در این مثال:

- Box اول به سمت چپ شناور است.
    
- Box دوم به سمت راست شناور است.
    
- Footer با `clear: both` در زیر هر دو Box قرار می‌گیرد.
    

کاربرد اصلی Clear این است که عناصر بعدی تحت تأثیر Floatهای قبلی قرار نگیرند.

## **8. مشکل Float در Parent Container**

یکی از مشکلات رایج Float زمانی اتفاق می‌افتد که تمام فرزندان یک Container شناور باشند.

در این شرایط ممکن است Parent Container ارتفاع مورد انتظار را نداشته باشد.

### **Example مشکل‌دار**

```
<style>
    .container {
        border: 3px solid black;
        padding: 10px;
    }

    .box {
        width: 150px;
        height: 100px;
        float: left;
        background-color: lightblue;
    }
</style>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
</div>
```

در این مثال، فرزندان Container شناور هستند. به همین دلیل ممکن است ارتفاع Container به‌درستی شامل ارتفاع آن‌ها نشود.

این وضعیت به‌عنوان **Collapsed Parent** شناخته می‌شود.

### **چرا این اتفاق می‌افتد؟**

عناصر Float از جریان عادی Layout خارج می‌شوند؛ بنابراین ارتفاع آن‌ها مانند عناصر عادی در محاسبه ارتفاع والد مشارکت نمی‌کند.

اگر والد محتوای عادی دیگری نداشته باشد، ممکن است ارتفاع آن صفر یا کمتر از مقدار مورد انتظار شود.

برای حل این مشکل روش‌های مختلفی وجود دارد.

## **9. روش Clearfix**

یکی از روش‌های کلاسیک برای حل مشکل Collapsed Parent، استفاده از تکنیک Clearfix است.

Clearfix یک تکنیک CSS است که باعث می‌شود Parent Container ارتفاع فرزندان Float خود را در نظر بگیرد.

### **روش اول: استفاده از Pseudo-element**

```
<style>
    .container::after {
        content: "";
        display: table;
        clear: both;
    }

    .box {
        width: 150px;
        height: 100px;
        float: left;
        background-color: lightblue;
        margin: 5px;
    }
</style>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
</div>
```

در این مثال:

- `::after` یک Pseudo-element بعد از محتوای Container ایجاد می‌کند.
    
- `content: ""` محتوای آن را خالی قرار می‌دهد.
    
- `display: table` باعث ایجاد یک Box مناسب برای Clearfix می‌شود.
    
- `clear: both` آن را زیر Floatهای سمت چپ و راست قرار می‌دهد.
    

در نتیجه Parent Container می‌تواند ارتفاع فرزندان شناور خود را در بر بگیرد.

### **روش دوم: استفاده از Overflow**

روش دیگر استفاده از `overflow` روی Parent است.

```
.container {
    overflow: auto;
}
```

یا:

```
.container {
    overflow: hidden;
}
```

این روش‌ها می‌توانند باعث شوند Container فرزندان Float خود را در بر بگیرد.

اما باید توجه کرد:

- `overflow: hidden` ممکن است محتوای خارج‌شده از محدوده Container را برش دهد.
    
- `overflow: auto` ممکن است در شرایطی Scrollbar ایجاد کند.
    
- این روش‌ها همیشه انتخاب مناسبی برای تمام Layoutها نیستند.
    

### **روش سوم: استفاده از Display Flow-root**

در CSS مدرن می‌توان از `display: flow-root` استفاده کرد.

```
.container {
    display: flow-root;
}
```

این ویژگی یک Block Formatting Context مستقل ایجاد می‌کند و باعث می‌شود Container فرزندان Float خود را در ارتفاعش لحاظ کند.

روش مدرن پیشنهادی

برای حل مشکل ساده Collapsed Parent، معمولاً `display: flow-root` انتخاب تمیز و مناسبی است.

### **مقایسه روش‌ها**

|روش|کاربرد|نکته|
|---|---|---|
|Clearfix|پاک‌سازی Floatها با Pseudo-element|روش کلاسیک و رایج|
|`overflow: hidden`|ایجاد Formatting Context|احتمال برش محتوا|
|`overflow: auto`|ایجاد Formatting Context|احتمال ایجاد Scrollbar|
|`display: flow-root`|ایجاد Formatting Context مستقل|روش مدرن و ساده|

## **10. ساخت Layout با استفاده از Float**

در گذشته از Float برای ساخت Layoutهای چندستونه استفاده می‌شد.

برای مثال، می‌توان یک صفحه وب را به بخش‌های زیر تقسیم کرد:

- Header
    
- Navigation
    
- Main Content
    
- Sidebar
    
- Footer
    

در این روش، ستون‌ها با استفاده از `float` در کنار یکدیگر قرار می‌گیرند.

### **10.1. ساخت Layout دو ستونه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Two Column Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .sidebar {
            float: left;
            width: 30%;
            background-color: lightblue;
            padding: 20px;
        }

        .content {
            float: left;
            width: 70%;
            background-color: lightgray;
            padding: 20px;
        }

        .clearfix::after {
            content: "";
            display: table;
            clear: both;
        }
    </style>
</head>

<body>

    <div class="clearfix">
        <aside class="sidebar">
            <h2>Sidebar</h2>
            <p>Navigation links</p>
        </aside>

        <main class="content">
            <h2>Main Content</h2>
            <p>This is the main content area.</p>
        </main>
    </div>

</body>
</html>
```

در این مثال:

- Sidebar دارای عرض 30 درصد است.
    
- Main Content دارای عرض 70 درصد است.
    
- هر دو ستون به سمت چپ شناور شده‌اند.
    
- `box-sizing: border-box` باعث می‌شود Padding و Border داخل عرض تعیین‌شده محاسبه شوند.
    
- Clearfix باعث می‌شود والد ارتفاع ستون‌ها را در بر بگیرد.
    

### **10.2. ساخت Layout سه ستونه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Three Column Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .column {
            float: left;
            width: 33.3333%;
            padding: 15px;
            min-height: 200px;
        }

        .column:nth-child(1) {
            background-color: lightblue;
        }

        .column:nth-child(2) {
            background-color: lightgray;
        }

        .column:nth-child(3) {
            background-color: lightgreen;
        }

        .row::after {
            content: "";
            display: table;
            clear: both;
        }
    </style>
</head>

<body>

    <div class="row">
        <div class="column">
            <h2>Column 1</h2>
            <p>First column content.</p>
        </div>

        <div class="column">
            <h2>Column 2</h2>
            <p>Second column content.</p>
        </div>

        <div class="column">
            <h2>Column 3</h2>
            <p>Third column content.</p>
        </div>
    </div>

</body>
</html>
```

در این مثال:

- هر ستون یک‌سوم عرض Container را اشغال می‌کند.
    
- هر سه ستون به سمت چپ Float شده‌اند.
    
- با استفاده از `box-sizing: border-box`، Padding باعث افزایش عرض نهایی ستون نمی‌شود.
    
- Clearfix ارتفاع والد را حفظ می‌کند.
    

### **نکته درباره عرض ستون‌ها**

اگر سه ستون هرکدام عرض `33.3333%` داشته باشند، مجموع عرض آن‌ها تقریباً برابر با 100 درصد می‌شود.

اما اگر علاوه بر Width از Padding و Border استفاده کنیم و `box-sizing` را مدیریت نکنیم، ممکن است مجموع عرض ستون‌ها از 100 درصد بیشتر شود و ستون آخر به خط بعد منتقل شود.

## **11. ساخت Layout کامل صفحه با Float**

اکنون می‌توانیم یک Layout کامل‌تر شامل Header، Navigation، Content، Sidebar و Footer بسازیم.

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Float Website Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        header {
            background-color: #333;
            color: white;
            padding: 30px;
            text-align: center;
        }

        nav {
            background-color: #555;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin-right: 20px;
        }

        .layout::after {
            content: "";
            display: table;
            clear: both;
        }

        main {
            float: left;
            width: 70%;
            padding: 20px;
        }

        aside {
            float: left;
            width: 30%;
            padding: 20px;
            background-color: #eee;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>

    <div class="layout">

        <main>
            <h2>Main Content</h2>
            <p>
                This is the main content section of the website.
                It contains the primary information.
            </p>
        </main>

        <aside>
            <h2>Sidebar</h2>
            <p>
                This area contains additional information.
            </p>
        </aside>

    </div>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

### **بررسی ساختار**

|بخش|کاربرد|
|---|---|
|`header`|بخش ابتدایی صفحه|
|`nav`|لینک‌های ناوبری|
|`main`|محتوای اصلی|
|`aside`|محتوای جانبی|
|`footer`|بخش پایانی صفحه|
|`layout::after`|پاک‌سازی Floatهای داخلی|

در این Layout:

- Main و Aside در کنار یکدیگر قرار گرفته‌اند.
    
- Main دارای عرض 70 درصد است.
    
- Aside دارای عرض 30 درصد است.
    
- Footer بعد از Container قرار می‌گیرد و تحت تأثیر Floatها نیست.
    

## **12. Float و Responsive Design**

یکی از محدودیت‌های استفاده از Float برای ساخت Layout، دشواری مدیریت آن در اندازه‌های مختلف صفحه است.

برای مثال، Layout سه ستونه ممکن است در دسکتاپ مناسب باشد؛ اما در موبایل، ستون‌ها فضای کافی نداشته باشند.

برای حل این مشکل می‌توان از Media Queries استفاده کرد.

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Float Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .column {
            float: left;
            width: 33.3333%;
            padding: 20px;
        }

        .row::after {
            content: "";
            display: table;
            clear: both;
        }

        @media screen and (max-width: 768px) {
            .column {
                width: 50%;
            }
        }

        @media screen and (max-width: 480px) {
            .column {
                width: 100%;
            }
        }
    </style>
</head>

<body>

    <div class="row">

        <div class="column">
            <h2>Column 1</h2>
            <p>First content.</p>
        </div>

        <div class="column">
            <h2>Column 2</h2>
            <p>Second content.</p>
        </div>

        <div class="column">
            <h2>Column 3</h2>
            <p>Third content.</p>
        </div>

    </div>

</body>
</html>
```

رفتار Layout در اندازه‌های مختلف:

|اندازه صفحه|عرض هر ستون|
|---|---|
|بزرگ‌تر از 768px|33.3333%|
|حداکثر 768px|50%|
|حداکثر 480px|100%|

در نتیجه:

- در دسکتاپ سه ستون کنار هم قرار می‌گیرند.
    
- در تبلت ستون‌ها می‌توانند در دو ستون نمایش داده شوند.
    
- در موبایل هر ستون تمام عرض را اشغال می‌کند.
    

**نکته:** این مثال صرفاً نشان می‌دهد که چگونه می‌توان Float را با Media Query ترکیب کرد. برای چنین Layoutهایی در پروژه‌های جدید معمولاً CSS Grid یا Flexbox ساده‌تر است.

## **13. تفاوت Float و Flexbox و Grid**

هر سه روش می‌توانند در چیدمان عناصر نقش داشته باشند؛ اما برای اهداف متفاوتی طراحی شده‌اند.

### **Float**

Float برای شناور کردن عناصر و ایجاد جریان محتوا در اطراف آن‌ها طراحی شده است.

```
.image {
    float: left;
}
```

کاربرد مناسب:

- قرار دادن تصویر در کنار متن
    
- پیچیدن متن اطراف تصویر
    
- نگهداری و اصلاح Layoutهای قدیمی
    

### **Flexbox**

Flexbox یک سیستم Layout یک‌بعدی است؛ یعنی برای مدیریت عناصر در یک محور اصلی (افقی یا عمودی) طراحی شده است.

```
.container {
    display: flex;
    gap: 20px;
}
```

کاربرد مناسب:

- قرار دادن عناصر در یک ردیف یا ستون
    
- ساخت Navigation
    
- تنظیم فاصله عناصر
    
- تراز کردن افقی و عمودی
    
- ساخت Layoutهای منعطف
    

### **Grid**

CSS Grid یک سیستم Layout دوبعدی است؛ یعنی امکان مدیریت هم‌زمان ردیف‌ها و ستون‌ها را فراهم می‌کند.

```
.container {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 20px;
}
```

کاربرد مناسب:

- ساخت Layoutهای چندستونه
    
- طراحی Dashboard
    
- ساخت ساختارهای پیچیده صفحه
    
- مدیریت هم‌زمان ردیف‌ها و ستون‌ها
    

### **جدول مقایسه**

|ویژگی|Float|Flexbox|Grid|
|---|---|---|---|
|هدف اصلی|شناور کردن محتوا|Layout یک‌بعدی|Layout دوبعدی|
|متن در اطراف تصویر|بسیار مناسب|کاربرد اصلی نیست|کاربرد اصلی نیست|
|ساخت چند ستون|امکان‌پذیر|مناسب|بسیار مناسب|
|تراز عمودی|محدود|مناسب|مناسب|
|مدیریت فاصله|با Margin|با Gap و سایر ابزارها|با Gap و سایر ابزارها|
|Responsive|نیازمند مدیریت بیشتر|مناسب|مناسب|
|کاربرد در Layout مدرن|محدود|بسیار زیاد|بسیار زیاد|

### **مثال یک Layout با Flexbox**

```
.container {
    display: flex;
    gap: 20px;
}

.sidebar {
    flex: 1;
}

.content {
    flex: 2;
}
```

### **مثال همان Layout با Grid**

```
.container {
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 20px;
}
```

در هر دو روش، ایجاد و مدیریت Layout معمولاً ساده‌تر از Float است.

## **14. مزایا و معایب Float**

### **مزایا (Pros)**

- **سازگاری گسترده:** Float در مرورگرهای بسیار قدیمی و جدید پشتیبانی می‌شود.
    
- **یادگیری ساده:** استفاده از `float: left` و `float: right` آسان است.
    
- **مناسب برای Text Wrapping:** برای قرار دادن متن در اطراف تصاویر بسیار کاربردی است.
    
- **کاربرد در پروژه‌های قدیمی:** درک Float برای نگهداری و اصلاح کدهای قدیمی ضروری است.
    

### **معایب (Cons)**

- **طراحی‌نشدن برای Layout:** Float در اصل برای ساخت Layout کامل صفحات طراحی نشده است.
    
- **نیاز به Clear:** برای جلوگیری از تأثیر Float روی عناصر بعدی باید از Clear استفاده شود.
    
- **مشکل Collapsed Parent:** والد ممکن است ارتفاع فرزندان شناور را به‌درستی محاسبه نکند.
    
- **نبود ستون‌های هم‌ارتفاع:** ستون‌ها به‌صورت طبیعی ارتفاع یکسانی ندارند.
    
- **تراز عمودی دشوار:** Float ابزار داخلی مناسبی برای تراز عمودی عناصر ندارد.
    
- **مشکلات Width:** ترکیب Width با Padding و Border ممکن است باعث شود مجموع عرض ستون‌ها از فضای موجود بیشتر شود.
    
- **Responsive دشوارتر:** مدیریت چیدمان در صفحه‌نمایش‌های کوچک معمولاً پیچیده‌تر از Flexbox و Grid است.
    

## **15. اشتباهات رایج (Common Mistakes)**

### **15.1. فراموش کردن Clear**

اشتباه:

```
.box {
    float: left;
}
```

اگر عناصر بعدی نباید در کنار Box قرار بگیرند، باید از `clear` استفاده کنیم.

درست:

```
.footer {
    clear: both;
}
```

### **15.2. استفاده از Float بدون تعیین Width**

```
.box {
    float: left;
}
```

این کد لزوماً اشتباه نیست؛ اما اگر هدف ساخت ستون باشد، بهتر است عرض آن را نیز مشخص کنیم.

```
.box {
    float: left;
    width: 50%;
}
```

### **15.3. فراموش کردن Clearfix**

اگر تمام فرزندان یک Container شناور باشند، ممکن است ارتفاع والد صفر شود.

برای رفع آن:

```
.container::after {
    content: "";
    display: table;
    clear: both;
}
```

یا از روش مدرن‌تر استفاده کنید:

```
.container {
    display: flow-root;
}
```

### **15.4. مجموع عرض بیشتر از 100 درصد**

اشتباه:

```
.column {
    float: left;
    width: 50%;
    padding: 20px;
}
```

در حالت پیش‌فرض `content-box`، Padding به عرض تعیین‌شده اضافه می‌شود. در نتیجه دو ستون ممکن است از عرض Container بیشتر شوند.

درست:

```
* {
    box-sizing: border-box;
}

.column {
    float: left;
    width: 50%;
    padding: 20px;
}
```

### **15.5. استفاده از Float برای تمام Layoutهای جدید**

Float برای چیدمان اصلی صفحات مدرن معمولاً بهترین انتخاب نیست.

برای ساخت Layoutهای چندستونه بهتر است ابتدا Flexbox و Grid را بررسی کنیم.

## **16. نکات کلیدی (Key Notes)**

- ویژگی `float` برای شناور کردن عناصر در سمت چپ یا راست استفاده می‌شود.
    
- مقادیر اصلی Float شامل `left`، `right` و `none` هستند.
    
- Float در ابتدا برای قرار دادن تصاویر در کنار متن طراحی شده است.
    
- متن می‌تواند در اطراف عناصر Float جریان پیدا کند.
    
- عناصر Float از جریان عادی Layout خارج می‌شوند.
    
- ویژگی `clear` از قرارگیری عنصر در کنار Floatهای مشخص‌شده جلوگیری می‌کند.
    
- مقدار `clear: both` برای پاک‌سازی Floatهای هر دو سمت استفاده می‌شود.
    
- اگر تمام فرزندان یک Container شناور باشند، ممکن است Parent دچار Collapsed Height شود.
    
- Clearfix یکی از روش‌های کلاسیک حل مشکل Collapsed Parent است.
    
- `display: flow-root` یک روش مدرن برای مدیریت این مشکل محسوب می‌شود.
    
- استفاده از `box-sizing: border-box` در Layoutهای چندستونه به مدیریت عرض کمک می‌کند.
    
- برای Layoutهای جدید، Flexbox و Grid معمولاً انتخاب‌های مناسب‌تری هستند.
    
- Float همچنان برای Text Wrapping و نگهداری پروژه‌های قدیمی کاربرد دارد.
    

## **17. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Layout|چیدمان عناصر در صفحه|
|Float|شناور کردن عنصر|
|Float Left|شناور شدن عنصر به سمت چپ|
|Float Right|شناور شدن عنصر به سمت راست|
|Float None|غیرفعال کردن حالت شناور|
|Normal Flow|جریان عادی عناصر در CSS|
|Text Wrapping|قرار گرفتن متن در اطراف یک عنصر|
|Clear|جلوگیری از قرارگیری عنصر کنار Float|
|Clearfix|تکنیک CSS برای مدیریت Floatهای فرزند|
|Collapsed Parent|والد با ارتفاع محاسبه‌نشده یا کمتر از انتظار|
|Pseudo-element|عنصر مجازی در CSS|
|Formatting Context|محیط مستقل برای محاسبه و چیدمان عناصر|
|Flow-root|ایجاد یک Block Formatting Context مستقل|
|Column|ستون|
|Sidebar|نوار کناری|
|Main Content|محتوای اصلی|
|Responsive Design|طراحی سازگار با اندازه‌های مختلف صفحه|
|Media Query|شرط CSS برای اعمال استایل در شرایط مشخص|
|Flexbox|سیستم Layout یک‌بعدی CSS|
|CSS Grid|سیستم Layout دوبعدی CSS|
|Box Sizing|نحوه محاسبه ابعاد عناصر|
|Legacy Code|کد قدیمی که همچنان استفاده یا نگهداری می‌شود|

## **18. تمرین‌ها (Exercises)**

### **تمرین 1: Float Left**

یک تصویر ایجاد کنید و با استفاده از `float: left` آن را در سمت چپ پاراگراف قرار دهید.

### **تمرین 2: Float Right**

تصویر تمرین قبل را با استفاده از `float: right` در سمت راست پاراگراف قرار دهید.

### **تمرین 3: Float None**

برای یک تصویر مقدار `float: none` تعریف کنید و تفاوت آن را با حالت Float بررسی کنید.

### **تمرین 4: Margin**

با استفاده از Float و Margin فاصله مناسبی بین تصویر و متن ایجاد کنید.

### **تمرین 5: Clear Left**

یک عنصر را به سمت چپ Float کنید و با استفاده از `clear: left` عنصر بعدی را زیر آن قرار دهید.

### **تمرین 6: Clear Both**

دو Box ایجاد کنید که یکی به سمت چپ و دیگری به سمت راست Float شده باشد. سپس یک Footer زیر آن‌ها قرار دهید.

### **تمرین 7: Collapsed Parent**

یک Container بسازید که دو فرزند Float داشته باشد. مشکل ارتفاع Parent را بررسی کنید.

### **تمرین 8: Clearfix**

مشکل تمرین قبل را با استفاده از Pseudo-element و Clearfix حل کنید.

### **تمرین 9: Flow-root**

همان تمرین را با استفاده از `display: flow-root` پیاده‌سازی کنید.

### **تمرین 10: Two Column Layout**

یک Layout دو ستونه با مشخصات زیر ایجاد کنید:

- Sidebar با عرض 30 درصد
    
- Main Content با عرض 70 درصد
    
- استفاده از Float
    
- استفاده از Clearfix
    

### **تمرین 11: Three Column Layout**

یک Layout سه ستونه بسازید که هر ستون یک‌سوم عرض Container را اشغال کند.

### **تمرین 12: Box Sizing**

یک Layout دو ستونه بسازید و تأثیر `box-sizing: border-box` را در کنار Padding بررسی کنید.

### **تمرین 13: Responsive Float**

یک Layout سه ستونه بسازید که:

- در دسکتاپ سه ستون داشته باشد.
    
- در تبلت دو ستون داشته باشد.
    
- در موبایل تک‌ستونه شود.
    

### **تمرین 14: مقایسه Layoutها**

یک Layout دو ستونه را با Float، Flexbox و Grid پیاده‌سازی کنید و تفاوت کدها را بررسی کنید.

### **تمرین 15: تشخیص مشکل**

کد زیر را بررسی کنید و مشکلات احتمالی آن را پیدا کنید:

```
<style>
    .container {
        border: 2px solid black;
    }

    .box {
        float: left;
        width: 50%;
        padding: 20px;
    }
</style>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
</div>

<footer>
    Footer Content
</footer>
```

مشکلات ارتفاع Parent، مجموع عرض ستون‌ها و نحوه قرارگیری Footer را بررسی و اصلاح کنید.

## **19. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<style>
    img {
        float: left;
        width: 150px;
        margin-right: 15px;
    }
</style>

<img src="image.jpg" alt="Landscape">

<p>
    This text wraps around the image.
</p>
```

### **پاسخ تمرین 2**

```
img {
    float: right;
    width: 150px;
    margin-left: 15px;
}
```

### **پاسخ تمرین 3**

```
img {
    float: none;
}
```

### **پاسخ تمرین 4**

```
img {
    float: left;
    width: 150px;
    margin: 0 20px 15px 0;
}
```

### **پاسخ تمرین 5**

```
<style>
    .box {
        width: 150px;
        height: 100px;
        float: left;
        background-color: lightblue;
    }

    .content {
        clear: left;
    }
</style>

<div class="box">Box</div>

<p class="content">
    This paragraph starts below the floated box.
</p>
```

### **پاسخ تمرین 6**

```
<style>
    .left {
        float: left;
        width: 150px;
        height: 100px;
        background-color: lightblue;
    }

    .right {
        float: right;
        width: 150px;
        height: 100px;
        background-color: lightcoral;
    }

    footer {
        clear: both;
        background-color: lightgray;
        padding: 20px;
    }
</style>

<div class="left">Left</div>
<div class="right">Right</div>

<footer>Footer</footer>
```

### **پاسخ تمرین 7**

```
<style>
    .container {
        border: 2px solid black;
    }

    .box {
        float: left;
        width: 150px;
        height: 100px;
        background-color: lightblue;
        margin: 5px;
    }
</style>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
</div>
```

مشکل این کد، محاسبه نشدن ارتفاع فرزندان Float در ارتفاع Parent است.

### **پاسخ تمرین 8**

```
.container::after {
    content: "";
    display: table;
    clear: both;
}
```

### **پاسخ تمرین 9**

```
.container {
    display: flow-root;
}
```

### **پاسخ تمرین 10**

```
<style>
    * {
        box-sizing: border-box;
    }

    .container::after {
        content: "";
        display: table;
        clear: both;
    }

    .sidebar {
        float: left;
        width: 30%;
        padding: 20px;
    }

    .content {
        float: left;
        width: 70%;
        padding: 20px;
    }
</style>

<div class="container">
    <aside class="sidebar">Sidebar</aside>
    <main class="content">Main Content</main>
</div>
```

### **پاسخ تمرین 11**

```
* {
    box-sizing: border-box;
}

.column {
    float: left;
    width: 33.3333%;
    padding: 15px;
}

.row::after {
    content: "";
    display: table;
    clear: both;
}
```

### **پاسخ تمرین 12**

```
* {
    box-sizing: border-box;
}

.column {
    float: left;
    width: 50%;
    padding: 20px;
    border: 2px solid black;
}
```

### **پاسخ تمرین 13**

```
* {
    box-sizing: border-box;
}

.column {
    float: left;
    width: 33.3333%;
    padding: 15px;
}

.row::after {
    content: "";
    display: table;
    clear: both;
}

@media (max-width: 768px) {
    .column {
        width: 50%;
    }
}

@media (max-width: 480px) {
    .column {
        width: 100%;
    }
}
```

### **پاسخ تمرین 14**

**Float:**

```
.container::after {
    content: "";
    display: table;
    clear: both;
}

.column {
    float: left;
    width: 50%;
}
```

**Flexbox:**

```
.container {
    display: flex;
}

.column {
    width: 50%;
}
```

**Grid:**

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
}
```

### **پاسخ تمرین 15**

مشکلات کد:

- Parent ارتفاع فرزندان Float را در بر نمی‌گیرد.
    
- در حالت پیش‌فرض `content-box`، مجموع عرض دو ستون با Padding از 100 درصد بیشتر می‌شود.
    
- Footer ممکن است تحت تأثیر Floatها قرار بگیرد.
    

نسخه اصلاح‌شده:

```
<style>
    * {
        box-sizing: border-box;
    }

    .container {
        border: 2px solid black;
        display: flow-root;
    }

    .box {
        float: left;
        width: 50%;
        padding: 20px;
    }

    footer {
        clear: both;
        padding: 20px;
        background-color: lightgray;
    }
</style>

<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
</div>

<footer>
    Footer Content
</footer>
```

## **20. پروژه کوچک (Mini Project)**

### **پروژه: ساخت صفحه وب چندستونه با Float**

یک صفحه وب ساده طراحی کنید که از روش Float برای چیدمان عناصر استفاده کند.

**الزامات پروژه:**

1. یک Header در بالای صفحه ایجاد کنید.
    
2. یک Navigation Bar زیر Header قرار دهید.
    
3. بخش اصلی صفحه را به دو ستون تقسیم کنید.
    
4. ستون اول شامل Main Content باشد.
    
5. ستون دوم شامل Sidebar باشد.
    
6. عرض Main Content برابر 70 درصد و Sidebar برابر 30 درصد باشد.
    
7. برای مدیریت Floatها از Clearfix یا `display: flow-root` استفاده کنید.
    
8. یک Footer در پایین صفحه قرار دهید.
    
9. از `box-sizing: border-box` استفاده کنید.
    
10. با Media Query صفحه را برای نمایشگرهای کوچک Responsive کنید.
    
11. ظاهر صفحه را با رنگ‌ها، Padding و Margin مناسب بهبود دهید.
    

**هدف پروژه:** تمرین استفاده از Float، Clear، Clearfix، Box Sizing و Responsive Design در یک Layout واقعی.

## **21. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. ویژگی `float` در CSS چه کاربردی دارد؟
    
2. مقادیر اصلی ویژگی Float کدام‌اند؟
    
3. تفاوت `float: left` و `float: right` چیست؟
    
4. مقدار `float: none` چه کاری انجام می‌دهد؟
    
5. چرا Float در ابتدا برای تصاویر طراحی شد؟
    
6. Text Wrapping چیست؟
    
7. Float چه تأثیری بر Normal Flow دارد؟
    
8. ویژگی `clear` چه کاربردی دارد؟
    
9. تفاوت `clear: left` و `clear: right` چیست؟
    
10. مقدار `clear: both` چه کاری انجام می‌دهد؟
    
11. مشکل Collapsed Parent چیست؟
    
12. چرا Parent ممکن است ارتفاع فرزندان Float خود را محاسبه نکند؟
    
13. Clearfix چیست؟
    
14. چگونه با Pseudo-element یک Clearfix ایجاد می‌کنیم؟
    
15. تفاوت Clearfix و `display: flow-root` چیست؟
    
16. چرا استفاده از `overflow: hidden` برای حل Collapsed Parent ممکن است مشکل‌ساز باشد؟
    
17. چرا در Layoutهای Float از `box-sizing: border-box` استفاده می‌کنیم؟
    
18. چگونه با Float یک Layout دو ستونه ایجاد می‌کنیم؟
    
19. چگونه با Media Query یک Float Layout را Responsive می‌کنیم؟
    
20. مهم‌ترین محدودیت Float در ساخت Layoutهای مدرن چیست؟
    
21. چرا ستون‌های Float الزاماً ارتفاع یکسانی ندارند؟
    
22. تفاوت Float و Flexbox چیست؟
    
23. تفاوت Flexbox و Grid چیست؟
    
24. در چه شرایطی هنوز استفاده از Float مناسب است؟
    
25. چرا برای Layoutهای جدید معمولاً Flexbox و Grid توصیه می‌شوند؟
    

## **22. جمع‌بندی (Summary)**

در این فصل با ویژگی `float` و کاربرد آن در طراحی Layout صفحات وب آشنا شدیم.

مهم‌ترین مباحث:

- `float` برای شناور کردن عناصر در سمت چپ یا راست استفاده می‌شود.
    
- مقادیر اصلی آن `left`، `right` و `none` هستند.
    
- Float امکان قرار گرفتن متن در اطراف تصاویر را فراهم می‌کند.
    
- `clear` برای جلوگیری از قرارگیری عناصر بعدی در کنار Floatها استفاده می‌شود.
    
- `clear: both` هر دو جهت را پاک‌سازی می‌کند.
    
- Collapsed Parent یکی از مشکلات رایج Float است.
    
- Clearfix و `display: flow-root` برای حل مشکل ارتفاع Parent کاربرد دارند.
    
- با Float می‌توان Layoutهای دو و سه ستونه ساخت.
    
- Media Query امکان تغییر عرض ستون‌ها در اندازه‌های مختلف صفحه را فراهم می‌کند.
    
- Flexbox و Grid برای ساخت Layoutهای مدرن، ابزارهای مناسب‌تر و قدرتمندتری هستند.
    

**قاعده مهم برای استفاده از Float در پروژه‌های امروزی:**

- برای قرار دادن تصویر در کنار متن از `float` استفاده کنید.
    
- برای Layoutهای یک‌بعدی از Flexbox استفاده کنید.
    
- برای Layoutهای دوبعدی از Grid استفاده کنید.
    
- برای نگهداری پروژه‌های قدیمی، رفتار Float و Clear را به‌خوبی بشناسید.
    

---