---
order: 150
title: 'ما هي اصطلاحات هيكل دليل Nuxt؟'
difficulty: 'beginner'
tags: ['nuxt', 'architecture', 'vite']
summary: 'مبني على الاصطلاحات: pages/ للمسارات، server/api/ للنقاط النهائية، composables/ للاستيراد التلقائي، components/ للمكونات المسجلة تلقائيًا.'
---

Nuxt مبني على الاصطلاحات. هيكل الدليل هو الإعداد. مكان وضع الملف يحدد ما يفعله: ملف `.vue` في `pages/` يصبح مسارًا، ملف `.ts` في `server/api/` يصبح نقطة نهاية API، composable في `composables/` يُستورد تلقائيًا. لا تربط الأشياء يدويًا.

<img src="/diagrams/en/nuxt-directory-structure.svg" alt="شجرة مشروحة لهيكل دليل Nuxt مع أوصاف الأدوار" style="max-width: 100%;" />

## هيكل المشروع الكامل

```
my-app/
├── app.vue                  ← المكون الجذر
├── nuxt.config.ts           ← إعدادات وقت البناء
├── app.config.ts            ← إعدادات وقت تشغيل التطبيق
├── error.vue                ← صفحة خطأ مخصصة
├── components/              ← مكونات Vue مستوردة تلقائيًا
├── composables/             ← composables مستوردة تلقائيًا
├── utils/                   ← دوال مساعدة مستوردة تلقائيًا
├── pages/                   ← توجيه قائم على الملفات
├── layouts/                 ← أغلفة تخطيط للصفحات
├── middleware/              ← middleware للمسار
├── plugins/                 ← إضافات Vue (مسجلة تلقائيًا)
├── assets/                  ← تُعالج بواسطة أداة التجميع (CSS, images, fonts)
├── public/                  ← تُخدم كما هي (favicon, robots.txt)
├── server/                  ← كود خادم Nitro
│   ├── api/                 ← مسارات API (/api/*)
│   ├── routes/              ← مسارات الخادم (بدون بادئة /api)
│   ├── middleware/          ← middleware الخادم (كل طلب)
│   ├── plugins/             ← إضافات بدء تشغيل الخادم
│   └── utils/               ← أدوات خادم مستوردة تلقائيًا
├── layers/                  ← طبقات محلية (مفحوصة تلقائيًا)
└── modules/                 ← وحدات Nuxt محلية
```

## ماذا يفعل كل دليل

### components/

مستورد تلقائيًا حسب اسم الملف. أسماء المجلدات تصبح بادئات:

```
components/
├── AppHeader.vue            → <AppHeader />
├── base/
│   └── Button.vue           → <BaseButton />
└── form/
    └── Input.vue            → <FormInput />
```

### composables/

الملفات ذات المستوى الأعلى تُستورد تلقائيًا:

```
composables/
├── useAuth.ts               → useAuth() متاحة في كل مكان
├── useCart.ts               → useCart() متاحة في كل مكان
└── helpers/
    └── validate.ts          → غير مستوردة تلقائيًا (متداولة)
```

### pages/

كل ملف يصبح مسارًا:

```
pages/
├── index.vue                → /
├── about.vue                → /about
├── blog/
│   ├── index.vue            → /blog
│   └── [slug].vue           → /blog/:slug
└── [...slug].vue            → مسار شامل
```

بدون دليل `pages/`، لا يتم تضمين vue-router على الإطلاق.

### layouts/

أغلفة تحيط بمحتوى الصفحة:

```
layouts/
├── default.vue              ← تستخدمه كل الصفحات ما لم يتم تجاوزه
└── admin.vue                ← الصفحات تختاره عبر definePageMeta
```

### middleware/

حراس تنقل المسار:

```
middleware/
├── auth.ts                  ← يُطبّق لكل صفحة عبر definePageMeta
└── analytics.global.ts      ← يعمل على كل تغيير مسار
```

### plugins/

تشغيل الكود عند بدء التطبيق. مسجل تلقائيًا، مرتب حسب اسم الملف:

```
plugins/
├── 01.auth.ts               ← يعمل أولاً
├── 02.analytics.client.ts   ← عميل فقط
└── 03.logger.server.ts      ← خادم فقط
```

### server/

كل شيء هنا يعمل في Nitro، وليس في Vue:

```
server/
├── api/users.get.ts         → GET /api/users
├── api/users.post.ts        → POST /api/users
├── api/users/[id].ts        → /api/users/:id
├── middleware/log.ts         ← يعمل على كل طلب خادم
├── plugins/db.ts            ← يعمل مرة واحدة عند بدء الخادم
└── utils/db.ts              ← مستورد تلقائيًا في كود الخادم
```

### public/ مقابل assets/

ملفات `public/` تُخدم كما هي في عنوان URL الجذر:

```
public/favicon.ico           → /favicon.ico
public/robots.txt            → /robots.txt
```

ملفات `assets/` تُعالج بواسطة أداة التجميع (مبخوتة، محسّنة):

```vue
<template>
  <img src="~/assets/images/hero.png" />
</template>

<style>
@import '~/assets/css/main.css';
</style>
```

## اصطلاحات تسمية الملفات

| النمط                      | المعنى                         |
| ---------------------------- | ------------------------------- |
| `[param].vue`                | معامل مسار ديناميكي         |
| `[[param]].vue`              | معامل مسار اختياري        |
| `[...slug].vue`              | مسار شامل                 |
| `(group)/`                   | مجموعة مسار (مجلد ليس في URL) |
| `.client.vue` / `.client.ts` | عميل فقط                     |
| `.server.vue` / `.server.ts` | خادم فقط                     |
| `.global.ts`                 | middleware عام               |

## الملفات الخاصة

| الملف             | الغرض                                      |
| ---------------- | -------------------------------------------- |
| `app.vue`        | المكون الجذر (اختياري إذا كان `pages/` موجودًا) |
| `nuxt.config.ts` | إعدادات وقت البناء (modules, Vite, Nitro)     |
| `app.config.ts`  | إعدادات وقت التشغيل (theme, feature flags)        |
| `error.vue`      | صفحة خطأ مخصصة                            |
| `.env`           | متغيرات البيئة                        |

## كل شيء اختياري

تنشئ فقط الأدلة التي تحتاجها. تطبيق Nuxt الأدنى يمكن أن يكون مجرد `app.vue` و `nuxt.config.ts`. أضف `pages/` عندما تحتاج توجيهًا، `server/api/` عندما تحتاج نقاط نهاية API، `components/` عندما يكون لديك مكونات مشتركة.

انظر أيضًا: [كيف يعمل التوجيه القائم على الملفات في Nuxt؟](/ar/q/nuxt-file-based-routing) · [كيف يعمل الاستيراد التلقائي في Nuxt؟](/ar/q/nuxt-auto-imports) · [ما هي طبقات Nuxt؟](/ar/q/nuxt-layers)

## المراجع

- [هيكل الدليل](https://nuxt.com/docs/guide/directory-structure) - توثيق Nuxt
- [app.vue](https://nuxt.com/docs/guide/directory-structure/app) - توثيق Nuxt
- [nuxt.config.ts](https://nuxt.com/docs/guide/directory-structure/nuxt-config) - توثيق Nuxt
