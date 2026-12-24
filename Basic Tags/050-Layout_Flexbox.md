# **فصل 50 - HTML Layout - CSS Flexbox**

## **1. مقدمه**

یکی از مهم‌ترین بخش‌های طراحی صفحات وب، نحوه چیدمان عناصر در کنار یکدیگر است. به این موضوع **Layout** گفته می‌شود.

در CSS روش‌های مختلفی برای ایجاد Layout وجود دارد؛ اما یکی از پرکاربردترین آن‌ها **Flexbox (Flexible Box Layout)** است.

Flexbox یک سیستم چیدمان در CSS است که برای مرتب‌سازی عناصر در یک جهت طراحی شده است؛ یعنی می‌توان عناصر را:

- به‌صورت افقی (Row) کنار یکدیگر قرار داد.
    
- به‌صورت عمودی (Column) زیر یکدیگر قرار داد.
    
- در فضای موجود تراز کرد.
    
- بین آن‌ها فاصله ایجاد کرد.
    
- اندازه آن‌ها را متناسب با فضای موجود تغییر داد.
    
- در صورت کمبود فضا، آن‌ها را به خط بعد منتقل کرد.
    

Flexbox نسبت به روش قدیمی Float برای ساخت Layout بسیار انعطاف‌پذیرتر است.

### **چرا از Flexbox استفاده می‌کنیم؟**

قبل از معرفی Flexbox، توسعه‌دهندگان برای ساخت Layout از روش‌هایی مانند Float، Position و حتی Table استفاده می‌کردند.

این روش‌ها محدودیت‌هایی داشتند؛ برای مثال:

- تراز کردن عمودی عناصر دشوار بود.
    
- مدیریت فاصله بین عناصر پیچیدگی بیشتری داشت.
    
- ایجاد ستون‌های هم‌ارتفاع همیشه ساده نبود.
    
- تغییر چیدمان در اندازه‌های مختلف صفحه به کد بیشتری نیاز داشت.
    

Flexbox بسیاری از این مشکلات را حل می‌کند.

## **2. مفهوم Flexbox**

Flexbox یک سیستم Layout یک‌بعدی (One-dimensional Layout) است.

منظور از یک‌بعدی بودن این است که Flexbox در هر لحظه عناصر را در یک محور اصلی مدیریت می‌کند:

- محور افقی (Horizontal Axis)
    
- محور عمودی (Vertical Axis)
    

برای فعال کردن Flexbox، باید مقدار `display` عنصر والد را برابر با `flex` قرار دهیم.

```
.container {
    display: flex;
}
```

وقتی این ویژگی را روی یک عنصر قرار می‌دهیم:

- عنصر والد به یک Flex Container تبدیل می‌شود.
    
- فرزندان مستقیم آن به Flex Item تبدیل می‌شوند.
    
- فرزندان به‌صورت پیش‌فرض در یک ردیف قرار می‌گیرند.
    
- اندازه و موقعیت آن‌ها با توجه به قوانین Flexbox مدیریت می‌شود.
    

