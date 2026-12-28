# **فصل 4: HTML Popover API**

## **1. مقدمه**

یکی از قابلیت‌های کاربردی HTML5، امکان ایجاد پنجره‌های شناور (Popover) است.

**Popover API** یک قابلیت داخلی HTML است که به ما اجازه می‌دهد بدون نوشتن JavaScript، عناصر شناوری مانند منوها، راهنماها، پیام‌های کوتاه و کادرهای اطلاعاتی ایجاد کنیم.

Popover معمولاً روی محتوای صفحه نمایش داده می‌شود، بدون اینکه ساختار اصلی صفحه را به‌هم بزند.

کاربردهای رایج:

- نمایش راهنمای کوتاه برای کاربران
    
- نمایش اطلاعات تکمیلی
    
- ساخت منوهای شناور
    
- نمایش پیام‌های اطلاع‌رسانی
    
- نمایش توضیحات مربوط به یک گزینه
    
- ساخت Tooltipهای ساده
    

### **مزایای Popover API**

قبل از معرفی این قابلیت، توسعه‌دهندگان برای ساخت پنجره‌های شناور باید با JavaScript موارد زیر را مدیریت می‌کردند:

- نمایش و مخفی کردن عنصر
    
- قرار دادن عنصر در بالاترین لایه صفحه
    
- بستن پنجره با کلیک خارج از آن
    
- بستن پنجره با فشردن کلید `Escape`
    

اما Popover API بسیاری از این رفتارها را به‌صورت داخلی توسط مرورگر مدیریت می‌کند.

## **2. ساخت اولین Popover**

برای ساخت یک Popover ساده به 2 ویژگی اصلی نیاز داریم:

- `popover`
    
- `popovertarget`
    

### **2.1. ویژگی popover**

ویژگی `popover` یک عنصر HTML را به یک Popover تبدیل می‌کند.

وقتی این ویژگی را به یک عنصر اضافه می‌کنیم، آن عنصر به‌صورت پیش‌فرض مخفی می‌شود و تا زمانی که فعال نشود نمایش داده نخواهد شد.

Syntax:

```
<div popover>
    This is a popover.
</div>
```

مثال:

```
<div id="myPopover" popover>
    Welcome to my website!
</div>
```

در این مثال:

- `div` عنصر اصلی Popover است.
    
- ویژگی `popover` آن را به یک پنجره شناور تبدیل می‌کند.
    
- `id` برای اتصال یک دکمه به این عنصر استفاده می‌شود.
    

### **2.2. ویژگی popovertarget**

ویژگی `popovertarget` مشخص می‌کند که یک دکمه باید کدام Popover را کنترل کند.

مقدار این ویژگی باید با `id` عنصر Popover یکسان باشد.

Syntax:

```
<button popovertarget="popoverId">
    Show Popover
</button>
```

مثال کامل:

```
<button popovertarget="myPopover">
    Show Information
</button>

<div id="myPopover" popover>
    Welcome to my website!
</div>
```

با کلیک روی دکمه، Popover نمایش داده می‌شود.

با کلیک دوباره روی دکمه، Popover بسته می‌شود؛ زیرا رفتار پیش‌فرض این دکمه Toggle است.

### **بررسی عملکرد**

|ویژگی|کاربرد|
|---|---|
|`popover`|تبدیل عنصر به Popover|
|`id`|مشخص کردن شناسه Popover|
|`popovertarget`|اتصال دکمه به Popover|

**نکته:** مقدار `popovertarget` باید دقیقاً با شناسه Popover مطابقت داشته باشد.

## **3. انواع Popover**

Popover API دو نوع اصلی دارد:

1. Auto Popover
    
2. Manual Popover
    

### **3.1. Auto Popover**

حالت پیش‌فرض

وقتی از ویژگی `popover` بدون مقدار استفاده می‌کنیم، رفتار آن معادل `popover="auto"` است.

مثال:

```
<button popovertarget="tip">
    Show Tip
</button>

<div id="tip" popover>
    This is an automatic popover.
</div>
```

در این حالت:

- با کلیک روی دکمه، Popover باز می‌شود.
    
- با کلیک خارج از Popover، بسته می‌شود.
    
- با فشردن کلید `Escape` بسته می‌شود.
    
- باز کردن یک Auto Popover دیگر، Auto Popover قبلی را می‌بندد.
    

می‌توانیم مقدار `auto` را نیز به‌صورت صریح بنویسیم:

```
<div id="tip" popover="auto">
    This is an automatic popover.
</div>
```

### **3.2. Manual Popover**

