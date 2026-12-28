# **فصل 6: ویژگی‌های Form در تگ Input (HTML Input Form Attributes)**

## **1. مقدمه**

در فصل‌های قبلی با فرم‌های HTML، ویژگی‌های تگ `<form>`، انواع ورودی‌ها و ویژگی‌های مختلف تگ `<input>` آشنا شدیم.

در این فصل با گروه دیگری از ویژگی‌ها آشنا می‌شویم که نام آن‌ها با `form` شروع می‌شود.

این ویژگی‌ها به ما اجازه می‌دهند رفتار یک عنصر `<input>` را هنگام ارسال فرم (Form Submission) کنترل کنیم.

برای مثال:

- یک فیلد ورودی را به فرمی متصل کنیم که در جای دیگری از صفحه قرار دارد.
    
- برای هر دکمه ارسال (Submit Button)، مقصد متفاوتی تعیین کنیم.
    
- برای دکمه‌های مختلف، روش ارسال اطلاعات متفاوتی انتخاب کنیم.
    
- نوع رمزگذاری اطلاعات را هنگام ارسال تغییر دهیم.
    
- اعتبارسنجی فرم را برای یک دکمه خاص غیرفعال کنیم.
    
- محل نمایش پاسخ سرور را مشخص کنیم.
    

ویژگی‌های اصلی این فصل عبارت‌اند از:

|Attribute|کاربرد|
|---|---|
|`form`|اتصال یک ورودی به یک فرم مشخص|
|`formaction`|تعیین مقصد ارسال اطلاعات برای یک دکمه|
|`formenctype`|تعیین نوع رمزگذاری اطلاعات هنگام ارسال|
|`formmethod`|تعیین روش ارسال اطلاعات|
|`formtarget`|تعیین محل نمایش پاسخ سرور|
|`formnovalidate`|غیرفعال کردن اعتبارسنجی برای یک دکمه ارسال|
|`novalidate`|غیرفعال کردن اعتبارسنجی کل فرم|

## **2. ویژگی form**

ویژگی `form` مشخص می‌کند که یک عنصر `<input>` متعلق به کدام فرم است.

به‌صورت عادی، ورودی‌ها داخل تگ `<form>` قرار می‌گیرند:

```
<form action="/submit.php">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <input type="submit" value="Submit">
</form>
```

اما گاهی ممکن است بخواهیم یک فیلد ورودی خارج از تگ `<form>` قرار داشته باشد، ولی همچنان بخشی از همان فرم محسوب شود.

در این شرایط از ویژگی `form` استفاده می‌کنیم.

### **Syntax**

```
<input type="text" form="form-id">
```

مقدار ویژگی `form` باید با مقدار ویژگی `id` فرم موردنظر برابر باشد.

### **Example**

```
<form action="/submit.php" id="userForm">
    <label for="firstname">First Name:</label>
    <input type="text" id="firstname" name="firstname">

    <input type="submit" value="Submit">
</form>

<label for="lastname">Last Name:</label>
<input type="text" id="lastname" name="lastname" form="userForm">
```

در این مثال:

- فرم دارای `id="userForm"` است.
    
- فیلد `firstname` داخل فرم قرار دارد.
    
- فیلد `lastname` خارج از فرم قرار دارد.
    
- ویژگی `form="userForm"` باعث می‌شود فیلد `lastname` نیز به فرم متصل شود.
    

بنابراین هنگام ارسال فرم، هر دو مقدار ارسال می‌شوند.

### **نکات مهم**

- مقدار `form` باید با `id` یک عنصر `<form>` مطابقت داشته باشد.
    
- این ویژگی امکان قرار دادن ورودی‌ها در بخش‌های مختلف صفحه را فراهم می‌کند.
    
- فیلد ورودی همچنان باید ویژگی `name` داشته باشد تا مقدار آن در داده‌های ارسالی فرم قرار بگیرد.
    
- ویژگی `form` برای اتصال یک عنصر به فرم استفاده می‌شود، نه برای تعیین مقصد ارسال اطلاعات.
    

## **3. ویژگی formaction**

ویژگی `formaction` مشخص می‌کند که اطلاعات فرم هنگام کلیک روی یک دکمه ارسال، به کدام URL فرستاده شوند.

به‌صورت معمول، مقصد ارسال اطلاعات را با ویژگی `action` در تگ `<form>` مشخص می‌کنیم:

