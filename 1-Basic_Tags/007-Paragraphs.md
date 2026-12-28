# **فصل 7 - پاراگراف‌ها در HTML (HTML Paragraphs)**

در این فصل با نحوه ایجاد و مدیریت پاراگراف‌ها در HTML آشنا می‌شویم.

پاراگراف‌ها یکی از پرکاربردترین عناصر HTML هستند و برای نمایش متن‌های معمولی در صفحات وب استفاده می‌شوند.

در این فصل علاوه بر عنصر `p`، با عناصر `hr`، `br` و `pre` نیز آشنا می‌شویم که برای جداسازی محتوا، ایجاد شکست خط و نمایش متن از پیش قالب‌بندی‌شده کاربرد دارند.

مباحث این فصل:

- ایجاد پاراگراف با عنصر `p`
    
- نحوه نمایش متن توسط مرورگر
    
- رفتار مرورگر با فاصله‌ها و خطوط اضافی
    
- ایجاد جداکننده موضوعی با `hr`
    
- ایجاد شکست خط با `br`
    
- تفاوت Paragraph و Line Break
    
- مشکل نمایش شعر و متن‌های چندخطی
    
- استفاده از عنصر `pre` برای حفظ فاصله‌ها و خطوط
    

## **1. مقدمه**

در صفحات وب معمولاً بخش زیادی از محتوا به شکل متن نوشته می‌شود.

برای سازمان‌دهی متن‌ها از عناصر مختلف HTML استفاده می‌کنیم. یکی از مهم‌ترین این عناصر، Paragraph است.

برای مثال:

```
<p>HTML is a markup language.</p>

<p>CSS is used to style web pages.</p>
```

در این مثال دو پاراگراف مستقل ایجاد شده است.

هر پاراگراف به‌صورت پیش‌فرض از خط جدید شروع می‌شود و مرورگر معمولاً قبل و بعد از آن مقداری فاصله ایجاد می‌کند.

## **2. پاراگراف در HTML چیست؟ (HTML Paragraphs)**

### **2.1. عنصر p چیست؟**

عنصر `p` برای تعریف یک پاراگراف در HTML استفاده می‌شود.

ساختار:

```
<p>Paragraph Content</p>
```

اجزای عنصر:

```
<p>                 Paragraph Content          </p>
│                   │                          │
Start Tag           Content                    End Tag
```

مثال:

```
<p>This is a paragraph.</p>
```

در این مثال:

- `<p>` تگ آغازین است.
    
- `This is a paragraph.` محتوای پاراگراف است.
    
- `</p>` تگ پایانی است.
    

### **2.2. ایجاد چند پاراگراف**

برای ایجاد چند پاراگراف، از چند عنصر `p` استفاده می‌کنیم.

```
<p>This is the first paragraph.</p>

<p>This is the second paragraph.</p>

<p>This is the third paragraph.</p>
```

هر پاراگراف به‌صورت مستقل نمایش داده می‌شود.

### **2.3. رفتار پیش‌فرض مرورگر**

مرورگرها به‌صورت پیش‌فرض برای پاراگراف‌ها مقداری فضای خالی (White Space) یا Margin در نظر می‌گیرند.

به همین دلیل پاراگراف‌ها از یکدیگر فاصله دارند.

مثال:

```
<p>First paragraph.</p>

<p>Second paragraph.</p>
```

در حالت پیش‌فرض:

- هر پاراگراف از خط جدید شروع می‌شود.
    
- قبل و بعد از پاراگراف فاصله وجود دارد.
    
- پاراگراف‌ها به‌صورت بلوک‌های جداگانه نمایش داده می‌شوند.
    

نکته: مقدار دقیق فاصله به استایل‌های پیش‌فرض مرورگر وابسته است و می‌توان آن را با CSS تغییر داد.

### **2.4. تفاوت Paragraph و Heading**

هر دو عنصر برای نمایش متن استفاده می‌شوند، اما کاربرد متفاوتی دارند.

|ویژگی|Paragraph|Heading|
|---|---|---|
|تگ|`p`|`h1` تا `h6`|
|کاربرد|نمایش متن معمولی|نمایش عنوان|
|ساختار معنایی|پاراگراف|عنوان و سلسله‌مراتب|
|اندازه پیش‌فرض|متن عادی|وابسته به سطح عنوان|

مثال:

```
<h1>HTML Tutorial</h1>

<p>
    HTML is a markup language used to create web pages.
</p>
```

در این مثال:

- `h1` عنوان اصلی است.
    
- `p` توضیح مربوط به عنوان است.
    

## **3. نحوه نمایش HTML (HTML Display)**

یکی از نکات مهم در HTML این است که نمی‌توانیم همیشه نحوه نمایش متن را با اضافه کردن فاصله یا خط جدید در کد منبع کنترل کنیم.

مرورگر هنگام نمایش صفحه، فاصله‌ها و خطوط اضافی موجود در متن HTML را معمولاً نادیده می‌گیرد.

### **3.1. نادیده گرفتن خطوط اضافی**

کد زیر را در نظر بگیرید:

```
<p>
    This paragraph
    contains multiple lines
    in the source code,
    but the browser
    displays it as one paragraph.
</p>
```

با وجود اینکه متن در چند خط نوشته شده است، مرورگر آن را به شکل یک پاراگراف پیوسته نمایش می‌دهد.

