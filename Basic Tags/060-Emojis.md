# **فصل 60 - ایموجی‌ها در HTML (HTML Emojis)**

## **1. مقدمه**

امروزه Emojiها بخش مهمی از ارتباطات دیجیتال و طراحی رابط کاربری (User Interface) هستند. از آن‌ها برای نمایش احساسات، اشیا، فعالیت‌ها، وضعیت‌ها و مفاهیم مختلف استفاده می‌شود.

برای مثال:

```
😀 😍 😂 ❤️ 🚀 🌍 🎉
```

ممکن است تصور کنید Emojiها تصاویر کوچکی هستند که در صفحات وب قرار می‌گیرند؛ اما در واقع Emojiها **کاراکترهایی از استاندارد Unicode** هستند.

بنابراین می‌توان آن‌ها را مانند سایر کاراکترهای متنی مستقیماً در HTML نوشت.

مثال:

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HTML Emojis</title>
</head>
<body>

  <h1>My First Emoji</h1>

  <p>😀</p>
  <p>😍</p>
  <p>🚀</p>

</body>
</html>
```

مرورگر این کاراکترها را با استفاده از فونت و سیستم نمایش Emoji دستگاه کاربر نمایش می‌دهد.

در این فصل یاد می‌گیریم:

- Emoji چیست و چه ارتباطی با Unicode دارد؟
    
- چگونه Emoji را مستقیماً در HTML بنویسیم؟
    
- چگونه از کد عددی Emoji استفاده کنیم؟
    
- چگونه اندازه Emoji را با CSS تغییر دهیم؟
    
- چگونه Emojiها را در دسته‌بندی‌های مختلف استفاده کنیم؟
    
- چه نکاتی درباره UTF-8، فونت‌ها و دسترس‌پذیری باید بدانیم؟
    

## **2. Emoji چیست؟**

Emoji یک کاراکتر یا دنباله‌ای از کاراکترهای Unicode است که برای نمایش یک مفهوم، احساس، شیء یا فعالیت استفاده می‌شود.

مثال:

|Emoji|مفهوم|
|---|---|
|😀|شادی|
|😂|خنده|
|😍|علاقه|
|❤️|عشق|
|🚀|موشک|
|🌍|زمین|
|🍎|سیب|
|⚽|فوتبال|
|🎉|جشن|
|💻|کامپیوتر|

### **2.1. آیا Emoji تصویر است؟**

خیر. Emoji از نظر فنی یک کاراکتر متنی است، نه یک فایل تصویری.

برای مثال:

```
<p>😀</p>
```

در این کد هیچ فایل تصویری مانند PNG یا JPG بارگذاری نشده است.

مرورگر کاراکتر Unicode را دریافت می‌کند و با استفاده از قابلیت‌های سیستم‌عامل و فونت آن را نمایش می‌دهد.

البته ظاهر Emoji ممکن است در دستگاه‌های مختلف متفاوت باشد.

برای مثال، یک Emoji مشخص ممکن است در Windows، macOS، Android و iOS طراحی گرافیکی متفاوتی داشته باشد؛ اما مفهوم Unicode آن یکسان است.

### **2.2. تفاوت Emoji با تصویر**

|ویژگی|Emoji|Image|
|---|---|---|
|ماهیت|کاراکتر Unicode|فایل تصویری|
|روش نمایش|متن|عنصر تصویر|
|نیاز به فایل جداگانه|خیر|بله|
|تغییر اندازه|CSS|CSS|
|تغییر ظاهر|وابسته به فونت و سیستم|وابسته به فایل تصویر|
|قابلیت کپی متن|بله|معمولاً خیر|
|وابستگی به فونت|بله|خیر|

مثال Emoji:

```
<p>🚀</p>
```

مثال تصویر:

```
<img src="rocket.png" alt="Rocket">
```

## **3. ارتباط Emoji با Unicode و UTF-8**

برای درک نحوه کار Emojiها باید با دو مفهوم Unicode و UTF-8 آشنا باشیم.

### **3.1. Unicode چیست؟**

Unicode یک استاندارد جهانی برای تعریف کاراکترها است.

این استاندارد برای هر کاراکتر یک شناسه اختصاصی به نام **Code Point** در نظر می‌گیرد.

برای مثال:

|کاراکتر|Unicode Code Point|
|---|---|
|`A`|U+0041|
|`B`|U+0042|
|`©`|U+00A9|
|`€`|U+20AC|
|`😀`|U+1F600|
|`😍`|U+1F60D|
|`💗`|U+1F497|

هر Code Point یک شناسه منحصربه‌فرد در استاندارد Unicode است.

### **3.2. UTF-8 چیست؟**

UTF-8 یک روش رمزگذاری (Character Encoding) برای نمایش کاراکترهای Unicode در قالب بایت‌ها است.

UTF-8 می‌تواند کاراکترهای بسیار متنوعی از زبان‌های مختلف، نمادها و Emojiها را نمایش دهد.

نکته مهم:

- Unicode مشخص می‌کند هر کاراکتر چه شناسه‌ای دارد.
    
- UTF-8 مشخص می‌کند این کاراکترها چگونه به بایت تبدیل و ذخیره شوند.
    

### **3.3. چرا UTF-8 برای Emoji مهم است؟**

اگر سند HTML از Encoding مناسبی استفاده نکند، ممکن است Emojiها و سایر کاراکترهای خاص به‌درستی نمایش داده نشوند.

برای مشخص کردن Encoding سند از `<meta>` استفاده می‌کنیم:

```
<head>
  <meta charset="UTF-8">
  <title>Emoji Example</title>
</head>
```

ویژگی `charset` مجموعه کاراکتر مورد استفاده سند را مشخص می‌کند.

در HTML مدرن، UTF-8 به‌صورت پیش‌فرض Character Encoding است؛ با این حال بهتر است آن را صریحاً در سند تعریف کنیم.

## **4. روش‌های نمایش Emoji در HTML**

برای نمایش Emoji در HTML چند روش اصلی وجود دارد.

### **4.1. نوشتن مستقیم Emoji**

ساده‌ترین روش، قرار دادن Emoji مستقیماً در محتوای HTML است.

```
<h1>Welcome 😀</h1>

<p>I love programming ❤️</p>

