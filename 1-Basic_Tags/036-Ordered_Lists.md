# **فصل 36 - HTML Ordered Lists (فهرست‌های مرتب)**

## **1. مقدمه**

در HTML از فهرست‌ها (Lists) برای نمایش مجموعه‌ای از آیتم‌های مرتبط استفاده می‌کنیم.

در فصل قبل با فهرست‌های نامرتب (Unordered Lists) آشنا شدیم. در این فصل نوع دیگری از فهرست‌ها را بررسی می‌کنیم که به آن **فهرست مرتب (Ordered List)** گفته می‌شود.

فهرست مرتب زمانی استفاده می‌شود که ترتیب آیتم‌ها اهمیت داشته باشد؛ برای مثال:

- مراحل نصب یک نرم‌افزار
    
- دستورالعمل انجام یک کار
    
- رتبه‌بندی محصولات
    
- مراحل ثبت‌نام در یک وب‌سایت
    
- ترتیب انجام یک الگوریتم
    
- فهرست مطالب یک آموزش مرحله‌به‌مرحله
    

برای ایجاد فهرست مرتب از دو تگ اصلی استفاده می‌کنیم:

- `<ol>`: برای تعریف فهرست مرتب (Ordered List).
    
- `<li>`: برای تعریف هر آیتم فهرست (List Item).
    

تفاوت اصلی `<ol>` با `<ul>` در نوع نمایش و مفهوم ترتیب آیتم‌ها است.

## **2. ساختار فهرست مرتب**

### **2.1. تگ** `<ol>`

تگ `<ol>` محدوده یک فهرست مرتب را مشخص می‌کند.

مرورگر به‌صورت پیش‌فرض آیتم‌های آن را با اعداد متوالی نمایش می‌دهد.

### **2.2. تگ** `<li>`

تگ `<li>` برای تعریف هر آیتم درون فهرست استفاده می‌شود.

**ساختار کلی:**

```
<ol>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ol>
```

خروجی پیش‌فرض:

```
1. Item 1
2. Item 2
3. Item 3
```

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Ordered List</title>
</head>
<body>

    <h1>How to Make Coffee</h1>

    <ol>
        <li>Boil water</li>
        <li>Add coffee powder</li>
        <li>Pour hot water</li>
        <li>Stir and serve</li>
    </ol>

</body>
</html>
```

در این مثال:

- `<ol>` فهرست مرتب را ایجاد می‌کند.
    
- هر `<li>` یک مرحله از دستورالعمل را مشخص می‌کند.
    
- مرورگر به‌صورت خودکار شماره‌گذاری را انجام می‌دهد.
    

**نکته:** شماره‌ها را نباید به‌صورت دستی داخل متن هر `<li>` بنویسیم؛ زیرا مرورگر مسئول شماره‌گذاری فهرست است.

## **3. تفاوت Ordered List و Unordered List**

هر دو نوع فهرست برای گروه‌بندی آیتم‌های مرتبط استفاده می‌شوند، اما مفهوم آن‌ها متفاوت است.

|ویژگی|`<ol>`|`<ul>`|
|---|---|---|
|نام|Ordered List|Unordered List|
|معنی|فهرست مرتب|فهرست نامرتب|
|نشانگر پیش‌فرض|عدد|دایره توپر|
|ترتیب آیتم‌ها|دارای اهمیت معنایی|معمولاً بدون اهمیت ترتیبی|
|کاربرد|مراحل، رتبه‌بندی، دستورالعمل|دسته‌بندی، امکانات، مهارت‌ها|

### **مثال Ordered List**

```
<ol>
    <li>Open the browser</li>
    <li>Enter the website address</li>
    <li>Press Enter</li>
</ol>
```

### **مثال Unordered List**

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

**نکته مهم:** انتخاب بین `<ol>` و `<ul>` باید بر اساس مفهوم محتوا باشد، نه صرفاً ظاهر نشانگرها.

## **4. ویژگی** `type` **در Ordered List**

یکی از ویژگی‌های مهم تگ `<ol>`، ویژگی `type` است.

این ویژگی نوع شماره‌گذاری یا نشانگر فهرست مرتب را مشخص می‌کند.

مقادیر اصلی آن عبارت‌اند از:

|مقدار|نوع شماره‌گذاری|نمونه|
|---|---|---|
|`1`|اعداد معمولی|1, 2, 3|
|`A`|حروف بزرگ انگلیسی|A, B, C|
|`a`|حروف کوچک انگلیسی|a, b, c|
|`I`|اعداد رومی بزرگ|I, II, III|
|`i`|اعداد رومی کوچک|i, ii, iii|

مقدار پیش‌فرض `type` برابر `1` است.

### **4.1. مقدار** `type="1"`

برای شماره‌گذاری معمولی از اعداد استفاده می‌شود.

```
<ol type="1">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

خروجی:

```
1. HTML
2. CSS
3. JavaScript
```

### **4.2. مقدار** `type="A"`

برای شماره‌گذاری با حروف بزرگ انگلیسی استفاده می‌شود.

```
<ol type="A">
    <li>Frontend</li>
    <li>Backend</li>
    <li>Database</li>
</ol>
```

خروجی:

```
A. Frontend
B. Backend
C. Database
```

### **4.3. مقدار** `type="a"`

برای شماره‌گذاری با حروف کوچک انگلیسی استفاده می‌شود.

```
<ol type="a">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
</ol>
```

خروجی:

```
a. Python
b. JavaScript
c. Java
```

### **4.4. مقدار** `type="I"`

