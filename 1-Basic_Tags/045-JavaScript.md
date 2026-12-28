# **فصل 45 - HTML JavaScript**

## **1. مقدمه**

HTML برای ساختاردهی صفحات وب استفاده می‌شود و CSS ظاهر آن‌ها را طراحی می‌کند؛ اما برای ایجاد رفتارهای تعاملی و پویا (Dynamic & Interactive) به JavaScript نیاز داریم.

**JavaScript** یک زبان برنامه‌نویسی است که در صفحات وب می‌تواند رفتار عناصر را کنترل کند، به رویدادهای کاربر واکنش نشان دهد و محتوای صفحه را تغییر دهد.

برای مثال، با JavaScript می‌توانیم:

- با کلیک روی یک دکمه، متنی را تغییر دهیم.
    
- تاریخ و زمان را نمایش دهیم.
    
- رنگ و اندازه عناصر را تغییر دهیم.
    
- تصاویر را عوض کنیم.
    
- فرم‌ها را اعتبارسنجی کنیم.
    
- منوهای تعاملی بسازیم.
    
- محتوای صفحه را بدون بارگذاری مجدد تغییر دهیم.
    

در این فصل با نحوه استفاده از JavaScript در HTML و دو عنصر مهم `<script>` و `<noscript>` آشنا می‌شویم.

## **2. JavaScript در HTML چیست؟**

JavaScript زبانی است که می‌تواند با ساختار HTML صفحه تعامل داشته باشد.

HTML ساختار صفحه را مشخص می‌کند:

```
<h1>Hello World</h1>
<p>Welcome to my website.</p>
```

CSS ظاهر صفحه را تعیین می‌کند:

```
<style>
    h1 {
        color: blue;
    }
</style>
```

JavaScript رفتار صفحه را کنترل می‌کند:

```
<script>
    alert("Hello World!");
</script>
```

در این مثال، با اجرای اسکریپت یک پیام هشدار (Alert) به کاربر نمایش داده می‌شود.

### **مقایسه HTML، CSS و JavaScript**

|فناوری|وظیفه اصلی|مثال|
|---|---|---|
|HTML|ساختار صفحه|ایجاد عنوان و پاراگراف|
|CSS|طراحی ظاهر|تغییر رنگ و اندازه|
|JavaScript|رفتار و تعامل|واکنش به کلیک کاربر|

این 3 فناوری در کنار یکدیگر پایه اصلی توسعه Frontend را تشکیل می‌دهند.

## **3. عنصر script در HTML**

عنصر `<script>` برای قرار دادن یا معرفی کدهای سمت کاربر (Client-Side Script) در HTML استفاده می‌شود.

این عنصر به 2 روش اصلی قابل استفاده است:

- قرار دادن مستقیم کد JavaScript داخل عنصر `<script>`.
    
- معرفی یک فایل JavaScript خارجی با استفاده از ویژگی `src`.
    

### **3.1. نوشتن JavaScript داخل HTML**

در این روش، کد JavaScript مستقیماً بین تگ باز و بسته `<script>` قرار می‌گیرد.

ساختار:

```
<script>
    // JavaScript Code
</script>
```

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Internal JavaScript</title>
</head>
<body>

    <h1>My Website</h1>

    <script>
        alert("Welcome to my website!");
    </script>

</body>
</html>
```

در این مثال:

- مرورگر سند HTML را پردازش می‌کند.
    
- با رسیدن به عنصر `<script>`، کد JavaScript را اجرا می‌کند.
    
- پیام خوشامدگویی نمایش داده می‌شود.
    

به این روش قرار دادن JavaScript در HTML، استفاده از اسکریپت داخلی (Internal JavaScript) گفته می‌شود.

### **3.2. استفاده از فایل JavaScript خارجی**

بهتر است در پروژه‌های واقعی، کدهای JavaScript را در فایل‌های جداگانه قرار دهیم.

برای این کار از ویژگی `src` در عنصر `<script>` استفاده می‌کنیم.

ساختار:

```
<script src="script.js"></script>
```

در این مثال، مرورگر فایل `script.js` را بارگذاری و اجرا می‌کند.

ساختار پروژه:

```
my-project/
│
├── index.html
│
└── script.js
```

محتوای فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>External JavaScript</title>
</head>
<body>

    <h1>My Website</h1>

    <script src="script.js"></script>

</body>
</html>
```

محتوای فایل `script.js`:

```
alert("Hello from external JavaScript!");
```

با باز کردن فایل HTML، مرورگر فایل JavaScript را نیز بارگذاری و اجرا می‌کند.

**مزایای استفاده از فایل خارجی:**

- جداسازی ساختار HTML از منطق برنامه‌نویسی.
    
- خوانایی و نگهداری بهتر کد.
    
- استفاده مجدد از یک فایل JavaScript در چند صفحه.
    
- مدیریت آسان‌تر پروژه‌های بزرگ.
    
- امکان کش شدن (Caching) فایل توسط مرورگر.
    

