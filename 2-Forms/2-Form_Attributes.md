# **فصل 2 - ویژگی‌های فرم در HTML (HTML Form Attributes)**

## **1. مقدمه (Introduction)**

در HTML، عنصر `<form>` دارای ویژگی‌های مختلفی است که نحوه ارسال اطلاعات، مقصد دریافت پاسخ، روش انتقال داده‌ها و رفتار فرم را کنترل می‌کنند.

در فصل قبل با ساختار فرم‌ها و نحوه دریافت اطلاعات از کاربران آشنا شدیم. در این فصل یاد می‌گیریم چگونه رفتار فرم را با استفاده از ویژگی‌های آن مدیریت کنیم.

ویژگی‌های Form Attributes به ما امکان می‌دهند:

- مشخص کنیم اطلاعات فرم به کدام آدرس ارسال شوند.
    
- تعیین کنیم پاسخ سرور در کجا نمایش داده شود.
    
- روش ارسال اطلاعات را انتخاب کنیم.
    
- قابلیت تکمیل خودکار فیلدها را کنترل کنیم.
    
- اعتبارسنجی پیش‌فرض فرم را غیرفعال کنیم.
    
- نحوه رمزگذاری اطلاعات فرم را مشخص کنیم.
    

### **اهمیت Form Attributes**

فرض کنید یک فرم ثبت‌نام طراحی کرده‌ایم. صرفاً ایجاد Inputها کافی نیست؛ باید مشخص کنیم:

- اطلاعات به کدام آدرس ارسال شوند؟
    
- از چه روشی برای ارسال استفاده شود؟
    
- پاسخ سرور در همان صفحه نمایش داده شود یا صفحه جدید؟
    
- آیا مرورگر اطلاعات قبلی کاربر را پیشنهاد دهد؟
    
- آیا اعتبارسنجی پیش‌فرض مرورگر انجام شود؟
    

این تنظیمات با استفاده از ویژگی‌های عنصر `<form>` انجام می‌شوند.

## **2. توضیح مفهومی (Main Explanation)**

### **2.1. ویژگی Action**

ویژگی `action` مشخص می‌کند که اطلاعات فرم پس از ارسال به کدام آدرس فرستاده شوند.

ساختار:

```
<form action="URL">
  Form Elements
</form>
```

مثال:

```
<form action="/submit.php">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

در این مثال:

- کاربر اطلاعات خود را وارد می‌کند.
    
- با کلیک روی Submit، اطلاعات فرم ارسال می‌شوند.
    
- اطلاعات به مسیر `/submit.php` فرستاده می‌شوند.
    
- فایل سمت سرور مسئول دریافت و پردازش اطلاعات است.
    

**اگر Action مشخص نشود چه اتفاقی می‌افتد؟**

اگر ویژگی `action` حذف شود، فرم معمولاً به همان صفحه‌ای ارسال می‌شود که فرم در آن قرار دارد.

مثال:

```
<form method="post">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

در این حالت مقصد ارسال، صفحه فعلی است.

**نکته:** ویژگی `action` مقصد ارسال اطلاعات را مشخص می‌کند، نه نوع پردازش اطلاعات را. پردازش باید توسط یک سرویس یا برنامه سمت سرور انجام شود.

### **2.2. ویژگی Target**

ویژگی `target` مشخص می‌کند پاسخ دریافت‌شده پس از ارسال فرم در کجا نمایش داده شود.

ساختار:

```
<form action="/submit.php" target="_blank">
```

مقادیر اصلی Target:

|مقدار|کاربرد|
|---|---|
|`_blank`|نمایش پاسخ در تب یا پنجره جدید|
|`_self`|نمایش پاسخ در همان صفحه فعلی|
|`_parent`|نمایش پاسخ در Frame والد|
|`_top`|نمایش پاسخ در کل پنجره مرورگر|
|`framename`|نمایش پاسخ در یک iframe با نام مشخص|

**مقدار پیش‌فرض:** `_self`

یعنی اگر `target` را مشخص نکنیم، پاسخ در همان صفحه فعلی نمایش داده می‌شود.

#### **مقدار** `_blank`

با استفاده از این مقدار، پاسخ فرم در یک تب یا پنجره جدید باز می‌شود.

```
<form action="/submit.php" target="_blank">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

#### **مقدار** `_self`

پاسخ در همان صفحه فعلی نمایش داده می‌شود.

```
<form action="/submit.php" target="_self">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

#### **مقدار** `_parent`

پاسخ در Frame والد نمایش داده می‌شود.

این مقدار بیشتر در شرایطی کاربرد دارد که فرم داخل یک iframe تو‌در‌تو قرار گرفته باشد.

#### **مقدار** `_top`

پاسخ در کل پنجره مرورگر نمایش داده می‌شود و از محدودیت Frameهای تو‌در‌تو خارج می‌شود.

#### **مقدار نام‌گذاری‌شده (framename)**

می‌توان یک iframe را نام‌گذاری کرد و پاسخ فرم را داخل آن نمایش داد.

مثال:

```
<iframe name="resultFrame" width="500" height="300"></iframe>

<form action="/submit.php" method="get" target="resultFrame">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

در این مثال:

- یک iframe با نام `resultFrame` ایجاد شده است.
    
- فرم دارای `target="resultFrame"` است.
    
- پس از ارسال فرم، پاسخ داخل همان iframe نمایش داده می‌شود.
    

### **2.3. ویژگی Method**

ویژگی `method` مشخص می‌کند اطلاعات فرم با استفاده از کدام HTTP Method ارسال شوند.

دو مقدار اصلی آن عبارت‌اند از:

- `get`
    
- `post`
    

ساختار:

```
<form action="/submit.php" method="get">
```

#### **روش GET**

در روش GET، اطلاعات فرم به‌صورت پارامترهای URL ارسال می‌شوند.

مثال:

```
<form action="/search" method="get">
  <label for="search">Search:</label>
  <input type="text" id="search" name="q">

  <input type="submit" value="Search">
</form>
```

اگر کاربر عبارت `HTML Forms` را وارد کند، URL می‌تواند به این شکل باشد:

```
/search?q=HTML+Forms
```

ویژگی‌های GET:

- اطلاعات فرم به URL اضافه می‌شوند.
    
- داده‌ها در نوار آدرس قابل مشاهده هستند.
    
- برای جستجو و دریافت اطلاعات مناسب است.
    
- امکان ذخیره نتیجه جستجو در Bookmark وجود دارد.
    
- برای اطلاعات حساس مانند رمز عبور مناسب نیست.
    
- طول URL محدود است و مقدار دقیق محدودیت به مرورگر و سرور وابسته است.
    

#### **روش POST**

در روش POST، اطلاعات فرم در Body درخواست HTTP ارسال می‌شوند.

مثال:

```
<form action="/register" method="post">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <label for="password">Password:</label>
  <input type="password" id="password" name="password">

  <input type="submit" value="Register">
</form>
```

ویژگی‌های POST:

- اطلاعات در Body درخواست قرار می‌گیرند.
    
- داده‌ها در Query String آدرس نمایش داده نمی‌شوند.
    
- برای ثبت اطلاعات و انجام عملیات سمت سرور مناسب است.
    
- برای ارسال داده‌های حجیم مناسب‌تر از GET است.
    
- درخواست POST به شکل معمول مانند GET قابل Bookmark کردن نیست.
    

**نکته امنیتی بسیار مهم:**

POST به‌تنهایی اطلاعات را رمزنگاری نمی‌کند. برای محافظت از اطلاعات در مسیر انتقال باید از HTTPS استفاده شود.

#### **مقایسه GET و POST**

|ویژگی|GET|POST|
|---|---|---|
|محل ارسال داده|URL|Request Body|
|نمایش داده در URL|بله|خیر|
|کاربرد اصلی|دریافت اطلاعات|ارسال یا تغییر اطلاعات|
|Bookmark|مناسب|معمولاً نامناسب|
|مناسب برای رمز عبور|خیر|همراه HTTPS|
|حجم اطلاعات|محدودیت طول URL|محدودیت وابسته به سرور و تنظیمات|
|قابلیت Cache|معمولاً بیشتر|معمولاً کمتر|

**نکته:** اگر ویژگی `method` را مشخص نکنیم، مقدار پیش‌فرض آن `GET` است.

### **2.4. ویژگی Autocomplete**

ویژگی `autocomplete` مشخص می‌کند مرورگر اجازه داشته باشد مقادیر قبلاً واردشده توسط کاربر را برای تکمیل فیلدها پیشنهاد دهد یا خیر.

این ویژگی می‌تواند دو مقدار اصلی داشته باشد:

- `on`
    
- `off`
    

ساختار:

```
<form autocomplete="on">
  Form Elements
</form>
```

#### **مقدار ON**

با استفاده از `autocomplete="on"` مرورگر می‌تواند اطلاعات قبلی کاربر را برای تکمیل فرم پیشنهاد دهد.

مثال:

```
<form action="/register" autocomplete="on">
  <label for="fname">First Name:</label>
  <input type="text" id="fname" name="fname">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Register">
</form>
```

#### **مقدار OFF**

با استفاده از `autocomplete="off"` درخواست می‌کنیم مرورگر از تکمیل خودکار اطلاعات جلوگیری کند.

```
<form autocomplete="off">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

**نکته:** `autocomplete="off"` تضمین نمی‌کند که تمام مرورگرها یا Password Managerها تکمیل خودکار را غیرفعال کنند. مرورگر ممکن است بر اساس سیاست‌های امنیتی و تجربه کاربری خود رفتار متفاوتی داشته باشد.

### **2.5. ویژگی Novalidate**

ویژگی `novalidate` یک ویژگی Boolean است که مشخص می‌کند مرورگر هنگام ارسال فرم، اعتبارسنجی داخلی HTML را اجرا نکند.

ساختار:

```
<form novalidate>
  Form Elements
</form>
```

مثال:

```
<form action="/register" method="post" novalidate>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <input type="submit" value="Register">
</form>
```

در حالت عادی:

- `type="email"` ساختار ایمیل را بررسی می‌کند.
    
- `required` خالی نبودن فیلد را بررسی می‌کند.
    

