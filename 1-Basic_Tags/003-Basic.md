# **فصل 3 - مثال‌های پایه HTML (HTML Basic Examples)**

در این فصل با ساختار اولیه اسناد HTML و تعدادی از پرکاربردترین تگ‌های این زبان آشنا می‌شویم. هدف این است که بتوانید یک صفحه وب ساده ایجاد کنید، عنوان‌ها و پاراگراف‌ها را بنویسید، لینک اضافه کنید و تصاویر را در صفحه قرار دهید.

همچنین یاد می‌گیریم چطور کد HTML صفحات وب را مشاهده و بررسی کنیم.

## **1. مقدمه**

HTML از مجموعه‌ای از عناصر (Elements) تشکیل شده است که هرکدام وظیفه مشخصی دارند.

برای مثال:

- `<!DOCTYPE html>` نوع سند را مشخص می‌کند.
    
- `<html>` عنصر اصلی سند است.
    
- `<body>` محتوای قابل مشاهده صفحه را در بر می‌گیرد.
    
- `<h1>` تا `<h6>` برای ایجاد عنوان‌ها استفاده می‌شوند.
    
- `<p>` برای ایجاد پاراگراف استفاده می‌شود.
    
- `<a>` برای ایجاد لینک استفاده می‌شود.
    
- `<img>` برای نمایش تصویر استفاده می‌شود.
    

با یادگیری همین عناصر پایه می‌توانیم اولین صفحات وب خود را ایجاد کنیم.

## **2. ساختار اصلی سند HTML (HTML Documents)**

هر سند HTML باید ساختار مشخصی داشته باشد.

ساختار پایه:

```
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>
    <h1>My First Heading</h1>
    <p>My first paragraph.</p>
</body>
</html>
```

### **2.1. توضیح ساختار سند**

|بخش|توضیح|
|---|---|
|`<!DOCTYPE html>`|نوع سند را مشخص می‌کند.|
|`<html>`|عنصر ریشه سند HTML است.|
|`<head>`|اطلاعات و تنظیمات مربوط به سند را نگهداری می‌کند.|
|`<title>`|عنوان صفحه را مشخص می‌کند.|
|`<body>`|محتوای اصلی و قابل مشاهده صفحه را نگهداری می‌کند.|

### **2.2. عنصر HTML**

عنصر `<html>` عنصر ریشه (Root Element) سند است و تمام عناصر HTML صفحه، به‌جز Declaration مربوط به DOCTYPE، درون آن قرار می‌گیرند.

```
<!DOCTYPE html>
<html>
    <head>
        <title>Website</title>
    </head>

    <body>
        <h1>Hello World!</h1>
    </body>
</html>
```

### **2.3. عنصر Body**

عنصر `<body>` محتوای اصلی صفحه وب را در بر می‌گیرد.

محتواهایی مانند موارد زیر معمولاً داخل Body قرار می‌گیرند:

- Heading
    
- Paragraph
    
- Link
    
- Image
    
- Table
    
- List
    
- Form
    

مثال:

```
<!DOCTYPE html>
<html>
<body>
    <h1>Welcome</h1>
    <p>This is my website.</p>
    <a href="https://example.com">Visit Website</a>
</body>
</html>
```

مرورگر محتوای داخل Body را در صفحه نمایش می‌دهد.

## **3. اعلان DOCTYPE**

`<!DOCTYPE html>` یک اعلان (Declaration) است که نوع سند HTML را مشخص می‌کند.

در HTML5 از دستور زیر استفاده می‌کنیم:

```
<!DOCTYPE html>
```

### **3.1. قوانین DOCTYPE**

- باید در ابتدای سند HTML قرار بگیرد.
    
- باید فقط یک بار در هر سند نوشته شود.
    
- قبل از تگ‌های HTML قرار می‌گیرد.
    
- تگ HTML نیست و یک Declaration محسوب می‌شود.
    
- به مرورگر کمک می‌کند سند را در حالت استاندارد (Standards Mode) پردازش کند.
    
