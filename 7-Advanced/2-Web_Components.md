# **فصل 2: HTML Web Components — ساخت کامپوننت‌های قابل استفاده مجدد**

## **1. مقدمه**

در توسعه وب، معمولاً بخش‌هایی از رابط کاربری بارها در صفحات مختلف تکرار می‌شوند؛ برای مثال:

- کارت محصول (Product Card)
    
- نوار منو (Navigation Bar)
    
- بخش اطلاعات کاربر (User Profile)
    
- دکمه‌های اختصاصی
    
- پنل‌های اطلاع‌رسانی
    
- فرم‌های ورود و ثبت‌نام
    

اگر برای هرکدام از این بخش‌ها کد HTML، CSS و JavaScript را بارها بنویسیم، مدیریت و نگهداری پروژه دشوار می‌شود.

**Web Components** مجموعه‌ای از فناوری‌های استاندارد وب است که امکان ساخت عناصر HTML اختصاصی، مستقل و قابل استفاده مجدد را فراهم می‌کند.

با استفاده از Web Components می‌توان یک کامپوننت را یک بار طراحی کرد و در قسمت‌های مختلف سایت به کار برد.

Web Components از 3 فناوری اصلی تشکیل شده است:

1. HTML Templates
    
2. Custom Elements
    
3. Shadow DOM
    

## **2. HTML Templates چیست؟**

عنصر `<template>` یک محفظه برای نگهداری محتوای HTML است که هنگام بارگذاری صفحه نمایش داده نمی‌شود.

محتوای داخل این عنصر در ابتدا غیرفعال و پنهان است و می‌توان بعداً با JavaScript از آن کپی گرفت و در صفحه قرار داد.

### **2.1. Syntax**

```
<template id="myTemplate">
    <!-- HTML Content -->
</template>
```

ویژگی‌های مهم:

- محتوای داخل `<template>` هنگام بارگذاری صفحه مستقیماً نمایش داده نمی‌شود.
    
- عناصر داخل آن به‌صورت معمول در DOM اصلی صفحه قرار نمی‌گیرند.
    
- می‌توان محتوای آن را با JavaScript تکثیر کرد.
    
- یک Template می‌تواند بارها استفاده شود.
    
- محتوای Template می‌تواند شامل HTML، CSS و عناصر مختلف باشد.
    

### **2.2. مثال ساده**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Template</title>
</head>
<body>

    <template id="myTemplate">
        <p>Hello World!</p>
    </template>

    <script>
        const template = document.getElementById("myTemplate");

        const copy = template.content.cloneNode(true);

        document.body.appendChild(copy);
    </script>

</body>
</html>
```

در این مثال:

1. یک Template با شناسه `myTemplate` ایجاد شده است.
    
2. با `getElementById()` به آن دسترسی پیدا می‌کنیم.
    
3. ویژگی `content` محتوای داخلی Template را برمی‌گرداند.
    
4. با `cloneNode(true)` یک کپی از محتوا ایجاد می‌کنیم.
    
5. با `appendChild()` کپی را به صفحه اضافه می‌کنیم.
    

### **2.3. ویژگی content**

ویژگی `content` محتوای داخلی یک عنصر `<template>` را به‌صورت یک `DocumentFragment` برمی‌گرداند.

```
const template = document.getElementById("myTemplate");

console.log(template.content);
```

**DocumentFragment** یک ساختار سبک برای نگهداری مجموعه‌ای از Nodeها است که می‌توان آن را به DOM اضافه کرد.

### **2.4. متد cloneNode()**

متد `cloneNode()` برای کپی کردن یک Node استفاده می‌شود.

Syntax:

```
node.cloneNode(deep);
```

پارامتر `deep` مشخص می‌کند که فرزندان Node نیز کپی شوند یا خیر.

|مقدار|عملکرد|
|---|---|
|`true`|کپی کردن Node و تمام فرزندان آن|
|`false`|کپی کردن فقط خود Node|

مثال:

```
<div id="original">
    <p>Hello</p>
    <strong>Welcome</strong>
</div>

<script>
const original = document.getElementById("original");

const shallowCopy = original.cloneNode(false);

const deepCopy = original.cloneNode(true);

console.log(shallowCopy.children.length);

console.log(deepCopy.children.length);
</script>
```

خروجی:

```
0
2
```

زیرا در کپی سطحی، فرزندان عنصر کپی نمی‌شوند؛ اما در کپی عمیق، تمام فرزندان نیز کپی می‌شوند.

**نکته:** `cloneNode()` رویدادهایی را که با `addEventListener()` به عنصر متصل شده‌اند، کپی نمی‌کند. همچنین هنگام کپی عناصر دارای `id` باید مراقب تکراری شدن شناسه‌ها باشید.

## **3. استفاده مجدد از HTML Template**

یکی از مهم‌ترین کاربردهای Template، ساخت بخش‌هایی از صفحه است که باید چندین بار تکرار شوند.

برای مثال، فرض کنید یک فروشگاه اینترنتی داریم و باید چندین محصول را نمایش دهیم.

به‌جای نوشتن HTML هر محصول به‌صورت جداگانه، یک Template ایجاد می‌کنیم.

### **3.1. مثال افزودن محصولات**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Product Template</title>
</head>
<body>

    <h1>Products</h1>

    <div id="products"></div>

    <template id="productTemplate">
        <div class="product">
            <h2>Product Name</h2>
            <p>Product Description</p>
        </div>
    </template>

    <button id="addProduct">Add Product</button>

    <script>
        const template = document.getElementById("productTemplate");

        const container = document.getElementById("products");

        document.getElementById("addProduct").addEventListener("click", function() {
            const copy = template.content.cloneNode(true);

            container.appendChild(copy);
        });
    </script>

</body>
</html>
```

