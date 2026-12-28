# **فصل 27 - HTML Table Borders (حاشیه‌های جدول در HTML)**

## **1. مقدمه**

در HTML برای ایجاد جدول از تگ‌هایی مانند `<table>`، `<tr>`، `<th>` و `<td>` استفاده می‌کنیم.

اما برای مشخص کردن مرز جدول و سلول‌های آن، باید از CSS استفاده کنیم.

**Table Border** به خطوطی گفته می‌شود که اطراف جدول یا سلول‌های آن قرار می‌گیرند و باعث تفکیک بخش‌های مختلف جدول می‌شوند.

با استفاده از CSS می‌توانیم:

- برای کل جدول حاشیه ایجاد کنیم.
    
- برای سلول‌های جدول حاشیه جداگانه تعریف کنیم.
    
- حاشیه‌های مجاور را ادغام کنیم.
    
- رنگ حاشیه را تغییر دهیم.
    
- نوع خط حاشیه را مشخص کنیم.
    
- گوشه‌های حاشیه را گرد کنیم.
    
- حاشیه جدول را حذف کنیم، اما حاشیه سلول‌ها را نگه داریم.
    

در این فصل با روش‌های مختلف طراحی حاشیه جدول‌ها آشنا می‌شویم.

## **2. ایجاد حاشیه برای جدول (Add a Table Border)**

برای ایجاد حاشیه در جدول از ویژگی CSS به نام `border` استفاده می‌کنیم.

این ویژگی را می‌توانیم روی عناصر زیر اعمال کنیم:

- `table`
    
- `th`
    
- `td`
    

### **2.1. Syntax ویژگی Border**

```
selector {
    border: width style color;
}
```

اجزای اصلی:

- `width`: ضخامت حاشیه.
    
- `style`: نوع خط حاشیه.
    
- `color`: رنگ حاشیه.
    

مثال:

```
table, th, td {
    border: 1px solid black;
}
```

در این مثال:

- `1px`: ضخامت حاشیه برابر با 1 پیکسل است.
    
- `solid`: حاشیه به شکل خط ممتد نمایش داده می‌شود.
    
- `black`: رنگ حاشیه مشکی است.
    

