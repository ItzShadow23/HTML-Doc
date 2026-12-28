# **فصل 3: HTML Security — امنیت در HTML**

## **1. مقدمه**

امنیت (Security) یکی از مهم‌ترین موضوعات در توسعه وب است. یک وب‌سایت ممکن است اطلاعات کاربران، رمزهای عبور، اطلاعات شخصی و داده‌های حساس را دریافت و پردازش کند؛ بنابراین باید از روش‌های مناسب برای محافظت از این اطلاعات استفاده شود.

بخش زیادی از امنیت یک وب‌سایت در سمت سرور (Server-Side) مدیریت می‌شود؛ اما HTML و JavaScript نیز ابزارها و قابلیت‌هایی دارند که به افزایش امنیت صفحات کمک می‌کنند.

در این فصل با روش‌های مهم افزایش امنیت در صفحات HTML آشنا می‌شویم:

1. استفاده از HTTPS
    
2. نمایش امن متن ورودی کاربر
    
3. ایمن‌سازی لینک‌های خارجی
    
4. استفاده از Sandbox در Iframe
    
5. استفاده از Content Security Policy
    
6. ایمن‌سازی فرم‌ها و رمزهای عبور
    
7. اعتبارسنجی اطلاعات در سمت سرور
    

## **2. استفاده از HTTPS**

**HTTPS (HyperText Transfer Protocol Secure)** نسخه امن پروتکل HTTP است که ارتباط میان مرورگر و سرور را با استفاده از رمزنگاری محافظت می‌کند.

در یک وب‌سایت HTTPS، داده‌های منتقل‌شده میان کاربر و سرور با استفاده از TLS رمزنگاری می‌شوند.

### **2.1. تفاوت HTTP و HTTPS**

|ویژگی|HTTP|HTTPS|
|---|---|---|
|رمزنگاری ارتباط|ندارد|دارد|
|محافظت از محرمانگی اطلاعات|ندارد|دارد|
|محافظت از یکپارچگی داده‌ها|ندارد|دارد|
|احراز هویت سرور با گواهی TLS|ندارد|دارد|
|مناسب برای انتقال رمز عبور|خیر|بله|

در HTTP اطلاعات به‌صورت رمزنگاری‌نشده منتقل می‌شوند و امکان مشاهده یا تغییر آن‌ها در مسیر ارتباط وجود دارد.

در HTTPS:

- اطلاعات رمزنگاری می‌شوند.
    
- دست‌کاری داده‌ها در مسیر ارتباط قابل تشخیص است.
    
- مرورگر می‌تواند هویت سرور را با بررسی گواهی دیجیتال ارزیابی کند.
    

### **2.2. استفاده از HTTPS در لینک‌ها**

برای بارگذاری منابع خارجی باید تا حد امکان از آدرس HTTPS استفاده کنیم.

روش صحیح:

```
<a href="https://example.com">Visit Website</a>
```

برای تصاویر:

```
<img src="https://example.com/images/photo.jpg" alt="Sample Photo">
```

برای فایل‌های CSS:

```
<link rel="stylesheet" href="https://example.com/styles.css">
```

برای فایل‌های JavaScript:

```
<script src="https://example.com/script.js" defer></script>
```

### **2.3. Mixed Content چیست؟**

**Mixed Content** زمانی اتفاق می‌افتد که یک صفحه با HTTPS بارگذاری شود، اما بعضی از منابع آن از طریق HTTP دریافت شوند.

مثال:

```
<!DOCTYPE html>
<html>
<head>
    <title>Mixed Content</title>
</head>
<body>

    <h1>Secure Website</h1>

    <img src="http://example.com/image.jpg" alt="Image">

</body>
</html>
```

در این مثال:

- صفحه اصلی ممکن است با HTTPS بارگذاری شود.
    
- تصویر از طریق HTTP دریافت می‌شود.
    
- مرورگر ممکن است منبع ناامن را مسدود کند یا هشدار امنیتی نمایش دهد.
    

روش صحیح:

```
<img src="https://example.com/image.jpg" alt="Image">
```

### **2.4. نکات مهم HTTPS**

- تمام صفحات وب‌سایت باید از HTTPS استفاده کنند.
    
- فرم‌های ورود و ثبت‌نام باید اطلاعات را به آدرس HTTPS ارسال کنند.
    
- منابع خارجی مانند تصاویر، CSS و JavaScript باید از منابع امن دریافت شوند.
    
- استفاده از HTTPS به‌تنهایی تمام مشکلات امنیتی سایت را برطرف نمی‌کند.
    
- برای مدیریت صحیح HTTPS باید گواهی TLS معتبر روی سرور نصب شود.
    

**نکته حرفه‌ای:** قابلیت HSTS (HTTP Strict Transport Security) به مرورگر اعلام می‌کند که برای یک وب‌سایت باید از HTTPS استفاده کند.

## **3. نمایش امن متن ورودی کاربر**

یکی از مشکلات امنیتی رایج در وب‌سایت‌ها، نمایش ناامن اطلاعاتی است که کاربران وارد می‌کنند.

فرض کنید کاربر در یک فرم، نام خود را وارد می‌کند. اگر این اطلاعات مستقیماً با `innerHTML` به صفحه اضافه شوند، مرورگر ممکن است آن‌ها را به‌عنوان کد HTML تفسیر کند.

این موضوع می‌تواند باعث آسیب‌پذیری XSS شود.

### **3.1. مفهوم XSS چیست؟**

**XSS (Cross-Site Scripting)** نوعی آسیب‌پذیری امنیتی است که در آن مهاجم می‌تواند کد مخرب، معمولاً JavaScript، را در صفحه‌ای اجرا کند که کاربران دیگر به آن مراجعه می‌کنند.

برای مثال، مهاجم ممکن است کدی را در یک فرم یا بخش نظرات وارد کند و در صورت نمایش ناامن آن، کد در مرورگر کاربران دیگر اجرا شود.

### **3.2. استفاده ناامن از innerHTML**

مثال:

```
<input type="text" id="name">

<button onclick="showName()">Show</button>

<p id="result"></p>

<script>
function showName() {
    const name = document.getElementById("name").value;

    document.getElementById("result").innerHTML = name;
}
</script>
```

اگر کاربر مقدار زیر را وارد کند:

```
<b>Maria</b>
```

مرورگر آن را به‌عنوان تگ HTML تفسیر می‌کند و کلمه Maria را به‌صورت ضخیم نمایش می‌دهد.

مشکل زمانی جدی‌تر می‌شود که ورودی شامل کد مخرب باشد.

### **3.3. استفاده از textContent**

برای نمایش متن ساده کاربران، بهتر است از `textContent` استفاده کنیم.

مثال:

```
<input type="text" id="name">

<button onclick="showName()">Show</button>

<p id="result"></p>

<script>
function showName() {
    const name = document.getElementById("name").value;

    document.getElementById("result").textContent = name;
}
</script>
```

اگر کاربر مقدار زیر را وارد کند:

```
<b>Maria</b>
```

مرورگر دقیقاً همین متن را نمایش می‌دهد:

```
<b>Maria</b>
```

تگ HTML اجرا یا تفسیر نمی‌شود.

### **3.4. تفاوت innerHTML و textContent**

|ویژگی|innerHTML|textContent|
|---|---|---|
|خواندن محتوای داخلی|بله|بله|
|تغییر محتوای داخلی|بله|بله|
|تفسیر HTML|بله|خیر|
|نمایش متن ساده|بله|بله|
|مناسب برای داده کنترل‌نشده کاربر|خیر|معمولاً بله|
|احتمال ایجاد XSS در صورت استفاده ناامن|دارد|برای متن ساده، ندارد|

### **3.5. مثال مقایسه‌ای**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Safe User Input</title>
</head>
<body>

    <input type="text" id="userInput" value="<b>Maria</b>">

    <button onclick="show()">Show</button>

    <h3>Using innerHTML:</h3>
    <p id="htmlResult"></p>

    <h3>Using textContent:</h3>
    <p id="textResult"></p>

    <script>
        function show() {
            const value = document.getElementById("userInput").value;

            document.getElementById("htmlResult").innerHTML = value;

            document.getElementById("textResult").textContent = value;
        }
    </script>

</body>
</html>
```

نتیجه:

- در بخش اول، `Maria` به‌صورت ضخیم نمایش داده می‌شود.
    
- در بخش دوم، `<b>Maria</b>` به‌صورت متن عادی نمایش داده می‌شود.
    

### **3.6. استفاده از createElement برای ساخت HTML امن**

اگر بخواهیم علاوه بر متن، عناصر HTML نیز ایجاد کنیم، می‌توانیم از متدهای DOM استفاده کنیم.

```
const result = document.getElementById("result");

const paragraph = document.createElement("p");

paragraph.textContent = userInput;

result.appendChild(paragraph);
```

در این روش:

- ساختار HTML با JavaScript ایجاد می‌شود.
    
- متن کاربر با `textContent` قرار می‌گیرد.
    
- مرورگر متن را به‌عنوان کد اجرایی HTML تفسیر نمی‌کند.
    

**نکته امنیتی:** اگر واقعاً نیاز به نمایش HTML واردشده توسط کاربر دارید، باید از یک HTML Sanitizer معتبر و پیکربندی‌شده استفاده کنید. `textContent` جایگزین مناسبی برای نمایش متن ساده است، نه برای تمام سناریوهای نمایش HTML.

## **4. ایمن‌سازی لینک‌های خارجی**

در HTML، ویژگی `target="_blank"` باعث می‌شود لینک در یک تب یا پنجره جدید مرورگر باز شود.

مثال:

```
<a href="https://example.com" target="_blank">
    Visit Example
</a>
```

اما در برخی شرایط، صفحه مقصد می‌تواند از طریق ویژگی `window.opener` به صفحه بازکننده دسترسی داشته باشد.

این موضوع ممکن است زمینه حمله‌ای به نام **Reverse Tabnabbing** را فراهم کند.

### **4.1. Reverse Tabnabbing چیست؟**

Reverse Tabnabbing نوعی حمله است که در آن صفحه‌ای که از طریق یک لینک در تب جدید باز شده، تلاش می‌کند صفحه اصلی را به یک آدرس دیگر هدایت کند.

برای مثال:

1. کاربر وارد وب‌سایت A می‌شود.
    
2. روی لینکی کلیک می‌کند که وب‌سایت B را در تب جدید باز می‌کند.
    
3. وب‌سایت B از طریق `window.opener` به صفحه A دسترسی پیدا می‌کند.
    
4. در شرایط آسیب‌پذیر، صفحه A به یک صفحه جعلی هدایت می‌شود.
    

### **4.2. استفاده از rel="noopener"**

برای جلوگیری از دسترسی صفحه جدید به `window.opener` می‌توان از `rel="noopener"` استفاده کرد.

مثال:

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener">
    Visit Example
</a>
```

در این حالت صفحه مقصد نمی‌تواند از طریق `window.opener` به صفحه بازکننده دسترسی داشته باشد.

### **4.3. ویژگی rel="noreferrer"**

ویژگی `noreferrer` علاوه بر جلوگیری از دسترسی به `window.opener`، اطلاعات Referrer را نیز به مقصد ارسال نمی‌کند.

مثال:

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer">
    Visit Example
</a>
```

### **4.4. مقایسه noopener و noreferrer**

|ویژگی|noopener|noreferrer|
|---|---|---|
|جلوگیری از دسترسی به window.opener|بله|بله|
|جلوگیری از ارسال Referrer|خیر|بله|
|کاربرد اصلی|جداسازی صفحه جدید از صفحه بازکننده|جداسازی و حفظ حریم خصوصی Referrer|

**نکته:** در مرورگرهای جدید، استفاده از `target="_blank"` معمولاً به‌صورت ضمنی رفتار `noopener` را دارد؛ بااین‌حال نوشتن صریح آن برای سازگاری و خوانایی کد همچنان روش مناسبی است.

### **4.5. ویژگی rel="nofollow"**

ویژگی `nofollow` بیشتر در زمینه SEO کاربرد دارد و به موتورهای جست‌وجو اعلام می‌کند که نباید رابطه تأییدشده‌ای میان صفحه فعلی و لینک مقصد در نظر بگیرند.

```
<a
    href="https://example.com"
    rel="nofollow">
    External Link
