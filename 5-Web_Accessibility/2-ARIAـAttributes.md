# **فصل 2: ویژگی‌های ARIA در HTML (ARIA Attributes)**

## **1. مقدمه‌ای بر ARIA**

**ARIA** مخفف عبارت **Accessible Rich Internet Applications** است و مجموعه‌ای از ویژگی‌ها (Attributes) محسوب می‌شود که برای بهبود دسترس‌پذیری عناصر وب استفاده می‌شوند.

ARIA به فناوری‌های کمکی (Assistive Technologies)، به‌خصوص Screen Readerها، اطلاعات بیشتری درباره عناصر صفحه ارائه می‌دهد.

برای مثال، ممکن است در یک وب‌سایت دکمه‌ای وجود داشته باشد که فقط شامل یک آیکون است. کاربری که از Screen Reader استفاده می‌کند، ممکن است متوجه نشود این دکمه چه کاری انجام می‌دهد.

با استفاده از ARIA می‌توانیم نام و مفهوم این دکمه را مشخص کنیم.

مثال:

```
<button aria-label="Close">
    X
</button>
```

در این مثال:

- `button` عنصر اصلی HTML است.
    
- `aria-label` نام قابل دسترس عنصر را مشخص می‌کند.
    
- `Close` نامی است که Screen Reader برای معرفی دکمه استفاده می‌کند.
    
- `X` محتوای ظاهری دکمه است.
    

بنابراین Screen Reader می‌تواند دکمه را با عنوان Close معرفی کند، نه صرفاً با نماد X.

### **1.1. ARIA چه کاری انجام می‌دهد؟**

ARIA اطلاعات معنایی بیشتری به عناصر HTML اضافه می‌کند.

از جمله کاربردهای آن:

- مشخص کردن نام قابل دسترس عناصر
    
- معرفی نقش (Role) عناصر
    
- مشخص کردن وضعیت عناصر تعاملی
    
- معرفی ارتباط بین عناصر مختلف
    
- اعلام تغییرات محتوای صفحه
    
- معرفی پیام‌های مهم و خطاها به کاربران Screen Reader
    

### **1.2. آیا ARIA ظاهر صفحه را تغییر می‌دهد؟**

خیر.

ویژگی‌های ARIA معمولاً ظاهر بصری صفحه را تغییر نمی‌دهند؛ بلکه اطلاعاتی را در اختیار فناوری‌های کمکی قرار می‌دهند.

مثال:

```
<button aria-label="Search">
    🔍
</button>
```

این ویژگی باعث نمی‌شود ظاهر دکمه تغییر کند؛ اما نام قابل دسترس آن را برای Screen Reader مشخص می‌کند.

### **1.3. تفاوت HTML و ARIA**

|ویژگی|HTML|ARIA|
|---|---|---|
|هدف|ایجاد ساختار و معنای عناصر صفحه|افزودن اطلاعات دسترس‌پذیری|
|ظاهر صفحه|ممکن است روی نمایش اثر بگذارد|معمولاً ظاهر را تغییر نمی‌دهد|
|تعامل|برخی عناصر رفتار تعاملی پیش‌فرض دارند|به تنهایی رفتار تعاملی ایجاد نمی‌کند|
|کاربرد|ساختار اصلی صفحه|تکمیل اطلاعات معنایی و وضعیت عناصر|

مثال:

```
<button type="button">
    Save
</button>
```

این عنصر به صورت پیش‌فرض یک دکمه واقعی است.

اما:

```
<div role="button">
    Save
</div>
```

این عنصر فقط از نظر معنایی به عنوان دکمه معرفی شده است و به صورت خودکار رفتار کامل یک دکمه را ندارد.

## **2. اولین قانون ARIA**

یکی از مهم‌ترین اصول استفاده از ARIA این است:

**تا زمانی که یک عنصر HTML استاندارد و مناسب برای هدف موردنظر وجود دارد، از همان عنصر استفاده کنید.**

این اصل با عنوان First Rule of ARIA شناخته می‌شود.

### **2.1. چرا باید از عناصر واقعی HTML استفاده کنیم؟**

عناصر معنایی HTML دارای رفتارهای داخلی (Built-in Behaviors) هستند.

برای مثال، عنصر `button` به صورت پیش‌فرض:

- با صفحه‌کلید قابل دسترسی است.
    
- با کلید `Enter` فعال می‌شود.
    
- با کلید `Space` فعال می‌شود.
    
- قابلیت Focus شدن دارد.
    
- توسط Screen Reader به عنوان دکمه شناسایی می‌شود.
    

مثال صحیح:

```
<button type="button">
    Save
</button>
```

اما اگر از `div` استفاده کنیم:

```
<div role="button">
    Save
</div>
```

باید رفتارهای موردنیاز را خودمان پیاده‌سازی کنیم.

برای مثال، این عنصر به صورت پیش‌فرض با صفحه‌کلید قابل فعال‌سازی نیست.

### **2.2. مقایسه روش صحیح و نامناسب**

|روش|توضیح|
|---|---|
|`<button>Save</button>`|انتخاب مناسب و استاندارد|
|`<div role="button">Save</div>`|نیازمند پیاده‌سازی رفتارهای اضافی|
|`<a href="/save">Save</a>`|مناسب برای هدایت کاربر به یک مقصد|
|`<span role="button">Save</span>`|انتخاب نامناسب برای یک کنترل تعاملی|

### **2.3. چه زمانی از ARIA استفاده کنیم؟**

زمانی که عناصر HTML به تنهایی اطلاعات کافی برای فناوری‌های کمکی فراهم نمی‌کنند، می‌توانیم از ARIA استفاده کنیم.

برای مثال:

```
<button type="button" aria-label="Open Menu">
    ☰
</button>
```

در اینجا دکمه واقعی HTML وجود دارد؛ اما چون محتوای ظاهری آن فقط یک آیکون است، از `aria-label` برای مشخص کردن نام آن استفاده کرده‌ایم.

**نکته:** ARIA جایگزین HTML معنایی نیست؛ بلکه مکمل آن است.

## **3. ویژگی aria-label**

ویژگی `aria-label` برای تعیین یک نام قابل دسترس (Accessible Name) برای یک عنصر استفاده می‌شود.

این ویژگی زمانی کاربرد دارد که عنصر دارای متن قابل مشاهده مناسبی نباشد یا بخواهیم نام قابل دسترس آن را مشخص کنیم.

### **3.1. Syntax**

```
<tag aria-label="Accessible Name">
    Content
</tag>
```

مقدار `Accessible Name` نامی است که فناوری‌های کمکی برای معرفی عنصر استفاده می‌کنند.

### **3.2. مثال: دکمه دارای آیکون**

