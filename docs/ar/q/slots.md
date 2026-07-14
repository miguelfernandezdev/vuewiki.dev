---
order: 25
title: 'ما هي الفتحات (slots) وما استخداماتها؟'
difficulty: 'intermediate'
tags: ['components', 'slots']
summary: 'الفتحات تتيح للأب تمرير محتوى القالب إلى الابن. الفتحة الافتراضية للمحتوى، الفتحات المسماة لمناطق متعددة، الفتحات النطاقية لبيانات من الابن.'
---

[الفتحات](https://vuejs.org/guide/components/slots.html) تتيح للمكون الأب تمرير محتوى القالب إلى المكون الابن. بدلاً من أن يقرر الابن ما سيصيِّر، الأب يوفر الترميز والابن يقرر أين يضعه. هذا يجعل المكونات مرنة: `Card` لا يحتاج prop لكل تباين تخطيط محتمل؛ إنه يوفر فتحة والأب يملؤها.

## الفتحة الافتراضية

أبسط شكل. الابن يعرف عنصر نائب `<slot />`، وأي شيء يضعه الأب بين وسوم المكون يحل محله:

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <slot />
  </div>
</template>

<!-- الاستخدام -->
<Card>
  <p>This paragraph replaces the slot</p>
</Card>
```

<PlaygroundLink code="<template>
  <div class=&quot;card&quot;>
    <slot />
  </div>
</template>
&#10;<Card>
  <p>This paragraph replaces the slot</p>
</Card>" />

إذا لم يوفر الأب شيئًا، يمكنك تعيين محتوى احتياطي: `<slot>Default text</slot>`.

## الفتحات المسماة

عندما يكون للمكون نقاط إدراج متعددة، أعط كل فتحة اسمًا. الأب يستهدفها بـ `<template #name>`:

```vue
<!-- PageLayout.vue -->
<template>
  <header><slot name="header" /></header>
  <main><slot /></main>
  <footer><slot name="footer" /></footer>
</template>

<!-- الاستخدام -->
<PageLayout>
  <template #header>
    <h1>Dashboard</h1>
  </template>

  <p>Main content goes into the default slot</p>

  <template #footer>
    <span>© 2025</span>
  </template>
</PageLayout>
```

<PlaygroundLink code="<template>
  <header><slot name=&quot;header&quot; /></header>
  <main><slot /></main>
  <footer><slot name=&quot;footer&quot; /></footer>
</template>
&#10;<PageLayout>
  <template #header>
    <h1>Dashboard</h1>
  </template>
&#10;  <p>Main content goes into the default slot</p>
&#10;  <template #footer>
    <span>© 2025</span>
  </template>
</PageLayout>" />

`#header` هي اختصار لـ `v-slot:header`. المحتوى غير المغلف في `<template #name>` يذهب إلى الفتحة الافتراضية.

## الفتحات النطاقية

أحيانًا الابن لديه بيانات يحتاج الأب لتصييرها. الفتحات النطاقية تمرر البيانات من الابن إلى الأب عبر خصائص الفتحة:

```vue
<!-- ItemList.vue -->
<script setup lang="ts">
defineProps<{ items: string[] }>()
</script>

<template>
  <ul>
    <li v-for="(item, index) in items" :key="index">
      <slot name="item" :value="item" :index="index" />
    </li>
  </ul>
</template>

<!-- الاستخدام: الأب يقرر كيف يبدو كل عنصر -->
<ItemList :items="['Apple', 'Banana', 'Cherry']">
  <template #item="{ value, index }">
    <strong>{{ index + 1 }}.</strong> {{ value }}
  </template>
</ItemList>
```

<PlaygroundLink code="<script setup lang=&quot;ts&quot;>
defineProps<{ items: string[] }>()
</script>
&#10;<template>
  <ul>
    <li v-for=&quot;(item, index) in items&quot; :key=&quot;index&quot;>
      <slot name=&quot;item&quot; :value=&quot;item&quot; :index=&quot;index&quot; />
    </li>
  </ul>
</template>
&#10;<ItemList :items=&quot;['Apple', 'Banana', 'Cherry']&quot;>
  <template #item=&quot;{ value, index }&quot;>
    <strong>{{ index + 1 }}.</strong> {{ value }}
  </template>
</ItemList>" />

الابن يملك البيانات والحلقة. الأب يملك التصيير. هذا هو **نمط تفويض التصيير**، نفس الفكرة وراء مكتبات واجهة المستخدم عديمة الرأس مثل [Headless UI](https://headlessui.com/) و [Radix Vue](https://www.radix-vue.com/).

## متى تستخدم الفتحات مقابل props

استخدم **props** عندما يمرر الأب البيانات والابن يقرر كيفية عرضها. استخدم **الفتحات** عندما يقرر الأب ما يعرضه والابن يقرر أين يضعه.

| السيناريو                                      | الاستخدام          |
| ---------------------------------------------- | ------------------ |
| تمرير سلسلة نصية للعنوان                       | Prop               |
| تمرير ترميز رأس عشوائي                         | فتحة مسماة         |
| الابن لديه بيانات، الأب يقرر التصيير            | فتحة نطاقية        |
| المكون يغلف محتوى (بطاقة، نافذة منبثقة، تخطيط)  | فتحة افتراضية      |

انظر أيضًا: [كيف تعمل دوال التصيير و JSX في Vue؟](/ar/q/render-functions-jsx) · [ما هي السمات المتساقطة؟](/ar/q/fallthrough-attrs) · [ما هو defineExpose ومتى يحتاج؟](/ar/q/define-expose)

## المراجع

- [الفتحات](https://vuejs.org/guide/components/slots.html) - وثائق Vue.js
- [الفتحات النطاقية](https://vuejs.org/guide/components/slots.html#scoped-slots) - وثائق Vue.js
- [المكونات عديمة التصيير](https://vuejs.org/guide/components/slots.html#renderless-components) - وثائق Vue.js
