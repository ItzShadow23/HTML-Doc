# **فصل 3: HTML Drag and Drop API**

## **1. مقدمه**

یکی از قابلیت‌های تعاملی در صفحات وب، امکان کشیدن و رها کردن عناصر است. این قابلیت با نام **Drag and Drop** شناخته می‌شود.

با استفاده از Drag and Drop API می‌توان یک عنصر را با ماوس انتخاب کرد، آن را به مکان دیگری کشید و در محدوده مشخصی رها کرد.

برای مثال:

- انتقال فایل‌ها به یک محدوده مشخص
    
- جابه‌جایی کارت‌ها در یک سیستم مدیریت وظایف
    
- مرتب‌سازی آیتم‌های یک لیست
    
- انتقال تصاویر بین بخش‌های مختلف صفحه
    
- ساخت رابط‌های کاربری تعاملی
    
- ایجاد محیط‌های کاری شبیه Desktop
    

HTML5 قابلیت Drag and Drop را به‌صورت داخلی در اختیار توسعه‌دهندگان قرار داده است.

## **2. آشنایی با Drag and Drop API**

Drag and Drop API مجموعه‌ای از قابلیت‌ها و رویدادهاست که امکان انتقال عناصر و داده‌ها را در صفحه وب فراهم می‌کند.

این قابلیت معمولاً از 3 مرحله اصلی تشکیل شده است:

1. **Drag:** انتخاب و شروع کشیدن عنصر
    
2. **Drag Over:** حرکت عنصر روی محدوده مقصد
    
3. **Drop:** رها کردن عنصر در مقصد
    

برای پیاده‌سازی این قابلیت، از ویژگی‌ها و رویدادهای مختلفی استفاده می‌کنیم.

## **3. ویژگی draggable**

قابل کشیدن کردن عنصر

برای اینکه یک عنصر HTML قابلیت کشیده شدن داشته باشد، از ویژگی `draggable` استفاده می‌کنیم.

### **Syntax**

```
<element draggable="true">
```

مقادیر این ویژگی:

|مقدار|توضیح|
|---|---|
|`true`|عنصر قابل کشیدن است.|
|`false`|عنصر قابل کشیدن نیست.|

مثال:

```
<p draggable="true">
    Drag This Text
</p>
```

در این مثال، متن داخل تگ `<p>` قابلیت کشیده شدن دارد.

مثال دیگر:

```
<img
    src="image.jpg"
    draggable="true"
    width="200"
>
```

در این مثال، تصویر قابل کشیدن است.

**نکته مهم:**

تصاویر و لینک‌ها در مرورگرها به‌صورت پیش‌فرض رفتار Drag دارند؛ اما برای عناصر دیگر معمولاً باید `draggable="true"` را مشخص کنیم.

ویژگی `draggable` یک ویژگی Enumerated است؛ بنابراین بهتر است همیشه مقدار آن را به‌صورت صریح بنویسیم.

مثال:

```
<div draggable="true">
    Draggable Element
</div>

<div draggable="false">
    Not Draggable Element
</div>
```

## **4. رویداد dragstart و متد setData()**

شروع عملیات کشیدن

رویداد `dragstart` زمانی اجرا می‌شود که عملیات کشیدن یک عنصر شروع شود.

معمولاً از این رویداد برای مشخص کردن اطلاعاتی استفاده می‌کنیم که قرار است همراه عنصر منتقل شوند.

### **Syntax**

```
element.addEventListener("dragstart", function(event) {
    // Code
});
```

در این رویداد می‌توانیم از شیء `dataTransfer` استفاده کنیم.

### **4.1. dataTransfer**

`dataTransfer` شیئی است که اطلاعات موردنیاز برای عملیات Drag and Drop را نگهداری و منتقل می‌کند.

این شیء از طریق شیء رویداد در دسترس است:

```
event.dataTransfer
```

### **4.2. متد setData()**

متد `setData()` برای ذخیره اطلاعات مربوط به عنصر کشیده‌شده استفاده می‌شود.

### **Syntax**

```
event.dataTransfer.setData(format, data);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`format`|نوع داده|
|`data`|مقدار داده|

مثال:

```
<div
    id="box1"
    draggable="true"
    ondragstart="dragStart(event)"
>
    Drag Me
</div>

<script>
    function dragStart(event) {
        event.dataTransfer.setData(
            "text",
            event.target.id
        );
    }