فرض کنید یک دکمه فقط شامل علامت X باشد.

```
<button type="button" aria-label="Close">
    X
</button>
```

بدون `aria-label`، Screen Reader ممکن است فقط نماد X را بخواند یا نام مناسبی برای دکمه ارائه نکند.

با استفاده از `aria-label`، نام قابل دسترس دکمه `Close` خواهد بود.

### **3.3. مثال: دکمه جست‌وجو**

```
<button type="button" aria-label="Search">
    🔍
</button>
```

در این مثال، آیکون ذره‌بین به تنهایی مفهوم دقیق دکمه را مشخص نمی‌کند؛ بنابراین `aria-label` نام آن را تعیین می‌کند.

### **3.4. مثال: دکمه حذف**

```
<button type="button" aria-label="Delete item">
    🗑
</button>
```

Screen Reader می‌تواند این عنصر را با نام Delete item معرفی کند.

### **3.5. نکات مهم aria-label**

- مقدار آن باید توضیحی و مرتبط با عملکرد عنصر باشد.
    
- بهتر است کوتاه و واضح باشد.
    
- نباید صرفاً نام عمومی مانند `Button` یا `Link` باشد.
    
- برای عناصر دارای متن قابل مشاهده مناسب، معمولاً نیازی به آن نیست.
    
- استفاده بیش از حد یا اشتباه از آن می‌تواند باعث گیج شدن کاربران Screen Reader شود.
    

## **4. ویژگی aria-labelledby**

ویژگی `aria-labelledby` برای تعیین نام قابل دسترس یک عنصر با استفاده از متن عنصر دیگری در صفحه استفاده می‌شود.

تفاوت اصلی آن با `aria-label` این است که به جای نوشتن مستقیم متن، به یک عنصر موجود در صفحه ارجاع می‌دهد.

### **4.1. Syntax**

```
<tag aria-labelledby="element-id">
    Content
</tag>
```

مقدار ویژگی `aria-labelledby` باید با `id` عنصر دیگری در صفحه مطابقت داشته باشد.

### **4.2. مثال ساده**

```
<h2 id="cartTitle">
    Shopping Cart
</h2>

<ul aria-labelledby="cartTitle">
    <li>Laptop</li>
    <li>Keyboard</li>
    <li>Mouse</li>
</ul>
```

در این مثال:

- عنوان `Shopping Cart` دارای شناسه `cartTitle` است.
    
- فهرست با `aria-labelledby` به این عنوان متصل شده است.
    
- Screen Reader می‌تواند عنوان فهرست را از متن Heading دریافت کند.
    

### **4.3. مثال فرم**

```
<h2 id="loginTitle">
    User Login
</h2>

<form aria-labelledby="loginTitle">

    <label for="username">
        Username:
    </label>

    <input
        type="text"
        id="username"
        name="username"
    >

    <label for="password">
        Password:
    </label>

    <input
        type="password"
        id="password"
        name="password"
    >

    <button type="submit">
        Login
    </button>

</form>
```

در این مثال، نام قابل دسترس فرم از عنوان `User Login` دریافت می‌شود.

### **4.4. تفاوت aria-label و aria-labelledby**

|ویژگی|aria-label|aria-labelledby|
|---|---|---|
|روش تعیین نام|نوشتن مستقیم متن|ارجاع به عنصر دیگر|
|نیاز به ID|ندارد|دارد|
|استفاده از متن موجود صفحه|خیر|بله|
|کاربرد|نام‌گذاری مستقیم|استفاده مجدد از متن موجود|

مثال `aria-label`:

```
<button aria-label="Close dialog">
    X
</button>
```

مثال `aria-labelledby`:

```
<span id="closeText">
    Close dialog
</span>

<button aria-labelledby="closeText">
    X
</button>
```

**نکته مهم:** اگر چند عنصر باید از یک متن موجود به عنوان نام استفاده کنند، `aria-labelledby` می‌تواند انتخاب مناسبی باشد.

## **5. ویژگی aria-describedby**

ویژگی `aria-describedby` برای ارتباط دادن یک عنصر با توضیحات تکمیلی استفاده می‌شود.

تفاوت آن با `aria-labelledby` این است که:

- `aria-labelledby` نام عنصر را مشخص می‌کند.
    
- `aria-describedby` توضیحات اضافی عنصر را مشخص می‌کند.
    

### **5.1. Syntax**

```
<tag aria-describedby="description-id">
    Content
</tag>
```

مقدار این ویژگی به `id` یک یا چند عنصر توضیحی اشاره می‌کند.

### **5.2. مثال: توضیح یک فیلد فرم**

```
<label for="password">
    Password:
</label>

<input
    type="password"
    id="password"
    aria-describedby="passwordHelp"
>

<p id="passwordHelp">
    Password must contain at least 8 characters.
</p>
```

در این مثال:

- `label` نام فیلد را مشخص می‌کند.
    
- `aria-describedby` توضیح تکمیلی را به فیلد متصل می‌کند.
    
- Screen Reader می‌تواند اطلاعات توضیحی را هنگام تعامل با فیلد ارائه دهد.
    

### **5.3. مثال: توضیح خطای فرم**

```
<label for="email">
    Email Address:
</label>

<input
    type="email"
    id="email"
    aria-describedby="emailError"
    aria-invalid="true"
>

<p id="emailError">
    Please enter a valid email address.
</p>
```

در این مثال، توضیح خطا به فیلد ایمیل متصل شده است.

### **5.4. مقایسه aria-label، aria-labelledby و aria-describedby**

|ویژگی|کاربرد|
|---|---|
|`aria-label`|تعیین نام با متن مستقیم|
|`aria-labelledby`|تعیین نام با ارجاع به عنصر دیگر|
|`aria-describedby`|تعیین توضیح تکمیلی با ارجاع به عنصر دیگر|

مثال ترکیبی:

```
<h2 id="searchTitle">
    Website Search
</h2>

<p id="searchDescription">
    Enter a keyword to find content on this website.
</p>

<input
    type="search"
    aria-labelledby="searchTitle"
    aria-describedby="searchDescription"
>
```

در این مثال:

- `aria-labelledby` نام ورودی را از Heading دریافت می‌کند.
    
- `aria-describedby` توضیح تکمیلی را به آن متصل می‌کند.
    

## **6. ویژگی aria-hidden**

ویژگی `aria-hidden` مشخص می‌کند که یک عنصر در درخت دسترس‌پذیری (Accessibility Tree) قابل مشاهده باشد یا خیر.

این ویژگی معمولاً برای پنهان کردن عناصر تزئینی و غیرضروری از فناوری‌های کمکی استفاده می‌شود.

### **6.1. Syntax**

