# **فصل 8 - HTML Styles**

## **1. مقدمه**

در فصل‌های قبلی با ساختار اصلی HTML، عناصر، Attributeها و نحوه ایجاد Heading و Paragraph آشنا شدیم.

تا اینجا صفحات HTML ما ساختار و محتوای مشخصی داشتند؛ اما ظاهر آن‌ها هنوز چندان جذاب نبود.

برای تغییر ظاهر عناصر HTML از **CSS (Cascading Style Sheets)** استفاده می‌کنیم.

CSS به ما امکان می‌دهد ویژگی‌هایی مانند موارد زیر را تغییر دهیم:

- رنگ متن (Text Color)
    
- رنگ پس‌زمینه (Background Color)
    
- نوع فونت (Font Family)
    
- اندازه متن (Font Size)
    
- تراز متن (Text Alignment)
    
- فاصله‌ها، حاشیه‌ها و ابعاد عناصر
    

در این فصل با روش اولیه اعمال CSS در HTML، یعنی Attribute به نام `style` آشنا می‌شویم.

## **2. HTML Style چیست؟**

HTML Style به مجموعه روش‌هایی گفته می‌شود که برای تغییر ظاهر عناصر HTML استفاده می‌کنیم.

برای اعمال Style مستقیماً روی یک عنصر HTML، می‌توانیم از Attribute به نام `style` استفاده کنیم.

مثال:

```
<h1 style="color: red;">Hello World</h1>
<p style="color: blue;">This is a paragraph.</p>
```

در این مثال:

- رنگ Heading به قرمز تغییر کرده است.
    
- رنگ Paragraph به آبی تغییر کرده است.
    

نکته مهم این است که `style` یک HTML Attribute است، اما مقادیری که داخل آن قرار می‌گیرند از قواعد CSS پیروی می‌کنند.

بنابراین:

- `style` متعلق به HTML است.
    
- `color` یک CSS Property است.
    
- `red` یک CSS Value است.
    

## **3. ساختار Style Attribute**

برای استفاده از Style Attribute از ساختار زیر استفاده می‌کنیم:

```
<tagname style="property: value;">
    Content
</tagname>
```

اجزای این ساختار:

|بخش|توضیح|
|---|---|
|`tagname`|نام عنصر HTML|
|`style`|Attribute مربوط به اعمال Style|
|`property`|نام ویژگی CSS|
|`value`|مقدار ویژگی CSS|

مثال:

```
<p style="color: red;">Hello World</p>
```

در این مثال:

- `p` نام عنصر HTML است.
    
- `style` مشخص می‌کند که قرار است Style اعمال شود.
    
- `color` ویژگی CSS است.
    
- `red` مقدار ویژگی CSS است.
    

### **3.1. CSS Property**

Property مشخص می‌کند که قصد تغییر کدام ویژگی ظاهری عنصر را داریم.

برای مثال:

```
color
background-color
font-family
font-size
text-align
```

### **3.2. CSS Value**

Value مقداری است که برای یک Property مشخص می‌کنیم.

برای مثال:

```
color: red;
background-color: blue;
font-size: 20px;
text-align: center;
```

هر Property مقادیر معتبر مخصوص خودش را دارد.

### **3.3. استفاده از چند Property**

می‌توانیم چندین CSS Property را داخل یک Style Attribute قرار دهیم.

برای جدا کردن Propertyها از علامت `;` استفاده می‌کنیم.

```
<p style="color: red; font-size: 20px; text-align: center;">
    Hello World
</p>
```

در این مثال:

- رنگ متن قرمز است.
    
- اندازه متن `20px` است.
    
- متن در مرکز قرار می‌گیرد.
    

نکته:

- بعد از هر Declaration معمولاً از `;` استفاده می‌شود.
    
- استفاده از `;` در پایان آخرین Declaration نیز توصیه می‌شود.
    
- بین Property و Value از `:` استفاده می‌کنیم.
    

## **4. Background Color**

ویژگی `background-color` برای تعیین رنگ پس‌زمینه یک عنصر HTML استفاده می‌شود.

Syntax:

```
background-color: color;
```

مثال:

