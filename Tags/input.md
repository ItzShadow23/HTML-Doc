# **تگ** `<input>` **در HTML**

## **1. معرفی تگ** `<input>`

تگ `<input>` یکی از مهم‌ترین تگ‌های HTML برای دریافت اطلاعات از کاربران است.

این تگ برای ایجاد انواع کنترل‌های ورودی در فرم‌ها استفاده می‌شود؛ مانند:

- فیلد متنی
    
- فیلد رمز عبور
    
- انتخاب تاریخ و زمان
    
- انتخاب رنگ
    
- انتخاب فایل
    
- دکمه ارسال فرم
    
- گزینه‌های انتخابی مانند Checkbox و Radio Button
    

نوع کنترل ورودی با استفاده از ویژگی `type` مشخص می‌شود.

نکته: تگ `<input>` یک **Void Element** است؛ یعنی تگ بسته ندارد و نمی‌توان داخل آن محتوای دیگری قرار داد.

## **2. ساختار و Syntax**

```
<input type="text" name="username" placeholder="Enter your username">
```

ساختار کلی:

```
<input type="type" name="name" value="value">
```

ویژگی‌های مهم:

- `type`: نوع ورودی را مشخص می‌کند.
    
- `name`: نام فیلد را برای ارسال اطلاعات فرم تعیین می‌کند.
    
- `value`: مقدار اولیه یا مقدار فعلی ورودی را مشخص می‌کند.
    

## **3. انواع Input بر اساس ویژگی** `type`

ویژگی `type` تعیین می‌کند که ورودی چه نوع کنترلی باشد.

### **3.1 نوع** `text`

برای دریافت متن ساده و کوتاه از کاربر استفاده می‌شود.

