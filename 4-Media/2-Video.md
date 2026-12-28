# **فصل 2: HTML Video**

## **1. مقدمه‌ای بر HTML Video**

عنصر `<video>` یکی از عناصر مهم HTML5 است که برای نمایش و پخش فایل‌های ویدئویی در صفحات وب استفاده می‌شود.

با استفاده از این عنصر می‌توانیم ویدئوهای آموزشی، تبلیغاتی، سرگرمی و سایر محتوای تصویری را مستقیماً در صفحات وب قرار دهیم.

پیش از معرفی HTML5، برای پخش ویدئو در مرورگرها معمولاً به افزونه‌های خارجی مانند Flash نیاز بود؛ اما امروزه مرورگرهای مدرن قابلیت پخش مستقیم ویدئو را دارند.

### **کاربردهای عنصر Video**

- نمایش ویدئوهای آموزشی
    
- ساخت صفحات معرفی محصولات
    
- نمایش ویدئوهای تبلیغاتی
    
- ایجاد گالری ویدئویی
    
- نمایش ویدئوهای پس‌زمینه
    
- ساخت پخش‌کننده‌های ویدئویی سفارشی
    

### **Syntax**

```
<video src="movie.mp4"></video>
```

در این مثال:

- `<video>` عنصر ایجاد پخش‌کننده ویدئو است.
    
- `src` مسیر فایل ویدئویی را مشخص می‌کند.
    

البته برای اینکه کاربر بتواند ویدئو را پخش و متوقف کند، بهتر است از ویژگی `controls` استفاده کنیم.

## **2. ساخت اولین Video Player**

برای نمایش یک ویدئو در صفحه HTML از عنصر `<video>` استفاده می‌کنیم.

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Video</title>
</head>
<body>

    <h1>My First Video</h1>

    <video width="400" controls>
        <source src="movie.mp4" type="video/mp4">
        <source src="movie.ogg" type="video/ogg">

        Your browser does not support HTML video.
    </video>

</body>
</html>
```

### **بررسی کد**

```
<video width="400" controls>
```

یک پخش‌کننده ویدئو با عرض 400 پیکسل ایجاد می‌کند.

```
<source src="movie.mp4" type="video/mp4">
```

فایل MP4 را به‌عنوان یکی از منابع ویدئو معرفی می‌کند.

```
<source src="movie.ogg" type="video/ogg">
```

یک منبع جایگزین با فرمت Ogg معرفی می‌کند.

```
Your browser does not support HTML video.
```

این متن در مرورگرهایی نمایش داده می‌شود که عنصر `<video>` را پشتیبانی نمی‌کنند.

**نکته:** متن جایگزین داخل `<video>` برای مرورگرهایی است که عنصر Video را پشتیبانی نمی‌کنند؛ اگر مرورگر عنصر را پشتیبانی کند اما نتواند فایل ویدئو را بارگذاری کند، لزوماً این متن نمایش داده نمی‌شود.

## **3. ویژگی‌های عنصر Video**

عنصر `<video>` دارای ویژگی‌های مختلفی است که نحوه نمایش، اندازه و رفتار پخش ویدئو را کنترل می‌کنند.

### **3.1. ویژگی src**

ویژگی `src` مسیر فایل ویدئویی را مشخص می‌کند.

```
<video src="movie.mp4" controls></video>
```

در این مثال فایل `movie.mp4` به‌عنوان منبع ویدئو انتخاب شده است.

می‌توانیم از مسیر نسبی یا آدرس کامل استفاده کنیم.

```
<video src="videos/movie.mp4" controls></video>
```

```
<video
    src="https://example.com/videos/movie.mp4"
    controls>
</video>
```

### **3.2. ویژگی controls**

ویژگی `controls` کنترل‌های استاندارد پخش ویدئو را نمایش می‌دهد.

```
<video src="movie.mp4" controls></video>
```

کنترل‌های معمول عبارت‌اند از:

- Play: شروع پخش
    
- Pause: توقف موقت
    
- Volume: تنظیم صدا
    
- Seek: جابه‌جایی در زمان ویدئو
    
- Fullscreen: نمایش تمام‌صفحه
    

**نکته:** اگر ویژگی `controls` را حذف کنیم، کنترل‌های استاندارد مرورگر نمایش داده نمی‌شوند؛ اما همچنان می‌توانیم با JavaScript ویدئو را کنترل کنیم.

### **3.3. ویژگی width**

ویژگی `width` عرض پخش‌کننده ویدئو را مشخص می‌کند.

```
<video
    src="movie.mp4"
    width="500"
    controls>
</video>
```

در این مثال عرض پخش‌کننده 500 پیکسل است.

### **3.4. ویژگی height**

ویژگی `height` ارتفاع پخش‌کننده را مشخص می‌کند.

```
<video
    src="movie.mp4"
    width="500"
    height="300"
    controls>
