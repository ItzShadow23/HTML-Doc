# **فصل 4: HTML Audio**

## **1. مقدمه‌ای بر HTML Audio**

در HTML5 می‌توانیم فایل‌های صوتی را مستقیماً در صفحات وب پخش کنیم. برای این کار از عنصر `<audio>` استفاده می‌شود.

این عنصر به ما اجازه می‌دهد فایل‌های صوتی مانند موسیقی، پادکست، فایل‌های آموزشی و صداهای مختلف را در صفحه وب قرار دهیم.

پیش از HTML5، برای پخش فایل‌های صوتی معمولاً به Pluginهای خارجی مانند Flash نیاز داشتیم؛ اما HTML5 امکان پخش مستقیم صدا را با استفاده از قابلیت‌های داخلی مرورگر فراهم کرد.

### **کاربردهای HTML Audio**

- پخش موسیقی در صفحات وب
    
- ساخت پخش‌کننده پادکست
    
- ارائه فایل‌های صوتی آموزشی
    
- پخش افکت‌های صوتی در بازی‌های تحت وب
    
- پخش فایل‌های ضبط‌شده
    
- ایجاد سیستم‌های آموزش زبان
    
- ساخت کتاب‌های صوتی (Audiobooks)
    

### **عنصر اصلی Audio**

برای پخش فایل صوتی از تگ زیر استفاده می‌کنیم:

```
<audio></audio>
```

این عنصر یک عنصر HTML5 است و مرورگرهای مدرن از آن پشتیبانی می‌کنند.

## **2. آشنایی با عنصر Audio**

عنصر `<audio>` برای قرار دادن محتوای صوتی در صفحه وب استفاده می‌شود.

### **Syntax**

```
<audio src="audio.mp3" controls>
    Your browser does not support the audio element.
</audio>
```

در این مثال:

- `audio` عنصر اصلی پخش صدا است.
    
- `src` مسیر فایل صوتی را مشخص می‌کند.
    
- `controls` کنترل‌های پخش صدا را نمایش می‌دهد.
    
- متن داخل عنصر، پیام جایگزین برای مرورگرهایی است که از Audio پشتیبانی نمی‌کنند.
    

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Audio</title>
</head>
<body>

    <h1>My First Audio</h1>

    <audio src="music.mp3" controls>
        Your browser does not support audio.
    </audio>

</body>
</html>
```

در این مثال، مرورگر یک پخش‌کننده صوتی نمایش می‌دهد که کاربر می‌تواند از طریق آن فایل `music.mp3` را پخش کند.

**نکته:** برخلاف عنصر `<video>`، عنصر `<audio>` معمولاً فضای تصویری مشخصی در صفحه اشغال نمی‌کند؛ زیرا محتوای آن صوتی است و نه تصویری.

## **3. ویژگی Controls**

ویژگی `controls` باعث می‌شود کنترل‌های استاندارد پخش صدا در مرورگر نمایش داده شوند.

```
<audio controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

کنترل‌هایی که معمولاً توسط مرورگر نمایش داده می‌شوند:

- Play: شروع پخش صدا
    
- Pause: توقف موقت پخش
    
- Volume: تنظیم میزان صدا
    
- Progress: مشاهده و تغییر موقعیت پخش
    
- Duration: مشاهده مدت‌زمان فایل صوتی
    

ظاهر این کنترل‌ها به مرورگر و سیستم‌عامل بستگی دارد.

### **بدون Controls**

```
<audio src="music.mp3"></audio>
```

در این حالت کنترل استانداردی نمایش داده نمی‌شود.

البته همچنان می‌توانیم با JavaScript صدا را مدیریت کنیم.

### **مقایسه**

|حالت|نتیجه|
|---|---|
|بدون `controls`|کنترل استاندارد نمایش داده نمی‌شود|
|با `controls`|کنترل‌های پخش نمایش داده می‌شوند|

**نکته:** برای بیشتر فایل‌های صوتی که کاربر باید آن‌ها را پخش کند، استفاده از `controls` انتخاب مناسبی است.

## **4. ویژگی Src**

ویژگی `src` مسیر فایل صوتی را مشخص می‌کند.

### **مثال**

```
<audio
    src="music.mp3"
    controls>
</audio>
```

در این مثال فایل `music.mp3` به عنصر Audio متصل شده است.

### **استفاده از مسیر نسبی**

```
<audio
    src="audio/music.mp3"
    controls>
</audio>
```

در این مثال فایل صوتی داخل پوشه `audio` قرار دارد.

### **استفاده از مسیر کامل**

```
<audio
    src="https://example.com/audio/music.mp3"
    controls>
</audio>
```

در این حالت فایل از یک آدرس اینترنتی دریافت می‌شود.

### **نکات مهم درباره Src**

- مسیر فایل باید صحیح باشد.
    
- فایل صوتی باید برای مرورگر قابل دسترسی باشد.
    
- فرمت فایل باید توسط مرورگر پشتیبانی شود.
    
- در صورت استفاده از آدرس خارجی، محدودیت‌های دسترسی و سرور نیز باید در نظر گرفته شوند.
    

## **5. استفاده از عنصر Source**

به‌جای قرار دادن مستقیم مسیر فایل در ویژگی `src` عنصر `<audio>`، می‌توانیم از عنصر `<source>` استفاده کنیم.

عنصر `<source>` برای معرفی منابع مختلف رسانه‌ای به عناصر `<audio>` و `<video>` استفاده می‌شود.

### **Syntax**

```
<audio controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>
```

در این مثال:

- عنصر `<audio>` پخش‌کننده صوتی را ایجاد می‌کند.
    
- عنصر `<source>` فایل صوتی را معرفی می‌کند.
    
- ویژگی `src` مسیر فایل را مشخص می‌کند.
    
- ویژگی `type` نوع رسانه را مشخص می‌کند.
    

### **چرا از Source استفاده می‌کنیم؟**

یکی از دلایل مهم استفاده از `<source>`، امکان معرفی چند فایل صوتی با فرمت‌های مختلف است.

فرض کنید یک فایل صوتی داریم که می‌خواهیم در مرورگرهای مختلف قابل پخش باشد.

می‌توانیم چند نسخه از فایل را معرفی کنیم:

```
<audio controls>

    <source
        src="music.ogg"
        type="audio/ogg">

    <source
        src="music.mp3"
        type="audio/mpeg">

    <source
        src="music.wav"
        type="audio/wav">

</audio>
```

مرورگر منابع را بررسی می‌کند و از اولین منبعی که بتواند آن را پخش کند استفاده می‌کند.

**نکته:** ترتیب Sourceها اهمیت دارد. اگر مرورگر بتواند منبع اول را پخش کند، معمولاً دیگر به سراغ منابع بعدی نمی‌رود.

### **مقایسه Src و Source**

|ویژگی|استفاده مستقیم از Src|استفاده از Source|
|---|---|---|
|معرفی فایل صوتی|بله|بله|
|پشتیبانی از چند فرمت|خیر، در همان عنصر فقط یک منبع|بله|
|تعیین MIME Type|مستقیماً با ویژگی `type` انجام نمی‌شود|با ویژگی `type`|
|کاربرد|حالت ساده|حالت انعطاف‌پذیرتر|

