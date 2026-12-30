# **تگ** `<nav>` **در HTML**

## **1. معرفی تگ** `<nav>`

تگ `<nav>` برای مشخص کردن بخشی از صفحه استفاده می‌شود که شامل لینک‌های ناوبری (Navigation Links) است.

این تگ به مرورگرها و فناوری‌های کمکی مانند Screen Reader کمک می‌کند تا بخش‌های اصلی ناوبری صفحه را شناسایی کنند.

موارد استفاده:

- منوی اصلی وب‌سایت
    
- منوی صفحات مختلف
    
- لینک‌های هدایت به بخش‌های مختلف یک صفحه
    
- منوی فهرست مطالب
    
- لینک‌های ناوبری در سربرگ یا پایین صفحه
    

نکته: لازم نیست تمام لینک‌های موجود در صفحه داخل `<nav>` قرار بگیرند؛ این تگ برای مجموعه لینک‌های ناوبری مهم و اصلی استفاده می‌شود.

## **2. ساختار و Syntax**

```
<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/services">Services</a>
  <a href="/contact">Contact</a>
</nav>
```

در این مثال، چهار لینک داخل یک بخش ناوبری قرار گرفته‌اند.

## **3. کاربردهای تگ** `<nav>`

### **3.1 ایجاد منوی اصلی وب‌سایت**

یکی از رایج‌ترین کاربردهای `<nav>` ساخت منوی اصلی وب‌سایت است.

```
<header>
  <h1>My Website</h1>
  <nav>
    <a href="/">Home</a>
    <a href="/products">Products</a>
    <a href="/about">About</a>
    <a href="/contact">Contact</a>
  </nav>
</header>
```

### **3.2 ایجاد فهرست مطالب**

می‌توان از `<nav>` برای ایجاد فهرستی از لینک‌های داخلی استفاده کرد که کاربر را به بخش‌های مختلف یک صفحه هدایت می‌کنند.

```
<nav>
  <h2>Table of Contents</h2>
  <ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#features">Features</a></li>
    <li><a href="#examples">Examples</a></li>
  </ul>
</nav>
```

در این مثال، لینک‌ها کاربر را به بخش‌هایی از همان صفحه هدایت می‌کنند.

### **3.3 استفاده از چندین بخش ناوبری**

یک صفحه می‌تواند چندین تگ `<nav>` داشته باشد؛ برای مثال، یک بخش برای منوی اصلی و بخش دیگر برای فهرست مطالب.

```
<header>
  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/blog">Blog</a>
    <a href="/contact">Contact</a>
  </nav>
</header>
<main>
  <nav aria-label="Article navigation">
    <a href="#introduction">Introduction</a>
    <a href="#conclusion">Conclusion</a>
  </nav>
</main>
```

## **4. ویژگی‌های تگ** `<nav>`

تگ `<nav>` ویژگی اختصاصی ندارد، اما از ویژگی‌های عمومی HTML پشتیبانی می‌کند.

ویژگی‌های قابل استفاده:

- `id`: تعیین شناسه منحصربه‌فرد
    
- `class`: اختصاص یک یا چند کلاس CSS
    
- `style`: اعمال CSS به‌صورت مستقیم
    
- `title`: ارائه توضیحات تکمیلی
    
- ویژگی‌های عمومی و رویدادی HTML
    

### **4.1 ویژگی** `aria-label`

برای مشخص کردن نام قابل‌دسترسی (Accessible Name) بخش ناوبری استفاده می‌شود.

این ویژگی زمانی مفید است که صفحه چندین بخش `<nav>` داشته باشد و لازم باشد هرکدام از آن‌ها از یکدیگر تشخیص داده شوند.

```
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>
<nav aria-label="Social media navigation">
  <a href="https://example.com">Website</a>
  <a href="https://example.org">Community</a>
</nav>
```

## **5. ویژگی‌های CSS مرتبط با** `<nav>`

تگ `<nav>` به‌صورت پیش‌فرض یک عنصر Block است.

برای طراحی منوهای ناوبری می‌توان از ویژگی‌های مختلف CSS استفاده کرد.

ویژگی‌های پرکاربرد:

- `display`: تعیین نوع نمایش عناصر داخلی
    
- `gap`: تعیین فاصله بین لینک‌ها
    
- `padding`: ایجاد فاصله داخلی
    
- `background-color`: تعیین رنگ پس‌زمینه
    
- `justify-content`: تنظیم موقعیت عناصر در Flexbox
    
- `align-items`: تنظیم تراز عمودی عناصر
    
- `text-decoration`: تنظیم ظاهر خط زیر لینک‌ها
    

مثال:

```
<nav class="main-nav">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/services">Services</a>
  <a href="/contact">Contact</a>
</nav>
```

```
.main-nav {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  padding: 15px;
  background-color: #2c3e50;
}
.main-nav a {
  color: white;
  text-decoration: none;
}
```

## **6. نکات مهم درباره** `<nav>`

- تگ `<nav>` یک عنصر معنایی (Semantic Element) است.
    
- برای مشخص کردن بخش‌های اصلی لینک‌های ناوبری استفاده می‌شود.
    
- استفاده از چندین `<nav>` در یک صفحه مجاز است.
    
- نیازی نیست تمام لینک‌های صفحه داخل `<nav>` قرار بگیرند.
    
- تگ `<nav>` می‌تواند داخل `<header>`، `<main>` یا بخش‌های دیگر صفحه قرار بگیرد.
    
- برای متمایز کردن چند بخش ناوبری از `aria-label` یا عنوان قابل‌دسترسی مناسب استفاده کنید.
    
- تگ `<nav>` لینک ایجاد نمی‌کند؛ لینک‌ها باید با استفاده از تگ `<a>` ساخته شوند.

---