# **فصل 4: HTML Input Types**

## **1. مقدمه**

عنصر `<input>` یکی از مهم‌ترین عناصر در فرم‌های HTML است. این عنصر برای دریافت اطلاعات از کاربران استفاده می‌شود؛ اما نوع اطلاعاتی که دریافت می‌کند به ویژگی `type` بستگی دارد.

با تغییر مقدار `type` می‌توان انواع مختلفی از فیلدهای ورودی ایجاد کرد؛ مانند:

- فیلد متنی برای دریافت نام
    
- فیلد رمز عبور
    
- فیلد دریافت ایمیل
    
- فیلد انتخاب تاریخ و زمان
    
- فیلد دریافت عدد
    
- دکمه‌های انتخاب گزینه
    
- فیلد انتخاب فایل
    
- فیلد انتخاب رنگ
    
- نوار لغزنده برای تعیین یک مقدار
    

**Syntax:**

```
<input type="input-type" name="input-name">
```

در این ساختار:

- `input`: عنصر ایجادکننده فیلد ورودی است.
    
- `type`: نوع فیلد ورودی را مشخص می‌کند.
    
- `name`: نامی است که هنگام ارسال اطلاعات فرم برای شناسایی مقدار ورودی استفاده می‌شود.
    

**نکته مهم:** اگر ویژگی `type` مشخص نشود، مقدار پیش‌فرض آن `text` خواهد بود.

## **2. معرفی انواع input**

HTML انواع مختلفی از `input` را در اختیار ما قرار می‌دهد.

|نوع|کاربرد|
|---|---|
|`text`|دریافت متن ساده|
|`password`|دریافت رمز عبور|
|`submit`|ارسال فرم|
|`reset`|بازنشانی مقادیر فرم|
|`radio`|انتخاب یک گزینه|
|`checkbox`|انتخاب یک یا چند گزینه|
|`button`|ایجاد دکمه معمولی|
|`color`|انتخاب رنگ|
|`date`|انتخاب تاریخ|
|`datetime-local`|انتخاب تاریخ و زمان|
|`email`|دریافت ایمیل|
|`image`|ایجاد دکمه ارسال تصویری|
|`file`|انتخاب فایل|
|`hidden`|نگهداری داده مخفی در فرم|
|`month`|انتخاب ماه و سال|
|`number`|دریافت عدد|
|`range`|انتخاب مقدار با نوار لغزنده|
|`search`|ایجاد فیلد جست‌وجو|
|`tel`|دریافت شماره تلفن|
|`time`|انتخاب زمان|
|`url`|دریافت آدرس اینترنتی|
|`week`|انتخاب هفته و سال|

در ادامه تمام این انواع را بررسی می‌کنیم.

## **3. Input Type Text**

type="text"

نوع `text` برای دریافت متن ساده و تک‌خطی (Single-line Text Input) استفاده می‌شود.

این نوع ورودی برای اطلاعاتی مانند موارد زیر مناسب است:

- نام و نام خانوادگی
    
- نام کاربری
    
- عنوان
    
- شهر محل سکونت
    
- کدهای متنی
    

**Syntax:**

```
<input type="text" name="username">
```

**مثال:**

```
<form>

    <label for="fname">First Name:</label>
    <input
        type="text"
        id="fname"
        name="fname">

    <br><br>

    <label for="lname">Last Name:</label>
    <input
        type="text"
        id="lname"
        name="lname">

</form>
```

در این مثال دو فیلد متنی برای دریافت نام و نام خانوادگی ایجاد کرده‌ایم.

**نکات:**

- این نوع ورودی به‌صورت پیش‌فرض برای دریافت متن ساده استفاده می‌شود.
    
- فقط یک خط ورودی دارد.
    
- برای دریافت متن‌های طولانی و چندخطی بهتر است از `textarea` استفاده کنید.
    

## **4. Input Type Password**

type="password"

نوع `password` برای دریافت رمز عبور (Password) استفاده می‌شود.

تفاوت اصلی این نوع با `text` این است که کاراکترهای واردشده توسط کاربر به‌صورت مخفی نمایش داده می‌شوند.

معمولاً مرورگر به‌جای نمایش کاراکترهای واقعی، از نقطه یا دایره استفاده می‌کند.

**Syntax:**

```
<input type="password" name="password">
```

**مثال:**

```
<form>

    <label for="username">Username:</label>
    <input
        type="text"
        id="username"
        name="username">

    <br><br>

    <label for="password">Password:</label>
    <input
        type="password"
        id="password"
        name="password">

</form>
```

در این مثال:

- فیلد اول نام کاربری را دریافت می‌کند.
    
- فیلد دوم رمز عبور را به‌صورت مخفی نمایش می‌دهد.
    

**نکته امنیتی مهم:**

مخفی‌شدن کاراکترهای رمز عبور به معنای رمزنگاری (Encryption) آن‌ها نیست.

`type="password"` فقط نحوه نمایش مقدار را در رابط کاربری تغییر می‌دهد. برای انتقال امن اطلاعات باید از HTTPS استفاده شود و امنیت واقعی رمز عبور نیز باید در Backend مدیریت شود.

## **5. Input Type Submit**

type="submit"

نوع `submit` یک دکمه برای ارسال اطلاعات فرم به مقصد مشخص‌شده در ویژگی `action` عنصر `form` ایجاد می‌کند.

**Syntax:**

```
<input type="submit" value="Submit">
```

در این مثال:

- `submit`: عملکرد دکمه را مشخص می‌کند.
    
- `value`: متن نمایش‌داده‌شده روی دکمه را تعیین می‌کند.
    

**مثال:**

```
<form action="/submit" method="get">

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

</form>
```

با کلیک روی دکمه Submit، اطلاعات فرم به آدرس `/submit` ارسال می‌شوند.

### **حذف ویژگی value**

اگر ویژگی `value` را مشخص نکنیم، مرورگر یک متن پیش‌فرض برای دکمه نمایش می‌دهد.

```
<input type="submit">
```

**نکته:** برای کنترل متن دکمه بهتر است مقدار `value` را مشخص کنید.

## **6. Input Type Reset**

type="reset"

نوع `reset` یک دکمه برای بازنشانی (Reset) مقادیر فرم ایجاد می‌کند.

با کلیک روی این دکمه، مقادیر فیلدهای فرم به مقادیر اولیه خود بازمی‌گردند.

**Syntax:**

```
<input type="reset" value="Reset">
```

**مثال:**

```
<form>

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
    <input type="reset" value="Reset">

</form>
```

در این مثال:

- مقدار اولیه فیلد اول `John` است.
    
- مقدار اولیه فیلد دوم `Doe` است.
    
- اگر کاربر مقادیر را تغییر دهد و روی Reset کلیک کند، مقادیر به `John` و `Doe` بازمی‌گردند.
    

**نکته مهم:** دکمه Reset اطلاعات را به سرور ارسال نمی‌کند؛ بلکه مقادیر کنترل‌های فرم را به وضعیت اولیه خودشان بازمی‌گرداند.

## **7. Input Type Radio**

type="radio"

نوع `radio` برای ایجاد دکمه‌های انتخابی (Radio Buttons) استفاده می‌شود.

این دکمه‌ها زمانی مناسب هستند که کاربر باید فقط یک گزینه را از میان چند گزینه انتخاب کند.

برای مثال:

- انتخاب جنسیت در یک فرم نمونه
    
- انتخاب روش پرداخت
    
- انتخاب سطح تحصیلات
    
- انتخاب زبان مورد علاقه
    

**Syntax:**

