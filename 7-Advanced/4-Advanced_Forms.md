# **فصل 4: HTML Advanced Forms — فرم‌های پیشرفته HTML**

## **1. مقدمه**

فرم‌ها (Forms) یکی از مهم‌ترین بخش‌های صفحات وب هستند. کاربران از طریق فرم‌ها اطلاعاتی مانند نام، ایمیل، شماره تلفن، آدرس و اطلاعات دیگر را وارد می‌کنند.

در مباحث قبلی با عناصر اصلی فرم مانند `<form>`، `<input>`، `<label>` و `<button>` آشنا شدیم.

در این فصل با قابلیت‌های پیشرفته‌تر فرم‌ها آشنا می‌شویم که باعث می‌شوند:

- تکمیل فرم‌ها برای کاربران سریع‌تر و آسان‌تر شود.
    
- مرورگر بتواند اطلاعات کاربران را به‌صورت خودکار تکمیل کند.
    
- صفحه‌کلید مناسب در تلفن همراه نمایش داده شود.
    
- نتایج محاسبات در فرم نمایش داده شوند.
    
- گروهی از فیلدها به‌صورت هم‌زمان فعال یا غیرفعال شوند.
    
- اطلاعات فرم با JavaScript دریافت و پردازش شوند.
    

موضوعات اصلی این فصل:

1. `autocomplete`
    
2. `inputmode`
    
3. `enterkeyhint`
    
4. عنصر `<output>`
    
5. غیرفعال کردن گروهی فیلدها با `<fieldset>`
    
6. خواندن اطلاعات فرم با `FormData`
    

## **2. تکمیل خودکار فرم‌ها (Autocomplete)**

### **2.1. مفهوم Autocomplete**

مرورگرها می‌توانند اطلاعاتی مانند نام، ایمیل، شماره تلفن و آدرس کاربران را ذخیره کنند.

ویژگی `autocomplete` به مرورگر کمک می‌کند تا تشخیص دهد هر فیلد برای دریافت چه نوع اطلاعاتی طراحی شده است.

در نتیجه، مرورگر می‌تواند اطلاعات ذخیره‌شده را به کاربر پیشنهاد دهد یا فیلدها را به‌صورت خودکار تکمیل کند.

### **2.2. Syntax**

```
<input type="text" name="name" autocomplete="name">
```

ساختار کلی:

```
<input autocomplete="value">
```

مقدار `value` نوع اطلاعات مورد انتظار را مشخص می‌کند.

### **2.3. مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Autocomplete Example</title>
</head>
<body>

    <form action="/submit" method="post">

        <label for="name">Name:</label>
        <input
            type="text"
            id="name"
            name="name"
            autocomplete="name">

        <br><br>

        <label for="email">Email:</label>
        <input
            type="email"
            id="email"
            name="email"
            autocomplete="email">

        <br><br>

        <label for="phone">Phone:</label>
        <input
            type="tel"
            id="phone"
            name="phone"
            autocomplete="tel">

        <br><br>

        <button type="submit">Submit</button>

    </form>

</body>
</html>
```

در این مثال:

- فیلد Name برای دریافت نام کامل است.
    
- فیلد Email برای دریافت آدرس ایمیل است.
    
- فیلد Phone برای دریافت شماره تلفن است.
    

مرورگر با توجه به مقدار `autocomplete` می‌تواند اطلاعات مناسب را پیشنهاد دهد.

### **2.4. مقادیر پرکاربرد Autocomplete**

|مقدار|کاربرد|
|---|---|
|`name`|نام کامل|
|`given-name`|نام کوچک|
|`family-name`|نام خانوادگی|
|`email`|آدرس ایمیل|
|`tel`|شماره تلفن|
|`street-address`|آدرس خیابان|
|`address-line1`|خط اول آدرس|
|`address-line2`|خط دوم آدرس|
|`postal-code`|کد پستی|
|`country-name`|نام کشور|
|`country`|کد کشور|
|`username`|نام کاربری|
|`current-password`|رمز عبور فعلی|
|`new-password`|رمز عبور جدید|
|`one-time-code`|کد یک‌بارمصرف|

### **2.5. تفاوت current-password و new-password**

این دو مقدار برای فرم‌های احراز هویت کاربرد دارند.

**current-password**

برای دریافت رمز عبوری استفاده می‌شود که کاربر از قبل دارد.

```
<input
    type="password"
    name="password"
    autocomplete="current-password">
```

**new-password**

برای دریافت رمز عبور جدید، مانند فرم ثبت‌نام یا تغییر رمز عبور، استفاده می‌شود.

```
<input
    type="password"
    name="newPassword"
    autocomplete="new-password">
```

### **2.6. استفاده از autocomplete="off"**

گاهی می‌خواهیم مرورگر برای یک فیلد پیشنهاد تکمیل خودکار ارائه نکند.

```
<input
    type="text"
    name="search"
    autocomplete="off">
```

همچنین می‌توان آن را برای کل فرم تنظیم کرد:

```
<form autocomplete="off">
    <input type="text" name="search">
    <button type="submit">Search</button>
