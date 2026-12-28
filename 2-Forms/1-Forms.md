# **فصل 1 - فرم‌ها در HTML (HTML Forms)**

## **1. مقدمه (Introduction)**

فرم‌ها (Forms) یکی از مهم‌ترین بخش‌های HTML هستند که برای دریافت اطلاعات از کاربران و ارسال آن‌ها به سرور استفاده می‌شوند.

تقریباً در تمام وب‌سایت‌های تعاملی با فرم‌ها سروکار داریم؛ مانند:

- فرم ثبت‌نام (Registration Form)
    
- فرم ورود (Login Form)
    
- فرم تماس با ما (Contact Form)
    
- فرم جستجو (Search Form)
    
- فرم ثبت سفارش (Order Form)
    
- فرم نظرسنجی (Survey Form)
    

### **فرم HTML چگونه کار می‌کند؟**

فرآیند کلی کار یک فرم به این شکل است:

1. کاربر اطلاعات موردنظر را در فیلدهای فرم وارد می‌کند.
    
2. کاربر دکمه ارسال (Submit) را انتخاب می‌کند.
    
3. مرورگر اطلاعات فرم را جمع‌آوری می‌کند.
    
4. اطلاعات بر اساس تنظیمات فرم به یک آدرس مشخص ارسال می‌شوند.
    
5. سرور اطلاعات را دریافت و پردازش می‌کند.
    
6. سرور می‌تواند نتیجه پردازش را به مرورگر برگرداند.
    

**نکته:** HTML مسئول ایجاد ساختار فرم است. پردازش اطلاعات معمولاً با استفاده از زبان‌های سمت سرور مانند PHP، Python، Node.js یا سایر فناوری‌ها انجام می‌شود.

## **2. توضیح مفهومی (Main Explanation)**

### **2.1. عنصر Form**

عنصر `<form>` برای ایجاد یک فرم HTML استفاده می‌شود.

این عنصر نقش یک Container (محفظه) را دارد و سایر عناصر مربوط به دریافت اطلاعات را درون خود قرار می‌دهد.

ساختار کلی:

```
<form>
  <!-- Form Elements -->
</form>
```

عناصر مختلفی می‌توانند داخل یک فرم قرار بگیرند:

- Text Fields
    
- Radio Buttons
    
- Checkboxes
    
- Submit Buttons
    
- Select Elements
    
- Textareas
    

مثال:

```
<form>
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Submit">
</form>
```

در این مثال:

- `<form>` محدوده فرم را مشخص می‌کند.
    
- `<label>` عنوان هر فیلد را مشخص می‌کند.
    
- `<input>` برای دریافت اطلاعات استفاده می‌شود.
    
- `type` نوع فیلد را تعیین می‌کند.
    
- `id` شناسه اختصاصی عنصر است.
    
- `name` نام داده‌ای است که هنگام ارسال فرم استفاده می‌شود.
    

### **2.2. عنصر Input**

عنصر `<input>` پرکاربردترین عنصر برای دریافت اطلاعات از کاربر است.

این عنصر می‌تواند با توجه به مقدار ویژگی `type` به شکل‌های مختلفی نمایش داده شود.

برخی از انواع آن:

|نوع Input|کاربرد|
|---|---|
|`text`|دریافت متن تک‌خطی|
|`email`|دریافت آدرس ایمیل|
|`password`|دریافت رمز عبور|
|`number`|دریافت عدد|
|`radio`|انتخاب یک گزینه از چند گزینه|
|`checkbox`|انتخاب صفر یا چند گزینه|
|`submit`|ارسال فرم|
|`button`|ایجاد دکمه|
|`date`|انتخاب تاریخ|
|`file`|انتخاب فایل|
|`hidden`|نگهداری داده مخفی در فرم|

مثال:

```
<form>
  <input type="text">
  <input type="email">
  <input type="password">
  <input type="number">
  <input type="date">
</form>
```

**نکته:** جزئیات انواع مختلف Input در مبحث HTML Input Types بررسی می‌شوند.

### **2.3. فیلدهای متنی (Text Fields)**

برای دریافت متن تک‌خطی از کاربر از ویژگی زیر استفاده می‌کنیم:

```
<input type="text">
```

مثال:

```
<form>
  <label for="fname">First Name:</label>
  <input type="text" id="fname" name="fname">

  <label for="lname">Last Name:</label>
  <input type="text" id="lname" name="lname">
</form>
```

در این مثال دو فیلد برای دریافت نام و نام خانوادگی ایجاد شده است.

**نکات مهم:**

- فیلدهای Text به‌صورت پیش‌فرض عرضی معادل حدود 20 کاراکتر دارند.
    
- خود عنصر `<form>` به‌صورت پیش‌فرض ظاهر قابل مشاهده‌ای ندارد.
    
- برای تنظیم اندازه، رنگ، فاصله و ظاهر فیلدها می‌توان از CSS استفاده کرد.
    

### **2.4. عنصر Label**

عنصر `<label>` برای مشخص کردن عنوان یا توضیح یک فیلد فرم استفاده می‌شود.

ساختار:

