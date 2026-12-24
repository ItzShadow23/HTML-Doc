# **فصل 40 - HTML Classes**

## **ویژگی Class در HTML**

## **1. مقدمه**

ویژگی `class` یکی از مهم‌ترین ویژگی‌های HTML است که برای گروه‌بندی عناصر و شناسایی آن‌ها استفاده می‌شود.

با استفاده از `class` می‌توانیم یک نام مشترک به چند عنصر HTML اختصاص دهیم و سپس با استفاده از CSS یا JavaScript به تمام آن عناصر دسترسی پیدا کنیم.

برای مثال، فرض کن در یک صفحه وب چندین کارت آموزشی داریم. می‌خواهیم تمام کارت‌ها پس‌زمینه یکسان، فاصله داخلی یکسان و کادر مشابهی داشته باشند.

به‌جای اینکه برای هر عنصر به‌صورت جداگانه استایل تعریف کنیم، می‌توانیم یک Class مشترک ایجاد کنیم.

### **مثال ساده**

```
<style>
    .city {
        background-color: lightblue;
        color: darkblue;
        padding: 20px;
        margin: 10px;
    }
</style>

<div class="city">
    <h2>London</h2>
    <p>London is the capital of England.</p>
</div>

<div class="city">
    <h2>Oslo</h2>
    <p>Oslo is the capital of Norway.</p>
</div>

<div class="city">
    <h2>Rome</h2>
    <p>Rome is the capital of Italy.</p>
</div>
```

در این مثال:

- یک Class با نام `city` تعریف کرده‌ایم.
    
- این Class به 3 عنصر `<div>` اختصاص داده شده است.
    
- تمام عناصر دارای این Class، استایل مشترکی دریافت می‌کنند.
    
- با تغییر CSS مربوط به `.city`، ظاهر هر 3 عنصر تغییر می‌کند.
    

## **2. ویژگی Class چیست؟**

ویژگی `class` یک Global Attribute در HTML است؛ یعنی می‌توان آن را روی بیشتر عناصر HTML استفاده کرد.

از Class برای موارد زیر استفاده می‌شود:

- گروه‌بندی عناصر مشابه.
    
- اعمال استایل مشترک با CSS.
    
- انتخاب عناصر با JavaScript.
    
- شناسایی گروهی از عناصر در DOM.
    
- مدیریت ظاهر و رفتار عناصر در پروژه‌های بزرگ.
    

### **Syntax**

```
<element class="classname">
    Content
</element>
```

در این ساختار:

- `element`: نام عنصر HTML.
    
- `class`: ویژگی تعیین‌کننده کلاس.
    
- `classname`: نام کلاس موردنظر.
    
- `Content`: محتوای داخل عنصر.
    

### **مثال**

```
<p class="intro">
    This is an introduction paragraph.
</p>

<h2 class="intro">
    Introduction
</h2>
```

در این مثال، یک Class با نام `intro` به دو عنصر متفاوت اختصاص داده شده است.

نکته مهم: نام Class به نوع عنصر وابسته نیست. می‌توان یک Class را به عناصر مختلف مانند `<p>`، `<div>`، `<h2>` و `<span>` اختصاص داد.

## **3. استفاده از Class در CSS**

یکی از مهم‌ترین کاربردهای Class، انتخاب عناصر برای استایل‌دهی با CSS است.

برای انتخاب یک Class در CSS از علامت نقطه (`.`) قبل از نام کلاس استفاده می‌کنیم.

### **Syntax در CSS**

```
.classname {
    property: value;
}
```

برای مثال:

```
<style>
    .highlight {
        color: red;
        font-weight: bold;
    }
</style>

<p class="highlight">
    This is an important message.
</p>

<span class="highlight">
    Important Text
</span>
```

در این مثال:

- `.highlight` یک Class Selector است.
    
- هر عنصری که Class برابر با `highlight` داشته باشد، استایل مشخص‌شده را دریافت می‌کند.
    
- فرقی نمی‌کند عنصر از نوع Paragraph باشد یا Span.
    

### **تفاوت Class در HTML و CSS**

در HTML نام کلاس بدون نقطه نوشته می‌شود:

```
<p class="highlight">Hello World</p>
```

اما در CSS برای انتخاب آن از نقطه استفاده می‌کنیم:

```
.highlight {
    color: red;
}
```

این تفاوت را همیشه به خاطر داشته باش:

|محل استفاده|نحوه نوشتن|
|---|---|
|HTML|`class="highlight"`|
|CSS|`.highlight`|
|JavaScript|`getElementsByClassName("highlight")`|

## **4. استفاده از یک Class برای چند عنصر**

یکی از مهم‌ترین قابلیت‌های Class این است که می‌توان یک نام کلاس را به چند عنصر مختلف اختصاص داد.

در این حالت، تمام عناصر دارای آن Class می‌توانند استایل مشترکی دریافت کنند.

### **مثال**

```
<style>
    .city {
        background-color: tomato;
        color: white;
        border: 2px solid black;
        margin: 20px;
        padding: 20px;
    }
</style>

<div class="city">
    <h2>London</h2>
    <p>London is the capital of England.</p>
</div>

<div class="city">
    <h2>Paris</h2>
    <p>Paris is the capital of France.</p>
</div>

<div class="city">
    <h2>Tokyo</h2>
    <p>Tokyo is the capital of Japan.</p>
</div>
```

