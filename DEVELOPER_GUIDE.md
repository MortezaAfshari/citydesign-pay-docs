# CityDesign Pay — Developer Integration Guide
# راهنمای توسعه‌دهندگان و یکپارچه‌سازی CityDesign Pay

**English | فارسی**

- Product: CityDesign Pay
- API family: Merchant API v1
- OpenAPI contract reviewed: 3.1 / version 1.1.0
- Live API base URL: \`https://pay.citydesign.ir\`
- Document status: Public developer guide draft
- Audience: Plugin authors, software vendors and integration developers

> **Contract-first rule:** This guide describes the reviewed API contract. If this guide and the current OpenAPI contract disagree, do not guess. Confirm the discrepancy against the current API implementation before shipping an integration. Examples use fictional identifiers and values.

---

# PART I — ENGLISH

## 1. Overview

CityDesign Pay provides a merchant-facing payment API for websites, online stores and business applications. Developers can build their own plugins, modules, SDKs and backend integrations without accessing the payment platform's private source code or infrastructure.

Typical flow:

\`\`\`text
Customer -> Merchant website/app -> Merchant backend/plugin
         -> CityDesign Pay API -> Hosted checkout -> Configured gateway
         -> Server-side status verification -> Merchant order update
\`\`\`

The merchant backend is responsible for creating the payment, storing its identifier, redirecting the customer, verifying the final state and updating the merchant order safely.

A browser redirect, query parameter, JavaScript event or customer screenshot is never proof of payment.

### Integration targets

The API can be used by any server-side application capable of HTTPS and HMAC-SHA256, including:

- WordPress and WooCommerce
- Joomla
- WHMCS
- DataLife Engine (DLE)
- Laravel and other PHP frameworks
- Node.js applications
- Python applications
- Custom shopping carts, SaaS, ERP and CRM systems
- Mobile application backends

The existence of an API does not mean an official packaged plugin exists for every platform. Each connector must be developed and tested against the target platform's actual version and lifecycle.

## 2. Environments and credentials

Live API base URL:

\`\`\`text
https://pay.citydesign.ir
\`\`\`

Use only the environment URL and credentials issued for the merchant. Do not guess staging hostnames or mix test and live credentials.

Credentials consist of:

| Item | Purpose |
|---|---|
| API Key | Identifies the merchant credential |
| API Secret | HMAC signing secret; keep server-side |
| Environment | Test or live |
| Scopes | Permissions granted to the credential |

Use least privilege. Relevant scopes in the reviewed contract include:

- \`payments.create\`
- \`payments.read\`
- \`payments.cancel\`
- \`sandbox.payments.create\`
- \`sandbox.payments.read\`
- \`sandbox.payments.simulate\`

A live integration generally needs \`payments.create\` and \`payments.read\`. Add cancellation only if the integration implements it. Sandbox operations require a test-environment key and their respective sandbox scopes.

Never commit credentials to Git, place them in frontend code, or expose them through browser JavaScript.

## 3. Request authentication — HMAC-SHA256

Protected API requests use these headers:

| Header | Meaning |
|---|---|
| \`X-CDP-Key\` | Merchant API Key |
| \`X-CDP-Timestamp\` | Unix timestamp in seconds |
| \`X-CDP-Nonce\` | Unique request nonce |
| \`X-CDP-Signature\` | Hexadecimal HMAC-SHA256 signature |
| \`Content-Type\` | \`application/json\` for JSON bodies |

### 3.1 Canonical message

The request signature is calculated from:

\`\`\`text
METHOD + "\\n" +
PATH + "\\n" +
TIMESTAMP + "\\n" +
NONCE + "\\n" +
SHA256_RAW_BODY
\`\`\`

Where:

- METHOD is uppercase, e.g. \`POST\`.
- PATH is the exact API path, e.g. \`/api/v1/payments\`.
- TIMESTAMP is exactly the value sent in the header.
- NONCE is exactly the value sent in the header.
- SHA256_RAW_BODY is the lowercase hexadecimal SHA-256 digest of the exact raw body bytes. For an empty body, hash the empty byte string.

The signature is:

\`\`\`text
hex(HMAC-SHA256(canonical_message, API_SECRET))
\`\`\`

Do not decode/re-encode JSON after signing. The bytes used for signing must be identical to the bytes sent over HTTP.

### 3.2 Nonce and timestamp

The nonce must be 16–80 characters and contain only letters, digits, underscore or hyphen. Generate a fresh nonce for every request, including retries.

The timestamp is Unix seconds. The reviewed example configuration uses a 300-second clock-skew window; do not assume every deployment has the same setting. Keep the server clock synchronized.

### 3.3 PHP example

\`\`\`php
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

// Send this exact $body string. Do not encode it again.
\`\`\`

### 3.4 Node.js example

\`\`\`javascript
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
\`\`\`

### 3.5 Python example

\`\`\`python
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
# Send the exact raw_body bytes used above.
\`\`\`

## 4. Create a live payment

Endpoint:

\`\`\`http
POST /api/v1/payments
\`\`\`

Required scope: \`payments.create\`

Required header:

\`\`\`http
Idempotency-Key: order-123-payment
\`\`\`

Example body:

\`\`\`json
{
  "amount": 150000,
  "currency": "IRR",
  "description": "Order 123",
  "return_url": "https://shop.example.com/payment/return"
}
\`\`\`

| Field | Required | Notes |
|---|---:|---|
| \`amount\` | Yes | Integer amount |
| \`currency\` | Yes | \`IRR\` or \`IRT\` |
| \`description\` | No | Up to 250 characters |
| \`return_url\` | Yes | Verified merchant HTTPS URL |
| \`checkout_options\` | No | Optional checkout behavior |

The reviewed live amount range is \`100\` through \`100000000000\` in the supplied currency. Return URLs must use HTTPS on port 443, contain no embedded credentials and use a hostname verified for the merchant.

### 4.1 Idempotency

The \`Idempotency-Key\` must be 8–100 characters and use letters, digits, dot, underscore, colon or hyphen.

- Use a stable key for one logical payment attempt.
- Retry an uncertain request with the same key and identical payload.
- Generate a fresh timestamp, nonce and signature for every retry.
- Use a new key only for a genuinely new payment attempt.
- Never reuse a key with a different payload.

Reusing a key with a different request fingerprint results in a conflict. Do not create another payment until the earlier attempt is understood.

### 4.2 Response

A successful creation normally returns HTTP \`201\`. A representative response shape is:

\`\`\`json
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
\`\`\`

All values are fictional. Save the opaque \`id\` against the merchant order. Redirect the customer to the returned \`checkout_url\` only after validating that it uses the expected CityDesign Pay HTTPS origin.

HTTP \`202\` may indicate manual risk review; it is not a paid payment. A blocked risk decision may return \`403\`. Keep the merchant order unpaid in either case.

## 5. Currency rules

The API accepts \`IRR\` and \`IRT\` for live payment creation.

- IRR is Rial; IRT is Toman.
- The API converts IRT input to its canonical IRR representation.
- \`amount\`, \`fee_amount\` and \`net_amount\` use the original request currency.
- \`amount_irr\`, \`fee_amount_irr\` and \`net_amount_irr\` are canonical Rial values.
- \`display_amount_irt\` is display-only.

Never infer currency from digit count and never convert an amount twice. Compare the returned amount and currency with the original order in the same unit.

## 6. Checkout redirect

After a valid creation response:

1. Validate the HTTP response and JSON structure.
2. Require a payment \`id\` and \`checkout_url\`.
3. Validate the checkout URL origin.
4. Save the payment ID and merchant order association.
5. Redirect the customer to the checkout URL.

Optional \`checkout_options.redirect_mode\` values are \`manual\` and \`auto\`; the default is \`manual\`.

\`\`\`json
{
  "checkout_options": {
    "redirect_mode": "manual"
  }
}
\`\`\`

The \`auto\` mode requests automatic forwarding from hosted checkout through a CSRF-protected POST when exactly one enabled and configured gateway is available. If gateway readiness is ambiguous, hosted checkout remains in place. Automatic forwarding is not guaranteed.

## 7. Retrieve payment status

Endpoint:

\`\`\`http
GET /api/v1/payments/{paymentId}
\`\`\`

Required scope: \`payments.read\`

The payment ID is the opaque 32-character hexadecimal identifier returned by payment creation, not the five-digit order code.

The response contains payment data, including the ID, order code, amount, fee, net amount, currency, status, gateway reference and timestamps where available.

### Status handling

| Status | Meaning | Merchant action |
|---|---|---|
| \`pending\` | Created, not completed | Keep unpaid |
| \`processing\` | Processing | Keep unpaid |
| \`paid\` | Successfully confirmed | Validate, then fulfill |
| \`failed\` | Failed | Keep unpaid |
| \`expired\` | Expired | Keep unpaid |
| \`cancelled\` | Cancelled | Keep unpaid |

Before marking an order paid, verify all of the following:

- The authenticated API response is valid.
- Returned payment ID matches the ID saved for this order.
- Amount and currency match the original order.
- The payment belongs to the merchant authenticated by the API key.
- Status is exactly \`paid\`.
- The order has not already been fulfilled.

A browser return, query parameter, JavaScript callback, screenshot or unverified webhook is insufficient.

## 8. Cancel an eligible pending payment

Endpoint:

\`\`\`http
POST /api/v1/payments/{paymentId}/cancel
\`\`\`

Required scope: \`payments.cancel\`

Optional body:

\`\`\`json
{ "reason": "customer_cancelled" }
\`\`\`

Cancellation is allowed only while the payment is \`pending\` and no gateway request has started. It is not a refund or bank reversal.

Typical outcomes:

- \`200\`: cancelled or already cancelled.
- \`404\`: payment not found within the authenticated merchant.
- \`409\`: processing or gateway request already started.
- \`403\`: missing permission.

A repeated cancellation may return \`duplicate: true\`.

## 9. Sandbox

Sandbox endpoints are isolated simulations, not real bank transactions. They must never authorize fulfillment of a real customer order.

Test-environment key and sandbox scopes are required.

Create:

\`\`\`http
POST /api/v1/sandbox/payments
\`\`\`

Scope: \`sandbox.payments.create\`

Example:

\`\`\`json
{
  "order_code": "SHOP-ORDER-123",
  "amount": 150000,
  "currency": "IRR"
}
\`\`\`

Sandbox creation currently accepts IRR only.

Retrieve:

\`\`\`http
GET /api/v1/sandbox/payments/{paymentId}
\`\`\`

Scope: \`sandbox.payments.read\`

Simulate:

\`\`\`http
POST /api/v1/sandbox/payments/{paymentId}/simulate
\`\`\`

Scope: \`sandbox.payments.simulate\`

Example:

\`\`\`json
{ "outcome": "succeeded" }
\`\`\`

Supported outcomes: \`succeeded\`, \`failed\`, \`timeout\`. A simulated success is not a live paid transaction and does not create a real bank settlement.

## 10. Webhooks

Webhooks deliver events to a merchant-controlled HTTPS endpoint. Enable and configure them through the merchant's supported configuration workflow.

The receiver must:

1. Read the raw request body.
2. Validate timestamp and signature.
3. Validate the signed event ID and event name.
4. Validate the merchant and payload.
5. Deduplicate delivery IDs durably.
6. Persist the verified event before acknowledging.
7. Process business actions idempotently.

Webhook headers:

| Header | Meaning |
|---|---|
| \`X-CDP-Timestamp\` | Unix timestamp |
| \`X-CDP-Signature\` | Hex HMAC-SHA256 |
| \`X-CDP-Event-Id\` | Stable delivery identifier |
| \`X-CDP-Event\` | Event name |

Canonical message:

\`\`\`text
TIMESTAMP + "\\n" + EVENT_ID + "\\n" + RAW_BODY
\`\`\`

Signature:

\`\`\`text
hex(HMAC-SHA256(canonical_message, WEBHOOK_SECRET))
\`\`\`

Unlike API request signing, webhook signing does not include HTTP method or path. Verify the exact raw body and the event ID supplied in the signed header.

### PHP verification outline

\`\`\`php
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

// Validate merchant and schema; persist event ID atomically;
// enqueue idempotent business processing; then acknowledge.
\`\`\`

This is a verification outline, not a complete production receiver. Apply the actual configured timestamp policy. Store event IDs with a unique constraint or equivalent atomic mechanism. Return 2xx only after durable acceptance. Duplicate accepted deliveries must not repeat fulfillment or financial side effects.

The reviewed event registry includes:

\`\`\`text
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
\`\`\`

Event availability depends on the underlying operation and merchant configuration; do not assume every event is emitted for every payment.

The reviewed delivery worker uses database-backed records and leases, exponential retry, up to 12 attempts, a three-minute worker lease, expired-lease recovery, HTTPS-only destinations, public-address DNS validation/pinned resolution and disabled redirects. These are implementation observations and may change; verify the current contract and deployment before relying on operational timing.

## 11. Errors and retry policy

The API returns JSON errors, commonly with an \`error\` identifier.

| HTTP | Meaning | Action |
|---|---|---|
| \`200\` | Successful lookup/operation | Validate data |
| \`201\` | Resource created | Persist identifiers |
| \`202\` | Manual risk review | Keep unpaid |
| \`400\` | Invalid/missing request data | Correct request |
| \`401\` | Authentication/signature failure | Check key, secret, timestamp, nonce and raw body |
| \`403\` | Scope/environment/policy restriction | Check permissions and environment |
| \`404\` | Resource not found in merchant scope | Check saved ID and merchant |
| \`409\` | Replay, idempotency conflict or unsafe cancellation | Apply operation-specific recovery |
| \`422\` | Validation error | Correct fields |
| \`429\` | Rate limit | Back off; respect retry guidance |
| \`500\` | Server error | Treat payment outcome as potentially uncertain |

Known error identifiers include:

\`\`\`text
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
\`\`\`

Unknown error identifiers must be handled safely.

For an uncertain create-payment request, reuse the same idempotency key and identical payload, but generate a fresh timestamp, nonce and signature. If the payment ID is known, query status before taking further action. Do not blindly create another payment.

## 12. Building a CMS plugin

Keep platform-specific order handling separate from API transport and cryptography.

Suggested components:

\`\`\`text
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
\`\`\`

Suggested payment lifecycle:

1. Load and validate the merchant order.
2. Determine amount and currency without double conversion.
3. Generate a stable idempotency key for the payment attempt.
4. Create the payment server-side.
5. Store payment ID and order association.
6. Redirect to the validated checkout URL.
7. On browser return, query payment status server-side.
8. Validate ID, amount, currency, merchant and status.
9. Fulfill only once after confirmed \`paid\`.
10. Process signed webhooks idempotently.

### WordPress / WooCommerce

Store credentials server-side. Restrict settings to authorized administrators. Use WordPress HTTP APIs or a secure client. For WooCommerce, save the payment ID as order metadata and call \`payment_complete\` only after authenticated status verification. Use webhooks for asynchronous synchronization. Do not expose secrets in JavaScript or REST responses.

### Joomla

Use a supported plugin/component architecture. Keep credentials protected, use Joomla's HTTP client, enforce administrator permissions and CSRF controls, and verify status server-side before updating the order.

### WHMCS

Follow the installed WHMCS gateway module lifecycle. Save the payment ID against the invoice/transaction. Apply payment to an invoice only after authenticated status verification. Callback processing must be idempotent.

### DataLife Engine / IMP Pay

A CityDesign Pay IMP Pay connector source exists in the application source. Its intended flow is IMP Pay -> CityDesign Pay API -> hosted checkout -> configured gateway -> authenticated status verification -> IMP Pay.

The exact gateway discovery directory depends on the installed IMP Pay core. Inspect the actual installed version before choosing an installation path or changing private order tables. The standalone webhook inbox can accept signed events durably, but it does not guess or directly modify private IMP Pay order tables. Live end-to-end compatibility must be verified against the actual installation.

### Laravel, PHP, Node.js and Python

Use a server-side API client, exact raw-body signing, fresh nonces, stable idempotency keys, authenticated status verification, signed webhook verification and durable event deduplication. Browser and mobile clients must call the merchant backend; they must never receive the merchant API Secret.

## 13. Testing checklist

Before release, test:

**Authentication**
- Valid and invalid credentials.
- Timestamp outside allowed window.
- Reused nonce.
- Invalid signature.
- Wrong method/path in canonical message.
- Body changed after signing.
- Missing scope.
- Environment mismatch.

**Payment creation**
- Valid request and missing/invalid fields.
- Amount boundaries and unsupported currency.
- Unverified/invalid return URL.
- Missing idempotency key.
- Same key/same payload retry.
- Same key/different payload conflict.
- Risk review and blocked risk responses.

**Status and cancellation**
- Pending, processing, paid, failed, expired and cancelled states.
- Unknown or another merchant's payment ID.
- Amount/currency mismatch.
- Duplicate browser return.
- Cancellation before and after gateway initiation.

**Sandbox**
- Create, retrieve and simulate each supported outcome.
- Test/live credential mismatch.
- Repeated simulation and final-state behavior.

**Webhooks**
- Valid/invalid signature.
- Expired timestamp.
- Modified body/event ID.
- Duplicate delivery.
- Unknown event and invalid payload.
- Durable storage failure and retry.
- Receiver timeout and repeated delivery.

**Production readiness**
- No secrets in frontend or logs.
- TLS verification enabled.
- Checkout origin validated.
- No browser-only payment confirmation.
- No duplicate fulfillment.
- Safe handling of timeouts and retries.
- Correct amount/currency comparison.

Sandbox tests do not validate live bank authorization or settlement.

## 14. Security requirements

- Keep API and webhook secrets server-side.
- Use HTTPS and validate TLS certificates.
- Never disable certificate verification.
- Sign exact raw request bytes.
- Generate a fresh nonce for every request.
- Apply idempotency to payment creation.
- Verify webhooks with constant-time comparison.
- Deduplicate events durably.
- Validate merchant ownership and payload schema.
- Never log secrets, authentication headers, bank credentials or unnecessary customer data.
- Log safe correlation data such as request ID, HTTP status, error identifier, payment ID and retry count.

## 15. Versioning and support

The reviewed API path is \`/api/v1\`; the reviewed OpenAPI contract is version \`1.1.0\`.

Keep API transport separate from CMS code. Handle unknown response fields safely. Do not depend on undocumented internal fields. Review the current contract before upgrading.

When reporting an issue, include plugin/CMS/runtime versions, environment, endpoint, method, HTTP status, sanitized error and request ID, plus reproduction steps. Never publish API secrets, webhook secrets, customer credentials or real payment data.

## 16. Current connector availability

| Platform | API can be integrated | Packaged connector status in reviewed source |
|---|---|---|
| WordPress | Yes | No packaged connector confirmed |
| WooCommerce | Yes | No packaged connector confirmed |
| Joomla | Yes | No packaged connector confirmed |
| WHMCS | Yes | No packaged connector confirmed |
| DLE / IMP Pay | Yes | Connector source exists; installation/live compatibility needs verification |
| Laravel | Yes | Custom integration |
| Node.js | Yes | Custom integration |
| Python | Yes | Custom integration |
| Custom applications | Yes | Implement against API contract |

A documented integration pattern is not a certification for every version of a platform.

## 17. Usage boundary

This guide documents the merchant integration interface. It does not grant access to CityDesign Pay source code, private databases, internal infrastructure, merchant credentials, bank credentials or customer data. Use only authorized merchant credentials and documented API operations.

---

# بخش دوم — راهنمای فارسی

## ۱. معرفی

CityDesign Pay یک رابط برنامه‌نویسی برای اتصال وب‌سایت‌ها، فروشگاه‌های اینترنتی و نرم‌افزارهای کسب‌وکار به فرایند پرداخت فراهم می‌کند.

برنامه‌نویس می‌تواند بدون دسترسی به کد منبع خصوصی یا زیرساخت داخلی سامانه، افزونه، ماژول، SDK یا اتصال اختصاصی خودش را توسعه دهد.

جریان معمول پرداخت:

\`\`\`text
مشتری ← وب‌سایت/اپلیکیشن پذیرنده ← افزونه یا بک‌اند پذیرنده
      ← API سیتی‌دیزاین پی ← صفحه پرداخت میزبانی‌شده ← درگاه بانکی
      ← استعلام سمت سرور ← به‌روزرسانی سفارش پذیرنده
\`\`\`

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

\`\`\`text
https://pay.citydesign.ir
\`\`\`

برای هر پذیرنده فقط از نشانی محیط و کلیدهایی استفاده کنید که در اختیار او قرار گرفته است. نام دامنه استیج یا محیط آزمایشی را حدس نزنید و کلید آزمایشی و عملیاتی را با هم استفاده نکنید.

مشخصات دسترسی:

| مورد | کاربرد |
|---|---|
| API Key | شناسایی اعتبارنامه پذیرنده |
| API Secret | کلید محرمانه امضای HMAC؛ فقط سمت سرور |
| Environment | محیط آزمایشی یا عملیاتی |
| Scopes | مجوزهای اختصاص‌یافته به کلید |

اصل حداقل دسترسی را رعایت کنید. مجوزهای موجود در قرارداد بررسی‌شده شامل موارد زیر هستند:

- \`payments.create\`
- \`payments.read\`
- \`payments.cancel\`
- \`sandbox.payments.create\`
- \`sandbox.payments.read\`
- \`sandbox.payments.simulate\`

یک اتصال عملیاتی معمولاً به \`payments.create\` و \`payments.read\` نیاز دارد. مجوز لغو را فقط در صورت پیاده‌سازی واقعی قابلیت لغو اضافه کنید. عملیات Sandbox به کلید محیط آزمایشی و مجوزهای مربوط به Sandbox نیاز دارد.

کلیدها را در Git، کد فرانت‌اند یا JavaScript مرورگر قرار ندهید.

## ۳. احراز هویت درخواست — HMAC-SHA256

درخواست‌های محافظت‌شده API باید هدرهای زیر را ارسال کنند:

| هدر | توضیح |
|---|---|
| \`X-CDP-Key\` | کلید API پذیرنده |
| \`X-CDP-Timestamp\` | زمان Unix برحسب ثانیه |
| \`X-CDP-Nonce\` | مقدار یکتای درخواست |
| \`X-CDP-Signature\` | امضای HMAC-SHA256 به‌صورت Hex |
| \`Content-Type\` | برای بدنه JSON برابر \`application/json\` |

### ۳.۱ پیام استاندارد امضا

امضای درخواست از ترکیب زیر ساخته می‌شود:

\`\`\`text
METHOD + "\\n" +
PATH + "\\n" +
TIMESTAMP + "\\n" +
NONCE + "\\n" +
SHA256_RAW_BODY
\`\`\`

تعریف اجزا:

- METHOD متد HTTP با حروف بزرگ است؛ مانند \`POST\`.
- PATH مسیر دقیق API است؛ مانند \`/api/v1/payments\`.
- TIMESTAMP دقیقاً همان مقداری است که در هدر ارسال می‌شود.
- NONCE دقیقاً همان مقداری است که در هدر ارسال می‌شود.
- SHA256_RAW_BODY هش SHA-256 هگزادسیمال بدنه خام و دقیق درخواست است. برای بدنه خالی، هش رشته خالی محاسبه می‌شود.

امضای نهایی:

\`\`\`text
hex(HMAC-SHA256(canonical_message, API_SECRET))
\`\`\`

پس از محاسبه امضا، JSON را دوباره Decode/Encode یا قالب‌بندی نکنید. بایت‌هایی که امضا می‌شوند باید دقیقاً همان بایت‌هایی باشند که در درخواست HTTP ارسال می‌شوند.

### ۳.۲ Nonce و Timestamp

Nonce باید بین ۱۶ تا ۸۰ کاراکتر باشد و فقط شامل حروف، اعداد، زیرخط یا خط تیره باشد. برای هر درخواست یک Nonce تازه بسازید؛ حتی برای Retry.

Timestamp زمان Unix برحسب ثانیه است. در تنظیمات نمونه بررسی‌شده، بازه اختلاف ساعت ۳۰۰ ثانیه است؛ اما فرض نکنید تمام استقرارها دقیقاً همین تنظیم را دارند. ساعت سرور را همگام نگه دارید.

### ۳.۳ نمونه PHP

\`\`\`php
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
\`\`\`

### ۳.۴ نمونه Node.js

\`\`\`javascript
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
\`\`\`

### ۳.۵ نمونه Python

\`\`\`python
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
\`\`\`

## ۴. ایجاد پرداخت عملیاتی

مسیر:

\`\`\`http
POST /api/v1/payments
\`\`\`

مجوز لازم: \`payments.create\`

هدر الزامی:

\`\`\`http
Idempotency-Key: order-123-payment
\`\`\`

نمونه بدنه:

\`\`\`json
{
  "amount": 150000,
  "currency": "IRR",
  "description": "Order 123",
  "return_url": "https://shop.example.com/payment/return"
}
\`\`\`

| فیلد | اجباری | توضیح |
|---|---:|---|
| \`amount\` | بله | مبلغ عدد صحیح |
| \`currency\` | بله | یکی از \`IRR\` یا \`IRT\` |
| \`description\` | خیر | توضیح تا ۲۵۰ کاراکتر |
| \`return_url\` | بله | نشانی HTTPS تأییدشده پذیرنده |
| \`checkout_options\` | خیر | تنظیمات اختیاری صفحه پرداخت |

محدوده مبلغ بررسی‌شده برای ایجاد پرداخت عملیاتی از \`100\` تا \`100000000000\` در واحد پول ارسالی است. نشانی بازگشت باید HTTPS و روی پورت ۴۴۳ باشد، اطلاعات ورود در URL نداشته باشد و دامنه آن برای پذیرنده تأیید شده باشد.

### ۴.۱ Idempotency و جلوگیری از پرداخت تکراری

هدر \`Idempotency-Key\` باید بین ۸ تا ۱۰۰ کاراکتر باشد و از حروف، اعداد، نقطه، زیرخط، دونقطه یا خط تیره تشکیل شود.

- برای هر تلاش منطقی پرداخت، یک کلید پایدار انتخاب کنید.
- اگر نتیجه درخواست نامشخص شد، همان کلید و همان بدنه را مجدداً استفاده کنید.
- در هر Retry، Timestamp، Nonce و امضای تازه بسازید.
- فقط برای یک تلاش پرداخت واقعاً جدید، کلید جدید بسازید.
- یک کلید را با بدنه متفاوت استفاده نکنید.

استفاده مجدد از کلید با اثرانگشت درخواست متفاوت، Conflict ایجاد می‌کند. تا مشخص‌شدن نتیجه تلاش قبلی، پرداخت دیگری نسازید.

### ۴.۲ پاسخ ایجاد پرداخت

ایجاد موفق معمولاً پاسخ HTTP \`201\` دارد. نمونه شکل پاسخ:

\`\`\`json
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
\`\`\`

تمام مقادیر نمونه و ساختگی هستند. شناسه غیرشفاف \`id\` را به سفارش پذیرنده متصل و ذخیره کنید. فقط پس از اعتبارسنجی مبدأ HTTPS مورد انتظار CityDesign Pay، مشتری را به \`checkout_url\` هدایت کنید.

پاسخ HTTP \`202\` ممکن است به معنی بررسی دستی ریسک باشد و به معنی پرداخت موفق نیست. تصمیم مسدودسازی ریسک ممکن است \`403\` باشد. در هر دو حالت سفارش را پرداخت‌نشده نگه دارید.

## ۵. قواعد واحد پول

API برای ایجاد پرداخت عملیاتی، \`IRR\` و \`IRT\` را می‌پذیرد.

- IRR ریال و IRT تومان است.
- ورودی IRT در داخل سامانه به نمایش استاندارد IRR تبدیل می‌شود.
- فیلدهای \`amount\`، \`fee_amount\` و \`net_amount\` با واحد پول درخواست اولیه هستند.
- فیلدهای دارای پسوند \`_irr\` مقادیر استاندارد ریالی هستند.
- \`display_amount_irt\` صرفاً برای نمایش است.

واحد پول را از تعداد رقم‌های مبلغ حدس نزنید و مبلغ را دوبار تبدیل نکنید. مبلغ و واحد پول پاسخ را با همان واحد سفارش اولیه مقایسه کنید.

## ۶. هدایت مشتری به صفحه پرداخت

پس از دریافت پاسخ معتبر:

۱. موفق‌بودن پاسخ HTTP و ساختار JSON را بررسی کنید.
۲. وجود \`id\` و \`checkout_url\` را الزامی بدانید.
۳. مبدأ URL پرداخت را اعتبارسنجی کنید.
۴. شناسه پرداخت و ارتباط آن با سفارش را ذخیره کنید.
۵. مشتری را به URL برگشتی هدایت کنید.

مقادیر اختیاری \`checkout_options.redirect_mode\` عبارت‌اند از \`manual\` و \`auto\`؛ مقدار پیش‌فرض \`manual\` است.

\`\`\`json
{
  "checkout_options": {
    "redirect_mode": "manual"
  }
}
\`\`\`

حالت \`auto\` درخواست می‌کند که در صورت وجود دقیقاً یک درگاه فعال و پیکربندی‌شده، هدایت خودکار از صفحه پرداخت میزبانی‌شده با POST محافظت‌شده در برابر CSRF انجام شود. اگر وضعیت آمادگی درگاه مبهم باشد، صفحه پرداخت میزبانی‌شده نمایش داده می‌شود. هدایت خودکار تضمین‌شده نیست.

## ۷. استعلام وضعیت پرداخت

مسیر:

\`\`\`http
GET /api/v1/payments/{paymentId}
\`\`\`

مجوز لازم: \`payments.read\`

شناسه پرداخت همان شناسه غیرشفاف ۳۲ کاراکتری هگزادسیمال پاسخ ایجاد پرداخت است؛ نه کد سفارش پنج‌رقمی.

پاسخ شامل اطلاعاتی مانند شناسه پرداخت، کد سفارش، مبلغ، کارمزد، خالص، واحد پول، وضعیت، مرجع درگاه و زمان‌ها در صورت وجود است.

### تفسیر وضعیت‌ها

| وضعیت | مفهوم | اقدام پذیرنده |
|---|---|---|
| \`pending\` | ایجاد شده، تکمیل نشده | پرداخت‌نشده بماند |
| \`processing\` | در حال پردازش | پرداخت‌نشده بماند |
| \`paid\` | با موفقیت تأیید شده | پس از اعتبارسنجی تکمیل شود |
| \`failed\` | ناموفق | پرداخت‌نشده بماند |
| \`expired\` | منقضی | پرداخت‌نشده بماند |
| \`cancelled\` | لغوشده | پرداخت‌نشده بماند |

پیش از ثبت سفارش به‌عنوان پرداخت‌شده، همه موارد زیر را بررسی کنید:

- پاسخ معتبر و احراز هویت‌شده API دریافت شده باشد.
- شناسه پاسخ با شناسه ذخیره‌شده سفارش یکسان باشد.
- مبلغ و واحد پول با سفارش اولیه برابر باشد.
- پرداخت متعلق به پذیرنده احراز هویت‌شده با API Key باشد.
- وضعیت دقیقاً \`paid\` باشد.
- سفارش قبلاً تکمیل یا تحویل نشده باشد.

بازگشت مرورگر، پارامتر URL، Callback جاوااسکریپت، تصویر رسید یا وب‌هوک تأییدنشده کافی نیست.

## ۸. لغو پرداخت در انتظار

مسیر:

\`\`\`http
POST /api/v1/payments/{paymentId}/cancel
\`\`\`

مجوز لازم: \`payments.cancel\`

بدنه اختیاری:

\`\`\`json
{ "reason": "customer_cancelled" }
\`\`\`

لغو فقط زمانی مجاز است که وضعیت پرداخت \`pending\` باشد و درخواست به درگاه آغاز نشده باشد. این عملیات Refund یا برگشت بانکی نیست.

پاسخ‌های معمول:

- \`200\`: لغو شده یا قبلاً لغو شده است.
- \`404\`: پرداخت در محدوده پذیرنده احراز هویت‌شده یافت نشده است.
- \`409\`: پرداخت در حال پردازش است یا درخواست درگاه شروع شده است.
- \`403\`: مجوز لغو وجود ندارد.

لغو تکراری ممکن است \`duplicate: true\` برگرداند.

## ۹. محیط آزمایشی Sandbox

Endpointهای Sandbox شبیه‌سازی ایزوله هستند و تراکنش بانکی واقعی ایجاد نمی‌کنند. نتیجه Sandbox هرگز نباید باعث تحویل سفارش واقعی مشتری شود.

کلید محیط آزمایشی و مجوزهای Sandbox لازم هستند.

ایجاد:

\`\`\`http
POST /api/v1/sandbox/payments
\`\`\`

مجوز: \`sandbox.payments.create\`

نمونه:

\`\`\`json
{
  "order_code": "SHOP-ORDER-123",
  "amount": 150000,
  "currency": "IRR"
}
\`\`\`

ایجاد پرداخت Sandbox در قرارداد بررسی‌شده فقط IRR را می‌پذیرد.

استعلام:

\`\`\`http
GET /api/v1/sandbox/payments/{paymentId}
\`\`\`

مجوز: \`sandbox.payments.read\`

شبیه‌سازی:

\`\`\`http
POST /api/v1/sandbox/payments/{paymentId}/simulate
\`\`\`

مجوز: \`sandbox.payments.simulate\`

نمونه:

\`\`\`json
{ "outcome": "succeeded" }
\`\`\`

نتایج پشتیبانی‌شده \`succeeded\`، \`failed\` و \`timeout\` هستند. موفقیت شبیه‌سازی‌شده، پرداخت عملیاتی نیست و تسویه بانکی واقعی ایجاد نمی‌کند.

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
| \`X-CDP-Timestamp\` | زمان Unix |
| \`X-CDP-Signature\` | امضای HMAC-SHA256 |
| \`X-CDP-Event-Id\` | شناسه پایدار تحویل |
| \`X-CDP-Event\` | نام رویداد |

پیام استاندارد امضا:

\`\`\`text
TIMESTAMP + "\\n" + EVENT_ID + "\\n" + RAW_BODY
\`\`\`

امضا:

\`\`\`text
hex(HMAC-SHA256(canonical_message, WEBHOOK_SECRET))
\`\`\`

برخلاف امضای درخواست API، امضای وب‌هوک شامل متد HTTP یا مسیر نیست. بدنه خام و شناسه رویداد موجود در هدر امضاشده را دقیقاً بررسی کنید.

### نمونه بررسی وب‌هوک در PHP

\`\`\`php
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
\`\`\`

این قطعه فقط الگوی بررسی امضاست و یک گیرنده کامل عملیاتی نیست. سیاست واقعی بازه زمانی تنظیم‌شده را اعمال کنید. شناسه رویداد را با قید یکتا یا روش اتمیک معادل ذخیره کنید. فقط پس از پذیرش پایدار رویداد پاسخ 2xx بدهید. تحویل تکراری نباید باعث تکرار تکمیل سفارش یا اثر مالی شود.

فهرست رویدادهای موجود در Registry بررسی‌شده:

\`\`\`text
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
\`\`\`

دردسترس‌بودن هر رویداد به عملیات مربوط و تنظیمات پذیرنده بستگی دارد؛ فرض نکنید تمام رویدادها برای همه پرداخت‌ها ارسال می‌شوند.

Worker بررسی‌شده برای تحویل وب‌هوک از رکوردهای پایگاه داده و Lease، Retry با فاصله افزایشی، حداکثر ۱۲ تلاش، Lease سه‌دقیقه‌ای، بازیابی Lease منقضی، مقصد HTTPS، بررسی DNS و محدودسازی مقصد به IP عمومی معتبر و غیرفعال‌بودن Redirect استفاده می‌کند. این موارد مشاهدات پیاده‌سازی فعلی‌اند و ممکن است تغییر کنند؛ پیش از اتکا به زمان‌بندی عملیاتی، قرارداد و استقرار جاری را بررسی کنید.

## ۱۱. خطاها و سیاست Retry

API خطاها را به‌صورت JSON و معمولاً با فیلد \`error\` برمی‌گرداند.

| HTTP | مفهوم | اقدام |
|---|---|---|
| \`200\` | استعلام یا عملیات موفق | داده پاسخ را اعتبارسنجی کنید |
| \`201\` | منبع ایجاد شد | شناسه‌ها را ذخیره کنید |
| \`202\` | بررسی دستی ریسک | سفارش را پرداخت‌نشده نگه دارید |
| \`400\` | داده درخواست نامعتبر یا ناقص | درخواست را اصلاح کنید |
| \`401\` | خطای احراز هویت یا امضا | کلید، Secret، زمان، Nonce و بدنه خام را بررسی کنید |
| \`403\` | محدودیت مجوز، محیط یا سیاست | مجوز و محیط را بررسی کنید |
| \`404\` | منبع در محدوده پذیرنده یافت نشد | شناسه و پذیرنده را بررسی کنید |
| \`409\` | Replay، تعارض Idempotency یا لغو ناایمن | مطابق عملیات بازیابی کنید |
| \`422\` | خطای اعتبارسنجی | فیلدها را اصلاح کنید |
| \`429\` | محدودیت نرخ درخواست | با فاصله افزایشی Retry کنید |
| \`500\` | خطای داخلی | نتیجه پرداخت را نامشخص فرض کنید |

شناسه‌های خطای شناخته‌شده:

\`\`\`text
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
\`\`\`

خطاهای ناشناخته را نیز به‌شکل امن مدیریت کنید.

اگر نتیجه ایجاد پرداخت نامشخص بود، همان Idempotency-Key و بدنه یکسان را دوباره استفاده کنید، اما Timestamp، Nonce و امضای تازه بسازید. اگر شناسه پرداخت را دارید، پیش از هر اقدام دیگر وضعیت آن را استعلام کنید. پرداخت دیگری را بدون بررسی ایجاد نکنید.

## ۱۲. ساخت افزونه CMS

منطق اتصال API را از منطق سفارش و پلتفرم جدا نگه دارید.

ساختار پیشنهادی:

\`\`\`text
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
\`\`\`

چرخه پیشنهادی پرداخت:

۱. سفارش پذیرنده را بارگذاری و اعتبارسنجی کنید.
۲. مبلغ و واحد پول را بدون تبدیل دوباره مشخص کنید.
۳. برای تلاش پرداخت یک Idempotency-Key پایدار بسازید.
۴. پرداخت را از سمت سرور ایجاد کنید.
۵. شناسه پرداخت و ارتباط آن با سفارش را ذخیره کنید.
۶. مشتری را به URL پرداخت معتبر هدایت کنید.
۷. هنگام بازگشت مرورگر، وضعیت را از API و سمت سرور استعلام کنید.
۸. شناسه، مبلغ، واحد پول، پذیرنده و وضعیت را بررسی کنید.
۹. فقط پس از تأیید \`paid\` و فقط یک بار سفارش را تکمیل کنید.
۱۰. وب‌هوک امضاشده را به‌شکل Idempotent پردازش کنید.

### WordPress و WooCommerce

کلیدها را سمت سرور ذخیره کنید. دسترسی صفحه تنظیمات را به مدیر مجاز محدود کنید. از HTTP API وردپرس یا کلاینت امن استفاده کنید. در WooCommerce شناسه پرداخت را در متادیتای سفارش ذخیره کنید و فقط پس از استعلام احراز هویت‌شده، \`payment_complete\` را فراخوانی کنید. برای همگام‌سازی غیرهم‌زمان از وب‌هوک استفاده کنید. Secret را در JavaScript یا پاسخ REST قرار ندهید.

### Joomla

از معماری Plugin/Component پشتیبانی‌شده استفاده کنید. اعتبارنامه‌ها را محافظت کنید، از HTTP Client جوملا استفاده کنید، مجوز مدیر و کنترل CSRF را رعایت کنید و پیش از تغییر سفارش، وضعیت را سمت سرور تأیید کنید.

### WHMCS

چرخه عمر ماژول درگاه نسخه نصب‌شده WHMCS را رعایت کنید. شناسه پرداخت را به فاکتور/تراکنش متصل کنید. فقط پس از استعلام احراز هویت‌شده، فاکتور را پرداخت‌شده کنید. پردازش Callback باید در برابر اجرای تکراری ایمن باشد.

### DataLife Engine و IMP Pay

سورس یک Connector برای IMP Pay در سورس برنامه CityDesign Pay وجود دارد. جریان موردنظر:

\`\`\`text
IMP Pay -> CityDesign Pay API -> Hosted Checkout
        -> درگاه پیکربندی‌شده -> استعلام احراز هویت‌شده
        -> IMP Pay
\`\`\`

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

مسیر API بررسی‌شده \`/api/v1\` و نسخه قرارداد OpenAPI بررسی‌شده \`1.1.0\` است.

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

\`\`\`text
1. Obtain authorized merchant credentials.
   دریافت کلیدهای مجاز پذیرنده

2. Sign the exact request body with HMAC-SHA256.
   امضای دقیق بدنه درخواست با HMAC-SHA256

3. Create payment with an Idempotency-Key.
   ایجاد پرداخت با Idempotency-Key

4. Save payment ID and redirect to checkout_url.
   ذخیره شناسه پرداخت و هدایت به checkout_url

5. Verify status server-side.
   استعلام وضعیت از سمت سرور

6. Match payment ID, amount and currency.
   تطبیق شناسه، مبلغ و واحد پول

7. Fulfill only after confirmed paid status.
   تکمیل سفارش فقط پس از تأیید paid

8. Verify and deduplicate signed webhooks.
   بررسی امضا و جلوگیری از پردازش تکراری وب‌هوک
\`\`\`

**Source of truth / مرجع نهایی وضعیت پرداخت:** authenticated server-side payment status.  
**مرجع نهایی وضعیت پرداخت:** استعلام احراز هویت‌شده سمت سرور؛ نه بازگشت مرورگر و نه وب‌هوک تأییدنشده.

---

CityDesign Pay — Developer Documentation  
Maintained by CityDesign · https://pay.citydesign.ir  
GitHub: https://github.com/MortezaAfshari/citydesign-pay-docs