```
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

ویژگی `for` در عنصر Label باید با مقدار `id` عنصر Input مرتبط برابر باشد.

در مثال بالا:

- مقدار `for="username"` به عنصر Input اشاره می‌کند.
    
- مقدار `id="username"` شناسه همان Input است.
    

**مزایای استفاده از Label:**

- مشخص می‌کند هر فیلد چه اطلاعاتی دریافت می‌کند.
    
- استفاده از فرم را برای کاربران آسان‌تر می‌کند.
    
- به کاربران Screen Reader کمک می‌کند تا عنوان فیلد را تشخیص دهند.
    
- با کلیک روی متن Label، فیلد مرتبط نیز فعال می‌شود.
    
- برای Radio Button و Checkbox امکان انتخاب گزینه با کلیک روی متن آن فراهم می‌شود.
    

### **2.5. دکمه‌های رادیویی (Radio Buttons)**

Radio Button برای انتخاب **فقط یک گزینه** از میان چند گزینه محدود استفاده می‌شود.

ساختار:

```
<input type="radio" name="gender" value="male">
```

مثال:

```
<form>
  <p>Select your favorite language:</p>

  <input type="radio" id="html" name="language" value="HTML">
  <label for="html">HTML</label>

  <input type="radio" id="css" name="language" value="CSS">
  <label for="css">CSS</label>

  <input type="radio" id="js" name="language" value="JavaScript">
  <label for="js">JavaScript</label>
</form>
```

**نکته بسیار مهم:**

برای اینکه چند Radio Button در یک گروه قرار بگیرند و فقط امکان انتخاب یکی از آن‌ها وجود داشته باشد، باید مقدار `name` آن‌ها یکسان باشد.

در مثال بالا هر سه گزینه دارای `name="language"` هستند.

تفاوت ویژگی‌ها:

- `id`: شناسه اختصاصی هر گزینه است.
    
- `name`: گروه مربوط به گزینه‌ها را مشخص می‌کند.
    
- `value`: مقداری است که در صورت انتخاب گزینه ارسال می‌شود.
    

### **2.6. چک‌باکس‌ها (Checkboxes)**

Checkbox برای انتخاب صفر، یک یا چند گزینه از میان چند گزینه استفاده می‌شود.

ساختار:

```
<input type="checkbox" name="vehicle" value="car">
```

مثال:

```
<form>
  <p>Which vehicles do you have?</p>

  <input type="checkbox" id="bike" name="vehicle" value="Bike">
  <label for="bike">Bike</label>

  <input type="checkbox" id="car" name="vehicle" value="Car">
  <label for="car">Car</label>

  <input type="checkbox" id="boat" name="vehicle" value="Boat">
  <label for="boat">Boat</label>
</form>
```

در این مثال کاربر می‌تواند هر سه گزینه را انتخاب کند، فقط یکی را انتخاب کند یا هیچ‌کدام را انتخاب نکند.

**تفاوت Radio Button و Checkbox:**

|ویژگی|Radio Button|Checkbox|
|---|---|---|
|انتخاب چند گزینه|خیر|بله|
|انتخاب یک گزینه|بله|بله|
|امکان انتخاب هیچ گزینه‌ای|بله|بله|
|استفاده اصلی|انتخاب یک گزینه از گروه|انتخاب چند گزینه مستقل|

### **2.7. دکمه ارسال (Submit Button)**

برای ارسال اطلاعات فرم از Submit Button استفاده می‌شود.

یکی از روش‌های ایجاد آن:

```
<input type="submit" value="Submit">
```

ویژگی `value` متن نمایش داده‌شده روی دکمه را مشخص می‌کند.

مثال:

```
<form action="/submit.php">
  <label for="fname">First Name:</label>
  <input type="text" id="fname" name="fname">

  <label for="lname">Last Name:</label>
  <input type="text" id="lname" name="lname">

  <input type="submit" value="Send">
</form>
```

در این مثال:

- کاربر نام و نام خانوادگی خود را وارد می‌کند.
    
- با کلیک روی دکمه Send، مرورگر اطلاعات فرم را ارسال می‌کند.
    
- مقصد ارسال اطلاعات با ویژگی `action` مشخص شده است.
    
- فایل سمت سرور باید درخواست را دریافت و پردازش کند.
    

### **2.8. ویژگی Name در Input**

ویژگی `name` یکی از مهم‌ترین ویژگی‌های عناصر فرم است.

این ویژگی نامی را مشخص می‌کند که مرورگر هنگام ارسال اطلاعات برای هر فیلد استفاده می‌کند.

مثال صحیح:

```
<form action="/submit.php">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <input type="submit" value="Submit">
</form>
```

در این مثال اگر کاربر مقدار `Ali` را وارد کند، داده‌ای با این ساختار ارسال می‌شود:

```
username=Ali
```

اما اگر ویژگی `name` را حذف کنیم:

```
<form action="/submit.php">
  <label for="username">Username:</label>
  <input type="text" id="username">

  <input type="submit" value="Submit">