نکته: وقتی از ویژگی `src` استفاده می‌کنیم، محتوای نوشته‌شده بین تگ‌های همان عنصر `<script>` اجرا نمی‌شود. بنابراین، کد JavaScript را باید در فایل خارجی قرار دهیم.

## **4. JavaScript چه کارهایی می‌تواند انجام دهد؟**

JavaScript می‌تواند بخش‌های مختلف یک سند HTML را تغییر دهد.

W3Schools در این قسمت چند قابلیت اصلی JavaScript را معرفی می‌کند.

### **4.1. تغییر محتوای HTML**

با JavaScript می‌توانیم محتوای یک عنصر HTML را تغییر دهیم.

برای انتخاب یک عنصر می‌توان از متد زیر استفاده کرد:

```
document.getElementById("demo")
```

این متد عنصری را پیدا می‌کند که مقدار ویژگی `id` آن برابر با `demo` باشد.

برای تغییر محتوای آن از `innerHTML` استفاده می‌کنیم:

```
document.getElementById("demo").innerHTML = "Hello JavaScript!";
```

مثال کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Change HTML Content</title>
</head>
<body>

    <h1>JavaScript Example</h1>

    <p id="demo">This is the original text.</p>

    <script>
        document.getElementById("demo").innerHTML =
            "Hello JavaScript!";
    </script>

</body>
</html>
```

در این مثال:

- ابتدا یک پاراگراف با شناسه `demo` ایجاد شده است.
    
- JavaScript آن را با `getElementById()` انتخاب می‌کند.
    
- سپس محتوای آن با `innerHTML` تغییر می‌کند.
    

نتیجه، نمایش متن `Hello JavaScript!` به‌جای متن اولیه است.

### **4.2. تغییر استایل CSS**

JavaScript می‌تواند خصوصیت‌های CSS عناصر را نیز تغییر دهد.

برای این کار از ویژگی `style` استفاده می‌کنیم.

مثال:

```
document.getElementById("demo").style.fontSize = "25px";
document.getElementById("demo").style.color = "red";
document.getElementById("demo").style.backgroundColor = "yellow";
```

در این مثال:

- `fontSize`: اندازه فونت را تغییر می‌دهد.
    
- `color`: رنگ متن را تغییر می‌دهد.
    
- `backgroundColor`: رنگ پس‌زمینه را تغییر می‌دهد.
    

مثال کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Change CSS with JavaScript</title>
</head>
<body>

    <p id="demo">Hello World!</p>

    <script>
        const element = document.getElementById("demo");

        element.style.fontSize = "25px";
        element.style.color = "red";
        element.style.backgroundColor = "yellow";
    </script>

</body>
</html>
```

نکته: در JavaScript برای دسترسی به برخی خصوصیت‌های CSS که در CSS با خط تیره نوشته می‌شوند، از نام‌گذاری Camel Case استفاده می‌کنیم.

|CSS|JavaScript|
|---|---|
|`font-size`|`fontSize`|
|`background-color`|`backgroundColor`|
|`border-radius`|`borderRadius`|
|`margin-top`|`marginTop`|
|`text-align`|`textAlign`|

### **4.3. تغییر ویژگی‌های HTML**

JavaScript می‌تواند ویژگی‌های (Attributes) عناصر HTML را نیز تغییر دهد.

برای مثال، می‌توانیم آدرس یک تصویر را تغییر دهیم.

```
document.getElementById("image").src = "picture.gif";
```

در این مثال، ویژگی `src` تصویر تغییر می‌کند.

مثال کامل:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Change Image</title>
</head>
<body>

    <img
        id="image"
        src="image-1.jpg"
        alt="First Image"
        width="300">

    <script>
        document.getElementById("image").src = "image-2.jpg";
    </script>

</body>
</html>
```

در این مثال:

- تصویر ابتدا با آدرس `image-1.jpg` تعریف شده است.
    
- JavaScript عنصر تصویر را انتخاب می‌کند.
    
- مقدار `src` به `image-2.jpg` تغییر می‌کند.
    

نکته: برای تغییر ویژگی‌های HTML می‌توان از متدهای عمومی‌تری مانند `setAttribute()` نیز استفاده کرد:

```
document.getElementById("image").setAttribute(
    "src",
    "image-2.jpg"
);
```

این متد برای تغییر ویژگی‌های مختلف HTML کاربرد دارد.

## **5. اجرای JavaScript با رویدادها (Events)**

یکی از مهم‌ترین کاربردهای JavaScript، واکنش به رفتار کاربران است.

رویداد (Event) اتفاقی است که در مرورگر رخ می‌دهد؛ مانند:

- کلیک روی یک دکمه.
    
- حرکت ماوس روی یک عنصر.
    
- فشردن یک کلید.
    
- تغییر مقدار یک ورودی.
    
- ارسال یک فرم.
    
- بارگذاری یک صفحه.
    

### **5.1. استفاده از onclick**

ویژگی `onclick` برای اجرای کد هنگام کلیک روی یک عنصر استفاده می‌شود.

مثال:

```
<button onclick="alert('Hello!')">
    Click Me
