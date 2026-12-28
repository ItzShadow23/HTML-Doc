# **فصل 51 - HTML Layout - CSS Grid**

## **1. مقدمه**

در طراحی صفحات وب، یکی از مهم‌ترین موضوعات، چیدمان (Layout) عناصر در کنار یکدیگر است. برای مثال، یک وب‌سایت معمولاً از بخش‌های زیر تشکیل می‌شود:

- Header: سربرگ صفحه
    
- Navigation: منوی ناوبری
    
- Main: محتوای اصلی
    
- Sidebar: نوار کناری
    
- Footer: پاصفحه
    

برای ایجاد چنین ساختارهایی می‌توان از روش‌های مختلف CSS استفاده کرد. دو ابزار مهم برای این کار عبارت‌اند از:

- **CSS Flexbox:** برای چیدمان یک‌بعدی؛ یعنی در یک ردیف یا یک ستون.
    
- **CSS Grid:** برای چیدمان دوبعدی؛ یعنی کنترل هم‌زمان ردیف‌ها و ستون‌ها.
    

در این فصل با CSS Grid آشنا می‌شویم و یاد می‌گیریم چگونه با استفاده از آن، ساختارهای منظم، منعطف و واکنش‌گرا (Responsive) ایجاد کنیم.

### **CSS Grid چیست؟**

CSS Grid یک سیستم چیدمان دوبعدی (Two-Dimensional Layout System) در CSS است که امکان قرار دادن عناصر را در قالب ردیف‌ها (Rows) و ستون‌ها (Columns) فراهم می‌کند.

برای فعال‌کردن Grid کافی است ویژگی `display` را روی مقدار `grid` قرار دهیم:

```
.container {
    display: grid;
}
```

با این کار، عنصر دارای کلاس `container` به یک **Grid Container** تبدیل می‌شود و فرزندان مستقیم آن به **Grid Items** تبدیل می‌شوند.

## **2. تفاوت CSS Grid و Flexbox**

هر دو ابزار برای ساخت Layout استفاده می‌شوند، اما هدف اصلی آن‌ها متفاوت است.

|ویژگی|Flexbox|CSS Grid|
|---|---|---|
|نوع چیدمان|یک‌بعدی|دوبعدی|
|محورهای اصلی|یک محور اصلی و یک محور متقاطع|ردیف و ستون|
|کنترل ردیف و ستون|معمولاً جداگانه|هم‌زمان|
|کاربرد مناسب|منو، دکمه‌ها، ردیف کارت‌ها|ساختار کلی صفحه، گالری، شبکه کارت‌ها|
|کنترل ساختار|بیشتر بر اساس محتوا|بیشتر بر اساس ساختار تعریف‌شده|
|تعریف ناحیه‌های صفحه|محدودتر|با `grid-template-areas`|

**چه زمانی از Grid استفاده کنیم؟**

- زمانی که به چیدمان هم‌زمان ردیف‌ها و ستون‌ها نیاز داریم.
    
- زمانی که می‌خواهیم بخش‌های مختلف یک صفحه را در موقعیت‌های مشخص قرار دهیم.
    
- زمانی که قصد ساخت گالری تصاویر یا شبکه کارت‌ها را داریم.
    
- زمانی که می‌خواهیم ساختار صفحه را با تغییر اندازه صفحه بازطراحی کنیم.
    

**چه زمانی Flexbox مناسب‌تر است؟**

- زمانی که عناصر باید در یک ردیف یا ستون مرتب شوند.
    
- برای ساخت Navigation Bar.
    
- برای مرتب‌کردن دکمه‌ها و آیتم‌های یک منو.
    
- برای ترازکردن محتوا در یک جهت.
    

یک روش رایج و کاربردی این است که از Grid برای ساختار اصلی صفحه و از Flexbox برای چیدمان اجزای داخلی بخش‌ها استفاده کنیم.

## **3. مفاهیم اصلی CSS Grid**

برای یادگیری Grid باید ابتدا با چند مفهوم پایه آشنا شویم.

### **3.1. Grid Container**

عنصری که ویژگی `display: grid` یا `display: inline-grid` دارد، Grid Container نامیده می‌شود.

```
<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

```
.container {
    display: grid;
}
```

در این مثال، عنصر `container` یک Grid Container است.

### **3.2. Grid Items**

فرزندان مستقیم Grid Container، Grid Item نام دارند.

```
<div class="container">
    <div>Item 1</div>
    <div>Item 2</div>
    <div>Item 3</div>
</div>
```

در این ساختار:

- `container` یک Grid Container است.
    
- سه عنصر `div` داخل آن Grid Item هستند.
    

نکته: عناصری که درون یک Grid Item قرار دارند، به‌صورت خودکار Grid Item محسوب نمی‌شوند؛ فقط فرزندان مستقیم Grid Container چنین وضعیتی دارند.

### **3.3. Grid Lines**

Grid Lines خطوط فرضی یا مرزهایی هستند که ردیف‌ها و ستون‌های Grid را از یکدیگر جدا می‌کنند.

[How to Create a Perfect CSS Grid on Your Website [Sample Layouts]](https://images.openai.com/static-rsc-4/s83lrj1XFqOpKGw_jhrxhC3bPdS87Cd5FYacc5cmAKGOkk0_NqOzkZnunCtG0I83LN8t2bXPuyOMFaVF96SnDYNZpIPrKtsTddKTwgM6GQ0lVttgy1d46LQPf2OATCwH-2DyZUZx7e_Dk0EPtEbWE0_GPutug4r7nbHtzhgfQfQ?purpose=inline)

[blog.hubspot.com](https://blog.hubspot.com/website/css-grid?utm_source=chatgpt.com)

این خطوط برای تعیین محل قرارگیری عناصر استفاده می‌شوند.

برای مثال، اگر Grid دارای 3 ستون باشد، به 4 خط عمودی نیاز دارد؛ زیرا خطوط در ابتدا، بین ستون‌ها و در انتهای آن‌ها قرار می‌گیرند.

### **3.4. Grid Tracks**

Grid Track به فضای بین دو Grid Line متوالی گفته می‌شود.

دو نوع Track داریم:

- Column Track: فضای مربوط به یک ستون.
    
- Row Track: فضای مربوط به یک ردیف.
    

### **3.5. Grid Cell**

Grid Cell کوچک‌ترین واحد مستطیلی در ساختار Grid است که از تقاطع یک ردیف و یک ستون ایجاد می‌شود.

برای مثال، اگر Grid دارای 3 ستون و 2 ردیف باشد، در مجموع 6 Grid Cell خواهیم داشت.

### **3.6. Grid Area**

Grid Area ناحیه‌ای است که می‌تواند شامل یک یا چند سلول مجاور باشد.

یک Grid Item می‌تواند فقط یک سلول را اشغال کند یا با استفاده از ویژگی‌های مربوط به خطوط و نواحی، چند سلول را در اختیار بگیرد.

## **4. ایجاد اولین Grid**

برای ایجاد Grid ابتدا باید یک Container تعریف کنیم و سپس فرزندان آن را داخل Grid قرار دهیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Grid</title>

    <style>
        .container {
            display: grid;
            grid-template-columns: 200px 200px 200px;
            gap: 10px;
        }

        .item {
            background-color: lightblue;
            padding: 20px;
            text-align: center;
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
        <div class="item">Item 6</div>
    </div>

</body>
</html>
```