کنترل دستی

در این حالت، Popover به‌صورت خودکار با کلیک خارج از آن بسته نمی‌شود.

برای ساخت آن از مقدار `manual` استفاده می‌کنیم.

Syntax:

```
<div popover="manual">
    Content
</div>
```

مثال:

```
<button popovertarget="notification">
    Show Notification
</button>

<div id="notification" popover="manual">
    Your changes have been saved.
</div>
```

در این حالت:

- Popover با کلیک روی دکمه نمایش داده می‌شود.
    
- کلیک خارج از آن باعث بسته شدن خودکار نمی‌شود.
    
- برای بستن آن باید از یک روش کنترلی مانند دکمه Hide استفاده کنیم.
    

مثال:

```
<button
    popovertarget="notification"
    popovertargetaction="show"
>
    Show Notification
</button>

<div id="notification" popover="manual">
    <p>Your changes have been saved.</p>

    <button
        popovertarget="notification"
        popovertargetaction="hide"
    >
        Close
    </button>
</div>
```

### **3.3. مقایسه Auto و Manual**

|ویژگی|Auto|Manual|
|---|---|---|
|نمایش با دکمه|بله|بله|
|بسته شدن با کلیک خارج|بله|خیر|
|بسته شدن با Escape|بله|خیر|
|بسته شدن با باز شدن Auto دیگر|بله|خیر|
|نیاز به کنترل دستی|کمتر|بیشتر|
|کاربرد|منو، راهنما و اطلاعات|اعلان‌ها و پیام‌ها|

**نکته مهم:** در حالت Manual، برای بستن Popover باید یک روش مشخص مانند دکمه Close در اختیار کاربر قرار دهیم.

## **4. ویژگی popovertargetaction**

ویژگی `popovertargetaction` مشخص می‌کند دکمه متصل به Popover چه عملیاتی انجام دهد.

این ویژگی 3 مقدار اصلی دارد:

|مقدار|عملکرد|
|---|---|
|`toggle`|تغییر وضعیت بین باز و بسته|
|`show`|نمایش Popover|
|`hide`|مخفی کردن Popover|

### **4.1. مقدار toggle**

مقدار پیش‌فرض `popovertargetaction` برابر `toggle` است.

یعنی اگر Popover بسته باشد، باز می‌شود و اگر باز باشد، بسته می‌شود.

مثال:

```
<button
    popovertarget="myPopover"
    popovertargetaction="toggle"
>
    Toggle Popover
</button>

<div id="myPopover" popover>
    Popover Content
</div>
```

می‌توانیم مقدار `toggle` را نیز حذف کنیم:

```
<button popovertarget="myPopover">
    Toggle Popover
</button>
```

### **4.2. مقدار show**

برای باز کردن Popover بدون تغییر وضعیت آن از `show` استفاده می‌کنیم.

مثال:

```
<button
    popovertarget="myPopover"
    popovertargetaction="show"
>
    Show
</button>

<div id="myPopover" popover>
    This popover will be shown.
</div>
```

اگر Popover از قبل باز باشد، کلیک روی دکمه آن را نمی‌بندد.

### **4.3. مقدار hide**

برای بستن Popover از `hide` استفاده می‌کنیم.

مثال:

```
<button
    popovertarget="myPopover"
    popovertargetaction="hide"
>
    Hide
</button>

<div id="myPopover" popover>
    This popover can be hidden.
</div>
```

### **4.4. استفاده از چند دکمه برای کنترل یک Popover**

می‌توانیم چند دکمه مختلف را به یک Popover متصل کنیم.

```
<button
    popovertarget="info"
    popovertargetaction="show"
>
    Show
</button>

<button
    popovertarget="info"
    popovertargetaction="hide"
>
    Hide
</button>

<div id="info" popover>
    This is an information box.
</div>
```

در این مثال:

- دکمه اول Popover را نمایش می‌دهد.
    
- دکمه دوم آن را مخفی می‌کند.
    

## **5. استایل‌دهی Popover با CSS**

Popoverها مانند سایر عناصر HTML قابلیت استایل‌دهی با CSS را دارند.

می‌توانیم موارد زیر را تغییر دهیم:

- رنگ پس‌زمینه
    
- رنگ متن
    
- اندازه
    
- فاصله داخلی
    
- حاشیه
    
- گوشه‌های گرد
    
- سایه
    
- موقعیت نمایش
    

مثال:

```
<button popovertarget="myPopover">
    Show Popover
</button>

<div id="myPopover" popover>
    <h3>Welcome!</h3>
    <p>This is a styled popover.</p>
</div>

<style>
    [popover] {
        padding: 20px;
        border: 1px solid #ccc;
        border-radius: 10px;
        background-color: white;
        color: black;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        max-width: 300px;
    }
</style>
```

### **5.1. انتخاب Popover با Attribute Selector**

می‌توانیم تمام عناصر دارای ویژگی `popover` را انتخاب کنیم.

```
[popover] {
    padding: 20px;
    border-radius: 8px;
}
```

یا فقط Popoverهای مشخصی را استایل‌دهی کنیم:

```
#myPopover {
    background-color: lightblue;
    color: black;
}
```

### **5.2. استایل‌دهی پس‌زمینه با ::backdrop**

یکی از قابلیت‌های مهم Popover API استفاده از Pseudo-element به نام `::backdrop` است.

این Pseudo-element برای استایل‌دهی لایه‌ای استفاده می‌شود که پشت Popover نمایش داده می‌شود.

مثال:

```
[popover]::backdrop {
    background: rgba(0, 0, 0, 0.3);
}
```

در این مثال، یک لایه نیمه‌شفاف در پشت Popover نمایش داده می‌شود.

**نکته مهم:** برخلاف Modal Dialog، استفاده از `::backdrop` در Popover باعث نمی‌شود محتوای صفحه به‌صورت خودکار غیرقابل تعامل شود. Popover معمولی همچنان یک رابط غیرمسدودکننده است.

### **5.3. تفاوت Popover و Backdrop**

|مفهوم|توضیح|
|---|---|
|Popover|پنجره شناور اصلی|
|`::backdrop`|لایه نمایشی پشت Popover|
|CSS|ابزار استایل‌دهی هر دو|

### **5.4. استایل‌دهی وضعیت باز Popover**

برای انتخاب Popover در حالت باز می‌توانیم از Pseudo-class به نام `:popover-open` استفاده کنیم.

مثال:

```
[popover]:popover-open {
    border: 2px solid blue;
    background-color: lightyellow;
}
```

این Selector فقط زمانی روی عنصر اعمال می‌شود که Popover باز باشد.

## **6. Popover و ویژگی‌های مرتبط با لایه نمایش**

Popoverها در یک لایه ویژه به نام **Top Layer** نمایش داده می‌شوند.

Top Layer لایه‌ای از مرورگر است که برای نمایش برخی عناصر ویژه بالاتر از محتوای عادی صفحه استفاده می‌شود.

مزیت این قابلیت این است که معمولاً لازم نیست برای نمایش Popover با مشکلات پیچیده `z-index` مقابله کنیم.

مثال:

```
<button popovertarget="menu">
    Open Menu
</button>

<div id="menu" popover>
    <p>Home</p>
    <p>About</p>
    <p>Contact</p>
</div>
```

حتی اگر بخش‌های دیگر صفحه دارای `z-index` بالایی باشند، Popover در Top Layer نمایش داده می‌شود.

**نکته:** مقدار `z-index` معمولی نمی‌تواند یک عنصر عادی را به Top Layer منتقل کند. این لایه توسط قابلیت‌های مخصوص مرورگر مدیریت می‌شود.

## **7. تفاوت Popover و Dialog**

هر دو قابلیت Popover و Dialog می‌توانند محتوایی را روی صفحه نمایش دهند؛ اما هدف استفاده از آن‌ها متفاوت است.

### **7.1. Popover**

برای نمایش محتوای سبک و غیرمسدودکننده استفاده می‌شود.

مثال:

- منوی کوچک
    
- راهنما
    
- توضیحات
    
- پیام اطلاع‌رسانی
    
- اطلاعات تکمیلی
    

کاربر می‌تواند در زمان باز بودن Popover همچنان با بخش‌های دیگر صفحه تعامل داشته باشد.

### **7.2. Dialog**

عنصر `<dialog>` برای ساخت پنجره‌های محاوره‌ای استفاده می‌شود.

Dialog می‌تواند به‌صورت Modal یا Non-modal نمایش داده شود.

در حالت Modal، کاربر باید قبل از ادامه کار با صفحه، با پنجره تعامل کند.

مثال:

```
<dialog id="myDialog">
    <h2>Confirm Action</h2>

    <p>Are you sure you want to continue?</p>

    <form method="dialog">
        <button>Close</button>
    </form>
</dialog>

<button onclick="document.getElementById('myDialog').showModal()">
    Open Dialog
</button>
```

### **7.3. مقایسه Popover و Dialog**

