# **فصل 59 - نمادها در HTML (HTML Symbols)**

## **1. مقدمه**

در صفحات وب گاهی لازم است نمادهایی را نمایش دهیم که روی صفحه‌کلید وجود ندارند یا وارد کردن مستقیم آن‌ها دشوار است؛ مانند:

- نمادهای پولی: `€`، `£`، `¥`، `₿`
    
- نمادهای ریاضی: `∑`، `√`، `∞`، `∂`
    
- حروف یونانی: `α`، `β`، `Δ`، `Ω`
    
- فلش‌ها: `←`، `→`، `↑`، `↓`
    
- نمادهای کارت بازی: `♠`، `♥`، `♦`، `♣`
    
- شکل‌های هندسی: `▲`، `△`، `■`، `●`
    

HTML امکان نمایش این نمادها را از طریق **HTML Symbol Entities** و همچنین نویسه‌های Unicode فراهم می‌کند.

برای مثال، برای نمایش علامت یورو می‌توانیم از چند روش استفاده کنیم:

```
<p>I will display &euro;</p>
<p>I will display &#8364;</p>
<p>I will display &#x20AC;</p>
```

هر سه روش خروجی یکسانی دارند:

```
I will display €
I will display €
I will display €
```

در این فصل با روش‌های نمایش نمادها، دسته‌بندی آن‌ها، حروف یونانی، نمادهای ریاضی، پولی و سایر کاراکترهای ویژه آشنا می‌شویم.

## **2. HTML Symbols چیست؟**

HTML Symbols به مجموعه‌ای از نمادها و نویسه‌هایی گفته می‌شود که می‌توان آن‌ها را در محتوای HTML نمایش داد.

برای نمایش یک نماد معمولاً سه روش داریم:

1. استفاده مستقیم از کاراکتر Unicode
    
2. استفاده از Named Entity
    
3. استفاده از Numeric Character Reference
    

برای مثال، برای نمایش علامت Copyright:

```
<p>©</p>
<p>&copy;</p>
<p>&#169;</p>
```

خروجی هر سه خط:

```
©
©
©
```

### **2.1. استفاده مستقیم از Unicode**

اگر فایل HTML با Encoding مناسب مانند UTF-8 ذخیره شده باشد، معمولاً می‌توانیم نماد را مستقیماً در متن بنویسیم.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HTML Symbols</title>
</head>
<body>
  <h1>HTML Symbols</h1>
  <p>Copyright: ©</p>
  <p>Euro: €</p>
  <p>Greek Delta: Δ</p>
  <p>Infinity: ∞</p>
</body>
</html>
```

این روش برای بسیاری از نمادها ساده و خواناست.

### **2.2. استفاده از Named Entity**

در این روش از نام اختصاصی نماد استفاده می‌کنیم.

ساختار:

```
&entity_name;
```

مثال:

```
<p>&copy;</p>
<p>&euro;</p>
<p>&trade;</p>
<p>&hearts;</p>
```

خروجی:

```
©
€
™
♥
```

### **2.3. استفاده از Numeric Character Reference**

در این روش از کد عددی Unicode نماد استفاده می‌کنیم.

ساختار ده‌دهی:

```
&#number;
```

ساختار هگزادسیمال:

```
&#xhexadecimal_number;
```

مثال:

```
<p>&#169;</p>
<p>&#8364;</p>
<p>&#x20AC;</p>
```

خروجی:

```
©
€
€
```

نکته: همه نمادهای Unicode الزاماً Named Entity اختصاصی ندارند. در چنین مواردی می‌توان از کد عددی آن‌ها استفاده کرد.

## **3. تفاوت HTML Symbols و HTML Entities**

این دو مفهوم ارتباط نزدیکی دارند، اما یکسان نیستند.

**HTML Symbols** به خود نمادها و نویسه‌هایی اشاره می‌کند که قصد داریم نمایش دهیم.

**HTML Entities** روشی برای ارجاع به این نویسه‌ها در کد HTML است.

برای مثال:

|مفهوم|نمونه|
|---|---|
|Symbol|`€`|
|Named Entity|`&euro;`|
|Decimal Reference|`&#8364;`|
|Hexadecimal Reference|`&#x20AC;`|

بنابراین، نماد همان کاراکتری است که کاربر می‌بیند و Entity یکی از روش‌های نمایش آن در HTML است.

## **4. نمادهای پولی (Currency Symbols)**

نمادهای پولی برای نمایش واحدهای مالی کشورهای مختلف استفاده می‌شوند.

|نماد|نام|Named Entity|Numeric Reference|
|---|---|---|---|
|`€`|Euro|`&euro;`|`&#8364;`|
|`£`|Pound|`&pound;`|`&#163;`|
|`¥`|Yen|`&yen;`|`&#165;`|
|`¢`|Cent|`&cent;`|`&#162;`|
|`₿`|Bitcoin Sign|`&#8383;`|`&#8383;`|
|`₡`|Colon Sign|`&#8353;`|`&#8353;`|
|`₣`|French Franc Sign|`&#8355;`|`&#8355;`|
|`₽`|Ruble Sign|`&#8381;`|`&#8381;`|

مثال:

```
<h2>Currency Symbols</h2>

<p>Euro: &euro;50</p>
<p>Pound: &pound;40</p>
<p>Yen: &yen;500</p>
<p>Cent: 50&cent;</p>
<p>Bitcoin: &#8383;0.005</p>
<p>Ruble: &#8381;1000</p>
```

خروجی:

```
Euro: €50
Pound: £40
Yen: ¥500
Cent: 50¢
Bitcoin: ₿0.005
Ruble: ₽1000
```

نکته: برای نمادهایی که Named Entity شناخته‌شده ندارند، Numeric Character Reference گزینه مناسبی است.

### **4.1. کاربرد در فروشگاه اینترنتی**

```
<article class="product">
  <h2>Wireless Mouse</h2>
  <p>Price: &euro;29.99</p>
  <p>Discount: 20%</p>
</article>
```