در این مثال:

- `display: grid` سیستم Grid را فعال می‌کند.
    
- `grid-template-columns` سه ستون ایجاد می‌کند.
    
- هر ستون عرضی برابر با `200px` دارد.
    
- `gap` فاصله بین آیتم‌ها را مشخص می‌کند.
    
- آیتم‌ها به‌صورت خودکار در ردیف‌های بعدی قرار می‌گیرند.
    

## **5. تعریف ستون‌ها با grid-template-columns**

ویژگی `grid-template-columns` تعداد و اندازه ستون‌های Grid را مشخص می‌کند.

### **5.1. تعریف ستون با پیکسل**

```
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

در این مثال 3 ستون با عرض ثابت `200px` ایجاد می‌شود.

### **5.2. ستون‌هایی با اندازه متفاوت**

```
.container {
    display: grid;
    grid-template-columns: 100px 200px 300px;
}
```

اندازه ستون‌ها به‌ترتیب برابر با `100px`، `200px` و `300px` خواهد بود.

### **5.3. استفاده از درصد**

```
.container {
    display: grid;
    grid-template-columns: 25% 50% 25%;
}
```

در این مثال:

- ستون اول 25 درصد عرض Container را می‌گیرد.
    
- ستون دوم 50 درصد عرض Container را می‌گیرد.
    
- ستون سوم 25 درصد عرض Container را می‌گیرد.
    

مجموع درصدها برابر با 100 درصد است.

نکته: استفاده از درصد به همراه `gap` ممکن است باعث شود مجموع عرض ستون‌ها و فاصله‌ها از عرض Container بیشتر شود. بنابراین باید فضای فاصله‌ها را نیز در محاسبه در نظر گرفت.

### **5.4. استفاده از واحد fr**

واحد `fr` مخفف Fraction است و سهمی از فضای آزاد Grid را مشخص می‌کند.

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

در این مثال فضای آزاد بین 3 ستون به‌صورت مساوی تقسیم می‌شود.

مثال با اندازه‌های متفاوت:

```
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

نسبت اندازه ستون‌ها برابر با `1:2:1` است.

یعنی:

- ستون اول یک سهم می‌گیرد.
    
- ستون دوم دو سهم می‌گیرد.
    
- ستون سوم یک سهم می‌گیرد.
    

در نتیجه ستون دوم دو برابر هر یک از ستون‌های دیگر عرض خواهد داشت.

مثال دیگر:

```
.container {
    display: grid;
    grid-template-columns: 200px 1fr 100px;
}
```

در این مثال:

- ستون اول عرض ثابت `200px` دارد.
    
- ستون سوم عرض ثابت `100px` دارد.
    
- ستون دوم فضای باقی‌مانده را دریافت می‌کند.
    

نکته مهم: واحد `fr` با درصد یکسان نیست. `fr` فضای آزاد باقی‌مانده در Grid را تقسیم می‌کند، درحالی‌که درصد نسبت به اندازه Container محاسبه می‌شود.

## **6. استفاده از repeat()**

اگر چند ستون یا ردیف اندازه یکسان داشته باشند، نیازی نیست مقدار آن‌ها را چند بار بنویسیم. تابع `repeat()` این کار را ساده می‌کند.

ساختار:

```
grid-template-columns: repeat(count, size);
```

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

این کد معادل کد زیر است:

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

مثال دیگر:

```
.container {
    display: grid;
    grid-template-columns: repeat(4, 150px);
}
```

4 ستون با عرض `150px` ایجاد می‌شود.

همچنین می‌توان از اندازه‌های متفاوت در کنار `repeat()` استفاده کرد:

```
.container {
    display: grid;
    grid-template-columns: 200px repeat(3, 1fr) 100px;
}
```

در این مثال:

- ستون اول `200px` است.
    
- 3 ستون بعدی هرکدام یک سهم از فضای آزاد می‌گیرند.
    
- ستون آخر `100px` است.
    

## **7. استفاده از minmax()**

تابع `minmax()` حداقل و حداکثر اندازه یک Track را مشخص می‌کند.

ساختار:

```
minmax(minimum, maximum)
```

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(150px, 1fr));
}
```

در این مثال:

- هر ستون حداقل `150px` عرض دارد.
    
- هر ستون می‌تواند متناسب با فضای موجود بزرگ‌تر شود.
    
- حداکثر اندازه با `1fr` و فضای آزاد در دسترس تعیین می‌شود.
    

مثال دیگر:

```
.container {
    display: grid;
    grid-template-columns: minmax(200px, 300px) 1fr;
}
```

ستون اول حداقل `200px` و حداکثر `300px` عرض خواهد داشت و ستون دوم فضای باقی‌مانده را می‌گیرد.

## **8. ایجاد Grid واکنش‌گرا با auto-fit و auto-fill**

دو مقدار کاربردی در CSS Grid عبارت‌اند از `auto-fit` و `auto-fill`.

این مقادیر معمولاً همراه با `repeat()` و `minmax()` استفاده می‌شوند.

### **8.1. استفاده از auto-fit**

```
.container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );
    gap: 20px;
}
```

در این مثال:

- Grid تعداد ستون‌های قابل‌قرارگیری در فضای موجود را محاسبه می‌کند.
    
- هر ستون حداقل `200px` عرض دارد.
    
- ستون‌ها می‌توانند بزرگ‌تر شوند.
    
- فضای اضافی بین ستون‌های موجود تقسیم می‌شود.
    

### **8.2. استفاده از auto-fill**

```
.container {
    display: grid;
    grid-template-columns: repeat(
        auto-fill,
        minmax(200px, 1fr)
    );
    gap: 20px;
}
```

`auto-fill` تلاش می‌کند بیشترین تعداد ستون قابل‌قرارگیری را ایجاد کند؛ حتی اگر بعضی از ستون‌ها خالی باقی بمانند.

### **8.3. تفاوت auto-fit و auto-fill**

|ویژگی|auto-fit|auto-fill|
|---|---|---|
|ایجاد Track|تا حد امکان|تا حد امکان|
|Trackهای خالی|معمولاً جمع می‌شوند|فضای آن‌ها حفظ می‌شود|
|فضای اضافی|بین ستون‌های موجود تقسیم می‌شود|ممکن است برای Trackهای خالی باقی بماند|
|کاربرد|شبکه‌ای که آیتم‌ها فضای موجود را پر کنند|زمانی که حفظ ساختار ستون‌ها اهمیت دارد|

مثال کاربردی:

```
.cards {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );
    gap: 16px;
}
```

این روش برای ساخت شبکه کارت‌ها بسیار کاربردی است و معمولاً بدون نیاز به Media Query تعداد ستون‌ها را با عرض صفحه تطبیق می‌دهد.

## **9. تعریف ردیف‌ها با grid-template-rows**

ویژگی `grid-template-rows` تعداد و اندازه ردیف‌های صریح Grid را مشخص می‌کند.

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: 100px 200px;
}
```

