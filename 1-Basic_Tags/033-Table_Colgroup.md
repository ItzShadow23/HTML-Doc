# **فصل 33 - HTML Table Colgroup**

## **1. مقدمه**

در فصل‌های قبلی با روش‌های مختلف ساخت و طراحی جدول‌ها در HTML آشنا شدیم. یاد گرفتیم چگونه ردیف‌ها و ستون‌ها را با CSS طراحی کنیم، رنگ پس‌زمینه تعیین کنیم و برای سلول‌ها اندازه و فاصله مشخص کنیم.

اما گاهی اوقات نیاز داریم ظاهر یک یا چند ستون را بدون انتخاب جداگانه تمام سلول‌های آن تغییر دهیم.

برای این کار HTML دو عنصر کاربردی در اختیار ما قرار می‌دهد:

- `<colgroup>`
    
- `<col>`
    

این دو عنصر به ما اجازه می‌دهند ستون‌های جدول را گروه‌بندی کنیم و برای آن‌ها ویژگی‌های ظاهری مشخصی در نظر بگیریم.

برای مثال، فرض کنید جدولی با 7 ستون داریم و می‌خواهیم:

- 2 ستون اول پس‌زمینه آبی داشته باشند.
    
- 3 ستون بعدی پس‌زمینه سبز داشته باشند.
    
- 2 ستون آخر پس‌زمینه صورتی داشته باشند.
    

به‌جای اینکه برای تک‌تک سلول‌ها کلاس تعریف کنیم، می‌توانیم از `<colgroup>` و `<col>` استفاده کنیم.

## **2. عنصر** `<colgroup>` **چیست؟**

عنصر `<colgroup>` برای تعریف یک گروه از ستون‌های جدول استفاده می‌شود.

این عنصر یک Container برای مشخص کردن ویژگی‌های ستون‌ها است.

ساختار کلی:

```
<table>
    <colgroup>
        <!-- Column Definitions -->
    </colgroup>

    <!-- Table Content -->
</table>
```

نکات مهم:

- `<colgroup>` باید داخل عنصر `<table>` قرار بگیرد.
    
- این عنصر باید قبل از عناصر مربوط به ردیف‌ها مانند `<thead>`، `<tbody>` و `<tr>` قرار بگیرد.
    
- اگر جدول دارای `<caption>` باشد، `<colgroup>` باید بعد از آن قرار بگیرد.
    
- `<colgroup>` خودش سلول یا محتوای قابل مشاهده‌ای ایجاد نمی‌کند؛ بلکه مشخصات ستون‌ها را تعریف می‌کند.
    

### **2.1. ساختار کلی جدول با** `<colgroup>`

```
<table>
    <caption>Student Information</caption>

    <colgroup>
        <!-- Column Definitions -->
    </colgroup>

    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>Major</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Peter</td>
            <td>23</td>
            <td>Computer Science</td>
        </tr>
    </tbody>
</table>
```

در این مثال، `<colgroup>` بعد از `<caption>` و قبل از بخش‌های دیگر جدول قرار گرفته است.

## **3. عنصر** `<col>` **چیست؟**

عنصر `<col>` برای تعریف ویژگی‌های یک یا چند ستون درون `<colgroup>` استفاده می‌شود.

این عنصر مشخص می‌کند که کدام ستون‌ها باید ویژگی ظاهری مشخصی داشته باشند.

ساختار:

```
<table>
    <colgroup>
        <col>
    </colgroup>
</table>
```

عنصر `<col>`:

- یک عنصر خالی (Void Element) است.
    
- تگ بسته ندارد.
    
- داخل `<colgroup>` قرار می‌گیرد.
    
- برای مشخص کردن ویژگی‌های ستون‌ها استفاده می‌شود.
    

### **3.1. استفاده از** `style` **در** `<col>`

می‌توانیم با ویژگی `style` ظاهر یک ستون را مشخص کنیم.

```
<table>
    <colgroup>
        <col style="background-color: #D6EEEE">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>USA</td>
    </tr>
</table>
```

در این مثال، اولین ستون جدول پس‌زمینه آبی روشن خواهد داشت.

