# **فصل 9 - HTML Text Formatting**

## **1. مقدمه**

در HTML علاوه بر ساختاردهی محتوا، می‌توانیم بخش‌هایی از متن را با معنای خاصی مشخص کنیم.

برای مثال:

- برجسته کردن یک کلمه یا عبارت (Bold)
    
- تأکید روی یک متن (Emphasis)
    
- مشخص کردن متن مهم (Important Text)
    
- هایلایت کردن بخشی از متن (Highlight)
    
- نمایش متن حذف‌شده (Deleted Text)
    
- نمایش متن اضافه‌شده (Inserted Text)
    
- نمایش فرمول‌های شیمیایی و ریاضی با زیرنویس و بالانویس
    

HTML برای این کار مجموعه‌ای از عناصر به نام **Text Formatting Elements** در اختیار ما قرار می‌دهد.

این عناصر علاوه بر تغییر ظاهر متن، می‌توانند معنای معنایی (Semantic Meaning) آن را نیز مشخص کنند.

نکته مهم: عناصر Formatting فقط برای زیبایی ظاهری نیستند. بعضی از آن‌ها اطلاعاتی درباره اهمیت یا نحوه خواندن محتوا در اختیار مرورگر و فناوری‌های کمکی مانند Screen Reader قرار می‌دهند.

## **2. HTML Formatting Elements**

عناصر اصلی Text Formatting در HTML عبارت‌اند از:

|Element|کاربرد|
|---|---|
|`<b>`|نمایش متن به‌صورت Bold|
|`<strong>`|مشخص کردن متن مهم|
|`<i>`|نمایش متن با لحن یا حالت متفاوت|
|`<em>`|تأکید روی متن|
|`<mark>`|هایلایت کردن متن|
|`<small>`|نمایش متن کوچک‌تر|
|`<del>`|مشخص کردن متن حذف‌شده|
|`<ins>`|مشخص کردن متن اضافه‌شده|
|`<sub>`|نمایش متن به‌صورت زیرنویس|
|`<sup>`|نمایش متن به‌صورت بالانویس|

مثال:

```
<p>This is <b>bold</b> text.</p>

<p>This is <strong>important</strong> text.</p>

<p>This is <i>italic</i> text.</p>

<p>This is <em>emphasized</em> text.</p>

<p>This is <mark>highlighted</mark> text.</p>

<p>This is <small>smaller</small> text.</p>

<p>This is <del>deleted</del> text.</p>

<p>This is <ins>inserted</ins> text.</p>

<p>This is H<sub>2</sub>O.</p>

<p>This is x<sup>2</sup>.</p>
```

## **3. Bold Text - عنصر b**

عنصر `<b>` برای نمایش متن به‌صورت ضخیم (Bold) استفاده می‌شود.

Syntax:

```
<b>Text</b>
```

مثال:

```
<p>
    HTML is a <b>Markup Language</b>.
</p>
```

در این مثال عبارت `Markup Language` به‌صورت Bold نمایش داده می‌شود.

### **3.1. ویژگی‌های عنصر b**

- متن داخل `<b>` معمولاً ضخیم نمایش داده می‌شود.
    
- این عنصر به‌تنهایی نشان‌دهنده اهمیت بیشتر متن نیست.
    
- برای جلب توجه بصری به بخشی از متن، بدون انتقال مفهوم اهمیت معنایی، قابل استفاده است.
    

مثال کاربردی:

```
<p>
    My favorite programming languages are
    <b>Python</b>, <b>JavaScript</b>, and <b>Java</b>.
</p>
```

در این مثال نام زبان‌های برنامه‌نویسی Bold شده‌اند، اما از نظر معنایی لزوماً مهم‌تر از سایر قسمت‌های جمله نیستند.

## **4. Important Text - عنصر strong**

عنصر `<strong>` برای مشخص کردن متنی استفاده می‌شود که اهمیت معنایی زیادی دارد.

Syntax:

```
<strong>Important Text</strong>
```

مثال:

```
<p>
    <strong>Warning:</strong>
    Do not turn off your computer during the update.
</p>
```

در این مثال کلمه `Warning` اهمیت ویژه‌ای دارد.

مرورگر معمولاً متن داخل `<strong>` را به‌صورت Bold نمایش می‌دهد.

### **4.1. ویژگی‌های عنصر strong**

- نشان‌دهنده اهمیت معنایی متن است.
    
- معمولاً به‌صورت Bold نمایش داده می‌شود.
    
- Screen Reader می‌تواند اهمیت این بخش را در نحوه ارائه محتوا در نظر بگیرد.
    
