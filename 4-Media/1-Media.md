# **فصل 1: HTML Media Elements**

## **1. مقدمه‌ای بر HTML Media**

رسانه‌های چندرسانه‌ای (Multimedia) به محتوایی گفته می‌شود که شامل صدا، تصویر متحرک، موسیقی، فیلم و سایر قالب‌های رسانه‌ای باشد.

HTML امکاناتی در اختیار ما قرار می‌دهد تا بتوانیم فایل‌های صوتی و تصویری را مستقیماً در صفحات وب نمایش دهیم و پخش کنیم.

در گذشته برای پخش فایل‌های صوتی و تصویری در مرورگرها معمولاً به افزونه‌های خارجی (Browser Plugins) نیاز داشتیم؛ اما در HTML5 عناصر مخصوصی برای پخش رسانه‌ها معرفی شدند.

دو عنصر اصلی HTML برای مدیریت رسانه‌ها عبارت‌اند از:

- `<video>` برای نمایش و پخش ویدئو
    
- `<audio>` برای پخش فایل‌های صوتی
    

### **کاربرد HTML Media**

با استفاده از عناصر رسانه‌ای HTML می‌توانیم:

- ویدئوهای آموزشی در صفحات وب نمایش دهیم.
    
- فایل‌های موسیقی و صوتی پخش کنیم.
    
- پادکست‌ها را در وب‌سایت قرار دهیم.
    
- ویدئوهای تبلیغاتی نمایش دهیم.
    
- محتوای چندرسانه‌ای را بدون نیاز به افزونه‌های خارجی اجرا کنیم.
    
- کنترل‌هایی مانند پخش، توقف و تنظیم صدا در اختیار کاربران قرار دهیم.
    

### **فرمت فایل‌های رسانه‌ای**

فایل‌های رسانه‌ای با فرمت‌های مختلفی ذخیره می‌شوند.

یکی از ساده‌ترین روش‌ها برای تشخیص نوع یک فایل، بررسی پسوند (File Extension) آن است.

برای مثال:

|فایل|پسوند|نوع رسانه|
|---|---|---|
|`movie.mp4`|`.mp4`|ویدئو|
|`movie.webm`|`.webm`|ویدئو|
|`movie.ogg`|`.ogg`|ویدئو یا صوت|
|`music.mp3`|`.mp3`|صوت|
|`music.wav`|`.wav`|صوت|
|`music.ogg`|`.ogg`|صوت|

**نکته:** پسوند فایل به‌تنهایی تضمین نمی‌کند که مرورگر بتواند آن را پخش کند. نوع Codec (کدک)، پشتیبانی مرورگر و اطلاعات MIME Type نیز اهمیت دارند.

## **2. HTML5 Media چیست؟**

HTML5 امکانات داخلی برای مدیریت رسانه‌ها در مرورگر فراهم کرده است.

پیش از HTML5، توسعه‌دهندگان برای پخش ویدئو و صوت معمولاً از فناوری‌هایی مانند Flash استفاده می‌کردند.

اما با معرفی عناصر `<video>` و `<audio>`، مرورگرها توانستند فایل‌های رسانه‌ای را به‌صورت مستقیم مدیریت کنند.

### **مزایای HTML5 Media**

- عدم نیاز به افزونه‌های خارجی
    
- پشتیبانی از کنترل‌های استاندارد پخش
    
- امکان کنترل رسانه با JavaScript
    
- قابلیت استایل‌دهی با CSS
    
- پشتیبانی از چند منبع رسانه‌ای
    
- سازگاری با ساختار استاندارد HTML
    
- امکان استفاده از زیرنویس و توضیحات متنی برای ویدئو
    

### **عناصر اصلی رسانه‌ای HTML**

|عنصر|کاربرد|
|---|---|
|`<video>`|نمایش و پخش ویدئو|
|`<audio>`|پخش فایل صوتی|
|`<source>`|معرفی منبع رسانه‌ای|
|`<track>`|افزودن زیرنویس و اطلاعات متنی زمان‌بندی‌شده|

## **3. فرمت‌های پشتیبانی‌شده ویدئو در HTML5**

برای نمایش ویدئو از عنصر `<video>` استفاده می‌کنیم.

فرمت‌های رایج ویدئویی که در HTML5 مورد استفاده قرار می‌گیرند عبارت‌اند از:

|فرمت|پسوند|توضیح|
|---|---|---|
|MPEG-4|`.mp4`|فرمت رایج ویدئویی، معمولاً با کدک H.264|
|Ogg|`.ogg` یا `.ogv`|فرمت باز ویدئویی|
|WebM|`.webm`|فرمت وب‌محور ویدئو|

### **MP4**

MP4 یکی از رایج‌ترین فرمت‌های ویدئویی است.

ویژگی‌ها:

- پشتیبانی گسترده در مرورگرها
    
- مناسب برای انتشار ویدئو در وب
    
- قابلیت فشرده‌سازی مناسب
    
- معمولاً با کدک H.264 استفاده می‌شود.
    

### **Ogg**

Ogg یک قالب رسانه‌ای باز است که برای ذخیره و پخش رسانه‌ها استفاده می‌شود.

ویدئوهای این قالب معمولاً با پسوند `.ogv` شناخته می‌شوند.

### **WebM**

WebM یک فرمت رسانه‌ای طراحی‌شده برای استفاده در وب است.

ویژگی‌ها:

- مناسب برای پخش ویدئو در مرورگر
    
- پشتیبانی از کدک‌هایی مانند VP8 و VP9
    
- قابلیت فشرده‌سازی مناسب
    

**نکته:** پشتیبانی از یک پسوند به معنی پشتیبانی از تمام کدک‌های احتمالی داخل آن فایل نیست. برای سازگاری بهتر باید فرمت و Codec فایل را در نظر بگیریم.

## **4. فرمت‌های پشتیبانی‌شده صوت در HTML5**

برای پخش فایل صوتی از عنصر `<audio>` استفاده می‌کنیم.

فرمت‌های صوتی رایج عبارت‌اند از:

|فرمت|پسوند|توضیح|
|---|---|---|
|MP3|`.mp3`|فرمت صوتی فشرده و بسیار رایج|
|WAV|`.wav`|فرمت صوتی که معمولاً داده‌های فشرده‌نشده دارد|
|Ogg|`.ogg`|قالب رسانه‌ای باز برای صوت|

### **MP3**

MP3 یکی از رایج‌ترین فرمت‌های صوتی است.

ویژگی‌ها:

- حجم نسبتاً کم
    
- فشرده‌سازی مناسب
    