نکته: ویژگی‌های CSS قابل اعمال روی `<col>` محدود هستند. برای مثال، `background-color`، `width`، `visibility` و `border` از ویژگی‌های پشتیبانی‌شده در این زمینه هستند. ویژگی‌هایی مانند `padding` و `text-align` را نمی‌توان مستقیماً با `<col>` روی سلول‌های ستون اعمال کرد.

## **4. ویژگی** `span` **در عنصر** `<col>`

یکی از مهم‌ترین ویژگی‌های عنصر `<col>`، ویژگی `span` است.

ویژگی `span` مشخص می‌کند که یک تعریف ستون، چند ستون متوالی را تحت تأثیر قرار دهد.

ساختار:

```
<col span="number">
```

برای مثال:

```
<col span="2">
```

یعنی این تعریف برای 2 ستون متوالی اعمال شود.

### **4.1. مثال رنگ‌آمیزی 2 ستون اول**

```
<table>
    <colgroup>
        <col span="2" style="background-color: #D6EEEE">
    </colgroup>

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
</table>
```

در این مثال:

- `span="2"` مشخص می‌کند 2 ستون اول انتخاب شوند.
    
- `background-color` رنگ پس‌زمینه آن‌ها را تعیین می‌کند.
    
- ستون‌های سوم و چهارم بدون این رنگ باقی می‌مانند.
    

### **4.2. مثال با** `span="3"`

```
<table>
    <colgroup>
        <col span="3" style="background-color: lightblue">
    </colgroup>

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
</table>
```

در این مثال، 3 ستون اول رنگ پس‌زمینه آبی روشن خواهند داشت.

## **5. طراحی چند گروه ستون با** `<col>`

می‌توانیم داخل یک `<colgroup>` چند عنصر `<col>` قرار دهیم تا ستون‌های مختلف ظاهر متفاوتی داشته باشند.

برای مثال، فرض کنید جدولی با 7 ستون داریم:

- 5 ستون اول رنگ آبی روشن داشته باشند.
    
- 2 ستون آخر رنگ صورتی داشته باشند.
    

### **5.1. مثال کامل**

```
<table>
    <colgroup>
        <col span="5" style="background-color: #D6EEEE">
        <col span="2" style="background-color: pink">
    </colgroup>

    <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th>SAT</th>
        <th>SUN</th>
    </tr>

    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        <td>7</td>
    </tr>
</table>
```

در این مثال:

```
<col span="5" style="background-color: #D6EEEE">
```

5 ستون اول را انتخاب می‌کند.

```
<col span="2" style="background-color: pink">
```

2 ستون بعدی را انتخاب می‌کند.

نکته مهم: مقدارهای `span` در این مثال به‌صورت متوالی محاسبه می‌شوند؛ بنابراین تعریف اول ستون‌های 1 تا 5 و تعریف دوم ستون‌های 6 و 7 را پوشش می‌دهد.

## **6. طراحی ستون‌های آخر جدول**

گاهی اوقات می‌خواهیم فقط ستون‌های انتهایی جدول را طراحی کنیم.

برای مثال:

- جدول دارای 7 ستون است.
    
- 5 ستون اول بدون استایل خاص باقی بمانند.
    
- 2 ستون آخر رنگ صورتی داشته باشند.
    

در این شرایط باید ابتدا ستون‌های قبلی را بدون استایل تعریف کنیم.

### **6.1. استفاده از** `<col>` **خالی**

```
<table>
    <colgroup>
        <col span="5">
        <col span="2" style="background-color: pink">
    </colgroup>

    <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th>SAT</th>
        <th>SUN</th>
    </tr>

    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        <td>7</td>
    </tr>
</table>
```

در این مثال:

```
<col span="5">
```

5 ستون اول را مشخص می‌کند، اما استایل خاصی به آن‌ها نمی‌دهد.

```
<col span="2" style="background-color: pink">
```

2 ستون بعدی را انتخاب می‌کند و رنگ صورتی به آن‌ها می‌دهد.

این روش برای طراحی ستون‌های انتهایی بسیار کاربردی است.

## **7. مخفی کردن ستون‌ها با** `visibility: collapse`

یکی دیگر از کاربردهای `<col>`، مخفی کردن ستون‌های جدول است.

برای این کار می‌توانیم از ویژگی CSS زیر استفاده کنیم:

```
visibility: collapse;
```

این ویژگی باعث می‌شود ستون موردنظر از نمایش جدول حذف شود و فضای مربوط به آن نیز جمع شود.

### **7.1. مثال مخفی کردن 2 ستون آخر**

```
<table>
    <colgroup>
        <col span="5">
        <col span="2" style="visibility: collapse">
    </colgroup>

    <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th>SAT</th>
        <th>SUN</th>
    </tr>

    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
        <td>5</td>
        <td>6</td>
        <td>7</td>
    </tr>
</table>
```

در این مثال:

- 5 ستون اول نمایش داده می‌شوند.
    
- 2 ستون آخر با `visibility: collapse` مخفی می‌شوند.
    
- فضای مربوط به ستون‌های مخفی نیز جمع می‌شود.
    

### **7.2. تفاوت** `visibility: collapse` **و** `visibility: hidden`

این دو ویژگی رفتار یکسانی ندارند.

|ویژگی|رفتار|
|---|---|
|`visibility: hidden`|عنصر مخفی می‌شود، اما فضای آن حفظ می‌شود.|
|`visibility: collapse`|در مورد ستون جدول، ستون مخفی و فضای آن جمع می‌شود.|

نکته: رفتار `collapse` برای ستون‌ها و ردیف‌های جدول با رفتار آن برای عناصر معمولی متفاوت است. برای مخفی کردن یک ستون با `<col>`, از `visibility: collapse` استفاده می‌کنیم.

## **8. ویژگی‌های CSS قابل استفاده روی** `<col>`

یکی از نکات مهم این فصل این است که تمام ویژگی‌های CSS را نمی‌توان مستقیماً روی عنصر `<col>` اعمال کرد.

طبق مستندات W3Schools، ویژگی‌های اصلی قابل استفاده روی `<col>` عبارت‌اند از:

|ویژگی CSS|کاربرد|
|---|---|
|`width`|تعیین عرض ستون|
|`visibility`|کنترل نمایش یا مخفی بودن ستون|
|`background`|تعیین پس‌زمینه ستون|
|`border`|تعیین حاشیه ستون|

ویژگی‌های دیگری مانند موارد زیر مستقیماً روی `<col>` تأثیری ندارند:

```
padding: 10px;
text-align: center;
font-size: 18px;
color: red;
```

برای اعمال چنین ویژگی‌هایی باید سلول‌های جدول را با انتخابگرهایی مانند `td`، `th` یا کلاس‌های CSS انتخاب کنیم.

### **8.1. تعیین عرض ستون با** `<col>`

می‌توانیم عرض ستون‌ها را با ویژگی `width` مشخص کنیم.

```
<table>
    <colgroup>
        <col style="width: 200px">
        <col style="width: 100px">
        <col style="width: 250px">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Job</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>Developer</td>
    </tr>
</table>
```

در این مثال:

- ستون اول عرض `200px` دارد.
    
- ستون دوم عرض `100px` دارد.
    
- ستون سوم عرض `250px` دارد.
    

مرورگر ممکن است در شرایطی مانند محدودیت عرض جدول یا طول محتوای سلول‌ها، اندازه نهایی ستون‌ها را با توجه به الگوریتم محاسبه جدول تنظیم کند.

### **8.2. ترکیب** `span` **و** `width`

می‌توانیم عرض چند ستون را به‌صورت یکسان مشخص کنیم.

```
<table>
    <colgroup>
        <col span="2" style="width: 150px">
        <col style="width: 250px">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Job</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>Developer</td>
    </tr>
</table>
```

در این مثال، دو ستون اول با یک تعریف مشخص شده‌اند و عرض هرکدام `150px` در نظر گرفته می‌شود.

## **9. تفاوت** `<colgroup>` **و** `<col>`

این دو عنصر با یکدیگر ارتباط دارند، اما وظایف متفاوتی انجام می‌دهند.

|ویژگی|`<colgroup>`|`<col>`|
|---|---|---|
|وظیفه|گروه‌بندی و سازمان‌دهی تعریف ستون‌ها|تعریف ویژگی‌های یک یا چند ستون|
|محل استفاده|مستقیماً داخل `<table>`|داخل `<colgroup>`|
|امکان تعریف چند ستون|بله، با فرزندان `<col>` یا ویژگی `span`|بله، با ویژگی `span`|
|ایجاد سلول|خیر|خیر|
|تگ بسته|دارد|ندارد|

