# `<meta>`

## **1. معرفی و توضیحات**

تگ `<meta>` برای تعریف Metadata (اطلاعات متا) درباره یک سند HTML استفاده می‌شود.

اطلاعات متا، داده‌هایی هستند که درباره خود صفحه وب توضیح می‌دهند و معمولاً به‌صورت مستقیم در محتوای قابل مشاهده صفحه نمایش داده نمی‌شوند.

این اطلاعات می‌توانند توسط مرورگرها، موتورهای جستجو، شبکه‌های اجتماعی و سایر ابزارهای وب مورد استفاده قرار بگیرند.

تگ `<meta>` معمولاً داخل تگ `<head>` قرار می‌گیرد.

برخی از کاربردهای مهم آن عبارت‌اند از:

- تعیین نوع کدگذاری کاراکترها (Character Encoding).
    
- تنظیم نحوه نمایش صفحه در دستگاه‌های مختلف.
    
- تعریف توضیحات صفحه برای موتورهای جستجو.
    
- مشخص کردن نویسنده سند.
    
- تعیین نحوه رفتار مرورگر هنگام بارگذاری یا به‌روزرسانی صفحه.
    
- مدیریت اطلاعات مربوط به نمایش محتوا در برخی شبکه‌های اجتماعی.
    

مثال:

```
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta name="description" content="Learn HTML from beginner to advanced.">

    <meta name="author" content="John Doe">

    <title>HTML Tutorial</title>

</head>

<body>

    <h1>Welcome to HTML</h1>

</body>

</html>
```

در این مثال:

- `charset`: نوع کدگذاری کاراکترها را مشخص می‌کند.
    
- `viewport`: نحوه نمایش صفحه در دستگاه‌های مختلف را تنظیم می‌کند.
    
- `description`: توضیح مختصری درباره محتوای صفحه ارائه می‌دهد.
    
- `author`: نام نویسنده سند را مشخص می‌کند.
    

**نکته:** تگ `<meta>` یک تگ خالی (Void Element) است؛ یعنی تگ بسته‌شونده ندارد و محتوایی داخل آن قرار نمی‌گیرد.

## **2. نحوه استفاده (Syntax)**

تگ `<meta>` با استفاده از ویژگی‌های مختلف اطلاعات موردنظر را تعریف می‌کند.

ساختار کلی:

```
<meta name="value" content="information">
```

یا:

```
<meta charset="UTF-8">
```

یا:

```
<meta http-equiv="refresh" content="30">
```

ویژگی‌های مهم این تگ عبارت‌اند از:

- `name`: نوع اطلاعات متا را مشخص می‌کند.
    
- `content`: مقدار یا محتوای اطلاعات متا را تعیین می‌کند.
    
- `charset`: نوع کدگذاری کاراکترها را مشخص می‌کند.
    
- `http-equiv`: اطلاعاتی مشابه برخی سربرگ‌های HTTP را تعریف می‌کند.
    

بسته به نوع اطلاعات، ممکن است از ترکیب متفاوتی از این ویژگی‌ها استفاده شود.

## **3. ویژگی‌های تگ** `<meta>` **(Attributes)**

### **3.1. ویژگی** `charset`

ویژگی `charset` برای تعیین Character Encoding یا نوع کدگذاری کاراکترهای سند HTML استفاده می‌شود.

این ویژگی مشخص می‌کند مرورگر چگونه حروف، اعداد و نمادهای موجود در سند را تفسیر کند.

رایج‌ترین و استانداردترین مقدار آن `UTF-8` است.

مثال:

```
<head>

    <meta charset="UTF-8">

</head>
```

`UTF-8` یک استاندارد کدگذاری کاراکتر است که تقریباً تمام زبان‌های رایج دنیا، از جمله فارسی، انگلیسی و عربی را پشتیبانی می‌کند.

مثال برای نمایش صحیح متن فارسی:

```
<!DOCTYPE html>

<html lang="fa" dir="rtl">

<head>

    <meta charset="UTF-8">

    <title>آموزش HTML</title>

</head>

<body>

    <h1>سلام به دنیای HTML</h1>

    <p>این یک متن فارسی است.</p>

</body>

</html>
```

**نکات مهم:**

- بهتر است `charset` در ابتدای بخش `<head>` قرار بگیرد.
    
- برای صفحات HTML مدرن معمولاً از `UTF-8` استفاده می‌شود.
    
- استفاده صحیح از این ویژگی از نمایش نادرست کاراکترها جلوگیری می‌کند.
    
