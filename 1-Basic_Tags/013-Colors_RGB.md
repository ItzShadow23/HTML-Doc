# **فصل 13 - HTML RGB and RGBA Colors (رنگ‌های RGB و RGBA)**

## **1. مقدمه**

در CSS روش‌های مختلفی برای تعریف رنگ وجود دارد. یکی از رایج‌ترین روش‌ها استفاده از مدل رنگی RGB است.

RGB مخفف 3 رنگ اصلی زیر است:

- Red: قرمز
    
- Green: سبز
    
- Blue: آبی
    

در این مدل، رنگ‌های مختلف از ترکیب شدت نور قرمز، سبز و آبی ساخته می‌شوند.

مدل RGB از نوع مدل رنگی افزایشی (Additive Color Model) است؛ یعنی با افزایش شدت نور هر 3 کانال، رنگ نهایی به سمت سفید حرکت می‌کند.

برای مثال:

- ترکیب قرمز، سبز و آبی با شدت صفر، رنگ مشکی ایجاد می‌کند.
    
- ترکیب هر 3 رنگ با حداکثر شدت، رنگ سفید ایجاد می‌کند.
    
- ترکیب شدت‌های متفاوت، رنگ‌های متنوعی ایجاد می‌کند.
    

در این فصل با موارد زیر آشنا می‌شویم:

1. RGB Color Values
    
2. نحوه ترکیب رنگ‌های RGB
    
3. تعداد رنگ‌های قابل تولید
    
4. Shades of Gray
    
5. RGBA Color Values
    
6. Alpha Channel و شفافیت رنگ
    

## **2. RGB Color Values (مقادیر رنگ RGB)**

برای مشخص کردن یک رنگ با RGB از تابع `rgb()` استفاده می‌کنیم.

### **Syntax**

```
rgb(red, green, blue)
```

این تابع 3 پارامتر دریافت می‌کند:

|پارامتر|توضیح|
|---|---|
|`red`|شدت رنگ قرمز|
|`green`|شدت رنگ سبز|
|`blue`|شدت رنگ آبی|

هر پارامتر می‌تواند مقداری بین `0` تا `255` داشته باشد.

|مقدار|مفهوم|
|---|---|
|`0`|حداقل شدت رنگ|
|`128`|شدت متوسط|
|`255`|حداکثر شدت رنگ|

برای مثال:

```
color: rgb(255, 0, 0);
```

در این مثال:

- شدت قرمز برابر `255` است.
    
- شدت سبز برابر `0` است.
    
- شدت آبی برابر `0` است.
    

بنابراین رنگ نهایی قرمز خواهد بود.

### **مثال‌های پایه RGB**

**Example 1: Red**

```
<h1 style="color: rgb(255, 0, 0);">
    Red
</h1>
```

**Example 2: Green**

```
<h1 style="color: rgb(0, 255, 0);">
    Green
</h1>
```

**Example 3: Blue**

```
<h1 style="color: rgb(0, 0, 255);">
    Blue
</h1>
```

**Example 4: White**

```
<h1 style="color: rgb(255, 255, 255);">
    White
</h1>
```

**Example 5: Black**

```
<h1 style="color: rgb(0, 0, 0);">
    Black
</h1>
```

## **3. ترکیب رنگ‌های RGB**

برای ساخت رنگ‌های مختلف، کافی است شدت هر یک از 3 کانال را تغییر دهیم.

برای مثال:

```
rgb(255, 0, 0)
```

رنگ قرمز ایجاد می‌کند.

```
rgb(255, 255, 0)
```

ترکیب قرمز و سبز با حداکثر شدت، رنگ زرد ایجاد می‌کند.

```
rgb(255, 0, 255)
```

ترکیب قرمز و آبی، رنگ Magenta ایجاد می‌کند.

### **جدول ترکیب رنگ‌های اصلی**

|RGB|Color|توضیح|
|---|---|---|
|`rgb(255, 0, 0)`|Red|قرمز کامل|
|`rgb(0, 255, 0)`|Green|سبز کامل|
|`rgb(0, 0, 255)`|Blue|آبی کامل|
|`rgb(255, 255, 0)`|Yellow|قرمز + سبز|
|`rgb(255, 0, 255)`|Magenta|قرمز + آبی|
|`rgb(0, 255, 255)`|Cyan|سبز + آبی|
|`rgb(255, 255, 255)`|White|ترکیب هر 3 رنگ با شدت کامل|
|`rgb(0, 0, 0)`|Black|بدون نور در هر 3 کانال|

