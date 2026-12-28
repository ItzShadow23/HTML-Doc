# **فصل 53 - HTML Computer Code Elements**

## **1. مقدمه**

در صفحات وب گاهی لازم است کدهای برنامه‌نویسی، دستورات صفحه‌کلید، خروجی نرم‌افزارها یا متغیرهای ریاضی را نمایش دهیم.

برای مثال:

- نمایش یک قطعه کد JavaScript در یک مقاله آموزشی.
    
- نمایش کلیدهای ترکیبی مانند `Ctrl + S`.
    
- نمایش پیام خطای یک برنامه.
    
- نمایش متغیرهای یک فرمول ریاضی.
    
- نمایش کدهای چندخطی با حفظ فاصله‌ها و تورفتگی‌ها (Indentation).
    

HTML برای این کار مجموعه‌ای از عناصر معنایی (Semantic Elements) ارائه می‌دهد.

در این فصل با 5 عنصر اصلی آشنا می‌شویم:

|Element|کاربرد|
|---|---|
|`<code>`|نمایش کد برنامه‌نویسی|
|`<kbd>`|نمایش ورودی صفحه‌کلید|
|`<samp>`|نمایش خروجی یک برنامه|
|`<var>`|نمایش متغیر برنامه‌نویسی یا ریاضی|
|`<pre>`|نمایش متن از پیش قالب‌بندی‌شده|

این عناصر به مرورگر کمک می‌کنند مفهوم محتوای داخل صفحه را بهتر تشخیص دهد.

## **2. عنصر code**

عنصر `<code>` برای مشخص‌کردن بخشی از متن به‌عنوان کد کامپیوتری (Computer Code) استفاده می‌شود.

مرورگر معمولاً محتوای این عنصر را با فونت تک‌عرض (Monospace Font) نمایش می‌دهد.

فونت Monospace فونتی است که عرض تمام کاراکترهای آن یکسان است؛ به همین دلیل برای نمایش کد مناسب است.

### **2.1. Syntax**

```
<code>
    Computer Code
</code>
```

### **2.2. مثال ساده**

```
<p>
    The JavaScript function is:
    <code>console.log("Hello World");</code>
</p>
```

در این مثال، دستور JavaScript با استفاده از `<code>` مشخص شده است.

### **2.3. نمایش کد HTML**

```
<p>
    Use the <code>&lt;h1&gt;</code> element for main headings.
</p>
```

در این مثال از Entityهای HTML استفاده کرده‌ایم تا مرورگر عبارت `<h1>` را به‌عنوان متن نمایش دهد، نه اینکه آن را به‌عنوان یک تگ واقعی تفسیر کند.

### **2.4. نکته مهم درباره code**

عنصر `<code>` به‌صورت پیش‌فرض:

- متن را با فونت Monospace نمایش می‌دهد.
    
- فاصله‌های اضافی را حفظ نمی‌کند.
    
- شکست خطوط (Line Breaks) را مانند متن عادی مدیریت می‌کند.
    
- برای نمایش یک قطعه کد کوتاه داخل پاراگراف مناسب است.
    

مثال:

```
<code>
x = 5;
y = 6;
z = x + y;
</code>
```

مرورگر ممکن است این کد را به‌صورت یک متن پیوسته نمایش دهد، زیرا `<code>` به‌تنهایی فاصله‌ها و شکست خطوط را حفظ نمی‌کند.

## **3. عنصر pre**

عنصر `<pre>` مخفف Preformatted Text است و برای نمایش متنی استفاده می‌شود که فاصله‌ها، خطوط خالی و شکست خطوط آن باید حفظ شوند.

به‌طور معمول مرورگر:

- فاصله‌های متوالی را حفظ می‌کند.
    
- Tabها و تورفتگی‌ها را حفظ می‌کند.
    
- شکست خطوط را حفظ می‌کند.
    
- محتوا را با فونت Monospace نمایش می‌دهد.
    

### **3.1. Syntax**

```
<pre>
    Preformatted Text
</pre>
```

### **3.2. مثال ساده**

```
<pre>
Name: Ali
Age: 25
Country: Iran
</pre>
```

در این مثال، هر خط در خروجی نیز در خط جداگانه نمایش داده می‌شود.

### **3.3. تفاوت code و pre**

این دو عنصر کاربرد متفاوتی دارند:

|ویژگی|`<code>`|`<pre>`|
|---|---|---|
|کاربرد|مشخص‌کردن کد|حفظ قالب‌بندی متن|
|فونت پیش‌فرض|Monospace|Monospace|
|حفظ فاصله‌ها|خیر|بله|
|حفظ شکست خطوط|خیر|بله|
|استفاده داخل پاراگراف|مناسب|معمولاً نامناسب|
|نمایش کد چندخطی|به‌تنهایی مناسب نیست|مناسب|

### **3.4. ترکیب pre و code**

برای نمایش کدهای چندخطی، معمولاً این دو عنصر را با هم استفاده می‌کنیم.

```
<pre><code>
function greet() {
    console.log("Hello World");
}

greet();
</code></pre>
```

