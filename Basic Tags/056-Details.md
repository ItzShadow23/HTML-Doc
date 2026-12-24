# **فصل 56 - HTML Details and Summary**

## **1. مقدمه**

در طراحی صفحات وب، گاهی لازم است بخشی از اطلاعات را به کاربر نمایش دهیم، اما نمی‌خواهیم تمام محتوا از ابتدا در صفحه قابل مشاهده باشد.

برای مثال:

- بخش پرسش‌های متداول (FAQ)
    
- نمایش پاسخ هر سؤال با کلیک روی عنوان آن
    
- نمایش توضیحات تکمیلی یک محصول
    
- نمایش اطلاعات بیشتر درباره یک موضوع
    
- مخفی‌کردن محتوای طولانی برای خلوت‌تر شدن صفحه
    
- ساخت منوهای باز و بسته‌شونده (Accordion)
    

HTML برای پیاده‌سازی چنین قابلیت‌هایی دو عنصر کاربردی دارد:

- `<details>` برای ایجاد یک بخش باز و بسته‌شونده.
    
- `<summary>` برای تعیین عنوان قابل مشاهده و قابل کلیک آن بخش.
    

یکی از مزایای مهم این عناصر این است که مرورگر رفتار باز و بسته شدن آن‌ها را به‌صورت داخلی مدیریت می‌کند و برای استفاده معمول از آن‌ها نیازی به JavaScript نداریم.

## **2. عنصر** `<details>` **چیست؟**

عنصر `<details>` یک بخش تعاملی ایجاد می‌کند که کاربر می‌تواند محتوای داخل آن را نمایش دهد یا مخفی کند.

به‌طور پیش‌فرض:

- محتوای داخل Details مخفی است.
    
- عنوان آن قابل مشاهده است.
    
- کاربر با کلیک روی عنوان می‌تواند بخش را باز یا بسته کند.
    
- مرورگر یک علامت کوچک، معمولاً به شکل مثلث، کنار عنوان نمایش می‌دهد.
    

ساختار پایه:

```
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML is the standard language
        for creating web pages.
    </p>
</details>
```

در این مثال:

- `<details>` کل بخش باز و بسته‌شونده را ایجاد می‌کند.
    
- `<summary>` عنوان بخش را مشخص می‌کند.
    
- `<p>` محتوایی است که هنگام بازشدن Details نمایش داده می‌شود.
    

## **3. عنصر** `<summary>` **چیست؟**

عنصر `<summary>` عنوان قابل مشاهده برای یک عنصر `<details>` را تعریف می‌کند.

کاربر با کلیک روی Summary می‌تواند محتوای Details را باز یا بسته کند.

مثال:

```
<details>
    <summary>About CSS</summary>

    <p>
        CSS is used to style HTML documents.
    </p>
</details>
```

در این مثال، عبارت `About CSS` عنوان قابل کلیک است.

### **3.1. قوانین استفاده از Summary**

- عنصر `<summary>` باید اولین فرزند مستقیم `<details>` باشد.
    
- هر Details معمولاً یک Summary برای عنوان اصلی خود دارد.
    
- محتوای بعد از Summary داخل بخش باز و بسته‌شونده قرار می‌گیرد.
    
- می‌توان داخل Summary از محتوای متنی و عناصر مجاز Inline استفاده کرد.
    

مثال:

```
<details>
    <summary>
        <strong>HTML Tutorial</strong>
        <span> - Beginner Level</span>
    </summary>

    <p>
        Learn the fundamentals of HTML.
    </p>
</details>
```

### **3.2. اگر Summary وجود نداشته باشد چه اتفاقی می‌افتد؟**

اگر عنصر `<summary>` را داخل Details قرار ندهیم، مرورگر معمولاً یک عنوان پیش‌فرض مانند `Details` نمایش می‌دهد.

مثال:

```
<details>
    <p>
        This is additional information.
    </p>
</details>
```

با وجود اینکه این ساختار معتبر است، بهتر است همیشه Summary مشخص و معناداری تعریف کنیم تا کاربر بداند با بازکردن بخش چه اطلاعاتی مشاهده خواهد کرد.

## **4. نحوه عملکرد Details و Summary**

مرورگر رفتار باز و بسته شدن این عناصر را مدیریت می‌کند.

فرایند کار به این شکل است:

1. صفحه بارگذاری می‌شود.
    
2. مرورگر محتوای Details را بررسی می‌کند.
    
3. اگر ویژگی `open` وجود نداشته باشد، محتوای اصلی مخفی می‌ماند.
    
4. عنوان Summary نمایش داده می‌شود.
    
5. کاربر روی Summary کلیک می‌کند.
    
6. وضعیت Details تغییر می‌کند.
    
7. محتوای داخلی نمایش داده یا مخفی می‌شود.
    

مثال:

```
<details>
    <summary>Click to see more</summary>

    <p>
        This content is hidden by default.
    </p>
</details>
```

نکته مهم: باز و بسته شدن Details به‌صورت بومی توسط مرورگر انجام می‌شود و برای رفتار اصلی آن نیازی به نوشتن Event Listener یا JavaScript نداریم.

## **5. باز بودن Details به‌صورت پیش‌فرض**

به‌طور پیش‌فرض، عنصر Details هنگام بارگذاری صفحه بسته است.

اما اگر بخواهیم محتوای آن از همان ابتدا نمایش داده شود، می‌توانیم از ویژگی `open` استفاده کنیم.

### **5.1. استفاده از Open**

