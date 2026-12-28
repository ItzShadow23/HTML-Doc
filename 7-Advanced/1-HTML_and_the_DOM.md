# **فصل 1: HTML Advanced DOM — مدل شیءگرای سند در HTML**

## **1. مقدمه**

یکی از مهم‌ترین قابلیت‌های HTML در کنار JavaScript، امکان دسترسی برنامه‌نویسی به ساختار صفحه و تغییر محتوای آن است.

مرورگر پس از دریافت کد HTML، آن را تجزیه می‌کند و یک ساختار درختی از عناصر صفحه می‌سازد. این ساختار **DOM (Document Object Model)** نام دارد.

با استفاده از DOM می‌توان:

- عناصر HTML را پیدا کرد.
    
- متن و محتوای عناصر را تغییر داد.
    
- عناصر جدید ایجاد کرد.
    
- عناصر موجود را حذف کرد.
    
- ویژگی‌ها و استایل عناصر را تغییر داد.
    
- به رویدادهای کاربران مانند کلیک و تایپ واکنش نشان داد.
    

نکته مهم این است که DOM یک مدل قابل برنامه‌ریزی از سند HTML است و JavaScript از طریق آن با صفحه تعامل می‌کند.

## **2. DOM چیست؟**

**DOM (Document Object Model)** یا مدل شیءگرای سند، یک رابط برنامه‌نویسی (API) است که مرورگر برای نمایش و مدیریت ساختار یک صفحه HTML فراهم می‌کند.

هنگامی که مرورگر یک فایل HTML را دریافت می‌کند، مراحل زیر اتفاق می‌افتد:

1. مرورگر کد HTML را دریافت می‌کند.
    
2. کد HTML را تجزیه (Parse) می‌کند.
    
3. عناصر و محتوای آن‌ها را شناسایی می‌کند.
    
4. ساختار DOM را ایجاد می‌کند.
    
5. JavaScript می‌تواند از طریق DOM به عناصر دسترسی پیدا کند و آن‌ها را تغییر دهد.
    

برای مثال، کد HTML زیر را در نظر بگیرید:

```
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Welcome to my website.</p>
</body>
</html>
```

مرورگر از این کد یک ساختار درختی ایجاد می‌کند که تقریباً به شکل زیر است:

```
Document
└── html
    ├── head
    │   └── title
    │       └── "My Website"
    └── body
        ├── h1
        │   └── "Hello World"
        └── p
            └── "Welcome to my website."
```

در این ساختار:

- `Document` نماینده کل سند است.
    
- `html` عنصر اصلی سند است.
    
- `head` شامل اطلاعات مربوط به سند است.
    
- `body` شامل محتوای قابل مشاهده صفحه است.
    
- `h1` و `p` عناصر HTML هستند.
    
- متن‌های داخل عناصر نیز به‌صورت گره‌های متنی ذخیره می‌شوند.
    

**نکته:** DOM نسخه قابل دست‌کاری و ساختاریافته سند HTML است، نه صرفاً یک کپی از کد HTML.

## **3. DOM Tree چیست؟**

**DOM Tree (درخت DOM)** ساختاری سلسله‌مراتبی است که عناصر و محتوای یک سند HTML را به شکل درخت نمایش می‌دهد.

هر قسمت از این درخت یک **Node (گره)** نام دارد.

برای مثال:

```
<body>
    <h1>Fruits</h1>

    <ul>
        <li>Apple</li>
        <li>Banana</li>
    </ul>
</body>
```

ساختار DOM آن به شکل زیر است:

```
body
├── h1
│   └── "Fruits"
└── ul
    ├── li
    │   └── "Apple"
    └── li
        └── "Banana"
```

### **3.1. انواع مهم Node**

در DOM انواع مختلفی از گره‌ها وجود دارد:

|نوع Node|توضیح|
|---|---|
|Document Node|نماینده کل سند|
|Element Node|نماینده یک عنصر HTML|
|Text Node|نماینده متن داخل عناصر|
|Attribute Node|نماینده ویژگی‌های عناصر|
|Comment Node|نماینده توضیحات HTML|

مثال:

```
<p id="intro">Hello World</p>
```

در این مثال:

- `p` یک Element Node است.
    
- `Hello World` یک Text Node است.
    
- `id` یک ویژگی (Attribute) است.
    

### **3.2. رابطه بین Nodeها**

درخت DOM از روابطی مشابه روابط خانوادگی تشکیل شده است.

**Parent Node (گره والد)**

گرهی که گره‌های دیگری مستقیماً درون آن قرار دارند.

**Child Node (گره فرزند)**

گرهی که مستقیماً داخل یک گره دیگر قرار گرفته است.

**Sibling Nodes (گره‌های خواهر و برادر)**

گره‌هایی که والد مشترک دارند.

مثال:

```
<ul>
    <li>Apple</li>
    <li>Banana</li>
</ul>
```