```
<body style="background-color: powderblue;">
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
</body>
```

در این مثال، رنگ پس‌زمینه کل صفحه به `powderblue` تغییر می‌کند؛ زیرا Style روی عنصر `body` اعمال شده است.

### **4.1. تغییر Background Color عناصر مختلف**

می‌توانیم برای هر عنصر، رنگ پس‌زمینه متفاوتی تعیین کنیم.

```
<body>
    <h1 style="background-color: powderblue;">
        This is a heading
    </h1>

    <p style="background-color: tomato;">
        This is a paragraph.
    </p>
</body>
```

در این مثال:

- پس‌زمینه Heading به رنگ `powderblue` است.
    
- پس‌زمینه Paragraph به رنگ `tomato` است.
    
- سایر قسمت‌های صفحه از پس‌زمینه پیش‌فرض خود استفاده می‌کنند.
    

### **4.2. تفاوت Color و Background Color**

این دو Property عملکرد متفاوتی دارند:

|Property|کاربرد|
|---|---|
|`color`|تغییر رنگ متن|
|`background-color`|تغییر رنگ پس‌زمینه عنصر|

مثال:

```
<p style="color: white; background-color: black;">
    This is a styled paragraph.
</p>
```

در این مثال، متن سفید و پس‌زمینه آن مشکی است.

## **5. Text Color**

ویژگی `color` برای تغییر رنگ متن یک عنصر HTML استفاده می‌شود.

Syntax:

```
color: color;
```

مثال:

```
<h1 style="color: blue;">This is a heading</h1>

<p style="color: red;">This is a paragraph.</p>
```

در این مثال:

- رنگ Heading آبی است.
    
- رنگ Paragraph قرمز است.
    

### **5.1. تعیین رنگ برای چند عنصر**

```
<h1 style="color: darkblue;">
    Welcome to My Website
</h1>

<h2 style="color: green;">
    About Us
</h2>

<p style="color: gray;">
    This website is about learning HTML.
</p>
```

هر عنصر می‌تواند رنگ متفاوتی داشته باشد.

### **5.2. روش‌های تعیین رنگ**

CSS روش‌های مختلفی برای تعیین رنگ دارد.

نمونه‌هایی از این روش‌ها:

```
<p style="color: red;">Color Name</p>

<p style="color: #ff0000;">HEX Color</p>

<p style="color: rgb(255, 0, 0);">RGB Color</p>

<p style="color: hsl(0, 100%, 50%);">HSL Color</p>
```

این روش‌ها در فصل HTML Colors به‌صورت مفصل بررسی خواهند شد.

## **6. Fonts**

ویژگی `font-family` برای تعیین نوع فونت متن استفاده می‌شود.

Syntax:

```
font-family: font-name;
```

مثال:

```
<h1 style="font-family: verdana;">
    This is a heading
</h1>

<p style="font-family: courier;">
    This is a paragraph.
</p>
```

در این مثال:

- Heading از فونت `Verdana` استفاده می‌کند.
    
- Paragraph از فونت `Courier` استفاده می‌کند.
    

### **6.1. استفاده از چند فونت**

می‌توانیم چند فونت را به‌عنوان گزینه‌های جایگزین (Fallback Fonts) مشخص کنیم.

```
<p style="font-family: Arial, Helvetica, sans-serif;">
    Welcome to HTML.
</p>
```

مرورگر به‌ترتیب فونت‌های مشخص‌شده را بررسی می‌کند و از اولین فونت در دسترس استفاده می‌کند.

### **6.2. Generic Font Families**

در CSS گروه‌هایی از فونت‌ها وجود دارند که به آن‌ها Generic Font Families گفته می‌شود.

چند نمونه:

|Font Family|توضیح|
|---|---|
|`serif`|فونت‌هایی با زائده‌های کوچک در انتهای حروف|
|`sans-serif`|فونت‌هایی بدون زائده|
|`monospace`|فونت‌هایی با عرض یکسان برای تمام کاراکترها|
|`cursive`|فونت‌هایی شبیه دست‌نویس|
|`fantasy`|فونت‌های تزئینی|

مثال:

```
<p style="font-family: serif;">Serif Font</p>

<p style="font-family: sans-serif;">Sans Serif Font</p>

<p style="font-family: monospace;">Monospace Font</p>

<p style="font-family: cursive;">Cursive Font</p>

<p style="font-family: fantasy;">Fantasy Font</p>
```

### **6.3. اهمیت Fallback Fonts**

ممکن است فونتی که انتخاب کرده‌ایم روی سیستم کاربر نصب نشده باشد.

برای جلوگیری از این مشکل، بهتر است چند فونت جایگزین تعیین کنیم.

```
<p style="font-family: Arial, Helvetica, sans-serif;">
    This is a paragraph.
</p>
```

اگر `Arial` در دسترس نباشد، مرورگر `Helvetica` را امتحان می‌کند و در صورت نبود آن از یک فونت عمومی `sans-serif` استفاده می‌کند.

## **7. Text Size**

ویژگی `font-size` برای تعیین اندازه متن استفاده می‌شود.

Syntax:

```
font-size: size;
```

مثال:

```
<h1 style="font-size: 300%;">
    This is a heading
</h1>

<p style="font-size: 160%;">
    This is a paragraph.
</p>
```

در این مثال:

- اندازه Heading برابر با `300%` اندازه مرجع است.
    
- اندازه Paragraph برابر با `160%` اندازه مرجع است.
    

### **7.1. واحدهای اندازه‌گیری Font Size**

برای تعیین اندازه متن می‌توانیم از واحدهای مختلف CSS استفاده کنیم.

|Unit|توضیح|
|---|---|
|`px`|پیکسل CSS|
|`em`|اندازه نسبی نسبت به Font Size عنصر والد|
|`rem`|اندازه نسبی نسبت به Font Size عنصر Root|
|`%`|درصدی از اندازه مرجع|
|`vw`|درصدی از عرض Viewport|

مثال:

```
<p style="font-size: 20px;">
    Font Size: 20px
</p>

<p style="font-size: 1.5em;">
    Font Size: 1.5em
</p>

<p style="font-size: 1.5rem;">
    Font Size: 1.5rem
</p>

<p style="font-size: 150%;">
    Font Size: 150%
</p>
```

### **7.2. تفاوت px و em و rem**

فرض کنیم اندازه فونت Root برابر با `16px` باشد.

```
html {
    font-size: 16px;
}
```

در این شرایط:

|Value|نتیجه|
|---|---|
|`16px`|اندازه ثابت برابر با 16 پیکسل|
|`1em`|وابسته به اندازه فونت عنصر والد|
|`1rem`|برابر با اندازه فونت Root، یعنی 16 پیکسل|
|`2rem`|برابر با 32 پیکسل|

مثال:

```
<div style="font-size: 20px;">
    <p style="font-size: 1em;">
        1em = 20px
    </p>

    <p style="font-size: 1.5em;">
        1.5em = 30px
    </p>

    <p style="font-size: 1rem;">
        1rem = 16px
    </p>
</div>
```

نکته: مقدار `em` برای `font-size` نسبت به اندازه فونت عنصر والد محاسبه می‌شود؛ اما `rem` به اندازه فونت عنصر Root یعنی `html` وابسته است.

## **8. Text Alignment**

ویژگی `text-align` برای تعیین تراز افقی متن در یک عنصر HTML استفاده می‌شود.

Syntax:

```
text-align: alignment;
```

مقادیر پرکاربرد:

|Value|توضیح|
|---|---|
|`left`|تراز به سمت چپ|
|`right`|تراز به سمت راست|
|`center`|تراز در مرکز|
|`justify`|تراز دوطرفه|

مثال:

```
<h1 style="text-align: center;">
    Centered Heading
</h1>

<p style="text-align: left;">
    Left Aligned Paragraph
</p>

<p style="text-align: right;">
    Right Aligned Paragraph
</p>

<p style="text-align: justify;">
    This paragraph is justified. The browser adjusts
    spacing between words to align the text with both
    the left and right edges.
</p>
```

### **8.1. تفاوت Text Alignment و Element Alignment**

ویژگی `text-align` تراز محتوای متنی داخل یک عنصر را کنترل می‌کند.