|ویژگی|Popover|Dialog Modal|
|---|---|---|
|هدف|نمایش اطلاعات سبک|تعامل ضروری با کاربر|
|مسدود کردن صفحه|خیر|بله|
|تعامل با محتوای پشت|امکان‌پذیر|محدود می‌شود|
|نیاز به JavaScript|برای موارد ساده خیر|معمولاً برای باز کردن Modal بله|
|کاربرد|منو و راهنما|تأیید حذف و ورود اطلاعات|

**مثال کاربردی:**

اگر بخواهیم توضیح کوتاهی درباره یک گزینه نمایش دهیم، Popover انتخاب مناسبی است.

اما اگر بخواهیم قبل از حذف یک حساب کاربری از کاربر تأیید بگیریم، استفاده از Modal Dialog مناسب‌تر است.

## **8. استفاده از Popover در منوها**

یکی از کاربردهای رایج Popover ساخت منوهای شناور است.

مثال:

```
<button popovertarget="userMenu">
    User Menu
</button>

<div id="userMenu" popover>
    <nav>
        <a href="#profile">Profile</a>
        <br>
        <a href="#settings">Settings</a>
        <br>
        <a href="#logout">Logout</a>
    </nav>
</div>

<style>
    #userMenu {
        padding: 15px;
        border: 1px solid #ccc;
        border-radius: 8px;
    }

    #userMenu a {
        display: block;
        padding: 8px;
        color: black;
        text-decoration: none;
    }

    #userMenu a:hover {
        background-color: #eee;
    }
</style>
```

در این مثال، با کلیک روی دکمه User Menu، منوی شناور نمایش داده می‌شود.

## **9. استفاده از Popover برای نمایش Tooltip**

Popover می‌تواند برای نمایش توضیحات کوتاه نیز استفاده شود.

مثال:

```
<button popovertarget="help">
    ?
</button>

<div id="help" popover>
    Enter your email address here.
</div>
```

با کلیک روی دکمه علامت سؤال، توضیحات نمایش داده می‌شوند.

نکته: Popover یک Tooltip واقعی از نظر الگوی استاندارد تعامل نیست. برای Tooltipهایی که با Hover یا Focus ظاهر می‌شوند، باید رفتار مناسب صفحه‌کلید، ماوس و فناوری‌های کمکی را نیز طراحی کنیم.

## **10. مدیریت Popover با JavaScript**

اگرچه برای ساخت Popoverهای ساده نیازی به JavaScript نداریم، اما در برنامه‌های پیشرفته می‌توانیم از JavaScript برای کنترل آن‌ها استفاده کنیم.

### **10.1. متد showPopover()**

این متد برای نمایش Popover استفاده می‌شود.

Syntax:

```
element.showPopover();
```

مثال:

```
<button onclick="openPopover()">
    Show Popover
</button>

<div id="myPopover" popover>
    Hello from Popover!
</div>

<script>
    function openPopover() {
        document.getElementById("myPopover").showPopover();
    }
</script>
```

### **10.2. متد hidePopover()**

این متد برای مخفی کردن Popover استفاده می‌شود.

Syntax:

```
element.hidePopover();
```

مثال:

```
<button onclick="closePopover()">
    Hide Popover
</button>

<div id="myPopover" popover>
    Hello from Popover!
</div>

<script>
    function closePopover() {
        document.getElementById("myPopover").hidePopover();
    }
</script>
```

### **10.3. متد togglePopover()**

این متد وضعیت Popover را تغییر می‌دهد.

اگر Popover بسته باشد، آن را باز می‌کند و اگر باز باشد، آن را می‌بندد.

Syntax:

```
element.togglePopover();
```

مثال:

```
<button onclick="toggleMyPopover()">
    Toggle Popover
</button>

<div id="myPopover" popover>
    Toggle Example
</div>

<script>
    function toggleMyPopover() {
        document.getElementById("myPopover").togglePopover();
    }
</script>
```

### **10.4. بررسی وضعیت Popover**

برای بررسی اینکه Popover باز است یا خیر، می‌توانیم از ویژگی `:popover-open` در CSS یا متد `matches()` در JavaScript استفاده کنیم.

مثال:

```
const popover = document.getElementById("myPopover");

if (popover.matches(":popover-open")) {
    console.log("Popover is open.");
} else {
    console.log("Popover is closed.");
}
```

### **10.5. متد togglePopover با تنظیمات**

متد `togglePopover()` می‌تواند یک مقدار Boolean دریافت کند.

```
popover.togglePopover(true);
```

در این حالت Popover باز می‌شود.