</script>
```

در این مثال:

- `dragstart`: هنگام شروع کشیدن اجرا می‌شود.
    
- `event`: اطلاعات مربوط به رویداد را نگهداری می‌کند.
    
- `event.target`: عنصری است که رویداد روی آن اتفاق افتاده است.
    
- `setData()`: اطلاعات عنصر را ذخیره می‌کند.
    
- `"text"`: نوع داده را مشخص می‌کند.
    
- `event.target.id`: شناسه عنصر را ذخیره می‌کند.
    

در این مثال، شناسه `box1` داخل DataTransfer قرار می‌گیرد.

### **4.3. ذخیره اطلاعات مختلف**

می‌توانیم اطلاعات دیگری مانند نام یا شناسه یک محصول را نیز ذخیره کنیم.

```
function dragStart(event) {
    event.dataTransfer.setData(
        "text/plain",
        "Product-101"
    );
}
```

همچنین می‌توانیم چند نوع اطلاعات را ذخیره کنیم:

```
function dragStart(event) {
    event.dataTransfer.setData(
        "text/plain",
        event.target.id
    );

    event.dataTransfer.setData(
        "text/html",
        event.target.outerHTML
    );
}
```

نکته: در مثال‌های آموزشی، معمولاً شناسه عنصر را ذخیره می‌کنیم تا بعداً بتوانیم همان عنصر را پیدا و جابه‌جا کنیم.

## **5. رویداد dragover و متد preventDefault()**

مشخص کردن محدوده مقصد

به‌صورت پیش‌فرض، بسیاری از عناصر HTML اجازه Drop کردن داده‌ها را نمی‌دهند.

برای اینکه یک عنصر بتواند مقصد عملیات Drop باشد، باید رفتار پیش‌فرض مرورگر را در رویداد `dragover` متوقف کنیم.

### **Syntax**

```
element.addEventListener("dragover", function(event) {
    event.preventDefault();
});
```

متد `preventDefault()` رفتار پیش‌فرض رویداد را متوقف می‌کند.

مثال:

```
<div
    id="dropZone"
    ondragover="dragOver(event)"
>
    Drop Here
</div>

<script>
    function dragOver(event) {
        event.preventDefault();
    }
</script>
```

در این مثال، با اجرای `preventDefault()` محدوده موردنظر می‌تواند به مقصد Drop تبدیل شود.

**نکته بسیار مهم:**

اگر در رویداد `dragover` متد `preventDefault()` را اجرا نکنیم، معمولاً عملیات Drop روی آن محدوده انجام نمی‌شود.

## **6. رویداد drop و متد getData()**

رها کردن عنصر

رویداد `drop` زمانی اجرا می‌شود که کاربر عنصر کشیده‌شده را در محدوده مقصد رها کند.

در این مرحله باید اطلاعات ذخیره‌شده را دریافت کنیم و عملیات موردنظر را انجام دهیم.

### **Syntax**

```
element.addEventListener("drop", function(event) {
    // Code
});
```

### **6.1. متد getData()**

متد `getData()` برای دریافت اطلاعاتی استفاده می‌شود که قبلاً با `setData()` ذخیره شده‌اند.

### **Syntax**

```
event.dataTransfer.getData(format);
```

مثال:

```
function dropHandler(event) {
    event.preventDefault();

    const data = event.dataTransfer.getData("text");

    console.log(data);
}
```

در این مثال، اطلاعات ذخیره‌شده با نوع `text` دریافت می‌شوند.

### **6.2. انتقال عنصر با appendChild()**

بعد از دریافت شناسه عنصر، می‌توانیم عنصر اصلی را با `appendChild()` به محدوده مقصد منتقل کنیم.

مثال:

```
function dropHandler(event) {
    event.preventDefault();

    const data = event.dataTransfer.getData("text");

    const element = document.getElementById(data);

    event.target.appendChild(element);
}
```

توضیح:

- `getData("text")`: شناسه عنصر را دریافت می‌کند.
    
- `getElementById(data)`: عنصر موردنظر را پیدا می‌کند.
    
- `appendChild()`: عنصر را به محدوده مقصد منتقل می‌کند.
    

نکته: `appendChild()` عنصر را کپی نمی‌کند؛ بلکه آن را از محل قبلی به محل جدید منتقل می‌کند.

## **7. مثال کامل Drag and Drop**

در این مثال یک عنصر را به یک محدوده مشخص منتقل می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Drag and Drop API</title>

    <style>
        #dropZone {
            width: 300px;
            height: 200px;
            border: 2px dashed black;
            padding: 20px;
            margin-top: 20px;
        }

        #dragBox {
            width: 150px;
            padding: 20px;
            background-color: lightblue;
            cursor: move;
        }
    </style>
</head>
<body>

    <h2>Drag and Drop Example</h2>

    <div
        id="dragBox"
        draggable="true"
        ondragstart="dragStart(event)"
    >
        Drag Me
    </div>

    <div
        id="dropZone"
        ondrop="dropHandler(event)"
        ondragover="dragOver(event)"
    >
        Drop Here
    </div>

    <script>
        function dragStart(event) {
            event.dataTransfer.setData(
                "text",
                event.target.id
            );
        }

        function dragOver(event) {
            event.preventDefault();
        }

        function dropHandler(event) {
            event.preventDefault();

            const data =
                event.dataTransfer.getData("text");

            const element =
                document.getElementById(data);

            event.currentTarget.appendChild(element);
        }
    </script>

</body>
</html>
```