```
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

### **3.2 نوع** `password`

برای دریافت رمز عبور استفاده می‌شود. کاراکترهای واردشده معمولاً به‌صورت مخفی نمایش داده می‌شوند.

```
<label for="password">Password:</label>
<input type="password" id="password" name="password">
```

نکته: مخفی بودن کاراکترها به معنی رمزنگاری یا امن بودن اطلاعات نیست. برای انتقال امن اطلاعات باید از HTTPS استفاده شود.

### **3.3 نوع** `email`

برای دریافت آدرس ایمیل استفاده می‌شود.

```
<label for="email">Email:</label>
<input type="email" id="email" name="email">
```

مرورگر می‌تواند ساختار کلی ایمیل را بررسی کند؛ اما این بررسی تضمین نمی‌کند که آدرس ایمیل واقعاً وجود داشته باشد.

### **3.4 نوع** `number`

برای دریافت مقدار عددی استفاده می‌شود.

```
<label for="age">Age:</label>
<input type="number" id="age" name="age" min="1" max="100">
```

ویژگی‌های مرتبط:

- `min`: حداقل مقدار مجاز.
    
- `max`: حداکثر مقدار مجاز.
    
- `step`: فاصله بین مقادیر مجاز.
    

```
<input type="number" min="0" max="100" step="5">
```

### **3.5 نوع** `tel`

برای دریافت شماره تلفن استفاده می‌شود.

```
<label for="phone">Phone:</label>
<input type="tel" id="phone" name="phone">
```

این نوع ورودی معمولاً در دستگاه‌های موبایل صفحه‌کلید مناسب‌تری برای وارد کردن شماره تلفن نمایش می‌دهد.

نکته: برخلاف `number`، نوع `tel` برای مقادیری طراحی شده که ممکن است شامل `+`، فاصله یا خط تیره باشند.

### **3.6 نوع** `url`

برای دریافت آدرس اینترنتی استفاده می‌شود.

```
<label for="website">Website:</label>
<input type="url" id="website" name="website">
```

مرورگر می‌تواند ساختار کلی URL را بررسی کند.

### **3.7 نوع** `search`

برای دریافت عبارت جستجو استفاده می‌شود.

```
<label for="search">Search:</label>
<input type="search" id="search" name="search">
```

ظاهر آن ممکن است در مرورگرهای مختلف با فیلد متنی معمولی تفاوت داشته باشد.

### **3.8 نوع** `date`

برای انتخاب تاریخ استفاده می‌شود.

```
<label for="birthday">Birthday:</label>
<input type="date" id="birthday" name="birthday">
```

ویژگی‌های مرتبط:

- `min`: اولین تاریخ مجاز.
    
- `max`: آخرین تاریخ مجاز.
    
- `value`: تاریخ پیش‌فرض.
    

```
<input type="date" min="2000-01-01" max="2026-12-31">
```

### **3.9 نوع** `time`

برای انتخاب ساعت استفاده می‌شود.

```
<label for="meeting">Meeting Time:</label>
<input type="time" id="meeting" name="meeting">
```

### **3.10 نوع** `datetime-local`

برای انتخاب تاریخ و ساعت بدون اطلاعات منطقه زمانی استفاده می‌شود.

```
<label for="appointment">Appointment:</label>
<input type="datetime-local" id="appointment" name="appointment">
```

### **3.11 نوع** `month`

برای انتخاب ماه و سال استفاده می‌شود.

```
<label for="month">Select Month:</label>
<input type="month" id="month" name="month">
```

### **3.12 نوع** `week`

برای انتخاب هفته‌ای از یک سال استفاده می‌شود.

```
<label for="week">Select Week:</label>
<input type="week" id="week" name="week">
```

### **3.13 نوع** `color`

برای انتخاب رنگ استفاده می‌شود.

```
<label for="color">Choose Color:</label>
<input type="color" id="color" name="color" value="#ff0000">
```

مقدار پیش‌فرض معمولاً با قالب Hexadecimal تعیین می‌شود.

### **3.14 نوع** `range`

برای انتخاب یک مقدار عددی از طریق یک Slider استفاده می‌شود.

```
<label for="volume">Volume:</label>
<input type="range" id="volume" name="volume" min="0" max="100" value="50">
```

ویژگی‌های مرتبط:

- `min`: حداقل مقدار.
    
- `max`: حداکثر مقدار.
    
- `step`: فاصله بین مقادیر.
    
- `value`: مقدار اولیه.
    

### **3.15 نوع** `checkbox`

برای انتخاب یا عدم انتخاب یک گزینه استفاده می‌شود.

```
<input type="checkbox" id="subscribe" name="subscribe" value="yes">
<label for="subscribe">Subscribe to newsletter</label>
```

ویژگی مهم:

- `checked`: باعث می‌شود Checkbox به‌صورت پیش‌فرض انتخاب شده باشد.

```
<input type="checkbox" id="terms" name="terms" checked>
<label for="terms">Accept Terms</label>
```

در صورت انتخاب Checkbox، مقدار آن همراه با نام فیلد ارسال می‌شود. اگر انتخاب نشده باشد، معمولاً اطلاعات آن ارسال نمی‌شود.

### **3.16 نوع** `radio`

برای انتخاب تنها یک گزینه از میان چند گزینه مرتبط استفاده می‌شود.

```
<input type="radio" id="male" name="gender" value="male">
<label for="male">Male</label>
<input type="radio" id="female" name="gender" value="female">
<label for="female">Female</label>
```

نکته مهم: برای قرار گرفتن Radio Buttonها در یک گروه، باید مقدار ویژگی `name` آن‌ها یکسان باشد.

ویژگی `checked` برای انتخاب پیش‌فرض یکی از گزینه‌ها استفاده می‌شود.

### **3.17 نوع** `file`

برای انتخاب و بارگذاری فایل از دستگاه کاربر استفاده می‌شود.

```
<label for="document">Upload File:</label>
<input type="file" id="document" name="document">
```

ویژگی‌های مرتبط:

- `accept`: محدود کردن نوع فایل‌های قابل انتخاب.
    
- `multiple`: اجازه انتخاب چند فایل.
    
- `capture`: درخواست استفاده از دوربین یا میکروفون در دستگاه‌های پشتیبانی‌شده.
    

```
<input type="file" name="image" accept="image/*">
```

مثال انتخاب چند فایل:

```
<input type="file" name="documents" multiple>
```

نکته: برای ارسال فایل به سرور، فرم باید از `method="post"` و `enctype="multipart/form-data"` استفاده کند.

### **3.18 نوع** `hidden`

برای نگهداری اطلاعاتی استفاده می‌شود که در صفحه به کاربر نمایش داده نمی‌شوند، اما همراه فرم ارسال می‌شوند.

```
<input type="hidden" name="userId" value="12345">
```

نکته: اطلاعات داخل Hidden Input محرمانه نیستند و کاربران می‌توانند مقدار آن را از طریق ابزارهای توسعه مرورگر مشاهده یا تغییر دهند.

### **3.19 نوع** `submit`

برای ایجاد دکمه ارسال فرم استفاده می‌شود.

```
<input type="submit" value="Submit Form">
```

با کلیک روی این ورودی، فرم ارسال می‌شود؛ مگر اینکه ارسال آن توسط تنظیمات یا JavaScript متوقف شود.

### **3.20 نوع** `reset`

برای بازگرداندن مقادیر کنترل‌های فرم به مقادیر اولیه استفاده می‌شود.

```
<input type="reset" value="Reset Form">
```

### **3.21 نوع** `button`

یک دکمه معمولی ایجاد می‌کند که به‌صورت پیش‌فرض عملی انجام نمی‌دهد.

```
<input type="button" value="Click Me">
```

معمولاً برای اجرای عملیات JavaScript استفاده می‌شود.

### **3.22 نوع** `image`

یک تصویر را به‌عنوان دکمه ارسال فرم نمایش می‌دهد.

```
<input type="image" src="submit.png" alt="Submit" width="100">
```

با کلیک روی تصویر، فرم ارسال می‌شود و مختصات کلیک نیز می‌توانند همراه اطلاعات فرم ارسال شوند.

## **4. ویژگی‌های عمومی و پرکاربرد** `<input>`

علاوه بر `type`، ویژگی‌های مختلفی برای کنترل رفتار و اعتبارسنجی ورودی وجود دارند.

### **4.1 ویژگی** `name`

نام فیلد را مشخص می‌کند و برای شناسایی مقدار آن هنگام ارسال فرم استفاده می‌شود.

```
<input type="text" name="username">
```

ورودی‌هایی که `name` ندارند، معمولاً در اطلاعات ارسالی فرم قرار نمی‌گیرند.

### **4.2 ویژگی** `value`

مقدار اولیه ورودی را مشخص می‌کند.

```
<input type="text" name="username" value="John">
```

برای انواعی مانند `text`، کاربر می‌تواند این مقدار را تغییر دهد.

### **4.3 ویژگی** `placeholder`

یک متن راهنما داخل فیلد نمایش می‌دهد که معمولاً با شروع ورود اطلاعات ناپدید می‌شود.

```
<input type="text" placeholder="Enter your name">
```

این ویژگی جایگزین `<label>` نیست.

### **4.4 ویژگی** `required`

مشخص می‌کند که تکمیل فیلد قبل از ارسال فرم ضروری است.

```
<input type="text" name="username" required>
```

### **4.5 ویژگی** `readonly`

مقدار ورودی را غیرقابل ویرایش می‌کند؛ اما مقدار آن همچنان می‌تواند همراه فرم ارسال شود.

```
<input type="text" name="username" value="John" readonly>
```

### **4.6 ویژگی** `disabled`

ورودی را غیرفعال می‌کند.

```
<input type="text" name="username" disabled>
```

ورودی غیرفعال:

- قابل تعامل نیست.
    
- معمولاً از ترتیب حرکت با Tab خارج می‌شود.
    
- همراه فرم ارسال نمی‌شود.
    

### **4.7 ویژگی** `min` **و** `max`

حداقل و حداکثر مقدار مجاز را مشخص می‌کنند.

```
<input type="number" min="1" max="100">
```

برای انواعی مانند `date` و `range` نیز کاربرد دارند.

### **4.8 ویژگی** `minlength` **و** `maxlength`

حداقل و حداکثر تعداد کاراکترهای مجاز را مشخص می‌کنند.

```
<input type="text" minlength="3" maxlength="20">
```

این ویژگی‌ها برای ورودی‌های متنی کاربرد دارند.

### **4.9 ویژگی** `pattern`

یک الگوی Regular Expression برای بررسی مقدار ورودی تعیین می‌کند.

```
<input type="text" name="code" pattern="[A-Z]{3}[0-9]{3}" required>
```

در این مثال، مقدار ورودی باید شامل سه حرف بزرگ انگلیسی و سپس سه رقم باشد.

### **4.10 ویژگی** `step`

فاصله بین مقادیر مجاز را مشخص می‌کند.

```
<input type="number" min="0" max="100" step="5">
```

در این مثال، مقادیر مجاز شامل `0`، `5`، `10` و ... هستند.

### **4.11 ویژگی** `autocomplete`

مشخص می‌کند مرورگر می‌تواند از اطلاعات ذخیره‌شده برای تکمیل خودکار ورودی استفاده کند یا خیر.

```
<input type="email" name="email" autocomplete="email">
```

مقادیر رایج:

- `on`
    
- `off`
    
- `name`
    
- `email`
    
- `username`
    
- `current-password`
    
- `new-password`
    
- `tel`
    
- `street-address`
    

### **4.12 ویژگی** `autofocus`

باعث می‌شود ورودی هنگام بارگذاری صفحه به‌صورت خودکار Focus شود.

```
<input type="text" name="username" autofocus>
```

معمولاً بهتر است در هر صفحه فقط یک کنترل از این ویژگی استفاده کند.

### **4.13 ویژگی** `multiple`

اجازه انتخاب چند مقدار را می‌دهد.

```
<input type="file" name="files" multiple>
```

همچنین برای ورودی‌های `email` امکان وارد کردن چند آدرس ایمیل را فراهم می‌کند.

### **4.14 ویژگی** `accept`

نوع فایل‌های قابل انتخاب را برای ورودی `file` مشخص می‌کند.

```
<input type="file" accept=".pdf,.docx">
```

یا:

```
<input type="file" accept="image/*">
```

این ویژگی فقط انتخاب فایل را در رابط کاربری محدود می‌کند و جایگزین بررسی نوع فایل در سمت سرور نیست.

### **4.15 ویژگی** `list`

ورودی را به یک عنصر `<datalist>` متصل می‌کند تا پیشنهادهایی برای تکمیل مقدار نمایش داده شوند.

```
<input type="text" name="browser" list="browsers">
<datalist id="browsers">
  <option value="Chrome">
  <option value="Firefox">
  <option value="Safari">