```
popover.togglePopover(false);
```

در این حالت Popover بسته می‌شود.

این روش زمانی مفید است که بخواهیم وضعیت Popover را به‌صورت مشخص تنظیم کنیم، نه اینکه فقط آن را Toggle کنیم.

## **11. رویدادهای Popover**

Popover API رویدادهایی دارد که هنگام تغییر وضعیت آن اجرا می‌شوند.

دو رویداد مهم عبارت‌اند از:

|Event|توضیح|
|---|---|
|`beforetoggle`|قبل از تغییر وضعیت Popover|
|`toggle`|پس از تغییر وضعیت Popover|

### **11.1. رویداد beforetoggle**

این رویداد قبل از باز یا بسته شدن Popover اجرا می‌شود.

مثال:

```
<button popovertarget="myPopover">
    Open Popover
</button>

<div id="myPopover" popover>
    Popover Content
</div>

<script>
    const popover = document.getElementById("myPopover");

    popover.addEventListener("beforetoggle", function(event) {
        console.log("Popover is about to change.");

        console.log("Old State:", event.oldState);

        console.log("New State:", event.newState);
    });
</script>
```

مقادیر مهم:

- `event.oldState`: وضعیت قبلی Popover
    
- `event.newState`: وضعیت جدید Popover
    

مقادیر این وضعیت‌ها عبارت‌اند از:

- `open`
    
- `closed`
    

### **11.2. رویداد toggle**

این رویداد بعد از تغییر وضعیت Popover اجرا می‌شود.

مثال:

```
const popover = document.getElementById("myPopover");

popover.addEventListener("toggle", function(event) {
    console.log("Popover state changed.");

    console.log(event.newState);
});
```

این رویداد برای کارهایی مانند ثبت وضعیت باز و بسته شدن Popover یا به‌روزرسانی بخش‌های دیگر رابط کاربری کاربرد دارد.

**نکته:** رویداد `toggle` ممکن است در شرایطی که چند تغییر وضعیت بسیار سریع اتفاق می‌افتند، به‌صورت ادغام‌شده اجرا شود؛ بنابراین نباید آن را برای ثبت تک‌تک تغییرات بسیار سریع در نظر گرفت.

## **12. قابلیت دسترس‌پذیری Popover**

در طراحی Popover باید Accessibility را نیز در نظر بگیریم.

نکات مهم:

- برای باز کردن Popover از دکمه واقعی HTML استفاده کنید.
    
- متن دکمه باید هدف آن را مشخص کند.
    
- محتوای Popover باید برای کاربران صفحه‌کلید قابل دسترسی باشد.
    
- در صورت نیاز دکمه بستن مشخصی قرار دهید.
    
- از Popover برای اطلاعات ضروری و مسدودکننده استفاده نکنید؛ در چنین مواردی Dialog مناسب‌تر است.
    
- از تغییرات ناگهانی و غیرمنتظره در Focus جلوگیری کنید.
    

مثال:

```
<button popovertarget="helpInfo">
    Show Help
</button>

<div id="helpInfo" popover>
    <h2>Help Information</h2>

    <p>
        Enter your username to continue.
    </p>

    <button
        popovertarget="helpInfo"
        popovertargetaction="hide"
    >
        Close
    </button>
</div>
```

استفاده از `<button>` به‌جای یک `<div>` معمولی باعث می‌شود دکمه به‌صورت پیش‌فرض با صفحه‌کلید قابل استفاده باشد.

## **13. پشتیبانی مرورگرها**

Popover API در مرورگرهای مدرن پشتیبانی می‌شود.

نسخه‌های اولیه پشتیبانی کامل اعلام‌شده در جدول W3Schools:

|مرورگر|نسخه|
|---|---|
|Chrome|114|
|Edge|114|
|Firefox|125|
|Safari|17|
|Opera|100|

برای پروژه‌های واقعی بهتر است قابلیت موردنظر را در مرورگرهای هدف آزمایش کنیم.

## **14. اشتباهات رایج**

### **اشتباه 1: یکسان نبودن popovertarget و id**

نادرست:

```
<button popovertarget="infoBox">
    Show
</button>

<div id="myInfo" popover>
    Information
</div>
```

در این مثال شناسه‌ها با هم مطابقت ندارند.

درست:

```
<button popovertarget="infoBox">
    Show
</button>

<div id="infoBox" popover>
    Information
</div>
```

### **اشتباه 2: استفاده نادرست از popovertargetaction**

نادرست:

```
<button
    popovertarget="info"
    popovertargetaction="open"
>
    Show
</button>
```