ساختار معمول:

```
<table>
    <colgroup>
        <col span="2" style="background-color: lightblue">
        <col span="1" style="background-color: pink">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
    </tr>
</table>
```

در این ساختار:

- `<colgroup>` گروه تعریف ستون‌ها را ایجاد می‌کند.
    
- `<col>` مشخص می‌کند هر تعریف روی چه تعداد ستون اعمال شود.
    

## **10. نکات تکمیلی و پیشرفته**

### **10.1. استفاده از** `span` **روی** `<colgroup>`

علاوه بر `<col>`، می‌توان از ویژگی `span` روی خود `<colgroup>` نیز استفاده کرد؛ البته در این حالت نباید داخل آن عنصر `<col>` قرار دهیم.

مثال:

```
<table>
    <colgroup span="2" style="background-color: lightblue"></colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>USA</td>
    </tr>
</table>
```

در این مثال، ویژگی‌های تعریف‌شده برای `<colgroup>` روی 2 ستون اول اعمال می‌شوند.

نکته: از `span` روی `<colgroup>` زمانی استفاده می‌کنیم که بخواهیم یک گروه ساده از ستون‌ها را تعریف کنیم. اگر به استایل‌های متفاوت برای چند بخش نیاز داریم، از چند عنصر `<col>` استفاده می‌کنیم.

### **10.2. محدودیت ساختار** `<colgroup>`

دو روش اصلی برای تعریف ستون‌ها داریم:

روش اول: استفاده از `span` روی `<colgroup>`:

```
<colgroup span="3"></colgroup>
```

روش دوم: استفاده از عناصر `<col>`:

```
<colgroup>
    <col span="2">
    <col span="1">
</colgroup>
```

نباید هر دو روش را هم‌زمان در یک `<colgroup>` به‌کار ببریم.

### **10.3. ارتباط تعداد ستون‌ها با تعریف‌های** `<col>`

تعداد ستون‌هایی که تعریف می‌کنیم باید با ساختار واقعی جدول هماهنگ باشد.

برای مثال، اگر جدول 5 ستون داشته باشد:

```
<colgroup>
    <col span="2" style="background-color: lightblue">
    <col span="3" style="background-color: pink">
</colgroup>
```

مجموع ستون‌های تعریف‌شده برابر با 5 است:

\[ 2 + 3 = 5 \]

اگر تعداد ستون‌های تعریف‌شده کمتر از تعداد واقعی باشد، ستون‌های باقی‌مانده تحت تأثیر این تعریف‌ها قرار نمی‌گیرند.

### **10.4. تفاوت** `<col>` **با انتخابگرهای CSS**

برای طراحی ستون‌ها دو روش رایج داریم:

**روش اول: استفاده از** `<colgroup>` **و** `<col>`

```
<table>
    <colgroup>
        <col span="2" style="background-color: lightblue">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
    </tr>
</table>
```

**روش دوم: استفاده از انتخابگرهای CSS**

```
td:nth-child(even),
th:nth-child(even) {
    background-color: lightblue;
}
```

تفاوت مهم:

- `<colgroup>` و `<col>` برای تعریف ویژگی‌های مربوط به ستون‌ها در ساختار جدول مناسب هستند.
    
- انتخابگرهای CSS برای طراحی دقیق‌تر سلول‌ها، از جمله رنگ متن، فاصله داخلی، اندازه فونت و تراز متن کاربرد دارند.
    
- با `:nth-child()` می‌توان ستون‌ها را بر اساس موقعیت انتخاب کرد.
    
- با `<col>` می‌توان گروهی از ستون‌های متوالی را تعریف کرد.
    

### **10.5. نکته مهم درباره پس‌زمینه ستون‌ها**

وقتی برای یک ستون با `<col>` رنگ پس‌زمینه مشخص می‌کنیم، این پس‌زمینه در لایه زیر سلول‌های جدول قرار می‌گیرد.

بنابراین اگر خود سلول‌ها پس‌زمینه مشخص و غیرشفاف داشته باشند، ممکن است رنگ ستون دیده نشود.