### **مثال عملی**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>RGB Colors</title>
</head>
<body>

    <h1 style="background-color: rgb(255, 0, 0);">
        Red
    </h1>

    <h1 style="background-color: rgb(0, 255, 0);">
        Green
    </h1>

    <h1 style="background-color: rgb(0, 0, 255);">
        Blue
    </h1>

    <h1 style="background-color: rgb(255, 255, 0);">
        Yellow
    </h1>

    <h1 style="background-color: rgb(255, 0, 255);">
        Magenta
    </h1>

    <h1 style="background-color: rgb(0, 255, 255);">
        Cyan
    </h1>

</body>
</html>
```

## **4. تعداد رنگ‌های قابل تولید با RGB**

هر کانال RGB دارای `256` مقدار ممکن است.

از آنجا که 3 کانال مستقل داریم، تعداد ترکیب‌های ممکن برابر است با:

\[ 256 \times 256 \times 256 \]

\[ = 16,777,216 \]

بنابراین با مدل RGB می‌توانیم `16,777,216` ترکیب رنگی مختلف ایجاد کنیم.

### **چرا 256 مقدار؟**

زیرا هر کانال RGB معمولاً با یک مقدار 8 بیتی (8-bit) ذخیره می‌شود.

هر بیت می‌تواند یکی از 2 حالت زیر را داشته باشد:

- `0`
    
- `1`
    

بنابراین تعداد حالت‌های ممکن برای 8 بیت برابر است با:

\[ 2^8 = 256 \]

در نتیجه:

|Channel|Bit Depth|Values|
|---|---|---|
|Red|8-bit|256|
|Green|8-bit|256|
|Blue|8-bit|256|
|Total|24-bit|16,777,216|

به همین دلیل به RGB معمولی، رنگ 24 بیتی (24-bit Color) نیز گفته می‌شود.

## **5. Shades of Gray (طیف رنگ خاکستری)**

برای ایجاد طیف‌های مختلف خاکستری در RGB، کافی است مقدار هر 3 کانال را برابر قرار دهیم.

یعنی:

```
rgb(value, value, value)
```

برای مثال:

```
rgb(60, 60, 60)
```

یک خاکستری تیره ایجاد می‌کند.

```
rgb(128, 128, 128)
```

یک خاکستری متوسط ایجاد می‌کند.

```
rgb(240, 240, 240)
```

یک خاکستری بسیار روشن ایجاد می‌کند.

### **مثال 1: طیف خاکستری**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Shades of Gray</title>
</head>
<body>

    <h1 style="background-color: rgb(60, 60, 60); color: white;">
        Dark Gray
    </h1>

    <h1 style="background-color: rgb(100, 100, 100); color: white;">
        Gray
    </h1>

    <h1 style="background-color: rgb(140, 140, 140);">
        Medium Gray
    </h1>

    <h1 style="background-color: rgb(180, 180, 180);">
        Light Gray
    </h1>

    <h1 style="background-color: rgb(200, 200, 200);">
        Lighter Gray
    </h1>

    <h1 style="background-color: rgb(240, 240, 240);">
        Very Light Gray
    </h1>

</body>
</html>
```

### **مثال 2: بررسی تغییر شدت خاکستری**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Gray Scale</title>
</head>
<body>

    <div style="background-color: rgb(0, 0, 0); color: white;">
        RGB(0, 0, 0)
    </div>

    <div style="background-color: rgb(50, 50, 50); color: white;">
        RGB(50, 50, 50)
    </div>

    <div style="background-color: rgb(100, 100, 100); color: white;">
        RGB(100, 100, 100)
    </div>

    <div style="background-color: rgb(150, 150, 150);">
        RGB(150, 150, 150)
    </div>

    <div style="background-color: rgb(200, 200, 200);">
        RGB(200, 200, 200)
    </div>

    <div style="background-color: rgb(255, 255, 255);">
        RGB(255, 255, 255)
    </div>