- کیفیت قابل قبول
    
- پشتیبانی گسترده در دستگاه‌ها و مرورگرها
    

### **WAV**

WAV یک قالب صوتی است که معمولاً برای نگهداری صدای خام یا کم‌فشرده استفاده می‌شود.

ویژگی‌ها:

- امکان نگهداری صدای باکیفیت
    
- حجم فایل معمولاً بیشتر از MP3
    
- کاربرد در ضبط و پردازش صدا
    

### **Ogg**

Ogg یک قالب باز برای محتوای چندرسانه‌ای است.

در فایل‌های صوتی معمولاً از کدک Vorbis استفاده می‌شود.

**نکته:** فرمت Ogg با Codecهایی مانند Vorbis و Opus ممکن است استفاده شود. پسوند فایل و کدک آن دو مفهوم متفاوت هستند.

## **5. عنصر Video در HTML**

عنصر `<video>` برای نمایش و پخش فایل‌های ویدئویی در صفحات وب استفاده می‌شود.

این عنصر به مرورگر اجازه می‌دهد ویدئو را بدون نیاز به افزونه خارجی پخش کند.

### **Syntax**

```
<video src="movie.mp4"></video>
```

در این مثال فایل `movie.mp4` به‌عنوان منبع ویدئو معرفی شده است.

اما برای اینکه کاربر بتواند ویدئو را کنترل کند، بهتر است از ویژگی `controls` استفاده کنیم.

### **مثال: نمایش ویدئو**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Video</title>
</head>
<body>

    <h1>My First Video</h1>

    <video
        src="movie.mp4"
        width="500"
        controls>
    </video>

</body>
</html>
```

### **بررسی کد**

```
<video src="movie.mp4" width="500" controls>
</video>
```

|بخش|توضیح|
|---|---|
|`video`|ایجاد پخش‌کننده ویدئو|
|`src`|تعیین مسیر فایل ویدئویی|
|`width`|تعیین عرض پخش‌کننده|
|`controls`|نمایش کنترل‌های پخش|

با استفاده از `controls` مرورگر کنترل‌هایی مانند موارد زیر را نمایش می‌دهد:

- Play: پخش ویدئو
    
- Pause: توقف موقت
    
- Volume: تنظیم صدا
    
- Seek: جابه‌جایی در زمان ویدئو
    
- Fullscreen: نمایش تمام‌صفحه
    

**نکته:** عنصر `<video>` به‌صورت پیش‌فرض کنترل‌های پخش را نمایش نمی‌دهد.

## **6. ویژگی‌های مهم عنصر Video**

عنصر `<video>` دارای ویژگی‌های مختلفی است که رفتار پخش‌کننده را کنترل می‌کنند.

### **6.1. ویژگی src**

ویژگی `src` مسیر فایل ویدئویی را مشخص می‌کند.

```
<video src="videos/movie.mp4" controls></video>
```

در این مثال فایل ویدئو در پوشه `videos` قرار دارد.

### **6.2. ویژگی controls**

با استفاده از `controls` کنترل‌های پخش ویدئو نمایش داده می‌شوند.

```
<video src="movie.mp4" controls></video>
```

بدون این ویژگی، کاربر به‌صورت پیش‌فرض کنترل‌های استاندارد پخش را مشاهده نمی‌کند.

### **6.3. ویژگی width و height**

برای تعیین اندازه پخش‌کننده از `width` و `height` استفاده می‌کنیم.

```
<video
    src="movie.mp4"
    width="500"
    height="300"
    controls>
</video>
```

|ویژگی|کاربرد|
|---|---|
|`width`|تعیین عرض پخش‌کننده|
|`height`|تعیین ارتفاع پخش‌کننده|

**نکته:** بهتر است نسبت تصویر (Aspect Ratio) اصلی ویدئو حفظ شود تا تصویر کشیده یا فشرده نشود.

### **6.4. ویژگی autoplay**

با استفاده از `autoplay` مرورگر تلاش می‌کند ویدئو را به‌صورت خودکار پخش کند.

```
<video
    src="movie.mp4"
    controls
    autoplay>
</video>
```

اما مرورگرهای مدرن معمولاً پخش خودکار ویدئوی دارای صدا را مسدود می‌کنند.

برای پخش خودکار معمولاً باید ویدئو بی‌صدا باشد:

```
<video
    src="movie.mp4"
    controls
    autoplay
    muted>
</video>
```

### **6.5. ویژگی muted**

با استفاده از `muted` صدای ویدئو از ابتدا قطع می‌شود.

```
<video
    src="movie.mp4"
    controls
    muted>
</video>
```

این ویژگی در ویدئوهای پس‌زمینه و مواردی که از `autoplay` استفاده می‌کنیم کاربرد دارد.

### **6.6. ویژگی loop**

با استفاده از `loop` ویدئو پس از پایان، مجدداً از ابتدا پخش می‌شود.

```
<video
    src="movie.mp4"
    controls
    loop>
</video>
```

کاربردها:

- ویدئوهای پس‌زمینه
    
- انیمیشن‌های تکرارشونده
    
- نمایش نمونه کارهای متحرک
    
- کلیپ‌های کوتاه تبلیغاتی
    

### **6.7. ویژگی poster**

ویژگی `poster` یک تصویر پیش‌نمایش برای ویدئو مشخص می‌کند.

این تصویر قبل از شروع پخش ویدئو نمایش داده می‌شود.

```
<video
    src="movie.mp4"
    width="500"
    controls
    poster="thumbnail.jpg">
</video>
```

در این مثال فایل `thumbnail.jpg` به‌عنوان تصویر پیش‌نمایش ویدئو استفاده می‌شود.

### **6.8. ویژگی preload**

ویژگی `preload` مشخص می‌کند مرورگر قبل از شروع پخش ویدئو چه مقدار از اطلاعات آن را بارگذاری کند.

مقادیر اصلی:

|مقدار|توضیح|
|---|---|
|`none`|از پیش بارگذاری محتوای ویدئو خودداری می‌شود.|
|`metadata`|اطلاعات اولیه مانند مدت‌زمان ویدئو بارگذاری می‌شود.|
|`auto`|مرورگر می‌تواند تصمیم بگیرد چه مقدار از ویدئو را بارگذاری کند.|

مثال:

```
<video
    src="movie.mp4"
    controls
    preload="metadata">