```
<details open>
    <summary>What is HTML?</summary>

    <p>
        HTML is the standard language
        for creating web pages.
    </p>
</details>
```

در این مثال:

- Details از ابتدا باز است.
    
- محتوای داخلی نمایش داده می‌شود.
    
- کاربر همچنان می‌تواند آن را ببندد.
    

### **5.2. تفاوت حالت باز و بسته**

|وضعیت|ویژگی Open|محتوای داخلی|
|---|---|---|
|بسته|وجود ندارد|مخفی|
|باز|وجود دارد|قابل مشاهده|

### **5.3. بررسی وضعیت با CSS**

می‌توانیم با استفاده از Attribute Selector وضعیت باز بودن Details را بررسی کنیم.

```
details[open] {
    background-color: #f1f1f1;
}
```

در این مثال:

- `details` تمام عناصر Details را انتخاب می‌کند.
    
- `[open]` فقط عناصری را انتخاب می‌کند که ویژگی Open دارند.
    
- با بازشدن Details، رنگ پس‌زمینه تغییر می‌کند.
    

## **6. ساخت Accordion با Details**

**Accordion** یک الگوی رابط کاربری است که از چند بخش باز و بسته‌شونده تشکیل شده است.

در بسیاری از Accordionها، فقط یک بخش در هر لحظه باز می‌ماند.

برای ساخت چنین ساختاری می‌توانیم چند عنصر Details را با ویژگی `name` در یک گروه قرار دهیم.

### **6.1. استفاده از Name**

```
<details name="faq">
    <summary>What is HTML?</summary>

    <p>
        HTML is a markup language.
    </p>
</details>

<details name="faq">
    <summary>What is CSS?</summary>

    <p>
        CSS is a style sheet language.
    </p>
</details>

<details name="faq">
    <summary>What is JavaScript?</summary>

    <p>
        JavaScript is a programming language.
    </p>
</details>
```

در این مثال:

- هر سه Details دارای `name="faq"` هستند.
    
- این عناصر در یک گروه قرار می‌گیرند.
    
- وقتی کاربر یکی از آن‌ها را باز کند، سایر موارد باز همان گروه به‌صورت خودکار بسته می‌شوند.
    

### **6.2. تفاوت Details معمولی و Accordion**

|ویژگی|Details معمولی|Details گروه‌بندی‌شده|
|---|---|---|
|ویژگی Name|اختیاری|یکسان در گروه|
|تعداد بخش‌های باز|چند مورد|حداکثر یک مورد در گروه|
|نیاز به JavaScript|خیر|خیر|
|رفتار خودکار|مستقل|هماهنگ با گروه|

### **6.3. ساخت چند گروه مستقل**

می‌توانیم در یک صفحه چند گروه Accordion داشته باشیم.

```
<h2>HTML Questions</h2>

<details name="html-faq">
    <summary>What is HTML?</summary>
    <p>HTML defines the structure of web pages.</p>
</details>

<details name="html-faq">
    <summary>What is an HTML element?</summary>
    <p>An element is a component of an HTML document.</p>
</details>

<h2>CSS Questions</h2>

<details name="css-faq">
    <summary>What is CSS?</summary>
    <p>CSS controls the appearance of web pages.</p>
</details>

<details name="css-faq">
    <summary>What is Flexbox?</summary>
    <p>Flexbox is a one-dimensional CSS layout system.</p>
</details>
```

در این ساختار:

- موارد مربوط به HTML یک گروه هستند.
    
- موارد مربوط به CSS گروه دیگری هستند.
    
- بازشدن یک مورد در گروه HTML روی گروه CSS تأثیری ندارد.
    

**نکته:** ویژگی `name` در Details یک قابلیت نسبتاً جدید است. در مرورگرهای قدیمی‌تر ممکن است گروه‌بندی خودکار پشتیبانی نشود و چند بخش بتوانند هم‌زمان باز بمانند.

## **7. استایل‌دهی Details و Summary با CSS**

می‌توانیم عناصر Details و Summary را مانند سایر عناصر HTML با CSS استایل‌دهی کنیم.

موارد قابل تغییر:

- رنگ پس‌زمینه
    
- رنگ متن
    
- اندازه فونت
    
- فاصله داخلی و خارجی
    
- Border
    
- Border Radius
    
- نشانگر باز و بسته شدن
    
- ظاهر حالت باز و بسته
    

### **7.1. استایل‌دهی Details**

```
<style>
    details {
        border: 1px solid #cccccc;
        border-radius: 5px;
        padding: 8px 16px;
        margin-bottom: 8px;
    }
</style>
```

در این مثال:

- `border` حاشیه ایجاد می‌کند.
    
- `border-radius` گوشه‌ها را گرد می‌کند.
    
- `padding` فاصله داخلی را مشخص می‌کند.
    
- `margin-bottom` فاصله بین بخش‌ها را تعیین می‌کند.
    

### **7.2. استایل‌دهی Summary**

```
summary {
    font-weight: bold;
    cursor: pointer;
}
```

توضیحات:

- `font-weight: bold` عنوان را ضخیم می‌کند.
    
- `cursor: pointer` هنگام قرارگیری نشانگر ماوس روی عنوان، شکل آن را به Pointer تغییر می‌دهد.
    

### **7.3. استایل‌دهی حالت باز**

برای انتخاب Details در حالت باز از Selector زیر استفاده می‌کنیم:

```
details[open] {
    background-color: #f1f1f1;
}
```