با هر بار کلیک روی دکمه، یک کپی از ساختار محصول به صفحه اضافه می‌شود.

### **3.2. قرار دادن اطلاعات پویا در Template**

می‌توان پس از کپی کردن Template، محتوای آن را با داده‌های مختلف تغییر داد.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Dynamic Template</title>
</head>
<body>

    <div id="products"></div>

    <template id="productTemplate">
        <div class="product">
            <h2 class="name"></h2>
            <p class="price"></p>
        </div>
    </template>

    <script>
        const products = [
            { name: "Laptop", price: "$900" },
            { name: "Phone", price: "$500" },
            { name: "Tablet", price: "$300" }
        ];

        const template = document.getElementById("productTemplate");

        const container = document.getElementById("products");

        products.forEach(function(product) {
            const copy = template.content.cloneNode(true);

            copy.querySelector(".name").textContent = product.name;

            copy.querySelector(".price").textContent = product.price;

            container.appendChild(copy);
        });
    </script>

</body>
</html>
```

در این مثال:

- اطلاعات محصولات در یک آرایه ذخیره شده‌اند.
    
- با `forEach()` روی محصولات حرکت می‌کنیم.
    
- برای هر محصول یک کپی از Template می‌سازیم.
    
- اطلاعات هر محصول را در عناصر مربوطه قرار می‌دهیم.
    
- در نهایت کپی را به صفحه اضافه می‌کنیم.
    

**نکته امنیتی:** برای قرار دادن اطلاعات متنی، از `textContent` استفاده کنید تا داده‌ها به‌عنوان HTML اجرا یا تفسیر نشوند.

## **4. Custom Elements چیست؟**

**Custom Elements** یا عناصر سفارشی، قابلیتی از Web Components است که به توسعه‌دهنده اجازه می‌دهد تگ‌های HTML اختصاصی خود را ایجاد کند.

برای مثال، می‌توانیم تگ‌هایی مانند موارد زیر بسازیم:

```
<hello-box></hello-box>

<user-card></user-card>

<product-item></product-item>

<my-navigation></my-navigation>
```

این عناصر به‌صورت پیش‌فرض رفتار خاصی ندارند؛ اما می‌توان با JavaScript برای آن‌ها ساختار، ظاهر و عملکرد تعریف کرد.

### **4.1. قوانین نام‌گذاری Custom Elements**

نام یک Custom Element باید قوانین مشخصی را رعایت کند.

مهم‌ترین قوانین:

- نام باید شامل حداقل یک خط تیره `-` باشد.
    
- نام باید با یک حرف کوچک انگلیسی شروع شود.
    
- نام باید به‌صورت حروف کوچک نوشته شود.
    
- نباید با نام عناصر استاندارد HTML تداخل داشته باشد.
    

نام‌های معتبر:

```
<hello-box></hello-box>

<user-card></user-card>

<product-item></product-item>

<my-component></my-component>
```

نام‌های نامعتبر:

```
<hellobox></hellobox>

<UserCard></UserCard>

<123-box></123-box>
```

وجود خط تیره باعث می‌شود نام عناصر سفارشی از نام بسیاری از تگ‌های استاندارد HTML متمایز باشد.

### **4.2. ساخت اولین Custom Element**

برای ایجاد یک عنصر سفارشی، ابتدا باید یک کلاس JavaScript بسازیم که از `HTMLElement` ارث‌بری کند.

سپس آن را با `customElements.define()` ثبت کنیم.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Custom Element</title>
</head>
<body>

    <hello-box></hello-box>

    <script>
        class HelloBox extends HTMLElement {

            connectedCallback() {
                this.textContent = "Hello World!";
            }

        }

        customElements.define("hello-box", HelloBox);
    </script>

</body>
</html>
```

نتیجه نمایش متن زیر است:

```
Hello World!
```

### **4.3. بررسی کد**

```
class HelloBox extends HTMLElement {

    connectedCallback() {
        this.textContent = "Hello World!";
    }

}

customElements.define("hello-box", HelloBox);
```

توضیح بخش‌های مختلف:

|بخش|کاربرد|
|---|---|
|`class HelloBox`|تعریف کلاس عنصر سفارشی|
|`extends HTMLElement`|ارث‌بری از عنصر پایه HTML|
|`connectedCallback()`|اجرا هنگام اتصال عنصر به DOM|
|`this`|اشاره به نمونه فعلی عنصر|
|`customElements.define()`|ثبت عنصر سفارشی در مرورگر|

**نکته:** نامی که در `customElements.define()` ثبت می‌شود باید دقیقاً با نام تگ استفاده‌شده در HTML مطابقت داشته باشد.

## **5. Lifecycle Callbacks در Custom Elements**

عناصر سفارشی دارای چرخه حیات (Lifecycle) هستند.

چرخه حیات مشخص می‌کند که هنگام اضافه شدن، حذف شدن یا تغییر ویژگی‌های عنصر چه اتفاقی بیفتد.

چهار Callback مهم عبارت‌اند از:

1. `connectedCallback()`
    
2. `disconnectedCallback()`
    
3. `adoptedCallback()`
    
4. `attributeChangedCallback()`
    

### **5.1. connectedCallback()**

هنگامی اجرا می‌شود که عنصر سفارشی به DOM متصل شود.

مثال:

```
class MyElement extends HTMLElement {

    connectedCallback() {
        console.log("Element connected!");
    }

}

customElements.define("my-element", MyElement);
```

هر زمان عنصر به DOM اضافه شود، این Callback اجرا می‌شود.

### **5.2. disconnectedCallback()**

هنگامی اجرا می‌شود که عنصر از DOM جدا شود.

```
class MyElement extends HTMLElement {

    disconnectedCallback() {
        console.log("Element removed!");
    }

}

customElements.define("my-element", MyElement);
```

کاربردهای متداول:

- پاک‌سازی Event Listenerها
    
- متوقف کردن Timerها
    
- قطع ارتباط‌های غیرضروری
    
- آزادسازی منابع
    

### **5.3. adoptedCallback()**

هنگامی اجرا می‌شود که عنصر به یک Document دیگر منتقل شود.

```
class MyElement extends HTMLElement {

    adoptedCallback() {
        console.log("Element adopted into another document!");
    }

}

customElements.define("my-element", MyElement);
```

این Callback در برنامه‌های معمولی کمتر استفاده می‌شود.

### **5.4. attributeChangedCallback()**

هنگامی اجرا می‌شود که یکی از ویژگی‌های تحت نظارت عنصر تغییر کند.

برای استفاده از این Callback باید ویژگی‌های موردنظر را در `observedAttributes` معرفی کنیم.

مثال:

```
<user-card name="Ali"></user-card>

<script>
class UserCard extends HTMLElement {

    static get observedAttributes() {
        return ["name"];
    }

    attributeChangedCallback(name, oldValue, newValue) {
        console.log(name);
        console.log(oldValue);
        console.log(newValue);
    }

}

customElements.define("user-card", UserCard);
</script>
```

در این مثال:

- `observedAttributes` ویژگی‌هایی را معرفی می‌کند که باید بررسی شوند.
    
- `attributeChangedCallback()` هنگام تغییر آن ویژگی‌ها اجرا می‌شود.
    
- `name` نام ویژگی تغییرکرده است.
    
- `oldValue` مقدار قبلی است.
    
- `newValue` مقدار جدید است.
    

### **5.5. مثال کامل Lifecycle**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Lifecycle</title>
</head>
<body>

    <user-card name="Ali"></user-card>

    <button id="changeName">Change Name</button>

    <script>
        class UserCard extends HTMLElement {

            static get observedAttributes() {
                return ["name"];
            }

            connectedCallback() {
                console.log("Connected");
                this.render();
            }

            disconnectedCallback() {
                console.log("Disconnected");
            }

            attributeChangedCallback(name, oldValue, newValue) {
                console.log("Attribute changed:", oldValue, newValue);
                this.render();
            }

            render() {
                const name = this.getAttribute("name");

                this.textContent = "Hello, " + name;
            }

        }

        customElements.define("user-card", UserCard);

        document.getElementById("changeName").addEventListener("click", function() {
            document.querySelector("user-card").setAttribute("name", "Sara");
        });
    </script>

</body>
</html>
```

با کلیک روی دکمه، مقدار ویژگی `name` تغییر می‌کند و محتوای عنصر نیز به‌روزرسانی می‌شود.

**نکته حرفه‌ای:** `attributeChangedCallback()` می‌تواند هنگام ثبت و ارتقای عنصر نیز برای ویژگی‌های نظارت‌شده‌ای که از قبل وجود داشته‌اند فراخوانی شود؛ بنابراین نباید آن را فقط مختص تغییرات بعدی کاربر در نظر گرفت.

## **6. دریافت Attributes در Custom Elements**

عناصر سفارشی می‌توانند مانند عناصر استاندارد HTML دارای ویژگی باشند.

مثال:

```
<hello-box name="Maria"></hello-box>

<hello-box name="Ali"></hello-box>
```

در JavaScript می‌توان با `getAttribute()` مقدار ویژگی‌ها را دریافت کرد.

```
class HelloBox extends HTMLElement {

    connectedCallback() {
        const name = this.getAttribute("name");

        this.textContent = "Hello, " + name + "!";
    }

}

customElements.define("hello-box", HelloBox);
```

خروجی:

```
Hello, Maria!

Hello, Ali!
```

### **6.1. استفاده از چند Attribute**

```
<product-item
    name="Laptop"
    price="900"
    category="Electronics">
</product-item>

<script>
class ProductItem extends HTMLElement {

    connectedCallback() {
        const name = this.getAttribute("name");

        const price = this.getAttribute("price");

        const category = this.getAttribute("category");

        this.innerHTML = `
            <h2>${name}</h2>
            <p>Price: ${price}</p>
            <p>Category: ${category}</p>
        `;
    }

}

customElements.define("product-item", ProductItem);
</script>
```

در این مثال اطلاعات محصول از طریق Attributeها به کامپوننت منتقل می‌شوند.

**نکته امنیتی:** در این مثال مقادیر Attribute مستقیماً وارد `innerHTML` شده‌اند. برای داده‌های کنترل‌نشده بهتر است از `textContent` و ایجاد عناصر DOM استفاده کنید.

## **7. استفاده از Shadow DOM**

**Shadow DOM** یکی دیگر از فناوری‌های اصلی Web Components است.

به‌صورت عادی، CSS صفحه می‌تواند روی عناصر مختلف آن تأثیر بگذارد.

برای مثال:

```
<style>
p {
    color: red;
}
</style>

<p>Paragraph One</p>

