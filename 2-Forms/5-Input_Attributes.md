# **فصل 5: HTML Input Attributes**

## **1. مقدمه**

در فصل قبل با انواع مختلف عنصر `<input>` آشنا شدیم. یاد گرفتیم که با استفاده از ویژگی `type` می‌توان ورودی‌های مختلفی مانند متن، ایمیل، رمز عبور، تاریخ، عدد، فایل و موارد دیگر ایجاد کرد.

در این فصل با ویژگی‌های (Attributes) عنصر `<input>` آشنا می‌شویم.

این ویژگی‌ها به ما کمک می‌کنند رفتار فیلدهای ورودی را کنترل کنیم؛ برای مثال:

- تعیین مقدار اولیه فیلد
    
- جلوگیری از تغییر مقدار ورودی
    
- غیرفعال‌کردن یک فیلد
    
- محدودکردن تعداد کاراکترها
    
- تعیین حداقل و حداکثر مقدار
    
- اجباری‌کردن تکمیل فیلد
    
- تعیین الگوی مجاز ورودی
    
- نمایش راهنمایی داخل فیلد
    
- فعال‌کردن تکمیل خودکار
    
- ایجاد فهرست پیشنهادها برای ورودی
    

**Syntax:**

```
<input
    type="text"
    name="username"
    value="John"
    placeholder="Enter your username"
    required>
```

در این مثال:

- `type`: نوع ورودی را مشخص می‌کند.
    
- `name`: نام فیلد را مشخص می‌کند.
    
- `value`: مقدار اولیه فیلد را تعیین می‌کند.
    
- `placeholder`: راهنمایی کوتاهی داخل فیلد نمایش می‌دهد.
    
- `required`: تکمیل فیلد را اجباری می‌کند.
    

## **2. Value Attribute**

value

ویژگی `value` برای تعیین مقدار اولیه (Initial Value) یک فیلد ورودی استفاده می‌شود.

وقتی صفحه بارگذاری می‌شود، مقدار مشخص‌شده در این ویژگی داخل فیلد نمایش داده خواهد شد.

**Syntax:**

```
<input type="text" name="username" value="John">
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

</form>
```

در این مثال:

- مقدار اولیه فیلد اول `John` است.
    
- مقدار اولیه فیلد دوم `Doe` است.
    
- کاربر می‌تواند این مقادیر را تغییر دهد.
    

### **کاربردهای value**

- تعیین مقدار اولیه فرم
    
- نمایش اطلاعات قبلی کاربر هنگام ویرایش پروفایل
    
- قرار دادن مقدار پیش‌فرض در فیلدها
    
- تعیین مقدار اولیه برای ورودی‌های عددی و سایر انواع ورودی
    

**مثال با number:**

```
<input
    type="number"
    name="age"
    min="18"
    max="100"
    value="25">
```

در این مثال مقدار اولیه فیلد عددی `25` است.

**نکته:** ویژگی `value` با `placeholder` متفاوت است. مقدار `value` یک مقدار واقعی برای فیلد تعیین می‌کند، اما `placeholder` فقط یک راهنمای موقت است.

## **3. Readonly Attribute**

readonly

ویژگی `readonly` برای فقط‌خواندنی‌کردن (Read-only) یک فیلد ورودی استفاده می‌شود.

وقتی این ویژگی را به یک Input اضافه کنیم:

- کاربر نمی‌تواند مقدار فیلد را تغییر دهد.
    
- کاربر می‌تواند با استفاده از صفحه‌کلید به فیلد دسترسی پیدا کند.
    
- کاربر می‌تواند متن داخل فیلد را انتخاب و کپی کند.
    
- مقدار فیلد هنگام ارسال فرم ارسال می‌شود.
    

**Syntax:**

```
<input type="text" name="username" value="John" readonly>
```

**مثال:**

```
<form>

    <label for="fname">First Name:</label>
    <input
        type="text"
        id="fname"
        name="fname"
        value="John"
        readonly>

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

در این مثال:

- مقدار فیلد First Name برابر `John` است و قابل تغییر نیست.
    
- مقدار فیلد Last Name قابل تغییر است.
    
- هر دو مقدار هنگام ارسال فرم ارسال می‌شوند.
    

### **کاربردهای readonly**

- نمایش شناسه‌ای که نباید توسط کاربر تغییر کند.
    
- نمایش اطلاعات محاسبه‌شده
    
- نمایش اطلاعات حساب کاربری در فرم ویرایش
    
- نمایش مقادیر ثابت در یک فرم
    

**نکته مهم:** `readonly` فقط از ویرایش مستقیم فیلد در رابط کاربری جلوگیری می‌کند. کاربر همچنان می‌تواند درخواست HTTP را دست‌کاری کند؛ بنابراین نباید برای امنیت یا کنترل دسترسی به آن اعتماد کرد.

## **4. Disabled Attribute**

disabled

ویژگی `disabled` برای غیرفعال‌کردن یک فیلد ورودی استفاده می‌شود.

وقتی این ویژگی را به یک Input اضافه کنیم:

- کاربر نمی‌تواند از فیلد استفاده کند.
    
- فیلد معمولاً ظاهر غیرفعال پیدا می‌کند.
    
- فیلد معمولاً نمی‌تواند Focus دریافت کند.
    
- مقدار فیلد هنگام ارسال فرم ارسال نمی‌شود.
    

**Syntax:**

```
<input type="text" name="username" value="John" disabled>
```

**مثال:**

```
<form>

    <label for="fname">First Name:</label>
    <input
        type="text"
        id="fname"
        name="fname"
        value="John"
        disabled>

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

در این مثال:

- فیلد First Name غیرفعال است.
    
- فیلد Last Name قابل ویرایش است.
    
- هنگام ارسال فرم فقط مقدار Last Name ارسال می‌شود.
    

### **کاربردهای disabled**

- غیرفعال‌کردن موقت یک فیلد
    
- جلوگیری از تعامل کاربر با یک گزینه
    
- غیرفعال‌کردن دکمه ارسال هنگام پردازش اطلاعات
    
- نمایش فیلدی که در شرایط فعلی قابل استفاده نیست
    

**نکته:** اگر می‌خواهید مقدار یک فیلد قابل ویرایش نباشد، اما هنگام ارسال فرم نیز ارسال شود، از `readonly` استفاده کنید؛ نه `disabled`.

## **5. تفاوت Readonly و Disabled**

این دو ویژگی ممکن است در ظاهر مشابه باشند، اما رفتار متفاوتی دارند.

|ویژگی|readonly|disabled|
|---|---|---|
|امکان ویرایش مقدار|خیر|خیر|
|امکان انتخاب و کپی متن|بله|معمولاً خیر|
|دریافت Focus با Tab|بله|خیر|
|ارسال مقدار همراه فرم|بله|خیر|
|امکان تعامل کاربر|محدود|غیرفعال|
|کاربرد اصلی|نمایش مقدار غیرقابل‌ویرایش|غیرفعال‌کردن کامل فیلد|