- مقدار `charset` باید با کدگذاری واقعی فایل HTML مطابقت داشته باشد.
    

### **3.2. ویژگی** `name`

ویژگی `name` برای مشخص کردن نوع اطلاعات متا استفاده می‌شود.

این ویژگی به مرورگر و سایر ابزارها می‌گوید اطلاعاتی که در ویژگی `content` قرار گرفته‌اند، چه مفهومی دارند.

مثال:

```
<meta name="description" content="HTML Learning Website">
```

در این مثال:

- `name="description"` نوع اطلاعات را توضیحات صفحه مشخص می‌کند.
    
- `content="HTML Learning Website"` مقدار توضیحات را تعیین می‌کند.
    

مقادیر رایج `name` عبارت‌اند از:

- `description`
    
- `keywords`
    
- `author`
    
- `viewport`
    
- `robots`
    
- `application-name`
    
- `theme-color`
    

هرکدام از این مقادیر کاربرد متفاوتی دارند که در ادامه بررسی می‌شوند.

### **3.3. ویژگی** `content`

ویژگی `content` مقدار اطلاعات متا را مشخص می‌کند.

این ویژگی معمولاً همراه با `name` یا `http-equiv` استفاده می‌شود.

مثال:

```
<meta name="author" content="John Doe">
```

در این مثال، مقدار `John Doe` به‌عنوان نام نویسنده سند ثبت می‌شود.

مثال دیگر:

```
<meta name="description" content="A complete HTML tutorial.">
```

در این مثال، توضیحات صفحه در مقدار `content` قرار گرفته است.

**نکته:** ویژگی `content` به‌تنهایی نوع اطلاعات را مشخص نمی‌کند و مفهوم آن به ویژگی‌هایی مانند `name` یا `http-equiv` وابسته است.

### **3.4. ویژگی** `http-equiv`

ویژگی `http-equiv` برای تعریف برخی اطلاعات متا با مفهومی مشابه سربرگ‌های HTTP استفاده می‌شود.

این ویژگی به مرورگر دستورالعمل‌هایی درباره نحوه پردازش یا رفتار سند ارائه می‌دهد.

ساختار:

```
<meta http-equiv="value" content="information">
```

مقادیر مهم آن عبارت‌اند از:

- `refresh`
    
- `content-security-policy`
    
- `default-style`
    

#### **مقدار** `refresh`

برای تعیین زمان به‌روزرسانی مجدد صفحه یا انتقال کاربر به یک آدرس دیگر استفاده می‌شود.

مثال اول: بارگذاری مجدد صفحه بعد از 30 ثانیه.

```
<meta http-equiv="refresh" content="30">
```

مثال دوم: انتقال کاربر به صفحه دیگری بعد از 5 ثانیه.

```
<meta http-equiv="refresh" content="5; url=https://example.com">
```

در مثال دوم:

- `5` زمان انتظار بر حسب ثانیه است.
    
- `url` آدرس مقصد را مشخص می‌کند.
    

**نکته:** استفاده از Refresh برای انتقال خودکار کاربر معمولاً توصیه نمی‌شود؛ زیرا ممکن است تجربه کاربری و دسترسی‌پذیری صفحه را تحت تأثیر قرار دهد.

#### **مقدار** `content-security-policy`

برای تعریف سیاست امنیتی محتوا (Content Security Policy یا CSP) استفاده می‌شود.

CSP به کنترل منابعی که مرورگر اجازه بارگذاری یا اجرای آن‌ها را دارد کمک می‌کند.

مثال:

```
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self';">
```

در این مثال، سیاست پیش‌فرض مشخص می‌کند منابع فقط از مبدأ خود صفحه بارگذاری شوند.

**نکته:** برای تنظیمات امنیتی مهم، استفاده از سربرگ HTTP مربوط به CSP معمولاً انعطاف‌پذیرتر و مناسب‌تر از تعریف آن با `<meta>` است. همچنین برخی قابلیت‌های CSP از طریق `<meta>` قابل تنظیم نیستند.

#### **مقدار** `default-style`

برای مشخص کردن نام مجموعه استایل پیش‌فرض سند استفاده می‌شود.

مثال:

```
<head>

    <meta http-equiv="default-style" content="main-style">

    <link rel="stylesheet"
          href="style.css"
          title="main-style">

</head>
```

در این مثال، استایل دارای عنوان `main-style` به‌عنوان مجموعه استایل پیش‌فرض معرفی می‌شود.

