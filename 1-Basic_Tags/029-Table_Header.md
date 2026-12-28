# **فصل 29 - HTML Table Headers (سلول‌های سرستون جدول)**

## **1. مقدمه**

در جدول‌های HTML، برای مشخص کردن عنوان ستون‌ها یا ردیف‌ها از عنصر `<th>` استفاده می‌کنیم.

سرستون‌ها به کاربر کمک می‌کنند متوجه شود هر سلول جدول چه مفهومی دارد و اطلاعات مربوط به کدام دسته است.

برای مثال، در یک جدول اطلاعات کاربران، ستون‌های نام، نام خانوادگی و سن می‌توانند سرستون باشند:

|Firstname|Lastname|Age|
|---|---|---|
|Jill|Smith|50|
|Eve|Jackson|94|

در HTML برای ساخت جدول از عناصر زیر استفاده می‌کنیم:

- `<table>`: ایجاد جدول
    
- `<tr>`: ایجاد یک ردیف
    
- `<th>`: ایجاد سلول سرستون (Table Header Cell)
    
- `<td>`: ایجاد سلول داده (Table Data Cell)
    
- `<caption>`: تعیین عنوان کلی جدول
    

## **2. تفاوت** `<th>` **و** `<td>`

هر دو عنصر `<th>` و `<td>` برای ایجاد سلول در جدول استفاده می‌شوند، اما کاربرد معنایی (Semantic Meaning) متفاوتی دارند.

### **عنصر** `<th>`

عنصر `<th>` مخفف Table Header است و برای تعریف سلولی استفاده می‌شود که نقش عنوان یک ستون یا ردیف را دارد.

ویژگی‌های پیش‌فرض آن در مرورگر:

- متن معمولاً به‌صورت Bold نمایش داده می‌شود.
    
- متن معمولاً در مرکز سلول قرار می‌گیرد.
    
- از نظر معنایی به‌عنوان سرعنوان سلول‌های مرتبط شناخته می‌شود.
    

### **عنصر** `<td>`

عنصر `<td>` مخفف Table Data است و برای نمایش اطلاعات عادی جدول استفاده می‌شود.

ویژگی‌های پیش‌فرض آن:

- متن معمولاً با ضخامت عادی نمایش داده می‌شود.
    
- متن معمولاً از سمت چپ تراز می‌شود.
    
- برای نمایش داده‌هایی مانند نام، سن، قیمت و تاریخ استفاده می‌شود.
    

### **مقایسه**

|ویژگی|`<th>`|`<td>`|
|---|---|---|
|کاربرد|سرستون یا سرردیف|داده‌های جدول|
|ظاهر پیش‌فرض|Bold|Normal|
|تراز پیش‌فرض|Center|معمولاً Left|
|معنای معنایی|Header|Data|
|استفاده متداول|عنوان ستون و ردیف|مقدار اطلاعات|

نکته: ظاهر پیش‌فرض این عناصر را می‌توان با CSS تغییر داد؛ بنابراین تفاوت اصلی آن‌ها فقط ظاهر نیست، بلکه معنای HTML آن‌ها نیز متفاوت است.

## **3. ساخت سرستون برای ستون‌ها (Column Headers)**

رایج‌ترین کاربرد `<th>` تعریف عنوان برای ستون‌های جدول است.

در این حالت، معمولاً اولین ردیف جدول شامل سلول‌های `<th>` خواهد بود.

### **Syntax**

```
<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
    <th>Header 3</th>
  </tr>
  <tr>
    <td>Data 1</td>
    <td>Data 2</td>
    <td>Data 3</td>
  </tr>
</table>
```

### **Example**

```
<table>
  <tr>
    <th>Firstname</th>
    <th>Lastname</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
</table>
```

در این مثال:

- `Firstname` عنوان ستون اول است.
    
- `Lastname` عنوان ستون دوم است.
    
- `Age` عنوان ستون سوم است.
    
- اطلاعات هر شخص در سلول‌های `<td>` قرار گرفته‌اند.
    

نکته: مرورگر به‌صورت پیش‌فرض متن داخل `<th>` را Bold و Center نمایش می‌دهد؛ اما این رفتار قابل تغییر است.

## **4. ساخت سرستون برای ردیف‌ها (Row Headers)**

عنصر `<th>` فقط برای عنوان ستون‌ها نیست. می‌توان از آن برای مشخص کردن عنوان هر ردیف نیز استفاده کرد.

در این حالت، اولین سلول هر ردیف با `<th>` ساخته می‌شود و سلول‌های بعدی اطلاعات مربوط به آن عنوان را نگهداری می‌کنند.