**مثال:**

```
<form>

    <label for="readonlyField">Readonly:</label>
    <input
        type="text"
        id="readonlyField"
        name="readonlyField"
        value="This value will be submitted"
        readonly>

    <br><br>

    <label for="disabledField">Disabled:</label>
    <input
        type="text"
        id="disabledField"
        name="disabledField"
        value="This value will not be submitted"
        disabled>

    <br><br>

    <input type="submit" value="Submit">

</form>
```

در این مثال مقدار فیلد Readonly ارسال می‌شود، اما مقدار فیلد Disabled ارسال نخواهد شد.

## **6. Size Attribute**

size

ویژگی `size` عرض قابل مشاهده یک فیلد ورودی را بر اساس تعداد تقریبی کاراکترها مشخص می‌کند.

به‌صورت پیش‌فرض مقدار `size` برابر `20` است.

**Syntax:**

```
<input type="text" name="username" size="30">
```

**مثال:**

```
<form>

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        size="50">

    <br><br>

    <label for="pin">PIN:</label>

    <input
        type="text"
        id="pin"
        name="pin"
        size="4">

</form>
```

در این مثال:

- عرض فیلد First Name برای نمایش تقریبی 50 کاراکتر تنظیم شده است.
    
- عرض فیلد PIN برای نمایش تقریبی 4 کاراکتر تنظیم شده است.
    

### **انواع Input پشتیبانی‌کننده از size**

این ویژگی برای انواع زیر کاربرد دارد:

- `text`
    
- `search`
    
- `tel`
    
- `url`
    
- `email`
    
- `password`
    

**نکته مهم:** `size` تعداد کاراکترهای قابل ورود را محدود نمی‌کند؛ فقط عرض قابل مشاهده فیلد را تنظیم می‌کند.

برای محدودکردن تعداد کاراکترها باید از `maxlength` استفاده کنید.

## **7. Maxlength Attribute**

maxlength

ویژگی `maxlength` حداکثر تعداد کاراکترهایی را مشخص می‌کند که کاربر می‌تواند در یک فیلد وارد کند.

**Syntax:**

```
<input type="text" name="username" maxlength="20">
```

در این مثال کاربر نمی‌تواند بیشتر از 20 کاراکتر وارد کند.

**مثال:**

```
<form>

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        size="50">

    <br><br>

    <label for="pin">PIN:</label>

    <input
        type="text"
        id="pin"
        name="pin"
        maxlength="4"
        size="4">

</form>
```

در این مثال:

- عرض فیلد PIN برابر 4 کاراکتر تنظیم شده است.
    
- حداکثر تعداد کاراکترهای قابل ورود نیز 4 است.
    

### **تفاوت maxlength و size**

|ویژگی|کاربرد|
|---|---|
|`size`|تعیین عرض ظاهری فیلد|
|`maxlength`|محدودکردن تعداد کاراکترهای ورودی|

**مثال:**

```
<input
    type="text"
    name="username"
    size="30"
    maxlength="10">
```

در این مثال:

- عرض فیلد برای نمایش تقریبی 30 کاراکتر تنظیم شده است.
    
- کاربر حداکثر می‌تواند 10 کاراکتر وارد کند.
    

**نکته تکمیلی:** ویژگی `maxlength` به‌تنهایی پیام توضیحی یا هشدار اختصاصی نمایش نمی‌دهد. اگر بخواهید هنگام نزدیک‌شدن کاربر به محدودیت، تعداد کاراکترهای باقی‌مانده را نشان دهید، می‌توانید از JavaScript استفاده کنید.

## **8. Min و Max Attributes**

min / max

ویژگی‌های `min` و `max` برای تعیین حداقل و حداکثر مقدار مجاز یک فیلد استفاده می‌شوند.

- `min`: حداقل مقدار مجاز را مشخص می‌کند.
    
- `max`: حداکثر مقدار مجاز را مشخص می‌کند.
    

این ویژگی‌ها برای ورودی‌های عددی، محدوده‌ای و تاریخ کاربرد دارند.

**Syntax:**

```
<input
    type="number"
    name="quantity"
    min="1"
    max="10">
```

در این مثال مقدار ورودی باید بین `1` و `10` باشد.

### **انواع Input پشتیبانی‌کننده از min و max**

- `number`
    
- `range`
    
- `date`
    
- `datetime-local`
    
- `month`
    
- `time`
    
- `week`
    

### **مثال با Number**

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

    <input type="submit" value="Submit">

</form>
```

در این مثال کاربر باید عددی بین `1` و `5` وارد کند.

### **مثال با Date**

```
<form>

    <label for="datemax">
        Enter a date before 1980-01-01:
    </label>

    <input
        type="date"
        id="datemax"
        name="datemax"
        max="1979-12-31">

    <br><br>

    <label for="datemin">
        Enter a date after 2000-01-01:
    </label>

    <input
        type="date"
        id="datemin"
        name="datemin"
        min="2000-01-02">

</form>
```

در این مثال:

- تاریخ فیلد اول نباید از `1979-12-31` بیشتر باشد.
    
- تاریخ فیلد دوم نباید قبل از `2000-01-02` باشد.
    

**نکته:** `min` و `max` محدودیت‌های اعتبارسنجی HTML ایجاد می‌کنند. برای اطمینان از معتبر بودن داده‌ها، Backend نیز باید این مقادیر را بررسی کند.

## **9. Multiple Attribute**

multiple

ویژگی `multiple` اجازه می‌دهد کاربر بیش از یک مقدار را در یک فیلد ورودی وارد یا انتخاب کند.

این ویژگی برای دو نوع Input کاربرد دارد:

- `email`
    
- `file`
    

**Syntax:**

```
<input type="file" name="files" multiple>
```

### **مثال با File**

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

    <br><br>

    <input type="submit" value="Upload">

</form>
```

در این مثال کاربر می‌تواند چند فایل را به‌صورت هم‌زمان انتخاب کند.

### **مثال با Email**

```
<form>

    <label for="emails">Enter Email Addresses:</label>

    <input
        type="email"
        id="emails"
        name="emails"
        multiple>

    <input type="submit" value="Submit">

</form>
```

در این مثال کاربر می‌تواند چند آدرس ایمیل را در یک فیلد وارد کند.

معمولاً آدرس‌ها با کاما از یکدیگر جدا می‌شوند.

مثال:

```
john@example.com, jane@example.com
```

**نکته:** استفاده از `multiple` به معنای ایجاد چند فیلد مستقل نیست؛ بلکه یک فیلد امکان دریافت چند مقدار را پیدا می‌کند.