</form>
```

مقدار واردشده در فیلد Username به‌عنوان داده فرم ارسال نمی‌شود.

**نکته:** داشتن `id` به‌تنهایی کافی نیست. برای ارسال مقدار یک فیلد معمولاً باید ویژگی `name` داشته باشد.

## **3. ساختار، قواعد و نحوه استفاده (Syntax / Structure / Rules)**

### **3.1. ساختار استاندارد یک فرم**

یک فرم استاندارد معمولاً از اجزای زیر تشکیل می‌شود:

```
<form action="/submit.php" method="post">
  <label for="username">Username:</label>
  <input type="text" id="username" name="username">

  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <input type="submit" value="Submit">
</form>
```

اجزای اصلی:

|عنصر یا ویژگی|وظیفه|
|---|---|
|`form`|ایجاد محدوده فرم|
|`action`|تعیین مقصد ارسال اطلاعات|
|`method`|تعیین روش ارسال اطلاعات|
|`label`|تعیین عنوان فیلد|
|`input`|دریافت اطلاعات|
|`id`|شناسایی عنصر در صفحه|
|`name`|تعیین نام داده ارسالی|
|`value`|تعیین مقدار داده یا متن دکمه|

### **3.2. ویژگی Action**

ویژگی `action` مشخص می‌کند اطلاعات فرم پس از ارسال به کدام آدرس فرستاده شوند.

مثال:

```
<form action="/submit.php">
  <input type="text" name="username">
  <input type="submit" value="Submit">
</form>
```

در این مثال اطلاعات به مسیر زیر ارسال می‌شوند:

```
/submit.php
```

این مسیر باید به یک پردازشگر سمت سرور معتبر اشاره کند.

اگر `action` مشخص نشود، مرورگر معمولاً اطلاعات را به آدرس صفحه فعلی ارسال می‌کند.

### **3.3. ویژگی Method**

ویژگی `method` روش ارسال اطلاعات فرم را مشخص می‌کند.

دو روش رایج عبارت‌اند از:

- `GET`
    
- `POST`
    

**روش GET:**

```
<form action="/search" method="get">
  <input type="text" name="query">
  <input type="submit" value="Search">
</form>
```

در این روش اطلاعات فرم معمولاً به Query String در URL اضافه می‌شوند.

مثلاً:

```
/search?query=HTML
```

ویژگی‌های GET:

- اطلاعات در URL قابل مشاهده هستند.
    
- برای جستجو و دریافت اطلاعات مناسب است.
    
- امکان ذخیره URL در Bookmark وجود دارد.
    
- برای ارسال اطلاعات حساس مناسب نیست.
    
- محدودیت طول URL به مرورگر و سرور وابسته است.
    

**روش POST:**

```
<form action="/register" method="post">
  <input type="text" name="username">
  <input type="password" name="password">
  <input type="submit" value="Register">
</form>
```

در این روش اطلاعات معمولاً در Body درخواست HTTP ارسال می‌شوند.

ویژگی‌های POST:

- اطلاعات در Query String آدرس نمایش داده نمی‌شوند.
    
- برای ثبت اطلاعات و ایجاد یا تغییر داده‌ها مناسب است.
    
- محدودیت طول آن مانند GET به طول URL وابسته نیست.
    
- برای ارسال اطلاعات حساس باید از HTTPS استفاده شود.
    

|ویژگی|GET|POST|
|---|---|---|
|محل ارسال داده|URL|Request Body|
|نمایش داده در URL|بله|خیر|
|مناسب برای جستجو|بله|معمولاً خیر|
|مناسب برای ثبت اطلاعات|معمولاً خیر|بله|
|Bookmark کردن درخواست|مناسب|معمولاً مناسب نیست|
|امنیت ذاتی|ندارد|ندارد|

> نکته امنیتی: استفاده از POST به‌تنهایی اطلاعات را رمزنگاری نمی‌کند. برای محافظت از اطلاعات در مسیر انتقال باید از HTTPS استفاده شود.

### **3.4. ویژگی Value**

ویژگی `value` مقدار اولیه یک فیلد یا مقدار ارسالی آن را مشخص می‌کند.

مثال:

```
<form>
  <label for="username">Username:</label>
  <input type="text" id="username" name="username" value="Ali">
</form>
```

در این مثال مقدار اولیه فیلد `Ali` است.

در دکمه Submit نیز از `value` برای تعیین متن دکمه استفاده می‌شود:

```
<input type="submit" value="Send Form">
```

### **3.5. ارتباط ویژگی‌های ID، Name و Value**

این سه ویژگی کاربردهای متفاوتی دارند.

```
<input
  type="text"
  id="username"
  name="user_name"
  value="Ali"
>
```

|ویژگی|مقدار|کاربرد|
|---|---|---|
|`id`|username|شناسایی عنصر در صفحه|
|`name`|user_name|نام داده هنگام ارسال|
|`value`|Ali|مقدار اولیه فیلد|

در صورت ارسال فرم، داده به شکل زیر خواهد بود:

```
user_name=Ali
```

### **3.6. ویژگی Required**

ویژگی `required` مشخص می‌کند که کاربر باید یک فیلد را تکمیل کند.

```
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <input type="submit" value="Submit">
</form>
```

اگر کاربر فیلد را خالی بگذارد، مرورگر معمولاً از ارسال فرم جلوگیری می‌کند و پیام اعتبارسنجی نمایش می‌دهد.

### **3.7. ویژگی Placeholder**

ویژگی `placeholder` یک متن راهنما داخل فیلد نمایش می‌دهد.

```
<input
  type="text"
  name="username"
  placeholder="Enter your username"