در این ساختار:

- `<pre>` فاصله‌ها و شکست خطوط را حفظ می‌کند.
    
- `<code>` مشخص می‌کند که محتوای داخل آن کد برنامه‌نویسی است.
    

این ترکیب یکی از روش‌های استاندارد و معنایی برای نمایش قطعه کد در صفحات آموزشی است.

### **3.5. نمایش کد HTML داخل pre و code**

برای نمایش کد HTML باید کاراکترهای خاص را به Entity تبدیل کنیم.

```
<pre><code>
&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;Welcome to HTML&lt;/p&gt;
</code></pre>
```

خروجی به‌صورت متن کد نمایش داده می‌شود و مرورگر عناصر `h1` و `p` را به‌عنوان تگ واقعی اجرا نمی‌کند.

### **3.6. استفاده از CSS برای pre**

می‌توان ظاهر بلوک کد را با CSS تغییر داد.

```
<pre><code>
const name = "Ali";
console.log(name);
</code></pre>
```

```
pre {
    background-color: #222;
    color: white;
    padding: 20px;
    border-radius: 8px;
    overflow-x: auto;
}

code {
    font-family: Consolas, monospace;
}
```

در این مثال:

- `background-color` رنگ پس‌زمینه بلوک کد را مشخص می‌کند.
    
- `color` رنگ متن را تعیین می‌کند.
    
- `padding` فضای داخلی ایجاد می‌کند.
    
- `border-radius` گوشه‌ها را گرد می‌کند.
    
- `overflow-x: auto` در صورت طولانی‌بودن کد امکان اسکرول افقی را فراهم می‌کند.
    

نکته: اگر می‌خواهیم فقط بلوک‌های کد استایل بگیرند، بهتر است به‌جای انتخاب تمام عناصر `pre` و `code` از کلاس اختصاصی استفاده کنیم.

```
<pre class="code-block"><code>
console.log("Hello");
</code></pre>
```

```
.code-block {
    background-color: #222;
    color: white;
    padding: 20px;
    overflow-x: auto;
}
```

## **4. عنصر kbd**

عنصر `<kbd>` مخفف Keyboard Input است و برای نمایش ورودی صفحه‌کلید استفاده می‌شود.

هر زمان بخواهیم به کاربر بگوییم از چه کلید یا ترکیب کلیدهایی استفاده کند، می‌توانیم از این عنصر استفاده کنیم.

### **4.1. Syntax**

```
<kbd>Keyboard Input</kbd>
```

### **4.2. مثال ساده**

```
<p>
    Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save the document.
</p>
```

در این مثال، کلیدهای `Ctrl` و `S` به‌عنوان ورودی صفحه‌کلید مشخص شده‌اند.

### **4.3. نمایش ترکیب کلیدها**

```
<p>
    Press <kbd>Ctrl + C</kbd> to copy.
</p>

<p>
    Press <kbd>Ctrl + V</kbd> to paste.
</p>

<p>
    Press <kbd>Alt + Tab</kbd> to switch windows.
</p>
```

### **4.4. استایل‌دهی kbd**

مرورگر معمولاً محتوای `<kbd>` را با فونت Monospace نمایش می‌دهد؛ اما می‌توانیم ظاهر آن را شبیه کلید واقعی صفحه‌کلید طراحی کنیم.

```
<p>
    Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.
</p>
```

```
kbd {
    background-color: #eee;
    border: 1px solid #ccc;
    border-radius: 4px;
    padding: 3px 7px;
    font-family: monospace;
    box-shadow: 0 2px 0 #bbb;
}
```

این استایل باعث می‌شود کلیدها ظاهری شبیه دکمه‌های صفحه‌کلید داشته باشند.

### **4.5. کاربردهای kbd**

- آموزش میانبرهای صفحه‌کلید.
    
- نمایش کلیدهای موردنیاز برای اجرای یک عملیات.
    
- آموزش استفاده از نرم‌افزارها.
    
- مستندسازی دستورات و تعاملات کاربر با کامپیوتر.
    

نکته: از `<kbd>` برای نمایش هر نوع متن تأکیدی استفاده نمی‌کنیم؛ کاربرد معنایی آن مشخصاً ورودی صفحه‌کلید است.

## **5. عنصر samp**

عنصر `<samp>` مخفف Sample Output است و برای نمایش خروجی نمونه یک برنامه کامپیوتری استفاده می‌شود.

برای مثال:

- پیام موفقیت یک برنامه.
    
- پیام خطا.
    
- نتیجه اجرای یک دستور.
    
- خروجی یک نرم‌افزار یا سیستم.
    

مرورگر معمولاً محتوای `<samp>` را با فونت Monospace نمایش می‌دهد.

### **5.1. Syntax**

```
<samp>
    Program Output
</samp>
```

### **5.2. مثال ساده**

```
<p>Message from my computer:</p>

<p>
    <samp>File not found.</samp>
</p>
```

در این مثال، عبارت `File not found.` به‌عنوان خروجی برنامه مشخص شده است.

