# **فصل 10 - HTML Quotation and Citation Elements**

## **1. مقدمه**

در HTML گاهی لازم است بخشی از متن را به‌عنوان نقل‌قول (Quotation)، اطلاعات تماس (Contact Information)، عنوان یک اثر (Work Title) یا مخفف یک عبارت (Abbreviation) مشخص کنیم.

برای این کار HTML عناصر معنایی مختلفی در اختیار ما قرار می‌دهد.

در این فصل با عناصر زیر آشنا می‌شویم:

|Element|کاربرد|
|---|---|
|`<blockquote>`|نمایش نقل‌قول‌های طولانی|
|`<q>`|نمایش نقل‌قول‌های کوتاه|
|`<abbr>`|مشخص کردن مخفف‌ها و سرواژه‌ها|
|`<address>`|نمایش اطلاعات تماس نویسنده یا مالک محتوا|
|`<cite>`|مشخص کردن عنوان یک اثر|
|`<bdo>`|تغییر جهت نمایش متن|

این عناصر علاوه بر ظاهر، معنای مشخصی به بخش‌های مختلف محتوای HTML اضافه می‌کنند.

## **2. Blockquote - نقل‌قول‌های طولانی**

عنصر `<blockquote>` برای مشخص کردن بخشی از محتوا استفاده می‌شود که از منبع دیگری نقل‌قول شده است.

این عنصر معمولاً برای نقل‌قول‌های طولانی یا مستقل از متن اصلی استفاده می‌شود.

Syntax:

```
<blockquote>
    Quoted Content
</blockquote>
```

مثال:

```
<p>Here is a quote about programming:</p>

<blockquote>
    Programming is the process of creating instructions
    that tell a computer how to perform a task.
</blockquote>
```

مرورگرها معمولاً محتوای داخل `blockquote` را با فاصله از حاشیه سمت چپ نمایش می‌دهند.

### **2.1. Attribute مربوط به cite**

عنصر `blockquote` می‌تواند از Attribute به نام `cite` استفاده کند.

این Attribute برای مشخص کردن آدرس منبعی است که نقل‌قول از آن گرفته شده است.

مثال:

```
<p>Here is a quote from a website:</p>

<blockquote cite="https://example.com/article">
    Learning programming requires practice,
    patience, and continuous improvement.
</blockquote>
```

نکات مهم:

- `cite` آدرس منبع نقل‌قول را مشخص می‌کند.
    
- این Attribute معمولاً به‌صورت مستقیم در صفحه نمایش داده نمی‌شود.
    
- برای نمایش نام منبع به کاربر باید آن را جداگانه در محتوای HTML بنویسیم.
    

مثال:

```
<blockquote cite="https://example.com/article">
    The best way to learn programming is by building projects.
</blockquote>

<p>Source: Example Article</p>
```

### **2.2. کاربردهای blockquote**

- نقل‌قول از کتاب‌ها
    
- نقل‌قول از مقالات
    
- نقل‌قول از افراد
    
- نمایش بخش‌هایی از اسناد
    
- نمایش متن نقل‌شده از منابع خارجی
    

مثال:

```
<article>
    <h2>Why Learn Programming?</h2>

    <p>
        Programming is an important skill in the modern world.
    </p>

    <blockquote>
        The only way to learn a new programming language
        is by writing programs in it.
    </blockquote>

    <p>
        Practice is essential for improving programming skills.
    </p>
</article>
```

## **3. Q - نقل‌قول‌های کوتاه**

عنصر `<q>` برای نمایش نقل‌قول‌های کوتاه (Short Quotations) در داخل یک جمله یا Paragraph استفاده می‌شود.

Syntax:

```
<q>Short Quotation</q>
```

مثال:

```
<p>
    Albert Einstein said:
    <q>Imagination is more important than knowledge.</q>
</p>
```

مرورگرها معمولاً به‌صورت خودکار علامت نقل‌قول (Quotation Marks) را اطراف متن قرار می‌دهند.

### **3.1. تفاوت q و blockquote**

هر دو عنصر برای نمایش نقل‌قول استفاده می‌شوند، اما کاربرد متفاوتی دارند.

|ویژگی|`<q>`|`<blockquote>`|
|---|---|---|
|نوع نقل‌قول|کوتاه|طولانی|
|محل استفاده|داخل متن|بخش مستقل از متن|
|نوع عنصر|Inline|Block|
|نمایش پیش‌فرض|همراه علامت نقل‌قول|معمولاً با تورفتگی|
|کاربرد|نقل‌قول داخل جمله|نقل‌قول مستقل|

مثال استفاده از `q`:

```
<p>
    The teacher said:
    <q>Practice makes perfect.</q>
</p>
```

مثال استفاده از `blockquote`:

```
<p>The teacher shared this advice:</p>

<blockquote>
    Practice makes perfect.
    The more you practice, the better you become.
</blockquote>
```

### **3.2. Attribute مربوط به cite در q**

عنصر `q` نیز می‌تواند از Attribute به نام `cite` استفاده کند.

```
<p>
    The author wrote:
    <q cite="https://example.com/book">
        Knowledge is power.
    </q>
</p>
```