برای شماره‌گذاری با اعداد رومی بزرگ استفاده می‌شود.

```
<ol type="I">
    <li>Introduction</li>
    <li>Installation</li>
    <li>Configuration</li>
</ol>
```

خروجی:

```
I. Introduction
II. Installation
III. Configuration
```

### **4.5. مقدار** `type="i"`

برای شماره‌گذاری با اعداد رومی کوچک استفاده می‌شود.

```
<ol type="i">
    <li>First Step</li>
    <li>Second Step</li>
    <li>Third Step</li>
</ol>
```

خروجی:

```
i. First Step
ii. Second Step
iii. Third Step
```

### **مثال ترکیبی**

می‌توانیم چند فهرست با انواع شماره‌گذاری متفاوت در یک صفحه ایجاد کنیم.

```
<h2>Numbers</h2>
<ol type="1">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<h2>Uppercase Letters</h2>
<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<h2>Lowercase Letters</h2>
<ol type="a">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<h2>Roman Numbers</h2>
<ol type="I">
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

**نکته:** ویژگی `type` در HTML برای انتخاب سبک شماره‌گذاری است. اگر به کنترل ظاهری و طراحی پیشرفته‌تر نیاز داشته باشیم، می‌توانیم از CSS و ویژگی `list-style-type` نیز استفاده کنیم.

## **5. ویژگی** `start` **در Ordered List**

به‌صورت پیش‌فرض، شماره‌گذاری فهرست مرتب از عدد `1` شروع می‌شود.

اما گاهی لازم است فهرست از عدد دیگری آغاز شود.

برای این کار از ویژگی `start` استفاده می‌کنیم.

### **مثال ساده**

```
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

خروجی:

```
5. HTML
6. CSS
7. JavaScript
```

در این مثال، شماره‌گذاری از `5` شروع شده و برای آیتم‌های بعدی به‌صورت خودکار افزایش پیدا می‌کند.

### **مثال با عدد بزرگ‌تر**

```
<ol start="50">
    <li>Chapter One</li>
    <li>Chapter Two</li>
    <li>Chapter Three</li>
</ol>
```

خروجی:

```
50. Chapter One
51. Chapter Two
52. Chapter Three
```

### **استفاده از** `start` **با** `type`

ویژگی `start` می‌تواند همراه با انواع مختلف شماره‌گذاری استفاده شود.

```
<ol type="A" start="3">
    <li>Frontend</li>
    <li>Backend</li>
    <li>Database</li>
</ol>
```

خروجی:

```
C. Frontend
D. Backend
E. Database
```

مثال دیگر:

```
<ol type="I" start="4">
    <li>Introduction</li>
    <li>Installation</li>
    <li>Configuration</li>
</ol>
```

خروجی:

```
IV. Introduction
V. Installation
VI. Configuration
```

**نکته مهم:** مقدار ویژگی `start` همیشه یک عدد صحیح است؛ حتی اگر نوع شماره‌گذاری حروفی یا رومی باشد.

مثلاً:

```
<ol type="a" start="3">
```

شماره‌گذاری از حرف `c` شروع می‌شود.

## **6. ویژگی** `reversed` **در Ordered List**

ویژگی `reversed` باعث می‌شود شماره‌گذاری فهرست به‌صورت معکوس انجام شود.

یعنی به‌جای افزایش شماره‌ها، از عدد بزرگ‌تر به عدد کوچک‌تر حرکت می‌کنیم.

### **مثال ساده**

```
<ol reversed>
    <li>Step One</li>
    <li>Step Two</li>
    <li>Step Three</li>
</ol>
```

خروجی:

```
3. Step One
4. Step Two
5. Step Three
```

در این مثال، چون فهرست دارای 3 آیتم است، شماره‌گذاری از `3` شروع می‌شود.

### **استفاده از** `reversed` **همراه با** `start`

```
<ol reversed start="10">
    <li>Task One</li>
    <li>Task Two</li>
    <li>Task Three</li>
</ol>
```

خروجی:

```
10. Task One
11. Task Two
12. Task Three
```

### **کاربردهای** `reversed`

- نمایش رتبه‌بندی از رتبه پایین‌تر به بالاتر
    
- شمارش معکوس مراحل
    
- نمایش آخرین آیتم‌ها با شماره بزرگ‌تر
    
- فهرست‌های رتبه‌بندی و امتیازدهی
    

**نکته:** `reversed` یک ویژگی Boolean است؛ یعنی برای فعال شدن کافی است آن را روی `<ol>` قرار دهیم و نیازی به مقداردهی مانند `reversed="true"` نداریم.

## **7. ویژگی** `value` **در تگ** `<li>`

علاوه بر ویژگی‌های `type` و `start`، می‌توانیم شماره یک آیتم مشخص را با ویژگی `value` تغییر دهیم.

این ویژگی روی `<li>` قرار می‌گیرد.

### **مثال ساده**

```
<ol>
    <li>HTML</li>
    <li value="5">CSS</li>
    <li>JavaScript</li>
</ol>
```

خروجی:

```
1. HTML
2. CSS
3. JavaScript
```

در این مثال:

- آیتم اول با شماره `1` نمایش داده می‌شود.
    
- آیتم دوم شماره خود را به `5` تغییر می‌دهد.
    
- آیتم بعدی از `6` ادامه پیدا می‌کند.
    

### **مثال با چند تغییر شماره**

```
<ol>
    <li>Introduction</li>
    <li value="10">Installation</li>
    <li>Configuration</li>
    <li value="20">Deployment</li>
    <li>Maintenance</li>
</ol>
```

خروجی:

```
1. Introduction
2. Installation
3. Configuration
4. Deployment
5. Maintenance
```

### **استفاده از** `value` **با شماره‌گذاری حروفی**

```
<ol type="A">
    <li>HTML</li>
    <li value="5">CSS</li>
    <li>JavaScript</li>
</ol>
```

خروجی:

```
A. HTML
E. CSS
F. JavaScript
```

**نکته مهم:** مقدار `value` یک عدد صحیح است؛ مرورگر آن را با توجه به نوع شماره‌گذاری فهرست به عدد، حرف یا عدد رومی تبدیل می‌کند.

## **8. Nested Ordered Lists (فهرست‌های مرتب تو در تو)**

گاهی لازم است یک آیتم از فهرست شامل چند آیتم زیرمجموعه باشد.

برای این کار می‌توانیم یک فهرست جدید را داخل `<li>` مربوط به آیتم والد قرار دهیم.

به این ساختار Nested List گفته می‌شود.

### **8.1. فهرست مرتب داخل فهرست مرتب**

```
<ol>
    <li>Frontend
        <ol>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ol>
    </li>

    <li>Backend
        <ol>
            <li>Python</li>
            <li>PHP</li>
            <li>Node.js</li>
        </ol>
    </li>
</ol>
```

ساختار مفهومی:

```
1. Frontend
    1. HTML
    2. CSS
    3. JavaScript
2. Backend
    1. Python
    2. PHP
    3. Node.js
```

هر فهرست داخلی شماره‌گذاری مستقل خودش را دارد.

### **8.2. فهرست مرتب داخل فهرست نامرتب**

می‌توانیم `<ol>` را داخل `<li>` یک فهرست نامرتب قرار دهیم.

```
<ul>
    <li>Frontend
        <ol>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ol>
    </li>

    <li>Backend
        <ol>
            <li>Python</li>
            <li>PHP</li>
        </ol>
    </li>
</ul>
```

در این مثال:

- دسته‌بندی‌های اصلی با Bullet نمایش داده می‌شوند.
    
- زیرمجموعه‌ها شماره‌گذاری شده‌اند.
    

### **8.3. فهرست نامرتب داخل فهرست مرتب**

```
<ol>
    <li>Programming
        <ul>
            <li>Frontend</li>
            <li>Backend</li>
            <li>Database</li>
        </ul>
    </li>

    <li>Design
        <ul>
            <li>UI Design</li>
            <li>UX Design</li>
        </ul>
    </li>
</ol>
```

### **8.4. فهرست چندسطحی ترکیبی**

```
<ol>
    <li>Website Development
        <ol type="A">
            <li>Frontend
                <ul>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </li>

            <li>Backend
                <ol type="a">
                    <li>Python</li>
                    <li>PHP</li>
                </ol>
            </li>
        </ol>
    </li>

    <li>Deployment</li>
</ol>
```

در این ساختار، از چند نوع فهرست و چند سبک شماره‌گذاری استفاده شده است.

**نکته مهم:** فهرست داخلی باید داخل `<li>` مربوط به آیتم والد قرار بگیرد. همچنین هر `<ol>` شماره‌گذاری مستقل خود را دارد، مگر اینکه با ویژگی‌هایی مانند `start` آن را تغییر دهیم.

## **9. استایل‌دهی Ordered List با CSS**

علاوه بر ویژگی HTML به نام `type`، می‌توانیم با CSS نیز ظاهر شماره‌گذاری فهرست مرتب را کنترل کنیم.

برای این کار از ویژگی `list-style-type` استفاده می‌کنیم.

### **9.1. مقادیر رایج** `list-style-type`

|مقدار CSS|توضیح|نمونه|
|---|---|---|
|`decimal`|اعداد معمولی|1, 2, 3|
|`decimal-leading-zero`|اعداد با صفر ابتدایی|01, 02, 03|
|`lower-alpha`|حروف کوچک|a, b, c|
|`upper-alpha`|حروف بزرگ|A, B, C|
|`lower-roman`|اعداد رومی کوچک|i, ii, iii|
|`upper-roman`|اعداد رومی بزرگ|I, II, III|
|`none`|حذف نشانگر|بدون شماره|

### **9.2. استفاده از** `decimal`

```
<style>
    ol {
        list-style-type: decimal;
    }
</style>

<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

### **9.3. استفاده از** `decimal-leading-zero`

در این حالت، شماره‌های تک‌رقمی با یک صفر ابتدایی نمایش داده می‌شوند.

```
<style>
    ol {
        list-style-type: decimal-leading-zero;
    }
</style>

<ol>
    <li>Introduction</li>
    <li>Installation</li>
    <li>Configuration</li>
</ol>
```

خروجی:

```
1. Introduction
2. Installation
3. Configuration
```

### **9.4. استفاده از** `lower-alpha` **و** `upper-alpha`

```
<style>
    .lower {
        list-style-type: lower-alpha;
    }

    .upper {
        list-style-type: upper-alpha;
    }
</style>

<h3>Lowercase</h3>
<ol class="lower">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>

<h3>Uppercase</h3>
<ol class="upper">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

### **9.5. استفاده از** `lower-roman` **و** `upper-roman`

```
<style>
    .roman-lower {
        list-style-type: lower-roman;
    }

    .roman-upper {
        list-style-type: upper-roman;
    }
</style>

<h3>Lower Roman</h3>
<ol class="roman-lower">
    <li>Introduction</li>
    <li>Methods</li>
    <li>Conclusion</li>
</ol>

<h3>Upper Roman</h3>
<ol class="roman-upper">
    <li>Introduction</li>
    <li>Methods</li>
    <li>Conclusion</li>
</ol>
```

