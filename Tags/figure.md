# **تگ** `<figure>` **در HTML**

## **1. معرفی**

تگ `<figure>` برای گروه‌بندی محتوای مستقل و خودکفا (Self-Contained Content) در HTML استفاده می‌شود.

این تگ معمولاً برای نمایش مواردی مانند تصاویر، نمودارها، دیاگرام‌ها، قطعه‌کدها و سایر محتواهایی کاربرد دارد که می‌توانند به‌عنوان یک واحد مستقل در صفحه قرار بگیرند.

برای اضافه کردن عنوان یا توضیح به محتوای داخل `<figure>` می‌توان از تگ `<figcaption>` استفاده کرد.

## **2. ساختار و Syntax**

تگ `<figure>` دارای تگ باز و بسته است و محتوای موردنظر داخل آن قرار می‌گیرد.

```
<figure>
  <img src="mountain.jpg" alt="A snowy mountain">
  <figcaption>A mountain covered with snow.</figcaption>
</figure>
```

در این مثال:

- `<figure>` تصویر و توضیح آن را در یک گروه مستقل قرار می‌دهد.
    
- `<img>` تصویر را نمایش می‌دهد.
    
- `<figcaption>` توضیح یا عنوان تصویر را مشخص می‌کند.
    

## **3. استفاده از** `<figure>` **برای انواع محتوا**

تگ `<figure>` فقط مخصوص تصاویر نیست و می‌توان از آن برای گروه‌بندی انواع محتوای مستقل استفاده کرد.

### **3.1. تصویر**

```
<figure>
  <img src="flower.jpg" alt="A red flower">
  <figcaption>A beautiful red flower.</figcaption>
</figure>
```

### **3.2. نمودار**

```
<figure>
  <img src="chart.png" alt="Sales chart showing monthly growth">
  <figcaption>Figure 1: Monthly sales growth.</figcaption>
</figure>
```

### **3.3. قطعه‌کد**

```
<figure>
  <pre><code>
function greet() {
  console.log("Hello World");
}
  </code></pre>
  <figcaption>Example 1: A simple JavaScript function.</figcaption>
</figure>
```

### **3.4. محتوای صوتی یا ویدیویی**

```
<figure>
  <video controls width="400">
    <source src="video.mp4" type="video/mp4">
  </video>
  <figcaption>A short video about nature.</figcaption>
</figure>
```

## **4. ویژگی‌های عمومی (Global Attributes)**

تگ `<figure>` از ویژگی‌های عمومی HTML پشتیبانی می‌کند، از جمله:

- `id`
    
- `class`
    
- `style`
    
- `title`
    
- `hidden`
    
- `data-*`
    

## **5. استایل‌دهی با CSS**

می‌توان با استفاده از CSS ظاهر و موقعیت محتوای داخل `<figure>` را تنظیم کرد.

```
<style>
  figure {
    width: 400px;
    margin: 20px auto;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 8px;
  }
  figure img {
    width: 100%;
    height: auto;
  }
  figcaption {
    margin-top: 10px;
    text-align: center;
    color: gray;
    font-size: 14px;
  }
</style>
<figure>
  <img src="mountain.jpg" alt="A snowy mountain">
  <figcaption>A mountain covered with snow.</figcaption>
</figure>
```

در این مثال:

- عرض محتوای `<figure>` برابر 400 پیکسل است.
    
- با `margin: auto` عنصر در مرکز قرار می‌گیرد.
    
- تصویر تمام عرض عنصر را اشغال می‌کند.
    
- توضیح تصویر در مرکز نمایش داده می‌شود.
    

## **6. نکات مهم**

- تگ `<figure>` برای گروه‌بندی محتوای مستقل و خودکفا استفاده می‌شود.
    
- این تگ محدود به تصاویر نیست و می‌تواند شامل نمودار، کد، صوت و ویدیو نیز باشد.
    
- برای عنوان یا توضیح محتوای داخل `<figure>` از `<figcaption>` استفاده می‌شود.
    
- تگ `<figcaption>` می‌تواند در ابتدای یا انتهای محتوای `<figure>` قرار بگیرد.
    
- استفاده از `<figcaption>` اجباری نیست.
    
- محتوای داخل `<figure>` باید تا حد امکان مستقل از جریان اصلی متن صفحه قابل درک باشد.
    
- حذف یا جابه‌جایی یک `<figure>` نباید باعث از بین رفتن مفهوم اصلی محتوای اطراف آن شود.

---