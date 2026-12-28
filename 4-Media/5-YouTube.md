# **فصل 5: HTML YouTube Videos**

## **1. مقدمه‌ای بر HTML YouTube Videos**

یکی از قابلیت‌های مهم HTML، امکان نمایش ویدئوهای سرویس‌های خارجی در صفحات وب است.

برای مثال، می‌توانیم یک ویدئوی منتشرشده در YouTube را بدون نیاز به دانلود فایل ویدئویی و قرار دادن آن روی سرور خودمان، مستقیماً در صفحه وب نمایش دهیم.

برای این کار از عنصر `<iframe>` استفاده می‌کنیم.

با استفاده از این روش، YouTube ویدئو را در یک پخش‌کننده داخلی در صفحه وب نمایش می‌دهد و کاربر می‌تواند آن را تماشا کند.

### **چرا از YouTube برای نمایش ویدئو استفاده می‌کنیم؟**

- نیازی به ذخیره فایل ویدئویی روی سرور خودمان نداریم.
    
- فضای ذخیره‌سازی سرور مصرف نمی‌شود.
    
- مدیریت پخش ویدئو توسط YouTube انجام می‌شود.
    
- امکان استفاده از امکانات پخش‌کننده YouTube وجود دارد.
    
- می‌توانیم ویدئوها را در وب‌سایت، وبلاگ و صفحات آموزشی نمایش دهیم.
    
- برای نمایش ویدئوهای طولانی، نیازی به پیاده‌سازی سیستم پخش اختصاصی نداریم.
    

### **مفهوم Embed چیست؟**

Embed به معنی جاسازی یا قرار دادن یک محتوای خارجی در صفحه وب است.

برای مثال، زمانی که یک ویدئوی YouTube را در صفحه HTML خود قرار می‌دهیم، در واقع آن ویدئو را Embed کرده‌ایم.

## **2. آشنایی با عنصر iframe**

عنصر `<iframe>` مخفف Inline Frame است.

این عنصر به ما اجازه می‌دهد یک صفحه وب یا محتوای خارجی را داخل صفحه فعلی نمایش دهیم.

### **Syntax**

```
<iframe src="URL"></iframe>
```

ویژگی `src` آدرس صفحه یا محتوایی را مشخص می‌کند که قرار است داخل iframe نمایش داده شود.

### **مثال ساده**

```
<iframe
    src="https://www.example.com"
    width="600"
    height="400">
</iframe>
```

در این مثال:

- `iframe` یک قاب داخلی در صفحه ایجاد می‌کند.
    
- `src` آدرس محتوای خارجی را مشخص می‌کند.
    
- `width` عرض قاب را تعیین می‌کند.
    
- `height` ارتفاع قاب را تعیین می‌کند.
    

### **استفاده از iframe برای YouTube**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

در این مثال یک ویدئوی YouTube داخل صفحه نمایش داده می‌شود.

**نکته:** هر وب‌سایتی اجازه نمایش محتوای خود در iframe را نمی‌دهد. این موضوع به تنظیمات امنیتی و سیاست‌های همان وب‌سایت بستگی دارد.

## **3. نحوه قرار دادن ویدئوی YouTube در صفحه HTML**

برای قرار دادن یک ویدئوی YouTube در صفحه وب، مراحل زیر را انجام می‌دهیم:

1. ویدئوی موردنظر را در YouTube باز کنید.
    
2. شناسه ویدئو (Video ID) را پیدا کنید.
    
3. آدرس Embed مربوط به YouTube را بسازید.
    
4. یک عنصر `<iframe>` در HTML قرار دهید.
    
5. آدرس Embed را در ویژگی `src` قرار دهید.
    
6. با استفاده از ویژگی‌های `width` و `height` ابعاد پخش‌کننده را مشخص کنید.
    

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>YouTube Video</title>
</head>
<body>

    <h1>My YouTube Video</h1>

    <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/tgbNymZ7vqY">
    </iframe>

</body>
</html>
```

### **بررسی کد**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

- `iframe`: ایجاد قاب نمایش ویدئو
    
- `width="560"`: تعیین عرض پخش‌کننده
    
- `height="315"`: تعیین ارتفاع پخش‌کننده
    
- `src`: مشخص کردن آدرس ویدئوی YouTube
    

**نکته:** ابعاد `560 × 315` نسبت تصویر 16:9 دارد که یکی از نسبت‌های رایج برای نمایش ویدئو است.

## **4. آشنایی با YouTube Video ID**

هر ویدئوی YouTube دارای یک شناسه منحصربه‌فرد به نام Video ID است.

این شناسه برای مشخص کردن ویدئوی موردنظر در آدرس Embed استفاده می‌شود.

### **مثال یک آدرس YouTube**

```
https://www.youtube.com/watch?v=tgbNymZ7vqY
```

در این آدرس:

```
tgbNymZ7vqY
```

شناسه ویدئو است.

### **ساخت آدرس Embed**

برای ساخت آدرس Embed، از ساختار زیر استفاده می‌کنیم:

```
https://www.youtube.com/embed/VIDEO_ID
```

برای مثال:

```
https://www.youtube.com/embed/tgbNymZ7vqY
```

### **مقایسه Watch و Embed**

|نوع آدرس|ساختار|کاربرد|
|---|---|---|
|Watch|`youtube.com/watch?v=ID`|مشاهده ویدئو در وب‌سایت YouTube|
|Embed|`youtube.com/embed/ID`|نمایش ویدئو در iframe|

### **مثال**

آدرس معمولی:

```
https://www.youtube.com/watch?v=tgbNymZ7vqY
```

آدرس Embed:

```
https://www.youtube.com/embed/tgbNymZ7vqY
```

**نکته:** نمی‌توانیم همیشه آدرس معمولی YouTube را مستقیماً در iframe قرار دهیم. برای جاسازی ویدئو باید از آدرس مخصوص Embed استفاده کنیم.

## **5. روش‌های پیدا کردن Video ID**

برای پیدا کردن شناسه ویدئو چند روش وجود دارد.

### **روش اول: استخراج از آدرس ویدئو**

فرض کنید آدرس ویدئو به شکل زیر باشد:

```
https://www.youtube.com/watch?v=ABC123XYZ
```

مقدار بعد از `v=` شناسه ویدئو است:

```
ABC123XYZ
```

### **روش دوم: استفاده از Share**

در صفحه ویدئوی YouTube:

1. روی دکمه Share کلیک کنید.
    
2. لینک اشتراک‌گذاری را کپی کنید.
    
3. شناسه ویدئو را از لینک استخراج کنید.
    

برای مثال:

```
https://youtu.be/ABC123XYZ
```

در این آدرس، بخش بعد از `/` شناسه ویدئو است.

### **روش سوم: استفاده از Embed**

در صفحه ویدئوی YouTube:

1. روی Share کلیک کنید.
    
2. گزینه Embed را انتخاب کنید.
    
3. کد HTML نمایش داده‌شده را کپی کنید.
    
4. کد را در صفحه HTML خود قرار دهید.
    

این روش معمولاً ساده‌ترین راه برای دریافت کد آماده Embed است.

## **6. ویژگی‌های اصلی iframe برای YouTube**

عنصر `<iframe>` دارای ویژگی‌های مختلفی است که می‌توانند نحوه نمایش محتوای خارجی را کنترل کنند.

### **6.1. ویژگی src**

ویژگی `src` آدرس ویدئوی YouTube را مشخص می‌کند.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

این ویژگی مهم‌ترین بخش برای نمایش ویدئو است.

### **6.2. ویژگی width**

عرض iframe را مشخص می‌کند.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    width="560">
</iframe>
```

