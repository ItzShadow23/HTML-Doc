# **فصل 1: آشنایی با Web API در HTML (What is a Web API?)**

## **1. مقدمه**

در توسعه وب، HTML برای ساختار صفحه، CSS برای ظاهر و JavaScript برای ایجاد رفتارهای تعاملی استفاده می‌شوند.

اما گاهی JavaScript به‌تنهایی برای انجام بعضی کارها کافی نیست. برای مثال:

- دریافت موقعیت جغرافیایی کاربر
    
- ذخیره اطلاعات در مرورگر
    
- ایجاد قابلیت Drag and Drop
    
- اجرای پردازش‌ها در پس‌زمینه
    
- دریافت اطلاعات جدید از سرور بدون بارگذاری مجدد صفحه
    
- رسم نمودارها و اشکال گرافیکی
    

برای انجام این کارها می‌توان از **Web API** استفاده کرد.

### **API چیست؟**

API مخفف عبارت زیر است:

`Application Programming Interface`

به معنی «رابط برنامه‌نویسی کاربردی».

API مجموعه‌ای از ابزارها، توابع، متدها و قواعد است که به برنامه‌نویسان اجازه می‌دهد از قابلیت‌های یک نرم‌افزار، سیستم‌عامل یا سرویس دیگر استفاده کنند.

به زبان ساده، API مانند یک واسطه بین برنامه شما و قابلیت‌های یک سیستم دیگر عمل می‌کند.

### **Web API چیست؟**

Web API رابط برنامه‌نویسی‌ای است که برای استفاده در محیط وب طراحی شده است.

Web API به JavaScript اجازه می‌دهد از قابلیت‌های مختلف مرورگر و سرویس‌های اینترنتی استفاده کند.

برای مثال، به کمک Web API می‌توانیم بدون پیاده‌سازی سیستم موقعیت‌یابی از ابتدا، از قابلیت Geolocation مرورگر استفاده کنیم.

## **2. چرا Web API اهمیت دارد؟**

Web API قابلیت‌های مرورگر را گسترش می‌دهد و انجام کارهای پیچیده را ساده‌تر می‌کند.

مهم‌ترین مزایای آن عبارت‌اند از:

### **2.1. گسترش قابلیت‌های مرورگر (Extends Browser Functionality)**

مرورگرها امکاناتی دارند که می‌توان از طریق JavaScript به آن‌ها دسترسی پیدا کرد.

برای مثال:

- دسترسی به موقعیت جغرافیایی کاربر
    
- ذخیره اطلاعات در حافظه مرورگر
    
- کار با فایل‌ها و داده‌ها
    
- ایجاد ارتباط با سرور
    
- پردازش اطلاعات در پس‌زمینه
    

### **2.2. ساده‌سازی عملیات پیچیده (Simplifies Complex Operations)**

بدون Web API ممکن است مجبور شویم بسیاری از قابلیت‌ها را از ابتدا برنامه‌نویسی کنیم.

اما Web API ابزارهای آماده‌ای برای انجام این عملیات در اختیارمان قرار می‌دهد.

برای مثال، به جای طراحی یک سیستم ذخیره‌سازی اطلاعات از ابتدا، می‌توانیم از Web Storage API استفاده کنیم.

### **2.3. ارائه Syntax ساده‌تر (Provides Easy Syntax)**

Web API پیچیدگی بسیاری از عملیات را پشت یک رابط ساده پنهان می‌کند.

برای مثال، دریافت موقعیت کاربر با استفاده از Geolocation API به شکل زیر انجام می‌شود:

```
navigator.geolocation.getCurrentPosition(
    function(position) {
        console.log(position.coords.latitude);
        console.log(position.coords.longitude);
    }
);
```

در این مثال، مرورگر عملیات مربوط به دریافت موقعیت جغرافیایی را مدیریت می‌کند و JavaScript فقط از API مربوطه استفاده می‌کند.

## **3. انواع Web API**

مرورگرهای مدرن مجموعه‌ای از Web APIهای داخلی دارند.

این APIها برای انجام عملیات مختلف طراحی شده‌اند.

مهم‌ترین Web APIها عبارت‌اند از:

### **3.1. Geolocation API**

موقعیت جغرافیایی

از Geolocation API برای دریافت موقعیت جغرافیایی کاربر استفاده می‌شود.

این API می‌تواند اطلاعاتی مانند موارد زیر را در اختیار برنامه قرار دهد:

- Latitude: عرض جغرافیایی
    