</video>
```

**نکته:** ویژگی `preload` صرفاً یک راهنمایی برای مرورگر است و تضمین نمی‌کند دقیقاً همان رفتار انجام شود. همچنین در صورت وجود `autoplay`، رفتار بارگذاری می‌تواند متفاوت باشد.

## **7. استفاده از چند منبع ویدئویی با Source**

یکی از مشکلات استفاده مستقیم از `src` این است که ممکن است مرورگر کاربر از فرمت ویدئویی موردنظر پشتیبانی نکند.

برای حل این مشکل می‌توانیم از عنصر `<source>` استفاده کنیم.

عنصر `<source>` به ما اجازه می‌دهد چند منبع مختلف برای یک ویدئو معرفی کنیم.

مرورگر تلاش می‌کند یکی از منابعی را که پشتیبانی می‌کند انتخاب کند.

### **Syntax**

```
<video controls>

    <source src="movie.mp4" type="video/mp4">
    <source src="movie.webm" type="video/webm">
    <source src="movie.ogg" type="video/ogg">

</video>
```

### **بررسی کد**

```
<source src="movie.mp4" type="video/mp4">
```

منبع اول را با فرمت MP4 معرفی می‌کند.

```
<source src="movie.webm" type="video/webm">
```

منبع دوم را با فرمت WebM معرفی می‌کند.

```
<source src="movie.ogg" type="video/ogg">
```

منبع سوم را با فرمت Ogg معرفی می‌کند.

### **ویژگی‌های Source**

|ویژگی|توضیح|
|---|---|
|`src`|مسیر فایل رسانه‌ای|
|`type`|نوع MIME رسانه|

### **MIME Type چیست؟**

MIME Type نوع محتوای یک فایل را مشخص می‌کند.

برای مثال:

|نوع فایل|MIME Type|
|---|---|
|MP4 Video|`video/mp4`|
|WebM Video|`video/webm`|
|Ogg Video|`video/ogg`|
|MP3 Audio|`audio/mpeg`|
|WAV Audio|`audio/wav`|
|Ogg Audio|`audio/ogg`|

### **مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Multiple Video Sources</title>
</head>
<body>

    <h1>My Video</h1>

    <video width="500" controls>

        <source src="movie.mp4" type="video/mp4">
        <source src="movie.webm" type="video/webm">
        <source src="movie.ogg" type="video/ogg">

        Your browser does not support HTML video.

    </video>

</body>
</html>
```

### **نکته مهم**

- مرورگر منابع را به ترتیب نوشته‌شده بررسی می‌کند.
    
- اولین منبع قابل استفاده انتخاب می‌شود.
    
- استفاده از `type` به مرورگر کمک می‌کند نوع فایل را تشخیص دهد.
    
- بهتر است برای سازگاری بیشتر از چند منبع مناسب استفاده کنیم.
    
- متن داخل `<video>` برای مرورگرهایی است که عنصر Video را پشتیبانی نمی‌کنند.
    

## **8. عنصر Audio در HTML**

عنصر `<audio>` برای پخش فایل‌های صوتی در صفحات وب استفاده می‌شود.

با استفاده از این عنصر می‌توانیم موسیقی، پادکست، فایل‌های آموزشی و سایر صداها را در صفحه قرار دهیم.

### **Syntax**

```
<audio src="music.mp3"></audio>
```

مانند عنصر Video، برای نمایش کنترل‌های پخش باید از ویژگی `controls` استفاده کنیم.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Audio</title>
</head>
<body>

    <h1>My Audio</h1>

    <audio src="music.mp3" controls>
    </audio>

</body>
</html>
```

### **توضیح**

```
<audio src="music.mp3" controls>
</audio>
```

- `audio`: ایجاد پخش‌کننده صوتی
    
- `src`: مشخص کردن مسیر فایل صوتی
    
- `controls`: نمایش کنترل‌های پخش
    

کنترل‌های صوتی معمولاً شامل موارد زیر هستند:

- Play
    
- Pause
    
- Volume
    
- Seek
    
- تنظیم موقعیت پخش
    

## **9. ویژگی‌های مهم عنصر Audio**

عنصر `<audio>` بسیاری از ویژگی‌های عنصر `<video>` را پشتیبانی می‌کند.

### **9.1. ویژگی src**

مسیر فایل صوتی را مشخص می‌کند.

```
<audio src="music.mp3" controls></audio>
```

### **9.2. ویژگی controls**

کنترل‌های پخش صدا را نمایش می‌دهد.

```
<audio src="music.mp3" controls></audio>
```

### **9.3. ویژگی autoplay**

برای تلاش جهت پخش خودکار فایل صوتی استفاده می‌شود.

```
<audio
    src="music.mp3"
    controls
    autoplay>
</audio>
```

**نکته:** مرورگرها معمولاً پخش خودکار صدای دارای Audio را محدود می‌کنند و ممکن است تا زمانی که کاربر تعاملی انجام نداده است، اجازه پخش ندهند.

### **9.4. ویژگی muted**

صدای رسانه را در ابتدا قطع می‌کند.

```
<audio
    src="music.mp3"
    controls
    muted>
</audio>
```

### **9.5. ویژگی loop**

پس از پایان فایل صوتی، آن را دوباره از ابتدا پخش می‌کند.

```
<audio
    src="music.mp3"
    controls
    loop>
</audio>
```

### **9.6. ویژگی preload**

رفتار بارگذاری اولیه فایل صوتی را مشخص می‌کند.

```
<audio
    src="music.mp3"
    controls
    preload="metadata">
</audio>
```

مقادیر آن:

- `none`
    
- `metadata`
    
- `auto`
    

### **تفاوت ویژگی‌های Audio و Video**

|ویژگی|Audio|Video|
|---|---|---|
|`src`|دارد|دارد|
|`controls`|دارد|دارد|
|`autoplay`|دارد|دارد|
|`muted`|دارد|دارد|
|`loop`|دارد|دارد|
|`preload`|دارد|دارد|
|`width`|ندارد|دارد|
|`height`|ندارد|دارد|
|`poster`|ندارد|دارد|

## **10. استفاده از چند منبع صوتی با Source**

درست مانند Video، در Audio نیز می‌توانیم چند منبع صوتی معرفی کنیم.

این کار برای پشتیبانی از فرمت‌های مختلف صوتی کاربرد دارد.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Multiple Audio Sources</title>
</head>
<body>

    <h1>My Audio Player</h1>

    <audio controls>

        <source src="music.mp3" type="audio/mpeg">
        <source src="music.ogg" type="audio/ogg">
        <source src="music.wav" type="audio/wav">

        Your browser does not support HTML audio.

    </audio>

</body>
</html>
```

### **توضیح**

مرورگر منابع را بررسی می‌کند و اولین منبعی را که بتواند پخش کند انتخاب می‌کند.

