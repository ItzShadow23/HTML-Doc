# **HTML Canvas**

## **1. مقدمه‌ای بر HTML Canvas**

عنصر `<canvas>` در HTML برای رسم و نمایش گرافیک به‌صورت پویا (Dynamic Graphics) در صفحات وب استفاده می‌شود.

با استفاده از Canvas می‌توان شکل‌ها، خطوط، دایره‌ها، متن‌ها، رنگ‌ها، گرادیان‌ها و تصاویر را درون یک محدوده مستطیلی رسم کرد.

نکته مهم این است که خود HTML Canvas فقط یک **محل یا بوم برای رسم (Drawing Surface)** ایجاد می‌کند. برای انجام عملیات رسم، باید از JavaScript استفاده کنیم.

### **Canvas چه کاربردهایی دارد؟**

از Canvas می‌توان برای ساخت موارد زیر استفاده کرد:

- بازی‌های دوبعدی (2D Games)
    
- نمودارها و گراف‌ها (Charts and Graphs)
    
- ابزارهای نقاشی (Drawing Tools)
    
- ویرایشگرهای تصویر (Image Editors)
    
- انیمیشن‌های دوبعدی (2D Animations)
    
- نمایش داده‌های گرافیکی (Data Visualization)
    
- افکت‌های تصویری (Visual Effects)
    

### **تفاوت HTML و JavaScript در Canvas**

هرکدام وظیفه مشخصی دارند:

|فناوری|وظیفه|
|---|---|
|HTML|ایجاد محدوده Canvas|
|CSS|تعیین ظاهر، اندازه ظاهری و حاشیه Canvas|
|JavaScript|رسم شکل‌ها، خطوط، متن‌ها و تصاویر|

## **2. ساختار اولیه Canvas**

برای ایجاد یک Canvas از تگ `<canvas>` استفاده می‌کنیم.

### **Syntax**

```
<canvas id="myCanvas" width="200" height="100"></canvas>
```

### **بررسی ویژگی‌ها**

|ویژگی|توضیح|
|---|---|
|`canvas`|ایجاد محدوده رسم|
|`id`|شناسه برای دسترسی به Canvas در JavaScript|
|`width`|عرض داخلی Canvas برحسب پیکسل|
|`height`|ارتفاع داخلی Canvas برحسب پیکسل|

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Canvas Example</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="200"
        height="100"
        style="border: 1px solid black;">
    </canvas>

</body>
</html>
```

در این مثال یک Canvas با عرض `200` پیکسل و ارتفاع `100` پیکسل ایجاد شده است.

با استفاده از CSS یک حاشیه مشکی نیز به آن اضافه کرده‌ایم.

### **نکات مهم**

- Canvas به‌صورت پیش‌فرض حاشیه (Border) ندارد.
    
- Canvas به‌صورت پیش‌فرض محتوای گرافیکی ندارد.
    
- بهتر است همیشه برای Canvas یک `id` مشخص کنیم تا بتوانیم آن را در JavaScript انتخاب کنیم.
    
- بهتر است ویژگی‌های `width` و `height` را مستقیماً در HTML مشخص کنیم.
    
- Canvas یک عنصر مستطیلی است و محتوای آن از طریق JavaScript رسم می‌شود.
    

### **تفاوت width و height در HTML و CSS**

یکی از نکات مهم Canvas، تفاوت اندازه داخلی آن با اندازه نمایشی آن است.

```
<canvas
    id="myCanvas"
    width="500"
    height="300"
    style="width: 250px; height: 150px;">
</canvas>
```

در این مثال:

- اندازه داخلی Canvas برابر `500 × 300` پیکسل است.
    
- اندازه نمایشی آن با CSS برابر `250 × 150` پیکسل است.
    

Canvas در این حالت محتوای خود را در اندازه کوچک‌تری نمایش می‌دهد.

**نکته:** تغییر اندازه Canvas با CSS با تغییر ویژگی‌های `width` و `height` یکسان نیست. تغییر اندازه داخلی Canvas می‌تواند محتوای رسم‌شده را پاک کند و سیستم مختصات آن را تغییر دهد.

## **3. اتصال JavaScript به Canvas**

برای رسم گرافیک ابتدا باید Canvas را در JavaScript انتخاب کنیم.

سپس از متد `getContext()` برای دریافت محیط رسم استفاده می‌کنیم.

### **Syntax**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
```

### **بررسی کد**

**مرحله اول: انتخاب Canvas**

```
const canvas = document.getElementById("myCanvas");
```

با استفاده از `getElementById()` عنصری را انتخاب می‌کنیم که شناسه آن `myCanvas` است.

**مرحله دوم: دریافت Context**

```
const ctx = canvas.getContext("2d");
```

متد `getContext()` محیطی را برای انجام عملیات رسم در اختیار ما قرار می‌دهد.