در این مثال:

- هر 3 عنصر `<div>` دارای Class یکسانی به نام `city` هستند.
    
- استایل `.city` روی هر 3 عنصر اعمال می‌شود.
    
- تغییر استایل این Class روی تمام عناصر عضو آن تأثیر می‌گذارد.
    

### **نکته مهم**

Class به یک عنصر خاص محدود نیست. می‌توانیم یک Class را به تعداد زیادی عنصر اختصاص دهیم.

برای مثال:

```
<p class="highlight">First Paragraph</p>
<p class="highlight">Second Paragraph</p>
<p class="highlight">Third Paragraph</p>
```

هر 3 پاراگراف عضو کلاس `highlight` هستند.

## **5. استفاده از Class در عناصر مختلف**

یک Class می‌تواند به عناصر HTML با نوع‌های متفاوت اختصاص داده شود.

برای مثال، می‌توانیم یک Class به نام `note` ایجاد کنیم و آن را هم به Heading و هم به Paragraph اختصاص دهیم.

### **مثال**

```
<style>
    .note {
        color: red;
        font-size: 20px;
        font-weight: bold;
    }
</style>

<h1>
    My <span class="note">Important</span> Heading
</h1>

<p>
    This is some <span class="note">important</span> text.
</p>

<p class="note">
    This entire paragraph is important.
</p>
```

در این مثال:

- دو عنصر `<span>` دارای Class یکسان هستند.
    
- یک عنصر `<p>` نیز همان Class را دارد.
    
- تمام این عناصر استایل `.note` را دریافت می‌کنند.
    

**نتیجه:** Class به نوع عنصر وابسته نیست و می‌تواند برای گروه‌بندی عناصر متفاوت استفاده شود.

## **6. استفاده از چند Class برای یک عنصر**

در HTML می‌توانیم به یک عنصر بیش از یک Class اختصاص دهیم.

برای این کار، نام کلاس‌ها را با فاصله (Space) از یکدیگر جدا می‌کنیم.

### **Syntax**

```
<element class="class1 class2 class3">
    Content
</element>
```

در این ساختار، عنصر عضو هر 3 کلاس است.

### **مثال ساده**

```
<style>
    .city {
        background-color: tomato;
        color: white;
        padding: 10px;
    }

    .main {
        text-align: center;
        font-size: 30px;
    }
</style>

<h2 class="city main">London</h2>

<h2 class="city">Paris</h2>

<h2 class="city">Tokyo</h2>
```

در این مثال:

**عنصر London:**

- عضو Class به نام `city` است.
    
- عضو Class به نام `main` نیز هست.
    
- بنابراین استایل هر دو کلاس را دریافت می‌کند.
    

**عناصر Paris و Tokyo:**

- فقط عضو Class به نام `city` هستند.
    
- فقط استایل مربوط به `.city` روی آن‌ها اعمال می‌شود.
    

### **مثال کاربردی‌تر**

فرض کن می‌خواهیم چند دکمه با ظاهر پایه یکسان داشته باشیم، اما رنگ آن‌ها متفاوت باشد.

```
<style>
    .btn {
        padding: 10px 20px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
    }

    .primary {
        background-color: blue;
        color: white;
    }

    .success {
        background-color: green;
        color: white;
    }

    .danger {
        background-color: red;
        color: white;
    }
</style>

<button class="btn primary">Submit</button>

<button class="btn success">Success</button>

<button class="btn danger">Delete</button>
```

در این مثال:

- `.btn` ظاهر مشترک دکمه‌ها را مشخص می‌کند.
    
- `.primary` رنگ دکمه اول را تعیین می‌کند.
    
- `.success` رنگ دکمه دوم را تعیین می‌کند.
    
- `.danger` رنگ دکمه سوم را تعیین می‌کند.
    

این روش باعث می‌شود کد CSS قابل‌استفاده مجدد (Reusable) و منظم‌تری داشته باشیم.

### **نکته مهم درباره فاصله**

در مقدار ویژگی `class`، فاصله برای جداکردن نام کلاس‌ها استفاده می‌شود.

مثال صحیح:

```
<div class="card featured">
    Content
</div>
```

مثال نادرست برای تعریف دو کلاس:

```
<div class="card, featured">
    Content
</div>
```

در مثال دوم، کل مقدار `card, featured` به‌عنوان یک نام کلاس در نظر گرفته می‌شود، نه دو Class مجزا.

## **7. تفاوت Class و ID**

یکی از موضوعات مهم در HTML، شناخت تفاوت `class` و `id` است.

هر دو ویژگی برای شناسایی عناصر و دسترسی به آن‌ها از طریق CSS و JavaScript استفاده می‌شوند، اما کاربرد آن‌ها یکسان نیست.

### **مثال Class**

```
<div class="card">Card 1</div>

<div class="card">Card 2</div>

<div class="card">Card 3</div>
```

یک Class می‌تواند به چندین عنصر اختصاص داده شود.

### **مثال ID**

