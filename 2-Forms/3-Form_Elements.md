# **فصل 3: HTML Form Elements**

## **1. مقدمه**

در HTML، فرم‌ها (Forms) برای دریافت اطلاعات از کاربران استفاده می‌شوند. اما یک فرم فقط از فیلدهای ورودی تشکیل نشده است؛ بلکه مجموعه‌ای از عناصر مختلف دارد که هرکدام وظیفه مشخصی بر عهده دارند.

برای مثال، در یک فرم ثبت‌نام ممکن است به عناصر زیر نیاز داشته باشیم:

- فیلد ورود نام و نام خانوادگی
    
- فهرست کشویی برای انتخاب کشور
    
- کادر متنی برای توضیحات
    
- دکمه ارسال اطلاعات
    
- گروه‌بندی فیلدهای مرتبط
    
- نمایش نتیجه یک محاسبه
    

در این فصل با عناصر اصلی فرم در HTML آشنا می‌شویم.

## **2. عناصر اصلی فرم در HTML**

عنصر `<form>` می‌تواند شامل یک یا چند عنصر زیر باشد:

|عنصر|کاربرد|
|---|---|
|`<input>`|دریافت اطلاعات از طریق انواع فیلدهای ورودی|
|`<label>`|تعریف عنوان یا برچسب برای فیلد ورودی|
|`<select>`|ایجاد فهرست کشویی|
|`<textarea>`|دریافت متن چندخطی|
|`<button>`|ایجاد دکمه قابل کلیک|
|`<fieldset>`|گروه‌بندی عناصر مرتبط فرم|
|`<legend>`|تعریف عنوان برای یک گروه `fieldset`|
|`<datalist>`|ارائه فهرستی از گزینه‌های پیشنهادی برای ورودی|
|`<output>`|نمایش نتیجه یک محاسبه|
|`<option>`|تعریف یک گزینه در فهرست انتخاب|
|`<optgroup>`|گروه‌بندی گزینه‌های مرتبط در فهرست انتخاب|

در ادامه هرکدام را به‌صورت جداگانه بررسی می‌کنیم.

## **3. عنصر** `<input>`

عنصر `<input>` یکی از پرکاربردترین عناصر در فرم‌های HTML است.

این عنصر برای دریافت اطلاعات از کاربر استفاده می‌شود و ظاهر و عملکرد آن به مقدار ویژگی `type` بستگی دارد.

**Syntax:**

```
<input type="text" name="username">
```

در این مثال:

- `input`: عنصر ایجادکننده فیلد ورودی است.
    
- `type`: نوع فیلد را مشخص می‌کند.
    
- `text`: فیلد متنی ساده ایجاد می‌کند.
    
- `name`: نامی است که هنگام ارسال اطلاعات برای شناسایی مقدار فیلد استفاده می‌شود.
    

**مثال:**

```
<form>
    <label for="fname">First name:</label>
    <input type="text" id="fname" name="fname">
</form>
```

در این مثال یک فیلد برای دریافت نام کاربر ایجاد شده است.

### **انواع input**

عنصر `<input>` می‌تواند انواع مختلفی داشته باشد؛ مانند:

- `text`: دریافت متن ساده
    
- `password`: دریافت رمز عبور
    
- `email`: دریافت آدرس ایمیل
    
- `number`: دریافت عدد
    
- `radio`: انتخاب یک گزینه از میان چند گزینه
    
- `checkbox`: انتخاب یک یا چند گزینه
    
- `date`: انتخاب تاریخ
    
- `file`: انتخاب فایل
    
- `submit`: ارسال فرم
    

هرکدام از این نوع‌ها ویژگی‌ها و کاربردهای مخصوص خود را دارند که در فصل HTML Input Types به‌صورت کامل بررسی می‌شوند.

**نکته:** عنصر `<input>` یک عنصر خالی (Void Element) است و نیازی به تگ پایانی ندارد.

## **4. عنصر** `<label>`

عنصر `<label>` برای تعریف یک برچسب یا عنوان برای عناصر ورودی فرم استفاده می‌شود.

این عنصر به کاربر کمک می‌کند متوجه شود هر فیلد چه اطلاعاتی را دریافت می‌کند.

**Syntax:**

```
<label for="element-id">Label Text</label>
```

ویژگی `for` مشخص می‌کند این برچسب به کدام عنصر ورودی متصل است.

مقدار `for` باید با مقدار ویژگی `id` عنصر موردنظر یکسان باشد.

**مثال:**

```
<form>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">
</form>
```

در این مثال:

- مقدار `for` در عنصر `label` برابر با `username` است.
    
- مقدار `id` در عنصر `input` نیز برابر با `username` است.
    
- بنابراین این دو عنصر به یکدیگر متصل هستند.
    

### **مزایای استفاده از label**

استفاده از `<label>` چند مزیت مهم دارد:

**1. بهبود دسترس‌پذیری (Accessibility)**

ابزارهای صفحه‌خوان (Screen Readers) می‌توانند هنگام تمرکز کاربر روی فیلد ورودی، عنوان مرتبط با آن را برای کاربر بخوانند.

این موضوع برای افرادی که از فناوری‌های کمکی استفاده می‌کنند اهمیت زیادی دارد.