</body>
</html>
```

**نکته:** هرچه مقدار مساوی 3 کانال بیشتر شود، رنگ خاکستری روشن‌تر خواهد شد.

## **6. RGBA Color Values (مقادیر رنگ RGBA)**

RGBA نسخه توسعه‌یافته RGB است.

RGBA مخفف موارد زیر است:

- Red
    
- Green
    
- Blue
    
- Alpha
    

در RGB فقط 3 کانال رنگی داریم، اما در RGBA یک کانال چهارم به نام Alpha نیز اضافه می‌شود.

Alpha میزان شفافیت (Transparency) رنگ را مشخص می‌کند.

### **Syntax**

```
rgba(red, green, blue, alpha)
```

ساختار آن:

|پارامتر|توضیح|
|---|---|
|`red`|شدت قرمز|
|`green`|شدت سبز|
|`blue`|شدت آبی|
|`alpha`|میزان شفافیت رنگ|

محدوده مقادیر RGB همچنان بین `0` تا `255` است.

اما مقدار Alpha معمولاً بین `0` تا `1` قرار می‌گیرد.

## **7. Alpha Channel (کانال شفافیت)**

Alpha مشخص می‌کند که رنگ تا چه اندازه شفاف یا مات باشد.

|Alpha|وضعیت|
|---|---|
|`0`|کاملاً شفاف|
|`0.2`|شفافیت بسیار زیاد|
|`0.4`|شفافیت زیاد|
|`0.5`|نیمه‌شفاف|
|`0.6`|شفافیت متوسط|
|`0.8`|تقریباً مات|
|`1`|کاملاً مات|

### **Example 1: کاملاً شفاف**

```
<h1 style="background-color: rgba(255, 0, 0, 0);">
    Transparent Red
</h1>
```

در این مثال رنگ قرمز کاملاً شفاف است.

### **Example 2: نیمه‌شفاف**

```
<h1 style="background-color: rgba(255, 0, 0, 0.5);">
    Semi-transparent Red
</h1>
```

در این مثال رنگ قرمز با Alpha برابر `0.5` نمایش داده می‌شود.

### **Example 3: کاملاً مات**

```
<h1 style="background-color: rgba(255, 0, 0, 1);">
    Opaque Red
</h1>
```

در این مثال رنگ قرمز هیچ شفافیتی ندارد.

## **8. بررسی مقادیر مختلف Alpha**

در این مثال رنگ اصلی ثابت است و فقط مقدار Alpha تغییر می‌کند.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGBA Colors</title>
</head>
<body>

    <h1 style="background-color: rgba(255, 99, 71, 0);">
        Alpha 0
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.2);">
        Alpha 0.2
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.4);">
        Alpha 0.4
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.6);">
        Alpha 0.6
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.8);">
        Alpha 0.8
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 1);">
        Alpha 1
    </h1>

</body>
</html>
```

در این مثال:

- مقدار RGB در تمام عناصر یکسان است.
    
- مقدار Alpha در هر عنصر متفاوت است.
    
- با افزایش Alpha، رنگ مات‌تر و قابل مشاهده‌تر می‌شود.
    

**نکته:** شفافیت رنگ به معنای تغییر مقدار RGB نیست؛ بلکه میزان ترکیب رنگ با پس‌زمینه را کنترل می‌کند.

## **9. تفاوت RGB و RGBA**

|ویژگی|RGB|RGBA|
|---|---|---|
|تعداد پارامترها|3|4|
|کانال‌های رنگی|Red, Green, Blue|Red, Green, Blue|
|کانال Alpha|ندارد|دارد|
|محدوده RGB|`0` تا `255`|`0` تا `255`|
|محدوده Alpha|ندارد|`0` تا `1`|
|قابلیت شفافیت|ندارد|دارد|

مثال RGB:

```
background-color: rgb(255, 0, 0);
```

مثال RGBA:

```
background-color: rgba(255, 0, 0, 0.5);
```

در مثال اول رنگ قرمز کاملاً مات است.

در مثال دوم رنگ قرمز نیمه‌شفاف است.

## **10. کاربردهای عملی RGBA**

RGBA در طراحی رابط کاربری (User Interface) کاربردهای زیادی دارد.

### **10.1. ایجاد پس‌زمینه نیمه‌شفاف**

```
<div style="
    background-color: rgba(0, 0, 0, 0.5);
    color: white;
    padding: 20px;
">
    This is a semi-transparent background.
</div>
```

### **10.2. ایجاد Overlay**

Overlay لایه‌ای است که روی محتوای دیگر قرار می‌گیرد و معمولاً برای تیره یا روشن کردن پس‌زمینه استفاده می‌شود.

