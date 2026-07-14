---
order: 157
title: 'كيف تنشر تطبيق Nuxt؟'
difficulty: 'intermediate'
tags: ['nuxt', 'tooling']
summary: 'Nitro يترجم تطبيقك لأي منصة. nuxt build لخوادم SSR/الخوادم اللاخطية، nuxt generate للملفات الثابتة.'
---

Nuxt يستخدم Nitro كمحرك خادم، الذي يترجم تطبيقك لأي منصة استضافة. تبني مرة واحدة، و Nitro يكيّف المخرجات للهدف: خادم Node.js، ملفات ثابتة، دوال خادم لاخطية، أو عمال طرفية.

## أمرا البناء

**`nuxt build`** ينتج خادمًا يتعامل مع SSR ومسارات API والعرض الديناميكي:

```bash
nuxt build
node .output/server/index.mjs
```

**`nuxt generate`** يعرض كل صفحة مسبقًا إلى HTML ثابت:

```bash
nuxt generate
# انشر .output/public/ على أي مستضيف ثابت
```

## الإعدادات المسبقة (Presets)

أخبر Nitro بالمنصة التي تستهدفها:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  nitro: {
    preset: 'vercel'
  }
})
```

أو عيّنها في وقت البناء:

```bash
NITRO_PRESET=cloudflare-pages nuxt build
```

معظم المنصات تُكتشف تلقائيًا، لذا غالبًا لا تحتاج لتعيين preset على الإطلاق.

## أمثلة المنصات

### Vercel

صفر إعدادات. Vercel يكتشف Nuxt تلقائيًا:

```bash
npm i -g vercel
vercel
```

يدعم SSR ومسارات API ودوال edge ونشر المعاينة مباشرة.

### Netlify

```bash
npm i -g netlify-cli
netlify deploy --prod
```

جيد للمواقع كثيفة الثبات. SSR يعمل كدوال خادم لاخطية.

### Cloudflare Pages

```bash
NITRO_PRESET=cloudflare-pages nuxt build
```

نطاق ترددي غير محدود في الطبقة المجانية. تطبيقك يعمل على شبكة Cloudflare edge، قريبة من المستخدمين عالميًا. بعض واجهات Node.js غير متوفرة في Workers.

### خادم Node.js (VPS، Docker)

```bash
nuxt build
PORT=3000 node .output/server/index.mjs
```

تحكم كامل. يعمل على أي خادم يشغّل Node.js.

### Docker

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/.output .output
ENV PORT=3000
EXPOSE 3000
CMD ["node", ".output/server/index.mjs"]
```

```bash
docker build -t my-app .
docker run -p 3000:3000 my-app
```

## اختيار منصة

| الاحتياج                                       | المنصة                 |
| ------------------------------------------ | ------------------------ |
| أسرع إعداد، أفضل تجربة مطور                    | Vercel                   |
| موقع ثابت مع نماذج مدمجة            | Netlify                  |
| أفضل أداء عالمي، تكلفة منخفضة على نطاق واسع | Cloudflare Pages         |
| تحكم كامل، بنية تحتية موجودة      | Node.js على VPS أو Docker |

## متغيرات البيئة في الإنتاج

قيم إعدادات وقت التشغيل تأتي من متغيرات البيئة:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  runtimeConfig: {
    secretKey: '', // خادم فقط، يقرأ NUXT_SECRET_KEY
    public: {
      apiBase: '' // عميل + خادم، يقرأ NUXT_PUBLIC_API_BASE
    }
  }
})
```

عيِّنها في لوحة تحكم المنصتك أو ملف `.env`. Nuxt يربط متغيرات البيئة المسبوقة بـ `NUXT_` بمفاتيح الإعدادات تلقائيًا.

## دليل .output

بعد البناء، كل شيء موجود في `.output/`:

```
.output/
├── server/
│   └── index.mjs      ← نقطة دخول الخادم
├── public/
│   └── _nuxt/          ← أصول العميل (JS, CSS)
└── nitro.json          ← بيانات وصف البناء
```

هذا الدليل مكتفي ذاتيًا. انسخه إلى أي خادم وشغّله.

انظر أيضًا: [ما هي أوضاع العرض في Nuxt؟](/ar/q/nuxt-rendering-modes) · [كيف تعمل مسارات خادم Nitro؟](/ar/q/nuxt-nitro-server-routes) · [كيف يعمل العرض الهجين في Nuxt؟](/ar/q/nuxt-hybrid-rendering)

## المراجع

- [النشر](https://nuxt.com/docs/getting-started/deployment) - توثيق Nuxt
- [إعدادات نشر Nitro](https://nitro.build/deploy) - توثيق Nitro
- [nuxt build](https://nuxt.com/docs/api/commands/build) - توثيق Nuxt