مثال:

```
td {
    background-color: white;
}
```

در این حالت پس‌زمینه سفید سلول‌ها می‌تواند رنگ پس‌زمینه تعریف‌شده روی `<col>` را بپوشاند.

اگر می‌خواهیم رنگ ستون دیده شود، بهتر است برای سلول‌ها پس‌زمینه‌ای تعیین نکنیم یا از پس‌زمینه شفاف استفاده کنیم.

### **10.6. ترکیب** `<colgroup>` **با CSS**

می‌توانیم از `<colgroup>` برای تعریف ساختار ستون‌ها و از CSS برای طراحی سلول‌ها استفاده کنیم.

```
<table>
    <colgroup>
        <col span="1" style="background-color: #D6EEEE">
        <col span="2">
    </colgroup>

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
    </tbody>
</table>
```

```
table {
    width: 100%;
    border-collapse: collapse;
}

th,
td {
    padding: 12px;
    text-align: left;
}

thead {
    background-color: #333;
    color: white;
}

tbody tr {
    border-bottom: 1px solid #ddd;
}
```

در این مثال، ستون اول با `<col>` رنگ‌آمیزی شده و سایر ویژگی‌های ظاهری با CSS روی بخش‌های مختلف جدول اعمال شده‌اند.

## **11. اشتباهات رایج (Common Mistakes)**

### **11.1. قرار دادن** `<colgroup>` **در محل اشتباه**

ساختار نادرست:

```
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <colgroup>
        <col style="background-color: lightblue">
    </colgroup>
</table>
```

ساختار صحیح:

```
<table>
    <colgroup>
        <col style="background-color: lightblue">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
</table>
```

`<colgroup>` باید قبل از بخش‌های مربوط به ردیف‌های جدول قرار بگیرد و در صورت وجود `<caption>`، بعد از آن باشد.

### **11.2. استفاده از ویژگی‌های نامعتبر روی** `<col>`

کد زیر برای اعمال فاصله داخلی روی ستون‌ها کار نمی‌کند:

```
<col style="padding: 20px">
```

برای تعیین فاصله داخلی باید سلول‌ها را انتخاب کنیم:

```
th,
td {
    padding: 20px;
}
```

### **11.3. استفاده هم‌زمان از** `span` **و فرزندان** `<col>`

ساختار زیر صحیح نیست:

```
<colgroup span="2">
    <col style="background-color: lightblue">
</colgroup>
```

اگر از `span` روی `<colgroup>` استفاده می‌کنیم، نباید داخل آن `<col>` قرار دهیم.

### **11.4. اشتباه در شمارش ستون‌ها**

```
<colgroup>
    <col span="3" style="background-color: lightblue">
    <col span="2" style="background-color: pink">
</colgroup>
```

در این مثال، مجموعاً 5 ستون تعریف شده است.

اگر جدول 6 ستون داشته باشد، ستون ششم با این تعریف‌ها پوشش داده نمی‌شود.

### **11.5. استفاده از پس‌زمینه غیرشفاف برای سلول‌ها**

اگر برای `td` و `th` پس‌زمینه غیرشفاف تعیین کنیم، ممکن است رنگ تعریف‌شده روی `<col>` دیده نشود.

برای جلوگیری از این مشکل، باید نحوه لایه‌بندی پس‌زمینه‌ها را در نظر بگیریم.

## **12. نکات کلیدی (Key Notes)**

- `<colgroup>` برای گروه‌بندی تعریف ستون‌های جدول استفاده می‌شود.
    
- `<col>` برای مشخص کردن ویژگی‌های یک یا چند ستون استفاده می‌شود.
    
- `<colgroup>` باید داخل `<table>` و قبل از عناصر مربوط به ردیف‌ها قرار بگیرد.
    
- در صورت وجود `<caption>`، عنصر `<colgroup>` باید بعد از آن باشد.
    
- عنصر `<col>` یک عنصر خالی (Void Element) است و تگ بسته ندارد.
    
- ویژگی `span` مشخص می‌کند یک تعریف روی چند ستون متوالی اعمال شود.
    
- می‌توان داخل یک `<colgroup>` چند عنصر `<col>` تعریف کرد.
    