این استایل فقط زمانی اعمال می‌شود که ویژگی `open` روی Details وجود داشته باشد.

### **7.4. استایل‌دهی کامل**

```
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML is the standard language for creating web pages.
    </p>
</details>

<style>
    details {
        border: 1px solid #cccccc;
        border-radius: 8px;
        padding: 12px 16px;
        margin-bottom: 10px;
        background-color: white;
    }

    summary {
        font-weight: bold;
        cursor: pointer;
        color: #222;
    }

    details[open] {
        background-color: #f1f1f1;
    }

    details p {
        margin-bottom: 0;
        line-height: 1.7;
    }
</style>
```

## **8. تغییر نشانگر Details با CSS**

مرورگر به‌صورت پیش‌فرض یک علامت کوچک در کنار Summary نمایش می‌دهد.

این علامت معمولاً به شکل مثلث است:

- وقتی Details بسته باشد، مثلث به سمت راست اشاره می‌کند.
    
- وقتی Details باز باشد، مثلث به سمت پایین اشاره می‌کند.
    

این نشانگر در CSS با مفهوم **Marker** شناخته می‌شود.

### **8.1. استایل‌دهی با ::marker**

برای تغییر رنگ نشانگر می‌توانیم از Pseudo-element به نام `::marker` استفاده کنیم.

```
summary::marker {
    color: #04AA6D;
}
```

این کد رنگ نشانگر Summary را تغییر می‌دهد.

### **8.2. تغییر اندازه و رنگ نشانگر**

```
summary::marker {
    color: #04AA6D;
    font-size: 20px;
}
```

### **8.3. حذف نشانگر پیش‌فرض**

اگر بخواهیم نشانگر پیش‌فرض مرورگر را حذف کنیم، می‌توانیم از `list-style` استفاده کنیم.

```
summary {
    list-style: none;
}
```

یا:

```
summary::-webkit-details-marker {
    display: none;
}
```

نکته: روش دوم مخصوص مرورگرهای مبتنی بر WebKit و Blink است و برای همه مرورگرها یکسان نیست. استفاده از `list-style: none` روش عمومی‌تری است، اما برای سازگاری باید خروجی را در مرورگرهای هدف بررسی کنیم.

### **8.4. ساخت نشانگر سفارشی با CSS**

می‌توانیم به‌جای نشانگر پیش‌فرض، از یک علامت سفارشی استفاده کنیم.

```
<details>
    <summary>More Information</summary>

    <p>
        This is additional information.
    </p>
</details>

<style>
    summary {
        list-style: none;
        cursor: pointer;
    }

    summary::before {
        content: "+";
        display: inline-block;
        width: 20px;
        font-weight: bold;
    }

    details[open] summary::before {
        content: "-";
    }
</style>
```

در این مثال:

- هنگام بسته‌بودن Details علامت `+` نمایش داده می‌شود.
    
- هنگام بازبودن Details علامت `-` نمایش داده می‌شود.
    
- تغییر علامت بدون JavaScript انجام می‌شود.
    

## **9. ساخت FAQ با Details و Summary**

یکی از رایج‌ترین کاربردهای Details و Summary، ساخت بخش پرسش‌های متداول یا FAQ است.

**FAQ** مخفف Frequently Asked Questions است و به مجموعه‌ای از سؤال‌ها و پاسخ‌های رایج گفته می‌شود.

### **9.1. ساختار ساده FAQ**

```
<section>
    <h2>Frequently Asked Questions</h2>

    <details>
        <summary>What is HTML?</summary>
        <p>HTML is a markup language.</p>
    </details>

    <details>
        <summary>What is CSS?</summary>
        <p>CSS is used to style web pages.</p>
    </details>

    <details>
        <summary>What is JavaScript?</summary>
        <p>JavaScript adds interactivity to web pages.</p>
    </details>
</section>
```

### **9.2. FAQ با Accordion**

```
<section>
    <h2>Frontend Development FAQ</h2>

    <details name="frontend-faq">
        <summary>What is Frontend Development?</summary>

        <p>
            Frontend Development focuses on the user interface
            and user experience of websites.
        </p>
    </details>

    <details name="frontend-faq">
        <summary>What is HTML?</summary>

        <p>
            HTML defines the structure of web pages.
        </p>
    </details>

    <details name="frontend-faq">
        <summary>What is CSS?</summary>

        <p>
            CSS controls the visual presentation of web pages.
        </p>
    </details>
</section>
```

در این مثال، به دلیل یکسان بودن ویژگی `name`، فقط یک سؤال از این گروه می‌تواند باز باشد.

## **10. استفاده از Details برای محتوای تو در تو**

می‌توانیم یک Details را داخل Details دیگری قرار دهیم.

این ساختار زمانی کاربرد دارد که اطلاعات دارای چند سطح باشند.

مثال:

```
<details>
    <summary>Frontend Development</summary>

    <p>
        Frontend Development is about building user interfaces.
    </p>

    <details>
        <summary>HTML</summary>

        <p>
            HTML defines the page structure.
        </p>
    </details>

    <details>
        <summary>CSS</summary>

        <p>
            CSS defines the page appearance.
        </p>
    </details>

    <details>
        <summary>JavaScript</summary>

        <p>
            JavaScript adds interactivity.
        </p>
    </details>

</details>
```

در این ساختار:

- Details بیرونی موضوع کلی را نمایش می‌دهد.
    
- Detailsهای داخلی زیرموضوع‌ها را مشخص می‌کنند.
    