**2. افزایش محدوده قابل کلیک**

هنگامی که یک `label` به یک `checkbox` یا `radio button` متصل باشد، کاربر می‌تواند با کلیک روی متن برچسب نیز آن گزینه را انتخاب یا از حالت انتخاب خارج کند.

**مثال:**

```
<form>
    <input type="checkbox" id="terms" name="terms">
    <label for="terms">I accept the terms</label>
</form>
```

در این مثال کاربر می‌تواند به‌جای کلیک دقیق روی مربع Checkbox، روی متن `I accept the terms` کلیک کند.

### **روش دیگر اتصال label به input**

علاوه بر استفاده از ویژگی `for` و `id`، می‌توان عنصر ورودی را مستقیماً داخل `label` قرار داد.

```
<label>
    Username:
    <input type="text" name="username">
</label>
```

در این روش نیازی به استفاده از `for` و `id` برای اتصال این دو عنصر نیست.

**نکته:** بهتر است در پروژه‌ها از روش اتصال صریح با `for` و `id` استفاده کنید؛ زیرا ساختار واضح‌تری دارد و نگهداری آن آسان‌تر است.

## **5. عنصر** `<select>`

عنصر `<select>` برای ایجاد یک فهرست کشویی (Drop-down List) استفاده می‌شود.

کاربر می‌تواند از میان گزینه‌های موجود، یک یا چند گزینه را انتخاب کند.

**Syntax:**

```
<select name="country">
    <option value="iran">Iran</option>
    <option value="france">France</option>
    <option value="germany">Germany</option>
</select>
```

در این مثال یک فهرست کشویی با 3 گزینه ایجاد شده است.

### **عنصر** `<option>`

عنصر `<option>` برای تعریف گزینه‌های قابل انتخاب درون `<select>` استفاده می‌شود.

**Syntax:**

```
<option value="option-value">Option Text</option>
```

هر Option دارای دو بخش مهم است:

- `value`: مقداری که هنگام ارسال فرم به سرور ارسال می‌شود.
    
- متن داخلی عنصر: مقداری که کاربر در فهرست مشاهده می‌کند.
    

**مثال:**

```
<select name="country">
    <option value="ir">Iran</option>
    <option value="fr">France</option>
    <option value="de">Germany</option>
</select>
```

در این مثال:

- کاربر عبارت `France` را مشاهده می‌کند.
    
- مقدار `fr` هنگام ارسال فرم ارسال می‌شود.
    

این دو مقدار لزوماً نباید یکسان باشند.

### **انتخاب پیش‌فرض با selected**

به‌صورت پیش‌فرض، اولین گزینه فهرست انتخاب می‌شود.

برای تعیین یک گزینه به‌عنوان گزینه انتخاب‌شده اولیه، از ویژگی `selected` استفاده می‌کنیم.

**مثال:**

```
<select name="car">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat" selected>Fiat</option>
    <option value="audi">Audi</option>
</select>
```

در این مثال گزینه `Fiat` هنگام بارگذاری صفحه به‌صورت پیش‌فرض انتخاب شده است.

**نکته:** ویژگی `selected` یک ویژگی بولی (Boolean Attribute) است؛ بنابراین نیازی به مقداردهی مانند `selected="true"` ندارد.

### **تعیین تعداد گزینه‌های قابل مشاهده با size**

ویژگی `size` تعداد گزینه‌هایی را مشخص می‌کند که به‌صورت هم‌زمان در فهرست قابل مشاهده هستند.

**Syntax:**

```
<select name="cars" size="3">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
</select>
```

در این مثال مقدار `size="3"` تعیین می‌کند که 3 گزینه به‌صورت هم‌زمان نمایش داده شوند.

**نکته:** استفاده از `size` می‌تواند ظاهر فهرست را از یک منوی کشویی معمولی به یک فهرست چندردیفه تبدیل کند.

### **امکان انتخاب چند گزینه با multiple**

به‌صورت پیش‌فرض، کاربر در یک `<select>` معمولی فقط می‌تواند یک گزینه را انتخاب کند.

برای فعال‌کردن امکان انتخاب چند گزینه، از ویژگی `multiple` استفاده می‌کنیم.

**Syntax:**

```
<select name="cars" multiple>
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
</select>
```

در این مثال کاربر می‌تواند چند خودرو را به‌صورت هم‌زمان انتخاب کند.

معمولاً برای نمایش مناسب‌تر گزینه‌ها، ویژگی `size` نیز در کنار `multiple` استفاده می‌شود.

```
<select name="cars" size="4" multiple>
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
</select>
```

**نکته:** روش انتخاب چند گزینه در مرورگرها و سیستم‌عامل‌های مختلف ممکن است متفاوت باشد. معمولاً کاربران می‌توانند با استفاده از کلیدهای `Ctrl` یا `Command` چند گزینه را انتخاب کنند.

## **6. عنصر** `<textarea>`

عنصر `<textarea>` برای دریافت متن چندخطی (Multiline Text Input) استفاده می‌شود.

برخلاف `input` که معمولاً برای دریافت اطلاعات کوتاه استفاده می‌شود، `textarea` برای دریافت متن‌های طولانی‌تر مناسب است.

برای مثال:

- توضیحات کاربران
    
- پیام‌ها
    
