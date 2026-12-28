# **فصل 18 - HTML Link Colors (رنگ‌آمیزی لینک‌ها)**

## **1. مقدمه**

لینک‌ها (Links) یکی از عناصر اصلی صفحات وب هستند. علاوه بر تعیین مقصد لینک، می‌توانیم ظاهر آن‌ها را نیز با CSS شخصی‌سازی کنیم.

یکی از مهم‌ترین بخش‌های طراحی لینک‌ها، تعیین رنگ آن‌ها در وضعیت‌های مختلف است.

مرورگرها به‌صورت پیش‌فرض برای لینک‌ها رنگ‌های متفاوتی در نظر می‌گیرند تا کاربر بتواند وضعیت هر لینک را تشخیص دهد.

با استفاده از CSS می‌توانیم این رنگ‌ها و سایر ویژگی‌های ظاهری لینک‌ها را تغییر دهیم.

**در این فصل یاد می‌گیریم:**

- رنگ پیش‌فرض لینک‌ها چگونه تعیین می‌شود.
    
- وضعیت‌های مختلف لینک در CSS چیست.
    
- چگونه از Pseudo-classها برای تغییر ظاهر لینک استفاده کنیم.
    
- چگونه رنگ پس‌زمینه و زیرخط لینک‌ها را تغییر دهیم.
    
- چگونه یک لینک را شبیه دکمه طراحی کنیم.
    
- چگونه برای وضعیت‌های مختلف لینک یک طراحی استاندارد ایجاد کنیم.
    

## **2. وضعیت‌های مختلف لینک (Link States)**

یک لینک می‌تواند در وضعیت‌های مختلفی قرار بگیرد. CSS برای تشخیص این وضعیت‌ها از Pseudo-class استفاده می‌کند.

چهار وضعیت اصلی لینک عبارت‌اند از:

|وضعیت|Pseudo-class|توضیح|
|---|---|---|
|Unvisited|`:link`|لینکی که هنوز بازدید نشده است|
|Visited|`:visited`|لینکی که قبلاً بازدید شده است|
|Hover|`:hover`|زمانی که نشانگر ماوس روی لینک قرار دارد|
|Active|`:active`|زمانی که لینک در حال فعال‌سازی است|

### **2.1. Unvisited Link**

لینکی که کاربر هنوز آن را باز نکرده است.

برای انتخاب این وضعیت از `:link` استفاده می‌کنیم.

```
a:link {
    color: blue;
}
```

در این مثال، رنگ لینک‌های بازدیدنشده آبی خواهد بود.

### **2.2. Visited Link**

لینکی که کاربر قبلاً آن را باز کرده است.

برای انتخاب این وضعیت از `:visited` استفاده می‌کنیم.

```
a:visited {
    color: purple;
}
```

در این مثال، لینک‌های بازدیدشده به رنگ بنفش نمایش داده می‌شوند.

### **2.3. Hover Link**

زمانی که نشانگر ماوس روی لینک قرار می‌گیرد، وضعیت Hover فعال می‌شود.

برای انتخاب این وضعیت از `:hover` استفاده می‌کنیم.

```
a:hover {
    color: red;
}
```

در این مثال، وقتی نشانگر ماوس روی لینک قرار بگیرد، رنگ آن قرمز می‌شود.

### **2.4. Active Link**

وضعیت Active زمانی فعال می‌شود که کاربر در حال فعال‌سازی لینک باشد؛ برای مثال هنگام فشردن دکمه ماوس روی آن.

برای انتخاب این وضعیت از `:active` استفاده می‌کنیم.

```
a:active {
    color: orange;
}
```

در این مثال، هنگام فعال‌سازی لینک، رنگ آن نارنجی می‌شود.

## **3. Pseudo-class چیست؟**

Pseudo-class در CSS برای انتخاب یک عنصر بر اساس وضعیت یا موقعیت خاص آن استفاده می‌شود.

ساختار کلی:

```
selector:pseudo-class {
    property: value;
}
```

برای مثال:

```
a:hover {
    color: red;
}
```

در این مثال:

- `a` انتخاب‌کننده تگ لینک است.
    
- `:hover` وضعیت قرار گرفتن نشانگر ماوس روی لینک را مشخص می‌کند.
    
- `color` ویژگی تغییر رنگ متن است.
    
- `red` مقدار رنگ موردنظر است.
    

**نکته:** Pseudo-classها برخلاف Classهای معمولی HTML، نیازی به تعریف ویژگی `class` در HTML ندارند.

برای مثال، نیازی نیست بنویسیم:

```
<a class="hover">Visit Website</a>
```

بلکه CSS خودش وضعیت Hover را تشخیص می‌دهد.

## **4. رنگ پیش‌فرض لینک‌ها در مرورگر**

به‌صورت پیش‌فرض، مرورگرها معمولاً لینک‌ها را با رنگ‌ها و حالت‌های زیر نمایش می‌دهند:

|وضعیت|رنگ پیش‌فرض|زیرخط|
|---|---|---|
|Unvisited|آبی|دارد|
|Visited|بنفش|دارد|
|Hover|معمولاً تغییری ندارد یا وابسته به استایل مرورگر|دارد|
|Active|قرمز|دارد|

البته ظاهر دقیق لینک‌ها می‌تواند با توجه به مرورگر، سیستم‌عامل، تنظیمات کاربر و CSS صفحه متفاوت باشد.

### **4.1. مثال بدون CSS**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Default Links</title>
</head>
<body>

    <a href="https://example.com">
        Visit Example
    </a>

</body>
</html>
```

در این مثال، مرورگر ظاهر پیش‌فرض لینک را نمایش می‌دهد.

## **5. تغییر رنگ وضعیت‌های مختلف لینک با CSS**

می‌توانیم برای هر وضعیت لینک، رنگ و ویژگی‌های ظاهری متفاوتی تعیین کنیم.

### **5.1. مثال کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Link Colors</title>

    <style>
        a:link {
            color: green;
            text-decoration: none;
        }

        a:visited {
            color: pink;
            text-decoration: none;
        }

        a:hover {
            color: red;
            text-decoration: underline;
        }

        a:active {
            color: yellow;
            text-decoration: underline;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        Visit Example
    </a>

</body>
</html>
```

در این مثال:

|وضعیت|رنگ|زیرخط|
|---|---|---|
|`:link`|سبز|ندارد|
|`:visited`|صورتی|ندارد|
|`:hover`|قرمز|دارد|
|`:active`|زرد|دارد|

### **5.2. توضیح ویژگی‌های استفاده‌شده**

**color**

رنگ متن لینک را مشخص می‌کند.

```
a:hover {
    color: red;
}
```

**background-color**

رنگ پس‌زمینه لینک را مشخص می‌کند.

```
a:hover {
    background-color: yellow;
}
```

**text-decoration**

نحوه نمایش تزئینات متن، مانند زیرخط، را مشخص می‌کند.

```
a:link {
    text-decoration: none;
}
```

مقادیر متداول:

|مقدار|توضیح|
|---|---|
|`none`|حذف تزئینات|
|`underline`|ایجاد زیرخط|
|`overline`|ایجاد خط بالای متن|
|`line-through`|ایجاد خط روی متن|

## **6. ترتیب صحیح Pseudo-classهای لینک**

هنگام تعریف وضعیت‌های مختلف لینک، بهتر است ترتیب زیر را رعایت کنیم:

```
a:link {
    /* Unvisited */
}

a:visited {
    /* Visited */
}

a:hover {
    /* Hover */
}

a:active {
    /* Active */
}
```

این ترتیب با قاعده معروف زیر شناخته می‌شود:

**LVHA**

- `L`: Link
    
- `V`: Visited
    
- `H`: Hover
    
- `A`: Active
    

### **6.1. چرا ترتیب اهمیت دارد؟**

در CSS، ترتیب قوانین و میزان اختصاصی بودن Selectorها (Specificity) در تعیین استایل نهایی تأثیر دارند.

برای مثال:

```
a:hover {
    color: red;
}

a:active {
    color: yellow;
}
```

اگر کاربر در حال فعال‌سازی لینک باشد، هر دو وضعیت ممکن است هم‌زمان برقرار باشند. در این شرایط، ترتیب قوانین و Specificity در نتیجه نهایی تأثیر می‌گذارند.

به همین دلیل بهتر است ترتیب LVHA را رعایت کنیم.

## **7. حذف و تغییر زیرخط لینک‌ها**

یکی از رایج‌ترین تغییرات ظاهری لینک‌ها، حذف زیرخط پیش‌فرض آن‌هاست.

### **7.1. حذف زیرخط**

```
a {
    text-decoration: none;
}
```

در این مثال، زیرخط تمام لینک‌ها حذف می‌شود.

### **7.2. نمایش زیرخط هنگام Hover**

```
a {
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

در این حالت:

- لینک در حالت عادی زیرخط ندارد.
    
- هنگام Hover زیرخط آن نمایش داده می‌شود.
    

### **7.3. نمایش زیرخط در تمام وضعیت‌ها**

```
a {
    text-decoration: underline;
}
```

در این حالت، لینک‌ها همیشه زیرخط‌دار هستند.

**نکته دسترس‌پذیری:** حذف زیرخط لینک‌ها ممکن است تشخیص آن‌ها را برای کاربران دشوار کند. اگر زیرخط را حذف می‌کنید، باید تفاوت لینک با متن عادی از طریق رنگ، کنتراست یا نشانه بصری دیگری به‌وضوح مشخص باشد.

## **8. تغییر رنگ پس‌زمینه لینک‌ها**

با استفاده از `background-color` می‌توانیم رنگ پس‌زمینه لینک را تغییر دهیم.

### **8.1. مثال ساده**

```
a:link {
    color: white;
    background-color: blue;
}
```

در این مثال:

- رنگ متن لینک سفید است.
    
- رنگ پس‌زمینه لینک آبی است.
    

### **8.2. تغییر پس‌زمینه هنگام Hover**

```
a {
    color: white;
    background-color: blue;
    text-decoration: none;
}

