# **فصل 38 - HTML Block and Inline Elements**

## **عناصر بلوکی و درون‌خطی در HTML**

## **1. مقدمه**

عناصر HTML از نظر نحوه قرارگیری و نمایش در صفحه، به 2 گروه اصلی تقسیم می‌شوند:

1. **Block-level Elements (عناصر بلوکی):** معمولاً از خط جدید شروع می‌شوند و در حالت پیش‌فرض تمام عرض قابل‌دسترس والد خود را اشغال می‌کنند.
    
2. **Inline Elements (عناصر درون‌خطی):** در همان خط محتوای اطراف قرار می‌گیرند و معمولاً فقط به اندازه محتوای خود فضا اشغال می‌کنند.
    

شناخت این 2 گروه برای طراحی ساختار صفحات وب، چیدمان عناصر و استفاده صحیح از CSS ضروری است.

برای مثال، عنصر `<p>` یک عنصر بلوکی است؛ اما `<span>` یک عنصر درون‌خطی محسوب می‌شود.

```
<p>This is a paragraph.</p>
<p>This is another paragraph.</p>

<span>Hello</span>
<span>World</span>
```

در خروجی مرورگر:

- هر عنصر `<p>` در یک خط جداگانه قرار می‌گیرد.
    
- عناصر `<span>` در صورت وجود فضای کافی، کنار یکدیگر نمایش داده می‌شوند.
    

## **2. Block-level Elements چیست؟**

**Block-level Element (عنصر بلوکی)** عنصری است که در حالت پیش‌فرض:

- از خط جدید شروع می‌شود.
    
- تمام عرض قابل‌دسترس در والد خود را اشغال می‌کند.
    
- معمولاً قبل و بعد از آن فضای عمودی وجود دارد؛ این فاصله ممکن است از Margin پیش‌فرض مرورگر یا CSS اعمال‌شده ایجاد شود.
    
- می‌تواند در ساختاردهی بخش‌های مختلف صفحه استفاده شود.
    

### **مثال ساده**

```
<h1>Welcome</h1>

<p>This is the first paragraph.</p>

<p>This is the second paragraph.</p>

<div>This is a division.</div>
```

در این مثال، هر عنصر بلوکی در خط جدید قرار می‌گیرد.

### **عناصر بلوکی پرکاربرد**

|عنصر|کاربرد|
|---|---|
|`<div>`|ایجاد یک بخش یا Container عمومی|
|`<p>`|تعریف پاراگراف|
|`<h1>` تا `<h6>`|تعریف Headingها|
|`<header>`|بخش سربرگ|
|`<footer>`|بخش پایانی|
|`<main>`|محتوای اصلی صفحه|
|`<section>`|گروه‌بندی محتوای مرتبط|
|`<article>`|محتوای مستقل|
|`<nav>`|بخش Navigation|
|`<aside>`|محتوای جانبی|
|`<ul>`|فهرست نامرتب|
|`<ol>`|فهرست مرتب|
|`<li>`|آیتم فهرست|
|`<table>`|جدول|
|`<form>`|فرم|
|`<blockquote>`|نقل‌قول بلوکی|
|`<pre>`|متن از پیش قالب‌بندی‌شده|
|`<hr>`|ایجاد جداسازی موضوعی|
|`<figure>`|محتوای مستقل مانند تصویر یا نمودار|

نکته: این دسته‌بندی درباره رفتار پیش‌فرض نمایش عناصر است. با CSS می‌توان نحوه نمایش بسیاری از آن‌ها را تغییر داد.

## **3. Inline Elements چیست؟**

**Inline Element (عنصر درون‌خطی)** عنصری است که در حالت پیش‌فرض:

- از خط جدید شروع نمی‌شود.
    
- در امتداد محتوای اطراف خود قرار می‌گیرد.
    
- فقط به اندازه محتوای خود فضا اشغال می‌کند.
    
- برای مشخص‌کردن بخش‌هایی از متن یا قرار دادن محتوای کوچک در جریان متن کاربرد دارد.
    

### **مثال ساده**

```
<p>
    My name is
    <strong>Alex</strong>
    and I am learning
    <span>HTML</span>.
</p>
```

در این مثال:

- `<p>` یک عنصر بلوکی است.
    
- `<strong>` یک عنصر درون‌خطی است.
    
- `<span>` نیز یک عنصر درون‌خطی است.
    

بنابراین متن در یک پاراگراف قرار می‌گیرد و عناصر `<strong>` و `<span>` باعث ایجاد خط جدید نمی‌شوند.

