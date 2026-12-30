# **تگ** `<aside>` **در HTML**

## **1. معرفی تگ** `<aside>`

تگ `<aside>` برای مشخص کردن محتوایی استفاده می‌شود که به‌صورت غیرمستقیم با محتوای اصلی صفحه یا یک بخش از آن ارتباط دارد.

این تگ معمولاً برای نمایش اطلاعات جانبی، توضیحات تکمیلی یا محتوای مرتبط استفاده می‌شود.

موارد استفاده:

- نوار کناری (Sidebar)
    
- مطالب مرتبط با مقاله
    
- بیوگرافی نویسنده
    
- تبلیغات
    
- لینک‌های پیشنهادی
    
- توضیحات تکمیلی درباره محتوای اصلی
    

نکته: محتوای داخل `<aside>` باید با محتوای اطراف خود ارتباط داشته باشد، اما نباید بخش اصلی و ضروری آن محتوا باشد.

## **2. ساختار و Syntax**

```
<aside>
  <h2>Related Articles</h2>
  <ul>
    <li><a href="/html">Learn HTML</a></li>
    <li><a href="/css">Learn CSS</a></li>
    <li><a href="/javascript">Learn JavaScript</a></li>
  </ul>
</aside>
```

در این مثال، یک بخش جانبی برای نمایش مقالات مرتبط ایجاد شده است.

## **3. کاربردهای تگ** `<aside>`

### **3.1 ایجاد نوار کناری (Sidebar)**

یکی از رایج‌ترین کاربردهای `<aside>` ایجاد نوار کناری برای نمایش محتوای جانبی صفحه است.

```
<main>
  <article>
    <h1>Introduction to HTML</h1>
    <p>
      HTML is the standard markup language for creating web pages.
    </p>
  </article>
  <aside>
    <h2>Related Topics</h2>
    <ul>
      <li><a href="/html-elements">HTML Elements</a></li>
      <li><a href="/html-attributes">HTML Attributes</a></li>
    </ul>
  </aside>
</main>
```

### **3.2 نمایش اطلاعات جانبی یک مقاله**

می‌توان از `<aside>` داخل یک مقاله برای نمایش اطلاعات تکمیلی مرتبط با آن استفاده کرد.

```
<article>
  <h1>What is HTML?</h1>
  <p>
    HTML stands for HyperText Markup Language.
  </p>
  <aside>
    <h2>Did You Know?</h2>
    <p>
      HTML was first introduced in the early 1990s.
    </p>
  </aside>
</article>
```

در این مثال، بخش جانبی یک توضیح تکمیلی درباره موضوع مقاله ارائه می‌دهد.

### **3.3 نمایش اطلاعات نویسنده**

```
<article>
  <h1>Learning CSS</h1>
  <p>CSS is used to style web pages.</p>
  <aside>
    <h2>About the Author</h2>
    <p>John is a web developer and technical writer.</p>
  </aside>
</article>
```

## **4. ویژگی‌های تگ** `<aside>`

تگ `<aside>` ویژگی اختصاصی ندارد، اما از ویژگی‌های عمومی HTML پشتیبانی می‌کند.

ویژگی‌های قابل استفاده:

- `id`: تعیین شناسه منحصربه‌فرد
    
- `class`: اختصاص یک یا چند کلاس CSS
    
- `style`: اعمال CSS به‌صورت مستقیم
    
- `title`: ارائه توضیحات تکمیلی
    
- ویژگی‌های عمومی و رویدادی HTML
    

## **5. ویژگی‌های CSS مرتبط با** `<aside>`

تگ `<aside>` به‌صورت پیش‌فرض یک عنصر Block است.

برای طراحی بخش‌های جانبی می‌توان از ویژگی‌های مختلف CSS استفاده کرد.

ویژگی‌های پرکاربرد:

- `width`: تعیین عرض بخش جانبی
    
- `padding`: ایجاد فاصله داخلی
    
- `margin`: تعیین فاصله خارجی
    
- `background-color`: تعیین رنگ پس‌زمینه
    
- `border`: ایجاد حاشیه
    
- `position`: تعیین موقعیت عنصر
    
- `float`: شناور کردن عنصر در کنار محتوا
    

مثال:

```
<div class="layout">
  <main>
    <h1>Web Development</h1>
    <p>Learn the fundamentals of web development.</p>
  </main>
  <aside class="sidebar">
    <h2>Related Topics</h2>
    <p>HTML, CSS, and JavaScript</p>
  </aside>
</div>
```

```
.layout {
  display: flex;
  gap: 20px;
}
main {
  flex: 3;
}
.sidebar {
  flex: 1;
  padding: 20px;
  background-color: #f5f5f5;
  border: 1px solid #ddd;
}
```

## **6. تفاوت** `<aside>` **و** `<section>`

هر دو تگ برای گروه‌بندی محتوا استفاده می‌شوند، اما هدف معنایی متفاوتی دارند.

|ویژگی|`<aside>`|`<section>`|
|---|---|---|
|کاربرد|نمایش محتوای جانبی|گروه‌بندی محتوای موضوعی|
|ارتباط با محتوای اصلی|ارتباط غیرمستقیم|ارتباط مستقیم و موضوعی|
|استقلال معنایی|محتوای مکمل و جانبی|یک بخش موضوعی از محتوا|
|مثال|مطالب مرتبط و بیوگرافی نویسنده|بخش معرفی یا ویژگی‌های محصول|

## **7. نکات مهم درباره** `<aside>`

- تگ `<aside>` یک عنصر معنایی (Semantic Element) است.
    
- برای نمایش محتوای جانبی و مرتبط با محتوای اصلی استفاده می‌شود.
    
- می‌توان از آن در سطح صفحه یا داخل عناصری مانند `<article>` استفاده کرد.
    
- محتوای `<aside>` نباید صرفاً به دلیل قرار گرفتن در ستون کناری انتخاب شود؛ بلکه باید از نظر معنایی جانبی باشد.
    
- استفاده از چندین `<aside>` در یک صفحه مجاز است.
    
- این تگ به‌صورت پیش‌فرض ظاهر یا موقعیت Sidebar ایجاد نمی‌کند؛ طراحی و جایگاه آن با CSS تعیین می‌شود.
    
- اگر محتوایی بخشی ضروری و اصلی از مقاله باشد، بهتر است به‌جای `<aside>` در ساختار اصلی مقاله قرار بگیرد.

---