```
.product {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
}
```

در این مثال نماد یورو بخشی از متن قیمت است.

نکته: برای نمایش قیمت در یک فروشگاه واقعی، فقط نماد ارز کافی نیست؛ باید واحد پول و قالب‌بندی مناسب منطقه نیز مشخص باشد.

## **5. نمادهای ریاضی (Mathematical Symbols)**

نمادهای ریاضی در وب‌سایت‌های آموزشی، علمی، دانشگاهی و مستندات فنی کاربرد زیادی دارند.

HTML امکان نمایش بسیاری از این نمادها را از طریق Unicode و Entity فراهم می‌کند.

### **5.1. نمادهای پایه ریاضی**

|نماد|نام|Named Entity|Numeric Reference|
|---|---|---|---|
|`+`|Plus|`&plus;`|`&#43;`|
|`−`|Minus|`&minus;`|`&#8722;`|
|`×`|Multiplication|`&times;`|`&#215;`|
|`÷`|Division|`&divide;`|`&#247;`|
|`=`|Equal|`&equals;`|`&#61;`|
|`≠`|Not Equal|`&ne;`|`&#8800;`|
|`±`|Plus-Minus|`&plusmn;`|`&#177;`|
|`∞`|Infinity|`&infin;`|`&#8734;`|
|`√`|Square Root|`&radic;`|`&#8730;`|
|`°`|Degree|`&deg;`|`&#176;`|

مثال:

```
<h2>Mathematical Operations</h2>

<p>10 &plus; 5 = 15</p>
<p>10 &minus; 5 = 5</p>
<p>10 &times; 5 = 50</p>
<p>10 &divide; 5 = 2</p>
<p>Square Root: &radic;25 = 5</p>
<p>Infinity: &infin;</p>
```

### **5.2. نمادهای مجموعه‌ها و منطق ریاضی**

|نماد|نام|Named Entity|Numeric Reference|
|---|---|---|---|
|`∀`|For All|`&forall;`|`&#8704;`|
|`∂`|Partial Differential|`&part;`|`&#8706;`|
|`∃`|There Exists|`&exist;`|`&#8707;`|
|`∅`|Empty Set|`&empty;`|`&#8709;`|
|`∇`|Nabla|`&nabla;`|`&#8711;`|
|`∈`|Element Of|`&isin;`|`&#8712;`|
|`∉`|Not Element Of|`&notin;`|`&#8713;`|
|`∋`|Contains As Member|`&ni;`|`&#8715;`|
|`∏`|Product|`&prod;`|`&#8719;`|
|`∑`|Summation|`&sum;`|`&#8721;`|

مثال:

```
<h2>Set Theory</h2>

<p>A &isin; B</p>
<p>A &notin; B</p>
<p>&forall; x</p>
<p>&exist; x</p>
<p>&empty;</p>
```

خروجی:

```
A ∈ B
A ∉ B
∀ x
∃ x
∅
```

### **5.3. نمادهای مقایسه‌ای**

|نماد|مفهوم|Entity|
|---|---|---|
|`<`|Less Than|`&lt;`|
|`>`|Greater Than|`&gt;`|
|`≤`|Less Than or Equal|`&le;`|
|`≥`|Greater Than or Equal|`&ge;`|
|`≠`|Not Equal|`&ne;`|
|`≈`|Approximately Equal|`&asymp;`|
|`≡`|Equivalent|`&equiv;`|

مثال:

```
<p>5 &lt; 10</p>
<p>10 &gt; 5</p>
<p>5 &le; 10</p>
<p>10 &ge; 5</p>
<p>5 &ne; 10</p>
```

نکته: برای نمایش فرمول‌های پیچیده، کسرها، ماتریس‌ها و ساختارهای چندسطحی، استفاده از MathML یا ابزارهایی مانند MathJax مناسب‌تر از کنار هم قرار دادن Entityها است.

## **6. حروف یونانی (Greek Letters)**

حروف یونانی در ریاضیات، فیزیک، مهندسی و علوم مختلف بسیار پرکاربرد هستند.

برخی از حروف یونانی مانند Alpha، Beta، Gamma و Delta دارای Named Entity هستند.

### **6.1. حروف بزرگ یونانی**

|حرف|نام|Entity|Numeric Reference|
|---|---|---|---|
|`Α`|Alpha|`&Alpha;`|`&#913;`|
|`Β`|Beta|`&Beta;`|`&#914;`|
|`Γ`|Gamma|`&Gamma;`|`&#915;`|
|`Δ`|Delta|`&Delta;`|`&#916;`|
|`Ε`|Epsilon|`&Epsilon;`|`&#917;`|
|`Ζ`|Zeta|`&Zeta;`|`&#918;`|
|`Η`|Eta|`&Eta;`|`&#919;`|
|`Θ`|Theta|`&Theta;`|`&#920;`|
|`Λ`|Lambda|`&Lambda;`|`&#923;`|
|`Π`|Pi|`&Pi;`|`&#928;`|
|`Σ`|Sigma|`&Sigma;`|`&#931;`|
|`Φ`|Phi|`&Phi;`|`&#934;`|
|`Ω`|Omega|`&Omega;`|`&#937;`|

### **6.2. حروف کوچک یونانی**

|حرف|نام|Entity|Numeric Reference|
|---|---|---|---|
|`α`|Alpha|`&alpha;`|`&#945;`|
|`β`|Beta|`&beta;`|`&#946;`|
|`γ`|Gamma|`&gamma;`|`&#947;`|
|`δ`|Delta|`&delta;`|`&#948;`|
|`ε`|Epsilon|`&epsilon;`|`&#949;`|
|`ζ`|Zeta|`&zeta;`|`&#950;`|
|`η`|Eta|`&eta;`|`&#951;`|
|`θ`|Theta|`&theta;`|`&#952;`|
|`λ`|Lambda|`&lambda;`|`&#955;`|
|`μ`|Mu|`&mu;`|`&#956;`|
|`π`|Pi|`&pi;`|`&#960;`|
|`σ`|Sigma|`&sigma;`|`&#963;`|
|`φ`|Phi|`&phi;`|`&#966;`|
|`ω`|Omega|`&omega;`|`&#969;`|

