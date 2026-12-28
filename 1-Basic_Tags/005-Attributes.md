# **فصل 5 - ویژگی‌های HTML (HTML Attributes)**

در این فصل با یکی از مفاهیم مهم HTML یعنی **Attribute** آشنا می‌شویم.

ویژگی‌ها اطلاعات اضافی درباره عناصر HTML ارائه می‌دهند و مشخص می‌کنند یک عنصر چگونه عمل کند یا چه اطلاعاتی داشته باشد.

برای مثال، با استفاده از Attribute می‌توانیم:

- مقصد یک لینک را مشخص کنیم.
    
- مسیر یک تصویر را تعیین کنیم.
    
- عرض و ارتفاع تصویر را تنظیم کنیم.
    
- زبان اصلی یک صفحه را مشخص کنیم.
    
- برای یک عنصر توضیحات اضافی قرار دهیم.
    
- استایل ظاهری یک عنصر را تغییر دهیم.
    

## **1. مقدمه**

در فصل‌های قبلی با عناصر HTML مانند `h1`، `p`، `a` و `img` آشنا شدیم.

اکنون می‌خواهیم یاد بگیریم چگونه با استفاده از ویژگی‌ها، اطلاعات بیشتری به این عناصر اضافه کنیم.

برای مثال:

```
<a href="https://example.com">Visit Website</a>
```

در این کد:

- `<a>` عنصر HTML است.
    
- `href` نام ویژگی است.
    
- `https://example.com` مقدار ویژگی است.
    
- `Visit Website` محتوای قابل مشاهده لینک است.
    

بدون `href`، عنصر Anchor مقصد مشخصی برای هدایت کاربر نخواهد داشت.

## **2. توضیح مفهومی (What Are HTML Attributes?)**

### **2.1. Attribute چیست؟**

Attribute یا ویژگی، اطلاعات اضافی درباره یک عنصر HTML ارائه می‌دهد.

ویژگی‌ها معمولاً در تگ آغازین (Start Tag) نوشته می‌شوند و اغلب به شکل جفت نام و مقدار (Name/Value Pair) هستند.

ساختار کلی:

```
<tagname attribute="value">Content</tagname>
```

برای مثال:

```
<p class="description">This is a paragraph.</p>
```

در این مثال:

- `p` نام عنصر است.
    
- `class` نام ویژگی است.
    
- `description` مقدار ویژگی است.
    
- متن داخل عنصر محتوای آن است.
    

### **2.2. محل قرارگیری Attribute**

ویژگی‌ها در تگ آغازین عنصر قرار می‌گیرند.

مثال صحیح:

```
<a href="https://example.com">Visit Example</a>
```

مثال نادرست:

```
<a>href="https://example.com"</a>
```

در مثال دوم، `href` به‌عنوان ویژگی تعریف نشده و فقط بخشی از متن داخل عنصر است.

### **2.3. چند Attribute برای یک عنصر**

یک عنصر HTML می‌تواند چندین ویژگی داشته باشد.

مثال:

```
<img
    src="profile.jpg"
    alt="Profile Picture"
    width="300"
    height="300"
>
```

در این مثال عنصر `img` دارای 4 ویژگی است:

- `src`
    
- `alt`
    
- `width`
    
- `height`
    

ترتیب ویژگی‌ها معمولاً اهمیتی ندارد.

برای مثال، کد زیر نیز معتبر است:

```
<img
    width="300"
    alt="Profile Picture"
    height="300"
    src="profile.jpg"
>
```

### **2.4. تفاوت Tag، Element و Attribute**

این 3 مفهوم را نباید با یکدیگر اشتباه بگیریم.

```
<a href="https://example.com">Visit Example</a>
```

|مفهوم|بخش مربوطه|
|---|---|
|Tag|`<a>` و `</a>`|
|Element|کل ساختار از تگ آغازین تا تگ پایانی|
|Attribute|`href="https://example.com"`|
|Attribute Name|`href`|
|Attribute Value|`https://example.com`|
|Content|`Visit Example`|

نکته: هر Attribute بخشی از تگ آغازین است، اما جزئی از نام تگ محسوب نمی‌شود.

## **3. ویژگی‌های مهم HTML (Common HTML Attributes)**

در HTML ویژگی‌های مختلفی وجود دارند که هرکدام کاربرد مشخصی دارند. در این قسمت ویژگی‌هایی را بررسی می‌کنیم که در صفحه W3Schools معرفی شده‌اند.

### **3.1. ویژگی href**

ویژگی `href` برای مشخص کردن مقصد یک لینک استفاده می‌شود.

این ویژگی معمولاً همراه با عنصر `<a>` به کار می‌رود.

Syntax:

```
<a href="URL">Link Text</a>
```

مثال:

```
<a href="https://example.com">Visit Example</a>
```

در این مثال، با کلیک روی متن `Visit Example`، مرورگر کاربر را به آدرس مشخص‌شده هدایت می‌کند.

مثال دیگر:

```
<a href="about.html">About Us</a>
```

