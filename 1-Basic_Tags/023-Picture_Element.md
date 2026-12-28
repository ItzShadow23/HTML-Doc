# **فصل 23 - HTML Picture Element**

## **1. مقدمه**

در فصل‌های قبلی با نحوه نمایش تصاویر در HTML و استفاده از تگ `<img>` آشنا شدیم. همچنین یاد گرفتیم که چگونه تصاویر را به‌عنوان پس‌زمینه یا بخش‌هایی قابل کلیک در صفحات وب استفاده کنیم.

اما گاهی اوقات لازم است برای یک تصویر، نسخه‌های متفاوتی داشته باشیم؛ برای مثال:

- در صفحه‌نمایش‌های بزرگ، تصویر با ابعاد و جزئیات بیشتر نمایش داده شود.
    
- در موبایل، نسخه کوچک‌تر یا متفاوتی از تصویر نمایش داده شود.
    
- در مرورگرهای پشتیبانی‌کننده از فرمت‌های جدید، تصویر با حجم کمتر بارگذاری شود.
    
- در مرورگرهای قدیمی، یک تصویر جایگزین نمایش داده شود.
    

برای مدیریت این شرایط، HTML عنصری به نام `<picture>` در اختیار ما قرار می‌دهد.

عنصر `<picture>` به مرورگر اجازه می‌دهد از بین چند منبع تصویر، مناسب‌ترین گزینه را با توجه به شرایط انتخاب کند.

## **2. عنصر Picture چیست؟**

عنصر `<picture>` یک Container برای تعریف چند منبع تصویر (Image Sources) است.

این عنصر معمولاً شامل موارد زیر است:

- یک یا چند عنصر `<source>` برای معرفی تصاویر مختلف.
    
- یک عنصر `<img>` برای نمایش تصویر نهایی و تعریف تصویر جایگزین (Fallback).
    

ساختار کلی:

```
<picture>
    <source srcset="image-large.jpg">
    <source srcset="image-medium.jpg">

    <img src="image-default.jpg" alt="Description">
</picture>
```

مرورگر با توجه به شرایط و قوانین تعریف‌شده، یکی از منابع را انتخاب می‌کند.

**نکته مهم:** عنصر `<picture>` به‌تنهایی تصویر را نمایش نمی‌دهد. عنصر `<img>` مسئول نمایش تصویر است و باید آخرین فرزند مستقیم `<picture>` باشد.

## **3. ساختار و Syntax**

### **3.1. تگ** `<picture>`

این تگ محدوده‌ای را مشخص می‌کند که منابع مختلف یک تصویر در آن قرار می‌گیرند.

```
<picture>
    <!-- Image Sources -->

    <img src="default.jpg" alt="Example image">
</picture>
```

ویژگی‌های مهم:

- می‌تواند شامل چندین عنصر `<source>` باشد.
    
- باید شامل یک عنصر `<img>` باشد.
    
- عنصر `<img>` باید آخرین فرزند آن باشد.
    
- مرورگر منابع را بررسی می‌کند و گزینه مناسب را انتخاب می‌کند.
    

### **3.2. تگ** `<source>`

تگ `<source>` برای معرفی یک منبع جایگزین تصویر استفاده می‌شود.

این تگ یک عنصر خالی (Void Element) است و تگ بسته ندارد.

```
<source srcset="image.webp">
```

مهم‌ترین ویژگی‌های آن:

|Attribute|توضیح|
|---|---|
|`srcset`|مسیر یک یا چند فایل تصویری|
|`media`|شرط رسانه‌ای برای انتخاب منبع|
|`type`|نوع MIME تصویر|
|`sizes`|اندازه مورد انتظار تصویر در Layout برای انتخاب Candidateهای `srcset`|

### **3.3. ویژگی** `srcset`

ویژگی `srcset` مسیر تصویر یا مجموعه‌ای از تصاویر پیشنهادی را مشخص می‌کند.

مثال ساده:

```
<picture>
    <source srcset="image.webp">
    <img src="image.jpg" alt="Nature">
</picture>
```

در این مثال:

- مرورگر ابتدا منبع WebP را بررسی می‌کند.
    
- اگر منبع WebP قابل استفاده باشد، از آن استفاده می‌کند.
    
- در غیر این صورت، تصویر JPEG داخل `<img>` نمایش داده می‌شود.
    

ویژگی `srcset` می‌تواند چند فایل را نیز معرفی کند:

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1200.jpg 1200w
    "
    alt="Landscape"
>
```

در این حالت مرورگر با توجه به اندازه نمایش تصویر و شرایط دستگاه، گزینه مناسب را انتخاب می‌کند.

توجه کنید که استفاده از `srcset` داخل `<img>` نیز امکان‌پذیر است و همیشه به `<picture>` نیاز نداریم.

### **3.4. ویژگی** `media`

ویژگی `media` مشخص می‌کند که یک منبع تصویر در چه شرایطی مناسب است.

این ویژگی از Media Queryهای CSS استفاده می‌کند.

مثال:

```
<picture>
    <source
        media="(min-width: 650px)"
        srcset="desktop.jpg"
    >

    <source
        media="(min-width: 465px)"
        srcset="tablet.jpg"
    >

    <img src="mobile.jpg" alt="Responsive image">
