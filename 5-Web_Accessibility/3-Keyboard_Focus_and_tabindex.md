# **فصل 3: دسترس‌پذیری صفحه‌کلید در HTML (Keyboard Accessibility)**

## **1. مقدمه‌ای بر Keyboard Accessibility**

**Keyboard Accessibility** یا دسترس‌پذیری با صفحه‌کلید به این معناست که کاربران بتوانند تمام بخش‌های مهم و تعاملی یک وب‌سایت را بدون استفاده از ماوس و فقط با صفحه‌کلید کنترل کنند.

بسیاری از کاربران به دلایل مختلف از ماوس استفاده نمی‌کنند؛ برای مثال:

- افراد دارای محدودیت‌های حرکتی که کنترل رایانه را با صفحه‌کلید انجام می‌دهند.
    
- افرادی که از فناوری‌های کمکی مانند Switch Device استفاده می‌کنند.
    
- کاربران نابینا یا کم‌بینا که برای پیمایش صفحه از Screen Reader و صفحه‌کلید استفاده می‌کنند.
    
- افرادی که به دلایل موقت مانند آسیب‌دیدگی دست نمی‌توانند از ماوس استفاده کنند.
    
- کاربران حرفه‌ای که ترجیح می‌دهند برای سرعت بیشتر از میانبرهای صفحه‌کلید استفاده کنند.
    

بنابراین، یک وب‌سایت دسترس‌پذیر باید امکان پیمایش، انتخاب، فعال‌سازی و تعامل با عناصر مهم را از طریق صفحه‌کلید فراهم کند.

### **1.1. چرا Keyboard Accessibility اهمیت دارد؟**

فرض کنید یک وب‌سایت دارای منو، فرم ثبت‌نام، دکمه ارسال و پنجره محاوره‌ای است.

اگر کاربر فقط بتواند با ماوس از این امکانات استفاده کند، افرادی که به صفحه‌کلید وابسته هستند نمی‌توانند به درستی با وب‌سایت تعامل داشته باشند.

مزایای رعایت Keyboard Accessibility:

- **افزایش دسترس‌پذیری:** کاربران بیشتری می‌توانند از وب‌سایت استفاده کنند.
    
- **بهبود تجربه کاربری (UX):** پیمایش و تعامل با عناصر ساده‌تر می‌شود.
    
- **سازگاری با فناوری‌های کمکی:** کاربران Screen Reader راحت‌تر از صفحه استفاده می‌کنند.
    
- **کاهش موانع تعامل:** امکانات وب‌سایت به یک روش ورودی محدود نمی‌شوند.
    
- **بهبود قابلیت استفاده:** حتی کاربران عادی نیز می‌توانند سریع‌تر با صفحه کار کنند.
    

### **1.2. مفهوم Keyboard-only Navigation**

**Keyboard-only Navigation** به معنای پیمایش کامل یک وب‌سایت فقط با استفاده از صفحه‌کلید است.

در این روش، کاربر بدون حرکت دادن نشانگر ماوس می‌تواند:

- بین لینک‌ها حرکت کند.
    
- دکمه‌ها را فعال کند.
    
- فیلدهای فرم را انتخاب کند.
    
- اطلاعات وارد کند.
    
- منوها را کنترل کند.
    
- پنجره‌های محاوره‌ای را باز و بسته کند.
    
- محتوای صفحه را پیمایش کند.
    

## **2. کلیدهای مهم صفحه‌کلید در Accessibility**

برای ایجاد وب‌سایت‌های دسترس‌پذیر، باید رفتار کلیدهای مختلف صفحه‌کلید را بشناسیم.

**کلیدهای پرکاربرد**

|کلید|کاربرد|
|---|---|
|`Tab`|انتقال Focus به عنصر قابل تعامل بعدی|
|`Shift + Tab`|انتقال Focus به عنصر قابل تعامل قبلی|
|`Enter`|فعال کردن لینک یا برخی کنترل‌ها|
|`Space`|فعال کردن دکمه‌ها و برخی کنترل‌ها|
|`Arrow Keys`|حرکت در برخی کنترل‌ها مانند منوها و Radio Groupها|
|`Escape`|بستن Dialog، منو یا پنجره بازشده|
|`Home`|رفتن به اولین گزینه در برخی کنترل‌ها|
|`End`|رفتن به آخرین گزینه در برخی کنترل‌ها|

### **2.1. کلید Tab**

کلید `Tab` یکی از مهم‌ترین کلیدهای پیمایش در وب است.

با فشردن این کلید، Focus به عنصر قابل تعامل بعدی منتقل می‌شود.

برای مثال:

```
<a href="/home">Home</a>

<a href="/about">About</a>

<button type="button">Submit</button>

<input type="text" placeholder="Enter your name">
```

کاربر می‌تواند با فشردن مکرر `Tab` بین عناصر قابل تمرکز حرکت کند.

ترتیب معمول حرکت:

1. لینک Home
    
2. لینک About
    
3. دکمه Submit
    
4. فیلد ورودی
    

**نکته:** ترتیب حرکت معمولاً از ترتیب عناصر در ساختار DOM پیروی می‌کند.

### **2.2. کلید Shift + Tab**

برای حرکت در جهت مخالف از ترکیب `Shift + Tab` استفاده می‌کنیم.

مثال:

اگر Focus روی فیلد ورودی باشد، فشردن `Shift + Tab` آن را به عنصر قابل تمرکز قبلی منتقل می‌کند.

### **2.3. کلید Enter**

