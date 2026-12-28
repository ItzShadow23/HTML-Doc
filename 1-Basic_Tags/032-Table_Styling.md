# **فصل 32 - HTML Table Styling**

## **1. مقدمه**

در فصل‌های قبلی با ساختار جدول‌های HTML و ویژگی‌هایی مانند `colspan`، `rowspan`، `padding`، `spacing` و اندازه‌گذاری سلول‌ها آشنا شدیم.

در این فصل یاد می‌گیریم چگونه با استفاده از CSS ظاهر جدول‌ها را زیباتر، خواناتر و کاربردی‌تر کنیم.

HTML ساختار جدول را مشخص می‌کند و CSS مسئول طراحی ظاهری آن است. با CSS می‌توانیم:

- ردیف‌های جدول را به‌صورت یکی‌درمیان رنگ‌آمیزی کنیم.
    
- ستون‌های جدول را به‌صورت یکی‌درمیان رنگ‌آمیزی کنیم.
    
- ردیف‌ها و ستون‌ها را هم‌زمان رنگ‌آمیزی کنیم.
    
- بین ردیف‌ها خطوط جداکننده ایجاد کنیم.
    
- هنگام قرار گرفتن نشانگر ماوس روی یک ردیف، رنگ آن را تغییر دهیم.
    

## **2. Zebra-Striped Table چیست؟**

یکی از روش‌های رایج برای افزایش خوانایی جدول‌ها، استفاده از رنگ‌های متناوب برای ردیف‌ها است.

به این روش **Zebra Striping** گفته می‌شود.

در این روش، رنگ پس‌زمینه ردیف‌ها به‌صورت یکی‌درمیان تغییر می‌کند؛ برای مثال:

- ردیف اول سفید است.
    
- ردیف دوم آبی روشن است.
    
- ردیف سوم سفید است.
    
- ردیف چهارم آبی روشن است.
    

این روش باعث می‌شود تشخیص اطلاعات هر ردیف آسان‌تر شود؛ به‌خصوص زمانی که جدول ستون‌های زیادی دارد.

### **2.1. استفاده از** `:nth-child(even)`

برای انتخاب ردیف‌های زوج از شبه‌کلاس `:nth-child()` استفاده می‌کنیم.

```
tr:nth-child(even) {
    background-color: #D6EEEE;
}
```

در این مثال:

- `tr` تمام عناصر ردیف جدول را انتخاب می‌کند.
    
- `:nth-child(even)` فرزندان زوج را انتخاب می‌کند.
    
- `background-color` رنگ پس‌زمینه را مشخص می‌کند.
    

کلمه `even` به معنای زوج است و ردیف‌های دوم، چهارم، ششم و غیره را انتخاب می‌کند.

### **2.2. انتخاب ردیف‌های فرد با** `odd`

اگر بخواهیم ردیف‌های فرد را انتخاب کنیم، از `odd` استفاده می‌کنیم.

```
tr:nth-child(odd) {
    background-color: #D6EEEE;
}
```

در این حالت ردیف‌های اول، سوم، پنجم و غیره انتخاب می‌شوند.

