# **فصل 7: HTML Server-Sent Events (SSE)**

## **1. مقدمه**

در برنامه‌های تحت وب، گاهی لازم است سرور بتواند اطلاعات جدید را بدون نیاز به درخواست مکرر کاربر به مرورگر ارسال کند.

برای مثال:

- نمایش قیمت لحظه‌ای سهام
    
- نمایش وضعیت سفارش
    
- دریافت اعلان‌های جدید
    
- نمایش اخبار و به‌روزرسانی‌های زنده
    
- نمایش وضعیت پردازش یک فایل
    
- نمایش اطلاعات زنده یک داشبورد
    

یکی از روش‌های انجام این کار **Server-Sent Events (SSE)** است.

SSE یک فناوری تحت وب است که به سرور اجازه می‌دهد اطلاعات را از طریق یک اتصال HTTP باز، به‌صورت پیوسته برای مرورگر ارسال کند.

در این روش، مرورگر ابتدا به سرور متصل می‌شود و سپس سرور می‌تواند هر زمان که اطلاعات جدیدی داشته باشد، آن‌ها را برای مرورگر ارسال کند.

### **مزایای SSE**

- دریافت اطلاعات از سرور بدون درخواست مکرر کاربر
    
- پشتیبانی از ارتباط یک‌طرفه
    
- استفاده از HTTP معمولی
    
- اتصال طولانی‌مدت بین مرورگر و سرور
    
- تلاش خودکار مرورگر برای اتصال مجدد پس از قطع ارتباط
    
- سادگی پیاده‌سازی برای ارسال اطلاعات زنده از سرور به مرورگر
    

### **مثال‌هایی از کاربرد SSE**

|کاربرد|توضیح|
|---|---|
|Live News|نمایش اخبار جدید|
|Stock Prices|نمایش قیمت لحظه‌ای سهام|
|Notifications|دریافت اعلان‌ها|
|Progress Updates|نمایش پیشرفت عملیات|
|Dashboard|به‌روزرسانی اطلاعات داشبورد|
|Order Tracking|نمایش وضعیت سفارش|

## **2. Server-Sent Events چیست؟**

**Server-Sent Events** یا به اختصار **SSE** روشی برای ارسال اطلاعات از سرور به مرورگر از طریق یک اتصال HTTP است.

در SSE، مرورگر با استفاده از JavaScript یک اتصال به سرور ایجاد می‌کند. سرور نیز می‌تواند در طول باز بودن اتصال، چندین پیام برای مرورگر ارسال کند.

ساختار ارتباط SSE

```
          Browser
             |
             | HTTP Request
             | EventSource
             |
             v
           Server
             |
             | Event Stream
             | Message 1
             | Message 2
             | Message 3
             |
             v
          Browser
             |
             | Update UI
             |
             v
        Web Page
```

### **ویژگی‌های اصلی SSE**

- ارتباط یک‌طرفه (One-Way Communication) است.
    
- اطلاعات از سرور به مرورگر ارسال می‌شوند.
    
- مرورگر برای دریافت اطلاعات جدید نیازی به ارسال درخواست جداگانه ندارد.
    
- اتصال HTTP تا زمان بسته شدن یا قطع ارتباط باز می‌ماند.
    
- مرورگر می‌تواند پس از قطع ارتباط، به‌صورت خودکار تلاش کند دوباره متصل شود.
    

**نکته:** در SSE، مرورگر نمی‌تواند از طریق همان کانال EventSource پیام دلخواه خود را برای سرور ارسال کند. برای ارسال اطلاعات از مرورگر به سرور باید از روش‌هایی مانند `fetch()` یا درخواست HTTP استفاده کنیم.

## **3. تفاوت SSE با WebSocket**

در فصل‌های قبلی با Web Workers آشنا شدیم. SSE نیز یکی از فناوری‌های ارتباطی وب است، اما کاربرد آن با Web Workers متفاوت است.

همچنین SSE و WebSocket هر دو برای ارتباط زنده بین مرورگر و سرور استفاده می‌شوند، اما تفاوت مهمی دارند.

|ویژگی|Server-Sent Events|WebSocket|
|---|---|---|
|جهت ارتباط|یک‌طرفه|دوطرفه|
|ارسال از سرور به مرورگر|بله|بله|
|ارسال از مرورگر به سرور|از طریق درخواست HTTP جداگانه|از طریق همان اتصال|
|پروتکل|HTTP|WebSocket|
|نوع داده|متن|متن و داده باینری|
|اتصال|HTTP باز|اتصال WebSocket|
|اتصال مجدد خودکار|پشتیبانی داخلی در EventSource|نیازمند پیاده‌سازی|
|کاربرد مناسب|اعلان‌ها و به‌روزرسانی‌های سرور|چت و ارتباط دوطرفه زنده|

### **چه زمانی از SSE استفاده کنیم؟**

وقتی فقط نیاز داریم سرور اطلاعات جدید را برای مرورگر ارسال کند.

مثال:

- قیمت لحظه‌ای محصولات
    
- اعلان‌های سیستم
    
- اخبار زنده
    
- وضعیت پردازش
    

### **چه زمانی از WebSocket استفاده کنیم؟**

وقتی مرورگر و سرور باید هر دو بتوانند از طریق یک اتصال دائماً پیام ارسال کنند.

مثال:

- برنامه چت زنده
    
- بازی چندنفره آنلاین
    
- ویرایش هم‌زمان اسناد
    
- ارتباطات تعاملی دوطرفه
    

## **4. بررسی پشتیبانی مرورگر از SSE**

برای استفاده از Server-Sent Events باید بررسی کنیم که مرورگر از `EventSource` پشتیبانی می‌کند یا خیر.

Syntax:

```
typeof EventSource !== "undefined"
```

اگر نتیجه `true` باشد، مرورگر API مربوط به SSE را در اختیار دارد.

### **مثال**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>SSE Support</title>
</head>

<body>

    <p id="result"></p>

    <script>
        const result = document.getElementById("result");

        if (typeof EventSource !== "undefined") {
            result.textContent = "SSE is supported!";
        } else {
            result.textContent = "SSE is not supported!";
        }
    </script>

</body>