### **نکات مهم**

- برای فایل MP3 از `audio/mpeg` استفاده می‌کنیم.
    
- برای فایل Ogg از `audio/ogg` استفاده می‌کنیم.
    
- برای فایل WAV از `audio/wav` استفاده می‌کنیم.
    
- بهتر است منابع به ترتیب اولویت قرار بگیرند.
    
- فایل‌های مختلف باید واقعاً محتوای صوتی یکسانی داشته باشند.
    

## **11. عنصر Track و زیرنویس ویدئو**

یکی از امکانات مهم HTML Media، قابلیت افزودن زیرنویس (Captions and Subtitles) به ویدئو است.

برای این کار از عنصر `<track>` استفاده می‌کنیم.

این عنصر اطلاعات متنی زمان‌بندی‌شده را به فایل ویدئویی متصل می‌کند.

### **Syntax**

```
<video controls>

    <source src="movie.mp4" type="video/mp4">

    <track
        src="subtitles.vtt"
        kind="subtitles"
        srclang="en"
        label="English">

</video>
```

### **ویژگی‌های Track**

|ویژگی|توضیح|
|---|---|
|`src`|مسیر فایل زیرنویس|
|`kind`|نوع اطلاعات متنی|
|`srclang`|زبان اطلاعات متنی|
|`label`|عنوان قابل نمایش برای کاربر|
|`default`|مشخص کردن Track پیش‌فرض|

### **انواع kind**

|مقدار|توضیح|
|---|---|
|`subtitles`|زیرنویس ترجمه‌شده یا متنی برای گفت‌وگو|
|`captions`|متن گفت‌وگو همراه با اطلاعات صوتی مهم مانند صداهای محیطی|
|`descriptions`|توضیحات صوتی برای محتوای بصری|
|`chapters`|عنوان فصل‌ها و بخش‌های ویدئو|
|`metadata`|اطلاعات متنی برای استفاده اسکریپت‌ها|

### **مثال**

```
<video width="500" controls>

    <source src="lesson.mp4" type="video/mp4">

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
        label="Persian">

</video>
```

در این مثال دو فایل زیرنویس تعریف شده است.

- فایل اول برای زبان انگلیسی است.
    
- فایل دوم برای زبان فارسی است.
    
- با ویژگی `default` زیرنویس انگلیسی به‌عنوان گزینه پیش‌فرض معرفی شده است.
    

### **فایل VTT چیست؟**

VTT مخفف Web Video Text Tracks است.

این فایل برای ذخیره متن‌های زمان‌بندی‌شده مربوط به ویدئو استفاده می‌شود.

پسوند آن:

```
.vtt
```

### **ساختار یک فایل VTT**

برای مثال فایلی با نام `persian.vtt` ایجاد می‌کنیم:

```
WEBVTT

00:00:01.000 --> 00:00:04.000
سلام، به دوره آموزشی HTML خوش آمدید.

00:00:04.500 --> 00:00:08.000
در این قسمت با عناصر رسانه‌ای آشنا می‌شویم.

00:00:08.500 --> 00:00:12.000
اکنون به سراغ عنصر Video می‌رویم.
```

در این فایل:

- `WEBVTT` مشخص‌کننده فرمت فایل است.
    
- زمان شروع و پایان هر بخش مشخص شده است.
    
- متن زیرنویس در بازه زمانی تعیین‌شده نمایش داده می‌شود.
    

### **تفاوت Subtitles و Captions**

|ویژگی|Subtitles|Captions|
|---|---|---|
|هدف اصلی|نمایش گفت‌وگوها|نمایش گفت‌وگو و اطلاعات صوتی|
|ترجمه زبان|معمولاً بله|ممکن است|
|صداهای محیطی|معمولاً خیر|بله|
|کاربرد دسترس‌پذیری|کمک به فهم گفت‌وگو|کمک به افراد ناشنوا و کم‌شنوا|

**نکته:** وجود زیرنویس و Captions باعث می‌شود محتوای ویدئو برای افراد بیشتری قابل استفاده باشد.

## **12. کنترل رسانه با JavaScript**

عناصر `<audio>` و `<video>` علاوه بر کنترل‌های پیش‌فرض مرورگر، از طریق JavaScript نیز قابل مدیریت هستند.

این موضوع به ما اجازه می‌دهد پخش‌کننده‌های سفارشی ایجاد کنیم.

### **متدهای مهم رسانه‌ای**

|متد|کاربرد|
|---|---|
|`play()`|شروع پخش|
|`pause()`|توقف موقت پخش|
|`load()`|بارگذاری مجدد منابع رسانه|

### **ویژگی‌های مهم رسانه‌ای**

|ویژگی|کاربرد|
|---|---|
|`currentTime`|زمان فعلی پخش برحسب ثانیه|
|`duration`|مدت‌زمان کل رسانه|
|`paused`|مشخص می‌کند رسانه متوقف است یا خیر|
|`ended`|مشخص می‌کند پخش به پایان رسیده است یا خیر|
|`volume`|میزان صدا|
|`muted`|وضعیت قطع بودن صدا|
|`playbackRate`|سرعت پخش|
|`currentSrc`|آدرس منبع انتخاب‌شده|
|`readyState`|وضعیت آماده بودن رسانه|

### **مثال: Play و Pause**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Custom Audio Player</title>
</head>
<body>

    <audio id="myAudio" src="music.mp3"></audio>

    <button onclick="playAudio()">Play</button>
    <button onclick="pauseAudio()">Pause</button>

    <script>
        const audio = document.getElementById("myAudio");

        function playAudio() {
            audio.play();
        }

        function pauseAudio() {
            audio.pause();
        }
    </script>

</body>
</html>
```

### **توضیح**

```
audio.play();
```

پخش فایل صوتی را آغاز می‌کند.

```
audio.pause();
```

پخش را به‌صورت موقت متوقف می‌کند.

**نکته:** متد `play()` یک Promise برمی‌گرداند. ممکن است مرورگر به دلایل امنیتی یا شرایط بارگذاری اجازه پخش ندهد؛ بنابراین در پروژه‌های واقعی بهتر است خطاهای احتمالی آن مدیریت شوند.

### **مثال: تغییر زمان پخش**

```
<audio id="myAudio" src="music.mp3" controls></audio>

<button onclick="skipAudio()">Skip 10 Seconds</button>

<script>
    const audio = document.getElementById("myAudio");

    function skipAudio() {
        audio.currentTime += 10;
    }
</script>
```

با کلیک روی دکمه، زمان پخش به اندازه `10` ثانیه جلو می‌رود.

### **مثال: تغییر سرعت پخش**

```
<video id="myVideo" src="movie.mp4" controls width="500"></video>

