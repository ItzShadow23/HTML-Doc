# **فصل 44 - HTML Iframes**

## **1. مقدمه**

در HTML، گاهی لازم است محتوای یک صفحه وب دیگر را داخل صفحه فعلی نمایش دهیم؛ بدون اینکه کاربر مجبور باشد صفحه جدیدی باز کند.

برای این کار از عنصر `<iframe>` استفاده می‌کنیم.

`iframe` مخفف **Inline Frame** است و به ما اجازه می‌دهد یک سند HTML دیگر را درون سند فعلی قرار دهیم.

برای مثال، با استفاده از `iframe` می‌توانیم:

- یک صفحه وب دیگر را داخل صفحه خود نمایش دهیم.
    
- نقشه‌های آنلاین را در صفحه قرار دهیم.
    
- ویدئوهای قابل Embed را نمایش دهیم.
    
- اسناد یا ابزارهای آنلاین را درون صفحه جاسازی کنیم.
    
- یک صفحه مشخص را در بخشی از صفحه فعلی بارگذاری کنیم.
    

## **2. عنصر iframe چیست؟**

عنصر `<iframe>` یک قاب داخلی (Inline Frame) در صفحه ایجاد می‌کند. محتوای این قاب، یک سند مستقل است که درون صفحه فعلی نمایش داده می‌شود.

هر iframe مانند یک پنجره جداگانه برای نمایش یک صفحه وب عمل می‌کند.

### **ساختار کلی**

```
<iframe src="https://example.com" title="Example Website"></iframe>
```

توضیح ویژگی‌ها:

- `iframe`: عنصر ایجادکننده قاب داخلی.
    
- `src`: آدرس صفحه‌ای که باید در قاب نمایش داده شود.
    
- `title`: توضیحی درباره محتوای iframe که به ابزارهای کمکی مانند Screen Reader کمک می‌کند.
    

نکته مهم: استفاده از ویژگی `title` برای iframe یک روش مناسب و مهم در دسترس‌پذیری (Accessibility) است.

### **یک مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Iframe</title>
</head>
<body>

    <h1>My Website</h1>

    <iframe
        src="https://example.com"
        title="Example Website">
    </iframe>

</body>
</html>
```

در این مثال، مرورگر تلاش می‌کند صفحه `example.com` را داخل صفحه فعلی نمایش دهد.

توجه داشته باشید که بعضی وب‌سایت‌ها به دلایل امنیتی اجازه نمایش در iframe را نمی‌دهند. بنابراین، حتی اگر آدرس معتبر باشد، ممکن است محتوای آن نمایش داده نشود.

## **3. تنظیم ارتفاع و عرض iframe**

به‌صورت پیش‌فرض، اندازه iframe در HTML به شکل زیر است:

- عرض (Width): `300px`
    
- ارتفاع (Height): `150px`
    

برای تغییر اندازه آن می‌توانیم از ویژگی‌های `width` و `height` استفاده کنیم.

### **روش اول: استفاده از ویژگی‌های HTML**

```
<iframe
    src="https://example.com"
    width="600"
    height="400"
    title="Example Website">
</iframe>
```

در این مثال:

- `width="600"` عرض iframe را برابر با `600px` قرار می‌دهد.
    
- `height="400"` ارتفاع iframe را برابر با `400px` قرار می‌دهد.
    

### **روش دوم: استفاده از CSS**

می‌توانیم اندازه iframe را با ویژگی `style` و خصوصیت‌های CSS تنظیم کنیم.

```
<iframe
    src="https://example.com"
    style="width: 600px; height: 400px;"
    title="Example Website">
</iframe>
```

### **روش سوم: استفاده از کلاس CSS**

برای مدیریت بهتر استایل‌ها، بهتر است CSS را از HTML جدا کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Iframe Size</title>

    <style>
        .my-iframe {
            width: 600px;
            height: 400px;
        }
    </style>
</head>
<body>

    <iframe
        class="my-iframe"
        src="https://example.com"
        title="Example Website">
    </iframe>

</body>
</html>
```

### **نکته: طراحی Responsive**

اگر بخواهیم iframe در اندازه‌های مختلف صفحه به‌درستی نمایش داده شود، بهتر است از عرض نسبی استفاده کنیم.

```
<iframe
    src="https://example.com"
    title="Example Website"
    style="width: 100%; height: 400px;">
</iframe>
```

در این حالت:

- عرض iframe برابر با `100%` عرض والد خود خواهد بود.
    
- ارتفاع آن برابر با `400px` باقی می‌ماند.
    

برای کنترل بهتر نسبت ابعاد می‌توان از CSS استفاده کرد:

```
<style>
    .responsive-iframe {
        width: 100%;
        aspect-ratio: 16 / 9;
        border: none;
    }
</style>

<iframe
    class="responsive-iframe"
    src="https://example.com"
    title="Example Website">
</iframe>
```

خصوصیت `aspect-ratio` نسبت عرض به ارتفاع را مشخص می‌کند.

در این مثال، نسبت ابعاد iframe برابر با `16:9` است.

## **4. حذف حاشیه iframe**

به‌صورت پیش‌فرض، مرورگر برای iframe یک حاشیه (Border) نمایش می‌دهد.

برای حذف این حاشیه می‌توانیم از CSS استفاده کنیم.

### **حذف کامل حاشیه**

```
<iframe
    src="https://example.com"
    title="Example Website"
    style="border: none;">
</iframe>
```

خصوصیت `border: none` حاشیه iframe را حذف می‌کند.

### **تغییر رنگ و ضخامت حاشیه**

می‌توانیم به‌جای حذف حاشیه، ظاهر آن را تغییر دهیم.

```
<iframe
    src="https://example.com"
    title="Example Website"
    style="border: 3px solid red;">
</iframe>
```

در این مثال:

- `3px`: ضخامت حاشیه.
    
- `solid`: نوع خط حاشیه.
    
- `red`: رنگ حاشیه.
    

### **استفاده از CSS Class**

```
<style>
    .custom-iframe {
        width: 600px;
        height: 400px;
        border: 2px solid #333;
        border-radius: 10px;
    }
</style>

<iframe
    class="custom-iframe"
    src="https://example.com"
    title="Example Website">
</iframe>
```

## **5. استفاده از iframe به‌عنوان مقصد لینک**

یکی از قابلیت‌های iframe این است که می‌توانیم آن را به‌عنوان مقصد (Target) یک لینک قرار دهیم.

در این حالت، با کلیک روی لینک، محتوای مقصد داخل iframe باز می‌شود و صفحه اصلی تغییر نمی‌کند.

برای انجام این کار باید:

- برای iframe یک ویژگی `name` تعریف کنیم.
    
- مقدار ویژگی `target` لینک را برابر با مقدار `name` قرار دهیم.
    

### **مثال**

```
<iframe
    src="https://example.com"
    name="my-frame"
    title="Website Preview"
    width="600"
    height="400">
</iframe>

<p>
    <a href="https://www.w3schools.com" target="my-frame">
        Open W3Schools
    </a>
</p>
```

توضیح کد:

```
name="my-frame"
```

به iframe یک نام مشخص می‌دهد.

```
target="my-frame"
```

مشخص می‌کند که مقصد لینک، iframe با همین نام است.

بنابراین، وقتی کاربر روی لینک کلیک کند، صفحه مقصد داخل iframe بارگذاری می‌شود.

### **چند لینک با یک iframe**

می‌توانیم چندین لینک داشته باشیم که همگی محتوای خود را در یک iframe نمایش دهند.

```
<iframe
    name="content-frame"
    title="Website Preview"
    width="700"
    height="400">
</iframe>

<p>
    <a href="https://example.com" target="content-frame">
        Example
    </a>
</p>

<p>
    <a href="https://www.w3schools.com" target="content-frame">
        W3Schools
    </a>
</p>
```

با کلیک روی هر لینک، محتوای جدید در همان iframe نمایش داده می‌شود.

نکته: ویژگی `name` در این کاربرد باید با مقدار `target` لینک مطابقت داشته باشد.

## **6. ویژگی‌های مهم iframe**

علاوه بر ویژگی‌هایی که در صفحه W3Schools معرفی شده‌اند، iframe ویژگی‌های مهم دیگری نیز دارد.

### **6.1. ویژگی src**

آدرس محتوایی را مشخص می‌کند که باید در iframe بارگذاری شود.

```
<iframe
    src="https://example.com"
    title="Example">
</iframe>
```

مقدار `src` می‌تواند یک URL مطلق یا یک مسیر نسبی باشد.

مثال مسیر نسبی:

```
<iframe
    src="pages/about.html"
    title="About Page">
</iframe>
```