- برای هشدارها، نکات مهم و اطلاعات حیاتی مناسب است.
    

مثال:

```
<h1>Account Security</h1>

<p>
    <strong>Important:</strong>
    Never share your password with anyone.
</p>

<p>
    You can use a password manager to store your passwords.
</p>
```

### **4.2. تفاوت b و strong**

این دو عنصر معمولاً ظاهر مشابهی دارند، اما مفهوم آن‌ها متفاوت است.

|ویژگی|`<b>`|`<strong>`|
|---|---|---|
|نمایش پیش‌فرض|Bold|Bold|
|اهمیت معنایی|ندارد|دارد|
|هدف اصلی|جلب توجه بصری|مشخص کردن اهمیت محتوا|
|کاربرد|نام‌ها و اصطلاحات برجسته|هشدارها و اطلاعات مهم|

مثال:

```
<p>
    Learn <b>HTML</b> to build web pages.
</p>

<p>
    <strong>Warning:</strong>
    Save your work before closing the editor.
</p>
```

در مثال اول فقط نام HTML از نظر بصری برجسته شده است.

در مثال دوم کلمه Warning از نظر معنایی اهمیت دارد.

**نکته:** اگر هدف شما فقط Bold کردن متن با CSS است، می‌توانید از ویژگی `font-weight` استفاده کنید. انتخاب بین `b` و `strong` باید براساس معنای محتوا انجام شود.

## **5. Italic Text - عنصر i**

عنصر `<i>` برای نمایش بخشی از متن با لحن یا حالت متفاوت استفاده می‌شود.

Syntax:

```
<i>Text</i>
```

مثال:

```
<p>
    This is an <i>italic</i> text.
</p>
```

متن داخل عنصر `i` معمولاً به‌صورت Italic نمایش داده می‌شود.

### **5.1. کاربردهای عنصر i**

این عنصر می‌تواند برای موارد زیر استفاده شود:

- اصطلاحات تخصصی
    
- عبارات خارجی
    
- افکار یا گفتار درونی
    
- نام کشتی‌ها و آثار
    
- متنی که از نظر لحن با متن اطراف تفاوت دارد
    

مثال:

```
<p>
    The word <i>algorithm</i> is commonly used in programming.
</p>

<p>
    The French phrase <i>Bonjour</i> means Hello.
</p>

<p>
    The book <i>Clean Code</i> is about software craftsmanship.
</p>
```

نکته: عنصر `i` به‌معنای تأکید معنایی نیست؛ بلکه نوع یا حالت متن را از محتوای اطراف متمایز می‌کند.

## **6. Emphasized Text - عنصر em**

عنصر `<em>` برای تأکید معنایی روی بخشی از متن استفاده می‌شود.

Syntax:

```
<em>Emphasized Text</em>
```

مثال:

```
<p>
    I <em>really</em> like programming.
</p>
```

در این مثال روی کلمه `really` تأکید شده است.

مرورگر معمولاً متن داخل `<em>` را به‌صورت Italic نمایش می‌دهد.

### **6.1. ویژگی‌های عنصر em**

- نشان‌دهنده تأکید معنایی روی متن است.
    
- معمولاً به‌صورت Italic نمایش داده می‌شود.
    
- Screen Reader ممکن است هنگام خواندن متن روی آن تأکید کلامی داشته باشد.
    
- می‌توان از آن برای تأکید روی یک کلمه یا عبارت در جمله استفاده کرد.
    

مثال:

```
<p>
    You should <em>always</em> save your project.
</p>
```

در این مثال کلمه `always` تأکید بیشتری دارد.

### **6.2. Nested Emphasis**

می‌توانیم عناصر `em` را داخل یکدیگر قرار دهیم تا میزان تأکید متفاوتی ایجاد کنیم.

```
<p>
    This is <em>very <em>important</em></em> information.
</p>
```

در این ساختار تأکید داخلی نسبت به تأکید بیرونی شدت بیشتری دارد.

### **6.3. تفاوت i و em**

|ویژگی|`<i>`|`<em>`|
|---|---|---|
|نمایش پیش‌فرض|Italic|Italic|
|اهمیت معنایی|الزاماً ندارد|تأکید معنایی دارد|
|کاربرد|لحن یا حالت متفاوت|تأکید روی محتوا|
|Screen Reader|معمولاً بدون تأکید ویژه|ممکن است با تأکید خوانده شود|

مثال:

```
<p>
    The term <i>frontend</i> refers to the user-facing part of a website.
</p>

<p>
    You should <em>never</em> share your password.
</p>
```

در مثال اول یک اصطلاح تخصصی مشخص شده است.