### **2.2. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Table Border</title>

    <style>
        table, th, td {
            border: 1px solid black;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>City</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
            <td>Tehran</td>
        </tr>
        <tr>
            <td>Reza</td>
            <td>30</td>
            <td>Shiraz</td>
        </tr>
    </table>

</body>
</html>
```

در این مثال، برای جدول و تمام سلول‌های آن حاشیه مشکی ایجاد شده است.

**نکته:** وقتی برای `table`، `th` و `td` به‌صورت جداگانه حاشیه تعریف می‌کنیم، ممکن است خطوط حاشیه مجاور به شکل دوخطی دیده شوند. برای حل این مسئله از `border-collapse` استفاده می‌کنیم.

## **3. ادغام حاشیه‌های جدول (Collapsed Table Borders)**

در حالت پیش‌فرض، جدول از مدل حاشیه جداگانه (Separate Borders) استفاده می‌کند.

در این حالت، هر سلول حاشیه مستقل خودش را دارد و ممکن است بین دو سلول مجاور، دو خط حاشیه دیده شود.

برای ادغام حاشیه‌ها از ویژگی `border-collapse` استفاده می‌کنیم.

### **3.1. مقدار** `collapse`

```
table {
    border-collapse: collapse;
}
```

این مقدار باعث می‌شود حاشیه‌های مجاور به یک حاشیه مشترک تبدیل شوند.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Collapsed Borders</title>

    <style>
        table, th, td {
            border: 1px solid black;
            border-collapse: collapse;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>Product</th>
            <th>Price</th>
        </tr>
        <tr>
            <td>Laptop</td>
            <td>$1200</td>
        </tr>
        <tr>
            <td>Mouse</td>
            <td>$25</td>
        </tr>
    </table>

</body>
</html>
```

### **3.2. مقدار** `separate`

مقدار دیگر این ویژگی `separate` است.

```
table {
    border-collapse: separate;
}
```

در این حالت، حاشیه سلول‌ها از یکدیگر جدا باقی می‌مانند.

### **3.3. تفاوت Collapse و Separate**

|ویژگی|`collapse`|`separate`|
|---|---|---|
|وضعیت حاشیه‌ها|ادغام‌شده|جدا از یکدیگر|
|خطوط مشترک|یک خط|حاشیه‌های مستقل|
|فاصله بین سلول‌ها|قابل تنظیم با border-spacing نیست|قابل تنظیم با border-spacing|
|کاربرد|جدول‌های ساده و فشرده|جدول‌هایی با فاصله بین سلول‌ها|

**نکته مهم:** ویژگی `border-spacing` فقط زمانی کاربرد دارد که `border-collapse` برابر با `separate` باشد.

## **4. طراحی حاشیه با رنگ پس‌زمینه (Style Table Borders)**

یکی از روش‌های طراحی جدول، استفاده از رنگ پس‌زمینه برای سلول‌ها و رنگ متفاوت برای حاشیه‌ها است.

در مثال W3Schools از حاشیه سفید برای ایجاد ظاهری شبیه خطوط نامرئی استفاده می‌شود.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Styled Table Borders</title>

    <style>
        table, th, td {
            border: 1px solid white;
            border-collapse: collapse;
        }

        th, td {
            background-color: #96D4D4;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
        </tr>
        <tr>
            <td>Reza</td>
            <td>30</td>
        </tr>
    </table>

</body>
</html>
```

در این مثال:

- پس‌زمینه سلول‌ها به رنگ آبی روشن تغییر می‌کند.
    
- حاشیه سلول‌ها سفید است.
    
- حاشیه‌های جدول ادغام شده‌اند.
    

از آنجا که رنگ حاشیه و پس‌زمینه سند هر دو سفید هستند، حاشیه‌ها ممکن است نامرئی به نظر برسند.

### **4.1. ایجاد فاصله بصری با Border**

می‌توانیم از رنگ‌های مختلف برای ایجاد مرزبندی بین سلول‌ها استفاده کنیم.

```
table {
    border-collapse: collapse;
}

th, td {
    border: 2px solid white;
    background-color: #96D4D4;
    padding: 12px;
}
```

این روش برای ساخت جدول‌هایی با پس‌زمینه رنگی و مرزبندی روشن کاربرد دارد.

## **5. گرد کردن حاشیه‌ها (Round Table Borders)**

برای گرد کردن گوشه‌های حاشیه از ویژگی CSS به نام `border-radius` استفاده می‌کنیم.

```
table, th, td {
    border: 1px solid black;
    border-radius: 10px;
}
```

در این مثال، گوشه‌های حاشیه جدول و سلول‌ها گرد می‌شوند.

### **5.1. Syntax ویژگی Border Radius**

```
selector {
    border-radius: value;
}
```

مثال:

```
table {
    border-radius: 10px;
}
```

مقادیر مختلف:

```
table {
    border-radius: 5px;
}
```

```
table {
    border-radius: 15px;
}
```

```
table {
    border-radius: 50%;
}
```

هرچه مقدار `border-radius` بیشتر باشد، میزان گردی گوشه‌ها افزایش پیدا می‌کند.

### **5.2. گرد کردن گوشه‌های جداگانه**

می‌توانیم هر گوشه را به‌صورت مستقل گرد کنیم.

|ویژگی|کاربرد|
|---|---|
|`border-top-left-radius`|گوشه بالا سمت چپ|
|`border-top-right-radius`|گوشه بالا سمت راست|
|`border-bottom-left-radius`|گوشه پایین سمت چپ|
|`border-bottom-right-radius`|گوشه پایین سمت راست|

مثال:

```
table {
    border: 2px solid black;
    border-radius: 12px 12px 0 0;
}
```

در این مثال، دو گوشه بالایی گرد می‌شوند و دو گوشه پایینی بدون گردی باقی می‌مانند.

### **5.3. نکته مهم درباره Border Radius در جدول**

اعمال `border-radius` روی جدول همیشه به این معنا نیست که تمام حاشیه‌های داخلی سلول‌ها نیز گرد می‌شوند.

برای ایجاد یک جدول با گوشه‌های بیرونی گرد، می‌توانیم از روش زیر استفاده کنیم:

```
<div class="table-wrapper">
    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
        </tr>
        <tr>
            <td>Reza</td>
            <td>30</td>
        </tr>
    </table>
</div>
```

```
.table-wrapper {
    border: 1px solid black;
    border-radius: 12px;
    overflow: hidden;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid #dddddd;
}

tr:last-child td {
    border-bottom: none;
}
```

در این روش:

- `border-radius` روی عنصر والد قرار می‌گیرد.
    
- `overflow: hidden` محتوای داخلی را در محدوده گوشه‌های گرد نگه می‌دارد.
    
- حاشیه بیرونی جدول به‌صورت یکپارچه نمایش داده می‌شود.
    

## **6. حذف حاشیه اطراف جدول (Skip the Border Around the Table)**

گاهی می‌خواهیم فقط سلول‌های جدول حاشیه داشته باشند و دور کل جدول خطی وجود نداشته باشد.

برای این کار کافی است در انتخابگر CSS، عنصر `table` را حذف کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Table Without Outer Border</title>

    <style>
        th, td {
            border: 1px solid black;
            border-radius: 10px;
            padding: 10px;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
        </tr>
        <tr>
            <td>Reza</td>
            <td>30</td>
        </tr>
    </table>

</body>
</html>
```

در این مثال:

- سلول‌های عنوان و داده حاشیه دارند.
    
- خود جدول حاشیه مستقلی ندارد.
    
- گوشه‌های سلول‌ها گرد هستند.
    

**نکته:** وقتی برای `table` حاشیه تعریف نمی‌کنیم، مرورگر همچنان ساختار جدول را حفظ می‌کند؛ فقط خط بیرونی مشخصی برای آن ایجاد نمی‌شود.

## **7. انواع حاشیه‌ها (Border Styles)**

با استفاده از ویژگی `border-style` می‌توانیم ظاهر خطوط حاشیه را تغییر دهیم.

### **7.1. Syntax**

```
selector {
    border-style: value;
}
```

### **7.2. مقادیر Border Style**

|مقدار|توضیح|
|---|---|
|`dotted`|خط نقطه‌چین|
|`dashed`|خط‌چین|
|`solid`|خط ممتد|
|`double`|خط دوتایی|
|`groove`|حاشیه شیارمانند|
|`ridge`|حاشیه برجسته|
|`inset`|حاشیه با ظاهر فرورفته|
|`outset`|حاشیه با ظاهر بیرون‌زده|
|`none`|بدون حاشیه|
|`hidden`|حاشیه مخفی|

### **7.3. مثال Dotted**

```
th, td {
    border-style: dotted;
}
```

در این حالت، حاشیه سلول‌ها به‌صورت نقطه‌چین نمایش داده می‌شود.

### **7.4. مثال Dashed**

```
th, td {
    border-style: dashed;
}
```

### **7.5. مثال Double**

```
th, td {
    border-style: double;
}
```

### **7.6. مثال Solid**

```
th, td {
    border-style: solid;
}
```

### **7.7. تعیین Border Style برای هر سمت**

می‌توانیم نوع حاشیه هر طرف را جداگانه تعیین کنیم.

|ویژگی|کاربرد|
|---|---|
|`border-top-style`|نوع حاشیه بالا|
|`border-right-style`|نوع حاشیه راست|
|`border-bottom-style`|نوع حاشیه پایین|
|`border-left-style`|نوع حاشیه چپ|

مثال:

```
td {
    border-top-style: solid;
    border-right-style: dashed;
    border-bottom-style: dotted;
    border-left-style: double;
}
```

در این مثال، هر سمت سلول نوع حاشیه متفاوتی دارد.

## **8. تغییر رنگ حاشیه (Border Color)**

برای تغییر رنگ حاشیه از ویژگی CSS به نام `border-color` استفاده می‌کنیم.

### **8.1. Syntax**

```
selector {
    border-color: color;
}
```

مثال:

```
th, td {
    border-color: #96D4D4;
}
```

در این مثال، رنگ حاشیه سلول‌ها به رنگ آبی روشن تغییر می‌کند.

### **8.2. استفاده از نام رنگ**

```
td {
    border-color: red;
}
```

### **8.3. استفاده از HEX**

```
td {
    border-color: #ff0000;
}
```

### **8.4. استفاده از RGB**

```
td {
    border-color: rgb(255, 0, 0);
}
```

### **8.5. استفاده از RGBA**

```
td {
    border-color: rgba(255, 0, 0, 0.5);
}
```

### **8.6. تعیین رنگ جداگانه برای هر سمت**

```
td {
    border-top-color: red;
    border-right-color: blue;
    border-bottom-color: green;
    border-left-color: orange;
}
```

ویژگی‌های مرتبط:

|ویژگی|کاربرد|
|---|---|
|`border-top-color`|رنگ حاشیه بالا|
|`border-right-color`|رنگ حاشیه راست|
|`border-bottom-color`|رنگ حاشیه پایین|
|`border-left-color`|رنگ حاشیه چپ|

## **9. ترکیب ویژگی‌های Border**

می‌توانیم چند ویژگی مربوط به حاشیه را در یک دستور CSS ترکیب کنیم.

### **9.1. استفاده از Border Shorthand**

به‌جای نوشتن جداگانه ویژگی‌های ضخامت، نوع و رنگ، می‌توانیم از ویژگی ترکیبی `border` استفاده کنیم.

روش جداگانه:

```
td {
    border-width: 2px;
    border-style: solid;
    border-color: blue;
}
```

روش ترکیبی:

```
td {
    border: 2px solid blue;
}
```

هر دو روش نتیجه یکسانی دارند.

### **9.2. تعیین حاشیه برای هر سمت**

```
td {
    border-top: 2px solid red;
    border-right: 2px dashed blue;
    border-bottom: 2px dotted green;
    border-left: 2px double orange;
}
```

### **9.3. ویژگی‌های Border**

|ویژگی|کاربرد|
|---|---|
|`border`|تعیین تمام ویژگی‌های حاشیه|
|`border-width`|ضخامت حاشیه|
|`border-style`|نوع حاشیه|
|`border-color`|رنگ حاشیه|
|`border-radius`|گرد کردن گوشه‌ها|
|`border-top`|حاشیه بالا|
|`border-right`|حاشیه راست|
|`border-bottom`|حاشیه پایین|
|`border-left`|حاشیه چپ|

## **10. مثال عملی: طراحی جدول با انواع Border**

در این مثال یک جدول محصولات طراحی می‌کنیم که دارای حاشیه‌های رنگی، گوشه‌های گرد و پس‌زمینه متفاوت باشد.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Styled Table Borders</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
            border: 2px solid #333333;
        }

        th, td {
            border: 1px solid #999999;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #333333;
            color: white;
            border-color: #333333;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        tr:hover {
            background-color: #dddddd;
        }
    </style>
</head>
<body>

    <h1>Product List</h1>

    <table>
        <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Quantity</th>
        </tr>
        <tr>
            <td>Laptop</td>
            <td>$1200</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Mouse</td>
            <td>$25</td>
            <td>20</td>
        </tr>
        <tr>
            <td>Keyboard</td>
            <td>$50</td>
            <td>10</td>
        </tr>
    </table>

</body>
</html>
```

در این مثال از چند ویژگی استفاده شده است:

- `border`: ایجاد حاشیه برای جدول و سلول‌ها.
    
- `border-collapse`: ادغام حاشیه‌ها.
    
- `border-color`: تعیین رنگ حاشیه.
    
- `padding`: ایجاد فاصله داخلی.
    
- `nth-child(even)`: ایجاد سطرهای راه‌راه.
    
- `hover`: تغییر رنگ سطر هنگام قرار گرفتن نشانگر ماوس روی آن.
    

## **11. نکات تکمیلی (Beyond the Source)**

### **11.1. تفاوت Border و Outline**

هر دو ویژگی `border` و `outline` برای نمایش خطوط اطراف عناصر استفاده می‌شوند، اما رفتار آن‌ها متفاوت است.

|ویژگی|Border|Outline|
|---|---|---|
|محل قرارگیری|اطراف Box عنصر|خارج از Border|
|اشغال فضای Layout|بله|خیر|
|امکان تعیین هر سمت|بله|خیر، به شکل مستقل مشابه Border نیست|
|گرد کردن گوشه‌ها|با `border-radius`|با `outline` به شکل مستقل قابل تنظیم نیست|

مثال:

```
td {
    border: 2px solid black;
    outline: 2px solid red;
}
```

در این مثال:

- Border حاشیه اصلی سلول است.
    
- Outline خطی خارج از Border ایجاد می‌کند.
    

### **11.2. استفاده از Border در جدول‌های بدون حاشیه بیرونی**

اگر فقط بخواهیم خطوط جداکننده بین سطرها نمایش داده شوند، می‌توانیم از این روش استفاده کنیم:

```
table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid #dddddd;
}

