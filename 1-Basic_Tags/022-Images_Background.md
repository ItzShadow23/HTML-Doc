# **فصل 22 - HTML Background Images (تصاویر پس‌زمینه در HTML)**

## **1. مقدمه**

در طراحی صفحات وب، تصاویر همیشه به‌عنوان محتوای مستقل نمایش داده نمی‌شوند. گاهی از تصاویر برای ایجاد پس‌زمینه (Background) عناصر یا کل صفحه استفاده می‌کنیم.

برای مثال:

- قرار دادن تصویر پس‌زمینه برای کل صفحه وب.
    
- نمایش تصویر پس‌زمینه در یک پاراگراف.
    
- ایجاد پس‌زمینه تصویری برای بخش معرفی وب‌سایت (Hero Section).
    
- استفاده از تصاویر تزئینی در کارت‌ها و بخش‌های مختلف صفحه.
    
- ایجاد پس‌زمینه‌هایی که متناسب با اندازه صفحه تغییر می‌کنند.
    

برای این کار از ویژگی CSS به نام `background-image` استفاده می‌کنیم.

**نکته:** تصاویر پس‌زمینه با تگ `<img>` تفاوت دارند. تصویر پس‌زمینه معمولاً برای زیبایی و طراحی استفاده می‌شود، درحالی‌که `<img>` برای نمایش تصاویر به‌عنوان بخشی از محتوای صفحه مناسب است.

## **2. ویژگی background-image**

ویژگی `background-image` برای قرار دادن تصویر در پس‌زمینه یک عنصر HTML استفاده می‌شود.

این ویژگی متعلق به CSS است، اما می‌توانیم آن را از طریق HTML و ویژگی `style` نیز اعمال کنیم.

### **Syntax**

```
selector {
    background-image: url("image.jpg");
}
```

در این ساختار:

- `selector`: عنصر HTML موردنظر را انتخاب می‌کند.
    
- `background-image`: ویژگی تعیین تصویر پس‌زمینه است.
    
- `url()`: آدرس تصویر را مشخص می‌کند.
    

### **مثال ساده با Inline CSS**

```
<p style="background-image: url('background.jpg');">
    This is a paragraph with a background image.
</p>
```

در این مثال، تصویر `background.jpg` به‌عنوان پس‌زمینه پاراگراف نمایش داده می‌شود.

### **مثال با Internal CSS**

می‌توانیم به‌جای استفاده از `style` در تگ HTML، از عنصر `<style>` استفاده کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Background Image</title>

    <style>
        p {
            background-image: url("background.jpg");
        }
    </style>
</head>
<body>

    <p>
        This paragraph has a background image.
    </p>

</body>
</html>
```

در این روش، ظاهر عنصر از ساختار HTML جدا می‌شود.

### **مثال با External CSS**

در پروژه‌های واقعی بهتر است CSS را در فایل جداگانه قرار دهیم.

ساختار پروژه:

```
website/
│
├── index.html
├── css/
│   └── style.css
│
└── images/
    └── background.jpg
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Background Image</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <p class="intro">
        Welcome to my website.
    </p>

</body>
</html>
```

فایل `style.css`:

```
.intro {
    background-image: url("../images/background.jpg");
}
```

**نکته مهم:** مسیر `url()` در فایل CSS نسبت به محل همان فایل CSS محاسبه می‌شود، نه نسبت به فایل HTML.

## **3. تصویر پس‌زمینه برای کل صفحه (Background Image on a Page)**

اگر بخواهیم تمام صفحه وب دارای تصویر پس‌زمینه باشد، می‌توانیم ویژگی `background-image` را روی عنصر `<body>` اعمال کنیم.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Page Background</title>

    <style>
        body {
            background-image: url("background.jpg");
        }
    </style>
</head>
<body>

    <h1>Welcome to My Website</h1>
    <p>This page has a background image.</p>

</body>
</html>
```

در این مثال، تصویر به‌عنوان پس‌زمینه صفحه استفاده می‌شود.

### **چرا از body استفاده می‌کنیم؟**

عنصر `<body>` محتوای قابل مشاهده صفحه را در خود قرار می‌دهد.

بنابراین، اعمال تصویر پس‌زمینه روی آن یکی از روش‌های متداول برای ایجاد پس‌زمینه کل صفحه است.

**نکته:** اگر محتوای صفحه از ارتفاع صفحه نمایش بیشتر شود، رفتار پس‌زمینه به ویژگی‌هایی مانند `background-attachment` وابسته خواهد بود.

## **4. تکرار تصویر پس‌زمینه (Background Repeat)**

به‌صورت پیش‌فرض، اگر اندازه تصویر پس‌زمینه از عنصر کوچک‌تر باشد، مرورگر تصویر را در جهت افقی و عمودی تکرار می‌کند تا فضای عنصر را پوشش دهد.

این رفتار با ویژگی `background-repeat` کنترل می‌شود.

### **مثال بدون تنظیم background-repeat**

```
<style>
    body {
        background-image: url("pattern.png");
    }
</style>
```

اگر تصویر کوچک باشد، ممکن است چندین بار در صفحه تکرار شود.

### **جلوگیری از تکرار تصویر**

برای جلوگیری از تکرار تصویر از مقدار `no-repeat` استفاده می‌کنیم.

```
<style>
    body {
        background-image: url("background.jpg");
        background-repeat: no-repeat;
    }
</style>
```

در این مثال، تصویر فقط یک بار نمایش داده می‌شود.

### **مقادیر مهم background-repeat**