- نظرات
    
- آدرس‌های طولانی
    
- شرح مشکلات
    

**Syntax:**

```
<textarea name="message" rows="5" cols="30"></textarea>
```

### **ویژگی rows**

ویژگی `rows` تعداد خطوط قابل مشاهده در ناحیه متنی را مشخص می‌کند.

```
<textarea name="message" rows="5"></textarea>
```

در این مثال ناحیه متنی دارای ارتفاعی معادل 5 خط قابل مشاهده است.

### **ویژگی cols**

ویژگی `cols` عرض ناحیه متنی را بر اساس تعداد تقریبی کاراکترها مشخص می‌کند.

```
<textarea name="message" cols="40"></textarea>
```

در این مثال عرض ناحیه متنی برای نمایش تقریبی 40 کاراکتر در هر خط تنظیم شده است.

### **استفاده از CSS برای تعیین اندازه textarea**

علاوه بر `rows` و `cols`، می‌توان با CSS اندازه ناحیه متنی را مشخص کرد.

```
<textarea
    name="message"
    style="width: 300px; height: 150px;">
</textarea>
```

در این مثال:

- `width`: عرض ناحیه متنی را مشخص می‌کند.
    
- `height`: ارتفاع ناحیه متنی را مشخص می‌کند.
    

### **قرار دادن متن پیش‌فرض داخل textarea**

برخلاف عنصر `input` که برای مقدار اولیه از ویژگی `value` استفاده می‌کند، متن اولیه `textarea` داخل تگ باز و بسته آن قرار می‌گیرد.

**مثال:**

```
<textarea name="message" rows="5" cols="30">
Write your message here.
</textarea>
```

متن `Write your message here.` هنگام بارگذاری صفحه داخل ناحیه متنی نمایش داده می‌شود و کاربر می‌تواند آن را ویرایش کند.

**نکته:** اگر هدف نمایش یک راهنمای کم‌رنگ است که پس از شروع تایپ ناپدید شود، باید از ویژگی `placeholder` استفاده کنید.

```
<textarea
    name="message"
    placeholder="Write your message here..."
    rows="5"
    cols="30">
</textarea>
```

## **7. عنصر** `<button>`

عنصر `<button>` برای ایجاد یک دکمه قابل کلیک در صفحه استفاده می‌شود.

این عنصر می‌تواند برای ارسال فرم، اجرای عملیات یا انجام تعاملات مختلف استفاده شود.

**Syntax:**

```
<button type="button">Click Me</button>
```

### **انواع دکمه‌ها**

ویژگی `type` عملکرد دکمه را مشخص می‌کند.

**1. type="button"**

یک دکمه معمولی ایجاد می‌کند که به‌صورت پیش‌فرض فرم را ارسال نمی‌کند.

```
<button type="button">Click Me</button>
```

این نوع دکمه معمولاً برای اجرای عملیات JavaScript استفاده می‌شود.

**2. type="submit"**

با کلیک روی آن، فرم ارسال می‌شود.

```
<form action="/submit">
    <input type="text" name="username">
    <button type="submit">Submit</button>
</form>
```

**3. type="reset"**

مقادیر فیلدهای فرم را به مقادیر اولیه خود بازمی‌گرداند.

```
<form>
    <input type="text" name="username" value="John">
    <button type="reset">Reset</button>
</form>
```

### **اجرای JavaScript با button**

می‌توان با استفاده از ویژگی رویدادی `onclick` هنگام کلیک روی دکمه یک عملیات JavaScript اجرا کرد.

```
<button type="button" onclick="alert('Hello World!')">
    Click Me!
</button>
```

در این مثال، با کلیک روی دکمه یک پیام هشدار نمایش داده می‌شود.

### **چرا باید همیشه type را مشخص کنیم؟**

بهتر است همیشه ویژگی `type` را برای عنصر `<button>` مشخص کنید.

دلیل این موضوع این است که اگر یک دکمه داخل فرم قرار داشته باشد و نوع آن مشخص نشده باشد، به‌طور پیش‌فرض معمولاً مانند یک دکمه ارسال فرم عمل می‌کند.

بنابراین ممکن است یک دکمه که فقط قرار بوده عملیات JavaScript انجام دهد، ناخواسته فرم را ارسال کند.

**نکته مهم:**

```
<button type="button">Normal Button</button>
<button type="submit">Submit Form</button>
<button type="reset">Reset Form</button>
```

## **8. عناصر** `<fieldset>` **و** `<legend>`

این دو عنصر برای گروه‌بندی و سازمان‌دهی فیلدهای مرتبط در یک فرم استفاده می‌شوند.

### **عنصر fieldset**

عنصر `<fieldset>` برای گروه‌بندی عناصر مرتبط یک فرم استفاده می‌شود.

برای مثال، در یک فرم ثبت‌نام می‌توان اطلاعات شخصی کاربر را در یک گروه جداگانه قرار داد.

**Syntax:**

```
<fieldset>
    <!-- Form Elements -->
</fieldset>
```

### **عنصر legend**

عنصر `<legend>` برای تعریف عنوان یا توضیح یک گروه `fieldset` استفاده می‌شود.

این عنصر معمولاً به‌عنوان عنوان گروه در بالای کادر آن نمایش داده می‌شود.