کلید `Enter` معمولاً برای فعال کردن لینک‌ها و برخی کنترل‌ها استفاده می‌شود.

مثال:

```
<a href="/contact">Contact Us</a>
```

هنگامی که Focus روی این لینک قرار دارد، کاربر می‌تواند با فشردن `Enter` وارد صفحه Contact شود.

### **2.4. کلید Space**

کلید `Space` در بسیاری از کنترل‌ها برای فعال‌سازی استفاده می‌شود.

برای مثال:

```
<button type="button">
    Save
</button>
```

اگر Focus روی دکمه باشد، کاربر می‌تواند با فشردن `Space` آن را فعال کند.

### **2.5. کلید Escape**

کلید `Escape` یا `Esc` معمولاً برای بستن عناصر بازشده استفاده می‌شود.

موارد کاربرد:

- بستن پنجره Dialog
    
- بستن منوی بازشونده
    
- بستن برخی Popupها
    
- خروج از برخی حالت‌های تعاملی
    

البته رفتار دقیق این کلید به نوع کنترل و پیاده‌سازی آن بستگی دارد.

## **3. مفهوم Focus در HTML**

**Focus** به وضعیتی گفته می‌شود که یک عنصر در حال حاضر هدف تعامل کاربر با صفحه‌کلید است.

برای مثال، زمانی که کاربر با `Tab` به یک دکمه می‌رسد، آن دکمه Focus دریافت می‌کند.

عنصری که Focus دارد، معمولاً می‌تواند با کلیدهای مناسب فعال یا کنترل شود.

### **3.1. عنصر Focusable چیست؟**

**Focusable Element** عنصری است که می‌تواند Focus دریافت کند.

برخی از عناصر HTML به صورت پیش‌فرض قابل Focus هستند:

|عنصر|قابلیت Focus پیش‌فرض|
|---|---|
|`<a href="...">`|بله|
|`<button>`|بله|
|`<input>`|بله|
|`<textarea>`|بله|
|`<select>`|بله|
|`<summary>`|بله|
|`<div>`|خیر|
|`<span>`|خیر|
|`<p>`|خیر|

مثال:

```
<button type="button">Click Me</button>

<div>Normal Div</div>
```

در این مثال، دکمه به صورت پیش‌فرض با `Tab` قابل انتخاب است؛ اما `div` معمولی چنین قابلیتی ندارد.

### **3.2. تفاوت Focusable و Interactive**

این دو مفهوم مرتبط هستند، اما یکسان نیستند.

- **Focusable:** عنصر می‌تواند Focus دریافت کند.
    
- **Interactive:** عنصر امکان انجام یک عمل یا تعامل را فراهم می‌کند.
    

برای مثال، یک `div` با ویژگی `tabindex="0"` می‌تواند Focus دریافت کند، اما به صورت خودکار به یک دکمه تبدیل نمی‌شود.

```
<div tabindex="0">
    Focusable Div
</div>
```

این عنصر قابل Focus است، اما هنوز رفتار استاندارد یک دکمه را ندارد.

### **3.3. روش مشاهده Focus**

برای مشاهده Focus می‌توانیم از CSS شبه‌کلاس `:focus` استفاده کنیم.

```
<button type="button">Save</button>
```

```
button:focus {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

در این مثال، زمانی که دکمه Focus دریافت کند، یک کادر نارنجی اطراف آن نمایش داده می‌شود.

## **4. ویژگی tabindex در HTML**

ویژگی `tabindex` مشخص می‌کند که یک عنصر چگونه می‌تواند Focus دریافت کند و در ترتیب پیمایش صفحه‌کلید چه جایگاهی داشته باشد.

این ویژگی برای مدیریت Focus در برخی عناصر کاربرد دارد.

### **4.1. Syntax**

```
<tag tabindex="value">
    Content
</tag>
```

ویژگی `tabindex` معمولاً با مقادیر زیر استفاده می‌شود:

|مقدار|کاربرد|
|---|---|
|`0`|عنصر وارد ترتیب طبیعی پیمایش صفحه‌کلید می‌شود|
|`-1`|عنصر از پیمایش عادی با Tab خارج می‌شود، اما می‌تواند به صورت برنامه‌نویسی Focus دریافت کند|
|عدد مثبت|عنصر را در ترتیب اولویت‌دار پیمایش قرار می‌دهد|

### **4.2. استفاده از tabindex="0"**

با مقدار `0` می‌توانیم یک عنصر غیرقابل Focus را وارد ترتیب طبیعی پیمایش کنیم.

مثال:

```
<div tabindex="0">
    This div can receive keyboard focus.
</div>
```

اکنون کاربر می‌تواند با استفاده از `Tab` به این `div` برسد.

مثال دیگر:

```
<p tabindex="0">
    Important information that can receive focus.
</p>
```

در این حالت پاراگراف نیز قابل Focus می‌شود.

**نکته:** قابل Focus کردن یک عنصر به معنای تعاملی شدن آن نیست. برای عناصر غیرتعاملی فقط زمانی از این روش استفاده کنید که واقعاً نیاز به دسترسی مستقیم صفحه‌کلید به آن‌ها وجود داشته باشد.

### **4.3. استفاده از tabindex="-1"**

مقدار `-1` عنصر را از ترتیب عادی پیمایش با `Tab` خارج می‌کند، اما اجازه می‌دهد با JavaScript به آن Focus بدهیم.

مثال:

```
<h2 id="message" tabindex="-1">
    Important Message
</h2>

<button
    type="button"
    onclick="document.getElementById('message').focus()"
>
    Go to Message
