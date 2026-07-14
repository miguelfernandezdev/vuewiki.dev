---
order: 126
title: 'كيف تعمل تحسينات استقرار الخصائص؟'
difficulty: 'advanced'
tags: ['performance', 'components']
summary: 'Vue يتخطى إعادة تقديم الأطفال عندما لا تتغير الخصائص. تجنب تمرير القيم المشتركة (مثل activeId) لكل عنصر قائمة؛ مرر فقط علامة منطقية.'
---

Vue يتخطى إعادة تقديم مكون فرعي عندما لا تتغير أي من خصائصه. استقرار الخصائص يعني هيكلة خصائصك بحيث تتلقى القيم المتغيرة فقط المكونات التي تحتاج حقًا إلى التحديث. أكبر فوز هو في القوائم: تمرير قيمة مشتركة مثل `activeId` لكل عنصر يجبر جميع العناصر على إعادة التقديم، على الرغم من أن عنصرين فقط تغيرت حالتهما فعليًا.

## المشكلة

```vue
<!-- الأصل -->
<script setup>
const items = ref([
  /* 100 عنصر */
])
const activeId = (ref < number) | (null > null)
</script>

<template>
  <ListItem
    v-for="item in items"
    :key="item.id"
    :id="item.id"
    :active-id="activeId"
  />
</template>
```

<PlaygroundLink code="<script setup>
const items = ref([
  /* 100 items */
])
const activeId = (ref < number) | (null > null)
</script>
&#10;<template>
  <ListItem
    v-for=&quot;item in items&quot;
    :key=&quot;item.id&quot;
    :id=&quot;item.id&quot;
    :active-id=&quot;activeId&quot;
  />
</template>" />

```vue
<!-- ListItem.vue -->
<script setup>
const props = defineProps<{ id: number; activeId: number | null }>()
</script>

<template>
  <div :class="{ active: id === activeId }">{{ id }}</div>
</template>
```

<PlaygroundLink code="<script setup>
const props = defineProps<{ id: number; activeId: number | null }>()
</script>
&#10;<template>
  <div :class=&quot;{ active: id === activeId }&quot;>{{ id }}</div>
</template>" />

عندما يتغير `activeId` من 1 إلى 2، خاصية `activeId` تتغير لجميع العناصر 100. Vue يعيد تقديم كل `ListItem`، على الرغم من أن عنصرين فقط يحتاجان إلى تحديث بصري (العنصر النشط سابقًا والعنصر النشط الجديد).

## الإصلاح: احسب مسبقًا في الأصل

```vue
<!-- الأصل -->
<template>
  <ListItem
    v-for="item in items"
    :key="item.id"
    :id="item.id"
    :active="item.id === activeId"
  />
</template>
```

<PlaygroundLink code="<template>
  <ListItem
    v-for=&quot;item in items&quot;
    :key=&quot;item.id&quot;
    :id=&quot;item.id&quot;
    :active=&quot;item.id === activeId&quot;
  />
</template>" />

```vue
<!-- ListItem.vue -->
<script setup>
defineProps<{ id: number; active: boolean }>()
</script>

<template>
  <div :class="{ active }">{{ id }}</div>
</template>
```

<PlaygroundLink code="<script setup>
defineProps<{ id: number; active: boolean }>()
</script>
&#10;<template>
  <div :class=&quot;{ active }&quot;>{{ id }}</div>
</template>" />

الآن عندما يتغير `activeId` من 1 إلى 2:

- العنصر 1: `:active` ينتقل من `true` إلى `false` (إعادة تقديم)
- العنصر 2: `:active` ينتقل من `false` إلى `true` (إعادة تقديم)
- العناصر 3-100: `:active` يبقى `false` (تخطي)

عمليتا إعادة تقديم بدلاً من 100.

## أنماط الخصائص غير المستقرة الشائعة

**تمرير مجموعة التحديد بالكامل:**