</button>
```

با کلیک روی دکمه، پیام `Hello!` نمایش داده می‌شود.

### **5.2. تغییر محتوا با کلیک روی دکمه**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JavaScript Events</title>
</head>
<body>

    <h1>JavaScript Events</h1>

    <p id="demo">Original Text</p>

    <button onclick="changeText()">
        Change Text
    </button>

    <script>
        function changeText() {
            document.getElementById("demo").innerHTML =
                "Text Changed!";
        }
    </script>

</body>
</html>
```

در این مثال:

- یک دکمه ایجاد شده است.
    
- با کلیک روی دکمه، تابع `changeText()` اجرا می‌شود.
    
- تابع، متن پاراگراف را تغییر می‌دهد.
    

### **5.3. استفاده از addEventListener**

روش حرفه‌ای‌تر برای مدیریت رویدادها، استفاده از متد `addEventListener()` است.

ساختار:

```
element.addEventListener("event", function);
```

مثال:

```
<p id="demo">Original Text</p>

<button id="myButton">Change Text</button>

<script>
    const button = document.getElementById("myButton");

    button.addEventListener("click", function() {
        document.getElementById("demo").textContent =
            "Text Changed!";
    });
</script>
```

در این روش:

- ابتدا دکمه انتخاب می‌شود.
    
- با `addEventListener()` یک Event Listener به آن اضافه می‌شود.
    
- هنگام کلیک، تابع مشخص‌شده اجرا می‌شود.
    

مزیت این روش نسبت به `onclick` این است که کد JavaScript از HTML جدا می‌ماند و می‌توان چند Event Listener برای یک عنصر تعریف کرد.

## **6. محل قرارگیری عنصر script**

عنصر `<script>` را می‌توان در بخش‌های مختلف سند HTML قرار داد؛ اما محل قرارگیری آن روی زمان اجرای JavaScript تأثیر می‌گذارد.

### **6.1. قرار دادن script در head**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Script in Head</title>

    <script>
        console.log("JavaScript executed");
    </script>
</head>
<body>

    <h1>Hello World</h1>

</body>
</html>
```

در این حالت، مرورگر هنگام پردازش بخش `head` به اسکریپت می‌رسد و آن را اجرا می‌کند.

اگر اسکریپت بخواهد عنصری از `body` را انتخاب کند، ممکن است آن عنصر هنوز توسط مرورگر ساخته نشده باشد.

مثال مشکل‌دار:

```
<head>
    <script>
        document.getElementById("demo").innerHTML = "Hello!";
    </script>
</head>
<body>

    <p id="demo">Original Text</p>

</body>
```

در این مثال، هنگام اجرای JavaScript هنوز عنصر `demo` در DOM ایجاد نشده است؛ بنابراین `getElementById()` مقدار `null` برمی‌گرداند و تلاش برای تغییر `innerHTML` باعث خطا می‌شود.

### **6.2. قرار دادن script در انتهای body**

یکی از روش‌های ساده برای جلوگیری از مشکل بالا، قرار دادن اسکریپت قبل از تگ بسته `body` است.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Script at Body End</title>
</head>
<body>

    <p id="demo">Original Text</p>

    <script>
        document.getElementById("demo").textContent =
            "Hello JavaScript!";
    </script>

</body>
</html>
```

در این روش، مرورگر ابتدا عناصر HTML را پردازش می‌کند و سپس به اسکریپت می‌رسد.

بنابراین، عنصر مورد نظر هنگام اجرای JavaScript در DOM وجود دارد.

### **6.3. استفاده از ویژگی defer**

ویژگی `defer` به مرورگر می‌گوید فایل JavaScript را به‌صورت موازی با پردازش HTML دانلود کند، اما اجرای آن را تا پایان پردازش HTML به تعویق بیندازد.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Defer Example</title>

    <script src="script.js" defer></script>
</head>
<body>

    <h1>Hello World</h1>
    <p id="demo">Original Text</p>

</body>
</html>
```

محتوای `script.js`:

```
document.getElementById("demo").textContent =
    "Hello from JavaScript!";