```
<div style="
    background-color: rgba(0, 0, 0, 0.6);
    color: white;
    padding: 30px;
">
    <h2>Welcome</h2>
    <p>This content is displayed over a dark overlay.</p>
</div>
```

### **10.3. ایجاد رنگ پس‌زمینه برای کارت**

```
<div style="
    background-color: rgba(30, 144, 255, 0.2);
    border: 2px solid rgb(30, 144, 255);
    padding: 20px;
">
    <h2>Information Card</h2>
    <p>This is an information card.</p>
</div>
```

### **10.4. ایجاد سایه رنگی**

می‌توان از RGBA برای تعیین رنگ سایه نیز استفاده کرد.

```
<div style="
    background-color: white;
    padding: 20px;
    box-shadow: 5px 5px 10px rgba(0, 0, 0, 0.3);
">
    <h2>Card Shadow</h2>
    <p>This card has a semi-transparent shadow.</p>
</div>
```

## **11. نکات تکمیلی و پیشرفته (Beyond the Source)**

### **11.1. تفاوت Alpha با Opacity**

در CSS دو روش رایج برای کنترل شفافیت وجود دارد:

- استفاده از Alpha در رنگ‌هایی مانند `rgba()`
    
- استفاده از خصوصیت `opacity`
    

اما این دو عملکرد یکسانی ندارند.

**روش اول: استفاده از RGBA**

```
<div style="
    background-color: rgba(255, 0, 0, 0.5);
    padding: 20px;
">
    <h2>Hello World</h2>
    <p>This text is fully opaque.</p>
</div>
```

در این مثال فقط رنگ پس‌زمینه شفاف شده است.

متن داخل عنصر همچنان کاملاً مات است.

**روش دوم: استفاده از Opacity**

```
<div style="
    background-color: red;
    opacity: 0.5;
    padding: 20px;
">
    <h2>Hello World</h2>
    <p>This text is also transparent.</p>
</div>
```

در این مثال کل عنصر و تمام محتویات داخلی آن شفاف می‌شوند.

|ویژگی|RGBA Alpha|Opacity|
|---|---|---|
|تأثیر بر پس‌زمینه|بله|بله|
|تأثیر بر متن داخلی|خیر، به‌صورت مستقیم|بله|
|تأثیر بر تصاویر داخلی|خیر، به‌صورت مستقیم|بله|
|محدوده مقدار|`0` تا `1`|`0` تا `1`|

### **11.2. مفهوم Alpha Compositing**

وقتی یک رنگ نیمه‌شفاف روی رنگ دیگری قرار می‌گیرد، مرورگر رنگ نهایی را با ترکیب رنگ پیش‌زمینه و پس‌زمینه محاسبه می‌کند.

به این فرایند Alpha Compositing گفته می‌شود.

برای مثال:

```
<div style="
    background-color: blue;
    padding: 30px;
">
    <div style="
        background-color: rgba(255, 0, 0, 0.5);
        padding: 20px;
    ">
        Semi-transparent Red
    </div>
</div>
```

در این مثال:

- پس‌زمینه عنصر بیرونی آبی است.
    
- پس‌زمینه عنصر داخلی قرمز با Alpha برابر `0.5` است.
    
- رنگ نهایی حاصل ترکیب قرمز و آبی خواهد بود.
    

بنابراین رنگ نیمه‌شفاف همیشه با توجه به پس‌زمینه‌ای که روی آن قرار می‌گیرد دیده می‌شود.

### **11.3. مدل رنگی RGB و نمایشگرها**

RGB یک مدل رنگی افزایشی است و در نمایشگرهای دیجیتال کاربرد دارد.

هر پیکسل (Pixel) در نمایشگرهای RGB معمولاً از 3 زیرپیکسل تشکیل شده است:

- Red Subpixel
    
- Green Subpixel
    
- Blue Subpixel
    

با کنترل شدت نور هر زیرپیکسل، رنگ نهایی پیکسل ایجاد می‌شود.

این مفهوم دلیل اصلی استفاده گسترده از RGB در طراحی وب و نمایشگرهای دیجیتال است.

### **11.4. تفاوت RGB و CMYK**

RGB و CMYK دو مدل رنگی متفاوت هستند.

|ویژگی|RGB|CMYK|
|---|---|---|
|نوع مدل|افزایشی|کاهشی|
|رنگ‌های اصلی|Red, Green, Blue|Cyan, Magenta, Yellow, Key (Black)|
|کاربرد اصلی|نمایشگرهای دیجیتال|چاپ|
|ترکیب کامل|سفید|نزدیک به مشکی|
|کاربرد در وب|بسیار رایج|معمولاً در فرایند چاپ|

