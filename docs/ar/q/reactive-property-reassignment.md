---
order: 75
title: 'هل إعادة تعيين خاصية على كائن reactive يكسر التفاعلية؟'
difficulty: 'intermediate'
tags: ['reactivity', 'errors', 'watchers']
summary: 'إعادة تعيين خاصية على كائن reactive يعمل بشكل جيد (Proxy يعترضها). ما يكسر التفاعلية هو إعادة تعيين المتغير بأكمله إلى كائن جديد.'
---

لا. إعادة تعيين خاصية على كائن `reactive()` لا تكسر التفاعلية. هذا سؤال خادع شائع في المقابلات. لأن `reactive()` تعيد [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)، فإن مصيدة `set` الخاصة بالـ proxy تعترض التعيين وتشغل التحديثات بشكل صحيح. ما يكسر التفاعلية هو إعادة تعيين المتغير بأكمله إلى كائن جديد، لأن ذلك يستبدل مرجع الـ proxy.

## إعادة تعيين الخاصية: يعمل بشكل جيد

```js
import { reactive, watchEffect } from 'vue'

const state = reactive({ name: 'Alice', age: 25 })

watchEffect(() => console.log(state.name))
// logs: "Alice"

state.name = 'Bob'
// logs: "Bob" — المراقب يعمل، التفاعلية تعمل
```

الـ Proxy يعترض `state.name = 'Bob'` عبر مصيدة `set` الخاصة به، ويخطر جميع التبعيات، ويعيد المراقب التشغيل. هذا يعمل لأي خاصية: الموجودة، الجديدة، الكائنات المتداخلة.

## إضافة خصائص جديدة: تعمل أيضًا

على عكس Vue 2 (التي استخدمت `Object.defineProperty` وتطلبت `Vue.set`)، Proxy في Vue 3 يعترض إضافات الخصائص:

```js
const state = reactive({ name: 'Alice' })

watchEffect(() => console.log(state.role))
// logs: undefined

state.role = 'admin'
// logs: "admin" — الخاصية الجديدة تفاعلية
```

في Vue 2 كان هذا سيكون صامتًا. في Vue 3 يعمل لأن مصيدة `set` الخاصة بالـ Proxy تشتعل لأي خاصية، وليس فقط المحددة مسبقًا.

## ما يكسر التفاعلية: إعادة تعيين المتغير بأكمله

```js
let state = reactive({ name: 'Alice' })

watchEffect(() => console.log(state.name))
// logs: "Alice"

// سيء: يستبدل الـ proxy بكائن عادي جديد
state = { name: 'Bob' }
// المراقب لا يعمل — state لم يعد نفس الـ proxy

// سيء: يستبدل بكائن تفاعلي جديد
state = reactive({ name: 'Charlie' })
// المراقب ما زال لا يعمل — إنه يراقب الـ OLD القديم
```

المراقب تم تسجيله على الـ proxy الأصلي. عندما تعيد تعيين `state` إلى كائن جديد، المتغير الآن يشير إلى شيء آخر، لكن المراقب ما زال يراقب الـ proxy القديم. لا شيء يربط بينهما.

## لماذا يحدث هذا

`reactive()` تعيد كائن Proxy. المتغير `state` يحمل مرجعًا لذلك الـ proxy. المراقبون والتأثيرات يتتبعون التبعيات على مثيل الـ proxy المحدد ذلك.

```js
const proxy = reactive({ count: 0 })

// watchEffect يتتبع القراءات على هذا الـ Proxy
watchEffect(() => console.log(proxy.count))

// تعيين خاصية: مصيدة proxy.set تشتعل → المراقب يتم إخطاره
proxy.count = 1 // يعمل

// إعادة تعيين متغير: يغير فقط ما يشير إليه المتغير
// الـ proxy ما زال موجودًا، لكن لا شيء يشير إليه بعد الآن
let state = proxy
state = reactive({ count: 2 }) // ينكسر — المراقب يراقب proxy، وليس state
```

## نفس المصيدة مع ref الذي يحتوي كائنات

```js
const user = ref({ name: 'Alice' })

watchEffect(() => console.log(user.value.name))

// جيد: استبدال .value يشغل مصيدة set الخاصة بـ ref
user.value = { name: 'Bob' }
// logs: "Bob" — مصيدة set الخاصة بـ ref تشتعل

// جيد: تعديل خاصية يعمل أيضًا
user.value.name = 'Charlie'
// logs: "Charlie" — مصيدة set الخاصة بالـ proxy الداخلي تشتعل
```

مع `ref`، إعادة تعيين `.value` يعمل لأن `ref` له getter/setter خاص به يشغل التحديثات. هذا هو أحد الأسباب التي تجعل العديد من المطورين يفضلون `ref` على `reactive` للكائنات: يمكنك استبدال القيمة بالكامل بأمان.

## reactive مقابل ref للكائنات

```js
// reactive: لا يمكن إعادة التعيين، يجب تعديل الخصائص
const state = reactive({ name: 'Alice' })
state.name = 'Bob' // يعمل
// state = { name: 'Bob' }   // يكسر التفاعلية

// ref: يمكن إعادة تعيين .value أو تعديل الخصائص
const state = ref({ name: 'Alice' })
state.value = { name: 'Bob' } // يعمل (مصيدة ref)
state.value.name = 'Charlie' // يعمل (مصيدة proxy الداخلي)
```

## إجابة المقابلة

إعادة تعيين خاصية على كائن `reactive()` لا تكسر التفاعلية. Vue 3 تستخدم Proxy، الذي يعترض جميع عمليات الخصائص (get، set، delete، حتى إضافة خصائص جديدة). ما يكسر التفاعلية هو إعادة تعيين المتغير نفسه إلى كائن جديد، لأن ذلك يفصل الاتصال بالـ proxy الأصلي. إذا كنت بحاجة لاستبدال كائن بأكمله، استخدم `ref` وأعد تعيين `.value`، أو استخدم `Object.assign` للدمج في الكائن التفاعلي الموجود:

```js
// استبدال جميع الخصائص دون كسر مرجع الـ proxy
Object.assign(state, { name: 'Bob', age: 30 })
```

انظر أيضًا: [ما هو خطر هوية وكيل التفاعلية؟](/ar/q/proxy-identity-hazard) · [لماذا أفقد التفاعلية عند تفكيك كائن reactive؟](/ar/q/reactive-destructuring-gotcha)

## المراجع

- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
- [ref() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#ref)
- [Proxy - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