در این مثال، مرورگر فایل `about.html` را از پوشه `pages` بارگذاری می‌کند.

### **6.2. ویژگی title**

برای توصیف محتوای iframe استفاده می‌شود.

```
<iframe
    src="https://example.com"
    title="Company Website Preview">
</iframe>
```

این ویژگی به کاربران دارای Screen Reader کمک می‌کند تا متوجه شوند محتوای iframe چیست.

بهتر است عنوانی توصیفی و معنادار برای آن انتخاب کنیم.

### **6.3. ویژگی name**

برای نام‌گذاری iframe استفاده می‌شود و می‌تواند در ویژگی‌هایی مانند `target` مورد استفاده قرار گیرد.

```
<iframe
    name="my-frame"
    title="Content Frame">
</iframe>
```

### **6.4. ویژگی loading**

مشخص می‌کند iframe چه زمانی بارگذاری شود.

دو مقدار رایج آن عبارت‌اند از:

|مقدار|توضیح|
|---|---|
|`eager`|بارگذاری فوری iframe|
|`lazy`|به تعویق انداختن بارگذاری تا زمانی که iframe به محدوده دید نزدیک شود|

مثال:

```
<iframe
    src="https://example.com"
    title="Example Website"
    loading="lazy"
    width="600"
    height="400">
</iframe>
```

استفاده از `loading="lazy"` می‌تواند در صفحاتی که iframeهای زیادی دارند، به بهبود عملکرد اولیه صفحه کمک کند.

### **6.5. ویژگی allow**

برای مشخص‌کردن قابلیت‌هایی که iframe اجازه استفاده از آن‌ها را دارد، به کار می‌رود.

برای مثال:

```
<iframe
    src="https://example.com"
    title="Example"
    allow="fullscreen">
</iframe>
```

در این مثال، قابلیت تمام‌صفحه (Fullscreen) برای محتوای iframe مجاز شده است.

مقدارهای قابل استفاده به قابلیت‌های مرورگر و سیاست‌های مربوط به آن بستگی دارند.

### **6.6. ویژگی allowfullscreen**

این ویژگی امکان درخواست نمایش محتوای iframe در حالت تمام‌صفحه را فراهم می‌کند.

```
<iframe
    src="https://example.com"
    title="Fullscreen Example"
    allowfullscreen>
</iframe>
```

در HTML جدید، استفاده از `allow="fullscreen"` نیز روش مناسبی است.

### **6.7. ویژگی sandbox**

یکی از ویژگی‌های امنیتی مهم iframe است.

با استفاده از `sandbox` می‌توان محدودیت‌هایی برای محتوای داخل iframe اعمال کرد.

```
<iframe
    src="https://example.com"
    title="Sandboxed Content"
    sandbox>
</iframe>
```

وقتی `sandbox` بدون مقدار استفاده شود، محدودیت‌های امنیتی سخت‌گیرانه‌ای اعمال می‌کند.

برای اجازه‌دادن به برخی قابلیت‌ها می‌توان مقدارهای مشخصی به آن اضافه کرد:

```
<iframe
    src="https://example.com"
    title="Sandboxed Content"
    sandbox="allow-scripts allow-forms">
</iframe>
```

در این مثال:

- `allow-scripts`: اجرای اسکریپت‌ها را مجاز می‌کند.
    
- `allow-forms`: ارسال فرم‌ها را مجاز می‌کند.
    

نکته امنیتی: فقط قابلیت‌هایی را فعال کنید که واقعاً لازم دارید. استفاده از `sandbox` به‌تنهایی تضمین‌کننده امنیت کامل نیست و باید متناسب با محتوای مورد اعتماد تنظیم شود.

### **6.8. ویژگی referrerpolicy**

مشخص می‌کند مرورگر هنگام بارگذاری iframe چه اطلاعاتی از آدرس صفحه فعلی را در هدر `Referer` ارسال کند.

مثال:

```
<iframe
    src="https://example.com"
    title="Example"
    referrerpolicy="no-referrer">
</iframe>
```

در این مثال، اطلاعات ارجاع‌دهنده (Referrer) ارسال نمی‌شود.

مقدارهای رایج:

- `no-referrer`
    
- `origin`
    
- `strict-origin`
    
- `strict-origin-when-cross-origin`
    
- `no-referrer-when-downgrade`
    

### **6.9. ویژگی srcdoc**