</picture>
```

رفتار مرورگر:

- اگر عرض Viewport حداقل `650px` باشد، تصویر `desktop.jpg` انتخاب می‌شود.
    
- اگر عرض Viewport کمتر از `650px` و حداقل `465px` باشد، تصویر `tablet.jpg` انتخاب می‌شود.
    
- اگر هیچ‌کدام از شرایط برقرار نباشد، تصویر `mobile.jpg` نمایش داده می‌شود.
    

**نکته:** مرورگر اولین منبعی را که شرایط آن برقرار باشد و بتواند از آن استفاده کند انتخاب می‌کند. بنابراین ترتیب عناصر `<source>` اهمیت دارد.

### **3.5. ویژگی** `type`

ویژگی `type` نوع فایل تصویری را با استفاده از MIME Type مشخص می‌کند.

مثال:

```
<picture>
    <source
        type="image/webp"
        srcset="image.webp"
    >

    <source
        type="image/jpeg"
        srcset="image.jpg"
    >

    <img src="image.png" alt="Example">
</picture>
```

برخی MIME Typeهای رایج تصاویر:

|فرمت|MIME Type|
|---|---|
|JPEG|`image/jpeg`|
|PNG|`image/png`|
|WebP|`image/webp`|
|AVIF|`image/avif`|
|GIF|`image/gif`|
|SVG|`image/svg+xml`|

مرورگر می‌تواند با استفاده از `type` تشخیص دهد که آیا فرمت معرفی‌شده را پشتیبانی می‌کند یا خیر.

### **3.6. عنصر** `<img>` **به‌عنوان Fallback**

عنصر `<img>` باید آخرین فرزند مستقیم `<picture>` باشد.

```
<picture>
    <source
        type="image/avif"
        srcset="image.avif"
    >

    <source
        type="image/webp"
        srcset="image.webp"
    >

    <img
        src="image.jpg"
        alt="A beautiful landscape"
    >
</picture>
```

اگر هیچ‌کدام از منابع `<source>` قابل استفاده نباشند، مرورگر از تصویر JPEG استفاده می‌کند.

همچنین عنصر `<img>` برای مرورگرهایی که از `<picture>` پشتیبانی نمی‌کنند، نقش جایگزین را دارد.

ویژگی‌های مهم `<img>` همچنان قابل استفاده هستند:

- `src`
    
- `alt`
    
- `width`
    
- `height`
    
- `loading`
    
- `decoding`
    

## **4. مثال‌های پایه**

### **Example 1: استفاده ساده از Picture**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Picture Example</title>
</head>
<body>

    <picture>
        <source srcset="image.webp">

        <img
            src="image.jpg"
            alt="Nature landscape"
        >
    </picture>

</body>
</html>
```

در این مثال مرورگر ابتدا تصویر WebP را بررسی می‌کند و در صورت قابل استفاده نبودن آن، تصویر JPEG را نمایش می‌دهد.

### **Example 2: تغییر تصویر بر اساس اندازه صفحه**

```
<picture>
    <source
        media="(min-width: 1000px)"
        srcset="desktop.jpg"
    >

    <source
        media="(min-width: 600px)"
        srcset="tablet.jpg"
    >

    <img
        src="mobile.jpg"
        alt="Responsive landscape"
    >
</picture>
```

در این مثال سه تصویر متفاوت برای سه محدوده صفحه در نظر گرفته شده است.

### **Example 3: استفاده از فرمت‌های مختلف**

```
<picture>
    <source
        type="image/avif"
        srcset="photo.avif"
    >

    <source
        type="image/webp"
        srcset="photo.webp"
    >

    <img
        src="photo.jpg"
        alt="Mountain"
    >
</picture>
```

مرورگر از اولین فرمت قابل پشتیبانی استفاده می‌کند.

### **Example 4: ترکیب Media و Type**

```
<picture>
    <source
        media="(min-width: 900px)"
        type="image/avif"
        srcset="large.avif"
    >

    <source
        media="(min-width: 900px)"
        type="image/webp"
        srcset="large.webp"
    >

    <source
        type="image/webp"
        srcset="small.webp"
    >

    <img
        src="small.jpg"
        alt="Responsive image"
    >
</picture>
```

در این مثال هم اندازه صفحه و هم پشتیبانی از فرمت تصویر در انتخاب منبع تأثیر دارند.

## **5. کاربردهای اصلی Picture**

عنصر `<picture>` دو کاربرد اصلی دارد:

### **5.1. بهینه‌سازی مصرف پهنای باند (Bandwidth)**

فرض کنید یک تصویر با ابعاد بزرگ برای دسکتاپ و یک نسخه کوچک‌تر برای موبایل دارید.