- Longitude: طول جغرافیایی
    

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Geolocation API</title>
</head>
<body>

    <h2>Get Your Location</h2>

    <button onclick="getLocation()">
        Get Location
    </button>

    <p id="result"></p>

    <script>
        function getLocation() {
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    function(position) {
                        document.getElementById("result").innerHTML =
                            "Latitude: " + position.coords.latitude +
                            "<br>Longitude: " + position.coords.longitude;
                    },
                    function(error) {
                        document.getElementById("result").textContent =
                            "Unable to get your location.";
                    }
                );
            } else {
                document.getElementById("result").textContent =
                    "Geolocation is not supported.";
            }
        }
    </script>

</body>
</html>
```

**توضیح کد:**

- `navigator.geolocation`: دسترسی به Geolocation API مرورگر را فراهم می‌کند.
    
- `getCurrentPosition()`: درخواست دریافت موقعیت فعلی کاربر را ارسال می‌کند.
    
- `position.coords.latitude`: عرض جغرافیایی را دریافت می‌کند.
    
- `position.coords.longitude`: طول جغرافیایی را دریافت می‌کند.
    
- `if (navigator.geolocation)`: بررسی می‌کند که مرورگر از این قابلیت پشتیبانی می‌کند یا خیر.
    

نکته مهم: استفاده از موقعیت جغرافیایی به اجازه کاربر نیاز دارد. همچنین این قابلیت معمولاً باید در محیط امن مانند HTTPS یا localhost اجرا شود.

### **3.2. Drag and Drop API**

کشیدن و رها کردن

Drag and Drop API امکان جابه‌جایی عناصر با استفاده از ماوس یا روش‌های ورودی سازگار را فراهم می‌کند.

برای مثال:

- انتقال یک کارت از یک ستون به ستون دیگر
    
- جابه‌جایی فایل‌ها
    
- ساخت رابط‌های کاربری تعاملی
    
- ایجاد سیستم مرتب‌سازی عناصر
    

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Drag and Drop API</title>

    <style>
        #box {
            width: 150px;
            padding: 20px;
            background-color: lightblue;
            cursor: move;
        }

        #target {
            width: 200px;
            height: 150px;
            margin-top: 20px;
            padding: 10px;
            border: 2px dashed black;
        }
    </style>
</head>
<body>

    <div id="box" draggable="true">
        Drag Me
    </div>

    <div id="target">
        Drop Here
    </div>

    <script>
        const box = document.getElementById("box");
        const target = document.getElementById("target");

        box.addEventListener("dragstart", function(event) {
            event.dataTransfer.setData("text", event.target.id);
        });

        target.addEventListener("dragover", function(event) {
            event.preventDefault();
        });

        target.addEventListener("drop", function(event) {
            event.preventDefault();

            const elementId = event.dataTransfer.getData("text");
            const element = document.getElementById(elementId);

            target.appendChild(element);
        });
    </script>

</body>
</html>
```

**توضیح کد:**

- `draggable="true"`: عنصر را قابل کشیدن می‌کند.
    
- `dragstart`: هنگام شروع عملیات کشیدن اجرا می‌شود.
    
- `dataTransfer.setData()`: اطلاعات موردنیاز برای انتقال را ذخیره می‌کند.
    
- `dragover`: زمانی اجرا می‌شود که عنصر در حال کشیده شدن روی محدوده مقصد است.
    
- `event.preventDefault()`: رفتار پیش‌فرض را متوقف می‌کند تا عملیات Drop مجاز باشد.
    
- `drop`: هنگام رها کردن عنصر اجرا می‌شود.
    
- `appendChild()`: عنصر را به محدوده مقصد منتقل می‌کند.
    

نکته: Drag and Drop بومی HTML بیشتر برای تعاملات ماوس و ورودی‌های سازگار طراحی شده است. برای پشتیبانی مناسب از دستگاه‌های لمسی و صفحه‌کلید، باید راهکارهای جایگزین نیز در نظر گرفته شوند.

### **3.3. Web Storage API**

ذخیره‌سازی اطلاعات

Web Storage API به مرورگر اجازه می‌دهد اطلاعات را به شکل جفت‌های Key/Value ذخیره کند.

این روش در بسیاری از موارد جایگزین ساده‌تری برای Cookie محسوب می‌شود.

Web Storage دو بخش اصلی دارد:

|نوع|توضیح|
|---|---|
|`localStorage`|اطلاعات را تا زمان حذف شدن نگه می‌دارد.|
|`sessionStorage`|اطلاعات را برای مدت Session جاری نگه می‌دارد.|