در این ساختار:

- `ul` والد دو عنصر `li` است.
    
- هر `li` فرزند `ul` است.
    
- دو عنصر `li` خواهر و برادر یکدیگر هستند.
    

### **3.3. تفاوت Parent، Child و Sibling**

|اصطلاح|مفهوم|
|---|---|
|Parent|عنصر والد|
|Child|عنصر فرزند|
|Sibling|عناصر دارای والد مشترک|
|Ancestor|یکی از اجداد یا والدهای بالاتر|
|Descendant|یکی از نوادگان یا عناصر پایین‌تر|

## **4. شیء document**

در JavaScript، شیء `document` نماینده سند HTML فعلی است.

این شیء نقطه شروع بسیاری از عملیات DOM محسوب می‌شود.

مثال:

```
console.log(document);
```

نمایش عنوان صفحه:

```
console.log(document.title);
```

تغییر عنوان صفحه:

```
document.title = "My New Website";
```

دسترسی به عنصر اصلی صفحه:

```
console.log(document.documentElement);
```

دسترسی به بخش `head`:

```
console.log(document.head);
```

دسترسی به بخش `body`:

```
console.log(document.body);
```

**نکته:** شیء `document` امکانات زیادی برای انتخاب، ایجاد، حذف و مدیریت عناصر HTML فراهم می‌کند.

## **5. پیدا کردن عناصر با getElementById()**

متد `getElementById()` برای پیدا کردن یک عنصر HTML بر اساس ویژگی `id` استفاده می‌شود.

### **Syntax**

```
document.getElementById("elementId");
```

مثال:

```
<p id="demo">Hello!</p>

<button onclick="changeText()">Change Text</button>

<script>
function changeText() {
    document.getElementById("demo").innerHTML = "Hello, World!";
}
</script>
```

در این مثال:

- پاراگراف دارای شناسه `demo` است.
    
- با کلیک روی دکمه، تابع `changeText()` اجرا می‌شود.
    
- متد `getElementById()` پاراگراف را پیدا می‌کند.
    
- ویژگی `innerHTML` محتوای آن را تغییر می‌دهد.
    

### **نکات مهم**

- مقدار `id` باید در یک سند HTML یکتا باشد.
    
- این متد یک عنصر را برمی‌گرداند.
    
- اگر عنصری با شناسه موردنظر وجود نداشته باشد، مقدار `null` برگردانده می‌شود.
    

مثال بررسی وجود عنصر:

```
const element = document.getElementById("demo");

if (element !== null) {
    element.textContent = "Element Found!";
}
```

### **تفاوت getElementById و querySelector**

هر دو برای انتخاب عنصر استفاده می‌شوند، اما روش کار آن‌ها متفاوت است.

```
const element1 = document.getElementById("demo");

const element2 = document.querySelector("#demo");
```

- `getElementById()` مستقیماً بر اساس شناسه جست‌وجو می‌کند.
    
- `querySelector()` از انتخابگرهای CSS پشتیبانی می‌کند.
    

## **6. پیدا کردن عناصر با getElementsByTagName()**

متد `getElementsByTagName()` تمام عناصر دارای نام تگ مشخص را پیدا می‌کند.

### **Syntax**

```
document.getElementsByTagName("tagName");
```

مثال:

```
<ul>
    <li>Apple</li>
    <li>Banana</li>
    <li>Orange</li>
</ul>

<p id="result"></p>

<script>
const items = document.getElementsByTagName("li");

document.getElementById("result").textContent =
    "Number of items: " + items.length;

console.log(items[0].textContent);
</script>
```

خروجی:

```
Number of items: 3
Apple
```

### **6.1. ویژگی length**

ویژگی `length` تعداد عناصر موجود در مجموعه را مشخص می‌کند.

```
const items = document.getElementsByTagName("li");

console.log(items.length);
```

### **6.2. دسترسی به عناصر با Index**

مجموعه عناصر از اندیس `0` شروع می‌شود.

```
const items = document.getElementsByTagName("li");

console.log(items[0]);
console.log(items[1]);
console.log(items[2]);
```

|Index|Element|
|---|---|
|0|اولین عنصر|
|1|دومین عنصر|
|2|سومین عنصر|

### **6.3. تغییر تمام عناصر با حلقه**

می‌توان با استفاده از حلقه `for` تمام عناصر پیدا شده را تغییر داد.

```
<ul>
    <li>Apple</li>
    <li>Banana</li>
    <li>Orange</li>
</ul>

<button onclick="makeRed()">Make All Red</button>

<script>
function makeRed() {
    const items = document.getElementsByTagName("li");

    for (let i = 0; i < items.length; i++) {
        items[i].style.color = "red";
    }
}
</script>
```

در این مثال:

- تمام عناصر `li` انتخاب می‌شوند.
    
- حلقه روی آن‌ها حرکت می‌کند.
    