<p>Let's build something amazing 🚀</p>
```

این روش خوانا و ساده است و در بیشتر پروژه‌ها انتخاب مناسبی محسوب می‌شود.

### **4.2. استفاده از Numeric Character Reference**

هر Emoji دارای یک یا چند Code Point در Unicode است.

می‌توانیم به‌جای نوشتن مستقیم Emoji، کد عددی آن را در HTML قرار دهیم.

ساختار:

```
&#number;
```

مثال:

```
<p>&#128512;</p>
```

خروجی:

```
😀
```

در این روش:

- `&#` شروع Character Reference است.
    
- عدد، مقدار ده‌دهی (Decimal) کد کاراکتر است.
    
- `;` پایان Character Reference را مشخص می‌کند.
    

### **4.3. استفاده از کد هگزادسیمال**

علاوه بر کد ده‌دهی، می‌توان از کد هگزادسیمال (Hexadecimal) نیز استفاده کرد.

ساختار:

```
&#xHEX_CODE;
```

مثال:

```
<p>&#x1F600;</p>
```

خروجی:

```
😀
```

در این مثال:

- `&#x` نشان‌دهنده شروع کد هگزادسیمال است.
    
- `1F600` کد Unicode کاراکتر است.
    
- `;` پایان کد را مشخص می‌کند.
    

### **4.4. مقایسه روش‌های نمایش Emoji**

برای نمایش Emoji خندان، هر سه روش زیر نتیجه یکسانی دارند:

```
<p>😀</p>

<p>&#128512;</p>

<p>&#x1F600;</p>
```

|روش|نمونه|توضیح|
|---|---|---|
|Unicode مستقیم|`😀`|خواناترین روش برای متن|
|Decimal|`&#128512;`|استفاده از کد ده‌دهی|
|Hexadecimal|`&#x1F600;`|استفاده از کد هگزادسیمال|

نکته: برخلاف بعضی HTML Entityها، Emojiها معمولاً با کد عددی Unicode نمایش داده می‌شوند و برای همه آن‌ها Named Entity اختصاصی وجود ندارد.

## **5. دسته‌بندی Emojiها (Emoji Categories)**

Emojiها در Unicode به گروه‌های مختلفی تقسیم شده‌اند. این دسته‌بندی‌ها کمک می‌کنند متناسب با موضوع صفحه، Emoji مناسب را انتخاب کنیم.

### **5.1. Smileys and Emotions**

این گروه شامل Emojiهای مربوط به احساسات و حالت‌های چهره است.

|Emoji|نام یا مفهوم|Unicode|
|---|---|---|
|😀|Grinning Face|U+1F600|
|😁|Beaming Face|U+1F601|
|😂|Face with Tears of Joy|U+1F602|
|😃|Grinning Face with Big Eyes|U+1F603|
|😄|Grinning Face with Smiling Eyes|U+1F604|
|😅|Grinning Face with Sweat|U+1F605|
|😍|Smiling Face with Heart-Eyes|U+1F60D|
|😎|Smiling Face with Sunglasses|U+1F60E|
|😜|Winking Face with Tongue|U+1F61C|
|😢|Crying Face|U+1F622|

مثال:

```
<h2>Smileys</h2>

<p>Happy: 😀</p>
<p>Laughing: 😂</p>
<p>In Love: 😍</p>
<p>Cool: 😎</p>
<p>Sad: 😢</p>
```

### **5.2. Hands**

این گروه شامل Emojiهای دست و حرکات دست است.

|Emoji|مفهوم|
|---|---|
|✌|Victory|
|✊|Raised Fist|
|☝|Index Pointing Up|
|✋|Raised Hand|
|👌|OK Hand|
|👋|Waving Hand|
|👍|Thumbs Up|
|👎|Thumbs Down|
|🙏|Folded Hands|
|👏|Clapping Hands|

مثال:

```
<h2>Hand Emojis</h2>

<p>Hello: 👋</p>
<p>Good Job: 👍</p>
<p>Thank You: 🙏</p>
<p>Applause: 👏</p>
```

### **5.3. People**

این گروه شامل Emojiهای مربوط به افراد، فعالیت‌های انسانی و نقش‌های اجتماعی است.

|Emoji|مفهوم|
|---|---|
|👮|Police Officer|
|🧕|Person with Headscarf|
|👦|Boy|
|👧|Girl|
|🤴|Prince|
|👩‍💻|Woman Technologist|
|🧑‍🎓|Student|
|🧑‍🍳|Cook|
|🧑‍🚀|Astronaut|
|🧑‍🔬|Scientist|

مثال:

```
<h2>People</h2>

<p>Developer: 👩‍💻</p>
<p>Student: 🧑‍🎓</p>
<p>Astronaut: 🧑‍🚀</p>
```

نکته: برخی Emojiهای انسانی از ترکیب چند Code Point ساخته می‌شوند. بنابراین همیشه یک Emoji ظاهری معادل یک Code Point نیست.

### **5.4. Office and Technology**

این گروه شامل ابزارهای کاری، تجهیزات اداری و فناوری است.

|Emoji|مفهوم|
|---|---|
|📈|Chart Increasing|
|💻|Laptop|
|📌|Pushpin|
|📆|Calendar|
|📒|Ledger|
|🖥|Desktop Computer|
|⌨|Keyboard|
|🖱|Computer Mouse|
|📱|Mobile Phone|
|🖨|Printer|

مثال:

```
<h2>Office and Technology</h2>

<p>Programming: 💻</p>
<p>Analytics: 📈</p>
<p>Calendar: 📆</p>
<p>Mobile: 📱</p>
```

### **5.5. Places**

Emojiهای مربوط به ساختمان‌ها، مکان‌ها و سازه‌های جغرافیایی در این گروه قرار می‌گیرند.

|Emoji|مفهوم|
|---|---|
|⛺|Tent|
|🌋|Volcano|
|🗽|Statue of Liberty|
|🗿|Moai|
|🏢|Office Building|
|🏠|House|
|🏰|Castle|
|🏥|Hospital|
|🏫|School|

مثال:

```
<h2>Places</h2>

<p>Home: 🏠</p>
<p>School: 🏫</p>
<p>Hospital: 🏥</p>
```

### **5.6. Transport**

این گروه شامل وسایل نقلیه و نمادهای حمل‌ونقل است.

