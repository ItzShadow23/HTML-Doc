# **فصل 55 - HTML Dialog**

## **1. مقدمه**

در طراحی وب، گاهی لازم است اطلاعاتی را به‌صورت یک پنجره جداگانه روی محتوای صفحه نمایش دهیم؛ بدون اینکه کاربر به صفحه دیگری منتقل شود.

برای مثال:

- نمایش پیام تأیید حذف یک آیتم
    
- نمایش فرم ورود یا ثبت‌نام
    
- نمایش پیام موفقیت یا خطا
    
- دریافت تأیید کاربر قبل از انجام یک عملیات
    
- نمایش اطلاعات مهم
    
- نمایش فرم‌های کوچک در یک پنجره شناور
    

در HTML برای ایجاد چنین پنجره‌هایی می‌توانیم از عنصر `<dialog>` استفاده کنیم.

**Dialog** یک پنجره تعاملی است که می‌تواند روی محتوای صفحه نمایش داده شود و با استفاده از JavaScript یا برخی ویژگی‌های HTML باز و بسته شود.

یکی از مزایای مهم این عنصر این است که مرورگر بسیاری از قابلیت‌های موردنیاز را به‌صورت داخلی مدیریت می‌کند؛ از جمله:

- نمایش پنجره روی سایر محتوای صفحه
    
- مدیریت Focus صفحه‌کلید
    
- امکان بستن پنجره Modal با کلید `Esc`
    
- ایجاد پس‌زمینه تاریک یا Backdrop برای حالت Modal
    

## **2. عنصر** `<dialog>` **چیست؟**

عنصر `<dialog>` برای ایجاد یک پنجره تعاملی در صفحه وب استفاده می‌شود.

ساختار پایه:

```
<dialog>
    <p>Hello! I am a dialog.</p>
</dialog>
```

این کد یک Dialog ایجاد می‌کند، اما Dialog در ابتدا بسته و مخفی است.

برای نمایش آن باید از JavaScript یا روش‌های HTML پشتیبانی‌شده در مرورگرهای جدید استفاده کنیم.

### **2.1. مثال ساده**

```
<button id="openBtn">Open Dialog</button>

<dialog id="myDialog">
    <p>Hello! I am a dialog.</p>

    <button id="closeBtn">Close</button>
</dialog>

<script>
    const dialog = document.getElementById("myDialog");

    const openBtn = document.getElementById("openBtn");
    const closeBtn = document.getElementById("closeBtn");

    openBtn.addEventListener("click", () => {
        dialog.showModal();
    });

    closeBtn.addEventListener("click", () => {
        dialog.close();
    });
</script>
```

در این مثال:

- با کلیک روی دکمه Open Dialog، پنجره نمایش داده می‌شود.
    
- متد `showModal()` پنجره را در حالت Modal باز می‌کند.
    
- با کلیک روی دکمه Close، پنجره بسته می‌شود.
    
- متد `close()` برای بستن Dialog استفاده می‌شود.
    

## **3. روش‌های باز کردن Dialog**

برای باز کردن Dialog دو روش اصلی در JavaScript وجود دارد:

- `showModal()`
    
- `show()`
    

این دو متد رفتار متفاوتی دارند.

### **3.1. متد showModal()**

متد `showModal()` یک Dialog از نوع Modal باز می‌کند.

**Modal Dialog** پنجره‌ای است که تا زمان بسته‌شدن آن، کاربر نمی‌تواند با بخش‌های عادی صفحه تعامل داشته باشد.

مثال:

```
<button id="openModal">Open Modal</button>

<dialog id="modalDialog">
    <h2>Modal Dialog</h2>

    <p>
        You must close this dialog before
        interacting with the page.
    </p>

    <button onclick="modalDialog.close()">
        Close
    </button>
</dialog>

<script>
    const modalDialog = document.getElementById("modalDialog");

    document.getElementById("openModal").addEventListener(
        "click",
        () => {
            modalDialog.showModal();
        }
    );
</script>
```

ویژگی‌های Modal Dialog:

- روی محتوای صفحه قرار می‌گیرد.
    
- محتوای خارج از Dialog تا زمان بسته‌شدن آن غیرفعال می‌شود.
    
- مرورگر یک Backdrop پشت آن ایجاد می‌کند.
    
- کاربر می‌تواند با کلید `Esc` آن را ببندد.
    
- Focus صفحه‌کلید به داخل Dialog منتقل می‌شود.
    

### **3.2. متد show()**

متد `show()` یک Dialog از نوع Non-Modal باز می‌کند.

**Non-Modal Dialog** پنجره‌ای است که نمایش داده می‌شود، اما کاربر همچنان می‌تواند با سایر بخش‌های صفحه تعامل داشته باشد.

مثال:

```
<button id="openDialog">Open Dialog</button>

<dialog id="myDialog">
    <h2>Non-Modal Dialog</h2>

    <p>
        You can still interact with the page.
    </p>

    <button onclick="myDialog.close()">
        Close
    </button>
</dialog>

<script>
    const myDialog = document.getElementById("myDialog");

    document.getElementById("openDialog").addEventListener(
        "click",
        () => {
            myDialog.show();
        }
    );
</script>
```

در این حالت:

- Dialog نمایش داده می‌شود.
    
- بخش‌های دیگر صفحه همچنان قابل استفاده هستند.
    
- Backdrop مربوط به Modal ایجاد نمی‌شود.
    
- کلید `Esc` به‌صورت پیش‌فرض Dialog غیر Modal را نمی‌بندد.
    

### **3.3. تفاوت showModal و show**

|ویژگی|`showModal()`|`show()`|
|---|---|---|
|نوع Dialog|Modal|Non-Modal|
|مسدودکردن تعامل با صفحه|بله|خیر|
|ایجاد Backdrop|بله|خیر|
|بستن با Esc|بله|خیر|
|کاربرد|تأییدها و فرم‌های مهم|پنجره‌های کمکی|
|قرارگیری روی صفحه|در لایه بالایی مرورگر|نمایش معمول Dialog|

**نکته:** هر دو متد Dialog را باز می‌کنند، اما فقط `showModal()` آن را به یک پنجره Modal تبدیل می‌کند.

## **4. روش‌های بستن Dialog**

برای بستن یک Dialog چند روش وجود دارد.

### **4.1. استفاده از متد close()**

متد `close()` برای بستن Dialog با JavaScript استفاده می‌شود.