|Value|توضیح|
|---|---|
|`repeat`|تکرار تصویر در هر دو جهت|
|`repeat-x`|تکرار افقی|
|`repeat-y`|تکرار عمودی|
|`no-repeat`|جلوگیری از تکرار|
|`space`|تکرار تصویر با فاصله‌های توزیع‌شده|
|`round`|تغییر اندازه تصاویر تکرارشونده برای جا شدن در محدوده|

### **مثال repeat-x**

```
<style>
    .box {
        width: 500px;
        height: 200px;
        background-image: url("pattern.png");
        background-repeat: repeat-x;
    }
</style>

<div class="box"></div>
```

تصویر فقط در جهت افقی تکرار می‌شود.

### **مثال repeat-y**

```
<style>
    .box {
        width: 300px;
        height: 500px;
        background-image: url("pattern.png");
        background-repeat: repeat-y;
    }
</style>

<div class="box"></div>
```

تصویر فقط در جهت عمودی تکرار می‌شود.

### **چه زمانی از repeat استفاده کنیم؟**

- برای ایجاد الگوهای تکرارشونده (Patterns).
    
- برای پس‌زمینه‌های کوچک و تزئینی.
    
- برای ایجاد بافت‌های گرافیکی.
    
- برای پس‌زمینه‌هایی که به تکرار منظم نیاز دارند.
    

## **5. پوشش کامل عنصر با تصویر (Background Cover)**

گاهی می‌خواهیم تصویر پس‌زمینه تمام فضای یک عنصر را پوشش دهد؛ بدون اینکه نسبت ابعاد تصویر خراب شود.

برای این کار از ویژگی `background-size` با مقدار `cover` استفاده می‌کنیم.

### **Syntax**

```
selector {
    background-image: url("background.jpg");
    background-size: cover;
}
```

### **مثال**

```
<style>
    .hero {
        width: 100%;
        height: 400px;

        background-image: url("background.jpg");
        background-size: cover;
        background-repeat: no-repeat;
    }
</style>

<div class="hero">
    <h1>Welcome to My Website</h1>
</div>
```

در این مثال:

- تصویر تمام محدوده `.hero` را پوشش می‌دهد.
    
- نسبت ابعاد اصلی تصویر حفظ می‌شود.
    
- ممکن است بخشی از تصویر بریده شود.
    

### **cover چگونه کار می‌کند؟**

فرض کنید:

- تصویر اصلی: `1200 × 800`
    
- محدوده عنصر: `600 × 300`
    

مرورگر تصویر را به اندازه‌ای تغییر می‌دهد که تمام محدوده عنصر پوشش داده شود.

در این شرایط ممکن است بخشی از تصویر از محدوده عنصر خارج شود.

**نکته مهم:** مقدار `cover` تصویر را کشیده و فشرده نمی‌کند؛ بلکه آن را با حفظ نسبت ابعاد بزرگ یا کوچک می‌کند و در صورت نیاز بخشی از آن را برش می‌دهد.

## **6. کشیده شدن تصویر پس‌زمینه (Background Stretch)**

اگر بخواهیم تصویر دقیقاً به اندازه عنصر تغییر ابعاد دهد، می‌توانیم از مقدار `100% 100%` برای `background-size` استفاده کنیم.

### **مثال**

```
<style>
    body {
        background-image: url("background.jpg");
        background-repeat: no-repeat;
        background-size: 100% 100%;
    }
</style>
```

در این مثال:

- مقدار اول، عرض تصویر را برابر با 100 درصد عرض عنصر می‌کند.
    
- مقدار دوم، ارتفاع تصویر را برابر با 100 درصد ارتفاع عنصر می‌کند.
    

### **تفاوت cover و 100% 100%**

|ویژگی|`cover`|`100% 100%`|
|---|---|---|
|پوشش کامل عنصر|بله|بله|
|حفظ نسبت ابعاد|بله|خیر|
|احتمال برش تصویر|بله|خیر|
|احتمال کشیدگی تصویر|خیر|بله|
|کاربرد|پس‌زمینه حرفه‌ای و طبیعی|زمانی که تغییر نسبت ابعاد قابل قبول است|

مثال مقایسه:

```
/* Preserve image proportions */
.cover {
    background-size: cover;
}

/* Stretch image to fill the element */
.stretch {
    background-size: 100% 100%;
}
```

## **7. ثابت نگه داشتن تصویر پس‌زمینه (Background Attachment)**

ویژگی `background-attachment` مشخص می‌کند تصویر پس‌زمینه هنگام پیمایش صفحه (Scrolling) چگونه رفتار کند.

در صفحه W3Schools، از مقدار `fixed` در کنار `cover` برای ساخت پس‌زمینه تمام‌صفحه استفاده شده است.

### **مثال**

```
<style>
    body {
        background-image: url("background.jpg");
        background-repeat: no-repeat;
        background-attachment: fixed;
        background-size: cover;
    }
</style>
```

### **مقادیر background-attachment**

|Value|توضیح|
|---|---|
|`scroll`|پس‌زمینه همراه با محتوای عنصر حرکت می‌کند.|
|`fixed`|پس‌زمینه نسبت به Viewport ثابت می‌ماند.|
|`local`|پس‌زمینه همراه با محتوای قابل پیمایش عنصر حرکت می‌کند.|

### **مقدار scroll**

```
body {
    background-attachment: scroll;
}
```

این مقدار پیش‌فرض است.

### **مقدار fixed**

```
body {
    background-attachment: fixed;
}
```

در این حالت، پس‌زمینه هنگام پیمایش صفحه نسبت به پنجره مرورگر ثابت می‌ماند.

### **مقدار local**