### **مثال ساده**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Flexbox Example</title>

    <style>
        .container {
            display: flex;
            background-color: lightblue;
        }

        .item {
            background-color: steelblue;
            color: white;
            padding: 20px;
            margin: 10px;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
    </div>

</body>
</html>
```

در این مثال:

- `.container` یک Flex Container است.
    
- سه عنصر `.item` به Flex Item تبدیل می‌شوند.
    
- عناصر به‌صورت افقی کنار یکدیگر قرار می‌گیرند.
    

**نکته:** ویژگی `display: flex` فقط روی فرزندان مستقیم Container تأثیر می‌گذارد. عناصر داخلی‌تر به‌صورت خودکار Flex Item نمی‌شوند؛ مگر اینکه والد مستقیم آن‌ها نیز Flex Container باشد.

## **3. مفاهیم اصلی Flexbox**

برای درک Flexbox باید با چند اصطلاح اصلی آشنا شویم.

### **3.1. Flex Container**

عنصری است که ویژگی زیر را دریافت می‌کند:

```
.container {
    display: flex;
}
```

این عنصر والد Flex Itemها محسوب می‌شود.

### **3.2. Flex Items**

فرزندان مستقیم Flex Container هستند.

```
<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

در این مثال، سه `div` داخلی Flex Item هستند.

### **3.3. Main Axis**

محور اصلی چیدمان عناصر است.

جهت آن با ویژگی `flex-direction` مشخص می‌شود.

در حالت پیش‌فرض:

```
.container {
    display: flex;
    flex-direction: row;
}
```

محور اصلی افقی است.

### **3.4. Cross Axis**

محور متقاطع (Cross Axis) محوری است که بر Main Axis عمود است.

برای مثال:

- اگر Main Axis افقی باشد، Cross Axis عمودی است.
    
- اگر Main Axis عمودی باشد، Cross Axis افقی است.
    

### **3.5. Main Size و Cross Size**

این دو اصطلاح به اندازه عناصر در محورهای Flexbox اشاره دارند.

- **Main Size:** اندازه عنصر در جهت Main Axis.
    
- **Cross Size:** اندازه عنصر در جهت Cross Axis.
    

برای مثال، در حالت `flex-direction: row`:

- Main Size معمولاً با Width مرتبط است.
    
- Cross Size معمولاً با Height مرتبط است.
    

در حالت `flex-direction: column`:

- Main Size معمولاً با Height مرتبط است.
    
- Cross Size معمولاً با Width مرتبط است.
    

[Flex 的對齊方式 - CSS 教學 | STEAM 教育學習網](https://images.openai.com/static-rsc-4/BKCBa7mGExD3b9wLzScCSCbSlt9ADcP3rUluIW7MuPaEJaIAN2UlzXoafnn89rPL0OrWJKIUk8JScJq-ukLRmaxOgNgwe4L2UCgnFk1Z9iPnkJbiLuECDgR6mvPQX3ifxfDQnxz6D4Jh2TUwq-nzL7GnQEaakyQVNsToDk2SLas?purpose=inline)

[steam.oxxostudio.tw](https://steam.oxxostudio.tw/category/css/content/flexbox-align.html?utm_source=chatgpt.com)

## **4. ویژگی Flex-direction**

ویژگی `flex-direction` جهت قرارگیری Flex Itemها را مشخص می‌کند.

### **Syntax**

```
.container {
    flex-direction: value;
}
```

مقادیر اصلی این ویژگی:

|مقدار|توضیح|
|---|---|
|`row`|قرارگیری عناصر از چپ به راست در حالت معمول LTR|
|`row-reverse`|قرارگیری عناصر در جهت معکوس Row|
|`column`|قرارگیری عناصر به‌صورت عمودی|
|`column-reverse`|قرارگیری عناصر در جهت معکوس Column|

### **4.1. Row**

مقدار پیش‌فرض `flex-direction` برابر با `row` است.

```
.container {
    display: flex;
    flex-direction: row;
}
```

در این حالت عناصر در یک ردیف قرار می‌گیرند.

```
<div class="container">
    <div>1</div>
    <div>2</div>
    <div>3</div>
</div>
```

### **4.2. Row-reverse**

با استفاده از `row-reverse` ترتیب بصری عناصر در محور اصلی معکوس می‌شود.

```
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

در یک محیط معمول LTR، ترتیب بصری عناصر از راست به چپ خواهد بود.

### **4.3. Column**

با استفاده از `column` عناصر به‌صورت عمودی زیر یکدیگر قرار می‌گیرند.

```
.container {
    display: flex;
    flex-direction: column;
}
```

### **4.4. Column-reverse**

با استفاده از این مقدار ترتیب بصری عناصر در محور عمودی معکوس می‌شود.

```
.container {
    display: flex;
    flex-direction: column-reverse;
}
```

### **مثال کامل**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Flex Direction</title>

    <style>
        .container {
            display: flex;
            flex-direction: column;
            background-color: lightgray;
            padding: 10px;
        }

        .item {
            background-color: steelblue;
            color: white;
            padding: 20px;
            margin: 5px;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
    </div>

</body>
</html>
```

در این مثال عناصر به‌صورت عمودی نمایش داده می‌شوند.

**نکته مهم:** ویژگی‌های `row-reverse` و `column-reverse` ترتیب بصری را تغییر می‌دهند، اما ترتیب واقعی عناصر در HTML را تغییر نمی‌دهند. این موضوع در دسترس‌پذیری و استفاده از صفحه‌کلید اهمیت دارد.

## **5. ویژگی Justify-content**

ویژگی `justify-content` نحوه توزیع و تراز کردن Flex Itemها را در امتداد محور اصلی (Main Axis) مشخص می‌کند.

این ویژگی یکی از مهم‌ترین ویژگی‌های Flexbox است.

### **Syntax**

```
.container {
    justify-content: value;
}
```

مقادیر مهم:

|مقدار|کاربرد|
|---|---|
|`flex-start`|قرارگیری عناصر در ابتدای محور اصلی|
|`flex-end`|قرارگیری عناصر در انتهای محور اصلی|
|`center`|قرارگیری عناصر در مرکز|
|`space-between`|فاصله مساوی بین عناصر، بدون فاصله اضافه در ابتدا و انتها|
|`space-around`|ایجاد فضای اطراف هر عنصر|
|`space-evenly`|ایجاد فاصله مساوی بین تمام عناصر و دو طرف Container|

### **5.1. Flex-start**

```
.container {
    display: flex;
    justify-content: flex-start;
}
```

عناصر در ابتدای محور اصلی قرار می‌گیرند.

این مقدار در حالت معمول پیش‌فرض است.

### **5.2. Flex-end**

```
.container {
    display: flex;
    justify-content: flex-end;
}
```

عناصر در انتهای محور اصلی قرار می‌گیرند.

### **5.3. Center**

```
.container {
    display: flex;
    justify-content: center;
}
```

تمام عناصر در مرکز محور اصلی قرار می‌گیرند.

### **5.4. Space-between**

```
.container {
    display: flex;
    justify-content: space-between;
}
```

در این حالت:

- اولین عنصر در ابتدای محور اصلی قرار می‌گیرد.
    
- آخرین عنصر در انتهای محور اصلی قرار می‌گیرد.
    
- فضای باقی‌مانده به‌صورت مساوی بین عناصر توزیع می‌شود.
    

### **5.5. Space-around**

```
.container {
    display: flex;
    justify-content: space-around;
}
```

در این حالت برای هر عنصر فضای اطراف در نظر گرفته می‌شود.

فضای بین دو عنصر مجاور، مجموع فضای سمت راست و چپ آن‌هاست؛ بنابراین فاصله بین عناصر معمولاً دو برابر فاصله ابتدا و انتهای Container خواهد بود.

### **5.6. Space-evenly**

```
.container {
    display: flex;
    justify-content: space-evenly;
}
```

در این حالت تمام فاصله‌ها، شامل فاصله بین عناصر و فاصله ابتدا و انتهای Container، برابر هستند.

### **مقایسه تصویری مقادیر Justify-content**

[In-depth introduction to flexbox — Trustbit](https://images.openai.com/static-rsc-4/JJeLQ8WQm8y74oNBiMVeFPSQSCIUbxOUUlFQ68nRnw5mpyhPl4zGwcGhIAS_D1h8PVX0DnRjFiCclH4WH82oHPY9nFeheXuD95-HsYh_gh65zf1FI0bbNt5gTfPN02iUClNgl3JOQmDPNLTWzo-gpDasA1-2GNJqJHkAjUX4_30?purpose=inline)

[Flexbox - ¿Qué es y para qué sirve?](https://images.openai.com/static-rsc-4/j5U0PHIL7d42Q5GLUGve6tGSWdenCOch5ghlI24ZRgL2_rzat5NEq6r4s435j6M1QYScmJd-tSvYEYlBKpbQG7mrZMpTzT6ctWA1cL1crfL0BPM8rID5uYiANH2eXSMV65RaPWWjBzwuf3pDpHy8Ooln9VNoU68jeRbyudUcBxk?purpose=inline)

[The Beginner's Guide to Responsive Web Design](https://images.openai.com/static-rsc-4/UzpgFd6VnTShMSc-4_fPnDmxSG82DKuxxgmyTG1jOYVmO45qhreShvvnyqU68edo_RfF-KmI1QeImVax2SL9wV2pCKPSTbJBKmV-l1tFGHRLuI_PpHSx-4167Kxp6IbYfNsjov-oG8xLjR7HNIawAIDftQVnzJglwl8iQMTEOac?purpose=inline)

6

### **مثال عملی**

```
<style>
    .container {
        display: flex;
        justify-content: space-between;
        background-color: lightgray;
        padding: 15px;
    }

    .item {
        background-color: steelblue;
        color: white;
        padding: 20px;
    }
</style>

<div class="container">
    <div class="item">Home</div>
    <div class="item">About</div>
    <div class="item">Contact</div>
</div>
```

در این مثال، سه عنصر در عرض Container توزیع می‌شوند و فاصله بین آن‌ها یکسان خواهد بود.

**نکته مهم:** `justify-content` همیشه در امتداد Main Axis عمل می‌کند؛ بنابراین با تغییر `flex-direction`، جهت اثرگذاری آن نیز تغییر می‌کند.

## **6. ویژگی Align-items**

ویژگی `align-items` نحوه تراز شدن Flex Itemها را در امتداد محور متقاطع (Cross Axis) مشخص می‌کند.

اگر جهت Flexbox برابر با `row` باشد، این ویژگی معمولاً تراز عمودی عناصر را کنترل می‌کند.

### **Syntax**

```
.container {
    align-items: value;
}
```

مقادیر مهم:

|مقدار|کاربرد|
|---|---|
|`stretch`|کشیده شدن عناصر در محور متقاطع|
|`flex-start`|تراز عناصر در ابتدای محور متقاطع|
|`flex-end`|تراز عناصر در انتهای محور متقاطع|
|`center`|تراز عناصر در مرکز محور متقاطع|
|`baseline`|تراز متن عناصر بر اساس خط پایه متن|

### **6.1. Stretch**

```
.container {
    display: flex;
    align-items: stretch;
}
```

مقدار پیش‌فرض `align-items` برابر با `stretch` است.

در این حالت Flex Itemها در امتداد Cross Axis کشیده می‌شوند؛ البته اگر اندازه آن‌ها در آن محور از قبل مشخص نشده باشد.

### **6.2. Flex-start**

```
.container {
    display: flex;
    align-items: flex-start;
}
```

عناصر در ابتدای محور متقاطع قرار می‌گیرند.

### **6.3. Flex-end**

```
.container {
    display: flex;
    align-items: flex-end;
}
```

عناصر در انتهای محور متقاطع قرار می‌گیرند.

### **6.4. Center**

```
.container {
    display: flex;
    align-items: center;
}
```

عناصر در مرکز محور متقاطع قرار می‌گیرند.

### **6.5. Baseline**

```
.container {
    display: flex;
    align-items: baseline;
}
```

در این حالت، متن داخل عناصر بر اساس خط پایه (Baseline) تراز می‌شود.

این ویژگی زمانی مفید است که اندازه فونت عناصر متفاوت باشد.

### **مثال عملی**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Align Items</title>

    <style>
        .container {
            display: flex;
            align-items: center;
            height: 250px;
            background-color: lightgray;
        }

        .item {
            background-color: steelblue;
            color: white;
            padding: 20px;
            margin: 10px;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
    </div>

</body>
</html>
```

در این مثال، سه عنصر در مرکز عمودی Container قرار می‌گیرند.

**تفاوت مهم:**

- `justify-content` عناصر را در Main Axis تراز می‌کند.
    
- `align-items` عناصر را در Cross Axis تراز می‌کند.
    

## **7. ویژگی Flex-wrap**

به‌صورت پیش‌فرض، Flexbox تلاش می‌کند تمام Flex Itemها را در یک خط قرار دهد.

اما ممکن است فضای کافی برای نمایش تمام عناصر در یک ردیف وجود نداشته باشد.

ویژگی `flex-wrap` مشخص می‌کند که در صورت کمبود فضا، عناصر به خط بعد منتقل شوند یا خیر.

### **Syntax**

```
.container {
    flex-wrap: value;
}
```

مقادیر اصلی:

|مقدار|توضیح|
|---|---|
|`nowrap`|تمام عناصر در یک خط باقی می‌مانند|
|`wrap`|عناصر در صورت نیاز به خط بعد منتقل می‌شوند|
|`wrap-reverse`|عناصر در خطوط جدید با ترتیب معکوس محور متقاطع قرار می‌گیرند|

### **7.1. Nowrap**

```
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

مقدار پیش‌فرض است.

Flex Itemها در یک خط باقی می‌مانند؛ اما ممکن است برای جا شدن در Container کوچک شوند.

### **7.2. Wrap**

```
.container {
    display: flex;
    flex-wrap: wrap;
}
```

اگر فضای کافی وجود نداشته باشد، عناصر به خط بعد منتقل می‌شوند.

### **7.3. Wrap-reverse**

```
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

خطوط جدید در جهت معکوس Cross Axis قرار می‌گیرند.

### **مثال عملی**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Flex Wrap</title>

    <style>
        .container {
            display: flex;
            flex-wrap: wrap;
            width: 400px;
            background-color: lightgray;
        }

        .item {
            width: 120px;
            padding: 20px;
            margin: 5px;
            background-color: steelblue;
            color: white;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
        <div class="item">Item 4</div>
        <div class="item">Item 5</div>
    </div>

</body>
</html>
```

در این مثال:

- Container عرض مشخصی دارد.
    
- هر Item دارای عرض مشخصی است.
    
- وقتی فضای یک خط کافی نباشد، عناصر بعدی به خط جدید منتقل می‌شوند.
    

**نکته:** `flex-wrap` برای ساخت Layoutهای واکنش‌گرا و ردیف‌های کارت بسیار کاربردی است.

## **8. ویژگی Flex-flow**

ویژگی `flex-flow` یک Shorthand برای دو ویژگی زیر است:

- `flex-direction`
    
- `flex-wrap`
    

به‌جای نوشتن جداگانه این دو ویژگی، می‌توان از `flex-flow` استفاده کرد.

### **Syntax**

```
.container {
    flex-flow: flex-direction flex-wrap;
}
```

### **Example**

```
.container {
    display: flex;
    flex-flow: row wrap;
}
```

این کد معادل کد زیر است:

```
.container {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
}
```

### **مثال دیگر**

```
.container {
    display: flex;
    flex-flow: column nowrap;
}
```

در این مثال:

- عناصر به‌صورت عمودی قرار می‌گیرند.
    
- عناصر به خط جدید منتقل نمی‌شوند.
    

## **9. ویژگی Align-content**

ویژگی `align-content` نحوه توزیع خطوط Flex را در محور متقاطع مشخص می‌کند.

این ویژگی زمانی کاربرد دارد که Flex Container دارای چند خط باشد؛ یعنی معمولاً از `flex-wrap: wrap` استفاده شده باشد.

### **Syntax**

```
.container {
    align-content: value;
}
```

مقادیر مهم:

|مقدار|کاربرد|
|---|---|
|`flex-start`|قرارگیری خطوط در ابتدای محور متقاطع|
|`flex-end`|قرارگیری خطوط در انتهای محور متقاطع|
|`center`|قرارگیری خطوط در مرکز|
|`space-between`|توزیع فاصله بین خطوط|
|`space-around`|ایجاد فضای اطراف خطوط|
|`space-evenly`|ایجاد فاصله مساوی بین خطوط و دو انتهای Container|
|`stretch`|کشیده شدن خطوط برای پر کردن فضای موجود|

### **Example**

```
<style>
    .container {
        display: flex;
        flex-wrap: wrap;
        align-content: space-between;
        width: 400px;
        height: 400px;
        background-color: lightgray;
    }

    .item {
        width: 100px;
        height: 70px;
        background-color: steelblue;
        color: white;
        margin: 5px;
    }
</style>

<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
    <div class="item">4</div>
    <div class="item">5</div>
    <div class="item">6</div>
</div>
```

در این مثال، خطوط Flex در امتداد محور متقاطع توزیع می‌شوند و فاصله بین خطوط مدیریت می‌شود.

### **تفاوت Align-items و Align-content**

این دو ویژگی بسیار شبیه به نظر می‌رسند؛ اما کاربرد متفاوتی دارند.

|ویژگی|کاربرد|
|---|---|
|`align-items`|تراز کردن آیتم‌ها در هر خط|
|`align-content`|توزیع و تراز کردن مجموعه خطوط|

**نکته مهم:** اگر Flex Container فقط یک خط داشته باشد، `align-content` معمولاً تأثیر قابل مشاهده‌ای ندارد.

## **10. ویژگی Gap**

ویژگی `gap` برای ایجاد فاصله بین Flex Itemها استفاده می‌شود.

یکی از مزایای Flexbox این است که برای ایجاد فاصله بین عناصر، دیگر نیازی نیست حتماً از Margin استفاده کنیم.

### **Syntax**

```
.container {
    display: flex;
    gap: 20px;
}
```

در این مثال فاصله بین عناصر برابر با `20px` است.

### **10.1. Row-gap**

با استفاده از `row-gap` فاصله بین ردیف‌ها مشخص می‌شود.

```
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 20px;
}
```

### **10.2. Column-gap**

با استفاده از `column-gap` فاصله بین ستون‌ها مشخص می‌شود.

```
.container {
    display: flex;
    column-gap: 30px;
}
```

### **10.3. استفاده هم‌زمان**

```
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 20px;
    column-gap: 30px;
}
```

یا با Shorthand:

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px 30px;
}
```

در Shorthand:

- مقدار اول مربوط به Row Gap است.
    
- مقدار دوم مربوط به Column Gap است.
    

### **مثال عملی**

```
<style>
    .container {
        display: flex;
        gap: 20px;
        background-color: lightgray;
        padding: 15px;
    }

    .item {
        background-color: steelblue;
        color: white;
        padding: 20px;
    }
</style>

<div class="container">
    <div class="item">HTML</div>
    <div class="item">CSS</div>
    <div class="item">JavaScript</div>
</div>
```

**تفاوت Gap و Margin:**

- `gap` فاصله بین آیتم‌های داخل Container را مدیریت می‌کند.
    
- `margin` فاصله بیرونی یک عنصر را مشخص می‌کند.
    
- Gap معمولاً برای مدیریت فاصله یک مجموعه از عناصر تمیزتر است.
    

## **11. ویژگی‌های Flex Item**

تا اینجا بیشتر ویژگی‌هایی را بررسی کردیم که روی Flex Container قرار می‌گیرند.

اما برخی ویژگی‌ها مستقیماً روی Flex Itemها اعمال می‌شوند.

مهم‌ترین آن‌ها عبارت‌اند از:

- `order`
    
- `flex-grow`
    
- `flex-shrink`
    
- `flex-basis`
    
- `flex`
    
- `align-self`
    

### **11.1. ویژگی Order**

ویژگی `order` ترتیب بصری نمایش Flex Itemها را مشخص می‌کند.

مقدار پیش‌فرض آن `0` است.

```
.item1 {
    order: 2;
}

.item2 {
    order: 1;
}

.item3 {
    order: 3;
}
```

در این مثال ترتیب بصری عناصر به شکل زیر خواهد بود:

1. Item 2
    
2. Item 1
    
3. Item 3
    

**نکته:** مقدار `order` ترتیب واقعی عناصر در HTML را تغییر نمی‌دهد. همچنین ممکن است تفاوت ترتیب بصری با ترتیب DOM باعث سردرگمی کاربران صفحه‌کلید و Screen Reader شود.

### **11.2. ویژگی Flex-grow**

ویژگی `flex-grow` مشخص می‌کند که یک Flex Item چه مقدار از فضای خالی Container را دریافت کند.

```
.item {
    flex-grow: 1;
}
```

مقدار پیش‌فرض آن `0` است.

یعنی به‌صورت پیش‌فرض آیتم‌ها برای پر کردن فضای خالی رشد نمی‌کنند.

### **Example**

```
<style>
    .container {
        display: flex;
        width: 600px;
    }

    .item {
        background-color: steelblue;
        color: white;
        padding: 20px;
    }

    .item1 {
        flex-grow: 1;
    }

    .item2 {
        flex-grow: 2;
    }

    .item3 {
        flex-grow: 1;
    }
</style>

<div class="container">
    <div class="item item1">Item 1</div>
    <div class="item item2">Item 2</div>
    <div class="item item3">Item 3</div>
</div>
```

در این مثال نسبت فضای اضافی اختصاص‌یافته به عناصر برابر است با:

\[ 1:2:1 \]

یعنی عنصر دوم دو برابر هرکدام از دو عنصر دیگر از فضای آزاد را دریافت می‌کند.

### **11.3. ویژگی Flex-shrink**

ویژگی `flex-shrink` مشخص می‌کند که یک Flex Item در صورت کمبود فضا چه مقدار کوچک شود.

مقدار پیش‌فرض آن `1` است.

```
.item {
    flex-shrink: 1;
}
```

اگر مقدار آن `0` باشد، آیتم به دلیل محاسبات Flex Shrink کوچک نمی‌شود.

### **Example**

```
<style>
    .container {
        display: flex;
        width: 400px;
    }

    .item {
        width: 200px;
        height: 100px;
        background-color: steelblue;
        color: white;
        margin: 5px;
    }

    .item1 {
        flex-shrink: 0;
    }

    .item2 {
        flex-shrink: 1;
    }

    .item3 {
        flex-shrink: 1;
    }
</style>

<div class="container">
    <div class="item item1">Item 1</div>
    <div class="item item2">Item 2</div>
    <div class="item item3">Item 3</div>
</div>
```

در این مثال:

- عرض اولیه هر آیتم `200px` است.
    
- فضای Container برای نمایش کامل هر سه آیتم کافی نیست.
    
- Item 1 به دلیل `flex-shrink: 0` کوچک نمی‌شود.
    
- دو آیتم دیگر می‌توانند کوچک شوند.
    

**نکته:** مقدار واقعی کوچک‌شدن فقط با تقسیم ساده نسبت‌ها تعیین نمی‌شود؛ اندازه پایه، محدودیت‌های Min/Max و الگوریتم Flexbox نیز در آن نقش دارند.

### **11.4. ویژگی Flex-basis**

ویژگی `flex-basis` اندازه اولیه یک Flex Item را در محور اصلی مشخص می‌کند.

```
.item {
    flex-basis: 200px;
}
```

این ویژگی در واقع اندازه پایه آیتم را قبل از توزیع فضای آزاد یا کمبود فضا مشخص می‌کند.

### **Example**

```
.container {
    display: flex;
}

.item1 {
    flex-basis: 100px;
}

.item2 {
    flex-basis: 200px;
}

.item3 {
    flex-basis: 300px;
}
```

در این مثال اندازه پایه عناصر به‌ترتیب برابر با `100px`، `200px` و `300px` است.

**نکته:** `flex-basis` معمولاً از Width یا Height برای تعیین اندازه پایه در محور اصلی اولویت می‌گیرد؛ البته مقادیر ویژه‌ای مانند `auto` و محدودیت‌های اندازه نیز بر نتیجه اثر می‌گذارند.

### **11.5. ویژگی Flex**

ویژگی `flex` یک Shorthand برای سه ویژگی زیر است:

- `flex-grow`
    
- `flex-shrink`
    
- `flex-basis`
    

### **Syntax**

```
.item {
    flex: grow shrink basis;
}
```

مثال:

```
.item {
    flex: 1 1 200px;
}
```

این کد معادل موارد زیر است:

```
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```

چند مقدار پرکاربرد:

|مقدار|مفهوم|
|---|---|
|`flex: 1`|رشدپذیر و کوچک‌شونده با Basis صفر درصد|
|`flex: auto`|معادل `1 1 auto`|
|`flex: none`|معادل `0 0 auto`|
|`flex: 0 0 200px`|بدون رشد و کوچک‌شدن با اندازه پایه 200px|

### **11.6. ویژگی Align-self**

ویژگی `align-self` امکان تنظیم تراز یک Flex Item را به‌صورت مستقل از سایر آیتم‌ها فراهم می‌کند.

این ویژگی می‌تواند مقدار `align-items` والد را برای یک عنصر مشخص Override کند.

مقادیر رایج:

- `auto`
    
- `flex-start`
    
- `flex-end`
    
- `center`
    
- `baseline`
    
- `stretch`
    

### **Example**

```
<style>
    .container {
        display: flex;
        align-items: flex-start;
        height: 250px;
        background-color: lightgray;
    }

    .item {
        background-color: steelblue;
        color: white;
        padding: 20px;
        margin: 5px;
    }

    .item2 {
        align-self: center;
    }

    .item3 {
        align-self: flex-end;
    }
</style>

<div class="container">
    <div class="item">Item 1</div>
    <div class="item item2">Item 2</div>
    <div class="item item3">Item 3</div>
</div>
```

در این مثال:

- والد تمام آیتم‌ها را در ابتدای Cross Axis قرار می‌دهد.
    
- Item 2 به‌صورت مستقل در مرکز قرار می‌گیرد.
    
- Item 3 به انتهای Cross Axis منتقل می‌شود.
    

## **12. مرکز کردن عناصر با Flexbox**

یکی از کاربردهای مهم Flexbox، قرار دادن یک عنصر دقیقاً در مرکز Container است.

برای این کار می‌توان از ترکیب `justify-content` و `align-items` استفاده کرد.

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Center with Flexbox</title>

    <style>
        .container {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 300px;
            background-color: lightgray;
        }

        .item {
            background-color: steelblue;
            color: white;
            padding: 30px;
        }
    </style>
</head>

<body>

    <div class="container">
        <div class="item">Centered Element</div>
    </div>

</body>
</html>
```

در این مثال:

- `justify-content: center` عنصر را در مرکز Main Axis قرار می‌دهد.
    
- `align-items: center` عنصر را در مرکز Cross Axis قرار می‌دهد.
    

در نتیجه عنصر در مرکز افقی و عمودی Container قرار می‌گیرد.

این روش برای ساخت موارد زیر کاربرد زیادی دارد:

- Login Box
    
- Modal
    
- Hero Section
    
- دکمه‌های مرکزی
    
- کارت‌های محتوا
    

## **13. ساخت Layout با Flexbox**

اکنون می‌توانیم از ویژگی‌هایی که یاد گرفتیم برای ساخت Layoutهای واقعی استفاده کنیم.

### **13.1. ساخت Navigation Bar**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Flexbox Navbar</title>

    <style>
        * {
            box-sizing: border-box;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 25px;
            background-color: #333;
        }

        .logo {
            color: white;
            font-size: 24px;
        }

        .links {
            display: flex;
            gap: 20px;
        }

        .links a {
            color: white;
            text-decoration: none;
        }
    </style>
</head>

<body>

    <nav>
        <div class="logo">My Website</div>

        <div class="links">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Services</a>
            <a href="#">Contact</a>
        </div>
    </nav>

</body>
</html>
```

در این مثال:

- Navigation یک Flex Container است.
    
- Logo در یک سمت قرار می‌گیرد.
    
- لینک‌ها در سمت دیگر قرار می‌گیرند.
    
- `justify-content: space-between` فضای خالی را مدیریت می‌کند.
    
- `align-items: center` عناصر را عمودی تراز می‌کند.
    
- `gap` فاصله بین لینک‌ها را مشخص می‌کند.
    

### **13.2. ساخت Card Layout**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Flexbox Cards</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .container {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }

        .card {
            flex: 1 1 250px;
            padding: 20px;
            background-color: lightgray;
            border-radius: 8px;
        }
    </style>
</head>

<body>

    <div class="container">

        <div class="card">
            <h2>HTML</h2>
            <p>Learn HTML fundamentals.</p>
        </div>

        <div class="card">
            <h2>CSS</h2>
            <p>Learn website styling.</p>
        </div>

        <div class="card">
            <h2>JavaScript</h2>
            <p>Learn web programming.</p>
        </div>

    </div>

</body>
</html>
```

در این مثال:

- Container از Flexbox استفاده می‌کند.
    
- `flex-wrap: wrap` اجازه انتقال کارت‌ها به خطوط بعدی را می‌دهد.
    
- `gap` فاصله بین کارت‌ها را مدیریت می‌کند.
    
- `flex: 1 1 250px` اندازه پایه، قابلیت رشد و قابلیت کوچک‌شدن کارت‌ها را مشخص می‌کند.
    

### **13.3. ساخت Layout دو ستونه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Two Column Flexbox</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .container {
            display: flex;
            gap: 20px;
        }

        .sidebar {
            flex: 1;
            background-color: lightblue;
            padding: 20px;
        }

        .content {
            flex: 3;
            background-color: lightgray;
            padding: 20px;
        }
    </style>
</head>

<body>

    <div class="container">

        <aside class="sidebar">
            <h2>Sidebar</h2>
        </aside>

        <main class="content">
            <h2>Main Content</h2>
            <p>This is the main content area.</p>
        </main>

    </div>

</body>
</html>
```

در این مثال:

- Sidebar دارای مقدار `flex: 1` است.
    
- Main Content دارای مقدار `flex: 3` است.
    
- فضای موجود تقریباً با نسبت `1:3` بین دو عنصر توزیع می‌شود.
    

### **13.4. ساخت Layout کامل صفحه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Flexbox Website Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        header {
            background-color: #333;
            color: white;
            padding: 25px;
            text-align: center;
        }

        nav {
            display: flex;
            gap: 20px;
            padding: 15px;
            background-color: #555;
        }

        nav a {
            color: white;
            text-decoration: none;
        }

        .layout {
            display: flex;
            gap: 20px;
            padding: 20px;
        }

        main {
            flex: 3;
            padding: 20px;
            background-color: #eee;
        }

        aside {
            flex: 1;
            padding: 20px;
            background-color: lightblue;
        }

        footer {
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }
    </style>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>

    <div class="layout">

        <main>
            <h2>Main Content</h2>
            <p>Website main content goes here.</p>
        </main>

        <aside>
            <h2>Sidebar</h2>
            <p>Additional information.</p>
        </aside>

    </div>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>
</html>
```

در این Layout:

- Header در بالای صفحه قرار دارد.
    
- Navigation با Flexbox ساخته شده است.
    
- Main و Aside در کنار یکدیگر قرار گرفته‌اند.
    
- Footer در پایین صفحه قرار دارد.
    
- برای ساخت ستون‌ها نیازی به Float یا Clearfix نداریم.
    

## **14. Responsive Design با Flexbox**

یکی از مزایای Flexbox این است که می‌توان با استفاده از ویژگی‌های آن، Layoutهای واکنش‌گرا ایجاد کرد.

برای مثال، می‌توانیم در دسکتاپ عناصر را در یک ردیف و در موبایل آن‌ها را به‌صورت عمودی نمایش دهیم.

### **Example**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Responsive Flexbox</title>

    <style>
        * {
            box-sizing: border-box;
        }

        .container {
            display: flex;
            gap: 20px;
        }

        .item {
            flex: 1;
            padding: 30px;
            background-color: lightblue;
        }

        @media (max-width: 600px) {
            .container {
                flex-direction: column;
            }
        }
    </style>
</head>

<body>

    <div class="container">

        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>

    </div>

</body>
</html>
```

رفتار صفحه:

- در نمایشگرهای بزرگ، عناصر به‌صورت افقی قرار می‌گیرند.
    
- در نمایشگرهایی با عرض حداکثر `600px`، عناصر به‌صورت عمودی نمایش داده می‌شوند.
    

### **استفاده از Flex-wrap برای Responsive Design**

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 250px;
}
```

در این حالت، کارت‌ها بر اساس فضای موجود در یک یا چند ردیف قرار می‌گیرند.

مزیت این روش آن است که در بسیاری از شرایط، بدون نیاز به تعریف Media Query برای هر اندازه مشخص، چیدمان به‌صورت منعطف تغییر می‌کند.

## **15. مزایا و معایب Flexbox**

### **مزایا (Pros)**

- **طراحی‌شده برای Layout:** برخلاف Float، Flexbox از ابتدا برای چیدمان عناصر طراحی شده است.
    
- **تراز آسان:** تراز کردن افقی و عمودی عناصر بسیار ساده است.
    
- **ستون‌های هم‌ارتفاع:** آیتم‌های یک ردیف به‌صورت پیش‌فرض می‌توانند ارتفاع یکسان داشته باشند.
    
- **اندازه‌های منعطف:** عناصر می‌توانند با استفاده از Grow و Shrink فضای موجود را مدیریت کنند.
    
- **مدیریت فاصله:** ویژگی `gap` فاصله بین عناصر را بدون نیاز به Marginهای متعدد مدیریت می‌کند.
    
- **بدون نیاز به Clearfix:** Container به دلیل فرزندان Flex دچار مشکل Collapsed Parent نمی‌شود.
    
- **Responsive Design:** با استفاده از Wrap و Direction می‌توان چیدمان را به‌آسانی تغییر داد.
    
- **تغییر ترتیب بصری:** ویژگی `order` امکان تغییر ترتیب نمایشی عناصر را فراهم می‌کند.
    
- **پشتیبانی گسترده:** Flexbox در مرورگرهای مدرن پشتیبانی می‌شود.
    

### **معایب (Cons)**

- **یک‌بعدی بودن:** Flexbox در هر لحظه یک ردیف یا ستون را مدیریت می‌کند.
    
- **محدودیت در Gridهای پیچیده:** برای هماهنگ کردن دقیق ردیف‌ها و ستون‌ها، CSS Grid انتخاب مناسب‌تری است.
    
- **پیچیدگی برخی ویژگی‌ها:** ویژگی‌هایی مانند `flex-grow`، `flex-shrink` و `flex-basis` در ابتدا ممکن است گیج‌کننده باشند.
    
- **رفتار اندازه‌ها:** محدودیت‌های Min/Max و محتوای طولانی می‌توانند باعث شوند اندازه عناصر متفاوت از انتظار باشد.
    
- **تفاوت ترتیب بصری و DOM:** استفاده نامناسب از `order` ممکن است تجربه کاربران صفحه‌کلید و Screen Reader را مختل کند.
    

**نتیجه:** Flexbox برای بخش‌هایی از صفحه مانند Navigation، ردیف کارت‌ها، دکمه‌ها و تراز کردن محتوا بسیار مناسب است. برای Layoutهای دوبعدی و پیچیده معمولاً ترکیب Flexbox و Grid انتخاب بهتری خواهد بود.

## **16. اشتباهات رایج (Common Mistakes)**

### **16.1. فراموش کردن Display Flex**

اشتباه:

```
.container {
    justify-content: center;
}
```

درست:

```
.container {
    display: flex;
    justify-content: center;
}
```

ویژگی‌های Flexbox باید روی یک Flex Container اعمال شوند.

### **16.2. اشتباه گرفتن Main Axis و Cross Axis**

بسیاری از افراد تصور می‌کنند `justify-content` همیشه افقی و `align-items` همیشه عمودی است.

این تصور اشتباه است.

```
.container {
    display: flex;
    flex-direction: column;
}
```

در این حالت:

- `justify-content` در جهت عمودی عمل می‌کند.
    
- `align-items` در جهت افقی عمل می‌کند.
    

### **16.3. استفاده از Align-content برای یک خط**

```
.container {
    display: flex;
    align-content: center;
}
```

اگر Container فقط یک خط داشته باشد، `align-content` معمولاً تأثیری ندارد.

برای تراز کردن آیتم‌ها در یک خط از `align-items` استفاده کنید.

### **16.4. فراموش کردن Flex-wrap**

اگر تعداد زیادی کارت داشته باشیم و از `flex-wrap: wrap` استفاده نکنیم، ممکن است عناصر کوچک شوند یا از فضای مورد انتظار خارج شوند.

درست:

```
.container {
    display: flex;
    flex-wrap: wrap;
}
```

### **16.5. اشتباه در استفاده از Flex-grow**

```
.item {
    flex-grow: 1;
}
```

این ویژگی به معنی تعیین عرض 100 درصد برای عنصر نیست؛ بلکه مشخص می‌کند عنصر چه سهمی از فضای آزاد Container را دریافت کند.

### **16.6. تصور اینکه Flex-basis همیشه Width است**

```
.item {
    flex-basis: 200px;
}
```

Flex-basis اندازه پایه را در محور اصلی تعیین می‌کند.

بنابراین:

- در `row` معمولاً با Width مرتبط است.
    
- در `column` معمولاً با Height مرتبط است.
    

### **16.7. استفاده نامناسب از Order**

```
.item1 {
    order: 3;
}

.item2 {
    order: 1;
}

.item3 {
    order: 2;
}
```

این کد ترتیب بصری را تغییر می‌دهد؛ اما ترتیب HTML را تغییر نمی‌دهد.

برای حفظ تجربه مناسب کاربران، بهتر است ترتیب HTML نیز منطقی باشد.

### **16.8. نادیده گرفتن Min-width**

گاهی یک Flex Item به دلیل محتوای طولانی کوچک نمی‌شود و باعث Overflow می‌شود.

یکی از راه‌حل‌های رایج:

```
.item {
    min-width: 0;
}
```

این ویژگی اجازه می‌دهد آیتم در محور افقی کوچک‌تر شود و محتوای آن مطابق قوانین شکستن متن مدیریت شود.

برای متن‌های طولانی نیز می‌توان از موارد زیر استفاده کرد:

```
.item {
    overflow-wrap: anywhere;
}
```

### **16.9. تصور اینکه Flexbox جایگزین کامل Grid است**

Flexbox برای Layoutهای یک‌بعدی طراحی شده است؛ اما Grid برای مدیریت هم‌زمان ردیف‌ها و ستون‌ها مناسب‌تر است.

انتخاب ابزار مناسب باید بر اساس ساختار Layout انجام شود.

## **17. نکات کلیدی (Key Notes)**

- Flexbox یک سیستم Layout یک‌بعدی در CSS است.
    
- برای فعال کردن Flexbox از `display: flex` استفاده می‌کنیم.
    
- عنصر والد Flex Container نام دارد.
    
- فرزندان مستقیم Flex Container، Flex Item هستند.
    
- `flex-direction` جهت چیدمان عناصر را تعیین می‌کند.
    
- `justify-content` عناصر را در Main Axis تراز می‌کند.
    
- `align-items` عناصر را در Cross Axis تراز می‌کند.
    
- `flex-wrap` امکان انتقال عناصر به خط جدید را فراهم می‌کند.
    
- `flex-flow` ترکیبی از `flex-direction` و `flex-wrap` است.
    
- `align-content` نحوه توزیع خطوط را در Cross Axis مدیریت می‌کند.
    
- `gap` فاصله بین آیتم‌ها را مشخص می‌کند.
    
- `order` ترتیب بصری Flex Itemها را تغییر می‌دهد.
    
- `flex-grow` میزان رشد آیتم را مشخص می‌کند.
    
- `flex-shrink` میزان کوچک‌شدن آیتم را مدیریت می‌کند.
    
- `flex-basis` اندازه اولیه آیتم را در محور اصلی تعیین می‌کند.
    
- `flex` ترکیبی از Grow، Shrink و Basis است.
    
- `align-self` تراز یک آیتم را به‌صورت مستقل تنظیم می‌کند.
    
- برای مرکز کردن یک عنصر می‌توان از ترکیب `justify-content: center` و `align-items: center` استفاده کرد.
    
- Flexbox برای Navigation، Card Layout و چیدمان‌های یک‌بعدی مناسب است.
    
- برای Layoutهای دوبعدی و پیچیده، CSS Grid انتخاب مناسب‌تری است.
    

## **18. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Flexbox|سیستم چیدمان انعطاف‌پذیر CSS|
|Flexible Box Layout|مدل چیدمان جعبه‌ای انعطاف‌پذیر|
|Flex Container|عنصر والد Flexbox|
|Flex Item|فرزند مستقیم Flex Container|
|Main Axis|محور اصلی چیدمان|
|Cross Axis|محور متقاطع و عمود بر محور اصلی|
|Main Size|اندازه عنصر در محور اصلی|
|Cross Size|اندازه عنصر در محور متقاطع|
|Flex Direction|جهت قرارگیری عناصر|
|Justify Content|تراز عناصر در محور اصلی|
|Align Items|تراز آیتم‌ها در محور متقاطع|
|Flex Wrap|انتقال عناصر به خطوط جدید|
|Align Content|توزیع خطوط در محور متقاطع|
|Gap|فاصله بین عناصر|
|Flex Grow|میزان رشد عنصر|
|Flex Shrink|میزان کوچک‌شدن عنصر|
|Flex Basis|اندازه اولیه عنصر|
|Align Self|تراز مستقل یک آیتم|
|Order|ترتیب بصری آیتم|
|One-dimensional Layout|چیدمان یک‌بعدی|
|Responsive Design|طراحی واکنش‌گرا|
|Flexibility|انعطاف‌پذیری|
|Shorthand|ویژگی ترکیبی|
|Overflow|خارج شدن محتوا از محدوده|
|DOM Order|ترتیب عناصر در ساختار HTML|

## **19. تمرین‌ها (Exercises)**

### **تمرین 1: فعال‌سازی Flexbox**

یک Container با 3 فرزند ایجاد کنید و با استفاده از `display: flex` آن‌ها را در یک ردیف قرار دهید.

### **تمرین 2: Flex-direction**

یک Container بسازید و با استفاده از `flex-direction: column` عناصر را به‌صورت عمودی قرار دهید.

### **تمرین 3: Row-reverse**

ترتیب بصری 3 عنصر را با استفاده از `row-reverse` معکوس کنید.

### **تمرین 4: Justify-content**

یک Container بسازید و مقادیر زیر را به‌صورت جداگانه آزمایش کنید:

- `flex-start`
    
- `flex-end`
    
- `center`
    
- `space-between`
    
- `space-around`
    
- `space-evenly`
    

### **تمرین 5: Align-items**

یک Container با ارتفاع مشخص ایجاد کنید و با استفاده از `align-items` عناصر را در ابتدا، انتها و مرکز محور متقاطع قرار دهید.

### **تمرین 6: Flex-wrap**

یک Container با عرض محدود ایجاد کنید و با استفاده از `flex-wrap: wrap` اجازه دهید عناصر به خطوط جدید منتقل شوند.

### **تمرین 7: Flex-flow**

با استفاده از ویژگی `flex-flow` یک Layout عمودی ایجاد کنید که امکان انتقال عناصر به خط جدید را داشته باشد.

### **تمرین 8: Align-content**

یک Container چندخطی ایجاد کنید و مقادیر مختلف `align-content` را آزمایش کنید.

### **تمرین 9: Gap**

بین 3 کارت فاصله افقی و عمودی ایجاد کنید.

### **تمرین 10: Order**

ترتیب بصری 3 آیتم را با استفاده از ویژگی `order` تغییر دهید.

### **تمرین 11: Flex-grow**

یک Container با 3 آیتم ایجاد کنید که مقادیر `flex-grow` آن‌ها به‌ترتیب برابر با `1`، `2` و `1` باشد.

### **تمرین 12: Flex-shrink**

یک Container با عرض محدود ایجاد کنید و رفتار `flex-shrink` را برای 3 آیتم بررسی کنید.

### **تمرین 13: Flex-basis**

برای 3 آیتم اندازه پایه متفاوت تعریف کنید و رفتار آن‌ها را بررسی کنید.

### **تمرین 14: Align-self**

یک Container با `align-items: flex-start` ایجاد کنید و یکی از آیتم‌ها را با `align-self: center` در مرکز قرار دهید.

### **تمرین 15: Center Layout**

یک عنصر را با استفاده از Flexbox در مرکز افقی و عمودی Container قرار دهید.

### **تمرین 16: Navigation Bar**

یک Navigation Bar بسازید که:

- Logo در سمت چپ قرار بگیرد.
    
- لینک‌ها در سمت راست باشند.
    
- تمام عناصر در مرکز عمودی قرار بگیرند.
    
- فاصله لینک‌ها با Gap تنظیم شود.
    

### **تمرین 17: Card Layout**

یک Layout شامل 6 کارت بسازید که:

- از Flexbox استفاده کند.
    
- در صورت کمبود فضا به خطوط جدید منتقل شود.
    
- فاصله کارت‌ها با Gap مشخص شود.
    
- کارت‌ها بتوانند فضای موجود را به‌صورت منعطف اشغال کنند.
    

### **تمرین 18: Two Column Layout**

یک Layout دو ستونه بسازید که:

- Sidebar یک قسمت از فضای موجود را بگیرد.
    
- Main Content سه قسمت از فضای موجود را بگیرد.
    
- بین دو بخش فاصله وجود داشته باشد.
    

### **تمرین 19: Responsive Layout**

یک Layout سه‌ستونه بسازید که در موبایل به یک ستون تبدیل شود.

### **تمرین 20: مقایسه Flexbox و Grid**

یک Layout شامل 6 کارت را با Flexbox و Grid پیاده‌سازی کنید و تفاوت رفتار ردیف‌ها و ستون‌ها را بررسی کنید.

## **20. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<style>
    .container {
        display: flex;
    }
</style>

<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

### **پاسخ تمرین 2**

```
.container {
    display: flex;
    flex-direction: column;
}
```

### **پاسخ تمرین 3**

```
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

### **پاسخ تمرین 4**

```
.container {
    display: flex;
    justify-content: space-between;
}
```

برای بررسی سایر مقادیر، مقدار `space-between` را با مقادیر دیگر جایگزین کنید.

### **پاسخ تمرین 5**

```
.container {
    display: flex;
    align-items: center;
    height: 250px;
}
```

### **پاسخ تمرین 6**

```
.container {
    display: flex;
    flex-wrap: wrap;
    width: 400px;
}
```

### **پاسخ تمرین 7**

```
.container {
    display: flex;
    flex-flow: column wrap;
    height: 300px;
}
```

### **پاسخ تمرین 8**

```
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
    height: 400px;
}
```

### **پاسخ تمرین 9**

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px 30px;
}
```

### **پاسخ تمرین 10**

```
.item1 {
    order: 3;
}

.item2 {
    order: 1;
}

.item3 {
    order: 2;
}
```

### **پاسخ تمرین 11**

```
.item1 {
    flex-grow: 1;
}

.item2 {
    flex-grow: 2;
}

.item3 {
    flex-grow: 1;
}
```

### **پاسخ تمرین 12**

```
.container {
    display: flex;
    width: 400px;
}

.item {
    flex-basis: 200px;
}

.item1 {
    flex-shrink: 0;
}

.item2 {
    flex-shrink: 1;
}

.item3 {
    flex-shrink: 2;
}
```

### **پاسخ تمرین 13**

```
.container {
    display: flex;
}

.item1 {
    flex-basis: 100px;
}

.item2 {
    flex-basis: 200px;
}

.item3 {
    flex-basis: 300px;
}
```

### **پاسخ تمرین 14**

```
.container {
    display: flex;
    align-items: flex-start;
}

.item2 {
    align-self: center;
}
```

### **پاسخ تمرین 15**

```
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 300px;
}
```

### **پاسخ تمرین 16**

```
<style>
    nav {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 20px;
        background-color: #333;
    }

    .logo {
        color: white;
    }

    .links {
        display: flex;
        gap: 20px;
    }

    .links a {
        color: white;
        text-decoration: none;
    }
</style>

<nav>
    <div class="logo">My Website</div>

    <div class="links">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </div>
</nav>
```

### **پاسخ تمرین 17**

```
<style>
    .container {
        display: flex;
        flex-wrap: wrap;
        gap: 20px;
    }

    .card {
        flex: 1 1 250px;
        padding: 20px;
        background-color: lightgray;
    }
</style>

<div class="container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
    <div class="card">Card 4</div>
    <div class="card">Card 5</div>
    <div class="card">Card 6</div>
</div>
```

### **پاسخ تمرین 18**

```
.container {
    display: flex;
    gap: 20px;
}

.sidebar {
    flex: 1;
}

.main {
    flex: 3;
}
```

### **پاسخ تمرین 19**

```
.container {
    display: flex;
    gap: 20px;
}

.column {
    flex: 1;
}

@media (max-width: 600px) {
    .container {
        flex-direction: column;
    }
}
```

### **پاسخ تمرین 20**

**Flexbox:**

```
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 250px;
}
```

**Grid:**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

تفاوت اصلی این است که Flexbox هر خط را به‌صورت مستقل مدیریت می‌کند؛ اما Grid امکان هماهنگ کردن ساختار ردیف‌ها و ستون‌ها را فراهم می‌کند.

## **21. پروژه کوچک (Mini Project)**

### **پروژه: طراحی صفحه اصلی یک وب‌سایت آموزشی با Flexbox**

یک صفحه وب برای یک وب‌سایت آموزشی طراحی کنید که از Flexbox برای چیدمان بخش‌های مختلف استفاده کند.

**الزامات پروژه:**

1. یک Header شامل Logo و عنوان وب‌سایت ایجاد کنید.
    
2. یک Navigation Bar با لینک‌های مختلف بسازید.
    
3. بخش اصلی صفحه را به دو قسمت Main Content و Sidebar تقسیم کنید.
    
4. در بخش Main Content حداقل 3 کارت آموزشی قرار دهید.
    
5. برای چیدمان کارت‌ها از Flexbox استفاده کنید.
    
6. بین کارت‌ها از `gap` استفاده کنید.
    
7. کارت‌ها باید در صورت کمبود فضا به خطوط جدید منتقل شوند.
    
8. برای مرکز کردن برخی عناصر از `justify-content` و `align-items` استفاده کنید.
    
9. یک Footer در پایین صفحه ایجاد کنید.
    
10. صفحه را با Media Query برای موبایل Responsive کنید.
    
11. در موبایل، Navigation و ستون‌های اصلی باید چیدمان مناسبی داشته باشند.
    
12. از HTML Semantic مانند `header`، `nav`، `main`، `aside` و `footer` استفاده کنید.
    

**هدف پروژه:** تسلط بر Flex Container، Flex Item، Direction، Alignment، Wrapping، Gap و Responsive Design.

## **22. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. Flexbox چیست و چه کاربردی در CSS دارد؟
    
2. تفاوت Flexbox و Float چیست؟
    
3. چگونه یک Flex Container ایجاد می‌کنیم؟
    
4. Flex Item چیست؟
    
5. تفاوت Flex Container و Flex Item چیست؟
    
6. Main Axis و Cross Axis چه مفهومی دارند؟
    
7. ویژگی `flex-direction` چه کاربردی دارد؟
    
8. تفاوت `row` و `row-reverse` چیست؟
    
9. تفاوت `column` و `column-reverse` چیست؟
    
10. ویژگی `justify-content` چه کاری انجام می‌دهد؟
    
11. تفاوت `space-between` و `space-around` چیست؟
    
12. تفاوت `space-around` و `space-evenly` چیست؟
    
13. ویژگی `align-items` چه کاربردی دارد؟
    
14. تفاوت `align-items` و `align-content` چیست؟
    
15. ویژگی `flex-wrap` چه کاربردی دارد؟
    
16. تفاوت `nowrap` و `wrap` چیست؟
    
17. ویژگی `flex-flow` ترکیبی از کدام ویژگی‌هاست؟
    
18. ویژگی `gap` چه کاربردی دارد؟
    
19. تفاوت `row-gap` و `column-gap` چیست؟
    
20. ویژگی `order` چه کاری انجام می‌دهد؟
    
21. ویژگی `flex-grow` چه مفهومی دارد؟
    
22. ویژگی `flex-shrink` چه کاربردی دارد؟
    
23. ویژگی `flex-basis` چه چیزی را مشخص می‌کند؟
    
24. ویژگی `flex` ترکیبی از کدام ویژگی‌هاست؟
    
25. تفاوت `align-self` و `align-items` چیست؟
    
26. چگونه یک عنصر را در مرکز افقی و عمودی Container قرار می‌دهیم؟
    
27. چگونه با Flexbox یک Navigation Bar ایجاد می‌کنیم؟
    
28. چگونه با Flexbox یک Card Layout واکنش‌گرا می‌سازیم؟
    
29. چرا Flexbox برای ساخت Layoutهای یک‌بعدی مناسب است؟
    
30. تفاوت Flexbox و CSS Grid چیست؟
    
31. چرا استفاده از `order` ممکن است برای Accessibility مشکل ایجاد کند؟
    
32. چرا Flexbox به Clearfix نیاز ندارد؟
    
33. چه زمانی باید از Flexbox به‌جای Grid استفاده کنیم؟
    

## **23. جمع‌بندی (Summary)**

در این فصل با Flexbox و کاربرد آن در طراحی Layout صفحات وب آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:

- Flexbox یک سیستم چیدمان یک‌بعدی در CSS است.
    
- با `display: flex` یک Flex Container ایجاد می‌کنیم.
    
- فرزندان مستقیم Container به Flex Item تبدیل می‌شوند.
    
- `flex-direction` جهت قرارگیری عناصر را مشخص می‌کند.
    
- `justify-content` عناصر را در محور اصلی تراز می‌کند.
    
- `align-items` عناصر را در محور متقاطع تراز می‌کند.
    
- `flex-wrap` امکان انتقال عناصر به خطوط جدید را فراهم می‌کند.
    
- `flex-flow` ترکیبی از Direction و Wrap است.
    
- `align-content` نحوه توزیع خطوط را مدیریت می‌کند.
    
- `gap` فاصله بین عناصر را مشخص می‌کند.
    
- `order` ترتیب بصری عناصر را تغییر می‌دهد.
    
- `flex-grow` و `flex-shrink` رشد و کوچک‌شدن عناصر را کنترل می‌کنند.
    
- `flex-basis` اندازه اولیه عنصر را مشخص می‌کند.
    
- `align-self` تراز مستقل یک Flex Item را تعیین می‌کند.
    
- Flexbox برای Navigation Bar، Card Layout، تراز کردن عناصر و طراحی واکنش‌گرا بسیار کاربردی است.
    

### **خلاصه ویژگی‌های مهم Flexbox**

|ویژگی|محل استفاده|کاربرد|
|---|---|---|
|`display`|Container|فعال‌سازی Flexbox|
|`flex-direction`|Container|تعیین جهت|
|`justify-content`|Container|تراز در محور اصلی|
|`align-items`|Container|تراز در محور متقاطع|
|`flex-wrap`|Container|مدیریت خطوط|
|`flex-flow`|Container|ترکیب Direction و Wrap|
|`align-content`|Container|توزیع خطوط|
|`gap`|Container|فاصله بین آیتم‌ها|
|`order`|Item|ترتیب بصری|
|`flex-grow`|Item|رشد آیتم|
|`flex-shrink`|Item|کوچک‌شدن آیتم|
|`flex-basis`|Item|اندازه پایه|
|`flex`|Item|ترکیب Grow، Shrink و Basis|
|`align-self`|Item|تراز مستقل|

---