- نسبت به حروف بزرگ و کوچک حساس نیست.
    

برای مثال، شکل‌های زیر معتبر هستند:

```
<!DOCTYPE html>
```

```
<!doctype html>
```

```
<!Doctype html>
```

با وجود معتبر بودن این حالت‌ها، بهتر است همیشه از شکل استاندارد و رایج زیر استفاده کنیم:

```
<!DOCTYPE html>
```

### **3.2. چرا DOCTYPE اهمیت دارد؟**

مرورگرها برای نمایش صفحات HTML از حالت‌های مختلفی استفاده می‌کنند.

یکی از این حالت‌ها Standards Mode است که در آن مرورگر تلاش می‌کند سند را مطابق استانداردهای مدرن وب نمایش دهد.

اگر DOCTYPE مناسب وجود نداشته باشد، برخی مرورگرها ممکن است وارد حالت Quirks Mode شوند.

در این حالت ممکن است رفتارهای قدیمی و ناسازگار با استانداردهای جدید در نمایش صفحه مشاهده شود.

بنابراین بهتر است تمام اسناد HTML را با DOCTYPE شروع کنیم.

## **4. عنوان‌ها در HTML (HTML Headings)**

برای ایجاد عنوان در HTML از تگ‌های Heading استفاده می‌کنیم.

HTML دارای 6 سطح عنوان است:

```
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

### **4.1. سطوح Heading**

|تگ|کاربرد|
|---|---|
|`<h1>`|عنوان اصلی و مهم‌ترین سطح عنوان|
|`<h2>`|عنوان سطح دوم|
|`<h3>`|عنوان سطح سوم|
|`<h4>`|عنوان سطح چهارم|
|`<h5>`|عنوان سطح پنجم|
|`<h6>`|عنوان سطح ششم|

`<h1>` مهم‌ترین سطح عنوان و `<h6>` کم‌اهمیت‌ترین سطح عنوان از نظر ساختار سلسله‌مراتبی است.

### **4.2. مثال استفاده از Heading**

فرض کنید در حال ساخت یک صفحه آموزشی هستیم:

```
<!DOCTYPE html>
<html>
<body>
    <h1>HTML Tutorial</h1>

    <h2>Introduction</h2>
    <p>Learn the basics of HTML.</p>

    <h2>HTML Elements</h2>
    <p>HTML is made of elements.</p>

    <h3>HTML Tags</h3>
    <p>Tags define HTML elements.</p>
</body>
</html>
```

در این مثال:

- عنوان اصلی صفحه با `h1` مشخص شده است.
    
- بخش‌های اصلی با `h2` مشخص شده‌اند.
    
- زیرعنوان یکی از بخش‌ها با `h3` مشخص شده است.
    

### **4.3. نکات مهم درباره Heading**

**نکته 1: Heading فقط برای بزرگ کردن متن نیست.**

از Heading برای مشخص کردن ساختار و سلسله‌مراتب محتوای صفحه استفاده می‌کنیم.

**نکته 2: از Headingها به ترتیب منطقی استفاده کنید.**

مثال مناسب:

```
<h1>HTML Tutorial</h1>
<h2>Introduction</h2>
<h3>What is HTML?</h3>
<h2>HTML Elements</h2>
```

مثال نامناسب از نظر ساختار:

```
<h1>HTML Tutorial</h1>
<h4>Introduction</h4>
<h2>HTML Elements</h2>
```

**نکته 3: ظاهر Headingها قابل تغییر است.**

اندازه و ظاهر عنوان‌ها را می‌توانیم با CSS تغییر دهیم.

**نکته 4: برای ساختار معنایی صفحه از Heading مناسب استفاده کنید.**

از Headingها صرفاً به دلیل اندازه ظاهری آن‌ها استفاده نکنید.

## **5. پاراگراف‌ها در HTML (HTML Paragraphs)**

برای ایجاد پاراگراف از تگ `<p>` استفاده می‌کنیم.

### **5.1. Syntax**

```
<p>This is a paragraph.</p>
```

ساختار:

```
<p>Paragraph Content</p>
```

- `<p>` تگ آغازین است.
    
- `Paragraph Content` محتوای پاراگراف است.
    
- `</p>` تگ پایانی است.
    

### **5.2. ایجاد چند پاراگراف**

```
<!DOCTYPE html>
<html>
<body>
    <h1>About HTML</h1>

    <p>HTML stands for Hyper Text Markup Language.</p>

    <p>HTML is used to create web pages.</p>

    <p>Browsers read HTML documents.</p>