### **عناصر درون‌خطی پرکاربرد**

|عنصر|کاربرد|
|---|---|
|`<a>`|ایجاد لینک|
|`<span>`|Container عمومی درون‌خطی|
|`<strong>`|مشخص‌کردن اهمیت معنایی متن|
|`<em>`|تأکید معنایی روی متن|
|`<b>`|برجسته‌کردن ظاهری متن|
|`<i>`|نمایش متن با حالت متفاوت|
|`<small>`|نمایش متن کوچک‌تر|
|`<mark>`|برجسته‌کردن متن|
|`<sub>`|نمایش زیرنویس|
|`<sup>`|نمایش بالانویس|
|`<code>`|نمایش قطعه کد|
|`<abbr>`|مشخص‌کردن مخفف|
|`<br>`|ایجاد شکست خط|
|`<img>`|نمایش تصویر|
|`<input>`|دریافت ورودی|
|`<label>`|برچسب ورودی|
|`<button>`|دکمه|
|`<select>`|فهرست انتخاب|
|`<textarea>`|ورودی متنی چندخطی|
|`<time>`|مشخص‌کردن تاریخ یا زمان|
|`<q>`|نقل‌قول کوتاه|

نکته: بعضی عناصر مانند `<img>` و `<input>` در دسته عناصر درون‌خطی سنتی قرار می‌گیرند، اما رفتار آن‌ها دقیقاً مشابه یک قطعه متن ساده نیست.

## **4. تفاوت Block و Inline**

مهم‌ترین تفاوت این دو گروه، نحوه قرارگیری آن‌ها در جریان عادی صفحه (Normal Flow) است.

|ویژگی|Block|Inline|
|---|---|---|
|شروع از خط جدید|بله|خیر|
|اشغال عرض والد|معمولاً تمام عرض|متناسب با محتوا|
|قرارگیری کنار عناصر مشابه|معمولاً خیر|معمولاً بله|
|کاربرد رایج|ساختاردهی بخش‌ها|قالب‌بندی بخش‌هایی از محتوا|
|مثال|`<div>`, `<p>`|`<span>`, `<a>`|

### **مثال مقایسه‌ای**

```
<h2>Block Elements</h2>

<div>First Block</div>
<div>Second Block</div>
<div>Third Block</div>

<h2>Inline Elements</h2>

<span>First Inline</span>
<span>Second Inline</span>
<span>Third Inline</span>
```

در قسمت اول، هر `<div>` در یک خط جداگانه قرار می‌گیرد.

در قسمت دوم، عناصر `<span>` کنار یکدیگر قرار می‌گیرند.

### **نکته مهم درباره عرض**

فرض کنیم یک Container دارای عرض `600px` باشد:

```
<div style="width: 600px; background-color: lightgray;">
    <div style="background-color: lightblue;">
        Block Element
    </div>
</div>
```

عنصر داخلی در حالت پیش‌فرض تمام عرض قابل‌دسترس Container را اشغال می‌کند.

اما در مثال زیر:

```
<div style="width: 600px; background-color: lightgray;">
    <span style="background-color: lightblue;">
        Inline Element
    </span>
</div>
```

عنصر `<span>` فقط به اندازه محتوای خود فضا می‌گیرد.

## **5. عنصر** `<div>`

عنصر `<div>` یک Container عمومی و بلوکی (Generic Block Container) است.

از آن برای گروه‌بندی عناصر HTML و ساخت بخش‌های مختلف صفحه استفاده می‌شود.

این عنصر به‌تنهایی معنای معنایی خاصی به محتوا اضافه نمی‌کند؛ بلکه بیشتر برای گروه‌بندی و اعمال CSS یا JavaScript کاربرد دارد.

### **Syntax**

```
<div>
    Content
</div>
```

### **مثال ساده**

```
<div>
    <h2>About Us</h2>
    <p>We are a web development team.</p>
</div>
```

در این مثال، Heading و Paragraph درون یک Container قرار گرفته‌اند.

### **استفاده از CSS**

می‌توان با CSS ظاهر کل بخش را تغییر داد:

```
<div style="
    background-color: lightblue;
    color: darkblue;
    padding: 20px;
">
    <h2>About Us</h2>
    <p>Welcome to our website.</p>
</div>
```

ویژگی‌های استفاده‌شده:

- `background-color`: تعیین رنگ پس‌زمینه.
    
- `color`: تعیین رنگ متن.
    
- `padding`: ایجاد فاصله داخلی.
    

### **استفاده از Class**

