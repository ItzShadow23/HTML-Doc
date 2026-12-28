# **فصل 57 - راهنمای سبک کدنویسی HTML (HTML Style Guide)**

## **1. مقدمه**

نوشتن کد HTML فقط به معنی استفاده صحیح از تگ‌ها و ویژگی‌ها نیست؛ بلکه نحوه سازمان‌دهی و قالب‌بندی کد نیز اهمیت زیادی دارد.

وقتی یک پروژه کوچک است، ممکن است نوشتن کد بدون نظم مشکل خاصی ایجاد نکند؛ اما با بزرگ‌تر شدن پروژه و اضافه‌شدن فایل‌ها و توسعه‌دهندگان دیگر، خوانایی و یکپارچگی کد اهمیت بیشتری پیدا می‌کند.

**HTML Style Guide** مجموعه‌ای از توصیه‌ها و قراردادهای کدنویسی (Coding Conventions) است که کمک می‌کند:

- کدها خواناتر و قابل فهم‌تر باشند.
    
- نگهداری و توسعه پروژه آسان‌تر شود.
    
- اعضای تیم از یک الگوی مشترک استفاده کنند.
    
- خطاهای ناشی از ساختار نامنظم کاهش پیدا کنند.
    
- تغییر و بررسی کد در آینده ساده‌تر باشد.
    

نکته مهم: بسیاری از موارد این فصل الزام فنی HTML نیستند؛ بلکه Best Practice یا بهترین روش‌های پیشنهادی برای نوشتن کد استاندارد و تمیز هستند.

## **2. اعلام نوع سند با DOCTYPE**

هر سند HTML باید با اعلام نوع سند (Document Type Declaration) شروع شود.

```
<!DOCTYPE html>
```

این دستور به مرورگر اعلام می‌کند که سند باید مطابق استاندارد HTML5 پردازش شود.

ساختار ابتدایی یک سند:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Website</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

نکات:

- `DOCTYPE` یک دستور اعلام نوع سند است، نه یک عنصر HTML.
    
- این دستور باید در ابتدای سند قرار بگیرد.
    
- در HTML5 نیازی به نوشتن نسخه یا آدرس DTD نیست.
    
- حذف آن ممکن است باعث شود مرورگر وارد حالت Quirks Mode شود و برخی رفتارهای قدیمی سازگاری را اعمال کند.
    

## **3. استفاده از حروف کوچک برای نام عناصر**

HTML نسبت به بزرگی و کوچکی حروف در نام عناصر حساس نیست؛ بنابراین این دو نمونه در HTML یکسان تفسیر می‌شوند:

```
<P>Hello World</P>
```

```
<p>Hello World</p>
```

بااین‌حال، توصیه می‌شود همیشه نام عناصر را با حروف کوچک بنویسید.

روش پیشنهادی

```
<body>
  <h1>Welcome</h1>
  <p>This is a paragraph.</p>
</body>
```

روش نامناسب

```
<BODY>
  <H1>Welcome</H1>
  <P>This is a paragraph.</P>
</BODY>
```

دلایل استفاده از حروف کوچک:

- ظاهر یکپارچه‌تری دارد.
    
- خواندن و تایپ آن آسان‌تر است.
    
- با قرارداد رایج در پروژه‌های HTML سازگار است.
    
- ترکیب حروف بزرگ و کوچک را حذف می‌کند.
    

## **4. بستن تمام عناصر HTML**

بعضی عناصر HTML دارای تگ پایانی هستند و باید بسته شوند.

مثلاً:

```
<p>This is a paragraph.</p>
```

در HTML ممکن است مرورگر در شرایط مشخص بتواند تگ پایانی برخی عناصر را به‌صورت ضمنی تشخیص دهد؛ اما بهتر است عناصر دارای تگ پایانی را همیشه به‌درستی ببندید.

روش پیشنهادی

```
<section>
  <p>First paragraph.</p>
  <p>Second paragraph.</p>
</section>
```

روش نامناسب

```
<section>
  <p>First paragraph.
  <p>Second paragraph.
</section>
```

مزایای بستن صحیح عناصر:

- ساختار درختی HTML واضح‌تر می‌شود.
    
- احتمال ایجاد خطا در تو در تو بودن عناصر کاهش پیدا می‌کند.
    
- تغییر و نگهداری کد ساده‌تر می‌شود.
    
- ابزارهای ویرایش و بررسی کد بهتر می‌توانند ساختار را تحلیل کنند.
    

### **4.1. عناصر بدون تگ پایانی (Void Elements)**

بعضی عناصر HTML محتوای داخلی ندارند و به همین دلیل تگ پایانی برای آن‌ها تعریف نشده است.

به این عناصر Void Elements گفته می‌شود.

مثال:

```
<img src="photo.jpg" alt="A landscape">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
```

موارد زیر از عناصر Void هستند:

- `<area>`
    
- `<base>`
    
- `<br>`
    
- `<col>`
    
- `<embed>`
    
- `<hr>`
    
- `<img>`
    
- `<input>`
    
- `<link>`
    
- `<meta>`
    
- `<source>`
    
- `<track>`
    
- `<wbr>`
    

نکته: برای عناصر Void نباید تگ پایانی مانند `</img>` بنویسید.

در HTML5 استفاده از اسلش انتهایی نیز اختیاری است:

```
<img src="photo.jpg" alt="A landscape">
```

این نمونه نیز معتبر است:

```
<img src="photo.jpg" alt="A landscape" />
```

اما در HTML معمولی، بهتر است از شکل اول استفاده کنید.

## **5. استفاده از حروف کوچک برای نام ویژگی‌ها**

نام ویژگی‌های HTML (Attributes) نیز می‌توانند با حروف بزرگ یا کوچک نوشته شوند.

مثلاً:

```
<a HREF="https://example.com">Visit Website</a>
```

از نظر HTML معتبر است؛ اما بهتر است نام ویژگی‌ها را با حروف کوچک بنویسید.

روش پیشنهادی

```
<a href="https://example.com">Visit Website</a>
```

روش نامناسب

```
<a HREF="https://example.com">Visit Website</a>
```

این قرارداد باعث می‌شود نام عناصر و ویژگی‌ها از یک الگوی ثابت پیروی کنند.

## **6. قرار دادن مقدار ویژگی‌ها داخل کوتیشن**

مقدار ویژگی‌های HTML (Attribute Values) بهتر است همیشه داخل کوتیشن قرار بگیرد.

در HTML، کوتیشن برای بعضی مقادیر ساده اجباری نیست؛ اما استفاده از آن خوانایی و قابلیت اطمینان کد را افزایش می‌دهد.

روش پیشنهادی

```
<table class="striped">
  <tr>
    <td>Ali</td>
  </tr>
</table>
```

روش نامناسب

```
<table class=striped>
  <tr>
    <td>Ali</td>
  </tr>
</table>
```

اگر مقدار ویژگی شامل فاصله باشد، قرار دادن آن داخل کوتیشن ضروری است.

نمونه نادرست:

```
<div class=main container>
  Content
</div>
```

مرورگر مقدار `class` را فقط `main` در نظر می‌گیرد و `container` را به‌عنوان بخش دیگری از کد تفسیر می‌کند.

نمونه صحیح:

```
<div class="main container">
  Content
</div>
```

### **6.1. کوتیشن تکی یا دوتایی؟**

HTML هر دو نوع کوتیشن را پشتیبانی می‌کند:

```
<p class="message">Hello</p>
```

```
<p class='message'>Hello</p>
```