```
<div id="main-content">
    Main Content
</div>
```

ویژگی `id` برای شناسایی یک عنصر مشخص در سند استفاده می‌شود و مقدار آن باید در همان سند یکتا باشد.

### **مقایسه**

|ویژگی|Class|ID|
|---|---|---|
|هدف|گروه‌بندی عناصر|شناسایی یک عنصر مشخص|
|استفاده تکراری|بله|مقدار باید یکتا باشد|
|CSS Selector|`.`|`#`|
|JavaScript|`getElementsByClassName()`|`getElementById()`|
|اختصاص به چند عنصر|مجاز|از نظر استاندارد نباید تکرار شود|
|کاربرد رایج|استایل مشترک|هدف‌گیری یک عنصر خاص|

### **مثال ترکیبی**

```
<style>
    .card {
        background-color: lightgray;
        padding: 20px;
        margin: 10px;
    }

    #featured {
        border: 3px solid red;
    }
</style>

<div class="card">
    <h2>HTML</h2>
</div>

<div class="card" id="featured">
    <h2>CSS</h2>
</div>

<div class="card">
    <h2>JavaScript</h2>
</div>
```

در این مثال:

- هر 3 کارت دارای Class یکسان هستند.
    
- فقط کارت دوم دارای ID به نام `featured` است.
    
- تمام کارت‌ها استایل مشترک `.card` را دریافت می‌کنند.
    
- کارت دوم علاوه بر آن، استایل اختصاصی `#featured` را نیز دریافت می‌کند.
    

نکته: در CSS، Selector مربوط به ID معمولاً Specificity بیشتری از Class Selector دارد. بنابراین در صورت برخورد قوانین CSS، این موضوع می‌تواند در تعیین استایل نهایی تأثیرگذار باشد.

## **8. حساسیت به حروف بزرگ و کوچک در نام Class**

نام Class به حروف بزرگ و کوچک حساس است (Case-sensitive).

یعنی نام‌های زیر با یکدیگر متفاوت هستند:

```
<div class="city">London</div>

<div class="City">Paris</div>

<div class="CITY">Tokyo</div>
```

اگر CSS زیر را تعریف کنیم:

```
.city {
    color: red;
}
```

فقط عنصری که Class آن دقیقاً `city` است، این استایل را دریافت می‌کند.

### **مثال**

```
<style>
    .city {
        color: red;
    }
</style>

<p class="city">London</p>

<p class="City">Paris</p>
```

در این مثال:

- متن London قرمز می‌شود.
    
- متن Paris استایل `.city` را دریافت نمی‌کند.
    

**نکته پیشنهادی:** برای جلوگیری از اشتباه، بهتر است نام Classها را با حروف کوچک و به‌صورت یکدست بنویسی.

## **9. استفاده از Class در JavaScript**

ویژگی `class` فقط برای CSS نیست؛ بلکه JavaScript نیز می‌تواند از آن برای پیدا کردن و تغییر عناصر HTML استفاده کند.

یکی از متدهای معرفی‌شده در W3Schools، متد زیر است:

```
document.getElementsByClassName("classname");
```

این متد تمام عناصر دارای Class مشخص را پیدا می‌کند و یک مجموعه زنده از عناصر (Live HTMLCollection) برمی‌گرداند.

### **مثال ساده**

```
<p class="city">London</p>

<p class="city">Paris</p>

<p class="city">Tokyo</p>

<script>
    const cities = document.getElementsByClassName("city");

    console.log(cities);
</script>
```

در این مثال، تمام عناصر دارای Class به نام `city` انتخاب می‌شوند.

### **تغییر استایل عناصر با JavaScript**

فرض کن می‌خواهیم رنگ تمام عناصر دارای Class به نام `city` را تغییر دهیم.

```
<p class="city">London</p>

<p class="city">Paris</p>

<p class="city">Tokyo</p>

<script>
    const cities = document.getElementsByClassName("city");

    for (let i = 0; i < cities.length; i++) {
        cities[i].style.color = "red";
    }
</script>
```

در این مثال:

1. تمام عناصر دارای Class به نام `city` انتخاب می‌شوند.
    
2. با استفاده از حلقه `for` روی عناصر حرکت می‌کنیم.
    
3. رنگ متن هر عنصر به قرمز تغییر می‌کند.
    

### **مخفی‌کردن تمام عناصر دارای یک Class**

```
<style>
    .city {
        background-color: lightblue;
        padding: 15px;
        margin: 10px;
    }
</style>

<div class="city">London</div>

<div class="city">Paris</div>

<div class="city">Tokyo</div>

<button onclick="hideCities()">Hide Cities</button>

<script>
    function hideCities() {
        const cities = document.getElementsByClassName("city");

        for (let i = 0; i < cities.length; i++) {
            cities[i].style.display = "none";
        }
    }
</script>
```

با کلیک روی دکمه، تمام عناصر دارای Class به نام `city` مخفی می‌شوند.

### **استفاده از querySelectorAll**

روش دیگری برای انتخاب عناصر دارای یک Class، استفاده از `querySelectorAll()` است.