```
<form action="/submit.php">
    <input type="text" name="username">
    <input type="submit" value="Submit">
</form>
```

اما ممکن است بخواهیم در یک فرم چند دکمه ارسال داشته باشیم که هرکدام اطلاعات را به مقصد متفاوتی بفرستند.

در این شرایط از `formaction` استفاده می‌کنیم.

### **Syntax**

```
<input type="submit" formaction="/another-page.php">
```

### **Example**

```
<form action="/submit.php">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <input type="submit" value="Submit">

    <input
        type="submit"
        value="Submit as Admin"
        formaction="/admin.php"
    >
</form>
```

در این مثال دو دکمه ارسال داریم:

**دکمه اول:**

```
<input type="submit" value="Submit">
```

از ویژگی `action` فرم استفاده می‌کند و اطلاعات را به مسیر زیر می‌فرستد:

```
/submit.php
```

**دکمه دوم:**

```
<input
    type="submit"
    value="Submit as Admin"
    formaction="/admin.php"
>
```

به دلیل داشتن `formaction`، اطلاعات را به مسیر زیر می‌فرستد:

```
/admin.php
```

### **ویژگی‌های مهم formaction**

- فقط برای ورودی‌هایی با نوع `submit` و `image` کاربرد دارد.
    
- مقدار آن یک URL است.
    
- مقدار `formaction` ویژگی `action` در تگ `<form>` را برای همان دکمه بازنویسی می‌کند.
    
- سایر دکمه‌های فرم همچنان می‌توانند از `action` اصلی استفاده کنند.
    

### **کاربردهای عملی**

- ارسال فرم به مسیرهای پردازش متفاوت.
    
- ایجاد دکمه ذخیره و دکمه انتشار برای یک فرم.
    
- ارسال اطلاعات به مسیرهای مختلف بر اساس نوع عملیات.
    
- ایجاد چند مسیر پردازش برای یک مجموعه ورودی مشترک.
    

## **4. ویژگی formenctype**

ویژگی `formenctype` مشخص می‌کند اطلاعات فرم هنگام ارسال چگونه رمزگذاری (Encoding) شوند.

این ویژگی فقط زمانی کاربرد دارد که فرم با روش `POST` ارسال شود.

در حالت عادی، نوع رمزگذاری فرم با ویژگی `enctype` در تگ `<form>` تعیین می‌شود:

```
<form action="/upload.php" method="post" enctype="multipart/form-data">
    ...
</form>
```

اما اگر بخواهیم برای یک دکمه ارسال، نوع رمزگذاری متفاوتی تعیین کنیم، از `formenctype` استفاده می‌کنیم.

### **Syntax**

```
<input type="submit" formenctype="multipart/form-data">
```

### **Example**

```
<form
    action="/submit.php"
    method="post"
>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <input type="submit" value="Default Submit">

    <input
        type="submit"
        value="Submit as Multipart"
        formenctype="multipart/form-data"
    >
</form>
```

در این مثال:

- دکمه اول از نوع رمزگذاری پیش‌فرض فرم استفاده می‌کند.
    
- دکمه دوم از `multipart/form-data` استفاده می‌کند.
    

### **مقادیر مهم enctype**

ویژگی `enctype` و ویژگی متناظر آن یعنی `formenctype` معمولاً سه مقدار مهم دارند:

|Value|توضیح|
|---|---|
|`application/x-www-form-urlencoded`|اطلاعات فرم به شکل جفت‌های نام و مقدار رمزگذاری می‌شوند.|
|`multipart/form-data`|اطلاعات به بخش‌های جداگانه تقسیم می‌شوند و برای ارسال فایل مناسب است.|
|`text/plain`|اطلاعات به شکل متن ساده ارسال می‌شوند.|

### **کاربرد multipart/form-data**

وقتی بخواهیم فایل‌هایی مانند تصویر، PDF یا فایل‌های دیگر را از طریق فرم ارسال کنیم، معمولاً باید از `multipart/form-data` استفاده کنیم.

Example:

```
<form action="/upload.php" method="post">
    <label for="profile">Profile Picture:</label>
    <input type="file" id="profile" name="profile">

    <input
        type="submit"
        value="Upload"
        formenctype="multipart/form-data"
    >
</form>
```

در این مثال، دکمه ارسال از `multipart/form-data` استفاده می‌کند.