این Attribute منبع نقل‌قول را مشخص می‌کند و معمولاً به‌صورت مستقیم نمایش داده نمی‌شود.

### **3.3. نکته مهم درباره Quotation Marks**

مرورگر معمولاً علامت نقل‌قول را به‌صورت خودکار برای عنصر `q` اضافه می‌کند.

بنابراین نیازی نیست همیشه علامت نقل‌قول را خودمان داخل عنصر قرار دهیم.

روش پیشنهادی:

```
<p>
    He said:
    <q>Hello World!</q>
</p>
```

از نوشتن علامت نقل‌قول اضافی داخل `q` خودداری کنید؛ زیرا ممکن است علامت‌ها دوبار نمایش داده شوند.

## **4. Abbr - مخفف‌ها و سرواژه‌ها**

عنصر `<abbr>` برای مشخص کردن مخفف‌ها (Abbreviations) و سرواژه‌ها (Acronyms) استفاده می‌شود.

مثال‌هایی از مخفف‌ها:

|Abbreviation|Full Form|
|---|---|
|HTML|HyperText Markup Language|
|CSS|Cascading Style Sheets|
|JS|JavaScript|
|HTTP|HyperText Transfer Protocol|
|URL|Uniform Resource Locator|
|WHO|World Health Organization|
|ASAP|As Soon As Possible|

Syntax:

```
<abbr title="Full Form">Abbreviation</abbr>
```

مثال:

```
<p>
    I am learning
    <abbr title="HyperText Markup Language">HTML</abbr>.
</p>
```

در این مثال:

- `abbr` مشخص می‌کند که HTML یک مخفف است.
    
- `title` توضیح کامل مخفف را مشخص می‌کند.
    
- `HTML` متنی است که در صفحه نمایش داده می‌شود.
    

معمولاً هنگام قرار دادن نشانگر ماوس روی مخفف، توضیح Attribute مربوط به `title` به‌صورت Tooltip نمایش داده می‌شود.

### **4.1. کاربردهای abbr**

- مشخص کردن اصطلاحات تخصصی
    
- توضیح مخفف‌های فنی
    
- مشخص کردن نام سازمان‌ها
    
- کمک به درک بهتر محتوای تخصصی
    
- ارائه اطلاعات تکمیلی به مرورگرها و فناوری‌های کمکی
    

مثال:

```
<p>
    <abbr title="Cascading Style Sheets">CSS</abbr>
    is used to style web pages.
</p>

<p>
    <abbr title="HyperText Transfer Protocol">HTTP</abbr>
    is used for communication on the web.
</p>

<p>
    <abbr title="Application Programming Interface">API</abbr>
    allows software systems to communicate.
</p>
```

### **4.2. استفاده از abbr در متن فارسی**

می‌توانیم از `abbr` برای مخفف‌های انگلیسی در متن فارسی نیز استفاده کنیم.

```
<p>
    زبان
    <abbr title="HyperText Markup Language">HTML</abbr>
    برای ساختاردهی صفحات وب استفاده می‌شود.
</p>
```

### **4.3. تفاوت Abbreviation و Acronym**

این دو اصطلاح به مفاهیم نزدیک به یکدیگر اشاره دارند:

- **Abbreviation:** شکل کوتاه‌شده یک کلمه یا عبارت.
    
- **Acronym:** نوعی مخفف که معمولاً از حروف ابتدایی چند کلمه ساخته می‌شود و مانند یک کلمه خوانده می‌شود.
    

مثال:

- `HTML` یک Initialism است؛ زیرا حروف آن جداگانه خوانده می‌شوند.
    
- `NASA` یک Acronym است؛ زیرا مانند یک کلمه تلفظ می‌شود.
    
- `Dr.` یک Abbreviation برای Doctor است.
    

در HTML برای همه این موارد می‌توان از عنصر `abbr` استفاده کرد.

## **5. Address - اطلاعات تماس**

عنصر `<address>` برای نمایش اطلاعات تماس نویسنده یا مالک یک سند یا مقاله استفاده می‌شود.

این اطلاعات می‌توانند شامل موارد زیر باشند:

- نام نویسنده
    
- آدرس ایمیل
    
- شماره تلفن
    
- آدرس فیزیکی
    
- آدرس وب‌سایت
    
- شناسه شبکه‌های اجتماعی
    

Syntax:

```
<address>
    Contact Information
</address>
```

مثال:

```
<address>
    Written by John Doe.<br>
    Email: john@example.com<br>
    Website: example.com<br>
    City: Berlin
</address>
```

### **5.1. ویژگی‌های address**

- برای اطلاعات تماس مرتبط با نویسنده یا مالک سند استفاده می‌شود.
    
- معمولاً متن آن به‌صورت Italic نمایش داده می‌شود.
    
- مرورگر معمولاً قبل و بعد از آن Line Break ایجاد می‌کند.
    
- می‌تواند داخل عناصر `article` یا `body` قرار بگیرد.
    

### **5.2. استفاده از Address در Article**

می‌توانیم اطلاعات تماس نویسنده یک مقاله را با `address` مشخص کنیم.