**Syntax:**

```
<fieldset>
    <legend>Personal Information</legend>

    <!-- Form Elements -->
</fieldset>
```

### **مثال کامل**

```
<form action="/submit" method="post">

    <fieldset>
        <legend>Personal Information</legend>

        <label for="fname">First Name:</label>
        <input
            type="text"
            id="fname"
            name="fname"
            value="John">

        <br><br>

        <label for="lname">Last Name:</label>
        <input
            type="text"
            id="lname"
            name="lname"
            value="Doe">

        <br><br>

        <input type="submit" value="Submit">
    </fieldset>

</form>
```

در این مثال:

- `<fieldset>` فیلدهای مربوط به اطلاعات شخصی را در یک گروه قرار می‌دهد.
    
- `<legend>` عنوان گروه را مشخص می‌کند.
    
- دو عنصر `input` برای دریافت نام و نام خانوادگی استفاده شده‌اند.
    
- دکمه Submit برای ارسال فرم قرار گرفته است.
    

### **مزایای fieldset و legend**

- سازمان‌دهی بهتر فرم‌های طولانی
    
- مشخص‌شدن ارتباط میان فیلدهای مرتبط
    
- بهبود تجربه کاربری
    
- کمک به ابزارهای دسترس‌پذیری برای درک ساختار فرم
    

**نکته:** استفاده از `fieldset` و `legend` به‌خصوص در فرم‌هایی که بخش‌های مختلفی مانند اطلاعات شخصی، اطلاعات تماس و اطلاعات حساب کاربری دارند، بسیار مفید است.

## **9. عنصر** `<datalist>`

عنصر `<datalist>` برای تعریف فهرستی از گزینه‌های از پیش تعیین‌شده (Predefined Options) برای یک عنصر `input` استفاده می‌شود.

این گزینه‌ها هنگام واردکردن اطلاعات توسط کاربر به‌عنوان پیشنهاد نمایش داده می‌شوند.

تفاوت مهم `datalist` با `select` این است که در `datalist` کاربر همچنان می‌تواند مقداری غیر از گزینه‌های پیشنهادی وارد کند.

### **Syntax**

```
<input list="browsers">

<datalist id="browsers">
    <option value="Edge">
    <option value="Firefox">
    <option value="Chrome">
    <option value="Opera">
    <option value="Safari">
</datalist>
```

### **نحوه اتصال input به datalist**

برای اتصال این دو عنصر باید از ویژگی‌های `list` و `id` استفاده کنیم.

- ویژگی `list` در عنصر `input` باید به `id` عنصر `datalist` اشاره کند.
    
- مقدار `id` در `datalist` و مقدار `list` در `input` باید یکسان باشند.
    

در مثال بالا:

```
<input list="browsers">
```

و:

```
<datalist id="browsers">
```

هر دو از مقدار `browsers` استفاده می‌کنند.

### **مثال کامل**

```
<form action="/submit" method="get">

    <label for="browser">Choose your browser:</label>

    <input
        type="text"
        id="browser"
        name="browser"
        list="browsers">

    <datalist id="browsers">
        <option value="Edge">
        <option value="Firefox">
        <option value="Chrome">
        <option value="Opera">
        <option value="Safari">
    </datalist>

    <button type="submit">Submit</button>

</form>
```

در این مثال:

- کاربر می‌تواند نام مرورگر را وارد کند.
    
- هنگام تایپ، گزینه‌های پیشنهادی نمایش داده می‌شوند.
    
- کاربر می‌تواند یکی از گزینه‌ها را انتخاب کند یا مقدار دیگری وارد کند.
    

### **تفاوت select و datalist**

|ویژگی|select|datalist|
|---|---|---|
|نمایش گزینه‌ها|فهرست انتخاب|پیشنهاد هنگام ورود اطلاعات|
|امکان ورود مقدار دلخواه|به‌صورت پیش‌فرض خیر|بله|
|نیاز به input|خیر|بله|
|عنصر تعریف گزینه‌ها|option|option|
|اتصال به input|ندارد|با list و id|

**نکته:** گزینه‌های `datalist` پیشنهاد هستند، نه محدودیت قطعی برای ورودی کاربر. اگر لازم است فقط مقادیر مشخصی پذیرفته شوند، باید از روش اعتبارسنجی مناسب استفاده کنید.

## **10. عنصر** `<output>`

عنصر `<output>` برای نمایش نتیجه یک محاسبه یا عملیات استفاده می‌شود.

این محاسبه می‌تواند با استفاده از JavaScript یا رویدادهای فرم انجام شود.

برای مثال:

- جمع دو عدد
    
- نمایش نتیجه یک محاسبه
    
- نمایش مقدار حاصل از تغییر یک کنترل ورودی
    

### **Syntax**

```
<output name="result"></output>
```

### **ویژگی‌های مهم output**

|ویژگی|کاربرد|
|---|---|
|`name`|تعیین نام عنصر output|
|`for`|مشخص‌کردن شناسه یا شناسه‌های عناصر ورودی مرتبط با نتیجه|

ویژگی `for` می‌تواند چند شناسه را با فاصله از یکدیگر دریافت کند.

### **مثال: جمع دو عدد**

