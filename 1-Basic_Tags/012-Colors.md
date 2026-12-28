# **فصل 12 - HTML Colors (رنگ‌ها در HTML)**

## **1. مقدمه**

رنگ‌ها یکی از مهم‌ترین بخش‌های طراحی صفحات وب هستند. با استفاده از رنگ‌ها می‌توان ظاهر عناصر HTML را تغییر داد، بخش‌های مختلف صفحه را از یکدیگر متمایز کرد و تجربه کاربری (User Experience) بهتری ایجاد کرد.

در HTML، رنگ‌ها معمولاً از طریق ویژگی `style` و خصوصیت‌های CSS مشخص می‌شوند.

برای مثال می‌توانیم:

- رنگ متن را تغییر دهیم.
    
- رنگ پس‌زمینه عناصر را مشخص کنیم.
    
- رنگ حاشیه (Border) عناصر را تغییر دهیم.
    
- از رنگ‌های شفاف (Transparent Colors) استفاده کنیم.
    

در CSS روش‌های مختلفی برای تعریف رنگ وجود دارد:

1. Color Names
    
2. RGB
    
3. HEX
    
4. HSL
    
5. RGBA
    
6. HSLA
    

در این فصل با روش‌های مختلف تعیین رنگ و نحوه استفاده از آن‌ها آشنا می‌شویم.

## **2. Color Names (نام رنگ‌ها)**

یکی از ساده‌ترین روش‌های تعیین رنگ، استفاده از نام استاندارد رنگ‌ها است.

در HTML و CSS می‌توانیم به‌جای استفاده از کد رنگ، نام آن را مستقیماً بنویسیم.

### **Syntax**

```
<tag style="color: colorName;">
```

### **Example**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Colors</title>
</head>
<body>

    <h1 style="color: Tomato;">Hello World</h1>

    <p style="color: DodgerBlue;">
        This is a paragraph.
    </p>

    <p style="color: MediumSeaGreen;">
        This is another paragraph.
    </p>

</body>
</html>
```

در این مثال:

- `Tomato` رنگ متن عنوان را مشخص می‌کند.
    
- `DodgerBlue` رنگ متن پاراگراف اول را مشخص می‌کند.
    
- `MediumSeaGreen` رنگ متن پاراگراف دوم را مشخص می‌کند.
    

### **نام‌های رایج رنگ‌ها**

برخی از نام‌های استاندارد رنگ در CSS:

|Color Name|توضیح|
|---|---|
|`Red`|قرمز|
|`Blue`|آبی|
|`Green`|سبز|
|`Yellow`|زرد|
|`Orange`|نارنجی|
|`Purple`|بنفش|
|`Black`|مشکی|
|`White`|سفید|
|`Gray`|خاکستری|
|`Tomato`|قرمز مایل به گوجه‌ای|
|`DodgerBlue`|آبی روشن|
|`MediumSeaGreen`|سبز دریایی|
|`SlateBlue`|آبی مایل به بنفش|
|`Violet`|بنفش روشن|
|`LightGray`|خاکستری روشن|

CSS از 140 نام رنگ استاندارد پشتیبانی می‌کند.

### **نکات مهم**

- نام رنگ‌ها در CSS نسبت به حروف بزرگ و کوچک حساس نیستند (Case-Insensitive).
    
- می‌توانیم `red` یا `Red` یا `RED` بنویسیم.
    
- نام رنگ باید یکی از نام‌های معتبر و شناخته‌شده CSS باشد.
    

مثال:

```
<p style="color: red;">Red</p>

<p style="color: RED;">RED</p>

<p style="color: ReD;">ReD</p>
```

هر 3 پاراگراف با رنگ قرمز نمایش داده می‌شوند.

## **3. Background Color (رنگ پس‌زمینه)**

برای تعیین رنگ پس‌زمینه یک عنصر HTML از خصوصیت CSS به نام `background-color` استفاده می‌کنیم.

این خصوصیت رنگ ناحیه پس‌زمینه عنصر را مشخص می‌کند.

### **Syntax**

```
<tag style="background-color: colorName;">
```

### **Example 1: تغییر پس‌زمینه عنوان**

```
<h1 style="background-color: DodgerBlue;">
    Hello World
</h1>
```

در این مثال، پس‌زمینه عنصر `h1` به رنگ آبی تغییر می‌کند.

### **Example 2: تغییر پس‌زمینه پاراگراف**

```
<p style="background-color: Tomato;">
    This is a paragraph.
</p>
```

### **Example 3: استفاده از چند رنگ پس‌زمینه**

```
<!DOCTYPE html>
<html>
<head>
    <title>Background Colors</title>
</head>
<body>

    <h1 style="background-color: DodgerBlue;">
        Welcome to My Website
    </h1>

    <p style="background-color: Tomato;">
        This is the first paragraph.
    </p>

    <p style="background-color: MediumSeaGreen;">
        This is the second paragraph.
    </p>

    <div style="background-color: LightGray;">
        This is a container.
    </div>

</body>
</html>
```

در این مثال، برای هر عنصر یک رنگ پس‌زمینه متفاوت تعریف کرده‌ایم.

### **نکته مهم**

`background-color` فقط برای عناصر خاصی نیست و می‌توان آن را برای بیشتر عناصر HTML استفاده کرد.

مثلاً:

```
<body style="background-color: LightGray;">
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</body>
```

در این مثال، رنگ پس‌زمینه کل صفحه تغییر می‌کند.

## **4. Text Color (رنگ متن)**

برای تغییر رنگ نوشته‌های داخل عناصر HTML از خصوصیت CSS به نام `color` استفاده می‌کنیم.

### **Syntax**

```
<tag style="color: colorName;">
```

### **Example 1: تغییر رنگ عنوان**

```
<h1 style="color: Tomato;">
    Hello World
</h1>
```

### **Example 2: تغییر رنگ پاراگراف**

```
<p style="color: DodgerBlue;">
    This is a blue paragraph.
</p>
```

### **Example 3: استفاده از چند رنگ متن**

```
<!DOCTYPE html>
<html>
<head>
    <title>Text Colors</title>
