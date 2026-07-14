---
order: 1
title: 'ما هو Vue وما هي ميزاته الرئيسية؟'
difficulty: 'beginner'
tags: ['core', 'pinia']
summary: 'إطار عمل JavaScript لبناء واجهات المستخدم مع قوالب تصريحية، ونموذج قائم على المكونات، ونظام تفاعلية يحدّث DOM تلقائيًا.'
---

Vue هو إطار عمل JavaScript لبناء واجهات المستخدم. يوسع HTML و CSS و JavaScript القياسية بنموذج تصريحي قائم على المكونات و [نظام تفاعلية](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) يحدّث DOM تلقائيًا عندما تتغير بياناتك.

## الميزات الأساسية

**العرض التصريحي.** تكتب قوالب تصف كيف يجب أن تبدو الواجهة لحالة معينة. Vue يحافظ على DOM متزامنًا.

```vue
<template>
  <p>مرحبًا، {{ name }}</p>
</template>

<script setup>
import { ref } from 'vue'
const name = ref('العالم')
</script>
```

<PlaygroundLink code="<template>
  <p>Hello, {{ name }}</p>
</template>
&#10;<script setup>
import { ref } from 'vue'
const name = ref('World')
</script>" />

**التفاعلية.** Vue يتتبع التبعيات في وقت التشغيل. عندما تتغير قيمة تفاعلية، فقط أجزاء DOM التي تعتمد عليها تُعاد عرضها.

```ts
const count = ref(0)
const doubled = computed(() => count.value * 2)

count.value++ // doubled يصبح تلقائيًا 2
```

**الهندسة القائمة على المكونات.** تبني واجهات المستخدم بتأليف مكونات صغيرة قابلة لإعادة الاستخدام، لكل منها قالبها ومنطقها وأنماطها الخاصة.

```
App
├── Header
├── Sidebar
│   └── NavItem (x5)
└── MainContent
    ├── ArticleCard (x10)
    └── Pagination
```

**[مكونات الملف الواحد](https://vuejs.org/guide/scaling-up/sfc.html).** كل ملف `.vue` يجمع القالب والنص والأنماط في مكان واحد، مع CSS محدود النطاق اختياريًا.

```vue
<script setup>
// منطق
</script>

<template>
  <!-- ترميز -->
</template>

<style scoped>
/* أنماط معزولة لهذا المكون */
</style>
```

<PlaygroundLink code="<script setup>
// logic
</script>
&#10;<template>
&#10;</template>
&#10;<style scoped>
/* styles isolated to this component */
</style>" />

## كيف يقارن Vue بالأطر الأخرى

| الميزة               | Vue                                | React                                               | Angular                     |
| --------------------- | ---------------------------------- | --------------------------------------------------- | --------------------------- |
| العرض                 | قائم على القالب (مع JSX اختياري)   | JSX                                                 | قائم على القالب              |
| التفاعلية            | مدمجة دقيقة (Proxy)               | يدوي (useState + إعادة عرض)                       | Zone.js / Signals           |
| التنسيق              | CSS محدود النطاق، وحدات CSS مدمجة | حلول خارجية (CSS Modules, styled-components) | محدد النطاق للمكون افتراضيًا |
| حجم الحزمة (تقريبًا) | ~33 KB                             | ~42 KB                                              | ~50+ KB                     |
| منحنى التعلم         | لطيف                               | معتدل                                              | حاد                         |

فلسفة تصميم Vue هي التبني التقدمي: ابدأ فقط بالمكتبة الأساسية لعرض الواجهة، ثم أضف الحزم الرسمية ([Vue Router](https://router.vuejs.org/)، [Pinia](https://pinia.vuejs.org/)، [Nuxt](https://nuxt.com/)) مع نمو مشروعك. لا تضطر أبدًا للالتزام بالحزمة الكاملة مقدمًا.

انظر أيضًا: [ما هو DOM الافتراضي وكيف يستخدمه Vue؟](/ar/q/virtual-dom)، [هل Vue مكتبة أم إطار عمل؟](/ar/q/vue-library-or-framework)

## المراجع

- [مقدمة](https://vuejs.org/guide/introduction.html) - وثائق Vue.js
- [بداية سريعة](https://vuejs.org/guide/quick-start.html) - وثائق Vue.js
- [مكونات الملف الواحد](https://vuejs.org/guide/scaling-up/sfc.html) - وثائق Vue.js