```
<article>
    <h1>Introduction to HTML</h1>

    <p>
        HTML is the standard markup language for web pages.
    </p>

    <address>
        Written by Alex Smith.<br>
        Email:
        <a href="mailto:alex@example.com">
            alex@example.com
        </a>
    </address>
</article>
```

در این مثال اطلاعات تماس مربوط به نویسنده مقاله است.

### **5.3. استفاده از Address برای Website Owner**

```
<footer>
    <address>
        Website Owner: John Doe<br>
        Email:
        <a href="mailto:john@example.com">
            john@example.com
        </a>
    </address>
</footer>
```

### **5.4. تفاوت address با آدرس معمولی**

هر آدرسی نباید داخل عنصر `address` قرار بگیرد.

مثلاً اگر بخواهیم آدرس یک مکان را صرفاً به‌عنوان بخشی از محتوای مقاله نمایش دهیم، استفاده از `p` مناسب‌تر است.

```
<p>
    The company office is located at:
    123 Main Street, Berlin.
</p>
```

اما اگر اطلاعات تماس مالک یا نویسنده سند را نمایش دهیم، `address` انتخاب مناسبی است.

## **6. Cite - عنوان آثار**

عنصر `<cite>` برای مشخص کردن عنوان یک اثر خلاقانه (Creative Work) استفاده می‌شود.

نمونه‌هایی از آثار خلاقانه:

- کتاب (Book)
    
- شعر (Poem)
    
- آهنگ (Song)
    
- فیلم (Movie)
    
- نقاشی (Painting)
    
- مجسمه (Sculpture)
    
- مقاله یا اثر منتشرشده
    

Syntax:

```
<cite>Work Title</cite>
```

مثال:

```
<p>
    My favorite book is
    <cite>Clean Code</cite>.
</p>
```

مرورگر معمولاً متن داخل `cite` را به‌صورت Italic نمایش می‌دهد.

### **6.1. مثال‌های بیشتر**

```
<p>
    I watched
    <cite>Inception</cite>
    yesterday.
</p>

<p>
    The painting
    <cite>The Starry Night</cite>
    was created by Vincent van Gogh.
</p>

<p>
    One famous book is
    <cite>1984</cite>.
</p>
```

### **6.2. نکته مهم درباره cite**

عنصر `cite` برای عنوان یک اثر استفاده می‌شود، نه نام شخصی که آن اثر را ایجاد کرده است.

اشتباه:

```
<p>
    <cite>William Shakespeare</cite>
    wrote Hamlet.
</p>
```

روش مناسب:

```
<p>
    <cite>Hamlet</cite>
    was written by William Shakespeare.
</p>
```

در این مثال:

- `Hamlet` عنوان اثر است.
    
- `William Shakespeare` نام نویسنده است.
    

### **6.3. تفاوت cite و blockquote**

این دو عنصر کاربردهای متفاوتی دارند.

|ویژگی|`<cite>`|`<blockquote>`|
|---|---|---|
|کاربرد|عنوان اثر|متن نقل‌قول‌شده|
|نوع محتوا|عنوان کتاب، فیلم و غیره|بخشی از متن منبع|
|نمایش پیش‌فرض|معمولاً Italic|معمولاً با تورفتگی|
|معنای اصلی|Creative Work Title|Quoted Section|

مثال ترکیبی:

```
<p>
    A famous quote from
    <cite>Hamlet</cite>:
</p>

<blockquote>
    To be, or not to be, that is the question.
</blockquote>
```

## **7. BDO - تغییر جهت متن**

عنصر `<bdo>` مخفف عبارت **Bi-Directional Override** است.

از این عنصر برای تغییر جهت نمایش متن استفاده می‌کنیم.

این عنصر می‌تواند جهت متن را برخلاف جهت معمول آن مشخص کند.

Syntax:

```
<bdo dir="direction">
    Text
</bdo>
```

Attribute مهم آن `dir` است.

مقادیر اصلی:

|Value|توضیح|
|---|---|
|`ltr`|Left To Right|
|`rtl`|Right To Left|

### **7.1. جهت LTR**

برای نمایش متن از چپ به راست از `ltr` استفاده می‌کنیم.

```
<bdo dir="ltr">
    Hello World
</bdo>
```

### **7.2. جهت RTL**

برای نمایش متن از راست به چپ از `rtl` استفاده می‌کنیم.

```
<bdo dir="rtl">
    Hello World
</bdo>
```

در این حالت ترتیب بصری نمایش متن تحت تأثیر جهت مشخص‌شده قرار می‌گیرد.

### **7.3. مثال با زبان فارسی**

```
<p>
    <bdo dir="rtl">
        این متن از راست به چپ نمایش داده می‌شود.
    </bdo>
</p>
```

مثال با زبان انگلیسی:

```
<p>
    <bdo dir="ltr">
        This text is displayed from left to right.
    </bdo>
</p>
```

### **7.4. تفاوت bdo و dir**

در HTML می‌توانیم از Attribute عمومی `dir` نیز برای تعیین جهت متن استفاده کنیم.

مثال:

```
<p dir="rtl">
    این یک متن فارسی است.
</p>
```

اما `bdo` برای Override کردن جهت متن استفاده می‌شود.