```
<tag aria-hidden="true">
    Content
</tag>
```

این ویژگی معمولاً دو مقدار دارد:

|مقدار|کاربرد|
|---|---|
|`true`|عنصر از فناوری‌های کمکی پنهان می‌شود|
|`false`|عنصر از فناوری‌های کمکی پنهان نمی‌شود|

### **6.2. مثال: مخفی کردن آیکون تزئینی**

```
<button type="button" aria-label="Delete item">
    <span aria-hidden="true">
        🗑
    </span>
</button>
```

در این مثال:

- دکمه دارای نام قابل دسترس `Delete item` است.
    
- آیکون سطل زباله فقط جنبه بصری دارد.
    
- با `aria-hidden="true"` از خوانده شدن آیکون توسط Screen Reader جلوگیری می‌کنیم.
    

### **6.3. مثال: پنهان کردن یک نماد تزئینی**

```
<p>
    <span aria-hidden="true">★</span>
    This is an important message.
</p>
```

در این مثال، علامت ستاره از فناوری‌های کمکی پنهان شده است؛ اما متن اصلی همچنان قابل دسترس است.

### **6.4. تفاوت aria-hidden و hidden**

این دو ویژگی یکسان نیستند.

|ویژگی|کاربرد|
|---|---|
|`hidden`|عنصر را از نمایش عادی صفحه و معمولاً از Accessibility Tree خارج می‌کند|
|`aria-hidden="true"`|عنصر را از Accessibility Tree پنهان می‌کند، اما لزوماً از نظر بصری مخفی نمی‌کند|

مثال:

```
<p hidden>
    This text is hidden.
</p>
```

در این مثال، متن به طور معمول نمایش داده نمی‌شود.

اما:

```
<p aria-hidden="true">
    This text is still visible.
</p>
```

در این مثال، متن در صفحه قابل مشاهده است، ولی Screen Reader آن را نادیده می‌گیرد.

### **6.5. هشدار مهم درباره aria-hidden**

هرگز عنصر تعاملی قابل مشاهده را بدون دلیل از فناوری‌های کمکی پنهان نکنید.

مثال نامناسب:

```
<button aria-hidden="true">
    Submit
</button>
```

در این حالت، دکمه برای کاربران بینا قابل مشاهده است، اما ممکن است کاربران Screen Reader نتوانند به آن دسترسی داشته باشند.

همچنین نباید `aria-hidden="true"` را روی یک عنصر والد قرار دهید، در حالی که داخل آن کنترل‌های تعاملی قابل استفاده وجود دارند.

## **7. ویژگی aria-expanded**

ویژگی `aria-expanded` وضعیت باز یا بسته بودن یک عنصر قابل گسترش را مشخص می‌کند.

این ویژگی معمولاً در موارد زیر کاربرد دارد:

- منوهای بازشونده (Dropdown Menus)
    
- آکاردئون‌ها (Accordions)
    
- بخش‌های قابل گسترش (Expandable Sections)
    
- پنل‌های اطلاعاتی
    

### **7.1. Syntax**

```
<button aria-expanded="false">
    Open Menu
</button>
```

مقادیر اصلی:

|مقدار|مفهوم|
|---|---|
|`true`|بخش مرتبط باز است|
|`false`|بخش مرتبط بسته است|

### **7.2. مثال منوی بازشونده**

```
<button
    type="button"
    aria-expanded="false"
    aria-controls="mainMenu"
>
    Open Menu
</button>

<nav id="mainMenu" hidden>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
</nav>
```

در این مثال:

- `aria-expanded` وضعیت باز یا بسته بودن منو را مشخص می‌کند.
    
- `aria-controls` ارتباط دکمه با منو را مشخص می‌کند.
    
- `hidden` منو را در حالت اولیه مخفی می‌کند.
    

### **7.3. تغییر وضعیت با JavaScript**

برای اینکه ویژگی `aria-expanded` واقعاً وضعیت منو را منعکس کند، باید مقدار آن را هنگام باز و بسته شدن منو تغییر دهیم.

```
<button
    type="button"
    id="menuButton"
    aria-expanded="false"
    aria-controls="mainMenu"
>
    Open Menu
</button>

<nav id="mainMenu" hidden>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
</nav>

<script>
    const button = document.getElementById("menuButton");
    const menu = document.getElementById("mainMenu");

    button.addEventListener("click", function () {
        const isExpanded =
            button.getAttribute("aria-expanded") === "true";

        button.setAttribute(
            "aria-expanded",
            String(!isExpanded)
        );

        menu.hidden = isExpanded;
    });
</script>
```

در این کد:

1. وضعیت فعلی دکمه بررسی می‌شود.
    
2. اگر منو بسته باشد، باز می‌شود.
    
3. اگر منو باز باشد، بسته می‌شود.
    
4. مقدار `aria-expanded` با وضعیت واقعی منو هماهنگ می‌شود.
    

**نکته:** ویژگی ARIA فقط وضعیت را اعلام می‌کند؛ برای تغییر واقعی وضعیت عنصر باید از JavaScript یا رفتارهای داخلی HTML استفاده کنیم.

## **8. ویژگی role**

ویژگی `role` نقش یک عنصر را برای فناوری‌های کمکی مشخص می‌کند.

به کمک این ویژگی می‌توانیم به Screen Reader اعلام کنیم که یک عنصر چه نوع کاربردی دارد.

### **8.1. Syntax**

```
<tag role="role-name">
    Content
</tag>
```

برای مثال:

```
<div role="alert">
    Your session will end soon.
</div>
```

در این مثال، عنصر `div` به عنوان یک پیام هشدار معرفی شده است.

### **8.2. چرا به role نیاز داریم؟**

بیشتر عناصر HTML دارای نقش معنایی پیش‌فرض هستند.

برای مثال:

|عنصر|نقش معنایی معمول|
|---|---|
|`<button>`|button|
|`<a href="">`|link|
|`<nav>`|navigation|
|`<main>`|main|
|`<header>`|banner در ساختار مناسب|
|`<footer>`|contentinfo در ساختار مناسب|

بنابراین معمولاً نیازی نیست برای این عناصر نقش را دوباره با `role` تعریف کنیم.

مثال غیرضروری:

```
<button role="button">
    Save
</button>
```

روش بهتر:

```
<button>
    Save
</button>
```

### **8.3. نقش alert**

نقش `alert` برای پیام‌های مهمی استفاده می‌شود که باید به سرعت به اطلاع کاربر برسند.

```
<div role="alert">
    Your session will expire in 1 minute.
</div>
```

این نقش معمولاً برای پیام‌های فوری و مهم مناسب است.

### **8.4. نقش status**