در این مثال:

- 3 ستون با اندازه مساوی داریم.
    
- ردیف اول ارتفاع `100px` دارد.
    
- ردیف دوم ارتفاع `200px` دارد.
    

اگر تعداد آیتم‌ها بیشتر از ظرفیت ردیف‌های تعریف‌شده باشد، Grid می‌تواند ردیف‌های ضمنی (Implicit Rows) ایجاد کند.

### **9.1. استفاده از fr برای ردیف‌ها**

```
.container {
    display: grid;
    grid-template-rows: 1fr 2fr 1fr;
    height: 600px;
}
```

در صورت وجود فضای قابل‌تقسیم، نسبت ارتفاع ردیف‌ها `1:2:1` خواهد بود.

نکته: برای تقسیم فضای عمودی با `fr` معمولاً باید ارتفاع Container مشخص باشد یا از یک ساختار والد با اندازه مشخص استفاده شود.

## **10. ردیف‌ها و ستون‌های ضمنی**

گاهی تعداد آیتم‌ها بیشتر از تعداد ردیف‌ها و ستون‌هایی است که به‌صورت صریح تعریف کرده‌ایم.

در این شرایط مرورگر برای قرار دادن آیتم‌های باقی‌مانده، Trackهای ضمنی ایجاد می‌کند.

برای کنترل اندازه این Trackها می‌توان از ویژگی‌های زیر استفاده کرد:

- `grid-auto-rows`
    
- `grid-auto-columns`
    

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 100px;
}
```

در این مثال هر ردیف ضمنی که ایجاد شود، ارتفاع `100px` خواهد داشت.

مثال دیگر:

```
.container {
    display: grid;
    grid-template-rows: 100px;
    grid-auto-rows: minmax(80px, auto);
}
```

ردیف اول ارتفاع `100px` دارد و ردیف‌های ضمنی حداقل ارتفاع `80px` خواهند داشت و می‌توانند متناسب با محتوا بزرگ‌تر شوند.

## **11. تعیین فاصله با gap**

ویژگی `gap` فاصله بین ردیف‌ها و ستون‌های Grid را مشخص می‌کند.

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

در این مثال فاصله بین تمام ردیف‌ها و ستون‌ها `20px` است.

### **11.1. استفاده از row-gap**

برای مشخص‌کردن فاصله بین ردیف‌ها:

```
.container {
    display: grid;
    row-gap: 30px;
}
```

### **11.2. استفاده از column-gap**

برای مشخص‌کردن فاصله بین ستون‌ها:

```
.container {
    display: grid;
    column-gap: 15px;
}
```

### **11.3. تعیین جداگانه فاصله‌ها**

```
.container {
    display: grid;
    row-gap: 30px;
    column-gap: 15px;
}
```

همچنین می‌توان از شکل خلاصه استفاده کرد:

```
.container {
    display: grid;
    gap: 30px 15px;
}
```

در این حالت:

- مقدار اول فاصله ردیف‌ها است.
    
- مقدار دوم فاصله ستون‌ها است.
    

نکته: `gap` فقط فاصله بین Trackها را تعیین می‌کند و فضای داخلی عناصر را تغییر نمی‌دهد. برای فضای داخلی از `padding` استفاده می‌کنیم.

## **12. تراز کردن Grid Items**

CSS Grid ابزارهای مختلفی برای ترازکردن آیتم‌ها در سلول‌های Grid دارد.

### **12.1. ویژگی justify-items**

ویژگی `justify-items` تراز افقی آیتم‌ها را در سلول‌های Grid کنترل می‌کند.

مقادیر رایج:

- `start`
    
- `end`
    
- `center`
    
- `stretch`
    

مثال:

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    justify-items: center;
}
```

تمام آیتم‌ها در جهت افقی در مرکز سلول خود قرار می‌گیرند.

### **12.2. ویژگی align-items**

ویژگی `align-items` تراز عمودی آیتم‌ها را در سلول‌های Grid کنترل می‌کند.

```
.container {
    display: grid;
    align-items: center;
}
```

مقادیر رایج:

- `start`
    
- `end`
    
- `center`
    
- `stretch`
    

### **12.3. ویژگی place-items**

ویژگی `place-items` شکل خلاصه‌ای برای تنظیم هم‌زمان `align-items` و `justify-items` است.

ساختار:

```
place-items: align-value justify-value;
```

مثال:

```
.container {
    display: grid;
    place-items: center;
}
```

در این مثال آیتم‌ها در هر دو جهت افقی و عمودی در مرکز سلول خود قرار می‌گیرند.

مثال دیگر:

```
.container {
    display: grid;
    place-items: center start;
}
```

در این حالت:

- مقدار اول مربوط به `align-items` است.
    
- مقدار دوم مربوط به `justify-items` است.
    

## **13. تراز کردن کل Grid در Container**

گاهی می‌خواهیم خود مجموعه ردیف‌ها و ستون‌ها را در فضای Container تراز کنیم، نه اینکه فقط آیتم‌های داخل سلول‌ها را جابه‌جا کنیم.

برای این کار از ویژگی‌های زیر استفاده می‌کنیم:

- `justify-content`
    
- `align-content`
    
- `place-content`
    

### **13.1. justify-content**

این ویژگی کل Grid را در جهت افقی در فضای Container تراز می‌کند.

مقادیر رایج:

- `start`
    
- `end`
    
- `center`
    
- `stretch`
    
- `space-around`
    