اگر همیشه تصویر بزرگ را برای تمام دستگاه‌ها ارسال کنید، کاربران موبایل ممکن است حجم بیشتری از اینترنت مصرف کنند.

با استفاده از `<picture>` می‌توان برای اندازه‌های مختلف صفحه منابع جداگانه تعریف کرد.

```
<picture>
    <source
        media="(min-width: 768px)"
        srcset="hero-large.jpg"
    >

    <img
        src="hero-small.jpg"
        alt="Website banner"
    >
</picture>
```

در این مثال:

- نمایشگرهای بزرگ از `hero-large.jpg` استفاده می‌کنند.
    
- نمایشگرهای کوچک از `hero-small.jpg` استفاده می‌کنند.
    

**مزیت:** مرورگر لازم نیست همیشه فایل تصویری بزرگ را دریافت کند.

البته انتخاب فایل کوچک‌تر زمانی مفید است که واقعاً نسخه‌ای با ابعاد و حجم مناسب تولید کرده باشید.

### **5.2. پشتیبانی از فرمت‌های مختلف تصویر (Format Support)**

فرمت‌های مختلف تصویر ممکن است از نظر حجم، کیفیت و پشتیبانی مرورگر تفاوت داشته باشند.

برای مثال می‌توان AVIF و WebP را در اولویت قرار داد و JPEG را به‌عنوان جایگزین استفاده کرد.

```
<picture>
    <source
        type="image/avif"
        srcset="photo.avif"
    >

    <source
        type="image/webp"
        srcset="photo.webp"
    >

    <img
        src="photo.jpg"
        alt="Product image"
    >
</picture>
```

در این ساختار:

- ابتدا AVIF بررسی می‌شود.
    
- اگر قابل استفاده نباشد، WebP بررسی می‌شود.
    
- در نهایت JPEG به‌عنوان Fallback استفاده می‌شود.
    

**نکته:** صرفاً معرفی چند فرمت باعث تبدیل خودکار تصاویر نمی‌شود. باید فایل‌های هر فرمت را از قبل تولید کرده باشید.

## **6. مباحث تکمیلی و کاربردی**

### **6.1. تفاوت Responsive Images و Art Direction**

در طراحی تصاویر واکنش‌گرا (Responsive Images) دو مفهوم مهم وجود دارد که نباید با یکدیگر اشتباه گرفته شوند.

**Responsive Image Selection**

در این روش، محتوای تصویر یکسان است، اما نسخه‌های مختلف آن با ابعاد یا وضوح متفاوت ارائه می‌شوند.

برای مثال:

- نسخه کوچک برای موبایل
    
- نسخه متوسط برای تبلت
    
- نسخه بزرگ برای دسکتاپ
    

```
<img
    src="photo-800.jpg"
    srcset="
        photo-400.jpg 400w,
        photo-800.jpg 800w,
        photo-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 50vw"
    alt="Landscape"
>
```

**Art Direction**

در این روش، ممکن است خود محتوای تصویری برای اندازه‌های مختلف تغییر کند.

برای مثال:

- در دسکتاپ، تصویر کامل یک منظره نمایش داده شود.
    
- در موبایل، بخش مهم‌تری از همان منظره با برش متفاوت نمایش داده شود.
    

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="portrait-crop.jpg"
    >

    <img
        src="landscape.jpg"
        alt="Mountain landscape"
    >
</picture>
```

در این مثال تصویر موبایل و دسکتاپ الزاماً یک فایل با ابعاد متفاوت نیستند؛ بلکه می‌توانند ترکیب‌بندی متفاوتی داشته باشند.

|ویژگی|Responsive Image Selection|Art Direction|
|---|---|---|
|هدف|انتخاب وضوح مناسب|تغییر ترکیب‌بندی تصویر|
|محتوای تصویر|معمولاً یکسان|ممکن است متفاوت باشد|
|ابزار رایج|`srcset` و `sizes`|`<picture>` و `media`|
|کاربرد|بهینه‌سازی بارگذاری|نمایش بهتر محتوا در اندازه‌های مختلف|

### **6.2. تفاوت srcset در img و picture**

هر دو روش می‌توانند برای ارائه تصاویر واکنش‌گرا استفاده شوند؛ اما کاربردهای یکسانی ندارند.

**استفاده از srcset در img**

```
<img
    src="photo-800.jpg"
    srcset="
        photo-400.jpg 400w,
        photo-800.jpg 800w,
        photo-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 50vw"
    alt="Nature"
>
```

در این روش مرورگر از میان تصاویر معرفی‌شده، گزینه مناسب را با توجه به شرایط انتخاب می‌کند.

**استفاده از picture**

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="mobile-crop.jpg"
    >

    <img
        src="desktop-landscape.jpg"
        alt="Nature"
    >
</picture>
```

در این روش می‌توان منبع تصویر را بر اساس شرایط مشخص تغییر داد.

### **6.3. Descriptorهای ویژگی srcset**

ویژگی `srcset` می‌تواند از Descriptorهای مختلف برای توصیف تصاویر استفاده کند.