### **بررسی عملکرد کد**

**مرحله 1:**

```
draggable="true"
```

عنصر را قابل کشیدن می‌کند.

**مرحله 2:**

```
event.dataTransfer.setData("text", event.target.id);
```

شناسه عنصر را ذخیره می‌کند.

**مرحله 3:**

```
event.preventDefault();
```

امکان Drop در محدوده مقصد را فراهم می‌کند.

**مرحله 4:**

```
event.dataTransfer.getData("text");
```

شناسه عنصر را دریافت می‌کند.

**مرحله 5:**

```
event.currentTarget.appendChild(element);
```

عنصر را به محدوده مقصد منتقل می‌کند.

## **8. تفاوت event.target و event.currentTarget**

در عملیات Drag and Drop شناخت تفاوت این دو ویژگی اهمیت زیادی دارد.

|ویژگی|توضیح|
|---|---|
|`event.target`|عنصری که رویداد واقعاً روی آن اتفاق افتاده است.|
|`event.currentTarget`|عنصری که Listener روی آن ثبت شده است.|

مثال:

```
<div id="dropZone" ondrop="dropHandler(event)">
    <p>Drop Here</p>
</div>

<script>
    function dropHandler(event) {
        console.log(event.target);
        console.log(event.currentTarget);
    }
</script>
```

اگر کاربر عنصر را روی تگ `<p>` رها کند:

- `event.target` ممکن است به `<p>` اشاره کند.
    
- `event.currentTarget` به `<div>` اشاره می‌کند.
    

برای انتقال عنصر به محدوده Drop بهتر است در این مثال از `event.currentTarget` استفاده کنیم.

```
event.currentTarget.appendChild(element);
```

این کار از انتقال ناخواسته عنصر به یک فرزند داخلی محدوده جلوگیری می‌کند.

## **9. سایر رویدادهای Drag and Drop**

علاوه بر `dragstart`، `dragover` و `drop` رویدادهای دیگری نیز وجود دارند.

|Event|زمان اجرا|
|---|---|
|`dragstart`|شروع کشیدن عنصر|
|`drag`|هنگام کشیده شدن عنصر|
|`dragenter`|ورود عنصر کشیده‌شده به محدوده|
|`dragover`|حرکت عنصر روی محدوده|
|`dragleave`|خروج عنصر از محدوده|
|`drop`|رها شدن عنصر|
|`dragend`|پایان عملیات کشیدن|

### **9.1. رویداد drag**

این رویداد هنگام کشیده شدن عنصر اجرا می‌شود.

```
element.addEventListener("drag", function(event) {
    console.log("Element is being dragged.");
});
```

### **9.2. رویداد dragenter**

زمانی اجرا می‌شود که عنصر کشیده‌شده وارد محدوده دیگری شود.

```
dropZone.addEventListener("dragenter", function(event) {
    console.log("Element entered the drop zone.");
});
```

### **9.3. رویداد dragleave**

زمانی اجرا می‌شود که عنصر کشیده‌شده از محدوده خارج شود.

```
dropZone.addEventListener("dragleave", function(event) {
    console.log("Element left the drop zone.");
});
```

### **9.4. رویداد dragend**

زمانی اجرا می‌شود که عملیات کشیدن عنصر به پایان برسد؛ چه Drop موفقیت‌آمیز باشد و چه نباشد.

```
element.addEventListener("dragend", function(event) {
    console.log("Drag operation ended.");
});
```

### **9.5. مثال ترکیبی رویدادها**

