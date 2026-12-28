# **فصل 4 - عناصر HTML (HTML Elements)**

در این فصل با یکی از بنیادی‌ترین مفاهیم HTML، یعنی عناصر (Elements) آشنا می‌شویم.

هر صفحه HTML از مجموعه‌ای از عناصر تشکیل شده است. این عناصر ساختار و محتوای صفحه را مشخص می‌کنند؛ از عنوان‌ها و پاراگراف‌ها گرفته تا تصاویر، لینک‌ها و بخش‌های مختلف صفحه.

در این فصل یاد می‌گیریم:

- عنصر HTML چیست و از چه قسمت‌هایی تشکیل می‌شود.
    
- تفاوت Tag و Element چیست.
    
- تگ آغازین و تگ پایانی چه کاربردی دارند.
    
- عناصر تو در تو (Nested Elements) چگونه ساخته می‌شوند.
    
- عناصر خالی (Empty Elements) چه تفاوتی با عناصر معمولی دارند.
    
- چرا نباید تگ پایانی را فراموش کنیم.
    
- حساس نبودن HTML به حروف بزرگ و کوچک (Case Sensitivity).
    

## **1. مقدمه**

HTML مخفف HyperText Markup Language است و برای تعریف ساختار محتوای صفحات وب استفاده می‌شود.

برای ساخت یک صفحه HTML از عناصر مختلفی استفاده می‌کنیم.

برای مثال:

```
<h1>My First Heading</h1>

<p>My first paragraph.</p>
```

در این کد:

- عنصر `h1` یک عنوان ایجاد می‌کند.
    
- عنصر `p` یک پاراگراف ایجاد می‌کند.
    

هر عنصر HTML وظیفه مشخصی دارد و مرورگر براساس نوع عنصر، محتوای آن را پردازش و نمایش می‌دهد.

## **2. عنصر HTML چیست؟ (What Is an HTML Element?)**

عنصر HTML معمولاً از 3 قسمت اصلی تشکیل می‌شود:

1. تگ آغازین (Start Tag)
    
2. محتوای عنصر (Element Content)
    
3. تگ پایانی (End Tag)
    

ساختار عمومی:

```
<tagname>Content goes here...</tagname>
```

برای مثال:

```
<p>This is a paragraph.</p>
```

اجزای این عنصر:

```
<p>                This is a paragraph.          </p>
│                  │                             │
Start Tag          Element Content               End Tag
```

در این مثال:

- `<p>` تگ آغازین است.
    
- `This is a paragraph.` محتوای عنصر است.
    
- `</p>` تگ پایانی است.
    

مجموع این قسمت‌ها یک HTML Element را تشکیل می‌دهند.

### **2.1. مثال‌های مختلف از عناصر HTML**

**عنصر Heading:**

```
<h1>Welcome to HTML</h1>
```

**عنصر Paragraph:**

```
<p>This is my first paragraph.</p>
```

**عنصر Link:**

```
<a href="https://example.com">Visit Website</a>
```

**عنصر Button:**

```
<button>Click Me</button>
```

**عنصر Division:**

```
<div>
    This is a container.
</div>
```

هرکدام از این مثال‌ها یک عنصر HTML هستند.

### **2.2. تفاوت Tag و Element**

یکی از مفاهیم مهم در HTML، تفاوت بین Tag و Element است.

**Tag (تگ):**

تگ بخشی از کد HTML است که با علامت‌های زاویه‌ای (Angle Brackets) مشخص می‌شود.

مثال:

```
<p>
</p>
```

**Element (عنصر):**

عنصر شامل تگ آغازین، محتوا و تگ پایانی است.

مثال:

```
<p>Hello World</p>
```

تفاوت:

|مفهوم|توضیح|
|---|---|
|Start Tag|تگ آغازین عنصر|
|End Tag|تگ پایانی عنصر|
|Content|محتوای داخل عنصر|
|Element|مجموعه ساختار عنصر|

نکته: هر Tag به‌تنهایی یک Element کامل نیست؛ اما در گفت‌وگوهای روزمره برنامه‌نویسی گاهی این دو اصطلاح به‌جای یکدیگر استفاده می‌شوند.

### **2.3. جدول اجزای عناصر HTML**

|Start Tag|Element Content|End Tag|
|---|---|---|
|`<h1>`|A Heading|`</h1>`|
|`<p>`|A paragraph|`</p>`|
|`<div>`|A container|`</div>`|
|`<button>`|Click Me|`</button>`|
|`<strong>`|Important Text|`</strong>`|

توجه کنید که همه عناصر HTML الزاماً محتوای متنی ندارند یا به تگ پایانی نیاز ندارند. این موضوع را در بخش Empty Elements بررسی می‌کنیم.

