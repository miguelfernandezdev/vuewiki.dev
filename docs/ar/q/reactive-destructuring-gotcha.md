---
order: 63
title: 'لماذا أفقد التفاعلية عند تفكيك كائن reactive؟'
difficulty: 'beginner'
tags: ['reactivity', 'errors']
summary: 'التفكيك يستخرج قيمًا عادية من Proxy التفاعلي، مما يكسر الاتصال التفاعلي. استخدم toRefs() للحفاظ على التفاعلية.'
---

لأن `reactive()` تستخدم [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) لتتبع الوصول إلى الخصائص. عندما تقوم بالتفكيك، فإنك تستخرج **قيمًا عادية** من الـ proxy، ويختفي الاتصال التفاعلي.

```ts
const state = reactive({ count: 0, name: 'Vue' })

const { count, name } = state // count الآن مجرد الرقم 0

state.count++
console.log(count) // ما زال 0، التفاعلية فقدت
```

هذا خطير بشكل خاص عند تفكيك قيمة الإرجاع من composable:

```ts
function useCounter() {
  const state = reactive({ count: 0 })
  return state
}

const { count } = useCounter() // رقم عادي، ليس تفاعليًا
```

## كيفية الإصلاح

**الخيار 1:** استخدم [toRefs](https://vuejs.org/api/reactivity-utilities.html#torefs) لتحويل كل خاصية إلى ref قبل التفكيك.

```ts
const state = reactive({ count: 0, name: 'Vue' })
const { count, name } = toRefs(state)

state.count++
console.log(count.value) // 1، التفاعلية محفوظة (يحتاج .value الآن)
```

**الخيار 2:** أعد `toRefs()` من composables ليتمكن المستهلكون من التفكيك بأمان.

```ts
function useCounter() {
  const state = reactive({ count: 0 })
  return toRefs(state)
}

const { count } = useCounter() // ref، التفاعلية محفوظة
```

**الخيار 3:** تجاوز `reactive()` تمامًا واستخدم `ref()` لكل قيمة.

```ts
const count = ref(0)
const name = ref('Vue')
// لا حاجة للتفكيك، لا مشاكل
```

معظم الفرق تستخدم `ref()` لكل شيء تحديدًا لتجنب هذا المأزق.

انظر أيضًا: [كيف تعمل toRefs و toRef و toValue؟](/ar/q/torefs-toref-tovalue) · [لماذا لا تعمل reactive() مع القيم البدائية؟](/ar/q/reactive-with-primitives)

## المراجع

- [toRefs() - وثائق Vue](https://vuejs.org/api/reactivity-utilities.html#torefs)
- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
- [أساسيات التفاعلية - دليل Vue](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