عبارت `"2d"` مشخص می‌کند که قصد داریم از محیط رسم دوبعدی استفاده کنیم.

### **Context چیست؟**

Context محیطی است که متدها و ویژگی‌های موردنیاز برای رسم را در اختیار JavaScript قرار می‌دهد.

برای مثال:

- رسم مستطیل
    
- رسم دایره
    
- رسم خط
    
- نوشتن متن
    
- تعیین رنگ
    
- ایجاد گرادیان
    
- رسم تصویر
    

در مثال‌های این فصل از متغیر `ctx` برای نگهداری Context استفاده می‌کنیم.

## **4. رسم خط در Canvas**

برای رسم خط از متدهای زیر استفاده می‌کنیم:

|متد|کاربرد|
|---|---|
|`moveTo()`|تعیین نقطه شروع مسیر|
|`lineTo()`|تعیین نقطه بعدی مسیر|
|`stroke()`|رسم خطوط مسیر|

### **Syntax**

```
ctx.moveTo(x, y);
ctx.lineTo(x, y);
ctx.stroke();
```

### **مثال: رسم یک خط**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Draw Line</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="200"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.moveTo(0, 0);
        ctx.lineTo(200, 100);
        ctx.stroke();
    </script>

</body>
</html>
```

### **توضیح کد**

```
ctx.moveTo(0, 0);
```

نقطه شروع مسیر را در مختصات `(0, 0)` قرار می‌دهد.

```
ctx.lineTo(200, 100);
```

نقطه بعدی مسیر را در مختصات `(200, 100)` مشخص می‌کند.

```
ctx.stroke();
```

مسیر مشخص‌شده را به‌صورت خط رسم می‌کند.

### **سیستم مختصات Canvas**

Canvas از سیستم مختصات دوبعدی استفاده می‌کند.

- نقطه `(0, 0)` در گوشه بالا و سمت چپ قرار دارد.
    
- مقدار `x` به سمت راست افزایش پیدا می‌کند.
    
- مقدار `y` به سمت پایین افزایش پیدا می‌کند.
    

برای مثال:

|مختصات|موقعیت|
|---|---|
|`(0, 0)`|گوشه بالا و چپ|
|`(100, 0)`|100 پیکسل به سمت راست|
|`(0, 100)`|100 پیکسل به سمت پایین|
|`(100, 100)`|100 پیکسل به راست و پایین|

### **نکته مهم**

متدهای `moveTo()` و `lineTo()` مسیر را مشخص می‌کنند، اما به‌تنهایی چیزی را روی Canvas نمایش نمی‌دهند.

برای نمایش مسیر باید از `stroke()` استفاده کنیم.

## **5. رسم دایره در Canvas**

برای رسم دایره از متد `arc()` استفاده می‌کنیم.

### **Syntax**

```
ctx.beginPath();

ctx.arc(
    x,
    y,
    radius,
    startAngle,
    endAngle
);

ctx.stroke();
```

### **پارامترهای arc**

|پارامتر|توضیح|
|---|---|
|`x`|مختصات افقی مرکز دایره|
|`y`|مختصات عمودی مرکز دایره|
|`radius`|شعاع دایره|
|`startAngle`|زاویه شروع|
|`endAngle`|زاویه پایان|

زاویه‌ها در متد `arc()` برحسب Radian هستند، نه Degree.

برای رسم یک دایره کامل از مقدار زیر استفاده می‌کنیم:

```
2 * Math.PI
```

زیرا یک دور کامل برابر با \(2\pi\) رادیان است.

### **مثال: رسم دایره**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Draw Circle</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="200"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.beginPath();

        ctx.arc(95, 50, 40, 0, 2 * Math.PI);

        ctx.stroke();
    </script>

</body>
</html>
```

### **توضیح کد**

```
ctx.beginPath();
```

یک مسیر جدید ایجاد می‌کند.

```
ctx.arc(95, 50, 40, 0, 2 * Math.PI);
```

دایره‌ای با مشخصات زیر ایجاد می‌کند:

- مرکز افقی: `95`
    
- مرکز عمودی: `50`
    
- شعاع: `40`
    
- زاویه شروع: `0`
    
- زاویه پایان: `2 * Math.PI`
    

```
ctx.stroke();
```

محیط دایره را رسم می‌کند.

### **تفاوت beginPath و stroke**

- `beginPath()` مسیر جدیدی را آغاز می‌کند.
    
- `stroke()` مسیر را به‌صورت خط دور (Outline) نمایش می‌دهد.
    

اگر بخواهیم داخل دایره نیز رنگ‌آمیزی شود، می‌توانیم از `fill()` استفاده کنیم.

## **6. رسم متن در Canvas**

برای نوشتن متن در Canvas از متد `fillText()` استفاده می‌کنیم.