```
<input type="radio" name="group-name" value="option-value">
```

### **نحوه عملکرد radio**

برای اینکه چند Radio Button در یک گروه قرار بگیرند، باید مقدار ویژگی `name` آن‌ها یکسان باشد.

**مثال:**

```
<form>

    <p>Choose your favorite language:</p>

    <input
        type="radio"
        id="html"
        name="fav_language"
        value="HTML">

    <label for="html">HTML</label>

    <br>

    <input
        type="radio"
        id="css"
        name="fav_language"
        value="CSS">

    <label for="css">CSS</label>

    <br>

    <input
        type="radio"
        id="javascript"
        name="fav_language"
        value="JavaScript">

    <label for="javascript">JavaScript</label>

</form>
```

در این مثال:

- هر 3 گزینه مقدار `name="fav_language"` یکسان دارند.
    
- کاربر فقط می‌تواند یکی از گزینه‌ها را انتخاب کند.
    
- مقدار گزینه انتخاب‌شده هنگام ارسال فرم ارسال می‌شود.
    

### **چرا name باید یکسان باشد؟**

ویژگی `name` مشخص می‌کند کدام Radio Buttonها به یک گروه تعلق دارند.

اگر نام آن‌ها متفاوت باشد، مرورگر آن‌ها را گروه‌های جداگانه در نظر می‌گیرد و ممکن است کاربر بتواند چند گزینه را هم‌زمان انتخاب کند.

### **انتخاب پیش‌فرض با checked**

برای انتخاب یک Radio Button به‌صورت پیش‌فرض از ویژگی `checked` استفاده می‌کنیم.

```
<form>

    <input
        type="radio"
        id="html"
        name="language"
        value="HTML"
        checked>

    <label for="html">HTML</label>

    <br>

    <input
        type="radio"
        id="css"
        name="language"
        value="CSS">

    <label for="css">CSS</label>

</form>
```

در این مثال گزینه HTML هنگام بارگذاری صفحه انتخاب شده است.

**نکته:** در یک گروه Radio Button معمولاً فقط یک گزینه باید به‌صورت پیش‌فرض `checked` باشد.

## **8. Input Type Checkbox**

type="checkbox"

نوع `checkbox` برای ایجاد کادرهای انتخابی (Checkboxes) استفاده می‌شود.

برخلاف Radio Button، کاربر می‌تواند هیچ گزینه‌ای، یک گزینه یا چند گزینه را انتخاب کند.

برای مثال:

- انتخاب مهارت‌های برنامه‌نویسی
    
- انتخاب علایق
    
- انتخاب امکانات مورد نیاز
    
- تأیید قوانین و شرایط
    

**Syntax:**

```
<input type="checkbox" name="option" value="value">
```

**مثال:**

```
<form>

    <p>Select your vehicles:</p>

    <input
        type="checkbox"
        id="bike"
        name="vehicle1"
        value="Bike">

    <label for="bike">I have a bike</label>

    <br>

    <input
        type="checkbox"
        id="car"
        name="vehicle2"
        value="Car">

    <label for="car">I have a car</label>

    <br>

    <input
        type="checkbox"
        id="boat"
        name="vehicle3"
        value="Boat">

    <label for="boat">I have a boat</label>

</form>
```

در این مثال کاربر می‌تواند هر تعداد از گزینه‌ها را انتخاب کند.

### **انتخاب پیش‌فرض با checked**

```
<form>

    <input
        type="checkbox"
        id="newsletter"
        name="newsletter"
        value="yes"
        checked>

    <label for="newsletter">
        Subscribe to newsletter
    </label>

</form>
```

در این مثال Checkbox از ابتدا انتخاب شده است.

### **تفاوت Radio و Checkbox**

|ویژگی|Radio|Checkbox|
|---|---|---|
|انتخاب چند گزینه|خیر|بله|
|انتخاب فقط یک گزینه|بله|محدودیتی ندارد|
|استفاده از name یکسان|برای گروه‌بندی ضروری است|برای گروه‌بندی می‌تواند استفاده شود|
|انتخاب پیش‌فرض|checked|checked|
|کاربرد|انتخاب یک پاسخ|انتخاب چند پاسخ|

**نکته:** برای Checkboxها لازم نیست همه گزینه‌ها `name` یکسان داشته باشند. اگر قرار است چند مقدار به‌عنوان یک مجموعه ارسال شوند، می‌توانید از نام مشترک و ساختار مناسب Backend استفاده کنید.

## **9. Input Type Button**

type="button"

نوع `button` یک دکمه معمولی ایجاد می‌کند که به‌صورت پیش‌فرض فرم را ارسال نمی‌کند.

این دکمه معمولاً برای اجرای عملیات JavaScript استفاده می‌شود.

**Syntax:**

```
<input type="button" value="Click Me">
```

**مثال:**

```
<input
    type="button"
    value="Click Me!"
    onclick="alert('Hello World!')">
```

در این مثال:

- `type="button"` یک دکمه معمولی ایجاد می‌کند.
    
- `value` متن دکمه را مشخص می‌کند.
    
- `onclick` رویداد کلیک را مدیریت می‌کند.
    
- `alert()` یک پیام هشدار نمایش می‌دهد.
    

### **تفاوت input button و input submit**

|ویژگی|button|submit|
|---|---|---|
|ایجاد دکمه|بله|بله|
|ارسال فرم به‌صورت پیش‌فرض|خیر|بله|
|اجرای JavaScript|بله|بله|
|کاربرد اصلی|عملیات سفارشی|ارسال فرم|

**نکته:** اگر به دکمه‌ای نیاز دارید که صرفاً یک عملیات را اجرا کند، از `type="button"` استفاده کنید.

## **10. Input Type Color**

type="color"

نوع `color` برای دریافت یک مقدار رنگ از کاربر استفاده می‌شود.

مرورگرهای پشتیبانی‌کننده معمولاً یک انتخاب‌گر رنگ (Color Picker) نمایش می‌دهند.

**Syntax:**

```
<input type="color" name="favcolor">
```

**مثال:**

```
<form>

    <label for="favcolor">
        Select your favorite color:
    </label>

    <input
        type="color"
        id="favcolor"
        name="favcolor"
        value="#ff0000">

</form>
```

در این مثال:

- یک انتخاب‌گر رنگ ایجاد می‌شود.
    
- مقدار اولیه رنگ با `value` مشخص شده است.
    
- مقدار `#ff0000` نشان‌دهنده رنگ قرمز است.
    

### **مقدار خروجی**

مقدار انتخاب‌شده معمولاً به شکل HEX ارسال می‌شود.

برای مثال:

```
#ff0000
#00ff00
#0000ff
```

**نکته:** ظاهر Color Picker ممکن است با توجه به مرورگر و سیستم‌عامل متفاوت باشد.

## **11. Input Type Date**

type="date"

نوع `date` برای دریافت تاریخ از کاربر استفاده می‌شود.

مرورگرهای پشتیبانی‌کننده معمولاً یک انتخاب‌گر تاریخ (Date Picker) نمایش می‌دهند.

**Syntax:**

```
<input type="date" name="birthday">
```

**مثال:**

```
<form>

    <label for="birthday">Birthday:</label>

    <input
        type="date"
        id="birthday"
        name="birthday">

</form>
```

### **محدودکردن تاریخ با min و max**

می‌توان با استفاده از ویژگی‌های `min` و `max` محدوده تاریخ قابل انتخاب را محدود کرد.

**مثال:**