</html>
```

**نکته:** وجود `EventSource` به معنی تضمین برقراری اتصال موفق با سرور نیست. آدرس سرور، وضعیت شبکه، مجوزهای دسترسی و تنظیمات CORS نیز می‌توانند بر اتصال تأثیر بگذارند.

## **5. دریافت اطلاعات با EventSource**

برای دریافت پیام‌های SSE در JavaScript از شیء `EventSource` استفاده می‌کنیم.

این شیء یک اتصال به آدرس مشخص‌شده در سرور ایجاد می‌کند و منتظر دریافت پیام‌ها می‌ماند.

### **Syntax**

```
const source = new EventSource("events.php");
```

در این مثال:

- `EventSource` سازنده ایجاد اتصال SSE است.
    
- `events.php` آدرس فایل سمت سرور است.
    
- `source` شیئی است که برای مدیریت اتصال و دریافت رویدادها استفاده می‌شود.
    

### **مثال ساده**

```
const source = new EventSource("events.php");

source.onmessage = function(event) {
    console.log(event.data);
};
```

در این مثال:

- اتصال به `events.php` ایجاد می‌شود.
    
- مرورگر منتظر پیام‌های سرور می‌ماند.
    
- با دریافت هر پیام، رویداد `message` اجرا می‌شود.
    
- مقدار پیام از طریق `event.data` قابل دسترسی است.
    

### **مثال کامل با HTML**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>Server-Sent Events</title>
</head>

<body>

    <h1>Live Server Updates</h1>

    <div id="result"></div>

    <script>
        if (typeof EventSource !== "undefined") {
            const source = new EventSource("events.php");

            source.onmessage = function(event) {
                const result = document.getElementById("result");

                const paragraph = document.createElement("p");

                paragraph.textContent = event.data;

                result.appendChild(paragraph);
            };
        } else {
            document.getElementById("result").textContent =
                "SSE is not supported!";
        }
    </script>

</body>

</html>
```

**نکته:** فایل `events.php` باید روی یک سرور دارای PHP اجرا شود. صرفاً ساختن فایل HTML برای دریافت SSE کافی نیست؛ سرور نیز باید داده‌ها را با قالب صحیح ارسال کند.

## **6. ساختار پیام‌های Server-Sent Events**

سرور برای ارسال پیام SSE باید از یک قالب متنی مشخص استفاده کند.

هر پیام معمولاً شامل یک یا چند خط است و با یک خط خالی به پایان می‌رسد.

### **ساختار ساده**

```
data: Hello from Server
```

در این ساختار:

- `data:` مشخص می‌کند که خط شامل داده پیام است.
    
- `Hello from Server` محتوای پیام است.
    
- خط خالی پایان پیام را مشخص می‌کند.
    

### **ارسال چند پیام**

```
data: First Message

data: Second Message

data: Third Message
```

هر پیام پس از دریافت، یک رویداد جداگانه ایجاد می‌کند.

### **پیام چندخطی**

می‌توانیم یک پیام را در چند خط `data:` ارسال کنیم.

```
data: Hello
data: from
data: Server
```

در مرورگر، مقدار `event.data` به شکل زیر خواهد بود:

```
Hello
from
Server
```

یعنی خطوط داده با کاراکتر Newline به یکدیگر متصل می‌شوند.

### **قالب کلی پیام SSE**

```
field: value
field: value
```

فیلدهای استاندارد مهم عبارت‌اند از:

|فیلد|کاربرد|
|---|---|
|`data`|محتوای پیام|
|`event`|تعیین نام رویداد|
|`id`|تعیین شناسه پیام|
|`retry`|تعیین زمان تلاش مجدد برای اتصال|

**نکته:** خطوطی که با `:` شروع می‌شوند، Comment محسوب می‌شوند و برای ارسال پیام به JavaScript استفاده نمی‌شوند. این خطوط می‌توانند برای حفظ فعال بودن اتصال در بعضی شرایط شبکه به کار بروند.

مثال:

```
: keep-alive
```

## **7. کدنویسی سمت سرور برای SSE**

برای کار کردن SSE، سرور باید اطلاعات را با فرمت مشخصی برای مرورگر ارسال کند.

یکی از Headerهای ضروری این است:

```
Content-Type: text/event-stream
```

این Header به مرورگر اعلام می‌کند که پاسخ سرور یک جریان رویداد (Event Stream) است.

### **7.1. مثال با PHP**

یک فایل به نام `events.php` ایجاد می‌کنیم.

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");

$time = date("r");

echo "data: Server time is: {$time}\n\n";

if (ob_get_level() > 0) {
    ob_flush();
}

flush();

?>
```

### **توضیح کد**

**1. تعیین نوع محتوا**

```
header("Content-Type: text/event-stream");
```

مشخص می‌کند که پاسخ سرور از نوع SSE است.

**2. جلوگیری از Cache**

```
header("Cache-Control: no-cache");
```

از Cache شدن پاسخ جلوگیری می‌کند.

**3. تولید اطلاعات**

```
$time = date("r");
```

زمان فعلی سرور دریافت می‌شود.

**4. ارسال پیام**

```
echo "data: Server time is: {$time}\n\n";
```

اطلاعات با قالب SSE ارسال می‌شوند.

**5. ارسال خروجی با flush()**

```
flush();
```

به PHP و لایه‌های پایین‌تر اعلام می‌کند که خروجی آماده ارسال است.

در محیط‌های واقعی ممکن است Bufferهای PHP، وب‌سرور یا Proxyها همچنان خروجی را نگه دارند؛ بنابراین برای دریافت فوری پیام‌ها باید تنظیمات Buffering نیز بررسی شوند.

### **7.2. ارسال پیوسته اطلاعات با PHP**

مثال قبلی یک پیام ارسال می‌کند و سپس اجرای اسکریپت پایان می‌یابد.

برای ارسال مداوم پیام‌ها می‌توانیم از حلقه استفاده کنیم.

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");
header("X-Accel-Buffering: no");

while (true) {

    $time = date("H:i:s");

    echo "data: Server time: {$time}\n\n";

    if (ob_get_level() > 0) {
        ob_flush();
    }

    flush();

    if (connection_aborted()) {
        break;
    }

    sleep(1);
}

?>
```

در این مثال:

- سرور هر 1 ثانیه زمان فعلی را ارسال می‌کند.
    
- `sleep(1)` اجرای PHP را به مدت 1 ثانیه متوقف می‌کند.
    
- `connection_aborted()` قطع شدن اتصال را بررسی می‌کند.
    
- در صورت قطع ارتباط، حلقه پایان می‌یابد.
    

