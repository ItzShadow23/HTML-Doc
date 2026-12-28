# **فصل 3: HTML Video Captions**

## **1. مقدمه‌ای بر Video Captions**

یکی از قابلیت‌های مهم HTML5، امکان افزودن متن به ویدئو است. این متن می‌تواند شامل زیرنویس، توضیحات گفتار، صداهای مهم و اطلاعات مرتبط با محتوای ویدئو باشد.

به این قابلیت **Video Captions** گفته می‌شود.

برای مثال، فرض کنید یک ویدئوی آموزشی به زبان انگلیسی داریم و می‌خواهیم متن صحبت‌های گوینده هنگام پخش ویدئو نمایش داده شود. همچنین می‌خواهیم کاربران بتوانند زبان زیرنویس را بین فارسی و انگلیسی تغییر دهند.

HTML این قابلیت را با استفاده از دو ابزار اصلی فراهم می‌کند:

- عنصر `<track>` برای معرفی فایل متنی مرتبط با ویدئو
    
- فرمت WebVTT برای ذخیره متن‌ها و زمان نمایش آن‌ها
    

### **کاربردهای Video Captions**

- کمک به افراد ناشنوا و کم‌شنوا
    
- نمایش متن صحبت‌های گوینده
    
- ترجمه محتوای ویدئو به زبان‌های دیگر
    
- مشاهده ویدئو در محیط‌های بدون صدا مانند کتابخانه
    
- بهبود دسترس‌پذیری (Accessibility)
    
- کمک به درک بهتر محتوای آموزشی
    
- ارائه توضیحات متنی درباره صداها و اتفاقات ویدئو
    

## **2. تفاوت Captions و Subtitles**

یکی از مهم‌ترین مفاهیم این فصل، تفاوت بین Captions و Subtitles است.

این دو مفهوم شبیه یکدیگر هستند، اما کاربرد متفاوتی دارند.

### **2.1. Captions**

Captions متن صحبت‌های گوینده و صداهای مهم موجود در ویدئو را نمایش می‌دهد.

برای مثال، فرض کنید در یک ویدئو شخصی صحبت می‌کند و در پس‌زمینه صدای بسته شدن در شنیده می‌شود.

Captions می‌تواند به این شکل باشد:

```
Hello everyone!

[Door closes]

Welcome to this tutorial.
```

در این مثال:

- صحبت‌های گوینده نمایش داده می‌شوند.
    
- صدای مهم محیط نیز توضیح داده می‌شود.
    

Captions بیشتر برای افرادی مناسب است که نمی‌توانند صدا را بشنوند یا در شنیدن آن مشکل دارند.

### **2.2. Subtitles**

Subtitles معمولاً متن صحبت‌های گوینده را به زبان دیگری ترجمه می‌کند.

برای مثال، اگر ویدئو به زبان انگلیسی باشد، می‌توانیم زیرنویس فارسی نمایش دهیم.

```
Hello everyone!

سلام به همه!
```

در این حالت هدف اصلی کمک به افرادی است که زبان ویدئو را متوجه نمی‌شوند.

### **مقایسه Captions و Subtitles**

|ویژگی|Captions|Subtitles|
|---|---|---|
|نمایش صحبت‌های گوینده|بله|بله|
|نمایش صداهای محیطی|معمولاً بله|معمولاً خیر|
|نمایش توضیحات صوتی|بله|معمولاً خیر|
|ترجمه به زبان دیگر|ممکن است|کاربرد اصلی|
|کمک به افراد ناشنوا|بله|به‌تنهایی کافی نیست|
|کمک به درک زبان خارجی|ممکن است|بله|

**نکته:** در HTML تفاوت این دو نوع متن با مقدار ویژگی `kind` مشخص می‌شود.

## **3. آشنایی با WebVTT**

برای ایجاد Captions و Subtitles در HTML از قالبی به نام WebVTT استفاده می‌کنیم.

WebVTT مخفف عبارت زیر است:

**Web Video Text Tracks**

این قالب یک فایل متنی ساده است که شامل متن‌ها و زمان نمایش آن‌ها در ویدئو می‌شود.

پسوند فایل‌های WebVTT برابر است با:

```
.vtt
```

برای مثال:

```
captions.vtt
```

### **ساختار کلی فایل WebVTT**

یک فایل WebVTT از بخش‌های مختلفی تشکیل می‌شود:

- عنوان `WEBVTT` در ابتدای فایل
    
- زمان شروع نمایش متن
    
- زمان پایان نمایش متن
    
- متن موردنظر
    
- یک خط خالی برای جدا کردن بخش‌ها
    

### **مثال ساده**

فایلی با نام `captions.vtt` ایجاد کنید:

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hello everyone!

00:00:03.000 --> 00:00:06.000
Welcome to this tutorial.