### **نکته مهم**

می‌توانیم از هر دو روش استفاده کنیم:

```
<audio src="music.mp3" controls></audio>
```

یا:

```
<audio controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

اما اگر چند فرمت جایگزین داشته باشیم، استفاده از `<source>` مناسب‌تر است.

## **6. ویژگی Type**

ویژگی `type` نوع رسانه فایل را مشخص می‌کند.

این ویژگی معمولاً در عنصر `<source>` استفاده می‌شود.

### **مثال**

```
<audio controls>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این مثال، نوع فایل صوتی `audio/mpeg` است.

### **MIME Type چیست؟**

MIME Type مخفف عبارت Multipurpose Internet Mail Extensions است.

این نوع، دسته‌بندی و قالب محتوای فایل را مشخص می‌کند.

برای فایل‌های صوتی، MIME Type معمولاً با عبارت `audio/` شروع می‌شود.

### **MIME Typeهای رایج صوتی**

|فرمت|پسوند|MIME Type|
|---|---|---|
|MP3|`.mp3`|`audio/mpeg`|
|Ogg|`.ogg`|`audio/ogg`|
|WAV|`.wav`|`audio/wav`|

### **مثال چند فرمت**

```
<audio controls>

    <source
        src="song.mp3"
        type="audio/mpeg">

    <source
        src="song.ogg"
        type="audio/ogg">

    <source
        src="song.wav"
        type="audio/wav">

</audio>
```

**نکته:** ویژگی `type` به مرورگر کمک می‌کند نوع فایل را پیش از تلاش برای بارگذاری و پخش آن تشخیص دهد. با این حال، اعلام MIME Type به‌تنهایی تضمین نمی‌کند که مرورگر حتماً فایل را پخش کند؛ Codec و پشتیبانی واقعی مرورگر نیز اهمیت دارند.

## **7. ویژگی Autoplay**

ویژگی `autoplay` باعث می‌شود مرورگر تلاش کند فایل صوتی را به‌صورت خودکار پخش کند.

### **Syntax**

```
<audio autoplay>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

در این مثال مرورگر تلاش می‌کند پخش صدا را بدون کلیک کاربر آغاز کند.

### **محدودیت Autoplay**

مرورگرهای مدرن برای جلوگیری از پخش ناخواسته صدا، محدودیت‌هایی برای Autoplay در نظر گرفته‌اند.

به همین دلیل ممکن است مرورگر اجازه پخش خودکار فایل صوتی را ندهد.

برای مثال، پخش خودکار فایل صوتی همراه با صدا معمولاً به تعامل قبلی کاربر نیاز دارد.

### **ترکیب Autoplay و Muted**

یکی از روش‌های رایج برای افزایش احتمال مجاز شدن پخش خودکار، استفاده از `muted` است.

```
<audio controls autoplay muted>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این مثال:

- پخش به‌صورت خودکار آغاز می‌شود، اگر مرورگر اجازه دهد.
    
- صدا در ابتدا بی‌صدا است.
    
- کاربر می‌تواند با استفاده از کنترل‌ها صدا را فعال کند.
    

**نکته:** استفاده از `autoplay` همیشه توصیه نمی‌شود؛ زیرا ممکن است تجربه کاربری نامناسبی ایجاد کند.

## **8. ویژگی Muted**

ویژگی `muted` باعث می‌شود صدای رسانه در ابتدا بی‌صدا باشد.

### **مثال**

```
<audio controls muted>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این مثال:

- فایل صوتی در صفحه قرار می‌گیرد.
    
- کنترل‌های پخش نمایش داده می‌شوند.
    
- صدای فایل در ابتدا قطع است.
    

### **کاربرد Muted**

- پخش خودکار رسانه به‌صورت بی‌صدا
    
- کنترل اولیه صدای فایل
    
- جلوگیری از پخش ناخواسته صدا
    
- مدیریت وضعیت صدا با JavaScript
    

### **تغییر وضعیت Muted با JavaScript**

```
<audio id="myAudio" controls>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>

<button onclick="muteAudio()">
    Mute
</button>

<button onclick="unmuteAudio()">
    Unmute
</button>

<script>

    const audio = document.getElementById("myAudio");

    function muteAudio() {
        audio.muted = true;
    }

    function unmuteAudio() {
        audio.muted = false;
    }

</script>
```

در این مثال:

- با کلیک روی Mute صدا قطع می‌شود.
    
- با کلیک روی Unmute صدا دوباره فعال می‌شود.
    

## **9. ویژگی Loop**

ویژگی `loop` باعث می‌شود پس از پایان فایل صوتی، پخش آن دوباره از ابتدا آغاز شود.

### **مثال**

```
<audio controls loop>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این مثال پس از پایان موسیقی، فایل دوباره پخش می‌شود.

### **کاربردهای Loop**

- پخش موسیقی پس‌زمینه
    
- صداهای محیطی
    
- افکت‌های صوتی تکرارشونده
    
- صداهای موردنیاز در بازی‌ها
    
- تمرین‌های شنیداری زبان
    

### **ترکیب Loop با سایر ویژگی‌ها**

```
<audio
    controls
    autoplay
    loop
    muted>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این مثال:

- پخش خودکار درخواست می‌شود.
    
- صدا در ابتدا قطع است.
    
- کنترل‌های پخش نمایش داده می‌شوند.
    
- پس از پایان فایل، پخش دوباره آغاز می‌شود.
    

**نکته:** اجرای Autoplay همچنان به سیاست‌های مرورگر بستگی دارد.

## **10. ویژگی Preload**

ویژگی `preload` مشخص می‌کند که مرورگر پیش از شروع پخش، چه مقدار از فایل صوتی را بارگذاری کند.

این ویژگی می‌تواند در مدیریت مصرف اینترنت و عملکرد صفحه مؤثر باشد.

### **مقادیر Preload**

|مقدار|توضیح|
|---|---|
|`none`|مرورگر نباید فایل را از قبل بارگذاری کند|
|`metadata`|اطلاعات اولیه مانند مدت‌زمان فایل بارگذاری می‌شود|
|`auto`|مرورگر می‌تواند فایل را از قبل بارگذاری کند|

### **10.1. مقدار None**

```
<audio controls preload="none">

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این حالت مرورگر نباید فایل صوتی را از قبل بارگذاری کند.

این گزینه برای صفحاتی مناسب است که فایل صوتی ممکن است اصلاً توسط کاربر پخش نشود.

### **10.2. مقدار Metadata**

```
<audio controls preload="metadata">

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این حالت مرورگر می‌تواند اطلاعات اولیه فایل را دریافت کند؛ مانند مدت‌زمان صوت.

### **10.3. مقدار Auto**

```
<audio controls preload="auto">

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

در این حالت مرورگر اجازه دارد برای پخش احتمالی فایل، داده‌های بیشتری را از قبل بارگذاری کند.

البته تصمیم نهایی به شرایط شبکه، سیاست مرورگر و ویژگی‌های دیگر رسانه بستگی دارد.

### **نکته مهم**

ویژگی `preload` صرفاً یک راهنما برای مرورگر است و تضمین نمی‌کند که دقیقاً همان رفتار در همه مرورگرها اجرا شود.