- برای طراحی ستون‌های انتهایی، می‌توان ابتدا ستون‌های قبلی را با `<col>` بدون استایل مشخص کرد.
    
- با `visibility: collapse` می‌توان ستون‌های جدول را مخفی کرد.
    
- ویژگی‌های اصلی CSS قابل اعمال روی `<col>` شامل `width`، `visibility`، `background` و `border` هستند.
    
- ویژگی‌هایی مانند `padding` و `text-align` باید روی سلول‌ها اعمال شوند.
    
- اگر سلول‌ها پس‌زمینه غیرشفاف داشته باشند، ممکن است پس‌زمینه ستون دیده نشود.
    
- `span` روی `<colgroup>` نباید همراه با فرزندان `<col>` استفاده شود.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی و توضیح|
|---|---|
|Column|ستون جدول|
|Column Group|گروه ستون‌ها|
|`<colgroup>`|عنصر گروه‌بندی ستون‌های جدول|
|`<col>`|عنصر تعریف ویژگی‌های ستون|
|`span`|تعداد ستون‌های تحت تأثیر یک تعریف|
|Column Styling|طراحی ظاهری ستون‌ها|
|Void Element|عنصر HTML بدون تگ بسته|
|`visibility`|کنترل وضعیت نمایش عنصر|
|`collapse`|مخفی کردن و جمع کردن فضای ستون یا ردیف|
|`width`|عرض ستون|
|`background`|پس‌زمینه ستون|
|`border`|حاشیه ستون|
|Table Structure|ساختار جدول|
|Table Caption|عنوان توضیحی جدول|
|Column Definition|تعریف مشخصات ستون|
|CSS Selector|انتخابگر CSS|
|Transparent Background|پس‌زمینه شفاف|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1**

جدولی با 4 ستون ایجاد کنید و با استفاده از `<colgroup>` و `<col>`، پس‌زمینه ستون اول را آبی کنید.

### **تمرین 2**

جدولی با 5 ستون ایجاد کنید. با استفاده از `span`، 3 ستون اول را با رنگ `#D6EEEE` مشخص کنید.

### **تمرین 3**

جدولی با 7 ستون ایجاد کنید:

- 5 ستون اول پس‌زمینه آبی داشته باشند.
    
- 2 ستون آخر پس‌زمینه صورتی داشته باشند.
    

### **تمرین 4**

جدولی با 6 ستون ایجاد کنید. فقط 2 ستون آخر آن را با استفاده از `<col>` طراحی کنید.

### **تمرین 5**

جدولی با 5 ستون ایجاد کنید و ستون پنجم را با `visibility: collapse` مخفی کنید.

### **تمرین 6**

با استفاده از `<col>`، عرض ستون‌های یک جدول را به‌ترتیب روی مقادیر زیر تنظیم کنید:

- ستون اول: `150px`
    
- ستون دوم: `100px`
    
- ستون سوم: `250px`
    

### **تمرین 7**

یک جدول با `<caption>` ایجاد کنید و `<colgroup>` را در محل صحیح آن قرار دهید.

### **تمرین 8**

یک جدول با 4 ستون طراحی کنید:

- ستون اول پس‌زمینه آبی داشته باشد.
    
- ستون دوم و سوم پس‌زمینه خاکستری داشته باشند.
    
- ستون چهارم پس‌زمینه صورتی داشته باشد.
    

### **تمرین 9**

یک جدول ایجاد کنید که در آن از `<colgroup>` برای رنگ‌آمیزی ستون اول استفاده شده باشد و با CSS ویژگی‌های `padding`، `text-align` و `border-bottom` را روی سلول‌ها اعمال کنید.

### **تمرین 10**

یک جدول برنامه هفتگی با 7 ستون طراحی کنید:

- 5 ستون اول مربوط به روزهای کاری باشند.
    
- 2 ستون آخر مربوط به تعطیلات باشند.
    
- ستون‌های روزهای کاری پس‌زمینه آبی روشن داشته باشند.
    
- ستون‌های تعطیلات پس‌زمینه صورتی داشته باشند.
    
- عنوان جدول با `<caption>` مشخص شود.
    