نقش `status` برای اعلام اطلاعاتی استفاده می‌شود که مهم هستند، اما فوریت بالایی ندارند.

```
<div role="status">
    Your changes have been saved.
</div>
```

این نقش معمولاً برای اعلام موفقیت عملیات، وضعیت پردازش یا اطلاعات غیراضطراری استفاده می‌شود.

### **8.5. نقش‌های tab، tablist و tabpanel**

این نقش‌ها برای ساخت رابط‌های مبتنی بر Tab استفاده می‌شوند.

- `tablist`: مجموعه‌ای از Tabها
    
- `tab`: یک Tab مشخص
    
- `tabpanel`: محتوای مرتبط با یک Tab
    

مثال:

```
<div role="tablist" aria-label="Account Sections">

    <button
        role="tab"
        id="profileTab"
        aria-selected="true"
        aria-controls="profilePanel"
    >
        Profile
    </button>

    <button
        role="tab"
        id="settingsTab"
        aria-selected="false"
        aria-controls="settingsPanel"
        tabindex="-1"
    >
        Settings
    </button>

</div>

<div
    role="tabpanel"
    id="profilePanel"
    aria-labelledby="profileTab"
>
    <h2>Profile Information</h2>
    <p>Manage your profile details.</p>
</div>

<div
    role="tabpanel"
    id="settingsPanel"
    aria-labelledby="settingsTab"
    hidden
>
    <h2>Account Settings</h2>
    <p>Manage your account preferences.</p>
</div>
```

این مثال ساختار معنایی اولیه یک Tab Interface را نشان می‌دهد. برای پیاده‌سازی کامل، باید رفتارهای صفحه‌کلید، تغییر Tab فعال، وضعیت `aria-selected` و نمایش Panelها نیز با JavaScript مدیریت شوند.

### **8.6. نقش img**

گاهی چند عنصر با هم یک تصویر یا محتوای تصویری واحد را تشکیل می‌دهند.

در چنین شرایطی می‌توان از `role="img"` استفاده کرد.

مثال:

```
<div role="img" aria-label="Rating: 5 out of 5 stars">
    <span aria-hidden="true">★</span>
    <span aria-hidden="true">★</span>
    <span aria-hidden="true">★</span>
    <span aria-hidden="true">★</span>
    <span aria-hidden="true">★</span>
</div>
```

در این مثال:

- چند علامت ستاره در کنار هم یک مفهوم واحد ایجاد کرده‌اند.
    
- `role="img"` آن‌ها را به عنوان یک محتوای تصویری معرفی می‌کند.
    
- `aria-label` توضیح قابل دسترس آن را ارائه می‌دهد.
    
- `aria-hidden` از خوانده شدن تک‌تک ستاره‌ها جلوگیری می‌کند.
    

### **8.7. نقش‌های پرکاربرد**

|Role|کاربرد|
|---|---|
|`alert`|پیام فوری و مهم|
|`status`|پیام وضعیت غیراضطراری|
|`tab`|یک Tab|
|`tablist`|مجموعه Tabها|
|`tabpanel`|محتوای یک Tab|
|`img`|محتوای تصویری|
|`dialog`|پنجره محاوره‌ای|
|`navigation`|ناحیه ناوبری|
|`main`|محتوای اصلی|
|`search`|ناحیه جست‌وجو|

**نکته:** هر Role قوانین و انتظارات مشخصی دارد. فقط تعیین Role کافی نیست و باید رفتار متناسب با آن نیز پیاده‌سازی شود.

## **9. ویژگی aria-live**

یکی از مشکلات رایج در وب‌سایت‌های پویا (Dynamic Websites) این است که محتوای صفحه بدون بارگذاری مجدد تغییر می‌کند.

ممکن است کاربر بینا متوجه تغییر شود، اما Screen Reader لزوماً از این تغییر آگاه نشود.

ویژگی `aria-live` برای اعلام تغییرات محتوای صفحه به فناوری‌های کمکی استفاده می‌شود.

### **9.1. Syntax**

```
<tag aria-live="politeness-level">
    Content
</tag>
```

مقادیر اصلی:

|مقدار|کاربرد|
|---|---|
|`polite`|تغییرات را در زمان مناسب و بدون قطع کردن صحبت فعلی اعلام می‌کند|
|`assertive`|تغییرات مهم را با فوریت بیشتری اعلام می‌کند|
|`off`|اعلام خودکار تغییرات را غیرفعال می‌کند|

### **9.2. مقدار polite**

مقدار `polite` برای بیشتر پیام‌های معمولی مناسب است.

برای مثال، زمانی که کاربر محصولی را به سبد خرید اضافه می‌کند.

```
<p id="cartMessage" aria-live="polite"></p>

<button type="button" id="addButton">
    Add to Cart
</button>

<script>
    const button = document.getElementById("addButton");
    const message = document.getElementById("cartMessage");

    button.addEventListener("click", function () {
        message.textContent = "1 item added to your cart";
    });
</script>
```

در این مثال:

- کاربر روی دکمه کلیک می‌کند.
    
- محتوای پیام تغییر می‌کند.
    
- Screen Reader تغییر را اعلام می‌کند.
    
- تمرکز کاربر از دکمه به بخش دیگری منتقل نمی‌شود.
    

### **9.3. مقدار assertive**

مقدار `assertive` برای پیام‌های بسیار مهم و فوری استفاده می‌شود.

```
<div id="errorMessage" aria-live="assertive"></div>

<script>
    const errorMessage =
        document.getElementById("errorMessage");

    errorMessage.textContent =
        "Critical error: Payment failed.";
</script>
```

این پیام با فوریت بیشتری به کاربر اعلام می‌شود و ممکن است صحبت فعلی Screen Reader را قطع کند.

بنابراین نباید برای تمام پیام‌ها از `assertive` استفاده کنیم.

### **9.4. مثال کاربردی: اعلام نتیجه جست‌وجو**

```
<label for="search">
    Search:
</label>

<input
    type="search"
    id="search"
>

<p id="searchStatus" aria-live="polite"></p>

<script>
    const searchInput =
        document.getElementById("search");

    const searchStatus =
        document.getElementById("searchStatus");

    searchInput.addEventListener("input", function () {
        if (searchInput.value.trim() === "") {
            searchStatus.textContent = "";
        } else {
            searchStatus.textContent =
                "Searching for " + searchInput.value;
        }
    });
</script>
```

### **9.5. نکته بسیار مهم درباره aria-live**

بهتر است عنصر دارای `aria-live` از ابتدا در صفحه وجود داشته باشد و بعداً محتوای آن تغییر کند.

مثال مناسب:

```
<p id="status" aria-live="polite"></p>

<script>
    document.getElementById("status").textContent =
        "Your profile has been updated.";
</script>
```