th {
    border-bottom: 2px solid black;
}
```

این سبک در طراحی جدول‌های مدرن و داشبوردها کاربرد زیادی دارد.

### **11.3. تفاوت Border Style و Border Color**

این دو ویژگی وظایف متفاوتی دارند:

```
td {
    border-style: dashed;
    border-color: blue;
}
```

- `border-style` شکل خط را مشخص می‌کند.
    
- `border-color` رنگ خط را مشخص می‌کند.
    

### **11.4. ترتیب مقادیر Border**

در ویژگی ترکیبی `border` می‌توانیم ضخامت، نوع و رنگ را مشخص کنیم.

```
td {
    border: 2px solid red;
}
```

ترتیب معمول:

```
border: width style color;
```

مثال‌های دیگر:

```
td {
    border: dashed 2px blue;
}
```

```
td {
    border: green 3px double;
}
```

ترتیب این مقادیر انعطاف‌پذیر است؛ اما بهتر است برای خوانایی از الگوی `width style color` استفاده کنید.

## **12. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: تعریف Border فقط برای Table**

کد:

```
table {
    border: 1px solid black;
}
```

این کد فقط برای خود جدول حاشیه ایجاد می‌کند، نه برای تمام سلول‌های آن.

اگر می‌خواهید سلول‌ها نیز حاشیه داشته باشند:

```
table, th, td {
    border: 1px solid black;
}
```

### **اشتباه 2: فراموش کردن Border Style**

کد نامناسب:

```
td {
    border-width: 2px;
    border-color: red;
}
```

اگر `border-style` مشخص نشده باشد، مقدار پیش‌فرض آن `none` است و حاشیه نمایش داده نمی‌شود.

کد صحیح:

```
td {
    border-width: 2px;
    border-style: solid;
    border-color: red;
}
```

### **اشتباه 3: استفاده نادرست از Border Collapse**

اگر می‌خواهید خطوط مجاور به یکدیگر متصل شوند، باید از مقدار `collapse` استفاده کنید.

```
table {
    border-collapse: collapse;
}
```

### **اشتباه 4: انتظار گرد شدن تمام خطوط داخلی با Border Radius**

ویژگی `border-radius` برای گرد کردن گوشه‌های حاشیه است و الزاماً تمام خطوط داخلی جدول را تغییر نمی‌دهد.

### **اشتباه 5: استفاده از Border Color بدون Border Style**

تنظیم رنگ به‌تنهایی برای ایجاد حاشیه کافی نیست.

```
td {
    border-color: blue;
}
```

روش کامل:

```
td {
    border: 1px solid blue;
}
```

## **13. نکات کلیدی (Key Notes)**

- برای ایجاد حاشیه جدول از ویژگی CSS به نام `border` استفاده می‌کنیم.
    
- ویژگی `border` را می‌توان روی `table`، `th` و `td` اعمال کرد.
    
- برای ادغام حاشیه‌های مجاور از `border-collapse: collapse` استفاده می‌کنیم.
    
- مقدار `separate` حاشیه سلول‌ها را مستقل نگه می‌دارد.
    
- برای تعیین نوع خط از `border-style` استفاده می‌شود.
    
- برای تعیین رنگ خط از `border-color` استفاده می‌شود.
    
- برای گرد کردن گوشه‌ها از `border-radius` استفاده می‌کنیم.
    
- برای حذف حاشیه بیرونی جدول می‌توانیم `table` را از انتخابگر CSS حذف کنیم.
    
- مقدار `border-style` به‌صورت پیش‌فرض `none` است.
    
- ویژگی `border` یک ویژگی ترکیبی (Shorthand) است.
    
- می‌توان برای هر سمت عنصر، حاشیه متفاوتی تعریف کرد.
    
- `border-spacing` فقط در حالت `border-collapse: separate` کاربرد دارد.
    

## **14. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Table Border|حاشیه جدول|
|Border|حاشیه|
|Border Width|ضخامت حاشیه|
|Border Style|نوع حاشیه|
|Border Color|رنگ حاشیه|
|Border Radius|گردی گوشه‌ها|
|Collapsed Borders|حاشیه‌های ادغام‌شده|
|Separate Borders|حاشیه‌های جداگانه|
|Solid|خط ممتد|
|Dashed|خط‌چین|
|Dotted|نقطه‌چین|
|Double|خط دوتایی|
|Groove|حاشیه شیارمانند|
|Ridge|حاشیه برجسته|
|Outline|خط پیرامونی خارج از Border|
|Shorthand|ویژگی ترکیبی|
|Selector|انتخابگر CSS|

## **15. تمرین‌ها (Exercises)**

### **تمرین 1: ایجاد Border ساده**

یک جدول با 3 ستون Name، Age و City ایجاد کنید و برای تمام عناصر جدول حاشیه مشکی با ضخامت `1px` قرار دهید.

### **تمرین 2: ادغام حاشیه‌ها**

برای جدول تمرین قبلی از `border-collapse` استفاده کنید تا حاشیه‌های مجاور ادغام شوند.

### **تمرین 3: تغییر رنگ Border**

رنگ حاشیه سلول‌های جدول را به آبی تغییر دهید.

### **تمرین 4: استفاده از Border Style**

برای سلول‌های جدول از حاشیه نقطه‌چین استفاده کنید.

### **تمرین 5: ایجاد حاشیه دوتایی**

برای سلول‌های عنوان جدول از `double` استفاده کنید.

### **تمرین 6: گرد کردن گوشه‌ها**

برای جدول یک حاشیه ایجاد کنید و با `border-radius` گوشه‌های آن را گرد کنید.

### **تمرین 7: حذف حاشیه بیرونی**

جدولی ایجاد کنید که سلول‌های آن حاشیه داشته باشند، اما خود جدول حاشیه بیرونی نداشته باشد.

### **تمرین 8: حاشیه‌های متفاوت**

برای هر سمت سلول یک نوع حاشیه متفاوت تعریف کنید:

- بالا: `solid`
    
- راست: `dashed`
    
- پایین: `dotted`
    
- چپ: `double`
    

### **تمرین 9: طراحی Border رنگی**

یک جدول ایجاد کنید که:

- پس‌زمینه سلول‌ها آبی روشن باشد.
    
- حاشیه‌ها سفید باشند.
    
- حاشیه‌ها با `collapse` ادغام شوند.
    

### **تمرین 10: پروژه ترکیبی**

یک جدول محصولات ایجاد کنید که دارای موارد زیر باشد:

- حاشیه مشکی برای جدول.
    
- حاشیه خاکستری برای سلول‌ها.
    
- حاشیه ادغام‌شده.
    
- گوشه‌های بیرونی گرد.
    
- حاشیه پایین برای سلول‌ها.
    
- رنگ متفاوت برای عنوان ستون‌ها.
    

## **16. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>City</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>25</td>
        <td>Tehran</td>
    </tr>
</table>
```