>
```

این متن با وارد کردن اطلاعات توسط کاربر از داخل فیلد کنار می‌رود.

**تفاوت Placeholder و Value:**

- `placeholder`: متن راهنما است و معمولاً به‌عنوان مقدار فیلد ارسال نمی‌شود.
    
- `value`: مقدار واقعی فیلد است و در صورت داشتن `name` و شرایط مناسب ارسال می‌شود.
    

## **4. مثال‌های آموزشی (Examples)**

### **مثال 1: فرم دریافت نام**

**هدف:** دریافت نام کاربر.

```
<form>
  <label for="name">Your Name:</label>
  <input type="text" id="name" name="name">

  <input type="submit" value="Submit">
</form>
```

توضیحات:

- یک فرم ایجاد شده است.
    
- Label عنوان فیلد را مشخص می‌کند.
    
- Input اطلاعات متنی دریافت می‌کند.
    
- با Submit فرم ارسال می‌شود.
    

### **مثال 2: فرم انتخاب زبان برنامه‌نویسی**

**هدف:** اجازه انتخاب فقط یک زبان.

```
<form>
  <p>Choose your favorite language:</p>

  <input type="radio" id="html" name="language" value="HTML">
  <label for="html">HTML</label>

  <input type="radio" id="css" name="language" value="CSS">
  <label for="css">CSS</label>

  <input type="radio" id="javascript" name="language" value="JavaScript">
  <label for="javascript">JavaScript</label>

  <input type="submit" value="Submit">
</form>
```

دلیل استفاده از Radio Button این است که کاربر باید فقط یک گزینه را انتخاب کند.

### **مثال 3: فرم انتخاب مهارت‌ها**

**هدف:** اجازه انتخاب چند مهارت.

```
<form>
  <p>Select your skills:</p>

  <input type="checkbox" id="html" name="skills" value="HTML">
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="skills" value="CSS">
  <label for="css">CSS</label>

  <input type="checkbox" id="js" name="skills" value="JavaScript">
  <label for="js">JavaScript</label>

  <input type="submit" value="Submit">
</form>
```

در این مثال کاربر می‌تواند چند مهارت را هم‌زمان انتخاب کند.

نکته: استفاده از `name` یکسان برای Checkboxها باعث می‌شود داده‌های انتخاب‌شده با یک نام ارسال شوند.

### **مثال 4: فرم ثبت‌نام ساده**

**هدف:** دریافت اطلاعات اولیه کاربر.

```
<form action="/register" method="post">

  <label for="fullname">Full Name:</label>
  <input type="text" id="fullname" name="fullname" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password:</label>
  <input type="password" id="password" name="password" required>

  <p>Choose your gender:</p>

  <input type="radio" id="male" name="gender" value="Male">
  <label for="male">Male</label>

  <input type="radio" id="female" name="gender" value="Female">
  <label for="female">Female</label>

  <p>Select your interests:</p>

  <input type="checkbox" id="coding" name="interests" value="Coding">
  <label for="coding">Coding</label>

  <input type="checkbox" id="design" name="interests" value="Design">
  <label for="design">Design</label>

  <input type="submit" value="Register">

</form>
```

نکات آموزشی:

- برای دریافت ایمیل از `type="email"` استفاده شده است.
    
- برای رمز عبور از `type="password"` استفاده شده است.
    
- ویژگی `required` تکمیل برخی فیلدها را اجباری می‌کند.
    
- برای انتخاب جنسیت از Radio Button استفاده شده است.
    
- برای انتخاب علاقه‌مندی‌ها از Checkbox استفاده شده است.
    
- روش ارسال اطلاعات POST در نظر گرفته شده است.
    

## **5. مثال‌های کاربردی (Practical Examples)**

### **5.1. فرم جستجو**

```
<form action="/search" method="get">
  <label for="search">Search:</label>
  <input type="text" id="search" name="q" placeholder="Search something...">

  <input type="submit" value="Search">
</form>
```

**کاربرد:** جستجوی محصولات، مقالات یا مطالب یک وب‌سایت.

در اینجا GET انتخاب مناسبی است، زیرا کاربر می‌تواند آدرس جستجو را ذخیره یا برای دیگران ارسال کند.

### **5.2. فرم تماس با ما**

```
<form action="/contact" method="post">

  <label for="name">Name:</label>
  <input type="text" id="name" name="name" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="message">Message:</label>
  <textarea id="message" name="message" required></textarea>

  <input type="submit" value="Send Message">

