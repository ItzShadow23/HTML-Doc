# **فصل 42 - HTML Global Attributes**

## **ویژگی‌های عمومی در HTML**

## **1. مقدمه**

در HTML ویژگی‌ها (Attributes) اطلاعات و تنظیمات بیشتری درباره عناصر HTML در اختیار مرورگر قرار می‌دهند.

برخی از ویژگی‌ها فقط برای عناصر مشخصی قابل استفاده هستند؛ برای مثال:

- ویژگی `href` معمولاً برای عنصر `<a>` جهت تعیین مقصد لینک استفاده می‌شود.
    
- ویژگی `src` برای عناصری مانند `<img>` و `<script>` جهت مشخص‌کردن منبع استفاده می‌شود.
    
- ویژگی `alt` برای ارائه متن جایگزین تصویر در عنصر `<img>` کاربرد دارد.
    

اما گروه دیگری از ویژگی‌ها وجود دارند که می‌توان از آن‌ها روی تقریباً تمام عناصر HTML استفاده کرد. این ویژگی‌ها را **Global Attributes** یا ویژگی‌های عمومی می‌نامیم.

برای مثال، ویژگی‌های زیر از Global Attributes هستند:

- `id`
    
- `class`
    
- `style`
    
- `title`
    
- `lang`
    
- `hidden`
    
- `data-*`
    
- `contenteditable`
    
- `spellcheck`
    
- `translate`
    
- `dir`
    

در این فصل با مهم‌ترین ویژگی‌های عمومی HTML و نحوه استفاده از آن‌ها آشنا می‌شویم.

## **2. Global Attributes چیست؟**

Global Attributes ویژگی‌هایی هستند که می‌توان آن‌ها را روی تمام عناصر HTML استفاده کرد؛ برخلاف ویژگی‌هایی که فقط برای عناصر خاصی تعریف شده‌اند.

### **مثال**

```
<h1 id="main-title" class="title" title="Main Heading">
    Welcome to HTML
</h1>

<p id="description" class="text" title="Description">
    Learn HTML Global Attributes.
</p>

<div id="container" class="box" title="Container">
    Main Content
</div>
```

در این مثال، ویژگی‌های `id`، `class` و `title` روی عناصر مختلف HTML استفاده شده‌اند.

### **تفاوت Global Attributes و Element-specific Attributes**

|نوع ویژگی|توضیح|مثال|
|---|---|---|
|Global Attribute|قابل استفاده روی عناصر مختلف HTML|`id`, `class`, `title`|
|Element-specific Attribute|مخصوص عناصر یا کاربردهای مشخص|`href`, `src`, `alt`|

نکته: عمومی‌بودن یک ویژگی به این معنی نیست که رفتار آن روی تمام عناصر یکسان است یا هر مقدار آن در هر عنصری معنای یکسانی دارد. باید کاربرد و محدودیت هر ویژگی را نیز در نظر بگیریم.

## **3. ویژگی hidden**

ویژگی `hidden` برای مخفی‌کردن یک عنصر HTML استفاده می‌شود.

وقتی این ویژگی به یک عنصر اضافه شود، مرورگر آن عنصر را در حالت عادی نمایش نمی‌دهد؛ اما عنصر همچنان در کد HTML وجود دارد.

### **Syntax**

```
<element hidden>
    Content
</element>
```

ویژگی `hidden` از نوع Boolean Attribute است؛ یعنی برای فعال‌کردن آن نیازی به مقدار خاصی نداریم.

### **مثال ساده**

```
<p>This paragraph is visible.</p>

<p hidden>This paragraph is hidden.</p>

<p>This paragraph is also visible.</p>
```

در این مثال:

- پاراگراف اول نمایش داده می‌شود.
    
- پاراگراف دوم مخفی است.
    
- پاراگراف سوم نمایش داده می‌شود.
    

### **3.1. نمایش و مخفی‌کردن با JavaScript**

یکی از کاربردهای مهم `hidden`، کنترل نمایش محتوا با JavaScript است.

```
<p id="answer" hidden>
    HTML stands for HyperText Markup Language.
</p>

<button onclick="showAnswer()">
    Show Answer
</button>

<script>
    function showAnswer() {
        document.getElementById("answer").hidden = false;
    }
</script>
```

در این مثال:

1. پاراگراف در ابتدا مخفی است.
    
2. با کلیک روی دکمه، مقدار ویژگی `hidden` برابر `false` می‌شود.
    
3. محتوای پاراگراف نمایش داده می‌شود.
    

### **3.2. مخفی‌کردن دوباره عنصر**

```
<p id="message">
    Hello World!
</p>

<button onclick="toggleMessage()">
    Toggle Message
</button>

<script>
    function toggleMessage() {
        const message = document.getElementById("message");

        message.hidden = !message.hidden;
    }
</script>
```

در این مثال:

- اگر عنصر نمایش داده شده باشد، مخفی می‌شود.
    
- اگر مخفی باشد، نمایش داده می‌شود.
    

### **3.3. تفاوت hidden و display: none**

هر دو روش می‌توانند یک عنصر را از نمایش عادی صفحه حذف کنند، اما از نظر نحوه استفاده متفاوت هستند.

**روش اول: استفاده از hidden**

```
<div hidden>
    Hidden Content
</div>
```

**روش دوم: استفاده از CSS**

```
<style>
    .hidden-content {
        display: none;
    }
</style>

<div class="hidden-content">
    Hidden Content
</div>
```

مقایسه:

|ویژگی|`hidden`|`display: none`|
|---|---|---|
|محل تعریف|HTML Attribute|CSS Property|
|مخفی‌کردن عنصر|بله|بله|
|نمایش مجدد با JavaScript|بله|بله|
|مناسب برای|وضعیت مخفی محتوای HTML|کنترل نمایشی با CSS|

نکته: استایل CSS می‌تواند بر رفتار نمایش عنصر دارای `hidden` تأثیر بگذارد. برای مثال، تعریف `display: block` روی چنین عنصری ممکن است باعث نمایش آن شود؛ بنابراین بهتر است از Override غیرضروری این ویژگی خودداری کنیم.

### **3.4. تفاوت hidden و visibility: hidden**

این دو ویژگی از نظر رفتار یکسان نیستند.

```
<style>
    .display-hidden {
        display: none;
    }

    .visibility-hidden {
        visibility: hidden;
    }
</style>

<div class="display-hidden">
    First Content
</div>

<div class="visibility-hidden">
    Second Content
</div>

<div>
    Third Content
</div>
```

تفاوت:

- `display: none`: عنصر نمایش داده نمی‌شود و فضای آن نیز در Layout حفظ نمی‌شود.
    
- `visibility: hidden`: عنصر دیده نمی‌شود، اما فضای آن در Layout باقی می‌ماند.
    
- `hidden`: در حالت عادی عنصر را از نمایش خارج می‌کند و مشابه `display: none` رفتار می‌کند.
    