- باز و بسته‌شدن هر بخش به‌صورت مستقل مدیریت می‌شود.
    

نکته: اگر برای Detailsهای تو در تو از `name` استفاده می‌کنید، گروه‌بندی آن‌ها را با دقت طراحی کنید تا رفتار مورد انتظار ایجاد شود.

## **11. مدیریت Details با JavaScript**

برای رفتار معمول Details به JavaScript نیاز نداریم؛ اما در برخی پروژه‌ها ممکن است بخواهیم وضعیت باز و بسته‌شدن آن را بررسی کنیم یا واکنش خاصی به تغییر وضعیت نشان دهیم.

### **11.1. بررسی وضعیت با ویژگی open**

ویژگی `open` در JavaScript نیز قابل دسترسی است.

```
<details id="myDetails">
    <summary>More Information</summary>

    <p>Additional content.</p>
</details>

<script>
    const details = document.getElementById("myDetails");

    console.log(details.open);
</script>
```

خروجی:

- اگر Details باز باشد: `true`
    
- اگر Details بسته باشد: `false`
    

### **11.2. باز و بسته کردن با JavaScript**

می‌توانیم مقدار ویژگی `open` را تغییر دهیم.

```
const details = document.getElementById("myDetails");

// Open
details.open = true;

// Close
details.open = false;
```

### **11.3. تغییر وضعیت با یک دکمه**

```
<button id="toggleBtn">Toggle Details</button>

<details id="myDetails">
    <summary>More Information</summary>

    <p>This is additional information.</p>
</details>

<script>
    const details = document.getElementById("myDetails");
    const button = document.getElementById("toggleBtn");

    button.addEventListener("click", () => {
        details.open = !details.open;
    });
</script>
```

در این مثال:

- اگر Details بسته باشد، دکمه آن را باز می‌کند.
    
- اگر Details باز باشد، دکمه آن را می‌بندد.
    
- عملگر `!` مقدار Boolean را معکوس می‌کند.
    

### **11.4. استفاده از رویداد Toggle**

عنصر Details دارای رویدادی به نام `toggle` است.

این رویداد زمانی اتفاق می‌افتد که وضعیت باز یا بسته بودن عنصر تغییر کند.

```
<details id="myDetails">
    <summary>More Information</summary>

    <p>Additional content.</p>
</details>

<script>
    const details = document.getElementById("myDetails");

    details.addEventListener("toggle", () => {
        console.log(details.open);
    });
</script>
```

در این مثال، پس از تغییر وضعیت Details، مقدار جدید `open` در Console نمایش داده می‌شود.

نکته: رویداد Toggle ممکن است در شرایطی که چند تغییر وضعیت سریع اتفاق می‌افتد، به‌صورت تجمیع‌شده (Coalesced) اجرا شود. بنابراین نباید آن را معادل یک رویداد جداگانه برای تک‌تک کلیک‌ها در نظر بگیریم.

### **11.5. نمایش پیام هنگام بازشدن**

```
<details id="myDetails">
    <summary>Open Information</summary>

    <p>Here is the information.</p>
</details>

<script>
    const details = document.getElementById("myDetails");

    details.addEventListener("toggle", () => {
        if (details.open) {
            console.log("Details opened");
        } else {
            console.log("Details closed");
        }
    });
</script>
```

## **12. دسترس‌پذیری Details و Summary (Accessibility)**

یکی از مزایای مهم Details و Summary، پشتیبانی داخلی مرورگر از دسترس‌پذیری است.

این عناصر بدون نیاز به کدنویسی اضافی، امکان تعامل با صفحه‌کلید و Screen Reader را فراهم می‌کنند.

### **12.1. پشتیبانی از صفحه‌کلید**

کاربر می‌تواند با استفاده از صفحه‌کلید با Details تعامل داشته باشد:

- با `Tab` به Summary منتقل شود.
    
- با `Enter` بخش را باز یا بسته کند.
    
- با `Space` نیز وضعیت آن را تغییر دهد.
    

### **12.2. پشتیبانی از Screen Reader**

Screen Reader می‌تواند اطلاعات مربوط به وضعیت Details را به کاربر اعلام کند.

برای مثال:

- بخش بسته است.
    
- بخش باز است.
    

بنابراین کاربر بدون نیاز به مشاهده نشانگر بصری نیز می‌تواند وضعیت آن را تشخیص دهد.

### **12.3. عنوان واضح و کوتاه**

عنوان Summary باید مشخص کند که محتوای پنهان‌شده چیست.

نامناسب:

```
<details>
    <summary>More</summary>

    <p>Information about our return policy.</p>
</details>
```

مناسب‌تر:

```
<details>
    <summary>What is the return policy?</summary>

    <p>
        Products can be returned within 30 days.
    </p>
</details>
```

عنوان دوم اطلاعات بیشتری درباره محتوای بخش در اختیار کاربر قرار می‌دهد.

### **12.4. از Summary برای دکمه‌های نامرتبط استفاده نکنید**

Summary باید عنوان بخش Details باشد، نه یک کنترل عمومی برای انجام عملیات نامرتبط.

برای مثال، اگر می‌خواهید کاربر یک فرم را ارسال کند، باید از `<button>` استفاده کنید، نه Summary.

## **13. تفاوت Details با Dialog و Popover**

این سه قابلیت می‌توانند اطلاعاتی را نمایش دهند که در ابتدا در معرض دید کاربر نیستند؛ اما کاربردهای متفاوتی دارند.