### **Syntax**

```
ctx.fillText(text, x, y);
```

|پارامتر|توضیح|
|---|---|
|`text`|متن موردنظر|
|`x`|موقعیت افقی متن|
|`y`|موقعیت عمودی متن|

### **مثال: رسم متن**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Draw Text</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="300"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.font = "30px Arial";

        ctx.fillText("Hello World", 10, 50);
    </script>

</body>
</html>
```

### **توضیح کد**

```
ctx.font = "30px Arial";
```

فونت متن را مشخص می‌کند.

در این مثال:

- اندازه فونت: `30px`
    
- خانواده فونت: `Arial`
    

```
ctx.fillText("Hello World", 10, 50);
```

متن `Hello World` را در مختصات مشخص‌شده رسم می‌کند.

### **fillText چیست؟**

متد `fillText()` متن را به‌صورت توپر (Filled Text) رسم می‌کند.

یعنی حروف دارای رنگ داخلی هستند.

### **نکته**

برای رسم متن می‌توانیم قبل از `fillText()` رنگ آن را نیز مشخص کنیم:

```
ctx.fillStyle = "blue";
ctx.font = "30px Arial";

ctx.fillText("Hello World", 10, 50);
```

## **7. رسم متن توخالی با strokeText**

متد `strokeText()` متن را به‌صورت خطوط دور حروف رسم می‌کند.

### **Syntax**

```
ctx.strokeText(text, x, y);
```

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Stroke Text</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="300"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        ctx.font = "30px Arial";

        ctx.strokeText("Hello World", 10, 50);
    </script>

</body>
</html>
```

### **تفاوت fillText و strokeText**

|متد|کاربرد|
|---|---|
|`fillText()`|رسم متن توپر|
|`strokeText()`|رسم خطوط دور متن|

### **ترکیب هر دو**

می‌توانیم هر دو متد را برای یک متن استفاده کنیم:

```
ctx.font = "30px Arial";

ctx.fillStyle = "blue";
ctx.strokeStyle = "red";

ctx.fillText("Hello", 10, 50);
ctx.strokeText("Hello", 10, 50);
```

در این مثال متن دارای رنگ داخلی آبی و خطوط دور قرمز خواهد بود.

## **8. رسم مستطیل با گرادیان خطی**

گرادیان (Gradient) به معنی ترکیب تدریجی چند رنگ است.

برای ایجاد گرادیان خطی (Linear Gradient) از متد `createLinearGradient()` استفاده می‌کنیم.

### **Syntax**

```
const gradient = ctx.createLinearGradient(x1, y1, x2, y2);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`x1`|مختصات افقی نقطه شروع|
|`y1`|مختصات عمودی نقطه شروع|
|`x2`|مختصات افقی نقطه پایان|
|`y2`|مختصات عمودی نقطه پایان|

پس از ایجاد گرادیان، باید رنگ‌های آن را با `addColorStop()` مشخص کنیم.

### **متد addColorStop**

```
gradient.addColorStop(position, color);
```

|پارامتر|توضیح|
|---|---|
|`position`|موقعیت رنگ در گرادیان|
|`color`|رنگ موردنظر|

مقدار `position` باید بین `0` و `1` باشد.

- `0` یعنی ابتدای گرادیان.
    
- `1` یعنی انتهای گرادیان.
    
- `0.5` یعنی وسط گرادیان.
    

### **مثال: گرادیان قرمز به سفید**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Linear Gradient</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="200"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        const grd = ctx.createLinearGradient(0, 0, 200, 0);

        grd.addColorStop(0, "red");
        grd.addColorStop(1, "white");

        ctx.fillStyle = grd;

        ctx.fillRect(10, 10, 150, 80);
    </script>

</body>
</html>
```

### **توضیح کد**

```
const grd = ctx.createLinearGradient(0, 0, 200, 0);
```

یک گرادیان خطی از نقطه `(0, 0)` تا نقطه `(200, 0)` ایجاد می‌کند.

چون مقدار `y` در ابتدا و انتها یکسان است، گرادیان در جهت افقی تغییر می‌کند.

```
grd.addColorStop(0, "red");
grd.addColorStop(1, "white");
```

رنگ ابتدای گرادیان قرمز و رنگ انتهای آن سفید است.

```
ctx.fillStyle = grd;
```

گرادیان را به‌عنوان رنگ پرکننده انتخاب می‌کند.

```
ctx.fillRect(10, 10, 150, 80);
```

یک مستطیل با رنگ گرادیانی رسم می‌کند.

### **نکته**

برای اضافه کردن رنگ‌های بیشتر می‌توانیم چندین `addColorStop()` داشته باشیم:

```
const grd = ctx.createLinearGradient(0, 0, 200, 0);

grd.addColorStop(0, "red");
grd.addColorStop(0.5, "yellow");
grd.addColorStop(1, "blue");

ctx.fillStyle = grd;
ctx.fillRect(10, 10, 180, 80);
```

## **9. رسم گرادیان دایره‌ای**

برای ایجاد گرادیان دایره‌ای (Radial Gradient) از متد `createRadialGradient()` استفاده می‌کنیم.

این نوع گرادیان از ترکیب دو دایره برای ایجاد تغییر تدریجی رنگ استفاده می‌کند.

### **Syntax**

```
const gradient = ctx.createRadialGradient(
    x1, y1, r1,
    x2, y2, r2
);
```

پارامترها:

|پارامتر|توضیح|
|---|---|
|`x1`|مختصات افقی مرکز دایره اول|
|`y1`|مختصات عمودی مرکز دایره اول|
|`r1`|شعاع دایره اول|
|`x2`|مختصات افقی مرکز دایره دوم|
|`y2`|مختصات عمودی مرکز دایره دوم|
|`r2`|شعاع دایره دوم|

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Radial Gradient</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="200"
        height="100"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        const grd = ctx.createRadialGradient(
            75, 50, 5,
            90, 60, 100
        );

        grd.addColorStop(0, "red");
        grd.addColorStop(1, "white");

        ctx.fillStyle = grd;

        ctx.fillRect(10, 10, 150, 80);
    </script>

</body>
</html>
```

### **توضیح کد**

```
const grd = ctx.createRadialGradient(
    75, 50, 5,
    90, 60, 100
);
```

دو دایره برای ایجاد گرادیان تعریف می‌کند.

```
grd.addColorStop(0, "red");
grd.addColorStop(1, "white");
```

رنگ مرکز گرادیان قرمز و رنگ انتهای آن سفید است.

```
ctx.fillStyle = grd;
ctx.fillRect(10, 10, 150, 80);
```

گرادیان را به‌عنوان رنگ پرکننده مستطیل استفاده می‌کند.

### **تفاوت Linear Gradient و Radial Gradient**

|ویژگی|Linear Gradient|Radial Gradient|
|---|---|---|
|متد|`createLinearGradient()`|`createRadialGradient()`|
|نوع تغییر رنگ|در امتداد یک خط|بین دو دایره|
|کاربرد|پس‌زمینه‌ها و نوارهای رنگی|افکت‌های نور و سایه|
|پارامترها|4 مختصات|6 پارامتر|

## **10. رسم تصویر در Canvas**

برای نمایش یک تصویر داخل Canvas از متد `drawImage()` استفاده می‌کنیم.

### **Syntax ساده**

```
ctx.drawImage(image, x, y);
```

|پارامتر|توضیح|
|---|---|
|`image`|تصویر موردنظر|
|`x`|موقعیت افقی تصویر|
|`y`|موقعیت عمودی تصویر|

### **مثال**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Draw Image</title>
</head>
<body>

    <img
        id="scream"
        src="image.jpg"
        alt="Example Image"
        width="200">

    <canvas
        id="myCanvas"
        width="300"
        height="200"
        style="border: 1px solid black;">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        const img = document.getElementById("scream");

        ctx.drawImage(img, 10, 10);
    </script>

</body>
</html>
```

### **توضیح کد**

```
const img = document.getElementById("scream");
```

تصویر موجود در HTML را انتخاب می‌کند.

```
ctx.drawImage(img, 10, 10);
```

تصویر را در مختصات `(10, 10)` داخل Canvas رسم می‌کند.

### **نکته مهم درباره بارگذاری تصویر**

تصاویر ممکن است بلافاصله پس از اجرای JavaScript آماده نباشند.

به همین دلیل بهتر است رسم تصویر را پس از بارگذاری کامل آن انجام دهیم:

```
const img = document.getElementById("scream");

img.onload = function () {
    ctx.drawImage(img, 10, 10);
};
```

اگر تصویر از قبل بارگذاری شده باشد، بهتر است وضعیت `complete` نیز بررسی شود:

```
function drawImageToCanvas() {
    if (img.complete && img.naturalWidth > 0) {
        ctx.drawImage(img, 10, 10);
    }
}

img.onload = drawImageToCanvas;
drawImageToCanvas();
```

### **نسخه‌های مختلف drawImage**

متد `drawImage()` فقط برای تعیین موقعیت تصویر نیست. می‌توانیم اندازه تصویر را نیز مشخص کنیم.

**تعیین اندازه تصویر:**

```
ctx.drawImage(img, 10, 10, 150, 100);
```

در این حالت تصویر با عرض `150` و ارتفاع `100` رسم می‌شود.

**انتخاب بخشی از تصویر:**

```
ctx.drawImage(
    img,
    0, 0, 100, 100,
    10, 10, 150, 150
);
```

