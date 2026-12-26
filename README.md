<div align="center">

<img src="./assets/logo-icon.png" alt="Fareq M3aya Logo" width="110" />

# ⛪ فارق معايا | Fareq M3aya

**المنظومة الكنسية الذكية الشاملة للرعاية الروحية، الافتقاد، وإدارة اجتماعات الشباب (Multi-Tenant SaaS)**  
*"وجودك مش صدفة.. ربنا فارق معاه وجودك أوي ✨"*

**تطوير وتشغيل بواسطة [Minova Enterprise](https://minovaenterprise.com/)**

[![Live Platform](https://img.shields.io/badge/Platform-fareqm3aya.com-f59e0b?style=for-the-badge)](https://fareqm3aya.com/)
[![Minova Enterprise](https://img.shields.io/badge/Built%20by-Minova%20Enterprise-2563eb?style=for-the-badge)](https://minovaenterprise.com/)
[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Blazor](https://img.shields.io/badge/Blazor-Interactive%20Server-512BD4?style=for-the-badge&logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-EF%20Core-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)](https://web.dev/progressive-web-apps/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

[English Documentation](./EN.md) • [الدليل الشامل لجميع المميزات (15 وحدة)](./FEATURES.md)

</div>

> [!NOTE]
> هذا المستودع مخصص **للتوثيق العام وعرض المميزات ولقطات الشاشة فقط** (Documentation & Showcase Only).  
> الكود المصدري للمنصة محفوظ في مستودع خاص (**Private Repository**) لحماية الملكية الفكرية وأمان بيانات الكنائس والمخدومين.

---

## 📖 ما هي منصة «فارق معايا»؟

**فارق معايا (Fareq M3aya)** هي منصة كنسية رقمية متكاملة متعددة المستأجرين (**Multi-Tenant SaaS**) صُمّمت خصيصاً لخدمة الكنيسة القبطية الأرثوذكسية والآباء الكهنة والخدام والمخدومين. تجمع المنصة بين **الرعاية الروحية الفردية** (الخلوة اليومية، شجرة النعمة، الآية التشجيعية اليومية) و**إدارة الخدمة الذكية** (الحضور بـ QR Code والعمل أوفلاين، الافتقاد الرعوي، ملاحظات الاعتراف السرية، شات المجتمع، حائط التأملات، المسابقات، الرحلات والحجوزات، ونقاط فيكي التشجيعية).

تعمل المنصة بواجهة عربية احترافية (**RTL**) تدعم **الوضع الفاتح والداكن (Light / Dark Mode)**، وقابلة للتثبيت كتطبيق هاتف ذكي (**PWA**) أو تطبيق أصلي (**Android & iOS** عبر Capacitor)، مع هوية بصرية ونطاق فرعي مستقل لكل اجتماع (مثل `st-mary.fareqm3aya.com`).

<div align="center">

<img src="./assets/logo-full.png" alt="Fareq M3aya Official Banner" width="380" />

</div>

---

## 📸 لقطات شاشة من المنصة (Screenshots)

### 🖥️ بوابة الدخول الموحدة — الوضع الفاتح والداكن (Desktop)
<table>
  <tr>
    <td align="center"><b>الوضع الفاتح (Light Mode)</b></td>
    <td align="center"><b>الوضع الداكن (Dark Mode)</b></td>
  </tr>
  <tr>
    <td><img src="./assets/login-desktop-light.png" alt="Login Desktop Light" width="100%" /></td>
    <td><img src="./assets/login-desktop-dark.png" alt="Login Desktop Dark" width="100%" /></td>
  </tr>
</table>

### 📱 بوابة الدخول على الموبايل مع شريط تثبيت التطبيق (PWA Mobile)
<table>
  <tr>
    <td align="center"><b>الوضع الفاتح (Mobile Light)</b></td>
    <td align="center"><b>الوضع الداكن (Mobile Dark)</b></td>
  </tr>
  <tr>
    <td><img src="./assets/login-mobile-light.png" alt="Login Mobile Light" width="240" /></td>
    <td><img src="./assets/login-mobile-dark.png" alt="Login Mobile Dark" width="240" /></td>
  </tr>
</table>

### ✨ واجهات التطبيق الداخلية (الرئيسية، شجرة النعمة، الخلوة اليومية، حائط التأمل)
<table>
  <tr>
    <td align="center"><b>الرئيسية وآية اليوم</b></td>
    <td align="center"><b>شجرة النعمة التفاعلية</b></td>
    <td align="center"><b>محطات الخلوة اليومية</b></td>
    <td align="center"><b>حائط «تأمل فارق في يومي»</b></td>
  </tr>
  <tr>
    <td><img src="./assets/dashboard-home.png" alt="Dashboard Home" width="190" /></td>
    <td><img src="./assets/grace-tree.png" alt="Grace Tree" width="190" /></td>
    <td><img src="./assets/devotion-stations.png" alt="Devotion Stations" width="190" /></td>
    <td><img src="./assets/fellowship-wall.png" alt="Fellowship Wall" width="190" /></td>
  </tr>
</table>

---

## ✨ أبرز المميزات (Key Highlights)

| القسم | الوصف المختصر |
| --- | --- |
| 🏢 **معمارية متعددة الاجتماعات (Multi-Tenancy)** | نطاق فرعي مستقل ولوجو وألوان واسم تطبيق مخصص لكل اجتماع مع عزل كامل للبيانات |
| 🌱 **الخلوة اليومية وشجرة النعمة** | 3 محطات يومية (ترنيمة، وقفة صلاة، إنجيل اليوم) مع شجرة تنمو ثمارها يومياً وسلسلة التزام (`Streak`) |
| ✝️ **آية اليوم التشجيعية ومشاركتها** | آيات مخصصة حسب الرتبة مع توليد كروت صور احترافية ومشاركتها مباشرة عبر واتساب |
| 📲 **الحضور والانصراف الذكي (QR + Offline)** | ماسح QR Code بالكاميرا، تسجيل يدوي، مزامنة أوفلاين عند عودة الإنترنت، ورادار الغياب |
| 🕊️ **حائط «تأمل فارق في يومي»** | تأملات يومية تتجدد تلقائياً 12 منتصف الليل + أرشيف سالف + فويس نوت + صور WebP + فيديو FFmpeg فوري + تفاعلات لحظية |
| 💬 **مجتمع وشات الخدمة المباشر** | 9 أنواع غرف (عام، مراحل، خدام فقط، جروبات مخصصة، شات خاص 1-on-1)، رسائل صوتية، استطلاعات، وإيصالات قراءة بالثانية |
| 🤝 **الافتقاد الرعوي والاعتراف السري** | سجلات افتقاد متنوعة، تصنيف حالات الرعاية، وملاحظات إرشاد واعتراف سرية خاصة بالأب الكاهن فقط |
| 🪙 **اقتصاد نقاط «فيكي» ومتجر الهدايا** | نقاط تشجيعية قابلة للتخصيص على الحضور والخلوة والمسابقات والتأملات مع متجر هدايا ومتابعة الطلبات |
| 📢 **الإعلانات والرحلات والحجوزات** | إدارة الرحلات والأيام الروحية، حجز المقاعد، طرق دفع (InstaPay / Vodafone Cash / نقدي)، ورفع إيصالات الدفع للمراجعة |
| 🏆 **المسابقات الكتابية الأسبوعية** | اختبارات بوقت محدد، تصحيح فوري، لوحة متصدرين، ومنح نقاط فيكي تلقائياً للفائزين |
| 🔔 **إشعارات Web Push السحابية** | إشعارات فورية تصل حتى والتطبيق مقفول (آية اليوم، تأملات، مسابقات، رحلات، ورسائل شات) مع توجيه مباشر للشاشة |
| 🤖 **أتمتة رسائل واتساب (Baileys Microservice)** | خدمة واتساب مستقلة لتهاني أعياد الميلاد، تذكير الاجتماعات، رسائل الافتقاد، وتأكيد الحجوزات ورموز OTP |
| 👑 **لوحة السوبر أدمن المركزية** | إدارة الإيبارشيات والكنائس والاجتماعات، تغيير المنظور (`Impersonation`)، بث عام، وسجلات تدقيق (`Audit Logs`) |
| 💾 **النسخ الاحتياطي وتصدير Excel** | نسخ احتياطي أسبوعي تلقائي (كل سبت) + نسخ يدوي + تصدير تقارير احترافية عبر `ClosedXML` |
| 📱 **PWA + تطبيق Android & iOS** | تثبيت مباشر على Android و iPhone والكمبيوتر، بالإضافة لمشروعي Capacitor أصليين جاهزين للمتاجر |

> للاطلاع على الشرح التفصيلي الكامل لكل وحدة وصلاحية ومسار عمل: **[افتح الدليل التفصيلي للمميزات (FEATURES.md)](./FEATURES.md)**.

---

## 👥 الرتب والصلاحيات (7 Access Roles)

| الرتبة | الصلاحيات الأساسية |
| --- | --- |
| **Super Admin (مدير عام المنظومة)** 👑 | إدارة الإيبارشيات والكنائس والاجتماعات، البث العام المحمي، النسخ الاحتياطي، وسجلات التدقيق |
| **Priest (الأب الكاهن)** ✝️ | الإشراف الروحي الكامل على الاجتماع، ملاحظات الاعتراف والإرشاد السرية، وإدارة الخدام والمخدومين |
| **General Servant (أمين الخدمة)** 📋 | إدارة بيانات الاجتماع، المراحل، الإعلانات، المسابقات، الافتقاد، وإعدادات نقاط فيكي والواتساب |
| **Servant Leader (أمين المرحلة)** 👥 | متابعة حضور وافتقاد وبيانات مخدومي وخدام مرحلته |
| **Servant (الخادم)** 🤝 | تسجيل الحضور (QR / يدوي)، تسجيل الافتقاد، والمشاركة في الشات وحائط التأملات |
| **Trip Coordinator (مسؤول رحلات وأنشطة)** 🚌 | إدارة الرحلات والأيام الروحية وتسجيل ومراجعة الحجوزات وإيصالات الدفع |
| **Member (المخدوم)** 🌟 | الخلوة اليومية وشجرة النعمة، محفظة ومتجر فيكي، المسابقات، حجز الرحلات، الشات، وحائط التأمل |

---

## 🏗️ البنية المعمارية والتقنيات (Architecture & Tech Stack)

تعتمد المنصة على معمارية **Clean Architecture** مقسمة إلى 4 طبقات منفصلة بالإضافة إلى خدمتين مساندتين:

```mermaid
flowchart LR
    U["Users (Web / PWA / Android / iOS)"] --> CF["Cloudflare CDN & SSL"]
    CF --> NPM["Nginx Proxy Manager (Wildcard Subdomains)"]
    NPM --> WEB["FareqM3aya.Web (Blazor Server / .NET 8)"]
    WEB --> APP["FareqM3aya.Application (DTOs & Interfaces)"]
    APP --> DOM["FareqM3aya.Domain (Entities & Enums)"]
    WEB --> INF["FareqM3aya.Infrastructure (EF Core & Services)"]
    INF --> DB[("PostgreSQL")]
    INF --> WA["WhatsApp Microservice (Node.js / Baileys)"]
    INF --> FF["FFmpeg Media Optimizer (Video + WebP)"]
    INF --> PUSH["Web Push Notifications (VAPID)"]
```

- **Backend:** C# 12 · .NET 8 · ASP.NET Core · Entity Framework Core
- **Frontend:** Blazor Interactive Server · TailwindCSS · FontAwesome 6 · Progressive Web App (Service Worker)
- **Real-Time Engine:** SignalR + In-Memory Real-Time Sync Service (تحديث لحظي بدون ريفريش)
- **Database & Storage:** PostgreSQL (Npgsql) · Persistent Data Protection Keyring · Automated JSON Backups
- **Media Optimization:** Chunked HTTP Upload (`2 MB` chunks) · Client-side WebP compression · FFmpeg `H.264 +faststart`
- **Messaging & Notifications:** Web Push (`VAPID`) · Node.js + Express + `@whiskeysockets/baileys` WhatsApp Microservice
- **Reports & Utilities:** `ClosedXML` (Excel) · `QRCoder` & `html5-qrcode` (QR Attendance) · `BCrypt.Net-Next`
- **Mobile Packaging:** PWA + Capacitor (`Android` & `iOS`)
- **Infrastructure:** Docker & Docker Compose · Nginx Proxy Manager · Cloudflare CDN

---

## 🛡️ الأمان والأداء (Security & Performance)

- **حماية الهوية وكلمات المرور:** تشفير كلمات المرور عبر `BCrypt`، وحماية مفاتيح الجلسات عبر `ASP.NET Data Protection` محفوظة بشكل دائم.
- **عزل كامل للبيانات (Multi-Tenant Isolation):** كل اجتماع معزول تماماً عبر `TenantId` ونطاقه الفرعي.
- **ترويسات أمان مؤسسية (`SecurityHeadersMiddleware`):** `CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy`, و`HSTS`.
- **مكافحة الهجمات:** `Rate Limiting` مدمج على جميع واجهات الـ API ورفع الملفات (`GeneralApiLimiter` / `MediaUploadLimiter`).
- **الخصوصية الرعوية:** فصل كامل لملاحظات الاعتراف والإرشاد السرية لتظهر للأب الكاهن فقط.
- **سرعة فائقة:** ضغط الاستجابات (`Brotli + Gzip`)، بث فيديو غير مخزن مؤقتاً (`X-Accel-Buffering: no`) مع `HTTP 206 Range Requests`، وكاش CDN موحد (`Cache-Control: immutable`) يخدم جميع الاجتماعات الفرعية من نقطة واحدة.

---

## 🌐 النطاقات والصفحات الرئيسية

| الصفحة | المسار |
| --- | --- |
| الرئيسية ونبض الاجتماع | `/` |
| تسجيل الدخول الموحد | `/login` |
| الخلوة اليومية وشجرة النعمة | `/devotion` • `/khelwa` |
| حائط «تأمل فارق في يومي» | `/reflections` • `/taamol` • `/fellowship` |
| الحضور والانصراف (QR & Offline) | `/attendance` |
| مجتمع وشات الخدمة | `/community` |
| المخدومين والمراحل والخدام | `/members` • `/stages` • `/servants` |
| الافتقاد الرعوي | `/visitations` |
| الإعلانات والرحلات والمسابقات | `/announcements` • `/quizzes` • `/competitions` |
| الملف الشخصي والإعدادات | `/profile` |
| لوحة تحكم السوبر أدمن | `/admin` |

---

## 📄 حقوق الملكية والتطوير

تم تطوير وتشغيل منصة **فارق معايا (Fareq M3aya)** بواسطة **[Minova Enterprise](https://minovaenterprise.com/)** لحلول التكنولوجيا والتحول الرقمي الذكي.  
جميع الحقوق محفوظة © 2026.
