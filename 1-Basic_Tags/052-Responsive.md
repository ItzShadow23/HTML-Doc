# **فصل 52 - HTML Responsive Web Design**

## **1. مقدمه**

امروزه کاربران از دستگاه‌های مختلفی برای مشاهده وب‌سایت‌ها استفاده می‌کنند:

- کامپیوترهای رومیزی (Desktop)
    
- لپ‌تاپ‌ها (Laptop)
    
- تبلت‌ها (Tablet)
    
- تلفن‌های همراه (Mobile)
    
- نمایشگرهای بزرگ (Large Screens)
    

اندازه صفحه‌نمایش این دستگاه‌ها متفاوت است. بنابراین اگر یک وب‌سایت فقط برای یک اندازه مشخص طراحی شود، ممکن است در دستگاه‌های دیگر ظاهر نامناسبی داشته باشد؛ مثلاً:

- محتوای صفحه از عرض نمایشگر بیرون بزند.
    
- متن‌ها بیش از حد کوچک یا بزرگ باشند.
    
- تصاویر از محدوده صفحه خارج شوند.
    
- کاربر برای خواندن محتوا مجبور به اسکرول افقی شود.
    
- منوها و ستون‌ها در صفحه کوچک به‌درستی نمایش داده نشوند.
    

برای حل این مشکلات از مفهومی به نام **Responsive Web Design** استفاده می‌کنیم.

## **2. طراحی واکنش‌گرا چیست؟**

طراحی واکنش‌گرا (Responsive Web Design یا RWD) روشی برای طراحی وب‌سایت است که باعث می‌شود ظاهر و ساختار صفحه متناسب با اندازه صفحه‌نمایش و فضای در دسترس تغییر کند.

در طراحی Responsive، عناصر صفحه می‌توانند:

- تغییر اندازه دهند (Resize).
    
- کوچک‌تر یا بزرگ‌تر شوند (Shrink / Enlarge).
    
- جابه‌جا شوند (Reposition).
    
- در صورت نیاز مخفی یا نمایش داده شوند (Hide / Show).
    
- از حالت چندستونی به تک‌ستونی تبدیل شوند.
    
- اندازه فونت و فاصله‌های خود را تغییر دهند.
    

هدف این است که کاربر در دستگاه‌های مختلف تجربه مناسبی داشته باشد.

### **2.1. تفاوت طراحی ثابت و واکنش‌گرا**

**طراحی ثابت (Fixed Layout):**

در این روش اندازه بخش‌های صفحه معمولاً با مقادیر ثابتی مانند پیکسل مشخص می‌شود.

```
.container {
    width: 1200px;
}
```

اگر کاربر صفحه را در نمایشگری با عرض کمتر از `1200px` باز کند، ممکن است محتوای صفحه از محدوده نمایشگر خارج شود.

**طراحی واکنش‌گرا (Responsive Layout):**

در این روش از اندازه‌های منعطف و قوانین واکنش‌گرا استفاده می‌کنیم.

```
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

در این مثال:

- عرض Container برابر با 90 درصد فضای والد است.
    
- عرض آن از `1200px` بیشتر نمی‌شود.
    
- با `margin: 0 auto` در مرکز قرار می‌گیرد.
    

بنابراین Container می‌تواند با اندازه نمایشگر تطبیق پیدا کند.

## **3. Viewport چیست؟**

Viewport به محدوده‌ای از صفحه گفته می‌شود که محتوای وب‌سایت در آن توسط مرورگر نمایش داده می‌شود.

Viewport لزوماً با اندازه فیزیکی نمایشگر یکسان نیست؛ بلکه فضای قابل مشاهده صفحه وب در مرورگر را مشخص می‌کند.

برای مثال:

- در کامپیوتر، Viewport معمولاً بخش بزرگی از پنجره مرورگر است.
    
- در موبایل، Viewport معمولاً عرض محدودتری دارد.
    
- با تغییر اندازه پنجره مرورگر، اندازه Viewport نیز تغییر می‌کند.
    

### **3.1. تنظیم Viewport با Meta Tag**

یکی از مهم‌ترین مراحل ساخت وب‌سایت Responsive، تعریف Viewport در بخش `head` سند HTML است.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

این Meta Tag از دو بخش اصلی تشکیل شده است:

**width=device-width**

عرض Layout Viewport را متناسب با عرض دستگاه تنظیم می‌کند.

**initial-scale=1.0**

مقیاس اولیه صفحه را روی مقدار عادی قرار می‌دهد؛ یعنی صفحه هنگام بارگذاری به‌صورت پیش‌فرض بزرگ‌نمایی یا کوچک‌نمایی غیرمنتظره ندارد.

مثال کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Website</title>
</head>
<body>

    <h1>Responsive Web Design</h1>
    <p>This page is designed for different devices.</p>

</body>
</html>
```

نکته بسیار مهم: در پروژه‌های Responsive باید این Meta Tag را در تمام صفحات HTML قرار دهیم.

### **3.2. چرا Viewport مهم است؟**

در برخی مرورگرهای موبایل، اگر Meta Tag مربوط به Viewport وجود نداشته باشد، مرورگر ممکن است صفحه را با یک عرض مجازی بزرگ‌تر نمایش دهد و سپس آن را کوچک کند تا تمام صفحه دیده شود.

نتیجه این رفتار می‌تواند شامل موارد زیر باشد:

- متن‌ها بسیار کوچک نمایش داده شوند.
    
- Media Queryها مطابق عرض واقعی دستگاه عمل نکنند.
    
- Layout به‌شکل مورد انتظار واکنش نشان ندهد.
    
- کاربر مجبور به بزرگ‌نمایی صفحه شود.
    

بنابراین تعریف صحیح Viewport یکی از پایه‌های Responsive Web Design است.

## **4. تصاویر واکنش‌گرا (Responsive Images)**

تصاویر یکی از مهم‌ترین بخش‌های طراحی Responsive هستند.

اگر تصویر اندازه ثابتی داشته باشد و عرض آن از فضای موجود بیشتر شود، ممکن است باعث ایجاد اسکرول افقی شود.

برای جلوگیری از این مشکل می‌توان از ویژگی‌های CSS مانند `width` و `max-width` استفاده کرد.

### **4.1. استفاده از width: 100%**

اگر عرض تصویر را روی 100 درصد تنظیم کنیم، تصویر به‌اندازه عرض عنصر والد خود نمایش داده می‌شود.

