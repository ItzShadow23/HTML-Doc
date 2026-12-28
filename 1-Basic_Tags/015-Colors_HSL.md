# **فصل 15: HTML HSL and HSLA Colors**

## **1. مقدمه**

در HTML و CSS روش‌های مختلفی برای تعریف رنگ وجود دارد. تاکنون با روش‌های RGB و HEX آشنا شدیم. روش دیگری به نام **HSL** نیز وجود دارد که امکان تعریف رنگ را با استفاده از 3 ویژگی اصلی فراهم می‌کند:

- **Hue:** فام یا نوع رنگ
    
- **Saturation:** میزان اشباع رنگ
    
- **Lightness:** میزان روشنایی رنگ
    

همچنین نسخه‌ای از HSL به نام **HSLA** وجود دارد که یک ویژگی اضافی برای تعیین شفافیت رنگ (Alpha) دارد.

نمونه:

```
/* HSL */
color: hsl(0, 100%, 50%);

/* HSLA */
color: hsla(0, 100%, 50%, 0.5);
```

هر دو مثال رنگ قرمز را تعریف می‌کنند؛ با این تفاوت که رنگ دوم دارای شفافیت تقریبی 50٪ است.

یکی از مزیت‌های HSL این است که می‌توان بدون تغییر نوع رنگ، میزان اشباع یا روشنایی آن را تغییر داد.

## **2. HSL چیست؟**

HSL مخفف سه واژه زیر است:

|حرف|مفهوم|توضیح|
|---|---|---|
|H|Hue|فام یا نوع رنگ|
|S|Saturation|میزان اشباع رنگ|
|L|Lightness|میزان روشنایی رنگ|

ساختار کلی HSL به شکل زیر است:

```
hsl(hue, saturation, lightness)
```

هر کدام از این 3 مقدار نقش مشخصی در ساخت رنگ نهایی دارند.

### **2.1. Hue چیست؟**

Hue به معنی فام رنگ است و مشخص می‌کند که رنگ موردنظر از چه نوعی باشد.

مقدار Hue به صورت درجه‌ای (Degree) روی یک چرخه رنگ (Color Wheel) مشخص می‌شود.

محدوده آن از `0` تا `360` درجه است.

مقادیر مهم Hue:

|درجه|رنگ|
|---|---|
|`0`|Red|
|`60`|Yellow|
|`120`|Green|
|`180`|Cyan|
|`240`|Blue|
|`300`|Magenta|
|`360`|Red|

نکته مهم:

مقادیر `0` و `360` یک فام رنگی یکسان را نشان می‌دهند؛ زیرا چرخه رنگ به نقطه شروع خود بازمی‌گردد.

برای مثال:

```
hsl(0, 100%, 50%);
```

و:

```
hsl(360, 100%, 50%);
```

هر دو رنگ قرمز تولید می‌کنند.

**مثال‌های Hue:**

```
.red {
    color: hsl(0, 100%, 50%);
}

.yellow {
    color: hsl(60, 100%, 50%);
}

.green {
    color: hsl(120, 100%, 50%);
}

.cyan {
    color: hsl(180, 100%, 50%);
}

.blue {
    color: hsl(240, 100%, 50%);
}

.magenta {
    color: hsl(300, 100%, 50%);
}
```

### **2.2. Saturation چیست؟**

Saturation به معنی میزان اشباع رنگ است و مشخص می‌کند که یک رنگ تا چه اندازه خالص و زنده به نظر برسد.

مقدار Saturation به صورت درصدی بین `0%` تا `100%` تعریف می‌شود.

|مقدار|مفهوم|
|---|---|
|`0%`|کاملاً خاکستری|
|`20%`|اشباع بسیار کم|
|`50%`|اشباع متوسط|
|`80%`|اشباع زیاد|
|`100%`|بیشترین اشباع|

هرچه مقدار Saturation بیشتر باشد، رنگ خالص‌تر و زنده‌تر دیده می‌شود.

هرچه مقدار آن کمتر باشد، رنگ به سمت خاکستری متمایل می‌شود.

مثال:

```
.color-100 {
    color: hsl(0, 100%, 50%);
}

.color-80 {
    color: hsl(0, 80%, 50%);
}

.color-60 {
    color: hsl(0, 60%, 50%);
}

.color-40 {
    color: hsl(0, 40%, 50%);
}

.color-20 {
    color: hsl(0, 20%, 50%);
}

.color-0 {
    color: hsl(0, 0%, 50%);
}
```

در این مثال Hue و Lightness ثابت هستند و فقط Saturation تغییر می‌کند.

نتیجه:

- `100%`: قرمز کاملاً اشباع
    
- `80%`: قرمز با اشباع کمتر
    
- `60%`: قرمز ملایم‌تر
    
- `40%`: قرمز کم‌رنگ‌تر
    
- `20%`: رنگ نزدیک به خاکستری
    