هر دو معتبر هستند؛ اما بهتر است در کل پروژه فقط از یک سبک استفاده کنید.

پیشنهاد رایج:

```
<p class="message">Hello</p>
```

یعنی استفاده از Double Quotes.

## **7. استفاده از ویژگی‌های alt، width و height برای تصاویر**

هنگام استفاده از عنصر `<img>` بهتر است ویژگی‌های `alt`، `width` و `height` را مشخص کنید.

مثال:

```
<img
  src="images/html-logo.png"
  alt="HTML logo"
  width="128"
  height="128"
>
```

### **7.1. ویژگی alt**

ویژگی `alt` متن جایگزین تصویر (Alternative Text) را مشخص می‌کند.

```
<img src="profile.jpg" alt="A person standing in a park">
```

کاربردهای `alt`:

- اگر تصویر بارگذاری نشود، متن جایگزین می‌تواند نمایش داده شود.
    
- Screen Readerها از آن برای توصیف تصویر استفاده می‌کنند.
    
- به درک محتوای تصویر توسط ابزارهای کمکی کمک می‌کند.
    

برای تصاویر تزئینی که اطلاعاتی به محتوا اضافه نمی‌کنند، معمولاً باید مقدار خالی استفاده شود:

```
<img src="decoration.png" alt="">
```

نکته: نوشتن `alt` به معنی توضیح طولانی و غیرضروری تصویر نیست. متن جایگزین باید متناسب با هدف و محتوای تصویر باشد.

### **7.2. ویژگی‌های width و height**

این ویژگی‌ها ابعاد ذاتی تصویر را بر حسب پیکسل مشخص می‌کنند.

```
<img
  src="product.jpg"
  alt="Wireless keyboard"
  width="400"
  height="300"
>
```

مشخص کردن ابعاد تصویر کمک می‌کند مرورگر پیش از بارگذاری کامل تصویر، فضای موردنیاز آن را رزرو کند.

مزایا:

- کاهش تغییر ناگهانی چیدمان صفحه (Layout Shift).
    
- بهبود تجربه کاربری.
    
- کمک به بهبود شاخص CLS در Core Web Vitals.
    

اگر با CSS اندازه تصویر را تغییر می‌دهید، می‌توانید نسبت ابعاد را حفظ کنید:

```
img {
  max-width: 100%;
  height: auto;
}
```

نکته: `width` و `height` باید با نسبت ابعاد واقعی تصویر هماهنگ باشند تا از تغییر شکل تصویر جلوگیری شود.

## **8. فاصله‌گذاری اطراف علامت مساوی**

در HTML می‌توان اطراف علامت `=` فاصله قرار داد؛ اما بهتر است این فاصله‌ها حذف شوند.

روش پیشنهادی

```
<link rel="stylesheet" href="styles.css">
```

روش نامناسب

```
<link rel = "stylesheet" href = "styles.css">
```

این موضوع از نظر عملکرد تفاوتی ایجاد نمی‌کند، اما شکل اول خواناتر و رایج‌تر است.

## **9. پرهیز از خطوط طولانی کد**

خطوط بسیار طولانی باعث می‌شوند خواندن کد دشوار شود و توسعه‌دهنده مجبور باشد برای مشاهده ادامه خط به‌صورت افقی اسکرول کند.

بهتر است کدهای طولانی را به چند خط منطقی تقسیم کنید.

روش پیشنهادی

```
<img
  src="images/product.jpg"
  alt="A product displayed on a table"
  width="400"
  height="300"
  loading="lazy"
>
```

روش نامناسب

```
<img src="images/product.jpg" alt="A product displayed on a table" width="400" height="300" loading="lazy">
```

این موضوع به‌خصوص برای عناصر دارای ویژگی‌های متعدد مفید است.

البته شکستن خطوط باید منطقی باشد؛ نباید هر بخش کوچک را بدون دلیل به خط جداگانه منتقل کرد.

## **10. خطوط خالی و تورفتگی (Indentation)**

تورفتگی به فاصله‌ای گفته می‌شود که برای نمایش ارتباط ساختاری عناصر تو در تو در ابتدای خطوط قرار می‌گیرد.

مثال:

```
<body>
  <header>
    <h1>My Website</h1>
  </header>

  <main>
    <section>
      <h2>About Us</h2>
      <p>Welcome to our website.</p>
    </section>
  </main>
</body>
```

در این مثال:

- عناصر داخلی نسبت به عنصر والد تورفتگی دارند.
    
- بخش‌های اصلی با خطوط خالی از یکدیگر جدا شده‌اند.
    
- ساختار تو در تو بودن عناصر به‌راحتی قابل مشاهده است.
    

### **10.1. تعداد فاصله‌ها**

W3Schools استفاده از 2 فاصله برای Indentation را پیشنهاد می‌کند.

```
<div>
  <section>
    <p>Hello World</p>
  </section>
</div>
```

در این سبک:

- هر سطح تو در تو بودن با 2 فاصله مشخص می‌شود.
    
- بهتر است به‌جای ترکیب Tab و Space از یک روش ثابت استفاده کنید.
    

نکته: استفاده از Tab یا Space از نظر HTML تفاوت عملکردی ندارد. مهم این است که در کل پروژه یک قرارداد ثابت داشته باشید.

### **10.2. استفاده از خطوط خالی**

خطوط خالی باید برای جدا کردن بخش‌های منطقی کد استفاده شوند.

```
<body>
  <header>
    <h1>My Website</h1>
  </header>

  <main>
    <h2>Latest Articles</h2>
    <p>Read our latest content.</p>
  </main>

  <footer>
    <p>Copyright 2026</p>
  </footer>
</body>
```

قرار دادن خط خالی بین بخش‌های اصلی باعث می‌شود ساختار صفحه سریع‌تر قابل تشخیص باشد.

اما اضافه کردن خطوط خالی زیاد یا فاصله‌گذاری بدون دلیل، خوانایی را کاهش می‌دهد.

## **11. استفاده از عنصر title**

عنصر `<title>` عنوان سند HTML را مشخص می‌کند و باید داخل بخش `<head>` قرار بگیرد.

```
<head>
  <title>HTML Learning Guide</title>
</head>
```

کاربردهای عنوان صفحه:

- نمایش عنوان در تب مرورگر.
    
- نمایش عنوان صفحه در Bookmarkها.
    
- استفاده در نمایش نتایج موتورهای جست‌وجو.
    
- کمک به تشخیص موضوع صفحه توسط کاربران و ابزارهای کمکی.
    

### **11.1. عنوان مناسب بنویسید**

عنوان صفحه باید دقیق، کوتاه و توصیفی باشد.

نمونه نامناسب:

```
<title>Page</title>
```

نمونه مناسب:

```
<title>HTML Tutorial - Learn HTML Step by Step</title>
```

### **11.2. تفاوت title و h1**

این دو عنصر کاربرد یکسانی ندارند.

```
<head>
  <title>HTML Tutorial</title>
</head>

<body>
  <h1>Learn HTML</h1>
</body>
```

|عنصر|کاربرد|
|---|---|
|`<title>`|عنوان سند در محیط مرورگر و نتایج جست‌وجو|
|`<h1>`|عنوان اصلی محتوای قابل مشاهده صفحه|

نکته: عنصر `<title>` در هر سند HTML باید وجود داشته باشد و بهتر است محتوای آن برای هر صفحه منحصربه‌فرد و مرتبط باشد.

## **12. حذف عناصر html، body و head**