مثال:

```
<h2>Greek Letters</h2>

<p>Alpha: &alpha;</p>
<p>Beta: &beta;</p>
<p>Gamma: &gamma;</p>
<p>Delta: &Delta;</p>
<p>Pi: &pi;</p>
<p>Omega: &Omega;</p>
```

خروجی:

```
Alpha: α
Beta: β
Gamma: γ
Delta: Δ
Pi: π
Omega: Ω
```

نکته مهم: نام Entityها به بزرگی و کوچکی حروف حساس است. برای مثال `&Alpha;` و `&alpha;` دو کاراکتر متفاوت تولید می‌کنند.

## **7. فلش‌ها (Arrows)**

فلش‌ها برای نمایش جهت، حرکت، ارتباط و جریان اطلاعات کاربرد دارند.

### **7.1. فلش‌های اصلی**

|نماد|نام|Entity|Numeric Reference|
|---|---|---|---|
|`←`|Left Arrow|`&larr;`|`&#8592;`|
|`↑`|Up Arrow|`&uarr;`|`&#8593;`|
|`→`|Right Arrow|`&rarr;`|`&#8594;`|
|`↓`|Down Arrow|`&darr;`|`&#8595;`|
|`↔`|Left Right Arrow|`&harr;`|`&#8596;`|
|`↕`|Up Down Arrow|`&varr;`|`&#8597;`|

### **7.2. فلش‌های دوگانه**

|نماد|نام|Entity|
|---|---|---|
|`⇐`|Left Double Arrow|`&lArr;`|
|`⇑`|Up Double Arrow|`&uArr;`|
|`⇒`|Right Double Arrow|`&rArr;`|
|`⇓`|Down Double Arrow|`&dArr;`|
|`⇔`|Left Right Double Arrow|`&hArr;`|

مثال:

```
<p>Previous &larr;</p>
<p>Next &rarr;</p>
<p>Move Up &uarr;</p>
<p>Move Down &darr;</p>
<p>Input &rarr; Process &rarr; Output</p>
```

خروجی:

```
Previous ←
Next →
Move Up ↑
Move Down ↓
Input → Process → Output
```

### **7.3. استفاده در Navigation**

```
<nav>
  <a href="#previous">&larr; Previous</a>
  <a href="#next">Next &rarr;</a>
</nav>
```

در این مثال فلش‌ها صرفاً جنبه بصری دارند و خود لینک‌ها با عنصر `<a>` ساخته شده‌اند.

نکته: برای کنترل‌های تعاملی مانند بازگشت، رفتن به مرحله بعد یا باز و بسته کردن منو، از عناصر معنایی مانند `<button>` و `<a>` استفاده کنید. نماد به‌تنهایی جایگزین معنای HTML نمی‌شود.

## **8. نمادهای کارت بازی (Playing Card Symbols)**

چهار نماد اصلی کارت‌های بازی را می‌توان با Entity نمایش داد.

|نماد|نام|Entity|Numeric Reference|
|---|---|---|---|
|`♠`|Spade|`&spades;`|`&#9824;`|
|`♣`|Club|`&clubs;`|`&#9827;`|
|`♥`|Heart|`&hearts;`|`&#9829;`|
|`♦`|Diamond|`&diams;`|`&#9830;`|

مثال:

```
<h2>Playing Card Symbols</h2>

<p>&spades; Spade</p>
<p>&clubs; Club</p>
<p>&hearts; Heart</p>
<p>&diams; Diamond</p>
```

خروجی:

```
♠ Spade
♣ Club
♥ Heart
♦ Diamond
```

این نمادها علاوه بر کارت‌های بازی، ممکن است در طراحی‌های تزئینی و نمایش اطلاعات نیز استفاده شوند.

## **9. سایر دسته‌بندی‌های نمادها (More Symbols)**

صفحه W3Schools علاوه بر نمادهای رایج، دسته‌بندی‌های متنوع دیگری از نمادهای Unicode را نیز معرفی می‌کند.

این نمادها لزوماً همگی Named Entity اختصاصی ندارند؛ بسیاری از آن‌ها را می‌توان مستقیماً با UTF-8 یا با Numeric Character Reference نمایش داد.

### **9.1. Letterlike Symbols**

نمادهایی که از نظر ظاهری شبیه حروف یا نشانه‌های نوشتاری هستند.

|نماد|توضیح|
|---|---|
|`℃`|درجه سلسیوس|
|`℉`|درجه فارنهایت|
|`Ω`|نماد اهم|
|`™`|علامت تجاری|
|`⅂`|نماد ریاضی|
|`⅃`|نماد خاص Unicode|

مثال:

```
<p>Temperature: 25℃</p>
<p>Temperature: 77℉</p>
<p>Trademark: ™</p>
```

### **9.2. Number Forms**

نمادهای عددی و کسرهای آماده:

|نماد|توضیح|
|---|---|
|`Ⅰ`|عدد رومی 1|
|`Ⅱ`|عدد رومی 2|
|`Ⅲ`|عدد رومی 3|
|`Ⅵ`|عدد رومی 6|
|`⅛`|یک هشتم|
|`⅜`|سه هشتم|
|`⅝`|پنج هشتم|

مثال:

```
<p>Roman Number: Ⅲ</p>
<p>Fraction: ⅛</p>
<p>Fraction: ⅝</p>
```

نکته: این نمادها کاراکترهای مستقلی هستند. اگر به محاسبات یا ساختار عددی نیاز دارید، بهتر است مقدار واقعی را جداگانه نگهداری کنید.

### **9.3. Enclosed Alphanumeric**

این دسته شامل حروف و اعدادی است که داخل دایره، مربع یا شکل‌های دیگر قرار گرفته‌اند.

