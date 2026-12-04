<div dir="rtl" align="right">

# راهنمای توسعه‌دهندگان و یکپارچه‌سازی CityDesign Pay (فارسی)

- محصول: CityDesign Pay
- خانواده API: Merchant API v1
- قرارداد OpenAPI بررسی‌شده: نسخه 1.1.0
- نشانی پایه API عملیاتی: <bdi dir="ltr"><code>https://pay.citydesign.ir</code></bdi>
- مخاطبان: توسعه‌دهندگان افزونه، شرکت‌های نرم‌افزاری و برنامه‌نویسان اتصال‌دهنده

> **اصل تطبیق با قرارداد:** این راهنما بر اساس قرارداد API بررسی‌شده نوشته شده است. اگر بین این راهنما و قرارداد فعلی OpenAPI اختلافی وجود داشت، حدس نزنید و پیش از انتشار اتصال، موضوع را با پیاده‌سازی فعلی API تطبیق دهید. شناسه‌ها و مقادیر نمونه ساختگی هستند.

---

## ۱. معرفی

CityDesign Pay یک رابط برنامه‌نویسی برای اتصال وب‌سایت‌ها، فروشگاه‌های اینترنتی و نرم‌افزارهای کسب‌وکار به فرایند پرداخت فراهم می‌کند.

برنامه‌نویس می‌تواند بدون دسترسی به کد منبع خصوصی یا زیرساخت داخلی سامانه، افزونه، ماژول، SDK یا اتصال اختصاصی خودش را توسعه دهد.

جریان معمول پرداخت:

**جریان معمول پرداخت:**

1. مشتری در وب‌سایت یا اپلیکیشن پذیرنده سفارش را ثبت می‌کند.
2. بک‌اند پذیرنده از طریق افزونه یا اتصال اختصاصی، درخواست پرداخت را به API ارسال می‌کند.
3. مشتری به صفحه پرداخت میزبانی‌شده هدایت می‌شود و پرداخت بانکی را انجام می‌دهد.
4. بک‌اند پذیرنده وضعیت پرداخت را از سمت سرور استعلام می‌کند.
5. پس از تأیید نهایی، سفارش پذیرنده به‌روزرسانی می‌شود.

بک‌اند پذیرنده مسئول ایجاد پرداخت، ذخیره شناسه پرداخت، هدایت مشتری، بررسی وضعیت نهایی و به‌روزرسانی امن سفارش است.

**بازگشت مرورگر، پارامتر URL، رویداد JavaScript یا تصویر رسید به‌تنهایی اثبات پرداخت نیست.**

### پلتفرم‌های قابل اتصال

هر نرم‌افزاری که امکان ارسال درخواست HTTPS و محاسبه HMAC-SHA256 را داشته باشد، می‌تواند به API متصل شود؛ از جمله:

- WordPress و WooCommerce
- Joomla
- WHMCS
- DataLife Engine (DLE)
- Laravel و سایر فریم‌ورک‌های PHP
- Node.js
- Python
- فروشگاه‌های اختصاصی، SaaS، ERP و CRM
- بک‌اند اپلیکیشن‌های موبایل

وجود API به معنی آماده‌بودن افزونه رسمی برای تمام پلتفرم‌ها نیست. هر افزونه باید متناسب با نسخه واقعی پلتفرم مقصد توسعه و آزمایش شود.

## ۲. محیط‌ها و کلیدهای دسترسی

نشانی پایه محیط عملیاتی:

```text
https://pay.citydesign.ir
```

برای هر پذیرنده فقط از نشانی محیط و کلیدهایی استفاده کنید که در اختیار او قرار گرفته است. نام دامنه استیج یا محیط آزمایشی را حدس نزنید و کلید آزمایشی و عملیاتی را با هم استفاده نکنید.

مشخصات دسترسی:

| مورد | کاربرد |
|---|---|
| API Key | شناسایی اعتبارنامه پذیرنده |
| API Secret | کلید محرمانه امضای HMAC؛ فقط سمت سرور |
| Environment | محیط آزمایشی یا عملیاتی |
| Scopes | مجوزهای اختصاص‌یافته به کلید |

اصل حداقل دسترسی را رعایت کنید. مجوزهای موجود در قرارداد بررسی‌شده شامل موارد زیر هستند:

- <bdi dir="ltr"><code>payments.create</code></bdi>
- <bdi dir="ltr"><code>payments.read</code></bdi>
- <bdi dir="ltr"><code>payments.cancel</code></bdi>
- <bdi dir="ltr"><code>sandbox.payments.create</code></bdi>
- <bdi dir="ltr"><code>sandbox.payments.read</code></bdi>
- <bdi dir="ltr"><code>sandbox.payments.simulate</code></bdi>

یک اتصال عملیاتی معمولاً به <bdi dir="ltr"><code>payments.create</code></bdi> و <bdi dir="ltr"><code>payments.read</code></bdi> نیاز دارد. مجوز لغو را فقط در صورت پیاده‌سازی واقعی قابلیت لغو اضافه کنید. عملیات Sandbox به کلید محیط آزمایشی و مجوزهای مربوط به Sandbox نیاز دارد.

کلیدها را در Git، کد فرانت‌اند یا JavaScript مرورگر قرار ندهید.