```
<form
    oninput="result.value = Number(a.value) + Number(b.value)">

    <input
        type="number"
        id="a"
        name="a"
        value="50">

    +

    <input
        type="number"
        id="b"
        name="b"
        value="50">

    =

    <output
        name="result"
        for="a b">
    </output>

</form>
```

در این مثال:

- دو فیلد عددی برای دریافت اعداد داریم.
    
- رویداد `oninput` هنگام تغییر مقدار ورودی اجرا می‌شود.
    
- مقدار دو فیلد با استفاده از JavaScript جمع می‌شود.
    
- نتیجه در عنصر `<output>` نمایش داده می‌شود.
    

اگر کاربر مقدار یکی از ورودی‌ها را تغییر دهد، نتیجه نیز به‌روزرسانی می‌شود.

### **تفاوت output و input**

|ویژگی|input|output|
|---|---|---|
|هدف اصلی|دریافت اطلاعات|نمایش نتیجه|
|قابل ویرایش توسط کاربر|بله|به‌صورت مستقیم خیر|
|کاربرد|دریافت مقدار ورودی|نمایش مقدار محاسبه‌شده|
|استفاده در فرم|بسیار رایج|برای نمایش نتایج|

**نکته:** عنصر `output` برای نمایش نتیجه است و نباید آن را با یک فیلد ورودی قابل ویرایش اشتباه بگیریم.

## **11. عنصر** `<optgroup>`

عنصر `<optgroup>` برای گروه‌بندی گزینه‌های مرتبط در یک فهرست کشویی `<select>` استفاده می‌شود.

این عنصر به‌خصوص زمانی مفید است که تعداد گزینه‌های فهرست زیاد باشد و بخواهیم آن‌ها را بر اساس دسته‌بندی مشخصی سازمان‌دهی کنیم.

**Syntax:**

```
<select name="car">

    <optgroup label="German Cars">
        <option value="bmw">BMW</option>
        <option value="audi">Audi</option>
    </optgroup>

    <optgroup label="Japanese Cars">
        <option value="toyota">Toyota</option>
        <option value="honda">Honda</option>
    </optgroup>

</select>
```

در این مثال:

- گزینه‌های BMW و Audi در گروه German Cars قرار دارند.
    
- گزینه‌های Toyota و Honda در گروه Japanese Cars قرار دارند.
    
- ویژگی `label` عنوان گروه را مشخص می‌کند.
    

### **ویژگی disabled**

می‌توان با استفاده از ویژگی `disabled` یک گروه از گزینه‌ها را غیرفعال کرد.

```
<select name="car">

    <optgroup label="Available Cars">
        <option value="bmw">BMW</option>
        <option value="audi">Audi</option>
    </optgroup>

    <optgroup label="Unavailable Cars" disabled>
        <option value="toyota">Toyota</option>
        <option value="honda">Honda</option>
    </optgroup>

</select>
```

در این مثال گزینه‌های گروه `Unavailable Cars` قابل انتخاب نیستند.

## **12. تفاوت عناصر مهم فرم**

برای درک بهتر کاربرد هر عنصر، جدول زیر را بررسی کنید:

|عنصر|کاربرد اصلی|مثال استفاده|
|---|---|---|
|`input`|دریافت اطلاعات|نام، ایمیل، رمز عبور|
|`label`|عنوان‌گذاری فیلد|Username|
|`select`|انتخاب از فهرست|انتخاب کشور|
|`option`|تعریف گزینه|Iran|
|`optgroup`|گروه‌بندی گزینه‌ها|کشورهای آسیایی|
|`textarea`|دریافت متن چندخطی|توضیحات|
|`button`|ایجاد دکمه|ارسال فرم|
|`fieldset`|گروه‌بندی فیلدها|اطلاعات شخصی|
|`legend`|عنوان گروه|Personal Information|
|`datalist`|پیشنهاد گزینه‌ها|پیشنهاد مرورگر|
|`output`|نمایش نتیجه|نتیجه جمع دو عدد|

## **13. قوانین و نکات مهم**

در هنگام استفاده از عناصر فرم به نکات زیر توجه کنید:

- برای هر فیلد ورودی، در صورت نیاز به عنوان قابل فهم از `label` استفاده کنید.
    
- مقدار `for` در `label` باید با `id` عنصر ورودی مرتبط یکسان باشد.
    
- ویژگی `name` برای ارسال مقدار فیلد در فرم اهمیت دارد.
    
- عنصر `select` برای انتخاب از میان گزینه‌های مشخص مناسب است.
    
- عنصر `datalist` برای ارائه پیشنهادهای قابل انتخاب مناسب است.
    
- برای تعیین گزینه پیش‌فرض در `select` از `selected` استفاده کنید.
    
- برای نمایش هم‌زمان چند گزینه در `select` از `size` استفاده کنید.
    
- برای امکان انتخاب چند گزینه از `multiple` استفاده کنید.
    
- برای دریافت متن چندخطی از `textarea` استفاده کنید.
    
- برای گروه‌بندی عناصر مرتبط از `fieldset` استفاده کنید.
    
- برای عنوان‌گذاری گروه `fieldset` از `legend` استفاده کنید.
    
- برای نمایش نتیجه محاسبات از `output` استفاده کنید.
    