```
.box {
    overflow: auto;
    background-attachment: local;
}
```

این مقدار برای عناصری کاربرد دارد که محتوای داخلی آن‌ها قابلیت Scroll دارد.

**نکته:** رفتار `background-attachment: fixed` ممکن است در برخی مرورگرهای موبایل محدود یا متفاوت باشد. بنابراین برای طراحی واکنش‌گرا نباید تنها به آن وابسته باشیم.

## **8. تعیین موقعیت تصویر پس‌زمینه (Background Position)**

به‌صورت پیش‌فرض، تصویر پس‌زمینه در موقعیت بالا و سمت چپ عنصر قرار می‌گیرد.

برای تغییر محل قرارگیری تصویر از ویژگی `background-position` استفاده می‌کنیم.

### **Syntax**

```
selector {
    background-position: value;
}
```

### **مقادیر پرکاربرد**

|Value|توضیح|
|---|---|
|`left`|سمت چپ|
|`right`|سمت راست|
|`top`|بالا|
|`bottom`|پایین|
|`center`|مرکز|
|`left top`|بالا و چپ|
|`right bottom`|پایین و راست|
|`center center`|مرکز افقی و عمودی|

### **مثال**

```
<style>
    .hero {
        width: 100%;
        height: 400px;
        background-image: url("background.jpg");
        background-repeat: no-repeat;
        background-size: cover;
        background-position: center;
    }
</style>

<div class="hero">
    <h1>Welcome</h1>
</div>
```

در این مثال، تصویر از مرکز عنصر تنظیم می‌شود.

### **استفاده از درصد**

می‌توان موقعیت تصویر را با درصد نیز مشخص کرد:

```
.hero {
    background-position: 50% 50%;
}
```

- مقدار اول موقعیت افقی را مشخص می‌کند.
    
- مقدار دوم موقعیت عمودی را مشخص می‌کند.
    

مقادیر زیر نیز معتبر هستند:

```
.hero {
    background-position: 25% 50%;
}
```

در این مثال، موقعیت افقی تصویر روی 25 درصد و موقعیت عمودی روی 50 درصد تنظیم شده است.

### **استفاده از واحدهای طولی**

```
.hero {
    background-position: 20px 30px;
}
```

در این حالت، موقعیت تصویر با استفاده از فاصله‌های مشخص تنظیم می‌شود.

## **9. کنترل اندازه تصویر با background-size**

ویژگی `background-size` فقط به `cover` محدود نیست و می‌توانیم اندازه تصویر را به روش‌های مختلف کنترل کنیم.

### **مقادیر مهم**

|Value|توضیح|
|---|---|
|`auto`|استفاده از اندازه طبیعی تصویر|
|`cover`|پوشش کامل محدوده با حفظ نسبت ابعاد|
|`contain`|نمایش کامل تصویر با حفظ نسبت ابعاد|
|`100% 100%`|پر کردن محدوده با تغییر احتمالی نسبت ابعاد|
|`300px 200px`|تعیین عرض و ارتفاع مشخص|

### **مثال contain**

```
<style>
    .box {
        width: 500px;
        height: 300px;

        background-image: url("image.jpg");
        background-repeat: no-repeat;
        background-size: contain;
        background-position: center;
    }
</style>

<div class="box"></div>
```

در این مثال:

- کل تصویر در محدوده عنصر قرار می‌گیرد.
    
- نسبت ابعاد تصویر حفظ می‌شود.
    
- ممکن است بخشی از محدوده عنصر خالی بماند.
    

### **تفاوت cover و contain**

|ویژگی|`cover`|`contain`|
|---|---|---|
|نمایش کامل تصویر|لزوماً خیر|بله|
|پوشش کامل عنصر|بله|لزوماً خیر|
|حفظ نسبت ابعاد|بله|بله|
|برش تصویر|ممکن است|خیر|
|ایجاد فضای خالی|معمولاً خیر|ممکن است|

## **10. استفاده از چند تصویر پس‌زمینه (Multiple Background Images)**

CSS امکان استفاده از چند تصویر پس‌زمینه را برای یک عنصر فراهم می‌کند.

برای این کار، آدرس تصاویر را با کاما از یکدیگر جدا می‌کنیم.

### **Syntax**

```
selector {
    background-image: url("image1.png"), url("image2.jpg");
}
```

اولین تصویر در فهرست، در لایه بالاتری قرار می‌گیرد.

### **مثال**

```
<style>
    .hero {
        width: 100%;
        height: 400px;

        background-image:
            url("logo.png"),
            url("background.jpg");

        background-repeat:
            no-repeat,
            no-repeat;

        background-position:
            top right,
            center;

        background-size:
            100px,
            cover;
    }
</style>

<div class="hero"></div>
```

در این مثال:

- `logo.png` در لایه بالایی قرار می‌گیرد.
    
- `background.jpg` تصویر پس‌زمینه اصلی است.
    
- هر تصویر تنظیمات مستقل خود را دارد.
    

### **ترتیب لایه‌ها**

```
background-image:
    url("foreground.png"),
    url("middle.png"),
    url("background.jpg");
```

ترتیب لایه‌ها از بالا به پایین است:

1. `foreground.png`
    
2. `middle.png`
    
3. `background.jpg`
    

**نکته:** برای کنترل چند تصویر، تعداد مقادیر ویژگی‌هایی مانند `background-position` و `background-size` باید با ترتیب تصاویر هماهنگ باشد.

## **11. استفاده از رنگ روی تصویر پس‌زمینه (Background Overlay)**