### **نکات مهم**

- `formenctype` فقط با `method="post"` کاربرد دارد.
    
- این ویژگی برای ورودی‌های `submit` و `image` قابل استفاده است.
    
- مقدار آن، ویژگی `enctype` فرم را برای همان دکمه بازنویسی می‌کند.
    
- برای ارسال فایل، معمولاً باید از `multipart/form-data` استفاده کنیم.
    
- رمزگذاری (Encoding) با رمزنگاری (Encryption) متفاوت است؛ Encoding به‌تنهایی اطلاعات را محرمانه نمی‌کند.
    

## **5. ویژگی formmethod**

ویژگی `formmethod` مشخص می‌کند اطلاعات فرم با کدام روش HTTP ارسال شوند.

به‌صورت معمول، روش ارسال اطلاعات را با ویژگی `method` در تگ `<form>` تعیین می‌کنیم:

```
<form action="/submit.php" method="get">
    ...
</form>
```

اما گاهی لازم است دکمه‌های مختلف یک فرم از روش‌های متفاوتی برای ارسال اطلاعات استفاده کنند.

در این شرایط از `formmethod` استفاده می‌کنیم.

### **Syntax**

```
<input type="submit" formmethod="post">
```

### **مقادیر formmethod**

دو مقدار اصلی این ویژگی عبارت‌اند از:

- `get`
    
- `post`
    

### **5.1. مقدار get**

وقتی از `GET` استفاده می‌کنیم، اطلاعات فرم به‌صورت پارامترهای URL ارسال می‌شوند.

Example:

```
<form action="/search.php" method="get">
    <label for="search">Search:</label>
    <input type="text" id="search" name="search">

    <input type="submit" value="Search">
</form>
```

اگر کاربر عبارت `HTML Tutorial` را وارد کند، آدرس درخواست ممکن است به شکل زیر باشد:

```
/search.php?search=HTML+Tutorial
```

ویژگی‌های روش GET:

- اطلاعات فرم به URL اضافه می‌شوند.
    
- مقادیر ورودی‌ها در نوار آدرس مرورگر قابل مشاهده هستند.
    
- برای جستجو و دریافت اطلاعات مناسب است.
    
- نتایج درخواست معمولاً قابلیت Bookmark شدن دارند.
    
- طول URL محدودیت دارد و این محدودیت به مرورگر و سرور وابسته است.
    
- نباید برای ارسال اطلاعات حساس مانند رمز عبور استفاده شود.
    

### **5.2. مقدار post**

روش `POST` اطلاعات فرم را در بدنه درخواست HTTP (HTTP Request Body) ارسال می‌کند.

Example:

```
<form action="/login.php" method="post">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <label for="password">Password:</label>
    <input type="password" id="password" name="password">

    <input type="submit" value="Login">
</form>
```

ویژگی‌های روش POST:

- اطلاعات فرم در URL قرار نمی‌گیرند.
    
- داده‌ها در بدنه درخواست HTTP ارسال می‌شوند.
    
- برای ارسال اطلاعاتی مانند اطلاعات ثبت‌نام و ورود مناسب‌تر است.
    
- درخواست‌های POST به شکل معمول قابلیت Bookmark شدن مانند GET را ندارند.
    
- محدودیت طول URL مربوط به GET را ندارد، اما همچنان ممکن است سرور یا زیرساخت محدودیت اندازه درخواست داشته باشند.
    

**نکته امنیتی مهم:**

POST به‌تنهایی اطلاعات را رمزنگاری نمی‌کند. برای محافظت از اطلاعات حساس باید از HTTPS استفاده شود.

### **5.3. تفاوت GET و POST**

|ویژگی|GET|POST|
|---|---|---|
|محل ارسال اطلاعات|URL|Request Body|
|نمایش اطلاعات در URL|بله|خیر|
|مناسب برای جستجو|بله|معمولاً خیر|
|مناسب برای ارسال اطلاعات حساس|خیر|مناسب‌تر، همراه HTTPS|
|قابلیت Bookmark نتیجه درخواست|معمولاً بله|معمولاً خیر|
|محدودیت طول URL|دارد|محدودیت URL ندارد|
|استفاده متداول|دریافت اطلاعات|ارسال یا تغییر اطلاعات|

### **5.4. استفاده از formmethod**

