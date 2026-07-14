---
order: 165
title: 'كيف تنقح طلبات SSR التي لا تمر عبر المتصفح؟'
difficulty: 'advanced'
tags: ['nuxt', 'ssr', 'debugging', 'vueuse']
summary: 'استخدم معترضات $fetch، متغيرات DEBUG البيئية، علامة خادم Nuxt DevTools، أو أدوات البروكسي. أدوات مطوري المتصفح لا يمكنها رؤية طلبات HTTP من جانب الخادم.'
---

أثناء SSR، تخرج طلبات HTTP من عملية خادم Node.js، وليس من المتصفح. لا توجد علامة شبكة (Network tab). الخادم يجلب البيانات، يعرض HTML، ويرسلها إلى العميل. إذا فشل استدعاء API أو أعاد بيانات غير متوقعة أثناء SSR، لن تراها في أدوات مطوري المتصفح. أنت بحاجة إلى مراقبة من جانب الخادم: معترضات تسجل في الطرفية، أدوات بروكسي تلتقط حركة المرور الخارجة، ولوحة طلبات الخادم في Nuxt DevTools.

## المشكلة

```vue
<script setup>
// أثناء SSR، هذا الطلب يحدث على الخادم
// إذا فشل، يظهر الخطأ في الطرفية، وليس في المتصفح
const { data } = await useFetch('/api/users')
</script>
```

<PlaygroundLink code="<script setup>
// During SSR, this request happens on the server
// If it fails, the error appears in the terminal, not in the browser
const { data } = await useFetch('/api/users')
</script>" />

إذا أعاد `/api/users` خطأ 500 أثناء SSR، تظهر الصفحة ببيانات فارغة (أو حالة خطأ). علامة الشبكة في المتصفح تظهر فقط استجابة HTML النهائية من خادم Nuxt، وليس استدعاءات API المنبع التي قام بها الخادم لبناء ذلك HTML.

## التسجيل باستخدام معترضات $fetch

أنشئ إضافة خاصة بالخادم تنشئ نسخة `$fetch` مخصصة مع تسجيل. لا تستبدل `globalThis.$fetch` مباشرة. Nuxt يعتمد عليه داخليًا، وقد يتسبب استبداله في آثار جانبية غير متوقعة:

```ts
// plugins/debug-ssr.server.ts
export default defineNuxtPlugin(() => {
  const debugFetch = $fetch.create({
    onRequest({ request, options }) {
      console.log('[SSR Request]', options.method || 'GET', request)
    },
    onRequestError({ request, error }) {
      console.error('[SSR Request Error]', request, error.message)
    },
    onResponse({ request, response }) {
      console.log('[SSR Response]', response.status, request)
    },
    onResponseError({ request, response }) {
      console.error('[SSR Response Error]', response.status, request)
    }
  })

  return { provide: { debugFetch } }
})
```

استخدم `useNuxtApp().$debugFetch` حيث تحتاج التسجيل. بالنسبة لـ composables مثل `useFetch`، فضّل `useRequestFetch()` المدمج في Nuxt والذي يعيد توجيه سياق SSR (الكوكيز، الترويسات) تلقائيًا ويمكن دمجه مع المعترضات.

اللاحقة `.server.ts` تضمن أن هذه الإضافة تعمل فقط على الخادم. الاستدعاءات المسجلة تظهر في الطرفية الخاصة بك:

```
[SSR Request] GET https://api.example.com/users
[SSR Response] 200 https://api.example.com/users
[SSR Request] GET https://api.example.com/posts
[SSR Response Error] 500 https://api.example.com/posts
```

## التسجيل المفصل باستخدام DEBUG

ofetch (عميل HTTP خلف `$fetch`) والمكتبات الأخرى تحترم متغير البيئة `DEBUG`:

```bash
# رؤية كل نشاط HTTP
DEBUG=* nuxt dev

# تصفية إلى مكتبات محددة
DEBUG=ofetch nuxt dev
```

هذا أكثر ضوضاءً لكنه يلتقط الطلبات من أي مكتبة، وليس فقط `$fetch`.

## علامة خادم Nuxt DevTools

في وضع التطوير، تحتوي Nuxt DevTools على لوحة Server API التي تظهر جميع طلبات جانب الخادم التي تمت أثناء SSR. افتح DevTools في المتصفح، انتقل إلى علامة Server، ويمكنك فحص:

- أي استدعاءات API قام بها الخادم
- ترويسات الطلب والجسم
- حالة الاستجابة والترويسات والجسم
- التوقيت