## **10. Pattern Attribute**

pattern

ویژگی `pattern` برای تعیین الگوی مجاز ورودی (Input Pattern) استفاده می‌شود.

این ویژگی یک عبارت منظم (Regular Expression یا Regex) دریافت می‌کند و مقدار واردشده توسط کاربر را هنگام اعتبارسنجی فرم با آن مقایسه می‌کند.

اگر مقدار واردشده با الگو مطابقت نداشته باشد، مرورگر می‌تواند از ارسال فرم جلوگیری کند.

**Syntax:**

```
<input
    type="text"
    name="code"
    pattern="[A-Z]{3}">
```

در این مثال مقدار ورودی باید دقیقاً شامل 3 حرف بزرگ انگلیسی باشد.

### **انواع Input پشتیبانی‌کننده از pattern**

- `text`
    
- `date`
    
- `search`
    
- `url`
    
- `tel`
    
- `email`
    
- `password`
    

### **مثال: کد کشور**

```
<form>

    <label for="country_code">Country Code:</label>

    <input
        type="text"
        id="country_code"
        name="country_code"
        pattern="[A-Za-z]{3}"
        title="Three letter country code">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- `[A-Za-z]` یعنی یک حرف انگلیسی کوچک یا بزرگ.
    
- `{3}` یعنی دقیقاً 3 بار تکرار.
    
- در نتیجه مقدار باید شامل 3 حرف انگلیسی باشد.
    

مقادیر معتبر:

```
USA
IRN
FRA
GBR
```

مقادیر نامعتبر:

```
US
USA1
123
ABCD
```

### **مثال: شماره تلفن**

```
<form>

    <label for="phone">Phone Number:</label>

    <input
        type="tel"
        id="phone"
        name="phone"
        pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}"
        title="Enter phone number in this format: 123-45-678">

    <input type="submit" value="Submit">

</form>
```

مقدار مورد انتظار:

```
123-45-678
```

### **مثال: کد کاربری**

فرض کنید می‌خواهیم یک کد کاربری با قالب 3 حرف بزرگ و 4 عدد دریافت کنیم.

```
<form>

    <label for="usercode">User Code:</label>

    <input
        type="text"
        id="usercode"
        name="usercode"
        pattern="[A-Z]{3}[0-9]{4}"
        title="Format: ABC1234">

    <input type="submit" value="Submit">

</form>
```

مقدار معتبر:

```
ABC1234
```

### **Title Attribute در کنار Pattern**

بهتر است از ویژگی `title` در کنار `pattern` استفاده کنید.

`title` توضیحی درباره قالب مورد انتظار به کاربر ارائه می‌دهد.

```
<input
    type="text"
    name="country_code"
    pattern="[A-Za-z]{3}"
    title="Enter exactly three English letters">
```

**نکته امنیتی:** اعتبارسنجی با `pattern` فقط در مرورگر انجام می‌شود و قابل دورزدن است. اطلاعات دریافتی باید در سمت سرور نیز بررسی شوند.

## **11. Placeholder Attribute**

placeholder

ویژگی `placeholder` برای نمایش یک راهنمای کوتاه داخل فیلد ورودی استفاده می‌شود.

این راهنما قبل از واردکردن مقدار توسط کاربر نمایش داده می‌شود و معمولاً پس از شروع ورود اطلاعات ناپدید می‌شود.

**Syntax:**

```
<input
    type="text"
    name="username"
    placeholder="Enter your username">
```

**مثال:**

```
<form>

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        placeholder="Enter your username">

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        placeholder="example@gmail.com">

</form>
```

در این مثال:

- داخل فیلد Username عبارت `Enter your username` نمایش داده می‌شود.
    
- داخل فیلد Email عبارت `example@gmail.com` نمایش داده می‌شود.
    
- این مقادیر صرفاً راهنما هستند و به‌عنوان مقدار واقعی فیلد ارسال نمی‌شوند.
    

### **انواع Input پشتیبانی‌کننده از placeholder**

- `text`
    
- `search`
    
- `url`
    
- `number`
    
- `tel`
    
- `email`
    
- `password`
    

### **مثال همراه با Pattern**

```
<form>

    <label for="phone">Phone Number:</label>

    <input
        type="tel"
        id="phone"
        name="phone"
        placeholder="123-45-678"
        pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- `placeholder` قالب مورد انتظار را به کاربر نشان می‌دهد.
    
- `pattern` قالب ورودی را بررسی می‌کند.
    

### **تفاوت Placeholder و Value**

|ویژگی|placeholder|value|
|---|---|---|
|کاربرد|نمایش راهنمای موقت|تعیین مقدار واقعی|
|مقدار اولیه فیلد|خیر|بله|
|هنگام تایپ کاربر|معمولاً ناپدید می‌شود|مقدار قابل ویرایش است|
|ارسال همراه فرم|خیر|بله، در صورت موفق بودن کنترل|
|کاربرد اصلی|راهنمای ورود اطلاعات|تعیین مقدار ورودی|

**مثال:**

```
<input
    type="text"
    name="username"
    value="John"
    placeholder="Enter username">
```

در این مثال چون فیلد از ابتدا دارای مقدار `John` است، Placeholder نمایش داده نمی‌شود.

**نکته مهم در Accessibility:**

از Placeholder به‌عنوان جایگزین `label` استفاده نکنید. بهتر است برای هر فیلد یک Label مشخص داشته باشید؛ زیرا Placeholder پس از ورود اطلاعات ناپدید می‌شود و ممکن است برای برخی کاربران خوانایی مناسبی نداشته باشد.

## **12. Required Attribute**

required

ویژگی `required` مشخص می‌کند که تکمیل یک فیلد ورودی قبل از ارسال فرم اجباری است.

اگر کاربر فیلد اجباری را خالی بگذارد، مرورگر معمولاً از ارسال فرم جلوگیری می‌کند و پیام اعتبارسنجی نمایش می‌دهد.

**Syntax:**

```
<input type="text" name="username" required>
```

**مثال:**

```
<form>

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        required>

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        required>

    <br><br>

    <input type="submit" value="Register">

</form>
```

در این مثال:

- فیلد Username اجباری است.
    
- فیلد Email نیز اجباری است.
    
- اگر یکی از آن‌ها خالی باشد، مرورگر از ارسال فرم جلوگیری می‌کند.
    

### **انواع Input پشتیبانی‌کننده از required**

- `text`
    
- `search`
    
- `url`
    
- `tel`
    
- `email`
    
- `password`
    
- انواع ورودی تاریخ
    
- `number`
    
- `checkbox`
    
- `radio`
    
- `file`
    

### **Required در Checkbox**

```
<form>

    <input
        type="checkbox"
        id="terms"
        name="terms"
        value="accepted"
        required>

    <label for="terms">
        I accept the terms and conditions.
    </label>

    <br><br>

    <input type="submit" value="Submit">

</form>
```