با استفاده از `srcdoc` می‌توانیم یک سند HTML را مستقیماً داخل ویژگی iframe قرار دهیم؛ بدون اینکه لازم باشد آن را از یک فایل یا URL جداگانه بارگذاری کنیم.

```
<iframe
    title="Inline HTML Content"
    srcdoc="
        <h1>Hello World</h1>
        <p>This content is inside an iframe.</p>
    ">
</iframe>
```

در این مثال، محتوای HTML مستقیماً از مقدار `srcdoc` دریافت می‌شود.

اگر هر دو ویژگی `src` و `srcdoc` وجود داشته باشند، مرورگر برای محتوای iframe از `srcdoc` استفاده می‌کند.

## **7. تفاوت iframe با عناصر دیگر HTML**

ممکن است iframe از نظر ظاهری شبیه بعضی عناصر دیگر HTML به نظر برسد، اما کاربرد آن متفاوت است.

|عنصر|کاربرد|
|---|---|
|`<iframe>`|نمایش یک سند HTML مستقل درون صفحه فعلی|
|`<div>`|ایجاد یک بخش یا Container برای گروه‌بندی محتوا|
|`<embed>`|جاسازی محتوای خارجی مانند برخی فایل‌ها|
|`<object>`|جاسازی یک منبع خارجی در سند|
|`<video>`|نمایش محتوای ویدئویی|
|`<img>`|نمایش تصویر|

برای مثال، اگر بخواهیم یک صفحه وب مستقل را درون صفحه فعلی نمایش دهیم، معمولاً از iframe استفاده می‌کنیم؛ اما برای نمایش یک تصویر، باید از `img` استفاده کنیم.

## **8. نکات تکمیلی و پیشرفته**

### **8.1. محدودیت‌های نمایش وب‌سایت‌ها در iframe**

هر وب‌سایتی اجازه نمی‌دهد صفحاتش در iframe وب‌سایت‌های دیگر نمایش داده شوند.

این محدودیت معمولاً با استفاده از هدرهای امنیتی HTTP اعمال می‌شود:

- `X-Frame-Options`
    
- `Content-Security-Policy`
    

برای مثال، وب‌سرور می‌تواند با هدر `X-Frame-Options: DENY` نمایش صفحه در iframe را ممنوع کند.

همچنین می‌توان با دستور `frame-ancestors` در Content Security Policy مشخص کرد چه وب‌سایت‌هایی اجازه دارند صفحه را در iframe خود نمایش دهند.

مثال مفهومی از یک هدر امنیتی:

```
Content-Security-Policy: frame-ancestors 'self';
```

در این حالت، فقط صفحات هم‌مبدأ (Same Origin) اجازه دارند صفحه را در iframe نمایش دهند.

نکته: اگر وب‌سایتی اجازه Embed شدن ندهد، نمی‌توان صرفاً با تغییر HTML این محدودیت را دور زد.

### **8.2. مفهوم Same-Origin Policy**

مرورگرها برای محافظت از کاربران، محدودیت‌هایی برای ارتباط بین اسناد با مبدأهای متفاوت اعمال می‌کنند.

مبدأ (Origin) معمولاً از 3 بخش تشکیل می‌شود:

- Protocol: مانند `https`
    
- Host: مانند `example.com`
    
- Port: مانند `443`
    

برای مثال، این دو آدرس مبدأ یکسانی ندارند:

```
https://example.com
https://another-example.com
```

به همین دلیل، JavaScript صفحه اصلی نمی‌تواند به‌صورت آزادانه به محتوای داخلی iframe متعلق به یک مبدأ متفاوت دسترسی داشته باشد.

مثال:

```
const iframe = document.querySelector("iframe");

console.log(iframe.contentWindow.document);
```

اگر iframe از مبدأ متفاوتی باشد، تلاش برای دسترسی به سند داخلی آن معمولاً با خطای امنیتی مواجه می‌شود.

این محدودیت برای جلوگیری از دسترسی غیرمجاز یک وب‌سایت به اطلاعات وب‌سایت دیگر طراحی شده است.

### **8.3. ارتباط بین صفحه اصلی و iframe با postMessage**

اگر صفحه اصلی و iframe از مبدأهای متفاوتی باشند، برای ارتباط امن و کنترل‌شده می‌توانند از API مربوط به `postMessage` استفاده کنند.

صفحه اصلی:

```
<iframe
    id="myFrame"
    src="https://example.com"
    title="External Content">
</iframe>

<script>
    const iframe = document.getElementById("myFrame");

    iframe.addEventListener("load", () => {
        iframe.contentWindow.postMessage(
            "Hello from parent page",
            "https://example.com"
        );
    });
</script>
```

صفحه داخل iframe:

```
window.addEventListener("message", (event) => {
    if (event.origin !== "https://mywebsite.com") {
        return;
    }

    console.log("Message:", event.data);
});
```

در این مثال:

- صفحه اصلی یک پیام به iframe ارسال می‌کند.
    
- صفحه داخل iframe پیام را دریافت می‌کند.
    
- مقدار `event.origin` بررسی می‌شود تا فرستنده پیام شناسایی شود.
    

نکته امنیتی: از `*` به‌عنوان مقصد پیام استفاده نکنید، مگر اینکه ارسال پیام به هر مبدأ واقعاً مورد نظر باشد. همچنین در سمت دریافت‌کننده باید مبدأ پیام و در صورت نیاز ساختار داده آن بررسی شود.

### **8.4. ویژگی‌های مربوط به فرم و iframe**

iframe می‌تواند به‌عنوان مقصد ارسال فرم نیز استفاده شود.

```
<iframe
    name="form-result"
    title="Form Result">
</iframe>

<form action="/submit" method="post" target="form-result">
    <input type="text" name="username">

    <button type="submit">Submit</button>
</form>
```

در این مثال، پاسخ سرور به‌جای بارگذاری مجدد صفحه اصلی، داخل iframe نمایش داده می‌شود.

البته استفاده از این روش در برنامه‌های جدید همیشه بهترین انتخاب نیست و باید نیاز پروژه و روش‌های جایگزین مانند Fetch API بررسی شوند.

### **8.5. بارگذاری تنبل و بهینه‌سازی عملکرد**

هر iframe می‌تواند منابع جداگانه‌ای مانند HTML، CSS، JavaScript، تصاویر و فونت‌ها را بارگذاری کند.

بنابراین، استفاده بیش‌ازحد از iframe ممکن است باعث افزایش مصرف منابع و کاهش سرعت صفحه شود.

برای بهبود عملکرد:

```
<iframe
    src="https://example.com"
    title="External Website"
    loading="lazy"
    width="100%"
    height="400">
</iframe>
```

در این روش، مرورگر بارگذاری iframe را تا نزدیک‌شدن آن به محدوده دید کاربر به تعویق می‌اندازد.

البته برای محتوایی که بلافاصله باید نمایش داده شود، ممکن است `loading="eager"` مناسب‌تر باشد.

### **8.6. تفاوت iframe و Embed کردن ویدئو**

بعضی سرویس‌های ویدئویی، کد Embed اختصاصی ارائه می‌کنند که معمولاً شامل iframe است.

برای مثال، ساختار کلی Embed یک ویدئو می‌تواند به این شکل باشد:

```
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Video Player"
    width="560"
    height="315"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen>
</iframe>
```

در این مثال، `VIDEO_ID` باید با شناسه واقعی ویدئو جایگزین شود.

توجه داشته باشید که برای نمایش ویدئو باید از آدرس Embed ارائه‌شده توسط سرویس استفاده کنید؛ آدرس معمولی صفحه تماشای ویدئو لزوماً برای iframe مناسب نیست.

## **9. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: فراموش‌کردن ویژگی title**

کد نامناسب:

```
<iframe src="https://example.com"></iframe>
```

کد بهتر:

```
<iframe
    src="https://example.com"
    title="Example Website">
</iframe>
```

ویژگی `title` به درک بهتر محتوای iframe توسط کاربران Screen Reader کمک می‌کند.

### **اشتباه 2: استفاده از آدرس نامعتبر**

```
<iframe src="example"></iframe>
```

اگر منظور یک آدرس وب خارجی است، باید URL معتبر و کامل یا مسیر نسبی درست استفاده شود.

```
<iframe
    src="https://example.com"
    title="Example">
</iframe>
```

### **اشتباه 3: استفاده از target بدون name**

کد اشتباه:

```
<iframe title="Preview"></iframe>

<a href="https://example.com" target="my-frame">
    Open Website
</a>
```

در این مثال، iframe دارای `name="my-frame"` نیست.

کد صحیح:

```
<iframe
    name="my-frame"
    title="Preview">
</iframe>

<a href="https://example.com" target="my-frame">
    Open Website
</a>
```