<button onclick="changeSpeed()">Change Speed</button>

<script>
    const video = document.getElementById("myVideo");

    function changeSpeed() {
        video.playbackRate = 2;
    }
</script>
```

در این مثال سرعت پخش ویدئو دو برابر می‌شود.

### **مثال: تنظیم صدا**

```
<audio id="myAudio" src="music.mp3" controls></audio>

<button onclick="muteAudio()">Mute</button>

<script>
    const audio = document.getElementById("myAudio");

    function muteAudio() {
        audio.muted = true;
    }
</script>
```

در این مثال صدای فایل صوتی قطع می‌شود.

## **13. رویدادهای مهم Audio و Video**

عناصر رسانه‌ای HTML رویدادهای مختلفی دارند که می‌توانیم با JavaScript به آن‌ها واکنش نشان دهیم.

### **رویدادهای مهم**

|Event|توضیح|
|---|---|
|`play`|زمانی که پخش آغاز می‌شود|
|`pause`|زمانی که پخش متوقف می‌شود|
|`ended`|زمانی که پخش به پایان می‌رسد|
|`timeupdate`|زمانی که موقعیت پخش تغییر می‌کند|
|`volumechange`|زمانی که میزان صدا یا وضعیت Mute تغییر می‌کند|
|`loadedmetadata`|زمانی که اطلاعات اولیه رسانه بارگذاری می‌شود|
|`canplay`|زمانی که رسانه برای شروع پخش آماده است|
|`waiting`|زمانی که پخش به دلیل آماده نبودن داده متوقف می‌شود|
|`error`|زمانی که خطایی در بارگذاری یا پخش رخ می‌دهد|

### **مثال: تشخیص پایان ویدئو**

```
<video id="myVideo" src="movie.mp4" controls width="500"></video>

<script>
    const video = document.getElementById("myVideo");

    video.addEventListener("ended", function () {
        alert("Video Finished!");
    });
</script>
```

وقتی ویدئو به پایان برسد، پیام نمایش داده می‌شود.

### **مثال: نمایش زمان فعلی پخش**

```
<audio id="myAudio" src="music.mp3" controls></audio>

<p id="time">Current Time: 0</p>

<script>
    const audio = document.getElementById("myAudio");
    const time = document.getElementById("time");

    audio.addEventListener("timeupdate", function () {
        time.textContent = "Current Time: " +
            Math.floor(audio.currentTime);
    });
</script>
```

در این مثال زمان فعلی پخش به‌صورت زنده نمایش داده می‌شود.

## **14. ساختار پوشه‌ها برای پروژه‌های رسانه‌ای**

در پروژه‌های واقعی بهتر است فایل‌های رسانه‌ای را در پوشه‌های جداگانه نگهداری کنیم.

برای مثال:

```
my-website/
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
│   ├── lesson.mp4
│   └── lesson.webm
│
├── audio/
│   ├── music.mp3
│   └── podcast.ogg
│
└── subtitles/
    ├── english.vtt
    └── persian.vtt
```

### **استفاده از فایل‌ها**

```
<video controls width="500">

    <source src="videos/lesson.mp4" type="video/mp4">
    <source src="videos/lesson.webm" type="video/webm">

    <track
        src="subtitles/english.vtt"
        kind="subtitles"
        srclang="en"
        label="English">

</video>
```

```
<audio controls>

    <source src="audio/music.mp3" type="audio/mpeg">
    <source src="audio/podcast.ogg" type="audio/ogg">

</audio>
```

### **نکته**

مسیر فایل‌ها باید نسبت به محل فایل HTML به‌درستی مشخص شود.

برای مثال اگر فایل HTML در پوشه اصلی باشد، مسیر `videos/lesson.mp4` به پوشه `videos` اشاره می‌کند.

## **15. نکات مهم Performance و بهینه‌سازی رسانه‌ها**

فایل‌های ویدئویی و صوتی ممکن است حجم زیادی داشته باشند؛ بنابراین مدیریت صحیح آن‌ها برای عملکرد وب‌سایت اهمیت دارد.

### **نکات مهم**

**1. انتخاب فرمت مناسب**

از فرمت‌هایی استفاده کنید که مرورگرهای هدف از آن‌ها پشتیبانی می‌کنند.

**2. فشرده‌سازی رسانه‌ها**

با کاهش حجم فایل می‌توان سرعت بارگذاری صفحه را بهبود داد.

**3. استفاده از preload مناسب**

برای رسانه‌هایی که کاربر ممکن است هرگز پخش نکند، می‌توان از `preload="none"` استفاده کرد.

```
<video src="movie.mp4" controls preload="none"></video>
```

**4. تعیین poster برای ویدئو**

استفاده از تصویر پیش‌نمایش می‌تواند ظاهر صفحه را بهتر کند.

```
<video
    src="movie.mp4"
    controls
    poster="thumbnail.jpg">
</video>
```

**5. استفاده از چند منبع مناسب**

با معرفی چند منبع می‌توان سازگاری رسانه را در مرورگرهای مختلف افزایش داد.

**6. جلوگیری از پخش خودکار غیرضروری**

پخش خودکار ممکن است تجربه کاربری را مختل کند و مصرف منابع دستگاه را افزایش دهد.

**7. استفاده از ابعاد مناسب**

ابعاد ویدئو باید با فضای طراحی صفحه هماهنگ باشد.

**8. استفاده از Lazy Loading برای ویدئوهای غیرضروری**

برای ویدئوهایی که پایین‌تر از بخش قابل مشاهده صفحه قرار دارند، می‌توان با JavaScript بارگذاری منبع آن‌ها را تا زمان نیاز به تأخیر انداخت.

## **16. دسترس‌پذیری در HTML Media**

دسترس‌پذیری (Accessibility) به معنی طراحی وب‌سایت به شکلی است که افراد با توانایی‌ها و شرایط مختلف بتوانند از آن استفاده کنند.

رسانه‌ها نیز باید برای کاربران دارای محدودیت‌های شنوایی یا بینایی قابل استفاده باشند.

### **نکات مهم دسترس‌پذیری**

- برای ویدئوهای دارای گفت‌وگو از زیرنویس استفاده کنید.
    
- برای محتوای صوتی، متن جایگزین (Transcript) ارائه دهید.
    
- برای ویدئوهای آموزشی مهم، توضیحات صوتی یا متنی در نظر بگیرید.
    
- کنترل‌های پخش باید با صفحه‌کلید قابل استفاده باشند.
    
- از پخش خودکار صدای ناخواسته خودداری کنید.
    
- برای محتوای مهم صرفاً به تصویر یا صدا وابسته نباشید.
    

### **مثال: ویدئو همراه زیرنویس**

```
<video controls width="600">

    <source src="lesson.mp4" type="video/mp4">

    <track
        src="captions.vtt"
        kind="captions"
        srclang="en"
        label="English"
        default>

    Your browser does not support HTML video.