</body>
</html>
```

هر پاراگراف یک عنصر مستقل است.

مرورگرها معمولاً قبل و بعد از پاراگراف‌ها مقداری فاصله ایجاد می‌کنند.

### **5.3. اهمیت تگ Paragraph**

برای نوشتن متن‌های معمولی در HTML بهتر است از `<p>` استفاده کنیم.

استفاده از پاراگراف باعث می‌شود ساختار محتوای صفحه مشخص‌تر باشد و مرورگر و فناوری‌های کمکی بتوانند محتوای سند را بهتر تشخیص دهند.

## **6. لینک‌ها در HTML (HTML Links)**

برای ایجاد لینک (Hyperlink) از تگ `<a>` استفاده می‌کنیم.

### **6.1. Syntax**

```
<a href="https://example.com">Visit Example</a>
```

ساختار:

```
<a href="URL">Link Text</a>
```

- `<a>` عنصر Anchor است.
    
- `href` مقصد لینک را مشخص می‌کند.
    
- `Link Text` متنی است که کاربر روی آن کلیک می‌کند.
    

### **6.2. Attribute چیست؟**

Attribute یا ویژگی، اطلاعات اضافی درباره یک عنصر HTML ارائه می‌دهد.

در مثال زیر:

```
<a href="https://example.com">Visit Example</a>
```

ویژگی `href` آدرس مقصد لینک را مشخص می‌کند.

در ادامه مسیر HTML، ویژگی‌ها را به‌صورت کامل‌تر بررسی خواهیم کرد.

### **6.3. مثال لینک**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Website</h1>

    <p>Visit this website:</p>

    <a href="https://example.com">Example Website</a>
</body>
</html>
```

### **6.4. لینک به صفحات دیگر پروژه**

لینک‌ها فقط برای آدرس‌های اینترنتی نیستند. می‌توانیم از آن‌ها برای اتصال صفحات مختلف یک پروژه نیز استفاده کنیم.

فرض کنید ساختار پروژه به شکل زیر است:

```
My-Website/
│
├── index.html
├── about.html
└── contact.html
```

در فایل `index.html`:

```
<a href="about.html">About Us</a>
<a href="contact.html">Contact Us</a>
```

در این حالت با کلیک روی لینک‌ها، صفحات دیگر پروژه باز می‌شوند.

### **6.5. لینک به یک وب‌سایت خارجی**

```
<a href="https://www.example.com">Visit Example</a>
```

در این مثال مقصد لینک یک وب‌سایت خارجی است.

## **7. تصاویر در HTML (HTML Images)**

برای نمایش تصویر در HTML از تگ `<img>` استفاده می‌کنیم.

### **7.1. Syntax**

```
<img src="image.jpg" alt="Description">
```

عنصر `img` یک Empty Element است؛ یعنی برای آن تگ پایانی نوشته نمی‌شود.

### **7.2. ویژگی‌های اصلی Image**

|Attribute|کاربرد|
|---|---|
|`src`|مسیر یا آدرس فایل تصویر|
|`alt`|متن جایگزین تصویر|
|`width`|عرض تصویر|
|`height`|ارتفاع تصویر|

### **7.3. ویژگی src**

ویژگی `src` مسیر فایل تصویر را مشخص می‌کند.

مثال:

```
<img src="logo.png">
```

در این مثال مرورگر تلاش می‌کند فایل `logo.png` را پیدا و نمایش دهد.