Example:

```
<form action="/submit.php" method="get">
    <label for="firstname">First Name:</label>
    <input type="text" id="firstname" name="firstname">

    <label for="lastname">Last Name:</label>
    <input type="text" id="lastname" name="lastname">

    <input type="submit" value="Submit using GET">

    <input
        type="submit"
        value="Submit using POST"
        formmethod="post"
    >
</form>
```

در این مثال:

- دکمه اول از روش `GET` استفاده می‌کند.
    
- دکمه دوم از روش `POST` استفاده می‌کند.
    
- مقدار `formmethod` روش اصلی `method` فرم را برای همان دکمه بازنویسی می‌کند.
    

## **6. ویژگی formtarget**

ویژگی `formtarget` مشخص می‌کند پاسخ دریافت‌شده پس از ارسال فرم در کجا نمایش داده شود.

برای مثال می‌توانیم تعیین کنیم پاسخ سرور:

- در همان تب فعلی نمایش داده شود.
    
- در یک تب جدید باز شود.
    
- در یک پنجره جدید نمایش داده شود.
    
- در یک iframe مشخص نمایش داده شود.
    

به‌صورت معمول، این رفتار را با ویژگی `target` در تگ `<form>` تعیین می‌کنیم.

اما `formtarget` به ما اجازه می‌دهد برای هر دکمه ارسال، مقصد نمایش متفاوتی داشته باشیم.

### **Syntax**

```
<input type="submit" formtarget="_blank">
```

### **مقادیر مهم formtarget**

|Value|کاربرد|
|---|---|
|`_self`|نمایش پاسخ در همان Context یا تب فعلی|
|`_blank`|باز کردن پاسخ در یک Context یا تب جدید|
|`_parent`|نمایش پاسخ در Context والد|
|`_top`|نمایش پاسخ در Context اصلی و بالاترین سطح|

### **Example**

```
<form action="/submit.php">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <input type="submit" value="Submit">

    <input
        type="submit"
        value="Submit in New Tab"
        formtarget="_blank"
    >
</form>
```

در این مثال:

- دکمه اول پاسخ سرور را در همان تب نمایش می‌دهد.
    
- دکمه دوم پاسخ سرور را در یک تب جدید باز می‌کند.
    

### **نکات مهم**

- `formtarget` برای ورودی‌های `submit` و `image` قابل استفاده است.
    
- مقدار آن می‌تواند یک نام یا یکی از مقادیر ویژه مانند `_blank` باشد.
    
- این ویژگی مقدار `target` فرم را برای همان دکمه بازنویسی می‌کند.
    

## **7. ویژگی formnovalidate**

ویژگی `formnovalidate` مشخص می‌کند که هنگام ارسال فرم با یک دکمه خاص، اعتبارسنجی HTML انجام نشود.

در HTML، برخی ورودی‌ها به‌صورت خودکار اعتبارسنجی می‌شوند.

برای مثال:

```
<form action="/submit.php">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <input type="submit" value="Submit">
</form>
```

در این مثال:

- فیلد ایمیل اجباری است.
    
- اگر کاربر آن را خالی بگذارد، مرورگر اجازه ارسال فرم را نمی‌دهد.
    
- اگر مقدار واردشده با قالب ایمیل مطابقت نداشته باشد، مرورگر خطای اعتبارسنجی نمایش می‌دهد.
    

اما ممکن است بخواهیم یک دکمه داشته باشیم که فرم را بدون اعتبارسنجی ارسال کند.

برای این کار از `formnovalidate` استفاده می‌کنیم.

### **Syntax**

```
<input type="submit" formnovalidate>
```

### **Example**

```
<form action="/submit.php">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <input type="submit" value="Submit">

    <input
        type="submit"
        value="Submit without Validation"
        formnovalidate
    >
</form>
```

در این مثال دو دکمه وجود دارد:

**دکمه اول:**

```
<input type="submit" value="Submit">
```

فرم را با اعتبارسنجی معمول HTML ارسال می‌کند.

**دکمه دوم:**

```
<input
    type="submit"
    value="Submit without Validation"
    formnovalidate
>
```

اعتبارسنجی سمت مرورگر را برای این ارسال غیرفعال می‌کند.

### **نکات مهم**

- `formnovalidate` فقط برای ورودی‌های `submit` کاربرد دارد.
    
