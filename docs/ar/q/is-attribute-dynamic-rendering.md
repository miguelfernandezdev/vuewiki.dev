---
order: 48
title: 'كيف يعمل الخاصية `is` لعرض المكونات الديناميكي؟'
difficulty: 'intermediate'
tags: ['components', 'vite']
summary: '<component :is> يقبل تعريف مكون، أو اسم مكون مسجل كنص، أو وسم HTML. Vue يحلها في وقت التشغيل ويعرض المطابق.'
---

الخاصية `is` على `<component>` تقبل كائن تعريف مكون، أو اسم مكون نصي، أو اسم وسم HTML نصي. Vue يحلها في وقت التشغيل ويعرض المكون أو العنصر المطابق. بالإضافة إلى نمط `<component :is>` القياسي، للخاصية `is` سلوك خاص على عناصر HTML الأصلية وتتفاعل مع مكونات الويب من خلال البادئة `vue:`.

## ما يقبله `:is`

```vue
<script setup>
import { shallowRef } from 'vue'
import AlertBox from './AlertBox.vue'
import InfoBox from './InfoBox.vue'

const currentComponent = shallowRef(AlertBox)
</script>

<template>
  <!-- 1. كائن تعريف مكون (موصى به) -->
  <component :is="currentComponent" />

  <!-- 2. اسم مكون مسجل (نص) -->
  <component is="AlertBox" />

  <!-- 3. اسم عنصر HTML (نص) -->
  <component is="div" />

  <!-- 4. دالة عرض مضمنة -->
  <component :is="() => h('span', 'hello')" />
</template>
```

<PlaygroundLink code="<script setup>
import { shallowRef } from 'vue'
import AlertBox from './AlertBox.vue'
import InfoBox from './InfoBox.vue'
&#10;const currentComponent = shallowRef(AlertBox)
</script>
&#10;<template>
&#10;  <component :is=&quot;currentComponent&quot; />
&#10;  <component is=&quot;AlertBox&quot; />
&#10;  <component is=&quot;div&quot; />
&#10;  <component :is=&quot;() => h('span', 'hello')&quot; />
</template>" />

عند استخدام متغير تفاعلي، استخدم `shallowRef` بدلاً من `ref`. `ref` سيحاول فك تغليف كائن المكون بعمق، وهو غير ضروري ويمكن أن يسبب مشاكل مع تعريفات المكونات المعقدة.

## `is` على عناصر HTML الأصلية

الخاصية `is` على عناصر HTML العادية تتصرف بشكل مختلف عن `<component>`. تتبع مواصفات HTML للعناصر المدمجة المخصصة:

```vue
<!-- سلوك مواصفات HTML: "is" على العناصر الأصلية ينشئ عناصر مدمجة مخصصة -->
<button is="my-custom-button">انقر</button>
<!-- هذا يخبر المتصفح بترقية <button> بفئة عنصر مخصص -->
```

<PlaygroundLink code="<button is=&quot;my-custom-button&quot;>Click</button>" />

لعرض مكون Vue كبديل لعنصر أصلي، استخدم البادئة `vue:`:

```vue
<!-- هذا يعرض مكون MyButton Vue، ليس <button> أصلي -->
<button is="vue:MyButton">انقر</button>

<!-- مفيد عندما تحتاج مكون Vue داخل عناصر تقيد العناصر الفرعية -->
<table>
  <tr is="vue:MyTableRow"></tr>
</table>
```

<PlaygroundLink code="<button is=&quot;vue:MyButton&quot;>Click</button>
&#10;<table>
  <tr is=&quot;vue:MyTableRow&quot;></tr>
</table>" />

## مشكلة `<table>`

قواعد تحليل HTML تقيد العناصر التي يمكن أن تظهر داخل `<table>`، `<ul>`، `<ol>`، و `<select>`. المتصفح ينقل العناصر غير الصالحة خارج هذه العناصر قبل أن يراها Vue:

```vue
<!-- سيئ: المتصفح ينقل <BlogPost> خارج <table> أثناء تحليل HTML -->
<table>
  <BlogPost />  <!-- ينتهي فوق الجدول في DOM -->
</table>

<!-- جيد: استخدم is="vue:" لتجاوز التقييد -->
<table>
  <tr is="vue:BlogPost"></tr>
</table>
```