**نکته امنیتی:** هرگز از `hidden` برای نگهداری اطلاعات محرمانه استفاده نکن. اطلاعات مخفی‌شده همچنان در Source Code صفحه وجود دارند و کاربر می‌تواند آن‌ها را مشاهده کند.

## **4. ویژگی data-***

ویژگی‌های `data-*` به توسعه‌دهندگان اجازه می‌دهند اطلاعات اختصاصی خود را روی عناصر HTML ذخیره کنند.

گاهی لازم است اطلاعاتی مانند قیمت محصول، رنگ، شناسه، وضعیت یا دسته‌بندی یک عنصر را در HTML نگهداری کنیم تا بعداً با JavaScript به آن‌ها دسترسی داشته باشیم.

برای این کار از ویژگی‌های سفارشی `data-*` استفاده می‌کنیم.

### **Syntax**

```
<element data-name="value">
    Content
</element>
```

نام این ویژگی باید با `data-` شروع شود و ادامه آن را خودمان انتخاب می‌کنیم.

### **مثال**

```
<div
    data-color="red"
    data-price="100"
    data-category="electronics"
>
    Product
</div>
```

در این مثال 3 داده اختصاصی ذخیره شده‌اند:

- `data-color`: رنگ محصول.
    
- `data-price`: قیمت محصول.
    
- `data-category`: دسته‌بندی محصول.
    

### **4.1. خواندن Data Attributes با JavaScript**

برای خواندن مقادیر `data-*` از ویژگی `dataset` استفاده می‌کنیم.

```
<div
    id="product"
    data-name="Laptop"
    data-price="1200"
    data-color="black"
>
    Laptop
</div>

<script>
    const product = document.getElementById("product");

    console.log(product.dataset.name);
    console.log(product.dataset.price);
    console.log(product.dataset.color);
</script>
```

خروجی:

```
Laptop
1200
black
```

نکته: مقادیر `dataset` به‌صورت String در اختیار JavaScript قرار می‌گیرند؛ حتی اگر مقدار ظاهراً عددی باشد.

برای محاسبات عددی باید آن را تبدیل کنیم:

```
const price = Number(product.dataset.price);

console.log(price * 2);
```

### **4.2. تبدیل نام data-* به dataset**

هنگام استفاده از `dataset`، پیشوند `data-` حذف می‌شود و نام بخش‌های بعدی به شکل camelCase درمی‌آید.

|HTML Attribute|JavaScript|
|---|---|
|`data-color`|`dataset.color`|
|`data-price`|`dataset.price`|
|`data-user-name`|`dataset.userName`|
|`data-product-id`|`dataset.productId`|
|`data-is-active`|`dataset.isActive`|

مثال:

```
<div
    id="user"
    data-user-name="Ali"
    data-user-age="25"
>
    User
</div>

<script>
    const user = document.getElementById("user");

    console.log(user.dataset.userName);
    console.log(user.dataset.userAge);
</script>
```

### **4.3. تغییر Data Attributes با JavaScript**

می‌توانیم مقدار یک ویژگی `data-*` را نیز تغییر دهیم.

```
<div id="product" data-price="100">
    Product
</div>

<script>
    const product = document.getElementById("product");

    product.dataset.price = "150";

    console.log(product.dataset.price);
</script>
```

خروجی:

```
150
```

### **4.4. مثال کاربردی: نمایش رنگ میوه**

```
<ul>
    <li data-color="red" onclick="showColor(this)">
        Apple
    </li>

    <li data-color="yellow" onclick="showColor(this)">
        Banana
    </li>

    <li data-color="orange" onclick="showColor(this)">
        Orange
    </li>
</ul>

<p id="result"></p>

<script>
    function showColor(fruit) {
        const result = document.getElementById("result");

        result.textContent =
            fruit.textContent + " is " + fruit.dataset.color;
    }
</script>
```

در این مثال:

- هر میوه یک ویژگی اختصاصی به نام `data-color` دارد.
    
- با کلیک روی هر میوه، همان عنصر به تابع `showColor()` ارسال می‌شود.
    
- کلمه `this` به عنصر فعلی اشاره می‌کند.
    
- با استفاده از `dataset.color` رنگ میوه دریافت می‌شود.
    
- نتیجه در عنصر `result` نمایش داده می‌شود.
    

### **4.5. تفاوت data-* و Attributeهای معمولی**

|ویژگی|کاربرد|
|---|---|
|`id`|شناسایی عنصر|
|`class`|گروه‌بندی عناصر|
|`title`|ارائه اطلاعات تکمیلی|
|`data-*`|ذخیره اطلاعات سفارشی|

نکته مهم: از `data-*` برای ذخیره اطلاعاتی استفاده کن که مربوط به خود صفحه و رفتار رابط کاربری هستند؛ نه برای ذخیره اطلاعات محرمانه، رمز عبور یا داده‌هایی که نباید در اختیار کاربر قرار بگیرند.

## **5. ویژگی contenteditable**

ویژگی `contenteditable` اجازه می‌دهد کاربر محتوای یک عنصر را مستقیماً داخل صفحه وب ویرایش کند.

به کمک این ویژگی می‌توانیم بخش‌هایی از صفحه را قابل ویرایش کنیم، بدون اینکه الزاماً از یک عنصر فرم مانند `<input>` یا `<textarea>` استفاده کنیم.

### **Syntax**

```
<element contenteditable="true">
    Editable Content
</element>
```

مقادیر اصلی:

- `true`: محتوا قابل ویرایش است.
    
- `false`: محتوا قابل ویرایش نیست.
    
- `plaintext-only`: متن قابل ویرایش است، اما قالب‌بندی متن هنگام Paste حذف می‌شود.
    

### **مثال ساده**

```
<p contenteditable="true">
    Click here and edit this text.
</p>
```

با کلیک روی پاراگراف می‌توانیم متن آن را تغییر دهیم.

### **5.1. استفاده از contenteditable در عناصر مختلف**

این ویژگی محدود به `<p>` نیست و می‌توان آن را روی عناصر مختلف استفاده کرد.

```
<h1 contenteditable="true">
    Editable Heading
</h1>

<div contenteditable="true">
    Editable Container
</div>

<article contenteditable="true">
    <h2>Article Title</h2>
    <p>Article Content</p>
</article>
```

### **5.2. تفاوت contenteditable="true" و contenteditable="false"**

```
<div contenteditable="true">
    This content can be edited.

    <p contenteditable="false">
        This paragraph cannot be edited.
    </p>
</div>
```

در این مثال:

- محتوای اصلی قابل ویرایش است.
    
- پاراگراف داخلی به کمک `contenteditable="false"` از ویرایش مستقیم خارج شده است.
    

### **5.3. استفاده از plaintext-only**

```
<div contenteditable="plaintext-only">
    Paste formatted text here.
</div>
```