- این ویژگی مقدار `novalidate` فرم را برای همان دکمه بازنویسی می‌کند.
    
- غیرفعال کردن اعتبارسنجی مرورگر به معنای معتبر بودن اطلاعات نیست.
    
- سرور همچنان باید اطلاعات دریافتی را اعتبارسنجی کند.
    

## **8. ویژگی novalidate**

ویژگی `novalidate` یک ویژگی مربوط به تگ `<form>` است.

وقتی این ویژگی را به فرم اضافه کنیم، مرورگر هنگام ارسال فرم، اعتبارسنجی داخلی HTML را انجام نمی‌دهد.

### **Syntax**

```
<form action="/submit.php" novalidate>
    ...
</form>
```

### **Example**

```
<form action="/submit.php" novalidate>
    <label for="email">Email:</label>
    <input
        type="email"
        id="email"
        name="email"
        required
    >

    <input type="submit" value="Submit">
</form>
```

در این مثال:

- فیلد ایمیل دارای ویژگی `required` است.
    
- نوع ورودی `email` است.
    
- با این حال، فرم دارای `novalidate` است.
    
- مرورگر هنگام ارسال فرم، اعتبارسنجی داخلی HTML را اجرا نمی‌کند.
    

### **تفاوت novalidate و formnovalidate**

این دو ویژگی عملکرد مشابهی دارند، اما در محل استفاده و محدوده اثر متفاوت هستند.

|ویژگی|محل استفاده|محدوده اثر|
|---|---|---|
|`novalidate`|تگ `<form>`|تمام ارسال‌های فرم|
|`formnovalidate`|تگ `<input>` با نوع `submit`|فقط ارسال با همان دکمه|

### **Example**

```
<form action="/submit.php">
    <label for="email">Email:</label>
    <input
        type="email"
        id="email"
        name="email"
        required
    >

    <input type="submit" value="Normal Submit">

    <input
        type="submit"
        value="Submit without Validation"
        formnovalidate
    >
</form>
```

در این مثال:

- دکمه اول اعتبارسنجی معمول را اجرا می‌کند.
    
- دکمه دوم اعتبارسنجی مرورگر را غیرفعال می‌کند.
    

### **نکته مهم درباره اعتبارسنجی**

اعتبارسنجی HTML برای راحتی کاربر و جلوگیری از ارسال اشتباهات ساده بسیار مفید است؛ اما نباید تنها لایه اعتبارسنجی برنامه باشد.

اعتبارسنجی سمت سرور (Server-side Validation) ضروری است، زیرا کاربران می‌توانند درخواست HTTP را بدون استفاده از فرم مرورگر ارسال کنند یا محدودیت‌های سمت مرورگر را دور بزنند.

## **9. ارتباط ویژگی‌های این فصل با یکدیگر**

ویژگی‌های این فصل به ما اجازه می‌دهند رفتار ارسال فرم را از طریق دکمه‌های مختلف کنترل کنیم.

برای درک بهتر، فرض کنیم یک فرم ثبت اطلاعات داریم که دو دکمه دارد:

- دکمه اول برای ثبت عادی اطلاعات است.
    
- دکمه دوم برای ثبت اطلاعات در حالت مدیریتی است.
    

```
<form
    id="registerForm"
    action="/register.php"
    method="post"
    target="_self"
>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <input type="submit" value="Register">

    <input
        type="submit"
        value="Register as Admin"
        formaction="/admin-register.php"
        formmethod="post"
        formtarget="_blank"
    >
</form>
```

در این مثال:

|ویژگی|عملکرد|
|---|---|
|`action`|مقصد پیش‌فرض فرم را مشخص می‌کند.|
|`method`|روش پیش‌فرض ارسال را مشخص می‌کند.|
|`target`|محل پیش‌فرض نمایش پاسخ را تعیین می‌کند.|
|`formaction`|مقصد متفاوتی برای دکمه دوم تعیین می‌کند.|
|`formmethod`|روش ارسال دکمه دوم را تعیین می‌کند.|
|`formtarget`|پاسخ مربوط به دکمه دوم را در تب جدید باز می‌کند.|

نکته: نام‌گذاری یک دکمه به‌عنوان `Register as Admin` هیچ سطح دسترسی مدیریتی ایجاد نمی‌کند. سرور باید مجوزهای کاربر را به‌صورت مستقل بررسی کند.