مرورگرهای مدرن می‌توانند در بعضی شرایط، برخی تگ‌های ساختاری HTML را به‌صورت خودکار ایجاد کنند؛ بنابراین ممکن است سندی بدون بعضی از این عناصر نیز نمایش داده شود.

اما این موضوع به معنی توصیه‌شدن حذف آن‌ها نیست.

### **12.1. حذف عناصر html و body**

نمونه‌ای که ممکن است توسط مرورگر پردازش شود:

```
<!DOCTYPE html>

<head>
  <title>My Page</title>
</head>

<h1>Hello World</h1>
<p>This is a paragraph.</p>
```

در این نمونه تگ‌های `<html>` و `<body>` نوشته نشده‌اند.

مرورگر می‌تواند ساختار لازم را به‌صورت ضمنی ایجاد کند؛ اما بهتر است همیشه ساختار کامل را بنویسید.

روش پیشنهادی

```
<!DOCTYPE html>
<html lang="en">
<head>
  <title>My Page</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>This is a paragraph.</p>
</body>
</html>
```

چرا نباید این عناصر را حذف کنیم؟

- ساختار سند واضح‌تر می‌شود.
    
- سازگاری با ابزارهای پردازش HTML بهتر خواهد بود.
    
- نرم‌افزارهای مبتنی بر DOM و XML ممکن است با ساختار ناقص مشکل داشته باشند.
    
- نگهداری و توسعه پروژه آسان‌تر می‌شود.
    

### **12.2. حذف عنصر head**

عنصر `<head>` نیز ممکن است به‌صورت ضمنی توسط مرورگر ایجاد شود.

مثال:

```
<!DOCTYPE html>
<html>
  <title>My Website</title>
  <body>
    <h1>Welcome</h1>
  </body>
</html>
```

اما بهتر است همیشه از `<head>` استفاده کنید:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Website</title>
</head>
<body>
  <h1>Welcome</h1>
</body>
</html>
```

نکته: عناصر و اطلاعات مربوط به تنظیمات سند، مانند `title`، `meta` و `link`، باید در بخش `head` قرار بگیرند.

## **13. بستن عناصر خالی HTML**

در HTML5 بستن عناصر Void با اسلش انتهایی الزامی نیست.

مثال:

```
<meta charset="UTF-8">
```

این شکل نیز پذیرفته می‌شود:

```
<meta charset="UTF-8" />
```

اما در HTML معمولی، نوشتن بدون اسلش انتهایی رایج‌تر است.

### **تفاوت HTML و XHTML**

در XHTML قواعد XML اعمال می‌شوند و عناصر خالی باید به‌شکل مناسب بسته شوند.

HTML:

```
<img src="photo.jpg" alt="Photo">
```

XHTML:

```
<img src="photo.jpg" alt="Photo" />
```

اگر سند قرار است به‌عنوان XML یا XHTML پردازش شود، باید قواعد مربوط به آن قالب را رعایت کنید.

نکته: وجود اسلش انتهایی به‌تنهایی یک سند HTML را به XHTML تبدیل نمی‌کند.

## **14. استفاده از ویژگی lang**

ویژگی `lang` زبان اصلی محتوای سند را مشخص می‌کند.

این ویژگی معمولاً روی عنصر `<html>` قرار می‌گیرد.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <title>English Website</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

برای یک صفحه فارسی:

```
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>وب‌سایت فارسی</title>
</head>
<body>
  <h1>سلام دنیا</h1>
</body>
</html>
```

برای انگلیسی آمریکایی می‌توان از کد منطقه‌ای نیز استفاده کرد:

```
<html lang="en-US">
```

### **14.1. چرا lang مهم است؟**

- مرورگر می‌تواند زبان محتوا را بهتر تشخیص دهد.
    
- Screen Reader می‌تواند تلفظ کلمات را متناسب با زبان انتخاب کند.
    
- موتورهای جست‌وجو اطلاعات دقیق‌تری درباره زبان صفحه دریافت می‌کنند.
    
- قابلیت‌های ترجمه خودکار مرورگر بهتر عمل می‌کنند.
    

### **14.2. تغییر زبان بخشی از صفحه**

اگر زبان یک بخش با زبان اصلی صفحه متفاوت باشد، می‌توان برای همان عنصر `lang` جداگانه تعیین کرد.

```
<html lang="fa">
<body>
  <p>این یک متن فارسی است.</p>

  <p lang="en">
    This paragraph is written in English.
  </p>
</body>
</html>
```

نکته: مقدار `lang` باید از کدهای معتبر زبان استفاده کند. برای مثال:

- `fa`: فارسی
    
- `en`: انگلیسی
    
- `de`: آلمانی
    
- `fr`: فرانسوی
    
- `ar`: عربی
    
- `ja`: ژاپنی
    

## **15. تنظیم Metadata سند**

Metadata اطلاعاتی درباره خود سند است که معمولاً در بخش `<head>` قرار می‌گیرد.

دو مورد مهم عبارت‌اند از:

- Character Encoding
    
- Language
    

### **15.1. تعیین Character Encoding**

با استفاده از `meta charset` می‌توان مجموعه نویسه‌های مورد استفاده سند را مشخص کرد.

```
<meta charset="UTF-8">
```

UTF-8 از مجموعه گسترده‌ای از نویسه‌ها و زبان‌ها پشتیبانی می‌کند.

برای مثال، حروف فارسی، انگلیسی و بسیاری از نمادها را می‌توان با UTF-8 نمایش داد.

نمونه:

```
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>آموزش HTML</title>
</head>
<body>
  <h1>سلام دنیا</h1>
</body>
</html>
```

توصیه می‌شود `meta charset` در ابتدای بخش `head` قرار بگیرد تا مرورگر از ابتدا Encoding صحیح را تشخیص دهد.

### **15.2. ترکیب lang و charset**

```
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>آموزش طراحی وب</title>
</head>
<body>
  <h1>یادگیری HTML</h1>
  <p>HTML زبان نشانه‌گذاری صفحات وب است.</p>
</body>
</html>
```

نکته: `lang` زبان محتوا را مشخص می‌کند، درحالی‌که `charset` نحوه رمزگذاری نویسه‌ها را تعیین می‌کند. این دو ویژگی جایگزین یکدیگر نیستند.

## **16. تنظیم Viewport**

Viewport به محدوده قابل مشاهده صفحه وب در مرورگر گفته می‌شود.

اندازه Viewport با توجه به دستگاه متفاوت است؛ مثلاً صفحه موبایل معمولاً عرض کمتری نسبت به مانیتور کامپیوتر دارد.

برای طراحی Responsive باید از Meta Viewport استفاده کنید.

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

این دستور معمولاً در بخش `<head>` قرار می‌گیرد.

### **16.1. width=device-width**

این قسمت عرض Layout Viewport را با عرض صفحه نمایش دستگاه هماهنگ می‌کند.

```
<meta name="viewport" content="width=device-width">
```

بدون این تنظیم، برخی مرورگرهای موبایل ممکن است صفحه را با یک عرض مجازی بزرگ‌تر نمایش دهند و آن را کوچک کنند.

### **16.2. initial-scale=1.0**

این قسمت میزان بزرگ‌نمایی اولیه صفحه را مشخص می‌کند.

```
<meta name="viewport" content="initial-scale=1.0">
```

مقدار `1.0` یعنی صفحه در مقیاس اولیه 100 درصد نمایش داده شود.

### **16.3. نمونه کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Website</title>
</head>
<body>
  <h1>Welcome</h1>
  <p>This page is ready for responsive styling.</p>
</body>
</html>
```