- `0%`: خاکستری
    

### **2.3. Lightness چیست؟**

Lightness به معنی میزان روشنایی رنگ است.

این ویژگی مشخص می‌کند که رنگ تا چه اندازه روشن یا تیره باشد.

مقدار Lightness به صورت درصدی بین `0%` تا `100%` تعریف می‌شود.

|مقدار|مفهوم|
|---|---|
|`0%`|Black|
|`25%`|رنگ تیره|
|`50%`|روشنایی میانی|
|`75%`|رنگ روشن|
|`100%`|White|

نکته مهم:

در HSL، مقدار `50%` به معنای روشنایی میانی است؛ نه اینکه رنگ الزاماً 50٪ شفاف باشد.

مثال:

```
.darkest {
    color: hsl(0, 100%, 0%);
}

.dark {
    color: hsl(0, 100%, 25%);
}

.normal {
    color: hsl(0, 100%, 50%);
}

.light {
    color: hsl(0, 100%, 75%);
}

.lightest {
    color: hsl(0, 100%, 100%);
}
```

در این مثال Hue و Saturation ثابت هستند و فقط Lightness تغییر می‌کند.

نتیجه:

- `0%`: سیاه
    
- `25%`: قرمز تیره
    
- `50%`: قرمز معمولی
    
- `75%`: قرمز روشن
    
- `100%`: سفید
    

## **3. ساختار و Syntax در HSL**

ساختار اصلی HSL به صورت زیر است:

```
hsl(hue, saturation, lightness)
```

مثال:

```
h1 {
    color: hsl(240, 100%, 50%);
}
```

توضیح:

- `240`: مقدار Hue که نشان‌دهنده آبی است.
    
- `100%`: مقدار Saturation که نشان‌دهنده اشباع کامل است.
    
- `50%`: مقدار Lightness که نشان‌دهنده روشنایی میانی است.
    

بنابراین رنگ نهایی آبی خواهد بود.

### **3.1. قوانین مقادیر HSL**

|ویژگی|محدوده|واحد|
|---|---|---|
|Hue|`0` تا `360`|Degree|
|Saturation|`0%` تا `100%`|Percentage|
|Lightness|`0%` تا `100%`|Percentage|

نمونه‌های معتبر:

```
hsl(0, 100%, 50%);
hsl(120, 50%, 40%);
hsl(240, 100%, 50%);
hsl(300, 75%, 60%);
```

نمونه‌های نامعتبر یا نادرست از نظر محدوده مورد انتظار این آموزش:

```
hsl(400, 100%, 50%);
hsl(120, 150%, 50%);
hsl(240, 100%, 120%);
```

نکته: در CSS مدرن، Hue می‌تواند با واحدهای زاویه‌ای مختلف نیز نوشته شود و در بعضی حالت‌ها مقادیر خارج از یک دور کامل نرمال‌سازی می‌شوند؛ اما برای یادگیری اولیه بهتر است محدوده استاندارد بالا را رعایت کنید.

## **4. Examples**

### **Example 1: رنگ قرمز با HSL**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Red</title>
</head>
<body>

    <h1 style="color: hsl(0, 100%, 50%);">
        Red Heading
    </h1>

</body>
</html>
```

### **Example 2: استفاده از رنگ‌های مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Colors</title>
</head>
<body>

    <h1 style="color: hsl(0, 100%, 50%);">
        Red
    </h1>

    <h1 style="color: hsl(120, 100%, 50%);">
        Green
    </h1>

    <h1 style="color: hsl(240, 100%, 50%);">
        Blue
    </h1>

    <h1 style="color: hsl(60, 100%, 50%);">
        Yellow
    </h1>

</body>
</html>
```

### **Example 3: تغییر رنگ پس‌زمینه**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Background</title>
</head>
<body style="background-color: hsl(210, 30%, 95%);">

    <h1 style="color: hsl(210, 80%, 30%);">
        Welcome
    </h1>

    <p style="color: hsl(210, 20%, 40%);">
        Learning HSL Colors
    </p>

</body>
</html>
```

### **Example 4: استفاده در Border**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Border</title>
</head>
<body>

    <div style="
        border: 3px solid hsl(120, 100%, 30%);
        padding: 20px;
    ">
        Green Border
    </div>

</body>
</html>
```

### **Example 5: استفاده در CSS**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL CSS</title>

    <style>
        body {
            background-color: hsl(210, 30%, 95%);
        }

        h1 {
            color: hsl(220, 80%, 30%);
        }

        p {
            color: hsl(220, 20%, 40%);
        }

        button {
            background-color: hsl(140, 70%, 40%);
            color: hsl(0, 0%, 100%);
            border: none;
            padding: 10px 20px;
        }
    </style>
</head>
<body>

    <h1>HSL Colors</h1>

    <p>
        HSL makes it easier to control color properties.
    </p>

    <button>Click Me</button>