## ۳. احراز هویت درخواست — HMAC-SHA256

درخواست‌های محافظت‌شده API باید هدرهای زیر را ارسال کنند:

| هدر | توضیح |
|---|---|
| <bdi dir="ltr"><code>X-CDP-Key</code></bdi> | کلید API پذیرنده |
| <bdi dir="ltr"><code>X-CDP-Timestamp</code></bdi> | زمان Unix برحسب ثانیه |
| <bdi dir="ltr"><code>X-CDP-Nonce</code></bdi> | مقدار یکتای درخواست |
| <bdi dir="ltr"><code>X-CDP-Signature</code></bdi> | امضای HMAC-SHA256 به‌صورت Hex |
| <bdi dir="ltr"><code>Content-Type</code></bdi> | برای بدنه JSON برابر <bdi dir="ltr"><code>application/json</code></bdi> |

### ۳.۱ پیام استاندارد امضا

امضای درخواست از ترکیب زیر ساخته می‌شود:

```text
METHOD + "\\n" +
PATH + "\\n" +
TIMESTAMP + "\\n" +
NONCE + "\\n" +
SHA256_RAW_BODY
```

تعریف اجزا:

- METHOD متد HTTP با حروف بزرگ است؛ مانند <bdi dir="ltr"><code>POST</code></bdi>.
- PATH مسیر دقیق API است؛ مانند <bdi dir="ltr"><code>/api/v1/payments</code></bdi>.
- TIMESTAMP دقیقاً همان مقداری است که در هدر ارسال می‌شود.
- NONCE دقیقاً همان مقداری است که در هدر ارسال می‌شود.
- SHA256_RAW_BODY هش SHA-256 هگزادسیمال بدنه خام و دقیق درخواست است. برای بدنه خالی، هش رشته خالی محاسبه می‌شود.

امضای نهایی:

```text
hex(HMAC-SHA256(canonical_message, API_SECRET))
```

پس از محاسبه امضا، JSON را دوباره Decode/Encode یا قالب‌بندی نکنید. بایت‌هایی که امضا می‌شوند باید دقیقاً همان بایت‌هایی باشند که در درخواست HTTP ارسال می‌شوند.

### ۳.۲ Nonce و Timestamp

Nonce باید بین ۱۶ تا ۸۰ کاراکتر باشد و فقط شامل حروف، اعداد، زیرخط یا خط تیره باشد. برای هر درخواست یک Nonce تازه بسازید؛ حتی برای Retry.

Timestamp زمان Unix برحسب ثانیه است. در تنظیمات نمونه بررسی‌شده، بازه اختلاف ساعت ۳۰۰ ثانیه است؛ اما فرض نکنید تمام استقرارها دقیقاً همین تنظیم را دارند. ساعت سرور را همگام نگه دارید.

### ۳.۳ نمونه PHP

```php
<?php
$method = 'POST';
$path = '/api/v1/payments';
$timestamp = (string) time();
$nonce = rtrim(strtr(base64_encode(random_bytes(18)), '+/', '-_'), '=');

$payload = [
    'amount' => 150000,
    'currency' => 'IRR',
    'description' => 'Order 123',
    'return_url' => 'https://shop.example.com/payment/return',
];

$body = json_encode(
    $payload,
    JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
);
if ($body === false) {
    throw new RuntimeException('JSON encoding failed');
}

$canonical = strtoupper($method) . "\n"
    . $path . "\n"
    . $timestamp . "\n"
    . $nonce . "\n"
    . hash('sha256', $body);

$signature = hash_hmac('sha256', $canonical, $apiSecret);

// دقیقاً همین متغیر $body را ارسال کنید؛ دوباره JSON را Encode نکنید.
```

### ۳.۴ نمونه Node.js

```javascript
const crypto = require("node:crypto");

function signRequest({ method, path, timestamp, nonce, rawBody, secret }) {
  const bodyHash = crypto.createHash("sha256")
    .update(rawBody, "utf8").digest("hex");

  const canonical = [
    method.toUpperCase(), path, timestamp, nonce, bodyHash
  ].join("\n");

  return crypto.createHmac("sha256", secret)
    .update(canonical, "utf8").digest("hex");
}

const payload = {
  amount: 150000,
  currency: "IRR",
  description: "Order 123",
  return_url: "https://shop.example.com/payment/return"
};
const rawBody = JSON.stringify(payload);
```

### ۳.۵ نمونه Python

```python
import hashlib, hmac, json, secrets, time

payload = {
    "amount": 150000,
    "currency": "IRR",
    "description": "Order 123",
    "return_url": "https://shop.example.com/payment/return",
}
raw_body = json.dumps(
    payload, ensure_ascii=False, separators=(",", ":")
).encode("utf-8")

method = "POST"
path = "/api/v1/payments"
timestamp = str(int(time.time()))
nonce = secrets.token_urlsafe(18)
body_hash = hashlib.sha256(raw_body).hexdigest()

canonical = (
    method + "\n" + path + "\n" + timestamp + "\n"
    + nonce + "\n" + body_hash
).encode("utf-8")

signature = hmac.new(
    API_SECRET.encode("utf-8"), canonical, hashlib.sha256
).hexdigest()
# دقیقاً بایت‌های raw_body را ارسال کنید.
```