در این مثال کاربر باید Checkbox را انتخاب کند تا بتواند فرم را ارسال کند.

### **Required در Radio**

```
<form>

    <p>Choose your gender:</p>

    <input
        type="radio"
        id="male"
        name="gender"
        value="male"
        required>

    <label for="male">Male</label>

    <br>

    <input
        type="radio"
        id="female"
        name="gender"
        value="female">

    <label for="female">Female</label>

    <br><br>

    <input type="submit" value="Submit">

</form>
```

در یک گروه Radio، اگر یک گزینه دارای `required` باشد، کاربر باید یکی از گزینه‌های آن گروه را انتخاب کند.

**نکته:** `required` اعتبارسنجی سمت مرورگر را فعال می‌کند، اما برای اطمینان از کامل‌بودن اطلاعات باید Backend نیز داده‌ها را بررسی کند.

## **13. Step Attribute**

step

ویژگی `step` فاصله مجاز میان مقادیر یک فیلد ورودی را مشخص می‌کند.

این ویژگی تعیین می‌کند مقدار ورودی با چه فاصله‌ای می‌تواند افزایش یا کاهش پیدا کند.

**Syntax:**

```
<input
    type="number"
    name="quantity"
    step="5">
```

در این مثال مقدار ورودی در گام‌های 5 واحدی تغییر می‌کند.

### **مثال با Number**

```
<form>

    <label for="points">Points:</label>

    <input
        type="number"
        id="points"
        name="points"
        step="3">

    <input type="submit" value="Submit">

</form>
```

در این مثال مقادیر مجاز بر اساس گام 3 می‌توانند شامل موارد زیر باشند:

```
-6
-3
0
3
6
9
12
15
```

### **استفاده از min و max و step**

می‌توان این ویژگی‌ها را با یکدیگر ترکیب کرد.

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
        value="20">

    <input type="submit" value="Submit">

</form>
```

در این مثال:

- حداقل مقدار `0` است.
    
- حداکثر مقدار `100` است.
    
- فاصله میان مقادیر `10` است.
    
- مقدار اولیه `20` است.
    

مقادیر معتبر:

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

### **Step برای مقادیر اعشاری**

```
<input
    type="number"
    name="price"
    min="0"
    max="100"
    step="0.5">
```

در این مثال مقدار می‌تواند با فاصله‌های `0.5` تغییر کند.

مقادیر نمونه:

```
0
0.5
1
1.5
2
2.5
```

### **انواع Input پشتیبانی‌کننده از step**

- `number`
    
- `range`
    
- `date`
    
- `datetime-local`
    
- `month`
    
- `time`
    
- `week`
    

## **14. Autofocus Attribute**

autofocus

ویژگی `autofocus` مشخص می‌کند که یک فیلد هنگام بارگذاری صفحه به‌صورت خودکار Focus دریافت کند.

Focus به معنای فعال‌شدن یک عنصر برای تعامل کاربر است.

برای مثال وقتی یک فیلد Focus دارد، کاربر می‌تواند بدون کلیک روی آن شروع به تایپ کند.

**Syntax:**

```
<input type="text" name="username" autofocus>
```

**مثال:**

```
<form>

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        autofocus>

    <br><br>

    <label for="lname">Last Name:</label>

    <input
        type="text"
        id="lname"
        name="lname">

</form>
```

در این مثال پس از بارگذاری صفحه، فیلد First Name به‌صورت خودکار Focus دریافت می‌کند.

### **کاربردهای autofocus**

- فرم ورود کاربران
    
- فرم جست‌وجو
    
- فرم‌های کوتاه و ساده
    
- فیلد اصلی یک صفحه
    

**نکات مهم:**

- بهتر است در هر صفحه فقط یک عنصر به‌صورت خودکار Focus دریافت کند.
    
- استفاده بیش از حد از `autofocus` ممکن است تجربه کاربری را مختل کند.
    
- در صفحات دارای محتوای زیاد، انتقال خودکار Focus ممکن است برای کاربران صفحه‌خوان یا صفحه‌کلید گیج‌کننده باشد.
    

## **15. Height و Width Attributes**

height / width

ویژگی‌های `height` و `width` برای تعیین ارتفاع و عرض یک عنصر `<input>` از نوع `image` استفاده می‌شوند.

این ویژگی‌ها اندازه تصویر مورد استفاده به‌عنوان دکمه ارسال فرم را مشخص می‌کنند.

**Syntax:**

```
<input
    type="image"
    src="submit.png"
    alt="Submit"
    width="48"
    height="48">
```

در این مثال:

- `src`: مسیر تصویر را مشخص می‌کند.
    
- `alt`: متن جایگزین تصویر را مشخص می‌کند.
    
- `width`: عرض تصویر را مشخص می‌کند.
    
- `height`: ارتفاع تصویر را مشخص می‌کند.
    

**مثال:**

```
<form action="/submit" method="post">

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

    <input
        type="image"
        src="submit.png"
        alt="Submit"
        width="48"
        height="48">

</form>
```

### **چرا تعیین width و height مهم است؟**

وقتی ابعاد تصویر مشخص باشند، مرورگر می‌تواند فضای موردنیاز آن را قبل از بارگذاری تصویر رزرو کند.

در نتیجه احتمال جابه‌جایی ناخواسته عناصر صفحه هنگام بارگذاری کاهش پیدا می‌کند.

این موضوع به بهبود پایداری چیدمان صفحه (Layout Stability) کمک می‌کند.

**نکته:** `height` و `width` در این مبحث برای `input type="image"` استفاده می‌شوند. برای تنظیم اندازه سایر Inputها معمولاً از CSS استفاده می‌کنیم.

## **16. List Attribute**

list

ویژگی `list` برای اتصال یک عنصر `<input>` به یک عنصر `<datalist>` استفاده می‌شود.

عنصر `datalist` مجموعه‌ای از گزینه‌های از پیش تعریف‌شده را در اختیار کاربر قرار می‌دهد.

این گزینه‌ها هنگام ورود اطلاعات می‌توانند به‌صورت پیشنهاد (Suggestions) نمایش داده شوند.

**Syntax:**

```
<input list="options">

<datalist id="options">
    <option value="Option 1">
    <option value="Option 2">
    <option value="Option 3">
</datalist>
```

در این ساختار:

- `list`: به شناسه یک Datalist اشاره می‌کند.
    
- `datalist`: مجموعه گزینه‌های پیشنهادی را تعریف می‌کند.
    
- `id`: شناسه Datalist است.
    
- `option`: هر گزینه پیشنهادی را مشخص می‌کند.
    

**مثال:**

```
<form>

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

