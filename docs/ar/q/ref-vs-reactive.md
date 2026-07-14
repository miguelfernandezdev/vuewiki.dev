---
order: 62
title: 'ما الفرق بين ref و reactive؟'
difficulty: 'beginner'
tags: ['reactivity', 'composition-api']
summary: "ref تعمل مع أي نوع قيمة وتتطلب وصولاً بـ .value. reactive تعمل فقط مع الكائنات، لا حاجة لـ .value، لكن لا يمكن إعادة تعيينها أو تفكيكها بأمان."
---

Vue 3 يعطيك طريقتين لإنشاء حالة تفاعلية: [`ref`](https://vuejs.org/api/reactivity-core.html#ref) و [`reactive`](https://vuejs.org/api/reactivity-core.html#reactive). كلاهما يجعل البيانات تفاعلية بحيث يتم تحديث القالب عندما تتغير، لكنهما يعملان بشكل مختلف ولهما قيود مختلفة.

## ref: يعمل مع أي قيمة

`ref` يغلف أي قيمة: رقم، سلسلة نصية، قيمة منطقية، كائن، مصفوفة، أو `null`. تصل إليها وتعدلها عبر `.value` في JavaScript/TypeScript. في القوالب، يقوم Vue بفك تغليفها تلقائيًا فلا تكتب `.value` هناك.

```ts
import { ref } from 'vue'

const count = ref(0) // قيمة بدائية
const user = ref({ name: '' }) // كائن
const items = ref<string[]>([]) // مصفوفة

count.value++ // الوصول عبر .value في JS
user.value.name = 'Ana' // وصول متداخل
items.value.push('new item')
```

```vue
<template>
  <!-- لا حاجة لـ .value في القوالب -->
  <p>{{ count }}</p>
  <p>{{ user.name }}</p>
</template>
```

<PlaygroundLink code="<template>
&#10;  <p>{{ count }}</p>
  <p>{{ user.name }}</p>
</template>" />

## reactive: كائنات فقط، بدون `.value`

`reactive` يغلف كائنًا (أو مصفوفة، Map، Set) ويجعل خصائصه تفاعلية مباشرة، بدون حاجة لـ `.value`. لكنه **يعمل فقط مع الكائنات**. لا يمكنك تمرير رقم أو سلسلة نصية إليه.

```ts
import { reactive } from 'vue'

const state = reactive({ count: 0, name: '' })

state.count++ // لا حاجة لـ .value
state.name = 'Ana'
```

القيود الكبيرة: **لا يمكنك إعادة تعيين كائن reactive**. إذا فعلت `state = newObject`، فأنت تكسر الاتصال التفاعلي. المراقبون والقالب ما زالوا يشيرون إلى الكائن القديم.

```ts
let state = reactive({ count: 0 })
state = reactive({ count: 1 }) // ❌ يكسر التفاعلية — المراقبون القدامى ما زالوا يراقبون الـ proxy القديم
```

## متى تستخدم أيًا منهما

**استخدم `ref` لكل شيء** هو الإعداد الافتراضي الأكثر أمانًا. يعمل مع أي نوع، يمكنك إعادة تعيينه بحرية (`count.value = newValue`)، ويتعامل مع جميع الحالات الحدودية. `.value` هو ثمن صغير مقابل المرونة.

**استخدم `reactive` عندما** يكون لديك مجموعة من الخصائص المرتبطة التي تعيش دائمًا معًا ولن تستبدل الكائن بأكمله أبدًا، مثل نموذج:

```ts
const form = reactive({
  email: '',
  password: '',
  remember: false
})

form.email = 'ana@example.com' // عملي، لا .value
```

## المزالق

**تفكيك `reactive` يكسر التفاعلية:**

```ts
const state = reactive({ count: 0 })
const { count } = state // ❌ count الآن رقم عادي (0)، ليس تفاعليًا
// استخدم toRefs() إذا كنت بحاجة للتفكيك
```

**إعادة تعيين `ref` جيد، إعادة تعيين `reactive` ليس كذلك:**

```ts
const data = ref<User[]>([])
data.value = await fetchUsers() // ✅ يعمل بشكل مثالي

let data = reactive<User[]>([])
data = await fetchUsers() // ❌ يكسر الاتصال التفاعلي
```

لهذا السبب `ref` هو الإعداد الافتراضي الموصى به. عندما تحتاج لاستبدال القيمة بأكملها (استجابات API، إعادة تعيين الحالة)، `ref` يعمل فقط.

انظر أيضًا: [ما الفرق بين computed و watch؟](/ar/q/computed-vs-watch) · [لماذا أفقد التفاعلية عند التفكيك؟](/ar/q/reactive-destructuring-gotcha)

## المراجع

- [ref()](https://vuejs.org/api/reactivity-core.html#ref) - وثائق Vue.js
- [reactive()](https://vuejs.org/api/reactivity-core.html#reactive) - وثائق Vue.js
- [أساسيات التفاعلية](https://vuejs.org/guide/essentials/reactivity-fundamentals.html) - وثائق Vue.js