نکته: Meta Viewport به‌تنهایی صفحه را Responsive نمی‌کند؛ بلکه شرایط لازم برای رفتار صحیح Layout در دستگاه‌های مختلف را فراهم می‌کند. برای طراحی Responsive همچنان به CSS، Media Queries، Flexbox و Grid نیاز دارید.

## **17. نوشتن HTML Comments**

Comment یا توضیح، متنی است که در کد منبع قرار می‌گیرد اما مرورگر آن را به‌عنوان محتوای قابل مشاهده صفحه نمایش نمی‌دهد.

ساختار Comment:

```
<!-- This is a comment -->
```

### **17.1. کامنت‌های کوتاه**

برای توضیحات کوتاه بهتر است از یک خط استفاده کنید.

```
<!-- Main navigation -->
<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>
```

### **17.2. کامنت‌های چندخطی**

برای توضیحات طولانی‌تر می‌توان از چند خط استفاده کرد.

```
<!--
  This section contains the main content
  of the website.

  It includes articles and announcements.
-->
<main>
  <h1>Latest News</h1>
</main>
```

### **17.3. قراردادهای پیشنهادی برای Comment**

- کامنت باید هدف مشخصی داشته باشد.
    
- از توضیح موارد کاملاً واضح خودداری کنید.
    
- برای جدا کردن بخش‌های بزرگ از کامنت‌های کوتاه استفاده کنید.
    
- کامنت‌های طولانی را با تورفتگی مناسب بنویسید.
    
- اطلاعات حساس مانند رمز عبور یا کلید API را داخل Comment قرار ندهید.
    

نکته امنیتی: Commentهای HTML در سورس صفحه قابل مشاهده هستند؛ بنابراین نباید اطلاعات محرمانه در آن‌ها قرار بگیرد.

## **18. استفاده صحیح از Stylesheets**

برای اتصال فایل CSS خارجی، از عنصر `<link>` استفاده می‌کنیم.

```
<link rel="stylesheet" href="styles.css">
```

این عنصر در بخش `<head>` قرار می‌گیرد.

در HTML5 برای اتصال فایل CSS خارجی نیازی به نوشتن `type="text/css"` نیست.

نمونه:

```
<link rel="stylesheet" type="text/css" href="styles.css">
```

این کد نیز معتبر است، اما شکل ساده‌تر زیر ترجیح دارد:

```
<link rel="stylesheet" href="styles.css">
```

### **18.1. قراردادهای نوشتن CSS**

برای CSS نیز بهتر است یک سبک ثابت داشته باشید.

نمونه:

```
body {
  background-color: lightgray;
  font-family: Arial, sans-serif;
  font-size: 16px;
  color: black;
}

h1 {
  color: navy;
  text-align: center;
}
```

قواعد پیشنهادی:

- آکولاد باز `{` در همان خط Selector قرار بگیرد.
    
- قبل از آکولاد باز یک فاصله قرار دهید.
    
- هر Property در یک خط جداگانه نوشته شود.
    
- برای Propertyها از تورفتگی ثابت استفاده کنید.
    
- بعد از هر جفت Property و Value از `;` استفاده کنید.
    
- آکولاد بسته `}` در خط جداگانه قرار بگیرد.
    

### **18.2. CSS فشرده و چندخطی**

برای یک قانون کوتاه می‌توان از شکل فشرده استفاده کرد:

```
p {
  color: blue;
}
```

برای چند قانون یا Declaration بهتر است از ساختار چندخطی استفاده کنید:

```
.card {
  width: 300px;
  padding: 20px;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

این روش تغییر و بررسی هر ویژگی را آسان‌تر می‌کند.

## **19. بارگذاری JavaScript در HTML**

برای بارگذاری یک فایل JavaScript خارجی از عنصر `<script>` استفاده می‌کنیم.

```
<script src="script.js"></script>
```

در HTML5 برای فایل‌های JavaScript معمولی نیازی به نوشتن `type="text/javascript"` نیست.

نمونه قدیمی‌تر:

```
<script type="text/javascript" src="script.js"></script>
```

نمونه ساده‌تر:

```
<script src="script.js"></script>
```

### **19.1. استفاده از defer**

در بسیاری از صفحات، بهتر است Scriptهای خارجی با `defer` بارگذاری شوند.

```
<script src="script.js" defer></script>
```

ویژگی `defer` باعث می‌شود:

- دریافت فایل JavaScript هم‌زمان با پردازش HTML انجام شود.
    
- اجرای Script پس از کامل شدن Parse سند انجام شود.
    
- ترتیب اجرای Scriptهای دارای `defer` حفظ شود.
    

نکته: `defer` برای Scriptهای خارجی معمولی کاربرد دارد و برای Scriptهای Inline معمولی رفتار مورد انتظار را ندارد.

## **20. دسترسی JavaScript به عناصر HTML**

JavaScript می‌تواند با استفاده از DOM عناصر HTML را پیدا و تغییر دهد.

یکی از روش‌های رایج استفاده از `getElementById()` است.

```
<p id="demo">Hello World</p>

<script>
  document.getElementById("demo").textContent = "Welcome";
</script>
```

در این مثال:

- `getElementById()` عنصر دارای شناسه مشخص را پیدا می‌کند.
    
- `textContent` متن داخلی عنصر را تغییر می‌دهد.
    

### **20.1. حساسیت به حروف بزرگ و کوچک در ID**

نام `id` در HTML باید دقیقاً با مقداری که در JavaScript جست‌وجو می‌کنید مطابقت داشته باشد.

```
<p id="demo">Hello</p>
```

کد صحیح:

```
document.getElementById("demo");
```

کد نادرست:

```
document.getElementById("Demo");
```

در این مثال، `demo` و `Demo` یک شناسه محسوب نمی‌شوند.

نکته: نام متد `getElementById` نیز باید دقیقاً با همین حروف نوشته شود. JavaScript به بزرگی و کوچکی حروف حساس است.

## **21. استفاده از حروف کوچک برای نام فایل‌ها**

یکی از قراردادهای مهم پروژه‌های وب، استفاده از حروف کوچک در نام فایل‌ها و پوشه‌ها است.

مثال پیشنهادی:

```
index.html
about.html
styles.css
script.js
profile.jpg
```

نمونه‌ای که بهتر است از آن اجتناب کنید:

```
Index.HTML
About.HTML
Styles.CSS
Script.JS
Profile.JPG
```

### **21.1. چرا نام فایل‌ها باید یکدست باشد؟**

بعضی سرورها و سیستم‌فایل‌ها به بزرگی و کوچکی حروف حساس هستند.

برای مثال، در یک محیط Case-sensitive:

```
profile.jpg
```

با این نام متفاوت است:

```
Profile.jpg
```

اگر فایل واقعاً `profile.jpg` باشد، استفاده از مسیر `Profile.jpg` ممکن است باعث خطای 404 شود.

در محیط‌های دیگر ممکن است هر دو نام به یک فایل اشاره کنند؛ اما نباید به این رفتار وابسته باشید.

پیشنهاد:

- نام فایل‌ها را با حروف کوچک بنویسید.
    
- برای جدا کردن کلمات از خط تیره `-` استفاده کنید.
    
- از فاصله در نام فایل‌ها خودداری کنید.
    
- در تمام مسیرها دقیقاً از نام واقعی فایل استفاده کنید.
    

مثال:

```
my-profile.html
product-image.jpg
main-styles.css
user-dashboard.js
```

## **22. انتخاب پسوند مناسب فایل‌ها**

پسوند فایل (File Extension) نوع فایل را مشخص می‌کند و به سیستم‌عامل، ابزارها و سرورها در تشخیص نوع فایل کمک می‌کند.

پسوندهای رایج در توسعه وب:

|نوع فایل|پسوند|
|---|---|
|HTML|`.html`|
|CSS|`.css`|
|JavaScript|`.js`|
|JSON|`.json`|
|SVG|`.svg`|
|تصویر JPEG|`.jpg` یا `.jpeg`|
|تصویر PNG|`.png`|
|تصویر WebP|`.webp`|

مثال ساختار یک پروژه:

```
my-website/
│
├── index.html
├── about.html
│
├── css/
│   └── styles.css
│
├── js/
│   └── script.js
│
└── images/
    └── logo.png