```
table, th, td {
    border: 1px solid black;
}
```

### **پاسخ تمرین 2**

```
table {
    border-collapse: collapse;
}
```

### **پاسخ تمرین 3**

```
table, th, td {
    border: 1px solid blue;
}
```

### **پاسخ تمرین 4**

```
th, td {
    border: 1px dotted black;
}
```

### **پاسخ تمرین 5**

```
th {
    border: 2px double black;
}
```

### **پاسخ تمرین 6**

```
table {
    border: 1px solid black;
    border-radius: 10px;
}
```

### **پاسخ تمرین 7**

```
th, td {
    border: 1px solid black;
}
```

در این مثال برای خود `table` حاشیه‌ای تعریف نشده است.

### **پاسخ تمرین 8**

```
td {
    border-top: 2px solid black;
    border-right: 2px dashed blue;
    border-bottom: 2px dotted green;
    border-left: 2px double red;
}
```

### **پاسخ تمرین 9**

```
table, th, td {
    border: 1px solid white;
    border-collapse: collapse;
}

th, td {
    background-color: #96D4D4;
}
```

### **پاسخ تمرین 10**

```
<div class="table-wrapper">
    <table>
        <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Quantity</th>
        </tr>
        <tr>
            <td>Laptop</td>
            <td>$1200</td>
            <td>5</td>
        </tr>
        <tr>
            <td>Mouse</td>
            <td>$25</td>
            <td>20</td>
        </tr>
    </table>
</div>
```