در این حالت، فناوری کمکی از قبل عنصر را شناسایی کرده است و تغییر محتوای آن را راحت‌تر تشخیص می‌دهد.

### **9.6. تفاوت aria-live و role="alert"**

هر دو می‌توانند برای اعلام پیام‌های پویا استفاده شوند، اما کاربرد آن‌ها دقیقاً یکسان نیست.

|ویژگی|کاربرد|
|---|---|
|`aria-live="polite"`|اعلام تغییرات معمولی با اولویت پایین‌تر|
|`aria-live="assertive"`|اعلام تغییرات فوری|
|`role="alert"`|معرفی یک پیام مهم و فوری|
|`role="status"`|معرفی یک پیام وضعیت غیراضطراری|

مثال:

```
<div role="status">
    Your file has been uploaded.
</div>
```

```
<div role="alert">
    Your payment could not be completed.
</div>
```

## **10. ویژگی aria-current**

ویژگی `aria-current` مشخص می‌کند کدام عنصر در یک مجموعه، عنصر فعلی یا فعال محسوب می‌شود.

این ویژگی در موارد زیر کاربرد دارد:

- منوی ناوبری
    
- Breadcrumb
    
- مراحل یک فرآیند
    
- فهرست صفحات
    
- تقویم و انتخاب تاریخ
    

### **10.1. Syntax**

```
<tag aria-current="value">
    Content
</tag>
```

مقادیر متداول:

|مقدار|کاربرد|
|---|---|
|`page`|صفحه فعلی|
|`step`|مرحله فعلی|
|`location`|مکان فعلی|
|`date`|تاریخ فعلی|
|`time`|زمان فعلی|
|`true`|عنصر فعلی در یک مجموعه|
|`false`|عنصر فعلی نیست|

### **10.2. مثال: منوی ناوبری**

```
<nav aria-label="Main Navigation">

    <a href="/" aria-current="page">
        Home
    </a>

    <a href="/about">
        About
    </a>

    <a href="/contact">
        Contact
    </a>

</nav>
```

در این مثال:

- صفحه Home صفحه فعلی است.
    
- ویژگی `aria-current="page"` این موضوع را به فناوری‌های کمکی اعلام می‌کند.
    

### **10.3. مثال: مراحل ثبت‌نام**

```
<ol>

    <li aria-current="step">
        Personal Information
    </li>

    <li>
        Account Details
    </li>

    <li>
        Confirmation
    </li>

</ol>
```

در این مثال، مرحله اول به عنوان مرحله فعلی مشخص شده است.

### **10.4. تفاوت aria-current و aria-selected**

این دو ویژگی ممکن است شبیه به نظر برسند، اما کاربرد متفاوتی دارند.

|ویژگی|کاربرد|
|---|---|
|`aria-current`|مشخص کردن صفحه، مرحله یا مورد فعلی|
|`aria-selected`|مشخص کردن گزینه انتخاب‌شده در یک کنترل تعاملی مانند Tab یا Listbox|

مثال:

```
<a href="/products" aria-current="page">
    Products
</a>
```

در این مثال، صفحه Products صفحه فعلی است.

اما:

```
<button role="tab" aria-selected="true">
    Overview
</button>
```

در این مثال، Tab مربوط به Overview انتخاب شده است.

## **11. ویژگی aria-invalid**

ویژگی `aria-invalid` مشخص می‌کند که مقدار یک ورودی فرم معتبر است یا خیر.

این ویژگی برای اعلام وضعیت اعتبار ورودی به فناوری‌های کمکی کاربرد دارد.

### **11.1. Syntax**

```
<input aria-invalid="true">
```

مقادیر اصلی:

|مقدار|مفهوم|
|---|---|
|`true`|مقدار ورودی نامعتبر است|
|`false`|مقدار ورودی معتبر است|
|`grammar`|خطای دستوری وجود دارد|
|`spelling`|خطای املایی وجود دارد|

در فرم‌های معمولی، بیشتر با `true` و `false` سروکار داریم.

### **11.2. مثال: ورودی ایمیل نامعتبر**

```
<label for="email">
    Email Address:
</label>

<input
    type="email"
    id="email"
    name="email"
    aria-invalid="true"
    aria-describedby="emailError"
>

<p id="emailError">
    Please enter a valid email address.
</p>
```

در این مثال:

- `aria-invalid="true"` نشان می‌دهد مقدار ورودی نامعتبر است.
    
- `aria-describedby` پیام خطا را به ورودی متصل می‌کند.
    
- کاربر Screen Reader می‌تواند از وضعیت و دلیل خطا آگاه شود.
    

### **11.3. مثال: مدیریت اعتبارسنجی با JavaScript**

```
<form id="emailForm">

    <label for="email">
        Email Address:
    </label>

    <input
        type="email"
        id="email"
        required
        aria-describedby="emailError"
    >

    <p id="emailError"></p>

    <button type="submit">
        Submit
    </button>

</form>

<script>
    const form = document.getElementById("emailForm");
    const email = document.getElementById("email");
    const error = document.getElementById("emailError");

    form.addEventListener("submit", function (event) {
        if (!email.validity.valid) {
            event.preventDefault();

            email.setAttribute("aria-invalid", "true");

            error.textContent =
                "Please enter a valid email address.";

            email.focus();
        } else {
            email.setAttribute("aria-invalid", "false");

            error.textContent = "";
        }
    });
</script>
```

در این مثال:

1. کاربر فرم را ارسال می‌کند.
    
2. اعتبار ورودی ایمیل بررسی می‌شود.
    
3. اگر مقدار نامعتبر باشد، ارسال فرم متوقف می‌شود.
    
4. ویژگی `aria-invalid` روی `true` قرار می‌گیرد.
    
5. پیام خطا نمایش داده می‌شود.
    
6. تمرکز به ورودی ایمیل منتقل می‌شود.
    

**نکته:** ویژگی `aria-invalid` به تنهایی اعتبارسنجی انجام نمی‌دهد؛ بلکه وضعیت اعتبار را اعلام می‌کند. اعتبارسنجی باید با HTML، JavaScript یا سمت سرور انجام شود.

## **12. جدول جامع ویژگی‌های مهم ARIA**

در این بخش، ویژگی‌های مهمی را که در این فصل بررسی کردیم، در یک جدول جمع‌بندی می‌کنیم.

