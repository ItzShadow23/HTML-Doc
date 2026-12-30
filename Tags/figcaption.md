# **تگ** `<figcaption>` **در HTML**

## **1. معرفی**

تگ `<figcaption>` مخفف **Figure Caption** است و برای تعریف عنوان، توضیح یا شرح مربوط به محتوای داخل تگ `<figure>` استفاده می‌شود.

این تگ معمولاً برای ارائه توضیحات مرتبط با تصاویر، نمودارها، دیاگرام‌ها و سایر محتواهای مستقل کاربرد دارد.

## **2. ساختار و Syntax**

تگ `<figcaption>` دارای تگ باز و بسته است و باید داخل تگ `<figure>` قرار بگیرد.

```
<figure>
  <img src="mountain.jpg" alt="A snowy mountain">
  <figcaption>A mountain covered with snow.</figcaption>
</figure>
```

در این مثال:

- `<figure>` محتوای مستقل را گروه‌بندی می‌کند.
    
- `<figcaption>` توضیح مربوط به آن محتوا را نمایش می‌دهد.
    

## **3. موقعیت قرارگیری** `<figcaption>`

تگ `<figcaption>` می‌تواند در ابتدای یا انتهای محتوای داخل `<figure>` قرار بگیرد.

### **3.1. قرارگیری در انتهای محتوا**

```
<figure>
  <img src="flower.jpg" alt="A red flower">
  <figcaption>A beautiful red flower.</figcaption>
</figure>
```

### **3.2. قرارگیری در ابتدای محتوا**

```
<figure>
  <figcaption>Figure 1: A beautiful red flower.</figcaption>
  <img src="flower.jpg" alt="A red flower">
</figure>
```

هر دو ساختار معتبر هستند و مرورگر توضیح را در محل قرارگیری آن نمایش می‌دهد.

## **4. استفاده برای انواع محتوا**

تگ `<figcaption>` فقط برای توضیح تصاویر نیست و می‌تواند عنوان یا شرح سایر محتواهای داخل `<figure>` را نیز مشخص کند.

### **4.1. نمودار**

```
<figure>
  <img src="chart.png" alt="Monthly sales chart">
  <figcaption>Figure 1: Monthly sales growth.</figcaption>
</figure>
```

### **4.2. قطعه‌کد**

```
<figure>
  <pre><code>console.log("Hello World");</code></pre>
  <figcaption>Example 1: A simple JavaScript statement.</figcaption>
</figure>
```

### **4.3. ویدیو**

```
<figure>
  <video controls width="400">
    <source src="video.mp4" type="video/mp4">
  </video>
  <figcaption>A short video about nature.</figcaption>
</figure>
```

## **5. استایل‌دهی با CSS**

می‌توان با استفاده از CSS ظاهر توضیحات را تغییر داد.

```
<style>
  figure {
    width: 400px;
    margin: 20px auto;
  }
  figcaption {
    margin-top: 10px;
    text-align: center;
    font-size: 14px;
    color: gray;
    font-style: italic;
  }
</style>
<figure>
  <img src="flower.jpg" alt="A red flower" width="400">
  <figcaption>A beautiful red flower.</figcaption>
</figure>
```

در این مثال:

- توضیح در مرکز قرار می‌گیرد.
    
- اندازه فونت 14 پیکسل است.
    
- رنگ متن خاکستری و حالت آن ایتالیک است.
    

## **6. ویژگی‌های عمومی (Global Attributes)**

تگ `<figcaption>` از ویژگی‌های عمومی HTML پشتیبانی می‌کند، از جمله:

- `id`
    
- `class`
    
- `style`
    
- `title`
    
- `hidden`
    
- `data-*`
    

## **7. نکات مهم**

- تگ `<figcaption>` برای عنوان یا توضیح محتوای داخل `<figure>` استفاده می‌شود.
    
- این تگ باید مستقیماً داخل `<figure>` قرار بگیرد.
    
- هر `<figure>` حداکثر می‌تواند یک `<figcaption>` داشته باشد.
    
- تگ `<figcaption>` می‌تواند اولین یا آخرین فرزند `<figure>` باشد.
    
- استفاده از `<figcaption>` اجباری نیست.
    
- محتوای آن می‌تواند شامل متن و عناصر مختلف HTML باشد.
    
- توضیح داخل `<figcaption>` با متن جایگزین تصویر (`alt`) متفاوت است؛ `alt` برای دسترس‌پذیری تصویر استفاده می‌شود، اما `figcaption` عنوان یا توضیح قابل مشاهده محتوای مستقل را ارائه می‌دهد.

---