</form>
```

نکته: مرورگرها ممکن است در برخی شرایط، مانند مدیریت رمزهای عبور، تنظیم `autocomplete="off"` را نادیده بگیرند.

### **2.7. نکات مهم Autocomplete**

- مقدار `autocomplete` باید با نوع اطلاعات فیلد هماهنگ باشد.
    
- استفاده از `name` و `id` مناسب به شناسایی فیلدها کمک می‌کند.
    
- `autocomplete` جایگزین اعتبارسنجی اطلاعات نیست.
    
- مرورگر ممکن است بر اساس تنظیمات کاربر، تکمیل خودکار را غیرفعال کند.
    
- این ویژگی به‌تنهایی اطلاعات را به سرور ارسال نمی‌کند.
    

## **3. نمایش صفحه‌کلید مناسب در تلفن همراه**

هنگامی که کاربر در تلفن همراه روی یک فیلد کلیک می‌کند، مرورگر صفحه‌کلید مجازی را نمایش می‌دهد.

HTML دو ویژگی مهم برای کنترل تجربه ورود اطلاعات در تلفن همراه دارد:

- `inputmode`
    
- `enterkeyhint`
    

### **3.1. ویژگی inputmode**

ویژگی `inputmode` به مرورگر پیشنهاد می‌دهد چه نوع صفحه‌کلید مجازی را برای یک فیلد نمایش دهد.

این ویژگی نوع داده ورودی را اعتبارسنجی نمی‌کند؛ بلکه فقط نوع صفحه‌کلید را پیشنهاد می‌دهد.

Syntax:

```
<input type="text" inputmode="numeric">
```

### **3.2. مقادیر inputmode**

|مقدار|کاربرد|
|---|---|
|`none`|عدم نمایش صفحه‌کلید مجازی به‌صورت خودکار|
|`text`|صفحه‌کلید متنی|
|`decimal`|صفحه‌کلید مناسب اعداد اعشاری|
|`numeric`|صفحه‌کلید عددی|
|`tel`|صفحه‌کلید شماره تلفن|
|`search`|صفحه‌کلید مناسب جست‌وجو|
|`email`|صفحه‌کلید مناسب ایمیل|
|`url`|صفحه‌کلید مناسب آدرس اینترنتی|

### **3.3. مثال inputmode="numeric"**

فرض کنید می‌خواهیم از کاربر یک کد تأیید دریافت کنیم.

```
<label for="code">Verification Code:</label>

<input
    type="text"
    id="code"
    name="code"
    inputmode="numeric">
```

در تلفن همراه، مرورگر معمولاً صفحه‌کلید عددی را نمایش می‌دهد.

**چرا از type="number" استفاده نکردیم؟**

زیرا کد تأیید ممکن است عدد واقعی نباشد و شامل صفرهای ابتدایی باشد.

برای مثال:

```
004582
```

کد تأیید یک شناسه متنی است، نه مقداری که قرار باشد محاسبات ریاضی روی آن انجام شود.

### **3.4. مثال inputmode="decimal"**

برای دریافت عدد اعشاری:

```
<label for="price">Price:</label>

<input
    type="text"
    id="price"
    name="price"
    inputmode="decimal">
```

مرورگر می‌تواند صفحه‌کلیدی شامل اعداد و جداکننده اعشاری نمایش دهد.

### **3.5. مثال inputmode="tel"**

```
<label for="phone">Phone Number:</label>

<input
    type="text"
    id="phone"
    name="phone"
    inputmode="tel">
```

این ویژگی صفحه‌کلیدی مناسب شماره تلفن را پیشنهاد می‌دهد.

البته استفاده از `type="tel"` نیز گزینه مناسبی است:

```
<input type="tel" name="phone">
```

### **3.6. مثال inputmode="email"**

```
<label for="email">Email:</label>

<input
    type="text"
    id="email"
    name="email"
    inputmode="email">
```

در این حالت صفحه‌کلید مناسب ورود ایمیل پیشنهاد می‌شود.

برای اعتبارسنجی اولیه قالب ایمیل بهتر است از `type="email"` استفاده کنیم:

```
<input type="email" name="email">
```

### **3.7. تفاوت inputmode و type**

|ویژگی|inputmode|type|
|---|---|---|
|تعیین نوع صفحه‌کلید|بله|معمولاً بله|
|اعتبارسنجی نوع داده|خیر|در برخی انواع بله|
|تغییر رفتار فیلد|عمدتاً نحوه ورود اطلاعات|بله|
|حفظ کدهای دارای صفر ابتدایی|با `type="text"` ممکن است|در `type="number"` مناسب نیست|
|مثال|`inputmode="numeric"`|`type="number"`|

**نکته کلیدی:** اگر فقط می‌خواهید صفحه‌کلید مناسب نمایش داده شود، از `inputmode` استفاده کنید. اگر نوع داده و رفتار فیلد نیز اهمیت دارد، `type` مناسب را انتخاب کنید.

## **4. راهنمای دکمه Enter با enterkeyhint**

### **4.1. مفهوم enterkeyhint**

ویژگی `enterkeyhint` به مرورگر می‌گوید چه عنوان یا نمادی برای کلید Enter صفحه‌کلید مجازی نمایش دهد.

برای مثال، در یک فیلد جست‌وجو می‌توانیم به مرورگر پیشنهاد دهیم که کلید Enter با عنوان Search نمایش داده شود.

Syntax:

```
<input type="text" enterkeyhint="search">
```

### **4.2. مقادیر enterkeyhint**

|مقدار|کاربرد|
|---|---|
|`enter`|نمایش عنوان عمومی Enter|
|`done`|نشان دادن پایان ورود اطلاعات|
|`go`|نشان دادن رفتن به مقصد|
|`next`|رفتن به فیلد بعدی|
|`previous`|رفتن به فیلد قبلی|
|`search`|اجرای جست‌وجو|
|`send`|ارسال اطلاعات|

### **4.3. مثال enterkeyhint="search"**

```
<label for="search">Search:</label>

<input
    type="text"
    id="search"
    name="search"
    enterkeyhint="search">
```

در تلفن همراه، کلید Enter ممکن است با عنوان Search نمایش داده شود.

### **4.4. مثال enterkeyhint="send"**

```
<label for="message">Message:</label>

<input
    type="text"
    id="message"
    name="message"
    enterkeyhint="send">
```

این ویژگی برای فیلدهای ارسال پیام مناسب است.

### **4.5. مثال enterkeyhint="next"**

```
<form>

    <label for="firstName">First Name:</label>
    <input
        type="text"
        id="firstName"
        name="firstName"
        enterkeyhint="next">

    <br><br>

    <label for="lastName">Last Name:</label>
    <input
        type="text"
        id="lastName"
        name="lastName"
        enterkeyhint="next">

    <br><br>

    <label for="email">Email:</label>
    <input
        type="email"
        id="email"
        name="email"
        enterkeyhint="done">