```
<button id="openBtn">Open</button>

<dialog id="myDialog">
    <p>Hello World!</p>

    <button id="closeBtn">Close</button>
</dialog>

<script>
    const dialog = document.getElementById("myDialog");

    document.getElementById("openBtn").addEventListener(
        "click",
        () => dialog.showModal()
    );

    document.getElementById("closeBtn").addEventListener(
        "click",
        () => dialog.close()
    );
</script>
```

### **4.2. استفاده از Form با method="dialog"**

یکی از قابلیت‌های جالب Dialog این است که می‌توانیم بدون نوشتن JavaScript، با استفاده از یک Form آن را ببندیم.

اگر ویژگی `method="dialog"` را برای Form مشخص کنیم، با Submit شدن فرم، Dialog بسته می‌شود.

مثال:

```
<dialog id="confirmDialog">
    <form method="dialog">

        <p>Do you want to save your changes?</p>

        <button value="no">No</button>

        <button value="yes">Yes</button>

    </form>
</dialog>
```

در این مثال:

- Form به Dialog تعلق دارد.
    
- با کلیک روی هر دکمه، فرم Submit می‌شود.
    
- Dialog بسته می‌شود.
    
- مقدار دکمه انتخاب‌شده می‌تواند از طریق ویژگی `returnValue` خوانده شود.
    

مثال کامل:

```
<button id="openBtn">Save Changes</button>

<dialog id="confirmDialog">
    <form method="dialog">

        <h2>Save Changes?</h2>

        <p>Do you want to save your changes?</p>

        <button value="no">Cancel</button>

        <button value="yes">Save</button>

    </form>
</dialog>

<p id="result"></p>

<script>
    const dialog = document.getElementById("confirmDialog");

    const result = document.getElementById("result");

    document.getElementById("openBtn").addEventListener(
        "click",
        () => dialog.showModal()
    );

    dialog.addEventListener("close", () => {
        result.textContent = "Your choice: " + dialog.returnValue;
    });
</script>
```

### **4.3. بستن با کلید Esc**

وقتی Dialog با `showModal()` باز شود، کاربر می‌تواند با فشردن کلید `Esc` آن را ببندد.

این رفتار به‌صورت داخلی توسط مرورگر مدیریت می‌شود.

مثال:

```
<button onclick="myDialog.showModal()">
    Open Dialog
</button>

<dialog id="myDialog">
    <p>Press ESC to close this dialog.</p>
</dialog>
```

در این مثال نیازی به نوشتن JavaScript برای مدیریت کلید Esc نداریم.

نکته: رفتار بستن Dialog با Esc می‌تواند تحت تأثیر ویژگی‌های مربوط به روش بسته‌شدن Dialog قرار بگیرد.

### **4.4. بستن با کلیک خارج از Dialog**

در مرورگرهای جدید می‌توان از ویژگی `closedby` برای تعیین روش‌های مجاز بستن Dialog استفاده کرد.

مقدار `any` به کاربر اجازه می‌دهد با کلیک روی Backdrop نیز Dialog را ببندد.

```
<button onclick="myDialog.showModal()">
    Open Dialog
</button>

<dialog id="myDialog" closedby="any">
    <h2>Dialog</h2>

    <p>Click outside this dialog to close it.</p>

    <button onclick="myDialog.close()">
        Close
    </button>
</dialog>
```

مقادیر مهم ویژگی `closedby`:

|مقدار|رفتار|
|---|---|
|`any`|اجازه بستن با روش‌های کاربر مانند Esc و کلیک روی Backdrop|
|`closerequest`|اجازه بستن با درخواست کاربر مانند Esc|
|`none`|غیرفعال‌کردن روش‌های بستن توسط کاربر|

نکته: `closedby` با متد `close()` یکسان نیست. این ویژگی روش‌های بستن توسط کاربر را کنترل می‌کند و متد JavaScript همچنان می‌تواند برای بستن Dialog استفاده شود.

## **5. استایل‌دهی Dialog با CSS**

عنصر `<dialog>` مانند سایر عناصر HTML قابلیت استایل‌دهی با CSS را دارد.

می‌توانیم موارد زیر را تغییر دهیم:

- عرض و ارتفاع
    
- رنگ پس‌زمینه
    
- رنگ متن
    
- Border
    
- Border Radius
    
- Padding
    
- Shadow
    
- فاصله از سایر عناصر
    

### **5.1. استایل ساده**

```
<style>
    dialog {
        border: none;
        border-radius: 10px;
        padding: 25px;
        max-width: 400px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
    }
</style>
```

در این مثال:

- `border: none` حاشیه پیش‌فرض را حذف می‌کند.
    
- `border-radius` گوشه‌ها را گرد می‌کند.
    
- `padding` فاصله داخلی ایجاد می‌کند.
    
- `max-width` حداکثر عرض را مشخص می‌کند.
    
- `box-shadow` سایه ایجاد می‌کند.
    

### **5.2. استایل‌دهی کامل Dialog**

```
<style>
    dialog {
        width: min(90%, 450px);
        padding: 25px;

        border: none;
        border-radius: 12px;

        background-color: white;
        color: #222;

        box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
    }

    dialog h2 {
        margin-top: 0;
    }

    dialog button {
        padding: 10px 16px;
        border: none;
        border-radius: 6px;
        cursor: pointer;
    }
</style>
```

### **5.3. مرکز کردن Dialog**

وقتی Dialog با `showModal()` باز می‌شود، مرورگر آن را به‌صورت پیش‌فرض در مرکز صفحه قرار می‌دهد.

بنابراین معمولاً برای مرکز کردن Modal نیازی به استفاده از Flexbox یا Position نیست.

البته می‌توان با CSS موقعیت آن را تغییر داد.

مثال:

```
dialog {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```

## **6. استایل‌دهی Backdrop**

یکی از قابلیت‌های مهم Dialog، استفاده از Pseudo-element به نام `::backdrop` است.

**Backdrop** لایه‌ای است که هنگام باز شدن یک Modal Dialog پشت آن قرار می‌گیرد و معمولاً باعث تیره‌شدن محتوای صفحه می‌شود.

برای استایل‌دهی آن از Selector زیر استفاده می‌کنیم:

```
dialog::backdrop {
    background: rgba(0, 0, 0, 0.5);
}
```

در این مثال:

- `dialog::backdrop` لایه پشت Dialog را انتخاب می‌کند.
    
- `rgba()` رنگی با میزان شفافیت مشخص ایجاد می‌کند.
    
- مقدار `0.5` به معنای شفافیت 50 درصدی است.
    

### **6.1. تغییر رنگ Backdrop**

```
dialog::backdrop {
    background-color: rgba(0, 0, 0, 0.7);
}
```

### **6.2. استفاده از Gradient**