```
<img src="image.jpg" alt="Sample Image" style="width: 100%;">
```

یا با CSS:

```
img {
    width: 100%;
}
```

در این حالت تصویر می‌تواند متناسب با عرض والد کوچک یا بزرگ شود.

**نکته:** استفاده از `width: 100%` ممکن است تصویر را از اندازه اصلی خودش بزرگ‌تر کند و باعث افت کیفیت شود.

### **4.2. استفاده از max-width: 100%**

روش معمول‌تر برای تصاویر واکنش‌گرا استفاده از `max-width` است.

```
img {
    max-width: 100%;
    height: auto;
}
```

رفتار این کد:

- تصویر در صورت نیاز کوچک می‌شود.
    
- تصویر از عرض عنصر والد بزرگ‌تر نمی‌شود.
    
- تصویر به‌صورت خودکار از اندازه اصلی خود بزرگ‌تر نمی‌شود.
    
- نسبت ابعاد تصویر حفظ می‌شود.
    

ویژگی `height: auto` باعث می‌شود ارتفاع تصویر متناسب با عرض آن تغییر کند.

### **4.3. تفاوت width و max-width**

|ویژگی|رفتار|
|---|---|
|`width: 100%`|تصویر را به اندازه عرض والد تنظیم می‌کند|
|`max-width: 100%`|اجازه نمی‌دهد تصویر از عرض والد بزرگ‌تر شود|
|`height: auto`|نسبت ابعاد تصویر را هنگام تغییر عرض حفظ می‌کند|

مثال:

```
.image-one {
    width: 100%;
}

.image-two {
    max-width: 100%;
    height: auto;
}
```

برای بسیاری از تصاویر محتوایی، روش دوم انتخاب مناسب‌تری است.

### **4.4. استفاده از object-fit**

گاهی می‌خواهیم تصویر در یک محدوده مشخص قرار بگیرد، بدون اینکه نسبت ابعاد آن به‌هم بخورد.

برای این کار از `object-fit` استفاده می‌کنیم.

```
<div class="image-container">
    <img src="image.jpg" alt="Landscape">
</div>
```

```
.image-container {
    width: 100%;
    height: 300px;
}

.image-container img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

مقادیر مهم `object-fit`:

- `fill`: تصویر را به اندازه محدوده تغییر می‌دهد؛ ممکن است نسبت ابعاد تغییر کند.
    
- `contain`: کل تصویر را بدون برش داخل محدوده قرار می‌دهد.
    
- `cover`: کل محدوده را می‌پوشاند؛ ممکن است بخشی از تصویر برش بخورد.
    
- `none`: تصویر با اندازه اصلی خود نمایش داده می‌شود.
    
- `scale-down`: کوچک‌ترین حالت بین `none` و `contain` را انتخاب می‌کند.
    

این ویژگی برای تصاویر کارت‌ها، تصاویر پروفایل و گالری‌ها کاربرد زیادی دارد.

## **5. نمایش تصاویر متفاوت با عنصر picture**

گاهی فقط تغییر اندازه یک تصویر کافی نیست. ممکن است بخواهیم در دستگاه‌های مختلف، تصاویر متفاوتی نمایش دهیم.

برای این کار از عنصر `<picture>` استفاده می‌کنیم.

این عنصر امکان تعریف چند منبع تصویر را فراهم می‌کند تا مرورگر با توجه به شرایط، منبع مناسب را انتخاب کند.

### **5.1. ساختار picture**

```
<picture>
    <source srcset="image-small.jpg" media="(max-width: 600px)">
    <source srcset="image-medium.jpg" media="(max-width: 1200px)">
    <img src="image-large.jpg" alt="Responsive Image">
</picture>
```

در این مثال:

- اگر عرض Viewport حداکثر `600px` باشد، تصویر کوچک انتخاب می‌شود.
    
- اگر عرض بیشتر از `600px` و حداکثر `1200px` باشد، تصویر متوسط انتخاب می‌شود.
    
- در سایر شرایط، تصویر پیش‌فرض داخل `img` نمایش داده می‌شود.
    

### **5.2. نقش source و srcset**

عنصر `<source>` منبع جایگزین تصویر را معرفی می‌کند.

ویژگی `srcset` آدرس یک یا چند فایل تصویری را مشخص می‌کند.

ویژگی `media` شرطی برای انتخاب آن منبع تعریف می‌کند.

مثال:

```
<picture>
    <source
        srcset="mobile-banner.jpg"
        media="(max-width: 600px)"
    >

    <source
        srcset="tablet-banner.jpg"
        media="(max-width: 1024px)"
    >

    <img
        src="desktop-banner.jpg"
        alt="Website Banner"
    >
</picture>
```

### **5.3. تفاوت picture و img**

|عنصر|کاربرد|
|---|---|
|`img`|نمایش یک تصویر|
|`picture`|فراهم‌کردن چند منبع جایگزین برای انتخاب تصویر مناسب|

نکته: عنصر `<picture>` به‌تنهایی تصویر را نمایش نمی‌دهد؛ باید درون آن یک عنصر `<img>` قرار بگیرد. عنصر `img` همچنین متن جایگزین تصویر را از طریق `alt` فراهم می‌کند.

### **5.4. استفاده از srcset برای اندازه‌های مختلف تصویر**

علاوه بر `<picture>` می‌توان از ویژگی `srcset` در خود عنصر `img` استفاده کرد.

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 50vw"
    alt="Responsive Image"
>
```

در این مثال:

- `srcset` تصاویر مختلف و عرض ذاتی هرکدام را معرفی می‌کند.
    
- `sizes` اندازه تقریبی فضایی را که تصویر در Layout اشغال می‌کند مشخص می‌کند.
    
- مرورگر با توجه به اندازه نمایشگر و شرایط نمایش، منبع مناسب را انتخاب می‌کند.
    

این روش برای بهینه‌سازی بارگذاری تصاویر و کاهش حجم انتقال داده کاربرد دارد.

## **6. اندازه متن واکنش‌گرا (Responsive Text)**

اندازه متن نیز باید با توجه به فضای نمایشگر تنظیم شود.

اگر اندازه فونت در تمام دستگاه‌ها ثابت باشد، ممکن است:

- در موبایل بیش از حد بزرگ باشد.
    
- در نمایشگرهای بزرگ بیش از حد کوچک به نظر برسد.
    