مثال:

```
<p>
    Normal text:
    <bdo dir="rtl">Hello World</bdo>
</p>
```

تفاوت:

|ویژگی|`dir`|`<bdo>`|
|---|---|---|
|نوع|Global Attribute|HTML Element|
|کاربرد|تعیین جهت متن|Override کردن جهت متن|
|محل استفاده|روی عناصر مختلف|دور متن موردنظر|
|مقادیر رایج|`ltr`, `rtl`, `auto`|`ltr`, `rtl`|

**نکته:** برای تعیین جهت طبیعی یک سند یا بخش فارسی، معمولاً `dir="rtl"` انتخاب مناسب‌تری است. از `bdo` زمانی استفاده کنید که واقعاً نیاز به Override کردن جهت متن دارید.

## **8. مثال جامع HTML Quotation and Citation**

در این مثال تمام عناصر این فصل را در یک صفحه استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Quotations</title>
</head>
<body>

    <h1>HTML Quotation and Citation Elements</h1>

    <h2>Blockquote</h2>

    <p>Here is a quotation about programming:</p>

    <blockquote cite="https://example.com">
        Programming is the art of solving problems
        by creating instructions that computers can execute.
    </blockquote>

    <h2>Short Quotation</h2>

    <p>
        The teacher said:
        <q>Practice makes perfect.</q>
    </p>

    <h2>Abbreviation</h2>

    <p>
        I am learning
        <abbr title="HyperText Markup Language">HTML</abbr>.
    </p>

    <h2>Address</h2>

    <address>
        Written by John Doe.<br>
        Email: john@example.com<br>
        City: Berlin
    </address>

    <h2>Citation</h2>

    <p>
        My favorite book is
        <cite>Clean Code</cite>.
    </p>

    <h2>Text Direction</h2>

    <p>
        <bdo dir="rtl">
            This text direction is overridden.
        </bdo>
    </p>

</body>
</html>
```

## **9. Common Mistakes**

### **9.1. استفاده از blockquote برای نقل‌قول کوتاه داخل جمله**

اگر نقل‌قول بخشی از یک جمله باشد، استفاده از `q` مناسب‌تر است.

روش نامناسب:

```
<p>
    The teacher said:
    <blockquote>Practice every day.</blockquote>
</p>
```

روش صحیح:

```
<p>
    The teacher said:
    <q>Practice every day.</q>
</p>
```

نکته: `blockquote` یک عنصر Block است و نباید داخل `p` قرار بگیرد.

### **9.2. فراموش کردن Attribute مربوط به title در abbr**

روش ناقص:

```
<p>
    I am learning <abbr>HTML</abbr>.
</p>
```

روش پیشنهادی:

```
<p>
    I am learning
    <abbr title="HyperText Markup Language">HTML</abbr>.
</p>
```

با استفاده از `title` می‌توانیم توضیح مخفف را در اختیار کاربر قرار دهیم.

### **9.3. استفاده نادرست از address**

روش نامناسب:

```
<address>
    The company has 500 employees.
</address>
```

این متن اطلاعات تماس نیست.

روش مناسب:

```
<p>
    The company has 500 employees.
</p>

<address>
    Email: contact@example.com<br>
    Phone: +49 123 456789
</address>
```

### **9.4. قرار دادن نام شخص داخل cite**

اشتباه:

```
<p>
    <cite>Albert Einstein</cite>
    said something important.
</p>
```

روش مناسب:

```
<p>
    <cite>The World as I See It</cite>
    is a book by Albert Einstein.
</p>
```

`cite` برای عنوان اثر است، نه نام خالق آن.

### **9.5. استفاده از bdo به‌جای dir برای کل صفحه**

اگر صفحه فارسی است، بهتر است جهت سند را در عنصر `html` مشخص کنیم.

روش نامناسب:

```
<html lang="fa">
<body>
    <bdo dir="rtl">
        تمام محتوای صفحه
    </bdo>
</body>
</html>
```

روش مناسب:

```
<html lang="fa" dir="rtl">
<body>
    <h1>آموزش HTML</h1>
    <p>این یک صفحه فارسی است.</p>
</body>
</html>
```

### **9.6. استفاده از علامت نقل‌قول اضافی در q**

روش نامناسب:

```
<p>
    He said:
    <q>"Hello World"</q>
</p>
```

روش مناسب:

```
<p>
    He said:
    <q>Hello World</q>
</p>
```

زیرا مرورگر معمولاً علامت نقل‌قول را به‌صورت خودکار اضافه می‌کند.

## **10. Beyond the Source**

### **10.1. تفاوت Quotation و Citation**

این دو اصطلاح به مفاهیم مرتبط اما متفاوتی اشاره دارند.

**Quotation:**

یعنی نقل کردن مستقیم متن یا بخشی از محتوای یک منبع دیگر.

مثال:

```
<blockquote>
    Knowledge is power.
</blockquote>
```

**Citation:**

یعنی مشخص کردن منبع یا اثری که اطلاعات از آن گرفته شده است.

مثال:

```
<p>
    According to
    <cite>The Art of Computer Programming</cite>,
    algorithms are fundamental to computer science.