RGB برای طراحی صفحات وب مناسب است؛ زیرا صفحات وب روی نمایشگرها مشاهده می‌شوند.

## **12. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از مقدار خارج از محدوده RGB**

کد نامناسب:

```
color: rgb(300, -20, 500);
```

در RGB معمولی مقادیر باید بین `0` تا `255` باشند.

کد صحیح:

```
color: rgb(255, 100, 50);
```

### **اشتباه 2: فراموش کردن پارامتر سوم**

کد اشتباه:

```
color: rgb(255, 0);
```

کد صحیح:

```
color: rgb(255, 0, 0);
```

تابع RGB به 3 مقدار رنگی نیاز دارد.

### **اشتباه 3: استفاده از Alpha خارج از محدوده**

کد نامناسب:

```
background-color: rgba(255, 0, 0, 2);
```

کد صحیح:

```
background-color: rgba(255, 0, 0, 0.5);
```

### **اشتباه 4: اشتباه گرفتن RGB با RGBA**

کد اشتباه:

```
color: rgb(255, 0, 0, 0.5);
```

کد صحیح:

```
color: rgba(255, 0, 0, 0.5);
```

در CSS سنتی، برای استفاده از Alpha باید از `rgba()` استفاده کنیم. در سینتکس جدید CSS می‌توان از `rgb()` نیز همراه با `/` و مقدار Alpha استفاده کرد.

مثال:

```
color: rgb(255 0 0 / 50%);
```

### **اشتباه 5: تصور اینکه Alpha رنگ متن را نیز شفاف می‌کند**

کد:

```
<div style="background-color: rgba(255, 0, 0, 0.5);">
    <p>This text is not transparent.</p>
</div>
```

در این مثال فقط پس‌زمینه قرمز شفاف است.

اگر بخواهیم کل عنصر و محتوای آن شفاف شود، باید از `opacity` استفاده کنیم.

### **اشتباه 6: تصور اینکه Alpha صفر به معنای حذف عنصر است**

```
<div style="background-color: rgba(255, 0, 0, 0);">
    <p>Hello World</p>
</div>
```

در این مثال پس‌زمینه نامرئی است، اما عنصر و متن آن همچنان وجود دارند.

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|RGB|مدل رنگی قرمز، سبز و آبی|
|RGBA|مدل RGB همراه با کانال Alpha|
|Red|رنگ قرمز|
|Green|رنگ سبز|
|Blue|رنگ آبی|
|Alpha|کانال کنترل شفافیت|
|Alpha Channel|کانال شفافیت|
|Color Value|مقدار رنگ|
|Color Intensity|شدت رنگ|
|Transparency|شفافیت|
|Opacity|میزان مات بودن|
|Opaque|کاملاً مات|
|Transparent|شفاف|
|Semi-transparent|نیمه‌شفاف|
|Shades of Gray|طیف رنگ خاکستری|
|Additive Color Model|مدل رنگی افزایشی|
|Pixel|کوچک‌ترین واحد قابل کنترل تصویر دیجیتال|
|Subpixel|بخش رنگی تشکیل‌دهنده پیکسل|
|Compositing|ترکیب لایه‌های رنگی|
|Overlay|لایه رویی|
|CMYK|مدل رنگی مورد استفاده در چاپ|
|8-bit|عمق رنگ 8 بیتی|
|24-bit Color|رنگ 24 بیتی|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1: RGB ساده**

یک صفحه HTML بسازید و 3 عنوان با رنگ‌های زیر ایجاد کنید:

- Red
    
- Green
    
- Blue
    

تمام رنگ‌ها باید با `rgb()` مشخص شوند.

### **تمرین 2: ترکیب رنگ‌ها**

با استفاده از RGB رنگ‌های زیر را ایجاد کنید:

- Yellow
    
- Cyan
    
- Magenta
    
- White
    
- Black
    

### **تمرین 3: تعداد رنگ‌ها**

با استفاده از فرمول ریاضی مشخص کنید RGB چند رنگ مختلف می‌تواند ایجاد کند.

توضیح دهید چرا هر کانال دارای `256` مقدار است.

### **تمرین 4: طیف خاکستری**