|نماد|توضیح|
|---|---|
|`Ⓐ`|حرف A داخل دایره|
|`Ⓑ`|حرف B داخل دایره|
|`①`|عدد 1 داخل دایره|
|`②`|عدد 2 داخل دایره|
|`🄰`|حرف A داخل مربع|
|`🅐`|حرف A داخل شکل محصور|

مثال:

```
<p>Ⓐ First Option</p>
<p>Ⓑ Second Option</p>
<p>① Step One</p>
<p>② Step Two</p>
```

برای ساخت لیست‌های واقعی بهتر است همچنان از `<ol>` و `<ul>` استفاده کنید و این نمادها را فقط برای نمایش تزئینی به کار ببرید.

### **9.4. Box Drawings**

این دسته شامل کاراکترهایی برای رسم خطوط و ساخت شکل‌های مستطیلی است.

|نماد|کاربرد|
|---|---|
|`┌`|گوشه بالا چپ|
|`┐`|گوشه بالا راست|
|`└`|گوشه پایین چپ|
|`┘`|گوشه پایین راست|
|`├`|اتصال از سمت چپ|
|`┤`|اتصال از سمت راست|
|`┬`|اتصال از بالا|
|`┴`|اتصال از پایین|

مثال:

```
<pre>
┌──────────────┐
│  HTML        │
├──────────────┤
│  CSS         │
├──────────────┤
│  JavaScript  │
└──────────────┘
</pre>
```

این کاراکترها برای ساخت نمودارهای متنی، جداول ساده و نمایش ساختارهای درختی کاربرد دارند.

### **9.5. Block Elements**

نمادهای Block Elements برای ساخت بلوک‌ها و نواحی گرافیکی متنی استفاده می‌شوند.

|نماد|توضیح|
|---|---|
|`▄`|نیمه پایین بلوک|
|`▃`|بلوک پایین|
|`▅`|بلوک پنج‌هشتم|
|`▇`|بلوک هفت‌هشتم|
|`░`|سایه روشن|
|`▒`|سایه متوسط|
|`▓`|سایه تیره|

مثال:

```
<p>Light: ░░░░</p>
<p>Medium: ▒▒▒▒</p>
<p>Dark: ▓▓▓▓</p>
```

این نمادها ممکن است در نمودارهای متنی یا نمایش‌های ساده بصری مفید باشند.

### **9.6. Geometric Shapes**

شکل‌های هندسی در رابط کاربری، نمودارها و نمایش‌های متنی استفاده می‌شوند.

|نماد|توضیح|
|---|---|
|`▣`|مربع دارای جزئیات داخلی|
|`▧`|مربع سایه‌دار|
|`▲`|مثلث پر|
|`△`|مثلث توخالی|
|`◐`|دایره نیمه‌رنگی|
|`◒`|دایره با بخش سایه‌دار|
|`◧`|مربع با بخش سایه‌دار|
|`◪`|مربع با بخش سایه‌دار|

مثال:

```
<p>Filled Triangle: ▲</p>
<p>Outlined Triangle: △</p>
<p>Square: ▣</p>
<p>Half Circle: ◐</p>
```

### **9.7. Miscellaneous Symbols**

نمادهای متفرقه شامل کاراکترهایی با کاربردهای گوناگون هستند.

|نماد|مفهوم|
|---|---|
|`⚖`|ترازو|
|`⚜`|نماد Fleur-de-lis|
|`☘`|شبدر|
|`☊`|نماد گره شمالی|
|`⛋`|نماد خاص|

مثال:

```
<p>Balance: ⚖</p>
<p>Nature: ☘</p>
<p>Symbol: ⚜</p>
```

### **9.8. Dingbats**

Dingbats شامل نمادهای تزئینی و نشانه‌های تصویری است.

|نماد|کاربرد|
|---|---|
|`✀`|نماد قیچی|
|`✇`|نماد تزئینی|
|`✈`|هواپیما|
|`✎`|قلم|
|`✔`|علامت تأیید|
|`✜`|نماد تزئینی|
|`✱`|ستاره تزئینی|

مثال:

```
<p>Completed: ✔</p>
<p>Travel: ✈</p>
<p>Writing: ✎</p>
```

### **9.9. Astrological Symbols**

نمادهای نجومی و سیاره‌ای:

|نماد|نام|
|---|---|
|`☿`|Mercury|
|`♁`|Earth|
|`♃`|Jupiter|
|`♆`|Neptune|
|`☼`|Sun|
|`☽`|Moon|
|`☾`|Crescent Moon|

مثال:

```
<p>Sun: ☼</p>
<p>Moon: ☽</p>
<p>Jupiter: ♃</p>
```

### **9.10. Weather Symbols**

نمادهای مربوط به وضعیت آب‌وهوا:

|نماد|مفهوم|
|---|---|
|`☀`|آفتابی|
|`☁`|ابری|
|`☂`|چتر|
|`☃`|آدم‌برفی|
|`★`|ستاره|
|`☆`|ستاره توخالی|
|`☇`|نماد رعدوبرق|
|`☈`|نماد آب‌وهوایی|

مثال:

```
<p>Sunny: ☀</p>
<p>Cloudy: ☁</p>
<p>Rainy: ☂</p>
<p>Snowy: ☃</p>
```

### **9.11. Musical Symbols**

نمادهای موسیقی:

|نماد|مفهوم|
|---|---|
|`𝄞`|کلید سل|
|`𝄆`|نشانه موسیقی|
|`𝄇`|نشانه موسیقی|
|`♩`|نت سیاه|
|`♪`|نت موسیقی|
|`♫`|دو نت موسیقی|
|`♬`|نت‌های موسیقی|

مثال:

```
<p>Music: ♪ ♫ ♬</p>
<p>Music Clef: 𝄞</p>
```

نکته: نمایش صحیح بعضی از نمادهای موسیقی و نمادهای تخصصی به فونت نصب‌شده و پشتیبانی سیستم‌عامل بستگی دارد.

### **9.12. Domino, Dice, Mahjong و Chess**

