# **فصل 2: Geolocation API در HTML**

## **1. مقدمه**

یکی از قابلیت‌های کاربردی مرورگرهای مدرن، امکان دسترسی به موقعیت جغرافیایی کاربر است.

با استفاده از **Geolocation API** می‌توان موقعیت تقریبی یا دقیق دستگاه کاربر را دریافت کرد و از آن برای ارائه امکانات مبتنی بر مکان استفاده کرد.

برای مثال:

- نمایش موقعیت کاربر روی نقشه
    
- پیدا کردن نزدیک‌ترین رستوران‌ها و فروشگاه‌ها
    
- ارائه اطلاعات آب‌وهوایی منطقه کاربر
    
- مسیریابی و Navigation
    
- نمایش مکان‌های دیدنی نزدیک کاربر
    
- به‌روزرسانی موقعیت کاربر هنگام حرکت
    

Geolocation API بخشی از قابلیت‌های مرورگر است و از طریق JavaScript قابل استفاده است.

### **نکته امنیتی و حریم خصوصی**

موقعیت جغرافیایی اطلاعات حساسی محسوب می‌شود؛ بنابراین مرورگر بدون اجازه کاربر آن را در اختیار وب‌سایت قرار نمی‌دهد.

همچنین Geolocation API معمولاً فقط در **Secure Context** قابل استفاده است؛ یعنی محیط‌هایی مانند:

- وب‌سایت‌های دارای HTTPS
    
- محیط توسعه محلی مانند `localhost`
    

## **2. آشنایی با Geolocation API**

برای دسترسی به Geolocation API از شیء زیر استفاده می‌کنیم:

```
navigator.geolocation
```

این شیء در اختیار مرورگر قرار دارد و متدهای مربوط به موقعیت جغرافیایی را ارائه می‌دهد.

برای بررسی پشتیبانی مرورگر:

```
if ("geolocation" in navigator) {
    console.log("Geolocation is supported.");
} else {
    console.log("Geolocation is not supported.");
}
```

در این مثال:

- `navigator`: اطلاعات و قابلیت‌های مرتبط با مرورگر را در اختیار JavaScript قرار می‌دهد.
    
- `geolocation`: به Geolocation API دسترسی ایجاد می‌کند.
    
- `in`: بررسی می‌کند که ویژگی موردنظر در شیء وجود دارد یا خیر.
    

**نکته:** وجود `navigator.geolocation` به معنی موفقیت قطعی دریافت موقعیت نیست. ممکن است کاربر اجازه ندهد یا دستگاه نتواند موقعیت را پیدا کند.

## **3. متد getCurrentPosition()**

دریافت موقعیت فعلی

متد `getCurrentPosition()` برای دریافت موقعیت جغرافیایی فعلی کاربر استفاده می‌شود.

این متد موقعیت را به‌صورت یک‌بار دریافت می‌کند.

### **Syntax**

```
navigator.geolocation.getCurrentPosition(
    success,
    error,
    options
);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`success`|تابعی که در صورت موفقیت اجرا می‌شود.|
|`error`|تابعی که در صورت بروز خطا اجرا می‌شود.|
|`options`|تنظیمات اختیاری برای دریافت موقعیت|

پارامتر `success` ضروری است و دو پارامتر دیگر اختیاری هستند.

### **3.1. تابع Success**

این تابع زمانی اجرا می‌شود که مرورگر بتواند موقعیت کاربر را دریافت کند.

اطلاعات موقعیت از طریق یک شیء به نام `position` در اختیار تابع قرار می‌گیرد.

مثال:

```
function success(position) {
    console.log(position.coords.latitude);
    console.log(position.coords.longitude);
}
```

در این مثال:

- `position`: شیء حاوی اطلاعات موقعیت کاربر
    
- `coords`: اطلاعات مختصات جغرافیایی
    
- `latitude`: عرض جغرافیایی
    
- `longitude`: طول جغرافیایی
    

### **3.2. تابع Error**

این تابع زمانی اجرا می‌شود که دریافت موقعیت با مشکل مواجه شود.

مثال:

```
function error() {
    console.log("Unable to retrieve your location.");
}
```

### **3.3. مثال کامل getCurrentPosition()**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Geolocation API</title>
</head>
<body>

    <h2>Geolocation API</h2>

    <button onclick="getLocation()">
        Get My Location
    </button>

    <p id="result"></p>

    <script>
        const result = document.getElementById("result");

        function getLocation() {
            if ("geolocation" in navigator) {
                navigator.geolocation.getCurrentPosition(
                    success,
                    error
                );
            } else {
                result.textContent =
                    "Geolocation is not supported.";
            }
        }

        function success(position) {
            result.innerHTML =
                "Latitude: " + position.coords.latitude +
                "<br>Longitude: " + position.coords.longitude;
        }

        function error() {
            result.textContent =
                "Unable to retrieve your location.";
        }
    </script>

</body>
</html>
```

**توضیح عملکرد:**

1. کاربر روی دکمه کلیک می‌کند.
    
2. تابع `getLocation()` اجرا می‌شود.
    
3. پشتیبانی مرورگر بررسی می‌شود.
    
4. متد `getCurrentPosition()` فراخوانی می‌شود.
    