گاهی می‌خواهیم روی تصویر پس‌زمینه یک لایه رنگی قرار دهیم تا متن روی تصویر خواناتر باشد.

این روش در Hero Section، بنرها و کارت‌های تصویری بسیار کاربرد دارد.

### **روش اول: استفاده از linear-gradient**

```
<style>
    .hero {
        width: 100%;
        height: 400px;

        background-image:
            linear-gradient(
                rgba(0, 0, 0, 0.5),
                rgba(0, 0, 0, 0.5)
            ),
            url("background.jpg");

        background-size: cover;
        background-position: center;
    }

    .hero h1 {
        color: white;
        text-align: center;
        padding-top: 150px;
    }
</style>

<div class="hero">
    <h1>Welcome to My Website</h1>
</div>
```

در این مثال:

- `linear-gradient()` یک لایه رنگی ایجاد می‌کند.
    
- `rgba(0, 0, 0, 0.5)` رنگ مشکی با شفافیت 50 درصد است.
    
- تصویر در لایه زیرین قرار می‌گیرد.
    
- متن روی تصویر نمایش داده می‌شود.
    

### **روش دوم: استفاده از pseudo-element**

می‌توانیم با استفاده از `::before` یک لایه جداگانه روی پس‌زمینه ایجاد کنیم.

```
<style>
    .hero {
        position: relative;
        height: 400px;

        background-image: url("background.jpg");
        background-size: cover;
        background-position: center;
    }

    .hero::before {
        content: "";
        position: absolute;
        inset: 0;
        background: rgba(0, 0, 0, 0.5);
    }

    .hero h1 {
        position: relative;
        color: white;
    }
</style>

<div class="hero">
    <h1>Welcome</h1>
</div>
```

ویژگی `inset: 0` باعث می‌شود لایه روی تمام محدوده عنصر قرار بگیرد.

## **12. ویژگی background در CSS**

تا اینجا ویژگی‌های مختلف پس‌زمینه را به‌صورت جداگانه بررسی کردیم.

CSS همچنین یک ویژگی کوتاه‌نویسی (Shorthand) به نام `background` دارد که امکان تعریف چند ویژگی پس‌زمینه را در یک دستور فراهم می‌کند.

### **مثال**

```
.hero {
    background:
        url("background.jpg")
        center / cover
        no-repeat
        fixed;
}
```

این دستور چند تنظیم را هم‌زمان مشخص می‌کند:

- تصویر پس‌زمینه.
    
- موقعیت تصویر.
    
- اندازه تصویر.
    
- جلوگیری از تکرار.
    
- ثابت بودن تصویر هنگام Scroll.
    

### **مقایسه روش جداگانه و Shorthand**

روش جداگانه:

```
.hero {
    background-image: url("background.jpg");
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    background-attachment: fixed;
}
```

روش کوتاه‌نویسی:

```
.hero {
    background: url("background.jpg") center / cover no-repeat fixed;
}
```

هر دو روش معتبر هستند.

**نکته:** ویژگی `background` یک Shorthand است و می‌تواند مقادیر برخی ویژگی‌های پس‌زمینه را نیز به مقدار اولیه برگرداند. هنگام استفاده در پروژه‌های بزرگ باید به ترتیب تعریف قوانین CSS توجه کنید.

## **13. تفاوت Background Image با img**

هر دو روش برای نمایش تصویر در صفحه وب استفاده می‌شوند، اما کاربرد آن‌ها یکسان نیست.

### **استفاده از img**

```
<img
    src="product.jpg"
    alt="A laptop on a desk"
>
```

در این روش، تصویر بخشی از محتوای HTML است.

### **استفاده از background-image**

```
<div class="product">
    <h2>Our Products</h2>
</div>

<style>
    .product {
        height: 300px;
        background-image: url("product.jpg");
        background-size: cover;
    }
</style>
```

در این روش، تصویر به‌عنوان بخشی از طراحی عنصر استفاده می‌شود.

### **مقایسه**

|ویژگی|`<img>`|`background-image`|
|---|---|---|
|نوع|عنصر HTML|ویژگی CSS|
|متن جایگزین alt|دارد|ندارد|
|مناسب تصاویر محتوایی|بله|معمولاً خیر|
|مناسب تصاویر تزئینی|قابل استفاده|بسیار مناسب|
|کنترل برش|`object-fit`|`background-size`|
|کنترل موقعیت|با CSS|`background-position`|
|قرار گرفتن در جریان محتوای صفحه|بله|خیر|

### **چه زمانی از کدام استفاده کنیم؟**

از `<img>` استفاده کنید اگر:

- تصویر اطلاعات مهمی منتقل می‌کند.
    
- تصویر بخشی از محتوای مقاله است.
    
- تصویر محصول یا شخص را نمایش می‌دهید.
    
- به متن جایگزین برای دسترس‌پذیری نیاز دارید.
    

از `background-image` استفاده کنید اگر:

- تصویر صرفاً تزئینی است.
    
- می‌خواهید متن روی تصویر قرار بگیرد.
    
- تصویر باید محدوده مشخصی را با `cover` بپوشاند.
    
- به چند لایه تصویری یا رنگی نیاز دارید.
    

## **14. نکات تکمیلی و کاربردی (Beyond the Source)**

### **14.1. استفاده از Background Gradient بدون تصویر**

ویژگی `background-image` فقط برای فایل‌های تصویری نیست. می‌توانیم از Gradientها نیز استفاده کنیم.

```
.hero {
    background-image: linear-gradient(
        to right,
        #1e3a8a,
        #60a5fa
    );
}
```

در این مثال، یک گرادیان رنگی از چپ به راست ایجاد می‌شود.