```

مزایای `defer`:

- فایل JavaScript هم‌زمان با پردازش HTML دانلود می‌شود.
    
- پردازش HTML برای دانلود فایل متوقف نمی‌شود.
    
- اسکریپت پس از کامل‌شدن پردازش HTML اجرا می‌شود.
    
- ترتیب اجرای اسکریپت‌های دارای `defer` حفظ می‌شود.
    

این ویژگی برای بسیاری از فایل‌های JavaScript خارجی که به DOM نیاز دارند، انتخاب مناسبی است.

### **6.4. استفاده از ویژگی async**

ویژگی `async` نیز باعث می‌شود فایل JavaScript خارجی به‌صورت موازی با پردازش HTML دانلود شود؛ اما به محض آماده‌شدن فایل، اجرای آن آغاز می‌شود.

مثال:

```
<script src="analytics.js" async></script>
```

ویژگی‌های مهم `async`:

- دانلود فایل با پردازش HTML هم‌زمان است.
    
- به‌محض آماده‌شدن فایل، اجرای آن آغاز می‌شود.
    
- اجرای اسکریپت ممکن است پردازش HTML را موقتاً متوقف کند.
    
- ترتیب اجرای چند اسکریپت `async` تضمین‌شده نیست.
    

`async` معمولاً برای اسکریپت‌های مستقل مانند برخی ابزارهای Analytics مناسب است.

### **تفاوت defer و async**

|ویژگی|`defer`|`async`|
|---|---|---|
|دانلود موازی با HTML|بله|بله|
|زمان اجرا|پس از پردازش HTML|به‌محض آماده‌شدن فایل|
|حفظ ترتیب اسکریپت‌ها|بله|خیر|
|مناسب برای اسکریپت‌های وابسته به DOM|بله|معمولاً خیر|
|مناسب برای اسکریپت‌های مستقل|بله|بله|

نکته مهم: این دو ویژگی برای اسکریپت‌های خارجی دارای `src` کاربرد دارند. در اسکریپت‌های معمولی بدون `src`، استفاده از آن‌ها به شکل مورد انتظار عمل نمی‌کند.

## **7. عنصر noscript در HTML**

عنصر `<noscript>` برای نمایش محتوای جایگزین (Fallback Content) به کار می‌رود؛ زمانی که JavaScript در مرورگر کاربر غیرفعال باشد یا مرورگر از اسکریپت پشتیبانی نکند.

ساختار:

```
<noscript>
    Your browser does not support JavaScript!
</noscript>
```

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Noscript Example</title>
</head>
<body>

    <h1>Welcome</h1>

    <script>
        document.getElementById("demo").textContent =
            "JavaScript is enabled!";
    </script>

    <p id="demo">Default Content</p>

    <noscript>
        JavaScript is disabled in your browser.
    </noscript>

</body>
</html>
```

در این مثال:

- اگر JavaScript فعال باشد، اسکریپت اجرا می‌شود و متن عنصر `demo` تغییر می‌کند.
    
- اگر JavaScript غیرفعال باشد، اسکریپت اجرا نمی‌شود و پیام داخل `noscript` نمایش داده می‌شود.
    

نکته: اگر JavaScript فعال باشد، محتوای داخل `<noscript>` نمایش داده نمی‌شود.

### **کاربردهای noscript**

- اطلاع‌رسانی درباره غیرفعال‌بودن JavaScript.
    
- نمایش محتوای جایگزین.
    
- ارائه راهنمای فعال‌سازی JavaScript.
    
- اطلاع‌دادن به کاربر درباره محدودیت برخی قابلیت‌های سایت.
    

## **8. ویژگی‌های مهم عنصر script**

علاوه بر ویژگی‌هایی که تاکنون بررسی کردیم، عنصر `<script>` دارای ویژگی‌های مهم دیگری نیز هست.

### **8.1. ویژگی src**

آدرس فایل JavaScript خارجی را مشخص می‌کند.

```
<script src="js/app.js"></script>
```

در این مثال، فایل `app.js` از پوشه `js` بارگذاری می‌شود.

### **8.2. ویژگی type**

نوع اسکریپت را مشخص می‌کند.

در HTML مدرن، برای JavaScript معمولی نیازی به نوشتن `type="text/javascript"` نیست؛ زیرا این نوع به‌صورت پیش‌فرض در نظر گرفته می‌شود.

```
<script>
    console.log("Hello World");
</script>
```

اما برای استفاده از JavaScript Module باید مقدار `module` را مشخص کنیم:

```
<script type="module" src="app.js"></script>
```

ماژول‌ها امکان تقسیم کد به فایل‌های مستقل و استفاده از `import` و `export` را فراهم می‌کنند.

### **8.3. ویژگی defer**

اجرای اسکریپت خارجی را تا پایان پردازش HTML به تعویق می‌اندازد.

```
<script src="app.js" defer></script>
```

### **8.4. ویژگی async**

اسکریپت را به محض آماده‌شدن فایل اجرا می‌کند.

```
<script src="analytics.js" async></script>
```

### **8.5. ویژگی integrity**

برای بررسی صحت فایل خارجی از طریق Subresource Integrity استفاده می‌شود.

```
<script
    src="https://cdn.example.com/library.js"
    integrity="sha384-EXAMPLE_HASH"
    crossorigin="anonymous">
</script>
```

مرورگر با استفاده از مقدار Hash بررسی می‌کند که محتوای دریافت‌شده با نسخه مورد انتظار مطابقت داشته باشد.

مقدار `EXAMPLE_HASH` در این مثال فرضی است و برای استفاده واقعی باید Hash معتبر فایل قرار داده شود.