اما با اضافه کردن `novalidate`، اعتبارسنجی داخلی مرورگر هنگام ارسال فرم اجرا نمی‌شود.

**نکته مهم:**

- `novalidate` به معنای حذف تمام اعتبارسنجی‌های ممکن نیست.
    
- این ویژگی اعتبارسنجی سمت سرور را غیرفعال نمی‌کند.
    
- JavaScript همچنان می‌تواند اعتبارسنجی اختصاصی انجام دهد.
    

## **3. ساختار، قواعد و نحوه استفاده (Syntax / Structure / Rules)**

### **3.1. ساختار کلی Form Attributes**

ساختار کلی یک فرم با ویژگی‌های مختلف:

```
<form
  action="/submit.php"
  method="post"
  target="_self"
  autocomplete="on"
  novalidate
>
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

توضیح ویژگی‌ها:

|ویژگی|وظیفه|
|---|---|
|`action`|تعیین مقصد ارسال اطلاعات|
|`method`|تعیین روش HTTP|
|`target`|تعیین محل نمایش پاسخ|
|`autocomplete`|کنترل پیشنهاد تکمیل خودکار|
|`novalidate`|غیرفعال کردن اعتبارسنجی داخلی فرم|

### **3.2. سایر ویژگی‌های عنصر Form**

علاوه بر ویژگی‌های اصلی، عنصر `<form>` ویژگی‌های دیگری نیز دارد.

#### **ویژگی Accept-Charset**

ویژگی `accept-charset` مشخص می‌کند اطلاعات فرم هنگام ارسال با چه Character Encoding (کدگذاری کاراکتر) ارسال شوند.

ساختار:

```
<form accept-charset="UTF-8">
  Form Elements
</form>
```

مثال:

```
<form action="/submit" method="post" accept-charset="UTF-8">
  <label for="name">Name:</label>
  <input type="text" id="name" name="name">

  <input type="submit" value="Submit">
</form>
```

`UTF-8` یک استاندارد کدگذاری کاراکتر است که از زبان‌های مختلف، از جمله فارسی و انگلیسی، پشتیبانی می‌کند.

**نکته:** UTF-8 انتخاب استاندارد و پیشنهادی برای اکثر پروژه‌های وب است.

#### **ویژگی Enctype**

ویژگی `enctype` مشخص می‌کند اطلاعات فرم هنگام ارسال با روش POST چگونه رمزگذاری (Encode) شوند.

این ویژگی فقط زمانی کاربرد دارد که `method="post"` باشد.

سه مقدار مهم آن:

|مقدار|کاربرد|
|---|---|
|`application/x-www-form-urlencoded`|کدگذاری پیش‌فرض اطلاعات فرم|
|`multipart/form-data`|ارسال اطلاعات به شکل چندبخشی، مخصوصاً برای فایل‌ها|
|`text/plain`|ارسال اطلاعات به شکل متن ساده|

**مقدار اول: application/x-www-form-urlencoded**

این مقدار به‌صورت پیش‌فرض استفاده می‌شود.

```
<form action="/submit" method="post" enctype="application/x-www-form-urlencoded">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

در این روش، اطلاعات فرم به شکل URL-Encoded در Body درخواست قرار می‌گیرند.

برای مثال، فاصله‌ها و برخی کاراکترهای خاص به شکل کدگذاری‌شده ارسال می‌شوند.

**مقدار دوم: multipart/form-data**

این مقدار زمانی استفاده می‌شود که بخواهیم فایل را همراه اطلاعات دیگر فرم ارسال کنیم.

```
<form action="/upload" method="post" enctype="multipart/form-data">
  <label for="file">Choose File:</label>
  <input type="file" id="file" name="file">

  <input type="submit" value="Upload">
</form>
```

در این مثال:

- کاربر یک فایل انتخاب می‌کند.
    
- مرورگر اطلاعات فرم را به بخش‌های مختلف تقسیم می‌کند.
    
- فایل و سایر اطلاعات در قالب Multipart ارسال می‌شوند.
    

**نکته بسیار مهم:** برای آپلود فایل معمولاً باید هر سه مورد زیر وجود داشته باشند:

- `method="post"`
    
- `enctype="multipart/form-data"`
    
- یک Input با `type="file"`
    

**مقدار سوم: text/plain**

در این روش داده‌ها به شکل متن ساده ارسال می‌شوند.

```
<form action="/submit" method="post" enctype="text/plain">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

این روش برای ارسال معمول فرم‌ها انتخاب مناسبی نیست، زیرا قالب مشخص و مناسبی برای پردازش استاندارد داده‌ها فراهم نمی‌کند.

#### **ویژگی Name**

ویژگی `name` در عنصر `<form>` نام فرم را مشخص می‌کند.

مثال:

```
<form name="registrationForm">
  <input type="text" name="username">