</video>
```

در این مثال:

- عرض برابر 500 پیکسل است.
    
- ارتفاع برابر 300 پیکسل است.
    

**نکته مهم:** تعیین `width` و `height` از ابتدا به مرورگر کمک می‌کند فضای موردنیاز ویدئو را رزرو کند و از جابه‌جایی ناخواسته محتوای صفحه هنگام بارگذاری جلوگیری شود.

### **3.5. حفظ نسبت تصویر**

هر ویدئو دارای نسبت تصویر (Aspect Ratio) است.

برای مثال:

- نسبت `16:9` برای بسیاری از ویدئوهای معمولی استفاده می‌شود.
    
- نسبت `4:3` در برخی ویدئوهای قدیمی دیده می‌شود.
    
- نسبت `1:1` در ویدئوهای مربعی استفاده می‌شود.
    

اگر عرض و ارتفاع را بدون توجه به نسبت اصلی ویدئو تنظیم کنیم، ممکن است تصویر کشیده یا فشرده شود.

روش پیشنهادی:

```
<video
    src="movie.mp4"
    controls
    style="width: 100%; height: auto;">
</video>
```

یا با CSS:

```
video {
    width: 100%;
    height: auto;
}
```

در این حالت ویدئو متناسب با عرض فضای در دسترس نمایش داده می‌شود.

## **4. ویژگی Autoplay**

ویژگی `autoplay` باعث می‌شود مرورگر تلاش کند ویدئو را به‌صورت خودکار پخش کند.

### **Syntax**

```
<video autoplay>
    <source src="movie.mp4" type="video/mp4">
</video>
```

در این مثال مرورگر تلاش می‌کند پس از آماده شدن ویدئو، پخش آن را آغاز کند.

### **مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Autoplay</title>
</head>
<body>

    <h1>Autoplay Video</h1>

    <video width="400" controls autoplay>
        <source src="movie.mp4" type="video/mp4">
    </video>

</body>
</html>
```

### **نکته مهم درباره Autoplay**

مرورگرهای مدرن برای جلوگیری از پخش ناخواسته صدا، محدودیت‌هایی برای Autoplay دارند.

معمولاً پخش خودکار ویدئوی دارای صدا مسدود می‌شود یا به تعامل قبلی کاربر نیاز دارد.

برای اینکه احتمال اجرای خودکار بیشتر شود، از `muted` استفاده می‌کنیم.

```
<video
    width="400"
    controls
    autoplay
    muted>

    <source src="movie.mp4" type="video/mp4">

</video>
```

در این مثال:

- `autoplay` تلاش می‌کند پخش خودکار را آغاز کند.
    
- `muted` صدای ویدئو را از ابتدا قطع می‌کند.
    

**نکته:** حتی استفاده از `muted` نیز تضمین قطعی برای پخش خودکار در تمام مرورگرها و شرایط نیست.

## **5. ویژگی Loop**

ویژگی `loop` مشخص می‌کند که ویدئو پس از پایان، مجدداً از ابتدا پخش شود.

### **Syntax**

```
<video src="movie.mp4" controls loop></video>
```

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Loop</title>
</head>
<body>

    <h1>Loop Video</h1>

    <video width="400" controls loop>
        <source src="movie.mp4" type="video/mp4">
    </video>

</body>
</html>
```

در این مثال، پس از پایان ویدئو، پخش آن دوباره از ابتدا آغاز می‌شود.

### **ترکیب Loop و Autoplay**

می‌توانیم چند ویژگی را هم‌زمان استفاده کنیم.

```
<video
    width="400"
    controls
    autoplay
    muted
    loop>

    <source src="movie.mp4" type="video/mp4">

</video>
```

این ویدئو:

- تلاش می‌کند به‌صورت خودکار پخش شود.
    
- بدون صدا پخش می‌شود.
    
- پس از پایان دوباره از ابتدا شروع می‌شود.
    
- کنترل‌های پخش را نمایش می‌دهد.
    

### **کاربردهای Loop**

- ویدئوهای پس‌زمینه
    
- انیمیشن‌های تکرارشونده
    
- نمایش محصولات
    
- کلیپ‌های کوتاه تبلیغاتی
    
- ویدئوهای تزئینی
    

## **6. فرمت‌های پشتیبانی‌شده Video در HTML5**

برای پخش ویدئو در HTML می‌توانیم از فرمت‌های مختلف استفاده کنیم.

فرمت‌های رایج عبارت‌اند از:

|فرمت|پسوند|MIME Type|
|---|---|---|
|MPEG-4 / MP4|`.mp4`|`video/mp4`|
|Ogg|`.ogg`|`video/ogg`|
|WebM|`.webm`|`video/webm`|

### **6.1. MP4**

MP4 یکی از رایج‌ترین قالب‌های ذخیره‌سازی ویدئو است.

ویژگی‌ها:

- پشتیبانی گسترده در مرورگرها و دستگاه‌ها
    
- فشرده‌سازی مناسب
    
- مناسب برای انتشار ویدئو در وب
    
- معمولاً همراه با کدک H.264 استفاده می‌شود.
    

مثال:

```
<video controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