برای جلوگیری از تکرار CSS، بهتر است از Class استفاده کنیم:

```
<style>
    .card {
        background-color: #f0f0f0;
        padding: 20px;
        margin-bottom: 15px;
        border-radius: 8px;
    }
</style>

<div class="card">
    <h2>HTML</h2>
    <p>Learn HTML fundamentals.</p>
</div>

<div class="card">
    <h2>CSS</h2>
    <p>Learn how to style web pages.</p>
</div>
```

در این مثال، هر دو Container از یک استایل مشترک استفاده می‌کنند.

## **6. عنصر** `<span>`

عنصر `<span>` یک Container عمومی و درون‌خطی (Generic Inline Container) است.

از آن برای مشخص‌کردن بخش خاصی از متن یا محتوای یک عنصر استفاده می‌شود.

این عنصر نیز مانند `<div>` به‌تنهایی معنای معنایی خاصی ندارد.

### **Syntax**

```
<span>
    Content
</span>
```

### **مثال ساده**

```
<p>
    My favorite color is
    <span style="color: blue;">blue</span>.
</p>
```

در این مثال فقط کلمه `blue` رنگی شده است.

### **استفاده از CSS Class**

```
<style>
    .highlight {
        color: red;
        font-weight: bold;
    }
</style>

<p>
    HTML is a
    <span class="highlight">markup language</span>.
</p>
```

در این مثال فقط عبارت موردنظر استایل دریافت می‌کند.

### **چند Span در یک Paragraph**

```
<p>
    My name is
    <span style="color: red;">Alex</span>
    and I am
    <span style="color: blue;">20 years old</span>.
</p>
```

هر دو `<span>` در جریان همان پاراگراف قرار می‌گیرند.

## **7. تفاوت** `<div>` **و** `<span>`

این دو عنصر هر دو Container عمومی هستند، اما رفتار پیش‌فرض متفاوتی دارند.

|ویژگی|`<div>`|`<span>`|
|---|---|---|
|نوع پیش‌فرض|Block|Inline|
|شروع از خط جدید|بله|خیر|
|کاربرد|گروه‌بندی بخش‌های بزرگ‌تر|مشخص‌کردن بخش‌های کوچک محتوا|
|استفاده در Paragraph|به‌عنوان فرزند مستقیم مجاز نیست|مجاز است|
|معنای معنایی مستقل|ندارد|ندارد|

### **مثال مقایسه‌ای**

```
<div style="background-color: lightblue;">
    This is a div.
</div>

<div style="background-color: lightgreen;">
    This is another div.
</div>

<p>
    This is a paragraph with
    <span style="color: red;">red text</span>
    inside it.
</p>
```

در این مثال:

- هر `<div>` یک بخش جداگانه ایجاد می‌کند.
    
- `<span>` فقط بخشی از متن داخل پاراگراف را مشخص می‌کند.
    

**قاعده کاربردی:**

- برای گروه‌بندی بخش‌های صفحه از `<div>` استفاده کن.
    
- برای مشخص‌کردن بخش کوچکی از متن از `<span>` استفاده کن.
    

## **8. محدودیت قرارگیری Block و Inline داخل یکدیگر**

در HTML باید به ساختار معنایی و قوانین Nesting توجه کرد.

طبق مدل محتوایی HTML:

- عناصر Inline مانند `<span>` نباید به‌عنوان والد عناصر بلوکی عمومی مانند `<div>` استفاده شوند.
    
- عنصر `<p>` فقط محتوای Phrasing را می‌پذیرد؛ بنابراین قرار دادن `<div>` به‌عنوان فرزند مستقیم آن صحیح نیست.
    

### **مثال نادرست**

```
<span>
    <div>
        Hello World
    </div>
</span>
```

این ساختار از نظر مدل محتوایی HTML معتبر نیست.

### **مثال صحیح**

```
<div>
    <span>Hello World</span>
</div>
```

در این مثال، عنصر `<span>` داخل `<div>` قرار گرفته است.

### **مثال نادرست دیگر**

```
<p>
    This is a paragraph.
    <div>This is a block.</div>
</p>
```

عنصر `<div>` نباید داخل `<p>` قرار بگیرد.

### **مثال صحیح**

```
<div>
    <p>This is a paragraph.</p>
    <div>This is another block.</div>
</div>
```

نکته: مرورگرها ممکن است هنگام برخورد با HTML نامعتبر، ساختار DOM را به‌صورت خودکار اصلاح کنند. این رفتار به معنی صحیح‌بودن کد اولیه نیست.