```
<form>

    <label for="startdate">
        Enter a date after 2000-01-01:
    </label>

    <input
        type="date"
        id="startdate"
        name="startdate"
        min="2000-01-02">

    <br><br>

    <label for="enddate">
        Enter a date before 1980-01-01:
    </label>

    <input
        type="date"
        id="enddate"
        name="enddate"
        max="1979-12-31">

</form>
```

در این مثال:

- `min` حداقل تاریخ مجاز را مشخص می‌کند.
    
- `max` حداکثر تاریخ مجاز را مشخص می‌کند.
    

**نکته:** قالب استاندارد مقدار تاریخ در HTML به شکل زیر است:

```
YYYY-MM-DD
```

مثال:

```
2026-12-26
```

## **12. Input Type Datetime-local**

type="datetime-local"

نوع `datetime-local` برای دریافت تاریخ و زمان به‌صورت هم‌زمان استفاده می‌شود.

تفاوت آن با `date` این است که علاوه بر تاریخ، امکان انتخاب ساعت و دقیقه نیز وجود دارد.

این نوع ورودی منطقه زمانی (Time Zone) را در مقدار خود مشخص نمی‌کند.

**Syntax:**

```
<input type="datetime-local" name="birthdaytime">
```

**مثال:**

```
<form>

    <label for="birthdaytime">
        Birthday (Date and Time):
    </label>

    <input
        type="datetime-local"
        id="birthdaytime"
        name="birthdaytime">

</form>
```

در این مثال کاربر می‌تواند تاریخ و زمان موردنظر خود را انتخاب کند.

**نکته:** چون `datetime-local` منطقه زمانی ندارد، اگر قرار است زمان در سیستم‌های مختلف یا مناطق جغرافیایی متفاوت پردازش شود، باید مدیریت Time Zone را در Backend انجام دهید.

## **13. Input Type Email**

type="email"

نوع `email` برای دریافت آدرس ایمیل استفاده می‌شود.

مرورگر می‌تواند هنگام ارسال فرم، قالب ایمیل واردشده را به‌صورت خودکار بررسی کند.

**Syntax:**

```
<input type="email" name="email">
```

**مثال:**

```
<form>

    <label for="email">Enter your email:</label>

    <input
        type="email"
        id="email"
        name="email">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- کاربر باید یک آدرس ایمیل وارد کند.
    
- مرورگر هنگام ارسال فرم، ساختار کلی ایمیل را بررسی می‌کند.
    
- اگر قالب ایمیل معتبر نباشد، ممکن است مرورگر از ارسال فرم جلوگیری کند.
    

### **مثال از ایمیل معتبر و نامعتبر**

نمونه‌های معتبر از نظر قالب کلی:

```
user@example.com
john.doe@gmail.com
admin@website.org
```

نمونه‌های نامعتبر:

```
user
user@
@example.com
```

**نکته تکمیلی:**

- در برخی گوشی‌های هوشمند، استفاده از `type="email"` باعث نمایش صفحه‌کلید مناسب‌تر برای ورود ایمیل می‌شود.
    
- اعتبارسنجی HTML به معنای اطمینان از وجود واقعی ایمیل نیست.
    
- برای بررسی مالکیت ایمیل باید از روش‌هایی مانند ارسال لینک تأیید استفاده شود.
    

## **14. Input Type Image**

type="image"

نوع `image` یک تصویر را به‌عنوان دکمه ارسال فرم (Submit Button) استفاده می‌کند.

در این حالت به‌جای نمایش یک دکمه متنی معمولی، یک تصویر قابل کلیک نمایش داده می‌شود.

**Syntax:**

```
<input type="image" src="image-path" alt="Submit">
```

ویژگی‌های مهم:

- `src`: مسیر تصویر را مشخص می‌کند.
    
- `alt`: متن جایگزین تصویر را مشخص می‌کند.
    
- `width`: عرض تصویر را مشخص می‌کند.
    
- `height`: ارتفاع تصویر را مشخص می‌کند.
    

**مثال:**

```
<form action="/submit" method="post">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username">

    <br><br>

    <input
        type="image"
        src="submit.png"
        alt="Submit"
        width="48"
        height="48">

</form>
```

در این مثال تصویر `submit.png` به‌عنوان دکمه ارسال فرم عمل می‌کند.

**نکته:** برخلاف `type="button"`، نوع `image` برای ارسال فرم طراحی شده است.

## **15. Input Type File**

type="file"

نوع `file` برای انتخاب فایل از دستگاه کاربر استفاده می‌شود.

این نوع ورودی معمولاً یک فیلد انتخاب فایل و یک دکمه Browse یا Choose File ایجاد می‌کند.

**Syntax:**

```
<input type="file" name="myfile">
```

**مثال:**

```
<form
    action="/upload"
    method="post"
    enctype="multipart/form-data">

    <label for="myfile">Select a file:</label>

    <input
        type="file"
        id="myfile"
        name="myfile">

    <input type="submit" value="Upload">

</form>
```

در این مثال:

- `type="file"` امکان انتخاب فایل را فراهم می‌کند.
    
- `name="myfile"` نام فیلد فایل است.
    
- `method="post"` برای ارسال اطلاعات استفاده می‌شود.
    
- `enctype="multipart/form-data"` برای ارسال فایل در فرم ضروری است.
    

### **انتخاب چند فایل با multiple**

با استفاده از ویژگی `multiple` می‌توان امکان انتخاب چند فایل را فعال کرد.

```
<form
    action="/upload"
    method="post"
    enctype="multipart/form-data">

    <label for="files">Select Files:</label>

    <input
        type="file"
        id="files"
        name="files"
        multiple>

    <input type="submit" value="Upload">

</form>
```

### **محدودکردن نوع فایل با accept**

ویژگی `accept` مشخص می‌کند چه نوع فایل‌هایی در انتخاب‌گر فایل پیشنهاد یا نمایش داده شوند.

```
<input
    type="file"
    name="profile"
    accept="image/*">
```

در این مثال فایل‌های تصویری پیشنهاد می‌شوند.

مثال‌های دیگر:

```
<!-- Only PDF files -->
<input type="file" accept=".pdf">

<!-- Only PNG and JPEG -->
<input type="file" accept=".png,.jpg,.jpeg">

<!-- Only audio files -->
<input type="file" accept="audio/*">

<!-- Only video files -->
<input type="file" accept="video/*">
```

**نکته امنیتی:** ویژگی `accept` به‌تنهایی امنیت فایل آپلودشده را تضمین نمی‌کند. Backend باید نوع، اندازه و محتوای فایل را بررسی کند.

## **16. Input Type Hidden**

type="hidden"

نوع `hidden` برای نگهداری اطلاعاتی در فرم استفاده می‌شود که قرار نیست مستقیماً در صفحه برای کاربر نمایش داده شوند.

**Syntax:**

```
<input type="hidden" name="user_id" value="123">
```

**مثال:**

```
<form action="/update" method="post">

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname">

    <input
        type="hidden"
        id="userId"
        name="userId"
        value="3487">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- کاربر فیلد نام را مشاهده می‌کند.
    
- مقدار `userId` در صفحه نمایش داده نمی‌شود.
    
- هنگام ارسال فرم، مقدار این فیلد نیز همراه اطلاعات دیگر ارسال می‌شود.
    

### **کاربردهای hidden**

- نگهداری شناسه یک رکورد
    
- ارسال شناسه یک محصول
    
- انتقال اطلاعات زمینه‌ای فرم
    
- نگهداری توکن‌های موردنیاز فرم، مانند CSRF Token
    

### **نکته امنیتی بسیار مهم**

مخفی بودن یک فیلد به معنای محرمانه یا امن بودن مقدار آن نیست.