```
dialog::backdrop {
    background-color: #1fc8db;

    background-image: linear-gradient(
        140deg,
        #EADEDB 0%,
        #BC70A4 50%,
        #BFD641 75%
    );

    opacity: 0.75;
}
```

### **6.3. تفاوت Dialog و Backdrop**

|ویژگی|Dialog|Backdrop|
|---|---|---|
|نقش|نمایش محتوای پنجره|پوشاندن پس‌زمینه|
|Selector|`dialog`|`dialog::backdrop`|
|قابلیت استایل‌دهی|بله|بله|
|محتوای مستقل|دارد|ندارد|
|ایجاد با|عنصر HTML|مرورگر هنگام Modal شدن|

نکته: Backdrop فقط برای Dialogای ایجاد می‌شود که با `showModal()` باز شده باشد؛ استفاده از `show()` چنین لایه‌ای ایجاد نمی‌کند.

## **7. باز کردن Dialog بدون JavaScript**

در مرورگرهای جدید می‌توان با استفاده از ویژگی‌های `command` و `commandfor` یک Dialog را مستقیماً با HTML باز و بسته کرد.

این قابلیت باعث می‌شود برای عملیات ساده باز و بسته‌کردن Dialog نیازی به نوشتن JavaScript نداشته باشیم.

### **7.1. ویژگی commandfor**

ویژگی `commandfor` مشخص می‌کند یک دکمه روی کدام عنصر Dialog عملیات انجام دهد.

مقدار آن باید برابر با `id` عنصر Dialog باشد.

### **7.2. ویژگی command**

ویژگی `command` مشخص می‌کند که دکمه چه عملیاتی را انجام دهد.

مقادیر مهم:

- `show-modal`: باز کردن Dialog در حالت Modal
    
- `show`: باز کردن Dialog در حالت Non-Modal
    
- `close`: بستن Dialog
    

### **7.3. مثال کامل**

```
<button
    commandfor="myDialog"
    command="show-modal"
>
    Open Dialog
</button>

<dialog id="myDialog">

    <h2>Hello!</h2>

    <p>No JavaScript needed.</p>

    <button
        commandfor="myDialog"
        command="close"
    >
        Close
    </button>

</dialog>
```

در این مثال:

- دکمه اول با `show-modal` پنجره را باز می‌کند.
    
- دکمه دوم با `close` پنجره را می‌بندد.
    
- `commandfor` مشخص می‌کند هر دکمه با کدام Dialog ارتباط دارد.
    

**نکته مهم:** ویژگی‌های `command` و `commandfor` قابلیت‌های جدیدتری هستند. اگر از مرورگرهای قدیمی‌تر پشتیبانی می‌کنید، روش JavaScript یعنی `showModal()` و `close()` انتخاب سازگارتری است.

## **8. ویژگی‌های مهم و متدهای Dialog**

برای کار با Dialog باید بین Attributeها و Methodهای آن تفاوت قائل شویم.

### **8.1. ویژگی open**

ویژگی `open` نشان می‌دهد که Dialog در حالت باز قرار دارد.

مثال:

```
<dialog open>
    <p>This dialog is open.</p>
</dialog>
```

در این حالت Dialog بدون نیاز به فراخوانی `show()` یا `showModal()` نمایش داده می‌شود.

اما یک نکته بسیار مهم وجود دارد:

قرار دادن `open` به‌صورت مستقیم، Dialog را به یک Modal واقعی تبدیل نمی‌کند.

برای ایجاد Modal باید از `showModal()` استفاده کنید.

### **8.2. متد showModal()**

```
dialog.showModal();
```

Dialog را در حالت Modal باز می‌کند.

### **8.3. متد show()**

```
dialog.show();
```

Dialog را در حالت Non-Modal باز می‌کند.

### **8.4. متد close()**

```
dialog.close();
```

Dialog را می‌بندد.

این متد می‌تواند یک مقدار اختیاری نیز دریافت کند:

```
dialog.close("success");
```

این مقدار از طریق ویژگی `returnValue` قابل دریافت است.

### **8.5. ویژگی returnValue**

ویژگی `returnValue` مقدار بازگشتی Dialog را مشخص می‌کند.

```
<button onclick="myDialog.showModal()">
    Open
</button>

<dialog id="myDialog">

    <form method="dialog">
        <button value="cancel">Cancel</button>
        <button value="confirm">Confirm</button>
    </form>

</dialog>

<script>
    const dialog = document.getElementById("myDialog");

    dialog.addEventListener("close", () => {
        console.log(dialog.returnValue);
    });
</script>
```

اگر کاربر روی دکمه Confirm کلیک کند، مقدار `returnValue` برابر `confirm` خواهد بود.

اگر روی Cancel کلیک کند، مقدار آن `cancel` خواهد بود.

### **8.6. ویژگی‌های مهم در یک نگاه**

|نام|نوع|کاربرد|
|---|---|---|
|`open`|Attribute|مشخص‌کردن حالت باز بودن|
|`closedby`|Attribute|تعیین روش‌های بستن توسط کاربر|
|`show()`|Method|بازکردن Non-Modal|
|`showModal()`|Method|بازکردن Modal|
|`close()`|Method|بستن Dialog|
|`returnValue`|Property|دریافت مقدار بازگشتی|
|`cancel`|Event|رویداد درخواست لغو Dialog|
|`close`|Event|رویداد بسته‌شدن Dialog|

## **9. رویدادهای Dialog در JavaScript**

Dialog علاوه بر متدها، رویدادهای مخصوصی نیز دارد که برای مدیریت رفتار آن استفاده می‌شوند.

### **9.1. رویداد close**

رویداد `close` زمانی اجرا می‌شود که Dialog بسته شده باشد.

```
dialog.addEventListener("close", () => {
    console.log("Dialog closed");
});
```

کاربردها:

- بررسی نتیجه عملیات
    
- به‌روزرسانی رابط کاربری
    
- پاک‌کردن اطلاعات موقت
    
- ثبت وضعیت بسته‌شدن پنجره
    

### **9.2. رویداد cancel**

رویداد `cancel` زمانی رخ می‌دهد که کاربر درخواست لغو Dialog را انجام دهد؛ برای مثال با فشردن Esc در یک Modal Dialog.

```
dialog.addEventListener("cancel", (event) => {
    console.log("Dialog cancel requested");
});
```

اگر بخواهیم جلوی رفتار پیش‌فرض بستن Dialog را بگیریم، می‌توانیم از `preventDefault()` استفاده کنیم:

```
dialog.addEventListener("cancel", (event) => {
    event.preventDefault();

    console.log("Dialog cannot be closed with ESC");
});
```

این کار باید با احتیاط انجام شود؛ زیرا جلوگیری از بستن Dialog ممکن است تجربه کاربری و دسترس‌پذیری را کاهش دهد.

نکته: رویداد `cancel` با رویداد `close` متفاوت است. Cancel به درخواست بستن مربوط می‌شود، اما Close پس از بسته‌شدن Dialog اجرا می‌شود.

## **10. تفاوت Dialog و Popover**

یکی از مفاهیم مهم در طراحی رابط کاربری، تفاوت Dialog و Popover است.

هر دو می‌توانند محتوایی را روی بخش‌های دیگر صفحه نمایش دهند، اما هدف و رفتار آن‌ها متفاوت است.

**Dialog** برای دریافت تصمیم یا تعامل مهم کاربر استفاده می‌شود.

**Popover** برای نمایش اطلاعات یا ابزارهای کمکی استفاده می‌شود که معمولاً نیازی به توقف تعامل کاربر با صفحه ندارند.

### **10.1. مقایسه**

|ویژگی|Modal Dialog|Popover|
|---|---|---|
|نمایش روی صفحه|بله|بله|
|مسدودکردن صفحه|بله|خیر|
|نیاز به JavaScript|اختیاری|اختیاری|
|بستن با کلیک بیرون|با تنظیم `closedby`|معمولاً به‌صورت پیش‌فرض|
|کاربرد|فرم و تأیید مهم|منو، Tooltip و راهنما|
|ایجاد Backdrop|بله|خیر|

### **10.2. چه زمانی از Dialog استفاده کنیم؟**

- تأیید حذف یک حساب کاربری
    
- نمایش فرم ورود
    
- دریافت تأیید پرداخت
    
- نمایش هشدار مهم
    
- دریافت پاسخ ضروری از کاربر
    

### **10.3. چه زمانی از Popover استفاده کنیم؟**

- نمایش منوی کوچک
    
- نمایش راهنمای یک فیلد
    
- نمایش اطلاعات اضافی
    
- نمایش اعلان‌های کم‌اهمیت
    
- نمایش گزینه‌های کمکی
    

**قانون ساده:** اگر کاربر باید قبل از ادامه کار به یک سؤال پاسخ دهد یا تصمیم مهمی بگیرد، Modal Dialog مناسب است. اگر فقط می‌خواهید اطلاعات کمکی نمایش دهید، Popover انتخاب مناسب‌تری است.

## **11. ساخت Dialogهای کاربردی**

در این بخش چند نمونه عملی‌تر را بررسی می‌کنیم تا ببینیم چگونه می‌توان از Dialog در پروژه‌های واقعی استفاده کرد.

### **11.1. ساخت پنجره تأیید حذف (Delete Confirmation)**

یکی از کاربردهای رایج Dialog، دریافت تأیید قبل از حذف اطلاعات است.

```
<button id="deleteBtn">Delete Account</button>

<dialog id="deleteDialog">

    <h2>Delete Account?</h2>

    <p>
        Are you sure you want to delete your account?
        This action cannot be undone.
    </p>

    <div class="actions">
        <button id="cancelBtn">Cancel</button>
        <button id="confirmBtn">Delete</button>
    </div>

</dialog>

<p id="message"></p>

<script>
    const dialog = document.getElementById("deleteDialog");

    const message = document.getElementById("message");

    document.getElementById("deleteBtn").addEventListener(
        "click",
        () => dialog.showModal()
    );

    document.getElementById("cancelBtn").addEventListener(
        "click",
        () => dialog.close("cancel")
    );

    document.getElementById("confirmBtn").addEventListener(
        "click",
        () => dialog.close("delete")
    );

    dialog.addEventListener("close", () => {
        if (dialog.returnValue === "delete") {
            message.textContent = "Delete confirmed.";
        } else {
            message.textContent = "Delete canceled.";
        }
    });
</script>
```

در این مثال:

- کاربر روی Delete Account کلیک می‌کند.
    
- Dialog به شکل Modal نمایش داده می‌شود.
    
- کاربر می‌تواند عملیات را تأیید یا لغو کند.
    
- مقدار `returnValue` مشخص می‌کند کدام گزینه انتخاب شده است.
    

نکته: در یک برنامه واقعی، حذف اطلاعات باید در سمت سرور نیز انجام شود. بسته‌شدن Dialog به‌تنهایی هیچ اطلاعاتی را از پایگاه داده حذف نمی‌کند.

### **11.2. ساخت فرم ورود (Login Dialog)**

می‌توانیم یک فرم ورود را داخل Dialog قرار دهیم.

```
<button id="loginBtn">Login</button>

<dialog id="loginDialog">

    <h2>Login</h2>

    <form id="loginForm">

        <label for="username">Username:</label>
        <input
            type="text"
            id="username"
            name="username"
            required
        >

        <label for="password">Password:</label>
        <input
            type="password"
            id="password"
            name="password"
            required
        >

        <button type="submit">Login</button>

        <button type="button" id="closeLogin">
            Cancel
        </button>

    </form>

</dialog>

<script>
    const loginDialog = document.getElementById("loginDialog");

    document.getElementById("loginBtn").addEventListener(
        "click",
        () => loginDialog.showModal()
    );

    document.getElementById("closeLogin").addEventListener(
        "click",
        () => loginDialog.close()
    );

    document.getElementById("loginForm").addEventListener(
        "submit",
        (event) => {
            event.preventDefault();

            console.log("Login form submitted");

            loginDialog.close();
        }
    );
</script>
```

نکات این مثال:

- فرم داخل Dialog قرار گرفته است.
    
- ویژگی `required` برای اعتبارسنجی اولیه فیلدها استفاده شده است.
    
- `preventDefault()` از ارسال معمول فرم جلوگیری می‌کند.
    
- برای پیاده‌سازی ورود واقعی باید اطلاعات به یک Backend امن ارسال شوند.
    
- دکمه Cancel دارای `type="button"` است تا فرم را Submit نکند.
    

### **11.3. ساخت Dialog برای نمایش اطلاعات**

Dialog می‌تواند برای نمایش اطلاعات بیشتر درباره یک محصول یا مقاله نیز استفاده شود.

```
<button id="infoBtn">View Product Details</button>

<dialog id="infoDialog">

    <h2>Product Information</h2>

    <p>Product: Laptop</p>
    <p>Price: $1200</p>
    <p>Category: Electronics</p>

    <button id="closeInfo">Close</button>

</dialog>

<script>
    const infoDialog = document.getElementById("infoDialog");

    document.getElementById("infoBtn").addEventListener(
        "click",
        () => infoDialog.showModal()
    );

    document.getElementById("closeInfo").addEventListener(
        "click",
        () => infoDialog.close()
    );
</script>
```