مقدار این ویژگی می‌تواند بر حسب پیکسل باشد.

### **6.3. ویژگی height**

ارتفاع iframe را مشخص می‌کند.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    width="560"
    height="315">
</iframe>
```

### **6.4. ویژگی title**

برای iframe بهتر است ویژگی `title` را تعریف کنیم.

این ویژگی توضیحی درباره محتوای iframe ارائه می‌دهد و برای فناوری‌های کمکی مانند Screen Reader مفید است.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    width="560"
    height="315"
    title="HTML Tutorial Video">
</iframe>
```

### **6.5. ویژگی allow**

ویژگی `allow` مشخص می‌کند iframe به چه قابلیت‌هایی از مرورگر اجازه دسترسی داشته باشد.

برای مثال:

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture">
</iframe>
```

در این مثال چند قابلیت مرورگر برای محتوای داخل iframe مجاز شده‌اند.

### **6.6. ویژگی allowfullscreen**

این ویژگی امکان نمایش تمام‌صفحه (Fullscreen) را برای iframe فراهم می‌کند.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    allowfullscreen>
</iframe>
```

### **جدول ویژگی‌های مهم iframe**

|ویژگی|کاربرد|
|---|---|
|`src`|آدرس محتوای خارجی|
|`width`|عرض iframe|
|`height`|ارتفاع iframe|
|`title`|توضیح محتوای iframe|
|`allow`|تعیین قابلیت‌های مجاز|
|`allowfullscreen`|اجازه نمایش تمام‌صفحه|
|`loading`|تعیین نحوه بارگذاری iframe|
|`referrerpolicy`|تعیین سیاست ارسال Referrer|
|`sandbox`|محدود کردن قابلیت‌های محتوای داخلی|

## **7. YouTube Autoplay**

ویژگی Autoplay در YouTube به ما اجازه می‌دهد درخواست پخش خودکار ویدئو را ارسال کنیم.

برای فعال کردن این قابلیت، باید پارامتر زیر را به آدرس Embed اضافه کنیم:

```
autoplay=1
```

### **مثال**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1">
</iframe>
```

در این مثال درخواست می‌کنیم ویدئو به‌صورت خودکار پخش شود.

### **مقادیر Autoplay**

|مقدار|توضیح|
|---|---|
|`autoplay=0`|پخش خودکار غیرفعال|
|`autoplay=1`|درخواست پخش خودکار|

### **محدودیت Autoplay**

مرورگرهای مدرن برای جلوگیری از پخش ناخواسته رسانه، محدودیت‌هایی دارند.

به همین دلیل ممکن است درخواست Autoplay همراه با صدا اجرا نشود.

یکی از روش‌های رایج، ترکیب Autoplay با Mute است.

## **8. YouTube Autoplay + Mute**

برای درخواست پخش خودکار ویدئو به‌صورت بی‌صدا، می‌توانیم از دو پارامتر استفاده کنیم:

```
autoplay=1&mute=1
```

### **مثال**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1">
</iframe>
```

در این مثال:

- `autoplay=1`: درخواست پخش خودکار
    
- `mute=1`: شروع پخش به‌صورت بی‌صدا
    

### **چرا از Mute استفاده می‌کنیم؟**

پخش خودکار ویدئو همراه با صدا ممکن است برای کاربر آزاردهنده باشد.

همچنین مرورگرها معمولاً برای پخش خودکار رسانه‌های دارای صدا محدودیت بیشتری اعمال می‌کنند.

### **ترکیب چند پارامتر**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1&controls=1">
</iframe>
```

در این مثال:

- ویدئو درخواست پخش خودکار دارد.
    
- صدا در ابتدا قطع است.
    
- کنترل‌های پخش نمایش داده می‌شوند.
    

**نکته:** `autoplay=1` یک درخواست است و تضمین نمی‌کند که ویدئو در تمام مرورگرها و شرایط حتماً خودکار پخش شود.

## **9. YouTube Playlist**

Playlist به مجموعه‌ای از ویدئوها گفته می‌شود که می‌توانند به‌ترتیب پخش شوند.

YouTube امکان نمایش Playlist در iframe را فراهم می‌کند.

برای معرفی یک Playlist از پارامتر زیر استفاده می‌کنیم:

```
list=PLAYLIST_ID
```

### **مثال**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/videoseries?list=PLAYLIST_ID">
</iframe>
```

در این مثال:

- `videoseries` برای نمایش یک مجموعه ویدئویی استفاده می‌شود.
    
- `list` شناسه Playlist را مشخص می‌کند.
    

### **استفاده از چند Video ID**

در برخی حالت‌ها می‌توانیم فهرستی از شناسه ویدئوها را با جداکننده کاما معرفی کنیم.

پارامتر `playlist` نیز در تنظیمات پخش YouTube کاربرد دارد.

برای مثال:

```
playlist=VIDEO_ID_1,VIDEO_ID_2,VIDEO_ID_3
```

**نکته:** پارامتر `playlist` با `list` یکسان نیست. پارامتر `list` برای ارجاع به یک Playlist در YouTube استفاده می‌شود؛ در حالی که `playlist` در تنظیماتی مانند Loop نیز کاربرد دارد.