مقدار `open` معتبر نیست.

درست:

```
<button
    popovertarget="info"
    popovertargetaction="show"
>
    Show
</button>
```

### **اشتباه 3: استفاده از Manual بدون دکمه بستن**

نادرست:

```
<button popovertarget="notice">
    Show Notice
</button>

<div id="notice" popover="manual">
    Notification
</div>
```

در این حالت کاربر روش مشخصی برای بستن Popover ندارد.

بهتر:

```
<button popovertarget="notice">
    Show Notice
</button>

<div id="notice" popover="manual">
    <p>Notification</p>

    <button
        popovertarget="notice"
        popovertargetaction="hide"
    >
        Close
    </button>
</div>
```

### **اشتباه 4: استفاده از Popover به‌جای Modal Dialog**

Popover برای نمایش محتوای غیرمسدودکننده طراحی شده است.

اگر کاربر باید قبل از ادامه کار با صفحه تصمیمی بگیرد، معمولاً Dialog انتخاب مناسب‌تری است.

### **اشتباه 5: تصور اینکه Popover به JavaScript نیاز دارد**

برای ساخت و کنترل Popoverهای ساده می‌توانیم فقط از HTML استفاده کنیم.

```
<button popovertarget="tip">
    Show Tip
</button>

<div id="tip" popover>
    This is a tip.
</div>
```

## **15. نکات تکمیلی**

### **15.1. استفاده از چند Popover**

می‌توانیم در یک صفحه چند Popover داشته باشیم.

```
<button popovertarget="info1">
    Information 1
</button>

<button popovertarget="info2">
    Information 2
</button>

<div id="info1" popover>
    First Information
</div>

<div id="info2" popover>
    Second Information
</div>
```

در این مثال هر دکمه Popover مربوط به خودش را کنترل می‌کند.

### **15.2. جلوگیری از باز شدن خودکار چند Popover**

در حالت Auto، باز کردن یک Popover جدید باعث بسته شدن Popover خودکار قبلی می‌شود.

اما Popoverهای Manual چنین رفتاری ندارند.

بنابراین اگر بخواهیم چند پیام اطلاع‌رسانی هم‌زمان نمایش داده شوند، می‌توانیم از Manual استفاده کنیم.

### **15.3. استفاده از CSS Transition**

برای ایجاد جلوه‌های نمایشی می‌توانیم از CSS Transition استفاده کنیم.

مثال:

```
[popover] {
    opacity: 0;
    transform: translateY(10px);
    transition:
        opacity 0.3s,
        transform 0.3s,
        display 0.3s allow-discrete,
        overlay 0.3s allow-discrete;
}

[popover]:popover-open {
    opacity: 1;
    transform: translateY(0);
}
```

برای انیمیشن ورود و خروج کامل Popover در مرورگرهای پشتیبانی‌کننده، ممکن است به `@starting-style` نیز نیاز داشته باشیم.

مثال:

```
@starting-style {
    [popover]:popover-open {
        opacity: 0;
        transform: translateY(10px);
    }
}
```

این قابلیت‌ها امکان ساخت انیمیشن‌های نرم هنگام نمایش و مخفی شدن Popover را فراهم می‌کنند.

### **15.4. Popover و ویژگی anchor**

در طراحی‌های پیشرفته‌تر می‌توان موقعیت Popover را با CSS Anchor Positioning نسبت به یک عنصر مشخص تنظیم کرد.

این قابلیت به ما کمک می‌کند Popover در نزدیکی دکمه یا عنصر مرتبط نمایش داده شود.

Popover به‌صورت پیش‌فرض در موقعیت استاندارد مرورگر نمایش داده می‌شود؛ برای کنترل دقیق موقعیت باید از CSS مناسب استفاده کنیم.

## **16. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Popover|پنجره شناور|
|Popover API|رابط برنامه‌نویسی پنجره‌های شناور|
|Auto Popover|پنجره شناور با مدیریت خودکار|
|Manual Popover|پنجره شناور با کنترل دستی|
|`popover`|ویژگی تبدیل عنصر به Popover|
|`popovertarget`|اتصال دکمه به Popover|
|`popovertargetaction`|تعیین عملیات دکمه|
|`toggle`|تغییر وضعیت|
|`show`|نمایش|
|`hide`|مخفی کردن|
|Top Layer|لایه بالایی مرورگر|
|Backdrop|لایه پشت عنصر شناور|
|`::backdrop`|شبه‌عنصر استایل‌دهی Backdrop|
|`:popover-open`|انتخاب Popover باز|
|Dialog|پنجره محاوره‌ای|
|Modal|پنجره مسدودکننده|
|Non-modal|پنجره غیرمسدودکننده|
|`showPopover()`|نمایش Popover با JavaScript|
|`hidePopover()`|مخفی کردن Popover با JavaScript|
|`togglePopover()`|تغییر وضعیت Popover با JavaScript|
|`beforetoggle`|رویداد قبل از تغییر وضعیت|
|`toggle`|رویداد پس از تغییر وضعیت|
|Accessibility|دسترس‌پذیری|
|CSS Anchor Positioning|موقعیت‌دهی نسبت به عنصر لنگر|