<p>Paragraph Two</p>
```

در این مثال، هر دو پاراگراف قرمز می‌شوند.

اما گاهی می‌خواهیم یک کامپوننت داشته باشیم که ساختار و استایل داخلی آن از CSS بیرونی صفحه مستقل باشد.

برای این کار از Shadow DOM استفاده می‌کنیم.

Shadow DOM یک درخت DOM جداگانه ایجاد می‌کند که به یک عنصر میزبان (Host Element) متصل است.

### **7.1. ویژگی‌های Shadow DOM**

- ساختار داخلی کامپوننت را از DOM معمولی جدا می‌کند.
    
- استایل‌های داخلی را تا حد زیادی از استایل‌های بیرونی مستقل می‌کند.
    
- از تداخل ناخواسته CSS جلوگیری می‌کند.
    
- برای ساخت کامپوننت‌های مستقل و قابل استفاده مجدد مناسب است.
    

### **7.2. ایجاد Shadow DOM با attachShadow()**

متد `attachShadow()` برای ایجاد یک Shadow Root استفاده می‌شود.

Syntax:

```
element.attachShadow({
    mode: "open"
});
```

این متد دو حالت اصلی دارد:

|Mode|توضیح|
|---|---|
|`open`|Shadow Root از طریق ویژگی `shadowRoot` قابل دسترسی است|
|`closed`|دسترسی مستقیم از طریق `shadowRoot` امکان‌پذیر نیست|

### **7.3. مثال ساده Shadow DOM**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Shadow DOM</title>

    <style>
        p {
            color: black;
        }
    </style>
</head>
<body>

    <p>This paragraph is outside Shadow DOM.</p>

    <red-box></red-box>

    <script>
        class RedBox extends HTMLElement {

            connectedCallback() {
                const shadow = this.attachShadow({
                    mode: "open"
                });

                shadow.innerHTML = `
                    <style>
                        p {
                            color: red;
                        }
                    </style>

                    <p>This paragraph is inside Shadow DOM.</p>
                `;
            }

        }

        customElements.define("red-box", RedBox);
    </script>

</body>
</html>
```

نتیجه:

- پاراگراف خارج از Shadow DOM مشکی باقی می‌ماند.
    
- پاراگراف داخل Shadow DOM قرمز می‌شود.
    

زیرا استایل داخلی Shadow DOM به‌صورت معمول روی عناصر خارج از آن اعمال نمی‌شود.

### **7.4. Host Element چیست؟**

عنصری که Shadow Root به آن متصل می‌شود، **Shadow Host** نام دارد.

در مثال زیر:

```
<red-box></red-box>
```

عنصر `red-box` همان Shadow Host است.

### **7.5. Shadow Root چیست؟**

Shadow Root ریشه درخت DOM داخلی کامپوننت است.

```
const shadow = this.attachShadow({
    mode: "open"
});
```

مقدار بازگشتی این دستور یک `ShadowRoot` است.

می‌توان با استفاده از آن محتوای داخلی را مدیریت کرد:

```
shadow.innerHTML = `
    <p>Shadow Content</p>
`;
```

### **7.6. دسترسی به Shadow DOM**

در حالت `open`:

```
const element = document.querySelector("red-box");

console.log(element.shadowRoot);
```

در حالت `closed`:

```
const shadow = element.attachShadow({
    mode: "closed"
});

console.log(element.shadowRoot);
```

خروجی:

```
null
```

**نکته امنیتی:** حالت `closed` یک مرز دسترسی در API معمول مرورگر ایجاد می‌کند، اما یک مرز امنیتی واقعی برای محافظت از داده‌های حساس نیست.

## **8. تفاوت Light DOM و Shadow DOM**

**Light DOM** به ساختار معمولی DOM گفته می‌شود که مستقیماً در سند HTML قرار دارد.

**Shadow DOM** ساختار داخلی مستقلی است که به یک Shadow Host متصل می‌شود.

|ویژگی|Light DOM|Shadow DOM|
|---|---|---|
|محل قرارگیری|DOM اصلی|درخت داخلی کامپوننت|
|CSS بیرونی|به‌طور معمول قابل اعمال است|محدود و مستقل‌تر|
|دسترسی با document.querySelector|بله|به‌طور مستقیم خیر|
|استفاده|محتوای معمول صفحه|پیاده‌سازی داخلی کامپوننت|
|اتصال به Host|ندارد|دارد|

مثال:

```
<my-component>
    <p>This is Light DOM.</p>
</my-component>
```

اگر این عنصر دارای Shadow DOM باشد، پاراگراف داخلی که از طریق `attachShadow()` ساخته شده است، در Shadow Tree قرار می‌گیرد؛ اما پاراگراف نوشته‌شده بین تگ‌های `my-component` بخشی از Light DOM است.

## **9. Slot در Web Components**

یکی از قابلیت‌های مهم Shadow DOM، استفاده از `<slot>` است.

Slot به توسعه‌دهنده اجازه می‌دهد محتوایی را که کاربر داخل تگ کامپوننت قرار داده است، در محل مشخصی از Shadow DOM نمایش دهد.

مثال:

```
<user-card>
    <h2>Ali</h2>
    <p>Web Developer</p>
</user-card>
```

کد JavaScript:

```
class UserCard extends HTMLElement {

    constructor() {
        super();

        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <style>
                .card {
                    border: 1px solid gray;
                    padding: 15px;
                    border-radius: 8px;
                }
            </style>

            <div class="card">
                <slot></slot>
            </div>
        `;
    }

}

customElements.define("user-card", UserCard);
```

در این مثال:

- کاربر محتوای دلخواه را داخل `user-card` قرار می‌دهد.
    
- Shadow DOM یک محفظه برای نمایش آن محتوا ایجاد می‌کند.
    
- عنصر `<slot>` محل نمایش محتوای Light DOM را مشخص می‌کند.
    

### **9.1. Named Slot**

می‌توان چند Slot با نام‌های متفاوت تعریف کرد.

HTML:

```
<user-card>
    <h2 slot="title">Ali</h2>

    <p slot="description">Frontend Developer</p>
</user-card>
```

JavaScript:

```
class UserCard extends HTMLElement {