## **10. YouTube Loop**

ویژگی Loop باعث می‌شود ویدئو پس از پایان دوباره از ابتدا پخش شود.

برای فعال کردن Loop در YouTube باید از پارامتر زیر استفاده کنیم:

```
loop=1
```

اما یک نکته مهم وجود دارد: برای تکرار یک ویدئوی تکی در Embed، باید شناسه همان ویدئو را در پارامتر `playlist` نیز قرار دهیم.

### **مثال**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?playlist=tgbNymZ7vqY&loop=1">
</iframe>
```

در این مثال:

- `loop=1`: تکرار پخش را فعال می‌کند.
    
- `playlist=tgbNymZ7vqY`: شناسه ویدئو را برای تکرار مشخص می‌کند.
    

### **مقادیر Loop**

|مقدار|توضیح|
|---|---|
|`loop=0`|تکرار غیرفعال|
|`loop=1`|تکرار فعال|

### **مثال غیرفعال کردن Loop**

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY?loop=0"
    width="560"
    height="315">
</iframe>
```

**نکته:** برای یک ویدئوی تکی، صرفاً قرار دادن `loop=1` کافی نیست؛ باید `playlist` نیز با شناسه همان ویدئو تنظیم شود.

## **11. YouTube Controls**

پارامتر `controls` مشخص می‌کند کنترل‌های پخش‌کننده YouTube نمایش داده شوند یا خیر.

### **مقادیر Controls**

|مقدار|توضیح|
|---|---|
|`controls=0`|کنترل‌های پخش نمایش داده نمی‌شوند|
|`controls=1`|کنترل‌های پخش نمایش داده می‌شوند|

مقدار پیش‌فرض `controls` برابر 1 است.

### **مثال نمایش کنترل‌ها**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?controls=1">
</iframe>
```

### **مثال مخفی کردن کنترل‌ها**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?controls=0">
</iframe>
```

در این حالت کنترل‌های استاندارد پخش‌کننده نمایش داده نمی‌شوند.

**نکته:** مخفی کردن کنترل‌ها به معنی غیرفعال شدن تمام روش‌های کنترل ویدئو نیست. همچنین بهتر است بدون دلیل مشخص کنترل‌های پخش را از کاربر مخفی نکنیم.

## **12. YouTube Player Parameters**

پارامترها (Parameters) تنظیماتی هستند که به انتهای URL مربوط به Embed اضافه می‌شوند.

این پارامترها با علامت `?` شروع می‌شوند و با علامت `&` از یکدیگر جدا می‌شوند.

### **ساختار URL**

```
https://www.youtube.com/embed/VIDEO_ID?PARAMETER_1=VALUE&PARAMETER_2=VALUE
```

### **مثال**

```
https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1&controls=1
```

در این آدرس سه پارامتر تعریف شده است:

- `autoplay=1`
    
- `mute=1`
    
- `controls=1`
    

### **جدول پارامترهای مهم**

|پارامتر|مقدار|کاربرد|
|---|---|---|
|`autoplay`|`0` یا `1`|درخواست پخش خودکار|
|`mute`|`0` یا `1`|قطع یا فعال بودن صدا در شروع|
|`loop`|`0` یا `1`|تکرار پخش|
|`controls`|`0` یا `1`|نمایش کنترل‌ها|
|`playlist`|شناسه ویدئوها|تعیین فهرست پخش|
|`list`|شناسه Playlist|نمایش Playlist|
|`start`|عدد بر حسب ثانیه|تعیین زمان شروع|
|`end`|عدد بر حسب ثانیه|تعیین زمان پایان|

### **مثال ترکیبی**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1&controls=1&start=30">
</iframe>
```

در این مثال:

- پخش خودکار درخواست می‌شود.
    
- صدا در ابتدا قطع است.
    
- کنترل‌ها نمایش داده می‌شوند.
    
- پخش از حدود ثانیه 30 آغاز می‌شود.
    

**نکته:** پشتیبانی و رفتار پارامترها ممکن است با تغییرات YouTube و سیاست‌های مرورگر تغییر کند. برای استفاده حرفه‌ای، باید مستندات جاری YouTube IFrame Player API نیز بررسی شود.

## **13. تعیین زمان شروع و پایان ویدئو**

با استفاده از پارامترهای `start` و `end` می‌توانیم محدوده زمانی موردنظر برای پخش ویدئو را مشخص کنیم.

### **پارامتر Start**

برای تعیین زمان شروع از `start` استفاده می‌کنیم.

مقدار آن بر حسب ثانیه است.

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?start=60">
</iframe>
```

در این مثال پخش از حدود ثانیه 60 آغاز می‌شود.

### **پارامتر End**

برای تعیین زمان پایان از `end` استفاده می‌کنیم.

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?start=30&end=90">
</iframe>
```

در این مثال:

- پخش از حدود ثانیه 30 آغاز می‌شود.
    
- پخش در حدود ثانیه 90 متوقف می‌شود.
    

### **تبدیل زمان به ثانیه**

فرض کنید می‌خواهیم پخش از دقیقه 2 و ثانیه 30 آغاز شود.

فرمول:

\[ TotalSeconds = (Minutes \times 60) + Seconds \]

بنابراین:

\[ (2 \times 60) + 30 = 150 \]

پس می‌توانیم بنویسیم:

```
start=150
```

## **14. طراحی Responsive برای YouTube iframe**

یکی از مشکلات استفاده مستقیم از `width` و `height` این است که ابعاد iframe ممکن است در صفحه‌های کوچک مناسب نباشد.

برای مثال، اگر عرض iframe برابر 560 پیکسل باشد، ممکن است در موبایل از عرض صفحه بزرگ‌تر شود.

برای حل این مشکل از CSS استفاده می‌کنیم.

### **روش اول: استفاده از width: 100%**

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    width="100%"
    height="315"
    title="YouTube Video">
</iframe>
```

در این روش عرض iframe با عرض والد خود هماهنگ می‌شود.

اما ارتفاع ثابت می‌ماند؛ بنابراین ممکن است نسبت تصویر مناسب نباشد.

### **روش دوم: استفاده از aspect-ratio**

ویژگی CSS به نام `aspect-ratio` نسبت عرض به ارتفاع یک عنصر را مشخص می‌کند.

```
<div class="video-container">

    <iframe
        src="https://www.youtube.com/embed/tgbNymZ7vqY"
        title="YouTube Video"
        allowfullscreen>
    </iframe>

</div>
```