</form>
```

### **4.6. ترکیب inputmode و enterkeyhint**

این دو ویژگی را می‌توان هم‌زمان استفاده کرد.

```
<label for="code">Verification Code:</label>

<input
    type="text"
    id="code"
    name="code"
    inputmode="numeric"
    enterkeyhint="done">
```

در این مثال:

- `inputmode="numeric"` صفحه‌کلید عددی را پیشنهاد می‌دهد.
    
- `enterkeyhint="done"` عنوان کلید Enter را به Done تغییر می‌دهد.
    

### **4.7. نکته مهم**

ویژگی `enterkeyhint` فقط ظاهر یا عنوان کلید Enter را پیشنهاد می‌دهد و به‌تنهایی عملیاتی مانند ارسال فرم یا رفتن به فیلد بعدی را اجرا نمی‌کند.

برای اجرای عملیات باید از JavaScript یا رفتار پیش‌فرض فرم استفاده کنیم.

## **5. نمایش نتیجه محاسبات با عنصر output**

### **5.1. مفهوم عنصر output**

عنصر `<output>` برای نمایش نتیجه یک محاسبه یا عملیات در صفحه استفاده می‌شود.

برای مثال:

- جمع دو عدد
    
- محاسبه قیمت نهایی
    
- محاسبه مالیات
    
- نمایش مجموع مقادیر
    
- نمایش نتیجه انتخاب‌های کاربر
    

Syntax:

```
<output name="result">0</output>
```

این عنصر یک عنصر معنایی (Semantic Element) است که مشخص می‌کند محتوای آن نتیجه یک محاسبه یا عملیات است.

### **5.2. ویژگی‌های output**

|ویژگی|کاربرد|
|---|---|
|`name`|نام عنصر در ارتباط با فرم|
|`for`|مشخص کردن شناسه فیلدهای مرتبط|
|`id`|شناسه عنصر|
|`form`|اتصال عنصر به فرم مشخص|

### **5.3. مثال جمع دو عدد**

```
<form oninput="result.value = Number(a.value) + Number(b.value)">

    <input type="number" id="a" name="a" value="5">

    +

    <input type="number" id="b" name="b" value="3">

    =

    <output name="result" for="a b">8</output>

</form>
```

نتیجه اولیه:

```
5 + 3 = 8
```

اگر مقدار فیلد اول را از `5` به `10` تغییر دهیم، نتیجه به‌صورت خودکار تغییر می‌کند:

```
10 + 3 = 13
```

### **5.4. بررسی کد**

```
<form oninput="result.value = Number(a.value) + Number(b.value)">
```

ویژگی `oninput` زمانی اجرا می‌شود که مقدار یکی از فیلدهای فرم تغییر کند.

```
Number(a.value)
```

مقدار ورودی را به عدد تبدیل می‌کند.

```
Number(a.value) + Number(b.value)
```

دو مقدار عددی را با هم جمع می‌کند.

```
<output name="result" for="a b">8</output>
```

نتیجه محاسبه در عنصر `<output>` نمایش داده می‌شود.

ویژگی `for` مشخص می‌کند نتیجه به کدام فیلدها وابسته است.

### **5.5. چرا از Number() استفاده می‌کنیم؟**

مقادیر فیلدهای ورودی معمولاً به‌صورت رشته (String) در JavaScript دریافت می‌شوند.

اگر دو رشته را مستقیماً با `+` ترکیب کنیم، ممکن است به‌جای جمع عددی، آن‌ها به هم متصل شوند.

مثال:

```
let a = "5";
let b = "3";

console.log(a + b);
```

خروجی:

```
53
```

اما با تبدیل مقادیر به عدد:

```
let a = "5";
let b = "3";

console.log(Number(a) + Number(b));
```

خروجی:

```
8
```

### **5.6. مثال محاسبه قیمت نهایی**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Price Calculator</title>
</head>
<body>

    <h2>Price Calculator</h2>

    <form oninput="total.value = Number(price.value) * Number(quantity.value)">

        <label for="price">Unit Price:</label>

        <input
            type="number"
            id="price"
            name="price"
            value="100">

        <br><br>

        <label for="quantity">Quantity:</label>

        <input
            type="number"
            id="quantity"
            name="quantity"
            value="2">

        <br><br>

        <label>Total Price:</label>

        <output name="total" for="price quantity">200</output>

    </form>

</body>
</html>
```

در این مثال، قیمت نهایی از ضرب قیمت واحد در تعداد محصولات به دست می‌آید.

### **5.7. تفاوت output و input**

|ویژگی|input|output|
|---|---|---|
|دریافت اطلاعات از کاربر|بله|خیر|
|نمایش نتیجه محاسبه|به‌صورت محدود|کاربرد اصلی|
|قابلیت ویرایش توسط کاربر|بله|خیر، به‌صورت مستقیم|
|کاربرد اصلی|ورود اطلاعات|نمایش نتیجه|

**نکته:** مقدار `<output>` معمولاً برای نمایش نتیجه در صفحه است و نباید آن را به‌عنوان جایگزین یک فیلد ورودی در نظر گرفت.

## **6. غیرفعال کردن گروهی فیلدها با fieldset**

### **6.1. مفهوم fieldset**

عنصر `<fieldset>` برای گروه‌بندی فیلدهای مرتبط در یک فرم استفاده می‌شود.

مثلاً در فرم خرید می‌توان فیلدهای مربوط به اطلاعات ارسال کالا را در یک گروه قرار داد.

مثال:

```
<form>

    <fieldset>

        <legend>Personal Information</legend>

        <label for="name">Name:</label>
        <input type="text" id="name" name="name">

        <br><br>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email">

    </fieldset>

</form>
```