    constructor() {
        super();

        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <div class="card">
                <header>
                    <slot name="title"></slot>
                </header>

                <section>
                    <slot name="description"></slot>
                </section>
            </div>
        `;
    }

}

customElements.define("user-card", UserCard);
```

در این مثال:

- محتوای دارای `slot="title"` در Slot عنوان قرار می‌گیرد.
    
- محتوای دارای `slot="description"` در Slot توضیحات قرار می‌گیرد.
    

**نکته:** نام Slot باید با مقدار ویژگی `slot` در عنصر Light DOM مطابقت داشته باشد.

## **10. تفاوت سه فناوری اصلی Web Components**

|فناوری|وظیفه اصلی|
|---|---|
|HTML Templates|نگهداری ساختار HTML قابل استفاده مجدد|
|Custom Elements|تعریف تگ‌های اختصاصی|
|Shadow DOM|ایجاد ساختار داخلی و محدوده استایل مستقل|

این فناوری‌ها می‌توانند در کنار یکدیگر استفاده شوند.

برای مثال:

- Template ساختار اولیه کامپوننت را نگهداری می‌کند.
    
- Custom Element رفتار کامپوننت را تعریف می‌کند.
    
- Shadow DOM ساختار داخلی و استایل آن را جدا می‌کند.
    

## **11. مثال جامع: ساخت کامپوننت Product Card**

در این پروژه یک کامپوننت اختصاصی به نام `product-card` ایجاد می‌کنیم.

ویژگی‌های پروژه:

- دریافت نام محصول
    
- دریافت قیمت محصول
    
- دریافت توضیحات
    
- نمایش محتوای اختصاصی
    
- استفاده از Shadow DOM
    
- استفاده از HTML Template
    

### **کد کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Product Components</title>
</head>
<body>

    <h1>Our Products</h1>

    <product-card
        name="Laptop"
        price="$900"
        description="Powerful laptop for developers">
    </product-card>

    <product-card
        name="Smartphone"
        price="$500"
        description="Modern smartphone">
    </product-card>

    <template id="productTemplate">

        <style>
            .card {
                border: 1px solid #ccc;
                border-radius: 10px;
                padding: 15px;
                margin: 15px 0;
                max-width: 300px;
                font-family: Arial, sans-serif;
            }

            h2 {
                color: darkblue;
            }

            .price {
                color: green;
                font-weight: bold;
            }
        </style>

        <div class="card">
            <h2 class="name"></h2>

            <p class="description"></p>

            <p class="price"></p>

            <button class="buyButton">Buy Now</button>
        </div>

    </template>

    <script>
        class ProductCard extends HTMLElement {

            constructor() {
                super();

                const shadow = this.attachShadow({
                    mode: "open"
                });

                const template = document.getElementById("productTemplate");

                const copy = template.content.cloneNode(true);

                shadow.appendChild(copy);
            }

            connectedCallback() {
                const name = this.getAttribute("name");

                const price = this.getAttribute("price");

                const description = this.getAttribute("description");

                this.shadowRoot.querySelector(".name").textContent = name;

                this.shadowRoot.querySelector(".price").textContent = price;

                this.shadowRoot.querySelector(".description").textContent = description;

                this.shadowRoot.querySelector(".buyButton").addEventListener("click", () => {
                    alert("You selected: " + name);
                });
            }

        }

        customElements.define("product-card", ProductCard);
    </script>

</body>
</html>
```

### **تحلیل پروژه**

|بخش|کاربرد|
|---|---|
|`product-card`|عنصر سفارشی|
|`class ProductCard`|کلاس کامپوننت|
|`extends HTMLElement`|ارث‌بری از عنصر پایه|
|`constructor()`|آماده‌سازی ساختار داخلی|
|`attachShadow()`|ایجاد Shadow DOM|
|`template.content`|دسترسی به محتوای Template|
|`cloneNode(true)`|کپی ساختار Template|
|`shadow.appendChild()`|اضافه کردن محتوا به Shadow DOM|
|`connectedCallback()`|مقداردهی اطلاعات هنگام اتصال|
|`getAttribute()`|دریافت ویژگی‌ها|
|`shadowRoot.querySelector()`|انتخاب عناصر داخلی|
|`customElements.define()`|ثبت کامپوننت|

این پروژه نشان می‌دهد چگونه سه فناوری اصلی Web Components با یکدیگر ترکیب می‌شوند.

## **12. نکات تکمیلی و حرفه‌ای**

### **12.1. تفاوت Template و Custom Element**

این دو مفهوم وظایف متفاوتی دارند.

|HTML Template|Custom Element|
|---|---|
|ساختار HTML را نگهداری می‌کند|رفتار یک عنصر اختصاصی را تعریف می‌کند|
|به‌تنهایی نمایش داده نمی‌شود|پس از ثبت می‌تواند در HTML استفاده شود|
|با JavaScript تکثیر می‌شود|با `customElements.define()` ثبت می‌شود|
|رفتار اختصاصی ندارد|می‌تواند دارای رفتار و Lifecycle باشد|

### **12.2. تفاوت constructor و connectedCallback**

در Custom Elements، دو بخش مهم وجود دارند:

**constructor()**

برای مقداردهی اولیه و آماده‌سازی وضعیت کامپوننت استفاده می‌شود.

```
class MyElement extends HTMLElement {

    constructor() {
        super();

        console.log("Component created");
    }

}
```

**connectedCallback()**

هنگامی اجرا می‌شود که عنصر به DOM متصل شود.

```
class MyElement extends HTMLElement {

    connectedCallback() {
        console.log("Component added to DOM");
    }

}
```

به‌طور معمول:

- در `constructor()` ساختار داخلی و Shadow DOM آماده می‌شود.
    
- در `connectedCallback()` عملیات وابسته به اتصال عنصر و تعامل با صفحه انجام می‌شود.
    

### **12.3. جلوگیری از تعریف تکراری Custom Element**

هر نام Custom Element فقط یک بار در یک CustomElementRegistry قابل ثبت است.

اگر بخواهیم از خطای تعریف تکراری جلوگیری کنیم، می‌توانیم ابتدا بررسی کنیم که عنصر ثبت شده است یا خیر.

```
if (!customElements.get("my-element")) {
    customElements.define("my-element", MyElement);
}
```

### **12.4. انتظار برای تعریف Custom Element**

متد `customElements.whenDefined()` یک Promise برمی‌گرداند که پس از ثبت عنصر موردنظر تکمیل می‌شود.

```
customElements.whenDefined("my-element").then(() => {
    console.log("Custom element is ready!");
});
```

این روش زمانی مفید است که بخواهیم مطمئن شویم یک کامپوننت ثبت شده و آماده استفاده است.

### **12.5. دریافت تغییرات ویژگی‌ها با observedAttributes**

برای نظارت بر ویژگی‌های HTML باید آن‌ها را در `observedAttributes` مشخص کنیم.

```
static get observedAttributes() {
    return ["name", "price"];
}
```

در این حالت تغییر ویژگی‌های `name` و `price` باعث اجرای `attributeChangedCallback()` می‌شود.

### **12.6. تفاوت Custom Elements و عناصر استاندارد HTML**

عناصر استاندارد HTML مانند موارد زیر توسط مرورگر تعریف شده‌اند:

```
<div></div>

<button></button>

<input>
```

اما عناصر سفارشی توسط توسعه‌دهنده ساخته و ثبت می‌شوند:

```
<my-button></my-button>

<user-profile></user-profile>

<product-card></product-card>
```

## **13. اشتباهات رایج**

### **اشتباه 1: استفاده از نام نامعتبر**

```
customElements.define("mycomponent", MyComponent);
```

نام فاقد خط تیره است.

روش صحیح:

```
customElements.define("my-component", MyComponent);
```

### **اشتباه 2: فراموش کردن extends HTMLElement**

```
class MyElement {
    connectedCallback() {
        this.textContent = "Hello";
    }
}
```

این کلاس یک Custom Element معتبر نیست.

روش صحیح:

```
class MyElement extends HTMLElement {
    connectedCallback() {
        this.textContent = "Hello";
    }
}
```

### **اشتباه 3: فراموش کردن super() در constructor**

```
class MyElement extends HTMLElement {
    constructor() {
        this.textContent = "Hello";
    }
}
```

در Constructor کلاس فرزند، باید پیش از استفاده از `this`، سازنده کلاس والد اجرا شود.

روش صحیح:

```
class MyElement extends HTMLElement {
    constructor() {
        super();

        this.textContent = "Hello";
    }
}
```

### **اشتباه 4: استفاده از Custom Element بدون ثبت آن**

```
<my-element></my-element>
```

اگر عنصر ثبت نشده باشد، رفتار اختصاصی آن اجرا نمی‌شود.

روش صحیح:

```
customElements.define("my-element", MyElement);
```

### **اشتباه 5: فراموش کردن cloneNode()**

```
const template = document.getElementById("myTemplate");

document.body.appendChild(template.content);
```

با اضافه کردن مستقیم محتوای Template، محتوای اصلی آن منتقل می‌شود و دیگر مانند قبل برای استفاده مجدد در دسترس نخواهد بود.

روش مناسب برای استفاده مجدد:

```
const copy = template.content.cloneNode(true);

document.body.appendChild(copy);
```

### **اشتباه 6: تصور اینکه CSS بیرونی همیشه روی Shadow DOM تأثیر دارد**

```
p {
    color: red;
}
```

این قانون CSS به‌صورت معمول روی پاراگراف‌های داخلی Shadow DOM اعمال نمی‌شود.

برای استایل دادن به آن‌ها باید CSS را در محدوده Shadow DOM تعریف کنید یا از روش‌های ارتباطی مناسب مانند CSS Custom Properties استفاده کنید.

### **اشتباه 7: تعریف چندباره یک Custom Element**

```
customElements.define("my-element", MyElement);

customElements.define("my-element", MyElement);
```

این کار باعث خطا می‌شود.

روش صحیح:

```
if (!customElements.get("my-element")) {
    customElements.define("my-element", MyElement);
}
```

## **14. واژه‌نامه تخصصی**

|اصطلاح|معادل و توضیح|
|---|---|
|Web Components|فناوری ساخت کامپوننت‌های وب|
|HTML Template|قالب HTML|
|Custom Element|عنصر سفارشی|
|Shadow DOM|درخت DOM سایه|
|Shadow Root|ریشه DOM سایه|
|Shadow Host|عنصر میزبان Shadow DOM|
|Light DOM|ساختار DOM معمولی|
|Lifecycle|چرخه حیات|
|Callback|تابع فراخوانی‌شونده|
|HTMLElement|کلاس پایه عناصر HTML|
|customElements|رجیستری عناصر سفارشی|
|define()|ثبت عنصر سفارشی|
|connectedCallback()|Callback اتصال به DOM|
|disconnectedCallback()|Callback جداسازی از DOM|
|adoptedCallback()|Callback انتقال به Document دیگر|
|attributeChangedCallback()|Callback تغییر ویژگی|
|observedAttributes|ویژگی‌های تحت نظارت|
|DocumentFragment|قطعه‌ای از ساختار DOM|
|cloneNode()|کپی کردن Node|
|Slot|محل قرارگیری محتوای Light DOM|
|Named Slot|Slot دارای نام مشخص|
|Encapsulation|محصورسازی و جداسازی ساختار|
|Component|کامپوننت یا بخش مستقل رابط کاربری|

## **15. تمرین‌ها**

### **تمرین 1: ساخت Template**

یک Template ایجاد کنید که شامل یک عنوان و یک پاراگراف باشد. سپس با JavaScript آن را به صفحه اضافه کنید.

**پاسخ:**

```
<template id="myTemplate">
    <h2>Welcome</h2>
    <p>This is a template.</p>
</template>

<script>
const template = document.getElementById("myTemplate");

const copy = template.content.cloneNode(true);

document.body.appendChild(copy);
</script>
```

### **تمرین 2: ساخت Custom Element**

یک عنصر سفارشی با نام `hello-message` ایجاد کنید که متن `Hello from Custom Element` را نمایش دهد.

**پاسخ:**

```
<hello-message></hello-message>

<script>
class HelloMessage extends HTMLElement {

    connectedCallback() {
        this.textContent = "Hello from Custom Element";
    }

}

customElements.define("hello-message", HelloMessage);
</script>
```

### **تمرین 3: دریافت Attribute**

یک عنصر `user-info` بسازید که نام کاربر را از ویژگی `name` دریافت کند و نمایش دهد.

**پاسخ:**

```
<user-info name="Ali"></user-info>

<script>
class UserInfo extends HTMLElement {

    connectedCallback() {
        const name = this.getAttribute("name");

        this.textContent = "User: " + name;
    }

}

customElements.define("user-info", UserInfo);
</script>
```

### **تمرین 4: استفاده از Shadow DOM**

یک عنصر `blue-box` بسازید که در Shadow DOM خود یک پاراگراف آبی نمایش دهد.

**پاسخ:**

```
<blue-box></blue-box>

<script>
class BlueBox extends HTMLElement {

    connectedCallback() {
        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <style>
                p {
                    color: blue;
                }
            </style>

            <p>Blue Text</p>
        `;
    }

}

customElements.define("blue-box", BlueBox);
</script>
```

### **تمرین 5: نظارت بر تغییر Attribute**

عنصری با نام `status-box` ایجاد کنید که ویژگی `status` را زیر نظر بگیرد و هنگام تغییر آن، مقدار جدید را در Console نمایش دهد.

**پاسخ:**

```
<status-box status="active"></status-box>

<script>
class StatusBox extends HTMLElement {

    static get observedAttributes() {
        return ["status"];
    }

    attributeChangedCallback(name, oldValue, newValue) {
        console.log("Status changed:", newValue);
    }

}

customElements.define("status-box", StatusBox);

document.querySelector("status-box").setAttribute("status", "inactive");
</script>
```

### **تمرین 6: استفاده از Slot**

یک Custom Element با نام `profile-card` بسازید که محتوای عنوان و توضیحات را از طریق دو Named Slot دریافت کند.

**پاسخ:**

```
<profile-card>
    <h2 slot="title">Ali</h2>
    <p slot="description">Frontend Developer</p>
</profile-card>

<script>
class ProfileCard extends HTMLElement {

    constructor() {
        super();

        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <div>
                <slot name="title"></slot>
                <slot name="description"></slot>
            </div>
        `;
    }

}

customElements.define("profile-card", ProfileCard);
</script>
```

## **16. Mini Project — ساخت کامپوننت کارت پروفایل**

### **هدف پروژه**

یک کامپوننت اختصاصی برای نمایش اطلاعات کاربران بسازید.

امکانات:

- دریافت نام کاربر
    
- دریافت شغل کاربر
    
- دریافت توضیحات
    
- استفاده از Shadow DOM
    
- استفاده از Template
    
- قابلیت استفاده مجدد
    

### **کد کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Profile Components</title>
</head>
<body>

    <h1>Team Members</h1>

    <profile-card
        name="Ali"
        job="Frontend Developer"
        description="Interested in HTML, CSS and JavaScript">
    </profile-card>

    <profile-card
        name="Sara"
        job="UI Designer"
        description="Creates modern user interfaces">
    </profile-card>

    <template id="profileTemplate">

        <style>
            .card {
                border: 1px solid #ddd;
                border-radius: 10px;
                padding: 20px;
                margin: 15px 0;
                max-width: 350px;
                font-family: Arial, sans-serif;
            }

            h2 {
                color: darkblue;
            }

            .job {
                color: green;
                font-weight: bold;
            }

            .description {
                color: #555;
            }
        </style>

        <div class="card">
            <h2 class="name"></h2>

            <p class="job"></p>

            <p class="description"></p>
        </div>

    </template>

    <script>
        class ProfileCard extends HTMLElement {

            constructor() {
                super();

                const shadow = this.attachShadow({
                    mode: "open"
                });

                const template = document.getElementById("profileTemplate");

                shadow.appendChild(
                    template.content.cloneNode(true)
                );
            }

            connectedCallback() {
                this.shadowRoot.querySelector(".name").textContent =
                    this.getAttribute("name") ?? "";

                this.shadowRoot.querySelector(".job").textContent =
                    this.getAttribute("job") ?? "";

                this.shadowRoot.querySelector(".description").textContent =
                    this.getAttribute("description") ?? "";
            }

        }

        customElements.define("profile-card", ProfileCard);
    </script>

</body>
</html>
```

### **تحلیل پروژه**

|مفهوم|کاربرد|
|---|---|
|`profile-card`|کامپوننت اختصاصی|
|`HTMLElement`|کلاس پایه|
|`constructor()`|آماده‌سازی کامپوننت|
|`attachShadow()`|ایجاد Shadow DOM|
|`<template>`|نگهداری ساختار کارت|
|`cloneNode(true)`|تکثیر Template|
|`connectedCallback()`|تنظیم اطلاعات کارت|
|`getAttribute()`|دریافت اطلاعات کاربر|
|`textContent`|نمایش امن متن|
|`customElements.define()`|ثبت کامپوننت|

### **چالش‌های توسعه**

- اضافه کردن تصویر پروفایل
    
- اضافه کردن دکمه مشاهده اطلاعات
    
- استفاده از Named Slot برای محتوای دلخواه
    
- تغییر اطلاعات کامپوننت با `attributeChangedCallback()`
    
- اضافه کردن استایل‌های قابل تنظیم با CSS Custom Properties
    

## **17. سؤالات ارزیابی**

**سؤال 1:** Web Components از چند فناوری اصلی تشکیل شده است؟

الف) 2

ب) 3