### **6.2. Ogg**

Ogg یک قالب باز برای محتوای چندرسانه‌ای است.

فایل‌های ویدئویی Ogg معمولاً با پسوند `.ogv` نیز شناخته می‌شوند.

مثال:

```
<video controls>
    <source src="movie.ogg" type="video/ogg">
</video>
```

### **6.3. WebM**

WebM قالبی است که برای استفاده در وب طراحی شده است.

ویژگی‌ها:

- مناسب برای پخش آنلاین
    
- پشتیبانی از کدک‌هایی مانند VP8 و VP9
    
- فشرده‌سازی مناسب
    

مثال:

```
<video controls>
    <source src="movie.webm" type="video/webm">
</video>
```

**نکته تخصصی:** فرمت Container و Codec دو مفهوم متفاوت هستند. Container مانند MP4 یا WebM ساختار نگهداری داده‌ها را مشخص می‌کند، درحالی‌که Codec روش فشرده‌سازی و رمزگشایی تصویر و صدا را مشخص می‌کند. بنابراین صرفاً یکسان بودن پسوند فایل، تضمین‌کننده سازگاری آن با تمام مرورگرها نیست.

## **7. استفاده از چند منبع ویدئویی با Source**

یکی از مشکلات استفاده مستقیم از `src` این است که ممکن است مرورگر کاربر از فرمت یا کدک فایل موردنظر پشتیبانی نکند.

برای افزایش سازگاری می‌توانیم چند منبع مختلف برای یک ویدئو معرفی کنیم.

برای این کار از عنصر `<source>` استفاده می‌کنیم.

### **Syntax**

```
<video controls>

    <source src="movie.mp4" type="video/mp4">

    <source src="movie.webm" type="video/webm">

    <source src="movie.ogg" type="video/ogg">

</video>
```

### **نحوه عملکرد**

مرورگر منابع را به ترتیب بررسی می‌کند و تلاش می‌کند اولین منبع قابل استفاده را پخش کند.

برای مثال:

```
<video width="500" controls>

    <source src="movie.mp4" type="video/mp4">

    <source src="movie.webm" type="video/webm">

    Your browser does not support HTML video.

</video>
```

در این مثال:

- منبع اول MP4 است.
    
- منبع دوم WebM است.
    
- اگر هیچ منبعی قابل استفاده نباشد، مرورگر ممکن است پیام خطای مناسبی ارائه کند؛ متن جایگزین نیز برای مرورگرهای فاقد پشتیبانی از خود عنصر Video در نظر گرفته شده است.
    

### **ویژگی‌های Source**

|ویژگی|کاربرد|
|---|---|
|`src`|آدرس فایل ویدئویی|
|`type`|نوع MIME فایل|

**نکته:** منابع جایگزین باید محتوای یکسانی داشته باشند؛ یعنی مثلاً نسخه‌های MP4 و WebM یک ویدئو باشند، نه دو ویدئوی متفاوت.

## **8. تفاوت src در Video و Source**

برای معرفی فایل ویدئویی دو روش رایج داریم.

### **روش اول: استفاده مستقیم از src**

```
<video
    src="movie.mp4"
    controls>
</video>
```

در این روش فقط یک منبع معرفی می‌کنیم.

### **روش دوم: استفاده از Source**

```
<video controls>

    <source
        src="movie.mp4"
        type="video/mp4">

    <source
        src="movie.webm"
        type="video/webm">

</video>
```

در این روش چند منبع جایگزین معرفی می‌کنیم.

### **مقایسه**

|ویژگی|استفاده مستقیم از src|استفاده از Source|
|---|---|---|
|معرفی یک فایل|بله|بله|
|معرفی چند فایل جایگزین|خیر|بله|
|مشخص کردن MIME Type|از طریق HTML قابل تعیین نیست|با `type`|
|سازگاری با فرمت‌های مختلف|محدودتر|انعطاف‌پذیرتر|
|کاربرد|پروژه‌های ساده|پروژه‌های عمومی و حرفه‌ای|

**پیشنهاد:** در پروژه‌هایی که سازگاری مرورگر اهمیت دارد، استفاده از `<source>` انتخاب مناسب‌تری است.

## **9. ارتباط HTML Video با JavaScript**

یکی از قابلیت‌های مهم عنصر `<video>` این است که می‌توانیم با JavaScript آن را کنترل کنیم.

HTML برای ساخت پخش‌کننده ویدئو استفاده می‌شود و JavaScript امکان کنترل رفتار آن را فراهم می‌کند.

برای مثال می‌توانیم:

- ویدئو را پخش کنیم.
    
- پخش ویدئو را متوقف کنیم.
    
- اندازه نمایش ویدئو را تغییر دهیم.
    