```

هر نوع فایل بهتر است پسوند مناسب خودش را داشته باشد.

## **23. تفاوت پسوندهای htm و html**

پسوندهای `.htm` و `.html` هر دو برای فایل‌های HTML استفاده می‌شوند.

```
index.html
```

```
index.htm
```

از نظر مرورگر و سرور، هر دو می‌توانند به‌عنوان فایل HTML پردازش شوند.

تفاوت اصلی آن‌ها تاریخی است:

- `.htm` از محدودیت‌های قدیمی سیستم‌هایی می‌آید که پسوند سه‌حرفی داشتند.
    
- `.html` شکل کامل‌تر و رایج‌تر نام پسوند است.
    

پیشنهاد می‌شود در پروژه‌های جدید از `.html` استفاده کنید و در تمام پروژه یک قرارداد ثابت داشته باشید.

## **24. نام فایل پیش‌فرض (Default Filename)**

وقتی کاربر یک آدرس وب‌سایت را بدون نام فایل وارد می‌کند، سرور باید تصمیم بگیرد کدام فایل را نمایش دهد.

برای مثال:

```
https://example.com/
```

سرور می‌تواند بر اساس تنظیمات خود یک فایل پیش‌فرض را پیدا و ارائه کند.

نام‌های متداول:

- `index.html`
    
- `index.htm`
    
- `default.html`
    
- `default.htm`
    

### **24.1. مثال**

فرض کنید ساختار پروژه به این شکل باشد:

```
website/
│
├── index.html
├── about.html
└── contact.html
```

وقتی کاربر آدرس زیر را باز کند:

```
https://example.com/
```

در صورتی که سرور `index.html` را به‌عنوان فایل پیش‌فرض تنظیم کرده باشد، همان فایل نمایش داده می‌شود.

### **24.2. آیا نام فایل پیش‌فرض همیشه index.html است؟**

خیر.

نام فایل پیش‌فرض به تنظیمات Web Server وابسته است.

برای مثال، سرور ممکن است فقط `index.html` را جست‌وجو کند یا چند نام مختلف را به‌عنوان فایل پیش‌فرض بشناسد.

بنابراین اگر سرور فقط `index.html` را تنظیم کرده باشد، نام‌گذاری فایل به شکل `default.html` به‌تنهایی باعث نمایش خودکار آن نمی‌شود.

## **25. نمونه یک سند HTML با رعایت Style Guide**

در این بخش، مفاهیم فصل را در یک سند کامل ترکیب می‌کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>آموزش HTML</title>

  <link rel="stylesheet" href="css/styles.css">
  <script src="js/script.js" defer></script>
</head>
<body>
  <!-- Header Section -->
  <header>
    <h1>آموزش HTML</h1>
    <p>به دوره آموزش HTML خوش آمدید.</p>
  </header>

  <!-- Main Content -->
  <main>
    <section>
      <h2>معرفی HTML</h2>

      <p>
        HTML زبان نشانه‌گذاری برای ساختاردهی صفحات وب است.
      </p>

      <img
        src="images/html-logo.png"
        alt="لوگوی HTML"
        width="128"
        height="128"
      >
    </section>

    <section>
      <h2>منابع آموزشی</h2>

      <ul>
        <li>HTML Basics</li>
        <li>HTML Elements</li>
        <li>HTML Attributes</li>
      </ul>
    </section>
  </main>

  <!-- Footer Section -->
  <footer>
    <p>تمامی حقوق محفوظ است.</p>
  </footer>
</body>
</html>
```

ویژگی‌های این سند:

- `DOCTYPE` در ابتدای فایل قرار دارد.
    
- نام عناصر و ویژگی‌ها با حروف کوچک نوشته شده‌اند.
    
- عناصر دارای تگ پایانی به‌درستی بسته شده‌اند.
    
- مقادیر ویژگی‌ها داخل کوتیشن هستند.
    
- `lang` زبان صفحه را مشخص می‌کند.
    
- `dir` جهت نوشتار فارسی را مشخص می‌کند.
    
- `charset` و `viewport` در بخش `head` قرار دارند.
    
- عنصر `title` تعریف شده است.
    
- برای تصویر `alt`، `width` و `height` مشخص شده‌اند.
    
- فایل‌های CSS و JavaScript به‌صورت خارجی متصل شده‌اند.
    
- کدها تورفتگی و فاصله‌گذاری منظم دارند.
    
- بخش‌های اصلی با Comment مشخص شده‌اند.
    

## **26. فراتر از منبع (Beyond the Source)**

در این قسمت چند قرارداد کاربردی‌تر را بررسی می‌کنیم که در پروژه‌های واقعی Frontend اهمیت دارند.

### **26.1. استفاده از Semantic HTML**

به‌جای استفاده بیش از حد از `<div>`، بهتر است از عناصر معنایی (Semantic Elements) استفاده کنید.

ساختار نامناسب:

```
<div class="header">
  <div class="navigation">...</div>
</div>

<div class="main">
  <div class="article">...</div>
</div>

<div class="footer">...</div>
```

ساختار بهتر:

```
<header>
  <nav>...</nav>
</header>

<main>
  <article>...</article>
</main>

<footer>...</footer>
```

استفاده از عناصر معنایی باعث می‌شود هدف هر بخش از صفحه مشخص‌تر باشد.

### **26.2. نام‌گذاری معنادار برای Class و ID**

نام کلاس‌ها و شناسه‌ها باید هدف عنصر را توصیف کند.

نام‌گذاری نامناسب:

```
<div class="box1">
  ...
</div>

<div class="red">
  ...
</div>
```

نام‌گذاری بهتر:

```
<div class="product-card">
  ...
</div>

<div class="error-message">
  ...
</div>
```

نام‌هایی مانند `red` یا `box1` ممکن است با تغییر طراحی دیگر معنای مناسبی نداشته باشند؛ اما `error-message` هدف عنصر را مشخص می‌کند.

### **26.3. استفاده از فایل‌های خارجی**

بهتر است CSS و JavaScript را در فایل‌های جداگانه نگهداری کنید.

```
website/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── js/
│   └── script.js
│
└── images/
    └── logo.png
```

مزایا:

- جداسازی مسئولیت‌ها (Separation of Concerns).
    
- خوانایی بهتر HTML.
    
- استفاده مجدد از فایل‌ها در صفحات مختلف.
    
- نگهداری و توسعه ساده‌تر.
    
- امکان Cache شدن فایل‌های خارجی توسط مرورگر.
    

### **26.4. استفاده از HTML Formatter**

Formatter ابزاری است که کد را طبق قوانین مشخص مرتب می‌کند.