</button>
```

در این مثال:

- عنوان به صورت عادی با `Tab` انتخاب نمی‌شود.
    
- با کلیک روی دکمه، Focus به عنوان منتقل می‌شود.
    
- این روش برای مدیریت Focus پس از تغییرات رابط کاربری کاربرد دارد.
    

### **4.4. استفاده از tabindex مثبت**

مثال:

```
<button tabindex="2">Button 2</button>

<button tabindex="1">Button 1</button>

<button tabindex="3">Button 3</button>
```

ترتیب Focus در این مثال بر اساس مقادیر مثبت خواهد بود:

1. Button 1
    
2. Button 2
    
3. Button 3
    

**هشدار مهم:** استفاده از `tabindex` مثبت معمولاً توصیه نمی‌شود؛ زیرا می‌تواند ترتیب طبیعی پیمایش را مختل کند و باعث سردرگمی کاربران شود.

بهتر است ترتیب منطقی عناصر را با ساختار صحیح HTML و DOM ایجاد کنیم.

### **4.5. مقایسه مقادیر tabindex**

```
<button tabindex="0">Normal Order</button>

<div tabindex="-1">Programmatic Focus</div>

<button tabindex="1">Positive Priority</button>
```

|مقدار|با Tab قابل دسترسی؟|Focus با JavaScript؟|
|---|---|---|
|`0`|بله|بله|
|`-1`|خیر، در پیمایش عادی|بله|
|مثبت|بله، با اولویت مشخص|بله|

## **5. نمایش وضعیت Focus با CSS**

یکی از مهم‌ترین اصول Keyboard Accessibility این است که کاربر همیشه بتواند تشخیص دهد کدام عنصر در حال حاضر Focus دارد.

اگر کاربر با صفحه‌کلید بین عناصر حرکت کند، باید یک نشانه بصری مشخص برای عنصر انتخاب‌شده وجود داشته باشد.

به این نشانه **Focus Indicator** گفته می‌شود.

### **5.1. ویژگی outline**

ویژگی CSS به نام `outline` برای نمایش یک کادر در اطراف عنصر استفاده می‌شود.

مثال:

```
<button type="button">Save</button>
```

```
button:focus {
    outline: 3px solid blue;
    outline-offset: 3px;
}
```

در این مثال، زمانی که دکمه Focus دریافت کند، یک کادر آبی اطراف آن نمایش داده می‌شود.

ویژگی‌های استفاده‌شده:

|ویژگی|کاربرد|
|---|---|
|`outline`|تعیین نوع، ضخامت و رنگ کادر Focus|
|`outline-offset`|تعیین فاصله کادر از عنصر|

### **5.2. تفاوت outline و border**

هر دو ویژگی می‌توانند کادری اطراف عنصر ایجاد کنند، اما تفاوت‌هایی دارند.

|ویژگی|outline|border|
|---|---|---|
|محل نمایش|خارج از محدوده Border|در محدوده کادر عنصر|
|اشغال فضا در Layout|خیر|بله|
|قابلیت فاصله‌گذاری|با `outline-offset`|با ویژگی‌های دیگر مانند `margin`|
|کاربرد رایج|نمایش Focus|طراحی ظاهری عنصر|

مثال:

```
button {
    border: 1px solid gray;
}

