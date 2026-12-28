# **فصل 28 - HTML Table Sizes (اندازه جدول‌ها در HTML)**

## **1. مقدمه**

در HTML می‌توانیم اندازه قسمت‌های مختلف یک جدول را با استفاده از CSS کنترل کنیم.

اندازه جدول‌ها فقط به کل جدول محدود نمی‌شود؛ بلکه می‌توانیم اندازه ستون‌ها و سطرهای آن را نیز به‌صورت جداگانه تنظیم کنیم.

برای این کار از ویژگی‌های CSS مانند `width` و `height` استفاده می‌کنیم.

مواردی که در این فصل بررسی می‌کنیم:

- تعیین عرض کل جدول (Table Width)
    
- تعیین عرض ستون‌ها (Table Column Width)
    
- تعیین ارتفاع سطرها (Table Row Height)
    
- استفاده از واحدهای مختلف اندازه‌گیری
    
- کنترل اندازه جدول با CSS
    
- مدیریت اندازه جدول در صفحات واکنش‌گرا
    

## **2. تعیین عرض جدول (Table Width)**

برای تعیین عرض کل جدول از ویژگی CSS به نام `width` استفاده می‌کنیم.

این ویژگی مشخص می‌کند جدول چه مقدار از فضای افقی عنصر والد خود را اشغال کند.

### **2.1. Syntax**

```
table {
    width: value;
}
```

مثال:

```
<table style="width: 100%;">
    <tr>
        <th>Firstname</th>
        <th>Lastname</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>Ahmadi</td>
        <td>25</td>
    </tr>
    <tr>
        <td>Reza</td>
        <td>Mohammadi</td>
        <td>30</td>
    </tr>
</table>
```

در این مثال، عرض جدول برابر با 100 درصد عرض عنصر والد آن است.

### **2.2. استفاده از واحد Percentage**

یکی از روش‌های تعیین عرض جدول، استفاده از درصد (`%`) است.

```
table {
    width: 100%;
}
```

در این حالت، جدول تمام عرض فضای در دسترس والد خود را اشغال می‌کند.

مثال‌های دیگر:

```
table {
    width: 80%;
}
```

```
table {
    width: 50%;
}
```

```
table {
    width: 25%;
}
```

نکته مهم: درصد نسبت به عرض عنصر والد محاسبه می‌شود، نه لزوماً عرض کل صفحه.

مثال:

```
<div class="container">
    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
        </tr>
    </table>
</div>
```

```
.container {
    width: 800px;
}

table {
    width: 50%;
}
```

در این مثال، عرض جدول برابر با 50 درصد عرض والد است؛ یعنی 400 پیکسل.

### **2.3. استفاده از Pixel**

می‌توانیم به‌جای درصد، از واحد پیکسل (`px`) استفاده کنیم.

```
table {
    width: 600px;
}
```

در این حالت، عرض جدول 600 پیکسل خواهد بود.

مثال:

```
<table style="width: 600px;">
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
```

### **2.4. تفاوت Percentage و Pixel**

|ویژگی|Percentage (`%`)|Pixel (`px`)|
|---|---|---|
|نوع اندازه|نسبی|ثابت|
|وابستگی به والد|دارد|ندارد|
|واکنش‌گرایی|معمولاً انعطاف‌پذیرتر|محدودتر|
|کاربرد|جدول‌های انعطاف‌پذیر|جدول‌های با اندازه مشخص|

## **3. تعیین عرض ستون‌ها (Table Column Width)**

گاهی می‌خواهیم عرض یک ستون مشخص را تغییر دهیم، بدون اینکه عرض تمام ستون‌های جدول یکسان باشد.

برای این کار می‌توانیم ویژگی `width` را روی عنصر `<th>` یا `<td>` قرار دهیم.

### **3.1. تعیین عرض با استفاده از** `<th>`

مثال:

```
<table style="width: 100%;">
    <tr>
        <th style="width: 70%;">Firstname</th>
        <th>Lastname</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>Ahmadi</td>
        <td>25</td>
    </tr>
    <tr>
        <td>Reza</td>
        <td>Mohammadi</td>
        <td>30</td>
    </tr>
</table>
```