همچنین ممکن است مرورگر در صورت وجود `autoplay`، رفتار متفاوتی نسبت به مقدار `preload` داشته باشد.

## **11. ویژگی‌های اصلی Audio در یک نگاه**

|ویژگی|کاربرد|مثال|
|---|---|---|
|`src`|تعیین مسیر فایل|`src="music.mp3"`|
|`controls`|نمایش کنترل‌های پخش|`controls`|
|`autoplay`|درخواست پخش خودکار|`autoplay`|
|`muted`|قطع صدای اولیه|`muted`|
|`loop`|تکرار پخش|`loop`|
|`preload`|تعیین رفتار بارگذاری اولیه|`preload="metadata"`|

### **مثال جامع**

```
<audio
    controls
    loop
    preload="metadata">

    <source
        src="music.ogg"
        type="audio/ogg">

    <source
        src="music.mp3"
        type="audio/mpeg">

    Your browser does not support the audio element.

</audio>
```

در این مثال:

- کنترل‌های صوتی نمایش داده می‌شوند.
    
- فایل پس از پایان دوباره پخش می‌شود.
    
- اطلاعات اولیه فایل می‌تواند بارگذاری شود.
    
- مرورگر بین دو منبع صوتی انتخاب می‌کند.
    

## **12. فرمت‌های صوتی پشتیبانی‌شده در HTML5**

HTML5 از فرمت‌های مختلف صوتی پشتیبانی می‌کند.

فرمت‌های رایج عبارت‌اند از:

- MP3
    
- Ogg
    
- WAV
    

هر فرمت دارای ویژگی‌ها و کاربردهای متفاوتی است.

### **12.1. MP3**

پرکاربرد

MP3 یکی از شناخته‌شده‌ترین فرمت‌های صوتی است.

ویژگی‌ها:

- حجم نسبتاً کم
    
- فشرده‌سازی با اتلاف کیفیت (Lossy Compression)
    
- پشتیبانی گسترده در مرورگرها و دستگاه‌ها
    
- مناسب برای موسیقی، پادکست و فایل‌های صوتی عمومی
    

```
<audio controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

### **12.2. Ogg**

Ogg یک قالب رسانه‌ای آزاد و متن‌باز است که معمولاً با Codecهایی مانند Vorbis برای صدا استفاده می‌شود.

ویژگی‌ها:

- متن‌باز
    
- قابلیت فشرده‌سازی صوت
    
- مناسب برای استفاده در پروژه‌های وب
    
- پشتیبانی آن ممکن است با توجه به مرورگر و Codec متفاوت باشد.
    

```
<audio controls>
    <source src="music.ogg" type="audio/ogg">
</audio>
```

### **12.3. WAV**

WAV یک قالب فایل صوتی است که معمولاً برای نگهداری صدای فشرده‌نشده یا بدون اتلاف استفاده می‌شود.

ویژگی‌ها:

- کیفیت بالا در حالت PCM
    
- حجم معمولاً بیشتر نسبت به MP3
    
- مناسب برای ضبط و ویرایش صوت
    
- کاربرد در تولید و پردازش صدا
    

```
<audio controls>
    <source src="music.wav" type="audio/wav">
</audio>
```

### **مقایسه فرمت‌های صوتی**

|ویژگی|MP3|Ogg|WAV|
|---|---|---|---|
|پسوند|`.mp3`|`.ogg`|`.wav`|
|MIME Type|`audio/mpeg`|`audio/ogg`|`audio/wav`|
|فشرده‌سازی رایج|با اتلاف|بسته به Codec|معمولاً بدون فشرده‌سازی|
|حجم معمول|کم|متغیر|زیاد|
|کاربرد|موسیقی و پادکست|محتوای وب|ضبط و ویرایش صوت|

**نکته:** فرمت فایل (Container) و Codec دو مفهوم متفاوت هستند. برای مثال، Ogg یک Container است و Vorbis می‌تواند Codec صوتی داخل آن باشد. همچنین WAV معمولاً حاوی داده PCM است، اما می‌تواند Codecهای دیگری نیز داشته باشد.

## **13. تفاوت Container و Codec در فایل صوتی**

برای درک بهتر فرمت‌های صوتی، باید با دو مفهوم Container و Codec آشنا شویم.

### **Container چیست؟**

Container قالبی است که داده‌های رسانه‌ای را در خود نگهداری می‌کند.

برای مثال:

- MP4
    
- Ogg
    
- WAV
    

Container مشخص می‌کند اطلاعات رسانه‌ای چگونه سازمان‌دهی و ذخیره شوند.

### **Codec چیست؟**

Codec مخفف عبارت Coder-Decoder است.

Codec وظیفه کدگذاری و رمزگشایی داده‌های صوتی یا تصویری را بر عهده دارد.

برای مثال:

- MP3
    
- AAC
    
- Vorbis
    
- Opus
    
- PCM
    

### **تفاوت Container و Codec**

|مفهوم|توضیح|
|---|---|
|Container|قالب نگهداری و سازمان‌دهی داده‌ها|
|Codec|روش کدگذاری و رمزگشایی داده‌ها|

### **مثال**

یک فایل صوتی ممکن است در یک Container قرار داشته باشد و با یک Codec مشخص فشرده شده باشد.

بنابراین صرفاً دانستن پسوند فایل برای تشخیص تمام ویژگی‌های صوت کافی نیست.

## **14. HTML Audio DOM**

HTML Audio DOM مجموعه‌ای از امکانات JavaScript است که به ما اجازه می‌دهد فایل صوتی را مدیریت کنیم.

با استفاده از این امکانات می‌توانیم:

- فایل صوتی را پخش کنیم.
    
- پخش را متوقف کنیم.
    
- صدا را تنظیم کنیم.
    
- وضعیت پخش را بررسی کنیم.
    
- زمان فعلی پخش را دریافت کنیم.
    
- سرعت پخش را تغییر دهیم.
    
- رویدادهای صوتی را مدیریت کنیم.
    

برای دسترسی به Audio از JavaScript می‌توانیم از `document.querySelector()` استفاده کنیم.

```
<audio id="myAudio" controls>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>

<script>

    const audio = document.getElementById("myAudio");

</script>
```

اکنون متغیر `audio` به عنصر Audio اشاره می‌کند و می‌توانیم از امکانات DOM استفاده کنیم.

## **15. متدهای Audio DOM**

متدها (Methods) عملیات مختلفی را روی فایل صوتی انجام می‌دهند.

### **15.1. play()**

برای شروع پخش فایل صوتی استفاده می‌شود.

```
const audio = document.getElementById("myAudio");

audio.play();
```

این متد یک Promise برمی‌گرداند و ممکن است در صورت مسدود شدن پخش توسط مرورگر با خطا مواجه شود.

### **15.2. pause()**

برای توقف موقت پخش استفاده می‌شود.

```
audio.pause();
```

تفاوت Pause با متوقف کردن کامل فایل این است که با Pause، موقعیت فعلی پخش حفظ می‌شود.

### **15.3. load()**

برای بارگذاری مجدد منابع رسانه‌ای استفاده می‌شود.

```
audio.load();
```

این متد زمانی مفید است که منبع فایل صوتی را تغییر داده‌ایم و می‌خواهیم مرورگر منابع جدید را دوباره بررسی کند.

### **مثال**

```
<audio id="myAudio" controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>

