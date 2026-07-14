---
order: 72
title: 'لماذا يفوت watchEffect التبعيات بعد await؟'
difficulty: 'intermediate'
tags: ['reactivity', 'errors', 'watchers']
summary: 'watchEffect يتتبع التبعيات فقط أثناء التنفيذ المتزامن. بعد أول await، Vue يتوقف عن التتبع. أي refs يتم الوصول إليها بعد ذلك تكون غير مرئية.'
---

لأن [watchEffect](https://vuejs.org/api/reactivity-core.html#watcheffect) يتتبع التبعيات فقط أثناء التنفيذ **المتزامن**. بعد أول `await`، Vue يتوقف عن التتبع. أي خاصية تفاعلية يتم الوصول إليها بعد تلك النقطة تكون غير مرئية للمراقب.

<img src="/diagrams/en/watcheffect-async-tracking.svg" alt="مخطط انسيابي يوضح أن watchEffect يتتبع التبعيات في الكود المتزامن لكنه يتوقف عن التتبع بعد حدود await" style="max-width: 100%;" />

```ts
const userId = ref(1)
const includeDetails = ref(true)

watchEffect(async () => {
  const res = await fetch(`/api/users/${userId.value}`) // userId متتبعة
  const data = await res.json()

  if (includeDetails.value) {
    // غير متتبعة، بعد await
    // ...
  }
})
```

تغيير `userId` يعيد تشغيل التأثير. تغيير `includeDetails` لا يفعل شيئًا لأن Vue لم يرَ أنه تم الوصول إليه.

## كيفية الإصلاح

**الخيار 1:** اقرأ جميع القيم التفاعلية قبل أول `await`.

```ts
watchEffect(async () => {
  const id = userId.value // متتبعة
  const withDetails = includeDetails.value // متتبعة

  const res = await fetch(`/api/users/${id}`)
  const data = await res.json()

  if (withDetails) {
    // ...
  }
})
```

**الخيار 2:** استخدم `watch` بمصادر صريحة. هذا هو الخيار الأكثر أمانًا للعمل غير المتزامن لأن التبعيات تُعلن مقدمًا، وليس اكتشافها تلقائيًا.

```ts
watch(
  [userId, includeDetails],
  async ([id, withDetails]) => {
    const res = await fetch(`/api/users/${id}`)
    const data = await res.json()

    if (withDetails) {
      // ...
    }
  },
  { immediate: true }
)
```

## لماذا يحدث هذا

تتبع التبعيات في Vue يعمل عن طريق اعتراض قراءات الخصائص (الوصول إلى `.value`) أثناء تنفيذ getter. `await` في JavaScript يعيد التحكم إلى حلقة الأحداث. Vue يتوقف عن التسجيل بعد ذلك العائد لأنه لا يمكنه ضمان أي مهمة صغيرة ستعمل بعد ذلك. كل شيء قبل أول `await` متزامن ويتم تتبعه بشكل طبيعي.

انظر أيضًا: [لماذا تسبب المراقبات المنشأة داخل استدعاءات غير متزامنة تسربًا للذاكرة؟](/ar/q/watch-async-memory-leak) · [ما الفرق بين watch و watchEffect؟](/ar/q/watch-vs-watcheffect)

## المراجع

- [watchEffect() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watcheffect)
- [watch() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#watch)
- [دليل المراقبات - وثائق Vue](https://vuejs.org/guide/essentials/watchers.html)