### **5.3. نمایش خروجی چندخطی**

```
<p>Program Output:</p>

<pre><samp>
Starting application...
Loading data...
Process completed successfully.
</samp></pre>
```

در این مثال:

- `<samp>` محتوا را به‌عنوان خروجی برنامه مشخص می‌کند.
    
- `<pre>` شکست خطوط و فاصله‌ها را حفظ می‌کند.
    

### **5.4. استایل‌دهی samp**

```
<p>
    <samp class="output">
        Operation completed successfully.
    </samp>
</p>
```

```
.output {
    display: inline-block;
    background-color: #eee;
    color: #333;
    padding: 8px 12px;
    border-radius: 5px;
}
```

### **5.5. تفاوت samp و code**

این دو عنصر ممکن است از نظر ظاهری مشابه باشند، اما مفهوم متفاوتی دارند.

|عنصر|مفهوم|
|---|---|
|`<code>`|کدی که برای کامپیوتر نوشته شده است|
|`<samp>`|خروجی تولیدشده توسط کامپیوتر|

مثال:

```
<p>
    Code:
    <code>console.log("Hello");</code>
</p>

<p>
    Output:
    <samp>Hello</samp>
</p>
```

## **6. عنصر var**

عنصر `<var>` مخفف Variable است و برای مشخص‌کردن متغیر در برنامه‌نویسی یا عبارت‌های ریاضی استفاده می‌شود.

مرورگر معمولاً محتوای این عنصر را به‌صورت ایتالیک (Italic) نمایش می‌دهد.

### **6.1. Syntax**

```
<var>Variable Name</var>
```

### **6.2. مثال برنامه‌نویسی**

```
<p>
    The variable <var>username</var> stores the user's name.
</p>
```

در این مثال `username` به‌عنوان یک متغیر مشخص شده است.

### **6.3. مثال ریاضی**

```
<p>
    The area of a rectangle is:
    <var>length</var> × <var>width</var>
</p>
```

در این مثال، `length` و `width` متغیرهای فرمول ریاضی هستند.

### **6.4. مثال فرمول مساحت مثلث**

```
<p>
    Area =
    1/2 × <var>b</var> × <var>h</var>
</p>

<p>
    Where <var>b</var> is the base and
    <var>h</var> is the height.
</p>
```

### **6.5. استایل‌دهی var**

```
var {
    color: blue;
    font-weight: bold;
}
```

نکته: عنصر `<var>` صرفاً یک عنصر معنایی برای معرفی متغیر است و خودش متغیری ایجاد نمی‌کند یا محاسبات ریاضی انجام نمی‌دهد.

## **7. مقایسه کامل عناصر Computer Code**

در این بخش تفاوت 5 عنصر اصلی این فصل را بررسی می‌کنیم.

|عنصر|مفهوم|کاربرد|
|---|---|---|
|`<code>`|کد کامپیوتری|نمایش دستورات برنامه‌نویسی|
|`<kbd>`|ورودی صفحه‌کلید|نمایش کلیدها و میانبرها|
|`<samp>`|خروجی برنامه|نمایش نتیجه اجرای برنامه|
|`<var>`|متغیر|نمایش متغیرهای برنامه‌نویسی یا ریاضی|
|`<pre>`|متن قالب‌بندی‌شده|حفظ فاصله‌ها و شکست خطوط|

### **7.1. مثال ترکیبی**

فرض کنید در یک مقاله آموزشی می‌خواهیم نحوه اجرای یک برنامه را توضیح دهیم.

```
<h2>Running a JavaScript Program</h2>

<p>First, press <kbd>F12</kbd> to open Developer Tools.</p>

<p>Then enter the following code:</p>

<pre><code>
const name = "Ali";
console.log("Hello " + name);
</code></pre>

<p>The program produces this output:</p>

<pre><samp>
Hello Ali
</samp></pre>

<p>
    The variable <var>name</var> stores the user's name.
</p>
```

در این مثال:

- `<kbd>` کلید صفحه‌کلید را مشخص می‌کند.
    
- `<pre>` قالب‌بندی کد و خروجی را حفظ می‌کند.
    
- `<code>` قطعه کد را مشخص می‌کند.
    
- `<samp>` خروجی برنامه را مشخص می‌کند.
    
- `<var>` متغیر برنامه را مشخص می‌کند.
    

## **8. نکات تکمیلی و پیشرفته**

### **8.1. تفاوت عنصر معنایی و ظاهر بصری**

یکی از نکات مهم HTML این است که نباید عناصر را صرفاً بر اساس ظاهر آن‌ها انتخاب کنیم.

برای مثال ممکن است بخواهیم یک متن را ایتالیک نمایش دهیم. اما این به معنی آن نیست که باید از `<var>` استفاده کنیم.

عنصر `<var>` زمانی مناسب است که متن واقعاً یک متغیر باشد.

به همین ترتیب:

- برای نمایش کد از `<code>` استفاده کنید.
    
- برای نمایش ورودی صفحه‌کلید از `<kbd>` استفاده کنید.
    