در این مثال، عرض ستون اول روی 70 درصد تنظیم شده است.

### **3.2. تعیین عرض با استفاده از CSS**

به‌جای استفاده از Inline CSS می‌توانیم از انتخابگرهای CSS استفاده کنیم.

```
<table>
    <tr>
        <th class="name">Name</th>
        <th class="age">Age</th>
        <th class="city">City</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>25</td>
        <td>Tehran</td>
    </tr>
</table>
```

```
table {
    width: 100%;
}

.name {
    width: 50%;
}

.age {
    width: 20%;
}

.city {
    width: 30%;
}
```

در این مثال:

- ستون Name حدود 50 درصد عرض جدول را دریافت می‌کند.
    
- ستون Age حدود 20 درصد عرض جدول را دریافت می‌کند.
    
- ستون City حدود 30 درصد عرض جدول را دریافت می‌کند.
    

نکته: در جدول‌های ساده، مرورگر اندازه نهایی ستون‌ها را با توجه به عرض جدول، محتوا، محدودیت‌های اندازه و الگوریتم چیدمان جدول محاسبه می‌کند. بنابراین درصدهای مشخص‌شده همیشه به معنای عرض دقیق و مستقل برای هر ستون نیستند.

### **3.3. تعیین عرض ستون با استفاده از** `<colgroup>`

روش دیگر برای تعیین عرض ستون‌ها، استفاده از تگ‌های `<colgroup>` و `<col>` است.

این روش برای مدیریت اندازه ستون‌ها در جدول‌های بزرگ مناسب‌تر است.

```
<table>
    <colgroup>
        <col style="width: 50%;">
        <col style="width: 20%;">
        <col style="width: 30%;">
    </colgroup>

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

در این مثال:

- ستون اول 50 درصد عرض جدول را دریافت می‌کند.
    
- ستون دوم 20 درصد عرض جدول را دریافت می‌کند.
    
- ستون سوم 30 درصد عرض جدول را دریافت می‌کند.
    

**نکته:** تعداد و ترتیب عناصر `<col>` باید با ستون‌های جدول هماهنگ باشد.

## **4. تعیین ارتفاع سطرها (Table Row Height)**

برای تعیین ارتفاع یک سطر مشخص از جدول می‌توانیم از ویژگی CSS به نام `height` استفاده کنیم.

این ویژگی را روی عنصر `<tr>` قرار می‌دهیم.

### **4.1. Syntax**

```
tr {
    height: value;
}
```

مثال:

```
<table>
    <tr>
        <th>Firstname</th>
        <th>Lastname</th>
        <th>Age</th>
    </tr>
    <tr style="height: 200px;">
        <td>Ali</td>
        <td>Ahmadi</td>
        <td>25</td>
    </tr>
    <tr>
        <td>Reza</td>
        <td>Mohammadi</td>
        <td>30</td>
    </tr>
</table>
```

در این مثال، ارتفاع موردنظر برای سطر دوم 200 پیکسل است.

### **4.2. تعیین ارتفاع تمام سطرها**

می‌توانیم ارتفاع تمام سطرهای جدول را با CSS تنظیم کنیم.

```
tr {
    height: 50px;
}
```

در این مثال، برای تمام سطرها ارتفاع 50 پیکسل در نظر گرفته می‌شود.

### **4.3. تعیین ارتفاع سطرهای مشخص**

برای تعیین ارتفاع سطرهای مختلف می‌توانیم از کلاس‌ها استفاده کنیم.

```
<table>
    <tr class="header-row">
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr class="large-row">
        <td>Ali</td>
        <td>25</td>
    </tr>
    <tr class="small-row">
        <td>Reza</td>
        <td>30</td>
    </tr>
</table>
```

```
.header-row {
    height: 60px;
}

.large-row {
    height: 100px;
}