</form>
```

در این مثال:

- کاربر می‌تواند نام مرورگر را تایپ کند.
    
- مرورگر گزینه‌های موجود در Datalist را پیشنهاد می‌دهد.
    
- کاربر می‌تواند یکی از گزینه‌ها را انتخاب کند یا مقدار دیگری وارد کند.
    

### **تفاوت datalist و select**

این دو عنصر برای ارائه گزینه‌های قابل انتخاب استفاده می‌شوند، اما رفتار متفاوتی دارند.

|ویژگی|datalist|select|
|---|---|---|
|امکان تایپ مقدار دلخواه|بله|به‌صورت پیش‌فرض خیر|
|نمایش گزینه‌های پیشنهادی|بله|بله|
|محدودبودن انتخاب به گزینه‌ها|خیر|بله|
|اتصال به input|با ویژگی list|یک عنصر مستقل|
|کاربرد اصلی|پیشنهاد مقادیر|انتخاب از گزینه‌های مشخص|

**مثال با Select:**

```
<label for="browser">Choose your browser:</label>

<select id="browser" name="browser">

    <option value="chrome">Chrome</option>
    <option value="firefox">Firefox</option>
    <option value="edge">Edge</option>

</select>
```

**مثال با Datalist:**

```
<label for="browser">Choose your browser:</label>

<input
    type="text"
    id="browser"
    name="browser"
    list="browsers">

<datalist id="browsers">

    <option value="Chrome">
    <option value="Firefox">
    <option value="Edge">

</datalist>
```

در مثال دوم کاربر علاوه بر انتخاب پیشنهادها، می‌تواند مقدار دیگری نیز وارد کند.

**نکته:** گزینه‌های Datalist محدودیت امنیتی یا اعتبارسنجی قطعی ایجاد نمی‌کنند. اگر فقط انتخاب از میان گزینه‌های مشخص مجاز است، از `select` استفاده کنید.

## **17. Autocomplete Attribute**

autocomplete

ویژگی `autocomplete` مشخص می‌کند که مرورگر اجازه داشته باشد مقادیر قبلی کاربر را برای تکمیل خودکار فیلد پیشنهاد دهد یا خیر.

وقتی کاربر شروع به تایپ در یک فیلد می‌کند، مرورگر می‌تواند بر اساس اطلاعات قبلی گزینه‌هایی برای تکمیل فیلد نمایش دهد.

**Syntax:**

```
<input
    type="text"
    name="username"
    autocomplete="on">
```

این ویژگی می‌تواند روی عنصر `<form>` یا برخی عناصر `<input>` قرار بگیرد.

### **مقادیر autocomplete**

|مقدار|کاربرد|
|---|---|
|`on`|فعال‌کردن قابلیت تکمیل خودکار|
|`off`|غیرفعال‌کردن درخواست تکمیل خودکار|

### **مثال: فعال‌کردن Autocomplete برای فرم**

```
<form action="/submit" method="post" autocomplete="on">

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

    <input type="submit" value="Submit">

</form>
```

در این مثال قابلیت Autocomplete برای فرم فعال شده است.

### **غیرفعال‌کردن Autocomplete برای یک فیلد**

می‌توان مقدار این ویژگی را برای یک فیلد به‌صورت جداگانه تغییر داد.

```
<form autocomplete="on">

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname">

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        autocomplete="off">

</form>
```

در این مثال:

- Autocomplete برای فرم فعال است.
    
- برای فیلد Email مقدار `off` تعیین شده است.
    

### **انواع Input پشتیبانی‌کننده از autocomplete**

- `text`
    
- `search`
    
- `url`
    
- `tel`
    
- `email`
    
- `password`
    
- ورودی‌های تاریخ
    
- `range`
    
- `color`
    

**نکته تکمیلی:** در پروژه‌های واقعی می‌توان از مقادیر دقیق‌تری مانند `given-name`، `family-name`، `email`، `username` و `current-password` نیز برای مشخص‌کردن نوع داده مورد انتظار استفاده کرد.

مثال:

```
<form>

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        autocomplete="given-name">

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        autocomplete="email">

</form>
```

**نکته:** `autocomplete="off"` همیشه تضمین نمی‌کند که مرورگر یا Password Manager هیچ پیشنهادی نمایش ندهد. رفتار نهایی ممکن است به مرورگر و تنظیمات کاربر بستگی داشته باشد.

## **18. HTML Form و Input Elements**

در HTML برای ساخت فرم‌ها و دریافت اطلاعات از کاربران، عناصر مختلفی وجود دارند.

در این فصل دو عنصر اصلی را بررسی کردیم:

### **عنصر form**

عنصر `<form>` برای تعریف یک فرم HTML استفاده می‌شود.

این عنصر محدوده‌ای را مشخص می‌کند که کنترل‌های ورودی در آن قرار می‌گیرند و اطلاعات آن‌ها می‌تواند ارسال شود.

**Syntax:**

```
<form action="/submit" method="post">

    <!-- Form Controls -->

</form>
```

### **عنصر input**

عنصر `<input>` برای ایجاد کنترل‌های ورودی استفاده می‌شود.

با تغییر ویژگی `type` می‌توان انواع مختلفی از ورودی‌ها ایجاد کرد.

**Syntax:**

```
<input type="text" name="username">
```

### **تفاوت form و input**

|عنصر|وظیفه|
|---|---|
|`<form>`|تعریف ساختار و محدوده فرم|
|`<input>`|ایجاد فیلد یا کنترل ورودی|

**مثال ترکیبی:**

```
<form action="/register" method="post">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        required>

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        required>

    <br><br>

    <input type="submit" value="Register">

</form>
```

در این مثال:

- `form` محدوده فرم را مشخص می‌کند.
    
- `input` فیلدهای دریافت اطلاعات را ایجاد می‌کند.
    
- `required` تکمیل فیلدها را اجباری می‌کند.
    
- `submit` اطلاعات فرم را ارسال می‌کند.
    

## **19. جدول جامع Input Attributes**

در این فصل با ویژگی‌های متعددی آشنا شدیم. جدول زیر مروری سریع بر آن‌ها ارائه می‌دهد.

|Attribute|کاربرد|
|---|---|
|`value`|تعیین مقدار اولیه فیلد|
|`readonly`|فقط‌خواندنی‌کردن فیلد|
|`disabled`|غیرفعال‌کردن فیلد|
|`size`|تعیین عرض قابل مشاهده فیلد|
|`maxlength`|تعیین حداکثر تعداد کاراکتر|
|`min`|تعیین حداقل مقدار|
|`max`|تعیین حداکثر مقدار|
|`multiple`|امکان ورود یا انتخاب چند مقدار|
|`pattern`|تعیین الگوی مجاز ورودی|
|`placeholder`|نمایش راهنمای کوتاه داخل فیلد|
|`required`|اجباری‌کردن تکمیل فیلد|
|`step`|تعیین فاصله مجاز میان مقادیر|
|`autofocus`|دریافت Focus هنگام بارگذاری صفحه|
|`height`|تعیین ارتفاع Input تصویری|
|`width`|تعیین عرض Input تصویری|
|`list`|اتصال Input به Datalist|
|`autocomplete`|کنترل پیشنهادهای تکمیل خودکار|

## **20. ترکیب چند Attribute در یک Input**

یکی از نکات مهم در HTML این است که می‌توان چند ویژگی را به‌صورت هم‌زمان برای یک فیلد استفاده کرد.

برای مثال:

```
<input
    type="number"
    name="age"
    min="18"
    max="100"
    step="1"
    value="25"
    required>