button:focus {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

### **5.3. چرا نباید Focus را حذف کنیم؟**

کد زیر یک اشتباه رایج است:

```
button:focus {
    outline: none;
}
```

این کد نشانه پیش‌فرض Focus را حذف می‌کند.

در نتیجه، کاربرانی که با صفحه‌کلید کار می‌کنند ممکن است متوجه نشوند کدام دکمه انتخاب شده است.

روش مناسب‌تر:

```
button:focus {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

اگر طراحی خاصی برای Focus در نظر دارید، می‌توانید ظاهر پیش‌فرض را با یک طراحی واضح و قابل مشاهده جایگزین کنید.

### **5.4. استفاده از شبه‌کلاس focus-visible**

شبه‌کلاس `:focus-visible` برای نمایش Focus Indicator در شرایطی استفاده می‌شود که مرورگر تشخیص دهد نمایش نشانگر Focus برای کاربر مناسب است.

این شبه‌کلاس معمولاً هنگام پیمایش با صفحه‌کلید، نشانگر Focus را نمایش می‌دهد؛ اما ممکن است هنگام کلیک با ماوس آن را نمایش ندهد.

مثال:

```
<button type="button">Save</button>

<a href="/about">About Us</a>
```

```
button:focus-visible,
a:focus-visible {
    outline: 3px solid #1a73e8;
    outline-offset: 3px;
}
```

مزایای `:focus-visible`:

- نمایش واضح Focus هنگام استفاده از صفحه‌کلید
    
- جلوگیری از نمایش غیرضروری نشانگر در برخی تعاملات با ماوس
    
- امکان طراحی تجربه کاربری مناسب‌تر
    
- حفظ دسترس‌پذیری صفحه
    

**نکته:** استفاده از `:focus-visible` به معنای حذف کامل استایل `:focus` بدون بررسی رفتار مرورگر نیست. باید مطمئن شوید که در تمام روش‌های تعامل، نشانگر Focus مناسبی وجود دارد.

### **5.5. طراحی Focus برای تمام عناصر تعاملی**

بهتر است Focus Indicator فقط برای دکمه‌ها طراحی نشود؛ بلکه تمام عناصر تعاملی مهم را پوشش دهد.

```
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<form>
    <label for="username">Username:</label>
    <input type="text" id="username">

    <button type="submit">Submit</button>
</form>
```

```
a:focus-visible,
input:focus-visible,
button:focus-visible {
    outline: 3px solid #e67e22;
    outline-offset: 3px;
}
```

## **6. رعایت ترتیب منطقی Focus**

یکی دیگر از اصول مهم Keyboard Accessibility، رعایت ترتیب منطقی پیمایش عناصر است.

زمانی که کاربر چند بار کلید `Tab` را فشار می‌دهد، باید عناصر را به ترتیبی انتخاب کند که با ساختار و جریان محتوای صفحه هماهنگ باشد.

این ترتیب را **Tab Order** می‌نامیم.

### **6.1. Tab Order چیست؟**

Tab Order ترتیب حرکت Focus بین عناصر قابل تمرکز صفحه است.

به صورت معمول، این ترتیب بر اساس ترتیب عناصر در ساختار HTML یا همان DOM تعیین می‌شود.

مثال:

```
<header>
    <a href="/">Home</a>
    <a href="/about">About</a>
</header>

<main>
    <h1>Contact Us</h1>

    <form>
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <button type="submit">Send</button>
    </form>
</main>
```

ترتیب معمول Focus:

1. لینک Home
    
2. لینک About
    
3. فیلد Your Name
    
4. فیلد Your Email
    
5. دکمه Send
    

این ترتیب با ساختار HTML هماهنگ است.

### **6.2. چرا ترتیب منطقی اهمیت دارد؟**

فرض کنید در یک فرم، ابتدا دکمه ارسال انتخاب شود و بعد کاربر به فیلدهای ورودی برسد.

این ترتیب برای کاربران گیج‌کننده خواهد بود.

ترتیب نامناسب:

```
<button type="submit">Submit</button>

<label for="name">Name:</label>
<input type="text" id="name">

<label for="email">Email:</label>
<input type="email" id="email">
```

ترتیب مناسب‌تر:

```
<form>
    <label for="name">Name:</label>
    <input type="text" id="name">

    <label for="email">Email:</label>
    <input type="email" id="email">

    <button type="submit">Submit</button>
</form>
```

در روش دوم، کاربر ابتدا اطلاعات را وارد می‌کند و سپس به دکمه ارسال می‌رسد.

### **6.3. ارتباط Tab Order با DOM**

مرورگر معمولاً ترتیب Focus را بر اساس ترتیب عناصر در DOM تعیین می‌کند.

بنابراین بهتر است کد HTML را مطابق ترتیب منطقی خواندن و استفاده از صفحه بنویسیم.

مثال:

```
<section>
    <h2>Personal Information</h2>

    <label for="firstName">First Name:</label>
    <input type="text" id="firstName">

    <label for="lastName">Last Name:</label>
    <input type="text" id="lastName">
</section>

<section>
    <h2>Contact Information</h2>

    <label for="email">Email:</label>
    <input type="email" id="email">
</section>
```

در این ساختار، ترتیب پیمایش با ترتیب محتوای صفحه هماهنگ است.

### **6.4. تأثیر CSS بر ترتیب ظاهری و ترتیب Focus**

گاهی با استفاده از CSS، عناصر را در صفحه جابه‌جا می‌کنیم.

برای مثال:

```
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

یا:

```
.container {
    display: grid;
    grid-template-areas:
        "content sidebar";
}
```

ممکن است ترتیب بصری عناصر با ترتیب آن‌ها در DOM متفاوت شود.

این موضوع می‌تواند باعث شود کاربر با صفحه‌کلید ترتیب متفاوتی از آنچه می‌بیند تجربه کند.

**نکته مهم:** از CSS برای ایجاد تفاوت‌های شدید بین ترتیب بصری و ترتیب DOM استفاده نکنید. ساختار HTML باید تا حد امکان با ترتیب طبیعی خواندن و پیمایش صفحه هماهنگ باشد.

## **7. استفاده صحیح از عناصر تعاملی HTML**

یکی از بهترین روش‌ها برای ایجاد Keyboard Accessibility، استفاده از عناصر استاندارد و معنایی HTML است.

این عناصر رفتارهای پیش‌فرض و سازگار با صفحه‌کلید دارند.

### **7.1. استفاده از Button به جای Div**

روش نامناسب:

```
<div onclick="alert('Saved!')">
    Save
</div>
```

مشکل این کد:

- `div` به صورت پیش‌فرض Focus نمی‌گیرد.
    
- با `Tab` قابل انتخاب نیست.
    
- رفتار استاندارد دکمه را ندارد.
    
- کاربران Screen Reader ممکن است آن را به عنوان دکمه تشخیص ندهند.
    

روش مناسب:

```
<button type="button" onclick="alert('Saved!')">
    Save
</button>
```

اکنون دکمه به صورت پیش‌فرض با صفحه‌کلید قابل دسترسی است.

### **7.2. استفاده از Link برای پیمایش**

اگر هدف انتقال کاربر به صفحه یا مقصد دیگری است، از `a` استفاده کنید.

روش مناسب:

```
<a href="/about">
    About Us
</a>
```

روش نامناسب:

```
<span onclick="location.href='/about'">
    About Us
</span>
```

عنصر `a` با ویژگی `href` به صورت پیش‌فرض با صفحه‌کلید قابل دسترسی است.

### **7.3. استفاده از Input و Label**

برای ورودی‌های فرم از عناصر استاندارد استفاده کنید.

```
<form>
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

در این مثال، کاربر می‌تواند با `Tab` بین فیلد و دکمه حرکت کند.

### **7.4. چه زمانی از tabindex استفاده نکنیم؟**

اگر برای قابل کلیک کردن یک عنصر مجبور شده‌اید به آن `tabindex="0"` اضافه کنید، بهتر است بررسی کنید که آیا باید از یک عنصر استاندارد مانند `button` استفاده کنید یا خیر.

مثال:

```
<div tabindex="0" onclick="alert('Hello')">
    Click Me
</div>
```

روش بهتر:

```
<button type="button" onclick="alert('Hello')">
    Click Me
</button>
```

این روش ساده‌تر است و رفتارهای استاندارد بیشتری را در اختیار کاربر قرار می‌دهد.

## **8. مدیریت Focus در رابط‌های کاربری پویا**

در وب‌سایت‌های مدرن، محتوای صفحه ممکن است بدون بارگذاری مجدد تغییر کند.

برای مثال:

- یک پنجره Dialog باز شود.
    
- یک فرم خطا نمایش دهد.
    
- یک منو باز شود.
    
- محتوای جدید به صفحه اضافه شود.
    
- کاربر به بخش دیگری از صفحه منتقل شود.
    

در این شرایط، مدیریت صحیح Focus اهمیت زیادی دارد.

### **8.1. انتقال Focus به عنصر جدید**

گاهی پس از انجام یک عملیات، لازم است Focus به یک عنصر مشخص منتقل شود.

برای این کار از متد `focus()` در JavaScript استفاده می‌کنیم.

مثال:

```
<h2 id="successMessage" tabindex="-1">
    Your account has been created.
</h2>

<button
    type="button"
    onclick="document.getElementById('successMessage').focus()"
>
    Show Result
</button>
```

در این مثال، پس از کلیک روی دکمه، Focus به عنوان پیام موفقیت منتقل می‌شود.

### **8.2. انتقال Focus به اولین فیلد نامعتبر**

در فرم‌های طولانی، اگر کاربر اطلاعات اشتباهی وارد کند، بهتر است Focus به اولین فیلد نامعتبر منتقل شود.

```
<form id="registerForm">

    <label for="username">Username:</label>
    <input type="text" id="username" required>

    <label for="email">Email:</label>
    <input type="email" id="email" required>

    <button type="submit">Register</button>

</form>

<script>
    const form = document.getElementById("registerForm");

    form.addEventListener("submit", function (event) {
        const firstInvalidField =
            form.querySelector(":invalid");

        if (firstInvalidField) {
            event.preventDefault();
            firstInvalidField.focus();
        }
    });
</script>
```

در این مثال:

- اعتبار فیلدهای فرم بررسی می‌شود.
    
- اولین فیلد نامعتبر پیدا می‌شود.
    
- ارسال فرم متوقف می‌شود.
    
- Focus به فیلد نامعتبر منتقل می‌شود.
    

### **8.3. بازگرداندن Focus پس از بستن Dialog**

فرض کنید کاربر یک Dialog را از طریق دکمه‌ای باز می‌کند.

پس از بستن Dialog، بهتر است Focus به همان دکمه‌ای برگردد که Dialog را باز کرده بود.

این کار باعث می‌شود کاربر موقعیت خود را در صفحه از دست ندهد.

مثال:

```
<button id="openDialog" type="button">
    Open Dialog
</button>

<dialog id="myDialog">
    <h2>Information</h2>

    <p>This is a dialog window.</p>

    <button id="closeDialog" type="button">
        Close
    </button>
</dialog>

<script>
    const openButton = document.getElementById("openDialog");
    const closeButton = document.getElementById("closeDialog");
    const dialog = document.getElementById("myDialog");

    openButton.addEventListener("click", function () {
        dialog.showModal();
    });

    closeButton.addEventListener("click", function () {
        dialog.close();
        openButton.focus();
    });
</script>
```

در این مثال، پس از بسته شدن Dialog، Focus به دکمه Open Dialog برمی‌گردد.

**نکته:** عنصر استاندارد `dialog` هنگام استفاده از `showModal()` بسیاری از رفتارهای موردنیاز پنجره محاوره‌ای را مدیریت می‌کند؛ با این حال باید رفتار Focus و صفحه‌کلید را در مرورگرهای هدف آزمایش کرد.

## **9. تست Keyboard Accessibility**

برای اطمینان از دسترس‌پذیری صفحه، باید آن را بدون ماوس آزمایش کنیم.

این آزمایش یکی از ساده‌ترین و کاربردی‌ترین روش‌های بررسی Accessibility است.

### **9.1. روش انجام تست**

1. صفحه وب را در مرورگر باز کنید.
    
2. ماوس را کنار بگذارید.
    
3. کلید `Tab` را چند بار فشار دهید.
    
4. بررسی کنید آیا تمام عناصر تعاملی قابل دسترسی هستند.
    
5. با `Shift + Tab` به عناصر قبلی برگردید.
    
6. با `Enter` لینک‌ها را فعال کنید.
    
7. با `Space` دکمه‌ها را فعال کنید.
    
8. منوها و Dialogها را با کلیدهای مربوطه آزمایش کنید.
    
9. بررسی کنید آیا Focus Indicator همیشه قابل مشاهده است.
    
10. بررسی کنید آیا ترتیب حرکت Focus منطقی است.
    

### **9.2. چک‌لیست تست**

|مورد بررسی|سؤال|
|---|---|
|Tab Navigation|آیا تمام عناصر تعاملی با Tab قابل دسترسی هستند؟|
|Reverse Navigation|آیا با Shift + Tab می‌توان به عقب برگشت؟|
|Focus Indicator|آیا عنصر Focus شده قابل تشخیص است؟|
|Logical Order|آیا ترتیب Focus منطقی است؟|
|Button Activation|آیا دکمه‌ها با Enter یا Space فعال می‌شوند؟|
|Link Activation|آیا لینک‌ها با Enter فعال می‌شوند؟|
|Dialog|آیا می‌توان Dialog را با صفحه‌کلید کنترل کرد؟|
|Focus Management|آیا Focus پس از تغییر محتوا در جای مناسبی قرار می‌گیرد؟|
|Keyboard Trap|آیا کاربر در یک بخش گیر نمی‌افتد؟|

### **9.3. مفهوم Keyboard Trap**

**Keyboard Trap** زمانی اتفاق می‌افتد که کاربر با صفحه‌کلید وارد یک بخش شود، اما نتواند از آن خارج شود.

برای مثال، ممکن است کاربر وارد یک پنجره یا منوی تعاملی شود و نتواند با `Tab` یا `Escape` از آن خارج شود.

این مشکل مانع جدی دسترسی کاربران صفحه‌کلید است.

در یک رابط کاربری مناسب:

- کاربر باید بتواند به شکل منطقی بین عناصر حرکت کند.
    
- نباید در یک بخش بدون راه خروج گرفتار شود.
    
- در صورت نیاز باید امکان بستن یا خروج از بخش وجود داشته باشد.
    

البته بعضی کنترل‌ها مانند Dialogهای Modal به صورت عمدی Focus را در محدوده خود نگه می‌دارند؛ اما باید امکان خروج استاندارد از آن‌ها وجود داشته باشد.

## **10. اشتباهات رایج در Keyboard Accessibility**

|اشتباه|مشکل|راه‌حل|
|---|---|---|
|استفاده از `div` به جای `button`|عدم پشتیبانی پیش‌فرض از صفحه‌کلید|استفاده از `button`|
|حذف `outline`|نامشخص شدن عنصر Focus شده|طراحی Focus Indicator مناسب|
|استفاده بی‌دلیل از `tabindex` مثبت|به‌هم خوردن ترتیب پیمایش|استفاده از ترتیب طبیعی DOM|
|استفاده از `tabindex="0"` برای عناصر کلیک‌پذیر|شبیه‌سازی ناقص کنترل تعاملی|استفاده از عنصر استاندارد|
|ترتیب نامناسب عناصر HTML|پیمایش گیج‌کننده|رعایت ترتیب منطقی DOM|
|تفاوت شدید ترتیب بصری و DOM|ناهماهنگی بین مشاهده و پیمایش|هماهنگ کردن ساختار و ظاهر|
|مدیریت نکردن Focus پس از خطا|دشواری پیدا کردن محل مشکل|انتقال Focus به اولین ورودی نامعتبر|
|بازنگرداندن Focus پس از Dialog|از دست رفتن موقعیت کاربر|بازگرداندن Focus به عنصر بازکننده|
|ایجاد Keyboard Trap|گیر افتادن کاربر در یک بخش|فراهم کردن راه خروج استاندارد|

## **11. نکات کلیدی و مهم فصل**

- Keyboard Accessibility یعنی امکان استفاده از وب‌سایت بدون نیاز به ماوس.
    
- `Tab` برای حرکت به عنصر قابل تمرکز بعدی استفاده می‌شود.
    
- `Shift + Tab` برای حرکت به عنصر قبلی کاربرد دارد.
    
- `Enter` معمولاً لینک‌ها و برخی کنترل‌ها را فعال می‌کند.
    
- `Space` برای فعال‌سازی دکمه‌ها و برخی کنترل‌ها استفاده می‌شود.
    
- `Escape` معمولاً برای بستن Dialog و منوها کاربرد دارد.
    
- Focus نشان می‌دهد کدام عنصر در حال حاضر هدف تعامل صفحه‌کلید است.
    
- عناصر `button`، `a` دارای `href` و ورودی‌های فرم به صورت پیش‌فرض Focusable هستند.
    
- `tabindex="0"` عنصر را وارد ترتیب طبیعی پیمایش می‌کند.
    
- `tabindex="-1"` امکان Focus برنامه‌نویسی‌شده را فراهم می‌کند.
    
- از `tabindex` مثبت خودداری کنید.
    
- ویژگی CSS `outline` برای نمایش Focus Indicator کاربرد دارد.
    
- شبه‌کلاس `:focus-visible` برای نمایش نشانگر Focus در شرایط مناسب کاربرد دارد.
    
- هرگز Focus Indicator را بدون جایگزین مناسب حذف نکنید.
    
- Tab Order باید با ترتیب منطقی محتوای صفحه هماهنگ باشد.
    
- از عناصر معنایی HTML برای ایجاد کنترل‌های تعاملی استفاده کنید.
    
- با JavaScript می‌توان Focus را با متد `focus()` مدیریت کرد.
    
- پس از بستن Dialog بهتر است Focus به عنصر بازکننده برگردد.
    
- Keyboard Trap یکی از مشکلات جدی دسترس‌پذیری است.
    
- تست وب‌سایت بدون ماوس یکی از روش‌های مهم بررسی Keyboard Accessibility است.
    

## **12. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Keyboard Accessibility|دسترس‌پذیری صفحه‌کلید|
|Keyboard Navigation|پیمایش با صفحه‌کلید|
|Keyboard-only Navigation|پیمایش فقط با صفحه‌کلید|
|Focus|تمرکز یا انتخاب عنصر|
|Focusable Element|عنصر قابل تمرکز|
|Focus Indicator|نشانگر Focus|
|Tab Order|ترتیب پیمایش با Tab|
|DOM|مدل شیءگرای سند|
|tabindex|ویژگی تعیین قابلیت و ترتیب Focus|
|Programmatic Focus|Focus برنامه‌نویسی‌شده|
|`:focus`|شبه‌کلاس وضعیت Focus|
|`:focus-visible`|شبه‌کلاس نمایش Focus در شرایط مناسب|
|Outline|کادر بیرونی عنصر|
|Keyboard Trap|گیر افتادن در پیمایش صفحه‌کلید|
|Assistive Technology|فناوری کمکی|
|Interactive Element|عنصر تعاملی|
|Focus Management|مدیریت Focus|
|Dialog|پنجره محاوره‌ای|
|Modal|پنجره یا بخش تعاملی مسدودکننده|
|Semantic HTML|HTML معنایی|

## **13. تمرین‌های فصل**

### **تمرین 1: تشخیص عناصر Focusable**

کد زیر را بررسی کنید و مشخص کنید کدام عناصر به صورت پیش‌فرض با `Tab` قابل انتخاب هستند.

```
<a href="/home">Home</a>

<div>Content</div>

<button type="button">Save</button>

<span>Text</span>

<input type="text">

<textarea></textarea>
```

**پاسخ:**

عناصر زیر به صورت پیش‌فرض قابل Focus هستند:

- `a` دارای `href`
    
- `button`
    
- `input`
    
- `textarea`
    

عناصر `div` و `span` به صورت پیش‌فرض در ترتیب Tab قرار نمی‌گیرند.

### **تمرین 2: استفاده از tabindex="0"**

یک `div` بسازید که بتواند با کلید Tab Focus دریافت کند.

**پاسخ:**

```
<div tabindex="0">
    This element can receive keyboard focus.
</div>
```

### **تمرین 3: استفاده از tabindex="-1"**

یک Heading بسازید که با کلیک روی دکمه، Focus دریافت کند؛ اما در ترتیب طبیعی Tab قرار نداشته باشد.

**پاسخ:**

```
<h2 id="title" tabindex="-1">
    Important Information
</h2>

<button
    type="button"
    onclick="document.getElementById('title').focus()"
>
    Focus Heading
</button>
```

### **تمرین 4: طراحی Focus Indicator**

برای تمام دکمه‌ها و لینک‌های صفحه یک Focus Indicator مشخص طراحی کنید.

**پاسخ:**

```
button:focus-visible,
a:focus-visible {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

### **تمرین 5: اصلاح ترتیب Tab**

کد زیر را به شکلی اصلاح کنید که کاربر ابتدا نام و ایمیل را وارد کند و سپس دکمه ارسال را انتخاب کند.

```
<button type="submit">Submit</button>

<input type="text" id="name">

<input type="email" id="email">
```

**پاسخ:**

```
<form>
    <label for="name">Name:</label>
    <input type="text" id="name">

    <label for="email">Email:</label>
    <input type="email" id="email">

    <button type="submit">Submit</button>
</form>
```

### **تمرین 6: اصلاح عنصر تعاملی**

کد زیر را به شکلی بازنویسی کنید که با صفحه‌کلید نیز قابل استفاده باشد.

```
<div onclick="alert('Hello')">
    Click Me
</div>
```

**پاسخ:**

```
<button type="button" onclick="alert('Hello')">
    Click Me
</button>
```

### **تمرین 7: مدیریت Focus در فرم**

فرمی بسازید که اگر کاربر فیلدهای ضروری را خالی گذاشت، Focus به اولین فیلد نامعتبر منتقل شود.

**پاسخ:**

```
<form id="myForm">

    <label for="name">Name:</label>
    <input type="text" id="name" required>

    <label for="email">Email:</label>
    <input type="email" id="email" required>

    <button type="submit">Submit</button>

</form>

<script>
    const form = document.getElementById("myForm");

    form.addEventListener("submit", function (event) {
        const invalidField = form.querySelector(":invalid");

        if (invalidField) {
            event.preventDefault();
            invalidField.focus();
        }
    });
</script>
```

## **14. Mini Project: ساخت فرم دسترس‌پذیر با صفحه‌کلید**

در این پروژه یک فرم تماس ایجاد می‌کنیم که تمام بخش‌های اصلی آن با صفحه‌کلید قابل استفاده باشند.

### **امکانات پروژه**

- استفاده از Semantic HTML
    
- پیمایش عناصر با `Tab`
    
- بازگشت به عناصر قبلی با `Shift + Tab`
    
- نمایش Focus Indicator
    
- ترتیب منطقی عناصر
    
- اعتبارسنجی ورودی‌ها
    
- انتقال Focus به اولین فیلد نامعتبر
    
- نمایش پیام وضعیت
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>Keyboard Accessible Contact Form</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 650px;
            margin: 40px auto;
            padding: 20px;
            line-height: 1.6;
            color: #222;
            background-color: #fff;
        }

        form {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        label {
            font-weight: bold;
        }

        input,
        textarea {
            width: 100%;
            padding: 10px;
            box-sizing: border-box;
            border: 1px solid #777;
            border-radius: 4px;
        }

        button {
            width: fit-content;
            padding: 10px 20px;
            cursor: pointer;
        }

        a:focus-visible,
        input:focus-visible,
        textarea:focus-visible,
        button:focus-visible {
            outline: 3px solid #1a73e8;
            outline-offset: 3px;
        }

        .error {
            color: #b00020;
        }

        .success {
            color: #146c2e;
        }
    </style>
</head>

<body>

    <header>
        <h1>Contact Us</h1>

        <nav aria-label="Main Navigation">
            <a href="/">Home</a>
            <a href="/about">About</a>
        </nav>
    </header>

    <main>

        <section>

            <h2>Send a Message</h2>

            <p>
                Complete the form below to contact us.
            </p>

            <form id="contactForm">

                <label for="name">
                    Your Name:
                </label>

                <input
                    type="text"
                    id="name"
                    name="name"
                    required
                >

                <label for="email">
                    Your Email:
                </label>

                <input
                    type="email"
                    id="email"
                    name="email"
                    required
                >

                <label for="message">
                    Your Message:
                </label>

                <textarea
                    id="message"
                    name="message"
                    rows="5"
                    required
                ></textarea>

                <button type="submit">
                    Send Message
                </button>

                <p
                    id="status"
                    aria-live="polite"
                ></p>

            </form>

        </section>

    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

    <script>
        const form = document.getElementById("contactForm");
        const status = document.getElementById("status");

        form.addEventListener("submit", function (event) {
            event.preventDefault();

            const invalidField = form.querySelector(":invalid");

            if (invalidField) {
                status.textContent =
                    "Please complete all required fields correctly.";

                invalidField.focus();
                return;
            }

            status.textContent =
                "Your message has been submitted successfully.";

            form.reset();
        });
    </script>

</body>

</html>
```

### **بررسی پروژه**

|ویژگی|پیاده‌سازی|
|---|---|
|Keyboard Navigation|استفاده از Tab و Shift + Tab|
|Focus Indicator|استفاده از `:focus-visible`|
|Semantic HTML|استفاده از `header`، `nav`، `main` و `form`|
|Form Labels|استفاده از `label`|
|Validation|استفاده از ویژگی `required` و `:invalid`|
|Focus Management|انتقال Focus به اولین فیلد نامعتبر|
|Live Status|استفاده از `aria-live="polite"`|
|Logical Order|رعایت ترتیب منطقی عناصر HTML|

## **15. سوالات ارزیابی فصل**

1. Keyboard Accessibility چیست؟
    
2. چرا پشتیبانی از صفحه‌کلید در وب‌سایت‌ها اهمیت دارد؟
    
3. Keyboard-only Navigation به چه معناست؟
    
4. کلید `Tab` چه کاربردی دارد؟
    
5. تفاوت `Tab` و `Shift + Tab` چیست؟
    
6. کلید `Enter` معمولاً چه کاربردی دارد؟
    
7. کلید `Space` برای چه کنترل‌هایی استفاده می‌شود؟
    
8. کلید `Escape` چه کاربردی دارد؟
    
9. Focus در HTML چیست؟
    
10. تفاوت Focusable و Interactive چیست؟
    
11. کدام عناصر HTML به صورت پیش‌فرض قابل Focus هستند؟
    
12. آیا `div` معمولی با Tab قابل انتخاب است؟
    
13. ویژگی `tabindex` چه کاربردی دارد؟
    
14. تفاوت `tabindex="0"` و `tabindex="-1"` چیست؟
    
15. چرا استفاده از `tabindex` مثبت توصیه نمی‌شود؟
    
16. Focus Indicator چیست؟
    
17. ویژگی CSS `outline` چه کاربردی دارد؟
    
18. تفاوت `outline` و `border` چیست؟
    
19. شبه‌کلاس `:focus-visible` چه کاربردی دارد؟
    
20. چرا نباید Focus Indicator را بدون جایگزین حذف کنیم؟
    
21. Tab Order چیست؟
    
22. ترتیب Focus معمولاً از چه چیزی پیروی می‌کند؟
    
23. چرا ترتیب DOM باید منطقی باشد؟
    
24. تفاوت ترتیب بصری و ترتیب DOM چه مشکلاتی ایجاد می‌کند؟
    
25. چرا استفاده از `button` بهتر از `div` برای ساخت کنترل تعاملی است؟
    
26. متد JavaScript به نام `focus()` چه کاربردی دارد؟
    
27. چرا پس از بستن Dialog بهتر است Focus به عنصر بازکننده برگردد؟
    
28. Keyboard Trap چیست؟
    
29. چگونه می‌توان Keyboard Accessibility یک صفحه را آزمایش کرد؟
    
30. چرا تست وب‌سایت بدون استفاده از ماوس اهمیت دارد؟
    

## **16. جمع‌بندی نهایی**

در این فصل با مفهوم Keyboard Accessibility و روش‌های ایجاد تجربه کاربری مناسب برای افرادی که از صفحه‌کلید استفاده می‌کنند آشنا شدیم.

مهم‌ترین مباحث:

- پیمایش صفحه با `Tab` و `Shift + Tab`
    
- فعال‌سازی عناصر با `Enter` و `Space`
    
- استفاده از کلید `Escape` برای خروج از برخی بخش‌ها
    
- مفهوم Focus و Focusable Elements
    
- استفاده صحیح از ویژگی `tabindex`
    
- طراحی Focus Indicator با CSS
    
- استفاده از `:focus-visible`
    
- رعایت ترتیب منطقی Tab Order
    
- اولویت دادن به عناصر استاندارد HTML
    
- مدیریت Focus با JavaScript
    
- جلوگیری از Keyboard Trap
    
- آزمایش وب‌سایت بدون ماوس
    

**اصل مهم این فصل:** تمام امکانات اصلی یک وب‌سایت باید بدون نیاز به ماوس قابل استفاده باشند و کاربر همیشه باید بداند در کدام بخش صفحه قرار دارد.

---