00:00:06.000 --> 00:00:10.000
Today we will learn HTML.
```

### **بررسی ساختار**

```
WEBVTT
```

این عبارت باید در ابتدای فایل قرار بگیرد و مشخص می‌کند فایل از فرمت WebVTT استفاده می‌کند.

```
00:00:00.000 --> 00:00:03.000
```

زمان شروع و پایان نمایش متن را مشخص می‌کند.

```
Hello everyone!
```

متنی است که در بازه زمانی مشخص‌شده نمایش داده می‌شود.

### **فرمت زمان در WebVTT**

ساختار زمان به شکل زیر است:

```
hours:minutes:seconds.milliseconds
```

برای مثال:

```
00:00:05.000
```

یعنی 5 ثانیه از شروع ویدئو.

```
00:01:30.500
```

یعنی 1 دقیقه و 30.5 ثانیه از شروع ویدئو.

### **مثال زمان‌بندی**

|شروع|پایان|متن|
|---|---|---|
|`00:00:00.000`|`00:00:03.000`|Hello|
|`00:00:03.000`|`00:00:06.000`|Welcome|
|`00:00:06.000`|`00:00:10.000`|Learn HTML|

### **قوانین مهم WebVTT**

- فایل باید با عبارت `WEBVTT` شروع شود.
    
- زمان شروع و پایان هر بخش باید مشخص باشد.
    
- زمان شروع باید قبل از زمان پایان باشد.
    
- متن زیر زمان‌بندی نوشته می‌شود.
    
- بین بخش‌های مختلف یک خط خالی قرار می‌گیرد.
    
- بهتر است فایل با Encoding از نوع UTF-8 ذخیره شود تا حروف فارسی و سایر زبان‌ها به‌درستی نمایش داده شوند.
    

## **4. استفاده از عنصر Track**

عنصر `<track>` برای معرفی فایل‌های متنی مرتبط با عناصر رسانه‌ای مانند `<video>` و `<audio>` استفاده می‌شود.

این عنصر به مرورگر اعلام می‌کند که فایل زیرنویس یا توضیحات متنی ویدئو در کجا قرار دارد.

### **Syntax**

```
<track
    src="captions.vtt"
    kind="captions"
    srclang="en"
    label="English">
```

### **مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Captions</title>
</head>
<body>

    <h1>Video With Captions</h1>

    <video width="500" controls>

        <source
            src="movie.mp4"
            type="video/mp4">

        <track
            src="captions.vtt"
            kind="captions"
            srclang="en"
            label="English">

    </video>

</body>
</html>
```

در این مثال:

- عنصر `<video>` ویدئو را نمایش می‌دهد.
    
- عنصر `<source>` فایل ویدئویی را معرفی می‌کند.
    
- عنصر `<track>` فایل زیرنویس را به ویدئو متصل می‌کند.
    
- ویژگی `kind` نوع محتوای متنی را مشخص می‌کند.
    
- ویژگی `srclang` زبان زیرنویس را مشخص می‌کند.
    
- ویژگی `label` نامی را تعیین می‌کند که کاربر در منوی زیرنویس مشاهده می‌کند.
    

**نکته:** عنصر `<track>` باید داخل عنصر `<video>` قرار بگیرد و معمولاً بعد از عناصر `<source>` نوشته می‌شود.

## **5. ویژگی‌های عنصر Track**

عنصر `<track>` دارای ویژگی‌های مختلفی است که نحوه معرفی و نمایش متن را مشخص می‌کنند.

### **5.1. ویژگی src**

ویژگی `src` مسیر فایل WebVTT را مشخص می‌کند.

```
<track src="captions.vtt">
```

در این مثال مرورگر فایل `captions.vtt` را به‌عنوان منبع متن دریافت می‌کند.

می‌توانیم از مسیر نسبی نیز استفاده کنیم:

```
<track src="subtitles/persian.vtt">
```

### **5.2. ویژگی kind**

ویژگی `kind` نوع محتوای متنی را مشخص می‌کند.

مقادیر اصلی آن عبارت‌اند از:

|مقدار|کاربرد|
|---|---|
|`captions`|نمایش صحبت‌ها و صداهای مهم|
|`subtitles`|نمایش متن ترجمه‌شده صحبت‌ها|
|`descriptions`|ارائه توضیحات درباره اتفاقات تصویری|
|`chapters`|مشخص کردن بخش‌های مختلف ویدئو|
|`metadata`|نگهداری اطلاعات متنی اضافی|

در بخش‌های بعدی هرکدام را بررسی می‌کنیم.

### **5.3. ویژگی srclang**

ویژگی `srclang` زبان محتوای متنی را مشخص می‌کند.

برای مثال:

```
<track
    src="english.vtt"
    kind="subtitles"
    srclang="en">
```

در این مثال زبان زیرنویس انگلیسی است.

نمونه‌های دیگر:

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa">
```

```
<track
    src="german.vtt"
    kind="subtitles"
    srclang="de">
```

چند کد زبان رایج:

|کد|زبان|
|---|---|
|`en`|English|
|`fa`|Persian|
|`ar`|Arabic|
|`de`|German|
|`fr`|French|
|`es`|Spanish|
|`it`|Italian|
|`ja`|Japanese|
|`zh`|Chinese|
|`ru`|Russian|
|`tr`|Turkish|

### **5.4. ویژگی label**

ویژگی `label` نام قابل‌نمایشی را برای Track مشخص می‌کند.

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="فارسی">
```

کاربر می‌تواند در منوی زیرنویس، گزینه فارسی را مشاهده و انتخاب کند.

مثال دیگر:

```
<track
    src="english.vtt"
    kind="subtitles"
    srclang="en"
    label="English">
```

### **5.5. ویژگی default**

ویژگی `default` مشخص می‌کند که یک Track به‌عنوان Track پیش‌فرض معرفی شود.

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="فارسی"
    default>
```

در این مثال Track فارسی به‌عنوان گزینه پیش‌فرض مشخص شده است.

**نکته مهم:** برای یک عنصر رسانه‌ای، بهتر است فقط یک Track دارای ویژگی `default` باشد. همچنین فعال شدن قطعی زیرنویس پیش‌فرض ممکن است به تنظیمات مرورگر و نحوه تعامل کاربر بستگی داشته باشد.

## **6. انواع Track با ویژگی kind**

ویژگی `kind` یکی از مهم‌ترین ویژگی‌های عنصر `<track>` است.

این ویژگی مشخص می‌کند که محتوای فایل WebVTT چه کاربردی دارد.

### **6.1. captions**

برای نمایش صحبت‌های گوینده و صداهای مهم محیط استفاده می‌شود.

```
<video controls width="500">

    <source src="movie.mp4" type="video/mp4">

    <track
        src="captions.vtt"
        kind="captions"
        srclang="en"
        label="English Captions"
        default>