دلیل آن این است که شکست خط موجود در کد منبع HTML به‌صورت پیش‌فرض به شکست خط در خروجی تبدیل نمی‌شود.

### **3.2. نادیده گرفتن فاصله‌های اضافی**

مثال:

```
<p>
    This paragraph contains       multiple spaces.
</p>
```

مرورگر معمولاً فاصله‌های متوالی را به یک فاصله معمولی تبدیل می‌کند.

بنابراین متن به شکل زیر نمایش داده می‌شود:

```
This paragraph contains multiple spaces.
```

### **3.3. چند خط در Source، یک خط در Browser**

مثال:

```
<p>
    HTML
    CSS
    JavaScript
</p>
```

خروجی متنی:

```
HTML CSS JavaScript
```

در این مثال:

- متن در کد منبع در 3 خط نوشته شده است.
    
- مرورگر شکست خطوط را حفظ نمی‌کند.
    
- متن به‌صورت یک پاراگراف نمایش داده می‌شود.
    

### **3.4. چند فاصله در Source، یک فاصله در Browser**

مثال:

```
<p>
    Welcome          to          HTML.
</p>
```

خروجی:

```
Welcome to HTML.
```

مرورگر فاصله‌های اضافی را حذف یا فشرده می‌کند.

### **3.5. چرا HTML فاصله‌ها را نادیده می‌گیرد؟**

HTML برای تعریف ساختار و معنای محتوا طراحی شده است، نه برای کنترل دقیق تمام جزئیات ظاهری متن.

به همین دلیل، فاصله‌گذاری و چیدمان بصری باید در صورت نیاز با CSS مدیریت شود.

برای مثال:

```
<p style="white-space: pre-line;">
    HTML
    CSS
    JavaScript
</p>
```

در این مثال از CSS Property به نام `white-space` استفاده شده است تا شکست خطوط موجود در متن حفظ شود.

این روش برای مواقعی مناسب است که می‌خواهیم متن همچنان یک Paragraph باقی بماند، اما خطوط آن حفظ شوند.

## **4. جداکننده موضوعی در HTML (HTML Horizontal Rules)**

### **4.1. عنصر hr چیست؟**

عنصر `hr` برای مشخص کردن یک تغییر موضوعی (Thematic Break) در محتوای صفحه HTML استفاده می‌شود.

مرورگرها معمولاً این عنصر را به شکل یک خط افقی نمایش می‌دهند.

ساختار:

```
<hr>
```

مثال:

```
<h1>HTML Tutorial</h1>

<p>Learn the basics of HTML.</p>

<hr>

<h2>CSS Tutorial</h2>

<p>Learn how to style web pages.</p>
```

در این مثال:

- بخش اول درباره HTML است.
    
- عنصر `hr` بین دو موضوع قرار گرفته است.
    
- بخش دوم درباره CSS است.
    

### **4.2. کاربرد hr**

از `hr` زمانی استفاده می‌کنیم که بخواهیم یک تغییر موضوعی یا جدایی معنایی بین قسمت‌های محتوا را نشان دهیم.

مثال:

```
<h2>Introduction</h2>

<p>
    HTML is used to structure web pages.
</p>

<hr>

<h2>CSS</h2>

<p>
    CSS is used to style web pages.
</p>
```

### **4.3. آیا hr یک Empty Element است؟**

بله. عنصر `hr` یک عنصر خالی (Empty Element) است.

بنابراین:

- تگ آغازین دارد.
    
- محتوای داخلی ندارد.
    
- تگ پایانی ندارد.
    

روش صحیح:

```
<hr>
```

روش نامناسب:

```
<hr></hr>
```

### **4.4. تغییر ظاهر hr با CSS**

مرورگرها برای `hr` ظاهر پیش‌فرض دارند، اما می‌توانیم آن را با CSS تغییر دهیم.

مثال:

```
<hr style="border: 1px solid black;">
```

تغییر رنگ و ضخامت:

```
<hr style="
    border: none;
    height: 2px;
    background-color: blue;
">
```

تعیین عرض:

```
<hr style="
    width: 50%;
    margin-left: 0;
">
```

نکته: `hr` یک عنصر معنایی است و نباید صرفاً برای ایجاد خط تزئینی در هر قسمت از صفحه استفاده شود. برای خطوط تزئینی بهتر است از CSS Border استفاده کنیم.

## **5. شکست خط در HTML (HTML Line Breaks)**

### **5.1. عنصر br چیست؟**

عنصر `br` برای ایجاد شکست خط (Line Break) استفاده می‌شود.

با استفاده از این عنصر می‌توانیم ادامه متن را به خط بعدی منتقل کنیم، بدون اینکه پاراگراف جدیدی ایجاد شود.

ساختار:

```
<br>
```

مثال:

```
<p>
    This is the first line.
    <br>
    This is the second line.
</p>
```

در این مثال، متن بعد از `br` در خط جدید نمایش داده می‌شود.

### **5.2. تفاوت br و p**

یکی از نکات مهم HTML، تفاوت بین `br` و `p` است.

**استفاده از p:**

```
<p>This is the first paragraph.</p>

<p>This is the second paragraph.</p>
```

در این حالت دو پاراگراف مستقل ایجاد می‌شود.

**استفاده از br:**

```
<p>
    This is the first line.
    <br>
    This is the second line.
</p>
```

در این حالت یک پاراگراف داریم که درون آن یک شکست خط ایجاد شده است.