```
.video-container {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-container iframe {
    width: 100%;
    height: 100%;
    border: 0;
}
```

در این روش:

- عرض ویدئو با فضای والد هماهنگ می‌شود.
    
- نسبت تصویر همیشه 16:9 باقی می‌ماند.
    
- ارتفاع به‌صورت خودکار بر اساس عرض محاسبه می‌شود.
    

### **روش سوم: استفاده از نسبت تصویر با Padding**

روش قدیمی‌تر برای ایجاد ویدئوی Responsive استفاده از `padding-bottom` است.

```
<div class="video-wrapper">

    <iframe
        src="https://www.youtube.com/embed/tgbNymZ7vqY"
        title="YouTube Video"
        allowfullscreen>
    </iframe>

</div>
```

```
.video-wrapper {
    position: relative;
    width: 100%;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
}

.video-wrapper iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    border: 0;
}
```

عدد `56.25%` از محاسبه زیر به دست می‌آید:

\[ \frac{9}{16} \times 100 = 56.25\% \]

این مقدار برای نسبت تصویر 16:9 استفاده می‌شود.

**نکته:** در پروژه‌های جدید، معمولاً استفاده از `aspect-ratio` ساده‌تر و خواناتر است.

## **15. ویژگی Loading و Lazy Loading**

زمانی که یک صفحه دارای چندین iframe باشد، بارگذاری همه آن‌ها می‌تواند روی سرعت اولیه صفحه تأثیر بگذارد.

برای مدیریت این موضوع می‌توانیم از ویژگی `loading` استفاده کنیم.

### **Lazy Loading چیست؟**

Lazy Loading یا بارگذاری تنبل، روشی است که در آن محتوای موردنیاز صفحه فقط زمانی بارگذاری می‌شود که کاربر به آن نزدیک شود.

### **استفاده از Loading**

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    width="560"
    height="315"
    loading="lazy"
    title="YouTube Video">
</iframe>
```

### **مقادیر Loading**

|مقدار|کاربرد|
|---|---|
|`eager`|بارگذاری بدون تأخیر|
|`lazy`|بارگذاری هنگام نزدیک شدن به محدوده دید|

### **تفاوت Eager و Lazy**

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    loading="eager">
</iframe>
```

در این حالت مرورگر iframe را بدون تأخیر بارگذاری می‌کند.

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    loading="lazy">
</iframe>
```

در این حالت بارگذاری iframe به زمان نیاز کاربر به آن موکول می‌شود.

### **چه زمانی از Lazy Loading استفاده کنیم؟**

- زمانی که چندین ویدئو در صفحه وجود دارد.
    
- زمانی که ویدئو در پایین صفحه قرار دارد.
    
- زمانی که سرعت بارگذاری اولیه صفحه اهمیت زیادی دارد.
    
- زمانی که کاربر ممکن است اصلاً ویدئو را مشاهده نکند.
    

## **16. امنیت iframe و ویژگی Sandbox**

از آنجا که iframe می‌تواند محتوای یک وب‌سایت خارجی را نمایش دهد، باید به مسائل امنیتی توجه کنیم.

یکی از ویژگی‌های مهم iframe، ویژگی `sandbox` است.

این ویژگی محدودیت‌هایی برای محتوای داخل iframe ایجاد می‌کند.

### **مثال**

```
<iframe
    src="https://example.com"
    sandbox>
</iframe>
```

در این حالت محدودیت‌های امنیتی Sandbox اعمال می‌شوند.

### **مقادیر Sandbox**

می‌توانیم با استفاده از مقادیر مختلف، برخی قابلیت‌ها را مجاز کنیم.

|مقدار|کاربرد|
|---|---|
|`allow-scripts`|اجازه اجرای JavaScript|
|`allow-forms`|اجازه ارسال فرم|
|`allow-popups`|اجازه باز کردن پنجره جدید|
|`allow-same-origin`|حفظ Origin واقعی محتوا|
|`allow-downloads`|اجازه دانلود فایل|

### **مثال**

```
<iframe
    src="https://example.com"
    sandbox="allow-scripts allow-forms">
</iframe>
```

در این مثال:

- اجرای Scriptها مجاز است.
    
- ارسال فرم مجاز است.
    
- سایر محدودیت‌های Sandbox همچنان برقرار هستند.
    

**نکته امنیتی مهم:** استفاده از `sandbox` ممکن است عملکرد سرویس‌های خارجی را مختل کند. همچنین ترکیب برخی مجوزها، به‌خصوص `allow-scripts` و `allow-same-origin` برای محتوای غیرقابل اعتماد می‌تواند محدودیت‌های امنیتی Sandbox را به‌شدت کاهش دهد.

برای Embed کردن YouTube بهتر است از کد رسمی و تنظیمات توصیه‌شده آن استفاده کنیم و بدون بررسی، Sandbox را به iframe اضافه نکنیم.

## **17. ویژگی Referrerpolicy**

ویژگی `referrerpolicy` مشخص می‌کند هنگام درخواست محتوای iframe، چه اطلاعاتی از آدرس صفحه مبدأ در هدر Referer ارسال شود.

### **مثال**

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    referrerpolicy="strict-origin-when-cross-origin"
    title="YouTube Video">
</iframe>
```

در این مثال سیاست ارسال Referrer مشخص شده است.

### **مقادیر رایج**

|مقدار|توضیح|
|---|---|
|`no-referrer`|هیچ اطلاعات Referrer ارسال نمی‌شود|
|`origin`|فقط Origin ارسال می‌شود|
|`strict-origin`|Origin فقط در شرایط امن ارسال می‌شود|
|`origin-when-cross-origin`|برای درخواست هم‌مبدأ آدرس کامل و برای درخواست خارجی Origin ارسال می‌شود|
|`strict-origin-when-cross-origin`|سیاست رایج برای کنترل اطلاعات Referrer|

**نکته:** Referrerpolicy با ویژگی `allow` متفاوت است. اولی اطلاعات مبدأ درخواست را مدیریت می‌کند و دومی قابلیت‌های مجاز iframe را مشخص می‌کند.

## **18. تفاوت HTML Video و YouTube Embed**

در HTML5 می‌توانیم از عنصر `<video>` برای پخش مستقیم فایل ویدئویی استفاده کنیم.

اما YouTube Embed روش دیگری برای نمایش ویدئو است.

### **استفاده از HTML Video**