5. مرورگر در صورت نیاز اجازه دسترسی را از کاربر درخواست می‌کند.
    
6. اگر موقعیت دریافت شود، تابع `success()` اجرا می‌شود.
    
7. اگر خطایی رخ دهد، تابع `error()` اجرا می‌شود.
    

## **4. اطلاعات بازگشتی getCurrentPosition()**

متد `getCurrentPosition()` در صورت موفقیت، یک شیء از نوع `GeolocationPosition` برمی‌گرداند.

این شیء شامل اطلاعات مختصات و زمان دریافت موقعیت است.

### **4.1. ویژگی coords**

ویژگی `coords` اطلاعات مربوط به موقعیت جغرافیایی را نگه می‌دارد.

مهم‌ترین ویژگی‌های آن:

|Property|توضیح|واحد|
|---|---|---|
|`coords.latitude`|عرض جغرافیایی|درجه|
|`coords.longitude`|طول جغرافیایی|درجه|
|`coords.accuracy`|میزان دقت موقعیت|متر|
|`coords.altitude`|ارتفاع از سطح متوسط دریا|متر|
|`coords.altitudeAccuracy`|دقت اندازه‌گیری ارتفاع|متر|
|`coords.heading`|جهت حرکت نسبت به شمال|درجه|
|`coords.speed`|سرعت حرکت|متر بر ثانیه|

نکته: سه ویژگی `latitude`، `longitude` و `accuracy` همیشه در نتیجه موفقیت‌آمیز وجود دارند؛ اما سایر ویژگی‌ها ممکن است در دسترس نباشند و مقدار `null` داشته باشند.

### **4.2. Latitude**

`Latitude` یا عرض جغرافیایی، موقعیت یک نقطه را نسبت به خط استوا مشخص می‌کند.

محدوده آن از `-90` تا `+90` درجه است.

- `0`: خط استوا
    
- مقدار مثبت: نیم‌کره شمالی
    
- مقدار منفی: نیم‌کره جنوبی
    

### **4.3. Longitude**

`Longitude` یا طول جغرافیایی، موقعیت یک نقطه را نسبت به نصف‌النهار مبدأ مشخص می‌کند.

محدوده آن از `-180` تا `+180` درجه است.

- `0`: نصف‌النهار مبدأ
    
- مقدار مثبت: شرق نصف‌النهار مبدأ
    
- مقدار منفی: غرب نصف‌النهار مبدأ
    

### **4.4. Accuracy**

ویژگی `accuracy` میزان دقت تخمینی موقعیت را برحسب متر نشان می‌دهد.

برای مثال:

```
function success(position) {
    console.log(position.coords.accuracy);
}
```

اگر مقدار خروجی `20` باشد، یعنی موقعیت تخمینی در محدوده دقت حدود 20 متری قرار دارد.

هرچه مقدار Accuracy کمتر باشد، تخمین موقعیت دقیق‌تر است.

### **4.5. Altitude**

ویژگی `altitude` ارتفاع دستگاه را نسبت به سطح متوسط دریا برحسب متر نشان می‌دهد.

```
function success(position) {
    console.log(position.coords.altitude);
}
```

این مقدار ممکن است در برخی دستگاه‌ها یا شرایط در دسترس نباشد.

### **4.6. AltitudeAccuracy**

این ویژگی میزان دقت اندازه‌گیری ارتفاع را برحسب متر مشخص می‌کند.

```
function success(position) {
    console.log(position.coords.altitudeAccuracy);
}
```

### **4.7. Heading**

ویژگی `heading` جهت حرکت دستگاه را نسبت به شمال جغرافیایی و در جهت ساعت‌گرد مشخص می‌کند.

محدوده آن معمولاً از `0` تا کمتر از `360` درجه است.

|مقدار|جهت|
|---|---|
|`0`|شمال|
|`90`|شرق|
|`180`|جنوب|
|`270`|غرب|

```
function success(position) {
    console.log(position.coords.heading);
}
```

نکته: Heading جهت حرکت دستگاه است، نه لزوماً جهتی که کاربر به آن نگاه می‌کند. در حالت سکون یا زمانی که اطلاعات جهت در دسترس نباشد، ممکن است مقدار `null` برگردد.

### **4.8. Speed**

ویژگی `speed` سرعت حرکت دستگاه را برحسب متر بر ثانیه نشان می‌دهد.

```
function success(position) {
    console.log(position.coords.speed);
}
```

این ویژگی نیز ممکن است مقدار `null` داشته باشد.

### **4.9. Timestamp**

ویژگی `timestamp` زمان مربوط به دریافت اطلاعات موقعیت را مشخص می‌کند.

این ویژگی در شیء `position` قرار دارد، نه داخل `coords`.

```
function success(position) {
    console.log(position.timestamp);
}
```

مقدار آن به شکل Timestamp برحسب میلی‌ثانیه از مبدأ زمانی Unix ارائه می‌شود.

### **4.10. نمایش تمام اطلاعات موقعیت**

```
function success(position) {
    const coords = position.coords;

    console.log("Latitude:", coords.latitude);
    console.log("Longitude:", coords.longitude);
    console.log("Accuracy:", coords.accuracy);

    console.log("Altitude:", coords.altitude);
    console.log("Altitude Accuracy:", coords.altitudeAccuracy);

    console.log("Heading:", coords.heading);
    console.log("Speed:", coords.speed);

    console.log("Timestamp:", position.timestamp);
}
```