## ۴. ایجاد پرداخت عملیاتی

مسیر:

```http
POST /api/v1/payments
```

مجوز لازم: <bdi dir="ltr"><code>payments.create</code></bdi>

هدر الزامی:

```http
Idempotency-Key: order-123-payment
```

نمونه بدنه:

```json
{
  "amount": 150000,
  "currency": "IRR",
  "description": "Order 123",
  "return_url": "https://shop.example.com/payment/return"
}
```

| فیلد | اجباری | توضیح |
|---|---:|---|
| <bdi dir="ltr"><code>amount</code></bdi> | بله | مبلغ عدد صحیح |
| <bdi dir="ltr"><code>currency</code></bdi> | بله | یکی از <bdi dir="ltr"><code>IRR</code></bdi> یا <bdi dir="ltr"><code>IRT</code></bdi> |
| <bdi dir="ltr"><code>description</code></bdi> | خیر | توضیح تا ۲۵۰ کاراکتر |
| <bdi dir="ltr"><code>return_url</code></bdi> | بله | نشانی HTTPS تأییدشده پذیرنده |
| <bdi dir="ltr"><code>checkout_options</code></bdi> | خیر | تنظیمات اختیاری صفحه پرداخت |

محدوده مبلغ بررسی‌شده برای ایجاد پرداخت عملیاتی از <bdi dir="ltr"><code>100</code></bdi> تا <bdi dir="ltr"><code>100000000000</code></bdi> در واحد پول ارسالی است. نشانی بازگشت باید HTTPS و روی پورت ۴۴۳ باشد، اطلاعات ورود در URL نداشته باشد و دامنه آن برای پذیرنده تأیید شده باشد.

### ۴.۱ Idempotency و جلوگیری از پرداخت تکراری

هدر <bdi dir="ltr"><code>Idempotency-Key</code></bdi> باید بین ۸ تا ۱۰۰ کاراکتر باشد و از حروف، اعداد، نقطه، زیرخط، دونقطه یا خط تیره تشکیل شود.

- برای هر تلاش منطقی پرداخت، یک کلید پایدار انتخاب کنید.
- اگر نتیجه درخواست نامشخص شد، همان کلید و همان بدنه را مجدداً استفاده کنید.
- در هر Retry، Timestamp، Nonce و امضای تازه بسازید.
- فقط برای یک تلاش پرداخت واقعاً جدید، کلید جدید بسازید.
- یک کلید را با بدنه متفاوت استفاده نکنید.

استفاده مجدد از کلید با اثرانگشت درخواست متفاوت، Conflict ایجاد می‌کند. تا مشخص‌شدن نتیجه تلاش قبلی، پرداخت دیگری نسازید.

### ۴.۲ پاسخ ایجاد پرداخت

ایجاد موفق معمولاً پاسخ HTTP <bdi dir="ltr"><code>201</code></bdi> دارد. نمونه شکل پاسخ:

```json
{
  "id": "0123456789abcdef0123456789abcdef",
  "order_code": "12345",
  "status": "pending",
  "amount": 150000,
  "fee_amount": 15000,
  "net_amount": 135000,
  "currency": "IRR",
  "amount_irr": 150000,
  "fee_amount_irr": 15000,
  "net_amount_irr": 135000,
  "display_amount_irt": "15,000",
  "display_currency": "IRT",
  "request_id": "request-example",
  "checkout_url": "https://pay.citydesign.ir/pay/EXAMPLE_TOKEN"
}
```

تمام مقادیر نمونه و ساختگی هستند. شناسه غیرشفاف <bdi dir="ltr"><code>id</code></bdi> را به سفارش پذیرنده متصل و ذخیره کنید. فقط پس از اعتبارسنجی مبدأ HTTPS مورد انتظار CityDesign Pay، مشتری را به <bdi dir="ltr"><code>checkout_url</code></bdi> هدایت کنید.

پاسخ HTTP <bdi dir="ltr"><code>202</code></bdi> ممکن است به معنی بررسی دستی ریسک باشد و به معنی پرداخت موفق نیست. تصمیم مسدودسازی ریسک ممکن است <bdi dir="ltr"><code>403</code></bdi> باشد. در هر دو حالت سفارش را پرداخت‌نشده نگه دارید.

## ۵. قواعد واحد پول

API برای ایجاد پرداخت عملیاتی، <bdi dir="ltr"><code>IRR</code></bdi> و <bdi dir="ltr"><code>IRT</code></bdi> را می‌پذیرد.

- IRR ریال و IRT تومان است.
- ورودی IRT در داخل سامانه به نمایش استاندارد IRR تبدیل می‌شود.
- فیلدهای <bdi dir="ltr"><code>amount</code></bdi>، <bdi dir="ltr"><code>fee_amount</code></bdi> و <bdi dir="ltr"><code>net_amount</code></bdi> با واحد پول درخواست اولیه هستند.
- فیلدهای دارای پسوند <bdi dir="ltr"><code>_irr</code></bdi> مقادیر استاندارد ریالی هستند.
- <bdi dir="ltr"><code>display_amount_irt</code></bdi> صرفاً برای نمایش است.

واحد پول را از تعداد رقم‌های مبلغ حدس نزنید و مبلغ را دوبار تبدیل نکنید. مبلغ و واحد پول پاسخ را با همان واحد سفارش اولیه مقایسه کنید.