- رنگ متن هر عنصر به قرمز تغییر می‌کند.
    

### **نکته مهم: HTMLCollection**

متد `getElementsByTagName()` یک مجموعه از نوع `HTMLCollection` برمی‌گرداند.

این مجموعه معمولاً **Live Collection** است؛ یعنی با تغییر عناصر منطبق در DOM، محتوای آن نیز به‌روزرسانی می‌شود.

مثال:

```
const items = document.getElementsByTagName("li");

console.log(items.length);
```

اگر بعداً یک عنصر `li` جدید به DOM اضافه شود، مقدار `items.length` نیز تغییر می‌کند.

## **7. ایجاد عنصر جدید با createElement()**

متد `createElement()` برای ایجاد یک عنصر HTML جدید در حافظه DOM استفاده می‌شود.

### **Syntax**

```
document.createElement("tagName");
```

مثال:

```
const newParagraph = document.createElement("p");

newParagraph.textContent = "This is a new paragraph.";
```

در این مرحله عنصر ساخته شده است، اما هنوز به صفحه اضافه نشده است.

برای نمایش آن باید از متدهایی مانند `appendChild()` استفاده کنیم.

## **8. اضافه کردن عنصر با appendChild()**

متد `appendChild()` یک گره را به انتهای فرزندان یک عنصر والد اضافه می‌کند.

### **Syntax**

```
parentElement.appendChild(newElement);
```

مثال کامل:

```
<ul id="fruits">
    <li>Apple</li>
    <li>Banana</li>
</ul>

<button onclick="addFruit()">Add Fruit</button>

<script>
function addFruit() {
    const item = document.createElement("li");

    item.textContent = "Orange";

    document.getElementById("fruits").appendChild(item);
}
</script>
```

با هر بار کلیک روی دکمه، یک عنصر جدید به انتهای فهرست اضافه می‌شود.

### **مراحل ایجاد و اضافه کردن عنصر**

1. ایجاد عنصر با `createElement()`.
    
2. تعیین محتوای آن با `textContent`.
    
3. پیدا کردن عنصر والد.
    
4. اضافه کردن عنصر جدید با `appendChild()`.
    

### **نکته مهم**

ایجاد عنصر و اضافه کردن آن دو عملیات متفاوت هستند.

```
const item = document.createElement("li");
```

این دستور فقط عنصر را ایجاد می‌کند.

اما:

```
document.getElementById("fruits").appendChild(item);
```

عنصر را به DOM اضافه می‌کند.

### **تفاوت append و appendChild**

|ویژگی|append()|appendChild()|
|---|---|---|
|اضافه کردن عنصر|بله|بله|
|اضافه کردن متن مستقیم|بله|خیر، باید Text Node باشد|
|دریافت چند ورودی|بله|خیر|
|مقدار بازگشتی|`undefined`|گره اضافه‌شده|
|استاندارد|DOM API|DOM API|

مثال:

```
const container = document.getElementById("container");

container.append("Hello ", "World");
```

در مقابل:

```
const paragraph = document.createElement("p");

paragraph.textContent = "Hello World";

container.appendChild(paragraph);
```

## **9. تفاوت DOM با HTML Source**

یکی از نکات مهم DOM این است که ساختار DOM لزوماً دقیقاً مشابه کد HTML اولیه نیست.

مرورگر هنگام تجزیه HTML ممکن است برخی عناصر موردنیاز را به ساختار DOM اضافه کند.

برای مثال، در جدول‌های HTML ممکن است مرورگر یک عنصر `tbody` ایجاد کند؛ حتی اگر در کد HTML آن را ننوشته باشیم.

مثال:

```
<table>
    <tr>
        <td>Apple</td>
        <td>Red</td>
    </tr>

    <tr>
        <td>Banana</td>
        <td>Yellow</td>
    </tr>
</table>
```

مرورگر ممکن است DOM را به شکل زیر بسازد:

```
<table>
    <tbody>
        <tr>
            <td>Apple</td>
            <td>Red</td>
        </tr>

        <tr>
            <td>Banana</td>
            <td>Yellow</td>
        </tr>
    </tbody>
</table>
```

یعنی عنصر `tbody` در DOM وجود دارد، حتی اگر در کد اولیه HTML نوشته نشده باشد.

### **بررسی وجود tbody**

```
<table>
    <tr>
        <td>Apple</td>
        <td>Red</td>
    </tr>
</table>

<p id="result"></p>

<script>
const count = document.getElementsByTagName("tbody").length;

document.getElementById("result").textContent =
    "Number of tbody elements: " + count;
</script>
```

خروجی در مرورگرهای معمول:

```
Number of tbody elements: 1
```

### **مشاهده DOM در مرورگر**

برای مشاهده ساختار DOM می‌توان از ابزارهای توسعه‌دهنده مرورگر (Developer Tools) استفاده کرد.

روش معمول:

1. روی صفحه کلیک راست کنید.
    