در مثال دوم روی کلمه Never تأکید معنایی وجود دارد.

## **7. Smaller Text - عنصر small**

عنصر `<small>` برای نمایش متن کوچک‌تر نسبت به متن اطراف استفاده می‌شود.

Syntax:

```
<small>Smaller Text</small>
```

مثال:

```
<p>
    This is normal text.
    <small>This is smaller text.</small>
</p>
```

### **7.1. کاربردهای عنصر small**

این عنصر معمولاً برای موارد زیر استفاده می‌شود:

- توضیحات تکمیلی
    
- اطلاعات حقوقی
    
- Copyright
    
- شرایط و ضوابط
    
- یادداشت‌های جانبی
    

مثال:

```
<footer>
    <p>
        My Website
        <small>Copyright © 2026 All Rights Reserved.</small>
    </p>
</footer>
```

### **7.2. نکات مهم**

- متن داخل `small` معمولاً اندازه کوچک‌تری دارد.
    
- این عنصر به‌معنای کم‌اهمیت بودن محتوای آن نیست.
    
- برای تغییر اندازه متن صرفاً به دلایل ظاهری، CSS انتخاب مناسب‌تری است.
    
- نباید از اندازه بسیار کوچک استفاده کنیم؛ زیرا خوانایی و Accessibility کاهش پیدا می‌کند.
    

## **8. Highlighted Text - عنصر mark**

عنصر `<mark>` برای مشخص کردن یا هایلایت کردن بخشی از متن استفاده می‌شود.

Syntax:

```
<mark>Highlighted Text</mark>
```

مثال:

```
<p>
    Do not forget to buy <mark>milk</mark> today.
</p>
```

مرورگر معمولاً متن داخل `mark` را با پس‌زمینه زرد نمایش می‌دهد.

### **8.1. کاربردهای عنصر mark**

- برجسته کردن نتیجه جستجو
    
- مشخص کردن کلمه کلیدی
    
- نمایش بخش مهمی از یک متن برای توجه خواننده
    
- هایلایت کردن اطلاعات مرتبط با موضوع فعلی
    

مثال:

```
<h1>Search Results</h1>

<p>
    HTML is used to create the structure of web pages.
</p>

<p>
    CSS is used to <mark>style</mark> web pages.
</p>

<p>
    JavaScript adds interactivity to web pages.
</p>
```

در این مثال کلمه `style` به‌عنوان عبارت مرتبط با موضوع برجسته شده است.

### **8.2. تغییر ظاهر mark با CSS**

ظاهر پیش‌فرض `mark` را می‌توانیم با CSS تغییر دهیم.

```
<p>
    Learn <mark style="background-color: lightblue; color: darkblue;">
        HTML
    </mark>
    and CSS.
</p>
```

نکته: `mark` برای برجسته کردن محتوای مرتبط با موضوع یا فعالیت فعلی است. برای نشان دادن اهمیت ذاتی یک متن، معمولاً `strong` انتخاب مناسب‌تری است.

## **9. Deleted Text - عنصر del**

عنصر `<del>` برای مشخص کردن متنی استفاده می‌شود که از سند حذف شده است.

Syntax:

```
<del>Deleted Text</del>
```

مرورگر معمولاً روی متن داخل این عنصر یک خط افقی ایجاد می‌کند (Strikethrough).

مثال:

```
<p>
    My favorite color is <del>blue</del> red.
</p>
```

در این مثال:

- کلمه `blue` به‌عنوان متن حذف‌شده مشخص شده است.
    
- کلمه `red` جایگزین آن شده است.
    

### **9.1. کاربردهای عنصر del**

- نمایش تغییرات یک سند
    
- مشخص کردن اطلاعات حذف‌شده
    
- نمایش قیمت قبلی محصولات
    
- نمایش اصلاحات متنی
    

مثال:

```
<p>
    Old Price:
    <del>$100</del>
</p>

<p>
    New Price: $75
</p>
```

### **9.2. Attributeهای مهم del**

عنصر `del` می‌تواند از Attributeهای زیر استفاده کند:

|Attribute|کاربرد|
|---|---|
|`cite`|آدرس منبعی که دلیل تغییر را توضیح می‌دهد|
|`datetime`|زمان انجام حذف|

مثال:

```
<p>
    The meeting is scheduled for
    <del datetime="2026-12-19">Monday</del>
    Tuesday.
</p>
```

نکته: مقدار `datetime` برای ثبت زمان تغییر استفاده می‌شود و معمولاً به‌صورت مستقیم در صفحه نمایش داده نمی‌شود.

## **10. Inserted Text - عنصر ins**