</form>
```

در این مثال:

- `name="registrationForm"` نام خود فرم است.
    
- `name="username"` نام داده مربوط به Input است.
    

**تفاوت این دو:**

ویژگی `name` در Form و Input یک کاربرد یکسان ندارند؛ در Form نام فرم را مشخص می‌کند و در Input کلید داده ارسالی را تعیین می‌کند.

در توسعه مدرن معمولاً برای دسترسی به فرم از روش‌هایی مانند `id` و DOM استفاده می‌شود.

#### **ویژگی Rel**

ویژگی `rel` رابطه میان منبع فعلی و منبع مرتبط با فرم را مشخص می‌کند.

این ویژگی در ارتباط با نحوه باز شدن مقصد فرم، به‌خصوص در شرایط استفاده از Target، کاربرد دارد.

یکی از مقادیر مهم آن:

`noopener`

این مقدار برای جلوگیری از دسترسی صفحه جدید به ویژگی `window.opener` استفاده می‌شود.

مثال:

```
<form
  action="https://example.com/submit"
  method="post"
  target="_blank"
  rel="noopener"
>
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

این ویژگی به بهبود امنیت ارتباط میان صفحه فعلی و صفحه بازشده کمک می‌کند.

### **3.3. جدول کامل ویژگی‌های Form**

در جدول زیر ویژگی‌های مهم عنصر `<form>` را مشاهده می‌کنید:

|Attribute|توضیح|
|---|---|
|`accept-charset`|تعیین کدگذاری کاراکترهای اطلاعات فرم|
|`action`|تعیین مقصد ارسال اطلاعات|
|`autocomplete`|فعال یا غیرفعال کردن پیشنهاد تکمیل خودکار|
|`enctype`|تعیین قالب کدگذاری اطلاعات ارسالی|
|`method`|تعیین روش HTTP|
|`name`|تعیین نام فرم|
|`novalidate`|غیرفعال کردن اعتبارسنجی داخلی|
|`rel`|مشخص کردن رابطه با مقصد مرتبط|
|`target`|تعیین محل نمایش پاسخ|

## **4. مثال‌های آموزشی (Examples)**

### **مثال 1: فرم با Action و Method**

**هدف:** ارسال اطلاعات کاربر به سرور با استفاده از POST.

```
<form action="/register" method="post">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Register">
</form>
```

توضیحات:

- `action` مقصد ارسال اطلاعات را مشخص می‌کند.
    
- `method="post"` اطلاعات را در Body درخواست ارسال می‌کند.
    
- `name` نام داده‌های ارسالی را مشخص می‌کند.
    

### **مثال 2: نمایش پاسخ در تب جدید**

**هدف:** باز کردن نتیجه ارسال فرم در یک تب جدید.

```
<form action="/submit" method="get" target="_blank">
  <label for="search">Search:</label>
  <input type="text" id="search" name="q">

  <input type="submit" value="Search">
</form>
```

در این مثال پاسخ فرم در تب جدید نمایش داده می‌شود.

### **مثال 3: فرم با Autocomplete**

**هدف:** فعال کردن پیشنهاد تکمیل خودکار.

```
<form action="/register" method="post" autocomplete="on">

  <label for="fullname">Full Name:</label>
  <input type="text" id="fullname" name="fullname">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Register">

</form>
```

مرورگر می‌تواند اطلاعات قبلی کاربر را برای تکمیل فیلدها پیشنهاد دهد.

### **مثال 4: فرم با Novalidate**

**هدف:** غیرفعال کردن اعتبارسنجی داخلی مرورگر.

```
<form action="/submit" method="post" novalidate>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <input type="submit" value="Submit">

</form>
```

حتی اگر ایمیل خالی یا نامعتبر باشد، مرورگر به دلیل وجود `novalidate` اعتبارسنجی داخلی فرم را هنگام ارسال اجرا نمی‌کند.

### **مثال 5: فرم آپلود فایل**

**هدف:** ارسال فایل به سرور.

```
<form action="/upload" method="post" enctype="multipart/form-data">

  <label for="profile">Profile Image:</label>
  <input type="file" id="profile" name="profile">

  <input type="submit" value="Upload">

</form>
```

در این مثال:

- `method="post"` برای ارسال اطلاعات استفاده شده است.
    
- `enctype="multipart/form-data"` قالب ارسال فایل را مشخص می‌کند.
    
- `type="file"` امکان انتخاب فایل را فراهم می‌کند.
    

### **مثال 6: ترکیب چند ویژگی در یک فرم**

**هدف:** طراحی فرم ثبت‌نام با تنظیمات مختلف.

```
<form
  action="/register"
  method="post"
  target="_self"
  autocomplete="on"
  accept-charset="UTF-8"
>

  <label for="fullname">Full Name:</label>
  <input type="text" id="fullname" name="fullname" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password:</label>
  <input type="password" id="password" name="password" required>

  <input type="submit" value="Register">

</form>
```

در این مثال:

- اطلاعات به `/register` ارسال می‌شوند.
    
- روش ارسال POST است.
    
- پاسخ در همان صفحه نمایش داده می‌شود.
    
- تکمیل خودکار فعال است.
    
- کدگذاری کاراکترها UTF-8 است.
    
- فیلدهای اصلی اجباری هستند.
    

## **5. مثال‌های کاربردی (Practical Examples)**

### **5.1. فرم جستجوی وب‌سایت**

در فرم جستجو معمولاً GET انتخاب مناسبی است.