### **2.3. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Zebra Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 12px;
            text-align: left;
        }

        tr:nth-child(even) {
            background-color: #D6EEEE;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Age</th>
        </tr>

        <tr>
            <td>Peter</td>
            <td>Griffin</td>
            <td>23</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>Griffin</td>
            <td>19</td>
        </tr>

        <tr>
            <td>Joe</td>
            <td>Swanson</td>
            <td>28</td>
        </tr>

        <tr>
            <td>Cleveland</td>
            <td>Brown</td>
            <td>21</td>
        </tr>
    </table>

</body>
</html>
```

نکته: در این مثال، انتخاب با `tr:nth-child(even)` بر اساس موقعیت ردیف در میان فرزندان والد انجام می‌شود. چون اولین ردیف جدول نیز یک عنصر `tr` است، ممکن است ردیف عنوان هم در شمارش زوج و فرد تأثیر بگذارد.

اگر بخواهیم فقط ردیف‌های اطلاعات را رنگ‌آمیزی کنیم، بهتر است از `<tbody>` استفاده کنیم و انتخابگر را محدود به آن کنیم:

```
tbody tr:nth-child(even) {
    background-color: #D6EEEE;
}
```

## **3. Vertical Zebra-Striped Table**

در روش قبلی، ردیف‌ها به‌صورت یکی‌درمیان رنگ‌آمیزی می‌شدند. اما می‌توانیم همین کار را برای ستون‌ها انجام دهیم.

به این روش **Vertical Zebra Striping** گفته می‌شود.

برای انتخاب ستون‌های زوج، از `:nth-child(even)` روی سلول‌های `td` و `th` استفاده می‌کنیم.

```
td:nth-child(even),
th:nth-child(even) {
    background-color: #D6EEEE;
}
```

در این مثال:

- `td:nth-child(even)` سلول‌های زوج در ردیف‌های داده را انتخاب می‌کند.
    
- `th:nth-child(even)` سلول‌های زوج در ردیف عنوان را انتخاب می‌کند.
    

استفاده از هر دو انتخابگر باعث می‌شود رنگ‌آمیزی هم روی عنوان ستون‌ها و هم روی اطلاعات جدول اعمال شود.

### **3.1. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Vertical Zebra Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 12px;
            text-align: left;
        }

        td:nth-child(even),
        th:nth-child(even) {
            background-color: #D6EEEE;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Age</th>
            <th>Country</th>
        </tr>

        <tr>
            <td>Peter</td>
            <td>Griffin</td>
            <td>23</td>
            <td>USA</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>Griffin</td>
            <td>19</td>
            <td>USA</td>
        </tr>
    </table>

</body>
</html>
```

در این جدول، ستون‌های دوم و چهارم رنگ پس‌زمینه متفاوتی خواهند داشت.

## **4. Combine Vertical and Horizontal Zebra Stripes**

می‌توانیم رنگ‌آمیزی افقی و عمودی را با یکدیگر ترکیب کنیم.

در این حالت:

- ردیف‌های زوج رنگ پس‌زمینه مشخصی دارند.
    
- ستون‌های زوج نیز رنگ پس‌زمینه مشخصی دارند.
    
- در محل تقاطع ردیف و ستون، رنگ‌ها روی یکدیگر تأثیر می‌گذارند.
    

برای این کار می‌توانیم از رنگ‌های شفاف استفاده کنیم.

### **4.1. استفاده از** `rgba()`

تابع `rgba()` برای تعریف رنگ همراه با میزان شفافیت استفاده می‌شود.

ساختار آن:

```
rgba(red, green, blue, alpha)
```

پارامتر `alpha` میزان شفافیت را مشخص می‌کند:

- `0` یعنی کاملاً شفاف.
    
- `1` یعنی کاملاً غیرشفاف.
    
- `0.5` یعنی 50 درصد شفافیت.
    

### **4.2. مثال ترکیب ردیف و ستون**

```
tr:nth-child(even) {
    background-color: rgba(150, 212, 212, 0.4);
}

th:nth-child(even),
td:nth-child(even) {
    background-color: rgba(150, 212, 212, 0.4);
}
```

در این مثال:

- ردیف‌های زوج رنگ‌آمیزی می‌شوند.
    
- ستون‌های زوج نیز رنگ‌آمیزی می‌شوند.
    
- رنگ دارای شفافیت است و می‌تواند با رنگ لایه زیرین ترکیب شود.
    

نکته مهم: اگر رنگ پس‌زمینه سلول‌ها به‌صورت کاملاً غیرشفاف تعیین شده باشد، ممکن است رنگ پس‌زمینه ردیف پشت سلول دیده نشود. برای مشاهده بهتر اثر ترکیب رنگ‌ها، باید شفافیت رنگ‌ها را در نظر بگیریم.

## **5. Horizontal Dividers**

یکی دیگر از روش‌های طراحی جدول، استفاده از خطوط افقی برای جدا کردن ردیف‌ها است.

به این خطوط **Horizontal Dividers** گفته می‌شود.

در این روش به‌جای قرار دادن کادر دور تمام سلول‌ها، فقط در قسمت پایین ردیف‌ها خط ایجاد می‌کنیم.

### **5.1. استفاده از** `border-bottom`

```
tr {
    border-bottom: 1px solid #ddd;
}
```

در این مثال:

- `border-bottom` حاشیه پایین عنصر را مشخص می‌کند.
    
- `1px` ضخامت خط است.
    
- `solid` نوع خط را مشخص می‌کند.
    
- `#ddd` رنگ خط را تعیین می‌کند.
    

### **5.2. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Horizontal Dividers</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 12px;
            text-align: left;
        }

        tr {
            border-bottom: 1px solid #ddd;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Savings</th>
        </tr>

        <tr>
            <td>Peter</td>
            <td>Griffin</td>
            <td>$100</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>Griffin</td>
            <td>$150</td>
        </tr>

        <tr>
            <td>Joe</td>
            <td>Swanson</td>
            <td>$300</td>
        </tr>
    </table>

</body>
</html>
```

در این مثال، هر ردیف با یک خط افقی از ردیف بعدی جدا می‌شود.

### **5.3. فقط خط جداکننده برای ردیف‌های اطلاعات**

اگر بخواهیم خط زیر عنوان جدول نمایش داده نشود و فقط ردیف‌های اطلاعات جدا شوند، می‌توانیم از `tbody` استفاده کنیم:

```
tbody tr {
    border-bottom: 1px solid #ddd;
}
```

یا برای حذف خط آخر جدول:

```
tbody tr:not(:last-child) {
    border-bottom: 1px solid #ddd;
}
```

در این مثال:

- `:not()` عناصر مطابق با انتخابگر داخل خود را حذف می‌کند.
    
- `:last-child` آخرین فرزند را انتخاب می‌کند.
    
- ترکیب آن‌ها تمام ردیف‌ها به‌جز آخرین ردیف را انتخاب می‌کند.
    

## **6. Hoverable Table**

یکی از قابلیت‌های کاربردی در طراحی جدول‌ها، تغییر رنگ ردیف هنگام قرار گرفتن نشانگر ماوس روی آن است.

به این قابلیت **Hover Effect** گفته می‌شود.

برای پیاده‌سازی آن از شبه‌کلاس `:hover` استفاده می‌کنیم.

```
tr:hover {
    background-color: #D6EEEE;
}
```

در این مثال، زمانی که نشانگر ماوس روی یک ردیف قرار بگیرد، رنگ پس‌زمینه آن تغییر می‌کند.

### **6.1. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hoverable Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 12px;
            text-align: left;
        }

        tr {
            border-bottom: 1px solid #ddd;
        }

        tr:hover {
            background-color: #D6EEEE;
        }
    </style>
</head>
<body>

    <table>
        <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Savings</th>
        </tr>

        <tr>
            <td>Peter</td>
            <td>Griffin</td>
            <td>$100</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>Griffin</td>
            <td>$150</td>
        </tr>

        <tr>
            <td>Joe</td>
            <td>Swanson</td>
            <td>$300</td>
        </tr>
    </table>

</body>
</html>
```

### **6.2. محدود کردن Hover به ردیف‌های اطلاعات**

اگر نخواهیم ردیف عنوان هنگام Hover تغییر رنگ دهد، می‌توانیم انتخابگر را به `tbody` محدود کنیم:

```
tbody tr:hover {
    background-color: #D6EEEE;
}
```

این روش در جدول‌هایی که از `<thead>` و `<tbody>` استفاده می‌کنند، کاربردی‌تر است.

## **7. مرور انتخابگرهای مهم CSS در طراحی جدول**

در این فصل چند انتخابگر CSS را به‌کار بردیم که در ادامه خلاصه آن‌ها را مشاهده می‌کنیم.

|انتخابگر|کاربرد|
|---|---|
|`tr`|انتخاب تمام ردیف‌ها|
|`td`|انتخاب سلول‌های اطلاعات|
|`th`|انتخاب سلول‌های عنوان|
|`:nth-child(even)`|انتخاب فرزندان زوج|
|`:nth-child(odd)`|انتخاب فرزندان فرد|
|`:hover`|انتخاب عنصر هنگام قرار گرفتن نشانگر ماوس روی آن|
|`:last-child`|انتخاب آخرین فرزند|
|`:not()`|حذف عناصر مطابق با انتخابگر مشخص|

### **7.1. تفاوت** `nth-child()` **و** `nth-of-type()`

این دو انتخابگر شبیه یکدیگر هستند، اما رفتار متفاوتی دارند.

`nth-child()` موقعیت عنصر را در میان تمام فرزندان والد بررسی می‌کند.

```
tr:nth-child(even) {
    background-color: lightblue;
}
```

اما `nth-of-type()` موقعیت عنصر را در میان عناصر هم‌نوع بررسی می‌کند.

```
tr:nth-of-type(even) {
    background-color: lightblue;
}
```

در جدول‌های ساده ممکن است نتیجه این دو یکسان باشد، اما در ساختارهای پیچیده تفاوت آن‌ها اهمیت پیدا می‌کند.

## **8. نکات تکمیلی و پیشرفته**

### **8.1. استفاده از** `thead`**،** `tbody` **و** `tfoot`

برای ساختاردهی بهتر جدول، بهتر است بخش‌های مختلف آن را با عناصر معنایی جدا کنیم.

```
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Peter</td>
            <td>23</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>19</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total</td>
            <td>2 People</td>
        </tr>
    </tfoot>
</table>
```

با استفاده از این ساختار می‌توانیم هر بخش را مستقل طراحی کنیم:

```
thead {
    background-color: #333;
    color: white;
}

tbody tr:nth-child(even) {
    background-color: #f2f2f2;
}

tfoot {
    background-color: #ddd;
    font-weight: bold;
}
```

### **8.2. ترکیب چند افکت**

می‌توانیم Zebra Striping، خطوط جداکننده و Hover Effect را در یک جدول استفاده کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Styled Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 14px;
            text-align: left;
        }

        thead {
            background-color: #333;
            color: white;
        }

        tbody tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        tbody tr {
            border-bottom: 1px solid #ddd;
        }

        tbody tr:hover {
            background-color: #d6eeee;
        }
    </style>
