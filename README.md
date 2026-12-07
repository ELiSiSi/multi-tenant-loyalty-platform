# 🚀 Enterprise Loyalty Program — Multi-Tenant SaaS Platform

[![CI/CD Pipeline](https://github.com/ELiSiSi/multi-tenant-loyalty-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/ELiSiSi/multi-tenant-loyalty-platform/actions/workflows/ci.yml)
[![Docker Image](https://github.com/ELiSiSi/multi-tenant-loyalty-platform/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/ELiSiSi/multi-tenant-loyalty-platform/actions/workflows/docker-publish.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8%2B-blue.svg)](https://www.typescriptlang.org/)
[![Fastify](https://img.shields.io/badge/Fastify-5.x-black.svg)](https://www.fastify.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0-green.svg)](https://www.mongodb.com/)
[![License: ISC](https://img.shields.io/badge/License-ISC-yellow.svg)](https://opensource.org/licenses/ISC)

منصة برامج الولاء ونقاط المكافآت متعددة المستأجرين (**Multi-Tenant SaaS Loyalty Engine**) مبنية بمعمارية نموذجية فائقة السرعة والقوة باستخدام **TypeScript** و **Fastify** و **MongoDB**. مصممة بمستوى منصات التجارة الكبرى مثل **نون (Noon)** و **أمازون (Amazon)** لخدمة آلاف الشركات والمتاجر في وقت واحد مع عزل أمني كامل للبيانات، وسجل نقاط مزدوج القيد غير قابل للتلاعب (**Double-Entry Points Ledger**)، ومحرك حملات وحجوزات ذكي، وتكامل ويب هوك (**Webhooks**) مع أنظمة نقاط البيع (POS).

---

## 📑 جدول المحتويات / Table of Contents
- [✨ المميزات الرئيسية (Core Features)](#-المميزات-الرئيسية-core-features)
- [🏛 المعمارية البرمجية (Modular Architecture)](#-المعمارية-البرمجية-modular-architecture)
- [🔐 العزل متعدد المستأجرين (Multi-Tenancy Isolation)](#-العزل-متعدد-المستأجرين-multi-tenancy-isolation)
- [💳 محرك النقاط وسجل القيد المزدوج (Points Ledger Engine)](#-محرك-النقاط-وسجل-القيد-المزدوج-points-ledger-engine)
- [👑 مستويات العضوية (VIP Dynamic Tiers)](#-مستويات-العضوية-vip-dynamic-tiers)
- [🎁 القسائم والمكافآت (Coupons & Rewards Vouchers)](#-القسائم-والمكافآت-coupons--rewards-vouchers)
- [📅 الحجوزات وإلغاء التعليق التلقائي (Bookings & Auto-Cancel)](#-الحجوزات-وإلغاء-التعليق-التلقائي-bookings--auto-cancel)
- [🔗 أحداث الويب هوك (HMAC Signed Webhooks)](#-أحداث-الويب-هوك-hmac-signed-webhooks)
- [🛠 التثبيت والتشغيل السريع (Quickstart)](#-التثبيت-والتشغيل-السريع-quickstart)
- [🧪 الاختبارات الشاملة (Deep Automated Tests)](#-الاختبارات-الشاملة-deep-automated-tests)
- [🐳 حاويات دوكر (Docker & Compose)](#-حاويات-دوكر-docker--compose)
- [🤖 خطوط سير العمل (GitHub Actions CI/CD)](#-خطوط-سير-العمل-github-actions-cicd)
- [📖 توثيق الـ API (OpenAPI / Swagger)](#-توثيق-ال--api-openapi--swagger)

---

## ✨ المميزات الرئيسية (Core Features)

1. **أداء فائق مع Fastify & TypeScript**:
 - سرعة معالجة تصل إلى 4x مقارنة بـ Express مع دعم كامل للـ Asynchronous pipeline ونظام الـ Plugins والـ Hooks.
 - كتابة الكود بنسبة 100% بنظام TypeScript الصارم (Strict Mode) مع فحص شامل للأنواع.
2. **عزل كامل للبيانات (Multi-Tenant Data Isolation)**:
 - تحديد المستأجر ديناميكيًا عبر ترويسات `x-tenant-id` أو `x-tenant-slug` أو عبر الـ Subdomain.
 - منع اختراق البيانات بين الشركات (Cross-Tenant Tampering Prevention).
 - باقات اشتراك مرنة (`Free`, `Starter`, `Growth`, `Enterprise`) مع حدود وحصص استخدام ديناميكية (Quotas).
3. **سجل نقاط مزدوج القيد غير قابل للتغيير (Immutable Double-Entry Ledger)**:
 - عمليات رصيد ذرية (Atomic `$inc`) تمنع التداخل اللحظي وحالات السباق (Race Conditions).
 - منع الرصيد السالب تماماً عبر شروط مسبقة ذرية في قاعدة البيانات.
 - دعم مفاتيح منع التكرار المالية (`x-idempotency-key`) لضمان عدم احتساب أو خصم العملية مرتين.
 - محرك انتهاء صلاحية النقاط التلقائي (Points Expiry Engine).
4. **مستويات VIP للأعضاء (Bronze, Silver, Gold, Platinum)**:
 - ترقية فورية وتلقائية لمستوى العميل فور تجاوزه حد النقاط التاريخية.
 - مضاعف نقاط ديناميكي (مثل 1.25x للفضي، 1.5x للذهبي، 2.0x للبلاتيني).
5. **محرك الحملات الترويجية والعروض (Smart Campaign Engine)**:
 - حملات مضاعفة النقاط (2x Weekend Points) أو نقاط إضافية مقطوعة (Flat Bonus).
 - استهداف فئات محددة وتحديد ميزانية قصوى للنقاط وتحديد تاريخ بدء وانتهاء.
6. **نظام القسائم والمكافآت (Coupons & Digital Vouchers)**:
 - قسائم خصم بنسبة مئوية أو قيمة ثابتة مع قيود الحد الأدنى للطلب والحد الأقصى للخصم.
 - كتالوج هدايا يستبدل بالنقاط مع إصدار كود قسيمة فريد (Voucher Code) والتحقق منه من قبل الكاشير.
7. **نظام حجوزات متكامل مع تحرير المقاعد المعلقة (Reservation Hold & Auto-Cancel)**:
 - تعليق الحجز والمقعد لفترة مؤقتة (Hold Window).
 - عامل خلفي دوري (Background Cron Worker) يقوم بإلغاء الحجوزات غير المدفوعة وإعادة النقاط المحتجزة فورًا.
8. **تكاملات خارجية وتنبيهات الويب هوك (HMAC Webhooks)**:
 - إرسال أحداث فورية وموقعة بشفرة `HMAC-SHA256` لمتاجر التجارة وأنظمة الكاشير (Shopify, WooCommerce, Custom POS).
9. **سجل التدقيق المؤسسي والتحليلات (Audit Trail & SaaS Analytics)**:
 - تسجيل عمليات التعديل الحساسة من قبل المدراء لأغراض الامتثال (SOC2 / ISO).
 - لوحة قياس مؤشرات الأداء: إجمالي النقاط المصدرة والمستردة، التزامات الرصيد المستحقة، ومعدل الاسترداد.

---

## 🏛 المعمارية البرمجية (Modular Architecture)

تم تقسيم المشروع بنمط **Domain-Driven Modular Architecture**:

```
src/
├── types/                     # الأنواع العامة وتوسيع FastifyRequest (User, Tenant, Idempotency)
├── config/                    # إعدادات البيئة (Zod Validated Env)، وقاعدة البيانات، والـ Swagger
├── constants/                 # الأدوار (Roles)، والصلاحيات (Permissions)، والباقات (Plans)، ومستويات VIP
├── errors/                    # فئات الأخطاء المخصصة والمعالج العام للأخطاء (Fastify Error Handler)
├── middlewares/               # خطافات التوثيق، والتفويض (RBAC)، وعزل المستأجر، ومفتاح منع التكرار
├── utils/                     # مساعدة التشفير والهاش والبريد الإلكتروني وتنسيق الردود القياسية
├── modules/                   # الوحدات الوظيفية المستقلة (Domain Modules):
│   ├── auth/                  # التسجيل، تسجيل الدخول، تدوير الـ Refresh Tokens، استعادة كلمة المرور
│   ├── tenant/                # إدارة الشركات المشتركة، الباقات، السعة، الإعدادات المخصصة
│   ├── user/                  # إدارة الأعضاء، الملف الشخصي، إعادة حساب المستوى تلقائيًا
│   ├── points/                # سجل القيد المزدوج، محرك احتساب النقاط الذري، مانع الرصيد السالب
│   ├── campaign/              # محرك الحملات الترويجية، الشروط، والقواعد الزمنية
│   ├── coupon/                # أكواد الخصم والتحقق منها وحساب الخصم الفعلي
│   ├── reward/                # كتالوج الهدايا، الاستبدال بالنقاط، إصدار وتفعيل القسائم
│   ├── booking/               # الحجوزات، تعليق المقاعد، استرداد النقاط في حالة الإلغاء
│   ├── payment/               # تسجيل المدفوعات واكتساب النقاط التلقائي
│   ├── webhook/               # إدارة الاشتراكات وإرسال الأحداث الموقعة رقمياً
│   ├── audit/                 # سجل التدقيق والامتثال الأمني
│   └── analytics/             # التحليلات المالية ومؤشرات الأداء للولاء (Liability & Redemption)
├── jobs/                      # العمال الدورية الخلفية (إلغاء الحجوزات المنتهية، انتهاء صلاحية النقاط)
├── scripts/                   # سكريبتات تهيئة البيانات التوضيحية (Seed Enterprise Demo)
├── app.ts                     # مصنع تطبيق Fastify وتثبيت المكونات والحماية
└── server.ts                  # نقطة الانطلاق وإدارة إشارات الإيقاف السلس (Graceful Shutdown)
```

---

## 🔐 العزل متعدد المستأجرين (Multi-Tenancy Isolation)

تعتمد المنصة على نمط **Shared-Database / Logical-Isolation**:
- كل سجل بيانات في النظام يحتوي على مرجع `tenantId`.
- يقوم الـ `tenantContext` Middleware بقراءة المستأجر من:
 1. ترويسة `x-tenant-id` (المعرف الفريد)
 2. ترويسة `x-tenant-slug` (مثل `noon` أو `rehletna`)
 3. أو من بيانات المستخدم المسجل دخوله في النظام.
- يتم تطبيق فلترة إجبارية على كل استعلامات قاعدة البيانات، ويمنع أي مستخدم من الوصول إلى بيانات شركة أخرى بقرار فوري `403 Forbidden`.

---

## 💳 محرك النقاط وسجل القيد المزدوج (Points Ledger Engine)

في الأنظمة البسيطة يحدث خلل عندما يتم تعديل رصيد العميل مباشرة `user.points += 50`، مما يسبب حالات سباق (Race Conditions) أو خسارة لتسجيل العمليات.
في هذا النظام:
- كل نقطة تدخل أو تخرج يتم تسجيلها في **`PointsLedger`** غير قابل للتعديل يحتوي على:
 `{ tenantId, userId, type, amount, balanceAfter, referenceType, referenceId, idempotencyKey, expiresAt }`.
- عمليات الخصم تتم بشرط ذري:
  ```typescript
  UserModel.findOneAndUpdate(
    { _id: userId, availablePoints: { $gte: amount } },
    { $inc: { availablePoints: -amount, totalPoints: -amount } }
  );
  ```
 إذا كان الرصيد غير كافٍ، يفشل الاستعلام تلقائياً ولا يمكن أبداً أن يصبح الرصيد سالباً تحت أي ظرف من ظروف الضغط المتزامن!
- ترويسة `x-idempotency-key` تحمي نقاط البيع والعمليات الشبكية من التكرار المزدوج.

---

## 👑 مستويات العضوية (VIP Dynamic Tiers)

| المستوى (Tier) | النقاط التاريخية المطلوبة | مضاعف النقاط (Multiplier) | المزايا |
| :--- | :---: | :---: | :--- |
| **Bronze** | 0 | 1.0x | المعدل القياسي، العروض الموسمية |
| **Silver** | 2,000 | 1.25x | مضاعف 1.25x، هدية عيد الميلاد، دعم ذو أولوية |
| **Gold** | 10,000 | 1.5x | مضاعف 1.5x، حجوزات مجانية، وصول حصري للمكافآت |
| **Platinum** | 25,000 | 2.0x | مضاعف 2.0x ضعف النقاط، بدون انتهاء صلاحية، كونسيرج خاص |

---

## 🛠 التثبيت والتشغيل السريع (Quickstart)

### المتطلبات الأساسية
- Node.js (الإصدار 22 أو 24)
- MongoDB (الإصدار 6.0 أو 7.0)

### 1. تثبيت الحزم
```bash
npm install
```

### 2. إعداد المتغيرات البيئية
قم بنسخ ملف `.env.example` إلى `.env`:
```bash
cp .env.example .env
```

### 3. ملء بيانات تجريبية مؤسسية فورية (Seed)
يقوم هذا الأمر بإنشاء حساب السوبر أدمن، وشركتين (مثل نون)، وحملات وعروض وقسائم وحسابات ذهبية وفضية جاهزة:
```bash
npm run seed
```

### 4. تشغيل السيرفر في وضع التطوير (Hot-Reload)
```bash
npm run dev
```

### 5. فحص الأنواع وبناء المشروع للإنتاج
```bash
npm run type-check
npm run build
npm start
```

---

## 🧪 الاختبارات الشاملة (Deep Automated Tests)

تم تضمين اختبارات تكاملية ووحدية شاملة مبنية بـ **Vitest**:
- اختبار منع التكرار ومحرك سجل النقاط المزدوج (`tests/unit/pointsEngine.test.ts`)
- اختبار عزل المستأجرين الأمني الصارم (`tests/integration/tenantIsolation.test.ts`)
- اختبار التوثيق والأدوار والصلاحيات (`tests/integration/auth.test.ts`)
- اختبار القسائم واستبدال الهدايا وتفعيل الكاشير (`tests/integration/couponRedemption.test.ts`)
- اختبار دورة حياة الحجوزات والإلغاء التلقائي (`tests/integration/bookingLifecycle.test.ts`)

لتشغيل الاختبارات:
```bash
npm test
```
لتشغيلها في وضع المراقبة:
```bash
npm run test:watch
```

---

## 🐳 حاويات دوكر (Docker & Compose)

تم تجهيز بيئة تشغيل إنتاجية كاملة:
- **Dockerfile**: مبني بنمط Multi-stage خفيف الوزن يعتمد على `node:22-alpine` مع مستخدم غير جذري آمن (`nodejs`).
- **docker-compose.yml**: يطلق حزمة متكاملة تضم:
 1. تطبيق الـ API (`api`)
 2. قاعدة بيانات MongoDB مع مجموعة نسخ متماثلة (`replicaSet=rs0`) لدعم المعاملات الذرية
 3. خادم Redis للكاش وتوزيع معدل الطلبات
 4. لوحة تحكم Mongo Express على المنفذ `8081`

للتشغيل المباشر:
```bash
docker compose up -d --build
```
لفحص حالة الحاويات:
```bash
docker compose ps
```

---

## 🤖 خطوط سير العمل (GitHub Actions CI/CD)

يحتوي مجلد `.github/workflows/` على ملفين احترافيين:
1. **`ci.yml`**:
 - يعمل تلقائياً عند أي `push` أو `pull_request`.
 - يقوم بتشغيل مصفوفة اختبار على Node 22 و Node 24.
 - يطلق خدمات MongoDB و Redis داخل الحاوية.
 - ينفذ فحص الـ TypeScript (`type-check`)، والاختبارات التلقائية (`npm test`)، وبناء الإنتاج (`npm run build`).
2. **`docker-publish.yml`**:
 - يبني حاوية الإنتاج المتعددة المنصات ويرفعها إلى سجل حاويات جيت هب (`ghcr.io`).
 - يفحص الصورة ضد الثغرات الأمنية باستخدام ماسح **Trivy**.

---

## 📖 توثيق الـ API (OpenAPI / Swagger)

بمجرد تشغيل السيرفر، يمكنك الدخول إلى التوثيق التفاعلي الكامل لجميع المسارات مع دعم تجربة التوثيق بـ Bearer Token:
🔗 **رابط التوثيق**: `http://localhost:3000/docs`

فحص صحة السيرفر اللحظي (Health Check):
🔗 `http://localhost:3000/health`

---

## 👥 بيانات تسجيل الدخول للتجربة الفورية (Demo Accounts)

بعد تشغيل `npm run seed`:

- **السوبر أدمن (Super Admin)**:
 - البريد: `superadmin@loyaltyplatform.io`
 - كلمة المرور: `SuperAdmin123!`
- **مدير شركة نون (Tenant Admin - Noon)**:
 - البريد: `admin@noon.com`
 - كلمة المرور: `NoonAdmin123!`
 - الترويسة: `x-tenant-slug: noon`
- **عضو VIP ذهبي (Gold VIP Member)**:
 - البريد: `sultan@gold.com`
 - كلمة المرور: `Password123!`