کاربر می‌تواند با استفاده از ابزارهای توسعه‌دهنده مرورگر (Developer Tools) یا مشاهده Source صفحه، مقدار فیلد Hidden را ببیند و حتی آن را تغییر دهد.

بنابراین:

- اطلاعات حساس را در Hidden Input قرار ندهید.
    
- به مقادیر Hidden برای تعیین سطح دسترسی اعتماد نکنید.
    
- اطلاعات مهم باید در سمت سرور اعتبارسنجی شوند.
    
- توکن‌های امنیتی باید در سمت سرور نیز بررسی شوند.
    

## **17. Input Type Month**

type="month"

نوع `month` برای انتخاب ماه و سال استفاده می‌شود.

در این نوع ورودی کاربر نیازی به انتخاب روز ندارد.

**Syntax:**

```
<input type="month" name="bdaymonth">
```

**مثال:**

```
<form>

    <label for="bdaymonth">
        Birthday (Month and Year):
    </label>

    <input
        type="month"
        id="bdaymonth"
        name="bdaymonth">

</form>
```

در این مثال کاربر می‌تواند ماه و سال موردنظر خود را انتخاب کند.

**نمونه مقدار استاندارد:**

```
2026-12
```

**کاربردها:**

- انتخاب ماه و سال تولد
    
- انتخاب دوره پرداخت
    
- انتخاب ماه گزارش مالی
    
- انتخاب تاریخ شروع اشتراک
    

## **18. Input Type Number**

type="number"

نوع `number` برای دریافت مقادیر عددی استفاده می‌شود.

این نوع ورودی معمولاً کنترل‌هایی برای افزایش و کاهش مقدار نیز در اختیار کاربر قرار می‌دهد.

**Syntax:**

```
<input type="number" name="quantity">
```

**مثال:**

```
<form>

    <label for="quantity">
        Quantity (between 1 and 5):
    </label>

    <input
        type="number"
        id="quantity"
        name="quantity"
        min="1"
        max="5">

</form>
```

در این مثال:

- `min="1"` حداقل مقدار را مشخص می‌کند.
    
- `max="5"` حداکثر مقدار را مشخص می‌کند.
    

### **استفاده از step**

ویژگی `step` فاصله مجاز میان مقادیر را مشخص می‌کند.

**مثال:**

```
<form>

    <label for="quantity">Quantity:</label>

    <input
        type="number"
        id="quantity"
        name="quantity"
        min="0"
        max="100"
        step="10"
        value="30">

</form>
```

در این مثال:

- حداقل مقدار `0` است.
    
- حداکثر مقدار `100` است.
    
- فاصله مقادیر مجاز `10` است.
    
- مقدار اولیه `30` است.
    

مقادیر مجاز:

```
0
10
20
30
40
50
60
70
80
90
100
```

**نکته:** `type="number"` برای مقادیر عددی مناسب است، نه هر نوع رشته‌ای که شامل عدد باشد. برای شماره تلفن، کد پستی و شناسه‌هایی که ممکن است صفر ابتدایی داشته باشند، معمولاً `text` یا `tel` مناسب‌تر است.

## **19. Input Type Range**

type="range"

نوع `range` برای دریافت یک مقدار عددی از طریق نوار لغزنده (Slider) استفاده می‌شود.

این نوع ورودی زمانی مناسب است که مقدار دقیق برای کاربر اهمیت زیادی ندارد و انتخاب تقریبی یک مقدار کافی است.

برای مثال:

- تنظیم میزان صدا
    
- تعیین میزان روشنایی
    
- انتخاب درصد رضایت
    
- تنظیم شدت یک افکت
    

**Syntax:**

```
<input type="range" name="volume">
```

به‌صورت پیش‌فرض محدوده این نوع ورودی از `0` تا `100` است.

### **استفاده از min و max**

می‌توان محدوده مجاز را با ویژگی‌های `min` و `max` تغییر داد.

**مثال:**

```
<form>

    <label for="volume">
        Volume (between 0 and 50):
    </label>

    <input
        type="range"
        id="volume"
        name="volume"
        min="0"
        max="50">

</form>
```

### **استفاده از step**

با ویژگی `step` می‌توان فاصله میان مقادیر قابل انتخاب را تعیین کرد.

```
<input
    type="range"
    name="volume"
    min="0"
    max="100"
    step="10"
    value="50">
```

در این مثال مقدار Slider در گام‌های 10 واحدی تغییر می‌کند.

### **نمایش مقدار Slider با output**

برای نمایش مقدار انتخاب‌شده می‌توان از عنصر `output` و JavaScript استفاده کرد.

```
<form oninput="result.value = volume.value">

    <label for="volume">Volume:</label>

    <input
        type="range"
        id="volume"
        name="volume"
        min="0"
        max="100"
        value="50">

    <output name="result">50</output>

</form>
```

با تغییر Slider، مقدار نمایش‌داده‌شده در `output` نیز تغییر می‌کند.

## **20. Input Type Search**

type="search"

نوع `search` برای ایجاد فیلد جست‌وجو (Search Field) استفاده می‌شود.

از نظر عملکرد پایه، شباهت زیادی به `text` دارد؛ اما برای جست‌وجو در نظر گرفته شده است و ممکن است مرورگرها ظاهر یا امکانات خاصی برای آن ارائه دهند.

**Syntax:**

```
<input type="search" name="search">
```

**مثال:**

```
<form action="/search" method="get">

    <label for="search">Search:</label>

    <input
        type="search"
        id="search"
        name="q">

    <input type="submit" value="Search">

</form>
```

در این مثال:

- کاربر عبارت موردنظر خود را وارد می‌کند.
    
- با ارسال فرم، عبارت جست‌وجو به مسیر `/search` ارسال می‌شود.
    
- نام پارامتر ارسالی `q` است.
    

**نکته:** `type="search"` به‌تنهایی عملیات جست‌وجو را انجام نمی‌دهد. برای پردازش عبارت جست‌وجو به JavaScript یا Backend نیاز دارید.

## **21. Input Type Tel**

type="tel"

نوع `tel` برای دریافت شماره تلفن استفاده می‌شود.

**Syntax:**

```
<input type="tel" name="phone">
```

**مثال:**

```
<form>

    <label for="phone">
        Enter your phone number:
    </label>

    <input
        type="tel"
        id="phone"
        name="phone">

</form>
```

### **استفاده از pattern برای بررسی قالب شماره تلفن**

می‌توان از ویژگی `pattern` برای مشخص‌کردن الگوی مورد انتظار استفاده کرد.

**مثال:**

```
<form>

    <label for="phone">Phone Number:</label>

    <input
        type="tel"
        id="phone"
        name="phone"
        pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}"
        placeholder="123-45-678">

    <input type="submit" value="Submit">

</form>
```

در این مثال الگوی مورد انتظار به شکل زیر است:

```
123-45-678
```

توضیح Pattern:

|بخش|مفهوم|
|---|---|
|`[0-9]`|یک رقم بین 0 تا 9|
|`{3}`|دقیقاً 3 بار|
|`-`|کاراکتر خط تیره|
|`{2}`|دقیقاً 2 بار|
|`{3}`|دقیقاً 3 بار|

**نکته مهم:** برخلاف `type="number"`، نوع `tel` برای دریافت شماره تلفن مناسب است؛ زیرا شماره تلفن یک مقدار عددی برای محاسبات نیست و ممکن است شامل صفر ابتدایی، علامت `+` یا جداکننده باشد.

## **22. Input Type Time**

type="time"