```
<p class="highlight">First</p>

<p class="highlight">Second</p>

<p class="highlight">Third</p>

<script>
    const elements = document.querySelectorAll(".highlight");

    elements.forEach(function(element) {
        element.style.color = "blue";
    });
</script>
```

تفاوت مهم:

|متد|خروجی|
|---|---|
|`getElementsByClassName()`|Live HTMLCollection|
|`querySelectorAll()`|Static NodeList|

هر دو روش برای انتخاب چند عنصر مناسب هستند، اما رفتار مجموعه‌ای که برمی‌گردانند متفاوت است.

## **10. مدیریت Classها با JavaScript**

علاوه بر انتخاب عناصر، می‌توانیم با JavaScript کلاس‌های یک عنصر را اضافه، حذف یا بررسی کنیم.

برای این کار از ویژگی `classList` استفاده می‌شود.

### **10.1. افزودن Class با add()**

متد `add()` یک یا چند Class را به عنصر اضافه می‌کند.

```
<div id="box">
    Hello World
</div>

<script>
    const box = document.getElementById("box");

    box.classList.add("active");
</script>
```

می‌توان چند کلاس را هم‌زمان اضافه کرد:

```
box.classList.add("active", "highlight", "visible");
```

### **10.2. حذف Class با remove()**

متد `remove()` یک یا چند Class را حذف می‌کند.

```
box.classList.remove("active");
```

حذف چند کلاس:

```
box.classList.remove("active", "highlight");
```

### **10.3. تغییر وضعیت Class با toggle()**

متد `toggle()` یک Class را در صورت نبودن اضافه و در صورت وجود داشتن حذف می‌کند.

```
<style>
    .active {
        background-color: lightgreen;
        color: darkgreen;
    }
</style>

<div id="box">
    Hello World
</div>

<button onclick="toggleActive()">
    Toggle Class
</button>

<script>
    function toggleActive() {
        const box = document.getElementById("box");

        box.classList.toggle("active");
    }
</script>
```

با هر بار کلیک روی دکمه، کلاس `active` اضافه یا حذف می‌شود.

### **10.4. بررسی وجود Class با contains()**

متد `contains()` بررسی می‌کند که آیا عنصر دارای یک Class مشخص است یا خیر.

```
const box = document.getElementById("box");

if (box.classList.contains("active")) {
    console.log("The element is active.");
} else {
    console.log("The element is not active.");
}
```

### **10.5. جایگزینی Class با replace()**

متد `replace()` یک Class را با Class دیگری جایگزین می‌کند.

```
box.classList.replace("active", "inactive");
```

اگر Class اول وجود داشته باشد، با Class دوم جایگزین می‌شود.

### **خلاصه متدهای classList**

|Method|کاربرد|
|---|---|
|`add()`|اضافه‌کردن Class|
|`remove()`|حذف Class|
|`toggle()`|اضافه یا حذف کردن Class|
|`contains()`|بررسی وجود Class|
|`replace()`|جایگزینی یک Class با Class دیگر|

## **11. نکات تکمیلی و پیشرفته**

### **11.1. تفاوت Class Attribute و Class Selector**

این دو مفهوم به یکدیگر مرتبط هستند، اما یکسان نیستند.

**Class Attribute:**

ویژگی HTML است که نام کلاس را روی عنصر ذخیره می‌کند.

```
<div class="card">
    Content
</div>
```

**Class Selector:**

انتخاب‌گر CSS است که با استفاده از آن عناصر دارای یک Class مشخص را انتخاب می‌کنیم.

```
.card {
    padding: 20px;
}
```

در نتیجه:

- `class` ویژگی HTML است.
    
- `.card` انتخاب‌گر CSS است.
    

### **11.2. انتخاب عناصر دارای چند Class به‌صورت هم‌زمان**

در CSS می‌توانیم با چسباندن Selectorهای کلاس به یکدیگر، عنصری را انتخاب کنیم که تمام آن کلاس‌ها را داشته باشد.

مثال:

```
<div class="card featured">
    Featured Card
</div>

<div class="card">
    Normal Card
</div>
```

CSS:

```
.card.featured {
    border: 3px solid red;
}
```

در این مثال فقط عنصری انتخاب می‌شود که هم `card` و هم `featured` را داشته باشد.

توجه کن که بین `.card` و `.featured` فاصله‌ای وجود ندارد.

### **11.3. تفاوت** `.card.featured` **و** `.card .featured`

این دو Selector رفتار متفاوتی دارند.

**حالت اول: بدون فاصله**

```
.card.featured {
    color: red;
}
```

عنصری را انتخاب می‌کند که هر دو Class را خودش داشته باشد.

```
<div class="card featured">
    Content
</div>
```

**حالت دوم: با فاصله**

```
.card .featured {
    color: blue;
}
```

عنصری را انتخاب می‌کند که Class آن `featured` است و درون عنصری با Class `card` قرار گرفته است.

```
<div class="card">
    <span class="featured">Content</span>
</div>
```

این تفاوت در نوشتن CSS بسیار مهم است.

### **11.4. استفاده از Class برای وضعیت عناصر**

می‌توان از Class برای مشخص‌کردن وضعیت ظاهری یک عنصر استفاده کرد.

مثلاً:

```
<style>
    .button {
        padding: 10px 20px;
        border: none;
    }

    .button-active {
        background-color: green;
        color: white;
    }

    .button-disabled {
        background-color: gray;
        color: white;
    }
</style>

<button class="button button-active">
    Active
</button>

<button class="button button-disabled">
    Disabled
</button>
```

در این مثال:

- `.button` استایل پایه را مشخص می‌کند.
    
- `.button-active` وضعیت فعال را نمایش می‌دهد.
    
- `.button-disabled` ظاهر حالت غیرفعال را مشخص می‌کند.
    

نکته: برای غیرفعال‌کردن واقعی یک دکمه، باید از ویژگی HTML به نام `disabled` نیز استفاده کرد. تغییر ظاهر به‌تنهایی عملکرد آن را غیرفعال نمی‌کند.

### **11.5. نام‌گذاری استاندارد Classها**

انتخاب نام مناسب برای Class باعث خوانایی و نگهداری بهتر کد می‌شود.

نمونه‌های مناسب:

```
<div class="product-card"></div>

<div class="user-profile"></div>

<div class="navigation-menu"></div>
```

نمونه‌های نامناسب:

```
<div class="a"></div>

<div class="red"></div>

<div class="box1"></div>
```

نام‌هایی مانند `red` ممکن است فقط ظاهر فعلی عنصر را توصیف کنند، در حالی که نام‌هایی مانند `error-message` یا `success-message` مفهوم و کاربرد عنصر را بهتر نشان می‌دهند.

### **11.6. قرارداد نام‌گذاری BEM**

یکی از روش‌های شناخته‌شده برای نام‌گذاری Classها، روش BEM است.

BEM مخفف موارد زیر است:

- Block
    
- Element
    
- Modifier
    

ساختار معمول آن:

```
block__element--modifier
```

مثال:

```
<div class="card">
    <h2 class="card__title">HTML Course</h2>

    <p class="card__description">
        Learn HTML fundamentals.
    </p>

    <button class="card__button card__button--primary">
        Start Learning
    </button>
</div>
```

در این مثال:

- `card` یک Block است.
    
- `card__title` یک Element متعلق به Card است.
    
- `card__description` یک Element دیگر است.
    
- `card__button--primary` یک Modifier برای حالت خاص دکمه است.
    

BEM به‌خصوص در پروژه‌های بزرگ و فایل‌های CSS گسترده به سازمان‌دهی بهتر کد کمک می‌کند.

### **11.7. Class و ویژگی data**

Class برای دسته‌بندی و شناسایی عناصر استفاده می‌شود، اما ویژگی‌های `data-*` برای ذخیره اطلاعات سفارشی روی عناصر هستند.

```
<div
    class="product"
    data-product-id="101"
    data-category="education"
>
    HTML Course
</div>
```

دسترسی با JavaScript:

```
const product = document.querySelector(".product");

console.log(product.dataset.productId);
console.log(product.dataset.category);
```

خروجی:

```
101
education
```

بنابراین:

- از `class` برای دسته‌بندی عناصر استفاده کن.
    
- از `data-*` برای نگهداری اطلاعات سفارشی مرتبط با عنصر استفاده کن.
    

## **12. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: فراموش‌کردن نقطه در CSS**

کد نادرست:

```
city {
    color: red;
}
```

این کد یک Type Selector برای عنصری به نام `city` است، نه Class Selector.

کد صحیح:

```
.city {
    color: red;
}
```

### **اشتباه 2: استفاده از نقطه در HTML**

کد نادرست:

```
<div class=".city">
    London
</div>
```

کد صحیح:

```
<div class="city">
    London
</div>
```

نقطه فقط در CSS Selector استفاده می‌شود.

### **اشتباه 3: جداکردن چند Class با کاما**

کد نادرست:

```
<div class="card, featured">
    Content
</div>
```

کد صحیح:

```
<div class="card featured">
    Content
</div>
```

### **اشتباه 4: تفاوت حروف بزرگ و کوچک**

```
<div class="City">London</div>
```

```
.city {
    color: red;
}
```

این Selector با نام کلاس `City` مطابقت ندارد.

### **اشتباه 5: تصور اینکه Class فقط برای یک نوع عنصر است**

یک Class می‌تواند به عناصر مختلف اختصاص داده شود.

```
<h2 class="highlight">Title</h2>

<p class="highlight">Paragraph</p>

<span class="highlight">Text</span>
```

### **اشتباه 6: تکرار بی‌مورد Classهای مشابه**

به‌جای تعریف چند کلاس با استایل کاملاً یکسان، می‌توان یک Class مشترک ایجاد کرد.

روش بهتر:

```
<p class="message">Message 1</p>

<p class="message">Message 2</p>
```

### **اشتباه 7: تصور اینکه Class به‌تنهایی ظاهر عنصر را تغییر می‌دهد**

تعریف Class در HTML به‌تنهایی باعث تغییر ظاهر نمی‌شود. باید برای آن در CSS قانونی تعریف کنیم یا با JavaScript از آن استفاده کنیم.

### **اشتباه 8: استفاده از ID تکراری به‌جای Class**

اگر چند عنصر قرار است یک استایل یا رفتار مشترک داشته باشند، معمولاً باید از Class استفاده کنیم، نه ID تکراری.