مثال استفاده از `localStorage`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Web Storage API</title>
</head>
<body>

    <button onclick="saveData()">Save Name</button>
    <button onclick="showData()">Show Name</button>
    <button onclick="removeData()">Remove Name</button>

    <p id="result"></p>

    <script>
        function saveData() {
            localStorage.setItem("username", "Ali");
        }

        function showData() {
            const name = localStorage.getItem("username");

            document.getElementById("result").textContent =
                name ?? "No data found";
        }

        function removeData() {
            localStorage.removeItem("username");
        }
    </script>

</body>
</html>
```

**توضیح متدهای مهم:**

|متد|کاربرد|
|---|---|
|`setItem(key, value)`|ذخیره اطلاعات|
|`getItem(key)`|دریافت اطلاعات|
|`removeItem(key)`|حذف یک مقدار|
|`clear()`|حذف تمام اطلاعات Storage|

مثال:

```
localStorage.setItem("theme", "dark");

const theme = localStorage.getItem("theme");

localStorage.removeItem("theme");

localStorage.clear();
```

تفاوت `localStorage` و `sessionStorage`:

```
// Persistent storage
localStorage.setItem("username", "Ali");

// Session storage
sessionStorage.setItem("username", "Ali");
```

- `localStorage` پس از بسته شدن مرورگر نیز باقی می‌ماند.
    
- `sessionStorage` معمولاً با پایان Session مربوط به تب حذف می‌شود.
    

نکته امنیتی: اطلاعات حساس مانند رمز عبور، Tokenهای مهم و اطلاعات محرمانه را بدون طراحی امنیتی مناسب در Web Storage ذخیره نکنید؛ زیرا JavaScript اجراشده در همان Origin می‌تواند به آن دسترسی داشته باشد.

### **3.4. Web Workers API**

پردازش در پس‌زمینه

Web Workers API امکان اجرای JavaScript در یک Thread جداگانه را فراهم می‌کند.

به کمک Web Worker می‌توان عملیات سنگین را از Main Thread جدا کرد.

در نتیجه، مرورگر می‌تواند هم‌زمان با اجرای پردازش‌های سنگین، تعاملات صفحه را پاسخ دهد.

برای مثال:

- انجام محاسبات سنگین
    
- پردازش حجم زیادی از داده‌ها
    
- پردازش اطلاعات در پس‌زمینه
    
- جلوگیری از مسدود شدن رابط کاربری
    

مثال:

**فایل index.html**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Web Workers API</title>
</head>
<body>

    <h2>Web Worker Example</h2>

    <button onclick="startWorker()">Start Worker</button>

    <p id="result"></p>

    <script>
        let worker;

        function startWorker() {
            if (typeof Worker !== "undefined") {
                if (!worker) {
                    worker = new Worker("worker.js");
                }

                worker.onmessage = function(event) {
                    document.getElementById("result").textContent =
                        event.data;
                };

                worker.postMessage("start");
            } else {
                document.getElementById("result").textContent =
                    "Web Workers are not supported.";
            }
        }
    </script>

</body>
</html>
```

**فایل worker.js**

```
self.onmessage = function(event) {
    if (event.data === "start") {
        let result = 0;

        for (let i = 0; i < 100000000; i++) {
            result += i;
        }

        self.postMessage(result);
    }
};
```

**توضیح کد:**

- `new Worker("worker.js")`: یک Web Worker ایجاد می‌کند.
    
- `postMessage()`: اطلاعات را بین صفحه و Worker ارسال می‌کند.
    
- `onmessage`: پیام دریافتی را مدیریت می‌کند.
    
- `self`: به محیط اجرای Worker اشاره می‌کند.
    
- `self.postMessage()`: نتیجه پردازش را به صفحه اصلی ارسال می‌کند.
    

نکات مهم:

- Web Worker به DOM صفحه دسترسی مستقیم ندارد.
    
- ارتباط Worker و صفحه از طریق Message انجام می‌شود.
    
- Worker می‌تواند پردازش‌های سنگین را در Thread جداگانه انجام دهد.
    
- Web Worker برای همه عملیات‌ها مناسب نیست؛ ایجاد Worker نیز هزینه پردازشی دارد.
    

### **3.5. Server-Sent Events API (SSE)**

دریافت اطلاعات زنده از سرور

Server-Sent Events یا SSE قابلیتی است که به صفحه وب اجازه می‌دهد اطلاعات جدید را به صورت خودکار از سرور دریافت کند.

در این روش، ارتباط از سرور به سمت مرورگر برقرار می‌شود.

برای مثال:

- نمایش قیمت‌های به‌روزشده
    
- نمایش اعلان‌های جدید
    
- دریافت وضعیت پردازش‌ها
    
