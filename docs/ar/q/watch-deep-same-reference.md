---
order: 71
title: 'لماذا تستقبل مراقبتي نفس القيمة للقديم والجديد؟'
difficulty: 'intermediate'
tags: ['reactivity', 'errors', 'watchers']
summary: 'المراقبة العميقة لكائن تفاعلي تعطي نفس المرجع للقديم والجديد. Vue لا ينسخ قبل التغيير. التقط لقطة باستخدام structuredClone إذا كنت بحاجة للفرق.'
---

لأنه عندما تراقب بعمق [watch](https://vuejs.org/api/reactivity-core.html#watch) كائنًا تفاعليًا وتغير خاصية متداخلة، كل من `newValue` و `oldValue` يشيران إلى **نفس مرجع الكائن**. Vue لا ينسخ الكائن قبل التغيير، لذلك بحلول وقت تشغيل الاستدعاء، كلا المرجعين يعكسان الحالة الحالية (المغيرة).

```ts
const state = reactive({
  user: { name: 'John', theme: 'dark' }
})

watch(
  () => state.user,
  (newUser, oldUser) => {
    console.log(newUser === oldUser) // true، نفس الكائن
    console.log(oldUser.name) // 'Jane'، وليس 'John'
  },
  { deep: true }
)

state.user.name = 'Jane'
```

كل من `newUser` و `oldUser` هما `{ name: 'Jane', theme: 'dark' }`. لا يمكنك المقارنة بينهما.

## كيفية الإصلاح

**الخيار 1:** راقب الخاصية المحددة التي تهمك. القيم البدائية تُنسخ، لذا القديم/الجديد يعملان بشكل صحيح.

```ts
watch(
  () => state.user.name,
  (newName, oldName) => {
    console.log(`${oldName} → ${newName}`) // 'John → Jane'
  }
)
```

**الخيار 2:** راقب خصائص محددة متعددة.

```ts
watch(
  [() => state.user.name, () => state.user.theme],
  ([newName, newTheme], [oldName, oldTheme]) => {
    if (newName !== oldName) console.log('تغير الاسم')
    if (newTheme !== oldTheme) console.log('تغير السمة')
  }
)
```

**الخيار 3:** أعد نسخة سطحية من getter ليأخذ Vue لقطة.

```ts
watch(
  () => ({ ...state.user }),
  (newUser, oldUser) => {
    // الآن هما كائنان مختلفان
    console.log(oldUser.name, '→', newUser.name)
  },
  { deep: true }
)
```

## متى يختلف القديم والجديد

يختلفان عندما يتم **استبدال** الكائن بالكامل، وليس تغييره:

```ts
state.user = { name: 'Jane', theme: 'light' } // استبدال → مراجع مختلفة
state.user.name = 'Jane' // تغيير → نفس المرجع
```

انظر أيضًا: [ما الفرق بين watch و watchEffect؟](/ar/q/watch-vs-watcheffect) · [ما هي مشكلة هوية Proxy التفاعلي؟](/ar/q/proxy-identity-hazard)

## المراجع

- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [دليل المراقبات - وثائق Vue](https://vuejs.org/guide/essentials/watchers.html)
- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