### **8.6. ویژگی crossorigin**

نحوه انجام درخواست‌های Cross-Origin را برای منابع خارجی مشخص می‌کند.

```
<script
    src="https://cdn.example.com/library.js"
    crossorigin="anonymous">
</script>
```

این ویژگی به‌ویژه در کنار ویژگی `integrity` اهمیت دارد.

### **8.7. ویژگی referrerpolicy**

مشخص می‌کند چه اطلاعاتی از صفحه ارجاع‌دهنده هنگام درخواست فایل خارجی ارسال شود.

```
<script
    src="https://cdn.example.com/library.js"
    referrerpolicy="no-referrer">
</script>
```

## **9. تفاوت Script داخلی و خارجی**

|ویژگی|Internal Script|External Script|
|---|---|---|
|محل کد|داخل HTML|فایل جداگانه|
|ویژگی `src`|ندارد|دارد|
|استفاده مجدد|محدودتر|آسان‌تر|
|نگهداری پروژه|در پروژه‌های بزرگ دشوارتر|ساده‌تر|
|کش مرورگر|مانند فایل مستقل نیست|قابل کش‌شدن|
|جداسازی مسئولیت‌ها|کمتر|بهتر|

در پروژه‌های کوچک می‌توان از اسکریپت داخلی استفاده کرد؛ اما در پروژه‌های واقعی، معمولاً فایل‌های JavaScript خارجی ساختار مناسب‌تری ایجاد می‌کنند.

## **10. نکات امنیتی JavaScript در HTML**

### **10.1. استفاده محتاطانه از innerHTML**

ویژگی `innerHTML` محتوای HTML یک عنصر را تغییر می‌دهد.

```
document.getElementById("demo").innerHTML =
    "<strong>Hello World</strong>";
```

اما اگر اطلاعات ورودی کاربر مستقیماً به `innerHTML` داده شود، ممکن است آسیب‌پذیری Cross-Site Scripting یا XSS ایجاد شود.

مثال ناامن:

```
const userInput = getUserInput();

document.getElementById("demo").innerHTML = userInput;
```

اگر ورودی شامل HTML یا کد مخرب باشد، ممکن است مرورگر آن را به‌عنوان محتوا تفسیر کند.

برای نمایش متن ساده، بهتر است از `textContent` استفاده کنیم:

```
const userInput = getUserInput();

document.getElementById("demo").textContent = userInput;
```

`textContent` مقدار را به‌عنوان متن نمایش می‌دهد، نه HTML قابل اجرا.

### **10.2. از کدهای JavaScript ناشناس استفاده نکنید**

قرار دادن فایل‌های خارجی ناشناس در پروژه می‌تواند ریسک امنیتی داشته باشد.

```
<script src="https://unknown-site.com/script.js"></script>
```

فایل JavaScript خارجی می‌تواند به بخش‌های مختلف صفحه دسترسی داشته باشد و رفتار آن را تغییر دهد.

بنابراین:

- منابع معتبر را انتخاب کنید.
    
- وابستگی‌های خارجی را بررسی کنید.
    
- در صورت امکان از Subresource Integrity استفاده کنید.
    
- دسترسی‌ها و سیاست‌های امنیتی پروژه را مدیریت کنید.
    

### **10.3. اطلاعات حساس را در JavaScript سمت کاربر قرار ندهید**

کدهای JavaScript سمت کاربر در مرورگر قابل مشاهده هستند.

بنابراین نباید اطلاعاتی مانند موارد زیر را در آن‌ها قرار دهیم:

- رمز عبور پایگاه داده.
    
- کلیدهای خصوصی.
    
- Secret API Keys.
    
- اطلاعات محرمانه سرور.
    

اطلاعات حساس باید در محیط امن سمت سرور (Server-Side) نگهداری شوند.

## **11. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: انتخاب عنصری که هنوز در DOM وجود ندارد**

کد مشکل‌دار:

```
<head>
    <script>
        document.getElementById("demo").textContent = "Hello!";
    </script>
</head>
<body>
    <p id="demo">Original Text</p>
</body>
```

در این مثال، JavaScript قبل از ساخته‌شدن عنصر `demo` اجرا می‌شود.

راه‌حل اول: انتقال Script به انتهای `body`.

```
<body>
    <p id="demo">Original Text</p>

    <script>
        document.getElementById("demo").textContent = "Hello!";
    </script>
</body>
```

راه‌حل دوم: استفاده از `defer` برای فایل خارجی.

```
<head>
    <script src="app.js" defer></script>
</head>
```

### **اشتباه 2: اشتباه‌گرفتن نام ویژگی‌های CSS در JavaScript**

کد اشتباه:

```
element.style.background-color = "red";
```

کد صحیح:

```
element.style.backgroundColor = "red";
```

در JavaScript باید از نام‌گذاری Camel Case استفاده کنیم.

### **اشتباه 3: استفاده از مسیر اشتباه فایل خارجی**