- سرعت پخش را تنظیم کنیم.
    
- میزان صدا را تغییر دهیم.
    
- زمان فعلی پخش را دریافت کنیم.
    

### **9.1. متد play()**

برای شروع پخش ویدئو استفاده می‌شود.

```
video.play();
```

### **9.2. متد pause()**

برای توقف موقت پخش ویدئو استفاده می‌شود.

```
video.pause();
```

### **9.3. ویژگی currentTime**

زمان فعلی پخش ویدئو را برحسب ثانیه مشخص می‌کند.

```
video.currentTime = 10;
```

در این مثال زمان پخش به ثانیه 10 منتقل می‌شود.

### **9.4. ویژگی duration**

مدت‌زمان کل ویدئو را برحسب ثانیه مشخص می‌کند.

```
console.log(video.duration);
```

### **9.5. ویژگی volume**

میزان صدای ویدئو را مشخص می‌کند.

مقدار آن بین `0` و `1` است.

```
video.volume = 0.5;
```

در این مثال میزان صدا روی 50 درصد قرار می‌گیرد.

### **9.6. ویژگی playbackRate**

سرعت پخش ویدئو را مشخص می‌کند.

```
video.playbackRate = 2;
```

در این مثال ویدئو با سرعت 2 برابر پخش می‌شود.

### **9.7. ویژگی muted**

وضعیت قطع بودن صدای ویدئو را مشخص می‌کند.

```
video.muted = true;
```

برای فعال کردن مجدد صدا:

```
video.muted = false;
```

## **10. مثال عملی: ساخت Video Player با JavaScript**

در این مثال یک پخش‌کننده ویدئو ایجاد می‌کنیم که کاربر بتواند با دکمه‌های مختلف آن را کنترل کند.

### **کد HTML**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JavaScript Video Player</title>
</head>
<body>

    <h1>My Video Player</h1>

    <video id="myVideo" width="500" controls>
        <source src="movie.mp4" type="video/mp4">
    </video>

    <br><br>

    <button onclick="playVideo()">Play</button>

    <button onclick="pauseVideo()">Pause</button>

    <button onclick="makeBig()">Big</button>

    <button onclick="makeSmall()">Small</button>

    <button onclick="makeNormal()">Normal</button>

    <script>

        const video = document.getElementById("myVideo");

        function playVideo() {
            video.play();
        }

        function pauseVideo() {
            video.pause();
        }

        function makeBig() {
            video.width = 700;
        }

        function makeSmall() {
            video.width = 300;
        }

        function makeNormal() {
            video.width = 500;
        }

    </script>

</body>
</html>
```

### **بررسی کد**

```
const video = document.getElementById("myVideo");
```

عنصر Video را با استفاده از شناسه آن انتخاب می‌کنیم.

```
function playVideo() {
    video.play();
}
```

با اجرای این تابع، پخش ویدئو آغاز می‌شود.

```
function pauseVideo() {
    video.pause();
}
```

با اجرای این تابع، پخش ویدئو متوقف می‌شود.

```
function makeBig() {
    video.width = 700;
}
```

عرض ویدئو به 700 پیکسل تغییر می‌کند.

```
function makeSmall() {
    video.width = 300;
}
```

عرض ویدئو به 300 پیکسل تغییر می‌کند.

```
function makeNormal() {
    video.width = 500;
}
```

عرض ویدئو به 500 پیکسل بازمی‌گردد.

**نکته:** متد `play()` ممکن است به دلایل مختلفی مانند محدودیت‌های Autoplay یا خطای بارگذاری فایل با شکست مواجه شود. در پروژه‌های واقعی بهتر است Promise برگشتی آن مدیریت شود.

## **11. رویدادهای مهم Video**

عنصر Video از رویدادهای مختلفی پشتیبانی می‌کند.

رویدادها به ما اجازه می‌دهند هنگام اتفاق افتادن یک وضعیت مشخص، کدی را اجرا کنیم.

|Event|توضیح|
|---|---|
|`play`|زمانی که پخش آغاز می‌شود|
|`pause`|زمانی که پخش متوقف می‌شود|
|`ended`|زمانی که ویدئو به پایان می‌رسد|
|`timeupdate`|زمانی که زمان پخش تغییر می‌کند|
|`volumechange`|زمانی که صدا یا وضعیت Mute تغییر می‌کند|
|`loadedmetadata`|زمانی که اطلاعات اولیه ویدئو بارگذاری می‌شود|
|`canplay`|زمانی که ویدئو برای پخش آماده است|
|`waiting`|زمانی که پخش منتظر دریافت داده است|
|`error`|زمانی که خطایی در رسانه رخ می‌دهد|

### **مثال: تشخیص شروع پخش**

```
<video id="myVideo" width="500" controls>
    <source src="movie.mp4" type="video/mp4">
</video>

<script>
    const video = document.getElementById("myVideo");

    video.addEventListener("play", function () {
        console.log("Video Started!");
    });
