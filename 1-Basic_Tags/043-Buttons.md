# **فصل 43 - HTML Buttons**

## **دکمه‌ها در HTML**

## **1. مقدمه**

دکمه‌ها (Buttons) یکی از عناصر مهم در طراحی صفحات وب هستند که به کاربران اجازه می‌دهند با صفحه تعامل داشته باشند.

برای ایجاد دکمه در HTML از عنصر `<button>` استفاده می‌کنیم.

دکمه‌ها می‌توانند برای انجام کارهای مختلفی استفاده شوند:

- ارسال اطلاعات فرم (Form Submission).
    
- پاک‌کردن مقادیر فرم (Form Reset).
    
- اجرای کدهای JavaScript.
    
- نمایش یا مخفی‌کردن محتوا.
    
- بازکردن پنجره‌ها و منوها.
    
- انجام عملیات مختلف در رابط کاربری.
    

### **مثال ساده**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Buttons</title>
</head>
<body>

    <button>Click Me</button>

</body>
</html>
```

در این مثال:

- عنصر `<button>` یک دکمه ایجاد می‌کند.
    
- عبارت `Click Me` متن داخل دکمه است.
    
- دکمه به‌صورت پیش‌فرض توسط مرورگر نمایش داده می‌شود.
    

**نکته مهم:** یک دکمه به‌تنهایی الزاماً عملیات خاصی انجام نمی‌دهد. برای اجرای عملیات باید نوع مناسب دکمه را مشخص کنیم یا با JavaScript برای آن رفتار تعریف کنیم.

## **2. عنصر Button چیست؟**

عنصر `<button>` یک عنصر HTML برای ایجاد کنترل تعاملی قابل کلیک است.

### **Syntax**

```
<button>
    Button Text
</button>
```

ساختار آن شامل دو بخش اصلی است:

- تگ بازکننده `<button>`.
    
- محتوای دکمه و تگ بسته‌شونده `</button>`.
    

### **مثال**

```
<button>
    Submit
</button>

<button>
    Cancel
</button>

<button>
    Learn More
</button>
```

در این مثال 3 دکمه مختلف ایجاد کرده‌ایم.

### **2.1. محتوای داخل Button**

برخلاف عناصری مانند `<input type="button">`، عنصر `<button>` می‌تواند محتوای HTML داشته باشد.

برای مثال:

```
<button>
    <strong>Submit</strong>
</button>
```

یا:

```
<button>
    <span>Save Changes</span>
</button>
```

همچنین می‌توان از تصویر یا عناصر Inline دیگر استفاده کرد:

```
<button>
    <img src="save-icon.png" alt="">
    Save
</button>
```

در این مثال یک تصویر در کنار متن دکمه قرار گرفته است.

نکته: عنصر `<button>` نباید شامل عناصر تعاملی دیگری مانند لینک `<a>` یا دکمه دیگر باشد.

## **3. استایل‌دهی به دکمه‌ها با CSS**

دکمه‌های HTML به‌صورت پیش‌فرض دارای استایل مرورگر هستند؛ اما می‌توانیم ظاهر آن‌ها را با CSS تغییر دهیم.

ویژگی‌های مهم CSS برای استایل‌دهی دکمه‌ها:

- `background-color`: رنگ پس‌زمینه.
    
- `color`: رنگ متن.
    
- `padding`: فاصله داخلی.
    
- `border`: حاشیه.
    
- `border-radius`: گردکردن گوشه‌ها.
    
- `font-size`: اندازه متن.
    
- `cursor`: شکل نشانگر ماوس.
    
- `width`: عرض دکمه.
    
- `height`: ارتفاع دکمه.
    

### **مثال ساده**

```
<!DOCTYPE html>
<html>
<head>
    <style>
        .my-button {
            background-color: green;
            color: white;
            padding: 12px 24px;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
        }
    </style>
</head>
<body>

    <button class="my-button">
        Green Button
    </button>

</body>
</html>
```

در این مثال:

- `background-color` رنگ پس‌زمینه را سبز می‌کند.
    
- `color` رنگ متن را سفید می‌کند.
    
- `padding` فضای داخلی دکمه را افزایش می‌دهد.
    
- `border: none` حاشیه پیش‌فرض را حذف می‌کند.
    
- `border-radius` گوشه‌ها را گرد می‌کند.
    
- `cursor: pointer` هنگام قرارگرفتن ماوس روی دکمه، نشانگر را به حالت دست تغییر می‌دهد.
    

### **3.1. تغییر رنگ دکمه هنگام Hover**

Pseudo-class با نام `:hover` زمانی فعال می‌شود که نشانگر ماوس روی عنصر قرار بگیرد.

```
<style>
    .my-button {
        background-color: green;
        color: white;
        padding: 12px 24px;
        border: none;
        cursor: pointer;
    }

    .my-button:hover {
        background-color: darkgreen;
    }
</style>

<button class="my-button">
    Hover Me
</button>
```

در این مثال، با قرارگرفتن ماوس روی دکمه، رنگ پس‌زمینه تغییر می‌کند.

### **3.2. تغییر ظاهر هنگام کلیک**

برای تغییر ظاهر دکمه در لحظه کلیک می‌توانیم از Pseudo-class به نام `:active` استفاده کنیم.

```
<style>
    .my-button {
        background-color: blue;
        color: white;
        padding: 12px 24px;
        border: none;
    }

    .my-button:active {
        background-color: darkblue;
        transform: scale(0.95);
    }
</style>

<button class="my-button">
    Click Me
</button>
```

در این مثال، هنگام فشرده‌شدن دکمه:

- رنگ پس‌زمینه تغییر می‌کند.
    
- اندازه ظاهری دکمه کمی کوچک‌تر می‌شود.
    

### **3.3. استایل‌دهی هنگام Focus**

وقتی کاربر با صفحه‌کلید به یک دکمه می‌رسد، دکمه Focus می‌شود.

برای مشخص‌کردن وضعیت Focus می‌توانیم از `:focus-visible` استفاده کنیم.

```
<style>
    .my-button:focus-visible {
        outline: 3px solid orange;
        outline-offset: 3px;
    }
