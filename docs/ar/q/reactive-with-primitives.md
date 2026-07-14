---
order: 65
title: 'لماذا لا تعمل reactive() مع القيم البدائية؟'
difficulty: 'beginner'
tags: ['reactivity', 'errors']
summary: 'reactive() مبنية على Proxy، الذي يمكنه فقط تغليف الكائنات. القيم البدائية (string, number, boolean) لا يمكن تحويلها إلى Proxy، لذا استخدم ref() بدلاً من ذلك.'
---

لأن `reactive()` مبنية على كائنات [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) في JavaScript، و Proxies يمكنها فقط تغليف **الكائنات**. القيم البدائية (السلاسل النصية، الأرقام، القيم المنطقية) ليست كائنات، لذا لا يوجد شيء لتغليفه بالـ Proxy.

```ts
const count = reactive(0) // ⚠️ value cannot be made reactive: 0
const name = reactive('Vue') // ⚠️ value cannot be made reactive: Vue
const active = reactive(true) // ⚠️ value cannot be made reactive: true
```

سيقوم Vue بتسجيل تحذير وإرجاع القيمة الخام دون أي تفاعلية. القالب الخاص بك لن يتم تحديثه عندما تتغير هذه القيم.

## استخدم ref() بدلاً من ذلك

`ref()` صُممت تحديدًا لهذا. إنها تغلف أي قيمة (بما في ذلك البدائيات) داخل كائن بخاصية `.value`، والتي يمكن لـ Vue تتبعها.

```ts
const count = ref(0) // يعمل
const name = ref('Vue') // يعمل
const active = ref(true) // يعمل

count.value++ // تفاعلي، يشغل التحديثات
```

## متى تستخدم كلًا منهما

|                | `ref()`                      | `reactive()`        |
| -------------- | ---------------------------- | ------------------- |
| البدائيات      | نعم                          | لا                  |
| الكائنات       | نعم (يغلف في `.value`)       | نعم (وصول مباشر)    |
| قابل لإعادة التعيين | نعم (`count.value = newVal`) | لا (يفقد الـ proxy) |
| يحتاج `.value` | في السكريبت، ليس في القالب   | أبدًا               |

معظم الفرق تستخدم `ref()` لكل شيء. إنها تتعامل مع كل من البدائيات والكائنات، والتناسق يتجنب هذا النوع من الأخطاء تمامًا.

انظر أيضًا: [ما الفرق بين ref و reactive؟](/ar/q/ref-vs-reactive) · [لماذا أفقد التفاعلية عند تفكيك كائن reactive؟](/ar/q/reactive-destructuring-gotcha)

## المراجع

- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
- [أساسيات التفاعلية - دليل Vue](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