## **5. مدیریت خطاها در Geolocation API**

Error Handling

یکی از بخش‌های مهم Geolocation API مدیریت خطاهای احتمالی است.

متد `getCurrentPosition()` در صورت بروز خطا، تابع دوم یعنی `error` را اجرا می‌کند.

این تابع یک شیء از نوع `GeolocationPositionError` دریافت می‌کند.

### **Syntax**

```
function error(error) {
    console.log(error.code);
    console.log(error.message);
}
```

شیء `error` دارای ویژگی‌های زیر است:

|Property|توضیح|
|---|---|
|`code`|کد خطا|
|`message`|توضیح خطا|

### **5.1. PERMISSION_DENIED**

کد خطای 1

این خطا زمانی رخ می‌دهد که کاربر اجازه دسترسی به موقعیت جغرافیایی را رد کند یا دسترسی توسط تنظیمات مرورگر یا سیستم مسدود شده باشد.

```
function error(error) {
    if (error.code === error.PERMISSION_DENIED) {
        console.log("User denied location access.");
    }
}
```

### **5.2. POSITION_UNAVAILABLE**

کد خطای 2

این خطا زمانی رخ می‌دهد که مرورگر نتواند اطلاعات موقعیت جغرافیایی را دریافت کند.

برای مثال:

- اطلاعات موقعیت در دسترس نباشد.
    
- سرویس موقعیت‌یابی دستگاه با مشکل مواجه شود.
    
- سیگنال لازم برای تعیین موقعیت دریافت نشود.
    

```
function error(error) {
    if (error.code === error.POSITION_UNAVAILABLE) {
        console.log("Location information is unavailable.");
    }
}
```

### **5.3. TIMEOUT**

کد خطای 3

این خطا زمانی رخ می‌دهد که دریافت موقعیت در مدت زمان تعیین‌شده انجام نشود.

```
function error(error) {
    if (error.code === error.TIMEOUT) {
        console.log("Location request timed out.");
    }
}
```

### **5.4. UNKNOWN_ERROR**

در برخی منابع آموزشی قدیمی‌تر، کد `4` با نام `UNKNOWN_ERROR` معرفی می‌شود.

اما در استاندارد فعلی Geolocation API، کدهای تعریف‌شده برای `GeolocationPositionError` عبارت‌اند از:

- `1`: `PERMISSION_DENIED`
    
- `2`: `POSITION_UNAVAILABLE`
    
- `3`: `TIMEOUT`
    

بنابراین نباید روی `UNKNOWN_ERROR` به‌عنوان یک کد استاندارد فعلی حساب کرد.

### **5.5. مدیریت تمام خطاها با Switch**

```
function error(error) {
    switch (error.code) {
        case error.PERMISSION_DENIED:
            console.log("User denied the request.");
            break;

        case error.POSITION_UNAVAILABLE:
            console.log("Location information is unavailable.");
            break;

        case error.TIMEOUT:
            console.log("The request timed out.");
            break;

        default:
            console.log("An unknown error occurred.");
    }
}
```

در این مثال:

- `switch`: مقدار کد خطا را بررسی می‌کند.
    
- `case`: هر نوع خطا را مشخص می‌کند.
    
- `break`: از اجرای ادامه Caseها جلوگیری می‌کند.
    
- `default`: خطاهای پیش‌بینی‌نشده را مدیریت می‌کند.
    

### **5.6. مثال کامل با مدیریت خطا**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Geolocation Error Handling</title>
</head>
<body>

    <h2>Find My Location</h2>

    <button onclick="getLocation()">
        Get Location
    </button>

    <p id="result"></p>

    <script>
        const result = document.getElementById("result");

        function getLocation() {
            if ("geolocation" in navigator) {
                navigator.geolocation.getCurrentPosition(
                    success,
                    error
                );
            } else {
                result.textContent =
                    "Geolocation is not supported.";
            }
        }

        function success(position) {
            result.innerHTML =
                "Latitude: " + position.coords.latitude +
                "<br>Longitude: " + position.coords.longitude;
        }

        function error(error) {
            switch (error.code) {
                case error.PERMISSION_DENIED:
                    result.textContent =
                        "You denied location permission.";
                    break;

                case error.POSITION_UNAVAILABLE:
                    result.textContent =
                        "Location information is unavailable.";
                    break;

                case error.TIMEOUT:
                    result.textContent =
                        "The request timed out.";
                    break;

                default:
                    result.textContent =
                        "An unknown error occurred.";
            }
        }
    </script>

