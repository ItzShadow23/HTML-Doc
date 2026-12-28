# **فصل 30 - HTML Table Padding and Spacing (فاصله‌گذاری و حاشیه داخلی سلول‌های جدول)**

## **1. مقدمه**

در جدول‌های HTML، علاوه بر تعیین اندازه ستون‌ها و ردیف‌ها و مشخص کردن سرستون‌ها، باید به فاصله‌گذاری بین محتوا و مرز سلول‌ها نیز توجه کنیم.

برای کنترل فاصله‌ها در جدول، دو مفهوم اصلی وجود دارد:

1. **Cell Padding (فاصله داخلی سلول):** فاصله بین محتوای سلول و لبه‌های آن.
    
2. **Cell Spacing (فاصله بین سلول‌ها):** فاصله بین سلول‌های مختلف جدول.
    

برای مدیریت این فاصله‌ها از ویژگی‌های CSS استفاده می‌کنیم.

|ویژگی|کاربرد|
|---|---|
|`padding`|ایجاد فاصله داخلی سلول|
|`padding-top`|فاصله داخلی از بالا|
|`padding-bottom`|فاصله داخلی از پایین|
|`padding-left`|فاصله داخلی از چپ|
|`padding-right`|فاصله داخلی از راست|
|`border-spacing`|تعیین فاصله بین سلول‌ها|

در این فصل یاد می‌گیریم چگونه فاصله داخلی و خارجی سلول‌ها را تنظیم کنیم و ظاهر جدول را خواناتر و منظم‌تر کنیم.

## **2. فاصله داخلی سلول (Cell Padding)**

### **2.1. Cell Padding چیست؟**

`Padding` فاصله‌ای است که بین محتوای یک عنصر و مرز داخلی آن ایجاد می‌شود.

در جدول‌های HTML، Padding مشخص می‌کند محتوای داخل سلول چقدر از لبه‌های سلول فاصله داشته باشد.

به‌صورت پیش‌فرض، Padding سلول‌های جدول در CSS برابر با `0` است.

### **2.2. استفاده از** `padding`

برای ایجاد فاصله داخلی در سلول‌های جدول، از ویژگی CSS به نام `padding` استفاده می‌کنیم.

**Syntax:**

```
th, td {
  padding: 15px;
}
```

در این مثال، تمام سلول‌های `<th>` و `<td>` دارای `15px` فاصله داخلی از چهار طرف خواهند بود.

### **2.3. Example**

```
<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      width: 100%;
      border-collapse: collapse;
    }

    th, td {
      border: 1px solid black;
      padding: 15px;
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
      <td>Sara</td>
      <td>23</td>
      <td>Shiraz</td>
    </tr>
  </table>

</body>
</html>
```

در این مثال:

- `padding: 15px` برای تمام سلول‌ها اعمال شده است.
    
- محتوای سلول‌ها از هر چهار طرف فاصله دارد.
    
- `border` مرز سلول‌ها را مشخص می‌کند.
    
- `border-collapse: collapse` باعث می‌شود مرز سلول‌های مجاور با یکدیگر ادغام شوند.
    

نکته: Padding اندازه فضای داخلی سلول را افزایش می‌دهد و می‌تواند بر اندازه نهایی جدول تأثیر بگذارد.

## **3. تنظیم Padding در جهت‌های مختلف**

گاهی لازم است فاصله داخلی سلول از هر طرف مقدار متفاوتی داشته باشد.

برای این کار می‌توان از ویژگی‌های مستقل Padding استفاده کرد.

### **3.1. ویژگی‌های Padding**

|ویژگی|کاربرد|
|---|---|
|`padding-top`|فاصله از بالا|
|`padding-bottom`|فاصله از پایین|
|`padding-left`|فاصله از چپ|
|`padding-right`|فاصله از راست|

### **3.2. Syntax**

```
th, td {
  padding-top: 10px;
  padding-bottom: 20px;
  padding-left: 30px;
  padding-right: 40px;
}
```

در این مثال:

- فاصله بالای محتوا `10px` است.
    
- فاصله پایین محتوا `20px` است.
    
- فاصله سمت چپ `30px` است.
    
- فاصله سمت راست `40px` است.
    

### **3.3. Example**