Unicode برای بازی‌های مختلف نیز نمادهایی تعریف کرده است.

نمونه‌ها:

|دسته|نمادها|
|---|---|
|Dice|`⚀` `⚁` `⚂` `⚃` `⚄` `⚅`|
|Mahjong|`🀀` `🀁` `🀃` `🀅`|
|Chess|`♔` `♕` `♘` `♖`|
|Playing Cards|`♠` `♣` `♥` `♦`|

مثال:

```
<p>Dice: ⚀ ⚁ ⚂ ⚃ ⚄ ⚅</p>
<p>Chess: ♔ ♕ ♘ ♖</p>
<p>Cards: ♠ ♣ ♥ ♦</p>
```

### **9.13. سایر نمادها**

|دسته|نمونه‌ها|
|---|---|
|Yin Yang|`☯` `☰` `☱` `☲`|
|Recycling|`♲` `♻` `♾`|
|Religion and Life|`☮` `☸` `☣` `♀` `♂`|
|Places and Traffic|`⛱` `⛴` `⚠`|

این دسته‌بندی‌ها نشان می‌دهند که Unicode فقط برای حروف و اعداد نیست؛ بلکه مجموعه گسترده‌ای از نمادهای کاربردی و تصویری را نیز پوشش می‌دهد.

## **10. تفاوت Symbol، Emoji و Icon**

این سه مفهوم گاهی با یکدیگر اشتباه گرفته می‌شوند.

### **Symbol**

Symbol یک نویسه یا نماد متنی است.

مثال:

```
© € ∑ ∞ → ♠
```

### **Emoji**

Emoji نمادهای تصویری هستند که معمولاً برای بیان احساسات، اشیا، فعالیت‌ها و مفاهیم استفاده می‌شوند.

مثال:

```
😀 🚀 ❤️ 🎉 🌍
```

### **Icon**

Icon معمولاً یک عنصر گرافیکی در رابط کاربری است که برای نمایش یک عملیات یا مفهوم استفاده می‌شود.

مثلاً:

- آیکون جست‌وجو
    
- آیکون تنظیمات
    
- آیکون سبد خرید
    
- آیکون منو
    

Iconها می‌توانند با SVG، CSS، فونت آیکون یا کتابخانه‌های مخصوص ساخته شوند.

|ویژگی|Symbol|Emoji|Icon|
|---|---|---|---|
|ماهیت|نویسه متنی|نماد تصویری Unicode|عنصر گرافیکی UI|
|منبع|Unicode|Unicode|SVG، CSS، تصویر و...|
|کاربرد|متن و فرمول|بیان مفهوم و احساس|رابط کاربری|
|وابستگی به فونت|بله|بله|بسته به روش پیاده‌سازی|
|امکان استایل‌دهی|با CSS|با CSS|معمولاً انعطاف‌پذیرتر|

نکته: برای دکمه‌های عملیاتی، بهتر است آیکون همراه با نام یا توضیح دسترس‌پذیر باشد تا کاربران Screen Reader نیز هدف دکمه را متوجه شوند.

## **11. نقش UTF-8 و فونت در نمایش نمادها**

برای نمایش صحیح نمادها، فقط نوشتن کاراکتر در HTML کافی نیست؛ مرورگر باید بتواند آن را رمزگشایی و با فونت مناسب نمایش دهد.

### **11.1. تنظیم UTF-8**

در قسمت `<head>` سند HTML بهتر است Encoding را مشخص کنیم:

```
<head>
  <meta charset="UTF-8">
  <title>HTML Symbols</title>
</head>
```

UTF-8 از مجموعه گسترده‌ای از نویسه‌های Unicode پشتیبانی می‌کند.

### **11.2. نقش فونت**

ممکن است یک نماد در Unicode تعریف شده باشد، اما فونت انتخاب‌شده آن را پشتیبانی نکند.

در این شرایط مرورگر ممکن است:

- نماد را با فونت جایگزین نمایش دهد.
    
- یک مربع خالی نشان دهد.
    
- شکل متفاوتی از نماد را نمایش دهد.
    

مثال CSS:

```
.symbol {
  font-family: "Segoe UI Symbol", sans-serif;
  font-size: 32px;
}
```

نکته: تعیین یک فونت خاص تضمین نمی‌کند که همه دستگاه‌ها همان ظاهر را نمایش دهند. بهتر است برای نمادهای ضروری، نمایش آن‌ها را در چند مرورگر و سیستم‌عامل بررسی کنید.

## **12. مثال عملی: ساخت صفحه نمایش نمادها**

در این مثال یک صفحه HTML می‌سازیم که چند دسته از نمادهای پرکاربرد را نمایش می‌دهد.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HTML Symbols</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
    }

    .symbol-group {
      margin-bottom: 24px;
      padding: 16px;
      border: 1px solid #ddd;
      border-radius: 8px;
    }

    .symbols {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      font-size: 28px;
    }

    .symbol {
      text-align: center;
      min-width: 60px;
    }

    .symbol small {
      display: block;
      font-size: 12px;
    }
  </style>
</head>
<body>

  <h1>HTML Symbols Reference</h1>

  <section class="symbol-group">
    <h2>Currency Symbols</h2>

    <div class="symbols">
      <div class="symbol">
        &euro;
        <small>Euro</small>
      </div>

      <div class="symbol">
        &pound;
        <small>Pound</small>
      </div>

      <div class="symbol">
        &yen;
        <small>Yen</small>
      </div>
    </div>
  </section>

  <section class="symbol-group">
    <h2>Mathematical Symbols</h2>

    <div class="symbols">
      <div class="symbol">
        &sum;
        <small>Sum</small>
      </div>

      <div class="symbol">
        &radic;
        <small>Square Root</small>
      </div>

      <div class="symbol">
        &infin;
        <small>Infinity</small>
      </div>
    </div>
  </section>

  <section class="symbol-group">
    <h2>Arrows</h2>

    <div class="symbols">
      <div class="symbol">
        &larr;
        <small>Left</small>
      </div>

      <div class="symbol">
        &uarr;
        <small>Up</small>
      </div>

      <div class="symbol">
        &rarr;
        <small>Right</small>
      </div>

      <div class="symbol">
        &darr;
        <small>Down</small>
      </div>
    </div>
  </section>

  <section class="symbol-group">
    <h2>Playing Cards</h2>

    <div class="symbols">
      <div class="symbol">
        &spades;
        <small>Spade</small>
      </div>

      <div class="symbol">
        &clubs;
        <small>Club</small>
      </div>

      <div class="symbol">
        &hearts;
        <small>Heart</small>
      </div>

      <div class="symbol">
        &diams;
        <small>Diamond</small>
      </div>
    </div>
  </section>