```
<video controls width="560">

    <source
        src="movie.mp4"
        type="video/mp4">

</video>
```

در این روش:

- فایل ویدئویی در اختیار خودمان است.
    
- مرورگر فایل را دریافت و پخش می‌کند.
    
- کنترل‌های استاندارد HTML5 در دسترس هستند.
    
- مدیریت فایل ویدئو بر عهده سرور یا سرویس ذخیره‌سازی ماست.
    

### **استفاده از YouTube Embed**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY"
    title="YouTube Video"
    allowfullscreen>
</iframe>
```

در این روش:

- ویدئو روی زیرساخت YouTube قرار دارد.
    
- پخش توسط YouTube مدیریت می‌شود.
    
- نیازی به میزبانی فایل ویدئو نداریم.
    
- امکانات پخش‌کننده YouTube در اختیار کاربر قرار می‌گیرد.
    

### **مقایسه**

|ویژگی|HTML Video|YouTube Embed|
|---|---|---|
|عنصر اصلی|`<video>`|`<iframe>`|
|محل فایل|سرور یا منبع انتخابی|YouTube|
|کنترل پخش|HTML Media API|YouTube Player|
|مدیریت فایل|بر عهده توسعه‌دهنده|بر عهده YouTube|
|نیاز به فایل محلی یا URL رسانه|بله|خیر|
|وابستگی به سرویس خارجی|در صورت استفاده از سرویس خارجی|بله|
|کنترل کامل ظاهر پخش‌کننده|محدود به قابلیت‌های مرورگر و CSS|محدود به امکانات YouTube|
|مناسب برای|فایل‌های ویدئویی اختصاصی|ویدئوهای منتشرشده در YouTube|

## **19. YouTube IFrame Player API**

تا اینجا یاد گرفتیم که چگونه با استفاده از iframe و پارامترهای URL یک ویدئوی YouTube را نمایش دهیم.

اما اگر بخواهیم کنترل بیشتری روی پخش‌کننده داشته باشیم، می‌توانیم از YouTube IFrame Player API استفاده کنیم.

این API به JavaScript اجازه می‌دهد با پخش‌کننده YouTube ارتباط برقرار کند.

### **کاربردهای YouTube IFrame Player API**

- پخش ویدئو با JavaScript
    
- توقف ویدئو
    
- Pause کردن
    
- تغییر موقعیت پخش
    
- تغییر میزان صدا
    
- بررسی وضعیت پخش
    
- دریافت اطلاعات ویدئو
    
- مدیریت رویدادهای پخش
    

### **ایجاد Player با JavaScript**

```
<div id="player"></div>

<script>

    let player;

    function onYouTubeIframeAPIReady() {

        player = new YT.Player("player", {

            height: "315",

            width: "560",

            videoId: "tgbNymZ7vqY",

            events: {

                onReady: onPlayerReady,

                onStateChange: onPlayerStateChange

            }

        });

    }

    function onPlayerReady(event) {

        console.log("Player Ready");

    }

    function onPlayerStateChange(event) {

        console.log("Player State:", event.data);

    }

</script>

<script src="https://www.youtube.com/iframe_api"></script>
```

### **توضیح کد**

- `YT.Player`: برای ایجاد پخش‌کننده YouTube استفاده می‌شود.
    
- `player`: متغیری برای نگهداری نمونه Player است.
    
- `videoId`: شناسه ویدئوی موردنظر را مشخص می‌کند.
    
- `onReady`: زمانی اجرا می‌شود که Player آماده باشد.
    
- `onStateChange`: هنگام تغییر وضعیت پخش اجرا می‌شود.
    

### **متدهای مهم API**

|متد|کاربرد|
|---|---|
|`playVideo()`|شروع پخش|
|`pauseVideo()`|توقف موقت|
|`stopVideo()`|توقف پخش|
|`seekTo()`|رفتن به زمان مشخص|
|`mute()`|قطع صدا|
|`unMute()`|فعال کردن صدا|
|`setVolume()`|تنظیم میزان صدا|
|`getVolume()`|دریافت میزان صدا|
|`getCurrentTime()`|دریافت زمان فعلی|
|`getDuration()`|دریافت مدت‌زمان|
|`getPlayerState()`|دریافت وضعیت پخش|
|`loadVideoById()`|بارگذاری و پخش ویدئوی دیگر|
|`cueVideoById()`|آماده‌سازی ویدئو بدون شروع فوری پخش|

### **مثال کنترل Player**

```
<div id="player"></div>

<button onclick="playVideo()">
    Play
</button>

<button onclick="pauseVideo()">
    Pause
</button>

<button onclick="muteVideo()">
    Mute
</button>

<button onclick="unmuteVideo()">
    Unmute
</button>

<script>

    let player;

    function onYouTubeIframeAPIReady() {

        player = new YT.Player("player", {

            height: "315",

            width: "560",

            videoId: "tgbNymZ7vqY"

        });

    }

    function playVideo() {

        player.playVideo();

    }

    function pauseVideo() {

        player.pauseVideo();

    }

    function muteVideo() {

        player.mute();

    }

    function unmuteVideo() {

        player.unMute();

    }

</script>