6 عنصر HTML ایجاد کنید که هرکدام دارای رنگ خاکستری متفاوت باشند.

مقادیر پیشنهادی:

```
rgb(30, 30, 30)
rgb(70, 70, 70)
rgb(110, 110, 110)
rgb(150, 150, 150)
rgb(200, 200, 200)
rgb(240, 240, 240)
```

### **تمرین 5: RGBA ساده**

یک صفحه بسازید که شامل 3 عنصر با رنگ قرمز باشد.

مقدار Alpha آن‌ها:

- `0`
    
- `0.5`
    
- `1`
    

### **تمرین 6: بررسی شفافیت**

5 عنصر با رنگ آبی ایجاد کنید و مقادیر Alpha زیر را به آن‌ها اختصاص دهید:

```
0.1
0.3
0.5
0.7
0.9
```

تأثیر هر مقدار را بررسی کنید.

### **تمرین 7: RGB و RGBA**

دو عنصر ایجاد کنید:

- عنصر اول از RGB استفاده کند.
    
- عنصر دوم از RGBA استفاده کند.
    

رنگ هر دو باید یکسان باشد، اما عنصر دوم نیمه‌شفاف باشد.

### **تمرین 8: RGBA و Opacity**

دو کارت طراحی کنید:

- کارت اول با `rgba()` پس‌زمینه نیمه‌شفاف داشته باشد.
    
- کارت دوم با `opacity` کل محتویات خود را نیمه‌شفاف کند.
    

تفاوت آن‌ها را بررسی کنید.

### **تمرین 9: ترکیب رنگ‌ها با Alpha**

یک عنصر بیرونی با پس‌زمینه آبی بسازید.

داخل آن یک عنصر با پس‌زمینه قرمز و Alpha برابر `0.5` قرار دهید.

سپس توضیح دهید چرا رنگ عنصر داخلی با رنگ قرمز معمولی متفاوت دیده می‌شود.

### **تمرین 10: پروژه کوچک**

یک صفحه با عنوان `RGB Color Gallery` طراحی کنید.

الزامات:

- یک عنوان اصلی داشته باشد.
    
- 3 بخش برای رنگ‌های اصلی RGB داشته باشد.
    
- 3 بخش برای رنگ‌های ترکیبی داشته باشد.
    
- یک بخش برای طیف خاکستری داشته باشد.
    
- یک بخش برای RGBA داشته باشد.
    
- حداقل 5 مقدار Alpha متفاوت نمایش داده شود.
    
- برای هر رنگ مقدار RGB یا RGBA آن نیز نوشته شود.
    
- طراحی صفحه خوانا و منظم باشد.
    

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGB Basic Colors</title>
</head>
<body>

    <h1 style="color: rgb(255, 0, 0);">
        Red
    </h1>

    <h1 style="color: rgb(0, 255, 0);">
        Green
    </h1>

    <h1 style="color: rgb(0, 0, 255);">
        Blue
    </h1>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGB Combinations</title>
</head>
<body>

    <h1 style="background-color: rgb(255, 255, 0);">
        Yellow
    </h1>

    <h1 style="background-color: rgb(0, 255, 255);">
        Cyan
    </h1>

    <h1 style="background-color: rgb(255, 0, 255);">
        Magenta
    </h1>

    <h1 style="background-color: rgb(255, 255, 255);">
        White
    </h1>

    <h1 style="background-color: rgb(0, 0, 0); color: white;">
        Black
    </h1>