هذا أقرب شيء لعلامة شبكة لطلبات SSR، لكنه يعمل فقط في وضع التطوير.

## أدوات بروكسي للفحص العميق

للحالات التي تحتاج فيها لفحص تدفق الطلب/الاستجابة الكامل (الترويسات، شهادات SSL، إعادة التوجيه، التوقيت)، وجّه حركة الخادم الخارجة عبر بروكسي:

**Charles Proxy أو mitmproxy**: اعترض وافحص كل حركة HTTP/HTTPS من عملية Node.js.

```bash
# توجيه حركة Node عبر بروكسي محلي
HTTP_PROXY=http://localhost:8888 HTTPS_PROXY=http://localhost:8888 nuxt dev
```

هذا يلتقط كل طلب خارج من الخادم، بما في ذلك استدعاءات SDK الخارجية، تدفقات OAuth، وردود webhook. مفيد لتنقيح تبادلات رموز المصادقة حيث تحتاج رؤية الترويسات الدقيقة التي يتم إرسالها.

## معالجة أخطاء جانب الخادم

لف جلب بيانات SSR بسياق الخطأ لتعرف ما فشل:

```vue
<script setup>
const { data, error } = await useFetch('/api/users')

if (error.value) {
  console.error('[SSR] فشل تحميل المستخدمين:', {
    status: error.value.statusCode,
    message: error.value.statusMessage,
    url: '/api/users'
  })
}
</script>
```

<PlaygroundLink code="<script setup>
const { data, error } = await useFetch('/api/users')
&#10;if (error.value) {
  console.error('[SSR] Failed to load users:', {
    status: error.value.statusCode,
    message: error.value.statusMessage,
    url: '/api/users'
  })
}
</script>" />

لمسارات Nitro على الخادم، استخدم `createError` مع رسائل وصفية:

```ts
// server/api/users.get.ts
export default defineEventHandler(async (event) => {
  const response = await $fetch('https://api.example.com/users').catch(
    (err) => {
      console.error('[Server] فشلت API المنبع:', err.status, err.message)
      throw createError({
        statusCode: 502,
        statusMessage: 'API المنبع غير متاحة'
      })
    }
  )
  return response
})
```

الخطأ والسجل يظهران في الطرفية، مما يعطيك الصورة الكاملة.

## مفتش Node.js لنقاط التوقف

لتنقيح معقد، أرفق مصحح Node.js بعملية خادم Nuxt:

```bash
node --inspect node_modules/.bin/nuxt dev
```

ثم افتح `chrome://inspect` في Chrome واتصل بعملية Node. يمكنك تعيين نقاط توقف في مسارات الخادم، الوسائط، والإضافات، وتنفيذ التعليمات خطوة بخطوة، وفحص المتغيرات تمامًا كما تفعل في JavaScript من جانب العميل.

## قائمة مراجعة التنقيح

| الأداة                         | ما تظهره                     | متى تستخدم                            |
| ------------------------------ | ---------------------------- | ------------------------------------- |
| إضافة معترض `$fetch`           | كل طلبات SSR HTTP في الطرفية | أول شيء تضيفه لتنقيح SSR              |
| `console.log` على الخادم       | فحوصات سريعة                 | مشكلات بسيطة                          |
| متغير البيئة `DEBUG=*`         | تفاصيل داخلية للمكتبات       | مشكلات بروتوكول عميقة                 |
| علامة خادم Nuxt DevTools       | طلبات بتفاصيل كاملة          | تطوير، فحص بصري                       |
| Charles Proxy / mitmproxy      | التقاط حركة HTTP كاملة       | تدفقات المصادقة، مشكلات SSL، إعادة التوجيه |
| مفتش Node.js                   | نقاط توقف، تنفيذ خطوة بخطوة  | أخطاء منطقية معقدة                     |

انظر أيضًا: [كيف يعمل جلب البيانات في Nuxt؟](/ar/q/nuxt-data-fetching) · [كيف يعمل حمولة SSR في Nuxt؟](/ar/q/nuxt-payload) · [كيف تعمل مسارات Nitro على الخادم؟](/ar/q/nuxt-nitro-server-routes)

## المراجع

- [جلب البيانات](https://nuxt.com/docs/getting-started/data-fetching) - وثائق Nuxt
- [التنقيح](https://nodejs.org/en/learn/getting-started/debugging) - وثائق Node.js
- [Nuxt DevTools](https://devtools.nuxt.com/) - وثائق Nuxt DevTools