```
<div
    id="box"
    draggable="true"
>
    Drag Me
</div>

<div id="dropZone">
    Drop Here
</div>

<script>
    const box = document.getElementById("box");
    const dropZone = document.getElementById("dropZone");

    box.addEventListener("dragstart", function(event) {
        event.dataTransfer.setData("text", event.target.id);
    });

    box.addEventListener("dragend", function() {
        console.log("Drag ended.");
    });

    dropZone.addEventListener("dragenter", function() {
        console.log("Entered drop zone.");
    });

    dropZone.addEventListener("dragover", function(event) {
        event.preventDefault();
    });

    dropZone.addEventListener("dragleave", function() {
        console.log("Left drop zone.");
    });

    dropZone.addEventListener("drop", function(event) {
        event.preventDefault();

        const id = event.dataTransfer.getData("text");

        event.currentTarget.appendChild(
            document.getElementById(id)
        );
    });
</script>
```

## **10. استفاده از Drag and Drop برای انواع عناصر**

Drag and Drop فقط برای تصاویر نیست و می‌توان آن را برای عناصر مختلف HTML استفاده کرد.

### **10.1. کشیدن یک Heading**

```
<div
    id="dropZone"
    ondrop="dropHandler(event)"
    ondragover="dragOver(event)"
>
    Drop Here
</div>

<h1
    id="heading"
    draggable="true"
    ondragstart="dragStart(event)"
>
    W3Schools.com
</h1>

<script>
    function dragStart(event) {
        event.dataTransfer.setData("text", event.target.id);
    }

    function dragOver(event) {
        event.preventDefault();
    }

    function dropHandler(event) {
        event.preventDefault();

        const id = event.dataTransfer.getData("text");

        event.currentTarget.appendChild(
            document.getElementById(id)
        );
    }
</script>
```

در این مثال، یک عنصر `<h1>` به داخل یک `<div>` منتقل می‌شود.

### **10.2. کشیدن یک Link**

```
<div
    id="dropZone"
    ondrop="dropHandler(event)"
    ondragover="dragOver(event)"
>
    Drop Here
</div>

<a
    id="myLink"
    href="https://www.w3schools.com"
    draggable="true"
    ondragstart="dragStart(event)"
>
    W3Schools.com
</a>

<script>
    function dragStart(event) {
        event.dataTransfer.setData("text", event.target.id);
    }

    function dragOver(event) {
        event.preventDefault();
    }

    function dropHandler(event) {
        event.preventDefault();

        const id = event.dataTransfer.getData("text");

        event.currentTarget.appendChild(
            document.getElementById(id)
        );
    }
</script>
```

در این مثال، لینک بدون تغییر آدرس خود به محدوده مقصد منتقل می‌شود.

### **10.3. انتقال تصویر بین دو محدوده**

```
<div
    id="zone1"
    ondrop="dropHandler(event)"
    ondragover="dragOver(event)"
>
    <img
        id="myImage"
        src="image.jpg"
        draggable="true"
        ondragstart="dragStart(event)"
        width="150"
    >
</div>

<div
    id="zone2"
    ondrop="dropHandler(event)"
    ondragover="dragOver(event)"
>
    Drop Here
</div>

<script>
    function dragStart(event) {
        event.dataTransfer.setData("text", event.target.id);
    }

    function dragOver(event) {
        event.preventDefault();
    }

    function dropHandler(event) {
        event.preventDefault();

        const id = event.dataTransfer.getData("text");

        const element = document.getElementById(id);

        event.currentTarget.appendChild(element);
    }
</script>
```

در این مثال می‌توان تصویر را بین دو محدوده جابه‌جا کرد.

## **11. استفاده از متدهای پیشرفته DataTransfer**

شیء `dataTransfer` علاوه بر `setData()` و `getData()` قابلیت‌های دیگری نیز دارد.

### **11.1. clearData()**

این متد برای پاک کردن اطلاعات ذخیره‌شده در DataTransfer استفاده می‌شود.

Syntax:

```
event.dataTransfer.clearData();
```

برای حذف یک نوع خاص از اطلاعات:

```
event.dataTransfer.clearData("text/plain");
```

### **11.2. setDragImage()**

این متد تصویر یا عنصر نمایشی عملیات Drag را مشخص می‌کند.

Syntax:

```
event.dataTransfer.setDragImage(
    imageElement,
    x,
    y
);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`imageElement`|تصویر یا عنصر موردنظر|
|`x`|موقعیت افقی تصویر|
|`y`|موقعیت عمودی تصویر|

مثال:

```
<img
    id="dragImage"
    src="image.jpg"
    width="150"
>

<div
    id="box"
    draggable="true"
>
    Drag Me