2. گزینه `Inspect` را انتخاب کنید.
    
3. وارد بخش `Elements` شوید.
    
4. ساختار DOM صفحه را مشاهده کنید.
    

**تفاوت Inspect و View Page Source:**

|ابزار|کاربرد|
|---|---|
|Inspect|نمایش DOM فعلی و تغییرات اعمال‌شده|
|View Page Source|نمایش کد HTML اولیه دریافت‌شده از سرور|

بنابراین، اگر JavaScript محتوای صفحه را تغییر دهد، معمولاً تغییرات را در بخش `Inspect` مشاهده می‌کنید، نه در HTML اولیه.

## **10. ویژگی‌های مهم برای تغییر محتوای DOM**

در DOM چند ویژگی پرکاربرد برای خواندن و تغییر محتوای عناصر وجود دارد.

### **10.1. textContent**

برای خواندن یا تغییر تمام محتوای متنی یک عنصر استفاده می‌شود.

```
<p id="demo">Hello World</p>

<script>
document.getElementById("demo").textContent = "Welcome!";
</script>
```

### **10.2. innerHTML**

برای خواندن یا تغییر محتوای HTML داخلی یک عنصر استفاده می‌شود.

```
<div id="demo"></div>

<script>
document.getElementById("demo").innerHTML =
    "<strong>Hello World</strong>";
</script>
```

در این مثال، متن با تگ `strong` به صفحه اضافه می‌شود.

### **10.3. innerText**

برای خواندن یا تغییر متن قابل نمایش یک عنصر استفاده می‌شود.

```
const element = document.getElementById("demo");

element.innerText = "New Text";
```

### **مقایسه ویژگی‌ها**

|ویژگی|عملکرد|
|---|---|
|`textContent`|خواندن یا تغییر محتوای متنی|
|`innerText`|خواندن یا تغییر متن قابل نمایش|
|`innerHTML`|خواندن یا تغییر HTML داخلی|

**نکته امنیتی:** استفاده از `innerHTML` برای قرار دادن داده‌های کنترل‌نشده کاربر می‌تواند باعث آسیب‌پذیری XSS شود. برای قرار دادن متن ساده، معمولاً `textContent` انتخاب امن‌تری است.

## **11. انتخاب عناصر با روش‌های دیگر**

علاوه بر دو متد معرفی‌شده، روش‌های دیگری نیز برای انتخاب عناصر وجود دارند.

### **11.1. getElementsByClassName()**

تمام عناصر دارای کلاس مشخص را انتخاب می‌کند.

```
const items = document.getElementsByClassName("item");

console.log(items.length);
```

### **11.2. querySelector()**

اولین عنصری را که با انتخابگر CSS مطابقت داشته باشد برمی‌گرداند.

```
const element = document.querySelector(".item");
```

انتخاب بر اساس ID:

```
const element = document.querySelector("#demo");
```

انتخاب بر اساس Tag:

```
const element = document.querySelector("p");
```

### **11.3. querySelectorAll()**

تمام عناصر منطبق با انتخابگر CSS را برمی‌گرداند.

```
const items = document.querySelectorAll(".item");

items.forEach(function(item) {
    item.style.color = "blue";
});
```

تفاوت مهم:

- `getElementsByTagName()` یک `HTMLCollection` زنده برمی‌گرداند.
    
- `querySelectorAll()` یک `NodeList` ایستا (Static) برمی‌گرداند.
    

## **12. حذف عناصر از DOM**

برای حذف یک عنصر از DOM می‌توان از متد `remove()` استفاده کرد.

```
<p id="demo">This paragraph will be removed.</p>

<button onclick="removeParagraph()">Remove</button>

<script>
function removeParagraph() {
    document.getElementById("demo").remove();
}
</script>
```

همچنین می‌توان از `removeChild()` استفاده کرد:

```
const parent = document.getElementById("container");

const child = document.getElementById("demo");

parent.removeChild(child);
```

- `remove()` عنصر را مستقیماً حذف می‌کند.
    
- `removeChild()` فرزند مشخصی را از والد خود حذف می‌کند.
    

## **13. تغییر ویژگی‌های عناصر**

با DOM می‌توان ویژگی‌های HTML را نیز تغییر داد.

مثال:

```
<img id="photo" src="old.jpg" alt="Old Photo">

<script>
const image = document.getElementById("photo");

image.setAttribute("src", "new.jpg");

image.setAttribute("alt", "New Photo");
</script>
```

متدهای مهم:

|متد|کاربرد|
|---|---|
|`getAttribute()`|دریافت مقدار ویژگی|
|`setAttribute()`|تنظیم مقدار ویژگی|
|`removeAttribute()`|حذف ویژگی|
|`hasAttribute()`|بررسی وجود ویژگی|

مثال:

```
const image = document.getElementById("photo");

console.log(image.getAttribute("src"));

image.setAttribute("width", "300");

image.removeAttribute("alt");

console.log(image.hasAttribute("src"));
```