### **Example**

```
<table>
  <tr>
    <th>Firstname</th>
    <td>Jill</td>
    <td>Eve</td>
  </tr>
  <tr>
    <th>Lastname</th>
    <td>Smith</td>
    <td>Jackson</td>
  </tr>
  <tr>
    <th>Age</th>
    <td>94</td>
    <td>50</td>
  </tr>
</table>
```

در این جدول:

- سلول `Firstname` عنوان ردیف اول است.
    
- سلول `Lastname` عنوان ردیف دوم است.
    
- سلول `Age` عنوان ردیف سوم است.
    
- سلول‌های `<td>` مقادیر مربوط به هر عنوان را نمایش می‌دهند.
    

### **تفاوت ساختار Column Header و Row Header**

**Column Header:**

```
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

**Row Header:**

```
<table>
  <tr>
    <th>Name</th>
    <td>Ali</td>
  </tr>
  <tr>
    <th>Age</th>
    <td>25</td>
  </tr>
</table>
```

انتخاب نوع سرستون به ساختار اطلاعات و ارتباط بین داده‌ها بستگی دارد.

## **5. تراز کردن متن سرستون‌ها (Align Text in Header Cells)**

به‌صورت پیش‌فرض، متن داخل `<th>` معمولاً در مرکز سلول قرار می‌گیرد.

برای تغییر تراز متن می‌توان از ویژگی CSS به نام `text-align` استفاده کرد.

### **تراز از سمت چپ**

```
<style>
  th {
    text-align: left;
  }
</style>

<table>
  <tr>
    <th>Firstname</th>
    <th>Lastname</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
</table>
```

در این مثال، متن تمام سرستون‌ها از سمت چپ تراز می‌شود.

### **انواع مقدارهای** `text-align`

|مقدار|توضیح|
|---|---|
|`left`|تراز از سمت چپ|
|`right`|تراز از سمت راست|
|`center`|تراز در مرکز|
|`justify`|تراز دوطرفه متن|

### **مثال با Class**

بهتر است در پروژه‌های بزرگ، به‌جای تغییر تمام سرستون‌ها، از Class استفاده کنیم.

```
<style>
  .left-header {
    text-align: left;
  }

  .center-header {
    text-align: center;
  }

  .right-header {
    text-align: right;
  }
</style>

<table>
  <tr>
    <th class="left-header">Name</th>
    <th class="center-header">Age</th>
    <th class="right-header">Salary</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>25</td>
    <td>5000</td>
  </tr>
</table>
```

نکته: تراز متن با `text-align` انجام می‌شود، اما تراز عمودی محتوا با ویژگی‌هایی مانند `vertical-align` کنترل می‌شود.

## **6. سرستون با چند ستون (Header Cell Spanning Multiple Columns)**

گاهی لازم است یک عنوان به چند ستون مرتبط باشد.

برای این کار از ویژگی `colspan` در عنصر `<th>` استفاده می‌کنیم.

ویژگی `colspan` مشخص می‌کند یک سلول چند ستون را پوشش دهد.

### **Syntax**

```
<th colspan="number">Header</th>
```

مقدار `number` تعداد ستون‌هایی است که سلول باید اشغال کند.

### **Example**

```
<table>
  <tr>
    <th colspan="2">Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
</table>
```

در این مثال:

- سرستون `Name` با `colspan="2"` دو ستون را پوشش می‌دهد.
    
- سرستون `Age` فقط یک ستون را پوشش می‌دهد.
    
- در نتیجه، ردیف عنوان از نظر ساختاری 3 ستون را پوشش می‌دهد.
    

### **کاربرد در جدول‌های پیچیده‌تر**

```
<table>
  <tr>
    <th colspan="3">Student Information</th>
  </tr>
  <tr>
    <th>Firstname</th>
    <th>Lastname</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>Ahmadi</td>
    <td>22</td>
  </tr>
</table>
```

در این مثال، عنوان `Student Information` روی تمام 3 ستون قرار گرفته است.

نکته: ویژگی `rowspan` نیز برای گسترش یک سلول در چند ردیف استفاده می‌شود که در مبحث جداگانه‌ای بررسی خواهد شد.

## **7. عنوان کلی جدول (Table Caption)**

گاهی لازم است علاوه بر سرستون‌ها، برای کل جدول نیز یک عنوان در نظر بگیریم.

برای این کار از عنصر `<caption>` استفاده می‌کنیم.

عنصر `<caption>` عنوان یا توضیح کوتاهی برای کل جدول تعریف می‌کند.

### **Syntax**

```
<table>
  <caption>Table Title</caption>
  ...