## **3. ساختار عناصر HTML (HTML Element Structure)**

### **3.1. تگ آغازین (Start Tag)**

تگ آغازین مشخص می‌کند که یک عنصر HTML از کجا شروع می‌شود.

ساختار:

```
<tagname>
```

مثال:

```
<p>
```

در این مثال، یک عنصر Paragraph آغاز می‌شود.

### **3.2. تگ پایانی (End Tag)**

تگ پایانی مشخص می‌کند که یک عنصر HTML در کجا به پایان می‌رسد.

ساختار:

```
</tagname>
```

تفاوت اصلی آن با تگ آغازین وجود علامت `/` قبل از نام تگ است.

مثال:

```
</p>
```

### **3.3. محتوای عنصر (Element Content)**

محتوای عنصر می‌تواند متن یا عناصر HTML دیگر باشد.

مثال متنی:

```
<p>Hello World</p>
```

مثال شامل عنصر دیگر:

```
<p>
    Welcome to
    <strong>HTML</strong>
</p>
```

در مثال دوم:

- عنصر `p` یک پاراگراف ایجاد می‌کند.
    
- عنصر `strong` متن داخل خود را مهم و برجسته می‌کند.
    

### **3.4. ساختار کامل یک عنصر**

```
<h1>HTML Tutorial</h1>
```

ساختار:

```
<h1>HTML Tutorial</h1>
 │         │          │
 │         │          └── End Tag
 │         └── Content
 └── Start Tag

Complete Element:
<h1>HTML Tutorial</h1>
```

### **3.5. عناصر بدون محتوای متنی**

بعضی عناصر محتوای متنی ندارند، اما همچنان یک Element محسوب می‌شوند.

برای مثال:

```
<br>
```

عنصر `br` برای ایجاد شکست خط (Line Break) استفاده می‌شود.

این عنصر محتوای داخلی ندارد و به تگ پایانی نیز نیاز ندارد.

## **4. عناصر تو در تو (Nested HTML Elements)**

عناصر HTML می‌توانند داخل عناصر دیگر قرار بگیرند.

به این ساختار Nested Elements گفته می‌شود.

برای مثال:

```
<div>
    <h1>My Website</h1>

    <p>Welcome to my website.</p>
</div>
```

در این مثال:

- `div` عنصر والد (Parent Element) است.
    
- `h1` و `p` عناصر فرزند (Child Elements) هستند.
    
- هر دو عنصر داخل `div` قرار گرفته‌اند.
    

### **4.1. ساختار والد و فرزند**

```
<div>
    <h1>HTML Tutorial</h1>
    <p>Learn HTML step by step.</p>
</div>
```

ساختار:

```
div (Parent)
│
├── h1 (Child)
│   └── HTML Tutorial
│
└── p (Child)
    └── Learn HTML step by step.
```

### **4.2. چند سطح تو در تو**

می‌توانیم عناصر را در چندین سطح داخل یکدیگر قرار دهیم.

```
<div>
    <section>
        <h1>Frontend Development</h1>

        <div>
            <h2>HTML</h2>
            <p>Learn HTML basics.</p>
        </div>
    </section>
</div>
```

ساختار:

```
div
└── section
    ├── h1
    └── div
        ├── h2
        └── p
```

هر عنصر می‌تواند نسبت به عنصر بالادستی خود Child و نسبت به عناصر داخلی خود Parent باشد.

### **4.3. قوانین مهم Nesting**

هنگام قرار دادن عناصر داخل یکدیگر باید ترتیب باز و بسته شدن آن‌ها صحیح باشد.

مثال صحیح:

```
<div>
    <p>
        This is a
        <strong>correct</strong>
        example.
    </p>
</div>
```

مثال نادرست:

```
<div>
    <p>
        This is a
        <strong>wrong example.
    </p>
</div>
```

در مثال نادرست، عنصر `strong` قبل از بسته شدن، با تگ پایانی `p` مواجه شده است.

روش صحیح باید تگ داخلی را قبل از تگ خارجی ببندد.

**قاعده مهم:** آخرین عنصری که باز می‌شود، باید زودتر از عناصر والد خود بسته شود؛ البته این قاعده درباره عناصر خالی که تگ پایانی ندارند، کاربرد ندارد.

### **4.4. سند HTML از عناصر تو در تو تشکیل شده است**

یک سند HTML کامل از مجموعه‌ای از عناصر تو در تو ساخته می‌شود.

مثال:

```
<!DOCTYPE html>
<html>
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>My First Heading</h1>

    <p>My first paragraph.</p>
</body>
</html>
```

در این سند:

- `html` عنصر ریشه (Root Element) است.
    