- خوانایی صفحه کاهش پیدا کند.
    

یکی از روش‌های تنظیم اندازه متن استفاده از واحد `vw` است.

### **6.1. واحد vw چیست؟**

واحد `vw` مخفف Viewport Width است.

هر `1vw` برابر با 1 درصد عرض Viewport است.

مثال:

```
h1 {
    font-size: 5vw;
}
```

اگر عرض Viewport برابر با `1000px` باشد:

\[ 5vw = 5\% \times 1000 = 50px \]

اگر عرض Viewport برابر با `400px` باشد:

\[ 5vw = 5\% \times 400 = 20px \]

بنابراین اندازه فونت با تغییر عرض صفحه تغییر می‌کند.

### **6.2. مشکل استفاده مستقیم از vw**

استفاده مستقیم از `vw` ممکن است باعث شود متن در نمایشگرهای بسیار کوچک بیش از حد کوچک و در نمایشگرهای بسیار بزرگ بیش از حد بزرگ شود.

مثال نامناسب:

```
h1 {
    font-size: 10vw;
}
```

برای حل این مشکل می‌توان از تابع `clamp()` استفاده کرد.

### **6.3. استفاده از clamp()**

تابع `clamp()` سه مقدار دریافت می‌کند:

```
clamp(minimum, preferred, maximum)
```

این تابع مقدار را در یک محدوده مشخص نگه می‌دارد.

مثال:

```
h1 {
    font-size: clamp(24px, 5vw, 60px);
}
```

در این مثال:

- حداقل اندازه فونت `24px` است.
    
- مقدار ترجیحی `5vw` است.
    
- حداکثر اندازه فونت `60px` است.
    

بنابراین فونت متناسب با Viewport تغییر می‌کند، اما از محدوده تعیین‌شده خارج نمی‌شود.

### **6.4. واحدهای دیگر Viewport**

CSS علاوه بر `vw` واحدهای دیگری نیز برای اندازه‌گیری بر اساس Viewport دارد:

|واحد|مفهوم|
|---|---|
|`vw`|1 درصد عرض Viewport|
|`vh`|1 درصد ارتفاع Viewport|
|`vmin`|1 درصد از کوچک‌ترین بُعد Viewport|
|`vmax`|1 درصد از بزرگ‌ترین بُعد Viewport|

مثال:

```
.hero {
    min-height: 100vh;
}
```

این کد حداقل ارتفاع بخش Hero را برابر با ارتفاع Viewport قرار می‌دهد.

نکته: در موبایل، نوارهای مرورگر ممکن است باعث تغییر ارتفاع قابل مشاهده شوند. برای کنترل دقیق‌تر ارتفاع در مرورگرهای مدرن می‌توان از واحدهای `svh`، `lvh` و `dvh` نیز استفاده کرد.

## **7. Media Queries**

یکی از مهم‌ترین ابزارهای Responsive Web Design، قابلیت Media Queries در CSS است.

Media Query به ما اجازه می‌دهد بر اساس شرایط دستگاه یا محیط نمایش، قوانین CSS متفاوتی تعریف کنیم.

برای مثال:

- در صفحه‌های بزرگ 3 ستون نمایش دهیم.
    
- در تبلت 2 ستون داشته باشیم.
    
- در موبایل تمام محتوا را در یک ستون قرار دهیم.
    

### **7.1. ساختار Media Query**

```
@media media-type and (condition) {
    /* CSS Rules */
}
```

اجزای اصلی:

- `@media`: شروع یک Media Query.
    
- `media-type`: نوع رسانه‌ای که قوانین برای آن اعمال می‌شوند.
    
- `condition`: شرط موردنظر.
    
- CSS Rules: استایل‌هایی که در صورت برقرار بودن شرط اجرا می‌شوند.
    

مثال:

```
@media screen and (max-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```

در این مثال اگر عرض Viewport حداکثر `600px` باشد، رنگ پس‌زمینه صفحه آبی روشن می‌شود.

### **7.2. استفاده از max-width**

`max-width` زمانی استفاده می‌شود که بخواهیم یک استایل را برای عرضی کمتر یا مساوی یک مقدار مشخص اعمال کنیم.

```
@media (max-width: 768px) {
    .container {
        width: 100%;
    }
}
```

در این مثال، قانون در عرض‌های `768px` و کمتر اجرا می‌شود.

### **7.3. استفاده از min-width**

`min-width` زمانی استفاده می‌شود که بخواهیم استایل را برای عرضی بزرگ‌تر یا مساوی مقدار مشخصی اعمال کنیم.

```
@media (min-width: 768px) {
    .container {
        width: 750px;
    }
}
```

این قانون در عرض‌های `768px` و بیشتر اعمال می‌شود.

### **7.4. استفاده از چند شرط**

می‌توان چند شرط را با عملگرهای منطقی ترکیب کرد.

```
@media (min-width: 600px) and (max-width: 900px) {
    body {
        background-color: lightyellow;
    }
}
```

در این مثال قانون فقط زمانی اجرا می‌شود که عرض Viewport بین `600px` و `900px` باشد.

### **7.5. استفاده از چند Media Query**

```
/* Mobile */
body {
    background-color: white;
}

/* Tablet */
@media (min-width: 600px) {
    body {
        background-color: lightblue;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    body {
        background-color: lightgreen;
    }
}
```

در این مثال:

- در عرض کمتر از `600px` پس‌زمینه سفید است.
    
- از `600px` به بالا پس‌زمینه آبی روشن می‌شود.
    
- از `1024px` به بالا پس‌زمینه سبز روشن می‌شود.
    

### **7.6. Media Type**

Media Type مشخص می‌کند قوانین CSS برای چه نوع رسانه‌ای اعمال شوند.

مقادیر مهم:

|مقدار|توضیح|
|---|---|
|`all`|تمام رسانه‌ها؛ مقدار پیش‌فرض|
|`screen`|نمایشگرها|
|`print`|چاپ|
|`speech`|ابزارهای تبدیل متن به گفتار|

مثال:

```
@media print {
    nav,
    button {
        display: none;
    }
}
```

در این مثال هنگام چاپ صفحه، منوی ناوبری و دکمه‌ها مخفی می‌شوند.

### **7.7. ویژگی orientation**

با استفاده از `orientation` می‌توان جهت صفحه را بررسی کرد.