</body>
</html>
```

در این پروژه:

- از Semantic HTML برای دسته‌بندی محتوا استفاده شده است.
    
- نمادها با Named Entity نمایش داده شده‌اند.
    
- CSS با Flexbox نمادها را مرتب می‌کند.
    
- با `flex-wrap` در عرض کم، نمادها به خط بعد منتقل می‌شوند.
    
- برای هر نماد یک توضیح کوتاه در نظر گرفته شده است.
    

## **13. اشتباهات رایج (Common Mistakes)**

### **اشتباه 1: تصور اینکه همه نمادها Named Entity دارند**

همه نمادهای Unicode نام Entity اختصاصی ندارند.

راه‌حل: از Numeric Character Reference یا کاراکتر مستقیم UTF-8 استفاده کنید.

```
<p>&#8383;</p>
```

### **اشتباه 2: استفاده اشتباه از کد عددی**

برای مثال، کد ده‌دهی و هگزادسیمال را نباید با یکدیگر اشتباه گرفت.

```
<p>&#8364;</p>
<p>&#x20AC;</p>
```

هر دو یورو را نمایش می‌دهند؛ اما ساختار عددی آن‌ها متفاوت است.

### **اشتباه 3: فراموش کردن تنظیم Encoding**

اگر فایل به‌درستی رمزگذاری نشده باشد، ممکن است نمادها خراب نمایش داده شوند.

راه‌حل:

```
<meta charset="UTF-8">
```

### **اشتباه 4: استفاده از نماد به‌جای عنصر معنایی**

مثلاً استفاده از فلش به‌جای لینک یا دکمه:

```
<p>&rarr; Next</p>
```

اگر قرار است کاربر به صفحه بعد برود، بهتر است از لینک استفاده کنید:

```
<a href="next.html">Next &rarr;</a>
```

### **اشتباه 5: تصور اینکه همه دستگاه‌ها نماد را یکسان نمایش می‌دهند**

نمایش نماد به فونت، مرورگر، سیستم‌عامل و پشتیبانی Unicode وابسته است.

راه‌حل: نمادهای مهم را در محیط‌های مختلف آزمایش کنید.

### **اشتباه 6: استفاده از Symbol برای فرمول‌های پیچیده**

چسباندن چند نماد ریاضی کنار هم، ساختار معنایی و چیدمان دقیق فرمول را تضمین نمی‌کند.

راه‌حل: برای فرمول‌های پیشرفته از MathML یا MathJax استفاده کنید.

### **اشتباه 7: استفاده از کاراکترهای تزئینی به‌جای عناصر لیست**

برای ساخت فهرست واقعی از `<ul>` و `<ol>` استفاده کنید، نه صرفاً نمادهایی مانند `①` و `②`.

## **14. نکات کلیدی (Key Notes)**

- HTML Symbols برای نمایش نمادها و نویسه‌های خاص کاربرد دارند.
    
- می‌توان نمادها را مستقیماً با UTF-8 نوشت.
    
- برای نمایش نمادها می‌توان از Named Entity استفاده کرد.
    
- Numeric Character Reference به دو شکل Decimal و Hexadecimal قابل استفاده است.
    
- Unicode استانداردی برای تعریف نویسه‌ها و نمادها است.
    
- UTF-8 روش رمزگذاری رایج برای نویسه‌های Unicode است.
    
- نمادهای پولی، ریاضی، یونانی، فلش‌ها و کارت‌های بازی از دسته‌های پرکاربرد هستند.
    
- همه نمادهای Unicode دارای Named Entity نیستند.
    
- نام Entityها به بزرگی و کوچکی حروف حساس است.
    
- نمایش نمادها به پشتیبانی فونت و مرورگر وابسته است.
    
- Symbol با Emoji و Icon تفاوت دارد.
    
- برای فرمول‌های پیچیده از MathML یا MathJax استفاده کنید.
    
- برای عملیات تعاملی از عناصر معنایی HTML استفاده کنید.
    
- برای نمادهای مهم، دسترس‌پذیری و توضیح متنی را در نظر بگیرید.
    

## **15. واژه‌نامه (Glossary)**

|اصطلاح|معنی|
|---|---|
|HTML Symbols|نمادهای HTML|
|Symbol|نماد|
|Character|نویسه|
|Unicode|استاندارد جهانی نویسه‌ها|
|Code Point|کد اختصاصی نویسه|
|UTF-8|روش رمزگذاری Unicode|
|Named Entity|موجودیت نام‌دار|
|Numeric Character Reference|مرجع عددی نویسه|
|Decimal|مبنای ده‌دهی|
|Hexadecimal|مبنای شانزده|
|Currency Symbol|نماد پولی|
|Mathematical Symbol|نماد ریاضی|
|Greek Letters|حروف یونانی|
|Arrow|فلش|
|Playing Card Symbol|نماد کارت بازی|
|Geometric Shape|شکل هندسی|
|Dingbat|نماد تزئینی|
|Letterlike Symbol|نماد شبیه حرف|
|Number Form|شکل عددی|
|Font|قلم|
|Fallback Font|فونت جایگزین|
|Emoji|شکلک یا نماد تصویری|
|Icon|آیکون رابط کاربری|
|MathML|زبان نشانه‌گذاری ریاضی|
|MathJax|کتابخانه نمایش فرمول ریاضی|

## **16. تمرین‌ها (Exercises)**

### **سطح مقدماتی**

**تمرین 1: نمایش نماد یورو**

یک پاراگراف HTML بنویسید که نماد یورو را با Named Entity نمایش دهد.

**تمرین 2: نمایش نماد Copyright**

نماد Copyright را با سه روش زیر نمایش دهید:

- Unicode مستقیم
    
- Named Entity
    
- Numeric Character Reference
    

**تمرین 3: نمایش فلش‌ها**

چهار فلش اصلی را با Entity مناسب نمایش دهید.

**تمرین 4: نمادهای کارت بازی**

چهار نماد کارت بازی را با Named Entity نمایش دهید.

**تمرین 5: نمایش نمادهای ریاضی**

عبارت‌های زیر را با Entity مناسب نمایش دهید:

```
10 × 5 = 50
10 ÷ 2 = 5
∞
√25
```

### **سطح متوسط**

**تمرین 6: حروف یونانی**

نمادهای Alpha، Beta، Delta و Omega را نمایش دهید. برای Alpha و Beta از حروف کوچک و برای Delta و Omega از حروف بزرگ استفاده کنید.

**تمرین 7: نمادهای مجموعه‌ها**

نمادهای زیر را با Entity مناسب نمایش دهید:

```
A ∈ B
A ∉ C
∀ x
∃ x
```

**تمرین 8: نمادهای پولی**

یک بخش HTML بسازید که قیمت چند محصول را با نمادهای Euro، Pound و Yen نمایش دهد.

**تمرین 9: Box Drawing**

با استفاده از کاراکترهای Box Drawing و عنصر `<pre>` یک کادر متنی بسازید که نام HTML، CSS و JavaScript را نمایش دهد.

**تمرین 10: نمادهای آب‌وهوا**

چهار وضعیت آفتابی، ابری، بارانی و برفی را با نمادهای مناسب نمایش دهید.

### **سطح پیشرفته**

**تمرین 11: صفحه مرجع نمادها**

یک صفحه HTML بسازید که نمادها را در دسته‌بندی‌های زیر نمایش دهد:

- Currency
    
- Mathematics
    
- Greek Letters
    
- Arrows
    
- Playing Cards
    

**تمرین 12: بررسی تفاوت روش‌ها**

برای نماد `€` سه روش نمایش را بنویسید و توضیح دهید چرا خروجی آن‌ها یکسان است.

**تمرین 13: بررسی فونت**

یک صفحه بسازید که چند نماد Unicode را با فونت‌های مختلف نمایش دهد. بررسی کنید آیا ظاهر آن‌ها در مرورگرهای مختلف تغییر می‌کند یا خیر.

**تمرین 14: ساخت Navigation**

یک Navigation ساده طراحی کنید که از فلش‌های چپ و راست در کنار لینک‌های Previous و Next استفاده کند.

**تمرین 15: بررسی دسترس‌پذیری**

یک دکمه با نماد `→` بسازید که برای کاربران Screen Reader نیز دارای نام قابل فهم باشد. توضیح دهید چرا نمایش صرفاً یک فلش کافی نیست.

## **17. پاسخ تمرین‌ها (Exercise Answers)**

### **پاسخ تمرین 1**

```
<p>Price: &euro;50</p>
```

### **پاسخ تمرین 2**

```
<p>©</p>
<p>&copy;</p>
<p>&#169;</p>
```

### **پاسخ تمرین 3**

```
<p>&larr;</p>
<p>&uarr;</p>
<p>&rarr;</p>
<p>&darr;</p>
```

### **پاسخ تمرین 4**

```
<p>&spades;</p>
<p>&clubs;</p>
<p>&hearts;</p>
<p>&diams;</p>
```

### **پاسخ تمرین 5**

```
<p>10 &times; 5 = 50</p>
<p>10 &divide; 2 = 5</p>
<p>&infin;</p>
<p>&radic;25</p>
```

### **پاسخ تمرین 6**

```
<p>&alpha;</p>
<p>&beta;</p>
<p>&Delta;</p>
<p>&Omega;</p>
```

### **پاسخ تمرین 7**

```
<p>A &isin; B</p>
<p>A &notin; C</p>
<p>&forall; x</p>
<p>&exist; x</p>
```

### **پاسخ تمرین 8**

```
<section>
  <h2>Product Prices</h2>

  <p>Product A: &euro;25</p>
  <p>Product B: &pound;40</p>
  <p>Product C: &yen;500</p>