- برای نمایش خروجی برنامه از `<samp>` استفاده کنید.
    
- برای نمایش متغیر از `<var>` استفاده کنید.
    
- برای حفظ قالب‌بندی متن از `<pre>` استفاده کنید.
    

### **8.2. تفاوت pre با white-space در CSS**

عنصر `<pre>` به‌صورت پیش‌فرض رفتار خاصی برای حفظ فاصله‌ها و شکست خطوط دارد.

اما با CSS نیز می‌توان رفتار مشابهی ایجاد کرد.

ویژگی `white-space` نحوه مدیریت فاصله‌ها و شکست خطوط را کنترل می‌کند.

مقادیر مهم:

|مقدار|رفتار|
|---|---|
|`normal`|فاصله‌های متوالی ادغام می‌شوند و خطوط متناسب با عرض می‌شکنند|
|`nowrap`|متن به خط بعد منتقل نمی‌شود|
|`pre`|فاصله‌ها و شکست خطوط حفظ می‌شوند|
|`pre-wrap`|فاصله‌ها حفظ می‌شوند و متن می‌تواند به خط بعد منتقل شود|
|`pre-line`|شکست خطوط حفظ می‌شود، اما فاصله‌های متوالی ادغام می‌شوند|
|`break-spaces`|فاصله‌ها حفظ می‌شوند و امکان شکستن خطوط در موقعیت‌های بیشتری وجود دارد|

مثال:

```
<p class="preserve">
    Hello       World
    Welcome to HTML
</p>
```

```
.preserve {
    white-space: pre-wrap;
}
```

در این مثال فاصله‌های اضافی حفظ می‌شوند و متن در صورت نیاز می‌تواند به خط بعد منتقل شود.

### **8.3. نمایش کدهای طولانی**

اگر یک خط کد از عرض صفحه بزرگ‌تر باشد، ممکن است باعث اسکرول افقی شود.

برای مدیریت این وضعیت:

```
<pre class="code-block"><code>
const veryLongVariableName = "This is a very long line of code that may exceed the width of the screen";
</code></pre>
```

```
.code-block {
    max-width: 100%;
    overflow-x: auto;
    white-space: pre;
}
```

در این حالت:

- عرض بلوک از فضای والد بیشتر نمی‌شود.
    
- فاصله‌ها و شکست خطوط حفظ می‌شوند.
    
- اگر خطی بیش از عرض بلوک باشد، اسکرول افقی ایجاد می‌شود.
    

### **8.4. نمایش کد HTML بدون اجرای آن**

اگر بخواهیم کد HTML را در صفحه نمایش دهیم، باید کاراکترهای خاص را به Entity تبدیل کنیم.

|کاراکتر|HTML Entity|
|---|---|
|`<`|`&lt;`|
|`>`|`&gt;`|
|`&`|`&amp;`|
|`"`|`&quot;`|
|`'`|`&apos;`|

مثال:

```
<pre><code>
&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;This is a paragraph.&lt;/p&gt;
</code></pre>
```

اگر از Entityها استفاده نکنیم، مرورگر ممکن است کد را به‌عنوان HTML واقعی تفسیر کند.

نکته امنیتی: هنگام نمایش کد یا محتوای دریافت‌شده از کاربر، نباید ورودی غیرقابل‌اعتماد را بدون Escape کردن به‌عنوان HTML اجرا کنیم؛ این موضوع می‌تواند باعث آسیب‌پذیری XSS شود.

### **8.5. استفاده از syntax highlighting**

در HTML به‌صورت پیش‌فرض قابلیت رنگ‌آمیزی دستورات برنامه‌نویسی (Syntax Highlighting) وجود ندارد.

برای مثال، HTML به‌تنهایی تفاوت بین موارد زیر را تشخیص نمی‌دهد:

- Keyword
    
- String
    
- Function
    
- Variable
    
- Comment
    

برای این کار معمولاً از کتابخانه‌های JavaScript مانند Prism.js یا Highlight.js استفاده می‌شود.

نمونه ساختار:

```
<pre><code class="language-javascript">
const message = "Hello World";

function greet() {
    console.log(message);
}
</code></pre>
```

کلاس `language-javascript` می‌تواند توسط کتابخانه Syntax Highlighting برای تشخیص زبان کد استفاده شود.

نکته: این کلاس به‌تنهایی رنگ‌آمیزی انجام نمی‌دهد؛ باید کتابخانه یا CSS مناسب نیز وجود داشته باشد.

### **8.6. دسترس‌پذیری (Accessibility)**

هنگام نمایش کدها و دستورات باید به کاربران ابزارهای کمکی نیز توجه کنیم.

نکات مهم:

- برای کلیدهای صفحه‌کلید از `<kbd>` استفاده کنید تا مفهوم آن‌ها مشخص باشد.
    
- برای خروجی برنامه از `<samp>` استفاده کنید.
    
- برای کدها از `<code>` استفاده کنید.
    
- رنگ متن و پس‌زمینه باید کنتراست مناسبی داشته باشند.
    