```
<style>
  table {
    border-collapse: collapse;
  }

  th, td {
    border: 1px solid black;
    padding-top: 10px;
    padding-bottom: 20px;
    padding-left: 30px;
    padding-right: 40px;
  }
</style>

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
```

در این مثال، فاصله داخلی سلول‌ها در چهار جهت یکسان نیست.

### **3.4. استفاده از Shorthand برای Padding**

به‌جای نوشتن چهار ویژگی جداگانه، می‌توان از ویژگی کوتاه‌نویسی (Shorthand Property) یعنی `padding` استفاده کرد.

```
th, td {
  padding: 10px 40px 20px 30px;
}
```

ترتیب مقادیر در حالت 4 مقداری به این صورت است:

**Top → Right → Bottom → Left**

یعنی:

```
padding: top right bottom left;
```

مثال:

```
td {
  padding: 10px 20px 30px 40px;
}
```

|جهت|مقدار|
|---|---|
|بالا|10px|
|راست|20px|
|پایین|30px|
|چپ|40px|

### **3.5. حالت‌های مختلف Shorthand**

ویژگی `padding` می‌تواند 1، 2، 3 یا 4 مقدار دریافت کند.

**حالت 1 مقدار:**

```
td {
  padding: 15px;
}
```

هر چهار طرف `15px` فاصله دارند.

**حالت 2 مقدار:**

```
td {
  padding: 10px 20px;
}
```

- مقدار اول: بالا و پایین
    
- مقدار دوم: چپ و راست
    

**حالت 3 مقدار:**

```
td {
  padding: 10px 20px 30px;
}
```

- مقدار اول: بالا
    
- مقدار دوم: چپ و راست
    
- مقدار سوم: پایین
    

**حالت 4 مقدار:**

```
td {
  padding: 10px 20px 30px 40px;
}
```

- مقدار اول: بالا
    
- مقدار دوم: راست
    
- مقدار سوم: پایین
    
- مقدار چهارم: چپ
    

## **4. فاصله بین سلول‌ها (Cell Spacing)**

### **4.1. Cell Spacing چیست؟**

`Cell Spacing` فاصله‌ای است که بین سلول‌های مجاور یک جدول ایجاد می‌شود.

این مفهوم با Padding تفاوت دارد:

- Padding فاصله بین محتوای سلول و مرز داخلی آن است.
    
- Spacing فاصله بین سلول‌های مختلف است.
    

در CSS، برای کنترل فاصله بین سلول‌های جدول از ویژگی `border-spacing` استفاده می‌کنیم.

### **4.2. ویژگی** `border-spacing`

ویژگی `border-spacing` فاصله افقی و عمودی بین مرز سلول‌های مجاور را مشخص می‌کند.

**Syntax:**

```
table {
  border-spacing: 30px;
}
```

در این مثال، فاصله بین سلول‌ها در هر دو جهت افقی و عمودی `30px` خواهد بود.

به‌صورت پیش‌فرض، فاصله بین سلول‌ها در جدول‌های HTML با مدل جداگانه مرزها (Separate Borders) معمولاً `2px` است.

### **4.3. Example**

```
<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      border-spacing: 20px;
    }

    th, td {
      border: 1px solid black;
      padding: 10px;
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
      <td>Sara</td>
      <td>23</td>
      <td>Shiraz</td>
    </tr>
  </table>

</body>
</html>
```

در این مثال:

- `border-spacing: 20px` فاصله بین سلول‌ها را تعیین می‌کند.
    
- `padding: 10px` فاصله داخلی سلول‌ها را مشخص می‌کند.
    
- `border` مرز هر سلول را نمایش می‌دهد.
    

نکته: ویژگی `border-spacing` روی عنصر `<table>` اعمال می‌شود، نه مستقیماً روی `<td>` یا `<th>`.

## **5. تنظیم فاصله افقی و عمودی سلول‌ها**

ویژگی `border-spacing` می‌تواند یک یا دو مقدار دریافت کند.

### **5.1. استفاده از یک مقدار**

```
table {
  border-spacing: 20px;
}
```

در این حالت:

- فاصله افقی بین سلول‌ها `20px` است.
    
- فاصله عمودی بین سلول‌ها نیز `20px` است.
    

### **5.2. استفاده از دو مقدار**

```
table {
  border-spacing: 10px 20px;
}
```

ترتیب مقادیر:

```
border-spacing: horizontal vertical;
```