نوع `time` برای انتخاب زمان استفاده می‌شود.

این نوع ورودی معمولاً امکان انتخاب ساعت و دقیقه را فراهم می‌کند.

**Syntax:**

```
<input type="time" name="appt">
```

**مثال:**

```
<form>

    <label for="appt">Select a time:</label>

    <input
        type="time"
        id="appt"
        name="appt">

</form>
```

در این مثال کاربر می‌تواند زمان موردنظر خود را انتخاب کند.

**نمونه مقدار:**

```
14:30
```

**نکته:** این نوع ورودی منطقه زمانی را مشخص نمی‌کند. برای مدیریت زمان در مناطق جغرافیایی مختلف باید اطلاعات Time Zone جداگانه مدیریت شود.

## **23. Input Type URL**

type="url"

نوع `url` برای دریافت آدرس اینترنتی (URL) استفاده می‌شود.

مرورگر می‌تواند هنگام ارسال فرم، قالب کلی URL واردشده را بررسی کند.

**Syntax:**

```
<input type="url" name="homepage">
```

**مثال:**

```
<form>

    <label for="homepage">
        Add your homepage:
    </label>

    <input
        type="url"
        id="homepage"
        name="homepage">

    <input type="submit" value="Submit">

</form>
```

نمونه مقادیر معتبر از نظر قالب:

```
https://example.com
https://www.google.com
https://developer.mozilla.org
```

نمونه‌های نامعتبر:

```
example
https://
```

**نکات:**

- مرورگر می‌تواند قالب URL را بررسی کند.
    
- برخی گوشی‌های هوشمند صفحه‌کلید مناسب‌تری برای ورود URL نمایش می‌دهند.
    
- اعتبارسنجی مرورگر به معنای بررسی وجود واقعی وب‌سایت نیست.
    

## **24. Input Type Week**

type="week"

نوع `week` برای انتخاب یک هفته مشخص از یک سال استفاده می‌شود.

این نوع ورودی شامل شماره هفته و سال است.

**Syntax:**

```
<input type="week" name="week">
```

**مثال:**

```
<form>

    <label for="week">Select a week:</label>

    <input
        type="week"
        id="week"
        name="week">

</form>
```

در این مثال کاربر می‌تواند یک هفته و سال مشخص را انتخاب کند.

**نمونه مقدار استاندارد:**

```
2026-W52
```

در این مقدار:

- `2026` سال را مشخص می‌کند.
    
- `W52` هفته شماره 52 را مشخص می‌کند.
    

**کاربردها:**

- انتخاب هفته گزارش کاری
    
- تعیین بازه زمانی پروژه
    
- برنامه‌ریزی هفتگی
    
- انتخاب هفته پرداخت یا ارزیابی
    

## **25. Input Type Attributes و محدودیت‌های ورودی**

علاوه بر ویژگی `type`، می‌توان از ویژگی‌های دیگری برای کنترل مقادیر قابل ورود استفاده کرد.

این ویژگی‌ها به محدودکردن، اعتبارسنجی و تعیین مقدار اولیه فیلدها کمک می‌کنند.

|ویژگی|کاربرد|
|---|---|
|`checked`|انتخاب پیش‌فرض Checkbox یا Radio|
|`disabled`|غیرفعال‌کردن فیلد|
|`max`|تعیین حداکثر مقدار|
|`maxlength`|تعیین حداکثر تعداد کاراکتر|
|`min`|تعیین حداقل مقدار|
|`pattern`|تعیین الگوی مجاز ورودی|
|`readonly`|فقط‌خواندنی‌کردن فیلد|
|`required`|اجباری‌کردن فیلد|
|`size`|تعیین عرض فیلد بر اساس تعداد تقریبی کاراکتر|
|`step`|تعیین فاصله مجاز میان مقادیر|
|`value`|تعیین مقدار اولیه فیلد|

در ادامه چند مورد مهم را بررسی می‌کنیم.

### **25.1. checked**

برای انتخاب پیش‌فرض فیلدهای `radio` و `checkbox` استفاده می‌شود.

```
<input
    type="checkbox"
    name="newsletter"
    value="yes"
    checked>
```

در این مثال Checkbox از ابتدا انتخاب شده است.

### **25.2. disabled**

برای غیرفعال‌کردن یک فیلد استفاده می‌شود.

```
<input
    type="text"
    name="username"
    value="John"
    disabled>
```

در این حالت کاربر نمی‌تواند مقدار فیلد را تغییر دهد و فیلد در ارسال عادی فرم نیز شرکت نمی‌کند.

### **25.3. max**

حداکثر مقدار مجاز را مشخص می‌کند.

```
<input
    type="number"
    name="age"
    max="100">
```

### **25.4. maxlength**

حداکثر تعداد کاراکترهایی را که کاربر می‌تواند وارد کند، مشخص می‌کند.

```
<input
    type="text"
    name="username"
    maxlength="20">
```

در این مثال کاربر نمی‌تواند بیش از 20 کاراکتر وارد کند.

### **25.5. min**

حداقل مقدار مجاز را مشخص می‌کند.

```
<input
    type="number"
    name="age"
    min="18">
```

### **25.6. pattern**

یک الگوی مشخص برای اعتبارسنجی مقدار ورودی تعیین می‌کند.

```
<input
    type="text"
    name="code"
    pattern="[A-Z]{3}[0-9]{3}">
```

در این مثال قالب ورودی باید شامل 3 حرف بزرگ انگلیسی و سپس 3 عدد باشد.

نمونه مقدار معتبر:

```
ABC123
```

### **25.7. readonly**

فیلد را فقط‌خواندنی می‌کند.

```
<input
    type="text"
    name="username"
    value="John"
    readonly>
```

در این حالت:

- کاربر نمی‌تواند مقدار را تغییر دهد.
    
- مقدار فیلد همچنان قابل انتخاب و کپی است.
    
- در ارسال فرم شرکت می‌کند.
    

### **25.8. required**

مشخص می‌کند که تکمیل فیلد اجباری است.

```
<input
    type="email"
    name="email"
    required>
```

اگر کاربر فیلد را خالی بگذارد، مرورگر معمولاً از ارسال فرم جلوگیری می‌کند.

### **25.9. size**

عرض فیلد را بر اساس تعداد تقریبی کاراکترها مشخص می‌کند.

```
<input
    type="text"
    name="username"
    size="30">
```

در این مثال عرض فیلد برای نمایش تقریبی 30 کاراکتر تنظیم می‌شود.

**نکته:** `size` تعداد کاراکترهای قابل ورود را محدود نمی‌کند؛ برای این کار از `maxlength` استفاده می‌شود.

### **25.10. step**

فاصله مجاز میان مقادیر را تعیین می‌کند.

```
<input
    type="number"
    name="quantity"
    min="0"
    max="100"
    step="10">
```

در این مثال مقادیر مجاز در گام‌های 10 واحدی قرار دارند.

### **25.11. value**

مقدار اولیه فیلد را مشخص می‌کند.

```
<input
    type="text"
    name="username"
    value="John">
```

در این مثال مقدار اولیه فیلد `John` است.

### **مثال جامع محدودیت‌های ورودی**