- `head` اطلاعات و تنظیمات سند را نگهداری می‌کند.
    
- `title` عنوان سند را مشخص می‌کند.
    
- `body` محتوای اصلی قابل‌نمایش صفحه را دربر می‌گیرد.
    
- `h1` یک عنوان ایجاد می‌کند.
    
- `p` یک پاراگراف ایجاد می‌کند.
    

ساختار کلی:

```
html (Root Element)
│
├── head
│   └── title
│
└── body
    ├── h1
    └── p
```

### **4.5. عنصر ریشه (Root Element)**

عنصر `html` ریشه سند HTML است.

تمام عناصر اصلی سند، در نهایت داخل این عنصر قرار می‌گیرند.

```
<html>
    <head>
        <title>My Website</title>
    </head>

    <body>
        <h1>Hello World</h1>
    </body>
</html>
```

عنصر `html` دارای تگ آغازین و پایانی است:

```
<html>
</html>
```

### **4.6. عنصر Body**

عنصر `body` محتوای اصلی سند HTML را مشخص می‌کند.

```
<body>
    <h1>My First Heading</h1>
    <p>My first paragraph.</p>
</body>
```

عنصر `body` نیز دارای تگ آغازین و پایانی است.

محتوای اصلی صفحه وب مانند Headingها، Paragraphها، تصاویر و لینک‌ها معمولاً داخل `body` قرار می‌گیرد.

## **5. عناصر خالی (Empty HTML Elements)**

همه عناصر HTML از تگ آغازین، محتوا و تگ پایانی تشکیل نمی‌شوند.

برخی عناصر هیچ محتوایی ندارند و به همین دلیل به آن‌ها عناصر خالی (Empty Elements) گفته می‌شود.

این عناصر:

- محتوای داخلی ندارند.
    
- تگ پایانی ندارند.
    
- معمولاً برای ایجاد یک ساختار یا عملکرد مشخص در صفحه استفاده می‌شوند.
    

### **5.1. عنصر br**

عنصر `br` برای ایجاد شکست خط (Line Break) استفاده می‌شود.

مثال:

```
<p>
    This is the first line.
    <br>
    This is the second line.
</p>
```

خروجی مفهومی:

```
This is the first line.
This is the second line.
```

در این مثال، عنصر `br` باعث می‌شود متن بعد از آن در خط جدید نمایش داده شود.

ساختار عنصر:

```
<br>
```

عنصر `br`:

- تگ آغازین دارد.
    
- محتوای داخلی ندارد.
    
- تگ پایانی ندارد.
    

### **5.2. تفاوت Empty Element و Normal Element**

|ویژگی|Normal Element|Empty Element|
|---|---|---|
|تگ آغازین|دارد|دارد|
|محتوای داخلی|می‌تواند داشته باشد|ندارد|
|تگ پایانی|معمولاً دارد|ندارد|
|مثال|`p`|`br`|

مثال Normal Element:

```
<p>Hello World</p>
```

مثال Empty Element:

```
<br>
```

### **5.3. نمونه‌های دیگر Empty Elements**

علاوه بر `br`، عناصر خالی دیگری نیز در HTML وجود دارند.

**عنصر img:**

برای نمایش تصویر استفاده می‌شود.

```
<img src="image.jpg" alt="A sample image">
```

**عنصر hr:**

برای ایجاد یک شکست موضوعی (Thematic Break) که معمولاً به شکل یک خط افقی نمایش داده می‌شود، استفاده می‌شود.

```
<hr>
```

**عنصر input:**

برای ایجاد یک کنترل ورودی در فرم‌ها استفاده می‌شود.

```
<input type="text" placeholder="Enter your name">
```

**عنصر meta:**

برای تعریف اطلاعات متادیتا درباره سند HTML استفاده می‌شود.

```
<meta charset="UTF-8">
```

### **5.4. آیا Empty Elementها به Slash نیاز دارند؟**

در HTML معمولی، برای عناصر خالی از شکل زیر استفاده می‌کنیم:

```
<br>
<img src="image.jpg" alt="Sample">
<hr>
```

گاهی ممکن است این شکل را مشاهده کنید:

```
<br />
<img src="image.jpg" alt="Sample" />
```

در HTML، نوشتن Slash قبل از `>` برای عناصر خالی ضروری نیست.

بنابراین شکل ساده و رایج آن‌ها بدون Slash است.

نکته: قواعد مربوط به XHTML متفاوت است و در آن ساختار خودبسته‌شونده (Self-Closing Syntax) اهمیت دارد.

## **6. فراموش نکردن تگ پایانی (Never Skip the End Tag)**

یکی از اشتباهات رایج در HTML، فراموش کردن تگ پایانی عناصر است.

