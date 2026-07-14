---
order: 2
title: 'ما هو DOM الافتراضي وكيف يستخدمه Vue؟'
difficulty: 'beginner'
tags: ['core', 'reactivity']
summary: 'شجرة JS خفيفة من vnodes. Vue يقارن الشجرة الجديدة بالقديمة ويطبق فقط الحد الأدنى من عمليات DOM المطلوبة.'
---

[DOM الافتراضي](https://vuejs.org/guide/extras/rendering-mechanism.html#virtual-dom) هو تمثيل JavaScript خفيف لـ DOM الحقيقي. بدلاً من التعامل مباشرة مع DOM الخاص بالمتصفح عند كل تغيير، Vue يبني شجرة من الكائنات البسيطة (vnodes)، ويقارن الشجرة الجديدة بالشجرة السابقة، ويطبق فقط الحد الأدنى من عمليات DOM الحقيقية المطلوبة.

<img src="/diagrams/en/virtual-dom.svg" alt="مخطط انسيابي يوضح عملية DOM الافتراضي: تغيير الحالة يؤدي إلى العرض، مقارنة شجرة vnode القديمة بالجديدة، تطبيق الحد الأدنى من تصحيحات DOM" style="max-width: 100%;" />

## كيف يعمل

1. القالب الخاص بك يُترجم إلى **دالة عرض** تُرجع vnodes.
2. عندما تتغير الحالة التفاعلية، Vue يعيد تشغيل دالة العرض لإنتاج **شجرة vnode جديدة**.
3. Vue **يقارن** (أو "يصحح") الشجرة الجديدة بالقديمة.
4. فقط الاختلافات تُطبق على DOM الحقيقي.

```
تتغير الحالة → شجرة vnode جديدة → مقارنة مع الشجرة القديمة → تصحيح DOM الحقيقي
```

```ts
// كيف يبدو vnode داخليًا (مبسط)
const vnode = {
  type: 'div',
  props: { class: 'card' },
  children: [
    { type: 'h2', children: 'عنوان' },
    { type: 'p', children: 'محتوى' }
  ]
}
```

## لماذا لا نحدّث DOM مباشرة؟

عمليات DOM الحقيقية مكلفة. قراءة `element.offsetHeight` تؤدي إلى إعادة حساب التخطيط. إدراج عقدة يمكن أن يسبب إعادة تدفق عبر الصفحة. بتجميع التغييرات عبر طبقة افتراضية، Vue يقلل من عدد مرات لمسه لـ DOM الحقيقي.

```vue
<script setup>
import { ref } from 'vue'

const items = ref(['a', 'b', 'c'])

function addItem() {
  items.value.push('d')
  items.value.push('e')
  // Vue يجمع كلا التغييرين في تحديث DOM واحد
}
</script>
```

<PlaygroundLink code="<script setup>
import { ref } from 'vue'
&#10;const items = ref(['a', 'b', 'c'])
&#10;function addItem() {
  items.value.push('d')
  items.value.push('e')
  // Vue batches both changes into a single DOM update
}
</script>" />

## تحسينات Vue على المقارنة البسيطة

[مترجم](https://vuejs.org/guide/extras/rendering-mechanism.html#compiler-informed-virtual-dom) Vue يحلل قوالبك في وقت البناء ويضيف تلميحات تجعل المقارنة في وقت التشغيل أسرع:

- **رفع العناصر الثابتة.** العناصر التي لا تتغير أبدًا تُنشأ مرة واحدة وتُعاد استخدامها عبر عمليات إعادة العرض.
- **علامات التصحيح.** الارتباطات الديناميكية تُوسم بحيث تتخطى المقارنة الأجزاء الثابتة بالكامل.
- **تسطيح الشجرة.** فقط العقد ذات المحتوى الديناميكي تُدرج في traversal المقارنة.

```vue
<template>
  <div>
    <h1>عنوان ثابت</h1>
    <!-- مرفوع، يتم تخطيه أثناء المقارنة -->
    <p>{{ dynamicContent }}</p>
    <!-- علامة تصحيح: TEXT -->
    <span :class="activeClass">موافق</span>
    <!-- علامة تصحيح: CLASS -->
  </div>
</template>
```

<PlaygroundLink code="<template>
  <div>
    <h1>Static title</h1>
&#10;    <p>{{ dynamicContent }}</p>
&#10;    <span :class=&quot;activeClass&quot;>ok</span>
&#10;  </div>
</template>" />

## DOM الافتراضي مقابل بدون DOM افتراضي

بعض الأطر (Svelte, SolidJS) تتخطى DOM الافتراضي بالكامل وتُترجم القوالب إلى تعليمات DOM مباشرة. Vue اختار DOM الافتراضي لأنه يتيح واجهة برمجة دالة العرض، ودعم JSX، والتلاعب البرمجي بـ vnode مع كونه سريعًا بما يكفي لجميع حالات الاستخدام تقريبًا.

| النهج           | الأطر             | المفاضلة                                        |
| -------------- | --------------- | ----------------------------------------------- |
| DOM افتراضي    | Vue, React      | واجهة برمجة مرنة، حمل زائد طفيف من المقارنة      |
| بدون DOM افتراضي | Svelte, SolidJS | حمل أقل، لكن تحكم برمجي محدود                   |

انظر أيضًا: [ما الفرق بين المكون والعنصر؟](/ar/q/component-vs-element-vnode)، [ما هو Vue وما هي ميزاته الرئيسية؟](/ar/q/what-is-vue)

## المراجع

- [آلية العرض](https://vuejs.org/guide/extras/rendering-mechanism.html) - وثائق Vue.js
- [دوال العرض و JSX](https://vuejs.org/guide/extras/render-function.html) - وثائق Vue.js