- نمایش اخبار زنده
    
- دریافت تغییرات اطلاعات از سرور
    

مثال سمت مرورگر:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Server-Sent Events</title>
</head>
<body>

    <h2>Live Updates</h2>

    <p id="result">Waiting for updates...</p>

    <script>
        if (typeof EventSource !== "undefined") {
            const source = new EventSource("events.php");

            source.onmessage = function(event) {
                document.getElementById("result").textContent =
                    event.data;
            };

            source.onerror = function() {
                console.log("Connection error");
            };
        } else {
            document.getElementById("result").textContent =
                "SSE is not supported.";
        }
    </script>

</body>
</html>
```

در این مثال، مرورگر به آدرس `events.php` متصل می‌شود و منتظر دریافت پیام از سرور می‌ماند.

برای اجرای کامل مثال، سرور باید پاسخ SSE ارسال کند.

نمونه ساده با PHP:

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");

while (true) {
    echo "data: " . date("H:i:s") . "\n\n";

    ob_flush();
    flush();

    sleep(1);
}
```

**توضیح مفاهیم:**

- `EventSource`: برای ایجاد ارتباط SSE استفاده می‌شود.
    
- `onmessage`: پیام‌های دریافتی از سرور را دریافت می‌کند.
    
- `event.data`: محتوای پیام دریافتی را نگه می‌دارد.
    
- `onerror`: خطاهای ارتباط را مدیریت می‌کند.
    

نکته: SSE ارتباط یک‌طرفه از سرور به مرورگر است. برای ارتباط دوطرفه می‌توان از WebSocket استفاده کرد.

### **3.6. Canvas API**

رسم گرافیک با JavaScript

Canvas API به کمک عنصر HTML یعنی `<canvas>` امکان رسم اشکال و گرافیک را با JavaScript فراهم می‌کند.

از این API می‌توان برای موارد زیر استفاده کرد:

- رسم خطوط و اشکال هندسی
    
- ساخت نمودارها
    
- طراحی بازی‌های دوبعدی
    
- ایجاد انیمیشن
    
- پردازش و نمایش تصاویر
    

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Canvas API</title>
</head>
<body>

    <canvas id="myCanvas" width="300" height="200">
        Your browser does not support canvas.
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.fillStyle = "blue";

        ctx.fillRect(20, 20, 100, 60);

        ctx.beginPath();
        ctx.arc(200, 80, 40, 0, Math.PI * 2);

        ctx.fillStyle = "red";
        ctx.fill();
    </script>

</body>
</html>
```

**توضیح کد:**

- `<canvas>`: محدوده‌ای برای رسم گرافیک ایجاد می‌کند.
    
- `getContext("2d")`: محیط رسم دوبعدی را دریافت می‌کند.
    
- `fillStyle`: رنگ پر کردن شکل را مشخص می‌کند.
    
- `fillRect()`: یک مستطیل رسم می‌کند.
    
- `beginPath()`: مسیر جدیدی برای رسم ایجاد می‌کند.
    
- `arc()`: یک کمان یا دایره تعریف می‌کند.
    
- `fill()`: شکل تعریف‌شده را پر می‌کند.
    

نکته: محتوای Canvas به صورت Bitmap رسم می‌شود و برخلاف عناصر HTML معمولی، هر شکل رسم‌شده به‌صورت یک عنصر DOM مستقل قابل انتخاب نیست. بنابراین برای گرافیک‌های پیچیده باید دسترس‌پذیری و جایگزین متنی نیز در نظر گرفته شود.

## **4. تفاوت Built-in Web APIs و Third-party APIs**

Web APIها را می‌توان از نظر منبع ارائه به دو دسته کلی تقسیم کرد.

### **4.1. Built-in Web APIs**

این APIها در مرورگر وجود دارند و برای استفاده از آن‌ها معمولاً نیازی به نصب کتابخانه خارجی نیست.

مثال:

- Geolocation API
    
- Web Storage API
    
- Web Workers API
    
- Canvas API
    
- Drag and Drop API
    
- Server-Sent Events API
    

نمونه:

```
localStorage.setItem("name", "Ali");
```

در این مثال، مستقیماً از قابلیت داخلی مرورگر استفاده می‌کنیم.

### **4.2. Third-party APIs**

این APIها توسط شرکت‌ها، سرویس‌ها یا توسعه‌دهندگان دیگر ارائه می‌شوند و جزو قابلیت‌های داخلی مرورگر نیستند.

برای استفاده از آن‌ها معمولاً باید از طریق شبکه به سرویس مربوطه متصل شویم و مستندات و شرایط استفاده آن را رعایت کنیم.

مثال:

- YouTube API
    
- X API
    
- Facebook API
    
- Google Maps Platform API
    
- OpenWeather API
    

برای مثال، YouTube API می‌تواند امکاناتی برای تعامل با اطلاعات و ویدئوهای YouTube در یک وب‌سایت فراهم کند.

**تفاوت اصلی:**

|ویژگی|Built-in Web API|Third-party API|
|---|---|---|
|ارائه‌دهنده|مرورگر یا استانداردهای وب|شرکت یا سرویس خارجی|
|نصب کتابخانه|معمولاً لازم نیست|ممکن است لازم باشد|
|ارتباط با اینترنت|بسته به API|معمولاً لازم است|
|وابستگی به سرویس خارجی|معمولاً ندارد|معمولاً دارد|
|نمونه|`localStorage`|YouTube API|

نکته: Third-party API لزوماً به معنی دانلود یک کتابخانه نیست. بسیاری از این APIها از طریق درخواست HTTP و با استفاده از `fetch()` قابل استفاده هستند.

مثال ساده:

```
fetch("https://api.example.com/users")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        console.error("Error:", error);
    });