## ۶. هدایت مشتری به صفحه پرداخت

پس از دریافت پاسخ معتبر:

۱. موفق‌بودن پاسخ HTTP و ساختار JSON را بررسی کنید.
۲. وجود <bdi dir="ltr"><code>id</code></bdi> و <bdi dir="ltr"><code>checkout_url</code></bdi> را الزامی بدانید.
۳. مبدأ URL پرداخت را اعتبارسنجی کنید.
۴. شناسه پرداخت و ارتباط آن با سفارش را ذخیره کنید.
۵. مشتری را به URL برگشتی هدایت کنید.

مقادیر اختیاری <bdi dir="ltr"><code>checkout_options.redirect_mode</code></bdi> عبارت‌اند از <bdi dir="ltr"><code>manual</code></bdi> و <bdi dir="ltr"><code>auto</code></bdi>؛ مقدار پیش‌فرض <bdi dir="ltr"><code>manual</code></bdi> است.

```json
{
  "checkout_options": {
    "redirect_mode": "manual"
  }
}
```

حالت <bdi dir="ltr"><code>auto</code></bdi> درخواست می‌کند که در صورت وجود دقیقاً یک درگاه فعال و پیکربندی‌شده، هدایت خودکار از صفحه پرداخت میزبانی‌شده با POST محافظت‌شده در برابر CSRF انجام شود. اگر وضعیت آمادگی درگاه مبهم باشد، صفحه پرداخت میزبانی‌شده نمایش داده می‌شود. هدایت خودکار تضمین‌شده نیست.

## ۷. استعلام وضعیت پرداخت

مسیر:

```http
GET /api/v1/payments/{paymentId}
```

مجوز لازم: <bdi dir="ltr"><code>payments.read</code></bdi>

شناسه پرداخت همان شناسه غیرشفاف ۳۲ کاراکتری هگزادسیمال پاسخ ایجاد پرداخت است؛ نه کد سفارش پنج‌رقمی.

پاسخ شامل اطلاعاتی مانند شناسه پرداخت، کد سفارش، مبلغ، کارمزد، خالص، واحد پول، وضعیت، مرجع درگاه و زمان‌ها در صورت وجود است.

### تفسیر وضعیت‌ها

| وضعیت | مفهوم | اقدام پذیرنده |
|---|---|---|
| <bdi dir="ltr"><code>pending</code></bdi> | ایجاد شده، تکمیل نشده | پرداخت‌نشده بماند |
| <bdi dir="ltr"><code>processing</code></bdi> | در حال پردازش | پرداخت‌نشده بماند |
| <bdi dir="ltr"><code>paid</code></bdi> | با موفقیت تأیید شده | پس از اعتبارسنجی تکمیل شود |
| <bdi dir="ltr"><code>failed</code></bdi> | ناموفق | پرداخت‌نشده بماند |
| <bdi dir="ltr"><code>expired</code></bdi> | منقضی | پرداخت‌نشده بماند |
| <bdi dir="ltr"><code>cancelled</code></bdi> | لغوشده | پرداخت‌نشده بماند |

پیش از ثبت سفارش به‌عنوان پرداخت‌شده، همه موارد زیر را بررسی کنید:

- پاسخ معتبر و احراز هویت‌شده API دریافت شده باشد.
- شناسه پاسخ با شناسه ذخیره‌شده سفارش یکسان باشد.
- مبلغ و واحد پول با سفارش اولیه برابر باشد.
- پرداخت متعلق به پذیرنده احراز هویت‌شده با API Key باشد.
- وضعیت دقیقاً <bdi dir="ltr"><code>paid</code></bdi> باشد.
- سفارش قبلاً تکمیل یا تحویل نشده باشد.

بازگشت مرورگر، پارامتر URL، Callback جاوااسکریپت، تصویر رسید یا وب‌هوک تأییدنشده کافی نیست.

## ۸. لغو پرداخت در انتظار

مسیر:

```http
POST /api/v1/payments/{paymentId}/cancel
```

مجوز لازم: <bdi dir="ltr"><code>payments.cancel</code></bdi>

بدنه اختیاری:

```json
{ "reason": "customer_cancelled" }
```

لغو فقط زمانی مجاز است که وضعیت پرداخت <bdi dir="ltr"><code>pending</code></bdi> باشد و درخواست به درگاه آغاز نشده باشد. این عملیات Refund یا برگشت بانکی نیست.

پاسخ‌های معمول:

- <bdi dir="ltr"><code>200</code></bdi>: لغو شده یا قبلاً لغو شده است.
- <bdi dir="ltr"><code>404</code></bdi>: پرداخت در محدوده پذیرنده احراز هویت‌شده یافت نشده است.
- <bdi dir="ltr"><code>409</code></bdi>: پرداخت در حال پردازش است یا درخواست درگاه شروع شده است.
- <bdi dir="ltr"><code>403</code></bdi>: مجوز لغو وجود ندارد.

لغو تکراری ممکن است <bdi dir="ltr"><code>duplicate: true</code></bdi> برگرداند.

## ۹. محیط آزمایشی Sandbox

Endpointهای Sandbox شبیه‌سازی ایزوله هستند و تراکنش بانکی واقعی ایجاد نمی‌کنند. نتیجه Sandbox هرگز نباید باعث تحویل سفارش واقعی مشتری شود.