<script src="https://www.youtube.com/iframe_api"></script>
```

**نکته:** متدهای Player زمانی قابل استفاده هستند که API بارگذاری شده و نمونه Player ایجاد شده باشد. بنابراین باید از اجرای آن‌ها پیش از آماده شدن Player جلوگیری کنیم.

## **20. وضعیت‌های پخش در YouTube Player API**

YouTube IFrame Player API دارای وضعیت‌های مختلفی است که می‌توانیم با استفاده از آن‌ها شرایط پخش ویدئو را بررسی کنیم.

### **وضعیت‌های مهم**

|مقدار|نام|توضیح|
|---|---|---|
|`-1`|`UNSTARTED`|پخش هنوز شروع نشده است|
|`0`|`ENDED`|پخش به پایان رسیده است|
|`1`|`PLAYING`|ویدئو در حال پخش است|
|`2`|`PAUSED`|پخش متوقف شده است|
|`3`|`BUFFERING`|ویدئو در حال دریافت داده است|
|`5`|`CUED`|ویدئو آماده پخش است اما هنوز شروع نشده است|

### **مثال**

```
function onPlayerStateChange(event) {

    if (event.data === YT.PlayerState.PLAYING) {

        console.log("Video Is Playing");

    }

    if (event.data === YT.PlayerState.PAUSED) {

        console.log("Video Is Paused");

    }

    if (event.data === YT.PlayerState.ENDED) {

        console.log("Video Has Ended");

    }

}
```

در این مثال وضعیت Player بررسی می‌شود و متناسب با آن پیام مناسب نمایش داده می‌شود.

## **21. نکات مهم در استفاده از YouTube Embed**

### **1. از آدرس Embed استفاده کنید**

برای نمایش ویدئو در iframe از ساختار زیر استفاده کنید:

```
https://www.youtube.com/embed/VIDEO_ID
```

### **2. Video ID را درست وارد کنید**

شناسه ویدئو باید دقیقاً مربوط به ویدئوی موردنظر باشد.

### **3. از ابعاد Responsive استفاده کنید**

برای نمایش مناسب در موبایل و دسکتاپ از CSS و `aspect-ratio` استفاده کنید.

### **4. از Title استفاده کنید**

برای دسترس‌پذیری بهتر، ویژگی `title` را به iframe اضافه کنید.

### **5. Autoplay را با دقت استفاده کنید**

پخش خودکار ممکن است توسط مرورگر مسدود شود و تجربه کاربری نامناسبی ایجاد کند.

### **6. به محدودیت‌های ویدئو توجه کنید**

ممکن است بعضی ویدئوها:

- خصوصی باشند.
    
- امکان Embed نداشته باشند.
    
- به محدودیت منطقه‌ای دسترسی داشته باشند.
    
- حذف شده باشند.
    
- برای کاربران خاصی محدود شده باشند.
    

### **7. از Lazy Loading استفاده کنید**

اگر iframe در بخش پایین صفحه قرار دارد، می‌توانید از `loading="lazy"` استفاده کنید.

### **8. به حریم خصوصی کاربران توجه کنید**

بارگذاری iframe از YouTube می‌تواند باعث ارسال درخواست به سرویس خارجی شود.

اگر حریم خصوصی کاربران اهمیت زیادی دارد، باید سیاست‌های حریم خصوصی و روش‌های جایگزین مانند حالت Privacy-Enhanced Embed را بررسی کنیم.

### **9. به سیاست‌های YouTube توجه کنید**

نمایش ویدئوهای YouTube تابع قوانین، محدودیت‌ها و شرایط استفاده این سرویس است.

### **10. برای کنترل حرفه‌ای از API استفاده کنید**

اگر نیاز به مدیریت پیشرفته پخش دارید، YouTube IFrame Player API گزینه مناسب‌تری نسبت به پارامترهای ساده URL است.

## **22. اشتباهات رایج**

### **اشتباه 1: استفاده از URL معمولی به‌جای Embed**

روش نادرست:

```
<iframe
    src="https://www.youtube.com/watch?v=tgbNymZ7vqY">
</iframe>
```

روش صحیح:

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

### **اشتباه 2: فراموش کردن Video ID**

روش نادرست:

```
<iframe
    src="https://www.youtube.com/embed/">
</iframe>
```

روش صحیح:

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

### **اشتباه 3: استفاده از & به‌جای ? برای اولین پارامتر**

روش نادرست:

```
https://www.youtube.com/embed/VIDEO_ID&autoplay=1
```

روش صحیح:

```
https://www.youtube.com/embed/VIDEO_ID?autoplay=1
```

برای اضافه کردن پارامترهای بعدی از `&` استفاده می‌کنیم:

```
https://www.youtube.com/embed/VIDEO_ID?autoplay=1&mute=1
```

### **اشتباه 4: استفاده نادرست از Loop**

روش ناقص:

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY?loop=1">
</iframe>
```

روش مناسب برای تکرار یک ویدئوی تکی:

```
<iframe
    src="https://www.youtube.com/embed/tgbNymZ7vqY?playlist=tgbNymZ7vqY&loop=1">
</iframe>
```

### **اشتباه 5: نادیده گرفتن Responsive Design**

روش نامناسب:

```
<iframe
    width="1000"
    height="600"
    src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```

این ابعاد ممکن است در موبایل از عرض صفحه بیشتر باشند.

روش بهتر:

```
<div class="video">

    <iframe
        src="https://www.youtube.com/embed/tgbNymZ7vqY"
        title="YouTube Video"
        allowfullscreen>
    </iframe>

</div>
```

```
.video {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video iframe {
    width: 100%;
    height: 100%;
    border: 0;
}
```

## **23. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|YouTube Embed|جاسازی ویدئوی YouTube|
|iframe|قاب داخلی HTML|
|Inline Frame|قاب درون‌خطی|
|Embed|جاسازی محتوا|
|Video ID|شناسه ویدئو|
|Player|پخش‌کننده|
|Player Controls|کنترل‌های پخش|
|Autoplay|پخش خودکار|
|Mute|قطع صدا|
|Loop|تکرار پخش|
|Playlist|فهرست پخش|
|Parameter|پارامتر|
|URL|آدرس اینترنتی|
|Query String|بخش پارامترهای URL|
|Responsive Design|طراحی واکنش‌گرا|
|Lazy Loading|بارگذاری تنبل|
|Fullscreen|نمایش تمام‌صفحه|
|Sandbox|محیط محدودشده|
|Referrer|اطلاعات مبدأ درخواست|
|Referrerpolicy|سیاست ارسال Referrer|
|API|رابط برنامه‌نویسی کاربردی|
|IFrame Player API|رابط کنترل پخش‌کننده YouTube|
|Video State|وضعیت پخش ویدئو|
|Buffering|دریافت و آماده‌سازی داده|
|Privacy|حریم خصوصی|
|Cross-Origin|بین مبدأهای متفاوت|
|Accessibility|دسترس‌پذیری|

## **24. تمرین‌های عملی**

### **تمرین 1: نمایش یک ویدئوی YouTube**

یک صفحه HTML بسازید که یک ویدئوی YouTube را نمایش دهد.

شرایط:

- از `<iframe>` استفاده کنید.
    
- ویژگی‌های `width` و `height` را تنظیم کنید.
    
- ویژگی `title` را اضافه کنید.
    
- از آدرس Embed استفاده کنید.
    

### **تمرین 2: فعال کردن Autoplay**

یک ویدئوی YouTube را طوری Embed کنید که:

- درخواست پخش خودکار داشته باشد.
    
- در ابتدا بی‌صدا باشد.
    
- کنترل‌های پخش نمایش داده شوند.
    