مقایسه:

|ویژگی|`p`|`br`|
|---|---|---|
|کاربرد|ایجاد پاراگراف|ایجاد شکست خط|
|تگ پایانی|دارد|ندارد|
|ایجاد پاراگراف جدید|بله|خیر|
|ایجاد فاصله پیش‌فرض پاراگراف|معمولاً بله|خیر|
|نوع عنصر|Normal Element|Empty Element|

### **5.3. استفاده از br برای آدرس**

یکی از کاربردهای مناسب `br`، نمایش آدرس‌هایی است که هر قسمت باید در خط جداگانه قرار بگیرد.

مثال:

```
<p>
    John Doe
    <br>
    25 Main Street
    <br>
    Berlin, Germany
</p>
```

در این مثال تمام اطلاعات داخل یک پاراگراف قرار دارند، اما با استفاده از `br` در خطوط جداگانه نمایش داده می‌شوند.

### **5.4. استفاده از br برای شعر**

برای نمایش شعر یا متن‌هایی که شکست خطوط آن‌ها اهمیت دارد، می‌توان از `br` استفاده کرد.

مثال:

```
<p>
    Roses are red.
    <br>
    Violets are blue.
    <br>
    HTML is fun.
    <br>
    And CSS too.
</p>
```

هر خط در جایگاه موردنظر نمایش داده می‌شود.

### **5.5. آیا br یک Empty Element است؟**

بله. مانند `hr`، عنصر `br` نیز یک Empty Element است.

روش صحیح:

```
<br>
```

روش نامناسب:

```
<br></br>
```

### **5.6. استفاده نادرست از br برای ایجاد فاصله**

نباید از تعداد زیادی `br` برای ایجاد فاصله عمودی بین عناصر استفاده کنیم.

روش نامناسب:

```
<h1>My Website</h1>

<br>
<br>
<br>

<p>Welcome to my website.</p>
```

روش بهتر:

```
<h1>My Website</h1>

<p style="margin-top: 40px;">
    Welcome to my website.
</p>
```

در این مثال از CSS Property به نام `margin-top` برای ایجاد فاصله استفاده شده است.

**قاعده مهم:**

- برای ایجاد پاراگراف جدید از `p` استفاده کنید.
    
- برای ایجاد شکست خط درون یک متن از `br` استفاده کنید.
    
- برای ایجاد فاصله و چیدمان ظاهری از CSS استفاده کنید.
    

## **6. مشکل نمایش شعر (The Poem Problem)**

یکی از مثال‌های آموزشی W3Schools نشان می‌دهد که چرا نمی‌توانیم برای حفظ خطوط متن، صرفاً از Enter در کد HTML استفاده کنیم.

فرض کنید می‌خواهیم شعر زیر را نمایش دهیم:

```
My Bonnie lies over the ocean.
My Bonnie lies over the sea.
My Bonnie lies over the ocean.
Oh, bring back my Bonnie to me.
```

### **6.1. روش نامناسب**

```
<p>
    My Bonnie lies over the ocean.
    My Bonnie lies over the sea.
    My Bonnie lies over the ocean.
    Oh, bring back my Bonnie to me.
</p>
```

با وجود اینکه هر جمله در یک خط جداگانه نوشته شده است، مرورگر معمولاً تمام متن را در یک خط پیوسته نمایش می‌دهد.

زیرا شکست خطوط موجود در Source Code به‌صورت پیش‌فرض حفظ نمی‌شوند.

### **6.2. راه‌حل اول: استفاده از br**

می‌توانیم بین خطوط از `br` استفاده کنیم.

```
<p>
    My Bonnie lies over the ocean.
    <br>
    My Bonnie lies over the sea.
    <br>
    My Bonnie lies over the ocean.
    <br>
    Oh, bring back my Bonnie to me.
</p>
```

در این حالت شکست خطوط حفظ می‌شود.

### **6.3. راه‌حل دوم: استفاده از pre**

روش دیگر استفاده از عنصر `pre` است که در بخش بعدی بررسی می‌کنیم.

نکته: اگر متن شامل خطوطی است که باید دقیقاً در محل مشخص‌شده نمایش داده شوند، `pre` می‌تواند گزینه مناسبی باشد.

## **7. متن از پیش قالب‌بندی‌شده (HTML Preformatted Text)**

### **7.1. عنصر pre چیست؟**

عنصر `pre` برای نمایش متن از پیش قالب‌بندی‌شده (Preformatted Text) استفاده می‌شود.

در این عنصر:

- فاصله‌های اضافی حفظ می‌شوند.
    
- شکست خطوط حفظ می‌شوند.
    
- متن معمولاً با فونت تک‌عرض (Monospace Font) نمایش داده می‌شود.
    

ساختار:

```
<pre>
    Preformatted text
</pre>
```

### **7.2. مثال ساده**

```
<pre>
HTML
CSS
JavaScript
</pre>
```

در این مثال، هر کلمه در خط جداگانه نمایش داده می‌شود.

برخلاف `p`، عنصر `pre` شکست خطوط موجود در Source Code را حفظ می‌کند.

### **7.3. حفظ فاصله‌ها**

مثال:

```
<pre>
Name:       John
Age:        25
Country:    Germany
</pre>
```

در این مثال فاصله‌های بین اطلاعات حفظ می‌شوند.

خروجی متنی:

```
Name:       John
Age:        25
Country:    Germany
```

### **7.4. استفاده از pre برای شعر**

راه‌حل مسئله شعر:

```
<pre>
My Bonnie lies over the ocean.
My Bonnie lies over the sea.
My Bonnie lies over the ocean.
Oh, bring back my Bonnie to me.
</pre>
```

در این روش نیازی نیست برای هر خط از `br` استفاده کنیم.

### **7.5. استفاده از pre برای نمایش کد**

یکی از کاربردهای رایج `pre`، نمایش کدهای برنامه‌نویسی است.

مثال:

```
<pre>
function greet() {
    console.log("Hello World");
}
</pre>
```

در این مثال فاصله‌گذاری و شکست خطوط کد حفظ می‌شود.

### **7.6. تفاوت p و pre**

|ویژگی|`p`|`pre`|
|---|---|---|
|کاربرد|پاراگراف معمولی|متن از پیش قالب‌بندی‌شده|
|حفظ شکست خطوط|خیر، به‌صورت پیش‌فرض|بله|
|حفظ فاصله‌های متوالی|خیر، به‌صورت پیش‌فرض|بله|
|فونت پیش‌فرض|معمولاً متناسب با صفحه|معمولاً Monospace|
|کاربرد رایج|متن مقاله|شعر، متن قالب‌بندی‌شده و کد|

### **7.7. تفاوت pre و br**

هر دو می‌توانند برای نمایش متن چندخطی استفاده شوند، اما روش کار آن‌ها متفاوت است.

**با br:**

```
<p>
    HTML
    <br>
    CSS
    <br>
    JavaScript
</p>
```

**با pre:**

```
<pre>
HTML
CSS
JavaScript
</pre>
```

در روش اول، ما به‌صورت دستی محل شکست خطوط را مشخص می‌کنیم.

در روش دوم، مرورگر شکست خطوط و فاصله‌های موجود در متن را حفظ می‌کند.

### **7.8. استفاده از pre برای نمایش کد HTML**

برای نمایش نمونه کد در یک صفحه آموزشی، معمولاً `pre` را همراه با `code` استفاده می‌کنیم.

```
<pre><code>
&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;This is a paragraph.&lt;/p&gt;
</code></pre>
```

در این مثال:

- `pre` فاصله‌ها و خطوط را حفظ می‌کند.
    
- `code` مشخص می‌کند محتوای داخل آن کد برنامه‌نویسی است.
    
- از Character Referenceها برای نمایش علامت‌های `<` و `>` استفاده شده است تا مرورگر آن‌ها را به‌عنوان تگ HTML تفسیر نکند.
    

نکته تکمیلی: `pre` به‌تنهایی کد را Syntax Highlight نمی‌کند. برای رنگ‌آمیزی کد معمولاً از CSS یا ابزارهای مخصوص Code Highlighting استفاده می‌شود.

## **8. مثال‌های آموزشی (Examples)**

### **Example 1: ایجاد پاراگراف‌های ساده**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Paragraphs</title>
</head>
<body>
    <h1>HTML Tutorial</h1>

    <p>HTML is a markup language.</p>

    <p>HTML defines the structure of web pages.</p>

    <p>HTML works with CSS and JavaScript.</p>
</body>
</html>
```

هدف: ایجاد چند پاراگراف مستقل با استفاده از `p`.

### **Example 2: بررسی فاصله‌های اضافی**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Spaces</title>
</head>
<body>
    <p>
        Hello          World
    </p>

    <p>
        HTML
        CSS
        JavaScript
    </p>
</body>
</html>
```

هدف: مشاهده رفتار مرورگر در برابر فاصله‌ها و خطوط اضافی.

### **Example 3: استفاده از hr**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Horizontal Rules</title>
</head>
<body>
    <h1>Web Development</h1>

    <p>Learn how to build websites.</p>

    <hr>

    <h2>Frontend Development</h2>

    <p>Learn HTML, CSS, and JavaScript.</p>

    <hr>

    <h2>Backend Development</h2>

    <p>Learn server-side programming.</p>
</body>
</html>
```

هدف: جداسازی موضوعی بخش‌های مختلف محتوا.

### **Example 4: استفاده از br**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Line Breaks</title>
</head>
<body>
    <h1>My Information</h1>

    <p>
        Name: John Doe
        <br>
        Age: 25
        <br>
        Country: Germany
    </p>
</body>
</html>
```

هدف: ایجاد چند خط درون یک پاراگراف.

### **Example 5: استفاده از pre**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Preformatted Text</title>
</head>
<body>
    <h1>My Poem</h1>

    <pre>
My Bonnie lies over the ocean.
My Bonnie lies over the sea.
My Bonnie lies over the ocean.
Oh, bring back my Bonnie to me.
    </pre>
</body>
</html>
```

هدف: حفظ شکست خطوط و فاصله‌های متن.

### **Example 6: ترکیب عناصر مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Text Elements</title>
</head>
<body>
    <h1>HTML Text Tutorial</h1>

    <p>
        HTML is used to structure web pages.
    </p>

    <hr>

    <h2>Paragraphs</h2>

    <p>
        Paragraphs are used to display text.
    </p>

    <h2>Line Breaks</h2>

    <p>
        First Line
        <br>
        Second Line
    </p>

    <h2>Preformatted Text</h2>

    <pre>
HTML
CSS
JavaScript
    </pre>
</body>
</html>
```