عنصر `<legend>` عنوان گروه فیلدها را مشخص می‌کند.

### **6.2. ویژگی disabled در fieldset**

اگر Attribute مربوط به `disabled` را به `<fieldset>` اضافه کنیم، تمام کنترل‌های فرم داخل آن غیرفعال می‌شوند.

مثال:

```
<form>

    <fieldset disabled>

        <legend>Account Information</legend>

        <label for="username">Username:</label>
        <input type="text" id="username" name="username">

        <br><br>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email">

        <br><br>

        <button type="submit">Submit</button>

    </fieldset>

</form>
```

در این مثال:

- فیلد نام کاربری غیرفعال است.
    
- فیلد ایمیل غیرفعال است.
    
- دکمه ارسال نیز غیرفعال است.
    

### **6.3. فعال و غیرفعال کردن fieldset با JavaScript**

می‌توانیم با استفاده از JavaScript وضعیت `disabled` را تغییر دهیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Fieldset Example</title>
</head>
<body>

    <input
        type="checkbox"
        id="gift"
        onchange="document.getElementById('giftFields').disabled = !this.checked">

    <label for="gift">This is a gift</label>

    <br><br>

    <fieldset id="giftFields" disabled>

        <legend>Gift Information</legend>

        <label for="recipient">Recipient:</label>

        <input
            type="text"
            id="recipient"
            name="recipient">

        <br><br>

        <label for="message">Message:</label>

        <input
            type="text"
            id="message"
            name="message">

    </fieldset>

</body>
</html>
```

### **6.4. بررسی عملکرد کد**

ابتدا Checkbox تعریف شده است:

```
<input type="checkbox" id="gift">
```

سپس با تغییر وضعیت آن، JavaScript اجرا می‌شود:

```
document.getElementById('giftFields').disabled = !this.checked;
```

در این عبارت:

```
this.checked
```

وضعیت Checkbox را مشخص می‌کند.

اگر Checkbox انتخاب شده باشد:

```
this.checked === true
```

در نتیجه:

```
!this.checked === false
```

پس Fieldset فعال می‌شود.

اگر Checkbox انتخاب نشده باشد:

```
this.checked === false
```

در نتیجه:

```
!this.checked === true
```

پس Fieldset غیرفعال می‌شود.

### **6.5. نکته بسیار مهم درباره فیلدهای Disabled**

فیلدهای غیرفعال با `disabled` هنگام ارسال فرم به سرور ارسال نمی‌شوند.

مثال:

```
<input type="text" name="username" value="Ali" disabled>
```

مقدار این فیلد در داده‌های ارسالی فرم وجود نخواهد داشت.

### **6.6. تفاوت disabled و readonly**

|ویژگی|disabled|readonly|
|---|---|---|
|امکان ویرایش توسط کاربر|خیر|خیر|
|ارسال مقدار همراه فرم|خیر|بله|
|امکان دریافت Focus در حالت معمول|خیر|بله|
|امکان انتخاب و کپی متن|معمولاً محدودتر|بله|
|کاربرد|غیرفعال کردن کنترل|نمایش مقدار غیرقابل ویرایش|

مثال disabled:

```
<input type="text" name="username" value="Ali" disabled>
```

مثال readonly:

```
<input type="text" name="username" value="Ali" readonly>
```

**نکته:** ویژگی `readonly` برای تمام انواع ورودی کاربرد ندارد؛ برای مثال روی Checkbox یا Button قابل استفاده نیست.

## **7. خواندن اطلاعات فرم با FormData**

### **7.1. مفهوم FormData**

در JavaScript می‌توانیم با استفاده از `FormData` اطلاعات یک فرم را جمع‌آوری کنیم.

به‌جای اینکه مقدار تک‌تک فیلدها را جداگانه دریافت کنیم، می‌توانیم یک شیء FormData از فرم بسازیم.

Syntax:

```
const data = new FormData(formElement);
```

در این ساختار:

- `FormData` سازنده مربوط به جمع‌آوری اطلاعات فرم است.
    
- `formElement` عنصر فرم موردنظر است.
    
- `data` شیئی است که داده‌های فرم را نگهداری می‌کند.
    

### **7.2. مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>FormData Example</title>
</head>
<body>

    <form id="myForm">

        <label for="fname">First Name:</label>

        <input
            type="text"
            id="fname"
            name="fname"
            value="Maria">

        <br><br>

        <label for="city">City:</label>

        <input
            type="text"
            id="city"
            name="city"
            value="Oslo">

        <br><br>

        <button type="submit">Submit</button>

    </form>

    <p id="result"></p>

    <script>

        function showData(event) {

            event.preventDefault();

            const data = new FormData(
                document.getElementById("myForm")
            );

            document.getElementById("result").textContent =
                "Hello " + data.get("fname") +
                " from " + data.get("city") + "!";

        }

        document.getElementById("myForm").addEventListener(
            "submit",
            showData
        );

    </script>

</body>
</html>
```

خروجی:

```
Hello Maria from Oslo!
```

### **7.3. بررسی کد FormData**

ابتدا تابعی برای مدیریت ارسال فرم تعریف می‌کنیم:

```
function showData(event) {
```

سپس:

```
event.preventDefault();
```

از ارسال عادی فرم جلوگیری می‌کند تا صفحه Reload نشود.

بعد از آن:

```
const data = new FormData(
    document.getElementById("myForm")
);
```

یک شیء FormData از اطلاعات فرم ایجاد می‌کند.

برای خواندن مقدار یک فیلد:

```
data.get("fname");
```

مقدار فیلدی را برمی‌گرداند که Attribute مربوط به `name` آن برابر `fname` است.

### **7.4. تفاوت name و id در FormData**

یکی از نکات مهم این است که متد `get()` از مقدار `name` استفاده می‌کند، نه `id`.

مثال:

```
<input
    type="text"
    id="username"
    name="user"
    value="Ali">
```

در JavaScript:

```
const data = new FormData(document.querySelector("form"));

console.log(data.get("user"));
```

خروجی:

```
Ali
```

اما:

```
console.log(data.get("username"));
```

مقدار `null` را برمی‌گرداند؛ زیرا `username` مقدار `id` است، نه `name`.

### **7.5. متدهای مهم FormData**

|متد|کاربرد|
|---|---|
|`get(name)`|دریافت اولین مقدار با نام مشخص|
|`getAll(name)`|دریافت تمام مقادیر با نام مشخص|
|`append(name, value)`|اضافه کردن یک مقدار جدید|
|`set(name, value)`|تنظیم مقدار و جایگزینی مقادیر قبلی همان نام|
|`delete(name)`|حذف مقادیر مربوط به یک نام|
|`has(name)`|بررسی وجود یک نام|
|`entries()`|دریافت زوج‌های نام و مقدار|
|`keys()`|دریافت نام فیلدها|
|`values()`|دریافت مقادیر فیلدها|

### **7.6. استفاده از get()**

```
<form id="myForm">

    <input type="text" name="username" value="Ali">

</form>

<script>
const form = document.getElementById("myForm");

const data = new FormData(form);

console.log(data.get("username"));
</script>
```

خروجی:

```
Ali
```

### **7.7. استفاده از getAll()**

زمانی که چند فیلد با نام یکسان داشته باشیم، `getAll()` تمام مقادیر آن‌ها را برمی‌گرداند.

```
<form id="myForm">

    <input type="checkbox" name="skills" value="HTML" checked>

    <input type="checkbox" name="skills" value="CSS" checked>

    <input type="checkbox" name="skills" value="JavaScript">

</form>

<script>
const form = document.getElementById("myForm");

const data = new FormData(form);

console.log(data.getAll("skills"));
</script>
```

خروجی:

```
["HTML", "CSS"]
```

### **7.8. استفاده از append()**

با `append()` می‌توانیم یک مقدار جدید به FormData اضافه کنیم.

```
const data = new FormData();

data.append("username", "Ali");

data.append("city", "Berlin");

console.log(data.get("username"));
console.log(data.get("city"));
```

خروجی:

```
Ali
Berlin
```

اگر نامی از قبل وجود داشته باشد، `append()` مقدار جدیدی به مجموعه مقادیر آن نام اضافه می‌کند.

### **7.9. استفاده از set()**

متد `set()` مقدار مربوط به یک نام را تنظیم می‌کند و مقادیر قبلی همان نام را جایگزین می‌کند.

```
const data = new FormData();

data.append("username", "Ali");

data.set("username", "Sara");

console.log(data.get("username"));
```

خروجی:

```
Sara
```

### **7.10. استفاده از entries()**

```
const data = new FormData();

data.append("name", "Ali");

data.append("city", "Berlin");

for (const [key, value] of data.entries()) {

    console.log(key, value);

}
```

خروجی:

```
name Ali
city Berlin
```

### **7.11. نکات مهم FormData**

- فیلدهای فرم باید دارای `name` باشند تا در FormData قرار بگیرند.
    
- فیلدهای `disabled` در داده‌های جمع‌آوری‌شده قرار نمی‌گیرند.
    
- Checkboxهای انتخاب‌نشده معمولاً در FormData وجود ندارند.
    
- Radio Button انتخاب‌نشده در داده‌ها قرار نمی‌گیرد.
    
- برای دریافت تمام مقادیر یک نام تکراری باید از `getAll()` استفاده کنیم.
    
- `FormData` می‌تواند برای ارسال فایل نیز استفاده شود.
    
- ساختن FormData از فرم به‌معنی ارسال خودکار اطلاعات به سرور نیست.
    

## **8. ارسال FormData به سرور با Fetch**

یکی از کاربردهای مهم FormData، ارسال اطلاعات فرم به سرور با استفاده از `fetch()` است.

مثال:

```
<form id="myForm">

    <label for="username">Username:</label>

    <input
        type="text"
        id="username"
        name="username">

    <button type="submit">Send</button>

</form>

<script>
document.getElementById("myForm").addEventListener("submit", async function(event) {

    event.preventDefault();

    const data = new FormData(this);

    try {

        const response = await fetch("/submit", {
            method: "POST",
            body: data
        });

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const result = await response.text();

        console.log(result);

    } catch (error) {

        console.error(error);

    }

});
</script>
```

در این مثال:

```
const data = new FormData(this);
```

اطلاعات فرم جمع‌آوری می‌شود.

```
fetch("/submit", {
    method: "POST",
    body: data
});
```

اطلاعات به سرور ارسال می‌شود.

**نکته مهم:** هنگام ارسال FormData با `fetch()`، معمولاً نباید Header مربوط به `Content-Type` را دستی تنظیم کنیم. مرورگر باید آن را همراه با `boundary` مناسب ایجاد کند.

## **9. مقایسه ویژگی‌ها و ابزارهای فصل**

|ویژگی یا ابزار|کاربرد اصلی|
|---|---|
|`autocomplete`|پیشنهاد تکمیل خودکار اطلاعات|
|`inputmode`|پیشنهاد صفحه‌کلید مناسب|
|`enterkeyhint`|تغییر عنوان یا نماد کلید Enter|
|`<output>`|نمایش نتیجه محاسبات|
|`<fieldset>`|گروه‌بندی فیلدها|
|`fieldset disabled`|غیرفعال کردن گروهی فیلدها|
|`FormData`|جمع‌آوری اطلاعات فرم|
|`get()`|خواندن مقدار یک فیلد|
|`getAll()`|خواندن تمام مقادیر یک نام|
|`append()`|اضافه کردن مقدار جدید|
|`set()`|تنظیم یا جایگزینی مقدار|
|`fetch()`|ارسال درخواست شبکه|

## **10. اشتباهات رایج**

### **اشتباه 1: استفاده از autocomplete با مقدار نامناسب**

روش نامناسب:

```
<input type="email" autocomplete="tel">
```

روش صحیح:

```
<input type="email" autocomplete="email">
```

مقدار Autocomplete باید با نوع اطلاعات مورد انتظار هماهنگ باشد.

### **اشتباه 2: تصور اینکه inputmode اعتبارسنجی انجام می‌دهد**

```
<input type="text" inputmode="numeric">
```

این ویژگی فقط صفحه‌کلید مناسب را پیشنهاد می‌دهد و مانع وارد کردن حروف نمی‌شود.

### **اشتباه 3: تصور اینکه enterkeyhint عملیات را اجرا می‌کند**

```
<input type="text" enterkeyhint="send">
```

این ویژگی فقط عنوان کلید Enter را پیشنهاد می‌دهد و به‌تنهایی پیام را ارسال نمی‌کند.

### **اشتباه 4: فراموش کردن تبدیل رشته به عدد**

روش نامناسب:

```
result.value = a.value + b.value;
```

روش صحیح:

```
result.value = Number(a.value) + Number(b.value);
```

### **اشتباه 5: فراموش کردن name در فیلدهای فرم**

روش نامناسب:

```
<input type="text" id="username">
```

روش صحیح:

```
<input type="text" id="username" name="username">
```

بدون `name`، فیلد معمولاً در داده‌های FormData قرار نمی‌گیرد.

### **اشتباه 6: استفاده از id به‌جای name در get()**

روش نامناسب:

```
data.get("username");
```

در حالی که:

```
<input id="username" name="user">
```

روش صحیح:

```
data.get("user");
```

### **اشتباه 7: تصور اینکه فیلد Disabled ارسال می‌شود**

```
<input type="text" name="username" disabled>
```

این فیلد هنگام ارسال فرم در داده‌های ارسالی وجود نخواهد داشت.

### **اشتباه 8: تنظیم دستی Content-Type هنگام ارسال FormData**

روش نامناسب:

```
fetch("/submit", {
    method: "POST",
    headers: {
        "Content-Type": "multipart/form-data"
    },
    body: data
});
```

روش صحیح:

```
fetch("/submit", {
    method: "POST",
    body: data
});
```

## **11. واژه‌نامه تخصصی**

|اصطلاح|معادل و توضیح|
|---|---|
|Advanced Forms|فرم‌های پیشرفته|
|Autocomplete|تکمیل خودکار|
|Input Mode|حالت ورود اطلاعات|
|Enter Key Hint|راهنمای کلید Enter|
|Virtual Keyboard|صفحه‌کلید مجازی|
|Output|خروجی یا نتیجه محاسبه|
|Fieldset|گروه فیلدهای فرم|
|Legend|عنوان گروه فیلدها|
|Disabled|غیرفعال|
|Readonly|فقط خواندنی|
|FormData|شیء جمع‌آوری اطلاعات فرم|
|Form Element|عنصر فرم|
|Form Submission|ارسال فرم|
|Prevent Default|جلوگیری از رفتار پیش‌فرض|
|Append|اضافه کردن|
|Set|تنظیم مقدار|
|Get|دریافت مقدار|
|Get All|دریافت تمام مقادیر|
|Entries|مجموعه زوج‌های کلید و مقدار|
|Client-Side|سمت کاربر|
|Server-Side|سمت سرور|
|Fetch API|رابط ارسال درخواست شبکه|
|Boundary|جداکننده بخش‌های داده در درخواست چندبخشی|

## **12. تمرین‌ها**

### **تمرین 1: ساخت فرم با Autocomplete**

فرمی ایجاد کنید که نام، ایمیل و شماره تلفن کاربر را دریافت کند و برای هر فیلد مقدار Autocomplete مناسب داشته باشد.

**پاسخ:**

```
<form>

    <label for="name">Name:</label>

    <input
        type="text"
        id="name"
        name="name"
        autocomplete="name">

    <br><br>

    <label for="email">Email:</label>

    <input
        type="email"
        id="email"
        name="email"
        autocomplete="email">

    <br><br>

    <label for="phone">Phone:</label>

    <input
        type="tel"
        id="phone"
        name="phone"
        autocomplete="tel">

</form>
```

### **تمرین 2: ساخت فیلد کد تأیید**

فیلدی بسازید که در تلفن همراه صفحه‌کلید عددی نمایش دهد و کلید Enter آن عنوان Done داشته باشد.

**پاسخ:**

```
<label for="code">Verification Code:</label>

<input
    type="text"
    id="code"
    name="code"
    inputmode="numeric"
    enterkeyhint="done">
```

### **تمرین 3: ساخت ماشین‌حساب ساده با output**

دو عدد دریافت کنید و مجموع آن‌ها را در عنصر `<output>` نمایش دهید.

**پاسخ:**

```
<form oninput="result.value = Number(a.value) + Number(b.value)">

    <input type="number" id="a" name="a" value="10">

    +

    <input type="number" id="b" name="b" value="20">

    =

    <output name="result" for="a b">30</output>

</form>
```

### **تمرین 4: فعال و غیرفعال کردن گروه فیلدها**

با انتخاب Checkbox، گروهی از فیلدها فعال شوند و با برداشتن انتخاب، غیرفعال شوند.

**پاسخ:**

```
<input
    type="checkbox"
    id="enable"
    onchange="document.getElementById('fields').disabled = !this.checked">

<label for="enable">Enable Fields</label>

<fieldset id="fields" disabled>

    <legend>User Information</legend>

    <input type="text" name="name">

    <input type="email" name="email">

</fieldset>
```

### **تمرین 5: دریافت اطلاعات با FormData**

فرمی ایجاد کنید که نام و شهر کاربر را دریافت کند و پس از کلیک روی Submit، اطلاعات را بدون Reload صفحه نمایش دهد.

**پاسخ:**