</p>
```

نکته: عنصر HTML به نام `cite` برای مشخص کردن عنوان اثر است. برای ارائه یک ارجاع کامل کتاب‌شناختی، معمولاً باید اطلاعات نویسنده، ناشر، تاریخ و سایر مشخصات را نیز جداگانه بنویسیم.

### **10.2. تفاوت Attribute cite با Element cite**

در این فصل با دو کاربرد متفاوت از نام `cite` آشنا شدیم.

**1. cite Attribute**

برای مشخص کردن آدرس منبع یک نقل‌قول استفاده می‌شود.

```
<blockquote cite="https://example.com/article">
    This is a quotation.
</blockquote>
```

**2. cite Element**

برای مشخص کردن عنوان یک اثر استفاده می‌شود.

```
<p>
    My favorite book is
    <cite>Clean Code</cite>.
</p>
```

تفاوت مهم:

|ویژگی|cite Attribute|cite Element|
|---|---|---|
|نوع|Attribute|Element|
|کاربرد|آدرس منبع|عنوان اثر|
|مثال|`cite="https://example.com"`|`<cite>Book Title</cite>`|

### **10.3. تفاوت title و cite**

این دو نیز نباید با یکدیگر اشتباه گرفته شوند.

`title` یک Global Attribute است که اطلاعات تکمیلی درباره یک عنصر ارائه می‌کند.

`cite` در قالب Element برای عنوان اثر و در قالب Attribute برای آدرس منبع نقل‌قول کاربرد دارد.

مثال:

```
<p>
    <abbr title="Cascading Style Sheets">CSS</abbr>
</p>
```

در این مثال `title` توضیح مخفف را مشخص می‌کند.

```
<p>
    <cite>Clean Code</cite>
</p>
```

در این مثال `cite` عنوان یک کتاب را مشخص می‌کند.

### **10.4. استفاده از dir="auto"**

علاوه بر `ltr` و `rtl`، مقدار `auto` نیز برای Attribute عمومی `dir` وجود دارد.

این مقدار به مرورگر اجازه می‌دهد جهت متن را براساس محتوای آن تشخیص دهد.

مثال:

```
<p dir="auto">
    این یک متن فارسی است.
</p>

<p dir="auto">
    This is an English paragraph.
</p>
```

این قابلیت به‌خصوص زمانی مفید است که محتوای صفحه از زبان‌های مختلف تشکیل شده باشد.

### **10.5. Unicode Bidirectional Algorithm**

متن‌های چندزبانه ممکن است شامل کاراکترهایی از زبان‌های راست‌به‌چپ و چپ‌به‌راست باشند.

برای مثال:

```
<p dir="rtl">
    زبان HTML برای ساخت صفحات Web استفاده می‌شود.
</p>
```

در چنین شرایطی مرورگر از الگوریتمی به نام **Unicode Bidirectional Algorithm (UBA)** برای تعیین ترتیب بصری متن استفاده می‌کند.

این الگوریتم کمک می‌کند متن‌هایی که شامل زبان‌های مختلف، اعداد و علائم نگارشی هستند به شکل مناسبی نمایش داده شوند.

برای کنترل جهت متن در HTML:

- از `dir="rtl"` برای محتوای راست‌به‌چپ استفاده کنید.
    
- از `dir="ltr"` برای محتوای چپ‌به‌راست استفاده کنید.
    
- از `dir="auto"` برای تشخیص خودکار جهت استفاده کنید.
    
- از `bdo` فقط زمانی استفاده کنید که نیاز به Override کردن جهت طبیعی متن دارید.
    

### **10.6. استفاده از bdi برای متن‌های چندجهته**

عنصر `<bdi>` مخفف **Bi-Directional Isolation** است.

این عنصر برای جدا نگه داشتن جهت یک بخش از متن در برابر جهت متن اطراف استفاده می‌شود.

مثال:

```
<p dir="rtl">
    نام کاربر:
    <bdi>John Smith</bdi>
</p>
```

در این مثال نام انگلیسی کاربر از الگوریتم جهت متن اطراف جدا می‌شود.

کاربردهای `bdi`:

- نمایش نام کاربران
    
- نمایش محتوای تولیدشده توسط کاربران
    
- ترکیب متن فارسی و انگلیسی
    
- نمایش نام محصولات و عبارات چندزبانه
    

تفاوت `bdi` و `bdo`:

|ویژگی|`<bdi>`|`<bdo>`|
|---|---|---|
|مفهوم|Bi-Directional Isolation|Bi-Directional Override|
|کاربرد|جداسازی جهت متن|اجبار جهت متن|
|جهت متن|معمولاً خودکار|با `dir` مشخص می‌شود|
|استفاده|محتوای چندزبانه|تغییر اجباری جهت|

مثال:

```
<p dir="rtl">
    نام محصول:
    <bdi>JavaScript Book</bdi>
</p>

<p>
    <bdo dir="rtl">Hello World</bdo>