### **تمرین 3: تکرار ویدئو**

یک ویدئو را طوری تنظیم کنید که پس از پایان دوباره پخش شود.

شرایط:

- از `loop=1` استفاده کنید.
    
- شناسه ویدئو را در پارامتر `playlist` نیز قرار دهید.
    

### **تمرین 4: نمایش ویدئو در موبایل**

یک YouTube Player بسازید که:

- عرض آن 100 درصد باشد.
    
- نسبت تصویر آن 16:9 باشد.
    
- در موبایل و دسکتاپ به‌درستی نمایش داده شود.
    

### **تمرین 5: استفاده از Lazy Loading**

یک صفحه HTML بسازید که دارای 3 ویدئوی YouTube باشد.

شرایط:

- هر ویدئو در یک iframe جداگانه قرار بگیرد.
    
- برای iframeها از `loading="lazy"` استفاده کنید.
    
- برای هر iframe یک `title` مناسب تعریف کنید.
    

### **تمرین 6: ساخت Playlist**

با استفاده از شناسه یک Playlist، مجموعه‌ای از ویدئوها را داخل صفحه وب نمایش دهید.

### **تمرین 7: کنترل YouTube با JavaScript**

با استفاده از YouTube IFrame Player API، امکانات زیر را پیاده‌سازی کنید:

- Play
    
- Pause
    
- Mute
    
- Unmute
    
- دریافت زمان فعلی پخش
    

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>YouTube Embed</title>
</head>
<body>

    <h1>My Video</h1>

    <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/tgbNymZ7vqY"
        title="YouTube Video"
        allowfullscreen>
    </iframe>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1&controls=1"
    title="Autoplay Video">
</iframe>
```

### **پاسخ تمرین 3**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/tgbNymZ7vqY?playlist=tgbNymZ7vqY&loop=1"
    title="Loop Video">
</iframe>
```

### **پاسخ تمرین 4**

```
<div class="video-container">

    <iframe
        src="https://www.youtube.com/embed/tgbNymZ7vqY"
        title="Responsive YouTube Video"
        allowfullscreen>
    </iframe>

</div>
```

```
.video-container {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-container iframe {
    width: 100%;
    height: 100%;
    border: 0;
}
```

### **پاسخ تمرین 5**

```
<div class="videos">

    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID_1"
        title="Video 1"
        loading="lazy"
        allowfullscreen>
    </iframe>

    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID_2"
        title="Video 2"
        loading="lazy"
        allowfullscreen>
    </iframe>

    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID_3"
        title="Video 3"
        loading="lazy"
        allowfullscreen>
    </iframe>

</div>
```

در این مثال باید `VIDEO_ID_1`، `VIDEO_ID_2` و `VIDEO_ID_3` را با شناسه ویدئوهای واقعی جایگزین کنید.

### **پاسخ تمرین 6**

```
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/videoseries?list=PLAYLIST_ID"
    title="YouTube Playlist">
</iframe>
```

### **پاسخ تمرین 7**

```
<div id="player"></div>

<button onclick="playVideo()">
    Play
</button>

<button onclick="pauseVideo()">
    Pause
</button>

<button onclick="muteVideo()">
    Mute
</button>

<button onclick="unmuteVideo()">
    Unmute
</button>

<button onclick="showCurrentTime()">
    Current Time
</button>

<p id="time">Current Time: 0</p>

<script>

    let player;

    function onYouTubeIframeAPIReady() {

        player = new YT.Player("player", {

            height: "315",

            width: "560",

            videoId: "tgbNymZ7vqY"

        });

    }

    function playVideo() {

        player.playVideo();

    }

    function pauseVideo() {

        player.pauseVideo();

    }

    function muteVideo() {

        player.mute();

    }

    function unmuteVideo() {

        player.unMute();

    }

    function showCurrentTime() {

        const time = player.getCurrentTime();

        document.getElementById("time").textContent =
            "Current Time: " + time.toFixed(2);

    }

</script>

<script src="https://www.youtube.com/iframe_api"></script>
```

## **26. Mini Project: ساخت صفحه نمایش ویدئوهای YouTube**

در این پروژه یک صفحه وب می‌سازیم که چند ویدئوی YouTube را به‌صورت Responsive نمایش دهد.

### **امکانات پروژه**

- نمایش چند ویدئوی YouTube
    
- طراحی Responsive
    
- نمایش عنوان هر ویدئو
    
- استفاده از Lazy Loading
    
- نمایش کنترل‌های پخش
    
- پشتیبانی از Fullscreen
    
- استفاده از iframe
    

### **ساختار پروژه**

```
youtube-gallery/
│
├── index.html
│
├── css/
│   └── style.css
│
└── videos/
    └── video-list.txt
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

    <title>YouTube Gallery</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <header>

        <h1>YouTube Gallery</h1>

        <p>Watch educational videos</p>

    </header>

    <main class="video-grid">

        <article class="video-card">

            <div class="video-container">

                <iframe
                    src="https://www.youtube.com/embed/tgbNymZ7vqY"
                    title="Video 1"
                    loading="lazy"
                    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                    allowfullscreen>
                </iframe>

            </div>

            <h2>Video 1</h2>

            <p>First educational video.</p>

        </article>

        <article class="video-card">

            <div class="video-container">

                <iframe
                    src="https://www.youtube.com/embed/VIDEO_ID_2"
                    title="Video 2"
                    loading="lazy"
                    allowfullscreen>
                </iframe>

            </div>

            <h2>Video 2</h2>

            <p>Second educational video.</p>

        </article>

        <article class="video-card">

            <div class="video-container">

                <iframe
                    src="https://www.youtube.com/embed/VIDEO_ID_3"
                    title="Video 3"
                    loading="lazy"
                    allowfullscreen>
                </iframe>

            </div>

            <h2>Video 3</h2>

            <p>Third educational video.</p>

        </article>

    </main>

</body>
</html>
```

### **فایل css/style.css**

```
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #1e293b;
}

header {
    text-align: center;
    padding: 30px 15px;
    background: #1e293b;
    color: white;
}

header h1 {
    margin-bottom: 10px;
}

.video-grid {
    width: 90%;
    max-width: 1200px;
    margin: 30px auto;

    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(280px, 1fr));

    gap: 25px;
}

.video-card {
    background: white;
    padding: 15px;
    border-radius: 12px;
}

.video-container {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-container iframe {
    width: 100%;
    height: 100%;
    border: 0;
}

.video-card h2 {
    font-size: 20px;
    margin-top: 15px;
}

.video-card p {
    color: #64748b;
}
```