</video>
```

نمونه محتوای فایل `captions.vtt`:

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hello everyone!

00:00:03.000 --> 00:00:05.000
[Door opens]

00:00:05.000 --> 00:00:08.000
Welcome to the class.
```

در این مثال علاوه بر صحبت‌های گوینده، صدای باز شدن در نیز توضیح داده شده است.

### **6.2. subtitles**

برای نمایش ترجمه صحبت‌های ویدئو استفاده می‌شود.

```
<video controls width="500">

    <source src="movie.mp4" type="video/mp4">

    <track
        src="persian.vtt"
        kind="subtitles"
        srclang="fa"
        label="فارسی"
        default>

</video>
```

نمونه محتوای فایل `persian.vtt`:

```
WEBVTT

00:00:00.000 --> 00:00:03.000
سلام به همه!

00:00:03.000 --> 00:00:06.000
به این آموزش خوش آمدید.

00:00:06.000 --> 00:00:10.000
امروز HTML را یاد می‌گیریم.
```

### **6.3. descriptions**

برای ارائه توضیحات متنی درباره اتفاقات تصویری ویدئو استفاده می‌شود.

این قابلیت می‌تواند به افرادی که قادر به مشاهده محتوای تصویری نیستند کمک کند.

مثلاً:

```
WEBVTT

00:00:00.000 --> 00:00:05.000
A person enters the room and sits on a chair.

00:00:05.000 --> 00:00:10.000
The person opens a laptop and starts typing.
```

این متن توضیح می‌دهد که در تصویر چه اتفاقی رخ می‌دهد.

### **6.4. chapters**

برای مشخص کردن بخش‌های مختلف ویدئو استفاده می‌شود.

برای مثال یک ویدئوی آموزشی طولانی ممکن است دارای بخش‌های زیر باشد:

- Introduction
    
- HTML Basics
    
- HTML Elements
    
- HTML Attributes
    
- Conclusion
    

نمونه فایل `chapters.vtt`:

```
WEBVTT

00:00:00.000 --> 00:02:00.000
Introduction

00:02:00.000 --> 00:05:00.000
HTML Basics

00:05:00.000 --> 00:10:00.000
HTML Elements

00:10:00.000 --> 00:15:00.000
HTML Attributes
```

با استفاده از این Track می‌توان اطلاعات بخش‌های ویدئو را در اختیار پخش‌کننده قرار داد.

البته نحوه نمایش و استفاده از Chapters به قابلیت‌های پخش‌کننده بستگی دارد.

### **6.5. metadata**

برای نگهداری اطلاعات متنی اضافی مرتبط با ویدئو استفاده می‌شود.

برای مثال می‌توان اطلاعاتی درباره بخش فعلی ویدئو، شناسه محتوا یا اطلاعات موردنیاز برنامه را در آن قرار داد.

```
<track
    src="metadata.vtt"
    kind="metadata"
    srclang="en"
    label="Video Metadata">
```

Track از نوع `metadata` معمولاً برای نمایش مستقیم به کاربر نیست و می‌تواند از طریق JavaScript پردازش شود.

## **7. استفاده از چند زبان برای زیرنویس**

یکی از کاربردهای مهم عنصر `<track>`، امکان ارائه زیرنویس در چند زبان است.

فرض کنید یک ویدئوی آموزشی داریم و می‌خواهیم کاربران بتوانند بین زبان‌های فارسی، انگلیسی و آلمانی انتخاب کنند.

برای این کار به ازای هر زبان یک عنصر `<track>` تعریف می‌کنیم.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Multilingual Captions</title>
</head>
<body>

    <h1>Multilingual Video</h1>

    <video width="600" controls>

        <source
            src="movie.mp4"
            type="video/mp4">

        <track
            src="english.vtt"
            kind="subtitles"
            srclang="en"
            label="English"
            default>

        <track
            src="persian.vtt"
            kind="subtitles"
            srclang="fa"
            label="فارسی">

        <track
            src="german.vtt"
            kind="subtitles"
            srclang="de"
            label="Deutsch">

    </video>

</body>
</html>
```

### **بررسی کد**

در این مثال:

- فایل `english.vtt` زیرنویس انگلیسی است.
    
- فایل `persian.vtt` زیرنویس فارسی است.
    
- فایل `german.vtt` زیرنویس آلمانی است.
    
- ویژگی `default` زبان انگلیسی را به‌عنوان Track پیش‌فرض معرفی می‌کند.
    

کاربر می‌تواند از منوی زیرنویس پخش‌کننده، زبان موردنظر را انتخاب کند.

**نکته:** برای یک ویدئو تنها یک Track باید به‌عنوان Track پیش‌فرض علامت‌گذاری شود.

## **8. طراحی فایل‌های WebVTT برای زبان فارسی**

یکی از نکات مهم هنگام استفاده از زیرنویس فارسی، Encoding و نحوه ذخیره فایل است.

فایل WebVTT باید با Encoding مناسب ذخیره شود تا حروف فارسی به‌درستی نمایش داده شوند.

### **ساختار فایل Persian.vtt**

```
WEBVTT