</form>
```

**کاربرد:** دریافت پیام و اطلاعات تماس کاربران.

### **5.3. فرم نظرسنجی**

```
<form action="/survey" method="post">

  <p>How did you find our website?</p>

  <input type="radio" id="google" name="source" value="Google">
  <label for="google">Google</label>

  <input type="radio" id="social" name="source" value="Social Media">
  <label for="social">Social Media</label>

  <input type="radio" id="friend" name="source" value="Friend">
  <label for="friend">Friend</label>

  <p>Which topics interest you?</p>

  <input type="checkbox" id="html" name="topics" value="HTML">
  <label for="html">HTML</label>

  <input type="checkbox" id="css" name="topics" value="CSS">
  <label for="css">CSS</label>

  <input type="checkbox" id="js" name="topics" value="JavaScript">
  <label for="js">JavaScript</label>

  <input type="submit" value="Submit Survey">

</form>
```

**کاربرد:** دریافت بازخورد و بررسی علایق کاربران.

## **6. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: فراموش کردن ویژگی Name**

نمونه اشتباه:

```
<input type="text" id="username">
```

مشکل: مقدار فیلد هنگام ارسال فرم به‌عنوان یک داده نام‌گذاری‌شده ارسال نمی‌شود.

نمونه صحیح:

```
<input type="text" id="username" name="username">
```

### **اشتباه 2: یکسان نبودن Name در Radio Buttonها**

نمونه اشتباه:

```
<input type="radio" name="html" value="HTML">
<input type="radio" name="css" value="CSS">
```

مشکل: مرورگر این گزینه‌ها را متعلق به دو گروه متفاوت می‌داند و کاربر می‌تواند هر دو را انتخاب کند.

نمونه صحیح:

```
<input type="radio" name="language" value="HTML">
<input type="radio" name="language" value="CSS">
```

### **اشتباه 3: ارتباط نادرست Label و Input**

نمونه اشتباه:

```
<label for="username">Username:</label>
<input type="text" id="user">
```

مشکل: مقدار `for` با `id` برابر نیست.

نمونه صحیح:

```
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

### **اشتباه 4: استفاده نادرست از Radio و Checkbox**

- اگر کاربر باید فقط یک گزینه را انتخاب کند، Radio Button مناسب است.
    
- اگر کاربر می‌تواند چند گزینه انتخاب کند، Checkbox مناسب است.
    

### **اشتباه 5: تصور اینکه POST اطلاعات را رمزنگاری می‌کند**

نمونه اشتباه:

```
<form method="post">
```

تصور اشتباه: اطلاعات این فرم به‌صورت خودکار رمزنگاری شده‌اند.

روش صحیح:

- استفاده از HTTPS برای رمزنگاری ارتباط.
    
- اعتبارسنجی اطلاعات در سمت سرور.
    
- محافظت از اطلاعات حساس.
    
- استفاده از سازوکارهای امنیتی مناسب مانند CSRF Protection.
    

### **اشتباه 6: استفاده از Label بدون ارتباط صحیح**

هر فیلد مهم باید Label قابل‌دسترسی داشته باشد. استفاده از Placeholder به‌تنهایی جایگزین مناسبی برای Label نیست.

## **7. نکات مهم و کلیدی (Key Notes)**

- `<form>` عنصر اصلی ایجاد فرم در HTML است.
    
- `<input>` پرکاربردترین عنصر دریافت اطلاعات است.
    
- ویژگی `type` نوع Input را مشخص می‌کند.
    
- `type="text"` برای دریافت متن تک‌خطی استفاده می‌شود.
    
- `type="radio"` برای انتخاب یک گزینه از یک گروه است.
    
- `type="checkbox"` برای انتخاب چند گزینه مستقل است.
    
- `type="submit"` برای ارسال فرم استفاده می‌شود.
    
- ویژگی `action` مقصد ارسال اطلاعات را مشخص می‌کند.
    
- ویژگی `method` روش ارسال اطلاعات را تعیین می‌کند.
    
- GET اطلاعات را معمولاً در URL قرار می‌دهد.
    
- POST اطلاعات را معمولاً در Body درخواست قرار می‌دهد.
    
- ویژگی `name` برای ارسال مقدار فیلد ضروری است.
    
- ویژگی `id` برای شناسایی عنصر در صفحه استفاده می‌شود.
    
- مقدار `for` در Label باید با `id` عنصر مرتبط یکسان باشد.
    
- ویژگی `value` مقدار فیلد یا متن دکمه را مشخص می‌کند.
    
- ویژگی `required` تکمیل فیلد را اجباری می‌کند.
    
- ویژگی `placeholder` متن راهنما نمایش می‌دهد.
    
- فرم به‌تنهایی اطلاعات را پردازش نمی‌کند؛ برای پردازش معمولاً به Backend نیاز داریم.
    
- ارسال اطلاعات حساس بدون HTTPS ایمن نیست.
    

## **8. نکات تکمیلی و فراتر از منبع (Beyond the Source)**

### **8.1. تفاوت Frontend و Backend در فرم‌ها**

فرم‌ها یکی از نقاط ارتباطی مهم میان Frontend و Backend هستند.