- ساختار جدول از `<thead>` و `<tbody>` استفاده کند.
    

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<table>
    <colgroup>
        <col style="background-color: lightblue">
    </colgroup>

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
</table>
```

### **پاسخ تمرین 2**

```
<table>
    <colgroup>
        <col span="3" style="background-color: #D6EEEE">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
        <th>Job</th>
        <th>Salary</th>
    </tr>
</table>
```

### **پاسخ تمرین 3**

```
<table>
    <colgroup>
        <col span="5" style="background-color: lightblue">
        <col span="2" style="background-color: pink">
    </colgroup>

    <tr>
        <th>MON</th>
        <th>TUE</th>
        <th>WED</th>
        <th>THU</th>
        <th>FRI</th>
        <th>SAT</th>
        <th>SUN</th>
    </tr>
</table>
```

### **پاسخ تمرین 4**

```
<table>
    <colgroup>
        <col span="4">
        <col span="2" style="background-color: pink">
    </colgroup>

    <tr>
        <th>A</th>
        <th>B</th>
        <th>C</th>
        <th>D</th>
        <th>E</th>
        <th>F</th>
    </tr>
</table>
```

### **پاسخ تمرین 5**

```
<table>
    <colgroup>
        <col span="4">
        <col style="visibility: collapse">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
        <th>Job</th>
        <th>Salary</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>USA</td>
        <td>Developer</td>
        <td>5000</td>
    </tr>
</table>
```

### **پاسخ تمرین 6**

```
<table>
    <colgroup>
        <col style="width: 150px">
        <col style="width: 100px">
        <col style="width: 250px">
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Job</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>Developer</td>
    </tr>
</table>
```

### **پاسخ تمرین 7**

```
<table>
    <caption>Student Information</caption>

    <colgroup>
        <col style="background-color: lightblue">
        <col>
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
    </tr>
</table>
```

### **پاسخ تمرین 8**

```
<table>
    <colgroup>
        <col style="background-color: lightblue">
        <col span="2" style="background-color: lightgray">
        <col style="background-color: pink">
    </colgroup>

    <tr>
        <th>A</th>
        <th>B</th>
        <th>C</th>
        <th>D</th>
    </tr>

    <tr>
        <td>1</td>
        <td>2</td>
        <td>3</td>
        <td>4</td>
    </tr>
</table>
```

### **پاسخ تمرین 9**

```
<table>
    <colgroup>
        <col style="background-color: lightblue">
        <col>
        <col>
    </colgroup>

    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Country</th>
    </tr>

    <tr>
        <td>Peter</td>
        <td>23</td>
        <td>USA</td>
    </tr>
</table>
```

```
th,
td {
    padding: 12px;
    text-align: center;
    border-bottom: 1px solid #ddd;
}
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Weekly Schedule</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 12px;
            text-align: center;
            border: 1px solid #ddd;
        }

        thead {
            background-color: #333;
            color: white;
        }
    </style>
</head>
<body>

    <table>
        <caption>Weekly Schedule</caption>

        <colgroup>
            <col span="5" style="background-color: #D6EEEE">
            <col span="2" style="background-color: pink">
        </colgroup>

        <thead>
            <tr>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
                <th>SAT</th>
                <th>SUN</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>HTML</td>
                <td>CSS</td>
                <td>JavaScript</td>
                <td>Git</td>
                <td>Practice</td>
                <td>Rest</td>
                <td>Rest</td>
            </tr>

            <tr>
                <td>Study</td>
                <td>Study</td>
                <td>Study</td>
                <td>Study</td>
                <td>Review</td>
                <td>Free</td>
                <td>Free</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

## **16. پروژه کوچک (Mini Project)**

### **طراحی جدول برنامه هفتگی با استفاده از** `<colgroup>`

یک صفحه HTML طراحی کنید که شامل جدول برنامه هفتگی باشد.

**الزامات پروژه:**

1. جدول باید 7 ستون برای روزهای هفته داشته باشد.
    
2. از `<caption>` برای عنوان جدول استفاده کنید.
    
3. از `<colgroup>` و `<col>` برای طراحی ستون‌ها استفاده کنید.
    
4. 5 ستون اول مربوط به روزهای کاری باشند.
    
5. 2 ستون آخر مربوط به روزهای تعطیل باشند.
    