```
<form>

    <label for="quantity">Quantity:</label>

    <input
        type="number"
        id="quantity"
        name="quantity"
        min="0"
        max="100"
        step="10"
        value="30">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- حداقل مقدار `0` است.
    
- حداکثر مقدار `100` است.
    
- گام تغییر مقدار `10` است.
    
- مقدار اولیه `30` است.
    

## **26. تفاوت ویژگی‌های مهم input**

برخی ویژگی‌ها عملکرد مشابهی به نظر می‌رسند، اما کاربرد متفاوتی دارند.

### **تفاوت disabled و readonly**

|ویژگی|disabled|readonly|
|---|---|---|
|امکان ویرایش مقدار|خیر|خیر|
|امکان انتخاب و کپی مقدار|معمولاً محدودتر|بله|
|ارسال مقدار همراه فرم|خیر|بله|
|دریافت Focus با Tab|معمولاً خیر|بله|
|ظاهر غیرفعال|معمولاً بله|لزوماً خیر|

مثال:

```
<input
    type="text"
    name="disabledField"
    value="Disabled"
    disabled>

<input
    type="text"
    name="readonlyField"
    value="Read Only"
    readonly>
```

### **تفاوت size و maxlength**

|ویژگی|کاربرد|
|---|---|
|`size`|تعیین عرض ظاهری فیلد|
|`maxlength`|محدودکردن تعداد کاراکترهای ورودی|

مثال:

```
<input
    type="text"
    name="username"
    size="30"
    maxlength="15">
```

در این مثال:

- عرض فیلد تقریباً برای 30 کاراکتر تنظیم می‌شود.
    
- حداکثر تعداد کاراکتر قابل ورود 15 است.
    

### **تفاوت min و max با minlength و maxlength**

|ویژگی|کاربرد|
|---|---|
|`min`|حداقل مقدار عددی یا تاریخ|
|`max`|حداکثر مقدار عددی یا تاریخ|
|`minlength`|حداقل تعداد کاراکتر|
|`maxlength`|حداکثر تعداد کاراکتر|

مثال:

```
<input
    type="number"
    name="age"
    min="18"
    max="100">

<input
    type="text"
    name="username"
    minlength="3"
    maxlength="20">
```

## **27. دسته‌بندی انواع input بر اساس کاربرد**

برای به‌خاطر سپردن انواع مختلف input می‌توان آن‌ها را بر اساس کاربرد دسته‌بندی کرد.

### **دریافت متن و اطلاعات**

- `text`: متن ساده
    
- `password`: رمز عبور
    
- `email`: ایمیل
    
- `tel`: شماره تلفن
    
- `url`: آدرس اینترنتی
    
- `search`: عبارت جست‌وجو
    

### **انتخاب و دریافت مقادیر**

- `radio`: انتخاب یک گزینه
    
- `checkbox`: انتخاب چند گزینه
    
- `number`: دریافت عدد
    
- `range`: انتخاب مقدار با Slider
    
- `color`: انتخاب رنگ
    

### **دریافت تاریخ و زمان**

- `date`: تاریخ
    
- `datetime-local`: تاریخ و زمان
    
- `month`: ماه و سال
    
- `time`: زمان
    
- `week`: هفته و سال
    

### **مدیریت فرم و عملیات**

- `submit`: ارسال فرم
    
- `reset`: بازنشانی فرم
    
- `button`: دکمه معمولی
    
- `image`: دکمه ارسال تصویری
    
- `hidden`: فیلد مخفی
    
- `file`: انتخاب فایل
    

## **28. مثال جامع: ساخت فرم ثبت‌نام با انواع input**

در این مثال از چندین نوع input استفاده می‌کنیم تا کاربرد آن‌ها را در یک فرم واقعی‌تر مشاهده کنیم.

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

    <form
        action="/register"
        method="post"
        enctype="multipart/form-data">

        <fieldset>

            <legend>Account Information</legend>

            <label for="username">Username:</label>

            <input
                type="text"
                id="username"
                name="username"
                required
                minlength="3"
                maxlength="20">

            <br><br>

            <label for="email">Email:</label>

            <input
                type="email"
                id="email"
                name="email"
                required>

            <br><br>

            <label for="password">Password:</label>

            <input
                type="password"
                id="password"
                name="password"
                required>

        </fieldset>

        <br>

        <fieldset>

            <legend>Personal Information</legend>

            <label for="birthday">Birthday:</label>

            <input
                type="date"
                id="birthday"
                name="birthday">

            <br><br>

            <label for="phone">Phone:</label>

            <input
                type="tel"
                id="phone"
                name="phone">

            <br><br>

            <label for="gender">Gender:</label>

            <br>

            <input
                type="radio"
                id="male"
                name="gender"
                value="male">

            <label for="male">Male</label>

            <input
                type="radio"
                id="female"
                name="gender"
                value="female">

            <label for="female">Female</label>

        </fieldset>

        <br>

        <fieldset>

            <legend>Preferences</legend>

            <p>Favorite Languages:</p>

            <input
                type="checkbox"
                id="html"
                name="languages"
                value="HTML">

            <label for="html">HTML</label>

            <br>

            <input
                type="checkbox"
                id="css"
                name="languages"
                value="CSS">

            <label for="css">CSS</label>

            <br>

            <input
                type="checkbox"
                id="javascript"
                name="languages"
                value="JavaScript">

            <label for="javascript">JavaScript</label>

            <br><br>

            <label for="color">Favorite Color:</label>

            <input
                type="color"
                id="color"
                name="color"
                value="#0000ff">

        </fieldset>

        <br>

        <fieldset>

            <legend>Additional Information</legend>

            <label for="website">Website:</label>

            <input
                type="url"
                id="website"
                name="website">

            <br><br>

            <label for="photo">Profile Photo:</label>

            <input
                type="file"
                id="photo"
                name="photo"
                accept="image/*">

            <br><br>

            <label for="volume">Experience Level:</label>

            <input
                type="range"
                id="volume"
                name="experience"
                min="0"
                max="10"
                value="5">

        </fieldset>

        <br>

        <input
            type="hidden"
            name="form_type"
            value="registration">

        <input type="submit" value="Register">

        <input type="reset" value="Reset">

    </form>

</body>

</html>
```

### **بررسی مثال**

در این پروژه از انواع مختلف input استفاده کردیم:

|نوع|کاربرد در پروژه|
|---|---|
|`text`|دریافت نام کاربری|
|`email`|دریافت ایمیل|
|`password`|دریافت رمز عبور|
|`date`|دریافت تاریخ تولد|
|`tel`|دریافت شماره تلفن|
|`radio`|انتخاب یک گزینه|
|`checkbox`|انتخاب زبان‌های برنامه‌نویسی|
|`color`|انتخاب رنگ|
|`url`|دریافت وب‌سایت|
|`file`|دریافت تصویر پروفایل|
|`range`|تعیین سطح تجربه|
|`hidden`|ارسال نوع فرم|
|`submit`|ارسال فرم|
|`reset`|بازنشانی فرم|

## **29. اشتباهات رایج**

### **اشتباه 1: استفاده از number برای شماره تلفن**

کد نامناسب:

```
<input type="number" name="phone">
```

شماره تلفن یک مقدار عددی برای محاسبات نیست. همچنین ممکن است با صفر شروع شود یا دارای علامت `+` باشد.

کد مناسب‌تر:

```
<input type="tel" name="phone">
```

### **اشتباه 2: تصور امنیت password**

کد:

```
<input type="password" name="password">
```

این کد فقط کاراکترها را هنگام نمایش مخفی می‌کند و اطلاعات را رمزنگاری نمی‌کند.

برای انتقال امن اطلاعات از HTTPS استفاده کنید.

### **اشتباه 3: استفاده از Radio با name متفاوت**

کد نامناسب:

```
<input type="radio" name="html" value="HTML">
<input type="radio" name="css" value="CSS">
```

این دو ورودی در یک گروه قرار نمی‌گیرند.