```
<form action="/search" method="get" target="_self">

  <label for="query">Search:</label>
  <input type="search" id="query" name="q" autocomplete="on">

  <input type="submit" value="Search">

</form>
```

دلایل انتخاب:

- جستجو معمولاً اطلاعات سرور را تغییر نمی‌دهد.
    
- عبارت جستجو در URL قرار می‌گیرد.
    
- امکان اشتراک‌گذاری نتیجه جستجو وجود دارد.
    

### **5.2. فرم ارسال تصویر پروفایل**

```
<form action="/profile/upload" method="post" enctype="multipart/form-data">

  <label for="username">Username:</label>
  <input type="text" id="username" name="username" required>

  <label for="profileImage">Profile Image:</label>
  <input type="file" id="profileImage" name="profileImage" accept="image/*">

  <input type="submit" value="Upload Profile">

</form>
```

دلایل انتخاب:

- POST برای ارسال اطلاعات استفاده شده است.
    
- Multipart برای انتقال فایل انتخاب شده است.
    
- `accept="image/*"` انتخاب فایل‌های تصویری را در رابط کاربری محدود می‌کند.
    

توجه کنید که `accept` صرفاً یک راهنمای انتخاب فایل است و جایگزین بررسی نوع و محتوای فایل در Backend نیست.

### **5.3. فرم ارسال اطلاعات با کدگذاری فارسی**

```
<form action="/contact" method="post" accept-charset="UTF-8">

  <label for="fullname">نام و نام خانوادگی:</label>
  <input type="text" id="fullname" name="fullname">

  <label for="message">پیام:</label>
  <input type="text" id="message" name="message">

  <input type="submit" value="ارسال">

</form>
```

در این مثال UTF-8 برای پشتیبانی از کاراکترهای فارسی و سایر زبان‌ها استفاده شده است.

## **6. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: استفاده از GET برای اطلاعات حساس**

نمونه اشتباه:

```
<form action="/login" method="get">
  <input type="text" name="username">
  <input type="password" name="password">
  <input type="submit" value="Login">
</form>
```

مشکل:

- اطلاعات در URL قرار می‌گیرند.
    
- ممکن است در History مرورگر ذخیره شوند.
    
- ممکن است در Logهای سرور یا سایر بخش‌های مرتبط با URL ثبت شوند.
    

نمونه اصلاح‌شده:

```
<form action="/login" method="post">
  <input type="text" name="username">
  <input type="password" name="password">
  <input type="submit" value="Login">
</form>
```

برای امنیت انتقال اطلاعات، استفاده از HTTPS نیز ضروری است.

### **اشتباه 2: استفاده از Enctype اشتباه برای آپلود فایل**

نمونه اشتباه:

```
<form action="/upload" method="post">
  <input type="file" name="file">
  <input type="submit" value="Upload">
</form>
```

مشکل: قالب پیش‌فرض فرم برای آپلود فایل مناسب نیست.

نمونه صحیح:

```
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="file">
  <input type="submit" value="Upload">
</form>
```

### **اشتباه 3: تصور اینکه Target مقصد ارسال اطلاعات است**

اشتباه:

```
<form action="/submit" target="_blank">
```

تصور اشتباه: `target` تعیین می‌کند اطلاعات به کدام آدرس ارسال شوند.

روش صحیح:

- `action` مقصد ارسال اطلاعات را مشخص می‌کند.
    
- `target` محل نمایش پاسخ را تعیین می‌کند.
    

### **اشتباه 4: تصور اینکه Novalidate امنیت فرم را افزایش می‌دهد**

```
<form novalidate>
```

این ویژگی فقط اعتبارسنجی داخلی مرورگر را هنگام ارسال غیرفعال می‌کند.

برای امنیت باید اطلاعات در Backend اعتبارسنجی شوند.

### **اشتباه 5: تصور اینکه Autocomplete همیشه قابل کنترل کامل است**

```
<form autocomplete="off">
```

این ویژگی درخواست غیرفعال کردن تکمیل خودکار را به مرورگر می‌دهد؛ اما ممکن است مرورگر یا Password Manager بر اساس سیاست خود آن را نادیده بگیرد.

### **اشتباه 6: استفاده از POST بدون HTTPS**

```
<form action="/register" method="post">
```

POST اطلاعات را در Body قرار می‌دهد، اما آن‌ها را رمزنگاری نمی‌کند.

برای محافظت از داده‌ها در مسیر انتقال باید از HTTPS استفاده شود.

## **7. نکات مهم و کلیدی (Key Notes)**

- `action` مقصد ارسال اطلاعات فرم را مشخص می‌کند.
    
- اگر `action` مشخص نشود، فرم به صفحه فعلی ارسال می‌شود.
    
- `target` محل نمایش پاسخ فرم را تعیین می‌کند.
    
- مقدار پیش‌فرض `target` برابر `_self` است.
    
- `_blank` پاسخ را در تب یا پنجره جدید نمایش می‌دهد.
    
- `_parent` پاسخ را در Frame والد نمایش می‌دهد.
    
- `_top` پاسخ را در کل پنجره مرورگر نمایش می‌دهد.
    
