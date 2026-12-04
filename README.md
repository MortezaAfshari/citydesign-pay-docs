<div align="center">

# CityDesign Pay

### Developer Documentation · مستندات توسعه‌دهندگان

**Build integrations, plugins and software connectors for CityDesign Pay.**

</div>

---

## Choose your language · انتخاب زبان

<details open>
<summary><strong>English — Developer Guide</strong></summary>

<div dir="ltr" align="left">

Read the dedicated English documentation for the Merchant API v1, request authentication, payment lifecycle, hosted checkout, status verification, signed webhooks, sandbox, error handling, security and integration patterns.

[**Read the English Developer Guide →**](./DEVELOPER_GUIDE.en.md)

</div>

</details>

<details open>
<summary><strong>فارسی — راهنمای توسعه‌دهندگان</strong></summary>

<div dir="rtl" align="right">

مستندات مستقل فارسی شامل معرفی Merchant API v1، احراز هویت درخواست، چرخه پرداخت، صفحه پرداخت، استعلام وضعیت، وب‌هوک امضاشده، محیط آزمایشی، مدیریت خطا، امنیت و الگوهای ساخت افزونه.

[**مطالعه راهنمای فارسی ←**](./DEVELOPER_GUIDE.fa.md)

</div>

</details>

## Integration overview · نمای کلی اتصال

<div dir="ltr" align="left">

```text
Customer / مشتری
       |
       v
Merchant website or application / وب‌سایت یا نرم‌افزار پذیرنده
       |
       v
Plugin or backend integration / افزونه یا اتصال بک‌اند
       |
       v
CityDesign Pay API
       |
       v
Hosted checkout / صفحه پرداخت
       |
       v
Configured payment gateway / درگاه پیکربندی‌شده
       |
       v
Authenticated status verification / استعلام احراز هویت‌شده
       |
       v
Merchant order update / به‌روزرسانی سفارش پذیرنده
```

</div>

## Supported integration patterns · الگوهای اتصال

<div dir="ltr" align="left">

Documentation includes integration patterns for WordPress/WooCommerce, Joomla, WHMCS, DataLife Engine, Laravel, PHP, Node.js, Python and custom applications. API availability does not imply that an official packaged plugin already exists for every platform; check the relevant guide before deployment.

</div>

<div dir="rtl" align="right">

مستندات، الگوهای اتصال برای WordPress/WooCommerce، Joomla، WHMCS، DataLife Engine، Laravel، PHP، Node.js، Python و نرم‌افزارهای اختصاصی را پوشش می‌دهد. وجود API به معنی آماده‌بودن افزونه رسمی برای همه پلتفرم‌ها نیست؛ پیش از استقرار، وضعیت اتصال را در راهنمای مربوط بررسی کنید.

</div>

## Security · امنیت

<div dir="ltr" align="left">

- Keep API and webhook secrets on the server only.
- Never commit credentials or real customer/payment data.
- Verify payment status through the authenticated API.
- Never trust a browser redirect as proof of payment.
- Verify webhook signatures and deduplicate event IDs.

</div>

<div dir="rtl" align="right">

- کلیدهای API و وب‌هوک فقط سمت سرور نگهداری شوند.
- اعتبارنامه یا داده واقعی مشتری و پرداخت را منتشر نکنید.
- وضعیت پرداخت را از API احراز هویت‌شده استعلام کنید.
- بازگشت مرورگر را اثبات پرداخت تلقی نکنید.
- امضای وب‌هوک را بررسی و رویدادهای تکراری را کنترل کنید.

</div>

## Documentation files · فایل‌های مستندات

<div dir="ltr" align="left">

| File | Purpose |
|---|---|
| [English guide](./DEVELOPER_GUIDE.en.md) | Complete English developer documentation |
| [Language selector](./DEVELOPER_GUIDE.md) | Language selection page |

</div>

<div dir="rtl" align="right">

| فایل | توضیح |
|---|---|
| [راهنمای فارسی](./DEVELOPER_GUIDE.fa.md) | مستندات کامل فارسی |
| [صفحه انتخاب زبان](./DEVELOPER_GUIDE.md) | صفحه انتخاب زبان |

</div>

## Contributing · مشارکت

<div dir="ltr" align="left">

Open an issue for documentation corrections or integration questions. Remove secrets and personal/payment data from examples before submitting.

</div>

<div dir="rtl" align="right">

برای اصلاح مستندات یا پرسش درباره اتصال، Issue ثبت کنید. پیش از ارسال نمونه‌ها، کلیدها و اطلاعات شخصی یا مالی واقعی را حذف کنید.

</div>

---

<div align="center">

**CityDesign Pay**  
[pay.citydesign.ir](https://pay.citydesign.ir) · [MortezaAfshari on GitHub](https://github.com/MortezaAfshari)

</div>