این ویژگی الزاماً خود عنصر را در صفحه جابه‌جا نمی‌کند.

مثال:

```
<div style="text-align: center;">
    <p>This text is centered.</p>
</div>
```

در این مثال متن Paragraph در مرکز قرار می‌گیرد؛ اما خود `div` همچنان فضای مربوط به خودش را اشغال می‌کند.

برای جابه‌جایی و چیدمان خود عناصر، در CSS از روش‌هایی مانند `margin`، `flexbox` و `grid` استفاده می‌شود.

## **9. یک مثال کامل از HTML Styles**

در این مثال تمام Propertyهای اصلی این فصل را در یک صفحه استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Styles</title>
</head>
<body style="background-color: #f0f8ff;">

    <h1 style="
        color: darkblue;
        font-family: Arial, sans-serif;
        font-size: 36px;
        text-align: center;
    ">
        Welcome to My Website
    </h1>

    <h2 style="
        color: green;
        font-family: Verdana, sans-serif;
    ">
        About Us
    </h2>

    <p style="
        color: #333333;
        font-size: 18px;
        font-family: Arial, sans-serif;
    ">
        This is my first styled HTML page.
    </p>

    <p style="
        background-color: lightyellow;
        color: darkred;
        font-size: 16px;
        text-align: center;
    ">
        Learning HTML is interesting!
    </p>

</body>
</html>
```

در این مثال:

- پس‌زمینه صفحه به رنگ آبی بسیار روشن تغییر کرده است.
    
- Heading اصلی رنگ، اندازه و فونت مشخصی دارد.
    
- Heading دوم رنگ و فونت متفاوتی دارد.
    
- Paragraph اول دارای رنگ و اندازه مشخص است.
    
- Paragraph دوم علاوه بر رنگ متن، پس‌زمینه و تراز مشخصی دارد.
    

## **10. Common Mistakes**

### **10.1. استفاده از علامت مساوی به‌جای Colon**

اشتباه:

```
<p style="color=red;">
    Hello World
</p>
```

صحیح:

```
<p style="color: red;">
    Hello World
</p>
```

در CSS برای جدا کردن Property از Value باید از `:` استفاده کنیم.

### **10.2. فراموش کردن Semicolon**

اشتباه:

```
<p style="color: red font-size: 20px;">
    Hello World
</p>
```

صحیح:

```
<p style="color: red; font-size: 20px;">
    Hello World
</p>
```

هر Declaration باید از Declaration بعدی جدا شود.

### **10.3. اشتباه در نام Property**

اشتباه:

```
<p style="background: red-color;">
    Hello World
</p>
```

صحیح:

```
<p style="background-color: red;">
    Hello World
</p>
```

نام Property و مقدار آن باید معتبر باشند.

### **10.4. استفاده از Value نامعتبر**

اشتباه:

```
<p style="color: 20px;">
    Hello World
</p>
```

صحیح:

```
<p style="color: red;">
    Hello World
</p>
```

برای تعیین رنگ باید از مقدار رنگ معتبر استفاده کنیم.

### **10.5. استفاده بیش از حد از Inline Style**

مثال:

```
<h1 style="color: red;">Title 1</h1>
<h2 style="color: red;">Title 2</h2>
<p style="color: red;">Paragraph 1</p>
<p style="color: red;">Paragraph 2</p>
```

این روش برای مثال‌های کوچک قابل استفاده است؛ اما در پروژه‌های بزرگ باعث تکرار کد و دشواری نگهداری می‌شود.

برای پروژه‌های واقعی بهتر است از CSS داخلی (Internal CSS) یا فایل CSS خارجی (External CSS) استفاده کنیم.

## **11. Beyond the Source**

در این بخش چند مفهوم مهم را که برای درک بهتر Style در HTML ضروری هستند بررسی می‌کنیم.

### **11.1. Inline CSS چیست؟**

وقتی CSS را مستقیماً داخل Attribute به نام `style` یک عنصر HTML قرار می‌دهیم، از Inline CSS استفاده کرده‌ایم.

مثال:

```
<p style="color: red; font-size: 20px;">
    Hello World