کد:

```
<script src="script.js"></script>
```

اگر فایل در پوشه دیگری باشد، مرورگر نمی‌تواند آن را پیدا کند.

برای مثال:

```
<script src="js/script.js"></script>
```

مسیر فایل باید با ساختار واقعی پروژه مطابقت داشته باشد.

### **اشتباه 4: استفاده هم‌زمان از src و کد داخلی**

کد نامناسب:

```
<script src="app.js">
    alert("Hello!");
</script>
```

وقتی ویژگی `src` وجود داشته باشد، کد داخل عنصر اجرا نمی‌شود.

روش صحیح:

```
<script src="app.js"></script>
```

یا:

```
<script>
    alert("Hello!");
</script>
```

### **اشتباه 5: اشتباه‌گرفتن async و defer**

این دو ویژگی رفتار یکسانی ندارند.

- `defer`: اجرای اسکریپت بعد از پردازش HTML و با حفظ ترتیب اسکریپت‌های Deferred.
    
- `async`: اجرای اسکریپت به محض آماده‌شدن فایل، بدون تضمین ترتیب.
    

### **اشتباه 6: استفاده از innerHTML برای ورودی غیرقابل اعتماد**

کد پرخطر:

```
element.innerHTML = userInput;
```

روش مناسب‌تر برای نمایش متن:

```
element.textContent = userInput;
```

### **اشتباه 7: فراموش‌کردن عنصر noscript**

در برخی وب‌سایت‌ها، غیرفعال‌بودن JavaScript باعث می‌شود کاربر متوجه نشود چرا قابلیت‌های سایت کار نمی‌کنند.

برای اطلاع‌رسانی می‌توان از `<noscript>` استفاده کرد.

## **12. نکات کلیدی (Key Notes)**

- JavaScript برای ایجاد رفتارهای تعاملی و پویا در صفحات وب استفاده می‌شود.
    
- عنصر `<script>` برای قرار دادن یا معرفی کد JavaScript در HTML کاربرد دارد.
    
- JavaScript را می‌توان به‌صورت داخلی یا خارجی استفاده کرد.
    
- برای معرفی فایل خارجی از ویژگی `src` استفاده می‌کنیم.
    
- `document.getElementById()` برای انتخاب عنصر با شناسه مشخص استفاده می‌شود.
    
- `innerHTML` محتوای HTML یک عنصر را تغییر می‌دهد.
    
- `textContent` برای تغییر محتوای متنی مناسب‌تر است.
    
- با `element.style` می‌توان خصوصیت‌های CSS را تغییر داد.
    
- JavaScript می‌تواند ویژگی‌های HTML مانند `src` را تغییر دهد.
    
- رویدادهایی مانند `click` امکان تعامل با کاربر را فراهم می‌کنند.
    
- `addEventListener()` روش مناسبی برای مدیریت رویدادها است.
    
- قرار دادن Script در انتهای `body` یکی از روش‌های جلوگیری از اجرای زودهنگام کد است.
    
- ویژگی `defer` اجرای فایل خارجی را تا پایان پردازش HTML به تعویق می‌اندازد.
    
- ویژگی `async` فایل را به محض آماده‌شدن اجرا می‌کند.
    
- عنصر `<noscript>` محتوای جایگزین برای زمانی فراهم می‌کند که JavaScript فعال نیست.
    
- برای نمایش ورودی غیرقابل اعتماد کاربر، استفاده از `textContent` معمولاً امن‌تر از `innerHTML` است.
    
- اطلاعات محرمانه نباید در کد JavaScript سمت کاربر قرار بگیرند.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|JavaScript|زبان برنامه‌نویسی وب|
|Script|اسکریپت|
|Client-Side|سمت کاربر|
|Server-Side|سمت سرور|
|Dynamic|پویا|
|Interactive|تعاملی|
|Internal Script|اسکریپت داخلی|
|External Script|اسکریپت خارجی|
|DOM|مدل شیءگرای سند|
|Element|عنصر|
|Attribute|ویژگی|
|Method|متد|
|Event|رویداد|
|Event Listener|شنونده رویداد|
|Function|تابع|
|innerHTML|محتوای HTML داخلی عنصر|
|textContent|محتوای متنی عنصر|
|getElementById|انتخاب عنصر با شناسه|
|addEventListener|افزودن شنونده رویداد|
|defer|به‌تعویق‌انداختن اجرای اسکریپت|
|async|اجرای ناهمگام اسکریپت|
|Module|ماژول|
|Fallback Content|محتوای جایگزین|
|Caching|ذخیره موقت|
|XSS|تزریق اسکریپت مخرب در صفحات وب|
|SRI|بررسی صحت منابع خارجی|
|Camel Case|شیوه نام‌گذاری با حروف بزرگ در میان کلمات|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1**

عنصر `<script>` چه کاربردی دارد؟

### **تمرین 2**

یک صفحه HTML بسازید که با اجرای JavaScript پیام `Hello World!` را نمایش دهد.

