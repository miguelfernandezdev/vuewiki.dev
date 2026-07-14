---
order: 35
title: 'ما هي المكونات غير المتزامنة و defineAsyncComponent؟'
difficulty: 'intermediate'
tags: ['components', 'performance', 'vite', 'suspense', 'teleport']
summary: 'defineAsyncComponent يغلف import ديناميكي بحيث يتم تحميل كود المكون فقط عند الحاجة، مما ينشئ حزمة منفصلة تلقائيًا.'
---

المكونات غير المتزامنة تتيح لك تقسيم الحزمة عن طريق تحميل كود المكون فقط عند الحاجة. بدلاً من استيراد المكون في أعلى الملف (مما يجمعه مع المكون الأب)، تغلف الاستيراد في `defineAsyncComponent` وينشئ Vite حزمة منفصلة له.

<img src="/diagrams/en/async-components.svg" alt="مخطط تدفق يوضح حالات تحميل defineAsyncComponent: تحميل، تم التحميل، خطأ، مهلة" style="max-width: 100%;" />

## الاستخدام الأساسي

```ts
import { defineAsyncComponent } from 'vue'

const AdminPanel = defineAsyncComponent(() => import('./AdminPanel.vue'))
```

`AdminPanel` يتصرف مثل مكون عادي في القوالب، لكن كوده يُنزل من الخادم فقط عندما يتم عرض المكون لأول مرة.

## حالات التحميل والخطأ

كائن الخيارات الكامل يتيح لك التحكم فيما يراه المستخدم أثناء تحميل المكون أو إذا فشل.

```ts
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from './LoadingSpinner.vue'
import ErrorDisplay from './ErrorDisplay.vue'

const AsyncDashboard = defineAsyncComponent({
  loader: () => import('./Dashboard.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200,
  timeout: 30000
})
```

| الخيار             | الغرض                                                          |
| ------------------ | ---------------------------------------------------------------- |
| `loader`           | دالة الاستيراد الديناميكي                                      |
| `loadingComponent` | يُعرض أثناء التحميل                                              |
| `delay`            | ميلي ثانية قبل عرض مكون التحميل (الافتراضي: 200) |
| `errorComponent`   | يُعرض إذا فشل الاستيراد أو انتهت المهلة                           |
| `timeout`          | ميلي ثانية قبل معاملته كفشل                     |

`delay` يمنع ظهور مؤشر تحميل للمكونات التي تُحمل بسرعة. احتفظ به حوالي 200ms ما لم يكن لديك سبب لتغييره.

## متى تستخدم المكونات غير المتزامنة

تحقق أكبر فرق عندما يكون المكون كبيرًا وغير مطلوب دائمًا:

```ts
// Heavy component behind a condition
const ChartEditor = defineAsyncComponent(() => import('./ChartEditor.vue'))

// Route-level splitting (Vue Router does this automatically)
const routes = [
  { path: '/admin', component: () => import('./views/Admin.vue') }
]
```

لا تغلف المكونات الصغيرة التي تكون مرئية دائمًا. تكلفة طلب شبكة منفصل تفوق توفير الحزمة.

## الترطيب البطيء (Vue 3.5+، SSR)

في تطبيقات SSR، تُعرض المكونات غير المتزامنة على الخادم لكن يمكنها تأخير الترطيب على العميل حتى الحاجة الفعلية.

```ts
import {
  defineAsyncComponent,
  hydrateOnVisible,
  hydrateOnIdle,
  hydrateOnInteraction
} from 'vue'

// Hydrate when the user scrolls to it
const Comments = defineAsyncComponent({
  loader: () => import('./Comments.vue'),
  hydrate: hydrateOnVisible({ rootMargin: '100px' })
})

// Hydrate during idle time
const Footer = defineAsyncComponent({
  loader: () => import('./Footer.vue'),
  hydrate: hydrateOnIdle(5000)
})

// Hydrate on first interaction
const SearchPanel = defineAsyncComponent({
  loader: () => import('./SearchPanel.vue'),
  hydrate: hydrateOnInteraction(['focus', 'click'])
})
```

هذا يقلل من JavaScript الذي يجب على المتصفح معالجته قبل أن تصبح الصفحة تفاعلية.

## المكونات غير المتزامنة مقابل التقسيم على مستوى المسار

|            | `defineAsyncComponent`        | التحميل البطيء للمسار        |
| ---------- | ----------------------------- | ------------------------- |
| النطاق      | أي مكون                 | عروض على مستوى المسار         |
| الإعداد      | يدوي                        | مدمج في Vue Router     |
| واجهة التحميل | خيار `loadingComponent`     | حراس التنقل في الموجه  |
| حالة الاستخدام   | واجهة مستخدم شرطية، أدوات ثقيلة | تقسيم الكود على مستوى الصفحة |

التقسيم على مستوى المسار (`() => import('./views/Page.vue')`) هو الشكل الأكثر شيوعًا لتقسيم الكود. `defineAsyncComponent` للتقسيم داخل الصفحة.

انظر أيضًا: [كيف يعمل Suspense مع المكونات غير المتزامنة؟](/ar/q/suspense) · [ما هي المكونات الديناميكية و KeepAlive؟](/ar/q/dynamic-components-keepalive) · [ما هي Teleport و Fragments و Suspense؟](/ar/q/teleport-fragments-suspense)

## المراجع

- [defineAsyncComponent()](https://vuejs.org/api/general.html#defineasynccomponent) - Vue.js docs
- [Async Components](https://vuejs.org/guide/components/async.html) - Vue.js docs
- [Suspense](https://vuejs.org/guide/built-ins/suspense.html) - Vue.js docs