</body>
</html>
```

## **5. Shades of Gray**

یکی از کاربردهای HSL، ساخت طیف‌های مختلف رنگ خاکستری است.

برای ساخت رنگ خاکستری در HSL، مقدار Hue و Saturation را روی `0` قرار می‌دهیم و فقط Lightness را تغییر می‌دهیم.

ساختار:

```
hsl(0, 0%, lightness)
```

برای مثال:

```
.gray-20 {
    color: hsl(0, 0%, 20%);
}

.gray-30 {
    color: hsl(0, 0%, 30%);
}

.gray-40 {
    color: hsl(0, 0%, 40%);
}

.gray-60 {
    color: hsl(0, 0%, 60%);
}

.gray-70 {
    color: hsl(0, 0%, 70%);
}

.gray-90 {
    color: hsl(0, 0%, 90%);
}
```

### **5.1. جدول طیف خاکستری**

|HSL|نتیجه|
|---|---|
|`hsl(0, 0%, 0%)`|Black|
|`hsl(0, 0%, 20%)`|خاکستری بسیار تیره|
|`hsl(0, 0%, 30%)`|خاکستری تیره|
|`hsl(0, 0%, 40%)`|خاکستری متوسط رو به تیره|
|`hsl(0, 0%, 50%)`|Gray|
|`hsl(0, 0%, 60%)`|خاکستری متوسط رو به روشن|
|`hsl(0, 0%, 70%)`|خاکستری روشن|
|`hsl(0, 0%, 90%)`|خاکستری بسیار روشن|
|`hsl(0, 0%, 100%)`|White|

### **5.2. مثال عملی**

```
<!DOCTYPE html>
<html>
<head>
    <title>Gray Shades</title>
</head>
<body>

    <div style="background-color: hsl(0, 0%, 20%); color: white;">
        Dark Gray
    </div>

    <div style="background-color: hsl(0, 0%, 50%); color: white;">
        Gray
    </div>

    <div style="background-color: hsl(0, 0%, 70%); color: black;">
        Light Gray
    </div>

    <div style="background-color: hsl(0, 0%, 90%); color: black;">
        Very Light Gray
    </div>

</body>
</html>
```

نکته: وقتی Saturation برابر `0%` باشد، رنگ خاکستری تولید می‌شود و مقدار Hue دیگر تأثیری بر نتیجه قابل مشاهده ندارد.

## **6. HSLA چیست؟**

HSLA نسخه توسعه‌یافته HSL است که یک کانال اضافی به نام Alpha دارد.

HSLA مخفف موارد زیر است:

- Hue
    
- Saturation
    
- Lightness
    
- Alpha
    

Alpha میزان شفافیت رنگ را مشخص می‌کند.

ساختار:

```
hsla(hue, saturation, lightness, alpha)
```

مثال:

```
color: hsla(0, 100%, 50%, 0.5);
```

در این مثال:

- Hue برابر `0` است؛ یعنی قرمز.
    
- Saturation برابر `100%` است؛ یعنی اشباع کامل.
    
- Lightness برابر `50%` است.
    
- Alpha برابر `0.5` است؛ یعنی 50٪ شفافیت.
    

### **6.1. محدوده Alpha**

مقدار Alpha عددی بین `0.0` تا `1.0` است.

|Alpha|وضعیت|
|---|---|
|`0.0`|کاملاً شفاف|
|`0.2`|20٪ میزان مات بودن|
|`0.4`|40٪ میزان مات بودن|
|`0.5`|50٪ میزان مات بودن|
|`0.6`|60٪ میزان مات بودن|
|`0.8`|80٪ میزان مات بودن|
|`1.0`|کاملاً مات|

توجه کنید که Alpha در واقع میزان مات بودن یا Opacity را مشخص می‌کند؛ بنابراین هرچه مقدار Alpha بیشتر باشد، رنگ کمتر شفاف خواهد بود.

### **6.2. Examples**

```
/* Fully transparent */
color: hsla(0, 100%, 50%, 0);

/* 20% opacity */
color: hsla(0, 100%, 50%, 0.2);

/* 40% opacity */
color: hsla(0, 100%, 50%, 0.4);

/* 60% opacity */
color: hsla(0, 100%, 50%, 0.6);

/* 80% opacity */
color: hsla(0, 100%, 50%, 0.8);

/* Fully opaque */
color: hsla(0, 100%, 50%, 1);
```

### **6.3. استفاده از HSLA در HTML**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSLA Colors</title>
</head>
<body>

    <div style="
        background-color: hsla(0, 100%, 50%, 0.2);
        padding: 20px;
    ">
        20% Opacity
    </div>

    <div style="
        background-color: hsla(0, 100%, 50%, 0.5);
        padding: 20px;
    ">
        50% Opacity
    </div>

    <div style="
        background-color: hsla(0, 100%, 50%, 1);
        padding: 20px;
    ">
        100% Opacity
    </div>

</body>
</html>
```