عنصر `<ins>` برای مشخص کردن متنی استفاده می‌شود که به سند اضافه شده است.

Syntax:

```
<ins>Inserted Text</ins>
```

مرورگر معمولاً متن داخل این عنصر را زیرخط‌دار (Underline) نمایش می‌دهد.

مثال:

```
<p>
    My favorite color is
    <del>blue</del>
    <ins>red</ins>.
</p>
```

در این مثال:

- `blue` حذف شده است.
    
- `red` به متن اضافه شده است.
    

### **10.1. کاربردهای عنصر ins**

- نمایش تغییرات یک سند
    
- مشخص کردن متن اضافه‌شده
    
- نمایش اصلاحات
    
- مقایسه نسخه‌های مختلف محتوا
    

مثال:

```
<h2>Project Requirements</h2>

<ul>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>
        <ins>Learn JavaScript</ins>
    </li>
</ul>
```

### **10.2. Attributeهای مهم ins**

مانند `del`، عنصر `ins` نیز می‌تواند از Attributeهای زیر استفاده کند:

|Attribute|کاربرد|
|---|---|
|`cite`|آدرس منبع توضیح‌دهنده تغییر|
|`datetime`|زمان اضافه شدن متن|

مثال:

```
<p>
    The project deadline is
    <ins datetime="2026-12-20">Friday</ins>.
</p>
```

### **10.3. تفاوت del و ins**

|ویژگی|`<del>`|`<ins>`|
|---|---|---|
|مفهوم|متن حذف‌شده|متن اضافه‌شده|
|نمایش پیش‌فرض|خط‌خورده|زیرخط‌دار|
|کاربرد|ثبت حذف محتوا|ثبت اضافه شدن محتوا|
|Attributeهای مهم|`cite`, `datetime`|`cite`, `datetime`|

**نکته:** این دو عنصر برای نمایش تغییرات معنایی سند مناسب هستند. اگر فقط قصد دارید یک متن را خط‌خورده یا زیرخط‌دار کنید، می‌توانید از CSS استفاده کنید.

## **11. Subscript Text - عنصر sub**

عنصر `<sub>` برای نمایش متن به‌صورت زیرنویس (Subscript) استفاده می‌شود.

متن زیرنویس معمولاً کمی پایین‌تر از خط پایه متن اصلی نمایش داده می‌شود و اندازه آن نیز کوچک‌تر است.

Syntax:

```
<sub>Subscript Text</sub>
```

مثال:

```
<p>
    H<sub>2</sub>O
</p>
```

خروجی مفهومی:

H₂O

### **11.1. کاربردهای عنصر sub**

- فرمول‌های شیمیایی
    
- نمادگذاری‌های ریاضی
    
- برخی شماره‌گذاری‌های تخصصی
    
- نمایش شاخص‌های پایین‌نویس
    

مثال‌های بیشتر:

```
<p>
    Carbon Dioxide: CO<sub>2</sub>
</p>

<p>
    Sulfuric Acid: H<sub>2</sub>SO<sub>4</sub>
</p>

<p>
    Mathematical Expression: a<sub>1</sub>
</p>
```

### **11.2. نکته مهم**

عنصر `sub` برای نمایش واقعی متن زیرنویس استفاده می‌شود، نه صرفاً کوچک کردن متن یا انتقال آن به پایین.

## **12. Superscript Text - عنصر sup**

عنصر `<sup>` برای نمایش متن به‌صورت بالانویس (Superscript) استفاده می‌شود.

متن بالانویس معمولاً کمی بالاتر از خط پایه متن اصلی نمایش داده می‌شود و اندازه آن کوچک‌تر است.

Syntax:

```
<sup>Superscript Text</sup>
```

مثال:

```
<p>
    x<sup>2</sup>
</p>
```

خروجی مفهومی:

x²

### **12.1. کاربردهای عنصر sup**

- توان‌های ریاضی
    
- شماره‌گذاری پاورقی‌ها
    
- نمادگذاری‌های علمی
    
- نمایش برخی واحدها و عبارت‌های تخصصی
    

مثال:

```
<p>
    2<sup>3</sup> = 8
</p>

<p>
    Area = x<sup>2</sup>
</p>

<p>
    This is a reference<sup>1</sup>.
</p>
```

### **12.2. تفاوت sub و sup**

|ویژگی|`<sub>`|`<sup>`|
|---|---|---|
|نام|Subscript|Superscript|
|موقعیت|پایین‌تر از خط پایه|بالاتر از خط پایه|
|کاربرد|فرمول‌های شیمیایی|توان‌های ریاضی|
|مثال|H₂O|x²|

## **13. مثال جامع HTML Text Formatting**