</script>
```

### **مثال: تشخیص پایان ویدئو**

```
video.addEventListener("ended", function () {
    console.log("Video Finished!");
});
```

### **مثال: نمایش زمان پخش**

```
<video id="myVideo" width="500" controls>
    <source src="movie.mp4" type="video/mp4">
</video>

<p id="time">Current Time: 0</p>

<script>
    const video = document.getElementById("myVideo");
    const time = document.getElementById("time");

    video.addEventListener("timeupdate", function () {

        time.textContent =
            "Current Time: " +
            Math.floor(video.currentTime);

    });
</script>
```

در این مثال با تغییر موقعیت پخش، زمان فعلی ویدئو نیز به‌روزرسانی می‌شود.

## **12. ویژگی‌های مهم Video DOM**

مرورگرها از طریق HTML DOM مجموعه‌ای از متدها، ویژگی‌ها و رویدادها را برای مدیریت ویدئو در اختیار JavaScript قرار می‌دهند.

### **متدها**

|Method|کاربرد|
|---|---|
|`play()`|شروع پخش|
|`pause()`|توقف موقت|
|`load()`|بارگذاری مجدد منبع رسانه|

### **ویژگی‌ها**

|Property|کاربرد|
|---|---|
|`currentTime`|زمان فعلی پخش|
|`duration`|مدت‌زمان کل ویدئو|
|`paused`|مشخص کردن وضعیت توقف|
|`ended`|مشخص کردن پایان پخش|
|`volume`|میزان صدا|
|`muted`|وضعیت قطع صدا|
|`playbackRate`|سرعت پخش|
|`currentSrc`|آدرس منبع انتخاب‌شده|
|`videoWidth`|عرض اصلی ویدئو|
|`videoHeight`|ارتفاع اصلی ویدئو|
|`readyState`|وضعیت آماده بودن رسانه|

### **تفاوت width و videoWidth**

این دو ویژگی کاربرد یکسانی ندارند.

```
video.width
```

عرض نمایش عنصر Video در صفحه را مشخص می‌کند.

```
video.videoWidth
```

عرض اصلی محتوای ویدئو را برحسب پیکسل مشخص می‌کند.

به همین ترتیب:

```
video.height
```

ارتفاع نمایش عنصر در صفحه است.

```
video.videoHeight
```

ارتفاع اصلی محتوای ویدئو است.

## **13. تفاوت Autoplay، Controls و Loop**

این 3 ویژگی کاربردهای متفاوتی دارند.

|ویژگی|عملکرد|
|---|---|
|`autoplay`|تلاش برای شروع خودکار پخش|
|`controls`|نمایش کنترل‌های پخش|
|`loop`|تکرار پخش پس از پایان|

### **مثال ترکیبی**

```
<video
    width="500"
    controls
    autoplay
    muted
    loop>

    <source src="movie.mp4" type="video/mp4">

</video>
```

در این مثال:

- ویدئو تلاش می‌کند خودکار پخش شود.
    
- صدای ویدئو قطع است.
    
- کنترل‌های پخش نمایش داده می‌شوند.
    
- پس از پایان، پخش از ابتدا تکرار می‌شود.
    

## **14. نکات مهم در استفاده از Video**

### **1. تعیین اندازه ویدئو**

بهتر است ابعاد ویدئو مشخص باشند تا هنگام بارگذاری، ساختار صفحه دچار تغییر ناگهانی نشود.

```
<video width="640" height="360" controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

### **2. استفاده از چند منبع**

برای افزایش سازگاری می‌توانیم چند فرمت مناسب معرفی کنیم.

```
<video controls>

    <source src="movie.mp4" type="video/mp4">

    <source src="movie.webm" type="video/webm">

</video>
```

### **3. استفاده از Controls**

در بسیاری از موارد بهتر است کنترل‌های پخش در اختیار کاربر قرار داشته باشند.

```
<video src="movie.mp4" controls></video>
```

### **4. مدیریت Autoplay**

از پخش خودکار ویدئوهای دارای صدا بدون ضرورت خودداری کنید.

### **5. استفاده از فرمت مناسب**

فرمت و کدک ویدئو باید با مرورگرهای هدف سازگار باشد.

### **6. بهینه‌سازی حجم ویدئو**

ویدئوهای حجیم می‌توانند زمان بارگذاری صفحه و مصرف اینترنت کاربران را افزایش دهند.

### **7. استفاده از زیرنویس**

برای ویدئوهای آموزشی و محتوای دارای گفت‌وگو، زیرنویس مناسب ارائه دهید.

### **8. طراحی واکنش‌گرا**

با استفاده از CSS می‌توانیم ویدئو را با اندازه صفحه نمایش هماهنگ کنیم.

```
video {
    max-width: 100%;
    height: auto;
}
```

## **15. اشتباهات رایج**

### **اشتباه 1: فراموش کردن Controls**