دو Descriptor پرکاربرد عبارت‌اند از:

**الف) Width Descriptor با w**

این Descriptor عرض واقعی فایل تصویر را برحسب پیکسل مشخص می‌کند.

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1600.jpg 1600w
    "
    sizes="100vw"
    alt="Example"
>
```

در این مثال:

- `400w` یعنی عرض فایل تصویر 400 پیکسل است.
    
- `800w` یعنی عرض فایل تصویر 800 پیکسل است.
    
- `1600w` یعنی عرض فایل تصویر 1600 پیکسل است.
    

**نکته:** مقدار `w` باید با عرض واقعی فایل مطابقت داشته باشد، نه عرضی که قرار است تصویر در صفحه نمایش داده شود.

**ب) Pixel Density Descriptor با x**

این Descriptor چگالی پیکسلی یا نسبت وضوح تصویر را مشخص می‌کند.

```
<img
    src="logo-1x.png"
    srcset="
        logo-1x.png 1x,
        logo-2x.png 2x,
        logo-3x.png 3x
    "
    alt="Company Logo"
>
```

در این مثال:

- `1x` نسخه معمولی تصویر است.
    
- `2x` نسخه‌ای با دو برابر تراکم پیکسلی است.
    
- `3x` نسخه‌ای با سه برابر تراکم پیکسلی است.
    

این روش برای لوگوها و آیکون‌هایی که باید در نمایشگرهای با تراکم پیکسلی بالا واضح باشند، کاربرد دارد.

**توجه:** نباید Descriptorهای `w` و `x` را در یک فهرست `srcset` با هم ترکیب کنید.

### **6.4. ویژگی sizes**

ویژگی `sizes` مشخص می‌کند که تصویر در Layout تقریباً چه عرضی خواهد داشت.

این ویژگی به مرورگر کمک می‌کند تا با توجه به فضای مورد نیاز تصویر، گزینه مناسبی را از `srcset` انتخاب کند.

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 50vw,
        33vw
    "
    alt="Landscape"
>
```

معنی این مثال:

- اگر عرض Viewport حداکثر `600px` باشد، تصویر تقریباً `100vw` عرض دارد.
    
- اگر عرض Viewport حداکثر `1000px` باشد، تصویر تقریباً `50vw` عرض دارد.
    
- در شرایط دیگر، تصویر تقریباً `33vw` عرض دارد.
    

`vw` واحدی در CSS است که نسبت به عرض Viewport محاسبه می‌شود.

برای مثال، `50vw` یعنی 50 درصد عرض Viewport.

**نکته:** ویژگی `sizes` معمولاً همراه با Width Descriptor یعنی `w` استفاده می‌شود. در حالت معمول، برای استفاده از `x` نیازی به `sizes` نیست.

### **6.5. ترتیب عناصر source**

ترتیب عناصر `<source>` اهمیت زیادی دارد.

مرورگر از اولین منبعی که شرایط آن برقرار باشد و بتواند از آن استفاده کند، استفاده می‌کند.

مثال نادرست:

```
<picture>
    <source
        media="(min-width: 400px)"
        srcset="large.jpg"
    >

    <source
        media="(min-width: 800px)"
        srcset="extra-large.jpg"
    >

    <img src="small.jpg" alt="Example">
</picture>
```

در Viewport با عرض `1000px`، شرط منبع اول نیز برقرار است. بنابراین مرورگر ممکن است همان منبع اول را انتخاب کند و به منبع دوم نرسد.

نسخه بهتر:

```
<picture>
    <source
        media="(min-width: 800px)"
        srcset="extra-large.jpg"
    >

    <source
        media="(min-width: 400px)"
        srcset="large.jpg"
    >

    <img src="small.jpg" alt="Example">
</picture>
```

در این ساختار، شرط خاص‌تر و بزرگ‌تر در اولویت قرار گرفته است.

### **6.6. استفاده از CSS برای کنترل اندازه تصویر**

عنصر `<picture>` وظیفه انتخاب منبع تصویر را دارد؛ اما برای کنترل اندازه و ظاهر تصویر می‌توان از CSS استفاده کرد.

```
<style>
    picture img {
        width: 100%;
        max-width: 800px;
        height: auto;
        display: block;
    }
</style>

<picture>
    <source
        media="(max-width: 600px)"
        srcset="mobile.jpg"
    >

    <img
        src="desktop.jpg"
        alt="Responsive image"
    >
</picture>
```

در این مثال:

- `width: 100%` باعث می‌شود تصویر از عرض Container بیشتر نشود.
    
- `max-width: 800px` حداکثر عرض تصویر را محدود می‌کند.
    
- `height: auto` نسبت ابعاد تصویر را حفظ می‌کند.
    
- `display: block` تصویر را به‌صورت عنصر Block نمایش می‌دهد.
    

### **6.7. تفاوت picture و background-image**

هر دو می‌توانند تصاویر متفاوتی را برای اندازه‌های مختلف صفحه نمایش دهند؛ اما کاربردشان متفاوت است.