- برای مشخص‌کردن نوع دکمه از ویژگی `type` استفاده کنید.
    
- بهتر است همیشه نوع دکمه را به‌صورت صریح مشخص کنید.
    

## **14. اشتباهات رایج**

### **اشتباه 1: یکسان نبودن for و id**

کد اشتباه:

```
<label for="username">Username:</label>
<input type="text" id="user">
```

در این مثال مقدار `for` با مقدار `id` یکسان نیست؛ بنابراین ارتباط مورد انتظار برقرار نمی‌شود.

کد صحیح:

```
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

### **اشتباه 2: استفاده از datalist بدون اتصال به input**

کد اشتباه:

```
<input type="text">

<datalist id="countries">
    <option value="Iran">
    <option value="France">
</datalist>
```

در این مثال ویژگی `list` برای اتصال input به datalist تعریف نشده است.

کد صحیح:

```
<input type="text" list="countries">

<datalist id="countries">
    <option value="Iran">
    <option value="France">
</datalist>
```

### **اشتباه 3: استفاده از value برای متن اولیه textarea**

کد اشتباه:

```
<textarea name="message" value="Hello"></textarea>
```

برای تعیین متن اولیه `textarea` باید متن را داخل عنصر قرار دهیم.

کد صحیح:

```
<textarea name="message">Hello</textarea>
```

### **اشتباه 4: مشخص نکردن نوع button**

کد نامناسب:

```
<form>
    <button>Click Me</button>
</form>
```

بهتر است نوع دکمه مشخص شود.

کد صحیح:

```
<form>
    <button type="button">Click Me</button>
</form>
```

### **اشتباه 5: فراموش کردن name در عناصر ورودی**

```
<input type="text" id="username">
```

این عنصر می‌تواند اطلاعات دریافت کند، اما بدون `name` مقدار آن به‌عنوان یک فیلد معمولی در ارسال فرم شرکت نمی‌کند.

نسخه بهتر:

```
<input
    type="text"
    id="username"
    name="username">
```

## **15. مثال جامع: ساخت فرم ثبت‌نام**

در این مثال از چندین عنصر معرفی‌شده در این فصل استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration Form</title>
</head>

<body>

    <h1>Registration Form</h1>

    <form action="/register" method="post">

        <fieldset>

            <legend>Personal Information</legend>

            <label for="fname">First Name:</label>
            <input
                type="text"
                id="fname"
                name="fname"
                required>

            <br><br>

            <label for="lname">Last Name:</label>
            <input
                type="text"
                id="lname"
                name="lname"
                required>

            <br><br>

            <label for="email">Email:</label>
            <input
                type="email"
                id="email"
                name="email"
                required>

        </fieldset>

        <br>

        <fieldset>

            <legend>Additional Information</legend>

            <label for="country">Country:</label>

            <select id="country" name="country">
                <option value="ir">Iran</option>
                <option value="fr">France</option>
                <option value="de">Germany</option>
            </select>

            <br><br>

            <label for="browser">Favorite Browser:</label>

            <input
                type="text"
                id="browser"
                name="browser"
                list="browsers">

            <datalist id="browsers">
                <option value="Chrome">
                <option value="Firefox">
                <option value="Edge">
                <option value="Safari">
            </datalist>

            <br><br>

            <label for="message">About Me:</label>

            <br>

            <textarea
                id="message"
                name="message"
                rows="5"
                cols="30"
                placeholder="Write something about yourself...">
            </textarea>

        </fieldset>

        <br>

        <button type="submit">Register</button>
        <button type="reset">Reset</button>

    </form>

</body>

</html>
```

### **بررسی مثال**

در این فرم از عناصر زیر استفاده شده است:

- `form`: ایجاد فرم اصلی
    
- `fieldset`: گروه‌بندی اطلاعات شخصی و اطلاعات تکمیلی
    
- `legend`: تعیین عنوان گروه‌ها
    
- `label`: تعریف عنوان فیلدها
    
- `input`: دریافت نام، نام خانوادگی، ایمیل و مرورگر
    
- `select`: انتخاب کشور
    
- `option`: تعریف گزینه‌های کشور
    
- `datalist`: ارائه پیشنهاد برای مرورگر
    
- `textarea`: دریافت توضیحات
    
- `button`: ایجاد دکمه‌های ارسال و بازنشانی
    

## **16. نکات تکمیلی**

### **16.1. تفاوت عناصر ورودی و عناصر ساختاری فرم**

تمام عناصر داخل فرم وظیفه دریافت مستقیم اطلاعات را ندارند.

برای مثال:

- `input` و `textarea` برای دریافت اطلاعات استفاده می‌شوند.
    
- `select` برای انتخاب گزینه‌ها استفاده می‌شود.
    
- `label` برای توضیح فیلدها استفاده می‌شود.
    
- `fieldset` و `legend` برای سازمان‌دهی فرم استفاده می‌شوند.
    
- `output` برای نمایش نتیجه استفاده می‌شود.
    

بنابراین باید توجه داشته باشیم که عناصر فرم فقط محدود به فیلدهای ورودی نیستند.

### **16.2. تفاوت value و متن نمایشی option**

در عنصر `option` می‌توان مقدار ارسالی و متن نمایشی متفاوتی تعریف کرد.