در این نسخه می‌توانیم بخشی از تصویر اصلی را انتخاب کنیم و آن را در اندازه و موقعیت دیگری داخل Canvas رسم کنیم.

## **11. ویژگی‌ها و متدهای مهم Canvas**

در این فصل با چند متد و ویژگی مهم آشنا شدیم.

### **متدهای اصلی**

|متد|توضیح|
|---|---|
|`getContext()`|دریافت محیط رسم|
|`moveTo()`|تعیین نقطه شروع مسیر|
|`lineTo()`|تعیین نقطه بعدی مسیر|
|`stroke()`|رسم خطوط مسیر|
|`beginPath()`|شروع مسیر جدید|
|`arc()`|رسم قوس یا دایره|
|`fillText()`|رسم متن توپر|
|`strokeText()`|رسم خطوط دور متن|
|`createLinearGradient()`|ایجاد گرادیان خطی|
|`createRadialGradient()`|ایجاد گرادیان دایره‌ای|
|`addColorStop()`|تعیین رنگ در موقعیت مشخص گرادیان|
|`fillRect()`|رسم مستطیل توپر|
|`drawImage()`|رسم تصویر|

### **ویژگی‌های مهم Context**

|ویژگی|توضیح|
|---|---|
|`fillStyle`|تعیین رنگ یا الگوی پرکننده|
|`strokeStyle`|تعیین رنگ خطوط دور|
|`font`|تعیین فونت متن|

### **متدهای تکمیلی کاربردی**

**رسم مستطیل توپر:**

```
ctx.fillRect(10, 10, 100, 50);
```

**رسم مستطیل توخالی:**

```
ctx.strokeRect(10, 10, 100, 50);
```

**پاک کردن بخشی از Canvas:**

```
ctx.clearRect(10, 10, 100, 50);
```

**پر کردن مسیر:**

```
ctx.fill();
```

**تعیین رنگ خطوط:**

```
ctx.strokeStyle = "red";
```

**تعیین رنگ داخل شکل‌ها:**

```
ctx.fillStyle = "blue";
```

## **12. تفاوت fill و stroke**

یکی از مفاهیم مهم در Canvas تفاوت بین `fill()` و `stroke()` است.

|متد|کاربرد|
|---|---|
|`fill()`|رنگ‌آمیزی داخل مسیر|
|`stroke()`|رسم خطوط دور مسیر|

### **مثال**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.fillStyle = "blue";
ctx.fillRect(10, 10, 100, 50);

ctx.strokeStyle = "red";
ctx.strokeRect(130, 10, 100, 50);
```

در این مثال:

- مستطیل اول با رنگ آبی پر شده است.
    
- مستطیل دوم فقط دارای خطوط دور قرمز است.
    

### **مثال ترکیبی**

```
ctx.fillStyle = "yellow";
ctx.strokeStyle = "black";