.small-row {
    height: 40px;
}
```

### **4.4. تفاوت Height و Min-Height**

ویژگی `height` ارتفاع موردنظر یک عنصر را مشخص می‌کند، اما ویژگی `min-height` حداقل ارتفاع موردنیاز را تعیین می‌کند.

مثال:

```
tr {
    height: 100px;
}
```

```
tr {
    min-height: 100px;
}
```

نکته مهم: در جدول‌های HTML، ارتفاع سطرها طبق الگوریتم مخصوص Table Layout محاسبه می‌شود. برای کنترل ارتفاع سطر، `height` روی `<tr>` کاربرد دارد، اما `min-height` روی خود `<tr>` همیشه مانند عناصر Block رفتار نمی‌کند.

اگر هدف شما ایجاد فاصله عمودی داخل سلول‌ها است، استفاده از `padding` روی `th` و `td` معمولاً روش قابل‌اعتمادتری است.

## **5. تعیین اندازه جدول با CSS**

در مثال‌های قبلی از ویژگی‌های `width` و `height` به‌صورت Inline CSS استفاده کردیم.

اما در پروژه‌های واقعی بهتر است CSS را از HTML جدا کنیم.

### **5.1. استفاده از Internal CSS**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Table Sizes</title>

    <style>
        table {
            width: 100%;
        }

        th, td {
            padding: 10px;
        }

        tr {
            height: 50px;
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

### **5.2. استفاده از External CSS**

HTML:

```
<link rel="stylesheet" href="style.css">

<table class="student-table">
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

CSS:

```
.student-table {
    width: 100%;
}

.student-table th,
.student-table td {
    padding: 12px;
}

.student-table tr {
    height: 50px;
}
```

استفاده از External CSS باعث می‌شود کد HTML خواناتر و مدیریت استایل‌ها ساده‌تر شود.

## **6. واحدهای اندازه‌گیری در جدول‌ها**

برای تعیین اندازه جدول‌ها می‌توانیم از واحدهای مختلف CSS استفاده کنیم.

|واحد|توضیح|مثال|
|---|---|---|
|`px`|پیکسل|`width: 500px;`|
|`%`|درصد نسبت به والد|`width: 80%;`|
|`em`|وابسته به اندازه فونت عنصر|`width: 30em;`|
|`rem`|وابسته به اندازه فونت ریشه|`width: 30rem;`|
|`vw`|درصدی از عرض Viewport|`width: 80vw;`|
|`vh`|درصدی از ارتفاع Viewport|`height: 50vh;`|

### **6.1. واحد Pixel**

```
table {
    width: 600px;
}
```

### **6.2. واحد Percentage**

```
table {
    width: 100%;
}
```

### **6.3. واحد Viewport Width**

```
table {
    width: 80vw;
}
```

در این مثال، عرض جدول برابر با 80 درصد عرض Viewport است.

### **6.4. واحد Rem**

```
table {
    width: 40rem;
}
```

اگر اندازه فونت ریشه مرورگر 16 پیکسل باشد، عرض محاسبه‌شده برابر با 640 پیکسل خواهد بود.

**نکته:** برای طراحی جدول‌های واکنش‌گرا، معمولاً ترکیب درصد، `max-width` و `min-width` کاربردی‌تر از استفاده صرف از اندازه‌های ثابت است.

## **7. کنترل حداقل و حداکثر اندازه جدول**

علاوه بر `width` و `height`، ویژگی‌های دیگری نیز برای کنترل محدوده اندازه جدول وجود دارند.

### **7.1. ویژگی** `min-width`

حداقل عرض عنصر را مشخص می‌کند.

```
table {
    min-width: 500px;
}
```

حتی اگر فضای موجود کمتر از 500 پیکسل باشد، جدول تلاش می‌کند این حداقل عرض را حفظ کند.

### **7.2. ویژگی** `max-width`

حداکثر عرض عنصر را مشخص می‌کند.

```
table {
    max-width: 1000px;
}
```

جدول نباید از 1000 پیکسل بیشتر شود، مگر اینکه محدودیت‌های دیگری مانند محتوا و شرایط Layout روی اندازه نهایی تأثیر بگذارند.

### **7.3. ترکیب Min-Width و Max-Width**