</head>
<body>

    <h1 style="color: Tomato;">
        Main Heading
    </h1>

    <p style="color: DodgerBlue;">
        First paragraph.
    </p>

    <p style="color: MediumSeaGreen;">
        Second paragraph.
    </p>

    <p style="color: SlateBlue;">
        Third paragraph.
    </p>

</body>
</html>
```

در این مثال، رنگ متن هر عنصر به‌صورت جداگانه مشخص شده است.

### **تفاوت** `color` **و** `background-color`

این دو خصوصیت کاربرد متفاوتی دارند:

|Property|کاربرد|
|---|---|
|`color`|تغییر رنگ متن|
|`background-color`|تغییر رنگ پس‌زمینه|

مثال:

```
<p style="color: white; background-color: black;">
    White text on black background.
</p>
```

در این مثال:

- متن سفید است.
    
- پس‌زمینه مشکی است.
    

## **5. Border Color (رنگ حاشیه)**

برای تعیین رنگ حاشیه عناصر HTML می‌توانیم از خصوصیت `border` در CSS استفاده کنیم.

خصوصیت `border` می‌تواند چند ویژگی را به‌صورت هم‌زمان مشخص کند:

- Border Width: ضخامت حاشیه
    
- Border Style: نوع حاشیه
    
- Border Color: رنگ حاشیه
    

### **Syntax**

```
<tag style="border: width style color;">
```

### **Example 1: حاشیه قرمز**

```
<h1 style="border: 2px solid Tomato;">
    Hello World
</h1>
```

در این مثال:

- `2px` ضخامت حاشیه را مشخص می‌کند.
    
- `solid` نوع حاشیه را مشخص می‌کند.
    
- `Tomato` رنگ حاشیه را مشخص می‌کند.
    

### **Example 2: استفاده از رنگ‌های مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>Border Colors</title>
</head>
<body>

    <h1 style="border: 2px solid Tomato;">
        Tomato Border
    </h1>

    <h1 style="border: 2px solid DodgerBlue;">
        DodgerBlue Border
    </h1>

    <h1 style="border: 2px solid Violet;">
        Violet Border
    </h1>

</body>
</html>
```

### **Example 3: استفاده از Border با رنگ متن و پس‌زمینه**

```
<p style="
    color: white;
    background-color: DodgerBlue;
    border: 3px solid DarkBlue;
">
    This is a styled paragraph.
</p>
```

در این مثال، سه خصوصیت مختلف برای طراحی یک عنصر استفاده شده‌اند.

## **6. Color Values (مقادیر رنگ)**

علاوه بر نام رنگ‌ها، می‌توانیم از مقادیر عددی برای مشخص کردن رنگ استفاده کنیم.

روش‌های اصلی تعیین مقدار رنگ عبارت‌اند از:

|روش|ساختار|
|---|---|
|RGB|`rgb(red, green, blue)`|
|HEX|`#RRGGBB`|
|HSL|`hsl(hue, saturation, lightness)`|
|RGBA|`rgba(red, green, blue, alpha)`|
|HSLA|`hsla(hue, saturation, lightness, alpha)`|

در ادامه هر روش را بررسی می‌کنیم.

## **7. RGB Color (رنگ RGB)**

RGB مخفف سه رنگ اصلی زیر است:

- Red: قرمز
    
- Green: سبز
    
- Blue: آبی
    

مدل RGB یک مدل رنگی افزایشی (Additive Color Model) است که با ترکیب نور قرمز، سبز و آبی، رنگ‌های مختلف را ایجاد می‌کند.

در این مدل، هر رنگ با 3 مقدار عددی مشخص می‌شود.

### **Syntax**

```
rgb(red, green, blue)
```

هر یک از مقادیر دارای محدوده زیر هستند:

|رنگ|حداقل|حداکثر|
|---|---|---|
|Red|0|255|
|Green|0|255|
|Blue|0|255|

بنابراین هر کانال رنگی می‌تواند یکی از 256 مقدار ممکن را داشته باشد.

### **Example 1: رنگ قرمز**

```
<h1 style="background-color: rgb(255, 0, 0);">
    Red
</h1>
```

توضیح:

- Red برابر `255` است.
    
- Green برابر `0` است.
    
- Blue برابر `0` است.
    

در نتیجه رنگ نهایی قرمز خواهد بود.

### **Example 2: رنگ سبز**

```
<h1 style="background-color: rgb(0, 255, 0);">
    Green
</h1>
```

### **Example 3: رنگ آبی**

```
<h1 style="background-color: rgb(0, 0, 255);">
    Blue
</h1>
```

### **Example 4: رنگ سفید**

```
<h1 style="background-color: rgb(255, 255, 255);">
    White
</h1>
```

برای ایجاد رنگ سفید، شدت هر 3 کانال در بالاترین مقدار قرار می‌گیرد.

### **Example 5: رنگ مشکی**

```
<h1 style="background-color: rgb(0, 0, 0);">
    Black
</h1>
```

برای ایجاد رنگ مشکی، شدت هر 3 کانال برابر صفر است.

### **Example 6: ترکیب مقادیر مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>RGB Colors</title>
</head>
<body>

    <h1 style="background-color: rgb(255, 99, 71);">
        Tomato
    </h1>

    <h1 style="background-color: rgb(30, 144, 255);">
        DodgerBlue
    </h1>

    <h1 style="background-color: rgb(60, 179, 113);">
        MediumSeaGreen
    </h1>