a:hover {
    background-color: red;
}
```

با قرار گرفتن نشانگر ماوس روی لینک، پس‌زمینه آن قرمز می‌شود.

### **8.3. طراحی کامل‌تر**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Background Link</title>

    <style>
        a {
            color: white;
            background-color: #2563eb;
            text-decoration: none;
            padding: 10px 20px;
        }

        a:hover {
            background-color: #1d4ed8;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        Visit Website
    </a>

</body>
</html>
```

## **9. طراحی Link Button (دکمه با استفاده از لینک)**

یکی از کاربردهای مهم CSS، تبدیل لینک معمولی به عنصری با ظاهر دکمه است.

در این روش همچنان از تگ `<a>` استفاده می‌کنیم، اما ظاهر آن را با CSS شبیه دکمه طراحی می‌کنیم.

### **9.1. چرا Link Button؟**

گاهی می‌خواهیم کاربر با کلیک روی یک عنصر به صفحه دیگری منتقل شود، اما ظاهر آن مانند یک دکمه باشد.

برای مثال:

- دکمه مشاهده محصولات.
    
- دکمه ورود به صفحه ثبت‌نام.
    
- دکمه مطالعه بیشتر.
    
- دکمه مشاهده پروژه‌ها.
    

در این شرایط می‌توانیم از Link Button استفاده کنیم.

### **9.2. مثال ساده**

HTML:

```
<a href="https://example.com">
    Visit Website
</a>
```

CSS:

```
a {
    background-color: #f44336;
    color: white;
    padding: 15px 25px;
    text-align: center;
    text-decoration: none;
    display: inline-block;
}
```

### **9.3. توضیح ویژگی‌های CSS**

|ویژگی|کاربرد|
|---|---|
|`background-color`|تعیین رنگ پس‌زمینه|
|`color`|تعیین رنگ متن|
|`padding`|ایجاد فاصله داخلی|
|`text-align`|تعیین تراز متن|
|`text-decoration`|حذف زیرخط|
|`display`|تعیین نوع نمایش عنصر|

### **9.4. چرا از inline-block استفاده می‌کنیم؟**

به‌صورت پیش‌فرض، لینک یک عنصر Inline است.

عنصر Inline معمولاً به اندازه محتوای خود فضا اشغال می‌کند و رفتار آن مانند یک عنصر Block نیست.

با استفاده از:

```
display: inline-block;
```

می‌توانیم:

- برای لینک Padding مناسب تعیین کنیم.
    
- لینک را مانند یک دکمه طراحی کنیم.
    
- امکان قرارگیری چند لینک در یک خط را حفظ کنیم.
    
- عرض و ارتفاع مشخص‌تری برای لینک در نظر بگیریم.
    