ج) 4

د) 5

**سؤال 2:** کدام عنصر برای نگهداری HTML پنهان و قابل استفاده مجدد استفاده می‌شود؟

الف) `<section>`

ب) `<template>`

ج) `<article>`

د) `<slot>`

**سؤال 3:** برای دسترسی به محتوای داخلی Template از کدام ویژگی استفاده می‌شود؟

الف) `innerHTML`

ب) `content`

ج) `shadowRoot`

د) `children`

**سؤال 4:** کدام متد برای کپی کردن یک Node استفاده می‌شود؟

الف) `appendChild()`

ب) `cloneNode()`

ج) `createElement()`

د) `remove()`

**سؤال 5:** کدام کلاس پایه برای ساخت Autonomous Custom Elements استفاده می‌شود؟

الف) `Document`

ب) `HTMLElement`

ج) `HTMLDocument`

د) `NodeList`

**سؤال 6:** کدام متد برای ثبت یک Custom Element استفاده می‌شود؟

الف) `customElements.define()`

ب) `document.createElement()`

ج) `attachShadow()`

د) `customElements.create()`

**سؤال 7:** نام یک Custom Element چه ویژگی مهمی باید داشته باشد؟

الف) حتماً با عدد شروع شود.

ب) حتماً شامل خط تیره باشد.