</body>
</html>
```

## **6. متد watchPosition()**

ردیابی تغییرات موقعیت

متد `watchPosition()` برای دریافت موقعیت کاربر به شکل پیوسته استفاده می‌شود.

برخلاف `getCurrentPosition()` که موقعیت را یک‌بار دریافت می‌کند، این متد با تغییر موقعیت دستگاه می‌تواند اطلاعات جدید ارسال کند.

برای مثال:

- مسیریابی در خودرو
    
- ردیابی حرکت کاربر
    
- نمایش موقعیت زنده روی نقشه
    
- ثبت مسیر حرکت
    
- برنامه‌های ورزشی و پیاده‌روی
    

### **Syntax**

```
const watchId = navigator.geolocation.watchPosition(
    success,
    error,
    options
);
```

پارامترها مشابه `getCurrentPosition()` هستند.

مقدار بازگشتی `watchPosition()` یک شناسه به نام Watch ID است.

این شناسه برای متوقف کردن ردیابی استفاده می‌شود.

### **مثال ساده**

```
function success(position) {
    console.log("Latitude:", position.coords.latitude);
    console.log("Longitude:", position.coords.longitude);
}

function error(error) {
    console.log(error.message);
}

const watchId = navigator.geolocation.watchPosition(
    success,
    error
);
```

در این مثال، با تغییر موقعیت دستگاه، اطلاعات جدید به تابع `success()` ارسال می‌شود.

### **تفاوت getCurrentPosition و watchPosition**

|ویژگی|`getCurrentPosition()`|`watchPosition()`|
|---|---|---|
|دریافت موقعیت|یک‌بار|پیگیری تغییرات|
|کاربرد|دریافت موقعیت فعلی|ردیابی حرکت|
|مقدار بازگشتی|`undefined`|شناسه Watch|
|توقف عملیات|نیاز ندارد|با `clearWatch()`|
|نمونه کاربرد|نمایش موقعیت روی نقشه|مسیریابی زنده|

## **7. متد clearWatch()**

توقف ردیابی موقعیت

متد `clearWatch()` برای متوقف کردن عملیات ردیابی ایجادشده توسط `watchPosition()` استفاده می‌شود.

### **Syntax**

```
navigator.geolocation.clearWatch(watchId);
```

پارامتر `watchId` همان شناسه‌ای است که `watchPosition()` برگردانده است.

### **مثال**

```
let watchId;

function startTracking() {
    watchId = navigator.geolocation.watchPosition(
        success,
        error
    );
}

function stopTracking() {
    navigator.geolocation.clearWatch(watchId);
}
```

در این مثال:

- `startTracking()`: ردیابی را شروع می‌کند.
    
- `watchPosition()`: موقعیت را دنبال می‌کند.
    
- `stopTracking()`: ردیابی را متوقف می‌کند.
    
- `clearWatch()`: عملیات مربوط به Watch ID را لغو می‌کند.
    

### **مثال کامل با دکمه شروع و توقف**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Watch Position</title>
</head>
<body>

    <h2>Location Tracking</h2>

    <button onclick="startTracking()">
        Start Tracking
    </button>

    <button onclick="stopTracking()">
        Stop Tracking
    </button>

    <p id="result"></p>

    <script>
        let watchId = null;

        const result = document.getElementById("result");

        function startTracking() {
            if (!("geolocation" in navigator)) {
                result.textContent =
                    "Geolocation is not supported.";

                return;
            }

            if (watchId !== null) {
                result.textContent =
                    "Tracking is already active.";

                return;
            }

            watchId = navigator.geolocation.watchPosition(
                function(position) {
                    result.innerHTML =
                        "Latitude: " +
                        position.coords.latitude +
                        "<br>Longitude: " +
                        position.coords.longitude;
                },
                function(error) {
                    result.textContent = error.message;
                }
            );
        }

        function stopTracking() {
            if (watchId !== null) {
                navigator.geolocation.clearWatch(watchId);

                watchId = null;

                result.textContent =
                    "Tracking stopped.";
            }
        }
    </script>

</body>
</html>
```

**نکته:** متد `clearWatch()` دریافت موقعیت‌های جدید از آن Watch ID را متوقف می‌کند. این متد به‌خودی‌خود اجازه دسترسی کاربر را از مرورگر پس نمی‌گیرد.

## **8. تنظیمات Geolocation API با Options**

متدهای `getCurrentPosition()` و `watchPosition()` می‌توانند پارامتر سوم اختیاری به نام `options` دریافت کنند.

این پارامتر برای کنترل نحوه دریافت موقعیت استفاده می‌شود.

### **Syntax**

```
const options = {
    enableHighAccuracy: true,
    timeout: 5000,
    maximumAge: 0
};

navigator.geolocation.getCurrentPosition(
    success,
    error,
    options
);
```

سه ویژگی اصلی Options عبارت‌اند از:

### **8.1. enableHighAccuracy**

این ویژگی مشخص می‌کند که مرورگر برای دریافت موقعیت، در صورت امکان از روش‌های دقیق‌تر استفاده کند یا خیر.

مقادیر:

|مقدار|توضیح|
|---|---|
|`true`|درخواست دقت بیشتر|
|`false`|عدم درخواست دقت بیشتر|

مثال:

```
const options = {
    enableHighAccuracy: true
};
```

نکته: مقدار `true` تضمین نمی‌کند که موقعیت دقیق‌تری دریافت شود. ممکن است مصرف باتری و زمان دریافت موقعیت افزایش پیدا کند.

### **8.2. timeout**

این ویژگی حداکثر مدت زمانی را مشخص می‌کند که مرورگر برای دریافت موقعیت منتظر می‌ماند.

واحد آن میلی‌ثانیه است.

مثال:

```
const options = {
    timeout: 10000
};
```