|Frontend|Backend|
|---|---|
|ایجاد فرم|دریافت اطلاعات|
|نمایش Inputها|پردازش اطلاعات|
|دریافت اطلاعات کاربر|اعتبارسنجی سمت سرور|
|نمایش پیام خطا|ذخیره اطلاعات در Database|
|ارسال درخواست|ارسال پاسخ به مرورگر|

مثلاً در یک فرم ثبت‌نام:

- HTML ساختار فرم را ایجاد می‌کند.
    
- CSS ظاهر فرم را طراحی می‌کند.
    
- JavaScript می‌تواند تعامل و اعتبارسنجی سمت کاربر را انجام دهد.
    
- Backend اطلاعات را بررسی و در صورت معتبر بودن ذخیره می‌کند.
    

### **8.2. اعتبارسنجی فرم (Form Validation)**

اعتبارسنجی یعنی بررسی اینکه اطلاعات واردشده توسط کاربر شرایط موردنظر را دارند یا خیر.

HTML قابلیت‌های اولیه‌ای برای اعتبارسنجی دارد.

مثال:

```
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="age">Age:</label>
  <input type="number" id="age" name="age" min="18" max="100" required>

  <input type="submit" value="Submit">
</form>
```

در این مثال:

- `type="email"` ساختار ایمیل را بررسی می‌کند.
    
- `required` خالی نبودن فیلد را بررسی می‌کند.
    
- `min="18"` حداقل عدد مجاز را مشخص می‌کند.
    
- `max="100"` حداکثر عدد مجاز را مشخص می‌کند.
    

**نکته امنیتی:** اعتبارسنجی سمت مرورگر قابل دور زدن است. بنابراین Backend باید تمام اطلاعات را مجدداً بررسی کند.

### **8.3. مفهوم Successful Controls**

همه عناصر داخل فرم الزاماً هنگام ارسال اطلاعات به سرور فرستاده نمی‌شوند.

به عناصری که شرایط لازم برای ارسال را دارند، Successful Controls گفته می‌شود.

برخی از شرایط مهم:

- عنصر باید دارای `name` معتبر باشد.
    
- Checkbox انتخاب‌نشده ارسال نمی‌شود.
    
- Radio Button انتخاب‌نشده ارسال نمی‌شود.
    
- عناصر غیرفعال با ویژگی `disabled` ارسال نمی‌شوند.
    
- دکمه Submit معمولاً زمانی به‌عنوان داده ارسال می‌شود که همان دکمه باعث ارسال فرم شده باشد.
    

مثال:

```
<form action="/submit" method="get">
  <input type="text" name="username" value="Ali">

  <input type="checkbox" name="newsletter" value="yes">

  <input type="submit" value="Submit">
</form>
```

اگر کاربر Checkbox را انتخاب نکند، داده `newsletter` ارسال نخواهد شد.

### **8.4. تفاوت GET و POST از دید طراحی نرم‌افزار**

انتخاب بین GET و POST باید بر اساس هدف درخواست باشد، نه صرفاً نوع اطلاعات.

**GET:**

- برای خواندن یا جستجوی اطلاعات استفاده می‌شود.
    
- درخواست آن معمولاً باید بدون تغییر وضعیت سرور باشد.
    
- می‌تواند Cache شود.
    
- URL آن قابل اشتراک‌گذاری است.
    

**POST:**

- برای ارسال داده به سرور استفاده می‌شود.
    
- معمولاً برای ایجاد منابع یا انجام عملیات استفاده می‌شود.
    
- درخواست آن به‌طور معمول قابل Cache شدن نیست.
    
- ارسال مجدد آن ممکن است عملیات را تکرار کند.
    

### **8.5. ارتباط فرم‌ها با Accessibility**

Accessibility به معنای قابل‌استفاده بودن وب‌سایت برای افراد با توانایی‌ها و شرایط مختلف است.

برای طراحی فرم قابل‌دسترسی:

- برای هر Input یک Label مشخص تعریف کنید.
    
- از توضیحات واضح استفاده کنید.
    
- خطاهای فرم را به‌صورت قابل‌فهم نمایش دهید.
    
- امکان استفاده از فرم با صفحه‌کلید را فراهم کنید.
    
- از ترتیب منطقی عناصر استفاده کنید.
    
- برای فیلدهای ضروری از نشانه‌گذاری مناسب استفاده کنید.
    

## **9. واژه‌نامه تخصصی (Glossary)**

