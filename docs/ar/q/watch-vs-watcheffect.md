---
order: 68
title: 'ما الفرق بين watch و watchEffect؟'
difficulty: 'intermediate'
tags: ['reactivity', 'composition-api', 'watchers']
summary: 'watch يحدد مصادر صريحة ويعطي القيم القديمة والجديدة. watchEffect يتتبع التبعيات تلقائيًا ويُشغّل فورًا. watch أكثر قابلية للتنبؤ للمنطق المعقد.'
---

كلاهما يشغّل كودًا استجابة للتغييرات التفاعلية، لكنهما يختلفان في **كيف تخبر Vue بما يجب مراقبته** و **متى يُشغّلان أول مرة**.

<img src="/diagrams/en/watch-vs-watcheffect.svg" alt="مخطط مقارنة: watch يستخدم مصدرًا صريحًا وهو كسول مع القيم القديمة/الجديدة، watchEffect يتتبع تلقائيًا ويُشغّل فورًا" style="max-width: 100%;" />

## watch: أنت تحدد ما تراقبه

[`watch`](https://vuejs.org/api/reactivity-core.html#watch) يأخذ مصدرًا صريحًا (ref، أو getter، أو مصفوفة مصادر) ويُشغّل فقط عندما يتغير ذلك المصدر المحدد. يعطيك كلًا من القيم القديمة والجديدة.

```ts
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newVal, oldVal) => {
  console.log(`تغير من ${oldVal} إلى ${newVal}`)
})

// مراقبة مصادر متعددة
const firstName = ref('آنا')
const lastName = ref('غارسيا')

watch([firstName, lastName], ([newFirst, newLast], [oldFirst, oldLast]) => {
  console.log(`تغير الاسم إلى ${newFirst} ${newLast}`)
})
```

`watch` **كسول افتراضيًا**. لا يُشغّل حتى يتغير المصدر فعليًا. أضف `{ immediate: true }` إذا كنت بحاجة لتشغيله مرة واحدة فورًا.

## watchEffect: Vue يكتشف التبعيات

[`watchEffect`](https://vuejs.org/api/reactivity-core.html#watcheffect) يشغّل استدعاءك فورًا ويتتبع تلقائيًا كل قيمة تفاعلية تقرأها داخله. عندما تتغير أي من تلك القيم، يُعاد تشغيله.

```ts
import { ref, watchEffect } from 'vue'

const query = ref('')
const page = ref(1)

watchEffect(async () => {
  // Vue يرى أنك تقرأ query.value و page.value
  // سيعيد تشغيل هذا كلما تغير أي منهما
  const results = await fetch(`/api/search?q=${query.value}&page=${page.value}`)
  // ...
})
```

لا تدرج التبعيات في أي مكان. Vue يكتشفها في وقت التشغيل بمراقبة أي القيم التفاعلية يقرأها كودك فعليًا.

## متى تستخدم أيًا منهما

**استخدم `watch` عندما:**

- تحتاج **القيمة السابقة** (مثل مقارنة القديم بالجديد لتقرر ماذا تفعل)
- تريد مراقبة شيء **محدد** وتجاهل البيانات التفاعلية الأخرى في الاستدعاء
- تريد تنفيذًا **كسولًا** (لا تُشغّل حتى أول تغيير)
- تحتاج `{ deep: true }` لمراقبة تغييرات الكائنات المتداخلة

```ts
watch(route, (newRoute, oldRoute) => {
  if (newRoute.path !== oldRoute.path) {
    analytics.track('page_view', { path: newRoute.path })
  }
})
```

**استخدم `watchEffect` عندما:**

- لديك **تأثير جانبي بسيط** يعتمد على بيانات تفاعلية ويجب أن يُشغّل فورًا
- لا تهمك القيمة السابقة
- تريد تتبع التبعيات تلقائيًا (كود أقل، أخطاء أقل)

```ts
watchEffect(() => {
  document.title = `${count.value} عناصر — تطبيقي`
})
```

## تحذير التتبع التلقائي

`watchEffect` يتتبع فقط التبعيات التي تُقرأ **بشكل متزامن** أثناء التنفيذ. إذا قرأت قيمة تفاعلية بعد `await`، Vue لن يتتبعها:

```ts
watchEffect(async () => {
  // ✅ متتبعة — تُقرأ قبل await
  const url = `/api/users?role=${role.value}`

  const data = await fetch(url)

  // ❌ غير متتبعة — تُقرأ بعد await
  console.log(filter.value)
})
```

إذا واجهت هذا، إما اقرأ جميع القيم التفاعلية قبل أول `await`، أو انتقل إلى `watch` بمصادر صريحة.

انظر أيضًا: [ما الفرق بين computed و watch؟](/ar/q/computed-vs-watch) · [كيف يجمع Vue تحديثات DOM؟](/ar/q/dom-update-batching)

## المراجع

- [watch()](https://vuejs.org/api/reactivity-core.html#watch) - وثائق Vue.js
- [watchEffect()](https://vuejs.org/api/reactivity-core.html#watcheffect) - وثائق Vue.js
- [المراقبات](https://vuejs.org/guide/essentials/watchers.html) - وثائق Vue.js