<button onclick="reloadAudio()">
    Reload Audio
</button>

<script>

    const audio = document.getElementById("myAudio");

    function reloadAudio() {
        audio.load();
    }

</script>
```

### **جدول متدها**

|متد|کاربرد|
|---|---|
|`play()`|شروع پخش|
|`pause()`|توقف موقت|
|`load()`|بارگذاری مجدد منابع رسانه‌ای|

## **16. ویژگی‌های مهم Audio DOM**

ویژگی‌ها (Properties) اطلاعات و وضعیت فعلی فایل صوتی را در اختیار ما قرار می‌دهند.

### **16.1. currentTime**

زمان فعلی پخش را بر حسب ثانیه مشخص می‌کند.

```
console.log(audio.currentTime);
```

برای تغییر موقعیت پخش:

```
audio.currentTime = 30;
```

در این مثال پخش به ثانیه 30 منتقل می‌شود.

### **16.2. duration**

مدت‌زمان کل فایل صوتی را بر حسب ثانیه مشخص می‌کند.

```
console.log(audio.duration);
```

برای مثال اگر مدت فایل 120 ثانیه باشد، مقدار `duration` برابر 120 خواهد بود.

**نکته:** قبل از بارگذاری Metadata ممکن است مقدار `duration` برابر `NaN` باشد. همچنین برای فایل‌های دارای مدت‌زمان نامشخص یا جریان زنده ممکن است مقدار آن `Infinity` باشد.

### **16.3. volume**

میزان صدای فایل را مشخص می‌کند.

محدوده مقدار آن بین 0 و 1 است.

```
audio.volume = 1;
```

در این مثال صدا روی حداکثر مقدار تنظیم شده است.

```
audio.volume = 0.5;
```

در این مثال مقدار صدا برابر 50 درصد است.

```
audio.volume = 0;
```

در این مثال صدا به صفر می‌رسد.

### **16.4. muted**

وضعیت قطع بودن صدا را مشخص می‌کند.

```
audio.muted = true;
```

برای فعال کردن صدا:

```
audio.muted = false;
```

### **16.5. paused**

مشخص می‌کند که فایل صوتی در حالت Pause قرار دارد یا خیر.

```
console.log(audio.paused);
```

مقادیر:

- `true`: فایل در حال پخش نیست و در حالت Pause قرار دارد.
    
- `false`: فایل در حالت Pause نیست.
    

### **16.6. ended**

مشخص می‌کند که پخش فایل صوتی به پایان رسیده است یا خیر.

```
console.log(audio.ended);
```

### **16.7. playbackRate**

سرعت پخش فایل صوتی را مشخص می‌کند.

```
audio.playbackRate = 2;
```

در این مثال فایل با سرعت 2 برابر پخش می‌شود.

```
audio.playbackRate = 0.5;
```

در این مثال فایل با نصف سرعت معمول پخش می‌شود.

### **16.8. loop**

وضعیت تکرار پخش را مشخص می‌کند.

```
audio.loop = true;
```

### **16.9. readyState**

وضعیت آماده بودن داده‌های رسانه‌ای را مشخص می‌کند.

مقادیر آن:

|مقدار|نام|توضیح|
|---|---|---|
|`0`|`HAVE_NOTHING`|هنوز اطلاعاتی در دسترس نیست|
|`1`|`HAVE_METADATA`|اطلاعات اولیه بارگذاری شده است|
|`2`|`HAVE_CURRENT_DATA`|داده مربوط به موقعیت فعلی در دسترس است|
|`3`|`HAVE_FUTURE_DATA`|مقداری داده برای ادامه پخش در دسترس است|
|`4`|`HAVE_ENOUGH_DATA`|داده کافی برای ادامه پخش در دسترس است|

### **16.10. networkState**

وضعیت دریافت داده‌های رسانه‌ای از شبکه را مشخص می‌کند.

|مقدار|نام|توضیح|
|---|---|---|
|`0`|`NETWORK_EMPTY`|هنوز منبعی انتخاب نشده است|
|`1`|`NETWORK_IDLE`|دریافت داده در حالت فعال نیست|
|`2`|`NETWORK_LOADING`|مرورگر در حال دریافت داده است|
|`3`|`NETWORK_NO_SOURCE`|منبع قابل استفاده پیدا نشده است|

### **16.11. src**

آدرس فعلی منبع رسانه را مشخص می‌کند.

```
console.log(audio.currentSrc);
```

برای مشاهده منبع انتخاب‌شده توسط مرورگر، استفاده از `currentSrc` معمولاً دقیق‌تر از `src` است؛ مخصوصاً زمانی که از چند عنصر `<source>` استفاده می‌کنیم.

### **جدول جامع Properties**

|ویژگی|کاربرد|
|---|---|
|`currentTime`|زمان فعلی پخش|
|`duration`|مدت‌زمان کل|
|`volume`|میزان صدا|
|`muted`|وضعیت قطع صدا|
|`paused`|وضعیت توقف|
|`ended`|پایان یافتن پخش|
|`playbackRate`|سرعت پخش|
|`loop`|وضعیت تکرار|
|`readyState`|وضعیت آماده بودن داده|
|`networkState`|وضعیت دریافت داده|
|`currentSrc`|منبع انتخاب‌شده|
|`error`|اطلاعات خطای رسانه|

## **17. رویدادهای Audio DOM**

رویدادها (Events) به ما اجازه می‌دهند از اتفاقات مختلف هنگام پخش فایل صوتی مطلع شویم.

برای مثال:

- چه زمانی پخش شروع شده است؟
    
- چه زمانی کاربر Pause کرده است؟
    
- چه زمانی فایل به پایان رسیده است؟
    
- چه زمانی کاربر میزان صدا را تغییر داده است؟
    
- چه زمانی اطلاعات اولیه فایل بارگذاری شده است؟
    

### **17.1. play**

هنگامی اجرا می‌شود که پخش فایل شروع شود.

```
audio.addEventListener("play", function () {

    console.log("Audio Started");

});
```

### **17.2. pause**

هنگامی اجرا می‌شود که پخش متوقف شود.

```
audio.addEventListener("pause", function () {

    console.log("Audio Paused");

});
```

### **17.3. ended**

هنگامی اجرا می‌شود که پخش فایل به پایان برسد.

```
audio.addEventListener("ended", function () {

    console.log("Audio Finished");

});
```

### **17.4. timeupdate**

هنگامی اجرا می‌شود که موقعیت پخش تغییر کند.

```
audio.addEventListener("timeupdate", function () {

    console.log(audio.currentTime);

});
```

این رویداد برای ساخت Progress Bar و نمایش زمان فعلی بسیار کاربردی است.

### **17.5. volumechange**

هنگامی اجرا می‌شود که میزان صدا یا وضعیت Muted تغییر کند.

```
audio.addEventListener("volumechange", function () {

    console.log("Volume Changed");

});
```

### **17.6. loadedmetadata**

هنگامی اجرا می‌شود که اطلاعات اولیه رسانه بارگذاری شود.

```
audio.addEventListener("loadedmetadata", function () {

    console.log("Duration:", audio.duration);

});
```

از این رویداد برای دریافت مدت‌زمان فایل استفاده می‌کنیم.

### **17.7. loadeddata**

هنگامی اجرا می‌شود که داده مربوط به موقعیت فعلی رسانه بارگذاری شود.

```
audio.addEventListener("loadeddata", function () {

    console.log("Audio Data Loaded");

});
```

### **17.8. canplay**

هنگامی اجرا می‌شود که مرورگر بتواند پخش رسانه را آغاز کند.

```
audio.addEventListener("canplay", function () {

    console.log("Audio Can Play");

});
```

### **17.9. waiting**

هنگامی اجرا می‌شود که پخش به دلیل در دسترس نبودن داده متوقف و منتظر دریافت داده بیشتر شود.

```
audio.addEventListener("waiting", function () {

    console.log("Waiting For Audio Data");

});
```

### **17.10. error**

هنگامی اجرا می‌شود که هنگام دریافت یا پردازش فایل صوتی خطایی رخ دهد.

```
audio.addEventListener("error", function () {

    console.log("Audio Error");

});
```

### **جدول رویدادها**

|Event|زمان اجرا|
|---|---|
|`play`|شروع پخش|
|`pause`|توقف پخش|
|`ended`|پایان فایل|
|`timeupdate`|تغییر موقعیت پخش|
|`volumechange`|تغییر میزان یا وضعیت صدا|
|`loadedmetadata`|بارگذاری Metadata|
|`loadeddata`|بارگذاری داده فعلی|
|`canplay`|امکان شروع پخش|
|`waiting`|انتظار برای داده بیشتر|
|`error`|بروز خطا|
|`playing`|شروع واقعی پخش پس از آماده شدن|
|`seeking`|شروع جست‌وجو در فایل|
|`seeked`|پایان جست‌وجو|
|`ratechange`|تغییر سرعت پخش|
|`stalled`|متوقف شدن دریافت داده|
|`suspend`|تعلیق دریافت داده|

**نکته:** رویداد `play` با `playing` یکسان نیست. رویداد `play` نشان می‌دهد درخواست پخش آغاز شده است؛ اما `playing` زمانی اجرا می‌شود که پخش واقعاً بتواند ادامه پیدا کند.

## **18. ساخت کنترل‌های سفارشی برای Audio**

به‌جای استفاده از کنترل‌های پیش‌فرض مرورگر، می‌توانیم با HTML، CSS و JavaScript یک Audio Player اختصاصی طراحی کنیم.

برای مثال:

- دکمه Play
    
- دکمه Pause
    
- دکمه Mute
    
- کنترل میزان صدا
    
- نمایش زمان فعلی
    
- نمایش مدت‌زمان کل
    
- نوار پیشرفت
    

### **مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">

    <title>Custom Audio Player</title>

</head>
<body>

    <h1>My Audio Player</h1>

    <audio id="audio">

        <source
            src="music.mp3"
            type="audio/mpeg">

    </audio>

    <button onclick="playAudio()">
        Play
    </button>

    <button onclick="pauseAudio()">
        Pause
    </button>

    <button onclick="muteAudio()">
        Mute
    </button>

    <button onclick="unmuteAudio()">
        Unmute
    </button>

    <br><br>

    <label for="volume">
        Volume:
    </label>

    <input
        type="range"
        id="volume"
        min="0"
        max="1"
        step="0.01"
        value="1">

    <br><br>

    <p id="time">
        0 / 0
    </p>

    <script>

        const audio = document.getElementById("audio");

        const volume = document.getElementById("volume");

        const time = document.getElementById("time");

        function playAudio() {

            audio.play().catch(function(error) {

                console.log("Playback Error:", error);

            });

        }

        function pauseAudio() {

            audio.pause();

        }

        function muteAudio() {

            audio.muted = true;

        }

        function unmuteAudio() {

            audio.muted = false;

        }

        volume.addEventListener("input", function() {

            audio.volume = Number(volume.value);

        });

        audio.addEventListener("timeupdate", function() {

            time.textContent =
                audio.currentTime.toFixed(2) +
                " / " +
                (Number.isFinite(audio.duration)
                    ? audio.duration.toFixed(2)
                    : "0");

        });

    </script>

</body>
</html>
```