```
@media (orientation: landscape) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

مقادیر:

- `portrait`: ارتفاع Viewport بیشتر از عرض آن است.
    
- `landscape`: عرض Viewport بیشتر از ارتفاع آن است.
    

این ویژگی برای طراحی رابط‌هایی که به جهت نمایشگر وابسته هستند مفید است.

### **7.8. استفاده از not و only**

عملگر `not` نتیجه یک Media Query را معکوس می‌کند.

```
@media not screen {
    body {
        background-color: white;
    }
}
```

کلمه `only` نیز برای محدودکردن تفسیر Media Query در شرایط سازگاری با مرورگرهای قدیمی کاربرد تاریخی داشته است و در پروژه‌های مدرن معمولاً به آن نیاز نداریم.

## **8. Breakpoints چیست؟**

Breakpoint نقطه‌ای از عرض Viewport است که در آن طراحی صفحه باید تغییر کند.

برای مثال، ممکن است Layout در عرض‌های بزرگ دارای 3 ستون باشد، اما در عرض‌های کوچک‌تر به 2 ستون تبدیل شود.

```
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 900px) {
    .cards {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 600px) {
    .cards {
        grid-template-columns: 1fr;
    }
}
```

در این مثال:

- بالاتر از `900px`: سه ستون.
    
- از `601px` تا `900px`: دو ستون.
    
- `600px` و کمتر: یک ستون.
    

### **8.1. Breakpointهای رایج**

مقادیر زیر نمونه‌هایی متداول هستند و قانون ثابت یا اجباری محسوب نمی‌شوند.

|نوع دستگاه یا Layout|محدوده نمونه|
|---|---|
|Mobile|کمتر از `600px`|
|Tablet|از `600px` تا `900px`|
|Small Desktop|از `900px` تا `1200px`|
|Large Desktop|بیشتر از `1200px`|

نکته مهم: بهتر است Breakpoint را بر اساس نیاز واقعی محتوا انتخاب کنیم، نه صرفاً بر اساس نام دستگاه.

برای مثال، اگر یک Navigation در عرض `850px` به‌هم می‌ریزد، می‌توانیم Breakpoint را نزدیک همان عرض تعریف کنیم.

## **9. روش Mobile First**

یکی از روش‌های مهم در طراحی Responsive، رویکرد Mobile First است.

در این روش ابتدا طراحی را برای نمایشگرهای کوچک انجام می‌دهیم و سپس برای نمایشگرهای بزرگ‌تر قابلیت‌ها و فضای بیشتری در نظر می‌گیریم.

### **9.1. مثال Mobile First**

```
.container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

@media (min-width: 600px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1000px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

در این مثال:

- ابتدا یک ستون برای موبایل تعریف شده است.
    
- از `600px` به بالا دو ستون ایجاد می‌شود.
    
- از `1000px` به بالا سه ستون نمایش داده می‌شود.
    

### **9.2. تفاوت Mobile First و Desktop First**

|ویژگی|Mobile First|Desktop First|
|---|---|---|
|نقطه شروع|موبایل|دسکتاپ|
|Media Query رایج|`min-width`|`max-width`|
|استایل پایه|صفحه کوچک|صفحه بزرگ|
|رویکرد|Progressive Enhancement|کاهش یا ساده‌سازی قابلیت‌ها برای صفحات کوچک|

**Progressive Enhancement** یعنی ابتدا یک تجربه پایه و قابل‌استفاده ایجاد کنیم و سپس در محیط‌های دارای فضای بیشتر، قابلیت‌های تکمیلی اضافه کنیم.

### **9.3. مزایای Mobile First**

- تمرکز روی محتوای ضروری.
    
- جلوگیری از شلوغ‌شدن صفحه موبایل.
    
- مدیریت بهتر فضای محدود.
    
- طراحی ساختار ساده‌تر.
    
- امکان توسعه تدریجی Layout برای نمایشگرهای بزرگ‌تر.
    

## **10. طراحی Layout واکنش‌گرا**

برای ساخت Layout واکنش‌گرا می‌توان از Flexbox و CSS Grid استفاده کرد.

### **10.1. طراحی چندستونی با Grid**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 500px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

### **10.2. طراحی با Flexbox**

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.item {
    flex: 1 1 250px;
}
```

در این مثال:

- `flex-wrap: wrap` اجازه می‌دهد آیتم‌ها به ردیف بعدی منتقل شوند.
    
- `flex: 1 1 250px` اندازه پایه هر آیتم را `250px` در نظر می‌گیرد.
    
- آیتم‌ها در صورت وجود فضای کافی رشد می‌کنند و در صورت کمبود فضا به ردیف بعدی می‌روند.
    

### **10.3. استفاده از Container منعطف**

```
.container {
    width: min(90%, 1200px);
    margin-inline: auto;
}
```

در این مثال:

- Container حداکثر 90 درصد عرض والد را می‌گیرد.
    
- عرض آن از `1200px` بیشتر نمی‌شود.
    
- با `margin-inline: auto` در جهت افقی مرکز قرار می‌گیرد.
    

این روش برای ایجاد محدوده محتوای استاندارد در صفحات Responsive کاربردی است.

## **11. ساخت یک صفحه کامل Responsive**

در این مثال یک صفحه ساده شامل Header، Navigation، Main Content، Sidebar و Footer می‌سازیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Website</title>

    <style>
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

        .nav {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            padding: 15px;
            background-color: #eee;
        }

        .nav a {
            color: #333;
            text-decoration: none;
            padding: 10px;
        }

        .layout {
            display: grid;
            grid-template-columns: 3fr 1fr;
            gap: 20px;
            width: min(95%, 1200px);
            margin: 20px auto;
        }

        .main,
        .sidebar {
            padding: 20px;
            background-color: #f5f5f5;
        }

        .footer {
            padding: 20px;
            text-align: center;
            background-color: #333;
            color: white;
        }

        @media (max-width: 700px) {
            .layout {
                grid-template-columns: 1fr;
            }

            .nav {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

    <header class="header">
        <h1>My Website</h1>
    </header>

    <nav class="nav">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>

    <div class="layout">

        <main class="main">
            <h2>Main Content</h2>
            <p>
                This is the main content of the website.
            </p>
        </main>

        <aside class="sidebar">
            <h2>Sidebar</h2>
            <p>Additional information.</p>
        </aside>

    </div>

    <footer class="footer">
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

در این مثال:

- در نمایشگرهای بزرگ، محتوای اصلی و Sidebar در کنار یکدیگر قرار می‌گیرند.
    
- در نمایشگرهای کوچک، هر دو بخش به یک ستون تبدیل می‌شوند.
    
- Navigation در موبایل به حالت عمودی تغییر می‌کند.
    
- عرض Layout محدود شده تا در نمایشگرهای بزرگ بیش از حد کشیده نشود.
    

## **12. فریم‌ورک‌های Responsive**

فریم‌ورک‌های CSS مجموعه‌ای از کلاس‌ها، ابزارها و قوانین آماده هستند که به توسعه‌دهندگان کمک می‌کنند سریع‌تر وب‌سایت‌های Responsive بسازند.

بسیاری از فریم‌ورک‌های محبوب از طراحی واکنش‌گرا پشتیبانی می‌کنند.

### **12.1. W3.CSS**

W3.CSS یک فریم‌ورک CSS است که برای طراحی وب‌سایت‌های Responsive استفاده می‌شود.

ویژگی‌ها:

- پشتیبانی از موبایل، تبلت و دسکتاپ.
    
- کلاس‌های آماده برای Layout.
    
- کلاس‌های آماده برای رنگ، فاصله و تایپوگرافی.
    
- عدم وابستگی به jQuery یا کتابخانه JavaScript دیگر.
    
- استفاده نسبتاً ساده.
    

### **12.2. Bootstrap**

Bootstrap یکی از فریم‌ورک‌های محبوب CSS است.

ویژگی‌ها:

- سیستم Grid واکنش‌گرا.
    
- کلاس‌های آماده برای طراحی Layout.
    
- کامپوننت‌های آماده مانند Navbar، Card و Modal.
    
- کلاس‌های کمکی برای مدیریت فاصله و نمایش عناصر.
    
- پشتیبانی از Breakpointهای مختلف.
    

مثال استفاده از کلاس‌های Grid در Bootstrap:

```
<div class="container">
    <div class="row">
        <div class="col-md-4">Column 1</div>
        <div class="col-md-4">Column 2</div>
        <div class="col-md-4">Column 3</div>
    </div>
</div>
```

### **12.3. Tailwind CSS**

Tailwind CSS یک فریم‌ورک Utility-First است.

به‌جای استفاده از کامپوننت‌های آماده، کلاس‌های کوچک و کاربردی را مستقیماً روی عناصر HTML قرار می‌دهیم.

مثال:

```
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    <div>Card 1</div>
    <div>Card 2</div>
    <div>Card 3</div>
</div>
```

در این مثال:

- به‌صورت پیش‌فرض یک ستون داریم.
    
- از Breakpoint مربوط به `md` دو ستون ایجاد می‌شود.
    
- از Breakpoint مربوط به `lg` سه ستون ایجاد می‌شود.
    
- فاصله بین عناصر با `gap-4` تنظیم می‌شود.
    

### **12.4. مقایسه فریم‌ورک‌ها**

|Framework|ویژگی اصلی|
|---|---|
|W3.CSS|سبک و ساده|
|Bootstrap|کامپوننت‌ها و سیستم Grid آماده|
|Tailwind CSS|کلاس‌های Utility و انعطاف بالا|

نکته: استفاده از فریم‌ورک اجباری نیست. می‌توان تمام طراحی Responsive را با CSS خام و ابزارهایی مانند Flexbox، Grid و Media Queries انجام داد.

## **13. اشتباهات رایج (Common Mistakes)**

### **13.1. فراموش کردن Viewport Meta Tag**

اگر این کد را در `head` قرار ندهیم، ممکن است صفحه در موبایل مطابق انتظار نمایش داده نشود.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### **13.2. استفاده بیش‌ازحد از اندازه ثابت**

کد نامناسب:

```
.container {
    width: 1200px;
}
```

این مقدار برای نمایشگرهای کوچک مناسب نیست.

روش بهتر:

```
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

### **13.3. تنظیم نکردن تصاویر**

کد نامناسب:

```
img {
    width: 800px;
}
```

روش بهتر:

```
img {
    max-width: 100%;
    height: auto;
}
```

### **13.4. استفاده نادرست از vw برای فونت**

کد نامناسب:

```
h1 {
    font-size: 10vw;
}
```

ممکن است متن در بعضی نمایشگرها بیش از حد بزرگ یا کوچک شود.

روش بهتر:

```
h1 {
    font-size: clamp(24px, 5vw, 60px);
}
```

### **13.5. انتخاب Breakpointهای نامناسب**

Breakpoint نباید صرفاً بر اساس مدل دستگاه انتخاب شود.

اگر Layout در عرض مشخصی دچار مشکل می‌شود، باید Breakpoint متناسب با همان نیاز تعریف شود.

### **13.6. نادیده گرفتن اسکرول افقی**

یکی از مشکلات رایج در طراحی Responsive، ایجاد اسکرول افقی ناخواسته است.

دلایل احتمالی:

- استفاده از عرض ثابت بزرگ.
    
- تصاویر بزرگ‌تر از Container.
    
- استفاده نادرست از درصد به همراه `gap`.
    
- وجود کلمات یا URLهای طولانی.
    
- تعیین اندازه نامناسب برای عناصر Flex و Grid.
    

برای بررسی اولیه می‌توان از این کد استفاده کرد:

```
* {
    box-sizing: border-box;
}

img {
    max-width: 100%;
}
```

البته این کد تمام مشکلات سرریز را برطرف نمی‌کند و باید علت اصلی هر عنصر بررسی شود.

### **13.7. استفاده نکردن از Mobile First**

اگر فقط برای دسکتاپ طراحی کنیم و در انتها بخواهیم همه چیز را برای موبایل اصلاح کنیم، ممکن است CSS پیچیده و پراکنده شود.

بهتر است در بسیاری از پروژه‌ها از طراحی Mobile First استفاده کنیم.

### **13.8. مخفی کردن محتوای مهم در موبایل**

گاهی برای ساده‌سازی صفحه، عناصر مهم را در موبایل مخفی می‌کنند.

این کار می‌تواند باعث شود کاربران موبایل به محتوای ضروری دسترسی نداشته باشند.

بهتر است به‌جای حذف محتوا، ساختار آن را متناسب با صفحه کوچک تغییر دهیم.

## **14. نکات کلیدی (Key Notes)**

- Responsive Web Design به معنای تطبیق ظاهر و ساختار وب‌سایت با اندازه‌های مختلف صفحه‌نمایش است.
    
- Viewport محدوده قابل مشاهده صفحه وب در مرورگر است.
    
- برای تنظیم صحیح Viewport از Meta Tag زیر استفاده می‌کنیم:
    

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

- برای تصاویر واکنش‌گرا معمولاً از `max-width: 100%` و `height: auto` استفاده می‌کنیم.
    
- عنصر `<picture>` امکان انتخاب تصاویر متفاوت بر اساس شرایط نمایش را فراهم می‌کند.
    
- ویژگی `srcset` چند منبع تصویری را معرفی می‌کند.
    
- واحد `vw` بر اساس عرض Viewport محاسبه می‌شود.
    
- تابع `clamp()` اندازه را بین حداقل و حداکثر نگه می‌دارد.
    
- Media Query برای اعمال استایل‌های متفاوت بر اساس شرایط نمایش استفاده می‌شود.
    
- Breakpoint نقطه‌ای است که در آن ساختار یا ظاهر صفحه تغییر می‌کند.
    
- در Mobile First ابتدا صفحه کوچک طراحی می‌شود و سپس برای نمایشگرهای بزرگ‌تر توسعه پیدا می‌کند.
    
- Flexbox و CSS Grid ابزارهای مهم برای ساخت Layout واکنش‌گرا هستند.
    
- فریم‌ورک‌هایی مانند Bootstrap و Tailwind CSS امکانات Responsive آماده ارائه می‌کنند.
    
- طراحی Responsive فقط به تغییر اندازه عناصر محدود نیست؛ خوانایی، دسترس‌پذیری و تجربه کاربری نیز اهمیت دارند.
    

## **15. اصطلاحات مهم (Glossary)**

|اصطلاح|توضیح|
|---|---|
|Responsive Web Design|طراحی واکنش‌گرا|
|Viewport|محدوده قابل مشاهده صفحه در مرورگر|
|Meta Viewport|تنظیمات Viewport از طریق HTML|
|Responsive Image|تصویر واکنش‌گرا|
|Media Query|شرط CSS برای اعمال استایل|
|Breakpoint|نقطه تغییر ساختار Layout|
|Mobile First|طراحی از موبایل به نمایشگرهای بزرگ‌تر|
|Desktop First|طراحی از دسکتاپ به نمایشگرهای کوچک‌تر|
|Fluid Layout|چیدمان منعطف|
|Fixed Layout|چیدمان با اندازه‌های ثابت|
|Flexible Layout|چیدمان انعطاف‌پذیر|
|Media Type|نوع رسانه|
|Viewport Width|عرض Viewport|
|Viewport Height|ارتفاع Viewport|
|`vw`|واحد مبتنی بر عرض Viewport|
|`vh`|واحد مبتنی بر ارتفاع Viewport|
|`srcset`|معرفی چند منبع تصویری|
|`sizes`|مشخص‌کردن اندازه مورد انتظار تصویر در Layout|
|`picture`|عنصر HTML برای انتخاب منابع تصویری|
|`object-fit`|نحوه قرارگیری تصویر در محدوده مشخص|
|`clamp()`|تابع محدودکننده مقدار بین حداقل و حداکثر|
|Framework|فریم‌ورک یا مجموعه ابزارهای آماده|
|Mobile Responsive|سازگاری با نمایشگرهای موبایل|

## **16. تمرین‌ها (Exercises)**

### **تمرین 1: Viewport**

یک فایل HTML ایجاد کنید.

الزامات:

- از ساختار استاندارد HTML استفاده کنید.
    
- Meta Viewport را در بخش `head` قرار دهید.
    
- یک عنوان و یک پاراگراف ایجاد کنید.
    

### **تمرین 2: طراحی Container واکنش‌گرا**

یک Container ایجاد کنید.

الزامات:

- عرض آن 90 درصد والد باشد.
    
- حداکثر عرض آن `1200px` باشد.
    
- در مرکز صفحه قرار بگیرد.
    

### **تمرین 3: تصویر Responsive**

یک تصویر در صفحه قرار دهید.

الزامات:

- تصویر از عرض والد بزرگ‌تر نشود.
    
- نسبت ابعاد تصویر حفظ شود.
    
- تصویر در موبایل و دسکتاپ به‌درستی نمایش داده شود.
    

### **تمرین 4: استفاده از picture**

با استفاده از عنصر `<picture>` سه تصویر متفاوت تعریف کنید.

الزامات:

- تصویر اول برای عرض کمتر یا مساوی `600px` باشد.
    
- تصویر دوم برای عرض کمتر یا مساوی `1000px` باشد.
    
- تصویر سوم تصویر پیش‌فرض باشد.
    

### **تمرین 5: Responsive Text**

یک Heading ایجاد کنید.

الزامات:

- اندازه متن بر اساس عرض Viewport تغییر کند.
    
- حداقل اندازه فونت `24px` باشد.
    
- حداکثر اندازه فونت `60px` باشد.
    
- از `clamp()` استفاده کنید.
    

### **تمرین 6: Media Query**

یک صفحه ایجاد کنید.

الزامات:

- در عرض کمتر از `600px` رنگ پس‌زمینه سفید باشد.
    
- در عرض بین `600px` و `900px` رنگ پس‌زمینه آبی باشد.
    
- در عرض بیشتر از `900px` رنگ پس‌زمینه سبز باشد.
    

### **تمرین 7: Responsive Navigation**

یک Navigation Bar ایجاد کنید.

الزامات:

- در دسکتاپ آیتم‌ها در یک ردیف قرار بگیرند.
    
- در موبایل آیتم‌ها زیر یکدیگر قرار بگیرند.
    
- از Flexbox و Media Query استفاده کنید.
    

### **تمرین 8: Breakpoints**

یک شبکه با 6 کارت بسازید.

الزامات:

- در دسکتاپ 3 ستون داشته باشد.
    
- در تبلت 2 ستون داشته باشد.
    
- در موبایل 1 ستون داشته باشد.
    

### **تمرین 9: Mobile First**

یک Layout واکنش‌گرا طراحی کنید.

الزامات:

- استایل پایه برای موبایل باشد.
    
- از `min-width` استفاده کنید.
    
- در نمایشگرهای بزرگ تعداد ستون‌ها افزایش پیدا کند.
    

### **تمرین 10: Responsive Image Gallery**

یک گالری تصاویر ایجاد کنید.

الزامات:

- حداقل 8 تصویر داشته باشد.
    
- تصاویر از محدوده Container خارج نشوند.
    
- در اندازه‌های مختلف صفحه تعداد ستون‌ها تغییر کند.
    
- از CSS Grid استفاده کنید.
    

### **تمرین 11: Responsive Cards**

یک مجموعه کارت طراحی کنید.

الزامات:

- در موبایل یک ستون داشته باشد.
    
- در تبلت دو ستون داشته باشد.
    
- در دسکتاپ چهار ستون داشته باشد.
    
- فاصله بین کارت‌ها `20px` باشد.
    

### **تمرین 12: Responsive Typography**

یک صفحه شامل Heading، Paragraph و Button طراحی کنید.

الزامات:

- اندازه Heading با `clamp()` تنظیم شود.
    
- عرض پاراگراف محدود باشد.
    
- دکمه در موبایل قابل‌استفاده باشد.
    
- فاصله عناصر در نمایشگرهای مختلف مناسب باشد.
    

### **تمرین 13: استفاده از Framework**

با استفاده از Bootstrap یا Tailwind CSS یک Layout سه‌ستونی ایجاد کنید.

الزامات:

- در موبایل یک ستون داشته باشد.
    
- در تبلت دو ستون داشته باشد.
    
- در دسکتاپ سه ستون داشته باشد.
    

### **تمرین 14: بررسی مشکلات Responsive**

یک صفحه با عرض ثابت `1200px` و تصویر با عرض ثابت `900px` بسازید.

سپس آن را اصلاح کنید.

الزامات:

- اسکرول افقی در موبایل ایجاد نشود.
    
- تصاویر از Container خارج نشوند.
    
- عرض صفحه متناسب با نمایشگر تغییر کند.
    

### **تمرین 15: پروژه ترکیبی**

یک وب‌سایت شخصی Responsive طراحی کنید.

الزامات:

- Header شامل عنوان وب‌سایت باشد.
    
- Navigation شامل چند لینک باشد.
    
- Main Content شامل معرفی و اطلاعات شخصی باشد.
    
- بخش Projects شامل حداقل 4 کارت باشد.
    
- Sidebar شامل اطلاعات تکمیلی باشد.
    
- Footer در پایین صفحه قرار بگیرد.
    
- در موبایل Sidebar به زیر Main Content منتقل شود.
    
- Navigation در موبایل به حالت عمودی تغییر کند.
    
- تصاویر و متن‌ها واکنش‌گرا باشند.
    
- از Mobile First استفاده کنید.
    

## **17. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Page</title>
</head>
<body>

    <h1>Responsive Website</h1>
    <p>This is a responsive page.</p>

</body>
</html>
```

### **پاسخ تمرین 2**

```
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

### **پاسخ تمرین 3**

```
<img src="image.jpg" alt="Sample Image">
```

```
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

### **پاسخ تمرین 4**

```
<picture>
    <source
        srcset="small.jpg"
        media="(max-width: 600px)"
    >

    <source
        srcset="medium.jpg"
        media="(max-width: 1000px)"
    >

    <img
        src="large.jpg"
        alt="Responsive Image"
    >
</picture>
```

### **پاسخ تمرین 5**

```
h1 {
    font-size: clamp(24px, 5vw, 60px);
}
```

### **پاسخ تمرین 6**

```
body {
    background-color: white;
}

@media (min-width: 600px) {
    body {
        background-color: blue;
    }
}

@media (min-width: 901px) {
    body {
        background-color: green;
    }
}
```

### **پاسخ تمرین 7**

```
<nav class="nav">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Services</a>
    <a href="#">Contact</a>
</nav>
```

```
.nav {
    display: flex;
    flex-direction: row;
    gap: 20px;
}

.nav a {
    padding: 10px;
    text-decoration: none;
}

@media (max-width: 600px) {
    .nav {
        flex-direction: column;
    }
}
```

### **پاسخ تمرین 8**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 900px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 600px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

### **پاسخ تمرین 9**

```
.container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

@media (min-width: 600px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1000px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

### **پاسخ تمرین 10**

```
<div class="gallery">
    <img src="image1.jpg" alt="Image 1">
    <img src="image2.jpg" alt="Image 2">
    <img src="image3.jpg" alt="Image 3">
    <img src="image4.jpg" alt="Image 4">
    <img src="image5.jpg" alt="Image 5">
    <img src="image6.jpg" alt="Image 6">
    <img src="image7.jpg" alt="Image 7">
    <img src="image8.jpg" alt="Image 8">
</div>
```

```
.gallery {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );

    gap: 20px;
}

.gallery img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}
```

### **پاسخ تمرین 11**

```
.cards {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

@media (min-width: 600px) {
    .cards {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1000px) {
    .cards {
        grid-template-columns: repeat(4, 1fr);
    }
}
```

### **پاسخ تمرین 12**

```
<section class="content">
    <h1>Welcome to My Website</h1>

    <p>
        This is a responsive paragraph with a limited width.
    </p>

    <button>Learn More</button>
</section>
```

```
.content {
    width: min(90%, 900px);
    margin: 0 auto;
    padding: 20px;
}

h1 {
    font-size: clamp(24px, 5vw, 60px);
}

p {
    max-width: 65ch;
    line-height: 1.7;
}

button {
    padding: 12px 24px;
    cursor: pointer;
}

@media (max-width: 600px) {
    button {
        width: 100%;
    }
}
```

### **پاسخ تمرین 13**

نمونه با Bootstrap:

```
<div class="container">
    <div class="row">

        <div class="col-12 col-md-6 col-lg-4">
            Column 1
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            Column 2
        </div>

        <div class="col-12 col-md-6 col-lg-4">
            Column 3
        </div>

    </div>
</div>
```

در این مثال کلاس‌ها مشخص می‌کنند:

- `col-12`: در اندازه پایه تمام عرض ردیف.
    
- `col-md-6`: از Breakpoint مربوط به `md` نصف عرض ردیف.
    
- `col-lg-4`: از Breakpoint مربوط به `lg` یک‌سوم عرض ردیف.
    

برای اجرای این مثال باید فایل CSS مربوط به Bootstrap را نیز به پروژه اضافه کنید.

### **پاسخ تمرین 14**

نسخه اصلاح‌شده:

```
* {
    box-sizing: border-box;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}

img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

### **پاسخ تمرین 15**

نمونه ساختار پروژه:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Portfolio</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        header {
            padding: 30px;
            background: #333;
            color: white;
            text-align: center;
        }

        nav {
            display: flex;
            flex-direction: column;
            gap: 10px;
            padding: 15px;
            background: #eee;
        }

        nav a {
            text-decoration: none;
            color: #333;
            padding: 10px;
        }

        .layout {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
            width: 90%;
            max-width: 1200px;
            margin: 20px auto;
        }

        .projects {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
        }

        .project {
            padding: 20px;
            background: #f1f1f1;
            border-radius: 8px;
        }

        img {
            max-width: 100%;
            height: auto;
        }

        footer {
            padding: 20px;
            text-align: center;
            background: #333;
            color: white;
        }

        @media (min-width: 600px) {
            .projects {
                grid-template-columns: repeat(2, 1fr);
            }

            nav {
                flex-direction: row;
            }
        }

        @media (min-width: 1000px) {
            .layout {
                grid-template-columns: 3fr 1fr;
            }

            .projects {
                grid-template-columns: repeat(2, 1fr);
            }
        }
    </style>
</head>
<body>

    <header>
        <h1>My Portfolio</h1>
        <p>Frontend Developer</p>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Projects</a>
        <a href="#">Contact</a>
    </nav>

    <div class="layout">

        <main>
            <section>
                <h2>About Me</h2>
                <p>
                    I am learning frontend development.
                </p>
            </section>

            <section>
                <h2>My Projects</h2>

                <div class="projects">
                    <article class="project">
                        <h3>Project 1</h3>
                        <p>HTML Project</p>
                    </article>

                    <article class="project">
                        <h3>Project 2</h3>
                        <p>CSS Project</p>
                    </article>

                    <article class="project">
                        <h3>Project 3</h3>
                        <p>JavaScript Project</p>
                    </article>

                    <article class="project">
                        <h3>Project 4</h3>
                        <p>React Project</p>
                    </article>
                </div>
            </section>
        </main>

        <aside>
            <h2>Contact</h2>
            <p>Email: example@email.com</p>
        </aside>

    </div>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

## **18. سؤالات مرور و مصاحبه (Interview / Review Questions)**

### **سؤالات مفهومی**

1. Responsive Web Design چیست؟
    
2. چرا طراحی واکنش‌گرا در توسعه وب اهمیت دارد؟
    
3. Viewport چیست؟
    
4. تفاوت Viewport با اندازه فیزیکی نمایشگر چیست؟
    
5. Meta Viewport چه کاربردی دارد؟
    
6. چرا باید Meta Viewport را در تمام صفحات HTML قرار دهیم؟
    
7. تفاوت Fixed Layout و Fluid Layout چیست؟
    
8. Responsive Image چیست؟
    
9. تفاوت `width: 100%` و `max-width: 100%` چیست؟
    
10. عنصر `<picture>` چه کاربردی دارد؟
    

### **سؤالات مربوط به CSS**

11. واحد `vw` چیست؟
    
12. تفاوت `vw` و `vh` چیست؟
    
13. تابع `clamp()` چه کاربردی دارد؟
    
14. Media Query چیست؟
    
15. ساختار کلی Media Query چگونه است؟
    
16. تفاوت `min-width` و `max-width` چیست؟
    
17. Breakpoint چیست؟
    
18. آیا Breakpointها مقادیر ثابت و اجباری دارند؟
    
19. تفاوت Media Typeهای `screen` و `print` چیست؟
    
20. ویژگی `orientation` چه کاربردی دارد؟
    

### **سؤالات پیشرفته**

21. Mobile First چیست؟
    
22. تفاوت Mobile First و Desktop First چیست؟
    
23. چرا استفاده از `min-width` در Mobile First رایج است؟
    
24. چگونه یک Layout سه‌ستونی را به یک ستون تبدیل می‌کنیم؟
    
25. چگونه از اسکرول افقی ناخواسته جلوگیری می‌کنیم؟
    
26. تفاوت CSS Grid و Flexbox در طراحی Responsive چیست؟
    
27. تفاوت `picture` و `img` چیست؟
    
28. ویژگی `srcset` چه کاربردی دارد؟
    
29. ویژگی `sizes` چه کاربردی دارد؟
    
30. چرا استفاده از اندازه ثابت برای تصاویر می‌تواند مشکل‌ساز باشد؟
    
31. چرا نباید فقط بر اساس نام دستگاه Breakpoint انتخاب کنیم؟
    
32. Frameworkهای CSS چگونه به طراحی Responsive کمک می‌کنند؟
    
33. چرا تست وب‌سایت در اندازه‌های مختلف نمایشگر اهمیت دارد؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با Responsive Web Design و روش‌های ساخت وب‌سایت‌های سازگار با اندازه‌های مختلف صفحه‌نمایش آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:

- Responsive Web Design روشی برای تطبیق ساختار و ظاهر وب‌سایت با اندازه‌های مختلف صفحه است.
    
- Viewport محدوده قابل مشاهده صفحه در مرورگر است.
    
- Meta Viewport برای تنظیم صحیح نمایش صفحه در موبایل ضروری است.
    
- `width: 100%` و `max-width: 100%` برای مدیریت اندازه تصاویر کاربرد دارند.
    
- عنصر `<picture>` امکان انتخاب تصاویر متفاوت بر اساس شرایط نمایش را فراهم می‌کند.
    
- `srcset` و `sizes` برای انتخاب منابع تصویری مناسب کاربرد دارند.
    
- واحد `vw` اندازه را بر اساس عرض Viewport محاسبه می‌کند.
    
- تابع `clamp()` مقدار را بین حداقل و حداکثر محدود می‌کند.
    
- Media Query امکان اعمال استایل‌های متفاوت بر اساس شرایط نمایش را فراهم می‌کند.
    
- Breakpoint نقطه‌ای است که در آن Layout تغییر می‌کند.
    
- Mobile First رویکردی برای شروع طراحی از نمایشگرهای کوچک است.
    
- CSS Grid و Flexbox ابزارهای مهمی برای ایجاد Layout واکنش‌گرا هستند.
    
- فریم‌ورک‌هایی مانند Bootstrap، Tailwind CSS و W3.CSS امکانات آماده Responsive ارائه می‌کنند.
    

---