- برای بلوک‌های کد طولانی امکان اسکرول افقی فراهم کنید.
    
- ترتیب و ساختار متن باید برای کاربران Screen Reader قابل‌درک باشد.
    
- صرفاً با رنگ، بخش‌های مختلف کد را از هم متمایز نکنید.
    

## **9. اشتباهات رایج (Common Mistakes)**

### **9.1. استفاده از code برای متن چندخطی بدون pre**

```
<code>
const x = 10;
const y = 20;
</code>
```

عنصر `code` به‌تنهایی شکست خطوط و فاصله‌ها را حفظ نمی‌کند.

روش مناسب:

```
<pre><code>
const x = 10;
const y = 20;
</code></pre>
```

### **9.2. استفاده از pre به‌جای code**

اگر فقط بخواهیم یک دستور کوتاه داخل پاراگراف نمایش دهیم، استفاده از `<pre>` مناسب نیست.

روش مناسب:

```
<p>
    Use <code>console.log()</code> to print a message.
</p>
```

### **9.3. استفاده از kbd برای خروجی برنامه**

```
<p><kbd>Access Denied</kbd></p>
```

این مثال از نظر معنایی اشتباه است؛ زیرا `Access Denied` خروجی برنامه است، نه ورودی صفحه‌کلید.

روش صحیح:

```
<p><samp>Access Denied</samp></p>
```

### **9.4. استفاده از samp برای کد برنامه**

```
<samp>console.log("Hello");</samp>
```

این عنصر برای خروجی برنامه است، نه دستورات نوشته‌شده توسط برنامه‌نویس.

روش صحیح:

```
<code>console.log("Hello");</code>
```

### **9.5. استفاده از var برای متن معمولی**

```
<p><var>Welcome to my website</var></p>
```

اگر عبارت موردنظر متغیر نیست، استفاده از `var` معنای اشتباهی به محتوا می‌دهد.

### **9.6. نمایش مستقیم تگ‌های HTML**

```
<pre><code>
<h1>Hello</h1>
</code></pre>
```

در این حالت مرورگر ممکن است تگ `h1` را به‌عنوان HTML واقعی تفسیر کند.

روش صحیح:

```
<pre><code>
&lt;h1&gt;Hello&lt;/h1&gt;
</code></pre>
```

### **9.7. فراموش کردن مدیریت کدهای طولانی**

اگر بلوک کد عرض صفحه را بشکند، تجربه کاربری در موبایل نامناسب می‌شود.

روش بهتر:

```
pre {
    max-width: 100%;
    overflow-x: auto;
}
```

### **9.8. استفاده از تگ‌ها فقط برای تغییر ظاهر**

انتخاب تگ HTML باید بر اساس مفهوم محتوا باشد، نه صرفاً شکل ظاهری آن.

برای تغییر ظاهر از CSS استفاده کنید.

## **10. نکات کلیدی (Key Notes)**

- `<code>` برای نمایش کدهای برنامه‌نویسی استفاده می‌شود.
    
- `<kbd>` برای نمایش ورودی صفحه‌کلید و میانبرها کاربرد دارد.
    
- `<samp>` برای نمایش خروجی نمونه برنامه استفاده می‌شود.
    
- `<var>` برای مشخص‌کردن متغیرهای برنامه‌نویسی و ریاضی کاربرد دارد.
    
- `<pre>` فاصله‌ها، خطوط خالی و شکست خطوط را حفظ می‌کند.
    
- برای نمایش کدهای چندخطی بهتر است `<pre>` و `<code>` را ترکیب کنیم.
    
- برای نمایش خروجی چندخطی می‌توان از `<pre>` و `<samp>` استفاده کرد.
    
- عناصر Computer Code معمولاً با فونت Monospace نمایش داده می‌شوند.
    
- برای نمایش کد HTML باید کاراکترهای `<` و `>` را به Entity تبدیل کنیم.
    
- CSS می‌تواند ظاهر عناصر کد را تغییر دهد، اما معنای HTML آن‌ها را تغییر نمی‌دهد.
    
- HTML به‌صورت پیش‌فرض Syntax Highlighting ارائه نمی‌کند.
    
- برای کدهای طولانی باید اسکرول افقی و نمایش واکنش‌گرا را در نظر بگیریم.
    
- عناصر معنایی را بر اساس مفهوم محتوا انتخاب کنید، نه صرفاً ظاهر آن‌ها.
    

## **11. اصطلاحات مهم (Glossary)**

|اصطلاح|توضیح|
|---|---|
|Computer Code|کد کامپیوتری|
|Keyboard Input|ورودی صفحه‌کلید|
|Program Output|خروجی برنامه|
|Variable|متغیر|
|Preformatted Text|متن از پیش قالب‌بندی‌شده|
|Monospace Font|فونتی با عرض یکسان کاراکترها|
|Whitespace|فاصله‌های خالی در متن|
|Line Break|شکست خط|
|Indentation|تورفتگی کد|
|Syntax Highlighting|رنگ‌آمیزی بخش‌های مختلف کد|
|HTML Entity|نمایش متنی کاراکترهای خاص HTML|
|Semantic Element|عنصر دارای معنای مشخص|
|XSS|نوعی آسیب‌پذیری امنیتی در صفحات وب|
|Accessibility|دسترس‌پذیری|
|Screen Reader|نرم‌افزار خواندن محتوای صفحه|
|`white-space`|ویژگی CSS برای کنترل فاصله‌ها و شکست خطوط|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1: نمایش کد ساده**

