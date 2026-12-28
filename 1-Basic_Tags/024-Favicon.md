# **فصل 24 - HTML Favicon**

## **1. مقدمه**

هنگامی که یک وب‌سایت را در مرورگر باز می‌کنید، معمولاً در کنار عنوان صفحه (Page Title) یک آیکون کوچک نمایش داده می‌شود.

این آیکون کوچک **Favicon** نام دارد.

Favicon یکی از اجزای ظاهری و هویتی وب‌سایت است که به کاربران کمک می‌کند صفحات یک وب‌سایت را سریع‌تر تشخیص دهند.

برای مثال:

- هنگام باز کردن یک وب‌سایت، آیکون آن در کنار عنوان صفحه در Tab مرورگر نمایش داده می‌شود.
    
- هنگام ذخیره یک وب‌سایت در Bookmarks، ممکن است آیکون آن کنار نام وب‌سایت دیده شود.
    
- در برخی محیط‌های مرورگر و دستگاه‌ها، Favicon برای نمایش هویت وب‌سایت استفاده می‌شود.
    

## **2. Favicon چیست؟**

Favicon مخفف عبارت **Favorite Icon** است.

Favicon یک تصویر کوچک است که برای شناسایی بصری یک وب‌سایت استفاده می‌شود.

ویژگی‌های یک Favicon مناسب:

- طراحی ساده و قابل تشخیص داشته باشد.
    
- در ابعاد کوچک خوانا باشد.
    
- کنتراست (Contrast) مناسبی داشته باشد.
    
- با هویت بصری وب‌سایت هماهنگ باشد.
    
- در صورت نیاز، نسخه‌های مختلفی برای اندازه‌ها و محیط‌های متفاوت داشته باشد.
    

معمولاً از لوگوی ساده‌شده یا نماد اختصاصی وب‌سایت برای Favicon استفاده می‌شود.

## **3. محل نمایش Favicon**

Favicon ممکن است در بخش‌های مختلف مرورگر و سیستم‌عامل نمایش داده شود:

- Browser Tab: کنار عنوان صفحه در تب مرورگر.
    
- Bookmarks: در فهرست صفحات ذخیره‌شده.
    
- Browser History: در تاریخچه مرورگر.
    
- Home Screen: در برخی دستگاه‌ها هنگام اضافه کردن وب‌سایت به صفحه اصلی.
    
- Search Results: در برخی نتایج جست‌وجو، بسته به موتور جست‌وجو و شرایط آن.
    

**نکته:** نحوه نمایش Favicon در مرورگرها و دستگاه‌های مختلف یکسان نیست و ممکن است هر محیط از فایل یا اندازه متفاوتی استفاده کند.

## **4. افزودن Favicon به HTML**

برای اضافه کردن Favicon به یک صفحه HTML از عنصر `<link>` داخل بخش `<head>` استفاده می‌کنیم.

ساختار کلی:

```
<head>
    <title>My Website</title>

    <link
        rel="icon"
        type="image/x-icon"
        href="/images/favicon.ico"
    >
</head>
```

در این ساختار سه ویژگی مهم وجود دارد:

|Attribute|توضیح|
|---|---|
|`rel`|نوع رابطه فایل خارجی با سند HTML|
|`type`|نوع رسانه یا MIME Type فایل|
|`href`|مسیر فایل Favicon|

### **4.1. ویژگی rel**

ویژگی `rel` مشخص می‌کند که فایل معرفی‌شده چه ارتباطی با سند HTML دارد.

برای Favicon مقدار آن معمولاً برابر `icon` است.

```
<link rel="icon" href="favicon.ico">
```

مرورگر با مشاهده این ویژگی متوجه می‌شود که فایل معرفی‌شده، آیکون وب‌سایت است.

### **4.2. ویژگی type**

ویژگی `type` نوع فایل را مشخص می‌کند.

مثال:

```
<link
    rel="icon"
    type="image/x-icon"
    href="favicon.ico"
>
```

چند MIME Type رایج برای Favicon:

|فرمت|MIME Type|
|---|---|
|ICO|`image/x-icon`|
|PNG|`image/png`|
|SVG|`image/svg+xml`|
|GIF|`image/gif`|
|JPEG|`image/jpeg`|

در بسیاری از موارد مرورگر می‌تواند نوع فایل را تشخیص دهد؛ بنابراین ویژگی `type` همیشه اجباری نیست.

### **4.3. ویژگی href**

ویژگی `href` مسیر فایل Favicon را مشخص می‌کند.

مثال با مسیر نسبی:

```
<link rel="icon" href="favicon.ico">
```

مثال با مسیر مطلق از ریشه وب‌سایت:

```
<link rel="icon" href="/images/favicon.ico">
```

مثال با فایل PNG:

```
<link
    rel="icon"
    type="image/png"
    href="/images/favicon.png"
>
```

مثال با فایل SVG:

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/images/favicon.svg"
>
```

**نکته:** استفاده از مسیر صحیح بسیار مهم است. اگر مرورگر نتواند فایل را در مسیر مشخص‌شده پیدا کند، Favicon نمایش داده نمی‌شود.

## **5. فرمت‌های Favicon**

Favicon می‌تواند در فرمت‌های تصویری مختلفی ذخیره شود.

### **5.1. ICO**

فرمت ICO یکی از فرمت‌های قدیمی و شناخته‌شده برای Favicon است.

```
<link
    rel="icon"
    type="image/x-icon"
    href="/favicon.ico"
>
```

ویژگی‌ها:

- پشتیبانی گسترده در مرورگرها.
    
- امکان قرار دادن چند اندازه تصویر در یک فایل ICO.
    
- مناسب برای سازگاری با محیط‌های مختلف.
    

### **5.2. PNG**

PNG یک فرمت تصویری رایج است که از پس‌زمینه شفاف (Transparency) پشتیبانی می‌کند.

```
<link
    rel="icon"
    type="image/png"
    href="/favicon.png"
>
```

ویژگی‌ها:

- پشتیبانی از شفافیت.
    
- کیفیت مناسب برای آیکون‌ها.
    
- مناسب برای طراحی‌های ساده و لوگوها.
    

### **5.3. SVG**

SVG یک فرمت برداری (Vector) است.

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/favicon.svg"
>
```

ویژگی‌ها:

- مقیاس‌پذیری بدون افت کیفیت.
    
- حجم مناسب برای آیکون‌های ساده.
    
- قابلیت تعریف رنگ و شکل با ساختار برداری.
    
- مناسب برای نمایش در اندازه‌های مختلف، در مرورگرهای پشتیبانی‌کننده.
    

### **5.4. GIF و JPEG**

این فرمت‌ها نیز در برخی مرورگرها برای Favicon قابل استفاده هستند.

```
<link rel="icon" type="image/gif" href="/favicon.gif">
```

```
<link rel="icon" type="image/jpeg" href="/favicon.jpg">
```

با این حال، برای Favicon معمولاً ICO، PNG و SVG انتخاب‌های رایج‌تری هستند.

## **6. مثال‌های عملی**

### **Example 1: افزودن Favicon ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/x-icon"
        href="favicon.ico"
    >
</head>
<body>

    <h1>Welcome to My Website</h1>

    <p>This website has a favicon.</p>

</body>
</html>
```

در این مثال فایل `favicon.ico` در مسیر مشخص‌شده قرار دارد.

### **Example 2: استفاده از PNG**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/png"
        href="images/favicon.png"
    >
</head>
<body>

    <h1>My Website</h1>

</body>
</html>
```

### **Example 3: استفاده از SVG**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/svg+xml"
        href="images/favicon.svg"
    >
</head>
<body>

    <h1>SVG Favicon Example</h1>