- `space-between`
    
- `space-evenly`
    

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 100px);
    justify-content: center;
    width: 600px;
}
```

در این مثال، مجموعه ستون‌ها در مرکز Container قرار می‌گیرد.

### **13.2. align-content**

این ویژگی کل Grid را در جهت عمودی در فضای Container تراز می‌کند.

```
.container {
    display: grid;
    grid-template-rows: repeat(2, 100px);
    align-content: center;
    height: 400px;
}
```

در این مثال مجموعه ردیف‌ها در مرکز فضای عمودی Container قرار می‌گیرد.

### **13.3. place-content**

این ویژگی شکل خلاصه‌ای برای `align-content` و `justify-content` است.

```
.container {
    display: grid;
    place-content: center;
}
```

نکته: برای مشاهده اثر `align-content` یا `justify-content` باید در Container فضای اضافه وجود داشته باشد. اگر Grid تمام فضای Container را اشغال کرده باشد، ممکن است تفاوتی مشاهده نکنید.

## **14. قرار دادن آیتم‌ها با Grid Lines**

هر Grid Item می‌تواند با استفاده از شماره خطوط، در موقعیت مشخصی از Grid قرار بگیرد.

ویژگی‌های مهم:

- `grid-column-start`
    
- `grid-column-end`
    
- `grid-row-start`
    
- `grid-row-end`
    

مثال:

```
<div class="container">
    <div class="item item1">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item">Item 4</div>
</div>
```

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}

.item1 {
    grid-column-start: 1;
    grid-column-end: 3;
}
```

در این مثال `item1` از خط ستون شماره 1 شروع می‌شود و تا خط شماره 3 ادامه پیدا می‌کند؛ بنابراین دو ستون را اشغال می‌کند.

### **14.1. استفاده از grid-column**

می‌توان از ویژگی خلاصه `grid-column` استفاده کرد:

```
.item1 {
    grid-column: 1 / 3;
}
```

این کد معادل دو ویژگی قبلی است.

### **14.2. استفاده از grid-row**

برای گسترش آیتم در چند ردیف:

```
.item1 {
    grid-row: 1 / 3;
}
```

در این مثال آیتم از خط ردیف شماره 1 تا خط شماره 3 امتداد پیدا می‌کند و دو ردیف را اشغال می‌کند.

### **14.3. استفاده از span**

کلمه `span` تعداد Trackهایی را مشخص می‌کند که یک آیتم باید اشغال کند.

```
.item1 {
    grid-column: span 2;
}
```

این آیتم دو ستون را اشغال می‌کند.

مثال:

```
.item1 {
    grid-row: span 3;
}
```

این آیتم سه ردیف را اشغال می‌کند.

### **14.4. استفاده از grid-area به‌عنوان شکل خلاصه**

ویژگی `grid-area` می‌تواند برای تعیین موقعیت آیتم با شماره خطوط استفاده شود.

```
.item1 {
    grid-area: 1 / 1 / 3 / 3;
}
```

ترتیب مقادیر به این صورت است:

```
grid-area: row-start / column-start / row-end / column-end;
```

بنابراین مثال بالا یعنی:

- شروع ردیف: خط 1
    
- شروع ستون: خط 1
    
- پایان ردیف: خط 3
    
- پایان ستون: خط 3
    

این آیتم در مجموع 2 ردیف و 2 ستون را اشغال می‌کند.

## **15. نام‌گذاری نواحی با grid-template-areas**

یکی از قابلیت‌های مهم CSS Grid امکان نام‌گذاری بخش‌های مختلف Layout است.

با `grid-template-areas` می‌توان ساختار صفحه را به‌شکل قابل‌خواندن تعریف کرد.

مثال:

```
<div class="layout">
    <header class="header">Header</header>
    <nav class="nav">Navigation</nav>
    <main class="main">Main Content</main>
    <aside class="sidebar">Sidebar</aside>
    <footer class="footer">Footer</footer>
</div>
```

```
.layout {
    display: grid;

    grid-template-columns: 1fr 3fr;
    grid-template-rows: auto 1fr auto;

    grid-template-areas:
        "header header"
        "nav main"
        "footer footer";

    gap: 10px;
}

.header {
    grid-area: header;
}

.nav {
    grid-area: nav;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

در این مثال:

- Header تمام عرض صفحه را می‌گیرد.
    
- Navigation در ستون اول قرار می‌گیرد.
    
- Main در ستون دوم قرار می‌گیرد.
    
- Footer تمام عرض صفحه را می‌گیرد.
    

نکته: در این کد برای `sidebar` ناحیه‌ای تعریف نشده است. اگر بخواهیم Sidebar هم داشته باشیم، باید ساختار نواحی را تغییر دهیم:

```
.layout {
    display: grid;
    grid-template-columns: 1fr 3fr 1fr;

    grid-template-areas:
        "header header header"
        "nav main sidebar"
        "footer footer footer";

    gap: 10px;
}
```

سپس:

```
.sidebar {
    grid-area: sidebar;
}
```

### **15.1. استفاده از نقطه برای سلول خالی**

در `grid-template-areas` می‌توان با استفاده از نقطه (`.`) یک سلول خالی تعریف کرد.

```
.layout {
    display: grid;
    grid-template-columns: 1fr 3fr;

    grid-template-areas:
        "header header"
        "nav main"
        ". footer";
}
```

در این مثال سلول اول ردیف آخر خالی است.

نکته: نام یک Grid Area باید به‌صورت مستطیلی و پیوسته در ساختار Grid قرار بگیرد. نمی‌توان یک ناحیه نام‌گذاری‌شده را به‌شکل پراکنده در چند سلول غیرمجاور تعریف کرد.

## **16. تغییر ترتیب آیتم‌ها با order**

ویژگی `order` برای تغییر ترتیب نمایش آیتم‌ها استفاده می‌شود.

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

در این مثال ترتیب بصری آیتم‌ها تغییر می‌کند.

نکته مهم:

- ترتیب `order` فقط ترتیب بصری را تغییر می‌دهد.
    
- ترتیب HTML و ترتیب دسترسی با صفحه‌کلید و Screen Reader لزوماً تغییر نمی‌کند.
    
- بهتر است ترتیب HTML با ترتیب منطقی محتوا هماهنگ باشد.
    

برای ساختارهای پیچیده، به‌جای اتکای بیش‌ازحد به `order` بهتر است ساختار HTML را از ابتدا به‌درستی طراحی کنیم.

## **17. ویژگی grid-auto-flow**

ویژگی `grid-auto-flow` مشخص می‌کند آیتم‌هایی که موقعیت آن‌ها به‌صورت مستقیم تعیین نشده است، چگونه در Grid قرار بگیرند.

مقادیر رایج:

- `row`
    
- `column`
    
- `row dense`
    
- `column dense`
    

### **17.1. مقدار row**

```
.container {
    display: grid;
    grid-auto-flow: row;
}
```

آیتم‌ها به‌صورت پیش‌فرض در ردیف‌ها قرار می‌گیرند و در صورت پرشدن یک ردیف، به ردیف بعدی می‌روند.

### **17.2. مقدار column**

```
.container {
    display: grid;
    grid-auto-flow: column;
}
```

آیتم‌ها ابتدا در جهت ستون‌ها قرار می‌گیرند.

### **17.3. مقدار dense**

```
.container {
    display: grid;
    grid-auto-flow: row dense;
}
```

مرورگر تلاش می‌کند فضاهای خالی قبلی را با آیتم‌های کوچک‌تر پر کند.

توجه: استفاده از `dense` ممکن است ترتیب بصری آیتم‌ها را با ترتیب DOM متفاوت کند؛ بنابراین باید اثر آن بر دسترس‌پذیری و تجربه کاربری بررسی شود.

## **18. ساخت Layout کامل صفحه با CSS Grid**

اکنون می‌توانیم مفاهیم قبلی را در یک مثال واقعی ترکیب کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Grid Layout</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        .layout {
            min-height: 100vh;

            display: grid;

            grid-template-columns: 220px 1fr;
            grid-template-rows: 80px 1fr 60px;

            grid-template-areas:
                "header header"
                "sidebar main"
                "footer footer";
        }

        .header {
            grid-area: header;
            background-color: #333;
            color: white;
            padding: 20px;
        }

        .sidebar {
            grid-area: sidebar;
            background-color: #eee;
            padding: 20px;
        }

        .main {
            grid-area: main;
            padding: 20px;
        }

        .footer {
            grid-area: footer;
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }

        @media (max-width: 700px) {
            .layout {
                grid-template-columns: 1fr;
                grid-template-rows: auto auto 1fr auto;

                grid-template-areas:
                    "header"
                    "sidebar"
                    "main"
                    "footer";
            }
        }
    </style>
</head>
<body>

    <div class="layout">

        <header class="header">
            Website Header
        </header>

        <aside class="sidebar">
            Sidebar
        </aside>

        <main class="main">
            <h1>Main Content</h1>
            <p>This is the main content area.</p>
        </main>

        <footer class="footer">
            Website Footer
        </footer>

    </div>

</body>
</html>
```