### **9.6. تفاوت** `type` **و** `list-style-type`

هر دو برای تغییر نوع شماره‌گذاری استفاده می‌شوند، اما در دو سطح متفاوت قرار دارند.

|ویژگی|کاربرد|
|---|---|
|`type`|ویژگی HTML برای تعیین نوع نشانگر|
|`list-style-type`|ویژگی CSS برای تعیین نوع نشانگر|

مثال HTML:

```
<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

مثال CSS:

```
<style>
    ol {
        list-style-type: upper-alpha;
    }
</style>

<ol>
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

در پروژه‌های جدید، معمولاً استفاده از CSS برای مدیریت ظاهر فهرست‌ها انعطاف‌پذیری بیشتری دارد.

## **10. ویژگی‌های تکمیلی CSS برای Ordered List**

### **10.1. ویژگی** `list-style-position`

این ویژگی موقعیت نشانگر را نسبت به محتوای آیتم مشخص می‌کند.

دو مقدار اصلی دارد:

- `outside`: نشانگر خارج از محدوده محتوای آیتم قرار می‌گیرد؛ مقدار پیش‌فرض.
    
- `inside`: نشانگر درون محدوده محتوای آیتم قرار می‌گیرد.
    

مثال:

```
<style>
    .outside {
        list-style-position: outside;
    }

    .inside {
        list-style-position: inside;
    }
</style>

<h3>Outside</h3>
<ol class="outside">
    <li>HTML is used to structure web pages.</li>
    <li>CSS is used to style web pages.</li>
</ol>

<h3>Inside</h3>
<ol class="inside">
    <li>HTML is used to structure web pages.</li>
    <li>CSS is used to style web pages.</li>
</ol>
```

تفاوت این دو حالت به‌خصوص زمانی مشخص می‌شود که متن یک آیتم در چند خط نمایش داده شود.

### **10.2. ویژگی** `list-style`

ویژگی `list-style` یک ویژگی کوتاه‌نویسی (Shorthand) است که می‌تواند چند ویژگی مربوط به نشانگر فهرست را تنظیم کند.

```
ol {
    list-style: upper-roman inside;
}
```

این دستور:

- نوع نشانگر را به اعداد رومی بزرگ تغییر می‌دهد.
    
- موقعیت نشانگر را داخل محدوده آیتم قرار می‌دهد.
    

### **10.3. حذف شماره‌گذاری**

با استفاده از `list-style-type: none` می‌توان شماره‌های پیش‌فرض را حذف کرد.

```
<style>
    ol {
        list-style-type: none;
        padding: 0;
    }
</style>

<ol>
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
</ol>
```

این روش در طراحی منوها یا ساختارهایی که ظاهر شماره‌گذاری نمی‌خواهند کاربرد دارد.

### **10.4. استایل‌دهی به آیتم‌ها**

می‌توانیم برای آیتم‌های فهرست نیز CSS تعریف کنیم.

```
<style>
    ol {
        padding-left: 30px;
    }

    li {
        background-color: #f2f2f2;
        margin-bottom: 8px;
        padding: 12px;
        border-radius: 6px;
    }
</style>

<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>
```

در این مثال:

- `padding-left` فاصله فهرست از سمت چپ را تنظیم می‌کند.
    
- `background-color` رنگ پس‌زمینه آیتم را مشخص می‌کند.
    
- `margin-bottom` فاصله بین آیتم‌ها را تعیین می‌کند.
    
- `padding` فضای داخلی هر آیتم را تنظیم می‌کند.
    
- `border-radius` گوشه‌های آیتم را گرد می‌کند.
    

## **11. استفاده از Ordered List در مثال‌های کاربردی**

### **11.1. نمایش مراحل نصب نرم‌افزار**

```
<h2>Installation Guide</h2>

<ol>
    <li>Download the installer.</li>
    <li>Open the downloaded file.</li>
    <li>Accept the license agreement.</li>
    <li>Select the installation directory.</li>
    <li>Click the Install button.</li>
    <li>Launch the application.</li>
</ol>
```

در این مثال، ترتیب مراحل اهمیت دارد؛ بنابراین `<ol>` انتخاب مناسبی است.

### **11.2. نمایش رتبه‌بندی**

```
<h2>Top Programming Languages</h2>

<ol>
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>C#</li>
    <li>PHP</li>
</ol>
```

در این مثال، ترتیب آیتم‌ها نشان‌دهنده رتبه‌بندی است.

### **11.3. نمایش فهرست مطالب**

```
<h2>Table of Contents</h2>

<ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#html">HTML</a></li>
    <li><a href="#css">CSS</a></li>
    <li><a href="#javascript">JavaScript</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ol>

<h2 id="introduction">Introduction</h2>
<p>Introduction content...</p>

<h2 id="html">HTML</h2>
<p>HTML content...</p>

<h2 id="css">CSS</h2>
<p>CSS content...</p>

<h2 id="javascript">JavaScript</h2>
<p>JavaScript content...</p>

<h2 id="conclusion">Conclusion</h2>
<p>Conclusion content...</p>
```

در این مثال، هر آیتم به بخش مشخصی از صفحه لینک شده است.

### **11.4. نمایش مراحل ثبت‌نام**

```
<h2>Registration Process</h2>

<ol type="1">
    <li>Create an account.</li>
    <li>Enter your personal information.</li>
    <li>Verify your email address.</li>
    <li>Complete your profile.</li>
    <li>Start using the platform.</li>
</ol>
```