|Emoji|مفهوم|
|---|---|
|🚈|Light Rail|
|🚗|Car|
|🚢|Ship|
|🚌|Bus|
|🚀|Rocket|
|🚲|Bicycle|
|🚂|Locomotive|
|✈|Airplane|
|🚁|Helicopter|
|🚕|Taxi|

مثال:

```
<h2>Transport</h2>

<p>Car: 🚗</p>
<p>Bus: 🚌</p>
<p>Airplane: ✈</p>
<p>Rocket: 🚀</p>
```

### **5.7. Animals**

این گروه شامل Emojiهای حیوانات و حشرات است.

|Emoji|مفهوم|
|---|---|
|🐴|Horse|
|🐕|Dog|
|🐘|Elephant|
|🐻|Bear|
|🐞|Lady Beetle|
|🐈|Cat|
|🦁|Lion|
|🐼|Panda|
|🦋|Butterfly|
|🐬|Dolphin|

مثال:

```
<h2>Animals</h2>

<p>Dog: 🐕</p>
<p>Cat: 🐈</p>
<p>Elephant: 🐘</p>
<p>Butterfly: 🦋</p>
```

### **5.8. Food and Drinks**

این گروه شامل غذاها و نوشیدنی‌ها است.

|Emoji|مفهوم|
|---|---|
|☕|Hot Beverage|
|🌭|Hot Dog|
|🍞|Bread|
|🍩|Doughnut|
|🍣|Sushi|
|🍕|Pizza|
|🍔|Hamburger|
|🍎|Red Apple|
|🍌|Banana|
|🥑|Avocado|

مثال:

```
<h2>Food and Drinks</h2>

<p>Coffee: ☕</p>
<p>Pizza: 🍕</p>
<p>Burger: 🍔</p>
<p>Apple: 🍎</p>
```

### **5.9. Plants and Fruits**

Emojiهای مربوط به گیاهان، درختان، گل‌ها و میوه‌ها در این گروه قرار دارند.

|Emoji|مفهوم|
|---|---|
|🌴|Palm Tree|
|🌳|Deciduous Tree|
|🌼|Blossom|
|🍁|Maple Leaf|
|🥑|Avocado|
|🍇|Grapes|
|🍊|Orange|
|🍏|Green Apple|
|🥝|Kiwi Fruit|
|🥥|Coconut|

مثال:

```
<h2>Plants and Fruits</h2>

<p>Tree: 🌳</p>
<p>Flower: 🌼</p>
<p>Grapes: 🍇</p>
<p>Orange: 🍊</p>
```

### **5.10. Sports**

این گروه شامل Emojiهای ورزشی و فعالیت‌های بدنی است.

|Emoji|مفهوم|
|---|---|
|⚽|Soccer Ball|
|🏆|Trophy|
|🤿|Diving Mask|
|🏋|Weight Lifter|
|⛳|Flag in Hole|
|🏀|Basketball|
|🎾|Tennis|
|🏐|Volleyball|
|🏓|Ping Pong|
|🥇|First Place Medal|

مثال:

```
<h2>Sports</h2>

<p>Football: ⚽</p>
<p>Basketball: 🏀</p>
<p>Tennis: 🎾</p>
<p>Winner: 🏆</p>
```

### **5.11. Earth and Sky**

این گروه شامل Emojiهای مربوط به زمین، ماه، ستارگان و آسمان است.

|Emoji|مفهوم|
|---|---|
|🌐|Globe with Meridians|
|🌍|Earth Globe Europe-Africa|
|🌖|Waning Gibbous Moon|
|🌟|Glowing Star|
|🌞|Sun with Face|
|🌎|Earth Globe Americas|
|🌙|Crescent Moon|
|⭐|Star|
|🌌|Milky Way|
|🪐|Ringed Planet|

مثال:

```
<h2>Earth and Sky</h2>

<p>Earth: 🌍</p>
<p>Moon: 🌙</p>
<p>Star: ⭐</p>
<p>Planet: 🪐</p>
```

### **5.12. Weather**

Emojiهای مربوط به وضعیت آب‌وهوا:

|Emoji|مفهوم|
|---|---|
|⛅|Sun Behind Cloud|
|☔|Umbrella with Rain|
|🌈|Rainbow|
|🌂|Closed Umbrella|
|⛄|Snowman Without Snow|
|☀|Sun|
|🌧|Cloud with Rain|
|❄|Snowflake|
|⛈|Cloud with Lightning and Rain|

مثال:

```
<h2>Weather</h2>

<p>Sunny: ☀</p>
<p>Cloudy: ⛅</p>
<p>Rainy: 🌧</p>
<p>Snowy: ❄</p>
```

### **5.13. Clothing**

این گروه شامل لباس‌ها و لوازم پوشیدنی است.

|Emoji|مفهوم|
|---|---|
|👚|Woman's Clothes|
|👕|T-Shirt|
|🎩|Top Hat|
|👜|Handbag|
|👠|High-Heeled Shoe|
|👟|Running Shoe|
|🧥|Coat|
|🧢|Billed Cap|
|👒|Woman's Hat|

مثال:

```
<h2>Clothing</h2>

<p>T-Shirt: 👕</p>
<p>Hat: 🎩</p>
<p>Shoes: 👟</p>
<p>Bag: 👜</p>
```

### **5.14. Audio and Video**

Emojiهای مربوط به موسیقی، صدا و تجهیزات تصویری:

|Emoji|مفهوم|
|---|---|
|🎥|Movie Camera|
|🎵|Musical Note|
|🎹|Musical Keyboard|
|🔊|Speaker High Volume|
|📺|Television|
|🎧|Headphone|
|🎤|Microphone|
|🎬|Clapper Board|
|📷|Camera|

مثال:

```
<h2>Audio and Video</h2>

<p>Music: 🎵</p>
<p>Headphones: 🎧</p>
<p>Camera: 🎥</p>
<p>Television: 📺</p>
```

### **5.15. Celebration**

این دسته شامل Emojiهای مربوط به جشن، مناسبت‌ها و هدایا است.

|Emoji|مفهوم|
|---|---|
|🎁|Wrapped Gift|
|🎃|Jack-O-Lantern|
|🎈|Balloon|
|🎓|Graduation Cap|
|🎂|Birthday Cake|
|🎉|Party Popper|
|🎊|Confetti Ball|
|🥳|Partying Face|

