---
order: 123
title: 'كيف تنفذ التحميل البطيء وتقسيم الكود؟'
difficulty: 'advanced'
tags: ['performance', 'vue-router', 'vite']
summary: 'استخدم الاستيراد الديناميكي () import() في تعريفات المسار و defineAsyncComponent. Vite تنشئ تلقائيًا أجزاء منفصلة تُحمل عند الطلب.'
---

تقسيم الكود يكسر تطبيقك إلى ملفات JavaScript أصغر (أجزاء) تُحمل عند الطلب بدلاً من كلها مرة واحدة. التحميل البطيء يعني تحميل جزء فقط عندما يحتاجه المستخدم فعلاً: الانتقال إلى مسار، فتح نافذة منبثقة، التمرير إلى قسم. Vite تتعامل مع هذا تلقائيًا عند استخدام `import()` الديناميكي.

<img src="/diagrams/en/lazy-loading-code-splitting.svg" alt="مخطط حزمة يوضح الجزء الرئيسي وأجزاء المسارات غير المتزامنة المحملة عند الطلب" style="max-width: 100%;" />

## تقسيم الكود على مستوى المسار

أكثر تقسيم تأثيرًا. كل مسار يصبح جزءًا خاصًا به، يُحمل فقط عندما ينتقل المستخدم إليه:

```ts
const routes = [
  {
    path: '/',
    component: () => import('./views/Home.vue')
  },
  {
    path: '/dashboard',
    component: () => import('./views/Dashboard.vue')
  },
  {
    path: '/settings',
    component: () => import('./views/Settings.vue')
  }
]
```

كل `() => import(...)` يخبر Vite بإنشاء جزء منفصل. المتصفح يحمل كود `/dashboard` فقط عندما ينتقل المستخدم إليه. هذا هو النمط الافتراضي في Vue Router ولا يتطلب أي تهيئة إضافية.

## تقسيم الكود على مستوى المكون

للمكونات الثقيلة داخل صفحة ليست مطلوبة دائمًا:

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

const HeavyChart = defineAsyncComponent({
  loader: () => import('./components/HeavyChart.vue'),
  loadingComponent: ChartSkeleton,
  errorComponent: ChartError,
  delay: 200,
  timeout: 10000
})
</script>

<template>
  <HeavyChart v-if="showChart" />
</template>
```

<PlaygroundLink code="<script setup>
import { defineAsyncComponent } from 'vue'
&#10;const HeavyChart = defineAsyncComponent({
  loader: () => import('./components/HeavyChart.vue'),
  loadingComponent: ChartSkeleton,
  errorComponent: ChartError,
  delay: 200,
  timeout: 10000
})
</script>
&#10;<template>
  <HeavyChart v-if=&quot;showChart&quot; />
</template>" />

`delay` يمنع إظهار مكون التحميل للتحميلات السريعة (يتجنب وميضًا). `timeout` يظهر مكون الخطأ إذا استغرق التحميل وقتًا طويلاً.

للحالات البسيطة بدون حالات تحميل/خطأ:

```ts
const HeavyChart = defineAsyncComponent(
  () => import('./components/HeavyChart.vue')
)
```

## التحميل البطيء المشروط

حمل المكونات فقط عند تحقق شرط:

```vue
<script setup>
import { defineAsyncComponent, shallowRef } from 'vue'

const AdminPanel = shallowRef(null)

async function loadAdmin() {
  AdminPanel.value = defineAsyncComponent(
    () => import('./components/AdminPanel.vue')
  )
}
</script>

<template>
  <button @click="loadAdmin">فتح لوحة الإدارة</button>
  <component :is="AdminPanel" v-if="AdminPanel" />