در این حالت، متن قابل ویرایش است؛ اما قالب‌بندی متن Paste شده حفظ نمی‌شود.

### **5.4. ذخیره محتوای ویرایش‌شده با JavaScript**

تغییراتی که کاربر با `contenteditable` ایجاد می‌کند، به‌صورت خودکار در سرور یا فایل HTML ذخیره نمی‌شوند.

برای ذخیره‌سازی باید از JavaScript و یک روش ذخیره‌سازی مانند API سرور استفاده کنیم.

مثال ساده با Local Storage:

```
<div id="editor" contenteditable="true">
    Write your content here.
</div>

<button onclick="saveContent()">
    Save
</button>

<button onclick="loadContent()">
    Load
</button>

<script>
    const editor = document.getElementById("editor");

    function saveContent() {
        localStorage.setItem("savedContent", editor.innerHTML);
    }

    function loadContent() {
        const savedContent = localStorage.getItem("savedContent");

        if (savedContent !== null) {
            editor.innerHTML = savedContent;
        }
    }
</script>
```

در این مثال:

- `localStorage.setItem()` محتوا را در مرورگر ذخیره می‌کند.
    
- `localStorage.getItem()` محتوای ذخیره‌شده را بازیابی می‌کند.
    
- `innerHTML` محتوای HTML داخل ویرایشگر را دریافت یا جایگزین می‌کند.
    

**نکته امنیتی:** اگر محتوای قابل ویرایش از کاربر دریافت می‌شود، قراردادن مستقیم آن در `innerHTML` می‌تواند خطر XSS ایجاد کند. برای محتوای غیرقابل‌اعتماد باید از روش‌های امن پاک‌سازی HTML یا نمایش متن با `textContent` استفاده کرد.

### **5.5. کاربردهای contenteditable**

- ساخت ویرایشگر متن ساده.
    
- ساخت ابزارهای یادداشت‌برداری.
    
- ویرایش مستقیم محتوای صفحه.
    
- ایجاد بخش‌های قابل ویرایش در پنل مدیریت.
    
- ساخت نمونه اولیه ویرایشگرهای محتوا.
    

نکته: `contenteditable` به‌تنهایی یک ویرایشگر متن حرفه‌ای ایجاد نمی‌کند. برای امکاناتی مانند Toolbar، ذخیره‌سازی، مدیریت قالب‌بندی و کنترل محتوا به JavaScript و ابزارهای تکمیلی نیاز داریم.

## **6. ویژگی spellcheck**

ویژگی `spellcheck` مشخص می‌کند که مرورگر برای محتوای قابل ویرایش، بررسی املایی (Spell Checking) را فعال یا غیرفعال کند.

این ویژگی معمولاً برای عناصر زیر کاربرد دارد:

- `<input>`
    
- `<textarea>`
    
- عناصر دارای `contenteditable`
    

### **Syntax**

```
<element spellcheck="true">
    Content
</element>
```

مقادیر:

- `true`: بررسی املایی فعال باشد.
    
- `false`: بررسی املایی غیرفعال باشد.
    

### **6.1. فعال‌کردن بررسی املایی**

```
<textarea spellcheck="true">
    This is a text area.
</textarea>
```

در این مثال، مرورگر در صورت پشتیبانی و مناسب‌بودن تنظیمات زبان، متن را از نظر املایی بررسی می‌کند.

### **6.2. غیرفعال‌کردن بررسی املایی**

```
<textarea spellcheck="false">
    This is a text area.
</textarea>
```

در این حالت، درخواست غیرفعال‌کردن بررسی املایی به مرورگر داده می‌شود.

### **6.3. مثال کاربردی**

```
<label for="comment">
    Write your comment:
</label>

<textarea
    id="comment"
    spellcheck="true"
    rows="5"
    cols="40"
></textarea>

<label for="username">
    Username:
</label>

<input
    type="text"
    id="username"
    spellcheck="false"
>
```

در این مثال:

- برای متن Comment بررسی املایی فعال شده است.
    
- برای Username بررسی املایی غیرفعال شده است.
    

### **6.4. چه زمانی از spellcheck استفاده کنیم؟**

|نوع محتوا|پیشنهاد|
|---|---|
|متن معمولی|`true`|
|مقاله و توضیحات|`true`|
|دیدگاه کاربران|`true`|
|نام کاربری|`false`|
|کد برنامه‌نویسی|`false`|
|شناسه فنی|`false`|

نکته: `spellcheck` تضمین نمی‌کند که تمام کلمات اشتباه شناسایی شوند. عملکرد آن به مرورگر، زبان و فرهنگ لغت نصب‌شده بستگی دارد.

## **7. ویژگی translate**

ویژگی `translate` به مرورگرها و ابزارهای ترجمه کمک می‌کند تشخیص دهند که آیا محتوای یک عنصر باید ترجمه شود یا خیر.

این ویژگی برای نام برندها، نام محصولات، کدها و اصطلاحاتی که نباید تغییر کنند کاربرد دارد.

### **Syntax**

```
<element translate="value">
    Content
</element>
```

مقادیر:

- `yes`: محتوای عنصر قابل ترجمه است.
    
- `no`: محتوای عنصر نباید ترجمه شود.
    

### **7.1. جلوگیری از ترجمه یک عبارت**

```
<p>
    Use the
    <code translate="no">print()</code>
    function to display text.
</p>
```

در این مثال:

- متن اصلی پاراگراف می‌تواند ترجمه شود.
    
- عبارت `print()` نباید تغییر کند.
    

### **7.2. جلوگیری از ترجمه نام برند**

```
<p>
    Welcome to
    <span translate="no">OpenAI</span>
    website.
</p>
```

در این مثال، نام برند به‌عنوان محتوای غیرقابل‌ترجمه مشخص شده است.

### **7.3. استفاده از translate="yes"**

```
<p translate="yes">
    Welcome to our website.
</p>
```

در این مثال، محتوا برای ترجمه مشخص شده است.

### **7.4. استفاده ترکیبی**

```
<div translate="yes">

    <h1>Welcome to our website</h1>

    <p>
        Learn programming with
        <span translate="no">JavaScript</span>.
    </p>

</div>
```

در این مثال:

- محتوای اصلی قابل ترجمه است.
    
- عبارت `JavaScript` نباید ترجمه شود.
    

### **7.5. نکته درباره Translate**

ویژگی `translate` یک دستور قطعی برای تمام ابزارهای ترجمه نیست؛ بلکه اطلاعاتی درباره قابلیت ترجمه محتوا ارائه می‌دهد. رفتار نهایی به ابزار ترجمه و مرورگر بستگی دارد.

## **8. ویژگی dir**

ویژگی `dir` جهت نمایش متن را مشخص می‌کند.

این ویژگی برای زبان‌هایی که از راست به چپ (RTL) یا چپ به راست (LTR) نوشته می‌شوند اهمیت زیادی دارد.