|ویژگی|`<picture>`|`background-image`|
|---|---|---|
|نوع|عنصر HTML|ویژگی CSS|
|نمایش محتوایی تصویر|بله|معمولاً خیر|
|پشتیبانی از alt|از طریق img|ندارد|
|انتخاب منبع با Media Query|بله|با Media Query در CSS|
|انتخاب فرمت با type|بله|مستقیماً از طریق type ندارد|
|مناسب برای|تصاویر محتوایی|تصاویر تزئینی|

مثال استفاده از Media Query در CSS:

```
<style>
    .hero {
        width: 100%;
        height: 300px;
        background-image: url("desktop.jpg");
        background-size: cover;
        background-position: center;
    }

    @media (max-width: 600px) {
        .hero {
            background-image: url("mobile.jpg");
        }
    }
</style>

<div class="hero"></div>
```

در این مثال، تصویر پس‌زمینه با CSS تغییر می‌کند؛ اما امکان تعریف `alt` برای آن وجود ندارد.

### **6.8. Accessibility و دسترس‌پذیری**

در زمان استفاده از `<picture>` باید اصول دسترس‌پذیری (Accessibility) را رعایت کنیم.

ویژگی `alt` باید روی عنصر `<img>` قرار بگیرد، نه روی `<picture>` یا `<source>`.

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="mobile.jpg"
    >

    <img
        src="desktop.jpg"
        alt="A red car parked beside a mountain road"
    >
</picture>
```

چند نکته مهم:

- متن `alt` باید محتوای تصویری را به‌درستی توصیف کند.
    
- متن جایگزین باید با توجه به معنای تصویر نوشته شود.
    
- برای تصاویر تزئینی از `alt=""` استفاده کنید.
    
- تغییر فایل تصویر نباید باعث تغییر غیرضروری در معنای متن جایگزین شود.
    

مثال تصویر تزئینی:

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="mobile-decoration.webp"
    >

    <img
        src="desktop-decoration.webp"
        alt=""
    >
</picture>
```

### **6.9. Performance و بهینه‌سازی**

برای بهبود عملکرد تصاویر بهتر است موارد زیر را رعایت کنید:

- تصاویر را در ابعاد واقعی مورد نیاز تولید کنید.
    
- از فرمت‌های بهینه مانند AVIF و WebP در صورت مناسب بودن استفاده کنید.
    
- برای تصاویر بزرگ، نسخه‌های متناسب با اندازه صفحه ایجاد کنید.
    
- از `width` و `height` برای مشخص کردن ابعاد تصویر استفاده کنید.
    
- برای تصاویر غیرضروری در ابتدای صفحه، از Lazy Loading استفاده کنید.
    
- برای تصویر اصلی و مهم بالای صفحه، Lazy Loading را بدون بررسی استفاده نکنید.
    

مثال:

```
<picture>
    <source
        type="image/avif"
        srcset="product.avif"
    >

    <source
        type="image/webp"
        srcset="product.webp"
    >

    <img
        src="product.jpg"
        alt="Product"
        width="800"
        height="600"
        loading="lazy"
        decoding="async"
    >
</picture>
```

در این مثال:

- `loading="lazy"` بارگذاری تصویر را تا نزدیک شدن به محدوده نمایش به تعویق می‌اندازد.
    
- `decoding="async"` به مرورگر اجازه می‌دهد رمزگشایی تصویر را به‌صورت غیرهم‌زمان انجام دهد.
    
- `width` و `height` به مرورگر کمک می‌کنند فضای مورد نیاز تصویر را از قبل مشخص کند.
    

**نکته:** برای تصویر اصلی Hero یا LCP صفحه، معمولاً باید از بارگذاری فوری استفاده کرد و در صورت نیاز از اولویت بارگذاری مناسب بهره برد.

## **7. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: حذف img از picture**

کد نادرست:

```
<picture>
    <source srcset="image.webp">
</picture>
```

مشکل: عنصر `<picture>` خودش تصویر را نمایش نمی‌دهد.

کد صحیح:

```
<picture>
    <source srcset="image.webp">
    <img src="image.jpg" alt="Example">
</picture>
```

### **اشتباه 2: قرار دادن img قبل از source**

کد نادرست:

```
<picture>
    <img src="image.jpg" alt="Example">
    <source srcset="image.webp">
</picture>
```

مشکل: عنصر `<img>` باید آخرین فرزند `<picture>` باشد.

### **اشتباه 3: استفاده از src به جای srcset در source**

کد نادرست:

```
<picture>
    <source src="image.webp">
    <img src="image.jpg" alt="Example">
</picture>
```

کد صحیح:

```
<picture>
    <source srcset="image.webp">
    <img src="image.jpg" alt="Example">
</picture>
```

### **اشتباه 4: اشتباه در ترتیب Media Queryها**

اگر شرط عمومی‌تر زودتر قرار بگیرد، ممکن است منبع مورد نظر برای صفحه‌های بزرگ‌تر هرگز انتخاب نشود.