### **بررسی عملکرد**

- `playAudio()` پخش فایل را آغاز می‌کند.
    
- `pauseAudio()` پخش را متوقف می‌کند.
    
- `muteAudio()` صدا را قطع می‌کند.
    
- `unmuteAudio()` صدا را فعال می‌کند.
    
- کنترل Range میزان صدا را تغییر می‌دهد.
    
- رویداد `timeupdate` زمان فعلی پخش را به‌روزرسانی می‌کند.
    

## **19. ساخت Progress Bar برای Audio**

یکی از قابلیت‌های مهم پخش‌کننده‌های صوتی، نمایش میزان پیشرفت پخش است.

برای این کار می‌توانیم از عنصر `<input type="range">` استفاده کنیم.

### **مثال**

```
<audio id="audio" controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>

<input
    type="range"
    id="progress"
    min="0"
    max="100"
    value="0">

<script>

    const audio = document.getElementById("audio");

    const progress = document.getElementById("progress");

    audio.addEventListener("timeupdate", function() {

        if (Number.isFinite(audio.duration) && audio.duration > 0) {

            progress.value =
                (audio.currentTime / audio.duration) * 100;

        }

    });

    progress.addEventListener("input", function() {

        if (Number.isFinite(audio.duration)) {

            audio.currentTime =
                (progress.value / 100) * audio.duration;

        }

    });

</script>
```

### **توضیح منطق کد**

برای محاسبه درصد پیشرفت از فرمول زیر استفاده می‌کنیم:

\[ Progress = \frac{CurrentTime}{Duration} \times 100 \]

برای مثال:

- مدت‌زمان فایل: 100 ثانیه
    
- زمان فعلی پخش: 40 ثانیه
    
- میزان پیشرفت: 40 درصد
    

با تغییر مقدار Range نیز موقعیت پخش تغییر می‌کند.

**نکته:** برای فایل‌های زنده یا فایل‌هایی که مدت‌زمان مشخصی ندارند، باید پیش از محاسبه درصد، وضعیت `duration` بررسی شود.

## **20. تفاوت Audio و Video**

هر دو عنصر `<audio>` و `<video>` برای پخش رسانه در HTML5 استفاده می‌شوند؛ اما کاربرد آن‌ها متفاوت است.

|ویژگی|Audio|Video|
|---|---|---|
|تگ|`<audio>`|`<video>`|
|کاربرد|پخش صدا|پخش تصویر و صدا|
|نمایش تصویر|خیر|بله|
|ویژگی Controls|بله|بله|
|ویژگی Autoplay|بله|بله|
|ویژگی Muted|بله|بله|
|ویژگی Loop|بله|بله|
|ویژگی Preload|بله|بله|
|پشتیبانی از Source|بله|بله|
|پشتیبانی از Track|برای Text Track استاندارد کاربرد اصلی ندارد|بله|

### **مثال Audio**

```
<audio controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>
```

### **مثال Video**

```
<video controls width="500">

    <source src="movie.mp4" type="video/mp4">

</video>
```