### **11.5. ترکیب Ordered List با عناصر HTML**

هر آیتم `<li>` می‌تواند شامل عناصر HTML دیگری باشد.

```
<ol>
    <li>
        <h3>HTML</h3>
        <p>Learn the structure of web pages.</p>
        <a href="#html">Read More</a>
    </li>

    <li>
        <h3>CSS</h3>
        <p>Learn how to style web pages.</p>
        <a href="#css">Read More</a>
    </li>

    <li>
        <h3>JavaScript</h3>
        <p>Learn how to add interactivity.</p>
        <a href="#javascript">Read More</a>
    </li>
</ol>
```

## **12. Accessibility و نکات معنایی**

فهرست‌های مرتب فقط برای نمایش شماره‌ها نیستند؛ آن‌ها ساختار معنایی محتوا را نیز مشخص می‌کنند.

### **12.1. انتخاب درست نوع فهرست**

اگر ترتیب آیتم‌ها اهمیت دارد، از `<ol>` استفاده کنید.

اگر آیتم‌ها فقط مجموعه‌ای از موارد مرتبط هستند و ترتیب آن‌ها معنای خاصی ندارد، از `<ul>` استفاده کنید.

### **12.2. استفاده از فهرست‌های معنایی**

بهتر است به‌جای نوشتن شماره‌ها به‌صورت دستی، از قابلیت شماره‌گذاری خودکار مرورگر استفاده کنیم.

روش نامناسب:

```
<p>1. Open the browser</p>
<p>2. Enter the address</p>
<p>3. Press Enter</p>
```

روش مناسب:

```
<ol>
    <li>Open the browser</li>
    <li>Enter the address</li>
    <li>Press Enter</li>
</ol>
```

### **12.3. فهرست مرتب فارسی**

برای نمایش فهرست فارسی می‌توانیم از ویژگی‌های زبان و جهت نوشتار استفاده کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>فهرست مراحل</title>
</head>
<body>

    <h2>مراحل یادگیری HTML</h2>

    <ol>
        <li>آشنایی با ساختار HTML</li>
        <li>یادگیری تگ‌ها و ویژگی‌ها</li>
        <li>ساخت صفحات وب</li>
        <li>تمرین و اجرای پروژه</li>
    </ol>

</body>
</html>
```

**نکته:** جهت راست‌به‌چپ متن لزوماً به معنای تغییر نوع شماره‌گذاری نیست. اگر به شماره‌گذاری فارسی یا شکل ظاهری خاصی نیاز دارید، باید آن را جداگانه با CSS یا روش‌های مناسب دیگر مدیریت کنید.

## **13. Common Mistakes (اشتباهات رایج)**

### **اشتباه 1: استفاده از** `<li>` **خارج از فهرست**

کد نامناسب:

```
<li>HTML</li>
<li>CSS</li>
```

کد صحیح:

```
<ol>
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

### **اشتباه 2: استفاده از** `<ul>` **به‌جای** `<ol>`

اگر ترتیب مراحل اهمیت دارد، نباید از فهرست نامرتب استفاده کنیم.

کد نامناسب:

```
<ul>
    <li>Open the application</li>
    <li>Enter your username</li>
    <li>Click Login</li>
</ul>
```

کد مناسب:

```
<ol>
    <li>Open the application</li>
    <li>Enter your username</li>
    <li>Click Login</li>
</ol>
```

### **اشتباه 3: نوشتن شماره‌ها به‌صورت دستی**

کد نامناسب:

```
<ol>
    <li>1. HTML</li>
    <li>2. CSS</li>
    <li>3. JavaScript</li>
</ol>
```

کد صحیح:

```
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

### **اشتباه 4: استفاده نادرست از** `start`

ویژگی `start` روی `<ol>` قرار می‌گیرد، نه روی `<li>`.

کد نامناسب:

```
<ol>
    <li start="5">HTML</li>
    <li>CSS</li>
</ol>
```

کد صحیح:

```
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

### **اشتباه 5: اشتباه گرفتن** `start` **و** `value`

این دو ویژگی کاربرد متفاوتی دارند:

- `start` شماره شروع کل فهرست را تعیین می‌کند.
    
- `value` شماره یک آیتم مشخص را تغییر می‌دهد.
    

```
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

```
<ol>
    <li>HTML</li>
    <li value="5">CSS</li>
</ol>
```

### **اشتباه 6: قرار دادن فهرست داخلی خارج از** `<li>`

کد نامناسب:

```
<ol>
    <li>Frontend</li>
    <ol>
        <li>HTML</li>
    </ol>
</ol>
```

کد صحیح:

```
<ol>
    <li>Frontend
        <ol>
            <li>HTML</li>
        </ol>
    </li>
</ol>
```

### **اشتباه 7: استفاده از** `reversed="true"`

ویژگی `reversed` یک ویژگی Boolean است و برای فعال شدن به مقدار متنی نیاز ندارد.

روش مناسب:

```
<ol reversed>
    <li>First</li>
    <li>Second</li>
    <li>Third</li>