</datalist>
```

### **4.16 ویژگی** `form`

یک ورودی را به فرم مشخصی متصل می‌کند؛ حتی اگر خارج از تگ `<form>` قرار گرفته باشد.

```
<form id="userForm">
  <input type="text" name="username">
</form>
<input type="email" name="email" form="userForm">
```

مقدار `form` باید با `id` فرم موردنظر یکسان باشد.

### **4.17 ویژگی** `formaction`

آدرس مقصد ارسال فرم را برای یک دکمه ارسال مشخص می‌کند.

```
<input type="submit" value="Save" formaction="/save">
```

این ویژگی برای انواع `submit` و `image` کاربرد دارد.

### **4.18 ویژگی** `formmethod`

روش ارسال اطلاعات فرم را برای یک دکمه ارسال مشخص می‌کند.

```
<input type="submit" value="Search" formmethod="get">
```

مقادیر اصلی:

- `get`
    
- `post`
    

### **4.19 ویژگی** `formenctype`

نوع رمزگذاری اطلاعات هنگام ارسال فرم را برای یک دکمه ارسال مشخص می‌کند.

```
<input type="submit" value="Upload" formenctype="multipart/form-data">
```

این ویژگی به‌خصوص هنگام ارسال فایل کاربرد دارد.

### **4.20 ویژگی** `formtarget`

مشخص می‌کند پاسخ ارسال فرم در کدام پنجره یا قاب نمایش داده شود.

```
<input type="submit" value="Submit" formtarget="_blank">
```

مقادیر رایج:

- `_self`
    
- `_blank`
    
- `_parent`
    
- `_top`
    

### **4.21 ویژگی** `formnovalidate`

اعتبارسنجی خودکار فرم را هنگام استفاده از دکمه ارسال غیرفعال می‌کند.

```
<input type="submit" value="Submit Without Validation" formnovalidate>
```

### **4.22 ویژگی** `size`

عرض تقریبی فیلد متنی را بر اساس تعداد کاراکتر مشخص می‌کند.

```
<input type="text" name="username" size="30">
```

این ویژگی عرض دقیق بر حسب پیکسل تعیین نمی‌کند.

### **4.23 ویژگی** `dirname`

جهت نوشتار متن واردشده را نیز هنگام ارسال فرم ارسال می‌کند.

```
<input type="text" name="comment" dirname="comment.dir">
```

مقدار ارسالی معمولاً `ltr` یا `rtl` خواهد بود.

## **5. ویژگی‌های CSS مرتبط با** `<input>`

برای تغییر ظاهر ورودی‌ها می‌توان از CSS استفاده کرد.

|ویژگی CSS|کاربرد|
|---|---|
|`width`|تعیین عرض|
|`height`|تعیین ارتفاع|
|`padding`|تعیین فاصله داخلی|
|`margin`|تعیین فاصله خارجی|
|`border`|تعیین حاشیه|
|`border-radius`|گرد کردن گوشه‌ها|
|`background-color`|تعیین رنگ پس‌زمینه|
|`color`|تعیین رنگ متن|
|`font-size`|تعیین اندازه متن|
|`outline`|تنظیم خط بیرونی هنگام Focus|
|`cursor`|تعیین شکل نشانگر ماوس|
|`accent-color`|تعیین رنگ تأکیدی کنترل‌هایی مانند Checkbox و Radio|

مثال:

```
<input type="text" class="username" placeholder="Enter username">
```

```
.username {
  width: 250px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 16px;
}
.username:focus {
  outline: 2px solid blue;
}
```

## **6. نکات مهم درباره** `<input>`

- تگ `<input>` یک Void Element است و تگ بسته ندارد.
    
- مقدار `type` تعیین‌کننده نوع کنترل ورودی است.
    
- برای ارتباط ورودی با عنوان آن، از `<label>` استفاده کنید.
    
- ویژگی `name` برای ارسال مقدار ورودی همراه فرم اهمیت دارد.
    
- ویژگی `id` برای شناسایی عنصر در HTML و اتصال آن به Label استفاده می‌شود.
    
- ویژگی‌های اعتبارسنجی HTML مانند `required`، `pattern` و `minlength` جایگزین اعتبارسنجی سمت سرور نیستند.
    
- مقدار `disabled` همراه فرم ارسال نمی‌شود، اما مقدار `readonly` می‌تواند ارسال شود.
    
- برای انتخاب چند فایل از `type="file"` همراه `multiple` استفاده کنید.
    
- برای گروه‌بندی Radio Buttonها، مقدار `name` باید یکسان باشد.
    
- ویژگی `placeholder` نباید جایگزین عنوان قابل‌مشاهده و دائمی فیلد شود.

---