```
<select name="language">
    <option value="fa">Persian</option>
    <option value="en">English</option>
    <option value="fr">French</option>
</select>
```

در این مثال، کاربر عبارت `Persian` را مشاهده می‌کند؛ اما مقدار `fa` برای ارسال استفاده می‌شود.

### **16.3. ارتباط HTML و JavaScript در فرم‌ها**

HTML مسئول ساختار و تعریف عناصر فرم است؛ اما برای انجام محاسبات، واکنش به رویدادها و تغییر پویای اطلاعات می‌توان از JavaScript استفاده کرد.

برای مثال، عنصر `output` به‌تنهایی عملیات جمع را انجام نمی‌دهد؛ بلکه نتیجه‌ای را نمایش می‌دهد که توسط JavaScript محاسبه شده است.

## **17. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Form|فرم|
|Form Element|عنصر فرم|
|Input|ورودی|
|Label|برچسب|
|Drop-down List|فهرست کشویی|
|Option|گزینه|
|Select|انتخاب|
|Textarea|ناحیه متنی|
|Multiline|چندخطی|
|Button|دکمه|
|Fieldset|گروه فیلدها|
|Legend|عنوان گروه|
|Datalist|فهرست پیشنهادها|
|Output|خروجی|
|Optgroup|گروه گزینه‌ها|
|Predefined Options|گزینه‌های از پیش تعریف‌شده|
|Selected|انتخاب‌شده|
|Multiple Selection|انتخاب چندگانه|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Default Value|مقدار پیش‌فرض|
|Calculation|محاسبه|
|Event|رویداد|

## **18. تمرین‌ها**

### **تمرین 1: ساخت فهرست کشویی**

یک فرم بسازید که شامل فهرست کشویی برای انتخاب کشور باشد.

شرایط:

- از `select` استفاده کنید.
    
- حداقل 4 گزینه تعریف کنید.
    
- گزینه France به‌صورت پیش‌فرض انتخاب شده باشد.
    
- مقدار `name` برابر با `country` باشد.
    

### **تمرین 2: ساخت textarea**

یک فرم طراحی کنید که از کاربر بخواهد توضیحات خود را وارد کند.

شرایط:

- از `textarea` استفاده کنید.
    
- تعداد خطوط قابل مشاهده 6 باشد.
    
- عرض آن با CSS برابر با `300px` باشد.
    
- یک `label` مناسب داشته باشد.
    

### **تمرین 3: ساخت datalist**

یک فیلد ورودی برای انتخاب مرورگر ایجاد کنید.

شرایط:

- از `input` استفاده کنید.
    
- یک `datalist` با حداقل 5 گزینه بسازید.
    
- ارتباط میان آن‌ها را با `list` و `id` برقرار کنید.
    

### **تمرین 4: گروه‌بندی اطلاعات**

یک فرم اطلاعات شخصی ایجاد کنید.

شرایط:

- از `fieldset` و `legend` استفاده کنید.
    
- فیلد نام و نام خانوادگی داشته باشید.
    
- برای هر فیلد یک `label` مناسب تعریف کنید.
    
- یک دکمه Submit داشته باشید.
    

### **تمرین 5: محاسبه با output**

فرمی بسازید که دو عدد از کاربر دریافت کند و مجموع آن‌ها را در `output` نمایش دهد.

شرایط:

- از دو `input type="number"` استفاده کنید.
    
- از `output` برای نمایش نتیجه استفاده کنید.
    
- با تغییر هر ورودی، نتیجه به‌روزرسانی شود.
    

## **19. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<form>

    <label for="country">Choose a Country:</label>

    <select id="country" name="country">

        <option value="ir">Iran</option>
        <option value="fr" selected>France</option>
        <option value="de">Germany</option>
        <option value="it">Italy</option>

    </select>

</form>
```

### **پاسخ تمرین 2**

```
<form>

    <label for="description">Description:</label>

    <br>

    <textarea
        id="description"
        name="description"
        rows="6"
        style="width: 300px;">
    </textarea>

</form>
```

### **پاسخ تمرین 3**

```
<form>

    <label for="browser">Choose a Browser:</label>

    <input
        type="text"
        id="browser"
        name="browser"
        list="browsers">

    <datalist id="browsers">
        <option value="Chrome">
        <option value="Firefox">
        <option value="Edge">
        <option value="Safari">
        <option value="Opera">
    </datalist>

</form>
```

### **پاسخ تمرین 4**

```
<form action="/submit" method="post">

    <fieldset>

        <legend>Personal Information</legend>

        <label for="fname">First Name:</label>
        <input type="text" id="fname" name="fname">

        <br><br>

        <label for="lname">Last Name:</label>
        <input type="text" id="lname" name="lname">

        <br><br>

        <button type="submit">Submit</button>

    </fieldset>

</form>
```

### **پاسخ تمرین 5**

```
<form
    oninput="result.value = Number(a.value) + Number(b.value)">

    <label for="a">First Number:</label>
    <input type="number" id="a" name="a" value="0">

    <br><br>

    <label for="b">Second Number:</label>
    <input type="number" id="b" name="b" value="0">

    <br><br>

    <label>Result:</label>

    <output name="result" for="a b">0</output>