یک پاراگراف ایجاد کنید که داخل آن یک دستور JavaScript با استفاده از `<code>` نمایش داده شود.

الزامات:

- از `console.log()` استفاده کنید.
    
- کد داخل پاراگراف باشد.
    

### **تمرین 2: نمایش کد چندخطی**

یک قطعه کد JavaScript با 4 خط ایجاد کنید.

الزامات:

- از `<pre>` استفاده کنید.
    
- از `<code>` استفاده کنید.
    
- فاصله‌ها و شکست خطوط حفظ شوند.
    

### **تمرین 3: نمایش میانبرهای صفحه‌کلید**

یک بخش آموزشی درباره میانبرهای صفحه‌کلید بسازید.

الزامات:

- میانبرهای `Ctrl + C`، `Ctrl + V` و `Ctrl + S` نمایش داده شوند.
    
- از `<kbd>` استفاده کنید.
    

### **تمرین 4: نمایش خروجی برنامه**

یک پیام خطا را در صفحه نمایش دهید.

الزامات:

- پیام `File not found.` باشد.
    
- از `<samp>` استفاده کنید.
    

### **تمرین 5: نمایش خروجی چندخطی**

خروجی یک برنامه را با 3 خط نمایش دهید.

الزامات:

- از `<pre>` و `<samp>` استفاده کنید.
    
- شکست خطوط حفظ شود.
    

### **تمرین 6: نمایش متغیرهای برنامه‌نویسی**

یک پاراگراف درباره متغیرهای زیر بنویسید:

- `username`
    
- `password`
    
- `email`
    

الزامات:

- هر متغیر با `<var>` مشخص شود.

### **تمرین 7: نمایش فرمول ریاضی**

فرمول مساحت مستطیل را نمایش دهید.

الزامات:

- از متغیرهای `length` و `width` استفاده کنید.
    
- متغیرها با `<var>` مشخص شوند.
    

### **تمرین 8: نمایش کد HTML**

قطعه کد زیر را در صفحه نمایش دهید:

```
<h1>Hello World</h1>
<p>Welcome to HTML</p>
```

الزامات:

- از `<pre>` و `<code>` استفاده کنید.
    
- کد نباید به‌عنوان HTML واقعی اجرا شود.
    

### **تمرین 9: استایل‌دهی به بلوک کد**

یک بلوک کد ایجاد کنید.

الزامات:

- پس‌زمینه تیره باشد.
    
- متن روشن باشد.
    
- گوشه‌ها گرد باشند.
    
- فاصله داخلی داشته باشد.
    

### **تمرین 10: استایل‌دهی به میانبرها**

برای تمام عناصر `<kbd>` استایل تعریف کنید.

الزامات:

- پس‌زمینه خاکستری روشن.
    
- Border مناسب.
    
- Padding مناسب.
    
- ظاهر شبیه کلید صفحه‌کلید.
    

### **تمرین 11: ساخت مستندات برنامه‌نویسی**

یک صفحه آموزشی درباره اجرای یک برنامه JavaScript ایجاد کنید.

الزامات:

- یک عنوان داشته باشد.
    
- یک میانبر صفحه‌کلید با `<kbd>` نمایش داده شود.
    
- یک قطعه کد با `<pre>` و `<code>` نمایش داده شود.
    
- خروجی برنامه با `<samp>` نمایش داده شود.
    
- حداقل یک متغیر با `<var>` مشخص شود.
    

### **تمرین 12: مقایسه code و samp**

یک صفحه ایجاد کنید که در آن کد و خروجی یک برنامه در دو بخش جداگانه نمایش داده شوند.

الزامات:

- کد با `<code>` مشخص شود.
    
- خروجی با `<samp>` مشخص شود.
    
- برای هر بخش عنوان مناسب داشته باشید.
    

### **تمرین 13: مدیریت کد طولانی**

یک قطعه کد طولانی ایجاد کنید.

الزامات:

- کد در یک بلوک `<pre><code>` باشد.
    
- عرض بلوک از Container بیشتر نشود.
    
- در صورت نیاز اسکرول افقی ایجاد شود.
    

### **تمرین 14: ترکیب تمام عناصر**

یک صفحه آموزشی درباره یک برنامه ساده بسازید.

الزامات:

- یک بخش برای توضیح کد داشته باشید.
    
- یک بخش برای نمایش میانبر صفحه‌کلید داشته باشید.
    
- یک بخش برای نمایش خروجی داشته باشید.
    
- متغیرهای برنامه را مشخص کنید.
    