</table>
```

نکته مهم: عنصر `<caption>` باید بلافاصله بعد از تگ باز `<table>` قرار بگیرد.

### **Example**

```
<table>
  <caption>Monthly Savings</caption>
  <tr>
    <th>Month</th>
    <th>Savings</th>
  </tr>
  <tr>
    <td>January</td>
    <td>$100</td>
  </tr>
  <tr>
    <td>February</td>
    <td>$50</td>
  </tr>
</table>
```

در این مثال:

- `Monthly Savings` عنوان کلی جدول است.
    
- `Month` و `Savings` سرستون‌های جدول هستند.
    
- `January` و `February` داده‌های جدول هستند.
    

### **تفاوت** `<caption>` **و** `<th>`

|ویژگی|`<caption>`|`<th>`|
|---|---|---|
|کاربرد|عنوان کلی جدول|عنوان ستون یا ردیف|
|تعداد|معمولاً یک مورد برای هر جدول|می‌تواند چندین مورد باشد|
|محل قرارگیری|بلافاصله بعد از `<table>`|داخل `<tr>`|
|هدف|معرفی کل جدول|مشخص کردن معنای داده‌ها|

### **استایل‌دهی به Caption**

می‌توان با CSS ظاهر عنوان جدول را تغییر داد.

```
<style>
  caption {
    font-size: 20px;
    font-weight: bold;
    margin-bottom: 10px;
    text-align: center;
  }
</style>

<table>
  <caption>Employee Information</caption>
  <tr>
    <th>Name</th>
    <th>Position</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>Developer</td>
  </tr>
</table>
```

در این مثال:

- `font-size` اندازه متن را مشخص می‌کند.
    
- `font-weight` ضخامت متن را تعیین می‌کند.
    
- `margin-bottom` فاصله پایین عنوان را تنظیم می‌کند.
    
- `text-align` تراز متن را مشخص می‌کند.
    

## **8. ساختار معنایی و دسترس‌پذیری (Accessibility)**

استفاده درست از `<th>` فقط برای زیباتر شدن جدول نیست؛ بلکه به مرورگرها و فناوری‌های کمکی (Assistive Technologies) کمک می‌کند ساختار اطلاعات را بهتر درک کنند.

برای مثال، صفحه‌خوان‌ها (Screen Readers) می‌توانند سرستون‌ها را به داده‌های مربوط به آن‌ها ارتباط دهند.

### **استفاده از** `<thead>`**,** `<tbody>` **و** `<tfoot>`

برای سازمان‌دهی بهتر جدول می‌توان از عناصر زیر استفاده کرد:

- `<thead>`: گروه سرستون‌های جدول
    
- `<tbody>`: گروه ردیف‌های داده
    
- `<tfoot>`: گروه ردیف‌های پایانی یا جمع‌بندی
    

مثال:

```
<table>
  <caption>Product Sales</caption>

  <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col">Quantity</th>
      <th scope="col">Price</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Laptop</td>
      <td>2</td>
      <td>2000</td>
    </tr>
    <tr>
      <td>Mouse</td>
      <td>5</td>
      <td>100</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>7</td>
      <td>2100</td>
    </tr>
  </tfoot>
</table>
```

### **ویژگی** `scope`

ویژگی `scope` مشخص می‌کند یک سلول سرعنوان به کدام محدوده از داده‌ها ارتباط دارد.

مقدارهای مهم آن:

|مقدار|کاربرد|
|---|---|
|`col`|سرعنوان یک ستون|
|`row`|سرعنوان یک ردیف|
|`colgroup`|سرعنوان یک گروه از ستون‌ها|
|`rowgroup`|سرعنوان یک گروه از ردیف‌ها|

مثال:

```
<table>
  <tr>
    <th scope="col">Name</th>
    <th scope="col">Age</th>
    <th scope="col">City</th>
  </tr>
  <tr>
    <th scope="row">Ali</th>
    <td>25</td>
    <td>Tehran</td>
  </tr>
  <tr>
    <th scope="row">Sara</th>
    <td>23</td>
    <td>Shiraz</td>
  </tr>