## **12. دسترس‌پذیری Dialog (Accessibility)**

هنگام طراحی Dialog باید به دسترس‌پذیری توجه کنیم تا کاربران مختلف، از جمله افرادی که از صفحه‌کلید یا Screen Reader استفاده می‌کنند، بتوانند با آن تعامل داشته باشند.

### **12.1. استفاده از عنوان واضح**

هر Dialog بهتر است یک عنوان مشخص داشته باشد.

```
<dialog id="myDialog" aria-labelledby="dialogTitle">

    <h2 id="dialogTitle">Confirm Action</h2>

    <p>Are you sure you want to continue?</p>

    <button onclick="myDialog.close()">
        Close
    </button>

</dialog>
```

ویژگی `aria-labelledby` مشخص می‌کند که عنوان Dialog از کدام عنصر گرفته شود.

### **12.2. انتقال Focus**

وقتی یک Modal Dialog باز می‌شود، مرورگر Focus صفحه‌کلید را به داخل آن منتقل می‌کند.

این رفتار باعث می‌شود کاربر بتواند با صفحه‌کلید در محتوای Dialog حرکت کند.

برای مثال:

```
<dialog id="myDialog">

    <h2>Contact Form</h2>

    <input
        type="text"
        id="name"
        placeholder="Your name"
    >

    <button onclick="myDialog.close()">
        Close
    </button>

</dialog>
```

برای تمرکز روی یک فیلد مشخص می‌توان از `autofocus` استفاده کرد:

```
<dialog id="myDialog">

    <h2>Enter Your Name</h2>

    <input type="text" autofocus>

    <button onclick="myDialog.close()">
        Submit
    </button>

</dialog>
```

نکته: برای Dialogهای پیچیده، بهتر است مدیریت Focus را به‌صورت آگاهانه طراحی کنید. پس از بسته‌شدن Dialog نیز Focus باید به محل منطقی قبلی، معمولاً دکمه بازکننده، برگردد. رفتار بومی مرورگر در این زمینه کمک می‌کند، اما باید در عمل آزمایش شود.

### **12.3. نام دسترس‌پذیر Dialog**

برای مشخص‌کردن عنوان می‌توان از `aria-labelledby` استفاده کرد.

اگر توضیحات Dialog نیز وجود داشته باشد، می‌توان از `aria-describedby` استفاده کرد.

```
<dialog
    id="confirmDialog"
    aria-labelledby="dialogTitle"
    aria-describedby="dialogDescription"
>

    <h2 id="dialogTitle">Delete Account</h2>

    <p id="dialogDescription">
        This action cannot be undone.
    </p>

    <button onclick="confirmDialog.close()">
        Cancel
    </button>

</dialog>
```

### **12.4. پشتیبانی از صفحه‌کلید**

هنگام استفاده از Dialog باید این موارد را در نظر بگیریم:

- کاربر باید بتواند با `Tab` بین کنترل‌های قابل تعامل حرکت کند.
    
- در صورت نیاز، با `Shift + Tab` به کنترل قبلی برگردد.
    
- دکمه‌های مهم باید نام قابل فهم داشته باشند.
    
- کاربر باید راه مشخصی برای بستن Dialog داشته باشد.
    
- در Modal Dialog، رفتار Esc باید به‌درستی مدیریت شود.
    

## **13. تفاوت ویژگی open با متد showModal**

این موضوع یکی از نکات مهم در کار با Dialog است.

ممکن است تصور کنید اگر ویژگی `open` را به Dialog اضافه کنیم، همان عملکرد `showModal()` را خواهیم داشت؛ اما این‌طور نیست.

مثال اول:

```
<dialog open>
    <p>This dialog is open.</p>
</dialog>
```

این Dialog به‌صورت باز در سند نمایش داده می‌شود، اما Modal نیست.

مثال دوم:

```
<dialog id="myDialog">
    <p>This is a modal dialog.</p>
</dialog>

<script>
    myDialog.showModal();
</script>
```

در مثال دوم:

- Dialog وارد Top Layer مرورگر می‌شود.
    
- Backdrop ایجاد می‌شود.
    
- محتوای خارج از Dialog برای تعامل عادی غیرفعال می‌شود.
    
- رفتارهای مخصوص Modal فعال می‌شوند.
    

بنابراین برای ساخت یک پنجره Modal واقعی، از `showModal()` استفاده کنید.

## **14. نکات فنی و پیشرفته**

### **14.1. Dialog و Top Layer**

وقتی یک Dialog با `showModal()` باز می‌شود، مرورگر آن را وارد لایه‌ای به نام **Top Layer** می‌کند.

Top Layer بخشی از سازوکار نمایش مرورگر است که برخی عناصر را بالاتر از محتوای عادی صفحه قرار می‌دهد.

مزیت این قابلیت:

- Dialog به‌راحتی پشت عناصر معمولی صفحه قرار نمی‌گیرد.
    
- مشکلات رایج `z-index` کاهش پیدا می‌کنند.
    
- نمایش Modal مستقل از ساختار عادی لایه‌بندی صفحه مدیریت می‌شود.
    

بنابراین معمولاً نیازی نیست برای Modal Dialog مقدار بسیار بزرگی برای `z-index` تعریف کنیم.

### **14.2. جلوگیری از بازکردن مجدد Dialog**

اگر بخواهیم Dialog را باز کنیم، باید ابتدا مطمئن شویم که در حال حاضر باز نیست.

```
const dialog = document.getElementById("myDialog");

if (!dialog.open) {
    dialog.showModal();
}
```

ویژگی `open` وضعیت باز یا بسته بودن Dialog را مشخص می‌کند.

این کار از اجرای دوباره متد بازکردن روی Dialog باز جلوگیری می‌کند.

### **14.3. تفاوت close() و requestClose()**

در HTML Dialog API، علاوه بر `close()`، متد `requestClose()` نیز وجود دارد.

- `close()` مستقیماً Dialog را می‌بندد.
    
- `requestClose()` درخواست بستن Dialog را ایجاد می‌کند و رویداد `cancel` را فعال می‌کند.
    

مثال:

```
dialog.requestClose();
```

این تفاوت زمانی مهم است که بخواهیم درخواست بستن Dialog را مدیریت کنیم یا در شرایط خاص جلوی آن را بگیریم.