</a>
```

این ویژگی جایگزین `noopener` نیست.

## **5. استفاده از Sandbox در Iframe**

عنصر `<iframe>` برای نمایش یک صفحه وب دیگر درون صفحه فعلی استفاده می‌شود.

مثال:

```
<iframe
    src="https://example.com"
    width="600"
    height="400">
</iframe>
```

اما زمانی که محتوای یک وب‌سایت خارجی را نمایش می‌دهیم، ممکن است آن محتوا شامل اسکریپت‌ها یا رفتارهای ناخواسته باشد.

برای محدود کردن قابلیت‌های Iframe از ویژگی `sandbox` استفاده می‌کنیم.

### **5.1. ویژگی sandbox چیست؟**

ویژگی `sandbox` مجموعه‌ای از محدودیت‌های امنیتی را برای محتوای داخل Iframe اعمال می‌کند.

مثال:

```
<iframe
    src="https://example.com"
    sandbox>
</iframe>
```

با استفاده از این ویژگی بدون مقدار، محدودیت‌های سخت‌گیرانه‌ای اعمال می‌شود.

به‌طور پیش‌فرض:

- اجرای JavaScript محدود می‌شود.
    
- ارسال فرم‌ها محدود می‌شود.
    
- باز کردن پنجره‌های جدید محدود می‌شود.
    
- برخی قابلیت‌های دیگر مرورگر نیز محدود می‌شوند.
    

### **5.2. مثال با srcdoc**

ویژگی `srcdoc` اجازه می‌دهد محتوای HTML یک Iframe را مستقیماً درون Attribute قرار دهیم.

```
<iframe
    srcdoc="
        <h2>Hello</h2>
        <p>This is iframe content.</p>
    ">
</iframe>
```

در این مثال، نیازی به بارگذاری یک فایل HTML خارجی نیست.

### **5.3. مثال اجرای Script در Iframe**

```
<iframe
    srcdoc="
        <p id='message'>No script</p>

        <script>
            document.getElementById('message').textContent =
                'The script ran';
        </script>
    ">
</iframe>
```

در این مثال، JavaScript داخل Iframe اجرا می‌شود.

### **5.4. مثال با Sandbox**

```
<iframe
    sandbox
    srcdoc="
        <p id='message'>No script</p>

        <script>
            document.getElementById('message').textContent =
                'The script ran';
        </script>
    ">
</iframe>
```

در این حالت، اجرای Script مسدود می‌شود و متن اولیه باقی می‌ماند.

### **5.5. Sandbox Tokens**

گاهی لازم است بخشی از قابلیت‌های Iframe را فعال کنیم.

برای این کار از Tokenهای مختلف استفاده می‌شود.

|Token|کاربرد|
|---|---|
|`allow-scripts`|اجازه اجرای JavaScript|
|`allow-forms`|اجازه ارسال فرم|
|`allow-popups`|اجازه باز کردن Popup|
|`allow-downloads`|اجازه دانلود فایل|
|`allow-modals`|اجازه نمایش پنجره‌های Modal|
|`allow-same-origin`|حفظ Origin واقعی محتوای Iframe|
|`allow-popups-to-escape-sandbox`|اجازه ایجاد Popupهایی که محدودیت Sandbox را به ارث نبرند|
|`allow-top-navigation`|اجازه هدایت صفحه اصلی|
|`allow-top-navigation-by-user-activation`|اجازه هدایت صفحه اصلی در اثر تعامل کاربر|

### **5.6. ترکیب چند Token**

```
<iframe
    src="https://example.com"
    sandbox="allow-scripts allow-forms">
</iframe>
```

در این مثال:

- JavaScript اجازه اجرا دارد.
    
- فرم‌ها اجازه ارسال دارند.
    
- سایر محدودیت‌های Sandbox همچنان برقرار هستند.
    

### **5.7. هشدار امنیتی درباره allow-scripts و allow-same-origin**

ترکیب این دو Token برای محتوای هم‌مبدأ (Same-Origin) با صفحه والد می‌تواند خطرناک باشد.

```
<iframe
    src="https://example.com"
    sandbox="allow-scripts allow-same-origin">
</iframe>
```

اگر محتوای Iframe و صفحه والد از یک Origin باشند، اسکریپت داخل Iframe ممکن است بتواند محدودیت Sandbox را تضعیف کند.

بنابراین:

- فقط Tokenهای ضروری را فعال کنید.
    
- محتوای غیرقابل اعتماد را در Origin جداگانه میزبانی کنید.
    
- از فعال کردن بی‌دلیل `allow-same-origin` و `allow-scripts` به‌صورت هم‌زمان خودداری کنید.
    

## **6. Content Security Policy (CSP)**

**Content Security Policy (CSP)** یا سیاست امنیت محتوا، یک لایه امنیتی است که به مرورگر اعلام می‌کند چه منابعی اجازه بارگذاری یا اجرا در صفحه را دارند.

CSP به کاهش خطر حملاتی مانند XSS کمک می‌کند.

برای مثال، می‌توان مشخص کرد:

- JavaScript فقط از چه منابعی بارگذاری شود.
    
- CSS فقط از چه منابعی دریافت شود.
    
- تصاویر از چه دامنه‌هایی بارگذاری شوند.
    
- منابع داخل Iframe از کجا دریافت شوند.
    
- فرم‌ها به چه مقصدهایی ارسال شوند.
    

### **6.1. تعریف CSP با Meta Tag**

یکی از روش‌های تعریف CSP استفاده از عنصر `<meta>` در بخش `<head>` است.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta
        http-equiv="Content-Security-Policy"
        content="script-src 'self'">

    <title>CSP Example</title>
</head>
<body>

    <h1>Content Security Policy</h1>

</body>
</html>
```

در این مثال:

```
script-src 'self'
```