</head>
<body>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Age</th>
                <th>Country</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>Peter</td>
                <td>23</td>
                <td>USA</td>
            </tr>

            <tr>
                <td>Lois</td>
                <td>19</td>
                <td>USA</td>
            </tr>

            <tr>
                <td>Joe</td>
                <td>28</td>
                <td>Canada</td>
            </tr>

            <tr>
                <td>Cleveland</td>
                <td>21</td>
                <td>USA</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

### **8.3. استفاده از** `transition`

برای نرم‌تر شدن تغییر رنگ هنگام Hover می‌توانیم از `transition` استفاده کنیم.

```
tbody tr {
    transition: background-color 0.3s ease;
}

tbody tr:hover {
    background-color: #D6EEEE;
}
```

در این مثال:

- `0.3s` مدت زمان تغییر است.
    
- `ease` نحوه تغییر سرعت انیمیشن را مشخص می‌کند.
    

### **8.4. استفاده از Class برای طراحی اختصاصی**

گاهی لازم است فقط یک ردیف یا ستون خاص طراحی متفاوتی داشته باشد.

در این شرایط می‌توانیم از `class` استفاده کنیم.

```
<table>
    <tr>
        <th>Name</th>
        <th>Status</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td class="success">Completed</td>
    </tr>

    <tr>
        <td>Lois</td>
        <td class="warning">Pending</td>
    </tr>

    <tr>
        <td>Joe</td>
        <td class="danger">Failed</td>
    </tr>
</table>
```