ج) فقط شامل حروف بزرگ باشد.

د) حتماً با `html-` شروع شود.

**سؤال 8:** کدام Callback هنگام اتصال عنصر به DOM اجرا می‌شود؟

الف) `disconnectedCallback()`

ب) `connectedCallback()`

ج) `adoptedCallback()`

د) `attributeChangedCallback()`

**سؤال 9:** برای نظارت بر تغییر Attributeها از کدام ویژگی استفاده می‌شود؟

الف) `observedAttributes`

ب) `watchedAttributes`

ج) `changedAttributes`

د) `attributeList`

**سؤال 10:** برای ایجاد Shadow DOM از کدام متد استفاده می‌شود؟

الف) `createShadow()`

ب) `newShadow()`

ج) `attachShadow()`

د) `appendShadow()`

**سؤال 11:** کدام حالت امکان دسترسی به Shadow Root از طریق `element.shadowRoot` را فراهم می‌کند؟

الف) `closed`

ب) `open`

ج) `private`

د) `hidden`

**سؤال 12:** وظیفه اصلی `<slot>` چیست؟

الف) حذف عنصر از DOM

ب) نمایش محتوای Light DOM در محل مشخص Shadow DOM

ج) ایجاد Custom Element

د) ثبت Template

**سؤال 13:** کدام فناوری بیشتر برای جداسازی ساختار داخلی و استایل کامپوننت استفاده می‌شود؟