### **اشتباه 4: استفاده از اندازه ثابت برای همه دستگاه‌ها**

```
<iframe
    src="https://example.com"
    width="1200"
    height="800"
    title="Example">
</iframe>
```

این اندازه ممکن است در صفحه‌های کوچک باعث ایجاد اسکرول افقی شود.

راه بهتر:

```
<style>
    iframe {
        width: 100%;
        max-width: 1200px;
        height: 500px;
    }
</style>
```

### **اشتباه 5: تصور اینکه هر وب‌سایتی در iframe نمایش داده می‌شود**

ممکن است وب‌سایت مقصد با سیاست‌های امنیتی خود، Embed شدن را مسدود کرده باشد.

در این شرایط، مشکل الزاماً از کد HTML شما نیست.

### **اشتباه 6: استفاده بی‌دلیل از sandbox با مجوزهای زیاد**

افزودن مجوزهای غیرضروری به `sandbox` می‌تواند محدودیت‌های امنیتی آن را کاهش دهد.

فقط مجوزهای مورد نیاز را فعال کنید و قبل از استفاده، تأثیر هر مجوز را بررسی کنید.

## **10. نکات کلیدی (Key Notes)**

- عنصر `<iframe>` برای نمایش یک سند HTML دیگر درون صفحه فعلی استفاده می‌شود.
    
- ویژگی `src` آدرس محتوای iframe را مشخص می‌کند.
    
- بهتر است همیشه ویژگی `title` را برای iframe تعریف کنیم.
    
- اندازه پیش‌فرض iframe برابر با `300px` عرض و `150px` ارتفاع است.
    
- برای تغییر اندازه از `width` و `height` یا CSS استفاده می‌شود.
    
- برای حذف حاشیه از `border: none` استفاده می‌کنیم.
    
- ویژگی `name` به iframe یک نام اختصاص می‌دهد.
    
- با تنظیم `target` لینک می‌توانیم مقصد آن را یک iframe قرار دهیم.
    
- ویژگی `loading="lazy"` می‌تواند بارگذاری iframe را به تعویق بیندازد.
    
- ویژگی `sandbox` برای محدودکردن قابلیت‌های محتوای iframe استفاده می‌شود.
    
- ویژگی `srcdoc` امکان تعریف HTML داخلی iframe را فراهم می‌کند.
    
- محدودیت‌های Same-Origin Policy مانع دسترسی آزاد JavaScript به محتوای iframe با مبدأ متفاوت می‌شوند.
    
- برای ارتباط کنترل‌شده بین اسناد می‌توان از `postMessage` استفاده کرد.
    

## **11. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Iframe|قاب داخلی برای نمایش سند دیگر|
|Inline Frame|قاب درون‌خطی|
|Embed|جاسازی محتوا|
|Source (`src`)|منبع یا آدرس محتوا|
|Target|مقصد|
|Name|نام|
|Width|عرض|
|Height|ارتفاع|
|Border|حاشیه|
|Responsive|واکنش‌گرا|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Sandbox|محیط محدودشده|
|Same-Origin Policy|سیاست مبدأ یکسان|
|Origin|مبدأ|
|Cross-Origin|مبدأ متفاوت|
|Content Security Policy|سیاست امنیت محتوا|
|Lazy Loading|بارگذاری تنبل|
|postMessage|API ارسال پیام بین اسناد|
|Referrer|آدرس ارجاع‌دهنده|

## **12. تمرین‌ها (Exercises)**

### **تمرین 1**

عنصر iframe چیست و چه کاربردی دارد؟

### **تمرین 2**

یک iframe ایجاد کنید که صفحه `https://example.com` را نمایش دهد.

### **تمرین 3**

یک iframe با عرض `500px` و ارتفاع `300px` ایجاد کنید.

### **تمرین 4**

با استفاده از CSS، حاشیه یک iframe را حذف کنید.

### **تمرین 5**

یک iframe با کلاس `video-frame` ایجاد کنید و عرض آن را `100%` و ارتفاع آن را `400px` قرار دهید.

### **تمرین 6**

چرا استفاده از ویژگی `title` در iframe اهمیت دارد؟

### **تمرین 7**

یک iframe با نام `content-frame` ایجاد کنید.

### **تمرین 8**

یک لینک ایجاد کنید که صفحه مقصد آن در iframe تمرین قبل باز شود.