|اصطلاح انگلیسی|معادل فارسی|توضیح|
|---|---|---|
|Form|فرم|ساختاری برای دریافت اطلاعات کاربر|
|Form Element|عنصر فرم|عناصر مورد استفاده در فرم|
|Input|ورودی|عنصر دریافت اطلاعات|
|Text Field|فیلد متنی|فیلد دریافت متن|
|Label|برچسب|عنوان یا توضیح یک فیلد|
|Radio Button|دکمه رادیویی|انتخاب یک گزینه از گروه|
|Checkbox|چک‌باکس|انتخاب صفر یا چند گزینه|
|Submit Button|دکمه ارسال|ارسال اطلاعات فرم|
|Form Handler|پردازشگر فرم|بخشی که اطلاعات فرم را پردازش می‌کند|
|Action|مقصد ارسال|آدرس دریافت‌کننده اطلاعات|
|Method|روش ارسال|تعیین روش HTTP برای ارسال داده|
|GET|دریافت|روش HTTP برای درخواست اطلاعات|
|POST|ارسال|روش HTTP برای ارسال داده|
|Name|نام|کلید داده ارسالی|
|Value|مقدار|مقدار یک فیلد|
|ID|شناسه|شناسه اختصاصی عنصر|
|Placeholder|متن راهنما|متن موقت داخل فیلد|
|Required|اجباری|الزام به تکمیل فیلد|
|Validation|اعتبارسنجی|بررسی صحت اطلاعات|
|Frontend|سمت کاربر|بخش قابل مشاهده و تعاملی وب‌سایت|
|Backend|سمت سرور|بخش پردازش و مدیریت اطلاعات|
|Successful Controls|کنترل‌های قابل ارسال|عناصر فرم که شرایط ارسال را دارند|
|Accessibility|دسترس‌پذیری|امکان استفاده افراد مختلف از وب‌سایت|

## **10. سوالات تمرینی (Exercises)**

**تمرین 1 - مفهومی**

تفاوت بین `id` و `name` چیست؟ چرا وجود `name` برای ارسال اطلاعات فرم اهمیت دارد؟

**تمرین 2 - تشخیص**

برای هر سناریو مشخص کنید باید از Radio Button استفاده شود یا Checkbox:

- انتخاب جنسیت از میان چند گزینه
    
- انتخاب چند علاقه‌مندی
    
- انتخاب یک روش پرداخت
    
- انتخاب چند مهارت برنامه‌نویسی
    

**تمرین 3 - کدنویسی**

فرمی طراحی کنید که اطلاعات زیر را از کاربر دریافت کند:

- نام
    
- نام خانوادگی
    
- ایمیل
    
- شماره تلفن
    

تمام فیلدها باید Label و Name داشته باشند.

**تمرین 4 - تحلیل کد**

کد زیر چه مشکلی دارد؟

```
<form action="/register" method="post">
  <label for="username">Username:</label>
  <input type="text" id="user">

  <input type="radio" name="html" value="HTML">
  <input type="radio" name="css" value="CSS">

  <input type="submit" value="Register">
</form>
```

تمام اشتباهات را شناسایی و اصلاح کنید.

**تمرین 5 - پروژه کدنویسی**

یک فرم ثبت‌نام طراحی کنید که شامل موارد زیر باشد:

- نام و نام خانوادگی
    
- ایمیل
    
- رمز عبور
    
- انتخاب سطح مهارت با Radio Button
    
- انتخاب علاقه‌مندی‌ها با Checkbox
    
- دکمه ارسال
    

از `required` برای فیلدهای ضروری استفاده کنید.

## **11. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

- `id` شناسه عنصر در صفحه است و برای ارتباط Label، CSS و JavaScript استفاده می‌شود.
    
- `name` نام داده‌ای است که هنگام ارسال فرم استفاده می‌شود.
    

بنابراین اگر Input دارای `id` باشد ولی `name` نداشته باشد، مقدار آن معمولاً در داده‌های ارسالی فرم قرار نمی‌گیرد.

### **پاسخ تمرین 2**

|سناریو|عنصر مناسب|
|---|---|
|انتخاب جنسیت|Radio Button|
|انتخاب چند علاقه‌مندی|Checkbox|
|انتخاب یک روش پرداخت|Radio Button|
|انتخاب چند مهارت|Checkbox|

### **پاسخ تمرین 3**

```
<form>
  <label for="firstname">First Name:</label>
  <input type="text" id="firstname" name="firstname" required>

  <label for="lastname">Last Name:</label>
  <input type="text" id="lastname" name="lastname" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="phone">Phone:</label>
  <input type="tel" id="phone" name="phone" required>

  <input type="submit" value="Submit">
</form>
```

### **پاسخ تمرین 4**

مشکلات کد:

- مقدار `for` با `id` برابر نیست.
    
- Input نام کاربری ویژگی `name` ندارد.
    
- Radio Buttonها دارای `name` متفاوت هستند.
    

نسخه اصلاح‌شده:

```
<form action="/register" method="post">

  <label for="username">Username:</label>
  <input type="text" id="username" name="username" required>

  <input type="radio" id="html" name="language" value="HTML">
  <label for="html">HTML</label>

  <input type="radio" id="css" name="language" value="CSS">
  <label for="css">CSS</label>

  <input type="submit" value="Register">

</form>
```

### **پاسخ تمرین 5**