## **7. تفاوت HSL و HSLA**

هر دو روش برای تعریف رنگ استفاده می‌شوند، اما HSLA یک مقدار اضافی برای شفافیت دارد.

|ویژگی|HSL|HSLA|
|---|---|---|
|Hue|دارد|دارد|
|Saturation|دارد|دارد|
|Lightness|دارد|دارد|
|Alpha|ندارد|دارد|
|ساختار|`hsl(H, S, L)`|`hsla(H, S, L, A)`|
|کنترل شفافیت|خیر|بله|

مثال:

```
/* HSL */
.box-1 {
    background-color: hsl(0, 100%, 50%);
}

/* HSLA */
.box-2 {
    background-color: hsla(0, 100%, 50%, 0.5);
}
```

در مثال اول رنگ قرمز کاملاً مات است.

در مثال دوم رنگ قرمز دارای 50٪ Opacity است.

## **8. Common Mistakes**

### **8.1. اشتباه گرفتن Hue و Saturation**

Hue نوع رنگ را مشخص می‌کند، اما Saturation میزان اشباع آن را تعیین می‌کند.

```
/* Red */
color: hsl(0, 100%, 50%);

/* Green */
color: hsl(120, 100%, 50%);
```

در این مثال Hue تغییر کرده و نوع رنگ متفاوت شده است.

### **8.2. اشتباه گرفتن Saturation و Lightness**

Saturation میزان خلوص رنگ را تغییر می‌دهد، اما Lightness میزان روشنایی آن را.

```
/* Change Saturation */
color: hsl(0, 50%, 50%);

/* Change Lightness */
color: hsl(0, 100%, 75%);
```

### **8.3. فراموش کردن علامت درصد**

مقادیر Saturation و Lightness باید به صورت درصدی نوشته شوند.

اشتباه:

```
color: hsl(0, 100, 50);
```

درست:

```
color: hsl(0, 100%, 50%);
```

### **8.4. استفاده نادرست از Alpha**

مقدار Alpha باید در محدوده `0.0` تا `1.0` باشد.

اشتباه:

```
color: hsla(0, 100%, 50%, 50);
```

درست:

```
color: hsla(0, 100%, 50%, 0.5);
```

### **8.5. تصور اینکه Lightness برابر 50% یعنی شفافیت 50%**

این تصور اشتباه است.

```
color: hsl(0, 100%, 50%);
```

در این کد، `50%` مربوط به روشنایی رنگ است، نه شفافیت.

برای تعیین شفافیت باید از Alpha استفاده کنیم:

```
color: hsla(0, 100%, 50%, 0.5);
```

### **8.6. تصور اینکه Hue برابر 360 با 0 متفاوت است**

در چرخه رنگ، `0` و `360` یک نقطه هستند.

```
color: hsl(0, 100%, 50%);
color: hsl(360, 100%, 50%);
```

هر دو رنگ قرمز هستند.

## **9. Practical Examples**

### **Example 1: ساخت طیف یک رنگ**

یکی از کاربردهای مهم HSL، ساخت طیف‌های مختلف از یک رنگ است.

در مثال زیر Hue ثابت است و Saturation و Lightness تغییر می‌کنند.

```
<!DOCTYPE html>
<html>
<head>
    <title>Color Shades</title>

    <style>
        .box {
            padding: 20px;
            margin: 10px;
            color: white;
        }

        .shade-1 {
            background-color: hsl(210, 100%, 20%);
        }

        .shade-2 {
            background-color: hsl(210, 100%, 35%);
        }

        .shade-3 {
            background-color: hsl(210, 100%, 50%);
        }

        .shade-4 {
            background-color: hsl(210, 100%, 65%);
        }

        .shade-5 {
            background-color: hsl(210, 100%, 80%);
            color: black;
        }
    </style>
</head>
<body>

    <div class="box shade-1">Dark Blue</div>
    <div class="box shade-2">Blue</div>
    <div class="box shade-3">Normal Blue</div>
    <div class="box shade-4">Light Blue</div>
    <div class="box shade-5">Very Light Blue</div>

</body>
</html>
```

### **Example 2: ساخت دکمه با Hover**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Button</title>

    <style>
        button {
            background-color: hsl(210, 80%, 45%);
            color: white;
            border: none;
            padding: 12px 24px;
            cursor: pointer;
            border-radius: 6px;
        }

        button:hover {
            background-color: hsl(210, 80%, 35%);
        }
    </style>
</head>
<body>

    <button>Click Me</button>