در این حالت مقصد لینک یک فایل HTML دیگر در پروژه است.

### **3.2. ویژگی src**

ویژگی `src` برای مشخص کردن مسیر فایل منبع (Source) استفاده می‌شود.

این ویژگی معمولاً در عناصری مانند `<img>` قرار می‌گیرد.

Syntax:

```
<img src="image.jpg">
```

مثال:

```
<img src="profile.jpg">
```

در این مثال، مرورگر تلاش می‌کند تصویر `profile.jpg` را پیدا و نمایش دهد.

**انواع مسیر در ویژگی src**

برای مشخص کردن مسیر تصویر دو روش اصلی داریم:

**1. Absolute URL**

در این روش آدرس کامل فایل را مشخص می‌کنیم.

```
<img
    src="https://example.com/images/profile.jpg"
    alt="Profile Picture"
>
```

این آدرس شامل اطلاعات کامل مسیر و دامنه است.

**2. Relative URL**

در این روش مسیر تصویر را نسبت به محل فایل فعلی مشخص می‌کنیم.

فرض کنید ساختار پروژه به شکل زیر است:

```
My-Website/
│
├── index.html
│
└── images/
    └── profile.jpg
```

در فایل `index.html` می‌نویسیم:

```
<img src="images/profile.jpg" alt="Profile Picture">
```

در این حالت مرورگر تصویر را از پوشه `images` پیدا می‌کند.

یک نمونه دیگر:

```
<img src="profile.jpg" alt="Profile Picture">
```

در این مثال، مرورگر به دنبال تصویر در همان پوشه‌ای می‌گردد که فایل HTML قرار دارد.

همچنین می‌توان از مسیرهایی استفاده کرد که با `/` شروع می‌شوند:

```
<img src="/images/profile.jpg" alt="Profile Picture">
```

این مسیر نسبت به ریشه وب‌سایت (Website Root) در نظر گرفته می‌شود، نه نسبت به پوشه فایل HTML.

**مقایسه Absolute و Relative URL**

|ویژگی|Absolute URL|Relative URL|
|---|---|---|
|آدرس کامل|دارد|ندارد|
|شامل دامنه|معمولاً دارد|ندارد|
|وابسته به ساختار پوشه‌ها|کمتر|بله|
|مناسب برای فایل‌های داخلی پروژه|معمولاً خیر|بله|
|نمونه|`https://example.com/image.jpg`|`images/image.jpg`|

نکته: برای فایل‌های داخلی یک پروژه معمولاً استفاده از Relative URL انتخاب مناسبی است؛ زیرا با تغییر دامنه وب‌سایت، مسیرهای داخلی همچنان قابل استفاده خواهند بود.

### **3.3. ویژگی width و height**

ویژگی‌های `width` و `height` برای مشخص کردن عرض و ارتفاع تصویر استفاده می‌شوند.

Syntax:

```
<img src="image.jpg" width="500" height="300">
```

در این مثال:

- `width="500"` عرض تصویر را مشخص می‌کند.
    
- `height="300"` ارتفاع تصویر را مشخص می‌کند.
    

مقادیر عددی این ویژگی‌ها در HTML بر حسب CSS Pixel در نظر گرفته می‌شوند.

مثال:

```
<img
    src="product.jpg"
    alt="Product Image"
    width="400"
    height="300"
>
```

**چرا تعیین ابعاد تصویر اهمیت دارد؟**

مشخص کردن ابعاد تصویر می‌تواند به مرورگر کمک کند فضای موردنیاز تصویر را از قبل در نظر بگیرد.

این کار به کاهش جابه‌جایی ناخواسته محتوا هنگام بارگذاری تصویر کمک می‌کند.

نکته: اگر نسبت ابعاد تصویر (Aspect Ratio) را تغییر دهیم، ممکن است تصویر کشیده یا فشرده نمایش داده شود. بنابراین بهتر است نسبت واقعی تصویر حفظ شود.

### **3.4. ویژگی alt**

ویژگی `alt` مخفف Alternative Text است و برای تعریف متن جایگزین تصویر استفاده می‌شود.

Syntax:

```
<img src="image.jpg" alt="Description">
```

مثال:

```
<img
    src="laptop.jpg"
    alt="A laptop on a wooden desk"
>
```

متن جایگزین در شرایط مختلف کاربرد دارد:

- زمانی که تصویر به دلیل خطا بارگذاری نمی‌شود.
    
- زمانی که مرورگر نمی‌تواند تصویر را نمایش دهد.
    
- زمانی که کاربر از Screen Reader استفاده می‌کند.
    

**چرا Alt اهمیت دارد؟**

یکی از اهداف اصلی Alt، بهبود دسترس‌پذیری (Accessibility) وب‌سایت است.

Screen Reader می‌تواند متن جایگزین را برای کاربر بخواند تا مفهوم تصویر را متوجه شود.

**مثال تصویر بدون Alt**

```
<img src="profile.jpg">
```

**مثال تصویر با Alt**