### **تمرین 3**

یک فایل JavaScript خارجی به نام `script.js` به صفحه HTML متصل کنید.

### **تمرین 4**

با استفاده از `getElementById()` متن یک پاراگراف را تغییر دهید.

### **تمرین 5**

یک پاراگراف با شناسه `demo` ایجاد کنید و با JavaScript رنگ آن را قرمز کنید.

### **تمرین 6**

با JavaScript اندازه فونت یک عنوان را به `30px` تغییر دهید.

### **تمرین 7**

یک تصویر ایجاد کنید و با JavaScript مقدار `src` آن را تغییر دهید.

### **تمرین 8**

یک دکمه بسازید که با کلیک روی آن متن یک پاراگراف تغییر کند.

### **تمرین 9**

تمرین قبل را با استفاده از `addEventListener()` پیاده‌سازی کنید.

### **تمرین 10**

تفاوت قرار دادن Script در `head` و انتهای `body` را توضیح دهید.

### **تمرین 11**

یک فایل خارجی JavaScript با ویژگی `defer` به صفحه متصل کنید.

### **تمرین 12**

تفاوت `async` و `defer` را با مثال توضیح دهید.

### **تمرین 13**

یک عنصر `<noscript>` ایجاد کنید که در صورت غیرفعال‌بودن JavaScript پیام مناسبی نمایش دهد.

### **تمرین 14**

یک صفحه بسازید که با کلیک روی دکمه، رنگ پس‌زمینه صفحه تغییر کند.

### **تمرین 15**

چرا استفاده از `textContent` برای نمایش ورودی کاربر معمولاً امن‌تر از `innerHTML` است؟

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ 1**

عنصر `<script>` برای قرار دادن کد JavaScript یا معرفی فایل JavaScript خارجی در سند HTML استفاده می‌شود.

### **پاسخ 2**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hello JavaScript</title>
</head>
<body>

    <script>
        alert("Hello World!");
    </script>

</body>
</html>
```

### **پاسخ 3**

ساختار پروژه:

```
project/
│
├── index.html
└── script.js
```

فایل HTML:

```
<script src="script.js"></script>
```

فایل JavaScript:

```
console.log("Hello from JavaScript!");
```

### **پاسخ 4**

```
<p id="demo">Original Text</p>

<script>
    document.getElementById("demo").textContent =
        "New Text";
</script>
```

### **پاسخ 5**

```
<p id="demo">Hello World!</p>

<script>
    document.getElementById("demo").style.color = "red";
</script>
```

### **پاسخ 6**

```
<h1 id="title">My Website</h1>

<script>
    document.getElementById("title").style.fontSize = "30px";
</script>
```

### **پاسخ 7**

```
<img
    id="myImage"
    src="image-1.jpg"
    alt="Example Image">

<script>
    document.getElementById("myImage").src = "image-2.jpg";
</script>
```

### **پاسخ 8**

```
<p id="demo">Original Text</p>

<button onclick="changeText()">Change Text</button>

<script>
    function changeText() {
        document.getElementById("demo").textContent =
            "Text Changed!";
    }
</script>
```

### **پاسخ 9**

```
<p id="demo">Original Text</p>

<button id="myButton">Change Text</button>

<script>
    document.getElementById("myButton")
        .addEventListener("click", function() {
            document.getElementById("demo").textContent =
                "Text Changed!";
        });
</script>
```

### **پاسخ 10**

- در `head` ممکن است Script قبل از ساخته‌شدن عناصر `body` اجرا شود.
    
- در انتهای `body` معمولاً عناصر HTML قبل از اجرای Script پردازش شده‌اند.
    

### **پاسخ 11**

```
<script src="script.js" defer></script>
```

### **پاسخ 12**

`defer` اسکریپت را بعد از پردازش HTML و با حفظ ترتیب اجرا می‌کند؛ اما `async` اسکریپت را به محض آماده‌شدن فایل اجرا می‌کند و ترتیب اجرا را تضمین نمی‌کند.

مثال:

```
<script src="first.js" defer></script>
<script src="second.js" defer></script>

<script src="analytics.js" async></script>
```

### **پاسخ 13**

```
<noscript>
    Please enable JavaScript to use this website.
</noscript>
```

### **پاسخ 14**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Change Background</title>
</head>
<body>

    <button id="changeColor">
        Change Background
    </button>

    <script>
        document.getElementById("changeColor")
            .addEventListener("click", function() {
                document.body.style.backgroundColor = "lightblue";
            });
    </script>

</body>
</html>
```

### **پاسخ 15**

زیرا `textContent` ورودی را به‌عنوان متن نمایش می‌دهد و آن را به‌عنوان HTML تفسیر نمی‌کند؛ در نتیجه خطر اجرای کدهای مخرب از طریق ورودی کاربر کاهش می‌یابد.

## **16. مینی‌پروژه (Mini Project)**

### **ساخت صفحه تعاملی تغییر ظاهر**