**نکته:** بسیاری از ویژگی‌ها و متدهای DOM در Audio و Video مشترک هستند؛ زیرا هر دو از قابلیت‌های HTMLMediaElement استفاده می‌کنند.

## **21. نکات مهم در استفاده از HTML Audio**

### **1. همیشه فرمت جایگزین در نظر بگیرید**

اگر فایل صوتی برای همه مرورگرهای هدف مناسب نباشد، بهتر است چند منبع با فرمت‌های مختلف معرفی کنید.

### **2. از Autoplay غیرضروری خودداری کنید**

پخش خودکار صدا می‌تواند تجربه کاربری را مختل کند.

### **3. از Controls استفاده کنید**

اگر کاربر باید فایل را کنترل کند، بهتر است کنترل‌های استاندارد نمایش داده شوند.

### **4. به حجم فایل توجه کنید**

فایل‌های صوتی بزرگ می‌توانند زمان بارگذاری صفحه را افزایش دهند.

### **5. از Preload مناسب استفاده کنید**

برای فایل‌هایی که احتمال پخش آن‌ها کم است، مقدار `none` می‌تواند به کاهش دریافت غیرضروری داده کمک کند.

### **6. از پیام جایگزین استفاده کنید**

متن داخل عنصر Audio برای مرورگرهایی که از این عنصر پشتیبانی نمی‌کنند مفید است.

### **7. MIME Type صحیح باشد**

وب‌سرور باید فایل صوتی را با MIME Type مناسب ارائه کند.

### **8. برای محتوای صوتی مهم، متن جایگزین ارائه دهید**

برای فایل‌های صوتی حاوی اطلاعات مهم، ارائه Transcript می‌تواند به دسترس‌پذیری کمک کند.

### **9. از فرمت مناسب استفاده کنید**

فرمت انتخابی باید با توجه به کیفیت، حجم و پشتیبانی مرورگر انتخاب شود.

### **10. خطاهای پخش را مدیریت کنید**

در پروژه‌های واقعی بهتر است رویداد `error` را مدیریت کنیم تا در صورت بروز مشکل، پیام مناسبی به کاربر نمایش داده شود.

## **22. اشتباهات رایج**

### **اشتباه 1: فراموش کردن Controls**

```
<audio src="music.mp3"></audio>
```

مشکل: کاربر کنترل استانداردی برای پخش فایل نمی‌بیند.

روش بهتر:

```
<audio src="music.mp3" controls></audio>
```

### **اشتباه 2: استفاده از مسیر اشتباه**

```
<audio controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

اگر فایل در پوشه دیگری باشد، مرورگر نمی‌تواند آن را پیدا کند.

روش صحیح باید با ساختار پروژه هماهنگ باشد:

```
<audio controls>
    <source src="audio/music.mp3" type="audio/mpeg">
</audio>
```

### **اشتباه 3: معرفی MIME Type اشتباه**

```
<source src="music.mp3" type="audio/ogg">
```

روش صحیح:

```
<source src="music.mp3" type="audio/mpeg">
```

### **اشتباه 4: استفاده نادرست از Autoplay**

```
<audio autoplay controls>
    <source src="music.mp3" type="audio/mpeg">
</audio>
```

مشکل: مرورگر ممکن است پخش خودکار را مسدود کند.

راه‌حل: برای پخش، تعامل کاربر را در نظر بگیرید و از Autoplay فقط در صورت نیاز استفاده کنید.

### **اشتباه 5: فراموش کردن بررسی Duration**

```
const percent =
    (audio.currentTime / audio.duration) * 100;
```

مشکل: ممکن است مدت‌زمان فایل هنوز مشخص نشده باشد.

روش بهتر:

```
if (
    Number.isFinite(audio.duration) &&
    audio.duration > 0
) {

    const percent =
        (audio.currentTime / audio.duration) * 100;

}
```

### **اشتباه 6: مدیریت نکردن Promise مربوط به Play**

```
audio.play();
```

این متد ممکن است به دلایل مختلف با خطا مواجه شود.

روش بهتر:

```
audio.play().catch(function(error) {

    console.log("Playback Failed:", error);

});
```

## **23. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Audio|صدا|
|Audio Element|عنصر صوتی HTML|
|Audio Player|پخش‌کننده صوتی|
|Source|منبع فایل|
|Controls|کنترل‌های پخش|
|Autoplay|پخش خودکار|
|Muted|بی‌صدا|
|Loop|تکرار|
|Preload|بارگذاری اولیه|
|Metadata|فراداده|
|MIME Type|نوع رسانه‌ای فایل|
|MP3|فرمت فشرده صوتی|
|Ogg|قالب رسانه‌ای آزاد|
|WAV|قالب فایل صوتی|
|Codec|کدگذار و رمزگشا|
|Container|قالب نگهداری داده رسانه‌ای|
|Lossy Compression|فشرده‌سازی با اتلاف کیفیت|
|Lossless Compression|فشرده‌سازی بدون اتلاف کیفیت|
|Playback|پخش رسانه|
|Duration|مدت‌زمان|
|Current Time|زمان فعلی پخش|
|Volume|میزان صدا|
|Playback Rate|سرعت پخش|
|Progress Bar|نوار پیشرفت|
|Event|رویداد|
|Method|متد|
|Property|ویژگی|
|Promise|سازوکار مدیریت عملیات ناهمگام|
|Transcript|متن کامل محتوای گفتاری|
|Accessibility|دسترس‌پذیری|

## **24. تمرین‌های عملی**

### **تمرین 1: ساخت Audio Player ساده**

یک صفحه HTML بسازید که فایل `music.mp3` را پخش کند.

شرایط:

- از عنصر `<audio>` استفاده کنید.
    
- ویژگی `controls` فعال باشد.
    
- یک عنوان برای پخش‌کننده قرار دهید.
    
- متن جایگزین برای مرورگرهای ناسازگار داشته باشید.
    

### **تمرین 2: استفاده از چند فرمت**

یک Audio Player بسازید که از فرمت‌های MP3، Ogg و WAV پشتیبانی کند.

شرایط:

- برای هر فایل از یک عنصر `<source>` استفاده کنید.
    
- MIME Type صحیح باشد.
    
- کنترل‌های پخش فعال باشند.
    

### **تمرین 3: ساخت پخش‌کننده تکرارشونده**

یک فایل صوتی بسازید که:

- کنترل‌های پخش داشته باشد.
    
- پس از پایان دوباره از ابتدا پخش شود.
    
- در ابتدا بی‌صدا باشد.
    

### **تمرین 4: کنترل صدا با JavaScript**

یک صفحه بسازید که دارای دکمه‌های زیر باشد:

- Play
    
- Pause
    
- Mute
    
- Unmute
    

### **تمرین 5: نمایش زمان پخش**

با JavaScript اطلاعات زیر را نمایش دهید:

- زمان فعلی پخش
    
- مدت‌زمان کل فایل
    
- درصد پیشرفت پخش
    

### **تمرین 6: ساخت Volume Slider**

یک کنترل Range طراحی کنید که با تغییر مقدار آن، میزان صدای فایل صوتی تغییر کند.

### **تمرین 7: مدیریت رویدادها**

با استفاده از `addEventListener()` رویدادهای زیر را مدیریت کنید:

- `play`
    
- `pause`
    
- `ended`
    
- `volumechange`
    

هنگام اجرای هر رویداد، پیام مناسبی در Console نمایش دهید.

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Simple Audio Player</title>
</head>
<body>

    <h1>My Music</h1>

    <audio controls>

        <source
            src="music.mp3"
            type="audio/mpeg">

        Your browser does not support the audio element.

    </audio>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<audio controls>

    <source
        src="music.mp3"
        type="audio/mpeg">

    <source
        src="music.ogg"
        type="audio/ogg">

    <source
        src="music.wav"
        type="audio/wav">

    Your browser does not support audio.

</audio>
```