00:00:00.000 --> 00:00:03.000
سلام به همه!

00:00:03.000 --> 00:00:06.000
به آموزش HTML خوش آمدید.

00:00:06.000 --> 00:00:10.000
در این فصل با ویدئو و زیرنویس آشنا می‌شویم.
```

### **نکات مهم**

- فایل را با Encoding از نوع UTF-8 ذخیره کنید.
    
- پسوند فایل باید `.vtt` باشد.
    
- عبارت `WEBVTT` باید در ابتدای فایل قرار بگیرد.
    
- زمان‌بندی‌ها باید با مدت‌زمان واقعی ویدئو هماهنگ باشند.
    
- بهتر است متن‌ها کوتاه و خوانا باشند.
    
- از فاصله زمانی مناسب برای نمایش هر جمله استفاده کنید.
    

### **ساختار پیشنهادی پوشه‌ها**

```
video-project/
│
├── index.html
│
├── videos/
│   └── movie.mp4
│
└── captions/
    ├── english.vtt
    ├── persian.vtt
    └── german.vtt
```

در این ساختار می‌توانیم مسیر فایل‌ها را به شکل زیر تعریف کنیم:

```
<track
    src="captions/persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="فارسی">
```

## **9. استایل‌دهی به Captions با CSS**

می‌توانیم ظاهر زیرنویس‌های WebVTT را با CSS تغییر دهیم.

برای این کار از Pseudo-element زیر استفاده می‌کنیم:

```
::cue
```

این Pseudo-element برای هدف قرار دادن متن‌های نمایش داده‌شده در WebVTT استفاده می‌شود.

### **مثال ساده**

```
video::cue {
    color: yellow;
    background-color: black;
    font-size: 18px;
}
```

در این مثال:

- `color` رنگ متن را مشخص می‌کند.
    
- `background-color` رنگ پس‌زمینه متن را مشخص می‌کند.
    
- `font-size` اندازه نوشته را تعیین می‌کند.
    

### **مثال پیشرفته‌تر**

```
video::cue {
    color: white;
    background-color: rgba(0, 0, 0, 0.8);
    font-size: 20px;
}
```

در این مثال:

- رنگ متن سفید است.
    
- پس‌زمینه مشکی با شفافیت مشخص دارد.
    
- اندازه متن 20 پیکسل است.
    

### **نکته درباره ::cue**

`::cue` یک Pseudo-element اختصاصی برای متن‌های WebVTT است.

این عنصر مانند یک Selector معمولی CSS عمل نمی‌کند و فقط ویژگی‌های مشخصی را برای استایل‌دهی به Cueها پشتیبانی می‌کند.

بنابراین نمی‌توان انتظار داشت تمام ویژگی‌های CSS مانند `display`، `position` یا `margin` روی آن قابل استفاده باشند.

### **اهمیت Contrast**

برای خوانایی بهتر زیرنویس باید تضاد رنگی مناسبی بین متن و پس‌زمینه وجود داشته باشد.

مثلاً:

```
video::cue {
    color: white;
    background-color: black;
}
```

این ترکیب معمولاً خوانایی مناسبی ایجاد می‌کند.

## **10. آشنایی با Cue در WebVTT**

در WebVTT به هر بخش متنی که در یک بازه زمانی مشخص نمایش داده می‌شود، Cue گفته می‌شود.

هر Cue شامل اطلاعات زیر است:

- زمان شروع
    
- زمان پایان
    
- متن
    
- در صورت نیاز شناسه و تنظیمات نمایش
    

### **مثال**

```
WEBVTT

intro
00:00:00.000 --> 00:00:03.000
Welcome to HTML.

lesson
00:00:03.000 --> 00:00:06.000
Today we will learn video captions.
```

در این مثال:

- `intro` شناسه Cue اول است.
    
- `lesson` شناسه Cue دوم است.
    
- هر Cue بازه زمانی و متن مستقل دارد.
    

شناسه Cue اختیاری است و می‌توانیم بدون آن نیز Cue تعریف کنیم.

### **تفاوت Cue و Track**

|مفهوم|توضیح|
|---|---|
|Track|مجموعه‌ای از اطلاعات متنی مرتبط با رسانه|
|Cue|یک بخش متنی مستقل درون Track|
|WebVTT|قالب فایل حاوی Trackها و Cueها|

به زبان ساده، فایل WebVTT شامل مجموعه‌ای از Cueها است و با استفاده از عنصر `<track>` به ویدئو متصل می‌شود.

## **11. مدیریت زیرنویس‌ها با JavaScript**

علاوه بر استفاده از کنترل‌های استاندارد مرورگر، می‌توانیم Trackهای ویدئو را با JavaScript مدیریت کنیم.

برای دسترسی به Trackها از ویژگی زیر استفاده می‌کنیم:

```
video.textTracks
```

این ویژگی مجموعه Trackهای متنی عنصر Video را در اختیار ما قرار می‌دهد.

### **11.1. دریافت تعداد Trackها**

```
const video = document.querySelector("video");

console.log(video.textTracks.length);
```

این کد تعداد Trackهای متنی ویدئو را نمایش می‌دهد.

### **11.2. دسترسی به یک Track**

```
const track = video.textTracks[0];
```

در این مثال به اولین Track متنی دسترسی پیدا می‌کنیم.

### **11.3. تغییر وضعیت نمایش Track**

ویژگی `mode` وضعیت نمایش Track را مشخص می‌کند.

مقادیر مهم:

|مقدار|توضیح|
|---|---|
|`disabled`|Track غیرفعال است|
|`hidden`|Track فعال است اما نمایش داده نمی‌شود|
|`showing`|Track فعال است و نمایش داده می‌شود|

مثال:

```
const video = document.querySelector("video");