</table>
```

در این مثال:

- `scope="col"` نشان می‌دهد سرستون مربوط به یک ستون است.
    
- `scope="row"` نشان می‌دهد سرستون مربوط به یک ردیف است.
    

استفاده از `scope` به‌خصوص در جدول‌هایی که ساختار پیچیده‌تری دارند، به فهم بهتر ارتباط داده‌ها کمک می‌کند.

## **9. مثال عملی: جدول اطلاعات دانشجویان**

در این مثال چند مفهوم فصل را با یکدیگر ترکیب می‌کنیم:

- عنوان کلی جدول با `<caption>`
    
- گروه‌بندی سرستون‌ها با `<thead>`
    
- سرستون ستون‌ها با `<th>`
    
- سرستون ردیف‌ها با `scope="row"`
    
- داده‌ها با `<td>`
    
- استایل‌دهی با CSS
    

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Student Table</title>

  <style>
    table {
      width: 100%;
      border-collapse: collapse;
    }

    caption {
      font-size: 22px;
      font-weight: bold;
      margin-bottom: 10px;
    }

    th, td {
      border: 1px solid #333;
      padding: 10px;
    }

    th {
      background-color: #e5e5e5;
      text-align: left;
    }

    td {
      text-align: center;
    }
  </style>
</head>
<body>

  <table>
    <caption>Student Information</caption>

    <thead>
      <tr>
        <th scope="col">Student ID</th>
        <th scope="col">Name</th>
        <th scope="col">Age</th>
        <th scope="col">Grade</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <th scope="row">101</th>
        <td>Ali</td>
        <td>22</td>
        <td>A</td>
      </tr>

      <tr>
        <th scope="row">102</th>
        <td>Sara</td>
        <td>21</td>
        <td>B</td>
      </tr>

      <tr>
        <th scope="row">103</th>
        <td>Reza</td>
        <td>23</td>
        <td>A</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
```

در این مثال، شناسه هر دانشجو نیز به‌عنوان عنوان ردیف در نظر گرفته شده است؛ بنابراین از `<th scope="row">` استفاده کرده‌ایم.

## **10. نکات تکمیلی و پیشرفته (Beyond the Source)**

### **10.1. تفاوت ظاهر و معنای سرستون**

یکی از اشتباهات رایج این است که تصور کنیم برای Bold کردن متن سرستون باید از `<th>` استفاده کنیم.

در واقع، `<th>` یک معنای مشخص در HTML دارد. اگر فقط بخواهیم متنی را Bold کنیم، می‌توانیم از CSS یا `<strong>` استفاده کنیم.

مثال:

```
<table>
  <tr>
    <td><strong>Name</strong></td>
    <td><strong>Age</strong></td>
  </tr>
  <tr>
    <td>Ali</td>
    <td>25</td>
  </tr>
</table>
```

در این مثال، متن‌ها ظاهری مشابه سرستون دارند، اما از نظر معنایی همچنان سلول داده هستند.

روش صحیح برای ساخت سرستون:

```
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

### **10.2. استفاده از** `id` **و** `headers` **در جدول‌های پیچیده**

در جدول‌های ساده، مرورگر معمولاً می‌تواند ارتباط سرستون و داده را از ساختار جدول تشخیص دهد.

اما در جدول‌های پیچیده، ممکن است لازم باشد این ارتباط را به‌صورت صریح مشخص کنیم.

برای این کار می‌توان از ویژگی‌های `id` و `headers` استفاده کرد.

- `id`: یک شناسه منحصربه‌فرد برای سلول سرعنوان تعیین می‌کند.
    
- `headers`: مشخص می‌کند یک سلول داده به کدام سرعنوان‌ها مرتبط است.
    

مثال:

```
<table>
  <tr>
    <th id="name">Name</th>
    <th id="age">Age</th>
  </tr>
  <tr>
    <td headers="name">Ali</td>
    <td headers="age">25</td>
  </tr>
</table>
```

در این مثال:

- سلول عنوان نام دارای `id="name"` است.
    
- سلول عنوان سن دارای `id="age"` است.
    
- سلول‌های داده با ویژگی `headers` به سرعنوان‌های مربوط متصل شده‌اند.
    

در جدول‌های چندسطحی، یک سلول داده می‌تواند به چند سرعنوان مرتبط باشد:

```
<table>
  <tr>
    <th id="student">Student</th>
    <th id="exam">Exam</th>
    <th id="score">Score</th>
  </tr>
  <tr>
    <td headers="student">Ali</td>
    <td headers="exam">HTML</td>
    <td headers="exam score">95</td>
  </tr>
</table>
```

در استفاده از `headers` باید مقدارهای آن به `id` سلول‌های سرعنوان اشاره کنند.

### **10.3. گروه‌بندی سرستون‌ها با** `colspan`

برای ساخت جدول‌هایی که چند دسته اطلاعات دارند، می‌توان از چند سطح سرستون استفاده کرد.

مثال:

```
<table>
  <tr>
    <th rowspan="2">Name</th>
    <th colspan="2">Scores</th>
  </tr>
  <tr>
    <th>HTML</th>
    <th>CSS</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>90</td>
    <td>85</td>
  </tr>
  <tr>
    <td>Sara</td>
    <td>95</td>
    <td>92</td>
  </tr>