### **7.4. ویژگی alt**

ویژگی `alt` یک متن جایگزین برای تصویر مشخص می‌کند.

```
<img src="logo.png" alt="Company Logo">
```

این متن در شرایطی مانند موارد زیر اهمیت دارد:

- تصویر بارگذاری نشود.
    
- کاربر از Screen Reader استفاده کند.
    
- تصویر به دلایلی قابل مشاهده نباشد.
    

متن Alt باید مفهوم و هدف تصویر را به‌درستی توصیف کند.

مثال:

```
<img src="profile.jpg" alt="Profile photo of John">
```

برای تصاویر تزئینی که اطلاعاتی به محتوا اضافه نمی‌کنند، معمولاً از Alt خالی استفاده می‌شود:

```
<img src="decoration.png" alt="">
```

### **7.5. ویژگی width و height**

برای مشخص کردن ابعاد تصویر می‌توانیم از `width` و `height` استفاده کنیم.

```
<img
    src="profile.jpg"
    alt="Profile photo"
    width="300"
    height="200"
>
```

در این مثال:

- عرض تصویر 300 پیکسل است.
    
- ارتفاع تصویر 200 پیکسل است.
    

مقادیر عددی این ویژگی‌ها در HTML معمولاً بدون نوشتن واحد مشخص می‌شوند و به‌صورت پیکسل تفسیر می‌شوند.

### **7.6. مثال کامل Image**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Profile</h1>

    <img
        src="profile.jpg"
        alt="My Profile Picture"
        width="200"
        height="200"
    >
</body>
</html>
```

## **8. مشاهده کد HTML صفحات وب (View HTML Source)**

یکی از قابلیت‌های مهم مرورگرها این است که می‌توانیم کد HTML صفحات وب را مشاهده کنیم.

این قابلیت برای یادگیری HTML و بررسی ساختار وب‌سایت‌ها بسیار مفید است.

دو روش اصلی برای بررسی کد صفحات وجود دارد:

### **8.1. View Page Source**

با استفاده از View Page Source می‌توانیم کد منبع HTML صفحه را مشاهده کنیم.

در مرورگرهای دسکتاپ معمولاً می‌توانیم از میان‌بر زیر استفاده کنیم:

```
Ctrl + U
```

یا:

1. روی صفحه راست‌کلیک کنید.
    
2. گزینه View Page Source را انتخاب کنید.
    
3. یک تب جدید باز می‌شود.
    
4. کد منبع HTML صفحه را مشاهده کنید.
    

این روش برای بررسی HTML اولیه‌ای که مرورگر دریافت کرده است کاربرد دارد.

### **8.2. Inspect Element**

روش دوم استفاده از ابزار Developer Tools مرورگر است.

مراحل:

1. روی یک عنصر در صفحه راست‌کلیک کنید.
    
2. گزینه Inspect را انتخاب کنید.
    
3. پنل Developer Tools باز می‌شود.
    
4. ساختار HTML و CSS عنصر انتخاب‌شده را مشاهده کنید.
    

می‌توانیم از میان‌بر زیر نیز استفاده کنیم:

```
F12
```

### **8.3. تفاوت View Page Source و Inspect**

|ویژگی|View Page Source|Inspect|
|---|---|---|
|مشاهده HTML اولیه|بله|بسته به وضعیت DOM|
|مشاهده DOM فعلی|خیر|بله|
|مشاهده CSS|خیر|بله|
|ویرایش موقت HTML|خیر|بله|
|ویرایش موقت CSS|خیر|بله|
|مشاهده تغییرات JavaScript در DOM|معمولاً خیر|بله|

### **8.4. ویرایش HTML در Inspect**

در Developer Tools می‌توانیم HTML و CSS را به‌صورت موقت تغییر دهیم.

برای مثال، فرض کنید در صفحه یک عنوان داریم:

```
<h1>Hello World!</h1>
```

در پنل Elements می‌توانیم متن آن را تغییر دهیم:

```
<h1>Welcome to My Website!</h1>
```

مرورگر تغییر را فوراً نمایش می‌دهد.

اما توجه داشته باشید:

**تغییراتی که از طریق Inspect انجام می‌دهیم، معمولاً در فایل اصلی پروژه ذخیره نمی‌شوند.**

با Refresh کردن صفحه، تغییرات موقت ممکن است از بین بروند.

## **9. مثال‌های ترکیبی (Practical Examples)**

### **9.1. ساخت یک صفحه معرفی ساده**

در این مثال از ساختار سند، Heading، Paragraph، Link و Image استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Profile</title>
</head>
<body>
    <h1>John Doe</h1>

    <p>Hello! I am a beginner web developer.</p>

    <h2>My Skills</h2>

    <p>HTML, CSS, and JavaScript</p>

    <h2>My Website</h2>

    <a href="https://example.com">Visit My Website</a>

    <h2>My Picture</h2>

    <img src="profile.jpg" alt="John Doe Profile Picture" width="200">
</body>
</html>
```