### **توضیح پروژه**

- از Grid برای چیدمان کارت‌های ویدئو استفاده شده است.
    
- ویژگی `auto-fit` باعث می‌شود تعداد ستون‌ها با فضای موجود هماهنگ شود.
    
- ویژگی `minmax()` حداقل عرض ستون‌ها را مشخص می‌کند.
    
- ویژگی `aspect-ratio` نسبت تصویر ویدئو را حفظ می‌کند.
    
- ویژگی `loading="lazy"` بارگذاری iframe را به زمان نیاز کاربر موکول می‌کند.
    
- ویژگی `allowfullscreen` امکان نمایش تمام‌صفحه را فراهم می‌کند.
    
- ویژگی `title` به دسترس‌پذیری iframe کمک می‌کند.
    

**نکته:** شناسه‌های `VIDEO_ID_2` و `VIDEO_ID_3` نمونه هستند و باید با شناسه ویدئوهای واقعی جایگزین شوند.

## **27. سوالات ارزیابی**

**سوال 1:** عنصر `<iframe>` چیست و چه کاربردی دارد؟

**سوال 2:** چرا برای نمایش ویدئوی YouTube از iframe استفاده می‌کنیم؟

**سوال 3:** Embed به چه معناست؟

**سوال 4:** Video ID چیست؟

**سوال 5:** تفاوت URL معمولی YouTube با URL مربوط به Embed چیست؟

**سوال 6:** ساختار صحیح URL برای Embed کردن ویدئو چیست؟

**سوال 7:** ویژگی `src` در iframe چه کاربردی دارد؟

**سوال 8:** ویژگی‌های `width` و `height` چه کاری انجام می‌دهند؟

**سوال 9:** ویژگی `title` چرا برای iframe اهمیت دارد؟

**سوال 10:** پارامتر `autoplay=1` چه کاری انجام می‌دهد؟

**سوال 11:** چرا بهتر است Autoplay را با Mute ترکیب کنیم؟

**سوال 12:** پارامتر `mute=1` چه کاربردی دارد؟

**سوال 13:** Playlist چیست؟

**سوال 14:** تفاوت پارامترهای `list` و `playlist` چیست؟

**سوال 15:** چگونه یک ویدئوی YouTube را به‌صورت تکرارشونده پخش می‌کنیم؟

**سوال 16:** چرا برای تکرار یک ویدئوی تکی باید شناسه آن را در `playlist` نیز قرار دهیم؟

**سوال 17:** پارامتر `controls=0` چه کاری انجام می‌دهد؟

**سوال 18:** تفاوت علامت‌های `?` و `&` در URL پارامتردار چیست؟

**سوال 19:** پارامتر `start` چه کاربردی دارد؟

**سوال 20:** چگونه زمان 2 دقیقه و 30 ثانیه را به ثانیه تبدیل می‌کنیم؟

**سوال 21:** Responsive iframe چیست؟

**سوال 22:** ویژگی CSS `aspect-ratio` چه کاربردی دارد؟

**سوال 23:** مقدار `56.25%` در روش قدیمی Responsive Video از کجا به دست می‌آید؟

**سوال 24:** ویژگی `loading="lazy"` چه کاربردی دارد؟

**سوال 25:** ویژگی `sandbox` در iframe چه کاربردی دارد؟

**سوال 26:** تفاوت `allow` و `sandbox` چیست؟

**سوال 27:** YouTube IFrame Player API چیست؟

**سوال 28:** متد `playVideo()` چه کاری انجام می‌دهد؟

**سوال 29:** وضعیت `BUFFERING` در YouTube Player به چه معناست؟

**سوال 30:** چه تفاوتی بین HTML Video و YouTube Embed وجود دارد؟

## **28. جمع‌بندی فصل**

در این فصل با نحوه نمایش ویدئوهای YouTube در صفحات HTML آشنا شدیم.

مهم‌ترین نکات:

- برای نمایش ویدئوی YouTube در صفحه وب از عنصر `<iframe>` استفاده می‌کنیم.
    
- برای نمایش ویدئو باید از URL مخصوص Embed استفاده کنیم.
    
- هر ویدئو دارای یک Video ID منحصربه‌فرد است.
    
- ویژگی `src` آدرس محتوای داخل iframe را مشخص می‌کند.
    
- ویژگی‌های `width` و `height` ابعاد پخش‌کننده را تعیین می‌کنند.
    
- ویژگی `title` به دسترس‌پذیری iframe کمک می‌کند.
    
- پارامتر `autoplay=1` درخواست پخش خودکار را ارسال می‌کند.
    
- پارامتر `mute=1` باعث شروع پخش به‌صورت بی‌صدا می‌شود.
    
- پارامتر `loop=1` برای تکرار پخش استفاده می‌شود.
    
- برای تکرار یک ویدئوی تکی باید شناسه آن را در `playlist` نیز قرار دهیم.
    
- پارامتر `controls` نمایش کنترل‌های پخش را مدیریت می‌کند.
    
- پارامتر `list` برای نمایش Playlist استفاده می‌شود.
    
- پارامترهای `start` و `end` محدوده زمانی پخش را مشخص می‌کنند.
    
- با CSS و `aspect-ratio` می‌توانیم iframe را Responsive کنیم.
    
- ویژگی `loading="lazy"` به بهینه‌سازی بارگذاری صفحه کمک می‌کند.
    
- ویژگی `sandbox` برای محدود کردن قابلیت‌های iframe استفاده می‌شود.
    
- با YouTube IFrame Player API می‌توانیم پخش‌کننده را با JavaScript کنترل کنیم.
    
- HTML Video برای پخش مستقیم فایل ویدئویی استفاده می‌شود؛ اما YouTube Embed ویدئو را از طریق سرویس YouTube نمایش می‌دهد.
    

**نکته نهایی:** استفاده از YouTube Embed یکی از ساده‌ترین روش‌ها برای نمایش ویدئوهای خارجی در صفحات وب است. با یادگیری iframe، پارامترهای URL و YouTube IFrame Player API می‌توانیم از یک نمایش‌دهنده ساده ویدئو تا یک پخش‌کننده قابل‌کنترل با JavaScript بسازیم.

--> پایان فصل 15 مبحث HTML YouTube Videos