یعنی مرورگر اجازه دارد Scriptها را از همان Origin صفحه دریافت کند.

### **6.2. مفهوم self در CSP**

کلمه کلیدی `'self'` به Origin فعلی صفحه اشاره می‌کند.

Origin از 3 بخش تشکیل می‌شود:

- Protocol
    
- Host
    
- Port
    

برای مثال:

```
https://example.com:443
```

این آدرس دارای:

- Protocol: `https`
    
- Host: `example.com`
    
- Port: `443`
    

### **6.3. دستورات مهم CSP**

|Directive|کاربرد|
|---|---|
|`default-src`|منبع پیش‌فرض برای بسیاری از منابع|
|`script-src`|منابع مجاز JavaScript|
|`style-src`|منابع مجاز CSS|
|`img-src`|منابع مجاز تصاویر|
|`font-src`|منابع مجاز فونت‌ها|
|`connect-src`|منابع مجاز ارتباطات شبکه|
|`media-src`|منابع مجاز صوت و ویدئو|
|`frame-src`|منابع مجاز Iframe|
|`object-src`|منابع مجاز Object و Embed|
|`form-action`|مقصدهای مجاز ارسال فرم|
|`base-uri`|محدود کردن آدرس پایه سند|
|`frame-ancestors`|مشخص کردن سایت‌های مجاز برای قرار دادن صفحه در Frame|

### **6.4. محدود کردن منابع با default-src**

```
<meta
    http-equiv="Content-Security-Policy"
    content="default-src 'self'">
```

این سیاست بسیاری از منابع را به Origin فعلی محدود می‌کند.

### **6.5. محدود کردن Scriptها**

```
<meta
    http-equiv="Content-Security-Policy"
    content="script-src 'self'">
```

در این حالت Scriptهای خارجی از Originهای دیگر مسدود می‌شوند.

همچنین Scriptهای Inline معمولی نیز مسدود خواهند شد.

مثال:

```
<script>
    alert("Hello");
</script>
```

با سیاست بالا، این Script Inline اجرا نمی‌شود؛ مگر اینکه اجازه مشخصی مانند Nonce یا Hash برای آن تعریف شده باشد.

### **6.6. اجازه دادن به منابع مشخص**

فرض کنید بخواهیم JavaScript از Origin فعلی و یک دامنه مشخص بارگذاری شود.

```
<meta
    http-equiv="Content-Security-Policy"
    content="script-src 'self' https://cdn.example.com">
```

در این حالت:

- Scriptهای Origin فعلی مجاز هستند.
    
- Scriptهای `cdn.example.com` مجاز هستند.
    
- سایر منابع غیرمجاز مسدود می‌شوند.
    

### **6.7. استفاده از Nonce**

Nonce یک مقدار تصادفی و غیرقابل پیش‌بینی است که سرور برای اجازه اجرای Script یا Style مشخص تولید می‌کند.

مثال مفهومی:

```
<meta
    http-equiv="Content-Security-Policy"
    content="script-src 'nonce-randomValue123'">

<script nonce="randomValue123">
    console.log("Allowed Script");
</script>
```

در پیاده‌سازی واقعی:

- مقدار Nonce باید توسط سرور تولید شود.
    
- مقدار آن باید برای هر پاسخ HTML جدید و به‌اندازه کافی تصادفی باشد.
    
- مقدار Nonce در Header مربوط به CSP و Attribute عنصر Script باید یکسان باشد.
    

**نکته مهم:** در پروژه واقعی نباید Nonce ثابت و قابل پیش‌بینی مانند مثال آموزشی استفاده شود.

### **6.8. استفاده از CSP در Header سرور**

روش پیشنهادی برای پیاده‌سازی CSP، ارسال آن از طریق HTTP Response Header است.

نمونه Header:

```
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'
```

این روش نسبت به Meta Tag امکانات کامل‌تری دارد.

برای مثال، Directiveهایی مانند `frame-ancestors` را نمی‌توان با Meta Tag اعمال کرد.

### **6.9. حالت Report-Only**

برای آزمایش سیاست امنیتی بدون مسدود کردن منابع می‌توان از Header زیر استفاده کرد:

```
Content-Security-Policy-Report-Only: default-src 'self'
```

در این حالت مرورگر نقض سیاست را گزارش می‌کند، اما منابع را صرفاً به دلیل این سیاست مسدود نمی‌کند.

این قابلیت برای آزمایش CSP پیش از اجرای واقعی آن کاربرد دارد.

## **7. ایمن‌سازی فرم‌ها و رمزهای عبور**

فرم‌های HTML معمولاً برای دریافت اطلاعات مهم کاربران استفاده می‌شوند.

برای مثال:

- نام کاربری
    
- رمز عبور
    
- آدرس ایمیل
    
- شماره تلفن
    
- اطلاعات ثبت‌نام
    

بنابراین فرم‌ها باید با رعایت اصول امنیتی طراحی شوند.

### **7.1. استفاده از type="password"**

برای فیلد رمز عبور باید از نوع `password` استفاده کنیم.

```
<label for="password">Password:</label>

<input
    type="password"
    id="password"
    name="password">
```

این نوع ورودی باعث می‌شود مقدار رمز عبور هنگام تایپ به‌صورت کاراکترهای مخفی نمایش داده شود.

نکته: مخفی شدن کاراکترها به معنی رمزنگاری اطلاعات نیست.

### **7.2. استفاده از method="post"**

برای ارسال اطلاعات حساس فرم باید معمولاً از متد POST استفاده کنیم.

```
<form action="/login" method="post">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username">

    <label for="password">Password:</label>

    <input
        type="password"
        id="password"
        name="password">

    <button type="submit">Login</button>

</form>
```

تفاوت GET و POST:

|ویژگی|GET|POST|
|---|---|---|
|محل معمول انتقال داده|URL|بدنه درخواست|
|نمایش اطلاعات در URL|معمولاً بله|خیر|
|مناسب برای جست‌وجو|بله|معمولاً خیر|
|مناسب برای ارسال رمز عبور|خیر|بله، همراه HTTPS|
|امکان ارسال داده‌های حجیم|محدودتر|مناسب‌تر|