</p>
```

### **10.7. تفاوت blockquote با q از نظر HTML Structure**

این دو عنصر از نظر ساختاری نیز تفاوت دارند.

`blockquote` یک عنصر Block-Level است و برای محتوای مستقل استفاده می‌شود.

`q` یک عنصر Inline است و می‌تواند درون جمله یا Paragraph قرار بگیرد.

مثال:

```
<article>
    <h2>Learning Programming</h2>

    <p>
        My teacher always says:
        <q>Never stop learning.</q>
    </p>

    <blockquote>
        Programming is not just about writing code.
        It is about solving problems and creating solutions.
    </blockquote>
</article>
```

### **10.8. استفاده از CSS برای تغییر ظاهر Quotation Elements**

عناصر Quotation دارای Style پیش‌فرض هستند، اما می‌توانیم ظاهر آن‌ها را با CSS تغییر دهیم.

مثال:

```
<style>
    blockquote {
        border-left: 4px solid #3498db;
        padding-left: 15px;
        margin-left: 0;
        color: #555;
    }

    q {
        color: darkblue;
        font-style: italic;
    }

    address {
        font-style: normal;
        color: #444;
    }

    cite {
        color: darkgreen;
    }
</style>

<blockquote>
    Learning by doing is an effective way to improve.
</blockquote>

<p>
    My teacher said:
    <q>Keep practicing.</q>
</p>

<address>
    Email: contact@example.com
</address>

<p>
    My favorite book is <cite>Clean Code</cite>.
</p>
```

نکته: CSS فقط ظاهر عناصر را تغییر می‌دهد و معنای Semantic آن‌ها را از بین نمی‌برد.

## **11. Glossary**

|اصطلاح|معنی|
|---|---|
|Quotation|نقل‌قول|
|Citation|ارجاع یا استناد|
|Blockquote|نقل‌قول طولانی|
|Short Quotation|نقل‌قول کوتاه|
|Abbreviation|مخفف|
|Acronym|سرواژه قابل تلفظ به شکل یک کلمه|
|Initialism|مخففی که حروف آن جداگانه خوانده می‌شوند|
|Contact Information|اطلاعات تماس|
|Address Element|عنصر اطلاعات تماس|
|Creative Work|اثر خلاقانه|
|Work Title|عنوان اثر|
|Bi-Directional Override|تغییر اجباری جهت متن|
|Bi-Directional Isolation|جداسازی جهت متن|
|Text Direction|جهت متن|
|Left To Right|از چپ به راست|
|Right To Left|از راست به چپ|
|Tooltip|راهنمای شناور|
|Unicode Bidirectional Algorithm|الگوریتم تعیین جهت متن‌های چندجهته|
|Semantic HTML|HTML معنایی|

## **12. Exercises**

### **Exercise 1 - Blockquote**

یک صفحه HTML بسازید و یک نقل‌قول طولانی درباره برنامه‌نویسی با استفاده از `blockquote` در آن قرار دهید.

### **Exercise 2 - Short Quotation**

یک جمله ایجاد کنید که در آن از عنصر `q` برای نمایش یک نقل‌قول کوتاه استفاده شده باشد.

### **Exercise 3 - Abbreviation**

مخفف‌های زیر را با استفاده از عنصر `abbr` مشخص کنید و Full Form آن‌ها را در Attribute مربوط به `title` قرار دهید:

- HTML
    
- CSS
    
- HTTP
    
- API
    
- URL
    

### **Exercise 4 - Address**

یک بخش Contact Information ایجاد کنید که شامل موارد زیر باشد:

- نام نویسنده
    
- آدرس ایمیل
    
- شماره تلفن
    
- نام شهر
    

از عنصر `address` استفاده کنید.

### **Exercise 5 - Cite**

یک Paragraph ایجاد کنید که در آن عنوان کتاب‌های زیر با استفاده از `cite` مشخص شده باشند:

- Clean Code
    
- The Pragmatic Programmer
    
- The Art of Computer Programming
    

### **Exercise 6 - BDO**

دو متن ایجاد کنید:

- یک متن انگلیسی با جهت `rtl`
    
- یک متن فارسی با جهت `ltr`
    

از عنصر `bdo` استفاده کنید.

### **Exercise 7 - Combined Elements**

یک مقاله کوتاه درباره HTML ایجاد کنید که شامل موارد زیر باشد:

- یک نقل‌قول طولانی با `blockquote`
    
- یک نقل‌قول کوتاه با `q`
    
- حداقل 2 مخفف با `abbr`
    
- اطلاعات نویسنده با `address`
    
- عنوان یک کتاب با `cite`
    

### **Exercise 8 - Mixed Language**

یک صفحه فارسی بسازید که:

- زبان اصلی آن فارسی باشد.
    
- جهت اصلی صفحه `rtl` باشد.
    
- یک Paragraph انگلیسی داشته باشد که جهت آن `ltr` باشد.
    
- یک نام انگلیسی را با `bdi` نمایش دهد.
    
- یک بخش از متن را با `bdo` در جهت مخالف نمایش دهد.
    

### **Exercise 9 - Source and Citation**

یک مقاله کوتاه درباره برنامه‌نویسی ایجاد کنید.

در مقاله:

- یک نقل‌قول از یک منبع فرضی قرار دهید.
    
- از Attribute مربوط به `cite` برای ثبت آدرس منبع استفاده کنید.
    
- عنوان منبع را با Element به نام `cite` مشخص کنید.
    
- نام نویسنده را به‌صورت متن عادی نمایش دهید.
    

### **Exercise 10 - Complete Quotation Page**

یک صفحه HTML کامل طراحی کنید که تمام عناصر زیر را حداقل یک‌بار استفاده کرده باشد:

```
blockquote
q
abbr
address
cite
bdo
bdi
```

ساختار HTML باید استاندارد باشد و برای هر عنصر یک کاربرد معنادار در نظر بگیرید.

## **13. Exercise Answers**

### **Answer 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Blockquote Example</title>
</head>
<body>

    <h1>Programming Quote</h1>

    <blockquote>
        Programming is the process of designing and building
        executable computer programs to accomplish specific
        computing results.
    </blockquote>

</body>
</html>
```