## **9. تغییر رفتار Block و Inline با CSS**

نوع نمایش پیش‌فرض عناصر را می‌توان با ویژگی `display` در CSS تغییر داد.

ویژگی `display` تعیین می‌کند یک عنصر چگونه در Layout صفحه نمایش داده شود.

### **9.1. مقدار** `display: block`

با این مقدار، عنصر به‌صورت بلوکی نمایش داده می‌شود.

```
<span style="display: block; background-color: lightblue;">
    First Span
</span>

<span style="display: block; background-color: lightgreen;">
    Second Span
</span>
```

با وجود اینکه `<span>` به‌صورت پیش‌فرض Inline است، اکنون هرکدام در یک خط جداگانه قرار می‌گیرند.

### **9.2. مقدار** `display: inline`

با این مقدار، عنصر به‌صورت درون‌خطی نمایش داده می‌شود.

```
<div style="display: inline; background-color: lightblue;">
    First Div
</div>

<div style="display: inline; background-color: lightgreen;">
    Second Div
</div>
```

با وجود اینکه `<div>` به‌صورت پیش‌فرض Block است، اکنون در جریان خطی قرار می‌گیرد.

### **9.3. مقدار** `display: inline-block`

این مقدار ترکیبی از ویژگی‌های Inline و Block را فراهم می‌کند.

ویژگی‌های اصلی:

- عنصر در کنار عناصر دیگر قرار می‌گیرد.
    
- می‌توان `width` و `height` برای آن تعیین کرد.
    
- Padding و Margin در تمام جهات قابل‌کنترل هستند.
    

```
<style>
    .box {
        display: inline-block;
        width: 150px;
        height: 100px;
        background-color: lightblue;
        margin: 10px;
        padding: 15px;
    }
</style>

<div class="box">Box 1</div>
<div class="box">Box 2</div>
<div class="box">Box 3</div>
```

این روش برای ساخت کارت‌های ساده یا آیتم‌هایی که باید کنار هم قرار بگیرند کاربرد دارد.

### **مقایسه سه مقدار اصلی**

|ویژگی|block|inline|inline-block|
|---|---|---|---|
|شروع خط جدید|بله|خیر|خیر|
|قرارگیری کنار عناصر|معمولاً خیر|بله|بله|
|تعیین Width و Height|بله|در حالت عادی خیر|بله|
|کنترل Padding|بله|محدودیت‌هایی دارد|بله|
|کنترل Margin|بله|محدودیت‌هایی دارد|بله|

نکته: این جدول رفتار معمول این سه مقدار را توضیح می‌دهد. جزئیات دقیق Layout به نوع عنصر و قواعد CSS نیز وابسته است.

## **10. تفاوت نوع عنصر با مقدار CSS**

یکی از نکات مهم این فصل، تفاوت میان نوع معنایی HTML و نحوه نمایش CSS است.

برای مثال:

```
<div style="display: inline;">
    Hello
</div>
```

عنصر همچنان یک `<div>` است؛ فقط نحوه نمایش آن تغییر کرده است.

به همین ترتیب:

```
<span style="display: block;">
    Hello
</span>
```

عنصر همچنان `<span>` است، اما به‌صورت Block نمایش داده می‌شود.

بنابراین:

- HTML ساختار و معنای محتوا را مشخص می‌کند.
    
- CSS نحوه نمایش و چیدمان محتوا را کنترل می‌کند.
    
- تغییر `display` باعث تغییر معنای معنایی عنصر نمی‌شود.
    

## **11. تفاوت Display و Semantic HTML**

نباید فقط بر اساس ظاهر یک عنصر، آن را انتخاب کنیم.

برای مثال، اگر می‌خواهیم بخش اصلی صفحه را مشخص کنیم، استفاده از `<main>` بهتر از یک `<div>` عمومی است.

```
<main>
    <h1>Welcome to My Website</h1>

    <section>
        <h2>About</h2>
        <p>Information about the website.</p>
    </section>
</main>
```

در مقابل، برای گروه‌بندی عمومی محتوایی که عنصر معنایی مناسب‌تری ندارد، می‌توان از `<div>` استفاده کرد.

### **مثال انتخاب صحیح عناصر**

|هدف|عنصر پیشنهادی|
|---|---|
|محتوای اصلی صفحه|`<main>`|
|بخش مستقل محتوا|`<article>`|
|بخش موضوعی|`<section>`|
|Navigation|`<nav>`|
|سربرگ|`<header>`|
|پابرگ|`<footer>`|
|گروه‌بندی عمومی|`<div>`|
|مشخص‌کردن بخشی از متن|`<span>`|