**نکته بسیار مهم:** استفاده از POST به‌تنهایی اطلاعات را رمزنگاری نمی‌کند. برای محافظت از اطلاعات باید از HTTPS استفاده شود.

### **7.3. استفاده از HTTPS در Action فرم**

مثال:

```
<form
    action="https://example.com/login"
    method="post">

    <label for="password">Password:</label>

    <input
        type="password"
        id="password"
        name="password"
        required>

    <button type="submit">Login</button>

</form>
```

در این مثال، فرم اطلاعات را به یک مقصد HTTPS ارسال می‌کند.

### **7.4. استفاده از autocomplete**

ویژگی `autocomplete` به مرورگر کمک می‌کند نوع اطلاعات ورودی را تشخیص دهد.

مثال:

```
<form action="/login" method="post">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        autocomplete="username">

    <label for="password">Password:</label>

    <input
        type="password"
        id="password"
        name="password"
        autocomplete="current-password">

    <button type="submit">Login</button>

</form>
```

مقادیر پرکاربرد:

|مقدار|کاربرد|
|---|---|
|`username`|نام کاربری|
|`current-password`|رمز عبور فعلی|
|`new-password`|رمز عبور جدید|
|`email`|آدرس ایمیل|
|`name`|نام کامل|
|`tel`|شماره تلفن|
|`one-time-code`|کد یک‌بارمصرف|

### **7.5. استفاده از required**

ویژگی `required` مشخص می‌کند که کاربر باید قبل از ارسال فرم، مقدار آن فیلد را وارد کند.

```
<input
    type="password"
    name="password"
    required>
```

اگر فیلد خالی باشد، مرورگر از ارسال فرم جلوگیری می‌کند.

اما `required` یک ابزار امنیتی سمت سرور نیست.

### **7.6. مثال کامل فرم ورود**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Secure Login</title>
</head>
<body>

    <h1>Login</h1>

    <form action="https://example.com/login" method="post">

        <label for="username">Username:</label>

        <input
            type="text"
            id="username"
            name="username"
            autocomplete="username"
            required>

        <br><br>

        <label for="password">Password:</label>

        <input
            type="password"
            id="password"
            name="password"
            autocomplete="current-password"
            required>

        <br><br>

        <button type="submit">Login</button>

    </form>

</body>
</html>
```

## **8. اعتبارسنجی سمت کلاینت و سمت سرور**

یکی از مهم‌ترین نکات امنیتی این است که اعتبارسنجی HTML به‌تنهایی برای محافظت از وب‌سایت کافی نیست.

### **8.1. Client-Side Validation**

اعتبارسنجی سمت کلاینت در مرورگر کاربر انجام می‌شود.

مثال:

```
<form>
    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        required>

    <button type="submit">Submit</button>
</form>
```

در این مثال:

- `type="email"` قالب کلی ایمیل را بررسی می‌کند.
    
- `required` خالی نبودن فیلد را بررسی می‌کند.
    
- مرورگر پیش از ارسال فرم اعتبارسنجی اولیه را انجام می‌دهد.
    

### **8.2. Server-Side Validation**

اعتبارسنجی سمت سرور پس از دریافت اطلاعات از مرورگر انجام می‌شود.

سرور باید تمام اطلاعات را مجدداً بررسی کند؛ زیرا کاربر می‌تواند محدودیت‌های HTML و JavaScript را دور بزند.

برای مثال، کاربر می‌تواند:

- Attribute مربوط به `required` را حذف کند.
    
- مقدار فیلد را با ابزارهای توسعه‌دهنده تغییر دهد.
    
- مستقیماً یک درخواست HTTP ارسال کند.
    
- JavaScript صفحه را غیرفعال کند.
    

### **8.3. مقایسه Client-Side و Server-Side**

|ویژگی|Client-Side|Server-Side|
|---|---|---|
|محل اجرا|مرورگر|سرور|
|هدف اصلی|بهبود تجربه کاربر|کنترل و امنیت داده|
|سرعت پاسخ|معمولاً سریع‌تر|وابسته به درخواست شبکه|
|امکان دور زدن|دارد|باید به‌درستی پیاده‌سازی شود|
|مناسب برای کنترل امنیتی نهایی|خیر|بله|

### **8.4. نمونه اعتبارسنجی در JavaScript**

```
<form id="registerForm">

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        required>

    <button type="submit">Register</button>

</form>

<script>
document.getElementById("registerForm").addEventListener("submit", function(event) {

    const email = document.getElementById("email").value;

    if (email.trim() === "") {
        event.preventDefault();

        alert("Email is required.");
    }

});
</script>
```

این کد یک بررسی اولیه در مرورگر انجام می‌دهد؛ اما سرور نیز باید ایمیل را مستقلاً اعتبارسنجی کند.

### **8.5. نکات امنیتی سمت سرور**

در سمت سرور باید موارد زیر رعایت شوند:

- اعتبارسنجی تمام ورودی‌ها
    
- محدود کردن طول داده‌ها
    
- بررسی نوع داده‌ها
    
- جلوگیری از SQL Injection
    
- جلوگیری از XSS
    
- استفاده از Prepared Statements برای پایگاه داده
    
- ذخیره امن رمزهای عبور با الگوریتم‌های مناسب Hashing
    
- مدیریت صحیح نشست‌های کاربری (Sessions)
    
- کنترل سطح دسترسی کاربران
    

## **9. سایر نکات امنیتی مهم در HTML**

### **9.1. استفاده از rel="noopener noreferrer" برای لینک خارجی**

```
<a
    href="https://external-site.com"
    target="_blank"
    rel="noopener noreferrer">
    External Website
</a>
```

این روش از دسترسی صفحه جدید به صفحه بازکننده جلوگیری می‌کند و Referrer را نیز ارسال نمی‌کند.

### **9.2. استفاده از Referrer Policy**

ویژگی `referrerpolicy` مشخص می‌کند چه اطلاعاتی از آدرس صفحه فعلی هنگام درخواست منابع یا دنبال کردن لینک‌ها ارسال شود.

مثال:

```
<a
    href="https://example.com"
    referrerpolicy="no-referrer">
    Visit Website