```
.success {
    background-color: #d4edda;
    color: #155724;
}

.warning {
    background-color: #fff3cd;
    color: #856404;
}

.danger {
    background-color: #f8d7da;
    color: #721c24;
}
```

### **8.5. نکته Accessibility**

تغییر رنگ نباید تنها راه انتقال مفهوم باشد.

برای مثال، اگر وضعیت یک کار با رنگ سبز مشخص شده است، بهتر است متن `Completed` نیز در سلول وجود داشته باشد.

همچنین برای طراحی جدول‌های قابل دسترس:

- از `<th>` برای عنوان ستون‌ها استفاده کنید.
    
- در صورت نیاز از `scope="col"` و `scope="row"` استفاده کنید.
    
- کنتراست رنگ متن و پس‌زمینه را مناسب نگه دارید.
    
- مطمئن شوید اطلاعات جدول بدون نیاز به Hover نیز قابل فهم هستند.
    

## **9. اشتباهات رایج (Common Mistakes)**

### **9.1. فراموش کردن انتخابگر** `th`

اگر فقط از انتخابگر زیر استفاده کنید:

```
td:nth-child(even) {
    background-color: lightblue;
}
```

فقط سلول‌های `td` رنگ‌آمیزی می‌شوند و سلول‌های عنوان `th` تحت تأثیر قرار نمی‌گیرند.