**نکته مهم:** این نمونه برای آموزش مناسب است. در سرورهای پرترافیک، نگه داشتن یک اجرای PHP و اتصال طولانی برای هر کاربر می‌تواند منابع زیادی مصرف کند. همچنین باید محدودیت زمان اجرا، مدیریت اتصال‌ها و تنظیمات وب‌سرور را در نظر گرفت.

### **7.3. مثال با ASP**

در صفحه W3Schools نمونه‌ای با ASP کلاسیک نیز ارائه شده است.

```
<%
Response.ContentType = "text/event-stream"
Response.Expires = -1

Response.Write("data: Server time: " & now() & vbLf & vbLf)

Response.Flush()
%>
```

توضیحات:

- `Response.ContentType` نوع محتوای پاسخ را تعیین می‌کند.
    
- `Response.Expires` برای کنترل Cache استفاده می‌شود.
    
- `Response.Write()` پیام SSE را تولید می‌کند.
    
- `Response.Flush()` خروجی را به سمت مرورگر ارسال می‌کند.
    

## **8. رویدادهای EventSource**

شیء `EventSource` چند رویداد مهم برای مدیریت اتصال و دریافت اطلاعات دارد.

|رویداد|توضیح|
|---|---|
|`open`|زمانی اجرا می‌شود که اتصال برقرار شود|
|`message`|زمانی اجرا می‌شود که پیام دریافت شود|
|`error`|زمانی اجرا می‌شود که خطایی در اتصال یا دریافت اطلاعات رخ دهد|

### **8.1. رویداد onopen**

این رویداد زمانی اجرا می‌شود که اتصال SSE برقرار شود.

```
const source = new EventSource("events.php");

source.onopen = function(event) {
    console.log("Connection opened!");
};
```

کاربردها:

- نمایش وضعیت اتصال
    
- فعال کردن بخش‌هایی از رابط کاربری
    
- ثبت زمان برقراری اتصال
    

### **8.2. رویداد onmessage**

این رویداد زمانی اجرا می‌شود که یک پیام عمومی از سرور دریافت شود.

```
source.onmessage = function(event) {
    console.log("Message:", event.data);
};
```

مقدار پیام از طریق `event.data` دریافت می‌شود.

### **8.3. رویداد onerror**

این رویداد برای مدیریت خطاهای اتصال استفاده می‌شود.

```
source.onerror = function(event) {
    console.log("SSE connection error!");
};
```

ممکن است خطا به دلایل زیر رخ دهد:

- قطع شدن اینترنت
    
- در دسترس نبودن سرور
    
- نامعتبر بودن آدرس
    
- خطای شبکه
    
- بسته شدن اتصال توسط سرور
    

**نکته مهم:** اجرای `onerror` لزوماً به معنی پایان دائمی اتصال نیست. مرورگر معمولاً تلاش می‌کند اتصال را دوباره برقرار کند.

### **مثال کامل رویدادها**

```
const source = new EventSource("events.php");

source.onopen = function() {
    console.log("Connected to server.");
};

source.onmessage = function(event) {
    console.log("Received:", event.data);
};

source.onerror = function() {
    console.log("Connection error or reconnecting...");
};
```

## **9. مدیریت اتصال با EventSource**

شیء `EventSource` علاوه بر دریافت پیام‌ها، امکاناتی برای بررسی و مدیریت وضعیت اتصال دارد.

### **9.1. ویژگی readyState**

ویژگی `readyState` وضعیت فعلی اتصال را مشخص می‌کند.

این ویژگی 3 مقدار اصلی دارد:

|مقدار|ثابت|توضیح|
|---|---|---|
|`0`|`CONNECTING`|اتصال برقرار نیست یا مرورگر در حال تلاش مجدد است|
|`1`|`OPEN`|اتصال برقرار است|
|`2`|`CLOSED`|اتصال بسته شده است و دیگر تلاش خودکار انجام نمی‌شود|

مثال:

```
const source = new EventSource("events.php");

console.log(source.readyState);
```

برای بررسی وضعیت:

```
if (source.readyState === EventSource.OPEN) {
    console.log("Connection is open.");
}
```

یا:

```
if (source.readyState === EventSource.CONNECTING) {
    console.log("Connecting...");
}
```

### **9.2. بستن اتصال با close()**

برای بستن اتصال SSE از متد `close()` استفاده می‌کنیم.

Syntax:

```
source.close();
```

مثال:

```
const source = new EventSource("events.php");

document.getElementById("stop").addEventListener("click", function() {
    source.close();
});
```

پس از اجرای `close()`:

- اتصال EventSource بسته می‌شود.
    
- مرورگر دیگر برای همان شیء تلاش خودکار برای اتصال مجدد انجام نمی‌دهد.
    
- مقدار `readyState` به `CLOSED` تغییر می‌کند.
    

### **9.3. بررسی وضعیت اتصال پس از بستن**

```
source.close();

console.log(source.readyState === EventSource.CLOSED);
```

خروجی:

```
true
```

**نکته:** برای اتصال مجدد باید یک نمونه جدید از `EventSource` ایجاد کنیم.

## **10. رویدادهای سفارشی (Custom Events)**

در SSE می‌توانیم علاوه بر پیام‌های عمومی، رویدادهایی با نام دلخواه تعریف کنیم.

برای این کار از فیلد `event:` در سمت سرور استفاده می‌کنیم.

### **ارسال رویداد سفارشی از سرور**

```
event: notification
data: You have a new message!
```

در این مثال:

- `event:` نام رویداد را مشخص می‌کند.
    
- `notification` نام رویداد سفارشی است.
    
- `data:` محتوای پیام را مشخص می‌کند.
    

### **دریافت رویداد سفارشی در JavaScript**

برای دریافت رویدادهای سفارشی از `addEventListener()` استفاده می‌کنیم.

```
const source = new EventSource("events.php");

source.addEventListener("notification", function(event) {
    console.log(event.data);
});
```

خروجی:

```
You have a new message!
```

### **مثال با چند رویداد سفارشی**

سمت سرور:

```
event: notification
data: New notification received

event: price
data: 150

event: status
data: Order completed
```

سمت مرورگر:

```
const source = new EventSource("events.php");

source.addEventListener("notification", function(event) {
    console.log("Notification:", event.data);
});

source.addEventListener("price", function(event) {
    console.log("Price:", event.data);
});

source.addEventListener("status", function(event) {
    console.log("Status:", event.data);
});
```