const track = video.textTracks[0];

track.mode = "showing";
```

در این مثال اولین Track برای نمایش فعال می‌شود.

غیرفعال کردن Track:

```
track.mode = "disabled";
```

فعال کردن بدون نمایش:

```
track.mode = "hidden";
```

### **11.4. انتخاب زیرنویس با JavaScript**

فرض کنید یک ویدئو دارای چند Track است و می‌خواهیم Track مشخصی را فعال کنیم.

```
<video id="video" controls>

    <source src="movie.mp4" type="video/mp4">

    <track
        src="english.vtt"
        kind="subtitles"
        srclang="en"
        label="English">

    <track
        src="persian.vtt"
        kind="subtitles"
        srclang="fa"
        label="Persian">

</video>

<script>

    const video = document.getElementById("video");

    video.textTracks[0].mode = "disabled";

    video.textTracks[1].mode = "showing";

</script>
```

در این مثال:

- زیرنویس انگلیسی غیرفعال می‌شود.
    
- زیرنویس فارسی فعال می‌شود.
    

**نکته:** این روش برای مدیریت برنامه‌ای Trackها مفید است. در حالت معمول می‌توان انتخاب زبان را به کنترل‌های استاندارد مرورگر سپرد.

## **12. رویدادهای مرتبط با TextTrack**

JavaScript امکان دریافت رویدادهای مرتبط با Cueها را نیز فراهم می‌کند.

یکی از رویدادهای مهم، `cuechange` است.

این رویداد زمانی اجرا می‌شود که Cue فعال یک Track تغییر کند.

### **مثال**

```
<video id="video" controls>

    <source src="movie.mp4" type="video/mp4">

    <track
        id="captions"
        src="english.vtt"
        kind="captions"
        srclang="en"
        label="English">

</video>

<script>

    const video = document.getElementById("video");

    const trackElement = document.getElementById("captions");

    trackElement.addEventListener("load", function () {

        const track = trackElement.track;

        track.mode = "hidden";

        track.addEventListener("cuechange", function () {

            console.log("Active Cue Changed");

        });

    });

</script>
```

در این مثال:

- به عنصر Track دسترسی پیدا می‌کنیم.
    
- پس از بارگذاری Track، شیء TextTrack را دریافت می‌کنیم.
    
- با فعال کردن حالت `hidden` امکان دریافت Cueها فراهم می‌شود.
    
- هنگام تغییر Cue، رویداد `cuechange` اجرا می‌شود.
    

**نکته:** حالت `hidden` اجازه می‌دهد Cueها پردازش شوند، بدون اینکه متن آن‌ها توسط مرورگر روی ویدئو نمایش داده شود.

## **13. تفاوت TextTrack و Track Element**

این دو مفهوم به یکدیگر مرتبط هستند، اما یکسان نیستند.

### **Track Element**

عنصر HTML زیر است:

```
<track src="captions.vtt">
```

این عنصر برای معرفی فایل متنی به ویدئو استفاده می‌شود.

### **TextTrack**

یک شیء JavaScript است که اطلاعات و وضعیت Track را در اختیار برنامه قرار می‌دهد.

```
const video = document.querySelector("video");

const track = video.textTracks[0];
```

### **مقایسه**

|ویژگی|Track Element|TextTrack|
|---|---|---|
|نوع|عنصر HTML|شیء JavaScript|
|کاربرد|معرفی فایل متنی|مدیریت Track|
|دسترسی|از طریق DOM|از طریق `textTracks` یا ویژگی `track`|
|تنظیم وضعیت نمایش|به‌صورت مستقیم خیر|با `mode`|
|دسترسی به Cueها|از طریق شیء Track|از طریق `cues`|

## **14. نکات مهم در استفاده از Video Captions**

### **1. فعال بودن Controls**

برای اینکه کاربران بتوانند زیرنویس را روشن یا خاموش کنند، بهتر است ویژگی `controls` را روی Video قرار دهیم.

```
<video controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

### **2. قرارگیری فایل VTT در دسترس مرورگر**

فایل زیرنویس باید از طریق آدرس قابل دسترسی باشد.

ساختار مناسب:

```
project/
│
├── index.html
├── movie.mp4
└── captions.vtt
```

### **3. تنظیم MIME Type**

وب‌سرور باید فایل‌های `.vtt` را با MIME Type صحیح ارسال کند:

```
text/vtt
```

اگر سرور نوع فایل را اشتباه ارسال کند، ممکن است مرورگر نتواند Track را به‌درستی بارگذاری کند.

### **4. رعایت محدودیت‌های Cross-Origin**

اگر فایل VTT روی دامنه دیگری قرار داشته باشد، سرور مقصد باید دسترسی Cross-Origin مناسب را فراهم کند.

در غیر این صورت ممکن است مرورگر اجازه دریافت فایل را ندهد.

### **5. استفاده از UTF-8**

برای نمایش صحیح زبان فارسی، فایل WebVTT را با UTF-8 ذخیره کنید.

### **6. هماهنگی زمان‌بندی**

زمان نمایش هر Cue باید با محتوای واقعی ویدئو هماهنگ باشد.

### **7. خوانایی متن**

متن زیرنویس باید اندازه مناسب و تضاد رنگی کافی داشته باشد.

### **8. انتخاب نام مناسب برای Label**

از نام‌های واضح استفاده کنید:

```
label="فارسی"
```

به‌جای نام‌های مبهم مانند:

```
label="Track 2"
```

### **9. فقط یک Track پیش‌فرض**

بهتر است در هر Video تنها یک Track دارای ویژگی `default` باشد.

## **15. اشتباهات رایج**

### **اشتباه 1: فراموش کردن WEBVTT**

نمونه اشتباه:

```
00:00:00.000 --> 00:00:03.000
Hello!
```

مشکل: فایل با عبارت `WEBVTT` شروع نشده است.

روش صحیح:

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hello!
```

### **اشتباه 2: استفاده از فرمت زمان اشتباه**

نمونه اشتباه:

```
00:00:03 --> 00:00:06
Hello!
```

روش استاندارد و پیشنهادی:

```
00:00:03.000 --> 00:00:06.000
Hello!
```

### **اشتباه 3: استفاده از پسوند اشتباه**

نمونه اشتباه:

```
<track src="captions.txt">
```

روش صحیح:

```
<track src="captions.vtt">
```

### **اشتباه 4: فراموش کردن kind**

نمونه:

```
<track
    src="persian.vtt"
    srclang="fa"
    label="Persian">
```

روش بهتر:

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="Persian">
```

### **اشتباه 5: معرفی زبان اشتباه**

نمونه اشتباه:

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="en"
    label="Persian">
```

مشکل: زبان واقعی فایل فارسی است، اما مقدار `srclang` برابر انگلیسی قرار داده شده است.

روش صحیح:

```
<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="Persian">
```

### **اشتباه 6: استفاده از چند Default**

نمونه نامناسب:

```
<track src="english.vtt" kind="subtitles" default>

<track src="persian.vtt" kind="subtitles" default>
```

روش صحیح:

```
<track
    src="english.vtt"
    kind="subtitles"
    srclang="en"
    default>

<track
    src="persian.vtt"
    kind="subtitles"
    srclang="fa">
```

### **اشتباه 7: فراموش کردن Encoding فارسی**

اگر فایل VTT با Encoding نامناسب ذخیره شود، ممکن است متن فارسی به‌صورت کاراکترهای ناخوانا نمایش داده شود.

راه‌حل: فایل را با UTF-8 ذخیره کنید.

## **16. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Captions|متن گفتار و صداهای مهم|
|Subtitles|زیرنویس و ترجمه گفتار|
|WebVTT|قالب متنی مخصوص رسانه‌های وب|
|Text Track|مسیر متنی رسانه|
|Track Element|عنصر معرفی Track|
|Cue|بخش متنی زمان‌بندی‌شده|
|Timestamp|زمان ثبت‌شده|
|Time Range|بازه زمانی|
|Accessibility|دسترس‌پذیری|
|Deaf|ناشنوا|
|Hard of Hearing|کم‌شنوا|
|Description|توضیحات|
|Chapter|فصل یا بخش ویدئو|
|Metadata|فراداده|
|Language Code|کد زبان|
|Encoding|شیوه کدگذاری متن|
|UTF-8|استاندارد کدگذاری کاراکتر|
|MIME Type|نوع رسانه‌ای فایل|
|Cross-Origin|ارتباط میان مبدأهای متفاوت|
|Pseudo-element|شبه‌عنصر CSS|
|TextTrack|شیء مدیریت Track در JavaScript|
|TextTrackList|مجموعه Trackهای متنی|
|CueChange|رویداد تغییر Cue|
|Default Track|مسیر متنی پیش‌فرض|

## **17. تمرین‌های عملی**

### **تمرین 1: ساخت فایل WebVTT**

یک فایل با نام `captions.vtt` ایجاد کنید که شامل 3 بخش متنی باشد.

شرایط:

- فایل با `WEBVTT` شروع شود.
    
- هر بخش زمان شروع و پایان داشته باشد.
    
- بین Cueها خط خالی قرار بگیرد.
    

### **تمرین 2: افزودن زیرنویس به ویدئو**

یک ویدئو با نام `movie.mp4` ایجاد کنید و فایل `captions.vtt` را به آن متصل کنید.

شرایط:

- از عنصر `<video>` استفاده کنید.
    
- ویژگی `controls` فعال باشد.
    
- نوع Track برابر `captions` باشد.
    
- زبان Track انگلیسی باشد.
    

### **تمرین 3: زیرنویس چندزبانه**

یک ویدئو ایجاد کنید که دارای زیرنویس فارسی، انگلیسی و آلمانی باشد.

شرایط:

- هر زبان فایل VTT مستقل داشته باشد.
    
- از ویژگی `label` برای مشخص کردن زبان استفاده کنید.
    
- فقط یک Track دارای `default` باشد.
    

### **تمرین 4: استایل‌دهی به زیرنویس**

با CSS ظاهر زیرنویس را تغییر دهید.

شرایط:

- رنگ متن سفید باشد.
    
- پس‌زمینه مشکی باشد.
    
- اندازه فونت 20 پیکسل باشد.
    

### **تمرین 5: مدیریت Track با JavaScript**

با استفاده از JavaScript:

- تعداد Trackهای ویدئو را دریافت کنید.
    
- اولین Track را انتخاب کنید.
    
- وضعیت نمایش آن را روی `showing` قرار دهید.
    
- وضعیت Track را در Console نمایش دهید.
    

## **18. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

فایل `captions.vtt`:

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hello everyone!

00:00:03.000 --> 00:00:06.000
Welcome to this course.

00:00:06.000 --> 00:00:10.000
Today we will learn HTML.
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Captions</title>
</head>
<body>

    <video width="600" controls>

        <source
            src="movie.mp4"
            type="video/mp4">

        <track
            src="captions.vtt"
            kind="captions"
            srclang="en"
            label="English"
            default>

    </video>

</body>
</html>
```