نکته: عناصر معنایی (Semantic Elements) معمولاً رفتار پیش‌فرض Block دارند، اما دلیل انتخاب آن‌ها معنای ساختاری‌شان است، نه صرفاً نحوه نمایش.

## **12. نکات تکمیلی و پیشرفته**

### **12.1. مفهوم Normal Flow**

**Normal Flow (جریان عادی صفحه)** نحوه قرارگیری پیش‌فرض عناصر در صفحه است؛ یعنی زمانی که از روش‌های خاص چیدمان مانند Flexbox، Grid یا Positioning استفاده نکرده‌ایم.

در جریان عادی:

- عناصر Block معمولاً زیر یکدیگر قرار می‌گیرند.
    
- عناصر Inline در امتداد متن قرار می‌گیرند.
    
- اگر فضای افقی کافی نباشد، محتوای Inline به خط بعد منتقل می‌شود.
    

مثال:

```
<p>
    This is a
    <strong>normal flow</strong>
    example with
    <span>inline elements</span>.
</p>

<div>First block</div>
<div>Second block</div>
```

### **12.2. تفاوت Inline و Inline-level**

اصطلاح Inline در CSS مفهوم گسترده‌تری دارد. برخی عناصر Inline مانند تصویر، به دلیل ماهیت خود رفتار متفاوتی از متن ساده دارند.

برای مثال:

```
<p>
    Text before
    <img src="photo.jpg" alt="Sample photo" width="100">
    Text after
</p>
```

تصویر در جریان متن قرار می‌گیرد، اما مانند یک حرف ساده نیست و می‌توان برای آن ابعاد مشخص کرد.

### **12.3. ویژگی Width و Height در عناصر Inline**

در حالت معمول، `width` و `height` روی عناصر Inline غیرجایگزین (Non-replaced Inline Elements) مانند `<span>` اعمال نمی‌شوند.

مثال:

```
<span style="
    display: inline;
    width: 200px;
    height: 100px;
    background-color: lightblue;
">
    Inline Element
</span>
```

در این حالت، تعیین `width` و `height` رفتار موردانتظار را ایجاد نمی‌کند.

برای کنترل ابعاد، می‌توان از `inline-block` استفاده کرد:

```
<span style="
    display: inline-block;
    width: 200px;
    height: 100px;
    background-color: lightblue;
">
    Inline Block
</span>
```

نکته: عناصر جایگزین (Replaced Elements) مانند `<img>` و `<input>` استثناهایی دارند و می‌توان ابعاد آن‌ها را حتی در حالت Inline تنظیم کرد.

### **12.4. تفاوت HTML Elements و CSS Display**

هر عنصر HTML یک مدل محتوایی و معنای مشخص دارد، اما مقدار `display` فقط مدل نمایش آن را تعیین می‌کند.

برای مثال:

```
<nav style="display: flex;">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>
```

عنصر `<nav>` همچنان یک بخش Navigation است؛ مقدار `display: flex` فقط نحوه چیدمان فرزندان آن را تغییر داده است.

### **12.5. عناصر قدیمی در فهرست Inline**

در برخی فهرست‌های آموزشی قدیمی ممکن است عناصری مانند موارد زیر مشاهده شوند:

- `<acronym>`
    
- `<big>`
    
- `<tt>`
    

این عناصر در HTML Living Standard منسوخ (Obsolete) شده‌اند و نباید در پروژه‌های جدید استفاده شوند.

جایگزین‌های مناسب:

- برای مخفف‌ها از `<abbr>` استفاده کن.
    
- برای تغییر اندازه متن از CSS استفاده کن.
    
- برای نمایش متن با فونت Monospace از CSS یا `<code>` در موارد مناسب استفاده کن.
    

### **12.6. آیا Block و Inline همیشه ثابت هستند؟**

خیر. نوع نمایش پیش‌فرض عناصر را می‌توان با CSS تغییر داد.

حتی می‌توان عناصر را با مقادیر دیگری مانند موارد زیر نمایش داد:

```
.container {
    display: flex;
}

.grid-container {
    display: grid;
}

.hidden-element {
    display: none;
}
```

این مقادیر مدل‌های نمایش متفاوتی ایجاد می‌کنند و در فصل‌های مربوط به CSS به‌صورت کامل بررسی خواهند شد.

## **13. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: تصور اینکه هر عنصر HTML همیشه Block یا Inline باقی می‌ماند**