برای مثال، می‌تواند:

- تورفتگی‌ها را اصلاح کند.
    
- فاصله‌گذاری را یکدست کند.
    
- کدهای نامنظم را مرتب کند.
    
- خطوط طولانی را در صورت پشتیبانی تنظیم کند.
    

نمونه ابزارها:

- Prettier
    
- HTML Tidy
    
- Formatterهای داخلی و افزونه‌های ویرایشگرهای کد
    

نکته: Formatter جایگزین درک ساختار HTML نیست. ممکن است کد از نظر ظاهری مرتب باشد، اما همچنان از نظر معنایی یا دسترس‌پذیری اشتباه باشد.

### **26.5. استفاده از HTML Validator**

Validator ابزاری برای بررسی اعتبار ساختار HTML است.

می‌تواند مواردی مانند این را شناسایی کند:

- ویژگی‌های نامعتبر.
    
- ساختار اشتباه عناصر.
    
- برخی تگ‌های بسته‌نشده.
    
- استفاده نادرست از بعضی عناصر.
    
- خطاهای مربوط به قواعد HTML.
    

تفاوت Formatter و Validator:

|ابزار|وظیفه|
|---|---|
|Formatter|مرتب‌سازی ظاهر کد|
|Validator|بررسی اعتبار ساختار HTML|
|Linter|شناسایی مشکلات و نقض قراردادهای کدنویسی|

یک فایل می‌تواند از نظر Formatter مرتب باشد، اما همچنان خطای HTML داشته باشد.

### **26.6. قرارداد نام‌گذاری فایل‌ها و پوشه‌ها**

برای پروژه‌های Frontend بهتر است یک الگوی ثابت انتخاب کنید.

مثال:

```
my-website/
│
├── index.html
├── about.html
│
├── assets/
│   ├── images/
│   │   └── logo.png
│   │
│   ├── styles/
│   │   └── main.css
│   │
│   └── scripts/
│       └── main.js
│
└── README.md
```

توصیه‌ها:

- از حروف کوچک استفاده کنید.
    
- برای نام‌های چندکلمه‌ای از `kebab-case` استفاده کنید.
    
- از نام‌های عمومی و نامفهوم مانند `file1` اجتناب کنید.
    
- نام فایل باید با محتوای آن ارتباط داشته باشد.
    
- در کل پروژه از یک قرارداد ثابت پیروی کنید.
    

### **26.7. تفاوت Coding Convention و Syntax**

این دو مفهوم نباید با یکدیگر اشتباه گرفته شوند.

**Syntax** قواعدی است که زبان برای نوشتن کد تعیین می‌کند.

مثال:

```
<p>Hello World</p>
```

**Coding Convention** قراردادی است که توسعه‌دهندگان برای یکدست شدن کد انتخاب می‌کنند.

مثلاً:

```
<p class="intro">Hello World</p>
```

در HTML می‌توان نام ویژگی را با حروف بزرگ نوشت؛ اما قرارداد تیم ممکن است استفاده از حروف کوچک باشد.

بنابراین:

- Syntax مشخص می‌کند چه چیزی از نظر زبان معتبر است.
    
- Coding Convention مشخص می‌کند چگونه کد را بنویسیم تا خواناتر و یکپارچه‌تر باشد.
    

## **27. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: حذف DOCTYPE**

```
<html>
<body>
  <h1>Hello</h1>
</body>
</html>
```

روش بهتر:

```
<!DOCTYPE html>
<html lang="en">
<body>
  <h1>Hello</h1>
</body>
</html>
```

### **اشتباه 2: استفاده ترکیبی از حروف بزرگ و کوچک**

```
<BODY>
  <h1>Welcome</H1>
</BODY>
```

روش بهتر:

```
<body>
  <h1>Welcome</h1>
</body>
```

### **اشتباه 3: نبستن عناصر دارای تگ پایانی**

```
<section>
  <p>First paragraph
  <p>Second paragraph
</section>
```

روش بهتر:

```
<section>
  <p>First paragraph</p>
  <p>Second paragraph</p>
</section>
```

### **اشتباه 4: استفاده نکردن از کوتیشن**

```
<div class=main-container>
  Content
</div>
```

روش بهتر:

```
<div class="main-container">
  Content
</div>
```

### **اشتباه 5: فراموش کردن alt**

```
<img src="profile.jpg">
```

روش بهتر:

```
<img src="profile.jpg" alt="User profile">
```

### **اشتباه 6: مشخص نکردن ابعاد تصویر**

```
<img src="banner.jpg" alt="Website banner">
```

روش بهتر:

```
<img
  src="banner.jpg"
  alt="Website banner"
  width="1200"
  height="400"
>
```

### **اشتباه 7: حذف title**

```
<head>
  <meta charset="UTF-8">
</head>
```

روش بهتر:

```
<head>
  <meta charset="UTF-8">
  <title>My Website</title>
</head>
```

### **اشتباه 8: مشخص نکردن زبان صفحه**

```
<html>
```

روش بهتر:

```
<html lang="fa">
```

### **اشتباه 9: فراموش کردن Meta Viewport**

```
<head>
  <title>My Website</title>
</head>
```

روش بهتر:

```
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
</head>
```

### **اشتباه 10: نام‌گذاری نامنظم فایل‌ها**

```
Index.HTML
MAIN.CSS
MyScript.JS
```

روش بهتر:

```
index.html
main.css
my-script.js
```

### **اشتباه 11: ناهماهنگی مسیر فایل‌ها**

فرض کنید نام واقعی فایل این باشد:

```
images/logo.png
```

اما در HTML نوشته باشید:

```
<img src="Images/Logo.png" alt="Logo">
```

در محیط‌های Case-sensitive ممکن است فایل پیدا نشود.

روش بهتر:

```
<img src="images/logo.png" alt="Logo">
```

### **اشتباه 12: استفاده بیش از حد از خطوط خالی**

کد نامناسب:

```
<header>


  <h1>My Website</h1>


</header>
```

روش بهتر:

```
<header>
  <h1>My Website</h1>
</header>
```

### **اشتباه 13: استفاده از مسیر نامناسب برای فایل پیش‌فرض**

فرض کنید سرور `index.html` را به‌عنوان فایل پیش‌فرض می‌شناسد، اما فایل اصلی پروژه `home.html` نام دارد.

در این شرایط باز کردن مسیر اصلی سایت الزاماً `home.html` را نمایش نمی‌دهد.

راه‌حل:

- نام فایل را مطابق تنظیمات سرور انتخاب کنید.
    
- یا تنظیمات Default Document سرور را تغییر دهید.
    

## **28. نکات کلیدی (Key Notes)**

- هر سند HTML باید با `<!DOCTYPE html>` شروع شود.
    
- نام عناصر و ویژگی‌ها را با حروف کوچک بنویسید.
    
- عناصر دارای تگ پایانی را به‌درستی ببندید.
    
- عناصر Void مانند `img` و `meta` تگ پایانی ندارند.
    
- مقادیر Attributeها را داخل کوتیشن قرار دهید.
    
- برای تصاویر، متن جایگزین مناسب تعیین کنید.
    
- ابعاد تصاویر را تا حد امکان مشخص کنید.
    
- اطراف `=` فاصله غیرضروری قرار ندهید.
    
- خطوط طولانی را به شکل منطقی تقسیم کنید.
    
- از Indentation یکسان استفاده کنید.
    
- عنصر `title` را فراموش نکنید.
    