در این مثال تمام عناصر اصلی Formatting را در یک صفحه HTML استفاده می‌کنیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Text Formatting</title>
</head>
<body>

    <h1>HTML Text Formatting</h1>

    <h2>Bold and Important</h2>

    <p>
        This is <b>bold text</b>.
    </p>

    <p>
        This is <strong>important text</strong>.
    </p>

    <h2>Italic and Emphasis</h2>

    <p>
        This is <i>italic text</i>.
    </p>

    <p>
        This is <em>emphasized text</em>.
    </p>

    <h2>Other Formatting</h2>

    <p>
        This is <small>smaller text</small>.
    </p>

    <p>
        This is <mark>highlighted text</mark>.
    </p>

    <p>
        This is <del>deleted text</del>.
    </p>

    <p>
        This is <ins>inserted text</ins>.
    </p>

    <h2>Subscript and Superscript</h2>

    <p>
        Water: H<sub>2</sub>O
    </p>

    <p>
        Square: x<sup>2</sup>
    </p>

</body>
</html>
```

## **14. Common Mistakes**

### **14.1. اشتباه گرفتن b و strong**

اشتباه مفهومی:

```
<p>
    <b>Warning:</b>
    Never share your password.
</p>
```

اگر هدف مشخص کردن اهمیت معنایی Warning باشد، بهتر است از `strong` استفاده کنیم.

روش مناسب:

```
<p>
    <strong>Warning:</strong>
    Never share your password.
</p>
```

### **14.2. اشتباه گرفتن i و em**

اشتباه مفهومی:

```
<p>
    You should <i>always</i> save your work.
</p>
```

اگر هدف تأکید روی کلمه `always` باشد، بهتر است از `em` استفاده کنیم.

روش مناسب:

```
<p>
    You should <em>always</em> save your work.
</p>
```

### **14.3. استفاده از b یا i صرفاً برای طراحی**

اگر فقط قصد تغییر ظاهر متن را داریم، استفاده از CSS انتخاب مناسب‌تری است.

روش پیشنهادی:

```
<p style="font-weight: bold;">
    Styled Text
</p>

<p style="font-style: italic;">
    Styled Text
</p>
```

### **14.4. استفاده نادرست از mark**

`mark` برای برجسته کردن محتوای مرتبط با موضوع فعلی استفاده می‌شود، نه برای نشان دادن هر نوع اهمیت.

اشتباه مفهومی:

```
<p>
    <mark>Warning:</mark>
    Never share your password.
</p>
```

اگر هدف نشان دادن اهمیت هشدار است، روش مناسب‌تر:

```
<p>
    <strong>Warning:</strong>
    Never share your password.
</p>
```

### **14.5. اشتباه در استفاده از sub و sup**

اشتباه:

```
<p>
    H<sup>2</sup>O
</p>
```

برای فرمول شیمیایی آب باید از `sub` استفاده کنیم.

صحیح:

```
<p>
    H<sub>2</sub>O
</p>
```

### **14.6. استفاده نادرست از del و ins**

اشتباه:

```
<p>
    My name is <del>John</del>.
</p>
```

اگر متن جدیدی جایگزین متن حذف‌شده شده است، بهتر است هر دو تغییر را مشخص کنیم.

صحیح:

```
<p>
    My name is
    <del>John</del>
    <ins>David</ins>.
</p>
```

### **14.7. استفاده از عناصر Formatting به‌جای ساختار مناسب**

اشتباه:

```
<p>
    <b>My Main Heading</b>
</p>
```

اگر متن عنوان اصلی صفحه است، بهتر است از Heading واقعی استفاده کنیم.

صحیح:

```
<h1>My Main Heading</h1>
```

نکته: عناصر Formatting نباید جایگزین عناصر ساختاری HTML شوند.

## **15. Beyond the Source**

### **15.1. تفاوت Semantic HTML و Presentational HTML**

یکی از مفاهیم مهم در HTML، تفاوت بین ساختار معنایی و ظاهر بصری است.

**Presentational HTML** بیشتر روی نحوه نمایش محتوا تمرکز دارد.

**Semantic HTML** مشخص می‌کند که یک بخش از محتوا چه معنایی دارد.

مثال:

```
<b>Important Information</b>
```

این کد صرفاً متن را Bold می‌کند.

اما:

```
<strong>Important Information</strong>
```

علاوه بر نمایش معمولاً Bold، اهمیت معنایی متن را نیز مشخص می‌کند.

مزایای Semantic HTML:

- درک بهتر ساختار صفحه توسط مرورگرها
    
- بهبود Accessibility
    
- کمک به Screen Readerها
    
- خوانایی بهتر کد
    
- نگهداری ساده‌تر پروژه
    

### **15.2. تفاوت HTML Formatting و CSS Styling**

HTML Formatting برای مشخص کردن معنای بخش‌هایی از متن استفاده می‌شود.

CSS Styling برای کنترل ظاهر آن‌ها استفاده می‌شود.

مثال:

```
<p>
    This is <strong>important</strong> text.
