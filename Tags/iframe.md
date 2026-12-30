# **تگ** `<iframe>` **در HTML**

## **1. معرفی تگ** `<iframe>`

تگ `<iframe>` مخفف **Inline Frame** است و برای نمایش یک صفحه وب یا محتوای خارجی درون صفحه فعلی استفاده می‌شود.

با استفاده از این تگ می‌توان محتوایی مانند صفحات وب، نقشه‌ها، ویدیوها و اسناد را در یک بخش مستقل از صفحه نمایش داد.

## **2. ساختار و Syntax**

```
<iframe src="https://example.com"></iframe>
```

محتوای صفحه مشخص‌شده در ویژگی `src` داخل یک قاب در صفحه فعلی نمایش داده می‌شود.

## **3. ویژگی‌های اختصاصی تگ** `<iframe>`

### **3.1 ویژگی** `src`

آدرس صفحه یا محتوایی را مشخص می‌کند که باید داخل iframe نمایش داده شود.

```
<iframe src="https://example.com"></iframe>
```

### **3.2 ویژگی** `width` **و** `height`

به‌ترتیب عرض و ارتفاع قاب را مشخص می‌کنند. مقدار این ویژگی‌ها معمولاً بر حسب پیکسل است.

```
<iframe src="https://example.com" width="600" height="400"></iframe>
```

برای تعیین اندازه‌های واکنش‌گرا بهتر است از CSS استفاده شود.

```
<iframe src="https://example.com" class="frame"></iframe>
```

```
.frame {
  width: 100%;
  height: 400px;
  border: none;
}
```

### **3.3 ویژگی** `title`

عنوانی توصیفی برای iframe مشخص می‌کند. این ویژگی برای دسترس‌پذیری اهمیت دارد و به کاربران صفحه‌خوان کمک می‌کند محتوای قاب را تشخیص دهند.

```
<iframe src="https://example.com" title="Example Website"></iframe>
```

### **3.4 ویژگی** `name`

برای iframe یک نام تعیین می‌کند. این نام می‌تواند به‌عنوان مقصد لینک‌ها و فرم‌ها استفاده شود.

```
<iframe name="contentFrame" title="Content Frame"></iframe>
<a href="https://example.com" target="contentFrame">Open Website</a>
```

### **3.5 ویژگی** `loading`

نحوه بارگذاری iframe را مشخص می‌کند.

مقادیر اصلی:

- `eager`: بارگذاری فوری iframe، حتی اگر خارج از محدوده دید صفحه باشد.
    
- `lazy`: بارگذاری iframe زمانی که به محدوده دید کاربر نزدیک می‌شود.
    

```
<iframe src="https://example.com" loading="lazy" title="Example Website"></iframe>
```

استفاده از `lazy` می‌تواند به بهبود عملکرد صفحه کمک کند، مخصوصاً زمانی که چندین iframe در صفحه وجود دارد.

### **3.6 ویژگی** `allow`

مجوز استفاده از قابلیت‌های خاص مرورگر را برای محتوای داخل iframe تعیین می‌کند. این ویژگی بر اساس سیاست Permissions Policy عمل می‌کند.

برای مثال، می‌توان دسترسی به قابلیت‌هایی مانند دوربین، میکروفون و پخش خودکار را محدود یا مجاز کرد.

```
<iframe
  src="https://example.com"
  allow="fullscreen; autoplay"
  title="Example Website">
</iframe>
```

مقدار `allow` به‌تنهایی تضمین نمی‌کند که قابلیت موردنظر حتماً در دسترس باشد؛ تنظیمات مرورگر و سیاست‌های امنیتی نیز مؤثر هستند.

### **3.7 ویژگی** `allowfullscreen`

اجازه می‌دهد محتوای iframe در حالت تمام‌صفحه نمایش داده شود.

```
<iframe
  src="https://example.com"
  allowfullscreen
  title="Fullscreen Content">
</iframe>
```

در HTML مدرن می‌توان از `allow="fullscreen"` نیز برای کنترل این قابلیت استفاده کرد.

### **3.8 ویژگی** `sandbox`

برای افزایش امنیت، محدودیت‌هایی روی محتوای داخل iframe اعمال می‌کند.

اگر این ویژگی بدون مقدار استفاده شود، تقریباً تمام قابلیت‌های بالقوه خطرناک مانند اجرای JavaScript و ارسال فرم‌ها محدود می‌شوند.

```
<iframe src="https://example.com" sandbox title="Restricted Content"></iframe>
```

می‌توان با استفاده از مقادیر مختلف، برخی قابلیت‌ها را مجاز کرد:

|مقدار|کاربرد|
|---|---|
|`allow-scripts`|اجازه اجرای JavaScript|
|`allow-forms`|اجازه ارسال فرم‌ها|
|`allow-popups`|اجازه باز کردن پنجره‌های جدید|
|`allow-downloads`|اجازه دانلود فایل|
|`allow-same-origin`|حفظ مبدأ اصلی محتوای iframe|
|`allow-modals`|اجازه نمایش پنجره‌های Modal مانند `alert()`|
|`allow-presentation`|اجازه استفاده از قابلیت‌های Presentation|