- `method` روش ارسال اطلاعات را مشخص می‌کند.
    
- مقدار پیش‌فرض `method` برابر `get` است.
    
- GET برای جستجو و دریافت اطلاعات مناسب است.
    
- POST برای ارسال اطلاعات و انجام عملیات سمت سرور مناسب است.
    
- POST به‌تنهایی امنیت یا رمزنگاری ایجاد نمی‌کند.
    
- `autocomplete="on"` امکان پیشنهاد اطلاعات قبلی را فراهم می‌کند.
    
- `autocomplete="off"` درخواست غیرفعال کردن تکمیل خودکار را به مرورگر می‌دهد.
    
- `novalidate` اعتبارسنجی داخلی HTML را هنگام ارسال فرم غیرفعال می‌کند.
    
- `accept-charset` کدگذاری کاراکترهای فرم را مشخص می‌کند.
    
- UTF-8 انتخاب استاندارد برای پشتیبانی از زبان‌های مختلف است.
    
- `enctype` قالب کدگذاری اطلاعات فرم را مشخص می‌کند.
    
- برای آپلود فایل باید از `multipart/form-data` استفاده شود.
    
- `enctype` فقط برای ارسال با POST کاربرد دارد.
    
- `name` در عنصر Form نام فرم را مشخص می‌کند.
    
- `rel` رابطه با مقصد مرتبط را مشخص می‌کند.
    
- اعتبارسنجی سمت سرور همیشه باید مستقل از اعتبارسنجی مرورگر انجام شود.
    

## **8. نکات تکمیلی و فراتر از منبع (Beyond the Source)**

### **8.1. تفاوت Encoding و Encryption**

این دو مفهوم ممکن است به دلیل شباهت اسمی با یکدیگر اشتباه گرفته شوند.

**Encoding (کدگذاری):**

تبدیل داده‌ها به قالبی دیگر برای انتقال یا ذخیره‌سازی است.

مثال:

```
Hello World
```

در URL Encoding:

```
Hello+World
```

کدگذاری به‌تنهایی امنیت ایجاد نمی‌کند.

**Encryption (رمزنگاری):**

تبدیل اطلاعات به شکلی است که بدون کلید مناسب قابل خواندن نباشند.

برای مثال HTTPS از رمزنگاری برای محافظت از اطلاعات هنگام انتقال استفاده می‌کند.

بنابراین:

|مفهوم|هدف|
|---|---|
|Encoding|تبدیل قالب داده|
|Encryption|محافظت از محرمانگی اطلاعات|

### **8.2. تفاوت Form Target و Link Target**

ویژگی `target` فقط مخصوص فرم‌ها نیست و در عنصر `<a>` نیز استفاده می‌شود.

در Link:

```
<a href="https://example.com" target="_blank">
  Open Website
</a>
```

در Form:

```
<form action="/submit" target="_blank">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

در هر دو مورد Target محل نمایش محتوای مقصد را مشخص می‌کند.

### **8.3. تفاوت Novalidate و Required**

این دو ویژگی عملکرد متفاوتی دارند.

`required` مشخص می‌کند یک فیلد نباید خالی باشد.

```
<input type="email" name="email" required>
```

`novalidate` اعتبارسنجی داخلی فرم را هنگام ارسال غیرفعال می‌کند.

```
<form novalidate>
  <input type="email" name="email" required>
  <input type="submit" value="Submit">