## **13. نکات کلیدی (Key Notes)**

- ویژگی `class` برای گروه‌بندی و شناسایی عناصر HTML استفاده می‌شود.
    
- `class` یک Global Attribute است و می‌توان آن را روی عناصر HTML مختلف استفاده کرد.
    
- یک Class می‌تواند به چندین عنصر اختصاص داده شود.
    
- عناصر با نوع‌های متفاوت می‌توانند Class مشترک داشته باشند.
    
- برای انتخاب Class در CSS از نقطه (`.`) استفاده می‌کنیم.
    
- در HTML نام Class بدون نقطه نوشته می‌شود.
    
- نام Class به حروف بزرگ و کوچک حساس است.
    
- برای اختصاص چند Class به یک عنصر، نام آن‌ها را با فاصله جدا می‌کنیم.
    
- یک عنصر می‌تواند هم‌زمان عضو چند Class باشد.
    
- JavaScript می‌تواند با `getElementsByClassName()` عناصر دارای Class مشخص را انتخاب کند.
    
- `classList` برای اضافه‌کردن، حذف‌کردن، جایگزینی و بررسی Classها استفاده می‌شود.
    
- برخلاف Class، مقدار `id` باید در یک سند HTML یکتا باشد.
    
- تغییر Class یک عنصر می‌تواند ظاهر یا رفتار آن را تغییر دهد.
    
- استفاده از نام‌های معنادار برای Class باعث خوانایی بهتر کد می‌شود.
    
- روش BEM یکی از قراردادهای رایج برای نام‌گذاری Classها است.
    

## **14. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Class Attribute|ویژگی Class|
|Class Name|نام کلاس|
|Class Selector|انتخاب‌گر کلاس|
|Global Attribute|ویژگی عمومی|
|Grouping|گروه‌بندی|
|Reusable|قابل استفاده مجدد|
|Case-sensitive|حساس به حروف بزرگ و کوچک|
|Multiple Classes|چند کلاس|
|ID Attribute|ویژگی شناسه|
|CSS Selector|انتخاب‌گر CSS|
|JavaScript|زبان برنامه‌نویسی جاوااسکریپت|
|DOM|مدل شیءگرای سند|
|HTMLCollection|مجموعه‌ای زنده از عناصر HTML|
|NodeList|مجموعه‌ای از Nodeهای سند|
|`classList`|رابط مدیریت کلاس‌های عنصر|
|`add()`|افزودن کلاس|
|`remove()`|حذف کلاس|
|`toggle()`|تغییر وضعیت کلاس|
|`contains()`|بررسی وجود کلاس|
|`replace()`|جایگزینی کلاس|
|Specificity|میزان اولویت انتخاب‌گر CSS|
|BEM|روش نام‌گذاری Block Element Modifier|
|Modifier|تغییردهنده یا حالت یک عنصر|
|Data Attributes|ویژگی‌های داده‌ای سفارشی|

## **15. تمرین‌ها (Exercises)**

### **تمرین 1**

یک Class با نام `intro` ایجاد کن و آن را به یک Paragraph اختصاص بده. رنگ متن را با CSS به آبی تغییر بده.

### **تمرین 2**

3 عنصر `<div>` بساز و به هر 3 عنصر Class یکسانی به نام `city` اختصاص بده. برای تمام آن‌ها Background و Padding مشترک تعریف کن.

### **تمرین 3**

یک Class به نام `highlight` ایجاد کن و آن را به عناصر زیر اختصاص بده:

- یک `<h1>`
    
- یک `<p>`
    
- یک `<span>`
    

رنگ تمام این عناصر را قرمز کن.

### **تمرین 4**

یک عنصر `<h2>` ایجاد کن که هم‌زمان عضو دو Class به نام‌های `city` و `main` باشد. برای هر Class یک استایل متفاوت تعریف کن.

### **تمرین 5**

3 دکمه بساز که هر 3 دارای Class مشترک `btn` باشند. سپس با Classهای `primary`، `success` و `danger` رنگ هر دکمه را متفاوت کن.

### **تمرین 6**

یک صفحه ایجاد کن که شامل 3 کارت با Class مشترک `card` باشد. فقط کارت دوم باید یک ID اختصاصی به نام `featured` داشته باشد.

### **تمرین 7**

یک عنصر با Class برابر `City` ایجاد کن و بررسی کن که آیا Selector به نام `.city` روی آن اعمال می‌شود یا خیر.

### **تمرین 8**

با استفاده از JavaScript و متد `getElementsByClassName()` تمام عناصر دارای Class به نام `message` را انتخاب کن و رنگ متن آن‌ها را سبز کن.

### **تمرین 9**

3 عنصر با Class یکسان بساز و با کلیک روی یک دکمه، تمام آن‌ها را با JavaScript مخفی کن.

### **تمرین 10**

یک عنصر با ID به نام `box` ایجاد کن. با استفاده از JavaScript و `classList.add()` یک Class به نام `active` به آن اضافه کن.

### **تمرین 11**

یک دکمه ایجاد کن که با هر بار کلیک، Class به نام `active` را با استفاده از `classList.toggle()` اضافه یا حذف کند.