```
<video src="movie.mp4"></video>
```

مشکل: کنترل‌های استاندارد پخش نمایش داده نمی‌شوند.

روش بهتر:

```
<video src="movie.mp4" controls></video>
```

### **اشتباه 2: استفاده از MIME Type اشتباه**

```
<source src="movie.mp4" type="video/webm">
```

مشکل: نوع معرفی‌شده با فرمت فایل هماهنگ نیست.

روش صحیح:

```
<source src="movie.mp4" type="video/mp4">
```

### **اشتباه 3: استفاده از Autoplay بدون توجه به محدودیت مرورگر**

```
<video autoplay controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

ممکن است مرورگر اجازه پخش خودکار را ندهد.

برای پخش خودکار بی‌صدا:

```
<video autoplay muted controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

### **اشتباه 4: تعیین ابعاد نامناسب**

```
<video width="800" height="200" controls>
    <source src="movie.mp4" type="video/mp4">
</video>
```

اگر نسبت تصویر اصلی با این ابعاد هماهنگ نباشد، ممکن است ویدئو کشیده شود.

### **اشتباه 5: معرفی منابع غیرمرتبط**

```
<video controls>
    <source src="movie.mp4" type="video/mp4">
    <source src="another-movie.webm" type="video/webm">
</video>
```

اگر دو فایل محتوای متفاوتی داشته باشند، مرورگر ممکن است یکی از آن‌ها را انتخاب کند و نتیجه مورد انتظار به دست نیاید.

منابع جایگزین باید نسخه‌های مختلف یک محتوای ویدئویی باشند.

## **16. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Video|ویدئو|
|Video Player|پخش‌کننده ویدئو|
|HTML Video Element|عنصر ویدئویی HTML|
|Source|منبع|
|Controls|کنترل‌ها|
|Autoplay|پخش خودکار|
|Loop|تکرار پخش|
|Width|عرض|
|Height|ارتفاع|
|Aspect Ratio|نسبت تصویر|
|Codec|کدک|
|Container|قالب نگهداری رسانه|
|MIME Type|نوع رسانه‌ای فایل|
|MP4|قالب رایج ویدئویی|
|WebM|قالب ویدئویی مناسب وب|
|Ogg|قالب چندرسانه‌ای باز|
|Playback|پخش|
|Pause|توقف موقت|
|Duration|مدت‌زمان|
|Current Time|زمان فعلی|
|Playback Rate|سرعت پخش|
|Fullscreen|تمام‌صفحه|
|Video DOM|رابط مدیریت ویدئو در DOM|
|Event|رویداد|
|Property|ویژگی|
|Method|متد|
|Responsive Video|ویدئوی واکنش‌گرا|

## **17. تمرین‌های عملی**

### **تمرین 1: ساخت Video Player**

یک صفحه HTML بسازید که یک فایل ویدئویی با نام `lesson.mp4` را نمایش دهد.

شرایط:

- عرض ویدئو 600 پیکسل باشد.
    
- کنترل‌های پخش فعال باشند.
    
- از عنصر `<source>` استفاده شود.
    

### **تمرین 2: پخش خودکار**

یک ویدئو ایجاد کنید که:

- به‌صورت خودکار پخش را آغاز کند.
    
- در ابتدا بی‌صدا باشد.
    
- پس از پایان دوباره پخش شود.
    
- کنترل‌های پخش داشته باشد.
    

### **تمرین 3: چند فرمت ویدئویی**

یک Video Player ایجاد کنید که از فرمت‌های زیر پشتیبانی کند:

- MP4
    
- WebM
    
- Ogg
    

برای هر فایل MIME Type صحیح تعریف کنید.

### **تمرین 4: کنترل با JavaScript**

یک پخش‌کننده ویدئو بسازید که دارای دکمه‌های زیر باشد:

- Play
    
- Pause
    
- Big
    
- Small
    
- Normal
    

### **تمرین 5: نمایش اطلاعات ویدئو**

با استفاده از JavaScript اطلاعات زیر را نمایش دهید:

- مدت‌زمان ویدئو
    
- زمان فعلی پخش
    
- عرض اصلی ویدئو
    
- ارتفاع اصلی ویدئو
    

## **18. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Player</title>
</head>
<body>

    <video width="600" controls>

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
<video
    width="500"
    controls
    autoplay
    muted
    loop>

    <source src="movie.mp4" type="video/mp4">

</video>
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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Controls</title>
</head>
<body>

    <video id="myVideo" width="500" controls>
        <source src="movie.mp4" type="video/mp4">
    </video>

    <br><br>

    <button onclick="playVideo()">Play</button>

    <button onclick="pauseVideo()">Pause</button>

    <button onclick="makeBig()">Big</button>

    <button onclick="makeSmall()">Small</button>

    <button onclick="makeNormal()">Normal</button>

    <script>

        const video = document.getElementById("myVideo");

        function playVideo() {
            video.play();
        }

        function pauseVideo() {
            video.pause();
        }

        function makeBig() {
            video.width = 700;
        }

        function makeSmall() {
            video.width = 300;
        }

        function makeNormal() {
            video.width = 500;
        }

    </script>