```

در این مثال، JavaScript با استفاده از Fetch API به یک سرویس خارجی درخواست ارسال می‌کند.

## **5. نکات مهم هنگام استفاده از Web API**

استفاده از Web API باید با رعایت چند اصل مهم انجام شود.

### **5.1. بررسی پشتیبانی مرورگر (Browser Support)**

همه مرورگرها یا نسخه‌های قدیمی آن‌ها از تمام Web APIها پشتیبانی نمی‌کنند.

بنابراین قبل از استفاده باید بررسی کنیم که API موردنظر در مرورگر کاربر وجود دارد یا خیر.

مثال:

```
if ("geolocation" in navigator) {
    console.log("Geolocation is supported.");
} else {
    console.log("Geolocation is not supported.");
}
```

روش دیگری برای بررسی وجود یک قابلیت:

```
if (typeof Worker !== "undefined") {
    console.log("Web Workers are supported.");
} else {
    console.log("Web Workers are not supported.");
}
```

در صورت پشتیبانی نشدن API باید راهکار جایگزین یا پیام مناسبی به کاربر ارائه شود.

### **5.2. مدیریت خطا (Error Handling)**

ممکن است یک Web API با وجود پشتیبانی مرورگر، در شرایط خاصی نتواند عملیات موردنظر را انجام دهد.

برای مثال:

- کاربر اجازه دسترسی به موقعیت مکانی را ندهد.
    
- اتصال اینترنت قطع شود.
    
- سرور پاسخ نامعتبر ارسال کند.
    
- اطلاعات موردنیاز در دسترس نباشند.
    

بنابراین باید خطاها را مدیریت کنیم.

مثال:

```
async function getUsers() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.error("Error:", error.message);
    }
}