```
<img
    src="profile.jpg"
    alt="Profile photo of John"
>
```

حالت دوم اطلاعات بیشتری درباره تصویر در اختیار کاربران و فناوری‌های کمکی قرار می‌دهد.

**چه زمانی Alt باید خالی باشد؟**

اگر تصویر صرفاً تزئینی باشد و اطلاعات مهمی به محتوا اضافه نکند، می‌توانیم از مقدار خالی استفاده کنیم:

```
<img src="decoration.png" alt="">
```

نکته: Alt خالی با حذف کامل ویژگی Alt یکسان نیست. برای تصاویر تزئینی، وجود `alt=""` به Screen Reader اعلام می‌کند که می‌تواند از آن تصویر صرف‌نظر کند.

### **3.5. ویژگی style**

ویژگی `style` برای اعمال استایل‌های CSS به‌صورت مستقیم روی یک عنصر HTML استفاده می‌شود.

به این روش Inline CSS گفته می‌شود.

Syntax:

```
<tagname style="property: value;">
    Content
</tagname>
```

مثال:

```
<p style="color: red;">This is a red paragraph.</p>
```

در این مثال:

- `style` ویژگی HTML است.
    
- `color` ویژگی CSS است.
    
- `red` مقدار ویژگی CSS است.
    

مثال دیگر:

```
<h1 style="color: blue; font-size: 30px;">
    Hello World!
</h1>
```

در این مثال دو قانون CSS تعریف کرده‌ایم:

- رنگ متن آبی است.
    
- اندازه فونت 30 پیکسل است.
    

**چند نمونه از Style**

```
<p style="color: red;">Red Text</p>

<p style="background-color: yellow;">Yellow Background</p>

<p style="font-size: 20px;">Large Text</p>

<p style="text-align: center;">Centered Text</p>
```

نکته: استفاده از `style` برای مثال‌های ساده و آزمایش سریع مناسب است؛ اما در پروژه‌های بزرگ بهتر است CSS را در فایل جداگانه مدیریت کنیم.

### **3.6. ویژگی lang**

ویژگی `lang` برای مشخص کردن زبان اصلی محتوای یک صفحه وب استفاده می‌شود.

این ویژگی معمولاً داخل عنصر `<html>` قرار می‌گیرد.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<body>
    <h1>Hello World!</h1>
</body>
</html>
```

در این مثال زبان صفحه انگلیسی است.

برای صفحه فارسی:

```
<!DOCTYPE html>
<html lang="fa">
<body>
    <h1>سلام دنیا!</h1>
</body>
</html>
```

**اهمیت ویژگی lang**

مشخص کردن زبان صفحه می‌تواند به موارد زیر کمک کند:

- مرورگرها در تشخیص زبان محتوا.
    
- موتورهای جست‌وجو در درک زبان صفحه.
    
- Screen Readerها در انتخاب تلفظ مناسب.
    
- ابزارهای ترجمه در تشخیص زبان اولیه محتوا.
    

**استفاده از کد کشور**

می‌توانیم در صورت نیاز کد کشور را نیز به کد زبان اضافه کنیم.

برای مثال:

```
<html lang="en-US">
```

در این مثال:

- `en` زبان انگلیسی را مشخص می‌کند.
    
- `US` منطقه یا کشور ایالات متحده را مشخص می‌کند.
    

چند نمونه دیگر:

|مقدار lang|زبان یا منطقه|
|---|---|
|`en`|انگلیسی|
|`en-US`|انگلیسی ایالات متحده|
|`en-GB`|انگلیسی بریتانیا|
|`fa`|فارسی|
|`de`|آلمانی|
|`fr`|فرانسوی|
|`ar`|عربی|

برای یک صفحه فارسی معمولاً از مقدار زیر استفاده می‌کنیم:

```
<html lang="fa" dir="rtl">
```

در این مثال `lang` زبان محتوا و `dir` جهت نوشتار را مشخص می‌کند.

### **3.7. ویژگی title**

ویژگی `title` اطلاعات اضافی درباره یک عنصر HTML ارائه می‌دهد.

در بسیاری از مرورگرهای دسکتاپ، مقدار این ویژگی هنگام قرار گرفتن نشانگر ماوس روی عنصر به شکل Tooltip نمایش داده می‌شود.

Syntax:

```
<tagname title="Extra Information">
    Content
</tagname>
```

مثال:

```
<p title="This is a tooltip">
    This is a paragraph.
</p>
```

وقتی نشانگر ماوس را روی پاراگراف قرار دهید، ممکن است متن زیر نمایش داده شود:

```
This is a tooltip
```

مثال دیگر:

```
<button title="Save your changes">
    Save
