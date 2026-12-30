# **تگ** `<footer>` **در HTML**

## **1. معرفی تگ** `<footer>`

تگ `<footer>` برای مشخص کردن بخش پایانی یا پابرگ (Footer) یک صفحه یا یک بخش مستقل از محتوا استفاده می‌شود.

این تگ معمولاً شامل اطلاعات تکمیلی، اطلاعات مالکیت محتوا یا لینک‌های مرتبط است.

موارد استفاده:

- اطلاعات کپی‌رایت (Copyright)
    
- اطلاعات تماس
    
- نام نویسنده یا مالک محتوا
    
- لینک‌های مرتبط و کاربردی
    
- لینک‌های قوانین و حریم خصوصی
    
- اطلاعات تکمیلی یک مقاله
    

نکته: تگ `<footer>` می‌تواند برای کل صفحه یا برای بخش‌هایی مانند `<article>` و `<section>` استفاده شود.

## **2. ساختار و Syntax**

```
<footer>
  <p>Copyright © 2026 My Website</p>
  <a href="/contact">Contact Us</a>
</footer>
```

در این مثال، `<footer>` بخش پایانی صفحه را مشخص می‌کند و اطلاعات کپی‌رایت و لینک تماس را در بر می‌گیرد.

## **3. کاربردهای تگ** `<footer>`

### **3.1 ایجاد پابرگ اصلی صفحه**

یکی از رایج‌ترین کاربردهای `<footer>` ایجاد بخش پایانی وب‌سایت است.

```
<body>
  <main>
    <h1>Welcome to My Website</h1>
    <p>This is the main content of the website.</p>
  </main>
  <footer>
    <p>Copyright © 2026 My Website</p>
    <nav aria-label="Footer navigation">
      <a href="/about">About</a>
      <a href="/contact">Contact</a>
      <a href="/privacy">Privacy Policy</a>
    </nav>
  </footer>
</body>
```

### **3.2 استفاده در مقاله**

می‌توان از `<footer>` برای نمایش اطلاعات تکمیلی مربوط به یک مقاله استفاده کرد.

```
<article>
  <h2>Introduction to HTML</h2>
  <p>HTML is the standard markup language for creating web pages.</p>
  <footer>
    <p>Written by John</p>
    <p>Published on December 31, 2026</p>
  </footer>
</article>
```

در این مثال، اطلاعات نویسنده و تاریخ انتشار در پابرگ مقاله قرار گرفته‌اند.

### **3.3 استفاده در بخش‌های مختلف صفحه**

هر بخش مستقل می‌تواند پابرگ مخصوص به خود را داشته باشد.

```
<section>
  <h2>Our Services</h2>
  <p>We provide web development services.</p>
  <footer>
    <p>Learn more about our services.</p>
  </footer>
</section>
```

## **4. ویژگی‌های تگ** `<footer>`

تگ `<footer>` ویژگی اختصاصی ندارد، اما از ویژگی‌های عمومی HTML پشتیبانی می‌کند.

ویژگی‌های قابل استفاده:

- `id`: تعیین شناسه منحصربه‌فرد
    
- `class`: اختصاص یک یا چند کلاس CSS
    
- `style`: اعمال CSS به‌صورت مستقیم
    
- `title`: ارائه توضیحات تکمیلی
    
- ویژگی‌های عمومی و رویدادی HTML
    

## **5. ویژگی‌های CSS مرتبط با** `<footer>`

تگ `<footer>` به‌صورت پیش‌فرض یک عنصر Block است.

برای طراحی پابرگ می‌توان از ویژگی‌های مختلف CSS استفاده کرد.

ویژگی‌های پرکاربرد:

- `background-color`: تعیین رنگ پس‌زمینه
    
- `color`: تعیین رنگ متن
    
- `padding`: ایجاد فاصله داخلی
    
- `margin`: تعیین فاصله خارجی
    
- `text-align`: تنظیم تراز متن
    
- `display`: تعیین نوع نمایش عناصر داخلی
    
- `justify-content`: تنظیم موقعیت عناصر در Flexbox
    
- `gap`: تعیین فاصله بین عناصر
    

مثال:

```
<footer class="site-footer">
  <p>Copyright © 2026 My Website</p>
  <nav aria-label="Footer navigation">
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
  </nav>
</footer>
```

```
.site-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  padding: 25px;
  background-color: #2c3e50;
  color: white;
}
.site-footer a {
  color: white;
  text-decoration: none;
}
```

## **6. تفاوت** `<footer>` **و** `<header>`

هر دو تگ برای مشخص کردن بخش‌های معنایی یک صفحه یا محتوای مستقل استفاده می‌شوند، اما کاربرد متفاوتی دارند.

|ویژگی|`<header>`|`<footer>`|
|---|---|---|
|کاربرد|بخش ابتدایی محتوا|بخش پایانی محتوا|
|محل معمول|ابتدای صفحه یا یک بخش|انتهای صفحه یا یک بخش|
|محتوا|عنوان، توضیحات و محتوای مقدماتی|اطلاعات نویسنده، کپی‌رایت و لینک‌های تکمیلی|
|تعداد استفاده|چندین بار مجاز است|چندین بار مجاز است|

## **7. نکات مهم درباره** `<footer>`

- تگ `<footer>` یک عنصر معنایی (Semantic Element) است.
    
- برای مشخص کردن اطلاعات پایانی صفحه یا یک بخش مستقل استفاده می‌شود.
    
- استفاده از چندین `<footer>` در یک صفحه مجاز است.
    
- هر `<article>` یا `<section>` می‌تواند پابرگ مخصوص به خود را داشته باشد.
    
- تگ `<footer>` نباید داخل عناصر `<footer>`، `<header>` یا `<address>` دیگر قرار بگیرد.
    
- محتوای آن محدود به اطلاعات کپی‌رایت نیست و می‌تواند شامل اطلاعات نویسنده، لینک‌ها و اطلاعات تکمیلی باشد.
    
- این تگ به‌صورت خودکار در پایین صفحه قرار نمی‌گیرد؛ موقعیت ظاهری آن با CSS و ساختار صفحه تعیین می‌شود.
    
- برای ایجاد منوی لینک‌های پابرگ می‌توان از `<nav>` درون `<footer>` استفاده کرد.

---