|ویژگی|Details|Dialog|Popover|
|---|---|---|---|
|هدف اصلی|محتوای باز و بسته‌شونده|پنجره تعاملی|محتوای شناور|
|نیاز به JavaScript|خیر|اختیاری|اختیاری|
|مسدودکردن صفحه|خیر|در حالت Modal بله|خیر|
|نمایش Backdrop|خیر|در حالت Modal بله|خیر|
|کاربرد رایج|FAQ و توضیحات|تأیید و فرم|منو و راهنما|
|باز و بسته‌شدن|با Summary|با متد یا فرمان|با کنترل Popover|

### **13.1. چه زمانی از Details استفاده کنیم؟**

- نمایش پرسش‌های متداول
    
- توضیحات تکمیلی
    
- نمایش جزئیات محصول
    
- محتوای آموزشی تاشونده
    
- بخش‌های طولانی و اختیاری
    

### **13.2. چه زمانی از Dialog استفاده کنیم؟**

- تأیید عملیات مهم
    
- نمایش فرم ورود
    
- دریافت اطلاعات از کاربر
    
- هشدارهای مهم
    
- نمایش پنجره Modal
    

### **13.3. چه زمانی از Popover استفاده کنیم؟**

- نمایش منوی شناور
    
- نمایش اطلاعات کمکی
    
- نمایش گزینه‌های بیشتر
    
- Tooltipهای تعاملی
    

## **14. نکات فنی و پیشرفته**

### **14.1. Details یک عنصر تعاملی بومی است**

یکی از مزایای اصلی Details این است که مرورگر خودش منطق باز و بسته‌شدن را مدیریت می‌کند.

در نتیجه:

- نیازی به نوشتن تابع JavaScript برای کلیک روی Summary نیست.
    
- نیازی به مدیریت دستی ویژگی Hidden نیست.
    
- وضعیت باز و بسته‌شدن با ویژگی `open` مشخص می‌شود.
    
- قابلیت‌های پایه صفحه‌کلید به‌صورت بومی پشتیبانی می‌شوند.
    

### **14.2. ویژگی Name و گروه‌بندی**

ویژگی `name` برای ایجاد گروه‌های Details استفاده می‌شود.

```
<details name="group-a">
    <summary>Item A</summary>
    <p>Content A</p>
</details>

<details name="group-a">
    <summary>Item B</summary>
    <p>Content B</p>
</details>

<details name="group-b">
    <summary>Item C</summary>
    <p>Content C</p>
</details>
```

در این مثال:

- Item A و Item B در یک گروه قرار دارند.
    
- Item C در گروه دیگری است.
    
- بازشدن Item B باعث بسته‌شدن Item A می‌شود.
    
- بازشدن Item C روی گروه اول تأثیری ندارد.
    

### **14.3. ویژگی Open یک Boolean Attribute است**

ویژگی `open` از نوع Boolean Attribute است.

یعنی وجود آن به معنای فعال‌بودن ویژگی است.

```
<details open>
    <summary>Information</summary>
    <p>Content</p>
</details>
```

حتی اگر مقدار زیر را بنویسیم، وجود Attribute به معنای فعال‌بودن آن است:

```
<details open="false">
    <summary>Information</summary>
    <p>Content</p>
</details>
```

این Details همچنان باز خواهد بود.

برای بسته‌بودن آن باید Attribute را کاملاً حذف کنیم:

```
<details>
    <summary>Information</summary>
    <p>Content</p>
</details>
```

### **14.4. استفاده از Details برای محتوای طولانی**

می‌توانیم محتوای طولانی را داخل Details قرار دهیم تا صفحه در ابتدا خلوت‌تر باشد.

```
<article>
    <h2>Introduction to HTML</h2>

    <p>
        HTML is the standard markup language
        for creating web pages.
    </p>

    <details>
        <summary>Read More</summary>

        <p>
            HTML provides a structure for web content
            using elements and attributes.
        </p>

        <p>
            It works together with CSS and JavaScript
            to create modern web applications.
        </p>
    </details>
</article>
```

### **14.5. انیمیشن باز و بسته‌شدن**

برای ایجاد انیمیشن روی محتوای Details می‌توان از قابلیت‌های جدید CSS مانند `interpolate-size` و `::details-content` استفاده کرد.

این قابلیت‌ها در همه مرورگرها به یک اندازه پشتیبانی نمی‌شوند؛ بنابراین باید سازگاری آن‌ها بررسی شود.

نمونه:

```
@supports (interpolate-size: allow-keywords) {
    :root {
        interpolate-size: allow-keywords;
    }

    details::details-content {
        height: 0;
        overflow: clip;
        transition:
            height 0.3s ease,
            content-visibility 0.3s ease;
        transition-behavior: allow-discrete;
    }

    details[open]::details-content {
        height: auto;
    }
}
```

در این مثال:

- `interpolate-size` امکان انیمیشن بین اندازه عددی و مقدارهای Intrinsic مانند `auto` را فراهم می‌کند.
    
- `::details-content` محتوای داخلی Details را هدف قرار می‌دهد.
    
- `transition` تغییرات را متحرک می‌کند.
    
- `@supports` بررسی می‌کند که مرورگر از قابلیت موردنیاز پشتیبانی می‌کند یا خیر.
    

برای پروژه‌های واقعی، بهتر است یک حالت پایه بدون انیمیشن نیز داشته باشیم تا در مرورگرهای قدیمی‌تر محتوا همچنان به‌درستی قابل مشاهده باشد.

## **15. اشتباهات رایج (Common Mistakes)**