</button>
```

در این مثال، ویژگی `title` توضیحی درباره عملکرد دکمه ارائه می‌دهد.

نکته: `title` جایگزین مناسبی برای متن قابل مشاهده، Label یا توضیحات ضروری رابط کاربری نیست؛ زیرا Tooltip آن در همه دستگاه‌ها و روش‌های تعامل به یک شکل در دسترس نیست.

## **4. قوانین نوشتن Attributeها (HTML Attribute Rules)**

### **4.1. استفاده از حروف کوچک (Lowercase Attributes)**

HTML نسبت به حروف بزرگ و کوچک نام Attributeها حساس نیست.

برای مثال، موارد زیر از نظر HTML معادل هستند:

```
<p title="Description">Hello</p>
```

```
<p TITLE="Description">Hello</p>
```

```
<p TiTlE="Description">Hello</p>
```

با این حال، بهتر است همیشه نام ویژگی‌ها را با حروف کوچک بنویسیم.

روش پیشنهادی:

```
<p title="Description">Hello</p>
```

دلایل استفاده از حروف کوچک:

- خوانایی بهتر کد.
    
- یکپارچگی در پروژه.
    
- هماهنگی با استانداردهای رایج HTML.
    
- سازگاری بهتر با سبک نگارش XHTML.
    

### **4.2. استفاده از Quotation Marks**

مقدار Attributeها بهتر است همیشه داخل علامت نقل‌قول قرار بگیرد.

در HTML استفاده از Quotation Marks در بعضی شرایط اجباری نیست؛ اما استفاده از آن‌ها روش استاندارد و مطمئن‌تری است.

**روش صحیح و پیشنهادی:**

```
<a href="https://example.com">Visit Example</a>
```

**روش بدون Quotation Marks:**

```
<a href=https://example.com>Visit Example</a>
```

مثال دوم در شرایط خاص معتبر است، اما بهتر است از آن استفاده نکنیم.

### **4.3. چرا Quotation Marks اهمیت دارند؟**

فرض کنید مقدار یک ویژگی شامل چند کلمه باشد.

مثال:

```
<p title="Description of W3Schools">
    Welcome!
</p>
```

در این حالت تمام عبارت `Description of W3Schools` به‌عنوان مقدار ویژگی شناخته می‌شود.

اما اگر علامت نقل‌قول را حذف کنیم:

```
<p title=Description of W3Schools>
    Welcome!
</p>
```

مرورگر مقدار ویژگی را به شکل مورد انتظار تفسیر نمی‌کند و بخش‌های بعدی ممکن است به‌عنوان Attributeهای جداگانه در نظر گرفته شوند.

بنابراین همیشه مقدار ویژگی‌ها را داخل Quotation Marks قرار دهید.

### **4.4. Single Quotes و Double Quotes**

برای مشخص کردن مقدار Attribute می‌توانیم از دو نوع علامت نقل‌قول استفاده کنیم:

- Double Quotes: `" "`
    
- Single Quotes: `' '`
    

**استفاده از Double Quotes**

```
<p title="Hello World">
    Welcome!
</p>
```

**استفاده از Single Quotes**

```
<p title='Hello World'>
    Welcome!
</p>
```

هر دو روش معتبر هستند.

با این حال، استفاده از Double Quotes رایج‌تر است.

### **4.5. ترکیب Single Quotes و Double Quotes**

گاهی مقدار یک Attribute خودش شامل علامت نقل‌قول است.

در چنین شرایطی می‌توانیم از نوع متفاوتی از Quotation Marks برای محصور کردن مقدار استفاده کنیم.

مثال:

```
<p title='John "ShotGun" Nelson'>
    User Information
</p>
```

در این مثال:

- Single Quotes مقدار ویژگی را محصور کرده‌اند.
    
- Double Quotes بخشی از مقدار ویژگی هستند.
    

حالت برعکس نیز معتبر است:

```
<p title="John 'ShotGun' Nelson">
    User Information
</p>
```

نکته: اگر بخواهیم از یک نوع علامت نقل‌قول در داخل همان مقدار استفاده کنیم، باید آن را به شکل مناسب Escape کنیم.

## **5. مثال‌های آموزشی (Examples)**

### **Example 1: استفاده از href**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Website</h1>

    <a href="https://example.com">
        Visit Example
    </a>
</body>
</html>
```

هدف: مشخص کردن مقصد یک لینک با استفاده از `href`.

### **Example 2: استفاده از src و alt**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My Profile</h1>

    <img
        src="profile.jpg"
        alt="My Profile Picture"
    >
</body>
</html>
```

هدف: نمایش تصویر و تعریف متن جایگزین آن.

### **Example 3: استفاده از width و height**

```
<!DOCTYPE html>
<html>
<body>
    <h1>Product</h1>

    <img
        src="product.jpg"
        alt="Product Image"
        width="400"
        height="300"
    >
</body>
</html>
```

هدف: تعیین ابعاد تصویر.

### **Example 4: استفاده از style**

```
<!DOCTYPE html>
<html>
<body>
    <h1 style="color: blue;">
        Welcome
    </h1>

    <p style="font-size: 20px;">
        This is a paragraph.
    </p>
</body>
</html>
```

هدف: اعمال استایل مستقیم به عناصر.

### **Example 5: استفاده از lang**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه فارسی</title>
</head>
<body>
    <h1>سلام دنیا!</h1>

    <p>این یک صفحه فارسی است.</p>
</body>
</html>
```