```
.table-wrapper {
    border: 2px solid black;
    border-radius: 12px;
    overflow: hidden;
}

table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    border-bottom: 1px solid gray;
    text-align: left;
}

th {
    background-color: #333333;
    color: white;
}

tr:last-child td {
    border-bottom: none;
}
```

## **17. پروژه کوچک (Mini Project)**

### **طراحی جدول قیمت محصولات**

یک صفحه HTML ایجاد کنید که شامل یک جدول قیمت محصولات باشد.

**الزامات پروژه:**

1. یک عنوان اصلی با متن `Product Pricing` ایجاد کنید.
    
2. جدول شامل ستون‌های Product، Description، Price و Status باشد.
    
3. حداقل 5 محصول در جدول قرار دهید.
    
4. برای جدول حاشیه بیرونی ایجاد کنید.
    
5. حاشیه سلول‌ها از نوع `solid` باشد.
    
6. حاشیه‌های مجاور با `border-collapse` ادغام شوند.
    
7. برای سلول‌های عنوان رنگ پس‌زمینه متفاوت تعیین کنید.
    
8. گوشه‌های بیرونی جدول گرد باشند.
    
9. برای سطرهای زوج رنگ پس‌زمینه متفاوت در نظر بگیرید.
    
10. هنگام قرار گرفتن نشانگر ماوس روی هر سطر، رنگ آن تغییر کند.
    
