# **فصل 6: HTML Web Workers API**

## **1. مقدمه**

یکی از مشکلات اجرای JavaScript در صفحات وب این است که کدهای JavaScript معمولاً روی یک Thread اصلی (Main Thread) اجرا می‌شوند.

اگر یک اسکریپت سنگین اجرا شود، ممکن است مرورگر تا پایان اجرای آن نتواند به‌درستی به تعاملات کاربر پاسخ دهد.

برای مثال:

- کاربر روی یک دکمه کلیک می‌کند.
    
- یک محاسبه سنگین در JavaScript شروع می‌شود.
    
- محاسبه زمان زیادی طول می‌کشد.
    
- صفحه موقتاً کند یا غیرقابل تعامل می‌شود.
    
- کاربر نمی‌تواند به‌راحتی با صفحه کار کند.
    

برای حل این مشکل از **Web Workers API** استفاده می‌کنیم.

Web Workers به ما اجازه می‌دهد برخی کدهای JavaScript را در پس‌زمینه (Background) و خارج از Thread اصلی اجرا کنیم.

در نتیجه، Thread اصلی می‌تواند هم‌زمان به کارهایی مانند نمایش صفحه، دریافت کلیک‌ها و تعاملات کاربر رسیدگی کند.

### **کاربردهای Web Workers**

- انجام محاسبات ریاضی سنگین
    
- پردازش حجم زیادی از داده‌ها
    
- پردازش اطلاعات دریافتی از سرور
    
- مرتب‌سازی و فیلتر کردن داده‌های بزرگ
    
- پردازش فایل‌ها
    
- اجرای الگوریتم‌های پیچیده
    
- انجام عملیات پس‌زمینه بدون مسدود کردن رابط کاربری
    

### **مزایای Web Workers**

- جلوگیری از مسدود شدن Thread اصلی
    
- بهبود پاسخ‌گویی رابط کاربری
    
- اجرای محاسبات سنگین در پس‌زمینه
    
- امکان ارتباط بین Thread اصلی و Worker
    
- امکان مدیریت و متوقف کردن Worker
    

## **2. Web Worker چیست؟**

**Web Worker** یک محیط اجرای مستقل برای JavaScript است که در مرورگر ایجاد می‌شود و می‌تواند کدهای خود را خارج از Thread اصلی اجرا کند.

به زبان ساده، Web Worker مانند یک نیروی کمکی است که بخشی از کارهای سنگین برنامه را انجام می‌دهد تا Thread اصلی بتواند روی رابط کاربری تمرکز کند.

ساختار مفهومی اجرای Web Worker

```
              Browser
                 |
        +--------+--------+
        |                 |
   Main Thread       Web Worker
        |                 |
   User Interface     Heavy Tasks
        |                 |
   HTML / DOM          Calculations
        |                 |
        +------ Messages-+
```

### **مثال بدون Web Worker**

فرض کنید بخواهیم یک حلقه بسیار بزرگ را اجرا کنیم:

```
let result = 0;

for (let i = 0; i < 1000000000; i++) {
    result += i;
}

console.log(result);
```

این عملیات روی Thread اصلی اجرا می‌شود.

در زمان اجرای حلقه، ممکن است صفحه نتواند به‌درستی به تعاملات کاربر پاسخ دهد.

### **مثال با Web Worker**

می‌توانیم عملیات سنگین را به یک فایل JavaScript جداگانه منتقل کنیم و آن را به‌عنوان Worker اجرا کنیم.

در این حالت:

- فایل اصلی مسئول رابط کاربری است.
    
- فایل Worker مسئول محاسبات سنگین است.
    
- ارتباط بین آن‌ها از طریق Message انجام می‌شود.
    

**نکته:** Web Worker باعث نمی‌شود محاسبات سریع‌تر شوند؛ هدف اصلی آن جلوگیری از مسدود شدن Thread اصلی است.

## **3. انواع Web Worker**

Web Workers انواع مختلفی دارند.

### **3.1. Dedicated Worker**

رایج‌ترین نوع Web Worker است.

این Worker به یک صفحه یا اسکریپت ایجادکننده اختصاص دارد.

ویژگی‌ها:

- توسط یک صفحه یا Worker ایجاد می‌شود.
    
- ارتباط مستقیم با همان ایجادکننده دارد.
    
- با استفاده از `postMessage()` و رویداد `message` ارتباط برقرار می‌کند.
    
- برای اجرای محاسبات مستقل مناسب است.
    

مثال:

```
const worker = new Worker("worker.js");
```

### **3.2. Shared Worker**

یک Shared Worker می‌تواند توسط چند صفحه یا Context مختلف، در صورت سازگاری Origin و شرایط دسترسی، استفاده شود.

برای ارتباط با Shared Worker از `MessagePort` استفاده می‌شود.

مثال:

```
const worker = new SharedWorker("shared-worker.js");
```

در این فصل بیشتر روی Dedicated Worker تمرکز می‌کنیم؛ زیرا رایج‌ترین نوع در مثال‌های مقدماتی است.

### **3.3. Service Worker**

Service Worker نوع دیگری از Worker است که برای قابلیت‌هایی مانند موارد زیر استفاده می‌شود:

- مدیریت درخواست‌های شبکه
    
- ساخت برنامه‌های قابل استفاده به‌صورت Offline
    
- مدیریت Cache
    
- دریافت Push Notification
    
- مدیریت برخی رویدادهای پس‌زمینه
    

مثال:

```
navigator.serviceWorker.register("service-worker.js");
```

**نکته:** Service Worker با Dedicated Worker تفاوت دارد و نباید این دو را یکسان در نظر گرفت.

## **4. بررسی پشتیبانی مرورگر از Web Workers**

قبل از استفاده از Web Workers می‌توانیم بررسی کنیم که مرورگر از این قابلیت پشتیبانی می‌کند یا خیر.

برای این کار از `typeof` استفاده می‌کنیم.

Syntax:

```
typeof Worker !== "undefined"
```

اگر نتیجه `true` باشد، مرورگر از Worker API پشتیبانی می‌کند.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Worker Support</title>
</head>

<body>

    <p id="result"></p>

    <script>
        const result = document.getElementById("result");

        if (typeof Worker !== "undefined") {
            result.textContent = "Web Workers are supported!";
        } else {
            result.textContent = "Web Workers are not supported!";
        }
    </script>

</body>

</html>
```

### **توضیح کد**

```
typeof Worker !== "undefined"
```

بررسی می‌کند که آیا `Worker` در محیط مرورگر تعریف شده است یا خیر.

اگر تعریف شده باشد:

```
result.textContent = "Web Workers are supported!";
```

پیام پشتیبانی نمایش داده می‌شود.

در غیر این صورت:

```
result.textContent = "Web Workers are not supported!";
```

پیام عدم پشتیبانی نمایش داده می‌شود.

**نکته:** وجود `Worker` به معنی تضمین موفقیت ایجاد Worker نیست. ممکن است مسیر فایل، محدودیت‌های امنیتی یا شرایط اجرای صفحه مانع ایجاد آن شوند.

## **5. ایجاد فایل Web Worker**

برای استفاده از Dedicated Worker معمولاً یک فایل JavaScript جداگانه ایجاد می‌کنیم.

فرض کنید ساختار پروژه ما به این شکل باشد:

```
project/
│
├── index.html
│
└── worker.js
```

فایل `worker.js` شامل کدهایی است که باید در پس‌زمینه اجرا شوند.

### **مثال: شمارش اعداد**

محتوای فایل `worker.js`:

```
let count = 0;

function timedCount() {
    count++;

    postMessage(count);

    setTimeout(timedCount, 500);
}