```
table {
    width: 100%;
    min-width: 500px;
    max-width: 1000px;
}
```

در این مثال:

- عرض جدول به‌صورت انعطاف‌پذیر تنظیم می‌شود.
    
- حداقل عرض آن 500 پیکسل است.
    
- حداکثر عرض آن 1000 پیکسل است.
    

### **7.4. استفاده از Width به همراه Max-Width**

یکی از الگوهای رایج برای طراحی جدول‌ها:

```
table {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
}
```

در این حالت:

- جدول تمام عرض فضای در دسترس را تا سقف 1200 پیکسل اشغال می‌کند.
    
- `margin: 0 auto` جدول را به‌صورت افقی در وسط قرار می‌دهد، زمانی که فضای اضافی وجود داشته باشد.
    

## **8. کنترل اندازه ستون‌ها با Table Layout**

ویژگی `table-layout` الگوریتم محاسبه عرض ستون‌ها را کنترل می‌کند.

دو مقدار مهم آن عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`auto`|مرورگر عرض ستون‌ها را با توجه به محتوا و شرایط جدول محاسبه می‌کند.|
|`fixed`|محاسبه عرض ستون‌ها بیشتر بر اساس عرض جدول و اندازه‌های تعیین‌شده انجام می‌شود.|

### **8.1. مقدار Auto**

```
table {
    width: 100%;
    table-layout: auto;
}
```

در این حالت، مرورگر محتوا و محدودیت‌های سلول‌ها را در تعیین اندازه ستون‌ها در نظر می‌گیرد.

### **8.2. مقدار Fixed**

```
table {
    width: 100%;
    table-layout: fixed;
}
```

در این حالت، مرورگر عرض ستون‌ها را بر اساس عرض جدول، اندازه‌های تعیین‌شده برای ستون‌ها و الگوریتم Fixed Table Layout محاسبه می‌کند.

مثال کامل:

```
<table class="fixed-table">
    <tr>
        <th>Name</th>
        <th>Description</th>
        <th>Price</th>
    </tr>
    <tr>
        <td>Laptop</td>
        <td>A powerful laptop for programming.</td>
        <td>$1200</td>
    </tr>
    <tr>
        <td>Mouse</td>
        <td>Wireless mouse.</td>
        <td>$25</td>
    </tr>
</table>
```

```
.fixed-table {
    width: 100%;
    table-layout: fixed;
    border-collapse: collapse;
}

.fixed-table th,
.fixed-table td {
    border: 1px solid black;
    padding: 10px;
}
```

### **8.3. تفاوت Auto و Fixed**

|ویژگی|`auto`|`fixed`|
|---|---|---|
|محاسبه عرض|وابسته به محتوا و محدودیت‌ها|وابسته به عرض جدول و اندازه‌های مشخص‌شده|
|کنترل عرض ستون|کمتر قابل پیش‌بینی|قابل پیش‌بینی‌تر|
|عملکرد در جدول‌های بزرگ|ممکن است محاسبات بیشتری نیاز داشته باشد|معمولاً محاسبه ساده‌تری دارد|
|کاربرد|جدول‌های محتوایی|جدول‌های با ساختار و اندازه مشخص|

## **9. جدول‌های واکنش‌گرا (Responsive Table Sizes)**

یکی از مشکلات رایج در طراحی جدول‌ها، نمایش آن‌ها در صفحه‌های کوچک است.

اگر جدول دارای ستون‌های زیادی باشد، ممکن است عرض آن از صفحه موبایل بیشتر شود.

برای مدیریت این وضعیت می‌توانیم از چند ویژگی CSS استفاده کنیم.

### **9.1. استفاده از Width Percentage**

```
table {
    width: 100%;
}
```

این روش باعث می‌شود جدول با عرض فضای والد هماهنگ شود.

اما اگر تعداد ستون‌ها زیاد باشد، ممکن است محتوا بیش از حد فشرده شود.

### **9.2. استفاده از Min-Width**

```
table {
    width: 100%;
    min-width: 600px;
}
```

با این روش، جدول بیش از حد کوچک نمی‌شود.