در این مثال:

- صفحه از 2 ستون تشکیل شده است.
    
- ستون اول برای Sidebar است.
    
- ستون دوم برای محتوای اصلی است.
    
- Header و Footer تمام عرض صفحه را می‌گیرند.
    
- با استفاده از Media Query، در صفحه‌های کوچک ساختار به یک ستون تبدیل می‌شود.
    

## **19. ساخت گالری کارت‌ها با CSS Grid**

یکی از کاربردهای رایج Grid، ساخت شبکه کارت‌ها است.

```
<div class="cards">

    <article class="card">
        <h2>HTML</h2>
        <p>Learn HTML fundamentals.</p>
    </article>

    <article class="card">
        <h2>CSS</h2>
        <p>Learn styling and layouts.</p>
    </article>

    <article class="card">
        <h2>JavaScript</h2>
        <p>Learn programming for the web.</p>
    </article>

    <article class="card">
        <h2>React</h2>
        <p>Build modern user interfaces.</p>
    </article>

</div>
```

```
.cards {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );

    gap: 20px;
}

.card {
    padding: 20px;
    background-color: #f1f1f1;
    border-radius: 8px;
}
```

مزیت این روش آن است که تعداد ستون‌ها با توجه به فضای موجود تغییر می‌کند و نیازی نیست برای هر اندازه صفحه، تعداد ستون‌ها را جداگانه تعریف کنیم.

## **20. مزایا و معایب CSS Grid**

### **مزایا**

- **چیدمان دوبعدی:** امکان کنترل هم‌زمان ردیف‌ها و ستون‌ها.
    
- **ساخت Layout کامل:** مناسب برای طراحی ساختار کلی صفحات وب.
    
- **خوانایی CSS:** استفاده از `grid-template-areas` ساختار صفحه را قابل‌فهم می‌کند.
    
- **اندازه‌دهی منعطف:** واحد `fr`، تابع `repeat()` و `minmax()` مدیریت اندازه‌ها را آسان می‌کنند.
    
- **فاصله‌گذاری ساده:** ویژگی `gap` فاصله ردیف‌ها و ستون‌ها را کنترل می‌کند.
    
- **ترازکردن آسان:** ویژگی‌هایی مانند `place-items` و `place-content` کد را ساده می‌کنند.
    
- **طراحی واکنش‌گرا:** استفاده از `auto-fit`، `auto-fill` و Media Queryها امکان ساخت Layoutهای منعطف را فراهم می‌کند.
    
- **کاهش Wrapperهای اضافی:** بسیاری از چیدمان‌ها بدون نیاز به `div`های تو‌در‌تو قابل پیاده‌سازی هستند.
    
- **پشتیبانی مرورگرها:** CSS Grid در مرورگرهای مدرن پشتیبانی می‌شود.
    

### **معایب**

- **مفاهیم بیشتر:** یادگیری Track، Line، Area و واحد `fr` در ابتدا ممکن است دشوار باشد.
    
- **پیچیدگی برای Layoutهای ساده:** برای یک ردیف ساده از دکمه‌ها، Flexbox معمولاً انتخاب راحت‌تری است.
    
- **وابستگی به ساختار تعریف‌شده:** در برخی چیدمان‌ها، اندازه محتوا و ساختار از پیش تعریف‌شده باید با دقت مدیریت شوند.
    
- **ترتیب بصری متفاوت:** تغییر جایگاه عناصر ممکن است ترتیب دیداری را از ترتیب DOM جدا کند.
    

## **21. اشتباهات رایج (Common Mistakes)**

### **21.1. فراموش کردن display: grid**

```
.container {
    grid-template-columns: 1fr 1fr;
}
```

اگر `display: grid` تعریف نشده باشد، ویژگی‌های اصلی Grid روی Container موردنظر اعمال نمی‌شوند.