</body>
</html>
```

در این مثال Hue و Saturation ثابت هستند و با کاهش Lightness، رنگ دکمه در حالت Hover تیره‌تر می‌شود.

### **Example 3: کارت با پس‌زمینه شفاف**

```
<!DOCTYPE html>
<html>
<head>
    <title>Transparent Card</title>

    <style>
        body {
            background-color: hsl(210, 40%, 90%);
        }

        .card {
            background-color: hsla(210, 100%, 50%, 0.2);
            border: 2px solid hsl(210, 100%, 40%);
            padding: 20px;
            width: 300px;
        }

        .card h2 {
            color: hsl(210, 100%, 25%);
        }

        .card p {
            color: hsl(210, 20%, 30%);
        }
    </style>
</head>
<body>

    <div class="card">
        <h2>HSL Card</h2>

        <p>
            This card uses HSL and HSLA colors.
        </p>
    </div>

</body>
</html>
```

## **10. مقایسه HSL با RGB و HEX**

هر 3 روش برای تعریف رنگ در CSS استفاده می‌شوند، اما نحوه نمایش و کنترل رنگ در آن‌ها متفاوت است.

### **10.1. تعریف یک رنگ با 3 روش**

برای نمایش رنگ قرمز می‌توان از هر 3 روش استفاده کرد:

```
/* RGB */
color: rgb(255, 0, 0);

/* HEX */
color: #ff0000;

/* HSL */
color: hsl(0, 100%, 50%);
```

هر 3 کد رنگ قرمز یکسانی را نمایش می‌دهند.

### **10.2. جدول مقایسه**

|ویژگی|RGB|HEX|HSL|
|---|---|---|---|
|ساختار|`rgb(R, G, B)`|`#RRGGBB`|`hsl(H, S, L)`|
|روش تعریف|ترکیب کانال‌های رنگی|مقادیر هگزادسیمال|فام، اشباع و روشنایی|
|محدوده کانال‌ها|`0` تا `255`|`00` تا `FF`|درجه و درصد|
|کنترل روشنایی|غیرمستقیم|غیرمستقیم|مستقیم|
|کنترل اشباع|غیرمستقیم|غیرمستقیم|مستقیم|
|پشتیبانی از Alpha|`rgba()`|HEX هشت‌رقمی|`hsla()`|

### **10.3. چه زمانی از HSL استفاده کنیم؟**

HSL در شرایطی مفید است که بخواهیم رنگ‌های مرتبط با یکدیگر بسازیم.

برای مثال، اگر رنگ اصلی پروژه آبی باشد، می‌توان با ثابت نگه داشتن Hue و تغییر Lightness، نسخه‌های تیره و روشن آن را تولید کرد.

```
:root {
    --primary: hsl(210, 100%, 50%);
    --primary-dark: hsl(210, 100%, 35%);
    --primary-light: hsl(210, 100%, 75%);
}
```

این روش در طراحی موارد زیر کاربرد زیادی دارد:

- Color Palette
    
- Design System
    
- Theme
    
- Button States
    
- Background Variations
    
- UI Components
    

## **11. Beyond the Source**

در این بخش چند مفهوم تکمیلی را بررسی می‌کنیم که درک HSL و استفاده حرفه‌ای از آن را آسان‌تر می‌کنند.

### **11.1. Color Wheel چیست؟**

Color Wheel یا چرخه رنگ، مدلی دایره‌ای برای نمایش ارتباط رنگ‌ها با یکدیگر است.

در HSL، مقدار Hue بر اساس درجه‌ای از این چرخه تعیین می‌شود.

مقادیر مهم آن:

|Hue|رنگ|
|---|---|
|`0°`|Red|
|`30°`|Orange|
|`60°`|Yellow|
|`90°`|Yellow-Green|
|`120°`|Green|
|`150°`|Green-Cyan|
|`180°`|Cyan|
|`210°`|Blue-Cyan|
|`240°`|Blue|
|`270°`|Blue-Magenta|
|`300°`|Magenta|
|`330°`|Red-Magenta|
|`360°`|Red|

چرخه رنگ کمک می‌کند ارتباط بین رنگ‌ها را بهتر درک کنیم.

### **11.2. Complementary Colors**

Complementary Colors به رنگ‌های مکمل گفته می‌شود.

دو رنگ مکمل در چرخه رنگ در مقابل یکدیگر قرار می‌گیرند و اختلاف Hue آن‌ها معمولاً `180°` است.

برای محاسبه رنگ مکمل:

\[ H_{complementary} = (H + 180) \bmod 360 \]

مثال:

اگر Hue رنگ اول برابر `0` باشد:

\[ (0 + 180) \bmod 360 = 180 \]

بنابراین رنگ مکمل قرمز، Cyan خواهد بود.

```
.red {
    background-color: hsl(0, 100%, 50%);
}

.cyan {
    background-color: hsl(180, 100%, 50%);
}
```

مثال دیگر:

```
.blue {
    background-color: hsl(240, 100%, 50%);
}

.yellow {
    background-color: hsl(60, 100%, 50%);
}
```