</p>
```

ویژگی‌ها:

- مستقیماً روی یک عنصر اعمال می‌شود.
    
- برای آزمایش سریع Style مناسب است.
    
- در فایل HTML قرار می‌گیرد.
    
- استفاده زیاد از آن باعث تکرار کد می‌شود.
    
- نسبت به Ruleهای معمولی CSS در Stylesheet، اولویت بالاتری دارد؛ البته Cascade و قواعدی مانند `!important` نیز مؤثر هستند.
    

### **11.2. سه روش اصلی استفاده از CSS**

CSS را به 3 روش اصلی می‌توانیم به HTML اضافه کنیم.

**1. Inline CSS**

CSS مستقیماً در Attribute به نام `style` قرار می‌گیرد.

```
<p style="color: red;">
    Hello World
</p>
```

**2. Internal CSS**

CSS داخل عنصر `style` در بخش `head` نوشته می‌شود.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <style>
        p {
            color: red;
            font-size: 20px;
        }
    </style>
</head>
<body>

    <p>Hello World</p>
    <p>Welcome to HTML</p>

</body>
</html>
```

**3. External CSS**

CSS در یک فایل جداگانه با پسوند `.css` قرار می‌گیرد و با عنصر `link` به HTML متصل می‌شود.

ساختار پروژه:

```
project/
│
├── index.html
└── style.css
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Hello World</h1>
    <p>This is my website.</p>

</body>
</html>
```

فایل `style.css`:

```
body {
    background-color: lightblue;
}

h1 {
    color: darkblue;
    text-align: center;
}

p {
    color: #333333;
    font-size: 18px;
}
```

### **11.3. مقایسه روش‌های CSS**

|ویژگی|Inline|Internal|External|
|---|---|---|---|
|محل قرارگیری|Attribute `style`|عنصر `style` در `head`|فایل `.css`|
|قابلیت استفاده مجدد|محدود|در همان صفحه|در چندین صفحه|
|مناسب پروژه بزرگ|خیر|معمولاً خیر|بله|
|جداسازی HTML و CSS|خیر|خیر|بله|
|نگهداری کد|دشوارتر|متوسط|ساده‌تر|

**نکته حرفه‌ای:** در پروژه‌های واقعی معمولاً External CSS انتخاب مناسب‌تری است؛ زیرا ساختار HTML و ظاهر صفحه را از یکدیگر جدا می‌کند و مدیریت پروژه را ساده‌تر می‌سازد.

### **11.4. CSS Declaration چیست؟**

در CSS به ترکیب یک Property و Value یک Declaration گفته می‌شود.

مثال:

```
color: red;
```

در این مثال:

- `color` برابر با Property است.
    
- `red` برابر با Value است.
    

### **11.5. CSS Rule چیست؟**

یک CSS Rule از Selector و Declaration Block تشکیل می‌شود.

مثال:

```
p {
    color: red;
    font-size: 20px;
}
```

اجزای آن:

|بخش|توضیح|
|---|---|
|`p`|Selector|
|`{ }`|محدوده Declaration Block|
|`color: red;`|Declaration|
|`font-size: 20px;`|Declaration|

در این مثال، تمام Paragraphهای صفحه از رنگ قرمز و اندازه فونت `20px` استفاده می‌کنند.

### **11.6. Selector چیست؟**

Selector مشخص می‌کند که یک CSS Rule روی کدام عناصر HTML اعمال شود.

چند نمونه:

**Element Selector**

```
p {
    color: red;
}
```

تمام عناصر `p` را انتخاب می‌کند.

**Class Selector**

```
.title {
    color: blue;
}
```

عناصری را انتخاب می‌کند که Class آن‌ها `title` باشد.

HTML:

```
<h1 class="title">Welcome</h1>
<p class="title">Hello World</p>
```

**ID Selector**

```
#main-title {
    color: green;
}
```

عنصری را انتخاب می‌کند که ID آن `main-title` باشد.

HTML:

```
<h1 id="main-title">Welcome</h1>
```

مباحث Class و ID در فصل‌های آینده HTML به‌صورت مفصل بررسی خواهند شد.

### **11.7. CSS Cascade و Specificity**