</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video Information</title>
</head>
<body>

    <video id="myVideo" width="500" controls>
        <source src="movie.mp4" type="video/mp4">
    </video>

    <p id="duration">Duration: Loading...</p>

    <p id="currentTime">Current Time: 0</p>

    <p id="videoWidth">Video Width: Loading...</p>

    <p id="videoHeight">Video Height: Loading...</p>

    <script>

        const video = document.getElementById("myVideo");

        const duration = document.getElementById("duration");

        const currentTime = document.getElementById("currentTime");

        const videoWidth = document.getElementById("videoWidth");

        const videoHeight = document.getElementById("videoHeight");

        video.addEventListener("loadedmetadata", function () {

            duration.textContent =
                "Duration: " + video.duration.toFixed(2);

            videoWidth.textContent =
                "Video Width: " + video.videoWidth;

            videoHeight.textContent =
                "Video Height: " + video.videoHeight;

        });

        video.addEventListener("timeupdate", function () {

            currentTime.textContent =
                "Current Time: " + video.currentTime.toFixed(2);

        });

    </script>

</body>
</html>
```

## **19. Mini Project: ساخت پخش‌کننده ویدئویی سفارشی**

در این پروژه یک پخش‌کننده ویدئو ایجاد می‌کنیم که علاوه بر کنترل‌های پیش‌فرض مرورگر، دکمه‌های اختصاصی نیز داشته باشد.

### **امکانات پروژه**

- نمایش ویدئو
    
- پخش و توقف ویدئو
    
- تغییر اندازه ویدئو
    
- نمایش مدت‌زمان کل
    
- نمایش زمان فعلی
    
- تغییر سرعت پخش
    
- قطع و وصل صدا
    
- تکرار پخش
    

### **ساختار پروژه**

```
video-player/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── videos/
    ├── movie.mp4
    └── movie.webm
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

    <title>Custom Video Player</title>

    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <main class="container">

        <h1>My Video Player</h1>

        <video id="video" controls>

            <source
                src="videos/movie.mp4"
                type="video/mp4">

            <source
                src="videos/movie.webm"
                type="video/webm">

            Your browser does not support HTML video.

        </video>

        <div class="controls">

            <button id="playBtn">Play</button>

            <button id="pauseBtn">Pause</button>

            <button id="muteBtn">Mute</button>

            <button id="loopBtn">Loop</button>

        </div>

        <div class="controls">

            <button id="smallBtn">Small</button>

            <button id="normalBtn">Normal</button>

            <button id="bigBtn">Big</button>

        </div>

        <div class="controls">

            <button id="speedBtn">2x Speed</button>

            <button id="normalSpeedBtn">1x Speed</button>

        </div>

        <div class="information">

            <p id="duration">Duration: Loading...</p>

            <p id="currentTime">Current Time: 0</p>

            <p id="status">Status: Paused</p>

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