### **تمرین 9**

دو لینک ایجاد کنید که هر دو محتوای خود را در یک iframe نمایش دهند.

### **تمرین 10**

یک iframe ایجاد کنید که از `loading="lazy"` استفاده کند.

### **تمرین 11**

تفاوت ویژگی‌های `src` و `srcdoc` چیست؟

### **تمرین 12**

یک iframe ایجاد کنید که از `sandbox` استفاده کند و اجرای Script و ارسال فرم را مجاز کند.

### **تمرین 13**

ویژگی `referrerpolicy` چه کاربردی دارد؟

### **تمرین 14**

چرا ممکن است یک وب‌سایت با وجود استفاده از URL معتبر در iframe نمایش داده نشود؟

### **تمرین 15**

تفاوت `Same-Origin Policy` و `postMessage` چیست؟

## **13. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ 1**

`iframe` عنصری است که امکان نمایش یک سند HTML مستقل را درون صفحه فعلی فراهم می‌کند.

### **پاسخ 2**

```
<iframe
    src="https://example.com"
    title="Example Website">
</iframe>
```

### **پاسخ 3**

```
<iframe
    src="https://example.com"
    width="500"
    height="300"
    title="Example Website">
</iframe>
```

### **پاسخ 4**

```
<iframe
    src="https://example.com"
    title="Example Website"
    style="border: none;">
</iframe>
```

### **پاسخ 5**

```
<style>
    .video-frame {
        width: 100%;
        height: 400px;
        border: none;
    }
</style>

<iframe
    class="video-frame"
    src="https://example.com"
    title="Example Content">
</iframe>
```

### **پاسخ 6**

ویژگی `title` توضیحی درباره محتوای iframe ارائه می‌دهد و به کاربران Screen Reader کمک می‌کند تا قبل از ورود به محتوای آن، هدف iframe را متوجه شوند.

### **پاسخ 7**

```
<iframe
    name="content-frame"
    title="Content Frame">
</iframe>
```

### **پاسخ 8**

```
<iframe
    name="content-frame"
    title="Content Frame">
</iframe>

<a href="https://example.com" target="content-frame">
    Open Example
</a>
```

### **پاسخ 9**

```
<iframe
    name="my-frame"
    title="Website Preview"
    width="600"
    height="400">
</iframe>

<a href="https://example.com" target="my-frame">
    Example
</a>

<a href="https://www.w3schools.com" target="my-frame">
    W3Schools
</a>
```

### **پاسخ 10**

```
<iframe
    src="https://example.com"
    title="Lazy Loaded Frame"
    loading="lazy">
</iframe>
```

### **پاسخ 11**

- `src`: آدرس یک منبع یا صفحه را مشخص می‌کند که باید بارگذاری شود.
    
- `srcdoc`: محتوای HTML را مستقیماً درون ویژگی iframe تعریف می‌کند.
    

### **پاسخ 12**

```
<iframe
    src="https://example.com"
    title="Sandboxed Frame"
    sandbox="allow-scripts allow-forms">
</iframe>
```

### **پاسخ 13**

ویژگی `referrerpolicy` مشخص می‌کند مرورگر چه اطلاعاتی از صفحه ارجاع‌دهنده را هنگام درخواست بارگذاری iframe ارسال کند.

### **پاسخ 14**

ممکن است وب‌سایت مقصد با استفاده از هدرهای امنیتی مانند `X-Frame-Options` یا `Content-Security-Policy` اجازه نمایش در iframe را نداده باشد.

### **پاسخ 15**

- `Same-Origin Policy` یک سیاست امنیتی مرورگر است که دسترسی اسناد با مبدأهای متفاوت را محدود می‌کند.
    
- `postMessage` روشی برای ارسال پیام کنترل‌شده بین اسناد مختلف، حتی با مبدأهای متفاوت است.
    

## **14. مینی‌پروژه (Mini Project)**

### **ساخت صفحه نمایش وب‌سایت‌های مختلف با iframe**

یک صفحه HTML طراحی کنید که امکان نمایش چند وب‌سایت را در یک قاب داخلی فراهم کند.

**الزامات پروژه:**

1. یک عنوان اصلی برای صفحه ایجاد کنید.
    
2. یک iframe با نام `website-frame` بسازید.
    
3. iframe باید عرض `100%` داشته باشد.
    
4. ارتفاع iframe را حداقل `500px` قرار دهید.
    