برای رنگ‌آمیزی هر دو نوع سلول:

```
td:nth-child(even),
th:nth-child(even) {
    background-color: lightblue;
}
```

### **9.2. اشتباه گرفتن** `even` **و** `odd`

```
tr:nth-child(even) {
    background-color: lightblue;
}
```

این کد ردیف‌های زوج را انتخاب می‌کند، نه فرد.

برای انتخاب ردیف‌های فرد:

```
tr:nth-child(odd) {
    background-color: lightblue;
}
```

### **9.3. استفاده از Hover به‌عنوان تنها راه نمایش اطلاعات**

نباید اطلاعات مهم فقط هنگام Hover نمایش داده شوند؛ زیرا کاربران صفحه لمسی ممکن است نتوانند به‌راحتی از این قابلیت استفاده کنند.

Hover بهتر است برای برجسته کردن اطلاعات موجود استفاده شود، نه نمایش اطلاعات ضروری.

### **9.4. فراموش کردن** `border-collapse`

اگر می‌خواهید خطوط جدول به‌صورت یکپارچه نمایش داده شوند، معمولاً بهتر است از این کد استفاده کنید:

```
table {
    border-collapse: collapse;
}
```

### **9.5. استفاده بیش از حد از رنگ‌ها**

استفاده از رنگ‌های زیاد و متضاد می‌تواند خوانایی جدول را کاهش دهد.

بهتر است:

- برای عنوان جدول یک رنگ مشخص داشته باشید.
    
- برای ردیف‌های متناوب از رنگ‌های ملایم استفاده کنید.
    
- برای Hover از رنگی استفاده کنید که به‌راحتی قابل تشخیص باشد.
    
- کنتراست متن و پس‌زمینه را حفظ کنید.
    

## **10. نکات کلیدی (Key Notes)**

- برای طراحی جدول‌ها از CSS استفاده می‌کنیم.
    
- `tr:nth-child(even)` ردیف‌های زوج را انتخاب می‌کند.
    
- `tr:nth-child(odd)` ردیف‌های فرد را انتخاب می‌کند.
    
- برای رنگ‌آمیزی عمودی ستون‌ها از `td:nth-child(even)` و `th:nth-child(even)` استفاده می‌کنیم.
    
- با ترکیب انتخابگرهای ردیف و ستون می‌توانیم Zebra Striping افقی و عمودی ایجاد کنیم.
    
- تابع `rgba()` امکان تعریف رنگ با شفافیت را فراهم می‌کند.
    
- ویژگی `border-bottom` برای ایجاد خطوط افقی بین ردیف‌ها کاربرد دارد.
    
- شبه‌کلاس `:hover` برای تغییر ظاهر عنصر هنگام قرار گرفتن نشانگر ماوس روی آن استفاده می‌شود.
    
- استفاده از `<thead>` و `<tbody>` باعث می‌شود طراحی بخش‌های مختلف جدول آسان‌تر شود.
    
- برای طراحی حرفه‌ای جدول‌ها می‌توانیم از `transition`، کلاس‌های CSS و انتخابگرهای پیشرفته استفاده کنیم.
    
- اطلاعات مهم نباید فقط از طریق رنگ یا Hover منتقل شوند.
    