</body>
</html>
```

### **پاسخ تمرین 3**

هر کانال RGB دارای `256` مقدار است.

تعداد کل ترکیب‌ها:

\[ 256^3 \]

\[ = 256 \times 256 \times 256 \]

\[ = 16,777,216 \]

بنابراین RGB می‌تواند `16,777,216` رنگ مختلف ایجاد کند.

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Gray Shades</title>
</head>
<body>

    <h1 style="background-color: rgb(30, 30, 30); color: white;">
        Gray 30
    </h1>

    <h1 style="background-color: rgb(70, 70, 70); color: white;">
        Gray 70
    </h1>

    <h1 style="background-color: rgb(110, 110, 110); color: white;">
        Gray 110
    </h1>

    <h1 style="background-color: rgb(150, 150, 150);">
        Gray 150
    </h1>

    <h1 style="background-color: rgb(200, 200, 200);">
        Gray 200
    </h1>

    <h1 style="background-color: rgb(240, 240, 240);">
        Gray 240
    </h1>

</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGBA Basic</title>
</head>
<body>

    <h1 style="background-color: rgba(255, 0, 0, 0);">
        Alpha 0
    </h1>

    <h1 style="background-color: rgba(255, 0, 0, 0.5);">
        Alpha 0.5
    </h1>

    <h1 style="background-color: rgba(255, 0, 0, 1);">
        Alpha 1
    </h1>

</body>
</html>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Blue Transparency</title>
</head>
<body>

    <h1 style="background-color: rgba(0, 0, 255, 0.1);">
        Alpha 0.1
    </h1>

    <h1 style="background-color: rgba(0, 0, 255, 0.3);">
        Alpha 0.3
    </h1>

    <h1 style="background-color: rgba(0, 0, 255, 0.5);">
        Alpha 0.5
    </h1>

    <h1 style="background-color: rgba(0, 0, 255, 0.7);">
        Alpha 0.7
    </h1>

    <h1 style="background-color: rgba(0, 0, 255, 0.9);">
        Alpha 0.9
    </h1>

</body>
</html>
```

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGB vs RGBA</title>
</head>
<body>

    <div style="
        background-color: rgb(255, 0, 0);
        padding: 20px;
    ">
        RGB Red
    </div>

    <br>

    <div style="
        background-color: rgba(255, 0, 0, 0.5);
        padding: 20px;
    ">
        RGBA Red
    </div>

</body>
</html>
```

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>RGBA vs Opacity</title>
</head>
<body>

    <div style="
        background-color: rgba(255, 0, 0, 0.5);
        padding: 20px;
    ">
        <h2>RGBA Card</h2>
        <p>This text is fully opaque.</p>
    </div>

    <br>

    <div style="
        background-color: red;
        opacity: 0.5;
        padding: 20px;
    ">
        <h2>Opacity Card</h2>
        <p>This text is also transparent.</p>
    </div>

</body>
</html>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Alpha Compositing</title>
</head>
<body>

    <div style="
        background-color: blue;
        padding: 40px;
    ">

        <div style="
            background-color: rgba(255, 0, 0, 0.5);
            padding: 30px;
        ">
            Semi-transparent Red
        </div>

    </div>

</body>
</html>
```

رنگ قرمز به دلیل داشتن Alpha برابر `0.5`، به‌صورت نیمه‌شفاف نمایش داده می‌شود. در نتیجه بخشی از رنگ آبی پس‌زمینه نیز دیده می‌شود.

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>RGB Color Gallery</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: rgb(245, 245, 245);
            color: rgb(30, 30, 30);
            padding: 20px;
        }

        .color-box {
            padding: 20px;
            margin-bottom: 15px;
            border: 2px solid rgb(50, 50, 50);
        }
    </style>
</head>
<body>

    <h1>RGB Color Gallery</h1>

    <!-- Primary Colors -->
    <h2>Primary Colors</h2>

    <div class="color-box" style="background-color: rgb(255, 0, 0);">
        <h3>Red</h3>
        <p>rgb(255, 0, 0)</p>
    </div>

    <div class="color-box" style="background-color: rgb(0, 255, 0);">
        <h3>Green</h3>
        <p>rgb(0, 255, 0)</p>
    </div>

    <div class="color-box" style="background-color: rgb(0, 0, 255); color: white;">
        <h3>Blue</h3>
        <p>rgb(0, 0, 255)</p>
    </div>

    <!-- Combined Colors -->
    <h2>Combined Colors</h2>

    <div class="color-box" style="background-color: rgb(255, 255, 0);">
        <h3>Yellow</h3>
        <p>rgb(255, 255, 0)</p>
    </div>

    <div class="color-box" style="background-color: rgb(255, 0, 255);">
        <h3>Magenta</h3>
        <p>rgb(255, 0, 255)</p>
    </div>

    <div class="color-box" style="background-color: rgb(0, 255, 255);">
        <h3>Cyan</h3>
        <p>rgb(0, 255, 255)</p>
    </div>

    <!-- Gray Shades -->
    <h2>Gray Shades</h2>

    <div class="color-box" style="background-color: rgb(60, 60, 60); color: white;">
        <p>rgb(60, 60, 60)</p>
    </div>

    <div class="color-box" style="background-color: rgb(120, 120, 120); color: white;">
        <p>rgb(120, 120, 120)</p>
    </div>

    <div class="color-box" style="background-color: rgb(200, 200, 200);">
        <p>rgb(200, 200, 200)</p>
    </div>

    <!-- RGBA -->
    <h2>RGBA Colors</h2>

    <div class="color-box" style="background-color: rgba(255, 0, 0, 0.2);">
        <p>rgba(255, 0, 0, 0.2)</p>
    </div>

    <div class="color-box" style="background-color: rgba(255, 0, 0, 0.4);">
        <p>rgba(255, 0, 0, 0.4)</p>
    </div>

    <div class="color-box" style="background-color: rgba(255, 0, 0, 0.6);">
        <p>rgba(255, 0, 0, 0.6)</p>
    </div>

    <div class="color-box" style="background-color: rgba(255, 0, 0, 0.8);">
        <p>rgba(255, 0, 0, 0.8)</p>
    </div>

    <div class="color-box" style="background-color: rgba(255, 0, 0, 1);">
        <p>rgba(255, 0, 0, 1)</p>
    </div>