</table>
```

در این مثال:

- `Name` با `rowspan="2"` دو ردیف را پوشش می‌دهد.
    
- `Scores` با `colspan="2"` دو ستون را پوشش می‌دهد.
    
- `HTML` و `CSS` زیرمجموعه عنوان `Scores` هستند.
    

این روش برای ساخت جدول‌های گزارش، نمرات، آمار و اطلاعات مالی کاربرد زیادی دارد.

### **10.4. استایل‌دهی جداگانه به سرستون‌ها**

می‌توان برای سرستون‌های مختلف استایل‌های متفاوتی تعریف کرد.

```
<style>
  table {
    border-collapse: collapse;
    width: 100%;
  }

  th, td {
    border: 1px solid #999;
    padding: 10px;
  }

  thead th {
    background-color: #333;
    color: white;
  }

  tbody th {
    background-color: #eee;
    color: black;
  }
</style>

<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Ali</th>
      <td>25</td>
    </tr>
  </tbody>
</table>
```

در این مثال:

- `thead th` فقط سرستون‌های بخش بالایی جدول را هدف قرار می‌دهد.
    
- `tbody th` فقط سرعنوان‌های داخل بخش داده را هدف قرار می‌دهد.
    

این روش از انتخاب کلی `th` دقیق‌تر است.

### **10.5. جدول‌های فارسی و راست‌چین**

برای جدول‌های فارسی، می‌توان جهت نوشتار و تراز متن را با CSS تنظیم کرد.

```
<style>
  table {
    width: 100%;
    border-collapse: collapse;
    direction: rtl;
  }

  th, td {
    border: 1px solid #999;
    padding: 10px;
    text-align: right;
  }
</style>

<table>
  <caption>اطلاعات دانشجویان</caption>
  <tr>
    <th scope="col">نام</th>
    <th scope="col">نام خانوادگی</th>
    <th scope="col">سن</th>
  </tr>
  <tr>
    <td>علی</td>
    <td>احمدی</td>
    <td>22</td>
  </tr>
</table>
```

تفاوت دو ویژگی:

- `direction: rtl`: جهت نوشتار را راست به چپ می‌کند.
    
- `text-align: right`: محتوای سلول را از سمت راست تراز می‌کند.
    

این دو ویژگی کاربرد یکسانی ندارند و در صورت نیاز می‌توان از هر دو استفاده کرد.

## **11. اشتباهات رایج (Common Mistakes)**

### **11.1. استفاده از** `<td>` **برای سرستون‌ها**

روش نامناسب:

```
<table>
  <tr>
    <td>Name</td>
    <td>Age</td>
  </tr>
</table>
```

روش صحیح:

```
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
</table>
```

سرستون‌ها باید با `<th>` مشخص شوند تا معنای صحیح داشته باشند.

### **11.2. استفاده از** `<th>` **برای تمام سلول‌ها**

استفاده از `<th>` برای تمام داده‌های جدول، ساختار معنایی درستی ایجاد نمی‌کند.

روش نامناسب:

```
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <th>Ali</th>
    <th>25</th>
  </tr>
</table>
```

روش مناسب:

```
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

### **11.3. قرار دادن** `<caption>` **در محل اشتباه**

روش نامناسب:

```
<table>
  <tr>
    <th>Name</th>
  </tr>
  <caption>Users</caption>
</table>
```

روش صحیح:

```
<table>
  <caption>Users</caption>
  <tr>
    <th>Name</th>
  </tr>
</table>
```

عنصر `<caption>` باید بلافاصله بعد از تگ باز `<table>` قرار بگیرد.

### **11.4. اشتباه در مقدار** `colspan`

روش نامناسب:

```
<table>
  <tr>
    <th colspan="3">Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>Ahmadi</td>
    <td>25</td>
  </tr>
</table>
```

در این مثال، عنوان `Name` سه ستون را اشغال می‌کند، اما ردیف بعدی فقط 3 سلول دارد و ساختار ردیف‌ها با یکدیگر هماهنگ نیست.

روش صحیح:

```
<table>
  <tr>
    <th colspan="2">Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>Ahmadi</td>
    <td>25</td>
  </tr>
</table>
```

### **11.5. استفاده نکردن از** `scope` **در جدول‌های پیچیده**

در جدول‌هایی که سرستون‌های ردیفی و ستونی دارند، مشخص نکردن ارتباط آن‌ها می‌تواند درک جدول را برای فناوری‌های کمکی دشوار کند.

روش بهتر:

```
<table>
  <tr>
    <th scope="col">Name</th>
    <th scope="col">Age</th>
  </tr>
  <tr>
    <th scope="row">Ali</th>
    <td>25</td>
  </tr>
</table>
```

## **12. نکات کلیدی (Key Notes)**

- عنصر `<th>` برای ایجاد سرستون یا سرردیف استفاده می‌شود.
    
- عنصر `<td>` برای نمایش داده‌های عادی جدول استفاده می‌شود.
    
- مرورگر معمولاً متن داخل `<th>` را Bold و Center نمایش می‌دهد.
    
- برای تغییر تراز متن سرستون از `text-align` استفاده می‌کنیم.
    
- برای ساخت سرستون‌هایی که چند ستون را پوشش می‌دهند از `colspan` استفاده می‌کنیم.
    
- برای ساخت سرستون‌هایی که چند ردیف را پوشش می‌دهند از `rowspan` استفاده می‌کنیم.
    
- عنصر `<caption>` عنوان کلی جدول را مشخص می‌کند.
    
- عنصر `<caption>` باید بلافاصله بعد از `<table>` قرار بگیرد.
    
- برای سازمان‌دهی بخش‌های جدول می‌توان از `<thead>`, `<tbody>` و `<tfoot>` استفاده کرد.
    
- ویژگی `scope` ارتباط سرعنوان با ردیف یا ستون را مشخص می‌کند.
    
- ویژگی‌های `id` و `headers` برای تعیین ارتباط صریح سرعنوان‌ها و داده‌ها در جدول‌های پیچیده کاربرد دارند.
    
- ظاهر `<th>` و `<td>` را می‌توان با CSS تغییر داد؛ اما نباید معنای معنایی آن‌ها را نادیده گرفت.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Table Header|سرستون جدول|
|Header Cell|سلول عنوان|
|Data Cell|سلول داده|
|Row Header|سرعنوان ردیف|
|Column Header|سرعنوان ستون|
|Caption|عنوان کلی جدول|
|Table Structure|ساختار جدول|
|Semantic HTML|HTML معنایی|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Assistive Technology|فناوری کمکی|
|Text Alignment|تراز متن|
|Column Span|گسترش سلول در ستون‌ها|
|Row Span|گسترش سلول در ردیف‌ها|
|Scope|محدوده ارتباط سرعنوان|
|Table Head|بخش سرستون جدول|
|Table Body|بخش داده‌های جدول|
|Table Footer|بخش پایانی جدول|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1: ساخت جدول ساده**

جدولی با 3 ستون زیر ایجاد کنید:

- Name
    
- Age
    
- City
    

حداقل 3 ردیف اطلاعات به آن اضافه کنید.

### **تمرین 2: استفاده از** `<th>`

جدولی ایجاد کنید که عنوان ستون‌های آن با `<th>` ساخته شده باشند و داده‌ها با `<td>` نمایش داده شوند.

### **تمرین 3: سرستون ردیفی**

جدولی با اطلاعات زیر بسازید:

- Name: Ali
    
- Age: 25
    
- City: Tehran
    

در این جدول، عنوان هر ردیف باید با `<th>` ساخته شود.

### **تمرین 4: تغییر تراز متن**

جدولی با 3 سرستون بسازید:

- سرستون اول چپ‌چین باشد.
    
- سرستون دوم وسط‌چین باشد.
    
- سرستون سوم راست‌چین باشد.
    

### **تمرین 5: استفاده از** `colspan`

جدولی با 3 ستون بسازید که در ردیف اول، یک سرستون با عنوان `Student Information` تمام 3 ستون را پوشش دهد.

### **تمرین 6: استفاده از** `<caption>`

جدولی با عنوان `Product List` ایجاد کنید که شامل ستون‌های زیر باشد:

- Product
    
- Price
    
- Quantity
    

### **تمرین 7: استفاده از** `scope`

جدولی با اطلاعات 3 دانشجو بسازید.

- سرستون‌های بالایی باید `scope="col"` داشته باشند.
    
- عنوان هر ردیف باید `scope="row"` داشته باشد.
    

### **تمرین 8: استفاده از** `<thead>` **و** `<tbody>`

جدولی برای اطلاعات محصولات بسازید که سرستون‌ها در `<thead>` و داده‌ها در `<tbody>` قرار بگیرند.

### **تمرین 9: جدول چندسطحی**

جدولی با ساختار زیر بسازید:

- ستون اول: Name
    
- عنوان مشترک دو ستون بعدی: Scores
    
- زیرمجموعه Scores: HTML و CSS
    

برای این تمرین از `colspan` و `rowspan` استفاده کنید.