### **تمرین 12**

با استفاده از `classList.contains()` بررسی کن که آیا یک عنصر دارای Class به نام `active` است یا خیر. نتیجه را در Console نمایش بده.

### **تمرین 13**

یک کارت آموزشی با روش BEM ایجاد کن. برای کارت، عنوان، توضیحات و دکمه Classهای مناسب تعریف کن.

### **تمرین 14**

یک صفحه شامل چند محصول ایجاد کن. هر محصول باید Class مشترک `product` داشته باشد و با استفاده از ویژگی‌های `data-*` شناسه و دسته‌بندی آن ذخیره شود.

## **16. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<style>
    .intro {
        color: blue;
    }
</style>

<p class="intro">
    This is an introduction paragraph.
</p>
```

### **پاسخ تمرین 2**

```
<style>
    .city {
        background-color: lightblue;
        padding: 20px;
        margin: 10px;
    }
</style>

<div class="city">London</div>

<div class="city">Paris</div>

<div class="city">Tokyo</div>
```

### **پاسخ تمرین 3**

```
<style>
    .highlight {
        color: red;
    }
</style>

<h1 class="highlight">Important Heading</h1>

<p class="highlight">Important Paragraph</p>

<span class="highlight">Important Text</span>
```

### **پاسخ تمرین 4**

```
<style>
    .city {
        background-color: lightblue;
        padding: 15px;
    }

    .main {
        color: red;
        text-align: center;
    }
</style>

<h2 class="city main">
    London
</h2>
```

### **پاسخ تمرین 5**

```
<style>
    .btn {
        padding: 10px 20px;
        border: none;
        border-radius: 5px;
        color: white;
        cursor: pointer;
    }

    .primary {
        background-color: blue;
    }

    .success {
        background-color: green;
    }

    .danger {
        background-color: red;
    }
</style>

<button class="btn primary">Primary</button>

<button class="btn success">Success</button>

<button class="btn danger">Danger</button>
```

### **پاسخ تمرین 6**

```
<style>
    .card {
        padding: 20px;
        margin: 10px;
        background-color: lightgray;
    }

    #featured {
        border: 3px solid red;
    }
</style>

<div class="card">
    <h2>HTML</h2>
</div>

<div class="card" id="featured">
    <h2>CSS</h2>
</div>

<div class="card">
    <h2>JavaScript</h2>
</div>
```

### **پاسخ تمرین 7**

```
<style>
    .city {
        color: red;
    }
</style>

<p class="City">
    London
</p>
```

در این مثال، متن قرمز نمی‌شود؛ زیرا `City` و `city` از نظر نام Class متفاوت هستند.

### **پاسخ تمرین 8**

```
<p class="message">Message 1</p>

<p class="message">Message 2</p>

<p class="message">Message 3</p>

<script>
    const messages = document.getElementsByClassName("message");

    for (let i = 0; i < messages.length; i++) {
        messages[i].style.color = "green";
    }
</script>
```

### **پاسخ تمرین 9**

```
<div class="message">Message 1</div>

<div class="message">Message 2</div>

<div class="message">Message 3</div>

<button onclick="hideMessages()">
    Hide Messages
</button>

<script>
    function hideMessages() {
        const messages = document.getElementsByClassName("message");

        for (let i = 0; i < messages.length; i++) {
            messages[i].style.display = "none";
        }
    }
</script>
```

### **پاسخ تمرین 10**

```
<style>
    .active {
        background-color: lightgreen;
        color: darkgreen;
        padding: 20px;
    }
</style>

<div id="box">
    Hello World
</div>

<script>
    const box = document.getElementById("box");

    box.classList.add("active");
</script>
```

### **پاسخ تمرین 11**

```
<style>
    .active {
        background-color: green;
        color: white;
    }
</style>

<div id="box">
    Hello World
</div>

<button onclick="toggleActive()">
    Toggle
</button>

<script>
    function toggleActive() {
        const box = document.getElementById("box");

        box.classList.toggle("active");
    }
</script>
```

### **پاسخ تمرین 12**

```
<div id="box" class="active">
    Hello World
</div>

<script>
    const box = document.getElementById("box");

    if (box.classList.contains("active")) {
        console.log("Class exists.");
    } else {
        console.log("Class does not exist.");
    }
</script>
```

### **پاسخ تمرین 13**

```
<style>
    .card {
        padding: 20px;
        border: 1px solid #cccccc;
        border-radius: 10px;
    }

    .card__title {
        color: darkblue;
    }

    .card__description {
        color: #555555;
    }

    .card__button {
        padding: 10px 20px;
        border: none;
        cursor: pointer;
    }

    .card__button--primary {
        background-color: blue;
        color: white;
    }
</style>

<div class="card">
    <h2 class="card__title">
        HTML Course
    </h2>

    <p class="card__description">
        Learn HTML fundamentals.
    </p>

    <button class="card__button card__button--primary">
        Start Learning
    </button>
</div>
```

### **پاسخ تمرین 14**

```
<div
    class="product"
    data-product-id="101"
    data-category="education"
>
    HTML Course
</div>

<div
    class="product"
    data-product-id="102"
    data-category="design"