بعضی عناصر ممکن است حتی بدون تگ پایانی نیز در مرورگر به‌درستی نمایش داده شوند؛ اما نباید به این رفتار تکیه کنیم.

### **6.1. مثال بدون تگ پایانی**

```
<html>
<body>

<p>This is a paragraph

<p>This is another paragraph

</body>
</html>
```

ممکن است مرورگر بتواند این کد را نمایش دهد؛ زیرا در بعضی شرایط، مرورگرها تگ‌های پایانی حذف‌شده را به‌صورت خودکار تشخیص می‌دهند.

اما این موضوع به معنی صحیح بودن کد نیست.

### **6.2. مشکلات حذف تگ پایانی**

فراموش کردن تگ پایانی ممکن است باعث مشکلاتی شود:

- مرورگر نتواند ساختار موردنظر را به‌درستی تشخیص دهد.
    
- عناصر به‌صورت ناخواسته داخل یکدیگر قرار بگیرند.
    
- استایل‌های CSS به عناصر اشتباهی اعمال شوند.
    
- ساختار DOM با انتظار برنامه‌نویس متفاوت باشد.
    
- تغییرات بعدی کد دشوارتر شود.
    

### **6.3. روش صحیح**

همیشه تگ پایانی عناصر معمولی را بنویسید.

روش نامناسب:

```
<div>
    <h1>My Website

    <p>Welcome to my website.
</div>
```

روش مناسب:

```
<div>
    <h1>My Website</h1>

    <p>Welcome to my website.</p>
</div>
```

**نکته مهم:** عناصر خالی مانند `br`، `img` و `input` تگ پایانی ندارند؛ اما برای عناصر معمولی باید تگ پایانی مناسب را بنویسیم.

## **7. حساس نبودن HTML به حروف بزرگ و کوچک (HTML Is Not Case Sensitive)**

HTML نسبت به حروف بزرگ و کوچک در نام تگ‌ها حساس نیست (Case Insensitive).

یعنی مرورگر این دو کد را یکسان در نظر می‌گیرد:

```
<p>Hello World</p>
```

```
<P>Hello World</P>
```

هر دو یک عنصر Paragraph ایجاد می‌کنند.

### **7.1. مثال‌های مختلف**

```
<H1>My Heading</H1>

<P>My Paragraph</P>

<DIV>
    <STRONG>Important Text</STRONG>
</DIV>
```

این کد از نظر نام تگ‌ها معتبر است و مرورگر آن را پردازش می‌کند.

### **7.2. چرا باید از حروف کوچک استفاده کنیم؟**

با وجود اینکه HTML به بزرگی و کوچکی حروف حساس نیست، بهتر است همیشه نام تگ‌ها را با حروف کوچک بنویسیم.

روش پیشنهادی:

```
<h1>My Heading</h1>

<p>My Paragraph</p>

<div>
    <strong>Important Text</strong>
</div>
```

دلایل استفاده از حروف کوچک:

- خوانایی بهتر کد
    
- یکپارچگی در پروژه
    
- هماهنگی با سبک رایج برنامه‌نویسی HTML
    
- سازگاری بهتر با استانداردهای سخت‌گیرانه‌تر مانند XHTML
    

**نکته:** در XHTML استفاده از حروف کوچک برای نام عناصر الزامی است؛ اما در HTML معمولی چنین الزامی وجود ندارد.

## **8. عناصر مهم در ساختار HTML**

در صفحه آموزشی W3Schools چند عنصر پایه برای آشنایی با ساختار سند معرفی شده‌اند.

|عنصر|کاربرد|
|---|---|
|`<html>`|عنصر ریشه سند HTML|
|`<body>`|محتوای اصلی سند|
|`<h1>` تا `<h6>`|ایجاد عنوان‌های HTML|
|`<head>`|نگهداری اطلاعات و تنظیمات سند|
|`<p>`|ایجاد پاراگراف|
|`<br>`|ایجاد شکست خط|

### **8.1. عنصر html**

```
<html>
    <!-- HTML Document -->
</html>
```

ریشه سند HTML را مشخص می‌کند.

### **8.2. عنصر body**

```
<body>
    <h1>Welcome</h1>
    <p>This is a website.</p>
</body>
```

محتوای اصلی صفحه را دربر می‌گیرد.

### **8.3. عناصر Heading**

```
<h1>Main Heading</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
```

برای ایجاد عنوان‌ها و مشخص کردن ساختار محتوا استفاده می‌شوند.

### **8.4. عنصر p**

```
<p>This is a paragraph.</p>
```

برای ایجاد یک پاراگراف استفاده می‌شود.

### **8.5. عنصر br**

```
<p>
    First Line
    <br>
    Second Line
</p>
```