### **پاسخ تمرین 3**

```
<audio controls loop muted>

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>
```

### **پاسخ تمرین 4**

```
<audio id="audio" controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>

<button onclick="playAudio()">Play</button>

<button onclick="pauseAudio()">Pause</button>

<button onclick="muteAudio()">Mute</button>

<button onclick="unmuteAudio()">Unmute</button>

<script>

    const audio = document.getElementById("audio");

    function playAudio() {

        audio.play().catch(function(error) {

            console.log(error);

        });

    }

    function pauseAudio() {

        audio.pause();

    }

    function muteAudio() {

        audio.muted = true;

    }

    function unmuteAudio() {

        audio.muted = false;

    }

</script>
```

### **پاسخ تمرین 5**

```
<audio id="audio" controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>

<p id="currentTime">Current Time: 0</p>

<p id="duration">Duration: 0</p>

<p id="progress">Progress: 0%</p>

<script>

    const audio = document.getElementById("audio");

    const currentTime = document.getElementById("currentTime");

    const duration = document.getElementById("duration");

    const progress = document.getElementById("progress");

    audio.addEventListener("loadedmetadata", function() {

        duration.textContent =
            "Duration: " + audio.duration.toFixed(2);

    });

    audio.addEventListener("timeupdate", function() {

        currentTime.textContent =
            "Current Time: " + audio.currentTime.toFixed(2);

        if (
            Number.isFinite(audio.duration) &&
            audio.duration > 0
        ) {

            const percent =
                (audio.currentTime / audio.duration) * 100;

            progress.textContent =
                "Progress: " + percent.toFixed(2) + "%";

        }

    });

</script>
```

### **پاسخ تمرین 6**

```
<audio id="audio" controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>

<label for="volume">Volume:</label>

<input
    type="range"
    id="volume"
    min="0"
    max="1"
    step="0.01"
    value="1">

<script>

    const audio = document.getElementById("audio");

    const volume = document.getElementById("volume");

    volume.addEventListener("input", function() {

        audio.volume = Number(volume.value);

    });

</script>
```

### **پاسخ تمرین 7**

```
<audio id="audio" controls>

    <source src="music.mp3" type="audio/mpeg">

</audio>

<script>

    const audio = document.getElementById("audio");

    audio.addEventListener("play", function() {

        console.log("Audio Started");

    });

    audio.addEventListener("pause", function() {

        console.log("Audio Paused");

    });

    audio.addEventListener("ended", function() {

        console.log("Audio Finished");

    });

    audio.addEventListener("volumechange", function() {

        console.log("Volume Changed");

    });

</script>
```

## **26. Mini Project: ساخت Music Player**

در این پروژه یک پخش‌کننده موسیقی ساده با HTML، CSS و JavaScript می‌سازیم.

### **امکانات پروژه**

- پخش موسیقی
    
- توقف موسیقی
    
- رفتن به ابتدای فایل
    
- نمایش نام آهنگ
    
- نمایش زمان فعلی
    
- نمایش مدت‌زمان کل
    
- نوار پیشرفت
    
- تغییر موقعیت پخش
    
- تنظیم میزان صدا
    
- قطع و فعال کردن صدا
    
- تکرار آهنگ
    

### **ساختار پروژه**

```
music-player/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── audio/
    ├── song1.mp3
    └── song2.mp3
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

    <title>Music Player</title>

    <link rel="stylesheet" href="css/style.css">

</head>
<body>

    <main class="player">

        <h1>Music Player</h1>

        <h2 id="songName">Song 1</h2>

        <audio id="audio">

            <source
                src="audio/song1.mp3"
                type="audio/mpeg">

        </audio>

        <div class="controls">

            <button id="playBtn">
                Play
            </button>

            <button id="pauseBtn">
                Pause
            </button>

            <button id="restartBtn">
                Restart
            </button>

            <button id="muteBtn">
                Mute
            </button>

            <button id="loopBtn">
                Loop
            </button>

        </div>

        <div class="progress-container">

            <span id="currentTime">
                0:00
            </span>

            <input
                type="range"
                id="progress"
                min="0"
                max="100"
                value="0">

            <span id="duration">
                0:00
            </span>

        </div>

        <div class="volume-container">

            <label for="volume">
                Volume
            </label>

            <input
                type="range"
                id="volume"
                min="0"
                max="1"
                step="0.01"
                value="1">

        </div>

        <p id="status">
            Ready
        </p>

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
    background: #e2e8f0;
    margin: 0;
    min-height: 100vh;

    display: flex;
    align-items: center;
    justify-content: center;
}

.player {
    width: 90%;
    max-width: 500px;
    background: white;
    padding: 30px;
    border-radius: 15px;
    text-align: center;
}

h1 {
    color: #1e293b;
}

h2 {
    color: #475569;
}

.controls {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    margin: 25px 0;
}

button {
    border: none;
    padding: 10px 15px;
    background: #2563eb;
    color: white;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background: #1d4ed8;
}

.progress-container {
    display: flex;
    align-items: center;
    gap: 10px;
}

#progress {
    flex: 1;
}

.volume-container {
    margin-top: 20px;
}

#status {
    color: #475569;
    margin-top: 20px;
}
```

### **فایل js/script.js**