استفاده از رنگ‌های مکمل در طراحی رابط کاربری می‌تواند تضاد بصری (Visual Contrast) ایجاد کند.

### **11.3. Analogous Colors**

Analogous Colors به رنگ‌هایی گفته می‌شود که در چرخه رنگ در کنار یکدیگر قرار دارند.

برای ساخت این مجموعه می‌توان Hue را به اندازه مشخصی افزایش یا کاهش داد.

مثال:

```
.color-1 {
    background-color: hsl(180, 100%, 50%);
}

.color-2 {
    background-color: hsl(200, 100%, 50%);
}

.color-3 {
    background-color: hsl(220, 100%, 50%);
}
```

این رنگ‌ها در محدوده آبی و فیروزه‌ای قرار دارند و معمولاً هماهنگی بصری مناسبی ایجاد می‌کنند.

### **11.4. Color Palette چیست؟**

Color Palette مجموعه‌ای از رنگ‌های هماهنگ است که در یک پروژه طراحی استفاده می‌شوند.

برای مثال، می‌توان یک Palette ساده با استفاده از HSL ساخت:

```
:root {
    /* Primary Colors */
    --primary: hsl(210, 100%, 50%);
    --primary-dark: hsl(210, 100%, 35%);
    --primary-light: hsl(210, 100%, 85%);

    /* Secondary Colors */
    --secondary: hsl(280, 70%, 50%);

    /* Neutral Colors */
    --white: hsl(0, 0%, 100%);
    --gray: hsl(0, 0%, 50%);
    --dark: hsl(0, 0%, 15%);
}
```

سپس می‌توان از این متغیرها در بخش‌های مختلف سایت استفاده کرد:

```
body {
    background-color: var(--white);
    color: var(--dark);
}

button {
    background-color: var(--primary);
    color: var(--white);
}

button:hover {
    background-color: var(--primary-dark);
}
```

مزیت استفاده از این روش:

- مدیریت ساده‌تر رنگ‌ها
    
- هماهنگی بیشتر بین اجزای سایت
    
- تغییر سریع Theme
    
- کاهش تکرار کد
    
- نگهداری آسان‌تر پروژه
    

### **11.5. تفاوت Alpha و Opacity**

این دو مفهوم به یکدیگر مرتبط هستند، اما در CSS دقیقاً یکسان عمل نمی‌کنند.

**Alpha در یک مقدار رنگی:**

```
.card {
    background-color: hsla(210, 100%, 50%, 0.5);
}
```

در این مثال فقط رنگ پس‌زمینه شفافیت دارد و محتوای کارت کاملاً مات باقی می‌ماند.

**Opacity روی کل عنصر:**

```
.card {
    background-color: hsl(210, 100%, 50%);
    opacity: 0.5;
}
```

در این حالت کل عنصر، از جمله متن و عناصر فرزند، تحت تأثیر شفافیت قرار می‌گیرند.

بنابراین اگر بخواهیم فقط پس‌زمینه شفاف باشد، استفاده از Alpha در HSL یا روش‌های مشابه مناسب‌تر است.

### **11.6. HSL در Design System**

در پروژه‌های بزرگ، رنگ‌ها معمولاً به شکل یک سیستم منظم تعریف می‌شوند.

برای مثال:

```
:root {
    --blue-100: hsl(210, 100%, 95%);
    --blue-200: hsl(210, 100%, 85%);
    --blue-300: hsl(210, 100%, 75%);
    --blue-400: hsl(210, 100%, 65%);
    --blue-500: hsl(210, 100%, 50%);
    --blue-600: hsl(210, 100%, 40%);
    --blue-700: hsl(210, 100%, 30%);
    --blue-800: hsl(210, 100%, 20%);
    --blue-900: hsl(210, 100%, 10%);
}
```

در این ساختار:

- Hue برای تمام رنگ‌ها ثابت است.
    
- Saturation ثابت نگه داشته شده است.
    
- Lightness تغییر می‌کند.
    

به این ترتیب می‌توان مجموعه‌ای از رنگ‌های تیره تا روشن ساخت.

نکته: در طراحی حرفه‌ای، تغییر Saturation نیز ممکن است لازم باشد تا طیف رنگ طبیعی‌تر و متعادل‌تری به دست آید.

### **11.7. تفاوت HSL و HSLA با Syntax مدرن CSS**

در CSS مدرن می‌توان HSL را با ساختار جدیدتری نیز نوشت.

ساختار متداول:

```
color: hsl(210, 100%, 50%);
```

ساختار مدرن با جداکننده فاصله‌ای:

```
color: hsl(210 100% 50%);
```

برای افزودن Alpha نیز می‌توان از `/` استفاده کرد:

```
color: hsl(210 100% 50% / 0.5);
```

این روش در CSS مدرن قابل استفاده است و به‌جای تابع جداگانه `hsla()`، می‌توان Alpha را مستقیماً به تابع `hsl()` اضافه کرد.