مثال:

```
<h2>Celebration</h2>

<p>Gift: 🎁</p>
<p>Birthday: 🎂</p>
<p>Party: 🎉</p>
<p>Graduation: 🎓</p>
```

### **5.16. Entertainment**

این گروه شامل هنر، سرگرمی، بازی و تفریح است.

|Emoji|مفهوم|
|---|---|
|🎨|Artist Palette|
|🎪|Circus Tent|
|🎭|Performing Arts|
|🎡|Ferris Wheel|
|🎢|Roller Coaster|
|🎮|Video Game|
|🎯|Direct Hit|
|🎲|Game Die|
|🎸|Guitar|

مثال:

```
<h2>Entertainment</h2>

<p>Art: 🎨</p>
<p>Games: 🎮</p>
<p>Music: 🎸</p>
<p>Target: 🎯</p>
```

### **5.17. Symbols**

این دسته شامل نمادهای عمومی، نشانه‌ها و علائم مختلف است.

|Emoji|مفهوم|
|---|---|
|💡|Light Bulb|
|💰|Money Bag|
|🔐|Locked with Key|
|🔞|No One Under Eighteen|
|🔔|Bell|
|❤️|Red Heart|
|💯|Hundred Points|
|⚠|Warning|
|✅|Check Mark Button|
|❌|Cross Mark|

مثال:

```
<h2>Symbols</h2>

<p>Idea: 💡</p>
<p>Money: 💰</p>
<p>Warning: ⚠</p>
<p>Success: ✅</p>
<p>Error: ❌</p>
```

نکته: دسته‌بندی بالا برای آشنایی با انواع Emoji است. فهرست Unicode بسیار گسترده‌تر از این مثال‌هاست و مرتباً با نسخه‌های جدید Unicode گسترش پیدا می‌کند.

## **6. تغییر اندازه Emoji با CSS**

از آنجا که Emoji یک کاراکتر متنی است، می‌توان اندازه آن را مانند متن‌های معمولی با CSS تغییر داد.

مهم‌ترین ویژگی برای این کار `font-size` است.

### **6.1. استفاده از Inline CSS**

```
<p style="font-size: 48px;">
  😀 😍 🚀
</p>
```

در این مثال اندازه Emojiها به `48px` تغییر می‌کند.

### **6.2. استفاده از Internal CSS**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <style>
    .emoji {
      font-size: 48px;
    }
  </style>
</head>
<body>

  <p class="emoji">😀 😍 🚀</p>

</body>
</html>
```

### **6.3. اندازه‌های مختلف Emoji**

```
<p class="small">😀</p>
<p class="medium">😀</p>
<p class="large">😀</p>
```

```
.small {
  font-size: 16px;
}

.medium {
  font-size: 32px;
}

.large {
  font-size: 64px;
}
```

### **6.4. استفاده از کلاس برای هر Emoji**

```
<div class="emoji-list">
  <span class="emoji-small">😀</span>
  <span class="emoji-medium">🚀</span>
  <span class="emoji-large">🎉</span>
</div>
```

```
.emoji-list {
  display: flex;
  align-items: center;
  gap: 20px;
}

.emoji-small {
  font-size: 20px;
}

.emoji-medium {
  font-size: 40px;
}

.emoji-large {
  font-size: 64px;
}
```

نکته: اندازه ظاهری Emoji ممکن است دقیقاً با اندازه فونت برابر نباشد؛ زیرا نحوه رسم آن به فونت و سیستم نمایش Emoji وابسته است.

## **7. استفاده از Emoji در عناصر مختلف HTML**

Emoji محدود به عنصر `<p>` نیست و می‌توان آن را در بیشتر بخش‌های متنی HTML استفاده کرد.

### **7.1. استفاده در Heading**

```
<h1>Welcome to My Website 🚀</h1>

<h2>Our Services 💼</h2>

<h3>Customer Support 📞</h3>
```

### **7.2. استفاده در List**

```
<ul>
  <li>💻 Programming</li>
  <li>🎨 Web Design</li>
  <li>📱 Mobile Development</li>
</ul>
```

### **7.3. استفاده در Button**

```
<button type="button">
  ❤️ Like
</button>

<button type="button">
  🔔 Notifications
</button>
```

Emoji در این مثال‌ها فقط ظاهر دکمه را تکمیل می‌کند. عملکرد دکمه باید با HTML و JavaScript پیاده‌سازی شود.

### **7.4. استفاده در لینک**

```
<a href="https://example.com">
  🌐 Visit Website
</a>
```

### **7.5. استفاده در عنوان صفحه**

```
<head>
  <meta charset="UTF-8">
  <title>🚀 My Website</title>
</head>
```

Emoji ممکن است در عنوان تب مرورگر نیز نمایش داده شود.

### **7.6. استفاده در پیام‌های وضعیت**

```
<p>✅ Your account has been created.</p>

<p>⚠️ Please check your information.</p>