</template>
```

<PlaygroundLink code="<script setup>
import { defineAsyncComponent, shallowRef } from 'vue'
&#10;const AdminPanel = shallowRef(null)
&#10;async function loadAdmin() {
  AdminPanel.value = defineAsyncComponent(
    () => import('./components/AdminPanel.vue')
  )
}
</script>
&#10;<template>
  <button @click=&quot;loadAdmin&quot;>Open Admin</button>
  <component :is=&quot;AdminPanel&quot; v-if=&quot;AdminPanel&quot; />
</template>" />

## الجلب المسبق والتحميل المسبق

Vite تضيف تلقائيًا `<link rel="modulepreload">` للأجزاء المرتبطة من نقطة الدخول. للمسارات التي من المحتمل أن يزورها المستخدم بعد ذلك، `<RouterLink>` في Vue Router لا يقوم بالجلب المسبق افتراضيًا، لكن يمكنك تشغيله يدويًا:

```ts
function prefetchRoute(path: string) {
  const route = router.resolve(path)
  const components = route.matched.flatMap((r) =>
    Object.values(r.components ?? {})
  )
  components.forEach((c) => {
    if (typeof c === 'function') (c as Function)()
  })
}
```

في Nuxt، `<NuxtLink>` يقوم بالجلب المسبق للمسارات المرتبطة تلقائيًا عندما تدخل نطاق الرؤية.

## الأجزاء المسماة

في **Webpack**، التعليقات السحرية تجمّع المسارات ذات الصلة في نفس الجزء:

```ts
const routes = [
  {
    path: '/settings/profile',
    component: () =>
      import(/* webpackChunkName: "settings" */ './views/SettingsProfile.vue')
  },
  {
    path: '/settings/billing',
    component: () =>
      import(/* webpackChunkName: "settings" */ './views/SettingsBilling.vue')
  }
]
```

**Vite تستخدم Rollup**، الذي لا يدعم هذه التعليقات السحرية. استخدم `manualChunks` في إعدادات Vite بدلاً من ذلك:

```ts
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          settings: [
            './src/views/SettingsProfile.vue',
            './src/views/SettingsBilling.vue'
          ]
        }
      }
    }
  }
})
```

## ما تفعله Vite تلقائيًا

| الميزة                            | تلقائي؟         |
| ---------------------------------- | ------------------ |
| التقسيم على `import()` الديناميكي | نعم                |
| إزالة التصديرات غير المستخدمة     | نعم                |
| تقسيم CSS (لكل مكون)              | نعم                |
| `modulepreload` للأجزاء المدخلة   | نعم                |
| فصل أجزاء المكتبات                | نعم (قابل للتكوين) |

## متى تقسم

| السيناريو                             | النهج                               |
| ------------------------------------ | -------------------------------------- |
| صفحات/مسارات مختلفة               | تقسيم على مستوى المسار (افعله دائمًا) |
| مكون ثقيل خلف مفتاح تبديل          | `defineAsyncComponent`                 |
| مكتبة كبيرة مستخدمة في صفحة واحدة    | `import()` ديناميكي في المكون    |
| قسم الإدارة الذي لا يزوره معظم المستخدمين | جزء مسار منفصل                   |
| مكونات مرئية دائمًا عند التحميل      | لا تقسم (يضيف زمن وصول)             |

أكبر فائدة هي التقسيم على مستوى المسار. إنه الافتراضي في Vue Router ولا يكلف شيئًا في التنفيذ. التقسيم على مستوى المكون مخصص لمكونات ثقيلة محددة حيث يستحق طلب الشبكة الإضافي الحزمة الأولية الأصغر.

انظر أيضًا: [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [كيف يعمل Vue Router؟](/ar/q/vue-router-navigation-guards) · [ما هو Vite؟](/ar/q/what-is-vite)

## المراجع

- [المكونات غير المتزامنة](https://vuejs.org/guide/components/async.html) - توثيق Vue.js
- [تحميل المسارات البطيء](https://router.vuejs.org/guide/advanced/lazy-loading.html) - توثيق Vue Router
- [تقسيم الكود](https://vite.dev/guide/build.html) - توثيق Vite