</ol>
```

### **اشتباه 8: استفاده از شماره‌گذاری برای محتوای نامرتبط**

صرفاً به دلیل اینکه می‌خواهیم شماره نمایش داده شود، نباید همیشه از `<ol>` استفاده کنیم. انتخاب آن باید با مفهوم و ترتیب محتوای صفحه سازگار باشد.

## **14. Key Notes (نکات کلیدی)**

- برای ایجاد فهرست مرتب از `<ol>` استفاده می‌کنیم.
    
- هر آیتم فهرست با `<li>` تعریف می‌شود.
    
- شماره‌گذاری پیش‌فرض `<ol>` از `1` شروع می‌شود.
    
- ویژگی `type` نوع شماره‌گذاری را مشخص می‌کند.
    
- مقادیر `type` شامل `1`، `A`، `a`، `I` و `i` هستند.
    
- ویژگی `start` شماره شروع فهرست را تعیین می‌کند.
    
- ویژگی `reversed` شماره‌گذاری را معکوس می‌کند.
    
- ویژگی `value` شماره یک آیتم مشخص را تغییر می‌دهد.
    
- می‌توان فهرست‌های مرتب و نامرتب را با یکدیگر ترکیب کرد.
    
- فهرست‌های تو در تو باید داخل `<li>` والد قرار بگیرند.
    
- ویژگی CSS به نام `list-style-type` نیز برای تغییر نوع نشانگر استفاده می‌شود.
    
- برای ساخت فهرست‌هایی که ترتیب آیتم‌های آن‌ها اهمیت دارد، از `<ol>` استفاده کنید.
    

## **15. Glossary (واژه‌نامه)**

|اصطلاح|معنی|
|---|---|
|Ordered List|فهرست مرتب|
|Unordered List|فهرست نامرتب|
|List Item|آیتم فهرست|
|Numbering|شماره‌گذاری|
|Marker|نشانگر|
|Nested List|فهرست تو در تو|
|Alphabetical|حروف الفبایی|
|Roman Numerals|اعداد رومی|
|Reverse Order|ترتیب معکوس|
|Start Attribute|ویژگی شروع|
|Value Attribute|ویژگی مقدار|
|Boolean Attribute|ویژگی بولی|
|Shorthand Property|ویژگی کوتاه‌نویسی|
|Decimal|اعداد اعشاری یا ده‌دهی|
|Accessibility|دسترس‌پذیری|
|Semantic HTML|HTML معنایی|
|List Styling|استایل‌دهی فهرست|

## **16. Exercises (تمرین‌ها)**

### **تمرین 1: فهرست مرتب ساده**

یک فهرست مرتب شامل 5 مرحله برای روشن کردن کامپیوتر ایجاد کنید.

شرایط:

- از `<ol>` استفاده کنید.
    
- هر مرحله یک `<li>` مستقل داشته باشد.
    

### **تمرین 2: تغییر نوع شماره‌گذاری**

یک فهرست از 4 زبان برنامه‌نویسی بسازید و آن را در 5 حالت نمایش دهید:

- `type="1"`
    
- `type="A"`
    
- `type="a"`
    
- `type="I"`
    
- `type="i"`
    

### **تمرین 3: استفاده از** `start`

یک فهرست مرتب ایجاد کنید که شماره‌گذاری آن از `10` شروع شود و شامل 5 آیتم باشد.

### **تمرین 4: ترکیب** `type` **و** `start`

یک فهرست ایجاد کنید که:

- از حروف بزرگ انگلیسی استفاده کند.
    
- شماره‌گذاری از حرف `D` آغاز شود.
    
- شامل 4 آیتم باشد.
    

### **تمرین 5: استفاده از** `reversed`

یک فهرست مرتب شامل 5 مرحله ایجاد کنید که شماره‌گذاری آن از آخر به اول باشد.

### **تمرین 6: استفاده از** `value`

یک فهرست مرتب ایجاد کنید که:

- آیتم اول شماره `1` داشته باشد.
    
- آیتم دوم شماره `5` داشته باشد.
    
- آیتم سوم شماره آن به‌صورت خودکار ادامه پیدا کند.
    
- آیتم چهارم شماره `10` داشته باشد.
    
- آیتم پنجم شماره آن به‌صورت خودکار ادامه پیدا کند.
    

### **تمرین 7: فهرست تو در تو**

یک فهرست مرتب برای ساختار آموزشی Frontend ایجاد کنید.

ساختار:

```
1. HTML
    1. Elements
    2. Attributes
    3. Forms
2. CSS
    1. Selectors
    2. Colors
    3. Layout
3. JavaScript
    1. Variables
    2. Functions
    3. Events
```

### **تمرین 8: ترکیب فهرست مرتب و نامرتب**

یک فهرست برای دسته‌بندی مهارت‌ها ایجاد کنید.

ساختار:

- Programming
    
    - Frontend
        
        1. HTML
            
        2. CSS
            
        3. JavaScript
            
        
    - Backend
        
        1. Python
            
        2. PHP
            
        
    
- Design
    
    - UI Design
        
    - UX Design
        
    

### **تمرین 9: فهرست مطالب**

یک فهرست مطالب برای یک مقاله ایجاد کنید.

شرایط:

- شامل 5 بخش باشد.
    
- هر بخش به یک Heading در صفحه لینک شود.
    
- از Ordered List استفاده کنید.
    

### **تمرین 10: استایل‌دهی با CSS**

یک فهرست مرتب برای مراحل یادگیری HTML بسازید.

شرایط:

- نوع شماره‌گذاری `upper-roman` باشد.
    
- رنگ پس‌زمینه آیتم‌ها متفاوت از رنگ صفحه باشد.
    
- بین آیتم‌ها فاصله وجود داشته باشد.
    
- گوشه‌های آیتم‌ها گرد باشند.
    
- فضای داخلی مناسبی داشته باشند.
    

### **تمرین 11: استفاده از** `decimal-leading-zero`

یک فهرست مرتب شامل 10 مرحله بسازید که شماره‌های آن به شکل زیر نمایش داده شوند:

```
1. Step One
2. Step Two
3. Step Three
...
4. Step Ten
```

### **تمرین 12: پروژه ترکیبی**

یک صفحه راهنمای نصب نرم‌افزار طراحی کنید.

شرایط:

- عنوان اصلی با `<h1>` باشد.
    
- مراحل نصب داخل یک `<ol>` قرار بگیرند.
    
- یکی از مراحل شامل یک فهرست تو در تو باشد.
    
- از `start` برای شروع شماره‌گذاری از عدد `3` استفاده کنید.
    
- برای فهرست از CSS استفاده کنید.
    

## **17. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<h2>How to Turn On a Computer</h2>

<ol>
    <li>Connect the power cable.</li>
    <li>Connect the monitor.</li>
    <li>Press the power button.</li>
    <li>Wait for the operating system to load.</li>
    <li>Log in to your account.</li>
</ol>
```