### **15.1. قرار دادن Summary در جای اشتباه**

اشتباه:

```
<details>
    <p>Some content</p>

    <summary>More Information</summary>
</details>
```

بهتر:

```
<details>
    <summary>More Information</summary>

    <p>Some content</p>
</details>
```

Summary باید اولین فرزند مستقیم Details باشد.

### **15.2. استفاده از Details بدون Summary**

اگر Summary را حذف کنیم، مرورگر عنوان پیش‌فرض نمایش می‌دهد.

بهتر است همیشه عنوان معنادار تعریف کنیم.

### **15.3. تصور اینکه Details به JavaScript نیاز دارد**

برای باز و بسته‌شدن معمولی Details نیازی به JavaScript نیست.

استفاده از JavaScript فقط زمانی ضروری می‌شود که بخواهیم رفتارهای سفارشی ایجاد کنیم.

### **15.4. استفاده نادرست از Open**

اشتباه:

```
<details open="false">
    <summary>Information</summary>
    <p>Some content</p>
</details>
```

این بخش همچنان باز است.

برای بسته‌بودن، Attribute را حذف کنید.

### **15.5. استفاده از Nameهای متفاوت در یک Accordion**

اگر قصد دارید چند Details در یک گروه باشند، باید مقدار `name` آن‌ها یکسان باشد.

اشتباه:

```
<details name="faq-1">
    <summary>Question 1</summary>
</details>

<details name="faq-2">
    <summary>Question 2</summary>
</details>
```

این دو بخش در گروه‌های متفاوت قرار دارند.

### **15.6. استفاده از عنوان‌های مبهم**

عنوان‌هایی مانند `Click Here` یا `More` اطلاعات کافی درباره محتوای بخش ارائه نمی‌کنند.

بهتر است عنوانی انتخاب کنید که محتوای پنهان‌شده را توصیف کند.

### **15.7. استفاده از Summary برای عملیات نامرتبط**

Summary برای باز و بسته‌کردن Details است. برای ارسال فرم، حذف اطلاعات یا انجام عملیات دیگر باید از Button استفاده کنید.

### **15.8. استفاده بیش‌ازحد از Details**

اگر تمام محتوای صفحه داخل بخش‌های بسته‌شونده قرار بگیرد، ممکن است پیدا کردن اطلاعات برای کاربران دشوار شود.

فقط محتوای تکمیلی یا اختیاری را مخفی کنید.

## **16. نکات کلیدی (Key Notes)**

- `<details>` یک بخش باز و بسته‌شونده ایجاد می‌کند.
    
- `<summary>` عنوان قابل مشاهده و قابل کلیک Details است.
    
- Summary باید اولین فرزند مستقیم Details باشد.
    
- محتوای Details به‌صورت پیش‌فرض مخفی است.
    
- ویژگی `open` باعث نمایش محتوا از ابتدای بارگذاری صفحه می‌شود.
    
- وجود `open` به معنای فعال‌بودن آن است؛ مقدار `false` آن را غیرفعال نمی‌کند.
    
- مرورگر بدون JavaScript رفتار اصلی Details را مدیریت می‌کند.
    
- ویژگی `name` برای گروه‌بندی Detailsها استفاده می‌شود.
    
- Detailsهایی که Name یکسان دارند، می‌توانند رفتار Accordion داشته باشند.
    
- با بازشدن یک بخش از گروه، بخش باز دیگر همان گروه بسته می‌شود.
    
- می‌توان چند گروه مستقل Details در یک صفحه ایجاد کرد.
    
- برای استایل‌دهی حالت باز از `details[open]` استفاده می‌کنیم.
    
- برای تغییر نشانگر Summary می‌توان از `summary::marker` استفاده کرد.
    
- رویداد `toggle` هنگام تغییر وضعیت Details اجرا می‌شود.
    
- ویژگی `open` در JavaScript قابل خواندن و تغییر است.
    
- Details و Summary به‌صورت بومی از صفحه‌کلید و Screen Reader پشتیبانی می‌کنند.
    
- برای عنوان Summary بهتر است از متن کوتاه و معنادار استفاده کنیم.
    
- Details برای FAQ و محتوای تکمیلی مناسب است؛ Dialog و Popover کاربردهای متفاوتی دارند.
    

## **17. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Details|جزئیات|
|Summary|خلاصه یا عنوان|
|Accordion|بخش‌های باز و بسته‌شونده گروهی|
|FAQ|پرسش‌های متداول|
|Collapsible Content|محتوای تاشونده|
|Expand|باز کردن|
|Collapse|جمع یا بسته کردن|
|Open Attribute|ویژگی باز بودن|
|Name Attribute|ویژگی نام و گروه‌بندی|
|Boolean Attribute|ویژگی بولی|
|Marker|نشانگر|
|Pseudo-element|شبه‌عنصر|
|Attribute Selector|انتخابگر ویژگی|
|Toggle|تغییر وضعیت|
|Toggle Event|رویداد تغییر وضعیت|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Keyboard Navigation|پیمایش با صفحه‌کلید|
|Intrinsic Size|اندازه ذاتی عنصر|
|Content Visibility|وضعیت نمایش محتوا|
|Transition|انتقال و تغییر تدریجی|
|Browser Native|قابلیت داخلی مرورگر|

## **18. تمرین‌ها (Exercises)**

### **تمرین 1**

عنصر `<details>` چیست و چه کاربردی دارد؟

### **تمرین 2**

عنصر `<summary>` چه نقشی در Details دارد؟