کد صحیح:

```
<input type="radio" name="language" value="HTML">
<input type="radio" name="language" value="CSS">
```

### **اشتباه 4: استفاده از hidden برای اطلاعات محرمانه**

کد نامناسب:

```
<input
    type="hidden"
    name="admin_password"
    value="secret123">
```

Hidden Input برای اطلاعات محرمانه مناسب نیست؛ زیرا کاربر می‌تواند مقدار آن را مشاهده کند.

### **اشتباه 5: فراموش‌کردن enctype هنگام آپلود فایل**

کد نامناسب:

```
<form action="/upload" method="post">
    <input type="file" name="myfile">
    <input type="submit">
</form>
```

کد مناسب:

```
<form
    action="/upload"
    method="post"
    enctype="multipart/form-data">

    <input type="file" name="myfile">

    <input type="submit" value="Upload">

</form>
```

### **اشتباه 6: تصور اینکه range مقدار را نمایش می‌دهد**

```
<input type="range" name="volume">
```

این کد Slider ایجاد می‌کند، اما برای نمایش عدد انتخاب‌شده باید از JavaScript و در صورت نیاز `output` استفاده کنید.

### **اشتباه 7: استفاده از type اشتباه برای URL**

کد نامناسب:

```
<input type="text" name="website">
```

اگر هدف دریافت URL و استفاده از اعتبارسنجی اولیه مرورگر باشد، بهتر است از نوع مناسب استفاده کنید.

```
<input type="url" name="website">
```

## **30. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Input Type|نوع ورودی|
|Single-line|تک‌خطی|
|Password Field|فیلد رمز عبور|
|Submit|ارسال|
|Reset|بازنشانی|
|Radio Button|دکمه انتخاب تکی|
|Checkbox|کادر انتخاب|
|Color Picker|انتخاب‌گر رنگ|
|Date Picker|انتخاب‌گر تاریخ|
|Date and Time|تاریخ و زمان|
|Email Address|آدرس ایمیل|
|File Upload|آپلود فایل|
|Hidden Input|ورودی مخفی|
|Month|ماه|
|Number|عدد|
|Range|محدوده|
|Slider|نوار لغزنده|
|Search Field|فیلد جست‌وجو|
|Telephone Number|شماره تلفن|
|Time|زمان|
|URL|آدرس اینترنتی|
|Week|هفته|
|Input Restriction|محدودیت ورودی|
|Validation|اعتبارسنجی|
|Regular Expression|عبارت منظم|
|Pattern|الگو|
|Default Value|مقدار پیش‌فرض|
|Encryption|رمزنگاری|
|Time Zone|منطقه زمانی|
|Developer Tools|ابزارهای توسعه‌دهنده|

## **31. تمرین‌ها**

### **تمرین 1: فرم اطلاعات شخصی**

فرمی بسازید که اطلاعات زیر را از کاربر دریافت کند:

- نام و نام خانوادگی با `text`
    
- ایمیل با `email`
    
- رمز عبور با `password`
    
- شماره تلفن با `tel`
    

برای تمام فیلدها `label` مناسب تعریف کنید.

### **تمرین 2: انتخاب زبان برنامه‌نویسی**

فرمی طراحی کنید که کاربر بتواند زبان موردعلاقه خود را انتخاب کند.

شرایط:

- حداقل 4 گزینه داشته باشید.
    
- از `radio` استفاده کنید.
    
- تمام گزینه‌ها باید در یک گروه باشند.
    
- گزینه HTML به‌صورت پیش‌فرض انتخاب شده باشد.
    

### **تمرین 3: انتخاب مهارت‌ها**

فرمی طراحی کنید که کاربر بتواند چند مهارت را انتخاب کند.

شرایط:

- از `checkbox` استفاده کنید.
    
- حداقل 5 مهارت تعریف کنید.
    
- امکان انتخاب هم‌زمان چند گزینه وجود داشته باشد.
    

### **تمرین 4: فرم رزرو**

فرمی طراحی کنید که اطلاعات رزرو را دریافت کند.

شرایط:

- تاریخ با `date`
    
- ساعت با `time`
    
- تعداد افراد با `number`
    
- تعداد افراد حداقل `1` و حداکثر `10` باشد.
    
- مقدار اولیه تعداد افراد `2` باشد.
    

### **تمرین 5: فرم آپلود فایل**

فرمی بسازید که کاربر بتواند چند فایل تصویری انتخاب کند.

شرایط:

- از `file` استفاده کنید.
    
- امکان انتخاب چند فایل فعال باشد.
    
- فقط فایل‌های تصویری پیشنهاد شوند.
    
- از `multipart/form-data` استفاده کنید.
    

### **تمرین 6: Slider**

یک فرم طراحی کنید که کاربر بتواند میزان رضایت خود را از `0` تا `100` انتخاب کند.

شرایط:

- از `range` استفاده کنید.
    
- مقدار اولیه `50` باشد.
    
- مقدار انتخاب‌شده در `output` نمایش داده شود.
    

## **32. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<form>

    <label for="fname">First Name:</label>
    <input type="text" id="fname" name="fname">

    <br><br>

    <label for="lname">Last Name:</label>
    <input type="text" id="lname" name="lname">

    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <br><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password">

    <br><br>

    <label for="phone">Phone:</label>
    <input type="tel" id="phone" name="phone">

</form>
```

### **پاسخ تمرین 2**

```
<form>

    <p>Choose your favorite language:</p>

    <input
        type="radio"
        id="html"
        name="language"
        value="HTML"
        checked>

    <label for="html">HTML</label>

    <br>

    <input
        type="radio"
        id="css"
        name="language"
        value="CSS">

    <label for="css">CSS</label>

    <br>

    <input
        type="radio"
        id="javascript"
        name="language"
        value="JavaScript">

    <label for="javascript">JavaScript</label>

    <br>

    <input
        type="radio"
        id="python"
        name="language"
        value="Python">

    <label for="python">Python</label>

</form>
```

### **پاسخ تمرین 3**

```
<form>

    <p>Select your skills:</p>

    <input type="checkbox" id="html" name="skills" value="HTML">
    <label for="html">HTML</label>

    <br>

    <input type="checkbox" id="css" name="skills" value="CSS">
    <label for="css">CSS</label>

    <br>

    <input type="checkbox" id="javascript" name="skills" value="JavaScript">
    <label for="javascript">JavaScript</label>

    <br>

    <input type="checkbox" id="python" name="skills" value="Python">
    <label for="python">Python</label>

    <br>

    <input type="checkbox" id="git" name="skills" value="Git">
    <label for="git">Git</label>

</form>
```

### **پاسخ تمرین 4**

```
<form>

    <label for="date">Reservation Date:</label>

    <input
        type="date"
        id="date"
        name="date">

    <br><br>

    <label for="time">Reservation Time:</label>

    <input
        type="time"
        id="time"
        name="time">

    <br><br>

    <label for="people">Number of People:</label>

    <input
        type="number"
        id="people"
        name="people"
        min="1"
        max="10"
        value="2">

</form>
```

### **پاسخ تمرین 5**

```
<form
    action="/upload"
    method="post"
    enctype="multipart/form-data">

    <label for="images">Upload Images:</label>

    <input
        type="file"
        id="images"
        name="images"
        accept="image/*"
        multiple>

    <br><br>

    <input type="submit" value="Upload">

</form>
```

### **پاسخ تمرین 6**

```
<form oninput="result.value = satisfaction.value">

    <label for="satisfaction">Satisfaction:</label>

    <input
        type="range"
        id="satisfaction"
        name="satisfaction"
        min="0"
        max="100"
        value="50">

    <output name="result">50</output>