### **14.2. استفاده از radial-gradient**

```
.box {
    background-image: radial-gradient(
        circle,
        #ffffff,
        #2563eb
    );
}
```

در این مثال، تغییر رنگ به‌صورت شعاعی از مرکز به اطراف انجام می‌شود.

### **14.3. استفاده از background-color**

می‌توانیم علاوه بر تصویر، یک رنگ پس‌زمینه نیز مشخص کنیم.

```
.hero {
    background-color: #1e293b;
    background-image: url("background.jpg");
    background-size: cover;
}
```

اگر تصویر بارگذاری نشود، رنگ پس‌زمینه می‌تواند به‌عنوان جایگزین بصری نمایش داده شود.

### **14.4. استفاده از background-position با background-size**

می‌توانیم موقعیت و اندازه تصویر را هم‌زمان کنترل کنیم.

```
.hero {
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center top;
    background-repeat: no-repeat;
}
```

این روش زمانی مفید است که بخش مهم تصویر در قسمت بالایی آن قرار دارد.

### **14.5. مدیریت ارتفاع Hero Section**

برای ساخت بخش معرفی سایت، معمولاً از `min-height` استفاده می‌کنیم.

```
.hero {
    min-height: 500px;

    background-image: url("hero.jpg");
    background-size: cover;
    background-position: center;

    display: flex;
    align-items: center;
    justify-content: center;
}
```

مزیت `min-height` نسبت به `height` این است که اگر محتوای داخل بخش بیشتر شود، عنصر می‌تواند بزرگ‌تر شود.

### **14.6. استفاده از background-origin**

ویژگی `background-origin` مشخص می‌کند موقعیت و محدوده محاسبه تصویر پس‌زمینه از کدام بخش Box Model آغاز شود.

مقادیر:

|Value|توضیح|
|---|---|
|`padding-box`|محدوده Padding Box|
|`border-box`|محدوده Border Box|
|`content-box`|محدوده Content Box|

مثال:

```
.box {
    padding: 30px;
    border: 10px solid black;

    background-image: url("pattern.jpg");
    background-origin: content-box;
}
```

### **14.7. استفاده از background-clip**

ویژگی `background-clip` مشخص می‌کند تصویر یا رنگ پس‌زمینه تا کدام قسمت Box Model نمایش داده شود.

مقادیر:

|Value|توضیح|
|---|---|
|`border-box`|پس‌زمینه تا زیر Border نمایش داده می‌شود.|
|`padding-box`|پس‌زمینه تا محدوده Padding نمایش داده می‌شود.|
|`content-box`|پس‌زمینه فقط در محدوده Content نمایش داده می‌شود.|
|`text`|پس‌زمینه در محدوده متن نمایش داده می‌شود.|

مثال:

```
.box {
    background-image: url("pattern.jpg");
    background-clip: content-box;
}
```

### **14.8. استفاده از background-blend-mode**

ویژگی `background-blend-mode` نحوه ترکیب رنگ پس‌زمینه و تصاویر چندلایه را مشخص می‌کند.

```
.hero {
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)),
        url("background.jpg");

    background-blend-mode: multiply;
    background-size: cover;
}
```

مقادیر متداول:

- `normal`
    
- `multiply`
    
- `screen`
    
- `overlay`
    
- `darken`
    
- `lighten`
    
- `soft-light`
    
- `hard-light`
    

این ویژگی برای ایجاد افکت‌های بصری روی تصاویر کاربرد دارد.

### **14.9. بهینه‌سازی تصاویر پس‌زمینه**

تصاویر پس‌زمینه نیز مانند تصاویر معمولی می‌توانند روی عملکرد وب‌سایت تأثیر بگذارند.

نکات مهم:

- از تصاویر با ابعاد متناسب با کاربرد استفاده کنید.
    
- تصاویر را با فرمت‌هایی مانند WebP و AVIF بهینه کنید.
    
- از تصاویر بسیار حجیم برای بخش‌های کوچک استفاده نکنید.
    
- برای تصویر اصلی صفحه، اولویت بارگذاری را در نظر بگیرید.
    
- در صورت نیاز، برای دستگاه‌های مختلف تصاویر متفاوت تعریف کنید.
    

**نکته:** ویژگی `loading="lazy"` برای `<img>` وجود دارد، اما ویژگی مستقیمی با همین نام برای `background-image` نداریم. برای بارگذاری تنبل پس‌زمینه‌ها باید از روش‌هایی مانند CSS مبتنی بر کلاس و JavaScript استفاده کرد.

### **14.10. تفاوت background-size با object-fit**

این دو ویژگی از نظر کاربرد شبیه هستند، اما روی عناصر متفاوتی اعمال می‌شوند.

```
/* For background images */
.hero {
    background-image: url("photo.jpg");
    background-size: cover;
}
```

```
/* For img elements */
img {
    width: 100%;
    height: 300px;
    object-fit: cover;
}
```

- `background-size` برای تصویر پس‌زمینه استفاده می‌شود.
    
- `object-fit` برای کنترل نحوه نمایش محتوای یک عنصر مانند `<img>` استفاده می‌شود.
    

## **15. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از background-image بدون url()**

```
body {
    background-image: "background.jpg";
}
```

روش صحیح:

```
body {
    background-image: url("background.jpg");
}
```

### **اشتباه 2: مسیر اشتباه تصویر**

```
.hero {
    background-image: url("background.jpg");
}
```

اگر فایل CSS داخل پوشه `css` باشد و تصویر داخل پوشه `images` قرار داشته باشد، مسیر بالا ممکن است اشتباه باشد.