</p>
```

در این مثال `strong` اهمیت معنایی را مشخص می‌کند.

اما:

```
<p>
    This is
    <span style="font-weight: bold;">
        important
    </span>
    text.
</p>
```

در این مثال فقط ظاهر متن ضخیم شده است و معنای خاصی به آن اضافه نشده است.

### **15.3. استفاده از CSS برای شبیه‌سازی Formatting**

بسیاری از ظاهرهای پیش‌فرض عناصر Formatting را می‌توانیم با CSS ایجاد کنیم.

**Bold:**

```
<p style="font-weight: bold;">
    Bold Text
</p>
```

**Italic:**

```
<p style="font-style: italic;">
    Italic Text
</p>
```

**Underline:**

```
<p style="text-decoration: underline;">
    Underlined Text
</p>
```

**Strikethrough:**

```
<p style="text-decoration: line-through;">
    Deleted-Looking Text
</p>
```

**Highlight:**

```
<p style="background-color: yellow;">
    Highlighted Text
</p>
```

نکته مهم: CSS می‌تواند ظاهر مشابهی ایجاد کند، اما به‌تنهایی معنای Semantic عناصر HTML را منتقل نمی‌کند.

### **15.4. تفاوت strong و b از دید Accessibility**

Screen Readerها می‌توانند ساختار معنایی HTML را تشخیص دهند.

برای مثال:

```
<p>
    <strong>Important:</strong>
    Your account will expire soon.
</p>
```

عنصر `strong` اطلاعات اهمیت متن را در اختیار فناوری‌های کمکی قرار می‌دهد.

اما:

```
<p>
    <b>Important:</b>
    Your account will expire soon.
</p>
```

صرفاً متن را از نظر بصری برجسته می‌کند.

نکته: نحوه اعلام این تفاوت به کاربر به Screen Reader و تنظیمات آن وابسته است و نباید فرض کنیم تمام Screen Readerها دقیقاً یکسان عمل می‌کنند.

### **15.5. استفاده از span برای Formatting سفارشی**

عنصر `<span>` یک عنصر عمومی Inline است که برای گروه‌بندی بخش کوچکی از متن استفاده می‌شود.

به‌تنهایی معنای خاصی ندارد.

مثال:

```
<p>
    My name is
    <span style="color: blue; font-weight: bold;">
        Alex
    </span>.
</p>
```

در این مثال:

- `span` بخشی از متن را جدا کرده است.
    
- CSS رنگ و ضخامت آن را تغییر داده است.
    
- `span` به‌تنهایی اهمیت معنایی خاصی به متن اضافه نکرده است.
    

### **15.6. ترکیب چند عنصر Formatting**

می‌توانیم چند عنصر Formatting را با یکدیگر ترکیب کنیم.

مثال:

```
<p>
    <strong>
        <em>Important Notice:</em>
    </strong>
    Please read the instructions carefully.
</p>
```

در این مثال:

- `strong` اهمیت متن را مشخص می‌کند.
    
- `em` روی عبارت تأکید ایجاد می‌کند.
    

مثال دیگر:

```
<p>
    The chemical formula of water is
    H<sub>2</sub>O.
</p>

<p>
    The mathematical expression is
    x<sup>2</sup> + y<sup>2</sup>.
</p>
```

### **15.7. Global Attributes و Formatting Elements**

عناصر Formatting نیز می‌توانند از Global Attributes استفاده کنند.

برای مثال:

```
<p>
    This is
    <strong id="important-text" class="highlight">
        important
    </strong>
    information.