هدف: مشخص کردن زبان و جهت نوشتار صفحه.

### **Example 6: استفاده از title**

```
<!DOCTYPE html>
<html>
<body>
    <h1 title="Main Page Heading">
        Welcome
    </h1>

    <p title="Additional Information">
        Move your mouse over this paragraph.
    </p>
</body>
</html>
```

هدف: اضافه کردن اطلاعات تکمیلی به عناصر.

## **6. مثال‌های کاربردی (Practical Examples)**

### **6.1. ساخت کارت معرفی شخصی**

در این مثال از چند Attribute مختلف برای ساخت یک بخش معرفی استفاده می‌کنیم.

ساختار پروژه:

```
Personal-Website/
│
├── index.html
│
└── images/
    └── profile.jpg
```

کد:

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>معرفی شخصی</title>
</head>
<body>
    <h1 title="نام و مشخصات من">
        معرفی من
    </h1>

    <img
        src="images/profile.jpg"
        alt="تصویر پروفایل من"
        width="200"
        height="200"
    >

    <h2>نام من</h2>

    <p style="color: blue;">
        من یک توسعه‌دهنده وب هستم.
    </p>

    <a href="about.html" title="اطلاعات بیشتر درباره من">
        درباره من
    </a>
</body>
</html>
```

در این مثال از Attributeهای زیر استفاده شده است:

- `lang`
    
- `dir`
    
- `charset`
    
- `title`
    
- `src`
    
- `alt`
    
- `width`
    
- `height`
    
- `style`
    
- `href`
    

### **6.2. ساخت صفحه معرفی محصول**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Page</title>
</head>
<body>
    <h1 title="Product Name">
        Laptop X
    </h1>

    <img
        src="images/laptop.jpg"
        alt="Laptop X with silver design"
        width="400"
        height="300"
    >

    <p style="color: green;">
        Available Now
    </p>

    <p>
        A powerful laptop for everyday work.
    </p>

    <a href="details.html" title="View product details">
        Product Details
    </a>
</body>
</html>
```

### **6.3. ساخت صفحه آموزشی فارسی**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>آموزش HTML</title>
</head>
<body>
    <h1 title="عنوان اصلی صفحه">
        آموزش HTML
    </h1>

    <p style="color: blue;">
        HTML زبان نشانه‌گذاری صفحات وب است.
    </p>

    <img
        src="images/html-logo.png"
        alt="لوگوی HTML"
        width="150"
        height="150"
    >

    <h2>منابع آموزشی</h2>

    <a href="lessons.html" title="مشاهده درس‌های HTML">
        مشاهده درس‌ها
    </a>
</body>
</html>
```

## **7. اشتباهات رایج (Common Mistakes)**

### **7.1. نوشتن Attribute خارج از Start Tag**

اشتباه:

```
<a>
    href="https://example.com"
    Visit Website
</a>
```

صحیح:

```
<a href="https://example.com">
    Visit Website
</a>
```

### **7.2. فراموش کردن Quotation Marks**

اشتباه:

```
<p title=My Description>
    Hello World!
</p>
```

صحیح:

```
<p title="My Description">
    Hello World!
</p>
```

### **7.3. استفاده از نام اشتباه برای Attribute**

اشتباه:

```
<img source="profile.jpg">
```

صحیح:

```
<img src="profile.jpg" alt="Profile">
```

نام ویژگی مسیر تصویر `src` است، نه `source`.

### **7.4. اشتباه گرفتن src و href**

این دو ویژگی کاربرد متفاوتی دارند.

```
<a href="about.html">About Us</a>
```

`href` مقصد یک لینک را مشخص می‌کند.

```
<img src="profile.jpg" alt="Profile">
```

`src` مسیر منبعی را مشخص می‌کند که باید در صفحه بارگذاری شود.

### **7.5. فراموش کردن Alt**

اشتباه:

```
<img src="product.jpg">
```

روش بهتر:

```
<img src="product.jpg" alt="Product Image">
```

برای تصاویر محتوایی، متن جایگزین مناسب در دسترس‌پذیری اهمیت دارد.

### **7.6. استفاده از مسیر اشتباه تصویر**

فرض کنید ساختار پروژه به شکل زیر است:

```
Project/
│
├── index.html
│
└── images/
    └── logo.png
