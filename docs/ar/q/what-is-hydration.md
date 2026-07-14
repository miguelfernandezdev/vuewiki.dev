---
order: 142
title: 'ما هو التمييه (Hydration) وكيف يعمل في Vue؟'
difficulty: 'intermediate'
tags: ['ssr', 'vueuse']
summary: 'Vue يتولى HTML المقدم من الخادم، يجتاز DOM الموجود، يرفق مستمعات الأحداث، ويوصل التفاعلية، مما يجعل HTML الثابت تفاعليًا دون إعادة عرض.'
---

التمييه (Hydration) هو العملية التي يتولى فيها Vue HTML الثابت الذي تم تقديمه على الخادم ويجعله تفاعليًا. الخادم يرسل HTML مقدمًا بالكامل بحيث يرى المستخدم المحتوى فورًا. ثم Vue يُحمّل على العميل، ويجتاز DOM الموجود، ويرفق مستمعات الأحداث، ويوصل التفاعلية. تصبح الصفحة تطبيق Vue حيًا دون إعادة عرض من الصفر.

## كيف يعمل التمييه خطوة بخطوة

```
1. الخادم يعرض مكونات Vue إلى سلسلة HTML
2. الخادم يسلسل حالة التطبيق داخل HTML (عادة كوسم <script> مع JSON)
3. المتصفح يستقبل HTML، يعرضه فورًا (أول رسم سريع)
4. المتصفح يحمل حزمة JavaScript
5. Vue ينشئ نسخة تطبيق من جانب العميل باستخدام createSSRApp
6. Vue يجتاز عقد DOM الموجودة ويطابقها مع DOM الافتراضي
7. Vue يرفق مستمعات الأحداث بالعناصر الموجودة
8. Vue يستعيد الحالة التفاعلية من البيانات المسلسلة
9. الصفحة الآن تفاعلية بالكامل
```

الفرق الرئيسي عن التحميل العادي لـ SPA: Vue لا ينشئ عناصر DOM جديدة. يعيد استخدام ما قدمه الخادم بالفعل.

<img src="/diagrams/en/what-is-hydration.svg" alt="مخطط انسيابي يوضح عملية التمييه من عرض الخادم إلى الصفحة التفاعلية" style="max-width: 100%;" />

## createSSRApp مقابل createApp

```ts
// مدخل العميل لـ SSR — يميه الترميز الموجود
import { createSSRApp } from 'vue'
const app = createSSRApp(App)
app.mount('#app')

// SPA عادي — يستبدل #app بـ DOM جديد
import { createApp } from 'vue'
const app = createApp(App)
app.mount('#app')
```

`createSSRApp` يخبر Vue "هناك HTML بالفعل في DOM، طابقه وأرفق به." `createApp` يخبر Vue "امسح هذا العنصر واعرض من الصفر."

## عدم تطابق التمييه

يحدث عدم التطابق عندما يختلف HTML الذي سيعرضه العميل عما أرسله الخادم. Vue يسجل تحذيرًا ويحاول التعافي بتجاهل HTML من الخادم وإعادة عرض ذلك الجزء، مما يسبب وميضًا وفقدانًا في الأداء.

### الأسباب الشائعة

**HTML مصحح بواسطة المتصفح.** المتصفحات تصلح التداخل غير الصحيح تلقائيًا، مما ينشئ DOM مختلفًا عما يتوقعه Vue:

```vue
<!-- الخادم يرسل هذا -->
<p><div>محتوى</div></p>

<!-- المتصفح يصحح إلى هذا -->
<p></p>
<div>محتوى</div>
<p></p>

<!-- Vue يتوقع الأصلي — عدم تطابق -->
```

<PlaygroundLink code="<p><div>Content</div></p>
&#10;<p></p>
<div>Content</div>
<p></p>" />

**قيم مختلفة على الخادم مقابل العميل.** `Date.now()`، `Math.random()`، أو التنسيق المعتمد على اللغة ينتج مخرجات مختلفة:

```vue
<template>
  <!-- الخادم: "6/1/2026" — العميل: "01/06/2026" (لغة مختلفة) -->
  <span>{{ new Date().toLocaleDateString() }}</span>
</template>
```

<PlaygroundLink code="<template>
&#10;  <span>{{ new Date().toLocaleDateString() }}</span>
</template>" />

**واجهات برمجة خاصة بالمتصفح تُستخدم أثناء SSR.** الوصول إلى `window.innerWidth` على الخادم يعيد `undefined`، لكنه يعيد رقمًا على العميل.

