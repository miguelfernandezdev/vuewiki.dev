---
order: 144
title: 'ما الذي يسبب عدم تطابق التروية في SSR وكيف تصلحها؟'
difficulty: 'advanced'
tags: ['ssr', 'errors', 'vite']
summary: 'يحدث عندما يختلف HTML العميل عن HTML الخادم. الأسباب الشائعة: تداخل HTML غير صالح، واجهات برمجة المتصفح فقط، Date.now()، وعدم وجود حراس v-if.'
---

يحدث عدم تطابق التروية عندما يختلف HTML الذي يعرضه العميل عما أرسله الخادم. يحاول Vue التعافي بتجاهل العقد غير المتطابقة وإعادة عرضها، مما قد يسبب وميضاً وفقداناً في الأداء. في معظم الحالات، يجب أن يستمر التطبيق في العمل كما هو متوقع بعد التعافي.

## الأسباب الشائعة

**1. تداخل HTML غير صالح.** المتصفحات تصحح تلقائياً الترميز غير الصالح قبل أن يراه Vue.

```vue
<template>
  <!-- Browser splits this into <p></p><div>...</div><p></p> -->
  <p>
    <div>This breaks hydration</div>
  </p>
</template>
```

<PlaygroundLink code="<template>
&#10;  <p>
    <div>This breaks hydration</div>
  </p>
</template>" />

**2. قيم غير حتمية في العرض.** `Math.random()`، `Date.now()`، و `new Date().toLocaleString()` تنتج مخرجات مختلفة على الخادم والعميل.

```vue
<template>
  <!-- Server: "field-0.847..." / Client: "field-0.231..." -->
  <input :id="'field-' + Math.random()" />

  <!-- Server timezone != client timezone -->
  <span>{{ new Date().toLocaleTimeString() }}</span>
</template>
```

<PlaygroundLink code="<template>
&#10;  <input :id=&quot;'field-' + Math.random()&quot; />
&#10;  <span>{{ new Date().toLocaleTimeString() }}</span>
</template>" />

الحل: أرجئ القيم غير الحتمية إلى `onMounted`.

```ts
const fieldId = ref('field-default')
const displayTime = ref('')

onMounted(() => {
  fieldId.value = 'field-' + crypto.randomUUID()
  displayTime.value = new Date().toLocaleTimeString()
})
```

**3. إضافات المتصفح تحقن محتوى.** الإضافات مثل مانعات الإعلانات أو مديري كلمات المرور تعدل DOM بين وصول HTML الخادم وتروية Vue له.

## تجاهل عدم التطابق المتعمد (Vue 3.5+)

استخدم `data-allow-mismatch` عندما يكون الاختلاف متوقعاً:

```vue
<template>
  <span data-allow-mismatch="text">
    {{ clientOnlyTimestamp }}
  </span>
</template>
```

<PlaygroundLink code="<template>
  <span data-allow-mismatch=&quot;text&quot;>
    {{ clientOnlyTimestamp }}
  </span>
</template>" />

القيم المقبولة: `text`، `children`، `class`، `style`، `attribute`، أو بدون قيمة (يكتم الكل).

## التصحيح

فعّل التحذيرات المفصلة في `vite.config.ts`:

```ts
export default defineConfig({
  define: {
    __VUE_PROD_HYDRATION_MISMATCH_DETAILS__: true
  }
})
```

| رسالة الخطأ | السبب المحتمل |
| --------------------------------- | ------------------------------------------- |
| "Hydration text content mismatch" | التواريخ، القيم العشوائية، اختلافات المنطقة الزمنية |
| "Hydration children mismatch" | تداخل HTML غير صالح، العرض الشرطي |
| "Hydration node mismatch" | عنصر مختلف تماماً تم عرضه |

انظر أيضاً: [ما هي التروية؟](/ar/q/what-is-hydration) · [ما هو SSR؟](/ar/q/what-is-ssr) · [كيف تتجنب مشاكل واجهات برمجة التطبيقات الخاصة بالمنصة في SSR؟](/ar/q/ssr-platform-specific-apis)

## المراجع

- [SSR Hydration Mismatch](https://vuejs.org/guide/scaling-up/ssr.html#hydration) - توثيق Vue.js
- [Client-Only Components](https://nuxt.com/docs/api/components/client-only) - توثيق Nuxt
- [Rendering Mechanism](https://vuejs.org/guide/extras/rendering-mechanism.html) - توثيق Vue.js