### **پاسخ تمرین 3**

```
<video width="600" controls>

    <source
        src="movie.mp4"
        type="video/mp4">

    <track
        src="captions/english.vtt"
        kind="subtitles"
        srclang="en"
        label="English"
        default>

    <track
        src="captions/persian.vtt"
        kind="subtitles"
        srclang="fa"
        label="فارسی">

    <track
        src="captions/german.vtt"
        kind="subtitles"
        srclang="de"
        label="Deutsch">

</video>
```

### **پاسخ تمرین 4**

```
video::cue {
    color: white;
    background-color: black;
    font-size: 20px;
}
```

### **پاسخ تمرین 5**

```
<video id="video" controls>

    <source src="movie.mp4" type="video/mp4">

    <track
        src="english.vtt"
        kind="subtitles"
        srclang="en"
        label="English">

</video>

<script>

    const video = document.getElementById("video");

    console.log("Track Count:", video.textTracks.length);

    const track = video.textTracks[0];

    track.mode = "showing";

    console.log("Track Mode:", track.mode);

</script>
```

## **19. Mini Project: ساخت Video Player با زیرنویس چندزبانه**

در این پروژه یک پخش‌کننده ویدئو می‌سازیم که از چند زبان زیرنویس پشتیبانی کند.

### **امکانات پروژه**

- نمایش ویدئو
    
- پخش و توقف ویدئو
    
- زیرنویس فارسی
    
- زیرنویس انگلیسی
    
- زیرنویس آلمانی
    
- انتخاب زبان زیرنویس
    
- تغییر ظاهر زیرنویس با CSS
    
- نمایش زمان فعلی پخش
    

### **ساختار پروژه**

```
video-captions/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── videos/
│   └── movie.mp4
│
└── captions/
    ├── english.vtt
    ├── persian.vtt
    └── german.vtt
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0">

    <title>Multilingual Video Player</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <main class="container">

        <h1>Multilingual Video Player</h1>

        <video id="video" controls>

            <source
                src="videos/movie.mp4"
                type="video/mp4">

            <track
                src="captions/english.vtt"
                kind="subtitles"
                srclang="en"
                label="English"
                default>

            <track
                src="captions/persian.vtt"
                kind="subtitles"
                srclang="fa"
                label="فارسی">

            <track
                src="captions/german.vtt"
                kind="subtitles"
                srclang="de"
                label="Deutsch">

        </video>

        <div class="information">

            <p id="currentTime">
                Current Time: 0
            </p>

            <p id="duration">
                Duration: Loading...
            </p>

            <p id="trackCount">
                Tracks: 0
            </p>

        </div>

        <div class="buttons">

            <button id="englishBtn">
                English
            </button>

            <button id="persianBtn">
                فارسی
            </button>

            <button id="germanBtn">
                Deutsch
            </button>

            <button id="offBtn">
                Disable Captions
            </button>

        </div>

    </main>

    <script src="js/script.js"></script>

</body>
</html>
```

### **فایل css/style.css**

```
* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    margin: 0;
    padding: 20px;
}

.container {
    max-width: 800px;
    margin: auto;
    background: white;
    padding: 25px;
    border-radius: 12px;
}

h1 {
    text-align: center;
}

video {
    width: 100%;
    height: auto;
    display: block;
}

video::cue {
    color: white;
    background-color: rgba(0, 0, 0, 0.8);
    font-size: 20px;
}

.information {
    margin-top: 20px;
    padding: 15px;
    background: #f1f5f9;
    border-radius: 8px;
}

.buttons {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 20px;
}

button {
    padding: 10px 18px;
    border: none;
    border-radius: 6px;
    background: #2563eb;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #1d4ed8;
}
```

### **فایل js/script.js**

```
const video = document.getElementById("video");

const currentTime = document.getElementById("currentTime");

const duration = document.getElementById("duration");

const trackCount = document.getElementById("trackCount");

const englishBtn = document.getElementById("englishBtn");

const persianBtn = document.getElementById("persianBtn");

const germanBtn = document.getElementById("germanBtn");

const offBtn = document.getElementById("offBtn");

const tracks = video.textTracks;

// Show Track Count

trackCount.textContent =
    "Tracks: " + tracks.length;

// Select Track

function selectTrack(index) {

    for (let i = 0; i < tracks.length; i++) {

        tracks[i].mode = "disabled";

    }

    if (tracks[index]) {

        tracks[index].mode = "showing";

    }

}

// English

englishBtn.addEventListener("click", function () {

    selectTrack(0);

});

// Persian

persianBtn.addEventListener("click", function () {

    selectTrack(1);

});

// German

germanBtn.addEventListener("click", function () {

    selectTrack(2);

});

// Disable Captions

offBtn.addEventListener("click", function () {

    for (let i = 0; i < tracks.length; i++) {

        tracks[i].mode = "disabled";

    }

});

// Duration

video.addEventListener("loadedmetadata", function () {

    duration.textContent =
        "Duration: " + video.duration.toFixed(2) + " Seconds";

});

// Current Time

video.addEventListener("timeupdate", function () {

    currentTime.textContent =
        "Current Time: " + video.currentTime.toFixed(2) + " Seconds";

});
```

### **فایل captions/english.vtt**

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hello everyone!

00:00:03.000 --> 00:00:06.000
Welcome to our HTML course.

00:00:06.000 --> 00:00:10.000
Today we will learn video captions.
```

### **فایل captions/persian.vtt**

```
WEBVTT