```
<form id="myForm">

    <input
        type="text"
        name="name"
        placeholder="Name">

    <input
        type="text"
        name="city"
        placeholder="City">

    <button type="submit">Submit</button>

</form>

<p id="result"></p>

<script>
document.getElementById("myForm").addEventListener("submit", function(event) {

    event.preventDefault();

    const data = new FormData(this);

    const name = data.get("name");

    const city = data.get("city");

    document.getElementById("result").textContent =
        "Hello " + name + " from " + city;

});
</script>
```

### **تمرین 6: تفاوت get و getAll**

یک فرم دارای 3 Checkbox با نام یکسان بسازید. با FormData تمام گزینه‌های انتخاب‌شده را دریافت کنید.

**پاسخ:**

```
<form id="myForm">

    <label>
        <input type="checkbox" name="skills" value="HTML" checked>
        HTML
    </label>

    <label>
        <input type="checkbox" name="skills" value="CSS" checked>
        CSS
    </label>

    <label>
        <input type="checkbox" name="skills" value="JavaScript">
        JavaScript
    </label>

</form>

<script>
const form = document.getElementById("myForm");

const data = new FormData(form);

console.log(data.getAll("skills"));
</script>
```

خروجی:

```
["HTML", "CSS"]
```

## **13. Mini Project — ساخت فرم سفارش محصول**

### **هدف پروژه**

یک فرم سفارش محصول طراحی می‌کنیم که از قابلیت‌های پیشرفته فرم استفاده کند.

ویژگی‌های پروژه:

- تکمیل خودکار اطلاعات مشتری
    
- صفحه‌کلید مناسب برای تعداد محصولات
    
- محاسبه خودکار قیمت
    
- فعال کردن اطلاعات هدیه با Checkbox
    
- جمع‌آوری اطلاعات فرم با FormData
    
- نمایش خلاصه سفارش بدون Reload صفحه
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Product Order Form</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 30px auto;
            padding: 20px;
        }

        input {
            display: block;
            width: 100%;
            padding: 10px;
            margin: 8px 0 15px;
            box-sizing: border-box;
        }

        fieldset {
            margin: 15px 0;
            padding: 15px;
        }

        button {
            padding: 10px 20px;
            cursor: pointer;
        }

        #summary {
            margin-top: 20px;
            padding: 15px;
            border: 1px solid #999;
        }
    </style>
</head>
<body>

    <h1>Product Order</h1>

    <form id="orderForm">

        <label for="name">Customer Name:</label>

        <input
            type="text"
            id="name"
            name="name"
            autocomplete="name"
            required>

        <label for="email">Email:</label>

        <input
            type="email"
            id="email"
            name="email"
            autocomplete="email"
            required>

        <label for="quantity">Quantity:</label>

        <input
            type="text"
            id="quantity"
            name="quantity"
            inputmode="numeric"
            enterkeyhint="next"
            value="1"
            required>

        <p>
            Unit Price: 100
        </p>

        <p>
            Total Price:
            <output id="total" for="quantity">100</output>
        </p>

        <label>
            <input
                type="checkbox"
                id="isGift"
                name="isGift"
                value="yes">

            This is a gift
        </label>

        <fieldset id="giftFields" disabled>

            <legend>Gift Information</legend>

            <label for="recipient">Recipient:</label>

            <input
                type="text"
                id="recipient"
                name="recipient">

            <label for="message">Gift Message:</label>

            <input
                type="text"
                id="message"
                name="message">

        </fieldset>

        <button type="submit">Place Order</button>

    </form>

    <div id="summary"></div>

    <script>

        const form = document.getElementById("orderForm");

        const quantity = document.getElementById("quantity");

        const total = document.getElementById("total");

        const isGift = document.getElementById("isGift");

        const giftFields = document.getElementById("giftFields");

        const summary = document.getElementById("summary");

        const unitPrice = 100;

        function updateTotal() {

            const count = Math.max(
                0,
                Number(quantity.value) || 0
            );

            total.value = count * unitPrice;

        }

        quantity.addEventListener("input", updateTotal);

        isGift.addEventListener("change", function() {

            giftFields.disabled = !this.checked;

        });

        form.addEventListener("submit", function(event) {

            event.preventDefault();

            const data = new FormData(form);

            const name = data.get("name");

            const email = data.get("email");

            const count = Number(data.get("quantity"));

            const price = count * unitPrice;

            const gift = data.get("isGift") === "yes";

            const recipient = gift ? data.get("recipient") : "";

            const message = gift ? data.get("message") : "";

            summary.textContent =
                "Customer: " + name +
                " | Email: " + email +
                " | Quantity: " + count +
                " | Total: " + price +
                (gift ? " | Recipient: " + recipient +
                " | Message: " + message : "");

        });

    </script>