هدف: آشنایی با کاربرد عناصر `p`، `hr`، `br` و `pre` در یک سند.

## **9. مثال‌های کاربردی (Practical Examples)**

### **9.1. ساخت صفحه معرفی شخص**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Personal Profile</title>
</head>
<body>
    <h1>John Doe</h1>

    <p>
        Frontend Developer
        <br>
        Web Development Student
    </p>

    <hr>

    <h2>About Me</h2>

    <p>
        I am interested in web development.
        I enjoy learning HTML, CSS, and JavaScript.
    </p>

    <hr>

    <h2>Contact Information</h2>

    <p>
        Email: john@example.com
        <br>
        Country: Germany
    </p>
</body>
</html>
```

### **9.2. ساخت صفحه مقاله**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Introduction to Web Development</title>
</head>
<body>
    <h1>Introduction to Web Development</h1>

    <p>
        Web development is the process of creating websites
        and web applications.
    </p>

    <hr>

    <h2>Frontend Development</h2>

    <p>
        Frontend development focuses on the user interface
        and the parts of a website users interact with.
    </p>

    <h2>Backend Development</h2>

    <p>
        Backend development focuses on server-side logic,
        databases, and application functionality.
    </p>

    <hr>

    <h2>Conclusion</h2>

    <p>
        Frontend and backend development work together
        to create complete web applications.
    </p>
</body>
</html>
```

### **9.3. نمایش شعر با pre**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Poem</title>
</head>
<body>
    <h1>My Poem</h1>

    <pre>
The sun is shining bright,
The sky is clear and blue.
A brand new day begins,
With something fresh to do.
    </pre>
</body>
</html>
```

### **9.4. ساخت صفحه آموزشی فارسی**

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

    <p>
        HTML زبان نشانه‌گذاری صفحات وب است.
        با استفاده از HTML می‌توانیم ساختار صفحات وب را تعریف کنیم.
    </p>

    <hr>

    <h2>پاراگراف‌ها</h2>

    <p>
        عنصر p برای ایجاد پاراگراف استفاده می‌شود.
    </p>

    <h2>شکست خط</h2>

    <p>
        خط اول
        <br>
        خط دوم
        <br>
        خط سوم
    </p>

    <hr>

    <h2>متن قالب‌بندی‌شده</h2>

    <pre>
HTML
CSS
JavaScript
    </pre>
</body>
</html>
```

## **10. اشتباهات رایج (Common Mistakes)**

### **10.1. استفاده از Enter برای ایجاد خط جدید**

روش نامناسب:

```
<p>
    First Line
    Second Line
    Third Line
</p>
```

مرورگر معمولاً این متن را به شکل یک پاراگراف پیوسته نمایش می‌دهد.

روش صحیح:

```
<p>
    First Line
    <br>
    Second Line
    <br>
    Third Line
</p>
```

### **10.2. استفاده از چندین فاصله برای تنظیم متن**

روش نامناسب:

```
<p>
    Name:          John
    Age:           25
    Country:       Germany
</p>
```

مرورگر فاصله‌های متوالی را فشرده می‌کند.

روش مناسب برای حفظ قالب‌بندی:

```
<pre>
Name:       John
Age:        25
Country:    Germany
</pre>
```

البته برای ساخت جدول اطلاعات در یک صفحه واقعی، استفاده از عناصر مناسب مانند `table` یا CSS Layout معمولاً انتخاب بهتری است.

### **10.3. استفاده از br برای ساخت پاراگراف**

روش نامناسب:

```
<p>First Paragraph.</p>
<br>
Second Paragraph.
<br>
Third Paragraph.
```

روش صحیح:

```
<p>First Paragraph.</p>

<p>Second Paragraph.</p>

<p>Third Paragraph.</p>
```

برای هر پاراگراف مستقل از `p` استفاده کنید.

### **10.4. استفاده از hr صرفاً برای ایجاد فاصله**

روش نامناسب:

```
<h1>HTML Tutorial</h1>

<hr>

<p>Learn HTML.</p>
```

اگر هدف فقط ایجاد فاصله باشد، بهتر است از CSS استفاده کنید.

```
<h1>HTML Tutorial</h1>

<p style="margin-top: 30px;">
    Learn HTML.
</p>
```

### **10.5. استفاده نادرست از pre**

روش نامناسب:

```
<pre>
This is a normal paragraph that should
automatically adjust to the available
screen width.
</pre>
```

عنصر `pre` فاصله‌ها و شکست خطوط را حفظ می‌کند؛ بنابراین برای متن معمولی که باید به‌صورت خودکار با عرض صفحه تطبیق پیدا کند، همیشه انتخاب مناسبی نیست.

روش مناسب:

```
<p>
    This is a normal paragraph that can
    wrap automatically based on the
    available screen width.
</p>
```

## **11. نکات تکمیلی (Beyond the Source)**

### **11.1. تفاوت Margin و Padding**

در HTML، پاراگراف‌ها معمولاً دارای Margin پیش‌فرض هستند.

برای مدیریت فاصله‌ها باید تفاوت Margin و Padding را بدانیم.

- `margin`: فاصله بیرونی عنصر را مشخص می‌کند.
    
- `padding`: فاصله داخلی عنصر را مشخص می‌کند.
    

مثال:

```
<p style="
    margin: 30px;
    padding: 20px;
    border: 1px solid black;
">
    This is a paragraph.
</p>
```

در این مثال:

- Margin فضای بیرون Border است.
    
- Padding فضای بین متن و Border است.
    

### **11.2. تغییر فاصله بین خطوط با line-height**

برای تنظیم فاصله عمودی بین خطوط متن از CSS Property به نام `line-height` استفاده می‌کنیم.

مثال:

```
<p style="line-height: 2;">
    HTML is a markup language.
    It is used to structure web pages.
    It works with CSS and JavaScript.
</p>
```

مقدار `2` یعنی ارتفاع خط تقریباً 2 برابر اندازه فونت خواهد بود.

مثال دیگر:

```
<p style="line-height: 30px;">
    This is the first line.
    This is the second line.
</p>
```

### **11.3. تفاوت white-space و pre**

هر دو می‌توانند در مدیریت فاصله‌ها و خطوط متن نقش داشته باشند، اما یکی عنصر HTML و دیگری ویژگی CSS است.

|ویژگی|`pre`|`white-space`|
|---|---|---|
|نوع|HTML Element|CSS Property|
|کاربرد|متن از پیش قالب‌بندی‌شده|کنترل رفتار فاصله‌ها و خطوط|
|حفظ فاصله‌ها|بله|وابسته به مقدار|
|حفظ شکست خطوط|بله|وابسته به مقدار|
|قابلیت استفاده روی عناصر دیگر|خیر، عنصر مستقل است|بله|

چند مقدار مهم `white-space`:

|مقدار|رفتار|
|---|---|
|`normal`|فشرده‌سازی فاصله‌ها و شکست خطوط عادی|
|`pre`|حفظ فاصله‌ها و شکست خطوط|
|`pre-wrap`|حفظ فاصله‌ها و خطوط همراه با امکان شکستن خطوط طولانی|
|`pre-line`|حفظ شکست خطوط و فشرده‌سازی فاصله‌های اضافی|

مثال:

```
<p style="white-space: pre-wrap;">
    HTML
    CSS
    JavaScript
</p>
```

این ویژگی زمانی مفید است که بخواهیم متن را در یک عنصر معمولی نگهداری کنیم، اما رفتار نمایش آن را تغییر دهیم.

### **11.4. نمایش متن‌های طولانی و Responsive**

متن‌های طولانی باید بتوانند متناسب با عرض صفحه نمایش داده شوند.

برای مثال:

```
<p style="
    max-width: 600px;
    line-height: 1.8;
">
    HTML is the standard markup language for
    creating web pages. It describes the
    structure of a webpage and consists of
    different elements.
</p>
```

در این مثال:

- `max-width` حداکثر عرض پاراگراف را مشخص می‌کند.
    
- `line-height` فاصله خطوط را تنظیم می‌کند.
    

### **11.5. تفاوت شکست خط و شکستن خودکار متن**

این دو مفهوم متفاوت هستند.

**Line Break با br:**

```
<p>
    First Line
    <br>
    Second Line
</p>
```

در اینجا برنامه‌نویس محل شکست خط را مشخص کرده است.

**Automatic Line Wrapping:**

```
<p style="width: 200px;">
    This is a long paragraph that automatically
    wraps when it reaches the available width.
</p>
```

در این حالت مرورگر براساس عرض موجود، متن را به خطوط مختلف تقسیم می‌کند.

نکته: برای متن‌های معمولی اجازه دهید مرورگر براساس فضای موجود خطوط را بشکند. از `br` فقط زمانی استفاده کنید که شکست خط از نظر معنایی یا ساختاری اهمیت دارد.

## **12. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Paragraph|پاراگراف|
|HTML Paragraph|پاراگراف در HTML|
|White Space|فضای خالی|
|Margin|فاصله بیرونی|
|Padding|فاصله داخلی|
|Horizontal Rule|خط افقی|
|Thematic Break|شکست موضوعی|
|Line Break|شکست خط|
|Preformatted Text|متن از پیش قالب‌بندی‌شده|
|Monospace Font|فونت تک‌عرض|
|Source Code|کد منبع|
|Browser|مرورگر|
|Text Wrapping|شکستن خودکار متن|
|Line Height|ارتفاع خط|
|Responsive|واکنش‌گرا|
|White-Space Property|ویژگی مدیریت فاصله‌ها|
|HTML Element|عنصر HTML|
|Empty Element|عنصر خالی|
|Code Highlighting|رنگ‌آمیزی کد|

## **13. تمرین‌ها (Exercises)**

### **تمرین 1: ایجاد پاراگراف**

یک سند HTML ایجاد کنید که شامل 3 پاراگراف مستقل باشد.

موضوع پاراگراف‌ها:

- Introduction to HTML
    
- Introduction to CSS
    
- Introduction to JavaScript
    

### **تمرین 2: بررسی رفتار مرورگر**

کد زیر را اجرا کنید و نتیجه نمایش آن را بررسی کنید:

```
<p>
    HTML
    CSS
    JavaScript
</p>
```

سپس توضیح دهید چرا متن در یک پاراگراف نمایش داده می‌شود.

### **تمرین 3: فاصله‌های اضافی**

کد زیر را اجرا کنید:

```
<p>
    Hello          World
</p>
```

مشخص کنید چرا تمام فاصله‌های اضافی در خروجی نمایش داده نمی‌شوند.