نوع نمایش پیش‌فرض قابل‌تغییر است.

```
<div style="display: inline;">Hello</div>
```

### **اشتباه 2: استفاده از** `<div>` **داخل** `<p>`

```
<p>
    Text
    <div>Content</div>
</p>
```

این ساختار معتبر نیست؛ زیرا `<p>` محتوای Phrasing می‌پذیرد.

### **اشتباه 3: استفاده از** `<span>` **برای ساخت بخش‌های اصلی صفحه**

`<span>` برای مشخص‌کردن بخش‌هایی از محتوا مناسب است، نه ساختاردهی بخش‌های بزرگ صفحه.

### **اشتباه 4: استفاده از** `<div>` **برای تمام عناصر**

برای بخش‌هایی مانند Navigation، Header و Main بهتر است از عناصر معنایی مناسب استفاده شود.

### **اشتباه 5: انتظار داشتن Width و Height روی تمام عناصر Inline**

در عناصر Inline معمولی مانند `<span>`، این ویژگی‌ها رفتار موردانتظار را ندارند.

### **اشتباه 6: تصور اینکه تمام عناصر Block دارای Margin پیش‌فرض یکسان هستند**

مرورگر ممکن است برای برخی عناصر مانند Heading و Paragraph، Margin پیش‌فرض متفاوتی تعریف کند. همه عناصر Block الزاماً فاصله یکسانی ندارند.

### **اشتباه 7: اشتباه‌گرفتن** `<div>` **و** `<span>`

هر دو Container عمومی هستند، اما رفتار پیش‌فرض و کاربرد رایج آن‌ها متفاوت است.

## **14. نکات کلیدی (Key Notes)**

- عناصر HTML از نظر نمایش پیش‌فرض به دو گروه Block و Inline تقسیم می‌شوند.
    
- عناصر Block معمولاً از خط جدید شروع می‌شوند و تمام عرض قابل‌دسترس را اشغال می‌کنند.
    
- عناصر Inline معمولاً در همان خط محتوای اطراف قرار می‌گیرند.
    
- `<div>` یک Container عمومی از نوع Block است.
    
- `<span>` یک Container عمومی از نوع Inline است.
    
- برای گروه‌بندی بخش‌های صفحه از `<div>` استفاده می‌شود.
    
- برای مشخص‌کردن بخشی از متن از `<span>` استفاده می‌شود.
    
- ویژگی CSS به نام `display` می‌تواند نحوه نمایش عناصر را تغییر دهد.
    
- مقادیر `block`، `inline` و `inline-block` از مقادیر مهم `display` هستند.
    
- تغییر `display` معنای معنایی HTML را تغییر نمی‌دهد.
    
- برای ساختاردهی صفحه، عناصر Semantic را به `<div>` عمومی ترجیح بده.
    
- قرار دادن عنصر Block مانند `<div>` داخل `<p>` ساختار معتبری ایجاد نمی‌کند.
    

## **15. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Block-level Element|عنصر بلوکی|
|Inline Element|عنصر درون‌خطی|
|Block Container|محفظه بلوکی|
|Inline Container|محفظه درون‌خطی|
|Display|نحوه نمایش عنصر|
|Normal Flow|جریان عادی صفحه|
|Nesting|تو در تو قرار دادن عناصر|
|Parent Element|عنصر والد|
|Child Element|عنصر فرزند|
|Container|محفظه یا ظرف|
|Semantic HTML|HTML معنایی|
|Generic Element|عنصر عمومی|
|Inline-block|نمایش ترکیبی درون‌خطی و بلوکی|
|Replaced Element|عنصر جایگزین|
|Non-replaced Element|عنصر غیرجایگزین|
|Layout|چیدمان|
|Content Model|مدل محتوایی|
|Obsolete Element|عنصر منسوخ|

## **16. تمرین‌ها (Exercises)**

### **تمرین 1**

دو عنصر `<p>` ایجاد کن و داخل هرکدام یک متن قرار بده. بررسی کن که آیا در یک خط نمایش داده می‌شوند یا در خطوط جداگانه.

### **تمرین 2**

سه عنصر `<span>` ایجاد کن و متن‌های `HTML`، `CSS` و `JavaScript` را داخل آن‌ها قرار بده.

### **تمرین 3**

یک `<div>` بساز که شامل یک Heading و دو Paragraph باشد.

### **تمرین 4**

با استفاده از `<span>` فقط کلمه `important` را در یک Paragraph به رنگ قرمز نمایش بده.