</body>
</html>
```

### **جدول مقادیر مهم RGB**

|RGB Value|Color|
|---|---|
|`rgb(255, 0, 0)`|Red|
|`rgb(0, 255, 0)`|Green|
|`rgb(0, 0, 255)`|Blue|
|`rgb(255, 255, 0)`|Yellow|
|`rgb(255, 255, 255)`|White|
|`rgb(0, 0, 0)`|Black|
|`rgb(128, 128, 128)`|Gray|
|`rgb(255, 165, 0)`|Orange|

### **نکته تکمیلی: RGB درصدی**

در CSS می‌توان مقادیر RGB را به‌صورت درصدی نیز مشخص کرد.

```
color: rgb(100%, 0%, 0%);
```

این مقدار معادل قرمز کامل است.

در پروژه‌های معمولی، استفاده از مقادیر عددی `0` تا `255` رایج‌تر است.

## **8. HEX Color (رنگ هگزادسیمال)**

HEX مخفف Hexadecimal است و به سیستم عددی مبنای 16 اشاره دارد.

در CSS می‌توانیم از کدهای HEX برای تعیین رنگ استفاده کنیم.

هر کد HEX معمولی از 6 رقم یا حرف تشکیل شده است و با علامت `#` شروع می‌شود.

### **Syntax**

```
#RRGGBB
```

ساختار آن:

|بخش|مفهوم|
|---|---|
|`#`|نشان‌دهنده شروع کد HEX|
|`RR`|مقدار Red|
|`GG`|مقدار Green|
|`BB`|مقدار Blue|

هر جفت مقدار HEX محدوده `00` تا `FF` دارد.

این محدوده معادل `0` تا `255` در RGB است.

### **Example 1: رنگ قرمز**

```
<h1 style="background-color: #FF0000;">
    Red
</h1>
```

### **Example 2: رنگ سبز**

```
<h1 style="background-color: #00FF00;">
    Green
</h1>
```

### **Example 3: رنگ آبی**

```
<h1 style="background-color: #0000FF;">
    Blue
</h1>
```

### **Example 4: رنگ مشکی و سفید**

```
<h1 style="background-color: #000000;">
    Black
</h1>

<h1 style="background-color: #FFFFFF;">
    White
</h1>
```

### **Example 5: رنگ‌های مختلف**

```
<!DOCTYPE html>
<html>
<head>
    <title>HEX Colors</title>
</head>
<body>

    <h1 style="background-color: #FF6347;">
        Tomato
    </h1>

    <h1 style="background-color: #1E90FF;">
        DodgerBlue
    </h1>

    <h1 style="background-color: #3CB371;">
        MediumSeaGreen
    </h1>

</body>
</html>
```

### **جدول مقایسه HEX و RGB**

|Color|RGB|HEX|
|---|---|---|
|Red|`rgb(255, 0, 0)`|`#FF0000`|
|Green|`rgb(0, 255, 0)`|`#00FF00`|
|Blue|`rgb(0, 0, 255)`|`#0000FF`|
|White|`rgb(255, 255, 255)`|`#FFFFFF`|
|Black|`rgb(0, 0, 0)`|`#000000`|
|Yellow|`rgb(255, 255, 0)`|`#FFFF00`|

### **نکته تکمیلی: HEX کوتاه**

CSS از شکل کوتاه HEX نیز پشتیبانی می‌کند.

```
color: #F00;
```

این مقدار معادل کد زیر است:

```
color: #FF0000;
```

ساختار کوتاه فقط زمانی قابل استفاده است که هر جفت رقم در شکل کامل از یک رقم تکراری تشکیل شده باشد.

مثال:

|HEX کوتاه|HEX کامل|
|---|---|
|`#F00`|`#FF0000`|
|`#0F0`|`#00FF00`|
|`#00F`|`#0000FF`|
|`#FFF`|`#FFFFFF`|
|`#000`|`#000000`|

## **9. HSL Color (رنگ HSL)**

HSL مخفف 3 مفهوم زیر است:

- Hue: فام یا نوع رنگ
    
- Saturation: میزان اشباع رنگ
    
- Lightness: میزان روشنایی
    

در مدل HSL به‌جای تعیین شدت 3 کانال رنگی، از ویژگی‌های ظاهری رنگ استفاده می‌کنیم.

### **Syntax**

```
hsl(hue, saturation, lightness)
```

### **9.1. Hue**

Hue نوع یا فام رنگ را مشخص می‌کند.

مقدار Hue بر اساس درجه (Degree) از `0` تا `360` تعیین می‌شود.

|Degree|Color|
|---|---|
|`0`|Red|
|`60`|Yellow|
|`120`|Green|
|`180`|Cyan|
|`240`|Blue|
|`300`|Magenta|
|`360`|Red|

Hue مشخص می‌کند رنگ موردنظر در کدام قسمت چرخه رنگ قرار دارد.

### **9.2. Saturation**

Saturation میزان اشباع یا شدت رنگ را مشخص می‌کند.

مقدار آن به‌صورت درصدی از `0%` تا `100%` تعیین می‌شود.

- `0%`: رنگ بدون اشباع و در طیف خاکستری
    
- `50%`: اشباع متوسط
    
- `100%`: اشباع کامل
    

### **9.3. Lightness**

Lightness میزان روشنایی رنگ را مشخص می‌کند.

مقدار آن نیز از `0%` تا `100%` است.

- `0%`: مشکی
    
- `50%`: روشنایی معمول رنگ
    
- `100%`: سفید
    

### **Example 1: رنگ قرمز**

```
<h1 style="background-color: hsl(0, 100%, 50%);">
    Red
</h1>
```

در این مثال:

- Hue برابر `0` است.
    
- Saturation برابر `100%` است.
    
- Lightness برابر `50%` است.
    

### **Example 2: رنگ سبز**

```
<h1 style="background-color: hsl(120, 100%, 50%);">
    Green
</h1>
```

### **Example 3: رنگ آبی**

```
<h1 style="background-color: hsl(240, 100%, 50%);">
    Blue
</h1>
```

### **Example 4: تغییر میزان روشنایی**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Lightness</title>
</head>
<body>

    <h1 style="background-color: hsl(0, 100%, 25%);">
        Dark Red
    </h1>

    <h1 style="background-color: hsl(0, 100%, 50%);">
        Normal Red
    </h1>

    <h1 style="background-color: hsl(0, 100%, 75%);">
        Light Red
    </h1>