روش صحیح:

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
}
```

### **21.2. اشتباه گرفتن Grid Item با تمام عناصر داخلی**

فقط فرزندان مستقیم Grid Container، Grid Item هستند. اگر یک عنصر درون فرزند دیگری باشد، مستقیماً تحت تأثیر ساختار Grid والد قرار نمی‌گیرد.

### **21.3. استفاده نادرست از fr**

```
.container {
    grid-template-columns: 1fr 1fr 1fr;
}
```

این مقدار به معنای تقسیم فضای آزاد به 3 سهم مساوی است، نه الزاماً تقسیم دقیق کل عرض صفحه به 3 قسمت؛ اندازه محتوا، فاصله‌ها و محدودیت‌های اندازه نیز می‌توانند اثرگذار باشند.

### **21.4. تعریف درصد بدون درنظرگرفتن gap**

```
.container {
    display: grid;
    grid-template-columns: 50% 50%;
    gap: 20px;
}
```

مجموع عرض ستون‌ها به‌اندازه کل Container است و `gap` به آن اضافه می‌شود. در نتیجه ممکن است سرریز افقی ایجاد شود.

روش بهتر:

```
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}
```

### **21.5. انتظار تراز شدن Grid بدون فضای اضافه**

اگر Grid تمام فضای Container را اشغال کند، ممکن است `justify-content: center` یا `align-content: center` تغییر قابل‌مشاهده‌ای ایجاد نکند.

### **21.6. اشتباه در ترتیب grid-area**

```
.item {
    grid-area: 1 / 2 / 3 / 4;
}
```

ترتیب مقادیر را به‌درستی به خاطر بسپارید:

`row-start / column-start / row-end / column-end`

### **21.7. تعریف نام‌های ناسازگار در grid-template-areas**

```
.container {
    display: grid;

    grid-template-areas:
        "header header"
        "main sidebar";
}

.header {
    grid-area: header;
}

.main {
    grid-area: main;
}

.sidebar {
    grid-area: sidebar;
}
```

نام‌ها باید دقیقاً با نواحی تعریف‌شده مطابقت داشته باشند.

### **21.8. استفاده بیش‌ازحد از Grid**

برای هر Layout نیازی به Grid نیست. اگر فقط قصد مرتب‌کردن چند عنصر در یک ردیف یا ستون را دارید، Flexbox ممکن است ساده‌تر باشد.

### **21.9. نادیده گرفتن ترتیب دسترسی**

تغییر ترتیب بصری با `order` یا `dense` لزوماً ترتیب دسترسی را تغییر نمی‌دهد. همیشه ساختار HTML را با ترتیب منطقی محتوا هماهنگ نگه دارید.

## **22. نکات کلیدی (Key Notes)**

- CSS Grid یک سیستم چیدمان دوبعدی است.
    
- برای فعال‌کردن Grid از `display: grid` استفاده می‌کنیم.
    
- فرزندان مستقیم Grid Container به Grid Item تبدیل می‌شوند.
    
- `grid-template-columns` ستون‌ها را تعریف می‌کند.
    
- `grid-template-rows` ردیف‌ها را تعریف می‌کند.
    
- واحد `fr` برای تقسیم فضای آزاد استفاده می‌شود.
    
- تابع `repeat()` از تکرار مقادیر مشابه جلوگیری می‌کند.
    
- تابع `minmax()` حداقل و حداکثر اندازه Track را مشخص می‌کند.
    
- `auto-fit` و `auto-fill` برای ساخت Gridهای منعطف کاربرد دارند.
    
- `gap` فاصله بین ردیف‌ها و ستون‌ها را تنظیم می‌کند.
    
- `grid-column` و `grid-row` موقعیت و گستره آیتم‌ها را مشخص می‌کنند.
    
- `grid-template-areas` امکان تعریف Layout با نام‌های معنادار را فراهم می‌کند.
    
- `place-items` برای ترازکردن آیتم‌ها داخل سلول‌ها کاربرد دارد.
    
- `place-content` برای ترازکردن کل Grid در Container استفاده می‌شود.
    
- Grid برای ساختار کلی صفحه و Flexbox برای چیدمان یک‌بعدی اجزای داخلی بسیار مناسب است.
    
- برای طراحی واکنش‌گرا می‌توان از ترکیب Grid، `minmax()`، `auto-fit` و Media Query استفاده کرد.
    

## **23. اصطلاحات مهم (Glossary)**

|اصطلاح|توضیح|
|---|---|
|CSS Grid|سیستم چیدمان دوبعدی CSS|
|Grid Container|عنصری که Grid روی آن فعال شده است|
|Grid Item|فرزند مستقیم Grid Container|
|Grid Line|خطوط جداکننده ردیف‌ها و ستون‌ها|
|Grid Track|فضای بین دو Grid Line|
|Grid Cell|کوچک‌ترین سلول Grid|
|Grid Area|ناحیه‌ای شامل یک یا چند سلول|
|Row|ردیف|
|Column|ستون|
|Explicit Grid|ردیف‌ها و ستون‌هایی که مستقیماً تعریف شده‌اند|
|Implicit Grid|ردیف‌ها و ستون‌هایی که به‌صورت خودکار ایجاد می‌شوند|
|fr|واحد تقسیم فضای آزاد|
|Gap|فاصله بین Trackها|
|Track Sizing|تعیین اندازه ردیف‌ها و ستون‌ها|
|auto-fit|جمع‌کردن Trackهای خالی و گسترش Trackهای موجود|
|auto-fill|حفظ فضای Trackهای قابل‌قرارگیری، حتی اگر خالی باشند|
|minmax()|تابع تعیین حداقل و حداکثر اندازه|
|Grid Placement|تعیین محل قرارگیری آیتم در Grid|
|Responsive Layout|چیدمان واکنش‌گرا|
|Media Query|شرط CSS برای اعمال استایل بر اساس شرایط دستگاه یا صفحه|

## **24. تمرین‌ها (Exercises)**

### **تمرین 1: اولین Grid**

یک Container با 4 آیتم ایجاد کنید و آن را به یک Grid تبدیل کنید.

الزامات:

- از `display: grid` استفاده کنید.
    
- آیتم‌ها در یک ردیف قرار بگیرند.
    
- برای هر آیتم رنگ پس‌زمینه متفاوتی در نظر بگیرید.
    

### **تمرین 2: تعریف ستون‌ها**

یک Grid با 3 ستون ایجاد کنید.

الزامات:

- عرض ستون اول `100px` باشد.
    
- عرض ستون دوم `200px` باشد.
    
- ستون سوم فضای باقی‌مانده را بگیرد.
    

### **تمرین 3: استفاده از fr**

یک Grid با 3 ستون ایجاد کنید که نسبت اندازه آن‌ها `1:2:1` باشد.

### **تمرین 4: استفاده از repeat()**

یک Grid با 5 ستون مساوی ایجاد کنید.

الزامات:

- از `repeat()` استفاده کنید.
    
- اندازه ستون‌ها با واحد `1fr` مشخص شود.
    

### **تمرین 5: استفاده از minmax()**

یک Grid با 3 ستون ایجاد کنید.

الزامات:

- حداقل عرض هر ستون `150px` باشد.
    
- ستون‌ها بتوانند فضای موجود را به‌صورت منعطف تقسیم کنند.
    

### **تمرین 6: ساخت Grid واکنش‌گرا**

یک شبکه کارت ایجاد کنید.

الزامات:

- از `auto-fit` استفاده کنید.
    
- حداقل عرض هر کارت `220px` باشد.
    
- فاصله کارت‌ها `20px` باشد.
    
- تعداد ستون‌ها متناسب با عرض صفحه تغییر کند.
    

### **تمرین 7: تعریف ردیف‌ها**

یک Grid با 3 ردیف ایجاد کنید.

الزامات:

- ردیف اول `100px` باشد.
    
- ردیف دوم `200px` باشد.
    
- ردیف سوم `100px` باشد.
    

### **تمرین 8: استفاده از gap**

یک Grid با 3 ستون و 3 ردیف بسازید.

الزامات:

- فاصله بین ردیف‌ها `30px` باشد.
    
- فاصله بین ستون‌ها `15px` باشد.
    

### **تمرین 9: ترازکردن آیتم‌ها**

یک Grid با 4 آیتم ایجاد کنید.

الزامات:

- آیتم‌ها در مرکز سلول‌های خود قرار بگیرند.
    
- از `place-items` استفاده کنید.
    

### **تمرین 10: گسترش ستون**

یک Grid با 3 ستون و 6 آیتم ایجاد کنید.

الزامات:

- آیتم اول دو ستون را اشغال کند.
    
- از `grid-column` استفاده کنید.
    

### **تمرین 11: گسترش ردیف**

یک Grid با 3 ستون و 6 آیتم ایجاد کنید.

الزامات:

- آیتم اول دو ردیف را اشغال کند.
    
- از `grid-row` استفاده کنید.
    

### **تمرین 12: نام‌گذاری نواحی**

یک Layout با بخش‌های زیر ایجاد کنید:

- Header
    
- Navigation
    
- Main
    
- Sidebar
    
- Footer
    

الزامات:

- از `grid-template-areas` استفاده کنید.
    
- Header و Footer تمام عرض Layout را بگیرند.
    

### **تمرین 13: ساخت صفحه Responsive**

تمرین قبل را توسعه دهید.

الزامات:

- در صفحه بزرگ، Navigation و Main و Sidebar در یک ردیف باشند.
    
- در صفحه کوچک، بخش‌ها زیر یکدیگر قرار بگیرند.
    
- از Media Query استفاده کنید.
    

### **تمرین 14: ساخت گالری کارت‌ها**

یک گالری با حداقل 8 کارت ایجاد کنید.

الزامات:

- از `auto-fit` و `minmax()` استفاده کنید.
    
- اندازه حداقل کارت‌ها `200px` باشد.
    
- از `gap` برای فاصله‌گذاری استفاده کنید.
    
- کارت‌ها در اندازه‌های مختلف صفحه به‌درستی نمایش داده شوند.
    

### **تمرین 15: پروژه ترکیبی**

یک Dashboard ساده طراحی کنید.

الزامات:

- Header در بالای صفحه قرار بگیرد.
    
- Sidebar در کنار Main Content باشد.
    
- Main Content شامل 4 کارت باشد.
    
- Footer در پایین صفحه قرار بگیرد.
    
- برای ساختار اصلی از Grid استفاده کنید.
    
- برای چیدمان محتوای داخل کارت‌ها در صورت نیاز از Flexbox استفاده کنید.
    
- صفحه باید Responsive باشد.
    

## **25. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item">Item 4</div>
</div>
```