نکته: برای سازگاری با مرورگرهای قدیمی‌تر، پشتیبانی از `requestClose()` را بررسی کنید و در صورت نیاز از روش‌های جایگزین استفاده کنید.

### **14.4. جلوگیری از بستن ناخواسته**

فرض کنید یک فرم داخل Dialog وجود دارد و کاربر هنوز اطلاعات آن را ذخیره نکرده است.

می‌توانیم درخواست بستن با Esc را مدیریت کنیم:

```
dialog.addEventListener("cancel", (event) => {
    const confirmed = confirm(
        "Do you really want to close this dialog?"
    );

    if (!confirmed) {
        event.preventDefault();
    }
});
```

در این مثال، با فشردن Esc یک تأییدیه نمایش داده می‌شود.

اگر کاربر با بستن Dialog موافقت نکند، `preventDefault()` از بسته‌شدن آن جلوگیری می‌کند.

این نمونه صرفاً آموزشی است؛ برای رابط کاربری واقعی بهتر است تأییدیه را در خود Dialog و با طراحی مناسب پیاده‌سازی کنید.

### **14.5. نمایش محتوای پویا در Dialog**

می‌توان محتوای Dialog را با JavaScript تغییر داد.

```
<button id="showBtn">Show Message</button>

<dialog id="messageDialog">

    <h2 id="messageTitle"></h2>

    <p id="messageText"></p>

    <button onclick="messageDialog.close()">
        Close
    </button>

</dialog>

<script>
    const dialog = document.getElementById("messageDialog");

    document.getElementById("showBtn").addEventListener(
        "click",
        () => {
            document.getElementById("messageTitle").textContent =
                "Success";

            document.getElementById("messageText").textContent =
                "Your operation was completed successfully.";

            dialog.showModal();
        }
    );
</script>
```

نکته امنیتی: برای نمایش متنی که از ورودی کاربر یا منابع غیرقابل اعتماد دریافت شده است، استفاده از `textContent` معمولاً امن‌تر از قرار دادن مستقیم آن در `innerHTML` است.

## **15. اشتباهات رایج (Common Mistakes)**

### **15.1. استفاده از show به‌جای showModal**

اگر می‌خواهید کاربر تا زمان بستن پنجره نتواند با صفحه تعامل کند، باید از `showModal()` استفاده کنید.

### **15.2. تصور اینکه open یک Modal ایجاد می‌کند**

ویژگی `open` فقط Dialog را باز می‌کند و آن را وارد حالت Modal نمی‌کند.

### **15.3. استفاده از close روی Dialog بسته**

قبل از اجرای عملیات مربوط به بستن Dialog، وضعیت آن را بررسی کنید.

```
if (dialog.open) {
    dialog.close();
}
```

### **15.4. استفاده نکردن از دکمه بستن**

هر Dialog باید راه مشخصی برای بستن داشته باشد.

هرچند Modal با Esc بسته می‌شود، بهتر است یک دکمه واضح نیز در رابط کاربری قرار دهید.

### **15.5. فراموش کردن type دکمه‌های فرم**

داخل Form، دکمه‌ای که Type مشخصی ندارد ممکن است به‌صورت پیش‌فرض Submit عمل کند.

مثال نامناسب:

```
<dialog>
    <form>
        <button>Close</button>
    </form>
</dialog>
```

مثال بهتر:

```
<dialog>
    <form>
        <button type="button">Close</button>
        <button type="submit">Submit</button>
    </form>
</dialog>
```

اگر از `method="dialog"` استفاده می‌کنید، رفتار Submit فرم برای بستن Dialog است و باید نوع و مقدار دکمه‌ها را متناسب با هدف خود انتخاب کنید.

### **15.6. استفاده نادرست از method="dialog"**

اگر Form دارای `method="dialog"` باشد، Submit شدن آن Dialog را می‌بندد و مانند یک فرم معمولی به سرور ارسال نمی‌شود.

### **15.7. استفاده از JavaScript برای کاری که HTML انجام می‌دهد**

برای عملیات ساده باز و بسته‌شدن Dialog در مرورگرهای جدید می‌توان از `command` و `commandfor` استفاده کرد.

با این حال، برای منطق‌های پیچیده‌تر JavaScript همچنان کاربرد دارد.

### **15.8. استفاده از Dialog برای هر محتوای شناور**

Dialog برای تعاملات مهم و محتوای مستقل مناسب است. برای Tooltip، منوهای ساده و راهنمای کوچک، Popover می‌تواند انتخاب بهتری باشد.

### **15.9. نادیده‌گرفتن Accessibility**

نداشتن عنوان مشخص، دکمه‌های بدون نام مناسب یا مدیریت نادرست Focus می‌تواند استفاده از Dialog را برای برخی کاربران دشوار کند.

## **16. نکات کلیدی (Key Notes)**

- `<dialog>` برای ایجاد پنجره‌های تعاملی در صفحه استفاده می‌شود.
    
- Dialog به‌صورت پیش‌فرض بسته است.
    
- `showModal()` پنجره را به‌صورت Modal باز می‌کند.
    
- `show()` پنجره را به‌صورت Non-Modal باز می‌کند.
    
- در حالت Modal، تعامل عادی با محتوای خارج از Dialog مسدود می‌شود.
    
- `close()` برای بستن Dialog استفاده می‌شود.
    
- `requestClose()` درخواست بستن Dialog را ایجاد می‌کند.
    
- ویژگی `open` وضعیت باز بودن Dialog را مشخص می‌کند.
    
- ویژگی `returnValue` مقدار بازگشتی Dialog را نگهداری می‌کند.
    
- ویژگی `closedby` روش‌های مجاز بستن توسط کاربر را مشخص می‌کند.
    
- `method="dialog"` باعث می‌شود Submit شدن فرم، Dialog را ببندد.
    
- `::backdrop` برای استایل‌دهی پس‌زمینه Modal استفاده می‌شود.
    
- رویداد `cancel` برای درخواست لغو Dialog است.
    
- رویداد `close` پس از بسته‌شدن Dialog اجرا می‌شود.
    
- `commandfor` عنصر هدف یک دکمه را مشخص می‌کند.
    
- `command` نوع عملیات دکمه را مشخص می‌کند.
    
- برای Dialogهای مهم باید Accessibility و Focus Management رعایت شود.
    
- برای محتوای کمکی و غیرمسدودکننده، Popover ممکن است انتخاب مناسب‌تری باشد.
    