برای انتقال ادامه محتوا به خط بعدی استفاده می‌شود.

## **9. مثال‌های آموزشی (Examples)**

### **Example 1: یک عنصر ساده**

```
<p>Hello World</p>
```

توضیح:

- `<p>` تگ آغازین است.
    
- `Hello World` محتوای عنصر است.
    
- `</p>` تگ پایانی است.
    

### **Example 2: چند عنصر در یک سند**

```
<!DOCTYPE html>
<html>
<body>
    <h1>My First Heading</h1>

    <p>My first paragraph.</p>

    <p>My second paragraph.</p>
</body>
</html>
```

در این مثال چند عنصر HTML در کنار یکدیگر قرار گرفته‌اند.

### **Example 3: عناصر تو در تو**

```
<!DOCTYPE html>
<html>
<body>
    <div>
        <h1>My Website</h1>

        <p>Welcome to my website.</p>
    </div>
</body>
</html>
```

عنصر `div` شامل یک Heading و یک Paragraph است.

### **Example 4: عنصر خالی**

```
<p>
    Hello
    <br>
    World
</p>
```

عنصر `br` باعث ایجاد شکست خط می‌شود.

### **Example 5: ترکیب عناصر مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Elements</title>
</head>
<body>
    <div>
        <h1>HTML Tutorial</h1>

        <p>
            Learn HTML step by step.
        </p>

        <hr>

        <h2>HTML Elements</h2>

        <p>
            HTML elements define the structure of a webpage.
        </p>
    </div>
</body>
</html>
```

در این مثال از عناصر زیر استفاده شده است:

- `html`
    
- `head`
    
- `title`
    
- `body`
    
- `div`
    
- `h1`
    
- `p`
    
- `hr`
    
- `h2`
    

## **10. مثال‌های کاربردی (Practical Examples)**

### **10.1. ساخت کارت معرفی شخص**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Profile Card</title>
</head>
<body>
    <div>
        <h1>John Doe</h1>

        <p>Frontend Developer</p>

        <hr>

        <div>
            <h2>About Me</h2>

            <p>
                I am learning HTML, CSS, and JavaScript.
            </p>
        </div>

        <div>
            <h2>Skills</h2>

            <p>HTML</p>
            <p>CSS</p>
            <p>JavaScript</p>
        </div>
    </div>
</body>
</html>
```

نکات:

- `div` برای گروه‌بندی عناصر استفاده شده است.
    
- `h1` عنوان اصلی کارت است.
    
- `h2` عنوان بخش‌های داخلی است.
    
- `p` برای نمایش توضیحات استفاده شده است.
    
- `hr` بخش‌های مختلف را از یکدیگر جدا می‌کند.
    

### **10.2. ساخت صفحه معرفی دوره آموزشی**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Course</title>
</head>
<body>
    <div>
        <h1>HTML Course</h1>

        <p>
            Learn how to build web pages with HTML.
        </p>

        <hr>

        <div>
            <h2>Course Introduction</h2>

            <p>
                This course teaches HTML from basic to advanced concepts.
            </p>
        </div>

        <div>
            <h2>Course Topics</h2>

            <p>HTML Elements</p>
            <p>HTML Attributes</p>
            <p>HTML Headings</p>
            <p>HTML Paragraphs</p>
        </div>

        <div>
            <h2>Requirements</h2>

            <p>No previous HTML experience is required.</p>
        </div>
    </div>
</body>
</html>
```

### **10.3. ساخت ساختار چندسطحی مستندات**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Frontend Documentation</title>
</head>
<body>
    <div>
        <h1>Frontend Documentation</h1>

        <div>
            <h2>HTML</h2>

            <div>
                <h3>HTML Elements</h3>
                <p>Learn about HTML elements.</p>
            </div>

            <div>
                <h3>HTML Attributes</h3>
                <p>Learn about HTML attributes.</p>
            </div>
        </div>

        <hr>

        <div>
            <h2>CSS</h2>

            <div>
                <h3>CSS Selectors</h3>
                <p>Learn how to select HTML elements.</p>
            </div>

            <div>
                <h3>CSS Properties</h3>
                <p>Learn how to style HTML elements.</p>
            </div>
        </div>

        <hr>

        <div>
            <h2>JavaScript</h2>

            <div>
                <h3>Variables</h3>
                <p>Learn how to store data.</p>
            </div>

            <div>
                <h3>Functions</h3>
                <p>Learn how to create reusable code.</p>
            </div>
        </div>
    </div>
</body>
</html>
```

## **11. اشتباهات رایج (Common Mistakes)**

### **11.1. فراموش کردن تگ پایانی**

اشتباه:

```
<p>Hello World
```

روش صحیح:

```
<p>Hello World</p>
```