</div>

<script>
    const box = document.getElementById("box");
    const image = document.getElementById("dragImage");

    box.addEventListener("dragstart", function(event) {
        event.dataTransfer.setData("text", event.target.id);

        event.dataTransfer.setDragImage(
            image,
            75,
            40
        );
    });
</script>
```

در این مثال، هنگام Drag کردن عنصر، تصویر مشخص‌شده به‌عنوان تصویر نمایشی عملیات استفاده می‌شود.

### **11.3. effectAllowed**

این ویژگی مشخص می‌کند چه نوع عملیاتی در زمان Drag مجاز باشد.

مقادیر رایج:

|مقدار|توضیح|
|---|---|
|`none`|هیچ عملیاتی مجاز نیست.|
|`copy`|فقط کپی مجاز است.|
|`move`|فقط جابه‌جایی مجاز است.|
|`link`|فقط ایجاد لینک مجاز است.|
|`copyMove`|کپی یا جابه‌جایی|
|`copyLink`|کپی یا لینک|
|`linkMove`|لینک یا جابه‌جایی|
|`all`|همه عملیات‌ها مجاز هستند.|

مثال:

```
function dragStart(event) {
    event.dataTransfer.effectAllowed = "move";

    event.dataTransfer.setData(
        "text",
        event.target.id
    );
}
```

### **11.4. dropEffect**

این ویژگی نوع عملیاتی را مشخص می‌کند که قرار است هنگام Drop انجام شود.

مقادیر رایج:

- `none`
    
- `copy`
    
- `move`
    
- `link`
    

مثال:

```
function dragOver(event) {
    event.preventDefault();

    event.dataTransfer.dropEffect = "move";
}
```

تفاوت:

- `effectAllowed`: عملیات مجاز را از سمت عنصر Drag شده مشخص می‌کند.
    
- `dropEffect`: عملیات انتخاب‌شده برای محدوده Drop را مشخص می‌کند.
    

نکته: مقدار `dropEffect` باید با محدودیت‌های `effectAllowed` سازگار باشد.

## **12. تفاوت Copy و Move در Drag and Drop**

در Drag and Drop دو رفتار متداول وجود دارد.

### **Move**

در حالت Move، عنصر از محل قبلی به محل جدید منتقل می‌شود.

```
event.currentTarget.appendChild(element);
```

### **Copy**

در حالت Copy، عنصر اصلی باقی می‌ماند و یک نسخه جدید در مقصد قرار می‌گیرد.

```
const copy = element.cloneNode(true);

event.currentTarget.appendChild(copy);
```

تفاوت اصلی:

|ویژگی|Move|Copy|
|---|---|---|
|عنصر اصلی|منتقل می‌شود|باقی می‌ماند|
|عنصر جدید|ساخته نمی‌شود|ساخته می‌شود|
|متد متداول|`appendChild()`|`cloneNode()`|
|کاربرد|انتقال کارت|کپی کارت|

نکته: اگر عنصر کپی‌شده دارای `id` باشد، نباید همان ID را بدون تغییر در صفحه نگه داریم؛ زیرا ID در یک سند HTML باید یکتا باشد.

## **13. Drag and Drop و Accessibility**

استفاده از Drag and Drop نباید باعث شود کاربران صفحه‌کلید یا فناوری‌های کمکی نتوانند همان کار را انجام دهند.

Drag and Drop بومی HTML بیشتر بر تعاملات ماوس و ورودی‌های سازگار تکیه دارد.

برای دسترس‌پذیری بهتر:

- امکان انتقال عناصر با صفحه‌کلید را نیز فراهم کنید.
    
- برای عملیات Drag یک روش جایگزین مانند دکمه Move ارائه دهید.
    
- از پیام‌های مناسب برای اعلام موفقیت یا خطا استفاده کنید.
    
- وضعیت عنصر انتخاب‌شده یا منتقل‌شده را برای فناوری‌های کمکی قابل تشخیص کنید.
    
- فقط به تغییر رنگ برای نمایش وضعیت Drop اکتفا نکنید.
    

مثال ساده از روش جایگزین:

```
<div>
    <span>Task A</span>

    <button type="button" onclick="moveTask()">
        Move Task
    </button>