</p>
```

در این مثال:

- `id` شناسه عنصر است.
    
- `class` برای گروه‌بندی و Style دادن به عنصر استفاده می‌شود.
    

این Attributeها روی معنای اصلی `strong` تأثیر نمی‌گذارند.

## **16. Glossary**

|اصطلاح|معنی|
|---|---|
|Text Formatting|قالب‌بندی متن|
|Bold|متن ضخیم|
|Italic|متن مورب|
|Emphasis|تأکید|
|Important Text|متن مهم|
|Highlight|برجسته‌سازی|
|Subscript|زیرنویس|
|Superscript|بالانویس|
|Deleted Text|متن حذف‌شده|
|Inserted Text|متن اضافه‌شده|
|Strikethrough|خط‌خورده|
|Underline|زیرخط‌دار|
|Semantic HTML|HTML معنایی|
|Presentational HTML|HTML با تمرکز بر ظاهر|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|Inline Element|عنصر درون‌خطی|
|Global Attribute|ویژگی عمومی HTML|
|CSS Styling|استایل‌دهی با CSS|

## **17. Exercises**

### **Exercise 1 - Bold Text**

یک Paragraph ایجاد کنید که در آن کلمه `HTML` با استفاده از عنصر `b` به‌صورت Bold نمایش داده شود.

### **Exercise 2 - Important Text**

یک پیام هشدار ایجاد کنید که عبارت `Warning` با استفاده از عنصر `strong` مشخص شده باشد.

### **Exercise 3 - Italic Text**

یک جمله ایجاد کنید که در آن نام یک اصطلاح تخصصی مانند `Frontend` با استفاده از عنصر `i` نمایش داده شود.

### **Exercise 4 - Emphasized Text**

جمله زیر را با استفاده از عنصر `em` اصلاح کنید:

```
You should always save your work.
```

کلمه `always` باید تأکید معنایی داشته باشد.

### **Exercise 5 - Small Text**

یک بخش Copyright ایجاد کنید که متن اصلی با اندازه عادی و اطلاعات Copyright با عنصر `small` نمایش داده شود.

### **Exercise 6 - Highlight Text**

یک جمله درباره یادگیری HTML بنویسید و کلمه `HTML` را با استفاده از `mark` هایلایت کنید.

### **Exercise 7 - Deleted and Inserted Text**

جمله زیر را اصلاح کنید:

```
My favorite programming language is Java.
```

فرض کنید زبان انتخابی شما Python است. کلمه Java را حذف‌شده و Python را اضافه‌شده نمایش دهید.

### **Exercise 8 - Subscript**

فرمول‌های شیمیایی زیر را با استفاده از عنصر `sub` بنویسید:

- H2O
    
- CO2
    
- H2SO4
    

### **Exercise 9 - Superscript**

عبارت‌های ریاضی زیر را با استفاده از عنصر `sup` بنویسید:

- x2
    
- 23
    
- a2 + b2
    

### **Exercise 10 - Combined Formatting**

یک صفحه HTML بسازید که شامل موارد زیر باشد:

- یک Heading اصلی
    
- یک Paragraph با متن Bold
    
- یک Paragraph با متن Important
    
- یک Paragraph با متن Italic
    
- یک Paragraph با متن Emphasized
    
- یک متن Highlight شده
    
- یک متن حذف‌شده و جایگزین‌شده
    
- یک فرمول شیمیایی
    
- یک عبارت ریاضی
    

## **18. Exercise Answers**

### **Answer 1**

```
<p>
    Learn <b>HTML</b> to create web pages.
</p>
```

### **Answer 2**

```
<p>
    <strong>Warning:</strong>
    Never share your password.
</p>
```

### **Answer 3**

```
<p>
    <i>Frontend</i> development focuses on the user interface.
</p>
```

### **Answer 4**

```
<p>
    You should <em>always</em> save your work.
</p>
```

### **Answer 5**

```
<footer>
    <p>
        My Website
        <small>Copyright © 2026 All Rights Reserved.</small>
    </p>
</footer>
```

### **Answer 6**

```
<p>
    <mark>HTML</mark> is used to structure web pages.
</p>
```

### **Answer 7**

```
<p>
    My favorite programming language is
    <del>Java</del>
    <ins>Python</ins>.
</p>
```

### **Answer 8**

```
<p>
    H<sub>2</sub>O
</p>

<p>
    CO<sub>2</sub>
</p>

<p>
    H<sub>2</sub>SO<sub>4</sub>
</p>
```

### **Answer 9**

```
<p>
    x<sup>2</sup>
</p>

<p>
    2<sup>3</sup>
</p>

<p>
    a<sup>2</sup> + b<sup>2</sup>
</p>
```

### **Answer 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML Formatting</title>
</head>
<body>

    <h1>HTML Text Formatting</h1>

    <h2>Bold and Important</h2>

    <p>
        This is <b>bold text</b>.
    </p>

    <p>
        <strong>This is important information.</strong>
    </p>

    <h2>Italic and Emphasis</h2>

    <p>
        This is <i>italic text</i>.
    </p>

    <p>
        This is <em>emphasized text</em>.
    </p>

    <h2>Other Formatting</h2>

    <p>
        This is <small>smaller text</small>.
    </p>

    <p>
        This is <mark>highlighted text</mark>.
    </p>

    <p>
        My favorite language is
        <del>Java</del>
        <ins>Python</ins>.
    </p>

    <h2>Subscript and Superscript</h2>

    <p>
        Water: H<sub>2</sub>O
    </p>

    <p>
        Square: x<sup>2</sup>
    </p>

</body>
</html>
```