برای عناصر معمولی، تگ پایانی را فراموش نکنید.

### **11.2. اشتباه در ترتیب بسته شدن عناصر**

اشتباه:

```
<div>
    <p>
        <strong>Hello World</p>
    </strong>
</div>
```

روش صحیح:

```
<div>
    <p>
        <strong>Hello World</strong>
    </p>
</div>
```

ابتدا باید عنصر داخلی و سپس عنصر والد بسته شود.

### **11.3. استفاده از تگ پایانی برای Empty Element**

روش نامناسب:

```
<br></br>
<img src="image.jpg" alt="Sample"></img>
```

روش صحیح:

```
<br>
<img src="image.jpg" alt="Sample">
```

عناصر خالی در HTML تگ پایانی ندارند.

### **11.4. استفاده نامنظم از حروف بزرگ و کوچک**

روش نامناسب:

```
<HTML>
    <BODY>
        <H1>Welcome</H1>
        <P>Hello World</P>
    </BODY>
</HTML>
```

روش پیشنهادی:

```
<html>
    <body>
        <h1>Welcome</h1>
        <p>Hello World</p>
    </body>
</html>
```

هر دو از نظر HTML معمولی قابل‌پردازش هستند، اما استفاده از حروف کوچک خوانایی و یکپارچگی کد را بهتر می‌کند.

### **11.5. قرار دادن عناصر در محل نامناسب**

ساختار نامناسب:

```
<html>
    <h1>My Website</h1>

    <p>Welcome to my website.</p>
</html>
```

ساختار پیشنهادی:

```
<html>
    <head>
        <title>My Website</title>
    </head>

    <body>
        <h1>My Website</h1>

        <p>Welcome to my website.</p>
    </body>
</html>
```

محتوای قابل‌نمایش صفحه باید در ساختار مناسب، معمولاً داخل `body` قرار بگیرد.

## **12. نکات کلیدی (Key Notes)**

- عنصر HTML معمولاً از تگ آغازین، محتوا و تگ پایانی تشکیل می‌شود.
    
- مجموع تگ آغازین، محتوا و تگ پایانی یک Element را تشکیل می‌دهد.
    
- Tag و Element دو مفهوم متفاوت هستند.
    
- تگ آغازین با `<` و `>` مشخص می‌شود.
    
- تگ پایانی با `</` شروع می‌شود.
    
- عناصر HTML می‌توانند داخل عناصر دیگر قرار بگیرند.
    
- به عناصر داخل یک عنصر دیگر Nested Elements گفته می‌شود.
    
- عنصر `html` ریشه سند HTML است.
    
- عنصر `body` محتوای اصلی سند را دربر می‌گیرد.
    
- بعضی عناصر مانند `br` هیچ محتوایی ندارند.
    
- به عناصر بدون محتوا Empty Elements گفته می‌شود.
    
- Empty Elementها در HTML تگ پایانی ندارند.
    
- فراموش کردن تگ پایانی ممکن است باعث نتایج غیرمنتظره شود.
    
- HTML نسبت به حروف بزرگ و کوچک در نام تگ‌ها حساس نیست.
    
- بهتر است نام تگ‌ها را همیشه با حروف کوچک بنویسیم.
    
- در XHTML استفاده از نام تگ‌های کوچک الزامی است.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|HTML Element|عنصر HTML|
|Tag|تگ|
|Start Tag|تگ آغازین|
|End Tag|تگ پایانی|
|Element Content|محتوای عنصر|
|Nested Elements|عناصر تو در تو|
|Parent Element|عنصر والد|
|Child Element|عنصر فرزند|
|Root Element|عنصر ریشه|
|Empty Element|عنصر خالی|
|Normal Element|عنصر معمولی|
|Line Break|شکست خط|
|Self-Closing|ساختار خودبسته‌شونده|
|Angle Brackets|علامت‌های زاویه‌ای|
|Case Sensitive|حساس به بزرگی و کوچکی حروف|
|Case Insensitive|غیرحساس به بزرگی و کوچکی حروف|
|Document Structure|ساختار سند|
|DOM|مدل شیءگرای سند|
|HTML Standard|استاندارد HTML|
|XHTML|نسخه مبتنی بر XML از HTML|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1: تشخیص اجزای Element**

کد زیر را بررسی کنید:

```
<h1>Welcome to HTML</h1>
```

مشخص کنید:

- Start Tag کدام است؟
    
- Element Content کدام است؟
    
- End Tag کدام است؟
    
- کل Element کدام است؟
    

### **تمرین 2: ساخت عناصر ساده**

یک فایل HTML ایجاد کنید که شامل موارد زیر باشد:

- یک Heading با `h1`
    
- دو Paragraph با `p`
    