```

مسیر اشتباه:

```
<img src="logo.png" alt="Logo">
```

مسیر صحیح:

```
<img src="images/logo.png" alt="Logo">
```

### **7.7. اشتباه گرفتن style و Attributeهای CSS**

مثال اشتباه:

```
<p color="red">Hello World</p>
```

مثال صحیح:

```
<p style="color: red;">Hello World</p>
```

در این مثال `style` ویژگی HTML است و `color` یک ویژگی CSS محسوب می‌شود.

### **7.8. استفاده نکردن از lang**

روش پیشنهادی:

```
<html lang="fa">
```

بهتر است زبان اصلی محتوای صفحه را مشخص کنیم تا مرورگرها و فناوری‌های کمکی بتوانند اطلاعات مناسب‌تری درباره زبان صفحه داشته باشند.

## **8. نکات تکمیلی (Beyond the Source)**

### **8.1. Global Attributes چیست؟**

علاوه بر ویژگی‌هایی که برای عناصر خاص استفاده می‌شوند، HTML دارای ویژگی‌هایی است که می‌توانند روی بسیاری از عناصر مختلف استفاده شوند.

به این ویژگی‌ها Global Attributes گفته می‌شود.

چند نمونه:

- `id`
    
- `class`
    
- `style`
    
- `title`
    
- `lang`
    
- `hidden`
    
- `dir`
    
- `tabindex`
    

مثال:

```
<h1 id="main-title" class="heading" title="Main Heading">
    Welcome
</h1>
```

در این مثال:

- `id` برای شناسایی یک عنصر استفاده شده است.
    
- `class` برای گروه‌بندی عناصر استفاده می‌شود.
    
- `title` اطلاعات اضافی ارائه می‌دهد.
    

ویژگی‌های Global Attributes را در فصل‌های بعدی به‌صورت جداگانه بررسی می‌کنیم.

### **8.2. Boolean Attributes چیست؟**

برخی Attributeها برای فعال یا غیرفعال کردن یک قابلیت استفاده می‌شوند و به آن‌ها Boolean Attributes گفته می‌شود.

در این ویژگی‌ها، وجود Attribute به معنی فعال بودن آن است.

مثال:

```
<input type="text" disabled>
```

در این مثال وجود `disabled` باعث غیرفعال شدن ورودی می‌شود.

حالت‌های زیر نیز معتبر هستند:

```
<input type="text" disabled>
```

```
<input type="text" disabled="">
```

```
<input type="text" disabled="disabled">
```

اما روش ساده و رایج‌تر همان حالت اول است.

چند نمونه دیگر:

```
<input type="checkbox" checked>

<input type="text" readonly>

<button disabled>Submit</button>
```

نکته: ویژگی‌های Boolean مانند `disabled` و `checked` با ویژگی‌هایی مانند `href` یا `src` که مقدار مشخصی دریافت می‌کنند، متفاوت هستند.

### **8.3. تفاوت HTML Attribute و DOM Property**

این دو مفهوم به یکدیگر مرتبط هستند، اما کاملاً یکسان نیستند.

**HTML Attribute**

مقداری است که در ساختار HTML نوشته می‌شود.

```
<input id="username" value="John">
```

در این مثال:

- `id` یک HTML Attribute است.
    
- `value` نیز یک HTML Attribute است.
    

**DOM Property**

هنگامی که مرورگر HTML را پردازش می‌کند، برای عناصر DOM Object ایجاد می‌کند. این اشیا دارای Propertyهای مختلف هستند.

برای مثال، در JavaScript می‌توانیم به شکل زیر به مقدار یک ورودی دسترسی داشته باشیم:

```
const input = document.getElementById("username");

console.log(input.value);
```

تفاوت مهم این است که بعضی Propertyها می‌توانند با تغییر وضعیت عنصر در مرورگر تغییر کنند، بدون اینکه مقدار Attribute اولیه نیز تغییر کرده باشد.

این موضوع در هنگام کار با JavaScript اهمیت زیادی دارد.

### **8.4. تفاوت Attribute و CSS Property**

این دو مفهوم را نیز نباید اشتباه بگیریم.

|HTML Attribute|CSS Property|
|---|---|
|`style`|`color`|
|`width`|`width`|
|`height`|`height`|
|`class`|`background-color`|

مثال:

```
<p style="color: red;">
    Hello World!
</p>
```

در این مثال:

- `style` یک HTML Attribute است.
    
- `color` یک CSS Property است.
    
- `red` مقدار CSS Property است.
    

### **8.5. چرا استفاده از Relative URL پیشنهاد می‌شود؟**

فرض کنید پروژه‌ای با دامنه زیر داریم:

```
https://example.com/
```

و تصویر ما در مسیر زیر قرار دارد:

```
https://example.com/images/logo.png
```

اگر از Absolute URL استفاده کنیم:

```
<img src="https://example.com/images/logo.png" alt="Logo">
```

با تغییر دامنه پروژه، ممکن است مجبور شویم آدرس تمام تصاویر را تغییر دهیم.

اما اگر از Relative URL استفاده کنیم:

```
<img src="images/logo.png" alt="Logo">
```

در بسیاری از شرایط، با تغییر دامنه نیازی به تغییر مسیر تصویر نخواهیم داشت.

## **9. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Attribute|ویژگی عنصر HTML|
|Attribute Name|نام ویژگی|
|Attribute Value|مقدار ویژگی|
|Name/Value Pair|جفت نام و مقدار|
|Start Tag|تگ آغازین|
|href|ویژگی تعیین مقصد لینک|
|src|ویژگی تعیین مسیر منبع|
|Absolute URL|آدرس کامل|
|Relative URL|آدرس نسبی|
|width|عرض|
|height|ارتفاع|
|alt|متن جایگزین|
|Alternative Text|متن جایگزین|
|style|ویژگی اعمال CSS مستقیم|
|lang|زبان سند|
|title|اطلاعات اضافی عنصر|
|Tooltip|راهنمای کوچک شناور|
|Lowercase|حروف کوچک|
|Uppercase|حروف بزرگ|
|Quotation Marks|علامت نقل‌قول|
|Double Quotes|نقل‌قول دوتایی|
|Single Quotes|نقل‌قول تکی|
|Global Attributes|ویژگی‌های عمومی HTML|
|Boolean Attributes|ویژگی‌های منطقی|
|DOM Property|ویژگی شیء DOM|
|CSS Property|ویژگی CSS|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Aspect Ratio|نسبت ابعاد|

## **10. تمرین‌ها (Exercises)**

### **تمرین 1: تشخیص Attribute**

کد زیر را بررسی کنید:

```
<a href="https://example.com" title="Visit Website">
    Example