### **Answer 2**

```
<p>
    My teacher said:
    <q>Practice makes perfect.</q>
</p>
```

### **Answer 3**

```
<p>
    <abbr title="HyperText Markup Language">HTML</abbr>
</p>

<p>
    <abbr title="Cascading Style Sheets">CSS</abbr>
</p>

<p>
    <abbr title="HyperText Transfer Protocol">HTTP</abbr>
</p>

<p>
    <abbr title="Application Programming Interface">API</abbr>
</p>

<p>
    <abbr title="Uniform Resource Locator">URL</abbr>
</p>
```

### **Answer 4**

```
<address>
    Author: John Doe<br>
    Email:
    <a href="mailto:john@example.com">
        john@example.com
    </a><br>
    Phone: +49 123 456789<br>
    City: Berlin
</address>
```

### **Answer 5**

```
<p>
    <cite>Clean Code</cite>
</p>

<p>
    <cite>The Pragmatic Programmer</cite>
</p>

<p>
    <cite>The Art of Computer Programming</cite>
</p>
```

### **Answer 6**

```
<p>
    <bdo dir="rtl">
        Hello World
    </bdo>
</p>

<p>
    <bdo dir="ltr">
        سلام دنیا
    </bdo>
</p>
```

### **Answer 7**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Article</title>
</head>
<body>

    <article>

        <h1>Learning HTML</h1>

        <p>
            HTML is used to structure web pages.
            <abbr title="HyperText Markup Language">HTML</abbr>
            is one of the fundamental technologies of the web.
        </p>

        <p>
            <abbr title="Cascading Style Sheets">CSS</abbr>
            is used to style web pages.
        </p>

        <p>
            My teacher said:
            <q>Keep learning and keep practicing.</q>
        </p>

        <blockquote>
            Learning programming requires patience,
            practice, and continuous improvement.
        </blockquote>

        <p>
            A recommended book is
            <cite>HTML and CSS: Design and Build Websites</cite>.
        </p>

        <address>
            Written by John Doe.<br>
            Email: john@example.com
        </address>

    </article>

</body>
</html>
```

### **Answer 8**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mixed Language</title>
</head>
<body>

    <h1>آموزش HTML</h1>

    <p>
        این یک متن فارسی با جهت راست به چپ است.
    </p>

    <p dir="ltr">
        This is an English paragraph.
    </p>

    <p>
        نام کاربر:
        <bdi>John Smith</bdi>
    </p>

    <p>
        متن معمولی:
        <bdo dir="ltr">این متن با جهت چپ به راست نمایش داده می‌شود.</bdo>
    </p>

</body>
</html>
```

### **Answer 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Programming Article</title>
</head>
<body>

    <article>

        <h1>Introduction to Programming</h1>

        <p>
            Programming is an important skill in modern technology.
        </p>

        <blockquote cite="https://example.com/programming">
            Programming teaches us how to solve problems
            through logical thinking.
        </blockquote>

        <p>
            Source:
            <cite>Introduction to Programming</cite>
        </p>

        <p>
            Author: John Doe
        </p>

    </article>

</body>
</html>
```

### **Answer 10**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Quotation Elements</title>
</head>
<body>

    <article>

        <h1>آموزش HTML</h1>

        <h2>نقل‌قول طولانی</h2>

        <blockquote cite="https://example.com/html">
            HTML برای ساختاردهی محتوای صفحات وب استفاده می‌شود.
        </blockquote>

        <h2>نقل‌قول کوتاه</h2>

        <p>
            معلم گفت:
            <q>همیشه تمرین کنید.</q>
        </p>

        <h2>مخفف‌ها</h2>

        <p>
            <abbr title="HyperText Markup Language">HTML</abbr>
            برای ساختاردهی صفحات وب استفاده می‌شود.
        </p>

        <p>
            <abbr title="Cascading Style Sheets">CSS</abbr>
            برای طراحی ظاهر صفحات استفاده می‌شود.
        </p>

        <h2>اطلاعات تماس</h2>

        <address>
            نویسنده: John Doe<br>
            ایمیل:
            <a href="mailto:john@example.com">
                john@example.com
            </a>
        </address>

        <h2>عنوان اثر</h2>

        <p>
            کتاب پیشنهادی:
            <cite>Clean Code</cite>
        </p>

        <h2>جهت متن</h2>

        <p>
            <bdo dir="ltr">
                This text is displayed from left to right.
            </bdo>
        </p>

        <p>
            نام کاربر:
            <bdi>John Smith</bdi>
        </p>

    </article>

</body>
</html>
```