- از هر 5 عنصر این فصل حداقل یک بار استفاده کنید.
    

### **تمرین 15: Mini Documentation**

یک مستند آموزشی کوچک برای یک ابزار فرضی ایجاد کنید.

الزامات:

- عنوان و توضیحات ابزار.
    
- دستور اجرای برنامه.
    
- کلیدهای موردنیاز برای اجرای عملیات.
    
- نمونه کد.
    
- خروجی نمونه.
    
- معرفی متغیرهای استفاده‌شده.
    
- استایل‌دهی با CSS.
    
- پشتیبانی از نمایش موبایل.
    

## **13. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<p>
    Use <code>console.log("Hello World");</code>
    to print a message.
</p>
```

### **پاسخ تمرین 2**

```
<pre><code>
const name = "Ali";
const age = 25;

console.log(name);
console.log(age);
</code></pre>
```

### **پاسخ تمرین 3**

```
<p>Copy: <kbd>Ctrl + C</kbd></p>
<p>Paste: <kbd>Ctrl + V</kbd></p>
<p>Save: <kbd>Ctrl + S</kbd></p>
```

### **پاسخ تمرین 4**

```
<p>
    Error:
    <samp>File not found.</samp>
</p>
```

### **پاسخ تمرین 5**

```
<pre><samp>
Starting program...
Loading data...
Program completed.
</samp></pre>
```

### **پاسخ تمرین 6**

```
<p>
    The <var>username</var> variable stores the user's name.
</p>

<p>
    The <var>password</var> variable stores the user's password.
</p>

<p>
    The <var>email</var> variable stores the user's email address.
</p>
```

### **پاسخ تمرین 7**

```
<p>
    Area =
    <var>length</var> × <var>width</var>
</p>
```

### **پاسخ تمرین 8**

```
<pre><code>
&lt;h1&gt;Hello World&lt;/h1&gt;
&lt;p&gt;Welcome to HTML&lt;/p&gt;
</code></pre>
```

### **پاسخ تمرین 9**

```
<pre class="code-block"><code>
console.log("Hello World");
</code></pre>
```

```
.code-block {
    background-color: #222;
    color: white;
    padding: 20px;
    border-radius: 8px;
}
```

### **پاسخ تمرین 10**

```
kbd {
    background-color: #eee;
    border: 1px solid #ccc;
    border-radius: 4px;
    padding: 4px 8px;
    font-family: monospace;
    box-shadow: 0 2px 0 #bbb;
}
```

### **پاسخ تمرین 11**

```
<h1>JavaScript Tutorial</h1>

<p>
    First, press <kbd>F12</kbd> to open Developer Tools.
</p>

<h2>Code</h2>

<pre><code>
const name = "Ali";

function greet() {
    console.log("Hello " + name);
}

greet();
</code></pre>

<h2>Output</h2>

<pre><samp>
Hello Ali
</samp></pre>

<p>
    The <var>name</var> variable stores the user's name.
</p>
```

### **پاسخ تمرین 12**

```
<section>
    <h2>Program Code</h2>

    <pre><code>
const x = 10;
const y = 20;

console.log(x + y);
    </code></pre>
</section>

<section>
    <h2>Program Output</h2>

    <samp>30</samp>
</section>
```

### **پاسخ تمرین 13**

```
<pre class="code-block"><code>
function calculateTotal(price, quantity) {
    const total = price * quantity;

    if (total > 100) {
        console.log("Large order");
    } else {
        console.log("Small order");
    }

    return total;
}
</code></pre>
```

```
.code-block {
    max-width: 100%;
    overflow-x: auto;
    white-space: pre;
    background-color: #222;
    color: white;
    padding: 20px;
    border-radius: 8px;
}
```

### **پاسخ تمرین 14**

```
<h1>JavaScript Example</h1>

<p>
    Press <kbd>F12</kbd> to open the browser console.
</p>

<h2>Program Code</h2>

<pre><code>
const price = 100;
const quantity = 3;

const total = price * quantity;

console.log(total);
</code></pre>

<h2>Program Output</h2>

<samp>300</samp>

<p>
    The <var>price</var> variable stores the product price.
</p>

<p>
    The <var>quantity</var> variable stores the product quantity.
</p>

<p>
    The <var>total</var> variable stores the final amount.