</a>
```

به سؤالات پاسخ دهید:

1. نام عنصر چیست؟
    
2. چند Attribute در این عنصر وجود دارد؟
    
3. نام Attribute اول چیست؟
    
4. مقدار Attribute اول چیست؟
    
5. نام Attribute دوم چیست؟
    
6. محتوای عنصر چیست؟
    

### **تمرین 2: اصلاح کد**

کدهای زیر دارای اشتباه هستند. آن‌ها را اصلاح کنید.

**A**

```
<a>href="https://example.com"</a>
```

**B**

```
<img source="profile.jpg">
```

**C**

```
<p title=My Description>
    Hello World
</p>
```

**D**

```
<img src="logo.png" width="200">
```

کد D را طوری تکمیل کنید که متن جایگزین نیز داشته باشد.

### **تمرین 3: استفاده از Image Attributes**

یک تصویر با ویژگی‌های زیر ایجاد کنید:

- مسیر تصویر: `images/product.jpg`
    
- متن جایگزین: `Product Image`
    
- عرض: `400`
    
- ارتفاع: `300`
    

### **تمرین 4: استفاده از lang**

یک سند HTML فارسی ایجاد کنید که:

- زبان آن فارسی باشد.
    
- جهت نوشتار آن راست به چپ باشد.
    
- Encoding آن UTF-8 باشد.
    
- یک Heading و یک Paragraph داشته باشد.
    

### **تمرین 5: استفاده از style و title**

یک صفحه ایجاد کنید که شامل موارد زیر باشد:

- یک Heading آبی.
    
- یک Paragraph با اندازه فونت 20 پیکسل.
    
- یک Paragraph دارای Tooltip.
    
- یک دکمه با توضیح Tooltip.
    

### **تمرین 6: Absolute و Relative URL**

ساختار پروژه زیر را در نظر بگیرید:

```
Website/
│
├── index.html
│
├── about.html
│
└── images/
    ├── logo.png
    └── profile.jpg
```

برای هر مورد مسیر صحیح را بنویسید:

1. نمایش `logo.png` با Relative URL.
    
2. نمایش `profile.jpg` با Relative URL.
    
3. ایجاد لینک از `index.html` به `about.html`.
    
4. نمایش یک تصویر با Absolute URL فرضی.
    

### **تمرین 7: پروژه ترکیبی Attributeها**

یک صفحه معرفی شخصی بسازید که حداقل از Attributeهای زیر استفاده کند:

- `lang`
    
- `dir`
    
- `title`
    
- `src`
    
- `alt`
    
- `width`
    
- `height`
    
- `style`
    
- `href`
    

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

1. نام عنصر: `a`
    
2. تعداد Attributeها: `2`
    
3. Attribute اول: `href`
    
4. مقدار آن: `https://example.com`
    
5. Attribute دوم: `title`
    
6. محتوای عنصر: `Example`
    

### **پاسخ تمرین 2**

**A - اصلاح‌شده:**

```
<a href="https://example.com">Visit Example</a>
```

**B - اصلاح‌شده:**

```
<img src="profile.jpg" alt="Profile Picture">
```

**C - اصلاح‌شده:**

```
<p title="My Description">
    Hello World
</p>
```

**D - اصلاح‌شده:**

```
<img
    src="logo.png"
    alt="Website Logo"
    width="200"
>
```

### **پاسخ تمرین 3**

```
<img
    src="images/product.jpg"
    alt="Product Image"
    width="400"
    height="300"
>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه فارسی</title>
</head>
<body>
    <h1>سلام دنیا!</h1>

    <p>این یک صفحه HTML فارسی است.</p>
</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Attributes</title>
</head>
<body>
    <h1 style="color: blue;">
        Welcome
    </h1>

    <p style="font-size: 20px;">
        This is a large paragraph.
    </p>

    <p title="This is a tooltip">
        Move your mouse over this paragraph.
    </p>

    <button title="Click to save">
        Save
    </button>
</body>
</html>
```

