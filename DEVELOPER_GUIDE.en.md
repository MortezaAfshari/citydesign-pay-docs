# CityDesign Pay — Developer Integration Guide (English)

- Product: CityDesign Pay
- API family: Merchant API v1
- OpenAPI contract reviewed: 3.1 / version 1.1.0
- Live API base URL: `https://pay.citydesign.ir`
- Audience: Plugin authors, software vendors and integration developers

> **Contract-first rule:** This guide describes the reviewed API contract. If this guide and the current OpenAPI contract disagree, do not guess. Confirm the discrepancy against the current API implementation before shipping an integration. Examples use fictional identifiers and values.

---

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