</video>
```

### **مثال: متن جایگزین برای فایل صوتی**

```
<section>

    <h2>HTML Audio Lesson</h2>

    <audio controls>
        <source src="lesson.mp3" type="audio/mpeg">
    </audio>

    <details>
        <summary>View Audio Transcript</summary>

        <p>
            In this lesson, we learn about HTML media elements.
        </p>

    </details>

</section>
```

در این مثال کاربر می‌تواند متن محتوای صوتی را نیز مشاهده کند.

## **17. تفاوت Video و Audio**

|ویژگی|Video|Audio|
|---|---|---|
|عنصر HTML|`<video>`|`<audio>`|
|کاربرد|پخش تصویر متحرک و صدا|پخش صدا|
|نمایش تصویر|دارد|ندارد|
|ویژگی controls|دارد|دارد|
|ویژگی autoplay|دارد|دارد|
|ویژگی muted|دارد|دارد|
|ویژگی loop|دارد|دارد|
|ویژگی preload|دارد|دارد|
|ویژگی poster|دارد|ندارد|
|ویژگی width|دارد|ندارد|
|ویژگی height|دارد|ندارد|
|عنصر source|پشتیبانی می‌کند|پشتیبانی می‌کند|
|عنصر track|پشتیبانی می‌کند|به شکل معمول برای Audio استفاده نمی‌شود|

## **18. جدول مرجع عناصر و ویژگی‌های HTML Media**

### **عناصر**

|عنصر|کاربرد|
|---|---|
|`<video>`|پخش ویدئو|
|`<audio>`|پخش صوت|
|`<source>`|معرفی منابع مختلف رسانه‌ای|
|`<track>`|افزودن اطلاعات متنی زمان‌بندی‌شده|

### **ویژگی‌های Video و Audio**

|ویژگی|کاربرد|
|---|---|
|`src`|مسیر فایل رسانه‌ای|
|`controls`|نمایش کنترل‌های پخش|
|`autoplay`|تلاش برای پخش خودکار|
|`muted`|قطع صدای اولیه|
|`loop`|تکرار پخش|
|`preload`|تعیین راهنمای بارگذاری اولیه|

### **ویژگی‌های اختصاصی Video**

|ویژگی|کاربرد|
|---|---|
|`width`|عرض ویدئو|
|`height`|ارتفاع ویدئو|
|`poster`|تصویر پیش‌نمایش|

### **ویژگی‌های Source**

|ویژگی|کاربرد|
|---|---|
|`src`|آدرس فایل|
|`type`|MIME Type فایل|

### **ویژگی‌های Track**

|ویژگی|کاربرد|
|---|---|
|`src`|مسیر فایل VTT|
|`kind`|نوع اطلاعات متنی|
|`srclang`|زبان|
|`label`|عنوان قابل نمایش|
|`default`|انتخاب پیش‌فرض|

## **19. اشتباهات رایج**

### **اشتباه 1: فراموش کردن controls**

کد:

```
<video src="movie.mp4"></video>
```

مشکل: کنترل‌های پیش‌فرض پخش نمایش داده نمی‌شوند.

کد بهتر:

```
<video src="movie.mp4" controls></video>
```

### **اشتباه 2: استفاده از مسیر اشتباه**

کد:

```
<video src="movie.mp4" controls></video>
```

در صورتی که فایل در پوشه `videos` قرار داشته باشد، مرورگر نمی‌تواند آن را از مسیر مشخص‌شده پیدا کند.

کد صحیح:

```
<video src="videos/movie.mp4" controls></video>
```

### **اشتباه 3: استفاده نکردن از type در Source**

کد ناقص:

```
<video controls>

    <source src="movie.mp4">

</video>
```

کد بهتر:

```
<video controls>

    <source
        src="movie.mp4"
        type="video/mp4">

</video>
```

### **اشتباه 4: استفاده از autoplay بدون muted**

```
<video src="movie.mp4" controls autoplay></video>
```

ممکن است مرورگر اجازه پخش خودکار را ندهد.

برای ویدئوهای خودکار و بی‌صدا:

```
<video
    src="movie.mp4"
    controls
    autoplay
    muted>
</video>
```

### **اشتباه 5: فراموش کردن فرمت فایل VTT**

کد اشتباه:

```
<track src="subtitles.txt" kind="subtitles">
```

برای زیرنویس استاندارد HTML از فایل WebVTT استفاده می‌کنیم.

کد صحیح:

```
<track
    src="subtitles.vtt"
    kind="subtitles"
    srclang="en"
    label="English">
```

### **اشتباه 6: نادیده گرفتن نسبت تصویر**

اگر عرض و ارتفاع ویدئو را بدون توجه به نسبت تصویر اصلی تعیین کنیم، ممکن است تصویر کشیده شود.

کد بهتر:

```
<video
    src="movie.mp4"
    controls
    style="width: 100%; height: auto;">