### **پاسخ تمرین 6**

**1. نمایش logo.png**

```
<img src="images/logo.png" alt="Logo">
```

**2. نمایش profile.jpg**

```
<img src="images/profile.jpg" alt="Profile">
```

**3. لینک به about.html**

```
<a href="about.html">About Us</a>
```

**4. نمایش تصویر با Absolute URL**

```
<img
    src="https://example.com/images/product.jpg"
    alt="Product Image"
>
```

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>صفحه شخصی من</title>
</head>
<body>
    <h1 title="نام و مشخصات من">
        معرفی من
    </h1>

    <img
        src="images/profile.jpg"
        alt="تصویر پروفایل من"
        width="200"
        height="200"
    >

    <p style="color: blue;">
        من در حال یادگیری HTML هستم.
    </p>

    <a href="about.html" title="اطلاعات بیشتر درباره من">
        درباره من
    </a>
</body>
</html>
```

## **12. پروژه کوچک (Mini Project)**

Mini Project

**عنوان پروژه: ساخت صفحه معرفی محصول با HTML Attributes**

در این پروژه باید یک صفحه معرفی محصول بسازید و از ویژگی‌های مختلف HTML استفاده کنید.

ساختار پروژه:

```
Product-Page/
│
├── index.html
│
├── about.html
│
└── images/
    └── product.jpg
```

**الزامات پروژه:**

**1. تنظیمات سند**

- زبان صفحه را مشخص کنید.
    
- جهت نوشتار را تنظیم کنید.
    
- Encoding را روی UTF-8 قرار دهید.
    
- برای صفحه یک Title تعریف کنید.
    

**2. معرفی محصول**

- یک Heading اصلی ایجاد کنید.
    
- یک Paragraph برای توضیحات محصول بنویسید.
    
- از `style` برای تغییر رنگ یا اندازه متن استفاده کنید.
    

**3. تصویر محصول**

- تصویر محصول را نمایش دهید.
    
- از `src` برای تعیین مسیر تصویر استفاده کنید.
    
- برای تصویر `alt` مناسب تعریف کنید.
    
- ابعاد تصویر را با `width` و `height` مشخص کنید.
    

**4. لینک‌ها**

- یک لینک به صفحه `about.html` ایجاد کنید.
    
- برای لینک از `title` استفاده کنید.
    

**5. بررسی نهایی**

- تمام Attributeها را بررسی کنید.
    
- مسیر تصویر را آزمایش کنید.
    
- لینک داخلی را بررسی کنید.
    
- مطمئن شوید متن فارسی به‌درستی نمایش داده می‌شود.
    

## **13. سؤالات ارزیابی و مصاحبه (Review Questions)**

**1. Attribute در HTML چیست؟**

ویژگی‌ای است که اطلاعات اضافی درباره یک عنصر HTML ارائه می‌دهد.

**2. Attributeها در کدام قسمت عنصر قرار می‌گیرند؟**

در Start Tag.

**3. ساختار معمول یک Attribute چگونه است؟**

به شکل `name="value"`.

**4. کاربرد href چیست؟**

برای مشخص کردن مقصد لینک.

**5. کاربرد src چیست؟**

برای مشخص کردن مسیر منبعی مانند تصویر.

**6. تفاوت Absolute URL و Relative URL چیست؟**

Absolute URL آدرس کامل را مشخص می‌کند؛ Relative URL مسیر را نسبت به محل فایل یا ریشه وب‌سایت مشخص می‌کند.

**7. کاربرد alt چیست؟**

برای تعریف متن جایگزین تصویر و کمک به دسترس‌پذیری.

**8. کاربرد style چیست؟**

برای اعمال مستقیم CSS به یک عنصر HTML.

**9. کاربرد lang چیست؟**

برای مشخص کردن زبان محتوای صفحه.

**10. کاربرد title چیست؟**

برای ارائه اطلاعات اضافی درباره یک عنصر که معمولاً در مرورگر به شکل Tooltip نمایش داده می‌شود.

**11. آیا نام Attributeها به حروف بزرگ و کوچک حساس است؟**

در HTML خیر، اما استفاده از حروف کوچک توصیه می‌شود.

**12. آیا استفاده از Quotation Marks اجباری است؟**

در همه شرایط خیر، اما استفاده از آن‌ها روش پیشنهادی و مطمئن‌تری است.

**13. تفاوت Single Quotes و Double Quotes چیست؟**

هر دو برای محصور کردن مقدار Attribute معتبر هستند؛ Double Quotes رایج‌تر است.

**14. آیا یک عنصر می‌تواند چند Attribute داشته باشد؟**

بله، یک عنصر می‌تواند چند ویژگی داشته باشد.

**15. Boolean Attribute چیست؟**

ویژگی‌ای است که وجود آن به معنی فعال بودن یک قابلیت است؛ مانند `disabled` و `checked`.

**پایان فصل 4 - HTML Attributes**