ممکن است چند Rule مختلف روی یک عنصر اعمال شوند.

در چنین شرایطی مرورگر باید مشخص کند کدام Style برنده شود.

برای این موضوع از مفاهیمی مانند موارد زیر استفاده می‌شود:

- Cascade
    
- Specificity
    
- Source Order
    
- `!important`
    

مثال:

```
<p style="color: red;">
    Hello World
</p>

<style>
    p {
        color: blue;
    }
</style>
```

در این مثال رنگ متن قرمز خواهد بود؛ زیرا Inline Style در شرایط معمول نسبت به Rule عادی Selector نوع Element اولویت بیشتری دارد.

البته استفاده از `!important` و سایر قواعد Cascade می‌تواند نتیجه را تغییر دهد.

### **11.8. Inheritance در CSS**

بعضی از ویژگی‌های CSS از عنصر والد به عناصر فرزند منتقل می‌شوند.

برای مثال `color` و `font-family` معمولاً قابل ارث‌بری هستند.

```
<div style="color: blue; font-family: Arial;">

    <h1>Welcome</h1>

    <p>This paragraph inherits the color.</p>

</div>
```

در این مثال، Heading و Paragraph به‌صورت پیش‌فرض رنگ آبی و فونت Arial را از والد خود دریافت می‌کنند؛ مگر اینکه Style دیگری روی آن‌ها اعمال شده باشد.

### **11.9. تفاوت HTML و CSS**

|HTML|CSS|
|---|---|
|ساختار صفحه را مشخص می‌کند|ظاهر صفحه را مشخص می‌کند|
|عناصر را تعریف می‌کند|عناصر را Style می‌کند|
|از Tag و Attribute استفاده می‌کند|از Selector و Declaration استفاده می‌کند|
|محتوای صفحه را سازمان‌دهی می‌کند|رنگ، اندازه، فاصله و چیدمان را کنترل می‌کند|

مثال:

```
<h1 class="title">Hello World</h1>
```

این کد ساختار و محتوای Heading را ایجاد می‌کند.

```
.title {
    color: blue;
    font-size: 32px;
    text-align: center;
}
```

این کد ظاهر Heading را مشخص می‌کند.

## **12. Glossary**

|اصطلاح|معنی|
|---|---|
|Style|ظاهر و نحوه نمایش یک عنصر|
|CSS|Cascading Style Sheets|
|Inline CSS|CSS داخل Attribute `style`|
|Internal CSS|CSS داخل عنصر `style`|
|External CSS|CSS در فایل جداگانه|
|Property|ویژگی CSS|
|Value|مقدار ویژگی CSS|
|Declaration|ترکیب Property و Value|
|Selector|انتخاب‌کننده عناصر HTML|
|Declaration Block|مجموعه Declarationهای داخل `{ }`|
|Font Family|خانواده یا نوع فونت|
|Font Size|اندازه فونت|
|Text Alignment|تراز متن|
|Background Color|رنگ پس‌زمینه|
|Text Color|رنگ متن|
|Fallback Font|فونت جایگزین|
|Cascade|فرایند تعیین Style نهایی|
|Specificity|میزان اختصاصی بودن Selector|
|Inheritance|به ارث رسیدن برخی ویژگی‌ها از والد|

## **13. Exercises**

### **Exercise 1 - Basic Style**

یک عنصر `h1` ایجاد کنید و رنگ متن آن را به قرمز تغییر دهید.

### **Exercise 2 - Background Color**

یک صفحه HTML بسازید و رنگ پس‌زمینه کل صفحه را به `lightblue` تغییر دهید.

### **Exercise 3 - Text Color**

3 عنصر Paragraph ایجاد کنید و رنگ هرکدام را به‌ترتیب قرمز، آبی و سبز قرار دهید.

### **Exercise 4 - Font Family**

یک Heading با فونت `Arial` و یک Paragraph با فونت `Courier` ایجاد کنید.

### **Exercise 5 - Font Size**

یک Heading با اندازه `40px` و یک Paragraph با اندازه `18px` ایجاد کنید.

### **Exercise 6 - Text Alignment**