</body>
</html>
```

در این مثال Hue و Saturation ثابت هستند و فقط Lightness تغییر می‌کند.

### **Example 5: تغییر میزان اشباع**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Saturation</title>
</head>
<body>

    <h1 style="background-color: hsl(120, 0%, 50%);">
        No Saturation
    </h1>

    <h1 style="background-color: hsl(120, 50%, 50%);">
        Medium Saturation
    </h1>

    <h1 style="background-color: hsl(120, 100%, 50%);">
        Full Saturation
    </h1>

</body>
</html>
```

در این مثال Hue و Lightness ثابت هستند و فقط Saturation تغییر می‌کند.

## **10. RGBA Color (رنگ RGBA)**

RGBA نسخه توسعه‌یافته RGB است.

این مدل علاوه بر 3 کانال رنگی، یک مقدار دیگر به نام Alpha دارد.

Alpha میزان شفافیت رنگ را مشخص می‌کند.

### **Syntax**

```
rgba(red, green, blue, alpha)
```

ساختار:

|مقدار|کاربرد|
|---|---|
|Red|شدت رنگ قرمز|
|Green|شدت رنگ سبز|
|Blue|شدت رنگ آبی|
|Alpha|میزان شفافیت|

مقادیر RGB بین `0` تا `255` هستند.

مقدار Alpha معمولاً بین `0` تا `1` است:

|Alpha|مفهوم|
|---|---|
|`0`|کاملاً شفاف|
|`0.25`|شفافیت زیاد|
|`0.5`|نیمه‌شفاف|
|`0.75`|شفافیت کم|
|`1`|کاملاً مات|

### **Example 1: رنگ قرمز نیمه‌شفاف**

```
<h1 style="background-color: rgba(255, 0, 0, 0.5);">
    Semi-transparent Red
</h1>
```

### **Example 2: رنگ کاملاً شفاف**

```
<h1 style="background-color: rgba(255, 0, 0, 0);">
    Transparent Red
</h1>
```

در این مثال، رنگ پس‌زمینه کاملاً شفاف است.

### **Example 3: رنگ کاملاً مات**

```
<h1 style="background-color: rgba(255, 0, 0, 1);">
    Opaque Red
</h1>
```

### **Example 4: استفاده از چند مقدار Alpha**

```
<!DOCTYPE html>
<html>
<head>
    <title>RGBA Colors</title>
</head>
<body>

    <h1 style="background-color: rgba(255, 99, 71, 0.2);">
        Alpha 0.2
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.5);">
        Alpha 0.5
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 0.8);">
        Alpha 0.8
    </h1>

    <h1 style="background-color: rgba(255, 99, 71, 1);">
        Alpha 1
    </h1>

</body>
</html>
```

## **11. HSLA Color (رنگ HSLA)**

HSLA نسخه توسعه‌یافته HSL است.

این مدل علاوه بر Hue، Saturation و Lightness، مقدار Alpha را نیز در اختیار ما قرار می‌دهد.

### **Syntax**

```
hsla(hue, saturation, lightness, alpha)
```

### **Example 1: رنگ قرمز نیمه‌شفاف**

```
<h1 style="background-color: hsla(0, 100%, 50%, 0.5);">
    Semi-transparent Red
</h1>
```

### **Example 2: استفاده از چند مقدار Alpha**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSLA Colors</title>
</head>
<body>

    <h1 style="background-color: hsla(0, 100%, 50%, 0.2);">
        Alpha 0.2
    </h1>

    <h1 style="background-color: hsla(0, 100%, 50%, 0.5);">
        Alpha 0.5
    </h1>

    <h1 style="background-color: hsla(0, 100%, 50%, 0.8);">
        Alpha 0.8
    </h1>

    <h1 style="background-color: hsla(0, 100%, 50%, 1);">
        Alpha 1
    </h1>

</body>
</html>
```

### **تفاوت RGBA و HSLA**

|ویژگی|RGBA|HSLA|
|---|---|---|
|مدل رنگی|RGB|HSL|
|مقدار اول|Red|Hue|
|مقدار دوم|Green|Saturation|
|مقدار سوم|Blue|Lightness|
|مقدار چهارم|Alpha|Alpha|
|کاربرد|تعیین رنگ بر اساس کانال‌های RGB|تعیین رنگ بر اساس Hue، Saturation و Lightness|

هر دو مدل از Alpha برای کنترل شفافیت استفاده می‌کنند.

## **12. تفاوت روش‌های مختلف تعریف رنگ**

در این فصل با 6 روش تعیین رنگ آشنا شدیم.

|روش|نمونه|کاربرد|
|---|---|---|
|Color Name|`Tomato`|استفاده از نام رنگ|
|RGB|`rgb(255, 99, 71)`|تعیین رنگ با 3 کانال|
|HEX|`#FF6347`|تعیین رنگ با کد هگزادسیمال|
|HSL|`hsl(9, 100%, 64%)`|تعیین رنگ با فام، اشباع و روشنایی|
|RGBA|`rgba(255, 99, 71, 0.5)`|RGB همراه شفافیت|
|HSLA|`hsla(9, 100%, 64%, 0.5)`|HSL همراه شفافیت|

نکته جالب این است که مقادیر زیر همگی یک رنگ قرمز مایل به گوجه‌ای را مشخص می‌کنند:

```
color: Tomato;

color: rgb(255, 99, 71);

color: #FF6347;

color: hsl(9, 100%, 64%);

color: rgba(255, 99, 71, 1);

color: hsla(9, 100%, 64%, 1);
```

تفاوت آن‌ها در روش نمایش و تعیین مقدار رنگ است، نه الزاماً رنگ نهایی.

## **13. مثال جامع (Complete Example)**