در این مثال، حداکثر زمان انتظار `10000` میلی‌ثانیه یا `10` ثانیه است.

اگر موقعیت در این مدت دریافت نشود، خطای `TIMEOUT` رخ می‌دهد.

### **8.3. maximumAge**

این ویژگی مشخص می‌کند که مرورگر تا چه اندازه می‌تواند از اطلاعات موقعیت ذخیره‌شده قبلی استفاده کند.

واحد آن میلی‌ثانیه است.

مثال:

```
const options = {
    maximumAge: 60000
};
```

در این مثال، مرورگر می‌تواند از موقعیتی استفاده کند که حداکثر `60000` میلی‌ثانیه یا `60` ثانیه از زمان دریافت آن گذشته باشد.

مقدار `0` یعنی موقعیت ذخیره‌شده قبلی پذیرفته نشود.

مقدار `Infinity` نیز اجازه استفاده از هر موقعیت ذخیره‌شده‌ای را می‌دهد، حتی اگر قدیمی باشد.

### **8.4. مثال ترکیبی Options**

```
const options = {
    enableHighAccuracy: true,
    timeout: 10000,
    maximumAge: 0
};

navigator.geolocation.getCurrentPosition(
    success,
    error,
    options
);
```

در این مثال:

- دقت بیشتر درخواست می‌شود.
    
- حداکثر زمان انتظار `10` ثانیه است.
    
- موقعیت ذخیره‌شده قبلی پذیرفته نمی‌شود.
    

## **9. کاربردهای Geolocation API**

Geolocation API در بسیاری از وب‌سایت‌ها و برنامه‌های تحت وب کاربرد دارد.

### **9.1. Location-based Information**

ارائه اطلاعات متناسب با موقعیت کاربر.

مثال:

- نمایش آب‌وهوای منطقه
    
- نمایش اخبار محلی
    
- ارائه اطلاعات شهری
    

### **9.2. Points of Interest**

نمایش مکان‌های مهم و نزدیک کاربر.

مثال:

- رستوران‌های نزدیک
    
- فروشگاه‌ها
    
- بیمارستان‌ها
    
- پمپ‌بنزین‌ها
    
- جاذبه‌های گردشگری
    

### **9.3. Navigation**

استفاده از موقعیت کاربر برای مسیریابی.

در این حالت می‌توان با ترکیب Geolocation API و یک سرویس نقشه، موقعیت فعلی کاربر را نمایش داد و مسیر حرکت را دنبال کرد.

### **9.4. Tracking**

ثبت و دنبال کردن تغییرات موقعیت کاربر.

برای مثال:

- ثبت مسیر دویدن
    
- ردیابی مسیر دوچرخه‌سواری
    
- نمایش حرکت وسیله نقلیه
    

## **10. نکات امنیتی و محدودیت‌ها**

استفاده از Geolocation API باید با توجه به امنیت و حریم خصوصی انجام شود.

### **10.1. Secure Context**

Geolocation API معمولاً فقط در محیط امن HTTPS قابل استفاده است.

در محیط توسعه محلی مانند `localhost` نیز می‌توان از آن استفاده کرد.

### **10.2. User Permission**

کاربر باید اجازه دسترسی به موقعیت جغرافیایی را صادر کند.

نباید فرض کنیم که تمام کاربران اجازه دسترسی را می‌دهند.

### **10.3. دقت موقعیت**

دقت اطلاعات به عوامل مختلفی وابسته است:

- سخت‌افزار دستگاه
    
- GPS
    
- اتصال Wi-Fi
    
- شبکه موبایل
    
- شرایط محیطی
    
- تنظیمات موقعیت‌یابی سیستم‌عامل
    

دستگاه‌هایی مانند تلفن همراه و ساعت هوشمند که GPS دارند، معمولاً امکان دریافت موقعیت دقیق‌تری را فراهم می‌کنند.

### **10.4. عدم نمایش اطلاعات حساس**

مختصات جغرافیایی می‌تواند اطلاعات خصوصی کاربر را آشکار کند.

بنابراین:

- فقط اطلاعات ضروری را دریافت کنید.
    
- اطلاعات موقعیت را بدون دلیل ذخیره نکنید.
    
- از ارسال موقعیت به سرویس‌های خارجی بدون اطلاع کاربر خودداری کنید.
    
- برای قابلیت‌های غیرضروری، درخواست دسترسی ندهید.
    

## **11. اشتباهات رایج**

### **اشتباه 1: فراموش کردن بررسی پشتیبانی مرورگر**

نادرست:

```
navigator.geolocation.getCurrentPosition(success);
```

بهتر:

```
if ("geolocation" in navigator) {
    navigator.geolocation.getCurrentPosition(success);
} else {
    console.log("Not supported.");
}
```

### **اشتباه 2: ننوشتن تابع Error**

نادرست:

```
navigator.geolocation.getCurrentPosition(success);
```

بهتر:

```
navigator.geolocation.getCurrentPosition(
    success,
    error
);
```

مدیریت خطا باعث می‌شود در صورت رد اجازه یا عدم دسترسی به موقعیت، برنامه رفتار مناسبی داشته باشد.

### **اشتباه 3: استفاده از watchPosition بدون clearWatch**