**نکته:** رویدادهای دارای نام سفارشی با `addEventListener()` دریافت می‌شوند. رویداد `onmessage` برای پیام‌های عمومی است که فیلد `event:` ندارند.

## **11. شناسه پیام با فیلد id**

در SSE می‌توانیم برای هر پیام یک شناسه مشخص کنیم.

برای این کار از فیلد `id:` استفاده می‌شود.

مثال:

```
id: 101
data: First message

id: 102
data: Second message

id: 103
data: Third message
```

در این مثال هر پیام شناسه مخصوص خود را دارد.

### **دسترسی به شناسه پیام در JavaScript**

شناسه پیام از طریق ویژگی `lastEventId` در شیء Event قابل دسترسی است.

```
const source = new EventSource("events.php");

source.onmessage = function(event) {
    console.log("Message:", event.data);

    console.log("ID:", event.lastEventId);
};
```

### **کاربرد شناسه پیام**

فرض کنید اتصال اینترنت کاربر قطع شود و مرورگر دوباره به سرور متصل شود.

مرورگر می‌تواند شناسه آخرین رویداد دریافت‌شده را در Header زیر برای سرور ارسال کند:

```
Last-Event-ID: 103
```

سرور می‌تواند با استفاده از این شناسه تشخیص دهد آخرین پیام دریافت‌شده توسط مرورگر کدام بوده است.

در نتیجه می‌تواند پیام‌های بعدی را ارسال کند.

**نکته مهم:** ارسال `id` به‌تنهایی تضمین نمی‌کند که پیام‌های ازدست‌رفته بازیابی شوند. این قابلیت به منطق سمت سرور وابسته است. سرور باید شناسه آخرین پیام را بررسی کند و در صورت نیاز پیام‌های بعدی را دوباره ارسال کند.

## **12. تنظیم زمان اتصال مجدد با retry**

یکی از قابلیت‌های مهم SSE، تلاش خودکار مرورگر برای اتصال مجدد است.

اگر اتصال قطع شود، مرورگر معمولاً پس از یک مدت مشخص تلاش می‌کند دوباره به سرور متصل شود.

سرور می‌تواند زمان انتظار برای اتصال مجدد را با فیلد `retry:` مشخص کند.

مثال:

```
retry: 5000
data: Server is running
```

در این مثال:

```
5000
```

یعنی مرورگر باید حدود 5000 میلی‌ثانیه، معادل 5 ثانیه، برای تلاش مجدد صبر کند.

### **مثال سمت سرور**

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");

echo "retry: 5000\n";

echo "data: Connection established\n\n";

flush();

?>
```

### **نکات retry**

- مقدار `retry` بر حسب میلی‌ثانیه است.
    
- مقدار باید یک عدد صحیح باشد.
    
- مرورگر از این مقدار برای زمان انتظار اتصال مجدد استفاده می‌کند.
    
- اگر سرور مقدار جدیدی ارسال کند، زمان انتظار می‌تواند تغییر کند.
    

**نکته:** اگر سرور اتصال را با روشی پایان دهد که مرورگر آن را بسته شدن دائمی اتصال تشخیص دهد، یا کد JavaScript متد `close()` را اجرا کند، تلاش خودکار برای اتصال مجدد انجام نمی‌شود.

## **13. ارسال اطلاعات JSON با SSE**

در برنامه‌های واقعی معمولاً لازم است اطلاعات ساختاریافته‌ای مانند Object و Array را از سرور دریافت کنیم.

یکی از روش‌های رایج، ارسال اطلاعات با فرمت JSON است.

### **سمت سرور با PHP**

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");

$user = [
    "name" => "Ali",
    "age" => 25,
    "status" => "online"
];

$json = json_encode($user);

echo "data: {$json}\n\n";

flush();

?>
```

### **سمت مرورگر**

```
const source = new EventSource("events.php");

source.onmessage = function(event) {
    const user = JSON.parse(event.data);

    console.log(user.name);

    console.log(user.age);

    console.log(user.status);
};
```

خروجی:

```
Ali
25
online
```

### **مزایای ارسال JSON**

- امکان ارسال چندین مقدار در یک پیام
    
- ساختارمند بودن اطلاعات
    
- سهولت پردازش در JavaScript
    
- مناسب برای ارتباط بین Frontend و Backend
    

**نکته:** محتوای `event.data` همیشه به شکل String در اختیار JavaScript قرار می‌گیرد. برای تبدیل JSON به Object باید از `JSON.parse()` استفاده کنیم.

## **14. اتصال SSE به سرور با گزینه‌های اضافی**

سازنده `EventSource` علاوه بر URL می‌تواند یک شیء Options نیز دریافت کند.

Syntax:

```
const source = new EventSource(url, options);
```

یکی از گزینه‌های مهم `withCredentials` است.

### **گزینه withCredentials**

این گزینه برای کنترل ارسال اطلاعات احراز هویت مبتنی بر Cookie در درخواست‌های Cross-Origin استفاده می‌شود.

مثال:

```
const source = new EventSource("https://api.example.com/events", {
    withCredentials: true
});
```

در این مثال مرورگر اجازه دارد در صورت برقرار بودن شرایط امنیتی و CORS، اطلاعات Credential مانند Cookieهای مجاز را همراه درخواست ارسال کند.

### **چه زمانی از withCredentials استفاده کنیم؟**

وقتی:

- Frontend و Backend روی Originهای متفاوت قرار دارند.
    
- سرور برای شناسایی کاربر از Cookie استفاده می‌کند.
    
- نیاز به ارسال Credential در درخواست SSE وجود دارد.
    

### **نکات امنیتی و CORS**

در ارتباط Cross-Origin با Credential:

- سرور باید Header مناسب `Access-Control-Allow-Origin` را ارسال کند.
    
- مقدار این Header نباید `*` باشد.
    
- سرور باید `Access-Control-Allow-Credentials: true` را تنظیم کند.
    
- تنظیمات Cookie مانند `SameSite` نیز باید با شرایط درخواست سازگار باشند.
    

مثال Headerهای پاسخ:

```
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
Content-Type: text/event-stream
```

**نکته:** `EventSource` استاندارد امکان تعیین Header دلخواه مانند `Authorization` را در Constructor خود فراهم نمی‌کند. اگر به ارسال Token در Headerهای سفارشی نیاز دارید، باید معماری احراز هویت یا روش ارتباطی مناسب‌تری انتخاب کنید.