### **تمرین 4: استفاده از hr**

یک صفحه HTML بسازید که شامل 3 بخش باشد:

- About Me
    
- My Skills
    
- Contact
    

بین هر بخش از `hr` استفاده کنید.

### **تمرین 5: استفاده از br**

یک صفحه معرفی شخص بسازید که اطلاعات زیر را در خطوط جداگانه نمایش دهد:

- Name
    
- Age
    
- Country
    
- Email
    

تمام اطلاعات باید داخل یک عنصر `p` باشند.

### **تمرین 6: نمایش شعر با pre**

شعر زیر را با استفاده از عنصر `pre` نمایش دهید:

```
The sky is blue.
The sun is bright.
The stars appear.
Throughout the night.
```

### **تمرین 7: مقایسه p و br**

دو نمونه کد بنویسید:

- نمونه اول شامل 2 پاراگراف مستقل باشد.
    
- نمونه دوم شامل یک پاراگراف با 2 خط باشد.
    

توضیح دهید تفاوت ساختاری این دو چیست.

### **تمرین 8: اصلاح کد**

کد زیر را اصلاح کنید تا متن در خطوط و پاراگراف‌های صحیح نمایش داده شود.

```
<h1>My Website</h1>

<p>
    Welcome to my website.
    About Me
    I am a web developer.
    Contact
    Email: john@example.com
</p>
```

الزامات:

- برای هر بخش از Heading مناسب استفاده کنید.
    
- برای متن‌های مستقل از Paragraph استفاده کنید.
    
- بخش‌ها را با `hr` جدا کنید.
    

### **تمرین 9: استفاده از CSS**

یک پاراگراف ایجاد کنید و ویژگی‌های زیر را روی آن اعمال کنید:

- `font-size: 18px`
    
- `line-height: 2`
    
- `max-width: 500px`
    
- `margin-top: 30px`
    

### **تمرین 10: مقایسه pre و white-space**

دو پاراگراف ایجاد کنید:

- پاراگراف اول از `pre` استفاده کند.
    
- پاراگراف دوم از `white-space: pre-wrap` استفاده کند.
    

سپس تفاوت رفتار آن‌ها را بررسی کنید.

## **14. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Paragraphs</title>
</head>
<body>
    <h1>Web Development</h1>

    <p>HTML is used to structure web pages.</p>

    <p>CSS is used to style web pages.</p>

    <p>JavaScript adds interactivity to web pages.</p>
</body>
</html>
```

### **پاسخ تمرین 2**

```
<p>
    HTML
    CSS
    JavaScript
</p>
```

خروجی مفهومی:

```
HTML CSS JavaScript
```

زیرا مرورگر شکست خطوط موجود در Source Code را به‌صورت پیش‌فرض حفظ نمی‌کند و آن‌ها را مانند فاصله‌های معمولی مدیریت می‌کند.

### **پاسخ تمرین 3**

```
<p>
    Hello          World
</p>
```

خروجی:

```
Hello World
```

مرورگر فاصله‌های متوالی را معمولاً به یک فاصله تبدیل می‌کند.

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html>
<head>
    <title>My Profile</title>
</head>
<body>
    <h1>My Profile</h1>

    <h2>About Me</h2>
    <p>I am learning web development.</p>

    <hr>

    <h2>My Skills</h2>
    <p>HTML, CSS, and JavaScript.</p>

    <hr>

    <h2>Contact</h2>
    <p>Email: john@example.com</p>
</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html>
<head>
    <title>Personal Information</title>
</head>
<body>
    <h1>My Information</h1>

    <p>
        Name: John Doe
        <br>
        Age: 25
        <br>
        Country: Germany
        <br>
        Email: john@example.com
    </p>
</body>
</html>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html>
<head>
    <title>My Poem</title>
</head>
<body>
    <h1>My Poem</h1>

    <pre>
The sky is blue.
The sun is bright.
The stars appear.
Throughout the night.
    </pre>
</body>
</html>
```

### **پاسخ تمرین 7**

**نمونه اول: دو پاراگراف مستقل**

```
<p>First Paragraph.</p>

<p>Second Paragraph.</p>
```

**نمونه دوم: یک پاراگراف با دو خط**

```
<p>
    First Line.
    <br>
    Second Line.
</p>
```

تفاوت:

- نمونه اول شامل 2 عنصر مستقل `p` است.
    
- نمونه دوم فقط یک عنصر `p` دارد که داخل آن یک `br` قرار گرفته است.
    

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>My Website</h1>

    <p>Welcome to my website.</p>

    <hr>

    <h2>About Me</h2>

    <p>I am a web developer.</p>

    <hr>

    <h2>Contact</h2>

    <p>Email: john@example.com</p>
</body>
</html>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html>
<head>
    <title>CSS Paragraph</title>
</head>
<body>
    <p style="
        font-size: 18px;
        line-height: 2;
        max-width: 500px;
        margin-top: 30px;
    ">
        HTML is a markup language used to
        create and structure web pages.
        It works with CSS and JavaScript.
    </p>
</body>
</html>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html>
<head>
    <title>Pre and White Space</title>
</head>
<body>
    <h1>Pre Element</h1>

    <pre>
HTML
    CSS
        JavaScript
    </pre>

    <h1>White Space Property</h1>

    <p style="white-space: pre-wrap;">
HTML
    CSS
        JavaScript
    </p>