### **9.2. ساخت صفحه آموزشی فارسی**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>آموزش HTML</title>
</head>
<body>
    <h1>آموزش HTML</h1>

    <p>HTML زبان نشانه‌گذاری صفحات وب است.</p>

    <h2>ساختار HTML</h2>

    <p>هر سند HTML از عناصر مختلفی تشکیل شده است.</p>

    <h2>منابع آموزشی</h2>

    <a href="https://example.com">مشاهده منابع آموزشی</a>
</body>
</html>
```

### **9.3. ساخت یک صفحه معرفی محصول**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Page</title>
</head>
<body>
    <h1>Smartphone X</h1>

    <p>A modern smartphone with advanced features.</p>

    <img
        src="smartphone.jpg"
        alt="Smartphone X"
        width="300"
    >

    <h2>Specifications</h2>

    <p>Storage: 256GB</p>
    <p>Display: 6.5 inches</p>

    <a href="https://example.com/product">View Product</a>
</body>
</html>
```

## **10. اشتباهات رایج (Common Mistakes)**

### **10.1. فراموش کردن DOCTYPE**

کد نامناسب:

```
<html>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

کد پیشنهادی:

```
<!DOCTYPE html>
<html>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

### **10.2. استفاده از Heading برای تغییر اندازه متن**

اگر فقط می‌خواهیم متن را بزرگ‌تر کنیم، نباید از Heading نامناسب استفاده کنیم.

Headingها برای ساختار معنایی محتوا هستند و ظاهر آن‌ها باید با CSS مدیریت شود.

### **10.3. فراموش کردن Attribute مربوط به href**

کد ناقص:

```
<a>Visit Website</a>
```

کد کامل:

```
<a href="https://example.com">Visit Website</a>
```

بدون `href` مقصدی برای لینک مشخص نشده است.

### **10.4. فراموش کردن Attribute مربوط به src**

کد ناقص:

```
<img alt="Profile">
```

کد کامل:

```
<img src="profile.jpg" alt="Profile">
```

بدون مسیر تصویر، مرورگر نمی‌تواند فایل موردنظر را بارگذاری کند.

### **10.5. استفاده نکردن از Alt مناسب**

کد نامناسب:

```
<img src="product.jpg">
```

کد بهتر:

```
<img src="product.jpg" alt="Black laptop on a desk">
```

متن Alt باید توضیح مناسبی درباره تصویر ارائه دهد.

### **10.6. استفاده نادرست از Headingها**

کد نامناسب:

```
<h1>HTML</h1>
<h5>Introduction</h5>
<h2>Elements</h2>
```

کد بهتر:

```
<h1>HTML</h1>
<h2>Introduction</h2>
<h2>Elements</h2>
```

### **10.7. انتظار ذخیره شدن تغییرات Inspect**

تغییرات Developer Tools معمولاً در فایل اصلی ذخیره نمی‌شوند.

برای ذخیره دائمی تغییرات باید فایل اصلی را در Code Editor ویرایش کنیم.