## **19. Mini Project - Article Formatting**

یک مقاله آموزشی درباره HTML ایجاد کنید و از عناصر مختلف Text Formatting برای نمایش بهتر محتوا استفاده کنید.

**الزامات پروژه:**

1. یک فایل `index.html` ایجاد کنید.
    
2. یک Heading اصلی برای مقاله بنویسید.
    
3. یک Paragraph برای معرفی موضوع مقاله ایجاد کنید.
    
4. حداقل 2 اصطلاح تخصصی را با `b` یا `i` مشخص کنید.
    
5. حداقل 2 نکته مهم را با `strong` نمایش دهید.
    
6. از `em` برای تأکید روی یک عبارت استفاده کنید.
    
7. یک کلمه کلیدی را با `mark` هایلایت کنید.
    
8. یک متن کوچک برای توضیحات جانبی با `small` ایجاد کنید.
    
9. یک تغییر متنی با `del` و `ins` نمایش دهید.
    
10. یک فرمول شیمیایی با `sub` ایجاد کنید.
    
11. یک عبارت ریاضی با `sup` ایجاد کنید.
    
12. ساختار HTML را به‌صورت استاندارد رعایت کنید.
    

**محدودیت:** از JavaScript استفاده نکنید. تمرکز پروژه روی ساختار HTML و Text Formatting باشد.

## **20. Interview & Review Questions**

1. HTML Text Formatting چیست؟
    
2. چه تفاوتی بین HTML Formatting و CSS Styling وجود دارد؟
    
3. عنصر `b` چه کاربردی دارد؟
    
4. تفاوت `b` و `strong` چیست؟
    
5. عنصر `i` چه کاربردی دارد؟
    
6. تفاوت `i` و `em` چیست؟
    
7. چرا استفاده از `strong` برای هشدارها مناسب است؟
    
8. عنصر `small` چه کاربردی دارد؟
    
9. تفاوت `mark` و `strong` چیست؟
    
10. عنصر `del` چه مفهومی دارد؟
    
11. عنصر `ins` چه مفهومی دارد؟
    
12. چه Attributeهایی برای `del` و `ins` کاربرد دارند؟
    
13. تفاوت `sub` و `sup` چیست؟
    
14. برای نمایش فرمول شیمیایی آب از چه عناصری استفاده می‌کنیم؟
    
15. برای نمایش توان دوم یک عدد از چه عنصری استفاده می‌کنیم؟
    
16. Semantic HTML چیست؟
    
17. چرا Semantic HTML برای Accessibility اهمیت دارد؟
    
18. Screen Reader چیست؟
    
19. آیا CSS می‌تواند ظاهر عناصر Formatting را شبیه‌سازی کند؟
    
20. آیا CSS به‌تنهایی می‌تواند معنای Semantic عناصر HTML را منتقل کند؟
    

## **21. Summary**

در این فصل با عناصر مختلف HTML برای قالب‌بندی متن آشنا شدیم.

مهم‌ترین نکات:

- `<b>` برای نمایش متن به‌صورت Bold استفاده می‌شود.
    
- `<strong>` برای مشخص کردن اهمیت معنایی متن استفاده می‌شود.
    
- `<i>` برای نمایش متن با لحن یا حالت متفاوت استفاده می‌شود.
    
- `<em>` برای تأکید معنایی روی متن استفاده می‌شود.
    
- `<small>` برای نمایش متن کوچک‌تر استفاده می‌شود.
    
- `<mark>` برای هایلایت کردن متن استفاده می‌شود.
    
- `<del>` برای مشخص کردن متن حذف‌شده استفاده می‌شود.
    
- `<ins>` برای مشخص کردن متن اضافه‌شده استفاده می‌شود.
    
- `<sub>` برای نمایش متن به‌صورت زیرنویس استفاده می‌شود.
    
- `<sup>` برای نمایش متن به‌صورت بالانویس استفاده می‌شود.
    

**نکته مهم:** در HTML مدرن، انتخاب عنصر مناسب باید براساس معنای محتوا باشد، نه صرفاً ظاهر پیش‌فرض آن. برای کنترل ظاهر از CSS استفاده می‌کنیم و برای مشخص کردن مفهوم محتوا از عناصر Semantic HTML کمک می‌گیریم.

**پایان فصل 9 - HTML Text Formatting**