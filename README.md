<div align="center">

# CityDesign Pay

### Developer Documentation · مستندات توسعه‌دهندگان

**A merchant payment API for building integrations, plugins and software connectors.**  
**رابط پرداخت پذیرندگان برای ساخت اتصال‌ها، افزونه‌ها و ماژول‌های نرم‌افزاری.**

[English & فارسی — Developer Integration Guide](./DEVELOPER_GUIDE.md) · [Report an issue](../../issues) · [Website](https://pay.citydesign.ir)

</div>

---

## Start here · از اینجا شروع کنید

**Developers:** Read the complete bilingual guide before implementing an integration.

**برنامه‌نویسان:** پیش از پیاده‌سازی هر اتصال، راهنمای جامع دوزبانه را مطالعه کنید.

<details open>
<summary><strong>English</strong></summary>

CityDesign Pay provides a merchant-facing API for websites, online stores and business applications. This repository contains public-facing developer documentation for software vendors and plugin authors.

Use the guide to understand:

- HMAC-SHA256 request authentication
- Payment creation and idempotency
- Hosted checkout and redirects
- Server-side payment status verification
- Signed webhooks and duplicate-delivery handling
- Sandbox operations and error handling
- Security requirements and CMS integration patterns

The API can be integrated with WordPress/WooCommerce, Joomla, WHMCS, DataLife Engine, Laravel, PHP, Node.js, Python and custom applications.

**Important:** API availability does not mean that a packaged official plugin exists for every platform. Connector availability and compatibility are explicitly described in the guide.

</details>

<details open>
<summary><strong>فارسی</strong></summary>

CityDesign Pay یک API برای اتصال وب‌سایت‌ها، فروشگاه‌های اینترنتی و نرم‌افزارهای کسب‌وکار به فرایند پرداخت ارائه می‌کند. این مخزن، مرجع عمومی مستندات برنامه‌نویسان، شرکت‌های نرم‌افزاری و توسعه‌دهندگان افزونه است.

در راهنمای جامع با این موارد آشنا می‌شوید:

- احراز هویت درخواست‌ها با HMAC-SHA256
- ایجاد پرداخت و جلوگیری از درخواست تکراری
- صفحه پرداخت میزبانی‌شده و هدایت مشتری
- استعلام و تأیید وضعیت پرداخت از سمت سرور
- وب‌هوک امضاشده و مدیریت تحویل تکراری
- محیط آزمایشی، خطاها و روش Retry
- الزامات امنیتی و الگوهای اتصال CMSها

امکان اتصال برای WordPress/WooCommerce، Joomla، WHMCS، DataLife Engine، Laravel، PHP، Node.js، Python و نرم‌افزارهای اختصاصی وجود دارد.

**نکته مهم:** وجود API به معنی آماده‌بودن افزونه رسمی و بسته‌بندی‌شده برای همه پلتفرم‌ها نیست. وضعیت واقعی هر اتصال و محدودیت سازگاری در راهنمای توسعه‌دهندگان مشخص شده است.

</details>

## Integration flow · جریان اتصال

\`\`\`text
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
Configured gateway / درگاه پیکربندی‌شده
       |
       v
Authenticated status verification / استعلام احراز هویت‌شده
       |
       v
Merchant order update / به‌روزرسانی سفارش پذیرنده
\`\`\`

## Documentation map · نقشه مستندات

| Document | توضیح |
|---|---|
| [Developer Integration Guide](./DEVELOPER_GUIDE.md) | راهنمای جامع دوزبانه API، احراز هویت، پرداخت، وب‌هوک، امنیت و ساخت افزونه |
| [Issues](../../issues) | گزارش ایراد یا پیشنهاد اصلاح مستندات |
| [CityDesign Pay website](https://pay.citydesign.ir) | وب‌سایت سامانه |

## Security principles · اصول امنیتی

- Keep API and webhook secrets on the server only.  
  کلیدهای API و وب‌هوک را فقط سمت سرور نگهداری کنید.
- Never commit credentials or real customer/payment data.  
  اعتبارنامه یا اطلاعات واقعی مشتری و پرداخت را در مخزن منتشر نکنید.
- Verify payment status through the authenticated API.  
  وضعیت پرداخت را از طریق API احراز هویت‌شده بررسی کنید.
- Never trust a browser redirect as proof of payment.  
  بازگشت مرورگر را اثبات پرداخت تلقی نکنید.
- Verify webhook signatures and deduplicate event IDs.  
  امضای وب‌هوک را بررسی و شناسه رویداد را از پردازش تکراری محافظت کنید.
- Use test credentials for sandbox operations only.  
  برای عملیات Sandbox فقط از اعتبارنامه آزمایشی استفاده کنید.

## Contributing · مشارکت

For documentation corrections or integration questions, open an issue in this repository. Remove secrets and personal/payment data from all examples before submitting.

برای اصلاح مستندات یا پرسش درباره اتصال، در همین مخزن Issue ثبت کنید. پیش از ارسال نمونه‌ها، تمام کلیدها، اطلاعات شخصی و داده‌های واقعی پرداخت را حذف کنید.

---

<div align="center">

**CityDesign Pay**  
Developer Documentation · مستندات توسعه‌دهندگان

[pay.citydesign.ir](https://pay.citydesign.ir) · [MortezaAfshari on GitHub](https://github.com/MortezaAfshari)

</div>