روش صحیح:

```
.hero {
    background-image: url("../images/background.jpg");
}
```

### **اشتباه 3: تکرار ناخواسته تصویر**

```
body {
    background-image: url("pattern.jpg");
}
```

اگر نمی‌خواهید تصویر تکرار شود:

```
body {
    background-image: url("pattern.jpg");
    background-repeat: no-repeat;
}
```

### **اشتباه 4: استفاده از cover بدون تعیین ارتفاع مناسب**

```
.hero {
    background-image: url("background.jpg");
    background-size: cover;
}
```

اگر عنصر ارتفاع مناسبی نداشته باشد، ممکن است فضای کافی برای نمایش پس‌زمینه وجود نداشته باشد.

روش بهتر:

```
.hero {
    min-height: 500px;
    background-image: url("background.jpg");
    background-size: cover;
    background-position: center;
}
```

### **اشتباه 5: اشتباه گرفتن cover و contain**

```
.hero {
    background-size: contain;
}
```

اگر هدف پوشش کامل محدوده عنصر باشد، معمولاً باید از `cover` استفاده کنید.

```
.hero {
    background-size: cover;
}
```

### **اشتباه 6: خراب شدن نسبت ابعاد تصویر**

```
.hero {
    background-size: 100% 100%;
}
```

این دستور ممکن است تصویر را بکشد.

اگر حفظ نسبت ابعاد مهم است:

```
.hero {
    background-size: cover;
}
```

### **اشتباه 7: استفاده از تصویر پس‌زمینه برای محتوای مهم**

اگر تصویر اطلاعات مهمی منتقل می‌کند، استفاده از `background-image` می‌تواند مشکل دسترس‌پذیری ایجاد کند؛ زیرا ویژگی `alt` ندارد.

برای چنین تصاویری بهتر است از `<img>` استفاده کنید.

## **16. نکات کلیدی (Key Notes)**

- ویژگی `background-image` برای قرار دادن تصویر در پس‌زمینه عناصر استفاده می‌شود.
    
- `background-image` یک ویژگی CSS است.
    
- برای تعیین تصویر از تابع `url()` استفاده می‌کنیم.
    
- برای پس‌زمینه کل صفحه معمولاً از عنصر `body` استفاده می‌شود.
    
- ویژگی `background-repeat` نحوه تکرار تصویر را کنترل می‌کند.
    
- مقدار `no-repeat` از تکرار تصویر جلوگیری می‌کند.
    
- مقدار `repeat-x` تصویر را افقی تکرار می‌کند.
    
- مقدار `repeat-y` تصویر را عمودی تکرار می‌کند.
    
- ویژگی `background-size` اندازه تصویر پس‌زمینه را کنترل می‌کند.
    
- مقدار `cover` تمام محدوده عنصر را با حفظ نسبت ابعاد پوشش می‌دهد.
    
- مقدار `contain` کل تصویر را بدون برش در محدوده قرار می‌دهد.
    
- مقدار `100% 100%` ممکن است نسبت ابعاد تصویر را تغییر دهد.
    
- ویژگی `background-position` محل قرارگیری تصویر را مشخص می‌کند.
    
- ویژگی `background-attachment` رفتار تصویر هنگام Scroll را کنترل می‌کند.
    
- مقدار `fixed` تصویر را نسبت به Viewport ثابت نگه می‌دارد.
    
- با استفاده از کاما می‌توان چند تصویر پس‌زمینه تعریف کرد.
    
- با `linear-gradient()` می‌توان لایه رنگی روی تصویر ایجاد کرد.
    
- ویژگی `background` نسخه کوتاه‌نویسی چند ویژگی پس‌زمینه است.
    
- تصاویر پس‌زمینه معمولاً برای محتوای تزئینی مناسب‌تر هستند.
    
- برای تصاویر محتوایی بهتر است از `<img>` استفاده شود.
    
- مسیر تصاویر در CSS نسبت به فایل CSS محاسبه می‌شود.
    

## **17. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Background Image|تصویر پس‌زمینه|
|Background Color|رنگ پس‌زمینه|
|Background Repeat|تکرار پس‌زمینه|
|Background Size|اندازه پس‌زمینه|
|Background Position|موقعیت پس‌زمینه|
|Background Attachment|نحوه اتصال پس‌زمینه|
|Background Cover|پوشش کامل محدوده|
|Background Stretch|کشیده شدن تصویر|
|Background Overlay|لایه روی تصویر پس‌زمینه|
|Background Gradient|گرادیان پس‌زمینه|
|Background Shorthand|ویژگی کوتاه‌نویسی پس‌زمینه|
|Repeat|تکرار|
|No Repeat|عدم تکرار|
|Cover|پوشش کامل|
|Contain|قرارگیری کامل|
|Fixed|ثابت|
|Scroll|پیمایش|
|Viewport|محدوده قابل مشاهده مرورگر|
|CSS Selector|انتخاب‌گر CSS|
|Hero Section|بخش اصلی معرفی صفحه|
|Multiple Backgrounds|چند پس‌زمینه|
|Image Layer|لایه تصویر|
|Overlay|لایه رویی|
|Opacity|میزان کدری یا شفافیت|
|Gradient|گرادیان|
|Background Origin|مبدأ محدوده پس‌زمینه|
|Background Clip|محدوده نمایش پس‌زمینه|
|Blend Mode|حالت ترکیب|
|Image Optimization|بهینه‌سازی تصویر|

## **18. تمرین‌ها (Exercises)**

### **تمرین 1: تصویر پس‌زمینه پاراگراف**