</form>
```

## **20. Mini Project: طراحی فرم دریافت اطلاعات کاربر**

در این پروژه یک فرم نسبتاً کامل طراحی می‌کنیم که از کاربر اطلاعات مختلفی دریافت کند.

**امکانات پروژه:**

- دریافت نام و نام خانوادگی
    
- دریافت ایمیل
    
- انتخاب کشور
    
- انتخاب سطح مهارت
    
- انتخاب مرورگر با پیشنهادهای datalist
    
- دریافت توضیحات
    
- گروه‌بندی اطلاعات
    
- دکمه ارسال و بازنشانی
    

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Information Form</title>
</head>

<body>

    <h1>User Information Form</h1>

    <form action="/submit" method="post">

        <fieldset>

            <legend>Personal Information</legend>

            <label for="fname">First Name:</label>
            <input
                type="text"
                id="fname"
                name="fname"
                required>

            <br><br>

            <label for="lname">Last Name:</label>
            <input
                type="text"
                id="lname"
                name="lname"
                required>

            <br><br>

            <label for="email">Email:</label>
            <input
                type="email"
                id="email"
                name="email"
                required>

        </fieldset>

        <br>

        <fieldset>

            <legend>Preferences</legend>

            <label for="country">Country:</label>

            <select id="country" name="country">
                <option value="ir">Iran</option>
                <option value="fr">France</option>
                <option value="de">Germany</option>
                <option value="it">Italy</option>
            </select>

            <br><br>

            <label for="level">Skill Level:</label>

            <select id="level" name="level">

                <option value="beginner">Beginner</option>
                <option value="intermediate">Intermediate</option>
                <option value="advanced">Advanced</option>

            </select>

            <br><br>

            <label for="browser">Favorite Browser:</label>

            <input
                type="text"
                id="browser"
                name="browser"
                list="browsers">

            <datalist id="browsers">
                <option value="Chrome">
                <option value="Firefox">
                <option value="Edge">
                <option value="Safari">
                <option value="Opera">
            </datalist>

        </fieldset>

        <br>

        <fieldset>

            <legend>Additional Information</legend>

            <label for="about">About Me:</label>

            <br>

            <textarea
                id="about"
                name="about"
                rows="6"
                cols="40"
                placeholder="Write something about yourself...">
            </textarea>

        </fieldset>

        <br>

        <button type="submit">Submit Information</button>

        <button type="reset">Reset Form</button>

    </form>

</body>

</html>
```

**نکته:** این پروژه ساختار سمت کاربر (Frontend) فرم را پیاده‌سازی می‌کند. برای دریافت و ذخیره واقعی اطلاعات، به یک Backend نیاز دارید که مسیر `/submit` را پردازش کند.

## **21. سوالات ارزیابی**

1. کاربرد اصلی عنصر `<input>` چیست؟
    
2. تفاوت ویژگی‌های `for` و `id` در اتصال label به input چیست؟
    
3. چرا استفاده از `label` باعث بهبود Accessibility می‌شود؟
    
4. عنصر `<select>` چه کاربردی دارد؟
    
5. وظیفه عنصر `<option>` چیست؟
    
6. چگونه یک گزینه را به‌صورت پیش‌فرض انتخاب می‌کنیم؟
    
7. ویژگی `size` در select چه کاری انجام می‌دهد؟
    
8. برای انتخاب چند گزینه در select از چه ویژگی‌ای استفاده می‌شود؟
    
9. تفاوت `textarea` و `input type="text"` چیست؟
    
10. چرا بهتر است همیشه ویژگی `type` را برای button مشخص کنیم؟
    
11. تفاوت `fieldset` و `legend` چیست؟
    
12. چگونه یک input را به datalist متصل می‌کنیم؟
    
13. تفاوت اصلی datalist و select چیست؟
    
14. عنصر `output` چه کاربردی دارد؟
    
15. عنصر `optgroup` چه وظیفه‌ای دارد؟
    

## **22. جمع‌بندی**

در این فصل با عناصر اصلی فرم در HTML آشنا شدیم و یاد گرفتیم که هر عنصر چه نقشی در ساخت یک فرم دارد.

مهم‌ترین مواردی که باید به خاطر داشته باشید:

- `input` برای دریافت انواع اطلاعات استفاده می‌شود.
    
- `label` برای عنوان‌گذاری و بهبود دسترس‌پذیری فیلدها کاربرد دارد.
    
- `select` و `option` برای ساخت فهرست‌های انتخابی استفاده می‌شوند.
    
- `textarea` برای دریافت متن‌های چندخطی مناسب است.
    
- `button` برای ایجاد دکمه‌های قابل کلیک استفاده می‌شود.
    
- `fieldset` و `legend` ساختار و گروه‌بندی فرم را بهبود می‌دهند.
    
- `datalist` گزینه‌های پیشنهادی را هنگام ورود اطلاعات نمایش می‌دهد.
    
- `output` برای نمایش نتایج محاسبات استفاده می‌شود.
    
- `optgroup` گزینه‌های مرتبط را در فهرست کشویی دسته‌بندی می‌کند.
    

با تسلط بر این عناصر، می‌توانید ساختار فرم‌های ساده و پیچیده را در HTML ایجاد کنید.

--> پایان فصل 3 مبحث HTML Form Elements