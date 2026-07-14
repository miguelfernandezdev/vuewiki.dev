---
order: 64
title: 'لماذا نسيان .value مع ref يسبب أخطاء؟'
difficulty: 'beginner'
tags: ['reactivity', 'errors']
summary: "ref() تغلف القيمة في كائن. الوصول إليها عبر .value في السكريبت. نسيان .value يعني أنك تتعامل مع الغلاف، وليس البيانات."
---

لأن [ref()](https://vuejs.org/api/reactivity-core.html#ref) تغلف قيمتك داخل كائن. البيانات الفعلية تعيش في `.value`، وليس على ref نفسه. إذا نسيت `.value` في JavaScript، فأنت تتعامل مع كائن الغلاف، وليس البيانات.

```ts
const count = ref(0)

count++ // لا يفعل شيئًا مفيدًا، أنت تزيد كائنًا
count = 5 // يعيد تعيين المتغير، يفقد التفاعلية تمامًا
console.log(count) // "[object Object]", وليس 0

const items = ref([1, 2, 3])
items.push(4) // TypeError: push is not a function
```

الطريقة الصحيحة:

```ts
const count = ref(0)

count.value++ // 1
count.value = 5 // 5
console.log(count.value) // 5

const items = ref([1, 2, 3])
items.value.push(4) // [1, 2, 3, 4]
```

## استثناء القالب

في `<template>`، يقوم Vue بفك تغليف refs تلقائيًا. لا تكتب `.value` هناك.

```vue
<template>
  <!-- .value ليس مطلوبًا هنا -->
  <p>{{ count }}</p>
  <button @click="count++">Increment</button>
</template>
```

<PlaygroundLink code="<template>
&#10;  <p>{{ count }}</p>
  <button @click=&quot;count++&quot;>Increment</button>
</template>" />

هذا التناقض (`.value` في السكريبت، لا `.value` في القالب) هو المصدر الأول للارتباك لمن يتعلمون Vue 3. TypeScript يساعد في اكتشافه مبكرًا لأن الأنواع لن تتطابق إذا نسيت `.value`.

انظر أيضًا: [لماذا لا تعمل reactive() مع القيم البدائية؟](/ar/q/reactive-with-primitives) · [ما الفرق بين ref و reactive؟](/ar/q/ref-vs-reactive)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [أساسيات التفاعلية - دليل Vue](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
- [مراجع القالب - دليل Vue](https://vuejs.org/guide/essentials/template-refs.html)