</a>
```

مقادیر پرکاربرد:

|مقدار|کاربرد|
|---|---|
|`no-referrer`|ارسال نکردن اطلاعات Referrer|
|`origin`|ارسال فقط Origin|
|`same-origin`|ارسال Referrer فقط برای درخواست‌های هم‌مبدأ|
|`strict-origin`|ارسال Origin در شرایط امن|
|`strict-origin-when-cross-origin`|ارسال URL کامل برای درخواست هم‌مبدأ و Origin برای درخواست بین‌مبدأ امن|

همچنین می‌توان سیاست کلی را در سطح صفحه تنظیم کرد:

```
<meta name="referrer" content="strict-origin-when-cross-origin">
```

### **9.3. استفاده از rel="noopener" برای لینک‌های جدید**

برای لینک‌هایی که با `target="_blank"` باز می‌شوند، بهتر است رفتار جداسازی صفحه جدید را صریحاً مشخص کنیم.

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener">
    Open New Tab
</a>
```

### **9.4. جلوگیری از بارگذاری منابع ناامن**

در یک صفحه HTTPS از منابع HTTP استفاده نکنید.

نمونه نامناسب:

```
<script src="http://example.com/app.js"></script>
```

نمونه مناسب:

```
<script src="https://example.com/app.js"></script>
```

## **10. اشتباهات رایج در امنیت HTML**

### **اشتباه 1: استفاده از innerHTML برای ورودی کاربر**

روش ناامن:

```
result.innerHTML = userInput;
```

روش مناسب برای نمایش متن:

```
result.textContent = userInput;
```

### **اشتباه 2: تصور اینکه type="password" رمز عبور را رمزنگاری می‌کند**

```
<input type="password" name="password">
```

این Attribute فقط نحوه نمایش مقدار در مرورگر را تغییر می‌دهد.

برای انتقال امن رمز عبور باید از HTTPS استفاده شود.

### **اشتباه 3: تصور اینکه POST اطلاعات را رمزنگاری می‌کند**

```
<form action="/login" method="post">
```

POST اطلاعات را در بدنه درخواست قرار می‌دهد، اما رمزنگاری انجام نمی‌دهد.

روش صحیح، استفاده از POST همراه HTTPS است.

### **اشتباه 4: اعتماد کامل به required**

```
<input type="email" required>
```

کاربر می‌تواند محدودیت‌های HTML را دور بزند.

سرور باید اطلاعات را مجدداً اعتبارسنجی کند.

### **اشتباه 5: استفاده از Iframe بدون Sandbox برای محتوای غیرقابل اعتماد**

روش پرخطر:

```
<iframe src="https://untrusted.example.com"></iframe>
```

روش محدودتر:

```
<iframe
    src="https://untrusted.example.com"
    sandbox>
</iframe>
```

البته Sandbox باید با توجه به نیاز واقعی کامپوننت تنظیم شود.

### **اشتباه 6: استفاده از target="_blank" بدون توجه به امنیت**

روش پیشنهادی:

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer">
    Open Website
</a>
```

### **اشتباه 7: تصور اینکه CSP به‌تنهایی تمام حملات را متوقف می‌کند**

CSP یک لایه دفاعی مهم است، اما جایگزین موارد زیر نیست:

- اعتبارسنجی ورودی
    
- پاک‌سازی داده‌های HTML
    
- کنترل دسترسی
    
- مدیریت امن نشست
    
- استفاده از HTTPS
    

## **11. واژه‌نامه تخصصی**

|اصطلاح|معادل و توضیح|
|---|---|
|Security|امنیت|
|HTTPS|پروتکل امن انتقال ابرمتن|
|HTTP|پروتکل انتقال ابرمتن|
|TLS|پروتکل امنیت لایه انتقال|
|Encryption|رمزنگاری|
|Mixed Content|محتوای ترکیبی ناامن|
|XSS|تزریق اسکریپت بین‌سایتی|
|Cross-Site Scripting|اجرای کد مخرب در صفحات وب|
|Sanitization|پاک‌سازی داده|
|innerHTML|ویژگی مدیریت HTML داخلی|
|textContent|ویژگی مدیریت محتوای متنی|
|Reverse Tabnabbing|حمله هدایت تب بازکننده|
|noopener|قطع دسترسی صفحه جدید به opener|
|noreferrer|جلوگیری از ارسال Referrer|
|Iframe|قاب داخلی برای نمایش صفحه دیگر|
|Sandbox|محیط محدودشده|
|CSP|سیاست امنیت محتوا|
|Content Security Policy|سیاست کنترل منابع مجاز|
|Nonce|مقدار تصادفی یک‌بارمصرف|
|Referrer|اطلاعات صفحه ارجاع‌دهنده|
|Client-Side|سمت کاربر|
|Server-Side|سمت سرور|
|Validation|اعتبارسنجی|
|Authentication|احراز هویت|
|Authorization|مجوزدهی|
|SQL Injection|تزریق دستورات SQL|
|Password Hashing|هش کردن رمز عبور|
|Session|نشست کاربری|
|Same-Origin|هم‌مبدأ|
|Cross-Origin|بین‌مبدأ|

## **12. تمرین‌ها**

### **تمرین 1: نمایش امن نام کاربر**

یک ورودی و یک دکمه ایجاد کنید. با کلیک روی دکمه، مقدار ورودی با روش امن در یک پاراگراف نمایش داده شود.

**پاسخ:**

```
<input type="text" id="username">

<button id="showButton">Show</button>

<p id="result"></p>

<script>
document.getElementById("showButton").addEventListener("click", function() {

    const username = document.getElementById("username").value;

    document.getElementById("result").textContent = username;

});
</script>
```

### **تمرین 2: ایجاد لینک امن خارجی**

یک لینک ایجاد کنید که در تب جدید باز شود و امکان دسترسی به صفحه بازکننده را نداشته باشد.

**پاسخ:**

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener">
    Visit Example
</a>
```

### **تمرین 3: استفاده از Sandbox**