- بهتر است عناصر `html`، `head` و `body` همیشه صریحاً نوشته شوند.
    
- ویژگی `lang` زبان اصلی صفحه را مشخص می‌کند.
    
- `meta charset="UTF-8"` را در ابتدای `head` قرار دهید.
    
- برای طراحی Responsive از Meta Viewport استفاده کنید.
    
- Commentها باید کوتاه، مفید و بدون اطلاعات محرمانه باشند.
    
- CSS و JavaScript را در فایل‌های خارجی نگهداری کنید.
    
- نام فایل‌ها را یکدست و ترجیحاً با حروف کوچک انتخاب کنید.
    
- `.htm` و `.html` هر دو پسوند معتبر HTML هستند.
    
- نام فایل پیش‌فرض به تنظیمات Web Server بستگی دارد.
    
- از Formatter، Linter و Validator برای بهبود کیفیت کد استفاده کنید.
    

## **29. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Style Guide|راهنمای سبک کدنویسی|
|Coding Convention|قرارداد کدنویسی|
|DOCTYPE|اعلام نوع سند|
|Lowercase|حروف کوچک|
|Uppercase|حروف بزرگ|
|Attribute|ویژگی عنصر|
|Attribute Value|مقدار ویژگی|
|Quotation Marks|علامت کوتیشن|
|Void Element|عنصر بدون تگ پایانی|
|Indentation|تورفتگی کد|
|Whitespace|فضای خالی|
|Viewport|محدوده قابل مشاهده صفحه|
|Metadata|فراداده|
|Character Encoding|رمزگذاری نویسه‌ها|
|UTF-8|استاندارد رمزگذاری نویسه|
|Alternative Text|متن جایگزین|
|Layout Shift|تغییر ناگهانی چیدمان|
|Semantic HTML|HTML معنایی|
|Formatter|ابزار مرتب‌سازی کد|
|Validator|ابزار اعتبارسنجی|
|Linter|ابزار بررسی قراردادها و مشکلات کد|
|Case-sensitive|حساس به بزرگی و کوچکی حروف|
|File Extension|پسوند فایل|
|Default Filename|نام فایل پیش‌فرض|
|Separation of Concerns|جداسازی مسئولیت‌ها|

## **30. تمرین‌ها (Exercises)**

تمرین‌ها را ابتدا بدون مشاهده پاسخ‌ها انجام دهید.

### **سطح مقدماتی**

**تمرین 1: اصلاح DOCTYPE**

کد زیر را اصلاح کنید تا یک سند HTML5 معتبر داشته باشید:

```
<html>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

**تمرین 2: اصلاح نام عناصر**

کد زیر را با رعایت قرارداد حروف کوچک بازنویسی کنید:

```
<BODY>
  <H1>Welcome</H1>
  <P>Learning HTML</P>
</BODY>
```

**تمرین 3: بستن عناصر**

کد زیر را اصلاح کنید:

```
<section>
  <p>First paragraph
  <p>Second paragraph
</section>
```

**تمرین 4: اصلاح Attributeها**

کد زیر را اصلاح کنید:

```
<a HREF=https://example.com>Visit Website</a>
```

**تمرین 5: تکمیل تصویر**

برای تصویر زیر ویژگی‌های مناسب اضافه کنید:

```
<img src="product.jpg">
```

ویژگی‌های موردنیاز:

- متن جایگزین
    
- عرض 400 پیکسل
    
- ارتفاع 300 پیکسل
    

### **سطح متوسط**

**تمرین 6: ساختار کامل سند**

یک سند HTML بسازید که شامل موارد زیر باشد:

- DOCTYPE
    
- عنصر html
    
- ویژگی lang با مقدار `fa`
    
- عنصر head
    
- UTF-8
    
- Meta Viewport
    
- عنوان صفحه
    
- عنصر body
    
- یک Heading و یک Paragraph
    

**تمرین 7: اصلاح Indentation**

کد زیر را با تورفتگی منظم بازنویسی کنید:

```
<body>
<header>
<h1>My Website</h1>
</header>
<main>
<section>
<h2>About</h2>
<p>About us content.</p>
</section>
</main>
</body>
```

**تمرین 8: ایجاد فایل CSS**

یک فایل HTML و یک فایل CSS بسازید و CSS را به‌صورت خارجی به HTML متصل کنید.

**تمرین 9: ایجاد فایل JavaScript**

یک فایل HTML و یک فایل JavaScript خارجی بسازید. با JavaScript متن یک عنصر دارای `id="demo"` را تغییر دهید.

**تمرین 10: اصلاح نام فایل‌ها**

نام‌های زیر را به شکل یکدست و مناسب بازنویسی کنید:

```
My Website.HTML
MAIN-CSS.CSS
UserProfile.JS
Product Image.PNG
```

### **سطح پیشرفته**

**تمرین 11: بررسی تفاوت lang و charset**

توضیح دهید تفاوت این دو دستور چیست:

```
<html lang="fa">
```

```
<meta charset="UTF-8">
```

**تمرین 12: بررسی Viewport**

توضیح دهید هر قسمت از دستور زیر چه کاربردی دارد:

```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**تمرین 13: طراحی ساختار فایل‌ها**

برای یک وب‌سایت دارای 3 صفحه، فایل‌های CSS، JavaScript و تصاویر، ساختار پوشه‌ای مناسب طراحی کنید.

**تمرین 14: بررسی Case-sensitive**

فرض کنید نام فایل واقعی `logo.png` است. توضیح دهید چرا این مسیر ممکن است در بعضی سرورها مشکل ایجاد کند:

```
<img src="Logo.PNG" alt="Logo">
```

**تمرین 15: بررسی کد**

کد زیر را بررسی کنید و تمام مشکلات مربوط به Style Guide را پیدا و اصلاح کنید:

```
<HTML>
<HEAD>
<TITLE>My Website</TITLE>
</HEAD>
<BODY>
<h1>Welcome</H1><p>Hello World
<img src=logo.png>
<script type="text/javascript" src="MAIN.JS"></script>
</BODY>
</HTML>
```

## **31. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

### **پاسخ تمرین 2**

```
<body>
  <h1>Welcome</h1>
  <p>Learning HTML</p>
</body>
```

### **پاسخ تمرین 3**

```
<section>
  <p>First paragraph</p>
  <p>Second paragraph</p>
</section>
```

### **پاسخ تمرین 4**

```
<a href="https://example.com">Visit Website</a>
```

### **پاسخ تمرین 5**

```
<img
  src="product.jpg"
  alt="Product image"
  width="400"
  height="300"
>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>صفحه اصلی</title>
</head>
<body>
  <h1>سلام دنیا</h1>
  <p>به وب‌سایت من خوش آمدید.</p>
</body>
</html>
```

### **پاسخ تمرین 7**

```
<body>
  <header>
    <h1>My Website</h1>
  </header>

  <main>
    <section>
      <h2>About</h2>
      <p>About us content.</p>
    </section>
  </main>
</body>
```

### **پاسخ تمرین 8**

ساختار فایل‌ها:

```
project/
├── index.html
└── styles.css
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Website</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

فایل `styles.css`:

```
body {
  font-family: Arial, sans-serif;
  background-color: lightgray;
}

h1 {
  color: navy;
}
```

### **پاسخ تمرین 9**

ساختار فایل‌ها:

```
project/
├── index.html
└── script.js
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>JavaScript Example</title>
  <script src="script.js" defer></script>
</head>
<body>
  <p id="demo">Original text</p>