|ویژگی|کاربرد|مثال|
|---|---|---|
|`aria-label`|تعیین نام مستقیم|`aria-label="Close"`|
|`aria-labelledby`|تعیین نام با ارجاع به ID|`aria-labelledby="title"`|
|`aria-describedby`|اتصال توضیحات تکمیلی|`aria-describedby="help"`|
|`aria-hidden`|پنهان کردن از فناوری کمکی|`aria-hidden="true"`|
|`aria-expanded`|اعلام وضعیت باز یا بسته|`aria-expanded="false"`|
|`aria-live`|اعلام تغییرات پویا|`aria-live="polite"`|
|`aria-current`|مشخص کردن مورد فعلی|`aria-current="page"`|
|`aria-invalid`|اعلام نامعتبر بودن ورودی|`aria-invalid="true"`|
|`aria-controls`|معرفی عنصری که کنترل می‌شود|`aria-controls="menu"`|
|`aria-selected`|اعلام گزینه انتخاب‌شده|`aria-selected="true"`|

### **12.1. تفاوت Attributeهای عمومی و Role**

در ARIA دو مفهوم مهم وجود دارد:

**ARIA Attributes:** ویژگی‌هایی که اطلاعاتی درباره نام، وضعیت، توضیحات و رفتار مورد انتظار عناصر ارائه می‌دهند.

**ARIA Roles:** نقش‌هایی که نوع و کاربرد یک عنصر را برای فناوری‌های کمکی مشخص می‌کنند.

مثال:

```
<div
    role="alert"
    aria-live="assertive"
>
    Your payment has failed.
</div>
```

در این مثال:

- `role="alert"` نقش عنصر را مشخص می‌کند.
    
- `aria-live="assertive"` اولویت اعلام تغییرات را مشخص می‌کند.
    

## **13. اشتباهات رایج در استفاده از ARIA**

### **اشتباه 1: استفاده از ARIA به جای عناصر واقعی HTML**

روش نامناسب:

```
<div role="button">
    Save
</div>
```

روش بهتر:

```
<button type="button">
    Save
</button>
```

### **اشتباه 2: استفاده از aria-label برای عناصر دارای نام واضح**

روش غیرضروری:

```
<button aria-label="Save">
    Save
</button>
```

روش ساده‌تر:

```
<button>
    Save
</button>
```

### **اشتباه 3: استفاده از aria-hidden برای محتوای مهم**

روش نامناسب:

```
<p aria-hidden="true">
    Important account information.
</p>
```

در این حالت، کاربران Screen Reader ممکن است اطلاعات مهم را دریافت نکنند.

### **اشتباه 4: عدم هماهنگی aria-expanded با وضعیت واقعی عنصر**

روش نامناسب:

```
<button aria-expanded="false">
    Open Menu
</button>

<nav>
    <a href="/">Home</a>
</nav>
```

اگر منو باز باشد اما مقدار `aria-expanded` همچنان `false` باقی بماند، اطلاعات اشتباهی به فناوری‌های کمکی ارائه می‌شود.

### **اشتباه 5: استفاده بیش از حد از aria-live**

اگر تمام پیام‌های صفحه با `aria-live="assertive"` اعلام شوند، تجربه کاربری Screen Reader مختل می‌شود.

برای پیام‌های عادی از `polite` استفاده کنید و `assertive` را به موارد واقعاً فوری محدود کنید.

### **اشتباه 6: ارجاع به ID ناموجود**

روش نامناسب:

```
<input
    type="text"
    aria-describedby="usernameHelp"
>
```

در این مثال، اگر عنصری با `id="usernameHelp"` وجود نداشته باشد، ارتباط موردنظر برقرار نمی‌شود.

روش صحیح:

```
<input
    type="text"
    id="username"
    aria-describedby="usernameHelp"
>

<p id="usernameHelp">
    Enter your username.
</p>
```

### **اشتباه 7: تصور اینکه ARIA رفتار تعاملی ایجاد می‌کند**

این کد:

```
<div role="button" tabindex="0">
    Submit
</div>
```

به تنهایی رفتار کامل یک دکمه را ایجاد نمی‌کند.

برای پشتیبانی مناسب باید رفتارهای صفحه‌کلید و فعال‌سازی نیز پیاده‌سازی شوند.

در بیشتر موارد استفاده از `button` بهتر است.

## **14. نکات کلیدی و مهم فصل**

- ARIA مخفف Accessible Rich Internet Applications است.
    
- ARIA اطلاعات بیشتری به فناوری‌های کمکی ارائه می‌دهد.
    
- ARIA معمولاً ظاهر بصری صفحه را تغییر نمی‌دهد.
    
- اولین قانون ARIA استفاده از عناصر واقعی HTML در صورت امکان است.
    
- `aria-label` برای تعیین نام مستقیم یک عنصر استفاده می‌شود.
    
- `aria-labelledby` نام عنصر را از متن عنصر دیگری دریافت می‌کند.
    
- `aria-describedby` برای اتصال توضیحات تکمیلی استفاده می‌شود.
    
- `aria-hidden="true"` عنصر را از Accessibility Tree پنهان می‌کند.
    
- `aria-expanded` وضعیت باز یا بسته بودن یک بخش را مشخص می‌کند.
    
- `role` نقش یک عنصر را برای فناوری‌های کمکی مشخص می‌کند.
    
- `aria-live` تغییرات محتوای پویا را اعلام می‌کند.
    
- `polite` برای تغییرات معمولی مناسب‌تر است.
    
- `assertive` برای پیام‌های فوری استفاده می‌شود.
    
- `aria-current` مورد فعلی در یک مجموعه را مشخص می‌کند.
    
- `aria-invalid` وضعیت نامعتبر بودن یک ورودی را اعلام می‌کند.
    
- `aria-controls` ارتباط یک کنترل با عنصر تحت کنترل را مشخص می‌کند.
    
- `aria-selected` گزینه انتخاب‌شده در کنترل‌های مناسب را مشخص می‌کند.
    
- ARIA به تنهایی رفتارهای تعاملی را پیاده‌سازی نمی‌کند.
    
- مقدار ویژگی‌های ARIA باید با وضعیت واقعی رابط کاربری هماهنگ باشد.
    

## **15. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|ARIA|دسترس‌پذیری برنامه‌های غنی وب|
|Accessible Name|نام قابل دسترس|
|Accessible Description|توضیح قابل دسترس|
|ARIA Attribute|ویژگی ARIA|
|ARIA Role|نقش ARIA|
|Assistive Technology|فناوری کمکی|
|Screen Reader|صفحه‌خوان|
|Accessibility Tree|درخت دسترس‌پذیری|
|Dynamic Content|محتوای پویا|
|Live Region|ناحیه اعلام تغییرات|
|Polite|اعلام با اولویت عادی|
|Assertive|اعلام فوری|
|Expanded|باز یا گسترش‌یافته|
|Collapsed|بسته یا جمع‌شده|
|Current|مورد فعلی|
|Selected|انتخاب‌شده|
|Invalid|نامعتبر|
|Tab Interface|رابط مبتنی بر زبانه|
|Accordion|بخش آکاردئونی|
|Dropdown|منوی بازشونده|
|Semantic HTML|HTML معنایی|