### **پاسخ تمرین 2**

```
<h3>Numbers</h3>
<ol type="1">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>PHP</li>
</ol>

<h3>Uppercase Letters</h3>
<ol type="A">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>PHP</li>
</ol>

<h3>Lowercase Letters</h3>
<ol type="a">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>PHP</li>
</ol>

<h3>Uppercase Roman</h3>
<ol type="I">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>PHP</li>
</ol>

<h3>Lowercase Roman</h3>
<ol type="i">
    <li>Python</li>
    <li>JavaScript</li>
    <li>Java</li>
    <li>PHP</li>
</ol>
```

### **پاسخ تمرین 3**

```
<ol start="10">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Python</li>
    <li>PHP</li>
</ol>
```

### **پاسخ تمرین 4**

```
<ol type="A" start="4">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Python</li>
</ol>
```

خروجی:

```
D. HTML
E. CSS
F. JavaScript
G. Python
```

### **پاسخ تمرین 5**

```
<ol reversed>
    <li>Start the computer</li>
    <li>Open the browser</li>
    <li>Enter the website address</li>
    <li>Wait for the page to load</li>
    <li>Start browsing</li>
</ol>
```

### **پاسخ تمرین 6**

```
<ol>
    <li>HTML</li>
    <li value="5">CSS</li>
    <li>JavaScript</li>
    <li value="10">Python</li>
    <li>PHP</li>
</ol>
```

خروجی:

```
1. HTML
2. CSS
3. JavaScript
4. Python
5. PHP
```

### **پاسخ تمرین 7**

```
<ol>
    <li>HTML
        <ol>
            <li>Elements</li>
            <li>Attributes</li>
            <li>Forms</li>
        </ol>
    </li>

    <li>CSS
        <ol>
            <li>Selectors</li>
            <li>Colors</li>
            <li>Layout</li>
        </ol>
    </li>

    <li>JavaScript
        <ol>
            <li>Variables</li>
            <li>Functions</li>
            <li>Events</li>
        </ol>
    </li>
</ol>
```

### **پاسخ تمرین 8**

```
<ul>
    <li>Programming
        <ul>
            <li>Frontend
                <ol>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ol>
            </li>

            <li>Backend
                <ol>
                    <li>Python</li>
                    <li>PHP</li>
                </ol>
            </li>
        </ul>
    </li>

    <li>Design
        <ul>
            <li>UI Design</li>
            <li>UX Design</li>
        </ul>
    </li>
</ul>
```

### **پاسخ تمرین 9**

```
<h1>HTML Tutorial</h1>

<ol>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#elements">HTML Elements</a></li>
    <li><a href="#attributes">HTML Attributes</a></li>
    <li><a href="#links">HTML Links</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ol>

<h2 id="introduction">Introduction</h2>
<p>Introduction content...</p>

<h2 id="elements">HTML Elements</h2>
<p>Elements content...</p>

<h2 id="attributes">HTML Attributes</h2>
<p>Attributes content...</p>

<h2 id="links">HTML Links</h2>
<p>Links content...</p>

<h2 id="conclusion">Conclusion</h2>
<p>Conclusion content...</p>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Learning Steps</title>

    <style>
        ol {
            list-style-type: upper-roman;
            padding-left: 35px;
        }

        li {
            background-color: #f2f2f2;
            padding: 12px;
            margin-bottom: 10px;
            border-radius: 8px;
        }
    </style>
</head>
<body>

    <h1>Learn HTML</h1>

    <ol>
        <li>Learn HTML Basics</li>
        <li>Learn HTML Elements</li>
        <li>Learn HTML Attributes</li>
        <li>Build Your First Website</li>
    </ol>

</body>
</html>
```

### **پاسخ تمرین 11**

```
<style>
    ol {
        list-style-type: decimal-leading-zero;
    }
</style>

<ol>
    <li>Step One</li>
    <li>Step Two</li>
    <li>Step Three</li>
    <li>Step Four</li>
    <li>Step Five</li>
    <li>Step Six</li>
    <li>Step Seven</li>
    <li>Step Eight</li>
    <li>Step Nine</li>
    <li>Step Ten</li>
</ol>
```

### **پاسخ تمرین 12**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Installation Guide</title>

    <style>
        body {
            font-family: Arial, sans-serif;
        }

        ol {
            padding-left: 30px;
        }

        li {
            margin-bottom: 12px;
        }

        .main-list {
            background-color: #f2f2f2;
            padding: 20px 40px;
            border-radius: 8px;
        }

        .sub-list {
            background-color: #e5e5e5;
            padding: 12px 35px;
            margin-top: 10px;
            border-radius: 6px;
        }
    </style>