```
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

.item {
    padding: 20px;
    text-align: center;
}

.item:nth-child(1) {
    background-color: lightblue;
}

.item:nth-child(2) {
    background-color: lightgreen;
}

.item:nth-child(3) {
    background-color: lightpink;
}

.item:nth-child(4) {
    background-color: lightyellow;
}
```

### **پاسخ تمرین 2**

```
.container {
    display: grid;
    grid-template-columns: 100px 200px 1fr;
}
```

### **پاسخ تمرین 3**

```
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

### **پاسخ تمرین 4**

```
.container {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
}
```

### **پاسخ تمرین 5**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(150px, 1fr));
    gap: 10px;
}
```

توجه: این ساختار در Containerهای بسیار باریک ممکن است سرریز ایجاد کند؛ برای حالت واکنش‌گرا بهتر است از `auto-fit` نیز استفاده شود.

### **پاسخ تمرین 6**

```
.container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );

    gap: 20px;
}
```

### **پاسخ تمرین 7**

```
.container {
    display: grid;
    grid-template-rows: 100px 200px 100px;
}
```

### **پاسخ تمرین 8**

```
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 100px);

    row-gap: 30px;
    column-gap: 15px;
}
```

### **پاسخ تمرین 9**

```
.container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    place-items: center;
}
```

### **پاسخ تمرین 10**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}

.item1 {
    grid-column: span 2;
}
```

### **پاسخ تمرین 11**

```
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 100px;
    gap: 10px;
}

.item1 {
    grid-row: span 2;
}
```

### **پاسخ تمرین 12**

```
<div class="layout">
    <header class="header">Header</header>
    <nav class="nav">Navigation</nav>
    <main class="main">Main Content</main>
    <aside class="sidebar">Sidebar</aside>
    <footer class="footer">Footer</footer>
</div>
```

```
.layout {
    display: grid;

    grid-template-columns: 1fr 3fr 1fr;

    grid-template-areas:
        "header header header"
        "nav main sidebar"
        "footer footer footer";

    gap: 10px;
}

.header {
    grid-area: header;
}

.nav {
    grid-area: nav;
}

.main {
    grid-area: main;
}

.sidebar {
    grid-area: sidebar;
}

.footer {
    grid-area: footer;
}
```

### **پاسخ تمرین 13**

```
.layout {
    display: grid;

    grid-template-columns: 1fr 3fr 1fr;

    grid-template-areas:
        "header header header"
        "nav main sidebar"
        "footer footer footer";

    gap: 10px;
}