</form>
```

حتی اگر فیلد Required باشد، وجود Novalidate باعث می‌شود مرورگر اعتبارسنجی معمول خود را هنگام ارسال فرم اجرا نکند.

### **8.4. ارتباط Enctype با HTTP Request**

هنگام ارسال فرم با POST، اطلاعات باید در قالب مشخصی در Body درخواست قرار بگیرند.

سه قالب مهم:

|Content-Type|کاربرد|
|---|---|
|`application/x-www-form-urlencoded`|ارسال معمول اطلاعات فرم|
|`multipart/form-data`|ارسال فایل و اطلاعات چندبخشی|
|`text/plain`|ارسال اطلاعات به شکل متن ساده|

این مقادیر در HTTP با عنوان Content-Type شناخته می‌شوند.

### **8.5. تفاوت محدودیت GET و POST**

در بعضی آموزش‌ها گفته می‌شود GET محدودیت 2048 کاراکتری دارد و POST هیچ محدودیتی ندارد.

این توضیح برای درک ابتدایی مناسب است، اما از نظر فنی دقیق نیست.

- GET محدودیت طول مشخص و یکسانی در تمام مرورگرها و سرورها ندارد؛ محدودیت URL به محیط اجرا وابسته است.
    
- POST نیز محدودیت حجم مطلقاً نامحدود ندارد.
    
- سرورها، Frameworkها و تنظیمات زیرساختی می‌توانند حداکثر اندازه درخواست را محدود کنند.
    

بنابراین برای ارسال داده‌های حجیم، علاوه بر انتخاب POST باید محدودیت‌های سرور نیز بررسی شوند.

### **8.6. امنیت فرم‌های HTML**

برای طراحی فرم‌های امن باید چند نکته رعایت شود:

- استفاده از HTTPS برای انتقال اطلاعات.
    
- اعتبارسنجی اطلاعات در سمت سرور.
    
- بررسی نوع و اندازه فایل‌های آپلودشده.
    
- جلوگیری از حملات CSRF با استفاده از Tokenهای مناسب.
    
- جلوگیری از SQL Injection با استفاده از Parameterized Queries.
    
- عدم اعتماد به اطلاعات دریافتی از مرورگر.
    
- محدود کردن دسترسی به اطلاعات حساس.
    

## **9. واژه‌نامه تخصصی (Glossary)**

|اصطلاح انگلیسی|معادل فارسی|توضیح|
|---|---|---|
|Form Attributes|ویژگی‌های فرم|ویژگی‌هایی برای کنترل رفتار فرم|
|Action|مقصد ارسال|آدرس دریافت‌کننده اطلاعات|
|Target|هدف نمایش|محل نمایش پاسخ فرم|
|Method|روش ارسال|روش HTTP برای انتقال اطلاعات|
|GET|دریافت|روش HTTP برای دریافت اطلاعات|
|POST|ارسال|روش HTTP برای ارسال اطلاعات|
|Autocomplete|تکمیل خودکار|پیشنهاد اطلاعات قبلی توسط مرورگر|
|Novalidate|بدون اعتبارسنجی|غیرفعال کردن اعتبارسنجی داخلی فرم|
|Accept-Charset|کدگذاری کاراکتر|تعیین Character Encoding اطلاعات|
|Enctype|نوع کدگذاری|تعیین قالب ارسال اطلاعات فرم|
|Name|نام|نام فرم یا کلید داده ارسالی|
|Rel|رابطه|مشخص کردن ارتباط با مقصد مرتبط|
|UTF-8|کدگذاری UTF-8|استاندارد کدگذاری کاراکترها|
|Encoding|کدگذاری|تبدیل داده به قالب مشخص|
|Encryption|رمزنگاری|محافظت از اطلاعات با استفاده از کلید|
|Multipart|چندبخشی|قالب ارسال چند بخش از اطلاعات|
|Request Body|بدنه درخواست|بخشی از HTTP Request برای انتقال داده|
|Content-Type|نوع محتوا|مشخص کردن قالب داده ارسالی|
|Form Validation|اعتبارسنجی فرم|بررسی صحت اطلاعات واردشده|
|HTTPS|پروتکل امن HTTP|ارتباط رمزنگاری‌شده میان مرورگر و سرور|
|Frame|قاب|محدوده‌ای برای نمایش محتوای مستقل|
|Iframe|قاب درون‌صفحه‌ای|نمایش یک صفحه وب در صفحه دیگر|

## **10. سوالات تمرینی (Exercises)**

**تمرین 1 - مفهومی**

تفاوت ویژگی‌های `action` و `target` چیست؟ برای هرکدام یک مثال بنویسید.

**تمرین 2 - مقایسه‌ای**

تفاوت GET و POST را از نظر محل ارسال اطلاعات، کاربرد و محدودیت‌ها توضیح دهید.

**تمرین 3 - کدنویسی**

فرمی طراحی کنید که:

- اطلاعات نام و ایمیل را دریافت کند.
    
- اطلاعات را با POST ارسال کند.
    
- مقصد ارسال `/register` باشد.
    
- پاسخ در همان صفحه نمایش داده شود.
    
- تکمیل خودکار فعال باشد.
    
- کدگذاری کاراکترها UTF-8 باشد.
    

**تمرین 4 - تحلیل کد**

کد زیر را بررسی کنید و مشکلات احتمالی آن را مشخص کنید:

```
<form action="/upload" method="get" enctype="application/x-www-form-urlencoded">

  <label for="file">Upload File:</label>
  <input type="file" id="file" name="file">

  <input type="submit" value="Upload">

</form>
```

**تمرین 5 - پروژه کدنویسی**

یک فرم ثبت‌نام طراحی کنید که ویژگی‌های زیر را داشته باشد:

- ارسال اطلاعات با POST
    
- مقصد `/register`
    
- فعال بودن Autocomplete
    
- استفاده از UTF-8
    
- نمایش پاسخ در همان صفحه
    
- دریافت نام، ایمیل و رمز عبور
    
- اجباری بودن فیلدها
    
- استفاده از Novalidate برای غیرفعال کردن اعتبارسنجی داخلی فرم
    

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

- `action`: مقصد ارسال اطلاعات فرم را مشخص می‌کند.
    
- `target`: محل نمایش پاسخ فرم را تعیین می‌کند.
    

مثال:

```
<form action="/submit" target="_blank">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

در این مثال اطلاعات به `/submit` ارسال می‌شوند و پاسخ در تب جدید نمایش داده می‌شود.

### **پاسخ تمرین 2**

|ویژگی|GET|POST|
|---|---|---|
|محل ارسال|URL|Body|
|نمایش اطلاعات در URL|بله|خیر|
|کاربرد اصلی|دریافت اطلاعات|ارسال اطلاعات|
|Bookmark|مناسب|معمولاً نامناسب|
|محدودیت|محدودیت طول URL|محدودیت سرور و زیرساخت|