### **3.5. ویژگی** `media`

ویژگی `media` مشخص می‌کند یک اطلاعات متا برای چه نوع رسانه یا شرایطی در نظر گرفته شده است.

این ویژگی معمولاً همراه با `name` استفاده می‌شود.

مثال:

```
<meta name="theme-color"
      content="#ffffff"
      media="(prefers-color-scheme: light)">
```

در این مثال، رنگ نوار رابط مرورگر برای حالت روشن مشخص شده است.

مثال برای حالت تاریک:

```
<meta name="theme-color"
      content="#222222"
      media="(prefers-color-scheme: dark)">
```

این ویژگی در مرورگرهای پشتیبانی‌کننده می‌تواند برای هماهنگ کردن رنگ رابط مرورگر با تم صفحه استفاده شود.

## **4. کاربردهای مهم تگ** `<meta>`

### **4.1. تعیین Character Encoding**

یکی از مهم‌ترین کاربردهای `<meta>` مشخص کردن نوع کدگذاری کاراکترهای صفحه است.

```
<meta charset="UTF-8">
```

بدون کدگذاری صحیح، ممکن است برخی کاراکترها به‌درستی نمایش داده نشوند.

برای مثال، حروف فارسی ممکن است به شکل نامفهوم ظاهر شوند.

### **4.2. تنظیم Viewport**

ویژگی Viewport برای کنترل نحوه نمایش صفحه در دستگاه‌های مختلف، به‌خصوص موبایل و تبلت، استفاده می‌شود.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

توضیح مقادیر:

- `width=device-width`: عرض Viewport را برابر عرض صفحه دستگاه قرار می‌دهد.
    
- `initial-scale=1.0`: مقدار بزرگ‌نمایی اولیه صفحه را روی 1 قرار می‌دهد.
    

بدون این تنظیم، ممکن است صفحات وب در دستگاه‌های موبایل با اندازه و مقیاس نامناسب نمایش داده شوند.

**نکته:** این ویژگی به‌تنهایی صفحه را Responsive نمی‌کند؛ برای طراحی واکنش‌گرا باید از CSS، Media Queries و سایر تکنیک‌های طراحی Responsive نیز استفاده شود.

### **4.3. تعریف Description**

برای معرفی خلاصه محتوای صفحه به موتورهای جستجو استفاده می‌شود.

```
<meta name="description"
      content="Learn HTML, CSS and JavaScript with practical examples.">
```

این توضیحات ممکن است در نتایج موتورهای جستجو به‌عنوان متن معرفی صفحه نمایش داده شوند.

نکات مهم:

- توضیحات باید با محتوای واقعی صفحه مرتبط باشند.
    
- بهتر است برای هر صفحه توضیحات اختصاصی نوشته شود.
    
- متن باید واضح و قابل فهم باشد.
    
- موتورهای جستجو ممکن است به‌جای این متن، بخشی از محتوای صفحه را نمایش دهند.
    

### **4.4. تعریف Keywords**

برای معرفی کلمات کلیدی مرتبط با محتوای صفحه استفاده می‌شد.

مثال:

```
<meta name="keywords"
      content="HTML, CSS, JavaScript, Web Development">
```

در این مثال، کلمات کلیدی صفحه مشخص شده‌اند.

**نکته مهم:** امروزه موتور جستجوی Google از `meta keywords` برای رتبه‌بندی صفحات استفاده نمی‌کند. بنابراین استفاده از این ویژگی تأثیر مستقیمی بر رتبه صفحه در Google ندارد.

### **4.5. تعریف Author**

برای مشخص کردن نویسنده سند استفاده می‌شود.

```
<meta name="author" content="John Doe">
```

در این مثال، نویسنده صفحه `John Doe` است.

### **4.6. تعریف Robots**

برای ارائه دستورالعمل‌هایی به موتورهای جستجو درباره نحوه بررسی و نمایش صفحه استفاده می‌شود.

مثال:

```
<meta name="robots" content="index, follow">
```

مقادیر مهم:

- `index`: اجازه می‌دهد صفحه برای ایندکس شدن بررسی شود.
    
- `noindex`: درخواست می‌کند صفحه در نتایج جستجو ایندکس نشود.
    
- `follow`: اجازه دنبال کردن لینک‌های صفحه را می‌دهد.
    
- `nofollow`: درخواست می‌کند لینک‌های صفحه دنبال نشوند.
    