### **Syntax**

```
<element dir="value">
    Content
</element>
```

مقادیر اصلی:

|مقدار|مفهوم|
|---|---|
|`ltr`|Left to Right|
|`rtl`|Right to Left|
|`auto`|تشخیص خودکار جهت متن|

### **8.1. مقدار ltr**

`ltr` مخفف Left to Right است.

در این حالت متن از چپ به راست نمایش داده می‌شود.

```
<p dir="ltr">
    This text goes from left to right.
</p>
```

این جهت برای زبان‌هایی مانند انگلیسی مناسب است.

### **8.2. مقدار rtl**

`rtl` مخفف Right to Left است.

```
<p dir="rtl">
    این متن از راست به چپ نمایش داده می‌شود.
</p>
```

این جهت برای زبان‌هایی مانند فارسی، عربی و عبری مناسب است.

### **8.3. مقدار auto**

در حالت `auto` مرورگر تلاش می‌کند جهت متن را بر اساس محتوای آن تشخیص دهد.

```
<p dir="auto">
    این یک متن فارسی است.
</p>

<p dir="auto">
    This is an English sentence.
</p>
```

### **8.4. تعیین جهت برای کل صفحه**

می‌توانیم جهت متن را در عنصر `<html>` مشخص کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه فارسی</title>
</head>
<body>

    <h1>آموزش HTML</h1>

    <p>
        به آموزش HTML خوش آمدید.
    </p>

</body>
</html>
```

در این مثال:

- `lang="fa"` زبان اصلی صفحه را فارسی معرفی می‌کند.
    
- `dir="rtl"` جهت نوشتار صفحه را راست به چپ مشخص می‌کند.
    

### **8.5. استفاده از جهت متفاوت در بخش‌های مختلف**

ممکن است یک صفحه فارسی داشته باشیم، اما بخشی از محتوای آن انگلیسی باشد.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه دو زبانه</title>
</head>
<body>

    <h1>آموزش برنامه‌نویسی</h1>

    <p>
        در این دوره با HTML آشنا می‌شویم.
    </p>

    <p dir="ltr">
        Welcome to HTML Tutorial.
    </p>

</body>
</html>
```

### **8.6. تفاوت dir و text-align**

این دو ویژگی کاربرد یکسانی ندارند.

`dir` جهت نوشتار و ترتیب متن را مشخص می‌کند؛ اما `text-align` نحوه ترازشدن متن را تعیین می‌کند.

```
<style>
    .right-aligned {
        text-align: right;
    }

    .rtl-text {
        direction: rtl;
    }
</style>

<p class="right-aligned">
    This text is aligned to the right.
</p>

<p class="rtl-text">
    این متن جهت راست به چپ دارد.
</p>
```

|ویژگی|کاربرد|
|---|---|
|`dir`|تعیین جهت نوشتار|
|`direction`|تعیین جهت متن در CSS|
|`text-align`|تعیین تراز متن|

نکته پیشرفته: برای چیدمان‌های واکنش‌گرا و سازگار با زبان‌های مختلف، استفاده از CSS Logical Properties مانند `margin-inline-start` و `padding-inline-end` معمولاً بهتر از وابستگی مستقیم به `left` و `right` است.

## **9. سایر ویژگی‌های عمومی HTML**

در صفحه W3Schools علاوه بر ویژگی‌هایی که بررسی کردیم، چند ویژگی عمومی دیگر نیز معرفی شده‌اند که در بخش‌های تخصصی‌تر HTML به آن‌ها پرداخته می‌شود.

این ویژگی‌ها عبارت‌اند از:

- `tabindex`
    
- `draggable`
    
- `popover`
    
- `inert`
    

### **9.1. ویژگی tabindex**

ویژگی `tabindex` ترتیب دریافت فوکوس (Keyboard Focus) عناصر را هنگام استفاده از کلید Tab مشخص می‌کند.

به کمک این ویژگی می‌توانیم تعیین کنیم کاربر با صفحه‌کلید چگونه بین عناصر صفحه حرکت کند.

### **مثال ساده**

```
<input type="text" tabindex="1" placeholder="First">

<input type="text" tabindex="3" placeholder="Third">

<input type="text" tabindex="2" placeholder="Second">
```

با استفاده از کلید Tab، ترتیب فوکوس بر اساس مقادیر `tabindex` خواهد بود.

مقادیر مهم:

|مقدار|کاربرد|
|---|---|
|`0`|قرارگرفتن در ترتیب طبیعی فوکوس صفحه|
|عدد مثبت|تعیین ترتیب فوکوس به‌صورت صریح|
|`-1`|قابل فوکوس‌شدن برنامه‌نویسی‌شده، اما خارج از ترتیب عادی Tab|

### **مثال با tabindex="0"**

```
<div tabindex="0">
    This element can receive keyboard focus.
</div>
```

به‌طور معمول یک `<div>` به‌صورت پیش‌فرض با Tab قابل فوکوس نیست؛ اما با `tabindex="0"` می‌تواند وارد ترتیب طبیعی فوکوس شود.

### **مثال با tabindex="-1"**

```
<div id="message" tabindex="-1">
    Important Message
</div>

<button onclick="focusMessage()">
    Focus Message
</button>

<script>
    function focusMessage() {
        document.getElementById("message").focus();
    }
</script>
```

در این مثال:

- عنصر در ترتیب عادی Tab قرار نمی‌گیرد.
    
- با استفاده از JavaScript می‌توانیم فوکوس را روی آن قرار دهیم.
    

**نکته مهم:** از مقادیر مثبت `tabindex` تا حد امکان استفاده نکن؛ زیرا ممکن است ترتیب حرکت با صفحه‌کلید را پیچیده و غیرقابل‌پیش‌بینی کند. معمولاً `0` و `-1` انتخاب‌های مناسب‌تری هستند.

### **9.2. ویژگی draggable**

ویژگی `draggable` مشخص می‌کند که آیا یک عنصر می‌تواند با ماوس کشیده شود یا خیر.

این ویژگی برای پیاده‌سازی قابلیت Drag and Drop کاربرد دارد.

مقادیر:

- `true`: عنصر قابل کشیدن است.
    
- `false`: عنصر قابل کشیدن نیست.
    

### **مثال ساده**

```
<div draggable="true">
    Drag Me!
</div>
```

### **مثال با JavaScript**

```
<div
    id="box"
    draggable="true"
    ondragstart="dragStart(event)"
>
    Drag Me!
</div>

<script>
    function dragStart(event) {
        event.dataTransfer.setData(
            "text/plain",
            event.target.id
        );
    }
</script>
```

در این مثال:

- عنصر با `draggable="true"` قابل کشیدن شده است.
    
- رویداد `dragstart` هنگام شروع عملیات اجرا می‌شود.
    
