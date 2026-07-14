---
order: 19
title: 'ما هما v-once و v-memo؟ ومتى يجب استخدامهما؟'
difficulty: 'advanced'
tags: ['directives', 'performance', 'v-model']
summary: 'v-once يعرض المحتوى مرة واحدة، متخطيًا جميع التحديثات المستقبلية. v-memo يتخطى إعادة العرض بشكل شرطي بناءً على مصفوفة تبعيات (مثل React.memo).'
---

`v-once` يعرض عنصرًا مرة واحدة ويتخطى جميع التحديثات المستقبلية. `v-memo` يتخطى إعادة العرض بشكل شرطي بناءً على مصفوفة تبعيات. كلاهما يقلل من عمل إعادة العرض بإخبار Vue أن أجزاء معينة من القالب لا تحتاج إلى إعادة تقييم.

## v-once

يُعلّم المحتوى على أنه ثابت بعد أول عرض. Vue ينشئ vnode مرة واحدة ويعيد استخدامه في كل تحديث لاحق.

```vue
<template>
  <!-- يُعرض مرة واحدة، لا يُعاد تقييمه أبدًا -->
  <footer v-once>
    <p>حقوق النشر {{ year }} {{ company }}</p>
  </footer>
</template>

<script setup>
const year = 2024
const company = 'Acme Corp'
</script>
```

<PlaygroundLink code="<template>
&#10;  <footer v-once>
    <p>Copyright {{ year }} {{ company }}</p>
  </footer>
</template>
&#10;<script setup>
const year = 2024
const company = 'Acme Corp'
</script>" />

على الرغم من أن `year` و `company` يتم إقحامهما في وقت التشغيل، `v-once` يخبر Vue أن قيمهما لن تتغير أبدًا، لذلك يتم تجميد الشجرة الفرعية بعد أول عرض.

## v-memo

> **ملاحظة:** `v-memo` تم تقديمه في **Vue 3.2**.

يحفظ الشجرة الفرعية بناءً على مصفوفة تبعيات. Vue يتخطى إعادة العرض عندما تكون جميع القيم في المصفوفة مماثلة للعرض السابق. هذا مفيد جدًا داخل حلقات `v-for`.

```vue
<template>
  <div v-for="item in items" :key="item.id" v-memo="[item.id === selectedId]">
    <div :class="{ selected: item.id === selectedId }">
      <ExpensiveComponent :data="item" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const items = ref([
  /* 1,000 عنصر */
])
const selectedId = (ref < number) | (null > null)
</script>
```

<PlaygroundLink code="<template>
  <div v-for=&quot;item in items&quot; :key=&quot;item.id&quot; v-memo=&quot;[item.id === selectedId]&quot;>
    <div :class=&quot;{ selected: item.id === selectedId }&quot;>
      <ExpensiveComponent :data=&quot;item&quot; />
    </div>
  </div>
</template>
&#10;<script setup>
import { ref } from 'vue'
&#10;const items = ref([
  /* 1,000 items */
])
const selectedId = (ref < number) | (null > null)
</script>" />

عندما يتغير `selectedId`، يتم إعادة عرض عنصرين فقط: العنصر المحدد سابقًا (من true إلى false) والعنصر المحدد حديثًا (من false إلى true). يتم تخطي الـ 998 عنصرًا الآخرين بالكامل.

## v-memo مع تبعيات متعددة

```vue
<template>
  <div
    v-for="item in items"
    :key="item.id"
    v-memo="[item.id === selectedId, item.id === editingId]"
  >
    <ItemCard
      :item="item"
      :selected="item.id === selectedId"
      :editing="item.id === editingId"
    />
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div
    v-for=&quot;item in items&quot;
    :key=&quot;item.id&quot;
    v-memo=&quot;[item.id === selectedId, item.id === editingId]&quot;
  >
    <ItemCard
      :item=&quot;item&quot;
      :selected=&quot;item.id === selectedId&quot;
      :editing=&quot;item.id === editingId&quot;
    />
  </div>
</template>" />

العنصر يُعاد عرضه فقط عندما تتغير حالة اختياره أو تحريره.

## v-memo مع مصفوفة فارغة

`v-memo="[]"` مكافئ لـ `v-once`: مصفوفة التبعيات لا تتغير أبدًا، لذلك لا يُعاد عرض المحتوى أبدًا.

```vue
<div v-for="item in staticList" :key="item.id" v-memo="[]">
  {{ item.name }}
</div>
```

<PlaygroundLink code="<div v-for=&quot;item in staticList&quot; :key=&quot;item.id&quot; v-memo=&quot;[]&quot;>
  {{ item.name }}
</div>" />

## متى لا تستخدمهما

```vue
<template>
  <!-- خطأ: count لن يتم تحديثه أبدًا في الواجهة -->
  <div v-once>
    <span>العدد: {{ count }}</span>
  </div>

  <!-- خطأ: v-model داخل شجرة محفوظة لن يعمل بشكل صحيح -->
  <div v-memo="[selected]">
    <input v-model="item.name" />
  </div>

  <!-- غير مجدٍ: تكلفة الحفظ تتجاوز تكلفة إعادة عرض <span> -->
  <span v-once>{{ label }}</span>
</template>
```

<PlaygroundLink code="<template>
&#10;  <div v-once>
    <span>Count: {{ count }}</span>
  </div>
&#10;  <div v-memo=&quot;[selected]&quot;>
    <input v-model=&quot;item.name&quot; />
  </div>
&#10;  <span v-once>{{ label }}</span>
</template>" />

## متى تستخدم أيًا منهما

| السيناريو                                                     | الاستخدام                                  |
| ------------------------------------------------------------ | ---------------------------------------- |
| محتوى يستخدم بيانات وقت التشغيل لكنه لا يتغير أبدًا بعد التحميل | `v-once`                                 |
| قائمة كبيرة حيث يتغير عدد قليل من العناصر في كل مرة           | `v-memo` مع الشرط المتغير                |
| ترميز ثابت تمامًا (بدون إقحام)                               | لا شيء، المترجم يرفعه بالفعل             |
| محتوى بعناصر تفاعلية (مدخلات، v-model)                        | لا شيء، يحتاج إلى إعادة عرض              |
| عناصر صغيرة وبسيطة                                            | لا شيء، التحسين لا يستحق العناء          |

قم بقياس الأداء باستخدام Vue DevTools قبل إضافة هذه التوجيهات. إنها تحسين مستهدف للاختناقات المقاسة، وليس شيئًا تُضيفه في كل مكان.

انظر أيضًا: [كيف تحسن أداء تطبيق Vue؟](/ar/q/performance-optimization) · [كيف تشخص صفحة بطيئة؟](/ar/q/diagnose-slow-page) · [كيف تعمل تحسينات استقرار الخصائص؟](/ar/q/perf-props-stability)

## المراجع

- [v-once](https://vuejs.org/api/built-in-directives.html#v-once) - وثائق Vue.js
- [v-memo](https://vuejs.org/api/built-in-directives.html#v-memo) - وثائق Vue.js
- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