5. حاشیه iframe را با CSS حذف کنید.
    
6. برای iframe یک `title` مناسب تعریف کنید.
    
7. حداقل 3 لینک ایجاد کنید.
    
8. تمام لینک‌ها باید محتوای خود را در همان iframe نمایش دهند.
    
9. برای iframe از `loading="lazy"` استفاده کنید.
    
10. طراحی صفحه باید در اندازه‌های مختلف نمایشگر قابل استفاده باشد.
    

نکته: برای آزمایش پروژه از وب‌سایت‌هایی استفاده کنید که اجازه نمایش در iframe را می‌دهند.

## **15. سوالات مصاحبه و مرور (Interview Questions)**

1. عنصر `<iframe>` چیست؟
    
2. تفاوت iframe با div چیست؟
    
3. ویژگی `src` چه کاربردی دارد؟
    
4. اندازه پیش‌فرض iframe چقدر است؟
    
5. چگونه می‌توان ارتفاع و عرض iframe را تغییر داد؟
    
6. چگونه حاشیه iframe را حذف می‌کنیم؟
    
7. چرا استفاده از `title` در iframe اهمیت دارد؟
    
8. ویژگی `name` در iframe چه کاربردی دارد؟
    
9. چگونه می‌توان یک لینک را درون iframe باز کرد؟
    
10. تفاوت `target` و `name` چیست؟
    
11. ویژگی `loading` چه کاربردی دارد؟
    
12. تفاوت `loading="lazy"` و `loading="eager"` چیست؟
    
13. ویژگی `sandbox` چه کاربردی دارد؟
    
14. ویژگی `allow` چه کاری انجام می‌دهد؟
    
15. تفاوت `src` و `srcdoc` چیست؟
    
16. ویژگی `referrerpolicy` چه کاربردی دارد؟
    
17. چرا بعضی وب‌سایت‌ها در iframe نمایش داده نمی‌شوند؟
    
18. هدر `X-Frame-Options` چه کاربردی دارد؟
    
19. مفهوم Same-Origin Policy چیست؟
    
20. چگونه می‌توان بین صفحه اصلی و iframe با مبدأ متفاوت ارتباط برقرار کرد؟
    
21. API مربوط به `postMessage` چیست؟
    
22. چرا استفاده بیش‌ازحد از iframe ممکن است عملکرد صفحه را کاهش دهد؟
    
23. چه تفاوتی بین iframe و Embed کردن یک ویدئو وجود دارد؟
    
24. چرا باید در استفاده از ویژگی‌های امنیتی iframe دقت کنیم؟
    
25. چه زمانی استفاده از iframe انتخاب مناسبی نیست؟
    

## **16. خلاصه فصل (Summary)**

در این فصل با عنصر `<iframe>` آشنا شدیم؛ عنصری که برای نمایش یک سند HTML دیگر درون صفحه فعلی استفاده می‌شود.

مهم‌ترین ساختار iframe:

```
<iframe
    src="https://example.com"
    title="Example Website"
    width="600"
    height="400">
</iframe>
```

مهم‌ترین ویژگی‌های آن:

| Attribute         | کاربرد                        |
| ----------------- | ----------------------------- |
| `src`             | تعیین آدرس محتوای iframe      |
| `title`           | توضیح محتوای iframe           |
| `width`           | تعیین عرض                     |
| `height`          | تعیین ارتفاع                  |
| `name`            | تعیین نام iframe              |
| `loading`         | تعیین زمان بارگذاری           |
| `sandbox`         | اعمال محدودیت‌های امنیتی      |
| `allow`           | تعیین قابلیت‌های مجاز         |
| `allowfullscreen` | امکان درخواست نمایش تمام‌صفحه |
| `srcdoc`          | تعریف مستقیم HTML داخلی       |
| `referrerpolicy`  | کنترل اطلاعات Referrer        |

همچنین یاد گرفتیم:

- چگونه اندازه و ظاهر iframe را با CSS تنظیم کنیم.
    
- چگونه یک لینک را به‌عنوان مقصد iframe قرار دهیم.
    
- چگونه با `sandbox` محدودیت‌های امنیتی اعمال کنیم.
    
- چگونه با `postMessage` بین صفحه اصلی و iframe ارتباط برقرار کنیم.
    
- چرا سیاست Same-Origin و هدرهای امنیتی در استفاده از iframe اهمیت دارند.
    

---