برای سازگاری با مثال‌های آموزشی قدیمی‌تر، همچنان ممکن است ساختار `hsla()` را مشاهده کنید.

## **12. Key Notes**

- HSL مخفف Hue، Saturation و Lightness است.
    
- Hue نوع رنگ را مشخص می‌کند.
    
- Hue معمولاً در محدوده `0` تا `360` درجه تعریف می‌شود.
    
- Saturation میزان اشباع یا خلوص رنگ را مشخص می‌کند.
    
- Saturation برابر `0%` باعث ایجاد خاکستری می‌شود.
    
- Saturation برابر `100%` بیشترین اشباع را ایجاد می‌کند.
    
- Lightness میزان روشنایی رنگ را مشخص می‌کند.
    
- Lightness برابر `0%` رنگ سیاه و برابر `100%` رنگ سفید تولید می‌کند.
    
- Lightness برابر `50%` روشنایی میانی است.
    
- HSLA نسخه دارای Alpha از HSL است.
    
- Alpha برابر `0` یعنی کاملاً شفاف و برابر `1` یعنی کاملاً مات.
    
- HSL برای ساخت طیف‌های مختلف یک رنگ کاربرد زیادی دارد.
    
- برای ساخت رنگ خاکستری می‌توان Hue و Saturation را روی `0` قرار داد.
    
- HSL در ساخت Color Palette و Design System بسیار کاربردی است.
    

## **13. Glossary**

|اصطلاح|معنی|
|---|---|
|HSL|Hue, Saturation, Lightness|
|HSLA|Hue, Saturation, Lightness, Alpha|
|Hue|فام یا نوع رنگ|
|Saturation|میزان اشباع رنگ|
|Lightness|میزان روشنایی|
|Alpha|میزان مات بودن رنگ|
|Opacity|میزان مات بودن عنصر|
|Transparency|شفافیت|
|Color Wheel|چرخه رنگ|
|Color Palette|مجموعه رنگ‌های هماهنگ|
|Complementary Colors|رنگ‌های مکمل|
|Analogous Colors|رنگ‌های مجاور در چرخه رنگ|
|Color Scheme|ترکیب‌بندی رنگ|
|Color Variation|تنوع یا تغییرات رنگ|
|Visual Contrast|تضاد بصری|
|Design System|سیستم طراحی|
|Theme|پوسته یا تم|
|Degree|درجه|
|Percentage|درصد|
|Shade|طیف تیره‌تر یا روشن‌تر رنگ|

## **14. Exercises**

### **Exercise 1: شناخت HSL**

کد زیر را بررسی کنید:

```
color: hsl(120, 100%, 50%);
```

به سوالات پاسخ دهید:

- مقدار Hue چیست؟
    
- مقدار Saturation چیست؟
    
- مقدار Lightness چیست؟
    
- رنگ نهایی چیست؟
    

### **Exercise 2: تشخیص Hue**

رنگ‌های مربوط به مقادیر زیر را مشخص کنید:

```
hsl(0, 100%, 50%);
hsl(60, 100%, 50%);
hsl(120, 100%, 50%);
hsl(180, 100%, 50%);
hsl(240, 100%, 50%);
hsl(300, 100%, 50%);
```

### **Exercise 3: تغییر Saturation**

کد زیر را بررسی کنید:

```
hsl(0, 100%, 50%);
hsl(0, 70%, 50%);
hsl(0, 40%, 50%);
hsl(0, 0%, 50%);
```

توضیح دهید با کاهش Saturation چه تغییری در رنگ ایجاد می‌شود.

### **Exercise 4: تغییر Lightness**

کدهای زیر را بررسی کنید:

```
hsl(240, 100%, 0%);
hsl(240, 100%, 25%);
hsl(240, 100%, 50%);
hsl(240, 100%, 75%);
hsl(240, 100%, 100%);
```

مشخص کنید هر کد چه نتیجه‌ای ایجاد می‌کند.

### **Exercise 5: ساخت رنگ خاکستری**

با استفاده از HSL، کد رنگ‌های زیر را بنویسید:

- Black
    
- White
    
- Gray
    
- Dark Gray
    
- Light Gray
    

### **Exercise 6: ساخت رنگ مکمل**

اگر Hue یک رنگ برابر `30` باشد، Hue رنگ مکمل آن را محاسبه کنید.

سپس هر دو رنگ را با HSL تعریف کنید.

### **Exercise 7: HSLA**

کد زیر را بررسی کنید:

```
background-color: hsla(240, 100%, 50%, 0.4);
```

به سوالات پاسخ دهید:

- رنگ اصلی چیست؟
    
- مقدار Alpha چقدر است؟
    
- رنگ چه میزان Opacity دارد؟
    
- چه تفاوتی با `hsl(240, 100%, 50%)` دارد؟
    