```
<form action="/register" method="post">

  <label for="fullname">Full Name:</label>
  <input type="text" id="fullname" name="fullname" required>

  <label for="email">Email:</label>
  <input type="email" id="email" name="email" required>

  <label for="password">Password:</label>
  <input type="password" id="password" name="password" required>

  <p>Skill Level:</p>

  <input type="radio" id="beginner" name="level" value="Beginner">
  <label for="beginner">Beginner</label>

  <input type="radio" id="intermediate" name="level" value="Intermediate">
  <label for="intermediate">Intermediate</label>

  <input type="radio" id="advanced" name="level" value="Advanced">
  <label for="advanced">Advanced</label>

  <p>Interests:</p>

  <input type="checkbox" id="frontend" name="interests" value="Frontend">
  <label for="frontend">Frontend</label>

  <input type="checkbox" id="backend" name="interests" value="Backend">
  <label for="backend">Backend</label>

  <input type="checkbox" id="database" name="interests" value="Database">
  <label for="database">Database</label>

  <input type="submit" value="Register">

</form>
```

## **12. چالش عملی (Mini Project / Challenge)**

### **پروژه: فرم ثبت‌نام کاربران (User Registration Form)**

**هدف:** طراحی یک فرم ثبت‌نام کامل با استفاده از HTML.

**امکانات موردنیاز:**

- دریافت نام و نام خانوادگی
    
- دریافت ایمیل
    
- دریافت رمز عبور
    
- دریافت تاریخ تولد
    
- انتخاب جنسیت
    
- انتخاب مهارت‌های برنامه‌نویسی
    
- پذیرش قوانین وب‌سایت
    
- دکمه ثبت‌نام
    

**مراحل پیشنهادی:**

1. ایجاد ساختار اصلی HTML.
    
2. ایجاد عنصر Form.
    
3. اضافه کردن Inputهای متناسب با اطلاعات موردنیاز.
    
4. تعریف Label برای تمام فیلدها.
    
5. استفاده از Radio Button برای انتخاب یک گزینه.
    
6. استفاده از Checkbox برای انتخاب چند گزینه.
    
7. استفاده از ویژگی Required برای فیلدهای ضروری.
    
8. ایجاد دکمه Submit.
    
9. بررسی ساختار و ارتباط ویژگی‌های `id`، `for` و `name`.
    

**نتیجه مورد انتظار:** یک فرم ثبت‌نام ساختارمند که اطلاعات کاربران را دریافت و برای ارسال به Backend آماده می‌کند.

## **13. سوالات مصاحبه یا ارزیابی (Interview / Review Questions)**

**سوال 1:** عنصر `<form>` چه کاربردی دارد؟

پاسخ: برای ایجاد ساختار دریافت اطلاعات از کاربران و ارسال آن‌ها به یک مقصد مشخص استفاده می‌شود.

**سوال 2:** تفاوت Radio Button و Checkbox چیست؟

پاسخ: Radio Button برای انتخاب یک گزینه از یک گروه و Checkbox برای انتخاب صفر یا چند گزینه استفاده می‌شود.

**سوال 3:** تفاوت GET و POST چیست؟

پاسخ: GET معمولاً داده‌ها را در URL قرار می‌دهد، اما POST آن‌ها را در Body درخواست HTTP ارسال می‌کند.

**سوال 4:** چرا استفاده از ویژگی Name اهمیت دارد؟

پاسخ: زیرا Name کلید داده‌ای است که مرورگر هنگام ارسال فرم برای شناسایی مقدار هر فیلد استفاده می‌کند.

**سوال 5:** چرا باید از Label استفاده کنیم؟

پاسخ: برای مشخص کردن عنوان فیلد، بهبود تجربه کاربری و افزایش دسترس‌پذیری فرم برای کاربران و Screen Readerها.

## **14. جمع‌بندی (Summary)**

در این فصل با مفهوم Forms در HTML آشنا شدیم.

مهم‌ترین مواردی که یاد گرفتیم:

- عنصر `<form>` برای ایجاد فرم استفاده می‌شود.
    
- عنصر `<input>` انواع مختلفی از اطلاعات را دریافت می‌کند.
    
- عنصر `<label>` عنوان فیلدها را مشخص می‌کند.
    
- Radio Button برای انتخاب یک گزینه از گروه استفاده می‌شود.
    
- Checkbox برای انتخاب چند گزینه کاربرد دارد.
    
- Submit Button برای ارسال فرم استفاده می‌شود.
    
- ویژگی `action` مقصد ارسال اطلاعات را مشخص می‌کند.
    
- ویژگی `method` روش ارسال اطلاعات را تعیین می‌کند.
    
- GET و POST دو روش متداول ارسال اطلاعات هستند.
    
- ویژگی `name` برای ارسال مقدار فیلد اهمیت دارد.
    
- ویژگی `id` و `for` برای ارتباط عناصر استفاده می‌شوند.
    
- اعتبارسنجی سمت مرورگر جایگزین اعتبارسنجی سمت سرور نیست.
    

### **بعد از مطالعه این فصل باید بتوانید:**

- ساختار یک فرم HTML را ایجاد کنید.
    
- فیلدهای مختلف برای دریافت اطلاعات بسازید.
    
- از Label به‌درستی استفاده کنید.
    
- تفاوت Radio Button و Checkbox را تشخیص دهید.
    
- فرم‌های ساده ثبت‌نام، تماس و نظرسنجی طراحی کنید.
    
- کاربرد ویژگی‌های اصلی فرم را درک کنید.
    
- تفاوت روش‌های GET و POST را توضیح دهید.
    

---