<p>❌ Something went wrong.</p>
```

برای پیام‌های مهم، Emoji را تنها وسیله انتقال وضعیت قرار ندهید؛ متن باید مفهوم را به‌صورت مستقل منتقل کند.

## **8. نکات پیشرفته درباره Emojiها**

### **8.1. Emojiهای چندبخشی (Multi-Code Point Emojis)**

یکی از نکات مهم Unicode این است که هر Emoji ظاهری الزاماً یک Code Point ندارد.

بعضی Emojiها از ترکیب چند کاراکتر Unicode ساخته می‌شوند.

برای مثال:

```
👩‍💻
👨‍🚀
🏳️‍🌈
```

در این نمونه‌ها ممکن است چند Code Point کنار هم قرار گرفته باشند، اما مرورگر آن‌ها را به شکل یک Emoji واحد نمایش دهد.

### **8.2. Zero Width Joiner (ZWJ)**

کاراکتر `Zero Width Joiner` با نام اختصاری ZWJ و کد `U+200D` برای اتصال چند کاراکتر Emoji به یک دنباله واحد استفاده می‌شود.

مثال:

```
👩 + ZWJ + 💻 = 👩‍💻
```

در HTML می‌توان Emoji ترکیبی را مستقیماً نوشت:

```
<p>Developer: 👩‍💻</p>
```

نکته: اگر سیستم‌عامل یا فونت از دنباله موردنظر پشتیبانی نکند، ممکن است اجزای Emoji جداگانه نمایش داده شوند.

### **8.3. Skin Tone Modifiers**

برخی Emojiهای انسانی از تغییر‌دهنده رنگ پوست (Skin Tone Modifier) پشتیبانی می‌کنند.

نمونه‌ها:

```
👋🏻
👋🏼
👋🏽
👋🏾
👋🏿
```

این تغییر‌دهنده‌ها نیز کاراکترهای Unicode هستند و معمولاً همراه با Emoji اصلی استفاده می‌شوند.

### **8.4. Flag Emojis**

بسیاری از پرچم‌ها با ترکیب دو کاراکتر Regional Indicator ساخته می‌شوند.

مثال:

```
🇺🇸
🇬🇧
🇩🇪
🇫🇷
🇯🇵
```

در این موارد نیز یک Emoji ظاهری می‌تواند از چند Code Point تشکیل شده باشد.

### **8.5. Variation Selector**

برخی کاراکترها می‌توانند در حالت متنی یا Emoji نمایش داده شوند.

دو Variation Selector مهم عبارت‌اند از:

- `U+FE0E`: درخواست نمایش متنی (Text Presentation).
    
- `U+FE0F`: درخواست نمایش Emoji (Emoji Presentation).
    

برای مثال، در بعضی موارد می‌توان از این ساختارها استفاده کرد:

```
©︎
©️
```

نمایش دقیق به پشتیبانی فونت و مرورگر وابسته است.

### **8.6. Emoji و JavaScript**

از آنجا که Emojiها کاراکترهای متنی هستند، می‌توان آن‌ها را در متغیرهای JavaScript ذخیره کرد.

```
<p id="message"></p>

<script>
  const message = "Hello 😀";

  document.getElementById("message").textContent = message;
</script>
```

نکته پیشرفته: در JavaScript، ویژگی `length` تعداد واحدهای UTF-16 را می‌شمارد، نه لزوماً تعداد Emojiهای قابل مشاهده.

برای شمارش بهتر Code Pointها می‌توان از `Array.from()` استفاده کرد:

```
const emoji = "😀";

console.log(emoji.length);       // 2
console.log(Array.from(emoji).length); // 1
```

البته `Array.from()` نیز برای شمارش Emojiهای ترکیبی و دنباله‌های ZWJ کافی نیست؛ برای شمارش دقیق Grapheme Clusterها می‌توان از `Intl.Segmenter` استفاده کرد.

### **8.7. شمارش Emojiهای ترکیبی با Intl.Segmenter**

```
const text = "😀👩‍💻🇺🇸";

const segmenter = new Intl.Segmenter("en", {
  granularity: "grapheme"
});

const emojis = Array.from(segmenter.segment(text));

console.log(emojis.length);
```

این روش متن را بر اساس واحدهای قابل مشاهده‌تر (Grapheme Clusters) تقسیم می‌کند.

نکته: این کد تمام رشته را به واحدهای نوشتاری تقسیم می‌کند و به‌تنهایی تشخیص نمی‌دهد که هر واحد حتماً Emoji است.

## **9. دسترس‌پذیری Emojiها (Accessibility)**

Emojiها ممکن است برای کاربران Screen Reader به شکل نام یا توضیح متنی خوانده شوند.

برای مثال، Emoji زیر ممکن است با نامی مانند Warning خوانده شود:

```
<p>⚠️ This action cannot be undone.</p>
```

اما نباید فرض کنیم تمام Screen Readerها و سیستم‌عامل‌ها دقیقاً یکسان عمل می‌کنند.

### **9.1. استفاده از متن همراه Emoji**

بهتر است مفهوم پیام فقط به Emoji وابسته نباشد.

نامناسب:

```
<p>❌</p>
```

مناسب‌تر:

```
<p>❌ Payment Failed</p>
```

### **9.2. استفاده از aria-hidden**

اگر Emoji صرفاً تزئینی باشد و متن کنارش مفهوم را کامل منتقل کند، می‌توان آن را از درخت دسترس‌پذیری مخفی کرد.

```
<p>
  <span aria-hidden="true">✅</span>
  Your profile has been updated.
</p>
```

در این حالت Screen Reader می‌تواند متن پیام را بخواند، بدون اینکه مجبور باشد Emoji تزئینی را نیز اعلام کند.

### **9.3. Emoji به‌عنوان تنها محتوای Button**

اگر دکمه فقط شامل Emoji باشد، باید نام قابل دسترس داشته باشد.

```
<button type="button" aria-label="Add to favorites">
  ❤️
</button>
```

در این مثال:

- Emoji ظاهر دکمه را مشخص می‌کند.
    
- `aria-label` نام قابل دسترس دکمه را تعیین می‌کند.
    
- `type="button"` از ارسال ناخواسته فرم جلوگیری می‌کند.
    

## **10. تفاوت Emoji و HTML Symbols**

در فصل قبلی با HTML Symbols آشنا شدیم. Emoji و Symbol هر دو می‌توانند کاراکترهای Unicode باشند، اما کاربرد و ویژگی‌های متفاوتی دارند.

|ویژگی|Symbol|Emoji|
|---|---|---|
|ماهیت|کاراکتر یا نماد|کاراکتر یا دنباله Unicode|
|کاربرد|ریاضی، پولی، نوشتاری و...|احساسات، اشیا و فعالیت‌ها|
|مثال|`∑`, `€`, `©`|`😀`, `🚀`, `🎉`|
|نمایش گرافیکی|معمولاً متنی|معمولاً تصویری|
|کد Unicode|دارد|دارد|
|امکان استفاده مستقیم در HTML|بله|بله|

نکته: مرز بین Symbol و Emoji همیشه کاملاً جدا نیست. بعضی کاراکترها بسته به Variation Selector و پشتیبانی سیستم می‌توانند به شکل متنی یا Emoji نمایش داده شوند.

## **11. مثال عملی: ساخت Emoji Gallery**

در این پروژه یک گالری ساده از Emojiها ایجاد می‌کنیم که آن‌ها را در دسته‌بندی‌های مختلف نمایش می‌دهد.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Emoji Gallery</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      background-color: #f5f5f5;
    }

    h1 {
      text-align: center;
    }

    .category {
      background-color: white;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 10px;
    }

    .emoji-list {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }

    .emoji-item {
      text-align: center;
      min-width: 70px;
    }

    .emoji {
      display: block;
      font-size: 40px;
    }

    .emoji-name {
      font-size: 13px;
      color: #555;
    }
  </style>
</head>
<body>

  <h1>Emoji Gallery 😀</h1>

  <section class="category">
    <h2>Smileys</h2>

    <div class="emoji-list">
      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">😀</span>
        <span class="emoji-name">Happy</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">😂</span>
        <span class="emoji-name">Laughing</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">😍</span>
        <span class="emoji-name">Love</span>
      </div>
    </div>
  </section>

  <section class="category">
    <h2>Technology</h2>

    <div class="emoji-list">
      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">💻</span>
        <span class="emoji-name">Laptop</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">📱</span>
        <span class="emoji-name">Mobile</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">🚀</span>
        <span class="emoji-name">Rocket</span>
      </div>
    </div>
  </section>

  <section class="category">
    <h2>Animals</h2>

    <div class="emoji-list">
      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">🐕</span>
        <span class="emoji-name">Dog</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">🐈</span>
        <span class="emoji-name">Cat</span>
      </div>

      <div class="emoji-item">
        <span class="emoji" aria-hidden="true">🐼</span>
        <span class="emoji-name">Panda</span>
      </div>
    </div>
  </section>

</body>
</html>
```