### **9.5. تغییر رنگ Link Button هنگام Hover**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Link Button</title>

    <style>
        a:link,
        a:visited {
            background-color: #f44336;
            color: white;
            padding: 15px 25px;
            text-align: center;
            text-decoration: none;
            display: inline-block;
        }

        a:hover,
        a:active {
            background-color: red;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        Visit Website
    </a>

</body>
</html>
```

در این مثال:

- در وضعیت Link و Visited رنگ پس‌زمینه قرمز متمایل به نارنجی است.
    
- رنگ متن سفید است.
    
- زیرخط لینک حذف شده است.
    
- هنگام Hover یا Active رنگ پس‌زمینه به قرمز تغییر می‌کند.
    

### **9.6. استفاده از کلاس برای Link Button**

در پروژه‌های واقعی بهتر است به‌جای اعمال استایل به تمام لینک‌ها، از Class استفاده کنیم.

HTML:

```
<a href="about.html" class="button">
    About Us
</a>

<a href="contact.html">
    Contact
</a>
```

CSS:

```
.button {
    display: inline-block;
    padding: 12px 24px;
    background-color: #2563eb;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.button:hover {
    background-color: #1d4ed8;
}
```

در این مثال فقط لینکی که کلاس `button` دارد، ظاهر دکمه‌ای خواهد داشت.

## **10. طراحی Link Button پیشرفته‌تر**

در این بخش یک نمونه حرفه‌ای‌تر از طراحی لینک دکمه‌ای ایجاد می‌کنیم.

### **10.1. استفاده از Transition**

با ویژگی `transition` می‌توانیم تغییرات ظاهری را نرم‌تر کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Advanced Link Button</title>

    <style>
        .button {
            display: inline-block;
            padding: 12px 24px;
            background-color: #2563eb;
            color: white;
            text-decoration: none;
            border-radius: 8px;
            transition: background-color 0.3s ease;
        }

        .button:hover {
            background-color: #1e40af;
        }
    </style>
</head>
<body>

    <a href="about.html" class="button">
        Learn More
    </a>

</body>
</html>
```

در این مثال:

- `transition` مدت‌زمان تغییر رنگ را مشخص می‌کند.
    
- `0.3s` مدت تغییر است.
    
- `ease` نحوه شروع و پایان تغییر را مشخص می‌کند.
    

### **10.2. اضافه کردن Hover و Focus**

کاربران ممکن است به‌جای ماوس از صفحه‌کلید استفاده کنند.

برای همین بهتر است وضعیت Focus را نیز طراحی کنیم.

```
.button:hover,
.button:focus-visible {
    background-color: #1e40af;
}
```

- `:hover` برای نشانگر ماوس است.
    
- `:focus-visible` برای زمانی است که عنصر از طریق تعامل صفحه‌کلید یا شرایط مناسب دیگر در وضعیت Focus قرار می‌گیرد.
    

### **10.3. نمونه کامل**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Professional Link Button</title>

    <style>
        .button {
            display: inline-block;
            padding: 12px 24px;
            background-color: #2563eb;
            color: white;
            text-decoration: none;
            border-radius: 8px;
            transition: background-color 0.3s ease;
        }

        .button:hover {
            background-color: #1e40af;
        }

        .button:focus-visible {
            outline: 3px solid orange;
            outline-offset: 3px;
        }

        .button:active {
            background-color: #172554;
        }
    </style>
</head>
<body>

    <a href="about.html" class="button">
        Learn More
    </a>

</body>
</html>
```

## **11. Common Mistakes (اشتباهات رایج)**

### **11.1. استفاده از Selector اشتباه**

اشتباه:

```
a hover {
    color: red;
}
```

روش صحیح:

```
a:hover {
    color: red;
}
```

Pseudo-class باید با علامت `:` به Selector متصل شود.

### **11.2. فراموش کردن ترتیب Pseudo-classها**

بهتر است وضعیت‌های لینک به ترتیب LVHA نوشته شوند:

```
a:link {
    color: blue;
}

a:visited {
    color: purple;
}

a:hover {
    color: red;
}

a:active {
    color: orange;
}
```

### **11.3. استفاده از استایل عمومی برای تمام لینک‌ها**

کد زیر روی تمام لینک‌های صفحه تأثیر می‌گذارد:

```
a {
    background-color: red;
    color: white;
}
```

اگر فقط قصد طراحی یک لینک خاص را داریم، بهتر است از Class استفاده کنیم:

```
.button {
    background-color: red;
    color: white;
}
```

### **11.4. حذف زیرخط بدون جایگزین بصری**

اشتباه:

```
a {
    text-decoration: none;
    color: black;
}
```

اگر لینک و متن عادی هر دو ظاهر یکسانی داشته باشند، تشخیص لینک برای کاربر دشوار می‌شود.

بهتر است تفاوت مشخصی ایجاد کنیم:

```
a {
    color: blue;
    text-decoration: underline;
}
```

### **11.5. استفاده از رنگ‌های نامناسب**

استفاده از رنگ متن و پس‌زمینه با کنتراست پایین، خوانایی لینک را کاهش می‌دهد.

مثال نامناسب:

```
a {
    color: lightgray;
    background-color: white;
}
```

بهتر است از رنگ‌هایی استفاده کنیم که کنتراست مناسبی داشته باشند.

### **11.6. اعمال استایل به تمام لینک‌های صفحه**

اشتباه:

```
a:hover {
    background-color: red;
}
```

اگر صفحه شامل لینک‌های Navigation، لینک‌های متن و لینک‌های دکمه‌ای باشد، این قانون ممکن است ظاهر همه آن‌ها را تغییر دهد.

روش بهتر:

```
.nav-link:hover {
    color: orange;
}

.button:hover {
    background-color: darkblue;
}
```

## **12. Key Notes (نکات کلیدی)**

- برای تغییر رنگ لینک‌ها از CSS استفاده می‌کنیم.
    
- `:link` وضعیت لینک بازدیدنشده را انتخاب می‌کند.
    
- `:visited` وضعیت لینک بازدیدشده را انتخاب می‌کند.
    
- `:hover` هنگام قرار گرفتن نشانگر ماوس روی لینک فعال می‌شود.
    
- `:active` هنگام فعال‌سازی لینک استفاده می‌شود.
    
- ترتیب پیشنهادی وضعیت‌ها LVHA است.
    
- با `color` رنگ متن لینک تغییر می‌کند.
    
- با `background-color` رنگ پس‌زمینه لینک تغییر می‌کند.
    
- با `text-decoration` می‌توان زیرخط لینک را حذف یا اضافه کرد.
    
- با `display: inline-block` می‌توان لینک را به شکل یک دکمه طراحی کرد.
    
- برای طراحی لینک‌های خاص بهتر است از Class استفاده کنیم.
    
- برای کاربران صفحه‌کلید، طراحی `:focus-visible` اهمیت دارد.
    
- حذف زیرخط باید با حفظ نشانه بصری واضح برای لینک همراه باشد.
    
- رنگ لینک‌ها باید کنتراست مناسبی با پس‌زمینه داشته باشد.
    

## **13. Beyond the Source (مباحث تکمیلی)**

### **13.1. تفاوت Pseudo-class و Class**

هر دو برای انتخاب عناصر HTML در CSS استفاده می‌شوند، اما کاربرد متفاوتی دارند.

**Class**

با ویژگی `class` در HTML مشخص می‌شود.

```
<a href="about.html" class="button">
    About
</a>
```

```
.button {
    color: white;
}
```

**Pseudo-class**

بر اساس وضعیت یا شرایط عنصر انتخاب می‌شود.

```
a:hover {
    color: red;
}
```

مقایسه:

|ویژگی|Class|Pseudo-class|
|---|---|---|
|تعریف در HTML|معمولاً با `class`|نیاز ندارد|
|کاربرد|دسته‌بندی عناصر|انتخاب وضعیت خاص|
|علامت در CSS|`.`|`:`|
|مثال|`.button`|`:hover`|

### **13.2. تفاوت Pseudo-class و Pseudo-element**

Pseudo-class و Pseudo-element دو مفهوم متفاوت در CSS هستند.

Pseudo-class برای انتخاب وضعیت یک عنصر استفاده می‌شود.

```
a:hover {
    color: red;
}
```

Pseudo-element برای انتخاب و استایل‌دهی بخشی از یک عنصر استفاده می‌شود.

```
p::first-letter {
    font-size: 30px;
}
```

|ویژگی|Pseudo-class|Pseudo-element|
|---|---|---|
|کاربرد|انتخاب وضعیت عنصر|انتخاب بخش خاصی از عنصر|
|علامت رایج|`:`|`::`|
|مثال|`:hover`|`::first-letter`|

### **13.3. ترکیب چند Pseudo-class**

می‌توانیم چند Pseudo-class را در یک Selector ترکیب کنیم.

مثال:

```
a:hover {
    color: red;
}
```

یا:

```
a:focus-visible {
    outline: 2px solid blue;
}
```

همچنین می‌توانیم یک Selector را برای چند وضعیت استفاده کنیم:

```
a:hover,
a:focus-visible {
    color: red;
}
```

در این حالت، هر دو وضعیت Hover و Focus Visible باعث تغییر رنگ لینک می‌شوند.

### **13.4. استفاده از :focus-visible**

هنگامی که کاربر با صفحه‌کلید بین لینک‌ها جابه‌جا می‌شود، مرورگر می‌تواند وضعیت Focus را نمایش دهد.

برای طراحی این وضعیت:

```
a:focus-visible {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

این ویژگی به کاربران کمک می‌کند بفهمند در حال حاضر کدام لینک انتخاب شده است.

### **13.5. استفاده از :focus**

Pseudo-class دیگری به نام `:focus` وجود دارد.

```
a:focus {
    color: red;
}
```

این وضعیت زمانی فعال می‌شود که عنصر Focus دریافت کند.

تفاوت کلی:

- `:focus` در تمام شرایط Focus را انتخاب می‌کند.
    
- `:focus-visible` معمولاً زمانی استایل Focus را نمایش می‌دهد که برای کاربر قابل مشاهده بودن آن اهمیت دارد؛ مانند Navigation با صفحه‌کلید.
    

### **13.6. تغییر رنگ لینک با متغیرهای CSS**

در پروژه‌های بزرگ بهتر است رنگ‌ها را در متغیرهای CSS تعریف کنیم.

```
:root {
    --link-color: #2563eb;
    --link-hover-color: #1d4ed8;
    --link-visited-color: #7c3aed;
}

a:link {
    color: var(--link-color);
}

a:visited {
    color: var(--link-visited-color);
}

a:hover {
    color: var(--link-hover-color);
}
```

مزیت استفاده از CSS Variables:

- مدیریت آسان رنگ‌ها.
    
- جلوگیری از تکرار مقادیر.
    
- امکان تغییر سریع Theme.
    
- ایجاد هماهنگی در طراحی صفحات مختلف.
    

### **13.7. طراحی لینک با CSS Transition**

با Transition می‌توانیم تغییر وضعیت لینک را نرم‌تر کنیم.

```
a {
    color: #2563eb;
    transition: color 0.3s ease;
}

a:hover {
    color: #dc2626;
}
```

در این مثال تغییر رنگ به‌صورت تدریجی انجام می‌شود.

### **13.8. استفاده از :any-link**

Pseudo-class به نام `:any-link` برای انتخاب لینک‌هایی استفاده می‌شود که دارای مقصد لینک معتبر هستند؛ یعنی معمولاً لینک‌های Unvisited و Visited.

```
a:any-link {
    color: blue;
}
```

این Selector می‌تواند جایگزین ترکیب زیر شود:

```
a:link,
a:visited {
    color: blue;
}
```

### **13.9. محدودیت‌های :visited**

مرورگرها برای حفظ حریم خصوصی کاربران، دسترسی CSS به اطلاعات مربوط به لینک‌های بازدیدشده را محدود می‌کنند.

برای مثال، در بسیاری از مرورگرهای مدرن، `:visited` فقط اجازه تغییر برخی ویژگی‌های رنگی را می‌دهد.

بنابراین نباید انتظار داشته باشیم تمام ویژگی‌های CSS برای لینک‌های Visited قابل تغییر باشند.

### **13.10. اصول طراحی رنگ لینک‌ها**

هنگام طراحی لینک‌ها به نکات زیر توجه کنید:

- لینک باید از متن معمولی قابل تشخیص باشد.
    
- رنگ لینک در حالت Hover باید مشخص باشد.
    
- وضعیت Focus باید برای کاربران صفحه‌کلید قابل مشاهده باشد.
    
- رنگ متن و پس‌زمینه باید کنتراست مناسب داشته باشند.
    
- صرفاً از رنگ برای انتقال مفهوم استفاده نکنید.
    
- ظاهر لینک‌ها در صفحات مختلف باید هماهنگ باشد.
    

## **14. Glossary (واژه‌نامه)**

|اصطلاح|معنی و توضیح|
|---|---|
|Link Color|رنگ لینک|
|Link State|وضعیت لینک|
|Unvisited Link|لینک بازدیدنشده|
|Visited Link|لینک بازدیدشده|
|Hover|قرار گرفتن نشانگر ماوس روی عنصر|
|Active|وضعیت فعال‌سازی عنصر|
|Pseudo-class|شبه‌کلاس|
|Pseudo-element|شبه‌عنصر|
|Selector|انتخاب‌کننده|
|CSS Property|ویژگی CSS|
|Background Color|رنگ پس‌زمینه|
|Text Decoration|تزئینات متن|
|Underline|زیرخط|
|Inline|نمایش درون‌خطی|
|Inline-block|نمایش ترکیبی درون‌خطی و بلوکی|
|Link Button|لینک با ظاهر دکمه|
|Transition|انتقال تدریجی تغییرات|
|Focus|وضعیت تمرکز روی عنصر|
|Focus-visible|وضعیت Focus قابل مشاهده|
|Specificity|میزان اختصاصی بودن Selector|
|CSS Variables|متغیرهای CSS|
|Accessibility|دسترس‌پذیری|
|Contrast|تضاد رنگی|
|Theme|تم یا مجموعه استایل‌های طراحی|

## **15. Exercises (تمرین‌ها)**

### **تمرین 1: تغییر رنگ لینک**

یک صفحه HTML بسازید که شامل یک لینک باشد.

الزامات:

- رنگ لینک بازدیدنشده آبی باشد.
    
- رنگ لینک بازدیدشده بنفش باشد.
    
- رنگ لینک هنگام Hover قرمز باشد.
    
- رنگ لینک هنگام Active نارنجی باشد.
    

### **تمرین 2: حذف زیرخط**

یک لینک بسازید که:

- در حالت عادی زیرخط نداشته باشد.
    
- هنگام Hover زیرخط آن ظاهر شود.
    
- رنگ لینک هنگام Hover تغییر کند.
    

### **تمرین 3: تغییر پس‌زمینه**

یک لینک طراحی کنید که:

- رنگ متن آن سفید باشد.
    
- پس‌زمینه آن آبی باشد.
    
- هنگام Hover پس‌زمینه آن قرمز شود.
    

### **تمرین 4: Link Button**

یک لینک با ظاهر دکمه طراحی کنید.

الزامات:

- Padding برابر `15px 25px` باشد.
    
- رنگ متن سفید باشد.
    
- پس‌زمینه قرمز باشد.
    
- زیرخط حذف شود.
    
- از `display: inline-block` استفاده شود.
    

### **تمرین 5: طراحی چند Link Button**

3 لینک مختلف ایجاد کنید:

- Home
    
- About
    
- Contact
    

برای هر لینک یک ظاهر دکمه‌ای طراحی کنید.

الزامات:

- رنگ دکمه‌ها یکسان باشد.
    
- فاصله مناسبی بین آن‌ها وجود داشته باشد.
    
- هنگام Hover رنگ پس‌زمینه تغییر کند.
    

### **تمرین 6: طراحی وضعیت Focus**

یک لینک بسازید که:

- هنگام Hover رنگ آن تغییر کند.
    
- هنگام Focus یک Outline مشخص داشته باشد.
    
- با صفحه‌کلید قابل تشخیص باشد.
    

### **تمرین 7: استفاده از Class**

یک صفحه با 4 لینک ایجاد کنید.

الزامات:

- 2 لینک معمولی باشند.
    
- 2 لینک دارای کلاس `button` باشند.
    
- فقط لینک‌های دارای کلاس `button` ظاهر دکمه‌ای داشته باشند.
    

### **تمرین 8: استفاده از CSS Variables**

برای رنگ لینک‌ها از CSS Variables استفاده کنید.

الزامات:

- رنگ اصلی لینک آبی باشد.
    
- رنگ Hover قرمز باشد.
    
- رنگ Visited بنفش باشد.
    
- رنگ‌ها در `:root` تعریف شوند.
    

### **تمرین 9: طراحی Navigation**

یک Navigation با 4 لینک طراحی کنید.

الزامات:

- لینک‌ها در یک ردیف باشند.
    
- زیرخط لینک‌ها حذف شود.
    
- رنگ لینک‌ها سفید باشد.
    
- هنگام Hover رنگ آن‌ها تغییر کند.
    
- لینک صفحه فعلی با کلاس `active` مشخص شود.
    

### **تمرین 10: پروژه ترکیبی**

یک صفحه HTML طراحی کنید که شامل موارد زیر باشد:

- یک لینک معمولی.
    
- یک لینک بازدیدشده.
    
- یک Link Button.
    
- یک لینک با وضعیت Hover.
    
- یک لینک با وضعیت Focus.
    
- یک Navigation ساده.
    

برای هر بخش استایل مستقل در نظر بگیرید.

## **16. Exercise Answers (پاسخ تمرین‌ها)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Link States</title>

    <style>
        a:link {
            color: blue;
        }

        a:visited {
            color: purple;
        }

        a:hover {
            color: red;
        }

        a:active {
            color: orange;
        }
    </style>
</head>
<body>

    <a href="https://example.com">
        Visit Example
    </a>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<a href="https://example.com" class="link">
    Visit Website
</a>
```

```
.link {
    color: blue;
    text-decoration: none;
}

.link:hover {
    color: red;
    text-decoration: underline;
}
```

### **پاسخ تمرین 3**

```
<a href="https://example.com" class="link">
    Visit Website
</a>
```

```
.link {
    color: white;
    background-color: blue;
    text-decoration: none;
    padding: 10px 20px;
}

.link:hover {
    background-color: red;
}
```

### **پاسخ تمرین 4**

```
<a href="about.html" class="button">
    About Us
</a>
```

```
.button {
    display: inline-block;
    padding: 15px 25px;
    color: white;
    background-color: red;
    text-decoration: none;
}
```

### **پاسخ تمرین 5**

HTML:

```
<nav class="navbar">

    <a href="index.html" class="button">
        Home
    </a>

    <a href="about.html" class="button">
        About
    </a>

    <a href="contact.html" class="button">
        Contact
    </a>

</nav>
```

CSS:

```
.navbar {
    display: flex;
    gap: 15px;
}

.button {
    display: inline-block;
    padding: 12px 24px;
    background-color: #2563eb;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.button:hover {
    background-color: #1d4ed8;
}
```

### **پاسخ تمرین 6**

```
<a href="about.html" class="link">
    About Us
</a>
```

```
.link:hover {
    color: red;
}

.link:focus-visible {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

### **پاسخ تمرین 7**

HTML:

```
<a href="index.html">Home</a>

<a href="about.html">About</a>

<a href="services.html" class="button">Services</a>

<a href="contact.html" class="button">Contact</a>
```

CSS:

```
.button {
    display: inline-block;
    padding: 10px 20px;
    background-color: blue;
    color: white;
    text-decoration: none;
}
```

### **پاسخ تمرین 8**

```
:root {
    --link-color: blue;
    --hover-color: red;
    --visited-color: purple;
}

a:link {
    color: var(--link-color);
}

a:visited {
    color: var(--visited-color);
}

a:hover {
    color: var(--hover-color);
}
```

### **پاسخ تمرین 9**

HTML:

```
<nav class="navbar">

    <a href="index.html" class="active">Home</a>

    <a href="about.html">About</a>

    <a href="services.html">Services</a>

    <a href="contact.html">Contact</a>

</nav>
```

CSS:

```
.navbar {
    display: flex;
    gap: 20px;
    padding: 15px;
    background-color: #222;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.navbar a:hover {
    color: orange;
}

.navbar a.active {
    color: yellow;
}
```

### **پاسخ تمرین 10**

HTML:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Link Design Project</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav class="navbar">

        <a href="index.html" class="active">
            Home
        </a>

        <a href="about.html">
            About
        </a>

        <a href="services.html">
            Services
        </a>

        <a href="contact.html">
            Contact
        </a>

    </nav>

    <main>

        <h1>Link Design</h1>

        <h2>Normal Link</h2>

        <a href="https://example.com" class="normal-link">
            Visit Example
        </a>

        <h2>Link Button</h2>

        <a href="about.html" class="button">
            Learn More
        </a>

        <h2>Hover and Focus</h2>

        <a href="contact.html" class="special-link">
            Contact Us
        </a>

    </main>

</body>
</html>
```

CSS:

```
.navbar {
    display: flex;
    gap: 20px;
    padding: 15px;
    background-color: #222;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.navbar a:hover {
    color: orange;
}

.navbar a.active {
    color: yellow;
}

.normal-link {
    color: blue;
}

.normal-link:visited {
    color: purple;
}

.button {
    display: inline-block;
    padding: 12px 24px;
    background-color: #2563eb;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.button:hover {
    background-color: #1d4ed8;
}

.special-link {
    color: green;
}

.special-link:hover {
    color: red;
}

.special-link:focus-visible {
    outline: 3px solid orange;
    outline-offset: 3px;
}
```

## **17. Mini Project (پروژه عملی)**

**عنوان پروژه: Professional Navigation & Link Styling**

یک سیستم Navigation برای یک وب‌سایت آموزشی طراحی کنید که شامل لینک‌های معمولی و دکمه‌ای باشد.

### **ساختار پیشنهادی**

```
link-styling-project/
│
├── index.html
│
├── pages/
│   ├── about.html
│   ├── courses.html
│   └── contact.html
│
└── styles/
    └── style.css
```

### **الزامات پروژه**

1. یک Navigation با 4 لینک ایجاد کنید.
    
2. لینک صفحه فعلی با کلاس `active` مشخص شود.
    
3. رنگ لینک‌ها در وضعیت‌های مختلف تعریف شود.
    
4. هنگام Hover رنگ لینک تغییر کند.
    
5. برای Focus یک Outline مشخص طراحی شود.
    
6. زیرخط لینک‌ها به‌صورت کنترل‌شده نمایش داده شود.
    
7. یک Link Button با عنوان `Explore Courses` ایجاد کنید.
    
8. برای دکمه از `padding` و `border-radius` استفاده کنید.
    
9. برای تغییر رنگ دکمه از `transition` استفاده کنید.
    
10. رنگ‌های اصلی پروژه با CSS Variables تعریف شوند.
    
11. طراحی لینک‌ها در تمام صفحات یکسان باشد.
    
12. از HTML معنایی و CSS جداگانه استفاده کنید.
    

**هدف پروژه:** تسلط بر وضعیت‌های مختلف لینک، Pseudo-classها، طراحی Link Button و مدیریت ظاهر لینک‌ها در یک پروژه چندصفحه‌ای.

## **18. Interview & Review Questions (سؤالات مرور و مصاحبه)**

1. Link State چیست؟
    
2. چهار وضعیت اصلی لینک در CSS کدام‌اند؟
    
3. تفاوت `:link` و `:visited` چیست؟
    
4. Pseudo-class چیست؟
    
5. تفاوت Class و Pseudo-class چیست؟
    
6. کاربرد `:hover` چیست؟
    
7. وضعیت `:active` چه زمانی فعال می‌شود؟
    
8. ترتیب LVHA به چه معناست؟
    
9. ویژگی `text-decoration` چه کاربردی دارد؟
    
10. چگونه زیرخط لینک را حذف می‌کنیم؟
    
11. ویژگی `background-color` در طراحی لینک چه کاربردی دارد؟
    
12. Link Button چیست؟
    
13. چرا از `display: inline-block` برای لینک دکمه‌ای استفاده می‌کنیم؟
    
14. تفاوت `inline` و `inline-block` چیست؟
    
15. چگونه فقط یک لینک مشخص را با CSS طراحی می‌کنیم؟
    
16. تفاوت `:focus` و `:focus-visible` چیست؟
    
17. چرا وضعیت Focus در طراحی لینک‌ها اهمیت دارد؟
    
18. CSS Transition چیست؟
    
19. چگونه رنگ لینک را با CSS Variables مدیریت می‌کنیم؟
    
20. تفاوت `:any-link` و `:link` چیست؟
    
21. چرا مرورگرها محدودیت‌هایی برای `:visited` دارند؟
    
22. چرا نباید صرفاً از رنگ برای تشخیص لینک استفاده کنیم؟
    

## **19. Summary (جمع‌بندی)**

در این فصل با نحوه تغییر ظاهر و رنگ لینک‌ها در HTML و CSS آشنا شدیم.

|مفهوم|کاربرد|
|---|---|
|`:link`|انتخاب لینک بازدیدنشده|
|`:visited`|انتخاب لینک بازدیدشده|
|`:hover`|انتخاب لینک هنگام Hover|
|`:active`|انتخاب لینک هنگام فعال‌سازی|
|`:focus`|انتخاب لینک در وضعیت Focus|
|`:focus-visible`|انتخاب Focus قابل مشاهده|
|`color`|تغییر رنگ متن|
|`background-color`|تغییر رنگ پس‌زمینه|
|`text-decoration`|کنترل زیرخط و تزئینات متن|
|`display: inline-block`|امکان طراحی لینک به شکل دکمه|
|`transition`|ایجاد تغییرات تدریجی|
|CSS Variables|مدیریت متمرکز رنگ‌ها|

مهم‌ترین نکته این فصل، شناخت وضعیت‌های مختلف لینک و استفاده صحیح از Pseudo-classها برای طراحی تجربه کاربری بهتر است.

---