در این مثال از روش‌های مختلف تعیین رنگ در یک صفحه HTML استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>HTML Colors</title>
</head>
<body style="background-color: #F5F5F5;">

    <!-- Main Heading -->
    <h1 style="
        color: Tomato;
        background-color: #222222;
        border: 3px solid DodgerBlue;
    ">
        HTML Colors
    </h1>

    <!-- Color Names -->
    <h2 style="color: MediumSeaGreen;">
        Color Names
    </h2>

    <p style="color: Tomato;">
        This text uses Tomato color.
    </p>

    <!-- RGB -->
    <h2 style="color: rgb(30, 144, 255);">
        RGB Colors
    </h2>

    <p style="background-color: rgb(255, 99, 71);">
        RGB Background
    </p>

    <!-- HEX -->
    <h2 style="color: #8A2BE2;">
        HEX Colors
    </h2>

    <p style="background-color: #D3D3D3;">
        HEX Background
    </p>

    <!-- HSL -->
    <h2 style="color: hsl(120, 100%, 25%);">
        HSL Colors
    </h2>

    <p style="background-color: hsl(200, 80%, 80%);">
        HSL Background
    </p>

    <!-- RGBA -->
    <h2 style="color: rgba(255, 0, 0, 0.8);">
        RGBA Colors
    </h2>

    <p style="background-color: rgba(0, 0, 255, 0.3);">
        RGBA Background
    </p>

    <!-- HSLA -->
    <h2 style="color: hsla(280, 100%, 50%, 0.8);">
        HSLA Colors
    </h2>

    <p style="background-color: hsla(120, 100%, 50%, 0.3);">
        HSLA Background
    </p>

</body>
</html>
```

در این مثال:

- رنگ پس‌زمینه کل صفحه با HEX مشخص شده است.
    
- رنگ متن عنوان اصلی با Color Name تعیین شده است.
    
- رنگ متن و پس‌زمینه بخش‌های مختلف با RGB و HSL مشخص شده‌اند.
    
- از RGBA و HSLA برای ایجاد رنگ‌های نیمه‌شفاف استفاده شده است.
    
- از `border` برای تعیین رنگ و ضخامت حاشیه استفاده شده است.
    

## **14. نکات تکمیلی و پیشرفته (Beyond the Source)**

### **14.1. تفاوت شفافیت رنگ با شفافیت عنصر**

یکی از نکات مهم در CSS تفاوت بین استفاده از Alpha و خصوصیت `opacity` است.

خصوصیت `opacity` میزان شفافیت کل عنصر و محتوای داخلی آن را تغییر می‌دهد.

مثال:

```
<div style="
    background-color: red;
    opacity: 0.5;
">
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
</div>
```

در این مثال، علاوه بر پس‌زمینه، متن و سایر محتویات داخل `div` نیز نیمه‌شفاف می‌شوند.

اما در مثال زیر:

```
<div style="
    background-color: rgba(255, 0, 0, 0.5);
">
    <h1>Hello World</h1>
    <p>This is a paragraph.</p>
</div>
```

فقط پس‌زمینه قرمز شفاف می‌شود و متن‌ها شفافیت خود را حفظ می‌کنند.

بنابراین:

|Property|تأثیر|
|---|---|
|`opacity`|شفافیت کل عنصر و محتوای آن|
|`rgba()`|شفافیت رنگ مشخص‌شده|
|`hsla()`|شفافیت رنگ مشخص‌شده|

### **14.2. استفاده از HEX همراه Alpha**

علاوه بر RGBA و HSLA، می‌توانیم با HEX نیز میزان شفافیت رنگ را مشخص کنیم.

ساختار HEX همراه Alpha به شکل زیر است:

```
#RRGGBBAA
```

در این ساختار:

- `RR`: مقدار قرمز
    
- `GG`: مقدار سبز
    
- `BB`: مقدار آبی
    
- `AA`: مقدار Alpha
    

مثال:

```
/* Red with 50% transparency */
background-color: #FF000080;
```

مقدار `80` تقریباً معادل 50 درصد شفافیت است.

### **14.3. استفاده از CSS برای مدیریت رنگ‌ها**

در مثال‌های این فصل بیشتر از Inline CSS استفاده کردیم.

اما در پروژه‌های واقعی بهتر است از Internal CSS یا External CSS استفاده کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>CSS Colors</title>

    <style>
        body {
            background-color: #F5F5F5;
        }

        h1 {
            color: #1E90FF;
        }

        p {
            color: #333333;
        }

        .highlight {
            background-color: #FFFF00;
        }
    </style>
</head>
<body>

    <h1>My Website</h1>

    <p>This is a paragraph.</p>

    <p class="highlight">
        This paragraph is highlighted.
    </p>

</body>
</html>
```

مزیت این روش:

- کاهش تکرار کد
    
- مدیریت آسان‌تر رنگ‌ها
    
- خوانایی بیشتر
    
- امکان استفاده مجدد از استایل‌ها
    

### **14.4. استفاده از CSS Variables برای رنگ‌ها**

در پروژه‌های بزرگ بهتر است رنگ‌های اصلی وب‌سایت را در متغیرهای CSS تعریف کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <title>CSS Color Variables</title>

    <style>
        :root {
            --primary-color: #1E90FF;
            --secondary-color: #2ECC71;
            --background-color: #F5F5F5;
            --text-color: #333333;
        }

        body {
            background-color: var(--background-color);
            color: var(--text-color);
        }

        h1 {
            color: var(--primary-color);
        }

        button {
            background-color: var(--secondary-color);
            color: white;
        }
    </style>
</head>
<body>

    <h1>My Website</h1>

    <p>Welcome to my website.</p>

    <button>Click Me</button>

