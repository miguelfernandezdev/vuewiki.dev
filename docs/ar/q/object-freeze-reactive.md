---
order: 76
title: 'ماذا يحدث عند استخدام Object.freeze() على بيانات تفاعلية؟'
difficulty: 'intermediate'
tags: ['reactivity']
summary: 'لا يمكن لـ Vue جعل الكائنات المجمدة تفاعلية لأن مصائد Proxy set تفشل بصمت. مفيد كتحسين أداء لمجموعات البيانات الكبيرة للقراءة فقط.'
---

لا يمكن لـ Vue جعل كائن مجمد تفاعليًا. `Object.freeze()` يمنع تعديل الخصائص على مستوى محرك JavaScript، لذا فإن مصائد [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy) الخاصة بـ Vue لـ `set` و `deleteProperty` تفشل بصمت. يتم عرض الكائن مرة واحدة بقيمه الأولية، لكن الطفرات لن تشغل تحديثات. هذا مفيد في الواقع كتحسين أداء لمجموعات البيانات الكبيرة التي لا تتغير أبدًا.

## ماذا يحدث خطوة بخطوة

```vue
<script setup>
const frozenList = reactive(
  Object.freeze([
    { id: 1, name: 'أليس' },
    { id: 2, name: 'بوب' }
  ])
)
</script>

<template>
  <!-- يعرض بشكل جيد عند التحميل الأول -->
  <p v-for="item in frozenList" :key="item.id">
    {{ item.name }}
  </p>

  <!-- هذا الزر لا يفعل شيئًا مرئيًا -->
  <button @click="frozenList[0].name = 'تم التغيير'">محاولة الطفرة</button>
</template>
```

<PlaygroundLink code="<script setup>
const frozenList = reactive(
  Object.freeze([
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' }
  ])
)
</script>
&#10;<template>
&#10;  <p v-for=&quot;item in frozenList&quot; :key=&quot;item.id&quot;>
    {{ item.name }}
  </p>
&#10;  <button @click=&quot;frozenList[0].name = 'Changed'&quot;>Try to mutate</button>
</template>" />

النقر على الزر لن يحدّث DOM. في الوضع الصارم، الطفرة ترمي `TypeError`. في الوضع غير الصارم، تفشل بصمت. في كلتا الحالتين، Vue لا يعيد التقديم أبدًا.

## لماذا: Proxy مقابل freeze

تفاعل Vue 3 يغلف الكائنات في Proxy. Proxy يعترض عمليات `get` و `set` لتتبع التبعيات وتشغيل التحديثات. لكن `Object.freeze()` يستخدم `Object.defineProperty` لتعيين `writable: false` و `configurable: false` على كل خاصية. عندما يحاول مصيدة `set` الخاصة بـ Proxy توجيه الكتابة إلى الهدف المجمد، JavaScript نفسه يمنعها:

```ts
const original = Object.freeze({ count: 0 })
const proxy = new Proxy(original, {
  set(target, key, value) {
    target[key] = value // TypeError في الوضع الصارم
    return true
  }
})

proxy.count = 1 // يفشل
```

Vue يكتشف الكائنات المجمدة ويتخطى جعل خصائصها تفاعلية، ولهذا يعمل كتحسين أداء.

## تحسين أداء للبيانات الثابتة

عندما يكون لديك مصفوفات كبيرة من البيانات للقراءة فقط (جداول مرجعية، تكوينات، إحداثيات خريطة)، فإن تجميدها يتخطى الحمل الزائد لإنشاء Proxies تفاعلية لكل خاصية متداخلة:

```vue
<script setup>
import { shallowRef } from 'vue'

const countries = shallowRef(
  Object.freeze(
    await $fetch('/api/countries') // 250 كائنًا بخصائص متداخلة
  )
)
</script>

<template>
  <select>
    <option v-for="c in countries" :key="c.code" :value="c.code">
      {{ c.name }}
    </option>
  </select>
</template>
```

<PlaygroundLink code="<script setup>
import { shallowRef } from 'vue'
&#10;const countries = shallowRef(
  Object.freeze(
    await $fetch('/api/countries') // 250 objects with nested properties
  )
)
</script>
&#10;<template>
  <select>
    <option v-for=&quot;c in countries&quot; :key=&quot;c.code&quot; :value=&quot;c.code&quot;>
      {{ c.name }}
    </option>
  </select>
</template>" />

دمج [shallowRef](https://vuejs.org/api/reactivity-advanced.html#shallowref) مع `Object.freeze` يعني أن Vue يتتبع الـ ref نفسه (يمكنك استبدال المصفوفة بالكامل) لكنه لا ينشئ Proxies للـ 250 كائن دولة أو خصائصها المتداخلة.

## استبدال البيانات المجمدة

لا يمكنك طفرة الكائن المجمد، لكن يمكنك استبدال المرجع بالكامل:

```vue
<script setup>
const data = ref(Object.freeze([1, 2, 3]))

function addItem() {
  // سيئ: data.value.push(4) — يفشل بصمت أو يرمي خطأ
  // جيد: استبدال بمصفوفة مجمدة جديدة
  data.value = Object.freeze([...data.value, 4])
}
</script>
```

<PlaygroundLink code="<script setup>
const data = ref(Object.freeze([1, 2, 3]))
&#10;function addItem() {
  // BAD: data.value.push(4) — fails silently or throws
  // GOOD: replace with a new frozen array
  data.value = Object.freeze([...data.value, 4])
}
</script>" />

`.value` للـ ref قابل لإعادة التعيين. Vue يكتشف القيمة الجديدة ويعيد التقديم. المصفوفة الجديدة مجمدة أيضًا، لذا محتوياتها تبقى غير تفاعلية.

## markRaw كبديل

`markRaw` يخبر Vue ألا يجعل الكائن تفاعليًا أبدًا، بدون قيد عدم القابلية للتغيير الخاص بـ `freeze`:

```ts
import { markRaw } from 'vue'

const map = markRaw(new Map())
map.set('key', 'value') // يعمل، لكن Vue لن يتتبعه

const chartInstance = markRaw(new Chart(canvas, config))
```

|                     | `Object.freeze`            | `markRaw`                                     |
| ------------------- | -------------------------- | --------------------------------------------- |
| يمنع التفاعل | نعم                        | نعم                                           |
| يمنع الطفرة   | نعم                        | لا                                            |
| حالة الاستخدام            | بيانات ثابتة، جداول بحث | كائنات طرف ثالث (Chart.js، خرائط، محررات) |
| الكائنات المتداخلة      | يجب التجميد بشكل متكرر    | ينطبق فقط على المستوى الأعلى                 |

انظر أيضًا: [متى تستخدم markRaw و toRaw؟](/ar/q/markraw-toraw) · [متى تستخدم shallowRef / shallowReactive؟](/ar/q/shallow-ref-reactive)

## المراجع

- [shallowRef() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#shallowref)
- [markRaw() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#markraw)
- [Proxy - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