مثال:

```
<iframe
  src="https://example.com"
  sandbox="allow-scripts allow-forms"
  title="Restricted Content">
</iframe>
```

**نکته امنیتی:** ترکیب `allow-scripts` و `allow-same-origin` برای محتوای هم‌مبدأ با صفحه اصلی می‌تواند محدودیت‌های امنیتی sandbox را به‌شدت تضعیف کند. در صورت امکان از این ترکیب خودداری کنید.

### **3.9 ویژگی** `referrerpolicy`

مشخص می‌کند هنگام بارگذاری محتوای iframe، چه اطلاعاتی از آدرس صفحه فعلی به سرور مقصد ارسال شود.

مقادیر رایج:

- `no-referrer`: هیچ اطلاعاتی از آدرس صفحه مبدأ ارسال نمی‌شود.
    
- `origin`: فقط مبدأ صفحه ارسال می‌شود.
    
- `strict-origin`: فقط مبدأ ارسال می‌شود و در انتقال از HTTPS به HTTP اطلاعات ارجاع ارسال نمی‌شود.
    
- `strict-origin-when-cross-origin`: برای درخواست‌های هم‌مبدأ آدرس کامل و برای درخواست‌های بین مبدأهای متفاوت فقط مبدأ ارسال می‌شود؛ در انتقال ناامن نیز اطلاعات ارجاع ارسال نمی‌شود.
    
- `no-referrer-when-downgrade`: در انتقال از HTTPS به HTTP اطلاعات ارجاع ارسال نمی‌شود.
    

```
<iframe
  src="https://example.com"
  referrerpolicy="no-referrer"
  title="Example Website">
</iframe>
```

## **4. ویژگی‌های CSS مرتبط با** `<iframe>`

برای کنترل ظاهر و اندازه iframe می‌توان از CSS استفاده کرد.

|ویژگی CSS|کاربرد|
|---|---|
|`width`|تعیین عرض|
|`height`|تعیین ارتفاع|
|`border`|تعیین یا حذف حاشیه|
|`margin`|تعیین فاصله خارجی|
|`display`|تعیین نوع نمایش|
|`aspect-ratio`|تعیین نسبت ابعاد|
|`max-width`|تعیین حداکثر عرض|

مثال:

```
<iframe
  src="https://example.com"
  class="responsive-frame"
  title="Example Website">
</iframe>
```

```
.responsive-frame {
  display: block;
  width: 100%;
  aspect-ratio: 16 / 9;
  border: none;
}
```

## **5. استفاده از iframe برای نمایش ویدیو**

یکی از کاربردهای رایج iframe، قراردادن ویدیوهای سرویس‌هایی مانند YouTube در صفحات وب است.

در این روش، به‌جای استفاده مستقیم از تگ `<video>`، صفحه پخش ویدیوی سرویس موردنظر داخل iframe نمایش داده می‌شود.

```
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube Video"
  width="560"
  height="315"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowfullscreen>
</iframe>
```

## **6. ویژگی‌های عمومی و رویدادها**

تگ `<iframe>` از ویژگی‌های عمومی HTML پشتیبانی می‌کند، از جمله:

- `id`
    
- `class`
    
- `style`
    
- `title`
    
- `hidden`
    
- `tabindex`
    

همچنین می‌توان از رویدادهایی مانند موارد زیر استفاده کرد:

- `onload`: زمانی که iframe بارگذاری می‌شود.
    
- `onerror`: برای مدیریت برخی خطاهای بارگذاری.
    

```
<iframe
  src="https://example.com"
  title="Example Website"
  onload="console.log('Iframe loaded')">
</iframe>
```

## **7. نکات مهم درباره** `<iframe>`

- محتوای iframe یک سند HTML مستقل است و ساختار DOM جداگانه‌ای دارد.
    
- به‌طور پیش‌فرض، دسترسی JavaScript صفحه اصلی به محتوای iframe در صورت متفاوت بودن مبدأ محدود است. این محدودیت به سیاست Same-Origin مربوط می‌شود.
    
- برخی وب‌سایت‌ها با استفاده از هدرهای امنیتی مانند `X-Frame-Options` یا دستور `frame-ancestors` در CSP، نمایش خود در iframe را مسدود می‌کنند.
    
- برای iframeهایی که محتوای آن‌ها برای کاربر اهمیت دارد، حتماً ویژگی `title` مناسبی تعیین کنید.
    
- برای iframeهای خارج از محدوده دید اولیه صفحه، استفاده از `loading="lazy"` می‌تواند مفید باشد.
    
- برای محتوای غیرقابل‌اعتماد، استفاده از `sandbox` را در نظر بگیرید.
    
- تگ `<iframe>` با تگ `<video>` تفاوت دارد؛ iframe یک سند یا محتوای جاسازی‌شده را نمایش می‌دهد، درحالی‌که video برای پخش مستقیم فایل ویدیویی طراحی شده است.

---