### **9.3. استفاده از Overflow**

جدول را داخل یک عنصر والد قرار می‌دهیم و برای آن `overflow-x: auto` تعریف می‌کنیم.

```
<div class="table-container">
    <table>
        <tr>
            <th>Name</th>
            <th>Email</th>
            <th>Phone</th>
            <th>City</th>
            <th>Country</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>ali@example.com</td>
            <td>09120000000</td>
            <td>Tehran</td>
            <td>Iran</td>
        </tr>
    </table>
</div>
```

```
.table-container {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 600px;
    border-collapse: collapse;
}

th, td {
    padding: 12px;
    border: 1px solid black;
}
```

در این مثال:

- جدول حداقل 600 پیکسل عرض دارد.
    
- والد جدول تمام عرض فضای موجود را می‌گیرد.
    
- اگر جدول از عرض والد بزرگ‌تر شود، اسکرول افقی ایجاد می‌شود.
    

## **10. مثال عملی: طراحی جدول با اندازه‌های متفاوت**

در این مثال یک جدول اطلاعات دانشجویان طراحی می‌کنیم که ستون‌ها و سطرهای آن اندازه‌های مشخصی داشته باشند.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Student Table</title>

    <style>
        .table-container {
            width: 100%;
            overflow-x: auto;
        }

        table {
            width: 100%;
            min-width: 500px;
            max-width: 1000px;
            table-layout: fixed;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid #dddddd;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #333333;
            color: white;
        }

        .name-column {
            width: 40%;
        }

        .age-column {
            width: 20%;
        }

        .city-column {
            width: 40%;
        }

        tr {
            height: 50px;
        }
    </style>
</head>
<body>

    <h1>Student Information</h1>

    <div class="table-container">
        <table>
            <tr>
                <th class="name-column">Name</th>
                <th class="age-column">Age</th>
                <th class="city-column">City</th>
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
            <tr>
                <td>Sarah</td>
                <td>22</td>
                <td>London</td>
            </tr>
        </table>
    </div>

</body>
</html>
```

در این مثال از موارد زیر استفاده کردیم:

- `width`: تعیین عرض جدول.
    
- `min-width`: جلوگیری از کوچک شدن بیش از حد جدول.
    
- `max-width`: محدود کردن حداکثر عرض.
    
- `table-layout: fixed`: کنترل بهتر اندازه ستون‌ها.
    
- `height`: تعیین ارتفاع سطرها.
    
- `overflow-x: auto`: ایجاد اسکرول افقی در صورت نیاز.
    

## **11. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از Width بدون در نظر گرفتن والد**

```
table {
    width: 100%;
}
```

این مقدار به معنای 100 درصد عرض صفحه نیست؛ بلکه نسبت به عرض فضای در دسترس عنصر والد محاسبه می‌شود.

### **اشتباه 2: استفاده از اندازه ثابت برای تمام دستگاه‌ها**

```
table {
    width: 1000px;
}
```

این روش ممکن است در صفحه‌های کوچک باعث ایجاد اسکرول افقی ناخواسته شود.

راهکار:

```
.table-container {
    width: 100%;
    overflow-x: auto;
}

table {
    min-width: 600px;
}
```

### **اشتباه 3: انتظار ارتفاع ثابت برای سطرها**

```
tr {
    height: 50px;
}
```

اگر محتوای سلول به فضای بیشتری نیاز داشته باشد، ارتفاع نهایی سطر می‌تواند افزایش پیدا کند.

### **اشتباه 4: تعیین عرض ستون‌ها بدون توجه به مجموع آن‌ها**

```
.first {
    width: 70%;
}