```
const audio = document.getElementById("audio");

const playBtn = document.getElementById("playBtn");

const pauseBtn = document.getElementById("pauseBtn");

const restartBtn = document.getElementById("restartBtn");

const muteBtn = document.getElementById("muteBtn");

const loopBtn = document.getElementById("loopBtn");

const progress = document.getElementById("progress");

const volume = document.getElementById("volume");

const currentTime = document.getElementById("currentTime");

const duration = document.getElementById("duration");

const status = document.getElementById("status");

// Format Time

function formatTime(seconds) {

    if (!Number.isFinite(seconds)) {
        return "0:00";
    }

    const minutes = Math.floor(seconds / 60);

    const remainingSeconds =
        Math.floor(seconds % 60);

    return minutes + ":" +
        String(remainingSeconds).padStart(2, "0");

}

// Play

playBtn.addEventListener("click", function() {

    audio.play().catch(function(error) {

        status.textContent = "Playback Failed";

        console.log(error);

    });

});

// Pause

pauseBtn.addEventListener("click", function() {

    audio.pause();

});

// Restart

restartBtn.addEventListener("click", function() {

    audio.currentTime = 0;

    audio.play().catch(function(error) {

        console.log(error);

    });

});

// Mute

muteBtn.addEventListener("click", function() {

    audio.muted = !audio.muted;

    muteBtn.textContent =
        audio.muted ? "Unmute" : "Mute";

});

// Loop

loopBtn.addEventListener("click", function() {

    audio.loop = !audio.loop;

    loopBtn.textContent =
        audio.loop ? "Loop: ON" : "Loop: OFF";

});

// Volume

volume.addEventListener("input", function() {

    audio.volume = Number(volume.value);

});

// Loaded Metadata

audio.addEventListener("loadedmetadata", function() {

    duration.textContent =
        formatTime(audio.duration);

});

// Update Progress

audio.addEventListener("timeupdate", function() {

    currentTime.textContent =
        formatTime(audio.currentTime);

    if (
        Number.isFinite(audio.duration) &&
        audio.duration > 0
    ) {

        progress.value =
            (audio.currentTime / audio.duration) * 100;

    }

});

// Seek

progress.addEventListener("input", function() {

    if (Number.isFinite(audio.duration)) {

        audio.currentTime =
            (progress.value / 100) * audio.duration;

    }

});

// Events

audio.addEventListener("play", function() {

    status.textContent = "Playing";

});

audio.addEventListener("pause", function() {

    status.textContent = "Paused";

});

audio.addEventListener("ended", function() {

    status.textContent = "Finished";

});

audio.addEventListener("error", function() {

    status.textContent = "Audio Loading Error";

});
```

### **نکات پروژه**

- فایل‌های صوتی باید در پوشه `audio` قرار بگیرند.
    
- نام فایل‌ها باید با مسیرهای نوشته‌شده در HTML هماهنگ باشد.
    
- در صورت استفاده از فایل‌های دیگر باید مسیر آن‌ها را تغییر دهید.
    
- مقدار `currentTime` موقعیت پخش را کنترل می‌کند.
    
- مقدار `volume` میزان صدا را کنترل می‌کند.
    
- مقدار `loop` تکرار پخش را مدیریت می‌کند.
    
- رویداد `timeupdate` برای به‌روزرسانی Progress Bar استفاده شده است.
    
- رویداد `loadedmetadata` برای دریافت مدت‌زمان فایل استفاده می‌شود.
    

## **27. سوالات ارزیابی**

**سوال 1:** عنصر `<audio>` چه کاربردی دارد؟

**سوال 2:** ویژگی `controls` چه کاری انجام می‌دهد؟

**سوال 3:** تفاوت استفاده از `src` مستقیم و عنصر `<source>` چیست؟

**سوال 4:** چرا ممکن است برای یک Audio چند عنصر `<source>` تعریف کنیم؟

**سوال 5:** ویژگی `type` چه اطلاعاتی را مشخص می‌کند؟

**سوال 6:** MIME Type فایل MP3 چیست؟

**سوال 7:** MIME Type فایل Ogg چیست؟

**سوال 8:** MIME Type فایل WAV چیست؟

**سوال 9:** ویژگی `autoplay` چه کاربردی دارد؟

**سوال 10:** چرا ممکن است مرورگر از پخش خودکار صدا جلوگیری کند؟

**سوال 11:** ویژگی `muted` چه کاری انجام می‌دهد؟

**سوال 12:** ویژگی `loop` چه کاربردی دارد؟

**سوال 13:** تفاوت مقادیر `none`، `metadata` و `auto` در ویژگی `preload` چیست؟

**سوال 14:** تفاوت Container و Codec چیست؟

**سوال 15:** متد `play()` چه کاری انجام می‌دهد؟

**سوال 16:** متد `pause()` چه کاربردی دارد؟

**سوال 17:** ویژگی `currentTime` چه اطلاعاتی را مشخص می‌کند؟

**سوال 18:** ویژگی `duration` چه کاربردی دارد؟

**سوال 19:** محدوده مجاز ویژگی `volume` چیست؟

**سوال 20:** ویژگی `playbackRate` چه کاری انجام می‌دهد؟

**سوال 21:** تفاوت `paused` و `ended` چیست؟

**سوال 22:** رویداد `timeupdate` چه زمانی اجرا می‌شود؟

**سوال 23:** رویداد `loadedmetadata` چه اطلاعاتی را در اختیار ما قرار می‌دهد؟

**سوال 24:** تفاوت رویدادهای `play` و `playing` چیست؟

**سوال 25:** چگونه با JavaScript میزان صدای یک فایل را تغییر می‌دهیم؟

**سوال 26:** چگونه موقعیت پخش یک فایل صوتی را به ثانیه 30 منتقل می‌کنیم؟

**سوال 27:** چگونه می‌توانیم یک Progress Bar برای Audio ایجاد کنیم؟

**سوال 28:** تفاوت Audio و Video چیست؟

**سوال 29:** چرا بهتر است برای فایل‌های صوتی مهم Transcript ارائه کنیم؟

**سوال 30:** چگونه با JavaScript خطاهای مربوط به پخش فایل صوتی را مدیریت می‌کنیم؟

## **28. جمع‌بندی فصل**

در این فصل با نحوه استفاده از فایل‌های صوتی در HTML5 آشنا شدیم.

مهم‌ترین نکات:

- عنصر `<audio>` برای پخش فایل‌های صوتی استفاده می‌شود.
    
- ویژگی `src` مسیر فایل صوتی را مشخص می‌کند.
    
- ویژگی `controls` کنترل‌های استاندارد پخش را نمایش می‌دهد.
    
- عنصر `<source>` برای معرفی یک یا چند منبع صوتی استفاده می‌شود.
    
- ویژگی `type` نوع رسانه و MIME Type را مشخص می‌کند.
    
- ویژگی `autoplay` درخواست پخش خودکار را ثبت می‌کند.
    
- ویژگی `muted` صدای رسانه را قطع می‌کند.
    
- ویژگی `loop` باعث تکرار پخش می‌شود.
    
- ویژگی `preload` رفتار بارگذاری اولیه را مشخص می‌کند.
    
- فرمت‌های رایج صوتی HTML5 شامل MP3، Ogg و WAV هستند.
    
- MIME Type فایل MP3 برابر `audio/mpeg` است.
    
- MIME Type فایل Ogg برابر `audio/ogg` است.
    
- MIME Type فایل WAV برابر `audio/wav` است.
    
- با Audio DOM می‌توانیم فایل صوتی را با JavaScript مدیریت کنیم.
    
- متدهای `play()`، `pause()` و `load()` برای کنترل پخش استفاده می‌شوند.
    
- ویژگی‌های `currentTime`، `duration`، `volume` و `playbackRate` اطلاعات و وضعیت فایل را کنترل می‌کنند.
    
- رویدادهایی مانند `play`، `pause`، `ended` و `timeupdate` برای تشخیص اتفاقات پخش استفاده می‌شوند.
    
- با ترکیب HTML، CSS و JavaScript می‌توانیم Audio Player اختصاصی بسازیم.
    

**نکته نهایی:** عنصر `<audio>` یکی از ابزارهای مهم HTML5 برای ارائه محتوای چندرسانه‌ای است. با ترکیب آن با JavaScript می‌توانیم از یک پخش‌کننده ساده به یک سیستم کامل مدیریت موسیقی، پادکست و فایل‌های صوتی برسیم.

---