- شناسه عنصر در `dataTransfer` قرار می‌گیرد.
    

برای ساخت یک سیستم کامل Drag and Drop، به رویدادهای دیگری مانند `dragover` و `drop` نیز نیاز داریم.

**نکته:** مقدار `draggable` یک ویژگی Enumerated Attribute است و برای فعال یا غیرفعال‌کردن آن باید از مقادیر `true` و `false` استفاده کنیم؛ صرف حضور ویژگی به معنی فعال‌بودن آن نیست.

### **9.3. ویژگی popover**

ویژگی `popover` به یک عنصر HTML قابلیت نمایش به‌صورت Popover می‌دهد.

Popover نوعی محتوای شناور است که می‌تواند روی محتوای صفحه نمایش داده شود.

این قابلیت برای موارد زیر کاربرد دارد:

- نمایش پیام‌های راهنما.
    
- نمایش اطلاعات تکمیلی.
    
- نمایش منوهای ساده.
    
- نمایش محتوای کمکی.
    

### **مثال ساده**

```
<button popovertarget="my-popover">
    Show Popover
</button>

<div id="my-popover" popover>
    <p>Hello! This is a popover.</p>
</div>
```

در این مثال:

- ویژگی `popover` عنصر `div` را به یک Popover تبدیل می‌کند.
    
- ویژگی `popovertarget` روی دکمه مشخص می‌کند که کدام Popover کنترل شود.
    
- با کلیک روی دکمه، Popover نمایش داده می‌شود.
    

### **انواع Popover**

مقادیر مهم ویژگی `popover` عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`auto`|Popover معمولی با مدیریت باز و بسته‌شدن توسط مرورگر|
|`manual`|باز و بسته‌شدن به‌صورت دستی و بدون رفتارهای خودکار Popoverهای معمولی|
|`hint`|برای محتوای راهنمایی و کمکی|

مثال:

```
<button popovertarget="help">
    Help
</button>

<div id="help" popover="hint">
    <p>Enter your username here.</p>
</div>
```

Popover API امکانات بیشتری مانند باز و بسته‌کردن با JavaScript و کنترل رفتار نمایش دارد که در مبحث HTML Popover API بررسی می‌شوند.

### **9.4. ویژگی inert**

ویژگی `inert` یک عنصر HTML و تمام محتوای داخلی آن را از تعامل کاربر خارج می‌کند.

وقتی یک عنصر `inert` باشد:

- کاربر نمی‌تواند روی عناصر داخلی آن کلیک کند.
    
- عناصر داخلی آن نمی‌توانند فوکوس صفحه‌کلید دریافت کنند.
    
- محتوای آن از دسترس تعاملات معمول خارج می‌شود.
    

### **مثال**

```
<div inert>
    <button>First Button</button>

    <input type="text" placeholder="Enter text">

    <a href="#">Example Link</a>
</div>
```

در این مثال، دکمه، ورودی و لینک داخل `div` در حالت عادی قابل تعامل نیستند.

### **مثال کاربردی با JavaScript**

```
<div id="content">
    <h2>Main Content</h2>

    <button>Click Me</button>
</div>

<button onclick="disableContent()">
    Disable Content
</button>

<button onclick="enableContent()">
    Enable Content
</button>

<script>
    const content = document.getElementById("content");

    function disableContent() {
        content.inert = true;
    }

    function enableContent() {
        content.inert = false;
    }
</script>
```

در این مثال:

- با کلیک روی `Disable Content` کل بخش از تعامل خارج می‌شود.
    
- با کلیک روی `Enable Content` دوباره قابل تعامل می‌شود.
    

### **تفاوت hidden و inert**

|ویژگی|hidden|inert|
|---|---|---|
|نمایش عنصر|مخفی|نمایش داده می‌شود|
|کلیک روی محتوا|در حالت عادی ممکن نیست|غیرفعال|
|فوکوس عناصر داخلی|در حالت عادی ممکن نیست|غیرفعال|
|فضای Layout|در حالت عادی حذف می‌شود|حفظ می‌شود|
|کاربرد|مخفی‌کردن محتوا|غیرفعال‌کردن تعامل|

## **10. سایر Global Attributes پرکاربرد**

علاوه بر ویژگی‌هایی که در این فصل بررسی کردیم، HTML ویژگی‌های عمومی دیگری نیز دارد.

در جدول زیر چند مورد مهم را مشاهده می‌کنی:

|Attribute|کاربرد|
|---|---|
|`accesskey`|تعریف کلید میانبر برای دسترسی به یک عنصر|
|`autocapitalize`|کنترل تبدیل خودکار حروف به حروف بزرگ در ورودی متن|
|`autofocus`|درخواست فوکوس خودکار روی عنصر هنگام بارگذاری|
|`class`|اختصاص یک یا چند کلاس به عنصر|
|`contenteditable`|قابل ویرایش‌کردن محتوای عنصر|
|`data-*`|ذخیره اطلاعات سفارشی روی عنصر|
|`dir`|تعیین جهت نوشتار|
|`draggable`|تعیین قابلیت کشیدن عنصر|
|`enterkeyhint`|پیشنهاد نوع عملکرد کلید Enter در صفحه‌کلید مجازی|
|`hidden`|مخفی‌کردن عنصر|
|`id`|اختصاص شناسه منحصربه‌فرد|
|`inert`|غیرفعال‌کردن تعامل با عنصر و محتوای داخلی آن|
|`inputmode`|پیشنهاد نوع صفحه‌کلید مجازی|
|`lang`|تعیین زبان محتوا|
|`nonce`|ارائه مقدار امنیتی برای سیاست‌های CSP|
|`popover`|تعریف عنصر Popover|
|`spellcheck`|کنترل بررسی املایی|
|`style`|تعریف استایل Inline|
|`tabindex`|کنترل ترتیب دریافت فوکوس|
|`title`|ارائه اطلاعات تکمیلی|
|`translate`|تعیین وضعیت ترجمه محتوا|

نکته: برخی ویژگی‌های عمومی جدیدتر، مانند `popover`، `inert` و `inputmode`، رفتارهای تخصصی‌تری دارند. همچنین بعضی ویژگی‌ها ممکن است در شرایط خاص محدودیت یا قواعد ویژه‌ای داشته باشند.

## **11. مثال عملی ترکیبی از Global Attributes**

در این مثال از چند ویژگی عمومی در یک صفحه استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>
    <meta charset="UTF-8">

    <title>HTML Global Attributes</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
        }

        .card {
            background-color: lightgray;
            padding: 20px;
            margin-bottom: 15px;
            border-radius: 8px;
        }

        #featured {
            background-color: lightblue;
        }

        [hidden] {
            display: none;
        }
    </style>
</head>