- یک Heading دیگر با `h2`
    
- یک Paragraph دیگر
    

### **تمرین 3: ساخت عناصر تو در تو**

کد HTML ایجاد کنید که ساختار زیر را داشته باشد:

```
div
│
├── h1
├── p
└── div
    ├── h2
    └── p
```

### **تمرین 4: استفاده از Empty Elements**

یک صفحه HTML بسازید که:

- شامل 3 خط متن باشد.
    
- برای ایجاد شکست خط از `br` استفاده کند.
    
- با استفاده از `hr` دو بخش صفحه را از یکدیگر جدا کند.
    

### **تمرین 5: اصلاح کد**

کد زیر دارای چند اشتباه است. آن را اصلاح کنید.

```
<HTML>
<BODY>

<div>
    <h1>My Website

    <p>Welcome to my website.

    <strong>Important Text</p>
</div>

<br></br>

</BODY>
</HTML>
```

### **تمرین 6: تشخیص Parent و Child**

در کد زیر مشخص کنید کدام عنصر Parent و کدام عناصر Child هستند.

```
<div>
    <section>
        <h1>Frontend Development</h1>

        <p>Learn web development.</p>
    </section>
</div>
```

### **تمرین 7: ساخت یک سند کامل**

یک سند HTML ایجاد کنید که شامل موارد زیر باشد:

- `DOCTYPE`
    
- عنصر `html`
    
- عنصر `head`
    
- عنصر `title`
    
- عنصر `body`
    
- یک `h1`
    
- حداقل 2 عدد `p`
    

### **تمرین 8: تشخیص Empty Elements**

مشخص کنید کدام عناصر زیر Empty Element هستند:

```
<p>Hello</p>

<br>

<img src="image.jpg" alt="Image">

<div>Content</div>

<hr>

<input type="text">

<strong>Important</strong>
```

### **تمرین 9: اصلاح Nesting**

کد زیر را اصلاح کنید تا ترتیب باز و بسته شدن عناصر صحیح باشد.

```
<div>
    <section>
        <h1>HTML</h1>

        <p>
            Learn
            <strong>HTML</p>
        </strong>
    </section>
</div>
```

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<h1>Welcome to HTML</h1>
```

- Start Tag: `<h1>`
    
- Element Content: `Welcome to HTML`
    
- End Tag: `</h1>`
    
- Complete Element: `<h1>Welcome to HTML</h1>`
    

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html>
<head>
    <title>Basic Elements</title>
</head>
<body>
    <h1>HTML Tutorial</h1>

    <p>Learn HTML step by step.</p>

    <p>HTML defines webpage structure.</p>

    <h2>HTML Elements</h2>

    <p>Elements are the building blocks of HTML.</p>
</body>
</html>
```

### **پاسخ تمرین 3**

```
<!DOCTYPE html>
<html>
<head>
    <title>Nested Elements</title>
</head>
<body>
    <div>
        <h1>My Website</h1>

        <p>Welcome to my website.</p>

        <div>
            <h2>About Me</h2>

            <p>I am learning web development.</p>
        </div>
    </div>
</body>
</html>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html>
<head>
    <title>Empty Elements</title>
</head>
<body>
    <p>First Line</p>

    <p>
        Second Line
        <br>
        Third Line
    </p>

    <hr>

    <p>Another Section</p>
</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <div>
        <h1>My Website</h1>

        <p>Welcome to my website.</p>

        <strong>Important Text</strong>
    </div>

    <br>

</body>
</html>
```

اصلاحات:

- نام تگ‌ها به حروف کوچک تبدیل شدند.
    
- تگ‌های پایانی Heading و Paragraph اضافه شدند.
    
- ترتیب بسته شدن `strong` اصلاح شد.
    
- تگ پایانی غیرضروری `br` حذف شد.
    
- ساختار سند کامل‌تر شد.
    

### **پاسخ تمرین 6**

ساختار:

```
div (Parent)
└── section (Child of div / Parent of its children)
    ├── h1 (Child of section)
    └── p (Child of section)
```

توضیح:

- `div` والد اصلی است.
    
- `section` فرزند `div` و والد `h1` و `p` است.
    
- `h1` و `p` فرزندان `section` هستند.
    

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Complete HTML Document</title>
</head>
<body>
    <h1>Welcome to HTML</h1>

    <p>HTML is a markup language.</p>

    <p>HTML is used to structure web pages.</p>
</body>
</html>
```

### **پاسخ تمرین 8**

عناصر خالی:

```
<br>

<img src="image.jpg" alt="Image">

<hr>

<input type="text">
```

عناصر معمولی:

```
<p>Hello</p>

<div>Content</div>