یک صفحه شامل 3 Paragraph ایجاد کنید:

- Paragraph اول در سمت چپ باشد.
    
- Paragraph دوم در مرکز باشد.
    
- Paragraph سوم در سمت راست باشد.
    

### **Exercise 7 - Multiple Properties**

یک Paragraph ایجاد کنید که شرایط زیر را داشته باشد:

- رنگ متن سفید باشد.
    
- رنگ پس‌زمینه مشکی باشد.
    
- اندازه متن `20px` باشد.
    
- متن در مرکز قرار بگیرد.
    

### **Exercise 8 - Complete Styling**

یک صفحه HTML با مشخصات زیر ایجاد کنید:

- رنگ پس‌زمینه صفحه `#f5f5f5` باشد.
    
- یک Heading با رنگ آبی و اندازه `36px` داشته باشد.
    
- یک Heading دوم با رنگ سبز داشته باشد.
    
- یک Paragraph با فونت Arial و اندازه `18px` داشته باشد.
    
- یک Paragraph با پس‌زمینه زرد داشته باشد.
    

### **Exercise 9 - Internal CSS**

یک صفحه HTML بسازید و با استفاده از Internal CSS:

- تمام Headingهای `h1` را آبی کنید.
    
- تمام Paragraphها را خاکستری کنید.
    
- اندازه فونت Paragraphها را `18px` قرار دهید.
    

### **Exercise 10 - External CSS**

یک پروژه با 2 فایل `index.html` و `style.css` ایجاد کنید.

در HTML یک Heading و 2 Paragraph قرار دهید.

در فایل CSS:

- رنگ پس‌زمینه صفحه را `lightblue` کنید.
    
- رنگ Heading را `darkblue` کنید.
    
- رنگ Paragraphها را `gray` کنید.
    

## **14. Exercise Answers**

### **Answer 1**

```
<h1 style="color: red;">
    Hello World
</h1>
```

### **Answer 2**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Background Color</title>
</head>
<body style="background-color: lightblue;">

    <h1>Welcome</h1>
    <p>This is my website.</p>

</body>
</html>
```

### **Answer 3**

```
<p style="color: red;">Red Paragraph</p>

<p style="color: blue;">Blue Paragraph</p>

<p style="color: green;">Green Paragraph</p>
```

### **Answer 4**

```
<h1 style="font-family: Arial;">
    Arial Heading
</h1>

<p style="font-family: Courier;">
    Courier Paragraph
</p>
```

### **Answer 5**

```
<h1 style="font-size: 40px;">
    Large Heading
</h1>

<p style="font-size: 18px;">
    Normal Paragraph
</p>
```

### **Answer 6**

```
<p style="text-align: left;">
    Left Aligned
</p>

<p style="text-align: center;">
    Center Aligned
</p>

<p style="text-align: right;">
    Right Aligned
</p>
```

### **Answer 7**

```
<p style="
    color: white;
    background-color: black;
    font-size: 20px;
    text-align: center;
">
    Styled Paragraph
</p>
```

### **Answer 8**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Complete Styling</title>
</head>
<body style="background-color: #f5f5f5;">

    <h1 style="color: blue; font-size: 36px;">
        Main Heading
    </h1>

    <h2 style="color: green;">
        Secondary Heading
    </h2>

    <p style="font-family: Arial; font-size: 18px;">
        This is an Arial paragraph.
    </p>

    <p style="background-color: yellow;">
        This paragraph has a yellow background.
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
    <title>Internal CSS</title>

    <style>
        h1 {
            color: blue;
        }

        p {
            color: gray;
            font-size: 18px;
        }
    </style>
</head>
<body>

    <h1>First Heading</h1>
    <h1>Second Heading</h1>

    <p>First Paragraph</p>
    <p>Second Paragraph</p>

</body>
</html>
```

### **Answer 10**

ساختار پروژه:

```
project/
│
├── index.html
└── style.css
```

فایل `index.html`:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>External CSS</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Welcome to My Website</h1>

    <p>First Paragraph</p>
    <p>Second Paragraph</p>

</body>
</html>
```

فایل `style.css`:

```
body {
    background-color: lightblue;
}