## **14. تغییر CSS با DOM**

JavaScript می‌تواند استایل عناصر را از طریق ویژگی `style` تغییر دهد.

مثال:

```
<p id="demo">Hello World</p>

<script>
const element = document.getElementById("demo");

element.style.color = "red";
element.style.backgroundColor = "yellow";
element.style.fontSize = "24px";
</script>
```

نکته: در JavaScript نام ویژگی‌های CSS که خط تیره دارند معمولاً به شکل `camelCase` نوشته می‌شوند.

|CSS|JavaScript|
|---|---|
|`background-color`|`backgroundColor`|
|`font-size`|`fontSize`|
|`margin-top`|`marginTop`|
|`border-radius`|`borderRadius`|

روش دیگر استفاده از کلاس‌ها:

```
element.classList.add("active");

element.classList.remove("active");

element.classList.toggle("active");

console.log(element.classList.contains("active"));
```

استفاده از کلاس‌های CSS معمولاً برای مدیریت استایل‌های بزرگ و قابل استفاده مجدد مناسب‌تر است.

## **15. رویدادها و DOM**

DOM امکان واکنش به رویدادهای مختلف را فراهم می‌کند.

برای مثال:

- کلیک روی دکمه
    
- حرکت ماوس
    
- تایپ در ورودی
    
- ارسال فرم
    
- بارگذاری صفحه
    

مثال:

```
<button id="myButton">Click Me</button>

<p id="result"></p>

<script>
const button = document.getElementById("myButton");

button.addEventListener("click", function() {
    document.getElementById("result").textContent =
        "Button Clicked!";
});
</script>
```

در این مثال:

- `addEventListener()` یک شنونده رویداد اضافه می‌کند.
    
- `click` نام رویداد است.
    
- با کلیک کاربر، تابع اجرا می‌شود.
    

استفاده از `addEventListener()` معمولاً نسبت به نوشتن رویدادهایی مانند `onclick` داخل HTML انعطاف‌پذیرتر است.

## **16. مثال جامع DOM**

در مثال زیر یک فهرست ساده ایجاد می‌کنیم که کاربر بتواند آیتم جدید اضافه کند و آیتم‌های موجود را حذف کند.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>DOM Example</title>
</head>
<body>

    <h1>My Shopping List</h1>

    <input type="text" id="itemInput" placeholder="Enter item">

    <button id="addButton">Add Item</button>

    <ul id="shoppingList"></ul>

    <script>
        const input = document.getElementById("itemInput");

        const button = document.getElementById("addButton");

        const list = document.getElementById("shoppingList");

        button.addEventListener("click", function() {
            const value = input.value.trim();

            if (value === "") {
                return;
            }

            const item = document.createElement("li");

            const text = document.createElement("span");

            text.textContent = value;

            const deleteButton = document.createElement("button");

            deleteButton.textContent = "Delete";

            deleteButton.addEventListener("click", function() {
                item.remove();
            });

            item.appendChild(text);

            item.appendChild(deleteButton);

            list.appendChild(item);

            input.value = "";
        });
    </script>

</body>
</html>
```

در این مثال مفاهیم زیر استفاده شده‌اند:

- `getElementById()` برای انتخاب عناصر
    
- `value` برای خواندن مقدار ورودی
    
- `trim()` برای حذف فاصله‌های ابتدا و انتهای متن
    
- `createElement()` برای ایجاد عناصر جدید
    
- `textContent` برای تنظیم متن
    
- `appendChild()` برای اضافه کردن عناصر
    
- `addEventListener()` برای مدیریت کلیک
    
- `remove()` برای حذف عناصر
    

## **17. اشتباهات رایج در کار با DOM**

### **اشتباه 1: استفاده از ID ناموجود**

```
document.getElementById("unknown").textContent = "Hello";
```

اگر عنصر وجود نداشته باشد، `getElementById()` مقدار `null` برمی‌گرداند و دسترسی به `textContent` باعث خطا می‌شود.

روش صحیح:

```
const element = document.getElementById("unknown");

if (element) {
    element.textContent = "Hello";
}
```

### **اشتباه 2: استفاده از appendChild بدون ساخت عنصر**

```
document.body.appendChild("Hello");
```

این دستور نادرست است، زیرا `appendChild()` به یک Node نیاز دارد.

روش صحیح:

```
const text = document.createTextNode("Hello");

document.body.appendChild(text);
```

یا:

```
document.body.append("Hello");
```

### **اشتباه 3: تصور اینکه createElement عنصر را نمایش می‌دهد**

```
const paragraph = document.createElement("p");