## **14. Mini Project - Article with Quotations and References**

یک صفحه مقاله آموزشی درباره برنامه‌نویسی ایجاد کنید که در آن از تمام مفاهیم این فصل استفاده شده باشد.

**الزامات پروژه:**

1. یک فایل `index.html` ایجاد کنید.
    
2. زبان و جهت سند را به‌درستی مشخص کنید.
    
3. یک عنوان اصلی برای مقاله بنویسید.
    
4. حداقل 3 Paragraph درباره موضوع مقاله بنویسید.
    
5. حداقل یک نقل‌قول طولانی با `blockquote` ایجاد کنید.
    
6. برای نقل‌قول طولانی، منبع را با Attribute مربوط به `cite` مشخص کنید.
    
7. حداقل یک نقل‌قول کوتاه با `q` ایجاد کنید.
    
8. حداقل 3 مخفف تخصصی با `abbr` مشخص کنید.
    
9. برای مخفف‌ها از Attribute مربوط به `title` استفاده کنید.
    
10. یک بخش اطلاعات تماس نویسنده با `address` ایجاد کنید.
    
11. حداقل 2 عنوان اثر را با `cite` مشخص کنید.
    
12. یک بخش از متن را با `bdo` در جهت مخالف نمایش دهید.
    
13. یک نام انگلیسی را در متن فارسی با `bdi` نمایش دهید.
    
14. از Headingهای مناسب برای تقسیم‌بندی مقاله استفاده کنید.
    

**محدودیت:** از JavaScript استفاده نکنید. تمرکز پروژه بر Semantic HTML و عناصر Quotation باشد.

## **15. Interview & Review Questions**

1. HTML Quotation Elements چه کاربردی دارند؟
    
2. تفاوت `blockquote` و `q` چیست؟
    
3. Attribute مربوط به `cite` در `blockquote` چه کاربردی دارد؟
    
4. آیا Attribute مربوط به `cite` به‌صورت مستقیم نمایش داده می‌شود؟
    
5. عنصر `abbr` برای چه کاری استفاده می‌شود؟
    
6. Attribute مربوط به `title` در `abbr` چه کاربردی دارد؟
    
7. تفاوت Abbreviation و Acronym چیست؟
    
8. عنصر `address` چه اطلاعاتی را مشخص می‌کند؟
    
9. آیا هر آدرس فیزیکی باید داخل `address` قرار بگیرد؟
    
10. عنصر `cite` برای چه کاری استفاده می‌شود؟
    
11. آیا نام نویسنده باید داخل `cite` قرار بگیرد؟
    
12. تفاوت Element به نام `cite` با Attribute به همین نام چیست؟
    
13. BDO مخفف چه عبارتی است؟
    
14. تفاوت `dir="ltr"` و `dir="rtl"` چیست؟
    
15. تفاوت `bdo` و Attribute عمومی `dir` چیست؟
    
16. مقدار `auto` در Attribute مربوط به `dir` چه کاربردی دارد؟
    
17. عنصر `bdi` چه کاربردی دارد؟
    
18. تفاوت `bdi` و `bdo` چیست؟
    
19. Unicode Bidirectional Algorithm چیست؟
    
20. چرا استفاده از Semantic HTML در صفحات چندزبانه اهمیت دارد؟
    

## **16. Summary**

در این فصل با عناصر HTML برای نقل‌قول، ارجاع، اطلاعات تماس و کنترل جهت متن آشنا شدیم.

مهم‌ترین نکات:

- `<blockquote>` برای نقل‌قول‌های طولانی و مستقل استفاده می‌شود.
    
- `<q>` برای نقل‌قول‌های کوتاه داخل متن استفاده می‌شود.
    
- `cite` Attribute برای مشخص کردن آدرس منبع نقل‌قول کاربرد دارد.
    
- `<abbr>` برای مشخص کردن مخفف‌ها و سرواژه‌ها استفاده می‌شود.
    
- `title` در `abbr` توضیح کامل مخفف را مشخص می‌کند.
    
- `<address>` برای اطلاعات تماس نویسنده یا مالک سند استفاده می‌شود.
    
- `<cite>` برای مشخص کردن عنوان آثار خلاقانه استفاده می‌شود.
    
- `<bdo>` برای Override کردن جهت متن کاربرد دارد.
    
- `dir` جهت متن را مشخص می‌کند.
    
- `<bdi>` برای جدا نگه داشتن جهت یک بخش از متن استفاده می‌شود.
    
- `ltr` جهت چپ به راست و `rtl` جهت راست به چپ را مشخص می‌کند.
    

**نکته مهم:** در صفحات چندزبانه، به‌خصوص صفحاتی که هم‌زمان شامل متن فارسی و انگلیسی هستند، مدیریت صحیح جهت متن اهمیت زیادی دارد. استفاده درست از `dir`، `bdi` و `bdo` باعث می‌شود محتوا ساختار قابل پیش‌بینی‌تر و خواناتری داشته باشد.

---