11. جدول در نمایشگرهای کوچک قابلیت پیمایش افقی داشته باشد.
    

**چالش اضافه:**

- برای ستون Status از رنگ‌های متفاوت استفاده کنید.
    
- حاشیه ستون Price را به رنگ آبی تغییر دهید.
    
- برای جدول از `border-bottom` به‌جای حاشیه کامل تمام سلول‌ها استفاده کنید.
    

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. چگونه می‌توان برای یک جدول HTML حاشیه ایجاد کرد؟
    
2. ویژگی `border` چه کاربردی دارد؟
    
3. اجزای ویژگی ترکیبی `border` کدام‌اند؟
    
4. تفاوت `border` و `border-collapse` چیست؟
    
5. ویژگی `border-collapse` چه کاری انجام می‌دهد؟
    
6. تفاوت `collapse` و `separate` چیست؟
    
7. چرا ممکن است در یک جدول خطوط حاشیه دوگانه دیده شوند؟
    
8. ویژگی `border-style` چه کاربردی دارد؟
    
9. تفاوت `dotted` و `dashed` چیست؟
    
10. مقدار `double` چه نوع حاشیه‌ای ایجاد می‌کند؟
    
11. ویژگی `border-color` چه کاربردی دارد؟
    
12. چگونه می‌توان رنگ حاشیه هر سمت را جداگانه تعیین کرد؟
    