### **تمرین 5**

یک عنصر `<span>` بساز و با CSS مقدار `display: block` را به آن اختصاص بده.

### **تمرین 6**

دو عنصر `<div>` ایجاد کن و با استفاده از `display: inline` آن‌ها را در یک خط قرار بده.

### **تمرین 7**

سه عنصر با Class یکسان بساز و با استفاده از `display: inline-block` آن‌ها را به شکل سه Box نمایش بده. برای هرکدام Width و Height مشخص کن.

### **تمرین 8**

یک ساختار HTML ایجاد کن که شامل عناصر زیر باشد:

- `<header>`
    
- `<main>`
    
- `<section>`
    
- `<footer>`
    

برای هر بخش یک Heading یا Paragraph مناسب قرار بده.

### **تمرین 9**

کد زیر را بررسی کن و ساختار آن را اصلاح کن:

```
<p>
    Welcome
    <div>HTML Tutorial</div>
</p>
```

### **تمرین 10**

یک Paragraph ایجاد کن که شامل موارد زیر باشد:

- متن معمولی
    
- یک لینک با `<a>`
    
- یک عبارت مهم با `<strong>`
    
- یک کلمه رنگی با `<span>`
    

### **تمرین 11**

یک `<div>` با Background Color و Padding بساز. سپس داخل آن یک `<span>` قرار بده و فقط متن Span را رنگی کن.

### **تمرین 12**

یک ساختار کارت ساده با `<div>` ایجاد کن که شامل تصویر، Heading، توضیحات و یک لینک باشد. برای کارت از CSS استفاده کن.

## **17. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<p>First Paragraph</p>
<p>Second Paragraph</p>
```

هر Paragraph به‌صورت Block نمایش داده می‌شود.

### **پاسخ تمرین 2**

```
<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>
```

هر سه عنصر در صورت وجود فضای کافی در یک خط قرار می‌گیرند.

### **پاسخ تمرین 3**

```
<div>
    <h2>About HTML</h2>

    <p>HTML defines the structure of web pages.</p>

    <p>It uses elements and tags.</p>
</div>
```

### **پاسخ تمرین 4**

```
<p>
    This is an
    <span style="color: red;">important</span>
    message.
</p>
```

### **پاسخ تمرین 5**

```
<style>
    .block-span {
        display: block;
        background-color: lightblue;
    }
</style>

<span class="block-span">First Element</span>
<span class="block-span">Second Element</span>
```

هر Span به‌صورت Block نمایش داده می‌شود.

### **پاسخ تمرین 6**

```
<style>
    .inline-div {
        display: inline;
        background-color: lightblue;
    }
</style>

<div class="inline-div">First Div</div>
<div class="inline-div">Second Div</div>
```

### **پاسخ تمرین 7**

```
<style>
    .box {
        display: inline-block;
        width: 150px;
        height: 100px;
        background-color: lightblue;
        margin: 10px;
        padding: 10px;
    }
</style>

<div class="box">Box 1</div>
<div class="box">Box 2</div>
<div class="box">Box 3</div>
```

### **پاسخ تمرین 8**

```
<header>
    <h1>My Website</h1>
</header>

<main>
    <section>
        <h2>About</h2>
        <p>This is the about section.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

### **پاسخ تمرین 9**

نسخه اصلاح‌شده:

```
<div>
    <p>Welcome</p>
    <div>HTML Tutorial</div>
</div>
```

عنصر `<div>` از `<p>` خارج شده است.

### **پاسخ تمرین 10**

```
<p>
    Learn
    <a href="https://example.com">HTML</a>
    and understand
    <strong>important concepts</strong>
    such as
    <span style="color: blue;">elements</span>.
</p>
```

### **پاسخ تمرین 11**

```
<style>
    .container {
        background-color: lightgray;
        padding: 20px;
    }

    .highlight {
        color: red;
        font-weight: bold;
    }
</style>

<div class="container">
    <p>
        This is a
        <span class="highlight">highlighted</span>
        word.
    </p>
</div>
```

### **پاسخ تمرین 12**

```
<style>
    .card {
        width: 300px;
        padding: 15px;
        background-color: #f2f2f2;
        border-radius: 10px;
    }

    .card img {
        width: 100%;
        height: auto;
    }

    .card a {
        color: blue;
    }
</style>

<div class="card">
    <img src="image.jpg" alt="HTML tutorial">

    <h2>HTML Tutorial</h2>

    <p>Learn the basics of HTML.</p>

    <a href="https://example.com">Read More</a>
</div>
```