</body>
</html>
```

در این مثال:

- `:root` محل تعریف متغیرهای سراسری CSS است.
    
- متغیرها با `--` شروع می‌شوند.
    
- برای استفاده از متغیر از تابع `var()` استفاده می‌کنیم.
    

این روش برای ساخت Color Palette یا پالت رنگی وب‌سایت بسیار مفید است.

### **14.5. مفهوم Color Palette**

Color Palette مجموعه‌ای از رنگ‌های انتخاب‌شده برای استفاده در طراحی یک وب‌سایت یا برنامه است.

یک پالت رنگی معمولاً شامل موارد زیر است:

|نوع رنگ|کاربرد|
|---|---|
|Primary|رنگ اصلی برند یا وب‌سایت|
|Secondary|رنگ مکمل|
|Background|رنگ پس‌زمینه|
|Text|رنگ متن|
|Success|نمایش پیام موفقیت|
|Warning|نمایش هشدار|
|Danger|نمایش خطا یا عملیات خطرناک|
|Border|رنگ حاشیه‌ها|

مثال:

```
:root {
    --primary: #2563EB;
    --secondary: #64748B;
    --success: #16A34A;
    --warning: #EAB308;
    --danger: #DC2626;

    --background: #F8FAFC;
    --text: #1E293B;
    --border: #CBD5E1;
}
```

### **14.6. کنتراست رنگ (Color Contrast)**

کنتراست به میزان تفاوت روشنایی بین دو رنگ گفته می‌شود.

در طراحی وب، کنتراست مناسب بین متن و پس‌زمینه اهمیت زیادی دارد.

مثال نامناسب:

```
<p style="color: lightgray; background-color: white;">
    This text may be difficult to read.
</p>
```

مثال مناسب‌تر:

```
<p style="color: #222222; background-color: white;">
    This text is easier to read.
</p>
```

برای طراحی دسترس‌پذیر (Accessible Design) باید کنتراست رنگ‌ها را نیز در نظر بگیریم.

طبق استاندارد WCAG:

- نسبت کنتراست متن معمولی برای سطح AA حداقل `4.5:1` است.
    
- نسبت کنتراست متن بزرگ برای سطح AA حداقل `3:1` است.
    

اندازه متن، ضخامت فونت و رنگ پس‌زمینه در بررسی کنتراست اهمیت دارند.

### **14.7. تفاوت HTML و CSS در مدیریت رنگ‌ها**

از نظر فنی، رنگ‌ها در طراحی صفحات وب توسط CSS مدیریت می‌شوند، نه توسط تگ‌های مستقل HTML.

HTML ساختار محتوا را مشخص می‌کند و CSS ظاهر آن را کنترل می‌کند.

مثال:

```
<h1>Hello World</h1>
```

این کد ساختار عنوان را مشخص می‌کند.

```
h1 {
    color: blue;
    background-color: lightgray;
}
```

این کد ظاهر عنوان را تغییر می‌دهد.

بنابراین بهتر است رنگ‌ها را با CSS مدیریت کنیم.

## **15. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از نام رنگ نامعتبر**

کد اشتباه:

```
<p style="color: MyBlue;">
    Hello World
</p>
```

`MyBlue` یک نام رنگ استاندارد نیست.

روش صحیح:

```
<p style="color: Blue;">
    Hello World
</p>
```

یا:

```
<p style="color: #0000FF;">
    Hello World
</p>
```

### **اشتباه 2: استفاده از مقدار RGB خارج از محدوده**

کد نامناسب:

```
color: rgb(300, -20, 500);
```

در RGB معمولی، مقادیر باید در محدوده `0` تا `255` باشند.

مثال صحیح:

```
color: rgb(255, 100, 50);
```

### **اشتباه 3: فراموش کردن علامت # در HEX**

کد اشتباه:

```
color: FF0000;
```

کد صحیح:

```
color: #FF0000;
```

### **اشتباه 4: استفاده از HEX ناقص**

کد اشتباه:

```
color: #FF00;
```

برای HEX معمولی باید از ساختار 3 یا 6 رقمی استفاده کنیم.

مثال صحیح:

```
color: #F00;
```

یا:

```
color: #FF0000;
```

### **اشتباه 5: فراموش کردن درصد در HSL**

کد اشتباه:

```
color: hsl(120, 100, 50);
```

کد صحیح:

```
color: hsl(120, 100%, 50%);
```

در HSL، مقادیر Saturation و Lightness باید به‌صورت درصدی مشخص شوند.

### **اشتباه 6: استفاده از Alpha خارج از محدوده معمول**

کد نامناسب:

```
background-color: rgba(255, 0, 0, 2);
```

برای Alpha معمولی باید از محدوده `0` تا `1` استفاده کنیم.

مثال صحیح:

```
background-color: rgba(255, 0, 0, 0.5);
```

### **اشتباه 7: استفاده از رنگ متن و پس‌زمینه مشابه**

کد نامناسب:

```
<p style="color: white; background-color: lightgray;">
    Hello World
</p>
```

به دلیل کنتراست پایین، خواندن متن دشوار می‌شود.

### **اشتباه 8: استفاده بیش از حد از Inline CSS**

کد نامناسب:

```
<h1 style="color: blue;">Title One</h1>

<h2 style="color: blue;">Title Two</h2>

<h3 style="color: blue;">Title Three</h3>
```

روش بهتر:

```
<style>
    h1,
    h2,
    h3 {
        color: blue;
    }
</style>