## **16. تمرین‌های فصل**

### **تمرین 1: نام‌گذاری دکمه با aria-label**

یک دکمه بسازید که فقط شامل علامت X باشد، اما نام قابل دسترس آن `Close Dialog` باشد.

**پاسخ:**

```
<button type="button" aria-label="Close Dialog">
    X
</button>
```

### **تمرین 2: استفاده از aria-labelledby**

یک Heading با متن `Shopping Cart` بسازید و آن را به یک فهرست متصل کنید.

**پاسخ:**

```
<h2 id="cartTitle">
    Shopping Cart
</h2>

<ul aria-labelledby="cartTitle">
    <li>Laptop</li>
    <li>Mouse</li>
    <li>Keyboard</li>
</ul>
```

### **تمرین 3: استفاده از aria-describedby**

یک ورودی رمز عبور ایجاد کنید که توضیح آن حداقل شامل 8 کاراکتر بودن رمز عبور باشد.

**پاسخ:**

```
<label for="password">
    Password:
</label>

<input
    type="password"
    id="password"
    aria-describedby="passwordHelp"
>

<p id="passwordHelp">
    Password must contain at least 8 characters.
</p>
```

### **تمرین 4: استفاده از aria-hidden**

یک دکمه حذف بسازید که آیکون سطل زباله آن برای Screen Reader خوانده نشود.

**پاسخ:**

```
<button type="button" aria-label="Delete item">
    <span aria-hidden="true">
        🗑
    </span>
</button>
```

### **تمرین 5: ساخت منوی بازشونده**

یک دکمه بسازید که با کلیک روی آن منو باز و بسته شود. وضعیت آن نیز با `aria-expanded` مشخص شود.

**پاسخ:**

```
<button
    id="menuButton"
    type="button"
    aria-expanded="false"
    aria-controls="menu"
>
    Open Menu
</button>

<nav id="menu" hidden>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<script>
    const button = document.getElementById("menuButton");
    const menu = document.getElementById("menu");

    button.addEventListener("click", function () {
        const isOpen =
            button.getAttribute("aria-expanded") === "true";

        button.setAttribute(
            "aria-expanded",
            String(!isOpen)
        );

        menu.hidden = isOpen;
    });
</script>
```

### **تمرین 6: اعلام پیام با aria-live**

یک دکمه بسازید که با کلیک روی آن پیام `Your changes have been saved.` در یک ناحیه زنده نمایش داده شود.

**پاسخ:**

```
<button type="button" id="saveButton">
    Save
</button>

<p id="saveStatus" aria-live="polite"></p>

<script>
    const button = document.getElementById("saveButton");
    const status = document.getElementById("saveStatus");

    button.addEventListener("click", function () {
        status.textContent =
            "Your changes have been saved.";
    });
</script>
```

### **تمرین 7: مشخص کردن صفحه فعلی**

یک منوی ناوبری بسازید که صفحه Home به عنوان صفحه فعلی مشخص شده باشد.

**پاسخ:**

```
<nav aria-label="Main Navigation">

    <a href="/" aria-current="page">
        Home
    </a>

    <a href="/about">
        About
    </a>

    <a href="/contact">
        Contact
    </a>

</nav>
```

### **تمرین 8: اعلام خطای فرم**

یک فیلد ایمیل ایجاد کنید که در صورت نامعتبر بودن، پیام خطا را با Screen Reader قابل دسترس کند.

**پاسخ:**

```
<label for="email">
    Email Address:
</label>

<input
    type="email"
    id="email"
    aria-invalid="true"
    aria-describedby="emailError"
>

<p id="emailError">
    Please enter a valid email address.
</p>
```

## **17. Mini Project: ساخت فرم ثبت‌نام با ARIA**

در این پروژه یک فرم ثبت‌نام می‌سازیم که از ویژگی‌های مختلف ARIA برای بهبود دسترس‌پذیری استفاده می‌کند.

### **امکانات پروژه**

- استفاده از Semantic HTML
    
- تعیین نام و توضیحات فرم
    
- استفاده از Label برای ورودی‌ها
    
- اتصال توضیحات به ورودی‌ها
    
- اعلام خطا با `aria-invalid`
    
- اعلام پیام‌های پویا با `aria-live`
    
- استفاده از `aria-expanded` برای نمایش قوانین رمز عبور
    