## **11. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Table Styling|طراحی ظاهری جدول|
|Zebra Striping|رنگ‌آمیزی متناوب ردیف‌ها یا ستون‌ها|
|Horizontal Striping|رنگ‌آمیزی افقی ردیف‌ها|
|Vertical Striping|رنگ‌آمیزی عمودی ستون‌ها|
|Horizontal Divider|خط جداکننده افقی|
|Hover|قرار گرفتن نشانگر ماوس روی عنصر|
|Pseudo-class|شبه‌کلاس در CSS|
|`:nth-child()`|انتخاب فرزند بر اساس موقعیت|
|`:nth-of-type()`|انتخاب عنصر بر اساس موقعیت در میان عناصر هم‌نوع|
|`:hover`|انتخاب عنصر هنگام Hover|
|`:last-child`|انتخاب آخرین فرزند|
|`:not()`|انتخاب عناصری که با انتخابگر مشخص‌شده مطابقت ندارند|
|`background-color`|رنگ پس‌زمینه|
|`border-bottom`|حاشیه پایین عنصر|
|`rgba()`|تابع تعریف رنگ با کانال شفافیت|
|Alpha|میزان شفافیت رنگ|
|Transition|انتقال تدریجی تغییرات ظاهری|
|Accessibility|دسترس‌پذیری برای کاربران با نیازهای متفاوت|
|Contrast|میزان تفاوت روشنایی یا رنگ بین دو عنصر|
|Table Header|عنوان ستون یا ردیف جدول|
|Table Body|بخش اصلی اطلاعات جدول|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1**

جدولی با 4 ستون و 5 ردیف اطلاعات ایجاد کنید. ردیف‌های زوج را با رنگ پس‌زمینه `#D6EEEE` مشخص کنید.

### **تمرین 2**

در یک جدول، ستون‌های زوج را با رنگ پس‌زمینه `#eeeeee` نمایش دهید. این رنگ‌آمیزی باید هم روی `th` و هم روی `td` اعمال شود.

### **تمرین 3**

جدولی ایجاد کنید که ردیف‌های فرد آن رنگ پس‌زمینه `#f2f2f2` داشته باشند.

### **تمرین 4**

برای تمام ردیف‌های یک جدول به‌جز آخرین ردیف، خط جداکننده‌ای با ضخامت `1px` و رنگ `#ddd` ایجاد کنید.

### **تمرین 5**

برای جدول یک افکت Hover ایجاد کنید تا رنگ پس‌زمینه ردیف‌ها هنگام قرار گرفتن نشانگر ماوس روی آن‌ها تغییر کند.

### **تمرین 6**

جدولی طراحی کنید که:

- عنوان جدول پس‌زمینه مشکی داشته باشد.
    
- متن عنوان سفید باشد.
    
- ردیف‌های زوج رنگ خاکستری روشن داشته باشند.
    
- بین ردیف‌ها خطوط جداکننده وجود داشته باشد.
    

### **تمرین 7**

با استفاده از `rgba()` رنگی با مقدار شفافیت `0.5` ایجاد کنید و آن را برای پس‌زمینه ردیف‌های زوج به‌کار ببرید.

### **تمرین 8**

یک جدول با ساختار `<thead>` و `<tbody>` ایجاد کنید. سپس فقط ردیف‌های زوج بخش `<tbody>` را رنگ‌آمیزی کنید.

### **تمرین 9**

یک جدول وضعیت سفارش‌ها بسازید که وضعیت‌های زیر را داشته باشد:

- Completed
    
- Pending
    
- Failed
    

برای هر وضعیت یک کلاس CSS جداگانه تعریف کنید و رنگ متفاوتی به آن اختصاص دهید.

### **تمرین 10**

یک جدول کامل طراحی کنید که ویژگی‌های زیر را داشته باشد:

- عنوان با پس‌زمینه تیره.
    
- ردیف‌های یکی‌درمیان با رنگ متفاوت.
    
- خطوط افقی بین ردیف‌ها.
    
- افکت Hover.
    
- تغییر رنگ نرم با `transition`.
    
- استفاده از `<thead>` و `<tbody>`.
    

## **13. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
        <th>Job</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>USA</td>
        <td>Developer</td>
    </tr>

    <tr>
        <td>Lois</td>
        <td>19</td>
        <td>USA</td>
        <td>Designer</td>
    </tr>

    <tr>
        <td>Joe</td>
        <td>28</td>
        <td>Canada</td>
        <td>Manager</td>
    </tr>

    <tr>
        <td>Cleveland</td>
        <td>21</td>
        <td>USA</td>
        <td>Teacher</td>
    </tr>

    <tr>
        <td>Brian</td>
        <td>30</td>
        <td>UK</td>
        <td>Writer</td>
    </tr>