```

در این مثال:

- `type="number"` نوع ورودی را عددی می‌کند.
    
- `min="18"` حداقل مقدار را تعیین می‌کند.
    
- `max="100"` حداکثر مقدار را تعیین می‌کند.
    
- `step="1"` فاصله مجاز میان مقادیر را مشخص می‌کند.
    
- `value="25"` مقدار اولیه را تعیین می‌کند.
    
- `required` تکمیل فیلد را اجباری می‌کند.
    

### **مثال: فیلد نام کاربری**

```
<input
    type="text"
    name="username"
    minlength="3"
    maxlength="20"
    placeholder="Enter username"
    required
    autofocus>
```

در این مثال:

- حداقل طول نام کاربری 3 کاراکتر است.
    
- حداکثر طول آن 20 کاراکتر است.
    
- یک راهنما داخل فیلد نمایش داده می‌شود.
    
- تکمیل فیلد اجباری است.
    
- هنگام بارگذاری صفحه Focus دریافت می‌کند.
    

### **مثال: فیلد ایمیل**

```
<input
    type="email"
    name="email"
    placeholder="example@gmail.com"
    multiple
    required
    autocomplete="email">
```

در این مثال:

- نوع ورودی Email است.
    
- امکان ورود چند آدرس ایمیل وجود دارد.
    
- تکمیل فیلد اجباری است.
    
- مرورگر می‌تواند اطلاعات ایمیل را به‌صورت خودکار پیشنهاد دهد.
    

## **21. Input Validation و محدودیت‌های امنیتی**

یکی از کاربردهای مهم Input Attributes، اعتبارسنجی اطلاعات (Input Validation) است.

ویژگی‌هایی مانند `required`، `min`، `max`، `maxlength` و `pattern` می‌توانند از ورود برخی داده‌های نامعتبر جلوگیری کنند.

اما باید توجه داشته باشیم که اعتبارسنجی HTML به‌تنهایی برای امنیت کافی نیست.

### **اعتبارسنجی سمت مرورگر**

(Client-side Validation)

این نوع اعتبارسنجی در مرورگر کاربر انجام می‌شود.

مثال:

```
<form>

    <label for="age">Age:</label>

    <input
        type="number"
        id="age"
        name="age"
        min="18"
        max="100"
        required>

    <input type="submit" value="Submit">

</form>
```

در این مثال مرورگر بررسی می‌کند که:

- فیلد خالی نباشد.
    
- مقدار واردشده کمتر از `18` نباشد.
    
- مقدار واردشده بیشتر از `100` نباشد.
    

### **اعتبارسنجی سمت سرور**

(Server-side Validation)

در این روش اطلاعات پس از ارسال به سرور بررسی می‌شوند.

Backend باید اطلاعات دریافتی را دوباره بررسی کند؛ زیرا کاربر می‌تواند محدودیت‌های HTML را با ابزارهای مختلف دور بزند.

### **چرا Server-side Validation ضروری است؟**

فرض کنید یک فیلد برای دریافت سن طراحی کرده‌ایم:

```
<input
    type="number"
    name="age"
    min="18"
    max="100">
```

کاربر می‌تواند از ابزارهای توسعه‌دهنده مرورگر یا ارسال مستقیم درخواست HTTP، مقدار دیگری را به سرور ارسال کند.

برای مثال ممکن است مقدار `150` ارسال شود.

بنابراین Backend باید خودش بررسی کند که مقدار دریافت‌شده در محدوده مجاز قرار دارد.

**قانون مهم:**

اعتبارسنجی سمت مرورگر برای تجربه کاربری مناسب است؛ اما اعتبارسنجی سمت سرور برای امنیت و صحت داده‌ها ضروری است.

## **22. اشتباهات رایج**

### **اشتباه 1: استفاده از readonly به‌جای disabled**

اگر هدف شما غیرفعال‌کردن کامل یک فیلد باشد، `readonly` انتخاب مناسبی نیست.

کد:

```
<input
    type="text"
    name="username"
    value="John"
    readonly>
```

این فیلد همچنان قابل Focus است و مقدار آن نیز ارسال می‌شود.

برای غیرفعال‌کردن فیلد:

```
<input
    type="text"
    name="username"
    value="John"
    disabled>
```

### **اشتباه 2: استفاده از size برای محدودکردن تعداد کاراکترها**

کد نامناسب:

```
<input
    type="text"
    name="username"
    size="10">
```

این کد فقط عرض فیلد را تنظیم می‌کند.

کد مناسب:

```
<input
    type="text"
    name="username"
    maxlength="10">
```

### **اشتباه 3: استفاده از value به‌جای placeholder**

کد:

```
<input
    type="text"
    name="username"
    value="Enter your username">
```

در این حالت عبارت `Enter your username` مقدار واقعی فیلد است و ممکن است همراه فرم ارسال شود.

کد مناسب‌تر برای نمایش راهنما:

```
<input
    type="text"
    name="username"
    placeholder="Enter your username">
```

### **اشتباه 4: استفاده از placeholder به‌جای label**

کد نامناسب:

```
<input
    type="email"
    name="email"
    placeholder="Email">
```

کد مناسب‌تر:

```
<label for="email">Email:</label>

<input
    type="email"
    id="email"
    name="email"
    placeholder="example@gmail.com">
```

### **اشتباه 5: اعتماد کامل به pattern**

کد:

```
<input
    type="text"
    name="code"
    pattern="[A-Z]{3}[0-9]{3}">
```

این الگو فقط اعتبارسنجی سمت مرورگر را فراهم می‌کند.

برای امنیت و صحت داده‌ها، Backend نیز باید مقدار را بررسی کند.

### **اشتباه 6: تصور اینکه disabled مقدار را ارسال می‌کند**

کد:

```
<input
    type="text"
    name="username"
    value="John"
    disabled>
