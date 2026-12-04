<div align="center">

# CityDesign Pay

### Developer Documentation · مستندات توسعه‌دهندگان

**Build integrations, plugins and software connectors for CityDesign Pay.**  
**برای CityDesign Pay افزونه، ماژول و اتصال نرم‌افزاری بسازید.**

[Website](https://pay.citydesign.ir) · [Issues](../../issues)

</div>

---

## Choose your language · انتخاب زبان

<details open>
<summary><strong>English — Developer Guide</strong></summary>

Read the dedicated English documentation for the Merchant API v1, request authentication, payment lifecycle, hosted checkout, status verification, signed webhooks, sandbox, error handling, security and integration patterns.

[**Read the English Developer Guide →**](./DEVELOPER_GUIDE.en.md)

</details>

<details open>
<summary><strong>فارسی — راهنمای توسعه‌دهندگان</strong></summary>

مستندات مستقل فارسی شامل معرفی Merchant API v1، احراز هویت درخواست، چرخه پرداخت، صفحه پرداخت، استعلام وضعیت، وب‌هوک امضاشده، محیط آزمایشی، مدیریت خطا، امنیت و الگوهای ساخت افزونه.

[**مطالعه راهنمای فارسی ←**](./DEVELOPER_GUIDE.fa.md)

</details>

## Integration overview · نمای کلی اتصال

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

## Supported integration patterns · الگوهای اتصال

Documentation includes integration patterns for WordPress/WooCommerce, Joomla, WHMCS, DataLife Engine, Laravel, PHP, Node.js, Python and custom applications. API availability does not imply that an official packaged plugin already exists for every platform; check the relevant guide before deployment.

مستندات، الگوهای اتصال برای WordPress/WooCommerce، Joomla، WHMCS، DataLife Engine، Laravel، PHP، Node.js، Python و نرم‌افزارهای اختصاصی را پوشش می‌دهد. وجود API به معنی آماده‌بودن افزونه رسمی برای همه پلتفرم‌ها نیست؛ پیش از استقرار، وضعیت اتصال را در راهنمای مربوط بررسی کنید.

## Security · امنیت

- Keep API and webhook secrets on the server only. کلیدهای API و وب‌هوک فقط سمت سرور نگهداری شوند.
- Never commit credentials or real customer/payment data. اعتبارنامه یا داده واقعی مشتری و پرداخت را منتشر نکنید.
- Verify payment status through the authenticated API. وضعیت پرداخت را از API احراز هویت‌شده استعلام کنید.
- Never trust a browser redirect as proof of payment. بازگشت مرورگر را اثبات پرداخت تلقی نکنید.
- Verify webhook signatures and deduplicate event IDs. امضای وب‌هوک را بررسی و رویدادهای تکراری را کنترل کنید.

## Documentation files · فایل‌های مستندات

| File | Purpose |
|---|---|
| [English guide](./DEVELOPER_GUIDE.en.md) | Complete English developer documentation |
| [راهنمای فارسی](./DEVELOPER_GUIDE.fa.md) | مستندات کامل فارسی |
| [Language selector](./DEVELOPER_GUIDE.md) | صفحه انتخاب زبان |

## Contributing · مشارکت

Open an issue for documentation corrections or integration questions. Remove secrets and personal/payment data from examples before submitting.

برای اصلاح مستندات یا پرسش درباره اتصال، Issue ثبت کنید. پیش از ارسال نمونه‌ها، کلیدها و اطلاعات شخصی یا مالی واقعی را حذف کنید.

---

<div align="center">

**CityDesign Pay**  
Developer Documentation · مستندات توسعه‌دهندگان

[pay.citydesign.ir](https://pay.citydesign.ir) · [MortezaAfshari on GitHub](https://github.com/MortezaAfshari)

</div>