## **18. مینی پروژه (Mini Project)**

### **طراحی بخش معرفی دوره‌های آموزشی**

یک صفحه HTML طراحی کن که شامل چند کارت آموزشی باشد.

**الزامات پروژه:**

1. یک بخش اصلی با `<main>` ایجاد کن.
    
2. یک Heading برای معرفی دوره‌ها قرار بده.
    
3. حداقل 3 کارت آموزشی با `<div>` بساز.
    
4. هر کارت شامل عنوان، توضیحات و لینک باشد.
    
5. برای مشخص‌کردن کلمات مهم داخل توضیحات از `<span>` استفاده کن.
    
6. برای کارت‌ها یک Class مشترک تعریف کن.
    
7. برای کارت‌ها Background، Padding، Margin و Border Radius در نظر بگیر.
    
8. کارت‌ها را با `display: inline-block` در کنار هم قرار بده.
    
9. ساختار HTML را از نظر Nesting بررسی کن.
    
10. از عناصر معنایی در بخش‌های مناسب استفاده کن.
    

**هدف پروژه:** درک کاربرد عملی Block، Inline، `<div>`، `<span>` و ویژگی CSS به نام `display`.

## **19. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عناصر Block در HTML چه ویژگی‌هایی دارند؟
    
2. عناصر Inline چه تفاوتی با عناصر Block دارند؟
    
3. چرا `<p>` یک عنصر Block محسوب می‌شود؟
    
4. چرا `<span>` یک عنصر Inline است؟
    
5. کاربرد اصلی `<div>` چیست؟
    
6. کاربرد اصلی `<span>` چیست؟
    
7. تفاوت `<div>` و `<span>` را توضیح بده.
    
8. آیا می‌توان رفتار پیش‌فرض یک عنصر Block را به Inline تغییر داد؟
    
9. ویژگی CSS به نام `display` چه کاربردی دارد؟
    
10. تفاوت `display: block` و `display: inline` چیست؟
    
11. مقدار `display: inline-block` چه ویژگی‌هایی دارد؟
    
12. آیا می‌توان برای یک عنصر Inline معمولی Width و Height تعیین کرد؟
    
13. چرا نباید `<div>` را مستقیماً داخل `<p>` قرار داد؟
    
14. آیا قرار دادن `<span>` داخل `<div>` مجاز است؟
    
15. آیا تمام عناصر HTML از نظر معنایی فقط Block یا Inline هستند؟
    
16. تفاوت رفتار `<img>` با یک عنصر Inline متنی چیست؟
    
17. منظور از Normal Flow چیست؟
    
18. چرا استفاده از Semantic HTML اهمیت دارد؟
    
19. تفاوت ظاهر عنصر با معنای معنایی آن چیست؟
    
20. آیا تغییر `display` باعث تغییر نوع معنایی عنصر می‌شود؟
    
21. چرا استفاده بیش‌ازحد از `<div>` توصیه نمی‌شود؟
    
22. چه زمانی باید از `<span>` استفاده کنیم؟
    
23. چه تفاوتی بین Replaced Element و Non-replaced Element وجود دارد؟
    
24. آیا عناصر Inline می‌توانند در صورت کمبود فضای افقی به خط بعد منتقل شوند؟
    
25. چرا شناخت Block و Inline برای یادگیری CSS اهمیت دارد؟
    

## **20. جمع‌بندی (Summary)**

در این فصل با نحوه نمایش پیش‌فرض عناصر HTML آشنا شدیم.

مهم‌ترین مفاهیم:

- **Block Elements:** عناصری که معمولاً از خط جدید شروع می‌شوند و تمام عرض قابل‌دسترس را اشغال می‌کنند.
    
- **Inline Elements:** عناصری که در جریان متن قرار می‌گیرند و معمولاً فقط به اندازه محتوای خود فضا می‌گیرند.
    
- `<div>`**:** یک Container عمومی و بلوکی برای گروه‌بندی عناصر.
    
- `<span>`**:** یک Container عمومی و درون‌خطی برای مشخص‌کردن بخش‌هایی از محتوا.
    
- `display`**:** ویژگی CSS برای کنترل نحوه نمایش عناصر.
    
- `inline-block`**:** حالتی که امکان قرارگیری در یک خط را همراه با کنترل ابعاد فراهم می‌کند.
    

به خاطر داشته باش که HTML برای تعریف ساختار و معنای محتوا استفاده می‌شود و CSS نحوه نمایش و چیدمان آن را کنترل می‌کند.

---