کلید محیط آزمایشی و مجوزهای Sandbox لازم هستند.

ایجاد:

```http
POST /api/v1/sandbox/payments
```

مجوز: <bdi dir="ltr"><code>sandbox.payments.create</code></bdi>

نمونه:

```json
{
  "order_code": "SHOP-ORDER-123",
  "amount": 150000,
  "currency": "IRR"
}
```

ایجاد پرداخت Sandbox در قرارداد بررسی‌شده فقط IRR را می‌پذیرد.

استعلام:

```http
GET /api/v1/sandbox/payments/{paymentId}
```

مجوز: <bdi dir="ltr"><code>sandbox.payments.read</code></bdi>

شبیه‌سازی:

```http
POST /api/v1/sandbox/payments/{paymentId}/simulate
```

مجوز: <bdi dir="ltr"><code>sandbox.payments.simulate</code></bdi>

نمونه:

```json
{ "outcome": "succeeded" }
```

نتایج پشتیبانی‌شده <bdi dir="ltr"><code>succeeded</code></bdi>، <bdi dir="ltr"><code>failed</code></bdi> و <bdi dir="ltr"><code>timeout</code></bdi> هستند. موفقیت شبیه‌سازی‌شده، پرداخت عملیاتی نیست و تسویه بانکی واقعی ایجاد نمی‌کند.

## ۱۰. وب‌هوک‌ها

وب‌هوک رویدادها را به Endpoint امن HTTPS متعلق به پذیرنده ارسال می‌کند. فعال‌سازی و تنظیم آن باید از مسیر پشتیبانی‌شده تنظیمات پذیرنده انجام شود.

گیرنده وب‌هوک باید:

۱. بدنه خام درخواست را بخواند.
۲. Timestamp و امضا را بررسی کند.
۳. شناسه رویداد و نام رویداد امضاشده را اعتبارسنجی کند.
۴. مالکیت پذیرنده و ساختار داده را بررسی کند.
۵. شناسه تحویل را به‌شکل پایدار و اتمیک Deduplicate کند.
۶. رویداد تأییدشده را پیش از پاسخ موفق، به‌صورت پایدار ذخیره کند.
۷. عملیات تجاری را به‌شکل Idempotent انجام دهد.

هدرهای وب‌هوک:

| هدر | توضیح |
|---|---|
| <bdi dir="ltr"><code>X-CDP-Timestamp</code></bdi> | زمان Unix |
| <bdi dir="ltr"><code>X-CDP-Signature</code></bdi> | امضای HMAC-SHA256 |
| <bdi dir="ltr"><code>X-CDP-Event-Id</code></bdi> | شناسه پایدار تحویل |
| <bdi dir="ltr"><code>X-CDP-Event</code></bdi> | نام رویداد |

پیام استاندارد امضا:

```text
TIMESTAMP + "\\n" + EVENT_ID + "\\n" + RAW_BODY
```

امضا:

```text
hex(HMAC-SHA256(canonical_message, WEBHOOK_SECRET))
```

برخلاف امضای درخواست API، امضای وب‌هوک شامل متد HTTP یا مسیر نیست. بدنه خام و شناسه رویداد موجود در هدر امضاشده را دقیقاً بررسی کنید.

### نمونه بررسی وب‌هوک در PHP

```php
<?php
$rawBody = file_get_contents('php://input') ?: '';
$timestamp = $_SERVER['HTTP_X_CDP_TIMESTAMP'] ?? '';
$eventId = $_SERVER['HTTP_X_CDP_EVENT_ID'] ?? '';
$signature = strtolower($_SERVER['HTTP_X_CDP_SIGNATURE'] ?? '');
$eventHeader = $_SERVER['HTTP_X_CDP_EVENT'] ?? '';

if (!ctype_digit($timestamp)
    || abs(time() - (int)$timestamp) > 300
    || !preg_match('/^[a-f0-9]{64}$/', $signature)) {
    http_response_code(400);
    exit;
}

$canonical = $timestamp . "\n" . $eventId . "\n" . $rawBody;
$expected = hash_hmac('sha256', $canonical, $webhookSecret);

if (!hash_equals($expected, $signature)) {
    http_response_code(401);
    exit;
}

$event = json_decode($rawBody, true);
if (!is_array($event) || ($event['event'] ?? '') !== $eventHeader) {
    http_response_code(422);
    exit;
}

// مالکیت پذیرنده و ساختار داده را بررسی کنید؛
// شناسه رویداد را به‌شکل اتمیک ذخیره کنید؛
// پردازش Idempotent را در صف قرار دهید؛ سپس پاسخ موفق بدهید.
```

این قطعه فقط الگوی بررسی امضاست و یک گیرنده کامل عملیاتی نیست. سیاست واقعی بازه زمانی تنظیم‌شده را اعمال کنید. شناسه رویداد را با قید یکتا یا روش اتمیک معادل ذخیره کنید. فقط پس از پذیرش پایدار رویداد پاسخ 2xx بدهید. تحویل تکراری نباید باعث تکرار تکمیل سفارش یا اثر مالی شود.

فهرست رویدادهای موجود در Registry بررسی‌شده:

```text
payment.paid
payment.failed
payment.expired
payment.cancelled
payment.reversed
dispute.created
dispute.evidence_submitted
dispute.status_changed
settlement.created
settlement.paid
settlement.failed
reconciliation.mismatch
merchant.status_changed
api_key.rotated
```

دردسترس‌بودن هر رویداد به عملیات مربوط و تنظیمات پذیرنده بستگی دارد؛ فرض نکنید تمام رویدادها برای همه پرداخت‌ها ارسال می‌شوند.

Worker بررسی‌شده برای تحویل وب‌هوک از رکوردهای پایگاه داده و Lease، Retry با فاصله افزایشی، حداکثر ۱۲ تلاش، Lease سه‌دقیقه‌ای، بازیابی Lease منقضی، مقصد HTTPS، بررسی DNS و محدودسازی مقصد به IP عمومی معتبر و غیرفعال‌بودن Redirect استفاده می‌کند. این موارد مشاهدات پیاده‌سازی فعلی‌اند و ممکن است تغییر کنند؛ پیش از اتکا به زمان‌بندی عملیاتی، قرارداد و استقرار جاری را بررسی کنید.

## ۱۱. خطاها و سیاست Retry

API خطاها را به‌صورت JSON و معمولاً با فیلد <bdi dir="ltr"><code>error</code></bdi> برمی‌گرداند.

| HTTP | مفهوم | اقدام |
|---|---|---|
| <bdi dir="ltr"><code>200</code></bdi> | استعلام یا عملیات موفق | داده پاسخ را اعتبارسنجی کنید |
| <bdi dir="ltr"><code>201</code></bdi> | منبع ایجاد شد | شناسه‌ها را ذخیره کنید |
| <bdi dir="ltr"><code>202</code></bdi> | بررسی دستی ریسک | سفارش را پرداخت‌نشده نگه دارید |
| <bdi dir="ltr"><code>400</code></bdi> | داده درخواست نامعتبر یا ناقص | درخواست را اصلاح کنید |
| <bdi dir="ltr"><code>401</code></bdi> | خطای احراز هویت یا امضا | کلید، Secret، زمان، Nonce و بدنه خام را بررسی کنید |
| <bdi dir="ltr"><code>403</code></bdi> | محدودیت مجوز، محیط یا سیاست | مجوز و محیط را بررسی کنید |
| <bdi dir="ltr"><code>404</code></bdi> | منبع در محدوده پذیرنده یافت نشد | شناسه و پذیرنده را بررسی کنید |
| <bdi dir="ltr"><code>409</code></bdi> | Replay، تعارض Idempotency یا لغو ناایمن | مطابق عملیات بازیابی کنید |
| <bdi dir="ltr"><code>422</code></bdi> | خطای اعتبارسنجی | فیلدها را اصلاح کنید |
| <bdi dir="ltr"><code>429</code></bdi> | محدودیت نرخ درخواست | با فاصله افزایشی Retry کنید |
| <bdi dir="ltr"><code>500</code></bdi> | خطای داخلی | نتیجه پرداخت را نامشخص فرض کنید |

شناسه‌های خطای شناخته‌شده:

```text
missing_auth_headers
timestamp_out_of_range
invalid_merchant_key
api_key_environment_mismatch
insufficient_scope
invalid_signature
replayed_nonce
rate_limit_exceeded
idempotency_key_required
sandbox_requires_test_key
payment_not_found
payment_cancel_not_safe
```

خطاهای ناشناخته را نیز به‌شکل امن مدیریت کنید.

اگر نتیجه ایجاد پرداخت نامشخص بود، همان Idempotency-Key و بدنه یکسان را دوباره استفاده کنید، اما Timestamp، Nonce و امضای تازه بسازید. اگر شناسه پرداخت را دارید، پیش از هر اقدام دیگر وضعیت آن را استعلام کنید. پرداخت دیگری را بدون بررسی ایجاد نکنید.

## ۱۲. ساخت افزونه CMS

منطق اتصال API را از منطق سفارش و پلتفرم جدا نگه دارید.

ساختار پیشنهادی:

```text
integration/
  config/
  src/
    ApiClient
    HmacSigner
    PaymentService
    PaymentStatusVerifier
    WebhookVerifier
    OrderMapper
  controllers/
    PaymentStart
    PaymentReturn
    WebhookReceiver
  admin/
    SettingsPage
    DiagnosticPage
  tests/
    Authentication
    PaymentCreation
    StatusVerification
    Webhook
    Idempotency
```

چرخه پیشنهادی پرداخت:

۱. سفارش پذیرنده را بارگذاری و اعتبارسنجی کنید.
۲. مبلغ و واحد پول را بدون تبدیل دوباره مشخص کنید.
۳. برای تلاش پرداخت یک Idempotency-Key پایدار بسازید.
۴. پرداخت را از سمت سرور ایجاد کنید.
۵. شناسه پرداخت و ارتباط آن با سفارش را ذخیره کنید.
۶. مشتری را به URL پرداخت معتبر هدایت کنید.
۷. هنگام بازگشت مرورگر، وضعیت را از API و سمت سرور استعلام کنید.
۸. شناسه، مبلغ، واحد پول، پذیرنده و وضعیت را بررسی کنید.
۹. فقط پس از تأیید <bdi dir="ltr"><code>paid</code></bdi> و فقط یک بار سفارش را تکمیل کنید.
۱۰. وب‌هوک امضاشده را به‌شکل Idempotent پردازش کنید.