در این پروژه:

- از `<section>` برای جداسازی دسته‌بندی‌ها استفاده شده است.
    
- Emojiها مستقیماً در HTML قرار گرفته‌اند.
    
- اندازه Emojiها با `font-size` تنظیم شده است.
    
- از Flexbox برای چیدمان استفاده شده است.
    
- ویژگی `flex-wrap` باعث می‌شود در صفحه‌های کوچک، آیتم‌ها به خط بعد منتقل شوند.
    
- Emojiهای تزئینی با `aria-hidden="true"` از درخت دسترس‌پذیری مخفی شده‌اند؛ زیرا نام هر Emoji در کنار آن نوشته شده است.
    

## **12. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: فراموش کردن UTF-8**

اگرچه HTML مدرن به‌صورت پیش‌فرض UTF-8 را در نظر می‌گیرد، بهتر است Encoding را مشخص کنیم.

```
<meta charset="UTF-8">
```

### **اشتباه 2: اشتباه گرفتن کد ده‌دهی و هگزادسیمال**

این دو کد یکسان هستند:

```
<p>&#128512;</p>
<p>&#x1F600;</p>
```

اما اگر پیشوند `x` را فراموش کنید، مقدار به‌عنوان عدد ده‌دهی تفسیر می‌شود.

### **اشتباه 3: تصور اینکه هر Emoji یک Code Point دارد**

برخی Emojiها از چند Code Point ساخته شده‌اند.

مثال:

```
👩‍💻
🇺🇸
👋🏽
```

### **اشتباه 4: استفاده از Emoji به‌جای متن**

نامناسب:

```
<p>✅</p>
```

مناسب:

```
<p>✅ Operation completed successfully.</p>
```

### **اشتباه 5: تصور اینکه Emoji در تمام دستگاه‌ها یکسان است**

ظاهر Emoji ممکن است با توجه به سیستم‌عامل، مرورگر و فونت متفاوت باشد.

### **اشتباه 6: استفاده از Emoji به‌جای آیکون عملیاتی**

اگر Emoji داخل یک دکمه استفاده می‌شود، باید عملکرد دکمه مشخص باشد.

```
<button type="button" aria-label="Delete item">
  🗑️
</button>
```

### **اشتباه 7: استفاده از Emojiهای نامناسب برای محتوای رسمی**

Emoji باید متناسب با موضوع و مخاطب وب‌سایت انتخاب شود. استفاده بیش از حد از آن‌ها می‌تواند خوانایی و حرفه‌ای بودن رابط کاربری را کاهش دهد.

## **13. نکات کلیدی (Key Notes)**

- Emojiها کاراکترهای Unicode هستند، نه فایل‌های تصویری.
    
- برای نمایش Emoji می‌توان از Unicode مستقیم استفاده کرد.
    
- برای نمایش عددی Emoji از Numeric Character Reference استفاده می‌کنیم.
    
- کد عددی می‌تواند Decimal یا Hexadecimal باشد.
    
- UTF-8 روش رمزگذاری رایج برای Unicode است.
    
- ویژگی `charset` مجموعه کاراکتر سند HTML را مشخص می‌کند.
    
- برای تغییر اندازه Emoji از CSS و `font-size` استفاده می‌کنیم.
    
- بعضی Emojiها از چند Code Point تشکیل شده‌اند.
    
- ZWJ برای ترکیب برخی Emojiها استفاده می‌شود.
    
- Skin Tone Modifier برای نمایش تنوع رنگ پوست کاربرد دارد.
    
- Variation Selector می‌تواند در نحوه نمایش متنی یا Emoji یک کاراکتر مؤثر باشد.
    
- ظاهر Emoji ممکن است در سیستم‌عامل‌های مختلف متفاوت باشد.
    
- برای Emojiهای تزئینی می‌توان از `aria-hidden="true"` استفاده کرد.
    
- دکمه‌های دارای Emoji باید نام قابل دسترس داشته باشند.
    
- برای شمارش دقیق Emojiهای ترکیبی، `Intl.Segmenter` از `length` و `Array.from()` مناسب‌تر است.
    

## **14. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|Emoji|شکلک یا نماد تصویری متنی|
|Unicode|استاندارد جهانی نویسه‌ها|
|Code Point|شناسه اختصاصی هر نویسه|
|UTF-8|روش رمزگذاری Unicode|
|Character Encoding|رمزگذاری کاراکترها|
|Character Reference|ارجاع به یک کاراکتر در HTML|
|Numeric Character Reference|ارجاع عددی کاراکتر|
|Decimal|مبنای ده‌دهی|
|Hexadecimal|مبنای شانزده|
|ZWJ|اتصال‌دهنده با عرض صفر|
|Zero Width Joiner|کاراکتر اتصال‌دهنده|
|Skin Tone Modifier|تغییر‌دهنده رنگ پوست|
|Variation Selector|انتخاب‌کننده شکل نمایش کاراکتر|
|Grapheme Cluster|واحد نوشتاری قابل مشاهده|
|Intl.Segmenter|ابزار تقسیم متن به بخش‌های زبانی|
|Accessibility|دسترس‌پذیری|
|Screen Reader|صفحه‌خوان|
|ARIA|ویژگی‌های دسترس‌پذیری وب|
|Font|قلم|
|Fallback Font|فونت جایگزین|
|Emoji Gallery|گالری Emoji|