<h1>Title One</h1>
<h2>Title Two</h2>
<h3>Title Three</h3>
```

## **16. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Color|رنگ|
|Color Name|نام استاندارد رنگ|
|Color Value|مقدار رنگ|
|Background Color|رنگ پس‌زمینه|
|Text Color|رنگ متن|
|Border Color|رنگ حاشیه|
|RGB|مدل رنگی قرمز، سبز و آبی|
|HEX|سیستم عددی مبنای 16|
|HSL|مدل رنگی فام، اشباع و روشنایی|
|RGBA|مدل RGB همراه با Alpha|
|HSLA|مدل HSL همراه با Alpha|
|Hue|فام یا نوع رنگ|
|Saturation|میزان اشباع رنگ|
|Lightness|میزان روشنایی|
|Alpha|میزان شفافیت|
|Transparency|شفافیت|
|Opacity|میزان مات بودن یا کدری|
|Color Palette|پالت رنگی|
|Color Contrast|کنتراست رنگ|
|Additive Color Model|مدل رنگی افزایشی|
|CSS Variable|متغیر CSS|
|Accessible Design|طراحی دسترس‌پذیر|
|Inline CSS|CSS درون‌خطی|
|External CSS|CSS خارجی|

## **17. تمرین‌ها (Exercises)**

### **تمرین 1: استفاده از Color Names**

یک صفحه HTML بسازید و 5 عنوان با رنگ‌های مختلف ایجاد کنید.

از رنگ‌های زیر استفاده کنید:

- Tomato
    
- DodgerBlue
    
- MediumSeaGreen
    
- Violet
    
- Orange
    

### **تمرین 2: Background Color**

یک صفحه بسازید که شامل 3 پاراگراف با رنگ‌های پس‌زمینه متفاوت باشد.

### **تمرین 3: Text Color**

یک صفحه HTML ایجاد کنید که:

- عنوان اصلی قرمز باشد.
    
- عنوان فرعی آبی باشد.
    
- پاراگراف اول سبز باشد.
    
- پاراگراف دوم بنفش باشد.
    

### **تمرین 4: Border Color**

3 عنصر `h1` ایجاد کنید که هرکدام دارای حاشیه‌ای با رنگ متفاوت باشند.

ضخامت حاشیه‌ها `2px` باشد.

### **تمرین 5: RGB**

رنگ‌های زیر را با استفاده از RGB ایجاد کنید:

- Red
    
- Green
    
- Blue
    
- Yellow
    
- White
    
- Black
    

### **تمرین 6: HEX**

رنگ‌های زیر را با استفاده از HEX مشخص کنید:

- قرمز
    
- سبز
    
- آبی
    
- سفید
    
- مشکی
    
- نارنجی
    

### **تمرین 7: HSL**

با استفاده از HSL سه رنگ مختلف ایجاد کنید.

سپس:

- Hue را ثابت نگه دارید.
    
- Saturation را تغییر دهید.
    
- Lightness را تغییر دهید.
    

تأثیر هر تغییر را بررسی کنید.

### **تمرین 8: RGBA**

یک صفحه بسازید که شامل 4 عنصر با رنگ قرمز و Alphaهای زیر باشد:

- `0.2`
    
- `0.4`
    
- `0.6`
    
- `1`
    

تفاوت شفافیت آن‌ها را بررسی کنید.

### **تمرین 9: RGBA و Opacity**

دو عنصر ایجاد کنید:

- عنصر اول از `rgba()` استفاده کند.
    
- عنصر دوم از `opacity` استفاده کند.
    

هر دو را دارای متن و پس‌زمینه قرمز قرار دهید.

تفاوت شفافیت متن و پس‌زمینه را بررسی کنید.

### **تمرین 10: پروژه کوچک**

یک صفحه HTML با عنوان Color Gallery بسازید.

الزامات:

- یک عنوان اصلی داشته باشد.
    
- حداقل 6 بخش رنگی داشته باشد.
    
- از Color Names، RGB و HEX استفاده کند.
    
- برای هر بخش یک عنوان و توضیح قرار دهید.
    
- از Border برای جدا کردن بخش‌ها استفاده کنید.
    
- از RGBA برای نمایش رنگ‌های شفاف استفاده کنید.
    
- رنگ متن و پس‌زمینه باید کنتراست مناسبی داشته باشند.
    

## **18. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html>
<head>
    <title>Color Names</title>
</head>
<body>

    <h1 style="color: Tomato;">Tomato</h1>

    <h1 style="color: DodgerBlue;">DodgerBlue</h1>

    <h1 style="color: MediumSeaGreen;">MediumSeaGreen</h1>

    <h1 style="color: Violet;">Violet</h1>

    <h1 style="color: Orange;">Orange</h1>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<!DOCTYPE html>
<html>
<head>
    <title>Background Colors</title>
</head>
<body>

    <p style="background-color: Tomato;">
        First Paragraph
    </p>

    <p style="background-color: DodgerBlue;">
        Second Paragraph
    </p>

    <p style="background-color: MediumSeaGreen;">
        Third Paragraph
    </p>

</body>
</html>
```

### **پاسخ تمرین 3**

```
<!DOCTYPE html>
<html>
<head>
    <title>Text Colors</title>
</head>
<body>

    <h1 style="color: Red;">
        Main Heading
    </h1>

    <h2 style="color: Blue;">
        Sub Heading
    </h2>

    <p style="color: Green;">
        First Paragraph
    </p>

    <p style="color: Purple;">
        Second Paragraph
    </p>

</body>
</html>
```

### **پاسخ تمرین 4**

```
<!DOCTYPE html>
<html>
<head>
    <title>Border Colors</title>
</head>
<body>

    <h1 style="border: 2px solid Red;">
        Red Border
    </h1>

    <h1 style="border: 2px solid Blue;">
        Blue Border
    </h1>

    <h1 style="border: 2px solid Green;">
        Green Border
    </h1>

</body>
</html>
```

### **پاسخ تمرین 5**

```
<!DOCTYPE html>
<html>
<head>
    <title>RGB Colors</title>
</head>
<body>

    <h1 style="background-color: rgb(255, 0, 0);">
        Red
    </h1>

    <h1 style="background-color: rgb(0, 255, 0);">
        Green
    </h1>

    <h1 style="background-color: rgb(0, 0, 255);">
        Blue
    </h1>

    <h1 style="background-color: rgb(255, 255, 0);">
        Yellow
    </h1>

    <h1 style="background-color: rgb(255, 255, 255);">
        White
    </h1>

    <h1 style="background-color: rgb(0, 0, 0); color: white;">
        Black
    </h1>

</body>
</html>
```

### **پاسخ تمرین 6**

```
<!DOCTYPE html>
<html>
<head>
    <title>HEX Colors</title>
</head>
<body>

    <h1 style="background-color: #FF0000;">
        Red
    </h1>

    <h1 style="background-color: #00FF00;">
        Green
    </h1>

    <h1 style="background-color: #0000FF; color: white;">
        Blue
    </h1>

    <h1 style="background-color: #FFFFFF;">
        White
    </h1>

    <h1 style="background-color: #000000; color: white;">
        Black
    </h1>

    <h1 style="background-color: #FFA500;">
        Orange
    </h1>

</body>
</html>
```

### **پاسخ تمرین 7**