.second {
    width: 50%;
}
```

در این مثال مجموع عرض‌های درخواستی از 100 درصد بیشتر است.

بهتر است اندازه ستون‌ها را متناسب با یکدیگر تعیین کنیم.

### **اشتباه 5: استفاده نادرست از Min-Width و Max-Width**

```
table {
    min-width: 1000px;
    max-width: 500px;
}
```

در این مثال محدودیت‌ها با یکدیگر تناقض دارند.

### **اشتباه 6: تصور اینکه Width همیشه اندازه دقیق ستون است**

در الگوریتم `table-layout: auto`، محتوای سلول‌ها و شرایط جدول می‌توانند بر اندازه نهایی ستون تأثیر بگذارند.

برای کنترل قابل پیش‌بینی‌تر می‌توان از `table-layout: fixed` استفاده کرد.

## **12. نکات کلیدی (Key Notes)**

- برای تعیین عرض کل جدول از `width` روی `<table>` استفاده می‌کنیم.
    
- برای تعیین عرض ستون‌ها می‌توان از `width` روی `<th>` و `<td>` استفاده کرد.
    
- برای مدیریت عرض ستون‌ها می‌توان از `<colgroup>` و `<col>` استفاده کرد.
    
- برای تعیین ارتفاع سطر از `height` روی `<tr>` استفاده می‌شود.
    
- واحد `%` نسبت به فضای والد محاسبه می‌شود.
    
- واحد `px` یک اندازه ثابت CSS است.
    
- `min-width` حداقل عرض عنصر را مشخص می‌کند.
    
- `max-width` حداکثر عرض عنصر را محدود می‌کند.
    
- `table-layout: auto` اندازه ستون‌ها را با توجه به محتوا و شرایط جدول محاسبه می‌کند.
    
- `table-layout: fixed` کنترل قابل پیش‌بینی‌تری روی اندازه ستون‌ها فراهم می‌کند.
    
- برای ایجاد جدول واکنش‌گرا می‌توان از `overflow-x: auto` استفاده کرد.
    
- ارتفاع سطر ممکن است با توجه به محتوای سلول افزایش پیدا کند.
    
- برای طراحی بهتر، HTML را از CSS جدا نگه دارید.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Table Size|اندازه جدول|
|Table Width|عرض جدول|
|Table Height|ارتفاع جدول|
|Column Width|عرض ستون|
|Row Height|ارتفاع سطر|
|Width|عرض|
|Height|ارتفاع|
|Min-Width|حداقل عرض|
|Max-Width|حداکثر عرض|
|Min-Height|حداقل ارتفاع|
|Max-Height|حداکثر ارتفاع|
|Percentage|درصد|
|Pixel|پیکسل|
|Viewport|محدوده قابل مشاهده مرورگر|
|Table Layout|الگوریتم چیدمان جدول|
|Fixed Layout|چیدمان ثابت|
|Auto Layout|چیدمان خودکار|
|Responsive Table|جدول واکنش‌گرا|
|Overflow|سرریز محتوا|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1: تعیین عرض جدول**

یک جدول با 3 ستون Name، Age و City ایجاد کنید و عرض آن را روی `100%` تنظیم کنید.

### **تمرین 2: استفاده از Pixel**

عرض جدول تمرین قبلی را به `600px` تغییر دهید.

### **تمرین 3: استفاده از Percentage**

عرض جدول را روی `80%` قرار دهید.

### **تمرین 4: تعیین عرض ستون‌ها**

جدولی با 3 ستون ایجاد کنید و اندازه ستون‌ها را به شکل زیر تنظیم کنید:

- ستون اول: `50%`
    
- ستون دوم: `30%`
    
- ستون سوم: `20%`
    

### **تمرین 5: استفاده از Height**

ارتفاع سطر دوم جدول را روی `150px` قرار دهید.

### **تمرین 6: تعیین ارتفاع تمام سطرها**

با CSS ارتفاع تمام سطرهای جدول را روی `60px` تنظیم کنید.

### **تمرین 7: استفاده از Min-Width**

حداقل عرض جدول را `500px` قرار دهید.

### **تمرین 8: استفاده از Max-Width**

حداکثر عرض جدول را `1000px` تنظیم کنید.

### **تمرین 9: استفاده از Table Layout**

یک جدول با `table-layout: fixed` طراحی کنید و عرض ستون‌ها را مشخص کنید.

### **تمرین 10: طراحی جدول واکنش‌گرا**

جدولی با 5 ستون ایجاد کنید که:

- عرض آن `100%` باشد.
    
- حداقل عرض آن `600px` باشد.
    
- داخل یک عنصر با `overflow-x: auto` قرار بگیرد.
    

### **تمرین 11: استفاده از Colgroup**

با استفاده از `<colgroup>` و `<col>` عرض 3 ستون را به ترتیب روی `40%`، `30%` و `30%` تنظیم کنید.

### **تمرین 12: پروژه ترکیبی**

یک جدول اطلاعات کارمندان ایجاد کنید که:

- عرض آن `100%` باشد.
    
- حداکثر عرض آن `1200px` باشد.
    
- حداقل عرض آن `600px` باشد.
    
- ارتفاع سطرها `60px` باشد.
    
- ستون نام 40 درصد عرض جدول را بگیرد.
    
- ستون سن 20 درصد عرض جدول را بگیرد.
    
- ستون موقعیت شغلی 40 درصد عرض جدول را بگیرد.
    
- در صفحه‌های کوچک دارای اسکرول افقی باشد.
    

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<table style="width: 100%;">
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

### **پاسخ تمرین 2**

```
table {
    width: 600px;
}
```

### **پاسخ تمرین 3**

```
table {
    width: 80%;
}
```

### **پاسخ تمرین 4**

```
<table>
    <tr>
        <th style="width: 50%;">Name</th>
        <th style="width: 30%;">Age</th>
        <th style="width: 20%;">City</th>
    </tr>
    <tr>
        <td>Ali</td>
        <td>25</td>
        <td>Tehran</td>
    </tr>