مثال دیگر:

```
<meta name="robots" content="noindex, nofollow">
```

در این مثال، دستورالعمل‌های مربوط به ایندکس نکردن صفحه و دنبال نکردن لینک‌های آن مشخص شده‌اند.

**نکته:** این دستورات تضمین امنیت یا محرمانه ماندن صفحه نیستند. برای محافظت از محتوای خصوصی باید از روش‌های احراز هویت و کنترل دسترسی سمت سرور استفاده کرد.

### **4.7. تعریف Theme Color**

برای تعیین رنگ پیشنهادی رابط مرورگر در دستگاه‌ها و مرورگرهای پشتیبانی‌کننده استفاده می‌شود.

```
<meta name="theme-color" content="#3498db">
```

در این مثال، رنگ آبی برای بخش‌هایی از رابط مرورگر که از این قابلیت پشتیبانی می‌کنند پیشنهاد شده است.

می‌توان رنگ را بر اساس حالت روشن و تاریک نیز مشخص کرد:

```
<meta name="theme-color"
      content="#ffffff"
      media="(prefers-color-scheme: light)">

<meta name="theme-color"
      content="#222222"
      media="(prefers-color-scheme: dark)">
```

### **4.8. تعریف Application Name**

برای مشخص کردن نام برنامه یا وب‌اپلیکیشن استفاده می‌شود.

```
<meta name="application-name" content="My Web App">
```

این ویژگی بیشتر برای معرفی نام یک برنامه وب کاربرد دارد و نحوه استفاده از آن به مرورگر یا پلتفرم وابسته است.

## **5. استفاده از Meta برای شبکه‌های اجتماعی**

برخی اطلاعات متا برای کنترل نحوه نمایش لینک صفحات در شبکه‌های اجتماعی و پیام‌رسان‌ها استفاده می‌شوند.

یکی از استانداردهای رایج در این زمینه Open Graph است.

### **5.1. Open Graph**

Open Graph مجموعه‌ای از Metadata است که برای معرفی محتوای صفحه هنگام اشتراک‌گذاری لینک استفاده می‌شود.

مثال:

```
<head>

    <meta property="og:title"
          content="HTML Tutorial">

    <meta property="og:description"
          content="Learn HTML from beginner to advanced.">

    <meta property="og:image"
          content="https://example.com/images/preview.jpg">

    <meta property="og:url"
          content="https://example.com/html">

    <meta property="og:type"
          content="website">

</head>
```

توضیح ویژگی‌ها:

- `og:title`: عنوان صفحه هنگام اشتراک‌گذاری.
    
- `og:description`: توضیحات صفحه.
    
- `og:image`: تصویر پیش‌نمایش صفحه.
    
- `og:url`: آدرس اصلی صفحه.
    
- `og:type`: نوع محتوای صفحه.
    

این اطلاعات به سرویس‌های پشتیبانی‌کننده کمک می‌کنند پیش‌نمایش مناسب‌تری از لینک ایجاد کنند.

### **5.2. Twitter Card**

برای کنترل نحوه نمایش لینک در پلتفرم X و سرویس‌های پشتیبانی‌کننده از Twitter Card Metadata استفاده می‌شود.

مثال:

```
<head>

    <meta name="twitter:card"
          content="summary_large_image">

    <meta name="twitter:title"
          content="HTML Tutorial">

    <meta name="twitter:description"
          content="Learn HTML step by step.">

    <meta name="twitter:image"
          content="https://example.com/images/preview.jpg">

</head>
```

توضیح مقادیر:

- `twitter:card`: نوع کارت پیش‌نمایش را مشخص می‌کند.
    
- `twitter:title`: عنوان محتوا.
    
- `twitter:description`: توضیحات محتوا.
    
- `twitter:image`: تصویر پیش‌نمایش.
    

مقدار `summary_large_image` برای نمایش کارت دارای تصویر بزرگ استفاده می‌شود.

## **6. تفاوت ویژگی‌های** `name`**،** `content`**،** `charset` **و** `http-equiv`

این ویژگی‌ها نقش‌های متفاوتی در تگ `<meta>` دارند.

`name`

نوع اطلاعات متا را مشخص می‌کند.

```
<meta name="description" content="HTML Tutorial">
```

`content`

مقدار اطلاعات متا را تعیین می‌کند.

```
<meta name="author" content="John Doe">
```

`charset`

نوع کدگذاری کاراکترهای سند را مشخص می‌کند.