### **Exercise 8: ساخت طیف رنگی**

با استفاده از HSL، 5 رنگ آبی بسازید که Hue و Saturation یکسان اما Lightness متفاوت داشته باشند.

### **Exercise 9: طراحی صفحه**

یک صفحه HTML بسازید که شامل موارد زیر باشد:

- پس‌زمینه با HSL
    
- عنوان آبی با HSL
    
- پاراگراف خاکستری با HSL
    
- Border سبز با HSL
    
- یک دکمه با رنگ HSLA
    

### **Exercise 10: Color Palette**

یک Color Palette برای یک وب‌سایت آموزشی بسازید.

این Palette باید شامل موارد زیر باشد:

- Primary Color
    
- Primary Dark
    
- Primary Light
    
- Secondary Color
    
- Background Color
    
- Text Color
    
- Border Color
    

تمام رنگ‌ها باید با HSL تعریف شوند.

## **15. Exercise Answers**

### **Answer 1**

```
Hue        = 120
Saturation = 100%
Lightness  = 50%

Color      = Green
```

### **Answer 2**

|HSL|Color|
|---|---|
|`hsl(0, 100%, 50%)`|Red|
|`hsl(60, 100%, 50%)`|Yellow|
|`hsl(120, 100%, 50%)`|Green|
|`hsl(180, 100%, 50%)`|Cyan|
|`hsl(240, 100%, 50%)`|Blue|
|`hsl(300, 100%, 50%)`|Magenta|

### **Answer 3**

با کاهش Saturation، شدت و خلوص رنگ کاهش پیدا می‌کند و رنگ به سمت خاکستری می‌رود.

در مقدار `0%` دیگر فام رنگ قابل مشاهده نیست و نتیجه خاکستری خواهد بود.

### **Answer 4**

|HSL|نتیجه|
|---|---|
|`hsl(240, 100%, 0%)`|Black|
|`hsl(240, 100%, 25%)`|آبی بسیار تیره|
|`hsl(240, 100%, 50%)`|آبی|
|`hsl(240, 100%, 75%)`|آبی روشن|
|`hsl(240, 100%, 100%)`|White|

### **Answer 5**

```
.black {
    color: hsl(0, 0%, 0%);
}

.white {
    color: hsl(0, 0%, 100%);
}

.gray {
    color: hsl(0, 0%, 50%);
}

.dark-gray {
    color: hsl(0, 0%, 25%);
}

.light-gray {
    color: hsl(0, 0%, 80%);
}
```

### **Answer 6**

فرمول رنگ مکمل:

\[ (H + 180) \bmod 360 \]

بنابراین:

\[ (30 + 180) \bmod 360 = 210 \]

کدها:

```
.color-1 {
    background-color: hsl(30, 100%, 50%);
}

.color-2 {
    background-color: hsl(210, 100%, 50%);
}
```

### **Answer 7**

```
Hue        = 240
Saturation = 100%
Lightness  = 50%
Alpha      = 0.4
```

رنگ اصلی آبی است و مقدار Alpha برابر `0.4` یعنی رنگ 40٪ مات و 60٪ شفاف است.

تفاوت آن با HSL معمولی این است که رنگ HSL بدون Alpha کاملاً مات است.

### **Answer 8**

```
.blue-1 {
    background-color: hsl(240, 100%, 20%);
}

.blue-2 {
    background-color: hsl(240, 100%, 35%);
}

.blue-3 {
    background-color: hsl(240, 100%, 50%);
}

.blue-4 {
    background-color: hsl(240, 100%, 65%);
}

.blue-5 {
    background-color: hsl(240, 100%, 80%);
}
```

### **Answer 9**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Exercise</title>

    <style>
        body {
            background-color: hsl(210, 30%, 95%);
        }

        h1 {
            color: hsl(240, 100%, 50%);
        }

        p {
            color: hsl(0, 0%, 40%);
            border: 2px solid hsl(120, 100%, 30%);
            padding: 15px;
        }

        button {
            background-color: hsla(210, 100%, 50%, 0.8);
            color: hsl(0, 0%, 100%);
            border: none;
            padding: 10px 20px;
        }
    </style>
</head>
<body>

    <h1>HSL Colors</h1>

    <p>
        This page uses HSL and HSLA colors.
    </p>

    <button>Learn More</button>

</body>
</html>
```

### **Answer 10**

```
:root {
    /* Primary */
    --primary: hsl(210, 100%, 50%);
    --primary-dark: hsl(210, 100%, 35%);
    --primary-light: hsl(210, 100%, 85%);

    /* Secondary */
    --secondary: hsl(280, 70%, 50%);

    /* Background */
    --background: hsl(210, 30%, 97%);

    /* Text */
    --text: hsl(220, 20%, 20%);

    /* Border */
    --border: hsl(210, 20%, 80%);
}
```

---