</table>
```

### **پاسخ تمرین 5**

```
tr:nth-child(2) {
    height: 150px;
}
```

### **پاسخ تمرین 6**

```
tr {
    height: 60px;
}
```

### **پاسخ تمرین 7**

```
table {
    min-width: 500px;
}
```

### **پاسخ تمرین 8**

```
table {
    max-width: 1000px;
}
```

### **پاسخ تمرین 9**

```
<table class="fixed-table">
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
.fixed-table {
    width: 100%;
    table-layout: fixed;
}

.fixed-table th:nth-child(1) {
    width: 50%;
}

.fixed-table th:nth-child(2) {
    width: 20%;
}

.fixed-table th:nth-child(3) {
    width: 30%;
}
```

### **پاسخ تمرین 10**

```
<div class="table-container">
    <table>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>Email</th>
            <th>City</th>
            <th>Country</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
            <td>ali@example.com</td>
            <td>Tehran</td>
            <td>Iran</td>
        </tr>
    </table>
</div>
```

```
.table-container {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    min-width: 600px;
}
```

### **پاسخ تمرین 11**

```
<table>
    <colgroup>
        <col style="width: 40%;">
        <col style="width: 30%;">
        <col style="width: 30%;">
    </colgroup>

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

### **پاسخ تمرین 12**

```
<div class="table-container">
    <table class="employee-table">
        <tr>
            <th class="name">Name</th>
            <th class="age">Age</th>
            <th class="position">Position</th>
        </tr>
        <tr>
            <td>Ali</td>
            <td>25</td>
            <td>Developer</td>
        </tr>
        <tr>
            <td>Reza</td>
            <td>30</td>
            <td>Designer</td>
        </tr>
    </table>
</div>
```

```
.table-container {
    width: 100%;
    overflow-x: auto;
}

.employee-table {
    width: 100%;
    min-width: 600px;
    max-width: 1200px;
    table-layout: fixed;
    border-collapse: collapse;
}

.employee-table tr {
    height: 60px;
}

.employee-table th,
.employee-table td {
    border: 1px solid black;
    padding: 10px;
}

.employee-table .name {
    width: 40%;
}

.employee-table .age {
    width: 20%;
}

.employee-table .position {
    width: 40%;
}
```

## **16. پروژه کوچک (Mini Project)**

### **طراحی جدول اطلاعات محصولات**

یک صفحه HTML ایجاد کنید که شامل یک جدول اطلاعات محصولات باشد.

**الزامات پروژه:**

1. عنوان صفحه `Product Management` باشد.
    