</div>
```

به این ترتیب، کاربر برای انجام عملیات انتقال الزاماً به Drag کردن نیاز ندارد.

## **14. نکات مهم و محدودیت‌های Drag and Drop API**

### **14.1. پشتیبانی مرورگر**

Drag and Drop API در مرورگرهای مدرن پشتیبانی می‌شود؛ اما رفتار آن ممکن است در مرورگرها و دستگاه‌های مختلف متفاوت باشد.

### **14.2. دستگاه‌های لمسی**

Drag and Drop بومی HTML برای تعاملات ماوس طراحی شده است و پشتیبانی آن در دستگاه‌های لمسی یکسان نیست.

برای تعاملات لمسی می‌توان از Pointer Events یا راهکارهای مناسب دیگر استفاده کرد.

### **14.3. جلوگیری از رفتار پیش‌فرض**

برای مجاز کردن Drop معمولاً باید در رویداد `dragover` از `preventDefault()` استفاده کنیم.

### **14.4. مدیریت اطلاعات انتقالی**

بهتر است فقط اطلاعات موردنیاز را در DataTransfer قرار دهیم.

از انتقال اطلاعات حساس مانند رمز عبور یا Tokenهای محرمانه خودداری کنید.

### **14.5. بررسی اطلاعات دریافتی**

در برنامه‌های واقعی نباید به اطلاعات دریافتی از DataTransfer اعتماد کامل داشته باشیم.

به‌خصوص هنگام دریافت فایل یا داده از منابع خارجی، باید نوع و محتوای آن‌ها را بررسی کنیم.

## **15. اشتباهات رایج**

### **اشتباه 1: فراموش کردن draggable**

نادرست:

```
<div id="box">
    Drag Me
</div>
```

بهتر:

```
<div id="box" draggable="true">
    Drag Me
</div>
```

### **اشتباه 2: ذخیره نکردن اطلاعات در dragstart**

نادرست:

```
function dragStart(event) {
    console.log("Dragging...");
}
```

بهتر:

```
function dragStart(event) {
    event.dataTransfer.setData(
        "text",
        event.target.id
    );
}
```

### **اشتباه 3: فراموش کردن preventDefault در dragover**

نادرست:

```
function dragOver(event) {
    console.log("Dragging over...");
}
```

بهتر:

```
function dragOver(event) {
    event.preventDefault();
}
```

### **اشتباه 4: دریافت نکردن اطلاعات در Drop**

نادرست:

```
function dropHandler(event) {
    event.preventDefault();

    console.log("Dropped!");
}
```

بهتر:

```
function dropHandler(event) {
    event.preventDefault();

    const id = event.dataTransfer.getData("text");

    const element = document.getElementById(id);

    event.currentTarget.appendChild(element);
}
```

### **اشتباه 5: استفاده از event.target به جای currentTarget**

در محدوده‌هایی که دارای عناصر فرزند هستند، ممکن است `event.target` به یکی از فرزندان اشاره کند.

برای انتقال عنصر به محدوده اصلی Drop بهتر است از `event.currentTarget` استفاده کنیم.

### **اشتباه 6: نادیده گرفتن محدودیت‌های لمسی و صفحه‌کلید**

نباید فرض کنیم تمام کاربران می‌توانند با ماوس عناصر را جابه‌جا کنند.

برای قابلیت‌های مهم باید روش جایگزین ارائه شود.

## **16. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Drag and Drop|کشیدن و رها کردن|
|Draggable|قابل کشیدن|
|Drop Zone|محدوده رها کردن|
|Drag Event|رویداد کشیدن|
|Drag Start|شروع کشیدن|
|Drag Over|حرکت روی محدوده مقصد|
|Drag End|پایان کشیدن|
|Drop|رها کردن|
|DataTransfer|شیء انتقال اطلاعات|
|setData()|ذخیره اطلاعات انتقالی|
|getData()|دریافت اطلاعات انتقالی|
|clearData()|پاک کردن اطلاعات انتقالی|
|setDragImage()|تعیین تصویر نمایشی Drag|
|effectAllowed|عملیات مجاز در Drag|
|dropEffect|نوع عملیات Drop|
|preventDefault()|جلوگیری از رفتار پیش‌فرض|
|appendChild()|افزودن یا انتقال فرزند|
|cloneNode()|کپی کردن یک عنصر|
|event.target|عنصر هدف رویداد|
|event.currentTarget|عنصر دارای Event Listener|
|Copy|کپی کردن|
|Move|جابه‌جا کردن|
|Pointer Events|رویدادهای ورودی اشاره‌گر|

## **17. تمرین‌ها**

### **تمرین 1: ساخت عنصر قابل کشیدن**

یک عنصر `<div>` بسازید که قابلیت Drag داشته باشد.

**پاسخ:**

```
<div draggable="true">
    Drag Me
