---
order: 146
title: 'ما هو Nuxt وما أوضاع التقديم التي يدعمها؟'
difficulty: 'beginner'
tags: ['nuxt']
summary: 'يدعم Nuxt SSR (افتراضي)، SPA، SSG، والتقديم الهجين. استخدم routeRules لمزج الاستراتيجيات لكل مسار.'
---

Nuxt هو إطار عمل كامل المكدس مبني على Vue. يضيف تقديم من جانب الخادم وتوجيه قائم على الملفات واستيرادات تلقائية وأدوات لجلب البيانات ومحرك خادم (Nitro) خارج الصندوق. ما يميزه هو أنه يمكنك اختيار كيف يتم تقديم كل صفحة: على الخادم، أو على العميل، أو في وقت البناء، أو مزيج من الثلاثة.

## التقديم الشامل (SSR، افتراضي)

الخادم ينفذ كود Vue الخاص بك، وينشئ HTML، ويرسله إلى المتصفح. ثم يتم تحميل JavaScript ويتم التhydration للصفحة لجعلها تفاعلية.

```ts
// nuxt.config.ts — هذا هو الإعداد الافتراضي
export default defineNuxtConfig({
  ssr: true
})
```

يظهر المتصفح المحتوى فورًا (جيد لـ SEO والأداء المدرك)، ثم يتولى Vue المسؤولية للتفاعل.

## التقديم من جانب العميل (SPA)

الخادم يرسل غلاف HTML فارغ، و Vue يقوم بعرض كل شيء في المتصفح.

```ts
export default defineNuxtConfig({
  ssr: false
})
```

أسهل في التطوير (لا قيود SSR)، أرخص في الاستضافة (ملفات ثابتة)، لكن لا يوجد محتوى في HTML الأولي. استخدمه للوحات التحكم وصفحات المشرف والتطبيقات التي تتطلب مصادقة حيث لا يهم SEO.

## التوليد الثابت (SSG)

تقديم الصفحات مسبقًا إلى HTML في وقت البناء. النتيجة هي مجموعة من الملفات الثابتة التي يمكنك نشرها في أي مكان.

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },
    '/about': { prerender: true },
    '/blog/**': { prerender: true }
  }
})
```

أو أنشئ الموقع بالكامل باستخدام `nuxt generate`.

## التقديم الهجين (القوة الحقيقية)

مزج أوضاع التقديم لكل مسار باستخدام `routeRules`. كل مسار يمكن أن يكون له استراتيجيته الخاصة:

```ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },
    '/blog/**': { isr: 3600 },
    '/admin/**': { ssr: false },
    '/api/**': { cors: true }
  }
})
```

| القاعدة              | ماذا تفعل                                                      |
| ----------------- | ----------------------------------------------------------------- |
| `prerender: true` | إنشاء HTML ثابت في وقت البناء                                |
| `ssr: false`      | جانب العميل فقط (SPA)                                            |
| `isr: 3600`       | إعادة التوليد الثابت التدريجي، إعادة التوليد بعد ساعة واحدة          |
| `swr: true`       | استخدم القديم وأعد التحقق، خدمة المخزن مؤقتًا وإعادة التوليد في الخلفية |

يمكنك أيضًا تعريف قواعد المسار مضمنة في الصفحة:

```vue
<script setup>
defineRouteRules({ prerender: true })
</script>
```

<img src="/diagrams/en/nuxt-rendering-modes.svg" alt="مخطط مقارنة لأوضاع التقديم في Nuxt: SSR، SPA، SSG، والهجين" style="max-width: 100%;" />

## المحتوى الخاص بالعميل فقط

عندما لا يمكن تشغيل أجزاء من الصفحة على الخادم (APIs المتصفح، أدوات الطرف الثالث):

```vue
<template>
  <ClientOnly>
    <BrowserOnlyChart />
    <template #fallback>
      <p>جاري تحميل الرسم البياني...</p>
    </template>
  </ClientOnly>
</template>
```

في السكريبت، استخدم `import.meta.server` و `import.meta.client` لتفرع المنطق:

```ts
if (import.meta.client) {
  window.addEventListener('resize', handleResize)
}
```

## متى تستخدم أي وضع

| السيناريو                        | وضع التقديم           |
| ------------------------------- | ------------------------ |
| موقع تسويقي، مدونة، وثائق      | SSG (`prerender: true`)  |
| تجارة إلكترونية بأسعار متغيرة | ISR أو SWR               |
| لوحة تحكم خلف تسجيل الدخول          | SPA (`ssr: false`)       |
| صفحات ديناميكية مهمة لـ SEO      | SSR (افتراضي)            |
| مزيج من كل ما سبق            | هجين مع `routeRules` |

انظر أيضًا: [كيف يعمل التقديم الهجين في Nuxt؟](/ar/q/nuxt-hybrid-rendering) · [كيف تنشر تطبيق Nuxt؟](/ar/q/nuxt-deployment) · [كيف يعمل جلب البيانات في Nuxt؟](/ar/q/nuxt-data-fetching)

## المراجع

- [التقديم](https://nuxt.com/docs/guide/concepts/rendering) - وثائق Nuxt
- [قواعد المسار](https://nuxt.com/docs/api/nuxt-config#routerules) - وثائق Nuxt
- [التقديم المسبق](https://nuxt.com/docs/getting-started/prerendering) - وثائق Nuxt