@media (max-width: 700px) {
    .layout {
        grid-template-columns: 1fr;

        grid-template-areas:
            "header"
            "nav"
            "main"
            "sidebar"
            "footer";
    }
}
```

### **پاسخ تمرین 14**

```
<div class="gallery">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
    <div class="card">Card 4</div>
    <div class="card">Card 5</div>
    <div class="card">Card 6</div>
    <div class="card">Card 7</div>
    <div class="card">Card 8</div>
</div>
```

```
.gallery {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );

    gap: 20px;
}

.card {
    padding: 30px;
    background-color: #eee;
    border-radius: 8px;
}
```

### **پاسخ تمرین 15**

برای این تمرین باید ساختار اصلی Dashboard با Grid ایجاد شود و داخل کارت‌ها می‌توان از Flexbox استفاده کرد.

```
<div class="dashboard">

    <header class="header">
        Dashboard
    </header>

    <aside class="sidebar">
        <h3>Menu</h3>
        <p>Overview</p>
        <p>Reports</p>
        <p>Settings</p>
    </aside>

    <main class="main">
        <h1>Overview</h1>

        <div class="cards">
            <article class="card">
                <h3>Users</h3>
                <p>1200</p>
            </article>

            <article class="card">
                <h3>Orders</h3>
                <p>450</p>
            </article>

            <article class="card">
                <h3>Revenue</h3>
                <p>8500</p>
            </article>

            <article class="card">
                <h3>Products</h3>
                <p>320</p>
            </article>
        </div>
    </main>

    <footer class="footer">
        Dashboard Footer
    </footer>

</div>
```

```
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
}

.dashboard {
    min-height: 100vh;

    display: grid;

    grid-template-columns: 220px 1fr;
    grid-template-rows: 70px 1fr 50px;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
    background-color: #333;
    color: white;
    padding: 20px;
}

.sidebar {
    grid-area: sidebar;
    background-color: #eee;
    padding: 20px;
}

.main {
    grid-area: main;
    padding: 20px;
}

.cards {
    display: grid;

    grid-template-columns: repeat(
        auto-fit,
        minmax(200px, 1fr)
    );

    gap: 20px;
}

.card {
    padding: 20px;
    background-color: #f1f1f1;
    border-radius: 8px;

    display: flex;
    flex-direction: column;
    justify-content: center;
}

.footer {
    grid-area: footer;
    background-color: #333;
    color: white;
    text-align: center;
    padding: 15px;
}

@media (max-width: 700px) {
    .dashboard {
        grid-template-columns: 1fr;

        grid-template-rows: auto auto 1fr auto;

        grid-template-areas:
            "header"
            "sidebar"
            "main"
            "footer";
    }
}
```

## **26. سؤالات مرور و مصاحبه (Interview / Review Questions)**

### **سؤالات مفهومی**

1. CSS Grid چیست و چه کاربردی دارد؟
    
2. تفاوت اصلی CSS Grid و Flexbox چیست؟
    
3. Grid Container چیست؟
    
4. Grid Item چیست؟
    
5. چه عناصری به Grid Item تبدیل می‌شوند؟
    
6. Grid Line چیست؟
    
7. Grid Track چیست؟
    
8. Grid Cell چیست؟
    
9. Grid Area چیست؟
    
10. تفاوت Explicit Grid و Implicit Grid چیست؟
    

### **سؤالات مربوط به ویژگی‌ها**

11. ویژگی `display: grid` چه کاری انجام می‌دهد؟
    
12. تفاوت `grid-template-columns` و `grid-template-rows` چیست؟
    
13. واحد `fr` چه کاربردی دارد؟
    
14. تفاوت `fr` و `%` چیست؟
    
15. تابع `repeat()` چه کاربردی دارد؟
    
16. تابع `minmax()` چگونه کار می‌کند؟
    
17. تفاوت `auto-fit` و `auto-fill` چیست؟
    
18. ویژگی `gap` چه کاری انجام می‌دهد؟
    
19. تفاوت `row-gap` و `column-gap` چیست؟
    
20. ویژگی `grid-column` چه کاربردی دارد؟
    

### **سؤالات پیشرفته**

21. چگونه یک آیتم را در دو ستون قرار می‌دهیم؟
    
22. چگونه یک آیتم را در چند ردیف گسترش می‌دهیم؟
    
23. تفاوت `grid-area` در حالت نام‌گذاری و حالت تعیین خطوط چیست؟
    
24. `grid-template-areas` چه مزیتی دارد؟
    
25. چگونه یک Layout واکنش‌گرا با CSS Grid ایجاد می‌کنیم؟
    
26. تفاوت `justify-items` و `justify-content` چیست؟
    
27. تفاوت `align-items` و `align-content` چیست؟
    
28. ویژگی `place-items` چه کاری انجام می‌دهد؟
    
29. ویژگی `grid-auto-flow` چه کاربردی دارد؟
    
30. مقدار `dense` در `grid-auto-flow` چه تأثیری دارد؟
    
31. چرا تغییر ترتیب بصری عناصر می‌تواند مشکل دسترس‌پذیری ایجاد کند؟
    
32. چه زمانی بهتر است از Grid به‌جای Flexbox استفاده کنیم؟
    
33. چرا ترکیب Grid و Flexbox در پروژه‌های واقعی مفید است؟
    

## **27. جمع‌بندی (Summary)**

در این فصل با CSS Grid و کاربرد آن در طراحی Layout صفحات وب آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:

- CSS Grid یک سیستم چیدمان دوبعدی برای کنترل هم‌زمان ردیف‌ها و ستون‌ها است.
    
- با `display: grid` یک Grid Container ایجاد می‌کنیم.
    
- فرزندان مستقیم Container به Grid Item تبدیل می‌شوند.
    
- با `grid-template-columns` و `grid-template-rows` ساختار ستون‌ها و ردیف‌ها را تعریف می‌کنیم.
    
- با `fr` فضای آزاد را بین ستون‌ها یا ردیف‌ها تقسیم می‌کنیم.
    
- با `repeat()`، `minmax()`، `auto-fit` و `auto-fill` ساختارهای منعطف ایجاد می‌کنیم.
    
- با `gap` فاصله بین ردیف‌ها و ستون‌ها را کنترل می‌کنیم.
    
- با `grid-column`، `grid-row` و `grid-area` موقعیت آیتم‌ها را تعیین می‌کنیم.
    
- با `grid-template-areas` ساختار کلی صفحه را به‌شکل خوانا تعریف می‌کنیم.
    
- با ویژگی‌های ترازکردن، محل قرارگیری آیتم‌ها و کل Grid را کنترل می‌کنیم.
    
- با ترکیب Grid، Flexbox و Media Query می‌توان Layoutهای حرفه‌ای و واکنش‌گرا ساخت.
    

---