### **پاسخ تمرین 3**

```
<form
  action="/register"
  method="post"
  target="_self"
  autocomplete="on"
  accept-charset="UTF-8"
>

  <label for="name">Name:</label>
  <input type="text" id="name" name="name">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Register">

</form>
```

### **پاسخ تمرین 4**

مشکلات:

- برای آپلود فایل از GET استفاده شده است.
    
- `enctype` مناسب آپلود فایل نیست.
    
- برای ارسال فایل باید از POST و Multipart استفاده شود.
    

نسخه اصلاح‌شده:

```
<form action="/upload" method="post" enctype="multipart/form-data">

  <label for="file">Upload File:</label>
  <input type="file" id="file" name="file">

  <input type="submit" value="Upload">

</form>
```

### **پاسخ تمرین 5**

```
<form
  action="/register"
  method="post"
  target="_self"
  autocomplete="on"
  accept-charset="UTF-8"
  novalidate
>

  <label for="name">Full Name:</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password:</label>
  <input type="password" id="password" name="password" required>

  <input type="submit" value="Register">

</form>
```

در این مثال تمام ویژگی‌های درخواستی استفاده شده‌اند.

## **12. چالش عملی (Mini Project / Challenge)**

### **پروژه: فرم آپلود فایل و ثبت اطلاعات کاربر (File Upload Form)**

**هدف:** طراحی فرمی برای دریافت اطلاعات کاربر و آپلود فایل.

**امکانات موردنیاز:**

- دریافت نام کاربر
    
- دریافت ایمیل
    
- انتخاب تصویر پروفایل
    
- ارسال اطلاعات با POST
    
- استفاده از Multipart
    
- استفاده از UTF-8
    
- فعال بودن Autocomplete
    
- نمایش پاسخ در همان صفحه
    

**مراحل پیشنهادی:**

1. ایجاد ساختار HTML.
    
2. ایجاد عنصر Form.
    
3. تنظیم Action و Method.
    
4. تنظیم Enctype روی `multipart/form-data`.
    
5. اضافه کردن Inputهای موردنیاز.
    
6. تعریف Label برای فیلدها.
    
7. تنظیم ویژگی‌های موردنیاز فرم.
    
8. ایجاد دکمه Submit.
    
9. بررسی ساختار فرم و ارسال اطلاعات.
    

**نتیجه مورد انتظار:** یک فرم استاندارد برای دریافت اطلاعات کاربر و ارسال فایل به Backend.

## **13. سوالات مصاحبه یا ارزیابی (Interview / Review Questions)**

**سوال 1:** ویژگی `action` چه وظیفه‌ای دارد؟

پاسخ: مقصدی را مشخص می‌کند که اطلاعات فرم پس از ارسال به آن فرستاده می‌شوند.

**سوال 2:** مقدار پیش‌فرض ویژگی `method` چیست؟

پاسخ: `GET`

**سوال 3:** تفاوت `_blank` و `_self` چیست؟

پاسخ: `_blank` پاسخ را در تب یا پنجره جدید و `_self` پاسخ را در صفحه فعلی نمایش می‌دهد.

**سوال 4:** چرا برای آپلود فایل به `multipart/form-data` نیاز داریم؟

پاسخ: زیرا این قالب امکان ارسال فایل و سایر اطلاعات فرم را در بخش‌های مختلف یک درخواست HTTP فراهم می‌کند.

**سوال 5:** ویژگی `novalidate` چه کاری انجام می‌دهد؟

پاسخ: اعتبارسنجی داخلی HTML را هنگام ارسال فرم غیرفعال می‌کند.

## **14. جمع‌بندی (Summary)**

در این فصل با ویژگی‌های عنصر `<form>` آشنا شدیم و یاد گرفتیم چگونه رفتار فرم‌ها را کنترل کنیم.

مهم‌ترین مفاهیم:

- `action`: تعیین مقصد ارسال اطلاعات.
    
- `target`: تعیین محل نمایش پاسخ.
    
- `method`: تعیین روش ارسال اطلاعات.
    
- `autocomplete`: کنترل پیشنهاد تکمیل خودکار.
    
- `novalidate`: غیرفعال کردن اعتبارسنجی داخلی فرم.
    
- `accept-charset`: تعیین کدگذاری کاراکترها.
    
- `enctype`: تعیین قالب کدگذاری اطلاعات ارسالی.
    
- `name`: تعیین نام فرم.
    
- `rel`: تعیین رابطه با مقصد مرتبط.
    

### **بعد از مطالعه این فصل باید بتوانید:**

- ویژگی‌های مختلف عنصر Form را بشناسید.
    
- مقصد و روش ارسال اطلاعات را تنظیم کنید.
    
- تفاوت مقادیر Target را توضیح دهید.
    
- Autocomplete و Novalidate را مدیریت کنید.
    
- قالب مناسب ارسال فایل را انتخاب کنید.
    
- از UTF-8 برای پشتیبانی از زبان‌های مختلف استفاده کنید.
    
- ساختار یک فرم ثبت‌نام و آپلود فایل را طراحی کنید.
    

---