</head>
<body>

    <h1>Software Installation Guide</h1>

    <ol class="main-list" start="3">
        <li>Download the installer.</li>

        <li>Open the installer.</li>

        <li>Configure the installation:
            <ol class="sub-list" type="a">
                <li>Select the installation directory.</li>
                <li>Choose the required components.</li>
                <li>Accept the license agreement.</li>
            </ol>
        </li>

        <li>Click the Install button.</li>

        <li>Launch the application.</li>
    </ol>

</body>
</html>
```

## **18. Mini Project (پروژه کوچک)**

**عنوان پروژه: ساخت راهنمای مرحله‌به‌مرحله یادگیری Frontend**

هدف پروژه، طراحی یک صفحه آموزشی برای نمایش مسیر یادگیری Frontend با استفاده از Ordered Lists و Nested Lists است.

### **بخش اول: Learning Roadmap**

یک فهرست مرتب برای نمایش مراحل اصلی یادگیری ایجاد کنید.

مراحل:

1. HTML
    
2. CSS
    
3. JavaScript
    
4. Git and GitHub
    
5. Responsive Design
    
6. Frontend Framework
    

### **بخش دوم: Topics**

برای هر مرحله، چند موضوع زیرمجموعه تعریف کنید.

برای مثال:

```
1. HTML
    a. Elements
    b. Attributes
    c. Forms
    d. Tables

2. CSS
    a. Selectors
    b. Colors
    c. Flexbox
    d. Grid
```

### **بخش سوم: Custom Numbering**

الزامات:

- برای مراحل اصلی از اعداد معمولی استفاده کنید.
    
- برای زیرمجموعه‌ها از حروف کوچک استفاده کنید.
    
- شماره شروع فهرست اصلی را تغییر دهید.
    
- حداقل یک فهرست معکوس با `reversed` ایجاد کنید.
    

### **بخش چهارم: Styling**

الزامات:

- از CSS برای استایل‌دهی فهرست‌ها استفاده کنید.
    
- فاصله بین آیتم‌ها مشخص باشد.
    
- فهرست اصلی و زیرمجموعه‌ها ظاهر متفاوتی داشته باشند.
    
- رنگ پس‌زمینه و فضای داخلی مناسب تعریف کنید.
    

## **19. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. Ordered List چیست؟
    
2. برای ایجاد فهرست مرتب از چه تگی استفاده می‌کنیم؟
    
3. کاربرد تگ `<li>` چیست؟
    
4. تفاوت `<ol>` و `<ul>` چیست؟
    
5. شماره‌گذاری پیش‌فرض `<ol>` از چه عددی شروع می‌شود؟
    
6. ویژگی `type` در `<ol>` چه کاربردی دارد؟
    
7. مقادیر معتبر و رایج `type` کدام‌اند؟
    
8. تفاوت `type="A"` و `type="a"` چیست؟
    
9. اعداد رومی در Ordered List چگونه نمایش داده می‌شوند؟
    
10. ویژگی `start` چه کاربردی دارد؟
    
11. آیا می‌توان `start` را همراه با `type` استفاده کرد؟
    
12. ویژگی `reversed` چه کاری انجام می‌دهد؟
    
13. ویژگی `reversed` از چه نوع ویژگی‌هایی است؟
    
14. ویژگی `value` روی کدام تگ قرار می‌گیرد؟
    
15. تفاوت `start` و `value` چیست؟
    
16. آیا می‌توان Ordered List را داخل یک Ordered List دیگر قرار داد؟
    
17. چگونه یک فهرست مرتب را داخل فهرست نامرتب قرار می‌دهیم؟
    
18. تفاوت `type` و `list-style-type` چیست؟
    
19. ویژگی `decimal-leading-zero` چه کاربردی دارد؟
    
20. تفاوت `lower-roman` و `upper-roman` چیست؟
    
21. ویژگی `list-style-position` چه کاربردی دارد؟
    
22. مقادیر `inside` و `outside` چه تفاوتی دارند؟
    
23. چرا استفاده از شماره‌گذاری دستی داخل `<li>` مناسب نیست؟
    
24. چرا انتخاب بین `<ol>` و `<ul>` باید بر اساس مفهوم محتوا باشد؟
    
25. چگونه می‌توان یک فهرست مطالب با لینک به بخش‌های مختلف صفحه ایجاد کرد؟
    

## **20. Summary (جمع‌بندی)**

در این فصل با Ordered Lists در HTML آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- `<ol>` برای ایجاد فهرست مرتب استفاده می‌شود.
    
- `<li>` برای تعریف آیتم‌های فهرست استفاده می‌شود.
    
- ویژگی `type` نوع شماره‌گذاری را تعیین می‌کند.
    
- ویژگی `start` شماره شروع فهرست را مشخص می‌کند.
    
- ویژگی `reversed` شماره‌گذاری را معکوس می‌کند.
    
- ویژگی `value` شماره یک آیتم مشخص را تغییر می‌دهد.
    
- می‌توان از فهرست‌های مرتب و نامرتب به‌صورت تو در تو استفاده کرد.
    
- CSS با ویژگی `list-style-type` امکان تغییر ظاهر شماره‌گذاری را فراهم می‌کند.
    
- از `list-style-position` برای تعیین موقعیت نشانگر استفاده می‌کنیم.
    
- Ordered List برای نمایش مراحل، دستورالعمل‌ها، رتبه‌بندی‌ها و فهرست مطالب کاربرد دارد.
    
- انتخاب نوع فهرست باید با مفهوم و ساختار محتوای صفحه هماهنگ باشد.
    

---