اگر دیگر به ردیابی موقعیت نیازی نداریم، باید آن را متوقف کنیم.

نادرست:

```
navigator.geolocation.watchPosition(success);
```

بهتر:

```
const watchId =
    navigator.geolocation.watchPosition(success);

navigator.geolocation.clearWatch(watchId);
```

### **اشتباه 4: تصور اینکه Heading جهت نگاه کاربر است**

`heading` جهت حرکت دستگاه را مشخص می‌کند، نه لزوماً جهت نگاه کاربر.

### **اشتباه 5: تصور اینکه enableHighAccuracy همیشه دقت را افزایش می‌دهد**

این گزینه فقط درخواست استفاده از روش دقیق‌تر را مطرح می‌کند و تضمین قطعی برای افزایش دقت نیست.

### **اشتباه 6: تصور اینکه Geolocation همیشه GPS است**

مرورگر می‌تواند از منابع مختلفی برای تخمین موقعیت استفاده کند؛ مانند GPS، Wi-Fi و شبکه موبایل.

### **اشتباه 7: اجرای API در محیط ناامن**

اگر سایت از HTTP استفاده کند، ممکن است Geolocation API در دسترس نباشد.

برای تست پروژه بهتر است از HTTPS یا `localhost` استفاده کنید.

## **12. نکات تکمیلی**

### **12.1. تبدیل Speed از متر بر ثانیه به کیلومتر بر ساعت**

ویژگی `speed` برحسب متر بر ثانیه است.

برای تبدیل آن به کیلومتر بر ساعت، مقدار را در `3.6` ضرب می‌کنیم.

```
function success(position) {
    const speed = position.coords.speed;

    if (speed !== null) {
        const kmh = speed * 3.6;

        console.log("Speed:", kmh, "km/h");
    }
}
```

### **12.2. تبدیل Timestamp به تاریخ قابل خواندن**

```
function success(position) {
    const date = new Date(position.timestamp);

    console.log(date.toLocaleString());
}
```

در این مثال، Timestamp به یک شیء Date تبدیل می‌شود.

### **12.3. استفاده از Destructuring**

می‌توان ویژگی‌های موقعیت را با Destructuring استخراج کرد.

```
function success(position) {
    const {
        latitude,
        longitude,
        accuracy
    } = position.coords;

    console.log(latitude);
    console.log(longitude);
    console.log(accuracy);
}
```

### **12.4. استفاده از Async/Await**

متدهای Geolocation به شکل Callback کار می‌کنند؛ اما می‌توان آن‌ها را با Promise ترکیب کرد.

```
function getCurrentLocation() {
    return new Promise((resolve, reject) => {
        navigator.geolocation.getCurrentPosition(
            resolve,
            reject
        );
    });
}

async function showLocation() {
    try {
        const position = await getCurrentLocation();

        console.log(position.coords.latitude);
        console.log(position.coords.longitude);

    } catch (error) {
        console.log(error.message);
    }
}
```

در این مثال:

- `Promise`: نتیجه عملیات را در آینده مدیریت می‌کند.
    
- `resolve`: در صورت موفقیت اجرا می‌شود.
    
- `reject`: در صورت خطا اجرا می‌شود.
    
- `async`: تابع را به تابع ناهم‌زمان تبدیل می‌کند.
    
- `await`: تا مشخص شدن نتیجه Promise منتظر می‌ماند.
    

نکته: قبل از فراخوانی `getCurrentPosition()` باید پشتیبانی مرورگر بررسی شود.

## **13. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Geolocation|موقعیت جغرافیایی|
|API|رابط برنامه‌نویسی کاربردی|
|Latitude|عرض جغرافیایی|
|Longitude|طول جغرافیایی|
|Accuracy|دقت موقعیت|
|Altitude|ارتفاع|
|Heading|جهت حرکت|
|Speed|سرعت|
|Timestamp|زمان ثبت اطلاعات|
|GPS|سامانه موقعیت‌یابی جهانی|
|Permission|اجازه دسترسی|
|Secure Context|محیط امن|
|Success Callback|تابع اجراشونده در صورت موفقیت|
|Error Callback|تابع مدیریت خطا|
|Position|اطلاعات موقعیت|
|Coordinates|مختصات|
|Watch ID|شناسه ردیابی موقعیت|
|Timeout|حداکثر زمان انتظار|
|Maximum Age|حداکثر عمر اطلاعات ذخیره‌شده|
|High Accuracy|دقت بالا|
|Navigation|مسیریابی|
|Tracking|ردیابی|
|Points of Interest|مکان‌های موردعلاقه یا مهم|

## **14. تمرین‌ها**

### **تمرین 1: دریافت موقعیت**

برنامه‌ای بنویسید که با کلیک روی یک دکمه، Latitude و Longitude کاربر را نمایش دهد.

**پاسخ:**

```
<button onclick="getLocation()">Get Location</button>

<p id="result"></p>

<script>
    function getLocation() {
        if ("geolocation" in navigator) {
            navigator.geolocation.getCurrentPosition(
                function(position) {
                    document.getElementById("result").textContent =
                        position.coords.latitude + ", " +
                        position.coords.longitude;
                },
                function(error) {
                    document.getElementById("result").textContent =
                        error.message;
                }
            );
        } else {
            document.getElementById("result").textContent =
                "Not supported.";
        }
    }
</script>
```