یک صفحه HTML بسازید که کاربر بتواند با استفاده از دکمه‌ها، ظاهر صفحه را تغییر دهد.

**الزامات پروژه:**

1. یک عنوان اصلی ایجاد کنید.
    
2. یک پاراگراف با متن اولیه قرار دهید.
    
3. یک دکمه برای تغییر متن پاراگراف بسازید.
    
4. یک دکمه برای تغییر رنگ متن ایجاد کنید.
    
5. یک دکمه برای تغییر رنگ پس‌زمینه صفحه بسازید.
    
6. یک تصویر در صفحه قرار دهید.
    
7. امکان تغییر تصویر با کلیک روی یک دکمه را فراهم کنید.
    
8. تمام رویدادها را با `addEventListener()` مدیریت کنید.
    
9. کد JavaScript را در فایل خارجی به نام `script.js` قرار دهید.
    
10. فایل JavaScript را با ویژگی `defer` به HTML متصل کنید.
    
11. کدهای HTML، CSS و JavaScript را از یکدیگر جدا نگه دارید.
    

ساختار پیشنهادی:

```
interactive-page/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    ├── image-1.jpg
    └── image-2.jpg
```

## **17. سوالات مصاحبه و مرور (Interview Questions)**

1. JavaScript چیست و چه کاربردی در HTML دارد؟
    
2. تفاوت HTML، CSS و JavaScript چیست؟
    
3. عنصر `<script>` چه وظیفه‌ای دارد؟
    
4. تفاوت Internal JavaScript و External JavaScript چیست؟
    
5. چگونه یک فایل JavaScript خارجی را به HTML متصل می‌کنیم؟
    
6. ویژگی `src` در Script چه کاربردی دارد؟
    
7. متد `document.getElementById()` چه کاری انجام می‌دهد؟
    
8. تفاوت `innerHTML` و `textContent` چیست؟
    
9. چگونه می‌توان با JavaScript محتوای یک عنصر HTML را تغییر داد؟
    
10. چگونه می‌توان خصوصیت‌های CSS را با JavaScript تغییر داد؟
    
11. چرا در JavaScript از `backgroundColor` به‌جای `background-color` استفاده می‌کنیم؟
    
12. چگونه می‌توان ویژگی `src` یک تصویر را تغییر داد؟
    
13. رویداد (Event) چیست؟
    
14. ویژگی `onclick` چه کاربردی دارد؟
    
15. تفاوت `onclick` و `addEventListener()` چیست؟
    
16. چرا اجرای زودهنگام JavaScript ممکن است باعث خطا شود؟
    
17. چرا قرار دادن Script در انتهای `body` می‌تواند مفید باشد؟
    
18. ویژگی `defer` چه کاری انجام می‌دهد؟
    
19. تفاوت `async` و `defer` چیست؟
    
20. آیا ترتیب اجرای چند Script دارای `async` تضمین شده است؟
    
21. عنصر `<noscript>` چه کاربردی دارد؟
    
22. چه زمانی محتوای داخل `<noscript>` نمایش داده می‌شود؟
    
23. ویژگی `type="module"` چه کاربردی دارد؟
    
24. ویژگی `integrity` چه نقشی در امنیت فایل‌های خارجی دارد؟
    
25. چرا استفاده از `innerHTML` برای ورودی غیرقابل اعتماد می‌تواند خطرناک باشد؟
    

## **18. خلاصه فصل (Summary)**

در این فصل با نحوه استفاده از JavaScript در HTML آشنا شدیم.

JavaScript به ما امکان می‌دهد صفحات وب را از حالت ثابت خارج کنیم و رفتارهای تعاملی به آن‌ها اضافه کنیم.

ساختار اصلی استفاده از JavaScript داخلی:

```
<script>
    console.log("Hello World!");
</script>
```

اتصال فایل خارجی:

```
<script src="script.js"></script>
```

تغییر محتوای HTML:

```
document.getElementById("demo").innerHTML =
    "Hello JavaScript!";
```

تغییر CSS:

```
document.getElementById("demo").style.color = "red";
```

تغییر ویژگی HTML:

```
document.getElementById("image").src = "picture.gif";
```

مدیریت رویداد:

```
document.getElementById("myButton")
    .addEventListener("click", function() {
        alert("Button Clicked!");
    });
```

تعویق اجرای فایل خارجی:

```
<script src="script.js" defer></script>
```

نمایش محتوای جایگزین:

```
<noscript>
    JavaScript is disabled!
</noscript>
```

همچنین با مفاهیم زیر آشنا شدیم:

- Internal و External JavaScript
    
- DOM و انتخاب عناصر
    
- تغییر محتوا، استایل و ویژگی‌های HTML
    
- Event و Event Listener
    
- ویژگی‌های `async` و `defer`
    
- عنصر `noscript`
    
- ماژول‌های JavaScript
    
- نکات امنیتی مانند XSS و استفاده صحیح از `textContent`
    

---