13. ویژگی `border-radius` چه کاری انجام می‌دهد؟
    
14. چگونه می‌توان گوشه‌های بالا را گرد کرد؟
    
15. چگونه می‌توان حاشیه بیرونی جدول را حذف کرد؟
    
16. تفاوت `border-top` و `border-bottom` چیست؟
    
17. تفاوت `border` و `outline` چیست؟
    
18. چرا تنظیم `border-color` به‌تنهایی ممکن است حاشیه‌ای نمایش ندهد؟
    
19. چگونه می‌توان برای هر سمت یک سلول Border متفاوت تعریف کرد؟
    
20. چگونه می‌توان یک جدول با حاشیه سفید و پس‌زمینه رنگی ایجاد کرد؟
    

## **19. خلاصه فصل (Summary)**

در این فصل با روش‌های مختلف ایجاد و طراحی حاشیه در جدول‌های HTML آشنا شدیم.

|ویژگی|کاربرد|
|---|---|
|`border`|ایجاد حاشیه|
|`border-width`|تعیین ضخامت|
|`border-style`|تعیین نوع خط|
|`border-color`|تعیین رنگ|
|`border-collapse`|ادغام حاشیه‌های مجاور|
|`border-radius`|گرد کردن گوشه‌ها|
|`border-top`|حاشیه بالا|
|`border-right`|حاشیه راست|
|`border-bottom`|حاشیه پایین|
|`border-left`|حاشیه چپ|

**نکته نهایی:** ساختار جدول با HTML ایجاد می‌شود، اما طراحی و کنترل حاشیه‌های آن با CSS انجام می‌گیرد. استفاده صحیح از `border`، `border-collapse`، `border-style` و `border-radius` به شما امکان می‌دهد جدول‌هایی خوانا و زیبا طراحی کنید.

---