## **15. تمرین‌ها (Exercises)**

### **سطح مقدماتی**

**تمرین 1: اولین Emoji**

یک سند HTML بسازید و Emojiهای زیر را مستقیماً در آن نمایش دهید:

```
😀 😍 🚀 ❤️
```

**تمرین 2: استفاده از Numeric Reference**

Emojiهای زیر را با کد عددی ده‌دهی نمایش دهید:

- 😀
    
- 😍
    
- 💗
    

**تمرین 3: استفاده از Hexadecimal**

Emoji خندان را با کد هگزادسیمال Unicode نمایش دهید.

**تمرین 4: تغییر اندازه**

سه Emoji را با اندازه‌های `20px`، `40px` و `60px` نمایش دهید.

**تمرین 5: Emoji در Heading**

یک عنوان اصلی برای وب‌سایت شخصی خود بسازید و از Emoji مناسب در آن استفاده کنید.

### **سطح متوسط**

**تمرین 6: دسته‌بندی Emojiها**

یک صفحه بسازید که Emojiها را در دسته‌های زیر نمایش دهد:

- Smileys
    
- Animals
    
- Food
    
- Transport
    

**تمرین 7: Emoji در لیست**

یک لیست از فعالیت‌های روزانه بسازید و در کنار هر فعالیت از Emoji مناسب استفاده کنید.

**تمرین 8: پیام‌های وضعیت**

سه پیام برای Success، Warning و Error بسازید و از Emojiهای مناسب استفاده کنید.

**تمرین 9: Emoji در Button**

سه دکمه با عنوان‌های Like، Delete و Notifications بسازید و برای هرکدام Emoji مناسبی انتخاب کنید.

**تمرین 10: Emoji Gallery**

با استفاده از HTML و CSS یک گالری Emoji بسازید که هر Emoji دارای نام و دسته‌بندی باشد.

### **سطح پیشرفته**

**تمرین 11: مقایسه کدهای Unicode**

Emoji خندان را با سه روش زیر نمایش دهید:

- Unicode مستقیم
    
- Decimal Character Reference
    
- Hexadecimal Character Reference
    

توضیح دهید چرا خروجی آن‌ها یکسان است.

**تمرین 12: بررسی تفاوت سیستم‌عامل‌ها**

یک صفحه شامل چند Emoji مختلف بسازید و آن را در مرورگرهای مختلف و سیستم‌عامل‌های متفاوت بررسی کنید.

**تمرین 13: Emojiهای ترکیبی**

سه Emoji ترکیبی مانند موارد زیر را در HTML نمایش دهید:

```
👩‍💻
🏳️‍🌈
👋🏽
```

بررسی کنید هرکدام از چند Code Point تشکیل شده‌اند.

**تمرین 14: دسترس‌پذیری**

یک دکمه بسازید که فقط شامل Emoji باشد. با استفاده از `aria-label` نام قابل دسترس مناسبی برای آن تعریف کنید.

**تمرین 15: JavaScript و Emoji**

با JavaScript یک متغیر شامل چند Emoji ایجاد کنید و آن را با `textContent` در صفحه نمایش دهید. سپس تفاوت `length` و `Array.from()` را برای یک Emoji بررسی کنید.

## **16. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Emojis</title>
</head>
<body>

  <h1>My Emojis</h1>

  <p>😀 😍 🚀 ❤️</p>

</body>
</html>
```

### **پاسخ تمرین 2**

```
<p>&#128512;</p>
<p>&#128525;</p>
<p>&#128151;</p>
```

### **پاسخ تمرین 3**

```
<p>&#x1F600;</p>
```

### **پاسخ تمرین 4**

```
<p style="font-size: 20px;">😀</p>
<p style="font-size: 40px;">😀</p>
<p style="font-size: 60px;">😀</p>
```

### **پاسخ تمرین 5**

```
<h1>Welcome to My Website 🚀</h1>
```

### **پاسخ تمرین 6**

```
<section>
  <h2>Smileys</h2>
  <p>😀 😂 😍 😎</p>
</section>

<section>
  <h2>Animals</h2>
  <p>🐕 🐈 🐘 🐼</p>
</section>

<section>
  <h2>Food</h2>
  <p>🍕 🍔 🍎 🍩</p>
</section>

<section>
  <h2>Transport</h2>
  <p>🚗 🚌 ✈ 🚀</p>
</section>
```

### **پاسخ تمرین 7**

```
<ul>
  <li>🌅 Wake Up</li>
  <li>☕ Drink Coffee</li>
  <li>💻 Programming</li>
  <li>📚 Study</li>
  <li>🏃 Exercise</li>
  <li>🌙 Sleep</li>
</ul>
```

### **پاسخ تمرین 8**

```
<p>✅ Operation Successful</p>
<p>⚠️ Warning Message</p>
<p>❌ Operation Failed</p>
```

### **پاسخ تمرین 9**

```
<button type="button">
  ❤️ Like
</button>

<button type="button">
  🗑️ Delete
</button>

<button type="button">
  🔔 Notifications
</button>
```

### **پاسخ تمرین 10**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Emoji Gallery</title>

  <style>
    .gallery {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 16px;
    }

    .item {
      padding: 16px;
      text-align: center;
      border: 1px solid #ddd;
      border-radius: 8px;
    }

    .emoji {
      display: block;
      font-size: 40px;
    }
  </style>
</head>
<body>

  <h1>Emoji Gallery</h1>

  <div class="gallery">
    <div class="item">
      <span class="emoji" aria-hidden="true">😀</span>
      <p>Happy - Smileys</p>
    </div>

    <div class="item">
      <span class="emoji" aria-hidden="true">🚀</span>
      <p>Rocket - Transport</p>
    </div>

    <div class="item">
      <span class="emoji" aria-hidden="true">🐼</span>
      <p>Panda - Animals</p>
    </div>
  </div>

</body>
</html>
```