</body>
</html>
```

فایل `script.js`:

```
document.getElementById("demo").textContent = "Updated text";
```

### **پاسخ تمرین 10**

```
my-website.html
main-css.css
user-profile.js
product-image.png
```

### **پاسخ تمرین 11**

- `lang="fa"` زبان محتوای سند را فارسی معرفی می‌کند.
    
- `charset="UTF-8"` مشخص می‌کند متن سند با چه نوع رمزگذاری نویسه‌ای تفسیر شود.
    

### **پاسخ تمرین 12**

- `name="viewport"` مشخص می‌کند این Meta مربوط به Viewport است.
    
- `width=device-width` عرض Layout Viewport را با عرض دستگاه هماهنگ می‌کند.
    
- `initial-scale=1.0` بزرگ‌نمایی اولیه را روی مقیاس 100 درصد قرار می‌دهد.
    

### **پاسخ تمرین 13**

یک ساختار مناسب:

```
website/
│
├── index.html
├── about.html
├── contact.html
│
├── assets/
│   ├── css/
│   │   └── styles.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│       ├── logo.png
│       └── banner.jpg
│
└── README.md
```

### **پاسخ تمرین 14**

مسیر `Logo.PNG` از نظر بزرگی و کوچکی حروف با نام واقعی `logo.png` متفاوت است.

در سیستم‌های Case-sensitive، این دو مسیر به یک فایل اشاره نمی‌کنند.

مسیر صحیح:

```
<img src="logo.png" alt="Logo">
```

### **پاسخ تمرین 15**

نسخه اصلاح‌شده:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
  <script src="main.js" defer></script>
</head>
<body>
  <h1>Welcome</h1>
  <p>Hello World</p>

  <img src="logo.png" alt="Website logo">
</body>
</html>
```

مشکلات اصلاح‌شده:

- اضافه شدن `DOCTYPE`.
    
- تبدیل نام عناصر به حروف کوچک.
    
- اضافه شدن `lang`.
    
- اضافه شدن `charset`.
    
- اضافه شدن Meta Viewport.
    
- اصلاح محل و قالب‌بندی `title`.
    
- بستن تگ `p`.
    
- جدا کردن عناصر در خطوط مناسب.
    
- اضافه شدن `alt` به تصویر.
    
- حذف `type="text/javascript"` غیرضروری.
    
- یکدست شدن نام فایل JavaScript.
    

نکته: این نسخه فرض می‌کند فایل واقعی JavaScript با نام `main.js` وجود دارد.

## **32. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت صفحه معرفی شخصی با رعایت HTML Style Guide**

یک صفحه معرفی شخصی بسازید که از ابتدا تا انتها تمام قراردادهای مطرح‌شده در این فصل را رعایت کند.

الزامات پروژه:

1. ساختار کامل HTML5 داشته باشد.
    
2. از `lang` مناسب استفاده کند.
    
3. دارای `charset` و Meta Viewport باشد.
    
4. عنوان صفحه مناسب داشته باشد.
    
5. از عناصر معنایی مانند `header`، `main`، `section` و `footer` استفاده کند.
    
6. حداقل یک تصویر با `alt`، `width` و `height` داشته باشد.
    
7. فایل CSS خارجی داشته باشد.
    
8. فایل JavaScript خارجی داشته باشد.
    
9. نام فایل‌ها و پوشه‌ها یکدست و با حروف کوچک باشد.
    
10. کدها دارای Indentation و فاصله‌گذاری منظم باشند.
    
11. عناصر دارای تگ پایانی به‌درستی بسته شوند.
    
12. Commentهای لازم برای بخش‌های اصلی در نظر گرفته شوند.
    

## **33. سوالات مرور و مصاحبه (Review & Interview Questions)**

1. HTML Style Guide چیست و چرا اهمیت دارد؟
    
2. تفاوت Syntax و Coding Convention چیست؟
    
3. چرا باید از `<!DOCTYPE html>` استفاده کنیم؟
    
4. آیا HTML نسبت به حروف بزرگ و کوچک حساس است؟
    
5. چرا توصیه می‌شود نام عناصر با حروف کوچک نوشته شوند؟
    
6. آیا تمام عناصر HTML باید تگ پایانی داشته باشند؟
    
7. Void Element چیست؟ سه مثال بزنید.
    
8. آیا استفاده از اسلش انتهایی برای Void Elements در HTML5 ضروری است؟
    
9. چرا بهتر است مقادیر Attributeها داخل کوتیشن قرار بگیرند؟
    
10. ویژگی `alt` چه کاربردی دارد؟
    
11. چرا مشخص کردن `width` و `height` برای تصاویر مفید است؟
    
12. Indentation چیست و چه تأثیری بر خوانایی کد دارد؟
    
13. تفاوت `<title>` و `<h1>` چیست؟
    
14. آیا حذف عناصر `html` و `body` از نظر HTML امکان‌پذیر است؟
    
15. چرا با وجود امکان حذف برخی تگ‌ها، بهتر است آن‌ها را بنویسیم؟
    
16. ویژگی `lang` چه کاربردی دارد؟
    
17. تفاوت `lang` و `charset` چیست؟
    
18. UTF-8 چه نقشی در HTML دارد؟
    
19. Meta Viewport چیست و چرا برای طراحی Responsive مهم است؟
    
20. تفاوت `width=device-width` و `initial-scale=1.0` چیست؟
    
21. چرا نباید اطلاعات حساس را در HTML Comment قرار دهیم؟
    
22. برای اتصال CSS خارجی از چه عنصری استفاده می‌کنیم؟
    
23. آیا در HTML5 نوشتن `type="text/css"` برای فایل CSS ضروری است؟
    
24. ویژگی `defer` در Script چه کاری انجام می‌دهد؟
    
25. چرا نام فایل‌ها بهتر است با حروف کوچک نوشته شود؟
    
26. تفاوت `.htm` و `.html` چیست؟
    
27. Default Filename چیست؟
    
28. آیا تمام سرورها از `index.html` به‌عنوان فایل پیش‌فرض استفاده می‌کنند؟
    
29. تفاوت Formatter و Validator چیست؟
    
30. چرا استفاده از Semantic HTML در پروژه‌های واقعی اهمیت دارد؟
    

## **34. جمع‌بندی (Summary)**

در این فصل با اصول نوشتن HTML تمیز، خوانا و استاندارد آشنا شدیم.

مهم‌ترین موضوعات عبارت بودند از:

- اعلام نوع سند با `DOCTYPE`.
    
- استفاده از حروف کوچک برای عناصر و ویژگی‌ها.
    
- بستن صحیح عناصر HTML.
    
- شناخت Void Elements.
    
- قرار دادن مقادیر Attributeها داخل کوتیشن.
    
- استفاده از `alt`، `width` و `height` برای تصاویر.
    
- رعایت فاصله‌گذاری و Indentation.
    
- استفاده صحیح از `title`، `lang` و `charset`.
    
- تنظیم Meta Viewport.
    
- نوشتن Commentهای مناسب.
    
- اتصال صحیح CSS و JavaScript خارجی.
    
- رعایت حساسیت حروف در نام فایل‌ها و مسیرها.
    
- انتخاب پسوند مناسب برای فایل‌ها.
    
- شناخت Default Filename.
    
- استفاده از Formatter، Validator و Linter.
    

هدف نهایی این اصول، نوشتن کدی است که علاوه بر عملکرد صحیح، برای خودمان و سایر توسعه‌دهندگان قابل فهم، قابل نگهداری و قابل توسعه باشد.

---