</style>

<button class="my-button">
    Click Me
</button>
```

این روش برای دسترس‌پذیری (Accessibility) اهمیت زیادی دارد؛ زیرا کاربران صفحه‌کلید باید بتوانند تشخیص دهند کدام عنصر در حال حاضر Focus شده است.

## **4. ویژگی disabled**

ویژگی `disabled` برای غیرفعال‌کردن یک دکمه استفاده می‌شود.

وقتی این ویژگی روی دکمه قرار بگیرد:

- کاربر نمی‌تواند روی آن کلیک کند.
    
- دکمه در حالت عادی از تعامل خارج می‌شود.
    
- مرورگر معمولاً ظاهر متفاوتی برای آن نمایش می‌دهد.
    
- دکمه از ترتیب معمول فوکوس صفحه‌کلید خارج می‌شود.
    

### **Syntax**

```
<button disabled>
    Disabled Button
</button>
```

### **مثال**

```
<button>
    Active Button
</button>

<button disabled>
    Disabled Button
</button>
```

در این مثال:

- دکمه اول فعال است.
    
- دکمه دوم غیرفعال است.
    

### **4.1. استایل‌دهی دکمه غیرفعال**

با استفاده از انتخاب‌گر `:disabled` می‌توانیم ظاهر دکمه‌های غیرفعال را تغییر دهیم.

```
<style>
    button {
        background-color: blue;
        color: white;
        padding: 12px 20px;
        border: none;
        border-radius: 5px;
    }

    button:disabled {
        background-color: gray;
        color: white;
        cursor: not-allowed;
        opacity: 0.6;
    }
</style>

<button>
    Active
</button>

<button disabled>
    Disabled
</button>
```

### **4.2. فعال و غیرفعال‌کردن دکمه با JavaScript**

می‌توانیم وضعیت یک دکمه را با JavaScript تغییر دهیم.

```
<button id="submit-btn" disabled>
    Submit
</button>

<button onclick="enableButton()">
    Enable Button
</button>

<script>
    function enableButton() {
        document.getElementById("submit-btn").disabled = false;
    }
</script>
```

در این مثال:

- دکمه Submit در ابتدا غیرفعال است.
    
- با کلیک روی دکمه دوم، مقدار `disabled` برابر `false` می‌شود.
    
- دکمه Submit فعال می‌شود.
    

### **4.3. تفاوت disabled و readonly**

این دو ویژگی کاربرد یکسانی ندارند.

|ویژگی|disabled|readonly|
|---|---|---|
|غیرفعال‌کردن تعامل|بله|فقط جلوگیری از ویرایش|
|امکان فوکوس معمول|خیر|بله|
|ارسال مقدار در فرم|خیر|بله|
|کاربرد روی Button|بله|خیر|
|کاربرد روی Input|بله|برای ورودی‌های پشتیبانی‌شده|

نکته: ویژگی `readonly` برای برخی عناصر فرم مانند `input` و `textarea` کاربرد دارد، اما برای عنصر `<button>` تعریف نشده است.

## **5. اجرای JavaScript با Button**

یکی از کاربردهای مهم دکمه‌ها، اجرای عملیات JavaScript هنگام کلیک کاربر است.

برای این کار می‌توانیم از رویداد (Event) به نام `click` استفاده کنیم.

### **5.1. استفاده از onclick**

ویژگی `onclick` مشخص می‌کند هنگام کلیک روی عنصر چه کدی اجرا شود.

```
<button onclick="alert('Hello!')">
    Click Me
</button>
```

در این مثال، با کلیک روی دکمه یک پیام هشدار نمایش داده می‌شود.

### **5.2. فراخوانی تابع JavaScript**

بهتر است برای عملیات پیچیده‌تر، یک تابع جداگانه تعریف کنیم.

```
<button onclick="showMessage()">
    Show Message
</button>

<script>
    function showMessage() {
        alert("Welcome to HTML!");
    }
</script>
```

در این مثال:

1. کاربر روی دکمه کلیک می‌کند.
    
2. رویداد `onclick` اجرا می‌شود.
    
3. تابع `showMessage()` فراخوانی می‌شود.
    
4. پیام موردنظر نمایش داده می‌شود.
    

### **5.3. تغییر محتوای صفحه**

```
<h2 id="title">
    Hello World
</h2>

<button onclick="changeTitle()">
    Change Title
</button>

<script>
    function changeTitle() {
        document.getElementById("title").textContent =
            "Welcome to HTML!";
    }
</script>
```

در این مثال، با کلیک روی دکمه متن Heading تغییر می‌کند.

### **5.4. استفاده از addEventListener**

روش دیگری برای مدیریت کلیک، استفاده از متد `addEventListener()` است.

```
<button id="my-button">
    Click Me
</button>

<script>
    const button = document.getElementById("my-button");

    button.addEventListener("click", function() {
        alert("Button Clicked!");
    });
</script>
```

مزیت این روش:

- کد HTML از منطق JavaScript جدا می‌شود.
    
- می‌توان چند Event Listener برای یک عنصر تعریف کرد.
    
- مدیریت رویدادها در پروژه‌های بزرگ ساده‌تر می‌شود.
    

**نکته:** در پروژه‌های واقعی معمولاً استفاده از `addEventListener()` نسبت به نوشتن کدهای JavaScript به‌صورت Inline در HTML روش مناسب‌تری است.

## **6. انواع دکمه در HTML**

ویژگی `type` مشخص می‌کند دکمه هنگام کلیک چه رفتاری داشته باشد.

HTML دارای 3 نوع اصلی دکمه است:

1. `button`
    
2. `submit`
    
3. `reset`
    

### **6.1. type="button"**

این نوع یک دکمه معمولی است و به‌صورت پیش‌فرض عملیات خاصی انجام نمی‌دهد.

```
<button type="button">
    Normal Button
</button>
```

کاربردهای رایج:

- اجرای JavaScript.
    
- بازکردن منو.
    
- نمایش یا مخفی‌کردن محتوا.
    
- تغییر وضعیت یک بخش از صفحه.
    

مثال:

```
<button type="button" onclick="showMessage()">
    Show Message