timedCount();
```

### **بررسی کد**

**1. تعریف متغیر**

```
let count = 0;
```

متغیری برای نگهداری تعداد اعداد تعریف می‌کنیم.

**2. تعریف تابع**

```
function timedCount() {
```

تابعی ایجاد می‌کنیم که عملیات شمارش را انجام می‌دهد.

**3. افزایش مقدار**

```
count++;
```

در هر بار اجرای تابع، مقدار `count` یک واحد افزایش پیدا می‌کند.

**4. ارسال پیام**

```
postMessage(count);
```

مقدار شمارنده برای Thread اصلی ارسال می‌شود.

**5. اجرای مجدد تابع**

```
setTimeout(timedCount, 500);
```

تابع پس از گذشت 500 میلی‌ثانیه دوباره اجرا می‌شود.

در نتیجه، Worker به‌صورت پیوسته شمارش را ادامه می‌دهد.

### **نکته مهم**

تابع `postMessage()` در Worker برای ارسال پیام به محیط ایجادکننده Worker استفاده می‌شود.

همچنین در Workerهای معمولی مرورگر می‌توانیم از `setTimeout()` و `setInterval()` استفاده کنیم.

## **6. ایجاد Web Worker Object**

پس از ساخت فایل Worker باید آن را از طریق فایل HTML یا JavaScript اصلی اجرا کنیم.

برای ایجاد Worker از Constructor زیر استفاده می‌شود:

Syntax:

```
const worker = new Worker("worker.js");
```

در این مثال:

- `Worker` سازنده ایجاد Worker است.
    
- `worker.js` مسیر فایل JavaScript مربوط به Worker است.
    
- `worker` شیئی است که از آن برای ارتباط و کنترل Worker استفاده می‌کنیم.
    

### **مثال**

```
const worker = new Worker("worker.js");
```

با اجرای این دستور، مرورگر تلاش می‌کند فایل `worker.js` را به‌عنوان Worker اجرا کند.

### **استفاده از متغیر برای Worker**

معمولاً Worker را در یک متغیر نگهداری می‌کنیم تا بتوانیم بعداً آن را کنترل کنیم.

```
let worker;

worker = new Worker("worker.js");
```

این روش به ما اجازه می‌دهد در بخش‌های مختلف برنامه به Worker دسترسی داشته باشیم.

## **7. ارسال پیام از Worker به Main Thread**

برای ارتباط بین Worker و Thread اصلی از سیستم پیام‌رسانی (Message Passing) استفاده می‌کنیم.

متد اصلی برای ارسال پیام:

```
postMessage()
```

در سمت Worker:

```
postMessage("Hello from Worker");
```

این دستور پیام را به محیط ایجادکننده Worker ارسال می‌کند.

### **دریافت پیام در Main Thread**

برای دریافت پیام از Worker می‌توانیم از رویداد `message` استفاده کنیم.

روش اول:

```
worker.onmessage = function(event) {
    console.log(event.data);
};
```

روش دوم:

```
worker.addEventListener("message", function(event) {
    console.log(event.data);
});
```

در هر دو روش، مقدار پیام از طریق `event.data` قابل دسترسی است.

### **مثال کامل**

فایل `worker.js`:

```
postMessage("Hello from Worker!");
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Worker Message</title>
</head>

<body>

    <p id="result"></p>

    <script>
        const worker = new Worker("worker.js");

        worker.onmessage = function(event) {
            document.getElementById("result").textContent = event.data;
        };
    </script>

</body>

</html>
```

خروجی:

```
Hello from Worker!
```

### **توضیح**

در فایل Worker:

```
postMessage("Hello from Worker!");
```

پیام ارسال می‌شود.

در فایل اصلی:

```
worker.onmessage = function(event) {
```

منتظر دریافت پیام می‌مانیم.

سپس:

```
event.data
```

مقدار پیام دریافتی را در اختیار ما قرار می‌دهد.

## **8. ارسال پیام از Main Thread به Worker**

ارتباط فقط از Worker به Main Thread نیست.

ما می‌توانیم از صفحه اصلی نیز برای Worker پیام ارسال کنیم.

برای این کار از متد `postMessage()` روی شیء Worker استفاده می‌کنیم.

Syntax:

```
worker.postMessage(message);
```

مثال:

```
const worker = new Worker("worker.js");

worker.postMessage("Start");
```

در سمت Worker باید پیام دریافتی را دریافت کنیم.

فایل `worker.js`:

```
onmessage = function(event) {
    console.log(event.data);
};
```

خروجی:

```
Start
```

### **مثال کاربردی: ارسال عدد برای محاسبه**

فایل `worker.js`:

```
onmessage = function(event) {
    const number = event.data;

    const result = number * number;

    postMessage(result);
};
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Worker Calculation</title>
</head>

<body>

    <button onclick="calculate()">
        Calculate
    </button>

    <p id="result"></p>

    <script>
        const worker = new Worker("worker.js");

        function calculate() {
            worker.postMessage(10);
        }

        worker.onmessage = function(event) {
            document.getElementById("result").textContent =
                event.data;
        };
    </script>

</body>

</html>
```

خروجی:

```
100
```

### **روند اجرای برنامه**

1. صفحه اصلی Worker را ایجاد می‌کند.
    
2. کاربر روی دکمه کلیک می‌کند.
    
3. عدد `10` به Worker ارسال می‌شود.
    
4. Worker عدد را دریافت می‌کند.
    
5. عدد به توان 2 می‌رسد.
    
6. نتیجه از Worker به صفحه اصلی ارسال می‌شود.
    
7. نتیجه در صفحه نمایش داده می‌شود.
    

## **9. متد postMessage()**

متد `postMessage()` برای ارسال پیام بین Thread اصلی و Worker استفاده می‌شود.

این متد در هر دو سمت قابل استفاده است.

|محل استفاده|کاربرد|
|---|---|
|`worker.postMessage()` در Main Thread|ارسال پیام به Worker|
|`postMessage()` در Worker|ارسال پیام به Main Thread|

### **ارسال انواع داده**

می‌توانیم علاوه بر String، داده‌های مختلفی را نیز ارسال کنیم.

مثال:

```
worker.postMessage({
    name: "Ali",
    age: 25,
    active: true
});
```

در Worker:

```
onmessage = function(event) {
    const user = event.data;

    console.log(user.name);

    console.log(user.age);
};
```

خروجی:

```
Ali
25
```

### **نکته: Structured Clone Algorithm**

داده‌های ارسال‌شده با `postMessage()` معمولاً با استفاده از الگوریتم Structured Clone کپی می‌شوند.

این الگوریتم امکان انتقال بسیاری از انواع داده JavaScript مانند موارد زیر را فراهم می‌کند:

- Object
    
- Array
    
- Date
    
- Map
    
- Set
    
- ArrayBuffer
    

اما همه انواع داده قابل ارسال نیستند.

برای مثال:

- Functionها قابل Clone شدن نیستند.
    
- بعضی اشیاء وابسته به محیط DOM قابل انتقال نیستند.
    

همچنین برای بعضی داده‌ها می‌توان از Transferable Objects استفاده کرد تا مالکیت داده به‌جای کپی کردن منتقل شود.

## **10. دریافت پیام با onmessage**

رویداد `message` زمانی اجرا می‌شود که پیام جدیدی دریافت شود.

می‌توانیم از Property زیر استفاده کنیم:

```
onmessage
```

در Worker:

```
onmessage = function(event) {
    console.log(event.data);
};
```

در Main Thread:

```
worker.onmessage = function(event) {
    console.log(event.data);
};
```

### **تفاوت دو روش**

|محل کدنویسی|نحوه دسترسی|
|---|---|
|داخل Worker|`onmessage`|
|داخل Main Thread|`worker.onmessage`|

### **استفاده از addEventListener()**

به‌جای `onmessage` می‌توانیم از `addEventListener()` نیز استفاده کنیم.

```
worker.addEventListener("message", function(event) {
    console.log(event.data);
});
```

مزیت `addEventListener()` این است که امکان ثبت چند Event Listener برای یک رویداد را فراهم می‌کند.

## **11. متوقف کردن Web Worker با terminate()**

وقتی یک Worker ایجاد می‌شود، تا زمانی که متوقف نشود یا اجرای آن به شکل دیگری پایان نیابد، می‌تواند به فعالیت خود ادامه دهد.

برای متوقف کردن آن از متد `terminate()` استفاده می‌کنیم.

Syntax:

```
worker.terminate();
```

مثال:

```
const worker = new Worker("worker.js");

worker.terminate();
```

با اجرای `terminate()`:

- اجرای Worker متوقف می‌شود.
    
- Worker دیگر پیام‌های جدید را پردازش نمی‌کند.
    
- منابع مربوط به آن آزاد می‌شوند.
    

**نکته مهم:** متد `terminate()` اجرای Worker را فوراً متوقف می‌کند؛ بنابراین ممکن است عملیات در حال اجرا فرصت تکمیل شدن نداشته باشد.

### **تفاوت terminate() با close()**

در Worker می‌توانیم از متد `close()` نیز استفاده کنیم.

```
close();
```

تفاوت آن‌ها:

|متد|محل استفاده|کاربرد|
|---|---|---|
|`terminate()`|Main Thread|متوقف کردن Worker از بیرون|
|`close()`|داخل Worker|متوقف کردن Worker از داخل|

مثال در Worker:

```
onmessage = function(event) {
    if (event.data === "stop") {
        close();
    }
};
```

مثال در Main Thread:

```
worker.postMessage("stop");
```

در این حالت Worker پس از دریافت پیام، خودش را متوقف می‌کند.

## **12. استفاده مجدد از Web Worker**

پس از متوقف کردن Worker با `terminate()`، شیء قبلی دیگر قابل استفاده برای اجرای مجدد نیست.

اما می‌توانیم یک Worker جدید از همان فایل ایجاد کنیم.

در مثال‌های ساده می‌توانیم متغیر Worker را `undefined` کنیم تا مشخص شود Worker فعالی نداریم.

```
worker.terminate();

worker = undefined;
```

سپس هنگام نیاز:

```
if (typeof worker === "undefined") {
    worker = new Worker("worker.js");
}
```

### **مثال کامل**

```
let worker;

function startWorker() {
    if (typeof worker === "undefined") {
        worker = new Worker("worker.js");
    }
}

function stopWorker() {
    if (worker) {
        worker.terminate();

        worker = undefined;
    }
}
```

**نکته:** `undefined` کردن متغیر باعث فعال شدن مجدد Worker قبلی نمی‌شود؛ فقط امکان ساخت یک Worker جدید را فراهم می‌کند.

## **13. مثال کامل Web Worker با دکمه Start و Stop**

در این مثال یک شمارنده در پس‌زمینه اجرا می‌کنیم.

### **ساختار پروژه**

```
project/
│
├── index.html
│
└── demo_workers.js
```

### **فایل demo_workers.js**

```
let count = 0;

function timedCount() {
    count++;

    postMessage(count);

    setTimeout(timedCount, 500);
}

timedCount();
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <title>Web Worker Example</title>
</head>

<body>

    <h2>Web Worker Counter</h2>

    <p>
        Count:
        <output id="result">0</output>
    </p>

    <button onclick="startWorker()">
        Start Worker
    </button>

    <button onclick="stopWorker()">
        Stop Worker
    </button>

    <script>
        let worker;

        function startWorker() {
            const result = document.getElementById("result");

            if (typeof Worker !== "undefined") {

                if (typeof worker === "undefined") {
                    worker = new Worker("demo_workers.js");
                }

                worker.onmessage = function(event) {
                    result.textContent = event.data;
                };

            } else {
                result.textContent =
                    "Web Workers are not supported!";
            }
        }

        function stopWorker() {
            if (worker) {
                worker.terminate();

                worker = undefined;
            }
        }
    </script>

</body>

</html>
```

### **بررسی عملکرد**

**1. تعریف متغیر Worker**

```
let worker;
```

این متغیر برای نگهداری Worker استفاده می‌شود.

**2. بررسی پشتیبانی**

```
if (typeof Worker !== "undefined") {
```

بررسی می‌کند که مرورگر از Web Workers پشتیبانی می‌کند یا خیر.

**3. ایجاد Worker**

```
if (typeof worker === "undefined") {
    worker = new Worker("demo_workers.js");
}
```

اگر Worker وجود نداشته باشد، یک نمونه جدید ساخته می‌شود.

**4. دریافت پیام**

```
worker.onmessage = function(event) {
    result.textContent = event.data;
};
```

هر بار که Worker عدد جدیدی ارسال کند، مقدار در صفحه نمایش داده می‌شود.

**5. متوقف کردن Worker**

```
worker.terminate();

worker = undefined;
```

Worker متوقف می‌شود و متغیر برای ایجاد نمونه جدید آماده خواهد بود.

## **14. محدودیت‌های Web Workers و DOM**

یکی از مهم‌ترین نکات درباره Web Workers این است که آن‌ها به DOM صفحه دسترسی مستقیم ندارند.

برای مثال، کد زیر در Worker قابل استفاده نیست:

```
document.getElementById("result");
```

زیرا Worker به `document` دسترسی ندارد.

همچنین Worker به اشیای زیر دسترسی مستقیم ندارد:

- `window`
    
- `document`
    
- `parent`
    

### **چرا Worker به DOM دسترسی ندارد؟**

هدف Web Worker اجرای مستقل کدها در پس‌زمینه است.

اگر Worker بتواند مستقیماً DOM را تغییر دهد، مدیریت هم‌زمان تغییرات رابط کاربری پیچیده می‌شود.

به همین دلیل عملیات DOM در Thread اصلی انجام می‌شوند.

### **روش صحیح ارتباط با DOM**

اگر Worker نتیجه‌ای تولید کند، باید آن را به Thread اصلی ارسال کنیم.

فایل Worker:

```
const result = 10 * 20;

postMessage(result);
```

فایل اصلی:

```
worker.onmessage = function(event) {
    document.getElementById("result").textContent =
        event.data;
};
```

در این روش:

- Worker محاسبات را انجام می‌دهد.
    
- نتیجه را ارسال می‌کند.
    
- Main Thread نتیجه را دریافت می‌کند.
    
- Main Thread رابط کاربری را تغییر می‌دهد.
    

### **نکته تکمیلی**

نداشتن دسترسی به `window` و `document` به معنی نداشتن تمام قابلیت‌های JavaScript نیست.

Worker محیط اجرای خودش را دارد و به بسیاری از APIهای مرورگر، مانند موارد زیر، دسترسی دارد:

- `setTimeout()`
    
- `setInterval()`
    
- `fetch()`
    
- `URL`
    
- `console`
    

دسترسی دقیق به APIها به نوع Worker و محیط مرورگر بستگی دارد.

## **15. مدیریت خطا در Web Workers**

ممکن است هنگام اجرای Worker خطاهایی رخ دهند.

برای مدیریت خطا می‌توانیم از رویداد `error` استفاده کنیم.

مثال:

```
worker.onerror = function(event) {
    console.log("Worker Error:", event.message);
};
```

روش دیگر:

```
worker.addEventListener("error", function(event) {
    console.log(event.message);
});
```

### **رویداد messageerror**

رویداد `messageerror` زمانی رخ می‌دهد که مرورگر نتواند یک پیام دریافتی را Deserialize کند.

مثال:

```
worker.addEventListener("messageerror", function(event) {
    console.log("Message Error:", event);
});
```

### **مثال کامل مدیریت خطا**

```
const worker = new Worker("worker.js");

worker.onmessage = function(event) {
    console.log("Result:", event.data);
};

worker.onerror = function(event) {
    console.error("Worker Error:", event.message);
};

worker.onmessageerror = function(event) {
    console.error("Message Error:", event);
};
```

## **16. ارتباط چندباره با Worker**

یک Worker می‌تواند چندین پیام دریافت کند و چندین پاسخ ارسال کند.

مثال:

فایل `worker.js`:

```
onmessage = function(event) {
    const number = event.data;

    const square = number * number;

    postMessage(square);
};
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Multiple Messages</title>
</head>

<body>

    <button onclick="sendNumber(2)">Send 2</button>

    <button onclick="sendNumber(5)">Send 5</button>

    <button onclick="sendNumber(10)">Send 10</button>

    <p id="result"></p>

    <script>
        const worker = new Worker("worker.js");

        function sendNumber(number) {
            worker.postMessage(number);
        }

        worker.onmessage = function(event) {
            document.getElementById("result").textContent =
                "Square: " + event.data;
        };
    </script>

</body>

</html>
```

خروجی‌ها:

|ورودی|خروجی|
|---|---|
|2|4|
|5|25|
|10|100|

## **17. استفاده از Worker با Promise**

برای مدیریت بهتر عملیات غیرهمگام می‌توانیم ارتباط با Worker را با Promise ترکیب کنیم.

مثال:

```
function calculateWithWorker(number) {
    return new Promise(function(resolve, reject) {
        const worker = new Worker("worker.js");

        worker.onmessage = function(event) {
            resolve(event.data);

            worker.terminate();
        };

        worker.onerror = function(error) {
            reject(error);

            worker.terminate();
        };

        worker.postMessage(number);
    });
}
```

استفاده:

```
calculateWithWorker(10)
    .then(function(result) {
        console.log("Result:", result);
    })
    .catch(function(error) {
        console.error(error);
    });
```

فایل `worker.js`:

```
onmessage = function(event) {
    const number = event.data;

    postMessage(number * number);
};
```

خروجی:

```
Result: 100
```

**نکته:** در این مثال برای هر عملیات یک Worker ساخته می‌شود و پس از دریافت پاسخ متوقف می‌شود. در برنامه‌های واقعی ممکن است بهتر باشد یک Worker را برای چند عملیات نگه داریم و دوباره از آن استفاده کنیم.

## **18. ارتباط Web Workers با SharedArrayBuffer**

به‌صورت معمول، ارتباط Worker و Main Thread با ارسال پیام انجام می‌شود.

اما در بعضی سناریوهای پیشرفته می‌توانند از حافظه مشترک (Shared Memory) نیز استفاده کنند.

یکی از ابزارهای این کار `SharedArrayBuffer` است.

مثال:

```
const buffer = new SharedArrayBuffer(4);

const sharedArray = new Int32Array(buffer);

worker.postMessage(buffer);
```

در Worker:

```
onmessage = function(event) {
    const buffer = event.data;

    const sharedArray = new Int32Array(buffer);

    Atomics.store(sharedArray, 0, 100);

    postMessage("Value updated");
};
```

در این مثال:

- `SharedArrayBuffer` یک حافظه مشترک ایجاد می‌کند.
    
- `Int32Array` امکان کار با داده‌های عددی را فراهم می‌کند.
    
- `Atomics.store()` مقدار را به شکل کنترل‌شده در حافظه مشترک می‌نویسد.
    

**نکته امنیتی و فنی:** استفاده از `SharedArrayBuffer` در مرورگرها معمولاً به شرایط امنیتی مانند Cross-Origin Isolation نیاز دارد. همچنین برای جلوگیری از Race Condition باید از عملیات مناسب `Atomics` استفاده شود.

## **19. Web Workers و ساختار فایل‌های پروژه**

برای ساخت Web Worker معمولاً فایل Worker را جدا از فایل HTML نگهداری می‌کنیم.

ساختار پیشنهادی:

```
my-project/
│
├── index.html
│
├── css/
│   └── style.css
│
└── js/
    ├── main.js
    └── worker.js
```

در فایل `index.html`:

```
<script src="js/main.js"></script>
```

در فایل `main.js`:

```
const worker = new Worker("js/worker.js");
```

در این حالت مسیر Worker نسبت به آدرس صفحه یا Base URL مربوطه تفسیر می‌شود.

### **نکته مهم درباره اجرای پروژه**

در بسیاری از مرورگرها، Web Worker باید از یک Origin معتبر بارگذاری شود.

بنابراین اجرای مستقیم فایل HTML با آدرس `file://` ممکن است با محدودیت مواجه شود.

بهتر است پروژه را با یک Local Development Server اجرا کنیم.

برای مثال:

- Live Server در Visual Studio Code
    
- سرور محلی Node.js
    
- سرور توسعه Python
    

همچنین Worker معمولی باید از مبدأ مجاز بارگذاری شود و محدودیت‌های Same-Origin و Content Security Policy می‌توانند بر اجرای آن تأثیر بگذارند.

## **20. اشتباهات رایج**

### **اشتباه 1: تلاش برای دسترسی مستقیم به DOM در Worker**

نادرست:

```
document.getElementById("result").textContent = "Hello";
```

درست:

```
postMessage("Hello");
```

و در Main Thread:

```
worker.onmessage = function(event) {
    document.getElementById("result").textContent =
        event.data;
};
```

### **اشتباه 2: استفاده از مسیر اشتباه فایل Worker**

نادرست:

```
const worker = new Worker("wrong-path.js");
```

درست:

```
const worker = new Worker("js/worker.js");
```

البته مسیر صحیح به ساختار واقعی پروژه بستگی دارد.

### **اشتباه 3: فراموش کردن دریافت پیام**

اگر Worker پیام ارسال کند اما Main Thread برای دریافت آن Listener نداشته باشد، نتیجه در رابط کاربری نمایش داده نمی‌شود.

نادرست:

```
const worker = new Worker("worker.js");
```

درست:

```
const worker = new Worker("worker.js");

worker.onmessage = function(event) {
    console.log(event.data);
};
```

### **اشتباه 4: استفاده از terminate() بدون بررسی وجود Worker**

نادرست:

```
worker.terminate();
```

اگر متغیر `worker` مقدار نداشته باشد، خطا رخ می‌دهد.

درست:

```
if (worker) {
    worker.terminate();

    worker = undefined;
}
```

### **اشتباه 5: تصور اینکه Worker به‌صورت خودکار DOM را تغییر می‌دهد**

Worker نمی‌تواند مستقیماً DOM را دست‌کاری کند.

برای تغییر صفحه باید نتیجه را به Main Thread ارسال کنیم.

### **اشتباه 6: اجرای عملیات بسیار ساده در Worker**

برای کارهای بسیار ساده، ایجاد Worker ممکن است پیچیدگی و هزینه بیشتری نسبت به اجرای مستقیم کد داشته باشد.

Web Worker بیشتر برای کارهای سنگین و پردازش‌هایی مناسب است که اجرای آن‌ها روی Main Thread باعث کند شدن صفحه می‌شود.

### **اشتباه 7: فراموش کردن مدیریت خطا**

نادرست:

```
const worker = new Worker("worker.js");
```

درست‌تر:

```
const worker = new Worker("worker.js");

worker.onerror = function(event) {
    console.error(event.message);
};
```

## **21. نکات تکمیلی و حرفه‌ای**

### **21.1. استفاده از Worker با Module**

در مرورگرهای جدید می‌توانیم Worker را به‌صورت Module ایجاد کنیم.

```
const worker = new Worker("worker.js", {
    type: "module"
});
```

در این حالت امکان استفاده از `import` و `export` در فایل Worker وجود دارد.

فایل `worker.js`:

```
import { square } from "./math.js";

onmessage = function(event) {
    postMessage(square(event.data));
};
```

فایل `math.js`:

```
export function square(number) {
    return number * number;
}
```

### **21.2. استفاده از چند Worker**

می‌توانیم چند Worker مستقل ایجاد کنیم.

```
const worker1 = new Worker("worker1.js");

const worker2 = new Worker("worker2.js");
```

این کار برای تقسیم وظایف پردازشی در بعضی برنامه‌ها مفید است.

البته ایجاد Workerهای زیاد می‌تواند باعث مصرف منابع بیشتر شود.

### **21.3. Worker نمی‌تواند مستقیماً HTML را تغییر دهد**

در Worker نمی‌توانیم از این دستور استفاده کنیم:

```
document.body.innerHTML = "Hello";
```

اما می‌توانیم نتیجه را ارسال کنیم:

```
postMessage("Hello");
```

سپس در Main Thread:

```
worker.onmessage = function(event) {
    document.body.textContent = event.data;
};
```

### **21.4. استفاده از importScripts()**

در Dedicated Workerهای کلاسیک می‌توانیم از `importScripts()` برای بارگذاری فایل‌های JavaScript دیگر استفاده کنیم.

مثال:

```
importScripts("helper.js");

const result = calculate(10);

postMessage(result);
```

در فایل `helper.js`:

```
function calculate(number) {
    return number * number;
}
```

**نکته:** `importScripts()` برای Workerهای کلاسیک است و در Module Workerها استفاده نمی‌شود؛ در Module Worker باید از `import` استفاده کنیم.

### **21.5. استفاده از navigator در Worker**

Worker به `navigator` نیز دسترسی دارد.

مثال:

```
console.log(navigator.hardwareConcurrency);
```

این Property تعداد Logical Processorهای در دسترس مرورگر را گزارش می‌کند.

می‌توان از این اطلاعات برای طراحی الگوریتم‌های پردازشی استفاده کرد؛ البته نباید تعداد Workerها را بدون در نظر گرفتن منابع واقعی دستگاه تعیین کرد.

## **22. مقایسه Web Worker با Main Thread**

|ویژگی|Main Thread|Web Worker|
|---|---|---|
|اجرای JavaScript|بله|بله|
|دسترسی مستقیم به DOM|بله|خیر|
|دسترسی به `window`|بله|خیر|
|دسترسی به `document`|بله|خیر|
|اجرای محاسبات سنگین|بله|بله|
|اجرای مستقل در پس‌زمینه|خیر|بله|
|ارسال پیام|بله|بله|
|دریافت پیام|بله|بله|
|متوقف کردن با `terminate()`|خیر|از Main Thread|
|استفاده از `postMessage()`|بله|بله|

## **23. مقایسه Web Workers با Web Storage**

در فصل قبل با Web Storage API آشنا شدیم.

این دو API اهداف کاملاً متفاوتی دارند.

|ویژگی|Web Storage|Web Workers|
|---|---|---|
|هدف اصلی|ذخیره اطلاعات|اجرای پردازش در پس‌زمینه|
|نوع قابلیت|Storage API|Concurrency API|
|کاربرد|نگهداری داده|اجرای محاسبات|
|ماندگاری اطلاعات|بسته به نوع Storage|برای ذخیره دائمی طراحی نشده|
|ارتباط با Main Thread|دسترسی مستقیم در همان Origin|از طریق پیام|
|دسترسی به DOM|فقط از طریق Main Thread|خیر|

مثال:

```
localStorage.setItem("theme", "dark");
```

این کد برای ذخیره اطلاعات است.

اما:

```
const worker = new Worker("worker.js");
```

این کد برای اجرای کد در یک Thread مستقل است.

## **24. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Web Worker|محیط اجرای مستقل JavaScript|
|Web Workers API|رابط برنامه‌نویسی Workerها|
|Main Thread|رشته اجرایی اصلی|
|Thread|رشته اجرایی|
|Background|پس‌زمینه|
|Background Processing|پردازش پس‌زمینه|
|Dedicated Worker|Worker اختصاصی|
|Shared Worker|Worker اشتراکی|
|Service Worker|Worker مخصوص مدیریت قابلیت‌های شبکه و پس‌زمینه|
|Worker Object|شیء Worker|
|`new Worker()`|ایجاد Worker جدید|
|`postMessage()`|ارسال پیام|
|`onmessage`|دریافت پیام|
|`event.data`|داده پیام دریافتی|
|`terminate()`|متوقف کردن Worker از بیرون|
|`close()`|متوقف کردن Worker از داخل|
|`setTimeout()`|اجرای تابع پس از تأخیر|
|DOM|مدل شیءگرای سند|
|Message Passing|ارتباط از طریق پیام|
|Structured Clone|الگوریتم کپی داده|
|Transferable Objects|اشیای قابل انتقال|
|Shared Memory|حافظه مشترک|
|SharedArrayBuffer|بافر حافظه مشترک|
|Atomics|عملیات اتمیک روی حافظه مشترک|
|Promise|شیء مدیریت عملیات غیرهمگام|
|Module Worker|Worker با پشتیبانی از JavaScript Modules|
|`importScripts()`|وارد کردن اسکریپت در Worker کلاسیک|
|Concurrency|هم‌زمانی در اجرای وظایف|
|Race Condition|وضعیت رقابت در دسترسی هم‌زمان|
|CPU Intensive|پردازش سنگین از نظر پردازنده|
|Responsive UI|رابط کاربری پاسخ‌گو|

## **25. تمرین‌ها**

### **تمرین 1: ایجاد یک Worker ساده**

یک فایل به نام `worker.js` ایجاد کنید که پیام زیر را برای صفحه اصلی ارسال کند:

```
Hello from Web Worker!
```

**پاسخ:**

فایل `worker.js`:

```
postMessage("Hello from Web Worker!");
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<body>

    <p id="result"></p>

    <script>
        const worker = new Worker("worker.js");

        worker.onmessage = function(event) {
            document.getElementById("result").textContent =
                event.data;
        };
    </script>

</body>
</html>
```

### **تمرین 2: محاسبه مربع عدد**

یک Worker ایجاد کنید که یک عدد دریافت کند و مربع آن را محاسبه کند.

**پاسخ:**

فایل `worker.js`:

```
onmessage = function(event) {
    const number = event.data;

    postMessage(number * number);
};
```

فایل اصلی:

```
const worker = new Worker("worker.js");

worker.postMessage(8);

worker.onmessage = function(event) {
    console.log(event.data);
};
```

خروجی:

```
64
```

### **تمرین 3: ساخت شمارنده**

یک Worker بسازید که هر 1 ثانیه یک عدد به شمارنده اضافه کند و مقدار جدید را ارسال کند.

**پاسخ:**

فایل `worker.js`:

```
let count = 0;

function countNumbers() {
    count++;

    postMessage(count);

    setTimeout(countNumbers, 1000);
}

countNumbers();
```

فایل اصلی:

```
const worker = new Worker("worker.js");

worker.onmessage = function(event) {
    console.log(event.data);
};
```

### **تمرین 4: ساخت دکمه توقف Worker**

یک برنامه بسازید که با کلیک روی یک دکمه Worker متوقف شود.

**پاسخ:**

```
<!DOCTYPE html>
<html lang="en">
<body>

    <button onclick="startWorker()">Start</button>

    <button onclick="stopWorker()">Stop</button>

    <p id="result">0</p>

    <script>
        let worker;

        function startWorker() {
            if (!worker) {
                worker = new Worker("worker.js");

                worker.onmessage = function(event) {
                    document.getElementById("result").textContent =
                        event.data;
                };
            }
        }

        function stopWorker() {
            if (worker) {
                worker.terminate();

                worker = undefined;
            }
        }
    </script>

</body>
</html>
```

### **تمرین 5: ارسال Object به Worker**

یک Object شامل نام و سن کاربر به Worker ارسال کنید و Worker نام کاربر را برگرداند.

**پاسخ:**

فایل `worker.js`:

```
onmessage = function(event) {
    const user = event.data;

    postMessage("Hello " + user.name);
};
```

فایل اصلی:

```
const worker = new Worker("worker.js");

worker.postMessage({
    name: "Ali",
    age: 25
});

worker.onmessage = function(event) {
    console.log(event.data);
};
```

خروجی:

```
Hello Ali
```

## **26. Mini Project: ساخت سیستم محاسباتی با Web Worker**

در این پروژه یک سیستم محاسباتی ایجاد می‌کنیم که عملیات جمع اعداد را در پس‌زمینه انجام می‌دهد.

### **امکانات پروژه**

- دریافت عدد از کاربر
    
- ارسال عدد به Worker
    
- محاسبه مجموع اعداد از 1 تا عدد واردشده
    
- نمایش نتیجه
    
- نمایش وضعیت پردازش
    
- امکان توقف Worker
    
- مدیریت خطاهای احتمالی
    

### **ساختار پروژه**

```
worker-project/
│
├── index.html
│
└── worker.js
```

### **فایل worker.js**

```
onmessage = function(event) {
    const number = Number(event.data);

    if (!Number.isSafeInteger(number) || number < 0) {
        postMessage({
            success: false,
            message: "Please enter a valid non-negative integer."
        });

        return;
    }

    let sum = 0;

    for (let i = 1; i <= number; i++) {
        sum += i;
    }

    postMessage({
        success: true,
        result: sum
    });
};
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Web Worker Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 50px auto;
            padding: 20px;
        }

        input {
            padding: 10px;
            width: 70%;
        }

        button {
            padding: 10px;
            margin-top: 10px;
            cursor: pointer;
        }

        #result {
            margin-top: 20px;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <h1>Web Worker Calculator</h1>

    <p>
        Calculate the sum of numbers from 1 to N.
    </p>

    <input
        type="number"
        id="numberInput"
        placeholder="Enter a number"
    >

    <button onclick="calculate()">
        Calculate
    </button>

    <button onclick="stopCalculation()">
        Stop
    </button>

    <p id="status">Ready</p>

    <p id="result"></p>

    <script>
        let worker;

        function calculate() {
            const input = document.getElementById("numberInput");

            const status = document.getElementById("status");

            const result = document.getElementById("result");

            const number = Number(input.value);

            if (
                input.value.trim() === "" ||
                !Number.isSafeInteger(number) ||
                number < 0
            ) {
                status.textContent = "Please enter a valid number.";

                return;
            }

            if (worker) {
                worker.terminate();
            }

            worker = new Worker("worker.js");

            status.textContent = "Calculating...";

            result.textContent = "";

            worker.onmessage = function(event) {
                if (event.data.success) {
                    result.textContent =
                        "Result: " + event.data.result;

                    status.textContent = "Calculation completed.";
                } else {
                    status.textContent = event.data.message;
                }

                worker.terminate();

                worker = undefined;
            };

            worker.onerror = function(event) {
                status.textContent = "Worker error: " + event.message;

                worker.terminate();

                worker = undefined;
            };

            worker.postMessage(number);
        }

        function stopCalculation() {
            if (worker) {
                worker.terminate();

                worker = undefined;

                document.getElementById("status").textContent =
                    "Calculation stopped.";
            }
        }
    </script>

</body>

</html>
```

### **بررسی بخش‌های پروژه**

**1. دریافت عدد از کاربر**

```
const number = Number(input.value);
```

مقدار ورودی دریافت و به عدد تبدیل می‌شود.

**2. اعتبارسنجی ورودی**

```
if (
    input.value.trim() === "" ||
    !Number.isSafeInteger(number) ||
    number < 0
) {
    return;
}
```

بررسی می‌شود که ورودی خالی نباشد و یک عدد صحیح معتبر و غیرمنفی باشد.

**3. ایجاد Worker**

```
worker = new Worker("worker.js");
```

فایل Worker اجرا می‌شود.

**4. ارسال عدد**

```
worker.postMessage(number);
```

عدد به Worker ارسال می‌شود.

**5. انجام محاسبات**

```
for (let i = 1; i <= number; i++) {
    sum += i;
}
```

مجموع اعداد از 1 تا عدد ورودی محاسبه می‌شود.

**6. ارسال نتیجه**

```
postMessage({
    success: true,
    result: sum
});
```

نتیجه به Main Thread ارسال می‌شود.

**7. دریافت نتیجه**

```
worker.onmessage = function(event) {
```

صفحه اصلی پیام را دریافت می‌کند و نتیجه را نمایش می‌دهد.

**8. توقف Worker**

```
worker.terminate();

worker = undefined;
```

اجرای Worker متوقف می‌شود.

**نکته فنی:** در این پروژه از حلقه برای نمایش مفهوم پردازش در Worker استفاده شده است. برای محاسبه مجموع اعداد در یک برنامه واقعی می‌توان از فرمول ریاضی استفاده کرد؛ همچنین باید توجه داشت که توقف Worker در این مثال با `terminate()` فوری است.

## **27. سؤالات ارزیابی**

1. Web Workers API چیست؟
    
2. چرا از Web Worker استفاده می‌کنیم؟
    
3. Main Thread چه وظایفی دارد؟
    
4. Dedicated Worker چیست؟
    
5. Shared Worker چه تفاوتی با Dedicated Worker دارد؟
    
6. Service Worker چه کاربردی دارد؟
    
7. چگونه پشتیبانی مرورگر از Web Worker را بررسی می‌کنیم؟
    
8. برای ایجاد Worker از چه Constructorی استفاده می‌شود؟
    
9. متد `postMessage()` چه کاربردی دارد؟
    
10. چگونه در Main Thread پیام Worker را دریافت می‌کنیم؟
    
11. `event.data` چه اطلاعاتی دارد؟
    
12. آیا Worker می‌تواند مستقیماً DOM را تغییر دهد؟
    
13. چرا Worker به `window` و `document` دسترسی ندارد؟
    
14. متد `terminate()` چه کاری انجام می‌دهد؟
    
15. تفاوت `terminate()` و `close()` چیست؟
    
16. آیا پس از `terminate()` می‌توان همان Worker را دوباره فعال کرد؟
    
17. رویداد `error` چه کاربردی دارد؟
    
18. تفاوت Worker کلاسیک و Module Worker چیست؟
    
19. `importScripts()` چه کاربردی دارد؟
    
20. Web Worker چه تفاوتی با Web Storage دارد؟
    

## **28. جمع‌بندی فصل**

در این فصل با Web Workers API و نحوه اجرای JavaScript در پس‌زمینه آشنا شدیم.

نکات کلیدی:

- Web Worker برای اجرای کدهای JavaScript خارج از Main Thread استفاده می‌شود.
    
- هدف اصلی آن جلوگیری از مسدود شدن رابط کاربری است.
    
- Dedicated Worker رایج‌ترین نوع Worker است.
    
- Shared Worker می‌تواند بین چند Context استفاده شود.
    
- Service Worker برای قابلیت‌هایی مانند Cache و Offline کاربرد دارد.
    
- برای ایجاد Worker از `new Worker()` استفاده می‌کنیم.
    
- برای ارسال پیام از `postMessage()` استفاده می‌شود.
    
- برای دریافت پیام از رویداد `message` استفاده می‌کنیم.
    
- اطلاعات پیام از طریق `event.data` قابل دسترسی هستند.
    
- Worker نمی‌تواند مستقیماً به `window`، `document` و DOM دسترسی داشته باشد.
    
- برای توقف Worker از `terminate()` استفاده می‌کنیم.
    
- برای متوقف کردن Worker از داخل خودش می‌توانیم از `close()` استفاده کنیم.
    
- برای مدیریت خطا از رویدادهای `error` و `messageerror` استفاده می‌کنیم.
    
- برای Workerهای Module از `type: "module"` استفاده می‌شود.
    
- Web Worker برای پردازش‌های سنگین مناسب است، نه عملیات بسیار ساده.
    
- برای اجرای Worker معمولاً باید پروژه را از طریق یک سرور محلی یا Origin معتبر اجرا کنیم.
    

---