</video>
```

### **اشتباه 7: استفاده از نام فایل به‌جای MIME Type**

کد اشتباه:

```
<source src="music.mp3" type="video/mp4">
```

کد صحیح:

```
<source src="music.mp3" type="audio/mpeg">
```

نوع MIME باید با نوع واقعی فایل هماهنگ باشد.

## **20. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Multimedia|چندرسانه‌ای|
|Media|رسانه|
|Video|ویدئو|
|Audio|صوت|
|Media Player|پخش‌کننده رسانه|
|Video Player|پخش‌کننده ویدئو|
|Audio Player|پخش‌کننده صوت|
|Codec|کدک|
|Encoding|کدگذاری|
|Decoding|رمزگشایی یا بازگشایی کد|
|Compression|فشرده‌سازی|
|File Extension|پسوند فایل|
|MIME Type|نوع رسانه‌ای فایل|
|Source|منبع|
|Track|مسیر اطلاعات متنی رسانه|
|Subtitle|زیرنویس|
|Caption|متن گفت‌وگو و اطلاعات صوتی|
|Transcript|متن کامل محتوای صوتی یا ویدئویی|
|Poster|تصویر پیش‌نمایش|
|Autoplay|پخش خودکار|
|Loop|تکرار|
|Muted|بی‌صدا|
|Preload|بارگذاری اولیه|
|Playback|پخش|
|Playback Rate|سرعت پخش|
|Current Time|زمان فعلی پخش|
|Duration|مدت‌زمان|
|Accessibility|دسترس‌پذیری|
|WebVTT|قالب متن زمان‌بندی‌شده ویدئو|

## **21. تمرین‌های عملی**

### **تمرین 1: ساخت Video Player**

یک صفحه HTML بسازید که دارای ویژگی‌های زیر باشد:

- یک ویدئو با نام `lesson.mp4` نمایش دهد.
    
- عرض آن `600` پیکسل باشد.
    
- کنترل‌های پخش فعال باشند.
    
- تصویر پیش‌نمایش `thumbnail.jpg` باشد.
    

### **تمرین 2: ساخت Audio Player**

یک فایل صوتی با نام `podcast.mp3` را در صفحه قرار دهید.

شرایط:

- کنترل‌های پخش فعال باشند.
    
- فایل پس از پایان به‌صورت خودکار تکرار شود.
    
- فایل از ابتدا بی‌صدا باشد.
    

### **تمرین 3: چند منبع ویدئویی**

یک Video Player ایجاد کنید که سه منبع زیر را داشته باشد:

- `movie.mp4`
    
- `movie.webm`
    
- `movie.ogg`
    

برای هر منبع MIME Type صحیح مشخص کنید.

### **تمرین 4: افزودن زیرنویس**

به ویدئوی تمرین اول یک فایل زیرنویس با نام `persian.vtt` اضافه کنید.

شرایط:

- نوع Track برابر `subtitles` باشد.
    
- زبان فارسی باشد.
    
- عنوان آن `Persian` باشد.
    
- به‌عنوان زیرنویس پیش‌فرض انتخاب شود.
    

### **تمرین 5: کنترل با JavaScript**

یک Audio Player بسازید که سه دکمه داشته باشد:

- Play برای شروع پخش
    
- Pause برای توقف موقت
    
- Mute برای قطع صدا
    

تمام دکمه‌ها باید با JavaScript کار کنند.

## **22. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Player</title>
</head>
<body>

    <video
        width="600"
        controls
        poster="thumbnail.jpg">

        <source
            src="lesson.mp4"
            type="video/mp4">

        Your browser does not support HTML video.

    </video>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<audio controls loop muted>

    <source
        src="podcast.mp3"
        type="audio/mpeg">

    Your browser does not support HTML audio.

</audio>
```

### **پاسخ تمرین 3**

```
<video width="600" controls>

    <source src="movie.mp4" type="video/mp4">

    <source src="movie.webm" type="video/webm">

    <source src="movie.ogg" type="video/ogg">

    Your browser does not support HTML video.

</video>
```

### **پاسخ تمرین 4**

```
<video width="600" controls>

    <source
        src="lesson.mp4"
        type="video/mp4">

    <track
        src="persian.vtt"
        kind="subtitles"
        srclang="fa"
        label="Persian"
        default>

</video>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Custom Audio Player</title>
</head>
<body>

    <audio id="myAudio" src="music.mp3"></audio>

    <button onclick="playAudio()">Play</button>

    <button onclick="pauseAudio()">Pause</button>

    <button onclick="muteAudio()">Mute</button>

    <script>
        const audio = document.getElementById("myAudio");

        function playAudio() {
            audio.play();
        }

        function pauseAudio() {
            audio.pause();
        }

        function muteAudio() {
            audio.muted = !audio.muted;
        }
    </script>

</body>
</html>
```

## **23. Mini Project: طراحی صفحه پخش رسانه**

در این پروژه یک صفحه ساده برای پخش ویدئو و فایل صوتی طراحی می‌کنیم.

### **امکانات پروژه**

- نمایش عنوان صفحه
    
- ایجاد Video Player
    
- پشتیبانی از چند فرمت ویدئویی
    
- نمایش تصویر پیش‌نمایش
    
- افزودن زیرنویس
    
- ایجاد Audio Player
    
- افزودن دکمه‌های کنترل صوتی
    
- نمایش مدت‌زمان ویدئو
    
- طراحی واکنش‌گرا
    

### **ساختار فایل‌ها**

```
media-project/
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
│   ├── lesson.mp4
│   └── lesson.webm
│
├── audio/
│   └── podcast.mp3
│
├── images/
│   └── thumbnail.jpg
│
└── subtitles/
    └── persian.vtt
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

    <title>Media Player</title>

    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <main class="container">

        <h1>My Media Center</h1>

        <!-- Video Section -->

        <section class="media-section">

            <h2>Video Lesson</h2>

            <video
                id="myVideo"
                controls
                poster="images/thumbnail.jpg">

                <source
                    src="videos/lesson.mp4"
                    type="video/mp4">

                <source
                    src="videos/lesson.webm"
                    type="video/webm">

                <track
                    src="subtitles/persian.vtt"
                    kind="subtitles"
                    srclang="fa"
                    label="Persian"
                    default>

                Your browser does not support HTML video.

            </video>

            <p id="videoTime">
                Duration: Loading...
            </p>

        </section>

        <!-- Audio Section -->

        <section class="media-section">

            <h2>Podcast</h2>

            <audio id="myAudio" controls>

                <source
                    src="audio/podcast.mp3"
                    type="audio/mpeg">

                Your browser does not support HTML audio.

            </audio>

            <div class="audio-controls">

                <button id="playBtn">
                    Play
                </button>

                <button id="pauseBtn">
                    Pause
                </button>

                <button id="muteBtn">
                    Mute
                </button>

            </div>

        </section>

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
}

h1 {
    text-align: center;
    color: #1e293b;
}

.media-section {
    background: white;
    padding: 20px;
    margin-bottom: 25px;
    border-radius: 12px;
}

video,
audio {
    width: 100%;
}

video {
    display: block;
    height: auto;
}

.audio-controls {
    display: flex;
    gap: 10px;
    margin-top: 15px;
}

button {
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    background: #2563eb;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #1d4ed8;
}

@media (max-width: 600px) {
    body {
        padding: 10px;
    }

    .media-section {
        padding: 12px;
    }

    .audio-controls {
        flex-wrap: wrap;
    }
}
```

### **فایل js/script.js**