</button>

<script>
    function showMessage() {
        alert("Hello!");
    }
</script>
```

### **6.2. type="submit"**

این نوع برای ارسال اطلاعات یک فرم (Form Submission) استفاده می‌شود.

```
<form action="/submit" method="get">

    <label for="username">
        Username:
    </label>

    <input
        type="text"
        id="username"
        name="username"
    >

    <button type="submit">
        Submit
    </button>

</form>
```

در این مثال:

1. کاربر نام کاربری را وارد می‌کند.
    
2. روی دکمه Submit کلیک می‌کند.
    
3. مرورگر فرم را ارسال می‌کند.
    
4. داده‌های فرم به آدرس مشخص‌شده در `action` فرستاده می‌شوند.
    

نکته: رفتار دقیق ارسال فرم به ویژگی‌هایی مانند `action`، `method` و قواعد اعتبارسنجی فرم بستگی دارد.

### **6.3. type="reset"**

این نوع برای بازگرداندن کنترل‌های فرم به مقادیر اولیه استفاده می‌شود.

```
<form>

    <label for="name">
        Name:
    </label>

    <input
        type="text"
        id="name"
        name="name"
        value="Ali"
    >

    <label for="email">
        Email:
    </label>

    <input
        type="email"
        id="email"
        name="email"
        value="ali@example.com"
    >

    <button type="reset">
        Reset Form
    </button>

</form>
```

در این مثال:

- مقدار اولیه فیلد Name برابر `Ali` است.
    
- مقدار اولیه فیلد Email برابر `ali@example.com` است.
    
- با کلیک روی Reset، مقادیر به وضعیت اولیه برمی‌گردند.
    

**نکته مهم:** Reset لزوماً تمام فیلدها را خالی نمی‌کند؛ بلکه مقادیر کنترل‌ها را به مقادیر اولیه (Default Values) برمی‌گرداند.

### **6.4. مقایسه انواع Button**

|نوع|کاربرد|رفتار پیش‌فرض|
|---|---|---|
|`button`|دکمه معمولی|عملیات خاصی ندارد|
|`submit`|ارسال فرم|ارسال فرم|
|`reset`|بازنشانی فرم|بازگشت به مقادیر اولیه|

### **6.5. چرا باید همیشه type را مشخص کنیم؟**

یکی از نکات مهم در HTML این است که اگر دکمه‌ای داخل یک فرم قرار داشته باشد و `type` آن مشخص نشده باشد، به‌طور پیش‌فرض مانند دکمه Submit رفتار می‌کند.

مثال نامناسب:

```
<form>

    <button onclick="showMessage()">
        Show Message
    </button>

</form>
```

در این مثال ممکن است با کلیک روی دکمه، علاوه بر اجرای JavaScript، فرم نیز ارسال شود.

روش صحیح:

```
<form>

    <button type="button" onclick="showMessage()">
        Show Message
    </button>

</form>
```

قانون کاربردی:

- برای اجرای عملیات JavaScript از `type="button"` استفاده کن.
    
- برای ارسال فرم از `type="submit"` استفاده کن.
    
- برای بازنشانی فرم از `type="reset"` استفاده کن.
    

## **7. ویژگی‌های مهم عنصر Button**

عنصر `<button>` علاوه بر ویژگی‌های عمومی HTML، ویژگی‌های اختصاصی دیگری نیز دارد.

در این بخش مهم‌ترین آن‌ها را بررسی می‌کنیم.

### **7.1. ویژگی name**

ویژگی `name` نام دکمه را مشخص می‌کند.

این ویژگی زمانی اهمیت دارد که دکمه در ارسال فرم نقش داشته باشد.

```
<form action="/submit" method="get">

    <button type="submit" name="action" value="save">
        Save
    </button>

</form>
```

در این مثال:

- `name="action"` نام داده مربوط به دکمه است.
    
- `value="save"` مقدار آن را مشخص می‌کند.
    

هنگام ارسال فرم با کلیک روی این دکمه، مقدار آن نیز می‌تواند همراه سایر داده‌های فرم ارسال شود.

### **7.2. ویژگی value**

ویژگی `value` مقداری را برای دکمه تعیین می‌کند.

```
<button type="submit" name="action" value="register">
    Register
</button>
```

تفاوت `value` و متن دکمه:

- متن داخل `<button>` چیزی است که کاربر می‌بیند.
    
- مقدار `value` داده‌ای است که در شرایط مناسب همراه فرم ارسال می‌شود.
    

### **7.3. ویژگی autofocus**

ویژگی `autofocus` درخواست می‌کند هنگام بارگذاری صفحه، دکمه به‌صورت خودکار فوکوس دریافت کند.

```
<button type="button" autofocus>
    Focused Button
</button>
```

نکته: در هر سند بهتر است فقط یک عنصر دارای `autofocus` باشد. همچنین فوکوس خودکار ممکن است تجربه کاربری را مختل کند؛ بنابراین باید با دقت استفاده شود.

### **7.4. ویژگی form**

ویژگی `form` یک دکمه را به یک فرم مشخص متصل می‌کند؛ حتی اگر دکمه خارج از محدوده ظاهری آن فرم قرار داشته باشد.

```
<form id="user-form" action="/submit">
    <input
        type="text"
        name="username"
        placeholder="Username"
    >
</form>

<button type="submit" form="user-form">
    Submit Form
</button>
```

در این مثال:

- فرم دارای ID برابر `user-form` است.
    
- دکمه خارج از فرم قرار دارد.
    
- با `form="user-form"` به آن فرم متصل شده است.
    

### **7.5. ویژگی formaction**

ویژگی `formaction` آدرس مقصد ارسال فرم را برای یک دکمه Submit مشخص می‌کند.

```
<form action="/save" method="post">

    <input
        type="text"
        name="username"
    >

    <button type="submit">
        Save
    </button>

    <button
        type="submit"
        formaction="/preview"
    >
        Preview
    </button>