یک پاراگراف ایجاد کنید و با استفاده از Inline CSS برای آن تصویر پس‌زمینه قرار دهید.

### **تمرین 2: تصویر پس‌زمینه با Internal CSS**

با استفاده از عنصر `<style>`، برای تمام پاراگراف‌های صفحه تصویر پس‌زمینه تعریف کنید.

### **تمرین 3: پس‌زمینه کل صفحه**

یک تصویر را به‌عنوان پس‌زمینه کل صفحه وب تنظیم کنید.

### **تمرین 4: جلوگیری از تکرار**

برای تصویر پس‌زمینه صفحه، کاری کنید که تصویر فقط یک بار نمایش داده شود.

### **تمرین 5: تکرار افقی و عمودی**

یک تصویر کوچک را به‌صورت جداگانه با دو مقدار زیر آزمایش کنید:

- `repeat-x`
    
- `repeat-y`
    

### **تمرین 6: پوشش کامل عنصر**

یک بخش با عرض 100 درصد و ارتفاع 400 پیکسل بسازید و تصویر پس‌زمینه آن را با `cover` تنظیم کنید.

### **تمرین 7: جلوگیری از برش تصویر**

یک عنصر ایجاد کنید و با استفاده از `contain` کاری کنید که کل تصویر داخل محدوده آن نمایش داده شود.

### **تمرین 8: تغییر موقعیت تصویر**

یک تصویر پس‌زمینه ایجاد کنید و آن را در موقعیت‌های زیر قرار دهید:

- `center`
    
- `top right`
    
- `bottom left`
    

### **تمرین 9: تصویر ثابت**

برای صفحه‌ای با محتوای طولانی، تصویر پس‌زمینه را با `background-attachment: fixed` تنظیم کنید.

### **تمرین 10: چند تصویر پس‌زمینه**

برای یک عنصر، 2 تصویر پس‌زمینه تعریف کنید و موقعیت هرکدام را به‌صورت مستقل مشخص کنید.

### **تمرین 11: ایجاد Overlay**

یک Hero Section طراحی کنید که تصویر پس‌زمینه آن دارای یک لایه مشکی نیمه‌شفاف باشد و متن سفید روی آن قرار بگیرد.

### **تمرین 12: استفاده از Background Shorthand**

با استفاده از ویژگی `background`، تصویر، موقعیت، اندازه، تکرار و نحوه اتصال پس‌زمینه را در یک دستور تعریف کنید.

## **19. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<p style="background-image: url('background.jpg');">
    This paragraph has a background image.
</p>
```

### **پاسخ تمرین 2**

```
<style>
    p {
        background-image: url("background.jpg");
    }
</style>

<p>First paragraph</p>
<p>Second paragraph</p>
```

### **پاسخ تمرین 3**

```
<style>
    body {
        background-image: url("background.jpg");
    }
</style>
```

### **پاسخ تمرین 4**

```
<style>
    body {
        background-image: url("background.jpg");
        background-repeat: no-repeat;
    }
</style>
```

### **پاسخ تمرین 5**

```
.horizontal {
    background-image: url("pattern.png");
    background-repeat: repeat-x;
}

.vertical {
    background-image: url("pattern.png");
    background-repeat: repeat-y;
}
```

### **پاسخ تمرین 6**

```
<style>
    .hero {
        width: 100%;
        height: 400px;

        background-image: url("hero.jpg");
        background-size: cover;
        background-position: center;
        background-repeat: no-repeat;
    }
</style>

<div class="hero"></div>
```

### **پاسخ تمرین 7**

```
<style>
    .box {
        width: 500px;
        height: 300px;

        background-image: url("image.jpg");
        background-size: contain;
        background-position: center;
        background-repeat: no-repeat;
    }
</style>

<div class="box"></div>
```

### **پاسخ تمرین 8**

```
.center {
    background-position: center;
}

.top-right {
    background-position: top right;
}

.bottom-left {
    background-position: bottom left;
}
```

### **پاسخ تمرین 9**

```
<style>
    body {
        background-image: url("background.jpg");
        background-repeat: no-repeat;
        background-attachment: fixed;
        background-size: cover;
    }

    .content {
        min-height: 2000px;
    }
</style>

<div class="content">
    <h1>Long Page</h1>
    <p>Scroll to see the background behavior.</p>
</div>
```

### **پاسخ تمرین 10**

```
<style>
    .hero {
        height: 400px;

        background-image:
            url("logo.png"),
            url("background.jpg");

        background-repeat:
            no-repeat,
            no-repeat;

        background-position:
            top right,
            center;

        background-size:
            100px,
            cover;
    }
</style>

<div class="hero"></div>
```

### **پاسخ تمرین 11**

```
<style>
    .hero {
        min-height: 400px;

        background-image:
            linear-gradient(
                rgba(0, 0, 0, 0.6),
                rgba(0, 0, 0, 0.6)
            ),
            url("hero.jpg");

        background-size: cover;
        background-position: center;

        display: flex;
        justify-content: center;
        align-items: center;
    }

    .hero h1 {
        color: white;
        font-size: 40px;
    }
</style>

<section class="hero">
    <h1>Welcome to Our Website</h1>