## **15. مقایسه SSE با Polling**

قبل از SSE، یکی از روش‌های رایج دریافت اطلاعات جدید از سرور، Polling بود.

در روش Polling مرورگر در بازه‌های زمانی مشخص، مرتباً از سرور درخواست می‌فرستد تا بررسی کند آیا اطلاعات جدیدی وجود دارد یا خیر.

### **مثال Polling**

```
setInterval(async function() {
    const response = await fetch("updates.php");

    const data = await response.text();

    console.log(data);
}, 5000);
```

در این مثال هر 5 ثانیه یک درخواست به سرور ارسال می‌شود.

### **تفاوت Polling و SSE**

|ویژگی|Polling|SSE|
|---|---|---|
|نحوه دریافت اطلاعات|درخواست‌های مکرر|اتصال باز|
|درخواست جدید برای هر بررسی|بله|خیر|
|ارسال اطلاعات توسط سرور|در پاسخ به درخواست|به‌صورت پیوسته|
|تأخیر دریافت|وابسته به فاصله Polling|معمولاً کمتر|
|مصرف درخواست HTTP|بیشتر|معمولاً کمتر|
|پیاده‌سازی سمت سرور|ساده|نیازمند پشتیبانی Event Stream|
|اتصال مجدد خودکار|باید پیاده‌سازی شود|در EventSource وجود دارد|

### **چه زمانی Polling مناسب است؟**

- وقتی اطلاعات به‌ندرت تغییر می‌کنند.
    
- وقتی نیازی به به‌روزرسانی سریع نداریم.
    
- وقتی ساختار ساده درخواست و پاسخ کافی است.
    

### **چه زمانی SSE مناسب است؟**

- وقتی سرور مرتباً اطلاعات جدید تولید می‌کند.
    
- وقتی دریافت سریع اطلاعات اهمیت دارد.
    
- وقتی ارتباط یک‌طرفه از سرور به مرورگر کافی است.
    

## **16. محدودیت‌ها و نکات امنیتی SSE**

SSE قابلیت مفیدی است، اما محدودیت‌هایی دارد که هنگام طراحی برنامه باید در نظر بگیریم.

### **16.1. ارتباط یک‌طرفه**

SSE فقط برای ارسال اطلاعات از سرور به مرورگر طراحی شده است.

برای ارسال اطلاعات از مرورگر به سرور باید از ابزارهایی مانند موارد زیر استفاده کنیم:

- `fetch()`
    
- `XMLHttpRequest`
    
- فرم‌های HTML
    

### **16.2. محدودیت تعداد اتصال‌ها**

در برخی شرایط، به‌خصوص هنگام استفاده از HTTP/1.1، مرورگرها محدودیت تعداد اتصال‌های هم‌زمان به یک Origin دارند.

باز نگه داشتن اتصال‌های متعدد SSE می‌تواند باعث مصرف ظرفیت اتصال‌های مرورگر شود.

HTTP/2 می‌تواند مدیریت اتصال‌های هم‌زمان را بهبود دهد.

### **16.3. مصرف منابع سرور**

هر اتصال SSE ممکن است برای مدت طولانی باز بماند.

بنابراین سرور باید بتواند تعداد زیادی اتصال هم‌زمان را مدیریت کند.

### **16.4. امنیت اطلاعات**

اطلاعاتی که از طریق SSE ارسال می‌شوند باید از نظر دسترسی و محرمانگی بررسی شوند.

نکات مهم:

- از HTTPS استفاده کنید.
    
- اطلاعات حساس را فقط برای کاربران مجاز ارسال کنید.
    
- دسترسی کاربران را در سمت سرور بررسی کنید.
    
- ورودی‌ها و داده‌های خروجی را اعتبارسنجی کنید.
    
- از ارسال اطلاعات محرمانه در کانال عمومی جلوگیری کنید.
    

### **16.5. مدیریت اتصال‌های طولانی**

در برخی سرورها و Proxyها ممکن است اتصال‌های طولانی به دلیل Timeout یا Buffering دچار مشکل شوند.

برای حل این مسئله باید تنظیمات زیر بررسی شوند:

- Timeout سرور
    
- Buffering وب‌سرور
    
- تنظیمات Reverse Proxy
    
- Keep-Alive
    
- زمان‌بندی ارسال پیام‌ها
    

### **16.6. استفاده از HTTPS**

در برنامه‌های واقعی بهتر است ارتباط SSE از طریق HTTPS برقرار شود.

این کار باعث رمزنگاری ارتباط بین مرورگر و سرور می‌شود.

## **17. مدیریت خطاها و مشکلات رایج SSE**

هنگام استفاده از SSE ممکن است مشکلات مختلفی رخ دهند.

### **مشکل 1: اشتباه بودن آدرس EventSource**

نادرست:

```
const source = new EventSource("wrong-file.php");
```

درست:

```
const source = new EventSource("events.php");
```

مسیر فایل باید با محل واقعی فایل سمت سرور مطابقت داشته باشد.

### **مشکل 2: تنظیم نکردن Content-Type**

نادرست:

```
<?php

echo "data: Hello\n\n";

?>
```

درست:

```
<?php

header("Content-Type: text/event-stream");

echo "data: Hello\n\n";

flush();

?>
```

سرور باید نوع محتوای پاسخ را به‌درستی مشخص کند.

### **مشکل 3: فراموش کردن خط خالی پایان پیام**

نادرست:

```
echo "data: Hello\n";
```

درست:

```
echo "data: Hello\n\n";
```

خط خالی برای پایان پیام SSE ضروری است.

### **مشکل 4: استفاده از onmessage برای رویداد سفارشی**

نادرست:

```
source.onmessage = function(event) {
    console.log(event.data);
};
```

اگر سرور پیام را با `event:` و نام سفارشی ارسال کند، این Listener آن پیام را دریافت نمی‌کند.

درست:

```
source.addEventListener("notification", function(event) {
    console.log(event.data);
});
```

### **مشکل 5: فراموش کردن مدیریت خطا**

نادرست:

```
const source = new EventSource("events.php");
```

درست:

```
const source = new EventSource("events.php");

source.onerror = function(event) {
    console.log("SSE connection problem.");
};
```

### **مشکل 6: تصور اینکه onerror همیشه اتصال را می‌بندد**