</form>
```

در این مثال:

- دکمه Save فرم را به `/save` ارسال می‌کند.
    
- دکمه Preview فرم را به `/preview` ارسال می‌کند.
    

### **7.6. ویژگی formmethod**

ویژگی `formmethod` روش ارسال فرم را برای یک دکمه Submit مشخص می‌کند.

مقادیر اصلی:

- `get`
    
- `post`
    

```
<form action="/submit" method="get">

    <input
        type="text"
        name="username"
    >

    <button type="submit">
        Send with GET
    </button>

    <button
        type="submit"
        formmethod="post"
    >
        Send with POST
    </button>

</form>
```

در این مثال:

- دکمه اول از روش GET استفاده می‌کند.
    
- دکمه دوم از روش POST استفاده می‌کند.
    

### **7.7. ویژگی formenctype**

ویژگی `formenctype` نوع رمزگذاری داده‌های فرم هنگام ارسال را برای یک دکمه Submit مشخص می‌کند.

مقادیر مهم:

|مقدار|کاربرد|
|---|---|
|`application/x-www-form-urlencoded`|روش پیش‌فرض ارسال داده‌های فرم|
|`multipart/form-data`|مناسب برای ارسال فایل|
|`text/plain`|ارسال داده‌ها به شکل متن ساده|

مثال:

```
<form action="/upload" method="post">

    <input type="file" name="file">

    <button
        type="submit"
        formenctype="multipart/form-data"
    >
        Upload File
    </button>

</form>
```

برای ارسال فایل با فرم، معمولاً باید از `method="post"` و `enctype="multipart/form-data"` استفاده شود.

### **7.8. ویژگی formtarget**

ویژگی `formtarget` مشخص می‌کند پاسخ ارسال فرم در کدام محل باز شود.

مقادیر رایج:

- `_self`: همان صفحه فعلی.
    
- `_blank`: صفحه یا تب جدید.
    
- `_parent`: صفحه والد.
    
- `_top`: بالاترین سطح پنجره مرورگر.
    

مثال:

```
<form action="/submit" method="get">

    <input
        type="text"
        name="username"
    >

    <button type="submit">
        Open Here
    </button>

    <button
        type="submit"
        formtarget="_blank"
    >
        Open in New Tab
    </button>

</form>
```

### **7.9. ویژگی formnovalidate**

ویژگی `formnovalidate` باعث می‌شود هنگام ارسال فرم با یک دکمه مشخص، اعتبارسنجی داخلی HTML انجام نشود.

```
<form action="/submit">

    <input
        type="email"
        name="email"
        required
    >

    <button type="submit">
        Submit with Validation
    </button>

    <button
        type="submit"
        formnovalidate
    >
        Submit without Validation
    </button>

</form>
```

در این مثال:

- دکمه اول اعتبارسنجی فرم را اجرا می‌کند.
    
- دکمه دوم اعتبارسنجی داخلی مرورگر را برای آن ارسال غیرفعال می‌کند.
    

نکته امنیتی: غیرفعال‌کردن اعتبارسنجی مرورگر به معنی معتبر بودن داده‌ها نیست. سرور باید داده‌های دریافتی را مستقل از مرورگر اعتبارسنجی کند.

### **7.10. ویژگی popovertarget**

این ویژگی یک دکمه را به یک عنصر Popover متصل می‌کند.

```
<button type="button" popovertarget="my-popover">
    Show Popover
</button>

<div id="my-popover" popover>
    <p>Hello! This is a popover.</p>
</div>
```

با کلیک روی دکمه، Popover نمایش داده می‌شود.

### **7.11. ویژگی popovertargetaction**

این ویژگی مشخص می‌کند دکمه متصل به Popover چه عملیاتی انجام دهد.

مقادیر اصلی:

- `toggle`: تغییر وضعیت باز یا بسته بودن.
    
- `show`: نمایش Popover.
    
- `hide`: مخفی‌کردن Popover.
    

مثال:

```
<button
    type="button"
    popovertarget="info"
    popovertargetaction="show"
>
    Show
</button>

<button
    type="button"
    popovertarget="info"
    popovertargetaction="hide"
>
    Hide
</button>

<div id="info" popover>
    <p>Additional Information</p>
</div>
```

### **7.12. جدول خلاصه ویژگی‌های Button**

|Attribute|کاربرد|
|---|---|
|`type`|تعیین نوع عملکرد دکمه|
|`disabled`|غیرفعال‌کردن دکمه|
|`name`|تعیین نام داده دکمه|
|`value`|تعیین مقدار داده دکمه|
|`autofocus`|درخواست فوکوس خودکار|
|`form`|اتصال دکمه به یک فرم|
|`formaction`|تعیین مقصد ارسال فرم|
|`formmethod`|تعیین روش ارسال فرم|
|`formenctype`|تعیین نوع رمزگذاری داده‌ها|
|`formtarget`|تعیین محل نمایش پاسخ|
|`formnovalidate`|غیرفعال‌کردن اعتبارسنجی مرورگر برای ارسال مشخص|
|`popovertarget`|اتصال دکمه به Popover|
|`popovertargetaction`|تعیین عملیات روی Popover|

## **8. تفاوت Button و Input Button**

در HTML می‌توانیم با استفاده از عنصر `<input>` نیز دکمه ایجاد کنیم.

برای این کار از نوع‌های مختلف Input استفاده می‌شود.

### **روش اول: عنصر Button**

```
<button type="button">
    Click Me
</button>
```

### **روش دوم: Input Button**

```
<input type="button" value="Click Me">
```

هر دو روش یک دکمه معمولی ایجاد می‌کنند.

### **مقایسه**

|ویژگی|`<button>`|`<input type="button">`|
|---|---|---|
|داشتن تگ باز و بسته|بله|خیر|
|داشتن محتوای HTML داخلی|بله|خیر|
|نمایش متن|محتوای داخلی|ویژگی `value`|
|استفاده از تصویر و عناصر داخلی|بله|خیر|
|پشتیبانی از JavaScript|بله|بله|

### **مثال**

```
<button type="button">
    <strong>Save</strong>
</button>