### **تمرین 2: نمایش دقت موقعیت**

برنامه‌ای بنویسید که Latitude، Longitude و Accuracy را نمایش دهد.

**پاسخ:**

```
function success(position) {
    const coords = position.coords;

    console.log("Latitude:", coords.latitude);
    console.log("Longitude:", coords.longitude);
    console.log("Accuracy:", coords.accuracy, "meters");
}

navigator.geolocation.getCurrentPosition(success);
```

### **تمرین 3: مدیریت خطا**

برنامه‌ای بنویسید که خطاهای Permission، Position Unavailable و Timeout را جداگانه مدیریت کند.

**پاسخ:**

```
function error(error) {
    switch (error.code) {
        case 1:
            console.log("Permission denied.");
            break;

        case 2:
            console.log("Position unavailable.");
            break;

        case 3:
            console.log("Timeout.");
            break;

        default:
            console.log("Unknown error.");
    }
}

navigator.geolocation.getCurrentPosition(
    success,
    error
);
```

### **تمرین 4: ردیابی موقعیت**

برنامه‌ای بنویسید که با کلیک روی دکمه Start، موقعیت کاربر را دنبال کند و با کلیک روی Stop ردیابی را متوقف کند.

**پاسخ:**

```
<button onclick="startTracking()">Start</button>
<button onclick="stopTracking()">Stop</button>

<p id="result"></p>

<script>
    let watchId = null;

    function startTracking() {
        if (!("geolocation" in navigator)) {
            return;
        }

        if (watchId !== null) {
            return;
        }

        watchId = navigator.geolocation.watchPosition(
            function(position) {
                document.getElementById("result").textContent =
                    position.coords.latitude + ", " +
                    position.coords.longitude;
            },
            function(error) {
                document.getElementById("result").textContent =
                    error.message;
            }
        );
    }

    function stopTracking() {
        if (watchId !== null) {
            navigator.geolocation.clearWatch(watchId);
            watchId = null;
        }
    }
</script>
```

### **تمرین 5: استفاده از Options**

برنامه‌ای بنویسید که موقعیت کاربر را با تنظیمات زیر دریافت کند:

- درخواست دقت بیشتر
    
- حداکثر زمان انتظار 10 ثانیه
    
- عدم استفاده از موقعیت ذخیره‌شده قبلی
    

**پاسخ:**

```
const options = {
    enableHighAccuracy: true,
    timeout: 10000,
    maximumAge: 0
};

navigator.geolocation.getCurrentPosition(
    success,
    error,
    options
);
```

## **15. Mini Project: ساخت سیستم نمایش و ردیابی موقعیت جغرافیایی**

در این پروژه یک صفحه وب طراحی می‌کنیم که امکانات زیر را داشته باشد:

- دریافت موقعیت فعلی کاربر
    
- نمایش Latitude و Longitude
    
- نمایش Accuracy
    
- نمایش Altitude در صورت وجود
    
- شروع ردیابی موقعیت
    
- توقف ردیابی موقعیت
    
- نمایش خطاهای احتمالی
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Geolocation Tracker</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            max-width: 600px;
            margin: auto;
        }

        .container {
            border: 1px solid #ccc;
            padding: 20px;
            border-radius: 10px;
        }

        button {
            padding: 10px 15px;
            margin: 5px;
            cursor: pointer;
        }

        #result {
            margin-top: 20px;
            line-height: 2;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>Geolocation Tracker</h1>

        <button onclick="getLocation()">
            Get Current Location
        </button>

        <button onclick="startTracking()">
            Start Tracking
        </button>

        <button onclick="stopTracking()">
            Stop Tracking
        </button>

        <div id="result" aria-live="polite">
            Location not requested yet.
        </div>

    </div>

    <script>
        const result = document.getElementById("result");

        let watchId = null;

        const options = {
            enableHighAccuracy: true,
            timeout: 10000,
            maximumAge: 0
        };

        // Check browser support

        function isSupported() {
            return "geolocation" in navigator;
        }

        // Get current location

        function getLocation() {
            if (!isSupported()) {
                result.textContent =
                    "Geolocation is not supported.";

                return;
            }

            result.textContent =
                "Getting location...";

            navigator.geolocation.getCurrentPosition(
                showPosition,
                showError,
                options
            );
        }

        // Display position

        function showPosition(position) {
            const coords = position.coords;

            result.innerHTML = `
                <strong>Latitude:</strong> ${coords.latitude}<br>
                <strong>Longitude:</strong> ${coords.longitude}<br>
                <strong>Accuracy:</strong> ${coords.accuracy} meters<br>
                <strong>Altitude:</strong> ${coords.altitude ?? "Unavailable"}<br>
                <strong>Speed:</strong> ${coords.speed ?? "Unavailable"}<br>
                <strong>Timestamp:</strong>
                ${new Date(position.timestamp).toLocaleString()}
            `;
        }

        // Handle errors

        function showError(error) {
            switch (error.code) {
                case error.PERMISSION_DENIED:
                    result.textContent =
                        "Location permission denied.";
                    break;

                case error.POSITION_UNAVAILABLE:
                    result.textContent =
                        "Location information unavailable.";
                    break;

                case error.TIMEOUT:
                    result.textContent =
                        "Location request timed out.";
                    break;

                default:
                    result.textContent =
                        "An unknown error occurred.";
            }
        }

        // Start tracking

        function startTracking() {
            if (!isSupported()) {
                result.textContent =
                    "Geolocation is not supported.";

                return;
            }

            if (watchId !== null) {
                result.textContent =
                    "Tracking is already active.";

                return;
            }

            result.textContent =
                "Tracking started...";

            watchId = navigator.geolocation.watchPosition(
                showPosition,
                showError,
                options
            );
        }

        // Stop tracking

        function stopTracking() {
            if (watchId !== null) {
                navigator.geolocation.clearWatch(watchId);

                watchId = null;

                result.textContent =
                    "Tracking stopped.";
            }
        }
    </script>