paragraph.textContent = "Hello";
```

این کد عنصر را می‌سازد، اما آن را به صفحه اضافه نمی‌کند.

روش صحیح:

```
document.body.appendChild(paragraph);
```

### **اشتباه 4: استفاده ناامن از innerHTML**

```
element.innerHTML = userInput;
```

اگر `userInput` حاوی کد HTML یا JavaScript مخرب باشد، ممکن است خطر امنیتی ایجاد شود.

روش امن‌تر برای متن ساده:

```
element.textContent = userInput;
```

### **اشتباه 5: فراموش کردن اندیس صفر**

```
const items = document.getElementsByTagName("li");

console.log(items[1]);
```

این دستور عنصر دوم را انتخاب می‌کند، نه عنصر اول.

### **اشتباه 6: اجرای JavaScript پیش از ساخته شدن عناصر**

اگر JavaScript پیش از ایجاد عناصر HTML اجرا شود، ممکن است نتواند آن‌ها را پیدا کند.

راه‌حل استفاده از `defer`:

```
<script src="script.js" defer></script>
```

یا استفاده از رویداد `DOMContentLoaded`:

```
document.addEventListener("DOMContentLoaded", function() {
    const element = document.getElementById("demo");

    console.log(element);
});
```

## **18. نکات تکمیلی و حرفه‌ای**

### **18.1. DOM یک API است**

DOM خودش زبان برنامه‌نویسی نیست؛ بلکه یک رابط برنامه‌نویسی است که مرورگر در اختیار JavaScript قرار می‌دهد.

### **18.2. تغییر DOM الزاماً فایل HTML را تغییر نمی‌دهد**

تغییراتی که JavaScript در DOM ایجاد می‌کند معمولاً در حافظه مرورگر اعمال می‌شوند.

با بارگذاری مجدد صفحه، این تغییرات از بین می‌روند؛ مگر اینکه آن‌ها را در جایی مانند سرور یا Web Storage ذخیره کرده باشید.

### **18.3. DOM با BOM متفاوت است**

**DOM (Document Object Model)** برای دسترسی به سند HTML استفاده می‌شود.

**BOM (Browser Object Model)** امکاناتی برای تعامل با محیط مرورگر فراهم می‌کند.

|DOM|BOM|
|---|---|
|مدیریت عناصر صفحه|مدیریت محیط مرورگر|
|`document`|`window`|
|`getElementById()`|`location`|
|`createElement()`|`navigator`|
|`querySelector()`|`history`|

### **18.4. DOM و Virtual DOM**

در برخی کتابخانه‌ها و فریم‌ورک‌ها مانند React از مفهومی به نام **Virtual DOM** استفاده می‌شود.

Virtual DOM یک نمایش سبک از ساختار رابط کاربری در حافظه است که می‌تواند به مقایسه تغییرات و به‌روزرسانی DOM واقعی کمک کند.

این مفهوم با DOM واقعی مرورگر یکسان نیست.

### **18.5. زمان‌بندی اجرای JavaScript**

برای اطمینان از اینکه عناصر HTML هنگام اجرای JavaScript ساخته شده‌اند، می‌توان از `defer` یا `DOMContentLoaded` استفاده کرد.

```
<script src="app.js" defer></script>
```

این روش برای بسیاری از پروژه‌های HTML مناسب است.

## **19. واژه‌نامه تخصصی**

|اصطلاح|معادل و توضیح|
|---|---|
|DOM|مدل شیءگرای سند|
|Document|سند HTML|
|Node|گره|
|Element|عنصر|
|Text Node|گره متنی|
|Attribute|ویژگی|
|DOM Tree|درخت DOM|
|Parent|والد|
|Child|فرزند|
|Sibling|خواهر و برادر|
|Ancestor|جد یا والد بالاتر|
|Descendant|نواده یا عنصر پایین‌تر|
|API|رابط برنامه‌نویسی|
|HTMLCollection|مجموعه زنده‌ای از عناصر HTML|
|NodeList|مجموعه‌ای از گره‌ها|
|Live Collection|مجموعه‌ای که با تغییر DOM به‌روزرسانی می‌شود|
|Static Collection|مجموعه‌ای که پس از ایجاد، خودکار به‌روزرسانی نمی‌شود|
|Parse|تجزیه کد|
|Inspect|بررسی ساختار صفحه|
|Developer Tools|ابزارهای توسعه‌دهنده|
|Virtual DOM|نمایش مجازی DOM|
|Event|رویداد|
|XSS|نوعی آسیب‌پذیری تزریق کد|

## **20. تمرین‌ها**

### **تمرین 1: تغییر متن**

یک پاراگراف با شناسه `message` ایجاد کنید. سپس دکمه‌ای بسازید که با کلیک روی آن متن پاراگراف به `Welcome to DOM` تغییر کند.

**پاسخ:**

```
<p id="message">Hello</p>

<button onclick="changeMessage()">Change</button>

<script>
function changeMessage() {
    document.getElementById("message").textContent =
        "Welcome to DOM";
}
</script>
```

### **تمرین 2: شمارش عناصر**

یک فهرست شامل 4 عنصر `li` ایجاد کنید و تعداد آن‌ها را در صفحه نمایش دهید.

**پاسخ:**

```
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Python</li>
</ul>