## **11. نکات کلیدی (Key Notes)**

- هر سند HTML باید با `<!DOCTYPE html>` شروع شود.
    
- عنصر `<html>` ریشه سند است.
    
- عنصر `<body>` محتوای اصلی صفحه را نگهداری می‌کند.
    
- برای ایجاد عنوان از `<h1>` تا `<h6>` استفاده می‌کنیم.
    
- برای ایجاد پاراگراف از `<p>` استفاده می‌کنیم.
    
- برای ایجاد لینک از `<a>` استفاده می‌کنیم.
    
- مقصد لینک با Attribute به نام `href` مشخص می‌شود.
    
- برای نمایش تصویر از `<img>` استفاده می‌کنیم.
    
- مسیر تصویر با `src` مشخص می‌شود.
    
- متن جایگزین تصویر با `alt` مشخص می‌شود.
    
- ابعاد تصویر را می‌توان با `width` و `height` تعیین کرد.
    
- با View Page Source می‌توان کد منبع HTML را مشاهده کرد.
    
- با Inspect می‌توان ساختار DOM و CSS را بررسی و به‌صورت موقت ویرایش کرد.
    
- تغییرات موقت Inspect معمولاً در فایل اصلی ذخیره نمی‌شوند.
    

## **12. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|HTML Document|سند HTML|
|DOCTYPE|اعلان نوع سند|
|Declaration|اعلان|
|Root Element|عنصر ریشه|
|Body|بدنه سند|
|Heading|عنوان|
|Paragraph|پاراگراف|
|Anchor|عنصر ایجاد لینک|
|Hyperlink|پیوند|
|Attribute|ویژگی|
|Destination|مقصد|
|Image|تصویر|
|Source|منبع یا مسیر فایل|
|Alternative Text|متن جایگزین|
|Width|عرض|
|Height|ارتفاع|
|View Page Source|مشاهده کد منبع صفحه|
|Inspect|بررسی عناصر صفحه|
|Developer Tools|ابزارهای توسعه‌دهنده مرورگر|
|DOM|مدل شیءگرای سند|
|Standards Mode|حالت استاندارد مرورگر|
|Quirks Mode|حالت سازگاری قدیمی مرورگر|
|Screen Reader|صفحه‌خوان|

## **13. تمرین‌ها (Exercises)**

### **تمرین 1: ساختار سند**

یک سند HTML ایجاد کنید که شامل موارد زیر باشد:

- DOCTYPE
    
- عنصر HTML
    
- عنصر Head
    
- عنوان صفحه
    
- عنصر Body
    
- یک Heading
    
- یک Paragraph
    

### **تمرین 2: Headingها**

یک صفحه HTML بسازید که شامل هر 6 سطح Heading باشد.

برای هر Heading یک متن متفاوت قرار دهید.

### **تمرین 3: Paragraph**

یک صفحه با عنوان `About Me` ایجاد کنید.

در آن حداقل 3 پاراگراف درباره خودتان بنویسید.

### **تمرین 4: Links**

صفحه‌ای بسازید که شامل 3 لینک باشد:

- یک لینک به یک وب‌سایت خارجی
    
- یک لینک به فایل `about.html`
    
- یک لینک به فایل `contact.html`
    

### **تمرین 5: Images**

یک تصویر در صفحه HTML قرار دهید و ویژگی‌های زیر را برای آن تنظیم کنید:

- `src`
    
- `alt`
    
- `width`
    
- `height`
    

### **تمرین 6: بررسی کد صفحات**

یک وب‌سایت را در مرورگر باز کنید و:

- با `Ctrl + U` کد منبع آن را مشاهده کنید.
    
- با Inspect ساختار یک Heading را بررسی کنید.
    
- متن Heading را به‌صورت موقت تغییر دهید.
    
- بررسی کنید آیا تغییرات بعد از Refresh باقی می‌مانند یا خیر.
    

## **14. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My First Document</title>
</head>
<body>
    <h1>My First Heading</h1>
    <p>This is my first paragraph.</p>