## **17. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Dialog|پنجره تعاملی|
|Modal|مسدودکننده تعامل با صفحه|
|Non-Modal|غیرمسدودکننده تعامل با صفحه|
|Dialog Element|عنصر پنجره|
|Backdrop|لایه پس‌زمینه پنجره|
|Top Layer|لایه بالایی مرورگر|
|Focus|تمرکز ورودی صفحه‌کلید|
|Focus Management|مدیریت تمرکز|
|Show|نمایش|
|ShowModal|نمایش پنجره Modal|
|Close|بستن|
|RequestClose|درخواست بستن|
|Return Value|مقدار بازگشتی|
|Command|فرمان|
|Commandfor|تعیین عنصر هدف فرمان|
|Popover|محتوای شناور|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Cancel Event|رویداد درخواست لغو|
|Close Event|رویداد بسته‌شدن|
|Pseudo-element|شبه‌عنصر|
|Confirmation|تأیید|
|Form Submission|ارسال فرم|

## **18. تمرین‌ها (Exercises)**

### **تمرین 1**

عنصر `<dialog>` چیست و چه کاربردی دارد؟

### **تمرین 2**

تفاوت Modal و Non-Modal Dialog را توضیح دهید.

### **تمرین 3**

با استفاده از `showModal()` یک Dialog باز کنید.

### **تمرین 4**

با استفاده از `show()` یک Dialog غیر Modal ایجاد کنید.

### **تمرین 5**

متد `close()` چه کاربردی دارد؟

### **تمرین 6**

چگونه می‌توان بدون JavaScript یک Dialog را با استفاده از Form بست؟

### **تمرین 7**

ویژگی `returnValue` چه کاربردی دارد؟

### **تمرین 8**

تفاوت ویژگی `open` با متد `showModal()` چیست؟

### **تمرین 9**

شبه‌عنصر `::backdrop` چه کاربردی دارد؟

### **تمرین 10**

با استفاده از `closedby="any"` امکان بستن Dialog با کلیک روی Backdrop را فراهم کنید.

### **تمرین 11**

با استفاده از `command` و `commandfor` یک Dialog بسازید که بدون JavaScript باز و بسته شود.

### **تمرین 12**

تفاوت رویدادهای `cancel` و `close` را توضیح دهید.

### **تمرین 13**

یک Dialog طراحی کنید که هنگام بازشدن، یک فرم ورود نمایش دهد.

### **تمرین 14**

یک Dialog تأیید حذف بسازید که نتیجه انتخاب کاربر را با `returnValue` دریافت کند.

### **تمرین 15**

یک Dialog طراحی کنید که شامل عنوان، توضیحات، دکمه تأیید و دکمه لغو باشد. سپس با CSS ظاهر آن و Backdrop را تغییر دهید.

## **19. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

`<dialog>` یک عنصر HTML برای ایجاد پنجره‌های تعاملی روی صفحه است. از آن برای نمایش پیام، فرم، هشدار و دریافت تأیید کاربر استفاده می‌شود.

### **پاسخ تمرین 2**

Modal Dialog تعامل با محتوای خارج از پنجره را مسدود می‌کند؛ اما Non-Modal Dialog اجازه می‌دهد کاربر هم‌زمان با سایر بخش‌های صفحه تعامل داشته باشد.

### **پاسخ تمرین 3**

```
<button onclick="myDialog.showModal()">
    Open Modal
</button>

<dialog id="myDialog">
    <p>This is a modal dialog.</p>
    <button onclick="myDialog.close()">Close</button>
</dialog>
```

### **پاسخ تمرین 4**

```
<button onclick="myDialog.show()">
    Open Dialog
</button>

<dialog id="myDialog">
    <p>This is a non-modal dialog.</p>
    <button onclick="myDialog.close()">Close</button>
</dialog>
```

### **پاسخ تمرین 5**

متد `close()` برای بستن Dialog باز استفاده می‌شود.

```
dialog.close();
```

### **پاسخ تمرین 6**

با استفاده از ویژگی `method="dialog"`:

```
<dialog>
    <form method="dialog">
        <p>Do you want to continue?</p>

        <button value="no">No</button>
        <button value="yes">Yes</button>
    </form>
</dialog>
```

### **پاسخ تمرین 7**

ویژگی `returnValue` مقدار انتخاب‌شده یا مقدار بازگشتی Dialog را نگهداری می‌کند.

```
console.log(dialog.returnValue);
```

### **پاسخ تمرین 8**

`open` فقط Dialog را باز می‌کند، اما `showModal()` آن را در حالت Modal نمایش می‌دهد و قابلیت‌هایی مانند Backdrop و مسدودشدن تعامل با صفحه را فعال می‌کند.

### **پاسخ تمرین 9**

`::backdrop` برای انتخاب و استایل‌دهی لایه‌ای استفاده می‌شود که پشت Modal Dialog قرار می‌گیرد.

```
dialog::backdrop {
    background-color: rgba(0, 0, 0, 0.5);
}
```

### **پاسخ تمرین 10**

```
<dialog id="myDialog" closedby="any">
    <p>Click outside to close.</p>
    <button onclick="myDialog.close()">Close</button>
</dialog>

<button onclick="myDialog.showModal()">
    Open
</button>
```

### **پاسخ تمرین 11**

```
<button commandfor="myDialog" command="show-modal">
    Open Dialog
</button>

<dialog id="myDialog">
    <p>Hello World!</p>

    <button commandfor="myDialog" command="close">
        Close
    </button>
</dialog>
```

### **پاسخ تمرین 12**

- `cancel`: هنگام درخواست لغو Dialog، مانند فشردن Esc در Modal، اجرا می‌شود.
    
- `close`: پس از بسته‌شدن Dialog اجرا می‌شود.
    

### **پاسخ تمرین 13**

```
<button onclick="loginDialog.showModal()">
    Login
</button>

<dialog id="loginDialog">
    <form>
        <h2>Login</h2>

        <input
            type="text"
            placeholder="Username"
            required
        >

        <input
            type="password"
            placeholder="Password"
            required
        >

        <button type="submit">Submit</button>

        <button
            type="button"
            onclick="loginDialog.close()"
        >
            Cancel
        </button>
    </form>
</dialog>
```

### **پاسخ تمرین 14**

```
<button onclick="deleteDialog.showModal()">
    Delete Account
</button>

<dialog id="deleteDialog">

    <h2>Confirm Delete</h2>

    <form method="dialog">
        <button value="cancel">Cancel</button>
        <button value="delete">Delete</button>
    </form>

</dialog>

<script>
    const dialog = document.getElementById("deleteDialog");

    dialog.addEventListener("close", () => {
        if (dialog.returnValue === "delete") {
            console.log("Delete confirmed");
        } else {
            console.log("Delete canceled");
        }
    });
</script>
```