</div>
```

### **تمرین 2: ذخیره ID عنصر**

تابعی بنویسید که هنگام شروع Drag، شناسه عنصر را ذخیره کند.

**پاسخ:**

```
function dragStart(event) {
    event.dataTransfer.setData(
        "text",
        event.target.id
    );
}
```

### **تمرین 3: ساخت Drop Zone**

یک محدوده بسازید که امکان Drop کردن عناصر را داشته باشد.

**پاسخ:**

```
<div
    id="dropZone"
    ondragover="dragOver(event)"
>
    Drop Here
</div>

<script>
    function dragOver(event) {
        event.preventDefault();
    }
</script>
```

### **تمرین 4: انتقال عنصر**

کدی بنویسید که عنصر کشیده‌شده را به محدوده مقصد منتقل کند.

**پاسخ:**

```
function dropHandler(event) {
    event.preventDefault();

    const id = event.dataTransfer.getData("text");

    const element = document.getElementById(id);

    event.currentTarget.appendChild(element);
}
```

### **تمرین 5: کپی کردن عنصر**

کدی بنویسید که به جای انتقال عنصر، یک نسخه از آن را در مقصد ایجاد کند.

**پاسخ:**

```
function dropHandler(event) {
    event.preventDefault();

    const id = event.dataTransfer.getData("text");

    const element = document.getElementById(id);

    const copy = element.cloneNode(true);

    copy.removeAttribute("id");

    event.currentTarget.appendChild(copy);
}
```

## **18. Mini Project: ساخت سیستم انتقال کارت‌ها با Drag and Drop**

در این پروژه یک سیستم ساده مدیریت وظایف طراحی می‌کنیم.

امکانات پروژه:

- ایجاد چند کارت وظیفه
    
- کشیدن کارت‌ها
    
- انتقال کارت‌ها بین ستون‌ها
    
- نمایش محدوده مقصد هنگام Drag
    
- مشخص کردن نوع عملیات Move
    
- نمایش پیام پس از انتقال کارت
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Drag and Drop Task Board</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background-color: #f4f4f4;
        }

        .board {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .column {
            width: 250px;
            min-height: 300px;
            padding: 15px;
            background-color: white;
            border: 1px solid #ccc;
            border-radius: 8px;
        }

        .card {
            padding: 15px;
            margin-bottom: 10px;
            background-color: lightblue;
            border-radius: 5px;
            cursor: move;
        }

        .dragging {
            opacity: 0.5;
        }

        .drag-over {
            background-color: #e0f0ff;
            border: 2px dashed #007bff;
        }

        #status {
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h1>Task Management Board</h1>

    <div class="board">

        <section
            class="column"
            id="todo"
            aria-label="To Do"
        >
            <h2>To Do</h2>

            <div
                class="card"
                id="task1"
                draggable="true"
            >
                Learn HTML
            </div>

            <div
                class="card"
                id="task2"
                draggable="true"
            >
                Learn CSS
            </div>
        </section>

        <section
            class="column"
            id="progress"
            aria-label="In Progress"
        >
            <h2>In Progress</h2>

            <div
                class="card"
                id="task3"
                draggable="true"
            >
                Learn JavaScript
            </div>
        </section>

        <section
            class="column"
            id="done"
            aria-label="Done"
        >
            <h2>Done</h2>
        </section>

    </div>

    <p id="status" aria-live="polite">
        Drag a task to another column.
    </p>

    <script>
        const cards = document.querySelectorAll(".card");

        const columns = document.querySelectorAll(".column");

        const status = document.getElementById("status");

        // Start dragging

        cards.forEach(card => {
            card.addEventListener("dragstart", function(event) {
                event.dataTransfer.setData(
                    "text/plain",
                    event.currentTarget.id
                );

                event.dataTransfer.effectAllowed = "move";

                event.currentTarget.classList.add("dragging");
            });

            // End dragging

            card.addEventListener("dragend", function(event) {
                event.currentTarget.classList.remove("dragging");
            });
        });

        // Configure drop zones

        columns.forEach(column => {

            column.addEventListener("dragenter", function() {
                this.classList.add("drag-over");
            });

            column.addEventListener("dragover", function(event) {
                event.preventDefault();

                event.dataTransfer.dropEffect = "move";
            });

            column.addEventListener("dragleave", function(event) {
                if (!this.contains(event.relatedTarget)) {
                    this.classList.remove("drag-over");
                }
            });

            column.addEventListener("drop", function(event) {
                event.preventDefault();

                const cardId =
                    event.dataTransfer.getData("text/plain");

                const card = document.getElementById(cardId);

                if (card && card.classList.contains("card")) {
                    event.currentTarget.appendChild(card);

                    status.textContent =
                        card.textContent.trim() +
                        " moved to " +
                        event.currentTarget.querySelector("h2").textContent;
                }

                event.currentTarget.classList.remove("drag-over");
            });
        });
    </script>

</body>
</html>
```