</body>
</html>
```

### **Example 4: استفاده از چند Favicon**

می‌توان برای مرورگرها و محیط‌های مختلف، چند فایل آیکون معرفی کرد.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/svg+xml"
        href="/favicon.svg"
    >

    <link
        rel="icon"
        type="image/png"
        sizes="32x32"
        href="/favicon-32x32.png"
    >

    <link
        rel="icon"
        type="image/png"
        sizes="16x16"
        href="/favicon-16x16.png"
    >

    <link
        rel="shortcut icon"
        href="/favicon.ico"
    >
</head>
<body>

    <h1>My Website</h1>

</body>
</html>
```

در این مثال چند نسخه از Favicon معرفی شده است.

**نکته:** مرورگرها ممکن است بر اساس پشتیبانی و نیاز خود، یکی از منابع معرفی‌شده را انتخاب کنند. معرفی چند فایل به معنی نمایش هم‌زمان تمام آن‌ها نیست.

## **7. ساختار فایل‌ها و محل قرارگیری Favicon**

برای مدیریت بهتر فایل‌های پروژه، بهتر است Faviconها در مسیر مشخصی قرار بگیرند.

### **7.1. قرار دادن Favicon در Root Directory**

می‌توان فایل Favicon را مستقیماً در ریشه پروژه قرار داد.

```
my-website/
│
├── index.html
├── favicon.ico
└── about.html
```

در این حالت:

```
<link rel="icon" href="/favicon.ico">
```

### **7.2. قرار دادن Favicon در پوشه images**

روش دیگر، ایجاد پوشه‌ای برای تصاویر است.

```
my-website/
│
├── index.html
│
└── images/
    └── favicon.ico
```

در این حالت:

```
<link
    rel="icon"
    type="image/x-icon"
    href="/images/favicon.ico"
>
```

### **7.3. ساختار پیشنهادی برای پروژه‌های واقعی**

در پروژه‌های بزرگ‌تر می‌توان فایل‌های مختلف آیکون را در پوشه‌ای مستقل قرار داد.

```
my-website/
│
├── index.html
│
├── pages/
│   └── about.html
│
├── assets/
│   ├── images/
│   │   └── logo.png
│   │
│   └── icons/
│       ├── favicon.ico
│       ├── favicon.svg
│       ├── favicon-16x16.png
│       ├── favicon-32x32.png
│       └── apple-touch-icon.png
│
└── site.webmanifest
```

در HTML:

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/assets/icons/favicon.svg"
>

<link
    rel="icon"
    type="image/png"
    sizes="32x32"
    href="/assets/icons/favicon-32x32.png"
>

<link
    rel="icon"
    type="image/png"
    sizes="16x16"
    href="/assets/icons/favicon-16x16.png"
>

<link
    rel="shortcut icon"
    href="/assets/icons/favicon.ico"
>
```

**نکته:** استفاده از مسیرهایی مانند `/assets/icons/...` به این معنی است که مسیر از ریشه وب‌سایت محاسبه می‌شود. در پروژه‌هایی که داخل یک Subdirectory منتشر می‌شوند، باید مسیرها را متناسب با محل انتشار تنظیم کنید.

## **8. مباحث تکمیلی و کاربردی**

### **8.1. ویژگی sizes**

ویژگی `sizes` در عنصر `<link>` می‌تواند اندازه آیکون معرفی‌شده را مشخص کند.

مثال:

```
<link
    rel="icon"
    type="image/png"
    sizes="32x32"
    href="/favicon-32x32.png"
>
```

در این مثال، اندازه تصویر معرفی‌شده `32 × 32` پیکسل است.

مثال دیگر:

```
<link
    rel="icon"
    type="image/png"
    sizes="16x16"
    href="/favicon-16x16.png"