getUsers();
```

در این مثال:

- `try`: کدی که ممکن است خطا ایجاد کند.
    
- `catch`: مدیریت خطاهای رخ‌داده.
    
- `response.ok`: بررسی موفقیت‌آمیز بودن وضعیت HTTP پاسخ.
    
- `response.json()`: تبدیل پاسخ JSON به داده JavaScript.
    

### **5.3. دریافت اجازه کاربر (User Permission)**

برخی Web APIها برای دسترسی به اطلاعات حساس به اجازه کاربر نیاز دارند.

برای مثال:

- موقعیت جغرافیایی
    
- دوربین
    
- میکروفون
    
- اعلان‌های مرورگر
    

در چنین شرایطی نباید فرض کنیم که کاربر حتماً اجازه دسترسی را صادر می‌کند.

مثال:

```
navigator.geolocation.getCurrentPosition(
    function(position) {
        console.log(position.coords.latitude);
    },
    function(error) {
        console.log("Permission denied or location unavailable.");
    }
);
```

مرورگر می‌تواند از کاربر درخواست اجازه کند. اگر کاربر اجازه ندهد، تابع مدیریت خطا اجرا می‌شود.

**نکته امنیتی:** فقط زمانی درخواست دسترسی کنید که واقعاً برای قابلیت موردنظر لازم باشد و دلیل استفاده از اطلاعات را برای کاربر توضیح دهید.

## **6. جدول مقایسه Web APIهای معرفی‌شده**

|Web API|کاربرد اصلی|نمونه استفاده|
|---|---|---|
|Geolocation|دریافت موقعیت کاربر|نقشه و مسیریابی|
|Drag and Drop|جابه‌جایی عناصر|مرتب‌سازی کارت‌ها|
|Web Storage|ذخیره اطلاعات|ذخیره تنظیمات کاربر|
|Web Workers|پردازش در پس‌زمینه|محاسبات سنگین|
|Server-Sent Events|دریافت اطلاعات زنده|اعلان‌ها و وضعیت لحظه‌ای|
|Canvas|رسم گرافیک|بازی و نمودار|

## **7. اشتباهات رایج**

### **اشتباه 1: تصور اینکه همه Web APIها در تمام مرورگرها پشتیبانی می‌شوند**

نادرست:

```
navigator.geolocation.getCurrentPosition(
    function(position) {
        console.log(position);
    }
);
```

بهتر:

```
if ("geolocation" in navigator) {
    navigator.geolocation.getCurrentPosition(
        function(position) {
            console.log(position);
        },
        function(error) {
            console.log(error.message);
        }
    );
} else {
    console.log("Geolocation is not supported.");
}
```

### **اشتباه 2: نادیده گرفتن خطاها**

اگر عملیات API با شکست مواجه شود و هیچ مدیریت خطایی وجود نداشته باشد، تجربه کاربری نامناسبی ایجاد می‌شود.

همیشه شرایط شکست عملیات را نیز در نظر بگیرید.

### **اشتباه 3: درخواست دسترسی بدون اطلاع کاربر**

درخواست دسترسی به موقعیت جغرافیایی یا دوربین بدون توضیح مناسب می‌تواند باعث بی‌اعتمادی کاربر شود.

### **اشتباه 4: تصور اینکه Web API همان JavaScript است**

JavaScript یک زبان برنامه‌نویسی است؛ اما Web API مجموعه‌ای از قابلیت‌ها و رابط‌هایی است که محیط مرورگر یا سرویس‌های دیگر در اختیار JavaScript قرار می‌دهند.

### **اشتباه 5: تصور اینکه تمام APIها به یک شکل کار می‌کنند**

هر API متدها، رویدادها، محدودیت‌ها و روش استفاده مخصوص به خود را دارد.

برای مثال، `localStorage` به شکل مستقیم و هم‌زمان کار می‌کند، اما `fetch()` یک عملیات ناهم‌زمان است.

## **8. نکات تکمیلی**

### **8.1. ارتباط JavaScript و Web API**

JavaScript برای استفاده از Web APIها به قابلیت‌هایی دسترسی دارد که محیط مرورگر در اختیار آن قرار می‌دهد.

برای مثال:

```
// Browser Web API
console.log(navigator.userAgent);

// Web Storage API
localStorage.setItem("theme", "dark");

// Fetch API
fetch("https://example.com/data");
```

در این مثال‌ها، JavaScript از قابلیت‌های ارائه‌شده توسط محیط مرورگر استفاده می‌کند.

### **8.2. تفاوت Web API و JavaScript API**

این دو اصطلاح ممکن است شبیه به نظر برسند، اما همیشه یک مفهوم ندارند.

- JavaScript API می‌تواند به هر رابط برنامه‌نویسی‌ای اشاره کند که از JavaScript قابل استفاده است.
    
- Web API معمولاً به رابط‌هایی گفته می‌شود که محیط وب و مرورگر در اختیار برنامه‌نویس قرار می‌دهد.
    

### **8.3. تفاوت Web API و REST API**

Web API یک مفهوم گسترده است و فقط به APIهای سروری محدود نمی‌شود.

REST API معمولاً نوعی رابط ارتباطی بین Client و Server است که از اصول REST پیروی می‌کند.

مثال:

```
fetch("https://api.example.com/products")
    .then(response => response.json())
    .then(products => console.log(products));
```

در این مثال، مرورگر با یک API سروری ارتباط برقرار می‌کند.

### **8.4. مفهوم Asynchronous API**

برخی APIها عملیات خود را به شکل ناهم‌زمان (Asynchronous) انجام می‌دهند.

یعنی JavaScript برای پایان یافتن عملیات منتظر نمی‌ماند و می‌تواند دستورات دیگر را اجرا کند.

نمونه:

```
fetch("https://jsonplaceholder.typicode.com/posts")
    .then(response => response.json())
    .then(data => {
        console.log(data);
    });