### **توضیح بخش‌های پروژه**

**1. ساخت کارت‌ها**

هر کارت دارای ویژگی `draggable="true"` است.

**2. شروع Drag**

با اجرای `dragstart`، شناسه کارت در DataTransfer ذخیره می‌شود.

**3. تنظیم نوع عملیات**

```
event.dataTransfer.effectAllowed = "move";
```

مشخص می‌کند که عملیات انتقال از نوع Move باشد.

**4. ایجاد محدوده Drop**

هر ستون با رویداد `dragover` به مقصد قابل Drop تبدیل می‌شود.

**5. انتقال کارت**

با استفاده از `appendChild()` کارت به ستون جدید منتقل می‌شود.

**6. نمایش پیام**

با استفاده از `aria-live="polite"` تغییر وضعیت برای فناوری‌های کمکی نیز قابل اعلام است.

**نکته تکمیلی:** این پروژه برای یادگیری Drag and Drop با ماوس طراحی شده است. برای استفاده واقعی باید امکان جابه‌جایی کارت‌ها با صفحه‌کلید و دستگاه‌های لمسی نیز اضافه شود.

## **19. سؤالات ارزیابی**

1. Drag and Drop API چیست؟
    
2. ویژگی `draggable` چه کاربردی دارد؟
    
3. مقادیر معتبر `draggable` چیست؟
    
4. رویداد `dragstart` چه زمانی اجرا می‌شود؟
    
5. متد `setData()` چه کاری انجام می‌دهد؟
    
6. شیء `dataTransfer` چیست؟
    
7. رویداد `dragover` چه کاربردی دارد؟
    
8. چرا در رویداد `dragover` از `preventDefault()` استفاده می‌کنیم؟
    
9. رویداد `drop` چه زمانی اجرا می‌شود؟
    
10. متد `getData()` چه کاربردی دارد؟
    
11. چگونه یک عنصر را به محدوده مقصد منتقل می‌کنیم؟
    
12. تفاوت `event.target` و `event.currentTarget` چیست؟
    
13. رویداد `dragend` چه زمانی اجرا می‌شود؟
    
14. رویداد `dragleave` چه زمانی اجرا می‌شود؟
    
15. متد `clearData()` چه کاری انجام می‌دهد؟
    
16. متد `setDragImage()` چه کاربردی دارد؟
    
17. تفاوت `effectAllowed` و `dropEffect` چیست؟
    
18. تفاوت عملیات Copy و Move چیست؟
    
19. متد `cloneNode()` چه کاری انجام می‌دهد؟
    
20. چرا باید برای کاربران صفحه‌کلید روش جایگزین Drag and Drop ارائه کنیم؟
    

## **20. جمع‌بندی فصل**

در این فصل با HTML Drag and Drop API و روش جابه‌جایی عناصر در صفحات وب آشنا شدیم.

نکات کلیدی:

- Drag and Drop API امکان کشیدن و رها کردن عناصر را فراهم می‌کند.
    
- با `draggable="true"` یک عنصر را قابل کشیدن می‌کنیم.
    
- رویداد `dragstart` هنگام شروع عملیات Drag اجرا می‌شود.
    
- متد `setData()` اطلاعات عنصر را ذخیره می‌کند.
    
- رویداد `dragover` هنگام حرکت عنصر روی محدوده مقصد اجرا می‌شود.
    
- متد `preventDefault()` امکان Drop را فراهم می‌کند.
    
- رویداد `drop` هنگام رها کردن عنصر اجرا می‌شود.
    
- متد `getData()` اطلاعات ذخیره‌شده را دریافت می‌کند.
    
- متد `appendChild()` عنصر را به مقصد منتقل می‌کند.
    
- متد `cloneNode()` امکان کپی کردن عنصر را فراهم می‌کند.
    
- `effectAllowed` و `dropEffect` نوع عملیات Drag and Drop را کنترل می‌کنند.
    
- برای ساخت رابط‌های کاربری دسترس‌پذیر باید روش‌های جایگزین صفحه‌کلید و لمسی نیز در نظر گرفته شوند.
    

---