### WordPress و WooCommerce

کلیدها را سمت سرور ذخیره کنید. دسترسی صفحه تنظیمات را به مدیر مجاز محدود کنید. از HTTP API وردپرس یا کلاینت امن استفاده کنید. در WooCommerce شناسه پرداخت را در متادیتای سفارش ذخیره کنید و فقط پس از استعلام احراز هویت‌شده، <bdi dir="ltr"><code>payment_complete</code></bdi> را فراخوانی کنید. برای همگام‌سازی غیرهم‌زمان از وب‌هوک استفاده کنید. Secret را در JavaScript یا پاسخ REST قرار ندهید.

### Joomla

از معماری Plugin/Component پشتیبانی‌شده استفاده کنید. اعتبارنامه‌ها را محافظت کنید، از HTTP Client جوملا استفاده کنید، مجوز مدیر و کنترل CSRF را رعایت کنید و پیش از تغییر سفارش، وضعیت را سمت سرور تأیید کنید.

### WHMCS

چرخه عمر ماژول درگاه نسخه نصب‌شده WHMCS را رعایت کنید. شناسه پرداخت را به فاکتور/تراکنش متصل کنید. فقط پس از استعلام احراز هویت‌شده، فاکتور را پرداخت‌شده کنید. پردازش Callback باید در برابر اجرای تکراری ایمن باشد.

### DataLife Engine و IMP Pay

سورس یک Connector برای IMP Pay در سورس برنامه CityDesign Pay وجود دارد. جریان موردنظر:

```text
IMP Pay -> CityDesign Pay API -> Hosted Checkout
        -> درگاه پیکربندی‌شده -> استعلام احراز هویت‌شده
        -> IMP Pay
```

مسیر دقیق کشف درگاه به هسته IMP Pay نصب‌شده بستگی دارد. پیش از انتخاب مسیر نصب یا تغییر جدول‌های خصوصی سفارش، نسخه واقعی هسته نصب‌شده را بررسی کنید. صندوق ورودی مستقل وب‌هوک می‌تواند رویداد امضاشده را پایدار دریافت کند، اما حدس نمی‌زند و مستقیماً جدول‌های خصوصی IMP Pay را تغییر نمی‌دهد. سازگاری زنده باید روی نصب واقعی تأیید شود.

### Laravel، PHP، Node.js و Python

از کلاینت API سمت سرور، امضای بدنه خام، Nonce تازه، Idempotency پایدار، استعلام احراز هویت‌شده، بررسی امضای وب‌هوک و Deduplication پایدار استفاده کنید. مرورگر و اپلیکیشن موبایل باید با بک‌اند پذیرنده ارتباط داشته باشند و نباید API Secret را دریافت کنند.

## ۱۳. چک‌لیست تست

پیش از انتشار افزونه موارد زیر را آزمایش کنید:

**احراز هویت**
- کلید و Secret معتبر و نامعتبر
- Timestamp خارج از بازه مجاز
- Nonce تکراری
- امضای نامعتبر
- متد یا مسیر اشتباه در پیام استاندارد
- تغییر بدنه پس از امضا
- مجوز ناکافی
- عدم تطابق محیط

**ایجاد پرداخت**
- درخواست معتبر و فیلدهای ناقص/نامعتبر
- حداقل و حداکثر مبلغ و واحد پول پشتیبانی‌نشده
- Return URL تأییدنشده یا نامعتبر
- Idempotency-Key مفقود
- Retry با کلید و بدنه یکسان
- تعارض کلید با بدنه متفاوت
- پاسخ بررسی ریسک و مسدودسازی

**استعلام و لغو**
- وضعیت‌های pending، processing، paid، failed، expired و cancelled
- شناسه ناشناخته یا متعلق به پذیرنده دیگر
- مغایرت مبلغ یا واحد پول
- بازگشت تکراری مرورگر
- لغو پیش و پس از آغاز درخواست درگاه

**Sandbox**
- ایجاد، استعلام و شبیه‌سازی تمام نتایج پشتیبانی‌شده
- عدم تطابق کلید عملیاتی و آزمایشی
- شبیه‌سازی تکراری و رفتار وضعیت نهایی

**وب‌هوک**
- امضای معتبر و نامعتبر
- Timestamp منقضی
- تغییر بدنه یا شناسه رویداد
- تحویل تکراری
- رویداد ناشناخته و Payload نامعتبر
- خطای ذخیره‌سازی پایدار و Retry
- Timeout گیرنده و تحویل مجدد

**آمادگی عملیاتی**
- نبود Secret در فرانت‌اند و لاگ
- فعال‌بودن بررسی TLS
- اعتبارسنجی مبدأ صفحه پرداخت
- عدم تأیید پرداخت صرفاً با مرورگر
- جلوگیری از تکمیل تکراری سفارش
- مدیریت امن Timeout و Retry
- مقایسه صحیح مبلغ و واحد پول

تست Sandbox مجوز بانکی یا تسویه عملیاتی را تأیید نمی‌کند.

## ۱۴. الزامات امنیتی