### كيفية إصلاح عدم التطابق

**انقل القيم المعتمدة على المتصفح إلى onMounted:**

```vue
<script setup>
const now = ref('')

onMounted(() => {
  now.value = new Date().toLocaleString()
})
</script>

<template>
  <span>{{ now }}</span>
</template>
```

<PlaygroundLink code="<script setup>
const now = ref('')
&#10;onMounted(() => {
  now.value = new Date().toLocaleString()
})
</script>
&#10;<template>
  <span>{{ now }}</span>
</template>" />

**استخدم ClientOnly (Nuxt) للمكونات الخاصة بالمتصفح:**

```vue
<template>
  <ClientOnly>
    <BrowserOnlyChart />
    <template #fallback>
      <p>جاري تحميل المخطط...</p>
    </template>
  </ClientOnly>
</template>
```

<PlaygroundLink code="<template>
  <ClientOnly>
    <BrowserOnlyChart />
    <template #fallback>
      <p>Loading chart...</p>
    </template>
  </ClientOnly>
</template>" />

**اسمح بعدم التطابق المتعمد (Vue 3.5+):**

```vue
<template>
  <span data-allow-mismatch>{{ new Date().toLocaleString() }}</span>
</template>
```

<PlaygroundLink code="<template>
  <span data-allow-mismatch>{{ new Date().toLocaleString() }}</span>
</template>" />

هذا يكتم التحذير للحالات التي تعرف أن عدم التطابق غير ضار.

## تسلسل الحالة

أثناء SSR، الخادم يسلسل حالة التطبيق في HTML بحيث يمكن للعميل استعادتها دون إعادة جلب:

```html
<!-- الخادم يحقن هذا -->
<script>
  window.__PINIA_STATE__ = { user: { id: 1, name: 'أليس' } }
</script>
```

العميل يقرأ هذه البيانات أثناء التمييه ويهيئ المخازن بها. هذا هو سبب عدم إعادة `useFetch` في Nuxt الجلب على العميل: البيانات موجودة بالفعل في الحمولة المسلسلة.

## الجدول الزمني للتمييه

| المرحلة        | ما يراه المستخدم | تفاعلي؟     |
| ------------ | ------------------ | ---------------- |
| وصول HTML    | المحتوى الكامل     | لا (HTML ثابت) |
| تحميل CSS    | محتوى منسق        | لا               |
| تحميل JS     | محتوى منسق        | لا               |
| Vue يميه    | نفس المحتوى       | نعم              |

الفجوة بين "المحتوى مرئي" و"تفاعلي بالكامل" تسمى وقت التفاعل (TTI). تقليل حجم حزمة JS واستخدام استراتيجيات التمييه البطيء يقلل هذه الفجوة.

## التمييه البطيء (Nuxt)

Nuxt يتيح لك تأجيل تمييه مكونات محددة لتقليل TTI:

```vue
<template>
  <LazyComments hydrate-on-visible />
  <LazyAnalytics hydrate-on-idle />
  <LazyDropdown hydrate-on-interaction />
  <LazyStaticFooter hydrate-never />
</template>
```

<PlaygroundLink code="<template>
  <LazyComments hydrate-on-visible />
  <LazyAnalytics hydrate-on-idle />
  <LazyDropdown hydrate-on-interaction />
  <LazyStaticFooter hydrate-never />
</template>" />

HTML المكون مرئي من SSR، لكن Vue يميهه فقط (يرفق JS) عندما يُشغّل المحفز. المحتوى أسفل الطي أو المكونات غير الحرجة يمكن أن تميه لاحقًا دون حظر الصفحة الرئيسية.

انظر أيضًا: [ما هو SSR؟](/ar/q/what-is-ssr) · [ما الذي يسبب عدم تطابق تمييه SSR؟](/ar/q/ssr-hydration-mismatch) · [كيف تتجنب مشكلات واجهات البرمجة الخاصة بالمنصة في SSR؟](/ar/q/ssr-platform-specific-apis)

## المراجع

- [تمييه العميل](https://vuejs.org/guide/scaling-up/ssr.html#client-hydration) - وثائق Vue.js
- [العرض](https://nuxt.com/docs/getting-started/rendering) - وثائق Nuxt
- [آلية العرض](https://vuejs.org/guide/extras/rendering-mechanism.html) - وثائق Vue.js