</section>
```

### **پاسخ تمرین 9**

```
<pre>
┌──────────────────┐
│ HTML             │
├──────────────────┤
│ CSS              │
├──────────────────┤
│ JavaScript       │
└──────────────────┘
</pre>
```

### **پاسخ تمرین 10**

```
<ul>
  <li>Sunny: ☀</li>
  <li>Cloudy: ☁</li>
  <li>Rainy: ☂</li>
  <li>Snowy: ☃</li>
</ul>
```

### **پاسخ تمرین 11**

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Symbols Reference</title>
</head>
<body>

  <h1>Symbols Reference</h1>

  <section>
    <h2>Currency</h2>
    <p>&euro; &pound; &yen;</p>
  </section>

  <section>
    <h2>Mathematics</h2>
    <p>&sum; &radic; &infin;</p>
  </section>

  <section>
    <h2>Greek Letters</h2>
    <p>&alpha; &beta; &Delta; &Omega;</p>
  </section>

  <section>
    <h2>Arrows</h2>
    <p>&larr; &uarr; &rarr; &darr;</p>
  </section>

  <section>
    <h2>Playing Cards</h2>
    <p>&spades; &clubs; &hearts; &diams;</p>
  </section>

</body>
</html>
```

### **پاسخ تمرین 12**

```
<p>€</p>
<p>&euro;</p>
<p>&#8364;</p>
```