</body>
</html>
```

### **تحلیل پروژه**

|قابلیت|محل استفاده|کاربرد|
|---|---|---|
|`autocomplete`|فیلدهای مشتری|پیشنهاد اطلاعات ذخیره‌شده|
|`inputmode`|تعداد محصولات|نمایش صفحه‌کلید عددی|
|`enterkeyhint`|تعداد محصولات|پیشنهاد کلید Next|
|`<output>`|قیمت نهایی|نمایش نتیجه محاسبه|
|`<fieldset>`|اطلاعات هدیه|گروه‌بندی فیلدها|
|`disabled`|اطلاعات هدیه|غیرفعال کردن گروه|
|`FormData`|ارسال سفارش|جمع‌آوری اطلاعات|
|`textContent`|خلاصه سفارش|نمایش امن اطلاعات|

**نکته تکمیلی:** این پروژه فقط اطلاعات سفارش را در مرورگر پردازش می‌کند. برای ثبت واقعی سفارش باید اطلاعات به Backend ارسال شوند و اعتبارسنجی نهایی در سمت سرور انجام شود.

## **14. سؤالات ارزیابی**

**سؤال 1:** ویژگی `autocomplete` چه کاربردی دارد؟

الف) تغییر رنگ فرم

ب) پیشنهاد تکمیل خودکار اطلاعات

ج) محاسبه اعداد

د) غیرفعال کردن فیلدها

**سؤال 2:** کدام مقدار برای دریافت رمز عبور جدید مناسب است؟

الف) `current-password`

ب) `new-password`

ج) `password-new`

د) `secure-password`

**سؤال 3:** ویژگی `inputmode` چه کاری انجام می‌دهد؟

الف) اعتبارسنجی کامل داده‌ها

ب) پیشنهاد نوع صفحه‌کلید مجازی

ج) ارسال فرم

د) ذخیره اطلاعات

**سؤال 4:** کدام مقدار inputmode برای کد عددی مناسب است؟

الف) `email`

ب) `url`

ج) `numeric`

د) `search`

**سؤال 5:** ویژگی `enterkeyhint` چه چیزی را مشخص می‌کند؟

الف) عنوان یا نماد کلید Enter

ب) نوع داده ورودی

ج) مقصد فرم

د) نام فیلد

**سؤال 6:** کدام مقدار enterkeyhint برای جست‌وجو مناسب است؟

الف) `done`

ب) `search`

ج) `previous`

د) `send`

**سؤال 7:** عنصر `<output>` برای چه کاری استفاده می‌شود؟

الف) دریافت رمز عبور

ب) نمایش نتیجه محاسبه

ج) ایجاد لینک

د) بارگذاری تصویر

**سؤال 8:** ویژگی `for` در عنصر output چه کاربردی دارد؟

الف) تعیین رنگ خروجی

ب) مشخص کردن فیلدهای مرتبط با نتیجه

ج) ارسال اطلاعات

د) غیرفعال کردن فرم

**سؤال 9:** کدام عنصر برای گروه‌بندی فیلدهای فرم استفاده می‌شود؟

الف) `<section>`

ب) `<fieldset>`

ج) `<output>`

د) `<article>`

**سؤال 10:** اگر به fieldset ویژگی disabled بدهیم چه اتفاقی می‌افتد؟

الف) تمام فیلدهای داخل آن غیرفعال می‌شوند.

ب) فرم حذف می‌شود.

ج) اطلاعات به سرور ارسال می‌شوند.

د) فیلدها مخفی می‌شوند.

**سؤال 11:** آیا فیلدهای Disabled هنگام ارسال فرم ارسال می‌شوند؟

الف) بله

ب) خیر

ج) فقط در Chrome

د) فقط در POST

**سؤال 12:** کدام سازنده برای جمع‌آوری اطلاعات فرم استفاده می‌شود؟

الف) `new Output()`

ب) `new FormData()`

ج) `new Fieldset()`

د) `new Input()`

**سؤال 13:** متد `get()` در FormData چه کاری انجام می‌دهد؟

الف) حذف مقدار

ب) دریافت مقدار یک نام

ج) ارسال فرم

د) تغییر صفحه‌کلید

**سؤال 14:** برای دریافت تمام مقادیر مربوط به یک نام تکراری از کدام متد استفاده می‌کنیم؟

الف) `get()`

ب) `set()`

ج) `getAll()`

د) `delete()`

**سؤال 15:** کدام Attribute برای شناسایی مقدار فیلد در FormData اهمیت دارد؟

الف) `id`

ب) `class`

ج) `name`

د) `style`

### **پاسخ سؤالات**

|سؤال|پاسخ|
|---|---|
|1|ب|
|2|ب|
|3|ب|
|4|ج|
|5|الف|
|6|ب|
|7|ب|
|8|ب|
|9|ب|
|10|الف|
|11|ب|
|12|ب|
|13|ب|
|14|ج|
|15|ج|

## **15. جمع‌بندی فصل**

در این فصل با قابلیت‌های پیشرفته فرم‌های HTML آشنا شدیم.

مهم‌ترین نکات:

- ویژگی `autocomplete` به مرورگر کمک می‌کند اطلاعات فرم را به‌صورت خودکار تکمیل کند.
    
- مقادیری مانند `name`، `email`، `tel` و `current-password` برای مشخص کردن نوع اطلاعات استفاده می‌شوند.
    
- ویژگی `inputmode` نوع صفحه‌کلید مجازی را پیشنهاد می‌دهد.
    
- ویژگی `enterkeyhint` عنوان کلید Enter را مشخص می‌کند.
    
- عنصر `<output>` برای نمایش نتیجه محاسبات استفاده می‌شود.
    
- ویژگی `for` در output ارتباط آن با فیلدهای ورودی را مشخص می‌کند.
    
- عنصر `<fieldset>` فیلدهای مرتبط را گروه‌بندی می‌کند.
    
- ویژگی `disabled` در fieldset تمام کنترل‌های داخل آن را غیرفعال می‌کند.
    
- فیلدهای Disabled در داده‌های ارسالی فرم قرار نمی‌گیرند.
    
- شیء `FormData` اطلاعات فرم را جمع‌آوری می‌کند.
    
- متد `get()` یک مقدار را دریافت می‌کند.
    
- متد `getAll()` تمام مقادیر مربوط به یک نام را دریافت می‌کند.
    
- متدهای `append()` و `set()` برای اضافه کردن و تنظیم داده‌ها استفاده می‌شوند.
    
- با `fetch()` می‌توان اطلاعات FormData را به سرور ارسال کرد.
    

### **چک‌لیست یادگیری**

- درک مفهوم Autocomplete
- شناخت مقادیر مهم Autocomplete
- درک تفاوت inputmode و type
- شناخت مقادیر enterkeyhint
- استفاده از عنصر output
- محاسبه خودکار نتایج با oninput
- گروه‌بندی فیلدها با fieldset
- فعال و غیرفعال کردن گروه فیلدها
- شناخت تفاوت disabled و readonly
- ساخت شیء FormData
- استفاده از get و getAll
- استفاده از append و set
- ارسال اطلاعات فرم با Fetch API

---