### **پاسخ تمرین 15**

```
<button id="openBtn">Open Dialog</button>

<dialog id="myDialog">

    <h2>Confirm Action</h2>

    <p>Are you sure you want to continue?</p>

    <div class="actions">
        <button id="cancelBtn">Cancel</button>
        <button id="confirmBtn">Confirm</button>
    </div>

</dialog>

<style>
    dialog {
        width: min(90%, 400px);
        border: none;
        border-radius: 12px;
        padding: 25px;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
    }

    dialog::backdrop {
        background: rgba(0, 0, 0, 0.6);
    }

    .actions {
        display: flex;
        justify-content: flex-end;
        gap: 10px;
    }

    button {
        padding: 10px 15px;
        cursor: pointer;
    }
</style>

<script>
    const dialog = document.getElementById("myDialog");

    document.getElementById("openBtn").addEventListener(
        "click",
        () => dialog.showModal()
    );

    document.getElementById("cancelBtn").addEventListener(
        "click",
        () => dialog.close("cancel")
    );

    document.getElementById("confirmBtn").addEventListener(
        "click",
        () => dialog.close("confirm")
    );
</script>
```

## **20. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت سیستم Modal Dialog برای یک وب‌سایت**

یک سیستم Dialog طراحی کنید که بتواند چند نوع پیام و تعامل مختلف را مدیریت کند.

الزامات پروژه:

1. ایجاد یک دکمه برای بازکردن Dialog.
    
2. نمایش Dialog در حالت Modal.
    
3. طراحی Dialog با عنوان و توضیحات.
    
4. ایجاد دکمه تأیید و لغو.
    
5. استفاده از `returnValue` برای تشخیص انتخاب کاربر.
    
6. نمایش نتیجه انتخاب کاربر در صفحه اصلی.
    
7. امکان بستن Dialog با کلید Esc.
    
8. امکان بستن Dialog با کلیک روی Backdrop.
    
9. استایل‌دهی Dialog با CSS.
    
10. طراحی Backdrop با رنگ و شفافیت دلخواه.
    
11. استفاده از `addEventListener` برای مدیریت رویدادها.
    
12. ایجاد یک فرم ورود داخل Dialog دوم.
    
13. استفاده از ویژگی‌های Accessibility مانند `aria-labelledby`.
    
14. طراحی Responsive برای نمایش مناسب در موبایل و دسکتاپ.
    
15. استفاده از ساختار HTML معنایی و کد JavaScript سازمان‌دهی‌شده.
    

**هدف پروژه:** تسلط بر ایجاد، بازکردن، بستن، استایل‌دهی و مدیریت رویدادهای Dialog در HTML و JavaScript.

## **21. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. عنصر `<dialog>` چیست؟
    
2. چه تفاوتی بین Dialog و یک Div معمولی وجود دارد؟
    
3. Dialog به‌صورت پیش‌فرض باز است یا بسته؟
    
4. متد `showModal()` چه کاری انجام می‌دهد؟
    
5. متد `show()` چه کاری انجام می‌دهد؟
    
6. تفاوت Modal و Non-Modal چیست؟
    
7. چرا Modal Dialog تعامل با سایر بخش‌های صفحه را مسدود می‌کند؟
    
8. متد `close()` چه کاربردی دارد؟
    
9. ویژگی `open` چه چیزی را مشخص می‌کند؟
    
10. چرا `open` جایگزین `showModal()` نیست؟
    
11. ویژگی `returnValue` چه کاربردی دارد؟
    
12. چگونه می‌توان بدون JavaScript یک Dialog را بست؟
    
13. ویژگی `method="dialog"` چه رفتاری دارد؟
    
14. رویداد `close` چه زمانی اجرا می‌شود؟
    
15. رویداد `cancel` چه زمانی اجرا می‌شود؟
    
16. تفاوت `cancel` و `close` چیست؟
    
17. شبه‌عنصر `::backdrop` چیست؟
    
18. آیا Non-Modal Dialog دارای Backdrop است؟
    
19. ویژگی `closedby` چه کاربردی دارد؟
    
20. تفاوت مقادیر `any` و `closerequest` چیست؟
    
21. ویژگی‌های `command` و `commandfor` چه کاربردی دارند؟
    
22. چه زمانی بهتر است از Dialog استفاده کنیم؟
    
23. چه زمانی Popover انتخاب مناسب‌تری است؟
    
24. Top Layer چیست و چه ارتباطی با Dialog دارد؟
    
25. چرا مدیریت Focus در Dialog اهمیت دارد؟
    
26. چگونه می‌توان عنوان Dialog را برای Screen Reader مشخص کرد؟
    
27. چه تفاوتی بین `close()` و `requestClose()` وجود دارد؟
    
28. چگونه می‌توان مقدار انتخاب‌شده کاربر را از Dialog دریافت کرد؟
    
29. چرا نباید برای بستن یک Dialog از هر دکمه‌ای بدون تعیین `type` استفاده کنیم؟
    
30. هنگام ساخت یک Dialog قابل دسترس چه نکاتی را باید رعایت کنیم؟
    

## **22. جمع‌بندی (Summary)**

در این فصل با عنصر `<dialog>` و روش ایجاد پنجره‌های تعاملی در HTML آشنا شدیم.

مهم‌ترین مفاهیمی که یاد گرفتیم:

- `<dialog>` برای ایجاد پنجره‌های تعاملی استفاده می‌شود.
    
- `showModal()` پنجره را در حالت Modal باز می‌کند.
    
- `show()` پنجره را در حالت Non-Modal باز می‌کند.
    
- `close()` برای بستن Dialog است.
    
- `requestClose()` درخواست بستن Dialog را ایجاد می‌کند.
    
- `returnValue` مقدار بازگشتی را نگهداری می‌کند.
    
- `method="dialog"` امکان بستن Dialog با Submit فرم را فراهم می‌کند.
    
- `closedby` روش‌های مجاز بستن توسط کاربر را کنترل می‌کند.
    
- `::backdrop` برای استایل‌دهی پس‌زمینه Modal استفاده می‌شود.
    
- `command` و `commandfor` امکان باز و بسته کردن Dialog بدون JavaScript را در مرورگرهای پشتیبانی‌کننده فراهم می‌کنند.
    
- `cancel` و `close` دو رویداد متفاوت برای مدیریت رفتار Dialog هستند.
    
- Dialog و Popover کاربردهای متفاوتی دارند.
    
- رعایت Accessibility و مدیریت Focus در طراحی Dialog اهمیت زیادی دارد.
    

---