### **تمرین 10: پروژه ترکیبی**

یک جدول اطلاعات کارمندان ایجاد کنید که ویژگی‌های زیر را داشته باشد:

- عنوان کلی جدول با `<caption>`
    
- سرستون‌های ستون‌ها با `<th>`
    
- عنوان ردیف‌ها با `scope="row"`
    
- گروه‌بندی با `<thead>` و `<tbody>`
    
- استفاده از CSS برای رنگ پس‌زمینه سرستون‌ها
    
- استفاده از `text-align` برای تنظیم تراز متن
    

## **15. پاسخ تمرین‌ها (Exercise Answers)**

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
  <tr>
    <td>Sara</td>
    <td>23</td>
    <td>Shiraz</td>
  </tr>
  <tr>
    <td>Reza</td>
    <td>28</td>
    <td>Tabriz</td>
  </tr>
</table>
```

### **پاسخ تمرین 2**

```
<table>
  <tr>
    <th>Product</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Laptop</td>
    <td>1000</td>
  </tr>
</table>
```

### **پاسخ تمرین 3**

```
<table>
  <tr>
    <th scope="row">Name</th>
    <td>Ali</td>
  </tr>
  <tr>
    <th scope="row">Age</th>
    <td>25</td>
  </tr>
  <tr>
    <th scope="row">City</th>
    <td>Tehran</td>
  </tr>
</table>
```

### **پاسخ تمرین 4**

```
<style>
  .left {
    text-align: left;
  }

  .center {
    text-align: center;
  }

  .right {
    text-align: right;
  }
</style>

<table>
  <tr>
    <th class="left">Name</th>
    <th class="center">Age</th>
    <th class="right">Salary</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>25</td>
    <td>5000</td>
  </tr>
</table>
```

### **پاسخ تمرین 5**

```
<table>
  <tr>
    <th colspan="3">Student Information</th>
  </tr>
  <tr>
    <th>Name</th>
    <th>Age</th>
    <th>Grade</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>22</td>
    <td>A</td>
  </tr>
</table>
```

### **پاسخ تمرین 6**

```
<table>
  <caption>Product List</caption>
  <tr>
    <th>Product</th>
    <th>Price</th>
    <th>Quantity</th>
  </tr>
  <tr>
    <td>Mouse</td>
    <td>20</td>
    <td>5</td>
  </tr>
</table>
```

### **پاسخ تمرین 7**

```
<table>
  <tr>
    <th scope="col">Student ID</th>
    <th scope="col">Name</th>
    <th scope="col">Grade</th>
  </tr>
  <tr>
    <th scope="row">101</th>
    <td>Ali</td>
    <td>A</td>
  </tr>
  <tr>
    <th scope="row">102</th>
    <td>Sara</td>
    <td>B</td>
  </tr>
  <tr>
    <th scope="row">103</th>
    <td>Reza</td>
    <td>A</td>
  </tr>
</table>
```

### **پاسخ تمرین 8**

```
<table>
  <thead>
    <tr>
      <th>Product</th>
      <th>Price</th>
      <th>Quantity</th>
    </tr>
  </thead>

  <tbody>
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
  </tbody>
</table>
```

### **پاسخ تمرین 9**

```
<table>
  <tr>
    <th rowspan="2">Name</th>
    <th colspan="2">Scores</th>
  </tr>
  <tr>
    <th>HTML</th>
    <th>CSS</th>
  </tr>
  <tr>
    <td>Ali</td>
    <td>90</td>
    <td>85</td>
  </tr>
  <tr>
    <td>Sara</td>
    <td>95</td>
    <td>92</td>
  </tr>
</table>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Employee Information</title>

  <style>
    table {
      width: 100%;
      border-collapse: collapse;
    }

    caption {
      font-size: 22px;
      font-weight: bold;
      margin-bottom: 10px;
    }

    th, td {
      border: 1px solid #999;
      padding: 10px;
      text-align: left;
    }

    thead th {
      background-color: #333;
      color: white;
    }

    tbody th {
      background-color: #eee;
    }
  </style>
</head>
<body>

  <table>
    <caption>Employee Information</caption>

    <thead>
      <tr>
        <th scope="col">ID</th>
        <th scope="col">Name</th>
        <th scope="col">Position</th>
        <th scope="col">Salary</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <th scope="row">101</th>
        <td>Ali</td>
        <td>Developer</td>
        <td>5000</td>
      </tr>

      <tr>
        <th scope="row">102</th>
        <td>Sara</td>
        <td>Designer</td>
        <td>4500</td>
      </tr>
    </tbody>
  </table>

