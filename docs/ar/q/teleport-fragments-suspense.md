---
order: 27
title: 'ما هي Teleport و Fragments و Suspense؟'
difficulty: 'intermediate'
tags: ['components', 'suspense', 'teleport']
summary: 'Teleport يعرض المحتوى خارج شجرة المكونات. Fragments تسمح بعناصر جذر متعددة. Suspense يتعامل مع حالات التحميل غير المتزامن.'
---

هذه ثلاث ميزات مدمجة تم تقديمها في Vue 3. كل منها يحل مشكلة مختلفة: عرض المحتوى خارج شجرة المكونات، السماح بعناصر جذر متعددة، والتعامل مع التبعيات غير المتزامنة مع حالات التحميل.

## Teleport

[`<Teleport>`](https://vuejs.org/guide/built-ins/teleport.html) يعرض أطفاله في جزء مختلف من DOM، خارج عنصر المكون الأصلي. منطق المكون (الخصائص، الأحداث، التفاعلية) يبقى في مكانه؛ فقط مخرجات DOM تنتقل.

```vue
<script setup>
import { ref } from 'vue'
const showModal = ref(false)
</script>

<template>
  <button @click="showModal = true">Open</button>

  <Teleport to="body">
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <p>This renders as a direct child of body</p>
        <button @click="showModal = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
const showModal = ref(false)
</script>
&#10;<template>
  <button @click=&quot;showModal = true&quot;>Open</button>
&#10;  <Teleport to=&quot;body&quot;>
    <div v-if=&quot;showModal&quot; class=&quot;modal-overlay&quot;>
      <div class=&quot;modal&quot;>
        <p>This renders as a direct child of body</p>
        <button @click=&quot;showModal = false&quot;>Close</button>
      </div>
    </div>
  </Teleport>
</template>" />

بدون Teleport، نافذة منبثقة داخل مكون متداخل بعمق ترث جميع CSS الخاصة بالمكونات الأصيلة (`overflow: hidden`، `z-index`، `transform`)، مما قد يقصها أو يضعها بشكل غير صحيح. النقل إلى `<body>` يتجاوز تلك المشكلات. الخاصية `to` تقبل أي محدد CSS أو عنصر DOM.

الاستخدامات الشائعة: النوافذ المنبثقة، تلميحات الأدوات، قوائم منسدلة، الإشعارات. أي شيء يحتاج إلى الهروب بصرياً من تخطيط والده.

## Fragments

في Vue 2، كل مكون احتاج إلى عنصر جذر واحد. هذا فرض `div` إضافياً غير ضروري:

```vue
<!-- Vue 2: required single root -->
<template>
  <div>
    <header>Header</header>
    <main>Content</main>
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div>
    <header>Header</header>
    <main>Content</main>
  </div>
</template>" />

Vue 3 يدعم **fragments**، مما يعني عناصر جذر متعددة بدون غلاف:

```vue
<!-- Vue 3: multiple roots, no wrapper needed -->
<template>
  <header>Header</header>
  <main>Content</main>
  <footer>Footer</footer>
</template>
```

<PlaygroundLink code="<template>
  <header>Header</header>
  <main>Content</main>
  <footer>Footer</footer>
</template>" />

تحذير واحد: [السمات المتساقطة](/ar/q/fallthrough-attrs) لا تعمل تلقائياً مع المكونات متعددة الجذور لأن Vue لا يعرف أي جذر يطبقها عليه. تحتاج إلى ربط `$attrs` بشكل صريح.

## Suspense

[`<Suspense>`](https://vuejs.org/guide/built-ins/suspense.html) يعرض محتوى احتياطياً أثناء انتظار حل المكونات الفرعية غير المتزامنة. يعمل مع المكونات التي لديها `async setup()` أو التي تُحمّل باستخدام [`defineAsyncComponent`](/ar/q/async-components).

```vue
<template>
  <Suspense>
    <template #default>
      <UserDashboard />
    </template>
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>
```

<PlaygroundLink code="<template>
  <Suspense>
    <template #default>
      <UserDashboard />
    </template>
    <template #fallback>
      <LoadingSpinner />
    </template>
  </Suspense>
</template>" />

إذا كان `UserDashboard` لديه `setup` غير متزامن (يعيد promise)، يُظهر Suspense `LoadingSpinner` حتى يُحل promise. يمكنك أيضاً معالجة الأخطاء باستخدام [`onErrorCaptured`](/ar/q/error-handling) في المكون الأصلي.

> **ملاحظة:** Suspense لا يزال واجهة برمجة تجريبية. السلوك الأساسي مستقر، لكن الواجهة قد يكون لها تغييرات طفيفة.

انظر أيضاً: [كيف يعمل Suspense مع المكونات غير المتزامنة؟](/ar/q/suspense) · [ما هي المكونات غير المتزامنة؟](/ar/q/async-components) · [ما هي السمات المتساقطة؟](/ar/q/fallthrough-attrs)

## المراجع

- [Teleport](https://vuejs.org/guide/built-ins/teleport.html) - توثيق Vue.js
- [Fragments](https://v3-migration.vuejs.org/new/fragments.html) - دليل الترقية إلى Vue 3
- [Suspense](https://vuejs.org/guide/built-ins/suspense.html) - توثيق Vue.js