</body>
</html>
```

## **16. سوالات مرور و مصاحبه (Review & Interview Questions)**

1. RGB مخفف چه کلماتی است؟
    
2. مدل RGB چگونه رنگ‌های مختلف را ایجاد می‌کند؟
    
3. تابع `rgb()` چند پارامتر دریافت می‌کند؟
    
4. محدوده مجاز هر کانال RGB چقدر است؟
    
5. برای ایجاد رنگ قرمز با RGB از چه مقادیری استفاده می‌کنیم؟
    
6. برای ایجاد رنگ سفید چه مقادیری لازم است؟
    
7. برای ایجاد رنگ مشکی چه مقادیری لازم است؟
    
8. چرا RGB می‌تواند `16,777,216` رنگ مختلف ایجاد کند؟
    
9. منظور از 24-bit Color چیست؟
    
10. چگونه با RGB طیف‌های مختلف خاکستری ایجاد می‌کنیم؟
    
11. RGBA چه تفاوتی با RGB دارد؟
    
12. Alpha Channel چه کاربردی دارد؟
    
13. محدوده معمول Alpha چقدر است؟
    
14. تفاوت Alpha برابر `0` و `1` چیست؟
    
15. چرا رنگ نیمه‌شفاف به رنگ پس‌زمینه وابسته است؟
    
16. تفاوت `rgba()` و `opacity` چیست؟
    
17. Alpha Compositing چیست؟
    
18. RGB از چه نوع مدل رنگی است؟
    
19. تفاوت RGB و CMYK چیست؟
    
20. چرا RGB در طراحی وب کاربرد زیادی دارد؟
    

## **17. خلاصه فصل (Summary)**

در این فصل با مدل‌های رنگی RGB و RGBA آشنا شدیم.

مهم‌ترین نکات:

- RGB مخفف Red، Green و Blue است.
    
- برای تعیین رنگ RGB از تابع `rgb()` استفاده می‌کنیم.
    
- هر کانال RGB دارای محدوده `0` تا `255` است.
    
- ترکیب 3 کانال RGB می‌تواند `16,777,216` رنگ مختلف ایجاد کند.
    
- برای ایجاد رنگ مشکی از `rgb(0, 0, 0)` استفاده می‌کنیم.
    
- برای ایجاد رنگ سفید از `rgb(255, 255, 255)` استفاده می‌کنیم.
    
- برای ایجاد طیف خاکستری، مقدار هر 3 کانال را برابر قرار می‌دهیم.
    
- RGBA نسخه توسعه‌یافته RGB است.
    
- RGBA علاوه بر 3 کانال رنگی، یک کانال Alpha دارد.
    
- Alpha میزان شفافیت رنگ را کنترل می‌کند.
    
- Alpha برابر `0` به معنای شفافیت کامل و Alpha برابر `1` به معنای مات بودن کامل است.
    
- `rgba()` فقط رنگ مشخص‌شده را شفاف می‌کند، اما `opacity` روی کل عنصر و محتویات آن تأثیر می‌گذارد.
    
- RGB برای نمایشگرهای دیجیتال و طراحی وب کاربرد گسترده‌ای دارد.
    

**نکته نهایی:** RGB برای تعیین رنگ و RGBA برای تعیین رنگ همراه با شفافیت استفاده می‌شود. درک این دو مدل رنگی برای طراحی رابط کاربری و کار با CSS ضروری است.

---