</body>
</html>
```

توضیح:

- `pre` یک عنصر HTML مستقل است که متن را از پیش قالب‌بندی‌شده نمایش می‌دهد.
    
- `white-space: pre-wrap` همان رفتار حفظ فاصله‌ها و خطوط را روی یک عنصر دیگر اعمال می‌کند و اجازه می‌دهد خطوط طولانی در صورت نیاز شکسته شوند.
    

## **15. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت صفحه مقاله آموزشی HTML**

در این پروژه باید یک صفحه مقاله آموزشی درباره HTML ایجاد کنید.

ساختار پیشنهادی:

```
HTML-Article/
│
└── index.html
```

**الزامات پروژه:**

**1. عنوان اصلی**

- یک `h1` برای عنوان مقاله ایجاد کنید.
    
- یک Paragraph برای معرفی مقاله بنویسید.
    

**2. بخش‌های مقاله**

- حداقل 3 بخش با استفاده از `h2` ایجاد کنید.
    
- برای هر بخش حداقل 2 پاراگراف بنویسید.
    
- از `hr` برای جدا کردن بخش‌های موضوعی استفاده کنید.
    

**3. شکست خطوط**

- در یکی از بخش‌ها از `br` برای نمایش متن چندخطی استفاده کنید.

**4. متن قالب‌بندی‌شده**

- یک نمونه شعر یا متن چندخطی ایجاد کنید.
    
- برای نمایش آن از `pre` استفاده کنید.
    

**5. CSS**

- اندازه فونت پاراگراف‌ها را تنظیم کنید.
    
- فاصله خطوط را با `line-height` تغییر دهید.
    
- حداکثر عرض پاراگراف‌ها را با `max-width` مشخص کنید.
    

**6. ساختار کد**

- تمام عناصر HTML را به‌درستی باز و بسته کنید.
    
- از `p` برای پاراگراف‌های مستقل استفاده کنید.
    
- از `br` برای ایجاد فاصله‌های غیرضروری استفاده نکنید.
    

## **16. سؤالات ارزیابی و مصاحبه (Review Questions)**

**1. عنصر p در HTML چه کاربردی دارد؟**

برای تعریف و نمایش یک پاراگراف استفاده می‌شود.

**2. آیا هر پاراگراف به‌صورت پیش‌فرض از خط جدید شروع می‌شود؟**

بله. پاراگراف‌ها به‌صورت پیش‌فرض از خط جدید شروع می‌شوند.

**3. چرا بین پاراگراف‌ها فاصله وجود دارد؟**

زیرا مرورگرها به‌صورت پیش‌فرض برای پاراگراف‌ها Margin در نظر می‌گیرند.

**4. آیا Enter در Source Code باعث شکست خط در خروجی می‌شود؟**

خیر. مرورگر معمولاً شکست خطوط اضافی در متن HTML را نادیده می‌گیرد.

**5. مرورگر با فاصله‌های متوالی در HTML چه می‌کند؟**

معمولاً آن‌ها را به یک فاصله معمولی تبدیل می‌کند.

**6. عنصر hr چه کاربردی دارد؟**

برای مشخص کردن یک تغییر موضوعی در محتوا استفاده می‌شود.

**7. آیا hr یک Empty Element است؟**

بله. این عنصر تگ پایانی ندارد.

**8. عنصر br چه کاربردی دارد؟**

برای ایجاد شکست خط بدون ایجاد پاراگراف جدید استفاده می‌شود.

**9. تفاوت p و br چیست؟**

`p` یک پاراگراف مستقل ایجاد می‌کند؛ اما `br` فقط ادامه متن را به خط بعدی منتقل می‌کند.

**10. آیا br یک Empty Element است؟**

بله. این عنصر محتوای داخلی و تگ پایانی ندارد.

**11. عنصر pre چه کاربردی دارد؟**

برای نمایش متن از پیش قالب‌بندی‌شده و حفظ فاصله‌ها و شکست خطوط استفاده می‌شود.

**12. فونت پیش‌فرض pre معمولاً چه نوعی است؟**

Monospace.

**13. چرا متن شعر در یک Paragraph معمولی ممکن است در یک خط نمایش داده شود؟**

زیرا مرورگر شکست خطوط موجود در Source Code را به‌صورت پیش‌فرض حفظ نمی‌کند.

**14. برای حفظ خطوط شعر از چه روش‌هایی استفاده می‌کنیم؟**

می‌توانیم از `br` یا `pre` استفاده کنیم.

**15. تفاوت pre و p چیست؟**

`p` برای متن معمولی استفاده می‌شود و فاصله‌ها و شکست خطوط اضافی را حفظ نمی‌کند؛ اما `pre` قالب‌بندی متن را حفظ می‌کند.

**16. آیا می‌توان ظاهر hr را با CSS تغییر داد؟**

بله. با ویژگی‌هایی مانند `border`، `height`، `width` و `background-color`.

**17. آیا استفاده از br برای ایجاد فاصله عمودی مناسب است؟**

خیر. برای فاصله‌گذاری ظاهری بهتر است از CSS و ویژگی‌هایی مانند `margin` استفاده کنیم.

**18. white-space چیست؟**

یک CSS Property است که نحوه مدیریت فاصله‌ها و شکست خطوط متن را مشخص می‌کند.

**منبع اصلی:** صفحه HTML Paragraphs از W3Schools.

---