2. یک عنوان اصلی با `<h1>` ایجاد کنید.
    
3. جدول دارای ستون‌های زیر باشد:
    
    - Product ID
        
    - Product Name
        
    - Category
        
    - Price
        
    - Quantity
        
    
4. حداقل 6 محصول در جدول قرار دهید.
    
5. عرض جدول برابر با `100%` باشد.
    
6. حداکثر عرض جدول `1200px` باشد.
    
7. حداقل عرض جدول `700px` باشد.
    
8. برای هر ستون عرض مشخصی تعیین کنید.
    
9. ارتفاع سطرها حداقل 50 پیکسل باشد.
    
10. از `table-layout: fixed` استفاده کنید.
    
11. جدول در نمایشگرهای کوچک قابلیت پیمایش افقی داشته باشد.
    
12. برای جدول حاشیه و Padding مناسب طراحی کنید.
    

**چالش اضافه:**

- برای ستون Product Name عرض بیشتری در نظر بگیرید.
    
- ارتفاع سطر عنوان را از سطرهای دیگر بیشتر کنید.
    
- با استفاده از Media Query اندازه‌های جدول را در نمایشگرهای مختلف تغییر دهید.
    

## **17. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. چگونه می‌توان عرض کل یک جدول HTML را مشخص کرد؟
    
2. تفاوت `width: 100%` و `width: 600px` چیست؟
    
3. درصد در CSS نسبت به چه عنصری محاسبه می‌شود؟
    
4. چگونه می‌توان عرض یک ستون مشخص را تغییر داد؟
    
5. برای تعیین عرض ستون‌ها از چه تگ‌هایی می‌توان استفاده کرد؟
    
6. تگ `<colgroup>` چه کاربردی دارد؟
    
7. چگونه می‌توان ارتفاع یک سطر مشخص را تغییر داد؟
    
8. تفاوت `height` و `min-height` چیست؟
    
9. ویژگی `min-width` چه کاربردی دارد؟
    
10. ویژگی `max-width` چه کاری انجام می‌دهد؟
    
11. تفاوت واحد `px` و `%` چیست؟
    
12. واحد `vw` چه مفهومی دارد؟
    
13. ویژگی `table-layout` چه کاربردی دارد؟
    
14. تفاوت `table-layout: auto` و `table-layout: fixed` چیست؟
    
15. چرا گاهی اندازه ستون‌ها مطابق مقدار تعیین‌شده نیست؟
    
16. چگونه می‌توان یک جدول واکنش‌گرا ایجاد کرد؟
    
17. ویژگی `overflow-x` چه کاربردی دارد؟
    
18. چرا استفاده از `min-width` برای جدول‌های چندستونه مفید است؟
    
19. چگونه می‌توان جدول را در وسط صفحه قرار داد؟
    
20. چگونه می‌توان برای ستون‌های جدول اندازه‌های متفاوت تعریف کرد؟
    

## **18. خلاصه فصل (Summary)**

در این فصل یاد گرفتیم چگونه اندازه بخش‌های مختلف جدول را با CSS کنترل کنیم.

|ویژگی|کاربرد|
|---|---|
|`width`|تعیین عرض جدول یا ستون|
|`height`|تعیین ارتفاع جدول یا سطر|
|`min-width`|تعیین حداقل عرض|
|`max-width`|تعیین حداکثر عرض|
|`min-height`|تعیین حداقل ارتفاع|
|`max-height`|تعیین حداکثر ارتفاع|
|`table-layout`|کنترل الگوریتم اندازه‌گذاری ستون‌ها|
|`overflow-x`|کنترل سرریز افقی|
|`<colgroup>`|گروه‌بندی ستون‌ها|
|`<col>`|تعریف ویژگی‌های ستون|

**نکته نهایی:** برای کنترل اندازه جدول‌ها از CSS استفاده کنید. `width` و `height` برای اندازه‌گذاری پایه، `min-width` و `max-width` برای محدود کردن اندازه و `table-layout` برای کنترل نحوه محاسبه عرض ستون‌ها کاربرد دارند.

---