---
order: 84
title: 'ما هو خطر هوية وكيل التفاعلية؟'
difficulty: 'advanced'
tags: ['reactivity']
summary: 'reactive() يعيد Proxy، وليس الكائن الأصلي. === بين Proxy والأصلي دائمًا false. استخدم toRaw() لمقارنات الهوية.'
---

[reactive()](https://vuejs.org/api/reactivity-core.html#reactive) يعيد [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)، وليس الكائن الأصلي. الـ Proxy والأصلي لهما هويات مختلفة، لذا مقارنات `===` بينهما دائمًا تعيد `false`. هذا يسبب أخطاء صامتة في منطق التحديد، عمليات Set/Map، وأي كود يعتمد على هوية الكائن.

## المشكلة

```ts
import { reactive } from 'vue'

const original = { id: 1, name: 'Item' }
const state = reactive(original)

console.log(state === original) // false — هوية مختلفة
```

هذا يؤذيك في الكود الحقيقي عندما تحاول العثور على أو تحديد أو مقارنة كائنات تفاعلية:

```ts
const items = reactive([
  { id: 1, name: 'Apple' },
  { id: 2, name: 'Banana' }
])

const selected = items[0]

// لاحقًا، هذا قد يفشل اعتمادًا على تخزين الـ Proxy
if (items[0] === selected) {
  // غير موثوق
}

// غلافان تفاعليان لبيانات "متساوية" ليسا === أبدًا
const listA = reactive([{ id: 1 }])
const listB = reactive([{ id: 1 }])
console.log(listA[0] === listB[0]) // false
```

## الإصلاح 1: المقارنة بالمعرف (مفضل)

استخدم معرفات بدائية بدلاً من هوية الكائن. هذا هو النهج الأكثر موثوقية:

```ts
const items = reactive([
  { id: 'uuid-1', name: 'Apple' },
  { id: 'uuid-2', name: 'Banana' }
])

const selectedId = ref<string | null>(null)

function selectItem(item: { id: string }) {
  selectedId.value = item.id
}

function isSelected(item: { id: string }) {
  return selectedId.value === item.id
}

// Set/Map: استخدم المعرفات كمفاتيح، وليس الكائنات
const selectedIds = reactive(new Set<string>())
selectedIds.add(item.id)
selectedIds.has(item.id) // موثوق
```

## الإصلاح 2: toRaw لمقارنة الهوية

عندما تحتاج حقًا لمقارنة هوية الكائن، قم بإزالة الغلاف من كلا الجانبين:

```ts
import { reactive, toRaw, isReactive } from 'vue'

const original = { id: 1 }
const state = reactive(original)

console.log(toRaw(state) === original) // true

// مساعد عام
function sameObject(a: unknown, b: unknown) {
  const rawA = isReactive(a) ? toRaw(a) : a
  const rawB = isReactive(b) ? toRaw(b) : b
  return rawA === rawB
}
```

## أماكن أخرى يؤذيك هذا

**Set و Map مع كائنات تفاعلية:**

```ts
const set = new Set()
const obj = reactive({ id: 1 })

set.add(obj)
set.has(obj) // true (نفس الـ proxy)
set.has(toRaw(obj)) // false (هوية مختلفة)
```

**طرق المصفوفات:**

```ts
const items = reactive([{ id: 1 }, { id: 2 }])
const target = items[0]

// يعمل (نفس الـ proxy من نفس المصدر التفاعلي)
items.indexOf(target) // 0

// يفشل إذا جاء الهدف من غلاف تفاعلي مختلف
const copy = reactive([...items])
copy.indexOf(target) // -1
```

## قاعدة عامة

لا تعتمد أبدًا على `===` بين الكائنات التفاعلية لمنطق التطبيق. قارن بمفتاح بدائي فريد (ID، slug، فهرس). احتفظ بـ [toRaw](https://vuejs.org/api/reactivity-advanced.html#toraw) للحالات الحدودية حيث تتحكم في كلا جانبي المقارنة.

انظر أيضًا: [هل إعادة تعيين خاصية على كائن تفاعلي يكسر التفاعلية؟](/ar/q/reactive-property-reassignment) · [متى يجب استخدام markRaw و toRaw؟](/ar/q/markraw-toraw)

## المراجع

- [reactive() - وثائق Vue](https://vuejs.org/api/reactivity-core.html#reactive)
- [toRaw() - وثائق Vue](https://vuejs.org/api/reactivity-advanced.html#toraw)
- [Proxy - MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)