## **17. تمرین‌ها**

### **تمرین 1: ساخت Popover ساده**

یک دکمه بسازید که با کلیک روی آن یک Popover نمایش داده شود.

**پاسخ:**

```
<button popovertarget="myInfo">
    Show Info
</button>

<div id="myInfo" popover>
    This is my information.
</div>
```

### **تمرین 2: ساخت Manual Popover**

یک Popover از نوع Manual بسازید که فقط با دکمه Hide بسته شود.

**پاسخ:**

```
<button
    popovertarget="myNotice"
    popovertargetaction="show"
>
    Show Notice
</button>

<div id="myNotice" popover="manual">
    <p>This is a notification.</p>

    <button
        popovertarget="myNotice"
        popovertargetaction="hide"
    >
        Hide
    </button>
</div>
```

### **تمرین 3: استفاده از popovertargetaction**

3 دکمه برای نمایش، مخفی کردن و تغییر وضعیت یک Popover بسازید.

**پاسخ:**

```
<button
    popovertarget="box"
    popovertargetaction="show"
>
    Show
</button>

<button
    popovertarget="box"
    popovertargetaction="hide"
>
    Hide
</button>

<button
    popovertarget="box"
    popovertargetaction="toggle"
>
    Toggle
</button>

<div id="box" popover>
    Popover Content
</div>
```

### **تمرین 4: استایل‌دهی Popover**

یک Popover با پس‌زمینه آبی، گوشه‌های گرد و فاصله داخلی مناسب طراحی کنید.

**پاسخ:**

```
<button popovertarget="box">
    Show
</button>

<div id="box" popover>
    Styled Popover
</div>

<style>
    [popover] {
        padding: 20px;
        background-color: lightblue;
        color: black;
        border: 1px solid blue;
        border-radius: 10px;
    }
</style>
```

### **تمرین 5: کنترل Popover با JavaScript**

با استفاده از `showPopover()` و `hidePopover()` یک Popover را کنترل کنید.

**پاسخ:**

```
<button onclick="openBox()">
    Open
</button>

<button onclick="closeBox()">
    Close
</button>

<div id="box" popover>
    Hello World!
</div>

<script>
    const box = document.getElementById("box");

    function openBox() {
        box.showPopover();
    }

    function closeBox() {
        box.hidePopover();
    }
</script>
```

## **18. Mini Project: ساخت سیستم نمایش اطلاعات محصول**

در این پروژه یک کارت محصول طراحی می‌کنیم که با کلیک روی دکمه، اطلاعات تکمیلی محصول در یک Popover نمایش داده شود.

امکانات پروژه:

- نمایش کارت محصول
    
- نمایش اطلاعات تکمیلی با Popover
    
- دکمه نمایش اطلاعات
    
- دکمه بستن Popover
    
- طراحی ظاهری با CSS
    
- استفاده از HTML و CSS بدون نیاز به JavaScript
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Product Popover</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            padding: 30px;
        }

        .product {
            max-width: 350px;
            padding: 20px;
            background-color: white;
            border: 1px solid #ddd;
            border-radius: 10px;
        }

        .product h2 {
            margin-top: 0;
        }

        button {
            padding: 10px 15px;
            border: none;
            border-radius: 5px;
            background-color: #007bff;
            color: white;
            cursor: pointer;
        }

        button:hover {
            background-color: #0056b3;
        }

        #productInfo {
            width: 280px;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        #productInfo::backdrop {
            background: rgba(0, 0, 0, 0.2);
        }

        #productInfo h3 {
            margin-top: 0;
        }

        .closeButton {
            background-color: #dc3545;
        }

        .closeButton:hover {
            background-color: #a71d2a;
        }
    </style>
</head>