- مقدار اول: فاصله افقی بین سلول‌ها
    
- مقدار دوم: فاصله عمودی بین سلول‌ها
    

مثلاً:

```
table {
  border-spacing: 15px 25px;
}
```

در این مثال:

- فاصله افقی `15px` است.
    
- فاصله عمودی `25px` است.
    

### **5.3. مثال کامل**

```
<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      border-spacing: 15px 25px;
    }

    th, td {
      border: 1px solid black;
      padding: 10px;
    }
  </style>
</head>
<body>

  <table>
    <tr>
      <th>Product</th>
      <th>Price</th>
      <th>Quantity</th>
    </tr>
    <tr>
      <td>Laptop</td>
      <td>1000</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Mouse</td>
      <td>20</td>
      <td>5</td>
    </tr>
  </table>

</body>
</html>
```

## **6. تفاوت** `padding` **و** `border-spacing`

این دو ویژگی هر دو برای مدیریت فاصله در جدول استفاده می‌شوند، اما محل تأثیر آن‌ها متفاوت است.

[CIS385](https://images.openai.com/static-rsc-4/NTvtGs5uO3-eJ2saUVSqN62w6X-x7fI-E1XsbFoI_mbiuGkAq_K71amGh3pA--bQwOJI1haNApRp1truDJ5y8H1ygobdu3QZMHxCOZcE3nOsKxR5V7t5l4P9sq4h1lNJOtcuYuP3KITXeTEnpRFhyc_Kp8cAupk7gPSMvbVBJWk?purpose=inline)

[prof-naranjo.com](https://prof-naranjo.com/385/02html/tables.php?utm_source=chatgpt.com)

### **مقایسه**

|ویژگی|`padding`|`border-spacing`|
|---|---|---|
|کاربرد|فاصله داخلی سلول|فاصله بین سلول‌ها|
|محل اعمال|روی `<td>` و `<th>`|روی `<table>`|
|تأثیر بر محتوا|محتوا را از مرز سلول دور می‌کند|فاصله بین سلول‌ها را افزایش می‌دهد|
|تعداد مقادیر|1 تا 4 مقدار|1 یا 2 مقدار|
|مقدار پیش‌فرض|`0`|معمولاً `2px` در حالت Separate|

### **مثال مقایسه‌ای**

```
<style>
  .padding-table {
    border-spacing: 0;
  }

  .padding-table th,
  .padding-table td {
    padding: 20px;
    border: 1px solid black;
  }

  .spacing-table {
    border-spacing: 20px;
  }

  .spacing-table th,
  .spacing-table td {
    padding: 0;
    border: 1px solid black;
  }
</style>

<h2>Padding Example</h2>

<table class="padding-table">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>

<h2>Spacing Example</h2>

<table class="spacing-table">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>
```

در جدول اول، فاصله داخل سلول‌ها افزایش پیدا می‌کند.

در جدول دوم، فاصله بین سلول‌ها افزایش پیدا می‌کند.

## **7. ارتباط** `border-spacing` **با** `border-collapse`

یکی از نکات مهم در تنظیم فاصله سلول‌ها، آشنایی با ویژگی `border-collapse` است.

این ویژگی مشخص می‌کند مرز سلول‌های مجاور چگونه نمایش داده شوند.

دو مقدار اصلی آن عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`separate`|مرز سلول‌ها جدا از یکدیگر نمایش داده می‌شوند.|
|`collapse`|مرز سلول‌های مجاور با یکدیگر ادغام می‌شوند.|

### **7.1. حالت** `separate`

```
table {
  border-collapse: separate;
  border-spacing: 10px;
}
```

در این حالت:

- سلول‌ها مرزهای مستقل دارند.
    
- می‌توان بین سلول‌ها فاصله ایجاد کرد.
    
- ویژگی `border-spacing` قابل استفاده است.
    

`separate` مقدار پیش‌فرض `border-collapse` است.

### **7.2. حالت** `collapse`

```
table {
  border-collapse: collapse;
  border-spacing: 10px;
}
```

در حالت `collapse`، مرزهای مجاور سلول‌ها ادغام می‌شوند و `border-spacing` اثری ندارد.

بنابراین اگر بخواهیم بین سلول‌ها فاصله ایجاد کنیم، باید از حالت `separate` استفاده کنیم.

### **7.3. مقایسه عملی**

```
<style>
  table {
    margin-bottom: 30px;
  }

  td {
    border: 2px solid black;
    padding: 10px;
  }

  .separate {
    border-collapse: separate;
    border-spacing: 10px;
  }

  .collapse {
    border-collapse: collapse;
    border-spacing: 10px;
  }
</style>

<h2>Separate Borders</h2>

<table class="separate">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
  <tr>
    <td>JavaScript</td>
    <td>Python</td>
  </tr>
</table>

<h2>Collapsed Borders</h2>

<table class="collapse">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
  <tr>
    <td>JavaScript</td>
    <td>Python</td>
  </tr>
</table>
```

نتیجه:

- در جدول اول، مرزها جدا هستند و فاصله بین سلول‌ها دیده می‌شود.
    
- در جدول دوم، مرزها ادغام شده‌اند و فاصله بین سلول‌ها وجود ندارد.
    

**نکته مهم:** اگر `border-collapse: collapse` را برای جدول انتخاب کرده‌اید، برای ایجاد فضای داخلی سلول‌ها همچنان می‌توانید از `padding` استفاده کنید.

## **8. استفاده از Padding و Spacing در کنار یکدیگر**

در بسیاری از جدول‌ها، برای ایجاد ظاهر مناسب از هر دو ویژگی استفاده می‌کنیم.

مثال:

```
<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      width: 100%;
      border-collapse: separate;
      border-spacing: 10px;
    }

    th, td {
      border: 1px solid #333;
      padding: 15px;
    }

    th {
      background-color: #ddd;
    }
  </style>
</head>
<body>

  <table>
    <tr>
      <th>Name</th>
      <th>Position</th>
      <th>Salary</th>
    </tr>
    <tr>
      <td>Ali</td>
      <td>Developer</td>
      <td>5000</td>
    </tr>
    <tr>
      <td>Sara</td>
      <td>Designer</td>
      <td>4500</td>
    </tr>
  </table>

</body>
</html>
```

در این مثال:

- `border-spacing: 10px` فاصله بین سلول‌ها را تنظیم می‌کند.
    
- `padding: 15px` فاصله محتوا از مرز سلول را تنظیم می‌کند.
    
- `border-collapse: separate` اجازه می‌دهد فاصله بین سلول‌ها نمایش داده شود.
    

## **9. واحدهای اندازه‌گیری در Padding و Spacing**

برای تعیین فاصله داخلی و بین سلول‌ها می‌توان از واحدهای مختلف CSS استفاده کرد.

|واحد|توضیح|مثال|
|---|---|---|
|`px`|پیکسل|`padding: 10px;`|
|`em`|نسبت به اندازه فونت عنصر|`padding: 1em;`|
|`rem`|نسبت به اندازه فونت ریشه سند|`padding: 1rem;`|
|`%`|درصد|`padding: 5%;`|

مثال:

```
th, td {
  padding: 1rem;
}

table {
  border-spacing: 0.5rem;
}
```

در این مثال:

- فاصله داخلی سلول‌ها `1rem` است.
    
- فاصله بین سلول‌ها `0.5rem` است.
    

نکته: مقدارهای Padding و Border Spacing معمولاً با واحدهای طولی مانند `px`، `em` و `rem` تعیین می‌شوند. استفاده از واحدهای نسبی می‌تواند به سازگاری بهتر طراحی با اندازه فونت کمک کند.

## **10. ویژگی‌های تکمیلی Padding**

علاوه بر ویژگی‌های معمول Padding، در CSS ویژگی‌های منطقی (Logical Properties) نیز وجود دارند.

این ویژگی‌ها به‌جای وابستگی به جهت فیزیکی صفحه، با جهت نوشتار و جریان محتوا هماهنگ می‌شوند.

|ویژگی|کاربرد|
|---|---|
|`padding-block-start`|فاصله ابتدای محور عمودی نوشتار|
|`padding-block-end`|فاصله انتهای محور عمودی نوشتار|
|`padding-inline-start`|فاصله ابتدای محور افقی نوشتار|
|`padding-inline-end`|فاصله انتهای محور افقی نوشتار|
|`padding-inline`|تنظیم فاصله دو طرف محور افقی نوشتار|
|`padding-block`|تنظیم فاصله دو طرف محور عمودی نوشتار|

مثال:

```
th, td {
  padding-block: 10px;
  padding-inline: 20px;
}
```

این روش برای طراحی‌هایی که از زبان‌های مختلف مانند فارسی و انگلیسی پشتیبانی می‌کنند، کاربردی است.

## **11. مثال عملی: طراحی جدول محصولات**

در این مثال یک جدول محصولات طراحی می‌کنیم که از مفاهیم این فصل استفاده می‌کند.

**ویژگی‌های مثال:**

- استفاده از `padding` برای فاصله داخلی سلول‌ها
    
- استفاده از `border-spacing` برای فاصله بین سلول‌ها
    
- استفاده از `border-collapse: separate`
    
- استفاده از Padding متفاوت برای سرستون و داده‌ها
    
- استفاده از CSS برای استایل‌دهی
    

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Product Table</title>

  <style>
    body {
      font-family: Arial, sans-serif;
    }

    table {
      width: 100%;
      border-collapse: separate;
      border-spacing: 8px;
    }

    th {
      background-color: #333;
      color: white;
      padding: 15px 20px;
    }

    td {
      background-color: #eee;
      padding: 12px 20px;
    }

    th, td {
      text-align: left;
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
      <td>1000</td>
      <td>2</td>
    </tr>

    <tr>
      <td>Mouse</td>
      <td>20</td>
      <td>5</td>
    </tr>

    <tr>
      <td>Keyboard</td>
      <td>50</td>
      <td>3</td>
    </tr>
  </table>

</body>
</html>
```

## **12. نکات کلیدی (Key Notes)**

- `padding` فاصله بین محتوای سلول و مرز آن را مشخص می‌کند.
    
- مقدار پیش‌فرض Padding سلول‌ها در CSS برابر با `0` است.
    
- برای تنظیم Padding از چهار طرف می‌توان از `padding` استفاده کرد.
    
- برای تنظیم جداگانه هر طرف می‌توان از `padding-top`، `padding-bottom`، `padding-left` و `padding-right` استفاده کرد.
    
- `border-spacing` فاصله بین سلول‌های جدول را مشخص می‌کند.
    
- مقدار پیش‌فرض فاصله سلول‌ها در مدل Separate معمولاً `2px` است.
    
- `border-spacing` روی عنصر `<table>` اعمال می‌شود.
    
- `border-spacing` می‌تواند یک یا دو مقدار دریافت کند.
    
- در حالت دو مقداری، مقدار اول فاصله افقی و مقدار دوم فاصله عمودی است.
    
- `border-spacing` در حالت `border-collapse: collapse` اثری ندارد.
    
- برای نمایش فاصله بین سلول‌ها باید از `border-collapse: separate` استفاده کرد.
    
- `padding` حتی در حالت `border-collapse: collapse` نیز قابل استفاده است.
    
- می‌توان از Padding و Spacing به‌صورت هم‌زمان استفاده کرد.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Cell|سلول|
|Cell Padding|فاصله داخلی سلول|
|Cell Spacing|فاصله بین سلول‌ها|
|Padding|فاصله داخلی|
|Border|مرز یا حاشیه|
|Border Spacing|فاصله بین مرز سلول‌ها|
|Border Collapse|ادغام مرزها|
|Separate Borders|مرزهای جداگانه|
|Collapsed Borders|مرزهای ادغام‌شده|
|Shorthand Property|ویژگی کوتاه‌نویسی|
|Horizontal Spacing|فاصله افقی|
|Vertical Spacing|فاصله عمودی|
|Logical Properties|ویژگی‌های منطقی CSS|
|Content|محتوای عنصر|

## **14. اشتباهات رایج (Common Mistakes)**

### **14.1. اشتباه گرفتن Padding و Spacing**

روش نامناسب:

```
table {
  padding: 20px;
}
```

این کد فاصله داخلی خود جدول را تنظیم می‌کند، نه فاصله داخلی تک‌تک سلول‌ها.

روش مناسب برای فاصله داخلی سلول‌ها:

```
th, td {
  padding: 20px;
}
```

روش مناسب برای فاصله بین سلول‌ها:

```
table {
  border-spacing: 20px;
}
```

### **14.2. استفاده از** `border-spacing` **در حالت Collapse**

روش نامناسب:

```
table {
  border-collapse: collapse;
  border-spacing: 20px;
}
```

در این حالت، `border-spacing` تأثیری ندارد.

روش صحیح:

```
table {
  border-collapse: separate;
  border-spacing: 20px;
}
```

### **14.3. قرار دادن** `border-spacing` **روی سلول‌ها**

روش نامناسب:

```
td {
  border-spacing: 10px;
}
```

روش صحیح:

```
table {
  border-spacing: 10px;
}
```

زیرا `border-spacing` ویژگی مربوط به جدول است.

### **14.4. اشتباه در ترتیب مقادیر Padding**

روش نامناسب:

```
td {
  padding: 10px 20px 30px 40px;
}
```

اگر تصور کنیم ترتیب مقادیر از چپ شروع می‌شود، نتیجه اشتباه خواهد بود.

ترتیب صحیح:

```
padding: top right bottom left;
```

### **14.5. استفاده بیش از حد از Padding**

اگر مقدار Padding بیش از حد زیاد باشد:

- اندازه سلول‌ها افزایش پیدا می‌کند.
    
- جدول فضای بیشتری اشغال می‌کند.
    
- خوانایی جدول ممکن است کاهش پیدا کند.
    
- در صفحه‌های کوچک، احتمال اسکرول افقی افزایش می‌یابد.
    

بهتر است مقدار Padding متناسب با نوع محتوا و اندازه صفحه انتخاب شود.

## **15. تمرین‌ها (Exercises)**

### **تمرین 1: Padding ساده**

جدولی با 3 ستون ایجاد کنید و برای تمام سلول‌های آن `padding: 15px` قرار دهید.

### **تمرین 2: Padding چهارجهته**

جدولی ایجاد کنید که Padding سلول‌های آن به شکل زیر باشد:

- بالا: `10px`
    
- راست: `20px`
    
- پایین: `30px`
    
- چپ: `40px`
    

### **تمرین 3: Padding با دو مقدار**

برای سلول‌های جدول از دستور زیر استفاده کنید:

```
padding: 10px 20px;
```

مشخص کنید فاصله افقی و عمودی هرکدام چقدر خواهد بود.

### **تمرین 4: Border Spacing**

جدولی با 3 ستون و 3 ردیف بسازید و فاصله بین سلول‌های آن را `15px` قرار دهید.

### **تمرین 5: فاصله افقی و عمودی متفاوت**

جدولی ایجاد کنید که فاصله افقی سلول‌ها `10px` و فاصله عمودی آن‌ها `25px` باشد.

### **تمرین 6: مقایسه Padding و Spacing**

دو جدول مشابه بسازید:

- در جدول اول فقط از `padding: 20px` استفاده کنید.
    
- در جدول دوم فقط از `border-spacing: 20px` استفاده کنید.
    

تفاوت ظاهری آن‌ها را بررسی کنید.

### **تمرین 7: Border Collapse**

دو جدول بسازید:

- جدول اول با `border-collapse: separate`
    
- جدول دوم با `border-collapse: collapse`
    

برای هر دو جدول `border-spacing: 10px` قرار دهید و نتیجه را مقایسه کنید.

### **تمرین 8: استفاده از Shorthand**

برای یک سلول، مقدارهای زیر را با یک دستور `padding` تنظیم کنید:

- بالا: `5px`
    
- راست: `10px`
    
- پایین: `15px`
    
- چپ: `20px`
    

### **تمرین 9: جدول محصولات**

یک جدول محصولات بسازید که شرایط زیر را داشته باشد:

- دارای 4 ستون باشد.
    
- تمام سلول‌ها دارای Border باشند.
    
- فاصله داخلی سلول‌ها `12px` باشد.
    
- فاصله بین سلول‌ها `8px` باشد.
    
- سرستون‌ها رنگ پس‌زمینه متفاوتی داشته باشند.
    

### **تمرین 10: پروژه ترکیبی**

یک جدول اطلاعات کارمندان طراحی کنید که شرایط زیر را داشته باشد:

- دارای عنوان کلی جدول باشد.
    
- حداقل 4 ستون داشته باشد.
    
- از `<thead>` و `<tbody>` استفاده کند.
    
- فاصله داخلی سلول‌ها در جهت عمودی و افقی متفاوت باشد.
    
- فاصله افقی و عمودی بین سلول‌ها متفاوت باشد.
    
- از `border-collapse: separate` استفاده کند.
    
- برای سرستون‌ها و داده‌ها استایل‌های متفاوت تعریف کند.
    

## **16. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<style>
  table {
    border-collapse: collapse;
  }

  th, td {
    border: 1px solid black;
    padding: 15px;
  }
</style>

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

### **پاسخ تمرین 2**

```
th, td {
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 30px;
  padding-left: 40px;
}
```

### **پاسخ تمرین 3**

```
th, td {
  padding: 10px 20px;
}
```

توضیح:

- فاصله بالا و پایین: `10px`
    
- فاصله چپ و راست: `20px`
    

### **پاسخ تمرین 4**

```
<style>
  table {
    border-spacing: 15px;
  }

  th, td {
    border: 1px solid black;
    padding: 10px;
  }
</style>

<table>
  <tr>
    <td>A</td>
    <td>B</td>
    <td>C</td>
  </tr>
  <tr>
    <td>D</td>
    <td>E</td>
    <td>F</td>
  </tr>
  <tr>
    <td>G</td>
    <td>H</td>
    <td>I</td>
  </tr>
</table>
```

### **پاسخ تمرین 5**

```
table {
  border-spacing: 10px 25px;
}
```

- فاصله افقی: `10px`
    
- فاصله عمودی: `25px`
    

### **پاسخ تمرین 6**

```
<style>
  .padding-table {
    border-collapse: separate;
    border-spacing: 0;
  }

  .padding-table td {
    padding: 20px;
    border: 1px solid black;
  }

  .spacing-table {
    border-collapse: separate;
    border-spacing: 20px;
  }

  .spacing-table td {
    padding: 0;
    border: 1px solid black;
  }
</style>

<h2>Padding</h2>

<table class="padding-table">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>

<h2>Spacing</h2>

<table class="spacing-table">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>
```

### **پاسخ تمرین 7**

```
<style>
  .separate {
    border-collapse: separate;
    border-spacing: 10px;
  }

  .collapse {
    border-collapse: collapse;
    border-spacing: 10px;
  }

  td {
    border: 1px solid black;
    padding: 10px;
  }
</style>

<h2>Separate</h2>

<table class="separate">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>

<h2>Collapse</h2>

<table class="collapse">
  <tr>
    <td>HTML</td>
    <td>CSS</td>
  </tr>
</table>
```

نتیجه: در جدول `separate` فاصله بین سلول‌ها نمایش داده می‌شود، اما در جدول `collapse` ویژگی `border-spacing` بی‌اثر است.

### **پاسخ تمرین 8**

```
td {
  padding: 5px 10px 15px 20px;
}
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Product Table</title>

  <style>
    table {
      width: 100%;
      border-collapse: separate;
      border-spacing: 8px;
    }

    th, td {
      border: 1px solid black;
      padding: 12px;
    }

    th {
      background-color: #333;
      color: white;
    }
  </style>
</head>
<body>

  <table>
    <tr>
      <th>Product</th>
      <th>Price</th>
      <th>Quantity</th>
      <th>Total</th>
    </tr>
    <tr>
      <td>Laptop</td>
      <td>1000</td>
      <td>2</td>
      <td>2000</td>
    </tr>
    <tr>
      <td>Mouse</td>
      <td>20</td>
      <td>5</td>
      <td>100</td>
    </tr>
  </table>

</body>
</html>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Employee Table</title>

  <style>
    table {
      width: 100%;
      border-collapse: separate;
      border-spacing: 10px 15px;
    }

    caption {
      font-size: 22px;
      font-weight: bold;
      margin-bottom: 10px;
    }

    th, td {
      border: 1px solid #333;
      padding: 10px 20px;
      text-align: left;
    }

    thead th {
      background-color: #333;
      color: white;
      padding: 15px 20px;
    }

    tbody td {
      background-color: #eee;
    }
  </style>
</head>
<body>

  <table>
    <caption>Employee Information</caption>

    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Position</th>
        <th>Salary</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>101</td>
        <td>Ali</td>
        <td>Developer</td>
        <td>5000</td>
      </tr>

      <tr>
        <td>102</td>
        <td>Sara</td>
        <td>Designer</td>
        <td>4500</td>
      </tr>

      <tr>
        <td>103</td>
        <td>Reza</td>
        <td>Manager</td>
        <td>6000</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
```

## **17. پروژه کوچک (Mini Project)**

### **پروژه: طراحی جدول گزارش فروش**

یک جدول برای نمایش گزارش فروش محصولات طراحی کنید.

**الزامات پروژه:**

1. عنوان جدول `Sales Report` باشد.
    
2. جدول دارای ستون‌های Product، Category، Price، Quantity و Total باشد.
    
3. حداقل 5 محصول در جدول قرار دهید.
    
4. برای تمام سلول‌ها Border تعریف کنید.
    
5. برای سلول‌های جدول Padding مناسب در نظر بگیرید.
    
6. فاصله افقی و عمودی بین سلول‌ها متفاوت باشد.
    
7. از `border-collapse: separate` استفاده کنید.
    
8. برای سرستون‌ها رنگ پس‌زمینه متفاوت تعریف کنید.
    
9. برای داده‌های جدول رنگ پس‌زمینه ملایمی در نظر بگیرید.
    
10. جدول در صفحه‌های کوچک نیز قابل استفاده باشد.
    

## **18. سؤالات مرور و مصاحبه (Interview / Review Questions)**

1. Cell Padding چیست؟
    
2. Cell Spacing چیست؟
    
3. تفاوت Padding و Spacing چیست؟
    
4. برای تنظیم فاصله داخلی سلول‌های جدول از چه ویژگی CSS استفاده می‌کنیم؟
    
5. مقدار پیش‌فرض Padding سلول‌ها چقدر است؟
    
6. ویژگی `padding-top` چه کاربردی دارد؟
    
7. تفاوت `padding-left` و `padding-right` چیست؟
    
8. ویژگی Shorthand در CSS چیست؟
    
9. ترتیب 4 مقدار در ویژگی `padding` چگونه است؟
    
10. اگر Padding دارای 2 مقدار باشد، هر مقدار به کدام جهت‌ها اعمال می‌شود؟
    
11. ویژگی `border-spacing` چه کاربردی دارد؟
    
12. مقدار پیش‌فرض Border Spacing در مدل Separate معمولاً چقدر است؟
    
13. ویژگی `border-spacing` روی کدام عنصر اعمال می‌شود؟
    
14. اگر `border-spacing` دارای 2 مقدار باشد، ترتیب آن‌ها چیست؟
    
15. ویژگی `border-collapse` چه کاربردی دارد؟
    
16. تفاوت `border-collapse: separate` و `border-collapse: collapse` چیست؟
    
17. آیا `border-spacing` در حالت `collapse` تأثیر دارد؟
    
18. آیا در حالت `collapse` می‌توان از `padding` استفاده کرد؟
    
19. چگونه فاصله داخلی و فاصله بین سلول‌ها را هم‌زمان تنظیم می‌کنیم؟
    
20. تفاوت Padding و Margin چیست؟
    
21. چرا Padding زیاد ممکن است باعث افزایش اندازه جدول شود؟
    
22. چه زمانی استفاده از `border-spacing` مناسب‌تر از `border-collapse` است؟
    
23. ویژگی‌های Logical Padding چه کاربردی دارند؟
    
24. تفاوت `padding-inline` و `padding-block` چیست؟
    
25. برای طراحی جدول‌های خواناتر، چه نکاتی را باید در فاصله‌گذاری رعایت کنیم؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با روش‌های تنظیم فاصله داخلی و فاصله بین سلول‌های جدول آشنا شدیم.

|ویژگی|کاربرد|
|---|---|
|`padding`|فاصله داخلی سلول|
|`padding-top`|فاصله داخلی بالا|
|`padding-bottom`|فاصله داخلی پایین|
|`padding-left`|فاصله داخلی چپ|
|`padding-right`|فاصله داخلی راست|
|`border-spacing`|فاصله بین سلول‌ها|
|`border-collapse`|تعیین نحوه نمایش مرز سلول‌ها|
|`separate`|نمایش مرزهای جداگانه|
|`collapse`|ادغام مرزهای مجاور|

مهم‌ترین تفاوت این فصل:

- برای فاصله بین محتوا و مرز سلول از `padding` استفاده می‌کنیم.
    
- برای فاصله بین سلول‌های مجاور از `border-spacing` استفاده می‌کنیم.
    
- برای استفاده از `border-spacing` باید جدول در حالت `border-collapse: separate` باشد.
    

---