---
order: 143
title: 'كيف تتجنب مشاكل واجهات برمجة التطبيقات الخاصة بالمنصة في SSR؟'
difficulty: 'intermediate'
tags: ['ssr', 'vite']
summary: "window و document و localStorage غير موجودة على الخادم. احمها باستخدام onMounted أو فحص typeof window أو <ClientOnly>."
---

في SSR، كود Vue يعمل على كل من الخادم (Node.js) والمتصفح. واجهات برمجة المتصفح مثل `window` و `document` و `localStorage` غير موجودة على الخادم وستسبب `ReferenceError`. تحتاج إلى حماية الكود الخاص بالمنصة بحيث يعمل فقط في البيئة المناسبة.

## واجهات برمجة تتعطل على الخادم

```ts
// ALL of these crash during SSR
const width = ref(window.innerWidth) // ReferenceError
const theme = localStorage.getItem('theme') // ReferenceError
const ua = navigator.userAgent // ReferenceError
document.title = 'My Page' // ReferenceError
```

| واجهة المتصفح | الخطأ على الخادم |
| --------------------------------- | --------------- |
| `window` | ReferenceError |
| `document` | ReferenceError |
| `localStorage` / `sessionStorage` | ReferenceError |
| `navigator` | ReferenceError |
| `IntersectionObserver` | ReferenceError |
| `requestAnimationFrame` | ReferenceError |

## الحل 1: النقل إلى onMounted

`onMounted` يعمل فقط على العميل. هذا هو الحل الأبسط والأكثر شيوعاً:

```vue
<script setup>
const width = ref(0)
const theme = ref('light')

onMounted(() => {
  width.value = window.innerWidth
  theme.value = localStorage.getItem('theme') || 'light'

  window.addEventListener('resize', () => {
    width.value = window.innerWidth
  })
})
</script>
```

<PlaygroundLink code="<script setup>
const width = ref(0)
const theme = ref('light')
&#10;onMounted(() => {
  width.value = window.innerWidth
  theme.value = localStorage.getItem('theme') || 'light'
&#10;  window.addEventListener('resize', () => {
    width.value = window.innerWidth
  })
})
</script>" />

قم بتهيئة refs بقيم افتراضية آمنة تعمل على الخادم، ثم حدثها بعد التثبيت.

## الحل 2: حماية typeof

عندما تحتاج إلى الفحص خارج خطافات دورة الحياة (مثلاً، في دالة مساعدة):

```ts
function getStoredValue(key: string, fallback: string): string {
  if (typeof window !== 'undefined') {
    return localStorage.getItem(key) ?? fallback
  }
  return fallback
}
```

## الحل 3: import.meta (Nuxt / Vite)

Nuxt و Vite يوفران علامات وقت البناء التي تهز الشيفرة الميتة:

```vue
<script setup>
if (import.meta.client) {
  window.analytics.track('page_view')
}

if (import.meta.server) {
  console.log('Rendering on server')
}
</script>
```

<PlaygroundLink code="<script setup>
if (import.meta.client) {
  window.analytics.track('page_view')
}
&#10;if (import.meta.server) {
  console.log('Rendering on server')
}
</script>" />

الكود داخل `import.meta.server` يُزال من حزمة العميل، والعكس صحيح. هذا أفضل من الفحص في وقت التشغيل لأنه يقلل حجم الحزمة.

## الحل 4: مكون ClientOnly (Nuxt)

لف مكونات المتصفح فقط بحيث تُعرض فقط على العميل:

```vue
<template>
  <ClientOnly>
    <BrowserChart :data="chartData" />
    <template #fallback>
      <div class="skeleton" />
    </template>
  </ClientOnly>
</template>
```

<PlaygroundLink code="<template>
  <ClientOnly>
    <BrowserChart :data=&quot;chartData&quot; />
    <template #fallback>
      <div class=&quot;skeleton&quot; />
    </template>
  </ClientOnly>
</template>" />

فتحة `#fallback` تُعرض أثناء SSR حتى لا يتغير التخطيط عند تحميل المكون.

## الحل 5: الاستيراد الديناميكي للمكتبات الخاصة بالمتصفح

بعض المكتبات الخارجية تصل إلى `window` عند الاستيراد. استخدم `defineAsyncComponent` لتأجيل الاستيراد إلى العميل:

```vue
<script setup>
const MapView = defineAsyncComponent(() =>
  import('leaflet-vue').then((m) => m.MapView)
)
</script>

<template>
  <ClientOnly>
    <MapView :center="[40, -3]" />
  </ClientOnly>
</template>
```

<PlaygroundLink code="<script setup>
const MapView = defineAsyncComponent(() =>
  import('leaflet-vue').then((m) => m.MapView)
)
</script>
&#10;<template>
  <ClientOnly>
    <MapView :center=&quot;[40, -3]&quot; />
  </ClientOnly>
</template>" />

## نمط composable آمن لـ SSR

عند كتابة composables تستخدم واجهات المتصفح، قدم إعدادات افتراضية آمنة للخادم وأرجئ عمل المتصفح إلى `onMounted`:

```ts
export function useWindowSize() {
  const width = ref(0)
  const height = ref(0)

  if (typeof window !== 'undefined') {
    onMounted(() => {
      const update = () => {
        width.value = window.innerWidth
        height.value = window.innerHeight
      }
      update()
      window.addEventListener('resize', update)
      onUnmounted(() => window.removeEventListener('resize', update))
    })
  }

  return { width, height }
}
```

هذا الـ composable يعمل على الخادم (يعيد أصفاراً) ويُحدث بشكل صحيح على العميل.

## الاتجاه الآخر: واجهات Node.js في المتصفح

واجهات الخادم فقط مثل `fs` و `path` و `process` غير موجودة في المتصفح. احتفظ بها في مجلدات `server/` أو خلف حراس `import.meta.server`:

```ts
// server/utils/config.ts — only runs on server
import { readFileSync } from 'fs'

export function loadConfig() {
  return JSON.parse(readFileSync('./config.json', 'utf-8'))
}
```

## خطافات دورة الحياة و SSR

| الخطاف | يعمل على الخادم؟ | يعمل على العميل؟ |
| ---------------------------- | --------------- | --------------- |
| `setup()` / `<script setup>` | نعم | نعم |
| `beforeCreate` (Options API) | نعم | نعم |
| `created` (Options API) | نعم | نعم |
| `onServerPrefetch` | نعم | لا |
| `onBeforeMount` | لا | نعم |
| `onMounted` | لا | نعم |
| `onBeforeUpdate` | لا | نعم |
| `onUpdated` | لا | نعم |
| `onUnmounted` | لا | نعم |

`setup` يعمل في كل مكان، لهذا السبب الوصول إلى واجهات المتصفح خطير هناك. كل شيء من `onBeforeMount` فصاعداً هو للعميل فقط.

انظر أيضاً: [ما هو SSR؟](/ar/q/what-is-ssr) · [ما الذي يسبب عدم تطابق التروية في SSR؟](/ar/q/ssr-hydration-mismatch) · [ما هي التروية؟](/ar/q/what-is-hydration)

## المراجع

- [SSR](https://vuejs.org/guide/scaling-up/ssr.html) - توثيق Vue.js
- [Lifecycle Hooks](https://vuejs.org/api/composition-api-lifecycle.html) - توثيق Vue.js
- [Client-Only Components](https://nuxt.com/docs/api/components/client-only) - توثيق Nuxt