<strong>Important</strong>
```

### **پاسخ تمرین 9**

```
<div>
    <section>
        <h1>HTML</h1>

        <p>
            Learn
            <strong>HTML</strong>
        </p>
    </section>
</div>
```

در این نسخه ابتدا `strong` و سپس `p`، `section` و `div` بسته می‌شوند.

## **16. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت صفحه معرفی دوره HTML با Nested Elements**

در این پروژه باید یک صفحه معرفی دوره آموزشی HTML بسازید و از مفاهیم این فصل برای سازمان‌دهی عناصر استفاده کنید.

**ساختار پیشنهادی فایل‌ها:**

```
HTML-Course/
│
└── index.html
```

**الزامات پروژه:**

1. ساختار کامل HTML را پیاده‌سازی کنید.
    
2. از یک `h1` برای عنوان اصلی صفحه استفاده کنید.
    
3. حداقل 3 بخش اصلی با `div` ایجاد کنید.
    
4. در هر بخش از `h2` و `p` استفاده کنید.
    
5. حداقل یک ساختار چندسطحی از Nested Elements ایجاد کنید.
    
6. از `hr` برای جدا کردن بخش‌های مرتبط استفاده کنید.
    
7. در یکی از Paragraphها از `br` استفاده کنید.
    
8. تمام عناصر معمولی را با تگ پایانی مناسب ببندید.
    
9. نام تمام تگ‌ها را با حروف کوچک بنویسید.
    
10. کد را از نظر ترتیب باز و بسته شدن عناصر بررسی کنید.
    

## **17. سؤالات ارزیابی و مصاحبه (Review Questions)**

**1. HTML Element چیست؟**

مجموعه‌ای از تگ آغازین، محتوا و تگ پایانی که یک بخش از سند HTML را تشکیل می‌دهد.

**2. تفاوت Tag و Element چیست؟**

Tag بخشی از ساختار عنصر است؛ اما Element شامل ساختار کامل آن، از جمله محتوا و تگ‌های مربوطه است.

**3. یک عنصر معمولی از چه قسمت‌هایی تشکیل می‌شود؟**

Start Tag، Element Content و End Tag.

**4. Start Tag چیست؟**

تگی که شروع یک عنصر HTML را مشخص می‌کند.

**5. End Tag چیست؟**

تگی که پایان یک عنصر HTML را مشخص می‌کند و با `/` شروع می‌شود.

**6. Nested Elements چیست؟**

عناصری که داخل عناصر دیگر قرار می‌گیرند.

**7. Parent Element چیست؟**

عنصری که عناصر دیگری را درون خود قرار می‌دهد.

**8. Child Element چیست؟**

عنصری که داخل عنصر دیگری قرار گرفته است.

**9. Root Element در HTML کدام است؟**

عنصر `html`.

**10. Empty Element چیست؟**

عنصری که محتوای داخلی ندارد و در HTML به تگ پایانی نیاز ندارد.

**11. آیا br یک Empty Element است؟**

بله. عنصر `br` برای ایجاد شکست خط استفاده می‌شود.

**12. آیا img به تگ پایانی نیاز دارد؟**

خیر. `img` یک عنصر خالی است.

**13. چرا نباید تگ پایانی را فراموش کنیم؟**

زیرا ممکن است باعث نتایج غیرمنتظره و مشکلات ساختاری در سند شود.

**14. آیا HTML به حروف بزرگ و کوچک حساس است؟**

خیر. نام تگ‌ها در HTML نسبت به حروف بزرگ و کوچک حساس نیستند.

**15. چرا استفاده از حروف کوچک توصیه می‌شود؟**

به دلیل خوانایی بهتر، یکپارچگی کد و هماهنگی با استانداردهای رایج.

**16. آیا عناصر HTML می‌توانند چندین سطح تو در تو داشته باشند؟**

بله. عناصر می‌توانند در چندین سطح داخل یکدیگر قرار بگیرند، به شرط رعایت قواعد ساختاری HTML.

**17. آیا تمام عناصر HTML تگ پایانی دارند؟**

خیر. عناصر خالی مانند `br` و `img` تگ پایانی ندارند.

**18. تفاوت Empty Element و Normal Element چیست؟**

Normal Element معمولاً دارای محتوای داخلی و تگ پایانی است؛ اما Empty Element محتوای داخلی ندارد و تگ پایانی نیز ندارد.

## **منابع و نکات تکمیلی**

مبنای این فصل، محتوای صفحه HTML Elements از W3Schools است. موضوعات اصلی آن شامل ساختار Element، عناصر تو در تو، تگ پایانی، عناصر خالی و حساس نبودن HTML به حروف بزرگ و کوچک است.

W3Schools

**پایان فصل 6 - HTML Elements**