### **اشتباه 5: فراموش کردن alt**

کد نامناسب:

```
<picture>
    <source srcset="image.webp">
    <img src="image.jpg">
</picture>
```

کد بهتر:

```
<picture>
    <source srcset="image.webp">
    <img src="image.jpg" alt="A mountain landscape">
</picture>
```

### **اشتباه 6: تصور اینکه picture تصاویر را تولید می‌کند**

عنصر `<picture>` فایل‌های تصویری را تبدیل یا تولید نمی‌کند. تمام فایل‌های معرفی‌شده باید از قبل وجود داشته باشند.

### **اشتباه 7: ترکیب نادرست w و x**

در یک مقدار `srcset` نباید Width Descriptor و Pixel Density Descriptor را با یکدیگر ترکیب کنید.

### **اشتباه 8: استفاده نادرست از type**

مقدار `type` باید MIME Type معتبر و متناسب با فایل باشد.

مثال صحیح:

```
<source type="image/webp" srcset="image.webp">
```

## **8. نکات کلیدی (Key Notes)**

- `<picture>` برای معرفی چند منبع تصویری به مرورگر استفاده می‌شود.
    
- `<picture>` به‌تنهایی تصویر را نمایش نمی‌دهد.
    
- عنصر `<img>` باید آخرین فرزند مستقیم `<picture>` باشد.
    
- ویژگی `srcset` منابع تصویری را معرفی می‌کند.
    
- ویژگی `media` برای تعریف شرایط نمایش منبع استفاده می‌شود.
    
- ویژگی `type` نوع MIME تصویر را مشخص می‌کند.
    
- مرورگر اولین منبع مناسب و قابل استفاده را انتخاب می‌کند.
    
- تصویر داخل `<img>` نقش Fallback را دارد.
    
- برای تغییر ترکیب‌بندی تصویر از Art Direction استفاده می‌شود.
    
- برای انتخاب وضوح مناسب از `srcset` و `sizes` استفاده می‌شود.
    
- مقدار `alt` باید در عنصر `<img>` قرار بگیرد.
    
- عنصر `<picture>` جایگزین کامل `<img>` نیست؛ بلکه مکمل آن است.
    
- استفاده از چند فرمت تصویری بدون وجود فایل‌های واقعی آن فرمت‌ها فایده‌ای ندارد.
    

## **9. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Picture Element|عنصر Picture|
|Source|منبع|
|Responsive Images|تصاویر واکنش‌گرا|
|Art Direction|تغییر ترکیب‌بندی تصویر|
|Fallback|جایگزین در صورت عدم امکان استفاده از منبع اصلی|
|Bandwidth|پهنای باند|
|MIME Type|نوع رسانه اینترنتی|
|Viewport|محدوده قابل مشاهده صفحه|
|Media Query|شرط رسانه‌ای|
|Image Format|فرمت تصویر|
|Source Selection|انتخاب منبع|
|Image Resolution|وضوح تصویر|
|Pixel Density|تراکم پیکسلی|
|Width Descriptor|توصیفگر عرض|
|Accessibility|دسترس‌پذیری|
|Lazy Loading|بارگذاری تنبل|
|Image Optimization|بهینه‌سازی تصویر|
|LCP|بزرگ‌ترین بخش محتوایی قابل مشاهده|
|Candidate|گزینه پیشنهادی برای انتخاب مرورگر|

## **10. تمرین‌ها (Exercises)**

### **تمرین 1: Picture ساده**

یک عنصر `<picture>` بسازید که ابتدا تصویر WebP و در صورت عدم پشتیبانی، تصویر JPEG را نمایش دهد.

### **تمرین 2: تصاویر واکنش‌گرا**

سه تصویر برای موبایل، تبلت و دسکتاپ تعریف کنید:

- موبایل: کمتر از `600px`
    
- تبلت: از `600px` تا کمتر از `1000px`
    
- دسکتاپ: `1000px` و بیشتر
    

### **تمرین 3: فرمت‌های مختلف**

یک تصویر با فرمت‌های AVIF، WebP و JPEG تعریف کنید. JPEG باید Fallback باشد.

### **تمرین 4: ترکیب Media و Type**

یک ساختار ایجاد کنید که:

- در نمایشگرهای بزرگ از AVIF استفاده کند.
    
- در نمایشگرهای کوچک از WebP استفاده کند.
    
- در صورت عدم امکان استفاده از منابع، JPEG نمایش داده شود.
    

### **تمرین 5: Art Direction**

برای یک تصویر منظره، نسخه افقی دسکتاپ و نسخه عمودی موبایل در نظر بگیرید.

### **تمرین 6: srcset**

یک تصویر با سه نسخه `400px`، `800px` و `1200px` ایجاد کنید و با `srcset` معرفی کنید.

### **تمرین 7: Pixel Density**

برای یک لوگو سه نسخه با تراکم پیکسلی `1x`، `2x` و `3x` تعریف کنید.

### **تمرین 8: sizes**

یک تصویر طراحی کنید که:

- در صفحه‌های حداکثر `600px` عرضی برابر `100vw` داشته باشد.
    
- در صفحه‌های حداکثر `1000px` عرضی برابر `50vw` داشته باشد.
    
- در سایر شرایط عرضی برابر `33vw` داشته باشد.
    

### **تمرین 9: Accessibility**

یک تصویر واکنش‌گرا ایجاد کنید که دارای متن جایگزین مناسب باشد.

### **تمرین 10: بهینه‌سازی**

یک تصویر با فرمت‌های AVIF و WebP و JPEG تعریف کنید و ویژگی‌های زیر را روی `<img>` قرار دهید:

- `width`
    
- `height`
    
- `loading`
    
- `decoding`
    
- `alt`
    

### **تمرین 11: رفع اشکال**

کد زیر را اصلاح کنید:

```
<picture>
    <img src="default.jpg">

    <source
        media="(min-width: 800px)"
        src="large.webp"
    >
</picture>
```

### **تمرین 12: تحلیل کد**

کد زیر را بررسی کنید و توضیح دهید در Viewport با عرض `1200px` کدام تصویر انتخاب می‌شود و چرا.

```
<picture>
    <source
        media="(min-width: 500px)"
        srcset="medium.jpg"
    >

    <source
        media="(min-width: 1000px)"
        srcset="large.jpg"
    >

    <img src="small.jpg" alt="Example">
</picture>
```

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<picture>
    <source
        type="image/webp"
        srcset="image.webp"
    >

    <img
        src="image.jpg"
        alt="Example image"
    >
</picture>
```

### **پاسخ تمرین 2**

```
<picture>
    <source
        media="(min-width: 1000px)"
        srcset="desktop.jpg"
    >

    <source
        media="(min-width: 600px)"
        srcset="tablet.jpg"
    >

    <img
        src="mobile.jpg"
        alt="Responsive image"
    >
</picture>
```

### **پاسخ تمرین 3**

```
<picture>
    <source
        type="image/avif"
        srcset="image.avif"
    >

    <source
        type="image/webp"
        srcset="image.webp"
    >

    <img
        src="image.jpg"
        alt="Example"
    >
</picture>
```

### **پاسخ تمرین 4**

```
<picture>
    <source
        media="(min-width: 800px)"
        type="image/avif"
        srcset="large.avif"
    >

    <source
        media="(min-width: 800px)"
        type="image/webp"
        srcset="large.webp"
    >

    <source
        type="image/webp"
        srcset="small.webp"
    >

    <img
        src="fallback.jpg"
        alt="Example image"
    >
</picture>
```

### **پاسخ تمرین 5**

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="portrait.jpg"
    >

    <img
        src="landscape.jpg"
        alt="Mountain landscape"
    >
</picture>
```

### **پاسخ تمرین 6**

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1200.jpg 1200w
    "
    sizes="100vw"
    alt="Example"
>
```

### **پاسخ تمرین 7**

```
<img
    src="logo-1x.png"
    srcset="
        logo-1x.png 1x,
        logo-2x.png 2x,
        logo-3x.png 3x
    "
    alt="Company Logo"
>
```

### **پاسخ تمرین 8**

```
<img
    src="image-800.jpg"
    srcset="
        image-400.jpg 400w,
        image-800.jpg 800w,
        image-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 50vw,
        33vw
    "
    alt="Example"
>
```

### **پاسخ تمرین 9**

```
<picture>
    <source
        media="(max-width: 600px)"
        srcset="mobile.jpg"
    >

    <img
        src="desktop.jpg"
        alt="A family walking in a green park"
    >
</picture>
```

### **پاسخ تمرین 10**

```
<picture>
    <source
        type="image/avif"
        srcset="product.avif"
    >

    <source
        type="image/webp"
        srcset="product.webp"
    >

    <img
        src="product.jpg"
        alt="Product image"
        width="800"
        height="600"
        loading="lazy"
        decoding="async"
    >
</picture>
```

### **پاسخ تمرین 11**

```
<picture>
    <source
        media="(min-width: 800px)"
        srcset="large.webp"
    >

    <img
        src="default.jpg"
        alt="Example image"
    >
</picture>
```

تغییرات:

- عنصر `<source>` قبل از `<img>` قرار گرفت.
    
- ویژگی `src` به `srcset` تغییر کرد.
    
- ویژگی `alt` به تصویر اضافه شد.
    

### **پاسخ تمرین 12**

در Viewport با عرض `1200px` هر دو شرط زیر برقرار هستند:

- `min-width: 500px`
    
- `min-width: 1000px`
    

اما چون منبع اول زودتر قرار گرفته است، مرورگر همان `medium.jpg` را انتخاب می‌کند و به منبع دوم نمی‌رسد.

برای اصلاح:

```
<picture>
    <source
        media="(min-width: 1000px)"
        srcset="large.jpg"
    >

    <source
        media="(min-width: 500px)"
        srcset="medium.jpg"
    >

    <img src="small.jpg" alt="Example">