console.log("This message may appear first.");
```

در این مثال، پیام آخر ممکن است قبل از دریافت اطلاعات از سرور نمایش داده شود.

## **9. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|API|رابط برنامه‌نویسی کاربردی|
|Web API|رابط برنامه‌نویسی وب|
|Browser|مرورگر|
|Built-in API|API داخلی|
|Third-party API|API شخص ثالث|
|Geolocation|موقعیت جغرافیایی|
|Latitude|عرض جغرافیایی|
|Longitude|طول جغرافیایی|
|Drag and Drop|کشیدن و رها کردن|
|Web Storage|ذخیره‌سازی اطلاعات در مرورگر|
|Local Storage|ذخیره‌سازی ماندگار در مرورگر|
|Session Storage|ذخیره‌سازی مخصوص Session|
|Web Worker|پردازشگر جداگانه در مرورگر|
|Main Thread|رشته اصلی اجرای صفحه|
|Server-Sent Events|ارسال رویداد از سرور به مرورگر|
|Canvas|بوم رسم گرافیکی|
|Browser Support|پشتیبانی مرورگر|
|Error Handling|مدیریت خطا|
|User Permission|اجازه کاربر|
|Asynchronous|ناهم‌زمان|
|Client|سمت کاربر|
|Server|سمت سرور|
|DOM|مدل شیءگرای سند HTML|

## **10. تمرین‌ها**

### **تمرین 1: تعریف Web API**

Web API چیست و چه تفاوتی با JavaScript دارد؟

**پاسخ:**

Web API مجموعه‌ای از قابلیت‌ها و رابط‌های برنامه‌نویسی است که مرورگر یا سرویس‌های وب در اختیار برنامه‌نویس قرار می‌دهند.

JavaScript زبان برنامه‌نویسی است که می‌تواند از این قابلیت‌ها استفاده کند.

### **تمرین 2: شناسایی API مناسب**

برای هر قابلیت، Web API مناسب را مشخص کنید:

- دریافت موقعیت کاربر
    
- ذخیره نام کاربر در مرورگر
    
- رسم یک دایره
    
- اجرای محاسبات سنگین در پس‌زمینه
    
- دریافت اعلان‌های زنده از سرور
    

**پاسخ:**

|قابلیت|API|
|---|---|
|دریافت موقعیت کاربر|Geolocation API|
|ذخیره نام کاربر|Web Storage API|
|رسم دایره|Canvas API|
|محاسبات سنگین|Web Workers API|
|دریافت اطلاعات زنده|Server-Sent Events API|

### **تمرین 3: ذخیره اطلاعات**

کدی بنویسید که نام کاربر را در `localStorage` ذخیره کند و سپس آن را نمایش دهد.

**پاسخ:**

```
localStorage.setItem("username", "Sara");

const username = localStorage.getItem("username");

console.log(username);
```

### **تمرین 4: بررسی پشتیبانی**

کدی بنویسید که بررسی کند مرورگر از Web Workers پشتیبانی می‌کند یا خیر.

**پاسخ:**

```
if (typeof Worker !== "undefined") {
    console.log("Supported");
} else {
    console.log("Not Supported");
}
```

### **تمرین 5: مدیریت خطا**

کدی بنویسید که اطلاعات را از یک API دریافت کند و در صورت بروز خطا، پیام مناسبی نمایش دهد.

**پاسخ:**

```
async function loadData() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/posts"
        );

        if (!response.ok) {
            throw new Error("Failed to load data");
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.error(error.message);
    }
}

loadData();
```

## **11. Mini Project: ساخت صفحه معرفی قابلیت‌های Web API**

در این پروژه یک صفحه ساده طراحی می‌کنیم که قابلیت‌های زیر را داشته باشد:

- دریافت موقعیت جغرافیایی کاربر
    
- ذخیره نام کاربر در Local Storage
    
- نمایش نام ذخیره‌شده
    
- رسم یک مستطیل با Canvas
    

کد کامل:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Web API Mini Project</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }

        section {
            margin-bottom: 25px;
            padding: 15px;
            border: 1px solid #ccc;
        }

        button {
            padding: 10px 15px;
            cursor: pointer;
        }

        canvas {
            border: 1px solid black;
        }
    </style>
</head>

<body>

    <h1>Web API Demo</h1>

    <section>
        <h2>Geolocation API</h2>

        <button onclick="getLocation()">
            Get My Location
        </button>

        <p id="locationResult"></p>
    </section>

    <section>
        <h2>Web Storage API</h2>

        <input
            type="text"
            id="username"
            placeholder="Enter your name"
        >

        <button onclick="saveName()">
            Save Name
        </button>

        <button onclick="showName()">
            Show Name
        </button>

        <p id="nameResult"></p>
    </section>

    <section>
        <h2>Canvas API</h2>

        <canvas
            id="myCanvas"
            width="300"
            height="150"
        >
        </canvas>
    </section>

    <script>
        // Geolocation API

        function getLocation() {
            const result =
                document.getElementById("locationResult");

            if ("geolocation" in navigator) {
                navigator.geolocation.getCurrentPosition(
                    function(position) {
                        result.textContent =
                            "Latitude: " +
                            position.coords.latitude +
                            " | Longitude: " +
                            position.coords.longitude;
                    },
                    function(error) {
                        result.textContent =
                            "Unable to get location: " +
                            error.message;
                    }
                );
            } else {
                result.textContent =
                    "Geolocation is not supported.";
            }
        }

        // Web Storage API

        function saveName() {
            const username =
                document.getElementById("username").value.trim();

            if (!username) {
                document.getElementById("nameResult").textContent =
                    "Please enter your name.";

                return;
            }

            localStorage.setItem("username", username);

            document.getElementById("nameResult").textContent =
                "Name saved successfully.";
        }

        function showName() {
            const username =
                localStorage.getItem("username");

            document.getElementById("nameResult").textContent =
                username ?? "No saved name found.";
        }

        // Canvas API

        const canvas =
            document.getElementById("myCanvas");

        const ctx =
            canvas.getContext("2d");

        ctx.fillStyle = "blue";

        ctx.fillRect(30, 30, 120, 70);
    </script>

</body>
</html>
```

