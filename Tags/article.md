# **تگ** `<article>` **در HTML**

## **1. معرفی تگ** `<article>`

تگ `<article>` برای مشخص کردن یک محتوای مستقل و خودکفا (Self-contained Content) در صفحه وب استفاده می‌شود.

محتوای داخل این تگ باید به‌اندازه‌ای مستقل باشد که بتوان آن را جداگانه منتشر کرد یا در بخش دیگری از وب‌سایت مورد استفاده قرار داد.

موارد استفاده:

- مقالات وبلاگ
    
- اخبار و گزارش‌ها
    
- پست‌های انجمن‌ها
    
- نظرات کاربران
    
- مطالب آموزشی مستقل
    
- کارت‌های محتوایی مستقل
    

نکته: هر `<article>` معمولاً دارای عنوان مخصوص به خود است و می‌تواند شامل سربرگ، بخش‌های موضوعی و اطلاعات نویسنده باشد.

## **2. ساختار و Syntax**

```
<article>
  <h2>Introduction to HTML</h2>
  <p>
    HTML is the standard markup language for creating web pages.
  </p>
</article>
```

در این مثال، یک مقاله مستقل با عنوان و محتوای مرتبط ایجاد شده است.

## **3. کاربردهای تگ** `<article>`

### **3.1 نمایش مقالات وبلاگ**

یکی از رایج‌ترین کاربردهای `<article>` نمایش پست‌های مستقل وبلاگ است.

```
<article>
  <header>
    <h2>Learning CSS</h2>
    <p>Published on December 31, 2026</p>
  </header>
  <p>
    CSS is used to style and layout web pages.
  </p>
  <footer>
    <p>Author: John</p>
  </footer>
</article>
```

در این مثال:

- `<header>` عنوان و اطلاعات ابتدایی مقاله را مشخص می‌کند.
    
- `<footer>` اطلاعات تکمیلی مقاله را نمایش می‌دهد.
    
- `<article>` تمام محتوای مستقل مقاله را در بر می‌گیرد.
    

### **3.2 نمایش چند مقاله در یک صفحه**

می‌توان چندین `<article>` را در یک صفحه قرار داد؛ برای مثال، در صفحه اصلی یک وبلاگ.

```
<main>
  <h1>Latest Articles</h1>
  <article>
    <h2>Introduction to HTML</h2>
    <p>Learn the basics of HTML.</p>
  </article>
  <article>
    <h2>Introduction to CSS</h2>
    <p>Learn how to style web pages.</p>
  </article>
  <article>
    <h2>Introduction to JavaScript</h2>
    <p>Learn how to add interactivity to websites.</p>
  </article>
</main>
```

هر مقاله در این مثال یک محتوای مستقل محسوب می‌شود.

### **3.3 استفاده از** `<article>` **داخل** `<article>`

در صورت نیاز می‌توان یک `<article>` را داخل مقاله دیگری قرار داد؛ مثلاً برای نمایش نظرات مرتبط با یک مقاله.

```
<article>
  <h2>Introduction to HTML</h2>
  <p>HTML is used to structure web pages.</p>
  <section>
    <h3>Comments</h3>
    <article>
      <h4>John's Comment</h4>
      <p>Great introduction to HTML!</p>
    </article>
    <article>
      <h4>Sarah's Comment</h4>
      <p>This article was very helpful.</p>
    </article>
  </section>
</article>
```

در این مثال، نظرات به‌صورت محتوای مستقل و مرتبط با مقاله اصلی مشخص شده‌اند.

## **4. ویژگی‌های تگ** `<article>`

تگ `<article>` ویژگی اختصاصی ندارد، اما از ویژگی‌های عمومی HTML پشتیبانی می‌کند.

ویژگی‌های قابل استفاده:

- `id`: تعیین شناسه منحصربه‌فرد
    
- `class`: اختصاص یک یا چند کلاس CSS
    
- `style`: اعمال CSS به‌صورت مستقیم
    
- `title`: ارائه توضیحات تکمیلی
    
- ویژگی‌های عمومی و رویدادی HTML
    

## **5. ویژگی‌های CSS مرتبط با** `<article>`

تگ `<article>` به‌صورت پیش‌فرض یک عنصر Block است.

برای طراحی و نمایش مقالات می‌توان از ویژگی‌های مختلف CSS استفاده کرد.

ویژگی‌های پرکاربرد:

- `width`: تعیین عرض مقاله
    
- `max-width`: تعیین حداکثر عرض
    
- `margin`: تعیین فاصله خارجی
    
- `padding`: ایجاد فاصله داخلی
    
- `background-color`: تعیین رنگ پس‌زمینه
    
- `border`: ایجاد حاشیه
    
- `box-shadow`: ایجاد سایه
    

مثال:

```
<article class="blog-post">
  <h2>Introduction to HTML</h2>
  <p>HTML is the standard markup language for web pages.</p>
</article>
```

```
.blog-post {
  max-width: 700px;
  margin: 20px auto;
  padding: 25px;
  background-color: #f5f5f5;
  border: 1px solid #ddd;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}
```

## **6. تفاوت** `<article>` **و** `<section>`

هر دو تگ برای سازمان‌دهی محتوای صفحه استفاده می‌شوند، اما هدف متفاوتی دارند.

|ویژگی|`<article>`|`<section>`|
|---|---|---|
|کاربرد|نمایش محتوای مستقل|گروه‌بندی محتوای مرتبط|
|استقلال محتوا|معمولاً مستقل و خودکفا|لزوماً مستقل نیست|
|قابلیت انتشار جداگانه|معمولاً دارد|معمولاً ندارد|
|مثال|یک مقاله وبلاگ|بخش نظرات یا معرفی مقاله|
|عنوان|معمولاً دارد|معمولاً دارد|

## **7. نکات مهم درباره** `<article>`

- تگ `<article>` یک عنصر معنایی (Semantic Element) است.
    
- برای نمایش محتوای مستقل و خودکفا استفاده می‌شود.
    
- استفاده از چندین `<article>` در یک صفحه مجاز است.
    
- هر `<article>` می‌تواند شامل `<header>` و `<footer>` مخصوص به خود باشد.
    
- می‌توان از `<article>` داخل `<article>` استفاده کرد.
    
- محتوای داخل `<article>` باید به‌اندازه کافی مستقل باشد تا بتوان آن را جداگانه منتشر یا توزیع کرد.
    
- برای محتوای مرتبطی که به‌تنهایی استقلال کافی ندارد، معمولاً `<section>` مناسب‌تر است.
    
- تگ `<article>` به‌تنهایی ظاهر خاصی ایجاد نمی‌کند و طراحی آن با CSS انجام می‌شود.

---