- API Secret و Webhook Secret فقط سمت سرور نگهداری شوند.
- از HTTPS و اعتبارسنجی گواهی TLS استفاده کنید.
- بررسی گواهی را غیرفعال نکنید.
- دقیقاً بایت‌های بدنه خام را امضا کنید.
- برای هر درخواست Nonce تازه بسازید.
- برای ایجاد پرداخت Idempotency اعمال کنید.
- امضای وب‌هوک را با مقایسه زمان‌ثابت بررسی کنید.
- رویدادها را به‌شکل پایدار Deduplicate کنید.
- مالکیت پذیرنده و ساختار Payload را اعتبارسنجی کنید.
- Secret، هدر احراز هویت، اطلاعات بانکی یا داده غیرضروری مشتری را لاگ نکنید.
- فقط داده‌های تشخیصی امن مانند Request ID، وضعیت HTTP، شناسه خطا، Payment ID و تعداد Retry را ثبت کنید.

## ۱۵. نسخه‌بندی و پشتیبانی

مسیر API بررسی‌شده <bdi dir="ltr"><code>/api/v1</code></bdi> و نسخه قرارداد OpenAPI بررسی‌شده <bdi dir="ltr"><code>1.1.0</code></bdi> است.

کد ارتباط با API را از منطق CMS جدا نگه دارید. فیلدهای ناشناخته پاسخ را بدون خطا مدیریت کنید. به فیلدهای داخلی مستندن‌شده‌نشده وابسته نشوید. پیش از ارتقا، قرارداد جاری را بررسی کنید.

برای گزارش مشکل، نام و نسخه افزونه، نسخه CMS و Runtime، محیط، مسیر Endpoint، متد، وضعیت HTTP، خطای پاک‌سازی‌شده، Request ID و مراحل بازتولید را ارسال کنید. هرگز API Secret، Webhook Secret، اطلاعات ورود مشتری یا اطلاعات واقعی پرداخت را عمومی نکنید.

## ۱۶. وضعیت اتصال پلتفرم‌ها

| پلتفرم | امکان اتصال به API | وضعیت بسته افزونه در سورس بررسی‌شده |
|---|---|---|
| WordPress | بله | افزونه بسته‌بندی‌شده تأیید نشده |
| WooCommerce | بله | افزونه بسته‌بندی‌شده تأیید نشده |
| Joomla | بله | افزونه بسته‌بندی‌شده تأیید نشده |
| WHMCS | بله | ماژول بسته‌بندی‌شده تأیید نشده |
| DLE / IMP Pay | بله | سورس Connector موجود؛ نصب و سازگاری زنده نیازمند بررسی |
| Laravel | بله | اتصال اختصاصی |
| Node.js | بله | اتصال اختصاصی |
| Python | بله | اتصال اختصاصی |
| نرم‌افزار اختصاصی | بله | پیاده‌سازی بر اساس قرارداد API |

وجود راهنمای اتصال به معنی تأیید رسمی تمام نسخه‌های یک پلتفرم نیست.

## ۱۷. محدوده استفاده و محرمانگی

این سند رابط عمومی اتصال پذیرندگان را توضیح می‌دهد و به معنی اعطای دسترسی به کد منبع CityDesign Pay، پایگاه داده خصوصی، زیرساخت داخلی، کلیدهای پذیرندگان، اطلاعات بانکی یا داده مشتریان نیست.

توسعه‌دهندگان فقط باید از اعتبارنامه‌های مجاز خود و عملیات مستند API استفاده کنند.

---

## Quick reference / خلاصه سریع

## خلاصه سریع

1. <bdi dir="ltr">Obtain authorized merchant credentials.</bdi>

   دریافت کلیدهای مجاز پذیرنده

2. <bdi dir="ltr">Sign the exact request body with HMAC-SHA256.</bdi>

   امضای دقیق بدنه درخواست با HMAC-SHA256

3. <bdi dir="ltr">Create payment with an Idempotency-Key.</bdi>

   ایجاد پرداخت با کلید جلوگیری از درخواست تکراری

4. <bdi dir="ltr">Save payment ID and redirect to checkout_url.</bdi>

   ذخیره شناسه پرداخت و هدایت مشتری به صفحه پرداخت

5. <bdi dir="ltr">Verify status server-side.</bdi>

   استعلام وضعیت از سمت سرور

6. <bdi dir="ltr">Match payment ID, amount and currency.</bdi>

   تطبیق شناسه پرداخت، مبلغ و واحد پول

7. <bdi dir="ltr">Fulfill only after confirmed paid status.</bdi>

   تکمیل سفارش فقط پس از تأیید وضعیت پرداخت

8. <bdi dir="ltr">Verify and deduplicate signed webhooks.</bdi>

   بررسی امضای وب‌هوک و جلوگیری از پردازش تکراری

**Source of truth / مرجع نهایی وضعیت پرداخت:** authenticated server-side payment status.  
**مرجع نهایی وضعیت پرداخت:** استعلام احراز هویت‌شده سمت سرور؛ نه بازگشت مرورگر و نه وب‌هوک تأییدنشده.

---

CityDesign Pay — Developer Documentation  
Maintained by CityDesign · https://pay.citydesign.ir  
GitHub: https://github.com/MortezaAfshari/citydesign-pay-docs

</div>