<input type="button" value="Save">
```

در مثال اول می‌توانیم متن داخل دکمه را با `<strong>` برجسته کنیم؛ اما در مثال دوم فقط مقدار متنی `value` نمایش داده می‌شود.

**پیشنهاد:** در بیشتر پروژه‌های جدید از `<button>` استفاده کن؛ زیرا انعطاف‌پذیری بیشتری دارد و برای ساخت دکمه‌های دسترس‌پذیر و قابل استایل‌دهی مناسب است.

## **9. طراحی دکمه‌های کاربردی با CSS**

در پروژه‌های واقعی معمولاً چند نوع دکمه با کاربردهای مختلف داریم.

برای مثال:

- Primary Button: دکمه اصلی.
    
- Secondary Button: دکمه فرعی.
    
- Danger Button: دکمه عملیات خطرناک.
    
- Success Button: دکمه تأیید یا موفقیت.
    
- Outline Button: دکمه با پس‌زمینه شفاف و حاشیه.
    

### **مثال**

```
<!DOCTYPE html>
<html>
<head>
    <style>
        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
            margin: 5px;
        }

        .primary {
            background-color: blue;
            color: white;
        }

        .secondary {
            background-color: gray;
            color: white;
        }

        .success {
            background-color: green;
            color: white;
        }

        .danger {
            background-color: red;
            color: white;
        }

        .outline {
            background-color: transparent;
            color: blue;
            border: 2px solid blue;
        }

        .btn:hover {
            opacity: 0.8;
        }
    </style>
</head>
<body>

    <button type="button" class="btn primary">
        Primary
    </button>

    <button type="button" class="btn secondary">
        Secondary
    </button>

    <button type="button" class="btn success">
        Success
    </button>

    <button type="button" class="btn danger">
        Delete
    </button>

    <button type="button" class="btn outline">
        Outline
    </button>

</body>
</html>
```

در این مثال:

- Class به نام `btn` استایل‌های مشترک دکمه‌ها را تعریف می‌کند.
    
- Classهای دیگر ظاهر اختصاصی هر دکمه را مشخص می‌کنند.
    
- با استفاده از `:hover` ظاهر دکمه هنگام قرارگرفتن ماوس تغییر می‌کند.
    

### **9.1. ساخت دکمه تمام‌عرض**

با استفاده از `width: 100%` می‌توانیم دکمه‌ای بسازیم که تمام عرض والد خود را اشغال کند.

```
<style>
    .full-width-button {
        width: 100%;
        padding: 15px;
        background-color: blue;
        color: white;
        border: none;
        cursor: pointer;
    }
</style>

<button type="button" class="full-width-button">
    Full Width Button
</button>
```

### **9.2. ساخت دکمه با گوشه‌های گرد**

```
<style>
    .rounded-button {
        background-color: purple;
        color: white;
        padding: 12px 25px;
        border: none;
        border-radius: 50px;
        cursor: pointer;
    }
</style>

<button type="button" class="rounded-button">
    Rounded Button
</button>
```

### **9.3. ساخت دکمه با Transition**

برای ایجاد تغییرات نرم هنگام Hover می‌توانیم از `transition` استفاده کنیم.

```
<style>
    .animated-button {
        background-color: blue;
        color: white;
        padding: 12px 24px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        transition: background-color 0.3s ease;
    }

    .animated-button:hover {
        background-color: darkblue;
    }
</style>

<button type="button" class="animated-button">
    Hover Me
</button>
```

## **10. نکات مهم درباره Accessibility دکمه‌ها**

دکمه‌ها باید برای تمام کاربران، از جمله افرادی که از صفحه‌کلید یا فناوری‌های کمکی استفاده می‌کنند، قابل استفاده باشند.

### **10.1. استفاده از متن معنادار**

متن دکمه باید مشخص کند که با کلیک روی آن چه اتفاقی می‌افتد.

نامناسب:

```
<button type="button">
    Click Here
</button>
```

مناسب‌تر:

```
<button type="button">
    Download File
</button>
```

### **10.2. استفاده از Button به‌جای Div**

برای ایجاد یک کنترل قابل کلیک، بهتر است از `<button>` استفاده کنیم.

روش نامناسب:

```
<div onclick="saveData()">
    Save
</div>
```

روش مناسب:

```
<button type="button" onclick="saveData()">
    Save