```

مقدار این فیلد در ارسال معمولی فرم شرکت نمی‌کند.

اگر باید مقدار ارسال شود، از `readonly` استفاده کنید یا مقدار را به روش مناسبی در ساختار فرم مدیریت کنید.

### **اشتباه 7: استفاده از autofocus برای چند فیلد**

استفاده از `autofocus` برای چند فیلد مختلف می‌تواند رفتار غیرمنتظره‌ای ایجاد کند.

بهتر است فقط فیلد اصلی صفحه Focus خودکار دریافت کند.

## **23. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Input Attribute|ویژگی ورودی|
|Initial Value|مقدار اولیه|
|Read-only|فقط‌خواندنی|
|Disabled|غیرفعال|
|Visible Width|عرض قابل مشاهده|
|Maximum Length|حداکثر طول|
|Minimum Value|حداقل مقدار|
|Maximum Value|حداکثر مقدار|
|Multiple Values|چند مقدار|
|Regular Expression|عبارت منظم|
|Pattern|الگو|
|Placeholder|متن راهنما|
|Required|اجباری|
|Step|گام یا فاصله تغییر|
|Autofocus|دریافت Focus خودکار|
|Focus|تمرکز یا فعال‌بودن عنصر|
|Height|ارتفاع|
|Width|عرض|
|Datalist|فهرست پیشنهادها|
|Suggestions|پیشنهادها|
|Autocomplete|تکمیل خودکار|
|Input Validation|اعتبارسنجی ورودی|
|Client-side|سمت کاربر|
|Server-side|سمت سرور|
|Accessibility|دسترس‌پذیری|
|Layout Stability|پایداری چیدمان|
|Developer Tools|ابزارهای توسعه‌دهنده|

## **24. تمرین‌ها**

### **تمرین 1: فیلد اطلاعات کاربر**

یک فرم طراحی کنید که شامل فیلدهای نام و نام خانوادگی باشد.

شرایط:

- مقدار اولیه نام `John` باشد.
    
- مقدار اولیه نام خانوادگی `Doe` باشد.
    
- فیلد نام فقط‌خواندنی باشد.
    
- فیلد نام خانوادگی قابل ویرایش باشد.
    
- یک دکمه Submit داشته باشد.
    

### **تمرین 2: محدودیت نام کاربری**

یک فیلد برای دریافت Username بسازید.

شرایط:

- حداقل 3 کاراکتر
    
- حداکثر 15 کاراکتر
    
- راهنمای `Enter your username`
    
- اجباری بودن فیلد
    
- دریافت Focus هنگام بارگذاری صفحه
    

### **تمرین 3: محدوده عددی**

یک فیلد برای دریافت سن طراحی کنید.

شرایط:

- نوع ورودی Number باشد.
    
- حداقل مقدار `18` باشد.
    
- حداکثر مقدار `60` باشد.
    
- مقدار اولیه `25` باشد.
    
- فاصله تغییر مقدار `1` باشد.
    

### **تمرین 4: اعتبارسنجی کد**

یک فیلد برای دریافت کد کاربری بسازید.

شرایط:

- کد باید شامل 2 حرف بزرگ انگلیسی و 4 عدد باشد.
    
- از `pattern` استفاده کنید.
    
- با `title` قالب مورد انتظار را توضیح دهید.
    
- فیلد اجباری باشد.
    

### **تمرین 5: Datalist**

یک فیلد برای انتخاب مرورگر طراحی کنید.

شرایط:

- از `input` استفاده کنید.
    
- یک `datalist` با حداقل 5 گزینه بسازید.
    
- با ویژگی `list` آن‌ها را به یکدیگر متصل کنید.
    
- کاربر بتواند علاوه بر پیشنهادها، مقدار دلخواه خود را وارد کند.
    

### **تمرین 6: آپلود چند فایل**

فرمی طراحی کنید که امکان انتخاب چند فایل را داشته باشد.

شرایط:

- از `type="file"` استفاده کنید.
    
- ویژگی `multiple` فعال باشد.
    
- روش ارسال فرم `post` باشد.
    
- `enctype` برابر `multipart/form-data` باشد.
    

### **تمرین 7: تکمیل خودکار**

یک فرم شامل نام، نام خانوادگی و ایمیل بسازید.

شرایط:

- Autocomplete برای کل فرم فعال باشد.
    
- برای فیلد Email مقدار `autocomplete="off"` تعیین شود.
    
- برای نام و نام خانوادگی از مقادیر مناسب Autocomplete استفاده کنید.
    

## **25. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<form>

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        value="John"
        readonly>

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

### **پاسخ تمرین 2**

```
<form>

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username"
        minlength="3"
        maxlength="15"
        placeholder="Enter your username"
        required
        autofocus>

    <input type="submit" value="Submit">

</form>
```

### **پاسخ تمرین 3**

```
<form>

    <label for="age">Age:</label>

    <input
        type="number"
        id="age"
        name="age"
        min="18"
        max="60"
        value="25"
        step="1">

    <input type="submit" value="Submit">

</form>
```

### **پاسخ تمرین 4**

```
<form>

    <label for="usercode">User Code:</label>

    <input
        type="text"
        id="usercode"
        name="usercode"
        pattern="[A-Z]{2}[0-9]{4}"
        title="Enter two uppercase letters followed by four digits"
        required>

    <input type="submit" value="Submit">

</form>
```

نمونه مقدار معتبر:

```
AB1234
```

### **پاسخ تمرین 5**

```
<form>

    <label for="browser">Choose your browser:</label>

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

### **پاسخ تمرین 6**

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

    <br><br>

    <input type="submit" value="Upload">

</form>
```

### **پاسخ تمرین 7**

```
<form autocomplete="on">

    <label for="fname">First Name:</label>

    <input
        type="text"
        id="fname"
        name="fname"
        autocomplete="given-name">

    <br><br>

    <label for="lname">Last Name:</label>

    <input
        type="text"
        id="lname"
        name="lname"
        autocomplete="family-name">

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        autocomplete="off">

    <br><br>

    <input type="submit" value="Submit">