یک Iframe ایجاد کنید که محتوای HTML مشخصی را نمایش دهد، اما اجازه اجرای JavaScript نداشته باشد.

**پاسخ:**

```
<iframe
    sandbox
    srcdoc="
        <h2>Sandbox Example</h2>
        <p>This is a restricted page.</p>
        <script>
            alert('Hello');
        </script>
    ">
</iframe>
```

### **تمرین 4: تنظیم CSP**

یک سیاست امنیتی ایجاد کنید که Scriptها فقط از Origin فعلی بارگذاری شوند.

**پاسخ:**

```
<head>
    <meta
        http-equiv="Content-Security-Policy"
        content="script-src 'self'">
</head>
```

### **تمرین 5: ساخت فرم ورود امن‌تر**

فرمی ایجاد کنید که نام کاربری و رمز عبور را با POST به یک آدرس HTTPS ارسال کند.

**پاسخ:**

```
<form
    action="https://example.com/login"
    method="post">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        autocomplete="username"
        required>

    <label for="password">Password:</label>

    <input
        type="password"
        id="password"
        name="password"
        autocomplete="current-password"
        required>

    <button type="submit">Login</button>

</form>
```

### **تمرین 6: تشخیص روش ناامن**

کد زیر را بررسی کنید و مشکل امنیتی آن را توضیح دهید.

```
const message = document.getElementById("message");

const userInput = document.getElementById("input").value;

message.innerHTML = userInput;
```

**پاسخ:**

مشکل این کد استفاده از `innerHTML` برای نمایش ورودی کنترل‌نشده کاربر است. این کار ممکن است باعث آسیب‌پذیری XSS شود.

روش اصلاح‌شده:

```
const message = document.getElementById("message");

const userInput = document.getElementById("input").value;

message.textContent = userInput;
```

## **13. Mini Project — ساخت فرم ورود با رعایت اصول امنیتی**

### **هدف پروژه**

یک فرم ورود ایجاد می‌کنیم که چند اصل امنیتی مهم را رعایت کند:

- استفاده از HTTPS در مقصد فرم
    
- استفاده از POST
    
- مخفی کردن رمز عبور
    
- استفاده از Required
    
- استفاده از Autocomplete
    
- نمایش پیام‌ها با `textContent`
    
- استفاده از CSP برای محدود کردن منابع
    

### **کد کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta
        http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';">

    <title>Secure Login Form</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 400px;
            margin: 50px auto;
            padding: 20px;
        }

        input {
            display: block;
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            box-sizing: border-box;
        }

        button {
            padding: 10px 20px;
            cursor: pointer;
        }

        #message {
            margin-top: 15px;
        }
    </style>
</head>
<body>

    <h1>Login</h1>

    <form
        id="loginForm"
        action="https://example.com/login"
        method="post">

        <label for="username">Username:</label>

        <input
            type="text"
            id="username"
            name="username"
            autocomplete="username"
            required>

        <label for="password">Password:</label>

        <input
            type="password"
            id="password"
            name="password"
            autocomplete="current-password"
            required>

        <button type="submit">Login</button>

    </form>

    <p id="message"></p>

    <script>
        const form = document.getElementById("loginForm");

        const message = document.getElementById("message");

        form.addEventListener("submit", function(event) {

            const username = document.getElementById("username").value.trim();

            const password = document.getElementById("password").value;

            if (username === "" || password === "") {

                event.preventDefault();

                message.textContent = "Please complete all fields.";

                return;
            }

            message.textContent = "Form is ready to submit.";

        });
    </script>