ctx.fillRect(10, 10, 100, 50);
ctx.strokeRect(10, 10, 100, 50);
```

در این مثال مستطیل دارای رنگ داخلی زرد و حاشیه مشکی است.

## **13. تفاوت Canvas و SVG**

هر دو فناوری Canvas و SVG برای نمایش گرافیک در صفحات وب استفاده می‌شوند، اما ساختار و کاربرد آن‌ها متفاوت است.

|ویژگی|Canvas|SVG|
|---|---|---|
|نوع گرافیک|مبتنی بر پیکسل (Raster-like Drawing Surface)|مبتنی بر بردار (Vector)|
|روش رسم|JavaScript|عناصر HTML مانند XML|
|مقیاس‌پذیری|ممکن است با بزرگ‌نمایی کیفیت کاهش یابد|بدون افت کیفیت در بزرگ‌نمایی|
|دسترسی به عناصر|عناصر رسم‌شده به‌صورت جداگانه در DOM وجود ندارند|عناصر گرافیکی در DOM قابل دسترسی هستند|
|کاربرد|بازی، نقاشی و گرافیک پویا|آیکون، نمودار و اشکال مقیاس‌پذیر|
|مدیریت اشکال|معمولاً با JavaScript انجام می‌شود|هر شکل می‌تواند عنصر مستقلی باشد|

### **چه زمانی از Canvas استفاده کنیم؟**

- وقتی تعداد زیادی عملیات رسم داریم.
    
- وقتی به انیمیشن‌های دوبعدی نیاز داریم.
    
- وقتی قصد ساخت بازی دوبعدی داریم.
    
- وقتی می‌خواهیم پیکسل‌های تصویر را پردازش کنیم.
    

### **چه زمانی از SVG استفاده کنیم؟**

- وقتی به گرافیک برداری نیاز داریم.
    
- وقتی کیفیت در اندازه‌های مختلف اهمیت دارد.
    
- وقتی می‌خواهیم هر شکل را جداگانه با CSS یا JavaScript کنترل کنیم.
    
- وقتی گرافیک شامل تعداد محدودی شکل و مسیر است.
    

## **14. نکات مهم و قوانین Canvas**

- Canvas فقط یک محدوده برای رسم ایجاد می‌کند و برای رسم محتوا به JavaScript نیاز دارد.
    
- برای دسترسی به Canvas در JavaScript بهتر است از `id` استفاده کنیم.
    
- برای رسم دوبعدی از `getContext("2d")` استفاده می‌کنیم.
    
- مختصات `(0, 0)` در گوشه بالا و چپ Canvas قرار دارد.
    
- مقدار `x` به سمت راست و مقدار `y` به سمت پایین افزایش می‌یابد.
    
- برای رسم مسیر از `moveTo()` و `lineTo()` استفاده می‌کنیم.
    
- برای نمایش مسیر از `stroke()` استفاده می‌کنیم.
    
- برای رسم دایره از `arc()` استفاده می‌کنیم.
    
- برای رسم متن توپر از `fillText()` استفاده می‌کنیم.
    
- برای رسم خطوط دور متن از `strokeText()` استفاده می‌کنیم.
    
- برای ایجاد گرادیان خطی از `createLinearGradient()` استفاده می‌کنیم.
    
- برای ایجاد گرادیان دایره‌ای از `createRadialGradient()` استفاده می‌کنیم.
    
- برای رسم تصویر از `drawImage()` استفاده می‌کنیم.
    
- بهتر است اندازه داخلی Canvas با ویژگی‌های `width` و `height` مشخص شود.
    
- برای رسم تصویر باید از بارگذاری کامل آن اطمینان حاصل کنیم.
    
- محتوای Canvas به‌صورت خودکار برای فناوری‌های کمکی قابل دسترسی نیست؛ بهتر است جایگزین متنی یا توضیح مناسب نیز ارائه شود.
    

## **15. اشتباهات رایج**

### **اشتباه 1: فراموش کردن getContext()**

کد اشتباه:

```
const canvas = document.getElementById("myCanvas");

canvas.fillRect(10, 10, 100, 50);
```

مشکل: متد `fillRect()` متعلق به Context است، نه خود عنصر Canvas.

کد صحیح:

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.fillRect(10, 10, 100, 50);
```

### **اشتباه 2: استفاده نکردن از stroke()**

کد ناقص:

```
ctx.moveTo(0, 0);
ctx.lineTo(100, 100);
```

مشکل: مسیر مشخص شده اما هنوز رسم نشده است.

کد صحیح:

```
ctx.moveTo(0, 0);
ctx.lineTo(100, 100);

ctx.stroke();
```

### **اشتباه 3: استفاده از درجه به‌جای رادیان**

کد اشتباه:

```
ctx.arc(100, 50, 40, 0, 360);
```

مشکل: پارامترهای زاویه در `arc()` برحسب Radian هستند.

کد صحیح:

```
ctx.arc(100, 50, 40, 0, 2 * Math.PI);
```

### **اشتباه 4: رسم تصویر قبل از بارگذاری**

کد مشکل‌دار:

```
const img = document.getElementById("myImage");

ctx.drawImage(img, 10, 10);
```

ممکن است تصویر هنوز بارگذاری نشده باشد.

کد بهتر:

```
img.onload = function () {
    ctx.drawImage(img, 10, 10);
};
```

### **اشتباه 5: اشتباه گرفتن fillStyle و strokeStyle**

```
ctx.fillStyle = "red";
ctx.stroke();
```

در این مثال رنگ خطوط دور با `strokeStyle` تعیین می‌شود، نه `fillStyle`.

کد صحیح:

```
ctx.strokeStyle = "red";

ctx.strokeRect(10, 10, 100, 50);
```

### **اشتباه 6: نادیده گرفتن اندازه داخلی Canvas**

```
<canvas id="myCanvas" style="width: 500px; height: 300px;"></canvas>
```

در این حالت اندازه داخلی Canvas همچنان مقدار پیش‌فرض خود را دارد.

بهتر است اندازه داخلی را نیز مشخص کنیم:

```
<canvas
    id="myCanvas"
    width="500"
    height="300">
</canvas>
```

## **16. واژه‌نامه تخصصی**