</form>
```

## **26. Mini Project: طراحی فرم ثبت‌نام با Input Attributes**

در این پروژه یک فرم ثبت‌نام طراحی می‌کنیم که از ویژگی‌های مختلف Input استفاده کند.

**امکانات پروژه:**

- دریافت نام و نام خانوادگی
    
- دریافت نام کاربری با محدودیت طول
    
- دریافت ایمیل با Autocomplete
    
- دریافت رمز عبور با محدودیت الگو
    
- تعیین سن با محدوده مشخص
    
- انتخاب مهارت‌ها
    
- نمایش مقدار ثابت به‌صورت Readonly
    
- استفاده از Datalist برای پیشنهاد شهرها
    
- اجباری‌کردن فیلدهای ضروری
    

**کد پروژه:**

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
        autocomplete="on">

        <fieldset>

            <legend>Personal Information</legend>

            <label for="fname">First Name:</label>

            <input
                type="text"
                id="fname"
                name="fname"
                placeholder="Enter first name"
                autocomplete="given-name"
                required
                autofocus>

            <br><br>

            <label for="lname">Last Name:</label>

            <input
                type="text"
                id="lname"
                name="lname"
                placeholder="Enter last name"
                autocomplete="family-name"
                required>

            <br><br>

            <label for="age">Age:</label>

            <input
                type="number"
                id="age"
                name="age"
                min="18"
                max="100"
                value="25"
                required>

            <br><br>

            <label for="city">City:</label>

            <input
                type="text"
                id="city"
                name="city"
                list="cities">

            <datalist id="cities">

                <option value="Paris">
                <option value="London">
                <option value="Berlin">
                <option value="Tehran">
                <option value="Tokyo">

            </datalist>

        </fieldset>

        <br>

        <fieldset>

            <legend>Account Information</legend>

            <label for="username">Username:</label>

            <input
                type="text"
                id="username"
                name="username"
                minlength="3"
                maxlength="20"
                placeholder="Enter username"
                autocomplete="username"
                required>

            <br><br>

            <label for="email">Email:</label>

            <input
                type="email"
                id="email"
                name="email"
                placeholder="example@gmail.com"
                autocomplete="email"
                required>

            <br><br>

            <label for="password">Password:</label>

            <input
                type="password"
                id="password"
                name="password"
                pattern="(?=.*[A-Z])(?=.*[0-9]).{8,}"
                title="At least 8 characters, one uppercase letter and one number"
                autocomplete="new-password"
                required>

        </fieldset>

        <br>

        <fieldset>

            <legend>Preferences</legend>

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

        </fieldset>

        <br>

        <fieldset>

            <legend>Additional Information</legend>

            <label for="membership">Membership Type:</label>

            <input
                type="text"
                id="membership"
                name="membership"
                value="Free"
                readonly>

            <br><br>

            <label for="userId">User ID:</label>

            <input
                type="text"
                id="userId"
                name="userId"
                value="USER-1001"
                disabled>

        </fieldset>

        <br>

        <input type="submit" value="Register">

        <input type="reset" value="Reset">

    </form>

</body>

</html>
```

### **بررسی پروژه**

|ویژگی|کاربرد در پروژه|
|---|---|
|`placeholder`|نمایش راهنمای فیلدها|
|`required`|اجباری‌کردن اطلاعات|
|`min` و `max`|محدودکردن سن|
|`minlength` و `maxlength`|محدودکردن طول نام کاربری|
|`pattern`|بررسی قالب رمز عبور|
|`list`|اتصال فیلد شهر به Datalist|
|`autocomplete`|پیشنهاد اطلاعات قبلی|
|`readonly`|نمایش نوع عضویت بدون امکان ویرایش|
|`disabled`|غیرفعال‌کردن فیلد شناسه کاربر|
|`autofocus`|فعال‌کردن خودکار فیلد نام|

**نکته مهم:** این پروژه فقط ساختار HTML فرم را ایجاد می‌کند. برای ثبت واقعی کاربران، بررسی رمز عبور، ایجاد شناسه کاربری و ذخیره اطلاعات به Backend نیاز دارید. همچنین مقدار `USER-1001` در فیلد Disabled ارسال نمی‌شود.

## **27. سوالات ارزیابی**

1. ویژگی `value` چه کاربردی دارد؟
    
2. تفاوت `value` و `placeholder` چیست؟
    
3. ویژگی `readonly` چه تغییری در فیلد ایجاد می‌کند؟
    
4. آیا مقدار یک فیلد Readonly هنگام ارسال فرم ارسال می‌شود؟
    
5. چرا مقدار فیلد Disabled همراه فرم ارسال نمی‌شود؟
    
6. تفاوت `readonly` و `disabled` چیست؟
    
7. ویژگی `size` چه چیزی را کنترل می‌کند؟
    
8. تفاوت `size` و `maxlength` چیست؟
    
9. ویژگی‌های `min` و `max` چه کاربردی دارند؟
    
10. ویژگی `multiple` برای چه نوع Inputهایی کاربرد دارد؟
    
11. ویژگی `pattern` چیست؟
    
12. چرا استفاده از `title` در کنار `pattern` مفید است؟
    
13. تفاوت `placeholder` و `value` چیست؟
    
14. ویژگی `required` چه کاری انجام می‌دهد؟
    
15. ویژگی `step` چگونه مقادیر مجاز را کنترل می‌کند؟
    
16. ویژگی `autofocus` چه کاربردی دارد؟
    
17. ویژگی‌های `height` و `width` برای کدام نوع Input استفاده می‌شوند؟
    
18. ویژگی `list` چگونه به `datalist` متصل می‌شود؟
    
19. تفاوت `datalist` و `select` چیست؟
    
20. ویژگی `autocomplete` چه کاربردی دارد؟
    
21. آیا `pattern` می‌تواند جایگزین اعتبارسنجی سمت سرور شود؟
    
22. چرا نباید فقط به محدودیت‌های HTML برای امنیت اطلاعات اعتماد کنیم؟
    

## **28. جمع‌بندی**

در این فصل با ویژگی‌های مهم عنصر `<input>` آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر داشته باشید:

- `value` مقدار اولیه فیلد را مشخص می‌کند.
    
- `readonly` فیلد را فقط‌خواندنی می‌کند، اما مقدار آن همراه فرم ارسال می‌شود.
    
- `disabled` فیلد را غیرفعال می‌کند و مقدار آن ارسال نمی‌شود.
    
- `size` عرض قابل مشاهده فیلد را تعیین می‌کند.
    
- `maxlength` حداکثر تعداد کاراکترهای قابل ورود را محدود می‌کند.
    
- `min` و `max` حداقل و حداکثر مقدار مجاز را مشخص می‌کنند.
    
- `multiple` امکان ورود یا انتخاب چند مقدار را فراهم می‌کند.
    
- `pattern` قالب مجاز ورودی را با Regular Expression بررسی می‌کند.
    
- `placeholder` یک راهنمای کوتاه داخل فیلد نمایش می‌دهد.
    
- `required` تکمیل فیلد را اجباری می‌کند.
    
- `step` فاصله مجاز میان مقادیر را تعیین می‌کند.
    
- `autofocus` باعث دریافت Focus خودکار هنگام بارگذاری صفحه می‌شود.
    
- `height` و `width` ابعاد Input تصویری را تعیین می‌کنند.
    
- `list` یک Input را به Datalist متصل می‌کند.
    
- `autocomplete` قابلیت پیشنهاد و تکمیل خودکار اطلاعات را کنترل می‌کند.
    

**نکته کلیدی:** ویژگی‌های HTML ابزارهای مهمی برای بهبود تجربه کاربری و اعتبارسنجی اولیه هستند؛ اما اعتبارسنجی نهایی و امنیت اطلاعات باید در سمت سرور نیز انجام شود.

---