</body>
</html>
```

### **تحلیل پروژه**

|بخش|کاربرد|
|---|---|
|`method="post"`|ارسال داده‌ها در بدنه درخواست|
|`action="https://..."`|ارسال اطلاعات به مقصد امن|
|`type="password"`|مخفی کردن نمایش رمز|
|`autocomplete`|کمک به مدیریت امن اطلاعات ورود|
|`required`|جلوگیری از ارسال فیلد خالی در مرورگر|
|`textContent`|نمایش امن پیام|
|CSP|محدود کردن منابع مجاز|
|`preventDefault()`|جلوگیری از ارسال فرم در صورت نامعتبر بودن داده|

**نکته مهم درباره پروژه:** این نمونه آموزشی است. در پروژه واقعی، برای جلوگیری از ارسال اطلاعات به سرور غیرواقعی باید مقصد فرم را با آدرس واقعی Backend جایگزین کنید. همچنین CSP باید متناسب با معماری پروژه تنظیم شود. استفاده از `'unsafe-inline'` در سیاست Script امنیت CSP را کاهش می‌دهد؛ بهتر است در پروژه واقعی از فایل خارجی، Nonce یا Hash استفاده شود.

### **چالش‌های توسعه پروژه**

- اضافه کردن فیلد ایمیل
    
- اضافه کردن تأیید رمز عبور
    
- ایجاد قابلیت نمایش و مخفی کردن رمز عبور
    
- اضافه کردن محدودیت تعداد تلاش‌های ورود در سمت سرور
    
- پیاده‌سازی احراز هویت چندمرحله‌ای
    
- اضافه کردن پیام خطای مناسب برای اطلاعات نامعتبر
    
- استفاده از CSRF Token در فرم‌های حساس
    

## **14. سؤالات ارزیابی**

**سؤال 1:** HTTPS چه کاربردی دارد؟

الف) افزایش اندازه فایل HTML

ب) رمزنگاری ارتباط میان مرورگر و سرور

ج) تغییر ساختار DOM

د) ایجاد عناصر HTML

**سؤال 2:** کدام ویژگی برای نمایش امن متن ساده کاربر مناسب‌تر است؟

الف) `innerHTML`

ب) `textContent`

ج) `outerHTML`

د) `document.write()`

**سؤال 3:** XSS مخفف چیست؟

الف) Cross-Site Scripting

ب) Extra Security System

ج) External Script Service

د) Cross Server Storage

**سؤال 4:** کدام ویژگی از دسترسی صفحه جدید به `window.opener` جلوگیری می‌کند؟

الف) `nofollow`

ب) `noopener`

ج) `target`

د) `href`

**سؤال 5:** ویژگی `noreferrer` چه کاری انجام می‌دهد؟

الف) صفحه را حذف می‌کند.

ب) اطلاعات Referrer را ارسال نمی‌کند.

ج) JavaScript را فعال می‌کند.

د) رمز عبور را رمزنگاری می‌کند.

**سؤال 6:** ویژگی Sandbox در Iframe چه کاربردی دارد؟

الف) افزایش سرعت اینترنت

ب) محدود کردن قابلیت‌های محتوای Iframe

ج) تغییر رنگ صفحه

د) ذخیره اطلاعات کاربر

**سؤال 7:** کدام Token اجازه اجرای JavaScript در Iframe را می‌دهد؟

الف) `allow-forms`

ب) `allow-scripts`

ج) `allow-popups`

د) `allow-downloads`

**سؤال 8:** CSP مخفف چیست؟

الف) Content Security Policy

ب) Computer Security Program

ج) Client Script Protection

د) Content Server Protocol

**سؤال 9:** کدام Directive برای کنترل منابع JavaScript استفاده می‌شود؟

الف) `style-src`

ب) `img-src`

ج) `script-src`

د) `font-src`

**سؤال 10:** کدام ویژگی برای مخفی کردن نمایش رمز عبور استفاده می‌شود؟

الف) `type="text"`

ب) `type="hidden"`

ج) `type="password"`

د) `type="secure"`

**سؤال 11:** چرا برای فرم ورود معمولاً از POST استفاده می‌شود؟

الف) چون داده‌ها را در URL قرار می‌دهد.

ب) چون داده‌ها را در بدنه درخواست قرار می‌دهد.

ج) چون اطلاعات را خودکار رمزنگاری می‌کند.

د) چون از HTTPS بی‌نیاز است.

**سؤال 12:** آیا `required` از وب‌سایت در برابر درخواست‌های مخرب محافظت می‌کند؟

الف) بله، به‌طور کامل

ب) خیر، اعتبارسنجی سمت سرور نیز ضروری است.

ج) فقط در Chrome

د) فقط در HTTPS

**سؤال 13:** Mixed Content چه زمانی اتفاق می‌افتد؟

الف) وقتی صفحه HTML فاقد CSS باشد.

ب) وقتی صفحه HTTPS منابعی را از HTTP دریافت کند.

ج) وقتی دو فرم در صفحه وجود داشته باشند.

د) وقتی JavaScript غیرفعال باشد.

**سؤال 14:** کدام روش برای جلوگیری از اجرای HTML واردشده توسط کاربر مناسب‌تر است؟

الف) `innerHTML`

ب) `textContent`

ج) `outerHTML`

د) `insertAdjacentHTML()`

**سؤال 15:** کدام روش برای انتقال امن رمز عبور ضروری است؟

الف) فقط `type="password"`

ب) فقط `method="post"`

ج) HTTPS همراه با روش مناسب ارسال اطلاعات

د) فقط `required`

### **پاسخ سؤالات**

|سؤال|پاسخ|
|---|---|
|1|ب|
|2|ب|
|3|الف|
|4|ب|
|5|ب|
|6|ب|
|7|ب|
|8|الف|
|9|ج|
|10|ج|
|11|ب|
|12|ب|
|13|ب|
|14|ب|
|15|ج|

## **15. جمع‌بندی فصل**

در این فصل با اصول اولیه امنیت در HTML آشنا شدیم.

مهم‌ترین نکات:

- HTTPS ارتباط میان مرورگر و سرور را با TLS رمزنگاری می‌کند.
    
- استفاده از منابع HTTP در صفحات HTTPS ممکن است باعث Mixed Content شود.
    
- برای نمایش متن ساده کاربر باید از `textContent` استفاده کرد.
    
- استفاده ناامن از `innerHTML` ممکن است باعث XSS شود.
    
- برای لینک‌های دارای `target="_blank"` بهتر است از `rel="noopener"` استفاده کنیم.
    
- ویژگی `noreferrer` علاوه بر جداسازی صفحه جدید، اطلاعات Referrer را نیز ارسال نمی‌کند.
    
- ویژگی `sandbox` قابلیت‌های Iframe را محدود می‌کند.
    
- Tokenهای Sandbox باید فقط در صورت نیاز فعال شوند.
    
- CSP منابع مجاز صفحه را کنترل می‌کند.
    
- برای رمز عبور باید از `type="password"` استفاده کرد.
    
- برای ارسال اطلاعات حساس معمولاً از POST همراه HTTPS استفاده می‌شود.
    
- اعتبارسنجی HTML و JavaScript جایگزین اعتبارسنجی سمت سرور نیست.
    
- هیچ‌گاه نباید به داده‌های دریافتی از کاربر اعتماد کامل داشت.
    

### **چک‌لیست امنیتی HTML**

- استفاده از HTTPS در تمام صفحات
- استفاده از منابع امن برای CSS، JavaScript و تصاویر
- استفاده از `textContent` برای نمایش متن کاربران
- جلوگیری از استفاده ناامن از `innerHTML`
- استفاده از `rel="noopener"` برای لینک‌های جدید
- استفاده از Sandbox برای Iframeهای غیرقابل اعتماد
- تعریف CSP متناسب با نیاز پروژه
- استفاده از `type="password"` برای رمز عبور
- ارسال اطلاعات حساس با POST و HTTPS
- اعتبارسنجی مجدد اطلاعات در سمت سرور

**الگوی پیشنهادی یک لینک خارجی امن:**

```
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer">
    Visit Website
</a>
```

**الگوی پیشنهادی نمایش امن متن کاربر:**

```
const userInput = document.getElementById("input").value;

document.getElementById("output").textContent = userInput;
```

**الگوی پیشنهادی فرم ورود:**

```
<form action="https://example.com/login" method="post">

    <input
        type="text"
        name="username"
        autocomplete="username"
        required>

    <input
        type="password"
        name="password"
        autocomplete="current-password"
        required>

    <button type="submit">Login</button>

</form>
```

---