|اصطلاح|معنی|
|---|---|
|Canvas|بوم رسم|
|Graphics|گرافیک|
|Drawing Surface|سطح رسم|
|Context|محیط رسم|
|2D|دوبعدی|
|Coordinate|مختصات|
|Radius|شعاع|
|Arc|قوس|
|Path|مسیر|
|Stroke|خطوط دور|
|Fill|پر کردن|
|Outline|خطوط پیرامونی|
|Gradient|گرادیان|
|Linear Gradient|گرادیان خطی|
|Radial Gradient|گرادیان دایره‌ای|
|Color Stop|نقطه تعیین رنگ|
|Image Rendering|نمایش تصویر|
|Pixel|پیکسل|
|Raster Graphics|گرافیک پیکسلی|
|Vector Graphics|گرافیک برداری|
|SVG|گرافیک برداری مقیاس‌پذیر|
|Dynamic Graphics|گرافیک پویا|
|Drawing Tool|ابزار رسم|
|Animation|انیمیشن|

## **17. تمرین‌های عملی**

### **تمرین 1: ایجاد Canvas**

یک صفحه HTML بسازید که دارای ویژگی‌های زیر باشد:

- یک Canvas با شناسه `myCanvas` ایجاد کند.
    
- عرض آن `400` پیکسل باشد.
    
- ارتفاع آن `200` پیکسل باشد.
    
- یک Border مشکی داشته باشد.
    

### **تمرین 2: رسم خط**

در Canvas تمرین قبل یک خط از نقطه `(0, 0)` تا `(400, 200)` رسم کنید.

### **تمرین 3: رسم دایره**

یک دایره با مشخصات زیر رسم کنید:

- مرکز: `(100, 100)`
    
- شعاع: `50`
    
- زاویه شروع: `0`
    
- زاویه پایان: `2 * Math.PI`
    

### **تمرین 4: رسم متن**

متن `Hello Canvas` را با ویژگی‌های زیر رسم کنید:

- اندازه فونت: `30px`
    
- خانواده فونت: `Arial`
    
- رنگ متن: آبی
    
- موقعیت: `(20, 50)`
    

### **تمرین 5: گرادیان**

یک مستطیل با ابعاد `200 × 100` رسم کنید که دارای گرادیان خطی از قرمز به زرد و سپس آبی باشد.

## **18. پاسخ تمرین‌ها**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Canvas</title>
</head>
<body>

    <canvas
        id="myCanvas"
        width="400"
        height="200"
        style="border: 1px solid black;">
    </canvas>

</body>
</html>
```

### **پاسخ تمرین 2**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.moveTo(0, 0);
ctx.lineTo(400, 200);

ctx.stroke();
```

### **پاسخ تمرین 3**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.beginPath();

ctx.arc(100, 100, 50, 0, 2 * Math.PI);

ctx.stroke();
```

### **پاسخ تمرین 4**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.font = "30px Arial";
ctx.fillStyle = "blue";

ctx.fillText("Hello Canvas", 20, 50);
```

### **پاسخ تمرین 5**

```
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

const grd = ctx.createLinearGradient(0, 0, 200, 0);

grd.addColorStop(0, "red");
grd.addColorStop(0.5, "yellow");
grd.addColorStop(1, "blue");

ctx.fillStyle = grd;

ctx.fillRect(10, 10, 200, 100);
```

## **19. Mini Project: طراحی کارت گرافیکی با Canvas**

در این پروژه یک کارت گرافیکی ساده با استفاده از Canvas طراحی می‌کنیم.

### **امکانات پروژه**

- ایجاد Canvas
    
- رسم پس‌زمینه رنگی
    
- رسم مستطیل با رنگ گرادیانی
    
- رسم دایره
    
- رسم متن
    
- رسم خطوط دور شکل‌ها
    

### **کد کامل پروژه**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Canvas Mini Project</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
        }

        canvas {
            border: 1px solid black;
            max-width: 100%;
        }
    </style>
</head>
<body>

    <h1>My Canvas Card</h1>

    <canvas
        id="myCanvas"
        width="500"
        height="300">
    </canvas>

    <script>
        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        // Background
        ctx.fillStyle = "#eeeeee";
        ctx.fillRect(0, 0, 500, 300);

        // Gradient
        const grd = ctx.createLinearGradient(0, 0, 500, 0);

        grd.addColorStop(0, "#2563eb");
        grd.addColorStop(1, "#9333ea");

        ctx.fillStyle = grd;
        ctx.fillRect(30, 30, 440, 240);

        // Circle
        ctx.beginPath();

        ctx.arc(250, 110, 40, 0, 2 * Math.PI);

        ctx.fillStyle = "white";
        ctx.fill();

        ctx.strokeStyle = "black";
        ctx.stroke();

        // Title
        ctx.font = "bold 30px Arial";
        ctx.fillStyle = "white";

        ctx.textAlign = "center";
        ctx.fillText("Hello Canvas", 250, 200);

        // Description
        ctx.font = "16px Arial";
        ctx.fillText("Learning HTML Graphics", 250, 230);
    </script>