<body>

    <h1 id="main-title" title="Main Heading">
        آموزش ویژگی‌های عمومی HTML
    </h1>

    <div
        class="card"
        id="featured"
        data-category="HTML"
        data-level="beginner"
    >
        <h2>HTML Global Attributes</h2>

        <p contenteditable="true">
            این متن قابل ویرایش است.
        </p>

        <p translate="no">
            JavaScript
        </p>
    </div>

    <label for="username">
        نام کاربری:
    </label>

    <input
        type="text"
        id="username"
        spellcheck="false"
    >

    <p id="message" hidden>
        این پیام در ابتدا مخفی است.
    </p>

    <button onclick="showMessage()">
        نمایش پیام
    </button>

    <button popovertarget="help">
        راهنما
    </button>

    <div id="help" popover>
        <p>این یک پیام راهنما است.</p>
    </div>

    <script>
        function showMessage() {
            const message = document.getElementById("message");

            message.hidden = false;
        }

        const card = document.getElementById("featured");

        console.log(card.dataset.category);
        console.log(card.dataset.level);
    </script>

</body>
</html>
```

### **بررسی مثال**

|Attribute|محل استفاده|عملکرد|
|---|---|---|
|`lang`|`<html>`|تعیین زبان صفحه|
|`dir`|`<html>`|تعیین جهت نوشتار|
|`id`|عناصر مختلف|شناسایی عناصر|
|`class`|`div`|گروه‌بندی و استایل‌دهی|
|`title`|`h1`|ارائه توضیح تکمیلی|
|`data-*`|`div`|ذخیره اطلاعات سفارشی|
|`contenteditable`|`p`|امکان ویرایش متن|
|`translate`|`p`|جلوگیری از ترجمه عبارت|
|`spellcheck`|`input`|غیرفعال‌کردن بررسی املایی|
|`hidden`|`p`|مخفی‌کردن پیام|
|`popover`|`div`|تعریف محتوای شناور|

## **12. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از hidden برای اطلاعات محرمانه**

روش نادرست:

```
<div hidden>
    Password: 123456
</div>
```

ویژگی `hidden` اطلاعات را از Source Code حذف نمی‌کند.

راهکار: اطلاعات محرمانه را فقط در سمت سرور و در محل امن نگهداری کن.

### **اشتباه 2: تصور ذخیره‌شدن خودکار محتوای contenteditable**

```
<p contenteditable="true">
    Editable Text
</p>
```

ویرایش این متن به معنی ذخیره‌شدن دائمی آن نیست.

راهکار: برای ذخیره‌سازی از JavaScript و یک روش ذخیره‌سازی مناسب مانند API سرور یا Local Storage استفاده کن.

### **اشتباه 3: استفاده از data-* برای اطلاعات محرمانه**

```
<div data-password="123456">
    User
</div>
```

این اطلاعات در HTML قابل مشاهده هستند.

راهکار: `data-*` را فقط برای اطلاعات غیرمحرمانه و موردنیاز رابط کاربری استفاده کن.

### **اشتباه 4: اشتباه‌گرفتن dir و text-align**

```
<p dir="rtl">
    Hello World
</p>
```

`dir="rtl"` جهت نوشتار را مشخص می‌کند، نه صرفاً تراز متن را.

برای تعیین محل قرارگیری متن از `text-align` استفاده کن.

### **اشتباه 5: استفاده نادرست از spellcheck**

```
<input type="text" spellcheck="true">
```

برای فیلدهایی مانند نام کاربری، شناسه یا کد، بررسی املایی معمولاً کاربردی نیست.

راهکار:

```
<input type="text" spellcheck="false">
```

### **اشتباه 6: تصور اینکه hidden و inert یکسان هستند**

```
<div hidden>
    Content
</div>

<div inert>
    Content
</div>
```

عنصر اول مخفی است، اما عنصر دوم نمایش داده می‌شود و تعامل با آن غیرفعال است.

### **اشتباه 7: فراموش‌کردن data- در نام ویژگی سفارشی**

روش نادرست:

```
<div color="red">
    Apple
</div>
```

روش مناسب برای ذخیره اطلاعات سفارشی:

```
<div data-color="red">
    Apple
</div>
```

### **اشتباه 8: استفاده از مقدار نادرست برای Boolean Attribute**

برای ویژگی‌هایی مانند `hidden` نیازی به نوشتن `hidden="false"` نیست.

این کد:

```
<div hidden="false">
    Content