<p id="result"></p>

<script>
const items = document.getElementsByTagName("li");

document.getElementById("result").textContent =
    items.length;
</script>
```

### **تمرین 3: تغییر رنگ تمام پاراگراف‌ها**

تمام پاراگراف‌های صفحه را پیدا کنید و رنگ متن آن‌ها را آبی کنید.

**پاسخ:**

```
const paragraphs = document.getElementsByTagName("p");

for (let i = 0; i < paragraphs.length; i++) {
    paragraphs[i].style.color = "blue";
}
```

### **تمرین 4: اضافه کردن عنصر**

با کلیک روی یک دکمه، یک پاراگراف جدید به انتهای `body` اضافه کنید.

**پاسخ:**

```
<button onclick="addParagraph()">Add Paragraph</button>

<script>
function addParagraph() {
    const paragraph = document.createElement("p");

    paragraph.textContent = "New Paragraph";

    document.body.appendChild(paragraph);
}
</script>
```

### **تمرین 5: حذف عنصر**

یک دکمه ایجاد کنید که با کلیک روی آن عنصر دارای شناسه `box` حذف شود.

**پاسخ:**

```
<div id="box">
    This is a box.
</div>

<button onclick="removeBox()">Remove</button>

<script>
function removeBox() {
    const box = document.getElementById("box");

    if (box) {
        box.remove();
    }
}
</script>
```

### **تمرین 6: تشخیص تفاوت مجموعه‌ها**

تفاوت `getElementsByTagName()` و `querySelectorAll()` را با اضافه کردن یک عنصر جدید به DOM بررسی کنید.

**پاسخ:**

```
<ul id="list">
    <li>HTML</li>
    <li>CSS</li>
</ul>

<script>
const liveItems = document.getElementsByTagName("li");

const staticItems = document.querySelectorAll("li");

const newItem = document.createElement("li");

newItem.textContent = "JavaScript";

document.getElementById("list").appendChild(newItem);

console.log(liveItems.length);

console.log(staticItems.length);
</script>
```

خروجی:

```
3
2
```

زیرا `getElementsByTagName()` مجموعه زنده و `querySelectorAll()` مجموعه ایستا برمی‌گرداند.

## **21. Mini Project — مدیریت فهرست کارها (Todo List)**

### **هدف پروژه**

ساخت یک برنامه ساده که کاربر بتواند:

- یک کار جدید اضافه کند.
    
- کارهای موجود را مشاهده کند.
    
- کارها را حذف کند.
    
- کارهای انجام‌شده را علامت‌گذاری کند.
    

### **کد کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Todo List</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 500px;
            margin: 40px auto;
            padding: 20px;
        }

        input {
            padding: 10px;
            width: 65%;
        }

        button {
            padding: 10px;
            cursor: pointer;
        }

        li {
            margin: 10px 0;
        }

        .completed {
            text-decoration: line-through;
            color: gray;
        }

        .delete {
            margin-left: 10px;
        }
    </style>
</head>
<body>

    <h1>Todo List</h1>

    <input type="text" id="taskInput" placeholder="Enter a task">

    <button id="addTask">Add</button>

    <ul id="taskList"></ul>

    <script>
        const input = document.getElementById("taskInput");

        const addButton = document.getElementById("addTask");

        const taskList = document.getElementById("taskList");

        addButton.addEventListener("click", function() {
            const taskText = input.value.trim();

            if (taskText === "") {
                return;
            }

            const item = document.createElement("li");

            const task = document.createElement("span");

            task.textContent = taskText;

            task.addEventListener("click", function() {
                task.classList.toggle("completed");
            });

            const deleteButton = document.createElement("button");

            deleteButton.textContent = "Delete";

            deleteButton.classList.add("delete");

            deleteButton.addEventListener("click", function() {
                item.remove();
            });

            item.appendChild(task);

            item.appendChild(deleteButton);

            taskList.appendChild(item);

            input.value = "";
        });
    </script>

</body>
</html>
```

### **تحلیل پروژه**

|بخش|کاربرد|
|---|---|
|`getElementById()`|انتخاب عناصر اصلی|
|`input.value`|دریافت متن ورودی|
|`trim()`|حذف فاصله‌های اضافی|
|`createElement()`|ساخت عناصر جدید|
|`textContent`|تعیین متن|
|`appendChild()`|اضافه کردن عناصر|
|`addEventListener()`|مدیریت کلیک|
|`classList.toggle()`|تغییر وضعیت انجام کار|
|`remove()`|حذف کار|

### **چالش‌های توسعه پروژه**

- اضافه کردن شمارنده تعداد کارها
    
- جلوگیری از اضافه شدن کار تکراری
    
- امکان ویرایش عنوان کار
    