</p>
```

### **پاسخ تمرین 15**

نمونه‌ای از یک مستند کوچک برای ابزار فرضی:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Calculator Documentation</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
            line-height: 1.7;
            background-color: #f5f5f5;
        }

        .container {
            width: 90%;
            max-width: 900px;
            margin: 30px auto;
            padding: 20px;
            background-color: white;
            border-radius: 10px;
        }

        pre {
            max-width: 100%;
            overflow-x: auto;
            padding: 20px;
            background-color: #222;
            color: white;
            border-radius: 8px;
        }

        code,
        samp {
            font-family: Consolas, monospace;
        }

        kbd {
            padding: 3px 7px;
            background-color: #eee;
            border: 1px solid #ccc;
            border-radius: 4px;
        }

        var {
            color: blue;
            font-weight: bold;
        }

        @media (max-width: 600px) {
            .container {
                width: 95%;
                padding: 12px;
            }
        }
    </style>
</head>
<body>

    <main class="container">

        <h1>Simple Calculator</h1>

        <p>
            This tool calculates the total price
            of products.
        </p>

        <h2>Instructions</h2>

        <p>
            Press <kbd>Enter</kbd> to execute the calculation.
        </p>

        <h2>Program Code</h2>

        <pre><code>
const price = 100;
const quantity = 3;

const total = price * quantity;

console.log(total);
        </code></pre>

        <h2>Output</h2>

        <pre><samp>
300
        </samp></pre>

        <h2>Variables</h2>

        <p>
            <var>price</var> represents the product price.
        </p>

        <p>
            <var>quantity</var> represents the product quantity.
        </p>

        <p>
            <var>total</var> represents the final amount.
        </p>

    </main>

</body>
</html>
```

## **14. سؤالات مرور و مصاحبه (Interview / Review Questions)**

### **سؤالات مفهومی**

1. عناصر Computer Code در HTML چه کاربردی دارند؟
    
2. تفاوت Semantic Element و عنصر معمولی HTML چیست؟
    
3. عنصر `<code>` چه کاربردی دارد؟
    
4. عنصر `<kbd>` برای چه منظوری استفاده می‌شود؟
    
5. عنصر `<samp>` چه مفهومی دارد؟
    
6. عنصر `<var>` چه کاربردی دارد؟
    
7. عنصر `<pre>` چه کاری انجام می‌دهد؟
    
8. فونت Monospace چیست؟
    
9. چرا فونت Monospace برای نمایش کد مناسب است؟
    
10. کدام عنصر برای نمایش کدهای چندخطی مناسب‌تر است؟
    

### **سؤالات مربوط به عناصر**

11. تفاوت `<code>` و `<pre>` چیست؟
    
12. چرا معمولاً `<pre>` و `<code>` را با هم استفاده می‌کنیم؟
    
13. تفاوت `<kbd>` و `<samp>` چیست؟
    
14. تفاوت `<code>` و `<samp>` چیست؟
    
15. آیا `<var>` متغیر برنامه‌نویسی ایجاد می‌کند؟
    
16. آیا `<code>` فاصله‌ها و شکست خطوط را حفظ می‌کند؟
    
17. چرا برای نمایش تگ‌های HTML باید از Entity استفاده کنیم؟
    
18. تفاوت `&lt;` و `<` چیست؟
    
19. چگونه خروجی چندخطی یک برنامه را نمایش می‌دهیم؟
    
20. چگونه می‌توان ظاهر عناصر `<kbd>` را شبیه کلیدهای صفحه‌کلید کرد؟
    

### **سؤالات پیشرفته**

21. ویژگی CSS `white-space` چه کاربردی دارد؟
    
22. تفاوت مقادیر `pre` و `pre-wrap` چیست؟
    
23. Syntax Highlighting چیست؟
    
24. آیا HTML به‌صورت پیش‌فرض Syntax Highlighting دارد؟
    
25. چرا باید برای بلوک‌های کد طولانی از `overflow-x: auto` استفاده کنیم؟
    
26. چگونه می‌توان کدهای HTML را بدون اجرای آن‌ها نمایش داد؟
    
27. چرا استفاده از عناصر معنایی برای دسترس‌پذیری اهمیت دارد؟
    
28. چگونه نمایش ورودی و خروجی یک برنامه را در یک مستند آموزشی از هم جدا می‌کنیم؟
    
29. چه ارتباطی بین Escape کردن HTML و جلوگیری از آسیب‌پذیری XSS وجود دارد؟
    
30. چرا نباید عناصر HTML را صرفاً بر اساس ظاهرشان انتخاب کنیم؟
    

## **15. جمع‌بندی (Summary)**

در این فصل با عناصر HTML برای نمایش کدهای کامپیوتری، ورودی صفحه‌کلید، خروجی برنامه و متغیرها آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:

- `<code>` برای نمایش کدهای برنامه‌نویسی استفاده می‌شود.
    
- `<kbd>` ورودی صفحه‌کلید و میانبرها را مشخص می‌کند.
    
- `<samp>` خروجی یک برنامه کامپیوتری را نمایش می‌دهد.
    
- `<var>` متغیرهای برنامه‌نویسی و ریاضی را مشخص می‌کند.
    
- `<pre>` فاصله‌ها و شکست خطوط را حفظ می‌کند.
    
- ترکیب `<pre>` و `<code>` روش مناسبی برای نمایش کدهای چندخطی است.
    
- ترکیب `<pre>` و `<samp>` برای نمایش خروجی‌های چندخطی کاربرد دارد.
    
- برای نمایش کد HTML باید از HTML Entities استفاده کنیم.
    
- CSS برای استایل‌دهی و مدیریت نمایش بلوک‌های کد کاربرد دارد.
    
- برای Syntax Highlighting می‌توان از کتابخانه‌های JavaScript استفاده کرد.
    

---