>
    CSS Course
</div>

<div
    class="product"
    data-product-id="103"
    data-category="programming"
>
    JavaScript Course
</div>

<script>
    const products = document.querySelectorAll(".product");

    products.forEach(function(product) {
        console.log("ID:", product.dataset.productId);
        console.log("Category:", product.dataset.category);
    });
</script>
```

## **17. مینی پروژه (Mini Project)**

### **طراحی سیستم کارت‌های آموزشی با Class**

یک صفحه وب برای نمایش دوره‌های آموزشی طراحی کن.

**الزامات پروژه:**

1. حداقل 3 کارت آموزشی ایجاد کن.
    
2. برای تمام کارت‌ها یک Class مشترک به نام `course-card` تعریف کن.
    
3. هر کارت شامل عنوان، توضیحات و دکمه باشد.
    
4. برای عنوان، توضیحات و دکمه نیز Classهای مجزا تعریف کن.
    
5. برای دکمه‌ها از چند Class استفاده کن تا رنگ و ظاهر متفاوتی داشته باشند.
    
6. یک کارت را با ID اختصاصی `featured` مشخص کن.
    
7. با استفاده از CSS تمام کارت‌ها را استایل‌دهی کن.
    
8. با JavaScript یک دکمه بساز که با کلیک روی آن تمام کارت‌های دارای Class `course-card` مخفی شوند.
    
9. یک دکمه دیگر بساز که Class به نام `active` را به کارت ویژه اضافه یا حذف کند.
    
10. از نام‌گذاری معنادار برای Classها استفاده کن.
    

**هدف پروژه:** تمرین استفاده از Class در HTML، انتخاب عناصر با CSS، کار با JavaScript و مدیریت Classها.

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. ویژگی `class` در HTML چیست؟
    
2. کاربرد اصلی Class چیست؟
    
3. آیا می‌توان یک Class را به چند عنصر اختصاص داد؟
    
4. آیا عناصر مختلف می‌توانند Class مشترک داشته باشند؟
    
5. چگونه یک Class را در CSS انتخاب می‌کنیم؟
    
6. تفاوت نوشتن Class در HTML و CSS چیست؟
    
7. آیا نام Class به حروف بزرگ و کوچک حساس است؟
    
8. چگونه می‌توان چند Class به یک عنصر اختصاص داد؟
    
9. تفاوت Class و ID چیست؟
    
10. آیا می‌توان یک عنصر را هم‌زمان عضو چند Class کرد؟
    
11. چگونه با JavaScript عناصر دارای یک Class مشخص را انتخاب می‌کنیم؟
    
12. متد `getElementsByClassName()` چه خروجی‌ای دارد؟
    
13. تفاوت `getElementsByClassName()` و `querySelectorAll()` چیست؟
    
14. ویژگی `classList` چه کاربردی دارد؟
    
15. متد `classList.add()` چه کاری انجام می‌دهد؟
    
16. متد `classList.remove()` چه کاری انجام می‌دهد؟
    
17. متد `classList.toggle()` چه کاربردی دارد؟
    
18. متد `classList.contains()` چه چیزی را بررسی می‌کند؟
    
19. تفاوت `.card.featured` و `.card .featured` چیست؟
    
20. Specificity در CSS به چه معناست؟
    
21. چرا نام‌گذاری معنادار Classها اهمیت دارد؟
    
22. روش BEM چیست؟
    
23. تفاوت Class و ویژگی `data-*` چیست؟
    
24. آیا تعریف یک Class در HTML به‌تنهایی ظاهر عنصر را تغییر می‌دهد؟
    
25. چرا استفاده از Class برای استایل‌دهی گروهی بهتر از تکرار استایل‌های یکسان است؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با ویژگی `class` و کاربردهای آن در HTML، CSS و JavaScript آشنا شدیم.

مهم‌ترین مفاهیم:

- **Class Attribute:** ویژگی HTML برای گروه‌بندی و شناسایی عناصر.
    
- **Class Selector:** انتخاب‌گر CSS که با نقطه (`.`) نوشته می‌شود.
    
- **Multiple Classes:** امکان اختصاص چند Class به یک عنصر با استفاده از فاصله.
    
- **Shared Class:** استفاده از یک Class مشترک برای عناصر مختلف.
    
- **Case-sensitive:** حساسیت نام Class به حروف بزرگ و کوچک.
    
- **Class و ID:** تفاوت میان گروه‌بندی عناصر و شناسایی یک عنصر مشخص.
    
- `getElementsByClassName()`**:** انتخاب عناصر با استفاده از نام Class در JavaScript.
    
- `classList`**:** مدیریت کلاس‌های یک عنصر با متدهایی مانند `add()`، `remove()` و `toggle()`.
    
- **BEM:** یک روش نام‌گذاری برای سازمان‌دهی بهتر Classها در پروژه‌های بزرگ.
    

به خاطر داشته باش که Class یکی از ابزارهای اصلی برای ساخت CSS قابل‌استفاده مجدد و مدیریت عناصر HTML است. یادگیری درست آن، پایه مهمی برای ورود به مباحث پیشرفته‌تر CSS و JavaScript محسوب می‌شود.

---