```
const video = document.getElementById("myVideo");
const audio = document.getElementById("myAudio");

const videoTime = document.getElementById("videoTime");

const playBtn = document.getElementById("playBtn");
const pauseBtn = document.getElementById("pauseBtn");
const muteBtn = document.getElementById("muteBtn");

// Display Video Duration

video.addEventListener("loadedmetadata", function () {

    videoTime.textContent =
        "Duration: " + video.duration.toFixed(2) + " Seconds";

});

// Play Audio

playBtn.addEventListener("click", function () {

    audio.play();

});

// Pause Audio

pauseBtn.addEventListener("click", function () {

    audio.pause();

});

// Toggle Mute

muteBtn.addEventListener("click", function () {

    audio.muted = !audio.muted;

    muteBtn.textContent = audio.muted ? "Unmute" : "Mute";

});
```

### **بررسی بخش‌های پروژه**

**1. ایجاد Video Player**

```
<video id="myVideo" controls poster="images/thumbnail.jpg">
```

یک پخش‌کننده ویدئو ایجاد می‌کند که کنترل‌های استاندارد و تصویر پیش‌نمایش دارد.

**2. معرفی چند منبع**

```
<source src="videos/lesson.mp4" type="video/mp4">
<source src="videos/lesson.webm" type="video/webm">
```

دو منبع برای پشتیبانی از فرمت‌های مختلف معرفی می‌کند.

**3. افزودن زیرنویس**

```
<track
    src="subtitles/persian.vtt"
    kind="subtitles"
    srclang="fa"
    label="Persian"
    default>
```

فایل زیرنویس فارسی را به ویدئو متصل می‌کند.

**4. نمایش مدت‌زمان ویدئو**

```
video.addEventListener("loadedmetadata", function () {

    videoTime.textContent =
        "Duration: " + video.duration.toFixed(2) + " Seconds";

});
```

پس از بارگذاری اطلاعات اولیه ویدئو، مدت‌زمان آن را نمایش می‌دهد.

**5. کنترل پخش صوت**

```
audio.play();
```

پخش صوت را آغاز می‌کند.

```
audio.pause();
```

پخش صوت را متوقف می‌کند.

```
audio.muted = !audio.muted;
```

وضعیت قطع صدا را تغییر می‌دهد.

### **چالش تکمیلی**

پروژه را توسعه دهید و امکانات زیر را اضافه کنید:

- نمایش زمان فعلی ویدئو
    
- نمایش نوار پیشرفت پخش
    
- امکان تغییر سرعت پخش ویدئو
    
- افزودن زیرنویس انگلیسی
    
- افزودن دکمه تکرار صوت
    
- نمایش وضعیت Playing و Paused
    
- اضافه کردن یک لیست از چند فایل صوتی
    

## **24. سوالات ارزیابی**

**سوال 1:** Multimedia به چه معناست؟

**سوال 2:** برای نمایش ویدئو در HTML از چه عنصری استفاده می‌کنیم؟

**سوال 3:** برای پخش فایل صوتی از چه عنصری استفاده می‌کنیم؟

**سوال 4:** ویژگی `controls` چه کاربردی دارد؟

**سوال 5:** تفاوت ویژگی‌های `autoplay` و `loop` چیست؟

**سوال 6:** ویژگی `muted` چه کاری انجام می‌دهد؟

**سوال 7:** ویژگی `poster` در Video چه کاربردی دارد؟

**سوال 8:** تفاوت مقادیر `none` و `metadata` در preload چیست؟

**سوال 9:** چرا از چند عنصر `<source>` در یک Video استفاده می‌کنیم؟

**سوال 10:** MIME Type چیست؟

**سوال 11:** MIME Type صحیح برای MP3 چیست؟

**سوال 12:** عنصر `<track>` چه کاربردی دارد؟

**سوال 13:** فایل WebVTT چیست؟

**سوال 14:** تفاوت Subtitles و Captions چیست؟

**سوال 15:** متد `play()` چه کاری انجام می‌دهد؟

**سوال 16:** متد `pause()` چه کاربردی دارد؟

**سوال 17:** ویژگی `currentTime` چه اطلاعاتی ارائه می‌دهد؟

**سوال 18:** ویژگی `duration` چه چیزی را مشخص می‌کند؟

**سوال 19:** رویداد `ended` چه زمانی اجرا می‌شود؟

**سوال 20:** چرا استفاده از زیرنویس برای دسترس‌پذیری اهمیت دارد؟

## **25. جمع‌بندی فصل**

در این فصل با عناصر رسانه‌ای HTML و روش استفاده از فایل‌های صوتی و تصویری در صفحات وب آشنا شدیم.

مهم‌ترین مفاهیم این فصل:

- Multimedia به محتوای چندرسانه‌ای مانند صوت و ویدئو گفته می‌شود.
    
- عنصر `<video>` برای نمایش و پخش ویدئو استفاده می‌شود.
    
- عنصر `<audio>` برای پخش فایل‌های صوتی استفاده می‌شود.
    
- ویژگی `src` مسیر فایل رسانه‌ای را مشخص می‌کند.
    
- ویژگی `controls` کنترل‌های پخش را نمایش می‌دهد.
    
- ویژگی `autoplay` برای پخش خودکار استفاده می‌شود.
    
- ویژگی `muted` صدای رسانه را قطع می‌کند.
    
- ویژگی `loop` پخش را تکرار می‌کند.
    
- ویژگی `preload` رفتار بارگذاری اولیه را مشخص می‌کند.
    
- ویژگی `poster` تصویر پیش‌نمایش ویدئو را مشخص می‌کند.
    
- عنصر `<source>` امکان معرفی چند منبع رسانه‌ای را فراهم می‌کند.
    
- عنصر `<track>` برای افزودن زیرنویس و اطلاعات متنی زمان‌بندی‌شده استفاده می‌شود.
    
- فایل WebVTT با پسوند `.vtt` برای نگهداری اطلاعات متنی زمان‌بندی‌شده استفاده می‌شود.
    
- JavaScript امکان کنترل پخش رسانه‌ها را فراهم می‌کند.
    
- رویدادهایی مانند `play`، `pause` و `ended` برای مدیریت رفتار رسانه کاربرد دارند.
    
- استفاده از زیرنویس و متن جایگزین باعث افزایش دسترس‌پذیری می‌شود.
    
- انتخاب فرمت مناسب و فشرده‌سازی رسانه‌ها به بهبود عملکرد وب‌سایت کمک می‌کند.
    

**نکته نهایی:** عناصر Media در HTML5 این امکان را فراهم می‌کنند که بدون نیاز به افزونه‌های خارجی، فایل‌های صوتی و تصویری را در صفحات وب مدیریت کنیم. با ترکیب HTML، CSS و JavaScript می‌توانیم پخش‌کننده‌های رسانه‌ای ساده یا کاملاً سفارشی ایجاد کنیم.

---