رویداد `error` ممکن است هنگام تلاش مجدد مرورگر برای برقراری اتصال نیز اجرا شود.

برای بررسی وضعیت اتصال می‌توانیم از `readyState` استفاده کنیم.

```
source.onerror = function() {
    if (source.readyState === EventSource.CONNECTING) {
        console.log("Reconnecting...");
    }

    if (source.readyState === EventSource.CLOSED) {
        console.log("Connection closed.");
    }
};
```

### **مشکل 7: دریافت نکردن فوری اطلاعات**

گاهی پیام‌های سرور با تأخیر به مرورگر می‌رسند.

دلایل احتمالی:

- Buffering در PHP
    
- Buffering وب‌سرور
    
- تنظیمات Proxy
    
- Cache
    
- Timeout اتصال
    

برای بررسی این مشکل باید تنظیمات سمت سرور و شبکه را نیز بررسی کنیم.

## **18. پشتیبانی مرورگرها**

SSE در مرورگرهای مدرن پشتیبانی می‌شود.

در جدول پشتیبانی W3Schools نسخه‌های اولیه دارای پشتیبانی کامل به این صورت معرفی شده‌اند:

|مرورگر|نسخه|
|---|---|
|Chrome|6|
|Edge|79|
|Firefox|6|
|Safari|5|
|Opera|11.5|

**نکته:** این اعداد نسخه‌های اولیه پشتیبانی هستند و به معنی محدود بودن SSE به همین نسخه‌ها نیستند. در پروژه‌های واقعی بهتر است قابلیت موردنیاز را در مرورگر هدف آزمایش کنیم.

## **19. مثال کاربردی: نمایش زمان زنده سرور**

در این مثال با استفاده از SSE زمان سرور را به‌صورت پیوسته در صفحه نمایش می‌دهیم.

### **ساختار پروژه**

```
sse-project/
│
├── index.html
│
└── events.php
```

### **فایل events.php**

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");
header("X-Accel-Buffering: no");

while (true) {

    $time = date("H:i:s");

    echo "data: " . $time . "\n\n";

    if (ob_get_level() > 0) {
        ob_flush();
    }

    flush();

    if (connection_aborted()) {
        break;
    }

    sleep(1);
}

?>
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Live Server Time</title>
</head>

<body>

    <h1>Live Server Time</h1>

    <p id="status">Connecting...</p>

    <h2 id="time">Waiting...</h2>

    <script>
        const status = document.getElementById("status");

        const time = document.getElementById("time");

        if (typeof EventSource !== "undefined") {

            const source = new EventSource("events.php");

            source.onopen = function() {
                status.textContent = "Connected";
            };

            source.onmessage = function(event) {
                time.textContent = event.data;
            };

            source.onerror = function() {
                if (source.readyState === EventSource.CONNECTING) {
                    status.textContent = "Reconnecting...";
                } else if (source.readyState === EventSource.CLOSED) {
                    status.textContent = "Connection closed";
                }
            };

        } else {
            status.textContent = "SSE is not supported!";
        }
    </script>

</body>

</html>
```

### **بررسی عملکرد**

**1. ایجاد اتصال**

```
const source = new EventSource("events.php");
```

مرورگر به فایل سمت سرور متصل می‌شود.

**2. بررسی اتصال**

```
source.onopen = function() {
    status.textContent = "Connected";
};
```

پس از برقراری اتصال، وضعیت به Connected تغییر می‌کند.

**3. دریافت پیام**

```
source.onmessage = function(event) {
    time.textContent = event.data;
};
```

زمان دریافت‌شده در صفحه نمایش داده می‌شود.

**4. ارسال مداوم اطلاعات**

```
while (true) {
    $time = date("H:i:s");

    echo "data: " . $time . "\n\n";

    flush();

    sleep(1);
}
```

سرور هر 1 ثانیه زمان جدیدی ارسال می‌کند.

**5. مدیریت قطع ارتباط**

```
source.onerror = function() {
    status.textContent = "Reconnecting...";
};
```

در صورت بروز مشکل اتصال، وضعیت مناسب نمایش داده می‌شود.

## **20. مثال کاربردی: دریافت اعلان با SSE**

در این مثال می‌خواهیم اعلان‌های جدید را از سرور دریافت کنیم.

### **فایل events.php**

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");

$notifications = [
    "New message received",
    "Your order has been updated",
    "New product is available"
];

foreach ($notifications as $notification) {

    echo "event: notification\n";

    echo "data: " . $notification . "\n\n";

    if (ob_get_level() > 0) {
        ob_flush();
    }

    flush();

    sleep(2);
}

?>
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <title>SSE Notifications</title>
</head>

<body>

    <h1>Notifications</h1>

    <ul id="notifications"></ul>

    <script>
        const source = new EventSource("events.php");

        source.addEventListener("notification", function(event) {

            const item = document.createElement("li");

            item.textContent = event.data;

            document.getElementById("notifications")
                .appendChild(item);

        });

        source.onerror = function() {
            console.log("Connection problem.");
        };
    </script>

</body>

</html>
```

### **نتیجه اجرای برنامه**

اعلان‌ها به ترتیب دریافت می‌شوند:

```
New message received

Your order has been updated

New product is available
```

در این مثال:

- سرور اعلان‌ها را تولید می‌کند.
    
- هر اعلان با نام رویداد `notification` ارسال می‌شود.
    
- مرورگر با `addEventListener()` آن را دریافت می‌کند.
    
- اعلان جدید به لیست صفحه اضافه می‌شود.
    

**نکته:** پس از پایان اجرای این نمونه PHP، مرورگر ممکن است تلاش کند دوباره متصل شود؛ زیرا اتصال به‌صورت طبیعی پایان یافته است. برای برنامه واقعی باید درباره پایان جریان، اتصال مجدد و جلوگیری از تکرار اعلان‌ها تصمیم‌گیری کنیم.