```
<!DOCTYPE html>
<html>
<head>
    <title>HSL Colors</title>
</head>
<body>

    <h1 style="background-color: hsl(120, 100%, 50%);">
        Full Saturation
    </h1>

    <h1 style="background-color: hsl(120, 50%, 50%);">
        Medium Saturation
    </h1>

    <h1 style="background-color: hsl(120, 100%, 25%);">
        Dark Green
    </h1>

    <h1 style="background-color: hsl(120, 100%, 75%);">
        Light Green
    </h1>

</body>
</html>
```

### **پاسخ تمرین 8**

```
<!DOCTYPE html>
<html>
<head>
    <title>RGBA Colors</title>
</head>
<body>

    <h1 style="background-color: rgba(255, 0, 0, 0.2);">
        Alpha 0.2
    </h1>

    <h1 style="background-color: rgba(255, 0, 0, 0.4);">
        Alpha 0.4
    </h1>

    <h1 style="background-color: rgba(255, 0, 0, 0.6);">
        Alpha 0.6
    </h1>

    <h1 style="background-color: rgba(255, 0, 0, 1);">
        Alpha 1
    </h1>

</body>
</html>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html>
<head>
    <title>RGBA vs Opacity</title>
</head>
<body>

    <div style="
        background-color: rgba(255, 0, 0, 0.5);
        padding: 20px;
    ">
        <h2>RGBA Example</h2>
        <p>Text remains fully opaque.</p>
    </div>

    <br>

    <div style="
        background-color: red;
        opacity: 0.5;
        padding: 20px;
    ">
        <h2>Opacity Example</h2>
        <p>Text is also transparent.</p>
    </div>

</body>
</html>
```

### **پاسخ تمرین 10**

در این تمرین، یک نمونه ساده از Color Gallery ایجاد می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Color Gallery</title>
</head>
<body style="background-color: #F5F5F5;">

    <h1 style="color: #222222;">
        Color Gallery
    </h1>

    <!-- Color Names -->
    <section style="
        background-color: Tomato;
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>Tomato</h2>
        <p>Color Name Example</p>
    </section>

    <!-- RGB -->
    <section style="
        background-color: rgb(30, 144, 255);
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>DodgerBlue</h2>
        <p>RGB Color Example</p>
    </section>

    <!-- HEX -->
    <section style="
        background-color: #2ECC71;
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>Green</h2>
        <p>HEX Color Example</p>
    </section>

    <!-- HSL -->
    <section style="
        background-color: hsl(280, 80%, 70%);
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>Purple</h2>
        <p>HSL Color Example</p>
    </section>

    <!-- RGBA -->
    <section style="
        background-color: rgba(255, 0, 0, 0.5);
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>Transparent Red</h2>
        <p>RGBA Color Example</p>
    </section>

    <!-- HSLA -->
    <section style="
        background-color: hsla(120, 100%, 50%, 0.5);
        border: 2px solid #222222;
        padding: 15px;
    ">
        <h2>Transparent Green</h2>
        <p>HSLA Color Example</p>
    </section>

</body>
</html>
```

## **19. سوالات مرور و مصاحبه (Review & Interview Questions)**

1. رنگ‌ها در HTML و CSS چه کاربردی دارند؟
    
2. چند روش برای مشخص کردن رنگ در CSS وجود دارد؟
    
3. Color Name چیست؟
    
4. آیا نام رنگ‌ها در CSS به حروف بزرگ و کوچک حساس است؟
    
5. تفاوت `color` و `background-color` چیست؟
    
6. چگونه می‌توان رنگ حاشیه یک عنصر را تغییر داد؟
    
7. RGB مخفف چیست؟
    
8. محدوده مقادیر RGB چقدر است؟
    
9. برای ایجاد رنگ سفید با RGB از چه مقادیری استفاده می‌کنیم؟
    
10. HEX چیست و چرا با علامت `#` شروع می‌شود؟
    
11. تفاوت HEX و RGB چیست؟
    
12. ساختار کد HEX معمولی چگونه است؟
    
13. HSL مخفف چیست؟
    
14. Hue چه کاربردی دارد؟
    
15. Saturation چه مفهومی دارد؟
    
16. Lightness چه مفهومی دارد؟
    
17. تفاوت RGB و HSL چیست؟
    
18. Alpha در RGBA و HSLA چه کاربردی دارد؟
    
19. تفاوت Alpha برابر `0` و `1` چیست؟
    
20. تفاوت `opacity` و `rgba()` چیست؟
    

## **20. خلاصه فصل (Summary)**

در این فصل با روش‌های مختلف تعیین رنگ در HTML و CSS آشنا شدیم.

مهم‌ترین نکات:

- برای تغییر رنگ متن از `color` استفاده می‌کنیم.
    
- برای تغییر رنگ پس‌زمینه از `background-color` استفاده می‌کنیم.
    
- برای تعیین رنگ حاشیه می‌توانیم از `border` استفاده کنیم.
    
- Color Names ساده‌ترین روش تعیین رنگ هستند.
    
- RGB از 3 کانال قرمز، سبز و آبی تشکیل شده است.
    
- HEX از سیستم عددی مبنای 16 استفاده می‌کند.
    
- HSL از Hue، Saturation و Lightness تشکیل شده است.
    
- RGBA نسخه دارای Alpha از RGB است.
    
- HSLA نسخه دارای Alpha از HSL است.
    
- Alpha میزان شفافیت رنگ را مشخص می‌کند.
    
- `opacity` برخلاف Alpha رنگ، روی کل عنصر و محتویات آن تأثیر می‌گذارد.
    
- استفاده از CSS Variables مدیریت رنگ‌ها را در پروژه‌های بزرگ آسان‌تر می‌کند.
    
- انتخاب رنگ مناسب و کنتراست کافی برای خوانایی و دسترس‌پذیری اهمیت دارد.
    

**نکته نهایی:** رنگ‌ها از طریق CSS مدیریت می‌شوند. در پروژه‌های واقعی بهتر است به‌جای تکرار Inline CSS، از External CSS و CSS Variables برای مدیریت یکپارچه رنگ‌ها استفاده کنیم.

---