### **تمرین 3**

چرا Summary باید اولین فرزند مستقیم Details باشد؟

### **تمرین 4**

اگر Summary را از داخل Details حذف کنیم، چه اتفاقی می‌افتد؟

### **تمرین 5**

چگونه می‌توان یک Details را از ابتدا باز نمایش داد؟

### **تمرین 6**

چرا مقدار `open="false"` باعث بسته‌شدن Details نمی‌شود؟

### **تمرین 7**

تفاوت Details معمولی با Accordion چیست؟

### **تمرین 8**

ویژگی `name` چه کاربردی دارد؟

### **تمرین 9**

چگونه می‌توان دو گروه Accordion مستقل ایجاد کرد؟

### **تمرین 10**

با CSS رنگ پس‌زمینه Details را فقط در حالت باز تغییر دهید.

### **تمرین 11**

با استفاده از `summary::marker` رنگ نشانگر Summary را تغییر دهید.

### **تمرین 12**

با استفاده از CSS یک علامت `+` در کنار Summary نمایش دهید و هنگام بازشدن Details آن را به `-` تغییر دهید.

### **تمرین 13**

ویژگی `open` را با JavaScript بررسی کنید.

### **تمرین 14**

با استفاده از JavaScript و رویداد `toggle` هنگام بازشدن Details پیام `Details Opened` و هنگام بسته‌شدن پیام `Details Closed` را در Console نمایش دهید.

### **تمرین 15**

یک بخش FAQ با حداقل 5 سؤال بسازید که فقط یک سؤال در هر لحظه باز باشد. برای طراحی آن از CSS استفاده کنید و نیازی به JavaScript نیست.

## **19. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

`<details>` برای ایجاد یک بخش تعاملی استفاده می‌شود که کاربر می‌تواند محتوای آن را باز یا بسته کند.

### **پاسخ تمرین 2**

`<summary>` عنوان قابل مشاهده و قابل کلیک برای Details را مشخص می‌کند.

### **پاسخ تمرین 3**

زیرا Summary باید عنوان اصلی و قابل تعامل Details باشد و مرورگر آن را به‌عنوان کنترل باز و بسته‌شدن بخش شناسایی می‌کند.

### **پاسخ تمرین 4**

مرورگر معمولاً عنوان پیش‌فرض `Details` را نمایش می‌دهد.

### **پاسخ تمرین 5**

با استفاده از ویژگی `open`:

```
<details open>
    <summary>Information</summary>
    <p>Additional information.</p>
</details>
```

### **پاسخ تمرین 6**

زیرا `open` یک Boolean Attribute است. وجود آن به معنای فعال‌بودن ویژگی است و مقدار متنی `false` آن را غیرفعال نمی‌کند.

### **پاسخ تمرین 7**

در Details معمولی هر بخش مستقل است و می‌توان چند بخش را هم‌زمان باز نگه داشت.

در Accordion گروه‌بندی‌شده با Name یکسان، با بازشدن یک بخش، بخش باز دیگر همان گروه بسته می‌شود.

### **پاسخ تمرین 8**

برای گروه‌بندی چند عنصر Details استفاده می‌شود.

```
<details name="faq">
    <summary>Question 1</summary>
</details>

<details name="faq">
    <summary>Question 2</summary>
</details>
```

### **پاسخ تمرین 9**

با استفاده از Nameهای متفاوت:

```
<details name="group-a">
    <summary>HTML</summary>
</details>

<details name="group-a">
    <summary>CSS</summary>
</details>

<details name="group-b">
    <summary>JavaScript</summary>
</details>

<details name="group-b">
    <summary>React</summary>
</details>
```

### **پاسخ تمرین 10**

```
details[open] {
    background-color: lightgray;
}
```

### **پاسخ تمرین 11**

```
summary::marker {
    color: green;
}
```

### **پاسخ تمرین 12**

```
summary {
    list-style: none;
    cursor: pointer;
}

summary::before {
    content: "+";
    display: inline-block;
    width: 20px;
}

details[open] summary::before {
    content: "-";
}
```

### **پاسخ تمرین 13**

```
const details = document.getElementById("myDetails");

console.log(details.open);
```

### **پاسخ تمرین 14**

```
<details id="myDetails">
    <summary>More Information</summary>
    <p>Additional content.</p>
</details>

<script>
    const details = document.getElementById("myDetails");

    details.addEventListener("toggle", () => {
        if (details.open) {
            console.log("Details Opened");
        } else {
            console.log("Details Closed");
        }
    });
</script>
```

### **پاسخ تمرین 15**

```
<section class="faq">

    <h2>Frequently Asked Questions</h2>

    <details name="faq">
        <summary>What is HTML?</summary>
        <p>HTML defines the structure of web pages.</p>
    </details>

    <details name="faq">
        <summary>What is CSS?</summary>
        <p>CSS controls the appearance of web pages.</p>
    </details>

    <details name="faq">
        <summary>What is JavaScript?</summary>
        <p>JavaScript adds interactivity to web pages.</p>
    </details>

    <details name="faq">
        <summary>What is React?</summary>
        <p>React is a JavaScript library for user interfaces.</p>
    </details>

    <details name="faq">
        <summary>What is Node.js?</summary>
        <p>Node.js is a JavaScript runtime environment.</p>
    </details>

</section>

<style>
    .faq {
        max-width: 600px;
        margin: 20px auto;
    }

    .faq details {
        border: 1px solid #ccc;
        border-radius: 8px;
        margin-bottom: 10px;
        padding: 15px;
    }

    .faq summary {
        font-weight: bold;
        cursor: pointer;
    }

    .faq details[open] {
        background-color: #f1f1f1;
    }

    .faq p {
        line-height: 1.7;
    }
</style>
```