## **21. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Server-Sent Events|رویدادهای ارسال‌شده از سرور|
|SSE|مخفف Server-Sent Events|
|EventSource|شیء ایجاد اتصال SSE|
|Event Stream|جریان رویداد|
|One-Way Communication|ارتباط یک‌طرفه|
|HTTP Connection|اتصال HTTP|
|Push Notification|اعلان ارسالی|
|Polling|درخواست مکرر برای دریافت اطلاعات|
|Real-Time Update|به‌روزرسانی تقریباً لحظه‌ای|
|`onopen`|رویداد باز شدن اتصال|
|`onmessage`|رویداد دریافت پیام عمومی|
|`onerror`|رویداد بروز خطا|
|`addEventListener()`|ثبت شنونده رویداد|
|`event.data`|محتوای پیام دریافتی|
|`event.lastEventId`|شناسه آخرین رویداد|
|`readyState`|وضعیت اتصال|
|`CONNECTING`|وضعیت اتصال یا تلاش مجدد|
|`OPEN`|اتصال برقرار|
|`CLOSED`|اتصال بسته|
|`close()`|بستن اتصال|
|`Content-Type`|نوع محتوای پاسخ|
|`text/event-stream`|نوع محتوای SSE|
|`Cache-Control`|کنترل Cache|
|`flush()`|ارسال خروجی Bufferشده|
|`data:`|فیلد محتوای پیام|
|`event:`|فیلد نام رویداد|
|`id:`|فیلد شناسه پیام|
|`retry:`|فیلد زمان تلاش مجدد|
|`Last-Event-ID`|شناسه آخرین رویداد دریافت‌شده|
|Custom Event|رویداد سفارشی|
|WebSocket|فناوری ارتباط دوطرفه|
|CORS|اشتراک‌گذاری منابع بین Originها|
|Credential|اطلاعات احراز هویت|
|Buffering|نگهداری موقت داده پیش از ارسال|
|Timeout|محدودیت زمانی اتصال یا عملیات|

## **22. تمرین‌ها**

### **تمرین 1: بررسی پشتیبانی SSE**

برنامه‌ای بنویسید که بررسی کند مرورگر از `EventSource` پشتیبانی می‌کند یا خیر.

**پاسخ:**

```
if (typeof EventSource !== "undefined") {
    console.log("SSE is supported.");
} else {
    console.log("SSE is not supported.");
}
```

### **تمرین 2: دریافت پیام عمومی**

یک اتصال SSE ایجاد کنید و پیام‌های دریافتی از سرور را در Console نمایش دهید.

**پاسخ:**

```
const source = new EventSource("events.php");

source.onmessage = function(event) {
    console.log(event.data);
};
```

### **تمرین 3: دریافت رویداد سفارشی**

فرض کنید سرور پیام زیر را ارسال می‌کند:

```
event: notification
data: New message received
```

کدی بنویسید که این پیام را دریافت کند.

**پاسخ:**

```
const source = new EventSource("events.php");

source.addEventListener("notification", function(event) {
    console.log(event.data);
});
```

### **تمرین 4: بستن اتصال**

یک دکمه ایجاد کنید که با کلیک روی آن اتصال SSE بسته شود.

**پاسخ:**

```
<!DOCTYPE html>
<html lang="en">

<body>

    <button id="stop">Stop Connection</button>

    <script>
        const source = new EventSource("events.php");

        document.getElementById("stop").addEventListener("click", function() {
            source.close();

            console.log("Connection closed.");
        });
    </script>

</body>

</html>
```

### **تمرین 5: دریافت اطلاعات JSON**

فرض کنید سرور اطلاعات زیر را ارسال می‌کند:

```
{
    "name": "Ali",
    "age": 25
}
```

این اطلاعات را دریافت کنید و نام و سن را نمایش دهید.

**پاسخ:**

```
const source = new EventSource("events.php");

source.onmessage = function(event) {
    const user = JSON.parse(event.data);

    console.log(user.name);

    console.log(user.age);
};
```

### **تمرین 6: نمایش وضعیت اتصال**

برنامه‌ای بنویسید که با استفاده از `onopen`، `onerror` و `readyState` وضعیت اتصال را نمایش دهد.

**پاسخ:**

```
const source = new EventSource("events.php");

source.onopen = function() {
    console.log("Connected.");
};

source.onerror = function() {
    if (source.readyState === EventSource.CONNECTING) {
        console.log("Reconnecting...");
    } else if (source.readyState === EventSource.CLOSED) {
        console.log("Connection closed.");
    }
};
```

## **23. Mini Project: ساخت داشبورد نمایش اطلاعات زنده**

در این پروژه یک داشبورد ساده ایجاد می‌کنیم که اطلاعات را به‌صورت زنده از سرور دریافت می‌کند.

### **امکانات پروژه**

- اتصال به سرور با SSE
    
- دریافت اطلاعات JSON
    
- نمایش تعداد کاربران آنلاین
    
- نمایش تعداد سفارش‌ها
    
- نمایش وضعیت سرور
    
- نمایش آخرین زمان به‌روزرسانی
    
- مدیریت وضعیت اتصال
    

### **ساختار پروژه**

```
live-dashboard/
│
├── index.html
│
└── dashboard.php
```

### **فایل dashboard.php**

```
<?php

header("Content-Type: text/event-stream");
header("Cache-Control: no-cache");
header("X-Accel-Buffering: no");

while (true) {

    $data = [
        "onlineUsers" => rand(10, 100),
        "orders" => rand(1, 50),
        "serverStatus" => "Online",
        "time" => date("H:i:s")
    ];

    $json = json_encode($data);

    echo "data: {$json}\n\n";

    if (ob_get_level() > 0) {
        ob_flush();
    }

    flush();

    if (connection_aborted()) {
        break;
    }

    sleep(2);
}

?>
```

### **فایل index.html**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Live Dashboard</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f4f4;
            padding: 30px;
        }

        .dashboard {
            max-width: 700px;
            margin: auto;
        }

        .card {
            background: white;
            padding: 20px;
            margin: 15px 0;
            border-radius: 8px;
        }

        .value {
            font-size: 28px;
            font-weight: bold;
        }

        #status {
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="dashboard">

        <h1>Live Dashboard</h1>

        <p>
            Connection:
            <span id="status">Connecting...</span>
        </p>

        <div class="card">
            <h3>Online Users</h3>
            <p class="value" id="users">0</p>
        </div>

        <div class="card">
            <h3>Orders</h3>
            <p class="value" id="orders">0</p>
        </div>

        <div class="card">
            <h3>Server Status</h3>
            <p class="value" id="server">Unknown</p>
        </div>

        <div class="card">
            <h3>Last Update</h3>
            <p id="time">--:--:--</p>
        </div>

    </div>

    <script>
        if (typeof EventSource !== "undefined") {

            const source = new EventSource("dashboard.php");

            const status = document.getElementById("status");

            source.onopen = function() {
                status.textContent = "Connected";
            };

            source.onmessage = function(event) {

                try {
                    const data = JSON.parse(event.data);

                    document.getElementById("users").textContent =
                        data.onlineUsers;

                    document.getElementById("orders").textContent =
                        data.orders;

                    document.getElementById("server").textContent =
                        data.serverStatus;

                    document.getElementById("time").textContent =
                        data.time;

                } catch (error) {
                    console.error("Invalid server data:", error);
                }
            };

            source.onerror = function() {

                if (source.readyState === EventSource.CONNECTING) {
                    status.textContent = "Reconnecting...";
                } else if (source.readyState === EventSource.CLOSED) {
                    status.textContent = "Disconnected";
                }
            };

        } else {
            document.getElementById("status").textContent =
                "SSE is not supported!";
        }
    </script>