</body>
</html>
```

### **نکات پروژه**

- `isSupported()` پشتیبانی مرورگر را بررسی می‌کند.
    
- `getLocation()` موقعیت فعلی را دریافت می‌کند.
    
- `showPosition()` اطلاعات موقعیت را نمایش می‌دهد.
    
- `showError()` خطاهای احتمالی را مدیریت می‌کند.
    
- `startTracking()` ردیابی موقعیت را شروع می‌کند.
    
- `stopTracking()` ردیابی را متوقف می‌کند.
    
- `aria-live="polite"` به فناوری‌های کمکی اطلاع می‌دهد که محتوای بخش نتیجه تغییر کرده است.
    

**نکته امنیتی:** این پروژه اطلاعات موقعیت را فقط در صفحه نمایش می‌دهد و آن را به سرور ارسال نمی‌کند. برای اجرای آن از HTTPS یا localhost استفاده کنید.

## **16. سؤالات ارزیابی**

1. Geolocation API چیست؟
    
2. برای دسترسی به Geolocation API از چه شیئی استفاده می‌کنیم؟
    
3. چرا Geolocation API به اجازه کاربر نیاز دارد؟
    
4. چرا Geolocation API باید در Secure Context اجرا شود؟
    
5. متد `getCurrentPosition()` چه کاربردی دارد؟
    
6. تابع Success چه زمانی اجرا می‌شود؟
    
7. تابع Error چه زمانی اجرا می‌شود؟
    
8. ویژگی `coords.latitude` چه اطلاعاتی ارائه می‌دهد؟
    
9. تفاوت Latitude و Longitude چیست؟
    
10. ویژگی Accuracy چه کاربردی دارد؟
    
11. ویژگی Altitude چه چیزی را مشخص می‌کند؟
    
12. Heading چه تفاوتی با جهت نگاه کاربر دارد؟
    
13. Speed با چه واحدی ارائه می‌شود؟
    
14. Timestamp در کدام بخش از شیء Position قرار دارد؟
    
15. خطای `PERMISSION_DENIED` به چه معناست؟
    
16. خطای `POSITION_UNAVAILABLE` چه زمانی رخ می‌دهد؟
    
17. خطای `TIMEOUT` چه کاربردی دارد؟
    
18. تفاوت `getCurrentPosition()` و `watchPosition()` چیست؟
    
19. متد `clearWatch()` چه کاری انجام می‌دهد؟
    
20. Watch ID چیست؟
    
21. گزینه `enableHighAccuracy` چه کاربردی دارد؟
    
22. واحد `timeout` چیست؟
    
23. گزینه `maximumAge` چه چیزی را کنترل می‌کند؟
    
24. آیا `enableHighAccuracy: true` دقت موقعیت را تضمین می‌کند؟
    
25. چرا باید پس از پایان ردیابی از `clearWatch()` استفاده کنیم؟
    

## **17. جمع‌بندی فصل**

در این فصل با Geolocation API و روش دریافت موقعیت جغرافیایی کاربر آشنا شدیم.

نکات مهم:

- Geolocation API برای دریافت موقعیت جغرافیایی کاربر استفاده می‌شود.
    
- دسترسی به آن از طریق `navigator.geolocation` انجام می‌شود.
    
- متد `getCurrentPosition()` موقعیت فعلی را یک‌بار دریافت می‌کند.
    
- متد `watchPosition()` تغییرات موقعیت را دنبال می‌کند.
    
- متد `clearWatch()` ردیابی را متوقف می‌کند.
    
- `latitude` عرض جغرافیایی را مشخص می‌کند.
    
- `longitude` طول جغرافیایی را مشخص می‌کند.
    
- `accuracy` میزان دقت موقعیت را برحسب متر نشان می‌دهد.
    
- `heading` جهت حرکت دستگاه را مشخص می‌کند.
    
- `speed` سرعت حرکت را برحسب متر بر ثانیه ارائه می‌دهد.
    
- `timestamp` زمان مربوط به اطلاعات موقعیت را مشخص می‌کند.
    
- خطاهای اصلی شامل `PERMISSION_DENIED`، `POSITION_UNAVAILABLE` و `TIMEOUT` هستند.
    
- با Options می‌توان نحوه دریافت موقعیت را تنظیم کرد.
    
- برای استفاده از Geolocation API باید امنیت و حریم خصوصی کاربر رعایت شود.
    

---