.controls {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 15px;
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

.information {
    margin-top: 20px;
    padding: 15px;
    background: #f1f5f9;
    border-radius: 8px;
}

@media (max-width: 600px) {
    body {
        padding: 10px;
    }

    .container {
        padding: 15px;
    }
}
```

### **فایل js/script.js**

```
const video = document.getElementById("video");

const playBtn = document.getElementById("playBtn");
const pauseBtn = document.getElementById("pauseBtn");
const muteBtn = document.getElementById("muteBtn");
const loopBtn = document.getElementById("loopBtn");

const smallBtn = document.getElementById("smallBtn");
const normalBtn = document.getElementById("normalBtn");
const bigBtn = document.getElementById("bigBtn");

const speedBtn = document.getElementById("speedBtn");
const normalSpeedBtn = document.getElementById("normalSpeedBtn");

const duration = document.getElementById("duration");
const currentTime = document.getElementById("currentTime");
const status = document.getElementById("status");

// Play

playBtn.addEventListener("click", function () {

    video.play();

});

// Pause

pauseBtn.addEventListener("click", function () {

    video.pause();

});

// Mute

muteBtn.addEventListener("click", function () {

    video.muted = !video.muted;

    muteBtn.textContent = video.muted ? "Unmute" : "Mute";

});

// Loop

loopBtn.addEventListener("click", function () {

    video.loop = !video.loop;

    loopBtn.textContent = video.loop ? "Loop: ON" : "Loop: OFF";

});

// Video Size

smallBtn.addEventListener("click", function () {

    video.width = 300;

});

normalBtn.addEventListener("click", function () {

    video.width = 500;

});

bigBtn.addEventListener("click", function () {

    video.width = 700;

});

// Playback Speed

speedBtn.addEventListener("click", function () {

    video.playbackRate = 2;

});

normalSpeedBtn.addEventListener("click", function () {

    video.playbackRate = 1;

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

// Playback Status

video.addEventListener("play", function () {

    status.textContent = "Status: Playing";

});

video.addEventListener("pause", function () {

    status.textContent = "Status: Paused";

});

video.addEventListener("ended", function () {

    status.textContent = "Status: Finished";

});
```

### **چالش‌های تکمیلی**

پس از تکمیل پروژه، امکانات زیر را نیز به آن اضافه کنید:

- ایجاد نوار پیشرفت (Progress Bar) برای ویدئو
    
- امکان جابه‌جایی در زمان پخش با کلیک روی نوار پیشرفت
    
- تنظیم صدا با یک Slider
    
- نمایش زمان باقی‌مانده
    
- افزودن زیرنویس فارسی و انگلیسی
    
- مدیریت خطاهای بارگذاری ویدئو
    
- ایجاد دکمه Fullscreen
    
- افزودن چند ویدئو و امکان انتخاب آن‌ها از یک Playlist
    

## **20. سوالات ارزیابی**

**سوال 1:** عنصر `<video>` در HTML چه کاربردی دارد؟

**سوال 2:** ویژگی `controls` چه کاری انجام می‌دهد؟

**سوال 3:** چرا بهتر است برای Video از ویژگی‌های `width` و `height` استفاده کنیم؟

**سوال 4:** ویژگی `autoplay` چه کاربردی دارد؟

**سوال 5:** چرا ممکن است مرورگر از پخش خودکار ویدئوی دارای صدا جلوگیری کند؟

**سوال 6:** ویژگی `muted` چه کاری انجام می‌دهد؟

**سوال 7:** ویژگی `loop` چه کاربردی دارد؟

**سوال 8:** چه فرمت‌هایی برای نمایش ویدئو در HTML5 رایج هستند؟

**سوال 9:** تفاوت `src` و `<source>` چیست؟

**سوال 10:** چرا از چند عنصر `<source>` استفاده می‌کنیم؟

**سوال 11:** MIME Type فایل MP4 چیست؟

**سوال 12:** متد `play()` چه کاربردی دارد؟

**سوال 13:** تفاوت `pause()` و `play()` چیست؟

**سوال 14:** ویژگی `currentTime` چه اطلاعاتی ارائه می‌دهد؟

**سوال 15:** ویژگی `duration` چه چیزی را مشخص می‌کند؟

**سوال 16:** تفاوت `width` و `videoWidth` چیست؟

**سوال 17:** ویژگی `volume` چه کاربردی دارد؟

**سوال 18:** ویژگی `playbackRate` چه کاری انجام می‌دهد؟

**سوال 19:** رویداد `ended` چه زمانی اجرا می‌شود؟

**سوال 20:** چرا تعیین ابعاد ویدئو از ابتدا برای Performance صفحه اهمیت دارد؟

## **21. جمع‌بندی فصل**

در این فصل با عنصر `<video>` و روش نمایش و کنترل ویدئو در HTML آشنا شدیم.

مهم‌ترین نکات:

- عنصر `<video>` برای نمایش و پخش ویدئو استفاده می‌شود.
    
- ویژگی `src` مسیر فایل ویدئویی را مشخص می‌کند.
    
- ویژگی `controls` کنترل‌های استاندارد پخش را نمایش می‌دهد.
    
- ویژگی‌های `width` و `height` ابعاد پخش‌کننده را مشخص می‌کنند.
    
- ویژگی `autoplay` برای تلاش جهت پخش خودکار استفاده می‌شود.
    
- ویژگی `muted` صدای ویدئو را قطع می‌کند.
    
- ویژگی `loop` باعث تکرار پخش می‌شود.
    
- فرمت‌های رایج ویدئو شامل MP4، Ogg و WebM هستند.
    
- عنصر `<source>` امکان معرفی چند منبع جایگزین را فراهم می‌کند.
    
- JavaScript امکان کنترل ویدئو از طریق DOM را فراهم می‌کند.
    
- متدهای `play()` و `pause()` برای مدیریت پخش استفاده می‌شوند.
    
- ویژگی `currentTime` زمان فعلی پخش را مشخص می‌کند.
    
- ویژگی `duration` مدت‌زمان کل ویدئو را مشخص می‌کند.
    
- ویژگی `playbackRate` سرعت پخش را کنترل می‌کند.
    
- رویدادهایی مانند `play`، `pause` و `ended` برای مدیریت رفتار پخش‌کننده کاربرد دارند.
    

**نکته نهایی:** عنصر Video یکی از ابزارهای اصلی HTML5 برای ایجاد تجربه‌های چندرسانه‌ای در وب است. با ترکیب HTML، CSS و JavaScript می‌توانیم از یک پخش‌کننده ساده تا یک Video Player کاملاً سفارشی و حرفه‌ای بسازیم.

---