هر سه روش به یک Code Point در Unicode اشاره می‌کنند؛ بنابراین مرورگر یک نماد یکسان نمایش می‌دهد.

### **پاسخ تمرین 13**

```
<p class="symbol-default">Ω ∑ ∞ €</p>

<p class="symbol-serif">Ω ∑ ∞ €</p>

<style>
  .symbol-default {
    font-family: sans-serif;
    font-size: 32px;
  }

  .symbol-serif {
    font-family: serif;
    font-size: 32px;
  }
</style>
```

با تغییر فونت، ممکن است ظاهر نمادها متفاوت شود.

### **پاسخ تمرین 14**

```
<nav>
  <a href="previous.html">&larr; Previous</a>
  <a href="next.html">Next &rarr;</a>
</nav>
```

### **پاسخ تمرین 15**

```
<button type="button" aria-label="Go to next page">
  &rarr;
</button>
```

ویژگی `aria-label` نام قابل فهمی برای دکمه فراهم می‌کند تا کاربران Screen Reader متوجه عملکرد آن شوند.

## **18. پروژه کوچک (Mini Project)**

**عنوان پروژه: ساخت Unicode Symbols Library**

یک صفحه وب طراحی کنید که به‌عنوان کتابخانه‌ای برای نمایش و معرفی نمادهای Unicode عمل کند.

الزامات پروژه:

1. یک عنوان اصلی برای صفحه ایجاد کنید.
    
2. نمادها را در دسته‌بندی‌های مجزا قرار دهید.
    
3. دسته Currency Symbols را پیاده‌سازی کنید.
    
4. دسته Mathematical Symbols را پیاده‌سازی کنید.
    
5. حروف بزرگ و کوچک یونانی را نمایش دهید.
    
6. فلش‌های اصلی و دوگانه را نمایش دهید.
    
7. نمادهای Playing Cards را اضافه کنید.
    
8. چند نمونه از Geometric Shapes را نمایش دهید.
    
9. برای هر نماد نام و کاربرد آن را بنویسید.
    
10. در صورت امکان Named Entity و Numeric Reference را نیز نمایش دهید.
    
11. برای نمایش کدها از `<pre>` و `<code>` استفاده کنید.
    
12. ساختار HTML را با عناصر Semantic پیاده‌سازی کنید.
    
13. از CSS Grid یا Flexbox برای چیدمان نمادها استفاده کنید.
    
14. صفحه را Responsive طراحی کنید.
    
15. برای نمادهای مهم، توضیحات قابل دسترس برای Screen Reader در نظر بگیرید.
    

## **19. سؤالات مرور و مصاحبه (Review & Interview Questions)**

1. HTML Symbols چیست؟
    
2. چه تفاوتی بین HTML Symbols و HTML Entities وجود دارد؟
    
3. برای نمایش نمادها در HTML چه روش‌هایی وجود دارد؟
    
4. تفاوت Named Entity و Numeric Character Reference چیست؟
    
5. Numeric Character Reference چگونه به دو شکل نوشته می‌شود؟
    
6. برای نمایش نماد Euro از چه Entity استفاده می‌کنیم؟
    
7. نمادهای Mathematical Symbols چه کاربردی دارند؟
    
8. برای نمایش نماد Summation از چه Entity استفاده می‌شود؟
    
9. تفاوت حروف بزرگ و کوچک یونانی در Entityها چیست؟
    
10. چه تفاوتی بین `&Alpha;` و `&alpha;` وجود دارد؟
    
11. برای نمایش فلش راست از چه Entity استفاده می‌کنیم؟
    
12. نمادهای Playing Cards کدام‌اند؟
    
13. Box Drawing Symbols چه کاربردی دارند؟
    
14. Letterlike Symbols چیست؟
    
15. Dingbats چه نوع نمادهایی هستند؟
    
16. تفاوت Symbol و Emoji چیست؟
    
17. تفاوت Emoji و Icon چیست؟
    
18. چرا تنظیم UTF-8 در سند HTML اهمیت دارد؟
    
19. آیا تمام نمادهای Unicode دارای Named Entity هستند؟
    
20. چرا ممکن است بعضی نمادها به شکل مربع خالی نمایش داده شوند؟
    
21. فونت چه نقشی در نمایش نمادهای Unicode دارد؟
    
22. چه تفاوتی بین MathML و HTML Entities وجود دارد؟
    
23. چه زمانی استفاده مستقیم از Unicode مناسب‌تر است؟
    
24. چرا نباید برای ساخت یک دکمه تعاملی فقط به یک نماد فلش اکتفا کنیم؟
    
25. چگونه می‌توان برای یک دکمه دارای نماد، نام قابل دسترس تعریف کرد؟
    

## **20. جمع‌بندی (Summary)**

در این فصل با نحوه نمایش نمادها در HTML آشنا شدیم.

مباحث اصلی:

- مفهوم HTML Symbols.
    
- نمایش نمادها با Unicode مستقیم.
    
- استفاده از Named Entity.
    
- استفاده از Numeric Character Reference.
    
- نمادهای پولی و مالی.
    
- نمادهای ریاضی و مجموعه‌ها.
    
- حروف یونانی بزرگ و کوچک.
    
- فلش‌ها و نمادهای جهت.
    
- نمادهای کارت بازی.
    
- دسته‌بندی‌های مختلف Unicode مانند Box Drawing، Dingbats و Geometric Shapes.
    
- تفاوت Symbol، Emoji و Icon.
    
- نقش UTF-8 و فونت در نمایش صحیح نمادها.
    
- ساخت صفحه مرجع نمادها با HTML و CSS.
    
- نکات مربوط به Accessibility و استفاده معنایی از نمادها.
    

**مهم‌ترین نکته این فصل:** برای نمایش نمادهای خاص در HTML می‌توانید از نویسه مستقیم Unicode، نام Entity یا کد عددی آن استفاده کنید. انتخاب روش مناسب به خوانایی کد، نوع نماد و نیاز پروژه بستگی دارد.

---