الف) HTML Template

ب) Shadow DOM

ج) HTMLCollection

د) DocumentFragment

**سؤال 14:** کدام مورد درباره `cloneNode(true)` صحیح است؟

الف) فقط خود Node را کپی می‌کند.

ب) Node و فرزندان آن را کپی می‌کند.

ج) Node را حذف می‌کند.

د) فقط Attributeها را کپی می‌کند.

**سؤال 15:** کدام مورد یک Custom Element معتبر است؟

الف) `<usercard>`

ب) `<UserCard>`

ج) `<user-card>`

د) `<123-user>`

### **پاسخ سؤالات**

|سؤال|پاسخ|
|---|---|
|1|ب|
|2|ب|
|3|ب|
|4|ب|
|5|ب|
|6|الف|
|7|ب|
|8|ب|
|9|الف|
|10|ج|
|11|ب|
|12|ب|
|13|ب|
|14|ب|
|15|ج|

## **18. جمع‌بندی فصل**

در این فصل با فناوری Web Components و روش ساخت کامپوننت‌های اختصاصی و قابل استفاده مجدد آشنا شدیم.

مهم‌ترین نکات:

- Web Components امکان ساخت عناصر HTML اختصاصی را فراهم می‌کند.
    
- این فناوری از HTML Templates، Custom Elements و Shadow DOM تشکیل شده است.
    
- `<template>` محتوایی را نگهداری می‌کند که هنگام بارگذاری صفحه مستقیماً نمایش داده نمی‌شود.
    
- `template.content` برای دسترسی به محتوای Template استفاده می‌شود.
    
- `cloneNode(true)` یک کپی عمیق از Node ایجاد می‌کند.
    
- Custom Elements با ساخت کلاس‌های مبتنی بر `HTMLElement` ایجاد می‌شوند.
    
- `customElements.define()` برای ثبت عناصر سفارشی استفاده می‌شود.
    
- نام Custom Element باید شامل خط تیره باشد.
    
- `connectedCallback()` هنگام اتصال عنصر به DOM اجرا می‌شود.
    
- `disconnectedCallback()` هنگام جدا شدن عنصر از DOM اجرا می‌شود.
    
- `attributeChangedCallback()` تغییر ویژگی‌های تحت نظارت را مدیریت می‌کند.
    
- Shadow DOM ساختار داخلی کامپوننت را از DOM اصلی جدا می‌کند.
    
- `attachShadow()` برای ایجاد Shadow Root استفاده می‌شود.
    
- `open` و `closed` دو حالت اصلی دسترسی به Shadow Root هستند.
    
- `<slot>` برای نمایش محتوای Light DOM در Shadow DOM کاربرد دارد.
    

### **الگوی پایه ساخت Web Component**

```
class MyComponent extends HTMLElement {

    constructor() {
        super();

        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <style>
                p {
                    color: blue;
                }
            </style>

            <p>Hello from Web Component!</p>
        `;
    }

    connectedCallback() {
        console.log("Component connected");
    }

}

customElements.define("my-component", MyComponent);
```

استفاده در HTML:

```
<my-component></my-component>
```

---