## **10. جدول جامع ویژگی‌های Input Form Attributes**

|Attribute|محل استفاده|کاربرد|
|---|---|---|
|`form`|`<input>`|اتصال ورودی به یک فرم مشخص|
|`formaction`|`<input type="submit">` و `<input type="image">`|تعیین مقصد ارسال|
|`formenctype`|`<input type="submit">` و `<input type="image">`|تعیین نوع Encoding|
|`formmethod`|`<input type="submit">` و `<input type="image">`|تعیین روش HTTP|
|`formtarget`|`<input type="submit">` و `<input type="image">`|تعیین محل نمایش پاسخ|
|`formnovalidate`|`<input type="submit">`|غیرفعال کردن اعتبارسنجی برای یک دکمه|
|`novalidate`|`<form>`|غیرفعال کردن اعتبارسنجی کل فرم|

## **11. نکات مهم و اشتباهات رایج**

### **اشتباه 1: اشتباه گرفتن action و formaction**

ویژگی `action` مقصد پیش‌فرض کل فرم را مشخص می‌کند؛ اما `formaction` می‌تواند مقصد متفاوتی برای یک دکمه ارسال تعیین کند.

### **اشتباه 2: استفاده از formmethod روی هر نوع input**

ویژگی `formmethod` برای ورودی‌های `submit` و `image` کاربرد دارد.

مثال نامناسب:

```
<input type="text" formmethod="post">
```

مثال صحیح:

```
<input type="submit" formmethod="post">
```

### **اشتباه 3: استفاده از formenctype بدون توجه به POST**

ویژگی `formenctype` برای تعیین Encoding داده‌ها در ارسال با روش POST است.

بنابراین باید هنگام استفاده از آن به روش ارسال فرم توجه کنیم.

### **اشتباه 4: تصور اینکه POST کاملاً امن است**

اطلاعات POST در URL نمایش داده نمی‌شوند، اما این موضوع به معنی رمزنگاری آن‌ها نیست.

برای انتقال امن اطلاعات باید از HTTPS استفاده شود.

### **اشتباه 5: تصور اینکه formnovalidate اطلاعات را معتبر می‌کند**

این ویژگی فقط اعتبارسنجی داخلی مرورگر را غیرفعال می‌کند.

سرور همچنان باید اطلاعات را بررسی کند.

### **اشتباه 6: فراموش کردن id در فرم**

برای استفاده از ویژگی `form` باید فرم موردنظر دارای `id` باشد.

مثال صحیح:

```
<form id="myForm">
    ...
</form>

<input type="text" name="username" form="myForm">
```

### **اشتباه 7: تصور اینکه formtarget مقصد ارسال اطلاعات را تغییر می‌دهد**

`formtarget` محل نمایش پاسخ را تعیین می‌کند، نه URL مقصد ارسال اطلاعات را.

برای تغییر URL مقصد باید از `formaction` استفاده کنیم.

## **12. واژه‌نامه تخصصی**

|اصطلاح|معادل و توضیح|
|---|---|
|Form Submission|ارسال فرم|
|Form Attribute|ویژگی فرم|
|Input Element|عنصر ورودی|
|Submit Button|دکمه ارسال|
|Action URL|آدرس مقصد پردازش اطلاعات|
|HTTP Method|روش ارسال درخواست HTTP|
|GET|روش ارسال اطلاعات از طریق URL|
|POST|روش ارسال اطلاعات در بدنه درخواست|
|Encoding|تبدیل داده به قالب مشخص|
|Encryption|رمزنگاری اطلاعات|
|Multipart|تقسیم اطلاعات به بخش‌های جداگانه|
|Form Target|محل نمایش پاسخ فرم|
|Validation|اعتبارسنجی اطلاعات|
|Client-side Validation|اعتبارسنجی سمت مرورگر|
|Server-side Validation|اعتبارسنجی سمت سرور|
|Request Body|بدنه درخواست HTTP|
|Bookmark|ذخیره آدرس صفحه برای دسترسی مجدد|
|Override|بازنویسی یا جایگزین کردن یک مقدار پیش‌فرض|

## **13. تمرین‌ها**

### **تمرین 1: اتصال ورودی خارج از فرم**

فرمی با `id="contactForm"` ایجاد کنید.

سپس یک فیلد `email` خارج از فرم قرار دهید و با استفاده از ویژگی `form` آن را به فرم متصل کنید.