- پشتیبانی از صفحه‌کلید
    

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

    <title>Accessible Registration Form</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 40px auto;
            padding: 20px;
            line-height: 1.6;
        }

        label {
            display: block;
            margin-top: 15px;
        }

        input {
            width: 100%;
            padding: 10px;
            box-sizing: border-box;
        }

        button {
            margin-top: 15px;
            padding: 10px 15px;
            cursor: pointer;
        }

        input:focus,
        button:focus {
            outline: 3px solid orange;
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

    <main>

        <h1 id="formTitle">
            Create an Account
        </h1>

        <p id="formDescription">
            Complete the form to create your account.
        </p>

        <form
            id="registerForm"
            aria-labelledby="formTitle"
            aria-describedby="formDescription"
        >

            <label for="username">
                Username:
            </label>

            <input
                type="text"
                id="username"
                name="username"
                required
                aria-describedby="usernameHelp usernameError"
            >

            <p id="usernameHelp">
                Choose a unique username.
            </p>

            <p
                id="usernameError"
                class="error"
            ></p>

            <label for="email">
                Email Address:
            </label>

            <input
                type="email"
                id="email"
                name="email"
                required
                aria-describedby="emailError"
            >

            <p
                id="emailError"
                class="error"
            ></p>

            <label for="password">
                Password:
            </label>

            <input
                type="password"
                id="password"
                name="password"
                required
                aria-describedby="passwordHelp passwordError"
            >

            <button
                type="button"
                id="passwordHelpButton"
                aria-expanded="false"
                aria-controls="passwordHelp"
            >
                Show Password Rules
            </button>

            <div id="passwordHelp" hidden>
                <p>
                    Password must contain at least 8 characters.
                </p>
            </div>

            <p
                id="passwordError"
                class="error"
            ></p>

            <button type="submit">
                Create Account
            </button>

            <p
                id="formStatus"
                aria-live="polite"
            ></p>

        </form>

    </main>

    <script>
        const form = document.getElementById("registerForm");

        const username = document.getElementById("username");
        const email = document.getElementById("email");
        const password = document.getElementById("password");

        const passwordHelpButton =
            document.getElementById("passwordHelpButton");

        const passwordHelp =
            document.getElementById("passwordHelp");

        const formStatus =
            document.getElementById("formStatus");

        passwordHelpButton.addEventListener("click", function () {
            const isExpanded =
                passwordHelpButton.getAttribute("aria-expanded") === "true";

            passwordHelpButton.setAttribute(
                "aria-expanded",
                String(!isExpanded)
            );

            passwordHelp.hidden = isExpanded;

            passwordHelpButton.textContent = isExpanded
                ? "Show Password Rules"
                : "Hide Password Rules";
        });

        form.addEventListener("submit", function (event) {
            event.preventDefault();

            let isValid = true;

            const fields = [
                username,
                email,
                password
            ];

            fields.forEach(function (field) {
                field.setAttribute("aria-invalid", "false");
            });

            document.getElementById("usernameError").textContent = "";
            document.getElementById("emailError").textContent = "";
            document.getElementById("passwordError").textContent = "";

            formStatus.textContent = "";

            if (username.value.trim() === "") {
                username.setAttribute("aria-invalid", "true");

                document.getElementById("usernameError").textContent =
                    "Username is required.";

                isValid = false;
            }

            if (!email.validity.valid) {
                email.setAttribute("aria-invalid", "true");

                document.getElementById("emailError").textContent =
                    "Please enter a valid email address.";

                isValid = false;
            }

            if (password.value.length < 8) {
                password.setAttribute("aria-invalid", "true");

                document.getElementById("passwordError").textContent =
                    "Password must contain at least 8 characters.";

                isValid = false;
            }

            if (!isValid) {
                const firstInvalidField =
                    form.querySelector('[aria-invalid="true"]');

                firstInvalidField.focus();

                formStatus.textContent =
                    "Please correct the errors in the form.";

                return;
            }

            formStatus.textContent =
                "Your account has been created successfully.";
        });
    </script>

</body>
</html>
```

### **بررسی ویژگی‌های ARIA در پروژه**

|ویژگی|محل استفاده|هدف|
|---|---|---|
|`aria-labelledby`|فرم|تعیین نام فرم|
|`aria-describedby`|فرم و ورودی‌ها|اتصال توضیحات|
|`aria-expanded`|دکمه قوانین رمز|اعلام وضعیت باز یا بسته|
|`aria-controls`|دکمه قوانین رمز|معرفی بخش تحت کنترل|
|`aria-invalid`|ورودی‌ها|اعلام اعتبار ورودی|
|`aria-live`|پیام وضعیت|اعلام تغییرات پویا|

**نکته تکمیلی:** این پروژه یک نمونه آموزشی سمت مرورگر است. برای ثبت‌نام واقعی باید اطلاعات در سمت سرور نیز اعتبارسنجی و ذخیره شوند.

## **18. سوالات ارزیابی فصل**

1. ARIA مخفف چیست؟
    
2. ARIA چه کاربردی در HTML دارد؟
    
3. آیا ویژگی‌های ARIA ظاهر صفحه را تغییر می‌دهند؟
    
4. اولین قانون ARIA چیست؟
    
5. چرا استفاده از `button` بهتر از `div role="button"` است؟
    
6. ویژگی `aria-label` چه کاربردی دارد؟
    
7. تفاوت `aria-label` و `aria-labelledby` چیست؟
    
8. ویژگی `aria-describedby` چه کاری انجام می‌دهد؟
    
9. چه تفاوتی بین Accessible Name و Accessible Description وجود دارد؟
    
10. ویژگی `aria-hidden` چه کاربردی دارد؟
    
11. تفاوت `aria-hidden` و `hidden` چیست؟
    
12. چرا نباید عناصر تعاملی مهم را با `aria-hidden` پنهان کنیم؟
    
13. ویژگی `aria-expanded` چه چیزی را مشخص می‌کند؟
    
14. تفاوت مقادیر `true` و `false` در `aria-expanded` چیست؟
    
15. ویژگی `role` چه کاربردی دارد؟
    
16. نقش `alert` برای چه پیام‌هایی استفاده می‌شود؟
    
17. تفاوت `alert` و `status` چیست؟
    
18. نقش‌های `tab`، `tablist` و `tabpanel` چه کاربردی دارند؟
    
19. ویژگی `aria-live` چیست؟
    
20. تفاوت `polite` و `assertive` چیست؟
    
21. چرا بهتر است عنصر دارای `aria-live` از ابتدا در صفحه وجود داشته باشد؟
    
22. ویژگی `aria-current` چه کاربردی دارد؟
    
23. تفاوت `aria-current` و `aria-selected` چیست؟
    
24. ویژگی `aria-invalid` چه کاربردی دارد؟
    
25. آیا `aria-invalid` به تنهایی اعتبارسنجی انجام می‌دهد؟
    
26. ویژگی `aria-controls` چه کاربردی دارد؟
    
27. آیا ARIA به تنهایی رفتار تعاملی عناصر را ایجاد می‌کند؟
    
28. چرا باید مقدار ویژگی‌های ARIA با وضعیت واقعی صفحه هماهنگ باشد؟
    
29. در چه شرایطی استفاده از `aria-label` مناسب است؟
    
30. چرا استفاده بیش از حد از ARIA می‌تواند مشکل‌ساز باشد؟
    

## **19. جمع‌بندی نهایی**

در این فصل با ARIA و مهم‌ترین ویژگی‌های آن آشنا شدیم.

ARIA ابزاری برای تکمیل اطلاعات معنایی HTML است و به فناوری‌های کمکی کمک می‌کند عناصر، وضعیت‌ها و تغییرات رابط کاربری را بهتر درک کنند.

مهم‌ترین ویژگی‌هایی که بررسی کردیم:

- `aria-label`: تعیین نام قابل دسترس
    
- `aria-labelledby`: تعیین نام از طریق یک عنصر دیگر
    
- `aria-describedby`: اتصال توضیحات تکمیلی
    
- `aria-hidden`: پنهان کردن محتوا از فناوری‌های کمکی
    
- `aria-expanded`: اعلام وضعیت باز یا بسته بودن
    
- `role`: تعیین نقش عنصر
    
- `aria-live`: اعلام تغییرات محتوای پویا
    
- `aria-current`: مشخص کردن مورد فعلی
    
- `aria-invalid`: اعلام نامعتبر بودن ورودی
    
- `aria-controls`: مشخص کردن عنصر تحت کنترل
    
- `aria-selected`: مشخص کردن گزینه انتخاب‌شده
    

**مهم‌ترین اصل این فصل:** ابتدا HTML معنایی و استاندارد را به کار ببرید؛ سپس در صورت نیاز از ARIA برای تکمیل اطلاعات دسترس‌پذیری استفاده کنید.

---