</form>
```

## **33. Mini Project: طراحی فرم کامل ثبت‌نام**

در این پروژه یک فرم ثبت‌نام طراحی می‌کنیم که از انواع مختلف Input استفاده می‌کند.

**امکانات پروژه:**

- دریافت اطلاعات حساب کاربری
    
- دریافت اطلاعات شخصی
    
- انتخاب جنسیت
    
- انتخاب مهارت‌ها
    
- دریافت تاریخ تولد
    
- دریافت شماره تلفن
    
- انتخاب رنگ موردعلاقه
    
- دریافت وب‌سایت شخصی
    
- آپلود تصویر پروفایل
    
- تعیین سطح مهارت با Slider
    
- دکمه ارسال و بازنشانی
    

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Complete Registration Form</title>
</head>

<body>

    <h1>Registration Form</h1>

    <form
        action="/register"
        method="post"
        enctype="multipart/form-data">

        <fieldset>

            <legend>Account Information</legend>

            <label for="username">Username:</label>

            <input
                type="text"
                id="username"
                name="username"
                minlength="3"
                maxlength="20"
                required>

            <br><br>

            <label for="email">Email:</label>

            <input
                type="email"
                id="email"
                name="email"
                required>

            <br><br>

            <label for="password">Password:</label>

            <input
                type="password"
                id="password"
                name="password"
                required>

        </fieldset>

        <br>

        <fieldset>

            <legend>Personal Information</legend>

            <label for="fname">First Name:</label>

            <input
                type="text"
                id="fname"
                name="fname">

            <br><br>

            <label for="lname">Last Name:</label>

            <input
                type="text"
                id="lname"
                name="lname">

            <br><br>

            <label for="birthday">Birthday:</label>

            <input
                type="date"
                id="birthday"
                name="birthday">

            <br><br>

            <label for="phone">Phone Number:</label>

            <input
                type="tel"
                id="phone"
                name="phone">

            <br><br>

            <p>Gender:</p>

            <input
                type="radio"
                id="male"
                name="gender"
                value="male">

            <label for="male">Male</label>

            <input
                type="radio"
                id="female"
                name="gender"
                value="female">

            <label for="female">Female</label>

        </fieldset>

        <br>

        <fieldset>

            <legend>Skills and Preferences</legend>

            <p>Programming Skills:</p>

            <input
                type="checkbox"
                id="html"
                name="skills"
                value="HTML">

            <label for="html">HTML</label>

            <br>

            <input
                type="checkbox"
                id="css"
                name="skills"
                value="CSS">

            <label for="css">CSS</label>

            <br>

            <input
                type="checkbox"
                id="javascript"
                name="skills"
                value="JavaScript">

            <label for="javascript">JavaScript</label>

            <br><br>

            <label for="color">Favorite Color:</label>

            <input
                type="color"
                id="color"
                name="color"
                value="#0000ff">

            <br><br>

            <label for="experience">Experience Level:</label>

            <input
                type="range"
                id="experience"
                name="experience"
                min="0"
                max="10"
                value="5"
                oninput="result.value = this.value">

            <output name="result">5</output>

        </fieldset>

        <br>

        <fieldset>

            <legend>Additional Information</legend>

            <label for="website">Personal Website:</label>

            <input
                type="url"
                id="website"
                name="website">

            <br><br>

            <label for="photo">Profile Picture:</label>

            <input
                type="file"
                id="photo"
                name="photo"
                accept="image/*">

        </fieldset>

        <br>

        <input
            type="hidden"
            name="form_type"
            value="user_registration">

        <input type="submit" value="Register">

        <input type="reset" value="Reset">

    </form>

</body>

</html>
```

**نکته:** این پروژه فقط ساختار Frontend فرم را ایجاد می‌کند. برای ذخیره اطلاعات، مدیریت حساب کاربری و آپلود واقعی فایل‌ها به Backend نیاز دارید.

## **34. سوالات ارزیابی**

1. ویژگی `type` در عنصر `input` چه کاربردی دارد؟
    
2. مقدار پیش‌فرض `type` چیست؟
    
3. تفاوت `text` و `password` چیست؟
    
4. وظیفه `submit` چیست؟
    
5. دکمه `reset` چه تغییری در فرم ایجاد می‌کند؟
    
6. چرا Radio Buttonهای یک گروه باید `name` یکسان داشته باشند؟
    
7. تفاوت Radio و Checkbox چیست؟
    
8. ویژگی `checked` چه کاربردی دارد؟
    
9. تفاوت `button` و `submit` چیست؟
    
10. `color` چه نوع مقداری دریافت می‌کند؟
    
11. تفاوت `date` و `datetime-local` چیست؟
    
12. چرا استفاده از `email` بهتر از `text` برای دریافت ایمیل است؟
    
13. کاربرد `type="image"` چیست؟
    
14. چرا هنگام آپلود فایل به `multipart/form-data` نیاز داریم؟
    
15. آیا Hidden Input برای نگهداری اطلاعات محرمانه مناسب است؟
    
16. تفاوت `month` و `week` چیست؟
    
17. ویژگی `step` چه کاربردی دارد؟
    
18. تفاوت `number` و `range` چیست؟
    
19. تفاوت `tel` و `number` چیست؟
    
20. تفاوت `disabled` و `readonly` چیست؟
    
21. تفاوت `size` و `maxlength` چیست؟
    
22. ویژگی `pattern` چگونه به اعتبارسنجی ورودی کمک می‌کند؟
    

## **35. جمع‌بندی**

در این فصل با انواع مختلف عنصر `<input>` در HTML آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر داشته باشید:

- `text` برای دریافت متن ساده استفاده می‌شود.
    
- `password` برای دریافت رمز عبور با نمایش مخفی کاراکترها استفاده می‌شود.
    
- `submit` فرم را ارسال می‌کند.
    
- `reset` مقادیر فرم را به حالت اولیه بازمی‌گرداند.
    
- `radio` برای انتخاب فقط یک گزینه از یک گروه استفاده می‌شود.
    
- `checkbox` امکان انتخاب چند گزینه را فراهم می‌کند.
    
- `button` یک دکمه معمولی ایجاد می‌کند.
    
- `color` برای انتخاب رنگ استفاده می‌شود.
    
- `date` برای دریافت تاریخ کاربرد دارد.
    
- `datetime-local` تاریخ و زمان را دریافت می‌کند.
    
- `email` برای دریافت و بررسی اولیه قالب ایمیل استفاده می‌شود.
    
- `file` برای انتخاب فایل کاربرد دارد.
    
- `hidden` اطلاعاتی را بدون نمایش مستقیم در صفحه نگهداری می‌کند.
    
- `number` برای دریافت مقدار عددی استفاده می‌شود.
    
- `range` یک Slider برای انتخاب مقدار ایجاد می‌کند.
    
- `search` برای ایجاد فیلد جست‌وجو استفاده می‌شود.
    
- `tel` برای دریافت شماره تلفن مناسب است.
    
- `time` برای انتخاب زمان استفاده می‌شود.
    
- `url` برای دریافت آدرس اینترنتی کاربرد دارد.
    
- `month` و `week` برای انتخاب ماه و هفته استفاده می‌شوند.
    

همچنین یاد گرفتیم که ویژگی‌هایی مانند `min`، `max`، `step`، `required`، `pattern` و `checked` امکان کنترل و محدودکردن مقادیر ورودی را فراهم می‌کنند.

--> پایان فصل 4 مبحث HTML Input Types