## **20. پروژه کوچک (Mini Project)**

**عنوان پروژه: طراحی بخش FAQ برای یک وب‌سایت آموزشی**

یک بخش پرسش‌های متداول برای وب‌سایت آموزشی خود طراحی کنید.

الزامات پروژه:

1. ایجاد یک Section با عنوان FAQ.
    
2. استفاده از حداقل 8 عنصر Details.
    
3. استفاده از Summary برای عنوان هر سؤال.
    
4. قرار دادن پاسخ هر سؤال داخل Details.
    
5. استفاده از ویژگی `name` برای ساخت Accordion.
    
6. ایجاد حداقل 2 گروه مستقل پرسش و پاسخ.
    
7. استایل‌دهی Details با Border و Border Radius.
    
8. تغییر رنگ پس‌زمینه در حالت باز.
    
9. تغییر ظاهر نشانگر Summary.
    
10. استفاده از CSS برای ایجاد نشانگر سفارشی.
    
11. طراحی Responsive.
    
12. رعایت اصول Accessibility.
    
13. استفاده از عنوان‌های کوتاه و واضح.
    
14. استفاده از JavaScript فقط برای قابلیت‌های تکمیلی و غیرضروری.
    

**هدف پروژه:** تسلط بر ساخت محتوای باز و بسته‌شونده، طراحی Accordion و استفاده از قابلیت‌های بومی HTML و CSS.

## **21. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<details>` چیست؟
    
2. عنصر `<summary>` چه کاربردی دارد؟
    
3. چرا Details را یک عنصر تعاملی می‌دانیم؟
    
4. آیا برای باز و بسته کردن Details به JavaScript نیاز داریم؟
    
5. Summary باید در چه موقعیتی داخل Details قرار بگیرد؟
    
6. اگر Summary وجود نداشته باشد چه اتفاقی می‌افتد؟
    
7. رفتار پیش‌فرض Details هنگام بارگذاری صفحه چیست؟
    
8. ویژگی `open` چه کاری انجام می‌دهد؟
    
9. چرا `open="false"` باعث بسته‌شدن Details نمی‌شود؟
    
10. چگونه می‌توان یک Details را از ابتدا باز نمایش داد؟
    
11. Accordion چیست؟
    
12. ویژگی `name` در Details چه کاربردی دارد؟
    
13. چگونه چند گروه Accordion مستقل ایجاد می‌کنیم؟
    
14. تفاوت Details مستقل و گروه‌بندی‌شده چیست؟
    
15. Selector مربوط به حالت باز Details چیست؟
    
16. چگونه نشانگر پیش‌فرض Summary را استایل‌دهی می‌کنیم؟
    
17. `summary::marker` چه کاربردی دارد؟
    
18. چگونه می‌توان نشانگر سفارشی برای Summary ایجاد کرد؟
    
19. ویژگی `open` چگونه در JavaScript قابل دسترسی است؟
    
20. رویداد `toggle` چه زمانی اجرا می‌شود؟
    
21. تفاوت تغییر وضعیت Details با کلیک روی Summary چیست؟
    
22. چگونه می‌توان Details را با JavaScript باز کرد؟
    
23. چگونه می‌توان Details را با JavaScript بست؟
    
24. Details چه مزایایی از نظر Accessibility دارد؟
    
25. کاربران صفحه‌کلید چگونه با Details تعامل می‌کنند؟
    
26. Screen Reader چگونه وضعیت باز و بسته بودن Details را اعلام می‌کند؟
    
27. تفاوت Details و Dialog چیست؟
    
28. تفاوت Details و Popover چیست؟
    
29. چه زمانی استفاده از Details انتخاب مناسبی است؟
    
30. چرا نباید تمام محتوای یک صفحه را داخل Details قرار دهیم؟
    

## **22. جمع‌بندی (Summary)**

در این فصل با عناصر `<details>` و `<summary>` و کاربرد آن‌ها در ساخت محتوای باز و بسته‌شونده آشنا شدیم.

مهم‌ترین مفاهیم:

- `<details>` یک بخش تعاملی و باز و بسته‌شونده ایجاد می‌کند.
    
- `<summary>` عنوان قابل مشاهده و قابل کلیک آن بخش است.
    
- Summary باید اولین فرزند مستقیم Details باشد.
    
- ویژگی `open` برای بازبودن پیش‌فرض استفاده می‌شود.
    
- ویژگی `name` امکان گروه‌بندی Detailsها و ساخت Accordion را فراهم می‌کند.
    
- با CSS می‌توان ظاهر Details و Summary را تغییر داد.
    
- `details[open]` برای استایل‌دهی حالت باز استفاده می‌شود.
    
- `summary::marker` برای تغییر نشانگر پیش‌فرض کاربرد دارد.
    
- رویداد `toggle` امکان واکنش به تغییر وضعیت Details را فراهم می‌کند.
    
- ویژگی `open` در JavaScript قابل خواندن و تغییر است.
    
- Details و Summary به‌صورت بومی از تعامل صفحه‌کلید و Screen Reader پشتیبانی می‌کنند.
    
- برای ساخت FAQ و نمایش اطلاعات تکمیلی، Details یکی از ساده‌ترین انتخاب‌ها است.
    

---