</body>
</html>
```

## **16. پروژه کوچک (Mini Project)**

### **پروژه: جدول برنامه هفتگی دانشجویان**

یک جدول برای نمایش برنامه هفتگی دانشجویان طراحی کنید.

**الزامات پروژه:**

1. عنوان کلی جدول باید `Weekly Schedule` باشد.
    
2. روزهای هفته باید به‌عنوان سرستون استفاده شوند.
    
3. ساعت‌ها باید به‌عنوان سرعنوان ردیف‌ها تعریف شوند.
    
4. از `<caption>` برای عنوان جدول استفاده کنید.
    
5. از `<thead>` و `<tbody>` برای سازمان‌دهی جدول استفاده کنید.
    
6. برای سرستون روزهای هفته از `scope="col"` استفاده کنید.
    
7. برای سرستون ساعت‌ها از `scope="row"` استفاده کنید.
    
8. حداقل 5 روز و 4 بازه زمانی در جدول قرار دهید.
    
9. برای سرستون‌ها رنگ پس‌زمینه متفاوت تعریف کنید.
    
10. جدول باید با CSS دارای Border و Padding مناسب باشد.
    

## **17. سؤالات مرور و مصاحبه (Interview / Review Questions)**

1. عنصر `<th>` در HTML چه کاربردی دارد؟
    
2. تفاوت اصلی `<th>` و `<td>` چیست؟
    
3. چرا نباید فقط برای Bold کردن متن از `<th>` استفاده کنیم؟
    
4. رفتار پیش‌فرض مرورگر برای نمایش متن `<th>` چیست؟
    
5. چگونه برای ستون‌های جدول سرستون تعریف می‌کنیم؟
    
6. چگونه برای ردیف‌های جدول سرعنوان تعریف می‌کنیم؟
    
7. ویژگی `text-align` چه کاربردی دارد؟
    
8. برای چپ‌چین کردن متن سرستون از چه مقدار CSS استفاده می‌کنیم؟
    
9. ویژگی `colspan` چه کاربردی دارد؟
    
10. چگونه یک سرستون را روی چند ستون گسترش می‌دهیم؟
    
11. تفاوت `colspan` و `rowspan` چیست؟
    
12. عنصر `<caption>` چه کاربردی دارد؟
    
13. عنصر `<caption>` باید در کدام قسمت جدول قرار بگیرد؟
    
14. تفاوت `<caption>` و `<th>` چیست؟
    
15. عناصر `<thead>`, `<tbody>` و `<tfoot>` چه کاربردی دارند؟
    
16. ویژگی `scope` چه اطلاعاتی را مشخص می‌کند؟
    
17. تفاوت `scope="col"` و `scope="row"` چیست؟
    
18. ویژگی `headers` چه کاربردی دارد؟
    
19. چگونه با `id` و `headers` ارتباط بین سرستون‌ها و داده‌ها را مشخص می‌کنیم؟
    
20. استفاده از `<th>` چه تأثیری بر Accessibility جدول دارد؟
    
21. چرا استفاده صحیح از ساختار معنایی جدول برای Screen Reader مهم است؟
    
22. آیا می‌توان ظاهر `<th>` را با CSS تغییر داد؟
    
23. چه زمانی به سرستون‌های چندسطحی نیاز داریم؟
    
24. آیا هر جدول HTML باید حتماً دارای `<caption>` باشد؟
    
25. چه تفاوتی بین تراز متن و جهت نوشتار وجود دارد؟
    

## **18. جمع‌بندی (Summary)**

در این فصل با نحوه ساخت و مدیریت سرستون‌های جدول در HTML آشنا شدیم.

مهم‌ترین عناصر و ویژگی‌های این فصل:

|عنصر / ویژگی|کاربرد|
|---|---|
|`<th>`|ساخت سرستون یا سرردیف|
|`<td>`|ساخت سلول داده|
|`<caption>`|عنوان کلی جدول|
|`colspan`|گسترش سلول در چند ستون|
|`rowspan`|گسترش سلول در چند ردیف|
|`text-align`|تنظیم تراز افقی متن|
|`scope`|تعیین محدوده سرعنوان|
|`headers`|ارتباط داده با سرعنوان‌ها|
|`<thead>`|گروه‌بندی سرستون‌ها|
|`<tbody>`|گروه‌بندی داده‌های جدول|
|`<tfoot>`|گروه‌بندی بخش پایانی جدول|

استفاده صحیح از `<th>` و `<td>` باعث می‌شود جدول‌ها علاوه بر نمایش مناسب، ساختار معنایی و دسترس‌پذیری بهتری داشته باشند.

---