>
```

**نکته:** مقدار `sizes` درباره ابعاد فایل آیکون است، نه اندازه‌ای که الزاماً در Tab مرورگر نمایش داده می‌شود.

### **8.2. تفاوت rel="icon" و rel="shortcut icon"**

دو مقدار زیر را ممکن است در پروژه‌های مختلف مشاهده کنید:

```
<link rel="icon" href="/favicon.ico">
```

```
<link rel="shortcut icon" href="/favicon.ico">
```

تفاوت:

- `rel="icon"` روش استاندارد و رایج برای معرفی Favicon است.
    
- `rel="shortcut icon"` یک روش قدیمی‌تر است که برای سازگاری با برخی مرورگرهای قدیمی استفاده می‌شد.
    

برای پروژه‌های جدید معمولاً استفاده از `rel="icon"` کافی است.

### **8.3. Apple Touch Icon**

در دستگاه‌های Apple ممکن است کاربران وب‌سایت را به صفحه اصلی دستگاه اضافه کنند.

برای معرفی آیکون مخصوص این محیط‌ها می‌توان از `apple-touch-icon` استفاده کرد.

```
<link
    rel="apple-touch-icon"
    sizes="180x180"
    href="/apple-touch-icon.png"
>
```

ویژگی‌ها:

- معمولاً از فرمت PNG استفاده می‌شود.
    
- اندازه رایج آن `180 × 180` پیکسل است.
    
- برای نمایش آیکون وب‌سایت در محیط‌های Apple کاربرد دارد.
    

**توجه:** این آیکون با Favicon معمولی تفاوت دارد و برای کاربرد متفاوتی معرفی می‌شود.

### **8.4. Web App Manifest**

در وب‌سایت‌هایی که قابلیت نصب به‌عنوان Web App دارند، می‌توان از فایل Web App Manifest استفاده کرد.

این فایل اطلاعاتی درباره وب‌اپلیکیشن، مانند نام، رنگ‌ها و آیکون‌های آن، در اختیار مرورگر قرار می‌دهد.

نمونه فایل `site.webmanifest`:

```
{
    "name": "My Website",
    "short_name": "MySite",
    "start_url": "/",
    "display": "standalone",
    "background_color": "#ffffff",
    "theme_color": "#2563eb",
    "icons": [
        {
            "src": "/icons/icon-192.png",
            "sizes": "192x192",
            "type": "image/png"
        },
        {
            "src": "/icons/icon-512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}
```

برای معرفی این فایل در HTML:

```
<link
    rel="manifest"
    href="/site.webmanifest"
>
```

توضیح ویژگی‌ها:

|Property|توضیح|
|---|---|
|`name`|نام کامل وب‌اپلیکیشن|
|`short_name`|نام کوتاه وب‌اپلیکیشن|
|`start_url`|آدرس شروع برنامه|
|`display`|نحوه نمایش برنامه|
|`background_color`|رنگ پس‌زمینه|
|`theme_color`|رنگ قالب|
|`icons`|مجموعه آیکون‌های برنامه|
|`src`|مسیر فایل آیکون|
|`sizes`|اندازه آیکون|
|`type`|نوع فایل آیکون|

**نکته:** فایل Manifest جایگزین Favicon نیست. این دو کاربردهای مرتبط اما متفاوتی دارند.

### **8.5. Favicon در حالت Dark Mode**

در فایل‌های SVG می‌توان از CSS و Media Query برای تغییر ظاهر آیکون بر اساس حالت رنگی سیستم استفاده کرد.

برای مثال:

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/favicon.svg"
>
```

محتوای فایل `favicon.svg`:

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
    <circle cx="50" cy="50" r="45" fill="black"/>

    <style>
        @media (prefers-color-scheme: dark) {
            circle {
                fill: white;
            }
        }
    </style>
</svg>
```

در این مثال:

- در حالت روشن، دایره سیاه است.
    
- در حالت تاریک، دایره سفید می‌شود.
    

این قابلیت به پشتیبانی مرورگر از SVG و Media Query داخل آن وابسته است.

### **8.6. Favicon و Cache مرورگر**

گاهی پس از تغییر فایل Favicon، آیکون جدید بلافاصله نمایش داده نمی‌شود.

یکی از دلایل رایج این مسئله Cache مرورگر است.

مرورگر ممکن است نسخه قبلی Favicon را ذخیره کرده باشد.

راهکارهای احتمالی:

- بارگذاری مجدد صفحه با Hard Refresh.
    
- پاک کردن Cache مرورگر.
    
- تغییر نام فایل Favicon.
    
- بررسی آدرس فایل در مرورگر.
    

روش دیگر استفاده از Query Parameter برای تغییر URL فایل است:

```
<link
    rel="icon"
    href="/favicon.ico?v=2"
>
```

در این مثال مرورگر با یک URL متفاوت روبه‌رو می‌شود و ممکن است فایل جدید را دریافت کند.

### **8.7. تفاوت Favicon و Logo**

این دو مفهوم با یکدیگر مرتبط هستند، اما یکسان نیستند.

|ویژگی|Favicon|Logo|
|---|---|---|
|هدف|شناسایی کوچک وب‌سایت|معرفی هویت برند|
|اندازه|بسیار کوچک|معمولاً بزرگ‌تر|
|محل نمایش|Tab و Bookmark و محیط‌های مشابه|Header و Footer و بخش‌های مختلف سایت|
|جزئیات|ساده و محدود|می‌تواند جزئیات بیشتری داشته باشد|
|فرمت رایج|ICO، PNG، SVG|SVG، PNG، WebP|

ممکن است Favicon نسخه ساده‌شده لوگوی اصلی وب‌سایت باشد.

### **8.8. انتخاب اندازه مناسب Favicon**

برای یک پروژه واقعی بهتر است چند اندازه مناسب از آیکون آماده داشته باشید.

|اندازه|کاربرد متداول|
|---|---|
|16 × 16|نمایش کوچک در مرورگر|
|32 × 32|نمایش Favicon در اندازه بزرگ‌تر|
|48 × 48|برخی محیط‌های مرورگر و سیستم|
|180 × 180|Apple Touch Icon|
|192 × 192|آیکون Web App|
|512 × 512|آیکون بزرگ Web App|

این اندازه‌ها کاربردهای رایجی هستند و الزاماً همه مرورگرها به تمام آن‌ها نیاز ندارند.

### **8.9. بررسی و عیب‌یابی Favicon**

اگر Favicon نمایش داده نمی‌شود، موارد زیر را بررسی کنید:

**1. مسیر فایل**

```
<link rel="icon" href="/favicon.ico">
```

مطمئن شوید فایل واقعاً در مسیر مورد نظر وجود دارد.

**2. نام فایل**

نام فایل باید دقیقاً با نام معرفی‌شده در `href` مطابقت داشته باشد.

**3. فرمت فایل**

نوع فایل و MIME Type باید با یکدیگر هماهنگ باشند.

**4. محل قرارگیری link**

عنصر `<link>` باید داخل `<head>` قرار بگیرد.

**5. Cache مرورگر**

ممکن است مرورگر نسخه قبلی آیکون را نمایش دهد.

**6. بررسی درخواست شبکه**

در ابزار Developer Tools مرورگر، بخش Network را بررسی کنید تا مشخص شود فایل آیکون با موفقیت بارگذاری شده است یا خیر.

**7. بررسی Console**

خطاهای احتمالی مربوط به فایل یا مسیر آن را در Console بررسی کنید.

## **9. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: قرار دادن link در body**

کد نامناسب:

```
<body>
    <link rel="icon" href="favicon.ico">
</body>
```

کد صحیح:

```
<head>
    <link rel="icon" href="favicon.ico">
</head>
```

### **اشتباه 2: اشتباه در مسیر فایل**

```
<link rel="icon" href="/images/favicon.ico">
```

اگر فایل در پوشه `icons` قرار داشته باشد، این مسیر اشتباه است.

### **اشتباه 3: استفاده از MIME Type نادرست**

کد نامناسب:

```
<link
    rel="icon"
    type="image/png"
    href="favicon.ico"
>
```

کد صحیح:

```
<link
    rel="icon"
    type="image/x-icon"
    href="favicon.ico"
>
```

### **اشتباه 4: طراحی بیش از حد پیچیده**

Favicon در ابعاد کوچک نمایش داده می‌شود. بنابراین نوشته‌های طولانی، جزئیات زیاد و رنگ‌های نزدیک به هم ممکن است باعث کاهش خوانایی شوند.

### **اشتباه 5: فراموش کردن فرمت جایگزین**

اگر فقط یک فرمت معرفی کنید، ممکن است در برخی محیط‌های خاص با محدودیت پشتیبانی مواجه شوید. بهتر است بر اساس نیاز پروژه، منابع مناسب و جایگزین در نظر بگیرید.

### **اشتباه 6: تصور اینکه Manifest همان Favicon است**

فایل Manifest اطلاعات وب‌اپلیکیشن را نگهداری می‌کند و جایگزین معرفی Favicon با `rel="icon"` نیست.

### **اشتباه 7: استفاده از اندازه اشتباه در sizes**

اگر فایل واقعی `32 × 32` باشد، نباید آن را به‌عنوان فایل `16 × 16` معرفی کنید.

## **10. نکات کلیدی (Key Notes)**

- Favicon آیکون کوچک شناسایی یک وب‌سایت است.
    
- Favicon معمولاً در کنار عنوان صفحه در Tab مرورگر نمایش داده می‌شود.
    
- برای معرفی Favicon از عنصر `<link>` استفاده می‌کنیم.
    
- عنصر `<link>` باید داخل `<head>` قرار بگیرد.
    
- مقدار استاندارد و رایج `rel` برای Favicon برابر `icon` است.
    
- ویژگی `href` مسیر فایل را مشخص می‌کند.
    
- ویژگی `type` نوع MIME فایل را معرفی می‌کند.
    
- فرمت‌های ICO، PNG و SVG از انتخاب‌های رایج هستند.
    
- ویژگی `sizes` اندازه آیکون را معرفی می‌کند.
    
- برای محیط‌های Apple می‌توان از `apple-touch-icon` استفاده کرد.
    
- برای وب‌اپلیکیشن‌های قابل نصب می‌توان از Web App Manifest استفاده کرد.
    
- Favicon و Logo دو مفهوم متفاوت هستند.
    
- برای طراحی Favicon باید سادگی و کنتراست را در نظر گرفت.
    
- Cache مرورگر ممکن است مانع مشاهده فوری Favicon جدید شود.
    

## **11. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Favicon|آیکون وب‌سایت|
|Favorite Icon|آیکون مورد علاقه|
|Browser Tab|زبانه مرورگر|
|Page Title|عنوان صفحه|
|Bookmark|نشانک یا صفحه ذخیره‌شده|
|Icon|آیکون|
|Logo|لوگو|
|Root Directory|پوشه ریشه|
|MIME Type|نوع رسانه اینترنتی|
|ICO|فرمت فایل آیکون|
|PNG|فرمت تصویر با پشتیبانی از شفافیت|
|SVG|فرمت تصویر برداری|
|Apple Touch Icon|آیکون مخصوص محیط‌های Apple|
|Web App Manifest|فایل معرفی مشخصات وب‌اپلیکیشن|
|Cache|حافظه نهان|
|Hard Refresh|بارگذاری مجدد بدون استفاده از Cache معمول|
|Relative Path|مسیر نسبی|
|Absolute Path|مسیر مطلق|
|Developer Tools|ابزارهای توسعه‌دهنده مرورگر|
|Network Panel|بخش بررسی درخواست‌های شبکه|
|Dark Mode|حالت تاریک|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1: Favicon ساده**

یک صفحه HTML بسازید و یک فایل `favicon.ico` به آن متصل کنید.

### **تمرین 2: استفاده از PNG**

یک Favicon با فرمت PNG به صفحه اضافه کنید و MIME Type صحیح آن را مشخص کنید.

### **تمرین 3: استفاده از SVG**

یک فایل SVG را به‌عنوان Favicon معرفی کنید.

### **تمرین 4: چند Favicon**

برای یک وب‌سایت منابع زیر را معرفی کنید:

- `favicon.svg`
    
- `favicon-32x32.png`
    
- `favicon-16x16.png`
    
- `favicon.ico`
    

### **تمرین 5: ساختار پوشه‌ها**

ساختار فایل‌های یک وب‌سایت را طراحی کنید که Faviconهای آن داخل پوشه `assets/icons` قرار گرفته باشند.

### **تمرین 6: Apple Touch Icon**

یک آیکون مخصوص دستگاه‌های Apple با اندازه `180 × 180` تعریف کنید.

### **تمرین 7: Web App Manifest**

یک فایل `site.webmanifest` بسازید که شامل نام وب‌سایت، نام کوتاه، رنگ قالب و دو آیکون با اندازه‌های `192 × 192` و `512 × 512` باشد.

### **تمرین 8: Dark Mode**

یک فایل SVG طراحی کنید که با استفاده از `prefers-color-scheme` رنگ آیکون را در حالت روشن و تاریک تغییر دهد.

### **تمرین 9: رفع اشکال**

کد زیر را اصلاح کنید:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <h1>Welcome</h1>

    <link
        rel="icon"
        type="image/png"
        href="favicon.ico"
    >

</body>
</html>
```

### **تمرین 10: پروژه کامل**

برای یک وب‌سایت فرضی، مجموعه‌ای از Faviconها را با فرمت‌های مختلف طراحی و به صفحه HTML متصل کنید.

## **13. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>

    <link
        rel="icon"
        type="image/x-icon"
        href="favicon.ico"
    >
</head>
<body>

    <h1>Welcome</h1>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<link
    rel="icon"
    type="image/png"
    href="/favicon.png"
>
```

### **پاسخ تمرین 3**

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/favicon.svg"
>
```

### **پاسخ تمرین 4**

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/favicon.svg"
>

<link
    rel="icon"
    type="image/png"
    sizes="32x32"
    href="/favicon-32x32.png"
>

<link
    rel="icon"
    type="image/png"
    sizes="16x16"
    href="/favicon-16x16.png"
>

<link
    rel="shortcut icon"
    href="/favicon.ico"
>
```

### **پاسخ تمرین 5**

```
my-website/
│
├── index.html
│
└── assets/
    └── icons/
        ├── favicon.ico
        ├── favicon.svg
        ├── favicon-16x16.png
        └── favicon-32x32.png
```

اتصال در HTML:

```
<link
    rel="icon"
    type="image/svg+xml"
    href="/assets/icons/favicon.svg"
>
```

### **پاسخ تمرین 6**

```
<link
    rel="apple-touch-icon"
    sizes="180x180"
    href="/apple-touch-icon.png"
>
```

### **پاسخ تمرین 7**

فایل `site.webmanifest`:

```
{
    "name": "My Website",
    "short_name": "MySite",
    "start_url": "/",
    "display": "standalone",
    "theme_color": "#2563eb",
    "background_color": "#ffffff",
    "icons": [
        {
            "src": "/icons/icon-192.png",
            "sizes": "192x192",
            "type": "image/png"
        },
        {
            "src": "/icons/icon-512.png",
            "sizes": "512x512",
            "type": "image/png"
        }
    ]
}
```

اتصال در HTML:

```
<link rel="manifest" href="/site.webmanifest">
```

### **پاسخ تمرین 8**

فایل `favicon.svg`:

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">

    <circle
        cx="50"
        cy="50"
        r="45"
        fill="black"
    />

    <style>
        @media (prefers-color-scheme: dark) {
            circle {
                fill: white;
            }
        }
    </style>

</svg>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/x-icon"
        href="favicon.ico"
    >
</head>
<body>

    <h1>Welcome</h1>

</body>
</html>
```

اصلاحات:

- عنصر `<link>` به بخش `<head>` منتقل شد.
    
- MIME Type با فرمت ICO هماهنگ شد.
    
- ویژگی `lang` و Charset به سند اضافه شدند.
    

### **پاسخ تمرین 10**

ساختار پیشنهادی:

```
my-website/
│
├── index.html
│
├── site.webmanifest
│
└── assets/
    └── icons/
        ├── favicon.ico
        ├── favicon.svg
        ├── favicon-16x16.png
        ├── favicon-32x32.png
        └── apple-touch-icon.png
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>My Website</title>

    <link
        rel="icon"
        type="image/svg+xml"
        href="/assets/icons/favicon.svg"
    >

    <link
        rel="icon"
        type="image/png"
        sizes="32x32"
        href="/assets/icons/favicon-32x32.png"
    >

    <link
        rel="icon"
        type="image/png"
        sizes="16x16"
        href="/assets/icons/favicon-16x16.png"
    >

    <link
        rel="shortcut icon"
        href="/assets/icons/favicon.ico"
    >

    <link
        rel="apple-touch-icon"
        sizes="180x180"
        href="/assets/icons/apple-touch-icon.png"
    >

    <link
        rel="manifest"
        href="/site.webmanifest"
    >
</head>
<body>

    <h1>My Website</h1>

    <p>Welcome to my website.</p>

</body>
</html>
```

## **14. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. Favicon چیست و چه کاربردی دارد؟
    
2. عبارت Favicon مخفف چیست؟
    
3. Favicon معمولاً در کدام قسمت مرورگر نمایش داده می‌شود؟
    
4. چگونه می‌توان Favicon را به یک صفحه HTML اضافه کرد؟
    
5. عنصر `<link>` چه وظیفه‌ای دارد؟
    
6. چرا عنصر `<link>` را داخل `<head>` قرار می‌دهیم؟
    
7. ویژگی `rel="icon"` چه معنایی دارد؟
    
8. ویژگی `href` چه کاربردی دارد؟
    
9. ویژگی `type` چه اطلاعاتی را مشخص می‌کند؟
    
10. چه تفاوتی بین فرمت ICO و PNG وجود دارد؟
    
11. چرا SVG برای Favicon مناسب است؟
    
12. آیا استفاده از ویژگی `type` همیشه ضروری است؟
    
13. ویژگی `sizes` چه کاربردی دارد؟
    
14. تفاوت `rel="icon"` و `rel="shortcut icon"` چیست؟
    
15. Apple Touch Icon چیست؟
    
16. Web App Manifest چیست؟
    
17. چه تفاوتی بین Favicon و Logo وجود دارد؟
    
18. چرا طراحی Favicon باید ساده باشد؟
    
19. چرا ممکن است پس از تغییر Favicon، نسخه قبلی همچنان نمایش داده شود؟
    
20. چگونه می‌توان مشکل Cache مربوط به Favicon را برطرف کرد؟
    
21. تفاوت مسیر نسبی و مسیر مطلق در معرفی Favicon چیست؟
    
22. آیا Favicon و Web App Manifest جایگزین یکدیگر هستند؟
    
23. چه اندازه‌هایی برای Favicon و آیکون‌های وب‌اپلیکیشن رایج هستند؟
    
24. چگونه می‌توان Favicon را در حالت Dark Mode تغییر داد؟
    
25. اگر Favicon نمایش داده نشود، چه مواردی را باید بررسی کنیم؟
    

## **15. خلاصه فصل (Summary)**

در این فصل با مفهوم Favicon و روش اضافه کردن آن به صفحات HTML آشنا شدیم.

مهم‌ترین مفاهیم:

|مفهوم|کاربرد|
|---|---|
|Favicon|آیکون شناسایی وب‌سایت|
|`<link>`|معرفی منابع خارجی به سند|
|`rel="icon"`|مشخص کردن Favicon|
|`href`|تعیین مسیر فایل|
|`type`|مشخص کردن MIME Type|
|`sizes`|معرفی ابعاد آیکون|
|`apple-touch-icon`|معرفی آیکون مخصوص محیط‌های Apple|
|Web App Manifest|معرفی مشخصات وب‌اپلیکیشن|
|Cache|ذخیره نسخه‌های قبلی منابع|

**نتیجه:** Favicon یکی از اجزای کوچک اما مهم هویت بصری وب‌سایت است. با استفاده از عنصر `<link>` می‌توان فایل‌های مختلف Favicon را به صفحه HTML معرفی کرد و با استفاده از فرمت‌ها و اندازه‌های مناسب، سازگاری و تجربه کاربری بهتری ایجاد کرد.

---