</div>
```

همچنان عنصر را مخفی می‌کند؛ زیرا ویژگی `hidden` حضور دارد.

برای نمایش مجدد عنصر، ویژگی را حذف کن یا از JavaScript استفاده کن:

```
element.hidden = false;
```

## **13. نکات کلیدی (Key Notes)**

- Global Attributes ویژگی‌هایی هستند که می‌توان روی عناصر مختلف HTML استفاده کرد.
    
- ویژگی‌های عمومی با ویژگی‌های اختصاصی عناصر متفاوت هستند.
    
- `hidden` برای مخفی‌کردن عنصر استفاده می‌شود.
    
- `data-*` برای ذخیره اطلاعات سفارشی و غیرمحرمانه کاربرد دارد.
    
- برای خواندن اطلاعات `data-*` در JavaScript از `dataset` استفاده می‌کنیم.
    
- مقادیر `dataset` به‌صورت String هستند.
    
- `contenteditable` امکان ویرایش مستقیم محتوا در صفحه را فراهم می‌کند.
    
- تغییرات `contenteditable` به‌صورت خودکار ذخیره نمی‌شوند.
    
- `spellcheck` بررسی املایی را کنترل می‌کند.
    
- `translate="no"` برای مشخص‌کردن محتوای غیرقابل‌ترجمه استفاده می‌شود.
    
- `dir="ltr"` جهت چپ به راست را مشخص می‌کند.
    
- `dir="rtl"` جهت راست به چپ را مشخص می‌کند.
    
- `dir="auto"` جهت متن را به‌صورت خودکار تشخیص می‌دهد.
    
- `tabindex` ترتیب دریافت فوکوس با صفحه‌کلید را کنترل می‌کند.
    
- `draggable` قابلیت کشیدن عنصر را مشخص می‌کند.
    
- `popover` برای ایجاد محتوای شناور کاربرد دارد.
    
- `inert` تعامل با عنصر و محتوای داخلی آن را غیرفعال می‌کند.
    
- ویژگی `hidden` نباید برای پنهان‌کردن اطلاعات محرمانه استفاده شود.
    
- `dir` و `text-align` کاربرد یکسانی ندارند.
    

## **14. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Global Attributes|ویژگی‌های عمومی HTML|
|Element-specific Attributes|ویژگی‌های اختصاصی عناصر|
|Boolean Attribute|ویژگی بولی|
|Hidden|مخفی|
|Custom Data|داده سفارشی|
|Data Attributes|ویژگی‌های داده‌ای|
|Dataset|رابط JavaScript برای دسترسی به data-*|
|Contenteditable|قابلیت ویرایش محتوا|
|Spellcheck|بررسی املایی|
|Translate|ترجمه|
|Text Direction|جهت نوشتار|
|LTR|چپ به راست|
|RTL|راست به چپ|
|Keyboard Focus|فوکوس صفحه‌کلید|
|Tab Order|ترتیب حرکت با Tab|
|Draggable|قابل کشیدن|
|Drag and Drop|کشیدن و رهاکردن|
|Popover|محتوای شناور|
|Inert|غیرفعال از نظر تعامل|
|Local Storage|فضای ذخیره‌سازی محلی مرورگر|
|XSS|نوعی آسیب‌پذیری تزریق اسکریپت|
|Accessibility|دسترس‌پذیری|
|Enumerated Attribute|ویژگی دارای مقادیر مشخص|
|DOM|مدل شیءگرای سند|
|Attribute|ویژگی عنصر HTML|

## **15. تمرین‌ها (Exercises)**

### **تمرین 1**

یک صفحه HTML بساز که شامل 3 پاراگراف باشد. پاراگراف دوم را با ویژگی `hidden` مخفی کن.

### **تمرین 2**

یک دکمه ایجاد کن که با کلیک روی آن، یک عنصر مخفی نمایش داده شود.

### **تمرین 3**

یک عنصر `div` ایجاد کن و اطلاعات زیر را با `data-*` داخل آن ذخیره کن:

- نام محصول: Laptop
    
- قیمت: 1500
    
- رنگ: Black
    

سپس با JavaScript اطلاعات را در Console نمایش بده.

### **تمرین 4**

یک لیست شامل 3 میوه ایجاد کن. برای هر میوه یک `data-color` تعریف کن و با کلیک روی هر میوه، رنگ آن را نمایش بده.

### **تمرین 5**

یک پاراگراف ایجاد کن که با استفاده از `contenteditable` قابل ویرایش باشد.

### **تمرین 6**

یک ویرایشگر متن ساده ایجاد کن که محتوای آن با Local Storage ذخیره و بازیابی شود.

### **تمرین 7**

یک `textarea` ایجاد کن که بررسی املایی آن فعال باشد و یک Input ایجاد کن که بررسی املایی آن غیرفعال باشد.

### **تمرین 8**

یک صفحه HTML با زبان فارسی طراحی کن و جهت کلی صفحه را با `dir="rtl"` مشخص کن.

### **تمرین 9**

در یک صفحه فارسی، یک پاراگراف انگلیسی ایجاد کن که جهت آن با `dir="ltr"` تنظیم شده باشد.

### **تمرین 10**

یک صفحه شامل متن انگلیسی و عبارت `JavaScript` بساز و با استفاده از `translate="no"` از ترجمه عبارت JavaScript جلوگیری کن.

### **تمرین 11**

یک عنصر `div` ایجاد کن که با استفاده از `tabindex="0"` بتوان با صفحه‌کلید روی آن فوکوس کرد.

### **تمرین 12**

یک عنصر قابل کشیدن ایجاد کن و با استفاده از `dragstart` شناسه آن را در `dataTransfer` ذخیره کن.

### **تمرین 13**

یک Popover ساده با یک دکمه بساز که با کلیک روی دکمه باز شود.

### **تمرین 14**

یک بخش شامل چند عنصر تعاملی بساز و با استفاده از `inert` تمام تعاملات آن را غیرفعال کن. سپس با JavaScript دوباره آن را فعال کن.

### **تمرین 15**

یک صفحه HTML طراحی کن که حداقل از 8 ویژگی عمومی مختلف استفاده کند. عملکرد هر ویژگی را در یک توضیح کوتاه مشخص کن.

## **16. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<p>First Paragraph</p>

<p hidden>Second Paragraph</p>

<p>Third Paragraph</p>
```

### **پاسخ تمرین 2**

```
<p id="message" hidden>
    Hello World!
</p>

<button onclick="showMessage()">
    Show Message
</button>

<script>
    function showMessage() {
        document.getElementById("message").hidden = false;
    }
</script>
```

### **پاسخ تمرین 3**

```
<div
    id="product"
    data-name="Laptop"
    data-price="1500"
    data-color="Black"
>
    Laptop
</div>

<script>
    const product = document.getElementById("product");

    console.log(product.dataset.name);
    console.log(product.dataset.price);
    console.log(product.dataset.color);
</script>
```

### **پاسخ تمرین 4**

```
<ul>
    <li data-color="red" onclick="showColor(this)">
        Apple
    </li>

    <li data-color="yellow" onclick="showColor(this)">
        Banana
    </li>

    <li data-color="orange" onclick="showColor(this)">
        Orange
    </li>
</ul>

<p id="result"></p>

<script>
    function showColor(fruit) {
        const result = document.getElementById("result");

        result.textContent =
            fruit.textContent + " is " + fruit.dataset.color;
    }
</script>
```

### **پاسخ تمرین 5**

```
<p contenteditable="true">
    You can edit this paragraph.
</p>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html>
<head>
    <title>Simple Editor</title>
</head>
<body>

    <h1>Text Editor</h1>

    <div id="editor" contenteditable="true">
        Write something here.
    </div>

    <button onclick="saveContent()">
        Save
    </button>

    <button onclick="loadContent()">
        Load
    </button>

    <script>
        const editor = document.getElementById("editor");

        function saveContent() {
            localStorage.setItem(
                "editorContent",
                editor.textContent
            );
        }

        function loadContent() {
            const savedContent =
                localStorage.getItem("editorContent");

            if (savedContent !== null) {
                editor.textContent = savedContent;
            }
        }
    </script>

</body>
</html>
```

در این پاسخ از `textContent` استفاده شده است تا محتوای بازیابی‌شده به‌عنوان متن نمایش داده شود، نه HTML اجرایی.

### **پاسخ تمرین 7**

```
<label for="comment">
    Comment:
</label>

<textarea
    id="comment"
    spellcheck="true"
></textarea>

<label for="username">
    Username:
</label>

<input
    type="text"
    id="username"
    spellcheck="false"
>
```

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه فارسی</title>
</head>
<body>

    <h1>آموزش HTML</h1>

    <p>
        به آموزش HTML خوش آمدید.
    </p>

</body>
</html>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>صفحه دو زبانه</title>
</head>
<body>

    <h1>آموزش برنامه‌نویسی</h1>

    <p>
        این یک متن فارسی است.
    </p>

    <p dir="ltr">
        This is an English paragraph.
    </p>

</body>
</html>
```

### **پاسخ تمرین 10**

```
<p>
    برای برنامه‌نویسی از
    <span translate="no">JavaScript</span>
    استفاده می‌کنیم.
</p>
```

### **پاسخ تمرین 11**

```
<div tabindex="0">
    Focusable Content
</div>
```

با فشردن کلید Tab می‌توان به این عنصر فوکوس داد.

### **پاسخ تمرین 12**

```
<div
    id="box"
    draggable="true"
    ondragstart="dragStart(event)"