</section>
```

### **پاسخ تمرین 12**

```
.hero {
    background:
        url("background.jpg")
        center / cover
        no-repeat
        fixed;
}
```

## **20. پروژه کوچک (Mini Project)**

### **طراحی Hero Section با تصویر پس‌زمینه**

یک بخش معرفی برای وب‌سایت طراحی کنید که از تصویر پس‌زمینه استفاده می‌کند.

**الزامات پروژه:**

1. یک فایل HTML و یک فایل CSS ایجاد کنید.
    
2. یک Hero Section با ارتفاع مناسب طراحی کنید.
    
3. یک تصویر به‌عنوان پس‌زمینه قرار دهید.
    
4. از `background-size: cover` استفاده کنید.
    
5. موقعیت تصویر را با `background-position` تنظیم کنید.
    
6. از `background-repeat: no-repeat` استفاده کنید.
    
7. یک لایه Overlay روی تصویر ایجاد کنید.
    
8. یک عنوان اصلی و یک پاراگراف روی تصویر قرار دهید.
    
9. یک دکمه برای هدایت کاربر به بخش دیگری از سایت ایجاد کنید.
    
10. طراحی باید در صفحه‌نمایش‌های مختلف واکنش‌گرا باشد.
    
11. برای پس‌زمینه یک رنگ جایگزین تعیین کنید.
    
12. اندازه و کیفیت تصویر را برای وب بهینه کنید.
    

ساختار پیشنهادی:

```
hero-section/
│
├── index.html
│
├── css/
│   └── style.css
│
└── images/
    └── hero-background.jpg
```

## **21. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. ویژگی `background-image` چه کاربردی دارد؟
    
2. چگونه برای یک عنصر HTML تصویر پس‌زمینه تعریف می‌کنیم؟
    
3. چگونه برای کل صفحه تصویر پس‌زمینه قرار می‌دهیم؟
    
4. تفاوت Inline CSS و Internal CSS در تعریف تصویر پس‌زمینه چیست؟
    
5. ویژگی `background-repeat` چه کاربردی دارد؟
    
6. تفاوت `repeat-x` و `repeat-y` چیست؟
    
7. چگونه از تکرار تصویر پس‌زمینه جلوگیری می‌کنیم؟
    
8. ویژگی `background-size` چه کاری انجام می‌دهد؟
    
9. تفاوت `cover` و `contain` چیست؟
    
10. چرا استفاده از `100% 100%` ممکن است باعث تغییر نسبت ابعاد تصویر شود؟
    
11. ویژگی `background-position` چه کاربردی دارد؟
    
12. چگونه تصویر را در مرکز عنصر قرار می‌دهیم؟
    
13. ویژگی `background-attachment` چه کاری انجام می‌دهد؟
    
14. تفاوت مقادیر `fixed` و `scroll` چیست؟
    
15. مقدار `local` در `background-attachment` چه کاربردی دارد؟
    
16. چگونه چند تصویر پس‌زمینه برای یک عنصر تعریف می‌کنیم؟
    
17. ترتیب نمایش تصاویر در Multiple Background Images چگونه است؟
    
18. چگونه روی تصویر پس‌زمینه یک لایه رنگی ایجاد می‌کنیم؟
    
19. تفاوت `background-image` و `<img>` چیست؟
    
20. چرا استفاده از `background-image` برای تصاویر محتوایی همیشه مناسب نیست؟
    
21. ویژگی `background-origin` چه کاری انجام می‌دهد؟
    
22. تفاوت `background-origin` و `background-clip` چیست؟
    
23. ویژگی `background-blend-mode` چه کاربردی دارد؟
    
24. ویژگی `background` چه تفاوتی با `background-image` دارد؟
    
25. چرا بهینه‌سازی تصاویر پس‌زمینه اهمیت دارد؟
    

## **22. جمع‌بندی (Summary)**

در این فصل با نحوه استفاده از تصاویر پس‌زمینه در HTML و CSS آشنا شدیم.

ویژگی اصلی این فصل `background-image` است که برای قرار دادن تصویر در پس‌زمینه عناصر استفاده می‌شود.

مهم‌ترین ویژگی‌های مرتبط عبارت‌اند از:

|Property|کاربرد|
|---|---|
|`background-image`|تعیین تصویر پس‌زمینه|
|`background-color`|تعیین رنگ پس‌زمینه|
|`background-repeat`|کنترل تکرار تصویر|
|`background-size`|کنترل اندازه تصویر|
|`background-position`|تعیین موقعیت تصویر|
|`background-attachment`|تعیین رفتار تصویر هنگام Scroll|
|`background-origin`|تعیین مبدأ محدوده پس‌زمینه|
|`background-clip`|تعیین محدوده نمایش پس‌زمینه|
|`background-blend-mode`|تعیین نحوه ترکیب لایه‌های پس‌زمینه|
|`background`|تعریف کوتاه چند ویژگی پس‌زمینه|

مقادیر مهمی که یاد گرفتیم:

- `no-repeat`: جلوگیری از تکرار تصویر.
    
- `repeat-x`: تکرار افقی.
    
- `repeat-y`: تکرار عمودی.
    
- `cover`: پوشش کامل عنصر با حفظ نسبت ابعاد.
    
- `contain`: نمایش کامل تصویر با حفظ نسبت ابعاد.
    
- `fixed`: ثابت ماندن پس‌زمینه نسبت به Viewport.
    
- `scroll`: حرکت پس‌زمینه همراه با Scroll عنصر.
    

همچنین با مفاهیم تکمیلی مانند Multiple Background Images، Overlay، Gradient، Background Shorthand و تفاوت تصاویر پس‌زمینه با تگ `<img>` آشنا شدیم.

**نکته نهایی:** تصاویر پس‌زمینه بیشتر برای طراحی و زیبایی صفحات وب استفاده می‌شوند. برای تصاویر مهم و محتوایی، استفاده از `<img>` و ویژگی `alt` انتخاب مناسب‌تری است.

---