**نکات پروژه:**

- در بخش اول از Geolocation API استفاده شده است.
    
- در بخش دوم اطلاعات کاربر با Web Storage API ذخیره می‌شود.
    
- در بخش سوم با Canvas API یک مستطیل رسم می‌شود.
    
- برای قابلیت موقعیت جغرافیایی باید اجازه کاربر دریافت شود.
    
- اطلاعات ذخیره‌شده در Local Storage پس از بسته شدن مرورگر نیز باقی می‌مانند.
    

## **12. سؤالات ارزیابی**

1. API مخفف چه عبارتی است؟
    
2. Web API چه کاربردی دارد؟
    
3. سه مورد از مزایای Web API را نام ببرید.
    
4. Geolocation API برای چه کاری استفاده می‌شود؟
    
5. تفاوت Latitude و Longitude چیست؟
    
6. Drag and Drop API چه قابلیتی ایجاد می‌کند؟
    
7. تفاوت `localStorage` و `sessionStorage` چیست؟
    
8. متد `setItem()` چه کاری انجام می‌دهد؟
    
9. Web Workers API چه مشکلی را حل می‌کند؟
    
10. آیا Web Worker می‌تواند مستقیماً DOM صفحه را تغییر دهد؟
    
11. Server-Sent Events چه کاربردی دارد؟
    
12. تفاوت SSE و ارتباط دوطرفه چیست؟
    
13. Canvas API برای چه کاری استفاده می‌شود؟
    
14. تفاوت Built-in API و Third-party API چیست؟
    
15. چرا باید قبل از استفاده از یک API، Browser Support را بررسی کنیم؟
    
16. چرا Error Handling در استفاده از APIها اهمیت دارد؟
    
17. چه زمانی باید از کاربر Permission دریافت کنیم؟
    
18. تفاوت Web API و REST API چیست؟
    
19. مفهوم Asynchronous در JavaScript چیست؟
    
20. آیا تمام Web APIها برای اجرا به اینترنت نیاز دارند؟
    

## **13. جمع‌بندی فصل**

در این فصل با مفهوم Web API و کاربرد آن در توسعه وب آشنا شدیم.

مهم‌ترین نکات:

- API مخفف Application Programming Interface است.
    
- Web API امکان استفاده از قابلیت‌های مرورگر و سرویس‌های وب را فراهم می‌کند.
    
- مرورگرها دارای مجموعه‌ای از Built-in Web APIها هستند.
    
- Geolocation API برای دریافت موقعیت کاربر استفاده می‌شود.
    
- Drag and Drop API قابلیت کشیدن و رها کردن را فراهم می‌کند.
    
- Web Storage API برای ذخیره اطلاعات در مرورگر کاربرد دارد.
    
- Web Workers API امکان اجرای پردازش‌ها در Thread جداگانه را فراهم می‌کند.
    
- Server-Sent Events برای دریافت اطلاعات زنده از سرور استفاده می‌شود.
    
- Canvas API برای رسم گرافیک با JavaScript کاربرد دارد.
    
- Third-party APIها توسط سرویس‌ها و شرکت‌های خارجی ارائه می‌شوند.
    
- هنگام استفاده از API باید پشتیبانی مرورگر، مدیریت خطا و Permission کاربر را در نظر گرفت.
    

---