6. برای روزهای کاری رنگ پس‌زمینه آبی روشن در نظر بگیرید.
    
7. برای روزهای تعطیل رنگ پس‌زمینه صورتی در نظر بگیرید.
    
8. از `<thead>` برای عنوان روزها استفاده کنید.
    
9. از `<tbody>` برای نمایش برنامه روزانه استفاده کنید.
    
10. با CSS برای سلول‌ها فاصله داخلی و حاشیه مناسب تعریف کنید.
    
11. جدول باید خوانا و ساختارمند باشد.
    

## **17. سؤالات مرور و مصاحبه (Interview & Review Questions)**

### **سؤالات مفهومی**

1. عنصر `<colgroup>` چه کاربردی دارد؟
    
2. عنصر `<col>` چه وظیفه‌ای انجام می‌دهد؟
    
3. تفاوت `<colgroup>` و `<col>` چیست؟
    
4. عنصر `<colgroup>` باید در کدام قسمت جدول قرار بگیرد؟
    
5. اگر جدول دارای `<caption>` باشد، `<colgroup>` باید کجا قرار بگیرد؟
    
6. آیا عنصر `<col>` به تگ بسته نیاز دارد؟
    
7. ویژگی `span` در `<col>` چه کاربردی دارد؟
    
8. چگونه می‌توان 3 ستون اول جدول را رنگ‌آمیزی کرد؟
    
9. چگونه می‌توان چند گروه ستون با رنگ‌های مختلف تعریف کرد؟
    
10. برای طراحی 2 ستون آخر جدول از چه روشی استفاده می‌کنیم؟
    
11. چگونه می‌توان ستون‌های جدول را مخفی کرد؟
    
12. تفاوت `visibility: hidden` و `visibility: collapse` چیست؟
    
13. چه ویژگی‌های CSS را می‌توان روی `<col>` اعمال کرد؟
    
14. آیا می‌توان `padding` را مستقیماً روی `<col>` اعمال کرد؟
    
15. چگونه می‌توان عرض ستون‌ها را با `<col>` مشخص کرد؟
    
16. آیا می‌توان چند عنصر `<col>` را داخل یک `<colgroup>` قرار داد؟
    
17. تفاوت `span` روی `<col>` و `span` روی `<colgroup>` چیست؟
    
18. چرا نباید `span` روی `<colgroup>` را همراه با عناصر `<col>` استفاده کنیم؟
    
19. تفاوت طراحی ستون با `<col>` و انتخابگر `:nth-child()` چیست؟
    
20. چرا ممکن است پس‌زمینه تعریف‌شده روی `<col>` دیده نشود؟
    

### **سؤالات کدنویسی**

21. کدی بنویسید که 2 ستون اول جدول را آبی کند.
    
22. چگونه می‌توان 3 ستون آخر جدول را صورتی کرد؟
    
23. یک جدول 7 ستونی بسازید که 5 ستون اول آن آبی و 2 ستون آخر آن صورتی باشند.
    
24. کدی بنویسید که ستون سوم جدول را با `visibility: collapse` مخفی کند.
    
25. یک جدول کامل با `<caption>`، `<colgroup>`، `<thead>` و `<tbody>` طراحی کنید.
    

## **18. خلاصه فصل (Summary)**

در این فصل با عناصر `<colgroup>` و `<col>` آشنا شدیم که برای گروه‌بندی و طراحی ستون‌های جدول HTML استفاده می‌شوند.

مهم‌ترین مفاهیم:

|مفهوم|کاربرد|
|---|---|
|`<colgroup>`|گروه‌بندی تعریف ستون‌ها|
|`<col>`|تعریف ویژگی‌های یک یا چند ستون|
|`span`|تعیین تعداد ستون‌های تحت تأثیر|
|`background`|تعیین پس‌زمینه ستون|
|`width`|تعیین عرض ستون|
|`visibility: collapse`|مخفی کردن و جمع کردن فضای ستون|
|`border`|تعیین حاشیه ستون|

با استفاده از این عناصر می‌توانیم بدون تعریف استایل جداگانه برای تک‌تک سلول‌ها، ستون‌های جدول را به‌صورت گروهی مدیریت کنیم.

---