</table>
```

```
tr:nth-child(even) {
    background-color: #D6EEEE;
}
```

### **پاسخ تمرین 2**

```
td:nth-child(even),
th:nth-child(even) {
    background-color: #eeeeee;
}
```

### **پاسخ تمرین 3**

```
tr:nth-child(odd) {
    background-color: #f2f2f2;
}
```

### **پاسخ تمرین 4**

```
tr:not(:last-child) {
    border-bottom: 1px solid #ddd;
}
```

### **پاسخ تمرین 5**

```
tr:hover {
    background-color: #D6EEEE;
}
```

### **پاسخ تمرین 6**

```
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Peter</td>
            <td>23</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>19</td>
        </tr>

        <tr>
            <td>Joe</td>
            <td>28</td>
        </tr>
    </tbody>
</table>
```

```
table {
    width: 100%;
    border-collapse: collapse;
}

th {
    background-color: black;
    color: white;
}

th,
td {
    padding: 12px;
    text-align: left;
}

tbody tr:nth-child(even) {
    background-color: #f2f2f2;
}

tbody tr {
    border-bottom: 1px solid #ddd;
}
```

### **پاسخ تمرین 7**

```
tbody tr:nth-child(even) {
    background-color: rgba(150, 212, 212, 0.5);
}
```

### **پاسخ تمرین 8**

```
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Peter</td>
            <td>23</td>
        </tr>

        <tr>
            <td>Lois</td>
            <td>19</td>
        </tr>

        <tr>
            <td>Joe</td>
            <td>28</td>
        </tr>

        <tr>
            <td>Brian</td>
            <td>30</td>
        </tr>
    </tbody>
</table>
```

```
tbody tr:nth-child(even) {
    background-color: #f2f2f2;
}
```

### **پاسخ تمرین 9**

```
<table>
    <tr>
        <th>Order</th>
        <th>Status</th>
    </tr>

    <tr>
        <td>Order 1</td>
        <td class="success">Completed</td>
    </tr>

    <tr>
        <td>Order 2</td>
        <td class="warning">Pending</td>
    </tr>

    <tr>
        <td>Order 3</td>
        <td class="danger">Failed</td>
    </tr>
</table>
```

```
.success {
    background-color: #d4edda;
    color: #155724;
}

.warning {
    background-color: #fff3cd;
    color: #856404;
}

.danger {
    background-color: #f8d7da;
    color: #721c24;
}
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Complete Styled Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 14px;
            text-align: left;
        }

        thead {
            background-color: #333;
            color: white;
        }

        tbody tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        tbody tr {
            border-bottom: 1px solid #ddd;
            transition: background-color 0.3s ease;
        }

        tbody tr:hover {
            background-color: #D6EEEE;
        }
    </style>
</head>
<body>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Age</th>
                <th>Country</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>Peter</td>
                <td>23</td>
                <td>USA</td>
            </tr>

            <tr>
                <td>Lois</td>
                <td>19</td>
                <td>USA</td>
            </tr>

            <tr>
                <td>Joe</td>
                <td>28</td>
                <td>Canada</td>
            </tr>

            <tr>
                <td>Brian</td>
                <td>30</td>
                <td>UK</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

## **14. پروژه کوچک (Mini Project)**

### **طراحی جدول اطلاعات دانشجویان**

یک صفحه HTML طراحی کنید که شامل جدولی برای نمایش اطلاعات دانشجویان باشد.

**الزامات پروژه:**

1. جدول باید حداقل 6 دانشجو داشته باشد.
    
2. ستون‌های جدول شامل موارد زیر باشند:
    
    - Student ID
        
    - Full Name
        
    - Age
        
    - Major
        
    - GPA
        
    - Status
        
    
3. برای ساختار جدول از `<thead>` و `<tbody>` استفاده کنید.
    
4. عنوان جدول باید پس‌زمینه تیره و متن روشن داشته باشد.
    
5. ردیف‌های زوج باید رنگ پس‌زمینه متفاوتی داشته باشند.
    
6. بین ردیف‌ها خطوط افقی ایجاد کنید.
    