### **تمرین 2: مقصدهای متفاوت**

فرمی بسازید که دو دکمه ارسال داشته باشد:

- دکمه اول اطلاعات را به `/save.php` ارسال کند.
    
- دکمه دوم اطلاعات را به `/publish.php` ارسال کند.
    

### **تمرین 3: روش‌های متفاوت ارسال**

فرمی ایجاد کنید که:

- روش پیش‌فرض آن `GET` باشد.
    
- دکمه اول با `GET` اطلاعات را ارسال کند.
    
- دکمه دوم با `POST` اطلاعات را ارسال کند.
    

### **تمرین 4: غیرفعال کردن اعتبارسنجی**

فرمی ایجاد کنید که دارای فیلد ایمیل اجباری باشد.

دو دکمه ارسال در آن قرار دهید:

- دکمه اول با اعتبارسنجی معمول کار کند.
    
- دکمه دوم با استفاده از `formnovalidate` اعتبارسنجی مرورگر را غیرفعال کند.
    

### **تمرین 5: ترکیب ویژگی‌ها**

فرمی طراحی کنید که:

- مقصد پیش‌فرض آن `/submit.php` باشد.
    
- روش ارسال پیش‌فرض آن `POST` باشد.
    
- یک دکمه عادی داشته باشد.
    
- یک دکمه دیگر اطلاعات را به `/admin.php` ارسال کند.
    
- پاسخ مربوط به دکمه دوم در یک تب جدید نمایش داده شود.
    

## **14. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<form id="contactForm" action="/contact.php" method="post">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

    <input type="submit" value="Submit">
</form>

<label for="email">Email:</label>
<input
    type="email"
    id="email"
    name="email"
    form="contactForm"
>
```

### **پاسخ تمرین 2**

```
<form action="/save.php" method="post">
    <label for="title">Title:</label>
    <input type="text" id="title" name="title">

    <input type="submit" value="Save">

    <input
        type="submit"
        value="Publish"
        formaction="/publish.php"
    >
</form>
```

### **پاسخ تمرین 3**

```
<form action="/search.php" method="get">
    <label for="query">Search:</label>
    <input type="text" id="query" name="query">

    <input type="submit" value="Search with GET">

    <input
        type="submit"
        value="Send with POST"
        formmethod="post"
    >
</form>
```

### **پاسخ تمرین 4**

```
<form action="/submit.php">
    <label for="email">Email:</label>
    <input
        type="email"
        id="email"
        name="email"
        required
    >

    <input type="submit" value="Submit">

    <input
        type="submit"
        value="Submit without Validation"
        formnovalidate
    >
</form>
```

### **پاسخ تمرین 5**

```
<form
    action="/submit.php"
    method="post"
>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <input type="submit" value="Submit">

    <input
        type="submit"
        value="Admin Submit"
        formaction="/admin.php"
        formtarget="_blank"
    >
</form>
```

## **15. پروژه کوچک (Mini Project)**

### **طراحی فرم ثبت درخواست با چند روش ارسال**

هدف پروژه، ساخت فرمی است که:

- اطلاعات کاربر را دریافت کند.
    
- امکان اتصال یک فیلد خارج از فرم را داشته باشد.
    
- دو دکمه ارسال با مقصدهای متفاوت داشته باشد.
    
- یکی از دکمه‌ها پاسخ را در تب جدید نمایش دهد.
    
- یکی از دکمه‌ها اعتبارسنجی مرورگر را غیرفعال کند.
    

### **کد پروژه**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Request Form</title>
</head>
<body>

    <h1>Request Form</h1>

    <form
        id="requestForm"
        action="/submit.php"
        method="post"
    >

        <label for="username">Username:</label>
        <input
            type="text"
            id="username"
            name="username"
            required
        >

        <br><br>

        <label for="email">Email:</label>
        <input
            type="email"
            id="email"
            name="email"
            required
        >

        <br><br>

        <input type="submit" value="Submit Request">

        <input
            type="submit"
            value="Submit as Admin"
            formaction="/admin.php"
            formtarget="_blank"
        >

        <input
            type="submit"
            value="Submit without Validation"
            formnovalidate
        >

    </form>

    <br>

    <label for="phone">Phone:</label>
    <input
        type="tel"
        id="phone"
        name="phone"
        form="requestForm"
    >

</body>
</html>
```