h1 {
    color: darkblue;
}

p {
    color: gray;
}
```

## **15. Mini Project - Personal Introduction Page**

یک صفحه معرفی شخصی (Personal Introduction Page) با استفاده از HTML و Inline CSS بسازید.

**الزامات پروژه:**

1. یک فایل با نام `index.html` ایجاد کنید.
    
2. عنوان صفحه را در Browser Tab مشخص کنید.
    
3. یک Heading اصلی برای معرفی خودتان قرار دهید.
    
4. یک Paragraph برای معرفی کوتاه خود بنویسید.
    
5. یک Heading برای بخش مهارت‌ها ایجاد کنید.
    
6. حداقل 3 مهارت را با Paragraph معرفی کنید.
    
7. یک Heading برای بخش علاقه‌مندی‌ها ایجاد کنید.
    
8. برای هر بخش رنگ متن متفاوتی در نظر بگیرید.
    
9. برای صفحه یک Background Color مشخص کنید.
    
10. از `font-family` و `font-size` استفاده کنید.
    
11. حداقل یک Paragraph را در مرکز قرار دهید.
    
12. در این پروژه از Inline CSS استفاده کنید.
    

**محدودیت:** فعلاً از CSS خارجی استفاده نکنید؛ هدف این است که تسلط خود را روی Attribute به نام `style` افزایش دهید.

## **16. Interview & Review Questions**

1. HTML Style چیست؟
    
2. Attribute مربوط به اعمال Style در HTML چه نام دارد؟
    
3. ساختار صحیح Style Attribute چیست؟
    
4. تفاوت CSS Property و CSS Value چیست؟
    
5. برای تغییر رنگ متن از چه Property استفاده می‌کنیم؟
    
6. برای تغییر رنگ پس‌زمینه از چه Property استفاده می‌کنیم؟
    
7. تفاوت `color` و `background-color` چیست؟
    
8. برای تغییر نوع فونت از چه Property استفاده می‌کنیم؟
    
9. تفاوت `font-family` و `font-size` چیست؟
    
10. برای قرار دادن متن در مرکز از چه Property و Value استفاده می‌کنیم؟
    
11. تفاوت `text-align` و Element Alignment چیست؟
    
12. Inline CSS چیست؟
    
13. تفاوت Inline CSS و Internal CSS چیست؟
    
14. External CSS چیست و چه مزیتی دارد؟
    
15. CSS Declaration از چه اجزایی تشکیل شده است؟
    
16. CSS Selector چه کاربردی دارد؟
    
17. CSS Specificity چیست؟
    
18. CSS Inheritance چیست؟
    
19. چرا استفاده بیش از حد از Inline CSS توصیه نمی‌شود؟
    
20. برای اتصال فایل CSS خارجی به HTML از چه عنصری استفاده می‌کنیم؟
    

## **17. Summary**

در این فصل با روش اولیه تغییر ظاهر عناصر HTML آشنا شدیم.

مهم‌ترین مفاهیم:

- برای اعمال Style مستقیم روی عناصر HTML از Attribute به نام `style` استفاده می‌کنیم.
    
- ساختار Style Attribute به شکل `property: value;` است.
    
- `background-color` برای تغییر رنگ پس‌زمینه استفاده می‌شود.
    
- `color` برای تغییر رنگ متن استفاده می‌شود.
    
- `font-family` برای تعیین نوع فونت استفاده می‌شود.
    
- `font-size` برای تعیین اندازه متن استفاده می‌شود.
    
- `text-align` برای تعیین تراز افقی متن استفاده می‌شود.
    
- CSS را می‌توان به 3 روش Inline، Internal و External به HTML اضافه کرد.
    
- در پروژه‌های بزرگ معمولاً External CSS روش مناسب‌تری برای مدیریت Styleها است.
    

**نکته مهم برای ادامه مسیر:** این فصل اولین آشنایی عملی ما با CSS بود. از فصل‌های بعدی می‌توانیم به‌تدریج مفاهیم CSS را عمیق‌تر بررسی کنیم و از HTML برای ساختاردهی و از CSS برای طراحی ظاهر صفحات استفاده کنیم.

---