- ذخیره فهرست با `localStorage`
    
- اضافه کردن فیلتر کارهای انجام‌شده و انجام‌نشده
    

## **22. سؤالات ارزیابی**

**سؤال 1:** DOM مخفف چیست؟

الف) Data Object Model

ب) Document Object Model

ج) Dynamic Object Method

د) Document Online Management

**سؤال 2:** کدام شیء نماینده سند HTML است؟

الف) `window`

ب) `navigator`

ج) `document`

د) `location`

**سؤال 3:** برای انتخاب یک عنصر با شناسه مشخص از کدام متد استفاده می‌شود؟

الف) `getElementById()`

ب) `createElement()`

ج) `appendChild()`

د) `remove()`

**سؤال 4:** خروجی `getElementsByTagName()` چیست؟

الف) یک رشته

ب) یک عدد

ج) یک HTMLCollection

د) یک عنصر منفرد

**سؤال 5:** کدام متد برای ایجاد عنصر جدید استفاده می‌شود؟

الف) `appendChild()`

ب) `createElement()`

ج) `getElementById()`

د) `removeChild()`

**سؤال 6:** برای اضافه کردن یک Node به انتهای فرزندان عنصر والد از کدام متد استفاده می‌شود؟

الف) `appendChild()`

ب) `getAttribute()`

ج) `querySelector()`

د) `removeAttribute()`

**سؤال 7:** کدام ویژگی برای تغییر محتوای متنی عنصر مناسب‌تر است؟

الف) `style`

ب) `textContent`

ج) `classList`

د) `length`

**سؤال 8:** کدام ویژگی امکان تفسیر محتوای HTML را فراهم می‌کند؟

الف) `textContent`

ب) `innerHTML`

ج) `value`

د) `className`

**سؤال 9:** کدام متد برای حذف مستقیم یک عنصر استفاده می‌شود؟

الف) `createElement()`

ب) `appendChild()`

ج) `remove()`

د) `getAttribute()`

**سؤال 10:** تفاوت اصلی `querySelectorAll()` و `getElementsByTagName()` چیست؟

الف) هر دو همیشه یک عنصر برمی‌گردانند.

ب) اولی مجموعه ایستا و دومی مجموعه زنده برمی‌گرداند.

ج) اولی فقط ID را می‌پذیرد.

د) دومی فقط کلاس را می‌پذیرد.

**سؤال 11:** اگر `getElementById()` عنصر موردنظر را پیدا نکند، چه چیزی برمی‌گرداند؟

الف) `false`

ب) `undefined`

ج) `null`

د) `0`

**سؤال 12:** کدام روش برای قرار دادن متن ساده و کنترل‌نشده کاربر امن‌تر است؟

الف) `innerHTML`

ب) `textContent`

ج) `document.write()`

د) `outerHTML`

### **پاسخ سؤالات**

|سؤال|پاسخ|
|---|---|
|1|ب|
|2|ج|
|3|الف|
|4|ج|
|5|ب|
|6|الف|
|7|ب|
|8|ب|
|9|ج|
|10|ب|
|11|ج|
|12|ب|

## **23. جمع‌بندی فصل**

در این فصل با مفهوم DOM و نحوه تعامل JavaScript با ساختار صفحات HTML آشنا شدیم.

مهم‌ترین نکات:

- DOM نمایش ساختاریافته و قابل برنامه‌ریزی سند HTML است.
    
- مرورگر با تجزیه HTML، درخت DOM را ایجاد می‌کند.
    
- هر بخش از DOM یک Node محسوب می‌شود.
    
- عناصر DOM دارای روابط والد، فرزند و خواهر و برادر هستند.
    
- `document.getElementById()` برای پیدا کردن عنصر بر اساس شناسه استفاده می‌شود.
    
- `getElementsByTagName()` عناصر دارای تگ مشخص را انتخاب می‌کند.
    
- `createElement()` عنصر جدید ایجاد می‌کند.
    
- `appendChild()` عنصر جدید را به والد اضافه می‌کند.
    
- `textContent` برای خواندن و تغییر متن مناسب است.
    
- `innerHTML` امکان خواندن و تغییر HTML داخلی را فراهم می‌کند.
    
- `remove()` و `removeChild()` برای حذف عناصر استفاده می‌شوند.
    
- تغییر DOM لزوماً کد HTML اولیه را تغییر نمی‌دهد.
    
- `getElementsByTagName()` مجموعه زنده و `querySelectorAll()` مجموعه ایستا برمی‌گرداند.
    

**مهم‌ترین زنجیره عملیاتی DOM:**

```
// 1. Find an element
const parent = document.getElementById("container");

// 2. Create a new element
const child = document.createElement("p");

// 3. Set its content
child.textContent = "Hello World";

// 4. Add it to the DOM
parent.appendChild(child);

// 5. Change its style
child.style.color = "blue";

// 6. Remove it
child.remove();
```

---