### **بررسی پروژه**

|بخش|ویژگی استفاده‌شده|
|---|---|
|اتصال فیلد تلفن به فرم|`form`|
|مقصد اصلی فرم|`action`|
|روش اصلی ارسال|`method`|
|مقصد متفاوت برای مدیر|`formaction`|
|نمایش پاسخ مدیر در تب جدید|`formtarget`|
|ارسال بدون اعتبارسنجی مرورگر|`formnovalidate`|

توجه: مسیرهای PHP در این پروژه نمونه هستند و برای پردازش واقعی باید فایل‌های سمت سرور وجود داشته باشند.

## **16. سوالات ارزیابی**

### **سوال 1**

وظیفه ویژگی `form` چیست؟

الف) تعیین مقصد ارسال فرم

ب) اتصال یک ورودی به یک فرم مشخص

ج) تغییر روش ارسال اطلاعات

د) غیرفعال کردن اعتبارسنجی

**پاسخ: ب**

### **سوال 2**

کدام ویژگی مقصد ارسال اطلاعات را برای یک دکمه خاص تغییر می‌دهد؟

الف) `action`

ب) `formtarget`

ج) `formaction`

د) `formmethod`

**پاسخ: ج**

### **سوال 3**

کدام ویژگی نوع Encoding اطلاعات فرم را برای یک دکمه مشخص می‌کند؟

الف) `formenctype`

ب) `formmethod`

ج) `form`

د) `formtarget`

**پاسخ: الف**

### **سوال 4**

کدام ویژگی روش ارسال اطلاعات را برای یک دکمه تغییر می‌دهد؟

الف) `formaction`

ب) `formmethod`

ج) `formenctype`

د) `formnovalidate`

**پاسخ: ب**

### **سوال 5**

برای نمایش پاسخ فرم در یک تب جدید از کدام مقدار استفاده می‌کنیم؟

الف) `_self`

ب) `_parent`

ج) `_top`

د) `_blank`

**پاسخ: د**

### **سوال 6**

تفاوت `novalidate` و `formnovalidate` چیست؟

**پاسخ:**

- `novalidate` اعتبارسنجی مرورگر را برای کل فرم غیرفعال می‌کند.
    
- `formnovalidate` اعتبارسنجی مرورگر را فقط برای ارسال از طریق یک دکمه مشخص غیرفعال می‌کند.
    

### **سوال 7**

آیا استفاده از POST به‌تنهایی باعث رمزنگاری اطلاعات می‌شود؟

**پاسخ:**

خیر. POST اطلاعات را در بدنه درخواست HTTP ارسال می‌کند، اما برای رمزنگاری و محافظت از اطلاعات در مسیر انتقال باید از HTTPS استفاده کنیم.

### **سوال 8**

برای ارسال فایل با فرم HTML معمولاً از چه نوع Encoding استفاده می‌کنیم؟

**پاسخ:**

`multipart/form-data`

## **17. جمع‌بندی**

در این فصل با ویژگی‌هایی آشنا شدیم که رفتار ارسال فرم را از طریق عناصر `<input>` کنترل می‌کنند.

مهم‌ترین نکات:

- ویژگی `form` برای اتصال یک ورودی به فرم مشخص استفاده می‌شود.
    
- ویژگی `formaction` مقصد ارسال اطلاعات را برای یک دکمه تغییر می‌دهد.
    
- ویژگی `formenctype` نوع Encoding اطلاعات را برای یک دکمه مشخص می‌کند.
    
- ویژگی `formmethod` روش ارسال اطلاعات را برای یک دکمه تغییر می‌دهد.
    
- ویژگی `formtarget` محل نمایش پاسخ سرور را تعیین می‌کند.
    
- ویژگی `formnovalidate` اعتبارسنجی مرورگر را برای یک دکمه خاص غیرفعال می‌کند.
    
- ویژگی `novalidate` اعتبارسنجی مرورگر را برای کل فرم غیرفعال می‌کند.
    

با یادگیری این ویژگی‌ها می‌توانیم فرم‌هایی انعطاف‌پذیرتر طراحی کنیم که با وجود داشتن یک مجموعه ورودی مشترک، امکان اجرای عملیات مختلف و ارسال اطلاعات به مقصدهای متفاوت را داشته باشند.

---