</picture>
```

## **12. پروژه کوچک (Mini Project)**

### **پروژه: Responsive Image Gallery**

یک صفحه HTML بسازید که شامل مجموعه‌ای از تصاویر واکنش‌گرا باشد.

**الزامات پروژه:**

1. حداقل 3 تصویر در صفحه قرار دهید.
    
2. برای هر تصویر از عنصر `<picture>` استفاده کنید.
    
3. برای هر تصویر حداقل دو منبع مختلف تعریف کنید.
    
4. تصاویر موبایل و دسکتاپ باید در صورت نیاز ترکیب‌بندی متفاوتی داشته باشند.
    
5. برای تصاویر از فرمت‌های مختلف استفاده کنید.
    
6. برای تمام تصاویر متن جایگزین مناسب تعریف کنید.
    
7. اندازه تصاویر را با CSS کنترل کنید.
    
8. از `width` و `height` استفاده کنید.
    
9. برای تصاویر پایین صفحه از Lazy Loading استفاده کنید.
    
10. ساختار HTML را معنایی و استاندارد نگه دارید.
    

**ساختار پیشنهادی فایل‌ها:**

```
responsive-image-gallery/
│
├── index.html
│
├── css/
│   └── style.css
│
└── images/
    ├── image-1/
    │   ├── desktop.avif
    │   ├── mobile.avif
    │   └── fallback.jpg
    │
    ├── image-2/
    │   ├── desktop.webp
    │   ├── mobile.webp
    │   └── fallback.jpg
    │
    └── image-3/
        ├── desktop.avif
        ├── mobile.webp
        └── fallback.jpg
```

## **13. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<picture>` در HTML چه کاربردی دارد؟
    
2. تفاوت `<picture>` و `<img>` چیست؟
    
3. چرا باید `<img>` آخرین فرزند `<picture>` باشد؟
    
4. تگ `<source>` چه وظیفه‌ای دارد؟
    
5. ویژگی `srcset` چیست؟
    
6. ویژگی `media` چه کاربردی دارد؟
    
7. ویژگی `type` چه اطلاعاتی را مشخص می‌کند؟
    
8. منظور از Fallback چیست؟
    
9. مرورگر چگونه منبع تصویر مناسب را انتخاب می‌کند؟
    
10. چرا ترتیب عناصر `<source>` اهمیت دارد؟
    
11. چه تفاوتی بین AVIF و WebP و JPEG وجود دارد؟
    
12. چگونه می‌توان تصاویر متفاوتی برای موبایل و دسکتاپ نمایش داد؟
    
13. منظور از Responsive Images چیست؟
    
14. مفهوم Art Direction چیست؟
    
15. چه تفاوتی بین Responsive Image Selection و Art Direction وجود دارد؟
    
16. ویژگی `sizes` چه کاربردی دارد؟
    
17. تفاوت Descriptorهای `w` و `x` چیست؟
    
18. آیا می‌توان Descriptorهای `w` و `x` را در یک srcset ترکیب کرد؟
    
19. آیا عنصر `<picture>` تصاویر را تبدیل می‌کند؟
    
20. آیا می‌توان از CSS برای تغییر تصویر پس‌زمینه در اندازه‌های مختلف استفاده کرد؟
    
21. چرا ویژگی `alt` باید روی `<img>` قرار بگیرد؟
    
22. چه زمانی باید از `loading="lazy"` استفاده کنیم؟
    
23. چرا استفاده از `width` و `height` برای تصاویر مفید است؟
    
24. آیا استفاده از `<picture>` همیشه ضروری است؟
    
25. چه زمانی استفاده از `srcset` در `<img>` انتخاب مناسب‌تری است؟
    

## **14. خلاصه فصل (Summary)**

در این فصل با عنصر `<picture>` آشنا شدیم و یاد گرفتیم که چگونه چند منبع تصویری را برای یک تصویر معرفی کنیم تا مرورگر بتواند مناسب‌ترین گزینه را انتخاب کند.

مهم‌ترین مفاهیم این فصل:

|مفهوم|کاربرد|
|---|---|
|`<picture>`|تعریف چند منبع تصویر|
|`<source>`|معرفی منابع جایگزین|
|`srcset`|مشخص کردن فایل‌های تصویری|
|`media`|تعیین شرایط انتخاب منبع|
|`type`|تعیین فرمت تصویر|
|`<img>`|نمایش تصویر و تعریف Fallback|
|`sizes`|اعلام اندازه مورد انتظار تصویر در Layout|
|`w`|تعیین عرض واقعی فایل تصویر|
|`x`|تعیین تراکم پیکسلی تصویر|

**نتیجه:** عنصر `<picture>` یکی از ابزارهای مهم HTML برای مدیریت تصاویر واکنش‌گرا، بهینه‌سازی مصرف پهنای باند و ارائه فرمت‌های مختلف تصویر است. استفاده صحیح از آن باعث می‌شود تصاویر متناسب با شرایط دستگاه و نیاز کاربران نمایش داده شوند.

---