<PlaygroundLink code="<table>
  <BlogPost />  
</table>
&#10;<table>
  <tr is=&quot;vue:BlogPost&quot;></tr>
</table>" />

هذه مشكلة فقط عندما يتم تحليل القوالب كـ HTML (قوالب in-DOM). الـ SFC المترجمة مع Vite ليس لديها هذه المشكلة لأن القالب يُترجم في وقت البناء، وليس تحليل HTML.

## العرض الديناميكي مع خريطة مكونات

نمط شائع لعرض مكونات مختلفة بناءً على البيانات:

```vue
<script setup>
import TextBlock from './TextBlock.vue'
import ImageBlock from './ImageBlock.vue'
import VideoBlock from './VideoBlock.vue'
import type { Component } from 'vue'

const blockComponents: Record<string, Component> = {
  text: TextBlock,
  image: ImageBlock,
  video: VideoBlock
}

const blocks = ref([
  { type: 'text', content: 'مرحبًا' },
  { type: 'image', src: '/photo.jpg' },
  { type: 'text', content: 'العالم' },
  { type: 'video', src: '/clip.mp4' }
])
</script>

<template>
  <component
    v-for="(block, i) in blocks"
    :key="i"
    :is="blockComponents[block.type]"
    v-bind="block"
  />
</template>
```

<PlaygroundLink code="<script setup>
import TextBlock from './TextBlock.vue'
import ImageBlock from './ImageBlock.vue'
import VideoBlock from './VideoBlock.vue'
import type { Component } from 'vue'
&#10;const blockComponents: Record<string, Component> = {
  text: TextBlock,
  image: ImageBlock,
  video: VideoBlock
}
&#10;const blocks = ref([
  { type: 'text', content: 'Hello' },
  { type: 'image', src: '/photo.jpg' },
  { type: 'text', content: 'World' },
  { type: 'video', src: '/clip.mp4' }
])
</script>
&#10;<template>
  <component
    v-for=&quot;(block, i) in blocks&quot;
    :key=&quot;i&quot;
    :is=&quot;blockComponents[block.type]&quot;
    v-bind=&quot;block&quot;
  />
</template>" />

هذا النمط أنظف من سلسلة `v-if`/`v-else-if` ويتوسع لأي عدد من أنواع الكتل دون تعديل القالب.

## ترتيب الحل

عندما يستقبل `:is` نصًا، Vue يحله بهذا الترتيب:

1. المكونات المسجلة محليًا (عبر `import` في `<script setup>`)
2. المكونات المسجلة عالميًا (`app.component('name', ...)`)
3. عناصر HTML الأصلية (`div`، `span`، `table`، إلخ.)

إذا كان النص لا يطابق أي مكون أو عنصر HTML، Vue لا يعرض شيئًا ويحذر في بيئة التطوير.

## الدمج مع KeepAlive و Transition

```vue
<template>
  <KeepAlive :max="5">
    <Transition name="fade" mode="out-in">
      <component :is="currentTab" :key="currentTabName" />
    </Transition>
  </KeepAlive>
</template>
```

<PlaygroundLink code="<template>
  <KeepAlive :max=&quot;5&quot;>
    <Transition name=&quot;fade&quot; mode=&quot;out-in&quot;>
      <component :is=&quot;currentTab&quot; :key=&quot;currentTabName&quot; />
    </Transition>
  </KeepAlive>
</template>" />

أضف `:key` عند استخدام `<Transition>` حتى يعامل Vue كل تبديل مكون كتحول بين عناصر متميزة بدلاً من تصحيح نفس المكون.

انظر أيضًا: [ما هي المكونات الديناميكية و KeepAlive؟](/ar/q/dynamic-components-keepalive) · [كيف تعمل دوال العرض؟](/ar/q/render-functions-jsx)

## المراجع

- [المكونات الديناميكية](https://vuejs.org/guide/essentials/component-basics.html#dynamic-components) - توثيق Vue.js
- [component](https://vuejs.org/api/built-in-special-elements.html#component) - توثيق Vue.js
- [الخاصية is](https://vuejs.org/api/built-in-special-attributes.html#is) - توثيق Vue.js