</button>
```

عنصر `<button>` به‌صورت پیش‌فرض:

- با صفحه‌کلید قابل استفاده است.
    
- نقش معنایی دکمه دارد.
    
- توسط Screen Readerها به‌عنوان دکمه شناسایی می‌شود.
    
- رفتار استاندارد تعامل را فراهم می‌کند.
    

### **10.3. حفظ Focus Indicator**

نباید نشانگر فوکوس را بدون جایگزین مناسب حذف کنیم.

نامناسب:

```
button:focus {
    outline: none;
}
```

روش بهتر:

```
button:focus-visible {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

### **10.4. استفاده از aria-label برای دکمه بدون متن**

گاهی دکمه فقط شامل یک آیکون است.

در چنین شرایطی می‌توانیم از `aria-label` برای ارائه نام قابل‌فهم به فناوری‌های کمکی استفاده کنیم.

```
<button type="button" aria-label="Close dialog">
    X
</button>
```

در این مثال، کاربر ظاهراً علامت `X` را می‌بیند، اما Screen Reader نام `Close dialog` را دریافت می‌کند.

### **10.5. تفاوت Button و Link**

این دو عنصر ممکن است از نظر ظاهری شبیه باشند، اما کاربرد معنایی متفاوتی دارند.

|عنصر|کاربرد|
|---|---|
|`<button>`|انجام یک عملیات|
|`<a>`|انتقال به یک صفحه یا مقصد|

مثال Button:

```
<button type="button" onclick="saveData()">
    Save
</button>
```

مثال Link:

```
<a href="about.html">
    About Us
</a>
```

قانون ساده:

- اگر هدف انجام یک Action است، از Button استفاده کن.
    
- اگر هدف Navigation یا رفتن به مقصدی دیگر است، از Link استفاده کن.
    

## **11. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: مشخص‌نکردن type دکمه داخل فرم**

کد نامناسب:

```
<form>
    <button onclick="showMessage()">
        Show Message
    </button>
</form>
```

در این حالت دکمه به‌صورت پیش‌فرض Submit است و ممکن است فرم را ارسال کند.

کد صحیح:

```
<form>
    <button type="button" onclick="showMessage()">
        Show Message
    </button>
</form>
```

### **اشتباه 2: استفاده از Button برای Navigation**

کد نامناسب:

```
<button onclick="location.href='about.html'">
    About Us
</button>
```

کد مناسب‌تر:

```
<a href="about.html">
    About Us
</a>
```

برای انتقال به صفحه دیگر از Link استفاده کن.

### **اشتباه 3: استفاده از Reset با تصور خالی‌شدن تمام فیلدها**

```
<form>
    <input type="text" value="Hello">

    <button type="reset">
        Reset
    </button>
</form>
```

پس از کلیک روی Reset، مقدار Input به مقدار اولیه خود یعنی `Hello` برمی‌گردد.

### **اشتباه 4: استفاده از disabled به‌صورت نادرست**

کد نامناسب:

```
<button disabled="false">
    Submit
</button>
```

این دکمه همچنان غیرفعال است؛ زیرا `disabled` یک Boolean Attribute است.

روش صحیح برای فعال‌کردن دکمه:

```
<button id="submit" disabled>
    Submit
</button>

<script>
    document.getElementById("submit").disabled = false;
</script>
```

### **اشتباه 5: استفاده از Button بدون متن قابل‌فهم**

کد نامناسب:

```
<button>
    X
</button>
```

روش مناسب‌تر:

```
<button type="button" aria-label="Close">
    X
</button>
```

### **اشتباه 6: استفاده از دکمه برای نمایش محتوای استاتیک**

اگر فقط قصد انتقال کاربر به مقصد دیگری را داریم، استفاده از `<button>` انتخاب مناسبی نیست.

برای مثال:

```
<a href="#contact">
    Contact
</a>
```

### **اشتباه 7: حذف Focus بدون جایگزین**

کد نامناسب:

```
button:focus {
    outline: none;
}
```

روش مناسب:

```
button:focus-visible {
    outline: 2px solid blue;
    outline-offset: 3px;
}
```

### **اشتباه 8: قرار دادن عناصر تعاملی داخل Button**

کد نامناسب:

```
<button>
    <a href="about.html">About</a>
</button>
```

یک Button نباید شامل لینک یا کنترل تعاملی دیگری باشد.

روش صحیح:

```
<a href="about.html">
    About
</a>
```

## **12. نکات کلیدی (Key Notes)**

- عنصر `<button>` برای ایجاد دکمه قابل کلیک استفاده می‌شود.
    
- دکمه به‌تنهایی عملیات خاصی انجام نمی‌دهد، مگر اینکه رفتاری برای آن تعریف شده باشد.
    
- برای استایل‌دهی دکمه‌ها از CSS استفاده می‌کنیم.
    
- `:hover` وضعیت قرارگرفتن نشانگر ماوس روی دکمه را مشخص می‌کند.
    
- `:active` وضعیت فشرده‌شدن دکمه را مشخص می‌کند.
    
- `:focus-visible` برای نمایش وضعیت فوکوس کاربرد دارد.
    
- ویژگی `disabled` دکمه را غیرفعال می‌کند.
    
- ویژگی `type` نوع عملکرد دکمه را مشخص می‌کند.
    
- `type="button"` برای دکمه معمولی استفاده می‌شود.
    
- `type="submit"` برای ارسال فرم استفاده می‌شود.
    
- `type="reset"` مقادیر فرم را به وضعیت اولیه بازمی‌گرداند.
    
- اگر `type` داخل فرم مشخص نشود، دکمه به‌طور پیش‌فرض Submit است.
    
- ویژگی `onclick` امکان اجرای JavaScript هنگام کلیک را فراهم می‌کند.
    
- `addEventListener()` روش مناسبی برای مدیریت رویدادها در JavaScript است.
    
- ویژگی `form` دکمه را به یک فرم مشخص متصل می‌کند.
    
- ویژگی `formaction` مقصد ارسال فرم را تغییر می‌دهد.
    
- ویژگی `formmethod` روش ارسال فرم را مشخص می‌کند.
    
- ویژگی `formnovalidate` اعتبارسنجی داخلی مرورگر را برای یک ارسال مشخص غیرفعال می‌کند.
    
- عنصر `<button>` می‌تواند شامل محتوای HTML باشد.
    
- برای Navigation از `<a>` و برای انجام عملیات از `<button>` استفاده می‌کنیم.
    
- برای دسترس‌پذیری، دکمه باید نام و رفتار قابل‌فهم داشته باشد.
    

## **13. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Button|دکمه|
|Clickable Element|عنصر قابل کلیک|
|Button Type|نوع دکمه|
|Submit|ارسال فرم|
|Reset|بازنشانی فرم|
|Disabled|غیرفعال|
|Active|فعال|
|Hover|قرارگرفتن نشانگر روی عنصر|
|Focus|فوکوس|
|Focus Indicator|نشانگر فوکوس|
|Event|رویداد|
|Event Handler|مدیریت‌کننده رویداد|
|`onclick`|رویداد کلیک|
|`addEventListener()`|متد افزودن Event Listener|
|Form Submission|ارسال فرم|
|Form Validation|اعتبارسنجی فرم|
|Default Value|مقدار اولیه|
|`formaction`|مقصد ارسال فرم|
|`formmethod`|روش ارسال فرم|
|`formenctype`|نوع رمزگذاری داده فرم|
|`formtarget`|مقصد نمایش پاسخ فرم|
|Pseudo-class|شبه‌کلاس CSS|
|Transition|تغییر تدریجی استایل|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|ARIA|مجموعه ویژگی‌های دسترس‌پذیری|
|Navigation|جابه‌جایی بین صفحات یا بخش‌ها|
|Primary Button|دکمه اصلی|
|Secondary Button|دکمه فرعی|
|Danger Button|دکمه عملیات خطرناک|

## **14. تمرین‌ها (Exercises)**

### **تمرین 1**

یک صفحه HTML بساز و 3 دکمه با متن‌های زیر ایجاد کن:

- Login
    
- Register
    
- Contact
    

### **تمرین 2**

یک دکمه سبزرنگ با CSS طراحی کن که دارای ویژگی‌های زیر باشد:

- متن سفید.
    
- گوشه‌های گرد.
    
- Padding مناسب.
    
- نشانگر ماوس Pointer.
    

### **تمرین 3**

یک دکمه طراحی کن که هنگام Hover رنگ پس‌زمینه آن تغییر کند.

### **تمرین 4**

یک دکمه غیرفعال با استفاده از ویژگی `disabled` ایجاد کن.

### **تمرین 5**

دو دکمه ایجاد کن که با کلیک روی یکی دکمه دیگری فعال و با کلیک روی دکمه دوم غیرفعال شود.

### **تمرین 6**

یک دکمه ایجاد کن که با کلیک روی آن یک پیام Alert نمایش داده شود.

### **تمرین 7**

یک دکمه بساز که با کلیک روی آن متن یک Heading تغییر کند.

### **تمرین 8**

یک فرم شامل Input و 3 نوع دکمه زیر بساز:

- Button
    
- Submit
    
- Reset
    

رفتار هرکدام را بررسی کن.

### **تمرین 9**

یک فرم ثبت‌نام طراحی کن که دارای دکمه Submit و Reset باشد.

### **تمرین 10**

دو دکمه Submit در یک فرم ایجاد کن که هرکدام اطلاعات فرم را به مقصد متفاوتی ارسال کنند.

### **تمرین 11**

یک دکمه طراحی کن که با استفاده از `addEventListener()` به رویداد Click واکنش نشان دهد.

### **تمرین 12**

با استفاده از CSS یک مجموعه دکمه طراحی کن که شامل Primary، Secondary، Success و Danger باشد.

### **تمرین 13**

یک دکمه تمام‌عرض طراحی کن که عرض آن برابر با عرض والد باشد.

### **تمرین 14**

یک دکمه بدون متن و دارای آیکون بساز و با `aria-label` نام دسترس‌پذیر برای آن تعریف کن.

### **تمرین 15**

یک صفحه ساده طراحی کن که شامل یک دکمه برای نمایش Popover و یک دکمه برای مخفی‌کردن آن باشد.

## **15. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html>
<head>
    <title>HTML Buttons</title>
</head>
<body>

    <button type="button">Login</button>

    <button type="button">Register</button>

    <button type="button">Contact</button>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<style>
    .green-button {
        background-color: green;
        color: white;
        padding: 12px 24px;
        border: none;
        border-radius: 8px;
        cursor: pointer;
    }
</style>

<button type="button" class="green-button">
    Submit
</button>
```

### **پاسخ تمرین 3**

```
<style>
    .hover-button {
        background-color: blue;
        color: white;
        padding: 12px 24px;
        border: none;
        cursor: pointer;
        transition: background-color 0.3s;
    }

    .hover-button:hover {
        background-color: darkblue;
    }
</style>

<button type="button" class="hover-button">
    Hover Me
</button>
```

### **پاسخ تمرین 4**

```
<button type="button" disabled>
    Disabled Button
</button>
```

### **پاسخ تمرین 5**

```
<button
    type="button"
    id="enable-btn"
    onclick="enableButton()"
>
    Enable
</button>

<button
    type="button"
    id="target-btn"
    disabled
>
    Target Button
</button>

<button
    type="button"
    onclick="disableButton()"
>
    Disable
</button>

<script>
    function enableButton() {
        document.getElementById("target-btn").disabled = false;
    }

    function disableButton() {
        document.getElementById("target-btn").disabled = true;
    }
</script>
```

### **پاسخ تمرین 6**

```
<button type="button" onclick="showAlert()">
    Show Alert
</button>

<script>
    function showAlert() {
        alert("Hello World!");
    }
</script>
```

### **پاسخ تمرین 7**

```
<h1 id="title">
    Hello World
</h1>

<button type="button" onclick="changeTitle()">
    Change Title
</button>

<script>
    function changeTitle() {
        document.getElementById("title").textContent =
            "Welcome to HTML!";
    }
</script>
```

### **پاسخ تمرین 8**

```
<form>

    <input
        type="text"
        name="username"
        placeholder="Username"
        value="Ali"
    >

    <button type="button">
        Normal Button
    </button>

    <button type="submit">
        Submit
    </button>

    <button type="reset">
        Reset
    </button>

</form>
```

### **پاسخ تمرین 9**

```
<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>

    <form action="/register" method="post">

        <label for="username">
            Username:
        </label>

        <input
            type="text"
            id="username"
            name="username"
            required
        >

        <br><br>

        <label for="email">
            Email:
        </label>

        <input
            type="email"
            id="email"
            name="email"
            required
        >

        <br><br>

        <button type="submit">
            Register
        </button>

        <button type="reset">
            Clear Form
        </button>

    </form>

</body>
</html>
```

### **پاسخ تمرین 10**

```
<form action="/save" method="post">

    <input
        type="text"
        name="username"
        required
    >

    <button type="submit">
        Save
    </button>

    <button
        type="submit"
        formaction="/preview"
    >
        Preview
    </button>

</form>
```

### **پاسخ تمرین 11**

```
<button type="button" id="my-button">
    Click Me
</button>

<script>
    const button = document.getElementById("my-button");

    button.addEventListener("click", function() {
        alert("Button Clicked!");
    });
</script>
```

### **پاسخ تمرین 12**

```
<style>
    .btn {
        padding: 12px 24px;
        border: none;
        border-radius: 5px;
        color: white;
        cursor: pointer;
        margin: 5px;
    }

    .primary {
        background-color: blue;
    }

    .secondary {
        background-color: gray;
    }

    .success {
        background-color: green;
    }

    .danger {
        background-color: red;
    }
</style>

<button type="button" class="btn primary">
    Primary
</button>

<button type="button" class="btn secondary">
    Secondary
</button>

<button type="button" class="btn success">
    Success
</button>

<button type="button" class="btn danger">
    Danger
</button>
```

### **پاسخ تمرین 13**

```
<style>
    .container {
        width: 400px;
    }

    .full-button {
        width: 100%;
        padding: 15px;
        background-color: blue;
        color: white;
        border: none;
        cursor: pointer;
    }
</style>

<div class="container">

    <button type="button" class="full-button">
        Full Width
    </button>

</div>
```

### **پاسخ تمرین 14**

```
<button
    type="button"
    aria-label="Close dialog"
>
    X
</button>
```

### **پاسخ تمرین 15**

```
<button
    type="button"
    popovertarget="my-popover"
    popovertargetaction="show"
>
    Show Popover
</button>

<button
    type="button"
    popovertarget="my-popover"
    popovertargetaction="hide"
>
    Hide Popover
</button>

<div id="my-popover" popover>
    <h2>Information</h2>
    <p>This is a popover content.</p>
</div>
```

## **16. مینی پروژه (Mini Project)**

### **طراحی یک پنل مدیریت ساده با دکمه‌های مختلف**

یک صفحه وب برای مدیریت اطلاعات کاربران طراحی کن.

**الزامات پروژه:**

1. یک Header برای صفحه ایجاد کن.
    
2. یک بخش برای نمایش اطلاعات کاربر بساز.
    
3. دکمه‌ای برای ویرایش اطلاعات ایجاد کن.
    
4. دکمه‌ای برای ذخیره اطلاعات طراحی کن.
    
5. دکمه‌ای برای حذف اطلاعات بساز.
    
6. برای دکمه‌ها از Classهای مشترک و اختصاصی استفاده کن.
    
7. برای دکمه حذف از استایل Danger استفاده کن.
    
8. برای دکمه ذخیره از استایل Success استفاده کن.
    
9. یک دکمه غیرفعال با `disabled` ایجاد کن.
    
10. با JavaScript امکان فعال و غیرفعال‌کردن دکمه‌ها را فراهم کن.
    
11. با `addEventListener()` رویداد کلیک را مدیریت کن.
    
12. یک پیام موفقیت بعد از ذخیره اطلاعات نمایش بده.
    
13. یک Popover برای نمایش راهنمای کاربر ایجاد کن.
    
14. از `aria-label` برای دکمه‌های فاقد متن قابل‌مشاهده استفاده کن.
    
15. ظاهر دکمه‌ها را با Hover و Focus مناسب طراحی کن.
    

**هدف پروژه:** تمرین ساخت دکمه‌های استاندارد، کار با انواع Button، استایل‌دهی CSS، مدیریت Eventها و تعامل با DOM.

## **17. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<button>` در HTML چه کاربردی دارد؟
    
2. تفاوت `<button>` و `<input type="button">` چیست؟
    
3. آیا Button به‌تنهایی عملیاتی انجام می‌دهد؟
    
4. ویژگی `type` چه کاربردی دارد؟
    
5. انواع اصلی Button در HTML کدام‌اند؟
    
6. تفاوت `type="button"` و `type="submit"` چیست؟
    
7. `type="reset"` چه کاری انجام می‌دهد؟
    
8. اگر ویژگی `type` در یک Button داخل فرم مشخص نشود، چه اتفاقی می‌افتد؟
    
9. ویژگی `disabled` چه کاربردی دارد؟
    
10. چگونه با JavaScript وضعیت disabled را تغییر می‌دهیم؟
    
11. تفاوت `disabled` و `readonly` چیست؟
    
12. ویژگی `onclick` چه کاربردی دارد؟
    
13. تفاوت `onclick` و `addEventListener()` چیست؟
    
14. چگونه با کلیک روی دکمه محتوای یک Heading را تغییر می‌دهیم؟
    
15. ویژگی `form` چه کاربردی دارد؟
    
16. تفاوت `formaction` و `action` چیست؟
    
17. ویژگی `formmethod` چه کاربردی دارد؟
    
18. تفاوت `GET` و `POST` در ارسال فرم چیست؟
    
19. ویژگی `formenctype` چه کاربردی دارد؟
    
20. ویژگی `formtarget` چه کاری انجام می‌دهد؟
    
21. ویژگی `formnovalidate` چه کاربردی دارد؟
    
22. چگونه می‌توان یک Button را به Popover متصل کرد؟
    
23. تفاوت Button و Link چیست؟
    
24. چرا استفاده از `aria-label` برای دکمه‌های آیکونی اهمیت دارد؟
    
25. چرا نباید نشانگر Focus دکمه‌ها را بدون جایگزین حذف کنیم؟
    

## **18. جمع‌بندی (Summary)**

در این فصل با عنصر `<button>` و کاربردهای آن در HTML آشنا شدیم.

مهم‌ترین مفاهیم:

- **Button Element:** ایجاد یک دکمه قابل کلیک در صفحه وب.
    
- **Button Styling:** تغییر ظاهر دکمه با استفاده از CSS.
    
- **Hover:** تغییر ظاهر دکمه هنگام قرارگرفتن نشانگر ماوس روی آن.
    
- **Active:** وضعیت فشرده‌شدن دکمه.
    
- **Focus:** وضعیت انتخاب‌شدن دکمه با صفحه‌کلید یا روش‌های دیگر.
    
- **Disabled:** غیرفعال‌کردن دکمه.
    
- **Button Types:** سه نوع اصلی `button`، `submit` و `reset`.
    
- **JavaScript Events:** اجرای عملیات هنگام کلیک روی دکمه.
    
- **Form Attributes:** کنترل نحوه ارسال فرم با ویژگی‌هایی مانند `formaction` و `formmethod`.
    
- **Popover:** اتصال دکمه به محتوای شناور.
    
- **Accessibility:** طراحی دکمه‌های قابل استفاده برای تمام کاربران.
    
- **Button vs Link:** استفاده از Button برای عملیات و Link برای انتقال به مقصد.
    

دکمه‌ها یکی از عناصر اصلی رابط کاربری هستند. تسلط بر آن‌ها به ما کمک می‌کند فرم‌ها، منوها، پنل‌های مدیریتی و بخش‌های تعاملی وب‌سایت را به شکل استاندارد طراحی کنیم.

---