</body>
</html>
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html>
<body>
    <h1>Heading 1</h1>
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>
</body>
</html>
```

### **پاسخ تمرین 3**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>About Me</title>
</head>
<body>
    <h1>About Me</h1>

    <p>My name is John.</p>

    <p>I am learning web development.</p>

    <p>My goal is to become a professional developer.</p>
</body>
</html>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Links</h1>

    <a href="https://example.com">External Website</a>

    <a href="about.html">About Us</a>

    <a href="contact.html">Contact Us</a>
</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Image</h1>

    <img
        src="profile.jpg"
        alt="My Profile Picture"
        width="300"
        height="300"
    >
</body>
</html>
```

### **پاسخ تمرین 6**

این تمرین عملی است و پاسخ آن به مرورگر و صفحه‌ای که بررسی می‌کنید بستگی دارد.

انتظار می‌رود:

- View Page Source کد منبع صفحه را نمایش دهد.
    
- Inspect ساختار DOM و CSS را نشان دهد.
    
- تغییر متن از طریق Inspect به‌صورت موقت در صفحه نمایش داده شود.
    
- پس از Refresh، تغییر موقت معمولاً از بین برود.
    

## **15. پروژه کوچک (Mini Project)**

Mini Project

**عنوان: ساخت یک صفحه معرفی آموزشی**

یک صفحه آموزشی درباره HTML ایجاد کنید.

ساختار فایل:

```
HTML-Learning-Page/
│
├── index.html
└── images/
    └── html-logo.png
```

الزامات پروژه:

**بخش اول: ساختار سند**

- استفاده از DOCTYPE
    
- ایجاد HTML، Head و Body
    
- تعیین عنوان صفحه
    
- استفاده از UTF-8
    

**بخش دوم: محتوا**

- یک Heading اصلی
    
- حداقل 2 زیرعنوان
    
- حداقل 3 پاراگراف
    

**بخش سوم: لینک‌ها**

- ایجاد یک لینک خارجی
    
- ایجاد یک لینک داخلی به صفحه دیگر
    

**بخش چهارم: تصاویر**

- نمایش یک تصویر
    
- استفاده از `src`
    
- استفاده از `alt`
    
- تعیین `width` و `height`
    

**بخش پنجم: بررسی**

- صفحه را در مرورگر باز کنید.
    
- کد منبع را مشاهده کنید.
    
- ساختار صفحه را با Inspect بررسی کنید.
    

## **16. سؤالات ارزیابی و مصاحبه (Review Questions)**

**1. وظیفه DOCTYPE چیست؟**

نوع سند را مشخص می‌کند و به مرورگر کمک می‌کند صفحه را در حالت استاندارد پردازش کند.

**2. تفاوت h1 و h6 چیست؟**

`h1` مهم‌ترین سطح عنوان و `h6` کم‌اهمیت‌ترین سطح عنوان است.

**3. برای ایجاد پاراگراف از چه تگی استفاده می‌کنیم؟**

از تگ `<p>` استفاده می‌کنیم.

**4. Attribute مربوط به مقصد لینک چیست؟**

`href`

**5. Attribute مربوط به مسیر تصویر چیست؟**

`src`

**6. Attribute مربوط به متن جایگزین تصویر چیست؟**

`alt`

**7. آیا img به تگ پایانی نیاز دارد؟**

خیر. `img` یک Empty Element است.

**8. تفاوت View Page Source و Inspect چیست؟**

View Page Source کد منبع اولیه را نمایش می‌دهد؛ Inspect برای بررسی DOM و CSS فعلی صفحه استفاده می‌شود.

**9. آیا تغییرات Inspect در فایل اصلی ذخیره می‌شوند؟**

خیر، تغییرات معمولاً موقتی هستند.

**10. آیا می‌توانیم با HTML به صفحات دیگر پروژه لینک بدهیم؟**

بله، با استفاده از تگ `<a>` و مشخص کردن مسیر فایل در `href`.

---