```vue
<!-- سيئ: جميع العناصر تعيد التقديم عندما يتغير أي تحديد -->
<Item v-for="item in items" :key="item.id" :selected-ids="selectedIds" />

<!-- جيد: فقط العناصر المتأثرة تعيد التقديم -->
<Item
  v-for="item in items"
  :key="item.id"
  :selected="selectedIds.has(item.id)"
/>
```

<PlaygroundLink code="<Item v-for=&quot;item in items&quot; :key=&quot;item.id&quot; :selected-ids=&quot;selectedIds&quot; />
&#10;<Item
  v-for=&quot;item in items&quot;
  :key=&quot;item.id&quot;
  :selected=&quot;selectedIds.has(item.id)&quot;
/>" />

**تمرير طول القائمة أو الفهرس:**

```vue
<!-- سيئ: total يتغير كلما تغيرت القائمة -->
<Item
  v-for="(item, index) in items"
  :key="item.id"
  :index="index"
  :total="items.length"
/>

<!-- جيد: مرر فقط ما يحتاجه الطفل فعليًا -->
<Item
  v-for="item in items"
  :key="item.id"
  :is-last="item === items[items.length - 1]"
/>
```

<PlaygroundLink code="<Item
  v-for=&quot;(item, index) in items&quot;
  :key=&quot;item.id&quot;
  :index=&quot;index&quot;
  :total=&quot;items.length&quot;
/>
&#10;<Item
  v-for=&quot;item in items&quot;
  :key=&quot;item.id&quot;
  :is-last=&quot;item === items[items.length - 1]&quot;
/>" />

**تمرير كائن أو دالة مضمنة:**

```vue
<!-- سيئ: كائن جديد في كل تقديم → مرجع مختلف دائمًا -->
<Item
  v-for="item in items"
  :key="item.id"
  :style="{ color: item.color }"
  :on-click="() => select(item.id)"
/>
```

<PlaygroundLink code="<Item
  v-for=&quot;item in items&quot;
  :key=&quot;item.id&quot;
  :style=&quot;{ color: item.color }&quot;
  :on-click=&quot;() => select(item.id)&quot;
/>" />

الكائنات المضمنة والدوال السهمية تنشئ مرجعًا جديدًا كل تقديم. Vue يرى خاصية "جديدة" ويعيد تقديم الطفل. انقلها إلى computed أو دوال إذا كان الأداء مهمًا.

## التأثير على نطاق واسع

| حجم القائمة    | خاصية غير مستقرة (activeId) | خاصية مستقرة (:active منطقية) |
| ------------ | ------------------------ | ----------------------------- |
| 100 عنصر    | 100 إعادة تقديم           | 2 إعادة تقديم                  |
| 1,000 عنصر  | 1,000 إعادة تقديم         | 2 إعادة تقديم                  |
| 10,000 عنصر | 10,000 إعادة تقديم        | 2 إعادة تقديم                  |

التحسين له تكلفة ثابتة (دائمًا 2) بغض النظر عن حجم القائمة. النهج الساذج له تكلفة خطية.

## القاعدة

إذا تغيرت قيمة خاصية لجميع الأطفال لكن فقط بعض الأطفال يحتاجون إلى التفاعل، احسب القيمة المشتقة في الأصل ومرر النتيجة. يجب أن يتلقى الطفل فقط القيم الخاصة بحالته.

انظر أيضًا: [كيف يؤدي تقليل تجريد المكونات إلى تحسين أداء القائمة؟](/ar/q/perf-component-abstraction-lists) · [ما هو DOM الافتراضي وكيف يستخدمه Vue؟](/ar/q/virtual-dom) · [كيف تعلن الخصائص مع TypeScript؟](/ar/q/props-with-typescript)

## المراجع

- [استقرار الخصائص](https://vuejs.org/guide/best-practices/performance.html#props-stability) - وثائق Vue.js
- [الأداء](https://vuejs.org/guide/best-practices/performance.html) - وثائق Vue.js
- [آلية التقديم](https://vuejs.org/guide/extras/rendering-mechanism.html) - وثائق Vue.js