7. هنگام Hover روی هر ردیف، رنگ پس‌زمینه آن تغییر کند.
    
8. برای تغییر رنگ Hover از `transition` استفاده کنید.
    
9. برای وضعیت دانشجویان از کلاس‌های CSS جداگانه استفاده کنید.
    
10. طراحی باید خوانا و مناسب نمایش اطلاعات باشد.
    

## **15. سؤالات مرور و مصاحبه (Interview & Review Questions)**

### **سؤالات مفهومی**

1. منظور از Table Styling چیست؟
    
2. چرا از CSS برای طراحی جدول‌های HTML استفاده می‌کنیم؟
    
3. Zebra Striping چیست و چه کاربردی دارد؟
    
4. تفاوت Horizontal Zebra Striping و Vertical Zebra Striping چیست؟
    
5. شبه‌کلاس `:nth-child()` چه کاری انجام می‌دهد؟
    
6. تفاوت `even` و `odd` در `:nth-child()` چیست؟
    
7. چگونه می‌توان فقط ردیف‌های زوج یک جدول را رنگ‌آمیزی کرد؟
    
8. برای رنگ‌آمیزی ستون‌های زوج چه انتخابگرهایی استفاده می‌شوند؟
    
9. چرا هنگام رنگ‌آمیزی ستون‌ها باید هم `th` و هم `td` را انتخاب کنیم؟
    
10. تابع `rgba()` چه کاربردی دارد؟
    
11. پارامتر Alpha در `rgba()` چه چیزی را مشخص می‌کند؟
    
12. Horizontal Divider چیست؟
    
13. ویژگی `border-bottom` چه کاربردی دارد؟
    
14. شبه‌کلاس `:hover` چگونه کار می‌کند؟
    
15. چگونه می‌توان افکت Hover را فقط روی ردیف‌های اطلاعات اعمال کرد؟
    
16. تفاوت `:nth-child()` و `:nth-of-type()` چیست؟
    
17. چرا استفاده از `<thead>` و `<tbody>` در طراحی جدول مفید است؟
    
18. ویژگی `transition` چه کاربردی دارد؟
    
19. چرا نباید اطلاعات مهم را فقط با رنگ مشخص کنیم؟
    
20. چه عواملی باعث افزایش خوانایی یک جدول می‌شوند؟
    

### **سؤالات کدنویسی**

21. کدی بنویسید که ردیف‌های فرد جدول را با رنگ خاکستری نمایش دهد.
    
22. چگونه می‌توان ستون‌های زوج را با رنگ آبی مشخص کرد؟
    
23. کدی بنویسید که برای تمام ردیف‌ها به‌جز آخرین ردیف خط پایین ایجاد کند.
    
24. چگونه می‌توان ردیف‌های زوج جدول را هنگام Hover با رنگ متفاوت نمایش داد؟
    
25. یک جدول طراحی کنید که دارای Zebra Striping، Horizontal Dividers و Hover Effect باشد.
    

## **16. خلاصه فصل (Summary)**

در این فصل با روش‌های مختلف طراحی ظاهری جدول‌های HTML با استفاده از CSS آشنا شدیم.

مهم‌ترین مفاهیم این فصل:

|مفهوم|کاربرد|
|---|---|
|`tr:nth-child(even)`|رنگ‌آمیزی ردیف‌های زوج|
|`tr:nth-child(odd)`|رنگ‌آمیزی ردیف‌های فرد|
|`td:nth-child(even)`|رنگ‌آمیزی سلول‌های زوج اطلاعات|
|`th:nth-child(even)`|رنگ‌آمیزی سلول‌های زوج عنوان|
|`rgba()`|تعریف رنگ با شفافیت|
|`border-bottom`|ایجاد خط افقی زیر عنصر|
|`:hover`|تغییر ظاهر عنصر هنگام Hover|
|`:not()`|انتخاب عناصر به‌جز موارد مشخص|
|`:last-child`|انتخاب آخرین فرزند|
|`transition`|ایجاد تغییرات ظاهری تدریجی|

با یادگیری این مفاهیم می‌توانیم جدول‌هایی خواناتر، زیباتر و کاربردی‌تر طراحی کنیم.

---