<body>

    <h1>Product Information</h1>

    <div class="product">

        <h2>Smart Watch</h2>

        <p>Price: $120</p>

        <p>
            A modern smartwatch with useful features.
        </p>

        <button
            popovertarget="productInfo"
            popovertargetaction="show"
        >
            More Information
        </button>

    </div>

    <div id="productInfo" popover>

        <h3>Smart Watch Details</h3>

        <p>Brand: Example Brand</p>

        <p>Display: AMOLED</p>

        <p>Battery: 7 Days</p>

        <p>Connectivity: Bluetooth</p>

        <button
            class="closeButton"
            popovertarget="productInfo"
            popovertargetaction="hide"
        >
            Close
        </button>

    </div>

</body>
</html>
```

### **بررسی بخش‌های پروژه**

**1. کارت محصول**

با استفاده از یک `div` اطلاعات اولیه محصول را نمایش می‌دهیم.

**2. دکمه نمایش اطلاعات**

```
<button
    popovertarget="productInfo"
    popovertargetaction="show"
>
    More Information
</button>
```

این دکمه Popover مربوط به محصول را باز می‌کند.

**3. ساخت Popover**

```
<div id="productInfo" popover>
    Product Details
</div>
```

این عنصر اطلاعات تکمیلی محصول را نگهداری می‌کند.

**4. دکمه بستن**

```
<button
    popovertarget="productInfo"
    popovertargetaction="hide"
>
    Close
</button>
```

این دکمه Popover را می‌بندد.

**5. استایل‌دهی**

با CSS ظاهر کارت، دکمه‌ها و Popover را طراحی می‌کنیم.

## **19. سؤالات ارزیابی**

1. Popover API چیست؟
    
2. چه مزایایی نسبت به پیاده‌سازی دستی با JavaScript دارد؟
    
3. ویژگی `popover` چه کاربردی دارد؟
    
4. ویژگی `popovertarget` چه کاری انجام می‌دهد؟
    
5. چرا مقدار `popovertarget` باید با `id` عنصر Popover مطابقت داشته باشد؟
    
6. انواع Popover کدام‌اند؟
    
7. تفاوت Auto و Manual Popover چیست؟
    
8. مقدار پیش‌فرض ویژگی `popover` چیست؟
    
9. ویژگی `popovertargetaction` چه کاربردی دارد؟
    
10. مقادیر معتبر `popovertargetaction` کدام‌اند؟
    
11. تفاوت `show` و `toggle` چیست؟
    
12. چرا Manual Popover به روش مشخصی برای بستن نیاز دارد؟
    
13. `::backdrop` چه کاربردی دارد؟
    
14. Top Layer چیست؟
    
15. تفاوت Popover و Dialog چیست؟
    
16. متد `showPopover()` چه کاری انجام می‌دهد؟
    
17. متد `hidePopover()` چه کاربردی دارد؟
    
18. متد `togglePopover()` چه کاری انجام می‌دهد؟
    
19. رویدادهای `beforetoggle` و `toggle` چه تفاوتی دارند؟
    
20. چرا استفاده از عنصر `<button>` برای کنترل Popover مناسب‌تر از یک `<div>` معمولی است؟
    

## **20. جمع‌بندی فصل**

در این فصل با Popover API و روش ساخت پنجره‌های شناور در HTML آشنا شدیم.

نکات کلیدی:

- Popover API امکان ساخت پنجره‌های شناور را بدون JavaScript فراهم می‌کند.
    
- ویژگی `popover` یک عنصر را به Popover تبدیل می‌کند.
    
- ویژگی `popovertarget` دکمه را به Popover متصل می‌کند.
    
- Popover دو نوع اصلی Auto و Manual دارد.
    
- Auto Popover با کلیک خارج یا فشردن Escape بسته می‌شود.
    
- Manual Popover تا زمان اجرای دستور بستن باز می‌ماند.
    
- ویژگی `popovertargetaction` عملیات Show، Hide و Toggle را کنترل می‌کند.
    
- با CSS می‌توان ظاهر Popover را تغییر داد.
    
- `::backdrop` برای استایل‌دهی لایه پشت Popover استفاده می‌شود.
    
- Popover در Top Layer نمایش داده می‌شود.
    
- برای کنترل پیشرفته می‌توان از JavaScript استفاده کرد.
    
- متدهای `showPopover()`، `hidePopover()` و `togglePopover()` برای کنترل Popover کاربرد دارند.
    
- رویدادهای `beforetoggle` و `toggle` تغییر وضعیت Popover را اطلاع می‌دهند.
    
- برای اطلاعات سبک و غیرمسدودکننده از Popover و برای تعاملات ضروری و مسدودکننده از Modal Dialog استفاده می‌کنیم.
    

---