>
    Drag Me
</div>

<script>
    function dragStart(event) {
        event.dataTransfer.setData(
            "text/plain",
            event.target.id
        );
    }
</script>
```

### **پاسخ تمرین 13**

```
<button popovertarget="my-popover">
    Open Popover
</button>

<div id="my-popover" popover>
    <h2>Help</h2>
    <p>This is a popover message.</p>
</div>
```

### **پاسخ تمرین 14**

```
<div id="content">
    <h2>Main Content</h2>

    <button>
        Click Me
    </button>
</div>

<button onclick="disableContent()">
    Disable
</button>

<button onclick="enableContent()">
    Enable
</button>

<script>
    const content = document.getElementById("content");

    function disableContent() {
        content.inert = true;
    }

    function enableContent() {
        content.inert = false;
    }
</script>
```

### **پاسخ تمرین 15**

```
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">

    <title>Global Attributes</title>

    <style>
        .card {
            padding: 20px;
            background-color: lightgray;
        }
    </style>
</head>
<body>

    <h1 id="title" title="Main Title">
        ویژگی‌های عمومی HTML
    </h1>

    <div
        class="card"
        data-category="HTML"
        contenteditable="true"
    >
        این متن قابل ویرایش است.
    </div>

    <p translate="no">
        JavaScript
    </p>

    <textarea spellcheck="true">
        Write something here.
    </textarea>

    <p id="message" hidden>
        Hidden Message
    </p>

    <button onclick="showMessage()">
        Show Message
    </button>

    <script>
        function showMessage() {
            document.getElementById("message").hidden = false;
        }
    </script>

</body>
</html>
```

## **17. مینی پروژه (Mini Project)**

### **طراحی یک پنل یادداشت‌برداری با Global Attributes**

یک صفحه وب طراحی کن که کاربر بتواند در آن یادداشت ایجاد کند، متن را ویرایش کند و اطلاعات را به‌صورت محلی ذخیره کند.

**الزامات پروژه:**

1. زبان صفحه را با `lang` مشخص کن.
    
2. جهت صفحه را با `dir` تنظیم کن.
    
3. یک Header با `id` اختصاصی بساز.
    
4. برای بخش‌های مختلف از `class` استفاده کن.
    
5. یک ویرایشگر متن با `contenteditable` ایجاد کن.
    
6. بررسی املایی را برای محتوای متنی فعال کن.
    
7. یک دکمه برای ذخیره محتوا ایجاد کن.
    
8. محتوا را با Local Storage ذخیره کن.
    
9. برای یادداشت‌ها از ویژگی‌های `data-*` استفاده کن.
    
10. یک بخش راهنما با `popover` بساز.
    
11. یک پیام موفقیت با `hidden` در ابتدا مخفی کن.
    
12. پس از ذخیره یادداشت، پیام موفقیت را نمایش بده.
    
13. از `translate="no"` برای نام‌های فنی که نباید ترجمه شوند استفاده کن.
    
14. یک بخش غیرفعال ایجاد کن که با `inert` تعامل با آن متوقف شود.
    
15. امکان فعال‌سازی مجدد بخش غیرفعال را فراهم کن.
    

**هدف پروژه:** تمرین استفاده هم‌زمان از Global Attributes، JavaScript، DOM و Local Storage در یک رابط کاربری ساده.

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. Global Attributes در HTML چیست؟
    
2. تفاوت Global Attributes و Element-specific Attributes چیست؟
    
3. آیا تمام ویژگی‌های عمومی روی همه عناصر دقیقاً رفتار یکسانی دارند؟
    
4. ویژگی `hidden` چه کاربردی دارد؟
    
5. تفاوت `hidden` و `display: none` چیست؟
    
6. چرا نباید از `hidden` برای اطلاعات محرمانه استفاده کرد؟
    
7. ویژگی‌های `data-*` چه کاربردی دارند؟
    
8. نام ویژگی‌های سفارشی باید با چه پیشوندی شروع شود؟
    
9. چگونه با JavaScript به مقدار `data-*` دسترسی پیدا می‌کنیم؟
    
10. تفاوت `data-user-name` و `dataset.userName` چیست؟
    
11. مقادیر `dataset` از چه نوع داده‌ای هستند؟
    
12. ویژگی `contenteditable` چه کاری انجام می‌دهد؟
    
13. مقادیر مهم `contenteditable` کدام‌اند؟
    
14. آیا تغییرات contenteditable به‌صورت خودکار ذخیره می‌شوند؟
    
15. ویژگی `spellcheck` چه کاربردی دارد؟
    
16. تفاوت `spellcheck="true"` و `spellcheck="false"` چیست؟
    
17. ویژگی `translate` چه کاربردی دارد؟
    
18. تفاوت `translate="yes"` و `translate="no"` چیست؟
    
19. ویژگی `dir` چه کاربردی دارد؟
    
20. تفاوت `ltr`، `rtl` و `auto` چیست؟
    
21. تفاوت `dir` و `text-align` چیست؟
    
22. ویژگی `tabindex` چه کاربردی دارد؟
    
23. تفاوت `tabindex="0"` و `tabindex="-1"` چیست؟
    
24. ویژگی `draggable` چه کاری انجام می‌دهد؟
    
25. تفاوت `hidden` و `inert` چیست؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با ویژگی‌های عمومی HTML و کاربرد آن‌ها آشنا شدیم.

مهم‌ترین مفاهیم:

- **Global Attributes:** ویژگی‌هایی که می‌توان روی عناصر مختلف HTML استفاده کرد.
    
- **hidden:** مخفی‌کردن یک عنصر بدون حذف آن از کد HTML.
    
- **data-*: ** ذخیره اطلاعات سفارشی روی عناصر HTML.
    
- **dataset:** دسترسی به داده‌های سفارشی با JavaScript.
    
- **contenteditable:** امکان ویرایش مستقیم محتوای صفحه.
    
- **spellcheck:** کنترل بررسی املایی.
    
- **translate:** مشخص‌کردن قابلیت ترجمه محتوا.
    
- **dir:** تعیین جهت نوشتار.
    
- **tabindex:** کنترل ترتیب فوکوس با صفحه‌کلید.
    
- **draggable:** فعال‌کردن قابلیت کشیدن عنصر.
    
- **popover:** ایجاد محتوای شناور.
    
- **inert:** غیرفعال‌کردن تعامل با یک عنصر و محتوای داخلی آن.
    

ویژگی‌های عمومی یکی از بخش‌های مهم HTML هستند؛ زیرا امکان کنترل رفتار، دسترس‌پذیری، نمایش و تعامل عناصر را فراهم می‌کنند. یادگیری آن‌ها پایه مناسبی برای ورود به مباحث JavaScript، DOM و توسعه رابط کاربری است.

---