00:00:00.000 --> 00:00:03.000
سلام به همه!

00:00:03.000 --> 00:00:06.000
به دوره آموزش HTML خوش آمدید.

00:00:06.000 --> 00:00:10.000
امروز زیرنویس ویدئو را یاد می‌گیریم.
```

### **فایل captions/german.vtt**

```
WEBVTT

00:00:00.000 --> 00:00:03.000
Hallo zusammen!

00:00:03.000 --> 00:00:06.000
Willkommen zu unserem HTML-Kurs.

00:00:06.000 --> 00:00:10.000
Heute lernen wir Video-Untertitel.
```

**نکته اجرایی:** زمان‌بندی فایل‌های VTT باید با محتوای واقعی فایل ویدئویی هماهنگ باشد. همچنین فایل‌های VTT باید از طریق یک وب‌سرور قابل دسترسی باشند و سرور آن‌ها را با MIME Type برابر `text/vtt` ارائه کند.

## **20. سوالات ارزیابی**

**سوال 1:** Video Captions چیست و چه کاربردی دارد؟

**سوال 2:** تفاوت Captions و Subtitles چیست؟

**سوال 3:** WebVTT مخفف چه عبارتی است؟

**سوال 4:** پسوند فایل WebVTT چیست؟

**سوال 5:** فایل WebVTT باید با چه عبارتی شروع شود؟

**سوال 6:** ساختار زمان در WebVTT چگونه است؟

**سوال 7:** عنصر `<track>` چه کاربردی دارد؟

**سوال 8:** ویژگی `src` در Track چه چیزی را مشخص می‌کند؟

**سوال 9:** ویژگی `kind` چه کاربردی دارد؟

**سوال 10:** تفاوت `captions` و `subtitles` در ویژگی `kind` چیست؟

**سوال 11:** ویژگی `srclang` چه اطلاعاتی را مشخص می‌کند؟

**سوال 12:** کد زبان فارسی در ویژگی `srclang` چیست؟

**سوال 13:** ویژگی `label` چه کاربردی دارد؟

**سوال 14:** ویژگی `default` چه کاری انجام می‌دهد؟

**سوال 15:** آیا می‌توان برای یک ویدئو چند Track تعریف کرد؟

**سوال 16:** چرا بهتر است فقط یک Track دارای ویژگی `default` باشد؟

**سوال 17:** مقدار `descriptions` در ویژگی `kind` چه کاربردی دارد؟

**سوال 18:** مقدار `chapters` چه اطلاعاتی را مشخص می‌کند؟

**سوال 19:** Pseudo-element `::cue` چه کاربردی دارد؟

**سوال 20:** چگونه با JavaScript به Trackهای ویدئو دسترسی پیدا می‌کنیم؟

**سوال 21:** تفاوت مقادیر `disabled`، `hidden` و `showing` چیست؟

**سوال 22:** رویداد `cuechange` چه زمانی اجرا می‌شود؟

**سوال 23:** چرا فایل‌های WebVTT فارسی باید با UTF-8 ذخیره شوند؟

**سوال 24:** MIME Type استاندارد فایل VTT چیست؟

**سوال 25:** تفاوت Track Element و TextTrack چیست؟

## **21. جمع‌بندی فصل**

در این فصل با مفهوم Video Captions و روش افزودن زیرنویس و توضیحات متنی به ویدئو در HTML آشنا شدیم.

مهم‌ترین نکات:

- Captions برای نمایش صحبت‌ها و صداهای مهم ویدئو استفاده می‌شود.
    
- Subtitles معمولاً برای ترجمه گفتار به زبان دیگر کاربرد دارد.
    
- WebVTT قالب متنی مورد استفاده برای زیرنویس ویدئو است.
    
- فایل‌های WebVTT دارای پسوند `.vtt` هستند.
    
- هر فایل WebVTT باید با عبارت `WEBVTT` شروع شود.
    
- عنصر `<track>` فایل زیرنویس را به Video متصل می‌کند.
    
- ویژگی `src` مسیر فایل VTT را مشخص می‌کند.
    
- ویژگی `kind` نوع محتوای متنی را مشخص می‌کند.
    
- ویژگی `srclang` زبان Track را تعیین می‌کند.
    
- ویژگی `label` نام قابل‌نمایش Track را مشخص می‌کند.
    
- ویژگی `default` یک Track را به‌عنوان گزینه پیش‌فرض معرفی می‌کند.
    
- می‌توان برای یک ویدئو چند زبان زیرنویس تعریف کرد.
    
- با استفاده از `::cue` می‌توان ظاهر متن زیرنویس را تغییر داد.
    
- با استفاده از `video.textTracks` می‌توان Trackها را در JavaScript مدیریت کرد.
    
- مقادیر `disabled`، `hidden` و `showing` وضعیت نمایش Track را کنترل می‌کنند.
    
- رویداد `cuechange` برای تشخیص تغییر Cue فعال استفاده می‌شود.
    
- فایل‌های WebVTT فارسی باید با UTF-8 ذخیره شوند.
    
- وب‌سرور باید فایل‌های VTT را با MIME Type برابر `text/vtt` ارائه کند.
    

**نکته نهایی:** استفاده از Captions و Subtitles فقط یک قابلیت ظاهری نیست؛ بلکه بخش مهمی از طراحی دسترس‌پذیر (Accessible Design) محسوب می‌شود. با استفاده از `<track>` و WebVTT می‌توانیم محتوای ویدئویی را برای کاربران با زبان‌ها و نیازهای متفاوت قابل‌استفاده‌تر کنیم.

---