</body>

</html>
```

### **بررسی بخش‌های پروژه**

**1. تولید اطلاعات در PHP**

```
$data = [
    "onlineUsers" => rand(10, 100),
    "orders" => rand(1, 50),
    "serverStatus" => "Online",
    "time" => date("H:i:s")
];
```

اطلاعات داشبورد در یک آرایه ذخیره می‌شوند.

**2. تبدیل اطلاعات به JSON**

```
$json = json_encode($data);
```

آرایه PHP به رشته JSON تبدیل می‌شود.

**3. ارسال اطلاعات**

```
echo "data: {$json}\n\n";
```

اطلاعات با قالب SSE برای مرورگر ارسال می‌شوند.

**4. ایجاد اتصال در JavaScript**

```
const source = new EventSource("dashboard.php");
```

مرورگر به جریان اطلاعات سرور متصل می‌شود.

**5. دریافت اطلاعات**

```
source.onmessage = function(event) {
    const data = JSON.parse(event.data);
};
```

پیام دریافتی به Object تبدیل می‌شود.

**6. به‌روزرسانی داشبورد**

```
document.getElementById("users").textContent =
    data.onlineUsers;
```

مقادیر جدید در صفحه نمایش داده می‌شوند.

**7. مدیریت اتصال**

```
source.onerror = function() {
    status.textContent = "Reconnecting...";
};
```

در صورت بروز مشکل، وضعیت اتصال نمایش داده می‌شود.

**نکته مهم:** در این پروژه مقادیر با `rand()` تولید شده‌اند تا عملکرد SSE قابل مشاهده باشد. در یک برنامه واقعی، اطلاعات باید از منبع واقعی مانند Database یا سیستم مدیریت سفارش دریافت شوند. همچنین برای جلوگیری از فشار بیش از حد به سرور باید تعداد اتصال‌ها و نحوه ارسال داده‌ها مدیریت شوند.

## **24. سؤالات ارزیابی**

1. Server-Sent Events چیست؟
    
2. SSE چه مشکلی را در برنامه‌های تحت وب حل می‌کند؟
    
3. ارتباط SSE یک‌طرفه است یا دوطرفه؟
    
4. برای ایجاد اتصال SSE از چه شیئی استفاده می‌کنیم؟
    
5. Constructor مربوط به EventSource چه پارامترهایی دریافت می‌کند؟
    
6. برای بررسی پشتیبانی مرورگر از SSE از چه دستوری استفاده می‌کنیم؟
    
7. مقدار `event.data` چه اطلاعاتی دارد؟
    
8. رویداد `onopen` چه زمانی اجرا می‌شود؟
    
9. رویداد `onmessage` چه کاربردی دارد؟
    
10. رویداد `onerror` چه زمانی اجرا می‌شود؟
    
11. تفاوت `onmessage` با رویدادهای سفارشی چیست؟
    
12. برای دریافت رویداد سفارشی از چه متدی استفاده می‌کنیم؟
    
13. فیلد `data:` در پیام SSE چه کاربردی دارد؟
    
14. فیلد `event:` چه کاربردی دارد؟
    
15. فیلد `id:` چه اطلاعاتی را مشخص می‌کند؟
    
16. فیلد `retry:` چه کاربردی دارد؟
    
17. ویژگی `readyState` چه اطلاعاتی برمی‌گرداند؟
    
18. مقادیر `CONNECTING`، `OPEN` و `CLOSED` چه تفاوتی دارند؟
    
19. متد `close()` چه کاری انجام می‌دهد؟
    
20. تفاوت SSE و WebSocket چیست؟
    

## **25. جمع‌بندی فصل**

در این فصل با Server-Sent Events و نحوه دریافت اطلاعات زنده از سرور آشنا شدیم.

نکات کلیدی:

- SSE روشی برای ارسال اطلاعات از سرور به مرورگر است.
    
- ارتباط SSE یک‌طرفه است.
    
- برای ایجاد اتصال از `EventSource` استفاده می‌کنیم.
    
- برای بررسی پشتیبانی مرورگر از `typeof EventSource` استفاده می‌شود.
    
- رویداد `onopen` هنگام برقراری اتصال اجرا می‌شود.
    
- رویداد `onmessage` برای دریافت پیام‌های عمومی است.
    
- رویداد `onerror` برای مدیریت خطاهای اتصال کاربرد دارد.
    
- اطلاعات پیام از طریق `event.data` قابل دسترسی هستند.
    
- برای دریافت رویدادهای سفارشی از `addEventListener()` استفاده می‌کنیم.
    
- برای ارسال پیام از سرور باید از قالب `text/event-stream` استفاده شود.
    
- هر پیام SSE با یک خط خالی پایان می‌یابد.
    
- فیلد `id:` شناسه پیام را مشخص می‌کند.
    
- فیلد `retry:` زمان انتظار برای اتصال مجدد را تعیین می‌کند.
    
- ویژگی `readyState` وضعیت اتصال را مشخص می‌کند.
    
- متد `close()` اتصال را می‌بندد.
    
- برای ارسال اطلاعات ساختاریافته می‌توانیم از JSON استفاده کنیم.
    
- SSE برای اعلان‌ها، اخبار و به‌روزرسانی‌های زنده مناسب است.
    
- برای ارتباط دوطرفه می‌توانیم از WebSocket استفاده کنیم.
    
- مدیریت اتصال‌های طولانی و منابع سرور در پروژه‌های واقعی اهمیت زیادی دارد.
    

---