### **پاسخ تمرین 11**

```
<p>😀</p>
<p>&#128512;</p>
<p>&#x1F600;</p>
```

هر سه روش به Code Point یکسانی در Unicode اشاره می‌کنند؛ بنابراین خروجی آن‌ها یکسان است.

### **پاسخ تمرین 12**

```
<h1>Emoji Compatibility</h1>

<p>Smile: 😀</p>
<p>Heart: ❤️</p>
<p>Rocket: 🚀</p>
<p>Developer: 👩‍💻</p>
```

این صفحه را در چند مرورگر و سیستم‌عامل اجرا کنید و تفاوت احتمالی در ظاهر Emojiها را بررسی کنید.

### **پاسخ تمرین 13**

```
<p>👩‍💻</p>
<p>🏳️‍🌈</p>
<p>👋🏽</p>
```

برای بررسی Code Pointها در JavaScript:

```
const emojis = ["👩‍💻", "🏳️‍🌈", "👋🏽"];

emojis.forEach(emoji => {
  const codePoints = Array.from(emoji, char =>
    char.codePointAt(0).toString(16).toUpperCase()
  );

  console.log(emoji, codePoints);
});
```

### **پاسخ تمرین 14**

```
<button type="button" aria-label="Add to favorites">
  ❤️
</button>
```

### **پاسخ تمرین 15**

```
<p id="result"></p>

<script>
  const emojis = "😀🚀❤️";

  document.getElementById("result").textContent = emojis;

  console.log(emojis.length);
  console.log(Array.from(emojis).length);
</script>
```

در این مثال، `length` تعداد واحدهای UTF-16 را برمی‌گرداند، در حالی که `Array.from()` بر اساس Code Pointها تقسیم می‌کند.

## **17. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت Emoji Library**

یک وب‌سایت کوچک طراحی کنید که به‌عنوان یک کتابخانه Emoji عمل کند.

الزامات پروژه:

1. یک عنوان اصلی برای وب‌سایت ایجاد کنید.
    
2. Emojiها را در دسته‌بندی‌های مختلف قرار دهید.
    
3. دسته Smileys را ایجاد کنید.
    
4. دسته Animals را ایجاد کنید.
    
5. دسته Food را ایجاد کنید.
    
6. دسته Technology را ایجاد کنید.
    
7. دسته Sports را ایجاد کنید.
    
8. برای هر Emoji نام و توضیح کوتاهی نمایش دهید.
    
9. اندازه Emojiها را با CSS تنظیم کنید.
    
10. از CSS Grid یا Flexbox برای چیدمان استفاده کنید.
    
11. طراحی را Responsive کنید.
    
12. در صورت استفاده از Emoji تزئینی، نکات Accessibility را رعایت کنید.
    
13. در چند مرورگر مختلف، نمایش Emojiها را آزمایش کنید.
    
14. حداقل چند Emoji را با Numeric Character Reference نمایش دهید.
    

## **18. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. Emoji چیست؟
    
2. آیا Emoji یک تصویر است یا یک کاراکتر؟
    
3. Emojiها چه ارتباطی با Unicode دارند؟
    
4. Unicode چیست؟
    
5. UTF-8 چیست؟
    
6. تفاوت Unicode و UTF-8 چیست؟
    
7. Code Point چیست؟
    
8. چگونه می‌توان Emoji را مستقیماً در HTML نمایش داد؟
    
9. Numeric Character Reference چیست؟
    
10. چگونه می‌توان Emoji را با کد ده‌دهی نمایش داد؟
    
11. چگونه می‌توان Emoji را با کد هگزادسیمال نمایش داد؟
    
12. ویژگی `charset` چه کاربردی دارد؟
    
13. چرا بهتر است از UTF-8 در سند HTML استفاده کنیم؟
    
14. چگونه می‌توان اندازه Emoji را تغییر داد؟
    
15. آیا ظاهر Emoji در تمام سیستم‌عامل‌ها یکسان است؟
    
16. Multi-Code Point Emoji چیست؟
    
17. Zero Width Joiner چه کاربردی دارد؟
    
18. Skin Tone Modifier چیست؟
    
19. Variation Selector چیست؟
    
20. تفاوت Emoji و HTML Symbol چیست؟
    
21. چرا نباید فقط از Emoji برای نمایش پیام خطا استفاده کنیم؟
    
22. ویژگی `aria-hidden` چه کاربردی دارد؟
    
23. چگونه می‌توان برای یک دکمه دارای Emoji نام قابل دسترس تعریف کرد؟
    
24. تفاوت `String.length` و `Array.from()` در شمارش Emoji چیست؟
    
25. `Intl.Segmenter` چه کاربردی در پردازش Emojiها دارد؟
    

## **19. جمع‌بندی (Summary)**

در این فصل با نحوه استفاده از Emojiها در HTML آشنا شدیم.

مباحث اصلی:

- تعریف Emoji و تفاوت آن با تصویر.
    
- ارتباط Emoji با استاندارد Unicode.
    
- مفهوم UTF-8 و Character Encoding.
    
- تنظیم `charset="UTF-8"`.
    
- نمایش Emoji به‌صورت مستقیم.
    
- استفاده از Decimal و Hexadecimal Character Reference.
    
- دسته‌بندی Emojiها مانند Smileys، Hands، People، Animals، Food، Sports و Technology.
    
- تغییر اندازه Emoji با CSS و `font-size`.
    
- استفاده از Emoji در Heading، Paragraph، List، Button و Link.
    
- Emojiهای ترکیبی و چندبخشی.
    
- مفهوم Zero Width Joiner و Skin Tone Modifier.
    
- تفاوت Emoji و Symbol.
    
- پردازش Emoji با JavaScript.
    
- نکات Accessibility و استفاده صحیح از ARIA.
    

**مهم‌ترین نکته این فصل:** Emojiها کاراکترهای Unicode هستند و برای نمایش آن‌ها در HTML می‌توان از کاراکتر مستقیم یا Numeric Character Reference استفاده کرد. برای نمایش صحیح آن‌ها، تنظیم Encoding، پشتیبانی فونت و دسترس‌پذیری را نیز در نظر بگیرید.

---