</body>
</html>
```

### **بررسی بخش‌های پروژه**

**1. ایجاد پس‌زمینه**

```
ctx.fillStyle = "#eeeeee";
ctx.fillRect(0, 0, 500, 300);
```

تمام سطح Canvas را با رنگ خاکستری روشن پر می‌کند.

**2. ایجاد گرادیان**

```
const grd = ctx.createLinearGradient(0, 0, 500, 0);

grd.addColorStop(0, "#2563eb");
grd.addColorStop(1, "#9333ea");
```

یک گرادیان افقی از آبی به بنفش ایجاد می‌کند.

**3. رسم مستطیل**

```
ctx.fillStyle = grd;
ctx.fillRect(30, 30, 440, 240);
```

مستطیل اصلی کارت را با گرادیان رنگ‌آمیزی می‌کند.

**4. رسم دایره**

```
ctx.beginPath();
ctx.arc(250, 110, 40, 0, 2 * Math.PI);

ctx.fillStyle = "white";
ctx.fill();

ctx.strokeStyle = "black";
ctx.stroke();
```

یک دایره سفید با خطوط دور مشکی رسم می‌کند.

**5. رسم عنوان**

```
ctx.font = "bold 30px Arial";
ctx.fillStyle = "white";

ctx.textAlign = "center";
ctx.fillText("Hello Canvas", 250, 200);
```

عنوان را با فونت ضخیم و رنگ سفید در مرکز Canvas قرار می‌دهد.

### **چالش تکمیلی**

پروژه را توسعه دهید و امکانات زیر را اضافه کنید:

- یک دایره دوم با رنگ متفاوت رسم کنید.
    
- یک گرادیان دایره‌ای ایجاد کنید.
    
- یک تصویر داخل کارت قرار دهید.
    
- متن کارت را تغییر دهید.
    
- یک دکمه HTML بسازید که با کلیک روی آن Canvas پاک و دوباره رسم شود.
    

## **20. سوالات ارزیابی**

**سوال 1:** عنصر `<canvas>` چه کاربردی دارد؟

**سوال 2:** آیا Canvas به‌تنهایی می‌تواند شکل رسم کند؟

**سوال 3:** برای رسم گرافیک دوبعدی از چه متدی استفاده می‌کنیم؟

**سوال 4:** متد `moveTo()` چه کاری انجام می‌دهد؟

**سوال 5:** تفاوت `moveTo()` و `lineTo()` چیست؟

**سوال 6:** برای نمایش یک مسیر از چه متدی استفاده می‌کنیم؟

**سوال 7:** برای رسم دایره از چه متدی استفاده می‌شود؟

**سوال 8:** چرا در `arc()` از `2 * Math.PI` استفاده می‌کنیم؟

**سوال 9:** تفاوت `fillText()` و `strokeText()` چیست؟

**سوال 10:** تفاوت `createLinearGradient()` و `createRadialGradient()` چیست؟

**سوال 11:** متد `addColorStop()` چه کاربردی دارد؟

**سوال 12:** برای رسم تصویر در Canvas از چه متدی استفاده می‌کنیم؟

**سوال 13:** تفاوت `fillStyle` و `strokeStyle` چیست؟

**سوال 14:** تفاوت Canvas و SVG چیست؟

**سوال 15:** چرا بهتر است رسم تصویر را بعد از بارگذاری کامل آن انجام دهیم؟

## **21. جمع‌بندی فصل**

در این فصل با HTML Canvas آشنا شدیم و یاد گرفتیم چگونه با کمک JavaScript در صفحات وب گرافیک رسم کنیم.

مهم‌ترین مفاهیم این فصل:

- `<canvas>` برای ایجاد محدوده رسم استفاده می‌شود.
    
- `getContext("2d")` محیط رسم دوبعدی را فراهم می‌کند.
    
- `moveTo()` و `lineTo()` برای تعیین مسیر خطوط استفاده می‌شوند.
    
- `stroke()` مسیر را به‌صورت خطوط دور رسم می‌کند.
    
- `arc()` برای رسم دایره و قوس استفاده می‌شود.
    
- `fillText()` متن توپر رسم می‌کند.
    
- `strokeText()` خطوط دور متن را رسم می‌کند.
    
- `createLinearGradient()` گرادیان خطی ایجاد می‌کند.
    
- `createRadialGradient()` گرادیان دایره‌ای ایجاد می‌کند.
    
- `addColorStop()` رنگ‌های گرادیان را مشخص می‌کند.
    
- `drawImage()` برای رسم تصویر استفاده می‌شود.
    
- Canvas برای گرافیک پویا، بازی‌ها و ابزارهای رسم بسیار کاربردی است.
    

**نکته نهایی:** Canvas یک ابزار گرافیکی قدرتمند در وب است، اما برای کنترل و رسم محتوای آن باید با JavaScript آشنا باشید. HTML محدوده رسم را ایجاد می‌کند و JavaScript مسئول تولید گرافیک داخل آن است.

---