```
<meta charset="UTF-8">
```

`http-equiv`

برای تعریف برخی دستورالعمل‌های مشابه سربرگ‌های HTTP استفاده می‌شود.

```
<meta http-equiv="refresh" content="30">
```

نکته مهم این است که این ویژگی‌ها جایگزین یکدیگر نیستند و هرکدام کاربرد مشخصی دارند.

## **7. تفاوت** `<meta>` **با** `<title>`

هر دو تگ در بخش `<head>` قرار می‌گیرند، اما وظایف متفاوتی دارند.

**تگ** `<title>`

عنوان صفحه را مشخص می‌کند.

```
<title>HTML Tutorial</title>
```

این عنوان معمولاً در Tab مرورگر نمایش داده می‌شود.

**تگ** `<meta>`

اطلاعات تکمیلی درباره سند را تعریف می‌کند.

```
<meta name="description"
      content="Learn HTML with examples.">
```

این اطلاعات معمولاً مستقیماً در محتوای صفحه نمایش داده نمی‌شوند.

## **8. نکات مهم درباره تگ** `<meta>`

- تگ `<meta>` یک عنصر خالی (Void Element) است.
    
- این تگ معمولاً داخل `<head>` قرار می‌گیرد.
    
- برای تعریف Metadata درباره سند HTML استفاده می‌شود.
    
- ویژگی `charset` برای تعیین کدگذاری کاراکترها استفاده می‌شود.
    
- استفاده از `UTF-8` برای صفحات مدرن توصیه می‌شود.
    
- ویژگی `viewport` برای تنظیم نحوه نمایش صفحه در دستگاه‌های مختلف اهمیت دارد.
    
- ویژگی `description` برای ارائه توضیحات صفحه استفاده می‌شود.
    
- ویژگی `keywords` امروزه تأثیر مستقیمی بر رتبه‌بندی Google ندارد.
    
- ویژگی `robots` دستورالعمل‌هایی برای موتورهای جستجو تعریف می‌کند.
    
- از `http-equiv` می‌توان برای برخی دستورالعمل‌های مربوط به مرورگر استفاده کرد.
    
- Open Graph و Twitter Card برای ایجاد پیش‌نمایش مناسب هنگام اشتراک‌گذاری لینک کاربرد دارند.
    
- Metadata به‌تنهایی جایگزین محتوای مناسب، ساختار صحیح HTML و بهینه‌سازی واقعی SEO نمی‌شود.
    

## **9. نمونه کامل استفاده از تگ** `<meta>`

در مثال زیر مجموعه‌ای از Metadataهای رایج برای یک وب‌سایت آموزشی تعریف شده‌اند.

```
<!DOCTYPE html>

<html lang="fa" dir="rtl">

<head>

    <!-- Character Encoding -->
    <meta charset="UTF-8">

    <!-- Responsive Design -->
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <!-- Page Description -->
    <meta name="description"
          content="آموزش HTML از مقدماتی تا پیشرفته همراه با مثال">

    <!-- Author -->
    <meta name="author"
          content="Web Developer">

    <!-- Search Engine Instructions -->
    <meta name="robots"
          content="index, follow">

    <!-- Theme Color -->
    <meta name="theme-color"
          content="#3498db">

    <!-- Open Graph -->
    <meta property="og:title"
          content="آموزش HTML">

    <meta property="og:description"
          content="یادگیری HTML با مثال‌های کاربردی">

    <meta property="og:image"
          content="https://example.com/images/html.jpg">

    <meta property="og:url"
          content="https://example.com/html">

    <meta property="og:type"
          content="website">

    <!-- Twitter Card -->
    <meta name="twitter:card"
          content="summary_large_image">

    <meta name="twitter:title"
          content="آموزش HTML">

    <meta name="twitter:description"
          content="آموزش کامل HTML">

    <meta name="twitter:image"
          content="https://example.com/images/html.jpg">

    <!-- Page Title -->
    <title>آموزش HTML</title>

</head>

<body>

    <h1>به دوره آموزش HTML خوش آمدید</h1>

    <p>
        در این دوره با ساختار و عناصر HTML آشنا می‌شوید.
    </p>

</body>

</html>
```

در این مثال، تگ‌های `<meta>` اطلاعات مختلفی درباره صفحه ارائه می‌کنند تا مرورگرها، موتورهای جستجو و سرویس‌های اشتراک‌گذاری بتوانند اطلاعات مناسب‌تری از سند دریافت کنند.

---